原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660626&idx=1&sn=5940ef8f2698ea390fff4602ddf67629&chksm=86d9b9c925a4b90e99fde4e92c52e0c847b0dabf4fbb1c136c82decc58d94e2f674d3a7a51e9#rd

# 大模型加速优化20：Chunked-Prefills详解

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-09 11:10

![封面图](大模型加速优化20：Chunked-Prefills详解_img_21.jpg)


这篇文章将剖析 Chunked-Prefills（分块预填充）的工作机制与设计原理。

## 一、传统 prefill 和 decode 阶段中存在的问题

每个大语言模型（LLM）的推理请求都会经历两个阶段：首先是 prefill 阶段，模型会处理整个输入 prompt 并生成第一个输出 token；随后进入 decode 阶段，模型会一次生成一个 token，直到输出完整的结果。

prefill 阶段能把整个输入并行处理，代价是延迟偏高，好处是 GPU 算力吃得比较满；decode 阶段每轮只算一个 token，单步延迟虽低，GPU 利用率却随之掉下来。正因如此，批处理（batching）在 decode 阶段收益最大，是抬高整体吞吐量的关键手段。可一旦落到真实服务里，多条请求混在一起调度，prefill 与 decode 就会彼此穿插，想同时守住高吞吐和低延迟并不容易。

## 二、Batching 的演进过程

### 2.1 Static Batching

Static Batching 是一种传统的大模型推理调度策略，其核心特点是：一旦构建了一个 batch，其中的所有请求将统一执行，直到全部完成后才释放资源并加入新的请求。

这种做法固然压低了 TBT 延迟，代价却是系统整体吞吐量下滑，GPU 资源也被白白闲置。

下面这张图演示了 Static Batching 处理 4 条推理请求的全过程。第一轮（图左）里，各请求依据提示词（黄色）各自产出一个 token（蓝色）。随着迭代轮次推进（图右），四条请求的生成长度逐渐分化，原因是它们触发结束标记（红色）的轮次并不相同。请求 3 在第二轮就已收尾，但 Static Batching 要求整个 batch 陪跑到最慢的那条请求（本例中是第六轮的请求 2），后面的迭代里 GPU 便只能空耗。

![](大模型加速优化20：Chunked-Prefills详解_img_01.png)Static Batching 采用的是固定的调度流程：调度器（Scheduler）每次从请求队列中取出一组请求（例如图中的 x1 和 x2），组成一个新的 batch，并交由执行引擎（Execution Engine）统一进行推理。只有当执行引擎完成该 batch 中所有请求的推理后，调度器才会开始处理下一轮 batch。由于 batch 中的所有请求必须一起行动，我们管这种调度策略叫 request-level schedule。

![](大模型加速优化20：Chunked-Prefills详解_img_02.png)图片来源：Orca: A Distributed Serving System for Transformer-Based Generative Models

Static Batching 的伪代码大致如下：

![](大模型加速优化20：Chunked-Prefills详解_img_03.png)图片来源：Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve

### 2.2 Continuous Batching

论文：

Orca: A Distributed Serving System for Transformer-Based Generative Models：https://www.usenix.org/conference/osdi22/presentation/yu

业界意识到传统方法存在效率低下的问题，并提出了更优的方案。Orca: A Distributed Serving System for Transformer-Based Generative Models 是 OSDI ’22 上发表的一篇论文，这是首个系统性解决该问题的工作。Orca 引入了 iteration-level scheduling，不再等待 batch 中所有序列生成完成，而是每轮迭代动态决定 batch 大小。这样一来，batch 中的某个序列一旦完成生成，就可以立即被替换为新的请求，从而相比 Static Batching 显著提升了 GPU 的利用率。

下图给出 Continuous Batching 处理 7 条推理请求的示意。左图是第一轮迭代结束时的 batch 状态，右图则是若干轮迭代之后的样子。只要某条请求吐出结束标记（EOS token），它的槽位立刻让给一条新请求（如 S5、S6、S7）。这样就不必等整批请求跑完才放新请求进场，GPU 利用率因此大幅提升。

#### ![](大模型加速优化20：Chunked-Prefills详解_img_04.png)2.2.1 Iteration-Level Scheduling

下展示了 ORCA 采用迭代级调度（iteration-level scheduling）时的系统架构与整体工作流程：

● ① 调度器先定下这一轮要跑哪几条请求。

● ② 随后由引擎对选中的四条请求（x₁, x₂, x₃, x₄）执行推理。若某条请求是第一次被调度，调度器会先把它的输入 token 交给引擎。本例中 x₃ 与 x₄ 都还没跑过任何迭代，于是调度器给 x₃ 送去 (x₃₁, x₃₂)，给 x₄ 送去 (x₄₁, x₄₂, x₄₃)。

● ③ 紧接着，引擎对这四条请求跑完一轮模型推理。

● ④ 最终为每条请求各带回一个新生成的输出 token（x₁₅, x₂₃, x₃₃, x₄₄）。

某条请求一旦推理完毕，就会被请求池剔除，同时通知终端把响应回给用户。

![](大模型加速优化20：Chunked-Prefills详解_img_05.png)图片来源：Orca: A Distributed Serving System for Transformer-Based Generative Models

#### 2.2.2 在 Iteration-Level Scheduling 中实现 Batching 的挑战

真正把 iteration-level scheduling 落地时，最棘手的一环是如何把批处理做起来。要让执行效率达标，执行引擎就得有能力把任意一组被选中的请求打包一起算；否则只能逐条串行处理，GPU 的大规模并行能力等于闲置。

可即便只有两条请求，也未必能在下一轮迭代里凑到一起算。原因是合批的前提不只是请求处在同一阶段，还要求两者的输入张量形状完全对齐。

一对请求若碰上下面 3 种情形，下一轮迭代就没法合批：

● 两个请求都处于 prefill 阶段，但输入 token 数量不同（例如 x₃ 和 x₄）。prefill 阶段的 Attention 是一次性并行处理整个 prompt 序列。如果两个请求的输入 token 长度不同，它们的输入张量在长度维度（L）上不一致，无法拼接成统一形状的 batch 张量 [B, L, H]，导致无法合批执行。请求 x₃ 的 prompt 长度是 2，输入张量形状为 [1, 2, H]；请求 x₄ 的 prompt 长度是 3，输入张量形状为 [1, 3, H]，无法拼接成一个 [2, L, H] 的张量，因此不能合批执行。

● 两个请求都处于 decode 阶段，但正在生成不同位置的 token（例如 x₁ 和 x₂）。 虽然 decode 阶段每次只处理一个 token，输入张量形状都是 [1, H]，但此阶段的 Attention 会依赖之前生成的所有 token（即使用 KV cache）。如果请求的生成位置不同，其 KV cache 长度也不同，导致 Attention 的 Key/Value 张量形状不同。

● 两个请求处于不同阶段：一个在 prefill，另一个在 decode（例如 x₁ 和 x₃）。 prefill 的一次迭代会并行处理所有输入 token，以提高效率，而 decode 阶段的一次迭代则只处理一个 token。

要化解上述难题，一条可行路径是：先在计算过程中找出各请求的共性，把能合并的部分合起来算，让批处理效率最大化；至于彼此不同的部分，则各自单独处理。

#### 2.2.3 Selective Batching

Selective Batching 的思路可以概括为一句话：能合批的算子就合批，不适合合批的算子就拆开单独算。

具体来说：

● 对于 preproj、postproj、FFN1 和 FFN2 这类线性变换或归一化操作，它们的计算与序列长度无关，只是在 hidden_size 维度上做线性转换，并且都需要从显存读取权重。因此，可以将 batch 内所有 token 拉平成一个二维张量，例如 x₃ 和 x₄ 的输入张量可以合并为一个形状为  的二维张量，一次算完全部相关操作。这样既简化了实现，又让权重加载的利用率明显提高，IO 次数随之减少，整体执行效率更高。

● 再看 Attention 算子：各请求的 mask、KV cache 与 token 位置往往各不相同，张量形状对不上，没法直接合并。Selective Batching 的做法是在进入 Attention 之前先把 batch 拆开，逐条请求单独算 Attention 分数，算完再拼回一个统一张量，供后续算子继续使用。由于 Attention 分数的计算不涉及显存里的模型权重，只用到此前生成的 Q、K、V 向量，这种拆分并不会引入额外的 IO 开销。

![](大模型加速优化20：Chunked-Prefills详解_img_06.png)图片来源：Orca: A Distributed Serving System for Transformer-Based Generative Models

##### 2.2.3.1 为什么在 Batch 中混合 Prefill 和 Decode 请求可以提升性能？

之所以把 Prefill 与 Decode 请求混在同一个 Batch 里能提速，是因为这两个阶段对 GPU 资源的消耗方式恰好互补，掺在一起调度更能榨出硬件潜力：

● prefill 阶段属于计算密集型（compute-bound），时间大多花在大规模线性变换与矩阵运算上，算力用得很满，内存带宽却闲着。此时 batch size 哪怕很小，prefill 吞吐量也很快逼近上限，继续加大 batch size（比如从 4 提到 8）带来的增益十分有限，算力吃满后甚至可能不升反降。

● decode 阶段则是内存密集型（memory-bound），大量时间耗在把 KV cache 和模型权重从显存搬进来，算力反而闲置。这时把 batch size 调大收益明显：多次权重与 KV cache 读取可以合并，IO 次数减少，原本空转的算力也被填上了活。

混合批处理的好处体现在：

● prefill 可以搭载（piggyback）在 decode 阶段剩下的那部分算力上跑，整体算力利用率随之抬高。

● decode 也能与 prefill 共用同一次权重读取，内存带宽压力减轻，带宽利用率提高。

● 两头兼顾之下，GPU 的计算单元与内存带宽都被吃得更透，整体吞吐与 QPS 有明显提升。

下展示了吞吐量随 batch size 变化的趋势。可以看出：decode 阶段的吞吐量几乎随 batch size 线性攀升；prefill 阶段则不然，即便只处理一条请求，吞吐也已接近饱和，再把 batch size 调大收效甚微。

![](大模型加速优化20：Chunked-Prefills详解_img_07.png)图片来源：Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve

prefill 和 decode 阶段在吞吐量扩展性上的差异，源于它们所执行的矩阵乘法形式不同：prefill 阶段执行的是（批量的）矩阵-矩阵乘法（matrix-matrix multiplications），而 decode 阶段执行的是向量-矩阵乘法（vector-matrix multiplications）。众所周知，当算术强度高于 GPU 的 FLOPS:内存带宽（FLOPS，floating-point operations per second，表示模型在推理过程中执行的浮点运算次数）比值时，内核属于 compute-bound 类型，能够高效地在 GPU 上运行。相反，算术强度较低的内核则由于受限于内存带宽，难以充分发挥 GPU 的计算能力，属于 memory-bound 类型。

下面这张图给出了 prefill 与 decode 两个阶段中各项操作的算术强度（arithmetic intensity）。可以看到，prefill 阶段即便 batch size 只有 1，各操作的算术强度依旧很高；到了 decode 阶段，这些操作的算术强度掉了两个数量级以上，只有当 batch size 拉高到 256 这种量级时，decode 才勉强开始变得计算密集。

![](大模型加速优化20：Chunked-Prefills详解_img_08.png)然而，将 batch size 扩展到如此之高在实际中几乎无法实现，因为每条请求的 KV cache 占用非常大。 例如，在 LLaMA-13B 模型上，使用 A6000 GPU，在序列长度为 1K 的情况下，最多只能容纳 18 条请求的 batch。因此，在当前可行的 batch size 范围内，decode 阶段仍然是内存瓶颈（memory-bound）。

图片来源：Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve

##### 2.2.3.2 Selective Batching 还存在什么问题？

回头再看 ORCA 的 Selective Batching 策略，会发现它的行为带着相当的随机性：一个 batch 里塞几条 prefill 请求、几条 decode 请求，并没有显式约束，只是照“先到先服务”的顺序随手拼出来。这就引出了几个问题：

● 若某个 batch 中包含大量 prefill 请求，或某些 prefill 请求本身 token 很长，就会导致 prefill tokens 占据大量计算资源，使整个 batch 变得 compute-bound；

● 相反，若 batch 中以 decode 请求为主，例如所有请求都处于推理阶段，或没有新的输入序列可调度，则该 batch 很可能是 memory-bound 的，导致算力无法充分利用。

● 流水线并行里，气泡同样会冒出来。

流水线并行（Pipeline Parallelism）固然能把大模型的并行规模撑大，却也带来一个典型副作用：流水线气泡（pipeline bubbles）。这里说的“气泡”，指的是各阶段计算量不均或相互等待所留下的 GPU 空闲时段，它直接造成资源浪费、吞吐下滑。

Orca 系统尝试通过 迭代级调度（iteration-level scheduling） 来缓解这一问题，但在实际推理中仍然可能出现气泡，主要原因包括：

● PB1：相邻 micro-batch 之间的 prefill token 数量悬殊。举例来说，设 AB 与 CD 是两个 micro-batch，且 AB 的 token 总数远多于 CD。GPU1 把 Cp 和 Dp 的 prefill 算完之后，还得等 GPU2 把 AB 的 prefill 也做完，才能接着跑 Ad1 与 Bd1 的 decode。这段时间 GPU1 只能干等，PB1 型气泡就此产生。

● PB2：prefill 与 decode 两个阶段的计算负载悬殊。这类气泡出现在两个阶段前后脚执行的时候。以 Ad1、Bd1 为例，它们的 decode 每次只处理一个 token，耗时极短；同一时刻 GPU2 却在跑 Cp 和 Dp 的 prefill，要处理多个 token，时间拉得很长。GPU1 因此迟迟接不上后续任务，资源白白闲置，PB2 气泡随之成形。

● PB3：decode 阶段的上下文长度不一致，导致耗时参差。decode 的计算开销与上下文长度（也就是 KV cache 长度）关系密切。各 micro-batch 中请求的上下文长短不一，decode 的耗时便随之分化，流水线上只能相互等待，PB3 型气泡由此出现。

![](大模型加速优化20：Chunked-Prefills详解_img_09.png)图片来源：SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked-Prefills

### 2.3 Chunked-Prefills

论文：

SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked-Prefills： https://arxiv.org/abs/2308.16369

Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve：https://arxiv.org/abs/2403.02310

Github：https://github.com/microsoft/sarathi-serve

为了进一步解决上述问题，Sarathi-Serve 提出了一种兼顾吞吐量与延迟的调度机制，其中包括两个核心设计思想：chunked-prefills（分块预填充） 和 stall-free scheduling（无阻塞调度）。chunked-prefills 将一个 prefill 请求拆分为计算量基本相等的多个块（chunk），并在多轮调度迭代中逐步完成整个 prompt 的 prefill 过程（每次处理一部分 token）。而 stall-free scheduling 则允许新请求在不阻塞 decode 的前提下，动态加入正在运行的 batch，通过将所有 decode 请求与新请求的一个或多个 prefill chunk 合并，构造出满足预设大小（chunk size）的混合批次。

Sarathi-Serve 沿用 iteration-level batching 的骨架，但有一处关键不同：它在吸收新请求的同时，给每轮迭代的 prefill token 数量设了上限。这一限制既压住了单轮迭代的延迟，又让延迟几乎与输入 prompt 的总长度脱钩。凭此，新 prefill 带来的计算对正在进行的 decode 阶段的 TBT 干扰被压到最低，高吞吐与低 TBT 延迟得以同时拿到。

另外，Sarathi-Serve 拼出的混合批次（同时含 prefill 与 decode token）在计算需求上接近均衡。再叠加流水线并行（pipeline-parallelism），就能搭出基于微批处理（micro-batching）的均衡调度，流水线气泡（pipeline bubbles）因此大幅收敛，GPU 利用率上升，部署既高效又易于横向扩展。

![](大模型加速优化20：Chunked-Prefills详解_img_10.png)图片来源：SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked-Prefills

落到实际调度上，Sarathi-Serve 先把正在跑的 decode 请求安排进去——每个 decode 只吃一个 token，又对延迟最敏感；调度器会依据 KV cache 的余量判断还能不能再塞 decode 请求。接着，系统在剩下的 token 预算里安排未完成的 prefill 请求：先把某一个 prefill 请求的 token 填满，再轮到下一个，预算够的话可以连着推进多个 prefill 请求。若预算还有富余，才会进一步把新的 prefill 请求拉进当前批次。

整轮调度中，decode 与 prefill 的 token 合计不会突破预设的 chunk size。

![](大模型加速优化20：Chunked-Prefills详解_img_11.png)注：论文中提到了两个相关概念：

● 其一是 token budget，含义比较清楚，指每轮迭代允许处理的 token 上限，也就是 chunk size 的封顶值；

● 其二是 chunk size，用法略显含混，时而拿来指 token budget，时而又表示某个 chunk 里实际包含的 token 数。

在 Sarathi-Serve 的代码实现里，chunk_size 专指每轮迭代的 token 数上限（即 token budget）。为免歧义，本文后文出现的 chunk size 一律按 每轮迭代的 token 上限 理解。

固定 chunk size 的默认取值为 512 个 token——这个数字是 Sarathi 论文结合硬件特性与性能分析实验推算出来的，目的是让单个 batch 的 GPU 计算饱和度达到最高。除此之外，Sarathi-Serve 还提供了**动态 chunk size **机制，走的是一种渐进分块的路子，用意是在首 token 延迟与整体吞吐之间找平衡。它把长提示词的处理拆成若干阶段：前期用较大的 chunk size（如 2048 个 token）快速推进，把首 token 延迟压下来；随着处理深入，chunk size 逐级收窄（最低降到 256 个 token），以免长提示词的后半程把其他请求堵住。

固定 chunk size 统计的是 prefill + decode token 的合计。举例来说，一个 512 token 的 batch 可能是这样凑成的：2 个 decode 请求（各 1 token）+ prefill 请求 1（400 个 token）+ prefill 请求 2（110 个 token）= 512 个 token。

动态 chunk size 则不同，它对处于不同阶段的 prefill 请求给出不同的额度。以 chunk_sizes 列表 [1024, 512, 256] 为例，一个 batch 可能由这些组成：2 个 decode 请求（各 1 个 token）+ prefill 请求 1（250 个 token，阶段 3）+ prefill 请求 2（772 个 token，阶段 1，1024-2-250=772）= 1024 个 token。

#### 2.3.1 Stall-Free Scheduling 和其他调度策略的对比

按 Sarathi-Serve 的设计意图，prefill 与 decode 两个阶段都不该出现停滞（stall）。在作者眼中，其他推理系统（如 vLLM、Orca、FasterTransformer）的调度策略多少都存在“舍一方保一方”的取舍：

prefill 优先的调度策略（prefill-prioritized schedules）：

● vLLM 倾向于一次塞进尽可能多的 prefill 请求，等这批 prefill 全部算完才回头处理 decode，decode 因此被堵住，TBT 延迟随之升高。

● Orca 与 vLLM 都走 FCFS（先来先服务）的 iteration-level batching，也同样把 prefill 排在前面。两者的差别在 batch 怎么组：vLLM 只允许纯 prefill 或纯 decode 的 batch，Orca 则允许 prefill 与 decode 混在同一个 batch 里。可即便如此，Orca 的混合 batch 一旦碰上长 prompt，执行时间照样拉长，decode 依旧受牵连，阻塞难以避免。

decode 优先的调度策略（decode-prioritized schedules）：

● FasterTransformer 走的是 request-level batching：只要当前请求的 decode 还没跑完，就一个新请求都不调度。比如下图里，请求 C 和 D 的 prefill 只能干等，直到 A、B 彻底退出系统才轮得上。这一策略能把 TBT 延迟压得很低，代价则是系统整体吞吐量被牺牲。

无阻塞（stall-free）的调度策略：

● Sarathi-Serve 同样允许 prefill 与 decode 并行推进，但与 Orca 不同的是，它对每个 batch 里的 prefill token 数量做了精细约束，使 decode 几乎不受干扰。对比 FasterTransformer，Sarathi 的 decode 时间只是略微拉长（对照图中 Sarathi-Serve 的绿色块与 FasterTransformer 的红色块，绿块仅长出一点），吞吐量却提升明显，低延迟与高吞吐就此兼得。

![](大模型加速优化20：Chunked-Prefills详解_img_12.png)图片来源：Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve

注：vLLM 如今已支持 chunked-prefills 与混合 batch，上文对 vLLM 的描述反映的是论文撰写当时的实现状态。

#### 2.3.2 混合 Batch 的性能提升效果

下面这张图记录了 A6000 GPU 上运行 LLaMA-13B 时，几种不同 batch 组合方式下单个 token 的处理耗时（单位：毫秒）：

● 只含 prompt 的请求（prompt 长度 1024，batch 大小为 4）；

● 只含 decode 的请求（batch 大小为 4，序列长度 1024）；

● 一个混合 batch，由 1 个长度 1021 的 prefill 请求与 3 个 decode 请求组成。

结果很直观：混合 batch 把单 token 的解码耗时压低了整整一个数量级，整体推理效率大幅提高，而 prefill 阶段的耗时几乎没变。

![](大模型加速优化20：Chunked-Prefills详解_img_13.png)图片来源：SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked-Prefills

#### 2.3.3 Chunked-Prefills 的开销

chunked-prefills 的额外开销主要有两个来源：

● 其一，chunk size 收窄之后，chunked-prefills 的算术强度会随之下滑，GPU 利用率被拉低，prefill 阶段的效率因此受影响。下图是 Yi-34B 模型上 chunking 对整体 prefill 时延的影响。与预期一致，chunk 切得越细（例如 size 取 512），额外开销越大；不过总体上，开销增幅始终没超过 1.25 倍，仍在可接受区间。

![](大模型加速优化20：Chunked-Prefills详解_img_14.png)图片来源：Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve

● 其二，chunked-prefills 会给 Attention 计算添一点额外开销：每个 chunk 做 Attention 时，都要把该请求此前所有 chunk 的 KV cache 从 GPU 内存里再读一遍。如下图所示，在 prompt 前向传递结束之前，各次 chunked-prefills 操作的 FFN 计算量完全一致；但自第二个 chunk 起，每个 Attention kernel 都得重新读取前面全部 token 的 KV 对。举例来说，把一个 prefill 序列切成 N 个 chunk，第一个 chunk 的 KV cache 会被读 N 次，第二个被读 N−1 次，往后依次递减。

![](大模型加速优化20：Chunked-Prefills详解_img_15.png)图片来源：SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked-Prefills

这部分多出来的 Attention 计算固然要付出代价，但 Attention 在整个前向传递中的占比本就不大（见下图），对端到端 prefill 效率的影响因而并不明显。

下图把 prefill 与 decode 阶段的计算时间拆成线性操作（linear）、注意力机制（Attention）和其他部分，并给出各自的耗时占比。可以看到，线性操作吃掉了执行时间的大头。Attention 的开销虽随序列长度呈平方增长，可即便在较长序列下，线性操作的耗时占比仍超过 80%。由此可见，想提升大模型推理效率，优化线性操作是关键；而前文已经说过，preproj、postproj、FFN1、FFN2 这类线性操作恰好能靠批处理提效。

![](大模型加速优化20：Chunked-Prefills详解_img_16.png)图片来源：Taming Throughput-Latency Tradeoff in LLM Inference with Sarathi-Serve

#### 2.3.4 如何确定最佳的 Chunk Size

在延迟（TBT）目标与 prefill 开销之间寻求平衡

chunk size 调小有利于压低 TBT 延迟——每轮 iteration 涉及的 prefill token 更少，跑得自然更快。

不过 chunk size 若压得太小，也会连带一串问题：

● 每个 chunk 做 Attention 都要重复读取之前的 KV cache，内存访问负担加重；

● 算术强度走低，GPU 利用率随之下降；

● kernel 启动的固定开销出现得更频繁，整体效率被拖累。

所以定 chunk size 时，得在 prefill 的计算开销与 decode 的延迟之间找到合适的支点。做法是：一次性对 token 数各异的 batch 做 profiling，在不触碰 TBT SLO 红线的前提下，测出单个 batch 能容纳的最大 token 数，据此反推 chunk size。论文里用工具 Vidur 把这套流程自动化，最终配置既能顶住吞吐量，又能把延迟控住。

避免 tile quantization 效应

GPU 做矩阵乘法一般按 tile 分块执行（例如 tile size = 128），只有矩阵维度正好是 tile 的整数倍，资源利用率才最高。

若 chunk size 稍稍越过 tile size 的整数倍（例如 257），thread blocks 里就会有一部分线程闲置，或者去做无效计算，也就是所谓的“空转”，计算时间会突然蹿高。下图呈现的正是这一幕：**当序列长度从 256 增加到 257，仅增加 1 个 token，延迟却从 69.8ms 飙升至 92.33ms，涨幅高达 32%**。

![](大模型加速优化20：Chunked-Prefills详解_img_17.png)图片来源：SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked-Prefills

序列长度正好落在 tile size（128）的整数倍上——如 128、256、384——运行时间爬升得比较平缓；一旦稍稍越过 tile 边界（比如从 256 走到 257），计算时间就会陡然拉高。

根源在于 GPU 的矩阵乘法以 tile 为单位并行推进，维度若非 tile 的整数倍，就会有部分 tile 用不满，计算资源白白浪费——这就是所谓的 tile quantization overhead。

要避开这个坑，推荐这样做：挑选合适的 chunk size，让它与搭载（piggyback） 的 decode token 数相加之后正好是 tile size 的整数倍，矩阵维度保持对齐，计算效率才能最优。

## 三、vLLM 中设置 Chunked-Prefills

在 vLLM v1 中，chunked-prefills 是默认启用的。在 vLLM 中可以通过调整 max_num_batched_tokens 参数来优化性能：

● 设置较小的值（例如 2048）可以提升 token 间延迟（ITL，Inter-Token Latency， 也就是 TPOT），因为每轮调度中 prefill token 更少，不会拖慢 decode 的执行；

● 取较大值则能改善首 token 响应时间（TTFT，Time To First Token），因为每轮能吞下更多 prefill token；

● 如果追求最佳吞吐量，建议将 max_num_batched_tokens 设置大于 8096，特别是在使用小模型和大显存 GPU 的场景下。

```
from vllm import LLM
 
# Set max_num_batched_tokens to tune performance
llm = LLM(model="meta-llama/Llama-3.1-8B-Instruct", max_num_batched_tokens=16384)
```

借助 benchmark_throughput.py 脚本，可以在自己的 GPU 服务器上把各种参数组合都试一遍，从中挑出最优配置。

执行下面的命令即可装好 vLLM 并拉取测试数据集：

```
# 安装 uv，管理 python 虚拟环境
curl -LsSf https://astral.sh/uv/install.sh | sh
source$HOME/.local/bin/env

# 安装 GPU Driver
wget https://cn.download.nvidia.com/tesla/565.57.01/NVIDIA-Linux-x86_64-565.57.01.run
sh NVIDIA-Linux-x86_64-565.57.01.run --silent

# 安装 CUDA Toolkit（如 nvcc、include、lib64）
sudo apt update
sudo apt install -y nvidia-cuda-toolkit

# 创建 python 虚拟环境
uv venv vllm-demo --python 3.12 --seed
source vllm-demo/bin/activate

# 安装 vLLM
uv pip install vllm
# 安装 benchmark 所需依赖
uv pip install pandas datasets

# 下载测试数据集
git clone https://github.com/vllm-project/vllm.git
cd vllm/benchmark
wget https://huggingface.co/datasets/anon8231489123/ShareGPT_Vicuna_unfiltered/resolve/main/ShareGPT_V3_unfiltered_cleaned_split.json
```

benchmark_throughput.py 的主要参数如下：

● --model：指定要测试的模型。

● --dataset：指定测试数据集。

● --max-model-len：设定单条请求的最大序列长度（默认值: 取自模型配置，例如 deepseek-ai/DeepSeek-R1-Distill-Llama-8B 中该参数为 131072，而这个长度至少要 16.00 GiB 显存来存放 KV cache，显存不够时可适当调小）。输入提示一旦超过该值，vLLM 会直接报错并拒绝处理该请求。

● --max-num-batched-tokens：设置单次迭代中处理的最大 token 总数（默认值: 对于启用分块预填充的情况为 2048，否则为 max(max_model_len, 2048)）。max-num-batched-tokens 也就是 token budget，决定了单次迭代中 chunk size 的上限，而实际的 chunk size 会根据当前批处理中的其他序列和剩余的 token budget 动态计算。

● --num-prompts：指定基准测试要处理的 prompt 数量。（默认值: 1000）

```
# vLLM v1 中默认开启 chunked-prefills，可以通过 --no-enable-chunked-prefill 参数禁用
python benchmark_throughput.py \
--backend vllm \
--model "deepseek-ai/DeepSeek-R1-Distill-Llama-8B" \
--dataset ShareGPT_V3_unfiltered_cleaned_split.json \
--max-model-len 8192 \
--max-num-batched-tokens 2048 \
--num-prompts 1000 \

# 输出结果
Throughput: 4.85 requests/s, 2007.66 total tokens/s, 962.92 output tokens/s
Total num prompt tokens:  215196
Total num output tokens:  198343
```

## 四、总结

本文梳理了大模型推理中 prefill 与 decode 在资源利用上的差异，以及由此衍生出的调度难题，并回顾了调度策略从 Static Batching 走向 Continuous Batching 的演进脉络。针对传统静态调度与迭代调度里普遍存在的资源浪费和延迟问题，Sarathi-Serve 给出了 chunked-prefills 与 stall-free scheduling 两套机制：把长 prompt 切成多个小块，再与 decode 请求混合调度，高吞吐与低延迟因此得以兼顾。

## 五、附录

### 5.1 推理中衡量延迟的几个术语

● TTFT（Time To First Token）：从用户发出请求，到模型吐出第一个 token 所耗的时间，用来衡量 prefill 阶段的性能。

● TBT（Time Between Tokens）：相邻两个 token 生成之间的间隔时长，反映单个 token 的生成快慢。

● TPOT（Time Per Output Token）：全部输出 token 的平均生成耗时，也叫 ITL（Inter-Token Latency），反映整体生成效率。

整体响应延迟可按下面的公式估算：

### 生成数![](大模型加速优化20：Chunked-Prefills详解_img_18.png)5.2 Batch 机制

在经典的批处理机制中，每次迭代时，Transformer 层会接收一个形状为 [B, L, H] 的三维输入张量，该张量是通过将一个 batch 中多个请求的 [L, H] 输入张量拼接而成的。其中：

● B 表示 batch 大小（请求数量）。

● L 表示每个请求中一起处理的 token 数。

● H 表示模型的隐藏层维度（hidden size）。

设想一个 batch 里有 2 条请求，每条当前各需处理 3 个 token，模型 hidden size 取 10。这两条请求的输入张量分别是：

请求 1 的输入张量 [3, 10]：

```
[
  [0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0],   ← 第 1 个 token
  [1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8, 1.9, 2.0],   ← 第 2 个 token
  [2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8, 2.9, 3.0]    ← 第 3 个 token
]
```

请求 2 的输入张量 [3, 10]：

```
[
  [0.0, 0.1, 0.0, 0.1, 0.0, 0.1, 0.0, 0.1, 0.0, 0.1],
  [0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2],
  [0.3, 0.3, 0.3, 0.3, 0.3, 0.3, 0.3, 0.3, 0.3, 0.3]
]
```

合并后，整体输入张量为 [2, 3, 10]：

```
[
  [   ← 请求 1
    [0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8, 0.9, 1.0],
    [1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8, 1.9, 2.0],
    [2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8, 2.9, 3.0]
  ],
  [   ← 请求 2
    [0.0, 0.1, 0.0, 0.1, 0.0, 0.1, 0.0, 0.1, 0.0, 0.1],
    [0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2, 0.2],
    [0.3, 0.3, 0.3, 0.3, 0.3, 0.3, 0.3, 0.3, 0.3, 0.3]
  ]
]
```

这个 [B=2, L=3, H=10] 的张量就可以作为 Transformer 一层的输入参与批处理计算。

### 5.3 张量并行和流水线并行

随着大语言模型（LLM）规模不断扩大，推理时必须跨多张 GPU 或多节点部署。为了解决单张 GPU 显存不足、单节点容量受限的问题，模型并行（Model Parallelism） 成为必要手段。而流水线并行（PP）是当前跨节点部署模型的主流方式，其核心优势是通信开销小、扩展性好。

模型并行的常见做法包括：

● 张量并行（Tensor Parallelism，TP） 将每一层的权重切分到多个 GPU 上，各 GPU 协同完成每一层的计算，KV cache 也被均匀分配。但这种方式每层都需要执行两次 All Reduce 操作（Attention 和 FFN 各一次），通信量大、延迟高，只适合在同节点内、如 NVLink 连接的高带宽环境下使用。

● ![](大模型加速优化20：Chunked-Prefills详解_img_19.png)流水线并行（Pipeline Parallelism，PP） 则将整个模型按层切分，每个 GPU 负责一部分连续的层，多个 micro-batch 像“流水线”一样依次通过每个 GPU。相较 TP，PP 只需要在层与层之间做一次激活值的通信，通信开销更小，尤其适合集群间带宽有限的环境。PP 的另一个优势是能释放部分 GPU 显存，支持更大的 batch size，从而提升 decode 阶段的吞吐效率。

![](大模型加速优化20：Chunked-Prefills详解_img_20.png)正因如此，在没有高速互联（如 NVLink）的跨节点部署里，PP 几乎是唯一既可行又高效的模型并行方案，它能把单节点的最大 batch size 抬高 2–3 倍，推理吞吐随之大幅增强。

### 5.4 micro-batch 微批

micro-batch（微批） 是将一个完整的 batch 拆分成多个更小的子批次，用于提升硬件资源利用率，尤其在流水线并行（Pipeline Parallelism） 中非常常见。

大模型被切成多个阶段、分散到不同 GPU 上之后，若一次性处理整个 batch，就会有 GPU 只能闲着等。为此，我们把 batch 拆成若干个 micro-batch，让它们像“流水线”一样在各级阶段依次推进。这样一来，每个阶段的 GPU 都能同时处理不同的 micro-batch，并行度与吞吐量大幅提升，资源浪费随之减少。

举个具体例子：一个含 64 个样本的 batch 可以拆成 8 个 micro-batch，每份 8 个样本，在模型各阶段之间交错处理，GPU 便不会空转，执行效率得以提高。这里每个阶段对应模型中一段连续的层，交由一张 GPU 计算。比如一个 12 层的 Transformer 模型配 4 张 GPU，每个阶段大致就是 3 层。

## 六、参考资料

● 图解大模型计算加速系列：分离式推理架构2，模糊分离与合并边界的Chunked-Prefills：https://zhuanlan.zhihu.com/p/710165390

● 大模型推理核心技术之Continuous Batching和我的WXG往事：https://zhuanlan.zhihu.com/p/676109470

● How continuous batching enables 23x throughput in LLM inference while reducing p50 latency：https://www.anyscale.com/blog/continuous-batching-llm-inference

● vllm调度笔记：chunked prefill调度策略：https://zhuanlan.zhihu.com/p/711209924

● vLLM调度器解密（下）：chunked prefill是如何进一步优化的？：https://zhuanlan.zhihu.com/p/6144374775

● vLLM Optimization and Tuning：https://docs.vllm.ai/en/latest/configuration/optimization.html

● [EXTERNAL] OSS Chunked Prefill Evaluation：https://docs.google.com/document/d/1W6t6wouQKgl1QivS7gbkkY5xtR9Q6wvXbmOL-1onMmk/edit?tab=t.0#heading=h.8um4c511b0b0

● [RFC] Upstream Chunked Prefill：https://github.com/vllm-project/vllm/issues/3130

● NVIDIA NIM LLMs Benchmarking：https://docs.nvidia.com/nim/benchmarking/llm/latest/metrics.html#inter-token-latency-itl

● Matrix-vector and Matrix-matrix Multiplication：https://www.youtube.com/watch?v=7CBkZq3eQ_0

● Paradigms of Parallelism：https://colossalai.org/docs/concepts/paradigms_of_parallelism
