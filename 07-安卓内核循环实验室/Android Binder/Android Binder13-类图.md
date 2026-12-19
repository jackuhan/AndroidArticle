原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484186&idx=1&sn=fca076f43f11f865eaeed709d95e2730&chksm=c3d6b65ff4a13f492fcd88d9db59ef7b20f0baa1574d50adbcaf3039b891bff6a95d5067907c

# Android Binder13-类图

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-18 00:00

![封面图](Android_Binder13-类图_img_02.jpg)


本文从静态视角用类图的方式再来说明 [AddService](https://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483679&idx=1&sn=e9978c541c966fe8fcf059e10fa5830f&scene=21#wechat_redirect) 涉及的 Binder 对象。

![](Android_Binder13-类图_img_01.png)

binder-four-layer-classdiagram
1. **服务端链**：业务层 `AddService` 继承 `IAddService.Stub`、`IAddService.Stub` 继承 `Binder`；`Binder` 持有 `JavaBBinderHolder`（延迟创建 `JavaBBinder`）；`JavaBBinder` 继承 `BBinder`；`BBinder` 经 `cookie` 对应内核 `binder_node`。
2. **客户端传输链**：`IAddService.Proxy`（业务链）持有 `BinderProxy`，`BinderProxy` 持有 `BinderProxyNativeData`，`BinderProxyNativeData` 持有 `BpBinder(7)`，`BpBinder(7)` 经 `handle=7` 对应客户端进程的 `binder_ref(desc=7)`。
3. **SM 代理链**：`ServiceManagerProxy` 持有 `BinderProxy(handle=0)` → `BinderProxyNativeData` → `BpBinder(0)`。`handle=0` 由内核硬编码保留，是各业务进程共同的前置依赖。

## Java 层

- **IInterface**：所有 AIDL 业务接口的根接口，仅声明一个方法 `asBinder()`（`IInterface.java:23`），用于取得该接口背后的 Binder 对象。`IAddService` 继承它。
- **IAddService**：AIDL 生成的业务接口，声明 `int add(int a, int b)`。它不参与传输，只定义契约；传输机制在 `Binder` 侧。`Stub`（服务端）与 `Proxy`（客户端）都实现该接口，但方式不同：服务端 `Stub` 继承 `Binder`，业务与传输合一；客户端 `Proxy` 只实现接口，把传输委托给 `BinderProxy`。
- **IBinder（Java）**：Java 层传输机制的根接口（`IBinder.java:95`），与业务接口根 `IInterface` 并列。它定义跨进程事务的统一入口 `transact()`（返回 `boolean`），是 `Binder`（本地）与 `BinderProxy`（远端）的公共祖先：`Binder implements IBinder`（`Binder.java:85`）、`BinderProxy implements IBinder`（`BinderProxy.java:51`）。客户端所有 `transact()` 调用都面向 `IBinder` 编程，不区分本地还是远端。
- **AddService**：业务服务端实现类，继承 `IAddService.Stub`（间接实现 `IAddService`），实现 `add(a,b)` 业务逻辑并返回结果。
- **IAddService.Stub**：AIDL 生成的抽象静态内部类，继承 `android.os.Binder` 并实现 `IAddService`。服务端继承该类并实现接口方法；提供 `asInterface()` 把远端 `IBinder` 转换为业务接口（同进程返回自身，跨进程返回 `IAddService.Proxy`）。
- **Binder**：Java 层本地 Binder 基类，是本进程内所有可被远端调用的服务对象的公共祖先。构造函数中执行 `mObject = getNativeBBinderHolder()`（`Binder.java:741`），持有 native 层 `JavaBBinderHolder`，由此形成两种关系：`Stub --|> Binder`（继承）、`Binder *-- Holder`（持有）。
- **IAddService.Proxy**：AIDL 生成的业务代理类，实现 `IAddService` 接口。客户端持有该对象，以本地调用方式调用 `add()`；内部经 `mRemote`（`BinderProxy`）把请求打包为事务发往服务端，是客户端业务链的起点。
- **ServiceManagerProxy**：SM 的业务代理，实现 `IServiceManager`。由 `ServiceManagerNative.asInterface()` 创建（`ServiceManagerNative.java:38`）。客户端调用 `addService()`/`getService()` 最终都经它发起。
- **BinderProxy**：Java 层远端对象代理，实现 `IBinder`。由 `javaObjectForIBinder()` 把 native `IBinder` 封装而成，供 Java 代码持有。其 `transact()` 是客户端所有事务的统一入口

## JNI 层

- **JavaBBinderHolder**：`JavaBBinder` 的持有器。每个 Java `Binder` 构造时创建一个（`android_util_Binder.cpp:464`），内部持有一个弱引用 `wp<JavaBBinder>`。`get()` 执行延迟创建：首次跨进程传递时才通过 `sp<JavaBBinder>::make()` 创建 `JavaBBinder`，后续复用同一实例，避免服务端对象在未跨进程时产生 native 开销。
- **BinderProxyNativeData**：`BinderProxy` 的 JNI 支撑对象（`android_util_Binder.cpp:938`），聚合 `sp<IBinder> mObject`（即 `BpBinder`）与死亡通知链表 `mOrgue`。`BinderProxy` 的 `mObject` 字段指向该对象，接通 Java 代理与 native 代理；归 `NativeAllocationRegistry` 管理，native 内存随 Java 对象回收。

## Native 层

- **JavaBBinder**：继承 `BBinder`，是 Java 服务端对象在 native 层的桥接对象（`android_util_Binder.cpp:337`）。构造时持有 Java 层 `Binder` 的全局引用 `mObject`；内核把事务投递至该对象，其 `onTransact()` 经 JNI `CallBooleanMethod` 回调 Java 的 `Binder.execTransact()`（`android_util_Binder.cpp:407`）。
- **BBinder**：native 层本地对象基类，继承 `IBinder`。`transact()` 为 `final`（`Binder.h:41`），内部转发至虚函数 `onTransact()` 交由子类处理。服务端对象（含 `JavaBBinder`）均继承该类；内核 `binder_node` 的 `cookie` 存储其 `this` 指针。
- **IBinder（Native）**：native 层传输机制的根抽象类（`IBinder.h:52`），与 Java 层 `IBinder` 对应。它定义 `transact()`（返回 `status_t`）等跨进程事务接口，`BBinder`（本地）与 `BpBinder`（远端）均继承它：`BBinder : public IBinder`（`Binder.h:31`）、`BpBinder : public IBinder`（`BpBinder.h:43`）。Java 层 `Binder`/`BinderProxy` 经 JNI 最终都落到 native 侧这两个 `IBinder` 子类上。
- BpBinder(7)：native 层远端代理，继承 `IBinder`（`BpBinder.h:43`）。持有 `handle`，`transact()` 最终把 `handle` 交由 `IPCThreadState` 发往内核，是客户端传输链的 native 起点。
- BpBinder(0)：结构与 `BpBinder(7)` 相同，但 `handle=0` 由内核硬编码保留给 context manager（SM），不经过 `binder_ref` 分配流程，在 `getStrongProxyForHandle(0)` 中直接创建。
- **handle=0（内核保留）**：内核为 SM 分配的固定身份编号。所有进程向 SM 发起事务均携带该编号，内核据此定位 SM 进程，是后续所有流程的前置依赖。

## 内核驱动

- **binder_node**：内核中代表"某进程内本地 Binder 对象"的节点（如 `AddService`、SM）。保存 `ptr`（`weakref_type*`）与 `cookie`（`BBinder*`），由服务端进程经 `flattenBinder()` 的 `flat_binder_object` 登记。进程退出时随 `proc->nodes` 销毁。另有一个 `refs` 字段（`hlist_head`），是所有引用该 node 的 `binder_ref` 组成的链表头，使内核能从服务端对象反查到所有正在使用它的客户端。
- binder_ref(desc=1)：内核中代表"某进程可访问的远端对象"的引用，挂在该进程的 `proc->refs` 链表。`desc` 为该进程内编号（handle）。SM 进程 `desc=1`，指向 `AddService` 的 `binder_node`。它通过自身的 `node_entry`（`hlist_node`）链入 node 的 `refs` 链表，使 node 与 ref 形成双向关系：ref 到 node 是直接指针，node 到各 ref 经链表。
- binder_ref(desc=7)：结构与 desc=1 相同，但属于客户端进程。`desc=7` 由内核按进程独立分配，同样指向 `AddService` 的 `binder_node`；多个客户端的 `desc` 可能不同（3、7 等），但指向同一个 node。它的 `node_entry` 同样链入同一个 node 的 `refs` 链表，因此 `AddService` 的 node 的 `refs` 链表上挂着 2 个 ref（SM 进程一个、客户端进程一个）。
