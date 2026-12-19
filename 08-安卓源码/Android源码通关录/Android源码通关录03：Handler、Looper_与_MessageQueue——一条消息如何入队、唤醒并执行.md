原文地址：http://mp.weixin.qq.com/s?__biz=MzU0NTkxOTM2MQ==&mid=2247484892&idx=1&sn=47a652d668396d0480ae09233efa6cb7&chksm=fb64dd32cc135424f3baa5643238d172964bf33492f962c8dcc2df886c4a2225541c2d69008b

# Android源码通关录03：Handler、Looper 与 MessageQueue——一条消息如何入队、唤醒并执行

公众号：Android镇魔司 | 作者：温杰 | 发布时间：2026-11-09 14:01

![封面图](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_17.jpg)

第二章里，Binder callback 在客户端的 Binder 接收线程到达，更新界面前还需要 mainHandler.post(...)。这一行代码为什么能把工作交给主线程？主线程没有消息时在做什么，一条新消息又怎样把它叫醒？

post 提交一份待执行的工作。发送线程把它放进目标线程的队列，目标线程再决定何时取出、怎样分派。理解这个过程，要分清“消息里要做什么”和“怎样让等待者重新检查队列”：前者保存在 Java 对象中，后者接到 Kernel 的事件等待与调度。

![发送者把待办交到共同的消息队列，接收者处理自己手中的工作](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_01.png)

## 3.1 Handler 选择线程，Looper 驱动消息

### Handler 选择目的地 Looper 驱动执行

**Handler 关联一个 Looper，Looper 属于一个线程；调用 post 的线程负责提交，最终回调由那个 Looper 所在线程执行。** Handler 自身不会因为收到消息就创建线程。

```
Handler mainHandler = new Handler(Looper.getMainLooper());
mainHandler.post(() -> updateUi());
```

这是教学片段，updateUi() 代表界面操作。即使这两行在工作线程中执行，只要明确传入主线程的 Looper，任务的目标仍是主线程。同一 Looper 可以关联多个 Handler，它们共用同一个 MessageQueue，并由同一线程串行分派。

| 对象 | 它是什么 | 本章中的用途 |
| --- | --- | --- |
| Message | 一次待分派工作及其元数据 | what、obj、target、callback、when |
| Handler | 关联 Looper 的提交与分派入口 | post Runnable 或发送 Message |
| MessageQueue | 管理待处理工作，决定哪条消息现在可以执行 | 比较时间、屏障和退出状态 |
| Java Looper | 在线程里反复取消息并分派 | next → dispatchMessage → 下一轮 |
| NativeMessageQueue | JNI 创建的 Native 桥接对象 | Java mPtr 指向它，连接 Native Looper |
| Native Looper | 管理 epoll、唤醒 fd 和 Native 事件回调 | 等待就绪事件与超时 |
| epoll / eventfd | Kernel 提供的事件等待与通知机制 | epoll 等待；eventfd 承载唤醒通知 |

### 消息路径与唤醒路径各有职责

下面是同一进程内的架构示意。图中分别标出发送线程、目标 Looper 线程与 Kernel 等待机制；跨线程共享的是进程中的 Java 对象，内核中的 eventfd 不保存 Runnable 内容。

![应用进程内的Java消息、JNI与Native对象，以及Linux内核等待唤醒的分层架构](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_02.png)

**消息路径负责“做什么”，唤醒路径负责“现在重新检查”。** 发送线程把工作放进 Java MessageQueue；需要唤醒时写 eventfd，让目标线程的等待结束。目标线程返回 Java，再从队列挑选可执行的 Message。没有把 Java 代码复制到内核执行的过程。

图中的入队与取消息操作可能并发发生，可见性和先后关系由锁或原子操作协调。架构图不表示每次入队都会产生 nativeWake，也不表示接收线程一定已经睡着。

架构图按职责分层，同一进程的共享队列与 Native 对象可以被不同线程调用；下面的总时序再区分每次调用由谁执行，以及结果如何返回。JNI（Java Native Interface）是 Java 与 Native 代码之间的调用接口，本身不创建目标线程。

### 一条消息从准备、交付到执行与收尾

图中的 future 是先提交但较晚到期的任务，earlier 是稍后提交、却更早到期的任务；它们只是 Demo 的任务名。总时序图从 normal 的线程准备开始，依次展示 future 与 earlier 的提交、等待唤醒、后续独立计算任务向主线程回传结果，以及退出收尾。main 与 worker 各有自己的队列；队列是共享对象，不是新线程。图中的 earlier 回调只完成自己的日志工作，结果回传属于后续另一次投递，具体代码与日志在后文逐段对应。

![同一个Demo贯穿线程准备、消息提交、等待唤醒、业务回传和退出的完整核心时序](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_03.png)

Java → JNI → Native 是同一线程中的代码层次变化；eventfd 通知和调度器使等待线程获得执行机会。**被唤醒不等于立刻占用 CPU，更不等于绕过正在执行的回调。**

## 3.2 准备 Demo 环境并确认队列实现

本章用户空间沿用前两章的 android17-release 源码基线。该版本有多套 MessageQueue 实现，下文分别解释链表和并发队列，固定提交列在 3.13 的“固定源码基线”中。

### 沿用第一章的设备与工具

需要已启动的 Android 设备或 SDK Emulator，以及第一章准备的 AOSP Host 工具。无需重新编译系统镜像；本文示例是普通的可调试应用。

在 Host 的 Bash 终端定义源码、记录目录与设备。源码不在默认位置时先修改第一行，serial 从实际设备列表选择：

```
chapter3_top="$HOME/aosp"
chapter3_notes="$chapter3_top/Android源码学习笔记/章节学习/第三章-Handler与Looper"
chapter3_run=$(mktemp -d "$HOME/aosp-chapter3.XXXXXX")
chapter3_adb="$chapter3_top/out/host/linux-x86/bin/adb"
"$chapter3_adb" devices -l
read -r -p '输入本次设备 serial：' chapter3_serial
"$chapter3_adb" -s "$chapter3_serial" shell getprop sys.boot_completed
"$chapter3_adb" -s "$chapter3_serial" shell getprop ro.build.fingerprint
"$chapter3_adb" -s "$chapter3_serial" shell uname -a
```

预期 boot_completed 为 1，并能取得 fingerprint 与 Kernel 版本。设备未启动时回到第一章运行步骤，不要把设备连接问题当成 Handler 故障。

本章先用 Legacy 的有序队列理解一次消息往返。设备支持时，再结合进阶部分比较 DeliQueue；两者都遵守 Handler 选择目标 Looper、目标线程分派回调的基本约定。

**版本核对 为什么源码里有多套 MessageQueue**

### 同名 MessageQueue 可能来自不同实现

旧文章常从 core/java/android/os/MessageQueue.java 开始，但当前源码已把它拆到不同目录。它们声明的仍是 android.os.MessageQueue，构建时选择其中一套作为最终类，应用 API 并没有改成这些目录名。

| 源码位置 | 内部模型 | 阅读时要留意 |
| --- | --- | --- |
| core/java/android/os/LegacyMessageQueue/MessageQueue.java | 受锁保护的有序链表 | 适合理解传统模型；当前还有尾指针等优化 |
| core/java/android/os/CombinedMessageQueue/MessageQueue.java | Legacy 与并发队列分支 | 目录中的类不是同时执行两套 next |
| core/java/android/os/CombinedDeliMessageQueue/MessageQueue.java | Legacy 与 DeliQueue 分支 | DeliQueue 使用并发提交栈、堆和原子等待状态 |
| core/java/android/os/MessageStack.java、MessageHeap.java、WaitState.java | DeliQueue 的配套结构 | 分别管理并发提交、顺序选择和等待协调 |

在 AOSP 根目录核对构建选择：

```
cd "$chapter3_top"
rg -n 'messagequeue-gen|release_package_messagequeue_implementation' frameworks/base/core/java/Android.bp
rg -n 'string_value' build/release/flag_declarations/RELEASE_PACKAGE_MESSAGEQUEUE_IMPLEMENTATION.textproto
rg -n 'string_value' build/release/flag_values/trunk_staging/RELEASE_PACKAGE_MESSAGEQUEUE_IMPLEMENTATION.textproto
rg -n 'getUseConcurrent|setUseDeliQueue|Message next\(' \
  frameworks/base/core/java/android/os/CombinedDeliMessageQueue/MessageQueue.java
```

本基线的 messagequeue-gen 按 release 配置选择输入；trunk_staging 的值是 CombinedDeliMessageQueue/*.java。声明文件的默认值、构建规则的兜底值和具体 release 的覆盖值需要分别阅读，不能只取第一个搜到的值。本机已有的生成文件与 CombinedDeliMessageQueue 输入一致，具体构建选择仍须与自己使用的 release 配置、生成文件及运行进程分别核对。

**构建时选中 CombinedDeliMessageQueue，并不等于每个进程都运行 DeliQueue 分支。**setUseDeliQueue、兼容性变更及进程启动参数还会影响分支选择。本章使用公共 Looper.dump 观察示例进程。2026-10-19、2026-10-20 的历史实验中，默认应用显示 Legacy，另用兼容性开关验证了 DeliQueue；命令与恢复在 3.12 给出。

构建依据：MessageQueue 生成规则、release 配置。DeliQueue 的设计说明也随本基线提供：源码内 README。

## 3.3 运行一个可观察的 Handler 示例

### 先知道四种模式要观察什么

示例使用一个 APK、一个进程；主线程和 HandlerThread 的线程标识 TID 不同。每条日志都打印 uptime、进程标识 PID、TID、线程名与动作，方便区分消息的提交与执行。

| 模式 | 改变的条件 | 预期现象 |
| --- | --- | --- |
| normal | 先投递未来任务，再从主线程插入更早任务 | earlier 先执行，future 接近原定时间执行；另比较 Runnable、Callback、handleMessage |
| block | 目标线程先处理 1100 ms 的任务 | 后续消息即使已到期也要等待；主线程仍能打印自己的日志 |
| quit | 在当前任务暂停期间提交已到期与未来任务，再请求退出 | quit 丢弃待处理消息；quitSafely 处理可分派的已到期工作，丢弃未来工作 |
| fd | 在目标线程注册 pipe 的可读监听，再向 pipe 写一个字节 | Java fd listener 在注册队列所属线程收到事件 |

为了便于观察，block 模式用 SystemClock.sleep 模拟慢回调，它占住消息循环但不代表持续使用 CPU。quit 模式的 CountDownLatch 只是控制实验条件，使用超时避免无限等候。

### 构建与安装

完整工程在示例目录；没有配套目录时，可按 3.14 的“在本地保存跟做文件”建立相同目录，并保存同文给出的完整文件。本章沿用第二章的独立 Host 工具构建方式：javac 编译 Java，D8 生成 dex，aapt2 打包 manifest，再用测试证书签名。它生成 APK，不修改系统镜像。

```
python3 "$chapter3_notes/示例/构建示例APK.py" \
  --aosp-top "$chapter3_top" \
  --module "$chapter3_notes/示例/Chapter3HandlerDemo" \
  --name Chapter3HandlerDemo \
  --out "$chapter3_run/build"
"$chapter3_adb" -s "$chapter3_serial" install -r \
  "$chapter3_run/build/Chapter3HandlerDemo.apk"
```

前置材料包括已有的 AOSP Host 工具、公共 SDK android.jar、JDK 与测试签名材料；缺失时脚本会列出路径，先按第一章补齐。输出目录必须为空，每轮构建使用新的记录目录。预期最后输出 APK 路径，安装返回 Success；脚本把实际构建命令保存在 build-commands.json。

已具备可用 lunch 配置时，也可使用 Soong。仅选择一种构建路径即可：

```
cd "$chapter3_top"
chapter3_module="$chapter3_top/packages/apps/Chapter3HandlerDemo"
mkdir -p "$chapter3_module"
cp -r "$chapter3_notes/示例/Chapter3HandlerDemo/." "$chapter3_module/"
cp "$chapter3_module/Android.bp.example" "$chapter3_module/Android.bp"
source build/envsetup.sh
# 沿用第一章已选择的有效 lunch 配置，再执行：
m Chapter3HandlerDemo -j2
```

固定目录用于后续重复构建，不要每次创建一个仍声明同名模块的新目录。若曾按旧步骤复制到随机后缀目录，先确认并移走那些旧副本中的 Android.bp，使源码树只保留一个 Chapter3HandlerDemo 模块。

配套目录中的 Android.bp.example 是模板，源码包里已命名为 Android.bp。知识库采用模板名，避免它被 Soong 再扫描成一个同名模块。Soong 产物位置按本次构建输出确认，不能把上面独立脚本的成功当成 Soong 构建成功。

### 运行 normal 并分清日志中的两端

```
"$chapter3_adb" -s "$chapter3_serial" shell am force-stop com.example.handlerdemo
"$chapter3_adb" -s "$chapter3_serial" shell am start -W \
  -n com.example.handlerdemo/.MainActivity --es scenario normal
"$chapter3_adb" -s "$chapter3_serial" logcat -v threadtime -s 'HandlerDemo:I' '*:S'
```

观察约三秒后，在 Host 按 Ctrl+C 停止读取日志。预期主线程打印 POST、SENDER，chapter3-worker 打印 RUN、CALLBACK 或 HANDLE，最后 MAIN result=15 回到主线程。PID 相同而 TID 不同说明这次是进程内线程交接。每次切换模式先 force-stop 再启动，避免前一轮消息影响结果。

accepted=true 只表示成功提交；退出、取消等条件仍可能让任务不执行。两条线程可能并发打印日志：工作线程可能在发送线程打印 POST 之前就开始执行到期任务，不应把两条日志的输出顺序当作入队协议本身。

下面这一行来自 2026-10-19 的历史 normal 记录，保留了应用打印的完整字段；logcat 外层的日期、级别和标签省略：

```
uptime=249125 pid=3954 tid=3954 thread=main POST future due=250725 accepted=true
```

这行日志表示：**主线程成功提交了 future，最早到 uptime=250725 ms 才允许执行。它没有说 future 已经执行。**

| 字段 | 在这一行中怎么读 |
| --- | --- |
| uptime=249125 | 打日志时的开机运行时间，单位 ms；不累计深度睡眠 |
| pid=3954 | 这一轮所属的进程；不要把不同启动轮次混在一起 |
| tid=3954、thread=main | 当前打印者是主线程；判断 Linux 线程以 tid 为准 |
| POST future | postAt 提交动作已返回，任务名叫 future |
| due=250725 | 传给 postAtTime 的最早可执行时间；不是保证启动的时刻 |
| accepted=true | 队列接受了提交；取消、退出仍可能使它不执行 |

这些字段由 3.14 完整 MainActivity 中的 mark 方法记录。后文历史节选保留 uptime、tid 和事件，省去相同 pid、线程名与 logcat 外层前缀；不同实验分别标明日期和线程身份，不拼成一次运行。

### 让四种观察共用一个线程入口

四种模式都通过下面的 newWorker 建立工作 Handler。这是附录 MainActivity.java 中的完整方法，当前在创建方主线程执行；start 后的 run 才在新线程执行：

```
private Handler newWorker(String name) {
    HandlerThread thread = new HandlerThread(name);
    thread.start();
    Handler handler = new Handler(thread.getLooper());
    threads.add(thread);
    handlers.add(handler);
    return handler;
}
```

**worker 这个变量保存 Handler，HandlerThread 对象才代表新线程。** 线程的 Looper 引用来自 thread.getLooper()，它如何准备、发布给主线程，下一节沿源码解释。完整的 Android.bp、AndroidManifest.xml 和 MainActivity.java 保留在 3.14 的“完整工程文件”；先按 normal 的日志确认提交方与执行方，不必在此读完全部实验分支。

实验中的 UI 只是模式入口，主要证据是日志与 Trace。退出按钮调用 finish，由 onDestroy 关闭新投递入口、移除待处理回调、安排 fd 监听清理，并请求工作线程 quitSafely；force-stop 是重置实验的另一种手段，不会按正常 Activity 生命周期走完 onDestroy。

## 3.4 Looper 怎样绑定线程并创建 Native 对象

### HandlerThread 在自己的 run 中准备 Looper

normal 历史日志中，同一 PID=3954 内，START 由主线程 TID=3954 打印，RUNNABLE 由 worker TID=3970 打印：

```
uptime=249121 tid=3954 START normal
uptime=249127 tid=3970 QUEUE   (MessageQueue is using Legacy implementation)
uptime=249127 tid=3970 RUNNABLE
```

QUEUE 行来自 demo 调用的 Looper.dump，确认这轮实际使用 Legacy。它记录的是当时的队列快照，不能证明线程随后一直在运行或已经睡眠。

先回看 3.3 中 normal 与 newWorker 的变量关系。下面两段分别摘自这两个方法，每段都是连续代码，完整 MainActivity 在 3.14：

```
Handler worker = newWorker("chapter3-worker");
Looper looper = worker.getLooper();
```

```
HandlerThread thread = new HandlerThread(name);
thread.start();
Handler handler = new Handler(thread.getLooper());
```

worker 是返回的 Handler，thread 才是 HandlerThread 对象；后面传给 Handler 构造函数的是 thread 所关联的 Looper。

调用 thread.start() 之后，run 在新线程执行。创建 HandlerThread 对象的线程和运行 Looper 的线程要区分；示例在主线程创建它，真正的循环在 chapter3-worker 内运行。

来源：HandlerThread.java · public void run()。以下为该函数内的连续原文摘录。

```
Looper.prepare();
synchronized (this) {
    mLooper = Looper.myLooper();
    notifyAll();
}
Process.setThreadPriority(mPriority);
onLooperPrepared();
Looper.loop();
```

**prepare 在新线程建立 Looper；loop 也在这个新线程中进入循环。** getLooper 的实现会在已启动但尚未发布 Looper 时等待，因此示例先 start，再取得 Looper。传入明确 Looper 的 Handler 构造过程只是保存引用：

来源：Handler.java · public Handler(@NonNull Looper looper, @Nullable Callback callback, boolean async,。以下为该函数内的连续原文摘录。

```
mLooper = looper;
mQueue = looper.mQueue;
mCallback = callback;
mAsynchronous = async;
mIsShared = shared;
```

**执行目的地由 mLooper 决定，不由 Handler 构造位置决定。** 多个 Handler 可以把 mQueue 指向同一队列，消息的 target 再区分由哪个 Handler 分派。

### ThreadLocal 让当前线程找到自己的 Looper

前面 HandlerThread.run 中的 Looper.prepare() 和 Looper.myLooper() 没有传入线程参数。它们怎么知道正在操作哪条线程？关键就在 **ThreadLocal：让同一个 ThreadLocal 对象，在不同线程上关联各自的值。**

可以把“线程局部”理解为每个值班员自己的一本登记簿。同一个栏目名写在不同人的登记簿上，查到的内容可以不同；这个比喻对应的是每条线程自己的 map，以及作为键的 ThreadLocal 对象。保存进去的仍是 Java 引用，不会自动复制对象。

Looper 用的是同一个静态 ThreadLocal：

**frameworks/base/core/java/android/os/Looper.java · sThreadLocal 字段，连续源码节选。**

```
static final ThreadLocal<Looper> sThreadLocal = new ThreadLocal<Looper>();
```

**static 说明这只 ThreadLocal 对象共享，并不说明所有线程只有一个 Looper 值。** 访问哪个值，还要看当前调用线程。下面的表先演示普通 ThreadLocal 的 set/get，指定顺序只是教学说明，没有新增设备日志：

```
ThreadLocal<String> label = new ThreadLocal<>();
```

| 执行位置 | 对同一只 label 的操作 | 这个线程看到什么 |
| --- | --- | --- |
| main | label.set("main") | 给 main 关联字符串 "main" |
| worker | label.get() | 默认初值 null，读不到 main 刚存的字符串 |
| worker | label.set("worker") | 给 worker 关联字符串 "worker" |
| main | label.get() | 仍是 "main" |

这里使用普通 new ThreadLocal<>()，默认 initialValue 返回 null；自定义初值的 ThreadLocal 可以不同。**隔离的是关联项，不是给 value 加锁：如果两条线程 set 的是同一个可变对象引用，它们仍然共享那个对象。** 这也解释了后文为什么说“队列安全不等于业务对象安全”。

### 值存在哪里：先选当前 Thread，再用 ThreadLocal 作键

真实数据结构的方向容易想反：**不是 ThreadLocal 内部保存一张“线程 → 值”的总表，而是每个 Thread 对象持有自己的 ThreadLocalMap。** 这张 map 还能保存本线程的其他 ThreadLocal 项。

为什么 threadLocals 不是一个 Object？一条线程可能同时使用 Looper 的 sThreadLocal、库的调用上下文以及业务自己的 ThreadLocal。Object 只能留下一个值，无法按不同 ThreadLocal 对象区分各自的关联；ThreadLocalMap 则让它们分别作为键共存。比如同一线程可以同时存有“sThreadLocal → 本线程 Looper”和“label → 字符串”，读取 label 不会覆盖 Looper 的项。**一条线程一张 map，一只 ThreadLocal 一个键，每个键对应一个 value。**

以下 libcore 源码固定于提交 4ebfb391ee0109d16abe6e2bc965724b940928c5，与本工程文件核对；本节只追普通 HandlerThread 使用的当前线程路径。定位：Thread.threadLocals、ThreadLocal 的 set/get 与 map。

**libcore/ojluni/src/main/java/java/lang/Thread.java · threadLocals 字段，连续源码节选。**

```
ThreadLocal.ThreadLocalMap threadLocals = null;
```

set 入口先取得当前线程，再把线程和值交给私有重载。末尾 TRACE 分支是诊断，不改变选取当前线程 map 的步骤。

**libcore/ojluni/src/main/java/java/lang/ThreadLocal.java · set(T value)，连续源码节选。**

```
public void set(T value) {
    set(Thread.currentThread(), value);
    if (TRACE_VTHREAD_LOCALS) {
        dumpStackIfVirtualThread();
    }
}
```

接收这两个实参的是下面的私有方法。这里 t 是上面传入的当前线程，this 是调用 set 的那只 ThreadLocal；在 Looper 场景中，它就是 sThreadLocal。

**同一文件 · set(Thread t, T value)，连续源码节选。**

```
private void set(Thread t, T value) {
    ThreadLocalMap map = getMap(t);
    if (map != null) {
        map.set(this, value);
    } else {
        createMap(t, value);
    }
}
```

getMap 取的是 t 所属的 map；map 尚未建立时，createMap 才创建它，把当前 ThreadLocal 作为首个键、value 作为对应值。

**同一文件 · getMap(Thread t) 与 createMap(Thread t, T firstValue)，以下分别为连续源码节选。**

```
ThreadLocalMap getMap(Thread t) {
    return t.threadLocals;
}
```

```
void createMap(Thread t, T firstValue) {
    t.threadLocals = new ThreadLocalMap(this, firstValue);
}
```

读值同样先按当前线程选 map。注意本工程版本的公开 get() 先委托给私有 get(Thread)，不能把后者误认成另一个公开 API：

**同一文件 · get()，连续源码节选。**

```
public T get() {
    return get(Thread.currentThread());
}
```

**同一文件 · get(Thread t)，连续源码节选。**

```
private T get(Thread t) {
    ThreadLocalMap map = getMap(t);
    if (map != null) {
        ThreadLocalMap.Entry e = map.getEntry(this);
        if (e != null) {
            @SuppressWarnings("unchecked")
            T result = (T) e.value;
            return result;
        }
    }
    return setInitialValue(t);
}
```

map.getEntry(this) 用同一只 ThreadLocal 作键，e.value 才是取回的值。找不到关联项时进入 setInitialValue(t)：本版会调用 initialValue()，登记并返回初值；普通 ThreadLocal 的默认值是 null。所以“还没有 Looper”不意味着整张 map 不存在，也不意味着 get 会自动创建 Looper。

把 set/get 的共同方向记住：**当前线程 → 它的 threadLocals → 以当前 ThreadLocal 对象为键的项 → value。**

### 放回 Looper：prepare 保存，myLooper 读取

Looper.prepare 的核心是检查并设置线程局部变量。ThreadLocal 的值属于当前线程，不能理解成全进程只有一个 Looper。

来源：Looper.java · private static void prepare(boolean quitAllowed)。以下为该函数内的连续原文摘录。

```
private static void prepare(boolean quitAllowed) {
    if (sThreadLocal.get() != null) {
        throw new RuntimeException("Only one Looper may be created per thread");
    }
    sThreadLocal.set(new Looper(quitAllowed));
}
```

在 worker 中执行这段代码，get 检查的就是 worker 的关联值。已有 Looper 则拒绝重复 prepare；没有时，new Looper(quitAllowed) 创建对象，再由 set 保存到 worker 的 map。因此“一条线程只能 prepare 一个 Looper”是这段检查实现的约束，**不是 ThreadLocal 本身禁止覆盖值**。

来源：Looper.java · myLooper()，连续源码节选。

```
public static @Nullable Looper myLooper() {
    return sThreadLocal.get();
}
```

myLooper 只是读取调用线程的值。main 调用时读到 main Looper，worker 在 prepare 后调用时读到 worker Looper；普通新线程若尚未 prepare，会读到 null。主线程的准备由 ActivityThread.main 调用 prepareMainLooper 完成，Activity 不应重复调用 prepare 或 loop。**prepare 建立并登记对象，loop 才驱动消息循环；有值不等于已经在处理消息。**

先看动图：始终只有上方那只共享的 sThreadLocal，观察当前线程改变时，箭头选择了哪张 map；最后再看主线程怎样从 HandlerThread 的对象字段取得 worker Looper。这是概念过程，main 已准备好，worker 从尚未关联 Looper 开始；动画顺序不承诺真实线程调度先后。

![同一个ThreadLocal按当前线程选择map；HandlerThread另外发布mLooper供主线程取得](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_04.gif)

### 主线程为什么能取得 worker 的 Looper

这正是 demo 中 new Handler(thread.getLooper()) 容易误解的地方。**Looper.myLooper() 按“谁在调用”查询，thread.getLooper() 按“哪只 HandlerThread 对象”取得它保存的 Looper。** 后者没有让 main 的 ThreadLocal 去读取 worker 的 map。

前面的 HandlerThread.run 已经展示：worker 先 prepare，再在 synchronized (this) 内把自己的 myLooper() 保存到对象字段 mLooper，随后 notifyAll。主线程调用同一对象的 getLooper，使用的也是这把对象锁：

来源：HandlerThread.java · getLooper()，连续源码节选。

```
public Looper getLooper() {
    if (!isAlive()) {
        return null;
    }

    boolean wasInterrupted = false;

    // If the thread has been started, wait until the looper has been created.
    synchronized (this) {
        while (isAlive() && mLooper == null) {
            try {
                wait();
            } catch (InterruptedException e) {
                wasInterrupted = true;
            }
        }
    }

    /*
     * We may need to restore the thread's interrupted flag, because it may
     * have been cleared above since we eat InterruptedExceptions
     */
    if (wasInterrupted) {
        Thread.currentThread().interrupt();
    }

    return mLooper;
}
```

已启动且仍存活、但 mLooper 尚未发布时，调用方会在这里 wait；worker 发布并通知后，调用方重新检查条件，再取得字段引用。未启动或已不存活会返回 null，getLooper 本身不负责启动线程。它也可能在 worker 真正进入 Looper.loop 之前返回，不应把“拿到 Looper”当作“循环已开始执行”的证据。

因此主线程能够把 **worker 的 Looper 引用**交给 Handler 构造函数，Handler 再保存该 Looper 和队列，后续 post 的目的地才是 worker。这里跨线程交付引用依靠 HandlerThread 的字段与同步；ThreadLocal 负责的是各线程定位自己的 Looper。

| 在 main 调用 | 从哪里取得引用 | 本例的结果 |
| --- | --- | --- |
| Looper.myLooper() | main 的 ThreadLocalMap | main Looper |
| Looper.getMainLooper() | 框架保存的静态 sMainLooper，访问受锁保护 | main Looper |
| thread.getLooper() | 指定 HandlerThread 对象的 mLooper | 运行正常且准备完成时为 worker Looper |
| worker.getLooper() | 名为 worker 的 Handler 保存的 mLooper | 构造时指定的 worker Looper |

Looper.getMainLooper 读取的是单独保存的主 Looper 引用，因此也能在 worker 调用时取得 main Looper；它与“当前线程”的 myLooper 语义不同。新建普通 ThreadLocal 不会让子线程自动获得父线程的值；本例 HandlerThread 正是自己执行 prepare 建立关联。

ThreadLocal 的 remove() 删除的是当前线程对这只 ThreadLocal 的关联项。自行在线程池任务中保存上下文时，可用 finally 清理自己的项，避免影响后续任务；不要移除或改写框架用于登记 Looper 的内部 sThreadLocal。这一节也不把 Java ThreadLocal 与后面 Native Looper 的线程局部存储当成同一个实现。

**同一线程不能重复 prepare；不同线程可以分别持有自己的 Looper。** Looper 构造时把队列和线程保存下来：

来源：Looper.java · private Looper(boolean quitAllowed)。以下为该函数内的连续原文摘录。

```
private Looper(boolean quitAllowed) {
    mQueue = new MessageQueue(quitAllowed);
    mThread = Thread.currentThread();
}
```

这也解释了两个常见错误：未 prepare 的普通线程使用隐式 Handler 构造会报错；仅 prepare 而不进入 loop，消息会排队但没有循环来执行。应用主线程由 Framework 在 ActivityThread.main 中准备并启动 Looper，业务 Activity 不应再次 prepare 或手动 loop。

### Java mPtr 指向的是 NativeMessageQueue

选定 MessageQueue 实现的构造过程都会建立 Native 关联。本文 CombinedDeliMessageQueue 构造中有：

来源：MessageQueue.java · MessageQueue(boolean quitAllowed)。以下为该函数内的连续原文摘录。

```
mPtr = nativeInit();
```

nativeInit 的返回值从这里产生：

来源：android_os_MessageQueue.cpp · static jlong android_os_MessageQueue_nativeInit(。以下为该函数内的连续原文摘录。

```
NativeMessageQueue* nativeMessageQueue = new NativeMessageQueue();
if (!nativeMessageQueue) {
    jniThrowRuntimeException(env, "Unable to allocate native queue");
    return 0;
}

nativeMessageQueue->incStrong(env);
return reinterpret_cast<jlong>(nativeMessageQueue);
```

**mPtr 存的是本进程 NativeMessageQueue 的地址表示，不能把它当作 epoll fd，也不是另一个线程的 Java 对象地址。** incStrong 让 Native 对象在 Java 队列持有期间保持有效。

NativeMessageQueue 构造时再取得或建立当前线程的 Native Looper：

来源：android_os_MessageQueue.cpp · NativeMessageQueue::NativeMessageQueue()。以下为该函数内的连续原文摘录。

```
NativeMessageQueue::NativeMessageQueue() :
        mPollEnv(NULL), mPollObj(NULL), mExceptionObj(NULL) {
    mLooper = Looper::getForThread();
    if (mLooper == NULL) {
        mLooper = new Looper(false);
        Looper::setForThread(mLooper);
    }
}
```

把创建与持有关系放在一起看，先沿 Java 对象的引用找到 mPtr，再核对 Native Looper 的两份强引用：

![线程准备时建立Java对象、mPtr与Native对象持有关系，线程局部强引用独立存在](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_05.png)

因此关系为：Java Looper 持有 Java MessageQueue，MessageQueue.mPtr 关联 NativeMessageQueue，后者持有 Native Looper。Java Looper 与 Native Looper 是两个不同类，共同服务于同一个目标线程；它们的消息结构也不能混成一个队列。

## 3.5 post 怎样变成带时间的 Message

### 先追 future：POST、RUN、END 各记在哪

normal 先用 postAt(worker, "future", start + 1600, 0) 提交未来任务，约 400 ms 后，主线程再提交立刻到期的 earlier。先只看 future 在 demo 中的记录位置：

**MainActivity.java · postAt，示例连续节选，对应 3.14 的完整方法。**

```
private static void postAt(Handler handler, String name, long due, long workMillis) {
    boolean accepted = handler.postAtTime(() -> {
        Trace.beginSection("Chapter3/" + name);
        try {
            mark("RUN " + name + " due=" + due
                    + " late=" + (SystemClock.uptimeMillis() - due));
            if (workMillis > 0) SystemClock.sleep(workMillis);
            mark("END " + name);
        } finally {
            Trace.endSection();
        }
    }, due);
    mark("POST " + name + " due=" + due + " accepted=" + accepted);
}
```

postAt 是 demo 自己的辅助方法。在 postAt(worker, "future", start + 1600, 0) 这次调用中，参数 handler 接住 worker，name 接住 "future"，due 接住 start + 1600，workMillis 接住 0；内部调用的 postAtTime 才是 Handler API。

**POST 在提交方、RUN 和 END 在回调内部。** RUN 处的 late 是“开始执行时的 uptime 减去 due”，并非任务执行耗时；RUN 到 END 才覆盖本段业务。mark 与 late 各自读取时钟，核对时不要把两个采样点强求为每次完全相等。

POST 写在 postAtTime 返回之后，接收线程可能已经开始 RUN，因此跨线程打印顺序不能代表内部入队协议。要理解提交与执行的衔接，先看这段 lambda 被保存在哪里。

### post 与 postAtTime 的公共入口

普通 worker.post(r) 先把 Runnable 包装成 Message，再以零相对延迟进入 sendMessageDelayed：

来源：Handler.java · post(Runnable)，连续源码节选。

```
public final boolean post(@NonNull Runnable r) {
   return  sendMessageDelayed(getPostMessage(r), 0);
}
```

示例的 postAt 辅助方法调用 postAtTime(r, due)，这里 due 已是绝对 uptime 时间，不再做相对延迟换算：

来源：Handler.java · postAtTime(Runnable, long)，连续源码节选。

```
public final boolean postAtTime(@NonNull Runnable r, long uptimeMillis) {
    return sendMessageAtTime(getPostMessage(r), uptimeMillis);
}
```

两者都先调用下面的 getPostMessage，再汇合到 sendMessageAtTime；相对延迟怎样转换成时间点，紧接着展开。

### Runnable 先被装进 Message.callback

在发送线程执行 handler.post(runnable) 时，getPostMessage 创建 Message，并保存 Runnable：

来源：Handler.java · private static Message getPostMessage(Runnable r)。以下为该函数内的连续原文摘录。

```
private static Message getPostMessage(Runnable r) {
    Message m = Message.obtain();
    m.callback = r;
    return m;
}
```

**post 传递的是 Runnable 引用，执行发生在以后分派 callback 的位置。** sendMessage 则通常通过 what、arg1、arg2、obj 等字段携带工作信息。两者最终都走消息入队。

### 延迟转换成 uptime 时间点

sendMessageDelayed 把相对延迟转换成 SystemClock.uptimeMillis() 时间基准上的绝对值：

来源：Handler.java · public final boolean sendMessageDelayed(@NonNull Message msg, long delayMillis)。以下为该函数内的连续原文摘录。

```
public final boolean sendMessageDelayed(@NonNull Message msg, long delayMillis) {
    if (delayMillis < 0) {
        delayMillis = 0;
    }
    return sendMessageAtTime(msg, SystemClock.uptimeMillis() + delayMillis);
}
```

**when 表示最早可执行的时间，不是一个保证准点触发的闹钟。** uptimeMillis 不累计深度睡眠时间，设备休眠会增加现实世界中的等待时长。跨日志计算时要保持时钟基准一致，不要直接拿日历时间减 when。Handler 的时间约定

sendMessageAtTime 取得 Handler 关联的队列，再调用内部 enqueueMessage：

来源：Handler.java · public boolean sendMessageAtTime(@NonNull Message msg, long uptimeMillis)。以下为该函数内的连续原文摘录。

```
public boolean sendMessageAtTime(@NonNull Message msg, long uptimeMillis) {
    MessageQueue queue = mQueue;
    if (queue == null) {
        RuntimeException e = new RuntimeException(
                this + " sendMessageAtTime() called with no mQueue");
        Log.w("Looper", e.getMessage(), e);
        return false;
    }
    return enqueueMessage(queue, msg, uptimeMillis);
}
```

这里的 enqueueMessage(queue, msg, uptimeMillis) 没有接收对象前缀，调用的仍是当前 Handler 的私有方法；下一段带 queue. 的调用才进入 MessageQueue 对象。boolean 沿发送调用栈返回，由示例 postAt 的 accepted 接住；3.7 的 next 返回 Message 则发生在目标线程的另一条调用栈上。

### target 决定由哪个 Handler 分派

入队前的关键字段在 Handler 内设置：

来源：Handler.java · private boolean enqueueMessage(@NonNull MessageQueue queue, @NonNull Message msg,。以下为该函数内的连续原文摘录。

```
msg.target = this;
msg.workSourceUid = ThreadLocalWorkSource.getUid();

if (mAsynchronous) {
    msg.setAsynchronous(true);
}
onBeforeEnqueue(queue, msg, uptimeMillis);
return queue.enqueueMessage(msg, uptimeMillis);
```

**msg.target 是 Handler，msg.callback 才可能是 Runnable。** mAsynchronous 为 true 时会把此 Handler 发送的消息自动标为异步；队列最终依据 Message 的异步标记选择候选，普通 Handler 也能发送显式 setAsynchronous(true) 的消息。这不表示会另开线程。队列中还会有 Framework 自己建立的屏障消息，它的 target 为空，但普通 Handler 入队要求 target 非空。

此时仍处于发送线程。到 queue.enqueueMessage 为止，工作是提交给目标队列，发送线程并没有替目标线程执行 handleMessage。通常 post 很快返回，任务可能在返回前、返回后或者很久以后执行，取决于两条线程的调度和队列状态。

### 队列安全不等于业务对象自动复制

下面是一个有意展示问题的教学片段，worker 是已经绑定工作 Looper 的 Handler：

```
int[] value = {1};
worker.post(() -> show(value[0]));
value[0] = 2;
```

**发送的是引用，worker 不会自动得到值为 1 的快照。** 两个线程对入队之后的修改没有这里所需的额外同步，不能承诺读到 1 或 2。队列的锁或原子发布机制负责让提交之前的初始化对接收者可见，不会保护提交后的所有业务读写。

需要固定本次值时，先取不可变快照，再提交：

```
final int snapshot = value[0];
worker.post(() -> show(snapshot));
```

show 代表结果展示；复杂对象可采用不可变数据、必要的防御性复制，或独立的锁与并发协议。入队后的 Message 本身也不应继续修改或再次提交。快照的提交仍走前面的 post → getPostMessage → callback 引用 → 队列发布路径。

## 3.6 MessageQueue 怎样入队并决定是否唤醒

### 按运行分支选择 Legacy 或 DeliQueue

本节的两套代码都来自同一固定版本的 CombinedDeliMessageQueue。先用 Legacy 理解“按时间排队，必要时叫醒”，再看 DeliQueue 怎样减少多线程提交时的锁竞争。

第一次阅读可以先看本节 Legacy 入队，再接到 3.7 的 Legacy 等待与 Native 路径；读通一次完整往返后，再返回 DeliQueue，比较它如何用原子状态完成相同的协调目标。

来源：MessageQueue.java · boolean enqueueMessage(Message msg, long when)。以下为该函数内的连续原文摘录。

```
boolean enqueueMessage(Message msg, long when) {
    if (msg.target == null) {
        throw new IllegalArgumentException("Message must have a target.");
    }

    if (sUseDeliQueue) {
        return enqueueMessageDeliQueue(msg, when);
    } else {
        return enqueueMessageLegacy(msg, when);
    }
}
```

这是二选一的分支。**不要把 enqueueMessageLegacy 和 enqueueMessageDeliQueue 串成先后经过的两层。** 后面的 Native 等待和唤醒接口可以复用，但并发协调方式不同。

![Legacy在锁内发布有序节点并判断mBlocked，DeliQueue用CAS提交与等待状态决定唤醒，拒绝与重试各有出口](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_06.png)

先在图中找到当前运行分支，再把 future 与 earlier 代入相应条件。入队成功只返回接受结果；需不需要唤醒、什么时候分派，是接下来的两个判断。

### Legacy 用锁保护有序链表

带着 postAt 的记录位置，看同一次 normal 中的两份提交和两次执行。以下仍是 2026-10-19 的 PID=3954，主线程 TID=3954，worker TID=3970：

```
uptime=249125 tid=3954 POST future due=250725 accepted=true
uptime=249540 tid=3954 SENDER earlier message
uptime=249540 tid=3954 POST earlier due=249540 accepted=true
uptime=249543 tid=3970 RUN earlier due=249540 late=3
uptime=249543 tid=3970 END earlier
uptime=250726 tid=3970 RUN future due=250725 late=1
uptime=250726 tid=3970 END future
```

future 先提交，earlier 却先开始。关键不在名字，而在**earlier 的 due=249540 早于 future 的 250725**；两次 RUN 都在 worker。earlier 这次晚 3 ms、future 晚 1 ms，只描述这一轮，不能作为系统计时保证。

这组日志能说明“本轮较早到期者先执行”，还无法据此判断内部采用链表还是堆。下面结合该轮 QUEUE 显示的 Legacy，读它如何把消息放到合适位置。

enqueueMessageLegacy 在 synchronized (this) 内检查退出、设置 when 并插入链表。先看锁内的拒绝与时间赋值；这一段只省略前面的重复使用检查：

来源：MessageQueue.java · enqueueMessageLegacy 锁内入口，连续源码节选。

```
if (mQuitting) {
    logDeadThread(msg);
    return false;
}

msg.markInUse();
msg.when = when;
```

when 从 Handler 传来的 uptimeMillis 进入队列，再保存在 msg.when。下面仍在同一把锁内，新消息成为更早的头部时：

来源：MessageQueue.java · private boolean enqueueMessageLegacy(。以下为教学删节，注释标明省略位置；只展示本段讨论的分支。

```
Message p = mMessages;
boolean needWake;
if (p == null || when == 0 || when < p.when) {
    // New head, wake up the event queue if blocked.
    msg.next = p;
    mMessages = msg;
    needWake = mBlocked;
    if (p == null) {
        mLast = mMessages;
    }
} // 笔记删节：省略其余插入分支。
```

**如果目标线程正在等待，新的队头可能让原来的等待时间过长，因此 needWake 取 mBlocked。** 插入中部通常不需要唤醒；存在队头屏障和异步消息时，还要判断它是否成为最早可执行的异步工作。该版本用 mLast 优化尾部插入，不能笼统说所有提交都必须从头遍历。

最终，只有判断为需要时才调用 Native 唤醒入口：

来源：MessageQueue.java · private boolean enqueueMessageLegacy(。以下为该函数内的连续原文摘录。

```
if (needWake) {
    nativeWake(mPtr);
}
```

这是锁内最终的唤醒条件。**先在锁内发布消息，再决定唤醒**，取消息的一方也通过对应的锁检查队列，避免“唤醒了却看不到已入队消息”。

Legacy 的入队部分到这里已经接上 nativeWake。首次阅读先继续 3.7、3.8，跟着同一条消息完成等待、取出和执行，再回来比较下面的实现。

**进阶 DeliQueue 怎样用栈 堆和 CAS 协调并发提交**

### DeliQueue 让多条发送线程先并发提交

DeliQueue 把并发提交和按时间选取拆开。发送线程先为消息记录时间与序号：

来源：MessageQueue.java · private boolean enqueueMessageUnchecked(。以下为该函数内的连续原文摘录。

```
long seq = when != 0 ? ((long) sNextInsertSeq.getAndAdd(this, 1L) + 1L)
        : ((long) sNextFrontInsertSeq.getAndAdd(this, -1L) - 1L);
msg.when = when;
msg.insertSeq = seq;
msg.markInUse();
```

when 相同的普通消息由 insertSeq 打破平局；FrontOfQueue 使用另一组序号，具有特殊的头插语义。之后调用 MessageStack.pushMessage，提交失败时撤销本次消息计数并返回：

来源：MessageQueue.java · private boolean enqueueMessageUnchecked(。以下为该函数内的连续原文摘录。

```
if (!mStack.pushMessage(msg)) {
    logDeadThread(msg);
    decAndTraceMessageCount();
    return false;
}
```

进入 MessageStack 的实际发布逻辑：

来源：MessageStack.java · public boolean pushMessage(Message m)。以下为该函数内的连续原文摘录。

```
public boolean pushMessage(Message m) {
    Message current;
    do {
        current = mTopValue;
        if (isQuittingMessage(current)) {
            return false;
        }
        m.next = current;
    } while (!sTop.weakCompareAndSetRelease(this, current, m));
    return true;
}
```

CAS 可以理解为“只有共享值仍是我刚看到的值，才把它换成新值”。竞争失败时重新读取并重试。**提交栈是后进先出的结构，但执行顺序不直接照搬栈顺序。**

目标 Looper 线程处理消息前，先完成 sweep 和待删除节点清理：

来源：MessageQueue.java · Message nextMessage(boolean peek, boolean returnEarliest)。以下为该函数内的连续原文摘录。

```
mStack.heapSweep();
mStack.drainFreelist();
```

MessageStack.heapSweep 把尚未处理的新节点加入对应的最小堆，堆按 Message 的时间与序号排序：

来源：MessageStack.java · public void heapSweep()。以下为该函数内的连续原文摘录。

```
if (!current.isRemoved()) {
    getHeap(current).add(current);
}
current = current.next;
```

同步消息与屏障进入同步堆，异步消息进入异步堆。nextMessage 再比较可执行候选。这样多发送者主要竞争原子栈，只有消费者线程操作堆；**减少入队锁竞争不等于同一 Looper 会并行运行多个 Runnable**。

![DeliQueue把多线程提交栈与目标线程的同步异步堆分开，按时间序号和屏障选取](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_07.png)

这是 DeliQueue 的结构与处理方向示意。heapSweep 把节点登记到堆，并不立即把它们从提交栈摘掉；执行或删除时还有相应的移除处理。nextMessage 取两组候选的入口是：

来源：MessageQueue.java · Message nextMessage(boolean peek, boolean returnEarliest)。以下为该函数内的连续原文摘录。

```
Message msg = mStack.peek(false);
Message asyncMsg = mStack.peek(true);
final long now = SystemClock.uptimeMillis();
```

没有屏障时比较最早候选，有屏障时按 3.9 的规则选择异步候选。队列策略变化了，Handler 的业务接口与单线程分派约定保持一致。

### 原子等待状态接住临睡前的新提交

DeliQueue 的 mWaitState 可以表示“当前活跃时的新提交计数”，也可以表示“准备等待到哪个时间点”。它的意义是协调并发，不是业务消息数量的精确统计。

mWaitState 是当前 MessageQueue 的 volatile 字段，sWaitState 是访问该字段的 VarHandle；后文 compareAndSet(this, 旧状态, 新状态) 的 this 指当前队列对象，不是发送线程。

发送者按四种情况计算新状态：消费者仍活跃、消息不早于截止时间、可绕过屏障的更早异步消息，以及需要检查屏障的更早同步消息。下面保留完整条件，注意各分支的 needWake：

来源：MessageQueue.java · private boolean enqueueMessageUnchecked(。以下为该函数内的连续原文摘录。

```
if (WaitState.isCounter(waitState)) {
    // Looper is already awake
    newWaitState = WaitState.incrementCounter(waitState);
    checkBarrier = null;
    needWake = false;
} else if (msg.when >= WaitState.getTSMillis(waitState)) {
    // The enqueued message is not earlier than the current wake
    // deadline, so we don't need to wake.
    newWaitState = WaitState.incrementDeadline(waitState);
    checkBarrier = null;
    needWake = false;
} else if (msg.isAsynchronous()) {
    // The enqueued message has an earlier deadline.
    // It is async, so it can bypass barriers.
    newWaitState = WaitState.initCounter();
    checkBarrier = null;
    needWake = true;
} else {
    // We may need to wake up, depending on the state of the sync barrier.
    Message barrier = WaitState.hasSyncBarrier(waitState) ? mSyncBarrier : null;
    boolean blockedByBarrier =
            barrier != null && Message.compareMessages(barrier, msg) < 0;
    if (blockedByBarrier) {
        newWaitState = WaitState.incrementDeadline(waitState);
        checkBarrier = barrier;
        needWake = false;
    } else {
        newWaitState = WaitState.initCounter();
        checkBarrier = null;
        needWake = true;
    }
}
```

异步消息早于截止时间时可以要求唤醒；同步消息还需考虑是否被当前屏障挡住。算出新状态后通过 CAS 提交，必要时调用 concurrentWake：

来源：MessageQueue.java · private boolean enqueueMessageUnchecked(。以下为该函数内的连续原文摘录。

```
if (sWaitState.compareAndSet(this, waitState, newWaitState)) {
    if (checkBarrier != null && checkBarrier != mSyncBarrier) {
        /*
        * If barrier state changed underneath us and we chose not to wake the
        * looper thread, we have to recheck to ensure that the barrier we saw was
        * actually in place while we did the CAS.
        */
        continue;
    }
    if (needWake) {
        concurrentWake();
    }
    return true;
}
```

CAS 成功后，如果此前因屏障决定不唤醒，还会确认那道屏障是否变化；发生变化就重新判断，因此这里不只是比较一次时间。concurrentWake 用 Native 指针引用计数保护跨线程访问：

来源：MessageQueue.java · private void concurrentWake()。以下为该函数内的连续原文摘录。

```
private void concurrentWake() {
    if (incrementMptrRefs()) {
        try {
            nativeWake(mPtr);
        } finally {
            decrementMptrRefs();
        }
    }
}
```

消费者在真正开始等待前，也要 CAS 发布等待截止时间：

来源：MessageQueue.java · Message nextMessage(boolean peek, boolean returnEarliest)。以下为该函数内的连续原文摘录。

```
if (!sWaitState.compareAndSet(this, oldWaitState,
        WaitState.composeDeadline(nextDeadline, syncBarrier != null))) {
    continue;
}
```

**如果发送者恰在检查队列与进入等待之间提交了新消息，等待状态会变化，消费者的 CAS 就失败并重新检查。** 如果消费者已公布等待状态，提交者则判断是否需要写 eventfd。这两个方向配合，避免消费者带着过时截止时间睡过去。

![铃声提醒值班者查看待办，通知与具体工作各有职责](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_08.png)

## 3.7 从 nativePollOnce 与 nativeWake 读到 Kernel

### next 先轮询事件，再选择可执行消息

Legacy 的 nextLegacy 是一个内部循环。入口先从当前队列取得 Native 指针；队列已 dispose 时直接返回 null：

来源：MessageQueue.java · nextLegacy() 入口，连续源码节选。

```
final long ptr = mPtr;
if (ptr == 0) {
    return null;
}
```

首次 timeout 为 0，先做一次不阻塞的 Native 轮询：

来源：MessageQueue.java · private Message nextLegacy()。以下为教学删节，注释标明省略位置；只展示本段讨论的分支。

```
int nextPollTimeoutMillis = 0;
for (;;) {
    if (nextPollTimeoutMillis != 0) {
        Binder.flushPendingCommands();
    }

    nativePollOnce(ptr, nextPollTimeoutMillis);
    // 笔记删节：下面检查消息、处理 idle 与退出，必要时更新 timeout 后继续。
}
```

随后在锁内检查消息。now、prevMsg、msg 都是本次取消息过程中的局部变量，来源如下：

来源：MessageQueue.java · nextLegacy() 锁内候选，连续源码节选。

```
final long now = SystemClock.uptimeMillis();
Message prevMsg = null;
Message msg = mMessages;
```

队头若是屏障，后续代码沿 next 寻找异步候选；未到期时计算剩余时间：

来源：MessageQueue.java · private Message nextLegacy()。以下为教学删节，注释标明省略位置；只展示本段讨论的分支。

```
if (now < msg.when) {
    // Next message is not ready.  Set a timeout to wake up when it is ready.
    nextPollTimeoutMillis = (int) Math.min(msg.when - now, Integer.MAX_VALUE);
} // 笔记删节：到期分支在下一段展开。
```

没有可选消息时使用 -1：

来源：MessageQueue.java · private Message nextLegacy()。以下为该函数内的连续原文摘录。

```
// No more messages.
nextPollTimeoutMillis = -1;
```

**0 表示不等待，正数表示最多等待对应毫秒数，-1 表示无限等待。** 等待会被其他就绪事件提前结束，因此循环返回后还要再次检查队列。

**进阶 DeliQueue 怎样计算等待时间**

DeliQueue 使用同样的 nativePollOnce 桥接，但等待值由 nextMessage 和原子等待状态计算，成功取出消息后返回：

来源：MessageQueue.java · private Message nextDeliQueue()。以下为该函数内的连续原文摘录。

```
nativePollOnce(ptr, mNextPollTimeoutMillis);

Message msg = nextMessage(false, false);
if (msg != null) {
    msg.markInUse();
    decAndTraceMessageCount();
    return msg;
}
```

本基线的 DeliQueue 未请求退出、也没有下一条候选消息时，使用一个很大的有限超时，而不是 -1：

来源：MessageQueue.java · Message nextMessage(boolean peek, boolean returnEarliest)。以下为该函数内的连续原文摘录。

```
mNextPollTimeoutMillis = INDEFINITE_TIMEOUT_MS;
nextDeadline = now + INDEFINITE_TIMEOUT_MS;
```

这里的 INDEFINITE_TIMEOUT_MS 在本文件定义为 600_000_000 毫秒，用于该实现的长时间等待。**“空队列一定向 Native 传 -1”只适用于相应分支，不能当成所有版本的定义。**

### 到期消息怎样从队列交给 Looper

轮询返回后，nextLegacy 在同一把队列锁内选择候选。没有屏障时通常选择队头；有屏障时先找到可执行的异步消息。消息到期后先解除阻塞标记，并从链表摘除这个节点：

来源：MessageQueue.java · private Message nextLegacy()。以下为该函数内的连续原文摘录。

```
mBlocked = false;
if (prevMsg != null) {
    prevMsg.next = msg.next;
    if (prevMsg.next == null) {
        mLast = prevMsg;
    }
} else {
    mMessages = msg.next;
    if (msg.next == null) {
        mLast = null;
    }
}
msg.next = null;
```

**prevMsg 不为空表示选中的消息位于链表中间；否则移动队头。** mLast 同步维护尾指针，msg.next 清空后，这条 Message 不再作为待处理节点连接后面的消息。

随后标记消息正在使用、更新计数并返回：

来源：MessageQueue.java · private Message nextLegacy()。以下为该函数内的连续原文摘录。

```
msg.markInUse();
if (msg.isAsynchronous()) {
    mAsyncMessageCount--;
}
decAndTraceMessageCount();
return msg;
```

**return msg 才是 Java 队列向 Looper 的交接点。** 它不会在 nextLegacy 内执行 Runnable；返回到 3.8 的 loopOnce 后，才由 msg.target 分派。未到期时则更新 timeout，再进入下一轮轮询。

![Legacy的完整next流程：轮询返回、时间与屏障选择、空闲处理、等待重试和退出](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_09.png)

沿着这张流程图，可以追踪同一次 next 如何从轮询和候选选择，走到返回 Message、等待重试或退出。Legacy 的队列锁覆盖候选检查和节点更新；Native 等待、IdleHandler 与业务回调不在这把锁中。DeliQueue 的相同职责由图中注记所示的堆和原子等待状态承担。

### JNI 把 mPtr 还原成 NativeMessageQueue

执行者现在是目标 Looper 线程，nativePollOnce 不会创建另一条接收线程。

来源：android_os_MessageQueue.cpp · static void android_os_MessageQueue_nativePollOnce(。以下为该函数内的连续原文摘录。

```
static void android_os_MessageQueue_nativePollOnce(JNIEnv* env, jobject obj,
        jlong ptr, jint timeoutMillis) {
    NativeMessageQueue* nativeMessageQueue = reinterpret_cast<NativeMessageQueue*>(ptr);
    nativeMessageQueue->pollOnce(env, obj, timeoutMillis);
}
```

NativeMessageQueue::pollOnce 进一步把 timeout 交给 Native Looper，同时记录本轮可用于 Java fd 回调的 JNI 上下文：

来源：android_os_MessageQueue.cpp · void NativeMessageQueue::pollOnce(。以下为该函数内的连续原文摘录。

```
mPollEnv = env;
mPollObj = pollObj;
mLooper->pollOnce(timeoutMillis);
mPollObj = NULL;
mPollEnv = NULL;
```

**mPollEnv / mPollObj 服务于本轮事件回调，pollOnce 返回前会清空它们。** 这些值不是跨线程任意使用的 Java 引用。普通消息路径最终仍要返回 Java next，再选择 Message。

### Native Looper 建立唤醒 fd 与 epoll

Native Looper 构造时建立 eventfd：

来源：Looper.cpp · Looper::Looper(bool allowNonCallbacks)。以下为该函数内的连续原文摘录。

```
mWakeEventFd.reset(eventfd(0, EFD_NONBLOCK | EFD_CLOEXEC));
LOG_ALWAYS_FATAL_IF(mWakeEventFd.get() < 0, "Could not make wake event fd: %s", strerror(errno));

std::scoped_lock _l(mLock);
rebuildEpollLocked();
```

rebuildEpollLocked 创建 epoll 实例，并把唤醒 eventfd 的可读事件注册进去：

来源：Looper.cpp · void Looper::rebuildEpollLocked()。以下为该函数内的连续原文摘录。

```
mEpollFd.reset(epoll_create1(EPOLL_CLOEXEC));
LOG_ALWAYS_FATAL_IF(mEpollFd < 0, "Could not create epoll instance: %s", strerror(errno));

epoll_event wakeEvent = createEpollEvent(EPOLLIN, WAKE_EVENT_FD_SEQ);
int result = epoll_ctl(mEpollFd.get(), EPOLL_CTL_ADD, mWakeEventFd.get(), &wakeEvent);
LOG_ALWAYS_FATAL_IF(result != 0, "Could not add wake event fd to epoll instance: %s",
                    strerror(errno));
```

**eventfd 是通知计数器，epoll 是等待多个 fd 就绪的机制；两者不是同一个 fd。** eventfd 可读表示需要重新检查工作，并不对应“刚好一条 Java Message”。多次通知可以合并。

Native Looper.pollOnce 通过下面一行调用 pollInner，后者负责等待并处理就绪事件：

来源：Looper.cpp · int Looper::pollOnce(int timeoutMillis, int* outFd, int* outEvents, void** outData)。以下为该函数内的连续原文摘录。

```
result = pollInner(timeoutMillis);
```

pollInner 返回后，外层 pollOnce 根据结果返回，或交付尚未读取的 fd 标识；Java 桥接使用的回调模式会在 pollInner 中执行，3.10 展开这一入口。originalTimeout 保存进入 pollInner 时的 timeout，epollFd 是本轮使用的 epoll fd，hasRequests 表示是否有其他 fd 请求。该版本还支持在原始 timeout 为 0 且无其他 fd 请求时跳过 epoll_wait，因此不能把 nativePollOnce 与一次必然发生的系统调用画等号：

来源：Looper.cpp · int Looper::pollInner(int timeoutMillis)。以下为该函数内的连续原文摘录。

```
if (!sSkipEpollWaitIfPossible || originalTimeout != 0 || hasRequests) {
    // We are about to idle.
    std::atomic_store_explicit(&mPolling, true, std::memory_order_relaxed);

    eventCount = epoll_wait(epollFd, eventItems, EPOLL_MAX_EVENTS, timeoutMillis);

    // No longer idling.
    std::atomic_store_explicit(&mPolling, false, std::memory_order_relaxed);
}
```

### 等待怎样结束，后面的代码何时继续

可以把 epoll 理解为“让一条线程同时等多个 fd 的就绪事件”，eventfd 则是其中一个可被写入的通知计数器。它们由 Linux Kernel 实现，Native 代码通过 Bionic 提供的函数调用这些能力。这里的“可读”表示 eventfd 计数满足读取条件，不表示里面存有 Java Message。

**阻塞的是调用 epoll_wait 的那条线程。** 当它正在等待，调用之后的 C++、JNI 和 Java 代码都必须等它返回才能继续；进程中的其他线程仍可运行。timeout=0 时立即检查，正数限制这次等待时长，-1 则没有这一时限。

| epoll_wait 的结果 | Native 得到什么 | 与 Java 消息的关系 |
| --- | --- | --- |
| 返回正数 | events 数组中的若干就绪事件 | 处理 eventfd 通知或其他 fd 回调，之后仍需检查 Java 队列 |
| timeout 到期、返回 0 | 本轮没有就绪事件 | 不需要有人写 eventfd，Native 也会返回；Java 再按当前 uptime 判断消息是否已到期 |
| 返回 -1 | errno 指出中断或错误 | Native Looper 区分 EINTR 与其他错误，不把它当成业务任务成功 |

因此，future 到期前没有新消息，原来的有限 timeout 仍能让线程重新检查队列。若被其他事件提前唤回，而 future 还未到期，next 会重新计算剩余时间，再等下一轮。**epoll 等待结束是一次检查机会，不是“某条 Runnable 已经开始执行”。**

### Bionic 把 epoll_wait 接到实际系统调用

源码里看到的是 Native 的 epoll_wait；本基线的 Bionic 实现继续调用 epoll_pwait64：

来源：sys_epoll.cpp · int epoll_wait(int fd, struct epoll_event* events, int max_events, int timeout)。以下为该函数内的连续原文摘录。

```
int epoll_wait(int fd, struct epoll_event* events, int max_events, int timeout) {
  return epoll_pwait64(fd, events, max_events, timeout, nullptr);
}
```

来源：sys_epoll.cpp · int epoll_pwait64(int fd, epoll_event* events, int max_events, int timeout, const sigset64_t* ss)。以下为该函数内的连续原文摘录。

```
int epoll_pwait64(int fd, epoll_event* events, int max_events, int timeout, const sigset64_t* ss) {
  return __epoll_pwait(fd, events, max_events, timeout, ss, sizeof(*ss));
}
```

epoll_pwait 系列允许调用方在等待期间原子地切换信号掩码；本路径传 nullptr，不临时更换信号掩码，仍能等待 fd 事件和超时。

**系统调用跟踪中出现 epoll_pwait，与上层读到 epoll_wait 可以是同一条路径。** timeout、信号处理、已就绪事件都会影响返回；并非所有 epoll 返回都由 Handler 新消息触发。

### Kernel 把线程放进等待队列

以下采用与前两章 Emulator Kernel 来源线索对应的固定 ACK 提交，阅读文件为 fs/eventpoll.c、fs/eventfd.c 和 kernel/sched/core.c。它说明等待与唤醒的实现，不把用户空间日志当成执行过每一行 Kernel 分支的证明。

ep_poll 在锁内检查是否已有事件；没有时把当前线程放入 epoll 等待队列，并通过调度等待事件或超时：

来源：eventpoll.c · static int ep_poll(struct eventpoll *ep,。以下为该函数内的连续原文摘录。

```
eavail = ep_events_available(ep);
if (!eavail)
	__add_wait_queue_exclusive(&ep->wq, &wait);

spin_unlock_irq(&ep->lock);

if (!eavail)
	timed_out = !schedule_hrtimeout_range(to, slack,
					      HRTIMER_MODE_ABS);
__set_current_state(TASK_RUNNING);
```

这条路径通过等待状态与超时机制，使目标线程不必忙轮询 Java 队列。若改成不断重查，能避免睡眠/唤醒交接，却会在无任务时持续消耗执行资源；若只按固定间隔睡眠检查，新到期消息又要等待下一次检查。这里按最早候选计算 timeout，并在必要时用 eventfd 提前通知，代价是要正确维护队列可见性、等待状态和通知通道。这是依据实现约束作的取舍分析，不是对历史设计动机的引述。

**等待阶段线程可以让出 CPU，循环并不需要一直忙着检查 Java 队列。** 超时、信号或就绪事件使它退出相应等待，之后重新收集事件；被唤醒到真正重新运行之间仍可能有调度延迟。

### 发送线程写 eventfd 使等待者重新可运行

回到发送线程：Java nativeWake 还原同一个 NativeMessageQueue 对象，并调用 wake：

来源：android_os_MessageQueue.cpp · static void android_os_MessageQueue_nativeWake(。以下为该函数内的连续原文摘录。

```
static void android_os_MessageQueue_nativeWake(JNIEnv* env, jclass clazz, jlong ptr) {
    NativeMessageQueue* nativeMessageQueue = reinterpret_cast<NativeMessageQueue*>(ptr);
    nativeMessageQueue->wake();
}
```

NativeMessageQueue::wake 直接调用其 mLooper->wake()，后者向唤醒 fd 写入 64 位计数：

来源：Looper.cpp · void Looper::wake()。以下为该函数内的连续原文摘录。

```
uint64_t inc = 1;
ssize_t nWrite = TEMP_FAILURE_RETRY(write(mWakeEventFd.get(), &inc, sizeof(uint64_t)));
```

一次成功写入会增加 eventfd 计数。如果 epoll 已关注它的可读事件，且目标线程正在相应等待路径上，这个变化可使等待返回；若线程还没睡下，非零计数会保留可读状态，随后轮询仍能发现。多次写入可能合并成一次读取，已可读时再次写入也不承诺多唤醒一次。达到计数上限时本例非阻塞写入可返回 EAGAIN，原有通知仍可读。**写入通知不等于一次线程切换，更不等于一次业务回调。**

Kernel 的 eventfd_write 更新计数，并向注册的等待者报告可读事件：

来源：eventfd.c · static ssize_t eventfd_write(。以下为教学删节，注释标明省略位置；只展示本段讨论的分支。

```
if (likely(res > 0)) {
	ctx->count += ucnt;
	current->in_eventfd = 1;
	if (waitqueue_active(&ctx->wqh))
		wake_up_locked_poll(&ctx->wqh, EPOLLIN);
	current->in_eventfd = 0;
} // 笔记删节：省略写入失败与后续返回处理。
```

epoll 注册到该 fd 上的等待回调 ep_poll_callback 负责登记就绪事件，并唤醒自己的等待队列；其中的唤醒选择为：

来源：eventpoll.c · static int ep_poll_callback(。以下为该函数内的连续原文摘录。

```
if (sync)
	wake_up_sync(&ep->wq);
else
	wake_up(&ep->wq);
```

前面 ep_poll 安装的等待函数继续接到调度器：

来源：eventpoll.c · static int ep_autoremove_wake_function(。以下为该函数内的连续原文摘录。

```
int ret = default_wake_function(wq_entry, mode, sync, key);
```

来源：core.c · int default_wake_function(wait_queue_entry_t *curr,。以下为该函数内的连续原文摘录。

```
return try_to_wake_up(curr->private, mode, wake_flags);
```

**try_to_wake_up 让满足条件的等待任务进入可运行路径；它没有直接调用 Java Runnable。** 调度器选中目标线程后，原来的等待调用才能继续。

### 目标线程消耗通知，再回到 Java 检查队列

Native Looper 识别唤醒 fd 后调用 awoken，读取并消耗计数：

来源：Looper.cpp · void Looper::awoken()。以下为该函数内的连续原文摘录。

```
uint64_t counter;
TEMP_FAILURE_RETRY(read(mWakeEventFd.get(), &counter, sizeof(uint64_t)));
```

awoken 读取计数后继续当前 pollInner；pollInner 给 pollOnce 返回结果，随后退出 NativeMessageQueue::pollOnce 和 JNI nativePollOnce，回到 Java next 中 nativePollOnce 的下一行，再检查当前队列状态。通知和 Message 不要求一一对应：等待期间可能有多条消息提交，也可能发生取消、屏障变化或退出，所以**醒来后重新判断，而不是假定一定有一条特定消息**。

![eventfd计数、epoll就绪、线程可运行与实际获CPU后重查队列的机制](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_10.png)

这张机制图把 eventfd 计数与 Java 消息分开：写通知使 fd 就绪，Kernel 使等待线程可运行，获 CPU 后才继续原调用。延迟消息也可通过原等待的 timeout 到期获得检查机会；其他 fd 事件另见 3.10。此链路实际终点是 Kernel 事件与线程调度，没有需要补入的 HAL 或物理外设驱动。

## 3.8 回到 Java 分派消息并交回主线程

### Looper 从 next 取得 Message

HandlerThread.run 已进入 Looper.loop。loop 开始先用 final Looper me = myLooper(); 取得当前线程已登记的 Looper，未准备时抛异常；这里的 me 因而是 worker 的 Looper。它反复调用 loopOnce，只有后者返回 false 才正常离开循环：

来源：Looper.java · public static void loop()。以下为该函数内的连续原文摘录。

```
for (;;) {
    if (!loopOnce(me, ident, thresholdOverride)) {
        return;
    }
}
```

next() 是 MessageQueue 的方法，它按 sUseDeliQueue 二选一调用 nextDeliQueue 或 nextLegacy；不是 Looper 自己定义的 next。next 返回有用消息后，Java Looper.loopOnce 继续执行；返回 null 则表示队列正在退出：

来源：Looper.java · private static boolean loopOnce(。以下为该函数内的连续原文摘录。

```
Message msg = me.mQueue.next(); // might block
if (msg == null) {
    // No message indicates that the message queue is quitting.
    return false;
}
```

随后由这条 Message 的 target 分派：

来源：Looper.java · private static boolean loopOnce(。以下为该函数内的连续原文摘录。

```
msg.target.dispatchMessage(msg);
```

**取消息和执行回调都在目标 Looper 线程中。** 主线程循环也采用这个模型，它通过消息驱动 Activity 生命周期、输入和界面工作；Looper.loop 本身的循环不等于 ANR，耗时回调、等待锁或同步远程调用占住主线程才可能使关键工作迟迟得不到处理。

### 分派依次判断 Runnable、Callback 与 handleMessage

当前版本的公开 dispatchMessage 先调用 dispatchMessageImpl，实际选择逻辑在下面：

来源：Handler.java · public void dispatchMessageImpl(@NonNull Message msg)。以下为该函数内的连续原文摘录。

```
public void dispatchMessageImpl(@NonNull Message msg) {
    if (msg.callback != null) {
        handleCallback(msg);
    } else {
        if (mCallback != null) {
            if (mCallback.handleMessage(msg)) {
                return;
            }
        }
        handleMessage(msg);
    }
}
```

**优先级是 Message.callback → Handler.Callback → 子类 handleMessage。** Message.callback 存在时直接执行 Runnable；没有时才询问 Handler.Callback，返回 true 表示已处理，返回 false 才继续 handleMessage。

Runnable 的最终执行点是：

来源：Handler.java · private static void handleCallback(Message message)。以下为该函数内的连续原文摘录。

```
private static void handleCallback(Message message) {
    message.callback.run();
}
```

把分派规则放回 normal：这里的 looper 来自前文 worker.getLooper()，指向 worker 线程的 Looper。Demo 用它创建另一个 Handler，并定义自己的 Callback：

**MainActivity.java · normal()，连续节选；完整方法见 3.14。**

```
Handler dispatch = new Handler(looper, msg -> {
    mark("CALLBACK what=" + msg.what);
    return msg.what == 10;
}) {
    @Override public void handleMessage(Message msg) {
        mark("HANDLE what=" + msg.what);
    }
};
handlers.add(dispatch);
dispatch.post(() -> mark("RUNNABLE"));
dispatch.sendEmptyMessage(10);
dispatch.sendEmptyMessage(20);
```

handlers.add(dispatch) 只是把 Handler 登记到示例的清理列表，供 onDestroy 移除待处理工作，不参与分派优先级。**10 和 20 是 Demo 选择的消息编号：Callback 对 10 返回 true，对 20 返回 false。** dispatch.post 保存 Runnable，先走 Message.callback；两次 sendEmptyMessage 没有 Runnable，才进入这个 Handler.Callback。

因此 normal 模式应观察到 RUNNABLE、CALLBACK what=10、CALLBACK what=20、HANDLE what=20；what=10 已由 Callback 消费，不应再出现 HANDLE what=10。Runnable 路径也不会先交给 Handler.Callback。

2026-10-19 这轮的四行都来自 worker TID=3970：

```
uptime=249127 tid=3970 RUNNABLE
uptime=249127 tid=3970 CALLBACK what=10
uptime=249127 tid=3970 CALLBACK what=20
uptime=249127 tid=3970 HANDLE what=20
```

两种 callback 也要分开：Message.callback 是每条消息携带的 Runnable；Handler.Callback 是构造 Handler 时保存的 mCallback。输入与分支的对应可以解释本例日志，不能把其他应用缺一行日志一概归结为被 Callback 消费，还需排查过滤、取消与异常。

### 从工作线程返回界面需要第二次投递

示例先让 worker 计算，再向主线程 Handler 投递结果：

```
worker.post(() -> {
    int result = 7 + 8;
    main.post(() -> mark("MAIN result=" + result));
});
```

这是两次投递的机制摘要。完整示例的第二次投递经过 postToMain，它向同一个主线程 Handler 提交，同时协调生命周期状态。外层 Runnable 在 worker 所属 Looper 执行，内层 Runnable 在 main 所属 Looper 执行。**一次 post 对应一次目的地选择，工作线程不会在 Runnable 执行到一半时自动变成主线程。**

postToMain 包装生命周期检查，再向绑定主 Looper 的 main Handler 提交。2026-10-19 同一次 normal 的末尾是：

```
uptime=251025 tid=3970 WORKER result=15
uptime=251026 tid=3954 MAIN result=15
```

两个 15 说明这次计算结果被回传；**TID 从 3970 变成 3954，才说明打印位置从 worker 回到了 main。** 它不是同一段调用栈直接走到主线程：worker 提交第二份 Runnable，主线程的 Looper 随后取出并分派。

这也接回第二章：Binder callback 的接收线程调用 main.post，只负责把界面工作放进主线程队列；Binder 事务结束与界面回调执行是两个不同阶段。普通 Handler 不具备跨进程传输能力；Messenger 则先用 Binder 收到消息，再投到 Handler，详见后续应用组件章节。

### Framework 服务也通过 Looper 选择处理线程

系统服务并不只有 Binder 接收线程。以 FgThread 为例，它继承 ServiceThread，后者继承 HandlerThread；当前版本的构造过程启动线程，再用它的 Looper 建立共用 Handler：

来源：FgThread.java · private FgThread()。以下为该函数内的连续原文摘录。

```
private FgThread() {
    super("android.fg", android.os.Process.THREAD_PRIORITY_DEFAULT, true /*allowIo*/);
    start();
    final Looper looper = getLooper();
    looper.setTraceTag(Trace.TRACE_TAG_SYSTEM_SERVER);
    looper.setSlowLogThresholdMs(SLOW_DISPATCH_THRESHOLD_MS, SLOW_DELIVERY_THRESHOLD_MS);
    mHandler = makeSharedHandler(looper);
    mHandlerExecutor = new HandlerExecutor(mHandler);
}
```

**向 FgThread 的 Handler 投递工作，目的地就是 android.fg 线程，而不是投递者当前所在的 Binder 线程。** setTraceTag 与慢消息阈值为服务端观察执行耗时提供入口；共用线程上的任务仍会彼此排队。是否选择主线程、FgThread、专用 ServiceThread 或 Executor，要看服务的线程约定，不能从“这个类是系统服务”直接推出执行线程。

### 执行结束后的 Message 处理也有版本差异

Looper 在一轮正常分派结束后调用 msg.recycleUnchecked。传统实现会清理字段并尝试回收到有限大小的对象池，DeliQueue 则为并发访问保留必要状态，清掉业务引用。

来源：Message.java · void recycleUnchecked()。以下为该函数内的连续原文摘录。

```
void recycleUnchecked() {
    if (MessageQueue.getUseConcurrent()) {
        // Once a message has entered the queue, it may still be referenced by removing threads
        // forever and may not be recycled. As such, its flags field must not be cleared.
        clearReferenceFields();

        // However, we should still mark this as in-use.
        markInUse();
    } else {
        clear();
        synchronized (sPoolSync) {
            if (sPoolSize < MAX_POOL_SIZE) {
                next = sPool;
                sPool = this;
                sPoolSize++;
            }
        }
    }
}
```

获取 Message 时也有对应分支：

来源：Message.java · public static Message obtain()。以下为该函数内的连续原文摘录。

```
public static Message obtain() {
    if (!MessageQueue.getUseConcurrent()) {
        synchronized (sPoolSync) {
            if (sPool != null) {
                Message m = sPool;
                sPool = m.next;
                m.next = null;
                m.flags = 0; // clear in-use flag
                sPoolSize--;
                return m;
            }
        }
    }
    return new Message();
}
```

recycleUnchecked 展示引用清理和回池条件，obtain 展示取池中对象与创建新对象的两个出口。**“Message.obtain 一定从池中取”与“每次执行后一定回池”都不适用于全部实现。** 应用仍优先使用 obtain API，入队后不再修改或手动 recycle 同一个 Message，也不要在回调返回后继续持有并复用它。

## 3.9 时间、屏障与空闲规则共同决定顺序

### 到期消息仍要等当前回调返回

block 模式在同一 Looper 上安排：100 ms 后开始一个 1100 ms 的回调，300 ms 后执行另一条消息。后者已到期时前者还没返回，因此它会被推迟约 900 ms，再叠加调度和日志开销。

**MainActivity.java · blocked()，示例完整方法。**

```
private void blocked() {
    Handler worker = newWorker("chapter3-block");
    long start = SystemClock.uptimeMillis();
    postAt(worker, "long", start + 100, 1100);
    postAt(worker, "deadline", start + 300, 0);
    postToMain(() -> mark("MAIN remains responsive"), 500);
}
```

这里的 long 和 deadline 是我们给两条任务起的名字，都是通过同一个 worker Handler 投递的 Runnable。**deadline 只是任务名，表示我们想观察的到期任务；Handler 没有因此为它开启特殊的截止时间调度。**

回想前文 postAt 的四个参数：postAt(接收任务的Handler, 任务名, 到期时间, 回调内sleep时长)。以 start 为相对零点，上面三次安排分别是：

| 调用 | 由哪条线程执行回调 | 这次安排的含义 |
| --- | --- | --- |
| postAt(worker, "long", start + 100, 1100) | worker | 到 +100 ms 才可执行；进入回调后 sleep 1100 ms |
| postAt(worker, "deadline", start + 300, 0) | 同一条 worker | 到 +300 ms 才可执行；自己的回调不主动 sleep |
| postToMain(..., 500) | main | 通过主线程 Handler 延迟 500 ms 投递一条对照日志 |

start + 100 是“什么时候到期”，1100 是“进入回调后停留多久”，两者作用不同。workMillis 具体用在 postAt 的 lambda 内，以下是该方法中的连续片段：

```
mark("RUN " + name + " due=" + due
        + " late=" + (SystemClock.uptimeMillis() - due));
if (workMillis > 0) SystemClock.sleep(workMillis);
mark("END " + name);
```

因此 long 的顺序是 **打印 RUN → sleep 1100 ms → 打印 END → 回调返回**。deadline 的 workMillis 为 0，会跳过这次 sleep。

![long占住worker回调，deadline到期仍要等待，而main能处理自己的消息](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_11.png)

图中的时间是实验设计值。**延迟可以来自当前回调耗时、等待锁、屏障或 CPU 调度；postDelayed 不承诺精确计时，也不为每条消息启动一条定时线程。** 需要跨休眠的任务调度时应先明确产品需求，再选择相应系统机制。

以下是 2026-10-19 独立 block 运行的历史节选：PID=4009，main TID=4009，worker TID=4026。uptime 和 due 都是开机运行时间的毫秒值，不是时钟上的几点几分；这里保留绝对值，便于核对减法。

```
uptime=253453 tid=4009 POST deadline due=253753 accepted=true
uptime=253554 tid=4026 RUN long due=253553 late=1
uptime=253954 tid=4009 MAIN remains responsive
uptime=254660 tid=4026 END long
uptime=254660 tid=4026 RUN deadline due=253753 late=907
```

沿这五行读下来：

• **POST deadline：** 主线程在 253453 ms 完成提交，accepted=true；这只说明被队列接纳。deadline 的 due=253753，是未来的到期时刻。

• **RUN long：** worker 在 253554 ms 开始 long，随后执行前面的 sleep。此时 deadline 还没到期。

• **MAIN remains responsive：** main 在 253954 ms 执行了自己的回调；worker 此时还没打印 END long。它只证明这轮主线程的该回调能够执行，事件名不代表已做界面帧率或输入响应测量。

• **END long：** 到 254660 ms，worker 才执行到 long 的结束日志；随后回调返回。

• **RUN deadline：** 同一 worker 随后开始 deadline，日志中 uptime 同样显示 254660，说明它们落在同一个毫秒刻度内，执行顺序仍是 long 在前、deadline 在后。

把日志放回前面的相对时间轴：deadline 的 due=253753，对照 start + 300 可还原这轮 start=253453；实际开始的 254660 相当于 start+1207，也就是比 +300 晚了 907 ms。

现在直接用日志中的两个时间算 late：

```
实际开始时间 − 到期时间 = 开始执行晚了多久
254660       − 253753  = 907 ms
```

**907 ms 是 deadline 从到期到开始执行的等待时长，1100 ms 是 long 请求的 sleep 时长。** deadline 到期时，long 已经执行了一段时间，所以这两个数字不应相等。按示意时刻算是 1200 − 300 ≈ 900 ms；实际记录为 907 ms，还包含 sleep 返回和线程调度等时间偏差。

当前回调沿 Looper.loop → loopOnce → dispatchMessage → callback.run 同步调用。外层必须等当前 lambda、Handler 分派和本次 loopOnce 返回，才能开始下一轮 next；对应源码见 3.8。

这里也要区分前面讲的两种等待：

| 线程停留的位置 | 正在等什么 | 结束等待后先做什么 |
| --- | --- | --- |
| MessageQueue.next 内的 epoll_wait | fd 事件或等待超时 | 继续检查队列，寻找可执行消息 |
| 本例 long 回调内的 SystemClock.sleep | 回调自己请求的暂停时间 | 继续执行 long 的 END 及返回路径 |

两种等待都会暂停这条线程后续代码的执行，返回后的去向却不同。**deadline 到期时，本例 worker 停在第二种位置；消息到期或写入唤醒用的 eventfd，都不会使它跳出当前回调、转去执行 deadline。**

### 同步屏障只挡住相应位置之后的同步消息

“同步消息”在这里指普通、未标记 asynchronous 的 Message，不是说 post 会同步等待返回。屏障是一条特殊消息：没有业务 Handler target，通过 token 管理移除。

![屏障前的到期消息正常选择，屏障后的同步消息等待，异步候选仍要满足时间条件](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_12.png)

读这张图时同时看位置、异步标记和到期时间；“异步”只改变屏障选择，不跳过时间条件，也不抢占正在执行的回调。

DeliQueue 先取得消息、标记使用并保存 token，保留 target 为空；后续 enqueueMessageUnchecked 设置入队时间。先看屏障的建立：

来源：MessageQueue.java · private int postSyncBarrierDeliQueue()。以下为该函数内的连续原文摘录。

```
final Message msg = Message.obtain();

msg.markInUse();
msg.arg1 = token;
```

Legacy 分支遇到队头屏障时向后找异步消息：

来源：MessageQueue.java · private Message nextLegacy()。以下为该函数内的连续原文摘录。

```
if (msg != null && msg.target == null) {
    // Stalled by a barrier.  Find the next asynchronous message in the queue.
    do {
        prevMsg = msg;
        msg = msg.next;
    } while (msg != null && !msg.isAsynchronous());
}
```

DeliQueue 通过同步堆与异步堆选择，遇到屏障时仅把到期异步消息作为候选：

来源：MessageQueue.java · Message nextMessage(boolean peek, boolean returnEarliest)。以下为教学删节，注释标明省略位置；只展示本段讨论的分支。

```
if (isBarrier(msg)) {
    if (asyncMsg != null && (returnEarliest || now >= asyncMsg.when)) {
        found = asyncMsg;
    } else {
        syncBarrier = msg;
        next = asyncMsg;
    }
} // 笔记删节：省略没有屏障时的候选选择。
```

**异步消息的能力是绕过同步屏障，实际执行线程仍是同一个 Looper 线程。** 它不会打断一个尚未结束的同步或异步回调，也不保证早于所有普通消息。

| 待选顺序示意 | 是否可执行 | 原因 |
| --- | --- | --- |
| 屏障之前的到期同步消息 | 可以 | 尚未被该屏障挡住 |
| 屏障之后的到期同步消息 | 等待屏障移除 | 当前选择不能越过屏障处理它 |
| 屏障之后的到期异步消息 | 可以被选出 | asynchronous 标记使其不受该屏障限制 |
| 未来才到期的异步消息 | 仍要等到期 | 异步不取消时间条件 |

Framework 在 ViewRootImpl 的遍历调度中使用屏障，再通过 Choreographer 安排相应工作；移除屏障后普通消息才能继续。这部分与第七章的绘制链相连。ViewRootImpl 屏障入口

postSyncBarrier / removeSyncBarrier 是隐藏接口，普通示例不通过反射注入。此处以源码和顺序推演解释机制；本轮没有对屏障做设备注入实验。屏障必须成对移除，错误保留可能让普通同步消息长期停滞。

### IdleHandler 在当前没有待立即执行工作时运行

normal 模式在 worker 队列添加一次性 IdleHandler：

```
Looper.myQueue().addIdleHandler(() -> {
    mark("IDLE");
    return false;
});
```

这是完整示例中的连续代码。**IdleHandler 在队列所属线程执行，不是交给后台线程的空闲任务池。** 它可以在队列为空，或者下一条消息还在未来时获得一次空闲处理机会。返回 false 移除，返回 true 保留等待以后符合条件的空闲阶段。

它不保证在任意时刻调用，也不适合长时间阻塞：IdleHandler 耗时同样会推迟下一条消息。到期屏障挡住同步消息也不能简单理解成“队列没有任何事可做”，具体分支有独立的 idle 判定。

在本版 Legacy 的 nextLegacy 中，候选处理之后才检查本次空闲处理机会。以下是锁内连续源码，mMessages 指真实队头，可能就是屏障：

```
if (pendingIdleHandlerCount < 0
        && (mMessages == null || now < mMessages.when)) {
    pendingIdleHandlerCount = mIdleHandlers.size();
}
if (pendingIdleHandlerCount <= 0) {
    // No idle handlers to run.  Loop and wait some more.
    mBlocked = true;
    continue;
}
```

来源：CombinedDeliMessageQueue/MessageQueue.java · nextLegacy 的 idle 判断。pendingIdleHandlerCount 从 -1 开始；复制出当前 idler 列表后，退出队列锁，再执行各自的 queueIdle。执行后把本次计数设为 0、timeout 设为 0，回到循环先重查新消息，避免同一次 next 内反复调用这些 idler。比如队头是已到期屏障时，now < mMessages.when 不成立，不能因“没有可分派的同步消息”就推导它一定触发空闲回调。

### FrontOfQueue 会改变正常时间排序

sendMessageAtFrontOfQueue 使用特殊时间值 0，DeliQueue 再结合专门的头插序号处理。连续头插可能让原有工作长期排不到，应用不应把它当作通用提速方式。跨多个发送线程的同时间提交顺序要以实际提交的线性化与队列比较规则为准，不能用两个线程开始调用 API 的墙上时间推断严格先后。

## 3.10 文件描述符事件怎样回到 Java

### 同一 Native Looper 还能等待其他 fd

到这里见过的是“Java 消息 + eventfd 通知”。Native Looper 也能把 pipe、socket 等 fd 注册进 epoll；fd 就绪后，在目标线程的 Native pollOnce 内执行对应回调，再通过 JNI 进入 Java 的文件事件监听。

fd 模式使用公共 API：在 worker 线程的 MessageQueue 注册 pipe 读端，500 ms 后向 pipe 写入一个字节。监听对象和普通 Message.callback 是两种不同入口。

```
"$chapter3_adb" -s "$chapter3_serial" shell am force-stop com.example.handlerdemo
"$chapter3_adb" -s "$chapter3_serial" shell am start -W \
  -n com.example.handlerdemo/.MainActivity --es scenario fd
"$chapter3_adb" -s "$chapter3_serial" logcat -v threadtime -s 'HandlerDemo:I' '*:S'
```

预期 FD_REGISTERED 和 FD_READ 在 chapter3-fd 线程，FD_WRITE 在 main；FD_READ 得到 1 字节、数值 42。并发调度可能让 FD_READ 的日志早于写入函数返回后的 FD_WRITE 日志，这并不表示读到了尚未写入的数据。

这次要找三种事件：注册、写入、读取。以下来自 2026-10-19 的独立 fd 运行，PID=4098，main TID=4098，worker TID=4115：

```
uptime=265864 tid=4115 FD_REGISTERED
uptime=266366 tid=4115 FD_READ bytes=1 value=42
uptime=266367 tid=4098 FD_WRITE bytes=1
```

FD_REGISTERED 表示 worker 执行到了监听注册之后；FD_READ 里的 bytes=1 说明读到一个字节，value=42 对上主线程写入的数据。**读取仍在 worker TID=4115 上执行，但数据到来时，示例并没有显式用 worker.post 提交读取任务。** 这次回调从哪里进入？

还有一个看似反常的地方：READ 的日志比 WRITE 早 1 ms。demo 在 Os.write 返回后才 mark 写日志，接收方可能已先获得 CPU 并打印读取；先写入才可读的因果关系没有反转。不能按跨线程日志的显示先后推断系统调用的开始先后。

### 注册通过 JNI 进入 Native Looper.addFd

先回到示例：fileDescriptor 中的 worker.postDelayed 让注册 lambda 在 worker 执行；Looper.myQueue() 因而取得 worker 的 MessageQueue。传入的 fd 是 pipe[0] 的 Java FileDescriptor，events 是 EVENT_INPUT，listener 是读取字节并返回 0 的那份 lambda。完整代码在 3.14 的 MainActivity.java，下面沿公共入口追这些参数。

来源：MessageQueue.java · addOnFileDescriptorEventListener。以下为教学删节，省略空参数检查，保留实际分支与参数交接：

```
public void addOnFileDescriptorEventListener(@NonNull FileDescriptor fd,
        @OnFileDescriptorEventListener.Events int events,
        @NonNull OnFileDescriptorEventListener listener) {
    // 笔记删节：省略 fd、listener 的非空检查。
    if (sUseDeliQueue) {
        addOnFileDescriptorEventListenerDeliQueue(fd, events, listener);
    } else {
        addOnFileDescriptorEventListenerLegacy(fd, events, listener);
    }
}
```

Legacy 包装在 synchronized (this) 内调用 updateOnFileDescriptorEventListenerLocked；DeliQueue 包装使用 mFileDescriptorRecordsLock，再调用同一个更新方法。锁保护注册表更新，**listener 此时只是被登记，不会在注册函数中执行业务读取。**

该更新方法先用 final int fdNum = fd.getInt$(); 取得本进程数字 fd，再按 fdNum 查询已有 FileDescriptorRecord。对本例第一次、非零事件注册，执行下面的连续源码；外层条件为 events != 0，且 record == null：

```
events |= OnFileDescriptorEventListener.EVENT_ERROR;
if (record == null) {
    if (mFileDescriptorRecords == null) {
        mFileDescriptorRecords = new SparseArray<FileDescriptorRecord>();
    }
    record = new FileDescriptorRecord(fd, events, listener);
    mFileDescriptorRecords.put(fdNum, record);
}
```

来源：MessageQueue.java · updateOnFileDescriptorEventListenerLocked 的新建分支。这份记录保存原 Java fd、事件集合和 listener；已存在记录的另一分支更新 listener、events 与序号。随后仍在更新方法中调用 setFileDescriptorEvents(fdNum, events)，把数字 fd 和事件交向 Native。移除监听则以 events=0 清理记录并更新 Native 注册。

来源：MessageQueue.java · setFileDescriptorEvents，连续源码节选：

```
private void setFileDescriptorEvents(int fdNum, int events) {
    if (sUseDeliQueue) {
        if (incrementMptrRefs()) {
            try {
                nativeSetFileDescriptorEvents(mPtr, fdNum, events);
            } finally {
                decrementMptrRefs();
            }
        }
    } else {
        nativeSetFileDescriptorEvents(mPtr, fdNum, events);
    }
}
```

DeliQueue 使用与 concurrentWake 相同的 mPtr 访问保护。JNI 接到三个值：NativeMessageQueue 的地址表示、本进程数字 fd、关注事件集合；它还原对象并调用 Native 方法：

来源：android_os_MessageQueue.cpp · android_os_MessageQueue_nativeSetFileDescriptorEvents，连续源码节选：

```
static void android_os_MessageQueue_nativeSetFileDescriptorEvents(JNIEnv* env, jclass clazz,
        jlong ptr, jint fd, jint events) {
    NativeMessageQueue* nativeMessageQueue = reinterpret_cast<NativeMessageQueue*>(ptr);
    nativeMessageQueue->setFileDescriptorEvents(fd, events);
}
```

Java 的 listener 引用仍留在 FileDescriptorRecord，JNI 没有把它变成一条普通 Message。NativeMessageQueue::setFileDescriptorEvents 再把事件映射为 Native Looper 的 looperEvents，完成下面的注册：

来源：android_os_MessageQueue.cpp · void NativeMessageQueue::setFileDescriptorEvents(。以下为该函数内的连续原文摘录。

```
mLooper->addFd(fd, Looper::POLL_CALLBACK, looperEvents,
        sp<WeakLooperCallback>::make(this),
        reinterpret_cast<void*>(events));
```

这里用 POLL_CALLBACK 和 WeakLooperCallback，Native Looper 保存请求并维护 epoll 注册。返回链和普通 Java Message 有一个关键区别：**fd 回调可在 nativePollOnce 尚未返回时执行。**

![从Java监听登记与Native注册，经pipe可读到Java回调，再按事件集合更新或取消](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_13.png)

这张图从 Java 注册记录开始，依次展示数字 fd 的传递、Native 注册、pipe 就绪和原 listener 的调用，再根据返回的事件集合更新或取消监听。应用仍须独立负责关闭 fd。pipe 属于 Kernel 文件子系统，不是物理设备驱动。

### Native Looper 怎样调用注册的回调

pollInner 收集就绪事件后，在回调模式的响应处理中调用登记的 LooperCallback：

来源：Looper.cpp · int Looper::pollInner(int timeoutMillis)。以下为该函数内的连续原文摘录。

```
int callbackResult = response.request.callback->handleEvent(fd, events, data);
if (callbackResult == 0) {
    std::scoped_lock _l(mLock);
    removeSequenceNumberLocked(response.seq);
}
```

**这里先进入 WeakLooperCallback，它保存的是 NativeMessageQueue 的弱引用。** 实际交接在下面：

来源：android_os_MessageQueue.cpp · int NativeMessageQueue::WeakLooperCallback::handleEvent(int fd, int events, void* data)。以下为该函数内的连续原文摘录。

```
int NativeMessageQueue::WeakLooperCallback::handleEvent(int fd, int events, void* data) {
    sp<LooperCallback> callback = mCallback.promote();
    if (callback != nullptr) {
        return callback->handleEvent(fd, events, data);
    }
    return 0;
}
```

promote 成功取得本轮调用期间的强引用，再调用 NativeMessageQueue.handleEvent；对象已不存在时返回 0。Native Looper 会移除返回 0 的对应注册，下面继续看有效对象怎样回到 Java。

### Native 回调调用 Java dispatchEvents

NativeMessageQueue::handleEvent 把 Native 事件转换后，利用本轮 pollOnce 的上下文回到 Java：

来源：android_os_MessageQueue.cpp · int NativeMessageQueue::handleEvent(。以下为该函数内的连续原文摘录。

```
int oldWatchedEvents = reinterpret_cast<intptr_t>(data);
int newWatchedEvents = mPollEnv->CallIntMethod(mPollObj,
        gMessageQueueClassInfo.dispatchEvents, fd, events);
if (!newWatchedEvents) {
    return 0; // unregister the fd
}
if (newWatchedEvents != oldWatchedEvents) {
    setFileDescriptorEvents(fd, newWatchedEvents);
}
return 1;
```

这里的两个返回值不应混淆：Java listener 返回下一轮关注的事件集合；Native handleEvent 把 0 作为取消注册，把非零集合转换为保留注册的返回值 1，集合改变时先更新关注事件。

Java dispatchEvents 在检查当前注册记录后调用 listener，实际回调不持有注册记录的那把锁：

来源：MessageQueue.java · private int dispatchEvents(int fd, int events)。以下为该函数内的连续原文摘录。

```
int newWatchedEvents = listener.onFileDescriptorEvents(
        record.mDescriptor, events);
```

**返回 0 表示不再监听该 fd，非零表示接下来关注的事件集合。** 返回 0 不会自动关闭应用持有的 fd，关闭责任仍归拥有者。示例退出时先取消监听，再关闭 pipe 两端；真实程序还需处理非阻塞读写、一次事件中多份数据和错误事件。

fd listener 同样运行在这条 Looper 线程上；如果它迟迟不返回，后面的 Java 消息也会延迟。把普通消息和 fd 事件放进同一个循环，是统一处理入口，并没有获得额外的并行执行线程。

![收尾时关闭新的任务入口，并整理仍由自己持有的工作与资源](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_14.png)

## 3.11 停止循环并处理消息与对象生命周期

### quit 和 quitSafely 都不会中断正在执行的业务

HandlerThread 的 quit / quitSafely 委托给对应 Looper，再进入 MessageQueue.quit。两者都是请求结束循环，已经进入 Runnable 的 Java 代码仍要自行返回。

| 行为 | quit | quitSafely |
| --- | --- | --- |
| 正在执行的回调 | 不会被强制中断 | 不会被强制中断 |
| 等待中的普通已到期消息 | 丢弃 | 在正常分派条件允许时继续处理 |
| 尚未到期的消息 | 丢弃 | 丢弃，不等到未来时间 |
| 后续提交 | 队列拒绝 | 队列拒绝 |
| 同步屏障 | 不替应用修复屏障 | 也不自动让被屏障阻塞的同步消息变得可分派 |

DeliQueue 用退出哨兵保存截止时间：立即退出记为 0，安全退出记为当前 uptime；目标线程随后清理相应节点。

来源：MessageQueue.java · void quit(boolean safe)。以下为该函数内的连续原文摘录。

```
long ts = safe ? SystemClock.uptimeMillis() : 0;
if (mStack.pushQuitting(ts)) {
    if (incrementMptrRefs()) {
        try {
            nativeWake(mPtr);
        } finally {
            decrementMptrRefs();
        }
    }
}
```

这里先取得 Native 指针的引用计数保护，再在 finally 中释放。Legacy 则在锁内设置 mQuitting，并选择移除全部消息或未来消息，最后 nativeWake，让正在等待的线程重新检查退出状态。

**quitSafely 不保证所有成功提交的任务都执行。** Future 消息会被丢弃，与退出并发的提交也不能靠返回 true 获得业务完成保证。本基线的 DeliQueue.quit 还明确保留并发时间戳边界的 TODO，应依据自己的完成回调或任务协议判断完成。

### quit 模式怎样建立可比较的条件

当前任务先进入最多等待 5 秒的门闩，控制线程确认它已开始后，再提交已到期任务与未来任务，最后请求退出并释放门闩。超时或中断必须打印 INVALID 并将该轮判为无效；GATE_END 的 released 表示是否确由门闩释放，不能只凭最终执行集合判断退出策略。

2026-10-21 补齐门闩有效性检查后的示例尚未重跑设备实验，需按下述无超时判据重新验收。历史 quit 日志没有 released 字段，其 QUIT → GATE_END 顺序已核对，但不能代替修订版验收。

```
"$chapter3_adb" -s "$chapter3_serial" shell am force-stop com.example.handlerdemo
"$chapter3_adb" -s "$chapter3_serial" shell am start -W \
  -n com.example.handlerdemo/.MainActivity --es scenario quit
"$chapter3_adb" -s "$chapter3_serial" logcat -v threadtime -s 'HandlerDemo:I' '*:S'
```

先分别核对每组 GATE → QUIT requested=true、afterAccepted=false → GATE_END released=true；due 的 POST 须 accepted=true，且没有 INVALID 或 ERROR。之后才检查 safe_due 在其 QUIT 后执行，immediate_due、safe_future、immediate_future 均不执行，两组 STOPPED alive=false。独立线程的日志可以交错，不要求两组全局固定先后。控制线程发现门闩失效会中止，提前中止仍请求线程退出；检查之后才发生的超时也必须凭 INVALID 排除。

主 Looper 不允许退出。应用自己的线程需要明确结束策略：移除不再需要的工作、取消监听、关闭持有资源，再请求退出。需要等待线程结束时，在合适的工作线程 join，避免主线程等待一个仍需主线程协作的任务造成死锁。

先看 2026-10-20 历史日志中 safe 这一组（PID=2832；控制线程 TID=2852、worker TID=2851）。这份历史代码尚未增加 released 字段，不能当作当前门闩修订版的设备验收：

```
uptime=374008 tid=2851 GATE safe
uptime=374008 tid=2852 POST safe_due due=374008 accepted=true
uptime=374008 tid=2852 POST safe_future due=379008 accepted=true
uptime=374013 tid=2852 QUIT safe requested=true afterAccepted=false
uptime=374013 tid=2851 GATE_END safe
uptime=374013 tid=2851 RUN safe_due due=374008 late=5
uptime=374014 tid=2852 STOPPED safe alive=false
```

POST 两条都 accepted=true，但只有 safe_due 执行；QUIT 的 requested=true 表示 HandlerThread 此次退出请求返回 true，afterAccepted=false 表示紧接着试投的新任务被拒绝，**不是说退出前提交的 future 已经运行**。GATE_END 在 QUIT 之后，说明这次先请求退出，再让当前回调返回；STOPPED alive=false 则由控制线程 join 后读取，确认当时该 worker 已停止。

同轮 immediate 组的 GATE_END 后没有 RUN immediate_due，两组 future 都未执行。这是为什么“队列接受”不能等同“以后一定执行”的直接例子；缺少 RUN 还要结合整轮日志、退出顺序与 STOPPED，不能只截一段日志便认定任务已丢弃。

### 移除消息不能取消已经开始的回调

removeCallbacks 要传原来那个 Runnable 对象，重新创建一个内容相同的 lambda 并不是同一引用。removeCallbacksAndMessages(null) 会移除这个 Handler 的待处理工作，不是把所有共用 Looper 的 Handler 一起清空。

已经开始执行的任务需要自行检查取消状态或使用协作式取消。MessageQueue、Message、Runnable、Handler.Callback、obj 等都可能持有 Activity 或其他对象引用；超长延迟、忘记停止线程和忘记移除监听会延长它们的生命周期。静态 Handler 只能改变一部分引用关系，并不能替代整体的取消与清理。

### 清理必须同时阻止后续投递

只调用一次 removeCallbacksAndMessages 不能阻止其他线程随后重新 post。示例通过生命周期锁把“检查 destroyed 并投递”与“设置 destroyed 并移除”串行化；所有面向主线程的业务投递都经过 postToMain。先看这两个入口怎样使用同一把锁。

**MainActivity.java · postToMain()，完整方法；main 是绑定主 Looper 的 Handler。**

```
private boolean postToMain(Runnable task, long delayMillis) {
    synchronized (lifecycleLock) {
        if (destroyed) return false;
        return main.postDelayed(() -> {
            synchronized (lifecycleLock) {
                if (destroyed) return;
            }
            task.run();
        }, delayMillis);
    }
}
```

下面是 onDestroy 的入口片段；后续清理其他 Handler、fd 与工作线程的代码仍在 3.14 的完整方法中。

**同一文件 · onDestroy() 内的连续节选。**

```
synchronized (lifecycleLock) {
    destroyed = true;
    main.removeCallbacksAndMessages(null);
}
```

若 worker 先拿到 lifecycleLock，投递先完成，随后 onDestroy 在同一把锁内设置状态并移除待处理工作；若 onDestroy 先拿到锁，后来的 postToMain 发现 destroyed 为 true，便在调用 Handler 之前返回 false。进入 main.postDelayed 后返回的 false，才是 Handler 队列拒绝提交的结果。

已接受的包装回调在调用 task.run 前还会复查状态。**task.run 位于锁外；本例中，回调和 onDestroy 都在主线程执行，因此 onDestroy 不会并发插入复查与 task.run 之间。** 这个前提不能推广到任意线程执行 task.run 的实现。

**先关闭新投递入口，再移除待处理任务；正在执行的工作允许自行返回，资源清理排在资源所属线程上。** fd 模式把取消监听、关闭 pipe 的清理任务投到同一 worker，再请求 quitSafely，避免主线程直接关闭一个正在被 worker 使用的 fd。这里的顺序依赖示例对该线程退出的统一管理；扩展程序时还需处理清理任务提交失败等情况。

用下面的实验放大“worker 已开始注册，但尚未向主线程投递写入”的窗口：

```
"$chapter3_adb" -s "$chapter3_serial" shell am force-stop com.example.handlerdemo
"$chapter3_adb" -s "$chapter3_serial" shell am start -W \
  -n com.example.handlerdemo/.MainActivity --es scenario fd \
  --ei fd_registration_pause_ms 1200 --ei finish_after_ms 300
"$chapter3_adb" -s "$chapter3_serial" logcat -v threadtime -s 'HandlerDemo:I' '*:S'
```

这两个 extra 只用于实验：worker 在注册后暂停，Activity 先自动 finish。finish 请求与 onDestroy 之间可能存在退出动画和生命周期调度延迟，必须按实际日志确认顺序。有效的一轮应先出现 FD_REGISTERED，再出现 DESTROY，之后 FD_WRITE_SCHEDULED accepted=false、FD_CLEANED，且没有 FD_WRITE / FD_WRITE_EXCEPTION。若设备调度没有形成这个顺序，不能把该轮当作竞态窗口已经覆盖。比较注册前退出时，把 fd_registration_pause_ms 换成 fd_registration_delay_ms，让注册任务延迟入队；比较等待写入或读完后的退出时，去掉注册暂停，并调整 finish_after_ms。各窗口都以 FD_REGISTERED、FD_READ、DESTROY 的实际顺序判断，不能只凭传入的毫秒数认定覆盖。

在 2026-10-20 形成该窗口的一轮中，PID=3060，main TID=3060、worker TID=3077；从原日志保留四个事件：

```
uptime=388684 tid=3077 FD_REGISTERED
uptime=389086 tid=3060 DESTROY
uptime=389885 tid=3077 FD_WRITE_SCHEDULED accepted=false
uptime=389885 tid=3077 FD_CLEANED
```

DESTROY 说明 onDestroy 已设置 destroyed、移除待处理工作并请求收尾；之后 worker 尝试安排延迟写入，postToMain 发现 destroyed 而返回 false，所以 FD_WRITE_SCHEDULED accepted=false。**这里拒绝的是应用生命周期入口，不是 Handler 队列因为 quit 才拒绝提交。** 随后 worker 执行 fdCleanup，移除监听并关闭 pipe，才打印 FD_CLEANED。

这里的 accepted=false 与 quit 实验的 afterAccepted=false，发生位置和原因都不同。3.14 完整 MainActivity 中 postToMain 的状态检查和 onDestroy 的相同 lifecycleLock，正是阅读这个窗口时应对照的两段；资源清理本体在 fileDescriptor 的 fdCleanup 里。

### quit 怎样接到 Native 对象释放

quit 是退出请求，最终由目标线程的 next 发现退出并执行 dispose，然后返回 null，使 loopOnce 返回 false、loop 正常结束。dispose 清除 Java 持有的 Native 地址：

在本基线的 DeliQueue 分支，nextDeliQueue 发现 mWorkerShouldQuit 后，会先调用 setMptrTeardownAndWaitForRefsToDrop，再 dispose。它阻止新的受保护 mPtr 使用并等待已有访问结束，接住前面 concurrentWake 和 fd 注册的 incrementMptrRefs / decrementMptrRefs；因此不能把发出 quit 请求画成立刻释放 Native 地址。Legacy 通过自己的队列锁和退出状态协调这段访问。

来源：MessageQueue.java · private void dispose()。以下为该函数内的连续原文摘录。

```
private void dispose() {
    if (mPtr != 0) {
        nativeDestroy(mPtr);
        mPtr = 0;
    }
}
```

JNI 的 nativeDestroy 释放 nativeInit 时取得的强引用：

来源：android_os_MessageQueue.cpp · static void android_os_MessageQueue_nativeDestroy(。以下为该函数内的连续原文摘录。

```
static void android_os_MessageQueue_nativeDestroy(JNIEnv* env, jclass clazz, jlong ptr) {
    NativeMessageQueue* nativeMessageQueue = reinterpret_cast<NativeMessageQueue*>(ptr);
    nativeMessageQueue->decStrong(env);
}
```

**mPtr 置零表示 Java MessageQueue 不再通过这个地址访问 NativeMessageQueue。** NativeMessageQueue 内部持有的 sp<Looper> 会随其析构释放，但 Native Looper 还有另一条持有关系：线程局部变量。

来源：Looper.cpp · void Looper::setForThread(const sp<Looper>& looper)。以下为该函数内的连续原文摘录。

```
void Looper::setForThread(const sp<Looper>& looper) {
    gThreadLocalLooper = looper;
}
```

本文件的 gThreadLocalLooper 声明为 thread_local sp<Looper>。通常在线程退出、线程局部强引用释放后，Native Looper 才有机会失去最后一个强引用；若还有其他持有者，还要等它们释放。其 mEpollFd、mWakeEventFd 是 unique_fd 成员，随对象销毁关闭。因此不能把 quit、nativeDestroy、线程退出与 fd 关闭当成同一个时刻。Native Looper 字段声明

![停止新投递、清消息与fd监听、退出循环，以及Native最后引用释放的资源责任](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_15.png)

沿图分别检查应用任务、fd 监听与循环对象的责任：取消监听不等于关闭 fd，loop 返回也不等于 Native Looper 的最后引用已释放。Java 对象何时被 GC、其他 Native 持有者何时释放，仍取决于各自的持有关系。

### 回调抛出异常后还会继续循环吗

普通 Message 的业务回调若抛出未捕获异常，loopOnce 的异常分支会记录 observer 通知并继续抛出：

来源：Looper.java · private static boolean loopOnce(。以下为教学删节，注释标明省略位置；只展示本段讨论的分支。

```
// 笔记删节：只展示 catch 分支，省略其后的 finally。
catch (Exception exception) {
    if (observer != null) {
        observer.dispatchingThrewException(token, msg, exception);
    }
    throw exception;
}
```

**Looper 不会自动吞掉业务异常并处理下一条消息。** 异常会沿 loopOnce、loop、HandlerThread.run 向外传播；Error 也不会被这个 catch(Exception) 吞掉。线程若因此终止，队列中尚未执行的工作就失去消费者。

在普通 Android 应用的默认未捕获异常处理下，即使异常发生在工作线程，也会报告崩溃并终止应用进程；不能承诺只结束这个 HandlerThread。业务上可以恢复的错误应在明确的任务边界处理，回调完成与失败通过自己的协议通知，不用 post 的 true 充当成功结果。RuntimeInit 默认异常处理

### 用症状定位问题

| 症状 | 首先检查 | 对应机制 |
| --- | --- | --- |
| 创建 Handler 报没有 Looper | 是否用了隐式构造；目标线程是否 prepare | 明确传 Looper，或使用已启动的 HandlerThread |
| post 返回 true 但没执行 | loop 是否运行；是否取消或退出；线程是否因异常结束；有无屏障和慢回调 | 提交成功不等于业务完成 |
| postDelayed 经常晚很多 | 同队列回调耗时、锁等待、CPU 调度、休眠 | when 只给最早可执行时间 |
| async Handler 仍然被慢任务挡住 | 慢任务是否已经在同一 Looper 中执行 | asynchronous 只影响屏障选择 |
| Native 栈停在 nativePollOnce | 结合当时队列、主线程业务和调度 Trace | 等待本身可以是正常空闲，单个栈不能解释此前的卡顿 |
| FD listener 反复触发或读操作卡住 | 是否读尽必要数据、使用合适的非阻塞方式并处理返回事件集合 | fd 就绪不等于任意长度读写都会立即完成 |

## 3.12 用日志和 Perfetto 验证机制

本节的设备数据与 APK 身份对应 2026-10-19、2026-10-20 的历史实验版本；2026-10-21 的 quit 门闩修订未重跑设备实验。下文将操作预期与历史观察分开，不把旧日志当作修订版的运行结果。

### 先按可观察判据运行四组实验

3.3、3.10、3.11 已给出 normal、fd、quit 的运行指令。block 的命令只需改变 scenario：

```
"$chapter3_adb" -s "$chapter3_serial" shell am force-stop com.example.handlerdemo
"$chapter3_adb" -s "$chapter3_serial" shell am start -W \
  -n com.example.handlerdemo/.MainActivity --es scenario block
"$chapter3_adb" -s "$chapter3_serial" logcat -v threadtime -s 'HandlerDemo:I' '*:S'
```

重点看 RUN deadline 的 late 字段，再看 MAIN remains responsive 的 TID。若主线程日志也晚很多，先检查设备负载和启动阶段，不把每一轮波动都归因于目标消息队列。

### 在可调试设备上对照 DeliQueue

这一步只用于本基线的可调试示例和支持相应变更的系统。先观察默认 normal 日志中的 QUEUE 实现名称，再开启该包的兼容性变更，重新启动：

```
"$chapter3_adb" -s "$chapter3_serial" shell am compat enable \
  421623328 com.example.handlerdemo
"$chapter3_adb" -s "$chapter3_serial" shell am force-stop com.example.handlerdemo
"$chapter3_adb" -s "$chapter3_serial" shell am start -W \
  -n com.example.handlerdemo/.MainActivity --es scenario normal
"$chapter3_adb" -s "$chapter3_serial" logcat -v threadtime -s 'HandlerDemo:I' '*:S'
```

变更编号来自本版 MessageQueue 的 USE_NEW_MESSAGEQUEUE。预期支持该分支的设备在 dump 中显示 DeliQueue，normal 的分派与顺序仍成立。命令被拒绝、变更不存在或日志未切换时，保留原结果并检查版本，不把“命令写了 enable”当成分支确实变化。

完成后恢复该包的默认兼容性策略：

```
"$chapter3_adb" -s "$chapter3_serial" shell am compat reset \
  421623328 com.example.handlerdemo
"$chapter3_adb" -s "$chapter3_serial" shell am force-stop com.example.handlerdemo
```

reset 移除本次覆盖，重新由系统默认策略决定；它不是强行永久禁用 DeliQueue。不要修改共享设备上的全局 flag 来完成这个包级实验。

### 采集有自定义区间的 Trace

示例用公开 Trace.beginSection 标记 long、deadline、earlier、future 与 fdCallback。配套配置开启应用 Trace 与 sched 事件，采集十秒。下面通过标准输入传配置，避免 Perfetto 进程无法读取 /data/local/tmp 下配置文件的权限问题。

```
chapter3_trace=/data/misc/perfetto-traces/chapter3-handler.perfetto-trace
"$chapter3_adb" -s "$chapter3_serial" shell perfetto --txt -c - \
  -o "$chapter3_trace" \
  < "$chapter3_notes/示例/追踪配置/第三章Handler.pbtxt" \
  > "$chapter3_run/perfetto.log" 2>&1 &
chapter3_trace_pid=$!
sleep 1
"$chapter3_adb" -s "$chapter3_serial" shell am force-stop com.example.handlerdemo
"$chapter3_adb" -s "$chapter3_serial" shell am start -W \
  -n com.example.handlerdemo/.MainActivity --es scenario block
wait "$chapter3_trace_pid"
"$chapter3_adb" -s "$chapter3_serial" pull "$chapter3_trace" \
  "$chapter3_run/chapter3-handler.perfetto-trace"
```

预期采集命令成功退出并得到非空 Trace。失败时先读 perfetto.log，检查设备是否提供相应数据源、应用是否为可调试版本，以及远端输出目录是否允许使用。配置中的应用名必须与 manifest 包名一致。Perfetto 命令行采集说明

用 Perfetto UI 打开文件，找到进程与 chapter3-block 线程：

1. 先看 Chapter3/long 的起止区间，确认 deadline 没有插进尚未结束的 long 中。

2. 再看同一线程的调度轨道，区分回调区间、实际在 CPU 上 Running、处于等待和等待 CPU 的时间。

3. 对照日志中的 due 与 late，解释“到期”和“开始执行”的区别。

**Trace 区间持续 1100 ms 不等于占用 CPU 1100 ms。** 本示例的慢回调用 sleep，区间内大部分时间可以是等待；消息循环被占住与 CPU 忙碌是不同维度。

如需命令行查询，工程的 Perfetto 工具可解析相同文件，首次使用可能下载官方预编译解析器：

```
python3 "$chapter3_top/external/perfetto/tools/trace_processor" \
  "$chapter3_run/chapter3-handler.perfetto-trace" \
  -q "$chapter3_notes/示例/追踪配置/提取消息区间.sql"
```

### 怎样验证等待中的线程被这次提交唤醒

仅看到 earlier 比 future 先执行，不能证明提交时 worker 正在睡眠。复用上面的采集步骤，把 scenario 改为 normal，并把远端与本地 Trace 文件名都改为 chapter3-normal.perfetto-trace。示例在主线程投递 earlier 的外围标记 Chapter3/sendEarlier，便于缩小关联范围。

打开这份 Trace 后，依次检查：worker 在提交前是否处于 Sleeping；提交区间内是否有主线程唤醒该 worker 的 sched_waking；worker 随后何时获得 CPU、何时进入 Chapter3/earlier。没有记录到这些事件时，保留“本轮不足以确认”的结论，不能用消息顺序代替等待证据。

配套 SQL 同时检查线程、进程、唤醒者、提交区间和前一段睡眠状态：

```
python3 "$chapter3_top/external/perfetto/tools/trace_processor" \
  "$chapter3_run/chapter3-normal.perfetto-trace" \
  -q "$chapter3_notes/示例/追踪配置/提取唤醒调度.sql"
```

2026-10-20 的补充采集中，主线程 TID=3206、worker TID=3222；worker 唤醒前连续睡眠 389.764 ms，提交区间内由主线程唤醒，等待 CPU 约 23.028 μs，唤醒到进入 earlier 回调约 107.246 μs。对应的查询方法就在本节，原始 Trace 与日志作为本章历史附件保留。

**这里关联的是等待、唤醒者与执行时机。** 调度事件没有直接展示 eventfd_write 或 ep_poll_callback 的函数栈；这些具体函数仍依据固定源码解释，不把调度相关性扩大成逐函数实测。

### 历史设备观察与证据

2026-10-19 使用独立 userdata 的 SDK Emulator 执行示例。默认分支、DeliQueue 对照、延迟、退出和 fd 回调的具体日志与 Trace 分析保存在第三章实测记录。下面只摘出该轮支撑理解的结论。2026-10-20 修订示例后的回归另见补充实测，包含四种退出窗口与 DeliQueue 对照：

| 场景 | 2026-10-19 历史观察 |
| --- | --- |
| 默认队列 | dump 显示 Legacy；normal 的 PID 为 3954，主线程 TID=3954，worker TID=3970 |
| normal 顺序 | earlier 比 future 先执行；两者分别比自己的 due 晚 3 ms、1 ms；结果随后回到主线程 |
| 分派优先级 | RUNNABLE 独立执行；what=10 被 Callback 消费；what=20 继续进入 handleMessage |
| block | deadline 比 due 晚 907 ms；主线程在 long 尚未结束时打印响应日志 |
| DeliQueue 对照 | 开启包级变更后 dump 显示 DeliQueue；分派、earlier 顺序与主线程回传仍成立；block 的 deadline 晚 902 ms；已 reset 恢复 |
| quit 对照 | 只有 safe_due 执行；两组未来任务与 immediate_due 均未执行；退出后提交被拒绝，两个工作线程都停止 |
| fd 回调 | PID=4098，监听回调在 TID=4115 读取 1 字节、数值 42；写入日志在主线程 |
| Trace | PID=4009、TID=4026；long 区间 1106.260 ms，deadline 区间 0.021 ms，后者在 long 结束之后 |

这些结果说明历史示例在该设备上的可观察行为。本文保留该轮数据，没有将其记作本轮设备测试。用户空间日志和应用 Trace 没有逐条证明 eventfd_write、ep_poll_callback 等 Kernel 函数的实际执行；该部分依据匹配版本源码阅读。屏障注入、多发送者高压力、深度睡眠和异常退出等场景不在上述历史设备实验范围。

![从2026-10-19历史Perfetto Trace提取的回调区间：long持续约1106ms，deadline在其后执行，区间内大部分时间为睡眠](Android源码通关录03：Handler、Looper_与_MessageQueue——一条消息如何入队、唤醒并执行_img_16.png)

图根据 2026-10-19 Trace 的 slice 与 thread_state 查询重绘，不是 Perfetto UI 截图；横轴以 long 区间开始为 0，底部数字是同一区间内的调度状态累计值。deadline 区间仅 0.021 ms，图中用竖线标出位置。

完成后可停止应用，保留实验材料；不再需要示例时卸载：

```
"$chapter3_adb" -s "$chapter3_serial" shell am force-stop com.example.handlerdemo
"$chapter3_adb" -s "$chapter3_serial" uninstall com.example.handlerdemo
```

## 3.13 回顾、自测与源码速查

### 用一条消息重新串起来

发送线程通过 Handler 选择目标 Looper，把 Runnable 放进 Message.callback，设定 target 与 uptime 时间。选定的 MessageQueue 实现发布消息并协调等待状态，必要时由 nativeWake 写 eventfd。Kernel 把可读事件交给 epoll，唤醒等待任务，调度器给目标线程执行机会。Native pollOnce 返回后，Java next 再选择可执行消息；Looper 根据 target 进入 Handler 分派，最后执行 Runnable 或 handleMessage。

目标线程一次处理一个回调。长任务、屏障、退出、调度和休眠都可能改变可观察时间。文件描述符监听还有独立的回调入口，它可在 Native pollOnce 内通过 JNI 进入 Java；消息内容和唤醒通知分别由不同结构承载。回看开篇的纸条与铃声，便能分清这两条路径：工作保存在 Java 对象中，eventfd 只承载通知；等待线程获得执行机会后，仍要重新检查队列。

### 自测题与参考答案

可先自行回答，再对照每题下方的答案。题目覆盖概念、条件推演和实际操作。

**1. 在工作线程创建绑定主 Looper 的 Handler，回调在哪里执行？**

在主 Looper 所在线程执行。创建位置不改变显式指定的 Looper；发送线程仅负责提交。见 3.1、3.4。

**2. Java 的 Message 和 Runnable 会经过 eventfd 传到另一个进程吗？**

本章是同一进程内共享队列。eventfd 保存唤醒计数，Java 工作仍在进程内存；Handler 本身没有跨进程能力。见 3.1、3.7。

**3. 为什么同一 Looper 的异步 Handler 仍会被一个长回调拖慢？**

asynchronous 影响同步屏障选择，不能抢占已经开始的回调。执行仍由同一线程串行完成。用 block 模式可观察非抢占行为。见 3.9。

**4. 目标线程准备等待时，恰好有新消息，怎样避免漏掉？**

Legacy 通过锁与 mBlocked 协调发布和等待；DeliQueue 用原子等待状态把活跃计数与截止时间切换。如果状态被发送者改变，消费者的 CAS 失败后重查；已进入等待则按条件唤醒。见 3.6。

**5. 队列为空时，nativePollOnce 的 timeout 一定是 -1 吗？**

不一定。本基线 Legacy 使用 -1，DeliQueue 空候选路径使用 600_000_000 ms 的长超时。还要考虑本轮是否处理 idle、退出与 Native 事件。见 3.7。

**6. Runnable、Handler.Callback 和 handleMessage 会依次全部执行吗？**

不会。先判断 Message.callback；没有 Runnable 时才问 Handler.Callback，后者返回 false 才执行 handleMessage。运行 normal 观察 what=10 与 what=20 的区别。见 3.8。

**7. 300 ms 后到期的消息，为什么可能晚约 900 ms？**

同线程在约 100 ms 时开始一个 1100 ms 回调，约 1200 ms 才重新取消息。300 ms 只是最早可执行时间，差额再包含运行与调度开销。见 3.9、3.12。

**8. quitSafely 会等待五秒后的消息执行完吗？**

不会。它保留退出截止时间已到期、且可正常分派的工作，丢弃未来工作，也不会强制中断当前回调。运行 quit 对照 safe_due 和 safe_future。见 3.11。

**9. 文件事件回调与普通 Message.callback 的入口有什么不同？**

fd listener 可以由 Native Looper 在 pollOnce 内经 JNI 调用 Java dispatchEvents，再调用监听器；普通消息要返回 Java next 取出后由 Handler 分派。见 3.10。

**10. 看到 nativePollOnce 栈或 1100 ms 的 Trace 区间，就能认定 CPU 卡死吗？**

不能。前者可能是正常空闲等待，后者可能包含 sleep 或锁等待。需要结合队列工作、调度轨道和此前事件，区分区间耗时、CPU 运行时间与消息排队时间。见 3.7、3.12。

### 按问题定位源码

| 想查的问题 | 文件与符号 |
| --- | --- |
| 目标线程如何确定 | Handler 的显式 Looper 构造、enqueueMessage |
| Runnable 如何保存与分派 | Handler.getPostMessage、dispatchMessageImpl、handleCallback |
| 当前线程如何建立循环 | Looper.prepare、构造函数、loop / loopOnce；HandlerThread.run |
| 传统入队与等待 | CombinedDeliMessageQueue 的 enqueueMessageLegacy、nextLegacy |
| 新版并发提交与选取 | enqueueMessageUnchecked、nextMessage；MessageStack、MessageHeap、WaitState |
| Java 与 Native 地址对应 | MessageQueue 构造；android_os_MessageQueue_nativeInit / nativePollOnce / nativeWake |
| fd 等待与通知 | Native Looper.rebuildEpollLocked、pollInner、wake、awoken、addFd |
| libc 到系统调用 | Bionic sys_epoll.cpp 的 epoll_wait、epoll_pwait64 |
| Kernel 等待和唤醒 | eventpoll.c 的 ep_poll、ep_poll_callback；eventfd.c 的 eventfd_write；调度器 try_to_wake_up |
| 文件事件如何回到 Java | NativeMessageQueue.handleEvent；MessageQueue.dispatchEvents |
| 退出与对象清理 | MessageQueue.quit / dispose；JNI nativeDestroy；Native Looper 线程局部引用与 unique_fd；Message.recycleUnchecked |

### 固定源码基线

| Git 项目 | 本文使用的提交 | 主要范围 |
| --- | --- | --- |
| frameworks/base | 94b4c163b7dfe5ce3607f7bb8456f9573f7de57d | Java API、队列各分支、JNI、Framework 使用点 |
| libcore | 4ebfb391ee0109d16abe6e2bc965724b940928c5 | Thread.threadLocals 与普通 ThreadLocal 的 set/get |
| system/core | 545d2487e38192a2ce25040897ced877cf6b4f53 | Native Looper |
| bionic | 06356e41c5ed7b12220b24c05ba4fdb873b126a7 | epoll libc 包装 |
| build/release | c85f4aebe46714235599a9bd6430a0fe30c6e8d5 | MessageQueue release 选择 |
| kernel/common | ccafb60de224d35a8bc14de33e1cd47caaaa786b | eventfd、eventpoll、调度器阅读基线 |

Framework 代码采用 Apache 许可，Kernel 采用对应仓库许可。本文源码摘要保留固定提交和函数定位；外层锁、分支、错误处理及教学删节在相邻文字或注释中说明。Kernel 阅读基线为固定公开提交，不表示当前工作区已下载完整 Kernel 源码。

## 3.14 同文附录：完整示例与跟做文件

### 在本地保存跟做文件

3.3 使用的工程路径来自 3.2 的 chapter3_notes。已有本章配套目录时直接使用；只有文章时，在同一个 Host Bash 终端先创建下面的目录，再把各代码块保存为相应文件。源码根目录 chapter3_top、Host 工具和设备选择仍按 3.2 设置，不需要下载不明来源的 APK。

```
mkdir -p "$chapter3_notes/示例/Chapter3HandlerDemo/src/com/example/handlerdemo"
mkdir -p "$chapter3_notes/示例/追踪配置"
```

| 本文完整内容 | 保存到 chapter3_notes 下的相对位置 |
| --- | --- |
| Android.bp | 示例/Chapter3HandlerDemo/Android.bp.example |
| AndroidManifest.xml | 示例/Chapter3HandlerDemo/AndroidManifest.xml |
| MainActivity.java | 示例/Chapter3HandlerDemo/src/com/example/handlerdemo/MainActivity.java |
| 构建示例APK.py | 示例/构建示例APK.py |
| 第三章Handler.pbtxt | 示例/追踪配置/第三章Handler.pbtxt |
| 提取消息区间.sql | 示例/追踪配置/提取消息区间.sql |
| 提取唤醒调度.sql | 示例/追踪配置/提取唤醒调度.sql |

保存后回到 3.3 构建并安装，再按各节给出的命令运行。Android.bp 在知识库中保存为模板名，是为避免重复声明 Soong 模块；采用 Soong 路径时再复制成 Android.bp。独立构建脚本不读取该模板。

### 完整工程文件：构建声明、manifest 与 MainActivity

以下文件对应 3.3 的同一个 Demo。normal、block、quit、fd 共用 MainActivity；3.4～3.11 就近摘录其中的动作，完整文件用于建立工程和对照清理逻辑。

#### Android.bp

```
android_app {
    name: "Chapter3HandlerDemo",
    manifest: "AndroidManifest.xml",
    srcs: ["src/**/*.java"],
    sdk_version: "current",
    min_sdk_version: "28",
    certificate: "testkey",
    optimize: { enabled: false },
}
```

#### AndroidManifest.xml

```
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.handlerdemo">
    <uses-sdk android:minSdkVersion="28" />
    <application android:label="Handler Demo" android:debuggable="true"
        android:theme="@android:style/Theme.Material.Light.NoActionBar">
        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

#### MainActivity.java

**完整 MainActivity.java，包含四组实验与退出清理**

```
package com.example.handlerdemo;

import android.app.Activity;
import android.os.Bundle;
import android.os.Handler;
import android.os.HandlerThread;
import android.os.Looper;
import android.os.Message;
import android.os.MessageQueue;
import android.os.ParcelFileDescriptor;
import android.os.Process;
import android.os.SystemClock;
import android.os.Trace;
import android.system.Os;
import android.util.Log;
import android.widget.Button;
import android.widget.LinearLayout;
import android.widget.TextView;

import java.util.ArrayList;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicBoolean;

public final class MainActivity extends Activity {
    private static final String TAG = "HandlerDemo";
    private final Handler main = new Handler(Looper.getMainLooper());
    private final ArrayList<HandlerThread> threads = new ArrayList<>();
    private final ArrayList<Handler> handlers = new ArrayList<>();
    private final Object lifecycleLock = new Object();
    // Guarded by lifecycleLock. Only main executes the accepted callbacks.
    private boolean destroyed;
    private Handler fdHandler;
    private Runnable fdCleanup;

    private boolean postToMain(Runnable task, long delayMillis) {
        synchronized (lifecycleLock) {
            if (destroyed) return false;
            return main.postDelayed(() -> {
                synchronized (lifecycleLock) {
                    if (destroyed) return;
                }
                task.run();
            }, delayMillis);
        }
    }

    private static void mark(String event) {
        Log.i(TAG, "uptime=" + SystemClock.uptimeMillis()
                + " pid=" + Process.myPid() + " tid=" + Process.myTid()
                + " thread=" + Thread.currentThread().getName() + " " + event);
    }

    private Handler newWorker(String name) {
        HandlerThread thread = new HandlerThread(name);
        thread.start();
        Handler handler = new Handler(thread.getLooper());
        threads.add(thread);
        handlers.add(handler);
        return handler;
    }

    private static void postAt(Handler handler, String name, long due, long workMillis) {
        boolean accepted = handler.postAtTime(() -> {
            Trace.beginSection("Chapter3/" + name);
            try {
                mark("RUN " + name + " due=" + due
                        + " late=" + (SystemClock.uptimeMillis() - due));
                if (workMillis > 0) SystemClock.sleep(workMillis);
                mark("END " + name);
            } finally {
                Trace.endSection();
            }
        }, due);
        mark("POST " + name + " due=" + due + " accepted=" + accepted);
    }

    @Override public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        LinearLayout layout = new LinearLayout(this);
        layout.setOrientation(LinearLayout.VERTICAL);
        TextView hint = new TextView(this);
        hint.setText("查看 HandlerDemo 日志。每次选择前先退出并重新启动，避免实验相互影响。");
        layout.addView(hint);
        for (String scenario : new String[]{"normal", "block", "quit", "fd"}) {
            Button button = new Button(this);
            button.setText(scenario);
            button.setOnClickListener(view -> runScenario(scenario));
            layout.addView(button);
        }
        Button exit = new Button(this);
        exit.setText("结束实验并退出");
        exit.setOnClickListener(view -> finish());
        layout.addView(exit);
        setContentView(layout);
        String scenario = getIntent().getStringExtra("scenario");
        if (scenario != null) runScenario(scenario);
        int finishAfter = getIntent().getIntExtra("finish_after_ms", 0);
        if (finishAfter > 0) postToMain(this::finish, finishAfter);
    }

    private boolean started;

    private void runScenario(String scenario) {
        if (started) {
            mark("SKIP: exit and relaunch before another scenario");
            return;
        }
        started = true;
        mark("START " + scenario);
        switch (scenario) {
            case "normal": normal(); break;
            case "block": blocked(); break;
            case "quit": quitting(false); quitting(true); break;
            case "fd": fileDescriptor(); break;
            default: mark("UNKNOWN scenario");
        }
    }

    private void normal() {
        Handler worker = newWorker("chapter3-worker");
        Looper looper = worker.getLooper();
        worker.post(() -> {
            looper.dump(line -> mark("QUEUE " + line), "");
            Looper.myQueue().addIdleHandler(() -> {
                mark("IDLE");
                return false;
            });
        });
        Handler dispatch = new Handler(looper, msg -> {
            mark("CALLBACK what=" + msg.what);
            return msg.what == 10;
        }) {
            @Override public void handleMessage(Message msg) {
                mark("HANDLE what=" + msg.what);
            }
        };
        handlers.add(dispatch);
        dispatch.post(() -> mark("RUNNABLE"));
        dispatch.sendEmptyMessage(10);
        dispatch.sendEmptyMessage(20);
        long start = SystemClock.uptimeMillis();
        postAt(worker, "future", start + 1600, 0);
        postToMain(() -> {
            Trace.beginSection("Chapter3/sendEarlier");
            try {
                mark("SENDER earlier message");
                postAt(worker, "earlier", SystemClock.uptimeMillis(), 0);
            } finally {
                Trace.endSection();
            }
        }, 400);
        postToMain(() -> {
            worker.post(() -> {
                int result = 7 + 8;
                mark("WORKER result=" + result);
                postToMain(() -> mark("MAIN result=" + result), 0);
            });
        }, 1900);
    }

    private void blocked() {
        Handler worker = newWorker("chapter3-block");
        long start = SystemClock.uptimeMillis();
        postAt(worker, "long", start + 100, 1100);
        postAt(worker, "deadline", start + 300, 0);
        postToMain(() -> mark("MAIN remains responsive"), 500);
    }

    private void quitting(boolean safely) {
        String name = safely ? "safe" : "immediate";
        Handler worker = newWorker("chapter3-" + name);
        HandlerThread thread = threads.get(threads.size() - 1);
        CountDownLatch entered = new CountDownLatch(1);
        CountDownLatch release = new CountDownLatch(1);
        AtomicBoolean gateValid = new AtomicBoolean(true);
        worker.post(() -> {
            mark("GATE " + name);
            entered.countDown();
            boolean released = false;
            try {
                released = release.await(5, TimeUnit.SECONDS);
                if (!released) {
                    gateValid.set(false);
                    mark("INVALID gate timeout: " + name);
                }
            } catch (InterruptedException e) {
                gateValid.set(false);
                mark("INVALID gate interrupted: " + name);
                Thread.currentThread().interrupt();
            }
            mark("GATE_END " + name + " released=" + released);
        });
        new Thread(() -> {
            boolean quitRequested = false;
            try {
                if (!entered.await(3, TimeUnit.SECONDS)) {
                    gateValid.set(false);
                    mark("INVALID gate not entered: " + name);
                    return;
                }
                if (!gateValid.get()) {
                    mark("INVALID gate already expired: " + name);
                    return;
                }
                long now = SystemClock.uptimeMillis();
                postAt(worker, name + "_due", now, 0);
                postAt(worker, name + "_future", now + 5000, 0);
                quitRequested = safely ? thread.quitSafely() : thread.quit();
                boolean after = worker.post(() -> mark("ERROR after quit: " + name));
                mark("QUIT " + name + " requested=" + quitRequested
                        + " afterAccepted=" + after);
            } catch (InterruptedException e) {
                gateValid.set(false);
                mark("INVALID control interrupted: " + name);
                Thread.currentThread().interrupt();
            } finally {
                if (!quitRequested) thread.quit();
                release.countDown();
            }
            try {
                thread.join(3000);
                mark("STOPPED " + name + " alive=" + thread.isAlive());
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }, "chapter3-control-" + name).start();
    }

    private void fileDescriptor() {
        Handler worker = newWorker("chapter3-fd");
        int registrationPause = Math.max(0, Math.min(2000,
                getIntent().getIntExtra("fd_registration_pause_ms", 0)));
        int registrationDelay = Math.max(0, Math.min(2000,
                getIntent().getIntExtra("fd_registration_delay_ms", 0)));
        try {
            ParcelFileDescriptor[] pipe = ParcelFileDescriptor.createPipe();
            fdHandler = worker;
            fdCleanup = () -> {
                worker.getLooper().getQueue().removeOnFileDescriptorEventListener(
                        pipe[0].getFileDescriptor());
                for (ParcelFileDescriptor fd : pipe) {
                    try { fd.close(); } catch (Exception e) { mark("CLOSE " + e); }
                }
                mark("FD_CLEANED");
            };
            worker.postDelayed(() -> {
                MessageQueue queue = Looper.myQueue();
                queue.addOnFileDescriptorEventListener(pipe[0].getFileDescriptor(),
                        MessageQueue.OnFileDescriptorEventListener.EVENT_INPUT,
                        (fd, events) -> {
                            Trace.beginSection("Chapter3/fdCallback");
                            try {
                                if ((events & MessageQueue.OnFileDescriptorEventListener
                                        .EVENT_INPUT) != 0) {
                                    byte[] data = new byte[1];
                                    int count = Os.read(fd, data, 0, 1);
                                    mark("FD_READ bytes=" + count + " value=" + data[0]);
                                } else {
                                    mark("FD_ERROR events=" + events);
                                }
                            } catch (Exception e) {
                                mark("FD_EXCEPTION " + e);
                            } finally {
                                Trace.endSection();
                            }
                            return 0;
                        });
                mark("FD_REGISTERED");
                if (registrationPause > 0) {
                    mark("TEST registration pause=" + registrationPause);
                    SystemClock.sleep(registrationPause);
                }
                boolean accepted = postToMain(() -> {
                    try {
                        int count = Os.write(pipe[1].getFileDescriptor(), new byte[]{42}, 0, 1);
                        mark("FD_WRITE bytes=" + count);
                    } catch (Exception e) {
                        mark("FD_WRITE_EXCEPTION " + e);
                    }
                }, 500);
                mark("FD_WRITE_SCHEDULED accepted=" + accepted);
            }, registrationDelay);
        } catch (Exception e) {
            mark("PIPE_EXCEPTION " + e);
        }
    }

    @Override protected void onDestroy() {
        synchronized (lifecycleLock) {
            destroyed = true;
            main.removeCallbacksAndMessages(null);
        }
        for (Handler handler : handlers) handler.removeCallbacksAndMessages(null);
        if (fdHandler != null) fdHandler.post(fdCleanup);
        for (HandlerThread thread : threads) thread.quitSafely();
        mark("DESTROY");
        super.onDestroy();
    }
}
```

### 独立 APK 构建脚本

对应 3.3 的独立构建路径。脚本读取已具备的 AOSP Host 工具与测试证书，输出 APK 和 build-commands.json；失败抛出错误，不启动系统构建。

```
#!/usr/bin/env python3
"""用已构建的 AOSP Host 工具打包本章无资源示例，不修改系统镜像。"""
import argparse
import json
from pathlib import Path
import subprocess
import zipfile


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--aosp-top", type=Path, required=True)
    parser.add_argument("--module", type=Path, required=True)
    parser.add_argument("--name", required=True)
    parser.add_argument("--out", type=Path, required=True)
    parser.add_argument("--target-sdk", default="36")
    args = parser.parse_args()
    top = args.aosp_top.resolve()
    module = args.module.resolve()
    output = args.out.resolve()
    if not (module / "AndroidManifest.xml").is_file():
        parser.error("module 需要指向包含 AndroidManifest.xml 的示例目录")
    if output.exists() and any(output.iterdir()):
        parser.error("out 目录需为空；请为本轮构建使用新目录")
    output.mkdir(parents=True, exist_ok=True)
    host = top / "out/host/linux-x86"
    sdk = top / "prebuilts/sdk/current/public/android.jar"
    java = top / "prebuilts/jdk/jdk21/linux-x86/bin/java"
    javac = java.with_name("javac")
    jar = java.with_name("jar")
    required = [host / "bin/aidl", host / "bin/aapt2", host / "framework/d8.jar",
                host / "framework/signapk.jar", sdk, java, javac, jar,
                host / "lib64/libconscrypt_openjdk_jni.so",
                top / "build/make/target/product/security/testkey.x509.pem",
                top / "build/make/target/product/security/testkey.pk8"]
    missing = [str(path) for path in required if not path.is_file()]
    if missing:
        parser.error("缺少已构建的 Host 工具或材料：\n" + "\n".join(missing))

    commands = []

    def run(command):
        command = [str(value) for value in command]
        subprocess.run(command, check=True, cwd=top)
        commands.append(command)

    generated, classes, dex = [output / name for name in ("generated", "classes", "dex")]
    for directory in (generated, classes, dex):
        directory.mkdir()
    for aidl in sorted((module / "src").rglob("*.aidl")):
        run([host / "bin/aidl", "--lang=java", "--min_sdk_version=28",
             "-I", module / "src", "-o", generated, aidl])
    sources = sorted((module / "src").rglob("*.java")) + sorted(generated.rglob("*.java"))
    run([javac, "--release", "17", "-cp", sdk, "-d", classes, *sources])
    run([jar, "cf", output / "classes.jar", "-C", classes, "."])
    run([java, "-cp", host / "framework/d8.jar", "com.android.tools.r8.D8",
         "--lib", sdk, "--min-api", "28", "--output", dex, output / "classes.jar"])
    run([host / "bin/aapt2", "link", "-I", sdk, "--manifest", module / "AndroidManifest.xml",
         "--min-sdk-version", "28", "--target-sdk-version", args.target_sdk,
         "-o", output / "unsigned.apk"])
    with zipfile.ZipFile(output / "unsigned.apk", "a", zipfile.ZIP_DEFLATED) as archive:
        for path in sorted(dex.glob("*.dex")):
            archive.write(path, path.name)
    apk = output / (args.name + ".apk")
    run([java, "-Djava.library.path=" + str(host / "lib64"), "-jar",
         host / "framework/signapk.jar",
         top / "build/make/target/product/security/testkey.x509.pem",
         top / "build/make/target/product/security/testkey.pk8", output / "unsigned.apk", apk])
    (output / "build-commands.json").write_text(json.dumps(commands, ensure_ascii=False, indent=2))
    print(apk)


if __name__ == "__main__":
    main()
```

### Trace 采集配置

对应 3.12 的十秒采集。包名必须与 manifest 一致，sched 事件和应用区间分别用于观察调度与业务范围。

```
buffers { size_kb: 16384 fill_policy: RING_BUFFER }
duration_ms: 10000
data_sources {
  config {
    name: "linux.ftrace"
    ftrace_config {
      ftrace_events: "sched/sched_switch"
      ftrace_events: "sched/sched_waking"
      atrace_categories: "am"
      atrace_apps: "com.example.handlerdemo"
    }
  }
}
data_sources { config { name: "linux.process_stats" process_stats_config { scan_all_processes_on_start: true } } }
```

### 按消息区间查耗时

对应 3.12 的区间查询；结果单位由 duration_ms 明确为毫秒，不等于实际 CPU 时间。

```
SELECT p.pid, t.tid, t.name AS thread_name, s.name,
       s.ts, s.dur, ROUND(s.dur / 1e6, 3) AS duration_ms
FROM slice s
JOIN thread_track tt ON s.track_id = tt.id
JOIN thread t USING (utid)
LEFT JOIN process p USING (upid)
WHERE s.name GLOB 'Chapter3/*'
ORDER BY s.ts;
```

### 关联提交、唤醒与回调

对应 3.12 的 normal 唤醒对照，只关联同一进程、对应线程与提交区间；空结果不能证明没有发生唤醒，需要检查采集范围与数据源。

```
-- 在 normal Trace 中关联主线程提交、worker 从睡眠变为可运行及开始回调。
-- 需要 sched_switch、sched_waking 和 Chapter3/sendEarlier 应用区间。
WITH sends AS (
    SELECT s.ts, s.dur, t.utid, t.tid, t.upid
    FROM slice s
    JOIN thread_track tt ON tt.id = s.track_id
    JOIN thread t USING (utid)
    WHERE s.name = 'Chapter3/sendEarlier'
), wakes AS (
    SELECT send.ts AS send_ts, send.dur AS send_dur,
           send.tid AS sender_tid, worker.tid AS worker_tid,
           r.utid AS worker_utid, r.ts AS wake_ts, r.dur AS runnable_ns,
           sleeping.ts AS sleep_ts, sleeping.dur AS sleep_ns
    FROM sends send
    JOIN thread_state r ON r.waker_utid = send.utid
        AND r.ts >= send.ts AND r.ts <= send.ts + send.dur
        AND r.state = 'R'
    JOIN thread worker ON worker.utid = r.utid
        AND worker.upid = send.upid AND worker.name = 'chapter3-worker'
    JOIN thread_state sleeping ON sleeping.utid = r.utid
        AND sleeping.ts + sleeping.dur = r.ts AND sleeping.state = 'S'
)
SELECT w.sender_tid, w.worker_tid,
       w.send_ts, w.send_ts + w.send_dur AS send_end_ts,
       w.sleep_ts, ROUND(w.sleep_ns / 1e6, 3) AS sleep_ms,
       w.wake_ts, ROUND(w.runnable_ns / 1e3, 3) AS runnable_us,
       s.ts AS callback_ts,
       ROUND((s.ts - w.wake_ts) / 1e3, 3) AS wake_to_callback_us
FROM wakes w
JOIN thread_track tt ON tt.utid = w.worker_utid
JOIN slice s ON s.track_id = tt.id AND s.name = 'Chapter3/earlier'
    AND s.ts >= w.wake_ts
ORDER BY w.wake_ts;
```

## 参考资料

• 2026-10-19、2026-10-20 设备日志与 Trace 实测（关键节选见 3.4～3.12，原始记录保留在本章历史附件）

• Chapter3HandlerDemo 完整示例、独立构建脚本与 Trace 查询（同文 3.14）

• Handler API、MessageQueue API

• ThreadLocal 固定源码、Thread 固定源码

• Perfetto Android 采集说明、Perfetto Trace 查看器

• 第二章 Binder callback 与线程交接

• 第四章 Android 系统启动、第七章 WindowManager 与 SurfaceFlinger
