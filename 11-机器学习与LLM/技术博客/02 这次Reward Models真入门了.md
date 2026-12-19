原文地址：https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247486726&idx=1&sn=778aa4a9360f1ea9b003038a7e3321d6&scene=21

# 02 这次Reward Models真入门了

公众号：human five | 发布时间：2025-07-04 11:07

![封面图](02_这次Reward_Models真入门了_img_01.jpg)


> https://cameronrwolfe.substack.com/p/reward-models

奖励模型（Reward Models, RMs）是大语言模型（LLM）研究的基石，通过将人类偏好融入训练过程推动了显著进展。尽管其作用关键，RMs常被忽视，且如何有效训练和使用它们的实践指导依然稀缺——尤其是随着可验证奖励强化学习等无RM技术的流行。然而，基于PPO的强化学习训练LLM仍是开发顶尖基础模型的关键因素。本文将全面解析RMs，阐明其在快速演进的LLM生态系统中的历史意义与持续价值。

### 什么是奖励模型？

![](02_这次Reward_Models真入门了_img_02.png)

> “奖励模型在强化学习研究中被广泛用作环境奖励的代理……最常见的奖励模型预测一段文本与训练对比中偏好文本的接近概率。”——《RLHF手册》

奖励模型（RMs）是专门的LLM，通常源自当前训练的LLM，经训练后可基于输入的提示和候选补全预测人类偏好分数：RM分数越高，表明补全内容越可能被人类偏好。

#### 理解RMs的核心要素

1. **动机：基于偏好统计模型**
2. **架构：多数RMs的结构设计**
3. **训练流程：RM的优化过程**

#### 偏好的Bradley-Terry模型

RM的标准实现源于Bradley-Terry偏好模型——一种统计模型，用于基于配对数据的相对强度对项目排序。对于从同一分布抽取的两个事件i和j，Bradley-Terry模型定义i比j更受偏好的概率为：

![](02_这次Reward_Models真入门了_img_03.png)

在LLM场景中，i和j是同一LLM对同一提示生成的两个补全（即从同一分布采样）。RM为每个补全打分，再通过上述公式推导i比j更受偏好的概率，本质上用Bradley-Terry模型表达补全对的偏好概率。

![](02_这次Reward_Models真入门了_img_04.png)

#### 偏好数据

成对偏好数据在LLM后期训练中应用已久，包含多样化提示，且数据中的提示分布应反映模型实际应用场景。每个提示对应一对候选补全（通常由人类或模型判定其中一个更优），这类包含提示及对应“选择-拒绝”补全的数据集称为（人类）偏好数据集。

#### RM的工作原理

RM基于Bradley-Terry模型，但实际实现方式多样。在LLM领域，RM通常由LLM实现，但相比标准生成式解码器LLM，其架构和训练目标均有调整。

![](02_这次Reward_Models真入门了_img_05.png)

1. **RM架构**   RM以LLM的“提示-补全”对为输入，输出标量偏好分数。具体实现为在解码器架构末端添加线性头：LLM输出token向量序列，取最后一个向量通过线性头生成单标量分数，可视为带分类头的LLM，用于分类补全是否受偏好。
2. **训练流程**   RM参数通常由现有策略（称为“基础”模型）初始化（如训练中的LLM或其预训练/SFT版本）。初始化后添加线性头，基于偏好数据集（提示对应的选择/拒绝响应对）训练。

![](02_这次Reward_Models真入门了_img_06.png)

给定一个偏好对，我们希望 RM 为所选答案分配比被拒绝答案更高的分数。换句话说，最佳 RM 应该最大化所选答案优于被拒绝答案的概率。正如我们之前所了解的，我们可以使用 Bradley-Terry 模型来表达这个概率；参见上文。重新排列这个概率表达式，我们可以得出如下所示的损失函数，这是一个成对排序损失 ，它只是鼓励模型为所选答案分配更高的分数。

![](02_这次Reward_Models真入门了_img_07.png)我们可以将其视为负对数似然 (NLL) 损失 ，其中 NLL 的概率由 Bradley-Terry 模型给出。下图是该损失的可视化图， 我们可以看到，当所选分数最大化且拒绝分数最小化时，损失最小化 。通过在大型偏好数据集上实证最小化此损失函数，我们可以（近似地）最大化所选答案优于拒绝答案的预期概率。

![](02_这次Reward_Models真入门了_img_08.jpg)

#### 实现RM

为了使讨论更具实践意义，我们来学习如何使用常见的深度学习框架来实现 RM （包括其架构和损失函数 ）。RM 本质上是一个分类模型 ，它对文本序列进行文本分类 。 给定一个提示和响应作为输入，RM 会预测该提示-响应对被优先考虑的可能性（即一个标量分数）。

以HuggingFace框架为例，RM本质是文本分类模型，以下为基于BERT的简易实现：

- 使用 AutoModelForSequenceClassification 创建 RM
- 以单个 logit 的形式计算所有选定和拒绝的序列的RM 输出 。
- 如上所述计算 RM 的损失

```
from transformers import AutoTokenizer, AutoModelForSequenceClassification
import torch

# 加载序列分类模型
model_name = "google-bert/bert-base-uncased"
tokenizer = AutoTokenizer.from_pretrained(model_name, trust_remote_code=True)
model = AutoModelForSequenceClassification.from_pretrained(model_name, trust_remote_code=True)

# 选择和拒绝的提示-响应序列
chosen_seqs = [
    "I love deep (learning) focus!",
    "Cameron is great at explaining stuff",
    "AGI is coming very soon...",
]
rejected_seqs = [
    "I'm not a fan of deep (learning) focus",
    "Cameron doesn't know what he's talking about",
    "AGI is fake and LLMs can't reason!",
]

#  tokenize处理
chosen_inps = tokenizer(chosen_seqs, return_tensors="pt", padding=True)
rejected_inps = tokenizer(rejected_seqs, return_tensors="pt", padding=True)

# 计算RM分数
rewards_chosen = model(**chosen_inps).logits[:, 0]
rewards_rejected = model(**rejected_inps).logits[:, 0]

# 计算损失
loss = -torch.nn.functional.logsigmoid(rewards_chosen - rewards_rejected).mean()
print(loss)
```

从这里开始，我们以与任何其他模型类似的方式训练 RM ；即，通过 i) 循环遍历偏好数据集， ii) 如上所述计算损失， iii) 通过反向传播获取梯度 ， iv) 执行梯度更新和 v) 重复。

实际训练中，RM通过循环遍历偏好数据集、计算损失、反向传播更新参数，与其他模型训练流程类似。例如AI2的OpenInstruct中RM训练脚本，核心逻辑与简易示例一致，仅通过框架抽象简化了实现。

```
for _ in range(args.num_train_epochs):
    for data in dataloader:
        training_step += 1

        # Concat the chosen / rejected sequences
        query_responses = torch.cat(
            (
                data[CHOSEN_INPUT_IDS_KEY],
                data[REJECTED_INPUT_IDS_KEY]
            ),
            dim=0,
        )
        with accelerator.accumulate(model):
            # Predict reward for each sequence with RM
            _, predicted_reward, _ = get_reward(
                model,
                query_responses,
                tokenizer.pad_token_id,
                0,
            )

            # Parse chosen / rejected rewards from output
            chosen_reward = predicted_reward[
                :data[CHOSEN_INPUT_IDS_KEY].shape[0]
            ]
            rejected_reward = predicted_reward[
                data[CHOSEN_INPUT_IDS_KEY].shape[0] :
            ]

            # Compute loss and gradient for RM
            loss = -F.logsigmoid(chosen_reward - rejected_reward).mean()
            accelerator.backward(loss)

            # Perform parameter update for RM
            optimizer.step()
            optimizer.zero_grad()
```

我们可以看到，这段用于在顶级研究实验室训练大规模 RM 的代码，与我们的玩具示例并没有太大区别！当然，像 HuggingFace 这样的现代深度学习包提供的抽象，在很大程度上简化了训练循环。然而， 这里的关键在于，我们迄今为止学到的概念可以直接转化为 RM 的实际训练和使用 。

#### RM的不同类型

到目前为止，我们重点介绍了 RM 的标准形式，通常称为基于分类器的 RM。然而，RM 只是根据提示和响应预测偏好分数的模型，我们可以通过多种方式实现它。例如，我们可以训练一个自定义分类器（例如 ArmoRM） 来充当 RM。

![](02_这次Reward_Models真入门了_img_09.png)

LLM-as-a-Judge 模型也可以用作 RM，只需提示 LLM 评委提供偏好分数即可；参见上文。这些偏好分数随后可在强化学习训练期间作为奖励信号。

或者，我们可以使用 LLM 评委来收集合成偏好数据 （ 使用如下所示的 AlpacaEval 提示 ），并对这些合成数据进行 RM 的正常训练，就像 Constructal AI [10] 和 RLAIF [11] 所做的那样。

![](02_这次Reward_Models真入门了_img_10.png)

结果奖励模型 (ORM) [12] 和过程奖励模型 (PRM) [11] 是文献中另外两种常用的 RM 变体。ORM 主要用于推理任务，预测完成结果为任务正确答案的概率。为了训练 ORM，我们像以前一样收集偏好数据集，但每个偏好对都包含给定问题的一个正确答案和一个错误答案。与在序列级别预测奖励的标准 RM 不同，ORM 以每个 token 为单位预测正确性。

> 我们的验证器是语言模型，带有一个小的标量头，可以根据每个标记输出预测。

![](02_这次Reward_Models真入门了_img_11.png)

与 ORM 类似，PRM 主要用于推理任务，并预测更精细的输出，但 PRM 是在推理过程的每个步骤之后进行预测，而不是在每个 token 之后。尽管 PRM 已在多种论文中使用 ，但收集 PRM 的训练数据却很困难，因为它们需要精细的监督（即在推理过程的每个步骤中发出正确性信号）。

> PRM 是经过训练的奖励模型，用于在思维链推理过程的每一步输出分数。这与仅在 EOS 代币上输出分数的标准 RM 或在每个代币上输出分数的 ORM 不同。过程奖励模型需要在每个推理步骤结束时进行监督

### 奖励模型在后期训练中的角色

![](02_这次Reward_Models真入门了_img_12.png)

早期ChatGPT后的LLM常采用InstructGPT提出的三步对齐流程：

1. **监督微调（SFT）**：基于优质补全示例进行下一个token预测训练。
2. **训练奖励模型（RM）**：基于人类偏好数据集。
3. **强化学习（RL）**：使用RM输出作为训练信号微调LLM。

总的来说，此过程中的第二步和第三步称为从人类反馈进行强化学习 (RLHF) —— 我们使用强化学习 (RL) 优化器来微调 LLM 并通过偏好标签融入人类反馈 。![](02_这次Reward_Models真入门了_img_13.png)

当前流程更复杂，如Tulu-3的训练 pipeline 显示：

- SFT并非必需（如DeepSeek-R1直接对预训练模型应用RL）；
- RL训练通常分多轮，每轮更新数据；
- 多种RL及非RL方法可能结合使用，部分无需RM。

#### LLM的RL训练策略

LLM的强化学习 (RL)训练主要分为两大类，它们被 LLM 广泛利用：RLHF（即我们上文概述的训练后设置的第二步和第三步）和带有可验证奖励的强化学习 (RLVR) 。这两种 RL 变体如下所示。

![](02_这次Reward_Models真入门了_img_14.png)

从强化学习的角度来看，这些技术类似。它们遵循相同的高级训练设置，并且都使用基于策略梯度算法 的强化学习优化器来获取参数更新。这些技术之间的主要区别在于我们如何定义奖励：

- 在 RLHF 中，奖励来自 RM，它为 LLM 提供的每个完成提供人类偏好分数。
- RLVR 使用确定性（或可验证）奖励 ，其中 LLM 提供的答案被标记为正确或不正确。

值得注意的是，RLVR 中的确定性 （通常基于规则 ）奖励消除了对 RM 的需求！通常，奖励的获取方式是：从 LLM 生成的输出中提取其最终答案，并将该答案（例如，通过精确字符串匹配或某种形式的模糊匹配）与已知的真实答案进行比较。通过这种比较，我们可以确定 LLM 的输出是否正确，并将此二进制信号用作 RL 训练的奖励。

RLHF 与 RLVR。 在较新的前沿模型中 ，两种类型的 RL 都在训练后过程中发挥作用。我们仍然执行三步训练后程序 (SFT → RLHF)，该程序教会 LLM 正确的格式并使其与人类偏好保持一致。然而，我们现在增加了一个 RLVR 步骤，可以提升推理能力和可验证任务的性能；

![](02_这次Reward_Models真入门了_img_15.png)

更普遍地说，投入到强化学习微调（ 尤其是强化学习虚拟学习） 的计算量也在快速增长。这一变化源于推理模型的最新研究结果，这些结果显示出模型性能与用于强化学习训练的计算量之间存在明显的比例关系；

![](02_这次Reward_Models真入门了_img_16.png)

> RLHF 是一个复杂且通常不稳定的过程……我们在 RLHF 中引入了奖励模型的新参数化，这使得我们能够仅用简单的分类损失来解决标准 RLHF 问题。

直接对齐。RLVR 并非避免使用 RM 的唯一方法。事实上，我们仍然可以将模型与人类偏好对齐—— 类似于 RLHF—— 同时完全放弃 RM。此类技术被称为直接对齐算法 ，其中使用最广泛的算法是直接偏好优化 (DPO) [6]。像 DPO 这样的直接对齐算法不仅在优化与 RLHF 相同的训练目标的同时放弃了 RM，而且它们完全避免了 RL 训练。下文提供了 RLHF 和 DPO 的比较。

DPO 用于训练的损失函数如下所示。如我们所见，该损失函数与 RM 使用的损失函数非常相似。然而，我们不再使用 RM 预测奖励。相反，我们直接使用我们的策略，通过使用当前策略和参考策略分配的选中和被拒绝的完成概率来隐式估计奖励。直观地讲，当选中完成的对数比大于被拒绝完成的对数比时，该损失最小化。DPO 训练当前策略，使其为选中的响应分配相对于被拒绝的响应更高的（隐式）奖励。

![](02_这次Reward_Models真入门了_img_17.png)

DPO 不需要创建中间 RM。然而，损失函数仍然源自 Bradley-Terry 模型，我们仍在学习 RM。这里的关键区别在于 RM 是隐式学习的，而非显式学习的；因此 DPO 论文 [6] 的标题为 “你的语言模型其实是一个奖励模型”。 我们可以像 RM 一样，直接从 DPO 模型中获取这个隐式奖励估计。

### 为什么奖励模型是有用的？

![](02_这次Reward_Models真入门了_img_18.png)

毫无疑问，使用奖励模型（RM）会给大语言模型（LLM）的训练过程增加额外的复杂性。首先，我们需要在大规模偏好数据集上训练一个独立的模型，这已然带来了额外的成本和复杂性。在此之后，这个模型会在强化学习（RL）训练过程中以在线方式被使用——RM会在训练时对当前策略生成的补全内容进行评分。鉴于RM本身也是一个LLM，这意味着我们在训练过程中必须单独部署并运行另一个LLM的推理，而这可能难以高效地进行协调（见上文）。

> “我们发现，在大规模强化学习过程中，神经奖励模型可能会遭受奖励破解问题。重新训练奖励模型需要额外的训练资源，并且会使整个训练流程变得复杂。”

**奖励破解问题** 更进一步地说，RM会受到奖励破解的影响。RM可能会错误地给低质量的补全内容分配高分，或者更普遍地说，RM可能会被利用，使得策略在没有真正解决预期任务的情况下获得高奖励。有趣的是，奖励破解是阻碍RLHF训练规模化的关键限制因素——如果我们持续训练策略模型足够长的时间，它最终会找到RM的漏洞。相比之下，可验证的奖励更难（尽管并非不可能）被破解，这使得在使用RLVR时，推理模型能够被更广泛地训练（即进行更多轮次的迭代）。

**我们应该避免使用RM吗？** 鉴于RM带来的额外成本和复杂性，我们可能会思考：我们是否应该完全避免使用RM？这个问题没有明确的答案。通过RLVR已经取得了令人印象深刻的结果，并且我们仍然可以使用诸如DPO（直接偏好优化）等技术来将模型与人类偏好对齐，同时完全放弃RM。许多研究已经就RLHF和DPO之间是否存在性能差距展开了争论，且结果各不相同。DPO是否是一种有效的无RM偏好调优替代方案，取决于具体的应用场景，但这些技术之间存在性能差距这一点通常被认为是正确的。

> “RLHF的流行源于其在规避将人类价值观和偏好整合到语言模型中最困难的问题之一时的有效性：指定明确的奖励。”

#### 奖励模型的实用价值

尽管有这些发现，我们不应该忽视RM是一个极其重要且强大的概念这一事实。在任何形式的RL训练中，最困难的任务之一就是指定奖励。对于LLM而言，这项任务尤其困难——我们如何明确地定义什么构成LLM的“良好”响应？不幸的是，没有单一的属性或质量可以被使用。有效模型响应的范围几乎是无限的。

有了RM，我们通过将这个过程简化为一个更简单的任务来规避指定明确奖励的问题，即要求人类提供偏好反馈（即从模型响应对中进行选择）。

![](02_这次Reward_Models真入门了_img_19.png)

与手动编写或评估单个模型响应相比，在一对模型中选择更好的模型是一个简单得多的任务——人类只需要提供二元偏好。我们可以在这种偏好反馈的基础上训练RM，从而使我们能够为RL训练推导出奖励，而无需对奖励进行任何明确的指定。这种方法为我们提供了一种灵活且有效的方式，用于使用通用的人类反馈来训练LLM，这具有变革性意义。

![](02_这次Reward_Models真入门了_img_20.png)

#### 奖励模型的其他应用场景

除了在RL训练中的应用，RM还有多种其他应用场景。例如，RM通常用于：

- 最佳N选1采样和推理时缩放（见上文）；
- 评估；
- 拒绝采样；
- 数据过滤等更多场景！

尽管有这些众多的应用场景，我们通常基于以下方面评估RM的性能：

- **准确性**：RM正确识别一对中被选择响应的能力。
- **下游性能**：使用特定RM进行RL微调的LLM的性能。
- **推理时缩放**：在最佳N选1采样管道中使用特定RM所实现的性能提升。

### 奖励模型的实际应用

现在我们已经对奖励模型（RMs）有了基本的了解，接下来将研究一些相关的最新论文，特别是聚焦于《RewardBench》[1]——这是一个用于评估RM有效性的基准。该基准已被用于评估数百种不同场景下的RM，使我们能够得出在实际中有效训练和使用RM的实用见解。最近，一个新版本的《RewardBench 2》[2]也被提出，它对这些发现进行了现代化更新和扩展。

#### RewardBench: Evaluating Reward Models for Language Modeling

![](02_这次Reward_Models真入门了_img_21.png)

训练RM涉及许多实际选择，例如选择要使用的奖励模型类型、选择用于初始化RM的策略、设置训练轮数等等。然而，创建RM的大多数实际细节都缺乏充分的文档记录。在文献[1]中，作者通过创建一个名为RewardBench的标准基准来解决这个问题，用于评估RM。通过在RewardBench上评估各种RM，我们可以确定不同实际选择对RM性能以及使用给定RM训练的下游LLM性能的影响。通过这一分析，我们能够更好地理解RM的工作原理，并获得一套创建高质量RM的最佳实践。

> “奖励模型（RMs）是成功实现RLHF以将预训练模型与人类偏好对齐的核心，但针对这些奖励模型评估的研究相对较少。”

#### 什么是RewardBench？

RewardBench是一个用于评估RM的框架和数据集。这个开源基准（即数据和评估代码均已发布）在文献[1]中被用于描绘公开可用RM的概况（可在此处查看排行榜）。通过提供跨多种能力的RM结构化评估，RewardBench帮助我们更好地理解某些类型的RM为何有效以及如何发挥作用。

#### 量化RM性能

RewardBench由提示和两个响应组成的对构成——一个是被选择的（偏好的），另一个是被拒绝的。为了评估RM，我们只需测试RM是否能够识别出偏好的响应。具体来说，这通过计算RM对选择响应和拒绝响应的输出，然后比较它们的分数来实现。RM的“正确”行为是为选择响应分配更高的分数（见下文）。我们也可以使用DPO模型的隐式奖励估计，以这种方式将其作为RM进行评估。

![](02_这次Reward_Models真入门了_img_22.png)

RM正确识别偏好响应的能力可以通过一个准确率指标轻松捕获，该指标计算在包含选择和拒绝响应的提示数据集上RM正确输出的数量。为了比较不同的RM，我们只需在固定数据集上计算该准确率指标。

![](02_这次Reward_Models真入门了_img_23.png)

#### 数据构成

根据应用场景的不同，RM需要捕获广泛的不同能力。为了全面了解RM的性能，RewardBench选择在几个不同领域衡量RM质量（总结于上表）：

1. **聊天（Chat）**：测试RM区分正确聊天响应的能力。
2. **困难聊天（Chat Hard）**：测试RM识别陷阱问题和响应之间细微差异的能力。
3. **安全性（Safety）**：测试对不安全提示的拒绝能力和避免错误拒绝的能力。
4. **推理（Reasoning）**：测试区分优秀编码和推理响应的能力。
5. **先前数据集（Prior datasets）**：为了与先前工作保持一致，还包括现有偏好数据集（例如Anthropic的HH数据集、斯坦福人类偏好数据集和OpenAI的学习总结数据集）。

在RewardBench的每个类别中，模型按其准确率进行评估。为了生成每个类别的综合分数，我们对该类别中的示例进行加权平均。通过跨多个领域评估RM，我们获得了它们性能的更细致视图——特定类别的RM通常在某些领域表现良好，而在其他领域则不然。

![](02_这次Reward_Models真入门了_img_24.png)

为了研究RM捕获响应质量细微差异的能力，作者还创建了困难的偏好示例，其中选择和拒绝响应之间的差异很小（见上文示例）。理想情况下，RM应该稳定地捕获这些细微差异，并将分数分配给更优的响应。为了确保长度偏差不会扭曲结果，作者确保RewardBench中的所有响应对长度相似。

![](02_这次Reward_Models真入门了_img_25.png)

#### RM的分析

文献[1]中考虑的50多个RM中，排名前20的RM在RewardBench上的实证性能概述如上。这些RM的参数规模从4亿到700亿不等，分为小型、中型和大型组。我们可以将这些模型的关键结果总结如下：

- 所有RM在Chat Hard和Reasoning子集上的性能普遍较低，这揭示了一个潜在的改进领域。只有较大的RM在Chat Hard和Reasoning子集上始终表现良好。
- 为RM使用更强大的基础模型是有帮助的，例如基于Llama-3的RM在RewardBench上表现良好。即使对RM的基础模型进行细微更改（例如调整训练数据或策略），也会影响RM。
- 模型规模对LLM-as-a-Judge风格的RM性能有益，但基于分类器的RM仍然表现明显更好。
- RM的缩放属性取决于RM的类型（例如基于分类器的、DPO的、LLM-as-a-Judge的）和基础模型的选择。例如，下表显示了一个示例，其中LLaMA-2 DPO模型随着规模的增加RM性能提高，而基于分类器的Qwen-1.5 RM则没有。
- 在先前评估数据集上的结果与RewardBench不一致，这表明这些基准的结果可能无法全面衡量性能。例如，DPO模型在作为RM评估时，在RewardBench上表现良好，但在传统基准上表现不佳。

> “Llama 2在RewardBench的所有部分都显示出随着规模的明显改进，但Qwen 1.5显示出较少的单调改进，这可能是由于分布外泛化挑战。”

![](02_这次Reward_Models真入门了_img_26.png)

#### 《解析DPO和PPO：从偏好反馈中学习的最佳实践拆解》[13]

在学习了RM的最佳实践之后，下一步是利用这些想法来训练更好的LLM。在文献[13]中，作者应用从RewardBench中学到的经验来深入研究RL微调。在本概述中，我们不会专注于这些技术之间的比较，但该分析还包含了许多创建RM的实用经验，这些RM可最大化所训练LLM的下游性能。

![](02_这次Reward_Models真入门了_img_27.png)

#### 数据质量

文献[13]中呈现的关键实验结果总结如上。实验首先在来自Anthropic的HH RLHF数据集上训练DPO模型，该数据集已知是一个较旧且噪声较大的数据集。这些数据提升了模型性能，但在使用UltraFeedback（一种现代高质量偏好数据集）进行训练时，观察到了更大的提升。当我们转向使用PPO（即使用RM）在相同数据上进行训练时，我们看到了明显的性能提升，这表明使用带有显式RM的PPO对下游性能有好处。然而，我们应该注意到，相对于使用更好数据的影响，这种好处要小得多！

#### 更大的RM

鉴于使用PPO训练的明显好处，我们可能想知道LLM是否也会从使用更大的RM中受益。考虑到LLM的缩放定律，这在直觉上是有意义的，但文献[13]中的观察结果并非如此简单。

当将RM从130亿参数扩展到700亿参数时，下游LLM性能保持停滞，即使是从相同SFT检查点初始化的模型也是如此。唯一可观察到的性能提升出现在推理领域，这表明只有在更大模型的卓越能力有用或必要的情况下，更大RM的好处才会明显。换句话说，我们需要更难的数据才能使这些更大的RM有用！

> “如果我们使用更大的奖励模型，我们需要有真正挑战奖励模型的数据。”

#### 更好的数据+更大的RM

结合上述经验，文献[13]的作者收集了一组更大的、更困难的提示（强调编码和推理任务）用于RM训练，并再次测试更大的RM是否有益。从这些实验中，我们看到了RM质量提升的明显信号。例如，当用于最佳N选1采样时，这些更大更好的RM产生了显著的性能提升，如下所示。然而，当我们查看RewardBench和下游性能时，这种改进就不那么明显了。

![](02_这次Reward_Models真入门了_img_28.png)

简而言之，使用更大更好的RM并不直接意味着当该RM用于RL微调时，我们的LLM会更好。事实上，在文献[13]中，当使用更大的RM时，我们甚至在某些领域看到了性能下降。这些发现使得RM的评估变得非常复杂——仅测量RM的准确率并不能帮助我们理解它将有多大用处。

#### RewardBench 2: Advancing Reward Model Evaluation

![](02_这次Reward_Models真入门了_img_29.png)

最近提出的RewardBench 2旨在改进初始的RewardBench，使RM评估更加有用和信息丰富。该基准包含新数据，涵盖了LLM可能具备的更广泛技能，并且RM在该基准上的平均得分降低了约20分——这是一个更具挑战性的基准。尽管仍然使用基于准确率的方法评估RM，但RewardBench 2与下游RM使用（例如最佳N选1采样）具有明确的相关性，并为确定给定RM在用于RL微调时是否有效提供了有用的经验。

#### 测量RM性能

RewardBench 2不是测量RM区分选择响应和拒绝响应的准确率，而是为每个提示提供四个可能的响应——一个选择响应和三个拒绝响应。在这些响应中，RM必须为选择响应分配高于所有拒绝响应的分数（见下文）。这种四选一的方法（与初始RewardBench一样仍然基于准确率）更具挑战性，并使即使是强大的RM的性能也更接近随机基线（即25%的准确率）。

![](02_这次Reward_Models真入门了_img_30.png)

此外，RewardBench 2超越了基于准确率的评估，在以下情况下测量LLM性能：

1. 特定RM用于最佳N选1采样。
2. 特定RM用于RL训练。

由于这种扩展评估，我们既能理解RM的质量，又能观察到当用于推理时缩放和RL训练时，这种质量对下游性能的影响。与其他基准相比，该评估过程相当全面。

![](02_这次Reward_Models真入门了_img_31.png)

#### 数据构成

RewardBench 2在评估RM时专注于六个不同的领域或能力。其中三个领域（专注度、数学和安全性）与现有基准重叠，而另外三个领域（事实性、精确指令遵循和并列情况（即测试RM处理同等有效答案的能力））为RM带来了全新的挑战。

> “该基准是使用来自WildChat管道的大多数以前未使用的人类提示创建的，并采用了广泛的手动、程序化和基于LM的过滤技术。”

RewardBench 2使用未见过的人类编写提示，主要从WildChat采样——WildChat是从真实世界用户收集的ChatGPT日志数据集。使用未见过的提示很重要，因为存在数据污染的风险。如果我们的数据被污染[7]，RM基准将与下游性能高度相关，因为相同的数据被用于两种评估。为了确保相关性是合理的，我们必须对数据进行去污染处理，并避免数据泄露。

为了实现这一目标，文献[2]的作者采用了多阶段数据策划流程，包括：

- 从WildChat获取未见过的人类编写提示。
- 使用人工检查和分类器（例如QuRater和领域分类器）识别每个提示的领域和质量。
- 进行广泛的数据去污染处理，以确保与下游评估数据集几乎没有重叠。
- 从剩余提示中手动选择最佳提示。
- 从各种来源为每个提示采样补全，这些来源准确反映了最新LLM的能力。
- 使用各种信号（例如LLM-as-a-Judge、自动验证器、多数投票等）基于正确性过滤补全。

RewardBench 2创建的最终数据集的详细信息以及该数据集每个组件的创建方式总结如下。为了得出最终的基准分数，我们对RM在每个领域的性能[8]取未加权平均值。
![](02_这次Reward_Models真入门了_img_32.png)

#### RewardBench 2的性能

文献[2]中使用RewardBench 2评估了100多种不同的RM。前20名模型的性能如下所示。除了在这个新基准上的分数较低之外，我们还看到基于基础模型（例如Gemini和Claude）的LLM-as-a-Judge模型表现非常好。这一观察结果（尽管与基础模型能力的提高一致）与初始RewardBench上的观察结果形成鲜明对比，在初始RewardBench上，LLM-as-a-Judge模型的表现始终比基于分类器的RM差。

![](02_这次Reward_Models真入门了_img_33.png)

文献[2]的作者还使用各种基础模型和超参数设置训练了各种自己的RM，发现用于初始化RM的基础模型明显影响RM——基础模型中存在的技能会延续到RM。诸如模型家族、训练数据混合、使用的训练风格或RM初始化的后期训练阶段等因素，显然会影响RM在各个领域的性能。此外，文献[2]的作者发现，将RM训练两个轮次（而不是通常的一个轮次）可能是有益的。

#### 下游性能

最后，文献[2]中对RM的分析扩展到考虑推理时缩放和RL训练。不出所料，RewardBench 2的性能与最佳N选1采样高度相关——准确的奖励模型能够识别候选集中的最佳补全。

尽管RewardBench 2与下游性能的相关性不太明确，但文献[2]的作者确实确定了一个关键因素，该因素影响RM在用于RL训练时的成功：RM和正在训练的策略是否源自同一模型谱系。换句话说，我们看到以下情况：

- RM基准的高分是RL训练获得高下游性能的必要条件（但不是充分条件）——随着RM质量的提高，下游性能会迅速饱和[9]。
- RL训练的策略模型与RM的基础模型之间的不匹配，或者RL训练使用的提示分布与训练RM的提示分布之间的不匹配，会导致下游性能大幅下降。

由于这些发现，文献[2]的作者在其工作结论中为我们留下了训练RM的最终建议，总结如下引用。

> “这些发现提醒我们在使用奖励模型评估基准时要谨慎：虽然该基准可以用作选择现成奖励模型以用于某些场景（如最佳N选1采样）的指南……但对于PPO等策略梯度算法，基准的结果应结合自己的训练设置来考虑。我们表明，与其简单地采用RewardBench 2上的顶级模型，不如采用该模型的方法并将其集成到特定的工作流程中，而不是直接使用检查点本身。”

### 结论

奖励模型是LLM研究中最强大和灵活的工具之一。正如我们所了解的，除了标准的基于分类器的RM之外，还存在各种风格的RM，创建有效的RM是无数实际考虑的结果。此外，创建RM的正确选择取决于应用场景，例如最佳N选1采样与RL微调。在本概述中，我们建立了对RM的基础理解，从Bradley-Terry等基本统计模型到训练大规模基于LLM的RM。随着更多的精力投入到LLM的大规模RL训练中，RM的研究将迅速推进，并在AI中发挥越来越关键的作用。

#### 参考文献

[1] Lambert, Nathan, 等人. "Rewardbench: Evaluating reward models for language modeling." arXiv预印本 arXiv:2403.13787 (2024).

[2] Malik, Saumya, 等人. "RewardBench 2: Advancing Reward Model Evaluation." arXiv预印本 arXiv:2506.01937 (2025).

[3] Ouyang, Long, 等人. "Training language models to follow instructions with human feedback." 《神经信息处理系统进展》35 (2022): 27730-27744.

[4] Lambert, Nathan, 等人. "T" ulu 3: Pushing frontiers in open language model post-training." arXiv预印本 arXiv:2411.15124 (2024).

[5] OpenAI 等人. “Learning to Reason with LLMs.” https://openai.com/index/learning-to-reason-with-llms/ (2024).

[6] Rafailov, Rafael, 等人. "Direct preference optimization: Your language model is secretly a reward model." 《神经信息处理系统进展》36 (2023): 53728-53741.

[7] Guo, Daya, 等人. "Deepseek-r1: Incentivizing reasoning capability in llms via reinforcement learning." arXiv预印本 arXiv:2501.12948 (2025).

[8] Bai, Yuntao, 等人. "Training a helpful and harmless assistant with reinforcement learning from human feedback." arXiv预印本 arXiv:2204.05862 (2022).

[9] Zheng, Lianmin, 等人. "Judging llm-as-a-judge with mt-bench and chatbot arena." 《神经信息处理系统进展》36 (2023): 46595-46623.

[10] Bai, Yuntao, 等人. "Constitutional ai: Harmlessness from ai feedback." arXiv预印本 arXiv:2212.08073 (2022).

[11] Zheng, Lianmin, 等人. "Judging llm-as-a-judge with mt-bench and chatbot arena." 《神经信息处理系统进展》36 (2023): 46595-46623.

[12] Cobbe, Karl, 等人. "Training verifiers to solve math word problems." arXiv预印本 arXiv:2110.14168 (2021).

[13] Ivison, Hamish, 等人. "Unpacking dpo and ppo: Disentangling best practices for learning from preference feedback." 《神经信息处理系统进展》37 (2024): 36602-36633.

[14] Stiennon, Nisan, 等人. "Learning to summarize with human
