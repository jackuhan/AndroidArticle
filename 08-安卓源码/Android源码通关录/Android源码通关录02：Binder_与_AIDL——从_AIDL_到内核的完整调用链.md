原文地址：http://mp.weixin.qq.com/s?__biz=MzU0NTkxOTM2MQ==&mid=2247484891&idx=1&sn=0a0f9abd7cf04b678fbaf2aac95df407&chksm=fb64dd35cc135423d9cc80f97ce91f89254d08daef1916beed79de022dbdfd63960e590624b0

# Android源码通关录02：Binder 与 AIDL——从 AIDL 到内核的完整调用链

公众号：Android镇魔司 | 作者：阿杰m | 发布时间：2026-11-06 15:46

![封面图](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_36.jpg)

同一个 APK 里的两个进程，能否像调用普通 Java 方法一样完成一次加法？可以，但方法调用背后需要传递参数、定位对象、安排线程，再把结果或失败送回。Binder 与 AIDL 正是理解这条路径的入口。

![分隔空间中的一次请求](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_01.png)

## 2.1 从进程隔离建立 Binder 整体模型

### 为什么普通 Java 对象引用不能跨进程使用

一个 Java 引用只在所属进程和运行时中有意义。客户端进程持有的对象地址，不能直接当作另一个进程中的对象地址调用；两个进程有各自的地址空间和对象生命周期。

IPC 是进程间通信。对一次 add(7, 8)，跨进程需要解决至少四个问题：找到服务端对象、传递参数、在服务端执行、把结果或失败送回来。Binder 提供 Android 上常用的一套 IPC 机制；AIDL 则描述双方约定的接口并生成大量样板代码。官方 AIDL 概念

AIDL 不是网络协议，也不会把任意 Java 对象自动变成远程对象。参数类型、序列化方式、对象引用与生命周期仍需要遵守接口规则。

### 用一次加法认识六个角色

| 名称 | 含义 | 在示例中的位置 |
| --- | --- | --- |
| 客户端 | 发起请求的一方 | MainActivity 所在进程的工作线程 |
| 服务端 | 执行业务的一方 | DemoService 所在的 remote 进程 |
| ICalculator | 双方同意的方法集合 | AIDL 声明的接口 |
| Proxy | 客户端的接口实现，把方法调用转成事务 | 生成的 ICalculator.Stub.Proxy |
| Stub | 服务端入口，按事务编号读取参数并调用实现 | 服务端继承 ICalculator.Stub |
| Binder Driver | 在 Kernel 中管理对象、传输与调度的实现 | /dev/binder 等接口背后的实际 Driver |

Parcel 是参数与结果的承载格式和工具，transaction code 区分接口中的不同方法。Proxy 将参数写进 Parcel；Stub 按双方约定的顺序读出，调用业务，再写入返回内容。

这里的 Android Service 是应用组件，负责服务生命周期和绑定；Binder 是它交给客户端的通信对象。两者经常一起出现，但不是同一个概念，一个 Service 也不天然等于一个系统 ServiceManager 注册项。

### 先看整体架构 各层分别负责什么

上面的 Proxy、Stub 和 Driver 分别位于哪里？先把一次远程 add(7, 8) 放回 Android 的分层架构：**客户端在自己的进程里打包请求，内核负责把事务交给目标进程，服务端再在自己的进程里还原方法调用。**

下面按本章的 **Java AIDL + Kernel Binder** 场景画出整体架构。它展示组件位置和主要交接关系，省略逐函数细节；JavaBBinderExt 是本文源码版本中的服务端 JNI 桥接类。图例区分业务事务、同步回复和引用获取；层带表示职责，进程标记表示执行空间，两者不能互换。

![Binder 整体架构：客户端与服务端的 Java、JNI、libbinder 层，以及内核 Driver 和 ServiceManager 的位置](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_02.png)

图中的 **BC_TRANSACTION / BC_REPLY 是进程提交给 Driver 的请求 / 回复命令，BR_TRANSACTION / BR_REPLY 是 Driver 向进程交付事务 / 回复时使用的命令**。用户空间通过 ioctl 的 BINDER_WRITE_READ 接口交换这些协议命令；具体封装与处理在 2.5～2.7 展开。

**先读业务请求通路，再沿回复通路回到调用方。** 客户端先调用本地 Proxy，Proxy 借助 Parcel 把参数编码成约定格式；BinderProxy 经 JNI 找到 Native 代理，libbinder 再通过 ioctl 把事务提交给 Driver。Driver 定位目标 Binder，把请求数据交付给服务端，并安排接收线程处理。服务端由 libbinder 经 JNI 回到 Java，Stub 解包后调用真正的 add 实现。

**结果返回仍然需要一次 Binder 回复。** 服务端把结果写入 reply Parcel，经 Native 层提交 BC_REPLY；Driver 将它交给等待的客户端线程，客户端代理读出 15，原来的 Java 调用才返回。完整的两端返回栈在 2.7 展开。

### 沿一次同步调用看总时序

从绑定已经完成、客户端持有远端业务引用的状态开始，跟踪一次 add(7, 8)。横向分组标出进程与执行空间，纵向阶段贯穿发起、交付、执行业务、返回和本次传输的收尾。

![一次同步 add 从 Java 到 Driver、再返回原线程并归还接收缓冲区的完整时序](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_03.png)

沿图只问四件事：当前谁在执行，事务指向哪个对象，参数放在哪里，下一步由谁接住。客户端的 Java、JNI 和 libbinder 调用沿原工作线程向下；Driver 将工作排给服务端后，服务端自己的接收线程才进入 Stub。**同步回复回到原调用线程，不需要另建业务 callback。**

图中的接收缓冲区分别由接收方负责归还。本版本同步分支先清空服务端请求数据，再发送回复；客户端读出结果后，finally 回收 Parcel 数据，方法才真正返回。命令写入与 Driver 处理还需分开，对象引用则继续留给后续调用。绑定、业务 callback 与死亡通知是另有前提的路径，分别在 2.8、2.9、2.11 展开。

#### 按层理解职责 不必一开始记住所有类

| 层次 | 主要职责 | 用加法示例理解 |
| --- | --- | --- |
| Java 业务与 AIDL 生成代码 | 定义并实现业务接口，按统一约定编码、解码和分派方法 | 客户端 Proxy 写入 7 和 8；服务端 Stub 读出后调用 add |
| Java Binder 与 JNI | 把 Java 的 Binder、Parcel 与 Native 对象关联起来，连接 Java 和 C++ 调用入口 | BinderProxy 把请求送入 Native；JavaBBinderExt 把收到的调用带回服务端 Java |
| Native libbinder | 管理代理、本地 Binder、事务协议和接收循环；ProcessState 保存进程级状态，IPCThreadState 保存线程级通信状态 | BpBinder 持有访问远端对象的 handle，IPCThreadState 负责发送、等待或处理收到的命令 |
| Kernel Binder Driver | 管理跨进程对象引用、事务缓冲区和工作队列，完成目标定位、数据交付与线程唤醒 | 根据客户端的 handle 找到目标 node 和所属进程，把请求交给可处理它的线程 |

Parcel 横跨这些层：Java 有供生成代码使用的 Parcel API，Native 有对应的数据容器；Driver 按事务携带的普通数据和对象元数据处理传输。**Driver 处理的是事务编号、字节数据和 Binder 引用等信息，计算 7 + 8 的 Java 业务逻辑仍在服务端执行。**

#### ServiceManager 与 bindService 在架构中的位置

**先取得 Binder 引用，再通过它调用业务，是两件不同的事。** 图中的 ServiceManager 是一种服务发现入口：系统服务可按名称登记自己的 Binder，使用方再按名称查询。登记和查询本身也通过 Binder 通信；取得目标引用后，普通业务事务直接面向目标 Binder，由 Driver 交付。

本章 Demo 使用另一条入口：客户端的 bindService 请求由 system_server 中的 ActivityManagerService / ActiveServices 协调；服务端执行 onBind 后交出业务 Binder，再经系统管理链路交给客户端。因此，**system_server 和 ServiceManager 都不是每次 add 调用都要经过的业务中转站**。图聚焦取得引用后的调用，组件绑定的完整过程见 2.8。

#### 用架构图判断线程与对象的位置

Java、JNI、Native 是代码层次，客户端、服务端则是进程角色。客户端向下经过 JNI 和 libbinder，通常仍由原调用线程执行；服务端接收循环收到事务后，才在服务端接收线程中进入 Java Stub。同步调用的客户端线程会等待回复，两边没有共享同一个 Java 对象或同一个线程。

同一个进程也可以同时拥有远端代理和本地 Binder。注册业务 callback 后，服务端通过代理调用客户端，客户端就成为这次反向事务的接收方；回调实体有自己的 Binder node，详见 2.9。由此可见，**客户端和服务端是某次调用中的角色，不是进程永久不变的身份。**

AIDL 编译器在构建时生成 Proxy 和 Stub，没有参与运行时的消息转发；图中的 Java、JNI、libbinder 也不表示调用必须经过 HAL。本图对应的公开说明见 官方 Binder 概览；本章选定版本的类名与实现分别在 2.4、2.5、2.6、2.7 对照源码展开。

### 对象 引用和 handle 怎样对应

服务端的本地 Binder 对象由 Driver 中的节点等结构表示；另一个进程拿到的是对该对象的引用，其用户空间代理使用本进程中的 handle。handle 是进程内有意义的描述值，不能把一个进程打印出的数字直接当作另一个进程的同一对象。

Binder 对象参数和文件描述符也不能靠复制整数完成跨进程传递，Driver 需要转换对应引用或为接收方安装有效描述符。因此普通数据与对象元数据需要分别处理。

### 先在整条使用过程里定位自己

一个应用先获取业务引用，再发起调用；需要主动通知时，客户端再把独立的 callback 引用交给服务端。下面画业务关系，跨进程箭头都经过 Binder Driver，详细协议在 2.4～2.7 展开。

![先在整条使用过程里定位自己的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_04.png)

这是一条学习顺序示意，省略启动失败与各异步阶段的并发。业务 callback 是后面的扩展；基础加法 Demo 没有注册它。

| 进程与线程 | 本章负责的动作 | 线程交接怎样发生 |
| --- | --- | --- |
| 客户端主线程 | 发起绑定、接收连接回调、更新界面 | 普通绑定的 ServiceDispatcher 通过 Handler 分发连接通知 |
| 客户端工作线程 | add、sleep 等同步调用，callback 注册请求 | 应用显式 worker.execute；同步回复返回原调用线程 |
| 客户端 Binder 接收线程 | 接收业务 callback、连接通知的 Binder 事务 | Driver 交付后由 libbinder/JNI 分发；界面更新另用 Handler |
| system_server 的 Binder 处理线程 | 管理组件绑定、转交接口引用 | 系统接口事务的接收者 |
| 服务端主线程 | 创建 Service、onBind、组件销毁 | ActivityThread 的消息分发 |
| 服务端 Binder 接收线程 | 执行远程业务 Stub 方法 | 应用运行时准备的 Binder 接收循环 |
| callback 扩展的服务端工作线程 | 排队计算、通过代理调用客户端 callback | 示例自己的 Executor；不是 Driver 自动创建的 Java 业务线程 |

后面的图继续使用这些角色名称。**Java 到 JNI 不代表切线程；进入 ioctl 不代表切到服务端；线程交接要找到队列、等待与唤醒的位置。**

### 阅读底层代码需要的最少术语

Parcel 同时提供写入、读取及相应数据容器，双方遵守同一参数顺序。JNI 连接 Java 与 Native 方法；C++ 的 sp 保持强引用，wp 是可尝试提升的弱引用。ioctl 向设备提交控制请求，mmap 建立内存映射。首次阅读只需理解用途，具体对象地址与字段关联在 2.10 集中解释。

整体模型已经说明各方的分工。下面准备设备与源码位置，再让最小加法示例成为后续源码分析的观察对象。

## 2.2 定位各层源码

第一章解决了取得源码、编译和运行的问题。现在先确认设备可用，并找到 Binder 相关目录，不需要重新完整编译 Android。

本文基于 android17-release 的用户空间源码与文末列出的 Kernel 阅读基线；源码摘录、生成代码和教学片段分别标明。

本文使用普通应用的 Java AIDL 与 Kernel Binder IPC。AIDL 也有 C++、NDK、Rust 等后端；后端决定生成代码的语言与库依赖，不表示所有 Java 调用都会经过某个 HAL。AIDL 后端说明

### 认识本章的源码分布

| 位置 | 本章会读什么 | 它解决的问题 |
| --- | --- | --- |
| system/tools/aidl | Java 代码生成器 | 把接口声明生成 Proxy、Stub 和编解码代码 |
| frameworks/base/core/java/android/os | Binder、BinderProxy、Parcel、ServiceManager | Java 对象与 IPC 接口 |
| frameworks/base/core/jni/android_util_Binder.cpp | Binder JNI 与 JavaBBinderExt | Java 与 Native 对象之间的桥梁 |
| frameworks/native/libs/binder | BpBinder、IPCThreadState、ProcessState、Parcel | 用户空间协议、线程状态与 Driver 交互 |
| frameworks/native/cmds/servicemanager | Native ServiceManager | 按名称登记和查询系统 Binder 服务 |
| 匹配的 Kernel 源码 drivers/android | C Binder 或 Rust Binder | 事务、引用、缓冲区、排队与唤醒 |

## 2.3 写一个双进程 AIDL 示例并运行

这个示例使用一个 APK、两个进程。Activity 在默认进程，Service 通过 android:process=":remote" 放入另一个进程。两者通常拥有相同应用 UID，但 PID 不同；因此不需要两个 APK 也能观察真实跨进程调用。

### 创建独立示例模块

#### AndroidManifest.xml

```
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.binderdemo">
    <uses-sdk android:minSdkVersion="28" />
    <application android:label="Binder Demo"
        android:debuggable="true"
        android:theme="@android:style/Theme.Material.Light.NoActionBar">
        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <service android:name=".DemoService"
            android:process=":remote" android:exported="false" />
    </application>
</manifest>
```

process 的冒号前缀表示应用私有进程名。Service 没有对其他应用导出，但同一应用的 Activity 可以显式绑定。debuggable 用于后面的 run-as 实验，不用于生产应用配置。

#### src/com/example/binderdemo/ICalculator.aidl

```
package com.example.binderdemo;

interface ICalculator {
    int add(int a, int b);
    int getServerPid();
    void sleepSync(int millis);
    oneway void sleepOneway(int millis);
}
```

前三个方法是同步调用；最后一个用 oneway 声明单向调用。它返回 void，也不提供本次业务的返回 Parcel。oneway 的线程行为要在跨进程条件下观察，同进程时不自动变成异步。

#### src/com/example/binderdemo/DemoService.java

```
package com.example.binderdemo;

import android.app.Service;
import android.content.Intent;
import android.os.Binder;
import android.os.IBinder;
import android.os.Process;
import android.os.SystemClock;
import android.os.Trace;
import android.util.Log;

public final class DemoService extends Service {
    private static final String TAG = "BinderDemoServer";

    private void record(String event) {
        Log.i(TAG, event + " pid=" + Process.myPid()
                + " tid=" + Process.myTid()
                + " thread=" + Thread.currentThread().getName()
                + " callingUid=" + Binder.getCallingUid());
    }

    private void pause(String kind, int millis) {
        Trace.beginSection("BinderDemo." + kind);
        try {
            record(kind + " begin");
            SystemClock.sleep(Math.max(0, Math.min(millis, 2000)));
            record(kind + " end");
        } finally {
            Trace.endSection();
        }
    }

    private final ICalculator.Stub binder = new ICalculator.Stub() {
        @Override public int add(int a, int b) {
            Trace.beginSection("BinderDemo.add");
            try {
                record("add(" + a + "," + b + ")");
                return a + b;
            } finally {
                Trace.endSection();
            }
        }
        @Override public int getServerPid() { return Process.myPid(); }
        @Override public void sleepSync(int millis) { pause("sync", millis); }
        @Override public void sleepOneway(int millis) { pause("oneway", millis); }
    };

    @Override public IBinder onBind(Intent intent) {
        record("onBind");
        return binder;
    }
}
```

onBind 返回实际的 Stub 实例。add 等接口方法记录当前进程与线程；pause 用有上限的休眠模拟耗时业务，不代表实际服务应该主动阻塞。onBind 是组件生命周期回调，远程接口方法则由 Binder 分发，两者的线程不能混为一谈。

#### src/com/example/binderdemo/MainActivity.java

```
package com.example.binderdemo;

import android.app.Activity;
import android.content.ComponentName;
import android.content.Context;
import android.content.Intent;
import android.content.ServiceConnection;
import android.os.Bundle;
import android.os.IBinder;
import android.os.Process;
import android.os.RemoteException;
import android.os.SystemClock;
import android.os.Trace;
import android.util.Log;
import android.widget.TextView;
import java.util.NoSuchElementException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public final class MainActivity extends Activity {
    private static final String TAG = "BinderDemoClient";
    private final ExecutorService worker = Executors.newSingleThreadExecutor();
    private IBinder remoteBinder;
    private boolean needsUnbind;
    private final IBinder.DeathRecipient death = () -> record("binderDied");

    private void record(String event) {
        Log.i(TAG, event + " pid=" + Process.myPid()
                + " tid=" + Process.myTid()
                + " thread=" + Thread.currentThread().getName());
    }

    private void runCalls(ICalculator calculator) {
        Trace.beginSection("BinderDemo.runCalls");
        try {
            record("serverPid=" + calculator.getServerPid());
            record("add result=" + calculator.add(7, 8));
            long begin = SystemClock.elapsedRealtime();
            calculator.sleepSync(1200);
            record("sync returned elapsedMs=" + (SystemClock.elapsedRealtime() - begin));
            begin = SystemClock.elapsedRealtime();
            calculator.sleepOneway(1200);
            record("oneway returned elapsedMs=" + (SystemClock.elapsedRealtime() - begin));
        } catch (RemoteException e) {
            Log.e(TAG, "RPC failed", e);
        } finally {
            Trace.endSection();
        }
    }

    private final ServiceConnection connection = new ServiceConnection() {
        @Override public void onServiceConnected(ComponentName name, IBinder binder) {
            record("connected binderClass=" + binder.getClass().getName());
            remoteBinder = binder;
            ICalculator calculator = ICalculator.Stub.asInterface(binder);
            try {
                binder.linkToDeath(death, 0);
            } catch (RemoteException e) {
                Log.e(TAG, "server died before linkToDeath", e);
                return;
            }
            worker.execute(() -> runCalls(calculator));
        }
        @Override public void onServiceDisconnected(ComponentName name) {
            record("onServiceDisconnected");
            remoteBinder = null;
        }
    };

    @Override public void onCreate(Bundle state) {
        super.onCreate(state);
        TextView text = new TextView(this);
        text.setText("Binder Demo：通过 logcat 查看双进程与线程日志。");
        setContentView(text);
        final boolean accepted;
        try {
            accepted = bindService(new Intent(this, DemoService.class),
                    connection, Context.BIND_AUTO_CREATE);
        } catch (SecurityException e) {
            unbindService(connection);
            Log.e(TAG, "bindService denied", e);
            return;
        }
        needsUnbind = true;
        record("bindService accepted=" + accepted);
        if (!accepted) {
            unbindService(connection);
            needsUnbind = false;
        }
    }

    @Override public void onDestroy() {
        if (remoteBinder != null) {
            try { remoteBinder.unlinkToDeath(death, 0); }
            catch (NoSuchElementException ignored) { }
        }
        if (needsUnbind) unbindService(connection);
        worker.shutdown();
        super.onDestroy();
    }
}
```

**本例区分请求是否被接受与连接是否需要清理。** 固定版本的 Context 契约要求 bindService 返回 true、false 或抛出 SecurityException 后都配对 unbindService；ContextImpl 在向系统请求前已登记本地连接。这里返回 false 或抛出 SecurityException 时立即解绑；成功接受请求后在 onDestroy 解绑。配套基础版、callback 与生命周期示例采用相同的配对清理方式。**后文历史日志与 Trace 对应当时的程序，不能作为当前清理代码已经复测的证据。**绑定与解绑契约

bindService 的布尔结果只说明绑定请求是否被接受，拿到 Binder 要等 onServiceConnected。该回调中取得接口并注册死亡通知，然后把同步调用放到 Executor 的工作线程；主线程不会因此等待那段模拟耗时业务。

### 先用半页看懂绑定和调用的关系

本例有两个阶段：先用 bindService 建立组件连接，从 onServiceConnected 得到远端 IBinder；再用 asInterface 包装业务接口并发起 add。**连接建立只交付引用，后续 add 直接指向服务端业务 Binder。** 系统管理接口负责协调绑定，Driver 负责实际跨进程传输。

onBind 在服务端主线程运行，onServiceConnected 默认回到客户端主线程；示例随后用 worker.execute 主动安排业务调用。服务端 add 则由 Binder 接收线程执行。先记住这几处线程位置，再运行示例；具体绑定链路在 2.8，全部线程位置见 整体模型。示例中的 Trace.beginSection/endSection 只给实验增加可定位区间，分析方法在 2.12。

### 安装并启动本轮 APK

无论采用哪种构建路径，先确认 chapter2_apk 指向本轮生成文件，再在所选设备运行：

```
"$chapter2_adb" -s "$chapter2_serial" install -r "$chapter2_apk"
"$chapter2_adb" -s "$chapter2_serial" shell am force-stop com.example.binderdemo
"$chapter2_adb" -s "$chapter2_serial" shell am start -W \
  -n com.example.binderdemo/.MainActivity
```

安装应返回 Success，启动应成功。这一步只更新实验应用，不重建系统镜像；使用同一测试密钥方便后续覆盖安装。

### 观察第一次调用

Activity 连接后自动执行一次测试，不需要点击界面。用有限时间窗口查看并保存日志：

```
timeout 8 "$chapter2_adb" -s "$chapter2_serial" logcat -v threadtime \
  -s BinderDemoClient:I BinderDemoServer:I '*:S' \
  | tee "$chapter2_run/first-run.log"
"$chapter2_adb" -s "$chapter2_serial" shell pidof com.example.binderdemo
"$chapter2_adb" -s "$chapter2_serial" shell pidof com.example.binderdemo:remote
```

timeout 到期返回 124 表示观察窗口结束，不表示应用失败。logcat 会包含缓冲区旧日志，重复实验时按本轮 PID 和时间区分。预期观察如下，PID、TID 与耗时不要照抄：

```
connected binderClass=android.os.BinderProxy
serverPid=<与客户端不同的 PID>
add result=15
sync returned elapsedMs=<包含约 1200 ms 业务等待>
oneway returned elapsedMs=<通常明显短于同步耗时>
```

服务端还应出现 sync、oneway 的 begin/end。oneway 客户端返回不代表服务端已经 end，具体日志先后受调度影响。耗时只是辅助观察，不能用一个固定毫秒阈值证明实现正确。

现在可以把示例中的接口、方法与执行位置对应起来：客户端使用哪个接口，服务端执行什么方法，双方在哪个进程与线程。下面再拆开生成代码和源码中的每一层。

## 2.4 从生成代码理解 Proxy 与 Stub

先暂时放下类名，回到上一节的问题：**calculator.add(7, 8) 为什么能得到 15**。本节认识 Java 两端；2.5 看发送，2.6 看 Driver 交付，2.7 再回到服务端和返回值。

### 先看一次调用 再读代码

下图展示一次成功的**跨进程同步调用**。纵向表示每个参与者内部的阅读顺序，横向箭头表示交接；中间省略了协议确认、错误和资源释放，不是每个内部函数的逐条 Trace。

![先看一次调用 再读代码的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_05.png)

**先抓住三个动作：Proxy 写参数，Stub 读参数并调用实现，Proxy 读返回值。** Driver 帮双方找到对象、传递数据与安排执行，不认识 Java 方法名 add。

后面的正文按**客户端发送、Driver 交付、服务端执行、结果返回**展开。先读通这一条请求与回复，再深入对象创建、引用传递和回收。

### 生成自己的接口代码

示例模块构建会自动调用 AIDL 编译器。也可以在上一节已准备好的 Host 终端执行下列命令，单独查看生成结果。生成文件单独保存，不复制回手写 src 与同名 AIDL 一起参与编译，避免重复定义。

```
"$chapter2_top/out/host/linux-x86/bin/aidl" --lang=java --min_sdk_version=28 \
  -I "$chapter2_demo/src" -o "$chapter2_run/generated" \
  "$chapter2_demo/src/com/example/binderdemo/ICalculator.aidl"
rg -n 'asInterface|TRANSACTION_add|transact|FLAG_ONEWAY|onTransact' \
  "$chapter2_run/generated/com/example/binderdemo/ICalculator.java"
```

执行后，可以在记录目录的 generated/com/example/binderdemo/ICalculator.java 中找到生成结果。我们在 AIDL 中只声明了四个方法，生成器却补出了接口实现、参数读写和事务分发代码。下面先把这个文件完整展开，看看这些代码怎样组织在一起，再沿一次 add 调用逐段阅读。

### ICalculator.java 完整生成源码

首次阅读可先扫下面的结构表，再直接跳到 asInterface 与 add 的分段讲解；复习时可以停在完整文件里对照。

这个文件延续了前面的通信模型：**Proxy 负责把方法调用写成请求，Stub 负责从请求中读出参数并调用业务实现，接口标识与事务编号让双方按同一套规则配合。** 它们都由 AIDL 生成，不需要我们逐个手写。

第一次阅读完整文件时，可以先根据下面的分工找到对应位置。Default 是一个返回默认值或不执行动作的生成实现；上一节 DemoService 中覆写 add 的对象继承自 Stub，实际加法会进入我们自己的实现。

| 文件中的部分 | 与前面示例的关系 |
| --- | --- |
| 接口方法、DESCRIPTOR、TRANSACTION 常量 | 描述双方约定的方法、接口标识与事务编号 |
| Stub 构造与 asInterface | 关联本地接口，把拿到的 IBinder 转成 ICalculator |
| Proxy 的四个方法 | 接住客户端的方法调用，写参数、提交事务并处理响应 |
| Stub.onTransact | 接住交付的事务，读参数、调用服务端实现并写响应 |
| Default | 提供默认实现，便于与本例实际使用的 Stub 实现区分 |

**建议先找到 asInterface，再把 Proxy.add 与 Stub.onTransact 的 add 分支对照起来看。** sleepSync 与 sleepOneway 可以留到后面的对照实验中比较。下面保留本章示例的完整生成结果，也可打开单独的 Java 文件查阅；不同生成器版本或 SDK 选项可能带来写法差异，以自己的生成结果为准。生成规则的源码入口是 generate_java_binder.cpp。

```
/*
 * This file is auto-generated.  DO NOT MODIFY.
 * Using: aidl --lang=java --min_sdk_version=28 -I src -o ../AIDL生成源码 src/com/example/binderdemo/ICalculator.aidl
 *
 * DO NOT CHECK THIS FILE INTO A CODE TREE (e.g. git, etc..).
 * ALWAYS GENERATE THIS FILE FROM UPDATED AIDL COMPILER
 * AS A BUILD INTERMEDIATE ONLY. THIS IS NOT SOURCE CODE.
 */
package com.example.binderdemo;
public interface ICalculator extends android.os.IInterface
{
  /** Default implementation for ICalculator. */
  public static class Default implements com.example.binderdemo.ICalculator
  {
    @Override public int add(int a, int b) throws android.os.RemoteException
    {
      return 0;
    }
    @Override public int getServerPid() throws android.os.RemoteException
    {
      return 0;
    }
    @Override public void sleepSync(int millis) throws android.os.RemoteException
    {
    }
    @Override public void sleepOneway(int millis) throws android.os.RemoteException
    {
    }
    @Override
    public android.os.IBinder asBinder() {
      return null;
    }
  }
  /** Local-side IPC implementation stub class. */
  public static abstract class Stub extends android.os.Binder implements com.example.binderdemo.ICalculator
  {
    /** Construct the stub and attach it to the interface. */
    @SuppressWarnings("this-escape")
    public Stub()
    {
      this.attachInterface(this, DESCRIPTOR);
    }
    /**
     * Cast an IBinder object into an com.example.binderdemo.ICalculator interface,
     * generating a proxy if needed.
     */
    public static com.example.binderdemo.ICalculator asInterface(android.os.IBinder obj)
    {
      if ((obj==null)) {
        return null;
      }
      android.os.IInterface iin = obj.queryLocalInterface(DESCRIPTOR);
      if (((iin!=null)&&(iin instanceof com.example.binderdemo.ICalculator))) {
        return ((com.example.binderdemo.ICalculator)iin);
      }
      return new com.example.binderdemo.ICalculator.Stub.Proxy(obj);
    }
    @Override public android.os.IBinder asBinder()
    {
      return this;
    }
    @Override public boolean onTransact(int code, android.os.Parcel data, android.os.Parcel reply, int flags) throws android.os.RemoteException
    {
      if (code >= android.os.IBinder.FIRST_CALL_TRANSACTION && code <= android.os.IBinder.LAST_CALL_TRANSACTION) {
        data.enforceInterface(DESCRIPTOR);
      }
      switch (code)
      {
        case TRANSACTION_add:
        {
          int _arg0;
          _arg0 = data.readInt();
          int _arg1;
          _arg1 = data.readInt();
          int _result = this.add(_arg0, _arg1);
          reply.writeNoException();
          reply.writeInt(_result);
          break;
        }
        case TRANSACTION_getServerPid:
        {
          int _result = this.getServerPid();
          reply.writeNoException();
          reply.writeInt(_result);
          break;
        }
        case TRANSACTION_sleepSync:
        {
          int _arg0;
          _arg0 = data.readInt();
          this.sleepSync(_arg0);
          reply.writeNoException();
          break;
        }
        case TRANSACTION_sleepOneway:
        {
          int _arg0;
          _arg0 = data.readInt();
          this.sleepOneway(_arg0);
          break;
        }
        default:
        {
          return super.onTransact(code, data, reply, flags);
        }
      }
      return true;
    }
    private static final class Proxy implements com.example.binderdemo.ICalculator
    {
      private android.os.IBinder mRemote;
      Proxy(android.os.IBinder remote)
      {
        mRemote = remote;
      }
      @Override public android.os.IBinder asBinder()
      {
        return mRemote;
      }
      public final java.lang.String getInterfaceDescriptor()
      {
        return DESCRIPTOR;
      }
      @Override public int add(int a, int b) throws android.os.RemoteException
      {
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
        }
        finally {
          _reply.recycle();
          _data.recycle();
        }
        return _result;
      }
      @Override public int getServerPid() throws android.os.RemoteException
      {
        android.os.Parcel _data = android.os.Parcel.obtain();
        android.os.Parcel _reply = android.os.Parcel.obtain();
        int _result;
        try {
          _data.writeInterfaceToken(DESCRIPTOR);
          boolean _status = mRemote.transact(Stub.TRANSACTION_getServerPid, _data, _reply, 0);
          _reply.readException();
          _result = _reply.readInt();
        }
        finally {
          _reply.recycle();
          _data.recycle();
        }
        return _result;
      }
      @Override public void sleepSync(int millis) throws android.os.RemoteException
      {
        android.os.Parcel _data = android.os.Parcel.obtain();
        android.os.Parcel _reply = android.os.Parcel.obtain();
        try {
          _data.writeInterfaceToken(DESCRIPTOR);
          _data.writeInt(millis);
          boolean _status = mRemote.transact(Stub.TRANSACTION_sleepSync, _data, _reply, 0);
          _reply.readException();
        }
        finally {
          _reply.recycle();
          _data.recycle();
        }
      }
      @Override public void sleepOneway(int millis) throws android.os.RemoteException
      {
        android.os.Parcel _data = android.os.Parcel.obtain();
        try {
          _data.writeInterfaceToken(DESCRIPTOR);
          _data.writeInt(millis);
          boolean _status = mRemote.transact(Stub.TRANSACTION_sleepOneway, _data, null, android.os.IBinder.FLAG_ONEWAY);
        }
        finally {
          _data.recycle();
        }
      }
    }
    static final int TRANSACTION_add = (android.os.IBinder.FIRST_CALL_TRANSACTION + 0);
    static final int TRANSACTION_getServerPid = (android.os.IBinder.FIRST_CALL_TRANSACTION + 1);
    static final int TRANSACTION_sleepSync = (android.os.IBinder.FIRST_CALL_TRANSACTION + 2);
    static final int TRANSACTION_sleepOneway = (android.os.IBinder.FIRST_CALL_TRANSACTION + 3);
  }
  /** @hide */
  public static final java.lang.String DESCRIPTOR = "com.example.binderdemo.ICalculator";
  public int add(int a, int b) throws android.os.RemoteException;
  public int getServerPid() throws android.os.RemoteException;
  public void sleepSync(int millis) throws android.os.RemoteException;
  public void sleepOneway(int millis) throws android.os.RemoteException;
}
```

完整文件中，请求的写入与读取分散在不同方法里。接下来把它们沿调用顺序接起来：**客户端先通过 asInterface 取得 ICalculator，再调用 Proxy.add；服务端通过 Stub.onTransact 执行 add，最后把结果交回 Proxy。**

先从示例中已经执行过的 asInterface 看起。下面沿一次调用选择连续源码片段；省略的分支与校验可通过相邻的固定提交链接核对。

### 入口选择 asInterface 为什么可能绕过 IPC

上一节的客户端在 onServiceConnected 回调中拿到 IBinder，随后执行 ICalculator.Stub.asInterface(binder)，得到可调用的 ICalculator。这个转换究竟返回本地实现，还是创建远端代理，决定了后续方法会怎样执行。

![入口选择 asInterface 为什么可能绕过 IPC的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_06.png)

生成文件 ICalculator.java，符号 Stub.asInterface，非空分支：

```
android.os.IInterface iin = obj.queryLocalInterface(DESCRIPTOR);
if (((iin!=null)&&(iin instanceof com.example.binderdemo.ICalculator))) {
  return ((com.example.binderdemo.ICalculator)iin);
}
return new com.example.binderdemo.ICalculator.Stub.Proxy(obj);
```

**关键判断：obj.queryLocalInterface(DESCRIPTOR) 能否取回本地接口。** 同进程的 Binder 可以返回 attachInterface 保存的实现；远端 BinderProxy 的这个查询返回 null，于是创建 AIDL Proxy。本地 Binder 实现 · BinderProxy 实现

从这条分支可以看出本地直调与远程代理的取舍：本地直调省去事务传输，但也不再具备跨进程的线程与故障边界；同一个接口上的 oneway 声明不会替普通 Java 调用安排工作线程。判断行为先看实际返回的对象，再看接口声明。

本例显式使用 :remote 进程，因此沿图中 Proxy 分支阅读。这里有两层代理：**ICalculator.Stub.Proxy 认识 add 的参数协议；它持有的 mRemote，即本例的 BinderProxy，负责通用 Binder 传输。** 两者职责不同。

### Proxy.add 把参数按顺序写入 Parcel

执行位置：客户端工作线程。文件为生成的 ICalculator.java，符号 Stub.Proxy.add。方法先取得 _data 与 _reply 两个 Parcel，再写入请求：

```
_data.writeInterfaceToken(DESCRIPTOR);
_data.writeInt(a);
_data.writeInt(b);
```

**重点是写入顺序：接口标识 → a → b。** 传入 7、8 时，接收方也必须按相同顺序读取。interface token 用于核对接口协议，不能代替调用者权限检查。

这里把请求理解成 [接口标识, 7, 8] 即可。这是业务字段的阅读示意，不是 Parcel 全部字节布局；Parcel 还有内部协议信息。

### Proxy.add 提交事务 然后等待结果

仍在同一个客户端工作线程、同一个 Proxy.add 方法里：

```
boolean _status = mRemote.transact(Stub.TRANSACTION_add, _data, _reply, 0);
```

**关键语句：mRemote.transact(...)。** 从这里进入下一节的 BinderProxy。四个参数分别回答四个问题：

| 参数 | 在本例中表示什么 |
| --- | --- |
| Stub.TRANSACTION_add | 调用哪个接口方法；由生成器分配，结合接口理解 |
| _data | 刚才写入的请求参数 |
| _reply | 接收返回数据的 Parcel |
| 0 | 此处未设置单向标志，本次按同步事务处理 |

这行调用返回后，Proxy 才读 _reply，读法放到 2.7 的“Proxy 读出结果并回收 Parcel”，和服务端写入结果对照。**目前只走到提交入口，加法还没有在服务端执行。**

## 2.5 从 Java 进入 JNI 与 libbinder

这一节只回答：Proxy 中的 mRemote.transact 怎样变成一次系统调用？进入 Kernel 前的用户空间代码始终由**客户端工作线程**执行；ioctl 也由这条线程进入内核。JNI 和 C++ 的语言边界不会自动切换执行线程。

![2.5 从 Java 进入 JNI 与 libbinder的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_07.png)

### BinderProxy.transact 从 Java 进入 JNI

文件：BinderProxy.java，符号 transact。先只看它把工作交出的这一行：

```
final boolean result = transactNative(code, data, reply, flags);
```

**关键语句：transactNative(...)。** code、data、reply、flags 沿原方向继续传递。完整方法还做事务监听、阻塞提示等处理；本节先抓住 Java 与 Native 的边界。下一站是 android_os_BinderProxy_transact。

### JNI 分别取得 Native Parcel 与 Native Binder

这里要同时找齐两样东西：**本次事务传什么，以及向哪个 Binder 发。** 它们来自不同的 Java 对象。parcelForJavaObject 不会调用 getBPNativeData；JNI 入口分别调用两个辅助函数，再把两路结果合到一次 Native transact 中。

#### 先对上 JNI 参数 obj 与 dataObj 不是同一个对象

文件：android_util_Binder.cpp，符号 android_os_BinderProxy_transact，先看函数头：

```
static jboolean android_os_BinderProxy_transact(JNIEnv* env, jobject obj,
        jint code, jobject dataObj, jobject replyObj, jint flags) // throws RemoteException
```

**obj 是发起 native 方法调用的 BinderProxy；dataObj 与 replyObj 才是两个 Java Parcel。**env 与 obj 是 JNI 为这个实例方法提供的参数；code、dataObj、replyObj、flags 对应 Java 显式传入的四项。

BinderProxy 的 transactNative 怎样找到这个 C++ 函数？同文件的 gBinderProxyMethods 注册表中有以下一项，注册函数将该表绑定到 android/os/BinderProxy：

```
{"transactNative",      "(ILandroid/os/Parcel;Landroid/os/Parcel;I)Z", (void*)android_os_BinderProxy_transact},
```

**注册表将 Java 的 transactNative 绑定到 JNI 的 android_os_BinderProxy_transact。** 签名中的 I 是 int，Landroid/os/Parcel; 是 Parcel 引用，Z 是 boolean 返回值。

| JNI 输入 | 对应 Java 对象 | 从中取出的 Native 内容 | 本轮作用 |
| --- | --- | --- | --- |
| dataObj | Proxy 写过参数的 _data | mNativePtr 指向的 Native Parcel | 请求数据 |
| replyObj | Proxy 创建的 _reply | mNativePtr 指向的另一份 Native Parcel | 承接响应 |
| obj | AIDL Proxy 的 mRemote，本例是 BinderProxy | mNativeData 指向包装结构，其中 mObject 保存 Native IBinder | 目标代理 |

下面是**对象关系图**。箭头上的文字说明字段读取或使用关系，不表示一个辅助函数顺序调用另一个；图中对象都位于客户端进程。

![先对上 JNI 参数 obj 与 dataObj 不是同一个对象的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_08.png)

#### parcelForJavaObject 从 Java 字段取回 Native Parcel

先回到 JNI 入口。它分别处理两份 Parcel，下面仍是 android_os_BinderProxy_transact 内的片段：

```
Parcel* data = parcelForJavaObject(env, dataObj);
if (data == NULL) {
    return JNI_FALSE;
}
Parcel* reply = parcelForJavaObject(env, replyObj);
```

**dataObj 传入辅助函数以后，成为那个函数自己的形参 obj。** 不要把两个函数中碰巧同名的 obj 当成同一个对象。下面才是辅助函数本体，文件切到 android_os_Parcel.cpp，符号 parcelForJavaObject：

```
Parcel* parcelForJavaObject(JNIEnv* env, jobject obj)
{
    if (obj) {
        Parcel* p = (Parcel*)env->GetLongField(obj, gParcelOffsets.mNativePtr);
        if (p != NULL) {
            return p;
        }
        jniThrowException(env, "java/lang/IllegalStateException", "Parcel has been finalized!");
    }
    return NULL;
}
```

**关键语句：env->GetLongField(obj, gParcelOffsets.mNativePtr)。** 它读取传入 Java Parcel 的 long 字段 mNativePtr，再把保存的地址恢复成 C++ 的 Parcel*。gParcelOffsets.mNativePtr 是初始化时缓存的 JNI 字段标识 jfieldID，不是某个 Parcel 实例的指针；该字段名与 long 类型在同文件 register_android_os_Parcel 中绑定。

对应的注册语句是：

```
gParcelOffsets.mNativePtr = GetFieldIDOrDie(env, clazz, "mNativePtr", "J");
```

**这里的 J 表示 Java long 类型；字段标识告诉 JNI 去哪个字段读取，字段里保存的数值才是这份 Parcel 的 Native 地址。**

如果 Java 对象为空，函数返回 null；如果对象存在但 Native 指针已为空，则抛 IllegalStateException。回到 JNI 入口后仍会检查转换结果。同步 add 有响应 Parcel；远程 oneway 的 replyObj 可以为 null，不能把两种调用的条件混在一起。

#### 当前使用的是先前已经建立的对象关联

Parcel.obtain 已建立或复用 Java Parcel 与 Native Parcel 的关联；客户端收到业务引用时，libbinder 已建立或复用 BpBinder，JNI 已为 Java BinderProxy 准备 BinderProxyNativeData。其中 mObject 是 sp<IBinder>，本例持有 BpBinder。

**本次发送读取已有对象，不重新创建整套代理。** 如果想追问这些字段由谁分配、何时赋值，完整创建路径保存在 2.10 对象关联。现在继续把当前的 BinderProxy 还原成 Native 目标，保持 add 的调用栈连续。

#### getBPNativeData 取回包装结构 再从中得到 target

回到正在执行的 android_os_BinderProxy_transact。这里的 obj 是 **BinderProxy 本身**，需要与 dataObj 对应的 Parcel 分开查找：

```
IBinder* target = getBPNativeData(env, obj)->mObject.get();
```

把这一行拆开看，先进入同文件的 getBPNativeData：

```
BinderProxyNativeData* getBPNativeData(JNIEnv* env, jobject obj) {
    return (BinderProxyNativeData *) env->GetLongField(obj, gBinderProxyOffsets.mNativeData);
}
```

**它读取 BinderProxy 的 long 字段 mNativeData，恢复 BinderProxyNativeData 指针。**gBinderProxyOffsets.mNativeData 同样是字段标识，绑定位置在 int_register_android_os_BinderProxy；它与 Parcel 的 gParcelOffsets.mNativePtr 指向不同类的不同字段。

为避免把名字相似的两层内容混在一起，对照如下：

| 名称 | 实际是什么 | 如何取得或创建 |
| --- | --- | --- |
| gBinderProxyOffsets.mNativeData | JNI 的 jfieldID，标识 Java 字段 | 注册时由 GetFieldIDOrDie 取得并缓存 |
| Java BinderProxy.mNativeData 的值 | BinderProxyNativeData 地址，以 long 保存 | 包装时在客户端执行 new BinderProxyNativeData，再交给 Java 构造函数保存 |
| mObject.get() 的值 | 指向本例客户端 BpBinder 的 IBinder 指针 | BpBinder 工厂创建或代理缓存复用，随后由 mObject 持有 |

对应的注册语句来自 android_util_Binder.cpp：

```
gBinderProxyOffsets.mNativeData = GetFieldIDOrDie(env, clazz, "mNativeData", "J");
```

返回包装结构后，原调用表达式继续取 mObject.get()：mObject 是刚才保存的 sp<IBinder>，get 取出其中的裸指针供当前调用使用，**不会再创建一个 BpBinder，也不会将强引用所有权转交出去**。这个指针就是变量 target 的值；完整入口紧接着检查 target 是否为空。

#### 两路结果在 target.transact 汇合

此时 JNI 入口已经准备好 target、data、reply，才执行：

```
status_t err = target->transact(code, *data, reply, flags);
```

**连起来读：用 BinderProxy 中保存的目标代理，发送 Parcel 中已经写好的请求，并用另一份 Parcel 承接响应。***data 是请求 Parcel 引用，reply 是响应 Parcel 指针，code 与 flags 继续说明方法与事务方式。该调用仍在客户端线程内，下一站才是 BpBinder 的事务处理；跨入 Kernel 还要经过后面的 ioctl。

现在再看最初的两个辅助函数：**一条沿 Parcel.mNativePtr 找数据，一条沿 BinderProxy.mNativeData 找目标；它们共同服务于这次 transact，没有相互转换关系。** JNI 根据 Native 返回的传输状态处理返回值或异常，业务结果则由同步响应 Parcel 承接。

### BpBinder 把事务交给当前线程的 IPCThreadState

文件：BpBinder.cpp，符号 BpBinder::transact，下面只摘本例使用的 **Kernel IPC 分支**：

```
status = IPCThreadState::self()->transact(binderHandle(), code, data, reply, flags);
```

**binderHandle() 标识目标引用，self() 取得当前线程的通信状态。** handle 在本进程的 Binder 引用表中有意义，不能把一个进程里的数值直接当成另一个进程里的同一对象。

完整函数另有 Binder RPC 分支；本例不沿该分支阅读。ProcessState 管理进程级 Driver 连接和映射，IPCThreadState 管理当前线程的收发缓冲区、调用身份与等待状态，职责粒度不同。

接着进入 IPCThreadState.cpp 的 IPCThreadState::transact：

```
err = writeTransactionData(BC_TRANSACTION, flags, handle, code, data, nullptr);
```

**关键命令：BC_TRANSACTION，意思是“用户线程向 Driver 提交一笔请求”。** 此处调用 writeTransactionData 组织命令，尚不能把它当成已经完成了 ioctl。

#### IPCThreadState 怎样打包参数 描述结构和命令流

同一文件的 writeTransactionData，先把目标与方法写入事务描述：

```
tr.target.handle = handle;
tr.code = code;
tr.flags = binderFlags;
```

**tr.target.handle 回答“找谁”，tr.code 回答“做什么”。** 随后在数据有效分支中，记录 Parcel 的数据位置和对象偏移信息：

```
tr.data_size = data.ipcDataSize();
tr.data.ptr.buffer = data.ipcData();
tr.offsets_size = data.ipcObjectsCount()*sizeof(binder_size_t);
tr.data.ptr.offsets = data.ipcObjects();
```

**tr.data.ptr.buffer 是发送方参数区的位置。** offsets 描述需特别处理的 Binder 对象等内容的位置，本例 int 加法不代表所有事务都只是简单复制字节。

最后仍在这个函数内，把命令和描述结构写入发送缓冲区 mOut：

```
mOut.writeInt32(cmd);
mOut.write(&tr, sizeof(tr));
```

用图把三种“容器”区分开。箭头在这里表示**指向或描述关系**，不表示函数调用：

![IPCThreadState 怎样打包参数 描述结构和命令流的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_09.png)

**命令流不等于全部业务载荷。**read_buffer 也不是接收方最终保存全部参数的区域：回送的事务描述还会指向接收方 Binder 映射区中的载荷，2.6 会画出这条路径。UAPI 结构定义

### transact 进入等待循环 由循环完成收发

执行位置仍是客户端工作线程。前面的 writeTransactionData 只把命令加入 mOut；同一个 IPCThreadState::transact 在同步、有 reply 的分支中继续执行：

```
if (reply) {
    err = waitForResponse(reply);
```

**waitForResponse 是 talkWithDriver 的外层循环。** 正确调用关系是 transact → waitForResponse → talkWithDriver → ioctl。不能把它读成“先独立发送完 ioctl，再进入另一套等待机制”。同文件 waitForResponse 的循环开头为：

```
while (1) {
    if ((err=talkWithDriver()) < NO_ERROR) break;
    err = mIn.errorCheck();
    if (err < NO_ERROR) break;
    if (mIn.dataAvail() == 0) continue;

    cmd = (uint32_t)mIn.readInt32();
```

talkWithDriver 必要时把 mOut 交给 Driver，并将返回命令放进 mIn。循环读取一条命令后分发：BR_REPLY 关联业务响应并结束本次同步等待；BR_DEAD_REPLY 等使它以失败结束。BR_TRANSACTION_COMPLETE 分支则是：

```
case BR_TRANSACTION_COMPLETE:
    if (!reply && !acquireResult) goto finish;
    break;
```

同步 add 有 reply，因此仅收到这个协议通知不会结束等待。default 分支还会调用 executeCommand，必要时分发嵌套事务；“等待同步响应”不等于线程永远不能执行其他 Binder 工作。接下来进入这个循环内部的系统调用。

### talkWithDriver 通过 ioctl 跨入 Kernel

文件仍为 IPCThreadState.cpp，符号 talkWithDriver，Kernel IPC 编译分支：

先对照收发说明的字段；下列片段来自 talkWithDriver，是否读取由当前缓冲区状态决定：

```
bwr.write_size = outAvail;
bwr.write_buffer = (uintptr_t)mOut.data();

// This is what we'll read.
if (doReceive && needRead) {
    bwr.read_size = mIn.dataCapacity();
    bwr.read_buffer = (uintptr_t)mIn.data();
```

write_buffer 指向 mOut 命令流，read_buffer 指向 mIn 命令接收区。两者与 Parcel 载荷区的关系见前面的数据关系图。真正发起系统调用的片段是：

```
if (ioctl(mProcess->mDriverFD, BINDER_WRITE_READ, &bwr) >= 0)
    err = NO_ERROR;
else
    err = -errno;
```

**真正跨入 Kernel 的语句是 ioctl(..., BINDER_WRITE_READ, &bwr)。**bwr 是上图的收发说明；mDriverFD 来自 ProcessState 打开的 Binder 设备，普通应用场景通常为 /dev/binder，具体路径按产品与 binderfs 布局核实。ProcessState.cpp

这里容易混淆两个名字：**BINDER_WRITE_READ 是 ioctl 请求号；BC_TRANSACTION 是该请求承载的命令流中的命令。** 可以把前者理解为提交一组收发工作，后者是其中“发送事务”的一项工作。

ioctl 返回后仍回到同一个 waitForResponse 循环，按 mIn 中的命令继续处理。下面放大这次系统调用：Driver 怎样找到对象、安排接收者，接收者又怎样用自己的读取路径取得请求。

![请求交到另一进程的接收者](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_10.png)

## 2.6 进入 Binder Driver 并找到接收线程

### 先确定 Kernel 阅读基线

本文 Goldfish 预编译文件的内嵌版本线索为 6.12.58-android16-6-gccafb60de224-ab14828483，短提交解析到 kernel/common 的 ccafb60de224d35a8bc14de33e1cd47caaaa786b。以下引用固定在该公开提交；AOSP 用户空间与 Kernel 的版本数字不要求相同。

在已准备好的 Host 终端执行；后四项向目标设备查询：

```
file "$chapter2_top/prebuilts/qemu-kernel/x86_64/6.12/kernel-6.12"
"$chapter2_adb" -s "$chapter2_serial" shell uname -a
"$chapter2_adb" -s "$chapter2_serial" shell cat /proc/cmdline
"$chapter2_adb" -s "$chapter2_serial" shell cat /proc/bootconfig
"$chapter2_adb" -s "$chapter2_serial" shell \
  'for f in /sys/module/*binder*/parameters/impl; do if [ -r "$f" ]; then echo "$f"; cat "$f"; fi; done'
```

部分文件可能不存在或不可读，保留结果再核实。**内嵌提交是来源线索，不单独证明运行镜像与源码完全匹配。** 2026-10-16 的记录核对了 uname 与镜像来源，当时尚未判定 C/Rust 运行选择。2026-10-19 的独立设备核对进一步保存完整配置，并读取到 impl=c、C Binder 内建、Rust 模块未加载，确认该轮当前镜像使用 C Binder；其他启动配置仍需分别判断。

### 先用图认识 Driver 的四项工作

下面沿 **C 语言实现**理解协议。命令解析、目标查找和排队通常在提交请求的线程进入内核后执行；事务交付是接收线程读工作时的路径，二者可以并发推进。Kernel 不会亲自执行 Java 加法。

![先用图认识 Driver 的四项工作的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_11.png)

图上虚线表示工作交接，**不是客户端内核调用栈直接调用了服务端 Java**。以下四个节点均来自 drivers/android/binder.c。

### 解释请求 取出命令流中的事务

符号 binder_ioctl_write_read。它先从用户空间取得 binder_write_read，再按写入长度处理命令：

```
if (bwr.write_size > 0) {
	ret = binder_thread_write(proc, thread,
				  bwr.write_buffer,
				  bwr.write_size,
				  &bwr.write_consumed);
```

**关键交接：binder_thread_write(...) 解释用户提交的命令流。** 同一 ioctl 也可以请求读工作，对应 binder_thread_read；没有可用工作时是否等待取决于调用条件。

下一段来自 binder_thread_write 的普通事务分支，单独阅读：

```
case BC_TRANSACTION:
case BC_REPLY: {
	struct binder_transaction_data tr;

	if (copy_from_user(&tr, ptr, sizeof(tr)))
		return -EFAULT;
	ptr += sizeof(tr);
	binder_transaction(proc, thread, &tr,
			   cmd == BC_REPLY, 0);
```

**cmd == BC_REPLY 区分请求与回复。** 两者进入共同的事务处理函数，但目标查找和事务关系处理不同；本轮是 BC_TRANSACTION，所以沿新请求方向往下读。复制到 tr 的是事务描述，不是已经完成全部业务载荷传输。

### 用 handle 找目标 不是按 add 名称搜索

符号 binder_transaction，非零目标 handle 的成功查找分支：

```
ref = binder_get_ref_olocked(proc, tr->target.handle,
			     true);
if (ref) {
	target_node = binder_get_node_refs_for_txn(
			ref->node, &target_proc,
			&return_error);
```

**核心对应关系：发送进程的 handle → binder_ref → binder_node → 目标进程。**binder_node 表示 Driver 跟踪的 Binder 实体，binder_ref 表示其他进程对它的引用；它们与客户端 Java 的 Proxy 不是同一种对象。

binder_transaction 还检查权限、安全策略、对象与数据，并准备目标缓冲区；以上六行只说明目标查找。**Driver 使用 code 传递方法编号，不解释 add 的 Java 含义。** 读方法编号并分发到 add 是后面 Stub 的工作。

### 数据路径 参数怎样进入接收方映射区

先把控制流暂停，用图看载荷去向。下图表示成功传输的主要数据关系，不包含所有分配、对象翻译和失败处理。

![数据路径 参数怎样进入接收方映射区的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_12.png)

文件：binder_alloc.c，符号 **binder_alloc_copy_user_to_buffer**，以下片段在它的循环内：

```
page = binder_alloc_get_page(alloc, buffer,
			     buffer_offset, &pgoff);
size = min_t(size_t, bytes, PAGE_SIZE - pgoff);
kptr = kmap_local_page(page) + pgoff;
ret = copy_from_user(kptr, from, size);
kunmap_local(kptr);
```

**重点只看 copy_from_user(kptr, from, size)：从发送方用户数据复制到目标缓冲区页面。**kmap_local_page 临时映射页面供内核访问，kunmap_local 解除这次临时映射；接收方的用户空间映射由先前的 Binder mmap 路径建立，两种映射不要混为一谈。打开设备与建立映射的代码见 2.10。

观察同一组字节怎样进入接收方页面：移动的是载荷，页面通过接收进程自己的映射被读取；发送方 Parcel 与接收方 Parcel 仍是不同对象。

![发送载荷逐步写入接收方页面，再由接收映射和 Parcel 读取，最后归还缓冲区](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_13.gif)

因此这条载荷路径避免了“内核中转缓冲区再整体复制一份到接收方普通缓冲区”的步骤。**它仍然有复制，不能把整个 Binder 流程称为零拷贝。** Java 序列化、Binder 对象处理、Reply 和业务自己的复制还要分别计算；mmap 也不意味着两个应用可以任意访问彼此地址空间。

### 将事务排队 唤醒接收线程

回到控制流，符号 binder_proc_transaction。先看条件允许时如何选择线程：

```
if (!thread && !pending_async)
	thread = binder_select_thread_ilocked(proc);
```

**binder_select_thread_ilocked 查找可用接收线程，不是每来一次调用就创建新线程。** 例如选到线程后，会把工作加入该线程队列：

```
if (thread) {
	binder_transaction_priority(thread, t, node);
	binder_enqueue_thread_work_ilocked(thread, &t->work);
```

这段只摘了“已有目标线程”分支的开头；没有合适线程时，还可能进入进程工作队列，待处理的单向事务还涉及对象异步队列。随后在相应条件下唤醒等待者：

```
if (!pending_async)
	binder_wakeup_thread_ilocked(proc, thread, !oneway /* sync */);
```

**排队与唤醒是两个动作：工作先变成可接收状态，接收线程才有机会继续运行。** 服务端何时真正执行还受线程可用性和调度影响，不能把 ioctl 提交成功当成加法已经执行。

普通 Java 应用的 Binder 线程池由运行时启动路径准备，本版本可在 app_main.cpp 的 onZygoteInit 找到 ProcessState::startThreadPool；不需要每个 Android Service 自己调用 Native 线程池启动方法。

### 接收线程取得 BR_TRANSACTION

执行位置变为**服务端线程进入 Kernel 读取工作**。符号 binder_thread_read，已有目标对象的请求交付分支：

```
trd->target.ptr = target_node->ptr;
trd->cookie =  target_node->cookie;
binder_transaction_priority(thread, t, target_node);
cmd = BR_TRANSACTION;
```

**BR_TRANSACTION 表示“Driver 向接收线程交付请求”。** 目标 ptr 与 cookie 来自该接收进程注册的对象信息，不是把客户端的对象指针原样当成服务端指针使用。部分配置使用携带安全上下文的事务变体。

至此，服务端 libbinder 能从自己的读取结果获得事务描述和参数位置。下一步回到用户空间，由 libbinder 开始分发。

### Rust 实现作为另一条路径对照

这个 Kernel 提交也包含 Rust Binder。它与 C 语言实现遵循相同 UAPI，**是两条可选实现路径，不是先经过 C 语言实现再经过 Rust 实现**。读通上面的协议后，再按下面入口对照即可。

| 刚才的问题 | C 实现 | Rust 实现与固定源码 |
| --- | --- | --- |
| 谁接收 ioctl | binder_ioctl_write_read | process.rs：ioctl_write_read 把 BINDER_WRITE_READ 交给当前线程的 write_read |
| 谁拆解 BC_TRANSACTION / BC_REPLY | binder_thread_write | thread.rs：write 及请求、回复处理方法 |
| 谁组织目标与事务 | binder_transaction / binder_proc_transaction | process.rs、thread.rs、transaction.rs |
| 谁向用户线程交付结果 | binder_thread_read | thread.rs 的 read 与 transaction.rs 的交付实现 |
| 设备与映射入口在哪 | binder_ioctl / binder_mmap | rust_binder_main.rs 的文件与映射操作 |

本文主场景没有独立 HAL，也没有专属物理外设。Binder Driver 的事务、缓冲区、队列与等待机制就是本例应读通的底层边界。

## 2.7 服务端执行与结果返回

现在 Driver 已把请求交给服务端。先看下图：上半段是接收和执行，下半段是业务结果回到调用者；下面分别追踪两端各自的调用栈。

![2.7 服务端执行与结果返回的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_14.png)

**接收分发、业务执行和写入响应发生在服务端接收线程，读取结果回到发起请求的客户端工作线程。** 进入 Java 不会自动切到主线程。响应传输跨过服务端、Kernel 和客户端，下面拆开看。

### Binder 线程池怎样创建 扩容并接收事务

一次调用进入服务端后，是谁创建接收线程，忙时谁增加线程，空闲时又在哪里等待？

这里先回看接收线程怎样准备好。首次沿 add 追踪请求与回复时，可以先读后面的“libbinder 找到服务端本地 Binder”，读通返回后再回查线程创建与扩容。

先区分三个角色：**ProcessState 管当前进程的 Binder 连接与线程池，IPCThreadState 管当前线程的收发状态，Driver 管哪些工作可以交给哪个线程。** Binder 线程是用户空间线程，也由 Linux 调度；Driver 不会直接替应用执行 Java 方法。

#### 先启动一个接收线程 再按需增加

普通 Java 应用的启动路径经过 app_main.cpp 的 AppRuntime::onZygoteInit：

```
sp<ProcessState> proc = ProcessState::self();
ALOGV("App process: starting thread pool.\n");
proc->startThreadPool();
```

**应用启动时准备线程池，不需要每个 Service 各建一套。** 同一进程中的多个 Java Stub 通常共用这套 Kernel Binder 接收线程；客户端进程也需要它接收业务 callback、连接通知和死亡通知。不同 Binder 设备、Binder RPC 等模式另有连接与线程配置，本节沿本文的普通 Java Kernel Binder 路径阅读。

ProcessState.cpp 的 startThreadPool 在锁内检查 mThreadPoolStarted，首次才执行下面两行：

```
mThreadPoolStarted = true;
spawnPooledThread(true);
```

同文件 spawnPooledThread 的创建片段如下，外层条件是线程池已经启动：

```
sp<Thread> t = sp<PoolThread>::make(isMain);
t->run(name.c_str());
mKernelStartedThreads++;
```

**真正创建线程的是 libbinder 的 Thread/PoolThread。** PoolThread::threadLoop 再进入接收循环：

```
IPCThreadState::self()->joinThreadPool(mIsMain);
return false;
```

这里 isMain=true 表示池中的初始常驻角色，**不是 Activity 主线程**。Activity 主线程继续执行自己的 Looper；这条新线程运行 Binder 接收循环。joinThreadPool 也可以由 Native 程序的一条已有线程直接调用，此时是让该线程加入接收循环，不会因为方法名带 ThreadPool 就再生成一个线程。

下面是创建与扩容的机制时序图，省略普通事务交付，只保留管理协议：

![先启动一个接收线程 再按需增加的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_15.png)

#### BR_SPAWN_LOOPER 是扩容请求 不是内核创建线程

IPCThreadState.cpp 的 joinThreadPool 开头按角色写入不同命令：

```
mProcess->mCurrentThreads++;
mOut.writeInt32(isMain ? BC_ENTER_LOOPER : BC_REGISTER_LOOPER);
```

**BC_ENTER_LOOPER 表示主动进入，BC_REGISTER_LOOPER 对应 Driver 请求后补充的线程。** 两者都让该线程成为可接收工作的 looper，但 Driver 的计数口径不同。匹配 Kernel 的 binder_thread_write 在有效 BC_REGISTER_LOOPER 分支中才执行：

```
proc->requested_threads--;
proc->requested_threads_started++;
```

Driver 什么时候请求增加？固定提交的 binder.c 中，binder_thread_read 的普通分支检查：没有尚待响应的增线程请求、没有正在等待进程工作的空闲线程、按请求启动的线程数未到上限，而且当前是已进入/注册的 looper。对应连续条件摘录如下：

```
if (force_spawn || (proc->requested_threads == 0 &&
    list_empty(&thread->proc->waiting_threads) &&
    proc->requested_threads_started < proc->max_threads &&
    (thread->looper & (BINDER_LOOPER_STATE_REGISTERED |
     BINDER_LOOPER_STATE_ENTERED)))/* the user-space code fails to */
     /*spawn a new thread if we leave this out */) {
    proc->requested_threads++;
```

同一分支随后写出 BR_SPAWN_LOOPER；force_spawn 还允许源码中的 vendor hook 影响决策，分析具体产品时需要核对。**扩容判断发生在读取路径，不能概括为“每来一笔请求就新建线程”。** 用户空间 executeCommand 收到该协议命令后才调用：

```
case BR_SPAWN_LOOPER:
    mProcess->spawnPooledThread(false);
    break;
```

创建、Driver 请求、新线程登记构成一个闭环。没有运行用户空间接收循环，即使内核发出了请求，也不会凭空多出一个 Java 可用的 Binder 接收线程。

#### 默认参数 15 应按哪种口径理解

本版本 ProcessState.cpp 定义 DEFAULT_MAX_BINDER_THREADS 15，打开 Driver 时通过 BINDER_SET_MAX_THREADS 提交该配置。**这不是启动时预创建 15 条线程，也不是每个 Service 独占 15 条。** ProcessState::getThreadPoolMaxTotalThreadCount 的容量计算中有以下连续片段：

```
// calling startThreadPool starts a thread
size_t threads = 1;

// the kernel is configured to start up to mMaxThreads more threads
threads += max;
```

因此在“默认配置、只调用一次 startThreadPool、没有其他线程手工 join”的模型中，容量口径是**初始 1 条 + 按 Driver 请求最多增加 15 条**，并非应用主线程加 15 条。实际进程可修改配置，也可能额外手工加入线程；不要将这个推导写成所有 Android 进程固定有 16 条。SystemServer 等系统进程另有自己的设置入口。

修改池大小的 Native API 是 ProcessState::setThreadPoolMaxThreadCount；它通过 ioctl 更新 Driver 配置，本版本还禁止启动后把 max 调小。普通应用不应靠隐藏 API 猜测修改，更不应把“增线程”当作绕过业务锁或死锁的解决方案。

#### 空闲等待 取事务与重入分别发生在哪里

joinThreadPool 反复执行 getAndExecuteCommand；该方法通过 talkWithDriver 读取命令，再交给 executeCommand。**没有工作时，接收线程阻塞在自己的 ioctl 读取路径，不是不断轮询 Java 队列。** 固定 Kernel 的 binder_wait_for_work 在锁内登记等待状态，必要时将线程放入 proc->waiting_threads，解锁后 schedule；被唤醒后重新检查工作。

binder_thread_read 在可读取工作时，优先看当前线程的 todo；若符合 wait_for_proc_work 条件，再取进程级 todo。其连续选择片段为：

```
if (!binder_worklist_empty_ilocked(&thread->todo))
    list = &thread->todo;
else if (!binder_worklist_empty_ilocked(&proc->todo) &&
         wait_for_proc_work)
    list = &proc->todo;
```

**线程级工作与进程级工作不是随便互换的两条队列。** 同步嵌套调用涉及 transaction_stack 与指定线程；普通同步等待者的 waitForResponse 也可以通过 executeCommand 分发收到的嵌套事务。因此“Java callback 一律换到一个全新的池线程”不成立。远程 oneway 对同一节点有异步串行规则，但执行它们的 TID 可以变化；本章的非嵌套单向业务 callback 是其中一个具体场景。官方线程模型

Driver 选定接收者后还会按事务、节点与策略处理线程优先级，相关入口为 binder_proc_transaction 中的 binder_transaction_priority；接收者回到等待进程工作时可恢复进程默认优先级。**选接收线程与 Linux 决定何时让它运行是两件事。** 即使池有空位，CPU 竞争、线程锁、服务端自己投递的 Executor 都可能继续造成延迟。

#### 空闲是否会自动回收线程

IPCThreadState::joinThreadPool 确实保留了下面的退出分支：

```
if(result == TIMED_OUT && !isMain) {
    break;
}
```

但**存在分支不等于当前 Driver 会定时返回超时**。本章固定 C Binder 的阻塞等待使用 schedule，并没有给空闲池线程设置 Java Executor 式的 keepAliveTime；executeCommand 中的 BR_FINISHED 才会被转换为 TIMED_OUT。正常场景下已创建的池线程通常保持到进程结束，不能期待闲一会儿就缩回初始数量。读取返回 -ECONNREFUSED、-EBADF 等错误并满足退出条件时，循环还会走 BC_EXIT_LOOPER；宿主进程终止则由系统回收线程资源。

#### 用已有 Trace 和自己的设备观察管理协议

2026-10-20 的在途死亡实验保存了服务重建阶段的 Trace。新服务端 PID 5085 中，现可提取以下真实协议序列；时间均为该轮设备启动后秒，不是今天重新运行的结果：

| 时间 | 线程 | 事件 | 对应机制 |
| --- | --- | --- | --- |
| 828.306959 | TID 5096，binder:5085_1 | BC_ENTER_LOOPER | 初始池线程进入 |
| 828.306959 | TID 5096 | BR_SPAWN_LOOPER | Driver 请求增加线程 |
| 828.307902 | TID 5097，binder:5085_2 | BC_REGISTER_LOOPER | 新线程登记 |
| 828.314915 | TID 5096 | BR_SPAWN_LOOPER | 后续再次请求 |
| 828.315087 | TID 5098，binder:5085_3 | BC_REGISTER_LOOPER | 另一条新线程登记 |

这组事件支持“先有接收者，再按请求补充线程”的实际过程；它不证明池已增长到上限，也不说明每次扩容都是某一个业务方法引发的。提取行及关联方式见管理协议复核记录。

自己观察时，先运行 2.3 的 remote 示例，在 Host 沿用本章变量执行以下只读查询。Driver 快照要求专用 userdebug 实验实例具有 root 和相应调试接口：

```
chapter2_server_pid=$("$chapter2_adb" -s "$chapter2_serial" shell \
  pidof com.example.binderdemo:remote | tr -d '\r')
: "${chapter2_server_pid:?请先启动双进程示例并确认服务已连接}"
"$chapter2_adb" -s "$chapter2_serial" shell ps -T -p "$chapter2_server_pid"
"$chapter2_adb" -s "$chapter2_serial" shell cat \
  "/dev/binderfs/binder_logs/proc/$chapter2_server_pid"
```

比较空闲与调用期间的 TID、线程名、transaction_stack、线程/进程 todo 及 waiting 状态；线程数以实际快照为准。若要触发多个同步调用，必须让客户端有多个真正并发的工作线程；单个 Executor 连点仍会在客户端先串行。完整容量与并发实验在2.15 容量与并发实验继续，不通过终止池内单个线程来模拟正常缩容。

回到 libbinder，getAndExecuteCommand 从本线程的读取结果中取协议编号，其开头的连续摘录为：

```
result = talkWithDriver();
if (result >= NO_ERROR) {
    size_t IN = mIn.dataAvail();
    if (IN < sizeof(int32_t)) return result;
    cmd = mIn.readInt32();
```

同函数完成相应线程计数处理后执行：

```
result = executeCommand(cmd);
```

**这套分发既处理 BR_TRANSACTION，也处理 BR_SPAWN_LOOPER、BR_DEAD_BINDER 等管理命令。** 接下来只取这套接收循环的一次迭代：线程已经读到 BR_TRANSACTION，libbinder 怎样找到本地实体并进入 Java Stub？

### libbinder 找到服务端本地 Binder

文件：IPCThreadState.cpp，符号 executeCommand，收到 BR_TRANSACTION 后的目标对象分支：

```
BBinder* binder = reinterpret_cast<BBinder*>(tr.cookie);
error = doTransactBinder(binder, tr.code, buffer, &reply, tr.flags);
```

**cookie 定位服务端本地 Binder，buffer 携带收到的请求，reply 承接响应。** doTransactBinder 从这里进入本地分发。上文未摘出的强引用检查保障对象生命周期，不能把两行代码单独搬到业务中使用。

同一文件的 doTransactBinder 再调用本地 Binder 的 transact：

```
status_t error = binder->transact(code, data, reply, flags);
```

接着 Binder.cpp 的 BBinder::transact 在普通业务分支调用：

```
err = onTransact(code, data, reply, flags);
```

**这次是服务端本地对象上的虚函数分发。** 本例对象最终进入 Java 桥接实现，下一步不是再次发送跨进程请求。

### JNI 回到服务端 Java Binder

文件：android_util_Binder.cpp，符号 JavaBBinderExt::onTransact：

```
jboolean res = env->CallBooleanMethod(mObject, gBinderOffsets.mExecTransact,
    code, reinterpret_cast<jlong>(&data), reinterpret_cast<jlong>(reply), flags);
```

**CallBooleanMethod 调用服务端 Java Binder 的 execTransact 入口。** 本版本桥接类名是 JavaBBinderExt；阅读旧文章时不要只按旧类名搜索。

Java 的 execTransact 进入 Binder.java 的 execTransactInternal，其中执行：

```
res = onTransact(code, data, reply, flags);
```

**onTransact 会动态分发到本例生成的 Stub。** Native 到 Java 是语言边界，执行者仍是当前服务端线程。

execTransact 接收的 dataObj、replyObj 是当前 Native Parcel 的地址；Java 入口先建立包装：

```
Parcel data = Parcel.obtain(dataObj);
Parcel reply = Parcel.obtain(replyObj);
```

**服务端包装的 Parcel 指向当前接收数据，不是把客户端 Java Parcel 对象复制过来。** 它们的 mOwnsNativeParcelObject 为 false，业务分发后回收 Java 包装；Native 接收 Parcel 的作用域与回收另见 2.11。这条关联把 Driver 的参数位置接到了下一段 Java Stub 的 readInt。

### 生成 Stub 按协议解包 再调用业务实现

文件为生成的 ICalculator.java，符号 Stub.onTransact。对普通接口事务，先校验接口描述符：

```
data.enforceInterface(DESCRIPTOR);
```

**enforceInterface 核对协议，不等于授予业务权限。** 随后 switch 按 code 进入 TRANSACTION_add；只看该分支的解包与调用部分：

```
int _arg0;
_arg0 = data.readInt();
int _arg1;
_arg1 = data.readInt();
int _result = this.add(_arg0, _arg1);
```

**真正执行加法的交接是 this.add(_arg0, _arg1)。** 对照前面的参数写入过程：Proxy 先写 a 再写 b；Stub 先读 _arg0 再读 _arg1。this 是 DemoService 创建的 Stub 实例，调用其覆写的 add，结果为 15。

至此你应该能在图上指出：**参数经过了跨进程传输，业务方法仍是服务端进程内的一次 Java 调用。** 下面继续追踪这个 int 怎样返回客户端。

### Stub 把结果写入 reply

仍在同一个 Stub.onTransact 的 add 分支中，紧接业务调用：

```
reply.writeNoException();
reply.writeInt(_result);
```

**写回顺序：无异常标记 → 返回值 15。**writeNoException 写的是客户端可读取的响应协议信息，不表示在 Driver 中再次执行权限检查。到这里结果只写进了服务端响应 Parcel，客户端还不能直接读取它。

### 同步分发在发送回复前清空请求数据

Stub 已把结果写入 reply，本地 Binder 分发也已返回 executeCommand。这一刻仍由服务端 Binder 接收线程执行。固定版本的 IPCThreadState.cpp 在 BR_TRANSACTION 的同步分支中，先处理分发错误，再清空本次请求数据，最后发送回复。下面是删节摘要，注释为笔记说明：

```
// IPCThreadState::executeCommand，BR_TRANSACTION 分支的后续处理。
// error 是前面 doTransactBinder 返回的分发状态；buffer 是收到的请求 Parcel。
if ((tr.flags & TF_ONE_WAY) == 0) {
    if (error < NO_ERROR) reply.setError(error);
    buffer.setDataSize(0);
    constexpr uint32_t kForwardReplyFlags = TF_CLEAR_BUF;
    status_t error2 = sendReply(reply, (tr.flags & kForwardReplyFlags));
    // 后续检查 error2 并记录发送错误；单向事务走另一个分支。
}
```

**buffer.setDataSize(0) 在 sendReply 之前。** 请求 Parcel 通过 ipcSetDataReference 借用了接收数据；setDataSize(0) 进入 Parcel::continueWrite(0)。当这份数据有 owner 时，Parcel.cpp 的对应分支立即执行：

```
if (mOwner) {
    // If the size is going to zero, just release the owner's data.
    if (desired == 0) {
        freeData();
        return NO_ERROR;
    }
```

这里的 return 属于 Parcel::continueWrite。freeData 沿 owner 回调进入 IPCThreadState::freeBuffer，把请求接收区的 BC_FREE_BUFFER 写入服务端 mOut；随后 sendReply 才组织 BC_REPLY。**这说明命令的组织顺序，不表示写入 mOut 的瞬间 Driver 已处理完成。** 完整归还路径在 2.11 继续解释。

源码注释说明了提前清空的原因：如果客户端收到回复后立即发下一次请求，上一请求的接收空间仍未释放，会形成空间回收的竞态。由此可见，“清理可能延后”仍有具体约束；本例不能把服务端请求清空画在客户端读取回复之后。客户端的响应数据则由 Proxy 的 finally 在方法真正返回前回收，两端责任要分开看。

### 经 BC_REPLY 与 BR_REPLY 把结果交回原调用线程

文件：IPCThreadState.cpp，符号 sendReply。服务端 executeCommand 对同步事务完成分发后调用它：

```
err = writeTransactionData(BC_REPLY, flags, -1, 0, reply, &statusBuffer);
if (err < NO_ERROR) return err;

return waitForResponse(nullptr, nullptr);
```

**关键变化：命令变成 BC_REPLY。** Driver 根据同步事务关系把响应送回等待的发起线程；不需要向 ServiceManager 再查找一次客户端。

### Driver 怎样把 reply 找回原调用线程

执行位置是服务端线程处理 BC_REPLY 的内核路径。来源：binder.c，binder_transaction；下面分别摘取原请求与回复分支，二者不是相邻代码。

原同步请求建立时，事务记录发起线程：

```
if (!reply && !(tr->flags & TF_ONE_WAY))
	t->from = thread;
```

服务端发送 reply 时，从当前处理线程的事务栈取出正在回复的请求：

```
in_reply_to = thread->transaction_stack;
```

经过栈关系和线程校验后，沿原事务找到发起线程：

```
target_thread = binder_get_txn_from_and_acq_inner(in_reply_to);
```

**reply 的目标来自原同步事务关系，不靠业务 code 再查服务，也不要求客户端额外注册 callback。** 随后 Driver 将响应排给原调用线程，客户端 waitForResponse 处理 BR_REPLY。本例是一次直接同步调用；嵌套调用、死亡和错误也由这些关系及其校验分支管理。

用时序图区分“写了结果”和“调用者拿到结果”：

![Driver 怎样把 reply 找回原调用线程的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_16.png)

客户端同文件的 waitForResponse 在 BR_REPLY、非状态码错误分支中关联响应数据：

```
reply->ipcSetDataReference(reinterpret_cast<const uint8_t*>(tr.data.ptr.buffer),
                           tr.data_size,
                           reinterpret_cast<const binder_size_t*>(
                                   tr.data.ptr.offsets),
                           tr.offsets_size / sizeof(binder_size_t), freeBuffer);
```

**ipcSetDataReference 让 reply Parcel 引用收到的响应数据。** 回调 freeBuffer 参与后续缓冲区释放，这不是把服务端 Java int 变量的地址直接传给客户端。

Driver 还会交付 **BR_TRANSACTION_COMPLETE 等协议通知，它不等于业务结果**。同步等待不能把它当作“已经拿到 15”；图中省略这些通知，以免误读为跨线程固定发生顺序。错误、目标死亡等情况也可能提前结束本次等待。

### Proxy 读出结果 并回收 Parcel

回到生成的 ICalculator.java，符号 Stub.Proxy.add。Proxy 中的 transact 返回后执行：

```
_reply.readException();
_result = _reply.readInt();
```

**对照服务端的响应写入顺序：先写无异常标记，再写 int；客户端先读异常状态，再读 int。** 业务代码最后得到 _result，也就是 15。

同一个方法使用 finally 确保回收两份 Parcel：

```
finally {
  _reply.recycle();
  _data.recycle();
}
```

Java Parcel 回收与 Driver 接收缓冲区回收属于相关但不同层次的生命周期；libbinder 通过 freeBuffer 等路径发送 BC_FREE_BUFFER，Driver 才能回收相应接收缓冲区。不能只看分配和传输而忽略释放。

服务端部分异常会编码进 reply，再由 readException 还原；不是任意 Java 异常对象都可原样跨进程传递。传输失败还可能表现为 RemoteException、DeadObjectException。oneway 没有业务 reply，服务端业务异常不能靠这次返回值送回客户端。

读完这节，再回看 2.1 的核心总时序图：**请求从客户端经 Driver 到服务端；业务结果在服务端写入响应，经 Driver 回到客户端，再由 Proxy 读出**。请求与返回至此形成一个闭环。

## 2.8 回看 bindService 怎样交付业务 Binder

前面从已经取得的 calculator 开始。现在回到它的来源：客户端调用 bindService 后，服务端创建的 Binder 怎样到达 onServiceConnected？这条路径同时涉及**组件生命周期、Binder 引用传递和线程交接**，不能只把 onBind 与 onServiceConnected 用一根箭头连起来。

本节沿本章 remote 配置的首次成功绑定展开，onBind 返回非空 Binder。先追踪直接转交服务 Binder 的基本路径；当前源码还允许按配置插入额外代理，后文在转交位置说明。已有绑定、重绑定与空 Binder 返回作为分支理解，不假设每次 bindService 都重新创建全部对象。

### 先分清连接回调 Binder 与业务 Binder

| 对象 | 实体所属进程 | 作用 |
| --- | --- | --- |
| 应用自己的 ServiceConnection | 客户端 | 接收连接状态的 Java 回调对象，本身不是 Binder |
| IServiceConnection.Stub，即 InnerConnection | 客户端 | Framework 创建的 Binder 回调入口，供系统跨进程通知客户端 |
| ICalculator.Stub 实例 | 服务端 | DemoService 提供的业务 Binder，实现 add 等方法 |
| IActivityManager、IApplicationThread 等已有接口 | 各自的宿主进程 | 提供系统管理与应用调度通道，本节按用到的位置追踪 |

**连接回调 Binder 从客户端交给系统，业务 Binder 从服务端经系统交给客户端。** 两条引用方向不同，指向的实体也不同。bindService 返回的是绑定请求的受理结果，业务接口要在连接回调中取得。

下面是成功绑定的控制关系示意，省略每次跨进程调用内部重复的 Driver 收发过程，也不把受理返回与各进程的执行画成固定的全局先后。

![先分清连接回调 Binder 与业务 Binder的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_17.png)

### 客户端先建立连接回调 再提交绑定请求

执行位置：本例客户端主线程。入口是 ContextImpl.java 的 bindServiceCommon。普通绑定分支将应用的 ServiceConnection 包装为 IServiceConnection：

```
sd = mPackageInfo.getServiceDispatcher(conn, getOuterContext(), handler, flags);
```

继续看 LoadedApk.java 的 ServiceDispatcher 构造函数：

```
mIServiceConnection = new InnerConnection(this);
mConnection = conn;
```

**new InnerConnection(this) 创建了客户端自己的连接回调 Binder。** InnerConnection 继承 IServiceConnection.Stub；mConnection 则保存应用提供的普通 Java 回调。首次包装会创建这些对象，已有 ServiceDispatcher 可按连接和上下文等条件复用。

回到 ContextImpl.bindServiceCommon，把这个可跨进程访问的连接 sd 随请求交给系统：

```
int res = ActivityManager.getService().bindServiceInstance(
        mMainThread.getApplicationThread(), getActivityToken(), service,
        service.resolveTypeIfNeeded(getContentResolver()),
        sd, flags, instanceName, getOpPackageName(), user.getIdentifier());
```

**这里传的是连接回调的 Binder 引用，业务 ICalculator 还没有交到客户端。** Intent 用于描述要绑定的组件；已有的 IActivityManager 通道负责把请求送进 system_server。系统侧拿到 sd 对应的远端接口，稍后才能反向通知客户端。

### system_server 安排 Service 创建 并请求执行 onBind

执行位置：system_server 处理该请求的线程。文件：ActivityManagerService.java，符号 bindServiceInstance，其内部转交给 ActiveServices：

```
return mServices.bindServiceLocked(caller, token, service, resolvedType, connection,
        flags, instanceName, isSdkSandboxService, sdkSandboxClientAppUid,
        sdkSandboxClientAppPackage, sdkSandboxClientApplicationThread,
        callingPackage, userId);
```

ActiveServices.java 的 bindServiceLocked 会解析和校验目标，建立连接记录。本例使用 BIND_AUTO_CREATE；需要启动时沿 bringUpServiceLocked、realStartServiceLocked 等路径准备宿主进程与 Service。进程创建细节在启动章节展开，这里要分清：**找到目标组件、创建 Service、取得它返回的 Binder，是三个不同动作。**

具备宿主进程和应用调度接口后，requestServiceBindingLocked 发出绑定调度：

```
r.getHostProcess().getThread().scheduleBindService(r, b, b.intent.getIntent(),
        rebind, r.getHostProcess().getReportedProcState(),
        mBindServiceSeqCounter++);
```

scheduleBindService 通过 IApplicationThread 进入服务端应用。文件：ActivityThread.java，符号 ApplicationThread.scheduleBindService；它将收到的参数装入 BindServiceData，再发送消息：

```
sendMessage(H.BIND_SERVICE, s);
```

**这行 sendMessage 把绑定工作交给服务端主线程。** 主线程的 H 处理 BIND_SERVICE，进入 handleBindService，因此本例的 Service.onBind 在主线程执行；这与后面远程 add 在 Binder 接收线程执行不同。

handleBindService 中，真正取得业务 Binder 并发布的片段是：

```
IBinder binder = s.onBind(data.intent);
ActivityManager.getService().publishService(
        data.token, data.bindToken, binder);
```

先暂停在第一句。s 是已经创建的 DemoService，onBind 返回它保存的 Stub 字段。这个 Java 引用先在服务端进程内交给 ActivityThread，跨进程发布发生在下一句 publishService 中。

这里的三个参数也要分开：data.token 对应 system_server 的 ServiceRecord，data.bindToken 对应 IntentBindRecord，用于让系统识别组件和本轮绑定；binder 才是要交付的业务接口。前两个 token 返回它们的宿主进程时，能够还原为系统原有的本地对象，不能把它们当作 ICalculator。

### publishService 传的是对象描述 Driver 怎样换成引用

本例的 Java Stub 在服务端有相应 Native 桥接对象 JavaBBinderExt，Native Parcel 写 Binder 参数时先取得这个实体。Holder 与桥接对象的完整创建过程放在 2.10，这里继续跟随绑定过程观察它怎样被导出。

现在继续看 publishService 跨进程参数。以下针对普通 Kernel Binder IPC；底层协议沿用 2.6 的 C 语言 Driver 阅读基线。

Native Parcel.cpp 的 writeStrongBinder 进入 flattenBinder。对于本地实体，关键描述是：

```
obj.hdr.type = BINDER_TYPE_BINDER;
obj.binder = reinterpret_cast<uintptr_t>(local->getWeakRefs());
obj.cookie = reinterpret_cast<uintptr_t>(local);
```

**发送 Parcel 中确实包含本地对象相关指针，但 Driver 会识别并改写 Binder 描述。** obj.binder 记录 Native 弱引用控制信息，cookie 记录本地 Native Binder 地址；这些信息帮助 Driver 识别和定位宿主进程中的实体，接收方不能拿它们直接访问服务端 Java 对象。Parcel 还记录对象描述的偏移位置，供 Driver 与普通参数区别处理。

文件：binder.c，符号 binder_translate_binder。先按发送进程与对象信息查找实体节点，没有时创建：

```
node = binder_get_node(proc, fp->binder);
if (!node) {
	node = binder_new_node(proc, fp);
	if (!node)
		return -ENOMEM;
}
```

**binder_node 表示内核记录的实体，它不是 Java 对象，也不把 Java 堆内容保存一份。** 随后为本次接收进程，也就是 system_server，取得相应引用：

```
ret = binder_inc_ref_for_node(target_proc, node,
		fp->hdr.type == BINDER_TYPE_BINDER,
		&thread->todo, &rdata);
```

binder_inc_ref_for_node 创建或复用目标进程的 binder_ref，并维护相应引用计数。函数随后将本地实体类型改为 BINDER_TYPE_HANDLE，清除发送方指针字段，填入接收方可用的 handle：

```
fp->binder = 0;
fp->handle = rdata.desc;
fp->cookie = 0;
```

**传输结果是 system_server 引用表中的 handle，不是一份能在 system_server 解引用的服务端指针。** 事务本身还使用接收缓冲区保存参数与描述，相关数据映射见 2.6；接收缓冲区和长期存在的 binder_ref 是不同对象。

system_server 的 libbinder 解包 BINDER_TYPE_HANDLE 时，进入 Parcel::unflattenBinder：

```
ProcessState::self()->getStrongProxyForHandle(flat->handle);
```

它在 system_server 自己的 Native 堆创建或复用 BpBinder。随后 javaObjectForIBinder 为这个 Native IBinder 准备 BinderProxyNativeData 与 Java BinderProxy，创建与缓存规则见 Java 与 Native 对象对应关系。**此时 system_server 持有的是指向服务端实体的本地代理。**

### system_server 保存业务引用 再通过连接回调转交客户端

ActivityManagerService.publishService 检查 token 与 bindToken 后，转入 ActiveServices.publishServiceLocked。文件：ActiveServices.java，先缓存业务引用与绑定状态：

```
b.binder = service;
b.requested = true;
b.received = true;
```

**b.binder = service 保存的是 system_server 收到的 IBinder 引用。** b 是本轮绑定对应的 IntentBindRecord，不是客户端或服务端的业务 Stub。接着找到匹配的连接记录，向客户端发送通知：

```
IBinder serviceBinder = createPccProxyIfNeeded(c, service);

c.conn.connected(clientSideComponentName, serviceBinder, session,
        false);
```

c.conn 是前面传入系统的 IServiceConnection 接口，指向客户端的 InnerConnection；serviceBinder 则是这次通知携带的业务 Binder。**通知的目标 Binder 与通知参数中的业务 Binder 是两个对象。**

当前 createPccProxyIfNeeded 允许按配置增加框架代理。图中追踪的是直接转交原业务引用的路径；若此分支返回额外代理，还要追踪它的实体、引用和转发行为，不能把所有产品的路径都认定为直接指向 DemoService。

直接转交时，system_server 写出的是远端 Binder 描述 BINDER_TYPE_HANDLE。Driver 的 binder_translate_handle 先从发送方的引用表找回实体：

```
node = binder_get_node_from_ref(proc, fp->handle,
		fp->hdr.type == BINDER_TYPE_HANDLE, &src_rdata);
```

此时接收方是客户端，不是实体宿主进程，Driver 为客户端创建或复用指向同一节点的引用：

```
ret = binder_inc_ref_for_node(target_proc, node,
		fp->hdr.type == BINDER_TYPE_HANDLE,
		NULL, &dest_rdata);
```

然后写入客户端自己的 handle：

```
fp->binder = 0;
fp->handle = dest_rdata.desc;
fp->cookie = 0;
```

**system_server 与客户端可以用不同的 handle 引用同一个 binder_node。** 例如 system_server 使用 42、客户端使用 7，两者都可以指向同一服务端实体；数字仅作示意。跨进程传递的是受 Driver 管理的对象引用关系，不是要求两个进程使用同一个整数或内存地址。

### 连接回调的事务目标与业务 Binder 参数分别是谁

客户端传入 sd 时，InnerConnection 的本地实体描述经 Driver 转换为 system_server 的引用。system_server 随后通过 IServiceConnection.Stub.asInterface 得到连接接口代理；ActiveServices.bindServiceLocked 将 connection 保存进 ConnectionRecord，后续的 c.conn 就从这里取得。对应 ActiveServices.java 中的连续片段：

```
ConnectionRecord c = new ConnectionRecord(b, activity,
        connection, flags, clientLabel, clientIntent,
        callerApp.uid, callerApp.processName, callingPackage, res.aliasComponent);
```

这里导出的是**客户端 InnerConnection 对应的 binder_node**。拿到服务端发布的业务 Binder 后，系统执行 c.conn.connected，不是直接调用 DemoService 来通知客户端。完整的通知路径是：

**system_server 的 IServiceConnection 接口代理 → Java BinderProxy → JNI/libbinder → Driver 根据连接回调的 handle 找到客户端节点 → 客户端 libbinder/JNI → IServiceConnection.Stub.onTransact → InnerConnection.connected → ServiceDispatcher → 主线程 ServiceConnection.onServiceConnected。**

下面只画两个相关实体的定位关系。实线是事务目标与定位关系，虚线是业务引用作为参数交付；其余管理接口和 token 不在图中。

![连接回调的事务目标与业务 Binder 参数分别是谁的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_18.png)

**connected 事务发给客户端的连接回调节点，Parcel 里携带的是另一个节点的业务引用。** Driver 在同一次事务中既要定位接收者，又要转换参数中的 Binder 对象，不能把这两件事混为“都走业务节点”。客户端收到参数后才可以通过业务节点发起 add。

本例中，InnerConnection 属于客户端，ICalculator.Stub 属于服务端，两者对应两个不同的 binder_node；整个绑定过程还有 IActivityManager、IApplicationThread 和管理 token 等对象，不能据此说全过程只有两个节点。**bindService 的连接回调由 system_server 调用，DemoService 并没有因此得到应用自己的业务 callback。** 后面若希望 DemoService 主动通知客户端，需要显式注册另一份业务回调引用。

### 客户端还原业务代理 再把通知交给主线程

接收连接通知时，客户端先按自己的 handle 还原 Native BpBinder 与 Java BinderProxy；机制与上面 system_server 收到引用时相同，代理对象属于客户端自己的地址空间。这一步发生在解包通知参数时，早于应用的 onServiceConnected。

随后执行 LoadedApk.java 的 InnerConnection.connected。本例跨进程通知由客户端 Binder 接收线程处理，先找到对应的 ServiceDispatcher：

```
LoadedApk.ServiceDispatcher sd = mDispatcher.get();
if (sd != null) {
    sd.connected(name, service, binderSession, dead);
}
```

IServiceConnection 在 AIDL 声明中是 oneway 接口。它负责通知连接，并不直接在当前 Binder 线程调用应用的普通 ServiceConnection 回调。ServiceDispatcher.connected 根据分发方式安排工作；本例普通绑定走 Handler 分支：

```
} else if (mActivityThread != null) {
    mActivityThread.post(new RunConnection(name, service, session, 0, dead));
```

**这次 post 才把回调工作交给客户端主线程。** 主线程执行 RunConnection、doConnected，保存活动连接、设置死亡监听，最后调用应用回调：

```
mConnection.onServiceConnected(name, service, session);
```

本章 MainActivity.java 的回调里，先把通用 IBinder 转成业务接口：

```
ICalculator calculator = ICalculator.Stub.asInterface(binder);
```

**跨进程时，asInterface 创建认识计算器协议的 ICalculator.Stub.Proxy，持有刚才已经得到的 Java BinderProxy。** 它没有在客户端新建一个服务端 Stub，也不是此时才第一次还原底层 BpBinder。若引用返回自己的宿主进程，解包与 asInterface 可走本地对象路径，不能套用本例远端分支。

应用接着主动切到自己的工作线程：

```
worker.execute(() -> runCalls(calculator));
```

到这里才接上 2.4 的 Proxy.add。普通绑定回调默认主线程、远程业务方法在服务端 Binder 线程，是不同分发机制；若改用带 Executor 的绑定重载，连接回调的执行位置还要按传入 Executor 判断。

### 从对象分配位置重新看完整引用关系

下图只画直接转交路径中的**业务 Binder**，连接回调 Binder 是另一套方向相反的引用。箭头表示引用与定位关系，不表示函数执行顺序。

![从对象分配位置重新看完整引用关系的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_19.png)

| 阶段 | 本例中新增或复用的主要对象 | 执行位置 |
| --- | --- | --- |
| 准备连接 | 客户端 ServiceDispatcher、InnerConnection 与相应 Binder 关联 | 客户端主线程 |
| 创建服务 | DemoService、Stub 与 Native Holder | 服务端主线程 |
| 发布业务引用 | 服务端 Native 桥接、Kernel 实体与接收方引用、system_server 代理 | 服务端发布线程、Driver 与 system_server 接收线程 |
| 转交业务引用 | 客户端引用与代理，继续对应原服务实体 | system_server、Driver 与客户端 Binder 接收线程 |
| 通知应用并创建接口代理 | 活动连接记录、ICalculator.Stub.Proxy | 本例客户端主线程 |
| 调用 add | 请求与响应 Parcel、事务及接收缓冲区；已有代理继续使用 | 客户端工作线程与服务端 Binder 接收线程 |

**这里的“创建或复用”很重要。** 服务已运行且绑定记录已有 Binder 时，bindServiceLocked 可直接回送缓存引用，不一定再次调用 onBind；重绑定可进入 onRebind；onBind 返回 null 时客户端走 onNullBinding。这些分支改变控制流程，但不改变“对象留在所属进程、引用由 Driver 管理”的原则。

### 用本章日志核对绑定与线程交接

沿用 2.3 的安装和启动步骤，在 Host 保存日志与当前组件状态：

```
"$chapter2_adb" -s "$chapter2_serial" logcat -d -v threadtime \
  -s BinderDemoClient:I BinderDemoServer:I '*:S' \
  > "$chapter2_run/binding-thread.log"
"$chapter2_adb" -s "$chapter2_serial" shell dumpsys activity services com.example.binderdemo \
  > "$chapter2_run/binding-state.txt"
```

结合本轮 PID 和时间窗口，按下面的对应关系阅读；不要把历史进程的同名日志混入本轮。这里给出预期判据，实际结果写入自己的实验记录。

| 日志位置 | 本例预期看到什么 | 能确认什么 |
| --- | --- | --- |
| 服务端 onBind | 服务端 PID、主线程信息 | 创建的 Service 已进入绑定回调 |
| 客户端 connected | 客户端 PID、主线程、远端 BinderProxy 类名 | 业务引用已通过连接通知到达应用 |
| 服务端 add | 服务端 PID、Binder 接收线程 | 业务调用进入实体所属进程，不在客户端直接执行 |
| 客户端 add result | 客户端工作线程、结果 15 | 同步响应回到原来的业务调用线程 |

日志可以验证进程、线程与方法执行，不能直接证明内核引用计数或所有内存已回收；需要研究这部分时，再结合匹配 Kernel 的 Binder 调试信息追踪。至此，**bindService 负责建立连接并交付目标引用，后续 add 使用该引用访问实体**，两段过程已经接起来。

### ServiceManager 是另一种获取入口

系统 Binder 服务常见“按名称注册、按名称查询”。对比图能看到，它与应用组件绑定解决了不同的获取场景；下图是概念时序，注册和获取 API 因服务而异。

![ServiceManager 是另一种获取入口的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_20.png)

**拿到引用后，普通业务事务面向目标 Binder，不需要 ServiceManager 每次转发参数。** 服务死亡、服务更新和再次获取另行处理。本例 DemoService 由应用绑定获取，并没有调用 ServiceManager.getService("Calculator")。

两条获取路径可以在不同层次相遇：bindService 使用的 ActivityManager 系统接口，本身可通过系统服务获取机制取得；但这不等于 DemoService 的业务 Binder 也按名称注册到了 ServiceManager。先取得系统管理接口，再由它协调应用组件绑定，才是这里的关系。

阅读入口：Java ServiceManager 的 getIServiceManager、ServiceManagerNative 的代理包装，以及 Native ServiceManager.cpp 的 addService、tryGetService、mNameToService 和访问控制。当前包装方式与旧版本可能不同，按固定基线阅读。

在 Host 终端做只读对照：

```
"$chapter2_adb" -s "$chapter2_serial" shell service list \
  > "$chapter2_run/system-services.txt"
"$chapter2_adb" -s "$chapter2_serial" shell dumpsys activity services com.example.binderdemo \
  > "$chapter2_run/app-service-binding.txt"
```

前者观察系统服务注册，后者观察本应用 Service 绑定。**service list 没有 DemoService，不表示示例 Binder 调用失败。** 两份输出回答的不是同一个获取问题。

绑定结束时，客户端已经有了调用目标。接下来 2.9 让服务端也取得客户端的回调目标；2.11 再分别追踪组件解绑、事务缓冲区与对象引用的释放。

## 2.9 注册业务 callback 并追踪反向调用

先看具体对象：**如果服务端创建一个业务 Stub，客户端再创建一个独立的 callback Stub，它们对应两个不同的 binder_node。** 正向业务事务定位服务端节点，反向 callback 事务定位客户端节点。Binder 不固定谁只能发送、谁只能接收；“客户端”和“服务端”是相对于某个接口的角色。

下面使用完整工程 Chapter2CallbackDemo 演示“注册回调、计算并通知、注销、再次注册”。它与基础 Demo 使用不同包名，可同时安装；2.4 的 ICalculator.java 仍对应基础四方法接口。

### 先运行完整 callback 示例

完整文件在同文附录一：保存完整 callback 示例，也可使用完整源码包。源码包含六个文件，已接好绑定、工作线程、回调分发、界面更新和退出清理；展开文件也保存在本章示例目录。Android.bp.example 在源码包内已命名为 Android.bp。

| 文件 | 职责 |
| --- | --- |
| Android.bp 与 AndroidManifest.xml | 模块声明、Activity 入口、独立 remote Service |
| ICallbackCalculator.aidl | 注册、注销与请求计算 |
| ICalculatorCallback.aidl | 客户端接收结果的 oneway 接口 |
| CallbackService.java | 实现业务 Stub，保存注册者，在单一工作线程中计算和广播 |
| MainActivity.java | 创建 callback Stub，注册和发起请求，处理按钮及清理 |

沿用 2.2 的 Host 环境与本轮记录目录。可直接使用知识库内展开的完整工程构建，不需要把下文片段手动拼成新类：

```
chapter2_notes="$chapter2_top/Android源码学习笔记/章节学习/第二章-Binder与AIDL"
chapter2_callback_source="$chapter2_notes/示例/Chapter2CallbackDemo"
python3 "$chapter2_notes/示例/构建示例APK.py" \
  --aosp-top "$chapter2_top" --module "$chapter2_callback_source" \
  --name Chapter2CallbackDemo --out "$chapter2_run/callback-apk"
chapter2_callback_apk="$chapter2_run/callback-apk/Chapter2CallbackDemo.apk"
"$chapter2_adb" -s "$chapter2_serial" install -r "$chapter2_callback_apk"
"$chapter2_adb" -s "$chapter2_serial" shell am force-stop com.example.bindercallback
"$chapter2_adb" -s "$chapter2_serial" shell am start -W \
  -n com.example.bindercallback/.MainActivity
"$chapter2_adb" -s "$chapter2_serial" logcat -v threadtime -s CallbackDemo:I '*:S'
```

启动后自动注册并计算 7+8，界面应显示 result=15。按一次“注销回调”，再按“仅计算 7+8”：服务端仍计算，但客户端不应新增结果通知；再按“注册并计算 7+8”，通知应恢复。按“结束绑定并退出”可触发 Activity 退出与解绑。注销不撤回已经在途的通知，因此等首轮结果出现后再对照。抓日志时用 Ctrl+C 结束观察。

若要用 Soong 构建，将源码包解压到独立的 packages/apps/Chapter2CallbackDemo，确认 Android.bp 存在，再按 2.3 的构建分支执行 m Chapter2CallbackDemo。不要同时把生成 Java 放回 src。两种构建方式使用相同手写源码，具体已验证范围见文末。

### 先认识两份 AIDL 再读注册过程

以下业务代码是突出通信关系的精简教学片段；完整工程负责日志、Trace、并发与生命周期处理。AIDL 生成代码摘要保持实际生成语句。

**先定义客户端接收结果的接口。** 文件 ICalculatorCallback.aidl：

```
package com.example.bindercallback;

oneway interface ICalculatorCallback {
    void onResult(int value);
}
```

**再让服务端业务接口接收这个回调对象。** 文件 ICallbackCalculator.aidl：

```
package com.example.bindercallback;

import com.example.bindercallback.ICalculatorCallback;

interface ICallbackCalculator {
    void registerCallback(ICalculatorCallback callback);
    void unregisterCallback(ICalculatorCallback callback);
    void addAndNotify(int a, int b);
}
```

这里 onResult 是 oneway；注册和 addAndNotify 仍是普通同步事务。完整工程中的 addAndNotify 只排队，结果通过独立回调发送，所以它的同步返回并不代表 onResult 已执行。

源码包已经包含这两份 AIDL。上面的构建脚本会把生成结果保存到本轮输出目录，可直接定位注册和回调的四个生成代码节点：

```
rg -n 'registerCallback|writeStrongInterface|readStrongBinder|TRANSACTION_onResult' \
  "$chapter2_run/callback-apk/generated/com/example/bindercallback/ICallbackCalculator.java" \
  "$chapter2_run/callback-apk/generated/com/example/bindercallback/ICalculatorCallback.java"
```

依次对照 registerCallback 的 Proxy、Stub，以及 onResult 的 Proxy、Stub。后面的四处生成代码摘要来自这两份接口的实际 Host AIDL 输出。

### 客户端创建 callback 实体 通过业务接口注册

先看客户端的教学代码，省略 Activity 的其他部分。Handler 明确指向主线程，callback 保留为字段，以便后续用同一个对象注销：

```
private final Handler mainHandler = new Handler(Looper.getMainLooper());
private final ICalculatorCallback callback = new ICalculatorCallback.Stub() {
    @Override public void onResult(int value) {
        Log.i("CallbackDemo", "onResult tid=" + Process.myTid());
        mainHandler.post(() -> Log.i("CallbackDemo", "main result=" + value));
    }
};
```

**这次 new Stub 创建的是客户端实体，Native Holder 和桥接对象的建立机制与前面服务端 Stub 相同，只是宿主进程换了。** 本工程 CallbackService.onBind 返回 ICallbackCalculator.Stub，在连接回调中取得业务接口后，由工作线程提交：

```
ICallbackCalculator calculator = ICallbackCalculator.Stub.asInterface(binder);
worker.execute(() -> {
    try {
        calculator.registerCallback(callback);
        calculator.addAndNotify(7, 8);
    } catch (RemoteException exception) {
        Log.e("CallbackDemo", "request failed", exception);
    }
});
```

看 ICallbackCalculator.java 的 Proxy.registerCallback 中的连续原文：

```
_data.writeInterfaceToken(DESCRIPTOR);
_data.writeStrongInterface(callback);
boolean _status = mRemote.transact(Stub.TRANSACTION_registerCallback, _data, _reply, 0);
_reply.readException();
```

**mRemote 是业务 Binder，决定本次事务送到服务端；callback 是 Parcel 参数，描述客户端创建的另一份 Binder 实体。** writeStrongInterface 最终写入 callback.asBinder()，不会把整个匿名 Java 对象序列化到服务端。这里的同步 _reply 只是注册事务的响应，也不是以后通知结果的 callback。

Driver 处理该参数时，按前面的 binder_translate_binder 路径，为客户端 callback 创建或复用 binder_node，并为服务端建立 binder_ref。服务端解包得到自己进程的 BpBinder、Java BinderProxy；业务接口 Stub 随后执行：

```
com.example.bindercallback.ICalculatorCallback _arg0;
_arg0 = com.example.bindercallback.ICalculatorCallback.Stub.asInterface(data.readStrongBinder());
this.registerCallback(_arg0);
```

**服务端收到的 _arg0 是 ICalculatorCallback.Stub.Proxy，内部持有指向客户端的 BinderProxy。** registerCallback 在服务端执行的是“保存这份代理”，不是在服务端 new 一个客户端 callback 实现。

### 服务端保存回调代理 再发起独立的反向事务

保存方式可以使用 RemoteCallbackList.java。它按 callback.asBinder() 管理注册，关联死亡通知；客户端进程死亡时可以移除相应回调。下面是服务端教学代码的字段：

```
private final RemoteCallbackList<ICalculatorCallback> callbacks =
        new RemoteCallbackList<>();
private final ExecutorService callbackWorker = Executors.newSingleThreadExecutor();
```

业务 Stub 内的注册与注销方法：

```
@Override public void registerCallback(ICalculatorCallback callback) {
    if (callback != null) callbacks.register(callback);
}
@Override public void unregisterCallback(ICalculatorCallback callback) {
    if (callback != null) callbacks.unregister(callback);
}
```

同一个 Stub 的 addAndNotify 把计算和通知安排到单一工作线程，避免多个广播同时交叉执行：

```
@Override public void addAndNotify(int a, int b) {
    callbackWorker.execute(() -> broadcastResult(a + b));
}
```

broadcastResult 是服务端自己的普通 Java 方法，重点是循环中的 **onResult(value)**：

```
private void broadcastResult(int value) {
    int count = callbacks.beginBroadcast();
    try {
        for (int index = 0; index < count; index++) {
            try { callbacks.getBroadcastItem(index).onResult(value); }
            catch (RemoteException exception) {
                Log.w("CallbackDemo", "callback failed", exception);
            }
        }
    } finally {
        callbacks.finishBroadcast();
    }
}
```

本例选择先把任务放进服务端 Executor，再由 callback 通知结果。与直接在 Binder 接收线程算完再回复相比，它把接收线程较早交回线程池，却增加了任务排队、取消和订阅清理的责任；同步返回只能说明这一步排队已完成。这里比较的是示例的业务组织方式，不能据此推断异步一定更快。

这组代码向当前注册者广播。若业务只向某次请求的发起者返回，需要增加请求与回调的对应关系。这里使用默认 RemoteCallbackList 的广播方式。完整工程在 Activity 退出时先停止新的界面处理，将注销请求放进客户端工作队列，并在主线程立即 unbindService；注销是尽力完成的独立请求，不要求它阻塞主线程。服务端组件销毁时结束工作任务并调用 callbacks.kill()。因此既要有业务注销协议，也要处理组件或进程已不可用的分支。

继续展开服务端实际调用的 ICalculatorCallback.java 的 Proxy.onResult：

```
_data.writeInterfaceToken(DESCRIPTOR);
_data.writeInt(value);
boolean _status = mRemote.transact(Stub.TRANSACTION_onResult, _data, null, android.os.IBinder.FLAG_ONEWAY);
```

**这是另一份接口代理：它的 mRemote 持有 callback 的 BinderProxy，事务的目标 handle 指向客户端节点。** 原业务代理的目标没有改变。回调沿 Java BinderProxy → JNI → 服务端 BpBinder → IPCThreadState → ioctl 进入 Driver；Driver 根据服务端的 callback handle 找到客户端 callback 的 binder_node，把事务交给客户端进程。

客户端 libbinder 接收后，经 JavaBBinderExt 回到原来的 ICalculatorCallback.Stub.onTransact，生成代码读取参数并调用客户端实现：

```
int _arg0;
_arg0 = data.readInt();
this.onResult(_arg0);
```

**最终执行的是最初在客户端 new 出来的 callback.onResult。** 本例远程 oneway 回调由客户端 Binder 接收线程分发，回调中的 Handler.post 才将日志后的处理交给主线程。业务回调没有 ServiceDispatcher 帮忙切线程；如果换成同步嵌套回调，还可能涉及等待线程上的重入分发，不能将所有 callback 都认定为固定的一条线程。

下面画的是机制时序，Driver 的箭头分别标出两次事务所定位的节点；同步响应仅作简写，完整返回协议见 2.7。

![服务端保存回调代理 再发起独立的反向事务的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_21.png)

图中回调发生在同步响应之后是便于阅读的一种可能执行顺序。工作线程与回复路径可以并发，应用不能假定一定先收到 addAndNotify 的返回，再收到结果通知。

观察两份本地代理和两个节点的变化：注册事务的目标是业务节点，callback 参数经翻译后建立服务端引用；反向通知才面向客户端节点。

![首次导出 callback 建立另一节点和服务端本地代理，再反向通知客户端](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_22.gif)

### 怎样数节点 怎样观察回调

| 对象或动作 | 是否对应另一份 binder_node |
| --- | --- |
| 服务端创建的业务 Stub 实例 | 对应服务端业务节点 |
| 客户端独立创建的 callback Stub 实例 | 对应另一个客户端回调节点 |
| 同一个 callback 多次注册或多次调用 | 本例引用持续存活时复用同一实体节点，不因每次调用新建节点 |
| 同一实体在其他进程的 BpBinder、BinderProxy、AIDL Proxy | 是代理包装，不各自再产生一份实体节点 |
| 一次同步调用的 reply Parcel | 沿原事务回复，不因为有返回值而自动创建回调节点 |
| bindService 的 InnerConnection | 还有独立的连接回调节点，与业务 callback 不同 |

节点数量取决于实际导出的 Binder 实例，不按方法数、事务方向或线程数计算。这里的复用以 Native 实体和相应引用仍存活为条件；注销后再注册，不保证沿用之前的节点编号。JavaBBinderHolder 的弱引用与按需重建见 2.10。多个客户端分别 new callback Stub，通常对应多个回调节点；一个客户端创建两份不同的 callback Stub，也不是因为接口类型相同就合并成一份。

运行扩展示例时，可以在客户端 callback、服务端 addAndNotify、broadcastResult 与主线程处理处记录 PID/TID，并在 Host 观察：

```
"$chapter2_adb" -s "$chapter2_serial" logcat -v threadtime -s CallbackDemo:I '*:S'
```

预期结果是客户端收到数值 15，服务端调用代理的位置与客户端 callback 的执行位置属于不同进程。日志用于验证执行方向与线程；节点和 handle 的真实编号要另结合匹配 Kernel 的 Binder 调试信息，不能从 Proxy 类名推导出来。完整工程的两端日志和线程位置，可以与 2.12 的实际记录和 Trace 对照。

## 2.10 回看 Java 与 Native 对象的创建关联

前面的调用主线使用了已经存在的 Parcel 和 Binder 包装。现在沿对象创建的时间线回看：**先建立关联，发送时读取关联，接收新引用时再按缓存规则创建或复用代理。** 这一节可在首次读通 2.4～2.9 后深入，也可以通过字段名随时查阅。

### 先认识引用与指针的四个层次

| 名称 | 含义 | 阅读时怎样判断 |
| --- | --- | --- |
| Java 引用 | 当前运行时管理的对象引用 | 不能当作其他进程可访问的地址 |
| Native 指针 | 当前进程地址空间中的 C++ 对象位置 | Java long 字段可以保存它，但所属进程仍不变 |
| sp 与 wp | Native 强引用与弱引用包装 | 强引用参与保活；弱引用需要尝试提升后再使用 |
| handle 与 binder_ref | 本进程用于访问远端实体的描述值与 Kernel 引用记录 | 与 Native 指针、JNI 字段标识分开理解 |

JNI 的 jfieldID 标识“某个类中的哪个字段”，不是字段里保存的对象地址。NativeAllocationRegistry 将 Java 对象的回收与对应 Native 清理动作关联；它并不让所有引用立即消失。

### 进程先打开 Binder 设备 并建立接收映射

来源：ProcessState.cpp，ProcessState 构造函数。进程首次建立对应 Binder 通信状态时，打开设备并预留接收事务的映射区：

```
unique_fd opened = open_driver(driver, &error);

if (opened.ok()) {
    // mmap the binder, providing a chunk of virtual address space to receive transactions.
    mVMStart = mmap(nullptr, BINDER_VM_SIZE, PROT_READ, MAP_PRIVATE | MAP_NORESERVE,
                    opened.get(), 0);
```

ioctl 是向打开的设备提交控制请求的系统调用，mmap 将相应内存映射进本进程地址空间；二者用途不同。这里的映射使接收者可以读取 Driver 准备的载荷页，2.6 的 copy_from_user 仍需把发送数据写到接收缓冲区。映射建立不表示每次调用都重新创建相同地址区，更不授予应用访问其他应用任意内存的能力。

### mNativePtr 在进入 transact 之前就已建立

为什么读取一个字段就能拿到 Parcel？Proxy 中的 Parcel.obtain() 已准备好 Java 与 Native 的对应关系。文件：Parcel.java。obtain 可以复用池中对象；没有可复用对象时创建 new Parcel(0)，构造函数再调用下面的 init：

```
private void init(long nativePtr) {
    if (nativePtr != 0) {
        mNativePtr = nativePtr;
        mOwnsNativeParcelObject = false;
    } else {
        mNativePtr = nativeCreate();
        mOwnsNativeParcelObject = true;
    }
}
```

**新建路径的关键是 mNativePtr = nativeCreate()。** nativeCreate 在 android_os_Parcel.cpp 的 gParcelMethods 中绑定到 Native 创建函数：

```
{"nativeCreate",              "()J", (void*)android_os_Parcel_create},
```

对应 android_os_Parcel_create 完成分配，并把地址以 jlong 返回 Java：

```
static jlong android_os_Parcel_create(JNIEnv* env, jclass clazz)
{
    Parcel* parcel = new Parcel();
    return reinterpret_cast<jlong>(parcel);
}
```

**创建时建立关联，transact 时读取关联，所以无需在 transact 入口重新创建或编码这份 Parcel。** 注意另一个分支可包装已有 Native Parcel，并用 mOwnsNativeParcelObject 区分所有权；不能把所有 Java Parcel 都说成自己分配 Native 对象。

Proxy 调用的 writeInt 也已经用到这个关联。Parcel.java 的 writeInt 内部调用：

```
int err = nativeWriteInt(mNativePtr, val);
```

它把同一个 mNativePtr 传给 Native 写入函数。该方法注册到 android_os_Parcel_writeInt，在 android_os_Parcel.cpp 中实现如下：

```
static int android_os_Parcel_writeInt(CRITICAL_JNI_PARAMS_COMMA jlong nativePtr, jint val) {
    Parcel* parcel = reinterpret_cast<Parcel*>(nativePtr);
    return (parcel != NULL) ? parcel->writeInt32(val) : OK;
}
```

**从保存的地址取得 Native Parcel，再调用 writeInt32 写入 val。** 因此 parcelForJavaObject 取回的是前面已经写过参数的 Native Parcel，不是把 Java 对象变成 BinderProxy，也不是在这里才把 7、8 跨进程发送出去。

### mNativeData 来自先前收到 Binder 引用时的包装

2.8 已说明业务引用怎样送达客户端。这里回看收到引用时的包装过程，obj 是最终用于发送业务事务的 Java BinderProxy。

读取 Binder 引用有一个可追踪的入口：android_os_Parcel.cpp 的 android_os_Parcel_readStrongBinder，在 Native Parcel 有效时执行：

```
return javaObjectForIBinder(env, parcel->readStrongBinder());
```

**readStrongBinder() 取得 Native IBinder，javaObjectForIBinder 为 Java 返回对应的 Binder 对象。** 本例远端引用对应的 Native 代理是 BpBinder；它从 handle 取得或复用代理的实现，可沿 Parcel.cpp 的 unflattenBinder 与 ProcessState.cpp 的 getStrongProxyForHandle 继续读。

**先明确位置：本例的 BpBinder 是客户端的 C++ 对象。指向它的指针属于客户端进程虚拟地址空间，不是服务端对象的地址。** 服务端本地 Binder 与 Java Stub 是另一组对象。

BpBinder 在哪里创建？在接收远端引用、需要为 handle 建立本地代理时，ProcessState.cpp 的 getStrongProxyForHandle 检查代理缓存。需要新建的分支执行：

```
sp<BpBinder> bp = BpBinder::PrivateAccessor::create(handle, &postTask);
e->binder = bp.get();
if (bp) e->refs = bp->getWeakRefs();
result = bp;
```

**这是在客户端进程内为 handle 建立或保存代理。** 已有可复用代理时走其他分支，不是每次取得引用都必定新分配。

再向下一层：BpBinder.h 的 PrivateAccessor::create 只转交给真正的工厂：

```
return BpBinder::create(handle, postTask);
```

最终 BpBinder.cpp 的 BpBinder::create(int32_t handle, ...) 在检查通过后创建对象：

```
return sp<BpBinder>::make(BinderHandle{handle}, trackedUid);
```

**sp<BpBinder>::make(...) 创建客户端 Native 堆中的 BpBinder，BinderHandle{handle} 记录用于访问远端实体的 handle。** 之后 javaObjectForIBinder 才把得到的 Native IBinder 放进下面的 BinderProxyNativeData。两种对象由不同代码创建，不能把包装结构的 new 当成 BpBinder 的创建。

切回 android_util_Binder.cpp，符号 javaObjectForIBinder。在非本地 Java Binder 的包装路径上：

```
BinderProxyNativeData* nativeData = new BinderProxyNativeData;
nativeData->mOrgue = sp<DeathRecipientList>::make();
nativeData->mFrozenStateChangeCallbackList = sp<FrozenStateChangeCallbackList>::make();
nativeData->mObject = val;
```

**nativeData->mObject = val 将 Native IBinder 保存在包装结构里。**mObject 的声明位于同文件 BinderProxyNativeData，类型是强引用：

```
sp<IBinder> mObject;
```

同一包装函数随后调用 Java 的 BinderProxy.getInstance，把包装结构地址传过去：

```
jobject object = env->CallStaticObjectMethod(gBinderProxyOffsets.mClass,
        gBinderProxyOffsets.mGetInstance, (jlong) nativeData, (jlong) val.get());
```

getInstance 会检查已有代理缓存；需要新建时，进入 BinderProxy.java 的构造函数：

```
private BinderProxy(long nativeData) {
    mNativeData = nativeData;
}
```

**至此，Java BinderProxy.mNativeData → BinderProxyNativeData → mObject → Native IBinder 的关系已经建立。** 这些步骤发生在取得或包装引用时，不是每次 add 都重新执行。已有 BinderProxy 可被复用；完整实现还负责多余包装结构与 NativeAllocationRegistry 的生命周期管理。

这里的 mNativeData 保存的是客户端 Native 包装结构地址，mObject 保存的是客户端代理；它们都不是服务端 Java 对象地址，也不等于 Driver 使用的整数 handle。

![mNativeData 来自先前收到 Binder 引用时的包装的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_23.png)

**客户端 → Binder Driver → 服务端的箭头是事务传递，不是客户端拿着服务端指针直接解引用。** 服务端对象地址只在服务端自己的地址空间中有意义。

### 服务端 Stub 怎样关联 Native Binder 实体

在本章 DemoService 中，Stub 是字段初始化时创建的，并不是每次执行 onBind 都 new 一次。对象实例化发生在 Service 创建期间；它的 Binder 父类构造函数位于 Binder.java：

```
mObject = getNativeBBinderHolder();
NoImagePreloadHolder.sRegistry.registerNativeAllocation(this, mObject);
```

**Java Binder.mObject 是保存 Native Holder 地址的 long 字段。** 它不同于 BinderProxyNativeData 中类型为 sp<IBinder> 的同名 mObject，不能因为名字一样就认为保存的是同一种内容。

getNativeBBinderHolder 在 android_util_Binder.cpp 中创建 Holder：

```
JavaBBinderHolder* jbh = new JavaBBinderHolder();
return (jlong) jbh;
```

| 对象 | 分配位置 | 本例的创建或关联时机 |
| --- | --- | --- |
| DemoService、ICalculator.Stub 实例 | 服务端 Java 堆 | 创建组件、执行示例字段初始化时 |
| JavaBBinderHolder | 服务端 Native 堆 | Binder 父类构造时，地址保存到 Java mObject |
| JavaBBinderExt | 服务端 Native 堆 | 需要取得 Native IBinder 时按需创建或复用 |
| binder_node | Kernel | Binder 实体被导出、Driver 需要记录它时创建或复用 |

为什么还需要 JavaBBinderExt？publishService 生成的传输代码写入 Binder 参数时，Parcel 的 JNI 写入入口会做以下交接。文件：android_os_Parcel.cpp，符号 android_os_Parcel_writeStrongBinder：

```
const status_t err = parcel->writeStrongBinder(ibinderForJavaObject(env, object));
```

对本例这个本地 Java Binder，ibinderForJavaObject 先从其 mObject 取得 Holder，再执行：

```
return jbh->get(env, obj);
```

Holder.get 先尝试从弱引用取得已有桥接对象；需要创建时才执行：

```
b = sp<JavaBBinderExt>::make(env, obj);
```

**JavaBBinderExt 使 Native Binder 事务能够回到原来的 Java Stub。** 它在构造时通过 NewGlobalRef 关联 Java 对象；Holder 对桥接对象使用弱引用，Native 强引用与 JNI 全局引用共同参与生命周期管理。服务端实体不会因为传输而被克隆成另一个进程中的 DemoService。

这些对象的关联解释了 2.5 的两个读取动作：parcelForJavaObject 找当前数据，getBPNativeData 找当前目标。接下来按所有权区分它们的释放，避免把“同一次绑定中创建”误认为“同一次解绑时一起销毁”。

## 2.11 区分事务缓冲区 对象引用与组件生命周期

一次 add 返回以后，请求与响应已经完成业务作用；ICalculator 代理仍要留给下一次调用。**事务结束只归还本次传输所用的资源，长期对象引用与 Android Service 生命周期另行管理。**

### 请求接收数据与响应接收数据分别由谁归还

| 数据 | 接收缓冲区属于谁 | 谁持有读取包装 | 本例的归还触发 |
| --- | --- | --- | --- |
| add 的请求 | 服务端进程 | 服务端 Native 请求 Parcel；Java 包装不拥有该 Native 对象 | 本例同步分支在 sendReply 前显式清空请求数据 |
| add 的响应 | 客户端进程 | Proxy 的 reply Java Parcel 及其 Native Parcel | Proxy finally 中 recycle，Native 释放已关联响应数据 |
| Proxy 写出的请求参数 | 客户端用户空间 | 自己构造的 Native Parcel 参数区 | recycle 清理自己的参数和对象引用；不能将它等同于服务端接收区 |

服务端 Java Binder.execTransact 的 Parcel.obtain(dataObj) 包装已有 Native Parcel，回收 Java 包装不会替代 Native 宿主的释放。本例同步分支已在 sendReply 前通过 buffer.setDataSize(0) 触发接收数据归还；Native Parcel 的析构也会进入 freeDataNoInit，不能只按作用域结束推断本次数据何时释放。响应数据则可以由客户端 Java recycle 经 JNI 触发。下面沿客户端 reply 的实际路径读到 Driver。

### 从 reply.recycle 追到 BC_FREE_BUFFER

来源：Parcel.java，recycle 调用 freeBuffer，拥有 Native Parcel 的分支继续执行：

```
if (mOwnsNativeParcelObject) {
    nativeFreeBuffer(mNativePtr);
}
```

JNI 注册将 nativeFreeBuffer 绑定到 android_os_Parcel.cpp 的 android_os_Parcel_freeBuffer：

```
Parcel* parcel = reinterpret_cast<Parcel*>(nativePtr);
if (parcel != NULL) {
    parcel->freeData();
}
```

Native Parcel::freeData 调用 freeDataNoInit。对于 2.7 中 ipcSetDataReference 设置了 owner 回调的数据，Parcel.cpp 执行：

```
mOwner(mData, mDataSize, kernelFields ? kernelFields->mObjects : nullptr,
       kernelFields ? kernelFields->mObjectsSize : 0);
```

**mOwner 是归还这份外部接收数据的函数，不是服务端 Java 对象。** 本例关联的函数是 IPCThreadState::freeBuffer，其末尾将释放命令写入当前线程的 mOut：

```
state->mOut.writeInt32(BC_FREE_BUFFER);
state->mOut.writePointer((uintptr_t)data);
state->flushIfNeeded();
```

flushIfNeeded 与后续收发共同决定命令何时真正提交；不能把写入 mOut 当成 Driver 已经处理完。服务端 Native 请求 Parcel 对接收数据的释放也汇入同一个命令路径。

### Driver 查找本进程的缓冲区 再归还空间

来源：binder.c，binder_thread_write 的 BC_FREE_BUFFER 分支。读取命令里的接收数据地址以后，按当前进程分配器查找可归还缓冲区：

```
buffer = binder_alloc_prepare_to_free(&proc->alloc,
				      data_ptr);
```

它校验地址、状态与重复释放等条件，通过后才调用：

```
binder_free_buf(proc, thread, buffer, false);
```

binder_free_buf 处理事务与异步队列关联，末尾分别释放载荷携带的对象资源和缓冲区空间：

```
binder_release_entire_buffer(proc, thread, buffer, is_failure);
binder_alloc_free_buf(&proc->alloc, buffer);
```

**缓冲区归还后可以供后续事务复用；这不等于 Kernel 同时删除所有 binder_node。** 载荷中的临时引用与另外保存的长期强引用也不能合并计算。

### callback 注销与代理释放是另一个闭环

在 2.9 的示例中，客户端通过同一个 callback 对象调用 unregisterCallback；服务端 RemoteCallbackList 移除注册和相应死亡监听。客户端仍持有自己的 callback 字段，其他进程也可能持有引用，所以注销只是解除这项业务订阅。

再看远端 Java BinderProxy 的 Native 生命周期。BinderProxy.getInstance 把 nativeData 登记到 NativeAllocationRegistry；Java 对象满足回收条件时，对应 android_util_Binder.cpp 的 BinderProxy_destroy 负责清理：

```
delete nativeData;
IPCThreadState::self()->flushCommands();
```

删除包装结构会释放其中 sp<IBinder>。如果这正好使 BpBinder 的最后一个 Native 强引用结束，BpBinder::onLastStrongRef 经 IPCThreadState::decStrongHandle 通知 Driver：

```
mOut.writeInt32(BC_RELEASE);
mOut.writeInt32(handle);
flushIfNeeded();
```

**这条释放路径包含条件判断和异步回收，不是设置某个 Java 字段为 null 后立即执行的固定时序。** 弱引用还通过 BC_DECREFS 管理。Driver 的 BC_ACQUIRE/BC_RELEASE 等分支调用 binder_update_ref_for_handle，在增减引用时分别执行：

```
if (increment)
	ret = binder_inc_ref_olocked(ref, strong, NULL);
else
	delete_ref = binder_dec_ref_olocked(ref, strong);
```

binder_dec_ref_olocked 只有在强、弱计数都归零等条件满足时，才清理这份 binder_ref：

```
if (ref->data.strong == 0 && ref->data.weak == 0) {
	binder_cleanup_ref_olocked(ref);
	return true;
}
```

binder_node 的宿主、其他进程引用及在途工作还要另行判断。JavaBBinderExt 的 JNI 全局引用与 Holder 的弱引用关系见 2.10；Kernel 不直接对 Java 对象执行垃圾回收。

### unbindService 解除绑定 不等于全部内存立即释放

文件：ContextImpl.java，符号 unbindService：

```
IServiceConnection sd = mPackageInfo.forgetServiceDispatcher(
        getOuterContext(), conn);
try {
    ActivityManager.getService().unbindService(sd);
} catch (RemoteException e) {
    throw e.rethrowFromSystemServer();
}
```

客户端移除相应 ServiceDispatcher 记录并通知系统解除绑定。框架、应用字段、Java 垃圾回收、Native 引用计数和 Driver 协议共同决定后续对象何时回收，不能把这四种生命周期合在一起：

| 被管理的内容 | 释放或结束的含义 |
| --- | --- |
| 本次事务接收缓冲区 | libbinder 经 BC_FREE_BUFFER 等路径归还空间，不等于删除服务实体 |
| 绑定关系与连接记录 | Framework 解除这组组件连接，并按组件规则决定后续状态 |
| Java/Native 代理及桥接对象 | 在相应引用不再持有后，由各自的回收机制处理 |
| Kernel 的 binder_ref 与 binder_node | 按引用状态与宿主进程状态维护，不因一次 Parcel 回收就全部删除 |

只要应用或其他框架记录还持有引用，相关对象就可能继续存在。Service 组件是否销毁还与其他绑定、是否被 startService 启动等条件有关；组件生命周期也不能代替对 Binder 对象引用的检查。服务端进程退出时，旧代理对象仍可能留在客户端内存中，但原实体已不可用，后续需按死亡与调用失败处理。

### 描述符检查与身份检查分别解决什么

本例 Service 不对外导出，客户端与服务端通常同 UID；记录 callingUid 用来观察调用身份。真实跨应用或系统接口仍需按业务检查调用者权限、UID 与对象访问规则，Driver 检查不能替代全部业务授权。

enforceInterface 检查接口协议；Binder.getCallingUid 用于理解当前 Binder 调用者身份。把工作丢给另一线程后，不能假设仍读到原调用者身份。clearCallingIdentity 改变当前线程后续操作的身份上下文，需要按职责使用并在 finally 中恢复，不能把它当成通用的权限检查开关。

2026-10-20 的资源释放与异常死亡实验分别观察请求/回复缓冲区和独立 token 引用，并验证 callback 客户端与服务端的异常退出。先理解本节各自的生命周期，再用实验确认具体对象的状态。

### 死亡代理 DeathRecipient 怎样从注册走到通知

前面讨论的是“引用何时释放”；远端进程突然消失时，本地还需要知道**代理指向的实体已经不可用了**。这正是 linkToDeath 的用途。常说的“死亡代理”在这里应拆成应用实现的 **IBinder.DeathRecipient 死亡接收者**、JNI 的 **JavaDeathRecipient 桥接对象**，以及 Driver 保存的死亡登记；它不是又创建了一份业务 AIDL Proxy。

| 对象 | 所在位置 | 保存或处理什么 |
| --- | --- | --- |
| BinderProxy / BpBinder | 监听方进程 | 原有远端代理；BpBinder 的 mObituaries 管理接收者记录 |
| IBinder.DeathRecipient | 监听方 Java 层 | 应用实现 binderDied，更新连接状态、清理业务等 |
| JavaDeathRecipient | 监听方 Native 层 | 实现 Native IBinder::DeathRecipient，把通知带回 Java |
| binder_ref_death | Kernel | 关联监听方 binder_ref，保存死亡工作和回传 cookie |
| 被监听的 binder_node | Kernel | 远端实体的节点，宿主退出时触发关联引用的死亡处理 |

本节仍沿 **Java AIDL + Kernel Binder**。如果同进程直接拿到本地 Binder，Binder.java 的 linkToDeath 是空实现；与监听本进程里普通 Java 对象的 GC 不同。

#### 注册入口仍使用原来的业务代理

在客户端拿到远端 IBinder 后调用 binder.linkToDeath(death, 0)，death 是自己的 Java 接收者。下面是 BinderProxy.java 的 linkToDeath 方法体：

```
linkToDeathNative(recipient, flags);
mDeathRecipients.add(recipient);
```

**先进入 Native 登记，成功后 Java 列表保留接收者。** 如果远端已经死亡，注册也可能抛 RemoteException，不能默认“注册完再开始考虑竞态”。保存接收者也不等于保活远端进程。

进入 android_util_Binder.cpp 的 android_os_BinderProxy_linkToDeath。它先沿 2.10 的 mNativeData 关联取得已有 Native 代理：

```
BinderProxyNativeData *nd = getBPNativeData(env, obj);
IBinder* target = nd->mObject.get();
```

接着在非本地 Binder 分支创建桥接对象，并交给同一个 target：

```
sp<DeathRecipientList> list = nd->mOrgue;
sp<JavaDeathRecipient> jdr = sp<JavaDeathRecipient>::make(env, recipient, list);
status_t err = target->linkToDeath(jdr, NULL, flags);
```

**JavaDeathRecipient 是在监听方创建的 Native 对象；被监听目标仍是原 BpBinder 对应的远端实体。** 它不继承业务 Stub，不需要额外导出一个 callback binder_node。后面的 Driver 管理命令也不是一次 AIDL 业务方法调用。

#### BpBinder 聚合接收者 由 Driver 记录一份死亡登记

BpBinder.cpp 的 linkToDeath 用 mObituaries 保存 Obituary 记录。首次建立列表、且走 Kernel Binder 分支时，执行以下连续代码：

```
getWeakRefs()->incWeak(this);
IPCThreadState* self = IPCThreadState::self();
self->requestDeathNotification(binderHandle(), this);
self->flushCommands();
```

同一 BpBinder 可以登记多个本地接收者，但不会为每一个接收者都重复向 Driver 增加一份独立登记。**列表管理在用户空间聚合，Kernel 登记关联这份 handle 的 binder_ref。** Obituary.recipient 是 Native 的 wp<DeathRecipient>，此例指向 JavaDeathRecipient；JNI 的 mOrgue 列表则持有这份 Native 桥接对象的强引用。它们与 Java 接收者的 JNI 强弱引用是不同关系，后者的版本条件在本节末尾说明。

IPCThreadState.cpp 的 requestDeathNotification 将这三个值写进当前线程的命令流：

```
mOut.writeInt32(BC_REQUEST_DEATH_NOTIFICATION);
mOut.writeInt32((int32_t)handle);
mOut.writePointer((uintptr_t)proxy);
```

**handle 用来定位监听方的引用；这里的 proxy 指针作为 cookie 原样回传。** 它是监听方进程中 BpBinder 的地址，不是远端地址，也不是 Kernel 为 Java 对象分配的地址。Driver 不通过这个指针调用 BpBinder；收到通知后，监听方自己的 libbinder 才把 cookie 解释回本地指针。它与 Native linkToDeath 参数里供调用者使用的 cookie 也要分开看，此处传下去的是 this。

匹配 Kernel binder.c 的 binder_thread_write 分配并检查 binder_ref_death 后，把登记关联到 ref；相应连续摘录为：

```
binder_stats_created(BINDER_STAT_DEATH);
INIT_LIST_HEAD(&death->work.entry);
death->cookie = cookie;
ref->death = death;
```

若此时该节点宿主已经不存在，后续分支会直接安排死亡工作。因此“我注册之前查过 isBinderAlive 为真”不能保证登记、通知和下一次调用之间没有死亡竞态。

下面是注册与通知的完整机制时序图；“监听方”在普通服务调用中通常是客户端，在反向 callback 场景中则可以是服务端：

![BpBinder 聚合接收者 由 Driver 记录一份死亡登记的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_24.png)

#### Driver 怎样感知宿主进程退出

**入口是 Binder 设备文件的 release 回调。** 宿主进程打开 Binder 设备后，内核保存一份文件对象与 Binder 进程状态的关联；进程退出时，Linux 回收文件引用，最终由 VFS 调用该设备的 release。Driver 从这里开始释放连接、清理节点，随后才产生我们前面讨论的死亡通知。因此 SIGKILL 不要求应用先执行 onDestroy，也不要求死亡进程再给 Driver 发一条告别消息。

先认识三个不同对象：fd 是进程文件表里的编号，struct file 是内核中的打开文件对象，binder_proc 则是这次 Binder 打开连接的驱动状态。**退出清理沿文件引用找到 binder_proc，不靠 Java Service 的生命周期回调找到它。** 下面是本章固定 Kernel 基线的退出主路径，图中方框写明引用条件；共享文件表或其他文件引用仍在时，不能直接跨过这些条件：

![Driver 怎样感知宿主进程退出的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_25.png)

**先看打开时怎样保存关联。** drivers/android/binder.c 的 binder_open 分配并初始化 binder_proc，然后执行：

```
filp->private_data = proc;
```

同文件的 binder_fops 为该设备登记了以下连续操作项：

```
.open = binder_open,
.flush = binder_flush,
.release = binder_release,
```

**private_data 把打开的文件与 Driver 状态连起来；release 指针告诉 VFS，文件最终回收时调用哪个驱动函数。** 这也解释了为什么下面的文件回收流程能够进入 Binder，而不需要额外查询这个 PID 是否还活着。

**再看任务退出怎样归还文件表。** kernel/exit.c 的 do_exit 先后执行 exit_mm、exit_files 和后面的 exit_task_work，分别参与地址空间、文件表和任务延后工作的收尾。与文件表交接的一行是：

```
exit_files(tsk);
```

fs/file.c 的 exit_files 取出 tsk->files、解除当前任务对它的关联，再调用 put_files_struct。后者只有在共享文件表的引用减到零时，才执行以下连续片段：

```
if (atomic_dec_and_test(&files->count)) {
    struct fdtable *fdt = close_files(files);
```

close_files 遍历打开的 fd，对对应 struct file 调用 filp_close。fs/open.c 的 filp_close 中有以下连续语句：

```
retval = filp_flush(filp, id);
fput(filp);
```

**文件表的引用计数和文件对象的引用计数是两层条件。** 同一进程的线程可以共享文件表，单独一条线程退出时，其他线程仍在使用它，便不会因此清空整个表。即使某个 fd 被关闭，dup 等形成的其他引用、尚未回收的映射等也可能继续持有 struct file；死亡通知不能按“出现一次 close”来推断。

**最后一份文件引用结束后，VFS 才进入设备回调。** fs/file_table.c 的 fput 首先检查：

```
if (atomic_long_dec_and_test(&file->f_count)) {
    struct task_struct *task = current;
```

本版本普通任务的最终回收可登记为 task_work，经 ____fput 调用 __fput；do_exit 后面的 exit_task_work 会处理退出任务的这些工作。另有 delayed_fput 等延后路径，所以不应把 fput 简化成总是立即、直接调用 Driver。__fput 中真正跨入设备实现的连续片段为：

```
if (file->f_op->release)
    file->f_op->release(inode, file);
```

**这里的 file->f_op 就能找到前面的 binder_fops，因此调用的是 binder_release。** Binder 的 flush 与 release 也要分开：前面的 filp_flush 可以调用 binder_flush，后者安排 BINDER_DEFERRED_FLUSH；释放整份 Binder 连接的入口则是 release 安排的 BINDER_DEFERRED_RELEASE。

**Driver 收到 release 后，再把清理交给工作队列。** binder_release 从 filp->private_data 取回 binder_proc；移除相应调试条目后，执行：

```
binder_defer_work(proc, BINDER_DEFERRED_RELEASE);
```

binder_defer_work 在 binder_deferred_lock 锁内合并待处理标记，并在首次将该 proc 加入待处理列表时调度工作，连续摘录如下：

```
proc->deferred_work |= defer;
if (hlist_unhashed(&proc->deferred_work_node)) {
    hlist_add_head(&proc->deferred_work_node,
                  &binder_deferred_list);
    schedule_work(&binder_deferred_work);
}
```

binder_deferred_work 的处理函数是 binder_deferred_func。它从列表取出 proc 和待处理标记后，检查释放标记：

```
if (defer & BINDER_DEFERRED_RELEASE)
    binder_deferred_release(proc); /* frees proc */
```

**binder_deferred_func 从这里进入 binder_deferred_release。** 该函数将 proc->is_dead 置为 true，清理这份连接的线程、节点与引用；遍历其 binder_node 时调用 binder_node_release，后者给已登记的监听方排入死亡工作。VFS 的文件回收和 Binder 的工作队列都是内核管理的收尾，已经退出的 Java 进程无需参与。

这里的“宿主死亡”以常见的进程退出场景来理解；从 Driver 的准确触发点看，是对应 Binder 打开连接最终被释放。普通线程退出、某个 Service 执行 onDestroy、关闭一份仍有其他引用的 fd，都不能单独等同于整份连接释放。相反，若一个仍存活的 Native 进程主动彻底释放了相应 Binder 文件及映射，也可能让这份连接中的节点失去宿主。

以上为固定源码的链路说明；本章已有死亡 Trace 验证了后面的协议交付，没有逐函数跟踪这些 VFS 收尾步骤。源码范围与衔接校验保留本节摘录及来源。

下面展示先完成死亡登记、随后宿主退出的分支。沿文件引用、节点的宿主字段和监听方工作队列，观察退出怎样变成一项可读取的死亡通知。

![已登记的死亡通知随最后文件引用结束、延后清理和接收分派逐步交付](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_26.gif)

#### 宿主退出后 Driver 怎样把消息送回监听方

承接前面的 VFS release 与工作队列，binder_deferred_release 会逐个处理宿主节点，进入 binder_node_release。节点会失去原来的宿主关联；对于仍持有引用、且已登记死亡通知的监听方，函数在相应锁内执行：

```
ref->death->work.type = BINDER_WORK_DEAD_BINDER;
binder_enqueue_work_ilocked(&ref->death->work,
                            &ref->proc->todo);
binder_wakeup_proc_ilocked(ref->proc);
```

**入队的是监听方进程的工作，不是让已经退出的服务再主动调用一次 callback。** 监听方从自己的 Driver 接收循环取得这项工作；binder_thread_read 将其编码为 BR_DEAD_BINDER 并携带先前保存的 cookie。

IPCThreadState::executeCommand 的分支如下：

```
case BR_DEAD_BINDER:
    {
        BpBinder *proxy = (BpBinder*)mIn.readPointer();
        proxy->sendObituary();
        mOut.writeInt32(BC_DEAD_BINDER_DONE);
        mOut.writePointer((uintptr_t)proxy);
    }
    break;
```

**回传 cookie 找回的是原 BpBinder，BC_DEAD_BINDER_DONE 是处理确认。** BpBinder::sendObituary 会令 mAlive 为 0，取出接收者列表并设置 mObitsSent；通知接收者前会释放自己的 mLock。随后 reportOneDeath 提升接收者弱引用，仍存在时调用其 binderDied。这样，Driver 只需交付一项死亡事件，用户空间再分发给这份代理登记的接收者。

#### Native 回到 Java 之后运行在哪个线程

JavaDeathRecipient::binderDied 取得 Java 接收者与代理的局部引用后，通过 JNI 执行以下调用：

```
env->CallStaticVoidMethod(gBinderProxyOffsets.mClass, gBinderProxyOffsets.mSendDeathNotice,
                          jRecipient.get(), jBinderProxy.get());
```

BinderProxy.sendDeathNotice 在 try 中再调用：

```
recipient.binderDied(binderProxy);
```

IBinder.DeathRecipient 带 IBinder 参数的默认方法，会转给传统的无参数 binderDied()，所以前面示例的 lambda 也能收到通知。**这段 JNI 调用不会自动 post 到主线程；Java 代码在处理死亡命令的那条接收线程上执行。** 普通应用通常是自己的 Binder 接收线程，实际 TID 仍需结合日志；不要在里面执行长耗时操作或直接更新 UI。它与 onServiceDisconnected、另一个工作线程收到 DeadObjectException 之间也没有固定先后顺序。

2.7 的线程管理解释了这里为什么需要接收循环。反向 callback 的服务端也一样：RemoteCallbackList 监听的是客户端导出的 callback Binder；客户端宿主退出后，服务端收到这条链路的死亡通知，再移除自己的订阅记录，见 2.12 实验六。

#### 主动解除监听 与远端已经死亡分别怎样清理

目标仍存活、业务已经不关心它时，使用同一个 recipient 调用 unlinkToDeath。Java BinderProxy 移除自己的接收者；JNI 查找对应 JavaDeathRecipient，再调用 BpBinder::unlinkToDeath。Native 列表中最后一项移除时，才通过 clearDeathNotification 提交 BC_CLEAR_DEATH_NOTIFICATION。Driver 的 BR_CLEAR_DEATH_NOTIFICATION_DONE 回来后，libbinder 对先前登记期间增加的 BpBinder 弱引用执行 decWeak。

**取消登记、死亡事件交付和处理确认可能交错。** Driver 具有 DEAD_BINDER_AND_CLEAR 等工作状态来衔接这两类操作，不能把方法返回理解成 Kernel 的登记结构已经同步释放，或已经开始执行的业务清理被撤回。按 IBinder 的接口约定，binderDied 回调内不必再调用 unlinkToDeath；通常应使业务清理能承受调用失败与死亡通知的并发；更新连接状态时识别触发通知的旧 Binder，避免晚到通知清掉新连接，重连后对新代理重新登记。

本版本还有一处与旧博客不同的生命周期细节：Java BinderProxy.mDeathRecipients 持有 Java 接收者；JNI 是否使用弱引用由编译宏 BINDER_DEATH_RECIPIENT_WEAK_FROM_JNI 与 target SDK 判断共同决定，启用该分支且目标为 Android V/SDK 35 及以上时只保留 JNI 弱引用。**不能沿用“JNI 永远强持有接收者”的结论。** 放弃代理及相关引用后，不应指望一项死亡登记永久维持业务对象；需要独立接收通知时要自己管理接收者的可达性，也要及时清理不再需要的订阅。

#### 对照已保存的死亡实验

2026-10-20 的实测中，主控客户端 PID 4795 的 TID 4807 依次记录：

```
827.271762  BR_DEAD_BINDER
827.271766  BC_CLEAR_DEATH_NOTIFICATION
827.271865  BC_DEAD_BINDER_DONE
```

同一轮 Java 日志的 client binderDied 也运行在 TID 4807；发起 slowCall 的却是 TID 4831，它通过 **BR_DEAD_REPLY → DeadObjectException** 退出同步等待。**死亡通知和在途调用失败是两条相互关联、但各自返回的路径。** 这些协议 tracepoint 不显示 cookie，不能仅凭一条 BR_DEAD_BINDER 行识别任意业务对象；此处结合已知测试进程、线程与对应日志作对照。完整提取见协议复核记录。

![一端离开后另一端整理连接](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_27.png)

### 把释放与死亡分成四个问题

1. 本次请求和响应是否归还了接收缓冲区？看 Parcel 的所有权与 BC_FREE_BUFFER。

2. 对象引用是否还被应用、框架、订阅或在途事务持有？看代理引用和 Driver 计数。

3. Service 是否还需要存活？看绑定关系、启动状态与宿主进程。

4. 远端宿主已经退出时，监听方如何获知？看 DeathRecipient、Driver 死亡登记与接收循环。

服务端进程死亡会使原实体不可用，客户端旧代理仍可能占有本地内存；死亡通知是状态变化，不是立即清空所有对象。2.12 的死亡实验用于观察这一点。

## 2.12 用对照实验理解线程 单向调用与死亡

知道完整链路后，再用改变条件的方式检验理解。每组都记录源码、APK、设备版本、PID/TID 和日志，不能只写“测试通过”。

### 实验一 同步调用和 oneway 到底差在哪里

重新启动示例，观察客户端的工作线程、服务端线程以及两种 sleep 的耗时。预期同步 sleep 的客户端返回包含服务端业务等待；oneway 通常先结束客户端提交阶段，服务端随后完成业务。

生成的 Stub.Proxy.sleepOneway 中，只摘录与同步 add 调用对照的提交语句：

```
boolean _status = mRemote.transact(Stub.TRANSACTION_sleepOneway, _data, null, android.os.IBinder.FLAG_ONEWAY);
```

**与同步 add 对照：reply 变为 null，flags 变为 FLAG_ONEWAY。** 它没有业务响应 Parcel，也不会等待服务端业务方法完成后的 reply。Driver 与 libbinder 仍需处理提交和协议结果，可能有背压、调度、等待或失败。

![实验一 同步调用和 oneway 到底差在哪里的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_28.png)

图中单向调用的两条路径**不规定全局先后**：客户端可能在业务完成前返回，但不保证服务端一定在客户端返回后才开始。区别是是否等待业务 reply，不能凭这张图判断两端事件的固定先后。

它不会自动创建客户端 Java 工作线程。同进程优化若直接返回实现对象，sleepOneway 仍是普通 Java 调用，会等该方法执行结束；实验三可以验证这一点。

对同一远端 Binder 对象，oneway 调用有串行交付执行的规则；不要把它泛化为全进程所有对象的全局顺序。可以把客户端 one-way 调用增加为连续两次，观察服务端 begin/end 是否交错；同步调用则要考虑并发线程、线程池和可重入性。官方线程与异步事务说明

服务端并发读写共享数据必须自行同步。同步调用期间可能出现嵌套或反向调用，持锁跨进程调用可能造成死锁或重入问题，不能只靠“有 Binder 线程池”保证安全。

### 实验二 关闭远端进程并观察死亡通知

先确认当前仍使用 remote 进程配置，等待这轮业务执行结束。从日志读出 serverPid，再与两个进程列表核对。仅对本实验应用使用 run-as：

```
"$chapter2_adb" -s "$chapter2_serial" shell pidof com.example.binderdemo
"$chapter2_adb" -s "$chapter2_serial" shell pidof com.example.binderdemo:remote
read -r -p '输入核实后的 remote 服务端 PID：' chapter2_server_pid
"$chapter2_adb" -s "$chapter2_serial" shell \
  run-as com.example.binderdemo kill -9 "$chapter2_server_pid"
timeout 6 "$chapter2_adb" -s "$chapter2_serial" logcat -v threadtime \
  -s BinderDemoClient:I BinderDemoServer:I '*:S' \
  | tee "$chapter2_run/death.log"
```

预期旧 Binder 的 DeathRecipient 收到 binderDied，连接状态还可能触发 onServiceDisconnected。二者路径与线程不同，不要求日志顺序固定。BIND_AUTO_CREATE 也可能促使服务重建并重新连接，新 PID 与新 Binder 不能当作旧 Binder 复活。

run-as 要求应用可调试且包名正确；失败时先核实安装的 Manifest 与应用状态，不需要为此全局关闭设备安全机制。

2.11 的死亡通知链已把 Java 接收者、Native 代理列表和 Driver 登记接起来；2.7 的线程管理解释负责读取通知的线程从哪里来。它不提供下一次调用必定成功的保证：即使刚查询 isBinderAlive 为真，下一次仍可能失败。

### 实验三 改成同进程 对照 asInterface

先保存示例 Manifest：

```
cp "$chapter2_demo/AndroidManifest.xml" "$chapter2_run/AndroidManifest.remote.xml"
```

仅去掉 Service 的 android:process=":remote" 属性，保留其他内容。若使用 Host 脚本构建，为本轮另选新的空输出目录，把 2.3 命令的 --out 改为该目录，并将 chapter2_apk 更新为其中生成的 APK。采用 Soong 则重新构建模块并核对本轮产物。随后按 2.3 重新安装、force-stop 和启动，另存本轮日志。

| 观察项 | remote 配置 | 去掉 process 属性 |
| --- | --- | --- |
| 客户端与服务端 PID | 不同 | 相同 |
| asInterface 结果 | 生成的 Proxy | 通常直接返回本地 Stub 实现 |
| 业务执行线程 | 服务端 Binder 分发线程 | 本例客户端 Executor 调用线程 |
| oneway 的 sleep | 客户端不等业务 reply | 直接调用仍等待方法返回 |

同进程结果不能证明 Binder 跨进程传输有问题，它说明 asInterface 走了本地接口路径。该模式下不要执行上一组“杀 remote PID”的命令，因为已经没有独立 remote 进程。

对照结束后，先恢复 Manifest：

```
cp "$chapter2_run/AndroidManifest.remote.xml" "$chapter2_demo/AndroidManifest.xml"
```

再按所选构建路径重新构建、安装和启动，确保后续仍是双进程版本。Host 路径也要再次选新的空输出目录，并更新 chapter2_apk，不能沿用刚才的同进程版 APK。

### 实验四 把真实 Trace 对应到源码与线程

本章示例已在关键位置加入 Trace.beginSection/endSection。基础版客户端区间叫 BinderDemo.runCalls，服务端有 BinderDemo.add、BinderDemo.sync、BinderDemo.oneway；callback 版有 CallbackDemo.request、CallbackDemo.compute、CallbackDemo.onResult 和 CallbackDemo.mainResult。

准备好两个应用，先确认设备支持调度和 Binder 跟踪。在 Host 终端 A 开始一个 14 秒窗口，配置文件为 第二章Binder.pbtxt，完整内容见附录三：

```
"$chapter2_adb" -s "$chapter2_serial" shell atrace --list_categories
"$chapter2_adb" -s "$chapter2_serial" shell perfetto --txt -c - \
  -o /data/misc/perfetto-traces/chapter2.perfetto-trace \
  < "$chapter2_notes/示例/追踪配置/第二章Binder.pbtxt"
```

配置同时记录 Binder 事务、线程调度、进程名称和示例自己的 Trace 区间。**atrace_apps 包含主进程名与 :remote 进程名**，否则可能只能看到客户端自定义区间，看不到服务端的业务区间。它不自动开启所有应用或全部系统事件。

在设置了相同 adb 路径与 serial 的 Host 终端 B 中，在采集窗口内依次重启两个示例。基础版自动执行约 2.4 秒，等它的服务端 oneway end 后再启动 callback 版：

```
"$chapter2_adb" -s "$chapter2_serial" shell am force-stop com.example.binderdemo
"$chapter2_adb" -s "$chapter2_serial" shell am start -W \
  -n com.example.binderdemo/.MainActivity
```

继续启动 callback 版：

```
"$chapter2_adb" -s "$chapter2_serial" shell am force-stop com.example.bindercallback
"$chapter2_adb" -s "$chapter2_serial" shell am start -W \
  -n com.example.bindercallback/.MainActivity
```

窗口结束后，在 Host 拉取并打开自己的文件：

```
"$chapter2_adb" -s "$chapter2_serial" pull \
  /data/misc/perfetto-traces/chapter2.perfetto-trace "$chapter2_run/"
```

在 Perfetto UI 中按以下顺序观察，不把所有轨道同时展开：

1. 搜索 BinderDemo.sync，找到服务端 Binder 线程上的约 1200 ms 区间；对照客户端工作线程，观察它在这次同步事务中的等待。该区间包含示例主动休眠，不代表线程连续占用 CPU。

2. 查看紧接着的 BinderDemo.oneway。客户端 BinderDemo.runCalls 已可结束，服务端还在完成约 1200 ms 的业务。利用 Binder 事务和线程事件关联两端，不能只按时间接近判断。

3. 搜索 CallbackDemo.request，定位客户端提交注册和计算请求的线程；再定位服务端工作线程上的 CallbackDemo.compute。业务方法只是排队，因此这两个区间的结束时刻没有“计算必须先结束”的约束。

4. 找到客户端 Binder 线程上的 CallbackDemo.onResult，再找到主线程的 CallbackDemo.mainResult。两者通过 Handler 交接；这正是 2.9 的回调实现，不能把它误读成 Binder 自动回调主线程。

5. 查看事务的 Flow 或关联事件与双方 TID；同一个进程可有多条 Binder 接收线程。某一轮使用了同一 TID，不足以推出所有调用都固定分发到它。

本文的实测时间线与对应日志见本节后面的记录。调度状态用于区分 Running、Runnable 与等待；只有业务 Trace 区间而没有调度事件时，不能直接把整个区间当成 CPU 时间。缺少 Binder 或示例区间时，先核实配置、进程名与采集窗口，再判断机制。Perfetto 官方采集说明

### 对照 2026-10-16 的历史实测时间线

以下是 **2026-10-16 的设备实测**，与前面的预期判据分开记录。使用独立 data 冷启动的 Emulator，serial 为 emulator-5560，系统为 Android 17 userdebug，Kernel 为 6.12.58-android16-6-gccafb60de224-ab14828483。两个 APK 均由文中的 Host 工具链生成后安装；完整 fingerprint、关键日志、查询结果与检查项见 本轮运行证据。

**先看同步与 oneway。** 下图从实际 Trace 的业务区间提取重绘，保留真实起止时间与 TID，属于测量时间线，不是 Perfetto UI 截图。横轴以客户端 BinderDemo.runCalls 开始为 0 ms；红色虚线表示这个客户端调用序列结束。

![同步调用等待业务结果，单向调用提交后服务端继续执行](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_29.png)

客户端 PID 2458、工作线程 TID 2493；服务端 PID 2475、Binder 线程 TID 2489。客户端序列包含 getServerPid、add、sleepSync 和 sleepOneway，持续约 1208.86 ms；服务端的 sync 与 oneway 业务区间分别约 1201.46 ms、1200.31 ms。**客户端退出调用序列时，服务端 oneway 仍在继续。**

sync 业务区间内，调度数据记录了约 1200.423 ms 的 Sleeping 与 0.227 ms 的 Running，其余为可运行状态等时间。因此长条主要来自示例休眠，不能读成服务端消耗了 1200 ms CPU。对应日志中同步调用耗时为 1205 ms，单向提交耗时为 0 ms；后者是毫秒取整结果，不表示整个传输没有成本。

**再看 callback 的两个方向。** 图的上半部分以客户端 CallbackDemo.request 开始为 0 ms；下半部分单独放大客户端收到回调后的线程交接，并重新以 onResult 开始为 0 ms。

![业务请求排队后反向通知客户端，再由 Handler 切到主线程](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_30.png)

| 实测区间 | PID / TID | 持续时间与含义 |
| --- | --- | --- |
| CallbackDemo.request | 2527 / 2577 | 约 6.65 ms，客户端完成注册与排队请求 |
| CallbackDemo.compute | 2550 / 2578 | 约 122.94 ms，服务端工作线程计算并通知，包含主动休眠 |
| CallbackDemo.onResult | 2527 / 2538 | 约 0.093 ms，客户端 Binder 线程接收业务 callback |
| CallbackDemo.mainResult | 2527 / 2527 | 约 0.544 ms，Handler 投递后在客户端主线程更新结果 |

本轮客户端 onResult 开始时，服务端 compute 区间尚未结束；这个区间包含通知和收尾，并不只是加法计算。这说明发送 oneway 通知以后，两端可以并发推进。

这轮收到的数值为 15。客户端 callback 与主线程处理相邻，但 TID 不同；结合 MainActivity 中明确的 Handler.post，才能把时间线对应到线程交接。单凭两个时间点接近，不能推断任意两段代码具有因果关系。

本轮 Binder 事件还记录了两个不同的目标节点：

| 调用方向 | 事务与目标 | 本轮 destination node |
| --- | --- | --- |
| 客户端注册 callback | registerCallback 的目标是服务端业务实体，事务 ID 61765 | 59455 |
| 服务端通知客户端 | onResult 的目标是客户端 callback，事务 ID 65250 | 61766 |

这为 2.9 的“两份独立实体”提供了运行对照。destination node 是本轮 Kernel 跟踪中的节点标识，不是 handle 或用户空间地址，也不能在下一轮直接复用。反向事务发送与接收事件都记录事务 ID 65250，可结合它与线程映射关联两端。

本轮还完成了：注销后再计算不新增结果通知、重新注册恢复通知、关闭基础版服务端后收到 binderDied；点击“结束绑定并退出”后客户端与服务端完成退出/解绑，日志中未出现 ServiceConnectionLeaked。另一次同进程对照中，客户端与服务端业务日志的 PID、TID 相同，oneway 方法耗时 1201 ms，验证了直接 Java 调用仍等待方法结束。组件连接通知与业务 callback 的节点仍需各自识别；上述表只选择业务调用和业务回调，不表示设备中只有两个 Binder 节点。

### 用自己的 Trace 查询同样的区间

可在 Perfetto UI 的 SQL 查询面板运行 提取业务区间.sql，按 name 找到示例区间，再按 PID/TID 定位线程。需要核对引用方向时，运行 提取Binder目标.sql，对照目标节点和事务 ID。

本工程还带有 trace_processor_shell。若原文件没有执行位，先复制到本轮记录目录，再执行查询；下列 -q 参数接收 SQL 文件：

```
cp "$chapter2_top/prebuilts/tools/linux-x86_64/perfetto/trace_processor_shell" \
  "$chapter2_run/trace_processor_shell"
chmod u+x "$chapter2_run/trace_processor_shell"
"$chapter2_run/trace_processor_shell" \
  "$chapter2_run/chapter2.perfetto-trace" \
  -q "$chapter2_notes/示例/追踪配置/提取业务区间.sql" \
  > "$chapter2_run/trace-sections.csv"
```

2026-10-16 实验使用的解析器版本为 Perfetto v54.0。不同版本对事件名称与参数展示可能有差异；先查看自己的表和字段，不把本文的 slice ID、事务 ID 或节点编号写进通用判断逻辑。

### 实验五 分开验证缓冲区归还与 Binder 引用释放

前面的加法与 callback 已证明“能通信”。还剩一个问题：**一次调用结束后，到底释放了什么？** 2.11 的源码给出了两条不同路径，现在分别取运行证据，避免只凭一条 recycle() 日志宣称内存全部回收。

这三组补充实验使用独立的 Chapter2LifecycleDemo 源码包，完整输入保留在同文附录二与附录三，不修改前面的基础版与 callback 版。完整文件也在展开的源码目录。它有三个进程：

| 进程 | 职责 | 为什么需要它 |
| --- | --- | --- |
| 主控客户端 MainActivity | 工作线程发起调用，并持续绑定服务 | callback 客户端死亡后仍有人维持服务，才能观察服务端清理 |
| 服务端 ProbeService，:server | echo、独立 token、callback 列表与耗时方法 | 把数据、对象和失败场景分开控制 |
| callback 客户端 CallbackActivity，:callback | 创建并注册自己的 callback Stub | 可以单独终止它，模拟未主动注销的订阅者死亡 |

**先构建、安装，再采集。** 以下在 Host 的 AOSP 根目录运行，沿用 2.2 的 chapter2_top、chapter2_adb 和实际选定的 chapter2_serial。设备需为专用的 userdebug 实验实例，允许 adb root，并具有 Binder 调试快照与 ftrace 事件。脚本会清空 logcat、配置全局 ftrace、单独终止本示例的两个子进程，因此使用独立实例；它不会修改 AOSP 核心源码。

```
chapter2_notes="$chapter2_top/Android源码学习笔记/章节学习/第二章-Binder与AIDL"
chapter2_lifecycle=$(mktemp -d "$HOME/aosp-binder-lifecycle.XXXXXX")
python3 "$chapter2_notes/示例/构建示例APK.py" \
  --aosp-top "$chapter2_top" \
  --module "$chapter2_notes/示例/Chapter2LifecycleDemo" \
  --name Chapter2LifecycleDemo --out "$chapter2_lifecycle/build"
"$chapter2_adb" -s "$chapter2_serial" root
"$chapter2_adb" -s "$chapter2_serial" wait-for-device
"$chapter2_adb" -s "$chapter2_serial" install -r \
  "$chapter2_lifecycle/build/Chapter2LifecycleDemo.apk"
"$chapter2_adb" -s "$chapter2_serial" shell am force-stop com.example.binderclosure
"$chapter2_adb" -s "$chapter2_serial" shell am start -W \
  -n com.example.binderclosure/.MainActivity --es op ping
```

预期启动成功，日志出现 client connected 与 ping serverPid=。如果还没有连接，先核对 Service 创建与 Manifest，不继续按不存在的 PID 采集。然后执行采集脚本与分析脚本：

```
python3 "$chapter2_notes/示例/执行生命周期实验.py" \
  --aosp-top "$chapter2_top" --serial "$chapter2_serial" \
  --out "$chapter2_lifecycle/run"
python3 "$chapter2_notes/示例/分析生命周期证据.py" \
  --run "$chapter2_lifecycle/run"
```

采集脚本按顺序完成实验五、六、七，保存实际命令、退出码、日志、快照和原始 ftrace；分析脚本检查请求与回复的分配/释放配对、特定引用消失和异常恢复。成功时输出 analysis.json、echo-buffers.csv 和 trace-selected.txt。metadata.json 中三个 phase 均为 true 是采集阶段的检查结果，仍需结合分析与原始证据判断。若等待 GC 超时，只能记为本轮未观察到释放；System.gc() 是请求，不能将固定等待几秒当作保证。事件缺失时先核对 Kernel 配置和调试接口，不能把“没采到”当作“没发生”。

**先只传数据，看两个接收缓冲区。** 客户端发送 256 KiB 的 byte[]，服务端返回 clone；数组数据为 262144 字节，序列化后的请求和回复还包含各自的协议内容，所以 Driver 的 data_size 不等于数组长度。这是固定尺寸的观察实验，不是容量上限测试。

下面是 2026-10-20 在独立 SDK Emulator 上的实测，当前 Binder impl=c。主控 PID 4795、工作线程 TID 4831；服务端 PID 4812、接收线程 TID 4825：

| 方向 | transaction ID | 接收方 | Driver data_size | 分配 → 释放（启动后秒） |
| --- | --- | --- | --- | --- |
| echo 请求 | 186369 | 服务端 | 262244 字节 | 825.239519 → 825.243830 |
| echo 回复 | 186393 | 主控客户端 | 262152 字节 | 825.243982 → 825.245172 |

**同一个 transaction ID 的 alloc 与 buffer_release 配对，才是这块接收缓冲区已经归还的直接证据。** 本轮两个释放事件前，同一接收线程也提交了 BC_FREE_BUFFER，对应 2.11 的 Parcel → freeBuffer → Driver 路径。请求与回复各自分配、各自释放，不能拿请求的分配去配回复的释放。原始 Trace 的时间是启动后的单调时间，不能直接与 logcat 的墙上时间相减。

**再只观察一个独立 Binder 对象。** 服务端创建普通 Binder token 并保留 Java 字段，将它作为返回值交给客户端；客户端暂存代理。这里不用业务 Service 的 Binder，因为它还被绑定机制和其他对象持有，难以隔离实验条件。ProbeService.createToken 与 MainActivity 的 token/release 操作是教学示例，关键语句如下，两段分属不同进程：

```
// 服务端示例：创建实体并保留 Java 字段。
token = new Binder();
return token;
```

```
// 客户端示例：移除自己的代理字段，然后请求回收。
token = null;
System.gc();
System.runFinalization();
```

本轮客户端快照出现 ref 186474: desc 55 node 186473 s 1 w 1，服务端快照出现 node 186473。**handle 55 属于客户端，node 186473 是本轮 Kernel 节点编号，二者都不是服务端的内存地址。** 释放客户端字段并请求 GC 后，脚本最多观察 8 秒，本轮匹配的客户端 ref 和服务端 owner 快照中的 node 均已消失；这时还没有调用 dropServerToken()。

为什么服务端 Java 字段还在，Kernel 节点就能消失？2.10 中的 Java Binder、JavaBBinderHolder、Native 桥接实体与 Kernel 节点具有不同的引用关系。**保留 Java Binder 对象不代表永远持有一份强 Native 实体，也不保证 Kernel 节点一直驻留。** 当对应 Native 实体及 Driver 引用满足释放条件，节点可以先离开 owner 树；Java 对象仍可能存活。若将来再次导出它，不能拿旧节点编号继续识别。这个现象验证的是选定对象在本轮快照中的状态，不证明所有对象、在途工作或每个分配字节都已回收。

本轮客户端回收阶段还记录了 BC_RELEASE 与 BC_DECREFS。这些 binder_command 事件没有 handle 字段，所以它们只支持“这一阶段发生过引用协议处理”；**特定 token 已释放的判断依靠 node/ref 快照，不能把相邻的一条命令擅自归到 handle 55。** 对照证据见内存日志、汇总分析与配对事件。

### 实验六 callback 客户端突然死亡 服务端怎样清理订阅

2.9 的主动注销是业务代码主动配合。现在反过来：**客户端来不及注销就退出，服务端能否继续运行？** 主控客户端持续绑定服务端，独立 callback 客户端注册一次并收到 15，然后脚本只向 callback 进程的实际 PID 发送 SIGKILL。不能用整个包的 force-stop 代替这一步，否则同包的服务端也会退出，无法验证服务端存活时的订阅清理。

下面是机制时序图，重点是死亡通知与列表变化，省略组件绑定细节。直接画在客户端与服务端之间的业务箭头也经过 Driver；图中只展开死亡通知的 Driver 交接：

![实验六 callback 客户端突然死亡 服务端怎样清理订阅的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_31.png)

本轮 callback 客户端 PID 4941，服务端对它的引用为 ref 187468 / handle 26 / node 187467。终止 callback 进程后，服务端 PID 4812 和主控 PID 4795 均保持存活。关键实测日志按阶段摘录，完整 PID/TID 见原记录：

```
server register ok=true count=1
callback-client onResult=15
server callbackDied remaining=0
client callbackCount=0
server broadcast count=0
server broadcast finished count=0
client notify returned
```

这组结果需要一起看：**收到死亡通知、订阅已经移除、后续通知仍能正常结束**，才构成服务端处理异常订阅者的闭环。客户端日志没有 onDestroy，SIGKILL 路径也不会执行主动注销；因此不能把本次清理解释为客户端善后。

为什么 onCallbackDied 里已经看到 0？RemoteCallbackList.java 的内部 Callback 实现了 DeathRecipient，下面是 binderDied() 的完整方法，固定提交为 frameworks/base 94b4c163b7dfe5ce3607f7bb8456f9573f7de57d：公开源码。

```
public void binderDied() {
    synchronized (mInterfaces) {
        mInterfaces.remove(mBinder);
        maybeUnsubscribeFromFrozenCallback();
    }
    onCallbackDied(mInterface, mCookie);
}
```

**先从 mInterfaces 删除，再调用 onCallbackDied。** 它清理的是服务端登记的 callback 代理记录，不会替服务端回滚业务，也不会让死亡客户端恢复。注册检查、通知时捕获 RemoteException、业务任务取消等仍各有职责；本例只验证一条订阅及随后的空列表广播，不宣称覆盖“广播恰好进行到一半时死亡”的所有竞态。

### 实验七 同步调用尚未返回 服务端突然死亡会怎样

前面的“服务端退出后收到 binderDied”还不能证明等待中的调用会结束。这次让主控工作线程调用 slowCall(8000)，**等日志确认服务端已经进入 slow begin，再终止服务端 PID**。客户端工作线程要么拿到业务响应，要么收到失败；死亡回调自身不是那次方法调用的返回值。

下面是机制示意图，死亡通知、组件断连与工作线程抛异常之间不承诺固定先后：

![实验七 同步调用尚未返回 服务端突然死亡会怎样的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_32.png)

本轮仍由工作线程 TID 4831 发起事务 188923，服务端 TID 4825 记录 slow begin 后被终止。ftrace 在同一客户端 TID 记录 BR_DEAD_REPLY；Java 调用抛出 android.os.DeadObjectException，最终结束日志耗时 **26 ms**，没有等满设置的 8000 ms，也没有 slow returned normally。这个 26 ms 包含测试脚本很快注入终止的影响，是本次结果，不是 Binder 保证的故障发现延迟。

从哪里结束等待？IPCThreadState.cpp 的 waitForResponse() 中，BR_DEAD_REPLY 分支为以下连续摘录，固定提交见文末：

```
case BR_DEAD_REPLY:
    err = DEAD_OBJECT;
    goto finish;
```

**错误状态让原等待循环结束。** 随后沿 Native 返回值进入 android_util_Binder.cpp 的 signalExceptionForError()，在允许抛 RemoteException 的调用路径中转换为 Java 异常。其 DEAD_OBJECT 分支如下：

```
case DEAD_OBJECT:
    // DeadObjectException is a checked exception, only throw from certain methods.
    jniThrowException(env, canThrowRemoteException
            ? "android/os/DeadObjectException"
                    : "java/lang/RuntimeException", NULL);
    break;
```

这就把 **Driver 失败 → libbinder 错误状态 → JNI 异常 → Java catch/finally** 串起来了。它不依靠主线程先收到 onServiceDisconnected，也不依靠应用的 DeathRecipient 主动去唤醒那条工作线程。

恢复阶段，本例保留的 BIND_AUTO_CREATE 连接再次收到 onServiceConnected，新服务端 PID 为 **5085**。MainActivity 替换接口代理，同一个工作线程 TID 4831 的 ping 返回 5085，证明它已经退出旧等待，并能使用新引用继续工作。旧代理不会因为服务重建就自动变成新对象；本例更新的是 remote 字段。绑定恢复还受系统和组件状态影响，不能推断任何异常退出都必然在一秒后重启。

**失败不等于业务一定没执行。** 其他接口可能在回复前已经提交部分结果；重连后是否重试要由业务的幂等性、请求编号或状态查询决定。本实验只在显式 sleep 阶段注入死亡，验证通信失败与重连，不自动重放原调用。完整日志、命令与采集边界见三组实验记录。实验结束可卸载 com.example.binderclosure；采集脚本在退出时停止本轮 ftrace 并关闭事件，独立 Emulator 由启动者关闭。

### 按现象定位失败并记录自己的结果

| 现象 | 第一检查项 | 不能直接得出的结论 |
| --- | --- | --- |
| bindService 返回 false | Manifest、组件名、安装状态与绑定错误 | Driver 已经故障 |
| 客户端与服务端 PID 相同 | process 属性与是否安装了新 APK | 已完成真实跨进程实验 |
| oneway 也等了约一段业务耗时 | asInterface 是否返回本地对象 | oneway 标记无效 |
| 一直没有连接回调 | 生命周期、服务创建、Framework 错误日志 | 客户端一定已拿到 Binder |
| 客户端卡住 | 是否主线程调用、服务端状态、线程池与锁 | 所有延迟都发生在 Driver |
| 出现 DeadObjectException | 服务端是否退出、旧引用是否失效 | 应原样无限重试 |
| 大参数调用失败 | 单次与并发占用、对象与接收缓冲区 | 每个接口都拥有独占固定容量 |
| Driver 目录只有预编译文件 | Kernel 来源、提交与构建信息 | 已经有完整底层实现可读 |

实验结束后可通过 adb -s serial uninstall com.example.binderdemo 卸载本例，它会删除该应用及其数据；源码可保留供后续练习。记录实际成功与失败，不把本文预期输出替代自己的证据。

## 2.13 ServiceManager 如何把名称变成 Binder 引用

前面的示例解释了引用、调用、回调与释放。接下来把这套机制用于服务发现、权限、容量、Driver 对照与构建集成。2.13～2.17 提供概念、源码与后续实验方案；其中独立服务注册、跨 UID、容量压力、Rust 切换和 Soong 成功构建仍需逐项验证，不能沿用 2.12 的通过结果。

### 先区分发现服务与调用服务

应用的 bindService 找的是 Android Service 组件，由系统安排创建与连接；ServiceManager 则维护系统 Binder 服务的名称与对象关系。二者都能交付 Binder，但入口、权限和生命周期契约不同。

以系统中的一个已注册服务为例：服务端把自己的 Binder 登记到 ServiceManager；客户端提交名字，得到指向该实体的引用；**之后每次业务事务直接以业务 handle 为目标，不再按名称经过 ServiceManager 转发。** ServiceManager 不是所有业务数据的中转站。

下面是经典服务登记/查询路径的机制示意，省略本版本支持的 accessor 等扩展：

![先区分发现服务与调用服务的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_33.png)

### Java 查询先看缓存 再访问远端管理器

ServiceManager.java 的 checkService() 中，try 内的连续摘录如下：固定提交源码。

```
IBinder service = sCache.get(name);
if (service != null) {
    return service;
} else {
    return Binder.allowBlocking(
            getIServiceManager().checkService2(name).getServiceWithMetadata().service);
}
```

**缓存命中与远端查询是两个分支。** sCache 不是所有应用随时共享的一份全局 Java Map；它在当前进程中。未命中时，接口调用本身又是一笔 Binder 事务。外层还捕获 RemoteException 并返回 null，不能只看到方法返回 null 就断定“系统没有这个服务”。

这也是 checkService 与 waitForService 要分开理解的原因：前者不等待服务将来注册，后者是等待型接口。checkService 的“不等待”不等于内部绝不会因一次同步 IPC 与调度而耗时。普通公共 SDK 应用也不能直接把隐藏的 ServiceManager API 当成受支持的应用开发入口。

### Native 注册先检查身份 再建立名称记录

ServiceManager.cpp 的 addService() 先取得调用上下文，接着有这一段：固定提交源码。

```
if (multiuser_get_app_id(ctx.uid) >= AID_APP) {
    return Status::fromExceptionCode(Status::EX_SECURITY, "App UIDs cannot add services.");
}
```

**应用 UID 会在这一分支被拒绝。** 因而把前文 APK 的包名改掉、调用 addService，并不是有效的独立注册教程。后面 canAddService() 还要检查服务名对应的 SELinux add 权限；查找也有 canFindService 等判断。root shell、测试密钥、system UID 和合适的 SELinux 域分别解决不同条件，不能互相替代。

通过名称、对象和声明等检查后，addService() 中保存记录的连续摘录为：

```
mNameToService[name] = Service{
        .binder = binder,
        .allowIsolated = allowIsolated,
        .dumpPriority = dumpPriority,
        .hasClients = prevClients, // see b/279898063, matters if existing callbacks
        .guaranteeClient = false,
        .ctx = ctx,
};
```

**记录保存的是 Binder 与调用上下文，不是把服务端 Java 对象拷贝进管理器。** 同函数还会为远端 Binder 注册死亡通知。后续阅读 binderDied()，对照服务登记项、通知订阅及重注册处理，不能将“服务死亡”简单等同为“客户端手里的旧代理已经更新”。

### 先做只读观察 再做自定义注册

在 Host 设置实际 serial，以下操作仅查询现有系统服务，不调用任意 transaction code：

```
chapter2_top="$HOME/aosp"
chapter2_adb="$chapter2_top/out/host/linux-x86/bin/adb"
"$chapter2_adb" devices -l
read -r -p '输入实验设备 serial：' chapter2_serial
"$chapter2_adb" -s "$chapter2_serial" shell service list
"$chapter2_adb" -s "$chapter2_serial" shell service check activity
"$chapter2_adb" -s "$chapter2_serial" shell dumpsys -l
```

预期 service list 显示名称及接口描述符，check activity 能找到相应 Binder。若未找到，先查产品服务是否存在、服务名和查询权限。dumpsys -l 是可 dump 服务视角，不能直接当作每个应用绑定 Service 的清单。查询结果也不证明调用者拥有该服务每个业务方法的权限。

自定义注册的后续实验选择**专用 Native 系统服务**：定义最小 ping AIDL；用对应后端生成 Stub/Proxy；配置模块、init 启动与专用 SELinux 域；为新名字登记 service_contexts，并给生产者 add、消费者 find 和必要的 Binder 调用权限。注册端记录 addService 的实际 Status；查询端分别记录未启动、启动成功、服务退出后的结果，然后用新引用再次 ping。测试只操作新服务，不终止 activity 等系统核心服务。

验收时至少保存“名称、接口描述符、宿主 PID、客户端目标 node、注册结果、查询结果、死亡后行为”。涉及 lazy service 或 accessor 时另列变体，不用经典图替代当前配置的实际链路。本节的注册实验尚未执行，系统策略的具体新增文件要随选定产品确定。

## 2.14 拿到 Binder 为什么仍需权限检查

### 组件权限与方法权限解决不同边界

前文三个进程属于同一包、同一 UID；这能验证通信与生命周期，不能证明跨 UID 安全。换成两个 APK 后，至少有三层需要分开看：

| 边界 | 常见检查 | 它能说明什么 |
| --- | --- | --- |
| 能否绑定组件 | exported、组件 permission、Framework 的访问检查 | 能否从这个入口取得引用 |
| 能否跨域传递或调用 | SELinux Binder、service_manager 等策略 | 当前安全域是否允许相应交互 |
| 能否执行方法 | 服务端的权限、UID、用户与业务状态检查 | 当前调用者是否有权完成具体操作 |

**接口描述符校验只检查协议入口，不代表业务授权。** 即使某个 Binder 通过另一条获准通道传给了调用者，服务端仍应按契约保护敏感方法，不能只依赖最初的 bindService 入口。

### 在接收线程读取身份 再切到工作线程

Binder 调用身份属于正在接收事务的线程上下文。服务端通过 Binder.getCallingUid() 取得 Driver 提供的调用者身份；客户端在 Parcel 中自报的 uid 字段只是参数，不能当成授权依据。

![在接收线程读取身份 再切到工作线程的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_34.png)

先读真实框架入口：ContextImpl.java 的 enforceCallingPermission() 方法如下，注解省略：固定提交源码。

```
public void enforceCallingPermission(String permission, String message) {
    enforce(permission,
            checkCallingPermission(permission),
            false,
            Binder.getCallingUid(),
            message);
}
```

**检查对象是当前调用者，不是参数里声明的用户。** 接下来是教学片段，演示跨进程业务入口怎样先检查、再派发；不是从 AOSP 某个系统服务逐字摘取：

```
@Override public void request(int requestId) {
    final int callerUid = Binder.getCallingUid();
    enforceCallingPermission("com.example.permission.USE_PROBE", "USE_PROBE required");
    worker.execute(() -> handleAuthorizedRequest(requestId, callerUid));
}
```

在 worker 中重新调用 getCallingUid，通常得到当前服务自身的身份，不能复原之前那笔远程事务。应传入已经校验过、为业务所必需的上下文，并继续处理用户切换、撤销或资源所有权等契约。这个片段限定为远程入口；enforceCallingPermission 对同进程直接调用有不同语义，需要同时支持本地调用时应明确设计，而不是换一个 API 猜测。

### clearCallingIdentity 不会给远程调用者增加权限

有些服务校验完调用者后，需要以服务自身身份执行内部操作。下面是教学结构，必须先完成外部授权，并在 finally 中恢复；runInternalOperation() 是示意方法：

```
final long identity = Binder.clearCallingIdentity();
try {
    runInternalOperation();
} finally {
    Binder.restoreCallingIdentity(identity);
}
```

**它清除的是当前线程的入站调用身份，不是授权 API。** 若在校验前清除，后续逻辑可能错误地以服务自身身份通过检查；若切到另一个线程才调用，它也不会清除原线程的那份上下文。源码入口见 Binder.java 的 getCallingUid、clearCallingIdentity 与 restoreCallingIdentity 声明，Native 实现在前文 JNI/libbinder 基线上继续追踪。

### 用两个包和两套签名设计实验

后续建立独立的 provider、consumer 模块，两者不要使用 sharedUserId。provider 声明 signature 级 com.example.permission.USE_PROBE，将 ProbeService 的 exported 设为 true，并在 service permission 和业务入口按上面的边界保护。consumer 通过显式组件绑定并请求该权限；先用不同签名构建，再用相同实验签名重建 consumer。签名不一致的 APK 不能直接覆盖安装，切换前卸载**实验 consumer 包**，不要误删系统包。

Manifest 的教学片段如下，省略 application 等外层，permission 与 service 均属于 provider：

```
<permission android:name="com.example.permission.USE_PROBE"
    android:protectionLevel="signature" />
<!-- 下列 service 放在 application 内 -->
<service android:name=".ProbeService" android:exported="true"
    android:process=":server" android:permission="com.example.permission.USE_PROBE" />
```

第一次预期在绑定入口拒绝，不应出现业务进入日志；第二次预期绑定与调用成功，服务端记录 consumer 的真实 UID。用 adb shell pm list packages -U 核对两包 UID，用日志关联 PID/TID。若要单独检验**方法权限**，在另一个实验变体中开放非敏感的取引用入口，保留敏感方法校验，再比较结果；不要把“根本没有拿到 Binder”误记为“方法内部已经拒绝”。两种变体分别记录，不在同一结果中混写。

## 2.15 大 Parcel、并发与 oneway 为什么会积压

### 先区分推荐尺寸与真实分配条件

IBinder.java 中的常量为以下摘录：固定提交源码。

```
public static final int MAX_IPC_SIZE = 64 * 1024;
```

它上方注释明确这是推荐值，而非真实事务缓冲区硬上限；getSuggestedMaxIpcSizeBytes() 返回该值。**“建议小于某尺寸”和“每次调用拥有某个固定容量”是两回事。** 前文 256 KiB echo 已成功，也只代表那次条件允许，不代表长期或并发下都安全。

发送请求会占目标进程的接收空间，响应又占客户端空间；序列化额外字段、在途事务、异步队列与释放时机共同影响剩余容量。失败还可能发生在序列化、Driver 分配、回复等不同阶段。不能只凭 TransactionTooLargeException 或一次 FAILED_TRANSACTION 就推导所有版本的统一阈值。

### 并发数要在真正发起调用的位置改变

2.7 的线程管理解释了创建、扩容、队列选择和正常常驻行为；本节在此基础上观察容量与负载。前文诊断版使用 newSingleThreadExecutor()，连续点击两次仍会先在客户端 Java 队列串行。要研究 Binder 并发，先把实验副本改成两个工作线程，让请求携带不同 requestId，再观察服务端实际 TID 和重叠区间。

![并发数要在真正发起调用的位置改变的完整过程与对象关系](Android源码通关录02：Binder_与_AIDL——从_AIDL_到内核的完整调用链_img_35.png)

图中分发后的两条箭头用于区分生命周期，不规定业务工作与归还缓冲区的全局先后。业务若另行投递，原事务结束时，应用队列可能仍未处理它；不能把缓冲区已归还当作业务已完成。

**线程池、节点异步队列、业务锁和应用 Executor 是不同的排队位置。** 同一节点的远程 oneway 调用存在异步串行处理规则；它不保证永远由同一个 TID 执行，也不能推广为所有 Binder 对象全局串行。oneway 返回说明提交路径结束，不说明队列已经排空，持续生产仍可能受到空间、冻结状态、调度或限流等影响。

源码按前文固定 C Driver 的 binder_transaction()、binder_proc_transaction()、binder_thread_read() 定位缓冲区分配、目标队列和 async 分支；Native 对照 IPCThreadState::transact() 的 TF_ONE_WAY 分支。先按条件选择一条路径，再读入队与归还，不能将同步、异步队列合并成一条逐函数链。

### 每次只改变一个变量

使用 Chapter2LifecycleDemo 的**独立实验副本和新包名**，保留前文已验证源码。为 echo 的 payloadBytes 加入显式参数并在客户端、服务端同时设置上界；建议按 32、64、128、256、512 KiB 逐级测试，若需更大再单独加到最多 2 MiB，不持续循环到设备失去响应。下面是尺寸控制的教学片段，尚未并入前文 APK：

```
int payloadBytes = intent.getIntExtra("payloadBytes", 32 * 1024);
if (payloadBytes < 0 || payloadBytes > 2 * 1024 * 1024) {
    throw new IllegalArgumentException("payloadBytes outside experiment range");
}
byte[] data = new byte[payloadBytes];
```

先做单线程、逐笔等待完成的尺寸对照；再固定一个已成功的小尺寸，将客户端并发从 1 改为 2；最后使用单向方法测试有限批次，例如 20 次，每次都带 requestId，服务端明确记录开始和结束。每轮等待业务完成再读取队列现象，遇到失败就停止该轮并保存日志，不自动重试放大流量。

每轮记录 payloadBytes、Parcel data_size、发起/接收 PID 与 TID、开始/结束、异常类型、buffer alloc/release 和业务排队位置。以分配事件关联接收空间，不用发送端数组内存大小代替 Driver 占用。恢复步骤是停止新请求、待已排队业务结束，必要时只重启实验应用，并用一次小尺寸 ping/echo 验证。大量数据的工程方案通常应考虑文件描述符、共享内存或分块协议，Binder 负责控制；选择方案时还要设计所有权、同步和清理契约。
