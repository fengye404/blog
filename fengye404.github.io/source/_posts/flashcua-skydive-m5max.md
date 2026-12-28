---
title: 如何实现 Skydive 般丝滑的 Computer Use？
typora-root-url: ./flashcua-skydive-m5max
date: 2026-12-24 12:25:00
updated: 2026-12-28 11:05:00
tags:
  - AI
  - CUA
  - FlashCUA
  - 后训练
  - MLX
  - 本地部署
---

前段时间 OpenAI 展示了低延迟桌面操作方案 Skydive，把单步延迟压到了几百毫秒（Aim Trainer 平均 504 ms，OSWorld-50 中位 7.98 秒）。12 月 22 日，CMU L3 Lab 开源了 [**FlashCUA**](https://cmu-l3.github.io/blog/2026/flashcua/)，直接基于开源模型 `Qwen4-35B-A3B` 做推理和系统层改造，在单张 B300 上跑到了约 **100 ms/步**（Aim Trainer 219 ms，OSWorld-50 6.36 秒）。

参考这套思路，我先在 Mac Studio（M5 Max）上基于 MLX 和 `Qwen4-35B-A3B`（`oQ4e-mtp` 量化）复现了一版纯本地高速 Computer Use 方案；后面为了接入平时写代码用的 `Codex` 和 `Antigravity`，又进一步后训练了 `0.8B / 2B / 4B` 三档多模态小模型（常驻内存 **1–3 GB**）作为本地视觉服务。代码、数据集和模型权重放在 [**fengye404/flashcua-mlx**](https://github.com/fengye404/flashcua-mlx) 与 [**Hugging Face 合集**](https://huggingface.co/collections/fengye404/flashcua-6b3016d916faac3c939ddb0e)。

先看 12306 官网纯视觉查票的 **1× 原速对比**：

<video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:10px;border:1px solid #e2e8f0;margin:14px 0;box-shadow:0 4px 16px rgba(15,23,42,0.06);">
  <source src="/2026/12/24/flashcua-skydive-m5max/demo-12306-compare.mp4" type="video/mp4">
</video>

左屏传统方案跑完 13 步耗时 **69.28 秒**（单步从 2.09 s 涨到 8.81 s）；右屏优化后 12 步耗时 **12.99 秒**（快 5.3×）。右屏查出 `G32 04:24` 时，左屏刚选完目的地。

## 传统方案为什么慢

传统 Computer-Use Agent 单步操作通常要 1.5–5 秒，耗时主要集中在四个环节：

<video autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:12px;border:1px solid #e2e8f0;margin:14px 0;box-shadow:0 4px 16px rgba(15,23,42,0.05);">
  <source src="/2026/12/24/flashcua-skydive-m5max/anim-single-turn-race.mp4" type="video/mp4">
</video>

1. **截屏与上传**：轮询截取整张 1080p PNG 并走 HTTP 上传，每步大约占 200–400 ms。
2. **多图重复计算**：一张高清截图对应 900–2,000+ 个视觉 token。推理框架缺少多图前缀缓存时，每一轮都要重新计算前面所有历史截图，轮数越多越慢。
3. **JSON 输出偏长**：即使关闭思考，标准 JSON 工具调用描述一次点击也要生成约 **67 个 token**，拉长了 Decode 时间。
4. **全链路串行**：截屏、推理、等待 JSON 闭合、执行点击依次串行，前后环节一直在互相等待。

FlashCUA 原文在单张 B300 + MacBook（1080p）上把单步耗时压到了约 100 ms：

| 阶段 | B300 原文（1080p） | 占比 |
| --- | ---: | ---: |
| 截屏与网络上传 | 约 25 ms | 25% |
| ViT + LLM Prefill | 16 ms + 20 ms | 36% |
| LLM Decode（RIL） | 约 19 ms | 19% |
| 回传与本地执行 | 约 20 ms | 20% |
| **端到端合计** | **约 100 ms** | **100%** |

可以看到模型推理占 55 ms，截屏、传输和本地执行占 45 ms，所以推理和外围链路需要一起改。

## FlashCUA 核心优化

### 推理加速

Decode 速度主要受显存带宽限制：每生成一个 token 都要把激活参数从显存读一遍。FlashCUA 选用稀疏 MoE 模型 `Qwen4-35B-A3B`（总参数 35B，每 token 激活 **3B**），在单卡 B300（8 TB/s 带宽）上叠加了三项优化：

1. **NVFP4 混合量化**：路由专家量化到 FP4、Attention 用 FP8、敏感层保留 BF16，单步权重读取量从约 6 GB 降到约 **3.7 GB**，同时利用 B300 的 FP4 Tensor Core 加速 Prefill。
2. **Megakernels 算子融合**：把几百个细碎 CUDA kernel 融合成持久化大 kernel，中间结果尽量留在片上内存，减少 HBM 读写往返。
3. **MTP 推测解码**：利用 `Qwen4-35B-A3B` 原生 MTP 头一次草拟 5 个 token、并行验证 6 个 token，分摊读取权重的开销。

三项叠加后，单张 B300 达到 **1,019 tok/s Decode** 与约 **100K tok/s Prefill**。

### 协议与流式执行

4. **Reduced Instruction Language（RIL）**：用 `«click!511,413»`、`«type!"Hello">key!return»` 替代 67 token 的 JSON，单步输出控制在 **10 token 以内**；服务端预填 `«`，模型第一个 token 直接生成动作名。
5. **状态机流式执行**：客户端边接收 token 边执行，解析到 `type!"` 后每收到一个字符立即输入系统：

<video autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:12px;border:1px solid #e2e8f0;margin:14px 0;box-shadow:0 4px 16px rgba(15,23,42,0.05);">
  <source src="/2026/12/24/flashcua-skydive-m5max/anim-ril-streaming.mp4" type="video/mp4">
</video>

6. **Behavior Prompting**：高频操作时界面刷新往往比模型推理慢（例如按 `Cmd+Space` 呼出 Spotlight 大约要等 1 秒）。每帧提示词里附带距上一次操作的耗时，约定界面加载期间只输出 `«noop!»`，避免重复按键把刚弹出的窗口又关掉。

### 传帧与异步调度

7. **把传输、抓帧和历史压缩移出主路径**：
   - **增量传帧 + QUIC**：100 ms 内相邻两帧大部分像素不变（CMU 统计平均变化 0.49%）。Linux 只发变化块，macOS 推 HEVC 视频流，传输层用持久化 QUIC datagram 加 6% 冗余校验替代短连接 HTTP。
   - **异步流水线 + 后台压缩**：每轮输入一张高清图很快会占满上下文，如果等上下文满了再停下来同步压缩，前台会明显卡顿（本机实测停顿 **299 ms**）。把抓图预编码（Pre-ViT）、前台推理和后台低分辨率压缩异步错开，利用点击后等待界面刷新的时间分片构建新缓存，完成后在轮次之间切换缓存指针（耗时 **0.14 ms**），即可避免压缩阻塞前台：

<video autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:12px;border:1px solid #e2e8f0;margin:14px 0;box-shadow:0 4px 16px rgba(15,23,42,0.05);">
  <source src="/2026/12/24/flashcua-skydive-m5max/anim-async-swimlane.mp4" type="video/mp4">
</video>

## 35B 模型本地实现

FlashCUA 原版底层绑定在 B300 和 CUDA Megakernels 上，Mac 端无法直接运行，但上面的协议和调度设计可以迁移到 Apple Silicon 统一内存与 MLX 生态上。本机配置是 **M5 Max Mac Studio**（18 核 CPU、40 核 GPU、128 GiB 统一内存，带宽 **614 GB/s**）。虽然带宽约为 B300 的 1/13，但纯本地执行省去了约 45 ms 的网络传输开销，可以把单步耗时控制在 **300–700 ms**。

具体实现基于现成的 `mlx-vlm` 和 `mlx-serve`，按数据流分为五个模块：

1. **低延迟抓帧**（`browser.py` / `mac_desktop_live.py`）：浏览器场景通过 Playwright 开启 CDP 推送式 `Page.startScreencast` 替代轮询 `captureScreenshot`，点击后取帧中位耗时从约 100 ms 降到 **11.5 ms**；在 DOM 连续重绘的页面（如 12306 车次筛选）等待 `2× requestAnimationFrame` 后再抓一次快速 JPEG，避免读到重绘前的旧画面。原生桌面场景通过 `screencapture` 和 CoreGraphics `CGEvent` 操作键鼠。
2. **流式 RIL 解析**（`ril.py`）：用有限状态机逐 token 解析输出。服务端预填 `«`（12306 多弹窗场景预填 `动作:`），遇到 `»` 立即停止生成；解析到 `type!"` 后每收到一个字符直接调用 `keyboard.insert_text` 或 `CGEvent` 输入。
3. **多图增量 KV Cache 与低分压缩**（`engine.py`）：权重选用 `oQ4e-mtp`（4/6/8-bit imatrix 混合量化，Vision/Router 保留 BF16，常驻内存约 34.7 GB，带 MTP 头）。`mlx-vlm 0.8.6` 默认在新一轮包含图片时关闭前缀缓存，这里直接在调用层复用 `make_prompt_cache` 和底层 `language_model`：系统提示词只预填一次，后续每轮只输入新增截图和文本，并手动累加 3D MRoPE 位置偏移（`local_pos + next_rope_pos`）；轮数变多后将旧截图缩放到 `448×256` 重建紧凑缓存。
4. **空闲窗口 Pre-ViT 与后台压缩**（`async_runtime.py`）：点击后界面通常有 150–250 ms 的刷新等待时间。运行时利用这段时间先执行 `vision_tower` 算好下一帧的视觉特征，下一轮直接拼接特征（省去约 138 ms）；历史缓存压缩也拆成「系统提示词 + 每次 1 轮低分旧图」的小分片放在这段窗口内执行，建好后用 **0.14 ms** 切换指针，前台有新推理任务时随时让出 GPU。
5. **C++ 推理后端与原生 MTP**（`bench_mlx_serve.py`）：Python 层 `mlx-vlm` 的 Decode 速度约 85 tok/s；换用支持 M5 NAX 的 C++ 后端 `mlx-serve 26.12.6` 后提升到 118 tok/s，开启 `--mtp` 后达到 **195–200 tok/s**（10 token RIL Decode 耗时 55–56 ms）。

### 端到端效果

![Mac Studio M5 Max 本地实测总览：传统方案 vs FlashCUA 优化](./cua-before-after.png)

除了开头的 12306 查票，这里再放两段 1× 原速对比：

**Aim Trainer 10 目标点靶**（均 10/10 命中；左侧 **41.22 s**，右侧 `mlx-serve` MTP **5.43 s**，快 7.6×）：

<video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:10px;border:1px solid #e2e8f0;margin:12px 0;box-shadow:0 4px 16px rgba(15,23,42,0.05);">
  <source src="/2026/12/24/flashcua-skydive-m5max/demo-aim-compare.mp4" type="video/mp4">
</video>

**长文本输入**（左侧 JSON 等待 **2.52 s** 后一次性贴出；右侧 RIL + MTP **0.24 s 首字上屏**，**1.17 s** 输入完毕）：

<video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:10px;border:1px solid #e2e8f0;margin:12px 0;box-shadow:0 4px 16px rgba(15,23,42,0.05);">
  <source src="/2026/12/24/flashcua-skydive-m5max/demo-typing-compare.mp4" type="video/mp4">
</video>

### 单轮耗时拆解

Aim Trainer 15 目标中位数据如下（均 15/15 命中，误差 1–5 px，常驻内存 34.7 GB）：

![Qwen4-35B-A3B 单轮耗时拆解：B300 原文 vs Mac Studio M5 Max 本地实测](./latency-breakdown.png)

| 方案 | 分辨率（视觉 tok） | 输出 tok | ViT + Prefill / TTFT | Decode（速度） | 单轮 E2E |
| --- | --- | ---: | ---: | ---: | ---: |
| `mlx-vlm` · JSON | 1280×736（920） | 67 | 139.0 + 395.5 ms | 960.9 ms（70 t/s） | **1,513.7 ms** |
| `mlx-vlm` 增量 · RIL | 1280×736（920） | 10 | 138.3 + 394.4 ms | 129.4 ms（85 t/s） | **689.5 ms** |
| `mlx-vlm` 增量 · RIL | 960×544（510） | 10 | 69.0 + 237.6 ms | 120.7 ms（85 t/s） | **453.9 ms** |
| `mlx-vlm` 增量 · RIL | 640×384（240） | 10 | 35.7 + 142.8 ms | 118.3 ms（85 t/s） | **316.2 ms** |
| `mlx-serve`（关 MTP） | 1280×736（920） | 11 | TTFT 659.8 ms | 93.3 ms（118 t/s） | **768.8 ms** |
| `mlx-serve`（**开 MTP**） | 1280×736（920） | 11 | TTFT 658.8 ms | **56.4 ms（195 t/s）** | **733.1 ms** |
| `mlx-serve`（**开 MTP**） | 960×544（510） | 11 | TTFT 342.4 ms | **55.2 ms（200 t/s）** | **417.2 ms** |
| `mlx-serve`（**开 MTP**） | 640×384（240） | 11 | TTFT 206.1 ms | **56.2 ms（196 t/s）** | **282.0 ms** |

从表中可以看出几点：
- **RIL 协议明显缩短了 Decode 时间**：相同分辨率下，67 token 的 JSON 换成 10 token 的 RIL 后，Decode 从 960.9 ms 降到 129.4 ms，整轮快了 2.2×，也避免了 JSON 括号截断问题。
- **`mlx-serve` + MTP 提升生成速度**：Python 侧 MTP 缺少融合验证算子，短输出收益较小；换用 C++ 后端 `mlx-serve` 后关 MTP 为 118 tok/s，开启原生 MTP 后 Decode 进一步降到 **55–56 ms**（195–200 tok/s）。
- **进程内调用省去了序列化开销**：同在 `1280×736` 下，`mlx-serve` 多了 HTTP 传输和 JPEG/base64 编解码，单轮总耗时（733 ms）比进程内直接调用 `mlx-vlm`（690 ms）稍慢一点。

### 多轮缓存与压缩

传统调用方式越跑越慢，直接原因在 `mlx_vlm/generate/dispatch.py` 第 1018 行：

```python
if (
    0 < prefix_len < input_ids.shape[1]
    and _apc_suffix_is_text_only(prefix_len)
):
```

只要新输入里包含图片，`_apc_suffix_is_text_only` 就返回 `False` 并跳过前缀缓存，导致每轮重新计算全部历史截图。在调用层补上多模态增量缓存（按轮追加新图并累加 3D MRoPE 位置偏移）后，多轮耗时保持平稳；第 4 轮后将历史截图压缩为 `448×256`，上下文长度从 **3,883 降到 364 token**（10.7×）：

![多轮连续截图耗时曲线（1280×736，Qwen4-35B-A3B）](./multiturn-kv-scaling.png)

在此基础上加入异步预编码和后台分片压缩（16 轮 `1280×736`，每轮留 220 ms 界面刷新窗口，第 6、12 轮触发压缩）：

| 调度模式（16 轮，全 16/16 命中） | 前台 p50 | 前台 p95 | 压缩前台停顿 | 16 轮总耗时 |
| --- | ---: | ---: | ---: | ---: |
| 同步串行 + 同步压缩 | 709.0 ms | 1,026.9 ms | 299.4 / 298.6 ms | 15.27 s |
| 异步预编码 + 同步压缩 | **547.2 ms** | 856.4 ms | 298.1 / 298.6 ms | 12.87 s |
| **异步预编码 + 空闲后台压缩** | **547.7 ms** | **635.9 ms（-38.1%）** | **0.142 / 0.124 ms** | **12.36 s（-19.1%）** |

### 实测细节与瓶颈

1. **高密度中文网页需要原生分辨率**：Aim Trainer 的大图标缩到 `640×384` 仍能全部点中，但 12306 页面上的 13×13 px 复选框和小字弹窗缩到 `960×544` 后，6 个目标控件命中率从 **6/6 降到了 0/6**；保持 `1280×736` 原生分辨率则 **6/6 全部命中**。
2. **相似弹窗容易串坐标**：12306 的「出发地」和「目的地」候选框外观相同（水平偏移 220 px），连续纯坐标历史 `«click!x,y»` 容易让模型点回上一个位置。将预填改为 `动作:`，让模型在 `«` 前输出 2–3 个字的简短说明（如 `动作:选北京 «click!449,348»`，约增加 25 ms），12 步操作就不再点串。
3. **Pre-ViT 需校验画面是否重绘完成**：点击后如果在 `mouseup` 重绘完成前就提前编码，会把旧帧送进 ViT，导致命中率降到 13/16；加上像素哈希变化检测和提交前失效检查后恢复到 16/16。
4. **耗时提示可减少抢跑**：在带 1.8 秒加载延迟的表单测试中，去掉耗时提示后模型在第 0.06 秒就会误判退出，加上耗时提示和 `noop!` 约定后可以正常等待 4 帧并完成提交。

![OSWorld-50 成功率与单任务中位耗时对比（来源：CMU FlashCUA）](./osworld50-pareto.jpg)

只做推理和系统层改造，优化空间到这里也基本见顶了：OSWorld-50 上 `Qwen4-35B-A3B` 的中位耗时压到了 6.36 秒，但成功率（75.8%）仍受限于原模型本身的能力；在本机 M5 Max 上，Decode 压到 55 ms 之后，80% 以上的耗时都花在 ViT 编码和 920 个视觉 token 的 Prefill 上。

## 外挂小模型方案

上面这套 35B 方案单步能跑到几百毫秒，但要接进平时写代码用的 `Codex`、`Antigravity`（AGY）或 `Claude Code` 里，还有两个实际问题：

- **只封装截屏和键鼠 CLI 无法提速**：前面提到的预填 `«` 输出 RIL、逐字符流式输入、多图增量 KV 缓存和空闲窗口 Pre-ViT，全部依赖本地视觉模型自己的推理循环。如果只给云端 Agent 挂一个本地截屏点击 CLI（我一开始用 Rust 写过一版直连 CDP 和 macOS 底层事件的工具），每次操作还是要截大图上传云端、走上千视觉 token 的 Prefill 和 JSON 工具调用，单步依然要 2–5 秒。
- **35B 模型占内存太大，不适合长期后台常驻**：`Qwen4-35B-A3B` 常驻内存约 **34.7 GB**，16/32 GB 内存的 Mac 跑不起来，128 GB 的机器长期占掉三十多 GB 也不划算。

因此更可行的做法是在本地常驻一个 **1–3 GB 内存** 的多模态小模型：`Codex` / `AGY` 负责高层意图理解和下发子任务，本地小模型专门执行抓帧、增量 KV 缓存和 RIL 动作循环。

### 现成小模型测试

训练之前，先测试了社区里 0.8B 到 9B 的 6 个 4-bit 多模态小模型（`1280×736` 原生分辨率，包含 24 道高密度控件定位题和 8 个带加载等待的多步表单任务）：

| 模型（4-bit 量化） | 常驻内存 | 单步耗时 | 原生 JSON 定位 (24题) | RIL 指令定位 (24题) | 多步表单工作流 (8局) |
| --- | ---: | ---: | --- | --- | --- |
| `Qwen3.5-0.8B`（通用） | 0.63 GB | 102 ms | 5/24 (20.8%) | 2/24 (8.3%) | 0/8 |
| `Holo-3.1-0.8B`（GUI 专训） | 1.30 GB | 99 ms | **23/24 (95.8%)** | 5/24 (20.8%) | 0/8 |
| `Qwen3.5-2B`（通用） | 1.72 GB | 192 ms | 11/24 (45.8%) | 4/24 (16.7%) | 0/8 |
| `Qwen3.5-4B`（通用） | 3.03 GB | 388 ms | 22/24 (91.7%) | 14/24 (58.3%) | 6/8 |
| `Holo-3.1-4B`（GUI 专训） | 6.18 GB | 404 ms | 20/24 (83.3%) | 15/24 (62.5%) | 0/8 |
| `Qwen3.5-9B`（通用） | 9.10 GB | 510 ms | 21/24 (87.5%) | 19/24 (79.2%) | 6/8 |

小模型本身把 Prefill 耗时也降了下来（`0.8B` 单步约 100 ms，`2B` 约 190 ms，`4B` 约 320 ms），但现成权重都没法直接用：通用小模型不熟悉 `«click!X,Y»` 语法，指令定位准确率较低；GUI 专用模型（如 `Holo-3.1-0.8B`）单轮 JSON 点击很准（`23/24`），但输出格式固定在单轮模板上，进入多步任务后不会输出 `noop!` 等待加载，也不会输出 `done!` 结束任务，8 个多步表单全部失败。

对比下来，`Qwen3.5` 系列（`0.8B / 2B / 4B`）共用一套原生分辨率 ViT，适合拿来做 RIL 协议和多步交互的后训练。

### 数据与后训练

第一版只用了几千条网页 `{click!, type!, noop!, done!}` 样本做微调。离线网页表单能跑通，但在全屏终端里运行 `flashcua run "帮我打开 steam，下载梅尔沃放置 2"` 时，模型看到黑色终端直接输出 `«noop!»` 停住：训练集初始画面全是已打开的目标网页，缺少从桌面启动应用、滚轮、拖拽和快捷键样本。

后续把 `OpenCUA` 跨系统（macOS / Windows / Ubuntu）真实桌面轨迹、`WaveUI` / `ShowUI` 密集小控件，以及启动应用（`open!`）、清空重填（`fill!`）、滚轮、拖拽、右键、关闭弹窗和点偏纠错样本整合到一起，整理并开源了 [**FlashCUA-GUI-RIL-Dataset**](https://huggingface.co/datasets/fengye404/FlashCUA-GUI-RIL-Dataset)（**16,879 条** SFT 样本 + **8,706 道** RL 题目）。清洗数据时做了几项约束：剔除小于 4 px 或同名多框的歧义标注，统一重投影到 `0..999` 坐标并画框抽检，把多轮历史截图缩放到 `448×256` 以匹配推理时的后台压缩分辨率，同时过滤掉与测试集重合的页面：

![FlashCUA-GUI-RIL-Dataset 跨系统真实轨迹 0..999 坐标与动作叠框抽检（Ubuntu / Windows / macOS）](./dataset-opencua-audit.jpg)

接着在 Colab A100 和本机 M5 Max 上，对 `0.8B / 2B / 4B` 执行了两阶段后训练：

1. **SFT（监督微调）**：同时放开视觉投影层和语言模型 LoRA，让模型学会完整的 RIL 动作格式以及跨系统多步状态转移。
2. **GRPO（强化学习）**：只用交叉熵 Loss 训练数字坐标有一个问题：目标中心在 `500` 时，输出 `498`（仍在按钮内）和 `198`（偏离半屏）在百位 token 上受到的惩罚几乎一样，而且单纯模仿轨迹也容易在任务未完成时提前输出 `done!`。GRPO 阶段对同一画面采样多组候选动作，按预测坐标与控件中心的实际像素距离计算连续几何奖励，并对提前输出 `done!` 施加惩罚；计算 Loss 时去掉序列长度归一化，避免模型为了摊薄惩罚生成多余字符，输出稳定在 9–10 个 token：

![三档小模型两阶段训练收敛曲线（0.8B / 2B / 4B）](./multimodel-training-curves.png)

导出量化权重时还处理了两个细节：一是先在 FP32 单精度下合并 LoRA 权重再量化，避免 `bfloat16` 舍入误差把较小学习率更新的参数抹掉；二是对 `4B` 模型的词表 Embedding 层也一并做 4-bit 分组量化（只保留视觉塔为 BF16），在不损失准确率的前提下把常驻内存控制在 **3.03 GB**。最终导出了 `0.8B / 2B / 4B` 对应的 `BF16`、`MLX-4bit` 和 `GGUF` 共 9 个权重仓库。

### 模型效果与部署

先看同样 **3.03 GB 内存（4-bit 量化）** 下，`Qwen3.5-4B` 后训练前后的桌面操作 **1× 原速对比**：

<video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:10px;border:1px solid #e2e8f0;margin:14px 0;box-shadow:0 4px 16px rgba(15,23,42,0.06);">
  <source src="/2026/12/24/flashcua-skydive-m5max/demo-4b-desktop-compare.mp4" type="video/mp4">
</video>

左侧未后训练的 `Qwen3.5-4B` 点偏弹窗后连续输出 `«noop!»` 停住；右侧后训练后的 `FlashCUA-4B`（中位 **355 ms/步**）依次完成启动 Steam、关闭特卖弹窗、清空搜索框输入「梅尔沃放置 2」、滚轮下翻和点击安装，7 步共耗时 **8.04 秒**。

在同一套 `1280×736` 纯视觉测试集上对比三档小模型与前面的 `35B` 模型：

![FlashCUA 小模型实测对比：0.8B / 2B / 4B vs 35B](./multimodel-size-ladder.png)

- **`FlashCUA-0.8B`（0.99 GB，111 ms/步）**：单步定位从原版 `2/24` 提升到 **24/24**（中位误差 2.3 px），10 目标点靶耗时 **1.78 秒**。多步记忆较弱，适合低内存设备做 `flashcua click` 单步点击。
- **`FlashCUA-2B`（2.45 GB，218 ms/步）**：单步定位 `24/24`（误差 1.7 px），包含启动应用、滚轮、拖拽、快捷键的 24 道桌面任务通过 **20/24**（83.3%）。
- **`FlashCUA-4B`（3.03 GB，322 ms/步）**：内存约为 35B 的 **1/11**，进程内单步快 **2.1 倍**；单步定位 `24/24`、多步表单 `8/8`、全动作桌面任务 `21/24`（87.5%），适合日常后台常驻。

为了方便 `Codex` 和 `AGY` 调用，我将推理服务封装成了 `flashcua serve` 守护进程和配套 Skill（macOS 使用 MLX，Windows / Linux 使用 `llama-server` 加载 GGUF）。实际测试中还做了两处调整：用系统原生调用实现的 `open!"AppName"` 和原子清空输入 `fill!X,Y,"文本"` 替代了早期模拟 `Cmd+Space` 搜索框的做法，避免与输入法或 Raycast 快捷键冲突；遇到 `noop!` 等待帧时直接回退当轮 KV Cache，只保留有效动作轮次。在局域网另一台 **Windows 11 4K 主机**（150% 缩放 + RTX 4080 SUPER，GGUF Vulkan 后端）上测试，单步端到端 **564.6 ms**，点击误差 **1 px**。

### 局限与思考模式

在 33 项桌面与网页回归测试中，`FlashCUA-4B` 通过了 **32/33**。但回到平时使用的 Mac 桌面（已打开竖排标签 Chrome 和聊天页面），让 `4B` 独立从桌面冷启动跑完开头那道 12306 查票任务（`flashcua run "帮我去用 chrome ，用 12306 查一下杭州到北京最快的高铁是哪一辆"`）时，还是暴露出 `3 GB` 小模型的局限：

1. **思考模式的速度与规划权衡**：全程关闭思考（`--think off`）可以保持 **310–360 ms/步**，但遇到 35 趟未排序车次列表时只会直接读第一行，不会先点「历时」排序；全程开启思考（`--think on`）能正确点击排序，单步耗时则会增加到 **900–1,200 ms**。目前守护进程默认使用自适应模式（`--think auto`，可在启动或单次运行时覆盖）：常规步骤不输出思考，只在画面无变化、重复循环或需要读表回答时触发短思考；该步生成动作后，立即将 KV Cache 回退到 `<think>` 之前只写入最终动作，避免思考文本持续占用后续轮次的上下文。
2. **长链路独立执行仍有短板**：和开头一次跑通的 35B 模型相比，单独让 `4B` 跑复杂任务还有三类问题：一是 1.69 万条训练样本全部使用空 `<think></think>`，开启思考后会退回原模型的旧知识分布，甚至把网页默认填好的 `2026-12-28` 改成 2025 年的旧日期；二是动作协议里缺少遇到登录或验证码时请求人工处理的指令，误点「预订」弹出登录框后会继续往账号框里输入 `"12306"`；三是在客户端 `cli.py` 里针对具体现象加 `if/else` 规则（例如检测到未开新标签页就自动补发 `Cmd+T`），很容易误伤「直接在当前页面内搜索」的正常操作。

因此现阶段更稳妥的用法还是配合主 Agent 使用：由 `Codex` 或 `AGY` 负责理解意图、判断是否新开页面以及遇到登录框时交还用户，`FlashCUA-4B` 只执行具体的单步点击、输入或几步之内的短子任务。针对单模型长链路的问题，后续准备在动作协议里加上 `«human!"..."»` 人工接管指令，并用带真实思考链的数据重新训练一版。

## 快速上手

在本地启动 `1–3 GB` 视觉服务并接入 `Codex` / `Claude Code` / `AGY`（16 GB 内存以上建议用 `4B`，8 GB 可选 `0.8B` 或 `2B`）：

```bash
git clone https://github.com/fengye404/flashcua-mlx.git
cd flashcua-mlx
uv venv --python 3.12 && source .venv/bin/activate
uv pip install -e ".[macos]"

# 启动 4B 常驻守护进程（约 3.03 GB 内存，默认 --think auto；Windows/Linux 切 --backend gguf）
flashcua serve --model fengye404/FlashCUA-Qwen3.5-4B-MLX-4bit
```

将仓库内的 `skills/flashcua` 放入 Agent 的 skills 目录后，主 Agent 即可直接调用：

```bash
flashcua open "Steam"
flashcua fill "顶部商店搜索输入框" "梅尔沃放置 2" --enter
flashcua click "安装或开始游戏按钮"
flashcua run "在当前设置窗口向下滚动找到硬件加速开关并开启" --think auto
```

如果需要复现文章开头 `Qwen4-35B-A3B` 的 12306 查票对比（需 64 GB 以上内存），可以运行仓库内的 `python demo_12306.py --headed` 和 `run_benchmarks.py`。

## 参考资料

- **测试环境**：Mac Studio Apple M5 Max（18 核 CPU / 40 核 GPU，128 GiB 统一内存，614 GB/s，macOS 27.2.1）；跨平台测试环境为 Windows 11 4K（RTX 4080 SUPER，`llama-server` Vulkan）与 Ubuntu X11；`mlx 0.33.0` / `mlx-vlm 0.8.6` / `mlx-serve 26.12.6`，测试画面 `1280×736`。
- **代码、数据集与模型权重**：[fengye404/flashcua-mlx](https://github.com/fengye404/flashcua-mlx) · [FlashCUA-GUI-RIL-Dataset（16,879 SFT + 8,706 RL）](https://huggingface.co/datasets/fengye404/FlashCUA-GUI-RIL-Dataset) · [Hugging Face · FlashCUA Collection（0.8B / 2B / 4B 的 BF16、MLX-4bit、GGUF 共 10 个仓库）](https://huggingface.co/collections/fengye404/flashcua-6b3016d916faac3c939ddb0e)
- **相关论文与开源项目**：[FlashCUA 原文（CMU L3 Lab）](https://cmu-l3.github.io/blog/2026/flashcua/) · [Pranjal2041/FlashCUA](https://github.com/Pranjal2041/FlashCUA) · [Pranjal2041/ril](https://github.com/Pranjal2041/ril) · [Qwen4-35B-A3B-oQ4e-mtp](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp) · [mlx-serve](https://github.com/ddalcu/mlx-serve) · [OpenCUA / AgentNet](https://huggingface.co/datasets/cua-lite/OpenCUA) · [ShowUI](https://huggingface.co/datasets/showlab/ShowUI-desktop) · [WaveUI-25k](https://huggingface.co/datasets/agentsea/wave-ui-25k)
