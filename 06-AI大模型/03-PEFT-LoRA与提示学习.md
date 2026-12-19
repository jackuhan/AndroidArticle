# PEFT LoRA 与提示学习

## 1. 方法选择

| 方法 | 更新参数 | 成本 | 适合场景 | 风险 |
|---|---:|---:|---|---|
| Full Fine-tuning | 全量 | 最高 | 能力重塑、数据量大 | 遗忘、版本维护重 |
| Adapter | 插入小模块 | 低 | 多任务、多租户 | 模块组合复杂 |
| LoRA | 低秩增量矩阵 | 低 | 领域/任务适配 | rank、注入层敏感 |
| QLoRA | 量化基座 + LoRA | 更低 | 有限显存微调 | 量化误差和算子兼容 |
| Prompt/P-Tuning | 少量 prompt 参数 | 最低 | 输入格式稳定、任务窄 | 表达容量有限 |

PEFT 省下的是 trainable weight、gradient 和 optimizer state；activation、临时 buffer、通信和 checkpoint 仍需预算。

## 2. LoRA 原理和注入位置

```text
W = W0 + deltaW
deltaW = (alpha / r) * B * A
A in R^(r x in_features), B in R^(out_features x r)
```

冻结 `W0`，只训练低秩矩阵。通常令 `B=0`，训练开始时等价于基座。`r` 提升容量但增加参数和计算；`alpha/r` 控制更新幅度。Q、K、V、O、FFN 是否注入要由任务决定，不要把所有 Linear 注入当成默认最优。

LoRA 可以 merge 到基座减少推理模块开销，也可以保留 adapter 动态切换。合并前后应对固定输入比较 logits 和生成结果，检查 dtype、量化和权重命名。

## 3. QLoRA 与显存边界

QLoRA 通常组合 4-bit 基座、NF4/双重量化和 BF16 计算。它缩小权重驻留，不代表 activation、KV Cache 和临时 workspace 也变成 4-bit。序列长度、micro batch、gradient checkpointing、FlashAttention 和 optimizer offload 仍决定峰值显存。

```text
weights + gradients + optimizer states + activations + temporary buffers + communication
```

## 4. Prompting 的工程边界

Prompt 应明确角色、输入约束、证据边界、输出 schema、拒答条件和示例。Few-shot 要覆盖格式和边界；RAG prompt 不能替代召回和数据清洗。JSON 输出应使用 schema/grammar constrained decoding 或服务端校验重试，不能只写“必须是合法 JSON”。

## 5. PEFT 实验验收

至少对照 Base、Full/高容量适配和目标 PEFT。固定 tokenizer、模板、数据切分、训练 token 数和随机种子，观察领域提升与通用回归的 Pareto 前沿。记录 rank、alpha、target_modules、dropout、学习率、effective batch tokens、是否 merge、量化配置和 checkpoint 大小。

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

