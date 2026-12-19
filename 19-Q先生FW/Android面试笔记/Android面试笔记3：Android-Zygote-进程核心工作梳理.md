原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NDQ3OTI1Mg==&mid=2247483700&idx=1&sn=43d886adeb008709b6769c329fa00e0d&chksm=f40bf1cfc37c78d99615110778ce2ae59b79f9f453e7361985deb2f6ea10c07766fc8f34c843

# Android面试笔记3：Android-Zygote-进程核心工作梳理

公众号：Q先生的奇思妙想 | 作者：Q先生 | 发布时间：2026-10-16 14:44

![封面图](Android面试笔记3：Android-Zygote-进程核心工作梳理_img_01.jpg)


Android Zygote 进程

基于 AOSP 源码（Android 12–14 主线）

# 一、核心定位

Zygote（孵化器）是 Android 中所有 Java 应用进程的父进程。它自身几乎不承担业务工作，其存在的唯一意义是：把昂贵且公共的初始化只做一次，之后所有应用进程通过 fork 从它复制而来。

一句话类比：Zygote 相当于一张“预烤好的半成品面饼”，应用进程只是拿走它再撒上不同的配料（包名、UID、权限、沙箱）。

整体链路

Linux kernel -> init (pid=1)

-> 解析 init.zygote64_32.rc，启动 /system/bin/app_process

-> app_process main() -> AppRuntime::start("ZygoteInit")

-> startVm() 创建 ART / startReg() 注册 JNI -> 反射调用 ZygoteInit.main()

-> preload()  ->  ZygoteServer 建 socket  ->  fork system_server

-> runSelectLoop() 常驻等待 fork 命令

# 二、工作概览

| 序号 | 工作项 | 要点 |
| --- | --- | --- |
| 1 | 启动并托管虚拟机 | 创建第一个 ART/Dalvik VM，注册 JNI，之后被所有进程继承 |
| 2 | 预加载公共内容 | preload() 加载数千个类、系统资源、共享库、图形/字体/WebView 初始化 |
| 3 | fork 出 system_server | 特化为 uid=1000 的系统服务进程，并监听其存活状态 |
| 4 | 监听 socket 并 fork | 通过 /dev/socket/zygote 接收 AMS 请求，fork 应用进程（非 Binder） |
| 5 | 子进程特化 | 降权、隔离 mount namespace、seccomp/SELinux、清理 fd，转入 ActivityThread.main() |
| 6 | 辅助能力维护 | 多 Zygote 实例、USAP 预 fork 进程池、崩溃联动重启恢复 |

# 三、工作详解

## 1. 启动并托管第一个 ART/Dalvik 虚拟机

由 init 通过 /system/bin/app_process 拉起；native 层完成虚拟机创建与 JNI 注册后，反射进入 Java 世界，此后虚拟机常驻。

●startVm()：调用 JNI_CreateJavaVM 创建 ART，注入 heapsize、GC 策略、JIT/profile 相关参数。

●startReg()：register_jni_procs 批量注册 JNI，包括 com.android.internal.os.Zygote 的 native 方法。

●CallStaticVoidMethod：反射调用 ZygoteInit.main()，进程由 Java 层接管。

●所有后续 fork 出的进程天然继承已就绪的 VM，省去每个应用各自创建虚拟机的开销。

## 2. 预加载公共内容 preload()

这是 Zygote 最“重”的一次性工作，也是 fork 内存共享收益的来源。

| 类别 | 内容 |
| --- | --- |
| 类 | 读取 /system/etc/preloaded-classes，Class.forName 加载数千个 Framework 与常用类 |
| 资源 | Resources、drawable、color state list、系统主题资源 |
| 共享库 | libandroid、libcompiler_rt、libjnigraphics 等 |
| 其他 | 字体与文本资源、OpenGL / Vulkan、WebViewFactory 预初始化 |

配合 fork 的写时复制（COW）机制，这些内容在 fork 后被所有应用进程共享，是每个进程节省数十 MB 内存的关键。

补充：preload 后还会执行 gcAndFinalize() 压缩堆，让 fork 出的子进程共享更干净的页面；部分版本支持 lazy preload 以加快开机。

## 3. fork 出 system_server

Zygote.forkSystemServer()

-> nativeForkSystemServer() -> fork + 设置信号处理

-> 子进程( pid == 0 ) handleSystemServerProcess()

-> ZygoteConnection.handleParentProcess() 关闭继承的 socket fd

-> RuntimeInit.applicationInit() -> invokeStaticMain()

-> 抛出 Zygote.MethodAndArgsCaller -> SystemServer.main()

-> 父进程：记录 pid，由 pid-watcher 监听崩溃并决定是否重启 Zygote

●子进程以 uid/gid = 1000 运行，保留必要 capabilities 并加入对应 cgroup。

●SystemServer.main() 后依次执行 startBootstrapServices / startCoreServices / startOtherServices。

●父进程侧通过 ZygoteProcessSyncUtils、ZygoteRecovery 检测 system_server 崩溃，按策略连带重启 Zygote。

## 4. 监听 socket，响应 fork 请求

ZygoteServer 创建 LocalServerSocket（/dev/socket/zygote），随后进入 runSelectLoop() 死循环。

为什么用 Unix socket 而不是 Binder：fork 只复制调用线程，Binder 的多线程状态与锁会在子进程中损坏并导致死锁。因此 Zygote 采用 socket + poll 串行处理 fork 请求。

●acceptCommandPeer()：接受 AMS 经由 ProcessList / ZygoteProcess 建立的连接。

●ZygoteConnection.processOneCommand()：读取并解析参数列表（--runtime-args、target-sdk-version、--nice-name、--package-name、seinfo、mount 模式等）。

●forkAndSpecialize()：执行 fork 并完成子进程特化。

●父进程返回 pid 给 AMS；子进程关闭 socket fd 后进入 ActivityThread.main()。

## 5. 子进程特化处理 forkAndSpecialize()

fork 之后，把“通用模板”改造成具备独立身份与沙箱约束的应用进程：

●降权：setresuid / setresgid、裁剪 capability bounding set。

●隔离：unshare(CLONE_NEWNS) 建立独立 mount namespace，按 mountExternal 等级卸载外部存储。

●限制：setrlimit、加入 cgroup、安装 seccomp filter、设置 SELinux context（setcon）。

●清理：关闭继承的 socket fd，重置信号处理，清理 Zygote 残留的 GC 与线程状态。

●启动：invokeStaticMain() 通过抛出 Zygote.MethodAndArgsCaller 异常清空调用栈，最终落到 ActivityThread.main()。

## 6. 维护辅助能力（现代版本）

●多 Zygote 实例：primary zygote、32 位 secondary zygote、webview_zygote（用于 WebView renderer 沙箱化）。

●USAP（Unspecialized App Process）：预先 fork 一批未特化进程池以降低冷启动延迟；Android 10+ 引入，因内存开销多数厂商默认关闭。

●重启恢复：配合 init 的 onrestart，实现 Zygote、system_server、SurfaceFlinger 的联动重启。

# 四、总结

Zygote = 一次创建虚拟机 + 一次预加载公共类与资源 + 常驻 socket 等待 fork 命令；每次 fork 后对子进程做降权、隔离与清理，使其变成应用进程或 system_server。

# 五、附录：关键源码文件清单

| 文件 | 作用 |
| --- | --- |
| frameworks/base/cmds/app_process/app_main.cpp | native 入口与参数解析 |
| frameworks/base/core/jni/AndroidRuntime.cpp | startVm / startReg / 反射调用 main |
| frameworks/base/core/jni/com_android_internal_os_Zygote.cpp | fork 与 forkAndSpecialize 的 native 实现 |
| .../com_android_internal_os_ZygoteCommandBuffer.cpp | socket 参数解析 |
| frameworks/base/core/java/com/android/internal/os/ZygoteInit.java | preload、server socket、runSelectLoop |
| .../os/ZygoteServer.java | select loop 与 USAP pool |
| .../os/ZygoteConnection.java | 单条命令的 fork 处理 |
| .../os/Zygote.java | native 接口、MethodAndArgsCaller 异常 |
| frameworks/base/services/java/com/android/server/SystemServer.java | system_server 主逻辑 |