原文地址：https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247491820&idx=2&sn=b9e5b45cf0526dcadd6def23e0c4ee94&scene=21

# 22 LeRobot负责人 Rémi Cadène 创办 UMA，欧洲机器人领域崛起新力量

公众号：human five | 作者：human five | 发布时间：2025-12-02 08:50

![封面图](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_01.jpg)


作为机器人领域的资深专家，Rémi Cadene 曾任职于 Meta、特斯拉（负责人形机器人与自动驾驶研发），2024年3月加入 Hugging Face 担任首席研究员，主导机器人/具身AI方向；而两个月前，外媒爆出他已创办初创公司 UMA，正洽谈约4000万美元种子资金——这位串联起巨头技术沉淀与开源生态的核心人物，正带领欧洲机器人领域迎来新变量。

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_02.jpg)

## 开源：LeRobot 构建机器人学习大众化平台

2024年5月，Hugging Face 正式发布 LeRobot，旨在为机器人和 Embodied AI 研究提供开源模型、数据集、工具及模拟环境，堪称机器人领域的“NLP Transformers 库”。其核心优势在于：

- 技术兼容性：采用 LeRobotDataset 标准化格式，支持视频、传感器、文本等多模态数据，集成模仿学习、强化学习算法，已适配 NVIDIA GR00T N1.5、Physical Intelligence π0.5 等VLA模型，实现 sim2real 部署转移；
- 版本迭代：2025年10月发布的 v0.4.0 版本，新增可扩展数据集 v3.0、多GPU训练和硬件插件系统，仅需 `pip install` 即可连接新机器人；
- 硬件覆盖与社区热度：兼容从100美元级低成本臂（SO-100）到复杂人形机器人（Reachy 2）的数百种硬件，截至2025年12月，GitHub 星标超19,000，社区贡献数据集突破15,000个。

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_03.png)

Hugging Face 以“开源+社群驱动+AI普及”为核心理念，随着基础模型（尤其是开源VLA）的能力升级，其正全力布局“AI+物理具身”赛道，LeRobot 正是这一战略的核心落地载体。

## 生态扩张：Hugging Face 收购硬件公司，完善产学研闭环

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_04.jpg)

2025年4月，Hugging Face 宣布收购法国初创公司 Pollen Robotics——这家专注于人形、模块化、开源机器人的企业，连同创始人及约20名员工一并并入 HF，成为其机器人/硬件分支的核心力量。

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_05.jpg)

依托 Pollen Robotics 的技术积累，HF 快速推出两款爆款产品：

- Reachy Mini：小型桌面级开源机器人，主打“低价、易组装、可改造”，适配教研、DIY爱好者入门场景；
- SO-100 机械臂：与 The Robot Studio 合作推出，直接点燃DIY热潮; 衍生出 AlohaMini（全3D打印双臂机器人）、LeOpenPi（无GPU运行VLA模型）等创意项目，进一步降低机器人技术的实践门槛。

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_06.jpg)

## 新势力登场：UMA 承接开源基础，冲刺工业级部署

Rémi Cadene 公开表示，UMA 的核心目标是“基于 LeRobot 的开源基础，推动机器人技术从实验室走向工业部署”，其核心理念定为“Robots that work. People who thrive”（实用的机器人，成长的人类）。

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_07.png)

### 1. UMA 的核心愿景与产品方向

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_08.png)

###

UMA 坚信通用机器人需具备三大能力：

- 人类级灵巧性：处理复杂抓取、操纵及适应性任务；
- 物理世界深度理解：通过端到端学习和VLA实现实时决策与泛化；
- 社会价值：取代危险工作（提升安全性）、解放人类创意时间（提升效率）、适配中小企业与全球市场（提升包容性）。

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_09.png)

尽管尚未发布具体产品，但从创始人背景与招聘信息可推断，UMA 正开发“人形尺度机器人平台”，核心聚焦：

- 硬件：分布式控制器、安全关键实时通信（RTOS、EtherCAT）、定制电子设备及专有执行器，强调模块化与“从零构建”，支持移动（轮式/双足）与操纵臂集成；
- 软件：端到端VLA模型（融合RL与IL），沿用 LeRobot 数据格式与中间件，支持多模态数据，特别注重stylized movement，让机器人动作更自然流畅。

### 2. 创新点

- AI优先：基于 GR00T 或 π0 变体等VLA模型，实现模拟到真实场景的零样本转移；
- 数据驱动：集成人类演示数据集，借鉴 LeRobot 众包模式并针对工业场景优化；
- 部署导向：在巴黎和硅谷设立低成本原型实验室，支持多GPU训练与硬件插件扩展。

### 3. 豪华投资与顾问阵容

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_10.png)

UMA 官网公布的投资名单涵盖欧洲科技创始人、AI/机器人专家、顶尖VC及跨界名人，核心阵容包括：

- 欧洲科技创始人：Free/Iliad 创始人 Xavier Niel、Datadog 联合创始人 Olivier Pomel、Hugging Face CEO Clem Delangue、Mistral AI 首席科学家 Guillaume Lample 等；
- AI/机器人权威：PyTorch 之父 Soumith Chintala、DeepMind 资深研究员 Arthur Douillard、Covariant CEO Ted Stinson、前 Tesla AI 工程师 Micael Carvalho 等，前 Hugging Face 多模态专家 Pierre Sermanet 担任潜在顾问；
- 机构与跨界代表：MNH 管理合伙人 Jay Chong、LTS Investments 合伙人 Matthieu Dederichs、前F1世界冠军 Nico Rosberg 等。

### 4. 明星创始团队

UMA 团队汇聚机器人与AI领域顶尖人才：

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_11.png)

- CEO Rémi Cadene：大规模现实世界深度学习先驱，曾主导特斯拉 Optimus AI 开发，创立 LeRobot 推动机器人学习大众化；
- 首席机器人官 Robert Knight：25年人形机器人设计经验，解剖学精确机器人先驱，设计过 CRONOS、ECCERobot 及开源爆款 SO-100 机械臂；
- 首席科学家 Pierre Sermanet：20年AI与机器人研究经验（纽约大学/谷歌大脑/DeepMind），谷歌DeepMind机器人团队创始成员，开发首个操作型VLA；
- CTO Simon Alibert：LeRobot 联合创始人，构建其核心代码库与基础设施，相关数据格式与中间件已被工业界广泛应用；
- 创始AI研究员：Mickael Chen、Adil Zouitine 等均来自 Hugging Face 或索邦大学，专注RL、多模态生成AI与数据格式研究；
- 顾问团：深度学习之父 Yann LeCun、Hugging Face 首席科学家 Thomas Wolf、索邦大学教授 Matthieu Cord 等。

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_12.jpg)

此外，团队还包括花旗集团投行背景的财务&战略负责人 Bertrand De Morlhon，以及曾领导 LeRobot 全球黑客马拉松的运营&战略负责人 Marine Caous。

## 欧洲机器人领域的竞争格局

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_13.png)

UMA 的崛起，进一步加剧了欧洲机器人领域的竞争热度，各国均有核心玩家布局：

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_14.png)

在英国， Humanoid 公司正积极进军物流行业，近期与工业巨头舍弗勒合作，使用其“预 Alpha 版”机器人完成了拣货试验 。该公司专注于高扭矩执行器和模块化设计，以应对“劳动密集型作业”。此外，位于布里斯托尔的 Kinisi 公司也于近期部署了其首台机器人 。

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_15.png)

在法国： UMA 与 Wandercraft 同处一个城市，后者已成功将其“Calvin”机器人应用于汽车工厂 。此外，还有位于波尔多的 Pollen Robotics， 该公司于今年早些时候被 Hugging Face 收购。

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_16.jpg)

在德国： 慕尼黑的机器人生态系统在工业领域占据主导地位， Neura Robotics 的估值正在冲击数十亿欧元，而 Agile Robots 则推出了双足机器人 Agile ONE 。

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_17.jpg)

在挪威： Physical Robotics AS 公司最近由 1X EVE 机器人的“首席发明人”创立。1X 最初是位于挪威莫斯的 Halodi Robotics 公司开发的。

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_18.png)

在瑞典： 海克斯康公司利用其在传感器领域的优势推出了 AEON 机器人。

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_19.jpg)

在瑞士： 总部位于苏黎世的 Flexion 公司最近打破沉默 ，宣布其雄心勃勃地为类人机器人构建“横向软件层”。

从 LeRobot 搭建的开源生态，到 Hugging Face 的硬件布局，再到 UMA 新创，中美之外，欧洲的robotic也在蓬勃发展。如果你了解更多欧洲的机器人故事，欢迎来聊。

完

---

欢迎“点赞”、“收藏”、“在看” 三连

可添加微信交流（备注 姓名+研究方向/业务方向）

![](22_LeRobot负责人_Rémi_Cadène_创办_UMA，欧洲机器人领域崛起新力量_img_20.jpg)
