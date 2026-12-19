原文地址：https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247495839&idx=1&sn=4ab2fa292541ddd200cf725debfcb135&scene=21

# 38 GigaWorld-1 登顶 WorldArena 榜单

公众号：human five | 作者：AI椰青 | 发布时间：2026-03-30 09:06

![封面图](38_GigaWorld-1_登顶_WorldArena_榜单_img_01.jpg)


近日，极佳视界推出的 GigaWorld-1 具身世界模型，在具身智能领域综合性评测基准 WorldArena 上公布最新测评结果。该模型综合排名全球第一，成为榜单中首个综合得分突破60分的具身世界模型，同期参与评测的机构涵盖谷歌、英伟达、阿里等国际科技巨头及顶尖学术机构，测评结果具备较高行业参考价值。

![](38_GigaWorld-1_登顶_WorldArena_榜单_img_02.png)

WorldArena 由清华大学联合普林斯顿大学、新加坡国立大学等8所国内外顶尖高校及科研机构共同打造，是具身世界模型领域认可度较高的评测基准。

![](38_GigaWorld-1_登顶_WorldArena_榜单_img_03.png)

其核心特点是摒弃单一维度片面测试，构建“感知质量+功能效用”立体评估体系，涵盖6个核心子维度、16项细分指标，以及三大真实应用任务，全面覆盖模型感知、物理理解、空间认知等核心能力，是全球具身智能团队同台竞技的核心“试金石”。

![](38_GigaWorld-1_登顶_WorldArena_榜单_img_04.png)

WorldArena 从三大核心下游任务评估模型性能：**数据引擎、策略评估器、动作规划器**。

![](38_GigaWorld-1_登顶_WorldArena_榜单_img_05.png)

### 具身数据引擎

世界模型可按指令生成未来观测，合成训练数据以缓解真实数据稀缺。评估采用两阶段流程：在 RobotTwin 2.0 上微调模型并生成合成视频；冻结权重后结合逆动力学模型（IDM）构建视频-动作序列。通过掺入不同量级合成数据训练策略模型 π₀.₅，以性能增益衡量世界模型对策略学习的提升效果。

### 具身策略评估器

将世界模型作为环境代理评估策略性能。在 RoboTwin 2.0 上训练不同能力的 π₀.₅ 模型，与可交互世界模型 Rollout 生成视频（帧数超真值20%），由 VLM 判断任务完成情况。对比世界模型与模拟器的成功率，相关性越高，说明环境动力学模拟越准确。

### 具身动作规划器

世界模型通过预测状态转移，作为智能体的闭环动作规划“大脑”。同样搭配逆动力学模型，以文本指令与初始帧输入生成动作序列，在 RoboTwin 模拟器中执行，以任务成功率评估其闭环规划能力。

## 核心成绩

GigaWorld-1 在测评的三大核心维度上表现突出，综合能力均衡且领先

![](38_GigaWorld-1_登顶_WorldArena_榜单_img_06.png)

- 物理一致性（Physics Adherence）：较榜单第二名提升约16%，主要衡量模型对真实物理规则的遵循能力，涵盖物体碰撞、堆叠稳定性、机械臂交互力度等场景模拟，凸显其在复杂物理交互场景中的高可靠性。
- 三维精度（3D Accuracy）：取得逼近满分的成绩，包含深度精度、透视性两大细分指标，直接决定模型的三维空间认知能力，也是具身智能体实现精准动作规划的核心基础。
- 视觉质量（Visual Quality）：在图像清晰度、美学质量、JEPA相似度等细分指标中均处于领先水平，确保模型生成的视频观测结果真实可信，为下游VLA模型训练、策略验证提供可靠视觉输入。

![](38_GigaWorld-1_登顶_WorldArena_榜单_img_07.png)

GigaWorld-1已经真正蜕变为一个 “纹理真实、几何精准、物理准确”的全能型具身世界模型。

![](38_GigaWorld-1_登顶_WorldArena_榜单_img_08.png)

从技术路线上看，GigaWorld-1是一款专为具身场景打造的AC-WM(Action-Conditioned World Model，动作控制世界模型)。相较于传统的世界模型，GigaWorld-1深度继承并发展了极佳视界在 2025年7月发布的EmbodieDreamer核心架构。 该方案不仅引入了显式的动作建模机制，从根本上保证了视频生成过程中的几何一致性；更创新性地融入了可微分物理引擎，从而获取精准的机械臂物理参数，以实现对复杂物理交互过程的真实模拟与严格遵循 。

## 数据与开源

训练数据的积累是 GigaWorld-1 性能提升的重要支撑。模型训练引入了极佳视界长期积累的上万小时高质量真实机器人操作视频数据，覆盖抓取、放置、堆叠等多种日常场景，包含详细动作序列、物体状态等标注信息，相较于通用视频数据更贴合具身场景需求，有效增强模型泛化能力与动作遵循表现。

![](38_GigaWorld-1_登顶_WorldArena_榜单_img_09.png)

极佳视界已将 GigaWorld-1 核心代码与部分数据集对外开源，目前下载量突破17,000次，受到学术界与工业界广泛关注。

比赛官网：

https://gigaai-research.github.io/GigaBrain-Challenge-2026/

开源代码：

https://github.com/open-gigaai/CVPR-2026-Workshop-WM-Track

开源模型、数据：

https://huggingface.co/collections/open-gigaai/cvpr-2026-worldmodel-track

同时，该模型作为官方基线，深度支持 GigaBrain Challenge @ CVPR 2026 赛事，该赛事由极佳视界牵头，联合多所高校及企业举办，聚焦VLA模型、具身基础模型等前沿方向。

GigaWorld-1 主要支撑赛事核心赛道——World Model Track，其核心任务是评测世界模型作为VLA评测器的性能，为VLA模型训练迭代提供可靠反馈。

![](38_GigaWorld-1_登顶_WorldArena_榜单_img_10.png)

该赛道数据集包含8种机器人操作任务，训练集涵盖人工遥操与VLA rollout轨迹，测试集采用未出现过的轨迹数据；评测核心指标包括视频生成质量与VLA策略评测可靠性，榜单托管于Hugging Face平台。

评估指标：包含两大核心维度，具体要求如下：

（1）生成质量

![](38_GigaWorld-1_登顶_WorldArena_榜单_img_11.png)

采用指定指标体系（参考 WorldArena、PBench）计算生成视频与真实标签（GT）视频的差异；要求世界模型具备action-to-video 生成能力，动作数据来自人工遥操轨迹（通常 300–1000 步），可采用自回归等生成策略，且生成视频长度必须与对应 GT 视频一致。

（2）世界模型作为 VLA 评测器

![World model as VLA evaluator evaluation pipeline](38_GigaWorld-1_登顶_WorldArena_榜单_img_12.png)评测世界模型担任 VLA 评测器的核心能力（参考 Evaluating Gemini Robotics Policies in a Veo World Simulator）；要求世界模型具备action-to-video 生成能力，动作数据来自 VLA rollout，rollout 次数由参赛者自行决定，且需为每条 rollout 生成完整视频序列（无论任务最终成功或失败）。

除该赛道外，赛事还设置RoboChallenge Track、PhysClaw* Track、RoboTwin Track等三大赛道，各赛道均提供专属指南、相关资源及排行榜。

![](38_GigaWorld-1_登顶_WorldArena_榜单_img_13.png)

![](38_GigaWorld-1_登顶_WorldArena_榜单_img_14.png)

## 系列布局与展望

GigaWorld-1 的优异表现，折射出极佳视界在具身世界模型领域的长期布局，其 GigaWorld 系列模型呈现清晰迭代路线，逐步构建具身智能基础能力体系：

GigaWorld-0：全球首个验证“世界模型生成数据能够有效提升真实物理机器人(VLA)性能”的里程碑式工作 ，其GitHub开源代码斩获 1.5k+ Star，奠定了技术验证的基础。

GigaWorld-1：当前全球最领先的AC-WM。在具身智能领域权威评测 WorldArena 榜单中登顶全球第一 ，全面超越国际顶尖巨头，成为唯一综合得分60+的具身世界模型。

GigaWorld-Policy：综合性能最强的世界动作模型(WAM)。实现了对主流 WAM 推理效率和性能的全面碾压：实测数据显示，GigaWorld-Policy 实现了10倍推理速度与10倍训练效率的跨越式提升，同时任务成功率大幅上涨 30%，标志着具身智能正式迈入由世界模型驱动的新纪元。

从数据引擎(Data Engine)，到闭环仿真器(AC-WM)，再到世界动作模型(WAM)，极佳视界持续推动具身智能基础设施的迭代与跃升，致力于为通用人工智能(AGI)走进物理世界打造最坚实的世界基石。

---

欢迎“点赞”、“收藏”、“在看” 三连

可添加微信交流（备注 姓名+研究方向/业务方向）

![](38_GigaWorld-1_登顶_WorldArena_榜单_img_15.jpg)
