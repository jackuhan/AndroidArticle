原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483869&idx=1&sn=e51679a685bf6083afe68b26796f7395&chksm=c3d6b498f4a13d8e1717b02a4a173041b3f3c378ed4e5a61e5c1867928e00524dd6cca59765e

# Android显示系统1 - 总体架构

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-07-22 18:00

![封面图](Android显示系统1_-_总体架构_img_02.jpg)


![Android显示管理总体架构](Android显示系统1_-_总体架构_img_01.jpg)

Android显示管理总体架构

Android Display Framework 负责将应用程序绘制的 UI 最终显示到物理屏幕，其整体架构可以划分为 **七个层次**：

```
Application
    │
Framework(Java)
    │
BufferQueue
    │
SurfaceFlinger
    │
Hardware Composer(HWC2)
    │
HAL
    │
Kernel(DRM/KMS)
    │
Panel
```

整个显示系统遵循 **"绘制（Draw）→ 缓冲（Buffer）→ 合成（Composition）→ 显示（Display）"** 的处理流程。

## Application（应用层）

应用层负责界面的创建和更新，是整个显示系统的数据来源。 主要组件包括： Activity、View / ViewGroup、SurfaceView、TextureView 。

其中：**View**负责普通 UI 控件的绘制，例如： Button、TextView、ImageView、 RecyclerView 。

当 View 内容发生变化时，invalidate() / requestLayout()最终都会通知 Framework当前页面需要重新绘制。因此： Application 层只负责"告诉系统需要刷新"，真正的绘制工作由 Framework 完成。

## Framework（Java Framework）

Framework 层负责整个 UI 的调度，是 Android 图形系统的核心入口。主要包含ViewRootImpl 、Choreographer、RenderThread、Surface 。各阶段职责描述如下：

| 阶段 | 主要职责 | 输出 |
| --- | --- | --- |
| `measure()` | 计算每个 View 的尺寸 | View 的宽高 |
| `layout()` | 确定每个 View 的位置 | View 的坐标 |
| `draw()` | 遍历 View 树，生成绘制命令（Display List） | `RenderNode`    / Display List |
| `ThreadedRenderer.draw()` | 收集并提交绘制命令 | 提交给 `RenderThread` |
| `RenderThread` | 调用 Skia 和图形 API 执行渲染 | GPU 命令 |
| GPU | 光栅化（Rasterization） | `GraphicBuffer`（一帧图像） |

### ViewRootImpl

ViewRootImpl 是应用 UI 与 WindowManager 之间的桥梁。它负责接收 View 的刷新请求、调度 Measure/Layout/Draw、将绘制结果提交到 Surface 。

在 Android16 中，一次界面刷新的入口为：scheduleTraversals() -> performTraversals() -> measure() -> layout() -> draw()

- scheduleTraversals()

当它收到invalidate() / requestLayout()指令以后，不会立即绘制，而是通知 Choreographer，等待下一次 VSYNC。

- performTraversals()

VSYNC 到来以后，开始执行一次完整 Traversal。主要包括：measure() -> layout() -> draw()，因此performTraversals()是整个 Framework 绘制流程的核心函数。

- measure()

计算每个 View 的尺寸。例如：Button 100 × 48dp

- layout()

确定每个 View 在父布局中的位置。例如：x、y、width、height

- draw()

真正开始绘制。绘制完成以后，交给RenderThread。`performDraw()` 调用各级 View 的 `draw()` 方法，生成当前界面的 Display List（绘制命令），随后 `ThreadedRenderer` 将这些绘制命令提交给 `RenderThread`。

### Choreographer

Choreographer 是 Android 的帧调度器。主要作用是接收VSYNC 信号。然后通知：performTraversals()。开始绘制下一帧。它保证所有 UI 更新都与屏幕刷新保持同步。

避免撕裂（Tearing） 和 无效绘制

### RenderThread

RenderThread 是 Android 专门用于图形渲染的线程。主要负责：

- HWUI
- Skia
- OpenGL ES
- Vulkan

Framework 完成 draw() 后，RenderThread 会将绘制命令转换为 GPU 可以执行的渲染命令，通过 Skia 和 OpenGL ES/Vulkan 驱动 GPU 完成光栅化，将最终结果渲染到 `GraphicBuffer` 中，最终生成一帧图像

### Surface

Surface 可以理解为应用程序绘制图像的输出缓冲区。Surface 本身并不负责显示。它负责提供GraphicBuffer Producer。

应用绘制完成后，把 Buffer 放入BufferQueue。

## BufferQueue（图形缓冲层）

BufferQueue 是 Android 图形系统最核心的组件。采用：Producer / Consumer模型。其中Producer 是Surface，Consumer 是SurfaceFlinger，主要职责：

- 管理 GraphicBuffer
- Buffer 生命周期
- 同步 Producer 与 Consumer
- Fence 同步

BufferQueue 将应用绘制与系统合成解耦，保证应用可以继续绘制，而 SurfaceFlinger 同时完成上一帧合成。

## SurfaceFlinger（Native 系统服务）

SurfaceFlinger 是 Android 图形系统的核心服务。运行于surfaceflinger独立进程。主要职责包括：接收各应用提交的 Buffer 、管理所有 Layer 、Layer 合成 、与 HWC2 协作 、输出最终显示画面 。SurfaceFlinger 并不负责应用绘制。它负责整个系统最终画面的生成。

- Layer

每一个 Window，最终都会对应一个Layer。例如： App Window、StatusBar、NavigationBar、Wallpaper ， 最终都会交给SurfaceFlinger统一管理。

- Composition

CompositionEngine负责Layer 合成。决定哪些 Layer由 GPU 合成；哪些由 HWC Overlay 合成。

- Transaction

Window位置、旋转、透明度、缩放等属性修改，统一放入Transaction，下一帧统一提交，保证整个屏幕同步刷新。

## Hardware Composer（HWC2）

Hardware Composer（HWC2）负责：最终硬件合成。主要职责：

- Layer 分配
- Overlay 合成
- GPU Composition
- Client Composition
- 输出 Display

它负责决定哪些 Layer直接由显示硬件完成，哪些交给 GPU。这样可以降低 GPU 占用，减少功耗

## HAL（Hardware Abstraction Layer）

HAL 层负责Framework 与 Vendor 驱动之间的接口。Display 相关主要包括：

- Composer HAL
- Display HAL（亮度、电源等控制）

Framework不会直接操作显示硬件，所有显示控制都会经过 HAL

## Kernel（DRM/KMS）

Kernel 层负责：真正控制显示控制器。Android16 大多数平台采用：Linux DRM/KMS，主要模块： DRM Device、CRTC、Plane、Connector  Encoder ，负责将最终图像输出到：显示控制器。

## Panel（物理屏幕）

最底层就是LCD、OLED、MiniLED等显示面板，负责将Framebuffer转换成真正显示的像素，最终完成整个显示流程。

## 总结

在 Android16 中，一次普通 View 刷新的核心调用流程如下：

```
View.invalidate()
        │
        ▼
ViewRootImpl.scheduleTraversals()
        │
        ▼
等待 VSYNC（Choreographer 调度）
        │
        ▼
ViewRootImpl.performTraversals()
        │
        |
        ▼     
measure()
        │
        ▼
layout()
        │
        ▼
draw()
        │
        ▼
RenderThread
        │
        ▼
Surface
```

这条调用链是后续整个 Display 系列最重要的一条主线。

整个 Android16 Display Framework 可以归纳为：**应用负责产生 UI，Framework 负责组织绘制，BufferQueue 负责缓存图像，SurfaceFlinger 负责合成画面，HWC2 负责硬件显示，Kernel 负责驱动显示控制器，最终由 Panel 将图像显示到屏幕。**这也是后续每一篇源码分析都会围绕展开的主线。
