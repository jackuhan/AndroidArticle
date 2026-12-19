---
tags: ["Android", "Framework", "Binder", "渲染"]
up: "[[00-设计模式与Android工程专家-MOC]]"
related: ["[[03-创建型模式]]", "[[04-结构型模式]]", "[[05-行为型模式]]", "[[08-性能可观测性与治理]]", "[[13-技术演进方向]]"]
---

> [!note] 相关文档
> 上位索引：[[00-设计模式与Android工程专家-MOC]]
> [[03-创建型模式]] · [[04-结构型模式]] · [[05-行为型模式]] · [[08-性能可观测性与治理]] · [[13-技术演进方向]]

# 七、Android Framework 映射：模式必须服从运行时

## 1. Binder：远程 Proxy/Stub 的完整链路

```text
Client process                         Server process
IInterface / Proxy                     Stub / Service implementation
      |                                      ^
      | Parcel + transact()                  | onTransact()
      +------------ Binder driver -----------+
                                             |
                                   Binder thread pool
```

`AIDL` 生成的 `Proxy` 和 `Stub` 把接口方法转换为 transaction code、`Parcel` 编解码和 `onTransact()` 分发。它同时体现 Proxy、Adapter 和模板式分发。

必须掌握：

- [[07-Android-Framework-映射|Binder]] transaction 有大小限制，大 Bitmap、长列表和大 JSON 应改用文件描述符、共享内存或内容 URI。
- 同步 [[07-Android-Framework-映射|Binder]] 调用阻塞调用线程，主线程调用慢服务会造成卡顿；服务端实现不能假设调用来自主线程。
- 服务端入口通常运行在 [[07-Android-Framework-映射|Binder]] 线程池；需要串行时显式切到 executor/[[07-Android-Framework-映射|Looper]]。
- `RemoteException`、进程死亡、权限校验、接口版本和异常映射都是协议的一部分。
- `oneway` 改变返回语义和调度，不是隐藏耗时和背压的万能开关。

## 2. Android 线程、进程和组件回调

```text
进程
  ├─ Main Looper/MessageQueue：组件生命周期、UI 事件、默认回调
  ├─ Binder thread pool：远程 Binder 入口
  ├─ 自建线程池/协程：后台任务
  └─ RenderThread：部分渲染工作
```

启动远程 `Service` 时，AMS 通过 [[07-Android-Framework-映射|Binder]] 调度目标进程主线程完成组件创建和生命周期回调；客户端对远程接口的同步调用通常在服务端 [[07-Android-Framework-映射|Binder]] 线程处理。不能把“远程 Service 的所有代码都在 [[07-Android-Framework-映射|Binder]] 线程”或“所有组件回调都永远在主线程”当成通用结论，必须结合调用路径、进程和 API 契约。

线程设计要显式定义：dispatcher、队列容量、拒绝策略、取消、超时、线程亲和性、锁顺序和资源释放。裸 `Thread` 缺少这些治理能力，线程池也必须有边界，避免无限队列导致内存和尾延迟失控。

## 3. View 绘制和 SurfaceView

```text
状态变化/子线程
       | post / invalidate
       v
ViewRootImpl.requestLayout / invalidate
       |
Choreographer vsync callback
       |
performTraversals
  -> measure -> layout -> draw
       |
RenderThread / GPU
       |
BufferQueue -> SurfaceFlinger 合成 -> Display
```

`ViewGroup`/`View` 是 Composite；`View.draw()` 固定流程并调用 `onDraw()` 等钩子，体现 Template Method；`invalidate()` 是请求下一帧重绘的通知。`WMS` 管理窗口和层级，`SurfaceFlinger` 负责合成，不能简单描述成 WMS 直接调用每个 View 的 `draw()`。

UI 卡顿要拆分为：主线程 CPU、锁等待、同步 [[07-Android-Framework-映射|Binder]]、磁盘/网络、GC、布局深度、过度绘制、[[07-Android-Framework-映射|RenderThread]] 和 [[07-Android-Framework-映射|SurfaceFlinger]] 合成。只用 `postInvalidate()` 解决跨线程绘制，会掩盖状态数据竞争和 View 生命周期泄漏。

`SurfaceView`/`TextureView` 不是“后台线程直接修改 View”：SurfaceView 提供独立 Surface，应用可在专用线程绘制到该 Surface，[[07-Android-Framework-映射|SurfaceFlinger]] 再参与合成。仍需处理 `surfaceCreated/surfaceChanged/surfaceDestroyed`、线程停止、Buffer 生命周期和 Activity 重建。

## 4. ListView/RecyclerView Adapter

```text
DataSource -> Adapter(Target protocol) -> View/ViewHolder
                              |
                     create / bind / recycle
```

`getCount()`、`getItem()`、`getItemId()`、`getView()` 构成 ListView 适配协议；`BaseAdapter` 提供通用骨架，具体 Adapter 只承担页面特殊绑定。`RecyclerView.Adapter` 明确区分创建与绑定，配合 ViewHolder、Diff、稳定 ID、payload 和预取降低重复工作。

绑定时必须覆盖全部可变 UI 状态，不能依赖上一个 holder 的残留状态。评估 Adapter 优化要看创建数、绑定耗时、布局次数、内存、帧时间和滚动长尾，而不是只看平均 FPS。

## 5. Android 中的模式映射

| 机制 | 模式组合 | 重点风险 |
|---|---|---|
| AIDL 生成代码 | Proxy + Adapter + Template | Parcel、线程池、死亡和版本 |
| View/ViewGroup 树 | Composite + Template | 遍历、布局和递归成本 |
| `View.draw()`/回调 | Template Method | 主线程预算、钩子契约 |
| `RecyclerView.Adapter` | Adapter + 复用 | 完整绑定、稳定 ID、Diff |
| `LiveData`/`Flow` | Observer | 生命周期、背压、线程、粘性 |
| [[07-Android-Framework-映射|OkHttp]] Interceptor | Chain + Decorator | 顺序、超时、异常、重复拦截 |
| [[07-Android-Framework-映射|Repository]]/DataSource | Facade + DIP | 缓存一致性、错误映射 |
| 路由/导航 | Command + Factory | 参数契约、回退栈、恢复 |

---


## 上下文问答增补（2026-10-09）

Android 映射追问：Framework 模式与业务模式如何解耦？
答：把生命周期、Binder、Looper 等平台约束封装在边界层，业务层只依赖稳定端口；验证进程重启、配置变更和后台限制场景。
