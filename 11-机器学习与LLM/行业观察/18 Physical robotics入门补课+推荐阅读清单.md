原文地址：https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247490449&idx=1&sn=45432b40be0f09782660066ec4c3f46d&scene=21

# 18 Physical robotics入门补课+推荐阅读清单

公众号：human five | 作者：adam-maj | 发布时间：2025-11-06 09:21

![封面图](18_Physical_robotics入门补课+推荐阅读清单_img_01.jpg)


## 概述

深度学习的近期突破，让机器人技术再度成为焦点。巨额融资持续涌入赛道：Figure（6.75亿美元）、1x（1亿美元）扎堆布局通用人形机器人，Physical Intelligence（4亿美元）、Skild（3亿美元）则聚焦机器人基础模型研发。

[159家机器人/Physical AI 相关投资机构list](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247485007&idx=3&sn=8c18a03ebc42b35603231899c342c72a&scene=21#wechat_redirect)

尽管行业炒作不断、社交媒体热议刷屏、资本叙事火热，再加上特斯拉Optimus、Figure 02、Figure 02+OpenAI、1x NEO、Generalist等近期演示，让完全自主的人形机器人看似近在眼前。

![](18_Physical_robotics入门补课+推荐阅读清单_img_02.jpg)

但深入研究后会发现，机器人技术的当前发展现状和资本市场的故事，与现有叙事勾勒的未来图景相去甚远。

![](18_Physical_robotics入门补课+推荐阅读清单_img_03.png)

要摸清机器人行业的真实发展走向，我们首先得梳理推动技术走到今天的一系列关键创新。

在此基础上，我们将进一步探讨以下核心问题：

- 目前最先进的机器人已具备哪些实际能力？
- 阻碍全自主通用智能机器人落地的核心约束是什么？
- 打造通用智能机器人的可行路径有哪些？
- 实现通用智能机器人需要多长时间？
- 谁能在人形机器人领域的竞争中脱颖而出？
- 这对机器人行业的投资逻辑与企业布局意味着什么？

接下来，我们从最基础的原理出发，逐步读懂机器人技术的底层逻辑。

## 1. 基础原理

### 机器人的三大核心功能

![](18_Physical_robotics入门补课+推荐阅读清单_img_04.png)

机器人技术旨在构建能够改变物理世界以实现任意目标的系统。

实际上，我们希望创造出能够自动化执行大部分具有经济价值的体力劳动的机器人。

从最简单的层面来说，机器人将想法转化为行动。

为实现这一目标，机器人系统需要：

- 观察并理解环境状态
- 规划实现目标所需采取的行动
- 掌握如何通过硬件实际执行这些行动

这些要求涵盖了所有机器人系统的三大核心功能：

- 感知（Perception）
- 规划（Planning）
- 控制（Control）

我们最初可能认为规划是其中最困难的问题，因为它依赖于复杂的推理能力。

但实际情况恰恰相反——规划是这三个问题中最简单的，并且在如今已基本得到解决。

与此同时，当前机器人技术发展的最大障碍在于开发可靠的控制系统。

机器人技术的最终目标是实现完全自主和广泛泛化。

我们不想要只能专门完成单一目标、任务、操作单一物体或适应单一环境的机器人；此类机器人已在多个领域（尤其是工业自动化领域）存在。

相反，我们希望机器人能够在无需人类帮助的情况下，在任何环境中、对任何物体、执行任何任务以实现任何目标。

如果拥有这样的通用机器人系统，我们将获得Eric Jang所说的“read/write API to physical reality”——只需通过软件向机器人发出指令，就能对物理世界做出所有期望的改变。

![](18_Physical_robotics入门补课+推荐阅读清单_img_05.png)

这是机器人技术的圣杯。这样的系统具有极高的经济价值，正是这一前景促使数十亿美元流入该行业，因为它将为世界（进而为投资者）创造数万亿美元的价值。

笔者将这类全自主、具备通用智能且能力广泛的机器人系统称为 general-purpose robotics。

在了解我们距离通用机器人技术目标还有多远之前，我们首先需要回顾推动机器人技术发展到当前状态的一系列创新成果。

## 2. 发展进展

![](18_Physical_robotics入门补课+推荐阅读清单_img_06.jpg)

开发通用机器人技术的挑战既涉及硬件，也涉及软件。

由于机器人的软件完全依赖硬件获取传感输入和控制输出，我们将首先简要介绍机器人硬件。尽管硬件很重要，但我们会发现它并非当前发展的瓶颈。

之后，我们将转向了解过去十年中推动机器人技术近期受到关注的一系列软件创新。

### 2.1 硬件

机器人由一组刚体组成，通过关节连接，由执行器驱动，并配备协同定位的传感器和计算单元。

这些部件分别对应机器人的三大核心功能：

- 相机、激光雷达（LiDAR）、惯性测量单元（IMU）和其他传感器使机器人能够感知环境。
- 执行器使机器人能够在关节处运动，从而实现：[1] 相对于环境移动自身；[2] 相对于环境移动物体。
- 计算单元用于处理传感信息、将其转化为行动计划，并通过控制执行器来执行这些行动计划。

尽管有许多硬件因素会对通用机器人技术的可扩展性和功能产生重要影响，但几十年来，硬件一直不是限制机器人技术发展的主要约束条件。

![](18_Physical_robotics入门补课+推荐阅读清单_img_07.jpg)

### 设计考量

设计通用机器人硬件需要平衡多个权衡因素：

- 自由度（Degrees of Freedom）——机器人需要足够的运动自由度，以执行多样化的任务，如爬楼梯、穿越不平坦地形、开门和操作各种物体。
- 配置复杂性（Configuration Complexity）——虽然我们希望机器人具有足够的自由度，但更复杂的配置也意味着训练机器人控制系统的难度更大。硬件必须在灵活性和简单性之间取得平衡。
- Torque vs. Weight——机器人执行器需要具备高扭矩重量比，以便能够举起重物和操作环境，而不会因自身重量过重而阻碍运动。
- Safety——旨在在人类环境中运行的机器人必须注重安全性。这要求执行器具有较低的旋转速度，以防止对附近人类造成伤害。
- Cost——如果通用机器人要大规模部署，其成本必须足够低，以便批量生产，并最终让消费者能够购买。这意味着激光雷达等昂贵传感器和其他高价硬件的机会成本很高。

![](18_Physical_robotics入门补课+推荐阅读清单_img_08.png)

值得注意的是，现代电机通常价格昂贵、旋转速度高、扭矩低且重量大，这对于上述许多设计考量而言并不理想。

这也是Clone和1x等公司将研发更便宜、更轻便、更安全的执行器作为重要重点的原因。

### 形态设计（Form Factor）

![](18_Physical_robotics入门补课+推荐阅读清单_img_09.png)

[机械臂入门](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247486770&idx=1&sn=8e78a849746cad1e10ce706abfe59f2a&scene=21#wechat_redirect)[机器人关节入门](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247487018&idx=1&sn=eda3621c1c55992f36e2def37ad39ece&scene=21#wechat_redirect)

除了上述权衡因素外，选择特定的机器人形态设计会对未来的改进产生重要的后续影响。

我们将发现，机器人软件在很大程度上依赖于从与其部署目标完全相同的机器人收集的数据。机器人软件通过训练，根据其接收到的精确关节、传感器和执行器数据来学习采取行动。

随着时间的推移对机器人硬件进行重大修改，意味着先前的软件（更重要的是数据——我们将发现数据收集极其困难）将变得过时。

能够长期保持硬件不变的公司将受益于以下复合优势：

- 在现实世界中部署机器人
- 收集多样化的真实世界数据集
- 利用这些数据训练改进的机器人模型
- 利用这些改进的模型实现更多部署并获得收入
- 利用超额收入进一步推动这一进程

因此，机器人公司设计的硬件系统必须具备足够的通用性，以便能够持续从这一数据飞轮中获益，而无需频繁修改硬件。

这正是如今许多公司选择研发人形机器人的原因。

他们的观点是，世界是为人类设计的，因此人形机器人将能够普遍执行我们世界中的大多数任务。

换句话说，他们认为人形形态设计具有足够的通用性，因此能够专注于收集数据和改进软件，而无需过多修改硬件。

四足机器人更多内容参照[四足机器人的“Level 2”自治时代：市场、玩家与未来](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247489838&idx=1&sn=8f6aff96a22c09047c69d87ac3e339b6&scene=21#wechat_redirect)[四足机器人全景回顾：设计原理、控制机制与行业应用](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247484943&idx=2&sn=64b50abae472c48fcf53c6c7140b85c9&scene=21#wechat_redirect)

#### 人形机器人

![](18_Physical_robotics入门补课+推荐阅读清单_img_10.png)

由于大多数机器人公司现在都押注于人形机器人形态设计，我们简要了解一下现代人形机器人系统的硬件能力，通过一些公开demo视频我们可以发现一些重要的设计考量：

- 它们具有高自由度的手部，具备灵巧操作能力。这将在未来实现更复杂的电机控制，尽管其训练难度比简单的抓取器高出几个数量级。
- 它们似乎仅使用相机进行视觉感知，而没有采用四足机器人常用的激光雷达系统（这是为了优化大规模生产成本）。
- 它们内置了人工智能计算单元，可用于运行多模态LLM推理。我们将发现，现代机器人软件已将这些模型整合为控制系统的重要组成部分。
- Figure提到了其电池续航能力，但未具体说明持续时间。这些机器人最初可能需要频繁充电或插电运行，这一硬件限制将随着时间的推移得到改善。

最重要的是，尽管这些机器人价格昂贵、计算能力和电池续航有限，但它们的基本功能已足以完成大多数体力劳动。

了解了这些背景后，我们可以转向理解机器人软件系统——这是当前开发通用机器人技术的真正瓶颈。

[hardware-learning gap：机器人软硬件协同进化](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247489729&idx=1&sn=78ab19e3fbbc9721dd4b1ea72259da50&scene=21#wechat_redirect)

### 2.2 软件

过去十年中，机器人技术的大部分进展都集中在软件领域，要了解机器人技术的未来发展方向，就必须关注软件领域。

[机器人软件：过去、现在与未来](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247487312&idx=1&sn=a710faa4fa28fa7d0fb044d6d57e5b19&scene=21#wechat_redirect)

在本节中，我们将重点介绍推动机器人软件达到当前前沿水平的一系列创新成果。

之后，我们将借此理解：

- 当前能力的局限性
- 实现通用机器人技术必须完成的任务

机器人自主等级

#### Moravec's Paradox

机器人软件负责利用传感器数据和执行器处理机器人的感知、规划行动并发出控制指令。

从这个意义上说，它相当于机器人的“大脑”。

我们最初可能认为规划是其中最困难的功能，因为它需要高级推理能力、对环境背景的理解、自然语言处理等。

与此同时，控制肢体抓取和操作物体似乎相对简单。

但实际情况恰恰相反。规划是这三个功能中最简单的，如今通过SayCan和RT2等模型（我们将很快介绍）已基本得到解决，而创建有效的电机控制策略是当前限制发展的主要约束条件。

机器人控制这种反直觉的难度体现在Moravec's paradox中：

Moravec's paradox是人工智能和机器人领域的一种观察结果，与传统假设相反，推理所需的计算资源很少，而感知运动和感知技能则需要巨大的计算资源。”

这一悖论的真实性可以从以下事实中看出：现代人工智能系统早已能够完成复杂的推理任务，如击败人类顶尖国际象棋选手、围棋选手、通过图灵测试，如今甚至比普通人类更智能；而机器人却始终无法完成1岁人类就能轻松做到的基本感知运动任务，如抓取物体和爬行。

Moravec's paradox并非真正的悖论，而是现实世界复杂性的直接结果。

那些在我们看来简单的任务，实际上往往需要：

- 复杂的多步骤电机程序
- 对现实世界运动学和动力学的直观理解
- 针对不同材料摩擦力的校准
- 抵抗外部干扰力的能力
- etc

与此同时，正如我们从近期LLM的成功中所看到的，符号操作是一个维度相对较低、复杂性较低的问题。

Moravec's paradox的真实性也反映在人类大脑中：大脑分配给控制手和手指的计算资源远远超过身体其他部位,如果身体部位的大小与分配给它们的神经计算资源成正比，人类身体会呈现出这样的形态。从中可以看到，双手的比例异常庞大）。

![](18_Physical_robotics入门补课+推荐阅读清单_img_11.jpg)

这也可能是为什么与高级推理相比，电机控制对我们来说感觉如此简单的原因。

了解了这些背景后，我们首先来看推动现代机器人感知和规划系统发展的创新成果，然后再深入探讨机器人控制这一更为复杂的挑战。

#### 2.2.1 Perception

机器人感知的核心是处理与机器人环境相关的传感数据，以理解：

- 环境的结构
- 环境中物体的存在及其位置
- 机器人自身在环境中的位置和姿态

![](18_Physical_robotics入门补课+推荐阅读清单_img_12.png)

所有这些都要求机器人构建一个环境的内部表征，并能够在探索过程中对其进行更新，以便在决策时参考。

这正是SLAM系统的目标。

##### 突破1：SLAM

SLAM（Simultaneous Localization and Mapping）系统利用机器人的传感器数据实现：

- 构建一致的环境内部表征（mapping）
- 理解机器人在环境中的位置（localization）

SLAM系统依赖激光雷达传感器、相机、IMU和其他传感器的组合。

它们采用传感器融合（sensor fusion）技术，将所有这些数据合成，以便构建单一的地图。

如果传感器完全准确，SLAM问题可以轻松解决——机器人能够理解其精确轨迹，并利用激光雷达的逐点深度数据完美构建环境地图。

SLAM的挑战在于传感器存在一定的误差。

当机器人在环境中导航时，这种误差会逐渐累积，导致机器人误判自身移动的位置（由于惯性测量单元读数略有不准确），进而扭曲其对环境的理解，因为这会改变不同点的相对位置。

所有SLAM解决方案都通过以下过程解决这一问题：

1. 当机器人在环境中导航时，它会存储周围感兴趣点的相对位置。
2. 当机器人从多个不同视角看到同一个感兴趣点时，会进行检测。
3. 利用这些数据对所有不同感兴趣点的位置进行三角测量，以减少定位和地图构建中的误差。

![](18_Physical_robotics入门补课+推荐阅读清单_img_13.png)

机器人会检测不同感兴趣点之间随时间变化的相关性。随着感兴趣点之间的相关性增加，估计位置会变得更加准确。

早期的SLAM解决方案（如EKF-SLAM和FastSLAM）采用纯算法方法（如粒子滤波）构建环境地图。

然而，这些解决方案通常依赖激光雷达传感器。这种昂贵的依赖性对于大规模机器人部署来说是不可行的，因此行业不得不转向仅使用相机视觉数据的SLAM解决方案。

##### 突破2：Monocular SLAM

ORB-SLAM代表了一项重大突破，它提供了一种仅依赖单个相机、无需激光雷达的SLAM解决方案。

由于单目系统无法获取激光雷达提供的逐点深度数据（这使得SLAM变得更加容易），因此必须仅通过视觉数据估计相机和点的相对位置。

单目SLAM解决方案通过检测图像特征（如识别角点的ORB特征），然后使用bundle adjustment和位姿图优化（pose graph optimization）等策略，对关键帧中的这些图像特征进行三角测量来实现这一目标。

这些解决方案还开始整合回环检测（loop closures）——每当机器人返回同一位置时，都可以进行多次误差校正和地图调整（因为感兴趣点之间相对位置的误差会变得明显）。

##### 突破3：SLAM with Deep Learning

现代SLAM解决方案（如DROID-SLAM和NeRF-SLAM等）已开始在不同程度上整合深度学习。

然而，这些深度学习系统与现代互联网规模的模型不同——后者几乎没有先验知识，依赖海量数据来优化权重。

相反，它们仍然主要是算法解决方案，架构中内置了大量先验知识，仅在少数地方整合了深度学习。

值得注意的是，ORB-SLAM3是在ORB-SLAM之后开发的纯算法SLAM解决方案，但仍具有接近最先进水平的性能，这表明深度学习在机器人感知领域尚未提供显著优势。

这表明，机器人感知问题的复杂性使得在当前数据规模下，纯深度学习解决方案无法实现，并且需要大量的归纳偏置。

机器人感知的核心结论是：目前已存在具有回环检测和误差恢复能力的功能性单目SLAM解决方案。

这些解决方案的质量仍远不及最先进的基于激光雷达的解决方案，还有很大的改进空间，但它们目前并非阻碍人形机器人在现实世界部署的瓶颈。

![](18_Physical_robotics入门补课+推荐阅读清单_img_14.jpg)

Figure人形机器人创建的SLAM解决方案，来自Brett Adcock的推特。

#### 2.2.2 Planning

机器人规划是指利用对环境的理解，将机器人的目标转化为具体的行动计划。

具体来说，它包括path planning、task planning和motion planning。此处我们将重点关注路径规划和任务规划，因为低层级的运动规划实际上是机器人控制的工作。

##### Path Planning

##### [足迹规划入门](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247484713&idx=1&sn=a27ad1faa2ffc02130546f263026847a&scene=21#wechat_redirect)

机器人路径规划的核心挑战是安全性：机器人需要在导航到目标位置的过程中，避免与环境中的人类和物体发生碰撞。

传统的路径查找算法（如A*算法）适用于在离散且相对简单的环境中寻找最优路径，但机器人在复杂环境中运行，其配置空间是连续的（机器人从一个位置到另一个位置可能采取的特定轨迹数量近乎无限）。

为应对这一挑战，机器人必须采用基于随机采样的路径规划算法，如概率路线图（Probabilistic Roadmaps, PRM）和快速探索随机树（Rapidly-exploring Random Trees），以生成尽力而为的避撞轨迹规划。然后，它们可以使用CHOMP等优化算法，确保所选轨迹除了避撞外，还能优化平滑度。

能力与局限性：路径规划

- 现代路径规划系统能够在复杂的连续环境中有效生成尽力而为的轨迹。
- 这些算法能够优化轨迹以避免碰撞并最大化平滑度。
- 现代算法在存在动态物体（如行走的人类）的环境中进行路径规划时仍然面临挑战。

##### Task Planning

##### [任务规划入门](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247486743&idx=1&sn=22a64cab1b29d2d4955614dbeb9d9a44&scene=21#wechat_redirect)

机器人任务规划涉及将机器人的高级目标分解为子任务，并最终分解为单个电机程序以实现目标。

这需要理解机器人的环境及其内的物体、机器人的能力，以及在这些约束条件下进行规划的高级推理能力。

直到几年前，所有任务规划系统都采用分层符号化方法进行任务规划，如分层任务网络（hierarchical task networks, HTN）、STRIPS和规划域定义语言（Planning Domain Definition Language, PDDL）——这些方法允许机器人专家手动定义可推理的有效概念域。

这种方法适用于机器人需要考虑的问题有限的简单环境（如工业场景中，机器人的任务范围非常有限），但对于通用机器人系统而言是不可行的——在通用机器人系统中，环境的复杂性会迅速激增。

这一问题一直未得到解决，直到近期多模态模型的成功提供了具备先进视觉和语义推理能力的模型。

![](18_Physical_robotics入门补课+推荐阅读清单_img_15.png)

SayCan制定任务计划并将计划与机器人能力相结合的示例。

近期的机器人系统（如SayCan和RT2）利用这些预训练VLM的推理能力，并对其进行微调，以理解机器人控制系统提供的能力。

这创建了有效的任务规划系统，能够指导机器人完成长期任务，并解决先前难以处理的推理问题。

能力与局限性：任务规划

- 现代任务规划系统具有先进的推理能力，并与机器人实际能够执行的行动相结合。
- 这些系统已有效地将高级任务规划与低层级机器人控制相结合，成功在复杂环境中实现目标导向行为。
- 机器人任务规划现在可以被认为是一个相对已解决的问题。

#### 2.2.3 Control

![](18_Physical_robotics入门补课+推荐阅读清单_img_16.jpg)

正如我们所讨论的，由于现实世界的复杂性难以想象，机器人控制是构建机器人系统中迄今为止最困难的部分。

在这一领域，我们距离真正的泛化能力还很遥远。

机器人控制的核心是将机器人规划系统的任务和行动计划（例如：“捡起球”、“打开椰枣包”、“上楼梯”）转化为实际的电机控制输出。

在过去30年中，机器人控制的方法经历了三次重大转变：

1. Classical Control——最初，我们尝试通过手动编程的物理模型手动设计机器人控制策略，这与深度学习早期通过手动特征工程实现目标的尝试类似。
2. Deep Reinforcement Learning——在21世纪10年代，随着人工智能系统在Atari、Go和Dota 2等游戏中表现出色，深度强化学习取得了进展，强化学习算法成功应用于学习机器人控制策略，尤其是在仿真环境中。
3. Robotic Transformers——随着生成模型的近期进展，在互联网规模数据上训练的Transformer已成功重新应用于机器人领域。

让我们逐一了解这些重大转变，以及推动机器人控制达到当前能力水平的其他重要突破。

##### 突破1：Classical Control

##### [机器人控制的历史回顾](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247487636&idx=1&sn=b05516cdbc78cbec8dfa95a607547aa8&scene=21#wechat_redirect)

最早的机器人控制方法基于经典控制理论。它们涉及对环境、机器人关节和刚体的运动学和动力学进行手动建模。

这些基于物理的模型通常直接建模物体上的力，并使用：

- 正运动学和动力学模型：预测特定电机指令将产生的运动。
- 逆运动学和动力学模型：反向预测产生期望运动输出所需的电机指令。

![](18_Physical_robotics入门补课+推荐阅读清单_img_17.png)

尽管这些模型在简单的高度受控环境中取得了一定成功，但在存在任何变化的情况下都会迅速失效——现实世界的复杂性带来了无数未建模的力、物体不可预测的可变摩擦力、传感器误差等，这些都会迅速产生误差，使其无法应用于大多数复杂场景。

早期机器人专家认为，我们可以通过手动物理模型有效解决现实世界操作问题的这一观点，与早期机器学习研究人员通过手动特征工程解决机器学习问题的尝试类似。

正如这些方法最终在传统机器学习中被基于深度学习的方法所取代一样，机器人领域也发生了同样的转变。

##### 突破2：Deep Reinforcement Learning

##### [Robotics部署 RL：陷阱、经验教训和实践](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247488377&idx=1&sn=ee526e2d88db96f8e7aa435d23d0b10f&scene=21#wechat_redirect)

在21世纪10年代初，经过多年的缓慢发展，深度强化学习的进展迅速爆发。深度强化算法开始在Atari等简单游戏中表现出超越人类的性能，并最终在围棋和刀塔2等更复杂的游戏中取得了巨大成功。

这一进展为机器人控制系统的改进提供了新的方向，因为机器人控制本质上是一个强化学习问题：机器人（智能体）需要学习在环境中采取行动（控制执行器）以最大化奖励（有效执行计划的行动）。

因此，机器人专家尝试将深度强化学习的进展应用于机器人控制。

除了简单地将相同的深度强化学习算法应用于机器人领域外，这还面临着一些挑战：游戏具有明确的规则和离散的状态空间，而机器人则需要处理连续的配置空间（机器人关节可以处于近乎无限数量的特定位置）和高度复杂的环境——在这些环境中，实现训练收敛具有挑战性。

TRPO和PPO等深度强化学习算法，通过优化训练步长（这在强化学习中尤其具有挑战性）并在长期任务中提供最优奖励信号（机器人需要发出数千个电机指令才能获得完成任务的奖励），为在连续环境中实现良好的强化学习训练收敛提供了途径。

这些算法在仿真环境中取得了突破性成果——仿真的四足和双足机器人模型从零开始学习行走模式。

虽然仿真机器人可以同时运行数千次迭代进行学习，但在现实世界机器人上训练强化学习策略受到限制——无法收集过多样本。这催生了Deep Deterministic Policy Gradient, DDPG和Soft Actor-Critic, SAC等算法，这些算法通过多次重用相同数据，具有更高的样本效率。

这些算法允许在现实世界机器人上训练强化学习控制策略。

##### 突破3：Simulation

##### [Isaac Lab白皮书：多模态机器人学习的GPU加速仿真框架](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247489123&idx=1&sn=5f5af42705ac9c89e1f918d9101ad2ac&scene=21#wechat_redirect)

机器人深度强化学习的进展也得益于同时期仿真软件可用性的提高。

在仿真环境中训练机器人控制策略的优势在于，其并行化和规模远超现实世界——只需增加用于训练的计算资源，就能扩大训练规模（而在现实世界中，训练受到昂贵硬件和现实世界交互速度的限制）。

然而，早期的仿真软件并非专门为机器人设计，其接触和刚体动力学的准确性不足以生成可在现实世界中工作的策略。

2012年，一组工程师发布了MuJoCo——一个专门针对机器人领域需求设计的开源仿真器，具有高度准确的接触和刚体动力学计算功能。

此后，所有机器人领域的突破性仿真研究都在 MuJoCo进行的。

![](18_Physical_robotics入门补课+推荐阅读清单_img_18.jpg)

在仿真环境中训练控制策略面临着将策略从仿真转移到现实世界的挑战，这被称为sim-to-real问题。

[机器人学中的 Sim-to-Real Gap](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247489685&idx=1&sn=3f4a1d0b3adc968538394078eadeb191&scene=21#wechat_redirect)

仿真软件本身的任何不准确性都会在策略应用于现实世界时放大误差。特别是，在仿真环境中训练的强化学习策略往往会利用仿真中的不准确性来实现目标，而在现实世界中，实际的物理定律会阻止这些利用行为，导致策略失效。

这些问题通过域随机化（Domain Randomization）、动力学随机化（Dynamics Randomization）和仿真优化（Simulation Optimization）等技术得到了解决——在训练控制策略时，对物体纹理、光照条件甚至物理定律进行随机化处理。

这种方法有助于使策略对仿真与现实之间的差异具有鲁棒性，允许机器人学习一种通用的控制方法，而不依赖于特定的物理条件和定律，从而能够将现实世界视为其所学能力的另一个子集进行泛化。

![](18_Physical_robotics入门补课+推荐阅读清单_img_19.png)

所有这些进步都整合到了OpenAI的机器人手中——该机器人完全在MuJoCo中训练，展示了令人印象深刻的五指灵巧操作方块的能力。

##### 突破4：End-to-end Learning

最初，基于深度学习的机器人控制系统分别训练视觉和电机组件：训练视觉系统从相机中检测相关信息，并将特征传递给电机控制系统以采取行动。

在这种设置中，研究人员限制了感知和控制系统之间的信息流动。

这可能源于与我们在机器学习中早期手动特征工程和机器人中分层任务规划类似的偏见——我们倾向于偏好结构良好的系统，其中组件可以分组为可理解的功能角色。

![](18_Physical_robotics入门补课+推荐阅读清单_img_20.png)

然而，随着end-to-end visuomotor policies的引入，机器人专家开始将视觉和电机控制系统与单一目标联合训练，允许深度学习系统自主调整这些系统之间的信息流动，不受任何限制。

随后，BC-Z进一步验证了这种学习方法——它使用端到端训练，在机器人控制方面取得了最先进的成果，其机器人能够泛化到未见过的任务。

如今，所有现代机器人系统都采用这种方式构建，我们可以看到一个更广泛的趋势：训练越来越多的端到端系统，其中机器人问题的所有部分都通过单一目标函数联合训练。

##### 突破5：Tele-operation + Imitation Learning

#####

[机器人遥操作入门](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247485199&idx=2&sn=a62f302daf2e2e36344d08ed338afebf&scene=21#wechat_redirect)

[灵巧操作中的五种模仿学习方法解析](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247484510&idx=1&sn=153c04b3ba6687c3ff4c78563f19ae77&scene=21#wechat_redirect)[基于模仿学习的机器人操作：分类、演进、基准与挑战](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247488058&idx=1&sn=1c568ac8256de546b785aa69fbc57915&scene=21#wechat_redirect)[模仿学习的泛化能力](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247484802&idx=2&sn=25e04767453e695fb1c4aa420546e1dd&scene=21#wechat_redirect)

随着我们在仿真环境中的深度强化学习取得进展，我们也逐渐意识到，要实现某种类型的泛化（如对新物体和新环境的泛化），我们需要转向现实世界数据。

要在仿真环境中实现能够应对现实世界环境丰富性的训练，需要创建一个复杂度和变异性与现实世界相当的仿真环境，这显然是难以实现的。

这促使了模仿学习的应用——通过人类操作现实世界机器人（即遥操作）收集演示数据，然后让深度学习策略学习模仿人类行为。

Behavior Cloning、Inverse Reinforcement Learning, IRL和Generative Adversarial Imitation Learning, GAIL等算法是早期尝试从人类行动中推断控制策略的方法，这些方法假设人类演示代表最优策略。

然而，早期训练控制策略的尝试往往缺乏足够的数据来应对专家未展示的未见过的场景，这催生了DAgger算法，有助于在训练过程中扩充数据集，提供足够的数据。

随后，BC-Z等模型利用这些技术证明，通过模仿学习从遥操作数据中训练控制策略可能是一种有效的策略。

![](18_Physical_robotics入门补课+推荐阅读清单_img_21.png)

最近，低成本遥操作硬件系统ALoHa的开发，为训练模型提供了相对廉价的现实世界机器人数据标准。

##### 突破6：Robotic Transformers

##### ![](18_Physical_robotics入门补课+推荐阅读清单_img_22.png)

LLM在Transformer架构方面的近期进展，推动了Transformer和互联网规模数据在机器人领域的应用。

谷歌DeepMind的机器人RT1等模型表明，在大量图像、文本和机器人控制数据上训练的Transformer能够取得最先进的成果，验证了Transformer架构在机器人领域的应用价值。

随后，SayCan和RT2表明，多模态VLM可以通过微调来执行机器人规划和控制，这与早期最成功的大语言模型（如GPT-2和GPT-3）的预训练和微调范式相似。

RT2引入了Vision-Language-Action, VLA模型范式，这是当前机器人控制领域的最先进技术。

随后，Action Chunking Transformer, ACT允许控制策略预测多个时间步的下一系列动作，而不仅仅是单个动作，从而实现更平滑和协调的执行器控制。

在机器人领域中使用预训练的开源VLM，是深度学习近期进展对机器人技术的最大贡献之一，也可以说是机器人技术重新受到关注的主要原因之一。

更多内容可参考VLA合集[ICLR 2026 VLA 研究现状](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247489392&idx=1&sn=d6ed355dd91afea7fcb6b56ebe0b7437&scene=21#wechat_redirect)[走出实验室：VLA的现实考验](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247488184&idx=1&sn=67895e58b7604de7090e17fb1542eb4f&scene=21#wechat_redirect)

##### 突破7：Cross-embodiment

Physical Intelligence的首个机器人基础模型pi0引入了另一组令人印象深刻的架构和训练创新。

他们在来自多种不同机器人硬件系统的数据（跨本体数据集）上训练模型，使其能够通过少量微调泛化到新的硬件。

![](18_Physical_robotics入门补课+推荐阅读清单_img_23.jpg)

这代表了一种令人印象深刻的泛化形式，可能有助于缓解对机器人硬件随时间进行调整的担忧，同时也为开发可在所有硬件架构上工作的单一机器人基础模型提供了可能。

跨本体训练似乎实际上可以通过允许机器人从机器人的具体细节中分离出世界模型动力学的相关方面，从而提高机器人控制能力，实现新的泛化水平。

### 2.3 泛化能力（Generalization）

现在，我们已经介绍了推动机器人技术达到当前前沿水平的创新成果，我们可以评估最先进机器人的能力，以了解：[1] 它们的泛化能力达到了何种程度；[2] 要实现通用机器人，我们还需要走多远。

[随笔-我眼中的具身智能](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247486556&idx=1&sn=e89ca160bc0a9c5355471ed529005ec9&scene=21#wechat_redirect)

尽管在过去30年中，机器人技术的研究方法多种多样，但如今的前沿已收敛于一种相对直接的方法——基于Transformer的端到端训练，结合互联网规模的预训练数据和手动收集的遥操作数据集。

这种方法本质上是RT2和ACT成果的结合，其中pi0是目前已公开的最令人印象深刻的模型。

这些模型展示了以下泛化能力：

- Objects——VLA模型已展示出强大的能力，能够识别各种物体的存在并理解它们何时有用。
- Environments——由于预训练视觉语言模型的通用视觉智能能力，VLA模型可以在多种不同的环境中运行。
- Reasoning——高级推理已接近解决，LLM为大多数现实世界任务提供了足够的问题解决能力。
- Hardware——pi0展示的跨实体成果表明，开发可跨硬件运行的机器人基础模型是可能的。然而，值得注意的是，pi0是在所有使用简单抓取器的机器人上训练的，要在五指操作器上实现这一方法，可能需要更大规模的数据。
- Manipulation——机器人距离能够操作大多数物体仍有很大差距。人类操作物理物体的方式多种多样，极其复杂，而机器人仅展示了执行数据集中直接包含的操作技能（如抓取和释放）的能力，在这方面的泛化能力非常有限。

就与其他功能的差距而言，机器人操作目前是最大的发展障碍。

![](18_Physical_robotics入门补课+推荐阅读清单_img_24.png)

![](18_Physical_robotics入门补课+推荐阅读清单_img_25.png)

机器人在面对陌生物体、新环境和未知控制技能时仍然面临困难。在下一节中，我们将尝试分析实现机器人操作泛化所需的数据量。

当前的机器人能力已达到以下水平：

- 可以为特定任务手动收集数据集，并微调基于VLA+ACT的模型，以相对准确且具有误差校正能力的方式完成这些任务。
- 这些系统在相同任务的新场景中表现出一定的泛化能力，但在新的操作技能方面没有泛化能力。
- 要实现公开部署所需的可靠性和安全性，在所有方面（感知、规划、移动、灵巧操作）仍然存在重大技术挑战。

机器人感知和移动仍然在一定程度上独立于机器人的其他规划和控制部分。

由于机器人行业的保密性，我们并不确切知道这些系统如何与机器人的整体系统相连，但公司可能正在朝着所有模块端到端集成的方向发展。

## 3. Future

基于这些背景，我们现在可以尝试理解机器人行业将如何发展。

在过去几年中，特斯拉Optimus、Figure、1x、Physical Intelligence、Skild等公司以及多家中国公司已投入数十亿美元，以实现通用机器人技术的前景。

在本节中，我们将通过回答以下问题来分析这场竞争将如何展开：

- 开发通用机器人技术当前的技术障碍是什么？
- 我们将如何克服这一技术障碍？
- 实现这一目标需要什么样的商业策略？
- 实现这一目标需要多长时间？
- 谁最有可能赢得通用机器人领域的竞争？

### 3.1 约束条件（Constraints）

![](18_Physical_robotics入门补课+推荐阅读清单_img_26.png)

正如我们所看到的，当前的能力与通用机器人技术的需求仍有很大差距。

如今最先进的机器人能够在给定手动收集的特定任务数据集的情况下，自主学习新任务，但由于操作能力不足，它们远不能按需执行任意任务。

为了证明如今投入到人形机器人领域的估值和资金是合理的，它们需要达到能够在新任务和新环境中泛化并实现完全自主的水平。

近期LLM通过缩放定律获得的智能提升引发了广泛关注，这使得人们对机器人领域类似的进展曲线持乐观态度——这也是机器人技术重新受到关注的原因之一。

但要在机器人领域取得类似成果，需要做些什么？

正如我们所看到的，创建完全自主的通用机器人现在是一个深度学习问题，因此我们可以借助深度学习进展的7大约束条件（详见我的深度学习深入研究）来评估当前限制机器人技术进展的约束条件。

深度学习行业通过发明高吞吐量并行计算和优化的深度学习软件，推动了计算资源和计算效率的进步。最先进的人工智能芯片足以支持大规模训练运行，并且在人工智能行业的资金支持下正在迅速改进。

这也意味着我们拥有足够的计算资源来训练具有大量参数的模型——正如我们在近期生成模型中看到的，参数数量已达到万亿级别。因此，这些并非当前机器人技术进展的约束条件。

即使对于生成模型，能量尚未成为训练进展的约束条件，而且人工智能行业已经在通过开发更多核能来满足数据中心的能源需求，以应对这一未来约束。机器人技术距离遇到这一约束还很遥远。

多年来，优化与正则化技术已足够训练LLM和其他生成模型的成功训练就证明了这一点。

我们可以看到，上述所有约束条件都已被人工智能行业的近期进展所突破，这也是如今通用机器人技术的进展更具可行性的部分原因。

此外，随着VLA、ACT的近期出现，我们似乎已经拥有了创建高性能自主机器人所需的架构——pi0成功训练出能够自主叠衣服的机器人就证明了这一点。

随着数据量的增加，当前最先进的架构似乎可以扩展到具有巨大参数的模型，并展示出令人印象深刻的泛化能力。

我们尚未在接近LLM令人印象深刻成果的数据规模上训练过机器人模型。GEN-0的探索值得我们多多讨论。

因此，数据是当前限制机器人技术进展的约束条件。

基于这一点，让我们看看需要采取什么措施来克服这一数据约束。

### 3.2 Data Scale

[迈向万亿token：破解机器人GPT的数据瓶颈](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247489569&idx=1&sn=d184164833911bccd001eb156f927c82&scene=21#wechat_redirect)

过去5年的深度学习进展已经表明，缩放定律是有效的：给定足够的数据，我们可以增加参数数量并使用更多计算资源，以获得更好的模型和令人印象深刻的泛化能力。

![](18_Physical_robotics入门补课+推荐阅读清单_img_27.png)

对于LLM，一旦我们意识到这一点，就可以立即开始训练更大的模型，因为我们没有任何数据问题需要解决。

一旦我们了解到scaling laws的有效性，计算资源就已准备就绪NVIDIA推动了游戏GPU的前沿发展），我们通过Transformer的发明获得了合适的架构，最重要的是，我们拥有可用于训练的互联网规模数据。

但机器人领域并非如此。

机器人目前需要从足够相似的硬件系统中收集数据，这意味着很难重新利用来自任何地方的旧数据。相反，我们必须手动创建新的数据集。

从技术上讲，我们通过pi0已经看到，跨实体训练可以用于通过在其他机器人硬件上预训练的模型进行微调，来训练一个机器人的控制策略。

然而，该模型使用的硬件系统都是相似且相对简单的，在当前数据规模下，对于人形机器人等更复杂的硬件（带有五指手），这种方法可能无法奏效。

鉴于这些限制，任何想要创建通用人形机器人的公司都必须找到自己创建数据集的方法。

训练当前最先进的具有良好泛化能力的模型所需的数据规模相当于整个互联网的数据量。

LLM数据集以PB级的公开互联网数据（如Common Crawl数据集）、专有数据和授权数据为起点，通过去重和其他过滤方法，将其精简为几TB的高信号数据用于训练（对应万亿级别的标记）。

与此同时，我们可以看到，像Sora这样的视频模型在训练了万亿级别的标记后，仍然没有泛化到能够可靠地学习物理定律——而这正是机器人模型必须擅长的（这并非对Sora的悲观评价，该模型仍然非常令人印象深刻，并且会随着时间的推移不断改进）。

此外，尽管Sora和其他生成模型训练了万亿级别的标记，但在泛化理解物理定律方面仍然面临困难，这表明这是一个多么艰巨的问题。

训练一个优秀的LLM、多模态图像-语言模型或生成视频模型需要万亿级别的标记。

那么，训练一个优秀的通用机器人模型需要多少数据？

我们可以考虑机器人模型学习与其他问题的相对复杂性：

- 机器人技术代表了当今最复杂的深度学习问题，需要理解语言、高级推理、视觉、物理定律和物理操作。
- 莫拉维克悖论表明，这一问题的复杂性远超高级推理。
- 在万亿级视频标记上训练的生成模型仍然没有泛化到理解物理定律的细微差别。

我们可以通过查看当前最先进机器人模型所需的数据量来进行估算：

- BC-Z——使用了25,877次专家机器人演示（对应125小时的机器人运行时间），由7名操作员在100个任务和9种技能中收集。
- RT-1——使用了13万个场景，涵盖700个任务和13个机器人，在17个月内收集完成。
- ACT——每个任务使用30-60分钟的数据，共6个任务，每个任务400-700个时间步，每个任务50次演示（总计120,000个时间步）。
- pi0——使用了9.03亿个时间步，涵盖68个任务。
- GEN-0——270,000 小时的真实世界多样化操作数据，并且每周以 10,000 小时的速度增长

这些数据集通常需要在多个月内跨多个任务收集，其中一些已经接近非常大的标记数量。

例如，对于pi0，假设每张图像256个标记，再加上文本指令和传感器数据的各种标记（为保守起见，我们假设每个时间步总计250个标记），它们已经在大约2500亿个标记上进行了训练，但仍远未达到技能级别的泛化。

除了机器人问题本身的更高复杂性外，上述数字均反映了使用简单抓取器（带有2个无关节手指）的模型的数据集规模——这与五指手相比，问题难度要低几个数量级。

![](18_Physical_robotics入门补课+推荐阅读清单_img_28.png)

（正在消化generalistai带来的冲击）

![](18_Physical_robotics入门补课+推荐阅读清单_img_29.png)

GEN-0 实验直接证明，机器人模型对大规模数据的吸收能力，完全受限于自身参数规模，且存在非线性相变：

- 1B 参数模型（低于阈值）：面对复杂传感运动数据时会出现 “ossification（僵化）”，即使输入更多数据，模型权重也无法吸收新信息，数据规模再大也无法提升性能 —— 这解释了原文中 pi0（虽达 250B token 训练量，但模型体量未明确突破阈值）难以实现技能泛化的核心原因。
- 6B 参数模型（接近阈值）：开始能从大规模预训练数据中获益，展现基础多任务能力，但数据利用率低，需海量数据才能抵消 “边际效益递减”。
- 7B+ 参数模型（突破阈值）：实现 “数据吸收质变”，能内化大规模物理交互数据，下游任务仅需数千步微调即可复用预训练成果 —— 这意味着，当模型达到 7B+ 体量后，数据规模的增长才能真正转化为泛化能力，数据的 “规模价值” 才被激活。

得益于遍布全球的硬件网络以及数千台数据采集设备和机器人，Generalist有27 万小时真实世界操作轨迹数据，每周新增超过 1 万小时，但是外部无从得知他们的合作方名单和数据管理方式，因此接下来还是讨论一般情况。

[GEN-0：物理交互驱动的Scaling Laws探索](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247490399&idx=1&sn=ac3c6d6d13f7d0b2a3949f175c887ceb&scene=21#wechat_redirect)

### 3.3 Data Collection

### ![](18_Physical_robotics入门补课+推荐阅读清单_img_30.png)

要接近我们更大的数据规模，大概3条前进路径：

1. 重新利用互联网数据（Repurpose internet data）
2. 在仿真环境中训练（Train in simulation）
3. 收集遥操作数据（Collect tele-operation data）

[Yang Gao ：Manipulation 数据金字塔](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247490300&idx=1&sn=e2607a794a71ae9c05acc63b48cd6d33&scene=21#wechat_redirect)

#### 1. 重新利用互联网数据

一种方法是尝试使用网上可用的多样化视频数据。这些视频中有许多部分包含人类移动和操作物体的内容，可用于推断操作技能的先验知识。

Skild声称已经通过这种方法取得了令人印象深刻的泛化成果。但这种方法可能仅适用于改进预训练。

实际上，机器人需要来自正确相机角度的数据和与其实硬件匹配的精确传感器数据；大多数视频数据无法满足这些约束条件进行重新利用。此外，大多数在线视频数据需要经过过滤，以找到包含有用操作和运动片段的视频。

这种方法不太可能为机器人泛化提供足够的信号，而且我们已经看到，在类似视频数据上训练的视频模型无法理解物理原理。

Skild可能已经取得了令人印象深刻的最先进成果，类似于Physical Intelligence通过其预训练+微调方法所展示的成果。

在Forbes的融资公告中，他们表示“使用Skild人工智能模型的机器人还展示出了‘涌现能力’——一些它们从未被训练过的全新能力。这些能力通常很简单，例如捡起滑落的物体或旋转物体。”

这表明其泛化水平可能不会超过Physical Intelligence所展示的水平，尽管由于他们尚未公开发布结果，我们无法确定。

#### 2. Simulation

在仿真环境中训练可以提供近乎无限的数据规模，因为我们可以通过增加计算资源来并行化训练。它还提供了更可重复的结果，并且由于仿真数据更容易生成，我们可以使用时间效率更高但样本效率更低的训练算法——无需从每个数据点中提取最大信号。

[从仿真到现实：为何机器人基础模型离不开真实数据？](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247487156&idx=1&sn=4fb47d93af47a986c6c81aaa73b32beb&scene=21#wechat_redirect)

然而，正如我们所讨论的，仿真可以用于学习特定的控制策略，但它无法提供实现对新环境、新物体和新技能真正泛化所需的现实世界复杂性。

要在仿真环境中实现足够的复杂性，需要构建接近现实世界复杂性的仿真世界。

这一问题并非不可能解决。例如，一些人考虑使用生成人工智能学习的世界模型，从现实世界中提取规律，并构建具有更多机器人系统训练所需宝贵复杂性的仿真环境。

然而，我们已经看到，当前最先进的模型（如Sora）学习的世界模型仍然无法理解物理交互，这让人质疑它们对机器人仿真的真正价值。

未来可能会开发出更复杂的仿真软件，使我们能够充分利用在仿真环境中训练机器人的诸多优势，1x的首席技术官Eric Jang认为，这是实现通用机器人技术的必要条件。

[Yuke Zhu : 迈向通用人形机器人](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247490233&idx=1&sn=b1b2b72df6bdb4868d44b61aff4457b9&scene=21#wechat_redirect)

#### 3. Real World Data

鉴于需要在现实世界的丰富复杂性上进行训练，前进的唯一路径似乎是从现实世界中收集数据。

在我们实现能够在现实世界中运行的完全自主机器人（这正是我们需要数据来创建的）之前，混合自主和遥操作将是收集此类格式数据的唯一路径。

这就是为什么如今几乎所有机器人公司都从遥操作或特定任务自主方法开始创建其数据集。

他们的策略是使用人类操作员或特定任务机器人在现实世界中进行部署，然后利用这些部署收集数据并开发自主能力。

我们用于创建前沿生成模型的互联网规模数据集，都是通过数十年的网络效应形成的，为世界创造了数万亿美元的价值。这使得生成如此规模的数据集在经济上可行。

如果我们现在尝试直接投入资金创建类似的数据集来训练LLM，似乎很难复制出与互联网数据质量相当的数据集。

但这与我们如今在机器人领域所做的事情类似。

要使这一策略奏效，部署的机器人需要能够产生收入，或者机器人公司需要能够获得可靠且持续的资金流。

因此，选择正确的市场和问题作为起点至关重要。

##### 劳动力套利（Labor Arbitrage）

要可持续地收集数据，机器人需要执行当前机器人系统能够胜任的任务。

实现这一目标的一条路径是通过遥操作进行劳动力套利——如今，来自海外的廉价劳动力可以通过遥操作在国内使用。这个话题可参考:[机器人遥操：在云端上班的“新蓝领”](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247489785&idx=1&sn=42f96d53b619e538c748f5987ea3a279&scene=21#wechat_redirect)

仅靠廉价劳动力可能不足以让客户认可其效用，因此人形机器人最合理的做法是接管人类无法或不愿从事的工作。

![](18_Physical_robotics入门补课+推荐阅读清单_img_31.png)

##### 数据信号（Data Signal）

这种方法的另一个限制是，数据必须实际具有足够的信号来支持通用机器人技术。

即使机器人成功部署，它们也必须部署在能够收集具有有用变异性数据的场景中。

将机器人部署到工厂中，让它们在受控环境中重复执行相同的任务，不太可能产生有助于泛化的新数据。

十年前，已经有一波工业自动化公司采用了从特定自动化任务起步，之后再进行泛化的理念。这些公司都未能收集到足够的数据进行泛化，而且大多数已经完全失败。

![](18_Physical_robotics入门补课+推荐阅读清单_img_32.png)

因此，我们实际上需要高质量的部署来获取数据：在现实世界中进行部署，收集的数据集具有足够的变异性。

如何实现这一点？

有几种可行的策略：

- 消费级机器人可以从家庭中的各种任务和配置中收集数据。
- 户外机器人可以从各种场景中收集数据，但目前在这一领域可能没有具有经济价值的用例。
- 用于工业自动化的人形机器人。
- 开发者生态路线

![](18_Physical_robotics入门补课+推荐阅读清单_img_33.png)

消费级机器人非常适合收集数据，但人形机器人似乎不太可能在短期内准备好面向消费者。

事实上，消费者可能是最后一个机器人应用场景——在家庭中部署机器人需要最高的安全约束，消费者对系统错误的容忍度可能更低，而且遥操作似乎不太可能成为大多数消费者的理想选择。

[1X发布之后，浅聊家用人形机器人](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247490170&idx=2&sn=6958f6ac5cb1124b56b6b467d79b10ec&scene=21#wechat_redirect)

基于所有这些原因，似乎最合理的做法是继续为单个工业和商业自动化任务手动训练机器人，将这些数据用于提高自主能力并获得更多部署机会，最终通过任务和观察环境的多样性，获得足够的数据以实现广泛泛化。

这正是Optimus和Figure所采取的策略。

##### 需要做些什么？

考虑到所需的数据规模和部署速度，这一过程将非常缓慢，并且在机器人真正成为客户的经济明智选择之前，可能需要大量的资金投入来支持初始机器人的部署。

这需要：

- 构建完整的硬件供应链和制造流程
- 收集大量数据
- 在真正高性能的自主机器人准备好面向世界之前，可能需要消耗大量资金

鉴于这一现实条件，只有得到大型收入来源支持的公司才能承受这种开发成本。

这类似于人工智能行业的重组——如今，每个大型人工智能实验室都有一家大型科技公司收购其大量股份，以确保它们获得资金和计算资源。

Figure和1x最终会被大型科技公司大量收购，作为它们在人形机器人领域的赌注吗？

考虑到一些现实背景，机器人领域似乎并不适合初创公司获胜。

部分投资人认为Tesla凭借Optimus赢得人形机器人领域的竞争似乎比较有优势：

- 特斯拉本质上是一家机器人公司，而不仅仅是汽车公司。
- 他们的车辆都具有先进的感知和规划能力。他们拥有自己的专有SLAM算法，训练了用于执行器控制的大型神经网络和视觉系统，并拥有用于机器人推理的定制芯片。
- 他们拥有开发这些系统所需的所有内部工程专业知识。
- 他们拥有构建大规模硬件和制造供应链的专业知识。

从这个意义上说，他们在解决机器人问题方面拥有20年的组织能力先发优势。

Elon似乎擅长解决传统上困难的工程问题——他在解决此类问题方面积累了个人运营专业知识、工程判断力和组织人才。当然，很难量化这一点的程度。

重要的是，Optimus将能够无限期地获得特斯拉产生的收入流——随着人形机器人时间表的延长，这可能会被证明是有价值的。这是其他任何通用机器人公司目前都不具备的优势。

开发人形机器人是特斯拉核心技能的自然延伸，这也是他们能够通过Optimus 2如此迅速地赶上人形机器人前沿的原因。

![](18_Physical_robotics入门补课+推荐阅读清单_img_34.jpg)

最重要的一点不是特斯拉在机器人技术方面拥有技术壁垒，而是他们在20年的经验中积累了处理通用机器人技术这类工程挑战的组织基因——世界可能低估了这一资产在人形机器人领域竞争中的价值。

[机器人的门槛（上）中国崛起](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247485339&idx=1&sn=466ec08aca84787fa35862a011791753&scene=21#wechat_redirect)[机器人的门槛（下）美国的补救](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247485339&idx=2&sn=335cc287c620d62910a248b58fa2bae3&scene=21#wechat_redirect)

## 4. Reflections

### 4.1 Secrecy

直到大约3年前，深度学习行业的进展几乎完全通过公开研究发表，之后实验室开始将研究私有化，以保持其技术的专有性。

与此同时，在过去几十年中，机器人技术的发展几乎完全是保密的——Boston Dynamics等公司和中国公司取得了令人印象深刻的成果，但没有发表任何论文记录。

事实上，在机器人领域的几乎所有方面，包括SLAM算法、移动、灵巧操作、路径规划等，前沿技术几乎都是专有的。

这使得推断当前最先进技术的水平变得更加困难，尽管像Physical Intelligence等少数发表公开研究的公司有助于我们做出有根据的猜测。

### 4.2 Nature's Engineering

研究机器人技术让我们对现实世界的复杂性以及人类电机控制的令人印象深刻的能力有了新的认识——这是在其他任何领域都难以获得的。

它凸显了一个事实：人类的身体和大脑实际上是解决与机器人相同的强化学习问题的方案——在现实世界中实现目标导向的行动。

我们的软件和硬件是通过自然选择过程优化的。

如今，机器人研究中也在发生类似的过程。

人类往往对应该如何工作的系统有先入为主的观念（结构良好的符号系统，具有可理解的组件，以分层结构整合）。但优秀研究的选择标准会筛选掉这些想法，揭示实际有效的方法。

在这一过程中，我们开始看到，机器人技术的正确方法正迅速向重新设计人类大脑的方向靠拢。

为了创建机器人系统，我们现在正朝着创建单一端到端系统的方向发展——这些系统通过联合优化，不同组件通过不同的架构提供不同的归纳偏置，为感知、规划和控制中的特定子问题服务。

这正是人类大脑的架构方式。

此外，我们正朝着基于好奇心的学习以及预训练和微调训练方法（大脑在实时情况下不断进行的过程）的方向发展。

最终，我们需要在深度学习系统中构建大脑的其他功能（如长期记忆），以改进我们的机器人系统。

随着我们越来越接近通用人形机器人技术，我们也越来越接近重新设计整个人类。

![](18_Physical_robotics入门补课+推荐阅读清单_img_35.png)

## Resources

![](18_Physical_robotics入门补课+推荐阅读清单_img_36.png)

### Perception

- SLAM - Simultaneous Localization and Mapping: Part I (2006), Hugh Durrant Whyte and Tim Bailey
- SIFT - Distinctive Image Features from Scale-Invariant Keypoints (2004), David G. Lowe
- ORB - ORB: an efficient alternative to SIFT or SURF (2011), Ethan Rublee et al.
- ORB-SLAM - ORB-SLAM: a Versatile and Accurate Monocular SLAM System (2015), Raul Mur-Artal et al.
- DROID-SLAM - DROID-SLAM: Deep Visual SLAM for Monocular, Stereo, and RGB-D Cameras (2021), Zachary Teed and Jia Deng

### Planning

- A-star - A Formal Basis for the Heuristic Determination of Minimum Cost Paths (1966), Peter E. Hart et al.
- PRM - Probabilistic Roadmaps for Path Planning in High-Dimensional Configuration Spaces (1996), Lydia E. Kavraki et al.
- RRT - Rapidly-Exploring Random Trees: A New Tool for Path Planning, Steven M. LaValle
- CHOMP - CHOMP: Gradient Optimization Techniques for Efficient Motion Planning (2009), Nathan Ratliff et al.
- TrajOpt - Finding Locally Optimal, Collision-Free Trajectories with Sequential Convex Optimization (2013), John Schulman
- STRIPS - STRIPS: A New Approach to the Application of Theorem Proving to Problem Solving (1971), Richard E. Fikes and Nils J. Nilsson
- Max-Q - Hierarchical Reinforcement Learning with the MAXQ Value Function Decomposition (1999), Thomas G. Dietterich
- PDDL - PPDL2.1: An Extension to PDDL for Expressing Temporal Planning Domains (2003), Maria Fox and Derek Long
- ASP - What Is Answer Set Programming? (2008), Valdimir Lifschitz
- Clingo - Clingo = ASP + Control: Preliminary Report (2014), Martin Gebser et al.

### Classical Control

- Classical Control - Modern Robotics: Mechanics, Planning, and Control (2019), Kevin M. Lynch and Frank C. Park
- Model Control - Model learning for robot control: A survey (2011), Duy Nguyen Tuong and Jan Peters

### Reinforcement Learning

- MDP - Reinforcement Learning: A Survey (1996), Leslie Pack Kaelbling et al.
- Atari - Playing Atari with Deep Reinforcement Learning (2013), Volodymyr Mnih et al.
- A3C - Asynchronous Methods for Deep Reinforcement Learning (2016), Volodymyr Mnih et al.
- TRPO - Trust Region Policy Optimization (2015), John Schulman et al.
- GAE - High-Dimensional Continuous Control Using Generalized Advantage Estimation (2015), John Schulman et al.
- PPO - Proximal Policy Optimization Algorithms (2016), John Schulman et al.
- DDPG - Continuous control with deep reinforcement learning (2015), Timothy P. Lillicrap et al.
- SAC - Soft Actor-Critic: Off-Policy Maximum Entropy Deep Reinforcement Learning with a Stochastic Actor (2018), Tuomas Haarnoja et al.
- Curiosity - Large-Scale Study of Curiosity-Driven Learning (2018), Yuri Burda et al.

### Simulation

- MuJoCo - MuJoCo: A physics engine for model-based control (2012), Emanuel Todorov et al.
- Domain Randomization - Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World (2017), Josh Tobin et al.
- Dynamics Randomization - Sim-to-Real Transfer of Robotic Control with Dynamics Randomization (2017), Xue Bin Peng et al.
- OpenAI Dexterous Manipulation - Learning Dexterous In-Hand Manipulation (2018), Marcin Andrychowicz et al.
- Simulation Optimization - Closing the Sim-to-Real Loop: Adapting Simulation Randomization with Real World Experience (2018), Yevgen Chebotar et al.

### Imitation Learning

- ALVINN - ALVINN: An Autonomous Land Vehicle in a Neural Network (1988), Dean A. Pomerleau
- DAgger - A Reduction of Imitation Learning and Structured Prediction to No-Regret Online Learning (2010), Stephane Ross
- IRL - Apprenticeship Learning via Inverse Reinforcement Learning (2012), Pieter Abbeel and Andrew Y. Ng
- GAIL - Generative Adversarial Imitation Learning (2016), Jonathan Ho and Stefano Ermon
- MAML - Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks (2017), Chelsea Finn et al.
- One-Shot - One-Shot Imitation Learning (2017), Yan Duan et al.

### Locomotion

- ZMP - Zero-Moment Point: Thirty Five Years of Its Life (2004), Miomir Vukobratovic and Branislav Borovac
- Preview Control - Biped Walking Pattern Generation by using Preview Control of Zero-Moment Point (2003), Shuuji Kajita et al.
- Biped - Reinforcement Learning for Versatile, Dynamic, and Robust Bipedal Locomotion Control (2024), Zhongyu Li et al.
- Quadruped - Learning Quadrupedal Locomotion over Challenging Terrain (2020), Joonho Lee et al.

### Generalization

- E2E - End-to-End Training of Deep Visuomotor Policies (2015), Sergey Levine et al.
- BC-Z - BC-Z: Zero-Shot Task Generalization with Robotic Imitation Learning (2022), Eric Jang et al.
- SayCan - Do As I Can, Not As I Say: Grounding Language in Robotic Affordances (2022), Michael Ahn et al.
- RT1 - RT-1: Robotics Transformer for Real-World Control at Scale (2022), Anthony Brohan et al.
- ACT - Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware (2023), Tony Z. Zhao et al.
- VLA - RT-2: Vision-Language-Action Models Transfer Web Knowledge to Robotic Control (2023), Anthony Brohan et al.
- Pi0 - π0: A Vision-Language-Action Flow Model for General Robot Control (2024), Kevin Black et al.

---

欢迎“点赞”、“收藏”、“在看” 三连

可添加微信交流（备注 姓名+研究方向/业务方向）

![](18_Physical_robotics入门补课+推荐阅读清单_img_37.jpg)
