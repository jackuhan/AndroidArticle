原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247483831&idx=1&sn=6592fa859ced326675175ee0284a31ba&chksm=f47f3db5c308b4a3cff881db93be70e637d665d41a7e8e9be7fd18668e589a67fc95b5420a78

# 端侧模型与NPU实战1：端侧跑大模型，Google的LiteRT-LM到底解决了什么问题？

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-04-27 07:53

![封面图](端侧模型与NPU实战1：端侧跑大模型，Google的LiteRT-LM到底解决了什么问题？_img_03.jpg)


> 🔬 五层架构 · 四大引擎对比 · 一套评估框架

前两天我在骁龙8 Gen3上用 LiteRT-LM 跑 Gemma4，NPU后端干出了 **35 tok/s** 的Decode速度。跑完整个流程，说真的，最让我有感触的不是那个速度数字，而是这个框架本身的设计思路。

你想想看，端侧跑大模型这件事，llama.cpp 早就能做了。MLC-LLM 也一直在迭代。Meta 的 ExecuTorch 也在追。

那 Google 为什么还要再造一个轮子？

> 💡 因为前面那些方案，解决的都是「怎么把模型跑起来」的问题。LiteRT-LM 想解决的是「怎么在端侧把 LLM 当成一个生产级服务来跑」。

今天就从这个角度切入，拆一下 LiteRT-LM 的架构设计，再跟其他几个主流引擎做个对比。

---

## 🧱 LiteRT-LM 的五层架构

先上一张整体架构图。

![](端侧模型与NPU实战1：端侧跑大模型，Google的LiteRT-LM到底解决了什么问题？_img_01.png)

从上到下五层，每一层解决一个不同层面的问题。

**第一层，用户API层。** Python、Kotlin、C++、Swift（开发中），四套语言绑定。这层解决的是「开发者怎么调用」的问题。聊天接口、会话管理、流式输出，都在这层封装好。

**第二层，Engine + Session 运行时。** 这是整个框架最有意思的一层。

Engine 是全局单例，负责模型加载、后端选择、资源分配。Session 是每次对话的隔离上下文，管理 **KV Cache**、对话历史、上下文窗口。

你想想看，为什么要把 Engine 和 Session 分开？

因为在端侧场景下，一个模型可能同时服务多个消费者。比如手机上的输入法补全、通知摘要、Agent工具调用，可能同时在用同一个LLM。Engine单例加载一次模型，多个Session共享权重但各自维护KV Cache，这样内存效率最高。

> 💡 这个设计模式在服务端LLM推理（vLLM的PagedAttention、TGI的Session Pool）里很常见，但在端侧框架里，LiteRT-LM是第一个把它做到位的。

**第三层，Executor 硬件抽象层。** 这层是性能的关键。

三个后端通过统一的Executor接口接入。CPU用 **XNNPACK**（Google自研的高性能算子库），GPU用 **ML Drift**（支持OpenCL、Metal、WebGPU），NPU通过 **QNN / NeuroPilot** 直连芯片。

重点是，这三个后端不是互斥的。同一次推理里，NPU跑Attention和FFN，CPU跑Mask/RoPE/KV Cache更新，中间Zero-Copy传数据。这就是我上篇文章里说的「异构调度」。

**第四层，Components 组件层。** Tokenizer、多模态预处理（Vision、Audio）、采样器、约束解码，都是可插拔的模块。

**第五层，LiteRT 基础层。** 就是原来的 TFLite 进化版，负责底层的 FlatBuffer 模型加载、算子注册、内存管理。

---

## 🤔 为什么需要一个专门的端侧LLM框架？

你可能会问，llama.cpp 不也能在手机上跑大模型吗？为什么还需要 LiteRT-LM 这样的框架？

其实吧，区别在于「能跑」和「能用于生产」之间的距离。

**1. 硬件加速的深度不同**

llama.cpp 主要靠 CPU（NEON/AVX），GPU支持是后加的，NPU基本没有。MLC-LLM 通过 TVM 编译可以走GPU/NPU，但需要针对每个硬件做编译。

LiteRT-LM 直接在框架层面内置了三路硬件调度，而且能做异构混合执行。一次推理里，计算密集的扔给NPU，轻量的留给CPU，不需要开发者操心。

**2. 会话管理的成熟度不同**

llama.cpp 的 Session 管理很基础，基本就是一个 context + KV cache。要做多会话、会话恢复、KV Cache 复用，得自己封装。

LiteRT-LM 原生支持多Session并发、Session克隆（用于投机采样）、KV Cache 的 Prompt Caching。这些在端侧Agent场景下很关键。你想象一下，一个手机上的Agent，系统Prompt是固定的，每次用户发消息只需要增量处理新token，Prompt Cache能省掉大量重复计算。

**3. 多模态和Function Calling的集成度不同**

llama.cpp 和 MLC-LLM 主要还是在做纯文本推理。视觉、音频的多模态支持，要么没有，要么是外挂的。

LiteRT-LM 原生集成了 Vision 和 Audio 的预处理管线，加上 Function Calling 支持。所以你可以在端侧构建一个「能看、能听、能调工具」的完整Agent，而不只是一个文本聊天机器人。

> 💡 **框架的边界决定了应用的边界。** llama.cpp 的边界是「端侧文本推理」，LiteRT-LM 的边界是「端侧多模态Agent运行时」。

---

## 📊 四大引擎横向对比

聊了这么多，还是得拿数据说话。我把目前主流的四个端侧LLM推理引擎放在一起比一下。

![](端侧模型与NPU实战1：端侧跑大模型，Google的LiteRT-LM到底解决了什么问题？_img_02.png)

| 维度 | LiteRT-LM | llama.cpp | MLC-LLM | ExecuTorch |
| --- | --- | --- | --- | --- |
| **定位** | 端侧LLM生产运行时 | 通用LLM推理库 | 编译优化推理引擎 | PyTorch端侧运行时 |
| **语言** | C++/Kotlin/Python/Swift | C/C++ | C++/Python/Rust | C++/Python |
| **CPU** | XNNPACK | NEON/AVX2 | TVM CodeGen | XNNPACK |
| **GPU** | ML Drift (OpenCL/Metal) | Metal/Vulkan(有限) | TVM (Vulkan/Metal) | Metal/Vulkan |
| **NPU** | QNN/NeuroPilot 直连 | ❌ 基本没有 | TVM (有限) | CoreML/NNAPI |
| **异构调度** | ✅ NPU+CPU混合 | ❌ 单后端 | ⚠️ 编译时决定 | ⚠️ 委托机制 |
| **多Session** | ✅ 原生支持 | ⚠️ 需封装 | ⚠️ 需封装 | ⚠️ 需封装 |
| **KV Cache管理** | Prompt Caching + 克隆 | 基础 | 基础 | 基础 |
| **多模态** | ✅ Vision + Audio | ⚠️ 社区扩展 | ⚠️ 有限 | ⚠️ 有限 |
| **Function Calling** | ✅ 原生 | ❌ | ❌ | ❌ |
| **模型格式** | .litertlm (FlatBuffer) | GGUF | TVM Relay | ExecuTorch |
| **跨平台** | Android/iOS/Linux/Mac/Web | 几乎所有平台 | Android/iOS/Mac/Web | Android/iOS/Linux |
| **生态成熟度** | ⭐⭐⭐ 快速成长 | ⭐⭐⭐⭐⭐ 最成熟 | ⭐⭐⭐⭐ 成熟 | ⭐⭐⭐ 追赶中 |

坦率的讲，如果你只是想在手机上跑一个模型看看效果，llama.cpp 是最省事的选择，GGUF 模型到处都是，社区生态最好。

但如果你要在端侧构建一个Agent应用，需要多Session、需要NPU加速、需要多模态，LiteRT-LM 目前是架构设计最完整的。

MLC-LLM 的编译优化路线也很有价值，尤其是在没有NPU直连支持的设备上，TVM的编译优化能把GPU性能压榨得更好。

ExecuTorch 的优势是跟 PyTorch 生态无缝衔接，如果你的模型就是 PyTorch 训练的，不想折腾格式转换，ExecuTorch 最顺手。

---

## 🏗️ 一个好的端侧LLM框架该长什么样？

跑完这几个框架，我自己梳理了一套评估端侧LLM推理框架的维度。

**1. 异构调度能力**

端侧设备最大的特点是硬件异构。CPU、GPU、NPU、DSP，每个计算单元的特性完全不同。好的框架必须能在一次推理里，把不同的操作分配给最合适的硬件。

不是简单的「整体跑在GPU上」或「整体跑在NPU上」，而是算子级别的细粒度调度。

**2. 内存效率**

端侧内存有限，**8-16GB** 是目前旗舰机的标配，而且要跟系统和其他App共享。一个好的框架要做到。

模型权重共享（多Session不重复加载）、KV Cache动态管理（不用的Session及时释放）、Zero-Copy数据传递（减少内存拷贝）。

**3. 延迟可预测性**

端侧跟云端不同，用户对延迟的容忍度很低。首Token延迟要 **<1秒**，Decode速度要 **>20 tok/s** 才不会让用户等得烦躁。

框架需要提供可预测的延迟保证，而不是平均很快但偶尔卡顿。具体来说，要避免运行时JIT编译、要做好内存预分配、要处理好热管理导致的降频。

**4. 生命周期管理**

端侧LLM不是跑完就扔的，它是一个长期运行的服务。框架需要处理。

App前后台切换时的模型卸载/重加载、低内存时的优雅降级（比如缩小KV Cache、降低精度）、电池优化（推理完及时释放DSP/NPU）。

**5. 安全和隐私**

端侧推理的一大卖点就是数据不出设备。但框架层面也需要配合。

模型权重加密、推理过程内存隔离、临时数据及时清除。

> 💡 **我的判断** — 目前没有一个框架能在所有维度都做到满分。LiteRT-LM 在架构设计上最接近这个理想状态，但生态成熟度还需要时间。llama.cpp 生态最好但架构设计偏简单。未来的赢家，大概率是谁先把「NPU直连 + 多Session + 多模态」这三件事在生产环境跑通。

---

## 🎯 什么场景该用端侧LLM？

最后聊一下，什么时候该用端侧LLM，什么时候还是老老实实调云端API。

**适合端侧的场景**

- • **隐私敏感** — 医疗记录摘要、个人日记分析、本地文档处理
- • **离线可用** — 飞机上、信号差的地方、车载场景
- • **低延迟交互** — 输入法补全、实时翻译、语音助手的意图识别
- • **高频小任务** — Agent的工具选择、通知分类、短文本摘要（2B模型足够）
- • **成本敏感** — 每天几万次推理，云端API费用扛不住的场景

**不适合端侧的场景**

- • **复杂推理** — 长文档分析、多步推理链、需要70B+模型能力的任务
- • **大上下文** — 超过4K token的上下文窗口，端侧内存吃不消
- • **批量处理** — 需要同时处理大量请求，端侧吞吐跟不上

> 💡 一个有意思的趋势是「端云协作」。简单任务端侧2B模型直接处理，复杂任务上传到云端用大模型。LiteRT-LM 的 Session 管理和 Function Calling 设计，天然适合这种混合架构。

---

怎么说呢，端侧LLM推理这个赛道，正在从「能跑」走向「能用」。

llama.cpp 证明了「在手机上跑大模型」是可行的。LiteRT-LM 在试图证明「在手机上把大模型当成生产服务来用」也是可行的。

这两件事之间的距离，就是一个完整框架该填补的。

以上，既然看到这里了，如果你正在做端侧AI相关的工作，建议花半天时间跑一下 LiteRT-LM 的 demo。不是为了用它替代现有方案，而是看看Google在端侧LLM推理这件事上的架构思考，挺有启发的。

> / AI架构前哨
> / AI资深系统架构师 · 端侧AI × Agent设计