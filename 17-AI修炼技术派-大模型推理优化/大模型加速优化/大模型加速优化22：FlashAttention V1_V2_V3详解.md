原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660723&idx=1&sn=d62cbc7298ece1a4ed3681343ff42318&chksm=87cc9a10b0bb1306aaf3ca0c94681604c78b3c2f2fd62fa954faddecc1da86534a8c8fea3fb9

# 大模型加速优化22：FlashAttention V1/V2/V3详解

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-11 11:46

![封面图](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_44.jpg)


# 前言

本篇以原理推导配合图示的方式，把 FlashAttention 系列算法讲得尽量浅白。在 LLM 领域，FlashAttention V1/V2 的落地已经相当普遍，相关论文相信大家也翻来覆去读过好几遍。FA1 与 FA2 两篇工作都称得上经典，值得逐段精读（只是 FA2 原文里存在不少公式笔误）。全文约 1.8 万字，主要覆盖下面这些主题：

● Standard Self-Attention

● (Safe) Softmax: 3-pass

● Online Softmax: 2-pass

● FlashAttention V1

● FlashAttention V2

● Analysis: IO Complexity of FlashAttention

● 分布式训推使用FlashAttention

● Memory-Efficient Attention

● FlashAttention中MQA/GQA以及Causal Mask处理

● FlashAttention V3: 比V2更快、支持Hopper FP8 (TODO)

● 总结

这里写下的内容，基本是我读 FlashAttention 相关论文时的整理与复盘，目的在于温故知新，并不追求提出什么独立见解。素材主要取自下列几篇论文：先沿着 Online Softmax 这条线理解 FlashAttention，再逐一梳理其中容易忽视的细节。建议按下面给出的顺序阅读，每一篇认真完都会带来新的体会~原文链接统一放在文末参考。

```
From Online Softmax to FlashAttention(@http://cs.washington.edu)[1]

FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness[2]

FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning[3]

• The I/O Complexity of Attention, or How Optimal is Flash Attention?[4]

• A Case Study in CUDA Kernel Fusion: Implementing FlashAttention-2 on NVIDIA Hopper Architecture using the CUTLASS Library[5]

• Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism.[6]
```

FA1、FA2 这两篇论文都值得来回多读几遍。FA2 的叙述确实更直白好懂，但真正关键的推导细节大多留在了 FA1 里。就拿 IO 复杂度的计算来说，若跳过这部分，你大概很难想通 FA 为何至今撑不住较大的 headdim（例如 headdim>256 的情形）。所以 FA1 我个人同样建议逐行精读。更合适的做法，是把 FA1 与 FA2 当成同一篇论文的两个部分来读（再说 FA2 里错公式不少...，对着 FA1 一起看更容易绕开坑）

# ![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_01.jpg)一、Standard Self-Attention

先看不做任何优化的 Self-Attention：为书写方便，这里把 Attention Mask 与 Scale 都略去，其计算可写成下面这个式子。

O=softmax(QKT)V

式中 Q、K、V、O 均为二维矩阵，形状是(N,d)：N 指 seqlen，d 指 headdim。Multi-Head Attention 里各个 Head 的算法完全一致，因此下文只讨论单 Head 的情形。把上面的式子拆开，就得到一个需要三趟（3-pass）才能算完的 Self-Attention 流程，具体如下：

S=QKT,(N×N)P=softmax(S),(N×N)O=PV,(N×d)

通过 QKT 获得每个query相对于所有key的点积，由于Q,K,V都是经过layernorm后的数值，所以直观上，点积越大，某个Q行和某个 KT 的列的相关性就大。在 3-pass 流程里，步骤一与步骤二各自会产出一个中间矩阵 S 和 P，两者对内存的需求都是 O(N2) ，HBM IO Accesses需求是 O(Nd+N2) 。因此，一旦照这个原始写法实现，seqlen（即 N）稍大就会把显存撑爆，GPU 侧的 HBM 访存压力也会陡然上升。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_02.jpg)Transformer Multi-Head Attention(from xformers)

Attention 属于 Transformer 里的标准部件，常见形态有 Multi-Head Attention（MHA）、Mask Multi-Head Attention、Cross Attention、MQA 与 GQA 等。眼下绝大多数 LLM 以及 Stable Diffusion 的基础模型都以 Transformer 为骱干，围绕它的训练、推理性能优化方案因而层出不穷，而其中把 Attention 的计算效率与访存效率做上去，可谓最要紧的一环。FlashAttention 正是这类优化当中最亮眼的一颗，也是我近来最为偏爱的算法之一。它不需要保存 S、P 两个中间矩阵，而是把整段 Attention 计算收进单个 CUDA Kernel。它借助 Tiling(forward)+Recompute(backward) 将 Attention 计算做融合，尤其是 forward 阶段的分块，可以视作 online-softmax 技术的一种自然外推。

矩阵乘法本身带有可分块、可累加的性质：一个规模很大的矩阵乘，能借 Tiling 拆成若干小块，让每一小块都在片上算完，再把各块结果累加起来，最终答案依旧正确。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_03.jpg)矩阵分块计算

可惜 Softmax 这一步不具备上述累加性质——它必须依赖一个全局的分母项。FlashAttention 与 online softmax 要攻克的核心，恰恰是把算法从这个全局依赖里解绑，好让 Tiling 的片上快速计算得以成立。从最终效果看，相对原始的 3-pass 方案，online-softmax 把趟数压到 2-pass，FlashAttention 则进一步压到 1-pass。

下文就顺着 online-softmax 这条线索，一层层讲到 FlashAttention。再推荐一次 From Online Softmax to FlashAttention 这份手稿，把它和 FA1/FA2 论文对照着读，应该会让你觉得颇有所得。

# 二、(Safe) Softmax: 3-pass

从 safe softmax 说起，它的思路相当朴素：相比原生 softmax，先在指数上减去一个 max 值，从而保证算的过程中不会发生数值溢出。以 float16 为例，它能表示的上限是 65536，指数项一旦超过 11 就会溢出。原始 softmax 长这样：

softmax({x1,…,xN})={∑j=1Nexjexi}i=1N

safe-softmax 的算法可写成下面这样，因为 xi−m⩽0 ，所以整个 softmax 计算都不会溢出。

safe-softmax=∑j=1Nexjexi=∑j=1Nexj−mexi−m,m=maxj=1N(xj)

### Algorithm 3-pass safe softmax

落到工程实现上，safe-softmax 一般按下面这套流程来写。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_04.jpg)Algorithm 3-pass safe softmax

该流程需要把 [1,N] 这个区间整体走三趟。放到 Transformer 的 Self-Attention 里，式中的 x 来自 Q∗KT 算出的 pre-softmax logits。换言之，假如 SRAM 装不下这些 pre-softmax logits（显存需求为 O(N2) ），Q、K 都得被反复读三趟，x 还要每次重算，从访存 IO 的角度看效率极低。

# 三、Online Softmax: 2-pass

那能不能把上图里的式（7）、（8）与（9）融合成一次计算呢？这样对全局内存的访问就能从三趟降到一趟。遗憾的是，（7）与（8）没法直接合并，因为式（8）要用到 mN ，而它只有等（7）那一轮 loop 跑完才拿得到。

那该怎么破？既然症结在于式（8）依赖 mN ，能不能换个写法把这个依赖甩掉？这个式子是不是很像数学归纳里常见的套路——当前这一步的结果只取决于上一步？假如能为 di 和 di−1 的，并且不依赖于 mN 的递归公式，比如：

di′←di−1′emi−1−mi+exi−mi

这样一来，（7）和（8）不就能塞进同一个 loop 了吗？手稿 From Online Softmax to FlashAttention 里对此给出了肯定答案——这种写法确实存在。既然 di 和 di−1 之间不存在不依赖 mN 的递归关系，那我们就尝试先绕个弯子，先来研究一下 di′ 和 di−1′ 之间是否存在不依赖 mN 的递归关系。构造 di′ 定义如下：

di′:=∑j=1iexj−mi

di′ 有个很好的性质：在 [1,N] 上取 i=N 时，正好满足：

dN=dN′:=∑j=1Nexj−mN

下面接着推一推 di′ 和 di−1′ 之间递归关系：

di′=j=1∑iexj−mi=(j=1∑i−1exj−mi)+exi−mi=(j=1∑i−1exj−mi−1)emi−1−mi+exi−mi=di−1′emi−1−mi+exi−mi

非常棒！我们可以看到 di′ 和 di−1′ 之间递归关系只依赖 mi−1, mi， 于是我们可以把 di′ 和 mi 的计算放到同一个循环中，当这个循环跑到i=N时，我们得到了 dN′ ，也就是得到了 dN=dN′ 。

### Algorithm 2-pass online softmax

按上面的推导，工程实现上就得到了 2-pass 版的 online-softmax 算法。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_05.jpg)Algorithm 2-pass online softmax

能看出，在 2-pass 算法里，式（7）与（8）已经被收进同一个 loop 了。那 2-pass 相比 3-pass 究竟强在哪？看上去 FLOPs 并没省下来，反而略微多了一点，因为每轮都要额外算一个 scale，即 di−1′emi−1−mi 。这个细节值得展开，所以我特意写在这里。先记住一个前提假设：

x 这组值（即 pre-softmax logits）占用 O(N2) 的显存无法放在SRAM中。因此：

1. 要么先把 x 全部算好、存进全局显存，如此需要 O(N2) 的显存，很容易把卡撑爆。

2. 要么在算法里 online 地算：每轮循环把一部分 Q、K load 进片上内存，就地算出 x。

Attention 优化的着力点，就是绕开第一种做法、把显存省到极致；否则面对 100K 以上的 long context，LLM 根本无从下手。而走第二条路虽然不必保存中间矩阵 x、显存省下来了，计算量却没减少，还多出不少 HBM IO Access（Q、K 要反复 load）。此时，2-pass 相对 3-pass 的好处就体现出来了：整体 load Q、K 少一整轮，对 xi 的online recompute，因为在2-pass的第一个pass中， xi 在 2-pass 的第一趟里就被两次计算共用了。这类 online-softmax 思路落到 Attention 上，就是 Memory Efficient Attention（注意并非 FlashAttention）。

# 四、FlashAttention V1

从这一节起正式进入 FlashAttention。顺着 2-pass online softmax 再往下想：2-pass 都做出来了，能否再压出 1-pass 的 online softmax？可惜对 safe softmax 而言，这样的 1-pass 算法并不存在。不过！Attention 真正要拿的不是 softmax 本身，而是最终的 O：

O=softmax(QKT)V

softmax 压不到 1-pass，Attention 是否也不行？答案是可以——这就是 FlashAttention！先看原始 Multi-pass Self-Attention 在工程上如何实现。

### Algorithm Multi-pass Self-Attention

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_06.jpg)Algorithm Multi-pass Self-Attention

可以看到，这版 FlashAttention 建立在 2-pass online softmax 之上，它的第一个循环直接沿用了 2-pass online softmax 推出的递推式 di′←di−1′emi−1−mi+exi−mi 。其实在 2-pass FlashAttention 里，首轮循环与 2-pass online softmax 几乎一模一样，只是多算了 xi 的计算。

ximidi′←Q[k,:]KT[:,i]←max(mi−1,xi)←di−1′emi−1−mi+exi−mi

到了第二个循环，才去算概率值，以及当前迭代步对应的 oi :

ai←dN′exi−mNoi←oi−1+aiV[i,:]

相比 2-pass online softmax，第二个循环多算了一项： oi←oi−1+aiV[i,:] 。以上就是 Multi-Pass 版 FlashAttention。不难注意到 oi←oi−1+aiV[i,:] 这个公式，与 di←di−1+exi−mN 似乎有相同的范式。$o_{i}$ 计算公式，由于依赖了 mN ，因此，所以它没法并进第一个循环，只能等首轮跑完、拿到 mN 的值。

oi←oi−1+dN′exi−mNV[i,:]

再回想一下 2-pass online softmax 的推导过程：能不能照同样的路子，为 oi′ 与 oi−1′ 的不依赖于 mN 的递归关系？

### Algorithm 1-pass FlashAttention

沿用 2-pass FlashAttention 与 online-softmax 的推导思路，下面来推 1-pass 版 FlashAttention。先定义 oi′ 为：

oi′:=(∑j=1idi′exj−miV[j,:])

oi′ 有个很好的性质：在 [1,N] 上取 i=N 时，正好满足：

oN′=oN:=∑j=1i(dN′exj−mNV[j,:])

下面接着推一推 oi′ 和 oi−1′ 之间递归关系：

oi′=j=1∑idi′exj−miV[j,:]=(j=1∑i−1di′exj−miV[j,:])+di′exi−miV[i,:]=(j=1∑i−1di−1′exj−mi−1exj−mi−1exj−midi′di−1′V[j,:])+di′exi−miV[i,:]=(j=1∑i−1di−1′exj−mi−1V[j,:])di′di−1′emi−1−mi+di′exi−miV[i,:]=oi−1′di′di−1′emi−1−mi+di′exi−miV[i,:]

可以看到 oi′ 和 oi−1′ 之间递归关系，只依赖 di′,di−1′,mi,mi−1,xi， 不依赖 mN ，于是第二个循环的全部计算都能并进第一个循环，从而得到 1-pass FlashAttention 的算法：

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_07.jpg)Algorithm 1-pass FlashAttention

再进一步，把矩阵 Q、K 做 Tiling 切分，就得到了分块（Tiling）版的 FlashAttention。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_08.jpg)FlashAttention Tiling![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_09.jpg)FlashAttention Tiling这里的 Tiling

把 K 矩阵切成若干块（Q 其实也可以这样分），每个小块能 load 进 SRAM，先算出 xi ，再进行剩余的计算。从算法逻辑上看，此时 Q、K、V 各只需 load 一次，整段 Attention 就能在 kernel 内算完。从 3-pass 的原始 Self Attention 走到 1-pass 的 FlashAttention，S、P 两个矩阵的显存被省掉，Q、K 的 HBM IO Access 也随之下降。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_10.jpg)

上面这套 1-pass FlashAttention 的算法逻辑，来自 From Online Softmax to FlashAttention[1]。本节最后，再对照看看 FA1 论文给出的伪代码。

### FlashAttention-1 forward pass

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_11.jpg)Algorithm 1 FlashAttention forward pass

其中公式

Oi←diag(ℓinew )−1(diag(ℓi)emi−minew Oi+em~ij−minew P~ijVj) ，

实际上就是：

oi′←oi−1′di′di−1′emi−1−mi+di′exi−miV[i,:]

接着看 FlashAttention 论文里完整的公式与推导。只要吃透了前面那份 From Online Softmax to FlashAttention 手稿的证明思路，FA1 论文里的证明就顺势能通。就 forward pass 而言，FlashAttention 用的仍是与 online-softmax 相似的 Tiling 手法：先把 Q、K、V 切块，再把每个小块从较慢的全局显存 load 进跑得快的 SRAM，在 SRAM 上把当前 block 的 Attention 算完，最后写回 HBM——整个过程都不必保存中间矩阵 S、P。这里把论文的证明贴出来，原理不再重复讲。

（1）首先，对于向量 x∈RB ，softmax常规的计算是这样的：

m(x):=maxixi,f(x):=[ex1−m(x)…exB−m(x)],ℓ(x):=∑if(x)i,softmax(x):=ℓ(x)f(x)

（2）按照online-softmax的计算技巧，对于 x=[x(1)x(2)]∈R2B ，我们可以将其先分解成两个向量：

x(1),x(2)∈RB

（3）然后，按照online-softmax分块的逻辑，可以得到以下和（1）等价的计算方式：

m(x)=m([x(1)x(2)])=max(m(x(1)),m(x(2))),f(x)=[em(x(1))−m(x)f(x(1))em(x(2))−m(x)f(x(2))]ℓ(x)=ℓ([x(1)x(2)])=em(x(1))−m(x)ℓ(x(1))+em(x(2))−m(x)ℓ(x(2)),softmax(x)=ℓ(x)f(x)

（4）在（3）的 online-softmax 之上，再把输出值 O 的计算纳入进来，便得到：

Oi←diag(ℓinew )−1(diag(ℓi)emi−minew Oi+em~ij−minew P~ijVj)

（5）具体证明如下，取自论文附录部分。式子看着挺吓人，其实与前面 1-pass FlashAttention 的证明是同一件事——两份证明弄懂一份就够了。令：

m(j)=rowmax(S:,:j)∈RN,ℓ(j)=rowsum(exp(S:,:j−m(j)))∈RN,O(j)=P:,:jV:j∈RN×d

（6）对于(j+1)次迭代，我们首先会更新 m(j+1)=max(m(j),m~),m~∈RN=rowmax(S:,j:j+1) ，其中 S:,j:j+1 表示的是 S 矩阵的从 jBc 列到 (j+1)Bc−1 列的切片。这意味着：

m(j+1)=rowmax(S:,:j+1)∈RN

（7）同样的， 易得： ℓ(j+1)=em(j)−m(j+1)ℓ(j)+em~−m(j+1)ℓ~ ，其中 ℓ~=rowsum(exp(S:,j:j+1−m~))∈RN 。于是，可以推导出：

ℓ(j+1)=rowsum(exp(S:,j+1−m(j+1)))∈RN

（8）进一步，我们令 Vj:j+1 表示V 矩阵的从 jBc 列到 (j+1)Bc−1 列的切片，则有：

O(j+1)=diag(ℓ(j+1))−1(diag(ℓ(j))em(j)−m(j+1)O(j)+em~−m(j+1)exp(Sj:j+1−m~)Vj:j+1)=diag(ℓ(j+1))−1(diag(ℓ(j))em(j)−m(j+1)P:,jV:j+e−m(j+1)exp(Sj:j+1)Vj:j+1)=diag(ℓ(j+1))−1(diag(ℓ(j))em(j)−m(j+1)diag(ℓ(j))−1exp(S:,:j−m(j))V:j+e−m(j+1)exp(Sj:j+1)Vj:j+1)=diag(ℓ(j+1))−1(e−m(j+1)exp(S:,j)V:j+e−m(j+1)exp(Sj:j+1)Vj:j+1)=diag(ℓ(j+1))−1(exp(S:,:j−m(j+1))V:j+exp(Sj:j+1−m(j+1))Vj:j+1)=diag(ℓ(j+1))−1(exp([S:,:jSj:j+1]−m(j+1)))[V:jVj:j+1]=softmax(S:j+1)V:j+1

可以看到，最终能够证到 O(j+1)=softmax(S:j+1)V:j+1 ，于是迭代走到最后一步时，就落到了正确的最终结果： j=Tc,O=softmax(S)V=softmax(QK⊤)V 。

### Effect of Block Size

需要注意的是，FlashAttention的算法中有个Block Size的概念，也就是 Br 和 Bc ：

Bc=⌈4dM⌉,Br=min(⌈4dM⌉,d)

这样取值的用意，是保证 SRAM 装得下 Q、K、V 的所有小块，其中 M 表示系统可用的 SRAM 上限。于是，每个 Q 分块 Qi,Oi 以及 K、V 分块 Kj,Vj 所占的共享内存分别是：

SRAM(Qi)=Br×d=min(⌈4dM⌉,d)×d<⌈4M⌉SRAM(Oi)=Br×d=min(⌈4dM⌉,d)×d<⌈4M⌉SRAM(Kj,Vj)=2×Bc×d=2×⌈4dM⌉×d<⌈2M⌉

再加上 ℓi,mi 这两个量还要额外占些存储，一番操作下来，可用的 SRAM 基本被打满。需要说明，这只是伪代码层面的分析结论，真实工程实现会有细微出入，整体思路却是一致的。这里再补一点 SRAM 的常识：以 A100 为例，常说它的 L1 Cache(SRAM) 是 192KB，这个数按 SM 计——每个 SM 各带 192KB SRAM，而 A100 有 108 个 SM，单卡合计约 20MB SRAM。但一个 thread block 只会被调度到某一个 SM 上执行，SM 之间的 SRAM 并不互通。所以在设计算法时，要立足 thread block 这一编程模型，按 192KB 去估算 SRAM 究竟能放多少数据。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_12.jpg)

再把 Block Size 设置带来的影响贴一下，更多细节建议直接读 FA1 原文。可以看到 Block Size 越大，HBM Access 越少，拐点大致落在 256 附近，此处效率基本最佳。

### ![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_13.jpg)

Effect of Block Size

### Block-Sparse FlashAttention forward pass

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_14.jpg)Block-Sparse FlashAttention forward pass简要说一下。Block-Sparse FlashAttention 是 FlashAttention 的稀疏化扩展，前提是先假定存在一个 butterfly 形式的 Attention 稀疏矩阵 M ， Mij=0 意为该位置已被稀疏掉，计算 Attention 时对应的 block 直接跳过。

### FlashAttention-1 backward pass

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_15.jpg)FlashAttention-1 backward passFlashAttention 在 backward pass 上最关键的优化是 Recompute。与 Standard Self Attention 不同，FlashAttention 前向并不保留 S、P 矩阵，可反向求梯度时偏偏要用它们的值，这该如何处理？办法和 forward 一样：靠 Tiling 把 Q、K、V 分块 load 进 SRAM，再用 online recompute 把当前块的 S、P 现算出来。落到 backward pass 的计算逻辑就是：

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_16.jpg)Backward pass Recompute这么改到底换来了什么好处？先说 Q、K、V：无论用不用 recompute，它们都得 load 进 SRAM 才能算梯度，这部分开销省不掉。而在不用 recompute 时，P 矩阵是提前算好、存在 HBM 里的，这时 backward 阶段的访存是load Q,K,V,dO,dS + load P,dP + write dS,dP,dQ,dV,dK。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_17.jpg)Standard Attention Backward Pass换上 recompute + tiling 之后，就只剩 load Q,K,V,dO 与 write dQ,dV,dK。这个式子未必算得严丝合缝，但意思很明确：围绕 S、P、dS、dP 的那批 load/write IO 全被消掉了。recompute 固然让 FLOPs 变多，但 IO 减少带来的收益更大。按 NV PTX ISA 8.1 第 6.6 节 Operand Costs 的说法，一次 GPU HBM IO Access 的耗时往往超过 100 个时钟周期，而一条计算指令通常只要几个周期。

# ![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_18.jpg)

NV PTX ISA 8.1 6.6-Operand Costs

# 五、FlashAttention V2

如今广泛落地的基本是 FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning。相比 FA1，FA2 更多是在工程细节上做打磨，Tiling 与 Recompute 这两条核心思路仍与 FA1 一脉相承。印象里 FA2 的论文并没有投到顶会，只挂在 arxiv 上（顺带吐槽...有些写错的公式后来似乎也一直没修...）。下面接着看 FA2 具体都优化了哪些地方。主要可归为以下几点：

1. 1. 减少大量非matmul的冗余计算，增加Tensor Cores运算比例

2. 2. forward pass/backward pass均增加seqlen维度的并行，forward pass交替Q,K,V循环顺序

3. 3. 更好的Warp Partitioning策略，避免Split-K（感觉这部分是为了故事完整加上的...）

### 减少非matmul的冗余计算，增加Tensor Cores运算比例

先说清为什么要削减非 matmul 计算。一般来讲，非 matmul 运算的 FLOPs 确实比 matmul 低，可它跑在 CUDA Cores 上，而矩阵运算能借 Tensor Cores 提速：走 Tensor Cores 的 matmul 吞吐，能达到不走 Tensor Cores 的非 matmul 的 16 倍。下面具体看冗余计算是怎么被省掉的，以 forward pass 为例，FA2 把它改成了这样：

m(1)ℓ(1)O~(1)m(2)=rowmax(S(1))∈RBr=rowsum(eS(1)−m(1))∈RBr=eS(1)−m(1)V(1)∈RBr×d=max(m(1),rowmax(S(2)))=mℓ(2)=em(1)−m(2)ℓ(1)+rowsum(eS(2)−m(2))=rowsum(eS(1)−m)+rowsum(eS(2)−m)=ℓO~(2)=es(1)−mV(1)+es(2)−mV(2)O(2)=diag(ℓ(2))−1O~(2)=O

相比 FA1，主要差别落在 O(1),O(2) 的计算逻辑上，FA2 写成：

O~(1)=eS(1)−m(1)V(1)∈RBr×dO~(2)=es(1)−mV(1)+es(2)−mV(2)O(2)=diag(ℓ(2))−1O~(2)=O

而 FA1 里 O 的计算逻辑是这样：

Oi←diag(ℓinew )−1(diag(ℓi)emi−minew Oi+em~ij−minew P~ijVj)

FA2 不再在每个 block 的每次迭代里都做全套 rescale，而是推到末尾统一 rescale 一次，每轮计算因此能省下一次除法。之所以可行，是因为每轮迭代只需保证分子部分 O(1),O(2) 被scale为正确值以及分母部分 ℓ(1),ℓ(2) 计算正确即可。到了 backward pass，也不再分别存 m(j) 和 ℓ(j) 序列，而是保存

logsumexpL(j)=m(j)+log(ℓ(j))

这样一来，backward pass 里 Pij  的计算量也随之下降：

Pij=diag(li)−1exp(Sijmasked −mi)∈RBr×Bc→Pi(j)=exp(Sij−Li)∈RBr×Bc

### 增加seqlen维度的并行

回想 FA1 的 forward pass，会发现一处颇奇怪的地方：它的两层循环先把 K、V 放在外层 load，Q 反而在内层 load。这样一来，内层每轮只算Qi 的一部分，且内层每轮迭代都要对Oi 把全局内存读写一遍。而且有个再明显不过的事实：Attention 计算里，不同 query 之间彼此独立。也就是说，只要外层循环先 load Q，就能把不同 query 块的 Attention 摊给不同 thread block 去算，这些 thread block 之间无须通信。FA2 正是这么干的：forward pass 把循环次序调了个个儿，先 load Q，再 load K、V。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_19.jpg)FlashAttention-2 forward pass

调整循环顺序后，对比FA1，内循环不需要每次 reads/writesOi,ℓi,mi 到 HBM，IO Access 因此减少，耗时也随之下降。沿行方向（seqlen）铺并行，FA1 与 FA2 其实都具备条件，只是 FA1 没这么实现。FA1 的并行只落在 batch_size 与 headnum 上，一旦 seqlen 拉长而 bs 偏小，它的效率就明显掉下来。于是 FA2 补上 seqlen 维度的并行，occupancy 随之提升；而且在 forward pass 中， Q∗KT  沿【行】方向的 seqlen 本就可并行，thread block 之间无须额外通信。

backward pass 同样补上了 seqlen 维度的并行，但与 forward 不同的是，循环次序并未改动——依旧是外层 load K、V，内层 load Q。这里用到的，是【列】方向上的 seqlen 并行策略。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_20.jpg)FlashAttention-2 Backward Pass

forward pass 与 backward pass 在 seqlen 并行方向上的差异，对照下图：

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_21.jpg)Fwd 行方向seqlen并行 vs Bwd 列方向seqlen并行

坦白说，我最初也没弄明白 backward pass 为何不动循环次序，为此还专门去 FlashAttention 官方 repo 提了个 issue 请教作者，非常感谢大佬耐心回复，详情如下：

https://github.com/Dao-AILab/flash-attention/issues/815

为何不换？一旦调换循环次序，需要通信的操作就从 1 个变成 2 个。原先只有 dQi 要通信，换了之后 dV、dK 都得通信。所以沿用先 K、V 再 Q 的次序，反而稍快一点。

For bwd you either need to do atomic adds on dQ, or atomic adds on dK and dV. The current loop order means we're using atomic adds on dQ, and that's a little bit faster than the other way.

### 更好的Warp Partitioning策略，避免Split-K

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_22.jpg)

这块我还没完全吃透...，暂时这么理解：从 QK^T 矩阵乘分块的角度看，FA1 会让 cutlass gemm 产生某种 warps 数据分布，恰是 split-k 的形态；而 FA2 产生的分布则刚好绕开了 split-k。这跟 cutlass 底层源码实现以及 Tensor Cores 有关。想深入 Warp Level 并行，强烈推荐 Antinomi 的《FlashAttention核心逻辑以及V1 V2差异总结》，写得实在清楚。下面这段分析引自 Antinomi 的同名文章[7]（侵删）

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_23.jpg)图片来自 @Antinomi （侵删）“

首先看fwd，相比V1，V2改进了Warp Partition：4个warp会从smem的K/V tile load同样的数据做mma计算，但是load 不同Q，把V1 sliced-K sliced-V 改成了v2 sliced-Q，V1的做法是需要warp之间产生同步通信的，因为在计算QK结果乘V的时候，如图所示需要跨warp reduction得到O的结果，而且fwd的目的是沿着行方向计算softmax，行方向信息最后要汇总的，这也需要跨warp不同。V2就不需要了，这样可以减少同步开销。”

综合上面这些对 FA2 的分析，可以大致画出它的分块 Tiling 逻辑。以 batch=8、heads=8、每块 BLOCK_MxBLOCK_N=128x128 为例，FA2 的分块策略如下；其中标 skip 的块对应可走 Early Exit 的块，这部分计算能直接跳过（详见后文分析）。

# ![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_24.jpg)六、IO Complexity of FlashAttention

把这章放到靠后的位置，是因为 IO 复杂度的推导对 FA1、FA2 通用，合在一处讲更省事。眼下多数博客往往会略过 FlashAttention 的 IO 复杂度分析，可这部分内容偏偏相当关键——它能帮你判断清楚：究竟在什么场景下用 FlashAttention 才真正划算？

在这次对比分析里，也发现了 FlashAttention 的一些局限，例如：

1. 1. FlashAttention/MHA目前不支持超过256的headdim，d>256时，无法使用FA/MHA加速

2. 2. headdim>128时，MHA和FlashAttention各有优劣，FA不一定是最优的

第 2 个问题本文不展开，它多半源于 TensorRT MHA 与 FA 在实现上的差异。至于第 1 个问题，就难免让人好奇：到底为什么？回到开篇提到的那点疑问——为什么 FA 至今撑不住大的 headdim（例如 headdim>256）——这就得结合 FlashAttention 的 IO 复杂度分析才能说清。为这个问题我也提过 issue 向 FA2 作者请教，详见：

https://github.com/Dao-AILab/flash-attention/issues/801

大意是当 headnum=1、headdim>256 时，直接用原生 Attention 反而可能比 FlashAttention 更快。

with numhead = 1 and large headdim i think it's faster to compute attention naively rather than using flash-attn.

先回顾 FA 的算法流程以及 Block Size 带来的影响：

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_25.jpg)Effect of Block Size

其中Block Size也就是 Br 和 Bc 的计公式为：

Bc=⌈4dM⌉,Br=min(⌈4dM⌉,d)

这样取值的用意，是保证 SRAM 装得下 Q、K、V 的所有小块，其中 M 表示系统可用的 SRAM 上限。于是，每个 Q 分块 Qi,Oi 以及 K、V 分块 Kj,Vj 所占的共享内存分别是：

SRAM(Qi)=Br×d=min(⌈4dM⌉,d)×d<⌈4M⌉SRAM(Oi)=Br×d=min(⌈4dM⌉,d)×d<⌈4M⌉SRAM(Kj,Vj)=2×Bc×d=2×⌈4dM⌉×d<⌈2M⌉

再加上 ℓi,mi 所额外需要占用的存储，基本上就是把能用的SRAM给打满了。按论文给出的算法（FA1+FA2），headdim=d 越大，就意味着 Br 和 Bc  都会变小，也就是 Block Size 变小。Block Size 越小，运行耗时反而越大：每个 thread block 在 SRAM 上能放的数据有限，这直接压低了系统里活跃 SM 的上限。d 越大，同样的 seqlen 就要多轮遍历，需要更多 thread block；occupancy 不变时，就得调度更多次才能把计算跑完，耗时自然上升。再者，Br 变小会让外层 Q 的循环轮数变多，而每一轮 Q 循环都要把全部 K、V 分块载入 SRAM，Memory Access 随之增加，耗时又被推高，这也与 FA2 削减 Memory Access 的初衷相惖。论文给出的 FA Memory Access 计算式如下：

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_26.jpg)FlashAttention IO ComplexityMemory Access 与 d 的平方成正比，d 一变大，FA 的 Memory Access 就涨得很猛。举例来说，N=2K、M=192KB 时，d=256 仍满足 FA IO Access < Naive Attention；但 d 涨到 512，结论就翻过来了，**，即 FA 的 IO Access 反超 Naive Attention。再加上 FA 本身的 FLOPs 就高于 Naive Attention，此时访存和计算量两头都不占优，唯一剩下的好处大概是省显存（中间矩阵 S、P 不必保存， O(N2) 的内存复杂度）

```
# N=2048, d=256, M=192KB(A100) FA IO Acesses < Naive Attention IO Acesses
>>> 2048*256 + 2048*2048  # Naive Attention 
4718592
>>> 2048*2048*256*256/(192*1024) # FA
1398101.3333333333 
# N=2048, d=512, M=192KB(A100) FA IO Acesses > Naive Attention IO Acesses
>>> 2048*512 + 2048*2048  # Naive Attention 
5242880
>>> 2048*2048*512*512/(192*1024) # FA
5592405.333333333
```

IO 复杂度这块，FA1 论文里还有不少结论，这里不逐一铺开，建议直接翻原文。另外，最近又读到一篇挂在 arxiv 上、专讲 FlashAttention IO 复杂度的文章：The I/O Complexity of Attention, or How Optimal is FlashAttention?，它按 d2<M 和 d2≥M  两种情形，对 FlashAttention 与标准 Attention 的 IO 复杂度做了细致对比。这里暂不展开，往后有余力再补...

# 七、分布式训推使用FlashAttention

先说一个事实：FlashAttention 官方 repo 至今没有多卡版本，我翻过代码，确实找不到 nccl 之类的分布式通信实现。FlashAttention 本身就把显存压得很低，只需 O(N) 量级，因而能支撑超长 seqlen 的 Attention。以 80G 显存计，大致可撑80 * (1024 ** 3) / (1024*2)~4.19千万K=O(千万K) 这一量级的 seqlen（注意单位是千万【K】，half 按 2byte 算）。从 Long LLM 眼下的发展势头看，离把 FlashAttention 显存撑爆还差得远，自然也没必要去搞多卡版。反倒是在这个时候，Q、K、V、O、word embedding、lm_head 以及 KV Cache 所占的显存，成了更明显的瓶颈。

### Megatron-LM Self Attention Tensor Parallel

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_27.jpg)Megatron-LM Self Attention Tensor Parallel

每张卡负责一个 head，各 head 各算各的 Attention，卡与卡之间的 Attention 完全独立。于是很自然的念头就是：把单卡上的 Attention 直接换成 FlashAttention。下面贴出 Megatron-LM 里 ParallelAttention 的部分源码。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_28.jpg)FlashAttention in Megatron-LM ParallelAttention

分布式训练这块并非我擅长的方向，如有理解偏差，欢迎指正~

# 八、Memory-Efficient Attention

### Memory-efficient forward pass

FlashAttention 问世之前，Memory-Efficient Attention 就已经存在，这里也简单交代一下。xformers 里已经集成了 memory_efficient_attention，其 forward pass 流程如下。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_29.jpg)Memory-efficient forward pass

Memory-Efficient Attention 的做法是先把 Li=∑jeqiTkj ，每计算一个 Li 只需要加载对应的 qi 和 kj ，计算后只保存 Li ，不保存中间结果 qiTkj ，这样就可以节省矩阵 S 和 P 的显存，而保存 Li 序列，只需要 O(N) 显存。对于 oi 的计算也是如此，等所有的 Li 计算完成后，再次加载 qi和kj ，online计算softmax值，得到最终结果： oi=Pi:V=∑jPijvj=∑jLieqiTkjvj

### Memory-efficient backward pass

Memory-efficient backward pass 的流程稍复杂一些，毕竟要处理反向梯度；但省显存的思路与 forward pass 完全一致。比如，对于求和项 Li=∑jeqiTkj ，先提前计算；对于概率项 Pij ，每次加载 qi和kj ，online计算softmax值，不保存中间结果。这样在求 dvj  那一步就能省下可观显存。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_30.png)Memory-efficient backward pass part1![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_31.png)Memory-efficient backward pass part2

同样的技巧也能用到 dqj,dkj 的计算上。从上边的算法公式看，由于概率项 Pij 是可以online计算的，而 oi,doi 是事先已知的（算法的输入），所以 dSij,Di 是可以online计算的。 dqj,dkj 依赖于 dSij,Di,kj,qj ，而 kj,qj 是已知的，并且 dSij,Di 是可以online的，因此， dqj,dkj 也是可以online计算的。整体流程如下：

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_32.png)Memory-efficient backward pass part3

与 FlashAttention 相比，Memory-Efficient Attention 同样能省显存，但它的 HBM IO Access 并未下降，依然是 quadraticO(N2) 。

# ![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_33.png)九、FlashAttention中MQA/GQA以及Causal Mask处理

补档：围绕 FlashAttention 还有几个细节要补充，单独放到这一章说明。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_34.png)MHA/GQA/MQA

先简要说明 MQA 与 GQA。标准多头注意力即 MHA(Multi Head Attention)：其中 KV Head 与 Query Head 数量相同，每个 Query Head 各带一个独立 KV Head，Attention 按各自的 KV Head 计算。然而当模型层数加深、Head 数变多时，QKV Attention 的计算与 IO 都会迅速膨胀。为缓解这一压力，才有了 MQA 与 GQA。

MQA(Multi Queries Attention)：做法比较极端，只留一个 KV Head，所有 Query Head 共用同一个。这等于把各 Head 之间的 Attention 差异全压到 Query 侧，模型得单靠不同的 Query Head 去捕捉输入 hidden states 的不同侧面。好处是 KV Cache 需求大幅下降，代价则是模型效果会有所下滑。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_35.png)

GQA(Group Queries Attention)：与 MQA 不同，GQA 走的是折中路线——把 Query Heads 分组，每组共用一个 KV Head。比如 8 个 Query Head 分成 4 组，每个 Grouped Query Head 含 2 个 Query Head，对应一个 KV Head，于是共有 4 个 KV Head。如此既压低了计算量与 KV Cache，又不至于让模型效果明显受损。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_36.png)

FlashAttention 同样支持 MQA 与 GQA。面对这两种情形，它没有把 KV Head 复制多份塞进显存再算，而是改用 Indexing：把 KV/KV Head 的索引传进 kernel，据此算出内存地址，直接从内存里读 KV。

### ![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_37.png)Causal Mask处理

Causal Mask 的概念就不再铺开了，各位 LLMer 想必都很熟。由于 FlashAttention 在 kernel 里以 block 为单位计算，计算过程就有了 Early Exit 的空间：某些 mask 全为 0 的 block，或索引满足特定条件的 block，可以直接返回、无需参与计算。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_38.png)

Early Exit的优化，这样说明不是很直观，我们可以通过图解来说明下。以FlashAttention2 forward pass为例，假设 seqlenq=seqlenk=9 ，causal mask 就是下图那个 9x9 的下三角。FA2 在 seqlen 维度上沿行方向对 Q 做并行，即按 Q 把 Attention 切分给不同 thread block，例如取 tileq=3 ，就把 3 个 query 的 Attention 交给同一个 thread block。并且 thread block 内部，再按 tilek=3 把 K 继续切块 load 进 SRAM，再共享给后续计算。也就是说，thread block 内对 KV 的循环，就是逐个 K micro block 推进的过程；每轮迭代对应一个 3x3 的 micro block，causal mask 自然也按 3x3 切分。

![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_39.jpg)

切到 micro block 这个粒度，Early Exit 就有了施展空间，具体可分为以下 3 种情况：

```
情况0: 全Early Exit。全0的mask可以直接返回0，无需 QxKT ，无需causal mask。
情况1: 部分Early Exit。全1的mask，只需 Softmax(QxKT) ，无需causal mask。
情况2: 无法Early Exit。0-1混合的causal mask，需 QxKT ，需要causal mask，然后 Softmax(Mask(QxKT)) 。
```

所以情况 0 与情况 1 下，FA2 能省掉大量计算。另外，当 seqlen_q 不等于 seqlen_k 时，v2.1 之后的 FlashAttention 实现里有个 Causal Mask 右对齐的约定值得留意：

```
If causal=True, the causal mask is aligned to the bottom right corner of the attention matrix.
For example, if seqlen_q = 2 and seqlen_k = 5, the causal mask (1 = keep, 0 = masked out) is:
1 1 1 1 0
1 1 1 1 1
If seqlen_q = 5 and seqlen_k = 2, the causal mask is:
0 0
0 0
0 0
1 0
1 1
If the row of the mask is all zero, the output will be zero
```

文字描述不太好懂，画成图就一目了然了（就不再额外写说明文字了...偷个懒）：

# ![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_40.jpg)

FlashAttention Causal Mask右对齐约定

# 十、FlashAttention V3: 比V2更快、支持Hopper FP8

FlashAttention V3最近正式发布，FP16比FA2更快，支持Hopper FP8。最近一年多感觉FA没多少大的更新了，原来是大佬在憋大招~ 先贴一下论文的实验结果，后续补充一下原理分析到本文（TODO）。

# ![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_41.jpg)FlashAttention V3 vs V2![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_42.jpg)FlashAttention V3 FP16![](大模型加速优化22：FlashAttention_V1_V2_V3详解_img_43.jpg)

FlashAttention V3 Hopper FP8

# 总结

本文首先从Online-Softmax的角度切入，由浅入深地讲解了3-pass Safe-Softmax、2-pass Online-Softmax以及1-pass FlashAttention的原理；然后，进一步详细讲解了FlashAttention-1和FlashAttention-2算法中各自的优化点、FlashAttention IO复杂度分析以及适用场景、FlashAttention在分布式训推中的应用；并且，通过图解的方式通俗易懂地讲解了FlashAttention种关于MQA/GQA以及Causal Mask的处理。最后，还梳理了Memory-Efficient Attention的基本算法原理。老样子，错误先更后改，欢迎指正...

# 参考文献

[1] From Online Softmax to FlashAttention(@http://cs.washington.edu): https://courses.cs.washington.edu/courses/cse599m/23sp/notes/flashattn.pdf

[2] FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness: https://arxiv.org/pdf/2205.14135.pdf

[3] FlashAttention-2: Faster Attention with Better Parallelism and Work Partitioning: https://arxiv.org/pdf/2307.08691.pdf

[4] The I/O Complexity of Attention, or How Optimal is Flash Attention?: https://arxiv.org/pdf/2402.07443.pdf

[5] A Case Study in CUDA Kernel Fusion: Implementing FlashAttention-2 on NVIDIA Hopper Architecture using the CUTLASS Library: https://research.colfax-intl.com/wp-content/uploads/2023/12/colfax-flashattention.pdf

[6] Megatron-LM: Training Multi-Billion Parameter Language Models Using Model Parallelism.: https://arxiv.org/pdf/1909.08053.pdf

[7] Antinomi：FlashAttention核心逻辑以及V1 V2差异总结: https://zhuanlan.zhihu.com/p/665170554
