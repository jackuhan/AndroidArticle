原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483721&idx=1&sn=3d01036be6f460509ac4d31fb6d6960c&chksm=c3d6b40cf4a13d1a93c023acea2bcd164e776f79a1c3644083397045259f2a921061b50b8637

# Android Binder5- BpBinder创建

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-06-28 07:00

![封面图](Android_Binder5-_BpBinder创建_img_01.jpg)


## 引言

BpBinder 到底有几个创建入口？**整个 libbinder 里，BpBinder 对象的创建入口只有一个——**`ProcessState::getStrongProxyForHandle(int32_t handle)`**。所有场景最终都落到这里。**

## BpBinder 创建的唯一入口

▍ `frameworks/native/libs/binder/ProcessState.cpp:339-408`

```
sp<IBinder> ProcessState::getStrongProxyForHandle(int32_t handle) {
    handle_entry* e = lookupHandleLocked(handle);
    if (e != nullptr) {
        IBinder* b = e->binder;
        if (b == nullptr || !e->refs->attemptIncWeak(this)) {
            sp<BpBinder> bp = BpBinder::PrivateAccessor::create(handle, &postTask);
            e->binder = bp.get();
            result = bp;
        }
    }
    return result;
}
```

先查 `mHandleToObject` 缓存，命不中或在缓存里已经死了，就由 `BpBinder::create(handle)` 创建新的 BpBinder，放 回缓存。每个进程一个 `ProcessState` 单例，所以每个进程对同一个 handle 最多只有一个 BpBinder。那么**谁在调 **`getStrongProxyForHandle`**？** 答案只有两类调用者。

---

## 场景一：`getContextObject()` 拿 handle=0

进程第一次要跟 servicemanager 对话时：

```
BinderInternal.getContextObject()
  → ProcessState::self()->getContextObject(NULL)
    → getStrongProxyForHandle(0)
      → BpBinder::create(0)
```

▍ `frameworks/native/libs/binder/ProcessState.cpp:183-196`

handle=0 每次调 `getContextObject()` → `getStrongProxyForHandle(0)`，后者在进程本地的 `mHandleToObject[0]` 缓存表里查。首次创建 BpBinder(0) 存放到mHandleToObject[0]，后续命中直接返回。所以无论进程里调多少次 `getIServiceManager()`，BpBinder(0) 只造一次。

触发时机：进程里第一 次调用 `ServiceManager.getService()` 或 `addService()` 或任何 SM 接口。

BpBinder(0) 创建后存在哪？在**客户端进程**里：

- Native 层：`ProcessState::mHandleToObject[0]`（wp 缓存），`BinderProxyNativeData::mObject`（sp 强引用）
- Java 层：`ServiceManager.sServiceManager` → `ServiceManagerProxy` → `mRemote` → BinderProxy(0)

Java:   BinderProxy(0)

```
          │ mNativeData (long, 存 native 指针)
          ▼
```

JNI:    BinderProxyNativeData (new 在 native 堆上)

```
          │ mObject = sp<BpBinder>
          ▼
```

Native: BpBinder(0)

## 场景二：读 Parcel 遇到 `BINDER_TYPE_HANDLE`

所有其余场景都走这条路。`Parcel::unflattenBinder()` 从 Parcel 里读出一个 `flat_binder_object`，一看 type 是 `BINDER_TYPE_HANDLE`，就拿里面的 handle 去调 `getStrongProxyForHandle`。

▍ `frameworks/native/libs/binder/Parcel.cpp:461-463`

```
case BINDER_TYPE_HANDLE:
    return finishUnflattenBinder(
        ProcessState::self()->getStrongProxyForHandle(flat->handle), out);
```

这个 `unflattenBinder` 被谁调？就三个地方：

| 调用者 | 典型场景 |
| --- | --- |
| Parcel::readStrongBinder() | 任何从 Parcel 读 IBinder 的动作 |
| AIDL 生成代码 _reply.readStrongBinder() | 跨进程方法返回了一个 IBinder |
| AIDL 生成代码 _data.readStrongBinder() | 跨进程方法参数里带了一个 IBinder |

以 binder demo 里已有的 `add_service` / `native_add` 两个 demo 服务举例：

### 2a. servicemanager 收到 addService

system_server 注册 `add_service`：

```
system_server: ServiceManager.addService("add_service", demoService)
  → writeStrongBinder(demoService)    // BINDER_TYPE_BINDER
  → BpBinder(0).transact(...)
  → kernel → BINDER_TYPE_HANDLE(5)
```

servicemanager 收到后：

```
BnServiceManager::onTransact()
  → _data.readStrongBinder()
    → unflattenBinder → BINDER_TYPE_HANDLE
    → getStrongProxyForHandle(5) → BpBinder(5)
```

▍ `frameworks/native/cmds/servicemanager/ServiceManager.cpp` — `addService()` 里把 BpBinder(5) 存进 `mNameToService["add_service"]`，以后 SM 用它给服务发死亡通知。

BpBinder(5) 存在**servicemanager 进程**的 `mNameToService` 这个 map 里，同时 `ProcessState::mHandleToObject[5]` 缓存了一份 wp。

### 2b. 客户端收到 getService 的返回值

另一个进程要拿 `add_service`：

```
app 进程: ServiceManagerProxy.getService("add_service")
  → BpBinder(0).transact(...)
    → 内核在 reply Parcel 里塞 BINDER_TYPE_HANDLE(7)
  → _reply.readStrongBinder()
    → unflattenBinder → getStrongProxyForHandle(7)
    → BpBinder(7)
```

app 进程拿到 BpBinder(7)，以后跟 `add_service` 通信全靠它。

BpBinder(7) 存在**app 进程**里：native 层 `ProcessState::mHandleToObject[7]` + `BinderProxyNativeData::mObject`，Java 层由调用 `getService` 的业务代码持有返回的 BinderProxy。

### 2c. 跨进程方法参数里有 IBinder

app 调用 `bindService` 时传了一个 `ServiceConnection` 回调：

```
// app 进程
ServiceConnection conn = new MyServiceConnection();  // 本地 Binder
bindService(intent, conn, 0);
```

`conn` 作为参数写进 Parcel（`writeStrongBinder` → `BINDER_TYPE_BINDER`），内核分配 handle=15，改写为 `BINDER_TYPE_HANDLE(15)` 投给 system_server。AMS 收到后：

```
// IActivityManager.Stub.onTransact 反序列化
_data.readStrongBinder();  // ← 触发！
  → unflattenBinder → BINDER_TYPE_HANDLE(15)
  → getStrongProxyForHandle(15)
  → BpBinder(15)
```

▍ `frameworks/native/libs/binder/Parcel.cpp:461-463`

AMS 把 BpBinder(15) 存进 `ServiceDispatcher` → `mServices` map，等 service 启动好了用它回调 `conn.onServiceConnected()`。

## 总结

再来梳理一下 BpBinder 的创建逻辑：

整个 libbinder 里只有一个入口 `ProcessState::getStrongProxyForHandle`。触发分两类：一是进程主动拿 handle=0 跟 servicemanager 建立联系，`getContextObject` 调 `getStrongProxyForHandle(0)` 第一次创建 BpBinder(0)，后续直接命中缓存，就不会再创建；二是从 Parcel 里反序列化出 BINDER_TYPE_HANDLE，驱动传过来 handle 就调 `getStrongProxyForHandle(handle)` 创建对应的 BpBinder。不管是 SM 接收 addService 造出 BpBinder(5)、客户端 getService 拿到 BpBinder(7)，还是 AMS 收 bindService 回调造出 BpBinder(15)，本质都是同一个机制。**主动获取 SM 走场景一，被动接收驱动传递的 handle 走场景二，最终都落到 `getStrongProxyForHandle` 这个唯一入口，每个进程对同一个 handle 只创建一个 BpBinder。** 核心逻辑就是“谁收到 handle，谁就创建 BpBinder ；同个进程， 每个 BpBinder 只创建一次”。
