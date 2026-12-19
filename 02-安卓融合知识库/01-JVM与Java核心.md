# JVM 与 Java 核心


## 相关文档

- [[02-Java并发与线程]]
- [[03-Kotlin与协程]]
- [[20-Kotlin语言本体与Java互操作]]
- [[04-Android系统启动与进程]]
- [[15-计算机基础-网络OS算法设计模式]]

---

> 面向资深 Android 工程师的深度梳理。覆盖内存模型、GC、类加载、对象模型、String、泛型、反射/注解/动态代理、异常、集合源码，并在每个模块落到 Android（Dalvik/ART）的真实差异与移动端影响。
> 标注约定：`[补充]` 表示源文档未展开、但属于业界共识的通用知识。

---

## 一、Java 平台与执行引擎全景

### 1.1 从 .java 到机器码的三条路径

Java 的"一次编译，到处运行"依赖 **字节码 + JVM 抽象层**：javac 把源码编译为与平台无关的 `.class`，JVM 负责把它落到具体硬件上。落地方式有三种，HotSpot 默认同时开着前两种（混合模式）：

```text
                    javac                          JVM Runtime
   .java  ──────────────────────►  .class  ──────────────────────────►  machine code
                                      │
              ┌───────────────────────┼───────────────────────┐
              │                       │                       │
       [1] 解释器 Interpreter   [2] JIT (C1/C2)          [3] AOT (jaotc)
       逐条取字节码翻译执行      热点代码 → 本地机器码       运行前直接编译成机器码
       启动快、执行慢           缓存到 Code Cache          无预热开销、优化质量低
```

- **解释执行**：模板解释器（Template Interpreter）逐条翻译，启动瞬间就能跑。
- **编译执行（JIT）**：基于二八定律做惰性评估（Lazy Evaluation），只把热点代码编译成机器码并缓存在 Code Cache。编译单位是**整个方法**，而非单个循环体；循环体触发的是 OSR（On-Stack Replacement）编译 `[补充]`。
- **AOT**：JDK 9 引入实验性 `jaotc`（仅 Linux x64 支持），避免 JIT 预热；但编译质量不如 JIT，且无法基于运行时 profile 做投机优化，后续 JDK 版本中该实验特性被移除 `[补充]`。

> 结论：**"Java 是解释执行"这句话不准确**。HotSpot 是解释 + 编译并存的混合模式。

### 1.2 热点探测与分层编译

热点代码有两类：**被多次调用的方法**、**被多次执行的循环体**。判定方式：

| 探测方式 | 原理 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 基于采样 | 周期性检查线程栈顶 | 实现简单高效，易获取调用关系 | 不精确，受线程阻塞影响 |
| 基于计数器 | 为每个方法维护调用/回边计数器 | 精确严谨 | 实现复杂，无法直接获取调用关系 |

HotSpot 用计数器方式，并在 JDK 7 之后默认开启**分层编译（Tiered Compilation）** `[补充]`：

```text
  L0 解释器          ──► 收集调用计数 / 回边计数 / 分支 profile
  L1 C1（Client）    ──► 简单可靠优化，编译快；无 profile
  L2 C1 + 少量 profile
  L3 C1 + 完整 profile
  L4 C2（Server）    ──► 激进优化：内联、逃逸分析、循环展开、向量化
```

- C1 触发阈值约 **1500 次**（Client 编译器），C2 约 **10000 次**（Server 编译器）。
- 相关 JVM 参数：`-XX:+PrintCompilation`、`-XX:+PrintInlining`、`-XX:TieredStopAtLevel=N`、`-XX:ReservedCodeCacheSize`。

### 1.3 JIT 做了哪些优化

运行时优化（解释与编译通用）+ 编译器优化：

| 优化 | 说明 | 移动端/工程含义 |
| --- | --- | --- |
| 方法内联 | 消除调用开销，是所有优化的"母优化" | `-XX:MaxInlineSize`(35 字节) / `FreqInlineSize`(325 字节) `[补充]` |
| 逃逸分析 | 分析对象动态作用域（方法逃逸 / 线程逃逸） | 决定后续三项能否生效 |
| 锁消除（同步省略） | 锁对象未逃逸 → 直接去掉 synchronized | `StringBuffer` 局部使用几乎无锁开销 |
| 标量替换 | 对象未逃逸且可分解 → 不创建对象，字段直接放栈帧/寄存器 | `-XX:+EliminateAllocations`（默认开） |
| 栈上分配 | 未逃逸对象直接在栈帧分配 | 减少堆压力与 GC 次数 |
| 寄存器分配 | 循环中反复读写的变量提升到寄存器 | 需要同步保证跨线程可见（volatile/synchronized） |
| 虚方法内联 | 类层次分析（CHA）+ 内联缓存（Inline Cache）去虚拟化 | 接口/抽象方法也能被内联，去虚拟化失败会退化 |

实测数据（《深入JVM系列-逃逸分析》）：一亿次循环内 `new byte[65]` + `synchronized`：

```text
关闭逃逸分析 (-XX:-DoEscapeAnalysis) : 2602 ms，伴随大量 GC
开启逃逸分析 (-XX:+DoEscapeAnalysis) : 1230 ms   （仅锁消除）

new byte[2] 场景（可栈上分配）：
关闭: 1790 ms，大量 GC
开启:    3  ms，无 GC
```

**注意**：栈上分配/标量替换只在代码被识别为热点之后才生效，前 10000 次（server 模式）依然在堆上分配。逃逸分析本身也有分析成本，JDK 6 引入至今仍非"必然生效"。

### 1.4 基于栈 vs 基于寄存器指令集

```text
计算 1 + 1：

基于栈（JVM）：      iconst_1 / iconst_1 / iadd / istore_0     ← 4 条指令，零地址
基于寄存器（x86）：  mov eax,1 / add eax,1                     ← 2 条指令，二地址
```

| 维度 | 栈架构（HotSpot） | 寄存器架构（x86 / Dalvik-DEX） |
| --- | --- | --- |
| 可移植性 | 高，不依赖硬件寄存器数量和宽度 | 低，强绑定硬件 |
| 代码体积 | 小（零地址指令） | 大 |
| 指令数量 | 多（入栈/出栈本身占指令） | 少 |
| 访存 | 操作数栈在内存中，频繁访存是瓶颈 | 直接用寄存器 |
| 优化空间 | 栈顶缓存可缓解，但不能根治 | 天然更快 |

> **Android 关键差异**：Dalvik/ART 的 DEX 是**基于寄存器**的指令集，这是 Google 针对移动端（少内存、低主频、无 JIT 时）做出的取舍——指令条数少、解释执行更快，代价是字节码体积略大。

### 1.5 Android 侧的执行模型

```text
Android 演进：
  Android 1.x~2.1 : Dalvik 纯解释执行
  Android 2.2~4.4 : Dalvik + trace-based JIT（运行时编译热 trace）
  Android 4.4~4.4W: ART 作为实验选项（安装时 AOT，dex2oat 生成 OAT/ELF）
  Android 5.0~6.x : ART 全量 AOT，安装/升级显著变慢、占用更多存储
  Android 7.0+    : 解释 + JIT + AOT 混合；JIT 记录 profile，空闲充电时按 profile 做 AOT
  Android 8.0+    : ART GC 改为 Concurrent Copying (CC)，并引入 .vdex 存放未验证 dex
  Android 10+     : Generational CC（分代并发复制），进一步降低 GC CPU 占用
```

| 对比项 | HotSpot JVM | Dalvik | ART |
| --- | --- | --- | --- |
| 指令集 | 栈式 | 寄存器式 | 寄存器式（同一套 DEX） |
| 输入格式 | `.class` / jar | `.dex` / odex | `.dex` → `.oat`(ELF) + `.vdex` + `.art`(image) |
| 编译时机 | 解释 + JIT（分层） | 解释 + trace JIT | 安装期 AOT + JIT + profile-guided AOT |
| 代码缓存 | Code Cache（堆外） | — | `/data/dalvik-cache`、`/data/app/.../oat` |
| 类元数据 | Metaspace（本地内存） | 无对应概念 | image space / linear alloc / .art 文件 |
| GC 算法 | G1（JDK9+ 默认）、ZGC、Parallel | 标记清除（Mark-Sweep），无分代 | CC（并发复制）、Generational CC（Android 10+） |
| 内存不足 | 抛 `OutOfMemoryError`，进程可捕获 | LMK 杀进程（内核层） | LMK 杀进程 + `OutOfMemoryError` |

---

## 二、JVM 运行时内存区域

### 2.1 整体结构

```text
┌─────────────────────────── JVM Process ───────────────────────────┐
│                                                                    │
│  ┌────────────── 线程共享 ──────────────┐                          │
│  │  Heap (Java 堆)                       │  ← -Xms / -Xmx           │
│  │   ├─ Young: Eden | S0 | S1 (8:1:1)    │  ← -Xmn / -XX:SurvivorRatio
│  │   └─ Old (Tenured)                    │  ← -XX:NewRatio          │
│  │  Metaspace (元空间, 本地内存)          │  ← -XX:MaxMetaspaceSize  │
│  │   ├─ Klass 元数据 / 方法字节码         │                          │
│  │   └─ Runtime Constant Pool            │  ← String.intern 目标    │
│  │  Code Cache (JIT 产物)                │  ← -XX:ReservedCodeCacheSize
│  └──────────────────────────────────────┘                          │
│                                                                    │
│  ┌── 线程私有 ──┐ ┌── 线程私有 ──┐ ┌── 线程私有 ──┐                │
│  │ PC Register  │ │ JVM Stack    │ │ Native Stack │   ...          │
│  │ (无 OOM)     │ │ Frame×N      │ │ (JNI)        │                │
│  └──────────────┘ └──────────────┘ └──────────────┘                │
│                                                                    │
│  Direct Memory (堆外, NIO DirectByteBuffer) ← -XX:MaxDirectMemorySize
└────────────────────────────────────────────────────────────────────┘
```

### 2.2 各区域职责与异常

| 区域 | 线程 | 存放内容 | 异常 |
| --- | --- | --- | --- |
| 程序计数器 PC | 私有 | Java 方法的字节码指令地址；native 方法为 `undefined` | **规范未规定任何 OOM**（唯一） |
| Java 虚拟机栈 | 私有 | 栈帧：局部变量表、操作数栈、动态链接、返回地址 | `StackOverflowError` / `OutOfMemoryError`（动态扩展失败） |
| 本地方法栈 | 私有 | native 方法服务（HotSpot 与 VM Stack 合并） | 同上 |
| Java 堆 | 共享 | 几乎所有对象实例、数组 | `OutOfMemoryError: Java heap space` |
| 方法区 / 元空间 | 共享 | 类信息、常量、静态变量、JIT 后代码 | `OutOfMemoryError: Metaspace` |
| 运行时常量池 | 共享（方法区一部分） | 字面量 + 符号引用，具备动态性（`String.intern()`） | 同上 |
| 直接内存 | 进程 | `DirectByteBuffer`，NMT 可追踪 | `OutOfMemoryError: Direct buffer memory` |

> 栈帧大小在**编译期**就完全确定（`max_locals` / `max_stacks` 写进 Code 属性），运行期不会改变局部变量表大小。
> 局部变量表 Slot **可复用**：变量作用域结束后 Slot 可被复用，这也是"把引用置 null"能否帮助 GC 的底层原因（JIT 编译后这个技巧会被优化掉，正确做法是用**作用域**控制）。

### 2.3 JDK 版本演进：PermGen → Metaspace

这是面试必问的版本差异主线：

```text
JDK 6:  PermGen（在 JVM 内存内，受 -XX:MaxPermSize 限制）
        ├─ 类元数据
        ├─ 静态变量
        ├─ 字符串常量池        ← intern 会把首次遇到的实例【复制】到 PermGen
        └─ JIT 代码

JDK 7:  PermGen 仍在，但
        ├─ 字符串常量池  → 移到 Java Heap
        ├─ 静态变量      → 移到 Java Heap（随 Class 对象走）
        └─ intern 语义变化：不再复制实例，只在常量池记录【首次出现的实例引用】

JDK 8:  PermGen 彻底移除 → Metaspace（使用本地内存 native memory）
        ├─ 类元数据放本地内存，默认只受本机内存限制
        ├─ 字符串常量池 / 静态变量继续留在 Heap
        └─ 字符串池默认桶数 1009 → 7u40 后 60013

JDK 11+: 继续演进（ZGC 生产可用、Epsilon GC、统一日志 -Xlog）
JDK 17 : CMS 已移除、Applet 移除、强封装 JDK 内部 API（JEP 403）
```

**为什么去掉 PermGen**：PermGen 大小难预估、容易 `PermGen space` OOM、GC 收益差、且只有 HotSpot 有这个概念（JRockit/J9 没有）。Metaspace 用本地内存按需增长，并引入 `-XX:MaxMetaspaceSize` 兜底。

**Metaspace 也有坑**：
- 每个类加载器持有自己的 Metaspace chunk，频繁创建/销毁类加载器会产生碎片并导致元数据无法归还 OS `[补充]`。
- Android 上**没有 PermGen/Metaspace 概念**，类元数据由 ART 的 image space / `.art` 文件管理。

### 2.4 OOM 的类型与定位

| 错误信息 | 含义 | 常见原因 |
| --- | --- | --- |
| `Java heap space` | 堆不够 | 内存泄漏、堆设置过小、大对象/大集合 |
| `Metaspace` | 元空间不够 | 动态生成类（ASM/cglib/反射代理）、类加载器泄漏 |
| `unable to create new native thread` | 线程数超限 | 线程栈（`-Xss`）越大越容易触发；系统 `ulimit` |
| `Requested array size exceeds VM limit` | 数组超限 | 分配 `Integer.MAX_VALUE` 级别数组 |
| `Direct buffer memory` | 堆外不够 | Netty/NIO 未释放、`-XX:MaxDirectMemorySize` 太小 |
| `GC overhead limit exceeded` | GC 开销 > 98% 时间且回收 < 2% 堆 | 其实是内存泄漏的保护性报错 |

> 单线程下栈相关报错几乎总是 `StackOverflowError`；**"栈越大越容易 OOM"** 指的是多线程场景——进程可用内存 = 系统上限 - Xmx - MaxMetaspaceSize，剩下的被各线程栈瓜分，`-Xss` 越大能创建的线程越少。

---

## 三、对象模型：创建、布局、访问定位

### 3.1 对象创建全流程

```text
new 指令
  │
  ├─1─► 常量池检查：能否定位到类的符号引用？类是否已加载/解析/初始化？
  │         └─ 否 → 触发类加载（见第五章）
  │
  ├─2─► 分配内存（大小在类加载完成后已确定）
  │        ├─ 堆规整  → 指针碰撞 Bump the Pointer（Serial / ParNew 等带 Compact 的收集器）
  │        └─ 堆不规整→ 空闲列表 Free List（CMS 这类 Mark-Sweep 收集器）
  │        并发安全：
  │        ├─ CAS + 失败重试（Atomic::cmpxchg_ptr，HotSpot 的 retry: 标签）
  │        └─ TLAB（本地线程分配缓冲，-XX:+/-UseTLAB，默认开）
  │
  ├─3─► 零值初始化（保证字段不赋值也能用；TLAB 场景可提前到 TLAB 分配时做）
  │
  ├─4─► 设置对象头：类元数据指针、hashCode、GC 分代年龄、锁标志、偏向线程 ID 等
  │
  └─5─► 执行 <init>()：按程序员意愿初始化
```

分配路径优先级 `TLAB → Eden → Old`：
- 对象先在 TLAB 分配；TLAB 用尽才同步锁定申请新的。
- 大对象（`-XX:PretenureSizeThreshold`）直接进老年代，避免在 Eden/Survivor 之间反复复制。
- 年龄达到 `-XX:MaxTenuringThreshold`（默认 15）晋升老年代；还存在**动态年龄判定**：Survivor 中相同年龄对象总大小 > Survivor 空间一半时，≥该年龄的对象直接晋升 `[补充]`。

### 3.2 对象内存布局

```text
┌──────────────────── Object (64-bit HotSpot, 开启压缩指针) ────────────────────┐
│ Object Header (16 B)                                                          │
│  ├─ Mark Word (8 B): hashCode | GC age(4bit) | 锁标志(2bit) | 偏向线程ID/时间戳 │
│  └─ Klass Pointer (4 B, 压缩后) → 指向 Metaspace 中的 instanceKlass            │
│  └─ 若为数组，额外 4B 记录 array length                                        │
│ Instance Data: 父类字段在前，同宽度字段聚在一起                                 │
│   longs/doubles → ints → shorts/chars → bytes/booleans → oops(引用)            │
│ Padding: 对齐到 8 字节整数倍（对象起始地址必须是 8 字节对齐）                    │
└───────────────────────────────────────────────────────────────────────────────┘
```

Mark Word 是**非固定结构**，会随对象状态复用存储空间：

| 状态 | 存储内容 |
| --- | --- |
| 无锁（32 位示例） | 25bit hashCode + 4bit 分代年龄 + 2bit 锁标志(01) + 1bit 固定 0 |
| 偏向锁 | 偏向线程 ID + Epoch + 分代年龄 + 锁标志(01) |
| 轻量级锁 | 指向栈中 Lock Record 的指针 + 锁标志(00) |
| 重量级锁 | 指向 Monitor（ObjectMonitor）的指针 + 锁标志(10) |
| GC 标记 | 空（分代年龄 + 锁标志 11） |

> 压缩指针 `-XX:+UseCompressedOops` 默认开启，堆 **< 32GB** 时有效（对象引用按 4 字节存，用移位换算），超过 32GB 自动关闭 `[补充]`。

### 3.3 OOP-Klass 模型与三个"模型"的区分

HotSpot 用 **OOP-Klass Model** 表达 Java 对象：

```text
   加载类时  → JVM 在方法区创建 instanceKlass（描述 Java 类的元数据）
   new 时    → JVM 在堆创建 instanceOopDesc（对象头 + 实例数据）
   引用关系  → instanceOopDesc ──(klass pointer)──► instanceKlass
```

面试高频的"三大模型"必须分清：

| 概念 | 本质 | 关注点 |
| --- | --- | --- |
| JVM 内存结构 | 真实存在的运行时数据区划分（规范定义） | 堆/栈/方法区各放什么、会不会 OOM |
| Java 内存模型 JMM | 抽象规范（JSR-133），不真实存在 | 多线程可见性、原子性、有序性 |
| Java 对象模型 | 对象在 JVM 中的存储表现形式 | OOP-Klass、对象头、实例数据 |

### 3.4 对象的访问定位：句柄 vs 直接指针

```text
【句柄方式】                         【直接指针方式（HotSpot 采用）】
reference → 句柄池 → 实例数据指针 → 堆中实例   reference ─────────► 堆中对象
                └→ 类型数据指针 → 方法区 Klass              └→ 对象头内含 Klass 指针
```

| 方式 | 优点 | 缺点 |
| --- | --- | --- |
| 句柄 | reference 存的是稳定句柄地址，对象移动（GC 复制/整理）时只改句柄内指针 | 多一次指针定位开销 |
| 直接指针 | 少一次间接寻址，速度快（对象访问极其频繁，积少成多） | 对象移动时要修正所有 reference |

---

## 四、垃圾回收

### 4.1 如何判定对象可以回收

```text
方法 A：引用计数（主流 JVM 已弃用）
   obj.refCount++ / -- ；为 0 即回收
   ✗ 无法解决循环引用（A↔B），需要额外 RC 算法补丁（如 Python 的分代回收）

方法 B：可达性分析（Java / C# 主流）
   GC Roots ──引用链──► 可达对象 = 存活；不可达 = 可回收
```

**GC Roots 包括**：
1. 虚拟机栈（栈帧局部变量表）中引用的对象
2. 方法区中类静态属性引用的对象
3. 方法区中常量引用的对象（如字符串常量池中的引用）
4. 本地方法栈中 JNI（native 方法）引用的对象
5. 额外：`synchronized` 持有的监视器对象、JVM 内部引用（常驻异常对象、系统类加载器、Class 对象）、跨代引用的 Remembered Set / Card Table 登记项 `[补充]`

**真正的死亡要两次标记**：

```text
不可达 → ① 第一次标记 + 筛选：是否有必要执行 finalize()？
             ├─ 未覆盖 finalize() 或已调用过 → 判为"没有必要执行" → 直接回收
             └─ 有必要 → 放入 F-Queue，由低优先级 Finalizer 线程触发执行
        → ② 第二次小规模标记：finalize() 中若把自己（this）挂回引用链则"自救成功"
        → 仍未逃脱 → 回收。任何对象的 finalize() 只会被自动调用一次
```

> **Android / 工程结论**：`finalize()` 已被 JDK 9 标记为 `deprecated`，会让对象回收**慢 40~50 倍**，且拖慢 GC 造成对象堆积（典型 OOM 元凶）。替代方案是 `java.lang.ref.Cleaner`（基于 PhantomReference，每个 Cleaner 有独立线程，避免死锁）或显式 `close()`。

### 4.2 四种引用与可达性级别

| 引用类型 | 回收时机 | 典型用途 |
| --- | --- | --- |
| 强引用 Strong | 绝不回收，宁可 OOM | 普通 `Object o = new Object()` |
| 软引用 Soft | **内存不足时**回收（OOM 前保证清理） | 内存敏感缓存（`SoftReference`） |
| 弱引用 Weak | **下一次 GC** 无论内存是否充足都回收 | `WeakHashMap`、防内存泄漏（Android 中 Handler/Activity 泄漏修复） |
| 幻象引用 Phantom | 不影响生命周期，仅用于在对象彻底销毁前收到通知 | `Cleaner`、Post-Mortem 资源清理（关闭 fd） |

对应的可达性级别：**强可达 → 软可达 → 弱可达 → 幻象可达 → 不可达**。

```java
Object counter = new Object();
ReferenceQueue<Object> refQueue = new ReferenceQueue<>();
PhantomReference<Object> p = new PhantomReference<>(counter, refQueue);
counter = null;
System.gc();
// remove() 阻塞，可带 timeout；PhantomReference.get() 永远返回 null，不指定队列则无意义
Reference<?> ref = refQueue.remove(1000L);
if (ref != null) { /* 资源清理 */ }
```

**坑**：软/弱引用对象可以通过 `get()` 重新变回强引用；若在框架中把 `get()` 结果赋给 static 变量，对象再也无法回到弱可达状态 → 内存泄漏。检查弱引用是否被回收也是诊断内存泄漏的思路。

### 4.3 回收算法对比

| 算法 | 过程 | 优点 | 缺点 | 适用 |
| --- | --- | --- | --- | --- |
| 标记-清除 Mark-Sweep | 标记存活 → 清除死亡 | 简单，不移动对象 | 效率不稳、产生碎片，碎片导致提前 GC / 大对象分配失败 | CMS 老年代 |
| 复制 Copying | 存活对象复制到另一半 → 整块清空 | 无碎片、分配只需移动指针 | 浪费一部分空间；存活多时复制成本高 | 新生代（Eden:S0:S1 = 8:1:1，仅浪费 10%） |
| 标记-整理 Mark-Compact | 标记 → 存活对象向一端移动 → 清边界外 | 无碎片、适合高存活率 | 移动对象需 STW 并修正所有引用 | 老年代（Serial Old / Parallel Old） |
| 分代收集 | 按生命周期分代，各代用最合适算法 | 综合最优 | 需处理跨代引用（Card Table / Remembered Set） | 现代 JVM 通用 |

**Minor GC / Major GC / Full GC**：

| 名称 | 范围 | 触发 | 速度 |
| --- | --- | --- | --- |
| Minor GC (Young GC) | 新生代 | Eden 空间不足 | 快，频繁 |
| Major GC | 老年代 | 老年代不足、晋升失败 | 通常比 Minor 慢 10 倍以上 |
| Full GC | 整堆 + 方法区 | `System.gc()` 建议、老年代/元空间不足、空间分配担保失败、CMS 的 Concurrent Mode Failure | 最慢 |

### 4.4 垃圾收集器全景（含 JDK 版本节点）

```text
新生代: Serial ── ParNew ──┬── Parallel Scavenge         ── G1(逻辑分代) ── ZGC/Shenandoah
                            │
老年代: Serial Old ─────────┴── CMS ── Parallel Old
        (Mark-Compact)          (Mark-Sweep)   (Mark-Compact)
        [X] 连线表示可组合；CMS 与 Parallel Scavenge 在 JDK8 后已可搭配 [补充]
```

| 收集器 | 算法 | 线程 | 目标 | JDK 状态 |
| --- | --- | --- | --- | --- |
| Serial / Serial Old | 复制 / 标记-整理 | 单线程 | 简单、Client 模式默认 | 仍保留，`-XX:+UseSerialGC` |
| ParNew | 复制 | 多线程 | 与 CMS 搭配的新生代 | JDK9 起并入 CMS 支持，CMS 移除后弱化 [补充] |
| Parallel Scavenge / Parallel Old | 复制 / 标记-整理 | 多线程 | **吞吐量优先** | **JDK 8 server 默认**，`-XX:+UseParallelGC` |
| CMS | 标记-清除（并发） | 并发 | **低延迟优先** | JDK 9 标记 deprecated，**JDK 14 移除** |
| G1 | 整体标记-整理 / 局部复制 | 并发+并行 | **吞吐与停顿平衡，可预测停顿** | **JDK 9+ 默认** |
| ZGC | 染色指针 + 读屏障，并发整理 | 并发 | **停顿 < 10ms 且与堆大小无关** | JDK 11 实验，**JDK 15 生产可用** |
| Shenandoah | Brooks 转发指针 + 读屏障 | 并发 | 低停顿、回收量与堆大小无关 | JDK 12 引入（Red Hat 贡献） |
| Epsilon | 不回收 | — | 性能测试 / 短任务 | JDK 11 |

**CMS 四步**（面试高频）：

```text
① 初始标记  initial mark      [STW，很短] 标记 GC Roots 直接关联对象
② 并发标记  concurrent mark    [与用户线程并发] 遍历引用链
③ 重新标记  remark             [STW，较长] 修正并发期间的变动（增量更新）
④ 并发清除  concurrent sweep   [与用户线程并发] 清理死亡对象
```

三大缺点：
- **CPU 敏感**：并发阶段占用线程，默认启动 `(CPU+3)/4` 条回收线程 `[补充]`
- **浮动垃圾**：并发期间新产生的垃圾本次无法清理，需预留空间；预留不足 → `Concurrent Mode Failure` → 退化成 Serial Old，停顿暴涨
- **内存碎片**：Mark-Sweep 天然产物，最终触发 Full GC 做整理（`-XX:+UseCMSCompactAtFullCollection`）

**G1 核心机制**：

```text
┌── G1 Heap：整块堆切成 ~2048 个 Region（1/2/4/8/16/32 MB，2 的幂）──┐
│  Eden Region │ Survivor Region │ Old Region │ Humongous Region      │
│  (>50% Region 大小的对象直接进 Humongous，连续 Region 分配)          │
└──────────────────────────────────────────────────────────────────┘
  Remembered Set（每 Region 一个）：记录跨 Region 引用，避免整堆扫描
  Card Table：写屏障（post-write barrier）维护引用变更
  SATB（Snapshot-At-The-Beginning）：并发标记快照算法
  Young GC（全部 Eden/Survivor） + Mixed GC（Young + 收益高的 Old Region）
  -XX:MaxGCPauseMillis=200（可预测停顿模型，按衰减均值选 CSet）
```

### 4.5 SafePoint 与 Stop-The-World

GC 需要"引用关系保持不变"，因此必须暂停所有 Java 线程。HotSpot 不强制线程立刻停下，而是让线程跑到 **SafePoint** 再挂起：

- 循环末尾（防止大循环长时间不进 SafePoint，其他线程干等）
- 方法返回前
- 方法调用之后
- 抛出异常的位置

> `-XX:+PrintSafepointStatistics` 可排查"GC 前的等待时间过长"这类诡异问题 `[补充]`。

### 4.6 Android 上的 GC 行为（重点）

```text
ART Heap 结构（简化）：
  ┌ Image Space      : 预加载的系统类（.art），进程间共享，永不回收
  ├ Zygote Space     : Zygote 预加载的类与对象，fork 后共享（写时复制）
  ├ Allocation Space : 应用主分配区（Android 8+ 用 Region-based CC 管理）
  ├ Large Object Space: 大对象（如大 byte[]），单独管理，避免整理开销
  └ Bump Pointer Space: 前台暂停式 GC 临时使用的半空间（CC 的 from/to）
```

| Android 版本 | GC 算法 | 特点 |
| --- | --- | --- |
| Dalvik | 并发/非并发 Mark-Sweep，无分代 | 碎片严重，`GC_FOR_ALLOC` 卡顿明显；`GC_CONCURRENT` 也会 STW 两次（各 ~几 ms） |
| ART 5~7 | 并发 Mark-Sweep（CMS-like）+ 粘性标记位 | 引入 `GC_FOR_ALLOC` 减少、`Background GC`（应用切后台才做重活） |
| ART 8+ | **Concurrent Copying (CC)** 半空间复制 + Baker 读屏障 | 消除碎片，前台 GC 很短；后台用 HSC（Homogeneous Space Compaction）做整理 |
| ART 10+ | **Generational CC** | 分代假设（新对象死得快）→ 年轻集合更小，GC CPU 降低约 30%+ `[补充]` |

**移动端三大实际影响**：

1. **前台 GC 抢占 16.6ms 帧预算**：一次前台 GC 停顿若超过几 ms，就可能掉帧。所以 `onDraw()` / `onBindViewHolder()` / 高频回调里**禁止分配对象**。
2. **内存不足是"杀进程"而非"抛异常"**：Android 靠 **LMK（Low Memory Killer）** 按 oom_adj 杀进程，没有 swap 兜底。应用内存超过 `heapgrowthlimit` 才会 OOM，`android:largeHeap="true"` 只是抬高上限，反而增加被 LMK 选中概率。
3. **Bitmap 像素数据**：Android 3.0~7.x 在 Java 堆（导致 GC 压力和 OOM），**Android 8.0+ 移到 native heap**（不影响 Java GC，但计入进程总内存，仍可能被 LMK 杀）。

---

## 五、类加载机制

### 5.1 类的生命周期与七阶段

```text
  Loading → [ Verification → Preparation → Resolution ] → Initialization → Using → Unloading
                          Linking（连接）
```

| 阶段 | 做什么 | 关键点 |
| --- | --- | --- |
| 加载 Loading | 通过全限定名获取二进制字节流 → 转为方法区运行时数据结构 → 生成 `java.lang.Class` 对象 | 唯一可由用户自定义 ClassLoader 参与的阶段 |
| 验证 Verification | 文件格式 / 元数据 / 字节码 / 符号引用 四层校验 | 防止恶意字节码；可能触发更多类加载；失败抛 `VerifyError` |
| 准备 Preparation | 为**静态变量**分配内存并赋**零值** | `static final` 编译期常量（有 ConstantValue 属性）在此阶段就赋真值 |
| 解析 Resolution | 常量池符号引用 → 直接引用 | **不要求一定在初始化前完成**（支持运行时绑定，如 `invokedynamic`） |
| 初始化 Initialization | 执行 `<clinit>()`：静态字段赋值 + 静态块 | 父类先于子类；JVM 保证 `<clinit>` 的线程安全（加锁） |

**初始化触发（主动使用）的 6 种场景**：
1. 遇到 `new` / `getstatic` / `putstatic` / `invokestatic` 四条字节码指令
2. `java.lang.reflect` 反射调用类
3. 初始化子类时，父类未初始化先初始化父类
4. 虚拟机启动时指定的 main 类
5. `MethodHandle` 解析结果为 `REF_getStatic/putStatic/invokeStatic` 且对应类未初始化
6. JDK 8：实现类初始化时，若接口定义了 `default` 方法则先初始化接口 `[补充]`

> 被动引用**不触发初始化**：通过子类访问父类静态字段（只初始化父类）、数组定义（`A[] a = new A[10]`）、访问编译期常量。

**Class 对象获取的三种方式差异**：

| 方式 | 是否初始化 | 是否执行静态块 |
| --- | --- | --- |
| `Class.forName("X")` | 是（默认 `initialize=true`） | 是 |
| `ClassLoader.loadClass("X")` | 否 | 否 |
| `X.class` / `obj.getClass()` | 否 | 否 |

### 5.2 双亲委派模型

```text
        请求          ┌─────────────────────┐
  Custom CL ────────► │   AppClassLoader    │ ─► ExtClassLoader ─► BootstrapClassLoader
                      └─────────────────────┘        (parent)          (C++ 实现, parent=null)
                             ↑ 父加载失败，逐层回落，最后由发起者自己 findClass()
```

`java.lang.ClassLoader.loadClass()` 是双亲委派的实现主体：

```java
protected Class<?> loadClass(String name, boolean resolve) throws ClassNotFoundException {
    synchronized (getClassLoadingLock(name)) {          // 按类名加锁，防并发重复加载
        Class<?> c = findLoadedClass(name);             // ① 先查缓存：是否已加载
        if (c == null) {
            try {
                if (parent != null) {
                    c = parent.loadClass(name, false);  // ② 委派给父加载器
                } else {
                    c = findBootstrapClassOrNull(name); // ③ 无父 → 委派给 Bootstrap
                }
            } catch (ClassNotFoundException e) {
                // 父加载器加载失败，继续向下
            }
            if (c == null) {
                c = findClass(name);                    // ④ 自己加载
            }
        }
        if (resolve) resolveClass(c);                   // ⑤ 可选：立即解析
        return c;
    }
}
```

**三个方法的关系（面试必答）**：
- `loadClass(String)`：委派逻辑所在，**JDK 1.2 后不推荐重写**（会破坏双亲委派）
- `findClass(String)`：**推荐重写**的方法，放自定义加载逻辑（读字节码 → `defineClass`）
- `defineClass(...)`：`final` 方法，把 byte[] 转成 Class 对象，无法重写

```java
class CustomClassLoader extends ClassLoader {
    @Override
    protected Class<?> findClass(String name) throws ClassNotFoundException {
        byte[] classBytes = loadClassBytes(name);       // 网络 / 加密文件 / 动态生成
        Class<?> cl = defineClass(name, classBytes, 0, classBytes.length);
        if (cl == null) throw new ClassNotFoundException(name);
        return cl;
    }
}
```

**类加载器的三个基本特征**：

| 特征 | 说明 |
| --- | --- |
| 双亲委派 | 避免重复加载；**不是强制约束**（SPI 场景会被打破） |
| 可见性 | 子加载器可见父加载器加载的类型，反之不行 |
| 单一性 | 父加载过的类型子不再重复加载；"邻居"加载器之间互不可见，同名类可加载多次 |

> **类 = 全限定名 + 类加载器（命名空间）**。两个同名同包但由不同加载器加载的类，互相 `cast` 会抛 `ClassCastException`。这是 OSGi、插件化、Android 多 Dex 隔离的理论基础。

### 5.3 破坏双亲委派的四个场景

```text
① SPI（JDBC / JNDI / JAXP）：接口在 rt.jar（Bootstrap 加载），实现在 classpath（App 加载）
   Bootstrap 无法反向委派给 App → 使用【线程上下文类加载器 TCCL】
   Thread.currentThread().getContextClassLoader()

② OSGi / 插件容器：每个 Bundle 一个 ClassLoader，网状委派而非树形

③ 热部署 / 热更新：每次替换 ClassLoader 实例，靠"类 + 加载器"身份做版本隔离

④ JDK 9 模块化（JPMS）：ClassLoader 层级变化
   Bootstrap → PlatformClassLoader → AppClassLoader（Extension 被 Platform 替代）
   模块强封装，setAccessible 需要目标包对调用方 open
```

### 5.4 Android 的类加载器（重要差异）

```text
Android 类加载器树：
   BootClassLoader (Java 实现，非 C++；加载 framework 核心类，parent = null)
        └─ PathClassLoader   （加载已安装 APK 的 dex，optimizedDirectory = null）
              └─ DexClassLoader（API 26 起与 PathClassLoader 行为一致，仅多一个 odex 目录参数）

BaseDexClassLoader 内部：
   DexPathList {
       Element[] dexElements;   ← 热修复"插桩"的核心：把补丁 dex 插到数组最前面
       nativeLibraryPathElements;
   }
```

| 维度 | JVM | Android |
| --- | --- | --- |
| 顶层加载器 | Bootstrap（C++ 实现，`getClassLoader()` 返回 null） | BootClassLoader（**Java 实现**，也是返回 null 语义不同） |
| 字节码单元 | 单个 `.class` | `.dex`（多 class 合并，共享常量池，体积更小） |
| 委派实现 | `ClassLoader.loadClass` 递归 | `BaseDexClassLoader.findClass` → `DexPathList.findClass` 遍历 `dexElements` |
| 优化产物 | JIT Code Cache | `.odex` / `.oat` / `.vdex` / `.art` |
| 类加载器泄漏 | Metaspace 泄漏 | `ClassLoader` 被静态变量持有 → 整个 dex 无法卸载 |

**Android 工程落点**：
- 热修复（Tinker/QZone 方案）本质是 `dexElements` 数组前插补丁 dex，利用"先找到先加载"。
- 插件化（RePlugin/VirtualApk）为每个插件创建独立 `DexClassLoader`，实现命名空间隔离。
- 多 dex（MultiDex）：`dexElements` 数组天然支持多个 dex，Android 5.0 前需手动 `MultiDex.install()`。

---

## 六、Java 内存模型（JMM）

### 6.1 为什么需要 JMM

```text
物理机：CPU ── L1/L2 Cache ── Store Buffer ── 主存
       ↑ 编译器重排序、处理器乱序执行、缓存一致性差异

JMM：屏蔽硬件/操作系统差异，定义"一个线程对共享变量的写何时对另一个线程可见"
```

C/C++ 早期没有内存模型，行为直接依赖处理器内存一致性模型，导致同段程序在不同 CPU 上表现不同。Java 是最早尝试提供内存模型的语言，JSR-133 把可见性概念从"含糊"变成"精确定义"。

### 6.2 抽象结构

```text
        Thread A                     Thread B
    ┌──────────────┐            ┌──────────────┐
    │ Working Mem  │            │ Working Mem  │   私有，抽象概念
    │  (缓存/寄存器 │            │  /写缓冲区)   │   （涵盖缓存、写缓冲区、寄存器及编译器优化）
    └──────┬───────┘            └──────┬───────┘
           │  read/load   write/store  │
           └──────────► Main Memory ◄──┘   共享：实例域、静态域、数组元素
```

线程间通信必须走两步：**A 把更新后的副本刷新到主存 → B 从主存读取**。

> 注意：**本地内存是抽象概念，并不真实存在**。JVM 屏蔽了各平台差异，Java 线程访问内存由 JVM 按 JMM 规范实现。

### 6.3 happens-before 规则（8 条）

happens-before 不是简单的时间先后，它同时保证**执行顺序**与**内存读写可见性**，且具备**传递性**（a hb b，b hb c ⟹ a hb c）。

| # | 规则 | 说明 |
| --- | --- | --- |
| 1 | 程序顺序规则 | 线程内每个操作 hb 后续任意操作 |
| 2 | 监视器锁规则 | 对同一锁的解锁 hb 随后的加锁 |
| 3 | volatile 规则 | volatile 写 hb 后续对该变量的读 |
| 4 | 线程启动规则 | `Thread.start()` hb 线程内任意动作 |
| 5 | 线程终止规则 | 线程内任意动作 hb `Thread.join()` 返回 |
| 6 | 中断规则 | 对线程 `interrupt()` 的调用 hb 被中断线程检测到中断 |
| 7 | 对象终结规则 | 对象构造完成 hb `finalize()` 开始 |
| 8 | 传递性 | 见上 |

### 6.4 volatile 的语义与实现

```text
volatile 写：  ① 写前插入 StoreStore 屏障（禁止之前普通写重排到 volatile 写之后）
               ② 写后插入 StoreLoad 屏障（禁止 volatile 写与后续 volatile 读/写重排）
volatile 读：  ① 读后插入 LoadLoad 屏障
               ② 读后插入 LoadStore 屏障
```

| 能力 | volatile | synchronized | final |
| --- | --- | --- | --- |
| 可见性 | ✅ | ✅ | ✅（正确构造，无 this 逃逸） |
| 原子性 | ❌（仅单次读/写，含 long/double） | ✅ | — |
| 禁止重排序 | ✅ | ✅ | ✅（写 final 域不重排到构造外） |
| 互斥 | ❌ | ✅ | — |

**volatile 不能替代锁的经典场景**：`volatile int count; count++` 仍是三步（读-改-写），非原子。此时用 `AtomicInteger`（CAS）或锁。

> `Reachability Fence`：对象无强引用但部分属性仍在使用时，可用 `Reference.reachabilityFence(obj)` 通知 JVM 对象"仍被使用"（JDK 9+，`java.lang.ref.Reference`）`[补充]`。

### 6.5 重排序的边界

- 编译器重排序、指令级并行重排序、内存系统重排序。
- **as-if-serial**：单线程程序执行结果不能被改变，必须尊重数据依赖性。
- happens-before 允许"看起来顺序执行"，但只要**不改变结果**，重排序依然合法。这也是 DCL（双重检查锁定）在 JDK 5 之前失效的根源——修复方式是 `volatile` 修饰单例引用（禁止 `instance` 的写与对象字段初始化重排序）。

---

## 七、String 与常量池

### 7.1 不可变的实现与收益

```java
// JDK 8
public final class String implements Serializable, Comparable<String>, CharSequence {
    private final char[] value;   // final + private + 无任何 setter/写方法
    private int hash;             // 缓存 hashCode，默认 0
}
// JDK 9+（Compact Strings，JEP 254）
public final class String {
    private final byte[] value;   // char(2B) → byte(1B)
    private final byte coder;     // 0 = LATIN1, 1 = UTF16
    private int hash;
}
```

| 收益 | 说明 |
| --- | --- |
| 天然线程安全 | 不可变对象可无锁共享 |
| 支持字符串常量池 | 只有不可变才能安全复用共享实例 |
| hashCode 可缓存 | 作为 HashMap key 时性能极好 |
| 安全 | 类名、路径、网络连接参数不会被意外篡改 |

**Compact Strings 的代价**：同样数组长度下，UTF-16 字符串的容量理论上退化一半（实际未发现现实应用受影响）。

### 7.2 常量池位置与 intern 的版本差异（高频）

```text
JDK 6: 字符串常量池在 PermGen；intern() 把首次遇到的【实例复制】到 PermGen 并返回新引用
JDK 7: 常量池移到 Java Heap；intern() 【不复制实例】，只在池中记录首次出现实例的引用
JDK 8: PermGen → Metaspace，常量池继续留在 Heap
```

经典题：

```java
String s1 = "Hello";                    // 编译期字面量进 class 常量池，ldc 时入池
String s2 = new String("Hello");        // 堆中新对象，value 指向池中已有 char[]/byte[]（JDK7+ 共享）
String s3 = new String("Hello").intern();// intern 返回池中引用

s1 == s2  → false    // 堆对象 vs 池对象
s1 == s3  → true     // 都是池中引用
```

`new String("Hello")` 创建几个对象？
- 若池中已存在 "Hello"：**1 个**（仅堆上那个 String 对象）
- 若池中不存在：**2 个**（池中一个 + 堆上一个）
- 注意：字面量 "Hello" 在**编译期**就写进 class 文件的 Constant Pool（`javap -v` 可见 `#21 = Utf8 Hello`），类加载（首次 `ldc`）时才在运行时常量池创建 String 对象并驻留 `[补充]`。

**intern 使用建议**：
- JDK 6 不推荐大量 intern（PermGen 空间有限且几乎不被 GC 照顾，易 OOM）。
- JDK 7+ 相对安全，但 intern 是 native 方法、有哈希查找成本，且需要显式调用（"污染代码"）。
- 替代：JDK 8u20+ 的 **G1 字符串排重** `-XX:+UseStringDeduplication`（需配合 G1），JVM 底层自动把相同内容的字符串指向同一份数据。
- 堆 Dump 统计：平均 **25% 的对象是 String，其中约一半重复**。

### 7.3 拼接的编译优化

```text
JDK 8: javac 把字面量拼接直接折叠；变量拼接 → 编译为 StringBuilder.append()
       ⚠ 循环内拼接：每次迭代都 new 一个 StringBuilder → 性能灾难
JDK 9: 引入 StringConcatFactory（JEP 280）+ invokedynamic
       提供多种策略（BC_SB / MH_INLINE_SIZED_EXACT 等），运行时选择最优实现
```

**实践**：
- 单线程大量拼接：`StringBuilder`（默认容量 16，能预估就指定初始容量，避免多次 `Arrays.copyOf`）
- 多线程拼接：`StringBuffer`（方法加 `synchronized`），但通常应改为局部 `StringBuilder`
- 循环拼接：必须在循环外创建 `StringBuilder`
- JDK 8 下 `StringBuilder` 比 `StringBuffer` 仅快 **10%~15%**，可读性优先时不必纠结

### 7.4 编码坑

`getBytes()` / `new String(byte[])` **默认使用平台编码**，依赖顺序是：显式指定 > JVM 参数 `file.encoding` > 操作系统默认编码。**生产代码必须显式指定 `StandardCharsets.UTF_8`**。

### 7.5 Android 侧

- ART 有自己的 **intern table**，GC 时可以对无引用的驻留字符串做清理 `[补充]`。
- Android 的 `String` 长期基于 `char[]`；Android 也有类似压缩字符串的优化，但实现细节与 OpenJDK 不同 `[补充]`。
- 移动端建议：日志/埋点中的字符串拼接走 `StringBuilder` 或占位符（避免 `+` 在循环/高频路径），大量重复字符串（如埋点 event name）考虑常量化。

---

## 八、泛型与类型擦除

### 8.1 擦除机制

Java 泛型是**伪泛型（编译期泛型）**，字节码中不含泛型信息：

```java
// 源码                              // 编译后（概念等价）
List<String> list = new ArrayList<>();   List list = new ArrayList();
String s = list.get(0);                  String s = (String) list.get(0);  // 插入 checkcast
```

擦除规则：
- 无界类型参数 `<T>` → `Object`
- 有界类型参数 `<T extends Number>` → `Number`
- 多处出现且推断不一致时取**最大交集**

### 8.2 桥方法与多态

```java
class DateInterval extends Pair<Date> {
    @Override public void setSecond(Date second) { ... }   // 源码
}
// 擦除后父类存在 setSecond(Object)，子类只有 setSecond(Date) → 多态失效
// 编译器自动生成桥方法（synthetic bridge）：
public void setSecond(Object second) { setSecond((Date) second); }
```

**总纲**：
1. 虚拟机中没有泛型，只有普通类和方法
2. 所有类型参数用限定类型（无界则 Object）替换
3. 合成桥方法保持多态
4. 必要时插入强制类型转换

### 8.3 协变、逆变、不可变

| 概念 | 定义 | Java 实例 |
| --- | --- | --- |
| 协变 | A 是 B 的父 ⟹ `C<A>` 是 `C<B>` 的父 | **数组**：`String[]` 是 `Object[]` 的子类型 |
| 逆变 | A 是 B 的父 ⟹ `C<A>` 是 `C<B>` 的子 | `Comparator<? super T>` |
| 不可变 | 无论 A/B 关系如何，容器间无父子关系 | **泛型**：`List<Object>` 与 `List<String>` 无继承关系 |

泛型禁止协变的原因：

```java
List<String> strs = new ArrayList<>();
List<Object> objs = strs;   // 假设合法
objs.add(1);                // 把 Integer 放进 String 列表
String s = strs.get(0);     // ClassCastException！
```

### 8.4 PECS 与通配符

```java
// Producer extends：只往外读（生产者），用 ? extends T
void copy(List<? extends Number> src, List<? super Number> dst) {
    for (Number n : src) dst.add(n);
}
// Consumer super：只往里写（消费者），用 ? super T
```

| 通配符 | 读 | 写 | 说明 |
| --- | --- | --- | --- |
| `List<? extends T>` | 可读为 T | **不可写**（除 null） | 编译器不知道具体子类型，写不安全 |
| `List<? super T>` | 只能读为 Object | 可写 T 及子类 | 安全，因为容器一定装得下 T |
| `List<?>` | 读为 Object | 不可写 | 无限定通配符 |

### 8.5 泛型的限制（都源自擦除）

| 限制 | 原因 |
| --- | --- |
| 不能用基本类型做类型参数（`Pair<int>`） | 擦除后必须能转型为 Object |
| `instanceof List<String>` 非法 | 运行时无泛型信息，只有原始类型 |
| 不能创建参数化类型数组（`new Pair<String>[4]`） | 数组协变 + 擦除 = 类型不安全，抛 `ArrayStoreException` 风险 |
| 不能 `new T()` / `T.class` | 运行时 T 已擦除 |
| 不能 `catch (T e)` | 异常类型必须运行时可确定（但可以 `throws T`） |
| 不能 `static` 成员引用类型参数 | static 成员属于类，不随实例的类型参数变化 |

**如何获取泛型信息**：泛型签名保存在 class 文件的 `Signature` 属性中，反射 API 可读取：

```java
Type type = obj.getClass().getGenericSuperclass();          // Pair<java.util.Date>
if (type instanceof ParameterizedType pt) {
    Type[] args = pt.getActualTypeArguments();
}
Method m = ...;
Type[] gp = m.getGenericParameterTypes();                   // 方法参数泛型
```

---

## 九、反射、注解与动态代理

### 9.1 反射

```java
Class<?> c = Class.forName("com.example.Foo");   // 会触发初始化
Field[]  fs = c.getDeclaredFields();             // 本类全部字段（含 private），不含父类
Method[] ms = c.getMethods();                    // 全部 public 方法，含父类继承
Method[] m2 = c.getDeclaredMethods();            // 本类全部方法（含 private），不含父类
```

| API | public | private | 父类/继承 |
| --- | --- | --- | --- |
| `getFields()` / `getMethods()` | ✅ | ❌ | ✅ |
| `getDeclaredFields()` / `getDeclaredMethods()` | ✅ | ✅ | ❌ |

**性能要点** `[补充]`：
- `Method.invoke` 采用 **inflation** 机制：前 15 次走 `NativeMethodAccessorImpl`（解释执行，慢）；超过阈值（`-Dsun.reflect.inflationThreshold=15`）后生成 `GeneratedMethodAccessorN` 字节码类（快）。可用 `-Dsun.reflect.noInflation=true` 关闭延迟。
- 优化：缓存 `Method`/`Field` 对象 + `setAccessible(true)` 跳过访问检查；极端场景用 `MethodHandle` 或 LambdaMetafactory。
- JDK 9 模块化后，`setAccessible` 受强封装限制，目标包必须对调用方模块 `opens`，否则抛 `InaccessibleObjectException`（目前仍保留 JDK 8 兼容行为）。

### 9.2 注解

**元注解**：

| 元注解 | 作用 |
| --- | --- |
| `@Retention` | 生命周期：`SOURCE`（编译期丢弃，如 `@Override`） / `CLASS`（**默认值**，进 class 但运行时不可见） / `RUNTIME`（反射可读） |
| `@Target` | 可作用位置：TYPE / FIELD / METHOD / PARAMETER / CONSTRUCTOR / ... |
| `@Documented` | 是否进 Javadoc |
| `@Inherited` | 是否允许子类继承（**只对类继承有效，接口/方法无效**） |
| `@Repeatable` | JDK 8 起允许同一位置重复使用（需容器注解） |

**存储与读取链路**：

```text
源码 @Test("test")
  │  javac 编译
  ▼
class 文件 → attributes:
   RuntimeVisibleAnnotations        （RUNTIME 保留，运行时反射可读）
   RuntimeInvisibleAnnotations      （CLASS 保留）
   RuntimeVisibleParameterAnnotations / AnnotationDefault
  │  JVM 加载 class
  ▼
存入 Class 对象的注解表 → Class.getAnnotation(Test.class) 拿到实例
```

**运行时注解本质是动态代理**：注解类型在 JVM 中是 `interface Xxx extends java.lang.annotation.Annotation`，`getAnnotation()` 返回的是 `Proxy` 实例，`InvocationHandler` 为 `AnnotationInvocationHandler`，从 `Map<String, Object>` 里按方法名取值。

### 9.3 动态代理与字节码操纵

| 方案 | 机制 | 限制 | 适用 |
| --- | --- | --- | --- |
| JDK Proxy | 运行时生成实现指定接口的代理类（内部 `ProxyGenerator`，JDK 内部集成了 ASM） | **必须实现接口**；代理对象是 `$ProxyN` 而非目标类型 | RPC、Spring AOP（默认）、Retrofit |
| cglib | ASM 生成目标类的**子类** | 不能代理 `final` 类/方法；依赖字节码库需随 JDK 升级 | 无接口场景、Spring AOP 备选 |
| Javassist | 源码级/字节码级 API，易用 | 性能一般 | 简单字节码注入 |
| ASM | 直接操作字节码指令 | 学习曲线陡 | 高性能插桩、Android 字节码插桩 |
| AspectJ | 编译期/加载期织入 | 需 ajc 或 agent | 完整 AOP |
| Java Agent + Instrumentation | JVMTI，类转换/重定义 | 需要 agent 启动参数 | 线上诊断、APM |

```java
// JDK Proxy 核心
Foo proxy = (Foo) Proxy.newProxyInstance(
        cl, new Class<?>[]{ Foo.class },
        (p, method, args) -> { before(); Object r = method.invoke(target, args); after(); return r; });
```

**Android 侧差异（重要）** `[补充]`：
- Android 支持 `java.lang.reflect.Proxy`，但**不支持运行时生成并加载 dex 字节码**（早期 ART 无 `defineClass` 能力，需 DexMaker/ASM + DexClassLoader），因此 **cglib 在 Android 上不可用**。
- Retrofit 在 Android 上用 JDK Proxy 是安全的（只代理接口、调用量可控），但需注意接口方法数、注解解析开销。
- 反射在 Android 上开销更明显：**ART 中 `Class.getDeclaredMethods()` 等会创建大量临时对象**，Google 官方建议缓存反射结果；Android 9（Pie）开始限制调用非 SDK 接口（hidden API），反射 `@hide` 方法会被阻止。

---

## 十、异常体系与 final/finally/finalize

### 10.1 体系结构与分类

```text
Throwable
 ├── Error        ← 程序无法处理，JVM 级别（OOM、StackOverflow、NoClassDefFoundError）
 │    └── VirtualMachineError / LinkageError / ...
 └── Exception    ← 程序可处理
      ├── RuntimeException（unchecked）: NPE、IndexOutOfBounds、ClassCast、IllegalState、ConcurrentModification
      └── 其他 checked Exception: IOException、SQLException、ClassNotFoundException、InterruptedException
```

| 分类 | 编译期检查 | 设计意图 | 例子 |
| --- | --- | --- | --- |
| Checked | 必须 catch 或 throws | 期望调用方**恢复** | `IOException`、`ClassNotFoundException` |
| Unchecked | 不强制 | 编码可避免的逻辑错误 | `NullPointerException`、`IllegalArgumentException` |

**必须分清的几组**：

| 对比 | 说明 |
| --- | --- |
| `ClassNotFoundException` vs `NoClassDefFoundError` | 前者：加载期 classpath 找不到类（checked，需 catch）；后者：编译期存在、运行期找不到（如静态初始化失败、依赖缺失、ProGuard 误删），是 Error |
| `ExceptionInInitializerError` | 静态块/静态字段初始化抛异常，类初始化失败 |
| `UnsatisfiedLinkError` | native 方法找不到对应本地实现（Android 上 `.so` 缺失/ABI 不匹配） |
| `ConcurrentModificationException` | fail-fast 机制（迭代器检测 `modCount` 变化） |

### 10.2 性能与最佳实践

- `try-catch` 会**阻碍 JVM 优化**，只包住必要的代码段，不要用大 try 包整段逻辑。
- 每次 `new Exception()` 都要**对当前栈做快照**（`fillInStackTrace`），非常重；不要用异常控制流程。
- JDK 对频繁抛出的隐式异常（NPE、ArithmeticException 等）做了 **fast throw** 优化：一定次数后抛出**无堆栈**的预分配异常对象，导致日志中看不到 stacktrace；用 `-XX:-OmitStackTraceInFastThrow` 可还原 `[补充]`。
- 服务变慢/吞吐下降时，"统计最频繁的 Exception"是一个有效诊断入口。
- **Throw early, catch late**：尽早暴露，在更高层（有业务语义的地方）统一处理。
- 不要生吞异常；至少输出产品日志（STERR 不可靠，分布式系统里要能拿到 stacktrace）。
- 自定义异常：① 是否设计为 checked（看能否恢复）② 信息充分但**不含敏感信息**（参考 `ConnectException` 不暴露具体 IP/端口）。

### 10.3 final / finally / finalize

| 关键字 | 作用 | 陷阱 |
| --- | --- | --- |
| `final` 类 | 不可继承 | 所有成员方法隐式 final |
| `final` 方法 | 不可 override | 早期版本用于内联优化，**现代 JVM 不再依赖这个技巧**；private 方法隐式 final |
| `final` 变量 | 引用不可再赋值 | **final ≠ immutable**（对象内容可变） |
| `finally` | 保证执行 | `try { System.exit(1); } finally {}` 不执行；finally 中 `return` 会**覆盖** try/catch 的返回值；finally 抛异常会吞掉原始异常 |
| `finalize()` | 对象回收前调用 | **JDK 9 deprecated**，慢 40~50 倍，可能多轮 GC 才回收，是 OOM 元凶 |

**正确实现 immutable**：
1. `class` 声明 `final`
2. 所有字段 `private final`，不提供 setter
3. 构造时用**深度拷贝**初始化
4. getter 返回**防御性拷贝**（copy-on-write）

**资源关闭**：优先 JDK 7 的 `try-with-resources`（要求实现 `AutoCloseable`），它会自动处理 suppressed 异常：

```java
try (Scanner scanner = new Scanner(new FileInputStream("a.txt"))) {
    while (scanner.hasNext()) { ... }
}   // 自动 close()，若 close 也抛异常会作为 suppressed 附加到主异常
```

**finalize 的替代**：`java.lang.ref.Cleaner`（每个 Cleaner 有独立线程，基于 PhantomReference，避免死锁），或显式 `close()` + try-with-resources。Android 上**绝对不要依赖 finalize**（FinalizerDaemon 可能永远不跑）。

---

## 十一、集合源码精要

### 11.1 List：ArrayList vs LinkedList vs Vector

```java
// ArrayList (JDK 8+)
transient Object[] elementData;
private static final int DEFAULT_CAPACITY = 10;
private static final Object[] DEFAULTCAPACITY_EMPTY_ELEMENTDATA = {};  // 惰性初始化

public boolean add(E e) {
    ensureCapacityInternal(size + 1);   // modCount++ 在此
    elementData[size++] = e;
    return true;
}
private void grow(int minCapacity) {
    int newCapacity = oldCapacity + (oldCapacity >> 1);  // 1.5 倍
    elementData = Arrays.copyOf(elementData, newCapacity);
}
```

| 集合 | 结构 | 扩容 | 线程安全 | 随机访问 | 插入删除 |
| --- | --- | --- | --- | --- | --- |
| `ArrayList` | `Object[]` | 首次 add 到 10，之后 **1.5x**（`Arrays.copyOf`） | ❌ | O(1) | O(n)（需移动元素） |
| `Vector` | `Object[]` | **2x** | ✅（方法 `synchronized`） | O(1) | O(n) |
| `LinkedList` | 双向链表 `Node{prev,next,item}` | 无需扩容 | ❌ | O(n) | O(1)（已知节点位置） |

- **fail-fast**：`modCount` 与迭代器 `expectedModCount` 不一致即抛 `ConcurrentModificationException`。这是**尽力而为**的检测，不能用于并发控制。
- `Collections.synchronizedList()` 只是给每个方法加 `synchronized`，**遍历时仍需外部同步**，否则仍可能 `IndexOutOfBoundsException`；并发遍历首选 `CopyOnWriteArrayList`。
- `RandomAccess` 标记接口：遍历前判断 `list instanceof RandomAccess` 选择 for-i 还是迭代器。

### 11.2 HashMap 源码主线

```text
HashMap (JDK 8)：Node<K,V>[] table  （数组 + 链表 + 红黑树）
  默认容量 16，负载因子 0.75，树化阈值 8，退化阈值 6，最小树化容量 64
```

```java
static final int hash(Object key) {
    int h;
    return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);  // 高位参与扰动
}
// 寻址：(n - 1) & hash   （要求容量是 2 的幂，等价于 hash % n 但更快）
```

| 常量 | 值 | 含义 |
| --- | --- | --- |
| `DEFAULT_INITIAL_CAPACITY` | 1 << 4 = 16 | 默认桶数组大小 |
| `MAXIMUM_CAPACITY` | 1 << 30 | 最大容量 |
| `DEFAULT_LOAD_FACTOR` | 0.75f | 负载因子（时间与空间的折中） |
| `TREEIFY_THRESHOLD` | 8 | 链表长度 ≥ 8 且 table ≥ 64 → 树化 |
| `UNTREEIFY_THRESHOLD` | 6 | 树节点 ≤ 6 → 退化成链表 |
| `MIN_TREEIFY_CAPACITY` | 64 | table < 64 时优先 resize 而非树化 |

**为什么树化**：本质是**安全问题**。构造大量哈希冲突的数据发到服务端，哈希表退化成链表（查询 O(n)），CPU 被打满 → **哈希碰撞拒绝服务攻击**（国内一线互联网公司发生过）。红黑树把最坏情况降到 O(log n)。

**JDK 7 → JDK 8 的关键变化**：

| 变化 | JDK 7 | JDK 8 |
| --- | --- | --- |
| 冲突节点插入 | **头插**（快，但并发 resize 会形成**环形链表**导致死循环 + CPU 100%） | **尾插**（修复死循环；并发仍会丢数据） |
| 结构 | 纯数组 + 链表 | 数组 + 链表 + 红黑树 |
| resize 重定位 | 重新计算 `hash & (n-1)` | 高位判断：`(e.hash & oldCap) == 0` 保持原位，否则 `原索引 + oldCap`，避免重算 hash |

**hashCode/equals 约定**：
1. equals 相等 ⟹ hashCode 必须相等
2. 重写 hashCode 必须重写 equals
3. hashCode 要保持一致（对象状态改变后哈希值不应变，否则 HashMap 里找不到）
4. equals 需满足自反、对称、传递、一致
5. `compareTo` 返回值应与 `equals` 保持一致，否则 `TreeMap` 与 `HashMap` 行为不一致

### 11.3 ConcurrentHashMap 演进

```text
JDK 7：Segment[]（分段锁，继承 ReentrantLock）+ HashEntry[]
       ├ 并发度 = Segment 数（默认 16）
       └ HashEntry.value 用 volatile 保证可见性

JDK 8：Node[]（与 HashMap 同构）+ CAS + synchronized(桶头节点)
       ├ Segment 仅保留定义，仅为序列化兼容
       ├ 初始化 lazy-load，减少启动开销
       ├ 扩容时多线程协助迁移（transfer，sizeCtl 协调）
       └ size() 用 CounterCell[] 分段计数（类 LongAdder 思想）
```

| 版本 | 锁粒度 | 关键手段 |
| --- | --- | --- |
| JDK 7 | Segment（一段桶） | `ReentrantLock` + volatile |
| JDK 8 | 单个桶（bin 头节点） | `synchronized`（JDK 6 后优化到位）+ CAS + volatile + LongAdder |

> JDK 8 用 `synchronized` 而非 `ReentrantLock` 的原因：锁粒度已降到桶级别，竞争概率低，`synchronized` 的偏向锁/轻量级锁在此场景成本更低，且能省下 Lock 对象内存。

### 11.4 LinkedHashMap 与 LRU

继承 `HashMap`，额外维护**双向链表**（`before` / `after`）。`accessOrder` 决定顺序语义：

| accessOrder | 顺序 | 用途 |
| --- | --- | --- |
| false（默认） | 插入顺序 | 可预测的迭代顺序 |
| true | 访问顺序（get 后移到链尾） | **实现 LRU 缓存** |

```java
// LRU 固定容量缓存
class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int max;
    LruCache(int max) { super(16, 0.75f, true); this.max = max; }
    @Override protected boolean removeEldestEntry(Map.Entry<K, V> eldest) {
        return size() > max;
    }
}
```

### 11.5 Android 特有容器（与 JVM 侧对比）

| 容器 | 结构 | 查找 | 优势 | 劣势 |
| --- | --- | --- | --- | --- |
| `HashMap` | `Node[]` + 链表/树 | 哈希 O(1) | 大数据量快 | 每个 entry 是对象，内存占用大，有装箱 |
| `SparseArray` | `int[] keys` + `Object[] values` | **二分查找** O(log n) | **无 auto-boxing**；10 万条数据占用 8M vs HashMap 14M（**省约 40%**） | 查找慢；**倒序插入最差**（每次插入要搬移数组） |
| `ArrayMap` | `int[] mHashes`（有序）+ `Object[] mArray`（长度 2 倍） | 二分查找 | 扩容用 `System.arraycopy`，扩容阈值 <4→4、<8→8、否则 1.5x；**复用缓冲数组** | 数据量 > 千级时劣于 HashMap |

> 结论：数据量小（< 1000）且 key 为 int → `SparseArray`；key 为其他类型的小 Map → `ArrayMap`；数据量大 → `HashMap`。

---

## 十二、监控、诊断与调优

### 12.1 工具箱

| 工具 | 用途 | 典型命令 |
| --- | --- | --- |
| `jps` | 列出 Java 进程 | `jps -l` |
| `jstat` | 实时统计堆/GC | `jstat -gcutil <pid> 1000` |
| `jmap` | 堆转储 / 对象直方图 | `jmap -dump:live,format=b,file=heap.hprof <pid>`、`jmap -histo <pid>` |
| `jstack` | 线程栈、死锁检测 | `jstack -l <pid>` |
| `jinfo` | 查看/调整 VM 参数 | `jinfo -flags <pid>` |
| `jcmd` | 统一诊断入口（推荐替代上面多个） | `jcmd <pid> VM.native_memory summary`、`jcmd <pid> GC.heap_dump` |
| `jhat` / **MAT** | 堆转储分析 | Eclipse MAT 找泄漏对象到 GC Roots 的**引用链** |
| `JConsole` / `VisualVM` | 图形化运行时监控 | — |
| `JFR` / `JMC` | 低开销飞行记录 | `-XX:StartFlightRecording` |
| `NMT` | Native Memory Tracking（堆外） | `-XX:NativeMemoryTracking=detail` |
| `async-profiler` | 低开销 CPU/alloc 火焰图 | `[补充]` |

### 12.2 关键参数

```bash
## 堆与代
-Xms2g -Xmx2g            # 初始/最大堆（建议设成一样，避免自动扩展抖动）
-Xmn512m                 # 新生代大小
-XX:NewRatio=2           # 老年代:新生代 = 2:1
-XX:SurvivorRatio=8      # Eden:Survivor = 8:1
-Xss1m                   # 线程栈大小（越大越能容纳深递归，但线程总数越少）

## 元空间与堆外
-XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m
-XX:MaxDirectMemorySize=256m
-XX:NativeMemoryTracking=detail

## 收集器
-XX:+UseSerialGC / -XX:+UseParallelGC / -XX:+UseConcMarkSweepGC / -XX:+UseG1GC / -XX:+UseZGC

## 诊断
-XX:+PrintGCDetails -XX:+PrintGCDateStamps        # JDK 8
-Xlog:gc*:file=gc.log:time,uptime:filecount=5     # JDK 9+ 统一日志
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=./   # OOM 时自动 dump
-XX:+PrintReferenceGC                             # JDK 8 引用处理统计（JDK 9 移除）
-XX:+PrintSafepointStatistics
```

### 12.3 GC 调优思路（五步闭环）

```text
① 明确目标：吞吐量优先（Parallel）还是延迟优先（G1/ZGC/CMS）？可接受的 P99 停顿是多少？
② 采集现状：GC 日志 + jstat -gcutil + JFR，量化"分配速率 / 晋升速率 / 停顿分布 / 存活数据量"
③ 定位问题：是内存泄漏（存活数据持续上涨）？过早晋升？大对象？还是堆太小？
④ 调整参数：优先升级 JDK 版本（收益最大），再调堆大小/分代比例/停顿目标
⑤ 验证回归：压测对比，确认达成目标，否则回到 ②
```

**量化指标参考** `[补充]`：

| 指标 | 健康参考 |
| --- | --- |
| GC 吞吐量 | > 95%（GC 时间占比 < 5%） |
| Full GC 频率 | 长时间运行服务：理想 0 次/天 |
| Young GC 停顿 | < 50ms（G1 通常 < 200ms 目标可调） |
| 单次 GC 后堆回收率 | Young GC 应回收 70%~90% |
| 分配速率 | 结合存活数据量评估，突变往往意味着代码问题 |

### 12.4 Android 侧诊断

| 手段 | 用途 |
| --- | --- |
| Android Studio Memory Profiler / Allocation Tracker | 实时堆曲线、分配调用栈、捕获 HPROF |
| `hprof-conv` | 把 Android HPROF 转成 MAT 能识别的格式（**必须**，否则 MAT 报错） |
| LeakCanary | 自动检测 Activity/Fragment 泄漏，输出 GC Roots 最短引用链 |
| `adb shell dumpsys meminfo <pkg>` | PSS / Java Heap / Native Heap / 各分类明细 |
| `adb shell dumpsys procstats` | 长时间内存与后台运行统计，判断被 LMK 风险 |
| `adb shell dumpsys gfxinfo <pkg>` | 帧耗时，判断 GC 是否导致掉帧 |
| AndroidManifest `android:largeHeap` | 提高 `heapgrowthlimit`，但会增加 LMK 概率，**是最后的手段** |

**移动端内存优化 checklist**：
1. `onDraw()` / `onBindViewHolder()` / `Looper` 高频回调中**零分配**
2. 长生命周期对象不要持有 `Activity` / `View` / `Context`（用 `ApplicationContext` 或 `WeakReference`）
3. 静态变量、单例、内部类（隐式持有外部类 this）、Handler（延迟消息）、注册未反注册的监听器是**四大泄漏源**
4. 小数据集合用 `SparseArray` / `ArrayMap`
5. 大 `Bitmap` 走 `inSampleSize` + `inBitmap` 复用；Android 8+ 像素在 native heap，仍受 LMK 约束
6. 对象池（`Message.obtain()` 就是典范）减少 GC 频率

---

## 面试宝典

### Q1：JVM 内存区域如何划分？哪些区域会发生 OOM？

**答**：按线程维度分两类。
**线程私有**：程序计数器（唯一无 OOM 规定的区域）、Java 虚拟机栈（`StackOverflowError` / 扩展失败时 `OutOfMemoryError`）、本地方法栈（HotSpot 与 VM Stack 合一）。
**线程共享**：Java 堆（`OutOfMemoryError: Java heap space`）、方法区/元空间（`OutOfMemoryError: Metaspace`）、运行时常量池（方法区一部分）。
**额外**：直接内存（堆外，`DirectByteBuffer`，超限时 `OutOfMemoryError: Direct buffer memory`，可用 NMT 追踪）。

关键补充：栈帧大小在编译期就由 `max_locals`/`max_stacks` 确定；多线程场景下 `-Xss` 越大越容易触发 `unable to create new native thread`，因为进程可用内存 = 系统上限 - Xmx - MaxMetaspaceSize，剩余部分被线程栈瓜分。

### Q2：JDK 8 为什么用 Metaspace 取代 PermGen？字符串常量池怎么迁移的？

**答**：PermGen 是 HotSpot 对方法区的实现，大小由 `-XX:MaxPermSize` 固定，很难预估，动态生成类（cglib/ASM/反射代理）场景频繁 `PermGen space` OOM；且只有 HotSpot 有这个概念（JRockit/J9 没有），GC 收益差。
迁移路径：
- **JDK 6**：类元数据、静态变量、字符串常量池**都在 PermGen**；`intern()` 把首次遇到的实例**复制**到 PermGen。
- **JDK 7**：字符串常量池与静态变量**移到 Java Heap**；`intern()` 不再复制实例，只记录首次出现实例的引用。
- **JDK 8**：PermGen 移除，改用 **Metaspace（本地内存）**，默认只受本机内存限制，用 `-XX:MaxMetaspaceSize` 兜底；字符串常量池继续留在堆。字符串池默认桶数 1009 → 7u40 后 60013。
Metaspace 的坑：每个 ClassLoader 持有独立 chunk，频繁创建/销毁 ClassLoader 会产生碎片、元数据难归还 OS。

### Q3：对象在 JVM 中是如何创建、布局、定位的？

**答**：
**创建**：`new` → ① 常量池检查类的符号引用，未加载则触发类加载 → ② 分配内存（堆规整用**指针碰撞**，不规整用**空闲列表**；并发安全靠 **CAS + 失败重试**或 **TLAB**）→ ③ 零值初始化 → ④ 设置对象头（Klass 指针、hashCode、GC 年龄、锁标志、偏向线程 ID）→ ⑤ 执行 `<init>()`。
**布局**：对象头（Mark Word + Klass Pointer，数组额外 4B 长度）+ 实例数据（父类在前，同宽度字段聚合：longs/doubles → ints → shorts/chars → bytes/booleans → oops）+ 对齐填充（8 字节对齐）。
**定位**：句柄（reference 稳定，GC 移动对象只改句柄，多一次寻址）vs 直接指针（**HotSpot 采用**，少一次定位，对象访问极频繁时收益显著）。
底层模型是 **OOP-Klass**：加载类生成 `instanceKlass`（方法区），new 时生成 `instanceOopDesc`（堆），后者用 klass 指针指向前者。

### Q4：如何判断对象可以回收？"宣告死亡"要几步？为什么 finalize 不推荐？

**答**：主流 JVM 用**可达性分析**（引用计数无法解决循环引用）。GC Roots 包括：虚拟机栈局部变量、方法区静态属性、方法区常量、本地方法栈 JNI 引用，以及 synchronized 持有的对象、JVM 内部引用、Remembered Set 登记项。
**两次标记**：① 不可达后第一次标记 + 筛选"是否有必要执行 finalize()"（未覆盖或已调用过 → 直接回收；否则入 F-Queue，由低优先级 Finalizer 线程触发）→ ② 第二次小规模标记：finalize() 中若把 `this` 挂回引用链则"自救"，否则回收。任何对象的 finalize() **只被自动调用一次**。
**finalize 的问题**：执行时机不确定；实现非空 finalize 的对象回收**慢 40~50 倍**；可能经历多轮 GC 才回收，导致对象堆积，是典型 OOM 元凶；`System.runFinalization()` 同样不可靠。JDK 9 已 deprecated，替代是 `java.lang.ref.Cleaner`（基于 PhantomReference，每个 Cleaner 独立线程，避免死锁）或显式 `close()`。

### Q5：四种引用的区别与典型用途？

**答**：

| 类型 | 回收时机 | 用途 |
| --- | --- | --- |
| 强 | 绝不回收，宁可 OOM | 普通引用 |
| 软 | 内存不足时回收，OOM 前保证清理 | 内存敏感缓存 |
| 弱 | 下一次 GC 无论内存是否充足都回收 | WeakHashMap、Android 上防 Activity 泄漏 |
| 幻象 | 不影响生命周期，get() 恒为 null | Cleaner、Post-Mortem 资源清理（关闭 fd） |

对应可达性：强可达 → 软可达 → 弱可达 → 幻象可达 → 不可达。
坑：软/弱引用可通过 `get()` 重新变回强引用；若误把 `get()` 结果赋给 static 变量就永远无法回到弱可达 → 内存泄漏。检查弱引用是否被回收是诊断内存泄漏的思路。幻象引用**必须**配 `ReferenceQueue`，否则毫无意义。

### Q6：CMS 与 G1 的核心区别？CMS 为什么被废弃？

**答**：
**CMS**：目标是最低延迟，四步——初始标记(STW 短)、并发标记、重新标记(STW)、并发清除。三大缺点：① 并发阶段占 CPU（线程数 `(CPU+3)/4`）；② 产生**浮动垃圾**，需预留空间，预留不足触发 `Concurrent Mode Failure` 退化成 Serial Old，停顿暴涨；③ **Mark-Sweep 产生碎片**，最终仍需 Full GC 整理。JDK 9 deprecated，**JDK 14 移除**。
**G1**：整堆切成 ~2048 个 Region（1~32MB，2 的幂），含 Eden/Survivor/Old/Humongous 四类；用 **Remembered Set + Card Table** 处理跨 Region 引用（避免整堆扫描），**SATB** 做并发标记；有 **Young GC** 与 **Mixed GC**（Young + 收益高的 Old Region）；按 `-XX:MaxGCPauseMillis`（默认 200ms）的可预测停顿模型选择回收集合。整体看是标记-整理，局部（Region 之间）是复制，因此**几乎无碎片**。JDK 9+ 默认收集器。
**更进一步的 ZGC**：染色指针 + 读屏障，全并发整理，停顿 < 10ms **且与堆大小无关**（JDK 15 生产可用）。

### Q7：双亲委派模型是什么？为什么要破坏它？

**答**：收到加载请求时，先检查 `findLoadedClass`，未加载则委派给父加载器（递归到 Bootstrap），父加载失败才自己 `findClass()`。**好处**：避免重复加载 + 防止核心 API（如 `java.util.ArrayList`）被替换（安全）。
**为什么不是强制的**：Bootstrap 加载的 SPI 接口（JDBC/JNDI/JAXP）需要加载 classpath 下的第三方实现，但 Bootstrap 无法反向委派给 AppClassLoader。解决方式是**线程上下文类加载器 TCCL**（`Thread.currentThread().getContextClassLoader()`），这是"破坏"双亲委派的典型场景。其他场景：OSGi 的网状委派、热部署换 ClassLoader 做版本隔离、JDK 9 模块化后层级变为 Bootstrap → Platform → App。
**方法职责**：`loadClass`（委派逻辑，不推荐重写）、`findClass`（推荐重写，放自定义加载逻辑）、`defineClass`（final，byte[] → Class）。

### Q8：类加载的七个阶段？哪些动作会触发初始化？

**答**：加载 → 验证 → 准备 → 解析 → 初始化 → 使用 → 卸载（验证/准备/解析统称连接）。
- **准备**：静态变量分配内存并赋**零值**；`static final` 编译期常量（有 ConstantValue 属性）此阶段就赋真值。
- **解析**：符号引用 → 直接引用，**不要求**在初始化前完成（支持运行时绑定）。
- **初始化**：执行 `<clinit>()`，父类先于子类，JVM 保证加锁线程安全。
**触发初始化的 6 种主动使用**：`new`/`getstatic`/`putstatic`/`invokestatic` 四条指令；反射调用；父类未初始化；main 类；`MethodHandle` 对应静态方法句柄；JDK 8 实现类初始化前初始化有 default 方法的接口。
**被动引用不触发**：子类访问父类静态字段（只初始化父类）、定义数组、访问编译期常量。
**三种获取 Class 的差异**：`Class.forName()` 会初始化；`ClassLoader.loadClass()` 不初始化；`X.class` 不初始化。

### Q9：volatile 能保证什么？DCL 单例为什么必须加 volatile？

**答**：volatile 提供两层语义：① **可见性**（写立即刷新到主存，读从主存取）；② **禁止指令重排序**（写前 StoreStore、写后 StoreLoad；读后 LoadLoad/LoadStore）。它**不保证复合操作的原子性**（`count++` 仍需 CAS 或锁）。
DCL 问题在于 `instance = new Singleton()` 不是原子操作：分配内存 → 初始化对象 → 赋值引用，其中后两步可能被重排序。线程 A 执行到"赋值引用但对象未初始化"时，线程 B 第一次检查 `instance != null` 直接返回一个**未构造完成**的对象。加 `volatile` 后禁止该重排序，问题消失（JDK 5 增强 JMM 后才真正可靠；更好的写法是**静态内部类**或**枚举**单例，利用类初始化的线程安全性）。

### Q10：happens-before 是什么？它和"时间先后"的区别？

**答**：happens-before 是 JMM 中保证多线程操作**可见性**的机制，也是对早期规范中模糊可见性概念的精确定义。8 条规则：程序顺序、监视器锁（解锁 hb 后续加锁）、volatile（写 hb 后续读）、线程启动、线程终止（join）、中断、对象终结、传递性。
**它不是简单的时间先后**：不仅保证执行顺序，更保证**内存读写的可见性**。仅凭时钟上的先后，并不能保证线程间交互可见（A 的写可能还停在写缓冲区/寄存器里）。JMM 底层靠**内存屏障**禁止特定重排序来实现这些规则。

### Q11：`String s = new String("Hello")` 创建几个对象？intern 在不同 JDK 版本有什么差异？

**答**：
- 池中已存在 "Hello"：**1 个**（堆上新建的 String 对象）。
- 池中不存在：**2 个**（运行时常量池/字符串池一个 + 堆上一个）。字面量 "Hello" 在**编译期**就写进 class 文件的 Constant Pool（`javap -v` 可见 `#21 = Utf8 Hello`），首次执行 `ldc` 指令时才在池中建立 String 对象。
**intern 的版本差异**：
- JDK 6：把首次遇到的实例**复制**到 PermGen，返回 PermGen 中的新引用；PermGen 空间有限且几乎不被 GC 照顾，大量 intern 易 OOM，不推荐。
- JDK 7+：常量池已在堆中，intern **不复制实例**，只在池中记录首次出现实例的引用。
**替代方案**：JDK 8u20+ 的 G1 字符串排重 `-XX:+UseStringDeduplication`，JVM 底层自动把相同内容的 String 指向同一份 byte[]，无需改代码。堆 Dump 统计表明平均 25% 对象是 String、其中约一半重复。
**JDK 9 Compact Strings**：`char[]` → `byte[] + coder`（LATIN1/UTF16），大幅节省拉丁语系字符串内存；代价是极端情况下最大字符串长度理论上减半。

### Q12：Java 泛型为什么是"伪泛型"？有哪些限制？PECS 是什么？

**答**：Java 泛型在**编译期**实现（类型检查与推断），字节码中不含泛型信息——这就是**类型擦除**，与 C++ 模板（运行时真实生成）本质不同。
擦除后：无界 `T` → `Object`，有界 `T extends X` → `X`；编译器插入 `checkcast`；为保持多态合成**桥方法**（如 `setSecond(Object)` 转调 `setSecond((Date))`）。
**限制**（全部源自擦除）：不能用基本类型参数；不能 `instanceof List<String>`；不能创建参数化类型数组（数组协变 + 擦除不安全）；不能 `new T()` / `T.class`；不能 `catch (T e)`（可 `throws T`）；static 成员不能引用类型参数。
**协变性**：数组**协变**（`String[]` 是 `Object[]` 子类），泛型**不可变**（`List<Object>` 与 `List<String>` 无父子关系）——若允许协变，`objs.add(1)` 就会把 Integer 放进 String 列表。
**PECS**：Producer extends（只往外读用 `? extends T`），Consumer super（只往里写用 `? super T`）。泛型信息可通过 class 文件的 `Signature` 属性用反射（`getGenericSuperclass` / `getGenericParameterTypes`）读出。

### Q13：JDK 动态代理与 cglib 的区别？Android 上有什么限制？

**答**：
- **JDK Proxy**：运行时生成实现**指定接口**的代理类（内部 `ProxyGenerator`，JDK 内部集成了 ASM），`InvocationHandler` 拦截。优点：零依赖、随 JDK 平滑升级、实现简单。缺点：必须实现接口，代理对象是 `$ProxyN` 而非目标类型。
- **cglib**：ASM 生成目标类的**子类**，可代理无接口类，性能高。缺点：不能代理 final 类/方法，字节码库需随 JDK 升级维护。
**Android 限制** `[补充]`：Android 支持 `java.lang.reflect.Proxy`，但**无法在运行时生成并加载 dex 字节码**（早期 ART 没有 `defineClass` 能力），因此 **cglib 在 Android 上不可用**；Retrofit 用 JDK Proxy 是可行的，但需关注接口方法数与注解解析开销。另外 Android 9（Pie）起限制反射调用非 SDK（`@hide`）接口；ART 上 `getDeclaredMethods()` 等反射调用会创建大量临时对象，务必缓存结果。

### Q14：Exception 和 Error 的区别？NoClassDefFoundError 与 ClassNotFoundException？

**答**：都继承 `Throwable`（Java 中只有 `Throwable` 实例可被 throw/catch）。
- **Error**：正常情况下不大可能出现，绝大多数导致程序/JVM 处于不可恢复状态（如 `OutOfMemoryError`、`StackOverflowError`、`NoClassDefFoundError`），**不便于也不需要捕获**。
- **Exception**：程序正常运行中可预料的意外，应被捕获处理。分 checked（编译期强制，设计意图是"可恢复"，如 `IOException`）与 unchecked（`RuntimeException` 及其子类，如 NPE，通常是可编码避免的逻辑错误）。
**关键区分**：
- `ClassNotFoundException`（checked Exception）：**加载期**在 classpath 找不到类，通常是类名写错或依赖缺失。
- `NoClassDefFoundError`（Error）：编译期有、运行期找不到。原因可能是静态初始化失败（`ExceptionInInitializerError`）、依赖 jar 冲突、**ProGuard/R8 误删类**、MultiDex 分包问题。
- `UnsatisfiedLinkError`：native 方法找不到本地实现（Android 上常见 `.so` 缺失或 ABI 不匹配）。
**性能提醒**：`try-catch` 会阻碍 JVM 优化，只包必要代码；每次实例化 Exception 都要做栈快照，非常重，不要用异常控制流程；服务变慢时统计最频繁的 Exception 是一条诊断线索。

### Q15：final、finally、finalize 三者区别？finally 一定会执行吗？

**答**：
- **final**：修饰类（不可继承，成员方法隐式 final）、方法（不可 override，private 方法隐式 final；**现代 JVM 不再靠它做内联优化**）、变量（引用不可再赋值；**final ≠ immutable**）。
- **finally**：保证重点代码执行（关闭连接、释放锁）。**四种情况不执行**：finally 块内自身抛异常；前面调用了 `System.exit()`；线程死亡；关闭 CPU。另外 **finally 中的 return 会覆盖** try/catch 的返回值，应避免在 finally 中 return。
- **finalize**：`Object` 的方法，JDK 9 起 deprecated。见 Q4。
正确实现 immutable：类 final + 字段 private final + 构造深拷贝 + getter 返回防御性拷贝。资源关闭优先 `try-with-resources`（`AutoCloseable`），自动处理 suppressed 异常。

### Q16：HashMap 底层结构？JDK 7 和 JDK 8 有什么关键差异？

**答**：JDK 8 是 `Node<K,V>[] table` **数组 + 链表 + 红黑树**。默认容量 16，负载因子 0.75，`TREEIFY_THRESHOLD=8`、`UNTREEIFY_THRESHOLD=6`、`MIN_TREEIFY_CAPACITY=64`。`hash()` 做 `(h = key.hashCode()) ^ (h >>> 16)` 高位扰动，寻址 `(n-1) & hash`（要求容量为 2 的幂）。
**为什么要树化**：不仅是性能，更是**安全**。恶意构造大量哈希冲突数据打向服务端，哈希表退化为 O(n) 链表，CPU 被打满 → **哈希碰撞拒绝服务攻击**。红黑树把最坏降到 O(log n)。
**JDK 7 → 8 的关键差异**：

| 变化 | JDK 7 | JDK 8 |
| --- | --- | --- |
| 冲突插入 | 头插（并发 resize 形成**环形链表** → 死循环、CPU 100%） | 尾插（修复死循环；并发仍会丢数据） |
| 结构 | 数组 + 链表 | 数组 + 链表 + 红黑树 |
| resize | 重算 `hash & (n-1)` | `(e.hash & oldCap)` 判断，原位或 `+oldCap`，免重算 |

**hashCode/equals 约定**：equals 相等 ⟹ hashCode 必相等；重写 equals 必重写 hashCode；hashCode 要保持一致性（对象作为 key 后状态不应改变哈希值）。

### Q17：ConcurrentHashMap 在 JDK 7 和 JDK 8 的实现差异？为什么 JDK 8 改用 synchronized？

**答**：
- **JDK 7**：`Segment[]`（继承 `ReentrantLock`）+ `HashEntry[]`，**分段锁**，并发度 = Segment 数（默认 16）；`HashEntry.value` 用 volatile 保证可见性，配合 `Unsafe` intrinsic 优化。
- **JDK 8**：结构向 HashMap 靠拢（`Node[]`），锁粒度细到**单个桶的头节点**；用 **CAS** 做无锁插入，冲突时 `synchronized(头节点)`；Segment 仅保留定义用于序列化兼容；初始化改为 **lazy-load** 降低启动开销；扩容时多线程**协助迁移**（`sizeCtl` 协调）；计数用 `CounterCell[]`（类 LongAdder）。
**为什么换成 synchronized**：锁粒度已降到桶级别，实际竞争概率很低，`synchronized` 的偏向锁/轻量级锁在此场景下成本低于 `ReentrantLock`，且节省 Lock 对象的内存；JDK 6 之后 synchronized 优化已相当成熟。

### Q18：ArrayList 的扩容机制？ArrayList/LinkedList/Vector 怎么选？

**答**：JDK 8+ ArrayList 用 `DEFAULTCAPACITY_EMPTY_ELEMENTDATA` **惰性初始化**（构造后数组为空，首次 `add` 才扩到 `DEFAULT_CAPACITY=10`）；之后 `grow()` 按 `oldCapacity + (oldCapacity >> 1)` 即 **1.5 倍**扩容，用 `Arrays.copyOf` 搬迁。若初始容量传 0，前几次扩容是 +1，第 5 次起才走 1.5 倍；超过 `MAX_ARRAY_SIZE` 时用 `hugeCapacity` 决定返回 `Integer.MAX_VALUE` 还是 `MAX_ARRAY_SIZE`。
`Vector` 是 **2 倍**扩容且方法 `synchronized`；`LinkedList` 是双向链表 `Node{prev,next,item}`，无需扩容。
**选型**：随机访问多 → `ArrayList`（O(1) get/set）；中间插入删除多 → `LinkedList`（已知节点位置时 O(1)）；并发读多写少 → `CopyOnWriteArrayList`；并发读写都多 → 用 `ConcurrentHashMap`/阻塞队列/`Collections.synchronizedList` + 外部同步遍历。
**fail-fast**：`modCount` 与迭代器 `expectedModCount` 不一致抛 `ConcurrentModificationException`，是**尽力而为**的检测，不能当并发控制用。

### Q19：Android 的 ART/Dalvik 与标准 JVM 有什么本质区别？

**答**：

| 维度 | HotSpot JVM | Dalvik | ART |
| --- | --- | --- | --- |
| 指令集 | **栈式**（零地址，可移植，指令多） | **寄存器式**（指令少、快） | 寄存器式（同一套 DEX） |
| 输入 | `.class` / jar | `.dex`（多 class 合并、共享常量池，体积小） | `.dex` → `.oat`(ELF) + `.vdex` + `.art` |
| 编译 | 解释 + 分层 JIT（C1/C2） | 解释 + trace JIT（2.2+） | 安装期 AOT（dex2oat）+ JIT + **profile-guided AOT**（7.0+） |
| 类元数据 | Metaspace（本地内存） | 无对应概念 | image space / linear alloc |
| GC | G1（默认）、ZGC、Parallel；分代 | 并发 Mark-Sweep，无分代，碎片严重 | **CC 并发复制**（8.0+）、**Generational CC**（10+） |
| 内存不足 | 抛 `OutOfMemoryError`，进程可捕获 | **LMK 杀进程**（内核层，无 swap 兜底） | LMK + `OutOfMemoryError` |
| 类加载器 | Bootstrap(C++) / Ext / App | — | BootClassLoader(Java) → PathClassLoader / DexClassLoader（`dexElements`） |

**移动端三大实际影响**：
1. 一次前台 GC 停顿若超过几 ms 就可能突破 16.6ms 帧预算 → **高频回调中禁止分配对象**。
2. 内存压力表现为 **LMK 杀进程** 而非优雅降级；`android:largeHeap` 抬高上限但增加被杀概率，是最后手段。
3. **Bitmap 像素**：Android 3.0~7.x 在 Java 堆（直接放大 GC 压力和 OOM 风险），**8.0+ 移到 native heap**（不触发 Java GC，但仍计入进程总内存，会被 LMK 计入）。
**热修复/插件化的理论根基**：`BaseDexClassLoader` 的 `DexPathList.dexElements` 数组前插补丁 dex（先命中先加载）；插件化给每个插件独立 `DexClassLoader` 实现命名空间隔离（类 = 全限定名 + 类加载器）。

### Q20：后台服务"明显变慢"，你的诊断思路是什么？

**答**：分五步闭环。
1. **定义问题**：突然变慢还是长时间运行后变慢？是否可复现？"慢"是响应延迟变长还是吞吐下降？是自身问题还是被同机其他服务影响？
2. **系统层**（自上而下）：`top` 看负载、`vmstat` 看上下文切换、`free` 看内存、`iostat` 看 IO。
3. **JVM 层**：先看应用错误日志；用 **JFR** 监控是否大量出现某类异常；看 **GC 日志**是否有 Full GC 或 Minor GC 时间变长；`jstat -gcutil` 看各代占用与 GC 频率；`jstack` 查死锁/线程阻塞；必要时 `jmap -dump` + **MAT** 看泄漏对象到 GC Roots 的引用链。
4. **代码层**：生产环境慎用 Profiling（有侵入性），可在预发/灰度用 `async-profiler` 做 CPU/alloc 火焰图 `[补充]`。
5. **修复并验证**：改完对比压测数据，确认达成目标，否则回到第 3 步。
两条方法论：**自上而下**（应用 → 模块 → 技术细节，最常见）与**自下而上**（CPU Cache-Miss 级别，专业性能工程师使用）。
**容易被忽略的一条**：高频抛异常会导致吞吐下降——`Throwable` 构造要做栈快照，成本很高。

### Q21：GC 调优的量化指标与常用参数？

**答**：
**健康参考值** `[补充]`：GC 吞吐 > 95%（GC 时间占比 < 5%）；长运行服务 Full GC 理想为 0 次/天；Young GC 通常 < 50ms，G1 可用 `-XX:MaxGCPauseMillis` 设目标；Young GC 应回收 70%~90%；关注**分配速率**、**晋升速率**、**存活数据量**（存活数据持续上涨 = 泄漏信号）。
**常用参数**：
```bash
-Xms2g -Xmx2g                       # 建议设成一样，避免堆自动扩展抖动
-Xmn512m -XX:SurvivorRatio=8 -XX:NewRatio=2
-Xss1m                              # 线程栈：越大递归能力越强，但线程总数越少
-XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m
-XX:MaxDirectMemorySize=256m -XX:NativeMemoryTracking=detail
-XX:+UseG1GC -XX:MaxGCPauseMillis=200
-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=./
-Xlog:gc*:file=gc.log:time,uptime:filecount=5     # JDK 9+ 统一日志
-XX:+PrintGCDetails -XX:+PrintGCDateStamps        # JDK 8
```
**首选建议**：**尽量升级到较新 JDK**（JDK 9+ 的 G1 改进、JDK 11+ 的 ZGC 往往比调参收益更大）；紧跟 G1 的变更，很多旧参数已废弃；JDK 9 起 GC 日志改用 `-Xlog` 统一框架，`PrintGCDetails`/`PrintReferenceGC` 等已不存在。

---

## 面试追问补充：01-JVM与Java核心

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：01-JVM与Java核心 的核心抽象是什么，边界在哪里？**  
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

