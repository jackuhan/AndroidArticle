原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660601&idx=1&sn=925ca5821d2cbc0aa78a6b9f3caf0e44&chksm=87cc9a9ab0bb138c8aac73125b07f6b0bdc5dc7e7ed6a517bfa14ac3e7e96533323383f5c14a

# 大模型加速优化19：vLLM中Prefix Caching详解

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-06 10:59

![封面图](大模型加速优化19：vLLM中Prefix_Caching详解_img_26.jpg)


### 一、前言

这篇文章会带着 vLLM 中 Automatic Prefix Caching 的源码走一遍，并配上我自己画的几张示意图，尽可能把大模型推理里 Prefix Caching 的落地细节说明白。PagedAttention、Prefix Cache（即 RadixAttention）以及 Chunk Prefills 这三项技术，如今在 TensorRT-LLM 与 vLLM 两个主流推理框架里都已经具备，站在工程落地的立场上看，把它们背后的原理搞清楚是有实际收益的。网上关于 PagedAttention 的材料已经相当丰富，此处不再展开，等后续有空我会另写一篇专门梳理 PagedAttention V1/V2。作为该系列的开篇，本文聚焦 Prefix Cache 的关键设计，通过图示与源码两条线索来拆解 vLLM Automatic Prefix Caching 的具体实现。几项技术的演进顺序与对应论文，可参考下面这张图。

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_01.png)

阅读本文之前，最好已经对 PagedAttention 的原理有所了解。本文的主要内容是：

● RadixAttention原理解析

● Hash RadixAttention

● Hash Prefix Tree

● Prefix/Generate 阶段Hash码处理

● Prefix + Generated KV Caching

● 思考一些边界情况

● 在多轮对话中的应用分析

● Prefix Prefill Kernel与Attention Kernel区别

● 应用实践

● Prefix Caching优化相关的其他论文

### 二、RadixAttention原理解析

论文: 《Efficiently Programming Large Language Models using SGLang》

在 LLM 推理的实际业务里，长 system prompt 与多轮对话是两类很常见的形态。前者在不同请求之间往往一字不差，对应的 KV Cache 自然也完全一致；后者每一轮都要把此前所有轮次的上下文一并带上，于是历史轮次算过的 KV Cache 会在后续每一轮里被重新计算一遍。若能把 system prompt 与历史轮次的 KV Cache 留存下来供后续请求直接取用，首 Token 的延迟就能被显著压下去。更进一步，倘若 Prefix Cache 与 Generated KV Cache 都能被缓存，那么多轮对话场景下（边界情况暂不考虑）基本可以认为历史轮次中已生成内容的 recompute 被彻底消除。如下图所示，此时每一轮只有当前轮的 prompt 需要在 prefill 阶段参与计算，历史轮次留下的 Prefix + Generated KV Cache 全部可以命中缓存。（多轮对话场景的详细分析放在后面的章节展开）

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_02.png)

Prefix + Generated KV Caching

RadixAttention 针对的正是上述痛点。它由 SGLang 的论文《Efficiently Programming Large Language Models using SGLang》提出，目标是把 KV Cache 的复用做成自动化的。这里只讨论 RadixAttention 本身，SGLang 的其余设计暂不涉及。与常见的 prefix tree 不同，RadixAttention 选用的数据结构是 radix tree（基数树，坦白说这棵树我此前也并不熟悉）。Radix Tree 的关键之处在于：一个 node 既可以是单个元素，也可以是一段变长序列；当共享前缀的需求发生变化时，树上原本较大的 node 可以被动态拆分成若干小 node。为了让原理不至于讲得过于抽象，下面借助论文中带 LRU 策略的 RadixAttention 操作示例来展开。

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_03.png)

SGLang RadixAttention

图中（1）~（9）刻画的是 Radix Tree 的动态演化过程。树上的每条边都挂着一个标签，用来表示一段子串或一串 token 序列；节点的颜色则标识其状态——绿色代表新加入的节点，蓝色代表已缓存的节点，红色代表被驱逐的节点。下面先拆解前 5 个步骤。

步骤（1）中 Radix Tree 还是空的。步骤（2）里服务端收到用户消息“Hello”，由 LLM 给出回复“Hi”；其中 system prompt 是“You are a helpful assistant”，用户 prompt 为“Hello!”，模型回复为“Hi!”，整段对话被打包成一个大的 node，落到 Radix Tree 的节点 a 上。步骤（3）中同一用户又发来新的 prompt，服务端在 Radix Tree 里找到了这段历史对话的前缀（也就是第一回合），直接复用了它的 KV Cache，新的回合则作为新节点挂到树上。步骤（4）开启了另一个会话，Radix Tree 于是把（3）中的大节点 b 动态拆成两个节点，好让两个会话共用同一段 system prompt。步骤（5）中第二个会话继续推进，但受限于显存，（4）里的节点 c 必须被清理，新的对话内容被缓存进节点 d。

从直观上看，Radix Tree 与 Prefix Tree 的结构颇为相近。需要强调的是，RadixAttention 对 Prefix 阶段和 Generate 阶段产生的 KV Cache 一视同仁，两者都会进入缓存，从而把 KV Cache 被新请求复用的机会放到最大。

### 三、Hash RadixAttention

目前 TensorRT-LLM 与 vLLM 都已经支持 Prefix Caching，开启方式是在启动服务时带上相应参数。TensorRT-LLM 侧要把 enableBlockReuse 置为 True，vLLM 侧则是指定 --enable-prefix-caching。考虑到 TensorRT-LLM 尚处于半开源状态，blockManager 以及若干核心 kernel 并未开放，因此本文选择以 vLLM 的 Prefix Caching 实现作为解读对象。

[RFC] vLLM Automatic Prefix Cachinggithub.com/vllm-project/vllm/issues/2614

vLLM 的 Prefix Caching 沿用了 RadixAttention 的思路，但把 hash 码当作物理 KV Block 的唯一标识，从工程实现的角度看反而更简洁，这里暂且称之为 Hash RadixAttention。block 的分配由 BlockSpaceManagerV1 这个类专门负责。下面这段是 BlockSpaceManagerV1 的 allocate 方法，在分析代码之前先说明一下 SequenceGroup 结构：它在 vLLM 中用于支撑 sampling，同一个 group 内的 seq 共享相同的 prompt，可以理解为同一 prompt 下不同采样路径的结果；对于最简单的 greedy search，group 里只会有一个 seq。回到 prefix caching，可以看到代码会进入 enable_caching 分支，转而调用 gpu_allocator.allocate 完成 block 分配；调用时需要传入当前 block 的 hash 码，以及已经被 hash 处理过的 token 数量。

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_04.png)

BlockSpaceManagerV1: allocate

进入 hash_of_block 函数就能看到，vLLM 是用 prompt 里的 token_ids 算出 hash 值，并以此作为 cache block 的唯一标识。虽然不同 request 的 prompt 在 logical_idx 上存在重复，但落到 hash 这一步，真正参与计算的 token_ids 并不相同。举例来说，请求 A 与请求 B 的 prompt 长度一致而内容不同，此时二者的 num_prompt_blocks 与 logical_idx 完全相同；但在 hash_of_block 内部，用来产生 hash 码的并不是原始的 logical_idx，而是由 logical_idx 结合 block_size 推算出的 token_ids 作为实际 object 去取 hash。这样一来，不同 prompt 的 cache block 就能各自拿到唯一的 hash 码。

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_05.png)

### 四、Hash Prefix Tree

再仔细琢磨这套 hash 编码方式会发现：既然当前 block 的 hash 码依赖此前所有 block 的 token_ids，那么这个唯一的 hash 码其实就隐含了一种唯一的前缀关系。这一点需要留意——只有前缀关系被唯一确定，从 Prefix Cache KV Blocks 里取出的那一串 block 才谈得上共享同一段上下文。把这段代码的逻辑画成图，大致如下：

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_06.png)

Prefix Caching Hash Code

换句话说，这种 hash 编码天然就带有前缀树（Prefix Tree）的能力，只不过它以 PhysicalTokenBlock 为单位：树上的每个 node 对应一个真实的 PhysicalTokenBlock，node 的内容是该 block 的 hash 码，而这个 hash 码又刻画了从根节点到当前 PhysicalTokenBlock 的唯一路径。为了便于理解 Prefix Caching 的实现，我画了下面这张图，如有疏漏欢迎指正。

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_07.png)

vLLM Prefix Caching: Hash Prefix Tree

### 五、Prefix/Generate 阶段 Hash 码处理

Prefix 阶段的 token_ids 在 inference 之前就已确定，因此可以直接用它们算出对应的 block hash 码。那么 Generate 阶段该怎么办？这一阶段的 token_ids 尚未生成，事先无从得知；可矛盾的是，block 又必须先分配出来，否则 Generate 阶段产生的 KV Cache 无处安放。vLLM 的做法是：先给 Generate 阶段要用的 block 挂一个 fake hash，等 generation 跑完、block 被生成的 token 填满之后，再依据真实的 token_ids 把 hash 码更新掉。具体的代码调用关系如下：

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_08.png)

fake hash 调用链路

依据已生成 token_ids 回填 hash 码的调用逻辑如下：_promote_last_block 会基于当前的 logical_token_blocks（其中同时包含 prefix 与 generated 部分），再次调用 hash_of_block 得到 new_hash，然后通过 gpu_allocator.update_hash 把 last block 的 hash 码刷新。

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_09.png)

hash 编码更新

### 六、Prefix+Generated KV Caching

前文的分析表明，RadixAttention 中的 Prefix Caching 同时覆盖 Prefix 与 Generated KV Cache；而 Generated KV Cache 一旦也能被缓存，多轮对话场景下的首 Token 时延优势会相当明显。因此我特别关心 vLLM 的实际实现是否与 RadixAttention 的描述对得上。为此我提了个 issue 向 vLLM 团队求证，得到的答复是 yes! 也就是说，相较于只缓存 Prefix Cache，vLLM 的 Prefix Caching 把 Generated KV Cache 一并缓存了下来，在多轮对话中基本可以把历史轮次已生成内容的 recompute 抹掉。issue 链接附在下面：

[Doc]: Will both the prompts and generated kv cache reuse if enable_prefix_caching flag is ON?github.com/vllm-project/vllm/issues/4104

在 vLLM 中，enable_caching 情形下实际启用的是 CachedBlockAllocator。从 BlockSpaceManagerV1 一路到 CachedBlockAllocator 的调用链看上去有些绕，需要慢慢梳理；不过只要把握住两个要点，vLLM 这套 Prefix + Generated KV Caching 就很容易理解。

● 核心点 1：CachedBlockAllocator 提供的是一套通用的 Cache 能力，并不区分 Prefix 还是 Generate 阶段——只要 KV Cache 被产出，就会先写进 cached_blocks table，其中 key 是 block_hash，value 是 block_id。

● 核心点 2：无论处于 Prefix 还是 Generate 阶段，对外都只调用 allocate 这一个接口，没有第二个入口。

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_10.png)

vLLM CachedBlockAllocator: Prefix + Generated KV Caching

CachedBlockAllocator 里有一个很重要的概念 ref_count，即 block 被引用的次数。当 block 的 ref_count >= 1 时，它会被保留在 cached_blocks 中；一旦 ref_count 归 0，该 block 就会从 cached_blocks 里移除，并通过 evictor.add() 挂到 LRUEvictor 的 free_table 上，等待被复用或者被真正逐出。这里要区分清楚：ref_count=0 并不等于空间已被释放，只有显存吃紧、block 被 evict 且 computed=False 之后，它才彻底无法复用。vLLM 源码中对应的处理逻辑如下：

● CachedBlockAllocator: allocate

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_11.png)

CachedBlockAllocator: allocate

顺着上图里 allocate 的三条分支，还可以进一步推断它们各自对应的真实场景——也就是究竟在什么情况下命中的是 Prefix KV Cache，什么情况下命中的是 Generated KV Cache。

（1）block 位于 evictor 中：直接从 evictor 取出复用，并将 ref_count 加 1。这种情形命中 Generated KV Cache 的可能性更大——Generate 阶段产出的 token 对每个 request 而言基本都是独有的，被引用的次数自然偏低，通常就是 1。请求生成完毕并返回用户后，其对应 KV Blocks 的实际 ref_count 归 0，CachedBlockAllocator 便会调用 free 将其放入 LRUEvictor。也就是说，LRUEvictor 的 free_table 里囤积的多数是 Generated KV Cache，它们既可能在后续被命中复用，也可能在显存不足时被真正逐出。

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_12.png)

CachedBlockAllocator: free

（2）block 既不在 cached_blocks 中，也不在 evictor 中：此时直接调用 allocate_block 分配一块新的，并把 ref_count 置为 1。这说明 Prefix KV Cache 与 Generated KV Cache 都没有命中，新分配的 block 会被登记进 cache_blocks table，成为一份新的 cache。

（3）block 位于 cached_blocks 中：用 block_hash 取出对应的 cached block，并将 ref_count 加 1。这种情形命中 Prefix KV Cache 的可能性更大。尤其是当多个请求共用同一段 system prompt 时，该 system prompt 对应的 Prefix KV Cache 因 ref_count 长期保持在 1 以上，会长时间驻留在 cached_blocks 里，从而被后续同 system prompt 的请求命中。

● CachedBlockAllocator: LRUEvictor

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_13.png)

CachedBlockAllocator: LRUEvictor

这一部分对应 LRUEvictor 的实现。LRUEvictor 对外主要提供 add、remove、evict 三项能力，内部持有一个 free_table 成员变量。

（1）Evictor.add：负责把 ref_count 为 0 的 block 登记到 free_table 中，交由后续调度处理。free_table 里所有 block 的 computed flag 都是 True，因此 Evictor.add() 只是把 ref_count 归零的 block 记录下来，并没有真正抹掉 computed 状态。这意味着 free_table 中的 block 之后仍可能被新请求命中而复用（Evictor.remove），或者在显存不足时被真正逐出（Evictor.evict）。

（2）Evictor.remove：依据传入的 block_hash，把对应的 block 从 free_table 中取出并复用。

（3）Evictor.evict：执行真正的逐出，把 free_table 中距当前时刻最久未被访问的 block 淘汰掉。free_table 用的是 OrderedDict，因此可以认为最早放进去的就是最久远的 block。当出现其他 block 的 access_time 早于所选 evicted_block 的情况时，则会改为挑 num_hashed_tokens 最大的 block 逐出——这样处理是合理的，num_hashed_tokens 越大意味着该 block 被 reuse 的可能性越小，理应优先淘汰。

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_14.png)

CachedBlockAllocator: allocate_block

从代码上看，当 current_num_blocks == self.num_blocks 时，说明已经没有非 computed 的 block 可用，此时会调用 evictor.evict()，从 free_table 中取一个 ref_count 为 0 的 block 交给新请求；若仍有足够的空闲 block，则直接分配新的，不会走到 evictor.evict() 这条路径。再强调一次，free_table 里的 block 同样是用过的 block，computed 状态为 True，并不是真正意义上的空闲 block。

### 七、思考一些边界情况

至此，vLLM Automatic Prefix Caching 的原理与代码已大致梳理完毕，接下来不妨思考一个有意思的问题：什么情况下 Prefix/Generated KV Cache 会永远无法命中？（后续若还有新的思考，会继续补进这一小节）答案与 block_size 的配置以及 last block 的处理方式有关，具体有两类边界情形会命中失败：

（1）先看 last block 中的 slots 没有被填满的情况。vLLM 在这里采用了 Copy on write 策略，按我的理解，这意味着 last block 不会被不同 seq 共享，也就不会被不同 request 共享。

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_15.png)

last block没有被填满

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_16.png)

判断last block是否用满

但正因为 last block 没被填满，_is_last_block_full 会返回 False，代码也就不会进入 _promote_last_block，无法按实际生成的 token_ids 刷新 hash 码，而是继续沿用 fake hash。而新请求计算 hash 码时以 block 为最小单位，且 hash 取值取决于真实的 token_ids，不可能与 fake hash 撞上，于是这块 cache 无法被后续请求命中。（若理解有偏差，欢迎指正~）

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_17.png)

Copy on write

（2）其次，当一个请求的 prefix+generated token 总数不足 block_size 时，last block 同时也是 first block，同样落在（1）所述的范围内。由此可以推断：同一个请求第二次到达 vLLM 时，是命中不了 cache 的。翻看 vLLM 现有源码，其中一句注释似乎正是在说明这一现象。

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_18.png)

### 八、在多轮对话中的应用分析

不难想见，Prefix Caching 在长 system prompt 与多轮对话这两类场景中价值极大。尤其在多轮对话里，随着轮次不断累积，新一轮请求所携带的 prefix（prompt）会越来越长——按每轮生成 512 个 token 估算，只需 8 轮就会顶到 4K 长度。因此，模型服务若具备 prefix caching 能力，首 Token 时延会被大幅压低，用户体验随之改善。vLLM 的 prefix caching 实现同时覆盖了 Prefix 与 Generated KV Cache，下面分别看只有 Prefix、以及 Prefix 与 Generated KV Cache 兼具这两种情况下，多轮对话中的表现。

（1）仅开启 Prefix Caching 时的多轮对话分析。如下图所示，若只缓存 Prefix，每一轮新对话的 prompt 里总有两段需要在 prefill 阶段重算：一段是上一轮的输出，另一段是本轮的输入。上一轮输出由于未被缓存，只能在本轮 prefill 阶段重新算一遍，这部分耗时取决于上一轮生成的 token 数。Chunk Prefills 论文（SARATHI: Efficient LLM Inference by Piggybacking Decodes with Chunked Prefills）里有一个观察："at small batch sizes, the decode cost per token can be as high as ∼ 200 times the prefill cost per token"，也就是说，prefill 阶段算 200 个 token 的耗时大致相当于 generate 阶段算 1 个 token 的耗时。据此，若上一轮生成了 200 个 token，本轮 prefill 因 recompute 而多出的时间，就相当于 generate 阶段多生成一个 token。

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_19.png)

Only Prefix KV Caching

（2）Prefix + Generated KV Cache 兼具时的多轮对话分析。与只缓存 Prefix Cache 相比，vLLM 的 Prefix Caching 把 Generated KV Cache 也一并缓存，在多轮对话中（暂不考虑边界情况）基本可以认为历史轮次已生成内容的 recompute 被消除。如下图所示，此时每一轮只有当前轮的 prompt 需要在 prefill 阶段参与计算，历史轮次留下的 Prefix + Generated KV Cache 都能命中。

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_20.png)

Prefix + Generated KV Caching

需要留意的是，实际业务中当 QPS 偏高、显存吃紧时，vLLM 会按 LRU 算法从 Prefix + Generated KV Cache 中挑一部分逐出，好让新请求有足够的空闲 blocks 完成推理。因此，要把 vLLM Automatic Prefix Caching 用好，以下几点值得考虑：

● 尽量让各模型服务实例的负载保持均衡，避免出现 pending，单个实例分到的 QPS 不宜过高。

● 同一个对话 session 的不同轮次请求，应尽量落到同一个模型服务实例上，以便充分吃到历史缓存。KV Cache 在实例之间并不共享，因此同一 session 的多轮历史缓存只有在同一实例上才有意义。

● system prompt 相同或相近的请求，应尽可能发往同一个模型服务实例推理。

### 九、Prefix Prefill Kernel与Attention Kernel区别

还有一点需要说明：启用 Prefix Caching 之后，常规的 Attention kernel 就无法用来计算 Prefill 阶段的注意力结果了。原因在于常规 kernel 隐含了一个前提——Q_len 等于 KV_len，且二者都等于 prompt_len；而有了 Prefix Caching，这个前提不再成立。当前请求的 prompt 中会有一部分 KV Cache 直接命中缓存、无需重复计算，因此 Q_len < prompt_len；但每个 query 仍要与全部历史 KV 做 Attention，故 KV_len 依旧等于 prompt_len。于是出现了 Q_len < KV_len = prompt_len 的局面，需要另写一个 kernel 来应对。vLLM 正是这么做的，prefix prefill kernel 的代码位于 vllm/attention/ops/prefix_prefill.py；一旦启用了 prefix caching，就会走到这里基于 triton 实现的 prefix prefill kernel。

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_21.png)

prefix prefill kernel

prefix prefill kernel 本身还有不少细节，此处先简要交代它所要解决的问题。

### 十、应用实践

最后简单说明一下 Prefix Caching 在 vLLM 中如何开启，用法相当直接。

● 离线推理：只需指定 enable_prefix_caching=True，示例取自 vllm/bechmark_prefix_caching.py

```
import time
from vllm import LLM, SamplingParams
PROMPT ="You are a helpful assistant in recognizes the content of tables in markdown format. Here is a table as fellows. You need to answer my question about the table.\n# Table\n|Opening|Opening|Sl. No.|Film|Cast|Director|Music Director|Notes|\n|----|----|----|----|----|----|----|----|\n|J A N|9|1|Agni Pushpam|Jayabharathi, Kamalahasan|Jeassy|M. K. Arjunan||\n|J A N|16|2|Priyamvada|Mohan Sharma, Lakshmi, KPAC Lalitha|K. S. Sethumadhavan|V. Dakshinamoorthy||\n|J A N|23|3|Yakshagaanam|Madhu, Sheela|Sheela|M. S. Viswanathan||\n|J A N|30|4|Paalkkadal|Sheela, Sharada|T. K. Prasad|A. T. Ummer||\n|F E B|5|5|Amma|Madhu, Srividya|M. Krishnan Nair|M. K. Arjunan||\n|F E B|13|6|Appooppan|Thikkurissi Sukumaran Nair, Kamal Haasan|P. Bhaskaran|M. S. Baburaj||\n|F E B|20|7|Srishti|Chowalloor Krishnankutty, Ravi Alummoodu|K. T. Muhammad|M. S. Baburaj||\n|F E B|20|8|Vanadevatha|Prem Nazir, Madhubala|Yusufali Kechery|G. Devarajan||\n|F E B|27|9|Samasya|Madhu, Kamalahaasan|K. Thankappan|Shyam||\n|F E B|27|10|Yudhabhoomi|K. P. Ummer, Vidhubala|Crossbelt Mani|R. K. Shekhar||\n|M A R|5|11|Seemantha Puthran|Prem Nazir, Jayabharathi|A. B. Raj|M. K. Arjunan||\n|M A R|12|12|Swapnadanam|Rani Chandra, Dr. Mohandas|K. G. George|Bhaskar Chandavarkar||\n|M A R|19|13|Thulavarsham|Prem Nazir, sreedevi, Sudheer|N. Sankaran Nair|V. Dakshinamoorthy||\n|M A R|20|14|Aruthu|Kaviyoor Ponnamma, Kamalahasan|Ravi|G. Devarajan||\n|M A R|26|15|Swimming Pool|Kamal Haasan, M. G. Soman|J. Sasikumar|M. K. Arjunan||\n\n# Question\nWhat' s the content in the (1,1) cells\n"# noqa: E501

deftest_prefix(llm=None, sampling_params=None, prompts=None):
    start_time = time.time()
    llm.generate(prompts, sampling_params=sampling_params)
    end_time = time.time()
print(f"cost time {end_time - start_time}")

defmain(args):
    llm = LLM(model="baichuan-inc/Baichuan2-13B-Chat",
              tokenizer_mode='auto',
              trust_remote_code=True,
              enforce_eager=True,
              tensor_parallel_size=2,
              enable_prefix_caching=True)

    num_prompts =100
    prompts =[PROMPT]* num_prompts
    sampling_params = SamplingParams(temperature=0, max_tokens=10)
print("------warm up------")
    test_prefix(llm=llm,prompts=prompts,sampling_params=sampling_params)
print("------start generating------")
    test_prefix(llm=llm,prompts=prompts,sampling_params=sampling_params,)
```

● 在线服务：启动服务时追加 --enable-prefix-caching 即可

```
python3 -m vllm.entrypoints.openai.api_server \
    --model Qwen/Qwen1.5-72B-Chat \
    --tensor-parallel-size 8\
    --trust-remote-code \
    --enable-prefix-caching \# 开启vLLM Automatic Prefix Caching
    --enforce-eager \
    --gpu-memory-utilization 0.9
```

### 十一、相关的其他论文

围绕 Prefix Caching 的优化思路并不止 SGLang RadixAttention 与 vLLM 这一套。同期论文还有 Prompt Cache、Shared Prefixes、ChunkAttention 等，不过它们大多只盯着 Prefix 本身，属于“Only Prefix Caching”的范畴，参考价值仍在，但通用性上不如 SGLang RadixAttention 与 vLLM 的 Hash 版 RadixAttention。就个人偏好而言，我更欣赏 vLLM 的 Hash RadixAttention——它用 token_ids 巧妙地构造 hash 码，使 hash 码本身兼具前缀树（Prefix Tree）的能力，从而保证了 Prefix/Generated KV Caching 中上下文语义的唯一性与正确性。

● Prompt Cache

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_22.png)

● Prompt CacheShared Prefixes

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_23.png)

● Shared PrefixesChunkAttention

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_24.png)

● ChunkAttention[Prompt Cache]: Modular Attention Reuse for Low-Latency Inference(@yale.edu)

● [Cache Similarity]: Efficient Prompt Caching via Embedding Similarity(@UC Berkeley)

● [Shared Prefixes]: Hydragen: High-Throughput LLM Inference with Shared Prefixes(@Stanford University)

● [ChunkAttention]: ChunkAttention: Efficient Self-Attention with Prefix-Aware KV Cache and Two-Phase Partition(@microsoft.com)

若想了解更全面的 KV Cache 优化论文，可以翻看我整理的 Awesome LLM Inference 仓库：

![](大模型加速优化19：vLLM中Prefix_Caching详解_img_25.png)

Awesome LLM Inference

A curated list of Awesome LLM Inference Paper with codegithub.com/xlite-dev/Awesome-LLM-Inference

### 十二、总结

本文先讲清了 SGLang RadixAttention 的原理，随后结合图示与代码，对 vLLM 中的 Hash RadixAttention 实现做了细致剖析，内容涵盖 Hash RadixAttention、Hash Prefix Tree、Prefix/Generate 阶段 hash 码的处理、Prefix + Generated KV Caching 的调度逻辑、边界情形探讨、vLLM Automatic Prefix Caching 在多轮对话中的应用分析，以及代码层面的应用实践。
