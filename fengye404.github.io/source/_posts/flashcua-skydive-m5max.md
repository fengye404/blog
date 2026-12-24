---
title: 为什么 Skydive 这么快？FlashCUA 的探索与 Mac Studio 本地复现
typora-root-url: ./flashcua-skydive-m5max
date: 2026-12-24 12:25:00
tags:
  - AI
  - CUA
  - FlashCUA
  - MLX
  - 本地部署
---

前段时间 OpenAI 在 macOS 版 ChatGPT 桌面端上线了实时桌面操作功能 **Skydive**。以前多数 Computer-Use Agent（CUA，计算机操作智能体）执行一步操作要等 3 到 5 秒，跑完一个十几步的任务动辄一两分钟。Skydive 把单步延迟压到了几百毫秒量级：在 Human Benchmark Aim Trainer（视觉点靶测试）上做到平均 **504 ms** 点击一个目标，OSWorld-50 的单任务中位耗时降到 **7.98 秒**。

12 月 22 日，CMU L3 Lab（Pranjal Aggarwal 和 Sean Welleck）开源了 **[FlashCUA](https://cmu-l3.github.io/blog/2026/flashcua/)**。他们没有重新训练模型，只靠 7 项系统与推理工程改造，把开源多模态模型 `Qwen4-35B-A3B` 在单张 NVIDIA B300 上跑到了 **~100 ms 单轮端到端延迟**，Aim Trainer 平均 **219 ms/目标**，OSWorld-50 中位耗时 **6.36 秒**。

这篇文章分两部分：前面拆解传统 CUA 的耗时瓶颈和 FlashCUA 的 7 项具体做法；后面在我的 128G 统一内存 **M5 Max Mac Studio** 上用 Apple Silicon 原生 MLX 从零复现一套本地版 FlashCUA，并用三段 1× 原速同屏录屏和消融数据对比「传统 Computer Use 基线」与「FlashCUA 完整优化」的实际差距。

## 1. 传统 CUA 为什么这么慢？

先算一笔基础账，看看推理本身的下限在哪里：

- 如果模型每秒生成 100 个 token，输出 1 个 token 的动作只需要 **10 ms**；
- 如果 Prefill 吞吐在 20,000 tok/s，一张编码成 200 token 的截图只需要 **10 ms**；
- 两者相加 20 ms，远快于人类约 200 ms 的视觉反应时间。

现实里传统 CUA 之所以一步要花 3 到 5 秒，主要卡在链路上的四个环节，下图把传统串行链路和 FlashCUA 的 100 ms 链路放在一起对比：

![传统 Computer Use 与 FlashCUA 链路对比](./cua-bottleneck-pipeline.png)

逐段看耗时去向：

1. **抓图与传输开销大**：轮询截整张 1080p PNG 再走 HTTP 上传，一轮光截屏和网络往返就消耗 200–400 ms。
2. **视觉输入太重且多轮重算**：一张 1080p 截图默认展开成 2,000+ 个视觉 token；如果推理框架不支持多图前缀缓存，第 N 轮会把历史上所有截图再过一遍 ViT 和 Prefill，耗时随轮次线性上涨。
3. **输出协议冗长**：即便关掉长思维链（thinking），标准 JSON 工具调用为了描述一次点击，也要输出几十个字段名、引号和括号（实测约 **60–70 token**）。哪怕模型跑到 100 tok/s，光吐出这串包装文本就要 600–700 ms。
4. **整条链路串行阻塞**：截屏、上传、ViT、Prefill、等整段 JSON 闭合、回传、执行点击，每一步都必须等上一步完全结束，CPU、网卡和 GPU 在大量时间里相互干等。

FlashCUA 原文给出了单张 B300 + MacBook 客户端（1080p 画面）实测的 100 ms 耗时拆解：

| 阶段 | FlashCUA 原文（1× B300, 1080p） | 占比 |
| --- | ---: | ---: |
| 截屏与网络上传 | ~25 ms | 25% |
| ViT 视觉编码 | 16 ms | 16% |
| LLM Prefill | 20 ms | 20% |
| LLM Decode（RIL 短动作） | ~19 ms | 19% |
| 指令回传与本地执行 | ~20 ms | 20% |
| **端到端单轮合计** | **~100 ms** | **100%** |

模型推理（ViT + Prefill + Decode）合计 55 ms，其余 45 ms 在抓图、网络与本地执行上。要做到实时响应，推理内核和外围系统必须一起改。

## 2. FlashCUA 的 7 项工程优化

FlashCUA 的 7 项优化按作用位置分成三层：推理层、协议与交互层、传输与上下文调度层。

### 2.1 推理层：量化、算子融合与推测解码

大模型 Decode 阶段受限于显存带宽（memory-bandwidth bound）：每生成一个 token，GPU 都要把当前激活的权重从显存读到计算单元里做一次计算，搬运字节数直接决定吞吐上限。

FlashCUA 选用 `Qwen4-35B-A3B`——总参数 35B，但属于稀疏 MoE（混合专家）架构，每个 token 只激活约 **3B 参数**。在单张 B300（8 TB/s HBM 带宽）上，它叠加了三项优化：

1. **NVFP4 混合量化**：BF16 下 3B 激活参数每步要读约 6 GB 权重，理论上限 8,000 / 6 ≈ 1,330 tok/s。换成 `RadixArk/Qwen4-35B-A3B-NVFP4` 后，路由专家压到 4-bit（FP4），Attention 走 FP8，LM Head 等敏感层留 BF16，单步权重读取降到约 **3.7 GB**，理论 Decode 上限推到 2,000 tok/s 以上；B300 的 FP4 算力（13.5 PFLOPS）是 BF16（2.25 PFLOPS）的 6 倍，同时拉高了图片 Prefill 速度。
2. **Megakernels（算子融合）**：常规推理引擎把一次前向传播拆成几百个小 CUDA kernel，中间激活值反复读写 HBM，加上 kernel 启动开销，单 token Decode 实际只有 200–250 tok/s。Megakernels 把多层计算融合成持久化大 kernel，中间数据留在片上内存，大幅提高有效带宽利用率。
3. **推测解码（MTP / DFlash2）**：瓶颈在读权重而不在算矩阵，一次并行验证 6–8 个候选 token 可以摊薄权重读取和 kernel 启动成本。`Qwen4-35B-A3B` 原生带 MTP（Multi-Token Prediction）头，单次草拟 5 个候选 token，配合自定义验证 kernel 一次核验 6 个 token。

三项叠加后，单张 B300 上的 `Qwen4-35B-A3B` 达到了 **1,019 tok/s Decode** 与 **~100K tok/s Prefill**。

### 2.2 协议与交互层：RIL、流式执行与行为提示

模型算快之后，输出格式和交互节奏会立刻成为新的瓶颈。

4. **极简动作语言 RIL（Real-time Interaction Language）**：把 50–70 token 的 JSON 工具调用替换成紧凑语法，点击写成 `«click!511,413»`，输入再回车写成 `«type!"Hello">key!return»`，单步动作压到 **10 个 token 以内**。推理时服务端把助手回复前缀直接预填到 `«`，模型输出的第一个 token 就是动作名。
5. **流式动作执行（Streaming Actions）**：普通 JSON 必须等末尾花括号闭合才能解析。FlashCUA 在客户端放了一个状态机流式解析器（Python `ril.py` / Swift `Ril.swift`）：一旦读到 `type!"`，后面每收到一个 token 就直接把字符敲进系统，不需要等整段文字生成完。

下面这张动图演示了同样输入一句话时，传统 JSON 整包等待和 RIL 流式执行的区别：

![传统 JSON 整包等待 vs FlashCUA RIL 流式执行](./ril-vs-json-streaming.gif)

6. **行为提示（Behavior Prompting）**：延迟降到百毫秒级后，会出现 Agent 动作比系统 UI 刷新更快的情况。例如在 macOS 按 `Cmd+Space` 呼出 Spotlight 大约需要 1 秒，10 FPS 下模型会连续看到 10 帧 Spotlight 还没弹出的画面；未经高频环境训练的模型容易误以为没点中而重复按键，把刚弹出来的窗口又关掉。FlashCUA 在每帧消息里注入距上次操作的耗时，并在系统提示词里约定：界面加载中时只输出 `«noop!»` 等待。

### 2.3 传输与上下文层：增量传帧、异步流水线与空闲窗口压缩

7. **把网络、硬件等待和历史清理从主路径里挪出去**：
   - **增量传输与 QUIC**：高频操作下相邻两帧绝大多数像素不变。下面这张来自 CMU FlashCUA 原文的对比图非常直观：100 ms 间隔内画面实际变化的区域仅占 **0.49%**。Linux 端只发变化 tile，macOS 端推 HEVC 视频流；传输层改用持久化 **QUIC datagram** + 6% Reed-Solomon 前向纠错替代短连接 HTTP，启动前探测多机 RTT 选延迟最低的节点。

![连续两帧间画面变化区域仅占 0.49%（来源：CMU FlashCUA）](./tile-delta-diff.jpg)

   - **三泳道异步流水线（Pipelining）**：抓图在 CPU、传输走网卡、ViT 与推理在 GPU，可以并行重叠。上一帧还在 Decode 或执行点击时，下一帧已经在抓图和预处理。
   - **空闲窗口提前压缩（Ahead-of-Time Compaction）**：每轮塞进一张高清图，十几轮就会把上下文撑满。如果等到爆窗再停下来清理，前台会明显卡顿。FlashCUA 趁动作后的 UI 空闲窗口，在后台把旧截图缩成低分辨率（如 `448×256`，视觉 token 减少约 8–10 倍）提前建好一份影子 KV Cache，到轮次边界直接原子切换指针：

![多轮截图上下文管理：全量重算 vs 增量 KV + 空闲窗口影子 AoT 压缩](./kv-aot-compaction.gif)

## 3. Mac Studio M5 Max 128G 本地复现环境

看完论文方案，下一步是在手头这台 128G 统一内存的 **M5 Max Mac Studio**（18 核 CPU / 40 核 GPU / 614 GB/s 带宽）上用 Apple Silicon 原生 MLX 完整复现一遍，看看离开 8 TB/s 带宽的 B300 后实际能跑到什么水平。

### 3.1 硬件天花板对照

| 对比项 | FlashCUA 原文（远程 1× B300） | 本机 Mac Studio（Apple M5 Max） | 工程影响 |
| --- | --- | --- | --- |
| 显存 / 统一内存 | HBM（单卡远程） | 128 GiB 统一内存 | 装下 35B MoE + 视觉 + MTP + 历史 KV 绰绰有余 |
| 内存带宽 | **8,000 GB/s** | **614 GB/s** | 带宽差约 **13×**，决定 Decode 物理上限 |
| 计算形态 | CUDA + TensorCore FP4 | Metal 4 + M5 NAX 神经加速器 | 需用 MLX 原生量化与融合内核 |
| 网络往返 | ~40–45 ms | **0 ms**（本机闭环） | 省掉跨网传输与 QUIC 编解码 |

按 `Qwen4-35B-A3B` 约 3B 激活参数、4/8-bit 混合量化有效位宽约 4.8 bit 算，单步权重与状态搬运在 2–3 GB 量级。614 GB/s 带宽下纯 Decode 上限大约在 **150–250 tok/s**，本地肯定做不到 B300 的 100 ms；但省掉 45 ms 网络开销后，把协议、多轮 KV 缓存和融合算子做对，单步压进 **300–600 ms** 是可行的。

### 3.2 量化与双引擎选型

模型采用与原文同款的 `Qwen4-35B-A3B`。对比 Hugging Face 上几个主流 MLX 量化包后，最终选了 `mlx-community/Qwen4-35B-A3B-oQ4e-mtp` 同款权重：

| 量化版本 | 策略与有效位宽 | 磁盘体积 | 视觉 / MTP | 选型判断 |
| --- | --- | ---: | --- | --- |
| **`oQ4e-mtp`**（oMLX 团队） | imatrix 混合 4/6/8-bit（路由专家 4b-g64，Attention/共享专家/MTP 8b，Vision/Router BF16，等效 4.80 bpw） | 35.2 GB | 均有 | **本次选用**：精度分层与原文 NVFP4+FP8+BF16 对齐，速度与定位精度最均衡 |
| `unsloth/Qwen4-35B-A3B-MLX-4bit` | 动态混合 4/5/8-bit | 35.5 GB | 均有 | 精度接近，但需额外补丁加载 |
| `oQ8e-mtp` / `ddalcu 8bit` | 全 8-bit affine + Vision BF16 | 61–62 GB | 均有 | 128G 装得下，但单步读权重多 1.6× 以上，实时场景偏慢 |
| `lmstudio-community 4bit` | 常规 4-bit（无 imatrix） | 32.2 GB | 均有 | 精度弱于前两者 |

推理侧使用同一份权重搭建了两套独立 MLX 引擎（测试期间关闭后台其他本地推理服务，避免 GPU 和带宽争抢）：

1. **进程内增量引擎（`engine.py` / `async_runtime.py`，基于 `mlx-vlm 0.8.6` + `mlx 0.33.0`）**：直接调用底层 `vision_tower` 和 `language_model`，不经过 HTTP 序列化，自己接管多轮增量 KV Cache、3D MRoPE 位置偏移、投机 Pre-ViT 和空闲窗口影子 AoT 压缩。
2. **`mlx-serve 26.12.6`（C++ / Metal 4 + M5 NAX + 原生 MTP）**：支持 `qwen4_moe` 和 M5 NAX 融合 MoE 算子，并且默认启用原生 MTP 推测解码，用来对比 C++ 融合内核 + MTP 相比 Python `mlx-vlm` 的加速幅度。

### 3.3 抓图优化

所有实验用 Playwright 驱动本机 Google Chrome（`1280×736` 视口），不读取任何 DOM 或无障碍树，纯靠截图操作。

抓图环节先遇到一个明显瓶颈：调用 CDP 的 `Page.captureScreenshot` 轮询截屏，每次点击后截图解码中位数要 **~100 ms**（Chrome 会等下一次合成周期）；改用推送式的 **`Page.startScreencast`** 让 Chrome 渲染完帧主动推送，点击后拿到新帧的中位耗时降到了 **11.5 ms**。

> 本地工程里也配套写了基于 macOS `screencapture` + Quartz `CGEvent` 的真实桌面控制脚本 `mac_desktop_live.py`，给终端开启“录屏与辅助功能”权限后可直接接管桌面应用；本文以下全部定量数据和录屏都在本机 Chrome 中完成，保证可复现。

## 4. 本地实测：传统 Computer Use vs FlashCUA 完整优化

### 4.1 端到端体感对比（三段 1× 原速同屏录屏）

先不拆单项，直接看**同一台 M5 Max + 同一份 `Qwen4-35B-A3B` 权重**下，「传统 Computer Use 基线」（1280×736 轮询截屏 + 67 tok 标准 JSON 工具调用 + `mlx-vlm` 默认多轮缓存 + 整包等待执行）对比「FlashCUA 完整优化」（Screencast 推流 + RIL 紧凑/复合流式协议 + 增量多模态 KV + M5 NAX / MTP + 分辨率优化）在三个真实任务上的端到端总耗时：

![Mac Studio M5 Max 本地实测总览：传统 Computer Use 基线 vs FlashCUA 完整优化](./cua-before-after.png)

下面三段录屏均为 **1× 原速真实录制**（无倍速剪辑，右上角时钟为浏览器 `requestAnimationFrame` 实时计时，两屏严格按第 1 帧对齐启动）。

#### 录屏 1：12 步复杂真实网页任务（TodoMVC React 应用，纯视觉零 DOM）

任务直接打开线上 React TodoMVC（`https://todomvc.com/examples/react/dist/`），不传任何 HTML/DOM，纯靠视觉截图连续完成 8 项要求（共 12–13 步交互）：
1. 点击输入框，依次输入并回车添加 4 条待办（`Benchmark Qwen4 RIL`、`Test M5 Max MTP`、`Record CUA Demo`、`Publish Blog Post`）；
2. 分别精准点击前两条待办左侧的圆形勾选框标记完成；
3. 依次点击底部 `Active` 筛选 → `Completed` 筛选 → 右下角 `Clear completed` 清空已完成项 → 切回 `All` 视图；
4. 核对页面剩余 `2 items left`，输出剩余两条任务名称并结束。

<video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:8px;border:1px solid #e2e8f0;margin:12px 0;">
  <source src="/2026/12/24/flashcua-skydive-m5max/demo-complex-web-compare.mp4" type="video/mp4">
</video>

- **左屏（传统 Computer Use 基线）**：12 步全部正确完成，总计耗时 **62.99 秒**。随着截图累积且多图前缀缓存失效，单步从第 1 步的 **2.02 秒**一路拖到第 12 步的 **7.81 秒**。
- **右屏（FlashCUA 完整优化，使用同进程 Python 增量引擎 + 960×544 + RIL 复合流式 + 第 6 轮低分压缩）**：13 步完成全部要求，总计仅 **7.73 秒（快 8.1×）**，单步稳定在 **501–589 ms**。期间第 9 步在 `Active` 列表缩短后误点了一次旧位置，第 10 步看清画面后在 585 ms 内自行修正点中 `Completed`。当右屏在 7.73 秒全部结束时，左屏才刚刚输完第 2 条待办。

#### 录屏 2：Aim Trainer 10 目标连续点靶

同一随机种子生成 10 个固定位置红色靶心（半径 42 px），两套方案均拿到 **10/10 全部命中**：

<video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:8px;border:1px solid #e2e8f0;margin:12px 0;">
  <source src="/2026/12/24/flashcua-skydive-m5max/demo-aim-compare.mp4" type="video/mp4">
</video>

- **左屏（传统 CUA 基线）**：10/10 命中，总耗时 **41.22 秒**（单步从 1.56 秒涨到 6.77 秒）。
- **右屏（FlashCUA 完整优化，`mlx-serve 26.12.6` M5 NAX + MTP + 960×544 + RIL）**：10/10 命中，含录屏同步开销总计 **5.43 秒（快 7.6×）**，Decode 稳定在 **51–57 ms**。右屏点完 10 个靶心时，左屏只点中了 2 个。

#### 录屏 3：长文本输入（整包 JSON 等待 vs RIL 流式打字）

让模型在文本框里输入一段约 100 词的技术解释：

<video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:8px;border:1px solid #e2e8f0;margin:12px 0;">
  <source src="/2026/12/24/flashcua-skydive-m5max/demo-typing-compare.mp4" type="video/mp4">
</video>

- **左屏（传统 CUA 整包 JSON）**：输入框空白等待 **2.52 秒**，等整段 JSON 闭合后在最后 1 ms 一次性贴出 725 个字符。
- **右屏（FlashCUA 流式 RIL + MTP）**：**0.24 秒**首个字符上屏（**首字快 10.5×**），随后边生成边逐字敲入，**1.17 秒**写完 818 个字符——比左屏出现第一个字还早了 1.35 秒。

### 4.2 单项消融：协议、双引擎、MTP 与分辨率

为了弄清上面 7–10 倍加速里每一项分别贡献了多少，下面在无录屏开销的纯净 Aim Trainer 靶场（15 目标，2 轮预热，取 15 轮中位数，模型常驻内存 34.7 GB、峰值 38.2 GB）里逐项做单轮耗时拆解：

![Qwen4-35B-A3B 单轮耗时拆解：B300 原文 vs Mac Studio M5 Max 本地实测](./latency-breakdown.png)

| 方案（同一份 `oQ4e-mtp` 权重） | 分辨率（视觉 token） | 命中率 | 中位误差 | 输出 token | 截屏+预处理 | ViT | Prefill | Decode（速度） | 单轮 E2E 中位数 | 浏览器反应中位数 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `mlx-vlm` · **JSON 工具调用** | 1280×736（920） | 15/15 | 1.0 px | 67 | 17.5 ms | 139.0 ms | 395.5 ms | 960.9 ms（70 t/s） | **1,513.7 ms** | 1,527.1 ms |
| `mlx-vlm` 增量 · **RIL** | 1280×736（920） | 15/15 | 3.6 px | 10 | 23.7 ms | 138.3 ms | 394.4 ms | 129.4 ms（85 t/s） | **689.5 ms** | 696.4 ms |
| `mlx-vlm` 增量 · **RIL** | 960×544（510） | 15/15 | 5.0 px | 10 | 23.8 ms | 69.0 ms | 237.6 ms | 120.7 ms（85 t/s） | **453.9 ms** | 473.2 ms |
| `mlx-vlm` 增量 · **RIL** | 640×384（240） | 15/15 | 4.1 px | 10 | 19.4 ms | 35.7 ms | 142.8 ms | 118.3 ms（85 t/s） | **316.2 ms** | 326.2 ms |
| `mlx-serve 26.12.6`（关闭 MTP） | 1280×736（920） | 15/15 | 2.2 px | 11 | — | — | TTFT 659.8 ms | 93.3 ms（118 t/s） | **768.8 ms** | 770.3 ms |
| `mlx-serve 26.12.6`（**开启 MTP**） | 1280×736（920） | 15/15 | 2.0 px | 11 | — | — | TTFT 658.8 ms | **56.4 ms（195 t/s）** | **733.1 ms** | 734.8 ms |
| `mlx-serve 26.12.6`（**开启 MTP**） | 960×544（510） | 15/15 | 2.2 px | 11 | — | — | TTFT 342.4 ms | **55.2 ms（200 t/s）** | **417.2 ms** | **418.6 ms** |
| `mlx-serve 26.12.6`（**开启 MTP**） | 640×384（240） | 15/15 | 5.0 px | 11 | — | — | TTFT 206.1 ms | **56.2 ms（196 t/s）** | **282.0 ms** | **285.9 ms** |

> 注：`mlx-serve` 走本地 HTTP 接口，ViT 与 Prefill 合并计入 TTFT；本机靶场无公网往返，图中 Skydive 504 ms 为 FlashCUA 原文在公网 Human Benchmark 上的实测，仅作量级参考。

四条关键结论：

1. **RIL 协议在端侧收益很大**：同样 `mlx-vlm` + 1280×736，把 67 token 的 JSON 换成 10 token 的 `«click!x,y»`（预填 `«`），Decode 从 **960.9 ms 降到 129.4 ms（快 7.4×）**，单轮总耗时从 **1,513.7 ms 降到 689.5 ms（快 2.2×）**。另外 4 层嵌套的 JSON 偶发少输出一个末尾 `}`，RIL 单行语法全程零解析错误。
2. **融合算子与 MTP 决定 Decode 上限**：Python `mlx-vlm 0.8.6` 普通 Decode 约 **85 tok/s**，且在 Python 层开 MTP 缺少融合验证内核与事务回滚开销，短指令几乎无正收益（96 tok 长生成实测 `bs=2` 仅从 77.5 升到 83.9 tok/s，`bs=3/5` 反而掉到 ~59 tok/s）。换到 C++ Metal 4 + M5 NAX 的 `mlx-serve 26.12.6` 后，关掉 MTP 就能跑到 **118–129 tok/s**（Prefill **4,735 tok/s**）；打开原生 MTP 后，结构化 RIL 指令接受率很高，Decode 再降 40% 到 **55–56 ms（195–200 tok/s）**，127 tok 长文本打字也从 128.8 提到 **147.3 tok/s（+14.4%）**。
3. **视觉 Token 数成为端侧最大瓶颈**：Decode 压到 55 ms 后，1280×736（920 视觉 token）的 ViT + Prefill 仍占 530–650 ms（占整轮 80% 以上）。把模型输入缩到 `960×544`（510 token）或 `640×384`（240 token）后，15 目标依然全部命中、误差 2.2–5.0 px，单轮总延迟分别降到 **417 ms** 和 **282 ms（~3.5 FPS）**。
4. **进程内调用省掉了序列化开销**：1280×736 下 `mlx-serve` Decode 快了 73 ms，但总耗时（733 ms）比进程内 `mlx-vlm`（690 ms）略慢，因为 HTTP 接口要多做 JPEG 编码、base64 编解码且未把 system prompt 固定在持久化进程内 KV 里。

### 4.3 多轮 KV 缓存排查与异步流水线优化

前面两段同屏录屏里，传统基线越跑越慢（1.56 s → 6.77 s、2.02 s → 7.81 s），根本原因是我在复现时踩到的一个真实框架限制：直接用 `mlx-vlm 0.8.6` 自带的 `PromptCacheState` 跑 8 轮连续截图，耗时从第 1 轮 **1,080 ms** 线性涨到了第 8 轮 **4,456 ms**。

查 `mlx_vlm/generate/dispatch.py` 第 1018 行可以看到原因：

```python
if (
    0 < prefix_len < input_ids.shape[1]
    and _apc_suffix_is_text_only(prefix_len)
):
```

框架默认“图片只出现在首轮、后续追问都是纯文本”，只要新增输入里包含图片 token（`_apc_suffix_is_text_only` 返回 `False`），就直接禁用前缀缓存，导致每一轮都把历史上所有图片重新过一遍 ViT 和 Prefill。

绕开高层 `stream_generate` 后，我在 `engine.py` 和 `async_runtime.py` 里自己实现了进程内增量多模态引擎与三泳道异步运行时：
- `reset_session()` 预填一次 system prompt 进混合状态缓存（Qwen4-35B-A3B 包含 Gated DeltaNet 线性注意力、QSA 稀疏注意力与 N-gram PLE 三类状态）；
- 每轮只把当前新图送进 `vision_tower`，只算本轮增量 token 的 3D MRoPE 位置编码 `local_pos_ids` 并加上全局偏移 `next_rope_pos`，追加写入持久化 cache；
- 后台线程做像素变化检测、图像预处理与 `448×256`（仅 112 视觉 token）低分辨率缩放，并趁动作后的 UI 空闲窗口在 GPU 上推进 3 个短切片（system prompt ~76 ms、前两轮低分历史各 ~110 ms）建好影子 KV Cache，同时投机预编码下一帧 ViT。

先看 8 轮 1280×736 连续截图的 KV 缓存曲线对比：

![多轮连续截图耗时曲线（1280×736，Qwen4-35B-A3B）](./multiturn-kv-scaling.png)

- **默认 `PromptCacheState`**：Turn 1 `1,080 ms` → Turn 8 **`4,456 ms`**（第 8 轮慢了 **6.5×**）；
- **自研增量多模态 KV Cache**：Turn 1 `626 ms` → Turn 8 **`687 ms`**，8 轮走平且 3D MRoPE 无漂移；
- **第 4 轮后 `448×256` 压缩**：上下文从 **3,883 token 压到 364 token（10.67×）**，压缩后的 Turn 5 从 699 ms 降回 637 ms。

再把三泳道异步流水线与空闲窗口影子 AoT 压缩放到 16 轮 `1280×736` 闭环里实测（每轮后留 220 ms UI 稳定窗口，第 6、12 轮执行 `keep_last=2` 历史压缩）：

| 调度模式（1280×736，16 轮，220 ms UI 稳定窗口） | 命中率 | 前台 p50 | 前台 p95 | 压缩前台停顿 | 16 轮总耗时 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 同步串行 + 同步压缩 | 16/16 | 709.0 ms | 1,026.9 ms | 299.4 / 298.6 ms | 15.27 s |
| 三泳道异步 + 投机 Pre-ViT + 同步压缩 | 16/16 | **547.2 ms** | 856.4 ms | 298.1 / 298.6 ms | 12.87 s |
| **三泳道异步 + 投机 Pre-ViT + 空闲窗口影子 AoT** | **16/16** | **547.7 ms** | **635.9 ms（-38.1%）** | **0.142 / 0.124 ms** | **12.36 s（-19.1%）** |

实测过程中踩出两个很有代表性的工程坑：
1. **投机 Pre-ViT 的过期帧竞态**：第一版点击后没等 `mouseup` 重绘完就抓图预编码，导致 Chrome 推送的 `mousedown` 过渡帧污染了视觉特征，命中率掉到 13/16。给抓图加上像素变化哈希检测、并在前台提交前做投机失效校验（有更新帧就丢弃预编码回退重跑 ViT）后，15 个稳态轮次命中 14 轮（前台 ViT 从 ~153 ms 降到 `0.7–2.1 ms`），1 轮延迟重绘安全回退，命中率回到 16/16。
2. **历史压缩会把首轮用户指令裁掉**：在 TodoMVC 12 步测试里，最初把任务清单放在 Turn 1 的 user 消息里，第 6 轮压缩只保留最近 3 轮时直接把 Turn 1 丢掉了，模型在第 7 轮当场失忆。把长期任务目标挪进永不裁剪的 `system prompt` 后，压缩前后任务 100% 顺利走完。

### 4.4 行为提示与坐标系适配

针对“操作快过界面刷新”的问题，我在靶场里做了一个带 **1.8 秒加载延迟**的表单：点击 `Open Search` 后弹出黄色 `Loading` 提示，1.8 秒后才出现输入框；如果在加载期间再点一次按钮，会像 macOS Spotlight 再按一次 `Cmd+Space` 一样取消加载。

| 策略 | 是否完成 | 总轮次 | `noop!` 次数 | 实测表现 |
| --- | --- | ---: | ---: | --- |
| 不带行为提示 | **失败** | 2 | 0 | 点完按钮 0.06 秒后见面板没出来，直接误判输出 `«done!"completed"»` 提前退出 |
| **带 FlashCUA 行为提示**（注入耗时 + `noop!` 规则） | **成功** | 8 | 4 | 点击后在 0.02s / 0.60s / 1.19s / 1.78s 连续输出 `«noop!»` 等待，2.38s 看到输入框后完成输入与提交 |

另外在真实网页测试中还遇到一个坐标空间问题：在纯色背景的 Aim Trainer 里要求像素坐标（`0..1279, 0..735`），Qwen4 可以直接输出精确像素；但切到标准 JSON 工具调用或复杂真实网页时，模型会倾向于回退到后训练阶段学到的 **`0..999` 归一化坐标系**。参照 FlashCUA `live/session.py` 的 `GRID` 规范统一要求 `0..999` 归一化输出再按视口宽高映射后，TodoMVC 的小圆形勾选框和底部筛选链接都能一次点准。

## 5. 纯工程优化的边界

先看 FlashCUA 原文在 OSWorld-50 上的完整帕累托前沿图（横轴为单任务中位耗时对数坐标，纵轴为成功率）：

![OSWorld-50 成功率与单任务中位耗时帕累托前沿（来源：CMU FlashCUA）](./osworld50-pareto.jpg)

把本地复现和原文 benchmark 放一起看，纯系统工程优化能做到什么、做不到什么，边界很清楚：

1. **端侧速度可以做进实用区间**：在 614 GB/s 带宽的 M5 Max Mac Studio 上，叠加 RIL、流式执行、增量多模态 KV、异步流水线、低分压缩和 Metal 4 NAX + MTP 后，35B 开源模型在复杂 12 步网页任务上能从 **63.0 秒压到 7.7 秒（8.1×）**，Aim Trainer 从 **41.2 秒压到 5.4 秒（7.6×）**，单步最快做到 **282–417 ms（2.4–3.5 FPS）**。
2. **准确率仍然受模型能力约束**：OSWorld-50 上 `Qwen4-35B-A3B` 靠工程把中位耗时压到了 **6.36 秒**（快于 Skydive 最快档的 7.98 秒），但成功率只有 **75.8%**，比 Skydive（88.3%）低 12.5 个百分点；要靠 4× B300 跑更大的 `DeepSeek-V4.1-Flash-1214` 才能把成功率拉到 87.6%。
3. **高频交互稳定性不能只靠 Prompt**：行为提示能解决常规加载等待，但遇到复杂弹窗、动画抖动或长链路规划时，没有在高频桌面环境里做过 RL 训练的模型仍会偶发误判或退回长输出。
4. **视觉 Prefill 是本地下一步最值得优化的地方**：在 M5 Max 上 Decode 压到 55 ms 后，1280×736 画面仍有 80% 以上耗时花在 ViT 和 920 个视觉 token 的 Prefill 上；后续像 RLT（跳过帧间未变化 patch）或原生视频编码器落地后，对本地设备的提速幅度会大于继续压榨 Decode。

这套复现代码、录屏脚本和原始 benchmark JSON 都留在本地工程目录里。如果后续接上 macOS 原生录屏/辅助功能权限和增量 patch 视觉编码，个人电脑本地跑 35B 级别的实时桌面操作已经具备不错的工程基础。

## 附：测试配置与参考资料

### 硬件与软件环境

| 项目 | 配置 |
| --- | --- |
| 机器 | Mac Studio，Apple M5 Max（18 核 CPU / 40 核 GPU / 614 GB/s 统一内存带宽） |
| 统一内存 / 系统 | 128 GiB / macOS 27.2.1 |
| 模型与量化 | `Qwen4-35B-A3B`（`oQ4e-mtp` 同款 4/6/8-bit imatrix 混合 affine，Vision/Router BF16，含 MTP 头，磁盘 ~35 GB，常驻 ~34.7 GB，峰值 ~38.2 GB） |
| 推理引擎 A | 自研进程内增量引擎（`mlx-vlm 0.8.6` / `mlx 0.33.0` / Python 3.12） |
| 推理引擎 B | `mlx-serve 26.12.6`（`mlx 0.33.0`，M5 NAX 开启，分别测 `--no-mtp` 与默认 MTP） |
| 采样与环境设置 | `temperature=0.0`，`enable_thinking=False`；Google Chrome 1280×736 视口 + CDP `Page.startScreencast`；实测前 2 轮预热 |

### 参考资料

- FlashCUA 原文与交互演示：[Turning Open-Source VLMs into Real-Time Computer-Use (CMU L3 Lab)](https://cmu-l3.github.io/blog/2026/flashcua/)
- FlashCUA 开源代码：[Pranjal2041/FlashCUA](https://github.com/Pranjal2041/FlashCUA) · RIL 解析库：[Pranjal2041/ril](https://github.com/Pranjal2041/ril)
- 量化模型与推理引擎：[mlx-community/Qwen4-35B-A3B-oQ4e-mtp](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp) · [ddalcu/mlx-serve](https://github.com/ddalcu/mlx-serve)
