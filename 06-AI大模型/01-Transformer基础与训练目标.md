# Transformer 基础与训练目标

## 1. 用 attention mask 区分三类架构

| 架构 | 可见性 | 训练目标 | 适合任务 | 工程取舍 |
|---|---|---|---|---|
| Encoder-only | 输入 token 双向可见 | Masked LM/判别式目标 | 分类、抽取、Embedding、Reranker | 理解强，原生生成弱 |
| Causal Decoder | 只能看当前位置左侧 token | Next Token Prediction | 对话、代码、长文本生成 | 预训练和生成路径一致，吞吐好 |
| Prefix/Encoder-Decoder | Prefix 双向，生成区因果；或 encoder 双向、decoder 因果 | Span denoise/Seq2Seq | 条件生成、摘要、翻译 | 条件建模强，但路径更复杂 |

面试中不要只说“Decoder 适合生成”。真正的差异是 attention mask、训练目标和推理时是否复用同一概率分解。Causal LM 的目标是 `-sum log p(x_t | x_<t)`；训练时 teacher forcing 可以并行计算，推理时才逐 token 解码。

## 2. Transformer block 的关键选择

### 2.1 Pre-LN、Post-LN、RMSNorm

LayerNorm：

```text
mu = mean(x)
sigma2 = mean((x - mu)^2)
LN(x) = gamma * (x - mu) / sqrt(sigma2 + eps) + beta
```

RMSNorm 去掉均值中心化，只按均方根缩放：

```text
RMSNorm(x) = gamma * x / sqrt(mean(x^2) + eps)
```

RMSNorm 少一次均值统计和减法，通常更适合大模型 kernel 融合；代价是它不显式消除均值偏移。Pre-LN 把归一化放在子层之前，梯度路径更稳定；Post-LN 对初始化、warmup 和学习率更敏感。DeepNorm 的重点是配合残差缩放和归一化重新设定深度增长规律，不是简单换一个 LayerNorm 位置。

### 2.2 激活函数、FFN 和位置编码

传统 FFN 为 `W2 * GELU(W1*x)`。SwiGLU/GeGLU 用门控支路调节通道，通常在相同预算下效果更好，但中间维度必须重新配平。比较模型结构时要同时核对 `hidden_size`、`intermediate_size`、层数和词表，不能只看激活函数名称。

绝对位置编码把位置向量加到 token 表示；RoPE 将位置编码进 Q/K 的相对旋转；ALiBi 用距离相关的 attention bias。上下文长度受训练分布、位置外推误差、KV Cache 显存、Attention 复杂度和长文本数据质量共同约束。扩展长度要用长文本困惑度和中间位置检索验证，而不是只改 `max_position_embeddings`。

## 3. Attention 升级的核心是带宽和 KV Cache

标准 MHA 每个 head 都有独立 Q/K/V，生成阶段缓存的 K/V 规模约为：

```text
KV bytes ~= 2 * layers * sequence_length * kv_heads * head_dim * bytes_per_element * batch
```

MQA 让所有 query heads 共享 K/V，GQA 则把 K/V heads 分成少量组，在质量与 KV Cache 之间折中。它们主要改善 decode 阶段的内存带宽和 cache 体积，对 prefill 的二次复杂度帮助有限。FlashAttention 通过 tiling、SRAM 复用、在线 softmax 和 kernel fusion 避免显式物化 `N x N` 矩阵，重点收益是 HBM 读写减少，不是把数学复杂度变成线性。

## 4. 损失函数的工程含义

- Cross Entropy 是分类和语言模型的负对数似然；logits 要用稳定版 log-sum-exp，不能直接计算大值 `exp`。
- KL Divergence 衡量两个分布的方向性差异，蒸馏和 RLHF 的 reference policy 约束常用；`KL(P||Q)` 与 `KL(Q||P)` 不等价。
- 多任务 loss 先检查数值尺度、梯度范数和采样比例，再考虑 loss weighting、uncertainty weighting 或 gradient normalization。
- 对比学习通常是 `softmax(sim(q,d)/temperature)` 后做 Cross Entropy。batch 内负样本省标注成本，但任务混杂时模型可能利用 prompt 模板作弊，应按任务分桶。

## 5. 解码与复读机问题

Greedy/低温度提升确定性但容易重复；Beam Search 适合有限候选的条件生成，开放式对话可能放大模板；Top-k 固定候选数，Top-p 按累计概率截断。`temperature` 只改变分布尖锐程度，`repetition_penalty` 和 `no_repeat_ngram_size` 不能修复训练数据偏差。

出现复读时按优先级排查：训练集重复率和异常模板 -> label mask -> 解码参数 -> 长上下文位置外推 -> 生成后过滤。训练侧可加入 unlikelihood 目标；推理侧要联合看重复率、distinct-n、事实性和任务成功率。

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

