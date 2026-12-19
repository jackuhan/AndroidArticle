原文地址：https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247488121&idx=1&sn=baed6a247c5758dd84814456b869a408&scene=21

# 15 论VLM近代史

公众号：human five | 作者：PACE7 | 发布时间：2025-08-28 08:45

![封面图](15_论VLM近代史_img_01.jpg)

> https://zhuanlan.zhihu.com/p/1941628951534470646

## 第一阶段：Old模型探路

### Step1：绕不开的CLIP

- **Link**：[2103.00020] Learning Transferable Visual Models From Natural Language Supervision

![](15_论VLM近代史_img_02.png)

- **核心特点**：

1. **Contrastive pre-training（对比预训练）**：通过构建图像和文本的对比矩阵，学习两者embedding的关联。
2. **基于标签文本构建数据集分类器**：将文本标签（如plane、car、dog等）与图像对应，生成文本编码器（Encoder Text）和图像编码器（Encoder Image）的输入对。
3. **零样本预测（Zero-shot prediction）**：推理时，输入图像后检索与之embedding最接近的文本类别，实现零样本分类。

- **架构理解**：CLIP更像一个超大检索系统，用简单结构和大量数据“记忆”图像与文本embedding的联系。其经典训练伪代码如下：

![](15_论VLM近代史_img_03.png)

- **关键解释**：

- 归一化（l2_normalize）：将特征映射到0-1区间，便于计算损失（Ground Truth关系矩阵为对角全1矩阵）。
- 温度系数（t）：平滑相似度矩阵分布，助力模型收敛，类似交叉熵训练中的分布平滑操作。

- **局限性**：

1. **“开集”本质是大闭集**：CLIP的零样本泛化依赖庞大类别覆盖，迁移到小领域时会暴露OOD（分布外）问题，需新数据适配。
2. **细粒度任务表现差**：用于检测、分割等低层次任务时效果不佳。因CLIP基于交叉熵学习分类分布，训练出的backbone热力图集中于“proxy token”（辅助分类的非视觉意义区域），而密集预测任务（如分割）需多尺度视觉特征融合（如FPN、ASPP结构）。
3. **对比DINO/DINOv2**：DINO系列通过自监督训练学习图像显著表征，无抽象语义标签约束，特征图更贴合人类视觉关注区域，更适合密集预测任务（DINOv3暂未深入分析）。

- **定位**：CLIP并非完整VLM，更多作为VLM的“特征提取器”，为图像/文本理解提供基础embedding。

### Step2：SigLIP

- **Link**：[2303.15343]
- **核心目标**：降低CLIP训练成本，通过优化对比矩阵的计算方式（Sigmoid替代Softmax处理）提升效率，可视为“优化版CLIP”，无本质架构革新。

### Step3：BLIP和BLIP2

BLIP与BLIP2思路相似，以BLIP2为核心分析，其架构首次具备现代VLM雏形，结构复杂度较高。

- **Link**：[2301.12597] BLIP-2: Bootstrapping Language-Image Pre-training with Frozen Image Encoders and Large Language Models

![](15_论VLM近代史_img_04.png)

- **核心组件：Q-Former**：

- **输入**：图像编码器输出的img embedding、可学习查询（learnable query）、文本（text）。
- **作用**：以img embedding为条件，训练learnable query成为“增强版视觉token”，实现图像与文本语义空间的对齐（解决两者空间差距大、难以拼接输入LLM的问题）。

- **三大训练任务**：

| 任务名称 | 核心目标 | 输入输出 | Attention Mask策略 |
| --- | --- | --- | --- |
| 图文对比（ITC） | 计算learnable query与text token的相似度，成对数据相似度应最高 | 输入：图像+文本；输出：相似度分数 | Uni-modal mask（信息不交互，防泄露） |
| 图文匹配（ITM） | 二分类任务，判断图像与文本是否匹配 | 输入：图像+文本；输出：匹配/不匹配标签 | Bidirectional mask（信息交互，确保匹配判断准确性） |
| 文本生成（ITG） | 以图像token为条件，结合输入文本生成后续内容（类似自回归LLM） | 输入：图像+前缀文本；输出：续写文本 | 单向mask（文本token从图像token获取信息，防止文本信息“带偏”图像token，减少误差累积） |
- **两阶段训练流程**：

1. **阶段1：训练Q-Former**：通过ITC、ITM、ITG任务优化learnable query，使其与文本语义空间对齐。
2. **阶段2：对接LLM**：冻结Q-Former和图像编码器，将Q-Former输出的“对齐视觉token”与文本token拼接，输入LLM进行文本生成。

- **设计动机**：依赖成对图文数据，通过文本语义空间为图像token提供先验，实现更精准的跨模态对齐。

### Step4：Flamingo

- **Link**：[2204.14198]

![](15_论VLM近代史_img_05.png)

- **核心革新**：解决BLIP系列“上下文连贯性差、仅支持单轮对话”的问题，支持多图像/视频输入，引入“图文交织数据”训练。
- **架构特点**：

1. **输入处理**：文本中用`<image>`占位符表示图像位置，支持多图像/视频交织输入（如`<image> This is a dog. <image> This is a cat.`）。

![](15_论VLM近代史_img_06.png)

1. **视觉编码：Perceiver Resampler**：

- 图像/视频帧经视觉编码器生成X_f（img token），视频帧额外添加绝对时间编码。
- 以learnable query（X）为Q，X_f与X拼接为K/V，通过自注意力（Self-attn）和前馈网络（FFN）融合特征，输出增强视觉token。

2. **语言交互：GATED-XATTN-DENSE**：

- 在LLM层前添加带Tanh门控的交叉注意力（Cross-Attn），控制视觉token向语言token的信息流动，结构简洁：

![](15_论VLM近代史_img_07.png)

- **定位**：首次支持多模态上下文理解（如多图推理、视频续写），为后续“指令跟随数据训练”奠定基础，更贴近现代VLM的交互需求。

### Step5：LLaVa

- **Link**：[2304.08485]

![](15_论VLM近代史_img_08.png)

- **核心突破**：以极简架构实现跨模态对齐，打破BLIP2的复杂设计思路，标志现代VLM的正式开端。
- **架构设计**：

- **极简对齐**：图像token通过一个Linear层（后续LLaVa-1.5升级为两层MLP）与文本token的hidden dim对齐，无复杂组件。
- **输入输出**：输入“指令（Instruction）+图像”，输出符合指令的回答（如“Describe this image.”→“There is a cat in the grass.”）。

- **数据创新：Instruction-Following Data**：

- **数据类型**：包含图像描述（Captions）、目标框（Boxes），并设计三类指令模板：
- **数据生成**：利用GPT基于图像Caption和Box自动生成问答对，降低数据标注成本；当前可通过成熟VLM（Few-shot方式）生成高质量Caption。

1. 对话（Conversation）：如“Q: What vehicle is in the image? A: SUV.”
2. 详细描述（Detailed Description）：分区域描述图像内容（如停车场、人物动作）。
3. 复杂推理（Complex Reasoning）：如“Q: What challenges do they face? A: Fitting luggage into the SUV.”

![](15_论VLM近代史_img_09.jpg)

- **定位**：VLM从“工具”转向“助手”，支持多样化视觉理解任务，后续模型多沿用其“极简架构+指令跟随数据”思路。

## 第二阶段：BaseModel的百家争鸣

此阶段核心目标：解决OOD问题、适配高分辨率/多图/视频输入、优化弱势任务、提升模型上限，各厂商架构趋同（多基于LLaVa/BLIP2改进），差异集中在数据处理与训练策略。

### LLaVa系列（微软）

#### LLaVa-1.5

- **Link**：[2310.03744]
- **核心改进**：

1. **架构优化**：将Linear对齐层升级为两层MLP，提升语义对齐精度。

![](15_论VLM近代史_img_10.png)

1. **高分辨率图像处理**：

- 拆分高分辨率图像为多个patch，经视觉编码器编码；同时将原图缩放到patch尺寸编码，拼接所有token输入LLM，保留全局空间信息（解决ViT预训练分辨率固定的问题）。

2. **数据升级**：

- 数据量增至665K，覆盖更多任务；针对BLIP/LLaVa“回答长度失衡”问题，在指令中添加格式约束（如“用单个词回答”）

![](15_论VLM近代史_img_11.png)

##### 后续版本（NEXT/OneVision）

- **任务优化**：针对专用领域（如医学图像、3D理解）添加数据，提升任务适配性。
- **token压缩**：高分辨率图/视频分patch后，通过插值减少视觉token数量，降低训练/推理成本。
- **数据规模**：OneVision训练数据约9M，仍走“少量高质量数据”路线，当前效果较主流模型有差距。

### InternVL系列（上海AI Lab）

#### InternVL-1.0

- **Link**：[2312.14238] InternVL: Scaling up Vision Foundation Models and Aligning for Generic Visual-Linguistic Tasks
- **核心思路**：扩展视觉基础模型，首次将视觉编码器参数提升至6B（与文本编码器相当，后续版本回落至300M）。

![](15_论VLM近代史_img_12.png)

- 三阶段训练流程：

| 阶段 | 训练目标 | 可训练组件 | 支持任务 |
| --- | --- | --- | --- |
| 1：对比预训练 | 视觉编码器初步语义理解（粗粒度） | 视觉编码器（InternViT-6B） | 零样本图像分类、图文检索 |
| 2：生成预训练 | 视觉-文本空间对齐 | CrossAttention（QLLaMA冻结） | 图像描述（Caption） |
| 3：监督微调（SFT） | 最终语义对齐与对话能力 | MLP（连接QLLaMA与Vicuna-13B） | 多模态对话、视觉问答（VQA） |

![](15_论VLM近代史_img_13.png)

- **特点**：训练过程“渐进式”（任务从简到繁），对齐操作分两次进行，训练成本高但稳定性强，是早期开源VLM中部署友好的模型。

#### InternVL-1.1

- **架构简化**：移除QLLaMA，改用LLaVa式MLP实现对齐。

![](15_论VLM近代史_img_14.png)

- 分辨率与token优化：

```
def pixel_shuffle(self, x, scale_factor=0.5):
    n, w, h, c = x.size()
    # 空间压缩，通道扩展
    x = x.view(n, w, int(h * scale_factor), int(c / scale_factor))
    x = x.permute(0, 2, 1, 3).contiguous()
    x = x.view(n, int(h * scale_factor), int(w * scale_factor), int(c / (scale_factor**2)))
    if self.ps_version != 'v1':
        x = x.permute(0, 2, 1, 3).contiguous()
    return x
```

- 输入分辨率提升至448×448，通过**Pixel Shuffle**压缩token（空间维度压缩1/4，通道维度扩大4倍），平衡信息保留与计算效率，代码如下：

- **LLM更新**：替换Vicuna-13B为LLaMA2-13B，提升文本生成质量。
- **两阶段训练**：

1. 阶段1：训练视觉编码器+MLP（72M样本，适配分辨率与对齐）。
2. 阶段2：训练MLP+LLM（6M双语样本，提升指令跟随与中文能力）。

#### InternVL-1.5

- **Link**：[2404.16821]

![](15_论VLM近代史_img_15.png)

- **核心改进：动态高分辨率（Dynamic High Resolution）**：

- 预定义35种长宽比，输入图像匹配最接近比例（优先选择面积不超过原图2倍的比例），拆分为448×448 tiles；同时生成原图缩略图，补充全局信息。

![](15_论VLM近代史_img_16.png)

- **训练流程**：沿用两阶段（视觉编码器+MLP → 全参SFT），视觉编码器参数精简（保留6B但移除冗余层）。

#### InternVL-2.0

![](15_论VLM近代史_img_17.png)

- **模型规模覆盖**：支持1B-108B参数，小模型（1B-8B）视觉编码器优化至300M，平衡性能与效率。
- **任务扩展**：支持医学图像、视频理解，沿用Pixel Shuffle与动态高分辨率。
- **训练优化**：阶段1仅训MLP（基于1.5版本参数），阶段2用高质量双语数据全参SFT。

#### InternVL-2.5

- **Link**：[2412.05271]

![](15_论VLM近代史_img_18.png)

- **关键Trick**：

- 随机JPEG压缩（质量75-100）：适应噪声图像，减少过拟合。
- **Loss Reweighting**：解决token averaging（偏向长回答）与sample averaging（偏向短回答）的失衡，采用`w_i=1/√x`（x为token数量），平衡不同长度回答的损失权重。

- **Single Model Training**：三阶段（MLP热身 → 视觉编码器+MLP → 全参SFT），先训通用视觉能力。
- **Progressive Scaling**：训好的视觉编码器可直接迁移到更大LLM（如从7B扩展到34B），降低大模型训练成本。

1. **视觉编码器优化**：6B模型用RMSNorm替代LN（减少均值计算，提升效率，适配RoPE/Attention的语义匹配），300M模型保留LN。
2. **训练策略**：
3. **数据增强与损失设计**：

#### InternVL-3

- **Link**：[2504.10479]
- **核心更新**：

- SFT：添加工具使用、3D理解、GUI操作等多样化数据。
- **MPO（Mixed Preference Optimization）**：融合三类损失：

- 偏好损失（Lp）：DPO损失，让模型学习“更好回答”的选择。
- 质量损失（Lq）：BCO损失，判断回答“绝对质量”（如“A比B好，但A仍差”），抑制模型摆烂。
- 生成损失（Lg）：基础NTP损失，保证生成连贯性。

1. **位置编码：V2PE**：区分文本与视觉token的位置索引（文本+1，视觉+δ，δ为小值如0.1），提升长上下文外推能力。
2. **训练数据**：混合多模态数据与纯文本数据，缓解短回答问题。
3. **Post-Training：SFT+MPO**：
4. **推理优化**：VisualPRM模型对N个推理结果打分，输出最优答案。

#### InternVL-3.5

- **Link**：InternVL3.5: Advancing Open-Source Multimodal Models in Versatility, Reasoning, and Efficiency

![](15_论VLM近代史_img_19.png)

- **架构革新**：

- 采用MoE（混合专家）结构（基于Qwen3 MoE），模型规模覆盖1B-241B，支持多分辨率输入。

![](15_论VLM近代史_img_20.png)

- **Visual Resolution Router**（Flash版本）：对视觉token进行语义丰富度判断，高丰富度token低压缩，低丰富度高压缩，减少50%token数量且性能损失极小。

![](15_论VLM近代史_img_21.png)

- **三阶段Post-Training**：

1. SFT：更高质量数据（如科学图表、创意写作）。
2. Cascade RL：先MPO（离线RL，快速收敛），再GSPO（在线RL，归一化序列长度差异，提升训练稳定性）。
3. Visual Consistency Learning：通过蒸馏让低token版本（如64token）性能接近高token版本（如256token）。

- **推理优化**：强制Deep Thinking（CoT推理）+ Best-of-N，VisualPRM-v1.1选最优答案，榜单表现超越GLM-4.5V（截至2025.08.26）。

![](15_论VLM近代史_img_22.png)

### Qwen-VL系列（阿里-通义）

#### 初代Qwen-VL

- **Link**：[2308.12966]

![](15_论VLM近代史_img_23.png)

- **三阶段训练**：

1. 预训练：训视觉编码器+CrossAttention（低分辨率图像，快速收敛）。
2. 多任务预训练：全参训练（高分辨率图像，扩展任务）。
3. SFT：冻结视觉编码器，训LLM+CrossAttention（提升指令跟随）。

- **架构**：视觉编码器用OpenCLIP ViT-bigG，LLM用Qwen-7B，依赖Learnable query对齐，无本质创新。

#### Qwen2-VL

- **Link**：[2409.12191]

![](15_论VLM近代史_img_24.png)

- **核心突破**：

1. **原生分辨率输入（Native Resolution Input）**：保持图像原始分辨率，按14×14 patch分割，用2D-RoPE（适应token数量变化，敏感于patch相对位置）解决ViT分辨率固定问题；通过MLP压缩2×2 token，减少显存占用。
2. **M-RoPE**：统一多模态位置编码（文本：T=H=W，图像：T固定、H/W变化，视频：T递增）

![](15_论VLM近代史_img_25.png)

1. **图像/视频统一处理**：将图像视为1s视频（repeat一次），用3D-Conv编码，支持视频时空关系学习；视频按2fps采样（30s→60帧），长视频下采样分辨率，限制token数量≤16384。

- **数据格式**：采用ChatML（OpenAI同款），用`<|vision_start|>/<|vision_end|>`标记图像

![](15_论VLM近代史_img_26.png)

#### Qwen2.5-VL

- **Link**：[2502.13923] Qwen2.5-VL Technical Report

![](15_论VLM近代史_img_27.jpg)

- **改进点**：

1. **视觉编码器优化**：引入Window Attention（类似Swin Transformer），提升局部特征捕捉能力；MLP压缩token时扩展通道（如1280→2048），减少信息丢失。
2. **动态FPS+绝对时间编码**：抛弃固定2fps，按任务动态调整（如视频理解1fps、动作识别5fps），用文本时间戳（如“[0.5 second]”）标记帧，增强时间感知。

- **现状**：已半年未更新，推测后续版本将引入级联RL提升性能。

### Seed1.5-VL系列（字节-Seed）

- **Link**：Seed1.5-VL Technical Report（2025.08.27更新，77页技术报告）

![](15_论VLM近代史_img_28.png)

- **架构**：视觉编码器（Seed-ViT）+ MLP Adapter + LLM（Seed1.5-LLM），支持多分辨率图像/视频。

#### 核心组件：Seed-ViT

- 三阶段训练：

| 阶段 | 任务 | 细节 |
| --- | --- | --- |
| 1：MIM（掩码图像建模） | 自监督重建 | 屏蔽75%图像patch，以EVA02-CLIP-E为teacher，用余弦相似度损失训练student（Seed-ViT）。 |
| 2：原生分辨率对比学习 | 语义对齐 | 用SigLip loss（稳定对比训练）+ Superclass loss（构建多层次语义标签，如cat→animal）。 |
| 3：全模态预训练 | 跨模态对齐 | 加入音频模态，用MiCo框架编码视频/音频，与文本对齐。 |

#### 视频处理：Dynamic Frame-Resolution Sampling

![](15_论VLM近代史_img_29.png)

- 按任务动态调整FPS（如视频理解1fps、高动态任务5fps），帧前添加文本时间戳（如“[0.2 second]”），增强绝对时间感知（如动作识别中“第几秒做什么动作”）。

#### Post-Training：迭代式RLHF

![](15_论VLM近代史_img_30.png)

1. **SFT阶段**：

- 冷启动：1.3万高质量指令数据训初版模型。
- 数据筛选：从150万开源数据中聚类任务、降采样长尾，用初版模型生成回答，通过LLM-as-a-Judge和Reward Model筛选3万优质数据。

2. **Reward Model设计**：

- 输出“偏好决策”（如“Answer A is better”）而非标量分数，更贴合人类判断；数据含人工标注（1-5分+缺陷原因）与合成数据（明确Ground Truth任务的正负对）。

3. **RL阶段**：

- 用PPO训练，引入“tagging model”平衡任务分布，过滤低区分度prompt。
- **Hybird RL**：融合RLHF（通用任务）与RLVR（精确领域，如数学/OCR），共用critic网络，按任务调整KL惩罚系数。
- **Self-Improvement**：RL→收集优质回答→更新SFT模型→再RL，迭代提升LongCoT能力。

- **现状**：当前VLM榜单第一，工程细节（数据清洗、标注）极具参考价值。

### 其他系列（待补充）

- **GLM及CogVLM系列（智谱）**：CogVLM（视觉专家模块）、GLM-4.1V/4.5V（强化RL多模态推理）。
- **MIMO-VL（小米）**：[2506.03569]。
- **Skywork-R1V系列（昆仑万维）**。
- **ERINE（百度-文心一言）**：4.5版本开源。
