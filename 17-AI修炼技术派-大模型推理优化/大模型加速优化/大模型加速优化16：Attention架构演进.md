原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660539&idx=1&sn=931ea5c9e90ba356e3f9fd1f51def2af&chksm=87cc9ad8b0bb13ceed1896c86060c5b2f2ae0a08a77156c72779dffa3e824acb284fc683392e

# 大模型加速优化16：Attention架构演进

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-10-30 08:30

![封面图](大模型加速优化16：Attention架构演进_img_18.jpg)


2023 年之后，AI Agent 在各行各业加速落地，大语言模型的架构也随之进入了高频迭代的阶段。整体架构上，早期沿用 Transformer Decoder 那套直接残差结构，如今已演进为 Deepseek-V4 所采用的 MHC 架构。FFN 模块则从早期单一的 MLP 稠密结构，走向了当下主流的稀疏专家 MoE 结构。Attention 模块同样经历了换代，由最初的 MHA 一路演化到目前主流的稀疏注意力 DSA 方案。接下来分章节梳理 Attention 模块的架构演进脉络，以及这些演进共同指向的核心目标：

### 一、MHA架构

![](大模型加速优化16：Attention架构演进_img_01.jpg)

在开源大语言模型里，最早期也最具代表性的一批当属 LLaMA1/LLaMA2/LLaMA3 系列，https://huggingface.co/meta-llama。

大语言模型的整体架构脱胎于 Transformer 的Decoder模块，在 NLP 的 GPT 基础上把参数量放大，于是有了「大语言模型」这个称呼。

上图展示的是 LLaMA2-7B 模型 Attention 模块的算子流程图，出处：https://huggingface.co/meta-llama/Llama-2-7b-hf 。

整个流程：

● Hidden States 送入 Attention 模块后，先经过 Linear-Q、Linear-K、Linear-V 三次线性变换，分别得到 Query、Key 与 Value。

● Query 需要叠加相对位置编码，其 Shape 为 [B，32，S，128]：B 是 Batch，32 是 Q 的 Head Num，S 是 Sequence Length，128 是 Q-Head Dim。

● Key 一侧同样要叠加相对位置编码，其 Shape 为 [B，32，S, 128]，各维含义一致：B 是 Batch，32 是 K 的 Head Num，S 是 Sequence Length，128 是 K-Head Dim。

● Value 则不涉及位置编码，它的 Shape 与 Key、Query 保持一致。

● 推理时先由 Prefill 阶段产出首个 Token，随后进入 Decode 阶段逐个自回归解码；每个 Token 的 Key 与 Value 都会被留存下来，构成参与 MHA 计算的 KVCache，其 Shape 为 [N,T,32,128]，其中 N 与 B 含义相同，代表总请求数，T 则表示 Context Length。

● 这里的 MHA 模块即最经典的算子实现方式。

● 最后，MHA 的输出再经 Linear-O 投影，得到 Attention 模块对外输出的 Hidden States。

值得注意的是：

在 MHA 中，KV 的 Head 数量与 Q 完全对齐；Head Num（32）乘上 Head Dim（128）恰好等于 Hidden Size（4096），因此 KV Cache 的 Hidden Size 规模也与 Q 相当，如下图所示：

![](大模型加速优化16：Attention架构演进_img_02.jpg)

对应到上图的 MHA 算子，其计算量可写成：

![](大模型加速优化16：Attention架构演进_img_03.png)

式中 QHN 指 Q 的 Head Num，QHD 指 Q 的 Head Dim。

### 二、GQA架构

![](大模型加速优化16：Attention架构演进_img_04.jpg)

上图为 Qwen-32B 的 Attention 架构算子流程图，参考来源：https://huggingface.co/Qwen/Qwen-32B

之所以选 Qwen3-32B 作为例子，是为了讲清 GQA 的整体设计，它在 MHA 之上做了若干处调整：

● Q 的 Head 数量与 K、V 的 Head 数量不再相等，改为按组共享的注意力计算方式。

● Q、K、V 三条支路各自先做一次 RMSNorm，随后再对 Q 和 K 施加位置编码。

● Q 的 Head Num（64）乘以 Head Dim（128），已不再等于 Hidden Size（5120）。

值得注意的是：

● 在 GQA 中，KV 的 Head 数量显著少于 Q，Qwen3-32B 里只占 Q 的 1/8；从下图可以直观看到 KV Cache 的相对规模随之下降：

![](大模型加速优化16：Attention架构演进_img_05.jpg)

● 落到上图的 GQA 算子，计算量为：

![](大模型加速优化16：Attention架构演进_img_06.png)

式中 QHN 指 Q 的 Head Num，QHD 指 Q 的 Head Dim。

由此可见，压缩 KV Head 的数量并没有带来计算量的等比例下降，原因在于这些 KV Head 是被多个 Q Head 共享的。

### 三、MLA架构

![](大模型加速优化16：Attention架构演进_img_07.jpg)

上图为 Deepseek-R1/V3 的 Attention 架构算子流程图，参考：https://huggingface.co/deepseek-ai/DeepSeek-R1 。

以 Deepseek-R1 为例，重点在于说明 MLA 的整体设计，它相对 MHA 有几处明显不同：

● 在送入 Linear-Q、Linear-K、Linear-V 之前，先对输入的 Hidden States 做一次低秩投影，把 7168 维分别压到 1536 维和 576 维。

● 此外，这里的 RoPE 采用 Partial RoPE 形式，只在每个 Head Dim 内的 64 维上注入位置信息。

● 借助矩阵乘的合并与转置，MHA 算子可以被化简为 MQA 形式

值得注意的是：

● MLA 中 KV 只保留单个 Head，KCache 与 VCache 得以合并，仅需存一份 Cache，如下图所示：

![](大模型加速优化16：Attention架构演进_img_08.jpg)

● 对应图中的 MHA/MQA 算子，计算量为：

![](大模型加速优化16：Attention架构演进_img_09.png)

同样地，退化成 MQA 之后计算量并未随之下降——所有 Q Head 共用一个 KV Head；若仍按 MHA 展开，相对计算量也谈不上减少。

### 四、DSA架构

![](大模型加速优化16：Attention架构演进_img_10.jpg)

上图为 Deepseek-V3.2 的 Attention 架构算子流程图，参考：https://huggingface.co/deepseek-ai/DeepSeek-V3.2 。

下面梳理 Deepseek-V3.2 相对 Deepseek-V3/R1 在 Attention 架构上的关键变化：

新增的 Indexer 模块会先算出当前 Token 与各历史 Token 之间的注意力分数，据此挑出 2048 个历史 Token 参与 DSA 计算。

值得注意的是：

● 与 MLA 相比，DSA 的 KV Cache 数据量实际上反而变多了：KV 虽然仍只有一个 Head，但 Indexer 自身也带了一份 KV Cache，如下图所示：

![](大模型加速优化16：Attention架构演进_img_11.jpg)

● DSA 最实质的收益，是把注意力的计算量压了下来：

![](大模型加速优化16：Attention架构演进_img_12.png)

原本要对整个 Context Length 做注意力，如今只需在 2048 个 Token 上完成计算。

### 五、CSA架构

![](大模型加速优化16：Attention架构演进_img_13.jpg)

上图为 Deepseek-V4-Flash 的 CSA 架构算子流程图，参考：https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-0731。

下面说明 Deepseek-V4 相对 Deepseek-V3.2 在 CSA 架构上的主要调整：

● 先看绿色区域中 Q 的计算：它与 Deepseek 在 MLA、DSA 下的 Q 计算基本同构，差别仅体现在 Shape 上。

● 再看绿色区域的 KV 计算：V 的投影与升秩环节都被去掉，于是注意力首先呈现为 MQA 形态。

● 再看绿色区域的 KVCache：它采用Sliding Window 方案，仅保留最近 128 个 Token 的 KVCache，因而这一步注意力同时等价于一个 SWA。

● 再看红色区域的 Indexer：整体逻辑与 Deepseek-V3.2 基本相同，区别是额外加了一个 Indexer 侧的 Compressor，先把 Indexer 的 KVCache 沿 T 维压到原来的 1/4，再据此计算注意力分数、筛出 512 个 Token 作为 KVCache。

● 最后看黄色区域的 Compressor：它对另一部分 KVCache 同样沿 T 维做 1/4 压缩，压缩结果再由 Indexer 挑出 512 个 Token，作为最终送入注意力计算的 KVCache，因此这一路注意力同时具备 DSA 的性质。

值得注意的是：

● 相较 DSA，CSA 的 KV Cache 总量有明显收缩；需要缓存的内容如下图所示：

![](大模型加速优化16：Attention架构演进_img_14.jpg)

● CSA 带来的最大收益同样落在注意力计算量上：

![](大模型加速优化16：Attention架构演进_img_15.png)

注意力计算的范围也由原本的整个 Context Length，收窄到 (128+512) 个 Token。

### 六、HCA架构

![](大模型加速优化16：Attention架构演进_img_16.jpg)

上图为 Deepseek-V4-Flash 的 HCA 架构算子流程图，参考：https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-0731。

这里主要对比 Deepseek-V4-Flash 的 HCA 与 CSA 之间的差异：

● 看黄色区域的 Compressor 模块，它与 CSA 最显著的差别在于压缩率：CSA 为 4，HCA 则是 128，也就是把 128 个历史 Token 的 KVCache 压成 1 个 Token 的 KVCache。

● 另外，HCA 去掉了由 Indexer 执行的稀疏筛选，不再只挑 2048 个 Token，而是让全部历史 Token 都参与计算——区别只在于每 128 个历史 Token 共用同一份压缩后的 KVCache。

值得注意的是：

● HCA 的 KVCache 数据量相比 CSA 大幅下降，代价则是注意力计算量上升：它不属于 DSA 那类稀疏结构，没有对历史 Token 做筛选，计算量与 MQA 相当。需要缓存的内容如下图所示：

![](大模型加速优化16：Attention架构演进_img_17.jpg)

总体来看，Deepseek 在 Attention 上的这条演进路线，始终围绕日益增长的长文本需求展开：持续从 Context Length 与 Hidden Size 两个维度压缩 KVCache，以此降低注意力计算量与 KVCache 的显存开销。
