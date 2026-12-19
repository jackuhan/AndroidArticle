# Java 并发、线程与线程池


## 相关文档

- [[01-JVM与Java核心]]
- [[03-Kotlin与协程]]
- [[20-Kotlin语言本体与Java互操作]]
- [[06-Handler与消息机制]]
- [[09-性能优化全栈]]

---

> 面向资深 Android 工程师的深度提炼。原则：凡是面试能问到"源码级"的地方，都给到源码、图、量化指标和取舍。源文档未覆盖但属于业界公认正确的补充内容，统一标注 `[补充]`。

---

## 0 全景：并发的三个根因与三条解决路径

并发 Bug 的源头只有三个，所有同步机制都是在补齐这三条：

| 根因 | 产生位置 | 后果 | Java 侧解法 |
| --- | --- | --- | --- |
| 可见性 | CPU 多级缓存 + 写缓冲区，线程读到的可能是旧副本 | 读到脏值、死循环 | volatile、synchronized、Lock 的释放-获取语义 |
| 原子性 | 读改写被线程调度切断（如 `count++`） | 计数丢失、状态错乱 | CAS / AtomicXxx、锁 |
| 有序性 | 编译器重排序、指令级并行重排序、内存系统重排序 | 对象"半成品"被发布（DCL 失效） | volatile 内存屏障、happens-before |

整张知识地图（背诵版）：

```
                +------------------ Thread / Runnable / Callable ------------------+
                |                                                                 |
                v                                                                 v
  [JMM 规范层]  happens-before / as-if-serial / 内存屏障        [工具层] Executor + Future + CompletionService
                |                                                                 ^
                v                                                                 |
  [关键字层]    volatile  final  synchronized  --(Mark Word / Monitor / monitorenter)--> 锁升级
                |                                                                 |
                v                                                                 |
  [AQS 层]      state(int) + CLH 双向队列 + ConditonObject  <-- ReentrantLock / Semaphore / CountDownLatch / Worker
                |                                                                 |
                v                                                                 |
  [容器层]      ConcurrentHashMap  ConcurrentLinkedQueue  BlockingQueue  CopyOnWriteArrayList
                |
                v
  [隔离层]      ThreadLocal -> Thread.threadLocals(ThreadLocalMap) -> 弱引用 key -> 泄漏
```

**三个必须背下来的数字/事实**：

1. `count++` 即使只有一百万次并发累加，也可能因为线程创建与上下文切换开销而慢于串行（实测：count=10000 时并发 16ms vs 串行 0ms；count=10000000 时并发 16ms vs 串行 31ms）。
2. 时间片通常是**几十毫秒**；一次上下文切换通过"保存现场 -> 再次加载"完成，用 `vmstat` 测次数、`Lmbench3` 测时长。
3. 64 位机器上，JDK5 之前 JMM 允许把 64 位 `long/double` 的**写**拆成两个 32 位写；JSR-133 之后读一定原子，**写仍允许拆分**（除非 volatile），但主流 64 位 HotSpot 实际是原子的 `[补充]`。

---

## 1 JMM：Java 内存模型

### 1.1 JMM 的抽象结构（图）

JMM 不是真实存在的内存划分，而是一组**规范**（最新为 JSR-133）。它规定：线程不能直接在主内存改共享变量，必须经本地内存副本。

```
        Thread A                              Thread B
   +---------------+                     +---------------+
   |  Local Memory |                     |  Local Memory |   <- 抽象概念：缓存/写缓冲/寄存器/编译器优化
   |  (share copy) |                     |  (share copy) |
   +-------+-------+                     +-------+-------+
           ^                                     ^
           |  read / load                        |  read / load
           |  store / write                      |  store / write
           v                                     v
   +---------------------------------------------------------------+
   |                        Main Memory (Heap)                     |
   |       实例域 / 静态域 / 数组元素  （共享变量）                 |
   +---------------------------------------------------------------+

   关键：A、B 通信必须绕一圈主内存；
        局部变量、方法参数、异常处理器参数不共享，不受 JMM 影响。
```

要点：

- Java 采用**共享内存**并发模型（另一种是消息传递）。
- JMM 通过控制主内存与本地内存的交互提供可见性保证。
- JMM 允许在临界区**内部**重排序，但不允许临界区代码**溢出**到临界区外。

### 1.2 三类重排序与四类内存屏障

重排序来源：编译器优化重排序、指令级并行重排序、内存系统重排序。前两者靠禁止规则约束，处理器级靠**插入内存屏障**约束。

JMM 四类屏障：

| 屏障类型 | 示例 | 语义 |
| --- | --- | --- |
| LoadLoad | Load1; LoadLoad; Load2 | Load1 装载先于 Load2 及后续所有装载 |
| StoreStore | Store1; StoreStore; Store2 | Store1 刷新到主存先于 Store2 及后续存储 |
| LoadStore | Load1; LoadStore; Store2 | Load1 装载先于 Store2 刷新主存 |
| StoreLoad | Store1; StoreLoad; Load2 | Store1 对其他处理器可见先于 Load2 装载；**全能屏障，开销最大** |

处理器允许的重排序（越松越多）：

| 处理器 | Load-Load | Load-Store | Store-Store | Store-Load | 数据依赖 |
| --- | --- | --- | --- | --- | --- |
| sparc-TSO | N | N | N | Y | N |
| x86 | N | N | N | Y | N |
| ia64 | Y | Y | Y | Y | N |
| PowerPC | Y | Y | Y | Y | N |

结论：**任何处理器都不对存在数据依赖的指令重排序**；x86 只有 Store-Load 会重排，所以 JDK 在 x86 上 volatile 写实际只需一条 StoreLoad（`lock addl $0x0,(%rsp)`）`[补充]`。

### 1.3 happens-before：JMM 的核心概念

定义要点（背这两句足以碾压面试官）：

- 若 A happens-before B，**A 的执行结果对 B 可见**，且 A 排在 B 之前 —— 这是对**程序员的承诺**。
- 但 A **不必真的在 B 之前执行**；只要重排后结果与按 hb 顺序执行一致，重排就合法 —— 这是对**编译器/处理器的松绑**。

八条常用规则（前四条为核心，其余同样会考）：

| 规则 | 内容 |
| --- | --- |
| 程序顺序规则 | 一个线程内每个操作 hb 于其后续任意操作 |
| 监视器锁规则 | 对一个锁的解锁 hb 于随后对这个锁的加锁 |
| volatile 变量规则 | 对一个 volatile 域的写 hb 于任意后续对这个域的读 |
| 传递性 | A hb B，B hb C => A hb C |
| start 规则 | 线程 A 中 `ThreadB.start()` hb 于线程 B 中任意操作 |
| join 规则 | 线程 B 中任意操作 hb 于线程 A 从 `ThreadB.join()` 成功返回 |
| 线程中断规则 | 对线程 `interrupt()` 的调用 hb 于被中断线程检测到中断 `[补充]` |
| 对象终结规则 | 对象构造函数结束 hb 于 `finalize()` 开始 `[补充]` |

**为什么 hb 与 as-if-serial 是一回事**：as-if-serial 保证单线程结果不变，hb 保证正确同步的多线程结果不变。JMM 的基本原则一句话 —— *只要不改变程序执行结果，编译器和处理器怎么优化都可以*。

### 1.4 顺序一致性：理论参考模型

| 对比项 | 顺序一致性模型 | JMM |
| --- | --- | --- |
| 单线程内顺序 | 严格按程序顺序 | 不保证（允许重排） |
| 全局操作顺序 | 所有线程看到同一份全序 | 不保证 |
| 64 位 long/double 写原子性 | 保证 | 不保证（末尾 SuTR / Synchronization Order 才保证） |
| 每次操作是否立刻全局可见 | 是（原子且立即可见） | 否 |

只有**正确同步**（正确使用 volatile / synchronized / final）的程序，JMM 才保证其执行结果具有顺序一致性；未同步程序 JMM 只保证"读到的值要么是某线程写入的、要么是初始值"，不会无中生有。

---

## 2 volatile：轻量级的同步

### 2.1 volatile 的语义

把单个 volatile 的读/写看成"用同一把锁对这个读/写做同步"，等价于：

```java
class VolatileFeatureExample2 {
    long v1 = 0L;
    public synchronized void set(long l) { v1 = l; }   // volatile 写 == 锁释放语义
    public synchronized long get() { return v1; }      // volatile 读 == 锁获取语义
    public void getAndIncrement() {
        long temp = get(); temp += 1L; set(temp);       // 复合操作：仍然非原子！
    }
}
```

三条铁律：

1. **可见性**：对 volatile 的读总能看到任意线程最后的写入。
2. **单个读/写原子性**：即使是 64 位 long/double，volatile 读写也原子。
3. **复合操作不原子**：`v1++` 由"读-改-写"三步组成，仍然需要锁或 Atomic。

CPU 层实现（x86 汇编证据）：对 volatile 写会多出一条 `lock addl $0x0,(%esp)`，lock 前缀做两件事 —— 将当前处理器缓存行**写回系统内存**，且使其他 CPU 中缓存该地址的**缓存行失效**；同时它具备内存屏障效果。

### 2.2 内存语义实现：屏障插入规则

JMM 禁止的重排序表（NO = 禁止）：

| 第一个操作 \ 第二个操作 | 普通读写 | volatile 读 | volatile 写 |
| --- | --- | --- | --- |
| 普通读写 | | | NO |
| volatile 读 | NO | NO | NO |
| volatile 写 | | NO | NO |

保守策略（JMM 先保正确，再追效率）：

```
   普通读/写                    普通读/写
       |                            ^
       v                            |
  [Volatile 写]  --StoreStore--> [Volatile 写] --StoreLoad--> 后续任意访存
       ^                            ^
  StoreStore 插在 volatile 写之前    StoreLoad 插在 volatile 写之后

  [Volatile 读] --LoadLoad--> 后续普通读
       |
  LoadStore 插在 volatile 读之后，禁止 volatile 读与普通写重排
```

注意 volatile 读要去接收别的线程的最新写入，所以**读操作本身之后**要加 LoadLoad + LoadStore；volatile 写要把值立刻推摊出去，所以**写之前**要 StoreStore、**写之后**要 StoreLoad。

### 2.3 JSR-133 为什么要增强 volatile

优化之前的旧模型：允许 volatile 变量与**普通变量**重排序，于是：

```java
class VolatileExample {
    int a = 0;
    boolean flag = false;    // 旧模型下即使 flag 是 volatile，也可能出错
    public void writer() { a = 1; flag = true; }
    public void reader() { if (flag) { int i = a; } }
}
```

因为 1 与 2 无数据依赖，编译器可把 2 排到 1 之前，B 线程看到 flag=true 时 a 可能仍是 0。JSR-133 的修复：**严格限制 volatile 与普通变量的重排序**，使 volatile 的写-读具有和锁释放-获取相同的内存语义。

### 2.4 volatile 适用场景与对比

适用场景：

- 单线程写、多线程读（状态标志、配置热更新、双重检查单例）。
- 作为"发布"手段：写完 volatile flag，保证此前的所有普通写对其后读 flag 的线程可见。
- **不适合**：写值依赖变量自身当前值（`v = v + 1`）、依赖其他不变量的复合条件。

三剑客对比（高频必背）：

| 维度 | volatile | synchronized | ReentrantLock |
| --- | --- | --- | --- |
| 本质 | 变量修饰符，CPU 指令级（lock 前缀 + 屏障） | JVM 关键字，Monitor（monitor enter/exit） | JDK 层 API，AQS + CAS + park/unpark |
| 原子性 | 仅单读/写原子，复合不保证 | 保证 | 保证 |
| 可见性 | 保证 | 保证 | 保证 |
| 有序性 | 保证（禁止特定重排） | 保证 | 保证 |
| 阻塞 | 不会 | 会（BLOCKED） | 会（WAITING，因为走 LockSupport.park） |
| 可重入 | 不涉及 | 可重入 | 可重入 |
| 可中断/可超时 | 不涉及 | 不支持（阻塞时中断标记只置位不解阻塞） | 支持 `lockInterruptibly()` / `tryLock(timeout)` |
| 公平性 | 不涉及 | 非公平 | 可选公平/非公平 |
| 自动释放 | 不持有锁 | 异常自动释放 | **必须 finally 手动 unlock** |
| 性能量级 | 约普通读；写约慢一个数量级 `[补充]` | 优化后与 Lock 接近 | 高争用下优于 synchronized `[补充]` |

### 2.5 经典落地：双重检查锁定（DCL）为什么必须 volatile

`sInstance = new Singleton()` 实际三步，JIT/CPU 允许 2 与 3 重排：

```
1. memory = allocate();       // 分配对象内存空间
2. ctorInstance(memory);      // 初始化对象
3. instance = memory;         // 发布引用（可能被重排到 2 之前！）

   时序事故：
     t1: A 执行 1
     t2: A 执行 3  -> instance != null（但对象未初始化）
     t3: B 判断 instance != null，直接访问 -> NPE / 半成品对象
     t4: A 执行 2
```

修复一：**volatile 禁止 2 与 3 重排序**（同时也保证发布对所有线程可见）。

```java
public final class SafeDCLSingleton {
    private static volatile SafeDCLSingleton sInstance;
    private SafeDCLSingleton() {}
    public static SafeDCLSingleton getInstance() {
        if (sInstance == null) {                     // 第一次检查：避免每次都加锁
            synchronized (SafeDCLSingleton.class) {
                if (sInstance == null) {             // 第二次检查：避免重复创建
                    sInstance = new SafeDCLSingleton();
                }
            }
        }
        return sInstance;
    }
}
```

修复二：**基于类初始化**（Holder 惯用法）。JVM 在类初始化阶段会获取唯一的初始化锁 LC，天然同步；且静态内部类 holder 在被首次主动使用时才初始化，兼顾了懒加载。

```java
public final class HolderSingleton {
    private HolderSingleton() {}
    public static HolderSingleton getInstance() { return Holder.INSTANCE; }
    private static class Holder {
        private static final HolderSingleton INSTANCE = new HolderSingleton();
    }
}
```

权衡：DCL + volatile 可用于**实例字段**的延迟初始化，但有每次访问都要读 volatile 的成本；Holder 只能用于静态字段，但更简洁。**大多数时候，正常初始化优于延迟初始化**。

---

## 3 原子操作与 CAS

### 3.1 处理器怎么做到原子

两个机制，成本递减：

| 机制 | 做法 | 代价 | 适用 |
| --- | --- | --- | --- |
| 总线锁定 | 在总线上声言 `LOCK#`，锁住 CPU 与内存通信 | 期间其他处理器连别的内存地址也不能访问，极重 | 跨多个缓存行、跨页表的访问 |
| 缓存锁定 | 锁缓存行，利用缓存一致性（MESI）让其他 CPU 的该行失效 | 只影响同一缓存行 | 操作数可被缓存在处理器内部缓存中 |

相关术语必须能顺口解释：

- **缓存行**：缓存最小单位（x86 典型 64 字节），伪共享（False Sharing）的根因。
- **内存顺序冲突**：多 CPU 改同一缓存行的不同部分导致互相作废，CPU 必须清空流水线。
- **CPU 流水线**：指令执行拆多步并行，避免停顿时compiler/CPU会选择重排序。

Java 侧基本事实：**除 long/double 外的基本类型简单操作（赋值、return）都是原子的**；`a += b`、`a++` 均不是。

### 3.2 CAS 源码：Unsafe -> CPU cmpxchg

```java
// java.util.concurrent.atomic.AtomicInteger
public final int getAndSet(int newValue) {
    return unsafe.getAndSetInt(this, valueOffset, newValue);
}

// sun.misc.Unsafe
public final int getAndSetInt(Object o, long offset, int newValue) {
    int v;
    do {
        v = this.getIntVolatile(o, offset);                       // volatile 语义读
    } while (!this.compareAndSwapInt(o, offset, v, newValue));    // CAS Try-Loop
    return v;
}
public final native boolean compareAndSwapInt(Object o, long offset, int expected, int x);
```

- x86 上最终落到 `cmpxchg` 指令（带 `lock` 前缀时保证原子）`[补充]`。
- Try-Loop 这种"假设无冲突去做，冲突就重试"的做法，本质就是**乐观锁 / lock-free / wait-free**。

### 3.3 CAS 三大问题

| 问题 | 表现 | 解法 |
| --- | --- | --- |
| ABA | V 从 A 被改到 B 又改回 A，CAS 误以为没变过 | `AtomicStampedReference`（版本戳）、`AtomicMarkableReference`（布尔标记） |
| 自旋时间长 | 高争用下大量空转，CPU 飙高 | `pause` 指令减功耗；限制自旋次数；**高争用场景直接用锁**（见下表） |
| 只能原子一个共享变量 | 无法同时对多个变量做 CAS | 封装成对象用 `AtomicReference`，或加锁 |

阻塞 vs 非阻塞吞吐分界：

| 争用强度 | 谁更优 | 原因 |
| --- | --- | --- |
| 轻到中度 | 非阻塞（CAS） | 多数 CAS 首次就成功，失败也不涉及挂起/切换 |
| 高度争用 | 阻塞（锁） | 阻塞线程停止争用、耐心等待，避免"大家一起空转把带宽烧光" |

非阻塞算法的四个额外收益：更细粒度同步、失败线程可立即重试、更低延迟更高吞吐、天然免疫死锁与优先级反转。

### 3.4 高并发计数的正确选择 `[补充]`

| 类 | 机制 | 适用 | 陷阱 |
| --- | --- | --- | --- |
| `AtomicInteger` | 单一 value 上 CAS | 低中争用 | 高争用下大量重试失败，`LongAdder` 可替代（分片 cell，sum 时不保证强一致快照） |
| `LongAdder` | base + Cell[] 分段累加 | 高频计数统计（QPS、命中数） | `sum()` 非原子快照；`reset()` 只能在无并发更新时用 |
| `LongAccumulator` | 自定义二元运算 + 分段 | 取 max/min 等自定义聚合 | |

---
## 4 synchronized 与锁升级（含 Mark Word 全演变）

### 4.1 从字节码到 Monitor

- 代码块同步：`monitorenter` 插在代码块开始，`monitorexit` 插在方法正常结束处**和**异常路径（必须有两条 exit，靠异常表保证配对）。
- 方法同步：靠常量池里的 `ACC_SYNCHRONIZED` 标志，JVM 调用方法时隐式获取 monitor `[补充]`。
- 锁的载体是对象：锁存在**对象头**里；`synchronized` 修饰成员方法锁 this、静态方法锁 Class 对象、代码块锁括号里的对象。

```
  javap -p -c 输出（示意）：
     3: monitorenter
     4: aload_1
     5: monitorexit          <- 正常路径
     6: goto          14
     9: astore_2
    10: aload_2
    11: monitorexit          <- 异常路径（Exception table 覆盖 4~6 -> 9）
```

### 4.2 Java 对象头的布局（32 位 / 64 位）

对象头 = `Mark Word` + `Class Metadata Address`（+ `Array Length`，仅数组）。非数组对象 2 字宽，数组 3 字宽。

以 32 位 HotSpot 的 Mark Word 为例（64 位整体结构相同，只是字段更长）：

```
  无锁状态（Normal）
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                 identity_hashcode:25                 |age:4|001|
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
                                                           ^^^ bias=False, lock=01

  偏向锁（Biased / bias=1, lock=01）
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |      thread:23      |      epoch:2       | unused:1|age:4|1 01|
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+

  轻量级锁（Lightweight Locked, lock=00）
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                 ptr_to_lock_record_in_stack:30            | 00|
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+

  重量级锁（Inflated / Heavyweight, lock=10）
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                 ptr_to_monitor_object:30                   | 10|
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+

  GC 标记（Marked, lock=11）
   |                            CMS 标记字段                     | 11|
```

关键点：Mark Word 是**复用字段** —— 同一段 bit 在不同锁状态下含义不同。这也解释了"hashCode() 与偏向锁互斥"：一旦计算过 identity hashcode，该对象就无法再进入偏向状态 `[补充]`。

### 4.3 锁升级全流程（JDK 6 及以后）

```
                      线程 T1 首次进入同步块
                              |
                              v
              +---------- 无锁 (001) -----------+
                              |
                 CAS 把 threadId 写入 Mark Word 成功
                              v
              +---------- 偏向锁 (101) ---------+   同一线程再次进入：只比对 threadId，
                              |                      连 CAS 都不用，零同步成本
                出现第二个线程竞争，检查持有者是否存活
                              |
                    安全点上撤销偏向（STW-ish）: DSB -> 退到 "无锁 + 不可偏向" 或 "轻量"
                              v
              +-------- 轻量级锁 (00) ----------+
                              |                   CAS 把 Mark Word 复制到栈帧 Lock Record 中，
                              |                   并把 Mark Word 替换为指向 Lock Record 的指针
                       自旋若干次仍失败
                       (JDK6 自适应自旋：按上次成功率/持有者状态决定次数或是否挂起)
                              v
              +-------- 重量级锁 (10) ----------+  -> mark word 指向 ObjectMonitor，
                              |                    线程进入 ObjectMonitor 的 cxq/EntryList，
                                                   线程 park，发生用户态<->内核态切换
```

四态对比表：

| 锁状态 | Mark Word 存什么 | 加锁成本 | 适用场景 | 是否涉及内核态 |
| --- | --- | --- | --- | --- |
| 无锁 | hashcode + age + 001 | - | 无竞争 | 否 |
| 偏向锁 | threadId + epoch + 101 | 几个 CPU 指令（首次一次 CAS，之后只有一次比较） | **只有一个线程**反复进同一把锁 | 否 |
| 轻量级锁 | 指向栈帧 Lock Record 的指针 | 一次 CAS + 可能自旋 | 多线程交替执行、**无真正并行竞争**（临界区极短） | 否 |
| 重量级锁 | 指向 ObjectMonitor 的指针 | park/unpark + 队列，最重 | 真实高并发竞争、临界区耗时 | **是**（两次状态切换） |

必考追问：

- **锁能不能降级？** 教科书常说不能，但 HotSpot 在 GC 安全点上的确有"去重（deflate）/批量重偏向"逻辑；严格意义上"降级一般不可用"，HotSpot 主要支持在特定场景下把 Monitor 降级回轻量。
- **偏向锁被废弃了吗？** JDK 15 起默认关闭偏向锁（`-XX:+UseBiasedLocking` 也失效），JDK 18 后移除了相关代码 `[补充]`。面试回答："该机制在 JDK15+ 已默认禁用，因为现代应用多线程竞争普遍，撤销偏向带来的安全点成本大于收益。"
- **JIT 的三把刀（逃逸分析）**：锁消除（锁对象不逃逸出线程，直接去掉）、锁粗化（连续相邻同步块合并一次加解锁）、标量替换 `[补充]`。Android ART 同样有逃逸分析与 JIT/AOT 的同步省略 `[补充]`。
- 三个铁律：**不要锁 String / Integer / Boolean 常量**（常量池共享导致跨模块互相 block）、不要锁会被 `-XX` 之外修改引用的对象、不要把锁对象暴露给外部。

### 4.4 Monitor 的内部结构 `[补充]`

`ObjectMonitor`（HotSpot C++）大致包含：

```
  ObjectMonitor
    _owner       当前持有线程
    _recursions  重入次数
    _cxq         竞争失败者 CAS 压入的 LIFO 单向链表（后续会被批量搬入 EntryList）
    _EntryList   等待获取锁的双向链表（BLOCKED）
    _WaitSet     调用 wait() 后休眠的线程集合（WAITING）
    _count
```

进入 `wait()` 的线程进 WaitSet，`notify()` 会把线程从 WaitSet 搬到 EntryList/Cxq 让其**重新**抢 monitor —— 这就是为什么 `notify()` 后线程仍须等到同步块退出才真正运行。

---

## 5 AQS：整个 JUC 的地基

### 5.1 AQS 是什么

`AbstractQueuedSynchronizer`：用一个 `volatile int state` 表示**同步状态**，用一个 FIFO 的 CLH 变体**双向队列**管理获取失败的线程。它是模板方法模式的典范：使用者继承 AQS 并实现 hook，框架负责排队/阻塞/唤醒。

三类可重写 hook：

| 方法 | 模式 | 语义 |
| --- | --- | --- |
| `tryAcquire(int)` / `tryRelease(int)` | 独占 | 用 `compareAndSetState` 获取/释放，成功返回 true |
| `tryAcquireShared(int)` / `tryReleaseShared(int)` | 共享 | 返回值 >= 0 表示获取成功 |
| `isHeldExclusively()` | - | 是否被当前线程独占（Condition 用） |

三个必须记住的状态访问原语：`getState()`、`setState(int)`、`compareAndSetState(int, int)`。

框架提供的模板方法：

| 类别 | 方法 |
| --- | --- |
| 独占获取/释放 | `acquire`、`acquireInterruptibly`、`tryAcquireNanos`、`release` |
| 共享获取/释放 | `acquireShared`、`acquireSharedInterruptibly`、`tryAcquireSharedNanos`、`releaseShared` |
| 队列查询 | `getQueuedThreads()`、`hasQueuedThreads()`、`hasQueuedPredecessors()` |

### 5.2 CLH 队列结构（图）

```
                          head                                          tail
                            |                                             |
                            v                                             v
                    +---------------+   prev  +---------------+   prev  +---------------+
     (dummy 头节点) |  thread=null  | <------ |    Node B     | <------ |    Node C     |
     已获锁/哨兵     | waitStatus    | ------> | waitStatus=-1 | ------> | waitStatus=0  |
                    +---------------+   next  +---------------+   next  +---------------+
                          ^                         ^                         ^
                          |                         |                         |
                  (成功获取同步状态后           新线程获取失败时 addWaiter 入队
                   setHead 把它踢出)
```

Node 的五个核心字段（拿来构成 node 语义六要素）：

| 字段 | 作用 |
| --- | --- |
| `int waitStatus` | 见下表 |
| `Node prev` | 前驱 |
| `Node next` | 后继 |
| `Node nextWaiter` | Condition 等待队列的后继；同时兼职标记 SHARED/EXCLUSIVE 模式 |
| `Thread thread` | 排队线程 |

waitStatus 取值：

| 值 | 常量 | 含义 |
| --- | --- | --- |
| 1 | CANCELLED | 获取超时/被中断，节点作废，不再参与调度 |
| -1 | SIGNAL | 后继节点在等我释放或取消，**我出队前必须 unpark 它** |
| -2 | CONDITION | 节点在 Condition 等待队列中 |
| -3 | PROPAGATE | 共享模式下唤醒需要向后传播 |
| 0 | - | 初始/中间态 |

### 5.3 acquire：独占获取的源码主线

```java
// 1. 入口
public final void acquire(int arg) {
    if (!tryAcquire(arg) && acquireQueued(addWaiter(Node.EXCLUSIVE), arg))
        selfInterrupt();          // 注意：不响应中断地获取，只是最后补上中断标记
}

// 2. 快速入队：先试一次 CAS 挂尾，失败再进 enq 死循环
private Node addWaiter(Node mode) {
    Node node = new Node(Thread.currentThread(), mode);
    Node pred = tail;
    if (pred != null) {
        node.prev = pred;
        if (compareAndSetTail(pred, node)) { pred.next = node; return node; }
    }
    enq(node);
    return node;
}
private Node enq(final Node node) {
    for (;;) {
        Node t = tail;
        if (t == null) {                      // 队列为空 -> 造一个 dummy head
            if (compareAndSetHead(new Node())) tail = head;
        } else {
            node.prev = t;
            if (compareAndSetTail(t, node)) { t.next = node; return t; }
        }
    }
}

// 3. 排队的线程在自旋里反复尝试，失败则 park
final boolean acquireQueued(final Node node, int arg) {
    boolean failed = true;
    try {
        boolean interrupted = false;
        for (;;) {
            final Node p = node.predecessor();
            if (p == head && tryAcquire(arg)) {   // 只有 head 的后继才有权 tryAcquire -> FIFO
                setHead(node);
                p.next = null;                    // help GC
                failed = false;
                return interrupted;
            }
            if (shouldParkAfterFailedAcquire(p, node) && parkAndCheckInterrupt())
                interrupted = true;
        }
    } finally {
        if (failed) cancelAcquire(node);          // 取消：跳过 CANCELLED 前驱，重连 next
    }
}
```

为什么"只有前驱是 head 才能 tryAcquire"：① head 是已持有同步状态的节点，释放时会唤醒后继；② 保证 FIFO 公平性。

释放主线：

```java
public final boolean release(int arg) {
    if (tryRelease(arg)) {
        Node h = head;
        if (h != null && h.waitStatus != 0)
            unparkSuccessor(h);     // 从 tail 往前找到 h 之后最靠前的非 CANCELLED 节点并 unpark
        return true;
    }
    return false;
}
```

### 5.4 acquire 全流程（图）

```
  [调用 acquire(arg)]
        |
        v
  tryAcquire(arg) 成功？ --是--> 直接返回，继续执行临界区
        | 否
        v
  addWaiter(EXCLUSIVE) 构造 Node 并 CAS 入队尾
        |
        v
  acquireQueued 死循环:
        +--> 前驱是 head 且 tryAcquire 成功？ --是--> setHead(自己)，原 head 出队，返回
        |                                        |
        |                                       否
        |                                        v
        +---- shouldParkAfterFailedAcquire(p, node)
                - 前驱 waitStatus == SIGNAL -> 返回 true，可安全 park
                - 前驱已 CANCELLED          -> 向前跳过作废节点
                - 前驱为 0 / PROPAGATE      -> CAS 改成 SIGNAL，再转一圈
                |
                v
          LockSupport.park(this) -> 线程 WAITING
                |
          持有者 release -> unparkSuccessor -> 回到循环开头重试
```

### 5.5 独占 vs 共享 vs 超时

| 维度 | 独占 acquire | 共享 acquireShared | 超时 tryAcquireNanos |
| --- | --- | --- | --- |
| 同时获得线程数 | 1 | N（`tryAcquireShared >= 0`） | 1 |
| 成功后的传播 | 无需 | 需 `setHeadAndPropagate` 向后扩散唤醒 | 无需 |
| 释放是否要 CAS | 独占侧释放不需要（只有持有者能释放） | **必须** CAS（可能多线程同时释放） | - |
| 中断 | acquire 不响应（`selfInterrupt` 补标记） | 同理 | `tryAcquireNanos` 抛 `InterruptedException` |
| 超时门槛 | - | - | 剩余时间 < `spinForTimeoutThreshold`(1000ns) 时不 park，改为自旋以保证精度 |

### 5.6 ReentrantLock：公平 vs 非公平

重入两问及实现：

```java
// 非公平：只要 CAS 成功就插队成功
final boolean nonfairTryAcquire(int acquires) {
    final Thread current = Thread.currentThread();
    int c = getState();
    if (c == 0) {
        if (compareAndSetState(0, acquires)) {          // 不排队，直接抢
            setExclusiveOwnerThread(current);
            return true;
        }
    } else if (current == getExclusiveOwnerThread()) {  // 识别是否自己 -> 解决“重入识别”
        int nextc = c + acquires;                       // 计数自增 -> 解决“n 次释放”
        if (nextc < 0) throw new Error("Maximum lock count exceeded");
        setState(nextc);
        return true;
    }
    return false;
}

protected final boolean tryRelease(int releases) {
    int c = getState() - releases;
    if (Thread.currentThread() != getExclusiveOwnerThread()) throw new IllegalMonitorStateException();
    boolean free = false;
    if (c == 0) { free = true; setExclusiveOwnerThread(null); }   // 归零才真正释放
    setState(c);
    return free;
}
```

公平版唯一的差异是多了 `hasQueuedPredecessors()`：

```java
protected final boolean tryAcquire(int acquires) {
    ...
    if (c == 0) {
        if (!hasQueuedPredecessors() &&          // 队列里有比我更早的 => 让位
            compareAndSetState(0, acquires)) { ... return true; }
    }
    ...
}
public final boolean hasQueuedPredecessors() {
    Node t = tail, h = head, s;
    return h != t && ((s = h.next) == null || s.thread != Thread.currentThread());
}
```

量化权衡：

| 指标 | 非公平（默认） | 公平 |
| --- | --- | --- |
| 吞吐 | **高**，减少线程切换（刚释放时新线程大概率直接接管） | 低 |
| 饥饿 | 可能（后来者一直插队） | 基本不会 |
| 上下文切换次数 | 少 | 多（几乎每次都得唤醒队列头部） |
| 建议 | 绝大多数场景首选 | 需要按序/避免饥饿时才用 |

使用铁律：**加锁不要写在 try 里面**。因为自定义 lock 在获取阶段抛异常时，finally 会去 unlock 一把根本没拿到的锁（抛 `IllegalMonitorStateException`，掩盖真实异常），用 `lockInterruptibly()` 时尤为致命。

### 5.7 ReentrantReadWriteLock：一个 int 掰成两半

```
   state (int, 32bit)
   +----------- 高 16 位 ------------+----- 低 16 位 -----+
   |        读状态 (sharedCount)     |   写状态 (独占)     |
   +--------------------------------+---------------------+
    写锁获取条件：
      1) 读状态 != 0（有读锁，且持有者不是自己） -> 阻塞
      2) 写状态 != 0 且独占线程不是自己 -> 阻塞
      3) 否则 exclusiveCount+1
    读锁获取条件：写状态 == 0 或 写锁持有者是自己（利于锁降级） -> sharedCount+1
```

| 特性 | 说明 |
| --- | --- |
| 公平性 | 可选；非公平下写锁可能饥饿（持续到来读锁会一直阻止写锁）`[补充]` |
| 重入 | 读锁/写锁各自可重入；持有写锁的线程还能再获取读锁 |
| 锁降级 | **获取写锁 -> 获取读锁 -> 释放写锁**，三级步骤不可颠倒；目的：保证自己在释放写锁后仍能读到自己修改的数据，防止其他写者介入 |
| 不支持升级 | 持有读锁再申请写锁会死锁（两个读线程都升级就互相等待） |

死锁场景必须能答：持有读锁再申请写锁会死锁（两个读线程都升级就互相等待）。读多写少场景（如本地 cache）首选 RWLock，但**写频繁时不如直接互斥锁**，因为状态切割与 holdCounter 维护自身有成本。"

### 5.8 自己动手：用 AQS 写一个信号量为 2 的 TwinsLock

```java
private static class Sync extends AbstractQueuedSynchronizer {
    Sync(int count) { if (count <= 0) throw new IllegalArgumentException(); setState(count); }
    @Override protected int tryAcquireShared(int arg) {          // arg == 1
        for (;;) {
            int current = getState();
            int newCount = current - arg;
            if (newCount < 0 || compareAndSetState(current, newCount)) return newCount;
        }
    }
    @Override protected boolean tryReleaseShared(int arg) {
        for (;;) {
            int current = getState();
            int newCount = current + arg;
            if (compareAndSetState(current, newCount)) return true;
        }
    }
}
```

对比 Mutex（独占）：

| | Mutex (独占) | TwinsLock (共享) |
| --- | --- | --- |
| 初始 state | 0 | 2（或任意 count，等价于 Semaphore 原型） |
| 获取 | `tryAcquire` -> CAS(0 -> 1) | `tryAcquireShared` -> CAS(count -> count-1) |
| 释放 | `tryRelease` -> setState(0)，无需 CAS | `tryReleaseShared` -> 必须 CAS，多线程并发释放 |
| 语义 | 一次只有一个线程 | 一次最多 count 个线程 |

### 5.9 Condition 与 LockSupport

| Condition 方法 | 作用 | 对应 Object 方法 |
| --- | --- | --- |
| `await()` | 释放锁并等待（可多路区分），返回时已重新持锁 | `wait()` |
| `awaitUninterruptibly()` | 不响应中断 | - |
| `awaitNanos(long)` / `awaitUntil(Date)` | 超时等待 | `wait(timeout)` |
| `signal()` / `signalAll()` | 唤醒一个/全部 Condition 队列线程 | `notify()` / `notifyAll()` |

核心区别：一个 Lock 可以有**多个** Condition（多个独立等待队列），而一个 Object 只有一组 wait set —— 这是生产者-消费者能写出"notFull/notEmpty 分别唤醒"、避免惊群的根本原因。

`LockSupport` 是最终的线程阻塞原语：

| 方法 | 语义 |
| --- | --- |
| `park()` / `park(Object blocker)` | 阻塞；被 unpark 或中断才返回（blocker 便于诊断，jstack 会打印） |
| `parkNanos(long)` / `parkUntil(long)` | 带超时返回 |
| `unpark(Thread)` | 唤醒指定线程（**先 unpark 后 park 也会立即通过**，permit 语义） |

这也是为什么 AQS 排队线程的状态是 `WAITING` 而不是 `BLOCKED` —— JUC 的 Lock 底层走 park，不走 monitor。同理 Android ART 上 `Object.wait` 与 `LockSupport.park` 最终都落到 pthread cond/futex `[补充]`。

### 5.10 wait / notify 经典范式

```java
// 等待方：必须用 while 而不是 if —— 防止虚假唤醒 + 条件被别的线程先消费
synchronized (lock) {
    while (条件不满足) {
        lock.wait();
    }
    // 条件满足后的处理逻辑
}

// 通知方
synchronized (lock) {
    // 改变条件
    lock.notifyAll();   // 优先 notifyAll；notify 可能唤醒同类导致信号丢失
}
```

`Thread.join()` 内部就是这套：`while (isAlive()) wait(0);` —— thread 结束时 JVM 会 `notifyAll` 所有等在它上面的线程。

---
## 6 JUC 并发工具与并发容器

### 6.1 四大同步工具对比

| 工具 | 语义 | 是否可复用 | 底层 | 典型场景 |
| --- | --- | --- | --- | --- |
| `CountDownLatch` | 一个/多个线程等待计数器归零 | **一次性**（减到 0 就废） | AQS 共享模式 | 主线程等 N 个初始化完成、多任务结果为聚合点 |
| `CyclicBarrier` | 一组线程互相等待到屏障点再一起放行 | 可复用（`reset()`） | `ReentrantLock` + `Condition` | 多轮迭代、多线程分片算再合并 |
| `Semaphore` | 控制并发访问资源的许可数 | 可复用 | AQS 共享模式 | 限流、连接池，"限制某方法并发访问数"（`new Semaphore(5, true)`） |
| `Exchanger` | 两个线程在配对点交换数据 | 单次配对 | 槽位 + park/unpark | 双缓冲、生产者-消费者一对一握手 |

`CyclicBarrier` 的小坑：构造函数可以传一个 `Runnable barrierAction`，它会在最后一个到达屏障的线程里**优先执行**，常用于"这一轮算完先汇总"。`isBroken()` 可判断是否有等待线程被中断导致屏障破损。

### 6.2 阻塞队列：线程池的心脏

四组 API（这是面试官最爱问的"背表格题"）：

| 操作 | 抛异常 | 返回特殊值 | 一直阻塞 | 超时退出 |
| --- | --- | --- | --- | --- |
| 插入 | `add(e)` | `offer(e)` | `put(e)` | `offer(e, time, unit)` |
| 移除 | `remove()` | `poll()` | `take()` | `poll(time, unit)` |
| 检查 | `element()` | `peek()` | 不可用 | 不可用 |

七种实现横向对比（线程池选型直接决定其行为）：

| 队列 | 结构 | 有界性 | 吞吐 | 线程池中谁用它 |
| --- | --- | --- | --- | --- |
| `ArrayBlockingQueue` | 数组 | 有界（构造必传 capacity） | 中（单把 ReentrantLock ×2: notEmpty/notFull）；可配公平 | 自定义有界线程池首选；**有界 = 系统的稳定性和预警能力** |
| `LinkedBlockingQueue` | 链表 | 默认 `Integer.MAX_VALUE`（等于无界！） | 高（put/take 两把锁分离） | `newFixedThreadPool` / `newSingleThreadExecutor` / AsyncTask 的 THREAD_POOL_EXECUTOR(cap 128) |
| `SynchronousQueue` | 无存储，直接移交 | capacity=0 | **最高** | `newCachedThreadPool` |
| `PriorityBlockingQueue` | 堆（Comparator） | 无界，自动扩容 | 中 | 需要优先级调度的场景 |
| `DelayQueue` | `PriorityQueue` + leader-follower | 无界 | 中 | 缓存过期、定时任务（`ScheduledThreadPoolExecutor` 的 `DelayedWorkQueue` 同款思路） |
| `LinkedTransferQueue` | 链表 | 无界 | 高 | `transfer()` 必须被消费才返回，适做传递性场景 |
| `LinkedBlockingDeque` | 双向链表 | 可选有界 | 高 | 工作窃取（一半竞争减少） |

`DelayQueue` 三要素（照着 `ScheduledFutureTask` 抄）：

1. 实现 `Delayed`；2. `getDelay(unit)` 返回剩余延迟；3. `compareTo` 把延迟最长的排最后。同时注意区分顺序：用 `sequenceNumber` 打破延迟相同的平局。

### 6.3 ConcurrentHashMap：JDK 7 vs JDK 8

**为什么不能用 HashMap**：并发 `put` 触发 `resize()` 时，多个线程同时 rehash 会把 `Entry` 链表接成**环形结构**，此后 get 到该桶 => next 永不为空 => **死循环 + CPU 100%**。而 `Hashtable` 是全表一把锁，效率过低。

JDK 7：**分段锁 Segment**

```
  ConcurrentHashMap(JDK7)
   +------------------+------------------+------------------+
   |   Segment[0]     |   Segment[1]     |   Segment[2]     |  ... (默认 16 段, concurrencyLevel)
   |  ReentrantLock   |  ReentrantLock   |  ReentrantLock   |
   +--------+---------+---------+--------+---------+--------+
            |                   |                  |
            v                   v                  v
     HashEntry[] table   HashEntry[] table   HashEntry[] table   <- 每段一个独立的小 HashMap
      (链表解决冲突)      (链表解决冲突)      (链表解决冲突)

  读：几乎无锁（volatile value + UNSAFE getObjectVolatile），写：只锁命中的那一段
  size(): 先两次无锁累加；若有变化再锁所有段（重试 2 次后全锁）
```

JDK 8：**Node + CAS + synchronized + 红黑树**（数据结构与 HashMap 1.8 同构）

```
  JDK8 ConcurrentHashMap
   table: Node<K,V>[]   (懒初始化，扩容因子 0.75)
     bucket[i] -> Node -> Node -> ...         链表（hash 冲突 <= 8）
                    |
              冲突 >= 8 且 table.length >= 64
                    v
              TreeBin(root of 红黑树)         查询从 O(n) -> O(log n)
                    |
              扩容后 <= 6 -> 退化为链表 (untreeify)

  putVal 主线：
    1) table 为空 -> initTable()（CAS sizeCtl 争 initialization 权）
    2) 桶位为空 -> CAS 无锁插入（绝大多数场景）
    3) 桶位是 MOVED(hash=-1) -> 当前线程帮忙 transfer（协助扩容，多线程并发迁移）
    4) 否则 synchronized(f) 锁住桶首节点，再插入链表/红黑树
    5) addCount -> 触发 sizeCtl 控制的扩容 + CounterCell 分片计数（类似 LongAdder）
```

两代版本核心对比：

| 维度 | JDK 7 Segment | JDK 8 Node + CAS |
| --- | --- | --- |
| 锁粒度 | Segment（默认 16，一经初始化不可扩容） | **单个桶首节点**（细得多） |
| 数据结构 | Segment[] + HashEntry[] 链表 | Node[] 链表 + 红黑树 + TreeBin |
| 写并发度 | 受 segments 数量硬限制 | 等于桶数量，随扩容线性增加 |
| 查询复杂度 | O(n) 链表 | 链表 O(n)，树化后 O(log n) |
| size 实现 | 2 次无锁试探，再全锁 | `baseCount` + `CounterCell[]` 分片累加（LongAdder 思想） |
| 扩容 | 段内独立扩容 | 整体扩容且支持**多线程协作迁移** |
| 读是否加锁 | 否（volatile） | 否（volatile Node.val / TreeBin 的 lockState） |

三个必背细节：

1. **Key/Value 都不允许 null**（HashMap 允许），因为 `map.get(k) == null` 在并发下无法区分"键不存在"还是"值为 null"。
2. `size()`/`mappingCount()` 只是**估计值**，并发下无意义；需要精确值才用 `[补充]`。
3. HashMap 扩容成环在 JDK 8 已修复（改为保持相对顺序的尾插），但并发 put 仍会丢数据 —— **不要以为 JDK8 的 HashMap 可以在并发下用**。

### 6.4 其他并发容器与选择 matrix

| 容器 | 实琐机制 | 适用 | 坑 |
| --- | --- | --- | --- |
| `ConcurrentLinkedQueue` | 无锁 CAS（Michael-Scott 队列），入队尾、出队头 | 高并发 FIFO | `size()` 需要遍历，O(n)，别在循环里调 `[补充]` |
| `CopyOnWriteArrayList` | 写时 **`ReentrantLock`** + 复制新数组；读完全无锁 | 读极多写极少（监听器列表、黑名单） | 写放大导致内存抖动 + 只能保证**最终一致**（迭代器是快照，看不到新写）`[补充]` |
| `Collections.synchronizedList` | 方法级 synchronized 包装 | 低并发 | 迭代仍需手动加锁，复合操作不安全 |
| `BlockingQueue` 全家 | ReentrantLock + Condition | 生产者-消费者、线程池 | 无界队列导致 OOM |
| `ConcurrentSkipListMap` | 跳表 + CAS | 需要**并发有序**的 Map | HashMap/CHM 都不保证顺序 |

选择 matrix：

```
  是否需要阻塞？ --是--> BlockingQueue 系列
        | 否
  读:写 比例？
    读 >> 写（万:1） -> CopyOnWriteArrayList
    读写均衡        -> ConcurrentHashMap / ConcurrentLinkedQueue
  是否需要排序     -> ConcurrentSkipListMap
  是否只在单线程   -> 直接用 ArrayList/HashMap（不要过度同步）
```

### 6.5 Future / FutureTask 的执行模型

`Callable` 相比 `Runnable` 的三个能力：① 有返回值；② `call()` 可以抛受检异常；③ 可配合 `Future` 查询状态、取消、超时获取。

```
  Runnable        -> execute(r)  -> void          异常直接抛到 worker 线程 -> 线程死亡，被线程池重建
  Callable        -> submit(c)   -> Future<T>     异常被 FutureTask 吞掉，封装在 ExecutionException 里
```

**这是线程池最常见的坑之一**：`execute()` 提交的任务抛出未捕获异常会导致工作线程终止并被重建（线程局部状态丢失、ThreadLocal 失效）；`submit()` 的异常会藏进 Future，不调用 `get()` 就**永远看不到**（静默失败）。务必：

```java
// 兜底方案：包装一层，或在任务最外层 try/catch 后打日志
try { task.run(); } catch (Throwable t) { Log.e(TAG, "task crashed", t); throw t; }
```

`ExecutorCompletionService` = `BlockingQueue<Future>` + 内部 `QueueingFuture`，解决"按完成顺序而非提交顺序取结果"（先算完先处理，如批量下载谁先回来先渲染）。

---

## 7 线程池 ThreadPoolExecutor

### 7.1 Executor 框架分层（图）

```
   Executor                     void execute(Runnable)              提交/执行解耦
     |
     v
   ExecutorService              submit(Callable<T>)->Future / invokeAll / shutdown / awaitTermination
     |
     +--> AbstractExecutorService
     |
     v
   ThreadPoolExecutor  <-- 本节的绝对主角
     |
     +--> ScheduledThreadPoolExecutor    (DelayedWorkQueue + ScheduledFutureTask)
   
   ForkJoinPool  (另一支：Work-Stealing，用于可拆分的计算任务)
   Executors     (静态工厂，负责帮你配参 —— 也是 OOM 事故高发地)
```

### 7.2 ctl：一个 int 同时搞定状态与线程数

```java
private final AtomicInteger ctl = new AtomicInteger(ctlOf(RUNNING, 0));

private static final int COUNT_BITS = Integer.SIZE - 3;      // = 29
private static final int COUNT_MASK = (1 << COUNT_BITS) - 1; // 低 29 位掩码 = 0x1FFFFFFF

// 状态存在高 3 位（所以是 << 29）
private static final int RUNNING    = -1 << COUNT_BITS;   // 111 -> 接受新任务且处理队列任务
private static final int SHUTDOWN   =  0 << COUNT_BITS;   // 000 -> 不接受新任务，但处理队列任务
private static final int STOP       =  1 << COUNT_BITS;   // 001 -> 不接受、不处理、中断进行中的任务
private static final int TIDYING    =  2 << COUNT_BITS;   // 010 -> 全部终止，workerCount=0，执行 terminated()
private static final int TERMINATED =  3 << COUNT_BITS;   // 011 -> terminated() 执行完毕

// 拆包 / 打包
private static int runStateOf(int c)     { return c & ~COUNT_MASK; }   // 高 3 位
private static int workerCountOf(int c)  { return c & COUNT_MASK; }    // 低 29 位
private static int ctlOf(int rs, int wc) { return rs | wc; }
```

```
    bit: 31  30  29 | 28 ... 2  1  0
         +---+---+---+--- ... -+---+---+
   ctl = | RS(3bit) |  WC(29bit)       |   一次 CAS 同时原子地改状态和线程数
         +---+---+---+--- ... -+---+---+
         RUNNING < SHUTDOWN < STOP < TIDYING < TERMINATED  （注意是升序，便于数值比较）
```

设计价值：用一个 `AtomicInteger` 保证"状态 + 数量"二者的**原子一致性**，避免两把锁/两个变量的竞态；线程数理论上限 `2^29 - 1`（约 5.3 亿，工程上不可能达到）。

五种状态流转：

```
   线程池 new 出来就处于 RUNNING
        |
        | shutdown()
        v
   RUNNING ----> SHUTDOWN  --(队列空 且 workerCount==0)--> TIDYING --terminated()--> TERMINATED
        |  \                          ^
        |   \ shutdownNow()           | (workerCount==0)
        |    \________________________|
        |                STOP --------'
```

| 状态 | 收新任务 | 处理队列任务 | 中断进行中任务 |
| --- | --- | --- | --- |
| RUNNING | 是 | 是 | 否 |
| SHUTDOWN | **否** | 是 | 否 |
| STOP | 否 | **否** | **是**（interrupt 每个 worker） |
| TIDYING | - | - | - |
| TERMINATED | - | - | - |

`shutdown()` vs `shutdownNow()`：前者平滑停止，跑完队列才收尾；后者立即尝试 interrupt 并返回尚未执行的任务列表（`List<Runnable>`）。

### 7.3 execute 的执行规则与源码

官方四步规则（面试默写版）：

1. 当前线程数 < `corePoolSize` => 直接**新建核心线程**执行。
2. 线程数 >= core 且队列未满 => **入队等待**。
3. 队列已满且线程数 < `maximumPoolSize` => 新建**非核心线程**执行。
4. 队列已满且线程数已达 maximum => 走**拒绝策略**。

源码（带注释）：

```java
public void execute(Runnable command) {
    if (command == null) throw new NullPointerException();
    int c = ctl.get();
    // 步骤 1：worker 数 < core -> addWorker(command, true)
    if (workerCountOf(c) < corePoolSize) {
        if (addWorker(command, true)) return;
        c = ctl.get();                       // 期间可能别的线程改了状态，重读
    }
    // 步骤 2 & 3：仍在 RUNNING 且 offer 入队成功
    if (isRunning(c) && workQueue.offer(command)) {
        int recheck = ctl.get();
        if (!isRunning(recheck) && remove(command))   // 防御性检查：入队后线程池被关了 -> 移除并拒绝
            reject(command);
        else if (workerCountOf(recheck) == 0)         // 极端情况：core==0 且队列有任务 -> 补一个 worker
            addWorker(null, false);
    }
    // 步骤 4：入队失败（队列满）-> 尝试开非核心线程；失败则拒绝
    else if (!addWorker(command, false))
        reject(command);
}
```

完整流程图：

```
              submit/execute(task)
                     |
          workerCount < corePoolSize ?
             /                      \
           是                        否
   addWorker(task, true)      线程池 RUNNING 且 queue.offer 成功?
   (创建核心线程并执行)         /                          \
                             是                           否
                    【二次校验】                   workerCount < maximumPoolSize ?
                   - 不再 RUNNING -> remove+reject       /            \
                   - wc==0 -> addWorker(null,false)    是              否
                              |                 addWorker(非核心)   RejectedExecutionHandler
                              v                        |
                    等待 worker 拉取任务            拒绝（4 策略）
```

一个把规则考到极致的例子（源文档经典题）：**队列 10，core 3，max 6，提交 20 个任务** => 先跑 1、2、3；4~13 入队；队列满后 14、15、16 立刻被非核心线程拉出执行；17~20 被拒绝（默认 `AbortPolicy` 抛 `RejectedExecutionException`）。最终执行顺序：1,2,3,14,15,16,4,5,...,13。

### 7.4 Worker：把 AQS 玩出第二个花样

```java
private final class Worker extends AbstractQueuedSynchronizer implements Runnable {
    final Thread thread;         // 真正干活的 thread
    Runnable firstTask;          // 可能为 null（此时去队列里 take）
    volatile long completedTasks;
    // AQS 在这里被用作"不可重入的独占锁"：state 0=未锁定，1=已锁定
    protected boolean tryAcquire(int unused) {
        if (compareAndSetState(0, 1)) { setExclusiveOwnerThread(Thread.currentThread()); return true; }
        return false;
    }
    // 为什么不用 ReentrantLock？ -> 目的：执行中的任务不允许被 interruptWorkers 打断运行
    // shutdown() 只会 tryLock 成功的空闲 worker 被打断（tryLock 判定 state==0 即空闲）
}

final void runWorker(Worker w) {
    Thread wt = Thread.currentThread();
    Runnable task = w.firstTask;
    w.firstTask = null;
    w.unlock();                              // allow interrupts
    boolean completedAbruptly = true;
    try {
        while (task != null || (task = getTask()) != null) {   // 循环从队列取任务，这是线程复用的核心
            w.lock();                        // 上锁 = 标记忙碌
            if ((runStateAtLeast(ctl.get(), STOP) || ...) && !wt.isInterrupted())
                wt.interrupt();
            try {
                beforeExecute(wt, task);     // 钩子
                Throwable thrown = null;
                try { task.run(); }          // 注意：异常在这里向上抛 -> worker 退出 -> 补新线程
                catch (Throwable x) { thrown = x; throw x; }
                finally { afterExecute(task, thrown); }
            } finally {
                task = null; w.completedTasks++; w.unlock();
            }
        }
        completedAbruptly = false;
    } finally {
        processWorkerExit(w, completedAbruptly);
    }
}

private Runnable getTask() {
    boolean timedOut = false;
    for (;;) {
        int c = ctl.get();
        if (runStateAtLeast(c, SHUTDOWN) && (runStateAtLeast(c, STOP) || workQueue.isEmpty())) {
            decrementWorkerCount(); return null;            // 该退了
        }
        boolean timed = allowCoreThreadTimeOut || wc > corePoolSize;   // 是否按 keepAlive 计时
        try {
            Runnable r = timed ? workQueue.poll(keepAliveTime, TimeUnit.NANOSECONDS)
                               : workQueue.take();                     // core 线程在这里永久阻塞
            if (r != null) return r;
            timedOut = true;
        } catch (InterruptedException retry) { timedOut = false; }
    }
}
```

必须能答出的三点：**① 线程复用靠 `while (task != null || (task = getTask()) != null)` 死循环**；**② 空闲回收靠 `poll(keepAlive)` 超时返回 null**；**③ Worker 继承 AQS 只为"不可重入 + tryLock 判定是否空闲"**，与 ReentrantLock 目的完全不同。

### 7.5 拒绝策略对比

| 策略 | 行为 | 适用 | 风险 |
| --- | --- | --- | --- |
| `AbortPolicy`（默认） | 抛 `RejectedExecutionException` | 需要明确感知失败 | 未捕获会崩，务必 try/catch 或 Thread.setDefaultUncaughtExceptionHandler |
| `CallerRunsPolicy` | 让**提交线程自己**跑 | 需要柔性降级/背压 | 提交线程被拖住（主线程卡顿），但天然降速 |
| `DiscardOldestPolicy` | 丢掉队首最老任务，重新 offer 当前 | 时效性任务（股价、聊天消息） | 可能丢关键任务 |
| `DiscardPolicy` | 静默丢弃 | 可容忍丢失的埋点/统计 | 完全无感知，最难排查 |
| 自定义 | 落盘、打日志、转 MQ、报警 | 生产环境推荐 | 自定义实现不要做耗时操作 |

### 7.6 Executors 的五种工厂方法与它们的坑

| 工厂 | core | max | 队列 | 杀手级问题 |
| --- | --- | --- | --- | --- |
| `newFixedThreadPool(n)` | n | n | `LinkedBlockingQueue`（**无界**） | 任务堆积 -> **OOM**（Heap） |
| `newSingleThreadExecutor()` | 1 | 1 | `LinkedBlockingQueue`（无界） | 同上；且返回值被 `FinalizableDelegatedExecutorService` 包装，不可强转 ThreadPoolExecutor 调参 `[补充]` |
| `newCachedThreadPool()` | 0 | `Integer.MAX_VALUE` | `SynchronousQueue` | 突发高峰无限建线程 -> **OOM（线程栈）+ CPU 打满** |
| `newScheduledThreadPool(n)` | n | `Integer.MAX_VALUE` | `DelayedWorkQueue` | max 形同虚设，延迟任务堆积同样危险 |
| `newWorkStealingPool(p)` | - | - | ForkJoinPool 内部双端队列 | Java 8 引入；Work-Stealing，**不保证处理顺序**；不适合依赖提交顺序的任务 `[补充]` |

阿里巴巴 / Android 开发规范的一致结论：**不要用 Executors 创建线程池，用 `ThreadPoolExecutor` 构造函数显式指定所有参数**，尤其是有界队列 + 自定义 `ThreadFactory`（命名线程，便于 dump 定位）。

### 7.7 如何合理设置线程数（含公式）

先区分任务性质与资源边界：

| 任务类型 | 现象 | 推荐大小 | 依据 |
| --- | --- | --- | --- |
| CPU 密集型 | 加密、图像/音视频编解码、大规模排序/正则 | **N 或 N+1**（N = CPU 核数） | 《Java并发编程实战》：N+1 可以在某个线程因页缺失等原因暂停时补上空闲周期；再多只会增加上下文切换 |
| IO 密集型 | 网络请求、磁盘读写、DB 查询 | **2N**（粗略）/ `2N+1` | IO 调度交给 DMA，不占 CPU；让 CPU 在等 IO 时干别的 |
| 混合型 | 二者混合 | 拆成两个线程池分别配参数 | 若两个子任务耗时差别过大，**拆分+合并**开销反而不划算 |
| 资源受限 | 受限于连接池/带宽/文件句柄 | 按**资源池上限**倒推：`线程数 <= DB 连接池数` | 再多只会排队，且增加调度开销 |

更精细的通用公式（Brian Goetz 推荐，比 2N 有依据得多）：

```
   线程数 = CPU 核数 * (1 + 平均等待时间 / 平均工作时间)
   即:  Nthreads = Ncpu * Ucpu * (1 + W / C)
     Ncpu : Runtime.getRuntime().availableProcessors()
     Ucpu : 期望的 CPU 利用率 (0 <= Ucpu <= 1)
     W/C  : 等待时间 / 计算时间（用采样或 profile 得到：阻塞墙钟时间 / CPU 时间）
```

落地手段：**用有界队列 + 双维度监控**（队列积压量、活跃线程数），结合压测反复校准；不要一次性提交上万个任务到内存（中途退出即丢），应持久化任务状态。

### 7.8 Android 上的线程池：AsyncTask 的血泪史

AsyncTask 的 `THREAD_POOL_EXECUTOR`（API 11+ 源码）：

```java
private static final int CPU_COUNT = Runtime.getRuntime().availableProcessors();
private static final int CORE_POOL_SIZE    = CPU_COUNT + 1;        // 核心 = N+1
private static final int MAXIMUM_POOL_SIZE = CPU_COUNT * 2 + 1;    // 最大 = 2N+1
private static final int KEEP_ALIVE = 1;                           // 非核心线程闲置 1s 回收
private static final BlockingQueue<Runnable> sPoolWorkQueue =
        new LinkedBlockingQueue<Runnable>(128);                    // 有界！容量 128
public static final Executor THREAD_POOL_EXECUTOR =
        new ThreadPoolExecutor(CORE_POOL_SIZE, MAXIMUM_POOL_SIZE, KEEP_ALIVE,
                TimeUnit.SECONDS, sPoolWorkQueue, sThreadFactory);
```

容量结论：**该线程池最多承载 `queue.size + maximumPoolSize = 128 + (2N+1)` 个任务**，超出默认 `AbortPolicy` 直接抛异常 —— 这是 AsyncTask 崩溃最常见的根因。

串行 vs 并行的版本演进（面试"背年份"题）：

| 版本 | 行为 |
| --- | --- |
| Android 1.6 之前 | 串行执行 |
| Android 1.6 ~ 2.x | 引入线程池，**并行**执行 |
| Android 3.0（API 11）起 | 为避免并发错误改为**串行**（`SerialExecutor`）；仍可用 `executeOnExecutor(THREAD_POOL_EXECUTOR)` 走并行 |
| Support v4 | `AsyncTaskCompat.executeParallel()` 抹平版本差异 |

AsyncTask 的双线程池结构：

```
   execute(params)
        |
        v
   SerialExecutor.execute(mFuture)          <- 只是"串行调度器"，不是真执行者
        |   ArrayDeque<Runnable> mTasks 排队 + synchronized
        |   mActive == null ? scheduleNext()
        v
   THREAD_POOL_EXECUTOR.execute(mActive)    <- 真正的 ThreadPoolExecutor
        |
        v
   FutureTask.run() -> WorkerRunnable.call()
        |   Process.setThreadPriority(THREAD_PRIORITY_BACKGROUND)
        |   Result r = doInBackground(params)
        |   Binder.flushPendingCommands()
        v
   postResult(r) -> InternalHandler(Looper.getMainLooper()) -> finish() -> onPostExecute / onCancelled
```

AsyncTask 的六条硬约束：① 类必须在主线程加载（5.0+ 已由 `ActivityThread.main()` 调用 `AsyncTask.init()` 完成）；② 对象必须在主线程创建；③ `execute()` 必须在主线程调用（因为 `InternalHandler` 必须绑主 Looper）；④ 不要手动回调生命周期方法；⑤ **一个实例只能 execute 一次**（`RUNNING`/`FINISHED` 均抛 `IllegalStateException`）；⑥ `cancel()` 底层只是 `mFuture.cancel()` -> `interrupt()`，**不可靠**，无法真正打断计算密集型任务。

AsyncTask 内存泄漏链路：内部类持有 Activity -> `cancel` 后任务仍在跑 -> 线程持有 task 引用 -> Activity 迟迟不释放。**结论：AsyncTask 只适合秒级以内的短任务。**

### 7.9 线程池实践 checklist

| 症状 | 可能原因 | 排查工具 |
| --- | --- | --- |
| 内存暴涨 OOM | 无界队列任务堆积（`newFixedThreadPool`） | `jmap -histo` 看任务对象堆积；`jstat` 看 GC |
| 线程数只增不减 | 任务里卡住了（死锁/无限等待 IO），**线程泄漏** | `jstack` 看多个线程卡在同一处栈帧 |
| CPU 100% 但吞吐低 | 过度扩展线程、大量上下文切换、CAS 空转 | `vmstat`(cs 列)、`top -H`、`pidstat -w` |
| 任务丢失且无声 | 用了 `DiscardPolicy` 或未 catch `RejectedExecutionException` | 自定义 Handler 加日志告警 |
| ThreadLocal 值串了 | 池化线程生命周期 > 任务生命周期，脏数据复用 | 任务结束前 `remove()`；或使用 `TransmittableThreadLocal` `[补充]` |

---
## 8 线程基础：生命周期、中断与状态流转

### 8.1 六种状态与流转图

| 状态 | 含义 | 触发/例子 |
| --- | --- | --- |
| NEW | 已 new 未 start | `new Thread(r)` |
| RUNNABLE | 就绪 + 运行的统称（JVM 不区分，已丢个 OS 线程） | `start()` |
| BLOCKED | **阻塞于锁**，专指进入 synchronized 时抢不到 monitor | `synchronized` 竞争 |
| WAITING | 无限期等待其他线程的特定动作 | `wait()`、`join()`、`LockSupport.park()`、**JUC 的 lock 抢不到锁** |
| TIMED_WAITING | 带超时的等待 | `sleep(t)`、`wait(t)`、`join(t)`、`parkNanos` |
| TERMINATED | run 结束或异常退出 | - |

```
        NEW --start()--> RUNNABLE <--OS调度--> 运行中
                            |
        +-------------------+--------------------+
        |                   |                    |
    抢 synchronized        wait()/join()/     sleep(t)/wait(t)/
      失败                 park()            join(t)/parkNanos
        v                   v                    v
     BLOCKED             WAITING           TIMED_WAITING
        |                   |                    |
        |  拿到 monitor     | notify/notifyAll    | 超时到 / 同上
        +-------------------+--------------------+
                            |
                         回到 RUNNABLE --> run 结束 --> TERMINATED
```

高频追问：**"用 JUC 的 Lock 抢不到锁，线程是 BLOCKED 还是 WAITING？"** 答：**WAITING**。因为 JUC 底层走 `LockSupport.park()`；只有抢 `synchronized` monitor 失败才是 BLOCKED。这个结论可以直接用 jstack 验证。

### 8.2 中断：协作式而非抢占式

三个 API 的差异：

| 方法 | 是否静态 | 是否清标记 | 语义 |
| --- | --- | --- | --- |
| `interrupt()` | 实例 | 否 | 仅把目标线程的中断标记置为 true（若其在 wait/sleep/join 中则抛 `InterruptedException` 并**清标记**） |
| `isInterrupted()` | 实例 | **否** | 查询标记，不清 |
| `Thread.interrupted()` | 静态 | **是** | 查询并清除当前线程标记 |

捕获 `InterruptedException` 的两种正确姿势：

```java
// 姿势 A：重新置位，让上层感知（推荐在框架/库代码中）
try { ... } catch (InterruptedException e) { Thread.currentThread().interrupt(); }

// 姿势 B：直接向上抛，由调用者决定（更灵活，推荐在业务代码）
public void run() throws InterruptedException { while (!Thread.currentThread().isInterrupted()) { ... } }
```

各状态对中断的响应：NEW / TERMINATED 完全忽略；RUNNABLE / BLOCKED 只置标记；WAITING / TIMED_WAITING 抛 `InterruptedException` 并复位标记。

**为什么禁用 `stop()`/`suspend()`/`resume()`**：`stop()` 会立刻在任意位置抛 `ThreadDeath` Error 并**释放该线程持有的所有锁**，导致被保护数据处于不一致状态（"关电源式"停线程）；`suspend()` 挂起时不释放锁，极易死锁。正确做法是**中断 + 标志位**协作停止。

### 8.3 Daemon 与线程优先级

- Daemon 线程：JVM 中只剩 Daemon 线程时即退出；`finally` 不保证执行，切勿在其中做 IO/资源释放。必须在 `start()` 前 `setDaemon(true)`。
- 优先级 1~10（默认 5）：建线程时**继承父线程**的 priority、daemon、`contextClassLoader` 与可继承 ThreadLocal。频繁阻塞（IO）线程宜高优先级，重计算线程宜低优先级，避免独占 CPU —— 但**程序的正确性绝不能依赖优先级**（很多 OS 会忽略它）。
- Android 侧对应的是 `Process.setThreadPriority()`（`THREAD_PRIORITY_BACKGROUND` = 10、`THREAD_PRIORITY_DISPLAY` = -4、`THREAD_PRIORITY_URGENT_AUDIO` = -19），走 linux nice 值，与 Java priority 是**两套映射**。AsyncTask 内部会显式把 worker 设为 BACKGROUND `[补充]`。

---

## 9 ThreadLocal：线程隔离与内存泄漏

### 9.1 结构与引用关系（内存泄漏根因图）

```
   Thread (每个线程一份)
     |
     +-- ThreadLocal.ThreadLocalMap threadLocals
             |
             +-- Entry[] table
                    |
                    +-- Entry extends WeakReference<ThreadLocal<?>>
                          +-- key   : 弱引用 -> ThreadLocal 实例
                          +-- value : 强引用 -> 你 set 进去的业务对象

  引用链（正常）:
     Stack 局部变量 tl  --强--> ThreadLocal 实例
     Thread.currentThread --强--> threadLocals --强--> Entry --弱--> ThreadLocal 实例
                                                   --强--> value

  泄漏场景:
     tl = null（ThreadLocal 实例被回收）后 Key 变成 null，
    但 Thread 还活着（尤其是线程池里的常驻线程），
    于是 Thread -> threadLocals -> Entry -> value 这条**强引用链依然存在**
    => value 永远无法回收 => 内存泄漏
```

根因总结成一句话：**Map 的 key 是弱引用会被 GC，但 value 是强引用且生命周期被"线程"这个长命对象拽住**。

### 9.2 为什么 key 要用弱引用

反直觉但正确：正因为用了弱引用，ThreadLocal 实例被回收后 Entry 的 key 才会变 null，Map 才能在后续 `get/set/remove` 的**启发式清理**（`expungeStaleEntry`、`cleanSomeSlots`、`replaceStaleEntry`）中把 value 一并拔掉。如果 key 是强引用，那么连 ThreadLocal 实例本身都会泄漏，更糟。

**但弱引用只是减损，不是免罪金牌。** 正确用法：

```java
private static final ThreadLocal<SimpleDateFormat> TL = new ThreadLocal<>();
try {
    TL.set(new SimpleDateFormat("yyyy-MM-dd", Locale.US));
    String s = TL.get().format(new Date());
} finally {
    TL.remove();   // 必须！尤其是线程池场景
}
```

`ThreadLocal.withInitial(Supplier)` 可以避免 set 前的 null，但**不解决 remove 问题**。

### 9.3 使用注意清单

| 场景 | 风险 | 对策 |
| --- | --- | --- |
| 线程池中使用 ThreadLocal | ① value 泄漏；② **任务间脏数据串味**（线程复用带来上一次的残留） | finally 里 `remove()`；杜绝在池化线程里存带状态的 value |
| static ThreadLocal | 实例本身不泄漏，但 value 仍随线程长期存活 | 同上去 remove |
| `InheritableThreadLocal` | 子线程浅拷贝父线程 map（构造 Thread 的 `init()` 中 `ThreadLocal.createInheritedMap`）；**线程池里线程是复用的，父子关系失效** | 显式传参，或不要用 |
| value 里持有 Activity/View/Context | 整条 Activity 泄漏链 | value 避免持有 UI 引用 |
| Android Handler/Looper | `Looper` 存在 `ThreadLocal<Looper> sThreadLocal` 中，天然线程隔离 | 见下节 |

### 9.4 Android 中的 ThreadLocal：Looper 的唯一性保证

```java
// android.os.Looper
static final ThreadLocal<Looper> sThreadLocal = new ThreadLocal<Looper>();

private static void prepare(boolean quitAllowed) {
    if (sThreadLocal.get() != null) throw new RuntimeException("Only one Looper may be created per thread");
    sThreadLocal.set(new Looper(quitAllowed));
}
public static Looper myLooper() { return sThreadLocal.get(); }
```

由此得到三条"送分王安石":

1. **一个线程只有一个 Looper**（重复 prepare 直接抛 RuntimeException）。
2. **Looper 天然线程隔离**，所以 `Looper.myLooper() != Looper.getMainLooper()` 是可靠的线程身份判断。
3. **主线程 Looper 不需要也不能 `quit()`**（`MainLooper` quitAllowed=false，主线程退出意味着进程即将终结）。

补充坑：`Handler(Looper)` 若在子线程创建而未先 `prepare()`，会在 `new Handler()` 里抛 "Can't create handler inside thread that has not called Looper.prepare()"。

---

## 10 Android 线程模型

### 10.1 UI 线程模型与单线程模型的两条铁律

```
   Zygote fork -> App Process
        |
        +-- ProcessState.startThreadPool()      Binder 线程池（默认主线程 + 额外线程，动态增 max 15~16）
        +-- ActivityThread.main()
              |  Looper.prepareMainLooper()   (不允许 quit)
              |  thread.attach(false) -> Binder IPC 向 system_server 报 attachApplication
              v  Looper.loop()   <- 永远不返回，取不到消息时 epoll 阻塞（睡眠，不烧 CPU）
        ^
        | ApplicationThread (Binder 线程) 收到 scheduleLaunchActivity
        +-- H (Handler, main Looper).sendMessage(LAUNCH_ACTIVITY)
              -> 反射创建 Activity -> onCreate/onStart/onResume -> Choreographer 编排 VSYNC 渲染

   ActivityThread.main 里典型调用顺序：AMS.attachApplication -> H -> Instrumentation -> Application/Activity 生命周期
```

两条铁律：**① 不要阻塞 UI 线程；② 不要在 UI 线程之外访问 UI toolkit（`android.view` / `android.widget`）**。UI 不是线程安全的原因：View 树没有内置锁，加锁会带来巨大的性能与死锁代价，因此 Android 选择"单线程 + 消息循环"约束而非"处处加锁"。

关于"主线程 `Looper.loop()` 死循环为什么不卡死 / 不 ANR"：

- `loop()` 里 `queue.next()` 在**没有**消息时通过 native 层 `epoll_wait` **阻塞休眠**，不占用 CPU。
- ANR 不是由 loop 引起的，而是某个消息处理太久导致**后续消息超时未被处理**；AMS 定时器到点后发 `SIGQUIT` 并 dump。
- 主线程所有的生命周期回调都以 Message 形式排队执行，因此它们天然串行 —— 这解释了为什么 `onCreate` 里做耗时会导致后续输入事件无法及时响应。

### 10.2 Android 各种线程方案的取舍

| 方案 | 底层 | 串行/并行 | 优先级 | 适用场景 | 致命坑 |
| --- | --- | --- | --- | --- | --- |
| `Thread` / `Runnable` | pthread | 每次新建 | 继承父线程 | 一次性、生命周期可控 | 频繁创建开销大、无法统一管理 |
| `HandlerThread` | Thread + Looper + 消息队列 | **串行**（天然顺序） | 可指定 `Process.THREAD_PRIORITY_*` | 需要长期存活、串行执行、可复用的后台线程（如 db 操作线程、IntentService 内部） | 必须 `quit()` / `quitSafely()`，否则线程永不退出导致泄漏 |
| `AsyncTask` | `SerialExecutor` + `ThreadPoolExecutor` + Handler | 3.0 起串行 | BACKGROUND | 短耗时（<几秒）异步 + 回主线程更新 UI | 已 deprecated（API 30+）；128 队列上限；内存泄漏；cancel 不可靠 |
| `IntentService` | `HandlerThread` + 逐个处理 Intent | 串行 | 默认后台 | 后台一次性任务，跑完自停 | API 30 起 deprecated，Android 8+ 后台限制下易被杀；建议替 `<uses-permission>` WorkManager |
| `Executors` / 自建 ThreadPoolExecutor | ThreadPoolExecutor | 可控 | 可用 `ThreadFactory` 统一设置 | 通用 | 见 7.6 表格 |
| `Executors.newSingleThreadExecutor()` | ThreadPoolExecutor(1,1) | 串行 | - | 需要保证顺序 + 池化复用 | 无界队列 OOM |
| Kotlin 协程 `Dispatchers.Default/IO` | 协程框架 + 共享线程池 | 并发 | - | 现代首选，结构化并发 | `Dispatchers.IO` 默认上限 64 线程（可 `-Dkotlinx.coroutines.io.parallelism` 调整）；`runBlocking` 在主线程用 = 灾难 `[补充]` |

### 10.3 HandlerThread 源码速览

```java
@Override public void run() {
    mTid = Process.myTid();
    Looper.prepare();
    synchronized (this) { mLooper = Looper.myLooper(); notifyAll(); }  // 通知等待 getLooper() 的线程
    Process.setThreadPriority(mPriority);
    onLooperPrepared();
    Looper.loop();
    mTid = -1;
}
public Looper getLooper() {
    if (!isAlive()) return null;
    synchronized (this) {
        while (isAlive() && mLooper == null) { try { wait(); } catch (InterruptedException e) {} }
    }
    return mLooper;
}
public boolean quit()        { Looper l = getLooper(); if (l != null) { l.quit();        return true; } return false; }
public boolean quitSafely()  { Looper l = getLooper(); if (l != null) { l.quitSafely();  return true; } return false; }
```

面试点：

1. `getLooper()` 的 **while + wait() 自旋等待 Looper 建好**，这正是为什么"HandlerThread 比自己 Thread+Looper 更安全"（避免 Looper 还没建好就被拿到 null）。这里必须用 `while` 而不是 `if` —— 虚假唤醒防线。
2. `quit()` 清空消息队列 + 立即返回；`quitSafely()` 只丢弃延迟消息、已到期的非延迟消息继续派发。
3. 典型链式用法：`new Handler(handlerThread.getLooper())` 后 `sendEmptyMessageDelayed` 做轮询。

### 10.4 Android 线程池的三个特有坑

1. **Binder 线程池的隐含约束**：跨进程调用在 Binder 线程执行（默认每进程最大线程数 15~16），Binder 线程里阻塞时间过长会耗尽整个进程的 IPC 能力 —— 这不是 CPU 问题而是**IPC 通道**瓶颈。
2. **后台限制的叠加**：Android 8+ 隐式广播受限、后台服务被杀、Doze/AppStandby 影响定时任务；长期后台异步应交给 WorkManager 而非自建线程池。
3. **线程数上限不是越多越好**：手机 CPU 多为 4~8 核 + 大小核架构，`availableProcessors()` 返回的是在线核数（可能动态变化），以此为 N 配线程池需要在低电量/省电模式下做降级。

---

## 11 死锁：成因、预防与线上排查

### 11.1 四个必要条件与对应破坏手段

| 条件 | 含义 | 破坏方式 | 工程可行性 |
| --- | --- | --- | --- |
| 互斥 | 资源同时只能一个线程持有 | 不可破坏（锁的本质） | 无 |
| 占有且等待 | 持有一部分资源还申请更多 | **一次性申请所有资源**（Allocator 统一管理） | 中；等同粗粒度锁，需权衡吞吐 |
| 不可抢占 | 不能强行拿走别人占有的资源 | **用 JUC Lock + tryLock 超时主动释放**（synchronized 做不到，因为申请不到就阻塞，没法执行释放指令） | **高，最实用** |
| 循环等待 | T1 等 T2 的，T2 等 T1 的 | **按序申请资源**（给资源编号/按 id 排序，先小后大） | **最高，成本最低** |

先看资源分配图（有向图：方形=资源，圆形=线程；资源->线程 表示已占有，线程->资源 表示正在请求）：

```
        +------+                          +------+
        |  A   |<---- 已占有 ----------- |  T1  |
        +------+                          +------+
           ^                                 |
           |                                 | 请求
           | 已占有                          v
        +------+                          +------+
        |  T2  | ------ 请求 ----------->  |  B   |
        +------+                          +------+

   T1 : hold A, wait B
   T2 : hold B, wait A      => 首尾相接成环 => 死锁成立
```

按序申请资源的工程样板：

```java
void transfer(Account target, int amt) {
    Account left = this, right = target;
    if (this.id > target.id) { left = target; right = this; }   // 破坏“循环等待”
    synchronized (left) {
        synchronized (right) {
            if (this.balance > amt) { this.balance -= amt; target.balance += amt; }
        }
    }
}
```

"破坏占用且等待"版（Allocator 一次申请），其收益来自：把"串行"的范围从**整个转账过程**缩小到了**仅申请资源的瞬间**，当还存在查余额、取款等其他路径时能允许并行。务必注意这句话：**不能抛开具体场景谈性能**。

### 11.2 死锁 vs 活锁 vs 饥饿

| 现象 | 表现 | 典型案例 | 解法 |
| --- | --- | --- | --- |
| 死锁 | 线程永久阻塞，占着锁不动 | 交叉加锁、线程池里任务互相等对方结果 | 破坏四条件之一 |
| 活锁 `[补充]` | 线程没阻塞，一直在重试但**始终无法前进** | 礼貌让路、消息处理失败无限回滚重试 | 引入随机退避（retry jitter） |
| 饥饿 | 某线程长期拿不到资源 | 非公平锁下后来者持续插队；ReentrantReadWriteLock 写锁被读锁饿死 | 公平锁 / 限制持有时长 |
| 优先级反转 `[补充]` | 低优先级持锁被中优先级抢占，高优先级干等 | RTOS 经典问题 | 优先级继承 / 天花板协议；Android 上用 cgroup/nice 与 `THREAD_PRIORITY_*` 缓解 |

### 11.3 排查手段：JVM 侧

经典组合拳，可直接背出来顺序：

```
  1) jps                           查看 Java 进程 pid
  2) jstack -l <pid> > dump.txt    导出线程栈（-l 附带锁的附加信息）
  3) 重点看三行标记：
       Found one Java-level deadlock:      <- jstack 自带死锁检测，会直接圈出来
       ...
       Java stack information for the threads listed above:
  4) 或用 grep 过滤关键行："BLOCKED" / "waiting to lock" / "locked" / "deadlock"
```

真实死锁 dump 长这样（读它的能力 = 面试加分项）：

```
"Thread-1" #12 prio=5 os_prio=0 tid=0x000000001929a800 nid=0x34d8 waiting for monitor entry [0x19d7f000]
   java.lang.Thread.State: BLOCKED (on object monitor)
        at chapter01.DeadLockDemo$2.run(DeadLockDemo.java:42)
        - waiting to lock <0x00000000d614d2a0> (a java.lang.String)   <- 想要却被 Thread-0 拿着
        - locked <0x00000000d614d2d0> (a java.lang.String)            <- 自己已经拿着

"Thread-0" #11 prio=5 os_prio=0 tid=0x0000000019298000 nid=0x183c waiting for monitor entry [0x19c7f000]
   java.lang.Thread.State: BLOCKED (on object monitor)
        at chapter01.DeadLockDemo$1.run(DeadLockDemo.java:31)
        - waiting to lock <0x00000000d614d2d0> (a java.lang.String)
        - locked <0x00000000d614d2a0> (a java.lang.String)

Found 1 deadlock.
```

其它 JVM 侧工具箱：`jconsole` / `jvisualvm`（图形化死锁检测）、`jcmd <pid> Thread.print`（jstack 的现代替代品）、`jstat -gcutil`（看 GC 压力）、`jmap -histo:live`（任务对象堆积）、`JFR` / `async-profiler`（火焰图定位锁竞争热点）`[补充]`。

### 11.4 排查手段：Android 侧

| 手段 | 获取方式 | 适用场景 |
| --- | --- | --- |
| ANR traces.txt | `/data/anr/traces.txt` 或 `adb bugreport`；ANR 时 AMS 向进程发 `SIGQUIT`，ART 的 SignalCatcher 线程接管并 dump 所有线程栈 | ANR 定性：看 main 线程栈顶卡在哪、`held by` 谁、`waiting on` 什么锁 |
| `adb shell kill -3 <pid>` | 手动触发 ART 的 SignalCatcher dump（等价于 ANR） | 无 ANR 但怀疑卡死，主动取样 |
| Android Studio App Inspection / CPU Profiler Thread 视图 | 实时线程列表 + 状态时间线 | 开发期定位线程膨胀、某线程长期 RUNNING |
| Android Studio Database/Profiler -> Allocation tracker | 定位 Thread 泄漏（Activity 已被回收但线程仍持有） | 内存泄漏归因 |
| StrictMode | `detectDiskReads/Writes`、`detectNetwork`、`penaltyDeath` | 主线程 IO / 网络（ANR 预防） |
| BlockCanary / Matrix Trace Canary | 基于 Looper Printer 的消息耗时插桩 + 采样堆栈 | 线上慢消息、ANR 前置埋点 |
| Perfetto / System Trace | 系统级 trace：`sched`、`binder`、`freq` 段 | CPU 大核小核迁移、Binder 阻塞、锁竞争的系统级归因 |

**线程 dump 的一分钟读法**（Android 版）：

1. 先找 `"main" prio=5 tid=1` —— 看它处于什么状态，栈顶在干么。
2. 若 `Blocked` 或 `Waiting`，找 `- waiting to lock <0x...> held by thread N`。
3. 跳到 thread N —— 若 N 反过来等你，死锁成立。
4. 若 main 在 `Native` 的 `epoll_wait` / `Object.wait` 且消息队列已空 => 空闲休眠，不是问题。
5. 若 main 停在 `Native` 的 Binder transaction => 卡在服务端（ServiceManager / system_server 慢了）。

### 11.5 死锁处理的现实

书上的话说得很透：**并发程序一旦死锁，往往没有特别好的办法，很多时候只能重启应用**。所以重心必须放在"预防 + 可观测"：

- 统一加锁顺序（给锁对象定编号 / 优先级 id）。
- 用 `tryLock(timeout)` 替代裸 synchronized。
- 数据库锁：加锁和解锁必须在同一个连接里，否则解锁失败不释放。
- 业务上：给所有异步操作加超时 & 取消路径。
- 观测：给线程池起名字（自定义 `ThreadFactory`），这样 dump 里一眼看出归属。

---
## 面试宝典

> 20 道高频深度题，每题给到能撑满 3~5 分钟回答的完整要点。

### Q1 volatile 和 synchronized 有什么区别？volatile 能替代 synchronized 吗？

不能。三条主线：① 本质不同 —— volatile 是变量修饰符，靠 lock 前缀指令 + 内存屏障；synchronized 是 JVM 关键字，靠对象头的 Mark Word 与 Monitor（monitorenter/monitorexit 或 ACC_SYNCHRONIZED）。② 能力不同 —— volatile 只保证可见性 + 单个读/写的原子性 + 禁止特定重排序，**不保证复合操作（v++）的原子性**，也不会让线程阻塞；synchronized 三者全保，但会阻塞。③ 语义高度一致 —— volatile 写 ≈ 锁释放，volatile 读 ≈ 锁获取，二者都能建立 happens-before。适用边界：volatile 适合"单写多读 + 状态发布"，需要互斥/复合操作就上锁。

### Q2 volatile 是怎么实现的？插入了哪些内存屏障？

两层：编译期 JMM 规定屏障插入规则 —— volatile 写之前 StoreStore、写之后 StoreLoad；volatile 读之后 LoadLoad + LoadStore。运行期在 x86 上 volatile 写实际生成 `lock addl $0x0,(%rsp)`，`lock` 前缀做两件事：把当前处理器缓存行写回主存、使其他 CPU 缓存同一地址的缓存行失效；同时它兼具 StoreLoad 的全屏障效果。x86 只需要这一条 StoreLoad（因为 Load-Load/Load-Store/Store-Store 本身就不重排），这也是为什么 volatile 写在 x86 上比读贵得多。

### Q3 说说 synchronized 的锁升级过程，Mark Word 各阶段存了什么？

四态：**无锁(001)** -> **偏向锁(101)** -> **轻量级锁(00)** -> **重量级锁(10)**。Mark Word 是复用字段：无锁存 hashcode+分代年龄；偏向存 threadId+epoch；轻量存指向栈帧 Lock Record 的指针；重量存指向 ObjectMonitor 的指针；GC 标记为 11。流程：首次进入 CAS 写入 threadId 变成偏向；出现第二个线程竞争时在安全点撤销偏向；双方用 CAS 把自己的 Lock Record 指针写进 Mark Word，成功者得轻量锁，失败者自旋（JDK6 是自适应自旋）；自旋失败则膨胀成重量级锁，线程进 EntryList 并 park。只有到重量级锁才会发生用户态/内核态切换。补充口径：JDK 15 起偏向锁默认关闭，JDK 18 后相关代码被移除。

### Q4 synchronized 和 ReentrantLock 怎么选？

决策点：① **要不要可中断/可超时** —— 需要就 ReentrantLock（`lockInterruptibly`/`tryLock(timeout)`），synchronized 申请不到就死等，连释放已有资源的能力都没有，无法破坏"不可抢占"。② **要不要公平性/多个等待队列** —— ReentrantLock 支持公平锁和多个 Condition（一个 Object 只有一组 wait set，没法区分 notFull/notEmpty）。③ **异常安全** —— synchronized 异常自动释放锁，ReentrantLock 必须 finally unlock；且**加锁语句不要放进 try**（获取阶段抛异常时会 unlock 一把没拿到的锁）。④ 性能 —— JDK6 优化后二者在同一量级，低争用 synchronized 甚至更好（JIT 会做锁消除/锁粗化），所以"为了性能"不是换锁的理由。默认建议：JDK 原生优先 synchronized（简洁、自动释放、可被 JIT 优化、dump 里 monitor 信息可读性更好），需要高级能力才用 Lock。

### Q5 AQS 的原理是什么？为什么它是 JUC 的地基？

一句话：一个 `volatile int state` + 一个 FIFO 的 CLH 变体双向同步队列 + 模板方法。核心流程 `acquire`：先 hook `tryAcquire` 抢 state，失败则 `addWaiter` 把当前线程包成 Node CAS 挂到队尾，再进 `acquireQueued` 自旋 —— 只有前驱是 head 的线程才有权 tryAcquire（保证 FIFO），失败就 `shouldParkAfterFailedAcquire` 给前驱打 SIGNAL 标记然后 `LockSupport.park`。释放时 release -> unparkSuccessor 从 tail 往前找最近的非 CANCELLED 后继并 unpark。之所以是地基：ReentrantLock、Semaphore、CountDownLatch、ReentrantReadWriteLock、以及 ThreadPoolExecutor.Worker（被当成"不可重入独占锁"用）全部建在它之上。注意共享模式（tryAcquireShared 返回 >=0）要额外做 `setHeadAndPropagate` 传播唤醒。

### Q6 ReentrantLock 的公平锁和非公平锁差在哪？为什么默认非公平？

差异只有一行：公平版在 CAS 前多调用 `hasQueuedPredecessors()`（判断队列里是否有更早的请求者）。非公平的好处是**吞吐高**：刚释放锁的线程如果立刻有新线程进来，可以直接接管，避免一次"唤醒 + 上下文切换"；而公平锁几乎每次都要 park 队首线程再 unpark，切换成本大。代价是非公平可能出现饥饿。实测上非公平吞吐通常显著高于公平。默认非公平正是这一权衡的结果 —— 只要没有强顺序要求，就用非公平。

### Q7 什么是 CAS？它有什么问题？

CAS 是"内存值 V = 期望值 A 则改为新值 B"的原子操作，Java 侧走 `Unsafe.compareAndSwapInt` -> CPU `cmpxchg`（带 lock 前缀才保证原子）。三大问题：① **ABA** —— 值从 A 变 B 又变回 A，CAS 判断通过但语义已变，用 `AtomicStampedReference`（版本戳）解决；② **自旋开销** —— 高争用下大量失败重试空烧 CPU，可用 pause 指令缓和，**争用很高时应改用阻塞锁**（阻塞线程不再争抢，反而不占带宽）；③ **只能原子一个共享变量** —— 用 `AtomicReference` 封装成对象，或加锁。另外一个实战坑：`AtomicInteger` 在高争用下不如 `LongAdder`（分段 CAS）。

### Q8 为什么 DCL 单例必须加 volatile？还有别的写法吗？

因为 `sInstance = new Singleton()` 的三步（分配内存 -> 初始化对象 -> 写引用）中，第 2 步和第 3 步会被 JIT/CPU 重排序。此时 B 线程第一次判 null 失败后拿到的是"已发布但未初始化"的对象引用，直接访问就可能 NPE 或读到半成品。加 volatile 通过 StoreStore/StoreLoad 屏障禁止 2 与 3 重排，并保证发布对所有线程可见。替代方案：**静态内部类 Holder**（JVM 类初始化阶段自带唯一初始化锁 LC，天然线程安全 + 懒加载），它更简洁但只能用于静态字段。还有更狠的：**枚举单例**（还能防反射和反序列化破坏）。取舍：DCL+volatile 可作用于实例字段，Holder 最省事，正常初始化 > 延迟初始化。

### Q9 ThreadLocal 为什么会发生内存泄漏？怎么避免？

根因：`Thread.threadLocals`（ThreadLocalMap）的 Entry **key 是弱引用、value 是强引用**。当外部不再持有 ThreadLocal 实例，key 会被 GC 成 null，但这条链 `Thread -> threadLocals -> Entry -> value` 仍然强引用着 value；如果线程是线程池里长期存活的工作线程，value 就永远回收不了。而且这还会导致**脏数据串味**（下次任务 get 到上次任务的残留）。避免：① `finally` 里显式 `remove()`；② 尽量 `static final` 声明 ThreadLocal 避免自身被回收；③ 别在 value 里持有 Activity/Context；④ 线程池里尤其要注意。补充：key 用弱引用其实是"减损设计" —— 让 key 变 null 后，`get/set/remove` 的启发式清理（expungeStaleEntry 等）才有机会把 value 也拔掉。

### Q10 ThreadLocal 在 Android 里用在哪？

最典型是 `Looper`：`static final ThreadLocal<Looper> sThreadLocal`，`prepare()` 里先 get 判 null（非空则抛 "Only one Looper may be created per thread"），再 set。由此得到：一个线程只能有一个 Looper；Looper 天然线程隔离；`Looper.myLooper() == Looper.getMainLooper()` 是可靠的"是否主线程"判断；主 Looper 的 `quitAllowed=false` 不可退出。另外 Choreographer、ViewRootImpl 的部分 per-thread 状态也用类似思路。Android 上没有 `TransmittableThreadLocal`，父子线程传值不可靠（线程池里线程复用导致 `InheritableThreadLocal` 也失效）。

### Q11 线程池 execute() 的完整流程是什么？

背四步：① workerCount < corePoolSize -> `addWorker(task, true)` 建核心线程立刻执行；② 没达到 core 且 RUNNING -> `workQueue.offer(task)` 入队；③ 入队失败（队列满）且 workerCount < maximumPoolSize -> `addWorker(task, false)` 建非核心线程；④ 再失败 -> `RejectedExecutionHandler`。源码里还有两处防御：入队成功后**二次 recheck**（若已不是 RUNNING 就 remove+reject；若 workerCount==0 则补一个 worker）。经典算例：队列 10、core 3、max 6、来 20 个任务 -> 1,2,3 立刻跑；4~13 入队；队列满后 14,15,16 被非核心线程拉出执行；17~20 被拒绝。

### Q12 ThreadPoolExecutor 的 ctl 是什么？为什么这么设计？

`ctl` 是一个 `AtomicInteger`，高 3 位存运行状态（RUNNING=-1<<29 < SHUTDOWN=0 < STOP < TIDYING < TERMINATED，升序便于用数值比较判断），低 29 位存 workerCount（上限约 5.3 亿）。用 `runStateOf`/`workerCountOf`/`ctlOf` 拆包打包。设计价值：**用一个 CAS 同时原子地修改状态和线程数**，避免"两个变量各自的可见性/原子性"带来的竞态 —— 这是 Doug Lea 的经典优化。顺带解释为什么状态用负数做 RUNNING：-1 的补码左移 29 位正好是最高三位 111，且天然比 SHUTDOWN(000) 小。

### Q13 线程池的线程是怎么复用的？什么时候被回收？

复用靠 `runWorker` 的 `while (task != null || (task = getTask()) != null)` 循环，worker 跑完 firstTask 后不断从队列取新任务。回收靠 `getTask()` 里的判据：`boolean timed = allowCoreThreadTimeOut || wc > corePoolSize;` 为真时用 `poll(keepAlive)`，超时返回 null -> runWorker 退出 -> processWorkerExit；核心线程默认 `take()` 永久阻塞不会被回收，除非 `allowCoreThreadTimeOut(true)`。另一个知识点：Worker 继承 AQS 做成**不可重入独占锁**，`shutdown()` 只对 `tryLock` 成功（state==0，即空闲）的 worker 发 interrupt，这样正在执行的任务不会被打断。

### Q14 为什么不建议用 Executors 创建线程池？怎么正确创建？

因为它们的默认值会埋雷：`newFixedThreadPool`/`newSingleThreadExecutor` 用**无界** `LinkedBlockingQueue`，任务堆积 -> OOM；`newCachedThreadPool` max 是 `Integer.MAX_VALUE` 且用 SynchronousQueue，突发流量会无限建线程 -> OOM（线程栈） + CPU 打满；`newScheduledThreadPool` 同理无限 max。正确做法：直接 new ThreadPoolExecutor，**显式指定** core/max/keepAlive/有界队列/自定义 ThreadFactory（给线程起名字，dump 时才好排查）/拒绝策略（生产建议自定义：记日志 + 报警 + 落盘降级）。

### Q15 线程池核心线程数该怎么定？有公式吗？

先分任务性质：CPU 密集 -> N 或 N+1；IO 密集 -> 粗略 2N，更精细用 Brian Goetz 的 `Nthreads = Ncpu * Ucpu * (1 + W/C)`（W 是等待时间，C 是计算时间，靠采样/profile 得到）；混合 -> 拆两个线程池。然后再做**资源上限倒推**：线程池再大，也别超过 DB 连接池数、带宽/IO 上限允许的量；IO 密集不是越大越好，线程数过多会让大部分线程排队还要额外付出上下文切换的代价。最后用压测校准，并配上有界队列 + 队列积压量/活跃线程数的监控告警。记住一句话：**很多时候瓶颈在架构（缓存、背压、拆分），不在线程池参数**。

### Q16 ConcurrentHashMap 在 JDK 7 和 JDK 8 有什么区别？

JDK 7 是 **Segment 分段锁**：Segment 继承 ReentrantLock，默认 16 段，每段一个独立小 HashMap，写只锁命中的段、读几乎无锁（volatile value + UNSAFE），size 先两次无锁试探不一致才全锁。缺点是并发度被 segment 数量锁死。JDK 8 改为 **Node 数组 + CAS + synchronized + 红黑树**：和 HashMap 1.8 同构，桶空则 CAS 无锁插入，冲突则 synchronized 锁桶首节点，冲突 >= 8 且表长 >= 64 树化为 TreeBin（查询 O(n) -> O(log n)），扩容后 <= 6 退化；扩容支持**多线程协作迁移**（遇到 MOVED hash 的节点就帮忙 transfer）；size 用 baseCount + CounterCell[] 分片计数（LongAdder 思想）。其他要点：key/value 都不允许 null；size 只是估计值。

### Q17 HashMap 为什么线程不安全？JDK 8 之后是不是就能并发用了？

JDK 7 并发 put 触发 resize 时多个线程同时 rehash，会把链表接成**环形结构**，之后 get 到该桶 next 永远不为 null，导致死循环 + CPU 100%。JDK 8 改成尾插（保持相对顺序）修掉了成环，但仍然会**丢数据**（并发赋值互相覆盖）以及 size 不一致等问题，所以**绝对不能**在并发环境下用裸 HashMap。解决：ConcurrentHashMap / Collections.synchronizedMap（后者方法级 synchronized，吞吐低且有复合操作问题）。

### Q18 线程有哪些状态？JUC 的 Lock 抢不到锁是 BLOCKED 还是 WAITING？

六态：NEW、RUNNABLE（JVM 把 OS 的就绪和运行合并）、BLOCKED、WAITING、TIMED_WAITING、TERMINATED。**答案是 WAITING**（或 TIMED_WAITING）：因为 JUC 的 Lock 底层走 `LockSupport.park()`；只有抢 synchronized 的 monitor 失败才是 BLOCKED。这个结论可以直接在 jstack 里验证 —— 这也是"看 dump 判断锁类型"的基本功。延伸：`wait()`/`join()` 也是 WAITING，`sleep(t)`/`wait(t)`/`join(t)`/`parkNanos` 是 TIMED_WAITING。

### Q19 怎么排查死锁？线上该怎么办？

理论：四个必要条件（互斥 / 占有且等待 / 不可抢占 / 循环等待），破坏其一即可 —— 工程上最实用的是**按序申请**（给资源编号，先小后大）和 **tryLock(timeout) 主动释放**。排查 JVM 侧：`jps` 拿 pid -> `jstack -l <pid> > dump.txt` -> 找 "Found one Java-level deadlock" 段，或 grep "BLOCKED"/"waiting to lock"/"locked"，按 `waiting to lock <0x...> held by thread N` 形成环即可确认。也可用 `jcmd <pid> Thread.print`、jconsole 的死锁检测、async-profiler/JFR 火焰图。Android 侧：ANR 时 AMS 发 `SIGQUIT`，ART SignalCatcher 输出所有线程栈到 `/data/anr/traces.txt`（`adb bugreport` 拉取），也可 `adb shell kill -3 <pid>` 主动触发；读法是先看 main 线程栈顶与 `held by`/`waiting on`，若 main 在 native 的 Binder transaction 则锅在服务端（system_server）。

### Q20 Android 有哪些线程方案？AsyncTask 有什么坑？

方案取舍：Thread/裸 Runnable（一次性）、HandlerThread（Thread + Looper，**串行**、可复用、必须手动 quit）、AsyncTask（已 deprecated，SerialExecutor 串行 + THREAD_POOL_EXECUTOR 真执行 + 主线程 Handler 回调）、IntentService（HandlerThread 串行，跑完自停，API 30 deprecated，建议 WorkManager）、自建 ThreadPoolExecutor（通用首选）、Kotlin 协程（现代，结构化并发）。AsyncTask 的坑：① **cap = 128 + (2N+1)**，超载直接 AbortPolicy 抛异常；② 3.0 起默认串行（历史版本行为三次变动）；③ 类加载/创建/execute 都必须在主线程，且**一个实例只能 execute 一次**；④ `cancel()` 底层只是 interrupt，**不可靠**；⑤ 内部类持有 Activity -> 任务没停 -> Activity 泄漏；⑥ 只适合秒级短任务。另一个常考点：主线程 `Looper.loop()` 死循环不会 ANR，因为 `queue.next()` 无消息时 native 层 `epoll_wait` 阻塞休眠不烧 CPU；ANR 是某个消息执行太久导致后续消息超时。

### Q21 加分题：happens-before 是"先行发生"吗？

不是。JSR-133 的定义是：**如果 A happens-before B，那么 A 的执行结果对 B 可见，且 A 排在 B 之前**；而"两个操作存在 hb 关系，并不意味着实现必须按这个顺序执行" —— 只要重排后的结果与按 hb 顺序执行一致，重排就合法。所以 hb 本质上是对结果可见性的承诺，而非对物理执行顺序的强制；它与 as-if-serial 是同一枚硬币的两面：前者管正确同步的多线程程序，后者管单线程程序。能把这句说出来，基本就能判定候选人对 JMM 是真懂还是背过。

---

## 面试追问补充：02-Java并发与线程

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：02-Java并发与线程 的核心抽象是什么，边界在哪里？**  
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

