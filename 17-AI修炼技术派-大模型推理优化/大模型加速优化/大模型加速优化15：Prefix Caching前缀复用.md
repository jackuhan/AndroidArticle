原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660538&idx=1&sn=0d52a62507c7f85f220e22c33dd801b8&chksm=87cc9ad9b0bb13cfc95faa0e8ea986a32a0d00fe8ea9a2666e15366d8f6d2436d6f23e9d7b89

# 大模型加速优化15：Prefix Caching前缀复用

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-10-29 08:30

![封面图](大模型加速优化15：Prefix_Caching前缀复用_img_36.jpg)


PagedAttention 解决的是单条请求内部的显存碎片问题，缓存本身并没有在请求之间流通。然而在多轮对话里，第二轮输入的 prompt 恰好等于上一轮的 prompt 再加上模型回复：

![](大模型加速优化15：Prefix_Caching前缀复用_img_01.jpg)倘若新一轮请求能够直接取用上轮已经算好的 KV 结果，实现跨请求的缓存复用，prefill 阶段的开销就会大幅下降，新请求的首 token 延迟（TTFT，Time To First Token）也随之降低。这一思路即 Prefix Caching：把系统提示与历史轮次对应的 K/V 张量留存下来，供后续请求直接取用，从而省掉首 token 之前的重复计算。本文聚焦多条序列共享同一段 prefix 的情形，挑选若干篇代表性工作，分别对应 prefill 计算、decode 计算与 prefix 缓存三条优化路线。

## 一、Batch Prompting

代码：https://github.com/xlang-ai/batch-prompting

### 问题场景

该工作瞄准的是 System 提示词场景——多条请求携带完全一致的前缀提示。它的着力点放在 prefill 阶段的注意力运算上，目标是削减这部分重复计算，下图给出该场景的计算形态。

![](大模型加速优化15：Prefix_Caching前缀复用_img_02.jpg)

### 优化方式

做法是把这些请求打包处理，让公共前缀只经历一次前向计算。原始流程里，句子 1 要对「System prompt + User prompt 1」做一次 prefill，句子 2 又要对「System prompt + User prompt 2」再做一次；两段 System prompt 内容完全相同，计算显然是重复的。Batch Prompting 的做法便是让这段 System prompt 只算一遍。至于具体实现细节，本节不再展开，一是原文缺少直观的示意图，二是后续若干工作给出了思路相近的解决方案。

## 二、RelayAttention

代码：https://github.com/rayleizhu/vllm-ra

### 问题场景

该工作同样面向 System 提示词场景，即多条句子共享同一段前缀提示，但优化重心落在 decode 阶段的注意力运算上，思路是把一部分 GEMV 转换成 GEMM，下图即该场景的计算示意。

![](大模型加速优化15：Prefix_Caching前缀复用_img_03.jpg)

1. 左图呈现的是单次 decode 的计算形态，此时 batch size 为 1，图中紫色区域对应 system prompt 部分，各条请求在这段上的数据完全一致；

2. 右图则是两条句子各自独立地执行注意力计算。因为 q 的长度恒为 1，两条句子分别退化成「向量 × 矩阵」的运算，如图所示。

3. 注意力环节主要包含两次 GEMV 操作（图中红色虚线框标出），其算术强度不足 1，属于典型的访存受限负载，因此提速的关键在于压低内存访问量。

### 优化方法

![](大模型加速优化15：Prefix_Caching前缀复用_img_04.jpg)上图展示了调整后的注意力执行顺序，其本质仍是分块 attention 的思路：把 K、V 切成两组，一组来自系统提示（key1、value1），另一组来自真实输入（key2、value2），随后让 query 分别与这两组做计算，整体仍然保持 attention 的语义。

1. 如左图所示，query 先与 system 段的 key/value 相乘。这里的关键在于该段 K、V 对两条请求完全相同，原本的两次 GEMV 因此可以合并成一次 GEMM，从而能够跑在 tensor core 上；

2. 随后沿用原有流程，计算 query 与真实输入段 key/value 的注意力；

3. 由于注意力被拆成两块分别求解，最终需要把两部分结果归并一次，归并方式与 FlashAttention 的做法相似；

完整算法流程见下图。

![](大模型加速优化15：Prefix_Caching前缀复用_img_05.jpg)

## 三、ChunkAttention

代码见：GitHub - microsoft/chunk-attention

### 问题场景

该工作面向的依旧是 System 提示词场景，也就是多条请求共享相同前缀。ChunkAttention 是一个前缀感知的自注意力模块，它能够在运行时识别出不同请求之间重合的提示前缀，并让这些请求共用同一份 K/V 张量，从而提升 KV 缓存的显存利用率。

需要把这里的 ChunkAttention 与 chunk prefill 区分开来：后者以及前面几篇工作关注的是 prefill、decode 两个阶段的计算过程，而本文着眼的是 KV 缓存本身如何组织与共享。

### 优化方法

1. prefix前缀树设计

KV 缓存需要具备前缀感知能力，也就是把全部解码序列的缓存按前缀树的形式组织起来，下图即为前缀树中 KV 缓存的存放结构。树中每个节点对应一个块 C，其中包含三项关键内容：

1. 一段长度为 c 的上下文 token 片段，被序列 Si 到 Sj 共同引用，用于支撑前缀树上的各类操作；

2. 形状为 b×h×c×d 的 key 张量切片，对应上述 c 个 token；

3. 与之配对的 value 张量切片——前缀树中从根到叶的一条路径即代表一条完整序列；

4. 以及插入、删除等基础操作接口。

5. ChunkAttention 默认使用基于内存池的分配器，同时维护已占用块链表与空闲块链表。申请新块时，分配器优先从空闲链表取出，取不到才向操作系统申请新内存。序列结束后，其占用的块会归还给分配器，但分配器并不把内存交还操作系统，以此规避反复分配带来的开销；用于对齐的那部分空间则会被闲置。若序列长度为 n，由此造成的显存损耗上界为 (c-1)/n。

![](大模型加速优化15：Prefix_Caching前缀复用_img_06.jpg)2. prefill 阶段的计算流程

预填充阶段会先做一次前缀检索，命中的提示前缀便不再重复计算 KV 投影与位置编码；未能命中的后缀 token 仍需照常完成 KV 投影与位置编码，之后按块切分并写回前缀树。

3. generate 阶段的计算流程

![](大模型加速优化15：Prefix_Caching前缀复用_img_07.jpg)

如上图，需要计算的块包括 C3、C4、C6、C5、C7，整体构成一张 DAG；计算次序本质上就是图的遍历次序，而遍历无非深度优先与广度优先两种。对应地，本文给出 chunk first 与 seq first 两种 generate 计算方式，并且二者并非二选一，而是配合使用：query 与共享 prefix 的部分按 chunk first 处理，与非共享后缀的部分则按 seq first 处理。下图把这套流程展示得很清楚。

![](大模型加速优化15：Prefix_Caching前缀复用_img_08.jpg)

既然注意力是分块求解的，各块的结果就必须再做一次修正合并，FlashAttention、RingAttention 里也能见到同类处理。

![](大模型加速优化15：Prefix_Caching前缀复用_img_09.jpg)

![](大模型加速优化15：Prefix_Caching前缀复用_img_10.jpg)

## 四、RadixAttention

代码：GitHub - sgl-project/sglang: SGLang is yet another fast serving framework for large language models and vision language models.

### 问题背景

该工作处理的仍是 System 提示词场景，即不同请求携带相同前缀提示，手段是把 prefix 对应的 KV 缓存留存下来，从而省掉相同前缀的 prefill 计算。就目标而言它与前文 Batch Prompting 一致，都是削减 prefill 开销，但路径不同：Batch Prompting 靠把多条请求合并来消解重复计算，本文则靠缓存 prefix 的 KV 结果达成同样目的。

### 优化方式

本文引入的是基数树（radix tree）结构，与前缀树相近，区别在于每个节点容纳的 token 数更为灵活。系统用它来维护「token 序列 ↔ KV 缓存张量」之间的映射关系；这些张量以分页方式存放在非连续显存中，单页大小恰好对应一个 token。显存容量终究有限，不可能无限制地堆缓存，因此必须配套淘汰机制：系统采用 LRU 策略，从叶子节点开始递归回收。在连续批处理下，正在被运行批次引用的节点不能被淘汰，于是每个节点都带一个引用计数，记录当前有多少在途请求用到它，计数归零才允许回收。前端每次仍把完整提示下发给运行时，由运行时自动完成前缀匹配、复用与缓存。下图演示了若干请求到达时基数树的维护过程；树本身常驻 CPU，维护成本极低。

![](大模型加速优化15：Prefix_Caching前缀复用_img_11.jpg)

下面这组示例按九个时间点展开，演示 RadixAttention 在 LRU 淘汰下的运作过程。图中记录了基数树随各类请求不断演变的状态，请求涵盖两轮聊天会话、一批少样本学习查询以及自一致性采样。每条边都带标签，代表一个子串或一段 token 序列；节点颜色则编码了状态——绿色为新加入的节点，蓝色表示该时刻被访问到的缓存节点，红色表示已被淘汰。

1. 步骤（1）：基数树初始为空。

2. 步骤（2）：服务收到用户消息“Hello”，模型回复“Hi”。系统提示“您是一位乐于助人的助手”、用户消息“Hello！”与回复“Hi！”被拼成一条边，挂到一个新节点上。

3. 步骤（3）：新提示到达，服务在基数树中检索到该提示的前缀（即对话首轮），直接复用其 KV 缓存，新增的一轮则作为新节点挂到树上。

4. 步骤（4）：另一段聊天会话开启。步骤（3）中的节点 b 被拆成两个节点，以便两轮会话共用同一段系统提示。

5. 步骤（5）：第二段会话继续推进。受显存上限约束，步骤（4）产出的节点 c 必须被回收，新一轮内容则挂到步骤（4）的节点 d 之后。

6. 步骤（6）：一条少样本学习查询到达并处理完毕，随后写入树中。由于该查询与已有节点不存在公共前缀，根节点被拆分。

7. 步骤（7）：又一批少样本学习查询到达，它们共用同一组示例，因此步骤（6）中的节点 e 被拆分出来供这批查询共享。

8. 步骤（8）：首段会话来了新消息。此时第二段会话的节点 g、h 因最久未被访问而被整体淘汰。

9. 步骤（9）：新请求要求对步骤（8）节点 j 中的问题再采样若干答案，大概率用于自一致性提示。为腾出空间，步骤（8）中的节点 i、k、l 被淘汰。

要提升缓存命中率，调度器必须感知缓存状态；否则在大批量请求涌入时，调度器在请求之间来回切换，很容易引发缓存抖动。算法 1 给出了 RadixAttention 在连续批处理下的缓存感知调度：核心不再遵循先来先服务，而是按请求匹配到的前缀长度排序。更进一步的做法是按子树权重分配优先级，即统计每棵子树（对应一段共享前缀）下挂载的请求总数，甚至把历史上被驱逐过的请求也计入权重。这种加权优先级能够利用 tree-of-thought 一类任务固有的树状局部性，尽量避免最不该发生的驱逐。

![](大模型加速优化15：Prefix_Caching前缀复用_img_12.jpg)

要让 KV 缓存复用真正跑出收益，离不开配套的 CUDA 内核。现有系统通常只实现两类内核——预填充与解码：前者假设 query 与 key 等长，后者假定 query 长度为 1。一旦引入缓存复用，这两类内核都无法直接套用。

为此 RadixAttention 新增了一个“扩展”内核专门处理这类计算，它既能从连续缓冲区读取 KV 缓存，也能从非连续的内存池中取数，且作为融合内核运行，不引入额外的拷贝开销。

## 五、cascade Inference

### 问题背景

本文场景依旧是 System 提示词场景，多条请求共用同一段前缀提示，优化目标锁定在 decode 阶段的注意力计算。

### 优化方式

文中把 prefill 称为多查询阶段（q 有多条），把 decode 称为单查询阶段。其前提是注意力支持分块求解，切分之后对各块输出做一次归并即可——序列并行、FlashAttention、FlashDecoding 等工作中都有类似论述，本节不再展开。下图给出 token id 为 1～6 时分块注意力的几种切分形态。

![](大模型加速优化15：Prefix_Caching前缀复用_img_13.jpg)

在上述分块注意力的基础上，完整流程如下图所示。

![](大模型加速优化15：Prefix_Caching前缀复用_img_14.jpg)

文中定义了两个算子：多查询注意力算子（原本服务于 prefill；如今多条请求被合并处理，即便单条请求在解码时只有 1 个 query，合并后依然会形成多个 query）与单查询批量解码注意力算子，后者也称合并算子。借助这两个算子，不同 KV 子集上的自注意力可以交给不同的实现去完成。针对含共享前缀的情形，文章给出如下分治方案：

1. 其一，用多查询注意力算子求 query 与共享前缀段 KV-Cache 之间的注意力结果；

2. 其二，用批量解码（单查询）算子求 query 与各自独立后缀段 KV-Cache 的注意力结果；

3. 其三，交由合并算子归总出最终的注意力输出。

图左侧是整体执行流程，不同颜色的矩形由 GPU 上不同的线程块负责。多查询算子经由速度更快的 SMEM 与寄存器访问 KV-Cache，单查询批量解码算子则经由较慢的 L2 缓存与全局内存取数。这样安排可以把共享前缀在共享内存上的复用做到最大，整体注意力计算因而更加高效。

对照前文的 RelayAttention 可以发现（见下图），两者的思路目前看是相通的。

![](大模型加速优化15：Prefix_Caching前缀复用_img_15.jpg)

## 六、Hydragen（Shared Prefixes）

### 问题背景

本文场景与前两篇一致，仍是 System 提示词下多条请求共享前缀的情形，优化点同样落在 decode 阶段的注意力计算上，与 RelayAttention、cascade Inference 属于同一路线。

### 优化方式

![](大模型加速优化15：Prefix_Caching前缀复用_img_16.jpg)

1. 左侧：一个典型的大模型推理场景——对话机器人同时处理大量序列，而这些序列共享很长一段前缀（系统提示）。

2. 中间：Hydragen 的整体思路，它把注意力拆成两部分——对共享前缀的注意力（跨 batch 内所有 query 合并计算）与对各自后缀的注意力（按序列独立进行）。

3. 右上：这种拆分让大量矩阵-向量乘被数量更少的矩阵-矩阵乘所替代。

4. 右下：改用矩阵-矩阵乘的意义在于，GPU 把越来越高的 FLOP 比例交给了专为矩阵乘法设计的张量核心。

与前文相同，这仍属于分块注意力计算，因此各块的输出需要再做一次修正归约，具体推导如下：

![](大模型加速优化15：Prefix_Caching前缀复用_img_17.jpg)

## 七、EfficientLongTerm Memory Management

本文场景同样是 System 提示词下多条请求共享前缀，手段是缓存 prefix 的 KV 结果，以消掉相同前缀的重复 prefill 计算。

它正是通过留存 prefix 的 KV 缓存来削减 prefill 开销，实现层面则建立在 vLLM 之上。

围绕这一目标，作者在 vLLM 中新增了若干能力：

1. 把 prefix 的 KV 缓存驻留在 GPU 显存中；

![](大模型加速优化15：Prefix_Caching前缀复用_img_18.jpg)

2. 显存容量终究有限，而 vLLM 原有的策略并不合理，因此实现了把 GPU 中的 prefix KV 缓存下沉到 CPU 内存；

![](大模型加速优化15：Prefix_Caching前缀复用_img_19.jpg)

3. 支持前缀 KV 缓存在 CPU 内存与磁盘之间换入换出；

![](大模型加速优化15：Prefix_Caching前缀复用_img_20.jpg)

4. 新的调度策略：优先调度那些前缀已落在 GPU 或 CPU 上的请求（此前仅支持 FCFS）；

5. 可配置的换出策略，支持 LRU、FIFO 与随机三种；

6. 预取机制：提前把数据从磁盘搬到 CPU、再从 CPU 搬到 GPU。

## 八、CachedAttention

这篇工作直指多轮会话的效率问题——除首轮之外，后续每一轮都存在大量重复计算。整体完成度相当高，尤其多轮场景下的实测表现令人印象深刻。其解决思路如下：

1. 用一个 session 把同一会话的多轮请求串联起来，轮次之间的 KV 缓存予以保留；

2. 会话何时结束无法预知，KV 缓存因此需要留存较长时间，继续占用显存并不划算，更适合放到 CPU 内存与磁盘上；

![](大模型加速优化15：Prefix_Caching前缀复用_img_21.jpg)

3. 缓存落在 CPU 上时，回载的性能就成了关键；按层加载可以让数据搬运与计算相互重叠；

![](大模型加速优化15：Prefix_Caching前缀复用_img_22.jpg)

4. 缓存若已落到磁盘，直接搬到 GPU 显然不合适，正确路径是先从磁盘读入 CPU，再按第 3 点的方式逐层送入 GPU；

![](大模型加速优化15：Prefix_Caching前缀复用_img_23.png)

5. 承接第 4 点，若等到请求真正开始计算才动手搬数据必然来不及；好在请求要在调度器里排队，调度器完全可以利用这段时间提前完成磁盘到 CPU 的加载；

![](大模型加速优化15：Prefix_Caching前缀复用_img_24.jpg)

6. 关于历史 token 超出上下文窗口后的处置，原文 3.4 节有专门分析，读者可自行参阅。

## 九、DeFT

文章见：DEFT: FLASH TREE-ATTENTION WITH IO-AWARENESS FOR EFFICIENT TREE-SEARCH-BASED LLM INFERENCE (https://arxiv.org/pdf/2404.00242v1）

本文面向大模型解码时采样数 n > 1 的情形。以 beam search 为例，一次采样会产出 n 条候选，它们共享同一段前缀，因而也落入 prefix sharing 的范畴。

针对 prefix sharing 场景，前文归纳的三类主要手段在此同样适用。

### prefill阶段优化

核心是复用 KV 缓存，共享前缀那部分无需重新计算；

代表工作如 ChunkAttention：

![](大模型加速优化15：Prefix_Caching前缀复用_img_25.jpg)

以及 RadixAttention：

![](大模型加速优化15：Prefix_Caching前缀复用_img_26.jpg)

### decode阶段优化

重点在于改进 decode 阶段的注意力计算方式——不同 query 在面对同一份共享前缀 KV 缓存时，存在重复访存与重复计算。

RelayAttention 的做法如下：

![](大模型加速优化15：Prefix_Caching前缀复用_img_27.jpg)

ChunkAttention 的做法如下：

![](大模型加速优化15：Prefix_Caching前缀复用_img_28.jpg)

Cascade Inference 的做法如下：

![](大模型加速优化15：Prefix_Caching前缀复用_img_29.jpg)

Hydragen（Shared Prefixes）的做法如下：

![](大模型加速优化15：Prefix_Caching前缀复用_img_30.jpg)

### 混合多级存储

这更接近一项配套技术：prefill 阶段的优化能否落地，取决于 KV 缓存能否被有效留存。

### 论文总结

![](大模型加速优化15：Prefix_Caching前缀复用_img_31.jpg)

若已熟悉前面几张示意图，可以直接看本文的总体架构图。如上图，下半部分是一棵树状的 KV 缓存存储结构，但文章并未涉及 prefill 阶段的优化，大概因为其出发点是改善采样时的 decode 效率；上半部分则是 decode 计算，与前面几篇大同小异——同期的几项工作思路本就高度趋同。差异在于计算次序：其他工作多为顺序执行，例如先算 Group 0，再并行算 Group 1 与 Group 2，而本文是把它们放在一起计算，如下图所示。

![](大模型加速优化15：Prefix_Caching前缀复用_img_32.jpg)

## 十、总结

至此共梳理了 9 篇工作。围绕大模型的 prefix 场景，注意力层面的优化可归为三大类，分别作用于 prefill 计算、decode 计算以及 KV 缓存的存储管理。

### 1. prefill计算减少

做法是构造前缀树来留存 prefix 的 KV 缓存，从而省去这部分缓存的重复计算；

代表工作为 ChunkAttention 与 RadixAttention。

![](大模型加速优化15：Prefix_Caching前缀复用_img_33.jpg)

### 2. decode计算分块

代表工作包括 Hydragen（Shared Prefixes）、cascade Inference 与 ChunkAttention。核心是把原本整体的 decode 注意力拆成分块计算：先求 query 与 prefix KV 缓存的结果（此处多个 query 合并后可与原有 KV 矩阵构成矩阵乘，从而交给 tensor core），再求 query 与后缀 KV 缓存的结果。

![](大模型加速优化15：Prefix_Caching前缀复用_img_34.jpg)

### 3. kv cache offload（GPU、CPU、SSD）

当 prefix 的 KV 缓存规模过大时，需要将其卸载到 CPU，代表工作是 Efficient LongTerm Memory Management 与 CachedAttention。前者偏重在 vLLM 上的工程实现，后者更关注卸载之后如何把数据搬运与计算做重叠。

![](大模型加速优化15：Prefix_Caching前缀复用_img_35.jpg)
