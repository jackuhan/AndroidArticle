# Android性能核心战场：ANR异常监控、分析与解决之道

> 原文链接：https://mp.weixin.qq.com/s/Rar__EPHm4SoLE2Z-Bk7yw
> 公众号：图解Android开发
> 发布时间：2025-11-06

---

在Android应用开发中，应用无响应（Application Not Responding, ANR）是一个直接影响用户体验的关键性能问题，当应用的主线程被阻塞超过特定时间阈值时，系统便会向用户弹出ANR对话框，这可能导致用户不满甚至卸载应用，理解ANR的产生机制、掌握其分析方法并实施有效的预防策略，是每一位Android开发者迈向高端的必修课，本文将从零开始，由浅入深地系统剖析ANR的方方面面，无论您是刚刚接触ANR的新手，还是希望深入理解其内部原理以优化复杂应用的资深工程师，都能从中构建起完整且清晰的知识体系，从而在日常开发和性能优化中游刃有余。

## 知识点汇总：

![图片](assets/10-android-xingnenghexinzhanchang-anr-yichangjian/01-100000786.png)

## 一、 ANR基础概念

1.1、什么是ANR？它的全称是什么？当App发生ANR时，用户通常会看到什么？

全称：Application Not Responding，中文译为“应用程序无响应”。

用户可见现象：当你的应用发生ANR时，用户通常会看到一个系统弹窗，这个弹窗会覆盖在你的应用界面之上，弹窗的内容因Android版本不同而略有差异，但核心信息一致：

弹窗标题：通常为“\[应用名\] 无响应”，例如“微信无响应”。

弹窗内容：会询问用户是选择“等待”还是“关闭应用”。

等待：用户希望应用能恢复响应，选择继续等待，但这通常意味着主线程仍然被阻塞，可能再次ANR。

关闭应用：系统会强制停止你的应用进程，导致应用完全退出，用户可能丢失未保存的数据。

总结：这个弹窗是Android系统为了保护用户体验而设计的“看门狗”机制，系统监测到你的应用在主线程上处理关键任务超时后，会主动中断你的应用，并给用户一个选择权，避免手机被一个卡死的应用完全“冻住”，ANR是应用质量的一个非常关键的负面指标，频繁的ANR会严重影响用户评价和应用商店的排名。

### 1.2、ANR的本质是什么？从技术层面看，是什么线程的什么问题导致了ANR？

ANR的本质是：应用程序的【主线程】（又称UI线程）在【规定的时间阈值内】未能完成其【关键任务】，导致消息队列（MessageQueue）的处理被阻塞。

我们可以从三个层面来深入理解这个本质。

责任线程：主线程（Main Thread/UI Thread），这是每个Android应用唯一的一个用于处理用户交互和更新UI的线程，它的核心工作是运行一个消息循环（Looper），不断地从消息队列（MessageQueue） 中取出消息（Message）并执行，这些消息包括：屏幕绘制、输入事件（点击、滑动）、Activity生命周期回调、onReceive方法等。

核心问题：消息队列阻塞，主线程在同一时刻只能处理一个消息，如果一个消息的处理任务非常耗时（例如，在主线程中进行网络请求、大量数据库操作或复杂计算），那么它就会长时间占用主线程，在此期间，后续的消息（如新的点击事件、屏幕刷新信号）都无法得到处理，只能在队列中排队等待。

系统干预：超时监控，Android系统为不同类型的任务设置了“闹钟”（超时监控），例如，一个输入事件（如点击按钮）被发送到你的应用后，系统会开始计时， 如果主线程在5秒内都没有开始处理这个点击事件（因为还在处理上一个耗时任务），系统就认为应用“无响应”了，从而触发ANR弹窗。

### 1.3、Android系统主要监控哪些类型的超时会触发ANR？至少列出四种主要的ANR类型及其默认的超时时间阈值。

Android系统主要监控以下几种场景的超时，每种场景都有其特定的超时阈值。了解这些阈值是性能优化和ANR分析的基础。

![图片](assets/10-android-xingnenghexinzhanchang-anr-yichangjian/02-100000790.png)

常见日志案例：

```bash
----- Input Dispatching Timeout -----
Input dispatching timed out (AppWindowToken{73b0c12 token=Token{72a1d00 ActivityRecord{32f0e00 u0 com.example.demoapp/.MainActivity t123}}},
Waiting to send key event to Window{32d0f00 u0 com.example.demoapp/com.example.demoapp.MainActivity}).
Reason: Waiting for focused application to become ready to receive input.
Waited for 5004ms (timeout is 5000ms)  // 关键：超时5秒（默认阈值）
```

总结：

1、这些阈值并非绝对不变，可能因设备制造商、Android系统版本或当前系统负载（如CPU繁忙）而有微小差异，但上述数值是公认的标准参考。

2、在实际开发中，输入事件超时和广播接收器超时是最常遇到的两种ANR。

1.4、Application Not Responding（ANR）源码实现

AMS处理ANR（ActivityManagerService.java），接收超时通知后，收集进程信息、生成traces日志、弹出ANR提示框。

```typescript
//frameworks/base/services/core/java/com/android/server/am/ActivityManagerService.java
public void appNotResponding(int pid, String processName, String reason, boolean aboveSystem) {
    // 1. 验证进程状态（是否存活、是否为系统进程等）
    ProcessRecord app = findProcessRecordLocked(pid, processName);
    if (app == null || app.crashing) return;
    // 2. 收集ANR相关信息（进程、线程、原因）
    StringBuilder info = new StringBuilder();
    info.append("ANR in ").append(processName).append("\n");
    info.append("Reason: ").append(reason).append("\n");
    info.append("PID: ").append(pid).append("\n");
    // 3. 生成 traces.txt 日志（核心：记录线程堆栈）
    dumpStackTraces(true, true, app.processName, pid);
    // 4. 弹出ANR提示框（用户可见场景）
    if (!aboveSystem && !isSilentAnr(app)) {
        // 发送广播给系统UI，显示"应用无响应"对话框
        Intent intent = new Intent(ACTION_ANR);
        intent.putExtra(EXTRA_ANR_PROCESS, app.processName);
        intent.putExtra(EXTRA_ANR_REASON, reason);
        intent.addFlags(Intent.FLAG_RECEIVER_FOREGROUND);
        sendBroadcastAsUser(intent, UserHandle.ALL);
    }
    // 5. 记录ANR统计（影响应用排名）
    trackAnr(app, reason);
}
// 生成线程堆栈日志到 /data/anr/traces.txt
private void dumpStackTraces(boolean clearTraces, boolean dumpAll, String processName, int pid) {
    // 调用 Process 类的 dump 方法，执行栈跟踪
    Process.dumpStacks(pid, processName, "/data/anr/traces.txt", clearTraces, dumpAll);
}
```

## 二、 ANR的深层原因分析

### 2.1、ANR的核心定义与整体流程是什么？

ANR是Android监控应用响应及时性的机制，核心流程分三步：

埋定时炸弹：system\_server进程启动倒计时，未在规定时间内完成任务则触发后续操作。

拆炸弹：应用进程完成任务后，及时向system\_server报告，请求解除倒计时。

引爆炸弹：超时未完成则system\_server抓取快照、收集traces，最终终止应用进程。

### 2.2、常见的ANR类型有哪些？各自的核心超时机制是什么？

常见类型为service、broadcast、provider、input，核心机制如下。

一：Input超时

特殊性：非定时爆炸，而是“扫雷”式检测，后续输入事件触发前序事件超时校验。

核心线程：InputReader（读取输入事件入队）、InputDispatcher（分发事件，管理3个事件队列）。

超时触发：后续输入事件到来时，检测waitQueue中未完成事件是否超时（非按键事件超时500ms触发检测）。

原理图：

![图片](assets/10-android-xingnenghexinzhanchang-anr-yichangjian/03-100000799.png)

二：Service超时

触发场景：App进程发起startService请求，需完成服务生命周期及sharepreferences（sp）持久化。

超时时间：前台服务20s，后台服务200s。

关键流程：system\_server接收请求后埋炸弹，服务进程main线程处理任务，sp完成后汇报拆弹。

原理图：

![图片](assets/10-android-xingnenghexinzhanchang-anr-yichangjian/04-100000800.png)

三：Broadcast超时

触发场景：App进程发送广播，receiver进程处理完成后需汇报。

超时时间：前台广播10s，后台广播60s。

关键流程：仅串行广播有超时机制，并行广播无，静态广播若有sp持久化，需通过queue-work-looper线程汇报，过度使用sp的apply会增加ANR概率。

原理图：

![图片](assets/10-android-xingnenghexinzhanchang-anr-yichangjian/05-100000801.png)

四：Provider超时

触发场景：仅Provider进程首次启动时检测超时，已启动后再次请求不触发。

关键流程：App请求获取ContentProvider，system\_server孵化新进程后埋炸弹，Provider完成安装并汇报拆弹。

原理图

![图片](assets/10-android-xingnenghexinzhanchang-anr-yichangjian/06-100000802.png)

### 2.3、前台与后台服务、广播的判断标准及超时差异是什么？

一：前台/后台服务

判断标准：依据发起方进程的调度组，非ProcessList.SCHED\_GROUP\_BACKGROUND则为前台服务。

超时差异：前台服务20s，后台服务200s。

二：前台/后台广播

判断标准：广播intent的flags含FLAG\_RECEIVER\_FOREGROUND则为前台广播，默认是后台广播。

超时差异：前台10s、后台60s，后台广播遇后台服务启动可延迟分发，因等待服务导致的ANR会被忽略。

### 2.4、Input超时机制与其他三种类型的核心区别是什么？

检测方式不同：其他三种是“定时炸弹”式（倒计时结束即触发），Input是“扫雷”式（后续输入事件触发前序事件超时校验）。

触发条件不同：即便单次事件超时，若无后续输入事件也不会触发ANR，仅当有后续输入时，才检测前序未完成事件是否超时。

依赖队列不同：InputDispatcher管理mlnBoundQueue（接收事件）、outBoundQueue（待分发事件）、waitQueue（已分发未完成事件）三个队列。

### 2.5、为什么ANR时trace显示主线程可能处于空闲状态？

主要有三个原因：

1、抓取trace耗时过长，错过任务执行慢的现场。

2、主线程消息队列堆积，快照抓取时恰好处于瞬时空闲。

3、广播的queue-work-looper线程一直在处理sp持久化操作，主线程未参与耗时任务。

### 2.6、哪些路径会引发ANR？

从“埋炸弹”到“拆炸弹”的任一环节执行缓慢，都会导致ANR，包括：

1、服务/广播/Provider的核心任务处理耗时。

2、sp持久化操作延迟（尤其静态广播中过度使用apply）。

3、主线程消息队列阻塞，无法及时处理任务并汇报。

### 2.7、导致主线程阻塞的常见直接原因有哪些？

核心原则是：任何可能超过毫秒级完成的操作都不应放在主线程，以下是在主线程中极易引发ANR的操作清单：

![图片](assets/10-android-xingnenghexinzhanchang-anr-yichangjian/07-100000794.png)

总结：对于以上所有操作，都应立即将其移至后台线程执行。

### 2.8、除了主线程耗时操作，还有哪些复杂的并发问题会导致ANR？

还有由多线程间的错误交互引起，排查难度更大，具体如下。

一：锁竞争

原理：主线程和工作线程需要访问同一个共享资源（如一个对象、一个集合），该资源被锁（如synchronized关键字或ReentrantLock）保护。

如何引发ANR：

1、一个工作线程先获得了锁，然后开始执行一个耗时操作（如数据库查询），在此期间它一直持有该锁。

2、与此同时，主线程也需要访问这个共享资源，于是它尝试获取同一个锁。

3、由于锁被工作线程持有，主线程会被阻塞，进入BLOCKED状态，直到工作线程释放锁。

4、如果工作线程持有锁的时间超过了ANR阈值（如5秒），主线程就会因为等待锁而无法响应输入事件，从而触发ANR。

示例代码：

```typescript
    public class SharedResource {
        private final Object mLock = new Object();

        public void backgroundTask() {
            new Thread(() -> {
                synchronized (mLock) {
                    // 工作线程长时间持有锁
                    doHeavyWork(); // 耗时超过5秒
                }
            }).start();
        }

        public void updateUIOnMainThread() {
            // 在主线程执行
            synchronized (mLock) { // 主线程在此被阻塞，等待工作线程释放锁
                updateUI();
            }
        }
    }
```

二：死锁

原理：死锁是锁竞争的极端情况，两个或多个线程互相等待对方已持有的锁，导致所有线程都被无限期阻塞。

如何引发ANR：如果主线程卷入了死锁，它将被永久阻塞，无法处理任何消息，ANR是必然结果，示例场景：

1、主线程持有锁A，并尝试获取锁B。

2、工作线程持有锁B，并尝试获取锁A。

3、双方都无限期地等待对方释放自己需要的锁，形成死锁。

三：主线程等待工作线程的结果

原理：主线程启动一个工作线程后，调用thread.join()、future.get()等方法等待其执行结果，且没有设置超时时间。

如何引发ANR：如果工作线程因故无法及时结束（如自身发生阻塞、死循环），主线程就会一直被挂起，导致ANR。

总结：并发问题导致的ANR在traces.txt中可能表现为主线程处于BLOCKED或WAITING/TIMED\_WAITING状态，分析时需要仔细观察锁信息和持有该锁的线程。

### 2.9、系统资源紧张（如CPU、内存、I/O）是否会引发ANR？如果是，其原理是什么？

会的，即使你的代码本身没有明显问题，系统资源瓶颈也会成为ANR的“放大器”或直接诱因，其原理是间接的，但影响巨大。

一：CPU资源紧张

原理：当系统中有多个高优先级进程（如多个前台应用、系统服务）激烈争夺CPU时间片时，你的应用主线程可能无法及时被调度执行，一个原本只需要10毫秒完成的简单任务，因为主线程迟迟得不到CPU时间片，其从开始到结束的实际“墙上的钟”时间可能被拉长到数秒，从而超过ANR阈值。

场景：设备发热降频、后台有大量任务运行、应用自身开了大量耗CPU的线程。

二：内存压力与I/O阻塞

原理：

1、内存不足：当系统内存严重不足时，会频繁触发垃圾回收，尤其是耗时的Full GC。

2、GC的“Stop-The-World”：在GC过程中，所有应用线程（包括主线程）都会被暂停，以保障垃圾回收器安全地工作。

3、ANR触发：如果GC暂停的总时间过长或过于频繁，就会导致主线程在5秒内几乎没有执行任何UI更新或事件处理，从而引发ANR。

4、 I/O阻塞的雪球效应：内存不足还会导致大量的内存交换，即系统需要将不常用的内存页换出到磁盘，这会使得磁盘I/O负载极高，进而导致那些本来就在主线程中进行的“小”I/O操作（如读取一个配置文件）被严重拖慢。

三：I/O资源竞争

原理：设备的存储芯片（eMMC/UFS）在同一时刻处理读写请求的能力是有限的，如果你的应用或其它应用正在进行大量、密集的文件或数据库操作，I/O队列会排得很长。

如何引发ANR：一个本应很快的数据库查询，在激烈的I/O竞争下，可能需要数百毫秒甚至数秒才能完成，如果这个操作不幸在主线程中，就极易引发ANR。

总结：导致ANR的原因是一个多层次的问题：直接原因：在主线程执行了不该执行的耗时操作，并发原因：多线程编程不当，导致主线程间接受阻，系统原因：设备整体资源紧张，恶化了原本“可接受”的代码性能，使其突破ANR阈值，因此，解决ANR需要一个系统性的视角，不仅要优化自身代码，在架构设计时也要充分考虑应用的性能边界和在恶劣环境下的表现。

### 三、 ANR问题的分析与调试

### 3.1、当ANR发生时，如何获取最直接的诊断信息？

当ANR发生时，Android系统会生成一个包含问题现场快照的关键文件，这是分析ANR最直接、最重要的证据。

关键文件：traces.txt 文件，需要注意的是，在Android 8.0（API 26）及以上版本，这个文件可能被命名为anr\_<日期时间>.txt，但其内容和作用与traces.txt相同。

设备存储路径：通常位于设备的/data/anr/目录下，例如，完整的路径可能是 /data/anr/traces.txt 或 /data/anr/anr\_2023-10-27-10-05-00-123.txt。

如何获取：对于没有Root权限的普通调试设备，最可靠和标准的方法是使用adb bugreport命令：

1、在电脑上连接发生ANR的设备。

2、在终端或命令提示符中执行：

```css
adb bugreport /path/to/save/bugreport.zip
```

（对于较旧的Android版本，可能会生成一个目录而非zip文件）。

3、解压（如果需要）并查找文件：生成的bugreport中包含大量系统信息，你可以在其中找到traces.txt 或 anr\_\*.txt文件，通常位于FS/data/anr/目录下。

总结：由于/data/anr/目录需要Root权限才能直接访问，因此adb bugreport是官方推荐的、最通用的方法，请确保在ANR发生后尽快抓取bugreport，因为设备重启后这些信息会丢失，且新的ANR会覆盖旧的记录。

### 3.2、如何解读traces.txt文件？

拿到traces.txt后，抓住几个关键线索，文件包含了发生ANR时，所有进程的所有线程的堆栈信息，我们的目标是快速定位到问题线程。

你需要重点关注的信息，按优先级排序：

找到你的应用进程和主线程：首先在文件中搜索你的应用包名（如com.example.myapp），找到你的应用进程块，在你的应用进程块中，找到名为main的线程，这就是我们的“第一嫌疑人”。

分析主线程的状态和堆栈调用链：这是整个分析的核心所在：

线程状态：在主线程信息的第一行，你会看到类似 "main" prio=5 tid=1 Native 的描述，其中的Native、Runnable、Blocked、Waiting等就是线程状态。

Runnable：线程可运行，正在等待CPU调度，这通常意味着主线程正在执行一个耗时计算（CPU繁忙）。

Blocked：线程被阻塞，等待一个锁，这是并发问题的典型标志！你需要看堆栈来找出它在等哪个锁，以及哪个线程持有这个锁。

Native：线程正在执行Native代码（如C/C++代码），可能是进行I/O操作（数据库、文件）或执行其他底层任务。

Waiting或Timed\_Waiting：线程在等待某个条件（如Object.wait()）。

堆栈调用链：这是最最重要的信息，它像一份执行记录，清晰地告诉你主线程在ANR发生的那一刻，正在执行什么代码。

 从下往上读：堆栈的最底部是最近的调用，从下往上扫视，找到你自己编写的代码，寻找嫌疑点：查看堆栈顶部的几个方法调用，主线程卡在了哪里？

如果卡在 Socket.read()、OkHttp 调用上 → 主线程进行了网络请求。

如果卡在 SQLiteDatabase 的某个方法上 → 主线程进行了大量数据库操作。

如果卡在 BitmapFactory.decodeStream 上 → 主线程解码了大图片。

如果卡在 Object.wait() 或 Lock.lock() 上 → 主线程在等待锁。

分析示例一：

```php
"main" prio=5 tid=1 Runnable
  | group="main" sCount=0 dsCount=0 flags=0 obj=0x72e0f1a0 self=0x7c3e1c0a00
  | sysTid=12345 nice=0 cgrp=default sched=0/0 handle=0x7c92d4d548
  | state=R schedstat=( 1234567890 100000000 2000 ) utm=10 stm=5 core=0 HZ=100
  | stack=0x7fe38a6000-0x7fe38a8000 stackSize=8192KB
  | held mutexes= "mutator lock"(shared held)
  at com.example.myapp.MainActivity.heavyCalculation(MainActivity.java:100)  <-- 罪魁祸首！
  at com.example.myapp.MainActivity.onCreate(MainActivity.java:50)
  at android.app.Activity.performCreate(Activity.java:8000)
  ... (系统框架调用链)
```

解读：主线程状态为Runnable，堆栈清晰地显示它卡在MainActivity.java 的第100行的heavyCalculation方法中，这是一个典型的主线程耗时计算案例。

分析示例二：Service Timeout（前台Service耗时初始化）

```php
"main" prio=5 tid=1 Runnable
  | group="main" sCount=0 dsCount=0 flags=0 obj=0x73a0d2b0 self=0x7c4e2d0a00
  | sysTid=6789 nice=0 cgrp=default sched=0/0 handle=0x7c93d5d548
  | state=R schedstat=( 1890000000 150000000 3200 ) utm=15 stm=3 core=1 HZ=100
  | stack=0x7fe49b6000-0x7fe49b8000 stackSize=8192KB
  | held mutexes= "mutator lock"(shared held)
  at com.example.myapp.DownloadService.initLargeConfig(DownloadService.java:85)  <-- 罪魁祸首！
  at com.example.myapp.DownloadService.onStartCommand(DownloadService.java:40)
  at android.app.Service.onStartCommand(Service.java:695)
  ... (系统框架调用链)
```

解读：主线程状态为Runnable，卡在前台Service的initLargeConfig方法（第85行），该方法执行复杂配置解析耗时超20秒，触发Service Timeout ANR，典型场景：Service生命周期方法中执行同步耗时操作。

分析示例三：BroadcastQueue Timeout（后台广播耗时IO）

```php
"main" prio=5 tid=1 Runnable
  | group="main" sCount=0 dsCount=0 flags=0 obj=0x72f0e3c0 self=0x7c3e1c0a00
  | sysTid=9876 nice=0 cgrp=default sched=0/0 handle=0x7c92d4d548
  | state=R schedstat=( 1250000000 120000000 2500 ) utm=10 stm=2 core=2 HZ=100
  | stack=0x7fe38a6000-0x7fe38a8000 stackSize=8192KB
  | held mutexes= "mutator lock"(shared held)
  at com.example.myapp.DataSyncReceiver.writeLargeLog(DataSyncReceiver.java:60)  <-- 罪魁祸首！
  at com.example.myapp.DataSyncReceiver.onReceive(DataSyncReceiver.java:30)
  at android.app.ActivityThread.handleReceiver(ActivityThread.java:4500)
  ... (系统框架调用链)
```

解读：主线程在后台广播接收器的onReceive方法中，执行writeLargeLog（第60行）大文件写入操作，耗时超60秒触发BroadcastQueue Timeout。典型场景：广播接收器中直接做文件IO、数据库批量插入等耗时操作。

分析示例四：ContentProvider Timeout（初始化数据库迁移）

```php
"main" prio=5 tid=1 Runnable
  | group="main" sCount=0 dsCount=0 flags=0 obj=0x73c0f4d0 self=0x7c4e2d0a00
  | sysTid=4321 nice=0 cgrp=default sched=0/0 handle=0x7c93d5d548
  | state=R schedstat=( 2100000000 180000000 3800 ) utm=18 stm=3 core=0 HZ=100
  | stack=0x7fe49b6000-0x7fe49b8000 stackSize=8192KB
  | held mutexes= "mutator lock"(shared held)
  at com.example.myapp.UserProvider.migrateDatabase(UserProvider.java:120)  <-- 罪魁祸首！
  at com.example.myapp.UserProvider.onCreate(UserProvider.java:50)
  at android.content.ContentProvider.attachInfo(ContentProvider.java:2401)
  ... (系统框架调用链)
```

解读：应用启动时，ContentProvider的onCreate方法触发数据库迁移（第120行），耗时超10秒导致ContentProvider Timeout。该ANR会直接杀进程，无弹窗提示，易被忽略。

分析示例五：死锁导致ANR（主线程与子线程锁竞争）

```php
"main" prio=5 tid=1 BLOCKED
  | group="main" sCount=1 dsCount=0 flags=0 obj=0x72e0f1a0 self=0x7c3e1c0a00
  | sysTid=12345 nice=0 cgrp=default sched=0/0 handle=0x7c92d4d548
  | state=B schedstat=( 500000000 80000000 1200 ) utm=4 stm=1 core=3 HZ=100
  | stack=0x7fe38a6000-0x7fe38a8000 stackSize=8192KB
  | held mutexes=
  at com.example.myapp.DataManager.updateUser(DataManager.java:90)  <-- 罪魁祸首！
  - waiting to lock <0x0f5e2340> (a com.example.myapp.DataManager) held by thread 20
  at com.example.myapp.MainActivity.onClick(MainActivity.java:70)
  at android.view.View.performClick(View.java:7506)
  ... (系统框架调用链)
"Thread-20" prio=5 tid=20 BLOCKED
  | group="main" sCount=1 dsCount=0 flags=0 obj=0x7300a2b0 self=0x7c3e1c0a00
  | sysTid=12360 nice=10 cgrp=default sched=0/0 handle=0x7c92d4d548
  | state=B schedstat=( 600000000 90000000 1300 ) utm=5 stm=1 core=2 HZ=100
  | stack=0x7fe38a6000-0x7fe38a8000 stackSize=8192KB
  | held mutexes=
  at com.example.myapp.MainActivity.refreshUI(MainActivity.java:100)
  - waiting to lock <0x0e4f1230> (a com.example.myapp.MainActivity) held by thread 1
  at com.example.myapp.DataManager$1.run(DataManager.java:60)
  at java.lang.Thread.run(Thread.java:923)
```

解读：主线程（tid=1）持有MainActivity锁，等待DataManager锁，子线程（tid=20）持有DataManager锁，等待MainActivity锁，形成死锁。主线程阻塞超5秒触发ANR，线程状态为BLOCKED是核心特征。

分析示例六：主线程同步Binder调用超时

```php
"main" prio=5 tid=1 WAITING
  | group="main" sCount=1 dsCount=0 flags=0 obj=0x73a0d2b0 self=0x7c4e2d0a00
  | sysTid=7654 nice=0 cgrp=default sched=0/0 handle=0x7c93d5d548
  | state=S schedstat=( 300000000 60000000 800 ) utm=2 stm=1 core=1 HZ=100
  | stack=0x7fe49b6000-0x7fe49b8000 stackSize=8192KB
  | held mutexes=
  at java.lang.Object.wait(Native method)
  - waiting on <0x0d3f4560> (a android.os.BinderProxy)
  at android.os.BinderProxy.transactNative(Native method)
  at android.os.BinderProxy.transact(BinderProxy.java:571)
  at com.example.myapp.IRemoteService$Stub$Proxy.getLargeData(IRemoteService.java:180)  <-- 罪魁祸首！
  at com.example.myapp.MainActivity.fetchRemoteData(MainActivity.java:85)
  at com.example.myapp.MainActivity.onResume(MainActivity.java:45)
  ... (系统框架调用链)
```

**解读：**主线程在fetchRemoteData方法中同步调用跨进程Binder服务（第85行），远程服务未及时响应，导致主线程WAITING状态超5秒，触发inputDispatching Timeout（若期间有输入事件）或通用ANR。

分析示例七：主线程大文件读取IO超时

```php
"main" prio=5 tid=1 Runnable
  | group="main" sCount=0 dsCount=0 flags=0 obj=0x72f0e3c0 self=0x7c3e1c0a00
  | sysTid=8765 nice=0 cgrp=default sched=0/0 handle=0x7c92d4d548
  | state=R schedstat=( 1600000000 140000000 2800 ) utm=13 stm=3 core=2 HZ=100
  | stack=0x7fe38a6000-0x7fe38a8000 stackSize=8192KB
  | held mutexes= "mutator lock"(shared held)
  at java.io.FileInputStream.readBytes(Native method)
  at java.io.FileInputStream.read(FileInputStream.java:271)
  at com.example.myapp.FileUtils.readLargeFile(FileUtils.java:75)  <-- 罪魁祸首！
  at com.example.myapp.GalleryActivity.loadOriginalImage(GalleryActivity.java:90)
  at com.example.myapp.GalleryActivity.onImageClick(GalleryActivity.java:55)
  ... (系统框架调用链)
```

**解读：**主线程在点击事件回调中调用readLargeFile（第75行）读取几十MB的原图文件，同步IO操作耗时超5秒，期间用户触摸屏幕无响应，触发inputDispatching Timeout ANR。

所有案例核心规律：

1\. 主线程状态为Runnable（执行耗时操作）、BLOCKED（死锁）或WAITING（等待资源）。

2\. 堆栈顶部直接指向应用层代码（非系统框架），即“罪魁祸首”的耗时/阻塞逻辑。

3\. 对应之前提到的ANR类型（Service/Broadcast/ContentProvider/输入事件/死锁/Binder调用），与超时规则完全匹配。

### 3.3、除了分析traces文件，还有哪些日志和工具可以帮助分析ANR？

traces.txt是现场快照，但要了解案发前后的完整经过，我们需要结合其他线索。

一：Logcat日志

作用：提供ANR发生前后应用和系统的动态日志流，包含生命周期、网络请求、错误信息等。

如何辅助：

搜索ANR标记：在logcat中直接搜索“ANR in ”来快速定位发生ANR的精确时间和进程。

查看上下文：观察在ANR发生前，应用执行了哪些操作（如启动了哪个Activity、执行了哪个数据库查询、收到了什么广播），这能帮助你复现问题。

检查CPU和内存日志：系统在发生ANR时，通常会打印出当时的CPU负载和内存信息，帮助你判断是否是系统资源紧张导致的。

二：ADB Bugreport

它不仅包含traces.txt，还是一个信息宝库，包含：系统事件日志：详细的系统级事件序列，CPU和内存历史：ANR发生前后一段时间内的CPU使用率和内存状态，进程状态：所有进程的详细信息，内核日志：更底层的系统信息。

分析bugreport：可以使用Android Studio的Profiler工具打开bugreport文件，它会提供一个可视化的时间线界面，帮助你关联不同的事件（如CPU峰值、ANR发生点），极大提升分析效率。

三：Android Studio Profiler（性能分析器）

这是一个用于在开发阶段主动发现和定位性能问题的强大工具，而非事后分析。

CPU Profiler：可以记录方法级别的执行时间和调用栈，你可以模拟用户操作，然后查看主线程上到底哪些方法最耗时，从而在代码上线前就优化掉潜在的性能瓶颈。

Memory Profiler：监控内存使用和GC活动，如果ANR是由频繁的GC引起的，用这个工具可以一目了然。

总结：ANR调查流程

获取证据：使用adb bugreport抓取完整的系统报告。

直击要害：在bugreport中找到traces.txt/anr\_\*.txt，定位到你的应用主线程，分析其状态和堆栈调用链，找到卡住的地方。

还原现场：结合logcat和bugreport中的其他信息，了解ANR发生前后的系统状态和应用行为，构建完整的事件链。

主动预防：在开发阶段使用Android Studio Profiler持续进行性能剖析，将ANR消灭在萌芽状态。

掌握这套工具链和方法论，你就能从容应对绝大多数ANR问题。

## 四、 ANR的规避与性能优化

### 4.1、避免ANR的基本编程准则是什么？最核心的原则是什么？

最核心、最不可动摇的原则是：保持主线程的轻盈和流畅，主线程只应负责UI渲染和响应用户交互。

我们可以将这个核心原则具体化为四大编程准则，并总结为一张清晰的检查清单：

![图片](assets/10-android-xingnenghexinzhanchang-anr-yichangjian/08-100000791.png)

总结：这条原则的本质是尊重Android的单线程模型，主线程是一个消息循环，它必须能够以每秒60帧（甚至120帧）的速度处理屏幕刷新的消息，任何长时间的任务都会阻塞这条消息队列，导致界面卡顿，超过5秒就会触发ANR，因此，你的脑海中必须有一根弦：“这个操作会阻塞主线程吗？”

### 4.2、Android提供了哪些机制来将耗时任务移出主线程？

Android的异步处理机制在不断演进，下表总结了从经典到现代的常用方案：

![图片](assets/10-android-xingnenghexinzhanchang-anr-yichangjian/09-100000795.png)

总结：对于新项目，强烈推荐使用Kotlin协程结合ViewModel和LiveData/StateFlow的模式，对于后台任务，使用WorkManager。

### 4.3、在处理后台任务结果并更新UI时，应注意什么？

这是异步编程中最容易出错的地方之一，核心在于：确保UI更新操作一定在主线程执行，最佳实践如下。

使用正确的线程切换机制：

协程：使用withContext(Dispatchers.Main) 来切换回主线程更新UI。

```javascript
viewModelScope.launch {
     val result = withContext(Dispatchers.IO) { // 在IO线程执行耗时操作
         doHeavyWork()
      }
      withContext(Dispatchers.Main) { // 切回主线程更新UI
         updateUI(result)
    }
}
```

RxJava：使用.observeOn(AndroidSchedulers.mainThread())。

Handler：向关联了主线程Looper的Handler发送消息。

妥善处理生命周期：

问题：后台任务完成后，启动它的UI组件（如Activity）可能已经被销毁，此时更新UI会导致崩溃或资源浪费。

解决方案：

在ViewModel中启动任务：ViewModel的生命周期比Activity长，可以避免因配置变更导致的问题。

使用生命周期感知的组件：在协程中，使用viewModelScope或lifecycleScope，它们会在关联的UI销毁时自动取消协程，避免无效的UI更新。

避免内存泄漏：不要在后台任务（如匿名内部类、非静态Handler）中持有Activity或View的强引用，使用弱引用或将任务与ViewModel绑定。

### 4.4、在Activity、BroadcastReceiver、Service的生命周期回调中，应遵循哪些原则？

这些回调都运行在主线程，并且系统对其执行时间有严格限制，基本原则是：快速执行，延迟耗时。

![图片](assets/10-android-xingnenghexinzhanchang-anr-yichangjian/10-100000793.png)

总结：防御ANR是一个系统工程，它要求开发者在架构设计、代码编写、性能测试和线上监控各个环节都保持警惕，通过遵循上述准则和最佳实践，你可以极大地降低应用发生ANR的风险，打造出流畅稳定的高质量应用。

## 五、 高级话题与线上监控

### 5.1、“用户感知ANR率”是什么？为什么它对应用在Google Play上的可发现性有重要影响？

什么是“用户感知ANR率”：“用户感知ANR率”是一个比传统ANR率更精细、更关注用户体验的度量指标。

传统ANR率：计算的是你的应用发生的所有ANR次数，包括发生在后台的ANR，虽然重要，但不够准确，因为用户并不会感知到应用在后台时的ANR。

用户感知ANR率：特指当你的应用处于前台，并且用户正在与其交互时发生的ANR率，这种ANR会直接导致界面冻结、弹窗出现，严重破坏用户体验。

简单来说，用户感知ANR衡量的是用户“确实能感受到”的卡死现象。

为什么它对Google Play可发现性有决定性影响：Google Play将应用质量作为排名算法的一个重要信号，一个高质量的应用应该提供流畅、稳定的体验，用户感知ANR率是衡量质量的关键核心指标之一，其影响主要体现在两个方面。

直接影响：作为核心质量指标纳入排名

Google Play Console的“Android Vitals”仪表板会明确展示你的应用的用户感知ANR率，Google官方明确表示，如果应用的用户感知ANR率过高，其在该商店的曝光度和可发现性可能会降低，这意味着：

搜索排名下降：在相关关键词的搜索结果中，你的应用排名会靠后。

推荐机会减少：在“为你推荐”、“类似应用”等位置的展示机会变少。

间接影响：用户行为数据恶化

频繁的ANR会直接导致：

用户负面评价和低星级评分：这是最直接的后果，而评分本身也是排名算法的重要因素。

高卸载率：用户无法忍受卡顿，会选择卸载应用，高卸载率会向Google发送一个强烈的负面信号。

用户参与度下降：用户打开应用的次数和时长减少。

总结：Google的目标是推荐最好的应用给用户，如果一个应用在前台频繁卡死，它显然不是一个“好应用”，因此，优化用户感知ANR率，不仅是技术挑战，更是产品在应用商店中获得成功的关键战略。

### 5.2、如何实现应用的ANR线上监控？有哪些可行的方案？

在线上环境中监控ANR，不能依赖连接电脑的adb，需要将监控能力内置到应用中，主要有以下几种方案，其优缺点和适用场景如下表所示：

![图片](assets/10-android-xingnenghexinzhanchang-anr-yichangjian/11-100000798.png)

现代最佳实践组合拳：对于新应用，优先使用方案四，如果具备监控自研能力可以采用方案三（监听官方回调）为主，方案二（WatchDog）作为低版本兼容的兜底方案，并将数据上报到自己的后端或集成的APM平台，建立完整的ANR大盘和告警机制。

### 5.3、Android不同版本在ANR的reporting机制上有何主要差异？

Android系统在不断完善，ANR的报告机制也在演进，主要差异体现在报告的触发条件和信息详略上。

![图片](assets/10-android-xingnenghexinzhanchang-anr-yichangjian/12-100000797.png)

总结：ANR的报告机制随着Android版本的更新，朝着对用户更友好（Android 14可关闭弹窗）、对开发者更透明（Android 11+的监听API）、对问题界定更精细（用户感知ANR） 的方向发展，作为开发者，我们的监控策略也必须与时俱进，优先采用高版本系统提供的新API，并为旧版本做好兼容，从而构建起一套全版本覆盖的、精准的线上ANR监控体系。

## 六、 实战与案例研究

### 6.1、真实ANR案例分析：从日志到修复

案例背景：一个电商应用在商品列表页面，当用户快速滑动时，偶尔会发生ANR。

步骤一：获取诊断信息

首先，我们通过以下方式收集证据：

```bash
# 1. 抓取完整的bugreport
adb bugreport ./anr_bugreport.zip
# 2. 同时实时监控logcat
adb logcat | grep -i "anr\|activitymanager"
```

在bugreport解压后的FS/data/anr/ 目录下，我们找到了anr\_2023-10-27-15-30-00-123.txt文件。

步骤二：分析traces.txt文件

打开ANR文件，我们重点关注应用的主线程：

```php
"main" prio=5 tid=1 Native
  | group="main" sCount=1 dsCount=0 flags=1 obj=0x763742a0 self=0x7c3e1c0a00
  | sysTid=12345 nice=0 cgrp=default sched=0/0 handle=0x7c92d4d548
  | state=S schedstat=( 1234567890 100000000 2000 ) utm=10 stm=5 core=0 HZ=100
  | stack=0x7fe38a6000-0x7fe38a8000 stackSize=8192KB
  | held mutexes=
  at libcore.io.Posix.readBytes(Native method)
  at libcore.io.Posix.read(Posix.java:189)
  at libcore.io.BlockGuardOs.read(BlockGuardOs.java:295)
  at libcore.io.IoBridge.read(IoBridge.java:558)
  at java.io.RandomAccessFile.read(RandomAccessFile.java:307)
  at com.example.ecommerce.util.ImageCache.getFromDiskCache(ImageCache.java:156)  <-- 关键行！
  at com.example.ecommerce.util.ImageCache.get(ImageCache.java:89)
  at com.example.ecommerce.adapter.ProductAdapter.onBindViewHolder(ProductAdapter.java:67)
  at androidx.recyclerview.widget.RecyclerView$Adapter.onBindViewHolder(RecyclerView.java:7068)
  at com.example.ecommerce.ui.ProductListActivity$1.onScrollStateChanged(ProductListActivity.java:45)
  at androidx.recyclerview.widget.RecyclerView.dispatchOnScrollStateChanged(RecyclerView.java:5229)
  at androidx.recyclerview.widget.RecyclerView.onTouchEvent(RecyclerView.java:3039)
  at android.view.View.dispatchTouchEvent(View.java:12513)
  ...（系统输入事件分发链）
```

关键发现分析：

1、线程状态：主线程状态为Native，表示正在执行JNI本地代码。

2、堆栈调用链：从下往上看，调用链非常清晰：

用户滑动列表（onTouchEvent）触发了滚动状态变化（onScrollStateChanged）

RecyclerView需要绑定新的ViewHolder（onBindViewHolder）

在绑定过程中，需要获取图片（ImageCache.get）

最终卡在了 ImageCache.getFromDiskCache方法的文件读取操作上（RandomAccessFile.read）

结论：在主线程中进行了同步的磁盘缓存读取操作，当用户快速滑动时，会频繁触发图片加载，而磁盘I/O操作被主线程同步调用，导致主线程阻塞。

步骤三：定位代码问题

查看对应的代码文件ImageCache.java：

```cs
public class ImageCache {
    // 问题代码：在主线程直接进行磁盘读取
    public Bitmap getFromDiskCache(String key) {
        File file = new File(cacheDir, key);
        RandomAccessFile raf = new RandomAccessFile(file, "r"); // 同步I/O操作
        byte[] data = new byte[(int) raf.length()];
        raf.read(data); // 这里会阻塞主线程！
        raf.close();
        return BitmapFactory.decodeByteArray(data, 0, data.length);
    }

    // 在Adapter中被调用
    public Bitmap get(String key) {
        Bitmap bitmap = getFromMemoryCache(key);
        if (bitmap == null) {
            bitmap = getFromDiskCache(key); // 在主线程调用！
        }
        return bitmap;
    }
}
```

步骤四：实施修复

解决方案：将磁盘缓存读取改为异步操作，使用内存缓存作为前端快速响应。

```java
public class ImageCache {
    private final LruCache<String, Bitmap> memoryCache;
    private final ExecutorService diskIOExecutor = Executors.newSingleThreadExecutor();

    // 改造为异步回调方式
    public void getAsync(String key, ImageLoadCallback callback) {
        // 1. 先检查内存缓存（快速，可在主线程执行）
        Bitmap memoryBitmap = getFromMemoryCache(key);
        if (memoryBitmap != null) {
            callback.onImageLoaded(memoryBitmap);
            return;
        }

        // 2. 磁盘读取移到后台线程
        diskIOExecutor.execute(() -> {
            Bitmap diskBitmap = getFromDiskCache(key);

            // 3. 切回主线程返回结果
            mainHandler.post(() -> {
                if (diskBitmap != null) {
                    // 放入内存缓存供下次快速使用
                    putToMemoryCache(key, diskBitmap);
                }
                callback.onImageLoaded(diskBitmap);
            });
        });
    }

    public interface ImageLoadCallback {
        void onImageLoaded(Bitmap bitmap);
    }
}
// 在Adapter中的使用方式改造
@Override
public void onBindViewHolder(ProductAdapter.ViewHolder holder, int position) {
    Product product = productList.get(position);

    // 设置占位图
    holder.imageView.setImageResource(R.drawable.placeholder);

    // 异步加载图片
    imageCache.getAsync(product.getImageUrl(), bitmap -> {
        if (bitmap != null) {
            holder.imageView.setImageBitmap(bitmap);
        }
    });
}
```

修复效果：图片加载不再阻塞主线程，列表滑动流畅，ANR问题得到解决。

### 6.2、如何系统性地对应用进行ANR测试？

ANR测试需要建立系统化的测试体系，以下是完整的测试方法论：

一、自动化静态检查

1.1、启用严格模式（StrictMode）

在Debug版本的Application中设置，检测主线程的磁盘和网络操作：

```cs
public void onCreate() {
   if (BuildConfig.DEBUG) {
       StrictMode.setThreadPolicy(new StrictMode.ThreadPolicy.Builder()
            .detectDiskReads().detectDiskWrites().detectNetwork()
            .penaltyLog().penaltyDeath() // 在测试中可以让违规操作直接崩溃
            .build());
    }
}
```

1.2、代码扫描工具

使用Android Studio的Lint检查"在主线程中执行耗时操作"的警告。

集成自定义的静态分析规则，检查是否在主线䅇调用已知的耗时API。

二、人工触发测试场景

构建专门的"ANR测试页面"，包含以下高风险操作：

![图片](assets/10-android-xingnenghexinzhanchang-anr-yichangjian/13-100000796.png)

三、自动化压力测试

3.1、Monkey测试

```apache
# 高强度随机事件测试
adb shell monkey -p your.package.name -v 10000 --throttle 50
# 特定事件比例（更多触摸和滑动事件）
adb shell monkey -p your.package.name --pct-touch 40 --pct-motion 25 -v 5000
```

3.2、自定义UI自动化测试

```javascript
// 使用Espresso或UI Automator编写重复压力测试
onView(withId(R.id.list)).perform(swipeUp(), swipeUp(), swipeUp()); // 快速连续滑动
onView(withId(R.id.refresh)).perform(click(), click(), click()); // 快速连续点击
```

四、性能profiling测试

4.1、Android Studio Profiler

```powershell
CPU Profiler：记录方法执行时间，找到主线程上的耗时方法。
Memory Profiler：监控内存泄漏和GC活动，确认是否因频繁GC导致ANR。
```

4.2.  Systrace系统级跟踪

```apache
# 捕获系统级性能数据
python systrace.py -a your.package.name -t 5 -o trace.html
```

分析帧率、CPU调度、主线程状态，找出系统级的瓶颈。

五、真实环境边界测试

低端设备测试：在低内存、低CPU性能的设备上测试。

网络模拟测试：使用网络模拟工具（如Charles）模拟2G/3G网络的高延迟环境。

多任务竞争测试：在后台运行多个应用，制造CPU、I/O资源紧张的环境。

六、线上监控验证

6.1、灰度发布验证：在小范围灰度发布时，密切监控ANR率变化。

6.2、A/B测试对比：对比优化前后版本的ANR率数据。

6.3、建立测试Checklist：静态代码检查通过（无主线程耗时操作警告）、StrictMode测试无违规、Monkey测试运行30分钟无ANR、性能Profiler显示主线程帧率稳定、低端设备核心场景操作流畅、线上监控ANR率符合预期目标。

通过这套系统化的测试方法，你可以在应用发布前主动发现并修复绝大多数潜在的ANR风险，确保线上用户的流畅体验。

## 七：Android ANR技术总结

通过对Android ANR从基础概念到实战优化的全面探讨，我们可以看到，解决ANR问题并非单一技巧的应用，而是一套涵盖编码规范、线程管理、资源调度、问题诊断和线上监控的完整方法论。其核心始终在于确保主线程的流畅运行。有效的ANR处理不仅要求我们在开发阶段遵守最佳实践，将耗时操作移出主线程，并谨慎处理多线程同步问题，更要求我们掌握强大的调试技能，能从traces.txt文件、系统日志及各种性能分析工具中快速定位问题根源。此外，建立完善的线上监控体系和关注如“用户感知ANR率”这类影响应用生态表现的核心指标也变得至关重要。将这套知识体系付诸实践，持续进行性能优化与测试，方能从根本上提升应用的响应速度与流畅度，为用户提供卓越的使用体验。
