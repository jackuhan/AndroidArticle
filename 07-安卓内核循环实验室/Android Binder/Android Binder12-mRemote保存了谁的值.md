原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483808&idx=1&sn=e36be37e29aa5b94d3ceeed32b319fa4&chksm=c3d6b4e5f4a13df37c0ba881bb4e2ed3647dde21d2ed0da2dfa1a4aec9dfbc7a569d4add11c4

# Android Binder12-mRemote保存了谁的值

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-07-07 21:59

![封面图](Android_Binder12-mRemote保存了谁的值_img_01.jpg)


## 引言

之前的文章里我们聊过，客户端通过 `getService()` 拿到的是一个 `BinderProxy`，内部套着 `BpBinder`。但如果看一眼 AIDL 生成的代码，你会发现每个 Proxy 类里都有一个字段叫 `mRemote`，类型写的是 `IBinder`，运行时，`mRemote`里存的到底是什么？是 BinderProxy？BpBinder？还是别的什么？本文来做一次验证。

## 1. mRemote 的定义

每个 AIDL 接口编译后，会生成一个 `Proxy` 内部类。以 `IAddService` 为例，AIDL 接口定义：

```
// IAddService.aidl
interface IAddService {
    int add(int a, int b);
}
```

编译后生成 `IAddService.java`：

▍ `out/soong/.../IAddService.java`

```
public static class Proxy implements IAddService {
    private android.os.IBinder mRemote;

    Proxy(android.os.IBinder remote) {
        mRemote = remote;
    }
    // ...
}
```

所有跨进程方法调用，最终都是靠 `mRemote.transact()` 发出去的：

```
@Override public int add(int a, int b) throws android.os.RemoteException {
    android.os.Parcel _data = android.os.Parcel.obtain();
    android.os.Parcel _reply = android.os.Parcel.obtain();
    int _result;
    try {
        _data.writeInterfaceToken(DESCRIPTOR);
        _data.writeInt(a);
        _data.writeInt(b);
        boolean _status = mRemote.transact(Stub.TRANSACTION_add, _data, _reply, 0);
        _reply.readException();
        _result = _reply.readInt();
    } finally {
        _reply.recycle();
        _data.recycle();
    }
    return _result;
}
```

所以问题就变成了——传给 Proxy 构造函数的 `remote`，到底是什么对象？

## 2. mRemote 的赋值

构造 Proxy 的地方在 `Stub.asInterface()`：

▍ `out/soong/.../IAddService.java` (Stub 内部)

```
public static IAddService asInterface(android.os.IBinder obj) {
    if ((obj==null)) {
        return null;
    }
    android.os.IInterface iin = obj.queryLocalInterface(DESCRIPTOR);
    if (((iin!=null)&&(iin instanceof IAddService))) {
        return ((IAddService)iin);  // 同一进程，直接用本地对象
    }
    return new IAddService.Stub.Proxy(obj);  // 跨进程，new Proxy(obj)
}
```

跨进程调用时，`obj.queryLocalInterface()` 返回 null，走到 `new Proxy(obj)`，`mRemote = obj`。

那调用方传进来的 `obj` 又是什么？

服务的获取来自 `ServiceManager.getService()`：

```
// 典型的客户端代码：
IBinder b = ServiceManager.getService("add_service");
IAddService service = IAddService.Stub.asInterface(b);
```

`getService()` 返回的 `b`，就是这个 `obj`。它是谁？

## 3. getService() 返回BinderProxy对象

▍ `frameworks/base/core/java/android/os/ServiceManager.java:433-434`

```
final IBinder binder =
    getIServiceManager().getService2(name).getServiceWithMetadata().service;
```

`getIServiceManager()` 通过 servicemanager（handle=0）发起 IPC 请求，SM 查到服务后把 reply 写回来。 reply 里带着一个 `flat_binder_object`（handle 号），客户端在反序列化时调用 `Parcel.readStrongBinder()`。

在 native 层，`readStrongBinder()` 走到 JNI：

▍ `frameworks/base/core/jni/android_util_Binder.cpp:962-985`

```
jobject javaObjectForIBinder(JNIEnv* env, const sp<IBinder>& val) {
    // val 是 native 的 BpBinder(handle)
    BinderProxyNativeData* nativeData = new BinderProxyNativeData();
    nativeData->mObject = val;    // sp<BpBinder> 强引用

    // 调用 BinderProxy.getInstance(nativeData, BpBinder指针)
    jobject object = env->CallStaticObjectMethod(
        gBinderProxyOffsets.mClass,
        gBinderProxyOffsets.mGetInstance,
        (jlong) nativeData, (jlong) val.get());
    return object;  // 返回一个 Java BinderProxy 对象
}
```

`BinderProxy.getInstance()` 用一个 `sProxyMap` 做缓存，保证同一个 `BpBinder*` 返回同一个 `BinderProxy` Java 对象：

▍ `frameworks/base/core/java/android/os/BinderProxy.java:456-480`

```
private static BinderProxy getInstance(long nativeData, long iBinder) {
    BinderProxy result;
    synchronized (sProxyMap) {
        result = sProxyMap.get(iBinder);
        if (result != null) {
            return result;  // 缓存命中
        }
        result = new BinderProxy(nativeData);  // new 一个
        sProxyMap.set(iBinder, result);
    }
    return result;
}
```

结论：`getService()` 返回的是一个 `BinderProxy` Java 对象。

```
IBinder b = ServiceManager.getService("add_service");
  |- final IBinder binder = 
  |      getIServiceManager().getService2(name).getServiceWithMetadata().service;
  |     |- jobject javaObjectForIBinder(JNIEnv* env, const sp<IBinder>& val)//解析reply
  |           |- gBinderProxyOffsets.mGetInstance
  |               |- result = new BinderProxy(nativeData);
  \- IAddService service = IAddService.Stub.asInterface(b);
```

---

## 4. BinderProxy 内部指向

`BinderProxy` 的实现很简单，关键就一个 native 指针 `mNativeData`：

▍ `frameworks/base/core/java/android/os/BinderProxy.java:51,483`

```
public final class BinderProxy implements IBinder {
    private final long mNativeData;  // C/C++ 指针: BinderProxyNativeData*

    private BinderProxy(long nativeData) {
        mNativeData = nativeData;
    }
}
```

Java 层的 `BinderProxy` 对象只持有 `mNativeData`，它指向 native 堆上的一块内存 `BinderProxyNativeData`。

`BinderProxyNativeData` 的结构很简单：

```
// android_util_Binder.cpp
struct BinderProxyNativeData {
    sp<IBinder> mObject;  // 实际指向 BpBinder
    // ...
};
```

Java 层 `BinderProxy` → native `BinderProxyNativeData` → `BpBinder(handle)`。

`BpBinder` 是 C++ 对象，持有 handle 号（内核分配的引用句柄），通过 `BpBinder::transact()` 发起 `ioctl(BINDER_WRITE_READ)`。

整个链路：

```
Proxy.mRemote (Java)
  = BinderProxy (Java, IBinder实现类)
    → mNativeData (long, 指向native内存)
      → BinderProxyNativeData.mObject (C++)
        = sp<BpBinder> (C++, 持有handle号)
          → ioctl(BINDER_WRITE_READ) → 内核驱动
```

## 5. 加日志验证

为了验证上面的结论，在以下关键位置加了 BINDER_TRACE 日志

### 验证点 ①：`ServiceManager.rawGetService()` — 看 getService 返回的类型

```
// ServiceManager.java
Log.e("BINDER_TRACE", "  ├─[Java][ServiceManager.java] rawGetService(" + name + ")"
        + " binder=" + binder
        + " binder.class=" + (binder != null ? binder.getClass().getName() : "null"));
```

输出结果：

```
07-07 10:43:23.431  3101  3101 E 
BINDER_TRACE:   ├─[Java][ServiceManager.java] rawGetService(add_service) 
binder=android.os.BinderProxy@d13b88a binder.class=android.os.BinderProxy
```

验证结果：`getService()` 返回的确实是 `BinderProxy`，不是 `Binder`

### 验证点 ②：`ServiceManagerProxy` 构造函数 — 看 mRemote 赋了什么

```
// ServiceManagerNative.java - ServiceManagerProxy 构造函数
Log.e("BINDER_TRACE", "  ├─[Java][ServiceManagerNative.java] ServiceManagerProxy()"
        + " mRemote=" + remote
        + " mRemote.class=" + remote.getClass().getName());
```

Servicemanager 本身的 proxy 也是这么构造的——`mRemote` 就是传进来的 `BinderProxy`。

输出结果：

```
07-07 10:42:48.183   951   951 E 
BINDER_TRACE:   ├─[Java][ServiceManagerNative.java] ServiceManagerProxy() 
mRemote=android.os.BinderProxy@a5199a8 mRemote.class=android.os.BinderProxy
```

验证结果：Proxy 的 mRemote 字段存的就是 `BinderProxy` 对象。

### 验证点 ③：`BinderProxy.getInstance()` — 看 BinderProxy 和 BpBinder 的映射

▍ `frameworks/base/core/java/android/os/BinderProxy.java:462-468`

```
// 缓存命中:
Log.e("BINDER_TRACE", "  ├─[Java][BinderProxy.java] cache HIT, BpBinder=0x"
        + Long.toHexString(iBinder));
// 新建:
Log.e("BINDER_TRACE", "  ├─[Java][BinderProxy.java] NEW BinderProxy, this=0x"
        + Integer.toHexString(System.identityHashCode(result))
        + " → BpBinder=0x" + Long.toHexString(iBinder));
```

输出结果：

```
未命中：
07-07 10:43:23.431  3101  3101 E 
BINDER_TRACE:   ├─[Java][BinderProxy.java] NEW BinderProxy, 
this=0xd13b88a → BpBinder=0x79405d227d70

命中：
07-07 12:56:12.366  3101  3101 E 
BINDER_TRACE:   ├─[Java][BinderProxy.java] cache HIT, 
BpBinder=0x79405d227d70
```

可以看到每个 `BinderProxy` 都对应一个 native 的 `BpBinder*` 地址。同一个 `BpBinder*` 只会创建一次 `BinderProxy`，后续命中缓存。

## 7. 总结

`mRemote` 存的是 `BinderProxy`，不是 `BpBinder`，也不是 `Binder`。

类型关系：

```
IBinder (接口)
├── Binder (本地对象基类)        → localBinder() 返回 this
│   └── JavaBBinder (native 子类) → 跨进程的服务端实体
└── BinderProxy (代理对象)       → queryLocalInterface() 总是返回 null
    └── 内部持有 mNativeData → BinderProxyNativeData → BpBinder(handle)
```

`asInterface()` 的判断逻辑：

```
obj.queryLocalInterface(descriptor)
├── 返回非 null → 同一进程，obj 是 Binder 本地对象，不需要 Proxy
└── 返回 null   → 跨进程，obj 是 BinderProxy，new Proxy(obj)
```

这就是 `mRemote` ，看 AIDL 生成的 Proxy 代码就知道：每个 `mRemote.transact()` 调用，走的都是 `BinderProxy.transact()` → `BpBinder::transact()` → `ioctl(BINDER_WRITE_READ)` 这条路。
