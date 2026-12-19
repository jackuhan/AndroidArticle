原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484420&idx=1&sn=2648156417eacadea8eb39cf1afd303c&chksm=c3d6b141f4a13857b253093844f8538639046c6f0a9a746a292bc47d9151d1202982ea942137

# Android显示系统9 - Layer 生命周期与 Window 对应关系

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-11-06 06:00

![封面图](Android显示系统9_-_Layer_生命周期与_Window_对应关系_img_06.jpg)


## 1. 总体概览

Layer 是 SurfaceFlinger 中的显示图层对象，每个 Window 在 SurfaceFlinger 中对应一个 Layer。Window 需要 Layer 来管理其显示属性（位置、大小、透明度、Z 序等），并通过 Layer 将渲染结果提交给 SurfaceFlinger 进行合成。

Layer 的核心价值在于统一显示资源管理和跨进程显示控制。Window 运行在应用进程中，不能直接操作显示硬件，需要通过 Layer 在 SurfaceFlinger 进程中建立代理对象，由 SurfaceFlinger 统一管理所有图层的合成和输出。

Layer 维护的核心数据包括图层的显示属性（位置、大小、裁剪区域、透明度）、图层状态（可见性、Z 序、父图层关系）、缓冲队列（GraphicBuffer）和合成类型（GPU 合成或 HWC 硬件合成）。

Layer 的上游依赖是应用进程中的 Window 和 SurfaceControl。Window 通过 SurfaceControl 的 Binder 接口调用 SurfaceFlinger 创建和管理 Layer。

Layer 的下游依赖是 SurfaceFlinger 的合成引擎和 HWC（Hardware Composer）。Layer 的缓冲和属性最终被合成引擎读取，经过 GPU 合成或 HWC 硬件合成后输出到显示屏。

本章术语说明：

> SurfaceControl：Java 层的显示控制对象，封装了 native Layer 的 Binder 代理，应用通过它设置图层的显示属性。Layer：SurfaceFlinger 中的 native 图层对象，持有图层的缓冲、属性和状态，是合成的基本单位。LayerLifecycleManager：SurfaceFlinger 中管理 Layer 生命周期的组件，负责 Layer 的创建、更新和销毁。

本章引用的源码：

1. `frameworks/base/services/core/java/com/android/server/wm/WindowContainer.java:184`（mSurfaceControl 字段）
2. `frameworks/base/core/jni/android_view_SurfaceControl.cpp:507-549`（nativeCreate JNI 方法）
3. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:2576-2602`（createSurfaceChecked）
4. `frameworks/native/services/surfaceflinger/Client.cpp:52-61`（Client::createSurface）
5. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5909-5961`（SurfaceFlinger::createLayer）
6. `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.h:38-125`（LayerLifecycleManager 类定义）

## 2. 总体架构

下图展示 Layer 在 Android 图形栈中的位置和核心组件。Layer 的生命周期跨越三个进程：应用进程（持有 SurfaceControl，发起 Layer 创建和管理请求）、SurfaceFlinger 进程（持有 Client 和 Layer，处理请求并管理图层生命周期）和 HWC 进程（硬件合成）。

![layer_lifecycle_arch](Android显示系统9_-_Layer_生命周期与_Window_对应关系_img_01.png)

layer_lifecycle_arch

图中组件按进程分组。应用进程分组内包含 SurfaceControl（显示控制对象，Java，内部持有 Binder 代理）一个组件。SurfaceFlinger 进程分组内包含 Client（应用连接代理，Binder 服务端）、SurfaceFlinger（合成服务主体，事务处理）、LayerLifecycleManager（生命周期管理核心，状态集合维护）、RequestedLayerState（Layer 请求状态，事务状态存储）、Layer（图层对象核心，缓冲·属性·状态）和 CompositionEngine（合成引擎，GPU·HWC 调度）六个组件。HWC 进程分组内包含 HWC HAL（硬件合成器，设备厂商实现）。

连线用颜色区分调用边界，灰色是进程内调用，蓝色是跨进程的 Binder 调用，绿色是跨进程的 HIDL/AIDL 调用（HWC HAL），珊瑚色是核心路径（Layer 创建和事务提交的主链路）。

应用进程侧的组件。SurfaceControl 是 Java 层的显示控制对象，内部持有 native SurfaceControl 的 Binder 代理（BpSurfaceComposerClient），应用通过它发起创建 Layer、设置显示属性、销毁 Layer 等请求，这些请求通过 Binder IPC 发送到 SurfaceFlinger 进程。

SurfaceFlinger 进程侧的六个组件按职责分组。Client 是应用连接代理，作为 Binder 服务端（BnSurfaceComposerClient）接收应用进程的 Binder 调用，并转发到 SurfaceFlinger 主线程处理。SurfaceFlinger 是合成服务的主体，负责 Layer 的创建和管理。LayerLifecycleManager 管理所有 Layer 的生命周期，维护 RequestedLayerState 集合。RequestedLayerState 存储 Layer 的请求状态（位置、大小、透明度等），是 Layer 在事务处理中的状态表示。Layer 是 native 图层对象，持有图层的缓冲和属性。CompositionEngine 管理合成流程，先查询 HWC 的硬件能力，再根据 HWC 的反馈分配哪些图层走 GPU 合成、哪些走 HWC 硬件合成。

图中的编号路径解释如下：

1. **路径 1，请求创建 Layer**。应用通过 SurfaceControl 的 Binder 接口调用 Client 的 `createSurface()`，发起 Layer 创建请求。边界：跨进程 Binder（应用进程 → SurfaceFlinger 进程）。
2. **路径 2，SurfaceFlinger 创建 Layer**。Client 调用 `mFlinger->createLayer()`，在 SurfaceFlinger 进程内创建 Layer 对象。边界：进程内调用（SurfaceFlinger 进程内）。
3. **路径 3，注册到生命周期管理器**。SurfaceFlinger 调用 `addClientLayer()`，将新创建的 Layer 添加到 LayerLifecycleManager 管理。边界：进程内调用。
4. **路径 4，创建请求状态**。LayerLifecycleManager 为 Layer 创建 RequestedLayerState，记录初始状态（位置、大小、透明度等）。边界：进程内调用。
5. **路径 5，设置 Layer 属性**。应用通过 SurfaceControl 的 Transaction 接口调用 Client 的 `setTransactionState()`，提交 Layer 属性变更。边界：跨进程 Binder。
6. **路径 6，转发事务状态**。Client 将事务状态转发到 SurfaceFlinger 主线程。边界：进程内调用。
7. **路径 7，应用事务**。SurfaceFlinger 主线程在 VSync 信号到达时调用 `commitTransactions()`，LayerLifecycleManager 调用 `applyTransactions()` 更新 Layer 状态。边界：进程内调用。
8. **路径 8，更新 Layer**。LayerLifecycleManager 调用 Layer 的 `commitChanges()`，将请求状态提交到 Layer 的当前状态。边界：进程内调用。
9. **路径 9，合成**。Layer 将缓冲和属性传递给 CompositionEngine，CompositionEngine 根据 HWC 的硬件能力反馈，分配哪些图层走 GPU 合成、哪些走 HWC 硬件合成。边界：进程内调用。
10. **路径 10，提交给 HWC**。CompositionEngine 调用 HWC HAL 的 `presentDisplay()`，将合成结果提交给硬件合成器。边界：跨进程 HIDL/AIDL（SurfaceFlinger 进程 → HWC 进程）。
11. **路径 11，请求销毁 Layer**。应用通过 SurfaceControl 的 `release()` 方法调用 Client 的 `destroySurface()`，发起 Layer 销毁请求。边界：跨进程 Binder。
12. **路径 12，LayerLifecycleManager 销毁 Layer**。LayerLifecycleManager 调用 `onHandlesDestroyed()`，标记 Layer 为待销毁状态，在下次事务提交时从管理集合中移除。边界：进程内调用。

路径 1 到 4 构成 Layer 的创建流程，路径 5 到 10 构成 Layer 的属性更新和合成流程，路径 11 到 12 构成 Layer 的销毁流程。其中路径 1、5、11 是应用进程与 SurfaceFlinger 进程之间的 Binder 调用（SurfaceControl → Client），分别用于创建、属性更新和销毁 Layer。

本章术语说明：

> Transaction：应用提交给 SurfaceFlinger 的一组图层状态变更，包含缓冲、位置、大小、透明度等属性，一次 Binder 调用原子生效。LayerHandle：Layer 的句柄，应用进程通过它引用 SurfaceFlinger 进程中的 Layer 对象，底层是 Binder 对象。RequestedLayerState：Layer 的请求状态，存储应用通过 Transaction 提交的图层属性，是 Layer 在事务处理中的状态表示。

本章引用的源码：

1. `frameworks/base/services/core/java/com/android/server/wm/WindowContainer.java:687-694`（createSurfaceControl）
2. `frameworks/base/core/jni/android_view_SurfaceControl.cpp:507-549`（nativeCreate）
3. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:2576-2602`（createSurfaceChecked）
4. `frameworks/native/services/surfaceflinger/Client.cpp:52-61`（Client::createSurface）
5. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5909-5961`（SurfaceFlinger::createLayer）
6. `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.h:41-64`（addLayers, applyTransactions, commitChanges）
7. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5359`（setTransactionState）
8. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:2845`（commit）

## 3. 设计思想

Window 对应 Layer 的设计决策基于三个核心需求：跨进程显示控制、统一合成管理和安全隔离。

**跨进程显示控制**。Window 运行在应用进程中，不能直接操作显示硬件。Layer 作为 SurfaceFlinger 进程中的代理对象，接收应用的显示属性设置请求，由 SurfaceFlinger 统一管理所有图层的合成和输出。这种设计使得应用只需关心自己的窗口属性，不需要了解显示硬件的细节。

**统一合成管理**。多个应用的窗口需要合成为一帧图像输出到显示屏。Layer 提供统一的接口，SurfaceFlinger 通过 Layer 收集所有窗口的缓冲和属性，CompositionEngine 先查询 HWC 的硬件能力（如支持的图层数量、格式、分辨率等），再根据 HWC 的反馈分配哪些图层走 GPU 合成、哪些走 HWC 硬件合成，保证最终画面一致且高效。如果没有 Layer 抽象，每个应用直接操作显示硬件，合成决策将分散在各个应用中，无法保证全局最优。

**安全隔离**。应用不能直接访问显示硬件，所有显示操作必须通过 SurfaceFlinger 的 Binder 接口。Layer 作为 Binder 对象，受到 SELinux 策略保护，只有 SurfaceFlinger 能访问显示硬件。这种设计防止应用绕过系统直接操作显示设备，避免画面冲突和安全风险。

Layer 的生命周期管理采用引用计数和事务提交相结合的方式。应用进程持有 LayerHandle（Binder 对象），通过引用计数管理 Layer 的生命周期。当所有 Handle 被释放且 Layer 没有父图层时，LayerLifecycleManager 在下次事务提交时销毁 Layer。这种设计保证 Layer 的销毁时机与事务处理同步，避免在合成过程中 Layer 被意外释放。

Layer 的状态管理采用 RequestedLayerState 和 Layer 分离的设计。RequestedLayerState 存储应用请求的状态，Layer 存储实际生效的状态。事务处理时，RequestedLayerState 合并到 Layer，保证状态变更的原子性和一致性。这种设计支持批量状态更新，减少合成引擎的状态切换开销。

本章引用的源码：

1. `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.h:24-33`（Layer 生命周期管理注释）
2. `frameworks/native/services/surfaceflinger/FrontEnd/RequestedLayerState.h:31-35`（RequestedLayerState 注释）
3. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5942-5955`（addClientLayer）

## 4. 关键对象

Layer 生命周期涉及的关键对象按进程分组。

![](Android显示系统9_-_Layer_生命周期与_Window_对应关系_img_02.png)

1. **SurfaceControl**：Java 层显示控制对象，封装了 native SurfaceControl 的 Binder 代理。构造函数通过 JNI 调用 `nativeCreate()` 创建 native 对象，内部持有 `mNativeObject` 指向 native SurfaceControl。关键方法 `Transaction.setPosition()`、`setSize()`、`setLayer()` 等通过 JNI 调用 native 方法设置图层属性。源码位置 `frameworks/base/core/java/android/view/SurfaceControl.java`。
2. **Client**：SurfaceFlinger 进程中应用连接的代理对象，继承自 BnSurfaceComposerClient。关键方法 `createSurface()` 接收应用的 Binder 调用，构造 LayerCreationArgs，调用 `mFlinger->createLayer()` 创建 Layer。源码位置 `frameworks/native/services/surfaceflinger/Client.cpp:52-61`。
3. **SurfaceFlinger**：合成服务主体，负责 Layer 的创建和管理。关键方法 `createLayer()` 调用 `getFactory().createLayer(args)` 创建 Layer 对象，生成 LayerHandle，调用 `addClientLayer()` 将 Layer 添加到 LayerLifecycleManager。源码位置 `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5909-5961`。
4. **LayerLifecycleManager**：Layer 生命周期管理器，维护所有 Layer 的 RequestedLayerState 集合。关键方法 `addLayers()` 添加新 Layer，`applyTransactions()` 应用事务更新 Layer 状态，`onHandlesDestroyed()` 标记 Layer 为待销毁，`commitChanges()` 提交变更并触发 `onLayerAdded()` 和 `onLayerDestroyed()` 回调。源码位置 `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.h:38-125`。
5. **RequestedLayerState**：Layer 请求状态，继承自 `layer_state_t`，存储应用通过 Transaction 提交的图层属性。关键字段 `id`（Layer 唯一标识）、`name`（Layer 名称）、`parentId`（父 Layer ID）、`handleAlive`（Handle 是否存活）、`changes`（状态变化标记）。关键方法 `merge()` 合并事务状态，`canBeDestroyed()` 判断是否可以销毁。源码位置 `frameworks/native/services/surfaceflinger/FrontEnd/RequestedLayerState.h:36-145`。
6. **Layer**：Native 图层对象，持有图层的缓冲和属性。关键字段 `sequence`（Layer 序列号）、`mHandle`（LayerHandle）、`mCurrentState`（当前状态）、`mTransactionState`（事务状态）。关键方法 `setTransactionState()` 设置事务状态，`commitTransaction()` 提交事务，`getHandle()` 返回 LayerHandle。源码位置 `frameworks/native/services/surfaceflinger/Layer.h`、`Layer.cpp`。

本章引用的源码：

1. `frameworks/base/core/java/android/view/SurfaceControl.java`
2. `frameworks/native/services/surfaceflinger/Client.cpp:52-61`
3. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5909-5961`
4. `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.h:38-125`
5. `frameworks/native/services/surfaceflinger/FrontEnd/RequestedLayerState.h:36-145`
6. `frameworks/native/services/surfaceflinger/Layer.h`、`Layer.cpp`

## 5. 调用流

Layer 的生命周期包括创建、属性更新和销毁三个阶段。

### 5.1 Layer 创建阶段

![](Android显示系统9_-_Layer_生命周期与_Window_对应关系_img_03.png)

Layer 创建的触发条件是 WindowState 需要显示内容。WindowState 调用 WindowContainer 的 `createSurfaceControl()` 方法，内部调用 `makeSurface()` 创建 SurfaceControl.Builder，设置父图层和显示属性后调用 `build()` 创建 SurfaceControl。SurfaceControl 的构造函数通过 JNI 调用 `nativeCreate()`，传入 session、名称、宽高、格式、标志位和父图层句柄。`nativeCreate()` 调用 `SurfaceComposerClient::createSurfaceChecked()`。

**路径 1**：`SurfaceComposerClient::createSurfaceChecked()` 内部通过 `mClient->createSurface()` 发起 Binder 调用，将创建请求发送到 SurfaceFlinger 进程。边界：跨进程 Binder（应用进程 → SurfaceFlinger 进程）。

**路径 2**：SurfaceFlinger 进程中的 Client 接收 Binder 调用，调用 `mFlinger->createLayer()`。`SurfaceFlinger::createLayer()` 调用 `getFactory().createLayer(args)` 创建 Layer 对象，并生成 LayerHandle。边界：进程内调用（SurfaceFlinger 进程）。

**路径 3**：SurfaceFlinger 调用 `addClientLayer()` 将新创建的 Layer 添加到 LayerLifecycleManager 管理。边界：进程内调用。

**路径 4**：LayerLifecycleManager 为 Layer 创建 RequestedLayerState，记录初始状态，返回 LayerHandle 给应用进程。边界：进程内调用。

本章引用的源码：

1. `frameworks/base/services/core/java/com/android/server/wm/WindowContainer.java:687-694`（createSurfaceControl）
2. `frameworks/base/core/jni/android_view_SurfaceControl.cpp:507-549`（nativeCreate）
3. `frameworks/native/libs/gui/SurfaceComposerClient.cpp:2576-2602`（createSurfaceChecked）
4. `frameworks/native/services/surfaceflinger/Client.cpp:52-61`（Client::createSurface）
5. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5909-5961`（SurfaceFlinger::createLayer）
6. `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.h:41`（addLayers）

### 5.2 Layer 属性更新阶段

![](Android显示系统9_-_Layer_生命周期与_Window_对应关系_img_04.png)

Layer 属性更新的触发条件是应用需要修改图层的显示属性。应用通过 SurfaceControl.Transaction 接口调用 `setPosition()`、`setLayer()`、`setSize()` 等方法，这些方法内部通过 JNI 调用 `nativeSetLayer()`、`nativeSetLayerStack()` 等 native 方法。JNI 层调用 `SurfaceComposerClient::setTransactionState()`。

**路径 1**：`SurfaceComposerClient::setTransactionState()` 通过 `mClient->setTransactionState()` 发起 Binder 调用，将事务状态发送到 SurfaceFlinger 进程。边界：跨进程 Binder（应用进程 → SurfaceFlinger 进程）。

**路径 2**：SurfaceFlinger 进程中的 Client 接收 Binder 调用，调用 `mFlinger->setTransactionState()`。边界：进程内调用（SurfaceFlinger 进程）。

**路径 3**：SurfaceFlinger 主线程在 VSync 信号到达时调用 `commitTransactions()`，将排队的事务刷入图层状态。LayerLifecycleManager 调用 `applyTransactions()` 更新 RequestedLayerState，将事务状态合并到 Layer 的请求状态中，并更新 changes 标记。边界：进程内调用。

**路径 4**：LayerLifecycleManager 调用 `commitChanges()` 提交变更，触发 `onLayerAdded()` 或 `onLayerDestroyed()` 回调。边界：进程内调用。

本章引用的源码：

1. `frameworks/base/core/jni/android_view_SurfaceControl.cpp:634-648`（nativeSetLayer, nativeSetRelativeLayer）
2. `frameworks/native/libs/gui/SurfaceComposerClient.cpp`（setTransactionState）
3. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:5359`（setTransactionState）
4. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp:2845`（commit）
5. `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.h:46-47`（applyTransactions）
6. `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.h:64`（commitChanges）

### 5.3 Layer 销毁阶段

![](Android显示系统9_-_Layer_生命周期与_Window_对应关系_img_05.png)

Layer 销毁的触发条件是 Window 被移除或应用主动释放 SurfaceControl。WindowState 调用 SurfaceControl 的 `release()` 方法，通过 JNI 调用 `nativeRelease()`，JNI 层调用 `SurfaceComposerClient::destroySurface()`。

**路径 1**：`SurfaceComposerClient::destroySurface()` 通过 `mClient->destroySurface()` 发起 Binder 调用，将销毁请求发送到 SurfaceFlinger 进程。边界：跨进程 Binder（应用进程 → SurfaceFlinger 进程）。

**路径 2**：SurfaceFlinger 进程中的 Client 接收 Binder 调用，调用 `mFlinger->destroyLayer()`。LayerLifecycleManager 调用 `onHandlesDestroyed()`，将 Layer 的 handleAlive 标记为 false，表示 Handle 已被释放。如果 Layer 没有父图层且所有 Handle 都被释放，Layer 被标记为待销毁。在下次事务提交时，LayerLifecycleManager 调用 `commitChanges()`，销毁标记为待销毁的 Layer，触发 `onLayerDestroyed()` 回调，将 Layer 从管理集合中移除。边界：进程内调用（SurfaceFlinger 进程）。

本章引用的源码：

1. `frameworks/base/core/java/android/view/SurfaceControl.java`（release）
2. `frameworks/base/core/jni/android_view_SurfaceControl.cpp`（nativeRelease）
3. `frameworks/native/libs/gui/SurfaceComposerClient.cpp`（destroySurface）
4. `frameworks/native/services/surfaceflinger/Client.cpp`（destroyLayer）
5. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp`（destroyLayer）
6. `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.h:51-52`（onHandlesDestroyed）
7. `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.h:64`（commitChanges）

## 6. 总结

Layer 是 SurfaceFlinger 中的显示图层对象，每个 Window 在 SurfaceFlinger 中对应一个 Layer。Window 需要 Layer 来管理其显示属性，并通过 Layer 将渲染结果提交给 SurfaceFlinger 进行合成。

Layer 的生命周期跨越三个进程：应用进程（持有 SurfaceControl）、SurfaceFlinger 进程（持有 Client 和 Layer）和 HWC 进程（硬件合成）。创建阶段，应用通过 SurfaceControl 的 JNI 接口调用 SurfaceFlinger 的 Client 创建 Layer；属性更新阶段，应用通过 Transaction 接口提交状态变更，SurfaceFlinger 在 VSync 信号到达时应用事务；销毁阶段，应用释放 SurfaceControl，SurfaceFlinger 在事务提交时销毁 Layer。

Layer 的生命周期管理采用引用计数和事务提交相结合的方式。应用进程持有 LayerHandle（Binder 对象），通过引用计数管理 Layer 的生命周期。LayerLifecycleManager 维护所有 Layer 的 RequestedLayerState，在事务提交时统一处理状态变更和生命周期事件。

仍待验证的问题：

- Layer 的 Z 序排序算法具体如何实现？需要查看 LayerHierarchyBuilder 的源码确认。
- Layer 的镜像（mirror）机制如何工作？需要查看 mirrorLayer 的源码确认。
- Layer 的显示同步机制（如 VSync 对齐）如何保证？需要查看 CompositionEngine 的源码确认。

本章引用的源码：

1. `frameworks/native/services/surfaceflinger/FrontEnd/LayerLifecycleManager.h`
2. `frameworks/native/services/surfaceflinger/FrontEnd/RequestedLayerState.h`
3. `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp`
4. `frameworks/native/services/surfaceflinger/Client.cpp`
5. `frameworks/native/libs/gui/SurfaceComposerClient.cpp`
6. `frameworks/base/core/jni/android_view_SurfaceControl.cpp`
7. `frameworks/base/services/core/java/com/android/server/wm/WindowContainer.java`
8. `frameworks/base/services/core/java/com/android/server/wm/WindowState.java`
