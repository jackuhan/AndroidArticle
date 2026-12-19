原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483739&idx=1&sn=8d278c81fd18ca100c2bf6bede59f1cc&chksm=c3d6b41ef4a13d08a2f0ddeaa89ebef4b56780574abb104085c14f3724b3a57a208618fd192f

# Android Binder8-获取服务(java)

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-06-29 19:00

![封面图](Android_Binder8-获取服务java_img_01.jpg)


## 引言

客户端 `getService("add_service")` 拿到的到底是什么？`BpBinder` 在哪创建的？`getService`** 返回的 Binder 对象是一个 BinderProxy，里面套着 BpBinder。BpBinder 不是在发送请求时创建的，而是在客户端读 reply Parcel 时，由 **`unflattenBinder()`** 根据内核分配的 handle 号现造的。**

## 阶段一：客户单端发送 getService 请求

客户端调 `ServiceManager.getService("add_service")`，走缓存未命中，进 `rawGetService`：

▍ `frameworks/base/core/java/android/os/ServiceManager.java:430-434`

```
private static IBinder rawGetService(String name) throws RemoteException {
    final IBinder binder =
            getIServiceManager().getService2(name).getServiceWithMetadata().service;
    // ...
}
```

`getIServiceManager()` 返回的是 `ServiceManagerProxy`，底层通过 `BinderProxy(0)` 跟 servicemanager 通信。AIDL 生成的 proxy 代码把 `getService2` 调用打包成 Parcel，走 `BpBinder(0).transact()` 发出去。

这里没有创建新 BpBinder——用的是已有的 `BpBinder(0)`，handle=0 是 servicemanager 的固定句柄。

## 阶段二：servicemanager 查表

内核把请求投给 servicemanager，SM 在 `mNameToService` map 里查到 `"add_service"`。这个 map 里存的是 `sp<IBinder>`，实际指向 `BpBinder(5)`——这是当初 `addService` 注册时 SM 侧创建的。

▍ `frameworks/native/cmds/servicemanager/ServiceManager.cpp`

SM 把 `BpBinder(5)` 写进 reply Parcel：`writeStrongBinder` → `flattenBinder`。因为 BpBinder 的 `localBinder()` 返回 null，走 `BINDER_TYPE_HANDLE` 分支，填 handle=5 和 flags=0。

## 阶段三：内核层处理

服务端（如 ServiceManager）通过 `BC_REPLY` 返回服务引用时，回复的 `Parcel` 中携带了一个类型为 `BINDER_TYPE_HANDLE`、值为 `5` 的 `flat_binder_object`。内核在 `binder_transaction()` 中识别后，会在 ServiceManager 的 binder_proc 进程的红黑树中按句柄 `5` 查找到对应的 `binder_ref`，并找到其指向的全局 `binder_node`（该节点挂在 `system_server` 名下，指向 `JavaBBinder`）。随后，驱动在目标客户端进程中新建一个 `binder_ref`，分配一个本地有效的句柄号（例如 `7`），并将原 `flat_binder_object` 改写为 `type=BINDER_TYPE_HANDLE, handle=7`，最终才将修改后的数据投递给客户端。这一过程体现了 Binder 的核心设计精髓：句柄是进程级别的局部索引，不同进程中看似不同的门牌号（`5` 和 `7`）实则指向内核中同一个全局的 `binder_node` 实体。同时，驱动在创建新引用时会递增 `binder_node` 的引用计数，确保只要客户端持有该句柄，对应的服务实体就不会被销毁。

---

## 阶段四：客户端读 reply——BpBinder 诞生

当客户端进程收到内核发出的 `BR_REPLY` 事务后，IServiceManager.aidl 生成的 `Proxy` 代码会调用 `_reply.readStrongBinder()`，经由 `Parcel::unflattenBinder()` 识别出其中 `flat_binder_object` 的类型为 `BINDER_TYPE_HANDLE`，并提取出内核刚刚分配的句柄号（例如 `7`）。随后，系统会调用 `ProcessState::getStrongProxyForHandle(7)`，在当前进程的 `mHandleToObject` 缓存中根据句柄号查找对应的 `IBinder` 对象——首次访问时缓存未命中，便会通过 `BpBinder::create(7)` 新创建一个 `BpBinder` 对象并将其存入缓存；若后续再次获取同一服务，则直接返回缓存的 `BpBinder` 实例，避免重复创建。

▍ `frameworks/native/libs/binder/Parcel.cpp:461-463`

```
case BINDER_TYPE_HANDLE:
    return finishUnflattenBinder(
        ProcessState::self()->getStrongProxyForHandle(flat->handle), out);
```

在 `BpBinder` 构造的同时，它还会通过 `IPCThreadState` 向 Binder 驱动发送一条隐含的 `BC_ACQUIRE` 命令，告知驱动该客户端已持有对此服务的引用，从而将驱动中对应 `binder_node` 的强引用计数增加 1，确保只要该 `BpBinder` 在客户端存活，`system_server` 进程中的真实服务实体（`JavaBBinder`）就不会被销毁。至此，一个远程 Binder 引用已完整地从内核句柄转化为用户空间可操作的 `BpBinder` 代理对象，为后续的跨进程方法调用做好了准备。

## 阶段五：native BpBinder → Java BinderProxy

拿到 `sp<BpBinder>` 后，`javaObjectForIBinder()` 把它包成 Java 对象：

▍ `frameworks/base/core/jni/android_util_Binder.cpp:979-985`

```
BinderProxyNativeData* nativeData = new BinderProxyNativeData();
nativeData->mObject = val;  // sp<BpBinder>(7) 强引用
jobject object = env->CallStaticObjectMethod(
    gBinderProxyOffsets.mClass, gBinderProxyOffsets.mGetInstance,
    (jlong) nativeData, (jlong) val.get());
```

Java 层 `BinderProxy.getInstance()` 查 `sProxyMap`——首次也不命中——`new BinderProxy(nativeData)`，存入 `sProxyMap`。
之后同一个 `BpBinder(7)` 再调 `javaObjectForIBinder`，直接命中缓存，返回同一个 BinderProxy。

▍ `frameworks/base/core/java/android/os/BinderProxy.java:456-478`

返回到 `rawGetService`，`getService("add_service")` 拿到 `BinderProxy(7)`，塞进 `sCache`。以后再调 `getService("add_service")`，直接命中缓存，不再走 IPC。

`getService` 做了两件事：通过 BpBinder(0) 发请求，然后在读 reply 时根据内核给的 handle 号创建新 BpBinder（"add_service"）。后续可聊聊这个新 BpBinder 的引用计数——它被 BinderProxyNativeData 和 ProcessState 两边同时引用，什么时候才算真正死了？
