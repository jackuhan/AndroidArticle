原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247484887&idx=1&sn=60745b59e5b754382078c26cd216bf68&chksm=f47f39d5c308b0c398712898f982fa7347466616c260e0168e1febeb278e9d854781aa3577c0

# Agent与AIOS技术洞察15：拆开 Google ADK，里面是一个微型操作系统

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-05-06 19:52

![封面图](Agent与AIOS技术洞察15：拆开_Google_ADK，里面是一个微型操作系统_img_05.jpg)


> 🔬 Runner · Event Loop · Agent 树 · State 三级存储 · 工具系统，逐层拆到代码级

---

上一篇我聊了 Google Agent 的四层架构全景，很多人在后台问「ADK 内部到底怎么运行的」。

今天就彻底拆开来看。

坦率的讲，当我读完 ADK 的源码和设计文档后，第一反应是「这不就是一个微型操作系统吗」。

Runner 是调度器，Agent 是进程，Event 是中断信号，State 是内存，Tool 是系统调用，Session 是进程生命周期。

每一个 Agent 框架的设计者，最终都在重新发明操作系统。

---

## 🎯 核心模型，一张图说清楚

先上全景图，后面逐个拆。

![](Agent与AIOS技术洞察15：拆开_Google_ADK，里面是一个微型操作系统_img_01.png)

ADK 的运行时核心就五个东西

| 组件 | 职责 | OS 类比 |
| --- | --- | --- |
| **Runner** | 中心协调器，驱动整个事件循环 | 调度器 Scheduler |
| **Agent** | 执行单元，处理逻辑并产出 Event | 进程 Process |
| **Event** | 所有交互的统一载体 | 中断/消息 |
| **Session + State** | 运行时上下文和数据 | 进程地址空间 |
| **Services** | 状态持久化/记忆检索 | 文件系统 + 虚拟内存 |

这五个东西之间的交互方式，就是 ADK 的「内核」。

---

## 🔄 Event Loop，ADK 的心跳

Event Loop 是 ADK 最核心的运行机制。你理解了它，就理解了 ADK 的一切。

### 工作流程

```
    
    
    
  用户输入 → Runner 接收
         → Runner 调用 Agent.run_async()
         → Agent 执行逻辑... 
         → Agent yield Event（暂停）
         → Runner 接收 Event
         → Runner 通过 Services 提交状态变更
         → Runner 向上游 yield Event（给 UI）
         → Agent 恢复执行...
         → 循环直到 Agent 无更多 Event
```

![](Agent与AIOS技术洞察15：拆开_Google_ADK，里面是一个微型操作系统_img_02.png)

### 关键设计决策

**yield/pause/resume 语义**

Agent 代码执行到 `yield event` 的时候，会**立刻暂停**。不是异步那种「发完继续跑」，是真的停住。

直到 Runner 把这个 Event 处理完（状态写入 Session、Artifact 持久化），Agent 才恢复。

恢复之后，Agent 读到的 `session.state` 是**已经被 Runner 提交过的最新状态**。

> 💡 你想想看，这跟什么机制完全一样？**协程**。准确说是 Generator-based coroutine。Python 里是 `async for event in agent.run_async(ctx)`，Go 里是 `iter.Seq2[*Event, error]`，Java 里是 `Flowable<Event>`。

> **反直觉的点**，Agent 不是「发消息给 Runner」这种松耦合的通信方式。是「暂停自己，等 Runner 处理完再继续」这种**同步协作式调度**。跟 OS 里的协作式多任务（Cooperative Multitasking）一模一样，Agent 主动 yield 出 CPU 时间片。

### Runner 的职责拆解

Runner 在每次收到 Event 后做三件事

1. 1. **持久化**，通过 SessionService 把 Event 追加到 Session History，提交 state_delta
2. 2. **通知**，如果需要，调 MemoryService 更新长期记忆
3. 3. **转发**，yield event 给上游（UI/API/CLI）

```
    
    
    
  # Runner 核心循环（简化版）
async for event in agent.run_async(context):
    session_service.append_event(session, event)  # 提交
    yield event  # 转发给上游
    # Agent 在这之后才恢复
```

这个设计保证了**状态一致性**，Agent 永远不会读到「未提交」的状态。跟数据库的事务提交后读一个道理。

---

## 🌲 Agent 树，进程家族

ADK 的 Agent 不是扁平的，是**树形结构**。

### 三类 Agent

| 类型 | 核心引擎 | 适用场景 | OS 类比 |
| --- | --- | --- | --- |
| **LlmAgent** | LLM 推理 | 灵活决策、工具调用 | 用户态进程 |
| **Workflow Agent** | 确定性逻辑 | 串行/并行/循环编排 | Shell 脚本/init 进程 |
| **Custom Agent** | 自定义代码 | 特殊逻辑/集成 | 内核线程 |

### 父子关系

```
    
    
    
  coordinator = LlmAgent(
    name="Coordinator",
    sub_agents=[greeter, task_doer]  # 子 Agent 列表
)
# 框架自动设置 greeter.parent_agent = coordinator
```

**Single Parent Rule**，一个 Agent 实例只能有一个父节点。试图给它分配第二个父节点会直接报 ValueError。跟 UNIX 进程树一样，每个进程有且只有一个 parent PID。

### Agent 间交互的三种模式

**模式一，LLM 委派（Delegation）**

父 Agent 的 LLM 看完当前消息后，决定「这活应该交给子 Agent」，于是把控制权转移过去。子 Agent 处理完再把控制权还回来。

跟 OS 的 fork + exec 类似，但更像是函数调用（有返回）。

**模式二，Workflow 编排**

SequentialAgent、ParallelAgent、LoopAgent 三个编排器

| 编排器 | 行为 | OS 类比 |
| --- | --- | --- |
| **SequentialAgent** | 按顺序执行子 Agent | Shell 的 A && B && C |
| **ParallelAgent** | 并发执行所有子 Agent | Shell 的 A & B & C; wait |
| **LoopAgent** | 循环执行直到退出条件 | while 循环 |

ParallelAgent 有个有意思的细节，它给每个子 Agent 分配不同的 `branch` 路径（类似进程的 namespace），但所有子 Agent **共享同一份 session.state**。

> 💡 这意味着并行 Agent 之间可以通过 State 通信，但你得自己保证用不同的 key，否则会有竞态条件。跟多线程共享内存一模一样。Google 在文档里也建议「use distinct keys to avoid race conditions」。

**模式三，AgentTool（Agent 当工具）**

把一个 Agent 包装成 Tool，让另一个 Agent 当函数一样调用。

```
    
    
    
  researcher = LlmAgent(name="Researcher", ...)
writer = LlmAgent(
    name="Writer",
    tools=[AgentTool(agent=researcher)]  # Agent 当工具
)
# Writer 可以像调函数一样调 Researcher
```

这是最灵活的组合方式，允许无限套娃。

---

## 💾 State 三级存储体系

ADK 的状态管理分三层，像极了计算机的存储层次结构。

![](Agent与AIOS技术洞察15：拆开_Google_ADK，里面是一个微型操作系统_img_03.png)

| 层级 | ADK 概念 | 生命周期 | OS 类比 | 访问速度 |
| --- | --- | --- | --- | --- |
| L1 | **Session Events** | 单次对话 | CPU 寄存器/L1 Cache | 最快，内存直接读 |
| L2 | State (App/User/Session) | 跨对话 | RAM | 快，Key-Value 查找 |
| L3 | Memory (MemoryService) | 永久 | 磁盘/SSD | 慢，需要向量检索 |

### State 的三种作用域

```
    
    
    
  # Session 级，只在当前对话有效
state["session:cart_items"] = ["item1", "item2"]

# User 级，同一用户跨对话共享
state["user:language_preference"] = "zh-CN"

# App 级，所有用户共享
state["app:model_version"] = "v2.1"
```

> 💡 这个设计跟 Android 的 SharedPreferences 层级很像。Session 级 = Activity 级，User 级 = App Private，App 级 = Device-wide。

### State Delta 机制

Agent 不是直接修改 State，而是在 Event 里带一个 `state_delta`

```
    
    
    
  event = Event(
    author="agent_name",
    actions=EventActions(state_delta={"cart_items": ["item1"]}),
    content=Content(parts=[Part(text="Added to cart.")])
)
yield event  # Runner 收到后才真正写入 State
```

为什么要这么设计？因为 Runner 是唯一有权提交状态变更的角色。这就是**单写者模式**（Single Writer Principle），避免了并发写入导致的状态不一致。

跟数据库的 WAL（Write-Ahead Log）思路一样，先记录变更意图，再统一提交。

---

## 🔧 工具系统，Agent 的 Syscall Table

Tools 是 Agent 跟外部世界交互的唯一通道。

### 工具类型总览

| 工具类型 | 说明 | OS 类比 |
| --- | --- | --- |
| **FunctionTool** | 普通 Python/TS 函数包装 | 普通 syscall |
| **AgentTool** | 把 Agent 当工具调用 | fork + exec |
| **MCP Tool** | 接入 MCP 生态的标准化工具 | POSIX API |
| **Built-in Tool** | Google Search / Code Execution | 内核内置驱动 |
| **Long-running Tool** | 需要人工介入的异步工具 | 阻塞 I/O + 中断唤醒 |

### FunctionTool 的工作流

```
    
    
    
  @tool
def get_weather(city: str) -> str:
    """Get current weather for a city."""
    return requests.get(f"api.weather.com/{city}").json()

agent = LlmAgent(
    name="Assistant",
    tools=[get_weather]  # 注册工具
)
```

当 LLM 决定需要查天气时

1. 1. LLM 输出一个 **function_call** 请求（包含函数名 + 参数）
2. 2. Runner 拦截到这个 Event
3. 3. Runner 执行对应的 Python 函数
4. 4. 执行结果包装成新 Event 塞回 Agent 的输入
5. 5. Agent 看到结果，继续推理

整个过程 Agent 自己不知道函数是怎么跑的，它只看到「我请求了，结果回来了」。跟 syscall 完全一样，用户态发起中断，内核态执行，结果返回用户态。

### Long-running Tool

这个比较特别。有些工具需要人工审批（比如发邮件、转账），不能自动完成。

```
    
    
    
  @tool(is_long_running=True)
def send_email(to: str, subject: str, body: str):
    """Send email - requires human approval."""
    # 这里不会立即执行
    # 而是生成一个「待审批」的 Event
    pass
```

Agent yield 出这个 Event 后会进入**等待状态**。等人类审批通过后，Runner 才恢复 Agent 继续跑。

> **反直觉的点**，Long-running Tool 的设计暴露了一个关键假设。Agent 不是永远自主运行的，它的自主性是**有边界的**。这个边界由 Tool 的 `is_long_running` 标记来划定。越危险的操作，越需要人在回路里。

---

## 🏗️ Multi-Agent 编排实战

说了这么多抽象概念，来看一个完整的 Multi-Agent 系统长什么样。

### 场景，智能客服系统

```
    
    
    
  # 分类器 Agent
classifier = LlmAgent(
    name="Classifier",
    instruction="Classify user intent: billing/technical/general",
    output_key="intent"  # 把分类结果存到 State
)

# 账单 Agent
billing_agent = LlmAgent(
    name="BillingAgent",
    instruction="Handle billing inquiries. Use lookup_bill tool.",
    tools=[lookup_bill, refund_tool]
)

# 技术支持 Agent
tech_agent = LlmAgent(
    name="TechAgent",
    instruction="Handle technical issues. Use check_status tool.",
    tools=[check_system_status, restart_service]
)

# 路由 Agent（顶层协调器）
router = LlmAgent(
    name="Router",
    instruction="Route to the right specialist based on user intent.",
    sub_agents=[classifier, billing_agent, tech_agent]
)
```

运行时的事件流

```
    
    
    
  User: "我的账单好像多扣了钱"
  → Router 收到
  → Router LLM 决定委派给 Classifier
  → Classifier 输出 intent="billing"，存入 State
  → 控制权回到 Router
  → Router LLM 看到 State["intent"]="billing"
  → Router 委派给 BillingAgent
  → BillingAgent 调用 lookup_bill 工具
  → 工具返回账单详情
  → BillingAgent 生成回复
  → 控制权最终回到 Router
  → Router yield 最终回复给用户
```

整个过程，Runner 就像 Linux 的 init 进程，默默在后面管理着所有 Agent 的生命周期和状态提交。

---

## 🔑 架构师视角，ADK 的五个设计原则

拆完 ADK 内部机制，我总结出五个设计原则

**1. 协作式调度，不是抢占式**

Agent 主动 yield，Runner 不会打断正在运行的 Agent。好处是状态管理简单，坏处是一个 Agent 卡死会拖住整个系统。

**2. 单写者一致性**

只有 Runner 有权提交状态。Agent 只能通过 state_delta「建议」修改，最终由 Runner 统一执行。避免了多 Agent 并发写入的混乱。

**3. 事件溯源（Event Sourcing）**

所有状态变更都通过 Event 记录。Session History 就是一个完整的事件日志，可以 replay、审计、回滚。

**4. 渐进式绑定**

本地跑（InMemory）→ 接 Cloud 服务（Firestore SessionService）→ 全托管（Agent Engine）。每一步都是可选的。

**5. 组合优于继承**

Agent 通过 sub_agents 和 AgentTool 组合，不需要复杂的继承体系。三种 Workflow Agent + LlmAgent + AgentTool 的组合就能覆盖几乎所有场景。

---

## 📊 跟其他框架的对比

| 维度 | Google ADK | LangGraph | CrewAI | AutoGen |
| --- | --- | --- | --- | --- |
| **调度模型** | 协作式 yield | 图节点跳转 | 角色循环 | 消息传递 |
| **状态管理** | 三级 State + Event Delta | 图 State | 共享内存 | 消息历史 |
| **多 Agent** | 树形层级 + Workflow | DAG 图 | 角色编排 | 群聊/对话 |
| **工具系统** | 5 种类型 + MCP | Tools/Nodes | Tools | Functions |
| **编排方式** | Sequential/Parallel/Loop | 条件边/循环边 | 任务分配 | 对话驱动 |
| **部署** | 本地 → Cloud Run → Agent Engine | 本地/LangSmith | 本地 | 本地 |
| **OS 类比** | 协作式微内核 | 有向图状态机 | Actor 模型 | 消息队列 |

> 💡 ADK 最独特的地方不是单个功能多强，而是它背后有 Vertex AI Agent Platform 做全生命周期支撑。其他框架在本地跑都很好，但到了生产环境的治理、监控、安全这些「脏活」，Google 有完整的解答。

---

以上，既然看到这里了，说明你对 Agent 框架的内部运行机制是真感兴趣的。

ADK 的设计哲学其实很纯粹，就是「把 OS 里证明有效的设计模式，搬到 Agent 这个新抽象层上来」。Event Loop 对应中断处理循环，State Delta 对应 WAL，Agent 树对应进程树，Tool 对应 syscall。

底层逻辑没变，只是抽象层升了一级。

下一篇我会拆 A2A 和 MCP 这两个通信协议的设计细节，敬请期待。

![](Agent与AIOS技术洞察15：拆开_Google_ADK，里面是一个微型操作系统_img_04.png)