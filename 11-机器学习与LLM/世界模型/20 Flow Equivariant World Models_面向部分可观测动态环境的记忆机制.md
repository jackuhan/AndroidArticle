原文地址：https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247498414&idx=1&sn=11ecf6857ebba5449b7121ad87962e55&scene=21

# 20 Flow Equivariant World Models_面向部分可观测动态环境的记忆机制

公众号：human five | 作者：Benhao Huang | 发布时间：2026-05-09 09:14

![封面图](20_Flow_Equivariant_World_Models_面向部分可观测动态环境的记忆机制_img_01.jpg)


![](20_Flow_Equivariant_World_Models_面向部分可观测动态环境的记忆机制_img_02.png)

很开心看到 FlowM / FloWM 被 ICML 2026 接收。

![](20_Flow_Equivariant_World_Models_面向部分可观测动态环境的记忆机制_img_03.png)

Paper

https://arxiv.org/abs/2601.01075

Code and Datasets

https://github.com/hlillemark/flowm

Website

https://flowequivariantworldmodels.github.io/

借这个机会，我想讲一下这篇工作背后的心路历程。对我来说，FlowM 不只是一个项目结果，也是一段从工业世界模型项目中的直觉出发，逐渐把问题定义清楚的过程。

本科大三到大四期间，我很幸运在 SD 做了暑期实习，并参与、后来也领导了工业级世界模型项目 PAN。那段经历让我第一次真正接触到大规模 world model system：数据、生成质量、稳定性、工程复杂度，以及一个模型如果真的要被放到真实应用里，需要面对的各种问题。

但与此同时，我也逐渐感受到，工业项目和学术研究的兴趣追求常常并不完全一致。工业项目追求一个字：“稳”。对于并非 priority 的任务，往往不会投入太多精力；而我自己却时常会对这些旁支问题产生好奇，想继续探索它们背后意味着什么。

比如，在做 PAN 的过程中，我越来越意识到：长程能力将会是世界模型的核心能力之一。

这个“长程”其实是双向的。往前看，是稳定的长程生成：模型需要在很长的 rollout 中保持一致，避免误差累积不断放大。往后看，则是记忆能力：模型当前的预测，必须和过去已经观察到的内容保持一致。

而且这种记忆不能只是静态的。真实世界在我们移开视线时仍然会继续演化。一个滚动的球即使进入隧道、暂时从视野中消失，我们也会预测它在隧道里继续滚动，并从另一端出来。世界模型也应该有类似的 dynamic memory：它不仅要记住过去看到了什么，还要在记忆中继续更新这些状态。

这也是 FlowM 最初的问题来源：world models need dynamic memory.

结束 8 个月的 internship 后，我去了 Harvard，开始探索自己真正感兴趣的方向：动态、部分可观测环境中的世界模型记忆能力。这最终发展成了 FloM。

## Setting 比方法更早决定项目

在正式开始做项目之前，设置好 setting 永远是最重要的事情之一。一个好的 setting 会极大加速项目迭代；一个不合适的 setting，则会让很多时间消耗在和核心问题关系不大的地方。

坦白说，我一开始没有把这点做好。

最开始，我选择了 Minecraft 环境。这个选择很大程度上受到当时很火的 Oasis 影响。我本以为 Minecraft 是一个足够简单、结构清晰、又有丰富空间信息的 world model setting。

但做下去以后才发现，它会带来很多意想不到的问题。比如，我希望从环境中获得 depth 或者一些 block level 的信息。理论上这些信息是可以拿到的，但实际操作里需要去读和修改一些年久失修的代码。这些工程问题本身并非不重要，但它们会不断打断我对核心科学问题的推进。这给我带去了不少麻烦。（或许今天的 coding agents 已经能帮我解决不少这类问题了。）

## 早期尝试

刚开始进入这个方向时，History-Guided Video Diffusion / DFoT 是一个很自然的起点。它把 diffusion forcing 和 variable-length history conditioning 结合起来，也正好对应我当时关心的问题：video / world model 的长程一致性，能不能通过更好的 history conditioning 来解决？

但这个方向始终有一个很直接的瓶颈：当 history context 变长以后，它本质上仍然依赖 forward attention，计算和显存都会爆炸。它能帮助模型利用更长历史，但这条路很难自然扩展成一个真正 scalable 的 world model memory mechanism。

![](20_Flow_Equivariant_World_Models_面向部分可观测动态环境的记忆机制_img_04.png)

所以那段时间更像是一个进入问题的阶段。我在 history-guided diffusion forcing 和 The Matrix 这类可控 world generation 方向上都玩了一下，感受了一把 world model 的魅力，也开始意识到“让模型记住过去”这个问题并不只是多塞几帧 context 那么简单。

当时我脑子里的方向还比较模糊，大概有三类：使用 3D rendering，显式维护 3D 表征，比如 voxel、point cloud、hyperplane；坚守 diffusion forcing，做 long-context world modeling，并借鉴 history-guided CFG；以及尝试 linear attention / SSM 这类更适合长程建模的架构。

我当时相信，现在也仍然相信，long-context modeling 是 AI 模型的底层能力之一，不只属于语言模型，也同样属于世界模型。我也相信“苦涩的教训”：我们应该尽可能引入更 generalizable 的 inductive bias，而不是过早依赖过度特化的结构。

## 3D memory 的诱惑和局限

3D 这条路线让我最强烈地感受到了“苦涩的教训”。早期我在 3D 表征上做了一些探索。当时我的直觉很直接：如果模型能维护一个显式的空间记忆，它似乎就不应该忘记过去看到过什么。

也是因为这个想法，我开始和相关方向的前辈交流，并注意到 Learning 3D Persistent Embodied World Models 这类工作。它的路线和我当时的思考非常接近：通过显式的 3D memory，把过去生成或观察到的内容持久地维护下来，再反过来条件化未来的 video/world model generation。

所以我尝试在 Minecraft 中复现和验证类似思路：动态维护一个在线 point cloud，然后让生成模型 cross-attend 到这个点云表征上，以增强模型对环境历史的记忆能力。

但我自己的实验结果并不理想。点云表征的维护和更新并不高效，训练信号也非常嘈杂。我不排除其中有代码实现的问题，但经过几个星期的尝试后，我还是决定放弃这条路线。

我仍然认为 3D 显式表征对某些 embodied applications 非常有用，尤其是机器人、导航、具身智能等场景。但我逐渐不再相信它是世界模型记忆问题的本质组件。它更像是特定 application 下的优化，而不是像 attention 那样具有足够普适性的架构原则。

## SSM、linear attention 与 world model memory

也是在这个阶段，我们放弃了 Minecraft，转向了 AI2-THOR。在 MC 中做这种记忆探索有一个问题：MC 本身并不是一个受限空间，视野可以延伸到很远，这让我觉得它对于想要隔离的 memory question 来说不够干净。

与 Minecraft 的开放游戏世界不同，AI2-THOR 是相对逼真的室内环境渲染，并且天然提供 RGB、depth、segmentation、metadata 等多种观测和环境信息。它比 Minecraft 更接近真实室内空间，同时又比真实机器人数据更可控。

更重要的是，AI2-THOR 让 memory question 变得更加符合实际：agent 只能看到当前视角，但过去在其他位置观察过的物体、空间布局和状态变化，仍然应该影响未来预测。

在这个新的 setting 上，我下一步转向了 SSM 和 linear attention。

Linear attention 是一个非常优雅、也非常有趣的研究领域。我第一次接触时就很兴奋。它天然和 long-context modeling 相关，而 world model memory 在我看来，正应该成为一个新的 long-context benchmark，就像 LLM 里的 needle-in-a-haystack 一样。

后来也有工作开始系统讨论 embodied long-context reasoning，比如 Beyond Needle(s) in the Embodied Haystack。这类问题进一步说明：long context 不只是文本模型的能力要求，也是 embodied intelligence 和 world modeling 中绕不开的问题。

当时，Long-Context State-Space Video World Models 吸引了我的注意。它将视频中不同空间位置，比如左上、左下、右上、右下，分配给不同的 state 来维护。我觉得这个想法比“用一个 state 记住所有东西”更合理，但它仍然缺乏物理上的合理性。

![](20_Flow_Equivariant_World_Models_面向部分可观测动态环境的记忆机制_img_05.png)

因为没有理由认为记忆状态应该按照观察者图像里的上下左右来划分。对于世界模型来说，更自然的方式应该是按照 entity、object、scene structure 或者 physical state 来维护记忆。但这件事很难直接通过原生 SSM 架构实现。

在和作者多轮交流后，我拿到了一个 runnable version。那时原工作还没有公开代码，所以这个过程本身也花了不少时间。但不幸的是，它在我们的 setting 里仍然失败了。

重新读论文之后，我意识到，原论文中的 setting 其实有比较强的限制。它展示了 long-context SSM 在某些受控条件下的潜力，但并没有真正解决我关心的那个问题：在动态、部分可观测环境中，世界模型如何形成稳定、可用、可泛化的记忆？

## 失败之后的两点反思

这几次尝试之后，我有了两个更清晰的反思。

第一，setting 还是不够 minimal。无论是 Minecraft 还是 AI2-THOR，它们都比我真正需要的 memory question 更复杂。Minecraft 的问题在于 simulator 和 annotation pipeline 会引入很多额外工程成本；AI2-THOR 虽然更适合 embodied scene，但训练和实验代价仍然偏大，管线搭建也容易出现问题。

这并不是说这些环境不好。相反，它们都很有价值。但如果目标是快速验证一个关于 world model memory 的核心假设，那么 setting 应该尽可能干净、简单、可控。否则，实验失败时很难判断到底是 idea 不对、架构不对、数据不够，还是 pipeline 某个地方出了问题。

第二，architecture 需要取长补短。Attention、3D memory、SSM 各自都有很强的 inductive bias，但结构太强时，模型会失去一部分从数据中学习的自由；结构太弱时，又需要更多数据、更长训练和更高 compute cost 去把同样的规律学出来。

这让我逐渐意识到，world model memory 可能不应该被理解成“选一个最强的结构”。更合理的问题是：什么信息应该由结构帮助模型保留下来，什么能力应该交给模型自己从数据中学习？

## FlowM / FloWM

意识到上面两点后，我们首先对 setting 进行了进一步简化。既然问题定义已经更明确，那么使用 minimal setting 去测试和迭代才是最合理的。于是我们在 Miniworld 的基础上设计了 BlockWorld：一个可控的、部分可观测的 3D 环境，其中物体会在 agent 当前视野外继续运动，从而直接测试 memory 和 hidden dynamics。

架构上，普通 attention 会遇到 context explosion 和 long-range dependency 的问题；显式 3D memory 虽然有空间结构，但维护和更新效率不高；SSM 很优雅、也很 scalable，但它原生的 inductive bias 在这个 setting 里并没有给到我们想要的能力。

FloWM 这部分本身主要是 @hansenlillemark  和 @t_andy_keller  的贡献。 Flow Equivariant World Models (FloWM)，成为了我们试图平衡这些 trade-off 的结果。在我的理解里，我们不去维护显式的 3D point cloud，也不完全依赖一个 unstructured recurrent state 从零学会所有东西，而是维护一个有结构的 latent memory map。

![](20_Flow_Equivariant_World_Models_面向部分可观测动态环境的记忆机制_img_06.png)

核心思想是把 agent 的 self-motion 和外部物体的运动都看作 flows。Agent motion 告诉模型，当观察者自己移动时，latent memory 应该如何变换；external object motion 则告诉模型，即使物体离开当前视野，hidden state 也应该如何继续演化。通过让 memory map 对这些 flows 保持 equivariance，FloWM 可以用几何上有结构的方式更新 latent world state，同时仍然从数据中学习具体的 dynamics。

![](20_Flow_Equivariant_World_Models_面向部分可观测动态环境的记忆机制_img_07.png)

我觉得最重要的是：FlowM 不是简单地存更多帧。它学习的是一个 latent world representation，而这个表示的结构让某些变换更容易被保留和复用。这也是为什么它能在长程 rollout 中持续跟踪动态物体，即使这些 dynamics 暂时发生在 agent 的视野之外。

当然，FlowM 远不是一个最终答案。它仍然有很多局限：efficiency 仍然是问题，当前 setting 和真实 embodied environments 相比仍然简单很多，如何把这个框架扩展到更丰富、甚至 continuous 的 action space，也仍然是重要的 open problem。

但我仍然相信这是一个积极的尝试。无论未来的工作是在它的基础上继续推进，替换掉其中某些部分，还是指出这条路线在哪些地方会失败，我都希望它能给社区留下一些有用的东西：一个更干净的问题 setting，一个具体的 memory mechanism，以及一个关于 world models 应该如何记忆并更新 hidden dynamics 的实验参考。

回头看，FlowM 来自很多失败的尝试：Minecraft、显式 3D memory、point cloud、SSM variants，以及很多花在“意识到当前 setting 其实没有测到真正问题”的时间。

但这些失败也是必要的。它们帮助我把真正的问题定义得更清楚。

World model memory 不只是存更多 observation。它要保留过去真正有用的信息，在不可见的时候继续根据 hidden dynamics 更新这些信息，并在当前观测存在歧义时把这些记忆用起来。这就是 FlowM 想研究的问题。

非常感谢一路上和我讨论、给我反馈、支持这个项目的 collaborators 和 advisors !

@hansenlillemark @fnzhan0507 @du_yilun @t_andy_keller

Paper

https://arxiv.org/abs/2601.01075

Code and Datasets

https://github.com/hlillemark/flowm

Website

https://flowequivariantworldmodels.github.io/

---

社群情况

Robotion Talk 飞书交流群为参与分享方便，进群同学仅限researchers和算法同学；（填写问卷）

robot实习生微信交流群面向在读同学（主要是实习生00后，leader们想招人也欢迎来）；（请添加好友实名备注后入群）

humanfive微信读者群面向业界朋友;（请添加好友实名备注后入群）

v: t0414537

---

欢迎“点赞”、“收藏”、“在看” 三连

可添加微信交流（备注 姓名+研究方向/业务方向）

![](20_Flow_Equivariant_World_Models_面向部分可观测动态环境的记忆机制_img_08.jpg)
