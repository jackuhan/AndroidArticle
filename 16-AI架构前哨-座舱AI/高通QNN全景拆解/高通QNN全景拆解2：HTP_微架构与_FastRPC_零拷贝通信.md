原文地址：https://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247483942&idx=1&sn=5303770ca10f875aa9dae588735e7e92&chksm=f5ac48dbff43d56c53edf60719428a368dbc6dde470c6e9188d00b99d1206a74ba44ab3d4da8

# 高通QNN全景拆解2：HTP 微架构与 FastRPC 零拷贝通信

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-04-28 18:55

![封面图](高通QNN全景拆解2：HTP_微架构与_FastRPC_零拷贝通信_img_04.jpg)


这是「高通 QNN 端侧 AI 部署全解析」系列的第二篇。

上一篇我们看了 QNN 的 6 层软件栈全景。今天深入到最关键的两个部分 — Hexagon HTP 微架构和 FastRPC 零拷贝通信。

为什么这两个最关键？

因为 HTP 决定了你的模型「能跑多快」，FastRPC 决定了数据「搬运要多久」。很多人优化推理性能只盯着量化精度和算子融合，忽略了数据通路的开销。我见过不少案例，模型计算只要 20ms，但数据搬运要 50ms — 瓶颈根本不在计算上。

---

先看全局:

![](高通QNN全景拆解2：HTP_微架构与_FastRPC_零拷贝通信_img_01.png)

Hexagon Tensor Processor 不是一个简单的矩阵乘法器。它包含四种计算单元，各司其职:

### Tensor Core — 脉动阵列

这是 HTP 的主力引擎。架构是 **Systolic Array (脉动阵列)** — 跟 Google TPU 的设计思路一样。

脉动阵列的工作方式: 权重从左侧流入，激活值从上方流入，每个 MAC 单元做一次乘累加，部分和向右传递。整个阵列像波浪一样「脉动」前进，所以叫 Systolic。

关键指标:

```
骁龙 8 Gen 3 (SM8650):
  MAC 单元数: ~4096
  时钟频率: ~5.5 GHz (脉冲时钟)
  峰值算力: 45 TOPS (INT8) / 90 TOPS (INT4)

骁龙 8 Elite (SM8750):
  MAC 单元数: ~8192 (翻倍)
  峰值算力: 80 TOPS (INT8) / 160 TOPS (INT4)
```

TOPS 怎么算的？

```
TOPS = MAC数 × 频率 × 2(乘+加) ÷ 10¹²
8 Gen 3: 4096 × 5.5G × 2 ≈ 45T
INT4 模式通过 packing 翻倍 → 90 TOPS
```

支持的精度: INT4、INT8、FP16 混合精度。W4A16 (4bit 权重 + 16bit 激活) 是当前 LLM 部署的最佳平衡点 — 精度损失 < 2%，模型体积缩小到原来的 1/4。

### HVX — 1024-bit SIMD 向量引擎

HVX (Hexagon Vector eXtensions) 是一个 **1024-bit 宽** 的 SIMD 向量处理单元。

1024-bit 有多宽？一个周期能处理:

- • **128** 个 INT8 元素
- • **64** 个 FP16 元素
- • **32** 个 FP32 元素

HVX 负责的工作: 激活函数 (ReLU、GELU、SiLU、Swish)、LayerNorm、Softmax、元素级运算 (add/mul/div)。

这些算子不适合脉动阵列 (它只擅长矩阵乘法)，但 SIMD 引擎处理起来非常高效。

> 💡 HVX 1024-bit 跟 ARM 的 SVE2 (128-2048 bit 可变) 和 Intel 的 AVX-512 (512 bit) 是同一类东西 — 都是通过加宽 SIMD 通道来提升向量运算吞吐。

### DMA Engine — 数据搬运引擎

DMA Engine 是「隐形英雄」。它负责在 L2 SRAM (VTCM) 和 LPDDR DRAM 之间搬运数据。

为什么需要专门的搬运引擎？因为 DRAM 访问延迟是 SRAM 的 **20 倍** (100 cycles vs 5 cycles)。如果 Tensor Core 每次都直接读 DRAM，大部分时间都在等数据。

DMA Engine 的核心能力是 **预取 (Prefetch)** — 在 Tensor Core 计算当前层的时候，DMA 已经在后台把下一层的权重从 DRAM 搬到 SRAM 了。

### Scalar Core — 控制逻辑

标量处理器，做任务调度、循环控制、分支判断。相当于整个 HTP 的「指挥官」。

### 三级流水线协同

这四个单元的协同方式是 HTP 性能的关键:

```
时间线:
  T1: DMA 预取 Layer N+1 权重 | Tensor 计算 Layer N | HVX 后处理 Layer N-1
  T2: DMA 预取 Layer N+2 权重 | Tensor 计算 Layer N+1 | HVX 后处理 Layer N
  T3: DMA 预取 Layer N+3 权重 | Tensor 计算 Layer N+2 | HVX 后处理 Layer N+1
```

三级流水线，每个时刻三个单元都在工作。理想情况下硬件利用率接近 100%。

实际情况当然不会这么理想。当 DMA 带宽成为瓶颈 (比如 7B 模型的 prefill 阶段)，Tensor Core 就得等数据。这就是为什么 LPDDR5x 的带宽 (**68.2 GB/s**) 对端侧 AI 这么重要。

### 存储层级: 从 SRAM 到 DRAM

HTP 的存储层级对性能影响巨大:

| 存储层级 | 容量 | 延迟 | 用途 |
| --- | --- | --- | --- |
| L1 TCM | ~256KB | 1 cycle | 当前计算块的权重和激活 |
| L2 SRAM (VTCM) | 2-8MB | ~5 cycles | 预取的下一层权重 |
| LPDDR5x DRAM | 8-16GB | ~100 cycles | 模型全量权重 |
| UFS 4.0 | 128-512GB | ~ms 级 | 模型持久化存储 |

DMA Engine 的核心工作就是在这四级存储之间做智能搬运。7B INT4 模型权重 ~3.5GB，远超 SRAM 容量，必须分块加载。DMA 的预取策略直接影响 Tensor Core 的忙闲比。

> **反直觉**: 7B 模型 decode 阶段的带宽需求只有 ~3.5 GB/s (权重读取)，仅占 LPDDR5x 理论带宽的 **5%**。真正吃带宽的是 prefill 阶段 — 同时读权重 + 读/写 KV Cache + 激活值传递，实际带宽需求可达 **30-40 GB/s**。

---

## 🔌 FastRPC: 跨域零拷贝通信

现在来看第二个关键设计 — 数据怎么从 CPU 到 NPU。

Hexagon 处理器跑的是自己的实时操作系统 **QuRT**，跟 ARM 上的 Linux/Android 完全隔离。两个处理器有各自独立的地址空间、独立的 MMU、独立的安全域。

那 CPU 上的应用怎么把数据给 NPU？答案是 **FastRPC + 共享内存**。

![](高通QNN全景拆解2：HTP_微架构与_FastRPC_零拷贝通信_img_02.png)

### 完整通信路径

从应用到 HTP 的完整链路:

```
1. 应用 (User Space)
   └── mmap DMA-BUF fd → 获取共享内存虚拟地址
   └── 写入输入数据到共享内存

2. libcdsprpc.so (UMD)
   └── 封装 RPC 调用 (函数ID + 参数地址)
   └── ioctl(/dev/adsprpc-smd)

3. fastrpc.ko (KMD)
   └── 配置 SMMU 映射 (ARM VA → IOVA → PA)
   └── 通过 SMD 通道发命令给 Hexagon

4. Hexagon QuRT
   └── FastRPC Server 收到命令
   └── SMMU 映射同一块物理内存到 Hexagon 地址空间
   └── HTP 直接读共享内存执行推理

5. 返回路径
   └── HTP 把结果写到共享内存
   └── FastRPC 返回完成信号
   └── 应用从 mmap 的地址直接读结果
```

核心思想: **只传地址，不传数据**。CPU 和 Hexagon 通过 SMMU 映射到同一块物理内存，全程 **零次数据拷贝**。

### 零拷贝的关键 — DMA-BUF + SMMU

```
// 1. 分配 DMA-BUF (物理连续内存)
int dma_fd = ioctl(heap_fd, DMA_HEAP_IOCTL_ALLOC, &alloc);

// 2. CPU 端 mmap
void* cpu_ptr = mmap(NULL, size, PROT_READ|PROT_WRITE,
                     MAP_SHARED, dma_fd, 0);

// 3. 注册到 FastRPC (让 Hexagon 也能看到)
fastrpc_mmap(dma_fd, size, &hexagon_va);

// 现在 cpu_ptr 和 hexagon_va 指向同一块物理内存
// CPU 写: memcpy(cpu_ptr, input_data, size);
// Hexagon 读: 直接从 hexagon_va 读
```

这个设计跟 Android Binder 的 mmap 机制是同一个思想:

| FastRPC | Android Binder |
| --- | --- |
| DMA-BUF fd | Binder mmap fd |
| SMMU 映射 | 内核 mmap 映射 |
| ARM ↔ Hexagon | 进程 A ↔ 进程 B |
| 传地址不传数据 | 一次拷贝 (kernel → target) |

唯一的区别: Binder 还需要一次从用户空间到内核空间的拷贝，FastRPC 真正做到了零拷贝 (因为 DMA-BUF 本身就在内核分配的)。

### FastRPC 的隐藏成本

零拷贝不等于零开销。FastRPC 一次调用的固定开销:

- • SMMU TLB 查找: ~1-2us
- • RPC 信号传递 (SMD channel): ~5-10us
- • Hexagon 唤醒 (如果处于低功耗): ~50-100us

也就是说，即使数据零拷贝，一次 RPC 调用也有 **10-100us** 的固定开销。这就是为什么 QNN 要尽量把整个子图一次性发给 Hexagon (而不是逐算子发) — 减少 RPC 调用次数就是减少累积的固定开销。一个 Transformer block 可能包含 50+ 算子，如果逐算子发就是 50 次 RPC (5ms+)，融合成一个子图就是 1 次 RPC (~50us)。差 100 倍。

### 零拷贝的性能影响

对于 LLM 推理: 一个 7B INT4 模型的权重约 **3.5GB**。如果每次推理都要拷贝权重:

```
3.5GB ÷ 4GB/s (DDR 实际带宽) ≈ 875ms per copy
```

光搬数据就将近 1 秒。零拷贝把这个开销降到了 **0** — 权重常驻在共享内存里，只要加载一次就行。

---

## 🧩 Graph Partitioning: 一个模型，多个后端

QNN Runtime 最核心的能力是 **自动子图分区**。

为什么要分区？因为不是所有算子 NPU 都支持。比如 Transformer 里的 MatMul、Conv 这些规则算子 NPU 很快，但自定义算子、动态 shape 操作就得 fallback。

分区 4 步:

**Step 1: 算子兼容性检查** — 遍历计算图，标记每个算子在各后端的支持情况

**Step 2: 连通子图聚合** — 把连续 NPU 支持的算子合并成一个子图，减少跨后端切换。跨后端切换有开销 — 数据格式转换 + 同步等待，通常 **2-5ms/次**

**Step 3: 边界格式转换** — NPU→CPU 的边界插入 INT8→FP32 转换节点

**Step 4: 拓扑排序执行** — 按依赖关系调度各子图

你可以用 **QnnSaver** 后端来调试分区结果:

```
// 使用 Saver 后端录制 API 调用序列
Qnn_BackendHandle_t saver;
QnnBackend_create(NULL, "libQnnSaver.so", NULL, &saver);
// 正常执行推理...
// Saver 会生成 .bin/.raw 文件，记录每个算子被路由到了哪个后端
```

录制结果告诉你: 哪些算子跑了 NPU、哪些 fallback 了、fallback 的原因是什么。这对性能调优非常有用。

---

## 🔑 Context Binary: 冷启动优化

QNN 的 `Graph_finalize` 会做完整的图编译 — 算子融合、内存规划、指令生成。7B 模型在 8 Gen 3 上大概 **3-15 秒**。

用户打开 App 等 10 秒才能开始对话？产品经理会杀人的。

**Context Binary** 是解药 — 把编译结果序列化到磁盘:

```
# 离线编译 Context Binary
qnn-context-binary-generator \
  --model llama3_8b_w4a16.dlc \
  --backend libQnnHtp.so \
  --output_dir ./cache/ \
  --binary_file llama3.bin
```

```
// 运行时从缓存加载 — 0.3-1s
QnnContext_createFromBinary(
    backend, device,
    binary_data, binary_size,
    &ctx, NULL
);
```

但要注意 — Context Binary 跟 **SoC 型号 + QNN SDK 版本** 绑定。骁龙 8 Gen 3 编译的缓存在 8 Elite 上不能用，SDK 升级后缓存也失效。

这跟 Android 的 dex2oat 完全同构: .dex → AOT 编译 → .oat 缓存，Android 版本升级后 .oat 失效要重新编译。

---

## 🎯 架构师视角

### UMD/KMD 分层的设计哲学

QNN 的驱动分为用户态 (UMD: libQnnHtp.so, libcdsprpc.so) 和内核态 (KMD: fastrpc.ko, msm_npu.ko)。

为什么这么分？

- • **UMD**: 图编译、算子调度、内存分配策略 — 这些逻辑复杂、迭代快，放在用户态方便 OTA 更新
- • **KMD**: 硬件访问、SMMU 配置、中断处理 — 这些需要内核权限且变化少，放在内核态保证安全

这跟 Android GPU 驱动的 UMD/KMD 分层完全一致 (Adreno UMD: libGLESv2.so / KMD: kgsl.ko)。

### 跨域连接

| QNN 组件 | 已有领域 | 同构关键点 |
| --- | --- | --- |
| HTP 脉动阵列 | Google TPU v1 Systolic Array | 固定数据流方向，最大化 MAC 利用率 |
| HVX 1024-bit SIMD | ARM SVE2 / Intel AVX-512 | 宽 SIMD 通道提升向量运算吞吐 |
| DMA 预取流水线 | CPU L1/L2 Prefetcher | 隐藏内存延迟的通用手段 |
| FastRPC 零拷贝 | Binder mmap / io_uring | 共享内存避免数据搬运 |
| Graph Partitioning | HWC 合成策略 | 硬件优先，逐级 fallback |
| Context Binary | dex2oat AOT 缓存 | 首次编译，后续快速恢复 |

---

以上，既然看到这里了，你应该对 QNN 的核心引擎有了深入理解 — HTP 的四大计算单元如何三级流水协同，FastRPC 如何实现零拷贝跨域通信，Graph Partitioning 如何自动做多后端路由。

下一篇是实战篇，从模型获取到 NPU 上机的 6 步完整流程，以及多模型并发的资源管理方案。

> 系列目录:1. ✅ QNN 全景 — 软件栈分层 + 三大后端2. ✅ **QNN 内核** — HTP 微架构 + FastRPC 零拷贝 (本篇)3. ⬜ 部署实战 — 6 步上机 + 量化选型 + 多模型并发

![](高通QNN全景拆解2：HTP_微架构与_FastRPC_零拷贝通信_img_03.png)