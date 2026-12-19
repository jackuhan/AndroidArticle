原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660572&idx=1&sn=c8c564a51f60334152cf618eee6e6184&chksm=87cc9abfb0bb13a9a4019b1e8c5f9913f5b3b8754f947bd0258fdcbbdf071315269698bc2269

# 大模型加速优化18：投机解码(Speculative Decoding)

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-02 15:10

![封面图](大模型加速优化18：投机解码Speculative_Decoding_img_15.jpg)


### 一、问题的提出

### 1.1 为什么要投机采样？

从本质上看，大语言模型（LLM）的推理就是逐词吐字的自回归（Autoregressive）生成流程。它看上去平平无奇，背后却压着一道极难绕开的性能天花板。

1. 内存墙：如今 LLM 的参数量轻易就跨过百 GB 门槛，而 GPU 核心里那点 SRAM 缓存根本装不下。每多产出一个 Token，就得把成批的模型权重从高带宽显存（HBM）搬运到计算单元。一旦请求的 Batch Size 偏小，Tensor Cores 便有大半时间处在“无米下锅”的闲置状态，算力被显存带宽牢牢钳制——这正是所谓的 Memory-bound 情形。

2. 串行依赖的枷锁：要拿到第 N 个 Token，前提是第 N-1 个 Token 已经确定。这层天生的先后次序，让单纯靠并行来提速单条序列的路子走不通。

正是被这种局面逼出来的一个巧思：对 Memory-bound 的负载而言，一次前向只算 1 个 Token 与一次并行算 5 个 Token，耗时几乎分不出高下。既然如此，何不一次多押几个词？

### 1.2 核心范式：Draft-then-Verify（先草拟，后验证）

投机采样的全部精髓就在于此，用一句话概括便是 “Draft-then-Verify”（先草拟、后验证）。

● 草拟（Draft）：先请一个更快、更轻量、也更廉价的“草拟模型（Drafter/Draft Model）”出手，把后面可能出现的一小截文字（比如 5 个 Token）抢先猜出来。

● 验证（Verify）：猜完之后，把这截候选文本原样交给目标大模型（Target Model）；凭借它强悍的并行算力，只走一次前向传播，就能一口气判定这些猜测是否“站得住脚”。

真正的奥妙在于那套概率学校验机制：它既能判出猜测的对错，又能在猜偏时悄悄做一次“无痕修补”，使最终输出的文本分布，与让大模型自己逐字生成所得的结果在统计意义上毫无二致。这份“无损性（Lossless）”，正是投机采样得以被业界普遍接纳的理论根基。

### 二、数学原理—— 无损性与期望加速的推导

接下来几节会沉到数学层面，把“投机采样到底会不会拖累模型效果”这一顾虑彻底讲清楚。

### 2.1 符号系统与终极目标

● 记词表为，已经生成的前缀序列记作。

● 目标模型分布：它描述的是目标大模型在拿到前缀后，生成下一个词为 的真实概率，即。这便是我们要对齐的“黄金标准”。

● 草拟模型分布：它给出草拟模型在同一前缀下，生成下一个词为的近似概率，即。算得快是它的长处，准不准另说。

目标很明确：构造一个采样算法，让它最终输出的任意 Token 的概率，都严格等于，与此同时，把调用目标模型做前向的次数压到最低。

### 2.2 单步改造拒绝采样（Modified Rejection Sampling）

话还得从最经典的拒绝采样讲起。它没法直接搬到 LLM 上：一旦“拒绝”，就得重新采样再验证，等于让大模型再跑一次完整前向，代价难以承受。投机采样正是在这里动的手术。相关论文见《Accelerating Large Language Model Decoding with Speculative Sampling》，原文链接：https://arxiv.org/pdf/2302.01318arxiv.org/pdf/2302.01318

具体拆成三步：

1. 草拟（Propose）：由草拟分布里抽出候选 Token![](大模型加速优化18：投机解码Speculative_Decoding_img_01.png)。

2. 判定（Accept/Reject Decision）：

![](大模型加速优化18：投机解码Speculative_Decoding_img_02.png)

3. 残差重采（Residual Resampling）：

![](大模型加速优化18：投机解码Speculative_Decoding_img_03.png)

无损性证明（The Proof of Losslessness）

![](大模型加速优化18：投机解码Speculative_Decoding_img_04.png)

![](大模型加速优化18：投机解码Speculative_Decoding_img_05.png)最终合并概率：

![](大模型加速优化18：投机解码Speculative_Decoding_img_06.png)

这段推导看着绕，其实换个比喻就好懂了，目标大模型的分布是我们真正想要的完美拼图，而草拟模型的分布不过是手里那张草稿拼图。 以词表里某个具体单词（比如 apple）为例：

![](大模型加速优化18：投机解码Speculative_Decoding_img_07.png)

![](大模型加速优化18：投机解码Speculative_Decoding_img_08.png)

### 2.3 链式验证（Chain Verification）与“红利 Token（Bonus Token）”

实践中，一次草拟K个 Token: 。 目标模型只需一次前向，就能并行算出全部 K+1 个位置的 logits。验证按链式推进：

![](大模型加速优化18：投机解码Speculative_Decoding_img_09.png)![](大模型加速优化18：投机解码Speculative_Decoding_img_10.jpg)

参考图

Bonus Token——Chen 等人画龙点睛的一笔 假如运气爆棚，K 个草拟 Token 全数通过，接下来会怎样？ 答案是我们白拿了 K 个正确 Token。而更妙的是，大模型在并行验证的过程中，第 K+1 个位置的概率分布其实早已算好；该分布建立在一条被完整验证过的正确前缀之上，可信度毋庸置疑。 于是我们大可以照常从这份分布里采一个 Token，当作“红利”一并送出。 一轮投机由此最多可产出 K+1 个 Token，理论加速上限被显著抬高。

### 2.4 期望加速比的量化分析

Leviathan 等人给过一条估算期望生成 Token 数的公式。若把平均接受率记作，那么每轮产出的 Token 数 N 就是一个被 K+1 截断的几何随机变量。 出处为论文《Fast Inference from Transformers via Speculative Decoding》，原文链接：

https://arxiv.org/pdf/2211.17192arxiv.org/pdf/2211.17192

![](大模型加速优化18：投机解码Speculative_Decoding_img_11.png)

这条公式其实在说一件事：草拟模型与目标模型的分布对齐程度（即接受率 ）直接决定了最终能快多少。

### 三、草拟器架构演进

理论既然立住了，工程侧便顺势掀起一轮又一轮的草拟器竞赛，目标始终是“更好、更快、更省”。

### 3.1 流派一：外部草拟模型（External Draft Model）

最朴素的做法，是挑一个同族的小尺寸模型（如 Llama-7B）替大模型（如 Llama-70B）打草稿。

● 优点：落地容易，目标模型一行都不用改。

● 缺点：得额外挂一个模型，显存占用随之上升；两个模型之间搬运 KV Cache 与 logits 也不免费；此外还要求二者的词表与架构对得上。

### 3.2 流派二：自投机与无模型（Self-Speculation / Model-Free）

为了省掉再部署一个模型的麻烦，社区把目光转向“自己给自己打草稿”，乃至完全绕开模型的路子。

● 纯检索 / 缓存 / 统计一路：

○ N-gram：拿当前上下文做 n-gram 匹配，用命中片段去推后续内容，vLLM 已原生支持。

○ Suffix Decoding：在 CPU 侧养一棵后缀树，把历史生成过的序列统统存进去。需要草拟时，用当前前缀在树里做一次快速检索，命中的后续序列即可充当候选。放到代码、SQL、Agent 这类高度重复的场景里，效果格外抢眼。

● 轻量参数扩展（PaSS）一路：

○ 这条路不碰模型主干，只在 Embedding 层塞进少量可训练的 look-ahead embeddings。推理时目标模型走一次前向，除了给出当前 Token 的 logits，还能借这些 look-ahead embedding 顺带“瞥见”往后几个草拟 Token。

### 3.3 流派三：结构化草拟——Medusa vs. EAGLE

这一路正是当下工业界（vLLM、TensorRT-LLM）押注的重点：直接改造目标模型的结构，把草拟能力内置进去。

按传统投机采样的玩法，得再拉一个 LLaMA-7B 来给 LLaMA-70B 当副手，显存开销陡增，分布式通信的延迟也变得难以忽略。

“能不能让大模型自己充当草拟器，一个额外网络都不加？” 揣着这个念头，2023 年末到 2024 年初，开源社区接连跑出两匹黑马——Medusa 与 EAGLE。二者同样采用树形验证，可在“怎样预测未来”这件事上，选了两条截然不同的岔路。

### Medusa —— 简单暴力的多头并行预测 (The Shotgun Approach)

参考来源：FasterDecoding/Medusa GitHub

核心理念：大模型最后一层的隐藏状态（Hidden State）已经把上下文信息压缩得相当充分，那何不直接拿它去预测后面好几个词？

● 架构设计（简单即正义）： Medusa 的改动小得惊人——就在目标模型顶层、原 Language Model Head 旁边，平排挂上 k 个极轻量的 MLP（多层感知机）预测头。

○ 原始 LM Head 照旧预测下一个词 t+1。

○ Medusa Head 1 越过一步，直接预测 t+2。

○ Medusa Head 2 则再往后一步，直指第 t+3 个词。

○ 多头并进，恰如希腊神话里那头蛇发的美杜莎。

![](大模型加速优化18：投机解码Speculative_Decoding_img_12.jpg)

● 草拟与建树逻辑： 推理时大模型只前向一次，拿到的不止 t+1 的概率，还连同 Medusa Heads 一并给出往后若干步的分布。 这些分布怎么长成一棵草拟树？Medusa 用的是笛卡尔积式拼接：Head 1 留 Top-2 候选、Head 2 留 Top-3 候选……交叉组合后得到一棵多分支候选树（如 [I, am, glad]、[I, feel, sad]），再交给大模型做一次 Tree Attention 验证。

● Medusa 的瓶颈：特征不确定性（Feature Uncertainty） 问题出在 Head 2 上：它预测 t+3 时，手里只有第 t 步的隐藏状态。换句话说，t+1 与 t+2 究竟落到了哪个词，它压根不知道，却要硬着头皮去猜 t+3。 从数学上看，这样的分布极度发散。举个现成的例子，前文是 “The capital of France is”，第 t 步停在 “is”：下一个词既可能是 “Paris”，也可能是 “space“。连下一词都未定，却要预测下下个词，模型能给出的分布自然糊成一团。于是 Medusa 只好把候选树堆得无比庞大去“碰运气”，验证阶段的算力因此被大量空耗。

● 工程妥协：放宽的接受标准（Relaxed Acceptance） 预测不准，接受率自然偏低。Medusa 在仓库里给出的补丁是一套并不严谨的 Typical Acceptance（典型截断接受）策略：靠松动阈值把速度换回来。严格说来，这已经放弃了理论上的无损（Lossless）承诺，生成分布可能相对原模型出现细微漂移。

### EAGLE —— 降维打击的特征级自回归 (The Sniper Approach)

🔗 参考来源：Lihui-Gu/EAGLE GitHub

核心理念：与其直接猜未来的 Token，不如去猜大模型下一层的上下文特征向量（Contextual Feature Vectors）。

EAGLE 的作者一眼看准 Medusa 卡在“特征不确定性”上，随之抛出自己的答案——Extrapolation Algorithm for Greater Language-model Efficiency。

![](大模型加速优化18：投机解码Speculative_Decoding_img_13.jpg)

Pipeline of EAGLE.

1. 架构设计： EAGLE 没走 Medusa 那套并行多头的老路，而是加了一个极其轻巧的单层 Transformer Block 充当 Auto-regressive Head。 它要预测的不是词，而是目标大模型倒数第二层的隐藏状态向量。

2. 精妙的自回归草拟过程（解决不确定性）： EAGLE 的草拟是一段极快的微型自回归循环，每一步耗费的算力都微乎其微：

● Step 1：取出大模型当前的隐藏状态，加上当前采样出的 Token Embedding ，一并喂给 EAGLE Head，由它预测下一步的隐藏状态。

● Step 2：把预测出的喂进大模型的 LM Head，马上得到下一个词的分布，并从中采出一个猜测词。

● Step 3（绝杀）：拿预测出的，再叠上刚猜出的那个词的 Embedding ，重新送回 EAGLE Head，继续预测。

看出来了吗？EAGLE 在草拟未来时，会把当前猜出的 Token 重新注回预测链路。 它相当于在特征空间里复刻了大模型的思考轨迹，Medusa 那种“闭着眼睛瞎猜”的窘境就此消解。

3. 性能与无损承诺的兑现：

![](大模型加速优化18：投机解码Speculative_Decoding_img_14.jpg)

EAGLE效果

● 高接受率：预测准了，EAGLE 长出的草拟树便格外瘦长。原仓库数据给出一组对比：树节点数量压得很低时，它的命中率仍明显高于 Medusa。

● 严格无损：Medusa 选择了妥协，EAGLE 却把话讲得很硬——“EAGLE is provably lossless.” 它老老实实照着前面推导的改造拒绝采样（Modified Rejection Sampling）框架执行，输出文本质量 100% 不打折。

● 极低训练成本：要训的只有一个单层 Transformer 加少量 embedding，代价自然小。EAGLE 报出的数字相当惊人：8 张 RTX 3090，1-2 天就能训完。反观大模型微调，动辄要在 A100 集群上耗掉数周。

4. vLLM 官方的偏爱： 翻一翻 vLLM V1 Engine 的源码（init_speculator）会发现，官方 API 示例中唯一被显式支持、并硬编码返回的 Speculator 正是 EagleSpeculator，其余一律抛 NotImplementedError。这份偏爱，足以说明 EAGLE 在工业落地中的稳定程度与工程口碑。

| 维度 | FasterDecoding / Medusa | Lihui-Gu / EAGLE |
| --- | --- | --- |
| 预测目标 | 并行预测未来的 Token | 自回归预测未来的 Feature |
| 草拟网络结构 | 多个并行的 MLP Head | 单个轻量级 Transformer 模块 |
| 特征不确定性 | 严重（后置Head不知前置Token） | 彻底解决（将猜测Token重新注入） |
| 草拟树形态 | 庞大、宽阔的笛卡尔积树（试错型） | 稀疏、细长的连通树（精准型） |
| 输出质量保证 | 采用 Typical Acceptance（近似无损） | 严格遵循 Rejection Sampling（绝对无损） |
| vLLM 工程集成 | 早期支持 / 需自行处理复杂语法同步 | V1 Engine 官方主推 |

### 3.4 验证的革命：树形验证（Tree Verification）

链式验证有个先天缺陷：只要某一环被拒，整条链便全部作废，效率极不划算。SpecInfer、EAGLE 等工作因此把树形验证引了进来。

1. 草拟 Token 树：草拟器先长出一棵带多条分支的候选 Token 树。

2. 展平与定制掩码：把树上全部节点按拓扑序摊平成一维序列，再为这次前向动态生成一张定制的 Attention Mask——保证每个 Token 计算注意力时只看得见自己在树上的祖先，兄弟与叔侄一概屏蔽。

3. 一次前向，全树验证：目标模型只走一次带定制掩码的前向，就能把树上每个节点的真实概率并行算出来。

4. 最长路径提取：收尾时自根节点出发，顺着所有被接受的边一路往下，挑出最长的那条路径，作为本轮输出。

这样一来，单次验证能覆盖的候选多了，平均接受长度随之上扬，吞吐量也就被大幅拉高。

### 四、2025-2026 一些研究—— 投机采样的未来形态

### 4.1 异构词表无损投机（Lossless SD for Heterogeneous Vocabularies）

● 历史难题：老一套投机采样硬性要求草拟模型与目标模型共用同一套词表（Tokenizer），模型的搭配空间因此被卡得很死。

● 破局之道：加载阶段先把两套词表的交集算好；推理时动态把草拟 logits mask 到交集空间内，采出的 Token ID 再映射回目标模型的词表空间。不同词表的模型由此也能做无损投机，工程上的束缚一下松开了。

● 原文链接：

https://openreview.net/pdf?id=vQubr1uBUwopenreview.net/pdf?id=vQubr1uBUw

### 4.2 投机式投机解码（Speculative Speculative Decoding, SSD）

● 现有瓶颈：“草拟—验证”这条链依旧串行，草拟器只能干等验证结果。

● 极致并行：趁着目标模型验证的那段“空窗期”，别让草拟器闲着——让它把各种可能的验证结局（第 1 位被拒、第 2 位被拒……）全部预演一遍，为每种走向提前备好后续分支并缓存。真实验证结果一到，直接从缓存里取对应分支，草拟阶段的延迟几乎被抹平。

● 原文链接：

https://openreview.net/pdf?id=aL1Wnml9Efopenreview.net/pdf?id=aL1Wnml9Ef

### 五、vLLM 源码

下面我们就拆开 vLLM，看看这些理论是怎样一步步落成可触可用的高性能实现的。

### 5.1 关键配置与方法枚举 (vllm/config/speculative.py)

代码链接：

https://github.com/vllm-project/vllm/blob/main/vllm/config/speculative.pygithub.com/vllm-project/vllm/blob/main/vllm/config/speculative.py

万事从配置起。投机采样的总开关与配置中枢，就是 SpeculativeConfig 这个类。

● method 字段：一个枚举，把 vLLM 在配置层面认得的所有投机方法都摆了出来，如 "ngram"、"medusa"、"draft_model"、"eagle" 等。

● 关键参数：

○ num_speculative_tokens (即 K 值)

○ speculative_token_tree：草拟树结构的配置入口。

○ parallel_drafting：并行草拟的开关。

● 工程含义：此处给出的不过是“蓝图”。某种方法能否真的跑起来，还要看后续引擎路径里有没有对应的落地实现。

### 5.2 无损验证核心 (vllm/v1/sample/rejection_sampler.py)

代码链接：

https://github.com/vllm-project/vllm/blob/main/vllm/v1/sample/rejection_sampler.pygithub.com/vllm-project/vllm/blob/main/vllm/v1/sample/rejection_sampler.py

vLLM 那套“无损拒绝采样”的心脏就在这里，RejectionSampler 类的写法颇值得一读。

● 接受判定 (Triton Kernel 内)：

○ 高效 Triton 内核里，每个草拟 Token 都并行算出 target_prob / draft_prob，再与一个 uniform_prob 随机数比大小。

○ 鲁棒性处理：draft_prob=0 这种边界情形被单独挑出来直接拒绝，免得除以零冒出 NaN。

● 残差分布采样 ：

○ 挑战：对残差权重 max(p-q, 0) 进行采样，标准做法是先全局求和做归一化，再用轮盘赌或 alias 方法采样。但在 10 万+ 的大词表上，全局求和（All-Reduce）是延迟的灾难。

○ vLLM 的 Gumbel/指数技巧：它换了一条等价的数学路径。对每个词的未归一化权重 ，计算一个“分数”  (其中  是均匀随机数)，然后取分数最小的那个词 argmin(S_v)。这在源码中体现为 prob = max(...) 与 inv_q (指数分布采样后取倒数) 相乘再 argmax。

○ 收益：全局归一化与大规模 Softmax 都被绕开，原本复杂的概率采样退化成一记简单的 argmax，延迟低到几乎可忽略。

● 采样参数的交互：

○ apply_sampling_constraints 这个函数专门打理 temperature、top-k、top-p，会在验证动手之前先把目标模型的 logits 变换一遍。

○ 性能陷阱：源码注释里点得很明白——top-k/top-p 离不开排序，词表一大就容易拖慢，反倒成了新的瓶颈。

● Bonus Token 实现策略：

○ 源码注释里藏着一个细节：Bonus Token 并非在 RejectionSampler 内部产生，而是先由外部 Sampler 采好再送进来。如此安排，是为了让 Bonus Token 也能灵活套用 top-p/top-k 等策略。

● 采样策略一致性：

○ vLLM 的 sampler 文档还交代了另一件事：贪心采样为何必须把输出分布改写成“被选 Token 概率=1”。根子在于投机解码的正确性，建立在“采样方法已被编码进概率分布”这一前提上。

### 5.3 V1 引擎路径：调度与并发 (vllm/v1/worker/gpu/model_runner.py)

代码链接：

https://github.com/vllm-project/vllm/blob/main/vllm/v1/worker/gpu/model_runner.pygithub.com/vllm-project/vllm/blob/main/vllm/v1/worker/gpu/model_runner.py

GPUModelRunner 负责驱动整张计算图，投机解码的逻辑就深嵌在它内部。

● 初始化：__init__ 里一旦发现 speculative_config 已启用，就会调 init_speculator 建出对应的草拟器实例（如 EagleSpeculator），顺带创建 DraftTokensHandler。

○ 硬编码限制：某些组合在这里被写死，比如 EAGLE3 不允许流水线并行度大于 1（pp_size>1），撞上就直接抛异常。

● 采样阶段：流程走到 sample() 会分岔；一旦发现草拟 Token 存在（input_batch.num_draft_tokens != 0），便转去调用 rejection_sample()。

● 统计与监控：num_drafts、num_draft_tokens、num_accepted_tokens 这类关键指标由 SpecDecodingStats（metrics.py）收集，最终回传前端供监控与分析使用。

● 与 Structured Outputs 的交互：

○ 一旦需要施加语法约束，DraftTokensHandler 就得把 GPU 上的草拟 Token 异步拷回 Host（CPU），交调度器校验。多出来的 D2H 拷贝与同步点，正是尾部延迟抖动的一大来源。

### 六、工程实践指南

### 6.1 配置与调参圣经

1. num_speculative_tokens（K 值）：K 抬得越高，理论加速上限越可观，可被拒的概率与随之而来的浪费也同步上涨。已有工作尝试动态调整 K，vLLM 社区在 PR 讨论里把它列为 eagle_dynamic 的攻关目标。

2. 草拟器选择：Chen 等人的实验给出了一个反直觉的结论——草拟器不必多强，只要它出 logits 的延迟与目标模型拉开足够差距就够了。

3. 采样策略一致性：草拟与目标模型必须在同一套采样语义（相同的 temperature、top-p）下做概率比较与残差采样，这一点不能含糊。

4. 与流水线并行的组合：vLLM 的文档与源码都在提醒，投机解码叠上流水线并行是有约束的，版本兼容与模型支持情况都得先确认。

### 6.2 Benchmark的正确姿势

先要绕开一个坑：只顾着追 tokens/s，质量悄悄滑坡却浑然不觉。

● 性能指标：

○ Inter-token latency (ms)：单个 Token 的端到端耗时（p50/p95/p99），也正是投机采样真正要啃下来的指标。

○ Throughput (tokens/s)：随并发（QPS）变化画出的吞吐量伸缩曲线。

○ 接受率相关：平均接受 Token 数与逐位置接受率（pos-wise），均可从 SpecDecodingStats 中取到。

● 质量指标：

○ 分布一致性检验：对无损要求极严的场景，可以固定随机种子，在大量 prompt 上比对采样分布的 KL/TV 散度；vLLM 文档亦强调，它已通过与原模型 greedy 等价的测试。

○ 任务评估：拿代码生成的 HumanEval pass@k 这类指标做对照，确认开启投机后任务分数没有下滑。PaSS 论文当初正是用 HumanEval 来验质量的。

全文从投机采样的数学思想讲起，一路走到各家架构的百花齐放，最后落回 vLLM 推理引擎里做了逐层拆解。若能对各位有所助益，便已足够。
