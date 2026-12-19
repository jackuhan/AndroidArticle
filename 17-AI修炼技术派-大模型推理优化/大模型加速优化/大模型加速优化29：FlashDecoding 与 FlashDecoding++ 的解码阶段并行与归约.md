原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660797&idx=1&sn=da7c5feb7b63da6b7dc4b81b4a263f13&chksm=87cc99deb0bb10c88440553cf1477731475468c58156c161d2b11e6a03fc2efda90ea9bd196d

# 大模型加速优化29：FlashDecoding 与 FlashDecoding++ 的解码阶段并行与归约

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-13 19:15

![封面图](大模型加速优化29：FlashDecoding_与_FlashDecoding++_的解码阶段并行与归约_img_11.jpg)


### 0x00 前言

![图1](大模型加速优化29：FlashDecoding_与_FlashDecoding++_的解码阶段并行与归约_img_01.png)

把FlashDecoding和FlashDecoding++单独拎出来，打算整理成一篇Decoding优化的文章，更多细节另行补充。上一篇Attention优化的文章，已经细致讲过FlashAttention-1和FlashAttention-2算法各自的优化点、FlashAttention IO复杂度分析以及适用场景、FlashAttention在分布式训推中的应用；并且用图解的方式通俗地讲解了FlashAttention种关于MQA/GQA以及Causal Mask的处理。最后还梳理了Memory-Efficient Attention。建议先读完上一篇，再来看本篇：

本人更多的技术笔记以及CUDA学习笔记，欢迎到LeetCUDA（CUDA Learn Notes with PyTorch）查阅。LeetCUDA收录了本人的**LLM/VLM**文章整理，以及对**FlashAttention、SGEMM、HGEMM、GEMV**等常见**CUDA Kernel**的**样例代码**，当时已经累计 **3k+ stars**，传送门**：**https://github.com/xlite-dev/LeetCUDA

### 0x01 FlashDecoding[[1]](https://zhuanlan.zhihu.com/p/696075602#ref_1)

通常FlashAttention forward pass会在Q的seqlen维度以及batch_size维度上做并行。可以看到，对于当前的Q的分块Queries，forward pass会在thread block里逐个遍历所有的K, V分块，算出各个分块的局部Attention输出。每个局部的Attention输出，会在thread block内部遍历的过程中，随着每一次迭代、根据当前次迭代的值做scale，直到沿着K,V的迭代跑完，才拿到最终正确的Output。

![图2](大模型加速优化29：FlashDecoding_与_FlashDecoding++_的解码阶段并行与归约_img_02.jpg)

FlashAttention forward pass Parallel across blocks of queries and batch size

这种做法放在训练的forward上是work的，因为训练时seqlen或bs往往比较大，GPU资源能被有效利用。可到了推理的Generation阶段，生成是逐token进行的，在利用KV Cache的情况下，每次推理实际的queries token数为1，已经没法靠queries做并行了，GPU资源也就用不起来，尤其当bs还比较小时，GPU资源的浪费会更加严重。针对这种情形，FlashAttention作者开发了FlashDecoding，对推理阶段的forward做优化。基本的思路其实也很直观：既然Q和BS都没法进一步并行，那么改成对K,V做并行是不是就行了呢？没错，这正是FlashDecoding的思路。

![图3](大模型加速优化29：FlashDecoding_与_FlashDecoding++_的解码阶段并行与归约_img_03.jpg)

FlashDecoding Parallel across K and V

FlashDecoding的具体做法如下：

> 1. 首先，把K/V切分成更小的块，比如5块；
> 2. 接着在这些K/V块上用标准FlashAttention做计算，拿到所有小块的局部结果
> 3. 最后，用一个额外的kernel做全局的reduce，得到正确输出

在128K context下，FlashDecoding要比标准FlashAttention快50倍。

![图4](大模型加速优化29：FlashDecoding_与_FlashDecoding++_的解码阶段并行与归约_img_04.jpg)

FlashDecoding vs FlashAttention

除了FlashAttention repo本身，当时像TRT-LLM和vLLM也都在generation阶段，针对小bs*headnum借用了FlashDecoding的思路做优化，TRT-LLM里提供了multi_block_mode选项来控制，而vLLM里则是实现了PagedAttention V2来支持。至于prompt阶段，vLLM则通过xformers的flash-attn后端做推理。

### 0x02 FlashDecoding++[[2]](https://zhuanlan.zhihu.com/p/696075602#ref_2)（非官方）

![图5](大模型加速优化29：FlashDecoding_与_FlashDecoding++_的解码阶段并行与归约_img_05.jpg)

FlashDecoding++最主要的创新点，是提出了基于统一max值的异步softmax。我们知道，safe-softmax的计算公式里，得先求出每行x的最大值，减掉这个max(x)之后再做softmax，以此防止数值溢出。

\begin{aligned} \operatorname{softmax}(x) & =\frac{\left[e^{x_1-m(x)}, \ldots, e^{x_d-m(x)}\right]}{\sum_i e^{x_i-m(x)}} \\ & =\frac{\left[e^{x_1-\phi}, \ldots, e^{x_d-\phi}\right]}{\sum_i e^{x_i-\phi}}, \forall \phi \in \mathbb{R} \end{aligned} \\FlashDecoding++认为，这个max值未必需要online计算max(x)，取一个合理的先验值 \phi 即可。我们对上边的公式分子分母提取公因式，可以得到：

\begin{aligned} \operatorname{softmax}(x) & =\frac{e^{-m(x)}\left[e^{x_1}, \ldots, e^{x_d}\right]}{e^{-m(x)}\sum_i e^{x_i}} \\ & =\frac{e^{-\phi}\left[e^{x_1}, \ldots, e^{x_d}\right]}{e^{-\phi}\sum_i e^{x_i}}, \forall \phi \in \mathbb{R} \\ & =\frac{\left[e^{x_1}, \ldots, e^{x_d}\right]}{\sum_i e^{x_i}}, \forall \phi \in \mathbb{R} \end{aligned} \\可以发现，采用先验值 \phi 与直接计算max(x)，最终softmax的结果在数学上是等价的。难点在于怎么定这个先验值 \phi 才能避免数值异常，比如面对一个很小的x，倘若此时取了一个非常大的先验值 \phi，就可能让概率值出现异常。FlashDecoding++认为一个合理的先验值 \phi，可以直接从数据集里统计得到。对于不同的模型，这个先验值也各不相同。

![图6](大模型加速优化29：FlashDecoding_与_FlashDecoding++_的解码阶段并行与归约_img_06.jpg)

在工程实现上，FlashDecoding++用了Fallback的做法，因为即便是从数据集中统计得到的先验值 \phi ，也没法覆盖所有的corner case，仍有可能导致overflow。因此一旦出现数值溢出，FlashDecoding++就Fallback到FlashDecoding的计算。

![图7](大模型加速优化29：FlashDecoding_与_FlashDecoding++_的解码阶段并行与归约_img_07.jpg)

结合一些工程上对GEMV/GEMM Tensor Cores padding和Kernel调度优化，FlashDecoding++对比FlashDecoding大概有37%的性能提升，提升幅度还是相当明显的。不过FlashDecoding++代码并没有开源，具体实现暂时无从探究。另外对论文里提到的异步softmax当时我也有些疑惑，因为FlashDecoding++虽然提出了统一先验值 \phi，解决了求max(x)值的问题，却依然没有解决softmax依赖求和项 \sum_i e^{x_i} 的问题，所以按这个逻辑理解，softmax的计算应该还是没法真正意义上并行的。但由于分子的计算不必再在每次iteration里执行rescale计算，每个thread block的内层循环针对K,V，只负责当前块中的softmax分子计算以及累计求和项即可，确实能省下非matmul计算量。这点优化和FlashAttention-2中减少非matmul计算的逻辑是异曲同工的。

![图8](大模型加速优化29：FlashDecoding_与_FlashDecoding++_的解码阶段并行与归约_img_08.jpg)

FlashDecoding++ vs FlashDecoding

这里先感谢 @MathsCode 在评论中的提示。我也试着把论文中给出的算法逻辑理一理，梳理出“异步”的思路。

![图9](大模型加速优化29：FlashDecoding_与_FlashDecoding++_的解码阶段并行与归约_img_09.jpg)

FlashDecoding++ asynchronously softmax

去掉求max(x)的依赖之后，Attention的计算可以简化成上边的计算。这该怎么理解呢？我们可以发现分子部分 \sum_{i=1}^{d / p} e^{x_i^{(j)}-\phi} \cdot v_i^{(j)} 和分母部分 \sum_{i=1}^{d / p} e^{x_i^{(j)}-\phi} 这时不依赖 m=max(x) ，也就是说此时分子分母的局部分块都可以与N无关。公式中的 p 可以理解成对K,V进行 p 个分块， x=\left[x^{(1)}, \ldots, x^{(p)}\right] 就是对应 QK^{T} 的结果，每一个分块的结果为 x_{i}^{(j)} ，对于某个j，i从1到d/p，那么可以把Attention计算拆解成两个step：

（1）只需把分子部分 \sum_{i=1}^{d / p} e^{x_i^{(j)}-\phi} \cdot v_i^{(j)} 和分母部分 \sum_{i=1}^{d / p} e^{x_i^{(j)}-\phi}放进一个thread block计算即可，每个thread block之间不需要rescale，也就无需通信，thread block之间是可以并行的；

（2）待（1）中的每个thread block拿到局部结果后，再做一次整体的softmax计算。

把FlashDecoding++和FlashDecoding的计算流程对比画一下，如下。优化点在于，FlashDecoding++在Step[1]，计算量比FlashDecoding直接使用的FA2要少。

![图10](大模型加速优化29：FlashDecoding_与_FlashDecoding++_的解码阶段并行与归约_img_10.jpg)

FlashDecoding++对应的forward pass，估摸着大概长这样：（修改自FA2 forward pass）

\begin{aligned} \\ & \ell^{(1)} = \operatorname{rowsum}\left(e^{\mathbf{S}^{(1)}-\phi}\right) \in \mathbb{R}^{B_r} \\ & \tilde{\mathbf{O}}^{(1)} =e^{\mathbf{S}^{(1)}-\phi} \mathbf{V}^{(1)} \in \mathbb{R}^{B_r \times d} \\ & \ell^{(2)} = \operatorname{rowsum}\left(e^{\mathbf{S}^{(2)}-\phi}\right) \\ & \tilde{\mathbf{O}}^{(2)}=e^{s^{(2)}-\phi} \mathbf{V}^{(2)} \\ & \mathbf{O}^{(2)}=\operatorname{diag}\left(\ell^{(1)}+ \ell^{(2)}\right)^{-1} (\tilde{\mathbf{O}}^{(1)}+\tilde{\mathbf{O}}^{(2)})=\mathbf{O} \end{aligned} \\再来对比一下原来FlashAttention2的forward pass： \begin{aligned} m^{(1)} & =\operatorname{rowmax}\left(\mathbf{S}^{(1)}\right) \in \mathbb{R}^{B_r} \\ \ell^{(1)} & =\operatorname{rowsum}\left(e^{\mathbf{S}^{(1)}-m^{(1)}}\right) \in \mathbb{R}^{B_r} \\ \tilde{\mathbf{O}}^{(1)} & =e^{\mathbf{S}^{(1)}-m^{(1)}} \mathbf{V}^{(1)} \in \mathbb{R}^{B_r \times d} \\ m^{(2)} & =\max \left(m^{(1)}, \operatorname{rowmax}\left(\mathbf{S}^{(2)}\right)\right)=m \end{aligned} \\ \ell^{(2)}=e^{m^{(1)}-m^{(2)}} \ell^{(1)}+\operatorname{rowsum}\left(e^{\mathbf{S}^{(2)}-m^{(2)}}\right)=\operatorname{rowsum}\left(e^{\mathbf{S}^{(1)}-m}\right)+\operatorname{rowsum}\left(e^{\mathbf{S}^{(2)}-m}\right)=\ell \\ \begin{aligned} & \tilde{\mathbf{O}}^{(2)}=e^{s^{(1)}-m} \mathbf{V}^{(1)}+e^{s^{(2)}-m} \mathbf{V}^{(2)} \\ & \mathbf{O}^{(2)}=\operatorname{diag}\left(\ell^{(2)}\right)^{-1} \tilde{\mathbf{O}}^{(2)}=\mathbf{O} \end{aligned} \\可以看到FlashDecoding++的forward pass在step[1]中，内循环的每个迭代步，计算可以完全并行，不必再做额外rescale。而FA2由于需要rescale，KV内循环的每次迭代并不独立，当前次迭代得对上一次迭代的结果做rescale。因此，对于FlashDecoding++，可以在K,V维度切成多个chunk，分给不同的thread block并行计算，最后再校正一次即可。 我们知道，FlashDecoding也在KV维度切成了多个chunk，只是每个chunk内用FlashAttention2计算，FlashAttention2还有针对KV的循环的micro chunk，在micro chunk这个循环中，每次迭代都得做rescale。

### 0x03 总结

本文分析了FlashDecoding和FlashDecoding++的原理，并对比了两者在算法上的区别。另外插一句，LLM推理部署各方向新进展，推荐我整理的Awesome-LLM-Inference，传送门：https://github.com/xlite-dev/Awesome-LLM-Inference

本人更多的技术笔记以及CUDA学习笔记，欢迎到LeetCUDA（CUDA Learn Notes with PyTorch）查阅。LeetCUDA收录了本人的**LLM/VLM**文章整理，以及对**FlashAttention、SGEMM、HGEMM、GEMV**等常见**CUDA Kernel**的**样例实现**，当时已经累计 **3k+ stars**，传送门**：**https://github.com/xlite-dev/LeetCUDA

## 参考

1. ^Flash-Decoding for long-context inference.https://crfm.stanford.edu/2023/10/12/flashdecoding.html
2. ^FLASHDECODING++: FASTER LARGE LANGUAGE MODEL INFERENCE ON GPUS.https://arxiv.org/pdf/2311.01282.pdf
