原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484327&idx=1&sn=25e8fddaa2876fc2f7a2c25882caa578&chksm=c3d6b6e2f4a13ff40098fb6f857d4b2dddfd3511d900c8aa61b85fc00467cd2609fb9b5a3a79

# Android显示系统2 - ViewRootImpl 绘制流程解析

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-10-15 18:00

![封面图](Android显示系统2_-_ViewRootImpl_绘制流程解析_img_08.jpg)


> 本文基于 Android 16 AOSP 源码分析 ViewRootImpl 的绘制流程，覆盖它解决的问题、核心架构、关键对象、调用链路和设计取舍。关键结论标注源码文件与行号，可在本地源码树核对。

## 一、总体概览

ViewRootImpl 是 Android 框架层中每个窗口唯一对应的绘制调度对象，负责接收 View 树的重绘请求、对齐屏幕刷新节拍，并按固定次序驱动测量、布局与绘制三个阶段。源码位于 `frameworks/base/core/java/android/view/ViewRootImpl.java`。

没有统一绘制调度时，界面更新事件直接驱动重绘，一次 `setText()` 就触发一次完整的测量、布局与绘制，多次绘制的内容往往相同，CPU 和电量的消耗没有换来界面变化。显示器以固定节拍扫描输出，120Hz 屏幕每 8.3 毫秒输出一帧，绘制时机与扫描时机重合时会出现画面撕裂。绘制还需要满足阶段间的依赖，先测量尺寸，再确定位置，最后绘制内容，三个阶段次序不可交换。由各个 View 自行决定重绘时机无法满足这些约束，绘制流程需要一个统一的编排者。

ViewRootImpl 的核心职责有三项：

- 一帧内来自不同 View 的重绘请求由它合并为一次遍历。
- 这次遍历的执行时刻对齐到 VSync。
- 每帧内输入、动画与遍历的次序也由它固定。

> VSync：显示器输出的垂直同步信号，标记一帧扫描的起点，绘制时机对齐到它可避免画面撕裂。

上游依赖是应用层，开发者通过 `View.invalidate()` 或 `View.requestLayout()` 间接触发绘制。下游依赖是 SurfaceFlinger，它把各窗口的缓冲区合成为最终画面。

## 二、总体架构

ViewRootImpl 绘制流程由应用进程、system_server 进程和 SurfaceFlinger 进程协作完成，三者之间存在跨进程调用。

![](Android显示系统2_-_ViewRootImpl_绘制流程解析_img_01.png)

应用进程包含 View、ViewRootImpl、Choreographer、ThreadedRenderer、RenderThread、BLASTBufferQueue 和 Surface。system_server 进程包含 WindowManagerService。SurfaceFlinger 是独立进程。图中第 7 条与第 8 条路径跨越进程边界，跨进程通信通过 Binder 实现。

主线程执行 View 树的测量、布局与绘制指令录制。RenderThread 是独立线程，执行 GPU 绘制命令。主线程与渲染线程之间通过 JNI 调用切换。

> JNI：Java 代码调用 C/C++ 函数的接口层，渲染任务由 Java 层的 ThreadedRenderer 经它提交到 C++ 层的 RenderThread。

架构图中共有八条路径，各条路径的说明按图中标注的序号排列：

1. 第 1 条路径是 View 到 ViewRootImpl 的重绘请求。View 调用 `invalidate()` 或 `requestLayout()`，沿父链上传，最终到达 ViewRootImpl。传递的数据是脏区域或布局请求标记，这样设计的原因是合并一帧内的多次请求，只执行一次遍历。
2. 第 2 条路径是 ViewRootImpl 到 Choreographer 的回调注册。ViewRootImpl 调用 `scheduleTraversals()`，注册 `CALLBACK_TRAVERSAL` 类型回调。传递的数据是 `mTraversalRunnable` 对象，这样设计的原因是让遍历执行时刻对齐到 VSync。
3. 第 3 条路径是 Choreographer 到 ViewRootImpl 的 VSync 回调。VSync 到来时，Choreographer 按序执行回调，触发遍历。传递的数据是 VSync 信号的时间戳，这样设计的原因是保证帧率恒定、不出现撕裂。
4. 第 4 条路径是 ViewRootImpl 到 ThreadedRenderer 的绘制调用。`performDraw()` 进入 `draw()`，分派到 ThreadedRenderer 录制 DisplayList。传递的数据是 View 树和窗口上下文，这样设计的原因是让主线程只负责录制，不等待 GPU 执行。
5. 第 5 条路径是 ThreadedRenderer 到 RenderThread 的 JNI 调用。`syncAndDrawFrame()` 通过 JNI 提交渲染任务给 RenderThread。传递的数据是 DisplayList 指令集，这样设计的原因是让主线程立即返回，不阻塞 UI。
6. 第 6 条路径是 RenderThread 到 BLASTBufferQueue 的渲染完成通知。RenderThread 执行 GPU 命令完成后，通知 BLASTBufferQueue。传递的数据是渲染完成的缓冲区句柄，这样设计的原因是自动触发 Transaction 提交。
7. 第 7 条路径是 BLASTBufferQueue 到 SurfaceFlinger 的 Transaction 提交。BLASTBufferQueue 通过 Binder IPC 把渲染完成的缓冲区提交给 SurfaceFlinger。传递的数据是 Surface 句柄和缓冲区信息，这样设计的原因是跨进程提交渲染结果，由 SurfaceFlinger 统一合成。
8. 第 8 条路径是 ViewRootImpl 到 WindowManagerService 的窗口协商。`relayoutWindow()` 通过 Binder IPC 调用 WindowManagerService。传递的数据是窗口尺寸和布局参数，这样设计的原因是获取窗口的 Surface 与最终宽高，由 system_server 统一管理窗口。

> DisplayList：View 树绘制指令的记录结构，主线程把绘制动作写入其中，GPU 命令的实际执行由渲染线程完成。Transaction：提交给 SurfaceFlinger 的一次原子属性变更集合，缓冲区句柄与窗口状态在其中一并生效。

## 三、设计思想

关键设计决策集中在四处：

1. 第一处是 VSync 对齐。每次界面更新最多等待一个 VSync 周期才上屏，120Hz 下为 8.3 毫秒，换来的收益是帧率恒定、不出现撕裂，以及一帧内任意次数的请求只执行一次绘制。
2. 第二处是请求合并。`scheduleTraversals()` 用布尔字段 `mTraversalScheduled` 作为去重开关，一帧内多次调用 `invalidate()` 只产生一次绘制。这样设计的原因是提高调用频率无法提高帧率，帧率上限由 VSync 频率决定。
3. 第三处是 DisplayList 缓存。未变化的子树需要缓存其绘制指令，这些子树在后续帧中因此跳过录制。这样设计的原因是避免重复录制，减少主线程时间消耗，代价是增加内存占用。
4. 第四处是主线程与渲染线程分离。主线程只录制 DisplayList，经 JNI 提交给 RenderThread 后立即返回，不等待 GPU 执行结束。这样设计的原因是让主线程不再等待 GPU 完成，这是 Android 5.0 之后流畅度改善的基础。

## 四、关键对象

关键对象按代码层次分为应用层、系统服务层、Native 层，共七个。Native 层指 C++ 实现，不代表进程归属，BLASTBufferQueue 与 Surface 均运行在应用进程。

![](Android显示系统2_-_ViewRootImpl_绘制流程解析_img_02.png)

应用层有 ViewRootImpl、Choreographer 和 ThreadedRenderer：

1. **ViewRootImpl** 是绘制调度中心，负责接收重绘请求、对齐 VSync、驱动三阶段执行。它持有 Choreographer、ThreadedRenderer 和 Surface 的引用，通过 `scheduleTraversals()` 注册回调，通过 `performTraversals()` 执行遍历。源码位于 `frameworks/base/core/java/android/view/ViewRootImpl.java`。
2. **Choreographer** 是 VSync 调度器，按固定次序执行五类回调。每个线程持有一个实例，主线程在 `scheduleTraversals()` 时注册 `CALLBACK_TRAVERSAL` 类型回调，VSync 到来时按序触发。源码位于 `frameworks/base/core/java/android/view/Choreographer.java`。
3. **ThreadedRenderer** 是硬件加速渲染器，负责录制 DisplayList 并提交给渲染线程。主线程调用 `draw()` 方法录制，经 `syncAndDrawFrame()` 通过 JNI 提交给 RenderThread。源码位于 `frameworks/base/core/java/android/view/ThreadedRenderer.java`。

系统服务层有 WindowManagerService：

1. **WindowManagerService** 是窗口管理服务，负责窗口尺寸协商和 Surface 分配。ViewRootImpl 在 `performTraversals()` 中调用 `relayoutWindow()`，通过 Binder 跨进程通信获取窗口的 Surface 与最终宽高。源码位于 `frameworks/base/services/core/java/com/android/server/wm/WindowManagerService.java`。

Native 层有 Surface、BLASTBufferQueue 和 SurfaceFlinger：

1. **Surface** 是窗口对应的图形缓冲区句柄，是绘制内容的落点。它在 Native 层封装生产端接口 `IGraphicBufferProducer`，与 BLASTBufferQueue 配对使用。源码位于 `frameworks/base/core/java/android/view/Surface.java`，成员定义在 `frameworks/native/libs/gui/include/gui/Surface.h:546`。
2. **BLASTBufferQueue** 是渲染结果的提交通道。RenderThread 完成渲染后，它取出缓冲区并封装为 Transaction 提交给 SurfaceFlinger。源码位于 `frameworks/native/libs/gui/BLASTBufferQueue.cpp`。
3. **SurfaceFlinger** 是系统合成进程，把各窗口的缓冲区合成为最终画面。它接收来自 BLASTBufferQueue 的 Transaction，在下一个 VSync 进行合成。源码位于 `frameworks/native/services/surfaceflinger/SurfaceFlinger.cpp`。

## 五、调用流

绘制流程从触发到上屏经历四个阶段，按时间顺序展开。

### 5.1 触发阶段

触发阶段把 View 树上的重绘请求沿父链上传到 ViewRootImpl，登记到窗口级的状态字段上，本阶段不执行遍历。

![](Android显示系统2_-_ViewRootImpl_绘制流程解析_img_03.png)

绘制流程的入口是 View 的两个公开方法，应用开发者通过它们间接触发 ViewRootImpl。两个入口在 ViewRootImpl 侧对应的方法与登记的状态字段都不相同：

1. `View.invalidate()` 表示内容变化，请求重绘，不重新测量与布局（View.java:21249）。它先在 View 上标记 `PFLAG_DIRTY` 并算出脏区域，再把脏区域交给父节点沿父链上传（View.java:21308），最终到达 `ViewRootImpl.invalidateChildInParent()`（ViewRootImpl.java:2680）。该方法校验调用线程，把脏区域并入 `mDirty`，再调用 `scheduleTraversals()`（ViewRootImpl.java:2725）。
2. `View.requestLayout()` 表示尺寸或结构变化，从测量阶段开始完整执行。它标记 `PFLAG_FORCE_LAYOUT` 后调用 `mParent.requestLayout()`，请求同样沿父链上传（View.java:28499-28503）。ViewRootImpl 侧的入口是 `requestLayout()`（ViewRootImpl.java:2632），它校验调用线程，把 `mLayoutRequested` 置为 true，再调用 `scheduleTraversals()`（ViewRootImpl.java:2634-2636）。

两条路径最终都收敛到 `scheduleTraversals()`，该方法内部的动作由 5.2 调度阶段展开。

这段示例代码可直接放入空 Activity 工程运行，每秒触发一次遍历：

```
public class MainActivity extends Activity {
    private TextView mText;
    privateint mCount;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        mText = new TextView(this);
        mText.setTextSize(30);
        setContentView(mText);
        tick();
    }

    private void tick() {
        mText.postDelayed(() -> {
            mText.setText("第 " + (++mCount) + " 次更新");
            mText.invalidate();   // 触发一次 Traversal
            tick();
        }, 1000);
    }
}
```

验证遍历是否执行有两种手段：

- 使用 Perfetto 或 systrace 抓取 trace，主线程上出现名为 `traversal` 的 slice，其下包含 `measure`、`layout`、`draw` 三段。
- 执行 `adb shell dumpsys gfxinfo <包名>` 读取帧统计，输出总帧数、卡顿帧数量与各阶段耗时。

### 5.2 调度阶段

调度阶段包含两个时刻，一是 `scheduleTraversals()` 执行时的登记，二是 VSync 到来后的回调执行，下面分两小节展开。

#### 5.2.1 登记遍历回调

![](Android显示系统2_-_ViewRootImpl_绘制流程解析_img_04.png)

`scheduleTraversals()`（ViewRootImpl.java:3085）依次完成三项工作：

1. 检查 `mTraversalScheduled`，已注册则直接返回，这是一帧内合并多次请求的实现点（ViewRootImpl.java:3086）。
2. 向主线程消息队列插入同步屏障，返回的屏障令牌保存在 `mTraversalBarrier`（ViewRootImpl.java:3106）。
3. 把 `mTraversalRunnable` 注册为 Choreographer 的 `CALLBACK_TRAVERSAL` 类型回调（ViewRootImpl.java:3107-3108）。注册动作经 `postCallback()`（Choreographer.java:580）与 `scheduleFrameLocked()`（Choreographer.java:872）走到 `scheduleVsyncLocked()`，由后者调用 `mDisplayEventReceiver.scheduleVsync()` 请求下一个 VSync 信号（Choreographer.java:1270-1273）。Choreographer 不主动等待，它只登记一次请求，VSync 信号由显示子系统在下一个刷新点回送。

> 同步屏障：消息队列中一条 target 为 null 的消息，队列取出它之后只派发异步消息，普通消息被阻塞到屏障移除为止。

插入屏障之后，消息队列只派发异步消息，遍历由此排在普通消息之前执行，`scheduleTraversals()` 之后由 `requestLayout()` 或 `invalidate()` 投递的消息要等遍历结束才处理（ViewRootImpl.java:3088-3105）。

#### 5.2.2 VSync 到来后的回调执行

![](Android显示系统2_-_ViewRootImpl_绘制流程解析_img_05.png)

下一个 VSync 到来时，Choreographer 的 `doFrame()` 按常量值定义的次序执行五类回调：

1. 输入回调 `CALLBACK_INPUT` 最先执行，派发本帧的输入事件（Choreographer.java:311）。
2. 动画回调 `CALLBACK_ANIMATION` 推进按帧更新的动画（Choreographer.java:318）。
3. 系统栏与键盘动画回调 `CALLBACK_INSETS_ANIMATION` 汇总多个 insets 动画的更新，在遍历之前一次性派发给 View 树（Choreographer.java:334）。
4. 遍历回调 `CALLBACK_TRAVERSAL` 负责布局与绘制，在其他异步消息处理完之后执行（Choreographer.java:341）。
5. 收尾回调 `CALLBACK_COMMIT` 处理绘制完成后的收尾操作，此时报告的帧时间会根据遍历耗时更新（Choreographer.java:353）。

执行到遍历回调时，`TraversalRunnable.run()`（ViewRootImpl.java:10806）调用 `doTraversal()`（ViewRootImpl.java:3123）。`doTraversal()` 先把 `mTraversalScheduled` 复位为 false，再移除同步屏障（ViewRootImpl.java:3126），最后进入 `performTraversals()`（ViewRootImpl.java:3127）。移除屏障的动作发生在 `doTraversal()` 内部，被阻塞的普通消息从这一刻起恢复派发，`CALLBACK_COMMIT` 在遍历结束之后才执行。

### 5.3 执行阶段

执行阶段在 VSync 回调内完成窗口尺寸协商，并按测量、布局、绘制的次序走完三个阶段。

![](Android显示系统2_-_ViewRootImpl_绘制流程解析_img_06.png)

`performTraversals()`（ViewRootImpl.java:3574）是类中最长的方法。它先完成窗口尺寸协商，调用 `relayoutWindow()`，调用点在 ViewRootImpl.java:3891，实现于 ViewRootImpl.java:9615。这是一次 Binder 跨进程调用，目标是 system_server 进程中的 WindowManagerService，返回该窗口的 Surface 与最终宽高。

协商完成后依次执行三个阶段，每个阶段都由 ViewRootImpl 的私有方法发起，再派发到 View 树上：

1. `performMeasure()` 确定每个 View 的尺寸（ViewRootImpl.java:5082）。
2. `performLayout()` 确定每个 View 在父容器中的位置（ViewRootImpl.java:5148）。
3. `performDraw()` 派发绘制指令（ViewRootImpl.java:5548），它的内部动作在 5.4 渲染阶段展开。

### 5.4 渲染阶段

渲染阶段把 View 树的绘制指令录制为 DisplayList，交给 RenderThread 执行 GPU 命令，再由 BLASTBufferQueue 提交上屏。

![](Android显示系统2_-_ViewRootImpl_绘制流程解析_img_07.png)

图中只画硬件加速路径。`performDraw()` 最终进入 `draw()`（ViewRootImpl.java:5767），在此处分派出两条绘制路径：

- 硬件加速路径由 `draw()` 中的 `isHardwareEnabled()` 分支选中，判断条件是 `mAttachInfo.mThreadedRenderer` 非空且渲染器已启用（ViewRootImpl.java:5869、5473-5474）。该分支调用 `mAttachInfo.mThreadedRenderer.draw(mView, mAttachInfo, this)`（ViewRootImpl.java:5927），进入 `ThreadedRenderer.draw()`（ThreadedRenderer.java:828）。录制在主线程上完成，`ThreadedRenderer.draw()` 调用 `updateRootDisplayList()`（调用点 ThreadedRenderer.java:831，实现于 731），后者经 `updateViewTreeDisplayList()`（ThreadedRenderer.java:722）调用 `view.updateDisplayListIfDirty()`（ThreadedRenderer.java:727，View.java:24064），把 View 树的绘制指令写入 RenderNode。录制结束后 `syncAndDrawFrame()` 调用本地方法 `nSyncAndDrawFrame()`，把渲染任务交给 RenderThread 后立即返回，不等待 GPU 执行结束（调用点 ThreadedRenderer.java:849，实现于 HardwareRenderer.java:554-555）。RenderThread 完成渲染后，由 BLASTBufferQueue 把缓冲区封装为 Transaction 提交给 SurfaceFlinger 上屏。
- 软件路径是 `isHardwareEnabled()` 为假时的分支 `drawSoftware()`（ViewRootImpl.java:5977），直接调用 `Surface.lockCanvas()` 在 CPU 上绘制。

### 5.5 调用链总结

```
View.invalidate() / requestLayout()
  → ViewRootImpl.scheduleTraversals()            [去重、插入同步屏障、注册回调]
  → Choreographer.postCallback()                 [注册遍历回调，请求下一个 VSync]
  → VSync 到来，doFrame() 按序执行五类回调
  → TraversalRunnable.run() → doTraversal()      [移除同步屏障]
  → performTraversals()
      → relayoutWindow()          [Binder 调用 system_server 的 WindowManagerService]
      → performMeasure() → performLayout()
      → performDraw() → draw()
          → ThreadedRenderer.draw()             [主线程录制 DisplayList]
          → syncAndDrawFrame()                  [JNI 提交 RenderThread]
          → BLASTBufferQueue → SurfaceFlinger   [跨进程提交上屏]
```

## 六、典型场景

本章选取硬件加速渲染一帧并上屏的场景。该场景覆盖调用流的 5.3 执行阶段与 5.4 渲染阶段，是绘制流程的最终输出环节，触发条件是 Choreographer 收到 VSync 信号并回调主线程执行遍历。

一帧内容从绘制指令到屏幕显示经历四段：

1. 缓冲区获取。主线程调用 `performDraw()`，经 `draw()` 分派到 `ThreadedRenderer.draw()`，把 View 树的绘制指令录制为 DisplayList。
2. 缓冲区渲染。RenderThread 通过 JNI 接收 DisplayList，执行 GPU 命令，把内容写入 Surface 对应的缓冲区。
3. 缓冲区提交。RenderThread 渲染完成后，BLASTBufferQueue 取出该缓冲区，封装为 Transaction 提交给 SurfaceFlinger。
4. 缓冲区上屏。SurfaceFlinger 在下一个 VSync 合成各窗口的缓冲区，把结果显示到屏幕。

一帧内容至此完成从应用渲染到屏幕显示的全过程。

## 七、总结

ViewRootImpl 是 Android 框架层中每个窗口唯一对应的绘制调度对象，负责接收重绘请求、对齐屏幕刷新节拍，并按固定次序驱动测量、布局与绘制三个阶段。

关键设计选择集中在四处：

1. VSync 对齐用即时性换取帧率稳定。
2. 请求合并让一帧内的多次调用只执行一次遍历。
3. DisplayList 缓存用内存占用换取录制开销。
4. 主线程与渲染线程分离用跨线程提交的复杂度换取主线程的时间窗。
