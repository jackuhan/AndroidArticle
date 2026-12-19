原文地址：http://mp.weixin.qq.com/s?__biz=MzA5MDY0MDAxMg==&mid=2452660801&idx=1&sn=a4b3529f07cb6df925b3379bfabdee8b&chksm=87cc99a2b0bb10b49225a8f6860fdf63a3085f67dedcf67abfaf1ef91ab5b7001a5629ee82f3

# 大模型加速优化30：vLLM vs SGLang vs TensorRT-LLM 横评

公众号：AI修炼技术派 | 作者：程序员Owen | 发布时间：2026-11-16 11:50

![封面图](大模型加速优化30：vLLM_vs_SGLang_vs_TensorRT-LLM_横评_img_02.jpg)


![](大模型加速优化30：vLLM_vs_SGLang_vs_TensorRT-LLM_横评_img_01.png)

> **副标题：** 进入 2026 年，LLM 推理引擎的版图已经明朗——生产部署上 vLLM 是事实标准，Agent 与结构化输出场景由 SGLang 领跑，而 NVIDIA 硬件上的性能上限属于 TensorRT-LLM。本文围绕架构哲学、调度策略、KV Cache 管理、编译优化直至实测性能，对三强做一次全面对比。

## 一、引子：三个引擎，三套哲学

先把结论摆出来，再展开细节。2026 年的推理引擎版图里，三者的定位早已各走各路：

|  | vLLM | SGLang | TensorRT-LLM |
| --- | --- | --- | --- |
| 出身 | UC Berkeley (2023) | Stanford (2024) | NVIDIA (2023) |
| 核心理念 | 调度引擎 | 语言+调度引擎 | 编译引擎 |
| 优化重心 | KV Cache 管理 + 调度 | KV Cache 管理 + 结构化输出 | GPU Kernel 编译 + 融合 |
| 模型兼容 | 最广（HuggingFace 90%+） | 很广（vLLM 基础上扩展） | 有限（主流架构 + 手动适配） |
| 部署复杂度 | 低 | 中 | 高 |
| 性能上限 | 高 | 很高 | 最高 |

> 注意：倘若你还没读过本系列的 第 17 篇，不妨先回头看——那一篇把 PagedAttention、Continuous Batching 和 RadixAttention 的底层原理拆得很细。本篇作为它的续篇：**在吃透原理之后，看三个引擎怎样把这些技术落到工程里，以及实战中该如何取舍**。

## 二、架构哲学：三条完全不同的路线

三者之间的差距，根子在于各自对"推理引擎究竟该做什么"给出了截然不同的定义。

### 2.1 vLLM：调度优先的通用引擎

vLLM 把自己定位成 **“GPU 上的操作系统调度器”**——主要活儿是管好显存、排好批次、把请求调度妥当。它并不死磕极致性能，看重的是：

- **即装即用**：从 HuggingFace 下载的模型，90% 以上装好即可运行
- **生态适配性**：OpenAI API 格式、LoRA 热切换、多模型并行
- **硬件覆盖面广**：NVIDIA、AMD、Intel、AWS Trainium、Google TPU 都支持

vLLM 的架构取舍是"把调度做到极致，计算交给别人的 kernel"——它拿 PagedAttention + Continuous Batching 把 GPU 利用率拉到最高，但 attention 计算本身用的仍是 FlashAttention 或别人的 kernel。这层"调度和计算分离"的设计让它适配性极强，反过来也意味着在特定硬件上跑不出 NVIDIA 原生的极致性能。

### 2.2 SGLang：语言是一等公民

SGLang 的出发点是：**“推理引擎不该只负责调度张量，还得读懂程序想做什么。”**

SGLang 备了一套前端 DSL（领域特定语言），你可以借它以声明式写法描述 “我要先做 prompt A、然后调 tool B、再用结果约束生成格式 C”。引擎拿到这个"程序"以后，可以：

1. 判断哪一段前缀可以拿来缓存
2. 把结构化约束解码自动插进去
3. 跨请求地把调度顺序做优化

这一设计决策带来的结果是：SGLang 在三个引擎里**最"重"**——调度之外，语言解析、约束执行和推理优化也都要管。可也正是这份"重"，让它在 Agent、多轮对话、RAG 场景下能比 vLLM 快 3-5 倍。

调度层上 SGLang 沿用了 vLLM 的大部分设计（PagedAttention、Continuous Batching），KV Cache 管理却换成了 **RadixAttention**（第 17 篇详述），因而在多轮对话/Agent 场景具备质的优势。

### 2.3 TensorRT-LLM：编译器路线，把 GPU 榨干

TensorRT-LLM（简称 TRT-LLM）的定位截然不同——**它本质是一套编译器**。把模型定义和配置丢进去，它会花 15-30 分钟编译出高度优化的 GPU 可执行程序，再拿去上线运行。

走编译路线带来的好处：

- **算子归并**：把多个小 kernel 并成一个大 kernel，压低 kernel launch 开销
- **内存编排**：每层的显存分配提前算好，运行时不再做动态分配
- **原生量化**：FP8/INT4 直接在 Tensor Core 上算，无需反量化
- **自动寻优**：针对当前硬件做 auto-tuning，挑出最快的 kernel 实现

要付的代价则是：

- 换模型、换 GPU、改精度——统统得重新编译
- 调试不容易（编译产物不是人能读懂的代码）
- 仅支持 NVIDIA GPU

### 三者路线对比

```
vLLM:      调度层（极致优化）← 计算层（借别人的 kernel） SGLang:    语言层（前端 DSL）→ 调度层（RadixAttention）→ 计算层 TRT-LLM:   编译层（全链路融合）→ 运行时几乎无调度开销
```

## 三、调度与批处理：Continuous Batching 的三副面孔

第 17 篇讲过 Continuous Batching 的核心思路——每生成一步 token 就重新组批，把长 prompt 切碎混排。但落到"具体怎么排"上，三个引擎的差别并不小。

### 3.1 vLLM：最成熟的调度器

vLLM 调度器分三层：

```
等待队列 ─→ 调度策略 ─→ 当前运行集 ─→ 模型前向                 │                 └→ 抢占策略（recompute / swap）
```

**调度策略的几个要点**：

1. **Decode 先行**：正在生成 token 的请求一律优先调度
2. **Chunked Prefill 补位**：拿剩余的 token 预算去调度 prefill chunk
3. **配额限制**：`max_num_seqs`（最大并发请求数）与 `max_num_batched_tokens`（每步最大 token 数）两道限制

**抢占机制**（显存吃紧时）：

- 默认 **recompute**：丢掉 KV Cache，之后再重新 prefill
- 可选 **swap**：把 KV Cache 换出到 CPU 内存

vLLM 的调度器经过两年生产检验，各类极端场景下都表现出不错的鲁棒性。

### 3.2 SGLang：更激进的调度

在调度层上，SGLang 做了几处关键改进：

**更细的调度粒度**：

- vLLM 按请求为单位调度，SGLang 则按 **token 为粒度**调度
- 配合 RadixAttention 的 page_size=1，SGLang 能把调度优先级精细到每个 token

**Prefill 与 Decode 拆分（Disaggregated Prefill）**：

- 解耦之后，prefill 节点专做 compute-heavy 的前向，decode 节点负责 memory-bound 的自回归
- 各个节点可以采用不同的 batch 策略与硬件配置

**前瞻式调度（Lookahead Scheduling）**：

- SGLang 调度当前步时，会**提前读取下一步**的请求队列
- 一旦发现后续请求与当前请求共享前缀，就能提前把它们合并调度

### 3.3 TensorRT-LLM：最底层的调度

TRT-LLM 的调度称作 **In-Flight Batching（IFB）**——与 Continuous Batching 本质一样，只是实现得更靠底层。

**关键差异 1：调度下沉到内核** vLLM 与 SGLang 的调度器放在 Python 层，TRT-LLM 的则放在 C++ runtime 层，深深嵌进 CUDA stream 管理里。这样一来，调度决策便能和 kernel 执行 pipeline 贴在一起。

**关键差异 2：两项关键参数**

- `max_batch_size`：可容纳的最大并发请求数
- `max_num_tokens`：单步允许的最大 token 数

TRT-LLM 的资源预算就由这两个参数定下来。配大了浪费显存，配小了又压住吞吐。生产调优的主要工作，便是对这两者做 grid search。

**关键差异 3：三类调度策略**

| 策略 | 行为 | 适用场景 |
| --- | --- | --- |
| GUARANTEED_NO_EVICT（默认） | 请求一旦开始，绝不驱逐 | 延迟敏感，在线服务 |
| MAX_UTILIZATION | 尽可能多的请求，可能驱赶 | 吞吐优先，批处理 |
| STATIC_BATCH | 传统静态批处理 | 不推荐生产使用 |

双参数调优的实测结果（Llama 3.3 70B，4×H100）：

```
max_batch_size 64   → 1944 tok/s (baseline) max_batch_size 512  → 2467 tok/s (+27%) + max_num_tokens 2048 → 2474 tok/s + 组合调优           → 3074 tok/s（+58% 总提升）
```

**三引擎调度对照一览：**

| 特性 | vLLM | SGLang | TensorRT-LLM |
| --- | --- | --- | --- |
| 调度实现层 | Python | Python | C++ Runtime |
| 调度粒度 | 请求级 | Token 级 | 请求级 + kernel 级 |
| Prefill/Decode 分离 | ❌（计划中） | ✅ 原生支持 | ✅（Disagg 模式） |
| 长 prompt 切分 | Chunked Prefill | Chunked Prefill | Chunked Context |
| 抢占策略 | Recompute / Swap | Recompute | Evict / Guarantee |
| 调优复杂度 | 低 | 中 | 高（需 grid search） |

## 四、KV Cache 管理：从原理到实践

第 17 篇已经把 PagedAttention 和 RadixAttention 的原理讲透。这里只聚焦三引擎在工程实现层面的关键差别。

### 4.1 前缀缓存机制的对比

|  | vLLM | SGLang | TensorRT-LLM |
| --- | --- | --- | --- |
| 机制 | 哈希表 Block 级 | Radix Tree Token 级 | Block 级（block_reuse） |
| 匹配精度 | 16-token Block | 逐 token | Block 级 |
| 淘汰策略 | 平坦 LRU | 树感知 LRU（先删叶子） | 优先级驱动 |
| 多轮对话优势 | 1x（baseline） | 3-5x | ~1.2x（有限复用） |

**一组典型 RAG 场景的数据**（100 并发，60% 文档重叠）：

```
无缓存:      225K token/批的 prefill vLLM APC:   125K token/批（优化 -44%） SGLang:      65K token/批（优化 -71%） TRT-LLM:    120K token/批（block_reuse 开启后的近似值）
```

在高并发共享前缀的场景里，SGLang 的 RadixAttention 优势很明显，而且前缀越长，差距拉得越大。

### 4.2 TensorRT-LLM 的 Paged KV Cache

Paged KV Cache 在 TRT-LLM 里同样支持，有两个重要参数：

```
{ "kv_cache_config" : { "free_gpu_memory_fraction" : 0.85 , "enable_block_reuse" : true } }
```

把 `enable_block_reuse` 打开后，TRT-LLM 会把共享前缀的 Block 缓存起来。只是与 SGLang 的 Radix Tree 不一样，TRT-LLM 的复用停留在 Block 级，只能在 16-token 边界上匹配，精细度比不上 SGLang。

## 五、编译优化：TensorRT-LLM 的杀手锏

三个引擎之间最大的性能差距，就出在这里。

### 5.1 TensorRT-LLM 的编译流程

用 TRT-LLM 部署一个模型，要走过：

```
模型权重 + 配置     ↓ 图构建（build graph）：将 PyTorch/FasterTransformer 模型转成 TRT-LLM 内部 IR     ↓ 图优化（graph optimization）：算子融合、死代码消除、常量折叠     ↓ 自动调优（auto-tuning）：对每个 fused kernel 搜索最优配置（block size, grid size...）     ↓ 内存规划（memory planning）：提前分配所有 tensor 的物理地址     ↓ 序列化（serialization）：生成 .engine 文件，部署时加载
```

编译一完成，推理时的调度开销基本就归零了——所有资源分配早在编译期便已定好。

**典型编译耗时**：

| 模型 | GPU | 编译时间 |
| --- | --- | --- |
| Llama 2 7B | H100 | 5-10 min |
| Llama 3 70B | H100 | 15-25 min |
| Mixtral 8x7B | H100 | 20-35 min |

### 5.2 vLLM 和 SGLang 的编译策略

vLLM 和 SGLang 都不做 AOT（ahead-of-time）编译，而是选了折中方案：

**CUDA Graph 的捕获**：

- 推理启动之前，先对固定 batch size 的模型前向做一次 CUDA Graph capture
- 把多次 kernel launch 打成一个 graph，压低 CPU→GPU 通信开销
- 麻烦在于：只在**固定 batch size** 下才有效，batch 一变就得重新 capture

```
无 CUDA Graph:    每次迭代 N 次 kernel launch（每个算子一次） 有 CUDA Graph:    每次迭代 1 次 graph launch，graph 内部包含所有 kernel
```

**FlashAttention / PagedAttention kernel**：

- 这些 kernel 本身就是手工打磨的高优化实现
- 但各个 kernel 之间依旧彼此独立——没有 TRT-LLM 那种跨算子融合

**vLLM/SGLang 的 CUDA Graph 做法**：

- 预先备好一批 batch size（如 1, 2, 4, 8, 16, 32…）
- 每次推理前挑一个最接近的、已经捕获过的 graph
- 多出来的 token 用 padding 补上

SGLang 0.6+ 把 FlashInfer 引入为 unified kernel backend，使 attention 的 kernel 融合度更进一步。

### 5.3 这个差距实际有多大？

一次典型的 decode 迭代：

```
vLLM/SGLang:   Layer 0:  launch RMSNorm → launch Attention → launch Add → launch FFN → ...   Layer 1:  launch RMSNorm → launch Attention → launch Add → launch FFN → ...   ... 32-80 层   → 每次迭代约 100-200 次 kernel launch  TensorRT-LLM (编译后):   每次迭代 → 1-2 次 fused kernel launch（合并了相邻的小算子）   → CPU 调度开销接近于零
```

batch size 较小（1-16）时，kernel launch 开销占比可观，TRT-LLM 的融合优势也最突出。等 batch 一大，计算本身成了瓶颈，融合带来的收益就相对变薄了。

## 六、量化：FP8/INT4 的原生计算 vs 后量化

这个差异点常常被人低估。

### 6.1 TensorRT-LLM：量化就是计算精度

TRT-LLM 编译时，会针对量化精度**专门生成**对应的计算 kernel：

```
FP16 engine:   用 FP16 Tensor Core 计算 FP8 engine:    用 FP8 Tensor Core 计算（H100 原生支持） INT4 engine:   用 INT4 Tensor Core 计算（Blackwell 原生支持） INT8 engine:   用 INT8 Tensor Core 计算（所有架构都支持）
```

这也就意味着 **TRT-LLM 跑 FP8 时，计算与存储都保持在 FP8，无需反量化**。H100 的 FP8 Tensor Core 算力是 FP16 的 2 倍，换来的是实打实的吞吐翻倍。

### 6.2 vLLM 和 SGLang：量化主要是省显存

vLLM 和 SGLang 的量化实现，主要取自 **AWQ / GPTQ** 这类权重量化方案：

```
存储：   FP16 权重 → INT4 权重（4x 压缩） 计算时： INT4 → 反量化 → FP16 → FP16 matmul
```

显存是省下来了，可计算时要先反量化再算——INT4 的算力优势没能直接变成速度优势（毕竟计算仍在 FP16 上）。省下的是 HBM 带宽（权重少读了 4x），而非计算 FLOPs。

```
vLLM/SGLang 量化流程：   从 HBM 读 INT4 权重 → 反量化为 FP16 → 在 FP16 Tensor Core 上计算  TRT-LLM FP8 流程：   从 HBM 读 FP8 权重 → 直接在 FP8 Tensor Core 上计算   → 省带宽 + 省计算（H100 FP8 TFLOPs = 2× FP16 TFLOPs）
```

### 6.3 实际影响

| 场景 | vLLM AWQ | TRT-LLM FP8 | 差距 |
| --- | --- | --- | --- |
| DeepSeek V4-Flash 284B (4×H100) | 1,850 tok/s | 2,312 tok/s | +25% |
| 显存占用 | 同 | 同（FP8 也是 1 byte/param） | — |
| 精度损失 | 极小（AWQ 校准） | <1% | — |

TRT-LLM 的 FP8 把带宽和算力一块儿省了，AWQ 省的却只有带宽。正因如此，在支持 FP8 的硬件上 TRT-LLM 总是最快。

## 七、性能基准对比：一张表看清差距

### 7.1 小模型单卡测试（H100，Qwen2.5-7B，FP8/BF16）

输入取 512 tokens，输出取 256 tokens：

| 并发 | vLLM | SGLang | TRT-LLM |
| --- | --- | --- | --- |
| 16 | 11,200 tok/s | 12,800 tok/s (+14%) | 14,500 tok/s (+29%) |
| 64 | 18,400 tok/s | 21,600 tok/s (+17%) | 23,800 tok/s (+29%) |
| 128 | 22,100 tok/s | 27,300 tok/s (+23%) | 26,500 tok/s (+20%) |

P99 延迟：

| 并发 | vLLM | SGLang | TRT-LLM |
| --- | --- | --- | --- |
| 16 | 680 ms | 620 ms | 540 ms |
| 64 | 1,240 ms | 980 ms | 860 ms |
| 128 | 2,800 ms | 1,900 ms | 2,100 ms |

**分析：**

- 中低并发（16-64）：TRT-LLM 靠编译优化与 FP8 原生计算拿到稳定的吞吐优势
- 高并发（128）：SGLang 的 RadixAttention 前缀复用效果突出，吞吐反超 TRT-LLM，P99 延迟也最优

### 7.2 大模型多卡测试（DeepSeek V4-Flash 284B MoE，4×H100，FP8）

| 引擎 | 吞吐 (tok/s) | TTFT (ms) | TPOT (ms) | P99 延迟 |
| --- | --- | --- | --- | --- |
| TRT-LLM FP8 | 2,312 | 89 | 18 | 210 ms |
| SGLang FP8 | 2,150 | 92 | 22 | 195 ms |
| vLLM AWQ | 1,850 | 105 | 25 | 240 ms |

到了 MoE 模型上，TRT-LLM 的 FP8 优势一样明显，SGLang 则把尾延迟控得更稳（RadixAttention 减少了调度抖动）。

### 7.3 RTX 4090 单卡测试（Qwen2.5-1.5B）

| 指标 | TRT-LLM | SGLang | vLLM |
| --- | --- | --- | --- |
| TTFT 均值 | 224.0 ms | 179.2 ms | 531.1 ms |
| TTFT 最小值 | 223.5 ms | 38.6 ms（缓存命中） | 506.3 ms |
| TTFT 最大值 | 227.7 ms | 480.6 ms（缓存未命中） | 555.1 ms |
| 抖动范围 | 4 ms | 441 ms | 49 ms |

这组测试把三个引擎的极端差异摆了出来：

- **TRT-LLM**：延迟最低也最稳（抖动仅 4ms），适合延迟敏感场景
- **SGLang**：命中缓存时极快（38.6ms），未命中时波动就大
- **vLLM**：延迟最高，好处是稳定性和兼容性

## 八、部署运维实战

### 8.1 部署复杂度

```
vLLM（最简单）:   pip install vllm   vllm serve meta-llama/Llama-3.1-8B --port 8000   → 5 分钟内启动  SGLang（也简单）:   pip install sglang   python -m sglang.launch_server --model meta-llama/Llama-3.1-8B   → 5 分钟内启动  TRT-LLM（最复杂）:   # 1. 拉 Docker 镜像   docker pull nvidia/cuda:12.8-devel   # 2. 安装 TRT-LLM   pip install tensorrt_llm   # 3. 将 HuggingFace 模型转成 TRT-LLM 格式   python examples/llama/convert_checkpoint.py --model_dir ... --output_dir ...   # 4. 编译 engine   trtllm-build --checkpoint_dir ... --output_dir ... --model_config config.json   # 5. 启动服务   python examples/run.py --engine_dir ...   → 首次部署 30-60 分钟
```

### 8.2 模型变更成本

| 场景 | vLLM | SGLang | TRT-LLM |
| --- | --- | --- | --- |
| 换模型权重 | 重启即换 | 重启即换 | 重新编译（15-30 min） |
| 换精度（FP16→FP8） | 换权重即可 | 换权重即可 | 重新编译 |
| 换 GPU 架构 | 不需要改 | 不需要改 | 重新编译 |
| 加 LoRA adapter | 运行时热切换 ✅ | 运行时热切换 ✅ | 需要重新编译 ❌ |

这正是 TRT-LLM 最疼的地方：**编译之后一切就被定死了**。要部署三套模型，就得编三次；每套模型若还要跑 FP16 和 FP8 两种精度，编译次数再×2。

### 8.3 硬件支持矩阵

| 硬件 | vLLM | SGLang | TRT-LLM |
| --- | --- | --- | --- |
| NVIDIA H100/B200/RTX | ✅ 最佳 | ✅ 最佳 | ✅独占（必须 NVIDIA） |
| AMD MI300X | ✅ 社区支持 | ❌ 有限 | ❌ |
| Intel Gaudi 3 | ✅ 社区支持 | ❌ | ❌ |
| Google TPU | ✅ 实验性 | ❌ | ❌ |
| 华为昇腾 910B | ⚠️ 第三方移植 | ❌ | ❌ |
| Apple Silicon（MPS） | ⚠️ 实验性 | ❌ | ❌ |

硬件兼容性上 vLLM 的优势很明显——由社区推动的 ROCm、Intel XPU、TPU 后端一直在完善。

## 九、选型决策框架

### 9.1 一张速查表

| 你的需求 | 首选 | 备选 | 原因 |
| --- | --- | --- | --- |
| 快速上线、原型验证 | vLLM | SGLang | 部署最简单，兼容性最好 |
| Agent / 多轮对话 | SGLang | vLLM | RadixAttention 多轮 3-5× |
| 结构化输出（JSON） | SGLang | vLLM + Guidance | 原生约束解码 |
| 极致吞吐、8×H200 | TRT-LLM | SGLang | FP8 原生计算 10-30% 领先 |
| 低延迟（对话类） | TRT-LLM | SGLang | 编译融合，无调度抖动 |
| LoRA 多适配器切换 | vLLM | SGLang | 原生支持，运行时热切换 |
| 国产 GPU 部署 | vLLM | — | 唯一有社区移植的引擎 |
| 模型频繁换 / A/B 测试 | vLLM | SGLang | 重启即换，不用等编译 |
| 混合模型服务 | vLLM | SGLang | 多模型并行最成熟 |

### 9.2 务实路径：从 vLLM 起步，用 SGLang 补齐 Agent

多数团队走的演进路线：

```
第一阶段：vLLM   - 快速上线第一版 API   - 用 AWQ/GPTQ 量化降低显存需求   - 确认推理成为瓶颈后进入下一阶段  第二阶段：vLLM + SGLang 混用   - 简单场景（单轮生成、批量推理）继续用 vLLM   - Agent 场景、高并发前缀共享场景切换到 SGLang   - 两个引擎可以跑在同一套 GPU 集群上  第三阶段（可选）：引入 TRT-LLM   - 当性能需求超过 vLLM/SGLang 能提供的   - 且模型固定不再频繁迭代   - 重点场景只部署在 NVIDIA 最新硬件上   - vLLM/SGLang 仍作为灵活性兜底
```

### 9.3 一个决定性的问题

在纠结该选哪个引擎之前，先把这个问题答了：

> **你的模型一年后还会是这副样子吗？**

- 若答案是否定的 → **选 vLLM**。比起那 20-30% 的性能提升，灵活性值钱得多。
- 若你在做 Agent 平台、对话流程又很复杂 → **选 SGLang**。RadixAttention + 结构化输出是别家拿不出的硬核优势。
- 若做的是长期稳定的 SaaS、模型固定不变、又只用 NVIDIA 硬件 → **可以考虑 TRT-LLM**，但编译与维护成本得算明白。

- * *

## 十、总结

### 核心数据回顾

| 维度 | vLLM | SGLang | TensorRT-LLM |
| --- | --- | --- | --- |
| 通用吞吐（7B, H100, 64并发） | 18.4K tok/s | 21.6K tok/s (+17%) | 23.8K (+29%) |
| 大模型吞吐（284B MoE, 4×H100） | 1.85K tok/s | 2.15K tok/s | 2.31K tok/s |
| 高并发 P99 延迟（128并发） | 2,800 ms | 1,900 ms | 2,100 ms |
| 延迟抖动（4090, TTFT） | 49 ms | 441 ms | 4 ms |
| Agent/多轮/结构化 | 一般 | 最佳 | 不支持 |
| 部署到上线 | 5 min | 5 min | 30-60 min |
| 模型变更成本 | 重启 | 重启 | 重新编译 |
| 硬件兼容 | 最广 | NVIDIA 为主 | 仅 NVIDIA |

### 给读者的建议

**别为了 20% 的性能提升，去挑一个自己最不熟的框架。** vLLM 与 SGLang 之间的差距（多数场景落在 15-25% 之间），往往还比不上调优提示词、优化 batch 策略、挑对量化方式所带来的收益。

三引擎的格局，与各自的定位十分契合：

> **vLLM 走的是"够用+灵活"路线——对大多数人和大多数场景都合适。**
> **SGLang 属于"场景特化"——倘若你恰好落在它擅长的领域（Agent/结构化/多轮），它能带来别处换不来的收益。**
> **TRT-LLM 是"性能天花板"——代价则要付在灵活性、兼容性、运维便利性上。**

先把自己的需求看清楚，再挑引擎。要是看不清，**从 vLLM 起步总不会错**。
