原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660744&idx=1&sn=30b26b01f755c3a5f3aface582511ec6&chksm=87cc99ebb0bb10fd6c4b07c2bada39d1334b030df0cbc895f577a45897654df7905728173c39

# 大模型加速优化23：FlashAttention V3 详解

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-12 12:59

![封面图](大模型加速优化23：FlashAttention_V3_详解_img_16.jpg)


## 1. 简介

当下 LLM 中的 Attention 计算，主力仍是 FA2。放在 A100 上，它相对未做融合的常规实现能跑出 2-4x 的加速，GPU 利用率大致落在 80%-90%；可同一套算子挪到 H100，利用率却只剩下 35% 上下。

H100 是 NV 第一块把通信与计算做成完全异步的 GPU，靠的是新加入的 TMA 硬件单元和 Warpgroup 级 GEMM 指令，FP8 低精度运算能力也一并给到。而 Hopper 的这些**新特性**、**异步通信计算**、**低精度运算**，FA2 一项都没用上，吞吐自然没法在新架构上逼近上限。

FA3 则站在 FA2 的肩膀上，针对现代硬件重做了 Attention 的计算路径，速度更快、数值上也更稳，处理大模型长序列时优势尤其明显。

> 本文的材料主要来自三处：FA3 论文本身、Tri Dao 在 GPU MODE IRL 2024 上的讲解，以及共同一作 Jay Shah 在 GPU MODE 的技术分享。建议把这几份配合着读，对 FA3 的理解会顺很多。

## 2. FA2 回顾

FA2 的出发点是尽量少搬数据——尤其是少在不同存储层级（Memory hierarchy）之间来回读写。FA 系列几篇论文盯得最紧的，就是 GMEM 与 SMEM 之间那部分传输量。

| 硬件单元 | 单元个数 | 软件层级（CUDA/PTX） | 存储单元 | 存储容量 | 带宽 |
| --- | --- | --- | --- | --- | --- |
| GPU Chip | - | Thread Block Grid | GMEM | 80 GB | 3.35 TB/s |
| GPC | 8 per GPU | Thread Block Cluster | L2 / DSMEM | 50 MB (L2) | 12 TB/s (L2) |
| SM | 132 per GPU | Thread Block (CTA) | SMEM | 228 KB / SM | 31 TB/s |
| CUDA Core / Tensor Core | 128 / 4 per SM<br>16896 / 528 per GPU | Thread | Register File | 256 KB / SM | - |

到了 H100，存储层级里多出 Thread Block Cluster 这一档。同一 Cluster 内的 Block 能共用 SMEM，也就是硬件上靠 SMEM 直连实现的 Distributed SMEM（DSMEM）。需要说明的是，FA3 目前的实现并没有用到这一层。

![图1：SMEM 间通信在 A100 和 H100 上的区别](大模型加速优化23：FlashAttention_V3_详解_img_01.png)

图1：SMEM 间通信在 A100 和 H100 上的区别

SMEM 的带宽比 GMEM 高整整一个数量级，而 Attention 又往往卡在访存上（memory bound）。所以只要让计算单元尽量复用 SMEM 里已经存在的数据、把从 GMEM 取数的次数压到最低，算子的运行速度就能有明显提升。

![图2：Flash Attention 的 Online Softmax 算法](大模型加速优化23：FlashAttention_V3_详解_img_02.png)

图2：Flash Attention 的 Online Softmax 算法

Flash Attention 的解法拆开看主要是两条：

1. **融合算子 + Softmax Tiling**：借 Online Softmax 把 Softmax 放到 GPU 上分块完成，省掉大量 GMEM 读写；
2. **重计算（Recomputation）**：前向不再留存 Attention 矩阵，只保留体积更小的 logsumexp，等到反向时再把它重算出来，同样省下了一批矩阵读写。

## 3. 为什么需要 FA3?

先看数字：A100 上还有 80%-90% 的利用率，换到 H100 就只剩 35%-40%，优化空间明摆着。再看工具：Hopper 新给的 WGMMA、TMA 指令除了本身更快，也让 tile-based 维度的算子开发好写得多——ThunkerKitten 和 cuDNN9 都提供了分块层级的 API 就是例子。

更关键的是异步性带来的调度余地：下发 TMA 指令、用 Warp Specialization 做 Ping-Pong Scheduling 这类手段，既能让**计算和通信之间**互相覆盖，也能让**不同硬件单元两种计算之间**彼此重叠。

拿 Hopper 上的 GEMM 与 Softmax 重叠来说。设 Attention 某个 head 里 Q、K、V 的 shape 都是 (128, 128)，一轮计算要跑两个 GEMM 加一次 Softmax：单个 GEMM 是 2 * 128 * 128 * 128 = 4.2 MFLOPs，两者合计 8.4 MFLOPs；Softmax 里最费时的指数指令 MUFU.EX2 则只有 128 * 128 = 16.4k OPS。可 Tensor Core 的 FP16 算力是 4096 FLOPs/cycle，MUFU 那边只有 16 OPS/cycle。两边一比就清楚了：**尽管 Softmax 的计算量少得可怜，却要吃掉整个 Attention 算子约 1/3 的时间；一旦 GEMM 换成 FP8（算力再翻一倍），这个比例会涨到 1/2。**

| 运算 | 计算量 | FP16 算力 | 耗时 |
| --- | --- | --- | --- |
| GEMM | 8.4 MFLOPs | 4096 FLOPs/cycle | 2048 cycles |
| MUFU.EX2 | 16.4k OPS | 16 OPS/cycle | 1024 cycles |

Hopper 之前，GEMM 是同步的：得等它算完，SFU 之类的其他单元才排得上（A100 加的 `cp.async` 只是把计算和数据传输错开，并不是计算与计算之间的异步）。到了 Hopper，WGMMA 本身异步，Tensor Core 和 CUDA Core/SFU 就能同时开工；只要把 Warpgroup 的调度排好，Softmax 那段时间就能被 GEMM 盖住。

另一头是硬件对**低精度运算的支持**：Hopper 给了 **FP8**，Blackwell 又往下给了 **FP6 / FP4**。只要把数值误差看住、压在可接受范围内，就能同时拿到更高的 FLOPS、更少的显存占用和更低的带宽消耗。

上面这些讨论，落脚点全在硬件特性与工程实现，FA3 做的事情也正是这一类。所以把它看成 FA2 算法上的延续并不准确，**它更像一份「怎么把 Hopper 的算力真正使出来」的工程说明书**。把 FA3 读透，基本也就把 Hopper 的架构脾气、以及面向新架构做性能优化的那套路数摸清了。

顺带一提，Ascend NPU 同样具备接近 Hopper 的异步能力，理论上这套优化手段可以平移过去，把 NPU 的算力再往外榨一榨。

## 4. FA3 特性

### 4.1 Hopper 架构新指令

### 4.1.1 WGMMA (Warpgroup MMA)

所谓 Warpgroup，就是 4 个连着的 warps、合计 128 个连续 threads，恰好等于单个 SM 可同时计算的线程上限。H100 允许以这个粒度去调度 GEMM。A100 与 H100 在 GEMM 调度 API 上的差别如下：

- A100 上的 `wmma.mma.sync`（warp-level）与 `mma.sync`（thread-level）都是同步调用 Tensor Core 的接口——结果没回来，线程就不能往下走；
- H100 新增的 `wgmma.mma_async`（warpgroup-level）则让 Tensor Core 异步跑起来，可以和 CUDA Core 等其他单元并行。它的 operand A 允许来自 RMEM 或 SMEM，operand B 只认 SMEM；数据类型、shape 约束、排布等更细的规定，查 PTX 文档即可。

> FA3 论文按操作数位置把 GEMM 划成两类：RS-GEMM 指 operand A 放在 RMEM，SS-GEMM 则是 A、B 都放在 SMEM。

### 4.1.2 TMA

TMA 是 H100 新加的一块专用硬件，负责在 GMEM 与 SMEM 之间**异步且双向**地搬运 1D 到 5D 张量。搬数据这件事被硬件接过去之后，线程就不必再自己算地址、管传输，也就省掉了 Hopper 之前 SM 必须动用寄存器在内存空间之间倒腾数据的负担。

这条指令很轻，**一个线程**就能把它发出去。

![图3：TMA 单元减少了 SM 线程的计算需求](大模型加速优化23：FlashAttention_V3_详解_img_03.png)

图3：TMA 单元减少了 SM 线程的计算需求

它干的不只是搬字节：目标地址由它**计算**，归约、按位等**数据变换**可以顺手做，**布局转换**也归它管——数据以「交错」（swizzled）形式写进 SMEM，后续读取时不会撞上存储体冲突（bank conflicts）。

必要时还能把同一份数据 **multicast** 给同一 Thread Block Cluster 里的其他 SM；传完之后，它会主动知会等待的消费者。

> 除了写进发起方 SM 自己的 SMEM，TMA 也能把同一份数据送到同一 Thread Block Cluster 内其他 SM 的 SMEM，这个能力就叫 multicast。

### 4.2 充分利用异步性

Hopper 上可以把 **Warp Specialization** 和 **Intra-warpgroup overlapping** 两重异步都用起来，一头盖住计算与通信的相互等待，另一头盖住计算与计算之间的等待。

**A100 之前的异步**：**Warp Specialization。** 这套做法要治的是通信延迟，目标是让 CUDA Core / Tensor Core 之类的计算单元尽量别闲着。办法是往 SM 里多塞 warps，靠 **warp schedulers** 在它们之间来回切：某个 warp 等数据时，立刻换另一个去算。因为所有 warp 的线程上下文都待在 register file 里，切换几乎不花代价，一个时钟周期就能完成。

常见的分工是挑一部分 warp 专管搬数据（producer warp），另一部分只管取数计算（consumer warp），中间用 barrier 处理数据依赖。有 warp scheduler 在中间调度，数据拷贝的延迟能被计算盖住，反过来也成立。

> 关于 Warp Specialization，CUTLASS 的这份说明值得一看： https://github.com/NVIDIA/cutlass/blob/main/media/docs/efficient_gemm.md#warp-specialization

**A100 的异步：Multistage。** A100 引入 `cp.async` 之后，**同一个 warp 内**就能让「算前一块」和「搬后一块」重叠，于是靠编排流水线实现异步，也就是 Multistage。既然异步已经在 warp 内部解决，跨 warp 的 warp specialization 就没必要了——**FA2 走的正是 Multistage 这条路。**

一边要留着当前在算的数据，一边要给后续到达的数据预留位置，所以 warp 至少得备两份缓存，即 **double buffer**；stage 再加，buffer 也得跟着加。

**H100 的异步：Warp Specialization + Intra-warpgroup overlapping。** 一边，TMA 把数据搬运的异步做进了硬件，Multistage 那种让 warp 自己管数据的写法不再必要；另一边，WGMMA 出现后，按 warpgroup 维度调度线程才吃得到它的异步性。再加上两点：1）Hopper 提供了跨 warpgroup 重分寄存器的 `setmaxnreg`（warpgroup-wide register reallocation）；2）TMA 只要一个线程发令就能跑。于是 producer 可以只占极少资源，把大头让给 consumer，有效算力拉到最高。**这也是 Warp Specialization 在 H100 上反而更快的原因。**

与此同时，consumer warpgroup 内部还能继续把 GEMM 与 softmax 叠起来，让两个 warpgroup 的计算同时推进，即 **Intra-warpgroup overlapping**。FA3 的异步方案就是这两层叠出来的。

H100 的 Tensor Core 更快，通信延迟也就更难藏，非得把异步做到更彻底不可。把 Warp Specialization 与 Intra-warpgroup overlapping 的长处合在一起，才有了 FA3 的速度。

下面这张图把三者摆在一起对照：**Warp Specialization**、**Multistage**，以及把两者思路合流之后形成的 **Ping-Pong Scheduling**：

![图4：三种异步的比较](大模型加速优化23：FlashAttention_V3_详解_img_04.jpg)

图4：三种异步的比较

接下来就逐项拆开，看 FA3 具体怎么用这些异步能力。

### 4.2.1 Producer-Consumer Async

借下面这张流程图，从单个 SM 的微观视角走一遍：Warp Specialization 里的 Producer 与 Consumer 究竟怎么配合、异步又是从哪儿来的。

![图5：Producer 和 Consumer 的异步](大模型加速优化23：FlashAttention_V3_详解_img_05.png)

图5：Producer 和 Consumer 的异步

1. **producer warpgroup** 先拿到 SMEM 缓冲区上的 barrier lock。
2. **producer warpgroup** 只派**一个线程**向 TMA 芯片发出请求。
3. TMA 自己算出实际的 SMEM 地址并完成搬运，途中顺手做布局转换（如 swizzling），让后续访问 SMEM 时不必担心 bank conflict。

1. 数据也可能被 multicast 给别的 SM，或者反过来要等别的 TMA multicast 过来才能凑齐一次加载。（thread block cluster 支持多个 SM 共享 SMEM）

1. barrier 随之更新，用来告诉下游：数据已经落到 SMEM 了。
2. 对应的 **consumer warpgroup** 接手，连续下发多条 `wgmma.mma_async`，把数据从 SMEM 送进 Tensor Core 做矩阵乘。
3. MMA 累加出来的结果写回 RMEM。
4. **consumer warpgroup** 把 SMEM 上的 barrier 放开。
5. **producer warpgroup** 接着发下一条 TMA 指令，去填刚空出来的那块 SMEM 缓冲。
6. 与此同时，**consumer warpgroup** 对累加结果做后处理（epilogue），再把数据从 RMEM 挪到另一块 SMEM 缓冲。
7. 最后由 **consumer warpgroup** 发出 `cp.async_bulk`，把数据从 SMEM 写回 GMEM。

把视角拉到宏观：要把性能顶满，最好让一个 SM 只驻留一个 thread block，块内再分出若干 Producer 与 Consumer warpgroup。下面用 1 Producer + 2 Consumers 这组配置来举例。

![图6：Ping-Pong Architecture](大模型加速优化23：FlashAttention_V3_详解_img_06.png)

图6：Ping-Pong Architecture

- **Producer**：组内每个线程只分到 **24** 个 registers，活儿主要是派发 TMA 指令，让 TMA 把数据从 GMEM 搬到 SMEM；搬完由 TMA 通知对应 consumer。Producer 会选一个 leader 线程去发异步指令，发完就停下，等 SMEM buffer 被释放；
- **Consumers**：每个 warpgroup 的线程分到 **240** 个 registers，负责取 SMEM buffer 里的数据、跑 GEMM 与 softmax、释放 buffer 并回告 producer；之后还要处理收尾计算和结果搬运，也就是 epilogue 阶段。

这组数字是靠 `setmaxnreg` 指定出来的，而分配时得同时满足下面几条约束：

1. `setmaxnreg` 用来设定某个 warpgroup 内每线程的寄存器数，取值必须落在 [24, 256]，并且是 8 的倍数；
2. 单个 warpgroup 里每线程不得超过 255 个寄存器（CUDA/NVCC 的限制）；
3. 同一线程所处的全部 warpgroup，寄存器加起来不能超过 512（一个 SM 共 64k 个寄存器、一个 warpgroup 含 128 线程，于是每线程上限是 64k/128 = 512。本例每个线程同时属于 1 Producer + 2 Consumers，合计 24 + 240 + 240 = 504 < 512）；
4. 这个总和还得是 warpgroup 个数的整数倍（本例 3 个 warpgroup，24/240/240 合计 504 正好能被 3 整除；换成 32/240/240 虽然过了前三条，但总和 512 不是 3 的倍数，就不成立）。

既然要尽量省下 Producer 的寄存器、多留给 consumer，24/240/240 便是 1 Producer + 2 Consumers 下的最优解；换成 1 Producer + 3 Consumers，最优则变成 32/160/160/160。

两边打交道靠的是 CUTLASS 的 Asynchronous Pipeline Class 加 Barriers，具体实现留到后面的代码领读再展开。

### 4.2.2 Ping-Pong Scheduling

**Ping-pong scheduling** 发生在两个 consumer warpgroup 之间。WGMMA 既然是异步的，softmax 和 GEMM 就有了同时跑的条件；按图里的节奏、在虚线处用 `bar.sync` 对齐，两组 warpgroup 便能轮着做 GEMM，把 Tensor Core 的利用率再抬一截。

![图7：Ping-Pong Scheduling](大模型加速优化23：FlashAttention_V3_详解_img_07.png)

图7：Ping-Pong Scheduling

### 4.2.3 Intra-warpgroup Overlapping

单个 warpgroup 里同样能按图排流水线，让 GEMM 与 softmax 重叠起来。图中给出的是 2-stage 方案。

![图8：Intra-warpgroup overlap](大模型加速优化23：FlashAttention_V3_详解_img_08.png)

图8：Intra-warpgroup overlap

要留意的是，2-stage 下寄存器得同时装前一份数据的 softmax 结果和后一份数据的 GEMM0 结果，压力比不排流水线时明显更大。

三个计算步骤理论上排得下 3-stage，可寄存器就那么多：硬上三级要么溢出、拖垮性能，要么被迫缩小 block size，结果一样吃亏。FA3 实测之后选了 2-stage。

### 4.2.4 Persistent Kernel

工程上，FA3 会在每个 SM 拉起一个 **persistent Kernel**，对应一个 persistent thread block。一次 kernel launch 的生命周期里，这个 block 能接连处理多个 thread block 的 tile 分块；前后两个 block 交接时，前者的 kernel prologue 与后者的 launch 被安排在同一时段，同一 SM 上切换 block 的延迟就这样被盖掉了。

> 早几代架构里，SM 上并发跑几个 thread block 就足够消化延迟。但 Hopper 的 Tensor Core 太快，需要更深的流水线才藏得住延迟，而流水线一深，单 SM 上就塞不下多个 thread block 了——persistent thread block 因而可以在多个 tiles、多个 warpgroups 上跑 collective main loops。
> Persistent Kernel 说的是宏观思路，Stream-K 则是它的一种工程落地方式，顺带把负载均衡也做了。
> 想再往下挖，可以看 https://github.com/NVIDIA/cutlass/issues/1654。

### 4.3 FP8 低精度运算

### 4.3.1 FP8 数据排布转换

> 这一节可以对照这篇文章看：https://research.colfax-intl.com/adding-fp8-to-flashattention/

把精度从 FP16/BF16 压到 FP8，算子实现上会冒出几件原先不存在的麻烦事。

先把 FA 前向的三个式子再摆一遍：

\mathbf{S} = \mathbf{Q}\mathbf{K}^\mathrm{T},\ \mathbf{P} = \mathrm{Softmax}(\mathbf{S}),\ \mathbf{O}=\mathbf{P}\mathbf{V}

第一件，FP8 GEMM 要求 A、B 两个操作数在相乘的内维上连续（k-major），即 A 按行连续、B 按列连续；可上式里的 P 和 V 偏偏都是行连续，于是**V 的转置必须在 kernel 内完成**。论文里专门解释了为什么这一步要放在 kernel 里做。

第二件，第二个 GEMM（O = PV）为了少走一趟 SMEM，最好让 P 直接从 RMEM 读。但从寄存器取数参与运算有固定的排布要求：P 沿用的是 S 的排布，也就是 FP32 Accumulator 那一套（图9），跟 FP8 A 操作数要求的排布（图10）对不上，所以**P 的数据排布也得在 kernel 内改一遍**。

![图9-1：P 目前的排布](大模型加速优化23：FlashAttention_V3_详解_img_09.png)

图9-1：P 目前的排布

![图9-2：P 目前的排布](大模型加速优化23：FlashAttention_V3_详解_img_10.png)

图9-2：P 目前的排布

![图10-1：P 最终期望的排布](大模型加速优化23：FlashAttention_V3_详解_img_11.png)

图10-1：P 最终期望的排布

![图10-2：P 最终期望的排布](大模型加速优化23：FlashAttention_V3_详解_img_12.png)

图10-2：P 最终期望的排布

> **这几张排布图该怎么看？** 所谓「数据排布」，规定的是矩阵里某行某列的元素该落在哪个线程的第几个寄存器上。拿图 9 里的 T0{d0, d1} 说，它是一个 32bit 寄存器，装着 d0、d1 两个数据，归线程 0 所有，对应 P 矩阵第 0 行的 0-1 列。换句话说，P 算出来时，这两个位置的值就落在线程 0 的第 0、1 个数据里，也就是它的第 0 个寄存器。
> 再看变换前的图 9：线程 0 手里一共 8 个数据，d0 [坐标 (0, 0)]、d1(0, 1)、d2(8, 0)、d3(8, 1)、d4(0, 8)、d5(0, 9)、d6(8, 8)、d7(8, 9)。要变成图 10 的样子，这 8 个数得依次取自 T0d0, T0d1, T1d0, T1d1, T0d2, T0d3, T1d2, T1d3。

那这个变换怎么落地？直觉上免不了跨线程 shuffle。论文却给了另一条路：只在线程内部倒腾寄存器，把 {d0..d7} 重排成 {d0 d1 d4 d5 d2 d3 d6 d7}；每个线程对自己寄存器里的全部数据，每 8 个一组照此处理一遍。

这么换完之后发生了什么？**效果恰好等于给 P 做了一次列交换**。于是在转置 V 时补上一次对应的**行变换**，借 PV = P 的列变换 · V 的行变换 这条性质，矩阵乘的结果仍然正确，跨线程 shuffle 却省掉了。

> **说它等价于列交换，依据在哪？** 线程内寄存器换过之后，图 9 中 T0 的 {d2, d3} 与 {d4, d5} 对调，T1 的 {d2, d3} 与 {d4, d5} 对调，T2、T3 同样处理。把结果和图 10 一比，会发现差别只在列的先后顺序：对 T0 来说，只要把变换后的 0,1,8,9 列挪到最前面四列，就正好是图 10 的排布。

![图11：线程内交换寄存器后，P 矩阵仅需做列交换就可以完成数据排布转换](大模型加速优化23：FlashAttention_V3_详解_img_13.png)

图11：线程内交换寄存器后，P 矩阵仅需做列交换就可以完成数据排布转换

### 4.3.2 量化精度

转 FP8 时，FA3 用的是 Block-wise 量化。反正计算本来就按 Block 一块块走，量化和反量化都顺手得很，几乎不额外花算力。

另外，量化 GEMM 之前，FA3 会给 A、B 两个操作数各乘一个随机正交矩阵 M：数学上乘积不变，却能先把 outliers 摊开，量化损失随之变小。论文里的 M 由一个元素仅取 {-1, 1} 的随机对角矩阵乘 Hadamard 矩阵生成，复杂度从 O(d^2) 降到 O(d log d)，还能和 RoPE 融在一起，不额外增加计算量。

## 5. 实验结果

这一节的数字取自 GPU MODE lecture，比 FA3 论文里那批更新一点。

BF16 前向下，FA3 最高能跑到 **850 TFLOPS**；FA2 大约是 300 TFLOPS，相当于把算力利用率提了 2.8x，而且已经很贴近 H100 的 989.4 TFLOPS 峰值。

![图12：BF16 前向性能](大模型加速优化23：FlashAttention_V3_详解_img_14.png)

图12：BF16 前向性能

FP8 这边峰值则到 **1322 TFLOPS**，对照 H100 的 1978.9 TFLOPS 峰值，硬件 FP8 算力被吃到这个程度同样相当惊人。

![图13：FP8 前向性能](大模型加速优化23：FlashAttention_V3_详解_img_15.png)

图13：FP8 前向性能

论文里另外给了 GEMM-Softmax pipelining 与 Warp Specialization 的消融结果，以及 FP8 量化的数值误差对比。

## 6. FA3 技术总结

和 FA2 比，FA3 在大模型长序列场景下的优势是实打实的。这份提升也说明了一件事：把新的编程手段和硬件特性用起来，Attention 算子的效率与精度还能往上走很大一截。
