# 深入理解 Android 卷I（邓凡平）

## 一、书籍速览

| 项目 | 内容 |
| --- | --- |
| 书名 | 深入理解 Android：卷I |
| 作者 | 邓凡平（ThunderSoft 中科创达，Framework 开发与维护） |
| 出版社 / 年份 | 机械工业出版社，2011.09 |
| ISBN | 978-7-111-35762-9 |
| 篇幅 | 正文 488 页（本 PDF 507 页，含封面、版权、前言、目录） |
| 源码基线 | Android 2.3（Gingerbread），部分内容参考 2.2 |
| 定位 | 中文世界第一部系统剖析 Android **Native 层 + 系统服务**的源码分析书，源自作者博客「深入解析 Android」系列 |
| 适合谁 | 想从应用层跨进 Framework / 系统层的 Android 工程师；做 ROM、HAL、性能优化、音视频、图形的同学 |
| 前置知识 | C/C++（尤其指针、引用计数、模板）、Linux 进程/线程/文件描述符/epoll、Java + JNI 基础、会看 Makefile |
| 一句话价值 | **它教的不是 Android 2.3 那套已经过时的代码，而是「如何读大型 C++ 系统源码」的方法论**：三板斧、精简流程、逐个击破 |

本总结的来源方式说明：原 PDF 为**纯图片扫描件，无文本层**，无法提取正文。本 md 的章节结构 100% 来自 PDF 自带的 188 条书签目录（已逐条核对，章节名与起始页码均为真实值）；具体的类名、方法名、调用链、数据结构，是结合 Android 2.3 AOSP 源码与该书公开发布的全文（作者曾在网络上全文转载）整理的领域知识还原，**页码可信，细节以源码为准**。

## 二、知识地图

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        应用层 / Java Framework                            │
│   MediaScanner(Ch2,10)  AudioTrack(Ch7)  Activity/View(Ch8)              │
└───────────────┬──────────────────────────────────────────────────────────┘
                │  JNI 桥  Ch2（JNIEnv / RegisterNatives / jstring / GC）
┌───────────────┴──────────────────────────────────────────────────────────┐
│                    Native 基础设施（本书真正的地基）                       │
│  Ch4 zygote+SystemServer   Ch5 常见类(RefBase/sp/wp, Thread, Looper)      │
│  Ch6 Binder(ProcessState/IPCThreadState/BpBinder/BBinder/SM)              │
└───────────────┬──────────────────────────────────────────────────────────┘
                │
┌───────────────┴──────────────────────────────────────────────────────────┐
│                         Native 系统服务                                   │
│  Ch7 Audio(AudioFlinger/AudioTrack/AudioPolicyService)                   │
│  Ch8 Surface(SurfaceFlinger/GraphicBuffer/Buffer 队列)                    │
│  Ch9 Vold(卷管理) + Rild(电话 RIL)                                         │
│  Ch10 MediaScanner(android.process.media)                                │
└───────────────┬──────────────────────────────────────────────────────────┘
                │
┌───────────────┴──────────────────────────────────────────────────────────┐
│        Ch3 init：一切进程的起点（解析 init.rc / 属性服务 / 拉起 service）   │
└──────────────────────────────────────────────────────────────────────────┘
```

一句话概括全书结构：**第 1 章准备，第 2 章打通 Java/Native 边界，第 3-6 章打地基（init、zygote、工具类、Binder），第 7-10 章用四块硬骨头练手（音频、图形、存储+通信、媒体扫描）**。

## 三、章节脉络与核心干货

### 第 1 章 阅读前的准备工作（p19）

| 小节 | 要点 |
| --- | --- |
| 1.1.1 Android 系统架构（p20） | 四层：Application / Framework / Libraries+Runtime / Linux Kernel；作者特别强调 **Android 不是 Linux 发行版**，它没有 glibc（用 bionic）、没有标准 init 脚本体系、没有 X11 |
| 1.1.2 本书的架构（p21） | 明确卷 I 侧重 **Native 层与系统服务**，卷 II 侧重 **Java 层 Framework** |
| 1.2 搭建开发环境（p22） | 下载 AOSP（repo init -b gingerbread）、`source build/envsetup.sh` + `lunch` + `make -j4`；提醒要装 JDK 5/6 与 32 位库 |
| 1.3.1 Source Insight（p26） | 当年读 AOSP 的标配工具，靠「符号跳转 + 调用关系树」啃代码 |
| 1.3.3 Busybox（p29） | 在 emulator/真机上补齐 shell 命令，方便调试 |

### 第 2 章 深入理解 JNI（p31）

**贯穿实例：MediaScanner**（`frameworks/base/media/java/android/media/MediaScanner.java`）。

| 层次 | 内容 |
| --- | --- |
| Java 层（p34） | `static { System.loadLibrary("media_jni"); }` → 加载 `libmedia_jni.so`；native 方法声明 `native_init / native_setup / scanFile / native_finalize` |
| JNI 层（p35） | `frameworks/base/media/jni/android_media_MediaScanner.cpp`，库加载后 VM 回调 `JNI_OnLoad` |

**静态注册 vs 动态注册（p36，核心考点）**

| 维度 | 静态注册 | 动态注册 |
| --- | --- | --- |
| 实现方式 | `javah` 生成头文件，函数名固定为 `Java_包名_类名_方法名` | `JNI_OnLoad` 中调用 `env->RegisterNatives(clazz, gMethods, numMethods)` |
| 查找时机 | **首次调用该 native 方法时**，VM 按名字去 so 里 `dlsym` 找，找不到就 `UnsatisfiedLinkError` | **so 加载时（System.loadLibrary 之后立刻）** 一次性注册完 |
| 首次调用开销 | 高（要查符号表） | 低（已在函数指针表中） |
| 签名长度 | 函数名超长，且包名含 `_` 需要 `\_1` 转义 | 函数名可随意命名，签名写在 `JNINativeMethod` 数组里 |
| Android 的选择 | 少量遗留代码 | **AOSP 主流做法**，MediaScanner 采用的就是动态注册 |

```cpp
// 动态注册三件套：方法表 + JNI_OnLoad 回调用
static JNINativeMethod gMethods[] = {
    {"native_init",  "()V",                         (void*)android_media_MediaScanner_native_init},
    {"scanFile",     "(Ljava/lang/String;JJ)V",     (void*)android_media_MediaScanner_scanFile},
};
jint JNI_OnLoad(JavaVM* vm, void*) {
    JNIEnv* env; vm->GetEnv((void**)&env, JNI_VERSION_1_6);
    jclass clazz = env->FindClass("android/media/MediaScanner");
    env->RegisterNatives(clazz, gMethods, NELEM(gMethods));
    return JNI_VERSION_1_6;
}
```

**其余核心点**

- 数据类型转换（p40）：`jstring/jobject/jint/jboolean`；引用类型是 `jobject` 族，`jclass` 也是 `jobject` 的子类。
- `JNIEnv`（p42）：**线程独有**，不能跨线程缓存；`JavaVM` 进程唯一，用 `AttachCurrentThread` 拿到本线程 `JNIEnv`；native 线程必须 Detach，否则线程泄漏 + JNI 局部引用表泄漏。
- 操作 `jobject`（p43）：`GetFieldID`/`GetObjectField` 拿成员，`GetMethodID`/`CallVoidMethod` 回调 Java 方法（JNI 层回调 Java 是「反向调用」的关键）。
- `jstring`（p45）：`GetStringUTFChars`/`ReleaseStringUTFChars`（必须成对释放）；Java 内部是 **UTF-16**，JNI 的 "UTF" 是 **Modified UTF-8**（`\0` 编码成 0xC0 0x80），与标准 UTF-8 不等价。
- 类型签名（p46）：`V/Z/B/C/S/I/J/F/D`，对象 `L全限定名;`，数组 `[`；方法签名 `(参数)返回值`，如 `(Ljava/lang/String;J)V`。
- 垃圾回收（p47）：**Local Reference**（默认，native 方法返回后自动释放，局部引用表一般有容量上限）、**Global Reference**（`NewGlobalRef` 手动释放，可跨线程跨调用持有）、**Weak Global Reference**（`NewWeakGlobalRef`，不阻止 GC，需 `IsSameObject` 判活）。
- 异常处理（p50）：native 层抛的异常**不会立刻中断 native 代码**，而是挂起；必须 `ExceptionCheck`/`ExceptionOccurred` 检查，处理完 `ExceptionClear`，返回 Java 后 VM 才抛出；异常未清除时绝大多数 JNI 调用行为未定义。

### 第 3 章 深入理解 init（p51）

init 是**用户空间第一个进程**（pid=1），源码 `system/core/init/init.c`。

| 小节 | 核心 |
| --- | --- |
| 3.2.1 解析配置文件（p56） | 按行解析 `init.rc` → 关键字分派表（`KEYWORD` 宏：on / service / import ...）→ 构建 **action_list / service_list / action_queue** 三个链表 |
| 3.2.2 解析 service（p60） | `service` 段生成 `struct service`，含 name、args、SVC_* flags、onrestart 动作链表 |
| 3.2.3 init 控制 service（p66） | `service_start` / `service_stop` / `service_reset`；`signal_init` 收 `SIGCHLD`，`wait_for_one_process` 处理重启（`oneshot` / `onrestart`） |
| 3.2.4 属性服务（p70） | `property_init` + `property_set/property_get`；`handle_property_set_fd` 处理来自客户端的 `ctl.start/ctl.stop` 控制请求；`persist.` 前缀写入 `/data/property` 持久化 |

**init.rc 语法（四类元素，务必分清）**

| 元素 | 关键字 | 说明 |
| --- | --- | --- |
| Action（动作） | `on <trigger>` | 一个触发条件，如 `on boot`、`on early-init`、`on property:sys.boot_completed=1` |
| Command（命令） | Action 下缩进的行 | `mkdir`、`chmod`、`write`、`start`、`class_start`、`symlink` 等 |
| Service（服务） | `service <name> <path> [args]` | 声明一个守护进程，如 servicemanager、zygote、vold、rild |
| Option（选项） | Service 下缩进的行 | `user`/`group`/`oneshot`/`disabled`/`critical`/`socket`/`onrestart`/`class` |

```rc
on boot                                  # Action：boot 触发器
    mkdir /data/dalvik-cache 0771 system system   # Command
    class_start default                  # Command：批量拉起

service servicemanager /system/bin/servicemanager   # Service
    user system                          # Option
    critical                             # Option：4 分钟内重启 4 次则进 recovery
    onrestart restart zygote             # Option：联动
    onrestart restart media              # Option

service zygote /system/bin/app_process -Xzygote ... --zygote --start-system-server
    socket zygote stream 666             # Option：创建 /dev/socket/zygote
    onrestart write /sys/android_power/request_state wake
```

**init 的主循环（for(;;) 里的四件事）**：`execute_one_command`（执行动作队列）→ `restart_processes`（重启死掉的 service）→ 处理 `property_set_fd`（属性请求）→ 处理 `signal_fd`（SIGCHLD）。2.3 时代 `ueventd` 已作为 init 的一个「变身」分支存在（`/sbin/ueventd` 与 init 同一份二进制）。

### 第 4 章 深入理解 zygote（p79）

| 小节 | 核心 |
| --- | --- |
| 4.2.1 AppRuntime（p81） | `app_process` 的 main → 创建 `AppRuntime`（继承 `AndroidRuntime`）→ `startVm`（启动 Dalvik）→ `startReg`（注册系统 JNI，`gRegJNI[]` 表）→ 调用 `ZygoteInit.main` |
| 4.2.2 Welcome to Java World（p86） | `ZygoteInit.main`：`registerZygoteSocket`（监听 `/dev/socket/zygote`）→ `preloadClasses`（`/system/etc/preloaded-classes`，约 2000+ 个类）→ `preloadResources` → `startSystemServer` → `runSelectLoopMode` |
| 4.3 SystemServer（p92） | fork 出来的子进程走 `handleSystemServerProcess` → `RuntimeInit.zygoteInit` → `invokeStaticMain("com.android.server.SystemServer")`；`main` 里先 `init1`（native `system_init`，初始化 SensorService/SurfaceFlinger 等 native 服务并回调 `init2`）→ `init2` 起 `ServerThread` 批量创建 Java 系统服务 |
| 4.4 zygote 分裂（p102） | AMS 侧 `Process.start` → `startViaZygote` → 拼参数（`--runtime-init`、`--setuid=`、`--nice-name=`）写进 socket；zygote 侧 `ZygoteConnection.runOnce` 解析参数 → `forkAndSpecialize`（fork + setuid + 关闭 socket + `nice`）→ 子进程 `handleChildProc`（走 `RuntimeInit` 或 `RuntimeInit.zygoteInit`） |

**为什么要用 zygote**：所有 Android 应用进程共享**已预加载的 class 与资源**的那份内存（fork 的 COW 语义），省掉每个应用都跑一遍类加载的几十~几百毫秒，也省内存。这就是「受精卵」名字的由来。

| 4.5 拓展思考 | 要点 |
| --- | --- |
| 4.5.1 虚拟机 heapsize（p106） | `dalvik.vm.heapgrowthlimit` / `dalvik.vm.heapsize` 决定单进程堆上限，`largeHeap` 只是提高上限不是免死金牌 |
| 4.5.2 开机速度优化（p107） | 精简 `preloaded-classes`、把服务延迟启动、减少开机扫描 |
| 4.5.3 Watchdog（p108） | SystemServer 内部的看门狗线程：`addMonitor` 注册被监控服务，`monitor()` 拿锁探活；超时（2.3 为 30 秒量级）触发 `Slog` + 打印 `/data/anr/traces.txt` + 重启 system_server |

### 第 5 章 深入理解常见类（p113）

#### 5.2 RefBase、sp、wp（p114）：「三板斧」

| 板斧 | 内容 |
| --- | --- |
| 第一板斧 初识影子对象（p114） | `RefBase` 内部有一个 `weakref_impl* mRefs`（影子对象），真正的强弱计数 `mStrong/mWeak/mFlags` 都放在它身上；`sp<T>` 里只存目标对象指针 `m_ptr`，通过 `m_ptr->mRefs` 操作计数 |
| 第二板斧 由弱生强（p121） | `wp<T>::promote()` → `m_refs->attemptIncStrong()`：只有 `mStrong > 0` 或对象生命周期是 `OBJECT_LIFETIME_WEAK/FOREVER` 时才可能成功，失败返回 `sp<T>(NULL)` |
| 第三板斧 破解生死魔咒（p124） | `decStrong` 时按 `mFlags` 决定：强引用归零是否 delete 对象、弱引用归零是否 delete 影子对象 |

`mFlags` 三种生命周期：

| Flag | 含义 | 典型用途 |
| --- | --- | --- |
| `OBJECT_LIFETIME_STRONG`（默认） | 强计数归 0 就 delete 目标对象，弱引用只能 `promote` 失败 | 绝大多数普通对象 |
| `OBJECT_LIFETIME_WEAK` | 由**弱计数**决定对象生死，强计数归 0 不删除 | Binder 实体（`BBinder`）场景，允许「对象还活着但没有强引用」 |
| `OBJECT_LIFETIME_FOREVER` | 永不自动删除，完全手工管理 | 单例、进程级常驻对象 |

`LightRefBase`（p126）：**只有强计数**、`mCount` 直接内联在对象里，没有影子对象，更轻；`sp<LightRefBase子类>` 不支持 `wp`。

**为什么 Android 要自己造一套**（对比 `std::shared_ptr`）：

| 维度 | `sp/wp` | `std::shared_ptr` |
| --- | --- | --- |
| 弱引用 | `wp` 是**一等公民**，与 `sp` 同层设计 | `weak_ptr` 需配合 `enable_shared_from_this`，控制块结构不同 |
| 对象生命周期策略 | 可通过 `extendObjectLifetime` 切换强/弱/永久三种 | 只有一种 |
| 侵入性 | `RefBase` 是**侵入式**，对象自己携带计数，可 `getStrongCount()` 调试 | 非侵入式（也有侵入版），调试不便 |
| 与 Binder 耦合 | `sp<IBinder>` / `wp<IBinder>` 是整个 Binder 对象生命周期管理的基石，`flatten_binder` 依赖它 | 无 |
| 体积/依赖 | 不依赖 STL，当年 bionic 的 STL 支持很弱 | 依赖 libstdc++ |

#### 5.3 Thread 及常用同步类（p127）

- 5.3.1 一个变量引发的思考（p127）：以 `Thread` 中一个成员变量的读写切入，讨论多线程下**内存可见性与操作原子性**，引出 `volatile` 不能替代锁、以及 Android 的原子操作封装（`android_atomic_add` / `android_atomic_cmpxchg`）与内存屏障。（具体变量名以原书源码为准。）
- 5.3.2 常用同步类（p132）：`Thread`（`threadLoop` 返回 false 退出循环、`run` 可带 `mCanCallJava` 决定是否 attach 到 VM）、`Mutex`（pthread_mutex 封装，含 `Autolock`）、`Condition`（`wait` / `waitRelative` / `signal` / `broadcast`）、`Barrier`、`ReadWriteLock`。**Mutex + Condition 是 Native 层的生产者-消费者标配**（AudioFlinger 的 Buffer 交换就用它）。

#### 5.4 Looper 和 Handler（p139）

| 组件 | 关键 |
| --- | --- |
| `Looper.prepare`（p140） | 创建 `MessageQueue`，`mQueue` 与线程 TLS 绑定；一个线程只能有一个 Looper |
| `Looper.loop` | 死循环 `queue.next()` → `msg.target.dispatchMessage(msg)` → `msg.recycle()` |
| `MessageQueue`（底层） | `nativeInit` 创建 NativeMessageQueue → `Looper(native)` → **epoll** 机制；`nativePollOnce` 在没消息时 `epoll_wait` 挂起（不占 CPU），有消息/事件时唤醒 |
| `Handler`（p142） | `sendMessage` → `enqueueMessage`（按 `when` 插入链表）→ `dispatchMessage`（优先 `msg.callback`，其次 `mCallback`，最后 `handleMessage`） |
| 同步关系（p145） | 生产者（任意线程 send）与消费者（Looper 线程）之间靠 `synchronized(this)` + `nativeWake`（写 eventfd/pipe 唤醒 epoll）协同 |
| `HandlerThread`（p147） | 一个自带 Looper 的线程，`getLooper()` 会阻塞等待 Looper 就绪；IntentService 的实现基础 |

### 第 6 章 深入理解 Binder（p148）

#### 6.2 庖丁解 MediaServer（p150）

```
main()                                    main_mediaserver.cpp
  → ProcessState::self()                  单例，打开 /dev/binder，mmap 内核缓冲区
  → defaultServiceManager()               → getContextObject(NULL) → getStrongProxyForHandle(0)
                                            → BpBinder(0) → interface_cast<IServiceManager>
  → MediaPlayerService::instantiate()
      → defaultServiceManager()->addService("media.player", new MediaPlayerService)
          → Parcel::writeStrongBinder(flatten_binder)  // 把 BBinder 拍平成 flat_binder_object
          → IPCThreadState::self()->transact(ADD_SERVICE_TRANSACTION)
              → writeTransactionData(BC_TRANSACTION) → waitForResponse()
                  → ioctl(fd, BINDER_WRITE_READ, &bwr)
  → ProcessState::startThreadPool()       spawnPooledThread → joinThreadPool
  → IPCThreadState::joinThreadPool()      BC_ENTER_LOOPER → talkWithDriver 循环
```

| 关键类 | 角色 |
| --- | --- |
| `ProcessState` | **进程单例**，负责打开 `/dev/binder`、`mmap` 一块（约 1MB-8KB 之间，2.3 为 binder 驱动默认 1M 左右）内核共享缓冲区、`mHandleToObject` 表 |
| `IPCThreadState` | **线程单例**（TLS），负责真正和驱动说话：`transact` / `waitForResponse` / `talkWithDriver` / `executeCommand`（处理 BR_* 命令） |
| `BpBinder` | 客户端代理，`mHandle` 是驱动侧的引用句柄；`transact` 转交 `IPCThreadState` |
| `BBinder` | 服务端实体，`onTransact(code, data, reply, flags)` 分发业务 |
| `Parcel` | 序列化容器，`writeStrongBinder` / `readStrongBinder` 负责 Binder 对象的扁平化与还原 |
| `flat_binder_object` | 驱动侧描述 Binder 的结构：`type`（BINDER/WEAK_BINDER/HANDLE/WEAK_HANDLE/FD）、`binder`、`cookie` |
| `binder_transaction_data` | 一次事务的载体：`target.handle` / `cookie`、`code`、`flags`（TF_ONE_WAY）、`data_size`、`data.ptr.buffer`、`offsets` |

#### 6.3 服务总管 ServiceManager（p170）

- **handle = 0**：ServiceManager 是「第 0 号 Binder 引用」，驱动在 `binder_init` 时特殊创建，因此 **任何进程不需要先查询就能拿到它**（`getStrongProxyForHandle(0)`），这是「先有鸡还是先有蛋」的解法——**Binder 世界的 DNS 服务器不需要域名**。
- 源码是独立可执行程序 `servicemanager` + `binder.c`，`binder_loop` 里 `binder_parse`，命令码：`SVC_MGR_GET_SERVICE` / `ADD_SERVICE` / `LIST_SERVICES` / `CHECK_SERVICE`。
- `do_add_service`：权限检查（`allowed` 名单，uid 与声明的 `allowed[]` 比对）、检查重名、插入 `svclist` 链表、`svcinfo_death` 注册死亡通知（服务端进程死了要摘除）。
- **存在的意义（p176）**：解耦「服务名」与「进程地址」。服务提供方的进程可以重启、地址可以变，客户端永远只按名字查；同时 SM 提供一层**权限与可见性**的集中管控。

#### 6.4 MediaPlayerService 和它的 Client（p176）

- 查询：`getService("media.player")` → `interface_cast<IMediaPlayerService>` → `BpMediaPlayerService`。
- 子承父业（p177）：`create(...)` 返回一个**新的 Binder 对象**（`Client`，继承 `BnMediaPlayer`），服务端在 `BnMediaPlayerService::onTransact` 的 `CREATE` 分支里 `new Client(...)` 并 `reply->writeStrongBinder(client)`；客户端 `readStrongBinder` 后拿到的是这个 Client 的代理。这就是「**一个服务可以有多个子 Binder 对象，Binder 引用可以嵌套传递**」。

#### 6.5 拓展思考（p180）

| 主题 | 要点 |
| --- | --- |
| 6.5.1 Binder 和线程（p180） | 服务端进程由驱动按需 `spawnPooledThread` 拉起 binder 线程；`DEFAULT_MAX_BINDER_THREADS = 15`（超出则不再新建，请求排队）；发起同步 `transact` 的调用线程会阻塞在 `waitForResponse`，所以**业务线程不要在主线程同步调用耗时 Binder** |
| 6.5.2 有人情味的讣告（p181） | `linkToDeath(DeathRecipient)`：客户端注册 → 驱动在实体死亡时发 `BR_DEAD_BINDER` → `sendObituary` → 回调 `binderDied()` → 客户端应 `unlinkToDeath` 并回 `BC_DEAD_BINDER_DONE`，否则驱动一直持有资源 |
| 6.5.3 匿名 Service（p183） | **不在 ServiceManager 注册、没有名字**的 Binder，通过已建立的 Binder 连接用 `writeStrongBinder` 传给对端（如 MediaPlayerService 的 `Client`、Window 的 `IWindow`）。好处：不占用全局命名空间、天然只对持有者可见，更安全 |

#### 6.6 学以致用（p184）

- 纯 Native Service（p184）：不经过 Java，`BnXXX` + `BBinder` 直接 `addService`。
- aidl（p187）：`IXXX.aidl` → aidl 工具生成 `IXXX.java`，内含 `Stub`（服务端，`asInterface`/`onTransact`）与 `Stub.Proxy`（客户端，`mRemote.transact`）；这是 Java 层 Binder 的标准写法。

### 第 7 章 深入理解 Audio 系统（p191）

```
Java: AudioTrack.write()
  → android_media_AudioTrack（JNI）
  → AudioTrack(native): getOutput → AudioFlinger::createTrack
       → AudioFlinger 创建 Track（MixerThread 里挂一个 Track）
       → 分配共享内存（ashmem），头部是 audio_track_cblk_t（控制块）
       → 返回 TrackHandle（一个 Binder 对象）给客户端
  → AudioTrack 通过 IMemory 拿到共享内存指针，后续 write() 直接写共享内存（零拷贝）
  → AudioFlinger::MixerThread::threadLoop：prepareTracks → AudioMixer 混音 → AudioStreamOut->write（HAL）→ ALSA 驱动
```

| 模块 | 关键 |
| --- | --- |
| `AudioTrack`（Java p197 / Native p206） | 三种模式 `MODE_STATIC`/`MODE_STREAM`；`write` 最终落到共享内存环形缓冲；`AudioTrack` 实际是生产者 |
| `AudioFlinger`（p218） | 在 `mediaserver` 进程中 `instantiate`；核心是**若干个工作线程**：`PlaybackThread`（基类）、`MixerThread`（混音）、`DirectOutputThread`（直通，不混音）、`DuplicatingThread`（p280，一路输入多路输出，用于铃声+外放+蓝牙同时响） |
| `audio_track_cblk_t`（p248） | **无锁环形 FIFO 控制块**，放在共享内存头部。`user` 是写指针、`server` 是读指针；生产者用 `framesAvailable()` + `obtainBuffer` 拿可写区，写完 `releaseBuffer`；消费者 `framesReady()`。整个播放链路**不在 Binder 上搬运音频数据**，Binder 只传控制命令与共享内存句柄 |
| `AudioPolicyService`（p252） | 策略大脑：`AudioPolicyManagerBase` 管理 `routing_strategy`（媒体/通话/铃声/通知等）→ `getOutput` 选 output → `setOutputDevice` 选设备；`AudioTrack` 创建时会反过来问 APS 要一个 output（p263），这就是「重回 AudioTrack」 |
| 声音路由实例（p269） | 插耳机/接蓝牙 → 内核 `uevent` → `AudioPolicyService` 收到设备状态变化 → 重新 `getDeviceForStrategy` → `setOutputDevice` → `AudioFlinger` 切 output（可能触发 `invalidate` 重开线程） |

### 第 8 章 深入理解 Surface 系统（p291）

| 小节 | 核心 |
| --- | --- |
| 8.2 Activity 的显示（p293） | `Activity.attach` → 创建 `PhoneWindow`/`DecorView` → `ViewRoot`（`ViewRootImpl` 前身）→ `IWindowSession.add()` 向 WMS 注册窗口 → 获得 `Surface`；UI 绘制走 `ViewRoot.performTraversals` → `draw()` → `Canvas` → `Surface` |
| 8.3 初识 Surface（p315） | Surface 本质是**一块图形缓冲区的生产者端句柄**；通过 `writeToParcel` 可以跨进程传递（p349），这是「Surface 乾坤大挪移」的实质：传的是 `ISurface` 的 Binder 引用 + 元数据 |
| 8.4.2 `SurfaceComposerClient`（p333） | 客户端与 SurfaceFlinger 的**会话**（每进程通常一个），创建时通过 `ISurfaceComposer::createConnection` 拿到 `ISurfaceComposerClient` |
| 8.4.3 `SurfaceControl`（p338） | 由 `SurfaceComposerClient::createSurface` 返回，持有 `ISurface` 与 `ISurfaceComposerClient`，负责 `setPosition/setLayer/setSize/setAlpha/show/hide`——**SurfaceFlinger 的控制平面** |
| 8.4.5 `lockCanvas/unlockCanvasAndPost`（p353） | `lockCanvas` → `dequeueBuffer`（向 Buffer 队列申请一块可写 GraphicBuffer）→ 得到 `SkCanvas`；`unlockCanvasAndPost` → `queueBuffer`（交还给队列，通知消费者） |
| 8.4.6 `GraphicBuffer`（p362） | 图形缓冲区本体，`GraphicBufferAllocator` 通过 **gralloc HAL** 分配（2.3 时代底层是 ashmem + pmem 或 GPU 驱动），支持 `lock`/`unlock` 拿到虚拟地址；跨进程传递靠 `flatten`（文件描述符 + 尺寸 + 格式） |
| 8.5 `SurfaceFlinger`（p371） | 在 `system_init` 中创建；`threadLoop` 里：`waitForEvent`（等 VSync/事务）→ `handleTransaction`（p386）→ `handlePageFlip`（取新帧）→ `handleRepaint`（合成）→ `postFramebuffer`（送显示） |
| 8.5.3 Transaction（p386） | 客户端的 `setPosition` 等并不立即生效，而是记在 layer 的 `currentState` 里，等下一次 `handleTransaction` 统一提交到 `drawingState`，并用 `setTransactionFlags` 通知 SF 线程——**典型的「双状态 + 批量提交」设计**，避免逐次改属性导致画面撕裂 |
| 8.6.1 CB 对象（p395） | Surface 系统里存在大量**双向 Binder 回调**（Client↔SurfaceFlinger）：SF 需要通知客户端 buffer 已释放、需要接收客户端的事务；这些回调对象（callback binder）+ 死亡通知构成一套完整的生命周期闭环 |

一句话：**Surface 系统的三层结构是「`SurfaceComposerClient`（会话）/ `SurfaceControl`（控制）/ `Surface`（数据）」，数据用共享内存（GraphicBuffer），控制用 Binder。**

### 第 9 章 深入理解 Vold 和 Rild（p413）

#### 9.2 Vold（p414）：卷管理守护进程

```
内核 uevent（sdcard 插入）
  → NetlinkManager          Netlink socket（NETLINK_KOBJECT_UEVENT）收 uevent
  → VolumeManager           handleBlockEvent → 匹配 /etc/vold.fstab 里的 Volume 描述
  → CommandListener         通过 /dev/socket/vold 与 Java 层 MountService 通信（FrameworkListener/SocketListener）
  → MountService            NativeDaemonConnector 发 "volume mount /mnt/sdcard"，并把结果广播出去
```

| 模块 | 职责 |
| --- | --- |
| `NetlinkManager`（p418） | 建立 Netlink socket 监听内核 `uevent`（ACTION=add/remove、DEVPATH、MAJOR/MINOR） |
| `VolumeManager`（p426） | 管理 `Volume`（`DirectVolume`）对象，决定挂载点、执行 `mount/umount/format`，处理 SD 卡的 `ums`（大容量存储）切换 |
| `CommandListener`（p432） | 基于 `FrameworkListener`（`SocketListener` 子类），提供命令子集：`volume`、`share`、`storage`、`asec`、`obb` 等；结果通过 socket 回传给 Framework |
| 9.4.1 存储知识（p477） | 补充 MMC/SD、分区表、文件系统（VFAT/ext4）等嵌入式存储常识 |

#### 9.3 Rild（p446）：电话 RIL 守护进程

| 阶段 | 函数 | 说明 |
| --- | --- | --- |
| 事件循环 | `RIL_startEventLoop`（p450） | `libril` 内部 `ril_event` 机制（`ril_event_set` / `ril_event_add` / `ril_timer_add`），基于 `select` 多路复用；`eventLoop` 线程 + `listen` 回调 |
| 厂商库初始化 | `RIL_Init`（p455） | `dlopen` 打开 `libreference-ril.so`（或厂商的 `libril-xxx.so`），返回 `RIL_RadioFunctions`（`onRequest` / `onStateRequest` / `supports` / `onCancel` / `getVersion`），建立 `s_callbacks` |
| 注册 | `RIL_register`（p462） | 把 `RIL_RadioFunctions` 挂到 `libril`，创建监听 socket（`rild` / `rild-debug`），成为服务端，等待 Java 层 `RILJ`（`com.android.internal.telephony.RIL`）连接 |
| 请求模型 | `RequestInfo` | 每个请求带 `token`，`onRequest` 转成 AT 命令发给 modem（AT 通道），响应/主动上报（unsolicited，如来电、信号变化）原路回传 |

**Rild 三层结构**：`rild`（可执行入口）→ `libril`（通用框架：event loop + socket + 请求分发）→ `libreference-ril`（厂商实现：AT 命令收发）。Java 侧的 `Phone`/`RILJ` 通过 socket 与 `rild` 通信，**不是 Binder**——这是历史原因（RIL 要早于 Binder 生态，且要 modem 侧快速响应）。

### 第 10 章 深入理解 MediaScanner（p482）

| 小节 | 核心 |
| --- | --- |
| 10.2 `android.process.media`（p483） | 一个独立进程，承载 `MediaScannerService`（MSS）与 `MediaProvider`；`MediaScannerReceiver`（MSR，p484）监听 `ACTION_BOOT_COMPLETED`、`ACTION_MEDIA_MOUNTED` 等广播，拉起扫描 |
| 10.3.1 Java 层（p490） | `MediaScanner.scanDirectories` → `preScan`（把 DB 里已有条目标记为待验证）→ `scanFile` → `postScan`（清理消失的文件、更新专辑/艺术家聚合表）|
| 10.3.2 JNI 层（p494） | `android_media_MediaScanner.cpp`：JNI 层调用 native `MediaScanner`（`libmedia`），并通过 `MyMediaScannerClient` 反向回调 Java 的 `scanFile/addSqliteEntry/handleStringTag`——**第 2 章 JNI 知识的实战应用**，是本书首尾呼应的设计 |
| 10.3.3 `PVMediaScanner`（p497） | 基于 PacketVideo / OpenCORE 的实际扫描器实现（`Stagefright` 后来取代了它），负责解析 mp3/mp4 等文件的元数据 |
| 10.4.1 `MediaScannerConnection`（p504） | 应用层常用的「连接媒体扫描服务并请求扫描单个文件」的封装，本质是 bind 一个远端 Service |

## 四、精华提炼

1. **JNI 是 Android 的任督二脉**：Java 层只负责声明，真正的系统能力在 native；`JNI_OnLoad` + `RegisterNatives` 是 AOSP 的标准姿势。
2. **`JNIEnv` 是线程的，`JavaVM` 是进程的**：在 native 线程回调 Java 必须先 `AttachCurrentThread`，用完 `DetachCurrentThread`。
3. **init 的三张表**：`service_list` / `action_list` / `action_queue`；主循环只做四件事：执行命令、重启服务、处理属性、处理 SIGCHLD。
4. **`ctl.start` 属性就是 start service**：`property_set("ctl.start", "zygote")` 能被 init 拦下来变成一次 `service_start`，这是 Framework 反向控制 native 守护进程的关键通道。
5. **zygote 的价值是「预加载 + fork」**：把类加载和资源配置做一次，剩下的靠 COW 共享；`--start-system-server` 让它顺手把 SystemServer 也 fork 出来。
6. **`sp` 管生死，`wp` 管观察**：`sp` 让对象活着，`wp` 不延长寿命只提供 `promote()` 的一次性升级机会，是破解循环引用的手段。
7. **`RefBase` 的计数在影子对象里**：这是为了支持「对象已死但影子还在」的 `OBJECT_LIFETIME_WEAK` 场景，也是 Binder 实体生命周期管理的基础。
8. **Binder 一次拷贝**：数据从发送方用户空间拷到内核的 `binder_mmap` 缓冲区，接收方直接映射读取——对比管道/Socket 的两（四）次拷贝，这是 Binder 性能的核心。
9. **ServiceManager 的 handle 恒为 0**：由驱动在初始化时创建，是所有 Binder 通信的起点，也是唯一的「不需要查找就能拿到」的引用。
10. **Binder 上只跑控制流，大块数据走共享内存**：Audio 用 `audio_track_cblk_t`，Surface 用 `GraphicBuffer`，Binder 只传句柄和命令。
11. **`audio_track_cblk_t` 是无锁环形队列**：生产/消费双方靠 `user`/`server` 指针在共享内存上协同，是「高频数据流不上 Binder」的样板。
12. **SurfaceFlinger 的 Transaction 是双状态批量提交**：属性改到 `currentState`，`handleTransaction` 时统一落到 `drawingState`，与 VSync 对齐。

## 五、知识点扩展（超出原书，延伸到当下）

> 标注：**【原书】** = Android 2.3 时代书中内容；**【扩展】** = 现代 AOSP 的演进。

### JNI【原书 Ch2】

| 扩展点 | 说明 |
| --- | --- |
| `@FastNative` / `@CriticalNative`（Android 8+） | 在 Java native 方法上加注解，**减少 JNI 调用的额外开销**。`@FastNative`：跳过部分 JNI 检查，允许在 native 里做阻塞 IO，但**不能**访问 `jobject` 之外的重对象或调用慢 JNI 函数；`@CriticalNative`：更快，限制更严——**不能**有任何 JNI 函数访问、不能抛异常、必须用静态注册且参数不能是 `jobject`（只能是基本类型/jlong 句柄）。两者都**不支持** `CheckJNI` 环境的完整校验 |
| `CheckJNI` → ART 的 `-Xcheck:jni` | 老版本要刷 `ro.kernel.android.checkjni` 或重启才能开 CheckJNI；**Android 8 以后默认对所有 debuggable 应用开启 CheckJNI**（`adb shell setprop debug.checkjni 1` 已废弃），非法 JNI 使用会在 log 里报 `JNI DETECTED ERROR` |
| 现代注册写法 | AOSP 广泛使用 `RegisterMethodsOrDie`、`FindClassOrDie`、以及 `libnativehelper` 的 `jniRegisterNativeMethods`；Android 12+ 大量 JNI 代码被改写到 Rust（`librustutils` / `android_logger`），Java↔Rust 仍走 JNI |
| Native 层调试 | `adb shell setprop debug.atrace.tags.enableflags 0` 之外，用 `heapprofd` / `perfetto` 抓 native 栈；`JNI` 崩溃看 `tombstone` |

### init【原书 Ch3】

| 扩展点 | 说明 |
| --- | --- |
| `init.rc` 拆分（Android 7/8 Treble） | 不再是单个 `init.rc`：`/system/etc/init`（系统）、`/vendor/etc/init`（厂商）、`/odm/etc/init`（ODM）、`/product/etc/init`；每个分区的 hal 服务在自己的 `.rc` 里声明，实现**系统与厂商的解耦** |
| 第二阶段的 init（Android 10+） | init 分 `FirstStageMain`（早期挂载、创建 `/dev`、加载内核模块）与 `SetupSelinux` + `SecondStageMain`（解析 rc、启动属性服务），中间有 SELinux 加载与 `apex` 挂载 |
| `apex`（Android 10+） | **APEX 包**（`.apex` 文件）把 bionic、art、conscrypt 等模块变成可独立更新的分区镜像；`apexd` 负责挂载，init 通过 `apexd` 的回调在 APEX 就绪后触发后续动作 |
| `ueventd` 独立化 | 现在 `ueventd.rc` 与 `/vendor/ueventd.rc` 分开，负责 `/dev` 节点权限与 `sysfs` 属性；冷启动还有 `ueventd` 的 "coldboot" 并行化优化 |
| Rust 化的 init（Android 12+） | AOSP 把 init 里的部分模块（如 `android_logger`、`property_info_parser`、部分 `Action`/`Service` 解析）改写成 Rust，出于内存安全考虑 |
| 属性服务重写 | `property_service` 现在基于 `PropertyInfoArea` 与 `socket` 的 `PROP_MSG_SETPROP2`；`persist.sys.` 之外还引入了 `persist.` 的 `property_info` 树做 **SELinux 上下文与类型校验** |

### 智能指针【原书 Ch5.2】

| 扩展点 | 说明 |
| --- | --- |
| 现代 AOSP 仍在用 | `sp<IBinder>`、`wp<IBinder>`、`sp<Surface>`、`sp<ANativeWindow>` 在 libbinder / libgui / SF 里仍是主力；`RefBase` 未被移除 |
| 但也确实在迁移 | 新代码（尤其 `libbinder_ndk` 与一些 HAL C++）逐步用 `std::shared_ptr` / `std::unique_ptr`；Android 的 C++ 编码规范允许 STL 后，新模块倾向标准库 |
| 调试技巧 | `RefBase::getStrongCount()` 可临时打印强引用数排查泄漏；`dumpsys` 类命令、`lshal`、`libmemunreachable` 可辅助定位 native 泄漏 |
| 循环引用的现代解法 | 业务侧仍推荐 `wp` 打破环；native 侧也可以用 `std::weak_ptr`，但在 Binder 对象上 `wp<IBinder>` 更自然（因为 `IBinder` 本身继承 `RefBase`） |
| `wp::promote()` 的坑 | `promote()` 失败不代表「对象不可用」——在 `OBJECT_LIFETIME_WEAK` 下对象可能还活着但没有强引用；对 `IBinder` 的正确姿势是 `sp<IBinder> b = mWeak.promote(); if (b == nullptr) return;` |

### 日志【原书 Ch3.2.4 / 提及】

- **【原书】** Android 2.3 用的是 **`logger` 内核驱动**（`/dev/log/main`、`/dev/log/radio`、`/dev/log/events`、`/dev/log/system`），环形缓冲区在内核。
- **【扩展】** Android 5.0（Lollipop）起 `logger` 驱动被移除，改为用户态守护进程 **`logd`**：`liblog` 通过 **socket**（`/dev/socket/logdw`）写入，`logd` 维护环形缓冲并提供 `logdr` 读取、`logcat` 是客户端。**好处是不再有内核 ABI 负担，可以做权限裁剪与多缓冲策略**。
- **【扩展】** Android 11+ 引入**日志速率限制**（`logd` 对 chatty UID 做 `prune`，防止一个应用刷爆日志导致其他应用日志被挤掉）；`logcat -p`/`--pid` 过滤、`log.statistics`、以及 `logcat` 的 `prune` 策略可用 `setprop logd.logpersistd.size` 之类调整。
- **【扩展】** 应用层写日志 `Log.d` → `liblog` → `logd`；native 侧 `__android_log_write`（`<android/log.h>`）走同一条路。

### Binder【原书 Ch6】

| 扩展点 | 说明 |
| --- | --- |
| Treble 三套驱动（Android 8+） | `/dev/binder`（Framework↔App，传统用法）、`/dev/hwbinder`（Framework↔Vendor HAL，HIDL 用）、`/dev/vndbinder`（Vendor 进程之间，绑 `vndservicemanager`）。三者**互不通用**，进程必须自己指定打开哪个 |
| `libbinder_ndk` | Android 10+ 提供稳定的 **NDK 版 Binder**（`AIBinder_*` / `AIBinder_Class`），配合 **stable AIDL**，让 vendor 模块可以独立于 Android 版本升级（VINTF 冻结接口） |
| Stable AIDL | AIDL 接口声明 `version` 与 `hash`，接口变更必须保持向后兼容，成为 HAL 的官方接口语言（HIDL 在 Android 11 后逐步被 AIDL 取代） |
| Binder 冻结（Android 11+） | `BinderProxy` 支持 `freeze`：被冻结的进程（cached）发出的阻塞式 Binder 调用会被内核直接返回错误，避免后台进程「诈尸」拖慢前台 |
| oneway 与异步 | `TF_ONE_WAY`（AIDL 的 `oneway`）不阻塞不等待回复，但**每个进程有异步事务缓冲区配额**，写爆会 `TransactionTooLargeException` 或阻塞 |
| 事务大小限制 | Binder 事务缓冲区通常是 **1MB**（`BinderInternal` / 驱动 `binder_mmap`），但真正可用要扣掉其他开销，常见安全值 **200KB 以内**（`TransactionTooLargeException` 的经典成因：Intent 里塞大 Bundle） |
| `death recipient` 的现代陷阱 | Android 10+ 对 `linkToDeath` 的回调时机有调整，且 `Binder` 在进程被冻结时不会立即死亡；推荐配合 `ProcessLifecycle` / `onTrimMemory` 判断 |
| 调试 | `dumpsys -l` 看服务、`service call <name> <code>` 手工调 Binder、`atrace` 的 `binder_driver` / `binder_lock` tag、`perfetto` 的 binder 事务轨迹 |

### Surface / 图形【原书 Ch8】

| 扩展点 | 说明 |
| --- | --- |
| `BufferQueue` 正式成型 | 2.3 时代还是 `ISurface` + 简单 buffer 队列；4.x 起演化为 **`BufferQueue`（`IGraphicBufferProducer` / `IGraphicBufferConsumer`）** 三态模型（FREE / DEQUEUED / QUEUED / ACQUIRED） |
| `SurfaceTexture` → `TextureView` / `GLConsumer` | 让 Buffer 可以被 GL 当作纹理消费，支撑相机预览、视频渲染 |
| BLASTBufferQueue（Android 12+） | **每个窗口一个 BufferQueue**，事务由客户端（`BLASTSyncEngine`）直接与 SF 同步，取代了旧的单队列共享模型；这是 Android 12 图形栈最大的一次重构 |
| `SurfaceFlinger` 的 `Transaction` 现代化 | `SurfaceControl.Transaction` 支持 `setBuffer`、`setVisibility`、`reparent`、`merge`，并引入 **`VSync-app` / `VSync-sf` 分离**（Android 10+ 还有 `WorkDuration` / 帧时间线 `FrameTimeline` 监控掉帧） |
| `HWUI` / `RenderThread` | Android 5+ 的 UI 渲染由 `RenderThread` + `RenderNode` + `SkiaRenderer`/`HWUI` 承担，主线程只负责录制 DisplayList；`RenderEffect`、`RenderNodeAnimator` 等新 API 出现 |
| `Vulkan` | Android 7+ 强制支持，现代游戏/相机走 Vulkan；`SurfaceControl` 仍是其呈现终点的抽象 |
| `hwcomposer` HAL | 2.3 时代是 `copybit`/`overlay`，现在是 HWC2（HAL 层合成 vs GPU 合成，`setLayerBuffer` / `validate` / `present`） |

### Vold / Rild【原书 Ch9】

- **【扩展】Vold**：现代 Android 用 `sdcardfs`（5.0+）→ `FUSE`（11+）实现外部存储的**权限沙箱**（`Android/data` 隔离）；Android 11 起强制 **Scoped Storage**，Vold 仍是卷管理层，但 `sdcard` daemon 承担了访问控制。
- **【扩展】Rild**：现代 RIL 已经高度碎片化，`IRadio` 改用 **HIDL/AIDL HAL**（`android.hardware.radio`），`rild` 仍在但接口标准化；`Phone` 侧演进为 `TelephonyFramework` 的 `RIL.java` → `RadioConfig` / `RadioMessaging` 等多个 AIDL 接口。

### MediaScanner【原书 Ch10】

- **【扩展】** OpenCORE/PVMediaScanner 早已被 **Stagefright**（4.0+）取代；现代扫描走 `MediaScanner` + `MediaProvider`（Android 10+ 的 `MediaProvider` 是独立的 `com.android.providers.media.module` Mainline 模块，用 `FUSE` 与 `MediaStore` 提供 `IS_PENDING`、`RELATIVE_PATH` 等能力）。

## 六、关键代码 / 数据结构速查

### 6.1 `sp` 的 `incStrong` / `decStrong`（示意，Android 2.3 结构）

```cpp
// frameworks/base/libs/utils/RefBase.cpp（结构示意）
void RefBase::incStrong(const void* id) const {
    weakref_impl* const refs = mRefs;
    refs->incWeak(id);                       // 强引用必然先持有一个弱引用（影子对象存活）
    refs->addStrongRef(id);                  // debug 版记录调用栈，release 版为空
    const int32_t c = android_atomic_inc(&refs->mStrong);
    if (c != INITIAL_STRONG_VALUE) return;   // 正常自增，结束
    // 第一次被强引用：把 INITIAL_STRONG_VALUE 这个初始值换算掉
    android_atomic_add(-INITIAL_STRONG_VALUE, &refs->mStrong);
    refs->mBase->onFirstRef();               // 关键回调：延迟初始化放在这里
}

void RefBase::decStrong(const void* id) const {
    weakref_impl* const refs = mRefs;
    refs->removeStrongRef(id);
    const int32_t c = android_atomic_dec(&refs->mStrong);
    if (c == 1) {                            // 强计数归零
        refs->mBase->onLastStrongRef(id);    // 回调：释放重资源
        if ((refs->mFlags & OBJECT_LIFETIME_MASK) == OBJECT_LIFETIME_STRONG) {
            delete this;                     // 这里才真正析构目标对象
        }
    }
    refs->decWeak(id);                       // 释放影子对象上的弱引用
}
```

### 6.2 `wp::promote()`（由弱生强）

```cpp
template<typename T> sp<T> wp<T>::promote() const {
    sp<T> result;
    if (m_ptr && m_refs->attemptIncStrong(&result)) {   // 尝试把弱引用升级为强引用
        result.set_pointer(m_ptr);                      // 成功才回填指针
    }
    return result;                                      // 失败返回空 sp
}
// attemptIncStrong 的核心判断：
//   mStrong > 0                            → 直接 CAS +1，成功
//   mStrong == 0 且生命周期为 WEAK/FOREVER → 视情况允许「复活」
//   mStrong == 0 且生命周期为 STRONG       → 返回 false（对象已经或即将析构）
```

### 6.3 `init.rc` 片段（Action / Service / Option 对照）

```rc
on early-init                       # Action
    setprop sys.boot_from_charger_mode 0
    start ueventd

on property:sys.boot_completed=1    # 属性触发器
    start bootanim                  # Command

service zygote /system/bin/app_process -Xzygote /system/bin --zygote --start-system-server
    class main                      # Option：归入 main 类，class_start main 时启动
    socket zygote stream 660 root system
    onrestart write /sys/android_power/request_state wake
    onrestart restart surfaceflinger
    writepid /dev/cpuset/foreground/tasks   # 现代写法：把 pid 写进 cgroup

on boot
    class_start core                # 按 class 批量拉起
    class_start main
```

### 6.4 Binder `transact` 完整调用链

```cpp
// 客户端（BpBinder → IPCThreadState → 驱动）
status_t BpBinder::transact(uint32_t code, const Parcel& data,
                            Parcel* reply, uint32_t flags) {
    if (mAlive) {
        status_t status = IPCThreadState::self()->transact(mHandle, code, data, reply, flags);
        if (status == DEAD_OBJECT) mAlive = 0;   // 驱动告知对端已死
        return status;
    }
    return DEAD_OBJECT;
}

status_t IPCThreadState::transact(int32_t handle, uint32_t code,
                                  const Parcel& data, Parcel* reply, uint32_t flags) {
    err = writeTransactionData(BC_TRANSACTION, flags, handle, code, data, NULL);
    // BC_TRANSACTION 写入 mOut，交给驱动
    if ((flags & TF_ONE_WAY) == 0) {
        // 同步调用：阻塞等待 BR_REPLY
        if (reply) err = waitForResponse(reply);
        else       err = waitForResponse(nullptr);
    } else {
        err = waitForResponse(nullptr, nullptr);   // oneway：不等回复
    }
    return err;
}

status_t IPCThreadState::waitForResponse(Parcel* reply, status_t* acquireResult) {
    while (1) {
        if ((err = talkWithDriver()) < NO_ERROR) break;   // ioctl(BINDER_WRITE_READ)
        cmd = mIn.readInt32();
        switch (cmd) {
            case BR_TRANSACTION_COMPLETE: if (!reply && !acquireResult) goto finish; break;
            case BR_DEAD_REPLY:           err = DEAD_OBJECT; goto finish;
            case BR_FAILED_REPLY:         err = FAILED_TRANSACTION; goto finish;
            case BR_REPLY: { ...; goto finish; }            // 拿到回复
            default:                      err = executeCommand(cmd); break;
        }
    }
}

// 服务端（驱动 → IPCThreadState → BBinder → 业务）
status_t IPCThreadState::executeCommand(int32_t cmd) {
    case BR_TRANSACTION: {
        binder_transaction_data tr; mIn.read(&tr, sizeof(tr));
        Parcel buffer; buffer.ipcSetDataReference(...);
        if (tr.target.ptr) {
            sp<BBinder> b((BBinder*)tr.cookie);
            error = b->transact(tr.code, buffer, &reply, tr.flags);  // → onTransact
        } else {
            error = the_context_object->transact(...);   // handle=0，走 ServiceManager
        }
        if ((tr.flags & TF_ONE_WAY) == 0)
            sendReply(reply, 0);                          // BC_REPLY
    }
}
```

### 6.5 `audio_track_cblk_t` 无锁环形队列（示意）

```cpp
// 共享内存头部，AudioFlinger（消费者）与 AudioTrack（生产者）同时可见
struct audio_track_cblk_t {
    Mutex       lock;      // 仅用于极端情况，正常路径不加锁
    Condition   cv;
    volatile uint32_t user;    // 生产者写指针（帧）
    volatile uint32_t server;  // 消费者读指针（帧）
    uint32_t    frameCount;    // 缓冲总帧数
    uint32_t    loopStart, loopEnd;
    // ...
};

// 生产者：AudioTrack::write
uint32_t framesAvailable = cblk->framesAvailable();   // (frameCount - (user - server))
if (framesAvailable >= framesWanted) {
    obtainBuffer(&audioBuffer, framesWanted);         // 拿到可写区（可能分两段，环形回绕）
    memcpy(audioBuffer.raw, src, bytes);              // 直接写共享内存，无 Binder 拷贝
    releaseBuffer(&audioBuffer);                      // 推进 user 指针，通知消费者
}
// 消费者：MixerThread::threadLoop
uint32_t framesReady = cblk->framesReady();           // (user - server)
obtainBuffer / AudioMixer 混音 / releaseBuffer        // 推进 server 指针
```

### 6.6 JNI 动态注册骨架（可直接套用）

```cpp
// 1) native 方法实现
static void android_media_MediaScanner_scanFile(JNIEnv* env, jobject thiz,
                                                jstring path, jlong lastModified, jlong fileSize) {
    MediaScanner* mp = getNativeScanner(env, thiz);     // 从 Java 对象的 mNativeContext 取出指针
    const char* pathStr = env->GetStringUTFChars(path, NULL);
    mp->scanFile(pathStr, lastModified, fileSize);      // 调用 native 实现
    env->ReleaseStringUTFChars(path, pathStr);          // 必须释放
    if (env->ExceptionCheck()) { env->ExceptionDescribe(); env->ExceptionClear(); }
}

// 2) 方法表 + 注册
static JNINativeMethod gMethods[] = {
    {"native_init",        "()V",                     (void*)android_media_MediaScanner_native_init},
    {"native_setup",       "()V",                     (void*)android_media_MediaScanner_native_setup},
    {"scanFile",           "(Ljava/lang/String;JJ)V", (void*)android_media_MediaScanner_scanFile},
    {"native_finalize",    "()V",                     (void*)android_media_MediaScanner_native_finalize},
};

// 3) JNI_OnLoad
extern "C" jint JNI_OnLoad(JavaVM* vm, void* /*reserved*/) {
    JNIEnv* env = NULL;
    if (vm->GetEnv((void**)&env, JNI_VERSION_1_6) != JNI_OK) return -1;
    jclass clazz = env->FindClass("android/media/MediaScanner");
    if (clazz == NULL) return -1;
    if (env->RegisterNatives(clazz, gMethods, NELEM(gMethods)) < 0) return -1;
    return JNI_VERSION_1_6;   // 返回版本号，返回错误值会直接导致 loadLibrary 失败
}
```

## 七、面试宝典

**Q1：JNI 静态注册和动态注册的区别？各自的函数查找时机是什么？**

A：静态注册靠函数名约定 `Java_全限定类名_方法名`，由 `javah` 生成头文件；**查找发生在第一次调用该 native 方法时**，VM 用 `dlsym` 在 so 里按名字找符号，找到后缓存函数指针，找不到抛 `UnsatisfiedLinkError`。动态注册在 `JNI_OnLoad` 中调用 `RegisterNatives` 把 `JNINativeMethod[]`（Java 方法名 + 签名 + 函数指针）一次性注册；**查找发生在 `System.loadLibrary` 之后立刻执行**，调用时直接查表，首次调用无额外开销。动态注册还有两个工程优势：函数名可以随便起（不再受超长命名与 `_` 转义折磨）、可以在加载时做版本/类存在性校验。AOSP 基本都用动态注册。

**Q2：`JNIEnv` 和 `JavaVM` 的线程关系？native 线程怎么回调 Java？**

A：`JavaVM` 是**进程唯一**的，`JNIEnv` 是**线程独有**的（TLS）。因此：不能在 A 线程拿到 `JNIEnv*` 后存给 B 线程用；native 线程要回调 Java，必须先 `vm->GetEnv(&env, JNI_VERSION_1_6)`，若返回 `JNI_EDETACHED` 说明线程未 attach，需 `vm->AttachCurrentThread(&env, NULL)` 获得 `JNIEnv`，用完必须 `DetachCurrentThread()`，否则该线程的局部引用表与线程资源泄漏（ART 会在线程退出时报错或崩溃）。

**Q3：`jstring` 转换要注意什么？为什么说 JNI 的 UTF-8 不是标准 UTF-8？**

A：`GetStringUTFChars` 返回的是 **Modified UTF-8**：Java 内部字符串是 UTF-16，JNI 为了兼容把 U+0000 编码成两字节 `0xC0 0x80`、把补充平面字符编码成代理对的两个 3 字节序列，而标准 UTF-8 不允许这种编码。因此：直接把 `GetStringUTFChars` 的结果喂给严格 UTF-8 解析器可能出错；另外 **`Get` 必须配对 `Release`**，否则局部引用与内存泄漏。`GetStringCritical` / `GetPrimitiveArrayCritical` 性能更高，但期间不能调用其他 JNI 函数、不能阻塞（否则可能死锁或 GC 停顿）。

**Q4：JNI 的局部引用、全局引用、弱全局引用分别是什么？**

A：**局部引用**在 native 方法执行期间有效，方法返回后被 VM 自动释放，但局部引用表有容量上限（大量循环里 `NewObject` 必须 `DeleteLocalRef` 或 `EnsureLocalCapacity`）；**全局引用**由 `NewGlobalRef` 创建，可跨线程跨调用持有，必须 `DeleteGlobalRef` 显式释放，常用于缓存 `jclass`；**弱全局引用**由 `NewWeakGlobalRef` 创建，不阻止 GC，使用前要 `IsSameObject(ref, NULL)` 判断是否已被回收，必须 `DeleteWeakGlobalRef`。

**Q5：init 进程做了哪几件事？`init.rc` 里 Action 和 Service 有什么区别？**

A：init 做的事：① 挂载/创建基础文件系统（tmpfs、devpts、proc、sysfs），`open_devnull_stdio`、`klog_init`；② `property_init` 初始化属性区，解析内核命令行与 `get_hardware_name`；③ 解析 `init.rc`（及 `import` 的 rc）生成 action_list / service_list；④ 按 trigger（`early-init` → `init` → `late-init` → `boot`）把动作入队并执行；⑤ 进入 `for(;;)` 主循环：执行命令、重启 `SVC_RESTARTING` 的 service、处理属性 socket 请求（含 `ctl.start/stop`）、处理 `SIGCHLD`。
**Action** 是「在某种触发条件下执行一组命令」，由 `on <trigger>` 定义；**Service** 是「一个需要被 init 拉起并保活的守护进程」，由 `service <name> <path>` 定义，下面用 **Option**（`user`、`oneshot`、`onrestart`、`socket`、`critical`、`class`）修饰。Action 是一次性的命令集合，Service 是长期存在的进程。

**Q6：`property_set("ctl.start", "xxx")` 是怎么启动一个服务的？**

A：属性名以 `ctl.` 开头时，`property_service` 的 `handle_property_set_fd` 不会走普通属性写入，而是调用 `handle_control_message`：解析出 `start` / `stop` / `restart` 与目标服务名，然后直接调 `service_start` / `service_stop`。这就是 Framework（Java 层 `SystemProperties.set("ctl.start", ...)`）控制 native 守护进程的通道。注意权限：只有特定 uid 能设置 `ctl.` 前缀属性。

**Q7：`sp` 和 `wp` 分别解决什么问题？循环引用怎么破？**

A：`sp`（strong pointer）持有强引用，控制对象生死；`wp`（weak pointer）持有弱引用，**不延长生命周期**，只能通过 `promote()` 尝试升级成 `sp`——成功说明对象还活着，失败说明已析构。循环引用（A 持有 B 的 sp，B 持有 A 的 sp）会导致两者强计数都不归零而泄漏；**破法是把其中一边改成 `wp`**，让环变成「强 + 弱」，析构时强引用一侧先归零即可触发链式释放。这也是 `wp` 存在的唯一理由。

**Q8：`RefBase` 为什么要引入「影子对象」`weakref_impl`？**

A：因为**弱引用需要在目标对象析构之后仍然存活**。如果强弱计数都放在对象里，对象一析构计数就无处存放，`wp` 无法判断是否失效。把 `mStrong/mWeak/mFlags` 挪到 `weakref_impl` 后，可以做到「对象 delete 了但影子还在」，`promote()` 通过影子判断 `mStrong` 是否为 0 来决定升级成败。这也支撑了 `OBJECT_LIFETIME_WEAK`（由弱计数决定对象生死）这种 Binder 实体需要的语义。

**Q9：`OBJECT_LIFETIME_STRONG / WEAK / FOREVER` 三种生命周期的区别？**

A：`STRONG`（默认）：强计数归 0 就 `delete this`，弱引用只能 `promote` 失败。`WEAK`：由**弱计数**决定对象生死，强计数归 0 只是让 `promote()` 暂时失败，对象仍存在，等弱计数归 0 才 delete；用于 Binder 实体等「对象存在性由 binder 引用决定」的场景，通过 `extendObjectLifetime(OBJECT_LIFETIME_WEAK)` 设置。`FOREVER`：`mFlags` 标记后 `decStrong` 永不 delete，完全手工管理，用于单例与进程级常驻对象。

**Q10：`LightRefBase` 和 `RefBase` 有什么区别？什么时候用前者？**

A：`LightRefBase` **只有强计数**，`mCount` 直接内联在对象里，没有影子对象，因此不支持 `wp`（`sp<LightRefBase子类>` 不能转为弱引用），但体积更小、操作更快。用于生命周期简单、确定不会被弱引用的轻量对象（如一些纯数据 holder）。`RefBase` 提供完整强弱语义，用于需要跨模块共享、需要弱引用观察或参与 Binder 的对象。

**Q11：Binder 一次通信的完整调用链是什么？**

A：客户端 `BpXXX::func` 组 Parcel → `BpBinder::transact(code, data, reply, flags)` → `IPCThreadState::transact` → `writeTransactionData(BC_TRANSACTION)` 写 `mOut` → `waitForResponse` → `talkWithDriver` → `ioctl(fd, BINDER_WRITE_READ, &bwr)` → 内核 binder 驱动根据 `handle` 找到目标 `binder_node`/`binder_ref`，把数据**拷贝一次**到目标进程的 mmap 缓冲区，把 `BR_TRANSACTION` 放进目标进程的 todo 队列并唤醒其 binder 线程 → 服务端 `IPCThreadState::executeCommand` 收到 `BR_TRANSACTION` → `BBinder::transact` → `onTransact(code, data, reply, flags)` 分发业务 → 结果写进 reply → `sendReply(BC_REPLY)` → 驱动再把回复传回，客户端 `waitForResponse` 收到 `BR_REPLY` 后返回。**一次数据拷贝 + 两次进程唤醒**，这是 Binder 相比 Socket/管道的核心性能优势。

**Q12：ServiceManager 为什么特殊？handle 为什么是 0？**

A：ServiceManager 是「Binder 世界的 DNS」。它的特殊性在于：**它是唯一一个不需要查询就能拿到的引用**——binder 驱动在初始化时就把 0 号 handle 预置为 ServiceManager 的 `binder_ref`，任何进程只需 `getStrongProxyForHandle(0)` 就能构造出 `BpServiceManager`。这解决了自举问题：要按名字查服务，就必须先有一个「不需要查就能拿到」的服务。另外 SM 由 init 以 `critical` 方式启动（崩溃会触发 recovery），并对 `addService` 做 uid 白名单校验。

**Q13：`linkToDeath` 的机制是怎样的？有什么坑？**

A：客户端对 `IBinder` 调 `linkToDeath(DeathRecipient)`，驱动在对应的 `binder_ref` 上挂死亡通知；服务端进程死亡时驱动向所有引用者发 `BR_DEAD_BINDER`，`IPCThreadState` 交给 `BpBinder::sendObituary`，回调 `binderDied()`。**坑有三**：① 回调发生在发起 binder 调用的线程/线程池线程上，不能做耗时操作；② 必须在回调里 `unlinkToDeath` 并让驱动收到 `BC_DEAD_BINDER_DONE`，否则驱动侧资源不释放；③ 进程被冻结（Android 11+）不会触发死亡通知，判断进程状态要另用生命周期信号。

**Q14：为什么 Binder 传输数据有大小限制？限制是多少？**

A：Binder 的传输缓冲区由 `mmap` 分配，默认约 **1MB**，但这是**整个进程所有并发事务共享**的（同步事务还要预留 reply 的空间），所以单次实际安全值远小于 1MB，通常建议 **200KB 以内**。超限抛 `TransactionTooLargeException`。另外 `oneway` 事务有独立的异步缓冲区配额，写爆会阻塞。大数据的正确做法：走 `ashmem`/共享内存/`ParcelFileDescriptor`/`GraphicBuffer`，**Binder 上只传控制流和句柄**。

**Q15：Android 里大块数据为什么不通过 Binder 传？举两个例子。**

A：因为 Binder 缓冲区有限且拷贝有成本。典型做法：① **音频**：`AudioFlinger` 分配一块共享内存，头部放 `audio_track_cblk_t`，`AudioTrack` 直接写共享内存，Binder 只传命令与 `IMemory` 句柄；② **图形**：`GraphicBuffer` 由 gralloc 分配，跨进程传递时 `flatten` 成「文件描述符 + 宽高 + 格式」，接收方 `unflatten` 后 mmap 同一块物理内存。两者都是「**控制走 Binder，数据走共享内存**」。

**Q16：zygote 为什么要预加载类？`startSystemServer` 做了什么？**

A：预加载是为了让所有应用进程通过 fork 的 **COW** 机制共享这些已经加载/链接好的类与资源，省掉每个应用启动时重复类加载的时间与内存（约数千个类、几十 MB 的共享页）。`startSystemServer` 是 zygote 在 `main()` 里 fork 出第一个子进程：通过 `--setuid=1000 --nice-name=system_server` 等参数 fork 后，子进程关闭继承自 zygote 的 socket，`handleSystemServerProcess` → `zygoteInit` → `invokeStaticMain(SystemServer)` → `init1`（native `system_init`，拉起 SurfaceFlinger/SensorService 等）→ `init2`（`ServerThread` 创建 Java 系统服务并 `SystemServiceManager` 分阶段启动）。

**Q17：`Looper.loop()` 死循环为什么不会卡死主线程 / 耗电？**

A：`MessageQueue.next()` 在没有消息时会调 `nativePollOnce`，底层是 **epoll_wait** 阻塞在 eventfd/pipe 上，线程挂起不占 CPU；有消息时通过 `nativeWake` 写入 eventfd 唤醒 epoll。所以「死循环」实际是「阻塞-唤醒」模型，绝大多数时间线程是睡眠的。真正的 ANR 不是因为 loop，而是某条消息（生命周期回调、`BroadcastReceiver` 等）执行太久。

**Q18：AudioFlinger 里为什么有多种播放线程？`DuplicatingThread` 用来做什么？**

A：`MixerThread` 对多个 Track 做混音输出（音乐+通知）；`DirectOutputThread` 直通不混音（低延迟场景）；`DuplicatingThread` 把一路输入**复制**到多个 output 上，用于「铃声同时从扬声器 + 有线耳机/蓝牙输出」这类场景（`AudioFlinger::openDuplicateOutput`）。线程由 `AudioPolicyService` 根据 `routing_strategy` 与设备状态动态选择/切换。

**Q19：SurfaceFlinger 的 Transaction 为什么是「双状态」？**

A：客户端调 `setPosition/setAlpha/setLayer` 只是把属性写进 Layer 的 `currentState`，并不立即生效；SF 线程在 VSync 到来后统一 `handleTransaction` 把 `currentState` 提交到 `drawingState`，然后 `handlePageFlip` + `handleRepaint` + `postFramebuffer`。这样可以把一帧内的多次属性修改**合并成一次提交**，保证所有 Layer 的变化在同一帧生效，避免画面撕裂与中间态闪烁。

**Q20：Vold 和 Rild 都用什么方式与 Framework 通信？为什么不用 Binder？**

A：**Vold** 用 Unix domain socket（`/dev/socket/vold`），Java 侧 `MountService` 通过 `NativeDaemonConnector` 发送文本命令（`volume mount /mnt/sdcard`）并接收行式响应。**Rild** 同样用 socket（`rild` / `rild-debug`），Java 侧 `RIL.java` 通过 `LocalSocket` 收发 `RILRequest`。原因：这两个守护进程需要**独立于 system_server 存活**（system_server 崩溃/重启时它们不能跟着死），且需要快速响应内核/modem 事件；用 socket 可以解耦生命周期，也便于厂商自行实现（`libreference-ril.so` 由 vendor 提供，不必链接 libbinder）。

## 八、篇幅评估与去留建议

| 项目 | 评估 |
| --- | --- |
| 原文篇幅 | 正文 488 页，10 章，188 个书签条目 |
| 内容密度 | **高**（尤其 Ch5/Ch6/Ch8）；Ch1 环境搭建与 Eclipse 调试章节已完全过时，属低密度 |
| 有效内容占比 | 约 75%（Ch2、3（部分）、4、5、6、7、8 的核心机制至今仍是理解 Android 的地基） |

**对扫描版 PDF 的建议：建议删除原 PDF，保留本 md。**

真实判断理由：
1. **可检索性为零**：507 页纯图片，无法 Ctrl+F、无法复制代码、无法跳转到某个类；而这本书的价值恰恰在于「按类名/函数名查调用链」——扫描件把这个核心用法完全废掉了。
2. **体积与价值严重不匹配**：22MB 的扫描件，对比它传递的信息量，性价比极低；同目录下还有 143MB 的《Android从入门到精通.pdf》，空间不是无限的。
3. **源码基线已过时 13 年以上**：Android 2.3 的 `logger` 驱动、PVMediaScanner、Eclipse 调试、非 Treble 的 Binder，在现代面试与工程里都需要「扩展修正」后才能用；本 md 已经把「原书结论 + 现代演进」并列标出，比翻原书更不容易误导。
4. **可替代资源更好**：作者邓凡平本人已在网络全文公开卷 I 内容（可检索、可复制），且现代 AOSP 源码（`cs.android.com`）比纸质书更准确。
5. **唯一损失**：原书的**手绘架构图**与作者的推导过程（三板斧的叙事）在 md 里只能用文字复现。若非常在意这部分，可只保留 Ch5、Ch6 对应的几十页截图，而不是整本 507 页。

**结论**：删 PDF，留 md；把 md 当作「检索索引 + 面试提纲」，需要深挖时直接看 `cs.android.com` 上的现代源码。

---

## 面试追问补充：Android 深入理解卷一

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：Android 深入理解卷一 的核心抽象是什么，边界在哪里？**  
**答：** 先给出职责与数据/线程边界，再说明它与相邻层的契约；工程上关注版本差异、失败模式和可观测性，避免只背 API。

**问 2：如果出现性能或稳定性问题，如何定位？**  
**答：** 建立“现象→指标→调用链→最小复现→修复→回归”闭环，优先用 Perfetto、日志、trace、heap dump 或网络抓包确认证据，并区分平均值与 P95/P99 长尾。

**问 3：有哪些容易被忽略的边界条件？**  
**答：** 重点检查生命周期重建、进程被杀、并发取消、异常传播、低内存/弱网、厂商差异和 API level 兼容；任何缓存、重试或异步回调都必须有上限和清理策略。

**问 4：方案如何做取舍和灰度？**  
**答：** 比较复杂度、包体/功耗、可回滚性、维护成本和安全面；通过 feature flag、分阶段发布、崩溃/ANR/耗时监控验证，异常时能快速关闭或回退。

**问 5：面试官继续追问实现细节时怎么答？**  
**答：** 沿“入口 API→关键数据结构→线程模型→系统调用→失败处理”展开，明确哪些是源码事实、哪些是项目经验，并给出一个可执行的验证实验。

### 针对本章的深入方向
- 结合本章已有内容补充：组件、资源、进程与框架调用链。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

