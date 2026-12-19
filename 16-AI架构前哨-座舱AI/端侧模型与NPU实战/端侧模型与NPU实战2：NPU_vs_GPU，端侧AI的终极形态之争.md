原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247485034&idx=1&sn=57d62aab42224c92575690c339936db9&chksm=f47f3a68c308b37ebfef9e18b27ab2154a38d0aba3e5fd156662d9766f657ecb1c48f13afd99

# 端侧模型与NPU实战2：NPU vs GPU，端侧AI的终极形态之争

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-05-11 19:12

![封面图](端侧模型与NPU实战2：NPU_vs_GPU，端侧AI的终极形态之争_img_11.jpg)


你有没有想过一个问题。

你手机里那颗芯片，为什么要同时塞一个GPU和一个NPU？

GPU不是已经很能算了吗，CUDA生态不是天下第一吗，为什么还要再搞一个专门的「神经网络处理器」？

这事儿吧，表面上看是芯片厂商在堆料，实际上背后是一场关于「端侧AI该怎么算」的路线之争。而且这场仗，2025年基本已经有结论了。

> 💥 结论先放这儿，NPU赢了。但赢的方式，可能跟你想的不一样。

---

GPU你肯定熟。图形处理器，几千个小核心并行算浮点数，NVIDIA靠它卖到两万亿美金市值。训练大模型全靠它，这没争议。

NPU呢，全称 Neural Processing Unit，神经网络处理器。专门为矩阵乘法和卷积运算设计的硬件。Apple叫它Neural Engine，高通叫Hexagon NPU，联发科叫APU，Google叫Edge TPU。名字不同，干的事一样。

听起来好像差不多？都是并行计算嘛。

但骨子里，完全不是一回事。

打个比方。GPU像是一支装备精良的正规军，什么仗都能打，火力猛，但后勤消耗巨大，每天要吃10吨粮草。NPU像是一支特种部队，只干一件事，干得极其高效，每天只吃500克压缩饼干就能完成任务。

在战场（数据中心）上，后勤不是问题，正规军碾压一切。但在敌后（手机/PC/IoT），你带不了10吨粮草，特种部队才是唯一选择。

这就是端侧AI的核心矛盾，算力和功耗的trade-off。

---

## 🔬 架构差异，从晶体管层面就不一样

我拆给你看，从最底层的硬件设计哲学说起。

**GPU的核心逻辑**

GPU骨子里是一个SIMT（Single Instruction, Multiple Threads）架构。几千个ALU共享指令流，每个周期执行同一条指令但操作不同数据。

这个设计的初衷是渲染三角形。游戏里每一帧可能有几百万个三角形要处理，每个三角形的着色计算是独立的，天然适合SIMT。后来人们发现，诶，神经网络的矩阵乘法也是大规模并行的，所以GPU也能跑AI。

但问题在哪？

GPU的内存层级、缓存策略、线程调度机制，都是围绕「图形管线」优化的。跑AI推理时，你需要把神经网络的计算图「翻译」成GPU能理解的kernel调用。

这个翻译过程，有开销。每次kernel launch大约 **5-15微秒**，一个Transformer模型跑一次推理可能涉及几百次kernel调用。光这些overhead加起来就够你喝一壶的。

还有一个更隐蔽的问题。GPU的warp调度器假设所有线程都在做同样的事。但现代AI模型里有大量的条件分支（比如MoE的路由、稀疏注意力的mask），这些分支会导致warp divergence，实际利用率可能只有 **30-50%**。

也就是说，你花了4W功耗把GPU喂满，但真正在算有用东西的只有不到一半。

**NPU的核心逻辑**

NPU从设计之初就知道自己要干什么。矩阵乘，卷积，激活函数，就这几样。

所以NPU可以做一件GPU做不了的事，**数据流架构**（Dataflow Architecture）。

什么意思呢？在GPU里，数据的生命周期是这样的。

全局内存（DRAM） → L2 Cache → L1 Cache → 共享内存 → 寄存器 → ALU计算 → 寄存器 → 共享内存 → L1 → L2 → 全局内存

来回搬了7次。

NPU呢？

片上SRAM → MAC阵列 → 片上SRAM

搬了1次。

数据搬运减少了 **3-5倍**。这看起来只是效率优化，但你再看一组数据就明白为什么这是质变。

在7nm工艺下。一次INT8乘加运算消耗 **0.03 pJ**。从片上SRAM读一次数据消耗 **5 pJ**。从DRAM读一次数据消耗 **640 pJ**。

你算算，从DRAM搬一次数据的能耗，是计算本身的 **两万倍**。

所以NPU省电的根本原因，不是因为它算得更快，而是因为它 **搬得更少**。在端侧这个电池只有几千mAh的战场上，谁搬得少谁就赢了。

> 💡 核心洞见，端侧AI的瓶颈从来不是算力，是「数据搬运」。NPU赢在memory bandwidth efficiency，不是peak TOPS。这个认知，是理解整个端侧AI芯片格局的钥匙。

![](端侧模型与NPU实战2：NPU_vs_GPU，端侧AI的终极形态之争_img_01.png)
![](端侧模型与NPU实战2：NPU_vs_GPU，端侧AI的终极形态之争_img_02.png)
![](端侧模型与NPU实战2：NPU_vs_GPU，端侧AI的终极形态之争_img_03.png)

---

## 📊 2025实测数据，差距有多大

光说架构太抽象，我给你看一组2025年旗舰SoC的真实数据。

| 指标 | 旗舰GPU（Adreno 750） | 旗舰NPU（Hexagon V79） | 差距 |
| --- | --- | --- | --- |
| 峰值算力 | 3.6 TFLOPS (FP16) | 45 TOPS (INT8) | NPU 12x |
| 推理延迟（LLaMA 7B） | ~180ms/token | ~45ms/token | NPU 4x快 |
| 功耗（持续推理） | **4.2W** | **1.1W** | NPU省 74% |
| 能效比 | 0.86 TOPS/W | **40+ TOPS/W** | NPU 46x |
| 首token延迟（Prefill） | ~320ms | ~80ms | NPU 4x快 |
| 散热降频时间 | ~3分钟开始降频 | 可持续运行 | NPU碾压 |

你看到了吧。能效比差了 **46倍**。这不是什么微小的优化，这是数量级的碾压。

而且注意一个细节，GPU的3.6 TFLOPS是FP16浮点算力，NPU的45 TOPS是INT8整数算力。精度不同能比吗？

能。

因为现代模型量化技术已经能把INT8甚至INT4的精度损失压到 **<1%**。GPTQ、AWQ、GGUF这些量化方案，配合KV Cache的FP16保留策略，在绝大多数任务上几乎无损。

所以NPU可以大胆用低精度计算，而GPU为了兼容各种workload必须保留FP16/FP32能力。这就是专用硬件的哲学，**知道自己不需要什么，所以能把需要的做到极致**。

还有一个数据表里没写但很关键的，散热。

GPU跑满载4.2W，在手机那么小的散热空间里，大约 **3分钟** 就开始降频。降频后性能可能掉一半。但NPU在1.1W功耗下可以稳定持续运行几个小时不降频。

所以呢？如果你要在手机上跑一个Agent loop，持续对话半小时，GPU方案可能前3分钟体验很好，后面越来越卡。NPU方案从头到尾一样流畅。

---

## 🔥 前沿突破，把搬运成本再砍1000倍

你以为NPU已经够猛了？

2025年5月，华为诺亚方舟实验室发了一篇ICML 2025 Spotlight论文，提出了 **MoLE**（Mixture of Lookup Experts）架构。这个东西，可能会重新定义端侧AI推理的上限。

先说问题。

传统MoE（Mixture of Experts）大家都知道，DeepSeek用的就是这个。路由器选几个专家，只算选中的专家。问题是每次推理要把专家权重从DRAM搬到计算单元。

一个专家参数量假设是 **500M**，INT8量化后是 **500MB**。DRAM带宽大概 **50GB/s**。光搬一个专家就要 **10ms**。如果每次推理激活2个专家，光搬运就要20ms。

这在端侧是不可接受的。

**MoLE的骚操作**

它把专家网络的权重矩阵，预计算成 **查找表**（Lookup Table）。

传统方式，输入向量 × 权重矩阵 = 输出向量。这是一次完整的矩阵乘法。

MoLE方式，把输入向量的每个维度量化成索引，直接查表得到对应的输出分量，然后累加。

计算从「矩阵乘」变成了「查表+累加」。内存访问模式从随机读变成顺序读。

结果？

内存搬运量降了 **1000倍**。推理延迟从秒级降到毫秒级。

而且这个方案天然适配NPU。因为NPU的片上SRAM本来就很适合存查找表，查表操作的数据流模式也完美匹配NPU的dataflow架构。

这就是为什么我说NPU赢了。不光硬件架构碾压，整个算法生态也在朝着「适配NPU」的方向狂奔。GPU在端侧的生存空间，正在被上下游同时挤压。

---

## 🛠️ 还有一个杀器，llm.npu

再说一个2025年的重磅成果。

一个叫 **llm.npu** 的框架，实现了在手机NPU上跑大模型 **>1000 tokens/s** 的prefill速度。

怎么做到的？核心思路是 **Task Chunking**。

传统方式是把整个模型的计算图一次性下发给NPU，但NPU的指令缓存和片上SRAM有限，大模型放不下。

llm.npu把计算切成小块，流水线式地喂给NPU。每块任务刚好填满NPU的片上资源，用完立刻释放，下一块接着用。

这样做的好处是。

1. 1. NPU利用率从 **40%** 拉到 **85%以上**
2. 2. 不需要把整个模型放进内存，可以分块加载
3. 3. Prefill阶段可以做到 **>1000 tok/s**，decode阶段 **>30 tok/s**

作为对比，同一款手机上的GPU方案，prefill大概 **200 tok/s**，decode大概 **15 tok/s**。

差距在2-5倍之间。对用户体验来说，30 tok/s已经可以做到「打字般流畅」的生成速度了。

![](端侧模型与NPU实战2：NPU_vs_GPU，端侧AI的终极形态之争_img_04.png)

---

## 🏗️ NPU完整技术栈，从硅片到应用的六层架构

很多人只知道NPU「能跑AI」，但具体是怎么从你写的PyTorch模型一路跑到NPU硬件上的？这个技术栈的全貌，我帮你拆一下。

**L1 · 硬件层 (NPU Silicon)**

最底层是纯硬件。核心组件有四个。

MAC脉动阵列（Systolic Array），这是计算核心，做INT8/INT4乘加。一个 **45 TOPS** 的NPU大概有几千个MAC单元在并行跑。片上SRAM（**2-8MB**），带宽超过 **10 TB/s**，能耗只有DRAM的 **1/128**。DMA控制器，负责tile-based的数据搬运，跟计算流水线重叠执行（隐藏搬运延迟）。还有专用的激活单元（GELU/Softmax/LayerNorm），硬件化实现，零额外延迟。

2025年最新的Hexagon Gen8还加入了**Transformer原生加速引擎**，专门处理KV-Cache和Attention计算，硬件层面就支持2:4稀疏模式。

**L2 · 运行时层 (NPU Runtime & Driver)**

这一层管调度和通信。

NPU任务调度器，管多任务并行、优先级抢占、DVFS动态调频。FastRPC/DMA引擎，负责AP（ARM处理器）和NPU之间的数据传输，支持零拷贝共享内存（ION Buffer）。NPU内核驱动（Hexagon NN Driver / ANE Driver / APU Driver），做硬件寄存器映射和中断管理。片上SRAM管理器，做Tiling、Double Buffering、Ping-Pong切换，目标是最大化数据复用。

**L3 · 编译优化层 (AI Compiler & Quantization)**

这是性能的关键战场。包括。

量化工具链（GPTQ / AWQ / GGUF / SmoothQuant），把FP16模型压到INT8/INT4，精度损失控制在 **<1%**。图优化引擎，做算子融合（Conv+BN+ReLU合并成一个op）、常量折叠、内存规划（Buffer Reuse）。AI编译器（TVM / XLA / MLIR），把高层计算图编译成NPU原生指令。稀疏化和剪枝工具，配合NPU的2:4稀疏硬件进一步提速。

**L4 · 平台SDK层 (Platform SDK / HAL)**

各家芯片厂的专属领地。

| 平台 | SDK | 核心能力 |
| --- | --- | --- |
| 高通 | QNN SDK (AI Engine Direct) | 模型转DLC → 图优化 → Hexagon NPU部署 |
| Android通用 | **NNAPI** | 硬件无关抽象，自动dispatch到NPU/GPU/DSP |
| Apple | **CoreML + ANE Compiler** | 统一内存零拷贝，编译为NPU优化二进制 |
| 联发科 | **NeuroPilot** | 多核APU负载均衡 + 算子融合 |
| Intel | **OpenVINO** | NPU Plugin → Lunar Lake NPU加速 |

**L5 · 推理框架层 (Inference Framework)**

开发者直接用的那一层。

| 框架 | 特色 | NPU路径 |
| --- | --- | --- |
| **llama.cpp** | C++ LLM推理/GGUF格式 | QNN后端 / Metal后端 |
| **MLC-LLM** | TVM编译/自动调优 | Vulkan / Metal / OpenCL |
| **ONNX Runtime** | 跨平台标准推理 | DirectML / QNN ExecutionProvider |
| **LiteRT (TFLite)** | Google轻量推理 | NNAPI Delegate → NPU |
| **MediaPipe** | Google视觉/音频管线 | GPU + NPU混合 |

**L6 · 应用层 (Application)**

最上面是用户看到的东西。端侧LLM对话（ChatBot/Agent Loop）、实时语音转写（Whisper）、AI拍照增强、智驾BEV感知、AIGC图片生成（Stable Diffusion LoRA）、端侧Agent（持续低功耗多任务推理）。

> 💡 关键认知，NPU技术栈的核心设计目标不是「让模型跑起来」，而是「让数据尽量不离开片上SRAM」。从L3的图优化（算子融合减少中间结果写回）到L2的SRAM管理（Ping-Pong双缓冲），整个栈的每一层都在为这一个目标服务。

![](端侧模型与NPU实战2：NPU_vs_GPU，端侧AI的终极形态之争_img_05.png)

再来一张更底层的，看NPU在SoC内部怎么跟CPU协同，数据是怎么搬的。

**CPU和NPU的分工**

一句话概括，CPU是指挥官，NPU是特种部队。

CPU（Kryo核心）负责轻量级的控制面。Tokenize（文本切词）、内存分配、KV-Cache管理、Top-P采样、以及那些NPU不支持的算子fallback。这些事情加起来每个token只花 **~1ms**。

NPU（Hexagon）负责重计算面。32层Transformer的MatMul、Attention、FFN全在NPU上跑。每个token花 **~30ms**，占了总延迟的 **97%**。

两者之间通过 **ION共享Buffer** 实现零拷贝通信。CPU把输入数据写到共享内存区，通过 **FastRPC** 通知NPU「活来了」，NPU算完把Logits写到共享内存区，CPU直接读。全程没有一次真正的数据copy。

**数据搬运的关键设计**

NPU内部最精妙的是 **DMA预取 + Ping-Pong双缓冲**。

意思是，当MAC阵列在计算第N个Tile时，DMA引擎已经在后台悄悄把第N+1个Tile从DRAM搬到SRAM的另一个Buffer了。等第N个算完，直接切换Buffer就能立刻算第N+1个，零等待。

这就像流水线工人，左手正在加工零件，右手已经拿好了下一个。永远不用停下来等待。

所以NPU的实际利用率能到 **85-95%**，而GPU因为Warp Divergence和Kernel Launch开销只能到 **30-50%**。

**完整的一次Token生成数据流**

Step 1 → CPU准备输入（0.1ms）→ Step 2 → FastRPC通知NPU（0.05ms）→ Step 3 → DMA预取权重Tile到SRAM → Step 4 → MAC脉动阵列计算32层（~30ms，主要耗时）→ Step 5 → 硬件激活+写回共享Buffer（0.5ms）→ Step 6 → CPU读Logits做采样（0.5ms）→ Step 7 → 更新KV-Cache，循环

总延迟约 **33ms/token**，也就是 **30 tokens/s** 的生成速度，完全够用。

![](端侧模型与NPU实战2：NPU_vs_GPU，端侧AI的终极形态之争_img_06.png)

---

## 🤔 那GPU就完全没用了？

也不是。说实话，我不是那种非黑即白的人。GPU在端侧还有几个NPU暂时替代不了的场景。

**场景一，AR/VR渲染 + AI混合负载**

你想想Apple Vision Pro或者Android XR。它需要同时跑实时渲染（GPU的老本行）和手部追踪、环境理解、空间定位（AI推理）。

在这种混合负载下，最优解是把AI部分offload给NPU，GPU专心渲染。两个硬件各干各的，互不干扰。

但如果哪天NPU里也集成了光栅化单元...嗯，那GPU在XR里也没位置了。这个「哪天」可能是2027-2028年。

**场景二，模型精调和开发调试**

开发者在端侧做模型精调（LoRA之类），目前还是得靠GPU。因为精调需要反向传播，需要FP16甚至FP32精度，NPU的INT8定点管线不支持。

另外开发者调试模型用GPU，因为CUDA/Metal生态成熟，profiler好用。NPU的开发者体验，坦率的讲，2025年依然很烂。高通的QNN SDK文档跟没写一样，Apple的CoreML每年API大变样，更别提各种诡异的精度问题和不支持的算子。

**场景三，非AI的并行计算**

科学计算、信号处理、密码学运算，这些GPU能做但NPU干不了的事。虽然在消费设备上这些需求不多，但它们存在。

> 💡 GPU在端侧AI的角色，正在从「主力」变成「候补」。就像CPU曾经是图形计算的主力一样，GPU终将把AI推理的主权让渡给NPU。这个过程不可逆。

---

## 🗺️ 2025各大芯片厂的NPU军备竞赛

这不是某一家在做，是全行业All-in。我把主流厂商的NPU进展拉了个横向对比，你看完就知道这个趋势有多确定。

### 📱 手机端NPU（消费级旗舰）

| 厂商 | 芯片/NPU | TOPS | 工艺 | 杀手特性 | AI Benchmark |
| --- | --- | --- | --- | --- | --- |
| 高通 | 骁龙8 Gen4 / Hexagon Gen8 | **60 TOPS** | 3nm | Transformer原生加速，INT4+FP16混合精度，支持端侧70B模型 | — |
| 联发科 | 天玑9400 / APU 890 | **40+ TOPS** | 3nm | AI Benchmark榜首6773分，支持端侧LoRA微调 | **6773** |
| Apple | A18 Pro / Neural Engine | **35 TOPS** | 3nm | 统一内存架构，零拷贝推理，CoreML生态 | — |
| 三星 | Exynos 2500 / NPU | **40+ TOPS** | 3nm | 集成HBM-like封装，降低片外访存 | — |

几个关键观察。

第一，高通骁龙8 Gen4直接干到了 **60 TOPS**，比上一代翻倍。这个数字已经够跑一个完整的 **13B参数模型** 达到实时对话了。

第二，联发科在AI Benchmark上碾压所有对手（6773 vs 高通上代3633 vs Apple A17的3428）。不是高通不行，是联发科在NPU调度和算子优化上下了狠功夫。

第三，所有厂商全部切到 **3nm工艺**。更小的晶体管 = 更低的漏电流 = 更省电。NPU的能效优势还会继续拉大。

### 🖥️ PC端NPU（AI PC时代）

| 厂商 | 芯片/NPU | TOPS | 定位 |
| --- | --- | --- | --- |
| 高通 | X Elite NPU | **45 TOPS** | Windows Copilot+ PC |
| Intel | Lunar Lake NPU | **48 TOPS** | 超低功耗AI笔电 |
| Apple | M4 Neural Engine | **38 TOPS** | Mac全系AI加速 |
| AMD | Ryzen AI (XDNA2) | **50 TOPS** | Windows AI笔电 |

PC端NPU也全面爆发。微软定义了「Copilot+ PC」的门槛是 **40+ TOPS NPU**。现在主流厂商都过了这条线。

这不是噱头。Windows 11已经在系统层面调度NPU，Live Captions（实时字幕）、Windows Studio Effects（背景虚化/眼神矫正）、Recall（AI记忆）全跑在NPU上。用户甚至感知不到这些功能在消耗AI算力，因为NPU的功耗实在太低了。

### 🚗 汽车端NPU（智驾芯片）

| 厂商 | 芯片 | TOPS | 应用 |
| --- | --- | --- | --- |
| 地平线 | 征程6 | **560 TOPS** | L2+到L4智驾，BEV+Transformer |
| 英伟达 | Orin-X | **254 TOPS** | 高阶智驾方案 |
| 高通 | Ride Gen3 | **700+ TOPS** | 座舱+智驾一体 |
| 华为 | 昇腾Lite | **200+ TOPS** | 华为车BU方案 |

汽车端更疯狂。地平线征程6直接 **560 TOPS**，高通Ride Gen3甚至到了 **700+ TOPS**。

为什么汽车需要这么高？因为自动驾驶的Transformer模型比手机上的LLM还大。BEV（鸟瞰图）感知 + 规划决策 + 多传感器融合，每一路都要实时推理。而且汽车对延迟的要求是 **<100ms**（刹车不能等），对可靠性的要求是「不能降频不能出错」。

这恰恰证明了NPU的设计哲学是对的。汽车端的功耗预算比手机宽裕，但对「持续稳定高性能」的要求比手机还高。GPU的降频特性在这里是致命缺陷。

### 🚘 座舱芯片NPU（舱驾一体趋势）

座舱是另一个NPU大爆发的战场。因为座舱不光要显示，还要跑语音大模型、视觉感知、驾驶员监控。

| 芯片 | NPU算力 | GPU算力 | 特性 | 量产状态 |
| --- | --- | --- | --- | --- |
| 高通SA8295P | **60 TOPS** | 3.0 TFLOPS | 11屏驱动，双Hexagon张量核 | 2024量产（极氪007/小米SU7） |
| 高通SA8775P | **102-144 TOPS** | 1.3 TFLOPS | 舱驾一体，72T智驾+30T座舱动态分配 | 2025批量上车 |
| 高通SA8795P | **320 TOPS** | 8.1 TFLOPS | 18核Oryon CPU，40路传感器，800GB/s带宽 | 2025Q4旗舰 |

注意一个趋势。

SA8295P → SA8775P → SA8795P，NPU算力从 **60 → 144 → 320 TOPS**，三代翻了5倍。而GPU算力从 **3.0 → 1.3 → 8.1 TFLOPS**，SA8775P甚至比SA8295P的GPU还弱。

为什么？因为SA8775P是舱驾一体芯片，它把晶体管预算从GPU挪给了NPU。座舱不需要那么强的GPU来渲染3D（又不是打游戏），但需要巨量的NPU算力来跑本地大模型对话、多路摄像头感知、驾驶员疲劳检测。

这就是从芯片设计层面验证了我的判断，**NPU正在吃掉GPU的晶体管预算**。芯片厂商用脚投票了。

![](端侧模型与NPU实战2：NPU_vs_GPU，端侧AI的终极形态之争_img_07.png)

> 💡 从手机到PC到汽车到座舱，NPU的算力覆盖了 **35-700 TOPS** 的全频谱。GPU在任何一个端侧场景都找不到自己的不可替代性了。

## ![](端侧模型与NPU实战2：NPU_vs_GPU，端侧AI的终极形态之争_img_08.png)

## 🎯 我的判断，终局长什么样

说几个确定性很高的趋势，以及一些可能让你意外的预测。

![](端侧模型与NPU实战2：NPU_vs_GPU，端侧AI的终极形态之争_img_09.png)**第一，2027年手机NPU突破 200 TOPS，跑满血70B模型**

2023年手机NPU是15-20 TOPS。2025年是45-60 TOPS。年复合增长率接近 **100%**。按这个速度，2027年200 TOPS完全可期。到那时候手机上跑一个满血的LLaMA 70B，实时对话，不掉帧。

到那一步，云端推理的唯一优势就是「模型更大」（400B+）。对于90%的日常AI需求，端侧NPU完全够用。

**第二，「异构智能调度」成为SoC标配**

未来的SoC不是NPU取代GPU，而是CPU + GPU + NPU + DSP四件套，由AI编译器自动把模型的每一层dispatch到最合适的计算单元。高通的AI Engine Direct、Apple的ANE Compiler、联发科的NeuroPilot，都在做这件事。

但主力一定是NPU，其他三个是辅助。就像今天CPU是操作系统的主角但GPU辅助图形一样，未来NPU是AI的主角，GPU辅助渲染。

**第三，NPU开发者体验的质变正在发生**

2025年下半年有几个东西值得关注。

llama.cpp已经有了QNN（高通）和ANE（Apple）的后端。MLC-LLM原生支持高通NPU。ONNX Runtime的DirectML路径在Windows上已经跑通。Google的LiteRT（原TFLite）也在全面拥抱NPU delegate。

也就是说你用PyTorch训好的模型，可以几乎零修改地deploy到NPU上。开发者不需要关心底层是NPU还是GPU，框架帮你搞定。这个体验一旦打通，GPU在推理侧就真的没有存在感了。

**第四，端侧Agent是NPU的杀手级应用**

不是跑一个模型那么简单。是本地LLM + 本地工具调用 + 本地记忆 + 本地感知，形成一个完整的Agent loop，全程不联网。

这需要NPU提供的是什么？持续的、低功耗的、多任务并行的AI算力。

你想想看，一个端侧Agent可能同时在做。语音识别（实时转文字）。意图理解（判断用户想干嘛）。工具调用（操作app）。结果生成（用LLM组织回复）。

四个AI任务同时跑。GPU方案功耗可能要 **8-10W**，手机5分钟就烫手。NPU方案控制在 **2-3W**，可以持续运行一整天。

这才是NPU真正的杀手应用。不是「跑得快」，是「跑得久」。

**第五，NPU可能吞噬DSP甚至部分GPU功能**

这是一个更远的预测。当NPU算力足够高、可编程性足够强时，传统DSP处理的信号处理任务（音频降噪、图像ISP）和部分GPU处理的后处理任务（视频超分、HDR tone mapping），都可能被NPU接管。

到那时候，SoC里的「AI处理单元」可能不再叫NPU，而是变成一个更通用的「智能计算核心」，占据整个芯片面积的 **30-40%**。

这不是空想。Apple的Neural Engine在M4上已经占到了die area的 **~15%**，而且每一代都在扩大。

---

## 🌊 写在最后

回到开头的问题。为什么手机里要同时塞GPU和NPU？

因为我们正处在一个过渡期。GPU是上一代AI推理的范式，NPU是下一代。它们会共存一段时间，但天平已经明确倒向了NPU这边。

原因就一个字，**省**。

省电、省内存带宽、省搬运开销。在端侧这个电池只有几千mAh、散热空间只有巴掌大的战场上，「省」就是最大的竞争力。

而且不光是硬件在变。算法（MoLE查表）、框架（llm.npu任务切分）、编译器（自动异构调度）全都在向着「充分发挥NPU优势」的方向演进。

这不是NPU单方面的胜利，是整个端侧AI栈对GPU范式的集体迁移。

不可逆。

以上，既然看到这里了，说明你对端侧AI的硬件底座是真的感兴趣。关注「AI架构前哨」，后续会拆解更多NPU架构细节、llama.cpp的NPU加速实战、以及端侧Agent的完整落地方案。

![](端侧模型与NPU实战2：NPU_vs_GPU，端侧AI的终极形态之争_img_10.png)