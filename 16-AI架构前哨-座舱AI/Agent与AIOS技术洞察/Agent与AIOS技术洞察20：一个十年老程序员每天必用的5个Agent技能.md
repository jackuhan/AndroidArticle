原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247484975&idx=1&sn=2d28d4af2f0e56af6425a56b86a5b033&chksm=f47f3a2dc308b33bbbf914c45685ead30c4898650b93dba4f997d0885f700e099c31c51be0e9

# Agent与AIOS技术洞察20：一个十年老程序员每天必用的5个Agent技能

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-05-10 07:13

![封面图](Agent与AIOS技术洞察20：一个十年老程序员每天必用的5个Agent技能_img_09.jpg)


> 🎯 5个Skill · 1套闭环 · 代码质量飙升的秘密

你有没有这种感觉？

AI编程工具越来越多，Claude Code、Cursor、Copilot CLI...你都在用。但写出来的代码质量嘛，时好时坏，纯看运气。

好的时候惊为天人，差的时候想把电脑摔了。

很多人的应对策略是什么？写更长的prompt。加更多的上下文。把整个README贴进去。

但Matt Pocock的做法完全不同。他不是在单次对话里下功夫，而是把自己的工程流程做成了一套**可复用的Skill系统**。用他的话说，这些Skill是给AI编码出来的SOP。

今天拆解他每天必用的5个Skill，看完你就明白为什么有的人用AI写代码越来越顺，有的人还在跟AI反复拉扯。

---

## 🧠 核心认知 · Agent没有记忆

Matt Pocock做了十年开发，他的原话是这样的 ▼

> 💡 你手边现在有一支随时可以调用的工程师团队。但诡异的是，这些工程师没有记忆。他们不记得之前做过的任何事。

你想想看，这说明啥？

意味着你必须有**极其严格和明确的流程**，才能让这些Agent做出有用的东西。而作为开发者，你的工作就是不断给Agent指路，把它拉回正轨。

Matt的解法？造了一堆Skill。

![](Agent与AIOS技术洞察20：一个十年老程序员每天必用的5个Agent技能_img_01.png)

他说这些Skill帮他把自己的流程编码化，让AI每次都走一条严格的路径。结果？代码质量直线飙升。

怎么说呢，这种思路让我想到工厂流水线。你不能指望工人每次都自发做对每一步。但如果你把流程固化到操作手册里，产品合格率就上去了。Skill就是给AI写的操作手册。

---

## 🔥 Skill 1 · Grill Me（灵魂拷问）

这是Matt的最爱。整个Skill就三句话，但威力惊人。

原文是这样的 ▼

> Interview me relentlessly about every aspect of this plan until we reach a shared understanding. Walk down each branch of the design tree, resolving dependencies between decisions one by one. And finally, if a question can be answered by exploring the code base, explore the code base instead.

翻译成人话就是，让Claude对你的方案进行灵魂拷问，把设计树的每一个分支都走一遍，直到你们达成共识。

**设计树**这个概念来自Frederick P. Brooks的「The Design of Design」。比如你在设计一个搜索页面，需要决定用高级搜索还是简单文本框。如果选了高级搜索，那你还得搞清楚所有的过滤器和排序方式。一层一层往下走，直到完全理清设计再写代码。

![](Agent与AIOS技术洞察20：一个十年老程序员每天必用的5个Agent技能_img_02.png)

Matt实际用的时候是什么体验？

他说有一次在给视频编辑器加功能时，Claude连续问了他**16个问题**。而且这还算短的。复杂功能的拷问环节能持续半小时，问30、40甚至50个问题。

![](Agent与AIOS技术洞察20：一个十年老程序员每天必用的5个Agent技能_img_03.png)

> 💥 关键洞见 ▸ Skill不需要写得长。你只需要在正确的时机选对正确的词。

说真的，三句话。就三句话，能让AI从「随便写写」变成「死磕到底」。这给我的启发是，Prompt Engineering不是写得越多越好。精准比详尽重要一万倍。

---

## 📋 Skill 2 · To PRD（写需求文档）

灵魂拷问达成共识之后，下一步是把理解转化为文档。

`/write-a-prd` 这个Skill让Claude生成一份PRD（产品需求文档）。流程 ▼

1. 1. 让用户描述需求
2. 2. 探索代码仓库验证断言
3. 3. 灵魂拷问用户（复用Grill Me）
4. 4. 草拟需要的主要模块
5. 5. 用模板写PRD，提交为GitHub Issue

PRD里最重要的部分是**User Stories**（用户故事）。这些故事用Agile方法论的语言描述系统的期望行为。

![](Agent与AIOS技术洞察20：一个十年老程序员每天必用的5个Agent技能_img_04.png)

如果你之前已经做过深度拷问，它会自动跳过前面几步，直接进入写PRD环节。聪明。

这里有个细节值得注意。Matt说他之前的痛点是Claude Code在Plan Mode下会「过早地吐出一个计划」。你还没说完需求呢，它已经开始写方案了。PRD Skill强制它走完所有流程再动笔，确保理解到位。

另一个好处是PRD以GitHub Issue形式存在，天然带版本历史。后面如果需求变了，你可以追溯到当时的决策依据。

---

## 🎯 Skill 3 · PRD to Issues（拆任务）

PRD描述了你的目的地。但你真正需要的是到达那里的路线。

这就是 `/prd-to-issues` 干的事，把PRD拆成一个看板上的独立可抓取的Issue。

流程分三步 ▼

1. 1. 找到PRD（需要的话从远程拉取）
2. 2. 探索代码仓库
3. 3. **把PRD切成垂直薄片**

这里有个关键概念叫**Tracer Bullet**（追踪子弹）。每个Issue是一个穿透所有集成层的薄垂直切片，而不是某一层的水平切片。

为什么要这样切？因为垂直切片能最快暴露未知的未知。

![](Agent与AIOS技术洞察20：一个十年老程序员每天必用的5个Agent技能_img_05.png)

这个Skill还会建立任务之间的阻塞关系。有些Issue不被任何东西阻塞，可以独立执行。如果你有多Agent并行的setup，好几个Agent可以同时干活。

Matt在视频里举了个实际例子，拆完之后产生了4个GitHub Issue。其中第一个Issue不被任何东西block，可以直接开干。第二个依赖第一个。这种依赖关系让你可以合理安排并行度。

你可能会问，为什么不直接按层拆？比如「先做数据库层，再做API层，再做前端层」？

因为这种水平切片有个致命问题，你做完数据库层才发现API设计不对，然后又得回来改。垂直切片每一刀都穿透全栈，问题暴露得更早。

这种思路在传统软件工程里叫「Walking Skeleton」，和Matt这里用的Tracer Bullet概念异曲同工。区别是Matt把它编码成了Agent可执行的Skill，不需要人工去判断怎么切。

---

## 🧪 Skill 4 · TDD（测试驱动开发）

怎么保证实现质量？答案是TDD。

你可能觉得TDD在AI编程时代已经过时了。恰恰相反。当AI替你写代码时，测试就是你唯一能验证它写对了的手段。没有测试，你只能「看起来对了」就merge。

这个Skill很长，包含了关于重构、Mock和「深模块」的哲学。Matt说的原话 ▼

> **做好TDD是提升Agent输出质量最稳定的方式。**

流程 ▼

1. 1. 确认需要什么接口变更
2. 2. 确认要测试哪些行为
3. 3. 为可测试性设计接口
4. 4. 一次写一个测试（测试先行）
5. 5. 写代码让测试通过
6. 6. 寻找重构机会

红-绿-重构，循环往复直到完成。

![](Agent与AIOS技术洞察20：一个十年老程序员每天必用的5个Agent技能_img_06.png)

关键细节来了。Matt在视频里特别解释了「深模块」这个概念。

传统做法是拆出很多小模块，每个模块一个文件，看起来很「干净」。但AI看到这种代码库时，它看到的是一堆碎片，分不清哪些重要哪些不重要。

Matt的方法是反过来，把相关逻辑合并成更大的模块，顶部暴露一个简洁的接口。这样AI一看接口就知道这个模块干什么，写测试也知道该测哪个边界。

还有一个实战技巧，他会让Agent先确认「哪些接口需要变更」，然后才开始写测试。这样避免了测试写了一半发现接口设计不对的尴尬。

这就引出了第5个Skill。

---

## 🏗️ Skill 5 · Improve Codebase Architecture（架构重构）

TDD对代码库要求很高。如果代码结构混乱，测试边界都不清楚，你该在哪一层测？

`/improve-codebase-architecture` 这个Skill会探索你的代码库，寻找「困惑点」 ▼

- • 哪里理解一个概念需要在很多小文件之间来回跳转？
- • 哪里纯函数被抽出来只是为了可测试性，但真正的Bug藏在调用方式里？
- • 哪里紧耦合的模块制造了集成风险？

然后它会给出「deepening opportunities」，把浅模块变成深模块的机会。

![](Agent与AIOS技术洞察20：一个十年老程序员每天必用的5个Agent技能_img_07.png)

视频里Matt展示了一个真实案例。Agent分析完代码后，给出了三种不同的接口设计方案，并排展示让你对比选择。不是直接替你决定，而是给你选项和Trade-off分析。

这个Skill最有意思的地方在于，它探索代码库的方式是「自然的」。不是机械地扫描每个文件，而是模拟一个新人理解项目时的思路。哪里让新人困惑，哪里就是需要重构的地方。

Matt建议每周做一次，或者在一波密集开发之后做。随着你不断优化代码库，Agent的输出质量会持续提升。

> 💡 如果你的代码库是垃圾，AI就会在垃圾里产出垃圾。

---

## 🔄 五个Skill的闭环

回过头来看，这5个Skill形成了一个完整的工程闭环 ▼

| 阶段 | Skill | 作用 |
| --- | --- | --- |
| 理解需求 | Grill Me | 灵魂拷问直到共识 |
| 文档化 | To PRD | 把理解转为正式文档 |
| 拆解执行 | PRD to Issues | 垂直切片，可并行 |
| 保证质量 | TDD | 红绿重构循环 |
| 持续改善 | Improve Architecture | 让代码库越来越适合AI |

Matt最后说了句特别到位的话 ▼

> 让Agent代码质量提升最成功的方式，就是把它们当人对待。有怪异约束的人，当然。没记忆的、被克隆出来就直接上工的人。但说到底还是人。

---

## 💭 我的判断

看完Matt的整套体系，我有几个自己的想法。

**第一，Skill的本质是Context Engineering。**

为什么三句话的Grill Me能这么有效？因为它在正确的时机注入了正确的行为约束。不是给AI更多信息，而是给它更好的行为模式。这跟我之前分析Agent架构时得出的结论一致，Agent的质量取决于上下文工程的质量。

**第二，这套流程暗合软件工程30年的最佳实践。**

需求澄清 → 文档化 → 任务拆解 → TDD → 重构。这不就是经典的敏捷开发流程吗？只不过以前是项目经理和Tech Lead干的活，现在被编码成了AI Skill。Agent不需要发明新方法论，它只需要严格执行已有的好方法论。

**第三，代码库质量是Agent质量的天花板。**

这个观点我特别认同。你不可能在一个意大利面条式的代码库里期望AI写出优雅代码。AI写代码的时候是「模仿」周围的代码风格的。如果周围都是垃圾，它产出的也是垃圾。所以「每周一次架构审视」不是可选项，是必选项。

**第四，这套东西对个人开发者和团队都适用。**

个人用的话，5个Skill串起来就是一个人的完整开发流程。团队用的话，把Skill统一之后，每个成员调用Agent的方式就标准化了。不再是「每个人有自己的prompt」那种混乱状态。

---

## 🛠️ 实操 · 怎么用起来

Matt的这套Skill全部开源在GitHub上。一行命令就能装 ▼

```
    
    
    
  npx skills@latest add mattpocock/skills
```

装完之后在Claude Code里直接用斜杠命令触发 ▼

- • `/grill-me` — 开始灵魂拷问
- • `/write-a-prd` — 写PRD
- • `/prd-to-issues` — 拆Issue
- • `/tdd` — 进入TDD模式
- • `/improve-codebase-architecture` — 架构审视

我建议的使用顺序 ▼

1. 1. 新功能一来，先 `/grill-me` 把需求理清
2. 2. 理清后 `/write-a-prd` 出文档
3. 3. 文档稳了 `/prd-to-issues` 拆成可执行的票
4. 4. 开始写代码时 `/tdd` 保证质量
5. 5. 每周一次 `/improve-codebase-architecture` 保持代码库健康

坦率的讲，这套流程不只是给Claude Code用的。它的思想适用于所有Agent编程场景。核心就一句话，**你需要用流程来弥补AI没有记忆的缺陷**。

我自己在用Copilot CLI的时候也搞了一套类似的Skill系统。区别是Matt的Skill更面向前端和全栈开发，我的更偏底层架构。但核心逻辑一模一样，给AI一条严格的路径走，它就不会乱跑。

如果你还在「想到哪写到哪」地用AI编程，试试这套方法。差距会很明显。

---

## 🎬 视频教程要点总结

这篇文章的内容来自Matt Pocock在AI Hero上发布的16分钟视频讲解。视频里他用真实代码演示了每个Skill的触发和效果，特别展示了 ▼

- • Grill Me环节Claude连续追问16个问题的真实截屏
- • PRD生成后User Stories的格式模板
- • Issues如何建立blocking依赖关系
- • TDD红绿重构的完整循环
- • Architecture Skill发现「浅模块」后给出的重构建议

视频里Matt还提到了几个没在文章正文中展开的点 ▼

**关于Context Window（上下文窗口）**

他提到LLM有一个「smart zone」和「dumb zone」。当上下文窗口里塞太多信息时，模型的表现会下降。这就是为什么Skill要精简，每次只给Agent恰好够用的指令，而不是把所有规则一股脑塞进去。

这一点和我的经验完全吻合。我之前做过测试，把一个2000字的System Prompt精简到500字，Agent的执行准确率反而提升了。少即是多，在AI领域比在任何地方都更真实。

**关于Steering（引导）**

Steering其实就是在代码库里留下文档。README、注释、类型定义，这些都是给AI看的地标。你留下的地标越好，AI迷路的概率越低。

Matt举了个形象的比喻。想象你雇了一个完全不了解你项目的新人。如果你的代码库里到处都是清晰的路标（好的命名、清晰的接口注释、架构文档），新人上手就很快。Agent也一样。

**关于Autonomous Agent（自主Agent）**

最终目标是把这些Skill串成自动化流水线。Agent自己跑Grill Me收集信息，自己写PRD，自己拆Issue，自己TDD实现。人类只需要在关键节点做决策。

这其实就是Agentic Workflow的理想形态。目前大部分人还停留在「人发指令，Agent执行单步」的阶段。但Skill系统让你可以定义多步流程，Agent按流程自动推进。我觉得这是2026年AI编程最重要的方向之一。

Matt在课程里把这些概念串起来讲得更完整。但单看这5个Skill，已经足够让你的AI编程质量上一个台阶了。

如果你想看完整演示，视频在 aihero.dev/5-agent-skills-i-use-every-day 可以直接观看。

---

以上，既然看到这里了，说明你也是认真搞AI编程的人。这5个Skill的核心思想很简单，Agent是没有记忆的好工程师，你需要用process把它管起来。不是更多的prompt，而是更好的流程。

最后留个问题给你思考。

你现在用AI编程时，是「想到哪prompt到哪」，还是已经有了自己的固定流程？如果还没有，今天就是建立你自己Skill系统的好时机。不用一次搞5个，先从Grill Me开始，三句话就够。

GitHub仓库地址放这里了，直接clone下来改成你自己的版本就行。

> github.com/mattpocock/skills

如果觉得有帮助，转发给你那些还在跟AI搏斗的朋友。

---

## 📚 往期推荐

[写给AI Agent的好Spec，到底长什么样？](https://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247484973&idx=1&sn=bbd7b0a77a81fe637abe7a70098c0519&scene=21#wechat_redirect)

**写给AI Agent的好Spec** — Addy Osmani的5个原则拆解，Agent听不懂你说话？可能是你的Spec写法不对。

[软件开发已死，循环工程永生](https://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247484974&idx=1&sn=0128da3bbb7a30b324c243e450d862dc&scene=21#wechat_redirect)

**软件开发已死，循环工程永生** — Geoffrey Huntley的Ralph Loop方法论，从第一性原理理解AI编程循环。

![](Agent与AIOS技术洞察20：一个十年老程序员每天必用的5个Agent技能_img_08.png)