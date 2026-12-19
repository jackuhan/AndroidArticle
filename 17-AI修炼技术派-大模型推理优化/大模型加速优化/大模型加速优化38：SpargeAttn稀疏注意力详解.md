原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452661018&idx=1&sn=85f8471f5285a4fa543d7865f1c058a6&chksm=869355193eb890c30ff0d02466febb992fad7f38f3f697b59201d98dfe4450187735927df146

# 大模型加速优化38：SpargeAttn稀疏注意力详解

公众号：AI修炼技术派 | 作者：程序员owen | 发布时间：2026-11-26 08:30

![封面图](大模型加速优化38：SpargeAttn稀疏注意力详解_img_31.jpg)


如今各类大语言模型和视频模型里，长序列已经成了常态，而 Attention 的开销随序列长度平方增长，成了长序列任务里最主要的计算瓶颈。此前清华大学陈键飞团队提出的即插即用量化方案 SageAttention 系列，已经做到比 FlashAttention 快 3 倍，而且在各类大模型上都保住了端到端精度。

为了把 Attention 再往前推一把，陈键飞团队这次又提出了**无需训练、即插即用的稀疏注意力**[SpargeAttn](https://link.zhihu.com/?target=https%3A//github.com/thu-ml/SpargeAttn)，号称能给任意模型加速：相比稠密 FlashAttention 实现**4-7 倍**的**推理加速**，而且**在语言、视频、图像生成等大模型上做到了精度无损。**

![图1](大模型加速优化38：SpargeAttn稀疏注意力详解_img_01.jpg)

论文标题：SpargeAttn: Accurate Sparse Attention Accelerating Any Model Inference

论文链接：

开源代码：

（注：SpargeAttn 是在 [SageAttention](https://link.zhihu.com/?target=https%3A//github.com/thu-ml/SageAttention) 的基础上做出来的工作）

[SpargeAttention](https://link.zhihu.com/?target=https%3A//github.com/thu-ml/SpargeAttn) 提供了即插即用的 API，指定 topk 就能用；也支持自定义稀疏 mask 的即插即用接口，上手非常方便:

![图2](大模型加速优化38：SpargeAttn稀疏注意力详解_img_02.jpg)

下面按前言、挑战、方法和实验效果四个部分来拆解 SpargeAttn。

### 前言

模型要处理的序列越拉越长，Attention 的速度优化就越关键。原因很简单：网络里其他操作基本都是 O(N) 的复杂度，只有 Attention 是 O(N^2)。为了后面说起来方便，先把注意力运算的公式摆出来：

![图3](大模型加速优化38：SpargeAttn稀疏注意力详解_img_03.jpg)

尽管复杂度是 O (N^2)，好在 Attention 本身有不错的稀疏性——P 矩阵里大量数值都贴近 0。怎么把这份稀疏性变成实打实的计算节省，一直是 Attention 加速的重要方向。**已有的大多数工作，要么盯着语言模型里 P 矩阵那种固定的稀疏形状（比如滑动窗口）做文章，要么就得重新训练模型，典型如 DeepSeek 的 NSA 和 Kimi 的 MoBA**。而且这些稀疏 Attention 往往要 64K~1M 这么长的上下文才能跑出明显加速。**SpargeAttn 想做的，是一个无需训练、对语言 / 视频 / 图像各类模型都通用、精度无损、连 4-32K 这种中等长度上下文也能加速的注意力算子**——换句话说，任意输入都能在算子层面实时做稀疏加速。

![图4](大模型加速优化38：SpargeAttn稀疏注意力详解_img_04.jpg)

不同模型呈现出的稀疏模式并不一样

### 实现通用的，无需训练的稀疏Attention有哪些挑战？

- 挑战一，通用性。Attention 虽然有稀疏性，但稀疏形状在不同模型之间、甚至同一模型的不同层之间都不一样，动态性很强。如图 1 所示，前两个模型分别是视频模型和图像生成模型，它们的 Attention 稀疏形状比语言模型更没规律。想做一个各种模型都能用的稀疏 Attention，并不容易。
- 挑战二，可用性。面对形形色色的 Attention 输入，要同时做到准确和高效很难：准确意味着必须把 P 里的稀疏区域完全预测对，高效又要求这个预测本身的开销极小。要在极短时间内把 P 的稀疏形状猜得一点不差，相当困难。

### 预备知识-稀疏的 FlashAttention

FlashAttention 是一种专门省 GPU 显存读写的 Attention 实现。想做出高效的标准 Attention 计算，基本离不开它。为了让后面的算法更好懂，这里先把稀疏 FlashAttention 的计算流程定义清楚。

先回顾一下 FlashAttention 的计算流程：

![图5](大模型加速优化38：SpargeAttn稀疏注意力详解_img_05.jpg)

其中 Q_i、 K_j^\top、 V_j 分别对应 Q、K、V 矩阵的分块；\widetilde \sigma 是一个 Online Softmax 运算，对应的计算是：

![图6](大模型加速优化38：SpargeAttn稀疏注意力详解_img_06.png)

![图7](大模型加速优化38：SpargeAttn稀疏注意力详解_img_07.jpg)

对照公式（1）的流程，FlashAttention 把 Q 矩阵各分块的计算摊到 GPU 的不同处理器上，而 K 矩阵的分块则在单个处理器里循环迭代，最后得到 Attention 的输出。

理解了 FlashAttention，稀疏 Attention 也就直观了。先定义一个稀疏掩码 M_g ，令：

![图8](大模型加速优化38：SpargeAttn稀疏注意力详解_img_08.png)

这样就能把稀疏掩码对应的 Q 与 K 分块、P 与 V 分块之间的矩阵乘法直接省掉。

再进一步定义一个稀疏掩码 M_{pv}，令：

![图9](大模型加速优化38：SpargeAttn稀疏注意力详解_img_09.png)

这样还能把 P 与 V 之间的分块矩阵乘法也省掉。

但问题来了：到底该省略哪些 Q 与 K、P 与 V 分块之间的矩阵乘法，才不会改变 Attention 的结果呢？

### 方法

针对前面两个挑战，研究团队给出了对应的解法。

（1）提出了一套各模型通用、能快速预测 P 矩阵稀疏部分的算法。做法是选择性地压缩 Q、K 矩阵并据此预测 P，再用 TopCdf 操作把 P 中稀疏部分对应的 QK^T 和 PV 矩阵乘法省掉。

（2）提出了 GPU Warp 级别的稀疏 Online Softmax 算法，利用 Online Softmax 中全局最大值和局部最大值之间的差，再砍掉一部分 PV 矩阵乘法。

（3）可选的一步：针对视频和图像模型，利用图像、视频里 Token 的局部相似性，用希尔伯特重排把 Attention 前的 Token 重新排一遍，进一步提高稀疏度。

（4）最后，把这套稀疏方法和基于量化的 SageAttention 融在一起，再加速一截。

![图10](大模型加速优化38：SpargeAttn稀疏注意力详解_img_10.jpg)

SpargeAttn 的整体算法流程

### 选择性块压缩以及稀疏预测

![图11](大模型加速优化38：SpargeAttn稀疏注意力详解_img_11.jpg)

不同模型里相近 Token 之间的相似性

不同模型的 P 矩阵稀疏形状虽然各不相同，但团队观察到一个共同点：在 Q 矩阵和 K 矩阵里，距离较近的 Token 大多高度相似（如图）。

于是研究团队提出：

1. 按 FlashAttention 的分块大小把 Q、K 矩阵切块，并计算每一块之间的余弦相似度。

1. 对于由高度相似 Token 组成的块，用平均压缩把它压成单个 Token。

1. 把压缩后的 Q、K 做矩阵乘法和 Softmax，得到压缩后的 P 矩阵。

1. 对压缩后 P 矩阵的每一行做 TopCdf，把 TopCdf 之外的那些值对应的 QK^T 和 PV 矩阵乘法省掉。

这里有两个关键点要特别说明：

1. 对 Q、K 中 Token 块的压缩是有选择的——只压相似度高的，相似度低的块对应的 Attention 运算不能省。因为压缩相似度不高的块会丢信息，可能把一些重要的矩阵运算误删掉。

1. 团队用的是 TopCdf，按 Softmax 里的值做动态稀疏，而不是用 Top-K 去固定地省掉若干个矩阵乘法。原因是 Top-K 有可能把信息量很大的矩阵乘法给忽略了。

具体来说，整个运算流程如下：

![图12](大模型加速优化38：SpargeAttn稀疏注意力详解_img_12.jpg)

![图13](大模型加速优化38：SpargeAttn稀疏注意力详解_img_13.png)

可以把 TopCdf 理解成：在每一行 Softmax 归一化后的概率分布里，挑出概率最大的那些值，当它们的累计分布达到 τ 时，对应的块参与计算，其余块直接跳过。这样既能自适应地调稀疏度，又能保住精度。TopCdf 用代码写出来是这样:

![图14](大模型加速优化38：SpargeAttn稀疏注意力详解_img_14.jpg)

最后，由于相似度低的块对应的运算不能忽略，团队把稀疏掩码中相应的位置设成了 1:

![图15](大模型加速优化38：SpargeAttn稀疏注意力详解_img_15.png)

剩下要做的，就是在 FlashAttention 的计算过程里，把稀疏掩码值为 0 对应的那些矩阵乘法跳过去：

![图16](大模型加速优化38：SpargeAttn稀疏注意力详解_img_16.png)

### 稀疏Online Softmax

团队还找到一个更简洁有效的办法，可以再省掉一部分 PV 矩阵乘法：在 FlashAttention 的分块 PV 乘法中，如果某个 P 分块里的值全都足够小，那这一块的 PV 乘法就可以不做。而按 FlashAttention 的流程，P 矩阵的分块长这样：

\widetilde P_{ij} = exp(S_{ij} - m_{ij})

结合预备知识里对 FlashAttention 的讲解，可以直接写出：

![图17](大模型加速优化38：SpargeAttn稀疏注意力详解_img_17.png)

可以发现，如果：

![图18](大模型加速优化38：SpargeAttn稀疏注意力详解_img_18.png)

那么 P 和 V 之间的这个分块矩阵乘法就可以省掉。证明过程如下：

![图19](大模型加速优化38：SpargeAttn稀疏注意力详解_img_19.jpg)

这个做法相当巧，只要在 FlashAttention 的计算里加一行判断，又能少做一批 P 和 V 的矩阵乘法。

### 使用SageAttention

为了让稀疏 Attention 再快一些，团队还把 SpargeAttn 和此前第一个做到即插即用、且在各模型上都不掉点的低比特量化 Attention（SageAttention）结合了起来。这里的结合非常直接，因为稀疏和量化本来就是两个正交的方向。

把上面这套稀疏算法连同 SageAttention 结合到一起，SpargeAttn 的完整流程如下：

![图20](大模型加速优化38：SpargeAttn稀疏注意力详解_img_20.jpg)

### Token的希尔伯特重排

团队还提出一个可选项，专门用来进一步提高图像和视频模型里 Attention 的稀疏度。他们发现，图像和视频中相邻的像素很可能相似，映射到 Token（每个 Token 对应一个图像 patch）上，就是相邻 Token 以及跨过固定序列长度的 Token 之间相似度较高——因为它们在原图里本就挨着。为此提出希尔伯特重排：Attention 之前把相邻 Token 排到一起，Attention 之后再恢复原顺序，目的就是拉近相邻 Token、提升 SpargeAttn 的稀疏度。

![图21](大模型加速优化38：SpargeAttn稀疏注意力详解_img_21.jpg)

### 实验效果

总体来看，SpargeAttn 在视频、图像、文本生成等大模型上都能做到免训练加速，同时守住各任务的端到端精度。下表给出了它在各模型上的稀疏度、Attention 速度以及端到端精度：（注：论文中所有实验都基于 SageAttention 实现；目前 Github 仓库已有基于 SageAttention2 的版本，能再快 30%（https://github.com/thu-ml/SpargeAttn））

![图22](大模型加速优化38：SpargeAttn稀疏注意力详解_img_22.jpg)

再看速度曲线：在 RTX4090 上，SpargeAttn 在 60% 稀疏度时能跑到 900 TOPS，差不多是 A100 理论峰值性能的三倍。

![图23](大模型加速优化38：SpargeAttn稀疏注意力详解_img_23.jpg)

团队还观察到，序列越长，Attention 的稀疏度越高：

![图24](大模型加速优化38：SpargeAttn稀疏注意力详解_img_24.jpg)

值得一提的是，过去不少稀疏 Attention 工作之所以落不了地，一个主要原因是稀疏预测部分的 Overhead 太大。SpargeAttn 团队把这部分代码做了极致优化，压缩到几乎在任何长度的序列上都可以忽略不计：

![图25](大模型加速优化38：SpargeAttn稀疏注意力详解_img_25.jpg)

下表是各模型上的端到端加速效果：（注：论文中所有实验都基于 SageAttention 实现；目前 Github 仓库已有基于 SageAttention2 的版本，能再快 30%（https://github.com/thu-ml/SpargeAttn））

![图26](大模型加速优化38：SpargeAttn稀疏注意力详解_img_26.jpg)

下面是在语言、图像和视频生成模型里的一些可视化对比示例：

![图27](大模型加速优化38：SpargeAttn稀疏注意力详解_img_27.jpg)

![图28](大模型加速优化38：SpargeAttn稀疏注意力详解_img_28.jpg)

![图29](大模型加速优化38：SpargeAttn稀疏注意力详解_img_29.jpg)

![图30](大模型加速优化38：SpargeAttn稀疏注意力详解_img_30.jpg)
