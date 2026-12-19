原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660748&idx=1&sn=faf852bab329ea68e41ec9f7bc2519d6&chksm=87cc99efb0bb10f941603b0c2664785ed1e3c28e703bc6ab65f60b3b143b8a45dc1f51940cb7

# 大模型加速优化24：Prefill/Decode 分离部署

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-13 08:30

![封面图](大模型加速优化24：Prefill_Decode_分离部署_img_05.jpg)


从计算芯片上的缓存、显存、内存一直到磁盘，都能算进存储管理的范畴；不管是离线存放的参数与缓存，还是在线进行的数据搬运与数据复用，本质都归属存储优化问题。这篇笔记会把重心放在 KVCache 上：面对当前大模型自回归的生成方式，它在内存和显存里如何摆放、如何管理、如何检索、如何传输、如何预测，都还有可优化的空间，最终目标是把服务质量整体提上去，把延迟压低、把吞吐拉高。

## 存储管理：

不妨先盘一盘当下大模型推理的内存管理新添了哪些难题。首要的一点是，Weights 与 KVCache 占掉了内存使用的大头；尤其到了长上下文场景，生成长度根本事先定不下来，可长可短，又不能粗暴地按上限提前把缓存空间分配好，于是空间该怎么给，就成了一件相当考验设计的事。

最 Naive 的做法是按每个请求的最大长度预先把空间划出来，浪费之大不言自明。再进一步，像 s3、FasterTransformer 会先预测一个长度，浪费能收窄一些，但碰上更复杂的情形依旧招架不住。于是就有了前面分析过的 PagedAttention (vLLM)：它借来操作系统里的分页（Page）思路做存储，让生成的 KVCache 以不连续的方式动态映射到预先分配好的物理块上，碎片因此大幅减少，实测也确实奏效。LightLLM 又在 vLLM 之上改用更细的粒度（以 Token 为单位）存放 KVCache，把不规则边界上的浪费也压了下去。可这又引出访问不连续的新麻烦，于是有了 FlashInfer 这类工作，专门给 KVCache 编排多样的数据布局；还有 arxiv2405 的 vAttention，用虚拟内存的办法来处理同一个问题。

近来还有不少序列并行方案把 KVCache 打散分布，再叠加上大批次推理任务的调度场景，也就是大 batch 之下，内存管理只会更棘手。不难看出，这块的研究问题到今天都相当硬。

而这篇要收拢的，是其中用分布式计算思路去解存储问题的一大类方法，也就是 Disaggregated inference——直译过来叫分散推理，或者更常说的分离式推理。

## 论文列表：

时间都集中在 2024 年 6、7 月，还热乎着。

- MemServe: Context Caching for Disaggregated LLM Serving with Elastic Memory Pool. arXiv 2406.17565
- Mooncake: Kimi's KVCache-centric Architecture for LLM Serving. arXiv 2407.00079

文中会提到的重要开源项目、地址以及部分相关论文如下：

- FlashInfer, GitHub - flashinfer-ai/flashinfer: FlashInfer: Kernel Library for LLM Serving
- LightLLM, GitHub - ModelTC/lightllm: LightLLM is a Python-based LLM (Large Language Model) inference and serving framework, notable for its lightweight design, easy scalability, and high-speed performance.
- s3: Increasing GPU Utilization during Generative Inference for Higher Throughput. arXiv 2306.06000
- Splitwise: Efficient generative LLM inference using phase splitting. arXiv:2311.18677
- DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving. arXiv:2401.09670
- Inference without Interference: Disaggregate LLM Inference for Mixed Downstream Workloads, arXiv:2401.11181
- vAttention: Dynamic Memory Management for Serving LLMs without PagedAttention, arXiv 2405.04437

## Disaggregated inference：

这几篇的标题里都带着同一个 Disaggregated inference，直译是分散推理，也叫分离式推理。DistServe 与 TetriInfer（两篇挂到 arxiv 的时间都是 2401，DistServe 的论文里引用了 TetriInfer，后面我们会顺带捋一下 TetriInfer 的大致思路）都讲到了 disaggregating prefill and decoding，说白了就是把 prefill 和 decode 的计算分派给不同的 GPU，跟更早的 Splitwise（arxiv 2311）是同一条思路。那阵子铺天盖地的 kimi chat mooncake 同样属于这类分散推理，而且是以 KVCache 为中心搭起来的分离式架构。它们共同的出发点在于 Prefill 与 Decode 两个阶段脾性不同：前者容易凑成大 batch，属于计算密集型；后者是自回归地一个字一个字往外蹦，属于访存密集型。

![图1](大模型加速优化24：Prefill_Decode_分离部署_img_01.jpg)

Splitwise 论文的出发点，是把不同代际的 GPU 划到不同分区里各尽其用：老卡与新卡的计算访存比并不相同，正好可以分派不同的计算任务，具体见下面七条 insight。至于中间要传的 embedding，**说到底就是 prefill 阶段产出的全部 KVCache**。从设计理念上讲，把 Splitwise 理解成**流水线并行**，传的无非是中间结果；可一旦改从内存管理的角度看 KVCache，得到的便是**统一的分布式系统视角**：decode 机器不再去 prefill 机器取数，prefill 机器也不再往 decode 机器送数，这已经不是一条单纯流水线的逻辑，而是**两边都往 pool 里写，decode 要用时再去 pool 里取**（prefill 同样会去取）。

借 佳瑞解读 里关于融合派与分离派分歧的说法，我把这两种理解称作**流水视角**与**统一视图**的差别。两者当然都站在分离派这边，但视角一换，看问题的路数就跟着变：统一视图下整件事更接近传统分布式系统，流水视角则总嫌不够周全。

写到这儿会发现，分离式系统已经被我们当成一台传统的分布式系统了，分布式系统里那套调度与优化手段也就都能搬过来用。当然，最让人放心不下的还是两段之间的通信——万一设备间带宽偏小、延迟偏高就麻烦了。眼下这些实验也都要靠 NVLink 撑着，才跑得动如此规模的同步与异步数据传输。

## Splitwise 中的 insight：

换个戏谑点的叫法，就是 decode 七宗罪：

- 不同推理服务面对的提示（prompt）和解码（decode）分布可能相去甚远，BurstGPT 里给过更直接的统计。
- 在混合连续批处理（mixed continuous batching）里，大部分时间都耗在 decode 阶段，因为这个阶段的 batch 实在太小。
- 对绝大多数请求而言，端到端（E2E，用户请求总时间）里占大头的仍是 decode 阶段，这一点和洞察 II 一致。
- prefill 阶段若想保住性能，批量大小反而得压着；相比之下 decode 阶段更吃大 batch，而且把 batch 拉大并不会带来什么副作用，吞吐却能上去。
- prefill 阶段的批量处理属于 compute-bound，decode 阶段则是 memory-bound。
- 从功耗角度看，prefill 阶段能把 GPU 的功率用起来，decode 阶段却用不上。
- decode 阶段完全可以挪到更便宜、峰值性能更低的硬件上跑，从而拿到更好的单位功率性能 perf per walt（Perf/W）和单位花销性能 perf per dollar (Perf/$)。

## MemServe ：

作者团队主要来自华为云、中国科学院大学、中国科学院信息与通信技术研究所以及北京大学。

![图2](大模型加速优化24：Prefill_Decode_分离部署_img_02.jpg)

MemServe 字面上像是 memory server，其实是 Memory-Enhanced Model Serving 的简称。它做的事，是在分散推理的 setting 下引入 MemPool——一个弹性内存池，用来管理**分布式内存**以及跨服务实例的 KVCache。KVCache 一膨胀，池子里的布局就成了大麻烦，于是这里加了一层索引机制：检索改由索引承担，相当于给 pagedattention 里的 page 配一个 id，再借别的检索机制把查找过程优化掉。文中给出的具体结构是 global prompt trees。

既然是统一架构，就会分出几种 instances 类型：P-only、D-only、PD-colocated（这里的 PD 指 prefill-decode）；对应到运行方式，又有 (1) PD-colocated（只启用第三种 instances）、(2) PD-colocated with caching、(3) PD-disaggregated（用前两种 instances，或混着用）、(4) PD-disaggregated with caching。先看结果，指标有三个：time-to-first-token (TTFT)、job completion time (JCT)、time-per-output-token (TPOT)。在 ShareGPT workload 的 JCT 上，4）PD-D + Mem Pool 相比 1）PD-C 提升 42%，4）PD-D + Mem Pool + Context Cacheing 还能再涨 29%；换到 LooGLE dataset，对应的两个数字是 10.8% 和 26.9%。

![图3](大模型加速优化24：Prefill_Decode_分离部署_img_03.jpg)

图中 SP instance 代表序列并行 sequence-parallel (SP)

再往下看 MemPool 本身是怎么搭的。作者先给出一个 PD-Basic，也就是 naive/vanilla 版本，其实就是 DistServe 和 Splitwise，拿来当优化的 baseline。接着是 PD-Caching-1/2/3 三级缓存设计：PD-Caching-1 只在 P-only instances 上开缓存，短板很明显——多轮长上下文对话里，P-only 节点得反复把 KVCache 转发给 D-only 节点，带宽浪费严重；PD-Caching-2 把缓存放到 D-only 也就是 decoder 节点上；再叠加上 PD-Caching-3，允许 P-only 与 D-only 互相传输并各自维护索引。此外还有一招邻近原则调度做优化，后面再补。这里的 Caching Pool 其实可以看成一种并未完全同步所有数据的异步共享机制：各类节点既要看住自己的缓存，也得按需把部分远程数据推过来或拉过去。

MemServe 的全局调度器一边统管整个框架与调度，一边维护 global prompt trees 全局提示树、locality-aware scheduling policy 本地感知调度等策略，用来优化内存与 KVCache 的管理。全局树型缓存由每个节点分布式地共同维护。调度时，请求的提示词会先对所有类型的树做一轮查询，完成全局检索，再由策略模块结合分布式负载情况，挑出公共前缀最长（也就是保留历史 KVCache 最多）的实例，把检索和访问效率做到最好。

## MoonCake：

出自月之暗面 KIMI chat 与清华。

再来看 Mooncake。有几篇博客写得都不错（方佳瑞：Mooncake阅读笔记，许欣然：关于 Mooncake 的碎碎念，章明星：在月之暗面做月饼），原作者自己也写过两篇，细节我就不铺开了，这里主要拿它和 MemServe 比一比。月饼的内核同样是一个以 KVCache 为中心的调度器，或者说解耦架构，也配了全局调度器；目标是在延迟最优的同时兼顾整体有效吞吐的最大化，这一点两家一致。区别在于 KIMI 当下访问量很大，是真正扛着高流量的工业项目，因此要直面高度过载的场景，而 MemServe 对多请求服务着墨不多。异构硬件 MemServe 也谈了，但针对性设计有限；Mooncake 则盯上 GPU 集群里没被吃满的 CPU、DRAM 和 SSD，想把这些资源都用起来。另外还有个小设计叫基于预测的早期拒绝策略，说得直白些，就是这一单这次不接了。

在部分模拟场景里，Mooncake 守着 SLOs 的同时吞吐最多能涨 525%；放到真实工作负载下，这套新架构让 Kimi 多接住了 75% 以上的请求，被拒掉的服务相应变少。

![图4](大模型加速优化24：Prefill_Decode_分离部署_img_04.jpg)

还有个近来常提的概念是**模型即服务（MaaS）**提供商。我倒更愿意把这类服务叫 **LLM/VLM/MLM Infer as a Service**，说到底仍是**模型推理即服务**。

Mooncake 的特点大致有几条：1）prefill 按分块/层来做，即 block/layer-wise 设计，也可以理解为把 pagedattention 里的 page 再切细一层；它同样有一个统一视角的 pool，统一管住 KVCache 的存储。2）传输走流式。3）与 continuous batch 结合，因而能撑起多请求服务系统。

说起来容易，落地难，所以作者给出了核心目标与几条主要洞见：0）**KVCache 的占用量会长期居高不下**。这个判断相当有分量，**只要长上下文的需求不变，这条结论就不会失效**。1）尽量复用 KVCache，既省计算资源，也省下分布式环节里搬去目标节点的耗时；复用过程用到了 Prefix Cache，和 MemServe 的 prompt tree 有几分像。2）把每个批次里的令牌数拉到最大，抬高模型 FLOPs 利用率。3）从远端调 KVCache 会拖长 TTFT（time-to-first-token），而 batch 一大会把 TBT（time-between-tokens）也推高（这里用 TBT 而非 MemServe 的 Time Per Output Token (TPOT)，两者差别在 作者解读 里讲得很细），Mooncake 取的是折中策略。4）KVCache 放在更低层级的存储上会更麻烦——内存低于显存，SSD 又低于内存。5）再加一层预测，用冷热温度衡量块被使用的频繁程度：最热的块复制到多个节点，最冷的则换出。

这几条在 MemServe 里提到得不算多，可它们本就是分布式系统优化里最寻常的议题。KIMI 的实践等于又一次验证了分布式计算系统的方法论；在人工智能大模型这类新技术的推动下，这套东西会一直保鲜，并持续演化去接住新的需求与挑战。

## TetriInfer：

全称是 Inference without Interference: Disaggregate LLM Inference for Mixed Downstream Workloads。作者班子和 MemServe 基本重合，看起来少了北大的几位；这篇比 MemServe 早发出不少，两篇解决问题的路子也不一样，算得上一次集成与推进。系统取名 TetriInfer，寓意是像俄罗斯方块那样把空间码齐，别留出零散空当。

作者做了大范围测试，从中得到一条 insight：把不同长度的 prefill 与 decode 请求混在一起，毫不意外地，所有组合都出现了明显互相干扰。比如不同长度的 prefill 混跑可能慢 10 倍，prefill 与 decode 混跑可能慢 5 倍，不同长度的 decode 混跑则可能损失 16% 吞吐。这部分的数据与结论，其实足以和前面 Splitwise 的 decode 七宗罪并列，后续工作很值得引用并接着往下挖。要解掉这些问题，靠的正是分离式推理做系统性处理，具体分三方面：1）限制 prefill 的 size，说白了就是挑到合适的硬件，让 batch 恰好卡在 compute-bound 与 memory-bound 的临界点。2）把 prefill 与 decode 拆到不同硬件上，这在 24 年 1 月还相当新鲜。3）调度 decode 阶段任务时避开热点，依据主要是对输出长度的预测。

---

1、近期的三篇推理技术综述——Towards Efficient Generative Large Language Model Serving: A Survey from Algorithms to Systems、LLM Inference Unveiled: Survey and Roofline Model Insights 以及 A Survey on Efficient Inference for Large Language Models——都专门给这块内容留了章节。

2、vAttention（微软印度做的）认为，vLLM 的 PagedAttention 为了支持分页得重写注意力核，软件复杂度因此上去了；它转而保留连续的虚拟内存，借系统现成的按需分页能力实现物理内存按需分配，从而动态管理 KVCache 内存。实验给出的结论是：比 vLLM 快 1.97 倍，单看 prefill 阶段比 FlashAttention 快 3.92 倍、比 FlashInfer 快 1.45 倍。这套方法是在底层打磨 pagedAttention 相关技术，立意和实现都偏底层，**但是没有开源**。想看细致解读可以读：BBuf：vAttention：用于在没有Paged Attention的情况下Serving LLM
