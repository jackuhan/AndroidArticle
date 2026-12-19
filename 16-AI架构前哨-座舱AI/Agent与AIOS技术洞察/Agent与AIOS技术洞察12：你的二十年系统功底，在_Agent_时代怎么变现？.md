原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247484420&idx=1&sn=26002471aeaec4198fa1d161bec037b6&chksm=f47f3806c308b1101a0781ddb02d42e5177df0e1f11de69152edc61b7333e4e7672d34483fcf

# Agent与AIOS技术洞察12：你的二十年系统功底，在 Agent 时代怎么变现？

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-05-04 09:00

![封面图](Agent与AIOS技术洞察12：你的二十年系统功底，在_Agent_时代怎么变现？_img_11.jpg)


故事是这样的。

> 🎯 这篇文章要回答一个问题：**做了多年 OS/系统开发的你，在 Agent 爆发的今天，手里的牌到底值多少钱？**

![](Agent与AIOS技术洞察12：你的二十年系统功底，在_Agent_时代怎么变现？_img_01.png)

五一假期跟一个做了二十年 Linux 内核开发的朋友吃饭，他刚入职一家 AI 公司，干了两周，跟我说了一句话，我到现在还在回味。

他说，「我看着 Claude Code 在我终端里自己敲命令、自己改代码、自己跑测试，整个过程行云流水。但我盯着它看了半小时，脑子里只有一个念头」

「进程在哪？调度器呢？内存管理在哪？这玩意到底跑在什么东西上面？」

我当时就笑了。因为一年前，我也问过一模一样的问题。

做系统架构的人有个职业病，看到任何运行中的东西，第一反应都是去拆它的运行时。CPU 上跑的是进程，进程被调度器管着，内存有 MMU 做翻译，系统调用是用户态到内核态的门。这套心智模型，我们用了十年，已经长在骨头里了。

然后突然有一天，有人告诉你，现在有一种新的「程序」，它没有二进制，没有 ELF header，没有确定的执行路径，甚至连下一步要做什么都不确定，要「想一想」才能决定。

**这就是 Agent。**

坦率的讲，「Agent」这个词在 2026 年已经被用烂了。每个 AI 公司都说自己在做 Agent，每个产品发布会都在喊 Agent，但你真的去问十个人「Agent 到底是什么」，能得到十一个不同的答案。

所以今天这篇文章，我想从我们 OS 开发者最熟悉的东西出发，借助进程、调度器、内存这些概念做一个「入门脚手架」，帮你快速建立对 Agent 运行时的直觉。但更重要的是，我想聊聊 OS 老兵在 Agent 时代的真实处境，你的哪些能力是硬通货，哪些思维惯性反而是包袱，以及怎么借力打力，把系统功底变成这个新时代的竞争壁垒。

我的目标是，一个做了十年 OS 开发的人看完这篇文章，不只是「哦，原来就是这么回事」，而是能清晰地看到自己的转型路径，知道下一步该学什么、该做什么。

我第一次看到 Agent 的时候，脑子里自动启动了「类比模式」，开始往 OS 概念上靠。Agent Loop 让我想到 event loop，Tool Call 让我想到 syscall，Context Window 让我想到 RAM。

这些类比帮我快速入了门，但我后来发现，**过度类比反而会误导你**。Agent 和 OS 不是同一层的东西。它们之间确实有结构上的相似性，但 Agent 的核心驱动力——概率性的 LLM 推理——是 OS 世界完全没有的。

所以我换一种方式来说。与其列一张对照表告诉你「A 等于 B」，不如直接带你走进 Agent 的每一个关键模块，用 OS 老兵能理解的语言讲清楚它是什么、为什么要这样设计、你的哪些直觉能用上、哪些地方需要「换挡」。

先用一张图让你对 Agent 的完整运行模式有个直觉。

![](Agent与AIOS技术洞察12：你的二十年系统功底，在_Agent_时代怎么变现？_img_02.png)

但光看图不过瘾。真正有手感的理解，必须钻到每个概念的代码层面去。

## 🔧 System Prompt — Agent 的 /etc/profile

先说 System Prompt，我管它叫「Agent 的 /etc/profile」。

这玩意的实现简单到你可能不信。在代码层面，System Prompt 就是一个字符串，被塞到了对话消息数组的第一条，role 设为 system。就这样。没了。

```
    
    
    
  messages = [
    {"role": "system", "content": "你是一个资深 Linux 内核开发者..."},
    {"role": "user",   "content": "帮我优化这个 eBPF 程序"},
]
response = llm.chat(messages)
```

看到没有？没有什么神秘的「人格注入」机制，没有什么「灵魂植入」黑科技。就是一个字符串，放在数组头部，和后面的用户消息一起送给 LLM。

但简单不代表不重要。恰恰相反，System Prompt 是 Agent 最关键的组件之一。

你想想 Linux 的 /etc/profile 和 .bashrc，它们也就是几行 export 语句，简单吧？但如果你把 PATH 搞错了，整个 shell 就废了。System Prompt 也是一样。它定义了 Agent 的能力边界、行为准则、输出格式、工具使用规则。

有意思的是，System Prompt 和 OS 的环境变量还有一个深层的相似之处，它们都是「静态配置影响动态行为」。环境变量在 fork 的时候被子进程继承，System Prompt 在每一轮对话中都被送给 LLM。它不参与执行，但影响一切执行结果。

实际的 Agent 产品里，System Prompt 已经膨胀到了恐怖的规模。Claude Code 的 System Prompt 大约有 **15000 个 token**，差不多相当于一本小册子。里面详细规定了，什么命令可以执行、什么文件不能碰、怎么处理 git 操作、遇到报错怎么办、什么时候该问用户什么时候该自己决定。

这就引出了一个 OS 老兵会很敏感的问题，System Prompt 本身就在消耗 context window 的容量。相当于你的 /etc/profile 在吃 RAM。一个 **15000 token** 的 System Prompt，在 **128K** 的 context window 里占了差不多 **12%**。这是一笔不小的「系统开销」。

而且 System Prompt 还有一个 OS 开发者立刻能理解的安全属性，它应该是「内核态」的。用户不应该能修改它，但在实践中，prompt injection 攻击就是在尝试「从用户态突破到内核态」，让 LLM 忽略 System Prompt 的指令。这个攻防战，和 OS 的特权级保护其实是同一个问题。

> 💡 System Prompt 不是「配置」，它是 Agent 的性格和能力边界。它运行在「内核态」，prompt injection 就是在做提权攻击。

> 🎯 **OS 老兵的优势**：你秒懂「静态配置影响动态行为」的模型，你理解特权级保护。**需要补的**：prompt engineering 是一门全新的手艺，它不是写配置文件，更像是用自然语言「编程」一个概率性系统。你需要学会用 A/B 测试的方式迭代 prompt，而不是用 diff 调试的方式。

## 🔄 Agent Loop — Agent 的 PID 1

回到 Agent 运行时最核心的东西，Agent Loop。

如果说 System Prompt 是 Agent 的 /etc/profile，那 Agent Loop 就是 Agent 的 PID 1，它是整个系统的心跳。

在代码层面，几乎所有的 Agent 都可以归结为同一个循环结构。我先给你看最精简的版本，然后我们一层一层加东西上去。

```
    
    
    
  # 最简 Agent Loop，大约 10 行代码
def agent_loop(system_prompt, user_request):
    messages = [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": user_request},
    ]
    
    while True:
        response = llm.chat(messages)
        
        if response.has_tool_calls():
            # Agent 想执行一个工具
            for tool_call in response.tool_calls:
                result = execute_tool(tool_call)
                messages.append({"role": "tool", "content": result})
        else:
            # Agent 认为任务完成了，输出最终答案
            return response.content
```

就这个。这就是 Agent 的全部运行时核心。

一个 while True 循环，每一轮做三件事，把当前所有消息送给 LLM，LLM 返回结果，如果结果里包含工具调用就执行工具并把结果加到消息列表里，如果没有工具调用就认为任务完成。

但实际的生产级 Agent Loop 比这复杂得多。我去读了 Claude Code 和 Codex 的源码（它们都开源了），真正的 Agent Loop 要处理一大堆你在写内核代码时很熟悉的脏活。

比如错误重试。LLM API 可能返回 429（限流）或 500（服务端错误），你需要指数退避重试。这就像驱动程序和硬件通信时的重试逻辑，第一次等 100ms，第二次 200ms，第三次 400ms，最多试 5 次。

比如 token 预算管理。每次调用 LLM API 都在烧钱，一次复杂任务可能消耗几百万 token，折合几十美元。所以真实的 Agent Loop 里有 token 计数器和预算上限。超出预算就强制终止，跟 OS 的 ulimit 是一回事。

比如超时控制。一个工具调用如果卡住了（比如 cargo build 跑了十分钟没返回），Agent 需要决定是继续等还是杀掉子进程。Claude Code 给每个工具调用设了 **120 秒**的默认超时。超时后 **SIGTERM**，等 **5 秒**不退出就 **SIGKILL**。是不是很熟悉？这就是 init 进程清理僵尸进程的标准流程。

比如并行工具调用。有时候 LLM 一次返回多个 tool_calls，比如同时读取三个文件。聪明的运行时会并行执行这些调用，然后把结果一起返回。这就是 select/epoll 的非阻塞 IO 思路。

还有上下文压缩的触发逻辑。当 messages 数组接近 context window 上限的 **80%** 时，Agent 运行时会触发一次压缩。这个 80% 的阈值跟 Linux 的内存水线（watermark）异曲同工，**low watermark** 触发后台回收，**min watermark** 触发同步回收。

所以你看，一个看起来只有 10 行的 Agent Loop，在生产环境里膨胀成了几千行。这跟我们做 OS 的经验完全吻合，核心逻辑永远很简单，复杂的是错误处理、资源管理和边界情况。

是不是感觉有点像 OS 里的事件循环？

```
    
    
    
  // Linux 内核简化的事件循环
while (1) {
    event = wait_for_event();    // 等待事件
    handler = lookup_handler(event); // 查找处理函数
    handler(event);              // 执行处理
    schedule();                  // 让出 CPU 给调度器
}
```

结构几乎一模一样。区别在于，OS 的事件循环靠中断驱动，而 Agent Loop 靠 LLM 驱动。OS 的 handler 是确定性的函数指针，而 Agent 的 handler 是 LLM 的「想法」，每次可能不一样。

这就是 Agent 和传统软件最根本的区别。传统软件是「查表执行」，给定输入，执行路径是确定的。Agent 是「推理执行」，给定输入，LLM 要「想一想」才知道下一步做什么。

![](Agent与AIOS技术洞察12：你的二十年系统功底，在_Agent_时代怎么变现？_img_03.png)

> 🎯 **OS 老兵的优势**：event loop、状态机、错误重试、超时控制，这些你闭着眼睛都能写。**需要改变的思维**：OS 的 event loop 追求的是「每一轮都快、都确定」。Agent Loop 恰恰相反，每一轮可能跑 **5-30 秒**（等 LLM API 返回），而且同样的输入下一次可能走完全不同的路。你必须接受「非确定性执行」这个现实，并围绕它设计系统。

这个「想一想」的过程，就是所谓的 Reasoning。

## 🧠 ReAct / CoT / ToT — 不同的「调度策略」

顺着 Agent Loop，我们来聊聊 ReAct、CoT、ToT 这几个经常被提起但很少被讲清楚的概念。

用 OS 的类比来说，这几个东西对应的是不同的「调度策略」。

**ReAct，Reason + Act**

这个最好理解，因为它就是我们上面写的那个 Agent Loop 的学术名字。2022 年 Yao 等人发表了那篇著名的论文，核心思想就是让 LLM 在推理（Reason）和行动（Act）之间交替进行。

```
    
    
    
  Thought: 我需要先查看这个文件的内容
Action: read_file("src/main.rs")
Observation: [文件内容]
Thought: 看到第 42 行有一个 unwrap()，这在生产环境很危险
Action: edit_file("src/main.rs", line=42, new_content="...")
Observation: 文件已修改
Thought: 修改完了，需要跑一下测试确认没有 break
Action: run_command("cargo test")
Observation: All tests passed
Thought: 任务完成
Answer: 我已经将第42行的 unwrap() 替换为 proper error handling...
```

你看这个流程，Thought → Action → Observation → Thought → Action → Observation，不断循环直到 Thought 判断任务完成。

用 OS 的角度看，这就是协作式多任务（Cooperative Multitasking）。Agent 主动让出控制权去执行工具，拿到结果后再继续推理。每一轮 Thought 就是一次调度决策，「基于当前状态，我下一步应该做什么？」

**CoT，Chain of Thought**

CoT 的本质更简单。它不是一个循环结构，而是一种推理方式。让 LLM 在给出答案之前，先把推理过程写出来。

```
    
    
    
  问题: 一个 Linux 系统有 4GB RAM，内核占 800MB，
      运行了 3 个进程分别占 500MB、700MB、1.2GB，还能再启动多大的进程？

CoT 推理:
总内存 = 4096MB
内核占用 = 800MB
可用 = 4096 - 800 = 3296MB
已占用 = 500 + 700 + 1200 = 2400MB
剩余 = 3296 - 2400 = 896MB
所以最多能启动一个占用不超过 896MB 的进程。
```

看出来了吗？CoT 不是一种 Agent 架构，而是 LLM 思考问题的方式。它对应到 OS 里，更像是 CPU 的流水线执行，把一个复杂计算分解成多个阶段，每个阶段的输出是下个阶段的输入。

在 2025 年，Claude 和 GPT 都引入了一个叫 Extended Thinking 的功能，允许 LLM 在回答之前进行长时间的内部推理。这个推理过程对用户不可见（类比内核态计算），但会消耗额外的 token（类比 CPU 时间）。一个复杂问题可能消耗几万个 thinking token，相当于 LLM 在内核态做了一次大计算，然后才把结果返回给用户态。

**ToT，Tree of Thoughts**

ToT 是 2023 年 Yao 等人提出的另一个框架，它把线性的 CoT 变成了树状搜索。

比如一个数据库查询优化的场景，ToT 会同时展开三条思路——加索引、改写 SQL、加缓存——每条路再生出若干细分方案，逐个评估（查询快了 **10x** ✓ 或 差别不大 ✗），最终挑出最优组合。

用 OS 的角度看，ToT 就是多线程 BFS/DFS 搜索。每个思路分叉就是一个线程，每个线程独立探索，然后有一个评估机制来剪枝。这和 OS 里的工作窃取调度器（work-stealing scheduler）的思想如出一辙。

![](Agent与AIOS技术洞察12：你的二十年系统功底，在_Agent_时代怎么变现？_img_04.png)

我给个更直观的对比，

| 策略 | OS 类比 | 特点 |
| --- | --- | --- |
| ReAct | 协作式多任务 | Think-Act 交替，主动让出控制权 |
| CoT | CPU 流水线 | 顺序分解，每步输出是下步输入 |
| Extended Thinking | 内核态长计算 | 不可见的深度推理，消耗大量计算资源 |
| ToT | 多线程 BFS | 并行探索多条路径，评估后剪枝 |
| Reflexion | 异常处理 + 重试 | 失败后反思原因，调整策略重新执行 |

说到 Reflexion，这个值得多聊几句，因为它对应的 OS 概念特别精妙。

2023 年 Shinn 等人提出的 Reflexion 框架，核心思想是让 Agent 在失败后「反思」自己为什么失败，然后带着这个反思重新尝试。

```
    
    
    
  第一次尝试: 直接修改代码 → 测试失败
反思: 我忽略了边界条件，当输入为空列表时 index 0 会越界
第二次尝试: 加上空列表检查 → 测试通过
```

这在 OS 里对应什么？异常处理 + 重试 + 学习。

Linux 内核里有一个很经典的模式叫 fault handler。当 CPU 触发 page fault 时，内核不是直接 panic，而是分析 fault 的原因（是非法地址？是 copy-on-write？是 demand paging？），然后根据原因做不同的处理。处理完之后，重新执行触发 fault 的那条指令。

Reflexion 的结构和这个异常处理模式高度同构。Agent 执行失败 → 分析失败原因 → 生成修正策略 → 重新执行。唯一的区别是，OS 的 fault handler 是确定性的（同一种 fault 永远触发同一种 handler），而 Agent 的反思是概率性的（同一种错误可能产生不同的反思）。

我在实际使用 Claude Code 的时候，经常看到这种 Reflexion 行为。Agent 写了一段代码，跑测试，测试挂了，它看了错误信息，说「啊，我漏了一个边界条件」，然后改了重新跑。这个过程有时候能迭代三四轮。就像我们 debug 的时候，compile → run → crash → read log → fix → compile → run → pass。

而且有意思的是，Reflexion 的反思信息可以被持久化。这就像 OS 的 core dump，失败现场被保存下来，下次遇到类似问题可以参考。

## 💾 Context Window — Agent 的 RAM（这段最重要，认真看）

接下来聊 Context Window，这是让我觉得和 OS 最像的一个概念。

Context Window 就是 Agent 的 RAM。

我不是在做比喻，我是说它们在运行时的行为方式惊人地相似。

RAM 的特征是什么？容量有限，速度很快，掉电丢失，所有计算都必须在里面进行。

Context Window 也是一样。容量有限（**128K / 200K / 1M** tokens），读写极快（就是数组操作），会话结束就清空，LLM 的所有推理都只能基于 context window 里的内容。LLM 不在 context 里的东西，对它来说就是不存在的。就像 CPU 访问不了没有加载到 RAM 里的数据一样。

具体到代码，context window 就是那个 messages 数组。

```
    
    
    
  messages = [
    {"role": "system", "content": "...15000 tokens..."},  # 系统开销
    {"role": "user", "content": "..."},                    # 用户请求
    {"role": "assistant", "content": "...", "tool_calls": [...]},
    {"role": "tool", "content": "...3000 tokens..."},      # 工具返回
    {"role": "assistant", "content": "..."},
    {"role": "user", "content": "..."},
    # ... 越来越长，每一轮对话都在追加
]
```

每一轮对话，这个数组都在增长。System Prompt 占了 15000 token（类似内核保留内存），每次工具调用的返回结果可能几百到几千 token，LLM 自己的回复也要占空间。

然后你就会遇到一个 OS 老兵非常熟悉的问题。

OOM。

不是 Linux 的 OOM Killer，但效果一模一样。当 messages 数组的总 token 数超过了 context window 的上限，系统就得做选择了。丢弃一些消息？压缩一些内容？还是直接报错？

实际的 Agent 产品用了好几种策略来应对 context overflow，每一种都能在 OS 的内存管理里找到对应物。

**滑动窗口（Sliding Window）** 对应的是 OS 的 FIFO 页面替换。保留最近的 N 轮对话，丢弃最早的。简单粗暴，但可能丢失关键上下文。

```
    
    
    
  if total_tokens(messages) > MAX_CONTEXT:
    # 保留 system prompt + 最近的消息
    messages = [messages[0]] + messages[-N:]
```

**摘要压缩（Summarization）** 对应的是 OS 的内存压缩（zram）。把早期的对话压缩成一段摘要，占更少的 token 但保留关键信息。

```
    
    
    
  if total_tokens(messages) > MAX_CONTEXT:
    old_messages = messages[1:-N]
    summary = llm.summarize(old_messages)
    messages = [messages[0], 
                {"role": "system", "content": f"之前的对话摘要: {summary}"}] \
               + messages[-N:]
```

**工具输出过滤** 是另一个常见策略。它不压缩对话本身，而是压缩工具调用返回的数据。比如 git status 输出 15 行，过滤后只保留 1 行关键变更信息。这个思路和 OS 里的 DMA 过滤异曲同工——在数据从外设搬到内存的过程中就做预处理，减少内存占用。

**Context Compaction** 是 Claude 在 2025 年推出的一个机制。当 context 接近上限时，Claude 会自动把整个对话历史压缩成一个更紧凑的表示。这个操作对用户透明，但它实际上在做一次「页面回收 + 内存整理」。

MemGPT 那篇论文就是围绕这个问题做的。它的核心思想是，既然 context window 就是 RAM，那我们就显式地实现一套虚拟内存系统。给 LLM 提供 page_in 和 page_out 操作，让 LLM 自己决定什么信息需要从「磁盘」加载到「内存」，什么信息可以换出去。

```
    
    
    
  # MemGPT 的核心抽象
class VirtualContextManager:
    def __init__(self):
        self.main_context = []      # "RAM" - 有限
        self.archival_storage = []  # "磁盘" - 无限
        self.recall_storage = []   # "Swap" - 中间层
    
    def page_in(self, query):
        # 从 archival storage 检索相关信息到 main context
        relevant = self.archival_storage.search(query)
        self.main_context.append(relevant)
    
    def page_out(self, data):
        # 从 main context 移到 archival storage
        self.main_context.remove(data)
        self.archival_storage.add(data)
```

你品品这个代码。page_in，page_out，main memory，archival storage。这不就是我们写了几十年的虚拟内存管理器吗？只不过页面大小从 4KB 变成了「一段对话」，页面替换算法从 LRU/Clock 变成了「语义相关性」。

> 💡 MemGPT 的核心思路，把 OS 的虚拟内存管理器搬到了 LLM 上。页面大小从 4KB 变成「一段对话」，替换算法从 LRU 变成「语义相关性」。

![](Agent与AIOS技术洞察12：你的二十年系统功底，在_Agent_时代怎么变现？_img_05.png)

> 🎯 **OS 老兵的优势**：内存层级、缓存策略、换入换出，你的直觉 100% 适用。这是 OS 背景在 Agent 领域**最硬的通货**。**需要补的**：embedding、向量检索、语义相似度这些概念，它们是 Agent 记忆系统的「磁盘驱动程序」，你不需要精通 ML 理论，但需要理解 embedding 是什么、检索怎么调优。花两个周末学 RAG 管线，回报巨大。

## 🗄️ Memory — Agent 的记忆系统

顺着内存管理自然就到了 Memory，Agent 的记忆系统。

我之前跟那个 OS 老兵朋友聊的时候，他问了一个特别好的问题，「Agent 的记忆，是实现在应用层还是系统层？」

答案是，两个层都有，而且分工很清楚。

**短期记忆 = Context Window = RAM**

这个上面已经说了。当前对话的所有信息都在这里，读写极快，但容量有限，会话结束就没了。

**工作记忆 = Scratchpad / Extended Thinking = 寄存器 + L1 Cache**

这是 LLM 在推理过程中产生的中间状态。Claude 的 Extended Thinking 就是典型的工作记忆，推理过程中的中间步骤对用户不可见，但在内部被用来辅助最终决策。就像 CPU 的寄存器和 L1 Cache，速度最快，容量最小，而且是 per-core 的（不能被其他 Agent 访问）。

**长期记忆 = 文件 + 向量数据库 = 磁盘**

这是跨 Session 持久化的信息。不同的 Agent 实现方式差异很大。

Claude Code 用了一个极其简单但有效的方案，一个叫 CLAUDE.md 的 Markdown 文件。Agent 在工作过程中学到的经验、用户的偏好、项目的约定，都写到这个文件里。下次启动时，这个文件被加载到 System Prompt 里。

```
    
    
    
  # CLAUDE.md 示例
## 用户偏好
- 代码风格: Google Style，4空格缩进
- commit message 用中文
- 测试框架: pytest

## 项目约定  
- 数据库迁移用 Alembic
- API 返回格式统一用 {code, data, message}
- 错误日志必须包含 trace_id
```

这就是最朴素的文件系统持久化。读的时候 read，写的时候 append，没有什么花哨的数据结构。

但有些场景需要更强大的长期记忆。比如一个客服 Agent 需要记住过去一年所有客户的交互历史，一个编码 Agent 需要理解一个百万行代码库的全貌。这时候就需要向量数据库了。

向量数据库对 OS 老兵来说也不难理解。它其实就是一个带了特殊索引的 key-value store。key 是一段文本的 embedding 向量（一个 1536 维的浮点数组），value 是原始文本。查询的时候不是精确匹配，而是余弦相似度搜索。

```
    
    
    
  # 长期记忆的写入
embedding = model.encode("用户喜欢 Rust 不喜欢 Go")
vector_db.insert(embedding, "用户喜欢 Rust 不喜欢 Go")

# 长期记忆的读取（检索增强生成, RAG）
query = model.encode("这个项目应该用什么语言？")
results = vector_db.search(query, top_k=5)
# 把检索结果注入到 context 里
messages.append({"role": "system", "content": f"相关记忆: {results}"})
```

如果你把这个过程和 OS 的 page fault 处理放在一起看就会发现惊人的结构相似性，Agent 在推理时发现当前 context 里没有所需信息 → 触发「缺页」→ 去向量数据库里搜索相关内容 → 把搜到的内容「换入」context → 继续推理。

整个过程就是一个软件实现的 demand paging。

**跨 Session 记忆 = 持久化存储 + 启动恢复 = 文件系统 + init 脚本**

最复杂的记忆形态是跨 Session 的记忆。这不仅仅是存下来的问题，还有启动时怎么加载、怎么决定加载哪些、过期了怎么淘汰。

Claude Code 的做法是每次启动时读取 CLAUDE.md 和项目结构，Cursor 通过 .cursorrules 文件，Codex 通过 AGENTS.md 和 codex.yaml。它们的共同点是，用文件系统做持久化，用 System Prompt 注入做加载。

这和 Linux 的启动过程何其相似。/etc/profile 加载全局配置，.bashrc 加载用户配置，.env 加载项目配置。都是「从磁盘加载状态到内存」的过程。

我最近在用 Claude Code 做一个 Rust 项目的时候，体验到了一个很有意思的记忆进化过程。第一天，CLAUDE.md 是空的，Agent 对项目一无所知，做什么都要我确认。第二天，CLAUDE.md 里已经有了项目结构、依赖关系、我的代码风格偏好。到第三天，Agent 已经知道我习惯用 thiserror 做错误处理、知道 CI 管线里 clippy 的严格模式、知道我不喜欢 unwrap()。

这个过程，就像一个新员工的入职适应期。第一天什么都不懂，一周后已经熟悉了团队的所有工具和流程。区别是，人类新员工的记忆存在大脑的突触连接里，Agent 新员工的记忆存在一个 Markdown 文件里。

坦率的讲，这种记忆机制还非常原始。CLAUDE.md 是纯手动管理的，Agent 不会自动清理过时的记忆，也不会优先级排序。想象一下如果 Linux 的文件系统没有 inode 时间戳，没有 du 命令，没有垃圾回收，你就知道现在 Agent 记忆系统有多粗糙了。

但就是这么粗糙的东西，已经让使用体验有了质的飞跃。说明记忆对 Agent 有多重要，也说明这块的改进空间有多大。

## 🔌 Tool Call — Agent 的系统调用

说到工具调用，这是 Agent 和传统 Chatbot 最本质的区别。

一个只能聊天的 LLM 是用户态的纯计算进程。它能思考、能推理、能生成文本，但它改不了世界上的任何东西。它读不了文件、执行不了命令、访问不了网络、操作不了数据库。

Tool Call 赋予了 LLM「影响外部世界」的能力。

在代码层面，Tool Call 的实现分三部分。

第一部分是工具注册，相当于定义系统调用表。

```
    
    
    
  tools = [
    {
        "name": "read_file",
        "description": "读取指定路径的文件内容",
        "parameters": {
            "type": "object",
            "properties": {
                "path": {"type": "string", "description": "文件路径"}
            },
            "required": ["path"]
        }
    },
    {
        "name": "run_command",
        "description": "在 shell 中执行命令",
        "parameters": {
            "type": "object",
            "properties": {
                "command": {"type": "string"}
            }
        }
    },
    # ... 更多工具
]
```

看这个结构，name + parameters。这不就是 syscall 表吗？Linux 的 sys_call_table 里每一项也是一个函数名 + 参数定义。

第二部分是工具调用，LLM 返回的 response 里包含一个 tool_calls 字段。

```
    
    
    
  {
    "role": "assistant",
    "content": null,
    "tool_calls": [{
        "id": "call_abc123",
        "function": {
            "name": "run_command",
            "arguments": "{\"command\": \"cargo test\"}"
        }
    }]
}
```

注意 content 是 null。这很重要。LLM 在决定调用工具的时候，它不说话，它直接「行动」。这就像进程执行系统调用时陷入内核态，用户态的代码暂停，等系统调用返回后再继续。

第三部分是工具执行和结果返回。

```
    
    
    
  def execute_tool(tool_call):
    name = tool_call.function.name
    args = json.loads(tool_call.function.arguments)
    
    if name == "run_command":
        result = subprocess.run(args["command"], capture_output=True)
        return result.stdout
    elif name == "read_file":
        return open(args["path"]).read()
    # ...
```

工具的执行是在 Agent 运行时的「内核态」完成的。LLM 不直接执行命令，它发出一个请求，运行时负责实际执行并把结果送回。

这里有一个 OS 老兵会立刻注意到的安全问题，如果 LLM 可以执行任意 shell 命令，它等于拥有了和运行 Agent 的用户同等的权限。这就像一个用户态程序通过系统调用获得了内核权限。

不同的 Agent 产品对这个问题的处理方式差异极大。

Claude Code 用了应用层的 Hook 机制。它定义了 26 种事件钩子，允许你在工具执行前后插入检查逻辑。比如你可以配置「执行 rm 命令前必须弹窗确认」。这就像 Linux 的 LSM（Linux Security Module），在 syscall 路径上插入策略检查点。

Codex 用了更激进的方案，直接上内核级沙箱。在 macOS 上用 Seatbelt，在 Linux 上用 Landlock + seccomp。Agent 运行在一个受限的容器里，即使 LLM 想执行恶意命令，内核也会拒绝。这就是 OS 级别的强制访问控制（MAC），和 SELinux 的思路一模一样。

MCP（Model Context Protocol）则试图解决另一个问题，工具接口的标准化。如果每个 Agent 都自己定义工具格式，就像每个操作系统都自己定义一套系统调用表，那工具的作者就疯了。MCP 就是 Agent 世界的 POSIX，一套统一的工具描述和调用协议。

MCP 的结构也很清晰。Agent 通过 MCP Client 跟 MCP Server 通信，MCP Server 再去调用外部服务。JSON-RPC 走 stdio 或 HTTP。看到 stdio 这个词，OS 老兵应该会心一笑，又是管道，又是标准输入输出。Unix 哲学，50 年了还是这一套。

我自己搭过一些 MCP Server，体验下来有个很深的感受。MCP 的设计哲学和 Unix 的管道哲学惊人地一致，每个 MCP Server 做一件事，做好一件事，通过标准接口串联起来。

一个文件系统 MCP Server 负责读写文件，一个 Git MCP Server 负责版本控制，一个数据库 MCP Server 负责 SQL 查询。Agent 通过 MCP Client 统一调用它们，就像 Shell 通过管道串联 grep、sed、awk 一样。

Unix 管道的写法是 `cat access.log | grep 404 | awk '{print $7}' | sort | uniq -c | sort -rn`，每一步都是确定性的程序。而 Agent 的等效调用链是，用 fs-mcp 读取日志，后面的过滤、提取、统计排序可以由 LLM 在内部一步完成，不需要每一步都调用外部工具。

LLM 就像一个超级 Shell，它既能调用外部命令，也能自己做数据处理。

而 A2A（Agent-to-Agent）协议则更进一步，它解决的是 Agent 之间的通信问题。如果说 MCP 是 Agent 的 syscall 接口，那 A2A 就是 Agent 的 IPC 机制。

A2A 协议让不同厂商、不同框架构建的 Agent 能互相发现、互相通信、互相委托任务。这和 D-Bus 在 Linux 桌面里的角色一模一样，一个标准化的消息总线，让不同的进程能互相对话。

```
    
    
    
  # D-Bus: 一个进程通知另一个进程
dbus-send --session --type=method_call \
  --dest=org.freedesktop.Notifications \
  /org/freedesktop/Notifications \
  org.freedesktop.Notifications.Notify ...

# A2A: 一个 Agent 委托另一个 Agent
POST /a2a/tasks
{
  "agent": "code-review-agent",
  "task": "Review this PR for security issues",
  "context": { ... }
}
```

同样的模式，发现服务（D-Bus 的 well-known names = A2A 的 Agent Cards），发送请求（method call = task delegation），接收结果（signal/reply = task result）。

![](Agent与AIOS技术洞察12：你的二十年系统功底，在_Agent_时代怎么变现？_img_06.png)

## ⏱️ Session 和多 Agent 协调

Session 的概念对 OS 开发者来说更直观。

一个 Agent Session 就是一个进程的生命周期。

创建（fork/exec）→ 运行（Agent Loop 循环）→ 暂停（checkpoint / 用户中断）→ 恢复（加载 checkpoint 继续）→ 终止（任务完成或 context overflow）

```
    
    
    
  class AgentSession:
    def __init__(self):
        self.id = uuid4()
        self.messages = []
        self.state = "created"  # created → running → paused → done
        self.created_at = now()
    
    def run(self):
        self.state = "running"
        while self.state == "running":
            response = llm.chat(self.messages)
            # ... agent loop
    
    def pause(self):
        self.state = "paused"
        self.save_checkpoint()
    
    def resume(self):
        self.load_checkpoint()
        self.state = "running"
        self.run()
    
    def save_checkpoint(self):
        # 把 messages、state 序列化到磁盘
        json.dump({"messages": self.messages, "state": self.state}, 
                  open(f"checkpoints/{self.id}.json", "w"))
```

checkpoint 机制在 Agent 里特别重要，因为一个复杂任务可能需要执行几十轮甚至上百轮 Agent Loop，如果中间网络断了或者用户要离开，丢失所有进度是不可接受的。这和 OS 里的进程检查点（如 CRIU）解决的是同一个问题。

Multi-Agent 也可以用进程组来理解。一个主 Agent 可以 fork 出多个子 Agent，每个负责不同的子任务。Claude Code 里的「子 Agent」就是这样工作的，主 Agent 把一个大任务分解成几个小任务，每个用一个独立的 Agent Loop 来处理，用更便宜更快的模型（Haiku），然后把结果汇总回主 Agent。

```
    
    
    
  # Multi-Agent 简化示意
def main_agent(task):
    subtasks = llm.decompose(task)
    
    results = []
    for subtask in subtasks:
        # fork 子 Agent
        sub_agent = AgentSession(model="haiku", system_prompt="...")
        result = sub_agent.run(subtask)
        results.append(result)
    
    # 汇总
    final = llm.synthesize(results)
    return final
```

这就是 fork + wait + 汇总的模式。OS 里的 MapReduce，Hadoop，Spark，归根到底都是这个范式。

## 🔗 Agent 依赖 OS 的什么？

到了一个 OS 老兵最关心的问题，Agent 到底依赖操作系统的什么？

答案是，几乎所有东西。

Agent 不是一个独立的运行时，它是寄生在传统 OS 之上的一层新抽象。

**文件系统**。Agent 需要读写代码文件、配置文件、日志文件。它的 read_file、write_file 工具最终都会变成 open / read / write 系统调用。

**进程管理**。Agent 执行 shell 命令时，运行时需要 fork + exec 一个子进程，设置 stdin/stdout 管道，用 waitpid 等待结果。如果命令超时还需要发 SIGKILL。

**网络栈**。Agent Loop 的核心是 LLM API 调用，走 HTTPS。每一轮 think 都是一个 HTTP POST 请求到 Anthropic / OpenAI 的服务器。如果你 tcpdump 一下 Agent 运行时的网络流量，你会看到大量的 HTTPS 长连接，因为 LLM 的响应是流式（streaming）的，用的是 Server-Sent Events。

**Shell**。这是 Agent 最核心的「外设接口」。Agent 通过 shell 执行 git、npm、cargo、docker 等命令，然后解析输出来理解执行结果。shell 之于 Agent，就像串口之于嵌入式系统，是与物理世界交互的桥梁。

**沙箱机制**。Seatbelt（macOS）、Landlock/seccomp（Linux）、namespace/cgroup（容器）。这些 OS 级安全机制是保证 Agent 不会失控的最后防线。

Agent 运行时本身通常用 TypeScript（Claude Code、Copilot CLI 的扩展部分）或 Rust（Codex CLI）编写，跑在 Node.js 或原生二进制上。然后通过 HTTP 调用 LLM API，通过 subprocess 调用系统命令。

如果你要画一张完整的依赖栈，Agent 的位置是这样的。

![](Agent与AIOS技术洞察12：你的二十年系统功底，在_Agent_时代怎么变现？_img_07.png)

Agent 不替代 OS。它是 OS 之上的一层新的抽象。就像 Docker 不替代 Linux 一样，Agent 不替代进程模型，它在进程模型之上构建了一个新的计算范式。

> 💡 Agent 不替代 OS。它是 OS 之上的一层新的抽象，就像 Docker 不替代 Linux。

> 🔥 市场已经意识到了，Agent 的下半场，不是 ML 的比拼，是**系统工程的比拼**。

## ⚔️ 百花齐放 — 我用过的六个 Agent，说说真实体感

搞清楚了 Agent 的内部机制，我们来看看当前百花齐放的 Agent 工具。2026 年 5 月，市面上至少有十几个成熟的编码 Agent。但如果你用 OS 的眼光去看它们，会发现它们的差异主要集中在三个维度上。

**维度一，审批粒度。** Agent 在多大程度上需要人类许可？

Claude Code 是「多步审批制」。默认情况下，Agent 每次要执行一个文件修改或 shell 命令，都会停下来问你「可以吗？」。你可以通过配置放宽权限，但出厂设置是保守的。这就像 Android 的运行时权限，每个敏感操作都弹窗。

Codex 是「自治委派」。你给它一个任务，它在沙箱里完全自主地执行，做完了给你看结果。过程中不会问你。这就像批处理作业（batch job），提交了就等结果。

Copilot CLI 和 Cursor 介于两者之间。Copilot CLI 在终端里交互式运行，你可以随时介入，它也会在关键决策点暂停。Cursor 嵌在 IDE 里，通过 diff view 让你审批每一次修改。

Aider 和 OpenCode 更偏向轻量级，通常是一个问题一轮回答，不做长时间的自治循环。

**维度二，沙箱深度。** Agent 的权限被限制在什么级别？

这里差异非常大。

Codex 用的是内核级沙箱，Seatbelt 和 seccomp，Agent 的进程在 OS 层面就被限制了。即使 LLM 想执行 rm -rf /，内核会直接拒绝。这是最强的隔离。

Claude Code 用的是应用层沙箱，通过事件钩子在 Agent 运行时层面做拦截。Agent 的进程本身没有被 OS 限制，但运行时会检查每个操作。这更灵活但安全边界更弱。

Cursor 依赖 IDE 的编辑模型，Agent 只能通过 IDE 的 API 来修改文件，不能直接访问文件系统。这是一种应用层的权限模型。

Aider 和 OpenCode 基本没有沙箱。它们信任用户会在安全的环境中使用。

| Agent | 沙箱层级 | OS 类比 |
| --- | --- | --- |
| Codex | 内核级 (Seatbelt/seccomp) | SELinux / AppArmor |
| Claude Code | 应用层 Hook | LSM 钩子 |
| Cursor | IDE API 限制 | 用户态 capability |
| Aider/OpenCode | 无 | root 无限制 |

**维度三，记忆持久度。** 跨 Session 能记住多少？

Claude Code 通过 CLAUDE.md 实现了显式的跨 Session 记忆。你在这个项目里的偏好、约定、踩过的坑，都会被记录下来。下次打开同一个项目，Agent「记得」你。

Codex 基本每次都是一个全新的 Session。它会读取仓库里的 AGENTS.md 和 codex.yaml 作为初始上下文，但不会自动积累经验。

Cursor 通过 .cursorrules 文件和 IDE 的上下文索引提供一定程度的记忆。

反正我觉得，记忆是当前所有 Agent 最薄弱的环节。和 OS 成熟的文件系统 + 虚拟内存体系比起来，Agent 的记忆系统还处于非常原始的阶段。

还有一个经常被混淆的概念需要澄清一下，「Agent」和「Copilot」和「Assistant」到底有什么区别？

从运行时的角度看。

**Assistant**，就是一个单轮或少轮的 LLM 调用，没有工具，没有循环，你问它答。ChatGPT 的基础模式就是 Assistant。在 OS 的类比里，它更像一个纯函数调用，输入进去，输出出来，没有副作用。

**Copilot**，有了工具能力，但通常是嵌入在宿主应用里的。GitHub Copilot 嵌在 IDE 里做代码补全，它不能独立运行，不能自主决策，永远是「辅助」角色。在 OS 的类比里，它更像一个库（library），被宿主进程调用，不能独立存在。

**Agent**，有完整的 Agent Loop，能自主规划和执行多步骤任务，有工具调用能力，可以持续运行直到任务完成。在 OS 的类比里，它是一个真正的进程，有自己的生命周期、自己的资源、自己的调度。

简单来说，**Assistant** 就是一个纯函数调用（无循环、无工具）；**Copilot** 有了工具但嵌在宿主应用里（有工具、无自主循环）；**Agent** 有完整的自主循环（有循环、有工具、有自主性）。

当然，2026 年这三个词的边界已经越来越模糊了。Claude Code 既是 Agent 也能当 Copilot 用。Copilot CLI 名字叫 Copilot 但已经有完整的 Agent Loop 了。市场营销把这些词搅成了一锅粥，但如果你从运行时机制来看，区别还是清晰的。

我自己六个工具都用过，说说真实感受。

Claude Code 是我目前的主力。它的 Agent Loop 最完整，Extended Thinking 让它在复杂任务上表现极强。我拿它做过最疯狂的事是让它从零重构一个 **5000 行**的 TypeScript 项目，它一口气改了 **30 多个文件**，中间自己跑测试、自己修 bug、自己调整依赖。整个过程大概 **40 分钟**，消耗了 **200 万 token**。换我自己干，至少一天半。

但它有个明显的缺点，context window 管理还不够优雅。做长任务的时候经常触发 compaction，压缩后有时候会丢失关键上下文。这就像 Linux 的 zram 压缩，虽然延长了可用内存，但压缩 / 解压本身有开销，偶尔还会出现压缩后数据不完整的情况。

Codex 的沙箱思路我非常欣赏。它做了一件我觉得所有 Agent 迟早都得做的事，在 OS 层面隔离 Agent 的副作用。Codex 每次任务都在一个 overlay filesystem + 网络隔离的沙箱里运行。Agent 做的所有修改都在沙箱里，你确认后才会合并到真实文件系统。这就是容器化思维，和 Docker 的 layered filesystem 如出一辙。

Cursor 我觉得在「人机交互模型」上做得最好。它把 Agent 的输出直接以 diff 的形式展示在 IDE 里，你可以逐行 accept 或 reject。这种交互模式特别适合老程序员，因为 code review 的心智模型已经长在骨头里了。

Aider 最轻量，一个 pip install 就能用。它不追求自治，就是一个很好的对话式编程助手。OpenCode 是 Go 写的，也很轻量，我喜欢它的本地优先设计。

如果让我用一句话总结这些工具的差异，那就是，它们在「Agent 自治度」这条轴上站的位置不同。一端是完全受控（Aider），另一端是完全自治（Codex），中间是各种程度的「人在环中」。

你选哪个，取决于你对 Agent 的信任程度，以及你对失控的容忍度。

这和 OS 安全模型的哲学一模一样。你给进程多大权限，取决于你对那个进程的信任程度。

![](Agent与AIOS技术洞察12：你的二十年系统功底，在_Agent_时代怎么变现？_img_08.png)

## 🧭 掏心窝的话 — OS 老兵的转型路径

前面用了一万多字聊 Agent 的运行时机制，如果你只记住一件事，我希望是这个——

> 💥 OS 老兵在 Agent 时代的处境，不是「淘汰」，是「错位」。你有一身好功夫，但战场换了。

**你的五张硬通货**

🏆 **安全与沙箱设计** — 这是 OS 老兵在 Agent 领域最稀缺的能力。Codex 的 Seatbelt/seccomp 沙箱、Claude Code 的 LSM 钩子，这些东西 ML 背景的人写不来。你来写，是降维打击。Agent 越自治，沙箱就越重要。这个赛道属于你。

🏆 **系统可靠性工程** — 超时、重试、熔断、资源限额、OOM 处理。Agent Loop 里的这些「脏活」，和你在内核里写的东西一模一样。一个 Agent 运行时在生产环境里稳不稳，靠的不是 ML 有多强，靠的是这些系统工程的基本功。

🏆 **性能优化直觉** — context window 的压缩策略、token 的预算管理、工具调用的并行化，这些优化问题的结构和你优化内存、优化 I/O 吞吐是一回事。你知道什么该 lazy 什么该 eager，什么该缓存什么该直通。

🏆 **IPC 与协议设计** — MCP 和 A2A 协议的设计空间，跟 D-Bus、gRPC、Binder 高度重叠。你能看到这些协议的设计取舍，能参与标准制定，能构建高质量的 MCP Server。

🏆 **调试方法论** — strace、gdb、perf、systemtap，这些工具和方法论让你养成了一种「黑箱拆解」的思维习惯。Agent 对大多数人是一个不透明的黑箱，但对你来说，拆黑箱是你的日常。

**你的五个短板**

⚠️ **概率性思维** — 这是最大的障碍。做了十年确定性系统的人，很难接受「同样的输入，输出不一样」这件事。但 LLM 就是这样。你不能用 assert 去验证 Agent 的行为，你需要用统计分布去评估。这需要刻意练习。

⚠️ **Prompt Engineering** — 写 System Prompt 不是写配置文件。好的 prompt 像好的用户故事，它描述意图而非步骤，它留空间给 LLM 发挥判断。OS 老兵的惯性是「写精确的指令」，但太精确的 prompt 反而会约束 LLM 的能力。

⚠️ **ML 基础认知** — 你不需要从头学深度学习，但你需要理解 transformer 的基本原理、embedding 是什么、token 是怎么分的、temperature 和 top-p 是什么意思。这些知识花一周时间就够了。

⚠️ **前端/产品感知** — Agent 的很大一部分价值在于用户交互体验。Cursor 的 diff review、Claude Code 的终端 UI、Copilot 的内联补全，这些交互设计决定了产品成败。OS 老兵通常缺乏这方面的感觉。

⚠️ **生态视野** — LangChain、CrewAI、AutoGen、Dify、Coze，Agent 生态在爆发式增长。你需要花时间了解这个生态的格局，不然你会在一个已经有成熟方案的领域重新造轮子。

**怎么借力发力？**

说真的，Agent 时代对 OS 老兵最大的利好是，**你可以用 Agent 来加速自己的转型**。

1️⃣ **用 Claude Code / Codex 学新东西** — 让 Agent 帮你写 RAG 管线、帮你搭 MCP Server、帮你写 prompt。你负责审核架构和代码质量，Agent 负责填充你不熟悉的 ML 细节。这就是「借力发力」的最直接方式。

2️⃣ **从基础设施切入 Agent 领域** — 不要从上层的 Agent 应用开始，从底层基础设施开始。Agent 运行时的沙箱、进程管理、网络通信、存储系统，这些都是你的主场。去看 Codex 和 Claude Code 的源码，它们都开源了，你会发现大量系统编程的机会。

3️⃣ **做 MCP Server** — 这是 OS 老兵最容易上手的入口。一个好的 MCP Server 说穿了就是一个带了 JSON-RPC 接口的系统工具。你之前写的那些运维脚本、监控工具、诊断程序，都可以包装成 MCP Server。

4️⃣ **参与 Agent 安全** — prompt injection 防御、沙箱逃逸检测、Agent 行为审计，这些安全问题需要系统安全背景的人来解决。ML 安全（对抗样本、模型窃取）是 ML 人的战场，但 Agent 系统安全（沙箱、权限、隔离）是你的战场。

5️⃣ **把你的领域知识变成 Agent 的「专家系统」** — 你对 Linux 内核、文件系统、网络栈的深入理解，可以变成 Agent 的领域知识。一个懂内核调优的 Agent，比一个通用 Agent 在运维场景下有用 10 倍。你的经验就是训练数据。

## 🔮 从 OS 到 Agent OS — 演进趋势

聊到这里，一个更大的问题浮现出来了。

如果 Agent 的运行时说到底就是在重新发明操作系统的核心抽象，那么，Agent 最终是否需要一个真正的「操作系统」？

这个问题不是我凭空想的。学术界已经在认真讨论了。

2024 年 Mei 等人发表了 AIOS 那篇论文，标题就是「LLM Agent Operating System」。他们的核心论点是，当多个 Agent 同时运行的时候，需要一个系统级的调度器来管理 Agent 之间的资源分配和冲突。

想想看，如果你的开发环境里同时跑着 Claude Code 在改代码、Codex 在跑测试、一个自定义 Agent 在分析日志，它们共享同一个文件系统、同一个 git 仓库、同一个终端。谁先执行？修改冲突怎么办？context window 的 LLM API 配额怎么分配？

这些问题，OS 界五十年前就解决过了。进程调度解决执行顺序，文件锁解决并发访问，资源限额（cgroup）解决配额分配。

AIOS 的思路就是把这些机制搬到 Agent 层面。比如 CPU 调度器对应「Agent 调度器」——决定哪个 Agent 先用 LLM；内存管理对应「Context 管理」——多 Agent 共享 context 配额；文件系统锁对应「工作空间隔离」——每个 Agent 操作独立副本；IPC 对应 A2A 协议；权限管理对应 Agent 权限模型。

另一篇值得提的论文是 MetaGPT（2023），它把软件工程的角色分工（产品经理、架构师、开发者、测试）映射成不同的 Agent，用 SOP（标准操作流程）来协调它们的工作。这实际上就是在 Agent 层面实现了一个工作流调度器。

说实话我觉得，从 OS 到 Agent OS 的演进路线，大概会经历四个阶段。

![](Agent与AIOS技术洞察12：你的二十年系统功底，在_Agent_时代怎么变现？_img_09.png)

**阶段一，单 Agent，单用户**。就是现在大多数人使用 Agent 的方式。一个人用一个 Claude Code 或 Codex，一次做一件事。这相当于 **DOS 时代**，单任务单用户。

**阶段二，多工具，单 Agent**。一个 Agent 同时使用多种工具，通过 MCP 协议连接各种外部服务。这相当于 **DOS + TSR**，有了初步的多任务能力但还不是真正的多任务。

**阶段三，多 Agent 协作**。多个 Agent 同时工作，需要协调和通信。Claude Code 的子 Agent、Codex 的多 Agent SDK、A2A 协议都在推进这个阶段。这相当于 **Unix 的出现**，真正的多进程多用户。

**阶段四，Agent 操作系统**。一个系统级的平台管理所有 Agent 的生命周期、资源分配、安全隔离、跨 Agent 通信。这相当于 **Linux 的成熟期**。

我们现在大概处在阶段二到阶段三的过渡期。MCP 是这个阶段的关键基础设施，就像 POSIX 之于 Unix 的发展一样，标准化接口是生态繁荣的前提。

说到这个，我有一个可能有点冒犯的观察。现在很多做 Agent 框架的团队，他们在重新发明 OS 的核心机制，但他们自己可能不知道。

我见过一个 Agent 框架的 issue 里在讨论「怎么让两个 Agent 共享一段对话历史」，讨论了三页，没有人提到共享内存或者 IPC。我见过另一个框架在纠结「Agent 执行任务时如何限制它能访问的工具」，也没有人提到 capability-based security。

这不是在嘲笑他们。这说明 Agent 领域太新了，做 Agent 的人大多来自 ML/NLP 背景，他们天然不会用 OS 的概念来思考问题。

但这恰恰是 OS 老兵的机会。你带着 20 年的系统设计智慧走进一个正在重新发明轮子的领域，你能看到别人看不到的路。你知道进程组用来干什么，你知道信号量和互斥锁的区别，你知道 capability 和 ACL 各自的 trade-off。这些知识在 Agent 领域全都有用武之地。

2024 年底到 2025 年初，我注意到一个有意思的趋势，越来越多的 Agent 工具团队开始招有 OS 和系统编程背景的工程师。Anthropic、OpenAI、Cursor 的招聘 JD 里都出现了「systems programming」「Linux internals」「sandboxing」这样的关键词。

市场已经意识到了，Agent 的下半场，不是 ML 的比拼，是系统工程的比拼。

## 🏁 变的是工具，不变的是你

写到最后，我想回到开头那个 OS 老兵朋友的困惑。

「进程在哪？调度器呢？内存管理在哪？」

现在你知道了，这些概念在 Agent 世界里都有对应物。进程变成了 Session，调度器变成了 LLM，内存变成了 Context Window，系统调用变成了 Tool Call。

但我不想让你停在「哦原来就是换了个名字」这个层面。因为更重要的区别在于：

传统 OS 里，你是**规则的制定者**。调度器的每个决策都是你写的代码。页面替换用 LRU 还是 Clock，是你的选择。系统的行为是确定的，可验证的，可复现的。

Agent 运行时里，你是**规则 + 概率的协调者**。你设计沙箱、设计工具接口、设计资源限额，这些是确定性的。但核心的决策引擎 — LLM — 是概率性的。你不能精确控制它的每一步，你只能通过 prompt、工具设计、安全边界来「引导」它。

这需要一种新的系统设计哲学。不是「证明正确」，而是「限制影响范围 + 统计鲁棒性」。你不能保证 LLM 不犯错，但你可以保证犯错的后果被控制在沙箱内。你不能重现每次执行，但你可以通过日志和审计追溯每次决策。

对 OS 老兵来说，这个转变其实没有想象中那么大。Linux 内核从来不追求零 bug，它追求的是每个 bug 的爆炸半径可控。内存保护、进程隔离、capability 权限模型，做的都是同一件事——**在不完美的世界里构建足够可靠的系统**。

---

我那个朋友后来又问了我一个问题，「那我到底应该学什么？」

我的建议是，按这个优先级来。

**第一周**：装一个 Claude Code 或 Codex，用它来写你的日常代码。不是为了学 Agent 理论，是为了亲身体验一个 Agent 是怎么工作的。用了才有感觉。

**第一个月**：学 RAG 管线的基础知识（embedding、向量检索、chunking 策略），搭一个 MCP Server。把你之前写的某个系统工具包装成 MCP 接口。你会发现这比想象中简单。

**第三个月**：读 Codex 和 Claude Code 的源码。重点关注它们的沙箱实现、工具执行层、context 管理策略。然后去 GitHub 上找 Agent 运行时的 issue，用你的系统工程经验贡献 PR。

**半年**：你会发现自己已经站在了一个独特的交叉点上——既懂系统底层，又懂 Agent 运行时。这个交叉能力在市场上极度稀缺。

你的知识没有过时。你需要做的不是从零开始，而是在你二十年的系统功底上，嫁接 Agent 时代的新枝。

调度器从 CFS 变成了 LLM，但「资源有限时如何做最优分配」这个问题没变。

进程从 ELF 变成了 Agent，但「隔离、安全、生命周期管理」这些设计原则没变。

变的是工具，不变的是思维方式。而**你的思维方式，是这个新时代最稀缺的资产**。

大时代啊，朋友们。别站在岸边看，跳进去。水没你想的那么冷。

以上，既然看到这里了，如果觉得不错，随手点个赞、在看、转发三连吧，如果想第一时间收到推送，也可以给我个星标⭐～

谢谢你看我的文章，我们，下次再见。

---

**参考文献**

1. 1. Yao et al., 「ReAct: Synergizing Reasoning and Acting in Language Models」, ICLR 2023
2. 2. Wei et al., 「Chain-of-Thought Prompting Elicits Reasoning in Large Language Models」, NeurIPS 2022
3. 3. Yao et al., 「Tree of Thoughts: Deliberate Problem Solving with Large Language Models」, NeurIPS 2023
4. 4. Packer et al., 「MemGPT: Towards LLMs as Operating Systems」, ICLR 2024
5. 5. Mei et al., 「AIOS: LLM Agent Operating System」, 2024
6. 6. Hong et al., 「MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework」, ICLR 2024
7. 7. Shinn et al., 「Reflexion: Language Agents with Verbal Reinforcement Learning」, NeurIPS 2023
8. 8. Schick et al., 「Toolformer: Language Models Can Teach Themselves to Use Tools」, NeurIPS 2023

![](Agent与AIOS技术洞察12：你的二十年系统功底，在_Agent_时代怎么变现？_img_10.png)