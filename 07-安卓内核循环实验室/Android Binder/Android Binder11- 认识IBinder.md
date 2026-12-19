原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483804&idx=1&sn=e25f748ecf344ff58d9dd1cc5114be40&chksm=c3d6b4d9f4a13dcf7d789ce4bbaff0603d7df15cb6c1d33c9a978bd94b92256d99e7c2116d7c

# Android Binder11- 认识IBinder

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-07-06 20:32

![封面图](Android_Binder11-_认识IBinder_img_01.jpg)


> IBinder是Android 跨进程通信的基石，掌握 IBinder，就掌握了 Android 系统跨进程协作的钥匙

## 引言

在 Android 开发中，IBinder 是一个既熟悉又陌生的名字。熟悉是因为它无处不在，陌生是因为它藏得太深。无论用AIDL定义跨进程接口，还是调用系统服务（如 ActivityManagerService），背后都是 IBinder 在默默工作。可以说，理解 IBinder，是真正理解 Android 跨进程通信（IPC）机制的第一步。

## IBinder 是什么？

IBinder 是远程对象的基本接口，是 Android 轻量级远程调用机制的核心部分。它专为高性能而设计，既能用于跨进程调用，也支持进程内调用。更直白地说：IBinder 定义了与远程对象交互的抽象协议。它代表了一种跨进程传输的能力，只要实现了这个接口，就能将这个对象进行跨进程传递。

> 不要直接实现这个接口，而应该从 Binder 类派生。这是官方 API 文档的明确建议

## 为什么需要 IBinder？

Android 基于 Linux 内核，每个应用运行在独立的进程中，进程间内存相互隔离。要让不同进程“对话”，就需要跨进程通信机制。Binder 是 Android 的 IPC 方案，而 IBinder 是 Binder 机制在 Java 层的顶层接口。它像一份“合同”，统一了跨进程调用的“语言”和“规则”，无论你在哪个进程、调用什么服务，都遵循这套协议。

## IBinder的核心 API

IBinder 最核心的 API 是一对方法：

- transact() —— 客户端发起调用

```
public boolean transact(int code, Parcel data, Parcel reply, int flags)
        throws RemoteException;
```

客户端通过 transact() 向 IBinder 对象发送调用请求。调用时需传入：

```
code：代表具体方法的“事务码”

data：承载方法参数等数据的 Parcel 对象

reply：用于接收返回数据的 Parcel 对象

flags：控制调用行为，如 FLAG_ONEWAY 表示异步调用

transact() 默认是同步的，会阻塞等待服务端返回结果。
设置 FLAG_ONEWAY 后变为异步。
```

- onTransact() —— 服务端接收处理

```
protected boolean onTransact(int code, Parcel data, Parcel reply, int flags)
        throws RemoteException;
```

服务端通过 onTransact() 接收并处理客户端请求。当 Binder 驱动将请求派发到服务端后，会调用此方法，根据 code 解码 Parcel 中的数据，执行业务逻辑，并将结果写回 reply。

这两个方法构成了 Binder 通信的“协议”：一方通过 transact() 发送，另一方通过 onTransact() 接收。

## Binder 与 BinderProxy

IBinder 有两个主要实现类：

| 类 | 角色 | Native 层对应 |
| --- | --- | --- |
| Binder | 服务端实体 | BBinder |
| BinderProxy | 客户端代理 | BpBinder |
- Binder：服务端对象，当你在 Service 的 onBind() 中返回一个 Binder 子类时，这个对象就代表了一个可被远程调用的服务实体。
- BinderProxy：客户端的“替身”。它并非 Java 代码直接创建，而是在 JNI 层由 javaObjectForIBinder 函数构造。当客户端通过 ServiceManager.getService() 获取服务时，拿到的是一个 BinderProxy，它内部持有指向 Native 层 BpBinder 的指针。客户端调用 BinderProxy.transact()，请求便通过这个指针最终找到BpBinder的mHandle传递给 Binder 驱动。

> 对于调用方来说，本地 Binder 和远程 BinderProxy 的使用方式完全一致——这就是 IBinder 接口“屏蔽进程边界”的威力所在。

## IBinder 的实际应用

1. 系统服务调用

```
IBinder binder = ServiceManager.getService("add_service");
IAddService service = IAddService.Stub.asInterface(binder);
service.add(a, b);
```

自定义服务 AddService的 IBinder 引用被注册在 ServiceManager 中，应用通过包名获取后即可跨进程调用。binder 是 IBinder 类型的对象，它实际上是 BinderProxy 的实例，这个对象代表了一个指向远程 AddService 的原始跨进程引用。它知道如何与远端的 AddService 通信（内部持有 handle），但它本身不包含任何业务方法，无法直接调用 add() 操作。它更像一个“原始通道”

1. AIDL 接口

AIDL 编译器会根据你定义的接口自动生成：

```
服务端 Stub 类（继承 Binder）

客户端 Proxy 类（mRemote 持有 BinderProxy）
```

开发者只需要写业务逻辑，IBinder 和 Binder 驱动的复杂性被完全封装。

1. Service 组件通信

```
public class MyService extends Service {
    private final IBinder mBinder = new MyBinder();
    @Override
    public IBinder onBind(Intent intent) {
        return mBinder;
    }
}
```

Service.onBind() 返回的正是 IBinder 对象(Binder)。客户端通过 bindService() 拿到这个 IBinder（BinderProxy），即可与服务进行跨进程交互。

> 准确的说，同进程通过bindService()拿到的也是 Binder 对象

## 总结

| 维度 | 说明 |
| --- | --- |
| 本质 | 远程对象的基本接口，Binder IPC 的 Java 层顶层接口 |
| 核心方法 | transact()（客户端发起）和 onTransact()（服务端接收） |
| 主要实现 | Binder（服务端）和 BinderProxy（客户端代理） |
| 设计模式 | Proxy-Stub 模式 |
| 关键特性 | 支持跨进程引用传递，同步/异步调用，高性能轻量级 |

IBinder 不仅仅是 Android 源码中的一个接口，它更是整个 Binder 跨进程通信体系的“灵魂”。它通过简洁的 transact/onTransact 协议，屏蔽了进程间通信的复杂性，为 AIDL、系统服务调用、Service 绑定等上层机制提供了稳定而高效的底层支撑。
