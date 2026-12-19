原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247484111&idx=1&sn=8a16cac2b826997a7d6532c2a52d06e1&chksm=f47f3ecdc308b7dbc03e285660103bfb3ffb2320488fddd152c581957ab93c6978ba67137c76

# Agent与AIOS技术洞察10：Superpowers 和 GSD，两个让 AI 写代码不再「一锅粥」的框架，到底选哪个？

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-05-02 22:16

![封面图](Agent与AIOS技术洞察10：Superpowers_和_GSD，两个让_AI_写代码不再「一锅粥」的框架，到底选哪个？_img_02.jpg)


上个月我做了一件可能有点蠢的事。

我同时装了 Superpowers 和 GSD 两个框架，然后用同一个项目分别跑了一遍完整的开发流程。

你问为什么？其实吧，我一直有个困扰。Claude Code 单独用的时候，写小功能贼快，但一旦项目大起来，它就开始「忘事」。前面讨论好的架构决策，到后面写代码的时候就全忘了。改了 A 模块的接口，B 模块还在调旧接口。更崩溃的是，它特别喜欢跳过测试直接写实现，然后自信满满地告诉你「done」。

这不是 Claude 不够聪明。这是它没有「纪律」。

Superpowers 和 GSD 就是来解决这个问题的。

> 🔬 两个框架 · 一个目标 · 两种完全不同的哲学

---

Superpowers 是 Jesse Vincent 做的。这哥们之前做了 RT（Request Tracker），在开源社区名声很大。他做 Superpowers 的出发点特别直接，AI 写代码最大的问题不是智力不够，是纪律不行。

所以 Superpowers 干了一件事，把一个资深工程师的工作习惯，写成了 14 个 Markdown 文件。

没有 SDK。没有 API。没有 model fine-tuning。

就是纯文本。

你装完之后，Claude 启动的时候会先读这些文件。然后它的行为就变了。不是变聪明了，是变「规矩」了。

我数了一下，14 个 Skill 覆盖了这些领域。

| 类别 | Skill 文件 |
| --- | --- |
| 🎯 测试 | test-driven-development |
| 🔍 调试 | systematic-debugging · verification-before-completion |
| 🤝 协作 | brainstorming · writing-plans · executing-plans · dispatching-parallel-agents |
| 📝 审查 | requesting-code-review · receiving-code-review |
| 🔧 工程 | using-git-worktrees · finishing-a-development-branch · subagent-driven-development |
| 📖 元技能 | writing-skills · using-superpowers |

**核心工作流长这样：**

```
brainstorming → spec → plan → TDD → subagent 实现 → code review → 收尾
```

7 个阶段，每个阶段有对应的 SKILL.md 文件，Agent 必须按顺序走。跳步？不行。

这里面最狠的一条规则是 TDD。

说真的，我第一次看到这条规则的时候愣了好几秒。

> **Superpowers 的 TDD 规则：如果你在写测试之前写了实现代码，直接删掉。**

对，不是「建议你先写测试」，是「先写了实现就删掉从头来」。

这条规则在 `test-driven-development/SKILL.md` 里写得明明白白。RED-GREEN-REFACTOR，先写一个会失败的测试，看着它红，再写最少量的代码让它变绿，然后重构。

> 💡 你想想看，传统的 TDD 推行了 20 年，人类程序员都做不到严格遵守。现在一个 Markdown 文件就让 AI 乖乖执行了。这到底是讽刺还是进步？

另一个让我觉得设计感很强的特性是 **subagent-driven-development**。

Plan 拆出来的每个 task，不是主 Agent 自己做，而是启动一个全新的子 Agent 来做。子 Agent 有干净的上下文，不会被前面的对话污染。做完之后，主 Agent 会做两轮 review，第一轮查 spec 合规性，第二轮查代码质量。

你看，这就是一个完整的「团队模拟」。产品经理（brainstorming）→ 架构师（plan）→ 开发（subagent）→ QA（TDD）→ Code Review（review）。

一个人 + 一个 AI = 一个完整的工程团队。

---

## 🚀 GSD，上下文工程的极致追求

GSD 是 Lex Christopherson（网名 glittercowboy）做的。和 Superpowers 的「工程文化」路线不同，GSD 关注的核心问题是 **上下文腐烂（context rot）**。

啥是上下文腐烂？

你跟 Claude 聊了 20 轮之后，它开始忘记第 3 轮讨论的架构决策。你发现它改了一个函数签名但没改调用方。你让它修 Bug A，它把 Bug B 也改了但改错了。

这不是 Claude 的问题。这是所有大模型的固有限制，上下文窗口是有限的，token 越来越多，早期信息的「权重」就越来越低。

GSD 的解决方案是，不让 Agent 在一个窗口里做太多事。

**核心设计：Spec 驱动 + 阶段隔离**

```
/gsd-new-project     → 需求分析 → 生成 Roadmap
/gsd-discuss-phase   → 交互式澄清设计
/gsd-plan-phase      → 拆解为原子任务
/gsd-execute-phase   → 执行（每个 phase 独立上下文）
/gsd-verify-work     → 验证结果
```

每个 `/gsd-*` 命令启动时，Agent 会从 `.planning/` 目录读取项目状态文件（Markdown + YAML frontmatter），构建一个「刚刚好够用」的上下文。做完之后，更新状态文件，然后上下文就可以丢了。

> **反直觉** GSD 的核心竞争力不是「让 Agent 做更多事」，而是「让 Agent 每次做更少的事」。通过把大任务拆成小阶段，每个阶段在干净的上下文里执行，避免了上下文腐烂。

这和微服务的理念其实是一样的。单体应用越做越大就越容易出 bug，不是因为代码多，是因为状态交叉污染。拆成微服务，每个服务管自己的状态，问题就少了。

GSD 还有一个很巧妙的设计，**子 Agent 专业化**。

看看它的 Agent 列表你就知道了。

| Agent | 职责 |
| --- | --- |
| gsd-planner | 制定执行计划 |
| gsd-executor | 执行代码变更 |
| gsd-verifier | 验证目标达成 |
| gsd-code-reviewer | 代码审查 |
| gsd-debugger | 系统化调试 |
| gsd-security-auditor | 安全审计 |
| gsd-doc-writer | 文档撰写 |
| gsd-ui-researcher | UI 设计合约 |

每个 Agent 有自己的 `.agent.md` 文件，定义了工具权限、执行规范、输出格式。`gsd-planner` 只负责制定计划不写代码，`gsd-executor` 只负责执行计划不做决策。

这让我想到什么？

> 💡 **Unix 哲学 — Do one thing and do it well。** GSD 的 Agent 拆分和 Unix 管道一模一样。每个 Agent 只做一件事，通过文件系统（`.planning/` 目录）传递状态。

---

## ⚔️ 正面对比，到底选哪个？

我在同一个项目上分别用了两个框架。项目是一个中等规模的 Node.js API 服务，大概 15 个接口，带数据库、鉴权、缓存。

| 维度 | Superpowers | GSD |
| --- | --- | --- |
| **Stars** | **174K+** | **35K+** |
| **安装方式** | /plugin install 一键 | npx get-shit-done-cc@latest |
| **核心哲学** | 工程纪律 · TDD first | 上下文工程 · Spec first |
| **工作流强制度** | 极强 · 跳步直接删代码 | 强 · 但允许快速模式 |
| **TDD** | 强制 · 没测试不许写实现 | 可选 · 默认不强制 |
| **子 Agent 使用** | 高 · 每个 task 一个子 Agent | 高 · 按职责分工 |
| **上下文管理** | 线性 · plan-driven | 隔离 · 每 phase 独立 |
| **适合项目规模** | 中型 feature · 需要测试保障 | 全规模 · 从原型到大型 |
| **学习成本** | 低 · 装了就自动触发 | 中 · 需要理解命令体系 |
| **自主执行时长** | 可达 2+ 小时 不偏离 | 看 phase 大小，通常 30-60 分钟 |

---

## 🎯 我的真实使用感受

**Superpowers 给我印象最深的三个瞬间：**

第一个，我让 Claude 实现一个缓存中间件。它先问了我 5 个问题（TTL 策略？是否支持 stale-while-revalidate？缓存键的命名规则？）。这 5 个问题就是 brainstorming 阶段的产出，以前它直接就开写了。

第二个，它写完测试后跑了一遍确认是红的，然后才开始写实现。第一轮实现没过测试，它自己看了报错，改了一版过了。整个过程我一个字没说。

第三个，它做完所有 task 之后，创建了一个 PR 而不是直接 merge。PR 描述里列了每个 task 的完成情况和测试覆盖率。

**还有一点值得提一下。** Superpowers 的安装门槛可能是目前所有 AI 编程框架里最低的。Claude Code 用 `/plugin install`，Cursor 用 `/add-plugin`，Gemini CLI 用 `gemini extensions install`，连 OpenAI Codex 都支持。174K Star 不是吹的。

**GSD 给我印象最深的三个瞬间：**

第一个，`/gsd-new-project` 跑完之后，`.planning/` 目录里多了 REQUIREMENTS.md、ROADMAP.md、STATE.md。我打开 ROADMAP.md，里面把 15 个接口拆成了 5 个 phase，每个 phase 有明确的入口条件和出口条件。这种拆分质量，坦率的讲，比我自己拆的好。

第二个，执行到第 3 个 phase 的时候，我发现前面 phase 的代码有个 bug。用 `/gsd-debug` 启动了 debugger Agent，它用了 4 个 cycle 定位到根因（一个异步竞态条件），修了，跑测试确认，写了修复报告。全程我只输入了一次 bug 描述。

第三个，每个 phase 结束时，`/gsd-verify-work` 会做一个「目标回溯验证」。它不检查「代码跑不跑得通」，而是检查「这个 phase 的目标达成了没有」。如果目标是「用户能通过邮箱注册」，它会验证整个注册链路，而不只是检查 API 返回 200。

---

## 🔧 架构师视角：Skill 还是 Agent？这是个设计决策

这里有个特别有意思的设计分叉。

Superpowers 把所有能力封装成 **Skill**（`.github/skills/xxx/SKILL.md`）。GSD 把能力封装成 **Agent**（`.github/agents/xxx.agent.md`）。

这不只是文件名不同。这是两种完全不同的执行模型。

**Skill 模式（Superpowers 采用）：**

Skill 文件在主 Agent 的上下文里加载执行。主 Agent 读了 `test-driven-development/SKILL.md` 之后，它自己的行为就变了。就像你给一个开发者一本「编码规范手册」，他读完之后，写代码的习惯会跟着变。

优点是交互性强。brainstorming 阶段需要反复问你问题、确认设计，这种高频交互必须在主 Agent 的上下文里做。如果把 brainstorming 拆成独立 Agent，每次问一个问题就要启动一个子进程、传递上下文、等待返回，延迟会高到不可接受。

缺点是上下文消耗。14 个 Skill 文件都在主 Agent 的窗口里，token 开销不小。

**Agent 模式（GSD 采用）：**

Agent 是独立的子进程。`gsd-executor` 启动的时候，它有自己的上下文窗口、自己的工具权限、自己的行为规范。做完任务之后，返回结果，上下文就销毁了。

优点是隔离性。每个 Agent 的上下文是干净的，不会互相污染。而且 Agent 可以并行执行，planner 和 pattern-mapper 可以同时跑。

缺点是交互成本高。如果一个任务需要频繁跟用户确认，Agent 模式就很笨重，因为子 Agent 没法直接跟用户对话。

**所以什么时候用 Skill，什么时候用 Agent？**

| 场景 | 选 Skill | 选 Agent |
| --- | --- | --- |
| 需要用户频繁交互 | ✅ | ❌ |
| 输入/输出确定，可独立执行 | ❌ | ✅ |
| 需要修改主 Agent 行为习惯 | ✅ | ❌ |
| 可以并行执行 | ❌ | ✅ |
| 需要隔离上下文 | ❌ | ✅ |
| 需要在对话流程中嵌入 | ✅ | ❌ |

> 💡 **一句话总结：需要用户参与决策的 → Skill。输入确定、输出确定、可并行的 → Agent。**

这个判断标准不止适用于 Superpowers 和 GSD。你自己做 Agent 系统的时候也用得上。

比如我自己的项目，数据库 migration 生成器封装成了 Skill，因为生成过程需要反复确认表结构、字段类型、索引策略。但代码审查（`code-reviewer`）封装成了 Agent，因为输入（diff）和输出（review report）都是确定的，不需要交互。

---

## 🧬 更深一层：两个框架的架构范式

**Superpowers 的架构模式是 Pipeline（管线）**

7 个阶段串行执行，每个阶段的输出是下一个阶段的输入。brainstorming 输出 spec，spec 输入 plan，plan 输入 implementation。这就是经典的编译器管线，源码 → 词法分析 → 语法分析 → 语义分析 → 代码生成。

**GSD 的架构模式是 Orchestrator + Workers（编排器 + 工人）**

一个轻量的编排层（`/gsd-*` 命令）分派任务给专项 Agent（planner/executor/verifier）。每个 Worker 有独立的上下文和工具权限。这就是 K8s 的 Controller Manager 模式，Deployment Controller 管副本数，Service Controller 管路由，每个 Controller 只关心自己的领域。

**两者共同的设计智慧是什么？**

> 💡 **把工程文化编码成文本，让 AI 的 CPU（LLM）在推理时自动遵守。** 不是改模型，不是加 fine-tuning，就是在 System Prompt 层面注入「行为规范」。这和 OpenClaw 的 Heartbeat 设计是同一个范式，用自然语言控制行为，而不是用代码控制行为。

---

## 📊 我的选择建议

说真的，我现在两个都装着。不冲突，因为它们工作在不同的层面。

用我项目里的实际配置来说。

```
.github/
├── skills/          ← Superpowers 的 Skill 文件
│   ├── brainstorming/SKILL.md
│   ├── test-driven-development/SKILL.md
│   └── ...14 个 Skill
└── agents/          ← GSD 的 Agent 文件
    ├── gsd-planner.agent.md
    ├── gsd-executor.agent.md
    └── ...20+ 个 Agent

.planning/           ← GSD 的项目状态
├── REQUIREMENTS.md
├── ROADMAP.md
└── phases/
    ├── 01-auth/
    └── 02-api/
```

Superpowers 通过 Skill 文件控制 Agent 的「工作习惯」，GSD 通过 Agent 文件和 `.planning/` 目录控制「项目流程」。两者读取的时机不同，作用的层面不同，完全可以叠加使用。

**用 Superpowers 的场景：**

- • 需要高测试覆盖率的核心模块
- • 团队协作项目，需要 PR + Code Review 流程
- • 中型 feature（预计 2-8 小时工作量）
- • 对代码质量有严格要求的场景

**用 GSD 的场景：**

- • 从零开始的新项目（它的需求分析 + Roadmap 生成很强）
- • 需要多 phase 管理的大型项目
- • 需要频繁切换 context 的场景（bug 修复 + feature 开发交替）
- • 对上下文管理有极高要求的复杂项目

**两者可以共存。**

很多开发者（包括我）的做法是，用 GSD 做项目级别的规划和管理，用 Superpowers 做具体 feature 的实现。GSD 负责「做什么」和「按什么顺序做」，Superpowers 负责「怎么做得好」。

> 💡 **GSD 是项目经理，Superpowers 是高级工程师。** 一个管流程，一个管质量。

---

## 🌊 我的判断

到了 2026 年，AI 编程已经从「能不能用」变成了「怎么用好」。

Superpowers 和 GSD 代表了两种不同但互补的答案。

Superpowers 说，问题出在纪律。给 AI 装上 TDD、Code Review、Plan-before-code 这些工程实践，它就能产出 production-grade 的代码。

GSD 说，问题出在上下文。把大任务拆小，每个小任务在干净的窗口里做，状态通过文件系统传递，Agent 就不会「忘事」。

两个答案都对。

而且它们揭示了一个更大的趋势，Agent 框架正在重新发明「软件工程」。

TDD、Code Review、Spec-first、阶段门禁、职责分离……这些人类软件工程 30 年的积累，正在以 Markdown 文件的形式，注入到 AI Agent 的「基因」里。

计算机科学的历史就是这样。每当出现新的计算范式，我们都会把旧范式的最佳实践搬过来。从大型机到 PC，从 PC 到移动端，从移动端到云端。每次都是先「野蛮生长」，然后「引入纪律」。

AI 编程正在从野蛮生长阶段，进入引入纪律的阶段。

Superpowers 和 GSD，就是这个阶段的标志性产物。

以上，既然看到这里了，如果觉得不错，随手点个赞、在看、转发三连吧，如果想第一时间收到推送，也可以给我个星标⭐～

谢谢你看我的文章，我们，下次再见。

![](Agent与AIOS技术洞察10：Superpowers_和_GSD，两个让_AI_写代码不再「一锅粥」的框架，到底选哪个？_img_01.png)