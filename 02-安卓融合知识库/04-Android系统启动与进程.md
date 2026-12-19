# Android 系统启动、进程与 AMS 深度解析


## 相关文档

- [[05-Binder与IPC机制]]
- [[06-Handler与消息机制]]
- [[07-四大组件与Context]]
- [[19-Framework源码散点与冷门机制]]
- [[01-JVM与Java核心]]

---

> 面向资深 Android 工程师。基于 AOSP 源码笔记整理，覆盖从按电源键到 Launcher 出现、从 Zygote fork 到 Activity onResume 的全链路，以及进程优先级 / LMKD / 保活 / Apk 安装等高频深水区。源码版本以 Android 10~12 为主，差异处单独标注。文中 `[补充]` 表示源笔记未覆盖、由笔者依据 AOSP 补充的内容。

**目录**

- 一、总体启动链：从按电源键到看见桌面
- 二、init 进程：用户空间的第一颗种子
- 三、ServiceManager：Binder 世界的 DNS
- 四、Zygote 启动与 fork 机制
- 五、SystemServer：Java 世界的服务中枢
- 六、AMS / ATMS：组件与进程的总调度
- 七、App 进程创建：一次 fork 的完整旅程
- 八、Application 与 Activity 的启动
- 九、App 启动的分类、耗时与启动窗口
- 十、进程优先级、LMKD 与保活
- 十一、Apk 打包与安装
- 十二、版本差异汇总
- 十三、常见坑与排查清单
- 面试宝典

---

## 一、总体启动链：从按电源键到看见桌面

### 1.1 启动全景（纯文本架构图）

```
  [ 按电源键 ]
        |
        v
+---------------------------+  固化在 ROM / BootROM 中
|  Boot ROM (PBL)           |  加载 SBL，校验签名链
+---------------------------+
        |
        v
+---------------------------+
|  BootLoader (aboot/uboot) |  初始化 DRAM、时钟、分区表
|                           |  校验 boot.img，加载 kernel + ramdisk
+---------------------------+
        |
        v
+---------------------------+
|  Linux Kernel             |  start_kernel() -> rest_init()
|  - 驱动初始化 / 挂载 rootfs|  kernel_init() -> 执行 /init
|  - 创建 swapper(pid=0)    |  创建 kthreadd(pid=2)
|    init(pid=1) kthreadd(2)|
+---------------------------+
        |
        v
+---------------------------+
|  init 进程 (pid = 1)      |  system/core/init/init.cpp
|  1st stage: 挂载 tmpfs/dev|  -> selinux_setup
|  2nd stage: property_init |  -> ParseConfig("/init.rc")
+---------------------------+
        |  fork + execve (service 段)
        +----------------+------------------+------------------+
        |                |                  |                  |
        v                v                  v                  v
+-------------+  +---------------+  +---------------+  +----------------+
|servicemanager| | surfaceflinger| | mediaserver / | |   zygote        |
|binder_open  | | startDisplay  | | audioserver   | | app_process     |
|BINDER_SET_  | | 显示 Android  | | cameraserver  | | --zygote        |
|CONTEXT_MGR  | | logo          | | netd/wificond | | --start-system- |
+-------------+ +---------------+ +---------------+ | server          |
        |                                           +----------------+
        |                                                    |
        |                            +-----------------------+
        |                            | ZygoteInit.main()
        |                            v
        |                    +---------------------------+
        |                    | 1 new ZygoteServer(socket)|
        |                    | 2 preload(classes/res/so) |
        |                    | 3 forkSystemServer()      |
        |                    | 4 runSelectLoop() 死循环  |
        |                    +---------------------------+
        |                                    |
        |                        fork()      v
        |                    +---------------------------+
        |                    |  system_server            |
        |                    |  SystemServer.run()       |
        |                    |  - createSystemContext()  |
        |                    |  - startBootstrapServices |
        |                    |  - startCoreServices      |
        |                    |  - startOtherServices     |
        |                    |  - Looper.loop()          |
        |                    +---------------------------+
        |                                    |
        |              AMS.systemReady()     v
        |                    +---------------------------+
        |                    | startHomeOnAllDisplays()  |
        |                    | -> Launcher (HOME intent) |
        |                    +---------------------------+
        |                                    |
        +---------- AMS 通过 socket 请求 ---> Zygote fork
                     Launcher 进程
                     ActivityThread.main()
                     -> Application -> Activity -> 首帧
        |
        v
  ACTION_BOOT_COMPLETED 广播发出，桌面可见
```

### 1.2 各阶段职责与产物

| 阶段 | 运行环境 | 入口 | 核心职责 | 关键产物 |
|---|---|---|---|---|
| Boot ROM | 片内固件 | 厂商固化 | 加载并校验 BootLoader | SBL 运行 |
| BootLoader | 裸机 | `aboot`/`lk` | 硬件初始化、选择启动分区、加载 boot.img | kernel + ramdisk 进 RAM |
| Kernel | 内核态 | `start_kernel()` | 驱动、内存、进程调度、挂载 rootfs | `/init` 可执行文件就位 |
| init | 用户态 native | `init.cpp main()` | 挂载文件系统、SELinux、属性服务、解析 rc | `/dev/socket/*`、属性服务、一批守护进程 |
| Zygote | ART 虚拟机 | `ZygoteInit.main()` | 建 VM、注册 JNI、预加载、监听 socket | 可被 fork 的"半成品进程模板" |
| SystemServer | ART 虚拟机 | `SystemServer.run()` | 创建并分批启动 ~100 个系统服务 | AMS/PMS/WMS 注册进 ServiceManager |
| Launcher | 普通 App 进程 | `ActivityThread.main()` | 展示已安装应用图标 | 桌面 |

### 1.3 Android 没有 BIOS，ROM 分区

| 分区 | 作用 |
|---|---|
| `/boot` | 引导程序，含 kernel 与 ramdisk |
| `/system` | Android 系统 + 系统应用（相当于 C 盘） |
| `/vendor` | 厂商 HAL / 驱动库（Android 8.0 起独立） |
| `/recovery` | 恢复分区，用于 OTA / 恢复出厂 |
| `/data` | 用户数据、已安装 App |
| `/cache` | 系统缓存 |
| `/misc` | 杂项（如 bootloader 消息） |
| `/sdcard` | 用户存储空间 |

---

## 二、init 进程：用户空间的第一颗种子

### 2.1 `init.cpp main()` 关键流程

```cpp
// system/core/init/init.cpp
int main(int argc, char** argv) {
    if (is_first_stage) {
        // 第一阶段：只做最基础的挂载，尽量少依赖
        mount("tmpfs", "/dev", "tmpfs", MS_NOSUID, "mode=0755");
        mkdir("/dev/pts", 0755);
        mkdir("/dev/socket", 0755);
        mount("sysfs", "/sys", "sysfs", 0, NULL);
        mount("selinuxfs", "/sys/fs/selinux", "selinuxfs", 0, NULL);
        // ... 之后重新 exec 自身进入第二阶段（selinux_setup / second_stage）
    }
    // 第二阶段
    property_init();                 // 初始化属性服务（共享内存区域）
    signal_handler_init();           // 子进程退出信号处理：Zygote 死了 init 会收到 SIGCHLD
    start_property_service();        // 启动 socket 属性服务 /dev/socket/property_service
    Parser parser = CreateParser(action_manager, service_list);
    parser.ParseConfig("/init.rc");  // 解析 rc，生成 action 队列与 service 列表
    // 触发 early-init / init / late-init ... 直到 boot 完成
    while (true) { /* epoll 循环：处理属性设置、信号、服务重启 */ }
}
```

关键设计点：

- `signal_handler_init()` 是"Zygote 挂了手机会重启/重启 Zygote"的根因：init 用 `sigaction` 注册 `SIGCHLD`，子进程异常退出时 init 会执行 rc 中 `onrestart` 声明的命令。
- `onrestart` 是 Android 进程依赖图的表达方式，见 2.4。
- 属性服务用一块共享内存 + 一个 socket，读属性直接在进程内读共享内存（无 IPC），写属性必须走 socket 到 init（init 拥有写权限并做 SELinux 校验）。

**init 解析 rc 后维护的三张表**：按行解析 `init.rc`（关键字分派表由 `KEYWORD` 宏生成：`on`/`service`/`import`…）后，构建出三张链表——`service_list`（所有声明的守护进程）、`action_list`（所有 Action/触发器）、`action_queue`（当前待执行的命令队列）。`import` 进来的 `/system/etc/init/*.rc`、`/vendor/etc/init/*.rc` 都并进这三张表。

**init 主循环 for(;;) 里只做四件事**：`execute_one_command()`（从 `action_queue` 取一条命令执行）→ `restart_processes()`（按 `onrestart`/`oneshot` 重启死掉的 service）→ 处理 `property_set_fd`（响应客户端写属性请求）→ 处理 `signal_fd`（收 `SIGCHLD`，`wait_for_one_process` 回收子进程）。`ueventd` 与 init 是同一份二进制（一个变身分支），专门负责 `/dev` 节点权限与 `sysfs` 属性。

**`ctl.start` / `ctl.stop` 是 Framework 反向控制 native 守护进程的秘密通道**：Framework 侧 `setprop("ctl.start", "zygote")` 本质是一次属性写请求；init 的 `handle_property_set_fd` 看到属性名是 `ctl.start` / `ctl.stop`，会把它翻译成一次 `service_start("zygote")` / `service_stop()`，而不是真的存成一个属性。这就是为什么 `adb shell setprop ctl.restart zygote` 能重启 Zygote——它根本不是属性，是伪装成属性的进程控制命令。`persist.` 前缀的属性才会真正写入 `/data/property` 持久化。

### 2.2 init.rc 与 Android Init Language（AIL）

AIL 有五种语句：`Actions`、`Commands`、`Services`、`Options`、`Imports`。

```
on <trigger>          # 触发器：boot / early-init / property:xxx=yyy
   <command>          # 例如 mkdir /data/system 0775 system system
                      #      start servicemanager
                      #      write /proc/sys/vm/xxx 1

service <name> <path> <args>   # 声明一个守护进程
   <option>                    # class / user / group / socket / priority / onrestart / critical
```

`/init.rc` 里触发 zygote 的典型写法（Android 10+ 已改为 `import /system/etc/init/hw/init.zygote*.rc`，并由 `late-init` 触发 `class_start main`）：

```
on late-init
    trigger early-fs
    trigger fs
    trigger post-fs
    trigger late-fs
    trigger post-fs-data
    trigger zygote-start        # Android 10+ 单独拆出 zygote 启动阶段
    trigger load-persist-props-action
    trigger firmware_mounts_complete
    trigger early-boot
    trigger boot
```

### 2.3 init 拉起的 native 守护进程

| 服务 | 进程 | 职责 |
|---|---|---|
| servicemanager | `/system/bin/servicemanager` | Binder 上下文管理者，服务注册/查询 |
| hwservicemanager | `/system/bin/hwservicemanager` | HIDL 服务管理者（Android 8.0 + Treble） |
| surfaceflinger | `/system/bin/surfaceflinger` | 启动 FrameBuffer，合成所有 Surface |
| zygote | `/system/bin/app_process` | 启动 ART，孵化 system_server 与 App |
| audioserver / cameraserver / mediaserver | 各自 bin | 音频、相机、媒体 |
| netd | `/system/bin/netd` | 网络策略、tether、带宽 |
| installd | `/system/bin/installd` | APK 安装、dexopt、目录创建（system_server 通过 Installer 调用它） |
| lmkd | `/system/bin/lmkd` | 用户态低内存杀手（Android 9+ 默认） |
| tombstoned / debuggerd | `/system/bin/*` | native crash 转储 |
| logd | `/system/bin/logd` | logcat 后端 |

### 2.4 init 的进程守护与重启语义

以 `servicemanager.rc` 为例：

```
service servicemanager /system/bin/servicemanager
    class core animation
    user system
    group system readproc
    critical                       # 关键服务：4 分钟内重启 4 次以上 -> 进 recovery
    onrestart restart healthd
    onrestart restart zygote       # servicemanager 死了 zygote 必须重启
    onrestart restart audioserver
    onrestart restart media
    onrestart restart surfaceflinger
    onrestart restart inputflinger
    onrestart restart drm
    onrestart restart cameraserver
    ...
```

Zygote 侧同理：

```
service zygote /system/bin/app_process -Xzygote /system/bin --zygote --start-system-server
    class main
    priority -20
    user root
    group root readproc reserved_disk
    socket zygote stream 660 root system
    socket usap_pool_primary stream 660 root system
    onrestart write /sys/power/state on
    onrestart restart audioserver
    onrestart restart cameraserver
    onrestart restart media
    onrestart restart netd
    onrestart restart wificond
    writepid /dev/cpuset/foreground/tasks
```

- `socket zygote stream 660 root system`：init 在 `/dev/socket/zygote` 创建 Unix Domain Socket，并把 fd 通过环境变量 `ANDROID_SOCKET_zygote` 传给子进程。这就是 AMS 与 Zygote 通信的通道。
- `socket usap_pool_primary ...`：Android 10 引入的 USAP 池 socket，见 4.9。
- `priority -20`：Zygote 以最高 nice 优先级运行，保证 fork 及时。

---

## 三、ServiceManager：Binder 世界的 DNS

### 3.1 启动：三步走

```cpp
// frameworks/native/cmds/servicemanager/service_manager.c
int main(int argc, char** argv) {
    struct binder_state *bs;
    // 1) 打开 binder 驱动，mmap 128KB
    bs = binder_open(driver, 128*1024);
    // 2) 把自己注册为 Binder 上下文管理者（handle == 0）
    if (binder_become_context_manager(bs)) {
        ALOGE("cannot become context manager (%s)\n", strerror(errno));
        return -1;
    }
    // 3) 进入循环，处理 addService / getService / listServices
    binder_loop(bs, svcmgr_handler);
    return 0;
}
```

```cpp
int binder_become_context_manager(struct binder_state *bs) {
    return ioctl(bs->fd, BINDER_SET_CONTEXT_MGR_EXT, ...);  // 旧版为 BINDER_SET_CONTEXT_MGR
}
```

`binder_loop` 先写 `BC_ENTER_LOOPER` 把自己注册成 Binder 线程，然后无限 `ioctl(BINDER_WRITE_READ)` 阻塞等待请求。

### 3.2 为什么 ServiceManager 的 handle 恒为 0

`BINDER_SET_CONTEXT_MGR` 让驱动在全局创建 `binder_context_mgr_node`，所有进程向 handle=0 发起的 binder 调用都会被驱动路由到 ServiceManager。因此"**0 号引用 = ServiceManager**"是内核约定，不需要查表。

获取链：

```cpp
// frameworks/native/libs/binder/IServiceManager.cpp
sp<IServiceManager> defaultServiceManager() {
    if (gDefaultServiceManager != nullptr) return gDefaultServiceManager;
    {
        AutoMutex _l(gDefaultServiceManagerLock);
        while (gDefaultServiceManager == nullptr) {
            gDefaultServiceManager = interface_cast<IServiceManager>(
                    ProcessState::self()->getContextObject(nullptr));
            if (gDefaultServiceManager == nullptr) sleep(1);   // SM 可能还没起来，睡 1s 重试
        }
    }
    return gDefaultServiceManager;
}
```

展开后就是：`new BpServiceManager(new BpBinder(0))`。

- `ProcessState::self()`：单例，负责 open binder 驱动 + `mmap(BINDER_VM_SIZE)`（默认 1MB - 8KB）。
- `getContextObject(nullptr)` → `getStrongProxyForHandle(0)` → `new BpBinder(0)`。
- `interface_cast` → `IServiceManager::asInterface()` → `queryLocalInterface()` 返回 null（跨进程） → `new BpServiceManager(obj)`。
- Java 侧对应 `BinderInternal.getContextObject()` + `ServiceManagerNative.asInterface()`，被 `ServiceManager.getService()` 包装，且有 `sCache` 缓存。

### 3.3 addService 调用链

```
客户端（如 SystemServer 进程）
  ServiceManager.addService("activity", ams)
    -> BpServiceManager.addService(Parcel)
       -> remote() = BpBinder(0)
          -> IPCThreadState::self()->transact(0, ADD_SERVICE_TRANSACTION, data, reply)
             -> ioctl(BINDER_WRITE_READ) 写入驱动
                 -> 驱动把事务投给 handle 0 的进程 = servicemanager
                    -> binder_loop 唤醒 -> binder_parse -> svcmgr_handler
                       -> case SVC_MGR_ADD_SERVICE: svcinfo 链表插入 + BC_ACQUIRE/BC_FREE_BUFFER
```

### 3.4 三个"ServiceManager"别搞混

| 名称 | 层级 | 位置 | 作用 |
|---|---|---|---|
| `servicemanager` 进程 | native daemon | `frameworks/native/cmds/servicemanager` | 全局 Binder 服务注册表（DNS） |
| `ServiceManager` Java 类 | framework | `android.os.ServiceManager` | 客户端 API：`addService/getService`，持有 `sServiceManager` 代理缓存 |
| `SystemServiceManager` | system_server | `com.android.server.SystemServiceManager` | 反射创建 / 启动 `SystemService` 子类，管理生命周期与 boot phase，**完全不是一回事** |

`SystemServiceManager.startService()` 的本质：

```java
public <T extends SystemService> T startService(Class<T> serviceClass) {
    final String name = serviceClass.getName();
    Constructor<T> constructor = serviceClass.getConstructor(Context.class);
    final T service = constructor.newInstance(mContext);   // 反射 new
    startService(service);
    return service;
}

public void startService(@NonNull final SystemService service) {
    mServices.add(service);
    service.onStart();      // 注意这里是 onStart()，不是 onStartCommand()
}
```

系统服务真正注册到 Binder 靠的是 `SystemService.publishBinderService()`：

```java
protected final void publishBinderService(String name, IBinder service, boolean allowIsolated) {
    ServiceManager.addService(name, service, allowIsolated);
}
```

### 3.5 为什么 servicemanager 必须先于 zygote 就绪

Zygote → SystemServer 一上来就要 `ServiceManager.addService("activity", ams)`。若 SM 未就绪，`BpBinder(0)` 的 transact 会返回失败。`defaultServiceManager()` 里那个 `sleep(1)` 重试循环正是为了覆盖"并行启动、SM 可能没抢先"的窗口。

---

## 四、Zygote 启动与 fork 机制

### 4.1 Zygote 的三段式

```
进程启动（init fork+execve app_process）
      -> 准备工作（建 ART、注册 JNI、preload、建 socket）
            -> LOOP（runSelectLoop 等待 fork 请求）
```

**为什么要有 Zygote？**
App 启动要：建虚拟机 → 加载 framework 类与资源 → 注册 JNI → 链接共享库。这些动辄数百毫秒。把它做一次、放在一个"干净的模板进程"里，之后每个 App 只是 `fork()`，靠 copy-on-write 直接继承这些内存页，启动速度提升一个数量级。

### 4.2 app_process → AndroidRuntime → ZygoteInit

```cpp
// frameworks/base/cmds/app_process/app_main.cpp
int main(int argc, char* const argv[]) {
    AppRuntime runtime(argv[0], computeArgBlockSize(argc, argv));
    bool zygote = false;
    bool startSystemServer = false;
    String8 niceName;
    while (i < argc) {
        const char* arg = argv[i++];
        if (strcmp(arg, "--zygote") == 0) {
            zygote = true;
            niceName = ZYGOTE_NICE_NAME;       // "zygote" / "zygote64"
        } else if (strcmp(arg, "--start-system-server") == 0) {
            startSystemServer = true;
        } else if (strcmp(arg, "--application") == 0) { ... }
    }
    if (!niceName.isEmpty()) {
        runtime.setArgv0(niceName.string(), true);   // 改进程名，ps 里看到的 "zygote64"
    }
    if (zygote) {
        runtime.start("com.android.internal.os.ZygoteInit", args, zygote);
    } else if (className) {
        runtime.start("com.android.internal.os.RuntimeInit", args, zygote);
    } else {
        LOG_ALWAYS_FATAL("app_process: no class name or --zygote supplied.");
    }
}
```

`AndroidRuntime::start()` —— native 世界跨进 Java 世界的那一步：

```cpp
void AndroidRuntime::start(const char* className, const Vector<String8>& options, bool zygote) {
    JNIEnv* env;
    if (startVm(&mJavaVM, &env, zygote) != 0) return;   // 1) 创建 ART 虚拟机
    onVmCreated(env);
    if (startReg(env) < 0) {                            // 2) 注册 Android 核心 JNI
        ALOGE("Unable to register all android natives\n");
        return;
    }
    // 3) 反射找 main 并调用：从 C++ 跳进 Java
    jmethodID startMeth = env->GetStaticMethodID(startClass, "main", "([Ljava/lang/String;)V");
    env->CallStaticVoidMethod(startClass, startMeth, strArray);
}
```

`startVm` 关键参数（影响每个 App）：`heapsize`（`dalvik.vm.heapsize`）、`heapstartsize`、`heapgrowthlimit`、`jit` 模式、`CheckJNI`、`ART` 的 `image` 与 `bootclasspath`。

#### 三个"Dalvik 可执行程序"别搞混

`system/bin/` 下有三个长得很像、都能启动虚拟机的可执行文件，职责完全不同：

| 程序 | 作用 | 谁来用 |
|---|---|---|
| `dalvikvm`（现代即 `art`） | **纯命令行虚拟机**：只负责拉起一个 VM 跑指定类，不做任何 Android 环境初始化（不注册 JNI、不连 Binder、不预加载） | 调试、跑命令行工具（`dalvikvm -cp xxx.jar com.example.Demo`），普通 App 不用 |
| `dvz`（Dalvik Zygote 的缩写） | 早期专门用来**起一个精简 Zygote** 的入口，逻辑并入 `app_process` 后基本退役 | 历史遗留，现代已不单独使用 |
| `app_process` | **Framework 的正牌入口**：它就是 `AndroidRuntime` 的载体，`--zygote` 时起 Zygote、`--application` 时起普通 App；会做 `startVm` + `startReg`（注册全部系统 JNI）+ 反射调用入口类 | Zygote、SystemServer、所有 App 进程最终都跑在 `app_process` 上 |

一句话区分：`dalvikvm` 是"裸 VM"，`app_process` 是"带 Android 全套环境的 VM"——普通 App 之所以能 `Handler`/`Binder`/`Bitmap` 直接用，是因为 `app_process` 在 `AndroidRuntime::start` 里把 `gRegJNI[]` 几千个 JNI 方法一次性注册好了。

**虚拟机堆参数怎么影响每个 App**：`dalvik.vm.heapsize` 是单进程堆的**硬上限**（超出直接 OOM），`dalvik.vm.heapgrowthlimit` 是**软上限**（默认 `largeHeap=false` 时实际被夹在 growthlimit，申请到这个值就频繁 GC）；`android:largeHeap="true"` 只是把软上限提高到 heapsize，**不是免死金牌**，也不改变"堆越大 GC 越久"的事实。

整体调用栈：

```
App_main.main
  AndroidRuntime.start
    startVm            // 创建 ART
    startReg           // 注册 JNI（含 com_android_internal_os_Zygote 的 native 方法）
    ZygoteInit.main    // ====== 进入 Java 世界 ======
        ZygoteServer 建 socket
        preload        // 预加载类、资源、so、OpenGL、WebView、JCA
        forkSystemServer
        runSelectLoop  // 等待 fork 请求
```

### 4.3 预加载：Zygote 真正的价值所在

```java
// frameworks/base/core/java/com/android/internal/os/ZygoteInit.java
static void preload(TimingsTraceLog bootTimingsTraceLog) {
    beginPreload();
    preloadClasses();                    // 读 /system/etc/preloaded-classes，逐条 Class.forName
    cacheNonBootClasspathClassLoaders();
    preloadResources();                  // mResources.getSystem().startPreloading()
    nativePreloadAppProcessHALs();
    maybePreloadGraphicsDriver();
    preloadSharedLibraries();            // libandroid.so / libcompiler_rt.so / libjnigraphics.so
    preloadTextResources();              // Hyphenator / 字体
    WebViewFactory.prepareWebViewInZygote();
    endPreload();
    warmUpJcaProviders();                // 预热 JCA，避免 App 里初始化加密卡住
    sPreloadComplete = true;
}
```

| 预加载项 | 内容 | 代价 / 收益 |
|---|---|---|
| `preloadClasses` | `/system/etc/preloaded-classes`，约 4000+ 个 framework 类 | 约数百 ms；换来所有 App 免加载 |
| `preloadResources` | framework-res.apk 的系统资源、drawable、color state list | App 启动时 `getSystem()` 资源已就绪 |
| `preloadSharedLibraries` | `libandroid.so`、`libcompiler_rt.so`、`libjnigraphics.so` | dlopen 提前完成 |
| `maybePreloadGraphicsDriver` | 加载 `libGLES`/`libvulkan` 驱动 | GPU 驱动加载很贵，提前吃掉 |
| `WebViewFactory.prepareWebViewInZygote` | 确定 WebView provider 并预加载其 so | 避免 App 首次用 WebView 卡 200ms+ |
| `warmUpJcaProviders` | 预热 JCA Provider（如 SunJce、AndroidKeyStore） | 避免 App 内首次加解密做 ICU/PRNG 初始化 |

**preload 的两面性**：preload 越多，Zygote 启动越慢（开机慢），但 App 启动越快。Android 9 起把 WebView provider 也放进来、`preloaded-classes` 由工具生成（`frameworks/base/tools/preload/`），厂商裁剪 ROM 常在这里做文章。

### 4.4 forkSystemServer

```java
private static Runnable forkSystemServer(String abiList, String socketName,
                                         ZygoteServer zygoteServer) {
    // 组装 --setuid=1000 --setgid=1000 --capabilities=... --nice-name=system_server ...
    int pid = Zygote.forkSystemServer(
            parsedArgs.mUid, parsedArgs.mGid, parsedArgs.mGids,
            parsedArgs.mRuntimeFlags, null,
            parsedArgs.mPermittedCapabilities, parsedArgs.mEffectiveCapabilities);
    if (pid == 0) {                       // ====== 子进程（system_server）======
        if (hasSecondZygote(abiList)) {
            waitForSecondaryZygote(socketName);   // 64/32 双 Zygote 同步
        }
        zygoteServer.closeServerSocket();         // 子进程不需要监听 socket
        return handleSystemServerProcess(parsedArgs);
    }
    return null;                          // ====== 父进程（Zygote）继续 ======
}
```

`handleSystemServerProcess` → `ZygoteInit.zygoteInit`：

```java
public static final Runnable zygoteInit(int targetSdkVersion, String[] argv, ClassLoader classLoader) {
    RuntimeInit.commonInit();      // 设置默认 UncaughtExceptionHandler、时区、Log 重定向
    ZygoteInit.nativeZygoteInit(); // native：启动 Binder 线程池！
    return RuntimeInit.applicationInit(targetSdkVersion, argv, classLoader);
}
```

`nativeZygoteInit()` 走 JNI 到 `AppRuntime::onZygoteInit()`：

```cpp
virtual void onZygoteInit() {
    sp<ProcessState> proc = ProcessState::self();
    proc->startThreadPool();        // 打开 binder 驱动 + mmap + 起 binder 线程
}
```

这就是"**Java 进程何时具备 Binder 能力**"的答案：不是继承来的，是 fork 之后由 `nativeZygoteInit()` 自己重新打开驱动、重新 mmap、重新起线程池的（Java 侧 `BinderInternal` 拿到的是 `ProcessState` 的 `mVMStart` 映射）。

最后 `RuntimeInit.applicationInit` → `findStaticMain("com.android.server.SystemServer", ...)` → 返回 `MethodAndArgsCaller`：

```java
protected static Runnable findStaticMain(String className, String[] argv, ClassLoader classLoader) {
    Class<?> cl = Class.forName(className, true, classLoader);
    Method m = cl.getMethod("main", new Class[] { String[].class });
    return new MethodAndArgsCaller(m, argv);   // 故意不直接 invoke，而是抛回 main() 调用
}
static class MethodAndArgsCaller implements Runnable {
    public void run() { mMethod.invoke(null, new Object[] { mArgs }); }
}
```

> 为什么要把 `main()` 包成 Runnable 一路抛回 `ZygoteInit.main()` 再执行，而不是在 fork 后立刻 invoke？
> 因为 fork 之后进程的调用栈上还残留着 Zygote 的栈帧（socket 监听、preload 等），直接 invoke 会让 SystemServer 一直在 Zygote 的栈上生长，栈内容里混着 Zygote 的局部变量与锁。抛异常（`Zygote.MethodAndArgsCaller`）一路 unwind 到 `ZygoteInit.main()` 的 catch 块，可以**清空调用栈**，让新进程从一个干净的栈顶开始执行自己的 `main()`，同时把 Zygote 持有的栈上引用彻底丢掉。

### 4.5 runSelectLoop 与 socket 监听

```java
Runnable runSelectLoop(String abiList) {
    ArrayList<FileDescriptor> socketFDs = new ArrayList<>();
    ArrayList<ZygoteConnection> peers = new ArrayList<>();
    socketFDs.add(mZygoteSocket.getFileDescriptor());   // index 0：监听 socket
    peers.add(null);
    while (true) {
        StructPollfd[] pollFDs = new StructPollfd[socketFDs.size()];
        // ... 填充，POLLIN
        Os.poll(pollFDs, -1);                            // I/O 多路复用，阻塞
        while (--pollIndex >= 0) {
            if (pollIndex == 0) {
                ZygoteConnection newPeer = acceptCommandPeer(abiList);  // 新连接
                peers.add(newPeer);
                socketFDs.add(newPeer.getFileDescriptor());
            } else {
                ZygoteConnection connection = peers.get(pollIndex);
                final Runnable command = connection.processOneCommand(this);  // 处理 fork 请求
                if (command != null) return command;      // 子进程：返回 MethodAndArgsCaller
            }
        }
    }
}
```

要点：
- `Os.poll` 是 **I/O 多路复用**，一个线程同时监听 listening socket + 所有已建立连接 + USAP pool event fd。
- 单个 socket 连接、单线程串行处理 fork：因为 `fork()` 必须**单线程**执行（见 4.7）。
- `processOneCommand` 返回非 null 时说明当前是子进程，直接 return 交给 `ZygoteInit.main()` 执行 `caller.run()`。

#### `registerZygoteSocket`：socket fd 从哪来

Zygote 自己**不创建** `/dev/socket/zygote` 这个文件——它是 init 在解析 `service zygote ...` 段时，看到 `socket zygote stream 666` 这个 Option，由 init 在启动 zygote 进程**之前**就用 `socket()` 系统调用创建好、绑定到 `/dev/socket/zygote`、再通过 `ANDROID_SOCKET_ENV` 环境变量把 fd 编号传给 zygote：

```java
// ZygoteInit.registerZygoteSocket
static LocalServerSocket registerZygoteSocket(String socketName) {
    // 1) init 已经把 fd 编号塞进环境变量 ANDROID_SOCKET_<socketName>
    final int fd;
    fileDescriptor = new FileDescriptor();
    String env = System.getenv(ANDROID_SOCKET_ENV + socketName);  // 例如 "ANDROID_SOCKET_zygote"
    fileDescriptor.getInt$();  // 反射拿到 FD 整数
    // 2) 包装成 LocalServerSocket（不是自己 bind + listen）
    LocalServerSocket serverSocket = new LocalServerSocket(fileDescriptor);
    // 3) 设置为非阻塞，配合后面的 Os.poll 多路复用
    Os.setsockoptInt(fd, SOL_SOCKET, SO_PASSCRED, 1);
    return serverSocket;
}
```

这条链解释了一个"先有鸡还是先有蛋"：**为什么 Zygote 起来就能 accept，而不用自己 `bind("/dev/socket/zygote")`？** 因为 socket 文件、权限（666）、fd 传递全是 init 在 `fork()` zygote 之前就做好的，zygote 只负责"接 fd + listen + poll"。任何 App 进程要 fork，都是 `Process.start` 走 `ProcessState` 连到 `/dev/socket/zygote` 这个已存在的 socket。

#### fork 之后：子进程必须关掉监听 socket

`handleChildProc`（以及 `forkSystemServer` 的子进程分支）做的第一件事就是 `zygoteServer.closeServerSocket()`。原因：子进程是一个"专门干一件事就要走"的 App 进程，它**绝不能**继续持有 Zygote 的 listening socket——否则 AMS 后来发 fork 请求时，内核会把连接随机分给"Zygote 父进程"和"这个 App 子进程"两个 listening socket 中的任意一个，fork 请求就可能被一个 App 进程接走，直接灾难。这也是 `forkAndSpecialize` 里 `closeSocket()` 的硬要求。

### 4.6 为什么 Zygote 用 socket 而不是 Binder

| 维度 | Binder 方案 | socket（现状） |
|---|---|---|
| 启用成本 | 需 open 驱动 → mmap → 注册 binder 线程 → 注册到 SM → 客户端再查 SM → 再发起调用；来回多次 IPC | 父子进程天然是 socket 两端，connect 一次即可 |
| fork 安全性 | **fork 会继承 binder fd 与 mmap 内存**，父子在驱动层共用 `binder_proc` 数据结构，导致状态污染，必须关旧 fd 再重新初始化 | fd 可在 `forkAndSpecialize` 时显式 close，无共享内核结构 |
| 多线程死锁 | Binder 依赖线程池（`startThreadPool`），而 **fork 只复制调用线程**，若 fork 瞬间别的线程持有了某个锁，子进程里这把锁永远不会被释放 → 死锁 | Zygote 保持接近单线程，可控 |
| 语义匹配 | Binder 是"面向服务的调用" | fork 请求本质是"一串参数 + 一个阻塞返回值"，纯字节流就够 |

经典的死锁场景（面试高频）：

```
父进程（system_server / 多线程）
  线程 A：malloc 内部拿到 heap lock，正在写内存
  线程 B：调用 fork()
  -> 子进程只有线程 B，子进程里任何 malloc 都会去拿 heap lock
  -> heap lock 在子进程中被"复制"成已持有状态，而持有者线程 A 并不存在
  -> 死锁
```

所以：
1. **Zygote 尽量单线程**，fork 前 `ZygoteHooks.preFork()` 会停掉 Daemon 线程（GC、JIT、HeapTaskDaemon、ReferenceQueueDaemon）并做堆整理，`postFork()` 再恢复；
2. **绝不使用 Binder** 来做 fork 通道；
3. 这也是"不让 system_server 去 fork App"的核心理由（system_server 有一百多个线程）。

### 4.7 为什么不让 system_server 孵化 App

| 理由 | 说明 |
|---|---|
| 线程多 → fork 不安全 | system_server 有主线程 + `ActivityManager` + `android.ui` + `android.fg` + `android.io` + `android.display` + `binder:N` + `CpuTracker` 等数十个线程，fork 极易死锁 |
| 内存不干净 | system_server 里跑着 AMS/WMS/PMS 的成百上千个对象、`ProcessRecord`、`ActivityRecord` 缓存，App 进程不需要继承这些"脏"东西 |
| 职责分离 | Zygote 只放"SystemServer 与 App 都要的东西"（VM、framework 类、资源），其余各自后加 |

一句话：**Zygote 是"公共初始化"的容器，SystemServer 是"系统服务"的容器，两者必须分开，否则 fork 出来的 App 会带着一堆系统服务状态出生。**

### 4.8 copy-on-write 与内存共享

```
                 Zygote 进程（虚拟地址空间）
   +--------------------------------------------+
   |  ART heap (boot image / preloaded classes) |<--- 所有 App 进程共享同一份物理页
   |  framework-res.apk resources               |<--- （只读，永不 COW）
   |  libandroid.so / libc.so / libart.so       |<--- 代码段本来就是共享的
   |  Zygote 的 Java 对象（preload 结果）        |
   +--------------------------------------------+
        | fork()
        +--> App1: 页表指向同一批物理页，PTE 全部标记为只读
        |      写入某页 -> 触发 page fault -> 内核复制该页 -> App1 得到私有副本
        +--> App2: 同理
```

- 只读页（代码、boot image、preloaded classes、资源表）**永远不复制**，所有进程共享物理页；
- 只有被写入的堆页才会 COW，ART 启动后 GC/对象分配主要发生在已有堆上，所以实际 COW 页数远小于 RSS；
- 这也是为什么 `dumpsys meminfo` 里 App 的 PSS 远小于 RSS，合计所有进程的 PSS 才接近真实占用；
- Zygote 的 Java 堆在 fork 前会被 `preFork()` 压缩整理，减少 COW 时需要复制的脏页。

### 4.9 USAP（Unspecialized App Process）机制 [补充]

Android 10 引入，解决"fork 是同步阻塞"的问题。

| 模式 | 流程 | 特点 |
|---|---|---|
| 传统 fork | AMS 发参数 → Zygote 阻塞 fork → 专业化（setuid/SELinux/挂载）→ 返回 pid | 每次启动都付一次 fork 成本，且 Zygote 在 fork 期间不能服务其他请求 |
| USAP 池 | Zygote 空闲时**预先 fork** 一批"未专业化"进程，放在池里（默认上限 3~10，可配）→ AMS 请求时从池里取一个，通过 `usap_pool_primary` socket 把参数发过去，进程**自己专业化自己** | fork 成本提前摊销，AMS 拿到进程更快；专业化不再阻塞 Zygote |

关键细节：
- USAP 进程在池里还是 Zygote 的子进程，参数通过独立 socket 下发，专业化动作（`Zygote.specialize()`）在 USAP 进程内完成；
- `Process.start(..., useUsapPool=true)` 决定是否走池；不支持的场景（如 `startChildZygote`、需要特定 ABI）仍走传统 fork；
- 开关：`usap_pool_enabled`、`usap_pool_size_max/min`、`usap_pool_refill_delay_ms`；设备低内存或 32 位进程默认可能关闭；
- init.rc 中 `socket usap_pool_primary stream 660 root system` 就是给它的通道；
- Android 12 又加了 USAP 的 `spawn_using_usap_pool` 统计与更激进的 refill 策略。

### 4.10 Zygote vs SystemServer 对比

| 维度 | Zygote | SystemServer |
|---|---|---|
| 父进程 | init | Zygote |
| 启动方式 | init `fork + execve app_process` | Zygote `fork()`（不 execve，直接继承 VM） |
| 主要职责 | 建 VM、预加载、fork SystemServer 与 App | 创建并调度 100+ 系统服务 |
| Binder | **不启用**（刻意） | `nativeZygoteInit()` → `startThreadPool()` 启用 |
| IPC 通道 | `/dev/socket/zygote`（Unix Domain Socket） | Binder（自身是大量服务的 Server 端） |
| 线程 | 尽量单线程（1 个 select loop + ART daemon） | 数十个：main、`ActivityManager`、`android.ui`、`android.fg`、`android.io`、`android.display`、`binder:N`、`CpuTracker`、`Watchdog` |
| 是否 fork 别人 | 是（App、SystemServer） | 否（只通过 Zygote 请求 fork） |
| 死亡后果 | init `onrestart` 重启它 → 连带重启 audioserver/cameraserver/media/netd/wificond → 相当于软重启 framework | Zygote 死亡通常一起重启；servicemanager 死亡会触发 zygote 重启 |
| 内存特征 | 干净、只读为主、高度共享 | 脏、私有、含大量系统服务对象 |

---

## 五、SystemServer：Java 世界的服务中枢

### 5.1 从 fork 到 `SystemServer.run()`

```
ZygoteInit.forkSystemServer()
  -> Zygote.forkSystemServer()  (native, com_android_internal_os_Zygote.cpp)
     -> ZygoteHooks.preFork()
     -> fork()
     -> ZygoteHooks.postFork()
  -> handleSystemServerProcess()
     -> ZygoteInit.zygoteInit()
        -> RuntimeInit.commonInit()
        -> ZygoteInit.nativeZygoteInit()   -> AppRuntime::onZygoteInit()
                                             -> ProcessState::self()
                                             -> startThreadPool()   [Binder 就绪]
        -> RuntimeInit.applicationInit()
           -> findStaticMain("com.android.server.SystemServer", ...)
              -> MethodAndArgsCaller
  -> ZygoteInit.main() 中 caller.run()
     -> SystemServer.main()
        -> new SystemServer().run()
```

```java
// frameworks/base/services/java/com/android/server/SystemServer.java
private void run() {
    TimingsTraceLog t = new TimingsTraceLog(SYSTEM_SERVER_TIMING_TAG, Trace.TRACE_TAG_SYSTEM_SERVER);
    Looper.prepareMainLooper();              // 1) 主线程 Looper
    System.loadLibrary("android_servers");   // 2) 加载 libandroid_servers.so
    createSystemContext();                   // 3) 创建 system 进程的 Context / ActivityThread / LoadedApk
    mSystemServiceManager = new SystemServiceManager(mSystemContext);
    mSystemServiceManager.setStartInfo(...);
    // 4) 分批启动
    startBootstrapServices(t);
    startCoreServices(t);
    startOtherServices(t);
    // 5) 进入循环
    Looper.loop();
    throw new RuntimeException("Main thread loop unexpectedly exited");
}
```

`createSystemContext()` 做的事（**system_server 也是一个"特殊 App"**）：

```java
private void createSystemContext() {
    ActivityThread activityThread = ActivityThread.systemMain();
    mSystemContext = activityThread.getSystemContext();
    mSystemContext.setTheme(DEFAULT_SYSTEM_THEME);
    final Context systemUiContext = activityThread.getSystemUiContext();
    systemUiContext.setTheme(DEFAULT_SYSTEM_THEME);
}
```

### 5.2 三类服务的分批启动

分**批**是为了解决服务之间的依赖（PMS 需要 Installer、AMS 需要 PMS、WMS 需要 AMS...），分**阶段**是为了解决"什么时候可以让第三方 App 跑起来"。

| 批次 | 代表服务 | 说明 |
|---|---|---|
| `startBootstrapServices` | `Installer`、`DeviceIdentifiersPolicyService`、`ActivityTaskManagerService.Lifecycle`、`ActivityManagerService.Lifecycle`、`PowerManagerService`、`RecoverySystemService`、`LightsService`、`DisplayManagerService`、`PackageManagerService`、`UserManagerService`、`OverlayManagerService`、`SensorPrivacyService` | 最底层、被依赖最多的；AMS/PMS 先起来才能调度后面的 |
| `startCoreServices` | `SystemConfigService`、`BatteryService`、`UsageStatsService`、`WebViewUpdateService`、`CachedDeviceStateService`、`BinderCallsStatsService`、`LooperStatsService`、`BugreportManagerService`、`GpuService` | 相对独立、系统运行必需 |
| `startOtherServices` | `InputManagerService`、`WindowManagerService`、`StatusBarManagerService`、`NotificationManagerService`、`AlarmManagerService`、`VibratorService`、`LocationManagerService`、`ConnectivityService`、`NetworkPolicyManagerService`、`StorageManagerService`、`TelephonyRegistry`、`MediaRouterService`、`DreamManagerService`、`JobSchedulerService`、`SoundTriggerService`、`BiometricService` ... | 数量最多；尾部调用各服务 `systemReady()` 并启动 SystemUI |

关键的顺序约束：

```
Installer (installd 的 client)  必须先于 PMS
ActivityTaskManagerService      必须先于 AMS（AMS 构造需要 atm）
PowerManagerService             先于 DisplayManagerService
PackageManagerService           先于 AMS 的 setSystemProcess（要查 "android" 包的 ApplicationInfo）
WindowManagerService            在 startOtherServices，且需要 AMS 已存在
```

### 5.2.1 SystemServer 里的"练手小服务"

早期 SystemServer 用一批小服务讲解"分析套路"，它们的机制本身是冷门考点：

| 服务 | 机制 | 一句话考点 |
|---|---|---|
| `EntropyService` | 定期把自身生成的随机数据写回 `/dev/urandom`，维护 `/data/system/entropy.dat` | 保证**重启后系统熵池不为空**，避免开机随机数质量差导致密钥弱 |
| `DropBoxManagerService` | `/data/system/dropbox`，`addText/addData`，tag 形如 `data_app_crash`/`system_app_anr`/`wtf`；配额由 `dropbox_age_seconds`/`dropbox_max_files`/`dropbox_quota_kb` 控制 | 系统级崩溃/ANR **黑匣子**，`dumpsys dropbox` 可读 |
| `DiskStatsService` | `reportFreeSpace`，本质是 `statfs` | 给 `dumpsys diskstats` 用 |
| `DeviceStorageMonitorService` | 监听 `/data` 剩余空间，低于阈值广播 `ACTION_DEVICE_STORAGE_LOW`，恢复时 `ACTION_DEVICE_STORAGE_OK` | "存储空间不足"通知的来源 |
| `SamplingProfilerService` | 基于 `SamplingProfilerIntegration`，用**采样**方式抓 `system_server` 的栈并 dump 成 traces 文件 | 早期性能剖析工具（现代已被 `simpleperf`/`perfetto` 取代） |
| `ClipboardService` | `setPrimaryClip`/`getPrimaryClip`，做 uid 校验与"前台/输入法"限制 | 剪贴板是**全局跨进程数据区**，权限是重点 |

**早期 SystemServer 服务的三种启动模式**：SystemServer 里创建一个系统服务，历史上有三种写法，面试能对上号即可：

| 模式 | 写法 | 谁用 | 后缀含义 |
|---|---|---|---|
| 模式 1 | 构造函数里 `new` 出对象，构造函数内部自己起线程 | 早期重服务 | `.1` |
| 模式 2 | 静态 `getInstance()` 单例，外部不 new | 无状态小服务 | `.2` = 创建后立刻调 `init()` |
| 模式 3 | 提供一个 `main()` 静态方法，SystemServer 反射调用 | 标准 Java 系统服务 | `.3` = 创建后立刻调 `systemReady()` |

AMS 走的是**自定义路径**，不归上面三种：`main()` → `setSystemProcess()` → `installProviders()` → `systemReady()`。现代 SystemServer 已统一走 `SystemServiceManager.startService(XxxService.class)` + `onStart()/onBootPhase()`，但这条"先建对象、再 install providers、最后 systemReady 调起 Home"的依赖顺序没变。

**Watchdog（系统服务的看门狗）**：SystemServer 内部线程，`addMonitor()` 注册被监控服务，`monitor()` 拿锁探活；超时（约 30s 量级）触发打印 `/data/anr/traces.txt` 并**直接重启 system_server**（整机软重启）。排查"system_server 反复死"先看 Watchdog。

### 5.3 启动阶段（boot phase）

`SystemServiceManager.startBootPhase(int phase)` 会遍历所有已注册服务回调 `onBootPhase(phase)`：

| Phase 常量 | 值 | 含义 |
|---|---|---|
| `PHASE_WAIT_FOR_DEFAULT_DISPLAY` | 100 | 依赖默认显示的服务请等待 |
| `PHASE_LOCK_SETTINGS_READY` | 480 | Settings 可以读锁屏相关数据 |
| `PHASE_SYSTEM_SERVICES_READY` | 500 | 系统核心服务就绪，可以安全调用核心服务 |
| `PHASE_DEVICE_SPECIFIC_SERVICES_READY` | 520 | 设备厂商服务就绪 |
| `PHASE_ACTIVITY_MANAGER_READY` | 550 | AMS 就绪（即 `systemReady()`） |
| `PHASE_THIRD_PARTY_APPS_CAN_START` | 600 | **第三方 App 此时才允许被启动** |
| `PHASE_BOOT_COMPLETED` | 1000 | 开机完成，发 `ACTION_BOOT_COMPLETED` |

面试常问："为什么 `Application.onCreate()` 里拿不到某些系统服务的数据？" —— 因为你的进程最早也只能在 600 之后启动，而某些服务（如 PMS 的完整扫描、JobScheduler 的持久化）可能到 1000 才完全就绪。

### 5.4 systemReady 与 Launcher

```java
private void startOtherServices() {
    ...
    mActivityManagerService.installSystemProviders();   // 安装 SettingsProvider 等系统 Provider
    mActivityManagerService.setWindowManager(wm);
    wm.onInitReady();
    ...
    mActivityManagerService.systemReady(() -> {         // goingCallback
        mActivityManagerService.startObservingNativeCrashes();
        mWebViewUpdateService.prepareWebViewInSystemServer();
        startSystemUi(context, windowManagerF);         // 启动 SystemUI
        networkManagementF.systemReady();
        ...
        // 各服务 systemReady
        wm.systemReady();
        mPackageManagerService.systemReady();
        mPowerManagerService.systemReady();
        mDisplayManagerService.systemReady();
    }, BOOT_TIMINGS_TRACE_LOG);
}
```

---

## 六、AMS / ATMS：组件与进程的总调度

### 6.1 AMS 的创建与启动

```java
// SystemServer.startBootstrapServices()
ActivityTaskManagerService atm = mSystemServiceManager
        .startService(ActivityTaskManagerService.Lifecycle.class).getService();
mActivityManagerService = ActivityManagerService.Lifecycle.startService(mSystemServiceManager, atm);
mActivityManagerService.setSystemServiceManager(mSystemServiceManager);
mActivityManagerService.setInstaller(installer);
...
mActivityManagerService.setSystemProcess();
```

```java
public static final class Lifecycle extends SystemService {
    private final ActivityManagerService mService;
    public Lifecycle(Context context) {
        super(context);
        mService = new ActivityManagerService(context, sAtm);   // 构造 AMS
    }
    @Override public void onStart() { mService.start(); }
    public ActivityManagerService getService() { return mService; }
}
```

AMS 构造函数里初始化了什么（理解 AMS 的"全家桶"）：

```java
public ActivityManagerService(Context systemContext, ActivityTaskManagerService atm) {
    mSystemThread = ActivityThread.currentActivityThread();
    mHandlerThread = new ServiceThread(TAG, THREAD_PRIORITY_FOREGROUND, false);  // "ActivityManager"
    mHandlerThread.start();
    mHandler = new MainHandler(mHandlerThread.getLooper());
    mUiHandler = mInjector.getUiHandler(this);
    mLowMemDetector = new LowMemDetector(this);                 // 低内存监控
    mFgBroadcastQueue = new BroadcastQueue(this, mHandler, "foreground", foreConstants, false);
    mBgBroadcastQueue = new BroadcastQueue(this, mHandler, "background", backConstants, true);
    mOffloadBroadcastQueue = new BroadcastQueue(this, mHandler, "offload", offloadConstants, true);
    mServices = new ActiveServices(this);                       // Service 管理
    mProviderMap = new ProviderMap(this);                       // ContentProvider 管理
    mAppErrors = new AppErrors(mUiContext, this, mPackageWatchdog);
    final File systemDir = SystemServiceManager.ensureSystemDir();   // /data/system
    mProcessStats = new ProcessStatsService(this, new File(systemDir, "procstats"));
    mActivityTaskManager = atm;
    mActivityTaskManager.initialize(mIntentFirewall, mPendingIntentController,
                                    DisplayThread.get().getLooper());
    mProcessCpuThread = new Thread("CpuTracker") { ... };       // CPU 统计线程
    ...
}
```

`start()`：

```java
private void start() {
    removeAllProcessGroups();
    mProcessCpuThread.start();
    mBatteryStatsService.publish();
    LocalServices.addService(ActivityManagerInternal.class, new LocalService());
    mActivityTaskManager.onActivityManagerInternalAdded();
    mUgmInternal.onActivityManagerInternalAdded();
    mPendingIntentController.onActivityManagerInternalAdded();
}
```

### 6.1.1 AMS 关键超时常量（面试常考数值）

AMS 内部一批硬编码超时/上限常量，是"为什么 `onPause` 不能做重活""为什么系统会强杀"的源码依据：

| 常量 | 值 | 含义 / 推论 |
|---|---|---|
| `PAUSE_TIMEOUT` | **500 ms** | `onPause()` 最长容忍 500ms，超时 AMS 就当卡死继续走——这就是 `onPause` 必须极快的根因 |
| `LAUNCH_TIMEOUT` | **10 s** | 一个 Activity 从请求到 onResume 的总启动超时 |
| `PROC_START_TIMEOUT` | **10 s** | 进程被 fork 后必须在此时间内 `attachApplication` 报告 AMS，否则判其启动失败 |
| `IDLE_TIMEOUT` | **10 s** | 客户端空闲超时，到点强制触发 `activityIdleInternal()` 去 stop 旧 Activity |
| `MAX_ACTIVITIES` | **20** | 后台缓存 Activity 上限，超出即强杀最低优先级 |
| `MAX_RECENT_TASKS` | **20** | 最近任务列表上限 |
| `MAX_HIDDEN_APPS` | **15** | 隐藏（cached）进程上限，超出直接 kill |
| `MAX_SERVICE_INACTIVITY` | **30 min** | Service 超过此时间无活动即被降级（SERVICE_ADJ → SERVICE_B_ADJ） |

AMS 的三大档案类（现代对应 ATMS 体系）：

| 类 | 本质 | 关键字段 |
|---|---|---|
| `ProcessRecord` | 进程档案 | `ApplicationInfo info`/`processName`/`pkgList`；`maxAdj`/`curAdj`/`setAdj`/`curRawAdj`/`setRawAdj`/`hiddenAdj`/`curSchedGroup`/`setSchedGroup`；`activities`/`services` |

> adj 相关的字段成对出现，别搞混：`curXxx` 是**这次算出来的新值**，`setXxx` 是**上次已经写到内核的值**——`updateOomAdjLocked` 每轮先算 `curAdj`，只有 `curAdj != setAdj` 时才 `setOomAdj()` 写 `/proc/<pid>/oom_score_adj`，写完把 `setAdj = curAdj`。`curRawAdj/setRawAdj` 是"未被 `maxAdj` 夹住"的原始 adj，用于调试和判断。
| `ActivityRecord`（旧名 `HistoryRecord`） | Activity 档案，本身是 Binder（基于 `IApplicationToken.Stub`），供 WMS 做 IPC | 包名/进程名/路径/主题 + 运行态（idle/stop/finishing） |
| `TaskRecord` | 任务栈 | `taskId`/`intent`/`numActivities`；**不含 Activity 列表**，需遍历栈反查 |

AMS 内部还有五个队列：`mHistory`（运行中的 Activity）、`mLRUActivities`（LRU 全量）、`mPendingActivityLaunches`（暂存）、`mStoppingActivities`（已 pause 待 stop）、`mFinishingActivities`（已 finish 待回收）。状态指针：`mPausingActivity`/`mResumedActivity`/`mFocusedActivity`/`mLastPausedActivity`。

**"优先启动、其次停止"调度哲学**：启动 B 时只 `pause` A（不 stop），等 B 的主线程空闲（`Idler` IdleHandler 触发）后才真正 stop A。`activityIdleInternal()` 有四个触发源：① 新 Activity resume 后注册的 `Idler`；② WMS 通知窗口可见；③ `completePausedLocked()` 中 `mStoppingActivities.size() > 3`；④ `IDLE_TIMEOUT_MSG`（10s 超时）。

### 6.2 setSystemProcess：把 system_server 自己注册成"一个 App"

```java
public void setSystemProcess() {
    ServiceManager.addService(Context.ACTIVITY_SERVICE, this, true,
            DUMP_FLAG_PRIORITY_CRITICAL | DUMP_FLAG_PRIORITY_NORMAL | DUMP_FLAG_PROTO);
    ServiceManager.addService(ProcessStats.SERVICE_NAME, mProcessStats);
    ServiceManager.addService("meminfo", new MemBinder(this), false, DUMP_FLAG_PRIORITY_HIGH);
    ServiceManager.addService("gfxinfo", new GraphicsBinder(this));
    ServiceManager.addService("dbinfo", new DbBinder(this));
    if (MONITOR_CPU_USAGE) {
        ServiceManager.addService("cpuinfo", new CpuBinder(this), false, DUMP_FLAG_PRIORITY_CRITICAL);
    }
    ServiceManager.addService("permission", new PermissionController(this));
    ServiceManager.addService("processinfo", new ProcessInfoService(this));
    // 关键：把 framework-res.apk（包名为 "android"）当作一个应用的 ApplicationInfo 装载
    ApplicationInfo info = mContext.getPackageManager()
            .getApplicationInfo("android", STOCK_PM_FLAGS | MATCH_SYSTEM_ONLY);
    mSystemThread.installSystemApplicationInfo(info, getClass().getClassLoader());
    synchronized (this) {
        ProcessRecord app = mProcessList.newProcessRecordLocked(info, info.processName, ...);
        app.setPersistent(true);
        app.pid = MY_PID;                      // system_server 自己
        app.maxAdj = ProcessList.SYSTEM_ADJ;   // -900
        app.makeActive(mSystemThread.getApplicationThread(), mProcessStats);
        mPidsSelfLocked.put(app);
        mProcessList.updateLruProcessLocked(app, false, null);
        updateOomAdjLocked(OomAdjuster.OOM_ADJ_REASON_NONE);
    }
}
```

> `packages-compat.xml`：`setSystemProcess` 流程里还会读一份 `/data/system/packages-compat.xml`，记录版本升级时的兼容性映射（旧包名 → 新包名、旧权限名 → 新权限名、旧签名兼容规则），用于老数据在新版本上回放兼容。它和 `packages.xml`（当前安装状态快照）是两份不同的文件。

注册的服务一览（对应 `adb shell service list` 与 `dumpsys` 的入口）：

| 服务名 | 用途 |
|---|---|
| `activity` | AMS 本体 |
| `procstats` | 进程运行统计 |
| `meminfo` | `dumpsys meminfo` |
| `gfxinfo` | `dumpsys gfxinfo`（帧统计） |
| `dbinfo` | `dumpsys dbinfo` |
| `cpuinfo` | `dumpsys cpuinfo` |
| `permission` | 权限控制器 |
| `processinfo` | 进程 OOM adj / proc state 查询 |

### 6.3 systemReady → Launcher

```java
public void systemReady(final Runnable goingCallback, TimingsTraceLog traceLog) {
    mActivityTaskManager.onSystemReady();
    mSystemReady = true;
    // 1) 杀掉在 AMS 就绪前就起来、但不允许在 booting 期间存在的进程
    ArrayList<ProcessRecord> procsToKill = null;
    synchronized (mPidsSelfLocked) {
        for (int i = mPidsSelfLocked.size() - 1; i >= 0; i--) {
            ProcessRecord proc = mPidsSelfLocked.valueAt(i);
            if (!isAllowedWhileBooting(proc.info)) { procsToKill.add(proc); }
        }
    }
    for (ProcessRecord proc : procsToKill) {
        mProcessList.removeProcessLocked(proc, true, false, "system update done");
    }
    mProcessesReady = true;                    // 至此才能创建普通 App 进程
    ...
    if (goingCallback != null) goingCallback.run();     // SystemUI、WebView、native crash 监听
    ...
    mAtmInternal.startHomeOnAllDisplays(currentUserId, "systemReady");   // 启动桌面
    ...
}
```

Launcher 的匹配逻辑：`ActivityManagerService`/`RootActivityContainer` 构造一个 `CATEGORY_HOME` 的 Intent，交给 PMS `resolveIntent`，找到系统里 `android.intent.category.HOME` 且优先级最高的 Activity（通常是 `com.android.launcher3`），然后走与启动普通 App 完全相同的路径（`startHomeActivity` → `ActivityStarter` → 若无进程则 `startProcess`）。

**Launcher 显示图标的来源**：`LauncherModel.LoaderTask.run()` → `mPm.queryIntentActivitiesAsUser()` 向 PMS 查询所有带 `CATEGORY_LAUNCHER` 的 Activity，再读图标与 label。这就是为什么"新装 App 桌面图标会延迟出现"——它依赖 PMS 扫描完成 + Launcher 收到 `ACTION_PACKAGE_ADDED` 广播。

### 6.4 AMS 与 ATMS 的分工（Android 10+）

| 能力 | Android 9 及以前 | Android 10+ |
|---|---|---|
| 四大组件调度 | 全在 AMS | **ATMS**（`ActivityTaskManagerService`）接管 Activity / Task / Stack；AMS 保留 Service / Broadcast / Provider / 进程 / OOM |
| 服务名 | `activity`（AMS） | `activity`（ATMS 的 Lifecycle 注册为 `Context.ACTIVITY_SERVICE` 指向 ATMS） |
| 客户端 API | `ActivityManager` / `AMP` | `ActivityTaskManager.getService()`（ATMS）、`ActivityManager.getService()`（AMS） |
| 锁 | 全局 `mService` 大锁 | 拆分为 ATMS 的 `mGlobalLock` 与 AMS 的 `this` 锁 |

面试口径：**Android 10 把 Activity 相关的调度从 AMS 拆到 ATMS**，目的是解耦窗口/任务栈逻辑与进程管理逻辑，为多窗口、多屏幕、折叠屏做准备。

### 6.5 AMS 启动 Activity 的调用链（时序图）

```
Launcher 进程                    system_server                         Zygote            App 进程
     |                                |                                  |                 |
     | startActivity(intent)          |                                  |                 |
     +------------------------------->|                                  |                 |
     |  Instrumentation               |                                  |                 |
     |   .execStartActivity()         |                                  |                 |
     |  -> ActivityTaskManager        |                                  |                 |
     |     .getService().startActivity|                                  |                 |
     |        (Binder)                |                                  |                 |
     |                        ATMS.startActivityAsUser                    |                 |
     |                        -> ActivityStartController.obtainStarter    |                 |
     |                        -> ActivityStarter.execute()                |                 |
     |                           -> startActivityMayWait()                |                 |
     |                             resolveIntent (PMS) -> ActivityInfo    |                 |
     |                             new ActivityRecord                     |                 |
     |                           -> startActivityUnchecked()              |                 |
     |                        resumeFocusedStacksTopActivities            |                 |
     |                        -> ActivityStack.resumeTopActivityInnerLocked                |
     |                           startPausingLocked(旧 Activity)          |                 |
     |                              -> PauseActivityItem -> 旧进程 onPause                 |
     |                           startSpecificActivityLocked()            |                 |
     |                             进程不存在 -> ActivityManagerInternal.startProcess       |
     |                                AMS.startProcessLocked               |                 |
     |                                -> ProcessList.startProcessLocked    |                 |
     |                                -> Process.start("android.app.ActivityThread")       |
     |                                -> ZygoteProcess.startViaZygote      |                 |
     |                                   socket 写参数 ------------------->|                 |
     |                                                       ZygoteConnection                |
     |                                                        .processOneCommand             |
     |                                                       Zygote.forkAndSpecialize        |
     |                                                       handleChildProc                 |
     |                                                       findStaticMain ---------------->| ActivityThread.main()
     |                                                       <---- 返回 pid --------+        |  Looper.prepareMainLooper
     |                                                                              |        |  thread.attach(false)
     |                                |<-- AMS.attachApplication(mAppThread) -------+        |
     |                                |  attachApplicationLocked                              |
     |                                |  -> thread.bindApplication() ----------------------->|
     |                                |                                                       | handleBindApplication
     |                                |                                                       | makeApplication
     |                                |                                                       | Application.onCreate
     |                                |  -> ActivityStackSupervisor.realStartActivityLocked   |
     |                                |     ClientTransaction(LaunchActivityItem +            |
     |                                |        ResumeActivityItem) -------------------------->|
     |                                |                                                       | handleLaunchActivity
     |                                |                                                       | performLaunchActivity
     |                                |                                                       | onCreate/onStart/onResume
     |                                |<---------------- activityIdle / reportFullyDrawn -----|
```

---

## 七、App 进程创建：一次 fork 的完整旅程

### 7.1 触发时机

`ActivityStackSupervisor.startSpecificActivityLocked()` 是分岔口：

```java
void startSpecificActivityLocked(ActivityRecord r, boolean andResume, boolean checkConfig) {
    final WindowProcessController wpc =
            mService.getProcessController(r.processName, r.info.applicationInfo.uid);
    if (wpc != null && wpc.hasThread()) {
        realStartActivityLocked(r, wpc, andResume, checkConfig);   // 进程 + IApplicationThread 都在
        return;
    }
    // 进程不存在 -> 发消息给 AMS 的主线程 handler 去 startProcess
    final Message msg = PooledLambda.obtainMessage(
            ActivityManagerInternal::startProcess, mService.mAmInternal, r.processName,
            r.info.applicationInfo, knownToBeDead, "activity", r.intent.getComponent());
    mService.mH.sendMessage(msg);
}
```

注意：**进程的创建是异步的**。AMS 不会阻塞等待 fork 完成，fork 完成后由新进程主动 `attachApplication` 回调 AMS，AMS 再从栈顶取出待启动组件继续调度。这个"异步 + 回调"的设计是理解冷启动时序的关键。

### 7.2 完整调用链

```
AMS.startProcess(processName, info, ...)
  -> ActivityManagerService.startProcessLocked(...)
     -> ProcessList.startProcessLocked(...)          // 构造 ProcessRecord、算 gids/runtimeFlags/seInfo
        -> entryPoint = "android.app.ActivityThread" // ★ 进程入口类
        -> ProcessList.startProcess(hostingRecord, entryPoint, app, uid, gids, ...)
           -> Process.start(entryPoint, processName, uid, gid, gids, ...)
              -> ZygoteProcess.start(..., useUsapPool = true, zygoteArgs)
                 -> ZygoteProcess.startViaZygote(...)                 // 组装 argsForZygote
                    -> openZygoteSocketIfNeeded(abi)                  // 选 primary/secondary zygote
                       -> ZygoteState.connect(LocalSocketAddress)
                    -> zygoteSendArgsAndGetResult(zygoteState, useUsapPool, args)
                       -> attemptZygoteSendArgsAndGetResult()          // write + flush
                          (或 attemptUsapSendArgsAndGetResult())       // Android 10+ USAP
                          -> readInt() 读回 pid
```

### 7.3 socket 协议与参数

```java
// ZygoteProcess.startViaZygote
ArrayList<String> argsForZygote = new ArrayList<>();
argsForZygote.add("--runtime-args");
argsForZygote.add("--setuid=" + uid);
argsForZygote.add("--setgid=" + gid);
argsForZygote.add("--setgroups=" + gids);
argsForZygote.add("--runtime-flags=" + runtimeFlags);
argsForZygote.add("--mount-external-default");   // 或 -read / -write / -full / -installer / -legacy
argsForZygote.add("--target-sdk-version=" + targetSdkVersion);
argsForZygote.add("--nice-name=" + niceName);
argsForZygote.add("--seinfo=" + seInfo);         // SELinux 上下文
argsForZygote.add("--instruction-set=" + instructionSet);
argsForZygote.add("--app-data-dir=" + appDataDir);
argsForZygote.add(processClass);                 // ★ "android.app.ActivityThread"，必须最后

String msgStr = args.size() + "\n" + String.join("\n", args) + "\n";   // 首行是参数个数
```

协议要点：
- 首行是参数**个数**，之后每行一个参数，行分隔符可以是 `\n` / `\r` / `\r\n`；
- **最后一个参数就是入口类名**，Zygote 侧 `RuntimeInit.Arguments.parseArgs()` 遇到第一个不以 `--` 开头的参数就认定为 `startClass`；
- 请求/响应是严格的一问一答：`write → flush → readInt(pid) → readBoolean(usingWrapper)`，pid < 0 抛 `ZygoteStartFailedEx("fork() failed")`；
- 连接是**长连接**，缓存在 `primaryZygoteState` / `secondaryZygoteState` 中复用；
- 32/64 位：按 ABI 选 `zygote`（primary）还是 `zygote_secondary`。

### 7.4 fork 后的专业化

```java
Runnable processOneCommand(ZygoteServer zygoteServer) {
    args = Zygote.readArgumentList(mSocketReader);
    ZygoteArguments parsedArgs = new ZygoteArguments(args);
    int pid = Zygote.forkAndSpecialize(parsedArgs.mUid, parsedArgs.mGid, parsedArgs.mGids,
            parsedArgs.mRuntimeFlags, rlimits, parsedArgs.mMountExternal, parsedArgs.mSeInfo,
            parsedArgs.mNiceName, fdsToClose, fdsToIgnore, parsedArgs.mStartChildZygote,
            parsedArgs.mInstructionSet, parsedArgs.mAppDataDir, parsedArgs.mTargetSdkVersion);
    if (pid == 0) {                       // ====== 子进程 ======
        zygoteServer.setForkChild();
        zygoteServer.closeServerSocket();
        return handleChildProc(parsedArgs, descriptors, childPipeFd, parsedArgs.mStartChildZygote);
    }
    return null;                          // ====== Zygote 继续循环 ======
}
```

`forkAndSpecialize`（native）里做的事：

```
ZygoteHooks.preFork()            停 ART daemon 线程（GC/JIT/HeapTaskDaemon/FinalizerDaemon）
fork()
ZygoteHooks.postForkCommon()     恢复 daemon；子进程里 postForkChild 清空 GC 状态
子进程：
  - setresuid/setresgid + setgroups   降权到 App uid
  - setrlimit / setsid / prctl(PR_SET_NO_NEW_PRIVS)
  - selinux_android_setcontext()      设置 SELinux domain（如 untrusted_app_27）
  - mount 外部存储（sdcardfs / FUSE）
  - 关闭从 Zygote 继承的 fd（fdsToClose）
  - unmount / 清理不该继承的挂载点
  - 设置进程名（--nice-name）
```

返回值语义：**pid == 0 子进程；pid > 0 父进程（子 pid）；pid < 0 失败**。这是 `fork()` "一次调用、两次返回"的经典形态。

### 7.5 启动入口的执行

```java
// ZygoteConnection.handleChildProc
closeSocket();   // 用 /dev/null 替换 stdio，避免子进程拿到 Zygote 的 socket
return ZygoteInit.childZygoteInit(parsedArgs.mTargetSdkVersion,
        parsedArgs.mRemainingArgs, null);
// -> RuntimeInit.findStaticMain(args.startClass, args.startArgs, classLoader)
//    -> new MethodAndArgsCaller(mainMethod, argv)
```

回到 `ZygoteInit.main()`：

```java
caller = zygoteServer.runSelectLoop(abiList);
...
if (caller != null) {
    caller.run();   // -> ActivityThread.main(String[] args)
}
```

### 7.6 "进程启动" 与 "Application 启动" 不是一回事

| 阶段 | 谁驱动 | 产物 | 完成标志 |
|---|---|---|---|
| 进程创建 | AMS → Zygote → fork | 一个 Linux 进程 + ART 实例 | `ActivityThread.main()` 开始执行 |
| 进程注册 | App → AMS（Binder） | `ProcessRecord` 与 `IApplicationThread` 绑定 | `AMS.attachApplicationLocked()` 返回 |
| Application 创建 | AMS → App（Binder） | `LoadedApk` / `ContextImpl` / `Application` | `Application.onCreate()` 返回 |
| 组件启动 | ATMS → App（Binder） | `Activity` / `Service` / `Provider` / `Broadcast` | `onResume()` / `onStartCommand()` 等 |

**只有 `attachApplication` 成功，进程才对 AMS "可用"**；在此之前 AMS 里该 `ProcessRecord` 的 `thread == null`，任何组件调度都会被挂起（这也是冷启动中"进程起来了但页面迟迟不出现"的常见排查点）。

---

## 八、Application 与 Activity 的启动

### 8.1 ActivityThread.main

```java
public static void main(String[] args) {
    Looper.prepareMainLooper();                  // 主线程 Looper（App 天生支持消息循环）
    ActivityThread thread = new ActivityThread();
    thread.attach(false, startSeq);              // false = 非系统进程
    if (sMainThreadHandler == null) sMainThreadHandler = thread.getHandler();
    Looper.loop();                               // 死循环；主线程不退出
    throw new RuntimeException("Main thread loop unexpectedly exited");
}
```

```java
private void attach(boolean system, long startSeq) {
    final IActivityManager mgr = ActivityManager.getService();
    mgr.attachApplication(mAppThread, startSeq);   // 把 Binder 句柄交给 AMS
    ViewRootImpl.addConfigCallback(configChangedCallback);
}

private class ApplicationThread extends IApplicationThread.Stub { ... }   // Binder Server 端
```

此时进程里通常至少 3 个线程：`main`、`Binder:xxx_1`、`Binder:xxx_2`（binder 线程池由 `ProcessState.startThreadPool()` + `IPCThreadState` 按需扩容，上限默认 15）。

### 8.2 bindApplication → handleBindApplication

```
AMS.attachApplicationLocked(thread, pid, uid, startSeq)
  -> thread.bindApplication(processName, appInfo, providers, ...)
       [Binder，跑在 App 的 binder 线程里]
     -> sendMessage(H.BIND_APPLICATION, data)      // 切到主线程
        -> ActivityThread.handleBindApplication(data)
           - 创建 LoadedApk（APK 在内存中的描述：ClassLoader、Resources、so 路径）
           - 创建 Instrumentation（data.instrumentationName，默认 android.app.Instrumentation）
           - app = data.info.makeApplication(...)
           - installContentProviders(app, data.providers)
           - mInstrumentation.callApplicationOnCreate(app)
```

```java
// LoadedApk.makeApplication
public Application makeApplication(boolean forceDefaultAppClass, Instrumentation instrumentation) {
    if (mApplication != null) return mApplication;     // 一个进程只有一个 Application 实例
    String appClass = mApplicationInfo.className;       // 默认 android.app.Application
    ContextImpl appContext = ContextImpl.createAppContext(mActivityThread, this);
    app = mActivityThread.mInstrumentation.newApplication(cl, appClass, appContext);
    ...
    instrumentation.callApplicationOnCreate(app);       // -> app.onCreate()
    return app;
}
```

```java
// Instrumentation.newApplication
public Application newApplication(ClassLoader cl, String className, Context context) {
    Application app = getFactory(context.getPackageName()).instantiateApplication(cl, className);
    app.attach(context);      // -> attachBaseContext(context)；mLoadedApk 赋值
    return app;
}
```

调用顺序（**面试必背**）：

```
Application:<init>()  ->  attachBaseContext(Context)  ->  ContentProvider:<init>/onCreate()
                      ->  Application:onCreate()
```

### 8.3 ContentProvider 的时机陷阱

`installContentProviders()` 在 `Application.onCreate()` **之前** 执行。因此：

- 很多 SDK 用"空 ContentProvider"实现自动初始化（如 `androidx.startup` 的 `InitializationProvider`、LeakCanary、Firebase），就是利用这个时序；
- `ContentProvider.onCreate()` 里不能依赖 `Application.onCreate()` 里初始化的东西；
- `androidx.startup` 正是靠 `ContentProvider` + `manifest` 合并实现"零侵入初始化"，代价就是**延长了冷启动**（每个 provider 的 `onCreate` 都在主线程串行执行）。

### 8.4 Activity 启动：ClientTransaction 机制（Android 9+）

Android 8 及以前是 `scheduleLaunchActivity()` 一堆 `sendMessage`；Android 9（P）开始统一为 **ClientTransaction + ActivityLifecycleItem**，把"回调序列 + 最终目标状态"打包成一次 Binder 调用。

```java
// ActivityStackSupervisor.realStartActivityLocked
final ClientTransaction clientTransaction = ClientTransaction.obtain(proc.getThread(), r.appToken);
clientTransaction.addCallback(LaunchActivityItem.obtain(new Intent(r.intent),
        System.identityHashCode(r), r.info, mergedConfiguration.getGlobalConfiguration(),
        mergedConfiguration.getOverrideConfiguration(), r.compat, r.launchedFromPackage,
        task.voiceInteractor, proc.getReportedProcState(), r.icicle, r.persistentState,
        results, newIntents, dc.isNextTransitionForward(),
        proc.createProfilerInfoIfNeeded(), r.assistToken));
final ActivityLifecycleItem lifecycleItem;
if (andResume) lifecycleItem = ResumeActivityItem.obtain(dc.isNextTransitionForward());
else           lifecycleItem = PauseActivityItem.obtain();
clientTransaction.setLifecycleStateRequest(lifecycleItem);
mService.getLifecycleManager().scheduleTransaction(clientTransaction);
```

App 侧执行链：

```
ApplicationThread.scheduleTransaction(transaction)   [binder 线程]
  -> ClientTransactionHandler.scheduleTransaction()
     -> transaction.preExecute(this)
     -> sendMessage(H.EXECUTE_TRANSACTION, transaction)     [切主线程]
        -> TransactionExecutor.execute(transaction)
           -> executeCallbacks(transaction)        // LaunchActivityItem -> handleLaunchActivity
           -> executeLifecycleState(transaction)   // ResumeActivityItem -> handleResumeActivity
```

```java
// LaunchActivityItem.execute
public void execute(ClientTransactionHandler client, IBinder token, PendingTransactionActions pendingActions) {
    ActivityClientRecord r = new ActivityClientRecord(token, mIntent, mIdent, mInfo, ...);
    client.handleLaunchActivity(r, pendingActions, null);
}
```

生命周期 Item 的实现都是**享元模式 + 对象池**：

```java
public static PauseActivityItem obtain(boolean finished, boolean userLeaving,
                                       int configChanges, boolean dontReport) {
    PauseActivityItem instance = ObjectPool.obtain(PauseActivityItem.class);
    if (instance == null) instance = new PauseActivityItem();
    ...
    return instance;
}
```

### 8.5 performLaunchActivity

```java
private Activity performLaunchActivity(ActivityClientRecord r, Intent customIntent) {
    ActivityInfo aInfo = r.activityInfo;
    ContextImpl appContext = createBaseContextForActivity(r);     // ContextImpl（带 theme）
    Activity activity = mInstrumentation.newActivity(cl, component.getClassName(), r.intent);
    Application app = r.packageInfo.makeApplication(false, mInstrumentation);
    activity.attach(appContext, this, getInstrumentation(), r.token,
            r.ident, app, r.intent, r.activityInfo, title, r.parent,
            r.embeddedID, r.lastNonConfigurationInstances, config,
            r.referrer, r.voiceInteractor, window, r.configCallback, r.assistToken);
    activity.setTheme(theme);
    mInstrumentation.callActivityOnCreate(activity, r.state);      // -> performCreate -> onCreate
    r.activity.performStart();                                     // -> onStart
    ...
    return activity;
}
```

Activity 的完整回调顺序：

```
<init> -> attach(...) [attachBaseContext] -> onCreate -> onStart -> onResume
```

`handleResumeActivity()` 里才真正 `windowManager.addView(decorView, wmParams)`，创建 `ViewRootImpl`、请求 `Surface`、`requestLayout()` → 首帧绘制 → `reportFullyDrawn()`。

### 8.6 冷启动的完整时序（文本时序图）

```
 t0  用户点击图标（Launcher 进程）
 t0  Launcher.onPause()  <- PauseActivityItem
 t1  AMS 收到 startActivity，PMS resolveIntent，new ActivityRecord
 t2  发现进程不存在 -> AMS.startProcessLocked
 t3  socket -> Zygote -> fork（约 5~30ms）
 t4  ActivityThread.main()：Looper.prepareMainLooper + attach
 t5  AMS.attachApplicationLocked -> bindApplication
 t6  handleBindApplication：
       - 建 LoadedApk / ClassLoader / Resources
       - new Instrumentation
       - installContentProviders   <== 第三方 SDK 的初始化重灾区
       - Application.attachBaseContext
       - Application.onCreate      <== 业务初始化重灾区
 t7  realStartActivityLocked -> ClientTransaction(LaunchActivityItem + ResumeActivityItem)
 t8  performLaunchActivity：new Activity -> attach -> onCreate(setContentView/inflate)
 t9  handleResumeActivity：onStart -> onResume -> addView -> ViewRootImpl -> 首帧
 t10 WMS/SurfaceFlinger 合成，StartingWindow 移除，用户看到真实内容
 t11 Activity.reportFullyDrawn()（若业务主动调用）
```

---

## 九、App 启动的分类、耗时与启动窗口

### 9.1 冷启动 / 温启动 / 热启动

| 类型 | 定义 | 系统侧做了什么 | 典型耗时 |
|---|---|---|---|
| 冷启动（Cold） | 进程完全不存在，需要 Zygote fork | fork → Application 创建 → Activity 创建 → 首帧 | 最长，几百 ms ~ 数秒 |
| 温启动（Warm） | 进程还在，但 Activity 被销毁（如 back 键退出后进程被保留为 cached） | 只重建 Activity（可能复用 savedInstanceState） | 中等 |
| 热启动（Hot） | 进程在且 Activity 在栈顶（如 HOME 键回桌面再回来） | 只走 `onRestart → onStart → onResume` | 最短 |

Android Vitals 的判定阈值（Google Play 的"启动过慢"指标）：

| 指标 | 阈值 |
|---|---|
| 冷启动慢 | ≥ 5s |
| 温启动慢 | ≥ 2s |
| 热启动慢 | ≥ 1.5s |

### 9.2 冷启动耗时构成

| 阶段 | 是否可控 | 常见瓶颈 |
|---|---|---|
| Zygote fork + 进程初始化 | 基本不可控 | fork 本身、SELinux、mount |
| `Application` 构造 + `attachBaseContext` | 可控 | MultiDex.install（4.x 时代）、Tinker 补丁加载、各种 SDK |
| `ContentProvider.onCreate` | 可控 | `androidx.startup` 串行初始化、Firebase、LeakCanary |
| `Application.onCreate` | 可控 | 大量三方 SDK、跨进程调用、IO、反射 |
| `Activity` 创建 + `setContentView` | 可控 | 布局层级深、inflate 慢、`ViewStub` 未用、自定义 View 构造重 |
| 首帧绘制 | 可控 | 主线程被阻塞、`onDraw` 重、图片解码、GC |
| 首屏数据 | 可控 | 串行网络请求、数据库全表扫描 |

优化原则（按 ROI 排序）：
1. 三方 SDK **延迟/异步**初始化（`App Startup` 显式声明依赖、`lazy init`、IdleHandler）；
2. `Application.onCreate` 里不要做跨进程 Binder 调用（可能阻塞数十 ms 甚至 ANR）；
3. 布局扁平化 + `ViewStub` + `async inflate`（`AsyncLayoutInflater`）；
4. 首页数据预取 / 缓存复用 / 骨架屏；
5. 别用透明主题假装"启动快"（会让点击后有一段时间无任何反馈，主观更慢）。

### 9.3 StartingWindow 与 SplashScreen

**Android 11 及以前**：`ActivityRecord.showStartingWindow()` 会向 WMS 添加一个 `TYPE_APPLICATION_STARTING` 的窗口，主题/背景取自目标 Activity 的 `android:windowBackground`（或 `windowDisablePreview`）。作用只有一个：**在 App 真实内容就绪前，先把"有反应"的感觉给用户**，避免白屏/黑屏。

常见"黑屏/白屏"根因：目标 Activity 主题没设 `windowBackground`，或设成了透明（`windowIsTranslucent=true` 会让系统不画 StartingWindow）。

**Android 12（API 31）+**：系统内置统一的 SplashScreen：

| 属性 / API | 作用 |
|---|---|
| `android:windowSplashScreenBackground` | 启动画面背景色 |
| `android:windowSplashScreenAnimatedIcon` | 中间图标（支持 animated-vector / 逐帧动画，时长上限约 1000ms） |
| `android:windowSplashScreenAnimationDuration` | 图标动画时长 |
| `android:windowSplashScreenIconBackgroundColor` | 图标底色（保证对比度） |
| `android:windowSplashScreenBrandingImage` | 底部品牌图（Google 建议不要放） |
| `postSplashScreenTheme` | SplashScreen 结束后切到哪个主题（常见于把启动主题与主页主题分开） |
| `Activity.getSplashScreen()` | 代码入口 |
| `SplashScreen.setOnExitAnimationListener()` | 自定义退出动画（如 logo 飞出） |
| `SplashScreen.setKeepOnScreenCondition()` | 保持 Splash 直到条件满足（如首页数据就绪） |
| `SplashScreenView.remove()` | 退出动画结束必须调用，否则 Splash 一直挂着 |
| `androidx.core.splashscreen.SplashScreen` | 兼容库，向下兼容到 API 23 |
| `splashScreenStyle` / `android:windowSplashScreenBehavior`(API 33) | 控制是否始终显示图标（`icon_preferred` / `always` / `never`） |

注意：**Android 12 上即使你不配任何属性，系统也会为所有 App 显示一个由 app icon + windowBackground 组成的 SplashScreen**，并且 `postSplashScreenTheme` 不配的话会出现"启动主题闪一下再变主页主题"的问题。

### 9.4 量化与排查

| 手段 | 命令 / 用法 | 能看到什么 |
|---|---|---|
| `am start -W` | `adb shell am start -S -W com.x/.MainActivity` | `ThisTime` / `TotalTime` / `WaitTime` |
| `am start -W` 三个时间 | - | `ThisTime`：最后一个 Activity 启动耗时；`TotalTime`：本次启动所有 Activity 的总耗时（含新进程 + Application）；`WaitTime`：AMS 端 `startActivityAndWait` 的总耗时（含前一个 Activity 的 pause，一般最大） |
| `reportFullyDrawn()` | `Activity.reportFullyDrawn()` | 让 `TotalTime` 统计到"首屏数据就绪"而非只看首帧；`adb shell am start -W` 会打印 `TotalTime` 直到 fully drawn |
| 系统日志 | `adb logcat -s ActivityManager:I \| grep "Displayed"` | `Displayed com.x/.MainActivity: +1s234ms` |
| atrace / systrace | `adb shell atrace -b 32768 -a com.x gfx view wm am sched freq idle binder_driver` | 主线程被谁阻塞、Binder 调用耗时、GC、锁等待、CPU 频率 |
| Perfetto | `perfetto` / Android Studio Profiler | 现代版 systrace，支持更长的 trace |
| `dumpsys activity` | `adb shell dumpsys activity processes` / `top` | 进程 adj / procState / LRU |
| `dumpsys gfxinfo` | `adb shell dumpsys gfxinfo com.x framestats` | 帧耗时分布 |
| 自家埋点 | `Application` 构造开始 → `attachBaseContext` 结束 → `onCreate` 结束 → 首帧 `ViewTreeObserver.OnPreDrawListener` → `reportFullyDrawn` | 分段耗时，能定位到具体 SDK |

典型排查套路：

```
1) am start -W 拿到 TotalTime，确定是不是真的慢
2) logcat 里 "Displayed xxx: +Ns" 与 TotalTime 对不上 -> 说明大部分时间花在 fork / Application
3) atrace 看主线程：
   - "bindApplication" 段很长 -> Application / ContentProvider 初始化问题
   - "inflate" 段很长 -> 布局问题
   - 大量 "binder transaction" -> 主线程同步 IPC（尤其是 getPackageInfo、getSystemService 早期）
   - "GC" 频繁 -> 启动期分配过多（Bitmap、字符串拼接、JSON 解析）
4) 用 IdleHandler / 延迟初始化把非首屏必需的东西挪走
```

---

## 十、进程优先级、LMKD 与保活

### 10.1 进程优先级 ADJ 数值表

`ProcessList` 中的常量（Android 10~12），数值越小越不容易被杀：

| 常量 | 值 | 含义 | 典型场景 |
|---|---|---|---|
| `NATIVE_ADJ` | -1000 | native 进程（不被系统管理） | 由 init 启动的 native 守护进程、部分 vendor 进程 |
| `SYSTEM_ADJ` | -900 | system_server | `system_server` 自己 |
| `PERSISTENT_PROC_ADJ` | -800 | 系统常驻进程 | `android:persistent="true"` 的系统应用（如 phone、telephony） |
| `PERSISTENT_SERVICE_ADJ` | -700 | 关联着 persistent 进程的服务进程 | 被系统进程 bind 的服务所在进程 |
| `FOREGROUND_APP_ADJ` | 0 | 前台进程 | 栈顶 Activity、正在跑前台服务、正在执行 `onReceive()` |
| `PERCEPTIBLE_RECENT_FOREGROUND_APP_ADJ` | 50 | 最近曾在前台的可感知进程 | [补充] 刚从前台退下、仍绑定前台服务 |
| `VISIBLE_APP_ADJ` | 100 | 可见进程 | `onPause` 但未 `onStop` 的 Activity、被前台 Activity bind 的 Service |
| `PERCEPTIBLE_APP_ADJ` | 200 | 可感知进程 | 播放音乐（非前台服务）、输入法、语音 |
| `PERCEPTIBLE_LOW_APP_ADJ` | 250 | 低可感知 | 后台但用户能感知到的次要组件 |
| `BACKUP_APP_ADJ` | 300 | 正在备份/还原 | `BackupAgent` |
| `HEAVY_WEIGHT_APP_ADJ` | 400 | 重量级应用 | 老版本 heavy-weight 模式 |
| `SERVICE_ADJ` | 500 | 服务进程 | 后台运行 `startService` 起来的 Service |
| `HOME_APP_ADJ` | 600 | Launcher | 桌面进程（刻意调高，避免切回来被杀） |
| `PREVIOUS_APP_ADJ` | 700 | 上一个应用 | 上一个前台 App，切回来概率高 |
| `SERVICE_B_ADJ` | 800 | B 列表中的服务 | 服务运行时间过长被降级 |
| `CACHED_APP_MIN_ADJ` | 900 | 缓存进程（最高优先） | 有 Activity 的缓存进程 |
| `CACHED_APP_LMK_FIRST_ADJ` | 950 | LMK 第一批杀的起点 | [补充] |
| `CACHED_APP_MAX_ADJ` | 999 | 缓存进程（最低优先） | 空进程（只剩进程壳） |
| `UNKNOWN_ADJ` | 1001 | 未计算 | 写入 `/proc` 时被 clamp 到 1000 |

**`oom_score_adj` 与 ADJ 的关系**：Android 9+ 采用用户态 lmkd 后，`curAdj` 会被**直接**写入 `/proc/<pid>/oom_score_adj`（范围 -1000~1000），即 `oom_score_adj == adj`（UNKNOWN_ADJ 被 clamp）。可以用 `adb shell cat /proc/<pid>/oom_score_adj` 或 `adb shell ps -A -o PID,NAME,OOM_ADJ` 验证。

**历史口径：旧版 `oom_adj`（0~15，越小越难杀）对照**。Android 早期用内核 `oom_adj`（仅 0~15），与现代 `oom_score_adj` 是两套刻度，面试若被问"老版本 adj 值"按此答：

| 旧常量 | 值 | 场景 |
|---|---|---|
| `FOREGROUND_APP_ADJ` | 0 | 前台 Activity / 正在执行 Service 回调 / 正在执行 Receiver / instrumentation |
| `VISIBLE_APP_ADJ` | 1 | 可见但不可交互；前台服务 |
| `SECONDARY_SERVER_ADJ` | 2 | 后台 Service（30 min 内有活动） |
| `BACKUP_APP_ADJ` | 2 | 备份目标进程 |
| `HOME_APP_ADJ` | 4 | Home 进程（非前台时） |
| `HIDDEN_APP_MIN_ADJ` | 7 | 隐藏进程下界，`>7` 即认为可隐藏 |
| `CONTENT_PROVIDER_ADJ` | 14 | 只有 ContentProvider 的进程 |
| `EMPTY_APP_ADJ` | 15 | 空进程 |

旧版 `updateOomAdjLocked()` 两步：① `computeOomAdjLocked()` 估算 adj（约 10 个子判断，最后被 `app.maxAdj` 夹住）；② 前后台切换 → `scheduleAppGcLocked()` 让客户端主动 GC；adj 变了 → `Process.setOomAdj()`。当 `curAdj > HIDDEN_APP_MIN_ADJ(7)` 且隐藏数 `> MAX_HIDDEN_APPS(15)` 就 `Process.killProcess()`。**AMS 只负责"打分"，真正动手杀的是内核 LMK / 用户态 lmkd**——这条在新旧版本都成立。

### 10.2 procState 与调度组

| 维度 | 说明 |
|---|---|
| `curAdj` | 决定**杀谁**（LMKD 的输入） |
| `curProcState` | 决定**应用自己感知的后台状态**（`ActivityManager.RunningAppProcessInfo.importance`），`PROCESS_STATE_TOP = 2`、`PROCESS_STATE_FOREGROUND_SERVICE = 4`、`PROCESS_STATE_SERVICE = 10`、`PROCESS_STATE_HOME = 14`、`PROCESS_STATE_CACHED_EMPTY = 19` |
| `curSchedGroup` | 决定**CPU 调度**：`SCHED_GROUP_BACKGROUND(0)` < `SCHED_GROUP_RESTRICTED(1)` < `SCHED_GROUP_DEFAULT(2)` < `SCHED_GROUP_TOP_APP(3)`；后台组线程在 CPU 繁忙时只能拿到约 5%~10% 的 CPU（cgroup `cpuset`/`schedtune`） |

三者由 `OomAdjuster.updateOomAdjLocked()` 一起算，触发原因（`OOM_ADJ_REASON_*`）包括 `ACTIVITY`、`SERVICE`、`BIND_SERVICE`、`RECEIVER`、`PROVIDER`、`START_SERVICE`、`BACKUP`、`SHELL`、`UI_VISIBILITY` 等。

### 10.3 LMKD（Low Memory Killer）

```
Linux 原生 OOM Killer：内存耗尽才触发，参考 oom_score（基于运行时长、CPU 占用、oom_adj）
Android LMK（内核版，Android 9 以前）：内核模块 lowmemorykiller，按 minfree 水位分级杀
Android 用户态 lmkd（Android 9+ 默认）：
   - 守护进程 /system/bin/lmkd
   - 用 PSI（Pressure Stall Information）或 vmpressure 监听内存压力，而不是固定水位
   - 从 oom_score_adj 由高到低扫，杀到解除压力为止
   - 支持 kill 策略：kill one process / kill all processes above adj
   - 可配：ro.lmk.* 一系列 property
```

典型参数（`[补充]` 常见默认值，厂商会改）：

| 参数 | 典型值 | 含义 |
|---|---|---|
| `ro.lmk.psi_partial_stall_ms` | `200` | 部分 PSI 阻塞阈值（ms） |
| `ro.lmk.psi_complete_stall_ms` | `700` | 完全 PSI 阻塞阈值 |
| `ro.lmk.thrashing_limit` | `100` | 页缓存 thrashing 百分比阈值 |
| `ro.lmk.swap_util_max` | `100` | 最大 swap 使用率 |
| `ro.lmk.kill_heaviest_task` | `true` | 杀同 adj 里最重的任务 |
| `ro.lmk.low` / `ro.lmk.medium` / `ro.lmk.critical` | 内存水位（MB） | 分档降级 |
| `ro.lmk.kill_timeout_ms` | `100` | 杀进程后等待时间 |
| `ro.lmk.use_minfree_levels` | `true` | 是否用 minfree + adj 的分档表 |

传统 `minfree` 分档（内核 LMK 时代，页面数，4KB/页）：

| minfree（页） | 内存 | 对应 oom_score_adj |
|---|---|---|
| 18432 | 72 MB | 0 |
| 23040 | 90 MB | 100 |
| 27648 | 108 MB | 200 |
| 32256 | 126 MB | 300 |
| 36864 | 144 MB | 900 |
| 46080 | 180 MB | 906 |

**"关闭而不退出"——为什么后台挂着一堆 App 却不卡**：`Looper.loop()` 里 `queue.next()` 没有消息时，线程就在 native 的 `epoll_wait` 里真正 sleep（ddms 里显示 `wait`，`ps` 里状态 `S`）。Linux 调度下 sleep 线程不占 CPU 时间片，所以后台挂 100 个进程和只跑 1 个前台进程速度一样——**"任务杀手/一键清理能提速"是伪命题**，清掉的只是下次要重新 fork+加载的冷启动成本。

**`queue.next()` 被唤醒的三种来源**：① 定时器中断（Message 的 `when` 到点）；② 用户按键/触摸消息（WMS → `ViewRoot.W` Binder → Handler）；③ Binder 中断（Binder 线程回调 → Handler）。

**Android 没有磁盘虚拟内存**：它不把匿名页换出到 swap 分区（早期为了闪存寿命刻意如此，现代靠 ZRAM 压缩 swap 而非换出）。所以 Android 语境里的"内存低"≈**物理内存（含 ZRAM 压缩后）所剩无几**，这也是它必须靠 lmkd 主动杀进程、而不是像桌面 Linux 那样依赖换页的根因。

**释放内存的三个地点**：① AMS 内部（`trimApplications()` 按 adj 决定回收哪些后台进程）；② lmkd/内核（物理内存压力触发，按 adj 收割）；③ 应用进程自身（`onTrimMemory(int level)` / `ComponentCallbacks2` 按级别主动释放缓存、`onLowMemory()`）。

### 10.4 保活手段与系统反制

| 手段 | 原理 | 当前有效性 | 系统反制 |
|---|---|---|---|
| 前台服务（`startForegroundService` + `startForeground`） | 进程 adj = 0 | **仍然有效**（唯一合规路径），但必须显示常驻通知，用户可在设置里关 | Android 8 起后台启动 FGS 受限；Android 12 起后台启动 FGS 抛 `ForegroundServiceStartNotAllowedException`；Android 13 起通知抽屉可一键停止；Android 14 起必须声明 `foregroundServiceType` |
| `android:persistent="true"` | AMS 常驻，adj = -800 | 仅系统签名/系统目录 App 有效 | 普通三方 App 无效，属性被忽略 |
| 1 像素 Activity / 悬浮窗保活 | 申请/锁屏时起一个透明 Activity 提权 | 基本失效 | Android 7+ 后台弹出界面收紧；Android 10 起后台启动 Activity 被阻断；Android 12 更严 |
| 无声音乐播放 | 循环播放无声音频，伪装前台 | 基本失效 | 系统识别 + 功耗惩罚 + 厂商查杀 |
| 双进程守护（native fork 互相拉起） | 两个进程互相监听，一个死另一个 `startService` 拉起 | 基本失效 | Android 5+ AMS 会杀同进程组；Android 8 后台 `startService` 抛 `IllegalStateException`；LMKD 按 adj 整批回收；SELinux 限制 native fork |
| JobScheduler / WorkManager | 系统调度任务拉起进程 | 有效但**不保证实时** | Doze / App Standby 会延迟；`setExact` 也受电池优化影响 |
| Account Sync（SyncAdapter）拉活 | 利用系统同步周期唤醒 | 失效 | Android 8 起同步频率被限制，国内 ROM 基本不触发 |
| 静态广播拉活 | manifest 注册 `BOOT_COMPLETED` / `CONNECTIVITY_CHANGE` 等 | 大部分失效 | Android 8 起隐式广播不能静态注册（白名单除外）；Android 7 起 `CONNECTIVITY_ACTION` 静态失效 |
| 推送通道（FCM / 厂商推送） | 长连接共享 + 系统级拉起 | **最可靠** | 需要集成各厂商 SDK；这是"保活"的正确解法 |
| 提高 `oom_adj`（Xposed/root） | 直接改 adj | 仅限 rooted 环境，不可用于线上 | SELinux + vendor 校验 |

**结论（面试标准答案）**：Android 上没有真正的"永不死"保活。合规路径只有三条：**前台服务**（用户可见）、**系统调度**（JobScheduler / WorkManager / AlarmManager）、**推送通道**（FCM / 厂商通道）。其余"黑科技"在 Android 8/9/12 三代限制下已基本失效，且会显著增加功耗、被应用商店与厂商点名。

### 10.5 后台启动限制的版本演进

| 版本 | 限制 |
|---|---|
| Android 8.0 (26) | 后台 `startService()` 抛 `IllegalStateException`；引入 `startForegroundService()`（必须 5s 内 `startForeground()`，否则 `ANR`/`ForegroundServiceDidNotStartInTimeException`）；隐式广播禁止静态注册；后台位置更新频率限制 |
| Android 9 (28) | App Standby Buckets（活跃/工作集/常用/极少/从未）；前台服务需要 `FOREGROUND_SERVICE` 权限；后台限制（AAB） |
| Android 10 (29) | **后台启动 Activity 被系统阻断**（`shouldAbortBackgroundActivityStart()`）；后台位置需 `ACCESS_BACKGROUND_LOCATION`；`startActivity` 权限收紧 |
| Android 11 (30) | 后台位置一次性授权；包可见性限制；`SYSTEM_ALERT_WINDOW` 收紧 |
| Android 12 (31) | **通知 trampoline 限制**（从通知/A PendingIntent 里启动的"中转 Activity"再 startActivity 会被拦）；后台启动前台服务抛 `ForegroundServiceStartNotAllowedException`；统一 SplashScreen；`exported` 必须显式声明 |
| Android 13 (33) | `POST_NOTIFICATIONS` 运行时权限（FGS 通知可被拒）；前台服务任务管理器；剪贴板与广告 ID 限制 |
| Android 14 (34) | 后台启动 Activity 进一步收紧（`PendingIntent` 默认不允许后台启动 Activity，除非 `setPendingIntentBackgroundActivityStartMode`）；FGS 必须声明类型且类型需权限（`FOREGROUND_SERVICE_*`）；`context-registered` 广播必须指定 flag |

---

## 十一、Apk 打包与安装

### 11.1 打包流程

| 步骤 | 工具 | 输入 | 输出 |
|---|---|---|---|
| 1. 打包资源 | `aapt` / `aapt2` | `res/`、`AndroidManifest.xml`、`assets/` | `R.java`、`resources.arsc`、二进制 XML |
| 2. 处理 AIDL | `aidl` | `.aidl` | `.java` 接口 |
| 3. 编译 Java | `javac` | `.java`（含 R.java、AIDL 生成） | `.class` |
| 4. 转 dex | `d8` / `dx` | `.class` + 三方库 | `classes.dex`（可能多 dex） |
| 5. 打包 | `apkbuilder` / AGP | dex + 资源 + assets + `lib/` + `META-INF/` | 未签名 `.apk` |
| 6. 签名 | `apksigner` / `jarsigner` | 未签名 apk | `META-INF/*.SF`、`.RSA`、`MANIFEST.MF`（v2/v3 写入 APK Signing Block） |
| 7. 对齐 | `zipalign` | 签名后 apk | 最终 apk（资源按 4 字节对齐，支持 mmap 直接访问） |

APK 解压后的结构：

```
├─ AndroidManifest.xml     二进制 XML
├─ classes.dex (classes2.dex ...)
├─ resources.arsc          资源索引表
├─ res/                    编译后的二进制资源
├─ assets/                 原样保留的资产
├─ lib/armeabi-v7a/...     so 库
└─ META-INF/               签名
```

### 11.2 安装流程（PMS 视角）

```
方式一（旧，Android 9 以前常见）：
pm install -> Pm.runInstall()
  -> IPackageManager.installPackageAsUser(...)      [Binder 到 system_server]
     -> PMS 发 INIT_COPY
        -> 若未绑定 DefaultContainerService -> connectToService()
        -> MCS_BOUND
           -> InstallParams.startCopy()
              -> handleStartCopy()   // 通过 DefaultContainerService 算推荐安装路径
              -> copyApk()           // 复制 apk 到 /data/app/... 并抽取 native lib
              -> handleReturnCode()
                 -> processPendingInstall()
                    -> doPreInstall()
                    -> installPackageLI()
                       -> PackageParser.parsePackage()
                       -> replace ? replacePackageLI() : installNewPackageLI()
                       -> scanPackageLI()  // 四大组件信息入库
                       -> dexopt (dex2oat) // /data/dalvik-cache 或 /data/app/.../oat
                    -> doPostInstall()      // 清临时文件
                    -> POST_INSTALL 消息 -> 发 PACKAGE_ADDED 广播

方式二（现代，Android 8+ 推荐）：
PackageInstaller API
  -> PackageInstallerService.createSession()
  -> session.write(apk)
  -> session.commit()  -> PackageInstallerSession.commit()
     -> PMS.installStage()
        -> INIT_COPY ... 同上
```

PMS 启动时扫描的目录：

| 目录 | 内容 |
|---|---|
| `/system/framework` | framework-res.apk 等 |
| `/system/app`、`/system/priv-app` | 系统应用 |
| `/vendor/app`、`/product/app` | 厂商 / 产品应用 |
| `/data/app` | 用户安装的应用 |
| `/data/app-private`（历史） | 前向锁定应用 |

**PMS 构造函数的三段式**（`PackageManagerService.main()` → `new PackageManagerService()`）：

| 阶段 | 核心动作 |
|---|---|
| 前期准备 | 创建 `Settings`（准备读 `packages.xml`）、创建 `Installer`（连上 `installd` 的 socket）、`PackageParser` 资源准备、读 `/system/etc/permissions/*.xml` 的 feature 声明与权限映射、建 `SharedUserSetting`（`android.uid.system` 等共享 uid 的归属与签名校验） |
| 扫描 Package | `scanDirLI` 依次扫上表目录，每个 APK 走 `scanPackageLI` → `PackageParser.parsePackage()` 解析四大组件清单，内存里建成 `PackageParser.Package` |
| 扫尾 | `updatePermissionsLPw` 收敛/授予权限、把结果写回 `packages.xml` 与 `packages.list`、对升级做兼容处理 |

**安装验证（"未知来源风险提示"的机制基础）**：`installPackageWithVerification()` 会构造 `PackageVerificationState` + `requiredVerifierPackage`，把 APK 交给系统注册的验证器（如 Google Play 的 Verify Apps）**异步**确认；验证器超时或拒绝都会中止安装。`pm install -r -d --user`、`adb install` 走的都是 `Pm` → `IPackageManager` 这条 Binder，是调试与自动化测试常用的绕过/驱动方式。

#### PMS 的另一半工作：隐式 Intent 解析（`queryIntentActivities`）

PMS 不只是"装包/卸载"，它还是**全系统四大组件的注册表与搜索引擎**。AMS 在 `startActivity` 里 `resolveIntent` 问的就是 PMS。匹配靠 `IntentResolver`，内部按四要素建多级 HashMap 索引：

| 匹配维度 | `IntentFilter` 里登记的东西 | `Intent` 里要对上的 |
|---|---|---|
| action | `<action android:name="..."/>` | `Intent.setAction()` |
| category | `<category android:name="..."/>`（**Intent 里的 category 必须全被 filter 包含，反向不必**） | `addCategory()` |
| data（URI） | `<data android:scheme/host/path/mimeType/>` | `Intent` 的 data URI + type |
| priority | `<intent-filter android:priority="..."/>` | 决定返回 `ResolveInfo` 的排序 |

`IntentResolver.addFilter()` 时把一个 `IntentFilter` 按 action → category → data scheme/mime 拆开挂进多级 HashMap；`queryIntent()` 逐层命中后按 `priority` 降序返回 `List<ResolveInfo>`。分工一句话：**AMS 负责"什么时候、在哪个栈里启动"，PMS 负责"这个隐式 Intent 到底该拉起哪个组件"**。这也是"装一个 App 后突然多出一个能打开文件的 App"的原因——它在 Manifest 里多登记了一组 intent-filter，PMS 的索引里就多了一条。

### 11.3 安装产物

| 文件 / 目录 | 内容 |
|---|---|
| `/data/app/<pkg>-<随机串>/base.apk` | APK 本体（5.0+ 命名规则；覆盖安装会生成 `-1` / `-2` 后缀目录，成功后再改 `packages.xml` 的 codePath） |
| `/data/app/<pkg>/lib/<abi>/` | native so |
| `/data/app/<pkg>/oat/<abi>/base.odex` (或 `.vdex`/`.art`) | dex2oat 产物 |
| `/data/system/packages.xml` | 所有已安装包的权限、签名、codePath、userId、enabled 状态 |
| `/data/system/packages.list` | `包名 uid 是否debug dataDir seinfo 组列表`，Zygote/AMS 用它解析 uid |
| `/data/data/<pkg>` | 应用私有数据目录（`getFilesDir()` 等） |

关键点：
- **每个 App 一个 Linux uid**（Android 把 App 当 Linux 用户管理），uid 从 `10000` 起，定义在 `packages.xml` / `packages.list`；这解释了"为什么 App 天然隔离"；
- PMS 在**开机时**就完成全盘扫描，四大组件信息常驻内存（`mPackages` / `mActivities` / `mProviders` ...），`startActivity` 时的 `resolveIntent` 就是查这些表；
- 安装完的 dex 优化（dex2oat）是"安装慢、运行快"的根源；Android 7 引入 **Profile Guided Optimization**，Android 9 引入 **Profile in the Cloud**，把 AOT 从"全量"变成"按热点"，安装速度大幅改善。

### 11.4 packages.xml 结构与 installd

`/data/system/packages.xml` 是包管理的**持久化数据库**，主要标签：

| 标签 | 内容 |
|---|---|
| `last-platform-version` | 上次的系统版本，用于系统升级后重建权限 |
| `permissions` | 全系统权限列表；`item` 含 `name`/`package`/`protection`（普通/危险/签名/签名或系统 4 级） |
| `package` | `name`/`codePath`/`nativeLibraryPath`/`flags`(FLAG_SYSTEM 等)/`it`(安装时间)/`ut`(更新时间)/`userId`/`sharedUserId`/`installer`；子标签 `sigs`+`perms` |
| `sigs`/`cert` | 签名证书，`cert` 有 `index` 和 `key`（2390 个 16 进制值） |
| `shared-user` | 共享 uid 对应的签名和权限 |
| `disabled-components`/`preferred-activities` | 禁用组件 / 用户"总是用此应用打开"的偏好 |

> 安全：修改 `packages.xml` 里 `package` 下的 `cert` 值可伪造应用签名拿到系统能力——这就是该文件必须 root 才能改的原因。

**两个 mPackages 必须分清**：`Settings.mPackages`（`PackageSetting`，来自 packages.xml 的持久化记录）vs `PMS.mPackages`（`PackageParser.Package`，来自扫描 APK 目录的解析结果）。

**installd**：`/system/bin/installd` 是独立守护进程，通过 socket `/dev/socket/installd` 收命令：`dexopt`/`movedex`/`rmdex`/`remove`/`rename`/`fixuid`/`mkuserdata`/`free_cache`。**PMS 自己不碰高权限文件系统操作，全交给 installd**。`DefaultContainerService` 跑在独立进程 `com.android.defcontainer` 里，专门帮 PMS 做"大文件复制"（有外部存储权限，崩溃不拖垮 system_server）。

**uid 分配**：native 进程（shell/log/phone 等）从 **1000** 起，Java 应用从 **10000** 起；`sharedUserId` 可让多个 APK 共享同一 Linux uid（但**不一定**跑在同一进程）。`packages.list` 每行形如 `包名 uid debuggable dataDir seinfo`。

---

## 十二、版本差异汇总

| 版本 | 启动 / 进程相关变化 |
|---|---|
| 4.4 | ART 预览，5.0 正式取代 Dalvik；安装时 dex2oat |
| 5.0 | 出现 `init.zygote32_64.rc` / `init.zygote64_32.rc`（主/次 Zygote）；`installd` 强化 |
| 7.0 | `Zygote` 支持 `--enable-lazy-preload`；Profile Guided Optimization；`JobScheduler` 普及 |
| 8.0 | Treble：拆分 `/vendor`，新增 `hwservicemanager`；`servicemanager` 与 `vndservicemanager` 分离；后台 Service 限制；`ZygoteServer` 引入 |
| 9.0 | `ActivityTaskManager` 相关类雏形；用户态 lmkd 默认开启；WebView provider 在 Zygote 预加载；App Standby Buckets |
| 10 | **`ActivityTaskManagerService`（ATMS）从 AMS 拆分**；**USAP 池**；后台启动 Activity 限制；分区存储 |
| 11 | `ApplicationExitInfo`（可查进程被杀原因 `getReason()`）；`ActivityTaskManager` API 稳定 |
| 12 | 统一 SplashScreen；通知 trampoline 限制；后台启动 FGS 受限；`PendingIntent` mutability 必须声明 |
| 13 | `POST_NOTIFICATIONS` 权限；FGS 任务管理器；`ApplicationExitInfo` 更完善 |
| 14 | 后台启动 Activity 进一步收紧；FGS 类型强制声明；`cachedAppsFreezer`（缓存进程冻结，Android 11 引入 12 增强） |

---

## 十三、常见坑与排查清单

| 现象 | 根因 | 排查 |
|---|---|---|
| 冷启动慢 | `ContentProvider`/`Application` 里塞了太多 SDK | atrace 看 `bindApplication` 段；用 `androidx.startup` 精简依赖 |
| 点击图标后白屏/黑屏一段时间 | 主题没设 `windowBackground` 或设了透明 | 给启动 Activity 一个带背景的主题；Android 12+ 配 SplashScreen |
| Android 12 上启动主题闪一下 | 没配 `postSplashScreenTheme` | 在 SplashScreen 主题里声明 `postSplashScreenTheme` 指向主页主题 |
| 后台起不来页面（Android 10+） | 后台启动 Activity 限制 | 用通知 + `PendingIntent`；或用 `ActivityOptions.setPendingIntentBackgroundActivityStartMode`（14+） |
| `startForegroundService()` 后崩溃 | 5s 内未调用 `startForeground()`；或 Android 12 后台启动受限 | 检查时序与 `ForegroundServiceStartNotAllowedException` |
| 进程频繁被杀 | adj 太高 / 用户主动划掉 / 厂商查杀 | `dumpsys activity processes` 看 `curAdj`；查 `ApplicationExitInfo.getReason()`（`REASON_LOW_MEMORY` / `REASON_USER_REQUESTED` / `REASON_EXCESSIVE_RESOURCE_USAGE`） |
| `Application.onCreate` 里 `getSystemService` 卡住 | 跨进程 Binder 调用 + 服务未就绪 | 延迟获取；或用 `LocalServices` 同进程替代（仅限 system_server） |
| 多进程 App 重复初始化 | 每个进程都会跑一遍 `Application.onCreate` | 在 `onCreate` 里判断 `getProcessName()` 是否为主进程 |
| ContentProvider 初始化顺序错乱 | `installContentProviders` 早于 `Application.onCreate` | 用 `androidx.startup` 显式声明依赖，或改懒加载 |
| Apk 装不上 / INSTALL_FAILED_... | 签名冲突、空间不足、abi 不支持、版本号降级 | `adb logcat -s PackageManager`；`pm install -r -d`；看 `installPackageLI` 返回码 |
| 桌面图标不出现 | 未声明 `CATEGORY_LAUNCHER` 或 Launcher 没刷新 | 检查 manifest；发 `ACTION_PACKAGE_ADDED` 后 Launcher 需重新 query |

---

## 面试宝典

### Q1：描述 Android 系统从按电源键到看见桌面的完整启动过程

按电源键 → Boot ROM 加载 BootLoader → BootLoader 初始化硬件并加载 Linux Kernel → Kernel 完成驱动/内存/进程初始化后启动用户空间第一个进程 `init`（pid=1）→ init 解析 `/init.rc`，创建文件系统、启动属性服务、拉起 `servicemanager`（Binder 大管家）、`surfaceflinger`、`zygote` 等 native 服务 → Zygote 由 `app_process` 启动，建 ART 虚拟机、注册 JNI、preload 类与资源，然后 `fork()` 出 `system_server` 并进入 `runSelectLoop()` 监听 socket → `SystemServer.run()` 里 `createSystemContext()`、`startBootstrapServices()`（AMS/ATMS/PMS/Power/DMS）、`startCoreServices()`、`startOtherServices()`（WMS/IMS/Notification...），最后 `Looper.loop()` → `AMS.systemReady()` 阶段完成，回调 `goingCallback` 启动 SystemUI，接着 `startHomeOnAllDisplays()` 通过 `CATEGORY_HOME` 解析出 Launcher 并启动它 → Launcher 进程由 Zygote fork 出来，走 `ActivityThread.main()` → `Application` → `Activity` → 首帧 → 发 `ACTION_BOOT_COMPLETED`。

### Q2：为什么 system_server 要由 Zygote 启动，而不是由 init 直接启动？

因为 system_server 需要已经初始化好的 ART 虚拟机、注册好的 JNI、预加载完成的 framework 类与资源。init 是 native 进程，如果由 init 直接 `execve` 一个 Java 程序，就得重新创建虚拟机、重新加载几千个类和资源，慢得多。Zygote 已经把这些做完了，`fork()` + copy-on-write 可以直接继承。另外 SystemServer 与 App 共享大量 framework 代码，都需要同一套"预加载模板"，放在一个父进程里最经济。

### Q3：为什么不用 SystemServer 去孵化 App 进程？

三个理由：
1. **fork 对多线程不友好**：`fork()` 只复制调用线程。system_server 有几十个线程（main、`ActivityManager`、`android.ui`、`android.fg`、`android.io`、`android.display`、`binder:*`、`CpuTracker`、`Watchdog`），fork 瞬间若别的线程持有锁（典型如 `malloc` 的 heap lock），子进程里这把锁永远不会释放 → 死锁。
2. **内存不干净**：system_server 里有 AMS/WMS/PMS 的成百上千个对象、`ProcessRecord`、`ActivityRecord`，App 进程不需要也不应该继承这些状态。
3. **职责分离**：Zygote 只放"SystemServer 与 App 都要的东西"，其余各自加载。

### Q4：能具体说说 Zygote 里那个死锁是怎么发生的吗？

父进程线程 A 在 `malloc()` 时持有堆锁（`Heap::lock` / `malloc` arena lock），此时线程 B 调用 `fork()`。`fork()` 只把线程 B 复制到子进程，子进程的内存是父进程当时的快照 —— 其中锁对象处于"已持有"状态，但持有者线程 A 在子进程中根本不存在。子进程后续任何 `malloc()` 都会尝试获取这把锁，永远等不到释放，直接死锁。同理适用于 JVM 内部的各种 mutex、`Binder` 的锁、`Looper` 的锁。

Zygote 的应对：保持近乎单线程；fork 前 `ZygoteHooks.preFork()` 停掉 ART 的 Daemon 线程（HeapTaskDaemon/GC/JIT/ReferenceQueueDaemon/FinalizerDaemon），`postFork()` 再恢复；并且刻意不用 Binder（Binder 必须跑线程池）。

### Q5：Zygote 的 IPC 为什么用 socket 而不是 Binder？

1. **成本与语义**：用 Binder 要先 open 驱动、mmap、注册 binder 线程，还要把 zygote 注册到 ServiceManager，AMS 侧还要先查 SM 再发起调用，来回多次 IPC；而 Zygote 与 SystemServer/App 是父子关系，一次 socket connect 就够了，fork 请求本质就是"一串参数 + 一个 pid 返回值"。
2. **fork 安全性（更关键）**：如果 Zygote 启用了 Binder，`fork()` 会把 binder fd 和 mmap 的内存一起继承给子进程，父子进程在 binder 驱动层共用一套 `binder_proc` 数据结构，状态污染，必须关掉旧 fd 再重新初始化 —— 自找麻烦。
3. **死锁**：Binder 依赖线程池，而 fork 必须单线程。

### Q6：`fork()` 一次调用两次返回，Zygote 怎么区分父子？

`Zygote.forkAndSpecialize()` 返回 pid：`pid == 0` 表示当前是**子进程**；`pid > 0` 表示当前是 **Zygote（父进程）**，返回值是子进程 pid；`pid < 0` 表示 fork 失败（`ZygoteProcess` 会抛 `ZygoteStartFailedEx("fork() failed")`）。子进程分支里调用 `zygoteServer.setForkChild()`、`closeServerSocket()`，然后 `handleChildProc()`；父进程分支直接 `return null` 继续 `runSelectLoop()`。

### Q7：为什么 `findStaticMain()` 不直接反射调用 `main()`，而要返回一个 `MethodAndArgsCaller` 抛回 `ZygoteInit.main()` 再执行？

为了**清空调用栈**。fork 之后，子进程的调用栈上还残留着 Zygote 的全部栈帧（socket 监听循环、preload、fork 参数解析等），栈上还挂着 Zygote 的局部变量与对 Zygote 对象的引用。如果直接在栈底 invoke `SystemServer.main()`，SystemServer 会在 Zygote 的栈上继续生长，栈里混杂着无关数据，且这些残留引用会阻止 GC 回收。

`findStaticMain` 返回一个 `MethodAndArgsCaller`，由 `ZygoteInit` 以**抛异常**的方式（`Zygote.MethodAndArgsCaller extends RuntimeException`）一路 unwind 到 `ZygoteInit.main()` 的 `catch` 块，栈被彻底清空，然后在一个干净的栈顶 `caller.run()` 执行新进程的 `main()`。

### Q8：Zygote 的 preload 都预加载了什么？为什么不能无限加载？

`preloadClasses()`（读 `/system/etc/preloaded-classes`，数千个类）、`preloadResources()`（framework-res.apk 的系统资源与 drawable）、`preloadSharedLibraries()`（`libandroid.so`、`libcompiler_rt.so`、`libjnigraphics.so`）、`maybePreloadGraphicsDriver()`（GL/Vulkan 驱动）、`preloadTextResources()`（字体、断词）、`WebViewFactory.prepareWebViewInZygote()`、`warmUpJcaProviders()`。

不能无限加载的原因：preload 是**同步、串行、在开机关键路径上**的，每多加载一项就多拖慢开机时间；而且 preload 的类越多，Zygote 堆越大、脏页越多，fork 后 COW 的潜在成本越高。所以 preload 是"开机时间"与"App 启动时间"之间的权衡，ROM 厂商常在这里做裁剪。

### Q9：App 进程是什么时候、怎么拿到 Binder 能力的？是继承 Zygote 的吗？

**不是继承的。** Zygote 刻意不启用 Binder（见 Q5）。子进程 fork 出来后，在 `ZygoteInit.zygoteInit()` 里调用 `nativeZygoteInit()`，JNI 到 `AppRuntime::onZygoteInit()`：

```cpp
virtual void onZygoteInit() {
    sp<ProcessState> proc = ProcessState::self();   // open(/dev/binder) + mmap
    proc->startThreadPool();                        // 起主线程进入 binder loop + spawnPoolThread
}
```

即：**打开 binder 驱动 → mmap 映射缓冲区 → 注册 binder 线程 → 进入 binder loop**。这一步之后进程才具备 Binder 通信能力，才有了 `Binder:xxx_1`、`Binder:xxx_2` 线程。

### Q10：描述一次 App 进程从"AMS 决定要创建"到"Activity onResume"的完整链路

1. `ActivityStackSupervisor.startSpecificActivityLocked()` 发现 `wpc == null || !wpc.hasThread()` → 发消息让 AMS `startProcess`；
2. `AMS.startProcessLocked` → `ProcessList.startProcessLocked`，`entryPoint = "android.app.ActivityThread"`；
3. `Process.start()` → `ZygoteProcess.start()` → `startViaZygote()` 组装 `--setuid/--setgid/--seinfo/--nice-name/...` + 入口类；
4. `openZygoteSocketIfNeeded(abi)` 选 primary/secondary Zygote，`ZygoteState.connect()` 建 `LocalSocket`；
5. `zygoteSendArgsAndGetResult()` 写参数 → `readInt()` 读回 pid；
6. Zygote 侧 `runSelectLoop` poll 到事件 → `ZygoteConnection.processOneCommand()` → `Zygote.forkAndSpecialize()` → 子进程 `handleChildProc()` → `RuntimeInit.findStaticMain()` → `MethodAndArgsCaller`；
7. 回到 `ZygoteInit.main()` 执行 `caller.run()` → `ActivityThread.main()`：`Looper.prepareMainLooper()` + `attach(false)`；
8. `attach()` 通过 Binder 调 `AMS.attachApplication(mAppThread)` → `attachApplicationLocked()` → `thread.bindApplication(...)`；
9. App 侧 `sendMessage(H.BIND_APPLICATION)` → `handleBindApplication()`：建 `LoadedApk`/`Instrumentation` → `makeApplication()` → `installContentProviders()` → `Application.onCreate()`；
10. `AMS` 继续 `realStartActivityLocked()` → `ClientTransaction`（`LaunchActivityItem` + `ResumeActivityItem`）→ `scheduleTransaction`；
11. App 侧 `H.EXECUTE_TRANSACTION` → `TransactionExecutor.execute()` → `handleLaunchActivity` → `performLaunchActivity`（new Activity → attach → onCreate → onStart）→ `handleResumeActivity`（onResume → `addView` → `ViewRootImpl` → 首帧）。

### Q11：AMS 是如何知道一个新进程已经可用了的？

靠新进程**主动回调**。fork 完成后，新进程执行 `ActivityThread.main()` → `attach(false, startSeq)` → `ActivityManager.getService().attachApplication(mAppThread, startSeq)`。AMS 在 `attachApplicationLocked()` 里把 `IApplicationThread` 存进 `ProcessRecord.thread`，此时 `ProcessRecord` 才真正"可用"。在此之前 `wpc.hasThread()` 为 false，任何组件调度都会被挂起（冷启动卡住但进程已存在，多半卡在 9/10 之间）。

### Q12：`Application` 与 `Activity` 的创建顺序、Context 关系

顺序：`new Application()` → `attachBaseContext(Context)` → `ContentProvider.<init>/onCreate()` → `Application.onCreate()` → `new Activity()` → `Activity.attach()`（内部 `attachBaseContext` + 建 `PhoneWindow`）→ `Activity.onCreate()` → `onStart()` → `onResume()`。

Context 关系：
- `Application extends ContextWrapper`，`mBase` 指向一个 `ContextImpl`；
- `Activity extends ContextThemeWrapper extends ContextWrapper`，有自己的 `ContextImpl`；
- 一个进程的 `Context` 数量 ≈ `1(Application) + N(Activity) + M(Service)`，每个组件一个 `ContextImpl`；
- `getApplication()` 与 `getApplicationContext()` 都返回 `Application` 实例，但前者只在 `Activity`/`Service` 里有，后者是 `Context` 的方法；二者在绝大多数场景等价（在 `Activity` 里 `getApplication()` 返回的是 `Activity.attach()` 时传入的那个 `Application`）。

### Q13：`Instrumentation` 是干什么的？和 `ActivityThread` 什么关系？

`Instrumentation` 是"AMS 指令 → 具体组件生命周期"的**执行器**。AMS 不直接调 `Activity.onCreate()`，而是通过 `ApplicationThread` 把事务发到 App，App 侧由 `TransactionExecutor` 分发给 `LaunchActivityItem` 等，最终落到 `ActivityThread` 的方法，再由 `mInstrumentation` 去真正 `newActivity()`、`callActivityOnCreate()`、`callApplicationOnCreate()`。

关系：**一个进程只有一个 `Instrumentation` 实例**，在 `handleBindApplication()` 里创建（默认 `android.app.Instrumentation`，也可由 `android:instrumentation` 指定）；`ActivityThread` 持有它，`Activity` 也持有同一个引用。它同时也是测试框架（如 `AndroidJUnitRunner`、Espresso）的挂钩点。

### Q14：进程优先级是怎么算的？说几个关键 ADJ 值

由 `OomAdjuster.updateOomAdjLocked()` 计算，输出三个值：`curAdj`（给 LMKD 用）、`curProcState`（给应用感知用）、`curSchedGroup`（给 CPU 调度用）。

关键值（越小越不容易被杀）：`FOREGROUND_APP_ADJ = 0`、`VISIBLE_APP_ADJ = 100`、`PERCEPTIBLE_APP_ADJ = 200`、`SERVICE_ADJ = 500`、`HOME_APP_ADJ = 600`、`PREVIOUS_APP_ADJ = 700`、`CACHED_APP_MIN_ADJ = 900`、`CACHED_APP_MAX_ADJ = 999`、`PERSISTENT_PROC_ADJ = -800`、`SYSTEM_ADJ = -900`、`NATIVE_ADJ = -1000`。

Android 9+ 用户态 lmkd 时代，`curAdj` 直接写入 `/proc/<pid>/oom_score_adj`（clamp 到 ±1000）。

### Q15：LMKD 与 Linux 原生 OOM Killer 有什么区别？

| 维度 | Linux OOM Killer | Android LMK / lmkd |
|---|---|---|
| 触发时机 | 内存真正耗尽（分配失败）才触发 | 按内存压力**提前**分级杀，避免走到 OOM |
| 参考依据 | `oom_score`（运行时长、CPU 占用、`oom_adj`） | `oom_score_adj`（由 AMS 按组件状态算出的 adj） |
| 粒度 | 一次杀一个 | 按 adj 分级、可批量杀 |
| 位置（现代 Android） | 内核 | Android 9+ 默认**用户态守护进程** `/system/bin/lmkd`，用 PSI/vmpressure 监听压力 |

### Q16：进程保活有哪些手段？现在还有效吗？

见 10.4 表。结论口径：
- **合规有效**：前台服务（用户可见通知）、JobScheduler/WorkManager（不保证实时）、AlarmManager（受限）、厂商/FCM 推送通道。
- **已失效**：1 像素 Activity、无声音乐、双进程守护、Account Sync、静态广播拉活（隐式广播 Android 8 起禁止静态注册）。
- **仅系统可用**：`android:persistent="true"`（需系统签名 + 系统目录）。
- 正确做法是：**用推送通道 + 合规前台服务 + 做好进程被杀后的状态恢复**，而不是对抗系统。

### Q17：后台启动限制在各版本的具体表现

见 10.5。高频的三条：
- **Android 8.0**：后台 `startService()` 抛 `IllegalStateException`；`startForegroundService()` 必须 5s 内 `startForeground()`；隐式广播不能静态注册。
- **Android 10**：后台启动 Activity 被系统直接拦（`ActivityStarter.shouldAbortBackgroundActivityStart()` 会让 `abort = true`，返回 `START_ABORTED`）。
- **Android 12**：通知 trampoline 限制（PendingIntent → 中转 Activity → 再 startActivity 被拦）；后台启动前台服务抛 `ForegroundServiceStartNotAllowedException`。

### Q18：冷启动 / 温启动 / 热启动的区别？怎么量化？

- **冷启动**：进程不存在，需 fork + Application + Activity。
- **温启动**：进程在（cached），只需重建 Activity。
- **热启动**：进程与 Activity 都在，只走 `onRestart → onStart → onResume`。

量化：
- `adb shell am start -S -W com.x/.MainActivity` 输出 `ThisTime`（最后一个 Activity）/ `TotalTime`（含进程与 Application）/ `WaitTime`（AMS 视角总耗时，含前一个 Activity 的 pause，通常最大）。
- `adb logcat` 里 `ActivityManager: Displayed com.x/.MainActivity: +1s234ms`。
- 业务侧在首屏数据就绪后调 `Activity.reportFullyDrawn()`，让统计包含"数据可见"而非仅"首帧"。
- Android Vitals 阈值：冷启动 ≥ 5s、温启动 ≥ 2s、热启动 ≥ 1.5s 记为"启动过慢"。

### Q19：StartingWindow 是什么？Android 12 的 SplashScreen 有什么变化？

StartingWindow（`TYPE_APPLICATION_STARTING`）是目标 Activity 内容就绪前，由 WMS 先画出来的一个占位窗口，背景取自 Activity 主题的 `android:windowBackground`，目的是消除白屏/黑屏的"无响应感"。

Android 12 起系统内置统一 SplashScreen：**即使你不配任何属性也会显示**（app icon + windowBackground）。可控项：`windowSplashScreenBackground`、`windowSplashScreenAnimatedIcon`、`windowSplashScreenAnimationDuration`、`windowSplashScreenIconBackgroundColor`、`postSplashScreenTheme`；代码侧 `Activity.getSplashScreen()` 提供 `setOnExitAnimationListener()`、`setKeepOnScreenCondition()`。注意退出动画结束后必须调 `SplashScreenView.remove()`，否则 Splash 会一直挂在那里。向下兼容用 `androidx.core.splashscreen`。

### Q20：USAP 是什么？解决了什么问题？

USAP（Unspecialized App Process）是 Android 10 引入的机制：Zygote 空闲时预先 `fork()` 一批"未专业化"的进程放进池子（init.rc 里 `socket usap_pool_primary`），App 启动时 AMS 通过 USAP socket 把参数发给池中的一个进程，由它**自己完成专业化**（`setuid`/SELinux/mount/改名），Zygote 不再被阻塞。

解决的问题：
1. fork 开销从"启动关键路径"提前摊销到空闲期；
2. Zygote 不必在 fork 期间独占（传统 fork 是串行阻塞的，一次 fork 期间无法服务其他请求）。

`Process.start(..., useUsapPool=true)` 控制是否使用；`startChildZygote`、特定 ABI 等场景仍走传统 fork。

### Q21：为什么 Zygote 之后还要 `execve` 吗？SystemServer 和 App 进程需要吗？

**不需要**。Zygote `fork()` 之后直接继承父进程的 ART 虚拟机、已加载的类与资源，不需要 `execve`（`execve` 会替换整个地址空间，那预加载就白做了）。只有 init 启动 Zygote 时是 `fork + execve("/system/bin/app_process")`。这也是 Zygote 方案成立的前提：fork 保留 VM，execve 会毁掉 VM。

### Q22：`system_server` 也是一个"App"吗？

是，一个特殊的 App。证据在 `setSystemProcess()` 里：PMS 查出包名为 `"android"`（即 `framework-res.apk`）的 `ApplicationInfo`，`mSystemThread.installSystemApplicationInfo(info, classLoader)` 把它装进 system_server 的 `LoadedApk`，然后为它创建 `ProcessRecord` 并 `setPersistent(true)`、`maxAdj = SYSTEM_ADJ(-900)`、`pid = MY_PID`，加入 `mPidsSelfLocked` 交给 AMS 统一管理。所以 `dumpsys` 能看到 system_server 有自己的 `ProcessRecord`。

### Q23：Apk 安装时系统都做了什么？装完的东西在哪？

`PackageInstaller`/`pm install` → PMS `installPackageAsUser`/`installStage` → `INIT_COPY` → 绑定 `DefaultContainerService`（算推荐安装路径）→ `MCS_BOUND` → `InstallParams.startCopy()` → `handleStartCopy()` + `copyApk()`（复制到 `/data/app/<pkg>-xxx/base.apk`，抽 native lib）→ `handleReturnCode()` → `processPendingInstall()` → `installPackageLI()`：`PackageParser` 解析 Manifest 与四大组件 → `scanPackageLI()` 入库 → dex2oat 生成 oat → `doPostInstall()` 清临时文件 → 发 `POST_INSTALL` → 广播 `ACTION_PACKAGE_ADDED`。

产物：`/data/app/<pkg>/base.apk`、`/data/app/<pkg>/lib/<abi>/`、`/data/app/<pkg>/oat/`、`/data/system/packages.xml`（权限/签名/codePath/userId）、`/data/system/packages.list`（包名→uid 映射）、`/data/data/<pkg>`。

### Q24：`packages.xml` 与 `packages.list` 分别是干什么的？

- `packages.xml`：PMS 的持久化数据库，记录每个包的权限授予状态、签名、codePath、userId、enabled/disabled 组件、install reason 等。开机时 PMS 先读它，再扫描目录做校验与修复。
- `packages.list`：`包名 uid debug标记 dataDir seinfo 补充组` 的清单，供 Zygote/AMS/installd 等 native 与 Java 侧快速查"包名 → uid"，也是 Zygote 在 `forkAndSpecialize` 时 `--setuid` 的来源之一。

### Q25：AMS 与 ATMS 是什么关系？为什么要拆？

Android 10 起，Activity / Task / Stack / Display 相关的调度从 AMS 拆到 `ActivityTaskManagerService`（ATMS）；AMS 保留 Service / Broadcast / ContentProvider / 进程管理 / OOM 调度。

拆分原因：
1. AMS 过于庞大（历史包袱），Activity 与窗口/任务栈逻辑耦合越来越重；
2. 锁粒度：AMS 一把大锁 `synchronized(this)` 导致 Activity 调度被 Service/Broadcast 阻塞，拆分后 ATMS 用 `mGlobalLock`，减少争用；
3. 为多窗口、多屏幕、折叠屏、跨设备窗口等新形态做准备。

客户端：`ActivityManager.getService()` 拿 AMS，`ActivityTaskManager.getService()` 拿 ATMS；`Context.ACTIVITY_SERVICE` 注册的是 ATMS 的 Lifecycle。

### Q26：如何排查"进程被杀了"的原因？

1. `adb shell dumpsys activity processes` 看目标进程的 `curAdj` / `curProcState` / `adjType`（`adjType` 会写明为什么是这个 adj）；
2. Android 11+ 用 `ActivityManager.getHistoricalProcessExitReasons()` / `ApplicationExitInfo.getReason()`，能区分 `REASON_LOW_MEMORY`、`REASON_USER_REQUESTED`（用户主动划掉）、`REASON_EXCESSIVE_RESOURCE_USAGE`、`REASON_ANR`、`REASON_CRASH`、`REASON_SIGNALED`、`REASON_OTHER` 等；
3. `adb shell cat /proc/<pid>/oom_score_adj` 实时看 adj；
4. `logcat -s ActivityManager` 里 `Low on memory` / `Killing 'xxx' (adj N)` 能定位 LMK 事件；
5. `dumpsys activity exit-info` 也可以拿到历史退出记录。

### Q27：多进程 App 里 `Application.onCreate()` 会执行几次？

**每个进程各执行一次**。因为每个进程都是独立的 `ActivityThread` + `LoadedApk` + `Application` 实例，`handleBindApplication()` 会各跑一遍。所以：
- 全局单例 / SDK 初始化会重复（浪费 CPU、内存、可能重复起线程）；
- 必须在 `onCreate()` 里判断当前进程名（`ActivityManager.getRunningAppProcesses()` 或 `android.os.Process` + `getPackageManager().queryContentProviders()`，最简单是读 `/proc/self/cmdline` 或用 `ActivityThread.currentProcessName()` 的反射/Hook，Android 9+ 有 `Application.getProcessName()`）；
- `ContentProvider` 同理会按 `android:process` 在对应进程初始化。

### Q28：`init` 进程做了哪些事来保证"关键进程死了系统还能恢复"？

1. `signal_handler_init()`：注册 `SIGCHLD` 处理函数，子进程退出时 init 收到通知；
2. rc 里的 `onrestart` 指令：声明"我死了要重启谁"，例如 `servicemanager` 死 → 重启 `zygote`/`audioserver`/`media`/`surfaceflinger`/`inputflinger`；`zygote` 死 → 重启 `audioserver`/`cameraserver`/`media`/`netd`/`wificond`；
3. `critical` 标记：关键服务若在短时间内反复重启（默认 4 分钟内 4 次），设备进入 recovery/重启；
4. 属性服务与 `class_start`/`class_restart`：可以按 class 批量启动/重启一组服务（`class main`、`class core`）。

### Q29：`ZygoteServer.runSelectLoop()` 为什么用 I/O 多路复用而不是一个线程一个连接？

因为 **fork 必须串行、单线程**。用 `Os.poll()` 在一个线程里同时监听 listening socket、所有已建立的 `ZygoteConnection`、以及 USAP pool 的 event fd，既避免了多线程 fork 的死锁风险，又避免了"每个连接一个线程"带来的资源开销与 fork 时线程数不可控的问题。收到 fork 请求时，`processOneCommand()` 返回非 null 就说明当前是子进程，直接 return 出去执行，父进程继续循环。

### Q30：为什么 Home（Launcher）进程的 ADJ 是 600 而不是 999？

因为用户随时可能按 HOME 键回到桌面，Launcher 被杀会导致回桌面时冷启动、明显卡顿。系统刻意把 `HOME_APP_ADJ = 600`（高于 `SERVICE_ADJ=500` 的下面一点，但远低于 cached 的 900+），让 Launcher 在内存紧张时能比其他缓存进程活得更久。`PREVIOUS_APP_ADJ = 700` 同理：上一个前台应用被切回来的概率很高，也给它一个相对靠前的位置。

---

## 面试追问补充：04-Android系统启动与进程

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：04-Android系统启动与进程 的核心抽象是什么，边界在哪里？**  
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
- 结合本章已有内容补充：原理、边界条件、工程实践与可验证性。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

