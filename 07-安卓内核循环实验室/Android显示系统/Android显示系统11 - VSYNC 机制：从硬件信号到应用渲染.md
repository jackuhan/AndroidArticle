原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484444&idx=1&sn=3838dc08d1f0c6614887feebb3900644&chksm=c3d6b159f4a1384fd898d4712666ee75c37a53497904877a883aff33250adde64405f895d6e2

# Android显示系统11 - VSYNC 机制：从硬件信号到应用渲染

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-11-09 18:00

![封面图](Android显示系统11_-_VSYNC_机制：从硬件信号到应用渲染_img_06.jpg)


## 1. 总体概览

VSYNC（Vertical Synchronization，垂直同步）是显示系统的基础节拍信号。该信号通知系统一帧画面已显示完毕，可以准备下一帧。

没有 VSYNC 之前，应用以任意频率提交渲染帧，导致画面撕裂：屏幕上半部分显示旧帧，下半部分已切换为新帧。VSYNC 将渲染节奏与显示节奏对齐，使每一帧在正确的时间点提交。

Android 的 VSYNC 机制涉及四个层次：硬件显示面板产生 VSYNC 信号，Hardware Composer 接收信号并上报给 SurfaceFlinger，SurfaceFlinger 预测并分发 VSYNC 事件，应用层的 Choreographer 接收事件并调度渲染。

本章术语说明：

> **VSYNC**：垂直同步信号，显示面板每刷新完一帧产生一次脉冲**Hardware Composer（HWC）**：Android 的硬件抽象层，负责接收硬件 VSYNC 信号**SurfaceFlinger**：Android 的合成服务，负责管理图层和分发 VSYNC**Choreographer**：应用层的帧调度器，接收 VSYNC 并安排渲染任务

本章引用的源码：

1. `frameworks/native/services/surfaceflinger/Scheduler/VSyncReactor.cpp` - VSyncReactor 实现
2. `frameworks/native/services/surfaceflinger/Scheduler/VSyncPredictor.cpp` - VSyncPredictor 实现
3. `frameworks/native/services/surfaceflinger/Scheduler/EventThread.cpp` - EventThread 实现
4. `frameworks/native/libs/gui/DisplayEventReceiver.cpp` - DisplayEventReceiver 实现
5. `frameworks/base/core/java/android/view/Choreographer.java` - Choreographer 实现

## 2. 总体架构

![](Android显示系统11_-_VSYNC_机制：从硬件信号到应用渲染_img_01.png)

图中橙色实线表示 VSYNC 信号的主流程传递方向，蓝色虚线表示应用请求 VSYNC 的返回路径。四个层横条从上到下依次是框架层、Native层、HAL层和硬件层。两个虚线框分组分别对应应用进程和 SurfaceFlinger 进程。橙色边框标记的两个焦点组件 EventThread 和 Choreographer，分别是信号分发和应用调度的关键节点。

图中的路径按编号解释如下：

1. **显示面板 → Hardware Composer**：显示面板每次刷新完一帧产生 VSYNC 硬件中断，Hardware Composer 的中断回调记录时间戳。传递的是硬件 VSYNC 时间戳。
2. **Hardware Composer → VSyncReactor**：HWC 通过 HWC2 接口将时间戳上报给 SurfaceFlinger 的 VSyncReactor。传递的是 VSYNC 时间戳。
3. **VSyncReactor → VSyncPredictor**：VSyncReactor 将新时间戳加入样本队列，VSyncPredictor 用线性回归更新预测模型。传递的是历史时间戳样本。
4. **VSyncPredictor → EventThread**：EventThread 使用预测的 VSYNC 时间点注册定时器，在预测时刻唤醒。传递的是预测的未来时间点。
5. **EventThread → DisplayEventReceiver**：EventThread 在预测时刻通过 BitTube（socket pair）向应用发送 VSYNC 事件。传递的是 VSYNC 事件数据。
6. **DisplayEventReceiver → Choreographer**：DisplayEventReceiver 通过 JNI 回调 Choreographer 的 dispatchVsync 方法。传递的是 VSYNC 时间戳和帧数据。
7. **Choreographer → EventThread**：应用需要渲染时，Choreographer 通过 Binder 请求下一个 VSYNC。传递的是 VSYNC 请求。

VSYNC 机制的核心组件分布在两个进程和四个层次中：

**硬件层**：显示面板（LCD/OLED）以固定频率刷新，每次刷新完一帧产生一个 VSYNC 脉冲信号。

**HAL 层**：Hardware Composer HAL 注册硬件中断回调，收到 VSYNC 中断后记录时间戳并上报给 SurfaceFlinger。

**Native 层（SurfaceFlinger 进程）**：

- VSyncReactor 接收硬件 VSYNC 时间戳，维护样本队列
- VSyncPredictor 用线性回归拟合历史时间戳，预测未来 VSYNC 时间点
- EventThread 在预测的 VSYNC 时间点唤醒，通过 BitTube 向应用发送事件

**框架层（应用进程）**：

- DisplayEventReceiver 通过 JNI 创建 NativeDisplayEventReceiver，监听 BitTube 的可读事件
- Choreographer 接收到 VSYNC 事件后，按顺序执行输入处理、动画更新、界面绘制等任务

**设计取舍**：

1. **预测而非等待**：SurfaceFlinger 不等待硬件 VSYNC 到达再通知应用，而是提前预测并唤醒应用，为应用预留渲染时间。若等待硬件信号到达后再通知，应用渲染耗时会导致显示延迟。
2. **软件预测补偿硬件抖动**：硬件 VSYNC 间隔并非绝对均匀，VSyncPredictor 用线性回归拟合历史时间戳，预测未来的 VSYNC 时间点，减少抖动。
3. **BitTube 跨进程通信**：SurfaceFlinger 和应用之间用 socket pair（BitTube）传递 VSYNC 事件，而不是 Binder 调用。原因是 VSYNC 事件高频且数据量小，socket 的延迟比 Binder 低。

本章引用的源码：

1. `frameworks/native/services/surfaceflinger/Scheduler/VSyncReactor.cpp:197-242` - VSyncReactor 接收硬件 VSYNC
2. `frameworks/native/services/surfaceflinger/Scheduler/VSyncPredictor.cpp:150-290` - VSyncPredictor 线性回归预测
3. `frameworks/native/services/surfaceflinger/Scheduler/EventThread.cpp:325-343` - EventThread 构造函数
4. `frameworks/native/libs/gui/DisplayEventReceiver.cpp:40-80` - DisplayEventReceiver 初始化
5. `frameworks/base/core/java/android/view/Choreographer.java:1021-1099` - Choreographer.doFrame()

## 3. 设计思想

VSYNC 机制的核心设计思想是**节拍同步**。

显示面板以固定频率刷新（如 60Hz = 每秒 60 次），每次刷新完产生一个 VSYNC 脉冲。这个脉冲是显示系统的"心跳"，所有渲染活动都围绕这个心跳同步。

同步的必要性在于显示面板的刷新是连续的物理过程，而应用的渲染是离散的软件操作。两者不同步会出现两个问题：

1. **画面撕裂**：应用在面板刷新中途提交新帧，导致屏幕上半部分是旧帧、下半部分是新帧。
2. **渲染浪费**：应用渲染速度超过显示刷新率时，多渲染的帧永远不会被显示。

VSYNC 机制让应用在正确的时机渲染：收到 VSYNC 信号后开始渲染，渲染完成后等待下一个 VSYNC 提交。这样每一帧都能完整显示，避免撕裂和渲染浪费。

本章引用的源码：

1. `frameworks/native/services/surfaceflinger/Scheduler/include/scheduler/Fps.h:43-48` - Fps 类的频率和周期转换

## 4. 关键对象

VSYNC 机制的关键类按 Native 层（SurfaceFlinger 进程）和 Java 层（应用进程）分组，类之间只表达调用和数据传递关系：

![](Android显示系统11_-_VSYNC_机制：从硬件信号到应用渲染_img_02.png)

- DisplayMode 与 Fps

DisplayMode 描述显示面板的显示模式，包含刷新率（VSYNC 频率）、分辨率等参数。Fps 类封装了频率和周期的转换关系。

```
// frameworks/native/services/surfaceflinger/Scheduler/include/scheduler/Fps.h
class Fps {
    float mFrequency;      // 刷新率，如 60.0f 表示 60Hz
    nsecs_t mPeriod;       // 周期，如 16666667 表示 16.67ms
};
```

60Hz 对应的周期是 1000000000ns / 60 = 16666667ns ≈ 16.67ms。此即 16.6ms 的数值来源。

- VSyncReactor

VSyncReactor 接收 Hardware Composer 上报的硬件 VSYNC 时间戳，维护 VSYNC 样本队列，并更新 VSyncPredictor 的预测模型。

```
// frameworks/native/services/surfaceflinger/Scheduler/VSyncReactor.cpp
bool VSyncReactor::addHwVsyncTimestamp(nsecs_t timestamp, ...) {
    // 收到硬件 VSYNC 时间戳
    mTracker.addVsyncTimestamp(timestamp);  // 更新预测模型
    ...
}
```

- VSyncPredictor

VSyncPredictor 用线性回归算法预测未来 VSYNC 时间点。它维护一个时间戳环形缓冲区，当收到新的硬件 VSYNC 时间戳时，用最小二乘法拟合直线，斜率就是 VSYNC 周期，截距用于计算下一个 VSYNC 的精确时间。

```
// frameworks/native/services/surfaceflinger/Scheduler/VSyncPredictor.cpp
// 线性回归公式：slope = Σ((X_i - mean(X)) * (Y_i - mean(Y))) / Σ((X_i - mean(X))^2)
nsecs_t const anticipatedPeriod = top * kScalingFactor / bottom;
nsecs_t const intercept = meanTS - (anticipatedPeriod * meanOrdinal / kScalingFactor);
```

- EventThread

EventThread 是 SurfaceFlinger 中的独立线程，负责在预测的 VSYNC 时间点唤醒，并通过 BitTube 向应用发送 VSYNC 事件。它使用 SCHED_FIFO 实时调度策略，最小化调度抖动。

```
// frameworks/native/services/surfaceflinger/Scheduler/EventThread.cpp
// 使用 SCHED_FIFO 最小化抖动
constexpr int EVENT_THREAD_PRIORITY = 2;
struct sched_param param = {0};
param.sched_priority = EVENT_THREAD_PRIORITY;
pthread_setschedparam(mThread.native_handle(), SCHED_FIFO, &param);
```

- Choreographer

Choreographer 是应用层的帧调度器。每个 Looper 线程持有一个 Choreographer 实例。它接收到 VSYNC 事件后，按顺序执行输入处理、动画更新、界面绘制等任务。

```
// frameworks/base/core/java/android/view/Choreographer.java
// 每个 Looper 线程一个 Choreographer
private static final ThreadLocal<Choreographer> sThreadInstance =
        new ThreadLocal<Choreographer>() {
    @Override
    protected Choreographer initialValue() {
        Looper looper = Looper.myLooper();
        return new Choreographer(looper, VSYNC_SOURCE_APP);
    };
};
```

- DisplayEventReceiver

DisplayEventReceiver 是 Java 层接收 VSYNC 事件的入口。它通过 JNI 创建 NativeDisplayEventReceiver，后者通过 BitTube（socket）从 SurfaceFlinger 接收事件。

```
// frameworks/base/core/java/android/view/DisplayEventReceiver.java
public DisplayEventReceiver(Looper looper, int vsyncSource, ...) {
    mMessageQueue = looper.getQueue();
    mReceiverPtr = nativeInit(..., vsyncSource, ...);
}
```

本章引用的源码：

1. `frameworks/native/services/surfaceflinger/Scheduler/include/scheduler/Fps.h:39-64` - Fps 类定义
2. `frameworks/native/services/surfaceflinger/Scheduler/VSyncReactor.cpp:197-242` - addHwVsyncTimestamp()
3. `frameworks/native/services/surfaceflinger/Scheduler/VSyncPredictor.cpp:150-290` - addVsyncTimestamp() 线性回归
4. `frameworks/native/services/surfaceflinger/Scheduler/EventThread.cpp:325-343` - EventThread 构造函数，SCHED_FIFO 设置
5. `frameworks/base/core/java/android/view/Choreographer.java:127-141` - ThreadLocal Choreographer
6. `frameworks/base/core/java/android/view/DisplayEventReceiver.java:135-148` - DisplayEventReceiver 构造函数

## 5. 关键机制说明

### 5.1 硬件 VSYNC 信号的产生

显示面板（LCD 或 OLED）以固定频率刷新。以 60Hz 为例，面板每秒刷新 60 次，每次刷新完一帧，硬件产生一个 VSYNC 脉冲信号。

这个信号通过显示接口（如 DSI、DP）传递给 Hardware Composer HAL。HWC 注册了硬件中断回调，接收到 VSYNC 中断后，记录时间戳并上报给 SurfaceFlinger。

```
// frameworks/native/services/surfaceflinger/DisplayHardware/HWComposer.cpp
std::optional<PhysicalDisplayId> HWComposer::onVsync(hal::HWDisplayId hwcDisplayId,
                                                     nsecs_t timestamp) {
    // 收到硬件 VSYNC 时间戳
    // 过滤重复的 VSYNC 事件（某些 HWC 实现会在亮屏时发送多个相同时间戳）
    if (timestamp == displayData.lastPresentTimestamp) {
        return {};
    }
    displayData.lastPresentTimestamp = timestamp;
    return displayIdOpt;
}
```

### 5.2 VSYNC 时间戳的收集与预测

SurfaceFlinger 的 VSyncReactor 收到硬件 VSYNC 时间戳后，将其加入 VSyncPredictor 的样本队列。VSyncPredictor 维护最近 N 个时间戳，用线性回归拟合直线：

- **斜率（slope）**：VSYNC 周期，理想值是 16666667ns（60Hz）
- **截距（intercept）**：用于计算下一个 VSYNC 的精确时间

```
// VSyncPredictor::addVsyncTimestamp() 中的线性回归
// Y = vsync 时间戳，X = vsync 序号
// slope = Σ((X_i - mean(X)) * (Y_i - mean(Y))) / Σ((X_i - mean(X))^2)
// intercept = mean(Y) - slope * mean(X)
```

预测机制的优势在于：应用无需等待硬件 VSYNC 到来即可开始渲染。SurfaceFlinger 提前预测下一个 VSYNC 时间点并唤醒应用，为应用预留渲染时间（通常为 1 至 2 帧的时长）。

### 5.3 VSYNC 事件的分发

EventThread 是 SurfaceFlinger 中的独立线程，循环等待 VSYNC 事件：

1. 调用 `VSyncRegistration::schedule()` 注册定时器，在预测的 VSYNC 时间点唤醒
2. 定时器到期后，EventThread 被唤醒，创建 VSYNC 事件
3. 通过 BitTube（socket pair）将事件发送给所有注册的应用

```
// frameworks/native/services/surfaceflinger/Scheduler/EventThread.cpp
void EventThread::onVsync(nsecs_t vsyncTime, nsecs_t wakeupTime, nsecs_t readyTime) {
    // 创建 VSYNC 事件
    mPendingEvents.push_back(makeVSync(displayId, wakeupTime, ++count, vsyncTime, readyTime));
    mCondition.notify_all();  // 唤醒主循环
}

void EventThread::threadMain(...) {
    while (mState != State::Quit) {
        // 分发事件给应用
        if (!consumers.empty()) {
            dispatchEvent(*event, consumers);
        }
        // 注册下一个 VSYNC 定时器
        mVsyncRegistration.schedule({...});
        // 等待事件或定时器
        mCondition.wait_for(lock, timeout);
    }
}
```

### 5.4 应用层接收 VSYNC

应用通过 DisplayEventReceiver 接收 VSYNC 事件。DisplayEventReceiver 的 Native 实现（NativeDisplayEventReceiver）继承 DisplayEventDispatcher，后者将 BitTube 的文件描述符注册到 Looper 的 epoll 中。

当 SurfaceFlinger 通过 BitTube 发送 VSYNC 事件时，Looper 的 epoll 检测到可读事件，调用 handleEvent 回调，最终调用 Choreographer 的 dispatchVsync 方法。

```
// frameworks/native/libs/gui/DisplayEventDispatcher.cpp
int DisplayEventDispatcher::handleEvent(int, int events, void*) {
    // 从 BitTube 读取 VSYNC 事件
    if (processPendingEvents(&vsyncTimestamp, &vsyncDisplayId, &vsyncCount, &vsyncEventData)) {
        dispatchVsync(vsyncTimestamp, vsyncDisplayId, vsyncCount, vsyncEventData);
    }
    return 1;
}
```

### 5.5 Choreographer 调度渲染

Choreographer 接收到 VSYNC 事件后，调用 doFrame 方法，按顺序执行以下五类回调：

1. **CALLBACK_INPUT**（0）：处理输入事件
2. **CALLBACK_ANIMATION**（1）：执行动画更新
3. **CALLBACK_INSETS_ANIMATION**（2）：处理 insets 动画
4. **CALLBACK_TRAVERSAL**（3）：执行布局（measure/layout）和绘制（draw）
5. **CALLBACK_COMMIT**（4）：帧提交后的清理工作

```
// frameworks/base/core/java/android/view/Choreographer.java
void doFrame(long frameTimeNanos, int frame, VsyncEventData vsyncEventData) {
    // 计算抖动
    finallong jitterNanos = startNanos - frameTimeNanos;
    if (jitterNanos >= frameIntervalNanos) {
        // 跳帧警告
        finallong skippedFrames = jitterNanos / frameIntervalNanos;
        if (skippedFrames >= SKIPPED_FRAME_WARNING_LIMIT) {
            Log.i(TAG, "Skipped " + skippedFrames + " frames! "
                    + "The application may be doing too much work on its main thread.");
        }
    }
    // 按顺序执行回调
    doCallbacks(Choreographer.CALLBACK_INPUT, frameTimeNanos);
    doCallbacks(Choreographer.CALLBACK_ANIMATION, frameTimeNanos);
    doCallbacks(Choreographer.CALLBACK_TRAVERSAL, frameTimeNanos);
}
```

本章引用的源码：

1. `frameworks/native/services/surfaceflinger/DisplayHardware/HWComposer.cpp:157-188` - onVsync() 硬件 VSYNC 处理
2. `frameworks/native/services/surfaceflinger/Scheduler/VSyncPredictor.cpp:198-289` - 线性回归预测算法
3. `frameworks/native/services/surfaceflinger/Scheduler/EventThread.cpp:472-481` - onVsync() 事件创建
4. `frameworks/native/services/surfaceflinger/Scheduler/EventThread.cpp:532-637` - threadMain() 主循环
5. `frameworks/native/libs/gui/DisplayEventDispatcher.cpp:114-150` - handleEvent() 事件处理
6. `frameworks/base/core/java/android/view/Choreographer.java:1021-1099` - doFrame() 帧调度

## 6. 调用流

### 6.1 硬件 VSYNC 到 SurfaceFlinger

![](Android显示系统11_-_VSYNC_机制：从硬件信号到应用渲染_img_03.png)

**路径 1**：显示面板刷新完一帧，产生 VSYNC 硬件中断。边界：硬件层。

**路径 2**：Hardware Composer HAL 的中断处理函数收到 VSYNC 信号，记录时间戳，通过 HWC2 接口上报给 SurfaceFlinger。边界：HAL → Native 跨层调用。

**路径 3**：SurfaceFlinger 的 HWComposer::onVsync() 收到时间戳，过滤重复事件后，调用 VSyncReactor::addHwVsyncTimestamp()。边界：SurfaceFlinger 进程内调用。

**路径 4**：VSyncReactor 将时间戳传给 VSyncPredictor::addVsyncTimestamp()，后者更新线性回归模型，计算新的 VSYNC 周期和截距。边界：SurfaceFlinger 进程内调用。

### 6.2 VSYNC 事件分发到应用

![](Android显示系统11_-_VSYNC_机制：从硬件信号到应用渲染_img_04.png)

**路径 5**：EventThread 主循环调用 VSyncRegistration::schedule() 注册定时器，定时器在预测的 VSYNC 时间点到期。边界：SurfaceFlinger 进程内调用。

**路径 6**：定时器到期，EventThread::onVsync() 被调用，创建 VSYNC 事件并加入待分发队列。边界：SurfaceFlinger 进程内调用。

**路径 7**：EventThread 主循环调用 dispatchEvent()，通过 BitTube::sendObjects() 将事件写入 socket 发送端。边界：SurfaceFlinger 进程内调用。

**路径 8**：应用进程的 Looper epoll 检测到 BitTube 接收端可读，调用 DisplayEventDispatcher::handleEvent()。边界：跨进程 socket 通信（SurfaceFlinger → 应用进程）。

**路径 9**：DisplayEventDispatcher 调用 NativeDisplayEventReceiver::dispatchVsync()，通过 JNI 调用 Choreographer 的 dispatchVsync() 方法。边界：Native → Java 跨语言调用。

**路径 10**：Choreographer::dispatchVsync() 发送 MSG_DO_FRAME 消息到 FrameHandler，FrameHandler 收到消息后调用 doFrame()。边界：应用进程内调用（Handler 消息机制）。

**路径 11**：doFrame() 按顺序执行 CALLBACK_INPUT、CALLBACK_ANIMATION、CALLBACK_TRAVERSAL 回调，完成一帧的渲染。边界：应用进程内调用。

### 6.3 应用请求 VSYNC

![](Android显示系统11_-_VSYNC_机制：从硬件信号到应用渲染_img_05.png)

**路径 12**：View 调用 postInvalidateOnAnimation() 请求在下一帧绘制。边界：应用进程内调用。

**路径 13**：ViewRootImpl::scheduleTraversals() 调用 Choreographer::postCallback() 注册 TRAVERSAL 回调。边界：应用进程内调用。

**路径 14**：Choreographer 调用 scheduleVsyncLocked()，通过 JNI 调用 nativeScheduleVsync()。边界：Java → Native 跨语言调用。

**路径 15**：NativeDisplayEventReceiver 调用 DisplayEventReceiver::requestNextVsync()，通过 Binder 调用 SurfaceFlinger 的 EventThreadConnection::requestNextVsync()。边界：跨进程 Binder 调用（应用进程 → SurfaceFlinger 进程）。

**路径 16**：EventThreadConnection::requestNextVsync() 调用 EventThread::requestNextVsync()，设置 vsyncRequest 为 Single，唤醒 EventThread 主循环。边界：SurfaceFlinger 进程内调用。

本章引用的源码：

1. `frameworks/native/services/surfaceflinger/DisplayHardware/HWComposer.cpp:157-188` - 路径 1-3
2. `frameworks/native/services/surfaceflinger/Scheduler/VSyncReactor.cpp:197-242` - 路径 4
3. `frameworks/native/services/surfaceflinger/Scheduler/EventThread.cpp:597-606` - 路径 5
4. `frameworks/native/services/surfaceflinger/Scheduler/EventThread.cpp:472-481` - 路径 6-7
5. `frameworks/native/libs/gui/DisplayEventDispatcher.cpp:114-150` - 路径 8
6. `frameworks/base/core/jni/android_view_DisplayEventReceiver.cpp` - 路径 9
7. `frameworks/base/core/java/android/view/Choreographer.java:800-900` - 路径 10-11
8. `frameworks/base/core/java/android/view/View.java` - 路径 12（postInvalidateOnAnimation）
9. `frameworks/base/core/java/android/view/ViewRootImpl.java` - 路径 13（scheduleTraversals）
10. `frameworks/base/core/java/android/view/Choreographer.java` - 路径 14（scheduleVsyncLocked）
11. `frameworks/native/libs/gui/DisplayEventReceiver.cpp:94-100` - 路径 15（requestNextVsync）
12. `frameworks/native/services/surfaceflinger/Scheduler/EventThread.cpp:417-428` - 路径 16

## 7. 总结

VSYNC 机制是 Android 显示系统的节拍器，使渲染与显示同步，避免画面撕裂和渲染浪费。

**VSYNC 的来源**：显示面板每刷新完一帧产生硬件 VSYNC 信号，通过 Hardware Composer HAL 上报给 SurfaceFlinger。

**16.6ms 的由来**：60Hz 刷新率对应的周期是 1000ms / 60 = 16.67ms。这是大多数显示面板的标准刷新率。高刷新率面板（如 90Hz、120Hz）对应更短的周期（11.1ms、8.3ms）。

**核心流程**：硬件 VSYNC 由显示面板产生，经 HWC 上报至 VSyncReactor 收集，再由 VSyncPredictor 预测未来时间点，EventThread 在预测时刻分发事件，通过 BitTube 跨进程传递至应用进程的 DisplayEventReceiver，最终由 Choreographer 调度应用完成渲染。

**关键设计**：

1. **预测机制**：SurfaceFlinger 不等待硬件 VSYNC 到达，而是提前预测并唤醒应用，为应用预留渲染时间。
2. **线性回归**：VSyncPredictor 用线性回归拟合历史 VSYNC 时间戳，预测未来时间点，减少硬件抖动。
3. **实时调度**：EventThread 使用 SCHED_FIFO 实时调度策略，最小化调度抖动。
4. **BitTube 通信**：SurfaceFlinger 和应用之间用 socket pair 传递 VSYNC 事件，延迟比 Binder 低。

**待验证问题**：

1. VSyncPredictor 的线性回归窗口大小（kHistorySize）是多少？需要查看 VSyncPredictor 构造函数确认。
2. EventThread 的 workDuration 和 readyDuration 默认值是多少？需要查看 VsyncConfiguration 确认。
3. 高刷新率面板（120Hz）的 VSYNC 预测算法是否有特殊处理？需要查看 VRR（Variable Refresh Rate）相关代码。

本章引用的源码：

1. `frameworks/native/services/surfaceflinger/Scheduler/include/scheduler/Fps.h:43-48` - 16.6ms 的计算
2. `frameworks/native/services/surfaceflinger/Scheduler/VSyncPredictor.cpp:198-289` - 线性回归预测
3. `frameworks/native/services/surfaceflinger/Scheduler/EventThread.cpp:334-340` - SCHED_FIFO 设置
4. `frameworks/native/libs/gui/DisplayEventReceiver.cpp:40-80` - BitTube 通信
