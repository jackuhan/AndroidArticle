原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483950&idx=1&sn=fcfad9cbae500d2598f8ccb626c4546a&chksm=c3d6b76bf4a13e7db4248a782c91b929c7b7c92b77ffddd5fb9ca73aa3ce993e291f87242928

# Android设计模式4 - 原型模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-08-12 07:00

![封面图](Android设计模式4_-_原型模式_img_02.jpg)


## 生活故事引入

想象你在制作 PPT 演示文稿。

假设你已经精心设计好了一张包含复杂的背景配色、公司 Logo、统一字体格式和排版样式的“产品介绍页”。现在你需要制作第二张、第三张类似的产品页，你会怎么做？

- **笨办法（重新创建）**：新建一张空白幻灯片，重新设置背景色，重新插入 Logo，重新调整边距，重新选字体……一步错全盘皆输，效率极低。
- **原型模式（复制粘贴）**：直接在左侧缩略图右键点击 **“复制幻灯片（Ctrl+C / Ctrl+V）”**，瞬间克隆出一模一样的新幻灯片，然后再把里面的文字内容改掉。

在写代码时，如果创建一个对象需要经过**复杂的数据库查询、频繁的磁盘 I/O 或繁琐的初始化计算**，直接 `new` 重新走一遍构造流程开销非常昂贵。

**原型模式（Prototype Pattern）** 的核心思想就是：**通过复制现有的对象实例（原型）来创建全新的对象，避开高昂的构造开销。**

## 一张图秒懂模式

说到原型模式，最绕不开的核心点就是 **拷贝的深度与安全策略**：

![](Android设计模式4_-_原型模式_img_01.png)

| 角色 | 含义 | 类比 |
| --- | --- | --- |
| **Prototype（原型接口）** | 声明 `clone()` 方法，定义“可复制”的契约 | 复印机说明书 |
| **ConcretePrototype（具体原型）** | 真正被复制的对象，实现克隆逻辑 | 那本学霸笔记 |
| **Client（客户端）** | 调用 `clone()` 获取副本，而不是用 `new` | 排队复印的同学 |

## 原型拷贝的三种核心形态

| 拷贝类型 | 基本数据类型（int/boolean 等） | 引用数据类型（对象/集合 等） |
| --- | --- | --- |
| 1. 浅拷贝 (Shallow) | 复制具体数值（两边修改互不影响） | 仅仅复制引用地址（两边指向同一个对象！） |
| 2. 深拷贝 (Deep) | 复制具体数值（两边修改互不影响） | 递归创建新对象并复制（彻底隔离，完全独立） |
| 3. 保护性拷贝 (Protective) | 复制具体数值（互不影响） | 将内部私有对象 clone 一份副本返回给外部，外部无论怎么修改副本，都不会破坏内部原本的数据安全。 |

## Android Framework 真实案例

在 Android 开发中，当你想要复制一个现有的 `Intent` 页面跳转意图（比如在发送广播、创建 `PendingIntent` 或在多处复用相同的 Action/Data 配置时），你绝对不需要一个个手动 `intent.setAction()` 去重新配置。`Android 系统在 Intent` 和 `Bundle` 中都完美实现了原型模式：

1. `Intent.clone()` / `new Intent(Intent o)`：实现 Intent 及其内部数据对象的深/浅混合精准拷贝。
2. `Bundle` 拷贝构造函数：通过克隆现有的键值对 Map 快速复制数据载体。

## Framework 源码解析

让我们深入 Android Framework 源码，看看 `Intent` 和 `Bundle` 是如何通过“保护性拷贝”与“深拷贝”来实现原型模式的：

### 1. `Intent.clone()` 入口

在 Android 源码中，`Intent` 实现了 Java 的 `Cloneable` 接口：

```
// android.content.Intent.java

public class Intent implements Parcelable, Cloneable {

    // 实现了 Cloneable 接口重写的 clone() 方法
    @Override
    public Object clone() {
        // 调用拷贝构造函数，通过原型生成新实例
        return new Intent(this);
    }

    /**
     * 原型模式核心：拷贝构造函数（Copy Constructor）
     */
    public Intent(Intent o) {
        // 1. 基本数据类型与不可变对象（String, Uri, ComponentName）：直接浅拷贝（地址共享是安全的）
        this.mAction = o.mAction;
        this.mData = o.mData;
        this.mType = o.mType;
        this.mPackage = o.mPackage;
        this.mComponent = o.mComponent;
        this.mFlags = o.mFlags;
        this.mContentUserHint = o.mContentUserHint;

        // 2. 集合对象（ArraySet）：进行深拷贝，重新 new 容器以隔离引用
        if (o.mCategories != null) {
            this.mCategories = new ArraySet<>(o.mCategories);
        }

        // 3. 复杂的 Bundle 参数对象：递归调用 Bundle 的拷贝构造函数（深拷贝）
        if (o.mExtras != null) {
            this.mExtras = new Bundle(o.mExtras);
        }

        if (o.mSelector != null) {
            this.mSelector = new Intent(o.mSelector);
        }
    }
}
```

### 2. `Bundle` 的深浅拷贝实现

`Intent` 内部的 `mExtras` 是一个 `Bundle`。看看 `Bundle` 是如何递归完成深拷贝的：

```
// android.os.Bundle.java

public final class Bundle extends BaseBundle implements Cloneable, Parcelable {

    /**
     * Bundle 的拷贝构造函数
     */
    public Bundle(Bundle copy) {
        super(copy); // 触发父类 BaseBundle 的拷贝逻辑
        this.mHasFds = copy.mHasFds;
        this.mFdsKnown = copy.mFdsKnown;
    }

    @Override
    public Object clone() {
        return new Bundle(this);
    }
}

// android.os.BaseBundle.java
public class BaseBundle {

    // 父类处理核心 Map 数据的复制
    BaseBundle(BaseBundle copy) {
        // 将原 Bundle 内部的 ArrayMap 拆解并浅/深复制到新实例中
        if (copy.mMap != null) {
            this.mMap = new ArrayMap<>(copy.mMap);
        } else {
            this.mMap = null;
        }
    }
}
```

## 深拷贝与保护性拷贝流转图

| 字段 | 原始 Intent 对象 (Prototype) | 克隆行为 | 克隆后的 Intent 对象 (New Instance) |
| --- | --- | --- | --- |
| `mAction` | `"android.intent"` | 浅拷贝引用 | `"android.intent"` |
| `mCategories` | `[CatA, CatB]` | 重新 `new` → 独立容器 | `[CatA, CatB]` |
| `mExtras` | `Bundle A` | 递归 `clone` → 独立 Bundle | `Bundle B` |

**为何 String/Uri 只做浅拷贝？** 因为 Java 中 `String` 和 Android 中 `Uri` 都是**不可变对象（Immutable）**！不可变对象天生线程安全，外部无法篡改其内容，因此直接共享引用既省内存又绝对安全。

## 为什么这样设计

1. **大幅提升性能（性能优异）** 在内存中通过二进制流或直接字段复制的方式克隆一个对象，比从头执行复杂的构造函数（特别是涉及读取磁盘文件、XML 解析、网络拉取配置时）要快几个数量级。
2. **隔离数据变化，提供安全保障（保护性拷贝）** 当组件需要向外部暴露内部某个只读配置对象时，如果直接把内部对象引用传出去，外部很可能会无意间修改属性，打破内部状态一致性。采用原型模式返回一个 `clone()` 副本，能做到彻底的数据安全隔离。
3. **简化复杂对象的创建过程** 当一个对象已经处于某种特定状态（如填充了 20 个参数的表单），如果需要创建一个仅有 1 个参数不同的新对象，原型模式让你只需“克隆 + 微调”，极大地简化了业务代码。

## Android 中的更多应用

1. `Paint.set(Paint src)`： 自定义 View 中绘制图形时，`Paint`（画笔）包含大量的颜色、抗锯齿、阴影、笔触样式等属性。通过 `set()` 方法可以直接将另一支画笔的属性完全克隆过来。
2. `Matrix.set(Matrix src)`： 图形变换中的矩阵对象，复制现有的旋转、缩放、平移矩阵状态。
3. `ArrayList.clone()` / `HashMap.clone()`： Java 集合框架提供的标准克隆方法，常用于需要对集合数据进行暂存、快照（Snapshot）或安全遍历的场景。

## 一分钟识别该设计模式

当你看到代码符合以下特征，即可判定为**原型模式**：

1. 类实现了 `Cloneable` 接口，并重写了 `Object.clone()` 方法。
2. 类中提供了 拷贝构造函数（如 `public Intent(Intent other)` 或 `public Bundle(Bundle other)`）。
3. 存在类似 `copy()`、`duplicate()`、`newInstance(existingObj)` 的显式复制方法。

## 一句话总结

**“复制粘贴造对象”——避开繁琐的初始化消耗，用浅拷贝与深拷贝灵活隔离数据，写出既安全又高效的代码！**
