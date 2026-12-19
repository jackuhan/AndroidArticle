原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660374&idx=1&sn=66c35e295b3ab42b54029b527bb8e19a&chksm=87cc9b75b0bb12639974beee6ad3cf56ed5d08963eaf85d06ae3e69ba1f408e41918e56757b7

# 大模型加速优化12：KV Cache优化技术演进与概览

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-10-27 08:56

![封面图](大模型加速优化12：KV_Cache优化技术演进与概览_img_01.jpg)


## 第1章：KV Cache 的本质——LLM 推理中的内存瓶颈与复用哲学

### 1.1 自注意力回顾：为什么 KV Cache 存在

多头自注意力（Multi-Head Self-Attention）构成了 Transformer 的运算核心。给定一段输入序列，其中每个 token 都要被映射为 Query（Q）、Key（K）、Value（V）三组向量，再按下式完成信息聚合：

Attention(Q, K, V) = softmax(Q × Kᵀ / √d_k) × V

进入解码阶段（Decoding）之后，模型沿着从左到右的方向一次产出一个 token。当要生成第 t 个 token 时，它必须与前面已经出现的全部 token 逐一算出注意力分布。由此带来两个直接后果：

● token 每多一个，K 与 V 两个矩阵就相应多出一列（也可以理解成一行）

● 若每一步都把此前所有 token 的 K、V 重算一遍，复杂度将升到 O(n²)

● 关键认识在于：已生成 token 对应的 K 与 V 在整个解码过程中始终固定，只要算过一次，后续每个 token 都能直接取用

KV Cache 正是为解决这件事而出现：第一次算完就把各层的 K、V 张量留在内存里，之后需要时直接读取，不必重算。

### 1.2 KV Cache 的经典定义

关于 KV Cache，最经典的表述其实很朴素：

```
把 Transformer 各层算过的 Key、Value 张量留存下来，让它们的复用代价低于重新计算。一旦命中（Hit），数据可直接从 GPU HBM 取出，耗时约 1-2 μs；一旦缺失（Miss），就要把此前所有 token 的 K、V 重新算一遍，耗时升到 10-100 ms 量级，两者相差 4-5 个数量级。
```

### 1.3 内存占用公式推导

落到生产环境，KV Cache 吃掉多少显存往往是最要命的那个数字。下面一步步推一遍：

先看单个 token 在单层上需要多大空间：

kv_size_per_token_per_layer = 2 × hidden_size × num_kv_heads / num_heads × sizeof(dtype)

在常见的 MQA/GQA 架构里（num_kv_heads < num_heads），KV 的 head 维度实际取 num_kv_heads × head_dim。

再把层数、批大小和序列长度一并计入：

KV_Cache_Memory = batch_size × seq_len × num_layers × 2 × hidden_size × num_kv_heads / num_heads × sizeof(dtype)

换成另一种更直观的写法：

KV_Cache_Memory = batch_size × seq_len × num_layers × 2 × hidden_size × sizeof(dtype) / (num_heads / num_kv_heads)

代入真实模型算几个例子：

| 模型 | 参数 | Hidden Size | Layers | KV Heads | FP16 KV Cache (4K 上下文) | FP16 KV Cache (128K 上下文) |
| --- | --- | --- | --- | --- | --- | --- |
| Llama-2-7B | 7B | 4096 | 32 | 32 (MHA) | 1.0 GB | 32 GB |
| Llama-2-70B | 70B | 8192 | 80 | 8 (GQA) | 5.0 GB | 160 GB |
| Qwen-72B | 72B | 8192 | 80 | 64 (GQA) | 5.0 GB | 160 GB |
| Mixtral-8x7B | 47B | 4096 | 32 | 8 (GQA) | 2.5 GB | 80 GB |

由此得到一个关键判断：70B 量级的模型处理一个 128K 上下文请求，仅 KV Cache 就要 160 GB，单张 A100 的 80GB 显存根本装不下。

### 1.4 KV Cache 的演化定位：从微架构优化到系统级约束

| 时间 | 定位 | 关注点 |
| --- | --- | --- |
| 2020-2022 | 微架构优化 | 简单缓存策略、连续张量存储 |
| 2022-2024 | 引擎级优化 | PagedAttention、动态分配、前缀缓存 |
| 2024-2026 | 系统级约束 | 压缩/量化、分层卸载、多卡一致性、CXL 内存扩展 |

今天再谈 KV Cache，话题早已越出单个模块，它是一项横跨四个层次的系统约束：

1) 模型层：注意力结构怎么选（MQA/GQA/MLA）、上下文窗口开多长

2) 框架层：PagedAttention、连续批处理与前缀复用

3) 系统层：HBM 显存如何分配、向 CPU DRAM 卸载、SSD 做缓存、NUMA 感知

4) 硬件层：HBM 带宽、PCIe 通道、NVLink 拓扑以及 CXL 远端内存

可以用一句话来判断：2020 年以前的单卡时代，框架开发者自己就能把 KV Cache 设计好，堆内存即可解决。到了 2026 年之后，这条路走不通了——只有同时吃透模型架构、框架实现、系统调度与硬件拓扑，才可能把 KV Cache 系统设计做好。

### 1.5 三大核心矛盾

KV Cache 的系统设计，说到底是在三个彼此拉扯的目标之间做取舍：

### 矛盾一：容量 vs 延迟

1) 要大容量：上下文更长、batch 更大，内存需求随之上涨

2) 要低延迟：GPU HBM 访问最快，可惜容量只有 80GB/192GB

3) 真正棘手的地方：KV Cache 一旦超出 HBM，是卸载到 CPU DRAM（延迟放大百倍），还是压缩后再放（精度受损）？

### 矛盾二：局部性 vs 批次复杂度

1) 时间局部性：多轮对话里，前几轮的 KV Cache 能被后面的轮次继续使用

2) 空间局部性：同一个 batch 中，多个请求的相同前缀可以共用一份 KV Cache

3) 批次复杂度：启用连续批处理（Continuous Batching）后，各请求长度不一、到达时刻也不同，KV Cache 的分配与释放必须动态完成

### 矛盾三：吞吐量 vs 精度

| 指标 | 含义 | KV Cache 的影响 |
| --- | --- | --- |
| TTFT (Time To First Token) | 首 token 延迟 | Prefill 阶段 KV Cache 分配影响内存分配速度 |
| TPOT (Time Per Output Token) | 每输出 token 延迟 | Decoding 阶段 KV Cache 读取带宽决定生成速度 |
| 尾延迟 (P99) | 最差情况表现 | 缓存缺失或压缩回退导致的性能崩塌 |
| 并发度 | 同时处理请求数 | KV Cache 占用决定了最大并发 batch size |

### 1.6 KV Cache 的统一目标

把所有技术细节先放下，KV Cache 系统最终只想达成一件事：

```
让那些算过且仍有价值的 Key 与 Value，以低于重算的代价被再次调用。这句话贯穿整个系列：无论是 PagedAttention、量化压缩，还是连续批处理、分层卸载，追到底都是在回答同一个问题——怎样更便宜地把算过的 KV 再用一次？
```

## 第2章：KV Cache 的存储结构——从连续张量到 PagedAttention

### 2.1 连续存储的痛点

最早的框架（例如 HuggingFace Transformers）走的是连续张量路线：按 [batch_size, max_seq_len, num_layers, 2, num_kv_heads, head_dim] 的形状，为每个请求预先划出一整块足够大的连续内存。这种做法留下三个硬伤：

1) 内存浪费：max_seq_len 设成 8192，实际请求却只有 512 个 token，剩下 7680 个位置全部空置。

2) 内存碎片：连续批处理（Continuous Batching）下，新请求进来必须找到一块足够大的连续内存；一旦内存被大小不一的区域切碎，即便空闲总量够用，也可能凑不出一段连续空间而分配失败。

3) 共享困难：同一 batch 里各请求的公共前缀没法共用，每个请求都得单独存一份完整的 KV Cache。

实测表明：13B 模型、4 路并发、请求长度分布不均时，连续存储的内存利用率只有 35-60%。

### 2.2 PagedAttention 原理

vLLM 给出的 PagedAttention 堪称 KV Cache 存储上的一次重构，它的灵感直接取自操作系统的虚拟内存分页机制：

关键观察：KV Cache 未必要在物理上连成一片。只要注意力计算时能按正确顺序读到 K 和 V，它们散落在任意物理位置都不影响结果。

设计上有三个要点：

1) 其一，把 KV Cache 切成固定大小的 block，每个 block 装固定数量 token（通常 16 个）的 K 与 V。以 7B 模型、head_dim=128、num_kv_heads=32、FP16 为例：

block_size = 16 tokens bytes_per_token = 2 × 32 × 128 × 2 bytes = 16,384 bytes = 16 KB block_total = 16 × 16 KB = 256 KB (含所有 layers)

2) 其二，建立物理内存池（Physical Memory Pool）：所有 block 都从同一个大内存池里划出，以此规避外部碎片。

3) 其三，用 Block Table 做映射：每个请求各持一张 block table，记下逻辑 block 与物理 block 的对应关系。

逻辑视图：[Token0-15] [Token16-31] [Token32-47] ...

↓         ↓         ↓

物理视图：  Block#3     Block#7     Block#1    ...

### 2.3 Block 管理机制

分配：新请求一到，就从 free list 里取 block；空间不够时再动态补上新的 block。

释放：请求一结束，它占用的 block 全部退回 free list，留给后面的请求继续用。

共享（Copy-on-Write）：若两个请求存在公共前缀，它们的 block table 可以指向同一个物理 block；只有当其中一方要改动该 block 内的 token 时，才真正复制一份。

两种方案的利用率对比如下：

| 存储方式 | 内存利用率 | 支持动态长度 | 支持共享前缀 | 支持连续批处理 |
| --- | --- | --- | --- | --- |
| 连续张量 | 35-60% | ❌ 预分配 | ❌ | ❌ |
| PagedAttention | 85-95% | ✅ 动态 | ✅ COW | ✅ |

### 2.4 代码级理解

下面以 vLLM 里 PagedAttention 的核心逻辑为例：

```
# 简化的 block table 示意
classBlockTable:
    def __init__(self, block_size: int):
self.block_size = block_size
self.block_ids:List[int]=[]  # 逻辑 block 到物理 block 的映射

    def allocate(self, num_tokens: int, https://zhida.zhihu.com/search?content_id=277970248&content_type=Article&match_order=1&q=allocator&zhida_source=entity:BlockAllocator):
        num_blocks =(num_tokens +self.block_size -1)// self.block_size
for_inrange(num_blocks):
self.block_ids.append(allocator.allocate())

    def get_physical_https://zhida.zhihu.com/search?content_id=277970248&content_type=Article&match_order=1&q=offset&zhida_source=entity(self, token_idx: int)->Tuple[int, int]:
        block_idx = token_idx // self.block_size
        offset = token_idx %self.block_size
returnself.block_ids[block_idx], offset
到了 CUDA kernel 这一层，映射过程被并行处理，省掉了 CPU 侧的额外开销：
// CUDA kernel 中的简化逻辑
__device__ void get_kv_cache_addr(
    int token_idx,
    int* block_table,
    int block_size,
    int64_t* block_ptrs,
    void** out_k_addr,
    void** out_v_addr
){
    int block_idx = token_idx / block_size;
    int offset = token_idx % block_size;
    int physical_block = block_table[block_idx];
    int64_t base = block_ptrs[physical_block];
*out_k_addr =(void*)(base + offset * head_dim *sizeof(half));
}
```

### 2.5 PagedAttention 的局限

PagedAttention 当然也不是万能的：

1) Block 大小的取舍：设得太小，block table 自身的开销上升；设得太大，block 内部又浪费。vLLM 取 16 tokens，是实践出来的经验值。

2) 内存池的管理成本：block 的分配与释放都要在 CPU 侧同步，并发极高时容易变成瓶颈。

3) 外部碎片：GPU 内存池一旦耗尽就得往 CPU 或磁盘卸载，此时 block 物理位置的迁移还需要额外打理。

## 第3章：现代 LLM 工作负载——长上下文、多轮对话与连续批处理

### 3.1 长上下文的内存冲击

2024 到 2025 年，主流模型的上下文窗口从 4K 一路推到 128K，甚至触及 1M，KV Cache 承受的压力前所未有。

占用空间与序列长度成正比：

KV_Cache_Memory ∝ seq_len

以 Llama-3-70B（GQA，num_kv_heads=8）、FP16 为例：

| 上下文长度 | 单请求 KV Cache | 80GB A100 可容纳请求数 |
| --- | --- | --- |
| 4K | 2.0 GB | ~32 |
| 32K | 16 GB | ~4 |
| 128K | 64 GB | ~1 |
| 1M | 512 GB | ~0 (需要多卡) |

值得注意的是：一个 128K 上下文的请求就能吃满整张 A100 的 80GB。换句话说，长上下文场景里卡住并发的是内存，而非算力。

### 3.2 多轮对话的 KV Cache 生命周期

对话系统里，用户往往连着问好几轮：

轮次 1: User Query -> Assistant Response  [KV Cache 生成并保留]

轮次 2: User Query -> Assistant Response  [新 KV Cache 追加，旧 KV Cache 复用]

轮次 3: User Query -> Assistant Response  [同上]

这就是前缀缓存（Prefix Caching）：只要第 2 轮的 Query 与第 1 轮前缀一致（或系统提示相同），第 1 轮的 KV Cache 就能直接拿来用，无需重算。

实测结果：在代码编程、文档问答等场景里，vLLM 的 Prefix Caching 能把 TTFT 压低 70-90%。

### 3.3 连续批处理（Continuous Batching / Inflight Batching）

传统批处理（Static Batching）的毛病在于：同一个 batch 里的请求必须一起结束。假设一个请求只有 10 个 token，另一个长达 1000 个 token，短的那个即便算完，也得占着 GPU 资源陪长的那个一起等。

连续批处理给出的对策是：

1) 新请求可以随时插入 batch，算完的请求也可以随时撤出

2) 每个请求的 KV Cache 各自独立管理，靠 PagedAttention 的 block 机制按需分配

3) 在同一次 forward pass 里，只处理各请求当下真正要算的那部分 token

两种策略的效果对照：

| 批处理策略 | 并发度提升 | 请求尾延迟 (P99) | GPU 利用率 |
| --- | --- | --- | --- |
| Static Batching | 1× (baseline) | 高（长请求拖住短请求） | 30-50% |
| Continuous Batching | 5-10× | 低（动态调度） | 70-90% |

### 3.4 前缀缓存的工程实践

从 v0.4 起，vLLM 内置了自动前缀缓存：

```
classPrefixCache:
def__init__(self):
        self.cache ={}# prompt_hash -> block_ids

defmatch(self, prompt_tokens):
for length inrange(len(prompt_tokens),0,-1):
            prefix_hash =hash(tuple(prompt_tokens[:length]))
if prefix_hash in self.cache:
return length, self.cache[prefix_hash]
return0,[]

definsert(self, prompt_tokens, block_ids):
        prefix_hash =hash(tuple(prompt_tokens))
        self.cache[prefix_hash]= block_ids
```

落地时的几个优化技巧：

● 系统提示词（System Prompt）在同一应用里反复出现，收益最大

● 文档 RAG 场景下，同一段文档片段的 KV Cache 能跨请求复用

● 代码助手里，文件上下文的 KV Cache 可以跨多轮对话长期保留

## 第4章：KV Cache 压缩与量化——从稀疏化到低比特存储

### 4.1 为什么 KV Cache 需要量化

回到第 1 章那组数字：Llama-3-70B 处理一个 128K 上下文的请求，KV Cache 就要 64 GB。假如能把每个 KV 元素从 FP16 的 2 bytes 压到 1 byte（INT8）乃至 0.5 byte（INT4），同一块 GPU 能扛的请求数就变成原来的 2-4 倍。

量化的目的很明确：在精度损失可接受的前提下，把 KV Cache 的内存占用降下来。

量化与压缩是两条不同的路：

● 量化（Quantization）：减少表示单个值所用的位数（FP16 → INT8 → INT4）

● 压缩（Compression）：直接丢掉不重要的 KV 对（即稀疏化），或者改用更省空间的编码方式

### 4.2 量化方案对比

| 方案 | 每元素位数 | 内存节省 | 精度损失 (Perplexity Δ) | 计算开销 | 生产可用性 |
| --- | --- | --- | --- | --- | --- |
| FP16 (baseline) | 16 | 1× | 0 | 无 | ✅ |
| FP8 (E4M3) | 8 | 2× | +0.5-2% | 低 (Tensor Core) | ✅ H100 |
| INT8 (线性) | 8 | 2× | +1-3% | 低 | ✅ |
| INT4 (GPTQ/AWQ) | 4 | 4× | +3-8% | 中 | ⚠️ 需校准 |
| 二进制量化 | 1 | 16× | +10-30% | 高 | ❌ 研究阶段 |

实测对比：以 Llama-2-7B 在 Wikitext-2 上评测：

```
FP16 baseline:  perplexity = 5.12
FP8  per-tensor: perplexity = 5.18  (Δ +1.2%)
INT8 per-token:  perplexity = 5.28  (Δ +3.1%)
INT4 GPTQ:       perplexity = 5.89  (Δ +15.0%)
```

结论很清楚：眼下的生产环境里，FP8 是性价比最高的那个点——显存省一半，精度只掉 1-2%，而且 H100 的 Tensor Core 原生支持 FP8 运算。

### 4.3 稀疏化算法

稀疏化基于一个观察：不同 token 的 KV 并不等价，有些 token 注意力分数极低，把它们对应的 KV 拿掉，输出质量几乎看不出变化。

H2O（Heavy Hitter Oracle）方案：

● 观察：自注意力里，绝大部分权重集中在少数 token 身上

● 策略：只留下“重要命中者”（Heavy Hitters）的 KV，其余一律清掉

● 效果：只留 20-30% 的 KV，性能仍能守住原水平的 95% 以上

SnapKV 的做法：

● 改进点：把判断提前到 prefill 阶段，先确定哪些 token 重要

● 做法：观察最早生成的那几个 token 的注意力分布，据此反推先前哪些 token 的 KV 不能丢

● 效果：判断比 H2O 更准，同等性能下能压得更狠

PyramidKV 的思路：

● 观察：层数越深，对长上下文的依赖反而越弱

● 策略：浅层多留、深层少留，整体呈“金字塔”形

● 效果：128K 上下文下，KV 总量可压到原来的 30-40%

### 4.4 FP8 KV Cache 的工程实践

NVIDIA H100 原生支持 FP8 运算，这也是眼下最落地的量化方案：

```
import torch

# FP8 KV Cache 的简化示意
def https://zhida.zhihu.com/search?content_id=278007953&content_type=Article&match_order=1&q=quant&zhida_source=entityize_to_fp8(x: torch.Tensor)-> https://zhida.zhihu.com/search?content_id=278007953&content_type=Article&match_order=2&q=torch.Tensor&zhida_source=entity:
"""将 FP16/FP32 张量量化为 FP8 (E4M3)
    x: [..., hidden_dim]
    """
# 计算线性缩放因子
    scale = x.abs().max()/448.0# FP8 E4M3 最大值
    x_quant =(x / scale).to(torch.float8_e4m3fn)
return x_quant, scale

defdequantize_from_fp8(x_quant: torch.Tensor, scale:float)-> torch.Tensor:
return x_quant.to(torch.float16)* scale

# 实际 KV Cache 分配
k_fp16 = https://zhida.zhihu.com/search?content_id=278007953&content_type=Article&match_order=1&q=torch.randn&zhida_source=entity(batch, seq_len, https://zhida.zhihu.com/search?content_id=278007953&content_type=Article&match_order=1&q=num_kv_heads&zhida_source=entity, head_dim, dtype=torch.float16, device="cuda")
k_fp8, k_scale = quantize_to_fp8(k_fp16)
# k_fp8 内存占用减半
 
```

生产环境的开启方式：

● vLLM：启动时加 --kv-cache-dtype fp8

● TensorRT-LLM：build 阶段指定 kv_cache_type=fp8

● SGLang：自动探测 GPU 能力，识别到 H100 就默认启用 FP8

## 第5章：三大推理引擎的 KV Cache 实现——vLLM、SGLang、TensorRT-LLM

### 5.1 vLLM: PagedAttention + Prefix Caching + Chunked Prefill

作为当下最流行的开源推理引擎，vLLM 的 KV Cache 设计由三个核心特性撑起：

它由这几个核心部件串联而成：

Scheduler -> BlockManager -> CacheEngine -> Attention Backend

↓            ↓              ↓               ↓

请求调度    block 分配/释放   KV 张量管理    FlashAttention/XFormers

关键参数这样设：

```
# vLLM 启动时的 KV Cache 相关参数
llm = LLM(
    model="meta-llama/Llama-2-7b",
    tensor_parallel_size=2,
    gpu_memory_utilization=0.9,
    max_model_len=8192,
    max_num_batched_tokens=4096,
    max_num_seqs=256,
# KV Cache 量化
    kv_cache_dtype="fp8",# 或 "auto", "fp8_e4m3"
# 前缀缓存
    enable_prefix_caching=True,
)
 
```

性能上的表现：

● 内存利用率 85-95%，这要归功于 PagedAttention

● 前缀缓存命中时，TTFT 下降 70-90%

● batch size 与序列长度都支持动态变化

### 5.2 SGLang: RadixAttention + 树形前缀复用

SGLang 的独到之处是 RadixAttention，它把 KV Cache 的前缀复用从“线性匹配”抬升到“树形复用”。

树形复用是这样运作的：

多轮对话或分支式场景（比如 agent 的多步推理）中，若干分支会共用同一段前缀：

系统提示词 [Token0-50]

├→ 分支 A: 用户询问 A [Token51-80] → 回复 A

└→ 分支 B: 用户询问 B [Token51-90] → 回复 B

SGLang 用 Radix Tree 维护这层分支关系：公共前缀只存一份，各分支仅保留自己多出来的部分。

由此带来的性能表现：

● 树形复用率比线性前缀缓存高出 20-40%

● agent、多轮对话、结构化输出这类分支场景尤其合适

● 原生支持 speculative decoding 集成

### 5.3 TensorRT-LLM: 静态编译 + PagedKVCache

TensorRT-LLM 走静态编译路线，大部分运行时参数在 build 阶段就已定死：

build 时的 KV Cache 配置长这样：

```
from tensorrt_llm import Builder

builder = Builder()
# 静态配置 KV Cache
config ={
"max_batch_size":64,
"max_input_len":2048,
"max_output_len":512,
"max_beam_width":1,
"kv_cache_type":"fp8",# 或 "fp16"
"paged_kv_cache":True,
"tokens_per_block":16,
}
 
```

这套做法的特点：

● 静态编译换来极高的运行时性能，代价是灵活性下降

● PagedKVCache 能处理动态长度，但天花板由 build 时的 max 参数锁死

● 它与 NVIDIA 硬件做了深度适配，同等配置下一般比 vLLM 快 10-30%

### 5.4 引擎对比表

| 维度 | vLLM | SGLang | TensorRT-LLM |
| --- | --- | --- | --- |
| 开源 | ✅ Apache 2.0 | ✅ Apache 2.0 | ✅ Apache 2.0 |
| KV Cache 策略 | PagedAttention | RadixAttention | PagedKVCache |
| 前缀复用 | 线性缓存 | 树形复用 | 线性缓存 |
| 量化支持 | FP8/INT8 | FP8 | FP8/INT8 |
| 灵活性 | 高（动态配置） | 高 | 低（静态编译） |
| 单卡性能 | 优秀 | 优秀 | 最优（静态编译） |
| 适用场景 | 通用服务 | Agent/分支场景 | 生产部署 |

怎么选，可以按场景来：

● 快速原型或研发阶段：vLLM，配置简单、文档齐全

● Agent、多轮对话、分支场景：SGLang，树形复用效率更高

● 生产环境追最大吞吐：TensorRT-LLM，静态编译性能最强

## 第6章：分层存储与 Offloading——GPU HBM → CPU DRAM → SSD

### 6.1 三级存储架构

KV Cache 一旦超出 GPU HBM 的容量，就只能向下卸载（offload）到更慢的存储层。现代数据中心的存储层级大致是这样：

| 存储层次 | 容量 | 带宽 | 延迟 | 成本/单位 |
| --- | --- | --- | --- | --- |
| GPU HBM | 80-192 GB | 1-3 TB/s | 1-2 μs | 高 |
| CPU DRAM | 512 GB-2 TB | 100-400 GB/s | 100 ns | 中 |
| NVMe SSD | 1-10 TB | 3-7 GB/s | 10-100 μs | 低 |

这里有个关键点：GPU HBM 到 CPU DRAM 之间带宽差约 10 倍，而 CPU DRAM 到 SSD 之间差 50-100 倍。因此卸载策略必须做得足够细，不能粗暴地“把放不下的都丢给 CPU”。

### 6.2 驱逐策略

策略一：按时间做 LRU

最直白的做法：把最久没人碰的 KV 赶到下一层。

● 好处：实现起来毫不费力

● 短板：没有利用 LLM 自身的访问规律，效率偏低

策略二：H2O 式驱逐

只留 Heavy Hitters，剩下的要么赶走，要么压一压再存。

● 好处：性能不塌的前提下，KV 数量大幅缩水

● 短板：得先算注意力权重，计算开销跟着上涨

策略三：StreamingLLM 的做法

观察：自注意力里，最开头几个 token（比如系统提示词）与最新几个 token 拿到的权重最高，中间那一段则明显偏低。

● 做法：只留开头 token 与最近 N 个 token 的 KV，中间段直接扔掉

● 效果：理论上上下文可以无限长，内存占用恒定

● 局限：中间信息被丢掉，需要通读全文的任务不适合

策略四：LMCache 与 InfiniGen

把 KV Cache 挪到 SSD 上，再用预取把延迟藏起来。

● 核心思路：借请求的局部性，提前把马上要用的 KV 从 SSD 拉回 GPU

● 难点：SSD 延迟本就高，预取判断必须准到几乎不出错

### 6.3 CPU Offload 的工程实践

```
# 简化的 CPU Offload 示意
classCPUOffloadManager:
def__init__(self, gpu_cache, cpu_cache):
        self.gpu_cache = gpu_cache  # GPU 上的 KV Cache
        self.cpu_cache = cpu_cache  # CPU 上的 KV Cache
        self.access_count ={}# 记录每个 block 的访问次数

defaccess(self, block_id):
if block_id in self.gpu_cache:
            self.access_count[block_id]+=1
return self.gpu_cache[block_id]
elif block_id in self.cpu_cache:
# 从 CPU 拆移到 GPU
            data = self.cpu_cache[block_id]
            self.gpu_cache[block_id]= data.cuda()
return self.gpu_cache[block_id]
else:
raise CacheMiss(block_id)

defevict_to_cpu(self, block_ids):
for bid in block_ids:
if bid in self.gpu_cache:
                self.cpu_cache[bid]= self.gpu_cache[bid].cpu()
del self.gpu_cache[bid]
 
```

真实环境下的开销：

● GPU → CPU：约 2-5 GB/s，受 PCIe x16 带宽限制

● CPU → GPU：约 10-15 GB/s，一般比反方向更快

● 整个 block 迁移一次的延迟在 1-5 ms 左右

### 6.4 带宽瓶颈分析

设想这样一个场景：70B 模型、128K 上下文、batch_size=4：

KV Cache 总量 = 4 × 128K × 64 GB / 128K = 256 GB (超过单卡)

若换成 4 卡 A100 集群：

| 方案 | GPU 内 KV | CPU 内 KV | SSD 内 KV | 并发度 | TPOT |
| --- | --- | --- | --- | --- | --- |
| 全 GPU | 256 GB | 0 | 0 | 4 | 50 ms |
| GPU+CPU | 320 GB | 剩余 | 0 | 8 | 80 ms |
| 全 CPU | 0 | 256 GB | 0 | 16 | 500 ms |
| GPU+SSD | 320 GB | 0 | 剩余 | 32 | 200 ms |

结论落在这里：带宽才是分层存储最终的天花板。任何卸载策略都得想办法把延迟藏住——在数据被需要之前，就把它搬到更快的层。

## 第8章：KV Cache 的未来——前缀复用、Speculative Decoding 与异构存储

### 8.1 树形前缀复用的极限

SGLang 的 RadixAttention 已经证明了树形复用的价值，不过这只是起点。往前走还有几条路：

一是跨会话复用：

● 现在的前缀缓存基本只在一次会话内部生效

● 将来有望跨会话、甚至跨用户地复用同一份 KV Cache

● 难点：隐私与安全上的约束

二是语义级复用：

● 不再停在字节级的前缀比对，而是按语义判断相似

● 比如两个说法不同、意思相近的提问，可以共用同一套 KV Cache

● 这需要嵌入空间索引或向量数据库来支撑

### 8.2 Speculative Decoding 与 KV Cache

Speculative Decoding 让小的 draft model 先快速抛出候选 token，再由大的 target model 逐个校验、只留下正确的那些。

它对 KV Cache 的影响体现在：

● draft model 与 target model 各管一份独立的 KV Cache

● 候选 token 被接受时，target 的 KV Cache 可直接沿用 draft 算出的结果

● 候选被否掉时，target 的 KV Cache 必须回滚

```
# Speculative Decoding 中的 KV Cache 管理示意
classSpeculativeKVManager:
def__init__(self, target_kv, draft_kv):
        self.target_kv = target_kv
        self.draft_kv = draft_kv
        self.snapshot =None

defdraft_forward(self, input_ids):
# draft model 生成候选 token
return self.draft_kv.forward(input_ids)

deftarget_verify(self, draft_tokens):
# 保存 target KV 快照，以便回滚
        self.snapshot = self.target_kv.snapshot()
        accepted =[]
for token in draft_tokens:
            logits = self.target_kv.forward([token])
if verify(token, logits):
                accepted.append(token)
else:
# 回滚到快照
                self.target_kv.restore(self.snapshot)
                accepted.append(resample(logits))
break
return accepted
```

收益方面：Speculative Decoding 能把生成速度提到 2-3 倍，代价是 KV Cache 的管理复杂度同步上升。

### 8.3 CXL 与近内存计算

CXL（Compute Express Link）是一项较新的内存扩展协议，它让 GPU 能绕过 CPU 直接读写远端内存。

这对 KV Cache 意味着：

● GPU 能直接访问挂在 CXL 上的内存池，延迟约 200-300 ns

● 相比 PCIe 远端访问的 1-2 μs，快了 5-10 倍

● 大量 KV Cache 可以安置在 CXL 内存里，GPU 用到时再取

| 访问方式 | 延迟 | 带宽 | 适合 KV Cache 场景 |
| --- | --- | --- | --- |
| GPU HBM 本地 | 1 μs | 1-3 TB/s | 热数据 |
| CXL 远端 | 200-300 ns | 100-200 GB/s | 温数据 |
| PCIe + CPU DRAM | 1-2 μs | 20-30 GB/s | 冷数据 |
| NVMe SSD | 10-100 μs | 3-7 GB/s | 存档数据 |

### 8.4 未来展望

方向一：把 KV Cache 做成服务（KCaaS）

● KV Cache 以独立服务的形式对外提供

● 应用通过 API 就能存取、复用 KV Cache

● 形态上类似今天的模型服务，只是粒度细到 token

方向二：让预取变聪明

● 借模型输出去推测下一个 token 会是什么

● 再依此预判，把可能用到的 KV 提前从慢存储挪到快存储

● 思路与 CPU 缓存的预取一脉相承

方向三：落盘级的 KV 数据库

● 把 KV Cache 持久化进高性能数据库（如 RocksDB 或专门的 KV 存储）

● 会话之间、机器之间都能复用

● 并且支持版本管理与回滚

## 总结

KV Cache 最初只是一个“别重复算”的小缓存，如今已长成一条牵动模型架构、推理引擎、系统调度与硬件拓扑的系统级约束。本系列沿着原理、存储、工作负载、压缩、引擎、分层存储、分布式、未来展望八个维度，把 KV Cache 的技术版图完整拆了一遍。

把关键结论再收一遍：

1) 内存占用公式：batch × seq_len × layers × 2 × hidden_size × sizeof(dtype)

2) PagedAttention 把利用率从 35-60% 拉到 85-95%

3) 长上下文把内存压力推到 GB 级，瓶颈随之转移到这里

4) 生产环境里，FP8 量化是最划算的折中

5) 三大引擎各有所长：vLLM 灵活、SGLang 擅分支、TRT-LLM 性能最强

6) 分层存储的要点在于藏住延迟

7) TP/PP/EP 下的 KV 分片各有取舍

8) 往后：语义复用、CXL、Speculative Decoding、KCaaS

最后说一句：无论 KV Cache 的技术怎么迭代，目标始终只有一个——让那些算过且仍有价值的 Key 与 Value，以低于重算的代价被再用一次。
