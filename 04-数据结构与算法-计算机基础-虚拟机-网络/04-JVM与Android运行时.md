---
title: JVM 与 Android 运行时观察
tags:
  - JVM
  - ART
  - Android
  - 性能
related:
  - "[[00-融合深度版]]"
  - "[[02-数据结构与集合]]"
  - "[[05-网络HTTP_TLS与IO]]"
moc: "[[知识精华总结-MOC]]"
---
# JVM 与 Android 运行时观察

## 1. 从源码到执行

Java 源码经编译得到 class 文件，运行时经过类加载、链接和初始化后执行字节码。class 文件以 `0xCAFEBABE` 开头，包含版本号、常量池、访问标志、类/父类/接口、字段、方法和属性表。常量池把符号引用与字面量集中管理；字节码中的 `invokevirtual`、`invokespecial`、`invokestatic` 等调用指令决定不同的分派路径。

```text
Java/Kotlin 源码
      |
      +--> javac/kotlinc --> .class / DEX
      |
      +--> ClassLoader / Android ClassLoader
      |
      +--> 验证 -> 准备 -> 解析 -> 初始化
      |
      +--> 解释执行 + JIT/AOT 优化
```

`javap -v -c` 适合确认常量池、方法 descriptor、局部变量表、操作数栈和调用指令。排查“源码看似没有对象/引用”时，直接看字节码往往比猜测编译器行为可靠。例如非静态内部类会隐含持有外部类引用，可能改变生命周期和内存泄漏边界。

Android 的执行链路不是传统 HotSpot 直译：DEX、ART、Profile Guided Compilation、解释器、JIT/AOT 组合会随 Android 版本和设备状态变化。讨论性能时要区分 Java/Kotlin 字节码、DEX 指令、ART 编译产物和 native/JNI 边界，不能把桌面 JVM 的每条结论直接搬到 Android。

## 2. 运行时内存与对象布局

逻辑上需要区分：

- Java heap：对象实例和数组的主要分配区域，由 GC 管理。
- Thread stack：每个线程独立的栈帧、局部变量表、操作数栈和返回信息；递归深度过大或线程数过多会增加栈内存压力。
- Metaspace / class metadata：HotSpot 中存放类元数据；Android ART 使用自己的类元数据与运行时布局。
- PC、native stack、JNI 局部引用表：线程执行和跨语言调用的附加状态。
- Code cache / compiled code：JIT/AOT 代码及相关元数据。

对象通常可从对象头、实例字段和对齐填充理解。对象头可能包含标记字、类型指针、锁/哈希/年龄等运行时信息，但具体位布局受 JVM/ART、指针压缩和版本影响。`synchronized` 的锁定对象与对象头/监视器关联；锁竞争分析不能只看 Java 代码，还要观察线程阻塞、持锁时间和调度。

对象大小估算必须考虑引用宽度、数组头、对齐、继承布局和压缩指针；不要仅按字段类型相加。Android 内存排查要同时看 Java heap、native heap、graphics、ashmem、线程栈和 mmap，单看 Java heap 不足以解释所有 OOM。

## 3. GC 与内存问题定位

分代假设是“多数对象短命，少数对象长命”。新生代常用复制/标记复制思路，老年代更关注存活对象搬移成本和碎片；标记清除会留下碎片，标记整理通过移动对象消除碎片但暂停/复制成本更高。实际收集器的分区、并发阶段和暂停模型由具体 JVM/ART 版本决定。

GC 不是泄漏修复器。泄漏是对象仍被 GC Roots 可达：静态集合、线程、JNI 全局引用、消息队列、注册回调、匿名内部类/非静态内部类等都可能成为根链。排查应形成“对象类型 -> 保留路径 -> 生命周期拥有者 -> 修复边界”的闭环，而不是简单增加堆大小。

```text
异常或卡顿
  |
  +--> logcat / GC log / Perfetto：确认暂停、分配速率、回收频率
  +--> heap dump：确认 retained size 与 GC root path
  +--> native / graphics / fd / thread：排除非 Java heap 资源
  +--> 修复生命周期、缓存上限、对象复用或线程模型
```

性能指标应同时观察分配速率、GC 频率、暂停 P50/P95/P99、峰值 RSS 和页面/场景维度；平均值可能掩盖少数设备上的长尾卡顿。启动、滚动和拍照等关键路径尤其要把主线程分配、锁等待、Binder 调用和 I/O 放到同一时间线分析。

## 4. 锁、线程和可见性

`volatile` 提供可见性和有序性约束，不提供复合读改写的原子性；`count++` 仍可能丢失更新。CAS 适合短小、冲突可控的状态转换；高冲突下自旋会消耗 CPU，应设置退避或切换阻塞策略。`synchronized`/`ReentrantLock` 的选择要结合可中断获取、超时、公平性、条件队列和锁粒度，而不是只比较语法。

锁的工程风险包括：

- 持锁期间执行磁盘、网络、Binder 或回调，导致长尾阻塞和锁链传播。
- 多把锁获取顺序不一致造成死锁；需要固定全局顺序或缩短临界区。
- 读写锁在写多、临界区短时可能因升级/调度成本反而更慢。
- Android 主线程持锁或等待后台线程，会把后台问题放大为 ANR。

## 5. Android 侧验证手段

常用命令和工具：

```bash
# 进程与线程概览
adb shell dumpsys meminfo PACKAGE
adb shell dumpsys activity processes | rg 'PACKAGE|pid'

# 线程栈与 ANR 线索
adb shell pidof PACKAGE
adb shell kill -3 PID
adb shell dumpsys activity anr

# Perfetto/atrace（按设备版本调整类别）
adb shell perfetto -o /data/misc/perfetto-traces/trace.pb -t 10s \\
  sched freq idle am wm binder_driver memreclaim
adb pull /data/misc/perfetto-traces/trace.pb .
```

结合 Android Studio Memory Profiler、Perfetto、`dumpsys gfxinfo`、StrictMode 和线上采样数据，建立端侧采集到治理的闭环。对内存、卡顿和启动问题至少报告设备分层及 P50/P95/P99，不能只给单次旗舰机结果。

## 6. 类加载、JIT/AOT 与启动优化

类加载不是“读取 class 文件”这么简单：加载、验证、准备、解析和初始化可能触发锁、磁盘 I/O、方法查找和静态初始化。启动路径中应避免在 `<clinit>` 做网络、磁盘、复杂反射或大对象分配；延迟初始化也不是免费操作，首次访问会把成本转移到用户交互路径。

JIT/AOT 优化受热点、profile、编译预算和代码大小影响。一次冷启动、温启动和热启动的执行路径不同；基准测试必须固定状态并报告预热阶段。方法内联、逃逸分析和去虚拟化可能改变分配与调用成本，不能从源码行数推断实际执行代价。

## 7. Binder、消息队列与 ANR

Android 中跨进程调用有序列化、内核缓冲区、线程池和调度成本；Binder 调用不是“普通函数调用”。主线程执行同步 Binder、等待锁、读取大文件或等待网络，都可能把后台延迟直接变成 ANR。服务端 Binder 线程池耗尽时，调用方即使自身 CPU 空闲也会阻塞。

```text
主线程事件
  -> 同步 Binder / 锁 / I/O / 大对象分配
  -> Looper 无法及时取下一条消息
  -> input dispatch / service / broadcast ANR
```

排查 ANR 要把 traces、`dumpsys activity anr`、Perfetto sched/binder/looper、锁等待和系统负载合并看。只把任务扔到线程池并不等于修复：线程池排队、依赖回调回主线程、任务取消和进程优先级仍可能形成新的长尾。

## 8. 内存、句柄和生命周期的全量视角

Android 内存问题至少分为 Java heap、native heap、graphics buffer、ashmem/mmap、线程栈、文件描述符和 Binder buffer。相机/图片场景常见“Java 对象已回收但 native buffer 未释放”或“队列持有 Image/Surface 导致峰值持续增长”。

```text
生命周期拥有者
  -> Activity/Fragment/View
  -> coroutine/job/callback/listener
  -> bitmap/native buffer/file/fd/socket

检查：谁创建、谁持有、谁关闭、异常时是否释放、取消后是否仍回调
```

泄漏修复要同时验证 retained path、峰值 RSS、fd 数量、native allocation 和低内存回收行为。缓存要有字节上限和淘汰策略；线程要有上限和关闭信号；连接和文件要在异常/取消路径释放。

## 9. 性能门禁

把启动耗时、首帧、帧时间、Binder 等待、GC、分配、RSS、功耗和网络 P99 纳入版本门禁。门禁应按设备等级和场景分层，设置回归阈值与置信区间；单次本地跑分不能替代线上分位数。对修复结果保存 trace、版本、设备、数据规模和操作步骤，才能长期复现。

## 来源

- `JVM（概述）.md`
- `计算机科学速成（进行中）.md`（压缩、计算机系统背景）
- `数据结构面试专题.docx`（线程/集合相关问题）


## 上下文问答增补（2026-10-09）

运行时追问：一次卡顿如何定位到 JVM？
答：结合线程采样、GC 日志、分配热点和锁等待，区分 CPU、STW、IO 与主线程调度；修复后用 P95/P99 和回归场景验证。
