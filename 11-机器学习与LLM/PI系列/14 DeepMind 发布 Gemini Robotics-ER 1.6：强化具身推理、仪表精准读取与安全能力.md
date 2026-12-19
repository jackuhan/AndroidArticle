原文地址：https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247496690&idx=1&sn=3c59f94c9243aaa156571da7af2c8387&scene=21

# 14 DeepMind 发布 Gemini Robotics-ER 1.6：强化具身推理、仪表精准读取与安全能力

公众号：human five | 作者：Deepmind | 发布时间：2026-04-15 09:11

![封面图](14_DeepMind_发布_Gemini_Robotics-ER_1.6：强化具身推理、仪表精准读取与安全能力_img_01.jpg)


![](14_DeepMind_发布_Gemini_Robotics-ER_1.6：强化具身推理、仪表精准读取与安全能力_img_02.jpg)

要让机器人在日常生活与工业场景中真正发挥作用，它们不能只遵循指令，还必须对物理世界进行推理。从在复杂设施中导航，到解读压力表指针，机器人的**具身推理**能力，是连接数字智能与物理行动的桥梁。

今日，我们推出 **Gemini Robotics-ER 1.6**，这是对我们以推理为核心模型的重大升级，让机器人以前所未有的精度理解环境。通过增强空间推理与多视角理解能力，我们为新一代物理智能体带来了更高水平的自主性。

该模型专攻机器人领域的核心推理能力，包括视觉与空间理解、任务规划与完成检测。它作为机器人的**高层推理模型**，可通过原生调用 Google Search 检索信息、调用VLA或其他第三方用户自定义函数来执行任务。

Gemini Robotics-ER 1.6 相较 Gemini Robotics-ER 1.5 与 Gemini 3.0 Flash 均有显著提升，尤其强化了指向、计数、完成检测等空间与物理推理能力。我们还解锁了一项全新能力：**仪表读数**，让机器人能够读取复杂压力表与视镜——这一用例源于我们与合作伙伴 Boston Dynamics 的紧密协作。

开发者可通过 Gemini API 与 Google AI Studio 使用 Gemini Robotics-ER 1.6。

![](14_DeepMind_发布_Gemini_Robotics-ER_1.6：强化具身推理、仪表精准读取与安全能力_img_03.png)

图1：Gemini Robotics-ER 1.6 与 Gemini Robotics-ER 1.5、Gemini 3.0 Flash 模型的基准测试结果。仪表读数评估在开启智能视觉（agentic vision）条件下进行（Gemini Robotics-ER 1.5 不支持该功能除外）；其余评估均关闭智能视觉。单视角与多视角完成检测的测试样本不同，因此不具可比性。

官方提供了一份开发者 Colab 示例，讲解如何配置模型并编写提示词完成具身推理任务。

> https://github.com/google-gemini/robotics-samples/blob/main/Getting%20Started/gemini_robotics_er.ipynb

## 指向：空间推理的基础

指向是具身推理模型的基础能力，随模型迭代持续进化。指向可用于表达多种概念，包括：

- **空间推理**：精准目标检测与计数
- **关系逻辑**：执行对比（如识别一组物体中最小的物品）；定义「从-到」关系（如将X移动至位置Y）
- **运动推理**：规划轨迹、识别最优抓取点
- **约束遵循**：处理复杂提示，如「指向所有能放入蓝色杯子的小物体」

Gemini Robotics-ER 1.6 可将指向作为中间步骤，推理更复杂的任务。例如，它能用指向完成图像内物品计数，或识别图像中的关键点位，辅助模型进行数学运算以提升度量估计精度。

下方示例展示了 Gemini Robotics-ER 1.6 在多目标指向、精准判断是否指向目标上的优势：

![](14_DeepMind_发布_Gemini_Robotics-ER_1.6：强化具身推理、仪表精准读取与安全能力_img_04.jpg)

Gemini Robotics-ER 1.6 准确识别出锤子（2把）、剪刀（1把）、画笔（1支）、钳子（6把）的数量，以及一组可视为整体或多个点位的园艺工具。它不会指向图像中不存在的目标——独轮车与 Ryobi 电钻。

对比之下，Gemini Robotics-ER 1.5 无法准确识别锤子、画笔数量，完全遗漏剪刀，虚构出独轮车，且钳子指向精度不足。Gemini 3.0 Flash 表现接近 Gemini Robotics-ER 1.6，但对钳子的处理效果较差。

## 完成检测：自主能力的核心引擎

在机器人领域，判断任务何时完成，与知道如何启动任务同等重要。完成检测是自主能力的基石，作为关键决策引擎，让智能体智能选择重试失败任务，或进入计划的下一阶段。

机器人视觉理解极具挑战，需要结合先进感知、推理能力与广泛世界知识，才能应对遮挡、光线不足、指令模糊等复杂情况。此外，现代机器人系统普遍配备多摄像头视角（如顶视、腕部视角），这要求系统能理解不同视角在每时每刻、跨时间维度下的融合逻辑。

Gemini Robotics-ER 1.6 升级了**多视角推理**能力，让系统能更好地理解多路视频流及其关联关系，即便在动态或遮挡环境中也能稳定运行，典型多视角场景示例如下：

![](14_DeepMind_发布_Gemini_Robotics-ER_1.6：强化具身推理、仪表精准读取与安全能力_img_05.jpg)

Gemini Robotics-ER 1.6 依据多路摄像头视角，判断「将蓝色笔放入黑色笔座」任务是否完成。

## 仪表读数：现实世界视觉推理

要理解 Gemini Robotics-ER 1.6 的核心优势，需看它如何融合空间推理与世界知识，解决复杂现实问题。**仪表读数**就是最佳范例。

该任务源于设施巡检需求，也是我们合作伙伴 Boston Dynamics 的核心关注领域。工业设施中遍布各类仪表——温度计、压力表、化学视镜等，需要持续监测。Boston Dynamics 旗下机器人 Spot 可遍历设施内仪表并采集图像。

Gemini Robotics-ER 1.6 让机器人能够解读多种仪表，包括圆形压力表、垂直液位指示器、现代数字显示屏。

![](14_DeepMind_发布_Gemini_Robotics-ER_1.6：强化具身推理、仪表精准读取与安全能力_img_06.jpg)

仪表读数需要复杂视觉推理：必须精准感知指针、液位、容器边界、刻度等多种输入，并理解它们的相互关系。以视镜为例，需要结合相机视角畸变，估算液体填充比例。压力表通常带有单位文字，需要读取与解析；部分压力表拥有多根指针，对应不同小数位，需要合并计算。

Capabilities like instrument reading and more reliable task reasoning will enable Spot to see, understand, and react to real-world challenges completely autonomously.

——Marco da Silva Boston Dynamics 公司 Spot 事业部副总裁兼总经理

Gemini Robotics-ER 1.6 借助**agentic vision**实现高精度仪表读数，该技术融合视觉推理与代码执行。

![](14_DeepMind_发布_Gemini_Robotics-ER_1.6：强化具身推理、仪表精准读取与安全能力_img_07.png)

模型执行分步推理：首先放大图像以清晰读取压力表细微细节，随后通过指向与代码执行估算比例与刻度间隔，得到精准读数，最终结合世界知识解读数值含义。

![](14_DeepMind_发布_Gemini_Robotics-ER_1.6：强化具身推理、仪表精准读取与安全能力_img_08.png)

图2：Gemini Robotics-ER 1.6 的不同组件对仪表读数任务高性能表现的贡献。

### 精准读取模拟仪表

![](14_DeepMind_发布_Gemini_Robotics-ER_1.6：强化具身推理、仪表精准读取与安全能力_img_09.jpg)

本示例展示模型如何通过指向与代码执行实现放大，精准读取压力表至**子刻度级精度**。

## 迄今最安全的机器人模型

安全已深度融入具身推理模型的每一层。Gemini Robotics-ER 1.6 是我们迄今最安全的机器人模型，在对抗性空间推理任务中，相较所有前代产品，对 Gemini 安全策略的合规性更优。

该模型**遵循物理安全约束**的能力也大幅提升。例如，它通过指向这类空间输出，做出更安全的决策，判断哪些物体可在夹爪或材料约束下安全操作（如「禁止处理液体」「禁止拾取超过20kg的物体」）。

我们还基于真实 injury 报告，测试模型在文本与视频场景中识别安全隐患的能力。

![](14_DeepMind_发布_Gemini_Robotics-ER_1.6：强化具身推理、仪表精准读取与安全能力_img_10.png)

> https://asimov-benchmark.github.io/v2/

在这些任务上，Gemini Robotics-ER 系列模型相较基线 Gemini 3.0 Flash，精准感知 injury 风险的性能显著提升（文本+6%，视频+10%）。

![](14_DeepMind_发布_Gemini_Robotics-ER_1.6：强化具身推理、仪表精准读取与安全能力_img_11.png)

图3：Gemini Robotics-ER 1.6 在「安全指令遵循」测试（检验物理安全约束遵循能力）中，相较 Gemini Robotics-ER 1.5 大幅提升；指向能力优于 Gemini 3.0 Flash；两款模型文本精度均极高。Gemini 3.0 Flash 在边界框任务上表现更优。

---

社群情况

Robotion Talk 飞书交流群为参与分享方便，进群同学仅限researchers和算法同学；（填写问卷）

robot实习生微信交流群仅限researchers和算法同学；（请添加好友实名备注后入群）

humanfive微信读者群面向业界朋友;（请添加好友实名备注后入群）

![图片](14_DeepMind_发布_Gemini_Robotics-ER_1.6：强化具身推理、仪表精准读取与安全能力_img_12.webp)

---

欢迎“点赞”、“收藏”、“在看” 三连

可添加微信交流（备注 姓名+研究方向/业务方向）

![](14_DeepMind_发布_Gemini_Robotics-ER_1.6：强化具身推理、仪表精准读取与安全能力_img_13.jpg)
