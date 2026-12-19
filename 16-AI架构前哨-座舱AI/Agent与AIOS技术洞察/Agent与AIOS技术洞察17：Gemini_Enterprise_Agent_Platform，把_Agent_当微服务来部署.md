原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247484956&idx=1&sn=669bdcda4d85fafc073680b8d56a082f&chksm=f47f3a1ec308b308b1d5b925774543d0639097060c738235f50b18f2bd18ab02d9ac12d609fc

# Agent与AIOS技术洞察17：Gemini Enterprise Agent Platform，把 Agent 当微服务来部署

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-05-08 07:38

![封面图](Agent与AIOS技术洞察17：Gemini_Enterprise_Agent_Platform，把_Agent_当微服务来部署_img_05.jpg)


> 🏗️ 五种部署方式 · 全托管运行时 · Memory Bank 长期记忆 · Agent Identity 零信任

---

聊完 ADK 内部运行机制和 A2A/MCP 协议之后，有个问题一直没回答。

Agent 写完了，然后呢？

你在本地跑 `adk web` 调试得很顺畅，但要放到生产环境，面对的问题立刻变了。多少实例？怎么扩缩容？Session 怎么持久化？用户记忆怎么跨 Session 保留？Agent 的权限怎么管控？出了问题怎么排查？

这些问题对做过微服务的人来说很熟悉，但 Agent 有它自己的特殊性。

Google 的方案叫 **Gemini Enterprise Agent Platform**（之前叫 Vertex AI Agent Engine），它做的事情用一句话概括就是，**给 Agent 提供一套跟 Kubernetes + Istio + Redis 等价的基础设施**。

---

## 🗺️ 全景概览，四大能力域

![](Agent与AIOS技术洞察17：Gemini_Enterprise_Agent_Platform，把_Agent_当微服务来部署_img_01.png)

| 能力域 | 解决的问题 | 微服务类比 |
| --- | --- | --- |
| **Serverless Runtime** | 部署、扩缩容、零运维 | Cloud Run / K8s Deployment |
| **Context Management** | 对话状态 + 长期记忆 | Redis Session + 用户画像DB |
| **Quality Loop** | 持续评估和改进 | Prometheus + A/B Testing |
| **Secure Execution** | 沙箱执行代码、操作 GUI | gVisor / Firecracker |

> 💡 它不是一个框架（ADK 才是），它是一个**平台**。框架管你怎么写 Agent，平台管你怎么跑 Agent。就像 Spring Boot 是框架，Kubernetes 是平台。

---

## 🚀 Agent Runtime，五种部署姿势

Agent Runtime 是全托管的 Serverless 环境。你把 Agent 代码丢进去，它帮你处理扩缩容、负载均衡、健康检查。

### 五种部署方式

| 方式 | 适用场景 | 类比 |
| --- | --- | --- |
| **从 Agent 对象部署** | Colab/Notebook 交互开发 | docker run 快速验证 |
| **从源码部署** | CI/CD 流水线、Terraform | git push + Cloud Build |
| **从 Dockerfile 部署** | 需要自定义运行环境 | 自建 Docker 镜像 |
| **从 Container Image** | 需要控制构建过程 | 推送到 Artifact Registry |
| **从 Git 仓库部署** | 团队协作、版本控制 | GitHub Actions + Deploy |

```
# 最简单的部署方式 — 直接从代码对象上线
remote_agent = client.agent_engines.create(
    agent=local_agent,
    config={
        "min_instances": 1,
        "max_instances": 10,
        "resource_limits": {"cpu": "4", "memory": "8Gi"},
        "container_concurrency": 9,
    }
)
```

### 资源控制

跟 K8s 的 resource limits 异曲同工

- • `min_instances` — 最少保持几个实例（0-10），冷启动 vs 成本的 trade-off
- • `max_instances` — 最多能起多少实例（1-1000）
- • `resource_limits` — 单容器的 CPU/内存限制
- • `container_concurrency` — 每个容器的并发数（推荐 2*CPU+1）

> **反直觉的点**，默认 `min_instances=1`，也就是永远有一个实例热着。这跟 Cloud Functions 的默认行为（scale to zero）不一样。Agent 场景下冷启动的延迟比省钱更重要。

### 框架不锁定

支持六种 Agent 框架直接部署

```
# ADK
requirements = ["google-cloud-aiplatform[agent_engines,adk]"]

# LangGraph  
requirements = ["google-cloud-aiplatform[agent_engines,langgraph]"]

# LangChain
requirements = ["google-cloud-aiplatform[agent_engines,langchain]"]

# A2A
requirements = ["google-cloud-aiplatform[agent_engines]", "google-adk[a2a]"]

# AG2 (AutoGen 2.0)
requirements = ["google-cloud-aiplatform[agent_engines,ag2]"]

# LlamaIndex
requirements = ["google-cloud-aiplatform[agent_engines,llama_index]"]
```

不管你用什么框架写 Agent，都能跑在同一个平台上。这跟 K8s 不管你用什么语言写服务一样。

---

## 🧠 Memory Bank，Agent 的长期记忆

![](Agent与AIOS技术洞察17：Gemini_Enterprise_Agent_Platform，把_Agent_当微服务来部署_img_02.png)

这可能是整个平台里最有意思的组件。

传统 Web 应用有 Session（短期状态）+ 数据库（长期状态）。Agent 世界也需要这两层，但更复杂，因为 Agent 需要**理解和提炼**信息，而不只是存取。

### Sessions vs Memory Bank

| 维度 | Sessions | Memory Bank |
| --- | --- | --- |
| **生命周期** | 单次对话 | 跨所有对话 |
| **数据类型** | 完整消息序列 | 提炼后的 facts |
| **类比** | RAM / L1 Cache | 用户画像 DB |
| **访问模式** | 按时间顺序读取 | 相似度检索 |
| **管理方式** | 自动管理 | LLM 提炼 + 自动过期 |

### Memory Bank 的核心能力

**1. Memory Generation（记忆生成）**

不是简单的「把聊天记录存起来」，而是用 LLM 从对话中**提取最有价值的信息**

```
{
  "scope": {
    "agent_name": "My Agent",
    "user": "user-123"
  },
  "fact": "用户偏好使用 Python，主要做后端开发，关注性能优化"
}
```

**2. Memory Consolidation（记忆整合）**

新记忆会跟已有记忆**合并去重**。不是简单的 append，是 LLM 驱动的智能整合。

举个例子，如果之前记住了「用户喜欢 Java」，后来用户说「最近转到 Python 了」，consolidation 会把这两条合并成「用户之前用 Java，现在主要用 Python」。

**3. Similarity Search（相似度检索）**

检索不是按 key 精确匹配，是语义相似度搜索。Agent 问「这个用户的技术偏好是什么」，Memory Bank 返回语义最相关的记忆。

**4. Memory TTL（自动过期）**

记忆有保质期。设了 TTL 后过期的记忆自动删除。防止过时信息误导 Agent。

**5. Memory Revisions（记忆版本）**

每次 consolidation 都生成一个 revision。你能看到一条记忆是怎么随时间演变的。

> **这跟 OS 虚拟内存的类比**，Sessions = RAM（快速、临时、有大小限制），Memory Bank = 文件系统（持久、大容量、可搜索）。Memory Generation = page swap out（从 RAM 写入磁盘），Retrieval = page fault handler（从磁盘加载到 RAM）。consolidation = 磁盘碎片整理。

### 安全风险，Memory Poisoning

一个严肃的安全问题。如果攻击者通过 Prompt Injection 让 Agent「记住」了虚假信息，这些有毒记忆会在未来的 Session 中持续生效。

Google 的应对方案

- • **Model Armor** → 检查写入 Memory Bank 的内容
- • **对抗测试** → 红队模拟 prompt injection 攻击
- • **沙箱执行** → Agent 操作关键系统时隔离 + 人工审核

---

## 🔐 Agent Identity，给 Agent 发身份证

![](Agent与AIOS技术洞察17：Gemini_Enterprise_Agent_Platform，把_Agent_当微服务来部署_img_03.png)

当你有几十个 Agent 在生产环境运行，一个关键问题出现了。

**这个 Agent 是谁？它有权限做什么？**

传统微服务用 Service Account + IAM Role。Agent Platform 在这基础上做了扩展。

### Agent Identity 的设计

每个部署的 Agent 有独立的 IAM 身份，格式遵循 SPIFFE 标准

```
spiffe://project-id.svc.id.goog/agent/agent-name
```

你可以给每个 Agent 精细的权限控制

- • Agent A 只能读 BigQuery 的某个 dataset
- • Agent B 可以调 Cloud SQL 但不能删数据
- • Agent C 可以访问 Secret Manager 的特定 secret

### Secret 管理

Agent 的敏感配置（API Key、数据库密码）走 Secret Manager

```
env_vars = {
    "DB_PASSWORD": {"secret": "my-db-secret", "version": "latest"},
    "API_KEY": {"secret": "external-api-key", "version": "3"},
}
```

部署时由 Platform Service Agent 拉取 secret，运行时由 Agent 自己的 Identity 访问。两层权限隔离。

### Agent Gateway（零信任网关）

Agent 之间的通信走 Agent Gateway，做的事跟 Istio Service Mesh 一样

- • mTLS 加密所有 Agent 间通信
- • 基于 Identity 的访问控制
- • 流量审计和日志
- • 限流和熔断

---

## 📊 可观测性，出了问题怎么查

三件套 → Tracing + Logging + Monitoring

### Cloud Trace

跟踪 Agent 的每一次推理链路。一个用户请求进来，经过了哪些 LLM 调用、Tool 调用、子 Agent 调用，每步花了多少时间。

比 HTTP API 的 tracing 复杂在哪？Agent 的调用链是**动态生成的**。传统微服务的调用图是固定的（A → B → C），Agent 的调用图取决于 LLM 的实时决策。

### Cloud Logging

结构化日志，包含

- • Agent 的输入输出
- • Tool 调用的参数和返回值
- • State 变更记录
- • Error 和 Exception 详情

### Monitoring + Alerting

内置指标 + 自定义指标。支持设告警

- • 响应延迟 P99 超过阈值
- • Tool 调用失败率突增
- • Token 消耗异常
- • 内存使用接近上限

---

## 🔄 持续改进循环

### Example Store

存储「好的输入输出对」作为 few-shot examples。Agent 表现好的案例自动沉淀，变成未来的参考。

### Evaluation Service

自动评估 Agent 质量

- • **Auto SxS（Side-by-Side）** → 两个版本的 Agent 处理相同请求，自动比较哪个更好
- • **评估维度** → 准确性、相关性、安全性、延迟
- • **数据飞轮** → 评估结果反馈到训练数据 → 微调模型 → 新版本部署 → 再评估

> 💡 这形成了一个完整的 CI/CD for AI → 代码变更 → 部署 → 自动评估 → 比较 → 决定是否 roll forward 还是 rollback。跟传统的金丝雀发布 + 指标看板一个思路。

---

## 🎯 架构师视角，Agent 生产化的五个核心挑战

写代码只是 10% 的工作量。把 Agent 推到生产，真正要解决的是这五个问题

| 挑战 | Vertex AI 的解法 | 传统微服务的等价物 |
| --- | --- | --- |
| **弹性伸缩** | Serverless Runtime + auto-scale | K8s HPA + Cloud Run |
| **状态管理** | Sessions + Memory Bank | Redis + PostgreSQL |
| **身份认证** | Agent Identity (SPIFFE) + Gateway | Istio + OIDC |
| **可观测性** | Trace + Log + Monitor | Jaeger + ELK + Prometheus |
| **质量保障** | Example Store + Eval Service | A/B Test + Feature Flag |

跟传统基础设施相比，Agent 平台多出来的独特能力

1. 1. **LLM 驱动的记忆管理** — 不是简单的 CRUD，是智能提炼和整合
2. 2. **动态调用链追踪** — 调用图不是固定的，每次可能不一样
3. 3. **Prompt Injection 防护** — 一种全新的攻击面，传统服务没有
4. 4. **多框架兼容** — 同一个平台跑 ADK + LangGraph + AG2

---

## 🔮 判断和趋势

**1. Agent Platform 会成为新一代 PaaS**

就像 Heroku → Cloud Run 的演进。以后「部署一个 Agent」会跟「部署一个 API」一样简单。

**2. Memory Bank 模式会标准化**

现在每家都有自己的记忆方案（OpenAI Memory、Claude Memory），但 Vertex AI 的 Memory Bank 是目前设计最完整的。预计会成为行业参考。

**3. Agent Identity 将催生新的安全品类**

当 Agent 可以代替人执行操作时，「这个 Agent 有没有权限做这件事」变成一个必须回答的问题。Agent IAM 会成为标配。

**4. 评估和改进会是最大的护城河**

模型能力大家都能调用，部署平台可以自建。但持续的数据飞轮（用户反馈 → 评估 → 改进 → 部署）是累积优势。Google 在这块布局最深。

---

以上，既然看到这里了，说明你在认真思考 Agent 的生产化路径。

坦率的讲，大部分人还停留在「Agent 能跑起来就行」的阶段。但真正的价值在于可靠地运行、持续地改进、安全地协作。这才是 Vertex AI Agent Platform 要解决的问题。

它不酷，但它是 Agent 从玩具变成基础设施的关键一步。

![](Agent与AIOS技术洞察17：Gemini_Enterprise_Agent_Platform，把_Agent_当微服务来部署_img_04.png)

拆开 Google ADK，里面是一个微型操作系统拆开 Google ADK，里面是一个微型操作系统A2A 和 MCP，Agent 世界的 TCP/IP 和 POSIX