原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483728&idx=1&sn=5d36270b9f8de8cd8022b26ea75f87ce&chksm=c3d6b415f4a13d03bb3aa46b9a8cdd50903217e898cf902a45d25db3668cab1f0cdfd7bc038e

# Android Binder6- JavaBBinder创建

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-06-28 12:05

![封面图](Android_Binder6-_JavaBBinder创建_img_02.jpg)


![JavaBBinder的创建](Android_Binder6-_JavaBBinder创建_img_01.png)

JavaBBinder的创建

https://dongxiaobai.surge.sh/JavaBBinder-creation-diagram.html

## 引言

前面我们拆解了注册服务时，SM BinderProxy(0) 的创建过程，那是「客户端看服务端」。今天换个视角——当你在 Java 里 `new Binder()` 然后 `addService` 注册服务时，native 层的 `JavaBBinder` 到底怎么来的？

先来对比下BinderProxy与JavaBBinder两个角色：

| 对比项 | BinderProxy | JavaBBinder |
| --- | --- | --- |
| 哪一端 | 客户端 | 服务端 |
| 代表 | 远端 Binder 的代理 | 本地 Binder 的真身 |
| native 类型 | BpBinder | BBinder 子类 |
| 标识 | handle（句柄） | 本地指针 |
| 何时创建 | 首次跟远端通信时 | 首次被写入 Parcel 时 |

也就是说BinderProxy 主管"调别人"，JavaBBinder 主管"被别人调"。分清这两个角色后，我们再来看一下JavaBBinder 的创建，总的来说分两个阶段：

```
阶段一：Java Binder 构造 → 创建 JavaBBinderHolder（空壳）
阶段二：首次跨进程传递 → JavaBBinderHolder.get() → new JavaBBinder()
```

JavaBBinder 是**懒创建**的。`new Binder()` 时只分配了一个 `JavaBBinderHolder` 占位，真正的 `JavaBBinder` 要等到这个 Binder 第一次被写进 Parcel（比如 `addService`）才创建。

## 阶段一：`new Binder()`- 空壳诞生

**[Java] Binder.java**

以 AddService 服务为例，在 AddService 服务端进程中，new AddService() 会创建一个 Java 层的 Binder 服务对象。

```
// frameworks/base/core/java/android/os/Binder.java

private final long mObject;  // 存的是 native JavaBBinderHolder* 指针

public Binder(@Nullable String descriptor) {
    mObject = getNativeBBinderHolder();  // ← native 调用，JavaBBinderHolder*
    // 注册 GC 回收回调
    NoImagePreloadHolder.sRegistry.registerNativeAllocation(this, mObject);
    mDescriptor = descriptor;
}

// @CriticalNative — 极快，不经过 JNI 管理层
private static native long getNativeBBinderHolder();
```

`mObject` 字段名有误导性，它存的不是 `JavaBBinder`，而是 `JavaBBinderHolder*`。

**[JNI] android_util_Binder.cpp**

```
static jlong android_os_Binder_getNativeBBinderHolder(CRITICAL_JNI_PARAMS) {
    JavaBBinderHolder* jbh = new JavaBBinderHolder();
    return (jlong) jbh;       // 把指针当 long 返回给 Java
}
```

`@CriticalNative` 意味着这个 JNI 调用极快——不创建 JNI 栈帧，不切换线程状态，就像普通函数调用一样。只是 `new` 了一个对象。JavaBBinderHolder 是什么？

```
class JavaBBinderHolder {
public:
    sp<JavaBBinder> get(JNIEnv* env, jobject obj);  // 懒创建入口

private:
    Mutex mLock;
    wp<JavaBBinder> mBinder;  // 弱引用缓存，不阻止 JavaBBinder 析构
};
```

一个持有 `wp<JavaBBinder>` 的缓存容器。注意是 **弱引用**——如果没有人强引用 JavaBBinder，它就会被释放，下次 `get()` 重新创建。这是故意的：Java 层 Binder 对象还活着不代表 native JavaBBinder 也要活着，只有真正需要处理跨进程调用时才持有强引用。这就解释了为什么第一阶段不直接创建 JavaBBinder：大部分 `new Binder()` 出来的对象根本不会跨进程传递，提前创建是浪费。

## 阶段二：`addService`- 真正创建 JavaBBinder

继续以 AddService 服务为例， `system_server` 启动时要注册 AddService 服务：

```
new AddService()         → mObject = JavaBBinderHolder*
addService("add_service", svc)   → 触发 JavaBBinder 创建
```

> 此处 mObject 是 java binder 的成员变量

**[Java] addService 层层调用**

```
[Java] ServiceManager.addService(name, service)
  → getIServiceManager().addService(...)
    → ServiceManagerProxy.addService(...)
      → mRemote.transact(ADD_SERVICE_TRANSACTION, data, ...)
        → Parcel.writeStrongBinder(service)    ← 关键！这里触发创建
```

`writeStrongBinder` 把 Java `Binder` 对象写入 Parcel，准备发给 servicemanager。这就是 JavaBBinder 出生的时刻。

**[JNI → Native] Parcel.writeStrongBinder**

```
// frameworks/base/core/jni/android_os_Parcel.cpp
static void android_os_Parcel_writeStrongBinder(JNIEnv* env, jclass,
        jlong nativePtr, jobject object) {
    Parcel* parcel = reinterpret_cast<Parcel*>(nativePtr);
    //ibinderForJavaObject完成 Java Binder → native sp<IBinder>
    parcel->writeStrongBinder(ibinderForJavaObject(env, object));
}
```

**[JNI] ibinderForJavaObject — Java 到 Native 的转换**

```
// android_util_Binder.cpp
sp<IBinder> ibinderForJavaObject(JNIEnv* env, jobject obj) {
    if (env->IsInstanceOf(obj, gBinderOffsets.mClass)) {   // 是 Binder 子类？
        JavaBBinderHolder* jbh = (JavaBBinderHolder*)
            env->GetLongField(obj, gBinderOffsets.mObject); // 读 mObject 字段
        return jbh->get(env, obj);  // ← 触发 JavaBBinder 创建！
    }
    if (env->IsInstanceOf(obj, gBinderProxyOffsets.mClass)) { // 是 BinderProxy？
        return getBPNativeData(env, obj)->mObject;    // 返回已有的 BpBinder
    }
    return NULL;
}
```

`gBinderOffsets.mObject` 就是 Java 层 `Binder.mObject` 字段的 JNI ID。通过它拿到了之前 `new Binder()` 时分配的 `JavaBBinderHolder*`。

**[JNI] JavaBBinderHolder::get() — 双重检查锁创建 JavaBBinder**

```
sp<JavaBBinder> JavaBBinderHolder::get(JNIEnv* env, jobject obj) {
    // 第一次检查：缓存里有没有？
    {
        AutoMutex _l(mLock);
        sp<JavaBBinder> b = mBinder.promote();  // wp 提升，检测对象是否存活
        if (b) return b;                        // 缓存命中，直接返回
    }

    // 缓存失效或首次调用，创建新的
    sp<JavaBBinder> b = sp<JavaBBinder>::make(env, obj);

    // 第二次检查：并发下可能别人先创建了
    {
        AutoMutex _l(mLock);
        sp<JavaBBinder> b2 = mBinder.promote();
        if (b2) return b2;     // 别人已经创建了，用别人的
        mBinder = b;           // 存入缓存（弱引用）
    }
    return b;
}
```

经典的 double-checked locking + wp promote 模式。`mBinder.promote()` 尝试将弱引用提升为强引用，如果 `JavaBBinder` 已经被释放则返回 null，走重新创建逻辑。

**JavaBBinder 构造**

```
//frameworks/base/core/jni/android_util_Binder.cpp

class JavaBBinder :public BBinder {
public:
    JavaBBinder(JNIEnv* env, jobject object)
        : mVM(jnienv_to_javavm(env)), mObject(env->NewGlobalRef(object))
    {
        // NewGlobalRef: 创建一个跨线程/跨调用栈的全局引用，阻止 Java Binder 被 GC
    }

    jobject object() const { return mObject; }

    // 关键！这是 javaObjectForIBinder 识别 JavaBBinder 的凭据
    bool checkSubclass(const void* subclassID) const {
        return subclassID == &gBinderOffsets;
    }

    // 处理客户端发来的 transact
    status_t onTransact(uint32_t code, const Parcel& data,
                        Parcel* reply, uint32_t flags) override {
        JNIEnv* env = javavm_to_jnienv(mVM);
        // 回调到 Java 层 Binder.execTransact()
        jboolean res = env->CallBooleanMethod(mObject,
            gBinderOffsets.mExecTransact, code,
            reinterpret_cast<jlong>(&data),
            reinterpret_cast<jlong>(reply), flags);
        return res ? NO_ERROR : UNKNOWN_TRANSACTION;
    }

    ~JavaBBinder() {
        // 释放全局引用，让 Java Binder 可以被 GC
        JNIEnv* env = javavm_to_jnienv(mVM);
        env->DeleteGlobalRef(mObject);
    }

private:
    JavaVM* const mVM;        // 存 JVM 实例，因为析构可能在其他线程
    jobject const mObject;    // GlobalRef to Java Binder对象
};
```

三个关键设计：

**1. **`NewGlobalRef`

JNI 局部引用只在当前调用栈有效。JavaBBinder 的 `onTransact` 回调可能发生在任意 binder 线程，所以必须用全局引用保持 Java 对象存活。

**2. **`checkSubclass`

这是 `javaObjectForIBinder` 的识别机制。当 native 层拿到一个 `sp<IBinder>` 需要转回 Java 对象时，调用 `val->checkSubclass(&gBinderOffsets)` 判断它是不是 JavaBBinder。如果是，直接用 `object()` 返回缓存的 Java 对象，不需要创建新的 BinderProxy。

**3. **`onTransact`

当客户端调 `BinderProxy.transact()` 后，驱动唤醒服务端线程，BBinder 的 `transact()` 最终调到这个 `onTransact`。它通过 `CallBooleanMethod` 回到 Java 层的 `Binder.execTransact()`，完成 native → Java 的回调。这就是"Binder 线程池"里线程的工作——不断从驱动读 `BR_TRANSACTION`，然后调 `JavaBBinder::onTransact`。

## Parcel 中的 flat_binder_object

当 `writeStrongBinder` 把一个 JavaBBinder 写进 Parcel 时，native 层 Parcel 会创建一个 `flat_binder_object`：

```
┌──────────────────────────────────┐
│  flat_binder_object              │
│    .type = BINDER_TYPE_BINDER    │  ← "我是本地对象"
│    .binder = BBinder*            │  ← 指向 JavaBBinder
│    .cookie = NULL                │
└──────────────────────────────────┘
```

这个 `flat_binder_object` 跟随 `ioctl(BINDER_WRITE_READ)` 进入内核。内核看到 `BINDER_TYPE_BINDER`，就知道发过来的是一手货（本地对象），会创建一个 `binder_node` 挂在发送进程名下，然后在目标进程分配一个 handle（句柄），接收方拿到的是 `BINDER_TYPE_HANDLE`，对应一个 `BpBinder(handle)`。

这就接上了上篇：**JavaBBinder 的诞生是为了跨越进程边界——把自己变成内核能识别的 binder_node，让另一端的进程能拿到 BpBinder(handle)。**

## 完整链路表

| 步骤 | 文件 | 函数 | 层级 |
| --- | --- | --- | --- |
| 1 | Binder.java:741 | Binder(descriptor) → getNativeBBinderHolder() | [Java] |
| 2 | android_util_Binder.cpp:1252 | android_os_Binder_getNativeBBinderHolder() → new JavaBBinderHolder() | [JNI] |
| 3 | ServiceManager.java:257 | addService(name, service) | [Java] |
| 4 | android_os_Parcel.cpp:340 | writeStrongBinder(ibinderForJavaObject(obj)) | [JNI] |
| 5 | android_util_Binder.cpp:999 | ibinderForJavaObject() → 读 mObject → jbh->get(env, obj) | [JNI] |
| 6 | android_util_Binder.cpp:467 | JavaBBinderHolder::get() → sp<JavaBBinder>::make(env, obj) | [JNI] |
| 7 | android_util_Binder.cpp:340 | JavaBBinder(env, obj) → NewGlobalRef | [JNI] |
| 8 | IPCThreadState.cpp:1387 | writeTransactionData(BC_TRANSACTION, ...) → 发往内核 | [Native] |

> JavaBBinder 是服务端的灵魂，它把 Java 的 Binder 对象变成了 native 的 BBinder，让内核能识别、能路由、能被另一端的 BinderProxy 代理。
