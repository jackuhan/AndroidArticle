原文地址：https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247495001&idx=1&sn=c9f05b1e1959d78f1215ced93580252d&scene=21

# 65 Physical OS_ VLA vs. World Models

公众号：human five | 作者：Seth Dobrin | 发布时间：2026-03-12 09:51

![封面图](65_Physical_OS__VLA_vs._World_Models_img_01.jpg)


## 核心要点

### 面向风投机构

- **2000亿美元硬件到软件的转型**：物理AI正从硬件受限问题转向软件规模化机遇。受模块化训练pipeline向端到端基础模型转型驱动，市场规模预计从2025年的30亿美元增长至2035年的2000亿美元。
- **“反射与想象”的分化**：市场正分化为执行模型（如Physical Intelligence等VLA模型）与预测仿真引擎（如1X、Waymo等世界模型）。成功的投资组合需同时布局这两大技术层级。
- **确定性溢价**：消费级机器人可容忍概率性误差，但国防、航空航天、医疗等关键任务领域需要数学层面的确定性。像ARYA Labs这类构建确定性世界模型的企业，在受监管市场中拥有极高溢价。
- **中国制造业威胁**：宇树科技、智元机器人等中国企业的人形机器人出货量是美国所有竞品总和的36倍，硬件成本降至单台16000美元。美国风投必须聚焦仍具备结构性优势的AI软件层。
- **延迟瓶颈被打破**：VLA模型实现低于30毫秒的推理速度，使人机无需安全围栏即可实时共存，打开了海量非结构化物流与制造市场。[机器人领域是否适合风险投资？](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247493960&idx=1&sn=e47d2dd7a2ee07de2b94ca3970a13c22&scene=21#wechat_redirect) [投融资 18 问：机器人与 AI 初创公司从种子轮到 A 轮](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247493737&idx=2&sn=bd28e8de2f9e8b1487220a8ccf57eabf&scene=21#wechat_redirect)[机器人赛道到底可以有多大的想象力](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247490127&idx=1&sn=7c95ae06376b0c572badf46fb98a70fd&scene=21#wechat_redirect)

### 面向高管

- **“结构化任务”时代终结**：传统自动化依赖高度结构化环境，而VLA模型让机器人可处理料箱拣选、柔性线缆插入等非结构化、多变任务，解锁此前70%难以自动化的工厂工序。
- **安全围栏范式消亡**：世界模型支持预测式规划而非被动响应，人形机器人可在现有厂区与人类安全协作，无需耗资数百万美元改造工厂。
- **监管护城河**：医疗与国防领域，99.5%准确率的概率型AI仍存在风险。任何可能导致人身伤害或违规的部署，高管必须强制采用确定性AI架构。
- **ERP集成刚需**：物理AI不再是独立机器人项目，而是企业资产管理挑战。领先企业已将机器人集群直接集成到ERP系统（如IFS与波士顿动力的集成），与人力统一管理。
- **劳动力缺口测算**：预计全球医疗人员缺口达1000万，线路工、变电站技术员等技术工种严重短缺，物理AI正从降本手段转变为业务连续性刚需。[数据、硬件与供应链：机器人商业化的核心命题](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247494005&idx=1&sn=c6ef2cbc5d59b2e149f6d223947f0f56&scene=21#wechat_redirect)

### 面向创始人

- **停止自研硬件**：受中国制造业规模化影响，硬件层快速商品化。真正的护城河在于物理AI操作系统——尤其是VLA、世界模型与认知推理层。
- **解决数据瓶颈**：与LLM不同，物理AI缺乏互联网级训练数据。构建合成数据生成pipeline、远程操控数据采集平台、基于物理的仿真环境的创始人，正在解决行业最大约束。
- **瞄准“枯燥、肮脏、危险”场景**：最快变现路径并非通用消费级机器人，而是面向高危环境的专用系统——变电站巡检、国防 contested logistics、危险物料处理。
- **面向受监管市场构建确定性系统**：若瞄准医疗、航空航天、国防，放弃概率型基础模型。构建确定性、受物理约束的架构，提供FDA、FAA、美国国防部所需的数学证明。
- **优化续航与计算效率**：当前人形机器人受限于90–120分钟续航与庞大机载计算需求。降低推理计算量的软件创新（如Physical Intelligence的pi0）与电池化学突破同等重要。[159家机器人/Physical AI 相关投资机构list](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247485007&idx=3&sn=8c18a03ebc42b35603231899c342c72a&scene=21#wechat_redirect) [Physical AI Research不完全清单](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247494959&idx=1&sn=bbdbc4777c73fe53c6ff245b8576009e&scene=21#wechat_redirect) [把机器人公司干倒闭的10个tips](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247492164&idx=2&sn=90a290723dd062411fc4a3f5bd21bba2&scene=21#wechat_redirect)

## 2026：Physical AI

过去三年，人工智能的叙事始终围绕屏幕展开。我们见证基础模型以惊人流畅度编写代码、撰写邮件、生成图像。但当全世界沉迷于生成式文本时，一场更低调、更具深远意义的革命正在物理世界酝酿。

![](65_Physical_OS__VLA_vs._World_Models_img_02.jpg)

欢迎来到Physical AI时代，也就是我们过去所说的具身智能。这一刻，基础模型走出数据中心，进入工厂车间、仓库、手术室与供应链。未来12–18个月，AI的“大脑”终于将拥有躯体。

![](65_Physical_OS__VLA_vs._World_Models_img_03.jpg)

数据十分惊人。据FII研究所与Barclays 2026年2月报告，人形机器人与物理AI市场规模预计从当前约30亿美元，在未来十年增长至2000亿美元。仅2025年，全球机器人领域就获得近400亿美元风投资金，占当年全球风投总额的9%，其中专门投向“世界模型”（用于预测与导航物理环境的AI系统）的资金激增65亿美元，较上一年的13亿美元大幅增长。

这标志着结构性转变：下一个万亿市值企业将不只是处理信息，它们将基于物理规律，与人类并肩在物理世界运行。

## The Macro Catalyst

要理解物理AI为何现在加速爆发，必须跳出技术，审视宏观经济。全球经济正面临严重结构性劳动力短缺，移民政策与薪资上涨均无法完全解决。

![](65_Physical_OS__VLA_vs._World_Models_img_04.png)

据Korn Ferry研究，到2030年全球劳动力缺口将达8500万–1亿人，造成每年约8.5万亿美元GDP损失。仅美国制造业，到2033年就将面临190万劳动力缺口。在地缘政治压力让供应链韧性成为国家优先事项之际，这一缺口可能破坏制造业回流进程。

欧洲、日本、韩国、中国的人口老龄化加剧了问题。劳动力萎缩的同时，制成品与物流需求却在增长。这一人口现实迫使产业领袖重新看待自动化。

传统制造业机器人是高度专用、硬编码、固定在地面的设备，只执行单一重复任务。速度快、精度高，但完全缺乏灵活性。零件稍有偏差系统就会失效，新产品线需要数月重新编程。

物理AI彻底改变了这一范式。

## From Hard-Coded to Learning

推动这一转变的突破是基础模型在机器人领域的应用。正如LLM在海量文本上训练以理解语言，物理AI模型在海量视频、仿真与真实交互数据上训练，以理解物理规律、空间推理与物体操作。最终机器人无需为所有场景硬编码，而是能够学习、适应与泛化。

## 全新物理AI操作系统栈

要理解当前市场格局，必须区分这些机器的不同“大脑”类型。行业正从传统硬编码系统转向基础模型驱动架构，但并非所有基础模型功能相同。

![](65_Physical_OS__VLA_vs._World_Models_img_05.png)

物理AI操作系统格局可大致分为三类范式：

### 模块化训练pipeline（传统方案）

传统机器人控制依赖模块化训练pipeline：感知模块（如相机）识别物体，将数据传给规划模块计算轨迹，再将指令传给控制模块驱动电机。该方案可解释性强、安全，但脆弱。感知模块在光照变化等场景失效时，整个pipeline崩溃。

### VLA模型（执行引擎）

当前驱动市场的突破是VLA模型。VLA是端到端系统，以视觉观测与自然语言指令为输入，直接输出精确物理动作。VLA消除了模块化pipeline的脆弱交接，充当执行引擎，将高层意图（“拿起红色杯子”）转化为底层电机控制。

[从人类视频到机器人操作：基于以人为中心数据的Scalable VLA综述](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247494536&idx=1&sn=f328b5b932af098735fcfb9fd0e72c27&scene=21#wechat_redirect)

[从人类视频到机器人：VLA 迁移涌现](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247492785&idx=1&sn=b5311b58e0364151336282786e4374a9&scene=21#wechat_redirect)

[VLA实时执行：推理延迟、动作块不连续性与控制器适配](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247492764&idx=2&sn=6ae3edb1eb317f01393ac627c1e13074&scene=21#wechat_redirect)

[π*0.6：一个能从经验中学习的 VLA](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247490934&idx=1&sn=b93ddb0735119a12bedaddd3c9ee7efd&scene=21#wechat_redirect)

[ICLR 2026 VLA 研究现状](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247489392&idx=1&sn=d6ed355dd91afea7fcb6b56ebe0b7437&scene=21#wechat_redirect)

[走出实验室：VLA的现实考验](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247488184&idx=1&sn=67895e58b7604de7090e17fb1542eb4f&scene=21#wechat_redirect)

[Karol Hausman&Danny Driess ：机器人如何突破VLA泛化瓶颈](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247491327&idx=1&sn=e90175d453d173009d06f9689e11038e&scene=21#wechat_redirect)

[高雅人士鉴赏VLA（附推荐阅读清单）](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247490689&idx=1&sn=91ceaf8f3c0a2733c89682aaacc906de&scene=21#wechat_redirect)

2025年3月，英伟达发布Isaac GR00T N1，定位为全球首个开源人形机器人基础模型。Physical Intelligence发布pi0模型，一款通用VLA策略，让机器人从人类视频演示中学习，并跨任务泛化行为。

### 世界模型（预测仿真器）

![](65_Physical_OS__VLA_vs._World_Models_img_06.png)

VLA擅长执行动作，但在长周期规划与理解动作物理后果上存在不足。世界模型由此诞生。它并非动作输出引擎，而是预测仿真引擎，学习环境底层物理规律（重力、动量、材料属性），让机器人在运动前在脑海中“仿真”多种潜在动作并预测结果。如果说VLA是机器人的反射，世界模型就是它的想象。

[论世界模型的起源](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247494499&idx=2&sn=e599641e3449193704a08a8fef2b07f3&scene=21#wechat_redirect)

[当我们在营销World Model时](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247493493&idx=2&sn=3dc3527c9cd8c518ea85fc097f3d364f&scene=21#wechat_redirect)

[为什么大家要吵World Model](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247493137&idx=1&sn=c799463b662b6eb1c0f4cff0cefa91a2&scene=21#wechat_redirect)

[世界模型为何在机器人领域复兴](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247492805&idx=1&sn=4313fda980840f1d2142d94692cc501a&scene=21#wechat_redirect)

[从专用模型到通用模型：2025年的最后一篇世界模型综述](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247493359&idx=1&sn=211c296f0e5d2d00e6c783cb83ab1106&scene=21#wechat_redirect)

[好想出生在世界模型世家](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247488474&idx=1&sn=7c32c7216905749647a92314c4c4d339&scene=21#wechat_redirect)

[机器人世界模型](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247486853&idx=1&sn=7eabf526aea179e2565bf3f578adedeb&scene=21#wechat_redirect)

[Thomas Kipf：世界模型需要Objects吗？](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247492032&idx=1&sn=e3420e835416c31aab788c90c01b5ef9&scene=21#wechat_redirect)

[Vincent Sitzmann:自监督视觉世界模型](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247491974&idx=1&sn=b37ea737b7813574bd5c0cfff689b525&scene=21#wechat_redirect)

[TD-MPC：学术预算内的具身世界模型](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247492860&idx=1&sn=cc7fe787dbb1d0ef79033379f1a0214a&scene=21#wechat_redirect)

[Ruiqi Gao：构建生成式世界模型的进展与挑战](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247493493&idx=1&sn=14306cc31b3d07321e647c425fea39c6&scene=21#wechat_redirect)

[Naman Shah ：自主学习世界模型表征用于机器人规划分层抽象](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247493533&idx=1&sn=b18aab80a35bcddcce5f786b2c597004&scene=21#wechat_redirect)

[在视频世界模型中解读物理学](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247494237&idx=1&sn=1edc9a228092520a9837c90b2b4545e2&scene=21#wechat_redirect)

[Quentin Garrido：理解直觉物理的视频世界模型](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247492108&idx=1&sn=236d8a1f1cc987e83f41fc2bc474982d&scene=21#wechat_redirect)

[空间智能作为机器人的结构化表征](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247494499&idx=1&sn=1d948501c29cef7242d5a6209c84f536&scene=21#wechat_redirect)

[物理与对称性驱动的 3D 机器人视觉：迈向结构化世界理解](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247492898&idx=1&sn=10c9d430171811fe8e03fe0a7bc2d61f&scene=21#wechat_redirect)

![](65_Physical_OS__VLA_vs._World_Models_img_07.png)

## 为何世界模型改变一切

几十年来，机器人在动态环境部署的主要障碍并非灵巧性，而是安全性。传统工业机器人受严格约束：最大力阈值、速度限制、物理隔离。它们被关在安全围栏里，因为操作系统无法快速应对人类的不可预测行为。

传感器检测异常到控制系统执行安全响应之间的延迟瓶颈，使人机真正共存成为不可能。协作机器人试图通过低速运行与力传感器弥补差距，但牺牲了生产力。

![](65_Physical_OS__VLA_vs._World_Models_img_08.png)

世界模型的出现打破了这一壁垒。世界模型构建环境内部表征，提前仿真、预测、推理未来物理状态。配备世界模型的机器人可预测人类在工厂的运动轨迹，并以毫秒级实时调整路径——这与哺乳动物大脑的工作机制一致。

这种预测能力是人机安全共存的关键。世界模型赋予机器人内部表征，实现“超越直接感官输入的预测规划与自适应决策”。

初创企业与科技巨头正竞相打造这类基础世界模型：

- Skild AI融资14亿美元，估值140亿美元，构建“omni-bodied”基础模型，通过万亿级合成经验与数十亿人类动作视频训练，成为通用控制系统。

![](65_Physical_OS__VLA_vs._World_Models_img_09.jpg)

- 1X Technologies获OpenAI支持，开发1XWM世界模型，集成到NEO人形机器人中，利用互联网视频预测场景演化。
- Waymo发布Waymo世界模型，创建超真实交互式3D驾驶环境，通过传感器融合编码器与世界解码器预测道路参与者行为。

![](65_Physical_OS__VLA_vs._World_Models_img_10.png)

- Physical Intelligence融资6亿美元，直接解决延迟问题，其训练时动作条件化高效实时分块研究，实现30Hz多视图模型与480Hz rollout频率，延迟低于30毫秒。[RTC ：纵享机器人动作 “丝滑” 体验](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247492983&idx=1&sn=798125a9a33d66be56895bb071b433af&scene=21#wechat_redirect)

从实验室到工厂的过渡并非一帆风顺。受控环境中95%准确率的机器人策略，在真实光照、材质、位置变化下可靠性可能降至60%。当前人形机器人续航仅90–120分钟。这些并非致命缺陷，而是工程挑战，但决定了当前商业化节奏。

## 世界模型前沿

VLA与概率世界模型解决了执行与安全的即时挑战，但只是迈向真正具身通用智能的第一步。物理AI的真正前沿不是预测“可能发生什么”，而是证明“一定会发生什么”。

当前最先进的世界模型本质上仍是概率模型，从数据中学习模式，预测统计上最可能的下一帧或物理状态。这在走廊导航、避人等场景有效，但在关键任务环境中，90%准确率仍意味着失败。航空、国防、医疗设备不能依赖物理统计近似，需要数学确定性。

![the world model landscape](65_Physical_OS__VLA_vs._World_Models_img_11.png)物理AI栈的下一阶段是**确定性世界模型**。该架构从模式匹配转向真正的确定性因果理解。它不学习“X发生后Y通常发生”，而是编码“X导致Y是因为物理规律Z”。从概率预测转向确定性、受物理约束的推理，将使自主系统处理极端案例、设计复杂机械、在高风险环境无干预运行。

ARYA Labs等企业已将该层商业化。它们将物理规律编码为不可变数学约束，而非从数据学习，输出数学证明而非概率预测，提供数学确定性。这将世界模型从预测仿真引擎扩展为因果推理引擎。

这凸显物理AI市场的关键分化：消费与通用机器人领域通过概率模型追求泛化能力，关键任务工业领域转向确定性、物理优先架构。

## 物理AI当前落地领域

执行模型、世界模型与认知推理的融合，在多领域解锁前所未有的能力。物理AI部署不再单一，而是高度行业专用，各垂直领域对灵巧性、安全性、认知推理的需求不同。

[a16z研究physical AI：机器人部署落地差距](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247493905&idx=2&sn=5a8e0c57e09510eb09fb9777e60f08d9&scene=21#wechat_redirect)

![](65_Physical_OS__VLA_vs._World_Models_img_12.png)

### 制造与物流

[Samir Menon：Dexterity 物流商业化探索](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247493818&idx=1&sn=eb23700140c5abf8f46c57d501fa3955&scene=21#wechat_redirect)

[Peggy Johnson：Agility Robotics的商业化探索](https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247492912&idx=1&sn=aa68e4464b79a62b52dfca260735361e&scene=21#wechat_redirect)

工业领域仍是先锋。宝马之外，制造业面临核心挑战：工厂最有价值的任务恰恰最难自动化。焊接、冲压等结构化重复任务已自动化数十年，剩余人力处理非结构化多变任务。VLA模型正是解决这类任务。

![](65_Physical_OS__VLA_vs._World_Models_img_13.jpg)

物流领域，亚马逊超百万机器人处理75%全球配送，Sequoia系统将库存识别速度提升75%。下一个前沿是从非结构化料箱中拣选单件物品，只有基于VLA的系统能实现。

宁德时代在电池产线部署人形机器人，连接器插入可靠性达99%，速度与人类相当，即使处理柔性线缆也不逊色。这不是概念验证，而是量产部署，标志着高精度制造中人形机器人的可靠性门槛已近在咫尺。

### 医疗与手术机器人

医疗领域物理AI快速普及，受2030年全球1000万医疗人员缺口驱动。2026年手术机器人市场达143亿欧元，预计2034年达491亿欧元。直觉外科的达芬奇5号计算能力提升万倍，支持实时风险评估与自动缝合。AI辅助手术缩短25%手术时间，降低30%术中并发症。

手术室之外，人形机器人在养老机构协助行动、监测健康，缓解日、韩、德护理人员短缺。但医疗机器人监管要求最严苛，概率与确定性AI的区别具有商业决定性。手术场景中99.5%准确率的VLA仍不足，0.5%失败意味着真实患者风险。能提供数学保证的认知推理架构将成为监管标准。

ARYA Labs已布局该领域，其家用胎儿监护系统为需要确定性、可审计推理以满足FDA与CE要求的医疗AI应用提供了概念验证。

### 国防与自主系统

国防领域物理AI正从实验转向作战集成，速度超出公众认知。Overland AI融资1亿美元，将自主地面系统部署到美军、海军陆战队与特种作战司令部，执行反无人机、情报监视侦察、 contested logistics、破障等任务，让士兵脱离最危险环境。

![](65_Physical_OS__VLA_vs._World_Models_img_14.jpg)

国防领域需求最极端。仓库系统失败损失金钱，战场系统失败损失生命。这催生对可靠性的极致需求，概率模型无法满足。世界模型用于预测威胁评估，认知推理架构用于任务规划，是部署的前提条件。

### 能源与电网基础设施

公用事业采用物理AI加速电网现代化，解决技术工种劳动力短缺。美国线路工、变电站技术员、受限空间检查员等岗位最难招聘，经济电气化大幅增加电网维护需求。

![](65_Physical_OS__VLA_vs._World_Models_img_15.png)

Eversure等企业部署搭载热、声、气体检测传感器的自主机器人巡检井下设备，将50%人员转向高优先级基建项目。某欧洲运营商部署变电站监控机器人后，巡检周期加快40%，紧急调度减少25%。IFS–波士顿动力集成将机器人视为ERP与EAM流程中的可寻址企业资源，为物理AI集成提供蓝图。

![](65_Physical_OS__VLA_vs._World_Models_img_16.png)

## 真实落地：从试点到量产

物理AI已在全球最先进的制造与物流环境落地，结果虽早期，但已建立驱动下一波普及的概念验证。

![](65_Physical_OS__VLA_vs._World_Models_img_17.jpg)

- **宝马与Figure AI**：2025年底宝马在南卡罗来纳工厂完成Figure 02人形机器人11个月部署，10小时班次内为3万辆X3装载9万零件，运行超1250小时。速度为人类25%，但证明人形机器人可安全融入现有以人为中心的流程，无需工厂改造。宝马已扩展至德国莱比锡工厂，成为欧洲量产首个人形机器人部署。

![](65_Physical_OS__VLA_vs._World_Models_img_18.jpg)

- **亚马逊机器人集群**：亚马逊部署超百万机器人，Sequoia系统提升库存识别存储速度75%，DeepFleet AI提升机器人运行效率10%。规模无与伦比，提供关键数据飞轮，每次交互生成训练数据，优化下一代模型。

![](65_Physical_OS__VLA_vs._World_Models_img_19.jpg)

- **特斯拉Optimus**：特斯拉激进扩能Optimus，改造加州弗里蒙特工厂产能生产第三代Optimus，目标德州超级工厂年产数百万台，2027年量产。马斯克称Optimus最终可能成为特斯拉最有价值产品，在劳动力缺口背景下并非夸张。

![](65_Physical_OS__VLA_vs._World_Models_img_20.png)

- **宁德时代电池产线**：宁德时代部署人形机器人，连接器插入可靠性99%，速度与人类相当，证明人形机器人在高精度制造中可达到而非接近人类水平。

## 初创生态与中国格局

流入该领域的风投反映机遇规模。但物理AI市场最关键的竞争格局是中国制造商的快速崛起。美国企业占据多数媒体关注，中国企业主导早期商业化。

![](65_Physical_OS__VLA_vs._World_Models_img_21.png)

中国控制全球约90%人形机器人市场。2025年全球人形机器人出货量约1.3万台，头部厂商几乎全为中国企业，智元机器人与宇树科技领先，宇树出货量是美国Figure与特斯拉总和的36倍。

中国优势源于强大硬件供应链，建立在电动汽车领域主导地位之上，提供廉价高质量传感器、执行器与电池，使其硬件迭代更快、成本大幅降低。宇树人形机器人售价低于6000美元，美国竞品接近5万美元。成本差距非永久，但真实存在，让中国企业在构建运营数据与制造规模上领先。

![](65_Physical_OS__VLA_vs._World_Models_img_22.png)

## 下一个机遇所在

物理AI栈结构清晰，机遇分布不均，可视为三层叠加市场：

- **基础模型层（大脑）**：资本已高度集中。Physical Intelligence、英伟达与少数头部初创竞争构建通用机器人策略。高资本、赢者通吃，新进入者窗口收窄。
- **硬件层（躯体）**：竞争激烈，Figure、Apptronik、特斯拉与中国厂商竞相降价。分析师预计2030年人形机器人硬件市场达380亿美元，但硬件规模化困难，中国成本优势让欧美初创挑战巨大。
- **基础设施与工具层（连接组织）**：近期最具吸引力的机遇所在。包括生成合成训练数据的仿真环境、受监管行业的安全合规监控系统、专用工业垂直领域微调的VLA模型、将机器人系统与现有ERP及供应链管理平台集成的企业软件层。2026年初Forrester首份人形机器人报告称今年为转折点，支撑基础设施仍在建设。

![](65_Physical_OS__VLA_vs._World_Models_img_23.png)

自动驾驶行业提供平行路径。Wayve融资15亿美元，估值86亿美元，并非押注自动驾驶汽车，而是押注端到端具身AI方案。其基础模型在欧美日500多座城市零样本行驶，无需城市特定微调。这种无需重训练即可在新环境运行的泛化能力，最终将定义工业机器人赢家。

对财富500强高管而言，战略问题不是是否采用物理AI，而是多快启动、从何处开始。人形机器人投资机构Humanoid Global CEO表示：“当价格降至5000–10000美元，行业将从自动化转向自主化。”该价格点下机器人将成为实用劳动力补充，可随需求重新部署。拐点尚未到来，但比多数高管认为的更近。

成本轨迹快于多数分析师预期。宇树低于6000美元的售价对比美国50000美元基准，不仅是竞争威胁，更是市场方向信号。电动汽车行业遵循类似曲线：早期昂贵受限，中国制造商利用供应链优势快速降本。机器人行业正在复制这一模式。

69%自动化决策者已采用或计划采用人形机器人，他们并非追逐趋势的早期使用者，而是回应结构性现实：劳动力短缺永久存在，技术成熟，现在构建运营专业知识的企业将在成本曲线突破时获得显著优势。

![](65_Physical_OS__VLA_vs._World_Models_img_24.png)

## 总结

物理AI不是AI故事的下一章，而是一本全新的书。过去十年，企业科技的核心问题是：如何提升知识工作者生产力？这个问题不会消失，但如今多了一个同样紧迫的问题：劳动力不足时如何生产？

答案是具身智能。基础模型已就位，早期试点验证概念，资金大规模流入压缩技术研发周期，驱动需求的劳动力短缺非周期性，而是未来几十年全球经济的结构性特征。

对风投而言，物理AI栈仍有大量空白，尤其在仿真、安全基础设施、垂直专用工具。对创始人而言，构建人形硬件之上的企业软件层机遇巨大且尚未被充分占领。对高管而言，现在是构建内部专业知识、开展试点的时机，赶在技术从竞争优势变为竞争必需之前。

未来两三年的AI，不再由聊天能力定义，而由行动能力定义。

---

欢迎“点赞”、“收藏”、“在看” 三连

可添加微信交流（备注 姓名+研究方向/业务方向）

![](65_Physical_OS__VLA_vs._World_Models_img_25.jpg)
