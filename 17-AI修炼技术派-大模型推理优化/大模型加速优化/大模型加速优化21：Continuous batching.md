原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660661&idx=1&sn=b36e2d7fdda1f585b593373fb015e09a&chksm=87cc9a56b0bb134009e38579f3446d44c1270671be050a543e075eac27a01ec5f1fef350881c

# 大模型加速优化21：Continuous batching

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-10 08:30

![封面图](大模型加速优化21：Continuous_batching_img_18.jpg)


本文介绍大模型服务请求调度优化技术 Continuous batching，它通过提升硬件利用率来改善系统的性能（吞吐量）。

## 一、批处理基本概念

### 单处理

所谓单处理，就是不成 Batch，或者说 Batch 中的数据量恒为 1：单个提示（Prompt）传入后直接被送入 LLM 做推理。

单条数据处理起来固然简单灵活，但一次仅能处理一条，GPU 资源利用率偏低。因此，实践中通常会把多条数据凑成一个批次处理，以此提高 GPU 的利用率。

### 静态批处理（static batching）

静态批处理的做法是把多个 Prompt 打包成一个批处理请求，待该请求中所有 Prompt 都完成后才返回响应，且在推理结束之前，批处理的大小始终保持不变。

![](大模型加速优化21：Continuous_batching_img_01.jpg)

与传统的深度学习模型不同，LLM 推理带有迭代性质，同一批次中不同序列的生成长度参差不齐。有些 Prompt 在批次中较早生成完毕，却仍要等该批次中最长的那条 Prompt 生成结束才能收工，GPU 因此得不到充分利用。

![](大模型加速优化21：Continuous_batching_img_02.jpg)

### 动态批处理（Dynamic batching）

动态批处理指的是：允许多个（或单个）推理请求被组合进同一个批次（该批次必须动态创建），以此把吞吐量做到最大。以 Triton 推理服务框架为例，它会对这些输入请求做批处理，本身不引入任何延迟；不过用户也可以为调度器设定有限的延迟窗口，好让动态批处理器收集到更多推理请求。

如下图所示，若不启用动态批处理，所有请求只能依次串行处理，意味着处理全部请求要耗费 5X ms。这种做法相当浪费算力，毕竟单个批处理所能承载的数据量远大于顺序处理。

引入动态批处理后，请求能被更高效地打包进 GPU 内存，速度显著提升；同时，由于更短的周期内可以处理更多查询，整体响应延迟也随之下降（处理全部请求约需 3X ms）。

若愿意引入一定等待、以便在一个批处理中凑齐更多推理请求，则处理全部请求约需 2.5X ms。

当然，上述推演都建立在理想状态之上。真实环境里并非所有执行单元都能完美并行，批次变大反而可能拉长执行时间。但无论如何，采用动态批处理确实能改善模型服务时的延迟与吞吐表现。

![](大模型加速优化21：Continuous_batching_img_03.jpg)

### 变长输入批处理（Ragged Batching）

Triton 提供了动态批处理能力，它把针对同一模型的多个请求合并处理，以获得更大吞吐。默认情况下，只有当请求中每个输入的形状完全一致时，动态批处理才会生效。若输入形状频繁变化，客户端就必须先把请求中的输入张量填充成相同形状，才能用上动态批处理。

Ragged batching 则提供了另一种思路：允许用户指定哪些输入可以跳过形状检查，从而免去显式填充。

以 Triton 为例，用户只需在模型配置中把 allow_ragged_batch 字段置位，即可把某个输入标记为 ragged input。

...

input [

{

name: "input0"

data_type: TYPE_FP32

dims: [ 16 ]

allow_ragged_batch: true

}

]

...

一个批次请求中如何处理不规则输入，取决于后端的实现方式。ONNX Runtime、TensorFlow、PyTorch 以及 TensorRT 等后端均要求模型把不规则输入当作一维张量接收，这些后端会把各请求的输入拼接进同一个一维张量。

由于拼接后的输入并不记录各请求的起止索引，后端通常要求模型额外接收一个批量输入，用以描述所形成批次的各种信息。

以下是一个变长输入批处理的示例：

假设模型接受一个可变长度的输入张量 INPUT，形状为 [ -1, -1 ]：第一个维度是批量维度，第二个维度承载变长内容。客户端先后发来形状为 [ 1, 3 ]、[ 1, 4 ]、[ 1, 5 ] 的三个请求。若想利用动态批处理，最直接的做法是把 INPUT 的形状声明为 [ -1, -1 ]，并假定所有输入都填充到同一长度，于是三个请求都变成形状 [ 1, 5 ]，Triton 便能将它们批处理成一个 [ 3, 5 ] 的张量送入模型。但这种做法会带来两份额外开销：一是填充张量本身，二是模型对填充内容所做的多余计算。下面是相应的输入配置：

max_batch_size: 16

input [

{

name: "INPUT"

data_type: TYPE_FP32

dims: [ -1 ]

}

]

若改用 Triton Ragged batching，模型应实现为接受形状为 [ -1 ] 的 INPUT，外加一个同样形状为 [ -1 ] 的批处理输入 INDEX，模型借助它来解读 INPUT 中的各个批处理元素。面对这种模型，客户端请求无需填充，按原样发送即可（形状分别为 [ 1, 3 ]、[ 1, 4 ]、[ 1, 5 ]）。后端会把输入拼接成形状为 [12] 的张量，其中包含 3 个请求的串联（3 + 4 + 5）。同时，Triton 还会生成形状为 [ 3 ]、取值为 [ 3, 7, 12 ] 的批量输入张量，用以标明每个批量元素在输入张量中的结束偏移。下面是相应的输入配置：

max_batch_size: 16

input [

{

name: "INPUT"

data_type: TYPE_FP32

dims: [ -1 ]

allow_ragged_batch: true

}

]

batch_input [

{

kind: BATCH_ACCUMULATED_ELEMENT_COUNT

target_name: "INDEX"

data_type: TYPE_FP32

source_input: "INPUT"

}

]

上述示例采用的是 BATCH_ACCUMULATED_ELEMENT_COUNT 这一类不规则批处理。

不过，ragged batching 能否用起来，取决于实际模型是否支持（即能否正确处理 ragged batch 与 index）。在 LLM 推理中这类需求相当常见，例如 TensorRT-LLM 在 kernel 实现时就已经把这种情况考虑在内。而在图像场景下，ragged batch 一般派不上用场。

### 连续批处理（Continuous Batching）

无论动态批处理还是静态批处理，其优势多体现在输入输出形状一致的请求场景中，靠此提升 GPU 利用率。然而放到自回归大模型推理场景下，二者都不太适用，因为同一批次内各条数据的输入与输出长度并不相同。为了让生成式大模型推理场景下的 GPU 利用率得到提升，Continuing Batching 应运而生。

Continuing Batching（在部分资料中也被称作 Inflight batching 或 Iteration batching）的调度思路是：请求到达后即被一同批处理，但它并不坐等批次内所有序列跑完，一旦某条输入提示生成结束，新的输入 Prompt 就会填补到它让出的位置上，因此 GPU 利用率明显高于静态批处理。由于每轮迭代的批处理大小都在变化，有些资料也把它叫作动态 Batching；为避免概念混淆，本文后续统一使用 Continuing Batching 这一名称。可以说，Continuous batching 几乎已是所有优秀 LLM 推理框架的必备技术。

![](大模型加速优化21：Continuous_batching_img_04.jpg)

### 静态/动态/连续批处理对比

● 静态批处理：客户端把多个 Prompt 打包成单个请求提交，待批次内所有序列都完成后才返回响应。多数推理服务都支持这种做法，但并非强制要求。

● 动态批处理：多个请求的 Prompt 在服务端内部被动态打包进同一个批次。总体而言，这种做法的表现不及静态批处理，但若响应较短或长度较为一致，则能接近最优水平；一旦各请求参数差异较大，效果就会打折扣。

● 连续批处理：请求一到达便被一同纳入批处理，但它并不等待批次内所有序列结束，而是在迭代推理这一层级把序列组合起来。相比静态批处理，其吞吐量可高出 10 到 20 倍，是目前最先进的做法。

![](大模型加速优化21：Continuous_batching_img_05.jpg)

## 二、ORCA 原理

目前主流 LLM 推理框架中的 Continuous batching，其思想基本都源自论文 Orca: A Distributed Serving System for Transformer-Based Generative Models；而在 vLLM 的推动下，Continuous batching 更是成为 LLM 推理框架的标配能力。各框架的差异主要体现在 prefill 的处理方式上，是把 prefill 单独拿出来处理，还是与 decoding 融合，融合又采用何种粒度，其中颇有讲究。下面来看 ORCA 的工作原理。

现有系统多以批次为单位处理请求，于是常出现两类问题：一是批次内某些请求已经提前完成，却要等整批结束才能返回客户端，延迟被拉长；二是新到达的请求必须等当前批次彻底处理完才能进入，排队时间增加。针对这些痛点，ORCA 给出了如下方案：

● 迭代级调度（Iteration-level Scheduling）：该机制提出以迭代为单位的调度方式，取代以整个请求为单位的调度。每完成一次迭代，就检查是否存在已经完成的请求，并将其生成的 Token 立即回传给客户端；新到达的请求同样有机会在当前迭代结束后被纳入处理，等待时间随之缩短。借助迭代级调度，调度器可以完全掌控每轮迭代处理多少请求、处理哪些请求，具体如下图所示。

![](大模型加速优化21：Continuous_batching_img_06.jpg)

● 选择性批处理（Selective Batching）：在启用批处理与迭代级调度的前提下，只对选定的少数算子施加批处理，即那些能够兼容形状不规则输入张量的算子。具体来说，线性层、层归一化、Add 与 GeLU 等非注意力算子无需区分张量元素属于哪条请求，可以放心合并；而注意力算子则必须保留请求这一维度，只在同一请求内部的 Token 之间计算注意力。选择性批处理正是把握了各类算子的这一差异：它把批次拆开，注意力算子按请求逐个处理，其余算子则以 Token 级（而非请求级）批处理的方式作用于不区分请求的 Token 上。由此，不同算子得以灵活地处理请求，避免因各请求 Token 数量不一而引发的批处理难题。如下图所示，Attn 前后分别插入了 Split 与 Merge 操作。

![](大模型加速优化21：Continuous_batching_img_07.jpg)

除此之外，作为一套分布式服务系统，ORCA 在实现上述两项技术的同时，还引入了模型并行策略（层内并行与层间并行等），以支撑超大规模模型。

![](大模型加速优化21：Continuous_batching_img_08.jpg)

ORCA 的系统架构由请求池、调度器与执行引擎三部分组成：调度器负责从请求池中挑出请求，执行引擎则负责执行模型的迭代计算。

![](大模型加速优化21：Continuous_batching_img_09.jpg)

### ORCA 与现有系统（FasterTransformer）流水线并行对比

在 ORCA 的调度器安排下，引擎中的 Worker 可以在多个批次之间流水线式地推进，调度器并不会等某个调度批次返回再继续，直到 n_scheduled（当前调度批次数量）追上 n_workers（工作线程数量）为止。这样一来，引擎中同时运行的批次数始终维持在 n_workers，每个 Worker 线程都在处理某个批次，不会出现空闲。图 8a 给出了 3 个 ORCA 工作线程的执行流水线，最大批次大小为 2。一开始，调度器按到达时间挑选请求 A 与 B，调度引擎处理包含这两个请求的批次（记为批次 AB），由 Worker1、Worker2、Worker3 依次处理。调度器要等到又注入了 CD、EF 两个批次之后，才去等待批次 AB 返回；批次 AB 一旦返回，请求 A 与 B 作为请求池中最早到达者，会再次被选中并调度。

反观现有服务系统与执行引擎之间的接口（例如 Triton 搭配 FasterTransformer），受请求级调度所限，在当前运行批次结束之前不允许再注入新批次。换言之，Triton 无法在批次 AB 尚未完成时把下一个请求 C 送进 FasterTransformer。为了在这种约束下仍能实现多个层间分区的流水线执行，FasterTransformer 只能把一个请求批次切成多个微批次，再让各分区在微批次之间流水线推进。图 8b 中，批次 AB 被拆成了两个微批次。由于每个分区是以批量的方式处理单个微批次（规模小于原始批次），批处理原本能带来的性能收益会被削弱；而微批次一旦取得过大，又容易产生较明显的流水线 Bubble。

于是，FasterTransformer 不得不在批处理效率（对应更大的微批次）与流水线效率（对应更少的流水线 Bubble）之间做取舍；而 ORCA 凭借迭代级调度，根本无需面对这一取舍，可以轻松地在不切分微批次的前提下流水线化地处理请求。

![](大模型加速优化21：Continuous_batching_img_10.jpg)

## 三、Continuous batching 在 LLM 推理框架中的应用

如前所述，Continuous batching 已在 LLM 推理框架中被广泛采用，下图亦可略见一斑；图中还一并列出了主流 LLM 推理的优化技术、具体实现与主要特性。

![](大模型加速优化21：Continuous_batching_img_11.jpg)

下面逐一梳理 Continuous batching 在各家推理框架中的具体应用。

### vLLM 中的 Continuous Batching

vLLM 依靠 LLM 引擎类 LLMEngine 接收请求并产出文本：它一方面接收客户端发来的请求，一方面驱动 LLM 生成文本。该类内部包含分词器、语言模型（可能跨多张 GPU 分布）以及用于存放中间状态的 GPU 显存空间（即 KV Cache），并借助迭代级调度与高效的内存管理把服务吞吐量做到最大。

每一次迭代级调度都发生在 step() 方法内部，也就是完成一次推理（prefill 阶段整体算作一次推理，decode 阶段则每迭代生成一个 Token 算作一次推理）。

step() 方法的整体执行流程如下：

● 步骤 1：确定下一轮迭代需要执行哪些序列，以及需要换入（CPU->GPU）与换出（GPU->CPU）的 Token 块。

○ 按照调度策略的设定，序列可能被抢占，也可能被重新排序。

○ 序列组（SG）指的是由同一条提示所生成的一组序列。

● 步骤2：由分布式执行器执行模型。

● 步骤3：对模型输出做后续处理，主要包括：

○ 与解码相关的输出结果。

○ 依据采样参数（是否启用 beam_search）结合模型输出，更新已调度的序列组。

○ 将已经完成的序列组释放掉。

● 最终，该方法会创建并返回新生成的输出结果。

![](大模型加速优化21：Continuous_batching_img_12.jpg)

vLLM 借助三个双端队列来组织全体用户请求的调度，分别是 waiting、running 与 swapped。

● waiting：收纳所有尚未完成 Prefill、处于等待状态的请求。

● running：收纳所有即将推理或正在推理的请求。

● swapped：收纳所有被临时换出至 CPU 内存的请求。

那么，vLLM 中的这三个队列是如何配合，从而确定当前 step 究竟该运行哪些请求集合的？

存在空闲 KV Block 内存时：把 waiting 队列中的请求移入 running 队列（waiting -> running）

当 KV Block 内存已无空闲时，就必须释放部分 KV Block 内存，才能继续下一轮迭代的 Token 生成；此时会按抢占策略的不同作出不同处理：

● 交换(Swapping)模式：把被抢占序列的块换出到 CPU 内存，等序列恢复时再换回 GPU（running -> swapped）。

● 重计算(Recomputation)模式：直接丢弃被抢占序列所占的块，待该序列恢复时重新计算，并将其视作一条全新的提示（running -> waiting）。

与 ORCA 的不同之处在于，vLLM 在 Batching 时把 prefill 与 decoding 拆开处理，一个 Batching step 只做 decoding 或只做 prefill。这样的实现比 ORCA 简单：prefill 阶段直接调用 xformers 完成计算密集的 attn 计算，decode 阶段则用自行编写的 CUDA PagedAttention 处理访存密集的 attn 计算。其中 PagedAttention 的核心思路是把 KV 缓存存放在不连续的内存空间中，将每个序列的 KV Cache 切分为若干块，每块容纳固定数量 Token 的 Key 与 Value，从而有效抑制注意力计算过程中的内存浪费。

但由于 Prefill 阶段会抢占 Decode 阶段所在的 step 优先执行，Decode 阶段只能排队等待；一旦输入的 prompt sequence length 偏长，就会带来更明显的延迟。

### DeepSpeed-MII 中的 Dynamic SplitFuse

背景：

当前系统实现连续批处理主要有两条路线。其一是 TGI 与 vLLM 的做法：生成阶段被抢占，先让出算力完成提示处理（TGI 中称作 infill），之后再恢复生成。其二是 Orca 的做法：它并不区分 prefill 与 decode 阶段，只要序列总数未触及固定上限，就把新提示直接塞进正在运行的批次。这两种路线都不同程度地需要暂停生成去处理长提示。为此，DeepSpeed-MII 提出了 Continous Batching 的一个变种 Dynamic SplitFuse，借助动态的提示与生成分解相统一的思路，进一步提升连续批处理的效果与系统吞吐。

工作原理：

DeepSpeed-MII 采用动态分割融合（Dynamic SplitFuse）策略：从提示中截取一部分令牌，与生成过程拼接在一起，使模型每次前向传递的大小保持恒定。具体而言，该策略包含两个关键动作：

1. 把长提示切分成若干较小的块，分散到多次前向传递（迭代）中调度，仅最后一次前向传递才真正执行生成。

2. 短提示会被拼合起来，恰好填满目标 Token 预算；为了精确命中预算，即便是短提示也可能被进一步拆分，从而让各次前向的大小保持整齐对齐。

动态分割融合（Dynamic SplitFuse）主要带来以下几方面的性能改善：

1. 响应更好：长提示不再需要一次超长的前向传递来处理，客户端因此获得更低的延迟；同一时间窗口内能够完成的前向传递次数也更多。

2. 效率更高：短提示被融合进更大的令牌预算之中，模型得以长期维持在吞吐量较高的运行状态。

3. 波动更小、一致性更好：前向传递的大小保持恒定，而前向传递大小恰恰是决定性能的主要因素，因此每一次前向传递的延迟都较其他系统更为稳定，生成频率同样如此。加之 DeepSpeed-FastGen 无需像以往系统那样抢占或长时间挂起提示处理，延迟自然更低。

由此，DeepSpeed-FastGen 能以尽可能快且不间断的生成节奏消费传入提示中的 Token，同时不断向系统注入新的 Token，系统利用率随之提高；与当时其他先进的 LLM 服务系统相比，它为所有客户端的流式生成带来了更低的延迟与更高的吞吐。

下图将 Orca、vLLM 与 DeepSpeed-MII 三者的连续批处理策略放在一起做了对照。图中每个块代表一次前向传递，箭头则表示该次前向传递中包含一条或多条生成中的 Token 序列。vLLM 在单次前向传递里只做一件事，要么生成 Token，要么处理提示，且提示处理会抢占 Token 生成；Orca 则在生成 Token 的同时以完整长度处理提示；DeepSpeed-FastGen 的动态分割融合走的是另一条路：对固定大小的批次做动态拼装，其中既包含生成 Token，也包含处理提示 Token。

![](大模型加速优化21：Continuous_batching_img_13.jpg)

### vLLM 与 DeepSpeed-FastGen 性能基准

测试在 NVIDIA A100-80GB GPU 上以 LLaMA-7B 模型展开，覆盖了若干典型场景。结果显示：当工作负载始终表现为长提示、短输出时，DeepSpeed-FastGen 的成绩更好；而在其余场景下，vLLM 的性能更占优势。

![](大模型加速优化21：Continuous_batching_img_14.jpg)

![](大模型加速优化21：Continuous_batching_img_15.jpg)

### LMDeploy 中的 Persistent Batching

LMDeploy 的 Persistent Batching（功能上等同于 continuous batching）落地在其 TurboMind 推理引擎中。TurboMind 的架构如下图所示，主要由三部分构成：对 LLaMA 架构模型的支持、persistent batch 推理模式，以及可扩展的 KV 缓存管理器。

+--------------------+

|        API         |

+--------------------+

|    ^

请 求  |    | 流式回调

v    |

+--------------------+    获取   +-------------------+

|  Persistent Batch  | <-------> |  KV Cache 管理器 |

+--------------------+    更新   +-------------------+

^

|

v

+------------------------+

|      LLaMa推理实现      |

+------------------------+

| FT kernels & utilities |

+------------------------+

实现 Persistent Batching 需要两个前提：一是设置请求队列，推理请求先入队；二是由 Persistent 线程从队列中取出请求进行处理。

Persistent 线程的执行逻辑如下：

● 该机制会事先准备好 N 个 batch slots。

● 一旦出现空闲 slots，请求就会被纳入 batch。而当某个请求的 tokens 全部生成完毕，它占用的 batch slot 会马上被回收，用于接纳新的请求。

● 当某个 sequence 命中缓存时，其历史 token 无需在每一轮重复解码，因此该 sequence 的 token 生成能够立即启动。

● 整个 batch 会按需自动扩容与收缩，以避免多余的计算开销。

![](大模型加速优化21：Continuous_batching_img_16.jpg)

在实际落地 Persistent Batching 时，通常还会叠加 KV Cache 的内存管理优化来进一步提速。TurboMind 中的做法是引入 KV Cache 管理器：它本质上是一个内存池对象，内部嵌入了 LRU 逻辑，因此整个管理器可视为一层 KV Cache 的缓存。其大致工作机制如下：

● KV Cache 统一由管理器负责分配，管理器按照预先设定好的 slot 数量划分空间，每个 slot 对应一个 sequence 所需的 KV 缓存。内存块的分配方式可配置为预分配、按需分配，或两者折中。

● 若来了新请求而缓存池中已无空闲 slot，管理器便依据 LRU 机制淘汰最近最少使用的 sequence，把它占用的 slot 让给新请求。

● 一旦某个 sequence 成功获得 slot，效果等同于缓存命中：它在缓存中已有的历史 KV 会被直接取出复用，无需再次执行 context decoding。

● 被淘汰的 sequence 并不会被彻底删除，而是被压缩成最精简的表示形式，例如 token IDs。等到后续再次出现相同的 sequence id 时（也就是 cache-miss 状态），这些 token IDs 会交由 FMHA 的 context decoder 解码，重新还原成 KV 缓存。

● 淘汰与格式转换全部由 TurboMind 内部自动完成，对使用者完全透明。站在用户视角，基于 TurboMind 的系统仿佛拥有近乎无限的设备显存。

除此之外，LMDeploy 也引入了 dynamic split & fuse。

### TensorRT-LLM 中的 in-flight batching

TensorRT-LLM 通过一个名为批处理管理器的组件来支撑请求的 in-flight batching（社区中也称 continuous batching 或 Iteration batching）。该技术的目标在于压缩请求在队列中的等待时间、免去为对齐形状而做的 padding，从而让 GPU 的利用率更高。

具体而言，该能力使得循环生成 Token 的每一轮迭代都能接纳新到达的请求，并把已经完成的请求及时交回。运行中批处理由 TensorRT-LLM 中名为批处理管理器的组件对外提供，该组件暴露了若干钩子，用户可注册函数指针，自行定义 TensorRT-LLM 读取新请求、以及把完成请求返回给调用方的方式。

### LightLLM 中的 Continues Batching

LightLLM 是一个用纯 Python 编写的 LLM 推理框架，其中同样实现了 Continues Batching，核心代码位于 RouterManager.loop_for_fwd()，Prefill 与 Decode 在同一个 step 内完成。此外，它针对 PagedAttention 做了改进，提出 TokenAttention——一种以 Token 为粒度管理键值缓存的注意力机制，能把内存碎片压到最低、实现高效的内存共享，同时也便于内存的快速分配与回收。这种更精细的内存管理方式进一步提升了内存利用率。该框架还集成了 SplitFuse 特性。

![](大模型加速优化21：Continuous_batching_img_17.jpg)

## 四、总结

本文首先对比了几种批处理基本概念的差异，随后着重阐述 LLM 推理框架中提升吞吐性能最为关键的 Continuous batching 技术，并逐一剖析该技术在不同框架中的落地实现。

参考文档：

● LLM 推理加速方式汇总

● 连续批处理

● LLM Inference: Continuous Batching and PagedAttention

● 借着triton inference server聊一下各种batching方法*

● Dynamic Batching & Concurrent Model Execution(triton)*

● Ragged Batching(triton)*

● Orca: A Distributed Serving System for Transformer-Based Generative Models

● The Batch Manager in TensorRT-LLM

● TurboMind 框架(TurboMind)

● LlamaBatch.cc(TurboMind)

● LMDeploy 大模型量化部署实践

● llm_engine.py(vLLM)*

● LLMEngine(vLLM)*

● vLLM Meetups

● 从continuous batching到vLLM中的batching*

● 图解大模型计算加速系列：vLLM源码解析1，整体架构

● 大模型推理核心技术之Continuous Batching和我的WXG往事**

● How continuous batching enables 23x throughput in LLM inference while reducing p50 latency*

● Notes on vLLM v.s. DeepSpeed-FastGen*

● DeepSpeed-FastGen：通过 MII 和 DeepSpeed-Inference 实现 LLM 高吞吐量文本生成

● continues_batch(LightLLM)

● SplitFuseBackend(LightLLM)
