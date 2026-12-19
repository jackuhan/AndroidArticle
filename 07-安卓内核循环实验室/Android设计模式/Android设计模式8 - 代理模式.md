原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483931&idx=1&sn=c847b04b7514bcaeb58ba66a1f494ecc&chksm=c3d6b75ef4a13e487e0742a2619b3ddd32acd8b02a49b6a07c0fdc8ab8b7295e7a9ffcc54a58

# Android设计模式8 - 代理模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-08-05 23:59

![封面图](Android设计模式8_-_代理模式_img_03.jpg)


在 Android 开发中，无论是组件间通过 **AIDL / Binder** 进行跨进程通信 ，还是日常使用的 **Retrofit** 网络请求框架 ，背后都有一个极其高频且核心的设计模式——**代理模式（Proxy Pattern）**。

如果你想写出高扩展性的代码，或者希望真正看懂 Android 系统源码与开源库的实现原理，代理模式绝对是必须掌握的“杀手锏” 。今天我们就拆解代理模式！

## 生活故事引入

假设你是一家商业品牌方的市场负责人，想要邀请一位当红明星（**真实目标对象 RealSubject**）来参加一场线下商业发布会。

你通常**无法直接给明星本人打电话**去谈合同细节，因为明星需要专注于艺术创作，不应该被合同谈判、排期核对、出场费结算、现场安保等繁琐琐事干扰。

这时，你会联系明星的**经纪人（代理对象 Proxy）**：

1. **资质审核（前置把关）**：经纪人先确认你们品牌是否有实力、给的预算够不够。
2. **转交任务（核心调用）**：条件谈妥后，经纪人安排明星在发布会当天到场演出。
3. **收尾结算（后置处理）**：活动结束后，经纪人负责开票、收取尾款。

在这个过程中，**经纪人就是代理人，他对外接管了所有的请求**，在不影响明星核心表演功能的前提下，完成了安全校验、商务谈判等增强控制。

这就是**代理模式**的核心本质：**找个中介，通过代理人控制对目标对象的访问，并额外做把关或增强处理。**

## 一张图秒懂模式

代理模式在结构设计上极其清晰，主要包含 **抽象主题 (Subject)**、**真实主题 (RealSubject)** 以及 **代理类 (Proxy)** 三个角色：

![代理模式](Android设计模式8_-_代理模式_img_01.png)

代理模式| 角色 | 职责 | 租房类比 | **Subject（抽象主题）** | 定义真实对象和代理对象的公共接口 | “租房服务”的标准（看房、签约） | **RealSubject（真实主题）** | 真正干活的对象 | 房东（手里有房，能签约） | **Proxy（代理）** | 持有真实对象的引用，控制访问并做额外处理 | 中介（带看、谈价、办手续） | **Client（客户端）** | 通过代理访问真实对象 | 租客（只跟中介打交道）

## Android Framework 真实案例

在 Android 系统架构中，最经典的代理模式运用莫过于 **Binder / AIDL 跨进程通信机制**。

由于 Android 的进程隔离机制，APP 客户端进程无法直接获取服务端进程中对象的内存地址，更无法直接调用其方法。

- **客户端** 持有一个 `Proxy` 代理对象（运行在客户端进程）。
- **服务端** 持有一个 `Stub` 真实对象（运行在服务端进程）。
- 客户端调用 `Proxy` 的方法，`Proxy` 负责将请求参数序列化包装（`Parcel`），通过 Binder 驱动传输给远程进程，最终由服务端的 `Stub` 执行真正业务逻辑。

对于客户端开发者来说，调用 `Proxy` 就像在调用本地方法一样自然！

## Framework 源码解析

为了直观展现，我们先看 **传统代理模式的标准定义代码**，再对比 **AIDL 自动生成的 Binder 源码** 和 **客户端的具体调用方式**。

### 1. 传统代理模式实现方式

#### 步骤 ①：定义抽象主题接口（Subject）

```
// 抽象接口：定义核心业务操作
public interface IShopService {
    void buyItem(String itemName);
}
```

#### 步骤 ②：定义真实主题（RealSubject）

```
// 真实对象：真正执行业务逻辑（如海外专柜买手）
public class RealShopService implements IShopService {
    @Override
    public void buyItem(String itemName) {
        System.out.println("【真实目标】在专柜现场购买了商品：" + itemName);
    }
}
```

#### 步骤 ③：定义静态代理类（Proxy）

```
// 代理类：持有真实对象，控制访问与增强逻辑
public class ShopServiceProxy implements IShopService {
    private final IShopService realService; // 持有真实对象

    public ShopServiceProxy(IShopService realService) {
        this.realService = realService;
    }

    @Override
    public void buyItem(String itemName) {
        // 前置校验/增强处理
        System.out.println("【代理中介】前置处理：核对商品型号与收取定金");
        
        // 核心转发：调用真正业务
        realService.buyItem(itemName);
        
        // 后置收尾/增强处理
        System.out.println("【代理中介】后置处理：清关打包并邮寄给买家");
    }
}
```

### 2. Android AIDL 生成源码剖析

当你编写了一个 `IMyService.aidl` 文件，系统编译后会自动生成对应的 `IMyService.java` 结构：

```
// 1. 抽象主题接口 (Subject)
public interface IMyService extends android.os.IInterface {
    
    // 远程调用方法声明
    public String getProfileData(int userId) throws android.os.RemoteException;

    // 2. 真实主题基类 (Stub 运行在服务端)
    public static abstract class Stub extends android.os.Binder implements IMyService {
        private static final String DESCRIPTOR = "com.example.IMyService";
        
        public Stub() {
            this.attachInterface(this, DESCRIPTOR);
        }

        // 将 Binder 句柄转为接口（判断是否在同一进程，若不在则返回 Proxy）
        public static IMyService asInterface(android.os.IBinder obj) {
            if ((obj == null)) return null;
            android.os.IInterface iin = obj.queryLocalInterface(DESCRIPTOR);
            if (((iin != null) && (iin instanceof IMyService))) {
                return ((IMyService) iin); // 同进程返回真实对象
            }
            return new IMyService.Stub.Proxy(obj); // 跨进程返回代理对象
        }

        @Override
        public boolean onTransact(int code, android.os.Parcel data, android.os.Parcel reply, int flags) {
            // 服务端接收到 Binder 驱动透传的 Parcel，反序列化并调用真正的 getProfileData
            ...
        }

        // 3. 静态代理类 (Proxy 运行在客户端)
        private static class Proxy implements IMyService {
            private android.os.IBinder mRemote; // 持有远程 Binder 的引用句柄

            Proxy(android.os.IBinder remote) {
                mRemote = remote;
            }

            @Override
            public String getProfileData(int userId) throws android.os.RemoteException {
                android.os.Parcel _data = android.os.Parcel.obtain();
                android.os.Parcel _reply = android.os.Parcel.obtain();
                String _result;
                try {
                    _data.writeInterfaceToken(DESCRIPTOR);
                    _data.writeInt(userId);
                    
                    // 代理的核心动作：通过 Binder 驱动向服务端发送 transact 事务
                    mRemote.transact(Stub.TRANSACTION_getProfileData, _data, _reply, 0);
                    _reply.readException();
                    _result = _reply.readString(); // 读取服务端返回的结果
                } finally {
                    _reply.recycle();
                    _data.recycle();
                }
                return _result;
            }
        }
    }
}
```

客户端通过 `ServiceConnection` 绑定服务后，**具体的调用代码**极其简洁：

```
private IMyService mServiceProxy;

private ServiceConnection mConnection = new ServiceConnection() {
    @Override
    public void onServiceConnected(ComponentName name, IBinder service) {
        // 通过 Stub.asInterface 将 IBinder 转化拿到代理对象 Stub.Proxy
        mServiceProxy = IMyService.Stub.asInterface(service);
        
        try {
            // 客户端直接像调用普通本地方法一样发起请求
            String profileInfo = mServiceProxy.getProfileData(1001);
            Log.d("Client", "获取到远程数据：" + profileInfo);
        } catch (RemoteException e) {
            e.printStackTrace();
        }
    }

    @Override
    public void onServiceDisconnected(ComponentName name) {
        mServiceProxy = null;
    }
};
```

## 调用流程图

下图展示了从客户端发起方法调用到远程 Service 真正执行并返回结果的全过程：

![](Android设计模式8_-_代理模式_img_02.png)

## 为什么这样设计

1. 隐藏复杂细节，降低使用门槛： 跨进程通信涉及 Parcel 数据打包、解包、底层 IPC 线程切换、Binder 驱动交互等大量繁琐细节。通过 `Proxy` 代理包装后，客户端开发感知不到任何 IPC 的复杂性，只需“调方法”即可。
2. 遵循单一职责原则 (SRP)： 业务类只需关心核心业务的实现；数据序列化与底层跨进程通信全由代理类负责处理，职责分明 。
3. 遵循依赖倒置原则 (DIP) 与开闭原则 (OCP)： 客户端依赖抽象接口 `IMyService`，无论是本地 Service 还是远程 Service，代理模式使得扩展或者替换实现方案时，客户端代码无须改动 。

## Android 中的更多应用

### 1. Retrofit 网络请求框架（动态代理）

Retrofit 并没有为每个网络接口手写代理类，而是利用 Java 的 **动态代理 (**`Proxy.newProxyInstance`**)** 在运行时生成接口代理对象：

```
ApiService apiService = retrofit.create(ApiService.class);
```

在 `retrofit.create()` 内部，`InvocationHandler` 拦截了你调用的接口方法，解析方法上的 `@GET` / `@POST` 注解以及参数，自动组装成 OkHttp 的 `Request` 发起网络请求。

### 2. ActivityManagerProxy / ActivityManagerNative（AMS 通信）

在早期 Android 源码中，应用侧通过 `ActivityManagerProxy` 代理类与系统进程中的 `ActivityManagerService` 进行 IPC 通信，也是非常标准的静态代理设计。

### 3. WindowManagerImpl 与 WindowManagerGlobal

`WindowManagerImpl` 实现了 `WindowManager` 接口，但它内部将具体的窗口管理任务（如 `addView`、`removeView`）全权代理交给了单例对象 `WindowManagerGlobal` 去执行。

## 一分钟识别该设计模式

当你在看源码或设计方案时，满足以下特征即可快速判断为**代理模式**：

1. **接口相同**：代理类与真正目标类实现了**同一个抽象接口**（或继承同一个基类）。
2. **持有引用**：代理类内部**持有目标类/远端句柄的引用**。
3. **间接调用**：客户端**不直接操作目标类**，而是调用代理类的方法。
4. **功能增强/控制**：代理类在调用目标方法的前后，做了**权限校验、延迟加载、日志记录、缓存或跨进程序列化**等控制。

## 一句话总结

**“隔山打牛控访问，屏蔽细节做增强”**——代理模式通过引入中介代理接管客户端请求，不仅优雅地屏蔽了 Binder 跨进程/网络请求等底层繁琐细节，更在不修改核心逻辑的前提下实现了控制与增强 ！
