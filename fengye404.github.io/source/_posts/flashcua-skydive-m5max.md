---
title: 为什么 Skydive 这么快？FlashCUA 的探索与 Mac Studio 本地实践
typora-root-url: ./flashcua-skydive-m5max
date: 2026-12-24 12:25:00
tags:
  - AI
  - CUA
  - FlashCUA
  - MLX
  - 本地部署
---

OpenAI 的 Skydive 把桌面操作单步延迟压到了几百毫秒（Aim Trainer 平均 504 ms，OSWorld-50 中位 7.98 秒）。12 月 22 日，CMU L3 Lab 开源了 [**FlashCUA**](https://cmu-l3.github.io/blog/2026/flashcua/)：直接沿用开源权重 `Qwen4-35B-A3B`，通过 7 项推理与系统改造，在单张 B300 上跑到了 **~100 ms/步**（Aim Trainer 219 ms，OSWorld-50 6.36 秒）。

我在 M5 Max Mac Studio 上用 MLX 把这套思路实际跑了一遍。先看真实 12306 官网 12 步纯视觉查票的 **1× 原速对比**：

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
3. **JSON 协议太长**：即便关掉 thinking，标准 JSON 工具调用描述一次点击仍要吐 **~67 token**，占掉大半 Decode 时间。
4. **全链路串行**：截屏、推理、等 JSON 括号闭合、执行点击一步等一步，硬件大量时间在互等。

FlashCUA 原文在单张 B300 + MacBook（1080p）上把单步压到了 ~100 ms：

| 阶段 | B300 原文（1080p） | 占比 |
| --- | ---: | ---: |
| 截屏与网络上传 | ~25 ms | 25% |
| ViT + LLM Prefill | 16 ms + 20 ms | 36% |
| LLM Decode（RIL） | ~19 ms | 19% |
| 回传与本地执行 | ~20 ms | 20% |
| **端到端合计** | **~100 ms** | **100%** |

推理只占 55 ms，外围链路占 45 ms，必须内核与系统一起改。

## FlashCUA 的 7 项工程优化

### 推理层：量化、算子融合与推测解码

Decode 受限于显存带宽：每吐一个 token 都要把激活权重从显存搬一遍。FlashCUA 选用稀疏 MoE 模型 `Qwen4-35B-A3B`（总参数 35B，每 token 仅激活 **3B**），在单卡 B300（8 TB/s 带宽）上叠加三项优化：

1. **NVFP4 混合量化**：路由专家压到 FP4、Attention 走 FP8、敏感层留 BF16，单步权重搬运从约 6 GB 降到 **约 3.7 GB**，同时吃满 B300 6× 的 FP4 Prefill 算力。
2. **Megakernels 算子融合**：把几百个小 CUDA kernel 融合成持久化大 kernel，中间结果留在片上内存，大幅减少 HBM 往返。
3. **MTP 推测解码**：用 `Qwen4-35B-A3B` 原生 MTP 头一次草拟 5 个 token、并行核验 6 个 token，摊薄读权重开销。

三项叠加后，单张 B300 达到 **1,019 tok/s Decode** 与 **~100K tok/s Prefill**。

### 协议与交互层：RIL、流式执行与行为提示

4. **Reduced Instruction Language（RIL）**：用 `«click!511,413»`、`«type!"Hello">key!return»` 替代 67 token 的 JSON，单步压到 **10 token 内**；服务端预填 `«`，模型首 token 直接输出动作名。
5. **状态机流式执行**：客户端边收 token 边执行，读到 `type!"` 后每来一个字符立刻敲进系统：

<video autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:12px;border:1px solid #e2e8f0;margin:14px 0;box-shadow:0 4px 16px rgba(15,23,42,0.05);">
  <source src="/2026/12/24/flashcua-skydive-m5max/anim-ril-streaming.mp4" type="video/mp4">
</video>

6. **Behavior Prompting**：高频操作下界面刷新常慢于模型（比如按 `Cmd+Space` 呼出 Spotlight 要等 ~1 秒）。每帧注入距上次操作的耗时，约定加载中只输出 `«noop!»`，避免模型重复按键把刚弹出的窗口又关掉。

### 传输与调度层：增量传帧、异步流水线与后台压缩

7. **把传输、抓图和历史清理移出主路径**：
   - **增量传帧 + QUIC**：100 ms 内相邻两帧绝大部分像素不变（CMU 实测仅变化 0.49%）。Linux 只发变化块、macOS 推 HEVC 视频流，传输层用持久化 QUIC datagram + 6% 冗余校验替代短连接 HTTP。
   - **异步流水线 + 空闲后台压缩**：每轮塞一张高清图很快撑爆上下文，等到爆窗再停下来清理会直接卡停前台（本机实测停顿 **299 ms**）。把抓图预编码（Pre-ViT）、前台推理和后台低分压缩异步错开，趁点击后界面刷新的空隙分片建好新缓存，到轮次边界花 **0.14 ms** 原子切指针，就能抹平尾延迟尖刺：

<video autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:12px;border:1px solid #e2e8f0;margin:14px 0;box-shadow:0 4px 16px rgba(15,23,42,0.05);">
  <source src="/2026/12/24/flashcua-skydive-m5max/anim-async-swimlane.mp4" type="video/mp4">
</video>

## Mac Studio M5 Max 本地实践

本机是 **M5 Max Mac Studio**（18C/40C，128 GiB 统一内存，**614 GB/s** 带宽）。带宽约是 B300 的 1/13，单步延迟高于云端，但本地省掉了 ~45 ms 网络往返，压进 **300–700 ms** 完全可行。

本地搭建方案：
- **量化**：选用 `oQ4e-mtp` 同款（4/6/8-bit imatrix 混合，Vision/Router 保留 BF16，等效 4.80 bpw，磁盘 35.2 GB，带 MTP 头）。
- **推理后端**（直接用现成 MLX 生态，对比两套后端）：
  1. `mlx-vlm 0.8.6`（`mlx 0.33.0`）：原版在多图连续对话时前缀缓存会失效，也缺少后台低分压缩与异步预编码，在调用层补上多轮增量 KV Cache、3D MRoPE 偏移、投机 Pre-ViT 与空闲后台压缩即可。
  2. `mlx-serve 26.12.6`（C++ Metal 4 + M5 NAX + 原生 MTP）：开箱即用的 C++ 服务端，直接测融合 MoE 算子与原生 MTP 的 Decode 加速。
- **抓图**：Playwright 驱动本机 Chrome（`1280×736`）。把轮询式 `Page.captureScreenshot`（~100 ms）换成推送式 `Page.startScreencast`，点击后拿帧中位数降到 **11.5 ms**。

## 本地实测与踩坑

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
- **M5 NAX + 原生 MTP 跑出 200 tok/s**：Python 层 `mlx-vlm` 约 85 t/s（Python 侧 MTP 缺融合核验，短指令加速有限）；换 C++ `mlx-serve` 关 MTP 到 118 t/s，开原生 MTP 再降 40% 到 **55–56 ms（195–200 t/s）**。
- **进程内省掉 HTTP 开销**：同 1280×736 下 `mlx-serve` 多了 JPEG/base64 编解码，总耗时（733 ms）反比进程内 `mlx-vlm`（690 ms）略慢。

### 多轮 KV 缓存修复与异步调度

传统方案越跑越慢，根因在 `mlx_vlm/generate/dispatch.py` 第 1018 行：

```python
if (
    0 < prefix_len < input_ids.shape[1]
    and _apc_suffix_is_text_only(prefix_len)
):
```

只要新轮次带图片，`_apc_suffix_is_text_only` 就返回 `False` 并直接禁用前缀缓存，导致每轮重算全部历史截图。在调用层补上增量多模态缓存（按轮送新图 + 偏移 3D MRoPE 位置编码）后，8 轮耗时走平；第 4 轮后把旧图压成 `448×256`，上下文从 **3,883 缩到 364 token（10.7×）**：

![多轮连续截图耗时曲线（1280×736，Qwen4-35B-A3B）](./multiturn-kv-scaling.png)

再叠加异步流水线与空闲后台压缩（16 轮 `1280×736`，每轮留 220 ms UI 稳定窗口，第 6、12 轮压缩）：

| 调度模式（16 轮，全 16/16 命中） | 前台 p50 | 前台 p95 | 压缩前台停顿 | 16 轮总耗时 |
| --- | ---: | ---: | ---: | ---: |
| 同步串行 + 同步压缩 | 709.0 ms | 1,026.9 ms | 299.4 / 298.6 ms | 15.27 s |
| 异步预编码 + 同步压缩 | **547.2 ms** | 856.4 ms | 298.1 / 298.6 ms | 12.87 s |
| **异步预编码 + 空闲后台压缩** | **547.7 ms** | **635.9 ms（-38.1%）** | **0.142 / 0.124 ms** | **12.36 s（-19.1%）** |

### 实测踩出的四个坑

1. **高密度中文界面要保原生分辨率**：大靶心缩到 `640×384` 照样全中，但 12306 的 13×13 px 复选框和小字弹窗缩到 `960×544` 后，6 个目标控件命中率直接从 **6/6 掉到 0/6**；保留原生 `1280×736` 则 **6/6 一次点中**。
2. **纯坐标 RIL 在相似弹窗切换时易串位**：12306 的「出发地」和「目的地」弹窗长得一样（只右移 220 px），连续纯数字历史 `«click!x,y»` 容易让模型把新弹窗点回旧坐标。把回复预填为 `动作:`、在 `«` 前吐 2–3 字标签（如 `动作:选北京 «click!449,348»`，仅多 ~25 ms），12 步全程零失误。
3. **投机 Pre-ViT 要防过期帧**：点击后若在 `mouseup` 重绘完成前就预编码，会把过渡帧送进 ViT，命中率掉到 13/16；加像素哈希变化检测与提交前失效校验后，14/15 轮稳定命中（前台 ViT 降到 0.7–2.1 ms），命中率回到 16/16。
4. **行为提示与压缩边界**：1.8 秒延迟表单实测中，关闭行为提示时模型第 0.06 秒就会误判退出，开启耗时注入 + `noop!` 后连续等 4 帧并顺利提交；长期任务清单放在 `system prompt` 里随上下文保留；真实网页统一走 `0..999` 归一化坐标再映射视口。

## 纯工程优化的边界

![OSWorld-50 成功率与单任务中位耗时对比（来源：CMU FlashCUA）](./osworld50-pareto.jpg)

1. **准确率仍受模型上限约束**：OSWorld-50 上 `Qwen4-35B-A3B` 中位耗时 **6.36 秒**（快过 Skydive 的 7.98 秒），但成功率 **75.8%** 仍比 Skydive（88.3%）低 12.5 个百分点，需要更大模型才能追平。
2. **本地下一步瓶颈在视觉 Prefill**：M5 Max 上 Decode 压到 55 ms 后，1280×736 画面 80% 以上耗时都在 ViT 和 920 个视觉 token 的 Prefill 上；后续像 RLT（跳过帧间未变化 patch）或原生视频编码落地，对端侧提速远大于继续压 Decode。
3. **高频稳定性仍需专项训练**：面对复杂弹窗、动画抖动或长链路纠错，单靠 Prompt 很难完全兜住，需要针对高频视觉反馈做专门的 RL 训练。

## 附：测试环境与参考资料

- **环境**：Mac Studio Apple M5 Max（18C/40C，128 GiB，614 GB/s，macOS 27.2.1）；`Qwen4-35B-A3B`（`oQ4e-mtp` 同款，常驻 ~34.7 GB）；`mlx 0.33.0` / `mlx-vlm 0.8.6` / `mlx-serve 26.12.6`；`temperature=0.0`，`enable_thinking=False`，Chrome `1280×736`。
- **参考**：[FlashCUA 原文（CMU L3 Lab）](https://cmu-l3.github.io/blog/2026/flashcua/) · [Pranjal2041/FlashCUA](https://github.com/Pranjal2041/FlashCUA) · [Pranjal2041/ril](https://github.com/Pranjal2041/ril) · [Qwen4-35B-A3B-oQ4e-mtp](https://huggingface.co/mlx-community/Qwen4-35B-A3B-oQ4e-mtp) · [mlx-serve](https://github.com/ddalcu/mlx-serve)
