---
title: 从 35 GB 压到 1–3 GB：给本地 Computer Use 后训练一套毫秒级小模型
typora-root-url: ./flashcua-small-models-post-training
xmath: true
date: 2026-12-28 02:50:00
tags:
  - AI
  - CUA
  - FlashCUA
  - 后训练
  - MLX
  - 本地部署
---

在上一篇[《如何实现 Skydive 般丝滑的 Computer Use？》](/2026/12/24/flashcua-skydive-m5max/)里，我基于 `Qwen4-35B-A3B` 在 Mac Studio（M5 Max）上把真实 12306 查票从 69.28 秒压到了 12.99 秒。速度问题解决了，但 `Qwen4-35B-A3B` 量化后依然要占 **34.7 GB 常驻内存**——16 GB 或 32 GB 内存的 Mac 跑不起来，就算在 128 GB 机器上，也很难为了偶尔点几下界面长期挂一个 35 GB 的视觉后台。

日常开发里真正缺的，是一个只占 **1–3 GB 内存**、单步 **110–320 ms** 的本地常驻视觉执行层：外层让 `Codex`、`Claude Code` 或 `Antigravity` 负责代码与规划，遇到需要点按钮、填表单、滚列表或操作桌面软件时，直接调本地小模型完成视觉动作，既不用把整屏截图上传云端，也不会撑爆主 Agent 的上下文。

沿着这个目标，我清洗并开源了一套 **16,879 条**跨系统全动作 GUI 数据集，用 Google Colab 云端 GPU 配合本地 M5 Max 对 `Qwen3.5` 的 **0.8B / 2B / 4B** 三档小模型做了两阶段后训练（监督微调 + 在线可验证强化学习），同步导出了 `BF16`、`MLX-4bit` 和跨平台 `GGUF` 共 **10 个开源仓库**，并封装成支持 macOS、Windows、Linux 的 `flashcua` 守护进程与 Agent Skill：

- **代码与跨平台守护进程**：[**fengye404/flashcua-mlx**](https://github.com/fengye404/flashcua-mlx)
- **模型与数据集开源合集（10 个仓库）**：[**Hugging Face · FlashCUA Collection**](https://huggingface.co/collections/fengye404/flashcua-6b3016d916faac3c939ddb0e)

先看同样 **3.03 GB 内存（4-bit 量化）** 下，`Qwen3.5-4B` 后训练前后的桌面多步闭环 **1× 原速对比**：

<video controls autoplay loop muted playsinline preload="metadata" style="width:100%;border-radius:10px;border:1px solid #e2e8f0;margin:14px 0;box-shadow:0 4px 16px rgba(15,23,42,0.06);">
  <source src="/2026/12/28/flashcua-small-models-post-training/demo-4b-desktop-compare.mp4" type="video/mp4">
</video>

同样跑在 `1280×736` 纯视觉输入下，左侧未后训练的 `Qwen3.5-4B` 唤起窗口后点偏特卖弹窗按钮，随后连续输出 `«noop!»` 原地卡死（11.02 秒未完成）；右侧后训练后的 `FlashCUA-4B` 以中位 **355 ms/步** 连续完成唤起 Steam、关特卖弹窗、清空旧词搜索「梅尔沃放置 2」、滚轮下翻定位与点击「立即安装」，全程 7 步 **8.04 秒**跑通。

这篇文章把从选型摸底、数据集五条清洗规则、两阶段训练细节，到最终在真实开放桌面上撞出的 4B 小模型能力边界与 `<think>` 思考开关权衡，完整梳理一遍。

## 现成小模型直接跑 GUI 差在哪？

动手训练之前，我先把社区里 0.8B 到 9B 的 6 个多模态小模型拉到本机（4-bit 量化，`1280×736` 原生分辨率），同时测了两件事：一是**单步按钮定位**（24 个覆盖购票筛选小复选框、软件设置面板和圆形靶心的控件，分别用模型原生 JSON 坐标和极简 RIL 指令 `«click!X,Y»` 测试）；二是 **8 局多步状态机表单工作流**（含异步加载等待 `noop!`、多选复选框、下拉框切换与弹窗输入）。

| 模型（4-bit 量化） | 常驻内存 | 单步耗时 | 原生 JSON 定位 (24题) | RIL 指令定位 (24题) | 多步表单工作流 (8局) |
| --- | ---: | ---: | --- | --- | --- |
| `Qwen3.5-0.8B`（通用） | 0.63 GB | 102 ms | 5/24 (20.8%) | 2/24 (8.3%) | 0/8 |
| `Holo-3.1-0.8B`（GUI 专训） | 1.30 GB | 99 ms | **23/24 (95.8%)** | 5/24 (20.8%) | 0/8 |
| `Qwen3.5-2B`（通用） | 1.72 GB | 192 ms | 11/24 (45.8%) | 4/24 (16.7%) | 0/8 |
| `Qwen3.5-4B`（通用） | 3.03 GB | 388 ms | 22/24 (91.7%) | 14/24 (58.3%) | 6/8 |
| `Holo-3.1-4B`（GUI 专训） | 6.18 GB | 404 ms | 20/24 (83.3%) | 15/24 (62.5%) | 0/8 |
| `Qwen3.5-9B`（通用） | 9.10 GB | 510 ms | 21/24 (87.5%) | 19/24 (79.2%) | 6/8 |

这组摸底数据直接决定了后面的技术路线：

1. **小模型的推理延迟天生够快，短板全在动作对齐与状态转移**：`0.8B` 单步只要 100 ms 左右（ViT 编码 31 ms + Prefill 46 ms），`2B` 约 190 ms，`4B` 约 320 ms。但通用 `0.8B` 和 `2B` 根本不认识 `«click!X,Y»` 这种 10 token 以内的紧凑语法，多步任务里甚至会原样复读提示词里的占位符 `«click!X,Y»`。
2. **现成 GUI 专训小模型严重偏科「单轮 JSON 点按」**：像 `Holo-3.1-0.8B` 在原生 JSON 格式下单步定位高达 `23/24 (95.8%)`，一旦切到多步闭环工作流立刻掉到 `0/8`。翻看输出日志可以看到，它的权重高度绑定在单轮 JSON 工具模板上，遇到加载中需要输出 `«noop!»` 等待、或者任务做完需要输出 `«done!»` 收尾时，只会死循环重复点击同一个坐标。
3. **`Qwen3.5` 三档同构家族最适合做分级底座**：`Qwen3.5` 的 `0.8B / 2B / 4B` 共用同一套原生分辨率 ViT 和 3D MRoPE 位置编码，视觉编码器对高密度中文小字识别底子好（`4B` 原版 JSON 定位已有 `22/24`），并且把语言层和大词表嵌入矩阵量化到 4-bit 后，三档常驻内存刚好卡在 **0.99 GB / 2.45 GB / 3.03 GB** 三个甜点档位。

## 构建 1.69 万条跨系统全动作 GUI 数据集

第一版小规模实验时，我只用几千条已打开网页上的 `{click!, type!, noop!, done!}` 样本训了一版模型。离线跑单页表单分数挺好看，结果回到本机终端随手敲了一句真实指令：

```bash
flashcua run "帮我打开 steam，下载梅尔沃放置 2"
```

当时屏幕停在全屏黑色终端上，没有任何浏览器或 Steam 窗口。模型看了一眼黑底白字的终端，直接吐出 `«noop!»` 原地卡死——训练集里每道题开局都已经把目标界面摆在正中央，它既没见过怎么从陌生桌面唤起软件，也没学过滚轮下翻、拖拽、右键菜单、快捷键或遇到致命报错主动 `fail!` 退出。

要让小模型在真实电脑上能动起来，动作空间和起始环境必须补齐。我把开源社区高质量人类桌面轨迹与多场景交互合并，做成了开源数据集 [**FlashCUA-GUI-RIL-Dataset**](https://huggingface.co/datasets/fengye404/FlashCUA-GUI-RIL-Dataset)，共 **16,879 条监督样本**（15,779 训练 + 1,100 验证）和 **8,706 道可验证在线强化学习题**，覆盖 **29,417 张** `1280×736` 与 `448×256` 截图，全部统一到 `0..999` 归一化整数 RIL 协议：

- **跨系统真实人类多步桌面录屏（4,023 步）**：抽取自 `cua-lite/OpenCUA`（`xlangai/AgentNet`，涵盖真实 **macOS**、**Windows** 和 **Ubuntu Linux** 下的浏览器、Excel、Word、文件管理器、系统设置与终端多步操作）。
- **开源单控件高密度定位（6,845 条）**：清洗自 `WaveUI-25k`、`ShowUI-desktop` 与 `FiftyOne macOS`，专门强化小图标、窄按钮与密集工具栏的落点精度。
- **全动作桌面状态转移与纠错轨迹（6,011 条）**：覆盖从黑屏终端/代码编辑器冷启动唤起目标应用、搜索框输入回车（`type!"...">key!return` 与清空重填 `fill!X,Y,"..."`）、列表外目标滚轮查找（`scroll!X,Y,down,5`）、右键上下文菜单（`right!X,Y`）、双击与滑块拖拽（`double!` / `drag!X1,Y1,X2,Y2`）、遮挡弹窗关闭（`key!escape`）、异步加载等待（`noop!`）、不可恢复错误退出（`fail!"原因"`）以及点偏后的视觉纠错。

![FlashCUA-GUI-RIL-Dataset 跨系统真实轨迹 0..999 坐标与动作叠框抽检（Ubuntu / Windows / macOS）](./dataset-opencua-audit.jpg)

开源 GUI 数据集直接混进小模型非常容易把坐标训歪，合并时我执行了 **五条硬性清洗规则**：

1. **脏框与含糊指代剔除**：过滤 `WaveUI` / `ShowUI` 中宽高小于 4 px、坐标越界、或者指令只写 `"button"` / `"icon"` 而在同一画面存在多个同名控件的歧义样本，确保每条点击题都有唯一视觉落点。
2. **跨源坐标系重投影与叠框肉眼抽检**：不同数据集有的用像素坐标、有的用 `[0, 1]` 浮点、有的用 `[0, 1000]`。全部按各自原图尺寸重算到 `0..999` 整数后，脚本随机抽样把点击红框、拖拽绿箭头画回原图（见上图）逐批核验，确认零偏移才入库。
3. **人类轨迹对齐度过滤**：`OpenCUA` 原始录屏里包含人类犹豫乱点或中途放弃的片段，只保留 `task_completed = true` 且步骤对齐评分 `alignment_score >= 8` 的轨迹（801 条原始长轨迹筛出 502 条高质量闭环轨迹）。
4. **多轮历史分辨率与推理引擎严格对齐**：我们在推理侧为了省显存，会把 4 轮之前的旧截图缩成 `448×256` 低分缩略图、只给当前最新帧保留 `1280×736`。如果训练时所有历史图都喂高清图，推理一触发压缩就会分布错位，因此多轮样本的历史帧在数据构建阶段就同步缩成 `448×256`。
5. **测试集子串级零重叠校验**：构建脚本最后对序列化 JSON 做全量扫描，强制剔除包含评测集专有软件名、站点与题面关键词的样本（`holdout_audit_passed = true`），防止背题虚高。

## 两阶段后训练：监督微调 + 在线打靶强化学习

训练采用「Google Colab 云端 A100 跑全量底座 + 本地 M5 Max 跑快速闭环迭代」的双机配合：全量 1.69 万条数据的多轮 BF16 训练放到云端 GPU 跑，增量交互场景与 4-bit 导出验证直接在本机 M5 Max 上几分钟一轮闭环。整个两阶段流程在 `0.8B / 2B / 4B` 上完全一致。

### 为什么单靠监督微调（SFT）不够？

第一阶段监督微调（SFT）同时放开视觉投影层与语言层 LoRA（`rank=32, alpha=64`），只对助手输出的 RIL 动作区间计算交叉熵损失。SFT 能很快教会模型 RIL 语法和大致方位，但在精细 GUI 操作上有两个天生缺陷：

第一，**交叉熵把数字坐标当成离散字符看**。比如按钮中心在 `X = 500`，模型预测 `click!498,300`（只差 2 个单位，完全点在按钮正中间）和预测 `click!198,300`（偏出半个屏幕），在百位数字 token 上同样都是「预测错了第一个字符」，交叉熵给不出「离靶心越近奖励越高」的几何连续梯度。

第二，**模仿学习缺乏对「提前交卷」的负反馈**。多步任务刚做到一半时，界面往往和最终完成态有七八成相似，单靠 SFT 的小模型很容易在倒数第二步提前吐出 `«done!»`。

### 第二阶段：可验证几何与状态机在线强化学习

为了解决这两个问题，第二阶段在 SFT 权重基础上接入在线强化学习（Group Relative Policy Optimization）。做法很直观：每道题固定当前屏幕上下文，让模型以 `temperature = 0.75` 实时采样 $G$ 组候选动作（云端 $G = 6$，本机快速迭代 $G = 4$），不需要额外训练奖励模型，直接用确定性的几何框与状态机规则给每条输出打分。

对于点击类动作，设模型输出的归一化坐标映射回 `1280×736` 像素平面后为 $\hat{p} = (\hat{x}, \hat{y})$，目标控件的真实包围盒中心为 $c$，点 $\hat{p}$ 到控件中心 $c$ 的像素距离为 $d_{\text{center}}$，点 $\hat{p}$ 到包围盒外边缘的最短像素距离为 $d_{\text{edge}}$，奖励函数分框内与框外两段计算。当 $\hat{p}$ 落在目标控件框内时，给保底命中分加靶心距离奖励：

$$
R_{\text{in}}(\hat{p}) = 0.70 + 0.30 \exp\left(-\frac{d_{\text{center}}^2}{\sigma^2}\right)
$$

当 $\hat{p}$ 落在控件框外时，按离框边缘的距离给指数衰减牵引分：

$$
R_{\text{out}}(\hat{p}) = 0.42 \exp\left(-\frac{d_{\text{edge}}}{30}\right)
$$

式子里的 $\sigma = \max(6, 0.4 \min(w, h))$ 随控件宽 $w$、高 $h$ 自适应缩放：窄复选框要求点得更靠近圆心才能拿满 `1.0` 分，大按钮则容许合理偏离；即便采样点落在框外，只要离按钮边缘只差十几像素，$\exp(-d_{\text{edge}}/30)$ 也会给出平滑的正向梯度把落点往框里拉，避免奖励断崖成 0 导致梯度消失。再加上 `0.25` 的严格语法分，以及对未完成时抢跑输出 `done!` 施加 `-0.80` 的重罚，16 种 RIL 动作都能拿到精确反馈。

在计算策略梯度时，标准 GRPO 会把每条采样序列的损失除以该序列生成的 token 长度 $|o_i|$。在短指令场景下这会带来一个副作用：当某条采样拿了负优势（点歪了或语法错了）时，序列越长，分母 $|o_i|$ 越大，平均到每个 token 上的惩罚反而越轻，相当于变相鼓励模型在拿不准时多吐废话。我们在训练时去掉了这个按序列长度相除的归一化项，固定按采样组大小取均值：

$$
\mathcal{L}_{\text{RL}}(\theta) = -\frac{1}{G} \sum_{i=1}^{G} A_i \sum_{t=1}^{|o_i|} \min\left( r_{i,t}(\theta), \text{clip}(r_{i,t}(\theta), 1-\epsilon, 1+\epsilon) \right)
$$

其中 $A_i = (R_i - \bar{R}) / (\text{std}(R) + 10^{-4})$ 是第 $i$ 条候选动作在当前组内的相对优势分，$r_{i,t}(\theta)$ 是新旧策略在第 $t$ 个 token 上的概率比。去掉长度分母后，三档模型的在线生成长度全程稳定在 **9–10 个 token**，没有出现任何冗余后缀。

![三档小模型两阶段训练收敛曲线（0.8B / 2B / 4B）](./multimodel-training-curves.png)

### 训练与导出中踩到的三个工程细节

1. **16 位浮点数合并 LoRA 时的微小权重增量归零问题**：第一次在本机对 `4B` 做 40 步小学习率（`1.6e-5`、`scale=1.0`）增量微调并导出 4-bit 模型后，评测分数竟然和微调前一模一样。排查权重矩阵才发现，零初始化的 LoRA 跑 40 步累积出的权重变化量最大值只有 `0.00023`，而 `bfloat16` 只有 7 位尾数，在常见权重数值附近的最小表示步长约为 `0.0004`——合并时一调 `.to(bfloat16)` 再重做 4-bit 分组量化，增量直接被四舍五入抹成了 `0`。把 `lora_alpha` 提到 `64`（`scale=2.0`）、学习率提到 `4.8e-5` 后，单轮增量升到 `0.0064`（超过最小步长 16 倍），同时全程在 `FP32` 单精度下做新旧权重线性插值合并，最后一步再做 4-bit 量化，彻底消除了精度吞没和旧能力遗忘。
2. **冻结视觉特征的 CPU 内存预计算**：在 M5 Max 上本地迭代时，机器后台还常驻着另一个 35B 服务，训练峰值 GPU 内存必须严控在 9 GB 以内。既然微调后期 `vision_tower` 主干冻结，我们在训练启动时先把本轮用到的几百张图片一次性过一遍 ViT，把得到的 `bfloat16` 视觉特征转成 `uint16` NumPy 数组存在主机普通内存里（约几百 MB，占 **0 MB** Metal 显存），每个 step 按需取出一张转回 GPU。96 步 SFT 加 10 步在线 RL 全程不到 **9 分钟**，Metal 峰值显存压在 **7.6 GB**。
3. **大词表嵌入矩阵量化**：`Qwen3.5-4B` 词表高达 `248,320 × 2,560`，如果按常规转换脚本把 `embed_tokens` 留在 `bfloat16`，仅词表一层就要占 `1.27 GB`，导致 `4B` 模型总常驻内存涨到 `3.95 GB`（连带守护进程突破 4 GB 阈值）。导出脚本专门对 `4B` 的 `embed_tokens` 启用了分组 4-bit 量化，同时保留 `vision_tower` 全精度 BF16，在 **零准确率损失** 下把 `FlashCUA-4B-MLX-4bit` 常驻内存压回 **3.03 GB**。

## 三档小模型实测与跨平台 `flashcua` 守护进程

### 三档尺寸实测对比

全部在 Mac Studio M5 Max 上以 **4-bit 量化、`1280×736` 纯视觉、零思考（`enable_thinking=False`）** 统一实测：

![FlashCUA 小模型实测对比：0.8B / 2B / 4B vs 35B](./multimodel-size-ladder.png)

三档模型的分工边界非常清晰：

- **`FlashCUA-0.8B`（0.99 GB，111 ms/步）**：单步按钮定位从原版 `2/24 (8.3%，误差 642 px)` 直接拉满到 **24/24**（100%，中位误差 2.3 px），10 连击点靶全程只需 **1.78 秒**（比 35B 快 3 倍）。受限于 0.8B 的语言容量，它记不住多步表单的跨轮状态，适合内存极紧时专职做 `flashcua click "按钮描述"` 这种单步高频点击反射手。
- **`FlashCUA-2B`（2.45 GB，218 ms/步）**：单步定位同样 `24/24`（中位误差 **1.7 px**），在包含唤起软件、滚轮、拖拽、右键和快捷键的 24 题全动作桌面测试里拿到 **20/24**（83.3%），未见过的「从终端唤起 Steam 搜梅尔沃放置 2 点安装」6 步闭环 2.16 秒跑通。
- **`FlashCUA-4B`（3.03 GB，322 ms/步）**：综合主力甜点档。常驻内存只有 35B 的 **1/11**，单步快 **2.1 倍**，单步定位 `24/24`、8 局多步表单 `8/8 (100%)`、24 题全动作桌面 `21/24 (87.5%)`；在真实 12306 官网零思考直跑下能完成前 5 个里程碑（含弹窗点偏后的自主视觉纠错），但会在最后复杂的 35 趟车次筛选排序上卡住（原因下面专门剖析）。

### 跨平台 `flashcua` 守护进程与三端实测（macOS / Windows / Linux）

为了让这套模型能在任何系统上直接被主 Agent 调用，每档模型我都导出了三套格式：通用 **Hugging Face BF16**、**Apple Silicon MLX-4bit**，以及包含 `Q4_K_M / Q5_K_M / Q8_0 / F16` 四种量化精度加 `mmproj-F16.gguf` 视觉投影层的 **GGUF 仓库**，并封装进 `flashcua` CLI 守护进程。把 `flashcua` 落到真实日常桌面上时，还解决了四个纯系统层的硬坑：

1. **不依赖用户快捷键环境的原生打开与清空输入原语**（`open!` 与 `fill!`）：早期让模型按 `Cmd+Space` 呼出系统搜索栏开软件，结果真机上用户的 `Cmd+Space` 可能绑了输入法切换或第三方启动器（Raycast），甚至在合成修饰键标志位没清零时把系统快捷键状态搞乱。后来直接引入跨系统原生 `open!"AppName or URL"`（macOS 走 `mdfind` + `NSRunningApplication` 激活进程，Windows 扫开始菜单 `.lnk` + `os.startfile`，Linux 走 `.desktop` / `wmctrl`），以及集「点击聚焦 + 全选退格清空旧词 + Unicode 直输」于一体的 `fill!X,Y,"文本"`，彻底消除了对用户个人快捷键配置的依赖。
2. **Apple Silicon arm64 变参 C 函数调用陷阱**：macOS `CoreGraphics` 滚轮接口 `CGEventCreateScrollWheelEvent` 是 C 语言变参函数（`...`）。在 arm64 ABI 下变参走栈传递，Python `ctypes` 未声明变参签名时直接走寄存器传参，导致滚轮位移变成随机垃圾值。切到固定参数的非变参接口 `CGEventCreateScrollWheelEvent2` 后，四个方向滚轮全部精准对齐。
3. **零失忆增量 KV 压缩与 `noop!` 无痕等待**：遇到软件启动自更新（如 Steam 更新进度条持续几十秒）时，`noop!` 轮次执行后立刻从 KV 缓存中回滚抹除，既不占步数上限，也不污染动作历史；多轮运行超过 10 轮触发后台 `448×256` 压缩时，4 轮之前的旧帧虽然卸掉图片，但完整保留每轮 `18 token` 的纯文本动作记录，实测上下文从 `11,864 token` 压到 `1,259 token`（**9.4 倍压缩**，前台指针切换仅 **0.14–2.0 ms**），跑满 25 步也不会忘记前面填过什么。
4. **三套操作系统真机闭环核验**：除本机 macOS（M5 Max MLX）与 Ubuntu X11 容器外，我还把 `FlashCUA-Qwen3.5-4B-Q4_K_M.gguf` 部署到局域网另一台 **Windows 11 4K 真机**（`3840×2160`、`150%` DPI 缩放、RTX 4080 SUPER 跑 `llama-server` Vulkan 后端）：开启 `PER_MONITOR_AWARE_V2` 高分屏感知后，`GDI BitBlt` 4K 抓屏缩放耗时 **69.3 ms**，模型推理 **479.5 ms**，端到端 **564.6 ms** 输出 `«click!875,852»`，通过 Win32 `SendInput` `0..65535` 绝对坐标精准落在右下角目标按钮正中央（仅 1 px 舍入误差），配合 `KEYEVENTF_UNICODE` 绕过拼音输入法直接上屏中文 `"上海虹桥 G16"`。

## 真实开放桌面踩坑：3 GB 小模型的能力边界与 `<think>` 权衡

在 33 项桌面与网页自动化回归测试里，这套闭环运行时拿到了 **32/33 (97.0%)** 的通过率。但如果故事只讲到这里，很容易让人产生「3 GB 的 4B 小模型已经能独立替代 35B 大模型干所有活」的错觉。

当我在自己平时干活的真实 Mac 桌面上（开着竖排标签栏 Chrome、挂着日常聊天网页和各种真实弹窗），直接甩给 `flashcua run` 一句 20 多步的开放长任务：

```bash
flashcua run "帮我去用 chrome ，用 12306 查一下杭州到北京最快的高铁是哪一辆"
```

单靠 `4B` 独立闭环立刻暴露出了深层问题。把这些真实翻车日志拆开看，恰恰是这次实验里最有工程价值的部分。

### 开与不开 `<think>` 的真实权衡

在 `flashcua serve` 和 `flashcua run` 里，我做成了两级可配置的思考策略（服务端设全局默认值，单次 `run` 可用 `--think {off, auto, on}` 和 `--max-think-tokens` 覆盖），在竖排标签 Chrome + 12306 多车次未排序时刻表任务上实测对比如下：

| 思考模式 | 顺畅步骤耗时 | 排障/读表步耗时 | 持久 KV 增量 | 多行未排序 12306 查最快高铁表现 |
| --- | ---: | ---: | --- | --- |
| `--think off`（全程强制 0 思考） | **310–360 ms** | 310–360 ms | 0 额外 token | **失败**：只看首屏顶部未排序行（`T108` / `G1072`），不主动点「历时」排序 |
| `--think on`（每步强制思考，上限 256 tok） | 880–1,090 ms | 920–1,280 ms | 阅后即焚（0 膨胀） | **通过**：能核对筛选与升降序找到 `G32 04:25`，但每步慢约 3 倍 |
| `--think auto`（默认：常态 0 思考 + 遇阻短思考） | **290–380 ms** | 850–1,050 ms | 阅后即焚（0 膨胀） | **受控环境通过**：常规步保住 300 ms 手感，仅在画面卡阻或表格核验时开思考 |

这里顺手做了一个很实用的工程优化——**思考草稿阅后即焚（Clean KV Commit）**：即使某一步开启了 `<think>...</think>` 吐了 150 个推理 token，一旦解码出最终的 `«动作»`，引擎会立刻把 KV 缓存的写指针回退到本轮 `<think>` 之前，只把干净标准的 `<think></think>«动作»` 提交进持久历史。这样既借用了当步推理，又保证后面 20 步的上下文永远不会被历史思考废话撑爆。

### 独立跑 20 步开放任务时，4B 小模型撞上的三堵硬墙

即便加上了 `--think auto`，让这颗 `3 GB` 的 `4B` 模型独自在真实脏桌面上跑 12306 全流程，它依然接连犯了三个非常典型的「小模型犯傻」错误：

1. **全量空 `<think></think>` 微调把思考能力训退化了，叠加缺少系统当前日期导致乱改默认项**：之前为了追求 300 ms 极速，1.69 万条后训练数据 **100% 都是空思考前缀**（`<think></think>«动作»`），一条带推理链的样本都没有。结果推理期一旦打开 `<think>`，模型只能退回未对齐的预训练旧分布胡思乱想；加上系统提示词里没注入当天真实日期，它在真实 12306 首页看到已经默认填好的出发日期 `2026-12-28`，按 2025 年的预训练记忆觉得年份不对，主动伸手把日期改成了过期的 **2025-12-28**，随后跟日历控件死磕了整整 6 步。
2. **动作协议与训练数据缺失「登录 / 验证码 / 支付」人工交接边界**：真实 12306 车次表右侧每一行都有一个醒目的蓝色「预订」按钮。`4B` 模型在查票列表上误点「预订」弹出了账号登录框，而我们的 RIL 协议里只有继续操作、`done!` 和 `fail!`，既没有教过它「只读查票不需要登录，误触弹出登录框应该点右上角 `×` 关掉继续看后面的表」，也没有定义「真遇到必须登录或滑块验证码时立刻停下请人类接管」的动作。于是它在 `<think>` 里一本正经地推理出一句 *"Now I need to log in to search for the train"*，接着点进账号输入框，往里面盲敲了一个 `"12306"`。
3. **靠运行时 `if/else` 给单个症状打补丁只会陷入过拟合死循环**：比如刚唤起 Chrome 时停在用户正在聊天的网页，页面顶部恰好有个醒目的频道搜索框，`4B` 第一反应常去点那个站内搜索框而忘了先按 `Cmd+T` 新开标签页。如果我们在客户端 `cli.py` 里硬写一条「刚开浏览器没按过 `Cmd+T` 就把所有输入强行改写成 `Cmd+T`」，表面上修好了这一个案例，结果用户下次说「就在当前打开的网页里搜个词」，这条死规则立刻变成新的 Bug。遇到一个现象加一条 `if/else`，永远修不完。

这三次翻车把小模型在 Computer Use 里的真实定位照得非常清楚：

- **最稳妥的落点是「外层大模型大脑 + 本地 4B 极速小手」双层分工**：把跨应用意图理解、保护用户当前工作现场、遇到登录框判断「关弹窗还是喊人登录」以及复杂表格终判留在外层主 Agent（`Codex` / `Claude Code`），只把明确的单步或三五步原子视觉操作（`flashcua open`、`flashcua fill`、`flashcua click`）下放给本地 `3 GB` 的 `FlashCUA-4B`。主 Agent 省掉了传图延迟和视觉 token 开销，`4B` 也在自己 `100%` 定位准确率的舒适区里跑出 300 ms 级响应。
- **如果要继续压榨单颗 4B 独立跑 `flashcua run` 的上限，必须回到协议和数据本身**：在协议层正式补上 `«human!"需人工登录或完成验证"»` 暂停交接原语并注入系统当前日期，删掉客户端里针对单一现象的启发式特判，同时构造跨领域「保留合法默认值、只读查询关干扰弹窗 vs 鉴权墙触发 `human!`、多行表格升降序核对」的精简真推理链 `<think>短推理</think>«动作»` 与零思考样本混合重训，把 `<think>` 真正训成受控的短思考。

## 快速上手

如果你在用 Apple Silicon Mac（16 GB 内存即可流畅常驻 `4B`，8 GB 内存可选 `0.8B` 或 `2B`），四行命令就能在本地拉起常驻视觉服务：

```bash
git clone https://github.com/fengye404/flashcua-mlx.git
cd flashcua-mlx
uv venv --python 3.12 && source .venv/bin/activate
uv pip install -e ".[macos]"

# 启动 4B 常驻守护进程（约 3.03 GB 内存，默认 --think auto --max-think-tokens 256）
flashcua serve --model fengye404/FlashCUA-Qwen3.5-4B-MLX-4bit
```

Windows 与 Linux 机器（支持 NVIDIA / AMD / Intel Vulkan 或纯 CPU）直接从 [GGUF 仓库](https://huggingface.co/fengye404/FlashCUA-Qwen3.5-4B-GGUF) 下载 `Q4_K_M` 权重与 `mmproj-F16.gguf`，切到 `--backend gguf` 即可：

```bash
flashcua serve --backend gguf \
  --model ./FlashCUA-Qwen3.5-4B-Q4_K_M.gguf \
  --mmproj ./mmproj-FlashCUA-Qwen3.5-4B-F16.gguf
```

把仓库内的 `skills/flashcua` 拷进 `~/.codex/skills/` 或 `~/.claude/skills/` 后，主 Agent 就可以在终端里直接调用本地视觉动作：

```bash
# 原子视觉与系统调用（推荐给主 Agent 组合调用，~110-320 ms/步）
flashcua open "Steam"
flashcua fill "顶部商店搜索输入框" "梅尔沃放置 2" --enter
flashcua click "安装或开始游戏按钮"

# 多步视觉闭环子任务（单次运行可按需用 --think off / auto / on 覆盖思考策略）
flashcua run "在当前设置窗口向下滚动找到硬件加速开关并开启" --think auto
```

写到这里，小模型后训练、1.69 万条跨系统数据集清洗开源，以及三端 `flashcua` 守护进程的第一版就都跑通并放出来了。目前拿 `FlashCUA-4B` 当主 Agent 的本地高速视觉小手已经足够轻快好用；针对上面实测暴露的空思考退化与登录人工交接边界，下一步我会继续在协议层加入 `human!` 原语并做一版真 CoT 混合后训练实验，跑出扎实结论再接着分享。

## 附：开源仓库与参考资料

- **代码与 Agent Skill**：[fengye404/flashcua-mlx](https://github.com/fengye404/flashcua-mlx)
- **开源数据集**：[fengye404/FlashCUA-GUI-RIL-Dataset](https://huggingface.co/datasets/fengye404/FlashCUA-GUI-RIL-Dataset)（16,879 条监督样本 + 8,706 条强化学习题，Zstd Parquet）
- **三档模型权重合集（BF16 / MLX-4bit / GGUF 共 9 个模型仓）**：[Hugging Face · FlashCUA Collection](https://huggingface.co/collections/fengye404/flashcua-6b3016d916faac3c939ddb0e)
  - `0.8B`：[BF16](https://huggingface.co/fengye404/FlashCUA-Qwen3.5-0.8B) · [MLX-4bit](https://huggingface.co/fengye404/FlashCUA-Qwen3.5-0.8B-MLX-4bit) · [GGUF](https://huggingface.co/fengye404/FlashCUA-Qwen3.5-0.8B-GGUF)
  - `2B`：[BF16](https://huggingface.co/fengye404/FlashCUA-Qwen3.5-2B) · [MLX-4bit](https://huggingface.co/fengye404/FlashCUA-Qwen3.5-2B-MLX-4bit) · [GGUF](https://huggingface.co/fengye404/FlashCUA-Qwen3.5-2B-GGUF)
  - `4B`：[BF16](https://huggingface.co/fengye404/FlashCUA-Qwen3.5-4B) · [MLX-4bit](https://huggingface.co/fengye404/FlashCUA-Qwen3.5-4B-MLX-4bit) · [GGUF](https://huggingface.co/fengye404/FlashCUA-Qwen3.5-4B-GGUF)
- **前序文章与参考论文**：[上一篇：如何实现 Skydive 般丝滑的 Computer Use？](/2026/12/24/flashcua-skydive-m5max/) · [FlashCUA（CMU L3 Lab）](https://cmu-l3.github.io/blog/2026/flashcua/) · [OpenCUA / AgentNet（XLang Lab）](https://huggingface.co/datasets/cua-lite/OpenCUA) · [ShowUI（ShowLab）](https://huggingface.co/datasets/showlab/ShowUI-desktop) · [WaveUI-25k（AgentSea）](https://huggingface.co/datasets/agentsea/wave-ui-25k) · [Understanding R1-Zero-Like Training（长度无偏 GRPO 分析）](https://arxiv.org/abs/2503.20783)
