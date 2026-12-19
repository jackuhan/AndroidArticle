原文地址：https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247497840&idx=1&sn=dcf338407b9b182eace3de48bccd9df4&scene=21

# 40 Jim Fan：Robotics' End Game

公众号：human five | 作者：Jim Fan | 发布时间：2026-05-02 09:24

![封面图](40_Jim_Fan：Robotics'_End_Game_img_01.jpg)


Jim Fan，任职于 Nvidia、带领embodied autonomous research group，他再次做客Sequoia Capital AI Ascent，提出观点：机器人行业正进入 end game，且整套发展范式早已成型。

他详解了自己所说的the great parallel：机器人正在复刻 LLM 的发展路径 —— 从预训练、推理再到 auto research；只是用world models 替代language models、egocentric video 替代teleoperation、world action models替代VLA paradigm。过程中他分享：为何认为 2–3 年内就能通过physical Turing test；为何当下compute now equals environment equals data；以及为何这一代人恰逢其时，刚好能够攻克机器人领域难题。

## 1. 开场介绍

**Jim Fan**。负责领导**NVIDIA**的**具身自主研究Embodied Autonomy Research**团队。

![](40_Jim_Fan：Robotics'_End_Game_img_02.jpg)

那是 2016 年的一个夏日，就在我们现在所在的这间办公室里。有一个穿着亮面皮夹克、肌肉发达的人，搬着一个巨大的金属托盘走进来。在这块金属板上，他写道：**“致 Elon 与 OpenAI 团队，致计算与人类的未来，我向你们呈现全球首款 DGX1。”**

![](40_Jim_Fan：Robotics'_End_Game_img_03.jpg)

那是我第一次见到**Jensen**。和所有优秀的实习生一样，我立刻冲过去排队，在上面签下了自己的名字。你们能找到我的签名吗？我的名字就在这里。

## 2. 深度学习发展回顾

那时候，我完全不知道自己签下的意味着什么。而接下来发生的一切，没有人比**ilya**本人描述得更贴切：**如果你相信深度学习，深度学习也会全力相信你。** 天呐，深度学习确实毫无保留地相信了我们所有人。

![](40_Jim_Fan：Robotics'_End_Game_img_04.png)

三步关键演进，历时六年，就将我们带到了今天：

1. 2020 年：**GPT-3** 预训练，**Next Token Prediction**的核心是学习语法规则、语言结构，模拟思维、代码与文本序列的生成规律。
2. 2022 年：**InstructGPT** 采用**SFT**，通过**RL**让模型对齐并执行有用任务、完成推理，超越模仿学习。
3. 2024年：OpenAI o1自动研究，让整个技术迭代速度超越人类极限。

![](40_Jim_Fan：Robotics'_End_Game_img_05.png)

就像 Andrej 所说，所有实验室都在挑战最终关卡。对于**LLM**而言，我们正处在终局之战的核心阶段。说实话，我非常羡慕。看看 Andrej 当时多开心，脸上洋溢着笑容。OpenAI 的团队正经历着人生中最盛大的狂欢，他们在名为**Mythos**的神奇算力集群上全速冲刺**AGI**。

![](40_Jim_Fan：Robotics'_End_Game_img_06.png)

## 3. 机器人领域的“终极对决”

为什么机器人领域不能分一杯羹呢？

![](40_Jim_Fan：Robotics'_End_Game_img_07.png)

所以，和所有严谨的科学家一样，我“借鉴”了成功思路，给它起了个新名字——**The Great Parallel**。我们不再模拟文本序列，转而模拟**Next Physical World State**；随后通过**Action Fine‑tuning**，将模拟结果对齐到真实机器人所需的核心场景；最后用**RL**完成最后一步落地。

这就是借鉴**LLM**成功经验的核心逻辑：打不过，就加入。

请和我一起开启新篇章——**机器人：终局之战Robotics: The Endgame**。

![](40_Jim_Fan：Robotics'_End_Game_img_08.jpg)

这场终局之战该怎么打？核心就两件事：**Model Strategy**与**Data Strategy**。

## 4. 模型策略：从 VLA 到世界行动模型 WAM

### 传统范式：VLA 视觉‑语言‑动作模型

过去三年，主流是**Vision‑Language‑Action**，**Pi**、**GROOT**等模型都属于这一类别。这类模型默认由**VLM**完成预训练，再在顶部接入动作输出头。但本质上，它们更像是**LVLA**模型——绝大多数参数都分配给语言，语言是一等公民，视觉与动作次之。

![](40_Jim_Fan：Robotics'_End_Game_img_09.png)

从设计上看，**VLA**擅长编码知识与名词，但对物理规律、动词动作的建模能力很弱，结构上“头重脚轻”且重心错位。

![](40_Jim_Fan：Robotics'_End_Game_img_10.jpg)

我最喜欢 VLA 论文里的一个例子：“把可乐罐移到泰勒・斯威夫特的照片旁”。模型从未见过泰勒・斯威夫特，却能完成泛化。但这并非我们想要的预训练能力。

### 新一代范式：世界模型与视频物理涌现

![](40_Jim_Fan：Robotics'_End_Game_img_11.jpg)

它就是我们口中的**AI Video Slop**。但认真看，这些视频模型正在**内部学习模拟下一个世界状态**。模型自主学会了重力、浮力、光照、反射、折射等物理规律，这些都没有被硬编码，物理规则是通过大规模预测下一个像素块自然涌现的。

![](40_Jim_Fan：Robotics'_End_Game_img_12.jpg)

甚至**视觉规划能力Visual Planning**也会涌现。

看 Video Model 如何解迷宫：它在像素空间中向前推演仿真来解题。请注意右下角这个我最喜欢的案例 ——Veo-3 发现：只要不被观测，几何结构都可以忽略。

![](40_Jim_Fan：Robotics'_End_Game_img_13.jpg)

我称之为物理涌现。

### Dream Zero 与 WAM

![](40_Jim_Fan：Robotics'_End_Game_img_14.jpg)

接下来介绍**Dream Zero**：这是一种全新的策略模型，能预测未来几秒的场景，并据此执行动作。**Dream Zero**能联合解码**Next World State**与**Next Action**，进而实现**Zero‑shot**解决训练中从未见过的任务与动作指令。

![](40_Jim_Fan：Robotics'_End_Game_img_15.jpg)

我们把这类新模型命名为**世界‑动作模型World Action Models, WAM**。

![](40_Jim_Fan：Robotics'_End_Game_img_16.jpg)

让我们为我们的老朋友**VLA**默哀片刻。它们曾贡献卓著，安息吧。**世界‑动作模型万岁！**

## 5. 数据策略：从遥操作到传感化人类数据

### 传统黄金时代： Teleoperation

过去三年是**遥操作Teleoperation**的黄金时代：VR 头显、极致优化的传输延迟，还有那些看起来像中世纪刑具的复杂设备。整个行业投入巨大，研发过程充满挑战。

![](40_Jim_Fan：Robotics'_End_Game_img_17.jpg)

但遥操作有物理极限：单台机器人每天最多采集 24 小时数据。

![](40_Jim_Fan：Robotics'_End_Game_img_18.jpg)

### 突破方案：UMI 与 DexUMI

如何突破瓶颈？方法很简单：**把机器人手“戴”在自己手上**。

![](40_Jim_Fan：Robotics'_End_Game_img_19.jpg)

这就是**Universal Manipulation Interface**，一个看似简单却极具颠覆性的创意：将机器人执行器戴在手上，直接采集人类操作数据，无需机器人本体参与。

![](40_Jim_Fan：Robotics'_End_Game_img_20.jpg)

去年，我们更进一步，设计了与**五指灵巧机器人手**一对一映射的外骨骼设备，命名为**DexUMI**。我们用这些数据训练机器人策略，眼前看到的是**完全自主**的策略**轨迹生成rollout**，全程**零遥操作数据**参与训练。

![](40_Jim_Fan：Robotics'_End_Game_img_21.png)

![](40_Jim_Fan：Robotics'_End_Game_img_22.jpg)

![](40_Jim_Fan：Robotics'_End_Game_img_23.jpg)

### 终极范式：EgoScale 与第一视角视频

我们需要机器人领域的**FSD完全自动驾驶**：数据采集要无感、融入背景，从而全面捕捉人类在各类场景、各类高经济价值劳动中的灵巧操作能力。

![](40_Jim_Fan：Robotics'_End_Game_img_24.jpg)

隆重介绍**EgoScale**：该模型 99.9% 的训练数据来自**人类第一视角视频Human Egocentric Videos**，最终实现端到端策略——直接从相机像素映射到**22 自由度高灵巧机器人手**，全程完全自主。

![](40_Jim_Fan：Robotics'_End_Game_img_25.jpg)

![](40_Jim_Fan：Robotics'_End_Game_img_26.jpg)

我们用**2.1 万小时野外人类第一视角数据**对 EgoScale 进行预训练，**零机器人数据**参与；预训练阶段预测手部关节与手腕姿态；**动作微调Action Fine‑tuning**阶段仅采集**50 小时高精度动作捕捉手套数据**与**4 小时遥操作数据**——4 小时遥操作占比不到训练总量的 0.1%。

![](40_Jim_Fan：Robotics'_End_Game_img_27.jpg)

这项研究最有趣的发现是：我们找到了**Neural Scaling Laws for Dexterity**——预训练时长与最优验证损失之间呈现清晰的对数线性关系。

![](40_Jim_Fan：Robotics'_End_Game_img_28.png)

![](40_Jim_Fan：Robotics'_End_Game_img_29.png)

我在此做几个预测：

1. 未来一两年，遥操作的占比会持续下降，直至几乎可以忽略；
2. 针对不同硬件与场景，会出现一批定制化可穿戴数据设备；
3. 机器人领域的核心数据来源，最终会是**第一视角视频**。

让我们为我们的老朋友**遥操作**默哀片刻。它曾贡献卓著，安息吧。**Sensorized Human Data万岁！**

![](40_Jim_Fan：Robotics'_End_Game_img_30.jpg)

## 6. 仿真环境与计算范式革新

所有前沿**LLM**实验室都投入巨额预算，采购数百万个代码环境用于**RL强化学习**。机器人领域同理，我们急需规模化扩展仿真环境。

[𝗣𝗟𝗗:自我改进VLA模型的残差RL机制](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247490114&idx=2&sn=1c6acf9a12838818e706f21833e0c015&scene=21#wechat_redirect)

![](40_Jim_Fan：Robotics'_End_Game_img_31.jpg)

### Real‑to‑Sim‑to‑Real

比如，用**iPhone**拍摄一张照片，通过**3D 场景扫描流程**提取所有物体，再在经典物理仿真器中自动重建。这些扫描后的物体都具备可交互属性，我们还能在仿真中无限生成变体，我们称之为**Digital Cousins**。

![](40_Jim_Fan：Robotics'_End_Game_img_32.jpg)

现在，iPhone 变成了便携式世界扫描仪。这个流程我们称之为**Real‑to‑Sim‑to‑Real**，通过这种方式，我们能规模化将物理世界映射到数字世界。

### Dream Dojo

隆重介绍**Dream Dojo**：它基于视频世界模型，将其打造为完整的神经仿真器。**Dream Dojo**输入连续动作信号，实时输出下一帧 RGB 画面与传感器状态。你眼前看到的所有像素，都不是真实拍摄的。

**Dream Dojo**通过纯数据驱动方式，自主学习并适配不同机器人的运动机制，全程**无物理方程、无图形引擎**参与。

### 新计算范式

机器人领域全新的后训练范式是：**Massively Parallel RL System**——少量实体机器人工作站、大量图形核心负责场景扫描、海量推理算力运行世界模型。

![](40_Jim_Fan：Robotics'_End_Game_img_33.png)

或者用公式概括：

## 7. 机器人技术三大里程碑

我喜欢把我的研究比作在**人类文明科技树**上解锁游戏成就。机器人领域还有三项成就待解锁，完成之后，我就可以退休了。

![](40_Jim_Fan：Robotics'_End_Game_img_34.jpg)

![](40_Jim_Fan：Robotics'_End_Game_img_35.jpg)

### 第一项：通过 Physical Turing Test

![](40_Jim_Fan：Robotics'_End_Game_img_36.jpg)

在各类日常活动中，人类无法区分任务是由人类还是机器人完成。物理图灵测试的核心是**单位能量输入、单位劳动输出**。这项突破大概还需要 2-3 年。

### 第二项： Physical API

![](40_Jim_Fan：Robotics'_End_Game_img_37.jpg)

一整支机器人机队，能像软件一样，通过**API**与命令行完成配置、调度。

拥有物理 API 后，我们将实现**Lights‑Out Factories**——本质是**Printers of Atoms**：输入 Markdown 格式设计文件，输出完全自主组装的成品；还能实现自动化实验室，完成化学、生物、医学领域的科研发现。

### 第三项：Physical Auto‑Research

机器人开始自主设计、优化、制造下一代机器人，能力远超人类极限。

AI 领域从 2012 年 AlexNet 首次前向传播（只能勉强区分猫和狗），到 2026 年今天的智能体自动研究，只用了 14 年。我们再往后推 14 年——2040 年。

因此，我有 95% 的把握断言：**到 2040 年，我们将走完机器人的终局之战，完成科技树的全部解锁。**

## 8. 结尾

![](40_Jim_Fan：Robotics'_End_Game_img_38.png)

**如果你相信机器人，机器人也会相信你。**

我想对在座的每一位说：我们这一代人，出生得太晚，没能探索地球全貌；出生得太早，没能探索星辰大海。但我们出生得刚刚好，恰逢其时，去攻克机器人的终极难题。

---

社群情况

Robotion Talk 飞书交流群为参与分享方便，进群同学仅限researchers和算法同学；（填写问卷）

robot实习生微信交流群面向在读同学（主要是实习生00后，leader们想招人也欢迎来）；（请添加好友实名备注后入群）

humanfive微信读者群面向业界朋友;（请添加好友实名备注后入群）

v: t0414537

---

欢迎“点赞”、“收藏”、“在看” 三连

可添加微信交流（备注 姓名+研究方向/业务方向）

![](40_Jim_Fan：Robotics'_End_Game_img_39.jpg)
