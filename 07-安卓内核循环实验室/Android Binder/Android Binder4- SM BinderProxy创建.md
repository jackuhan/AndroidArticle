原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483712&idx=1&sn=7bf84c92aa4bdfd025e17749f8ed6616&chksm=c3d6b405f4a13d131e4d0aa7ac4d04acf5a0323e3b910526455ba8a6003de9c6d72e55adb3ab

# Android Binder4- SM BinderProxy创建

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-06-26 07:37

![封面图](Android_Binder4-_SM_BinderProxy创建_img_01.jpg)


## 引言

每个 Android 应用想和 ServiceManager 通信，都要通过一个叫 `BinderProxy(0)` 的东西。它是 Java 层对「远端 Binder 对象」的代理封装，handle=0 是它在 Binder 驱动里的身份证号，在所有进程中预留给 servicemanager。 BinderProxy(0) 的创建穿越三层，涉及七个关键函数：

```
Java:   BinderInternal.getContextObject()
  └─ JNI:   android_os_BinderInternal_getContextObject()
       └─ Native: ProcessState::getContextObject()    
            └─ BpBinder::create(0)
       └─ JNI:   javaObjectForIBinder()
            └─ Java: BinderProxy.getInstance() → new BinderProxy()
```

## Java层 — 触发BinderProxy创建

ServiceManager 的客户端代码：

```
// ServiceManager.java
private static IServiceManager getIServiceManager() {
    if (sServiceManager != null) return sServiceManager;

    sServiceManager = ServiceManagerNative.asInterface(
        BinderInternal.getContextObject()  // ← 这里
    );
    return sServiceManager;
}
```

`BinderInternal.getContextObject()` 是一个 native 方法，声明在 `BinderInternal.java` 中：

```
public static final native IBinder getContextObject();
```

这行代码是整个链条的起点。它通过 JNI 进入 native 层。

## JNI层 — 拿到 BpBinder(0)，包装成 Java 对象

JNI 实现在 `frameworks/base/core/jni/android_util_Binder.cpp`：

```
static jobject android_os_BinderInternal_getContextObject(JNIEnv* env, jclass clazz)
{
    sp<IBinder> b = ProcessState::self()->getContextObject(NULL);
    return javaObjectForIBinder(env, b);
}
```

只有两行代码，下面我们对其展开。

### 2.1 ProcessState::getContextObject()

ProcessState::getContextObject()用来获取或创建 BpBinder(0)。

`ProcessState` 是每个进程的单例，负责管理 Binder 驱动连接和 handle 缓存。

```
// ProcessState.cpp
sp<IBinder> ProcessState::getContextObject(const sp<IBinder>& /*caller*/)
{
    sp<IBinder> context = getStrongProxyForHandle(0);
    // ...
    return context;
}
```

`getStrongProxyForHandle(0)` 内部逻辑：

```
// ProcessState.cpp:339
sp<IBinder> ProcessState::getStrongProxyForHandle(int32_t handle)
{
    std::unique_lock<std::mutex> _l(mLock);

    // handle=0 有特殊处理：全局单例缓存
    if (handle == 0 && the_context_object != nullptr)
        return the_context_object;

    // 查询 handle 缓存表
    handle_entry* e = lookupHandleLocked(handle);

    if (e != nullptr) {
        IBinder* b = e->binder;
        if (b == nullptr || !e->refs->attemptIncWeak(this)) {
            // 缓存无效，创建新的 BpBinder
            sp<BpBinder> bp = BpBinder::PrivateAccessor::create(handle, &postTask);
            e->binder = bp.get();
            if (bp) e->refs = bp->getWeakRefs();
            result = bp;
        } else {
            // 缓存命中，复用已存在的 BpBinder
            result.force_set(b);
            e->refs->decWeak(this);
        }
    }
    return result;
}
```

关键细节：

- handle=0 走全局单例 `the_context_object`，整个进程只创建一次
- 其他 handle 走 `mHandleToObject` 数组缓存，数组下标就是 handle 值
- 使用 `weakref_impl` 的 `attemptIncWeak` 来安全地检测 BpBinder 是否还活着

接下来 `BpBinder::create(0)` 构造 BpBinder 对象：

```
// BpBinder.cpp:270
BpBinder::BpBinder(BinderHandle&& handle, int32_t trackedUid)
    : mStability(0),
      mHandle(handle),     // handle = 0
      mAlive(true),
      mObitsSent(false),
      mObituaries(nullptr),
      mTrackedUid(trackedUid)
{
    extendObjectLifetime(OBJECT_LIFETIME_WEAK);
    IPCThreadState::self()->incWeakHandle(this->binderHandle(), this);
}
```

两个值得注意的设计：

- `extendObjectLifetime(OBJECT_LIFETIME_WEAK)` — 将 BpBinder 的生命周期从「强引用计数归零时析构」改为「弱引用计数也归零时析构」。因为 `handle_entry` 缓存只持有 `weak pointer`，如果用默认的强引用生命周期，最后一个 `sp` 释放后对象立即析构，缓存里的 `wp` 就变成悬空指针。
- `incWeakHandle()` — 向内核 Binder 驱动注册「本进程持有了这个 handle 的引用」。内核维护每个 handle 的引用计数，当某个进程不再引用某个 handle 时，内核可以回收资源。

### 2.2 javaObjectForIBinder()

javaObjectForIBinder()把 BpBinder 包装成 BinderProxy，这是最关键的一步。回到 `android_util_Binder.cpp:962`：

```
jobject javaObjectForIBinder(JNIEnv* env, const sp<IBinder>& val)
{
    if (val == NULL) returnNULL;

    // 如果是本地 Binder（JavaBBinder），直接返回原始 Java 对象
    if (val->checkSubclass(&gBinderOffsets)) {
        jobject object = static_cast<JavaBBinder*>(val.get())->object();
        return object;  // 复用已有的 Java Binder 对象
    }

    // 是远端 Binder（BpBinder），创建 BinderProxy 包装
    BinderProxyNativeData* nativeData = new BinderProxyNativeData();
    nativeData->mObject = val;  // 持有 sp<BpBinder>，保证 native 对象不被释放

    jobject object = env->CallStaticObjectMethod(
        gBinderProxyOffsets.mClass,
        gBinderProxyOffsets.mGetInstance,
        (jlong) nativeData,
        (jlong) val.get()
    );
    // → 调用 BinderProxy.getInstance(nativeData, iBinder)

    return object;
}
```

`BinderProxyNativeData` 是 JNI 层的桥梁结构体：

```
struct BinderProxyNativeData {
    sp<IBinder> mObject;       // 持有 BpBinder*
    sp<DeathRecipientList> mOrgue;
    sp<FrozenStateChangeCallbackList> mFrozenStateChangeCallbackList;
};
```

它存在 native 堆上，被 Java 对象的 `mNativeData` 字段（long 类型）引用。

## Java层 — BinderProxy 对象的诞生

JNI 调用回到 Java 层，进入 `BinderProxy.java`：

```
// BinderProxy.java:456
private static BinderProxy getInstance(long nativeData, long iBinder) {
    BinderProxy result;
    synchronized (sProxyMap) {
        // 用 BpBinder 指针地址做 key 去重
        result = sProxyMap.get(iBinder);
        if (result != null) {
            return result;  // 已存在，复用
        }
        result = new BinderProxy(nativeData);
    }
    // 注册 NativeAllocationRegistry：GC 回收 BinderProxy 时自动释放 native 资源
    NoImagePreloadHolder.sRegistry.registerNativeAllocation(result, nativeData);
    sProxyMap.set(iBinder, result);  // 缓存
    return result;
}
```

`sProxyMap` 是一个自定义哈希表，key 是 `long iBinder`（即 `BpBinder*` 的地址），value 是 `WeakReference<BinderProxy>`。

**去重的意义**：如果同一个 `BpBinder*` 被多次 `readStrongBinder()` 读取，不会重复创建 `BinderProxy`。这保证了 Java 层的对象同一性。

构造器本身极其简洁：

```
// BinderProxy.java:478
private BinderProxy(long nativeData) {
    mNativeData = nativeData;  // 存 native 指针，后续 transact 用它找到 BpBinder
}
```

## 完整调用链（一张表总结）

| 步骤 | 文件 | 函数 | 职责 |
| --- | --- | --- | --- |
| 1 | BinderInternal.java | getContextObject() | Java 入口，native 方法声明 |
| 2 | android_util_Binder.cpp:1042 | android_os_BinderInternal_getContextObject() | JNI 桥接 |
| 3 | ProcessState.cpp:339 | getStrongProxyForHandle(0) | handle 缓存查找/创建 BpBinder |
| 4 | BpBinder.cpp:270 | BpBinder(handle=0) | 构造 BpBinder，注册到驱动 |
| 5 | android_util_Binder.cpp:962 | javaObjectForIBinder() | BpBinder → BinderProxy 包装 |
| 6 | BinderProxy.java:456 | getInstance() | 去重缓存，创建 Java 对象 |
| 7 | BinderProxy.java:478 | BinderProxy(nativeData) | 存储 native 指针 |

## 三个值得深究的设计

### 1. 为什么 handle=0 走全局单例？

SM 是每个进程第一个也是最重要要通信的对象。如果按普通 handle 走数组缓存，数组需要扩容、查找需要遍历。全局单例 `the_context_object` 直接返回，零开销。而且 `BINDER_SET_CONTEXT_MGR` ioctl 在内核侧也把 SM 的 `binder_node` 存入了 `binder_context_mgr_node` 全局指针，handle=0 在内核里也是特殊路径（`else` 分支，O(1)）。

### 2. 为什么用 `extendObjectLifetime(OBJECT_LIFETIME_WEAK)`？

BpBinder 的缓存引用存在 `handle_entry` 中，但缓存的引用是 **weak pointer**，不是 strong pointer。如果 BpBinder 使用默认生命周期（最后一个 `sp` 释放后立即析构），会出现：

```
时刻1: 最后一个 sp<BpBinder> 释放 → BpBinder 析构
时刻2: handle_entry 中的 wp<BpBinder>.promote() → 返回 nullptr
时刻3: 重新创建 BpBinder → 但内核中的 handle 引用计数已被 decWeak 减少
```

`OBJECT_LIFETIME_WEAK` 确保即使所有 `sp` 都释放了，只要 `handle_entry` 中的 `wp` 还在，`weakref_impl` 就不析构，`wp::promote()` 就能安全判断对象是否存活。

### 3. `BinderProxyNativeData` 为什么独立于 BinderProxy 存在？

把 native 数据和 Java 对象分离，是为了配合 `NativeAllocationRegistry`。

当 Java 的 `BinderProxy` 被 GC 回收时，`NativeAllocationRegistry` 会在 finalizer 线程中自动释放 `BinderProxyNativeData`，进而释放 `sp<BpBinder>`。如果 `BpBinder` 被销毁，它会调用 `decWeakHandle()` 通知内核。

整个过程完全自动化——Java 开发者甚至不需要知道 native 侧做了什么。

## 延伸：addService 场景下的 BinderProxy

在实际的 `addService` 流程中，BinderProxy(0) 被包装在 `ServiceManagerProxy` 中：

```
// ServiceManagerNative.java
public static IServiceManager asInterface(IBinder obj) {
    return new ServiceManagerProxy(obj);  // obj = BinderProxy(0)
}
```

`ServiceManagerProxy.addService()` 把 BinderProxy(0) 作为 `mRemote`，通过 `transact()` 发出 `BC_TRANSACTION(handle=0, code=5)` 到内核。内核看 handle=0，直接走 `binder_context_mgr_node` 快捷路径投递给 servicemanager。

这就是 handle=0 的魔力：它不仅是 Java 层的代理对象，更是内核层的一条「绿色通道」。

## 打印

如上流程的打印如下：

```
BINDER_TRACE:      ┌─[Java][ServiceManager.java] getIServiceManager: first call
JavaBinder:           ┌─[JNI][android_util_Binder.cpp] getContextObject: → ProcessState::getContextObject()
libbinder.ProcessState: ├─[Native][ProcessState.cpp] NEW BpBinder(handle=0) at 0x7fe950624360
libbinder.BpBinder:     └─[Native][BpBinder.cpp] ctor: this=0x7fe950624360, mHandle=0
JavaBinder:           │ [JNI][android_util_Binder.cpp] got BpBinder=0x7fe950624360
JavaBinder:             ├─[JNI][android_util_Binder.cpp] javaObjectForIBinder: wrapping BpBinder=0x7fe950624360
BINDER_TRACE:           ├─[Java][BinderProxy.java] NEW BinderProxy, this=0xf947d1f → BpBinder=0x7fe950624360 //this为JVM 给 Java 对象的 hash 标识，指向BinderProxy
JavaBinder:             └─[JNI][android_util_Binder.cpp] BinderProxy jobject=0x7feaf67a801d //jobject是JNI 本地引用句柄，指向BinderProxy
BINDER_TRACE:         └─[Java][ServiceManager.java] done, sServiceManager=android.os.ServiceManagerProxy@6a60e35
```
