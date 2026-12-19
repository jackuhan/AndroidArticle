原文地址：https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247495350&idx=2&sn=f3dc3238c0c062da082f9c8a515d4cc0&scene=21

# 67 WAM 与 AC-WM 之争：机器人世界模型应如何选择？

公众号：human five | 作者：AnirudhaMajumda | 发布时间：2026-03-18 10:32

![封面图](67_WAM_与_AC-WM_之争：机器人世界模型应如何选择？_img_01.jpg)


![](67_WAM_与_AC-WM_之争：机器人世界模型应如何选择？_img_02.png)

（预告：下周会发一篇作者实验室的分享）

## 两种世界模型的故事

世界模型正在机器人领域快速崛起。过去几个月里，我们首次看到，基于世界模型的方法开始超越从VLM训练得到的**VLA**模型。截至2026年初撰写本文时，RoboArena上DROID任务表现最优的模型是DreamZero：一个从视频模型微调而来的**世界动作模型（WAM）**。

一个很有意思的现象是，目前正在涌现出**两种截然不同**的世界模型构建范式。其核心区别在于：世界模型在生成过程中，是否以机器人未来的动作序列作为条件。事实证明，这是一个**至关重要**的设计选择。在本文中，我将仔细梳理这一选择，并对比两种范式的优劣，随后对长期来看我们最终会收敛到哪种世界模型做出一些预测。

## 动作输出型：世界动作模型（WAMs）

WAM具有如下输入输出结构：当前图像文本视频动作

模型以机器人观测和语言指令（如“把马克笔放进篮子里”）为输入，生成机器人执行该任务的视频；此外，模型会解码与生成视频对应的机器人动作（如末端执行器位姿）。不同方法解码动作的具体方式有所不同，总体分为两类：

1. 先生成视频，再通过视觉pipeline解码动作（如Large Video Planner）；
2. 将逆动力学模型与视频生成器联合训练（如mimic-video、DreamZero、VideoPolicy、UVA）。

## 动作输入型：动作条件世界模型（AC-WMs）

AC-WM具有如下输入输出结构：当前图像未来动作视频

模型以机器人当前观测和未来动作为输入，输出模拟这些动作所产生结果的视频。近期基于视频的AC-WM示例包括Dreamer、Veo-Robotics、Ctrl-World、DreamDojo、PlayWorld等。事实上，在WAM出现之前，AC-WM就是“世界模型”一词的代名词。除了直接生成像素，也可以通过自监督学习使用隐式表示建模动力学（如V-JEPA2）。

## 哪种世界模型更好？

直到不久前，我还认为答案显而易见：当然应该使用动作条件世界模型。基于文本条件的视频模型甚至算不上真正的世界模型！它们无法预测反事实动作的结果，只是在建模“成功执行任务”的样子。我们仍然被困在行为克隆里，只不过多了一个视频建模目标。

但在过去几个月里，我的想法发生了显著转变。我现在认为，支持WAM的理由非常充分。我将把这些理由逐一阐明，希望对研究世界模型的同行有所帮助，随后再讨论AC-WM的相对优势，并尝试预测最终哪种模型会胜出。

## 支持WAM的理由

### 1. 保留预训练能力

WAM与预训练视频模型拥有相同的输入模态（图像+文本）。因此，从预训练视频模型迁移到WAM的改动相对较小（本质上只是让模型适配机器人的指令跟随任务）。这意味着WAM能更有效地保留预训练模型的能力，处理机器人微调数据集中未见过的物体与任务。

相比之下，AC-WM需要将视频生成微调为以反事实机器人动作（如末端执行器位姿、底盘运动）为条件，这与预训练模型的输入输出分布差异很大，针对动作条件的微调可能会**破坏**预训练模型的原有能力。

### 2. 学习难度更低

理论上，WAM的学习任务比AC-WM更简单。WAM不需要预测任意未来动作的后果，只需要建模“成功执行任务”的样子即可。

### 3. 为规划提供优质动作候选

WAM支持在推理阶段进行规划：用WAM生成一组候选动作序列，用奖励模型打分，选择奖励预测最高的方案。这类规划循环的关键，是能生成**多样且高质量**的动作候选。使用WAM时，只需用不同文本输入提示模型即可实现。

相比之下，用AC-WM生成优质动作候选非常困难，需要额外单独训练一个策略。

### 4. 跨具身训练更简单

与AC-WM相比，WAM的跨具身训练要容易得多。除动作解码器外，WAM的输入和输出与具体具身无关，因此可以使用来自任意具身的数据训练WAM。针对特定具身，动作解码器只需用相对少量的数据微调即可。

而AC-WM的跨具身训练仍是开放研究难题：每种具身都有独立的动作空间，让模型以任意动作表示为条件非常困难。

## 支持动作条件（AC-WM）的理由

### 1. 数据，数据，还是数据

支持AC-WM最明确的理由：相比WAM，它能使用**规模大得多**的数据进行训练。我们可以投入所有机器人数据——包括成功执行任务的数据和失败数据——来训练AC-WM。

在我们近期的PlayWorld论文中提出，自主交互为世界模型提供了一条极具吸引力的、可扩展且多样化的数据采集路径。用这类数据训练WAM，需要对机器人执行的“任务”进行精细的事后重标注，很难想象能以合理方式规模化实现。

### 2. 超越行为克隆

尽管加入了世界建模思路，WAM仍然遵循**行为克隆范式**：指令输入→动作输出。 而AC-WM让我们能够超越行为克隆：

- 模拟反事实动作的后果，在世界模型内部通过**RL**训练策略（如World-Gymnast、PlayWorld）；
- 或在推理阶段用世界模型进行规划（如DreamDojo）。

### 3. 细粒度规划

AC-WM可用于执行细粒度规划，例如在推理阶段通过基于梯度的方法优化动作序列。 用WAM理论上可行，但操作繁琐：需要在文本提示空间（或扩散噪声空间）中执行梯度优化，且不确定能否对规划做出足够精细的调整。

### 4. 策略评估

AC-WM支持在世界模型内部评估策略（如Veo-Robotics、Ctrl-World、WorldGym）。 而WAM无法做到这一点，因为闭环策略rollout需要动作条件模型。

### 一个不成立的论点：“只有AC-WM能通过规划实现推理阶段缩放”

在讨论优缺点的最后，我想澄清一个对AC-WM的错误论点。有人可能认为，通过规划实现推理阶段缩放是AC-WM独有的特性，但事实并非如此。我们可以将WAM与奖励模型结合，实现**最优N选1**规划（甚至可能实现上文提到的某种基于梯度的规划）。

## 长期来看，哪种会胜出？

如果从Sutton的“苦涩教训”视角对比WAM和AC-WM，我们必须追问：哪种方法能更好地随算力与数据缩放？ 从这个角度看，AC-WM的长期优势非常明显。

动作条件模型可以持续接入机器人数据：我们用任何策略执行过的所有rollout，加上只需极少人工干预就能全天候采集的自主交互数据，都可以用来训练。如前所述，这对WAM来说极为困难。

长期来看，我预期世界模型会**直接将动作作为输入模态进行预训练**。目前，前沿AI实验室几乎没有经济动力将动作条件数据加入预训练数据中，企业大多在为非机器人场景（如视频剪辑、娱乐）开发视频模型，文本+图像条件已足够。

但假设未来机器人的商业价值变得非常清晰，那么将来自机器人的动作条件数据加入预训练、并通过自主交互和策略评估实验的rollout持续扩充数据就会变得合理。届时，支持WAM的核心论点（保留预训练能力）将不再重要，而AC-WM在RL、细粒度规划等方面的能力会随着这类预训练的缩放持续提升。

## 支持灵活条件化的理由

即便从数据缩放角度支持AC-WM，WAM仍有一些优势，例如在推理阶段为规划生成优质动作候选。因此，**灵活条件世界模型**非常有价值：既能以文本为条件，也能以动作为条件。

这类模型可以同时在指令标注数据和动作条件数据上训练（例如通过掩码未使用的输入）。统一模型将兼具两者的优点：

- 易于生成动作候选
- 能接入海量失败数据与交互数据
- 推理阶段支持细粒度规划
- 支持在世界模型内进行RL
- 支持策略评估

我认为，长期来看我们**很有可能收敛到这类统一模型**。

## References

[1] Atreya et al., 2025, "RoboArena: Distributed Real-World Evaluation of Generalist Robot Policies".

[2] Ye et al., 2026, "DreamZero: World Action Models are Zero-shot Policies".

[3] Chen et al., 2025, "Large Video Planner Enables Generalizable Robot Control".

[4] Pai et al., 2025, "mimic-video: Video-Action Models for Generalizable Robot Control Beyond VLAs".

[5] Liang et al., 2025, "Video Generators are Robot Policies".

[6] Li et al., 2025, "Unified Video Action Model".

[7] Hafner et al., 2025, "Training Agents Inside of Scalable World Models".

[8] Gemini Robotics Team et al., 2025, "Evaluating Gemini Robotics Policies in a Veo World Simulator".

[9] Guo et al., 2025, "Ctrl-World: A Controllable Generative World Model for Robot Manipulation".

[10] Gao et al., 2026, "DreamDojo: A Generalist Robot World Model from Large-Scale Human Videos".

[11] Yin et al., 2026, "PlayWorld: Learning Robot World Models from Autonomous Play".

[12] Ha and Schmidhuber, 2018, "World Models".

[13] Assran et al., 2025, "V-JEPA 2: Self-Supervised Video Models Enable Understanding, Prediction and Planning".

[14] Kim et al., 2026, "Cosmos Policy: Fine-Tuning Video Models for Visuomotor Control and Planning".

[15] Sharma et al., 2026, "World-Gymnast: Training Robots with Reinforcement Learning in a World Model".

[16] Wagenmaker et al., 2025, "Steering Your Diffusion Policy with Latent Space Reinforcement Learning".

[17] Quevedo et al., 2025, "WorldGym: World Model as An Environment for Policy Evaluation".

---

欢迎“点赞”、“收藏”、“在看” 三连

可添加微信交流（备注 姓名+研究方向/业务方向）

![](67_WAM_与_AC-WM_之争：机器人世界模型应如何选择？_img_03.jpg)
