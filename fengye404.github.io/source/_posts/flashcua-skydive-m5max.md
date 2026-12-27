---
title: 如何实现 Skydive 般丝滑的 Computer Use？
typora-root-url: ./flashcua-skydive-m5max
date: 2026-12-24 12:25:00
updated: 2026-12-28 03:35:00
tags:
  - AI
  - CUA
  - FlashCUA
  - 后训练
  - MLX
  - 本地部署
---

OpenAI 的 Skydive 把桌面操作单步延迟压到了几百毫秒（Aim Trainer 平均 504 ms，OSWorld-50 中位 7.98 秒）。12 月 22 日，CMU L3 Lab 开源了 [**FlashCUA**](https://cmu-l3.github.io/blog/2026/flashcua/)：直接沿用开源权重 `Qwen4-35B-A3B`，通过 7 项推理与系统改造，在单张 B300 上跑到了 **约 100 ms/步**（Aim Trainer 219 ms，OSWorld-50 6.36 秒）。

借这套思路，我先在 Mac Studio（M5 Max）上基于 MLX 和 `Qwen4-35B-A3B`（`oQ4e-mtp` 量化）搭了一套本地高速 Computer Use 方案；随后为了让 `Codex`、`Antigravity` 这类日常主力 Agent 也能真正用上这套毫秒级体验，又进一步后训练了一组只占 **1–3 GB 内存** 的 `0.8B / 2B / 4B` 极小视觉模型做成常驻外挂。代码、数据集与全套权重均已开源在 [**fengye404/flashcua-mlx**](https://github.com/fengye404/flashcua-mlx) 与 [**Hugging Face 合集**](https://huggingface.co/collections/fengye404/flashcua-6b3016d916faac3c939ddb0e)。

先看真实 12306 官网 12 步纯视觉查票的 **1× 原速对比**：

<video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:10px;border:1px solid #e2e8f0;margin:14px 0;box-shadow:0 4px 16px rgba(15,23,42,0.06);">
  <source src="/2026/12/24/flashcua-skydive-m5max/demo-12306-compare.mp4" type="video/mp4">
</video>

左屏传统方案跑完 13 步用了 **69.28 秒**（单步从 2.09 s 一路涨到 8.81 s）；右屏 FlashCUA 12 步零失误只用 **12.99 秒**（快 5.3×）。右屏筛完报出 `G32 04:24` 时，左屏刚选完目的地，车次还没加载。

## 传统 Computer-Use Agent 为什么慢？

单步动辄 1.5–5 秒，耗时主要卡在四处：

<video autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:12px;border:1px solid #e2e8f0;margin:14px 0;box-shadow:0 4px 16px rgba(15,23,42,0.05);">
  <source src="/2026/12/24/flashcua-skydive-m5max/anim-single-turn-race.mp4" type="video/mp4">
</video>

1. **抓图与上传**：轮询截整张 1080p PNG 走 HTTP，每步先耗掉 200–400 ms。
2. **多图重复计算**：高清图展开成 900–2,000+ 视觉 token；框架缺少多图前缀缓存时，每轮都会重算历史全部截图，越往后越慢。
3. **JSON 协议太长**：即便关掉 thinking，标准 JSON 工具调用描述一次点击仍要吐 **约 67 token**，占掉大半 Decode 时间。
4. **全链路串行**：截屏、推理、等 JSON 括号闭合、执行点击一步等一步，硬件大量时间在互等。

FlashCUA 原文在单张 B300 + MacBook（1080p）上把单步压到了约 100 ms：

| 阶段 | B300 原文（1080p） | 占比 |
| --- | ---: | ---: |
| 截屏与网络上传 | 约 25 ms | 25% |
| ViT + LLM Prefill | 16 ms + 20 ms | 36% |
| LLM Decode（RIL） | 约 19 ms | 19% |
| 回传与本地执行 | 约 20 ms | 20% |
| **端到端合计** | **约 100 ms** | **100%** |

推理只占 55 ms，外围链路占 45 ms，必须内核与系统一起改。

## FlashCUA 的 7 项工程优化

### 推理层：量化、算子融合与推测解码

Decode 受限于显存带宽：每吐一个 token 都要把激活权重从显存搬一遍。FlashCUA 选用稀疏 MoE 模型 `Qwen4-35B-A3B`（总参数 35B，每 token 仅激活 **3B**），在单卡 B300（8 TB/s 带宽）上叠加三项优化：

1. **NVFP4 混合量化**：路由专家压到 FP4、Attention 走 FP8、敏感层留 BF16，单步权重搬运从约 6 GB 降到 **约 3.7 GB**，同时吃满 B300 6× 的 FP4 Prefill 算力。
2. **Megakernels 算子融合**：把几百个小 CUDA kernel 融合成持久化大 kernel，中间结果留在片上内存，大幅减少 HBM 往返。
3. **MTP 推测解码**：用 `Qwen4-35B-A3B` 原生 MTP 头一次草拟 5 个 token、并行核验 6 个 token，摊薄读权重开销。

三项叠加后，单张 B300 达到 **1,019 tok/s Decode** 与 **约 100K tok/s Prefill**。

### 协议与交互层：RIL、流式执行与行为提示

4. **Reduced Instruction Language（RIL）**：用 `«click!511,413»`、`«type!"Hello">key!return»` 替代 67 token 的 JSON，单步压到 **10 token 内**；服务端预填 `«`，模型首 token 直接输出动作名。
5. **状态机流式执行**：客户端边收 token 边执行，读到 `type!"` 后每来一个字符立刻敲进系统：

<video autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:12px;border:1px solid #e2e8f0;margin:14px 0;box-shadow:0 4px 16px rgba(15,23,42,0.05);">
  <source src="/2026/12/24/flashcua-skydive-m5max/anim-ril-streaming.mp4" type="video/mp4">
</video>

6. **Behavior Prompting**：高频操作下界面刷新常慢于模型（比如按 `Cmd+Space` 呼出 Spotlight 要等约 1 秒）。每帧注入距上次操作的耗时，约定加载中只输出 `«noop!»`，避免模型重复按键把刚弹出的窗口又关掉。

### 传输与调度层：增量传帧、异步流水线与后台压缩

7. **把传输、抓图和历史清理移出主路径**：
   - **增量传帧 + QUIC**：100 ms 内相邻两帧绝大部分像素不变（CMU 实测仅变化 0.49%）。Linux 只发变化块、macOS 推 HEVC 视频流，传输层用持久化 QUIC datagram + 6% 冗余校验替代短连接 HTTP。
   - **异步流水线 + 空闲后台压缩**：每轮塞一张高清图很快撑爆上下文，等到爆窗再停下来清理会直接卡停前台（本机实测停顿 **299 ms**）。把抓图预编码（Pre-ViT）、前台推理和后台低分压缩异步错开，趁点击后界面刷新的空隙分片建好新缓存，到轮次边界花 **0.14 ms** 原子切指针，就能抹平尾延迟尖刺：

<video autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:12px;border:1px solid #e2e8f0;margin:14px 0;box-shadow:0 4px 16px rgba(15,23,42,0.05);">
  <source src="/2026/12/24/flashcua-skydive-m5max/anim-async-swimlane.mp4" type="video/mp4">
</video>

## 第一步：在 Mac Studio 上基于 35B 模型跑通这套方案

FlashCUA 的底层实现绑定在 B300 + CUDA Megakernels 上，Mac 端无法直接照搬，但它的系统思路可以直接迁移到 Apple Silicon 统一内存和 MLX 生态上。本机是 **M5 Max Mac Studio**（18C/40C，128 GiB 统一内存，**614 GB/s** 带宽），带宽约是 B300 的 1/13，但本地省掉了约 45 ms 网络往返，把单步压进 **300–700 ms** 完全可行。

整套方案直接建立在现成 `mlx-vlm` 和 `mlx-serve` 之上，按数据流分成五个模块：

1. **低延迟抓帧**（`browser.py` / `mac_desktop_live.py`）：浏览器场景通过 Playwright 启用 CDP 推送式 `Page.startScreencast`，替代轮询 `captureScreenshot`，点击后拿帧中位数从约 100 ms 降到 **11.5 ms**；在 DOM 连续重绘的页面（如 12306 筛选列表）则等 `2× requestAnimationFrame` 再抓一次快速 JPEG，防止拿到重绘前的旧帧。原生桌面场景用 `screencapture` + CoreGraphics `CGEvent` 驱动真实键鼠。
2. **流式 RIL 解析**（`ril.py`）：用有限状态机逐 token 消费模型输出。服务端预填 `«`（12306 多弹窗场景预填 `动作:`），遇到 `»` 立即停；读到 `type!"` 后每来一个字符立刻调用 `keyboard.insert_text` 或 `CGEvent` 上屏。
3. **多图增量 KV Cache 与低分压缩**（`engine.py`）：模型选用 `oQ4e-mtp` 同款（4/6/8-bit imatrix 混合，Vision/Router 保留 BF16，常驻约 34.7 GB，带 MTP 头）。由于 `mlx-vlm 0.8.6` 默认会在新截图进来时禁用前缀缓存，我们在调用层直接复用它的 `make_prompt_cache` 和底层 `language_model`：系统提示词只预填一次，之后每轮只送当前新图与新文本，并手动累加 3D MRoPE 位置偏移（`local_pos + next_rope_pos`）；上下文变长后把历史截图缩成 `448×256` 重建紧凑缓存。
4. **空闲窗口 Pre-ViT 与后台压缩**（`async_runtime.py`）：点击后界面通常有 150–250 ms 的渲染动画窗口。异步运行时趁这段空闲先跑 `vision_tower` 把下一帧的视觉特征算好，下一轮前台直接合并特征（省掉约 138 ms）；同时把历史压缩拆成「系统提示 + 每次 1 轮低分旧图」的小片塞进空闲缝隙，构建完成后在轮次边界花 **0.14 ms** 切指针，前台来任务随时抢占 GPU。
5. **C++ NAX 与原生 MTP 加速**（`bench_mlx_serve.py`）：Python 层 `mlx-vlm` Decode 约 85 tok/s；换开箱即用的 C++ 后端 `mlx-serve 26.12.6` 吃满 M5 NAX 后升到 118 tok/s，加上 `--mtp` 进一步拉到 **195–200 tok/s**（10 token RIL Decode 仅 55–56 ms）。

### 三项端到端对比

![Mac Studio M5 Max 本地实测总览：传统方案 vs FlashCUA 优化](./cua-before-after.png)

除开头的 12306 实录外，另两段 1× 原速实测：

**Aim Trainer 10 目标点靶**（均 10/10 命中；左 **41.22 s** vs 右 `mlx-serve` MTP **5.43 s**，快 7.6×）：

<video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:10px;border:1px solid #e2e8f0;margin:12px 0;box-shadow:0 4px 16px rgba(15,23,42,0.05);">
  <source src="/2026/12/24/flashcua-skydive-m5max/demo-aim-compare.mp4" type="video/mp4">
</video>

**长文本输入**（左 JSON 整包等 **2.52 s** 一次性贴出；右 RIL+MTP **0.24 s 首字上屏**，**1.17 s** 全部写完）：

<video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:10px;border:1px solid #e2e8f0;margin:12px 0;box-shadow:0 4px 16px rgba(15,23,42,0.05);">
  <source src="/2026/12/24/flashcua-skydive-m5max/demo-typing-compare.mp4" type="video/mp4">
</video>

### 拆解实测：协议、MTP 与分辨率

Aim Trainer 15 目标中位数（全 15/15 命中，误差 1–5 px，常驻内存 34.7 GB）：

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

核心结论：
- **RIL 砍掉 7.4× Decode**：同分辨率下 67 tok JSON 换 10 tok RIL，Decode 从 960.9 ms 降到 129.4 ms，整轮快 2.2×，且零括号缺失。
- **M5 NAX + 原生 MTP 跑出 200 tok/s**：Python 层 `mlx-vlm` 约 85 t/s（Python 侧 MTP 缺融合核验，短指令加速有限）；换 C++ `mlx-serve` 关 MTP 到 118 t/s，开原生 MTP 再降 40% 到 **55–56 ms**（195–200 t/s）。
- **进程内省掉 HTTP 开销**：同 1280×736 下 `mlx-serve` 多了 JPEG/base64 编解码，总耗时（733 ms）反比进程内 `mlx-vlm`（690 ms）略慢。

### 多轮 KV 缓存修复与异步调度

传统方案越跑越慢，根因在 `mlx_vlm/generate/dispatch.py` 第 1018 行：

```python
if (
    0 < prefix_len < input_ids.shape[1]
    and _apc_suffix_is_text_only(prefix_len)
):
```

只要新轮次带图片，`_apc_suffix_is_text_only` 就返回 `False` 并直接禁用前缀缓存，导致每轮重算全部历史截图。在调用层补上增量多模态缓存（按轮送新图 + 偏移 3D MRoPE 位置编码）后，8 轮耗时走平；第 4 轮后把旧图压成 `448×256`，上下文从 **3,883 缩到 364 token**（10.7×）：

![多轮连续截图耗时曲线（1280×736，Qwen4-35B-A3B）](./multiturn-kv-scaling.png)

再叠加异步流水线与空闲后台压缩（16 轮 `1280×736`，每轮留 220 ms UI 稳定窗口，第 6、12 轮压缩）：

| 调度模式（16 轮，全 16/16 命中） | 前台 p50 | 前台 p95 | 压缩前台停顿 | 16 轮总耗时 |
| --- | ---: | ---: | ---: | ---: |
| 同步串行 + 同步压缩 | 709.0 ms | 1,026.9 ms | 299.4 / 298.6 ms | 15.27 s |
| 异步预编码 + 同步压缩 | **547.2 ms** | 856.4 ms | 298.1 / 298.6 ms | 12.87 s |
| **异步预编码 + 空闲后台压缩** | **547.7 ms** | **635.9 ms（-38.1%）** | **0.142 / 0.124 ms** | **12.36 s（-19.1%）** |

### 35B 实验踩出的四个细节与纯工程边界

1. **高密度中文界面要保原生分辨率**：大靶心缩到 `640×384` 照样全中，但 12306 的 13×13 px 复选框和小字弹窗缩到 `960×544` 后，6 个目标控件命中率直接从 **6/6 掉到 0/6**；保留原生 `1280×736` 则 **6/6 一次点中**。
2. **相似弹窗切换易串位**：12306 的「出发地」和「目的地」弹窗长得一样（只右移 220 px），连续纯数字历史 `«click!x,y»` 容易让模型点回旧坐标。把回复预填为 `动作:`、在 `«` 前吐 2–3 字标签（如 `动作:选北京 «click!449,348»`，仅多约 25 ms），12 步全程零失误。
3. **投机 Pre-ViT 要防过期帧**：点击后若在 `mouseup` 重绘完成前就预编码，会把过渡帧送进 ViT，命中率掉到 13/16；加像素哈希变化检测与提交前失效校验后，命中率回到 16/16。
4. **行为提示防抢跑**：1.8 秒延迟表单实测中，关闭耗时提示时模型第 0.06 秒就会误判退出，开启耗时注入 + `noop!` 后连续等 4 帧顺利提交。

![OSWorld-50 成功率与单任务中位耗时对比（来源：CMU FlashCUA）](./osworld50-pareto.jpg)

不改模型权重只做系统优化，到这里也摸到了天花板：OSWorld-50 上 `Qwen4-35B-A3B` 耗时压到了 6.36 秒，成功率（75.8%）仍受模型原生能力限制；而在本机 M5 Max 上，Decode 压到 55 ms 后，80% 以上耗时都卡在 ViT 和 920 个视觉 token 的 Prefill 上。

## 第二步：从实验走向日常，给 Codex / AGY 外挂一颗极小视觉模型

35B 方案在实验脚本里跑出 12.99 秒很过瘾，但跑通之后我马上开始琢磨另一件事：**怎么让自己平时干活真的用上这套丝滑体验，别让它只停在实验 Demo 里？**

平时写代码、跑任务，主力基本都是 `Codex`、`Antigravity`（AGY）或者 `Claude Code` 这些现成 Agent。一开始最自然的想法是：写一个纯工程的高速截屏 + 键鼠操控 CLI（甚至用纯 Rust 写了一版零依赖单二进制去直连 CDP 和 macOS 底层事件），挂给 `Codex` 或 `AGY` 当工具调用不就行了？

真接上去试了一下就发现，**只挂纯工程 CLI 根本提不了多少效**。回看前面 FlashCUA 之所以能快到几百毫秒，核心加速项——预填 `«` 吐 10 token RIL、逐字符流式上屏、进程内多图增量 KV 缓存、空闲窗口提前跑 ViT——**全都得和视觉模型自身的推理循环高度耦合**。如果只把外围截屏和点击做成 CLI 交给云端主 Agent，每点一下还是得截张大图传上云端、走一遍上千视觉 token 的预填和 JSON 工具往返，单步照样退回 2–5 秒。反过来，如果为了本地耦合推理在后台全天挂一颗 **34.7 GB** 的 `Qwen4-35B-A3B`，16/32 GB 的 MacBook 根本跑不起来，128 GB 的机器长期占掉四分之一内存也很肉疼。

顺着这个约束往下想，方向一下就清楚了：**能不能在本地外挂一颗非常小（只占 1–3 GB 内存）的多模态模型？** 让 `Codex` / `AGY` 继续当大脑，把必须和模型紧耦合的「抓帧 + 增量 KV + RIL 毫秒级动作闭环」塞进这颗常驻小模型里。下面就是这几天围绕这个想法做的一系列实验。

### 现成小模型摸底：速度天生够快，差在协议与多步状态

动手训练前，我先把社区里 0.8B 到 9B 的 6 款 4-bit 多模态小模型拉下来摸了个底（`1280×736` 原生分辨率，测 24 题高密度控件定位和 8 局含加载等待的多步表单工作流）：

| 模型（4-bit 量化） | 常驻内存 | 单步耗时 | 原生 JSON 定位 (24题) | RIL 指令定位 (24题) | 多步表单工作流 (8局) |
| --- | ---: | ---: | --- | --- | --- |
| `Qwen3.5-0.8B`（通用） | 0.63 GB | 102 ms | 5/24 (20.8%) | 2/24 (8.3%) | 0/8 |
| `Holo-3.1-0.8B`（GUI 专训） | 1.30 GB | 99 ms | **23/24 (95.8%)** | 5/24 (20.8%) | 0/8 |
| `Qwen3.5-2B`（通用） | 1.72 GB | 192 ms | 11/24 (45.8%) | 4/24 (16.7%) | 0/8 |
| `Qwen3.5-4B`（通用） | 3.03 GB | 388 ms | 22/24 (91.7%) | 14/24 (58.3%) | 6/8 |
| `Holo-3.1-4B`（GUI 专训） | 6.18 GB | 404 ms | 20/24 (83.3%) | 15/24 (62.5%) | 0/8 |
| `Qwen3.5-9B`（通用） | 9.10 GB | 510 ms | 21/24 (87.5%) | 19/24 (79.2%) | 6/8 |

结论很直接：小模型连 Prefill 瓶颈都顺带解掉了（`0.8B` 单步约 100 ms，`2B` 约 190 ms，`4B` 约 320 ms），但**没一个能直接拿来用**——通用小模型不认识 `«click!X,Y»` 紧凑语法；现成 GUI 专训模型（如 `Holo-3.1-0.8B`）虽然单轮 JSON 点得很准（`23/24`），但权重死绑在单轮模板上，进了多步闭环既不会输出 `noop!` 等加载，也不会输出 `done!` 停手，8 局全挂。共用一套原生分辨率 ViT 的 `Qwen3.5`（`0.8B / 2B / 4B`）底子最好，只要做针对性的 RIL 后训练就能顶上来。

### 清洗 1.69 万条跨系统全动作数据与两阶段后训练

第一版实验图省事，只拿几千条已打开网页上的 `{click!, type!, noop!, done!}` 样本微调了一轮。跑离线网页表单挺顺，结果回到自己终端敲了一句 `flashcua run "帮我打开 steam，下载梅尔沃放置 2"`，当时屏幕停在全屏黑色终端上，模型看了一眼直接吐出 `«noop!»` 原地卡死——训练集开局全摆好了目标网页，它根本没见过怎么从陌生桌面冷启动开软件，也不会滚轮、拖拽和快捷键。

于是我把 `OpenCUA` 跨系统（macOS / Windows / Ubuntu）人类真实桌面录屏、`WaveUI` / `ShowUI` 密集小控件，以及冷启动唤起应用（`open!`）、清空重填（`fill!`）、滚轮、拖拽、右键、关弹窗和点偏纠错轨迹合在一起，清洗并开源了 [**FlashCUA-GUI-RIL-Dataset**](https://huggingface.co/datasets/fengye404/FlashCUA-GUI-RIL-Dataset)（**16,879 条**监督样本 + **8,706 道**强化学习题）。合并时重点卡了死规矩：剔除小于 4 px 或同名多框的歧义样本、全部重投影到 `0..999` 画框肉眼抽检、把多轮历史帧同步缩成 `448×256` 对齐推理侧的后台压缩分布，并做全量子串扫描确保和评测场景零重叠：

![FlashCUA-GUI-RIL-Dataset 跨系统真实轨迹 0..999 坐标与动作叠框抽检（Ubuntu / Windows / macOS）](./dataset-opencua-audit.jpg)

接着用 Google Colab 云端 A100 配合本机 M5 Max，对 `0.8B / 2B / 4B` 跑了同一套两阶段后训练：

1. **第一阶段监督微调（SFT）**：放开视觉投影层与语言层 LoRA，先把全套 RIL 紧凑动作语法和跨系统状态转移教会。
2. **第二阶段在线打靶强化学习（GRPO）**：单靠交叉熵训练坐标有个硬伤——按钮中心在 `500` 时，预测 `498`（点在正中间）和 `198`（偏出半屏）在百位字符上同样算错一个 token，且模仿学习压不住半路提前吐 `done!`。第二阶段让模型对同一画面实时采样多组候选动作，直接按落点到控件中心的连续像素距离给平滑几何奖励，对未完成抢跑 `done!` 给重罚，同时去掉序列长度归一化防止模型多吐废话，把生成长度锁在 9–10 个 token：

![三档小模型两阶段训练收敛曲线（0.8B / 2B / 4B）](./multimodel-training-curves.png)

导出时顺手踩平了两个实操小坑：一是在 FP32 单精度下合并 LoRA 权重再量化（防止 `bfloat16` 精度步长把小学习率微调增量四舍五入抹零）；二是把 `4B` 庞大的词表嵌入层一并做 4-bit 分组量化、只留视觉塔 BF16，零精度损失把常驻内存压在 **3.03 GB**，一口气导出了 `0.8B / 2B / 4B` × `{BF16, MLX-4bit, GGUF}` 共 9 个模型仓库。

### 三档小模型实测与跨平台 `flashcua` 守护进程

先看同样 **3.03 GB 内存（4-bit 量化）** 下，`Qwen3.5-4B` 后训练前后的桌面多步闭环 **1× 原速对比**：

<video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:10px;border:1px solid #e2e8f0;margin:14px 0;box-shadow:0 4px 16px rgba(15,23,42,0.06);">
  <source src="/2026/12/24/flashcua-skydive-m5max/demo-4b-desktop-compare.mp4" type="video/mp4">
</video>

左侧未后训练的 `Qwen3.5-4B` 点偏特卖弹窗后连续输出 `«noop!»` 卡死；右侧后训练后的 `FlashCUA-4B` 以中位 **355 ms/步** 连续完成唤起 Steam、关弹窗、清空旧词搜索「梅尔沃放置 2」、滚轮下翻与点击安装，7 步 **8.04 秒**跑通。

把三档小模型和前面的 `35B` 放在同一套 `1280×736` 纯视觉基准上同台对比：

![FlashCUA 小模型实测对比：0.8B / 2B / 4B vs 35B](./multimodel-size-ladder.png)

- **`FlashCUA-0.8B`（0.99 GB，111 ms/步）**：单步定位从原版 `2/24` 直接拉满到 **24/24**（中位误差 2.3 px），10 连击点靶只需 **1.78 秒**（比 35B 快 3 倍）。多步记忆弱，适合极低内存下专职做 `flashcua click` 单步点击反射。
- **`FlashCUA-2B`（2.45 GB，218 ms/步）**：单步定位 `24/24`（误差 1.7 px），包含开软件、滚轮、拖拽、快捷键的 24 题全动作桌面拿到 **20/24**（83.3%）。
- **`FlashCUA-4B`（3.03 GB，322 ms/步）**：常驻主力档。内存只有 35B 的 **1/11**、进程内单步快 **2.1 倍**，单步定位 `24/24`、多步表单 `8/8`、全动作桌面 `21/24`（87.5%）。

为了方便 `Codex` 和 `AGY` 随时调用，我把这套模型包成了常驻后台 `flashcua serve` 与配套 Skill（macOS 走 MLX，Windows / Linux 走 `llama-server` GGUF）。真机打磨时专门用跨平台原生 `open!"AppName"` 和 `fill!X,Y,"文本"` 换掉了早期按 `Cmd+Space` 呼出搜索栏的做法（避免和用户的输入法或 Raycast 快捷键打架），并把 `noop!` 等待帧做成无痕 KV 回滚；在局域网另一台 **Windows 11 4K 真机**（150% 缩放 + RTX 4080 SUPER 跑 GGUF Vulkan）上实测，端到端 **564.6 ms** 点击落点误差仅 **1 px**。

### 真实桌面踩坑：3 GB 小模型的能力边界与 `<think>` 权衡

在 33 项桌面与网页回归测试里，`FlashCUA-4B` 过了 **32/33**。但当我回到平时干活的真实 Mac 桌面上（开着竖排标签 Chrome 和聊天网页），直接把文章开头那道 12306 查票题从桌面冷启动甩给单颗 `4B` 独立跑 20 步（`flashcua run "帮我去用 chrome ，用 12306 查一下杭州到北京最快的高铁是哪一辆"`），立刻撞出了 `3 GB` 小模型的真实边界：

1. **开与不开 `<think>` 是速度与读表规划的直接权衡**：全程锁死 0 思考（`--think off`）能保住 **310–360 ms** 极速，但面对 35 趟未排序车次表只会念首屏第一行，不会主动点「历时」排序；开思考（`--think on`）能算对排序，单步却慢到 **900–1,200 ms**。最后我们在守护进程里默认采用「常态 0 思考 + 画面受阻/读表自适应短思考」（`--think auto`，支持启动与运行时覆盖），并做了**思考草稿阅后即焚**——当步推理完立刻把 KV 指针回退掉 `<think>` 草稿，只留干净动作进历史，防止长链路上下文膨胀。
2. **全量空思考数据把推理训退化了，且缺人工接管边界**：对比开头 35B 一把通关，单颗 `4B` 在真实脏桌面上暴露出三个硬伤：一是 1.69 万条训练数据全用了空 `<think></think>`，打开思考后退回旧预训练分布，看到默认填好的 `2026-12-28` 竟按 2025 旧记忆主动改成过期日期；二是动作词表缺「登录 / 验证码」人工交接边界，误点「预订」弹出登录框后不知道关掉或停下喊人，反而往账号框盲敲 `"12306"`；三是试图在客户端 `cli.py` 里针对单个现象写 `if/else` 补丁（比如没开新标签页就强行改发 `Cmd+T`），修好一个案例立刻误伤「就在当前打开网页里搜索」的场景，永远修不完。

这几轮实验跑下来，定位就非常踏实了：**现阶段最舒服的落地姿势，正好回到我们最初的设想——让 `Codex` / `AGY` 当大脑，本地 `3 GB` 的 `FlashCUA-4B` 当 `300 ms` 极速视觉小手**，主 Agent 负责意图判断、保护用户工作现场和遇到登录框拍板，只把明确的原子视觉操作或短闭环子任务下放给 `flashcua`；至于单颗 `4B` 独立长链路的上限，下一步再从协议层补上 `«human!"需人工介入"»` 原语并做真 CoT 混合重训去解。

## 快速上手

日常给 `Codex` / `Claude Code` / `AGY` 挂本地 `1–3 GB` 视觉服务（16 GB Mac 推荐常驻 `4B`，8 GB 可选 `0.8B` / `2B`）：

```bash
git clone https://github.com/fengye404/flashcua-mlx.git
cd flashcua-mlx
uv venv --python 3.12 && source .venv/bin/activate
uv pip install -e ".[macos]"

# 启动 4B 常驻守护进程（约 3.03 GB 内存，默认 --think auto；Windows/Linux 切 --backend gguf）
flashcua serve --model fengye404/FlashCUA-Qwen3.5-4B-MLX-4bit
```

把仓库内的 `skills/flashcua` 装进 Agent 的 skills 目录后，主 Agent 即可直接调用：

```bash
flashcua open "Steam"
flashcua fill "顶部商店搜索输入框" "梅尔沃放置 2" --enter
flashcua click "安装或开始游戏按钮"
flashcua run "在当前设置窗口向下滚动找到硬件加速开关并开启" --think auto
```

如果机器有 64 GB 以上内存，想复现文章开头 `Qwen4-35B-A3B` 的 12306 实时查票与 `run_benchmarks.py` 拆解对比，直接运行 `python demo_12306.py --headed` 即可。

## 附：测试环境、开源仓库与参考资料

- **环境**：Mac Studio Apple M5 Max（18C/40C，128 GiB，614 GB/s，macOS 27.2.1）；跨平台核验为 Windows 11 4K（RTX 4080 SUPER，`llama-server` Vulkan）与 Ubuntu X11；`mlx 0.33.0` / `mlx-vlm 0.8.6` / `mlx-serve 26.12.6`，画面 `1280×736`。
- **代码、数据集与三档模型合集**：[fengye404/flashcua-mlx](https://github.com/fengye404/flashcua-mlx) · [FlashCUA-GUI-RIL-Dataset（16,879 SFT + 8,706 RL）](https://huggingface.co/datasets/fengye404/FlashCUA-GUI-RIL-Dataset) · [Hugging Face · FlashCUA Collection（0.8B / 2B / 4B 的 BF16、MLX-4bit、GGUF 共 10 个仓库）](https://huggingface.co/collections/fengye404/flashcua-6b3016d916faac3c939ddb0e)
- **参考**：[FlashCUA 原文（CMU L3 Lab）](https://cmu-l3.github.io/blog/2026/flashcua/) · [Pranjal2041/FlashCUA](https://github.com/Pranjal2041/FlashCUA) · [Pranjal2041/ril](https://github.com/Pranjal2041/ril) · [Qwen4-35B-A3B-oQ4e-mtp](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp) · [mlx-serve](https://github.com/ddalcu/mlx-serve) · [OpenCUA / AgentNet](https://huggingface.co/datasets/cua-lite/OpenCUA) · [ShowUI](https://huggingface.co/datasets/showlab/ShowUI-desktop) · [WaveUI-25k](https://huggingface.co/datasets/agentsea/wave-ui-25k)
