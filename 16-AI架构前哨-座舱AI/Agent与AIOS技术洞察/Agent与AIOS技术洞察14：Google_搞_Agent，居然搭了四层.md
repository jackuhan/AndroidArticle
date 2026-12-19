原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247484846&idx=1&sn=d52b58599ef966da59927789ec6a68e6&chksm=f47f39acc308b0ba84eea5df599bf6fa2aad1083431a4a35f1155b9bc9a34b5b3f341cca44e2

# Agent与AIOS技术洞察14：Google 搞 Agent，居然搭了四层

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-05-06 11:49

![封面图](Agent与AIOS技术洞察14：Google_搞_Agent，居然搭了四层_img_08.jpg)


> 🏗️ 从端侧 LiteRT-LM 到云端 Vertex AI，一个系统架构师眼中的 Agent 基础设施全景

---

我最近在翻 Google 的开发者文档，越翻越觉得不对劲。

不是那种「哎这个 API 不好用」的不对劲，是那种「等等，这玩意好像比我想的大很多」的不对劲。

你想想看，光跟 Agent 沾边的项目，Google 就同时在推 AICore、LiteRT-LM、ADK、A2A、Agent Platform 这么多条线。每条线都有独立的 GitHub 仓库、独立的文档站、独立的 SDK。

一般公司搞一两个就够呛了，Google 同时铺这么多。

这不是在做产品，这是在搭基础设施。

你把这些项目摞在一起看，会发现它们刚好覆盖了从手机芯片到云端集群的每一层。就像当年 Android 从 Linux 内核到应用商店搞了一整套一样，Google 这次想在 Agent 这个赛道上，再来一遍。

我花了些时间把这四层理清楚了，今天彻底拆开聊聊。

---

## 🗺️ 四层全景，先有个全局感

在细说之前，先上一张全景图。

![](Agent与AIOS技术洞察14：Google_搞_Agent，居然搭了四层_img_01.png)

从下往上看，这四层分别是

**第一层，端侧推理层** ，包括 AICore（系统级 Gemini Nano 服务）和 LiteRT-LM（开源端侧 LLM 推理框架），负责在设备上跑模型。

**第二层，ADK** ，Agent Development Kit，开源的 Agent 开发框架。Python/TypeScript/Go/Java 四种语言 SDK。

**第三层，A2A + MCP** ，两个通信协议。A2A 管 Agent 跟 Agent 之间怎么对话，MCP 管 Agent 跟工具之间怎么交互。

**第四层，Vertex AI Agent Platform** ，企业级的 Agent 构建、部署、治理、优化平台。四大支柱 Build/Scale/Govern/Optimize。

你如果做过系统架构，一眼就能看出来，这就是一个经典的分层架构。每一层解决一个问题，层与层之间通过标准接口解耦。

跟操作系统的设计哲学一模一样。

---

## 🔧 第一层，端侧推理，两条并行路线

Google 在端侧布了两条线，一条封闭一条开源。这个设计很有意思。

### AICore，系统级 Gemini Nano 服务

AICore 是 Android 的系统服务，跟 AMS、WMS 同一个级别。它在手机本地跑 Gemini Nano，遵循 **Private Compute Core** 原则，完全隔离，不能直接上网，数据不出设备。

![](Agent与AIOS技术洞察14：Google_搞_Agent，居然搭了四层_img_02.png)

它通过 ML Kit GenAI APIs 对外暴露六个高级能力

| API | 功能 | 特点 |
| --- | --- | --- |
| **Prompt** | 自定义文本/多模态提示 | 最灵活 |
| **Summarization** | 摘要 | 最多 4K tokens |
| **Proofreading** | 校对 | 最多 256 tokens |
| **Rewriting** | 改写换风格 | 最多 256 tokens |
| **Image Description** | 图片描述 | 单张图 |
| **Speech Recognition** | 语音转文字 | 音频流 |

所有 App 共用一个 Gemini Nano 实例，有 Per-App 推理速率配额和电池配额。只允许前台调用，后台直接返回 `BACKGROUND_USE_BLOCKED`。

设备支持已经覆盖 **50+ 设备**，Pixel 9/10、Samsung Galaxy S25/S26、小米 15、OPPO Find X8/X9、vivo X200 系列。

### LiteRT-LM，开源端侧 LLM 框架

LiteRT-LM 是 Google 的另一条端侧路线，完全开源，已经在 **Chrome、Chromebook Plus、Pixel Watch** 上量产。

坦率的讲，这条线比 AICore 猛多了。

LiteRT-LM 不限于 Gemini Nano，它支持一大堆开源模型

- • **Gemma 4** E2B/E4B（Google 自家）
- • **Llama**（Meta）
- • **Phi-4**（Microsoft）
- • **Qwen**（阿里）
- • **SmoLM、FastVLM** 等

底层是 LiteRT（原 TensorFlow Lite 的进化版），上面搭了一层 LLM 专用的编排层，管 KV Cache、Session 克隆、Prompt 缓存、有状态推理这些 LLM 特有的脏活。

> 💡 最关键的一点，LiteRT-LM 已经支持 **Function Calling**。端侧可以直接跑一个有工具调用能力的 Agent，不需要云端。Google 官方博客的原话是「Bring state-of-the-art agentic skills to the edge with Gemma 4」。

硬件加速也很完整

| 平台 | CPU | GPU | NPU |
| --- | --- | --- | --- |
| **Android** | XNNPACK | OpenGL/OpenCL | Qualcomm/MediaTek |
| **iOS/macOS** | XNNPACK | Metal/WebGPU | — |
| **Web** | XNNPACK | WebGPU | — |
| **Linux/Windows** | XNNPACK | WebGPU/OpenCL | Qualcomm |
| **IoT** | XNNPACK | WebGPU | Qualcomm |

### 两条线的关系

| 维度 | AICore | LiteRT-LM |
| --- | --- | --- |
| **开放性** | 闭源系统服务 | 完全开源 |
| **模型** | 仅 Gemini Nano | Gemma/Llama/Phi/Qwen... |
| **隐私** | Private Compute Core 隔离 | App 自行管理 |
| **能力** | 6 个高级 API | 完整 LLM 推理 + Function Calling |
| **部署** | 系统预装，App 无需管模型 | App 自行下载模型 |
| **适用场景** | 轻量级 AI 增强 | 端侧 Agent / 复杂推理 |

> **反直觉的点**，这两条线不是竞争关系，是互补的。AICore 面向「不想操心模型的普通开发者」，LiteRT-LM 面向「要在端侧跑完整 Agent 的专业开发者」。跟 Android 里 MediaPlayer（简单）和 ExoPlayer（专业）的分工一模一样。

---

## 🏗️ 第二层，ADK，Agent 的 Android SDK

如果说端侧推理层是底层硬件抽象，那 ADK 就是开发者直接打交道的应用框架。

ADK 全称 Agent Development Kit，开源项目，Apache 2.0 许可。

### Agent 类型体系

ADK 把 Agent 分成三类

| 类型 | 核心引擎 | 适用场景 |
| --- | --- | --- |
| **LlmAgent** | LLM 驱动 | 灵活推理、动态决策、工具调用 |
| **Workflow Agent** | 确定性逻辑 | SequentialAgent / ParallelAgent / LoopAgent |
| **Custom Agent** | 自定义代码 | 继承 BaseAgent，完全自定义 |

真正做过 Agent 系统的人都知道，不是所有环节都需要 LLM 来决策。Workflow Agent 就是干确定性编排的，Serial 串行、Parallel 并行、Loop 循环。三个加上 LlmAgent，基本能组合出任意复杂的 Agent 编排。

### 事件驱动 + Runner 架构

![](Agent与AIOS技术洞察14：Google_搞_Agent，居然搭了四层_img_03.png)

ADK 内部是事件驱动的。所有交互都被抽象成 **Event**，Runner 是中心协调器。

**Event** ，用户消息、Agent 回复、工具调用、工具结果，全是事件。

**Runner** ，接收事件、分发给 Agent、收集结果。

**Session/State** ，三层粒度的状态管理（App 级、User 级、Session 级）。

**Memory** ，跨 Session 长期记忆，支持向量检索。

**Artifact** ，Agent 产生的文件/二进制产物。

这个设计跟 Android 的 Handler-Looper-MessageQueue 完全同构。Event 对应 Message，Runner 对应 Looper，Agent 对应 Handler。

### 工具系统

| 工具类型 | 说明 | 亮点 |
| --- | --- | --- |
| **FunctionTool** | 普通函数包装 | 最简单 |
| **AgentTool** | 把 Agent 当工具 | 无限套娃 |
| **MCP Tool** | 接入 MCP 生态 | 标准化 |
| **Built-in** | Google Search / 代码执行 | 开箱即用 |
| **Long-running** | 需要人工介入 | 异步审批 |

AgentTool 是最有意思的设计，它让 Agent 的组合变成无限套娃。一个主 Agent 可以把子 Agent 当工具来用，子 Agent 内部又可以有自己的工具和子 Agent。

> 💡 ADK 有一个「渐进式绑定」的部署路径。本地开发（0绑定）→ Cloud Run（轻度）→ GKE（中度）→ Agent Engine（深度）。每往上走一步，能力多一层，对 Google Cloud 的依赖也深一层。

---

## 🔗 第三层，A2A + MCP，Agent 世界的 TCP/IP

这一层解决的是通信问题。

### A2A，Agent 之间怎么说话

A2A 全称 Agent2Agent Protocol，已捐给 Linux Foundation，五套 SDK（Python/Go/JS/Java/.NET）。

![](Agent与AIOS技术洞察14：Google_搞_Agent，居然搭了四层_img_04.png)

核心设计

- • **传输层** ，JSON-RPC 2.0 over HTTP(S)
- • **发现机制** ，Agent Card（类似 DNS 的 JSON 能力描述文件）
- • **三种交互** ，同步请求/响应、SSE 流式、异步 Webhook 推送
- • **Opacity 原则** ，不暴露内部状态、记忆、工具实现

最关键的是 **Opacity（不透明性）**。A2A 允许 Agent 协作但不要求暴露内部实现。跟 Android Binder IPC 一样，你只看到 AIDL 接口，不知道对面是哪个进程在干活。

### MCP，Agent 跟工具怎么说话

MCP 解决 Agent 调用外部工具的问题。A2A 是 Agent 间的「HTTP」，MCP 是 Agent 跟工具间的「POSIX」。

两个协议互补，一个管平级协作，一个管上下调用。

> **反直觉的点**，A2A 最大价值不在技术上，在组织上。它让不同团队、不同公司的 Agent 能协作，不需要事先约定接口。对大型组织来说，这是解锁 Multi-Agent 系统的关键。

---

## ☁️ 第四层，Vertex AI Agent Platform，四大支柱

最上面这一层，原来叫 Vertex AI，现在正式更名为 **Gemini Enterprise Agent Platform**。

坦率的讲，这一层才是 Google 真正想赚钱的地方。前面三层全是「修路」，这一层是「收过路费」。

先上一张 Agent Platform 的内部架构图，再逐个拆。

![](Agent与AIOS技术洞察14：Google_搞_Agent，居然搭了四层_img_05.png)

Agent Platform 围绕四大支柱组织，覆盖 Agent 从出生到死亡的完整生命周期。

### 🔨 Build（构建）— 两条开发路径

Google 提供了两条完全不同的 Agent 创建路径

**Agent Studio（低代码路线）**，可视化协作工作区，不写代码就能搭 Agent。适合快速原型验证和业务型 Agent。你可以在这里面测试 Gemini 3 的提示词、传图片、传视频，直接看效果。

**ADK（代码优先路线）**，就是前面第二层说的 Agent Development Kit。适合复杂多 Agent 编排、需要精细控制逻辑和环境模拟的场景。

围绕这两条路径，配了一堆支撑组件

| 组件 | 功能 | 亮点 |
| --- | --- | --- |
| **Agent Garden** | 预建 Agent 样本库 | 覆盖常见 AI 模式和用例，加速开发 |
| **Model Garden** | 200+ 模型市场 | Google/Anthropic/Meta/开源全有，一站选型 |
| **RAG Engine** | 企业私有数据接入 LLM | 降低幻觉，Ground to enterprise data |
| **Vector Search** | AI 原生向量搜索引擎 | 支持 QPS 弹性扩缩 |

> 💡 Agent Garden 比较有意思。它不是「模板」那种简单的东西，是可以直接部署的预建 Agent 样本，附带完整的工具链和编排逻辑。相当于 Android 时代的 Sample App，但能力级别高很多。

### 🚀 Scale（扩展）— 真正的企业级运行时

这一块解决的核心问题是，你的 Agent 写好了，怎么让它在生产环境里跑得稳。

**Agent Runtime**

全托管的无服务器运行时。你部署一个 Agent 上去，不用管底层基础设施、扩缩容、冷启动这些脏活。内置 Cloud Trace + Cloud Logging + Cloud Monitoring，可观测性开箱即有。

部署方式有 5 种，从最轻到最重

| 方式 | 适用场景 |
| --- | --- |
| **ADK 直接部署** | 最简单，一条命令 |
| **容器部署** | 自定义运行环境 |
| **Cloud Run** | 无服务器容器 |
| **GKE** | 大规模 K8s 编排 |
| **Agent Engine** | 全托管，最深度绑定 |

还有个硬核功能，**双向流式通信**（Bidirectional Streaming），适合实时对话型 Agent。

**Sessions（会话管理）**

维护单次对话内的完整上下文状态。Agent 的每轮交互历史、中间产物、工具调用记录，全在 Session 里。Session 同时也是 Memory Bank 的数据来源。

**Memory Bank（长期记忆）**

这是跟所有竞品拉开差距的组件。

Memory Bank 的核心能力

- • **跨 Session 持久记忆**，上周的对话偏好，这周还记得
- • **Memory Profile**，给每个用户建立个性化记忆档案
- • **Event Ingestion**，把事件流灌进去，自动提取关键记忆
- • **Memory Generation**，从对话历史中自动生成结构化记忆
- • **Memory Retrieval**，按需检索相关记忆注入 Context

> **反直觉的点**，做过 OS 的人应该对 Memory Bank 的设计很敏感。这玩意就是一个「用户态的虚拟内存管理器」。Session 是 RAM（当前运行态），Memory Bank 是磁盘（持久态），Memory Profile 是页表（索引）。从 Session 到 Memory Bank 的自动提取，就是 Page Out；从 Memory Bank 检索注入 Context，就是 Page In。操作系统几十年前就做过的事，现在在 Agent 层重新做一遍。

**Code Execution**

安全沙箱内运行 Python 代码。Agent 遇到计算问题时可以动态生成代码执行，不只是纯文本推理。还有 **Computer Use**，让 Agent 能操作图形界面模拟人类点击。

### 🛡️ Govern（治理）— 企业级安全管控

说真的，这一块是最被低估的部分。大多数人聊 Agent 只聊能力，不聊治理。但你把 Agent 放进企业环境，没有治理就是灾难。

**Agent Registry（注册中心）**

Agent 部署到平台后自动注册。注册中心存了所有 Agent 和 MCP Server 的元数据

- • 版本信息
- • 使用的框架（ADK 等）
- • 具备的能力（MCP 工具名称和标注）
- • 端点地址

你可以查询注册中心来发现可用的 Agent 和工具。跟微服务时代的 Service Registry 一模一样。

**Agent Identity（身份标识）**

每个 Agent 部署时都会获得一个唯一身份，格式是 **SPIFFE**（Secure Production Identity Framework for Everyone）。

这个设计非常硬核。不是用共享 Service Account 那种粗粒度的方式，而是每个 Agent 有自己独立的 IAM 身份。管理员可以给 Agent A 授权访问某个 Cloud Storage Bucket，但 Agent B 不行。

还有个 **Agent Identity Auth Manager**，管 OAuth 2.0 的刷新 Token，让 Agent 能代替用户安全调用工具，开发者不需要自己管理敏感凭证。

**Agent Gateway（策略执行网关）**

Agent 的所有对外流量都经过这个网关。它是运行时策略执行点

- • 拦截 Agent 对工具/其他 Agent 的调用
- • 执行访问控制策略
- • 配合 Model Armor 检查工具调用和响应的安全性
- • 基于 Agent Identity 做细粒度权限判断

> 💡 如果你做过微服务，Agent Gateway 就是 Agent 世界的 API Gateway + Service Mesh Sidecar 的合体。所有出站流量过网关，所有策略在网关执行。经典的零信任架构（Zero Trust）在 Agent 层的实现。

**Model Armor（AI 威胁防护）**

实时扫描 AI 威胁和漏洞。集成 Security Command Center，做 AI 层面的入侵检测。

**Application Design Center**

帮你设计和预配安全的基础设施模板。确保 Agent Gateway、Model Armor 策略、IAM 配置从部署那一刻起就是正确的。相当于「安全蓝图」。

### 📊 Optimize（优化）— 数据飞轮

**Cloud Observability**

基于 OpenTelemetry 协议，采集三类信号

- • **Traces** ，Agent 推理路径的完整链路
- • **Logs** ，事件和错误
- • **Metrics** ，延迟、Token 使用量

数据来源覆盖 Agent Platform + Agent Gateway + Model Armor。还有个 **Topology** 视图，可视化 Agent 之间的依赖关系和交互拓扑。

**GenAI Evaluation Service**

在线评估 Agent 质量。用 Auto SxS（Side-by-Side 自动评测）对比不同版本的 Agent 表现。

**Example Store**

存储标准交互样本。跟 Evaluation 配合，形成持续改进的数据飞轮。

> 💡 Google 在 Optimize 这块的设计哲学很清晰，不是一次性调优，而是构建一个 **持续改进闭环**。数据采集（Observability）→ 质量评估（Evaluation）→ 标杆对比（Example Store）→ 调优部署 → 继续采集。这就是经典的数据飞轮。

---

### Vertex AI 架构总结

把四大支柱摞在一起看，Agent Platform 真正做到了 Agent 的「全生命周期管理」

| 阶段 | 支柱 | 核心组件 |
| --- | --- | --- |
| 开发 | Build | Agent Studio / ADK / Agent Garden / Model Garden |
| 运行 | Scale | Agent Runtime / Sessions / Memory Bank / Code Execution |
| 管控 | Govern | Agent Registry / Agent Identity / Agent Gateway / Model Armor |
| 改进 | Optimize | Observability / Evaluation / Example Store / Topology |

坦率的讲，目前市面上没有第二家能做到这个完整度。AWS Bedrock Agent 有 Build 和 Scale，但 Govern 和 Optimize 差得远。Azure AI Studio 在 Build 上不错，但 Agent Identity + Gateway 这套零信任治理体系，Google 是独一份。

---

## 🎯 架构师视角，Google 到底在下什么棋

![](Agent与AIOS技术洞察14：Google_搞_Agent，居然搭了四层_img_06.png)

把这四层摞在一起看，Google 的战略意图就很清楚了。

**它在做 Agent 时代的 Android。**

| Android 时代 | Agent 时代 | 开放程度 |
| --- | --- | --- |
| Linux Kernel | AICore + LiteRT-LM（端侧推理） | AICore 免费 / LiteRT-LM 开源 |
| Android SDK | ADK（Agent 开发框架） | Apache 2.0 开源 |
| Binder IPC | A2A + MCP（通信协议） | 捐给 Linux Foundation |
| Google Play Services | Vertex AI Agent Platform（商业闭环） | 闭源商业产品 |

越靠近底层和标准层越开放，越靠近商业变现层越封闭。经典的「开放核心」商业模式。

而且 Google 有一个其他玩家不具备的优势，**端到云的垂直整合**

- • Apple 有端侧但缺云端 Agent 生态
- • OpenAI 有模型但缺端侧
- • Anthropic 有推理能力但缺平台
- • 只有 Google，四层全有

端侧有 AICore + LiteRT-LM，框架有 ADK，协议有 A2A，云端有 Vertex AI Agent Platform。从芯片到云端一条龙。

---

## 🤔 几个值得跟踪的问题

聊到这里，有几个我还没想明白的问题，先记在这

**1. LiteRT-LM + ADK 的端侧整合**

LiteRT-LM 已经支持 Function Calling，ADK 有完整的 Agent 编排能力。什么时候两者打通，让 ADK 直接在端侧调用 LiteRT-LM 做推理？那时候才是真正的「端侧 Agent Runtime」。

**2. Agent Identity 和 Agent Gateway 的成熟度**

Agent Platform 的 Govern 支柱里，Agent Identity（Agent 身份管理）和 Agent Gateway（策略执行网关）这两个组件，感觉是给大规模 Multi-Agent 系统准备的基础设施。但目前还没看到大规模采用案例。

**3. LiteRT-LM 的模型生态**

LiteRT-LM 在 HuggingFace 上的 `litert-community` 已经有 Gemma、Llama、Phi、Qwen 的预转换模型。这个生态能长多大，直接决定了端侧 Agent 的天花板。

**4. 跟 Apple Intelligence 的路线之争**

Apple 走的是「AI 能力嵌入系统体验」路线（Siri、App Intents），不太搞开放框架。Google 走「搭平台做生态」的路线。我倾向于两条路会并存，但 Google 在开发者生态上的优势明显更大。

---

以上，既然看到这里了，说明你对 Agent 基础设施的架构设计是真感兴趣的。

Google 这四层架构，不管你最终用不用它的产品，设计思路本身就值得学习。分层解耦、标准先行、开放核心、端云整合，这些原则放到任何大型系统的架构设计里都适用。

我后面会分别深拆 ADK 的内部运行机制和 A2A 协议的设计细节，如果你有什么特别想了解的，留言告诉我。

![](Agent与AIOS技术洞察14：Google_搞_Agent，居然搭了四层_img_07.png)