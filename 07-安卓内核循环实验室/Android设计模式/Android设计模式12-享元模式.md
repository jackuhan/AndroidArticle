原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483981&idx=1&sn=f2c0ffe16ffad66035c834df511a5d78&chksm=c3d6b708f4a13e1e19b70763ec3e0ccb24c16989cd809f38d9bf10f8bae21f24ac49c994ed2e

# Android设计模式12-享元模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-08-26 09:30

![封面图](Android设计模式12-享元模式_img_03.jpg)


在 Android 开发中，性能优化永远是核心课题之一，而内存管理更是其中的重中之重。如果程序在短时间内频繁创建和销毁大量小对象，极易引发**内存抖动（Memory Churn）**，进而频繁触发垃圾回收（GC），造成界面卡顿甚至掉帧。

为了解决这个问题，Android 系统源码中大量运用了一个极其重要的结构型设计模式——**享元模式（Flyweight Pattern）**。从我们每天都在用的消息机制 `Message.obtain()`，到触摸事件 `MotionEvent.obtain()`，再到 `Integer.valueOf()` 的常量池，背后都贯穿着享元模式的核心哲学：“**共享复用，绝不浪费**”。

## 生活故事引入

假设你是一家 1000 人科技公司的行政负责人。公司提倡绿色出行，每天有数百名员工需要往返于园区内的不同楼栋之间。

- **方式 A（每次 `new`）**：公司为每个员工都单独购买一辆专用自行车（每次需要出行就 `new Bicycle()`）。

- **后果**：公司需要买 1000 辆车，采购成本极高；园区停车场被挤爆（**内存溢出 OOM**）；而绝大多数时间里，80% 的自行车都在闲置（**内存浪费**）。

- **方式 B（享元模式共享池）**：公司在园区设立一个“共享单车池”，只采购 50 辆公共单车。

- **运作**：员工需要去另一栋楼时，直接从单车池取出一辆车（`obtain()`）；到达目的地后，将车归还到池子里（`recycle()`），供下一个员工继续使用。
- **结果**：用 50 辆车的成本和场地，完美满足了 1000 人的出行需求！

在这个故事中，**单车本身**（车架、轮子）是可以被所有人复用的，这被称为**内部状态（Intrinsic State）**；而**骑车的人、骑行路线、目的地**是因人而异、动态变化的，这被称为**外部状态（Extrinsic State）**。

这就是**享元模式**的核心本质：**通过共享技术有效地支持大量细粒度对象的复用，避免因频繁创建重复对象而挤爆内存。**

## 一张图秒懂模式

享元模式通过区分“内部状态”与“外部状态”，将可复用的对象统一托管在享元工厂（或对象池）中：

![享元模式](Android设计模式12-享元模式_img_01.png)

享元模式| 角色 | 职责 | 共享单车类比 | Android Message 类比 | **Flyweight（享元接口）** | 定义可共享对象的统一接口 | “单车”的使用规范 | `Message`    类 | **ConcreteFlyweight（具体享元）** | 真正被共享的对象 | 那辆黄色的共享单车 | 池中的 `Message`    对象 | **FlyweightFactory（享元工厂）** | 管理对象池，有则复用、无则创建 | 共享单车的调度中心 | `Message.obtain()`    方法 | **Client（客户端）** | 从工厂获取并使用享元对象 | 扫码骑车的你 | 调用 `obtain()`    的代码

#### 核心三要素：

1. **Flyweight（抽象享元类）**：定义出对象的抽象接口，可以接收外部状态作为参数传入。
2. **ConcreteFlyweight（具体享元类）**：实现抽象接口，内部保存不随环境改变的**内部状态**。
3. **FlyweightFactory（享元工厂）**：负责创建和管理享元池（对象池）。当客户端请求对象时，工厂先检查池中是否存在，若存在则直接返回，若不存在则创建新实例并放入池中。

#### 核心概念：内部状态 vs 外部状态

| **状态类型** | **概念定义** | **在 Message 中的体现** |
| --- | --- | --- |
| **内部状态 (Intrinsic State)** | 独立于具体场景，存储在对象内部，不会随环境改变，**可以共享**。 | `Message`    对象本身分配的内存空间、链表指针 `next` |
| **外部状态 (Extrinsic State)** | 随环境和业务变化，不能共享，必须在具体使用时**动态设置**。 | `what`    (消息码)、`arg1`    / `arg2`    (参数)、`obj`    (数据载体)、`target`    (Handler) |

## Android Framework 真实案例

在 Android 应用运行过程中，UI 线程的消息循环（`Looper` / `Handler` / `MessageQueue`）每秒钟都在处理极其庞大的 `Message` 对象——用户的每一次点击、屏幕的每一次刷新（VSYNC 信号）、网络回调、组件生命周期切换，本质上都是在发送和处理 `Message`。

如果每次发送消息都调用 `new Message()`：

- 界面滑动或频繁交互时，每秒钟可能产生数百个短命的 `Message` 对象。
- 内存中会充斥着大量结构相同但生命周期极短的内存块，直接引发**内存抖动**。
- 触发系统频繁执行 GC 卡顿（Garbage Collection），直接导致应用掉帧。

Android 团队给出的解法是：**在 `Message` 类内部维护一个无锁的单链表复用池（Message Pool）**。开发者通过 `Message.obtain()` 拿取复用消息，处理完毕后系统自动调用 `recycle()` 归还消息，实现零内存浪费！

## Framework 源码解析

我们先看一下**传统享元模式的标准定义代码**，再对比 **Android 系统 **`Message`** 的源码落地实现**。

#### 1. 传统享元模式的标准实现方式

```
// 1. 抽象享元类
public interface Shape {
    void draw(int x, int y); // x, y 为外部状态
}

// 2. 具体享元类（例如共享圆形）
public class Circle implements Shape {
    private String color; // 内部状态（颜色相同可共享）

    public Circle(String color) {
        this.color = color;
    }

    @Override
    public void draw(int x, int y) {
        System.out.println("绘制 " + color + " 颜色的圆，坐标：(" + x + ", " + y + ")");
    }
}

// 3. 享元工厂类
public class ShapeFactory {
    private static final Map<String, Shape> circleMap = new HashMap<>();

    public static Shape getCircle(String color) {
        Circle circle = (Circle) circleMap.get(color);
        if (circle == null) {
            circle = new Circle(color);
            circleMap.put(color, circle);
            System.out.println("创建新的 " + color + " 颜色圆");
        }
        return circle;
    }
}
```

#### 2. Android `Message` 源码深度剖析

Android 的 `Message` 没有使用 `HashMap`，而是选择了一种更轻量、无任何额外包装对象的**单链表结构**来实现复用池。

##### 步骤 ①：单链表池的结构定义

在 `android.os.Message` 中定义了如下静态变量：

```
public final class Message implements Parcelable {
    public int what;
    public int arg1;
    public int arg2;
    public Object obj;
    Handler target;
    
    // 充当单链表指针
    /*package*/ Message next;

    // 静态同步锁对象
    private static final Object sPoolSync = new Object();
    // 链表头节点（指向池中第一个可用的 Message）
    private static Message sPool;
    // 当前池中的对象数量
    private static int sPoolSize = 0;
    // 消息池的最大容量上限（默认 50 个）
    private static final int MAX_POOL_SIZE = 50;
}
```

##### 步骤 ②：`Message.obtain()` 获取复用对象

当外部调用 `Message.obtain()` 时，优先从链表头部取出节点，避免 `new` 内存开销：

```
public static Message obtain() {
    synchronized (sPoolSync) {
        if (sPool != null) {  //池子里有对象吗？
            // 1. 从链表头部取出复用对象
            Message m = sPool;
            sPool = m.next;
            m.next = null; // 断开链表引用
            m.flags = 0;   // 清空标志位
            sPoolSize--;   // 数量减一
            return m;      // 返回复用实例
        }
    }
    // 2. 如果池是空的，才创建新的 Message 对象
    return new Message();
}
```

##### 步骤 ③：`Message.recycle()` 归还对象并清空状态

当 `Looper` 分发消息并由 `Handler.handleMessage()` 处理完毕后，系统会自动调用 `msg.recycleUnchecked()` 将消息清空并插回链表：

```
/*package*/ void recycleUnchecked() {
    // 1. 重置并清空所有的外部状态（非常关键！）
    flags = FLAG_IN_USE;
    what = 0;
    arg1 = 0;
    arg2 = 0;
    obj = null;
    replyTo = null;
    sendingUid = UID_NONE;
    workSourceUid = UID_NONE;
    when = 0;
    target = null;
    callback = null;
    data = null;

    // 2. 将干净的对象插回链表头部（压栈）
    synchronized (sPoolSync) {
        if (sPoolSize < MAX_POOL_SIZE) {
            next = sPool;
            sPool = this;
            sPoolSize++;
        }
    }
}
```

#### 3. 客户端的具体调用方式

```
// ❌ 错误示范：频繁直接 new，会导致内存抖动与 GC 卡顿
Message msg = new Message();
msg.what = 1;
msg.obj = "Hello";
mHandler.sendMessage(msg);

// ✅ 正确示范：使用 obtain() 优先从享元复用池中获取对象
Message msg = Message.obtain(); // 或 mHandler.obtainMessage();
msg.what = 1;
msg.obj = "Hello";
mHandler.sendMessage(msg);
```

## 调用流程图

下图展现了从客户端申请消息、填充外部状态、发送分发，到处理完毕自动回收进享元池的全过程：

![调用流程](Android设计模式12-享元模式_img_02.png)

调用流程

## 为什么这样设计

1. **零内存抖动与极佳的性能**：

在频繁发送消息的场景下，99% 的 `Message` 请求都可以直接复用内存中已有的链表节点，彻底避免了频繁在堆（Heap）上分配与销毁对象的开销，显著缓解 GC 压力。

1. **极其精妙的数据结构（无额外包装开销）**：

传统的缓存实现往往需要 `ArrayList` 或 `HashMap` 容器，这本身就会产生额外的容器对象开销。而 `Message` 巧妙地利用自身的 `next` 属性构建**单链表**，实现了一个**零额外对象占用**的高效对象池。

1. **彻底隔离内部状态与外部状态**：

在 `recycleUnchecked()` 中清空所有字段是享元模式的安全基石。这确保了下一个调用者拿到的是一张“纯洁的白纸”，绝不会发生上一条消息的数据残留污染（如脏数据泄露）的 Bug。

## Android 中的更多应用

享元模式的思想在 Java 和 Android 整个生态体系中随处可见：

#### 1. Java `Integer.valueOf(int i)` 常量池

在 Java 中，通过 `Integer.valueOf()` 创建包装类时，系统会优先返回缓存池中的对象。Integer.valueOf(100) 不会傻乎乎每次都 new 一个对象。 它先偷偷看眼“内部小本本”（缓存池）：如果这个数字在 -128 到 127 之间，直接抄个现成的给你；如果不在，才老老实实去 new 一个新的：

```
// Integer.java 源码片段
public static Integer valueOf(int i) {
    if (i >= IntegerCache.low && i <= IntegerCache.high) // 默认 -128 到 127
        return IntegerCache.cache[i + (-IntegerCache.low)];
    return new Integer(i);
}

// 示例验证
Integer a = 100; // 底层调用 valueOf valueOf()
Integer b = 100;
System.out.println(a == b); // true！指向同一个享元对象，a == b 比较的是内存地址

Integer c = 200;
Integer d = 200;
System.out.println(c == d); // false！超出了缓存范围，new 了新对象
```

#### 2. `BitmapFactory.Options.inBitmap` 内存复用

在图片加载框架（如 Glide）中，频繁加载解码 Bitmap 极易引发 OOM。通过设置 `inBitmap` 属性，Android 可以**复用已有 Bitmap 所占用的内存空间**去存储一张新的图片，这正是享元模式在重度内存对象上的典型实践。

#### 3. `RecyclerView.RecycledViewPool`

`RecyclerView` 的强大之处在于滑动列表时的极致流畅度。当列表项滑出屏幕时，`RecycledViewPool` 缓存池会将 `ViewHolder` 存入池中。当下方新项滑入屏幕时，直接取出该 `ViewHolder` 复用，只需重新绑定（`bind`）外部数据即可，无需重新创建 View 布局！

#### 4. `MotionEvent.obtain()` 触摸事件池

每一次手指在屏幕上的滑动都会产生成百上千个 `MotionEvent`。与 `Message` 类似，`MotionEvent` 内部也实现了一个静态复用池，通过 `MotionEvent.obtain()` 和 `event.recycle()` 循环利用对象。

## 一分钟识别该设计模式

当你在阅读源码或设计架构时，只要发现满足以下特征，即可快速判断为**享元模式**：

1. **核心诉求**：为了解决**大量重复/相似小对象的频繁创建导致的内存占用与性能损耗**问题。
2. **典型入口**：隐藏了构造函数（或不推荐 `new`），提供类似 `obtain()`、`valueOf()`、`acquire()` 等工厂获取方法。
3. **内部结构**：类内部持有全局静态的**对象池 / 缓存表**（如 `Chain`、`Array`、`HashMap`、`Stack`）。
4. **状态分离**：对象被取出后，需要外部手动或自动设置上下文参数（外部状态），回收时会清空状态。

## 一句话总结

**“对象重复利用，内存绝不浪费”** —— 享元模式通过**对象池**与**内部/外部状态分离**，将高频对象的创建与回收开销降至最低，是 Android 系统与顶级框架实现极致性能优化的底层基石！
