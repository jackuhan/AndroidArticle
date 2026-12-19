原文地址：https://mp.weixin.qq.com/s?__biz=Mzg5Mzg3ODEwNA==&mid=2247488269&idx=1&sn=4146b7c7edc16304cc20c4abc5125def&scene=21

# 20 详解vLLM：高吞吐量 LLM 推理系统的剖析

公众号：human five | 发布时间：2025-09-02 12:51

![封面图](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_01.jpg)


> https://www.aleksagordic.com/blog/vllm

在本文中，我将逐步介绍构成现代高吞吐量LLM推理系统的所有核心系统组件和高级特性，尤其会详细拆解vLLM的工作原理。

本文是系列文章的第一篇，采用“倒金字塔”结构，先从宏观层面展开，再逐步深入细节。这样能让你在不被细枝末节淹没的情况下，对整个系统形成准确的高层认知模型。后续文章将深入探讨具体子系统。

本文分为五个部分：

1. LLM引擎与引擎核心：vLLM的基础原理（调度、分页注意力、连续批处理等）
2. 高级特性：分块预填充、前缀缓存、引导式解码与推测性解码、解耦式预填充/解码（P/D）
3. 横向扩展：从单GPU到多GPU执行
4. 服务层：分布式/并发Web架构
5. 基准测试与自动调优： latency（延迟）与throughput（吞吐量）的衡量

## 说明

- 分析基于提交版本42172ad（2025年8月9日）。
- 目标读者：对最先进LLM引擎工作原理感兴趣的人士，以及有意为vLLM、SGLang等项目做贡献的开发者。
- 本文聚焦V1引擎，同时也研究了已废弃的V0引擎（这有助于理解项目的演进过程，且许多概念仍可沿用）。
- 关于“LLM引擎与引擎核心”的第一部分可能略显晦涩枯燥，但博客其余部分包含大量示例和图示，便于理解。

## 一、LLM引擎与引擎核心

LLM引擎是vLLM的基础构建块，仅依靠它就能实现高吞吐量推理，但仅支持离线场景，无法通过Web为用户提供服务。

我们将以下面的离线推理代码片段作为示例（改编自basic.py）：

```
from vllm import LLM, SamplingParams

prompts = [
    "Hello, my name is",
    "The president of the United States is",
]

sampling_params = SamplingParams(temperature=0.8, top_p=0.95)

def main():
    llm = LLM(model="TinyLlama/TinyLlama-1.1B-Chat-v1.0")
    outputs = llm.generate(prompts, sampling_params)

if __name__ == "__main__":
    main()
```

环境变量：

- `VLLM_USE_V1="1"` # 我们使用V1引擎
- `VLLM_ENABLE_V1_MULTIPROCESSING="0"` # 我们在单进程中运行

该配置具有以下特点：

- 离线（无Web/分布式系统架构）
- 同步（所有执行过程在单个阻塞进程中完成）
- 单GPU（无数据并行/模型并行/流水线并行/专家并行，即DP/TP/PP/EP均为1）
- 基于标准Transformer（支持Jamba等混合模型需更复杂的混合KV缓存内存分配器）

在此基础上，我们将逐步构建一个在线、异步、多GPU、多节点的推理系统，但仍以标准Transformer为服务对象。

上述示例主要完成两件事：

1. 实例化一个引擎
2. 调用引擎的`generate`方法，基于给定提示词进行采样

### 1.1 LLM引擎构造函数

引擎的主要组件包括：

- vLLM配置（包含用于配置模型、缓存、并行性等的所有参数）
- 处理器（通过验证、分词和处理，将原始输入转换为`EngineCoreRequests`）
- 引擎核心客户端（在上述示例中，我们使用`InprocClient`，其功能基本等同于`EngineCore`；后续将逐步扩展至支持大规模服务的`DPLBAsyncMPClient`）
- 输出处理器（将原始`EngineCoreOutputs`转换为用户可见的`RequestOutput`）

**说明**： 随着V0引擎被废弃，类名和细节可能会发生变化。本文将重点强调核心思想，而非具体的函数签名，并会简化部分（但非全部）细节。

引擎核心本身由多个子组件构成：

- 模型执行器（驱动模型的前向传播，当前使用`UniProcExecutor`，即在单个GPU上运行单个`Worker`进程；后续将扩展至支持多GPU的`MultiProcExecutor`）
- 结构化输出管理器（用于引导式解码，后续将详细介绍）
- 调度器（决定下一步引擎执行哪些请求），其进一步包含：

- 策略设置（支持FCFS“先到先服务”或优先级策略，即优先处理高优先级请求）
- `waiting`（等待）队列和`running`（运行）队列
- KV缓存管理器（分页注意力的核心）

KV缓存管理器维护一个`free_block_queue`（空闲块队列）——即一组可用的KV缓存块（数量通常达数十万，具体取决于显存大小和块大小）。在分页注意力机制中，这些块作为索引结构，将token映射到其对应的已计算KV缓存块。

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_02.png)

##### 本节核心组件及其关系说明

对于标准Transformer层（非MLA），块大小的计算方式如下：（默认值为）（头数）（头维度）（数据类型字节数，为）

在模型执行器构造过程中，会创建一个`Worker`对象，并执行三个关键流程（后续使用`MultiProcExecutor`时，这些流程会在不同GPU上的各个工作进程中独立运行）：

##### 1.1.1 设备初始化（Init device）

- 为工作进程分配CUDA设备（例如“cuda:0”），并检查模型数据类型是否受支持（例如bf16）。
- 根据指定的`gpu_memory_utilization`（GPU内存利用率，例如0.8表示使用80%的总显存），验证是否有足够的显存。
- 配置分布式设置（DP/TP/PP/EP等）。
- 实例化`model_runner`（包含采样器、KV缓存和前向传播缓冲区，如`input_ids`、`positions`等）。
- 实例化`InputBatch`对象（包含CPU端前向传播缓冲区、KV缓存索引用的块表、采样元数据等）。

##### 1.1.2 模型加载（Load model）

- 实例化模型架构。
- 加载模型权重。
- 调用`model.eval()`（启用PyTorch的推理模式）。
- 可选操作：调用`torch.compile()`编译模型。

##### 1.1.3 KV缓存初始化（Initialize KV cache）

- 获取每层的KV缓存规格。历史上，这一直是`FullAttentionSpec`（同质Transformer），但随着混合模型（滑动窗口、Transformer/SSM混合模型如Jamba）的出现，规格变得更复杂（参考Jenga）。
- 运行一次虚拟/性能分析前向传播，并获取GPU内存快照，计算可用显存中可容纳的KV缓存块数量。
- 分配、重塑KV缓存张量，并将其绑定到注意力层。
- 准备注意力元数据（例如将后端设置为FlashAttention），供后续内核在前向传播中使用。
- 除非指定`--enforce-eager`（强制即时执行），否则会针对每个预热批大小运行一次虚拟推理，并捕获CUDA图。CUDA图会将整个GPU工作流程记录为一个有向无环图（DAG），后续前向传播时，可直接启动/复用预生成的图，减少内核启动开销，从而降低延迟。

此处已简化许多底层细节，但上述核心组件是后续章节反复提及的内容，因此在此先做介绍。

### 1.2 generate函数

首先需要验证请求并将其输入引擎。对于每个提示词，流程如下：

1. 创建唯一的请求ID，并记录请求到达时间。
2. 调用输入预处理器对提示词进行分词，返回包含`prompt`（提示词）、`prompt_token_ids`（提示词token ID）和`type`（类型，如文本、token、嵌入向量等）的字典。
3. 将这些信息打包为`EngineCoreRequest`，并添加优先级、采样参数和其他元数据。
4. 将请求传入引擎核心，引擎核心会将其封装为`Request`对象，并将状态设为`WAITING`（等待），随后将该请求加入调度器的`waiting`队列（若为FCFS策略则追加，若为优先级策略则按堆排序插入）。

此时，引擎已接收请求，可开始执行。在同步引擎示例中，我们仅处理这些初始提示词——没有机制支持在运行过程中插入新请求。与之相反，异步引擎支持该功能（即连续批处理）：每一步执行后，都会同时考虑新请求和旧请求。

由于前向传播会将批处理数据展平为单个序列，且自定义内核会高效处理该序列，因此即使是同步引擎，也从根本上支持连续批处理。

接下来，只要存在待处理请求，引擎就会反复调用其`step()`函数。每一步包含三个阶段：

1. 调度（Schedule）：选择本步骤要执行的请求（解码请求和/或分块预填充请求）。
2. 前向传播（Forward pass）：运行模型并采样token。
3. 后处理（Postprocess）：将采样到的token ID追加到每个`Request`中，进行解分词，并检查停止条件。若请求已完成，则清理资源（例如将KV缓存块归还给`free_block_queue`）并提前返回结果。

### 停止条件（Stop conditions）

- 请求超出长度限制（`max_model_length`或请求自身的`max_tokens`）。
- 采样到的token为EOS ID（除非启用`ignore_eos`——该参数在基准测试中很有用，可强制生成指定数量的输出token）。
- 采样到的token与采样参数中指定的任一`stop_token_ids`（停止token ID）匹配。
- 输出中包含停止字符串（stop strings）——会将输出截断至第一个停止字符串出现的位置，并在引擎中终止该请求（注意：`stop_token_ids`对应的token会保留在输出中，而停止字符串不会）。

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_03.png)

### 引擎循环（Engine loop）

在流式模式下，会实时发送生成的中间token，但本文暂不讨论该模式。

接下来，我们将详细分析调度器。

## 1.3 调度器（Scheduler）

推理引擎处理的工作负载主要分为两类：

1. 预填充请求（Prefill requests）：对所有提示词token执行一次前向传播。这类请求通常受计算限制（阈值取决于硬件和提示词长度）。执行结束后，会从最后一个token位置的概率分布中采样一个token。
2. 解码请求（Decode requests）：仅对最新的一个token执行前向传播。所有早期的KV向量已缓存，因此这类请求受内存带宽限制——即使仅计算一个token，仍需加载所有LLM权重（和KV缓存）。

在“基准测试”部分，我们将分析GPU性能的“屋顶线模型”（roofline model），进一步阐述预填充/解码的性能特征。

V1调度器借助更智能的设计，可在同一步骤中混合处理两类请求；而V0引擎一次只能处理预填充请求或解码请求中的一种。

调度器会优先处理解码请求（即已在`running`队列中的请求），处理流程如下：

1. 计算要生成的新token数量（由于推测性解码和异步调度，该数量不一定为1，后续将详细介绍）。
2. 调用KV缓存管理器的`allocate_slots`函数（下文将详细说明）。
3. 用步骤1中计算的token数量减去token预算（更新token预算）。

处理完解码请求后，调度器会从`waiting`队列中处理预填充请求，流程如下：

1. 获取已计算的块数量（若禁用前缀缓存，则返回0，后续将详细介绍）。
2. 调用KV缓存管理器的`allocate_slots`函数。
3. 将请求从`waiting`队列中移除，移入`running`队列，并将其状态设为`RUNNING`。
4. 更新token预算。

### allocate_slots函数的作用

1. 计算块数量：确定需要分配的新KV缓存块数量（`n`）。默认情况下，每个块存储16个token。例如，若一个预填充请求包含17个新token，则需要个块。
2. 检查可用性：若管理器的块池中没有足够的块，则提前退出。根据请求类型（解码或预填充），引擎可能会尝试“重计算抢占”（recompute preemption，V0引擎支持“交换抢占”）——通过驱逐低优先级请求（调用`kv_cache_manager.free`，将KV块归还给块池）释放资源，或跳过该请求的调度，继续执行其他请求。
3. 分配块：通过KV缓存管理器的协调器，从块池（即前文提到的`free_block_queue`双向链表）中获取前`n`个块，并存储到`req_to_blocks`（一个字典，键为`request_id`，值为该请求对应的KV缓存块列表）中。

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_04.png)

至此，我们已准备好执行前向传播！

## 1.4 执行前向传播（Run forward pass）

调用模型执行器的`execute_model`方法，该方法会将任务委托给`Worker`，`Worker`再委托给`model_runner`。主要步骤如下：

1. 更新状态：从`input_batch`中移除已完成的请求；更新与前向传播相关的元数据（例如，每个请求用于索引分页KV缓存内存的KV缓存块）。
2. 准备输入：将缓冲区从CPU复制到GPU；计算位置（positions）；构建`slot_mapping`（插槽映射，示例中将详细说明）；构造注意力元数据。
3. 前向传播：使用自定义分页注意力内核运行模型。所有序列会被展平并拼接成一个长“超级序列”（super sequence）。位置索引和注意力掩码确保每个序列仅关注自身的token，从而实现无需右填充的连续批处理。
4. 收集最后一个token的状态：提取每个序列最后一个位置的隐藏状态，并计算logits（对数概率）。
5. 采样：根据采样配置（贪心采样、温度采样、top-p采样、top-k采样等），从计算出的logits中采样token。

### 前向传播的两种执行模式

- 即时模式（Eager mode）：启用即时执行时，运行标准的PyTorch前向传播。
- “捕获”模式（Captured mode）：未强制启用即时执行时，执行/复用预捕获的CUDA图（还记得在引擎构造过程中，初始化KV缓存时会捕获这些图）。

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_05.png)

## 二、高级特性——扩展引擎核心逻辑

了解了引擎的基本工作流程后，我们接下来介绍高级特性。前文已讨论过抢占（preemption）、分页注意力和连续批处理，本节将深入以下内容：

1. 分块预填充（Chunked prefill）
2. 前缀缓存（Prefix caching）
3. 引导式解码（基于语法约束的有限状态机）
4. 推测性解码（Speculative decoding）
5. 解耦式预填充/解码（Disaggregated P/D）

### 2.1 分块预填充（Chunked prefill）

分块预填充是一种处理长提示词的技术，通过将预填充步骤拆分为多个较小的块来实现。若不使用该技术，单个超长请求可能会独占一个引擎步骤，导致其他预填充请求无法执行，进而延迟所有其他请求的处理。

例如，假设每个块包含`n=8`个token（用小写字母加短横线标记），一个长提示词`P`可能表示为`x-y-z`（其中`z`是不完整块，例如仅包含2个token）。对`P`执行完整预填充需要至少3个引擎步骤（若某一步未调度该请求，则步骤数会更多），且仅在最后一个分块预填充步骤中才会采样一个新token。

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_06.png)

分块预填充的实现非常直观：限制每一步的新token数量。若请求的token数量超过`long_prefill_token_threshold`，则将其重置为该阈值。前文介绍的索引逻辑会自动处理剩余部分。

在vLLM V1中，只需将`long_prefill_token_threshold`设为正整数，即可启用分块预填充。（从技术上讲，即使不主动设置，若提示词长度超过token预算，引擎也会自动截断并执行分块预填充。）

### 2.2 前缀缓存（Prefix caching）

为解释前缀缓存的工作原理，我们对之前的代码示例稍作修改：

```
from vllm import LLM, SamplingParams

long_prefix = "<一段编码后长度超过block_size的文本>"  # 长前缀

prompts = [
    "Hello, my name is",
    "The president of the United States is",
]

sampling_params = SamplingParams(temperature=0.8, top_p=0.95)

def main():
    llm = LLM(model="TinyLlama/TinyLlama-1.1B-Chat-v1.0")
    outputs = llm.generate(long_prefix + prompts[0], sampling_params)
    outputs = llm.generate(long_prefix + prompts[1], sampling_params)

if __name__ == "__main__":
    main()
```

前缀缓存可避免重复计算多个提示词共享的起始部分（即前缀）。关键在于`long_prefix`（长前缀）的定义：长度超过一个KV缓存块的前缀（默认块大小为16个token）。为简化示例，假设`long_prefix`的长度恰好为`n × block_size`（`n ≥ 1`），即完全与块边界对齐——若未对齐，则需重新计算`long_prefix_len % block_size`个token（因为无法缓存不完整的块）。

若不启用前缀缓存，每次处理包含相同`long_prefix`的新请求时，都需重新计算所有`n × block_size`个token；而启用前缀缓存后，这些token只需计算一次（其KV存储在分页KV缓存内存中），后续仅需处理新提示词的token即可。该技术可加速预填充请求，但对解码请求无帮助。

### 前缀缓存在vLLM中的工作流程

在第一次调用`generate`时，调度阶段会在`kv_cache_manager.get_computed_blocks`中调用`hash_request_tokens`函数，流程如下：

1. 分割token：将`long_prefix + prompts[0]`分割为16个token的块。
2. 计算哈希：对每个完整块计算哈希值（可使用内置哈希函数或SHA-256——后者速度较慢但碰撞率更低）。哈希值由前一个块的哈希、当前块的token以及可选元数据（如MM哈希、LoRA ID、缓存盐值——缓存盐值注入第一个块的哈希中，确保仅具有相同盐值的请求可复用该块）共同计算得出。
3. 存储哈希：将每个块的哈希值和对应的token ID封装为`BlockHash`对象，并返回一个`BlockHash`列表，同时存储到`self.req_to_block_hashes[request_id]`（键为请求ID，值为该请求的`BlockHash`列表）中。

接下来，引擎调用`find_longest_cache_hit`函数，检查这些哈希值是否已存在于`cached_block_hash_to_block`（一个映射哈希值到KV块的字典）中。对于第一次请求，不会找到匹配项。

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_07.png)

随后，调用`allocate_slots`函数，该函数会调用`coordinator.cache_blocks`，将新的`BlockHash`条目与分配的KV块关联，并记录到`cached_block_hash_to_block`中。

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_08.png)

第二次调用`generate`（输入为`long_prefix + prompts[1]`）

步骤1-3与第一次调用相同，但此时`find_longest_cache_hit`会通过线性搜索，找到所有`n`个块的匹配项（本例中为2个块），引擎可直接复用这些KV块。

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_09.png)

**说明**：若原始请求仍在运行，则这些块的引用计数会递增（例如从1变为2）。在本示例中，第一次请求已完成，因此块会被归还给块池，引用计数重置为0。由于可从`cached_block_hash_to_block`中检索到这些块，引擎会确认其有效性（KV缓存管理器的逻辑已确保这一点），并再次将它们从`free_block_queue`中移除。

##### 高级说明

仅当KV缓存块即将从`free_block_queue`（从左侧弹出）中重新分配时，若发现该块仍有关联的哈希值且存在于`cached_block_hash_to_block`中，才会标记为无效。此时，引擎会清除该块的哈希值，并从`cached_block_hash_to_block`中删除对应的条目，确保该块无法再通过前缀缓存复用（至少无法复用旧前缀）。

前缀缓存的核心思想就是：不再重新计算已见过的前缀，直接复用其KV缓存！若理解了这个示例，也就能理解分页注意力的工作原理。

前缀缓存默认启用，若要禁用，可设置`enable_prefix_caching = False`。

### 2.3 引导式解码（基于有限状态机，Guided Decoding (FSM)）

引导式解码是一种在每个解码步骤中，通过基于语法的有限状态机（FSM）约束logits的技术，确保仅采样符合语法规则的token。

该技术的应用场景非常广泛：可强制执行从正则语法（乔姆斯基3型语法，如任意正则表达式模式）到上下文无关语法（2型语法，涵盖大多数编程语言）的各类语法规则。

为让概念更具体，我们基于之前的代码构建一个最简单的示例：

```
from vllm import LLM, SamplingParams
from vllm.sampling_params import GuidedDecodingParams

prompts = [
    "This sucks",
    "The weather is beautiful",
]

guided_decoding_params = GuidedDecodingParams(choice=["Positive", "Negative"])  # 引导选项：正面/负面
sampling_params = SamplingParams(guided_decoding=guided_decoding_params)

def main():
    llm = LLM(model="TinyLlama/TinyLlama-1.1B-Chat-v1.0")
    outputs = llm.generate(prompts, sampling_params)

if __name__ == "__main__":
    main()
```

在这个示例中（假设使用字符级分词）：预填充阶段，有限状态机会屏蔽logits，仅允许采样“P”（Positive的首字母）或“N”（Negative的首字母）；若采样到“P”，则有限状态机切换到“Positive”分支，下一步仅允许采样“o”；依此类推。

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_10.png)

引导式解码在vLLM中的工作流程

1. LLM引擎构造时，会创建`StructuredOutputManager`（结构化输出管理器），该管理器可访问分词器，并维护一个`_grammar_bitmask`（语法位掩码）张量。
2. 添加请求时，将请求状态设为`WAITING_FOR_FSM`（等待有限状态机），并通过`grammar_init`选择后端编译器（例如xgrammar，注意：后端为第三方代码）。
3. 异步编译该请求的语法规则。
4. 调度阶段：若异步编译已完成，则将请求状态切换为`WAITING`，并将`request_id`加入`structured_output_request_ids`；若未完成，则将请求放入`skipped_waiting_requests`，在下一个引擎步骤中重试。
5. 调度循环结束后（仍在调度阶段内），若存在有限状态机请求，`StructuredOutputManager`会请求后端准备/更新`_grammar_bitmask`。
6. 前向传播生成logits后，`xgr_torch_compile`函数会将位掩码扩展到词表大小（由于使用32位整数，扩展比例为32倍），并将不允许的logits设为-∞。
7. 采样到下一个token后，通过`accept_tokens`推进请求的有限状态机（直观理解为在有限状态机图中切换到下一个状态）。

**步骤6的详细说明**若词表大小（`vocab_size`）为32，则`_grammar_bitmask`是一个整数，其二进制表示编码了允许（“1”）和不允许（“0”）的token。例如，“101…001”会扩展为长度为32的数组`[1,0,1,…,0,0,1]`，数组中值为0的位置对应的logits会被设为-∞。对于更大的词表，会使用多个32位整数，扩展后拼接即可。后端（如xgrammar）负责根据当前有限状态机状态生成这些位模式。

**说明**：引导式解码的大部分复杂度隐藏在xgrammar等第三方库中。

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_11.png)

在vLLM中，只需传入所需的`guided_decoding`配置，即可启用引导式解码。

### 2.4 推测性解码（Speculative Decoding）

在自回归生成中，每个新token都需要大型LLM执行一次前向传播，这一过程成本很高——即使仅计算一个token，每一步都需重新加载并应用所有模型权重（假设批大小B=1，一般情况下为B）！

推测性解码通过引入一个小型“草稿模型”（draft model）来加速这一过程：草稿模型以较低成本生成`k`个候选token，但最终不会从这个小型模型中采样——它仅用于生成候选续写内容，最终由大型模型判断候选token的有效性。

##### 推测性解码的步骤

1. 生成草稿（Draft）：使用小型模型基于当前上下文生成`k`个候选token。
2. 验证（Verify）：使用大型模型对“上下文 + `k`个草稿token”执行一次前向传播，生成这`k`个位置的概率，以及额外一个位置的概率（共`k+1`个候选token的概率）。
3. 接受/拒绝（Accept/reject）：从左到右遍历`k`个草稿token：

- 若大型模型对该草稿token的概率 ≥ 草稿模型的概率，则接受该token。
- 否则，以`p_large(token)/p_draft(token)`的概率接受该token。
- 遇到第一个被拒绝的token时停止，或接受所有`k`个草稿token。

4. 后续处理：

- 若所有`k`个草稿token均被接受，则还可从大型模型中“免费”采样第`k+1`个token（因为已计算出该位置的概率分布）。
- 若存在被拒绝的token，则在被拒绝的位置构建新的平衡分布（`p_large - p_draft`，将最小值限制为0，归一化后总和为1），并从该分布中采样最后一个token。

##### 为什么推测性解码有效？

尽管使用小型模型生成候选token，但接受/拒绝规则确保：从期望上看，生成的序列分布与直接从大型模型逐token采样的分布完全一致。这意味着推测性解码在统计上与标准自回归解码等效，但速度可能快得多——因为一次大型模型前向传播最多可生成`k+1`个token。

**说明**：若要了解简单实现，建议参考gpt-fast；若要深入数学细节和等效性证明，建议阅读原始论文。

##### vLLM V1中的推测性解码实现

vLLM V1不支持“大型模型+小型草稿模型”的方式，而是实现了速度更快但准确性稍低的候选生成方案：n-gram、EAGLE和Medusa。以下是每种方案的简要说明：

- n-gram：取最后`prompt_lookup_max`个token，在序列中查找历史匹配；若找到匹配，则生成匹配位置后续的`k`个token作为候选；若未找到，则减小查找窗口，直至`prompt_lookup_min`。（当前实现会返回第一个匹配位置后的`k`个token，若引入“近期偏差”并反向搜索（即优先匹配最近的历史），可能会更合理。）
- EAGLE：对大型LLM进行“模型改造”——保留嵌入层和LLM头，将Transformer栈替换为轻量级MLP（多层感知机），并对改造后的模型进行微调，作为低成本草稿模型。
- Medusa：在大型模型的顶部（LLM头之前的嵌入层）训练辅助线性头，并行预测下`k`个token，通过这些头生成候选token，效率高于单独运行小型草稿模型。

### 在vLLM中调用推测性解码（以n-gram为例）

```
from vllm import LLM, SamplingParams

prompts = [
    "Hello, my name is",
    "The president of the United States is",
]

sampling_params = SamplingParams(temperature=0.8, top_p=0.95)

# 推测性解码配置
speculative_config={
    "method": "ngram",  # 草稿生成方式：n-gram
    "prompt_lookup_max": 5,  # 最大查找窗口
    "prompt_lookup_min": 3,  # 最小查找窗口
    "num_speculative_tokens": 3,  # 推测性token数量k=3
}

def main():
    llm = LLM(model="TinyLlama/TinyLlama-1.1B-Chat-v1.0", speculative_config=speculative_config)
    outputs = llm.generate(prompts, sampling_params)

if __name__ == "__main__":
    main()
```

##### **推测性解码在vLLM中的工作流程**

#### 1. 初始化（引擎构造阶段）

- 设备初始化：创建`drafter`（草稿生成器，如`NgramProposer`）和`rejection_sampler`（拒绝采样器，部分用Triton实现）。
- 模型加载：加载草稿模型权重（n-gram无需加载，为无操作）。

#### 2. generate函数中（假设接收新请求）

1. 使用大型模型执行常规预填充步骤。
2. 前向传播和标准采样后，调用`propose_draft_token_ids(k)`，从草稿模型中采样`k`个草稿token。
3. 将草稿token存储到`request.spec_token_ids`（更新请求元数据）。
4. 下一个引擎步骤中，当请求进入`running`队列时，将`len(request.spec_token_ids)`加入“新token数量”，确保`allocate_slots`为前向传播预留足够的KV块。
5. 将`spec_token_ids`复制到`input_batch.token_ids_cpu`，形成“上下文 + 草稿token”的token序列。
6. 通过`_calc_spec_decode_metadata`计算元数据（从`input_batch.token_ids_cpu`复制token，准备logits等），然后使用大型模型对草稿token执行前向传播。
7. 不使用常规logits采样，而是通过`rejection_sampler`从左到右执行接受/拒绝逻辑，生成`output_token_ids`。
8. 重复步骤2-7，直至满足停止条件。

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_12.png)

### 2.5 解耦式预填充/解码（Disaggregated P/D）

前文已暗示解耦式预填充/解码（P/D）的设计动机：预填充和解码具有截然不同的性能特征（预填充受计算限制，解码受内存带宽限制），因此将两者的执行解耦是一种合理的设计，可更精确地控制延迟——包括TTFT（首个token生成时间）和ITL（token间延迟）（后续“基准测试”部分将详细介绍）。

在实际应用中，我们会运行`N`个vLLM预填充实例和`M`个vLLM解码实例，并根据实时请求分布自动扩展实例数量。预填充工作进程将KV写入专用KV缓存服务，解码工作进程从该服务读取KV——这种方式可将长时、突发性的预填充任务与稳定、对延迟敏感的解码任务隔离开来。

##### 解耦式P/D在vLLM中的工作流程

为清晰展示原理，以下示例基于`SharedStorageConnector`（一种用于演示机制的调试连接器）。

**说明**：连接器（Connector）是vLLM中用于处理实例间KV交换的抽象层。目前连接器接口尚未稳定，近期计划进行改进，可能会引入一些破坏性变更。

我们将启动2个vLLM实例（GPU 0用于预填充，GPU 1用于解码），并在两者之间传输KV缓存：

```
import os
import time
from multiprocessing import Event, Process
import multiprocessing as mp

from vllm import LLM, SamplingParams
from vllm.config import KVTransferConfig

prompts = [
    "Hello, my name is",
    "The president of the United States is",
]

def run_prefill(prefill_done):
    # 设置使用GPU 0
    os.environ["CUDA_VISIBLE_DEVICES"] = "0"
    
    # 采样参数：温度为0（确定性生成），top_p=0.95，最大token数=1
    sampling_params = SamplingParams(temperature=0, top_p=0.95, max_tokens=1)
    
    # KV传输配置：使用SharedStorageConnector，角色为kv_both，共享存储路径为local_storage
    ktc = KVTransferConfig(
        kv_connector="SharedStorageConnector",
        kv_role="kv_both",
        kv_connector_extra_config={"shared_storage_path": "local_storage"},
    )
    
    # 初始化LLM引擎
    llm = LLM(model="TinyLlama/TinyLlama-1.1B-Chat-v1.0", kv_transfer_config=ktc)
    # 执行预填充
    llm.generate(prompts, sampling_params)
    
    # 通知解码实例：KV缓存已准备就绪
    prefill_done.set()
    
    # 保持预填充节点运行，避免解码节点未完成时脚本提前退出
    try:
        while True:
            time.sleep(1)
    except KeyboardInterrupt:
        print("脚本被用户终止。")

def run_decode(prefill_done):
    # 设置使用GPU 1
    os.environ["CUDA_VISIBLE_DEVICES"] = "1"
    
    # 采样参数：温度为0（确定性生成），top_p=0.95
    sampling_params = SamplingParams(temperature=0, top_p=0.95)
    
    # KV传输配置（与预填充实例一致）
    ktc = KVTransferConfig(
        kv_connector="SharedStorageConnector",
        kv_role="kv_both",
        kv_connector_extra_config={"shared_storage_path": "local_storage"},
    )
    
    # 初始化LLM引擎
    llm = LLM(model="TinyLlama/TinyLlama-1.1B-Chat-v1.0", kv_transfer_config=ktc)
    
    # 阻塞等待预填充实例的KV缓存
    prefill_done.wait()
    
    # 内部会先获取KV缓存，再启动解码循环
    outputs = llm.generate(prompts, sampling_params)

if __name__ == "__main__":
    # 创建进程间事件，用于同步预填充和解码
    prefill_done = Event()
    # 创建并启动预填充进程
    prefill_process = Process(target=run_prefill, args=(prefill_done,))
    # 创建并启动解码进程
    decode_process = Process(target=run_decode, args=(prefill_done,))
    
    prefill_process.start()
    decode_process.start()
    
    # 等待解码进程完成
    decode_process.join()
    # 终止预填充进程
    prefill_process.terminate()
```

**说明**：作者也尝试了LMCache（当前最快的生产级连接器，使用NVIDIA NIXL作为后端），但该工具仍处于前沿阶段，存在一些bug。由于其大部分复杂度位于外部仓库，因此选择`SharedStorageConnector`进行原理讲解更合适。

##### vLLM中解耦式P/D的关键步骤

1. 实例化（Instantiation）：引擎构造时，会在两个位置创建连接器：

- 工作进程的设备初始化流程中（在“初始化工作进程分布式环境”函数下），角色为“worker”。
- 调度器构造函数中，角色为“scheduler”。

2. 缓存查找（Cache lookup）：调度器从`waiting`队列处理预填充请求时（本地前缀缓存检查之后），会调用连接器的`get_num_new_matched_tokens`函数，检查KV缓存服务中是否存在外部缓存的token。预填充请求在此处始终返回0，解码请求可能会命中缓存。将结果与本地计数相加后，再调用`allocate_slots`。
3. 状态更新（State update）：调度器随后调用`connector.update_state_after_alloc`，记录命中缓存的请求（预填充请求为无操作）。
4. 元数据构建（Meta build）：调度阶段结束时，调度器调用`meta = connector.build_connector_meta`：

- 预填充实例：添加所有`is_store=True`的请求（用于上传KV）。
- 解码实例：添加所有`is_store=False`的请求（用于获取KV）。

5. 上下文管理器（Context manager）：前向传播前，引擎进入KV连接器上下文管理器：

- 进入时：调用`kv_connector.start_load_kv`。解码实例会从外部服务加载KV，并注入分页内存；预填充实例为无操作。
- 退出时：调用`kv_connector.wait_for_save`。预填充实例会阻塞，直至KV上传到外部服务；解码实例为无操作。

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_13.png)

##### 补充说明

- 对于`SharedStorageConnector`，“外部服务”实际上是本地文件系统。
- 根据配置，KV传输也可逐层进行（在每个注意力层之前/之后）。
- 解码实例仅在请求的第一步加载外部KV，后续KV会在本地计算和存储。

## 三、横向扩展：从单GPU到多GPU执行

掌握了核心技术后，我们来讨论横向扩展。若模型权重无法放入单个GPU的显存，该如何处理？

第一种方案是使用张量并行（TP），将模型分片到同一节点的多个GPU上（例如`TP=8`）；若模型仍无法容纳，则采用跨节点的流水线并行（PP）。

**说明**：

- 节点内带宽远高于节点间带宽，因此张量并行（TP）通常比流水线并行（PP）更受青睐（尽管PP传输的数据量更少）。
- 本文不涉及专家并行（EP）（因聚焦标准Transformer，而非MoE混合专家模型）和序列并行（SP），因为TP和PP是实际应用中最常用的并行方式。

此时，我们需要多个GPU进程（工作进程）和一个协调层来管理这些进程——`MultiProcExecutor`（多进程执行器）正是为此设计的。

### 3.1 多进程执行器（MultiProcExecutor）

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_14.png)

##### MultiProcExecutor在vLLM中的工作流程

1. 初始化消息队列：`MultiProcExecutor`初始化`rpc_broadcast_mq`消息队列（底层基于共享内存实现）。
2. 生成工作进程：构造函数遍历`world_size`（例如`TP=8`时，`world_size=8`），通过`WorkerProc.make_worker_process`为每个rank生成一个守护进程。
3. 创建管道：对每个工作进程，父进程先创建一个读写管道。
4. 初始化工作进程：新进程运行`WorkerProc.worker_main`，实例化工作进程（执行与`UniProcExecutor`相同的“设备初始化”“模型加载”等流程）。
5. 确定工作进程角色：每个工作进程判断自身是否为驱动进程（TP组中的rank=0）或普通工作进程，并设置两个队列：

- `rpc_broadcast_mq`（与父进程共享）：用于接收任务。
- `worker_response_mq`：用于返回结果。

6. 协调完成：初始化期间，每个子进程通过管道将其`worker_response_mq`的句柄发送给父进程；父进程接收所有句柄后解除阻塞，协调完成。
7. 任务处理循环：工作进程进入忙循环，阻塞等待`rpc_broadcast_mq.dequeue`（从队列获取任务）。收到任务后，执行任务（与`UniProcExecutor`类似，但需处理TP/PP特定的分片任务），并通过`worker_response_mq.enqueue`返回结果。
8. 运行时任务分发：请求到达时，`MultiProcExecutor`将其非阻塞地加入所有子工作进程的`rpc_broadcast_mq`，然后等待指定输出rank的`worker_response_mq.dequeue`，收集最终结果。

##### 引擎视角的抽象

从引擎的角度看，上述多进程复杂度完全被抽象隐藏——只需调用模型执行器的`execute_model`即可：

- `UniProcExecutor`：`execute_model`直接调用工作进程的`execute_model`。
- `MultiProcExecutor`：`execute_model`通过`rpc_broadcast_mq`间接调用每个工作进程的`execute_model`。

此时，我们可通过相同的引擎接口，运行资源允许范围内任意大小的模型。

下一步是进一步横向扩展：启用数据并行（DP > 1），将模型复制到多个节点；添加轻量级DP协调层；实现副本间的负载均衡；在前端部署一个或多个API服务器，处理入站流量。

### 3.2 分布式系统服务vLLM

分布式服务架构有多种实现方式，为具体起见，我们以“两个H100节点，运行四个vLLM引擎”为例。若模型需要`TP=4`（张量并行度为4），节点配置如下：

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_15.png)

##### 节点1（无头服务器节点）的启动命令

```
vllm serve <模型名称>
  --tensor-parallel-size 4  # 张量并行度=4
  --data-parallel-size 4    # 数据并行度=4
  --data-parallel-size-local 2  # 本地数据并行度=2
  --data-parallel-start-rank 0  # 数据并行起始rank=0
  --data-parallel-address <主节点IP>  # 主节点IP
  --data-parallel-rpc-port 13345  # 数据并行RPC端口
  --headless  # 无头模式（无API服务器）
```

##### 节点2（API服务器节点）的启动命令

（仅需修改无头模式和数据并行起始rank）

```
vllm serve <模型名称>
  --tensor-parallel-size 4
  --data-parallel-size 4
  --data-parallel-size-local 2
  --data-parallel-start-rank 2  # 数据并行起始rank=2（与节点1错开）
  --data-parallel-address <主节点IP>
  --data-parallel-rpc-port 13345
  # 不指定--headless，启用API服务器
```

**说明**：需确保网络配置正确，所有节点均可访问指定的IP和端口。

##### 无头服务器节点的工作流程

在无头节点上，`CoreEngineProcManager`（核心引擎进程管理器）会启动2个进程（数量由`--data-parallel-size-local`指定），每个进程运行`EngineCoreProc.run_engine_core`，该函数会创建`DPEngineCoreProc`（数据并行引擎核心），然后进入忙循环。

`DPEngineCoreProc`会初始化其父类`EngineCoreProc`（`EngineCore`的子类），流程如下：

1. 创建`input_queue`（输入队列）和`output_queue`（输出队列）（基于`queue.Queue`）。
2. 使用DEALER类型的ZMQ套接字（异步消息库）与另一节点的前端进行初始握手，接收协调地址信息。
3. 初始化DP组（例如使用NCCL后端）。
4. 用`MultiProcExecutor`初始化`EngineCore`（如前文所述，在4个GPU上实现`TP=4`）。
5. 创建`ready_event`（`threading.Event`，就绪事件）。
6. 启动输入守护线程（`threading.Thread`），运行`process_input_sockets(…, ready_event)`；同时启动输出线程。
7. 主线程阻塞等待`ready_event`，直至所有4个进程（跨2个节点）的输入线程完成协调握手，最终调用`ready_event.set()`解除阻塞。
8. 解除阻塞后，向前端发送“就绪”消息，包含元数据（如分页KV缓存内存中可用的`num_gpu_blocks`数量）。
9. 主线程、输入线程和输出线程进入各自的忙循环。

**简化说明**：最终会生成4个子进程（每个DP副本对应一个），每个进程运行主线程、输入线程和输出线程。这些线程会与DP协调器和前端完成协调握手，随后进入稳定运行的忙循环。

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_16.png)

##### 稳定运行状态（Steady State）

1. 输入线程（Input thread）：阻塞等待输入套接字，直至API服务器路由请求到达；接收请求后，解码负载，通过`input_queue.put_nowait(...)`将任务加入输入队列，然后继续阻塞等待下一个请求。
2. 主线程（Main thread）：被`input_queue.get(...)`唤醒，将请求送入引擎；`MultiProcExecutor`运行前向传播，并将结果加入`output_queue`。
3. 输出线程（Output thread）：被`output_queue.get(...)`唤醒，将结果通过输出套接字返回给API服务器，然后继续阻塞等待下一个结果。

##### 补充机制

1. DP波计数器（DP wave counter）：系统会跟踪“波次”（waves）；当所有引擎空闲时，系统进入“静默”状态；新任务到达时，计数器递增（用于协调和指标统计）。
2. 控制消息（Control messages）：API服务器除了发送推理请求，还可发送其他消息（如终止请求、工具/控制RPC请求）。
3. 锁步虚拟步骤（Dummy steps for lockstep）：若任一DP副本有任务，所有副本均执行一次前向传播；无任务的副本会执行虚拟步骤，以参与必要的同步点（避免阻塞有任务的副本）。

**锁步机制说明**：该机制实际上仅对MoE模型必要——MoE模型的专家层构成EP或TP组，而注意力层仍为DP模式。当前DP模式下始终启用该机制，原因是“内置”非MoE DP的用途有限（可通过运行多个独立vLLM实例，再通过常规方式实现负载均衡）。

### 3.3 API服务器节点的工作流程

在API服务器节点上，我们会实例化`AsyncLLM`对象（LLM引擎的asyncio包装器），其内部会创建`DPLBAsyncMPClient`（数据并行、负载均衡、异步、多进程客户端）。

##### 1. MPClient父类中的初始化

`MPClient`父类的`launch_core_engines`函数会执行以下操作：

- 创建启动握手所需的ZMQ地址（与无头节点一致）。
- 生成`DPCoordinator`（数据并行协调器）进程。
- 创建`CoreEngineProcManager`（与无头节点相同）。

##### 2. AsyncMPClient（MPClient子类）中的初始化

- 创建`outputs_queue`（`asyncio.Queue`，异步输出队列）。
- 创建asyncio任务`process_outputs_socket`：通过输出套接字与所有4个`DPEngineCoreProc`的输出线程通信，并将结果写入`outputs_queue`。
- 从`AsyncLLM`创建另一个asyncio任务`output_handler`：从`outputs_queue`读取结果，最终将信息发送给`create_completion`函数。

##### 3. DPAsyncMPClient中的初始化

创建asyncio任务`run_engine_stats_update_task`：与DP协调器通信。

##### 4. DP协调器的作用

DP协调器充当前端（API服务器）与后端（引擎核心）之间的中介，主要功能包括：

- 定期将负载均衡信息（队列大小、等待/运行中的请求数）发送给前端的`run_engine_stats_update_task`。
- 处理前端发送的`SCALE_ELASTIC_EP`命令（仅支持Ray后端），动态调整引擎数量。
- 向前端触发的后端发送`START_DP_WAVE`事件，并将波次状态更新反馈给前端。

##### 5. 前端（AsyncLLM）的asyncio任务

前端会运行多个asyncio任务（注意：是并发，非并行）：

1. 请求处理任务：通过`generate`路径处理输入请求（每个新客户端请求都会生成一个新的asyncio任务）。
2. 输出处理任务：两个任务（`process_outputs_socket`和`output_handler`）处理底层引擎的输出消息。
3. 引擎状态更新任务：一个任务（`run_engine_stats_update_task`）与DP协调器保持通信，包括发送波次触发信号、轮询负载均衡状态、处理动态扩展请求。

##### 6. 最终服务部署

主服务器进程会创建FastAPI应用，并挂载`OpenAIServingCompletion`和`OpenAIServingChat`等端点，暴露`/completion`、`/chat/completion`等接口，最终通过Uvicorn启动服务。

### 3.4 请求全生命周期示例

从终端发送请求：

```
curl -X POST http://localhost:8000/v1/completions -H "Content-Type: application/json" -d '{
  "model": "TinyLlama/TinyLlama-1.1B-Chat-v1.0",
  "prompt": "The capital of France is",
  "max_tokens": 50,
  "temperature": 0.7
}'
```

后续流程如下：

1. 请求到达API服务器的`OpenAIServingCompletion`端点的`create_completion`路由。
2. 该函数会异步对提示词进行分词，并准备元数据（请求ID、采样参数、时间戳等）。
3. 随后调用`AsyncLLM.generate`，该方法会遵循与同步引擎相同的流程，最终调用`DPAsyncMPClient.add_request_async`。
4. 后者进一步调用`get_core_engine_for_request`，该函数会根据DP协调器的状态（选择负载最低的引擎，负载计算方式为`score = len(waiting) * 4 + len(running)`，即等待队列长度乘以4加上运行队列长度），在多个引擎间实现负载均衡。
5. 将`ADD`请求发送到选中引擎的`input_socket`（输入套接字）。

##### 选中引擎的处理流程

1. 输入线程（Input thread）：从阻塞状态唤醒，解码输入套接字中的数据，并将任务项放入主线程的`input_queue`（输入队列）。
2. 主线程（Main thread）：被`input_queue`唤醒，将请求加入引擎，随后反复调用`engine_core.step()`，将中间结果加入`output_queue`（输出队列），直至满足停止条件。

- 提醒：`step()`会调用调度器、模型执行器（可能是`MultiProcExecutor`）等组件，这些流程前文已详细介绍！

3. 输出线程（Output thread）：被`output_queue`唤醒，通过输出套接字将结果返回。

##### 结果返回流程

1. 上述结果会触发`AsyncLLM`的输出asyncio任务（`process_outputs_socket`和`output_handler`），这些任务会将token传递回FastAPI的`create_completion`路由。
2. FastAPI添加元数据（完成原因、logprobs概率、使用信息等），通过Uvicorn返回`JSONResponse`（JSON响应）到终端！

就这样，你的生成结果就返回了——整个分布式机制都隐藏在一个简单的`curl`命令背后！是不是很有趣！

##### 补充说明

1. 新增API服务器时，负载均衡在操作系统/套接字层面处理。从应用角度看，无需修改核心逻辑——复杂度已被完全隐藏。
2. 若使用Ray作为DP后端，可暴露`/scale_elastic_ep`接口，实现引擎副本数量的自动扩容或缩容。

## 四、基准测试与自动调优——延迟与吞吐量的权衡

前文我们分析了“微观粒子”——请求在引擎/系统中的流转细节。现在，我们将视角拉远，从整体审视系统：如何衡量推理系统的性能？

从最高维度看，有两个相互权衡的核心指标：

- **延迟（Latency）**：从提交请求到返回token的时间。
- **吞吐量（Throughput）**：系统每秒可生成/处理的token数/请求数。

延迟对交互式应用至关重要（用户需等待响应）；吞吐量则在离线工作负载中更关键（如预训练/后训练的合成数据生成、数据清洗/处理，以及各类离线批处理推理任务）。

### 4.1 推理核心指标定义

在解释延迟与吞吐量的权衡关系前，先明确几个常用推理指标：

| 指标（Metric） | 定义（Definition） |
| --- | --- |
| `TTFT`（首个token生成时间） | 从提交请求到接收第一个输出token的时间 |
| `ITL`（token间延迟） | 两个连续token之间的时间间隔（例如从第i-1个token到第i个token） |
| `TPOT`（每个输出token耗时） | 一个请求中所有输出token的平均ITL |
| `Latency / E2E`（端到端延迟） | 处理一个请求的总时间，即TTFT + 所有ITL之和，等同于从提交请求到接收最后一个输出token的时间 |
| `Throughput`（吞吐量） | 每秒处理的总token数（输入、输出或两者之和），或每秒处理的请求数 |
| `Goodput`（有效吞吐量） | 满足服务级目标（SLOs）的吞吐量（如最大TTFT、TPOT或端到端延迟），仅统计符合SLO的请求生成的token |

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_17.png)

### 4.2 延迟与吞吐量的权衡模型

我们通过一个简化模型解释两者的权衡关系：

- **假设**：权重I/O（而非KV缓存I/O）是性能瓶颈，即处理短序列场景。

批大小`B`对单个解码步骤的影响可清晰体现这种权衡：

- 当`B`趋近于1时，ITL（token间延迟）降低：每步处理的任务更少，token无需与其他请求“竞争”资源。
- 当`B`趋近于无穷大时，ITL升高：每步需执行更多浮点运算（FLOPs），但吞吐量会提升（直至达到峰值性能）——因为权重I/O成本被更多token分摊。

##### 屋顶线模型（Roofline Model）的解释

屋顶线模型有助于理解这一现象：

- 在“饱和批大小”`B_sat`以下，步骤耗时受HBM带宽限制（需将权重逐层流式传输到片上内存），因此步骤延迟几乎稳定——处理1个或10个token的时间差异很小。
- 超过`B_sat`后，内核进入计算受限状态，步骤耗时随`B`近似线性增长——每增加一个token，ITL都会随之增加。

![](20_详解vLLM：高吞吐量_LLM_推理系统的剖析_img_18.png)

##### 补充说明

更严谨的分析需考虑内核自动调优：随着`B`增大，运行时可能切换到更适合当前数据规模的高效内核，导致实际性能`P_kernel`变化。步骤延迟计算公式为`t = FLOPs_step / P_kernel`（`FLOPs_step`为该步骤的浮点运算量）。可见，当`P_kernel`达到峰值性能`P_peak`后，每增加一步的计算量，都会直接导致延迟升高。

### 4.3 vLLM中的基准测试方法

vLLM提供`vllm bench {serve,latency,throughput}`命令行工具，封装了`vllm/benchmarks/{server,latency,throughput}.py`脚本，各脚本功能如下：

1. **latency（延迟测试）**：

- 使用短输入（默认32个token），生成128个输出token，采用小批大小（默认8）。
- 运行多轮迭代，报告批处理的端到端延迟。

2. **throughput（吞吐量测试）**：

- 一次性提交固定数量的提示词（默认1000个ShareGPT样本，即“QPS=Inf”模式）。
- 报告运行期间的输入token数、输出token数、总token数及每秒请求数（RPS）。

3. **serve（服务测试）**：

- 启动vLLM服务器，通过泊松分布（或更通用的伽马分布）模拟请求到达间隔，复现真实世界工作负载。
- 在指定时间窗口内发送请求，测量前文提及的所有指标，还可通过信号量限制服务器最大并发数（如限制为64个并发请求）。

##### 延迟测试示例命令

```
vllm bench latency
  --model <模型名称>
  --input-tokens 32  # 输入token数
  --output-tokens 128  # 输出token数
  --batch-size 8  # 批大小
```

##### 基准测试配置与自动调优

- CI（持续集成）中使用的基准测试配置存储在`.buildkite/nightly-benchmarks/tests`目录下。
- vLLM还提供自动调优脚本：通过运行`serve`基准测试，找到满足目标SLO的参数配置（例如“在p99端到端延迟<500ms的前提下最大化吞吐量”），最终返回建议配置。

## 五、结语

本文从基础引擎核心（`UniprocExecutor`）入手，介绍了推测性解码、前缀缓存等高级特性，扩展至支持多GPU的`MultiProcExecutor`（`TP/PP > 1`），最终实现横向扩展，将所有组件封装到异步引擎和分布式服务架构中，并以系统性能衡量方法收尾。

vLLM还包含一些本文未涉及的专用功能，例如：

- **自定义硬件后端**：TPU、AWS Neuron（Trainium/Inferentia）等。
- **架构/技术**：MLA、MoE（混合专家模型）、编码器-解码器（如Whisper）、池化/嵌入模型、EPLB、m-RoPE、LoRA、ALiBi、无注意力变体、滑动窗口注意力、多模态LLM、状态空间模型（如Mamba/Mamba-2、Jamba）。
- **并行方式**：TP/PP/SP（序列并行）。
- **其他**：混合KV缓存逻辑（Jamba）、束搜索等更复杂的采样方法、实验性异步调度。

好在这些功能大多与前文介绍的核心流程正交——几乎可视为“插件”（实际应用中存在一定耦合）。

深入理解系统原理的过程非常有趣，但受限于篇幅，本文只能提供宏观视角。后续文章将聚焦具体子系统，深入探索底层细节。

## 致谢

特别感谢Hyperstack在过去一年中为我的实验提供H100 GPU支持！

感谢Nick Hill（vLLM核心贡献者，来自RedHat）、Mark Seraphim（来自PyTorch团队）、Kyle Krannen（来自NVIDIA Dynamo团队）以及Ashish Vaswani阅读本文初稿并提供反馈！

## 参考文献

参照原文
