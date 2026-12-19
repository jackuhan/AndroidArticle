原文地址：https://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247483943&idx=1&sn=8e995d70c6ca5cc8d7fcdf93a9035ef2&chksm=f53d7b458d607a64bb7cf3bf4e49154895aaec3dbc74730990e7f42ae094fd2cd3358742da36

# 高通QNN全景拆解3：从模型量化到多模型并发的完整部署实战

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-04-29 06:39

![封面图](高通QNN全景拆解3：从模型量化到多模型并发的完整部署实战_img_04.jpg)


这是「高通 QNN 端侧 AI 部署全解析」系列的最后一篇。

前两篇我们搞懂了 QNN 的软件栈分层和 HTP 微架构。今天来实战 — 从一个 HuggingFace 上的模型出发，一路走到 NPU 上跑起来的完整链路，再解决一个进阶问题: 多模型抢 NPU。

---

先看全流程:

![](高通QNN全景拆解3：从模型量化到多模型并发的完整部署实战_img_01.png)

### Step 1: 模型获取

从 HuggingFace 下载预训练模型。推荐 SafeTensors 格式 (比 PyTorch .bin 更安全，支持 mmap 加载):

```
    
    
    
  # 安装 HuggingFace CLI
pip install huggingface-cli

# 下载 Llama 3.1 8B (约 16GB FP16)
huggingface-cli download meta-llama/Llama-3.1-8B-Instruct \
  --local-dir ./llama3-8b \
  --include "*.safetensors" "config.json" "tokenizer*"

# 或者用国内加速的 Qwen2.5 7B
huggingface-cli download Qwen/Qwen2.5-7B-Instruct \
  --local-dir ./qwen25-7b
```

模型选型建议:

| 模型 | 参数量 | FP16 大小 | INT4 大小 | 推荐场景 |
| --- | --- | --- | --- | --- |
| Llama 3.1 8B | 8B | ~16GB | ~3.5GB | 通用对话、代码 |
| Qwen2.5 7B | 7B | ~14GB | ~3.2GB | 中文场景首选 |
| MiniCPM 3B | 3B | ~6GB | ~1.5GB | 低内存设备 |
| Phi-3.5 Mini | 3.8B | ~7.6GB | ~1.8GB | 推理能力强 |

端侧部署目前主流就是 **3B-8B** 这个区间。3B 以下能力不够用，8B 以上内存扛不住。

### Step 2: 量化压缩

FP16 模型太大，8B 模型 16GB，手机内存塞不下。量化是必经之路。

```
    
    
    
  # 使用 QNN 转换器进行 W4A16 量化
qnn-onnx-converter \
  --input_network ./llama3-8b/model.onnx \
  --output_path ./llama3-8b-w4a16.dlc \
  --quantization_overrides quantize_config.json \
  --act_bw 16 \
  --weight_bw 4 \
  --bias_bw 32 \
  --float_fallback
```

`--float_fallback` 很关键 — 它让不适合量化的算子 (比如 LayerNorm、Softmax) 保持 FP16/FP32 精度，避免精度崩塌。

量化方案选型矩阵:

| 方案 | 权重精度 | 激活精度 | 7B 模型大小 | 精度损失 | Decode 速度 | 推荐场景 |
| --- | --- | --- | --- | --- | --- | --- |
| W4A16 ★ | 4-bit | 16-bit | ~3.5GB | < 2% | ~25 tok/s | **LLM 首选** |
| W8A8 | 8-bit | 8-bit | ~7GB | < 1% | ~15 tok/s | 高精度需求 |
| W8A16 | 8-bit | 16-bit | ~7GB | < 0.5% | ~18 tok/s | 精度敏感 |
| W4A8 | 4-bit | 8-bit | ~3.5GB | 3-5% | ~28 tok/s | 极致速度 |
| W16A16 (FP16) | 16-bit | 16-bit | ~14GB | 0% | ~8 tok/s | 基线对比 |

**W4A16 是目前最佳平衡点** — 权重 4-bit 压缩 4 倍省内存，激活保持 16-bit 维持精度。大部分 LLM 在 W4A16 下的 PPL (困惑度) 增加不到 0.5，人类几乎感知不到差异。

> **反直觉**: W4A8 虽然速度更快，但在中文场景精度下降明显 (5%+)。因为中文 embedding 的分布比英文更稀疏，8-bit 激活容易截断长尾信息。做中文 LLM 别用 W4A8。

### Step 3: 图编译

量化完的 .dlc 还不能直接跑，需要让 QNN 做图编译:

```
    
    
    
  # 生成模型库 (.so)
qnn-model-lib-generator \
  --model ./llama3-8b-w4a16.dlc \
  --backend libQnnHtp.so \
  --lib_targets aarch64-android \
  --output_dir ./model_libs/

# 输出: llama3_8b_w4a16.so (包含编译后的计算图)
```

这一步 QNN 会做:

- • **算子融合**: MatMul + BiasAdd + Activation 融合成一个 kernel
- • **Graph Partitioning**: 自动把不支持的算子 fallback 到 GPU/CPU
- • **内存规划**: 计算每层的 buffer 大小，做 buffer 复用减少内存占用
- • **指令生成**: 把算子翻译成 HTP 硬件指令

### Step 4: Context Binary 缓存

这步是冷启动优化的关键:

```
    
    
    
  # 生成 Context Binary
qnn-context-binary-generator \
  --model ./model_libs/llama3_8b_w4a16.so \
  --backend libQnnHtp.so \
  --output_dir ./cache/ \
  --binary_file llama3_ctx.bin \
  --config_file htp_config.json
```

HTP 配置文件 `htp_config.json`:

```
    
    
    
  {
  "graphs": {
    "vtcm_mb": 8,
    "soc_model": "SM8650",
    "performance_profile": "burst",
    "precision": "fp16",
    "enable_deep_learning_runtime": true
  }
}
```

| 参数 | 含义 | 建议值 |
| --- | --- | --- |
| vtcm_mb | VTCM (L2 SRAM) 分配 | 8 (最大化 SRAM 利用) |
| soc_model | 目标 SoC | SM8650 (8 Gen 3) / SM8750 (8 Elite) |
| performance_profile | 性能模式 | burst (最快) / sustained_high (持续) |
| precision | 计算精度 | fp16 (推荐) / int8 |

### Step 5: 上机部署

把编译产物推到设备上:

```
    
    
    
  # 推送模型和 QNN 运行库
adb push ./cache/llama3_ctx.bin /data/local/tmp/models/
adb push ./model_libs/*.so /data/local/tmp/qnn_libs/

# 推送 QNN SDK 运行库
adb push $QNN_SDK_ROOT/lib/aarch64-android/libQnnHtp.so /data/local/tmp/qnn_libs/
adb push $QNN_SDK_ROOT/lib/aarch64-android/libQnnHtpV73Stub.so /data/local/tmp/qnn_libs/
adb push $QNN_SDK_ROOT/lib/hexagon-v73/unsigned/libQnnHtpV73Skel.so /data/local/tmp/qnn_libs/

# 配置环境
adb shell "export LD_LIBRARY_PATH=/data/local/tmp/qnn_libs:\$LD_LIBRARY_PATH"
```

### Step 6: 推理 + 性能调优

```
    
    
    
  # 基础推理测试
adb shell "cd /data/local/tmp && \
  qnn-net-run \
    --backend libQnnHtp.so \
    --model models/llama3_ctx.bin \
    --input_list input_list.txt \
    --output_dir ./output/ \
    --perf_profile burst \
    --profiling_level detailed"
```

Profiler 输出会告诉你:

- • 每层的执行时间 (找到瓶颈层)
- • NPU/GPU/CPU 的占比 (确认 Partitioning 合理)
- • 内存峰值使用量
- • DDR 带宽利用率

**性能基线** (骁龙 8 Gen 3, Llama 3 8B W4A16):

| 指标 | 数值 |
| --- | --- |
| Prefill (128 tokens) | ~180ms |
| Decode 速度 | ~25 tokens/s |
| 首 Token 延迟 | ~200ms |
| 内存占用 | ~4.2GB (含 KV Cache) |
| 功耗 | ~3W (NPU 单独) |

---

## 📊 DDR 带宽瓶颈分析

很多人以为端侧 AI 的瓶颈是算力 (TOPS 不够)。坦率的讲，骁龙 8 Gen 3 的 45 TOPS 对于 7B 模型是够用的。

真正的瓶颈是 **DDR 带宽**。

LLM decode 阶段，每生成一个 token 需要读取全部权重一遍:

```
    
    
    
  7B INT4 权重: ~3.5GB
目标 25 tok/s: 3.5GB × 25 = 87.5 GB/s 理论需求

LPDDR5x 4266MHz 实际带宽: ~50 GB/s (理论68.2, 实际利用率~75%)

87.5 / 50 = 1.75 → 带宽不够!
```

为什么实际能跑到 25 tok/s？因为 QNN 做了几个优化:

1. 1. **权重分块加载** — 不是每个 token 都读全部权重，而是按 layer 分块，配合 DMA 预取流水线
2. 2. **KV Cache 压缩** — GQA (Grouped Query Attention) 减少 KV Cache 带宽需求
3. 3. **INT4 packing** — 两个 4-bit 权重打包成一个字节，减少实际传输量

> 💡 这就是为什么骁龙 8 Elite 的 NPU 算力翻倍到 80 TOPS，但 decode 速度只快了 ~30% 而不是 100% — 因为瓶颈在带宽不在算力。LPDDR5x 没变，带宽天花板还在那。

---

## 🔧 进阶: 多模型并发的 NPU 资源管理

到目前为止，你已经能把一个模型跑在 NPU 上了。但实际产品场景不可能只有一个模型。

比如端侧 Voice Agent: ASR (语音识别) + LLM (大模型) + TTS (语音合成)，三个模型同时跑。

问题来了 — QNN 的 HTP 后端 **不支持多进程并发**。每个进程独占一个 HTP Session，开三个进程就 Session 冲突。

解决方案: 我们设计了一个 **用户态 NPU 资源管理器 (NPU RM)**:

![](高通QNN全景拆解3：从模型量化到多模型并发的完整部署实战_img_02.png)

核心思想: 客户端不直接碰 NPU，一切通过 Singleton Daemon 调度。

### 5 大模块

**Job Scheduler** — P0-P3 四级优先级调度。ASR 是 P0 实时 (< 100ms)，LLM 是 P1 吞吐 (< 50ms/tok)，TTS 是 P2 尽力 (< 200ms 首包)。P0 到达时协作式抢占 P1 — 等当前 token decode 完再让出，不暴力 kill。

为什么是协作式？因为 HTP 执行中被强制中断会导致硬件状态不一致，恢复成本远高于等一个 token (~40ms)。跟 Linux CFS 里 RT 调度类抢占 FAIR 调度类是同一个设计。

**Model Manager** — 模型生命周期管理 + Context Binary 缓存。热模型常驻内存，冷模型 LRU 换出。

**Memory Pool** — DMA-BUF Slab 内存池。Slab 分 5 级 (4KB-512MB+)，预分配避免运行时 alloc/free 抖动。内存池命中率 > **95%** 时，模型切换延迟从 15-50ms 降到 < **1ms**。

客户端通过 Unix Socket 的 **SCM_RIGHTS** 机制接收 DMA-BUF fd，mmap 后直接读写共享内存。全程零拷贝。

**Power Manager** — DCVS 动态调频 + 功耗预算制。3 并发模型功耗: ASR **0.8W** + LLM **3.0W** + TTS **0.6W** = **4.4W**，在 5W 预算内。超预算时降低低优先级模型的 HTP 频率。

**Health Monitor** — HTP 崩溃检测 + 自动恢复。每 500ms 心跳检测，3 次超时判定崩溃。恢复流程: 重建 Session → 从 Context Binary 恢复模型 → 重放任务，目标 < **2 秒**。

> **反直觉**: HTP 崩溃的主要原因不是硬件故障，而是 SMMU page fault — 某个 DMA-BUF 在 NPU 还在读的时候被客户端释放了。根因是内存生命周期管理 bug。

### OS 内核同构

| NPU RM 模块 | OS 内核对应 | 同构点 |
| --- | --- | --- |
| Job Scheduler (P0-P3) | CFS + RT 调度类 | 优先级队列 + 协作式抢占 |
| Memory Pool (Slab) | kmem_cache (Slab Allocator) | 固定尺寸对象池化 |
| Power Manager (DCVS) | CPUFreq Governor (schedutil) | 负载感知 DVFS |
| Health Monitor | Watchdog + kexec | 心跳 + 快速状态恢复 |

我们做的事情就是在用户态重新实现了一个 NPU 的「微内核」。这不是过度设计 — QNN SDK 不提供多进程调度、不提供内存池、不提供崩溃恢复，这些基础设施都得自己建。

---

## 🎯 系列总结

三篇文章覆盖了高通 QNN 从全景到落地的完整路径:

| 篇目 | 核心内容 | 关键收获 |
| --- | --- | --- |
| 第一篇 | 6 层软件栈 + 三大后端 | 理解 QNN 在整个 AI 栈中的位置 |
| 第二篇 | HTP 微架构 + FastRPC | 理解性能瓶颈在哪 |
| 第三篇 | 6 步部署 + 量化 + 资源管理 | 知道怎么把模型跑起来 |

端侧 AI 的软件架构没什么「新」东西 — 脉动阵列来自 TPU，零拷贝来自 Binder，调度器来自 CFS，Slab 来自内核内存管理。但把这些经典设计放到正确的位置、解决正确的问题，就是好的架构。

NPU 生态还很年轻。GPU 用了 20 年才有了成熟的 CUDA 生态，NPU 这条路才刚开始。

---

以上，既然看到这里了，整个系列就结束了。如果你正在做端侧 AI 产品，这三篇应该能帮你少踩不少坑。

> 系列目录:1. ✅ QNN 全景 — 软件栈分层 + 三大后端2. ✅ QNN 内核 — HTP 微架构 + FastRPC 零拷贝3. ✅ **部署实战** — 6 步上机 + 量化选型 + 多模型并发 (本篇)

![](高通QNN全景拆解3：从模型量化到多模型并发的完整部署实战_img_03.png)