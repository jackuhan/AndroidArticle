原文地址：https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247498162&idx=1&sn=ff1bdeaa6ed851dab9cae02697ccb63e&scene=21

# 53 超越 VLA 和 WAM？从 π07、BagelVLA 看 Unified Action Model 技术路线

公众号：human five | 作者：胡钰承 | 发布时间：2026-05-07 11:46

![封面图](53_超越_VLA_和_WAM？从_π07、BagelVLA_看_Unified_Action_Model_技术路线_img_01.jpg)


近期 RSS 2026 放榜，其中一篇与近期火热的 π07 技术路线高度相近的工作 BagelVLA，由清华大学交叉信息研究院陈建宇老师课题组与字节跳动 Seed Robotics 联合发表。

现有 VLA 与 WAM/世界模型路线各有短板：传统 VLA 通常擅长语言指令理解与动作生成，但缺少对未来视觉状态的显式预测，这也导致其难以利用跨本体的具身数据；世界模型更关注视觉动态建模可以利用无动作标注的视频数据，却往往缺乏语言推理、任务拆解和长程规划能力。因此，在需要多阶段推理、状态判断和组合泛化的复杂具身任务中，二者都容易受限。

为解决这一问题，BagelVLA 基于 Bagel 统一多模态大模型的交织生成能力，提出将语言规划、视觉前瞻和动作生成放入同一框架中联合建模。给定全局指令和当前观测，模型会先生成当前子任务，再预测未来关键帧，最后基于语言目标与视觉预测生成连续动作，从而把“想清楚下一步”“想象完成后的状态”和“执行动作”串联起来。

![](53_超越_VLA_和_WAM？从_π07、BagelVLA_看_Unified_Action_Model_技术路线_img_02.png)

在模型结构上，BagelVLA 采用 Mixture-of-Transformers 架构，包含理解专家、生成专家和动作专家。其中理解与生成专家初始化自 Bagel，动作专家则负责从视觉、语言和机器人本体状态映射到动作 chunk。为降低视觉预测带来的推理延迟，团队提出残差流引导机制 RFG：以当前观测作为结构先验，让模型重点预测任务相关的视觉变化，而不是从纯噪声中完整重建未来图像，并且和VPP采用的技术相似，在训练和推理阶段为动作专家提供去噪一步的视觉预测信号。实验显示，RFG 在保持低延迟的同时提升了动作学习与关键帧预测质量。

![](53_超越_VLA_和_WAM？从_π07、BagelVLA_看_Unified_Action_Model_技术路线_img_03.png)

![](53_超越_VLA_和_WAM？从_π07、BagelVLA_看_Unified_Action_Model_技术路线_img_04.png)

数据构成上，论文使用了 VQA 数据、EgoDex 人手数据、AgiBotWorld、Galaxea Open-World、Bridge、RoboTwin 等开源机器人数据，以及约 4.5k 条 ALOHA 自采集数据。针对缺少细粒度标注的数据，团队通过自动化模型标注与人工校验，为机器人轨迹补充子任务和关键帧标签。

![](53_超越_VLA_和_WAM？从_π07、BagelVLA_看_Unified_Action_Model_技术路线_img_05.png)

实验结果显示，BagelVLA 在仿真与真机任务中均显著优于基线。在 Calvin ABC→D benchmark 上，BagelVLA 平均完成长度达到 4.41，优于 π0、UP-VLA 和 VPP；在 RoboTwin 2.0 的 50 个任务上，Clean 设置平均成功率达到 75.26%，明显高于其他方法。在真实双臂机器人平台上，BagelVLA 在基础任务平均成功率达到 75.5%，并能完成指定顺序彩色方块堆叠、两位数算术拼数字等更依赖长程规划和语言推理的任务。

![](53_超越_VLA_和_WAM？从_π07、BagelVLA_看_Unified_Action_Model_技术路线_img_06.jpg)

更重要的是，消融实验表明，语言规划和视觉关键帧预测都不是附加模块，而是复杂任务成功的关键中间表征：去掉文本规划或关键帧预测后，模型在长程任务中的成功率和规划准确率都会明显下降。

BagelVLA 是首个将语言规划、视觉预测、动作生成三者深度交织统一的 VLA 模型。它与 π07得出一致结论：语言规划 + 视觉前瞻能显著提升具身智能在复杂组合任务上的泛化能力。 BagelVLA 的核心启示与 π07 技术路线高度一致：未来具身基座模型不应只学习“视觉到动作”的直接映射，而应显式利用语言规划与视觉前瞻，把推理、想象和控制统一到动作生成过程中。BagelVLA 一作胡钰承认为，未来具身基座模型应最大化利用具身数据，不只是学习动作向量与视觉信号预测；模型基于何种中间表征才能学到更优动作，仍是重要研究方向。而 Unified Action Model 正为这一方向提供了清晰可行的技术路线。

项目链接

https://cladernyjorn.github.io/BagelVLA.github.io/

## 作者信息

![](53_超越_VLA_和_WAM？从_π07、BagelVLA_看_Unified_Action_Model_技术路线_img_07.png)

胡钰承：本科毕业于清华大学电子工程系，清华大学交叉信息研究院博士在读，师从陈建宇教授。长期研究世界模型与具身基座模型，代表作包括 PAD、VPP、UP-VLA，多篇论文发表于 RSS/ICML/NeurIPS/ICLR/CoRL。

![](53_超越_VLA_和_WAM？从_π07、BagelVLA_看_Unified_Action_Model_技术路线_img_08.png)

张荐科：清华大学交叉信息研究院博士在读，师从陈建宇教授。代表作包括 HiRT、VLM4VLA、UP-VLA 等，多篇论文发表于 RSS/ICML/NeurIPS/ICLR/CoRL。

---

社群情况

Robotion Talk 飞书交流群为参与分享方便，进群同学仅限researchers和算法同学；（填写问卷）

robot实习生微信交流群面向在读同学（主要是实习生00后，leader们想招人也欢迎来）；（请添加好友实名备注后入群）

humanfive微信读者群面向业界算法同学和研究人员;（请添加好友实名备注后入群）

v: t0414537

---

欢迎“点赞”、“收藏”、“在看” 三连

可添加微信交流（备注 姓名+研究方向/业务方向）

![](53_超越_VLA_和_WAM？从_π07、BagelVLA_看_Unified_Action_Model_技术路线_img_09.jpg)
