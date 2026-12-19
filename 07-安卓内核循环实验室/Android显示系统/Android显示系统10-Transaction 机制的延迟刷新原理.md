原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484435&idx=1&sn=631272f9cd59f0326ded4ee62868a2a1&chksm=c3d6b156f4a1384040bb439cbc28a38b88137d4b427388c192318469a20480ba0a273064202c

# Android显示系统10-Transaction 机制的延迟刷新原理

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-11-09 00:00

![封面图](Android显示系统10-Transaction_机制的延迟刷新原理_img_04.jpg)


## 1. 总体概览

Android 图形系统中，应用通过 `SurfaceControl.Transaction` 修改图层属性（位置、大小、层级等），这些修改不会立即生效，而是在下一个 VSync 信号到达时统一处理。这种设计保证了多个属性修改的原子性，并与显示刷新节奏同步，避免画面撕裂。

本文以"应用调用 `setPosition()` 修改图层位置"为例，追踪从 Java 层到 SurfaceFlinger 的完整调用链，说明 Transaction 机制如何批量收集、跨进程传输、延迟到 VSync 时统一应用。

本章引用的源码：

1. `frameworks/base/core/java/android/view/SurfaceControl.java:3116-3408`（Transaction 类定义）
2. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:1140-1219`（Transaction::apply）
3. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5359-5510`（setTransactionState 排队事务）
4. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:2845-2954`（commit 在 VSync 时处理）

### 本章术语说明

> **Transaction**：事务，批量提交图层属性修改的容器**VSync**：垂直同步信号，显示器刷新的节拍，SurfaceFlinger 在此时刻统一处理排队的Transaction**SurfaceControl**：应用进程持有的图层控制句柄，通过它与 SurfaceFlinger 中的 Layer 通信**RequestedLayerState**：SurfaceFlinger 中存储的图层请求状态，Transaction 的修改最终合并到这里

## 2. 总体架构

![](Android显示系统10-Transaction_机制的延迟刷新原理_img_01.png)

Transaction 机制跨越三个进程边界：应用进程、SurfaceFlinger 进程、以及它们之间的 Binder 通信通道。总体框图以进程分组为基础，展示组件分布和调用流程。

图中组件按进程分组：

**应用进程**

- `应用`：调用入口，发起 setPosition 和 apply 调用
- `SurfaceControl.Transaction`：Java 层事务容器，收集属性修改
- `JNI`：Java 与 Native 层的桥梁，调用 nativeSetPosition 和 nativeApplyTransaction
- `SurfaceComposerClient`：Native 层封装，通过 Binder 发送事务到 SurfaceFlinger

**SurfaceFlinger 进程**

- `Client`：Binder 服务端，接收应用进程的事务请求
- `SurfaceFlinger`：核心服务，负责事务排队和调度
- `TransactionHandler`：事务队列管理器，缓存待处理的事务

跨进程边界：路径 7 是 Binder 调用，从应用进程跨越到 SurfaceFlinger 进程。

**路径说明**：

1. **setPosition**：应用调用 `SurfaceControl.Transaction.setPosition()`，传入 SurfaceControl 实例和目标坐标
2. **nativeSetPos**：`setPosition()` 内部通过 JNI 调用 `nativeSetPosition()`
3. **layer_state**：JNI 层将位置修改存储在 `layer_state_t.position` 字段中，此时修改仅在本地
4. **apply**：应用调用 `Transaction.apply()`，触发事务提交
5. **nativeApplyTx**：`apply()` 通过 JNI 调用 `nativeApplyTransaction()`
6. **Tx::apply**：JNI 层调用 `SurfaceComposerClient::Transaction::apply()`
7. **setTxState [Binder]**：`Transaction::apply()` 通过 Binder 调用 `setTransactionState()`，跨进程发送到 SurfaceFlinger
8. **setTxState**：SurfaceFlinger 进程中的 `Client` 接收 Binder 调用，转发给 `SurfaceFlinger::setTransactionState()`
9. **queueTx**：`SurfaceFlinger::setTransactionState()` 将事务入队到 `TransactionHandler`，等待 VSync

本章引用的源码：

1. `frameworks/base/core/java/android/view/SurfaceControl.java:3116`（Transaction 类）
2. `frameworks/base/core/jni/android_view_SurfaceControl.cpp:574`（JNI 层 apply）
3. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:1140`（Binder 客户端）
4. `frameworks/native/services/surfaceflinger/Client.cpp:52`（Binder 服务端）
5. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5359`（事务排队）
6. `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.cpp:175`（事务应用）

### 本章术语说明

> **Binder**：Android 进程间通信机制，应用进程通过 Binder 调用 SurfaceFlinger 进程中的服务**JNI**：Java Native Interface，Java 代码调用 C++ 代码的桥梁

## 3. 设计思想

Transaction 机制的核心设计目标是**原子性**和**同步性**。

**原子性**：应用可能在一个帧内多次修改图层属性（先改位置，再改大小，最后改层级），如果每次修改都立即生效，中间状态可能被渲染引擎捕捉到，导致画面闪烁或不一致。Transaction 将多个修改打包成一个原子操作，要么全部生效，要么全部不生效。

**同步性**：显示器的刷新有固定节奏（VSync 信号，通常 60Hz 或 120Hz）。如果属性修改随时生效，可能落在两次 VSync 之间，导致当前帧已经渲染了一半才发现属性变了。Transaction 将所有修改延迟到下一个 VSync 时刻统一处理，确保每次渲染都使用完整的状态。

**设计取舍**：

1. **延迟换一致性**：修改不会立即生效，而是等待下一个 VSync。代价是最大 16.67ms（60Hz）或 8.33ms（120Hz）的延迟，换来的是画面一致性。
2. **批量换效率**：多个修改合并成一次 Binder 调用，减少跨进程通信开销。
3. **队列换秩序**：TransactionHandler 维护一个队列，按提交顺序处理事务，避免并发冲突。

本章引用的源码：

1. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:1140-1219`（Transaction::apply 批量提交）
2. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5359-5510`（queueTransaction 队列管理）
3. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:2950-2954`（VSync 时统一处理）

## 4. 关键对象

### SurfaceControl.Transaction

Java 层的事务容器。应用通过 `new SurfaceControl.Transaction()` 创建实例，调用 `setPosition()`、`setLayer()`、`setSize()` 等方法修改属性。这些方法内部通过 JNI 调用 native 层，将修改存储在 native 的 `SurfaceComposerClient::Transaction` 对象中。调用 `apply()` 方法时，Transaction 将所有修改打包，通过 Binder 发送到 SurfaceFlinger。

### SurfaceComposerClient::Transaction

Native 层的事务实现。它维护一个 `layer_state_t` 数组，每个元素记录一个图层的属性修改。`apply()` 方法调用 `sf->setTransactionState()`，将事务状态通过 Binder 发送。发送完成后，调用 `clear()` 清空本地状态，准备下一次事务。

### Client

SurfaceFlinger 进程中的 Binder 服务端。每个应用进程对应一个 Client 实例。Client 接收 `setTransactionState()` 调用，将事务转发给 SurfaceFlinger 主线程处理。

### TransactionHandler

SurfaceFlinger 中的事务队列管理器。它维护一个无锁队列（lockless queue），应用进程的 Binder 调用可以随时将事务入队。SurfaceFlinger 主线程在 VSync 信号到达时，调用 `flushTransactions()` 一次性取出所有排队的事务。

### LayerLifecycleManager

图层生命周期管理器。它维护所有图层的 `RequestedLayerState`。`applyTransactions()` 方法遍历事务列表，将每个事务的修改合并到对应图层的请求状态中。合并完成后，调用 `commitChanges()` 触发后续处理（如通知合成引擎重新计算）。

### RequestedLayerState

图层的请求状态存储。它包含图层的所有属性（位置、大小、层级、透明度等）和一个 `changes` 标记位，记录哪些属性被修改过。`merge()` 方法将事务中的修改应用到对应字段，并更新 `changes` 标记。

本章引用的源码：

1. `frameworks/base/core/java/android/view/SurfaceControl.java:3116-3408`（Transaction 类）
2. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:1140-1219`（native Transaction）
3. `frameworks/native/services/surfaceflinger/Client.cpp:52-61`（Client）
4. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5359-5510`（TransactionHandler）
5. `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.cpp:175-274`（LayerLifecycleManager）
6. `frameworks/native/services/surfaceflinger/FrontEnd/RequestedLayerState.h`（RequestedLayerState）

## 5. 调用流

### 5.1 事务提交阶段

应用调用 `setPosition()` 修改图层位置，到事务进入 SurfaceFlinger 队列的过程。

![image](Android显示系统10-Transaction_机制的延迟刷新原理_img_02.png)

image

**路径 1**：应用调用 `SurfaceControl.Transaction.setPosition(sc, x, y)`，传入 SurfaceControl 实例和目标坐标。边界：应用进程内调用。

**路径 2**：`setPosition()` 内部调用 JNI 方法 `nativeSetPosition()`。边界：Java → JNI 跨语言调用。

**路径 3**：JNI 层调用 `SurfaceComposerClient::Transaction` 的 native 方法，将位置修改存储在 `layer_state_t.position` 字段中。此时修改只在本地，尚未发送到 SurfaceFlinger。边界：应用进程内调用。

**路径 4**：应用调用 `Transaction.apply()`，触发事务提交。边界：应用进程内调用。

**路径 5**：`apply()` 通过 JNI 调用 `nativeApplyTransaction()`。边界：Java → JNI 跨语言调用。

**路径 6**：JNI 层调用 `SurfaceComposerClient::Transaction::apply()`。边界：应用进程内调用。

**路径 7**：`Transaction::apply()` 调用 `sf->setTransactionState()`，通过 Binder 将事务状态发送到 SurfaceFlinger 进程。边界：跨进程 Binder 调用（应用进程 → SurfaceFlinger 进程）。

**路径 8**：SurfaceFlinger 进程中的 `Client` 接收 Binder 调用，转发给 `SurfaceFlinger::setTransactionState()`。边界：SurfaceFlinger 进程内调用。

**路径 9**：`SurfaceFlinger::setTransactionState()` 将事务打包成 `QueuedTransactionState`，调用 `mTransactionHandler.queueTransaction()` 入队。事务进入队列，等待下一个 VSync 信号。边界：SurfaceFlinger 进程内调用。

本章引用的源码：

1. `frameworks/base/core/java/android/view/SurfaceControl.java:3195-3201`（setPosition）
2. `frameworks/base/core/jni/android_view_SurfaceControl.cpp:540-545`（nativeSetPosition）
3. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:932-938`（native layer_state_t 修改）
4. `frameworks/base/core/jni/android_view_SurfaceControl.cpp:574-578`（nativeApplyTransaction）
5. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:1140-1219`（Transaction::apply）
6. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:1195`（Binder 调用 setTransactionState）
7. `frameworks/native/services/surfaceflinger/Client.cpp:175-180`（Client 接收）
8. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5359-5510`（setTransactionState 排队）

### 5.2 事务处理阶段

VSync 信号到达时，SurfaceFlinger 从队列中取出事务并应用到图层状态的过程。

![image](Android显示系统10-Transaction_机制的延迟刷新原理_img_03.png)

image

**路径 1**：VSync 信号到达，SurfaceFlinger 主线程的 `commit()` 方法被调用。边界：SurfaceFlinger 主线程。

**路径 2**：`commit()` 调用 `mTransactionHandler.flushTransactions()`，从队列中取出所有排队的事务。边界：SurfaceFlinger 进程内调用。

**路径 3**：`TransactionHandler` 返回事务列表。此时队列为空，准备接收下一批事务。边界：SurfaceFlinger 进程内调用。

**路径 4**：`commit()` 调用 `mLayerLifecycleManager.applyTransactions(transactions)`，将事务应用到图层状态。边界：SurfaceFlinger 进程内调用。

**路径 5**：`applyTransactions()` 遍历每个事务，对每个事务中的每个图层状态调用 `RequestedLayerState::merge()`。`merge()` 方法将事务中的位置修改（`layer_state_t.position`）复制到 `RequestedLayerState.position`，并设置 `changes` 标记位，记录哪些属性被修改。边界：SurfaceFlinger 进程内调用。

**路径 6**：所有事务应用完成后，`LayerLifecycleManager::commitChanges()` 被调用，触发后续处理（如通知合成引擎重新计算图层树）。边界：SurfaceFlinger 进程内调用。

本章引用的源码：

1. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:2845-2954`（commit 方法）
2. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:2680`（flushTransactions）
3. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:2697`（applyTransactions 调用）
4. `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.cpp:175-274`（applyTransactions 实现）
5. `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.cpp:211`（merge 调用）
6. `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.cpp:827-850`（commitChanges）

## 6. 典型场景：位置修改的延迟生效过程

以应用调用 `setPosition()` 修改图层位置为例，说明整个延迟生效的过程。

**场景描述**：应用希望将一个按钮图层从 (100, 100) 移动到 (200, 200)。

**执行步骤**：

1. 应用创建 `SurfaceControl.Transaction` 实例
2. 调用 `transaction.setPosition(buttonSurface, 200, 200)`
3. 调用 `transaction.apply()`

**为什么不立即刷新**：

- **步骤 2 只存储修改**：`setPosition()` 内部调用 `nativeSetPosition()`，将新位置存储在 native 层的 `layer_state_t.position` 字段中。此时修改只在应用进程的内存中，SurfaceFlinger 完全不知道。
- **步骤 3 发送但不立即处理**：`apply()` 将修改打包通过 Binder 发送到 SurfaceFlinger，SurfaceFlinger 将事务放入队列。但 SurfaceFlinger 不会立即处理队列，而是等待下一个 VSync 信号。
- **VSync 时才应用**：当 VSync 信号到达时（可能在 0-16.67ms 之后），SurfaceFlinger 才从队列中取出事务，调用 `RequestedLayerState::merge()` 将新位置应用到图层状态。
- **下一次渲染才生效**：位置修改应用后，SurfaceFlinger 的合成引擎在下一次合成时才会使用新位置渲染画面。

**时间线示例**（假设 60Hz 刷新率）：

```
时间 0ms:    应用调用 setPosition(200, 200)
时间 0.5ms:  apply() 发送 Binder 调用
时间 1ms:    SurfaceFlinger 收到事务，放入队列
时间 2ms:    VSync 信号到达
时间 2.5ms:  SurfaceFlinger 处理队列，应用位置修改
时间 3ms:    合成引擎使用新位置渲染
时间 16.67ms: 下一帧显示，用户看到按钮移动到新位置
```

**总延迟**：从调用 `setPosition()` 到用户看到变化，最大延迟约 16.67ms（一帧的时间），平均延迟约 8ms。

本章引用的源码：

1. `frameworks/base/core/java/android/view/SurfaceControl.java:3195-3201`（setPosition）
2. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:1140-1219`（apply 发送）
3. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5359-5510`（queueTransaction 排队）
4. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:2950-2954`（VSync 时处理）
5. `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.cpp:211`（merge 应用修改）

## 7. 总结

Transaction 机制通过**批量收集**、**跨进程传输**、**队列缓存**、**VSync 同步处理**四个阶段，实现了图层属性修改的原子性和同步性。

**主链路**：应用调用 `setPosition()`，JNI 存储到 native Transaction，`apply()` 通过 Binder 发送，SurfaceFlinger 排队到 TransactionHandler，VSync 时 `flushTransactions()` 取出，`LayerLifecycleManager::applyTransactions()` 应用到 `RequestedLayerState`，`commitChanges()` 触发后续合成。

**为什么修改位置不会立即刷新**：因为 Transaction 设计为延迟到下一个 VSync 时刻统一处理，而不是收到就立即生效。这种设计牺牲了最大 16.67ms 的延迟，换来了多个修改的原子性和与显示刷新的同步性，避免了画面撕裂和中间状态闪烁。

**待验证问题**：

1. 如果应用连续调用多次 `apply()`，事务队列是否会累积？需要查看 TransactionHandler 的队列大小限制。
2. 同步事务（`apply(true)`）和异步事务（`apply(false)`）的处理路径是否有差异？需要追踪 `synchronous` 参数的影响。
3. 如果 VSync 信号丢失或延迟，事务处理是否会堆积？需要查看 SurfaceFlinger 的容错机制。
