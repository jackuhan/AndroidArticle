原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484169&idx=1&sn=149d2a17b63e778352d39fbf22da2fb4&chksm=c3d6b64cf4a13f5af9be53d9e773fe193292b1366a1bcf3a721315d1eade481f9864c61e9817

# IInterface1：Binder 业务接口的公共基接口

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-15 18:00

![封面图](IInterface1：Binder_业务接口的公共基接口_img_02.jpg)


## 引言

`IInterface.java` 源码注释说明："Base class for Binder interfaces. When defining a new interface, you must derive it from IInterface."（第 20 行）。一个仅声明了单一方法 `asBinder()` 的接口，为何被定义为所有 Binder 业务接口的公共基接口？本文以实践系列所使用的 `[IAddService](https://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483679&idx=1&sn=e9978c541c966fe8fcf059e10fa5830f&scene=21#wechat_redirect)`（`interface IAddService { int add(int a, int b); }`）为统一示例，从 AIDL 生成代码和 `IBinder.queryLocalInterface()` 的判定逻辑出发，分析其设计原理。

> 本文所称"业务接口"，指通过 AIDL 或手写定义的、描述服务端提供哪些操作的接口（如 `IAddService` 中的 `add(int, int)`）。与之对应的是传输接口 `IBinder`，它定义的是跨进程通信所需的方法（`transact()`、`linkToDeath()` 等），不涉及具体业务语义。

---

## 一、继承约束：IInterface 是 AIDL 编译器强制的公共基类

![](IInterface1：Binder_业务接口的公共基接口_img_01.png)

> AIDL 生成的 `IAddService` 位于两条继承链的交汇点：左侧链 `IInterface ← IAddService ← Stub/Proxy` 是**业务类型轴**，右侧链 `IBinder ← Binder/BinderProxy` 是**传输类型轴**。`Stub` 通过 `extends Binder` 嵌入右侧链，`Proxy` 通过 `mRemote: IBinder` 关联右侧链。用户编写的 `AddService` 只需 `extends Stub`，即可同时获得 `IInterface` 的业务身份和 `Binder` 的传输能力。

**`IInterface` 是所有 Binder 业务接口的公共基接口**。框架层代码（`queryLocalInterface()` 返回值、`attachInterface()` 入参、`asInterface()` 中间变量）需要一个公共类型来承载所有业务接口实例，`IInterface` 即承担此角色。AIDL 编译器生成的接口（`IAddService`、`IPowerManager` 等）和手写的接口（`IServiceManager` 等）无一例外地 `extends IInterface`；相应接口的两端实现（服务端 `Stub`、客户端 `Proxy`）均 `implements` 该业务接口，从而间接实现 `IInterface`。`IInterface` 是所有这些类型的唯一公共祖先。

以 `IAddService` 为例，其 AIDL 定义仅包含一个业务方法：

```
// IAddService.aidl
interface IAddService {
    int add(int a, int b);
}
```

AIDL 编译器将 `IAddService.aidl` 编译为 `IAddService.java`，`.aidl` 中未声明 `extends IInterface`，该继承由 AIDL 编译器自动注入。同时，编译器在接口内部生成一对嵌套类：

```
// AIDL 生成（Java 后端）
publicinterface IAddService extends IInterface {
int add(int a, int b);

publicstaticabstractclass Stub extends Binder implements IAddService {
// 服务端实现基类：默认实现 add() 抛 UnsupportedOperationException
    }

publicstaticclass Proxy implements IAddService {
private IBinder mRemote;
// 客户端代理：所有方法经 transact() 走跨进程事务
    }
}
```

`IInterface` 本体仅 31 行，完整源码如下：

```
// frameworks/base/core/java/android/os/IInterface.java:23
public interface IInterface {
    /**
     * Retrieve the Binder object associated with this interface.
     * You must use this instead of a plain cast, so that proxy objects
     * can return the correct result.
     */
    public IBinder asBinder();
}
```

▍ `frameworks/base/core/java/android/os/IInterface.java`

`asBinder()` 是 `IInterface` 唯一的抽象方法。注释规定了硬性约束：**通过业务接口获取对应的传输对象，必须使用 `asBinder()`，禁止直接类型强转（plain cast）**。

---

## 二、asBinder()：业务接口到传输对象的统一转换

一个 Binder 对象同时具备两种身份：业务身份（`IInterface` 子接口，例如 `IAddService`）与传输身份（`IBinder`，本端为 `Binder` 实例，远端为 `BinderProxy` 实例）。`asBinder()` 是这两种身份之间的桥接方法。

服务端实现中，`asBinder()` 返回 `this`。AIDL 生成的 `Stub` 继承 `android.os.Binder` 并实现业务接口，而 `Binder` 自身即为 `IBinder`：

```
// AIDL 生成的 IAddService 服务端桩
public static abstract class Stub extends android.os.Binder implements android.os.IAddService
{
    @Override public android.os.IBinder asBinder()
    {
        return this;
    }
}
```

客户端 `Proxy` 中，`asBinder()` 返回持有的远程句柄：

```
// AIDL 生成的 IAddService 客户端代理
privatestaticclass Proxy implements android.os.IAddService
{
private android.os.IBinder mRemote;
    Proxy(android.os.IBinder remote)
    {
        mRemote = remote;
    }
@Overridepublic android.os.IBinder asBinder()
    {
return mRemote;
    }
}
```

两端的实现形态存在本质差异（服务端返回 `this`，客户端返回 `mRemote`），但对外均满足 `asBinder()` 返回 `IBinder` 的契约。

`asBinder()` 在框架中主要有四类调用场景：

1. **跨进程传输**。将业务接口写入 `Parcel` 时，框架调用 `asBinder()` 提取底层 `IBinder`，再经 `writeStrongBinder()` 写入。例如 `Parcel.java:1390`：`writeStrongBinder(val == null ? null : val.asBinder())`。
2. **死亡通知注册**。调用方需要感知服务端进程死亡时，通过 `asBinder()` 获取 `IBinder` 后调用 `linkToDeath()`。例如 `IncidentManager.java:772`：`mIncidentService.asBinder().linkToDeath(...)`。
3. **远端判定**。`Binder.isProxy(IInterface iface)`（`Binder.java:680`）通过 `iface.asBinder() != iface` 判断是否为代理对象——服务端 `Stub` 的 `asBinder()` 返回 `this`，`==` 成立；客户端 `Proxy` 的 `asBinder()` 返回 `mRemote`，`!=` 成立。
4. **索引与判等**。`RemoteCallbackList` 以 `callback.asBinder()` 作为 `HashMap` 的键来索引回调（`RemoteCallbackList.java:150`）；`Messenger` 通过 `mTarget.asBinder().equals()` 和 `mTarget.asBinder().hashCode()` 实现判等（`Messenger.java:81,89`）。

以上四类场景中，调用方持有的变量类型是 `IInterface` 子接口（如 `IAddService`），而非 `IBinder`——业务调用直接走 `service.add(3, 5)`，需要传输操作时通过 `asBinder()` 取出 `IBinder`：

```
IAddService service = IAddService.Stub.asInterface(binder);
// 业务调用：不关心底层是本进程 Stub 还是跨进程 Proxy
int result = service.add(3, 5);
// 传输操作：通过 asBinder() 获取 IBinder
service.asBinder().linkToDeath(deathRecipient, 0);
```

这种解耦正是 `IInterface` 的作用：业务逻辑与传输机制被 `asBinder()` 桥接，调用方无须在本地或远端两种实现之间做分支判断。

---

## 三、queryLocalInterface()：基于 IInterface 的本地 / 远程分发机制

`IInterface` 的实际作用体现在 `IBinder.queryLocalInterface(descriptor)` 所实现的本地 / 远程判定逻辑中。`Binder` 与 `BinderProxy` 对该方法的实现语义完全相反：

```
// frameworks/base/core/java/android/os/Binder.java:796
public @Nullable IInterface queryLocalInterface(@NonNull String descriptor) {
    if (mDescriptor != null && mDescriptor.equals(descriptor)) {
        return mOwner;          // 同进程：返回 attachInterface() 注册的业务接口
    }
    return null;
}
```

▍ `frameworks/base/core/java/android/os/Binder.java`

```
// frameworks/base/core/java/android/os/BinderProxy.java:516
public IInterface queryLocalInterface(String descriptor) {
    return null;                // 跨进程：恒为 null
}
```

▍ `frameworks/base/core/java/android/os/BinderProxy.java`

`mOwner` 由 `Binder.attachInterface(owner, descriptor)`（`Binder.java:306`）写入。服务端实例化时，将自身业务实现（即 `IInterface` 子接口实例）通过此方法注册：

```
// frameworks/base/core/java/android/os/Binder.java:761
public void attachInterface(@Nullable IInterface owner, @Nullable String descriptor) {
    mOwner = owner;
    mDescriptor = descriptor;
}
```

`queryLocalInterface()` 最核心的调用方是 AIDL 生成的 `Stub.asInterface()` 静态方法——每次将 `IBinder` 转换为业务接口时执行一次本地可用性查询。以 `IAddService` 为例：

```
// AIDL 生成的 Stub.asInterface()
publicstatic android.os.IAddService asInterface(android.os.IBinder obj)
{
if ((obj == null)) {
returnnull;
    }
    android.os.IInterface iin = obj.queryLocalInterface(DESCRIPTOR);
if (((iin != null) && (iin instanceof android.os.IAddService))) {
// 同进程：直接返回 Stub 实例，不经过 Binder 驱动
return ((android.os.IAddService) iin);
    }
// 跨进程：封装为 Proxy
returnnew android.os.IAddService.Stub.Proxy(obj);
}
```

> `asInterface()` 是 `IInterface` 与 `IAddService` 的分界线：方法内部用 `IInterface` 作为中转类型（`queryLocalInterface()` 的返回值），对外返回 `IAddService`。调用方从拿到返回值起只与 `IAddService` 交互（`service.add(3, 5)`），不再直接引用 `IInterface` 类型。

由此，框架层形成统一的分派逻辑：`queryLocalInterface()` 返回非 null 表示目标对象位于本进程，可直接调用；返回 `null` 表示目标为远端代理，必须通过 `asBinder()` 发起跨进程事务。该查询仅在 `asInterface()` 转换时执行一次，后续方法调用不再重复。该分发机制的依赖链是单向的：`queryLocalInterface()` 的返回值类型为 `IInterface`，`attachInterface()` 的入参类型也为 `IInterface`。整套本地 / 远程分发逻辑均依赖 `IInterface` 作为公共类型。若没有 `IInterface`，框架层无法使用统一类型承载所有业务接口实例。

---

## 四、端到端分工对照

| 角色 | 形态 | `asBinder()` 返回 | `queryLocalInterface()` |
| --- | --- | --- | --- |
| 服务端 `Stub` | `extends Binder implements IInterface` | `this` | 返回 `mOwner`（本地可用） |
| 客户端 `Proxy` | `implements IInterface`，持有 `BinderProxy` | `mRemote` | 恒为 `null`（走跨进程事务） |

`IInterface` 将服务端与客户端统一约束在同一业务接口类型下，`asBinder()` 则在需要跨进程时负责提取传输对象。

---

## 五、结论

AIDL 编译器会为每个 `.aidl` 文件各自生成一个独立的 Java 接口（`IAddService`、`IPowerManager` 等），这些接口之间没有任何类型关系。但框架层需要一套统一的机制来判定"一个 Binder 对象是本地的还是远端的"、在 Parcel 中序列化它们、注册死亡通知——这些操作的对象类型不能是 `Object`，必须是一个具体的公共类型。`IInterface` 就是这个公共类型。它只声明了 `asBinder()` 一个方法，刚好满足框架层对类型锚点的最低需求，同时不对业务接口做任何约束。

`IInterface` 作为所有 Binder 业务接口的公共基接口，由以下三点支撑：

(1) 所有 AIDL 生成及手写的业务接口均强制继承它；

(2) 两端实现（`Stub` / `Proxy`）均受其契约约束，通过统一的 `asBinder()` 暴露传输对象；

(3) `Binder` 与 `BinderProxy` 的本地 / 远程分发机制以 `IInterface` 为统一的返回值类型与注册类型。

该设计将业务方法定义与跨进程传输解耦，使调用方以 `IAddService` 类型持有引用即可完成业务调用，仅在需要 `linkToDeath()` 等传输操作时通过 `asBinder()` 取出 `IBinder`。
