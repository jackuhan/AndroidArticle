# RLHF 与偏好对齐

## 1. 经典 Pipeline

```text
Base LM -> SFT policy -> preference data -> Reward Model
                                      -> PPO/其他优化 -> aligned policy
```

Pretrain 学语言与知识，SFT 学按指令完成任务，Alignment 学多个可行答案中哪一个更符合偏好。

## 2. RLHF 的模型和目标

Reward Model 在 `(prompt, chosen, rejected)` 上学习排序，常见 Bradley-Terry 目标：

```text
L = -log sigmoid(r_chosen - r_rejected)
```

PPO 阶段至少涉及 policy/actor、reference policy、reward model、value/critic。采样 response 后计算 reward，并用 KL penalty 抑制 policy 偏离 reference 过远。显存和吞吐由模型副本、序列长度、rollout batch 和通信共同决定。

Reward hacking 的表现可能是迎合打分器、变长、套模板或绕过规则。要用独立人工集、事实性/安全性分项指标和 KL 轨迹监控，不能只追逐 RM 分数。

## 3. PPO 工程问题

- Advantage 用 value baseline/GAE 降低方差，需在偏差和方差之间取舍。
- KL 太小会破坏原能力，太大则 policy 学不到偏好；可用 target KL 或 early stop。
- Prompt 按难度、长度、失败样本和拒答样本分桶，避免简单样本主导梯度。
- checkpoint 要同时看独立偏好、事实性、拒答、安全、通用能力和成本。

## 4. 替代方案

| 方法 | 核心 | 优点 | 风险 |
|---|---|---|---|
| DPO | 直接用 chosen/rejected 优化 policy 与 reference 的相对 log-prob | 不需要在线 rollout/RM/PPO | 偏好数据质量决定结果，beta 敏感 |
| RLAIF | 用 AI/constitution 生成偏好 | 降低人工标注成本 | Judge 偏差会放大 |
| ReST/拒绝采样 | 生成候选、筛选高质量样本再 SFT | 链路容易调试 | 依赖筛选器，探索有限 |
| RRHF/排序方法 | 直接利用多回答排序/分数 | 训练链路短 | 排序噪声和长度偏差 |

没有稳定 RM、在线采样基础设施和强评测闭环时，DPO/高质量 SFT 往往更可控；需要持续探索复杂 reward 时再投入 PPO。

## 5. 数据和安全

偏好数据记录 prompt、候选回答、选择理由、标注者/模型版本、冲突标注和敏感标签。helpfulness 与 harmlessness 最好分开建模或分项打分，避免“为了安全全部拒答”。拒答质量要评估解释准确性、策略泄露和边界一致性。

## 面试追问与工程补充

> 本节按本文上下文模拟“面试官追问—候选人回答”，用于把原理连接到工程落地；不替换原有内容。

**问：本文知识点上线时最容易忽略什么？**

**答：** 先明确输入、输出、边界条件和非功能目标，再用可观测指标验证假设。围绕 Transformer、训练数据、对齐、RAG 与推理服务，补充可观测性、成本、数据安全和回滚策略。 任何优化都应配套基线、灰度、回滚和容量上限，避免只展示 happy path。

**问：出现线上异常如何定位？**

**答：** 按“现象→指标→日志/trace→最小复现→修复验证”推进；区分数据问题、配置问题、资源瓶颈和代码回归，记录时间窗口、版本、影响范围与 P50/P95/P99，必要时通过降级、限流或旁路止损。

**问：如何证明方案可靠而不是只会背概念？**

**答：** 设计可重复实验：固定版本和数据集，声明对照组、成功标准及误差范围；覆盖空输入、极端负载、超时、重试、部分失败、权限不足和升级回滚，并把结论沉淀为测试或运行手册。

**追问：哪些边界必须主动说明？**

**答：** 一致性与可用性取舍、资源和成本上限、兼容性、隐私/安全合规、故障恢复时间（RTO/RPO）以及尚未验证的假设；不把理论保证扩大到未覆盖的部署条件。

