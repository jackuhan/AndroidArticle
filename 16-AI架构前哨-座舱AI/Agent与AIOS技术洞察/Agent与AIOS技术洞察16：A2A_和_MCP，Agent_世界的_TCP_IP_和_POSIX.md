原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247484919&idx=1&sn=725ba339565fa1cbf69f65021f6ab7ad&chksm=f47f39f5c308b0e3726e123ad7575f71d60f6a1e42a2ed46f13d17e29c539ee12c7d9b934761

# Agent与AIOS技术洞察16：A2A 和 MCP，Agent 世界的 TCP/IP 和 POSIX

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-05-07 15:50

![封面图](Agent与AIOS技术洞察16：A2A_和_MCP，Agent_世界的_TCP_IP_和_POSIX_img_05.jpg)


> 🔗 两个协议 · 两种关系 · 一套完整的 Agent IPC 栈

---

最近跟很多人聊 Agent 架构，发现大家对 A2A 和 MCP 这两个协议的定位经常搞混。

「A2A 不就是升级版的 MCP 吗？」
「MCP 都能调工具了，还要 A2A 干嘛？」
「两个协议会不会最后合并成一个？」

今天把这两个协议掰开揉碎，彻底讲清楚。

先给结论，**它们不是竞争关系，是互补关系**。就像 TCP/IP 和 POSIX 一样，一个管网络通信，一个管本地系统调用。你不会问「TCP 和 POSIX 为什么不合并成一个」对吧？

---

## 🎯 一句话定位

![](Agent与AIOS技术洞察16：A2A_和_MCP，Agent_世界的_TCP_IP_和_POSIX_img_01.png)

| 协议 | 解决的问题 | 关系类型 | OS 类比 |
| --- | --- | --- | --- |
| **A2A** | Agent 跟 Agent 之间怎么说话 | 对等协作（Peer-to-Peer） | TCP/IP + HTTP |
| **MCP** | Agent 跟工具/数据怎么交互 | 主从调用（Host-Client-Server） | POSIX syscall |

A2A 管的是**平级对话**，两个 Agent 互相不知道对方的内部实现，通过标准协议协作。

MCP 管的是**上下调用**，Agent 作为 Host 去调用外部的 Tool Server，获取数据和执行能力。

> 💡 一个做分布式系统的人应该秒懂。A2A 是服务间通信（gRPC/REST），MCP 是服务内部调用本地库（syscall/FFI）。两者必须共存，缺一不可。

---

## 📋 协议细节对比

### 基础架构

| 维度 | A2A | MCP |
| --- | --- | --- |
| **传输层** | JSON-RPC 2.0 over HTTP(S) | JSON-RPC 2.0 over stdio/HTTP |
| **连接模型** | 无状态 HTTP 请求（可选 SSE/WebSocket） | 有状态连接（长连接） |
| **发现机制** | Agent Card（JSON 能力描述文件） | 无标准发现（手动配置） |
| **角色划分** | Client ↔ Server（对称） | Host → Client → Server（层级） |
| **开源归属** | Linux Foundation，Google 发起 | Anthropic 发起，开源标准 |
| **SDK** | Python/Go/JS/Java/.NET（5 套） | Python/TS/Java/C#（4+ 套） |
| **设计灵感** | REST API + ServiceMesh | Language Server Protocol (LSP) |

### 交互模式

**A2A 的三种交互方式**

```
    
    
    
  1. 同步请求/响应  → 简单问答，一问一答
2. SSE 流式      → 长任务过程中实时推送进度
3. 异步推送      → 超长任务，完成后回调通知
```

**MCP 的能力暴露**

```
    
    
    
  Server → Client 暴露:
  - Resources: 数据/上下文（文件、数据库记录）
  - Tools: 可执行函数（搜索、计算、API调用）
  - Prompts: 预设的提示词模板

Client → Server 提供:
  - Sampling: 让 Server 反过来请求 LLM 推理
```

> **反直觉的点**，MCP 有个「Sampling」能力，允许 Server 反过来请求 Client 做 LLM 推理。这打破了简单的「Agent 调工具」的单向关系。Server 也可以是「智能的」，可以向 Host 要 LLM 能力来辅助自己的逻辑。这在 A2A 里不需要，因为 A2A 双方本来就都是有 LLM 的 Agent。

---

## 🔑 核心设计哲学对比

### A2A 的三大原则

**1. Opacity（不透明性）**

A2A 协议最核心的设计原则。两个 Agent 协作时，**不暴露内部实现**。

你不知道对面的 Agent 用的是什么框架（LangChain？ADK？AutoGen？），不知道它内部的记忆结构，不知道它调用了哪些工具。你只看到标准化的输入输出。

跟 Android 的 Binder IPC 一模一样。你调一个 AIDL 接口，不知道对面是哪个进程、什么语言实现的。接口契约就是全部。

**2. Agent Card（能力发现）**

每个 A2A Agent 都有一张「名片」，JSON 格式，描述自己能干什么

```
    
    
    
  {
  "name": "TravelPlanner",
  "description": "Plan travel itineraries",
  "capabilities": ["text", "forms"],
  "endpoint": "https://travel.example.com/a2a",
  "authentication": {"type": "oauth2"}
}
```

跟 DNS + ServiceMesh 的服务发现异曲同工。Agent Card 是 Agent 世界的 DNS 记录。

**3. 任务生命周期管理**

A2A 有完整的 Task 状态机

```
    
    
    
  submitted → working → input-required → completed/failed/canceled
```

长任务可以挂起等人工输入（input-required），这不是简单的 HTTP API 能搞定的。

### MCP 的三大原则

**1. 标准化接口（POSIX 哲学）**

MCP 想做的事跟 POSIX 一样，给所有 Tool 定义统一接口规范。

以前每个 Agent 框架都有自己的 Tool 格式，LangChain 的、AutoGen 的、Claude 的、GPT 的全不一样。MCP 说「大家都别搞了，用我的标准」。

```
    
    
    
  Tool = {
  name: string,
  description: string,  
  inputSchema: JSONSchema,
  annotations: { ... }  // 安全标注
}
```

**2. Host/Client/Server 三层架构**

```
    
    
    
  ┌─────────────────────────┐
│   Host（LLM 应用）        │  Claude Desktop / VS Code
│  ┌───────────────────┐  │
│  │  Client           │  │  连接器，管理连接
│  └───────────────────┘  │
└─────────┬───────────────┘
          │ JSON-RPC
┌─────────▼───────────────┐
│  Server（Tool 提供者）    │  文件系统 / 数据库 / API
└─────────────────────────┘
```

Host 是 LLM 应用（比如 Claude Desktop），Client 是 Host 内部的连接器，Server 是外部的 Tool 服务。

跟 LSP（Language Server Protocol）的设计完全同源。VS Code 是 Host，Language Client 是连接器，Language Server 是外部服务。

**3. 安全优先**

MCP 在协议层就强制要求了安全原则

- • 用户必须明确同意每个 Tool 的调用
- • 数据不能在未经授权的情况下传输
- • Tool 描述被视为「不可信」（防 prompt injection）
- • LLM Sampling 需要用户批准

---

## 📊 协作场景拆解

![](Agent与AIOS技术洞察16：A2A_和_MCP，Agent_世界的_TCP_IP_和_POSIX_img_02.png)

### 场景一，纯 MCP（Agent + Tools）

```
    
    
    
  用户 → Agent → MCP Client → MCP Server (Google搜索)
                           → MCP Server (文件系统)
                           → MCP Server (数据库)
```

一个 Agent，接了多个工具。最常见的场景。

### 场景二，纯 A2A（多 Agent 协作）

```
    
    
    
  用户 → Agent A (旅行规划)
         ↕ A2A
       Agent B (航班搜索)
         ↕ A2A  
       Agent C (酒店预订)
```

多个 Agent 对等协作，每个 Agent 是独立的服务。

### 场景三，A2A + MCP 组合（生产级架构）

```
    
    
    
  用户 → 主 Agent
         │
         ├─ MCP → 本地工具（文件、代码执行）
         │
         ├─ A2A → 外部 Agent A（第三方服务）
         │            └─ MCP → Agent A 自己的工具
         │
         └─ A2A → 外部 Agent B（另一个团队的服务）
                      └─ MCP → Agent B 自己的工具
```

> 💡 这才是真正的生产架构。A2A 处理跨组织、跨团队的 Agent 协作，MCP 处理每个 Agent 内部的工具调用。两层互不干扰。

---

## 🏗️ 技术实现差异

### A2A 的核心 API

```
    
    
    
  POST /a2a               → 发送消息/创建任务
GET  /a2a/tasks/{id}    → 查询任务状态
POST /a2a/tasks/{id}/cancel → 取消任务

Agent Card:
GET  /.well-known/agent.json → 获取 Agent 能力描述
```

### MCP 的核心协议方法

```
    
    
    
  initialize          → 握手，交换能力
tools/list          → 列出可用工具
tools/call          → 调用工具
resources/list      → 列出可用资源
resources/read      → 读取资源
prompts/list        → 列出可用提示词
sampling/createMessage → Server 请求 LLM 推理
```

### 连接生命周期对比

| 阶段 | A2A | MCP |
| --- | --- | --- |
| 发现 | Agent Card（.well-known/agent.json） | 手动配置 Server 地址 |
| 握手 | 无（HTTP 无状态） | initialize + 能力协商 |
| 通信 | 每次独立 HTTP 请求 | 有状态长连接 |
| 认证 | OAuth2 / API Key | 由传输层自行处理 |
| 断连 | 无需处理 | 优雅关闭通知 |

---

## 🤔 五个常见误解

**误解 1，「A2A 是 MCP 的升级版」**

❌ 错。它们解决不同的问题。A2A 管 Agent 间通信，MCP 管 Agent 与工具通信。你不会说 gRPC 是 syscall 的升级版。

**误解 2，「有了 A2A 就不需要 MCP」**

❌ 错。一个 Agent 内部要调工具还是走 MCP。A2A 只管 Agent 之间的对话，不管 Agent 内部怎么实现。

**误解 3，「MCP Server 和 A2A Agent 是一回事」**

❌ 错。MCP Server 是无状态的工具提供者，不做决策。A2A Agent 是有 LLM、有推理能力、能自主决策的智能体。差别巨大。

**误解 4，「两个协议最终会合并」**

不太可能。就像 HTTP 和 POSIX 不会合并一样。它们的抽象层次不同，合并会导致协议臃肿。

**误解 5，「A2A 只能用 Google 的框架」**

❌ 错。A2A 已捐给 Linux Foundation，跟 Google 解绑了。你用 LangGraph 写的 Agent 一样可以实现 A2A 接口。DeepLearning.AI 的课程里演示了 ADK、LangGraph、BeeAI 三种框架的 A2A 互通。

---

## 🎯 架构师视角，Agent 通信栈全景

![](Agent与AIOS技术洞察16：A2A_和_MCP，Agent_世界的_TCP_IP_和_POSIX_img_03.png)

把 A2A 和 MCP 放到完整的 Agent 通信栈里

| 层级 | 功能 | 协议/技术 | OS 网络栈类比 |
| --- | --- | --- | --- |
| **应用层** | Agent 业务逻辑 | ADK / LangGraph / CrewAI | 应用程序 |
| **协作层** | Agent 间通信 | **A2A** | HTTP/gRPC |
| **工具层** | Agent 调用工具 | **MCP** | POSIX / syscall |
| **传输层** | 消息编码和传输 | JSON-RPC 2.0 | TCP |
| **网络层** | 实际连接 | HTTP(S) / stdio / WebSocket | IP |

> **反直觉的点**，A2A 和 MCP 都用 JSON-RPC 2.0 作为底层消息格式。这不是巧合，是刻意对齐。就像 HTTP/1.1 和 HTTP/2 底层都跑在 TCP 上一样。统一消息格式让中间件和工具链可以复用。

---

## 📐 选型决策树

遇到 Agent 通信需求时，怎么选？

**问题 1，对方有 LLM 吗？有自主决策能力吗？**

- • 有 → A2A（Agent 对 Agent）
- • 没有 → MCP（Agent 对工具）

**问题 2，对方是你自己团队的还是外部的？**

- • 外部（跨组织/跨公司）→ A2A（Opacity 保护内部实现）
- • 内部（同一系统内）→ 都行，MCP 更轻量

**问题 3，需要长任务管理吗？**

- • 需要（带状态机、可暂停恢复）→ A2A（有 Task lifecycle）
- • 不需要（调一下就完事）→ MCP

**问题 4，对方需要反过来请求你做 LLM 推理吗？**

- • 需要 → MCP（Sampling 机制）
- • 不需要 → 都行

---

## 🔮 未来趋势判断

**1. A2A 会成为 Multi-Agent 系统的事实标准**

Linux Foundation 背书 + 5 套 SDK + DeepLearning.AI 课程 + Google/IBM 推动。adoption 曲线已经起来了。

**2. MCP 生态会继续爆发**

Claude、ChatGPT、VS Code、Cursor 全支持。MCP Server 生态已经有上千个了。它会成为 AI 应用连接外部世界的标准接口。

**3. 两者会出现「网关」产品**

类似 API Gateway 的角色，同时理解 A2A 和 MCP，做协议转换和路由。Google 的 Agent Gateway 已经在做这件事了。

**4. Agent 身份和认证会是下一个战场**

当 Agent 跨组织协作时，「这个 Agent 是谁」「它有什么权限」变成关键问题。A2A 的 Agent Card + Vertex AI 的 Agent Identity 是目前最完整的方案。

---

以上，既然看到这里了，说明你对 Agent 通信协议的设计有认真思考。

A2A 和 MCP 的关系其实特别简单。**A2A 是 Agent 的社交网络协议，MCP 是 Agent 的本地系统调用**。一个让 Agent 能跟世界上其他 Agent 交流，一个让 Agent 能操作本地的工具和数据。

两者加在一起，就构成了 Agent 世界的完整 IPC 栈。

这三篇文章（四层全景 → ADK 内部 → A2A + MCP 协议）到这里就完成了 Google Agent 生态的全面拆解。如果对某一块想更深入了解，留言告诉我。

![](Agent与AIOS技术洞察16：A2A_和_MCP，Agent_世界的_TCP_IP_和_POSIX_img_04.png)[Google 搞 Agent，居然搭了四层](https://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247484846&idx=1&sn=d52b58599ef966da59927789ec6a68e6&scene=21#wechat_redirect)

[拆开 Google ADK，里面是一个微型操作系统](https://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247484887&idx=1&sn=60745b59e5b754382078c26cd216bf68&scene=21#wechat_redirect)