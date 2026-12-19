原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483734&idx=1&sn=1c24a810e8609dbeab285564839dd7bf&chksm=c3d6b413f4a13d0564d6a37b53c1d386b81fdca81ddd43ab7028b3817cfade4efd34b7fd1237

# Android Binder7-binder组件

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-06-28 18:00

![封面图](Android_Binder7-binder组件_img_01.jpg)


## 引言

一个 Binder 对象，在四层架构里分别是哪些结构体？Java 层叫 Binder 和 BinderProxy，native 层叫 BBinder 和 BpBinder，内核层又冒出 binder_node 和 binder_ref——到底谁对应谁？今天把这些结构体理一理。

> Binder 对象在四层里是同一个东西的不同分身。本地对象（服务端）和远端代理（客户端）各有一套结构体对，一一映射到 Java/JNI/Native/Kernel 每一层

## 服务端：本地 Binder 的结构体链

以AddService为例，作为服务提供方，`new AddService()` 之后发生什么：

```
Java:   Binder                           ← new 出来的 Java 对象
          │ mObject (long)
          ▼
JNI:    JavaBBinderHolder                ← new Binder() 时创建的空壳
          │ get()
          ▼
Native: JavaBBinder (extends BBinder)    ← 首次跨进程传递时才创建
          │ 内核通过flat_binder_object.type识别这货是"本地对象"
          ▼
Kernel: binder_node                      ← ioctl 后内核创建的节点
        (挂在 binder_proc->nodes 红黑树上)
```

▍ `frameworks/base/core/java/android/os/Binder.java` — `mObject` 字段存 `JavaBBinderHolder*`

▍ `frameworks/base/core/jni/android_util_Binder.cpp:340` — `JavaBBinder` 类，`extends BBinder`，`onTransact()` 通过 `NewGlobalRef` 回调 Java 层

▍ `drivers/android/binder.c` — `binder_node`，核心字段：`ptr`、`cookie`（从 `flat_binder_object` 写入）、`proc`（所属进程）、`refs`（引用列表）

> Java Binder → JavaBBinderHolder → JavaBBinder(BBinder) → binder_node。*

## 客户端：远端代理的结构体链

作为调用方，拿到一个服务代理时：

```
Java:   BinderProxy                     ← Java 层可见的代理对象
          │ mNativeData (long)
          ▼
JNI:    BinderProxyNativeData           ← new 在 native 堆上的桥梁
          │ mObject = sp<BpBinder>
          ▼
Native: BpBinder(handle)                ← 只记一个 handle 号
          │ 用到时告诉内核 "target = handle"
          ▼
Kernel: binder_ref                      ← 内核为该进程创建的引用
        (挂在 binder_proc->refs_by_desc 红黑树上)
```

▍ `frameworks/base/core/java/android/os/BinderProxy.java:478` — `BinderProxy(nativeData)`，存 mNativeData 字段

▍ `frameworks/base/core/jni/android_util_Binder.cpp:976-979` — `BinderProxyNativeData`，`mObject` 是 `sp<BpBinder>`，唯一强引用

▍ `frameworks/native/libs/binder/BpBinder.cpp:270` — `BpBinder(BinderHandle handle)`，构造函数只存 handle 号

▍ `drivers/android/binder.c` — `binder_ref`，核心字段：`desc`（handle 号）、`node`（指向对应 binder_node）、`proc`（本进程）

> Java BinderProxy → BinderProxyNativeData → BpBinder(handle) → binder_ref

## 反向路径：从内核往上走

上面的两条线是"创建时"的数据流——Java 往下穿过 JNI/Native 进内核。反过来，**数据从内核往上走时**同样会穿过这些结构体，不过方向相反：

**反向一：客户端拿到远端代理（比如 `getService` 返回时）**

```
Kernel: binder_ref(desc=7)  ← 内核给这个进程分配的引用
          │ flat_binder_object: type=HANDLE, handle=7
          ▼
Native: BpBinder(7)         ← Parcel::unflattenBinder() 创建
          │ sp<BpBinder>
          ▼
JNI:    BinderProxyNativeData ← javaObjectForIBinder() 创建，mObject = BpBinder(7)
          │ CallStaticObjectMethod → BinderProxy.getInstance()
          ▼
Java:   BinderProxy           ← 业务代码拿到它
```

▍ `frameworks/native/libs/binder/Parcel.cpp:461-463` — `case BINDER_TYPE_HANDLE` 创建 BpBinder

▍ `frameworks/base/core/jni/android_util_Binder.cpp:962` — `javaObjectForIBinder()` 包成 BinderProxy

**反向二：服务端收到别人对它的调用（`transact` 到达时）**

```
Kernel: binder_node          ← 内核找到目标节点
          │ BR_TRANSACTION
          ▼
Native: BBinder::transact()  ← binder_node 的 cookie 字段指向 BBinder*
          │ virtual onTransact()
          ▼
JNI:    JavaBBinder::onTransact() → CallBooleanMethod  ← 回到 Java
          │ Binder.execTransact(code, data, reply, flags)
          ▼
Java:   Binder.execTransact() → onTransact()  ← AIDL Stub 在此处理业务逻辑
```

▍ `drivers/android/binder.c` — `binder_thread_read()` 里 `BR_TRANSACTION` 分支，`cookie` 就是 `BBinder*`

▍ `frameworks/base/core/jni/android_util_Binder.cpp:340` — `JavaBBinder::onTransact()`，`CallBooleanMethod` 回调 `execTransact`

> 所以结构体关系不是单向箭头，是双向桥：往下走是创建和注册，往上走收数据。同一套结构体，两个方向都有穿行

## 内核里的两个关键结构体

- `binder_proc`

每个使用 Binder 的进程对应一个binder_proc。挂在全局的 `binder_procs` 哈希表里。核心字段：

`nodes`：本进程拥有的 binder_node 红黑树

`refs_by_desc`：本进程持有的 binder_ref（按 handle 号查）

`threads`：本进程参与 binder 通信的线程红黑树

- `binder_thread`

每个参与 binder 通信的线程对应一个binder_thread。挂在 `binder_proc->threads` 上。核心字段：`todo`（待处理事务链表）、`transaction_stack`（事务调用栈）。

▍ `drivers/android/binder.c` — `binder_proc`，大约在结构体定义区；`binder_thread` 同理

> 四层结构体的对应关系就这些。后面可以就 `binder_node` 和 `binder_ref` 的引用计数：binder_node 的 `local_strong_refs` 和 `local_weak_refs` 到底什么区别，什么情况下 binder_node 会被真正销毁做探讨
