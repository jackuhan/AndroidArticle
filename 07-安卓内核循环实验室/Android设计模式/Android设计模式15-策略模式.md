原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484030&idx=1&sn=ec6b841e330e53273b345606343389ec&chksm=c3d6b73bf4a13e2de86acaa4001418b791215b0a0599650c747db0ca9eaff07642ae3d1592c2

# Android设计模式15-策略模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-01 22:21

![封面图](Android设计模式15-策略模式_img_03.jpg)


## 生活故事引入

当你打开导航 App 输入目的地时，系统通常会提供几种路线方案：“时间最快”、“距离最短”、“不走高速” 或 “避免拥堵”。

App 并没有把所有路线计算逻辑硬编码在一个巨大的 `if-else` 函数里，而是定义了一个统一的 **“路线规划策略接口”**。你点击哪种方案，系统就动态切换对应的路线计算算法。

这种 **“定义一系列算法，把它们一个个封装起来，并且使它们可以相互替换”** 的设计，就是 **策略模式（Strategy Pattern）**。它让算法的变化独立于使用算法的客户端。

## 一张图秒懂模式

![](Android设计模式15-策略模式_img_01.png)

| **角色** | **职责** | **外卖优惠类比** | **Android 动画类比** |
| --- | --- | --- | --- |
| **Strategy（策略接口）** | **定义所有算法的统一规范** | **“优惠计算”的标准** | `TimeInterpolator接口` |
| **ConcreteStrategy（具体策略）** | **真正执行的算法逻辑** | **满减券 / 折扣券 / 新用户立减** | `LinearInterpolator`    / **`AccelerateInterpolator`** / `BounceInterpolator` |
| **Context（上下文）** | **持有当前策略，并调用它** | **收银台（不管你用哪种券，它只管算）** | `ValueAnimator（它只管调用插值器计算）` |
| **Client（客户端）** | **决定用哪个策略，注入到Context** | **你（选最便宜的优惠方案）** | 开发者（设置 `anim.interpolator = xxx）` |

## Android Framework 真实案例

在 Android 属性动画框架（Property Animation）中，`ValueAnimator` 负责控制动画的播放进度。

假设我们要让一个球移动，匀速移动、先慢后快移动、或者像弹珠一样弹跳移动，动画时间都是 2 秒。`ValueAnimator` 如何决定每一毫秒球应该在什么位置？

Android 把这个控制动画变化速率的算法抽离成了 `TimeInterpolator`（时间插值器）接口，把控制类型转换的算法抽离成了 `TypeEvaluator`（估值器） 接口。`ValueAnimator` 是 Context，可以在运行时随意切换不同的插值器策略。

## Framework 源码解析

### 1. 传统源码实现方法（未引入策略模式）

假设 Android 没有引入策略模式，而是采用传统的条件判断方式把各种动画变化曲线硬编码在 `ValueAnimator` 中：

```
// 传统硬编码方式：通过 switch/if-else 集中处理所有算法
public class ValueAnimator {
    public static final int INTERPOLATOR_LINEAR = 0;
    public static final int INTERPOLATOR_ACCELERATE = 1;
    public static final int INTERPOLATOR_BOUNCE = 2;

    private int mInterpolatorType = INTERPOLATOR_LINEAR;

    // 每次计算帧进度时，都必须运行一遍庞大的条件分支
    public float getInterpolatedFraction(float inputFraction) {
        if (mInterpolatorType == INTERPOLATOR_LINEAR) {
            return inputFraction; // 匀速
        } else if (mInterpolatorType == INTERPOLATOR_ACCELERATE) {
            return inputFraction * inputFraction; // 加速
        } else if (mInterpolatorType == INTERPOLATOR_BOUNCE) {
            // 几十行复杂的弹跳曲线数学计算...
            return calculateBounce(inputFraction);
        }
        return inputFraction;
    }
}
```

- **痛点分析**：

- **违背开闭原则（OCP）**：如果开发者想要增加一种自定义的贝塞尔曲线插值算法，必须修改 `ValueAnimator` 的源码。
- **代码臃肿难维护**：所有算法堆积在一个类中，随着算法种类增多，`getInterpolatedFraction` 方法会变得膨胀且难以测试。

### 2. 设计模式源码实现（Android 框架策略解耦）

Android 框架通过将算法解耦为接口，实现了完美的策略模式。

#### 步骤 ①：定义策略接口 `TimeInterpolator`

```
// android.animation.TimeInterpolator.java (策略接口)
public interface TimeInterpolator {
    /**
     * @param input 代表当前动画的时间进度，范围从 0.0 到 1.0
     * @return 返回计算后的数值进度
     */
    float getInterpolation(float input);
}
```

#### 步骤 ②：具体策略类（各种插值器算法）

```
// 匀速策略
public class LinearInterpolator implements Interpolator {
    public float getInterpolation(float input) {
        return input;
    }
}

// 加速策略
public class AccelerateInterpolator implements Interpolator {
    private final float mFactor = 1.0f;

    public float getInterpolation(float input) {
        if (mFactor == 1.0f) {
            return input * input;
        } else {
            return (float)Math.pow(input, mFactor * 2);
        }
    }
}
```

> Interpolator 继承了 TimeInterpolator

#### 步骤 ③：环境上下文 `ValueAnimator` 持有策略

```
// android.animation.ValueAnimator.java (Context 环境类)
public class ValueAnimator extends Animator {

    // 核心：持有策略接口的引用，默认提供一个匀速策略
    private TimeInterpolator mInterpolator = sDefaultInterpolator;

    // 允许客户端在运行时动态注入/切换策略
    public void setInterpolator(TimeInterpolator value) {
        if (value != null) {
            mInterpolator = value;
        } else {
            mInterpolator = new LinearInterpolator();
        }
    }

    // 在动画每一帧刷新时，委托给当前注入的策略去计算
    boolean animateBasedOnTime(long frameTime) {
        float fraction = mDuration > 0 ? (float) frameTime / mDuration : 1.0f;
        
        // 关键调用：不关心具体怎么算，直接交给策略对象去 getInterpolation
        float interpolatedFraction = mInterpolator.getInterpolation(fraction);
        
        animateValue(interpolatedFraction);
        return false;
    }
}
```

### 3. 客户端调用方法

开发者在使用属性动画时，可以根据需求自由切换甚至自定义策略：

#### Kotlin 调用代码：

```
val animator = ValueAnimator.ofFloat(0f, 100f).apply {
    duration = 1000
    
    // 切换策略 1：使用系统提供的弹跳策略
    interpolator = BounceInterpolator()
    
    // 切换策略 2：使用 Lambda 快速实现自定义策略 (如平方加速)
    // interpolator = TimeInterpolator { input -> input * input }
}
animator.start()
```

> BounceInterpolator 是 Android SDK 原生内置的具体策略类（位于 android.view.animation 包下）。在“具体策略类”步骤中仅列举了 Linear 和 Accelerate 作为代码代表，省略了系统内置的其他插值器

#### Java 调用代码：

```
ValueAnimator animator = ValueAnimator.ofFloat(0f, 100f);
animator.setDuration(1000);

// 注入加速策略
animator.setInterpolator(new AccelerateInterpolator());

animator.start();
```

## 调用流程图

![](Android设计模式15-策略模式_img_02.jpg)

## 为什么这样设计

1. **消除庞大的分支语句**：避免了 `if-else` 或 `switch-case` 带来的硬编码和代码臃肿，使逻辑更加清晰。
2. **符合开闭原则（OCP）**：如果需要一种全新的动画轨迹（例如三阶贝塞尔曲线），开发者只需新建一个类实现 `TimeInterpolator` 接口即可，无需改动 `ValueAnimator` 任何源码。
3. **算法易于复用与单测**：各种 `Interpolator`（如 `BounceInterpolator`）作为独立的类，可以在任意动画中重复使用，并且可以对其编写独立的单元测试。

## Android 中的更多应用

- `RecyclerView.setLayoutManager(LayoutManager)`： `RecyclerView` 专注于列表项的回收与复用，而具体的布局排版逻辑（单列列表 `LinearLayoutManager`、网格 `GridLayoutManager`、瀑布流 `StaggeredGridLayoutManager`）全部封装为策略模式。
- `Paint.setPathEffect(PathEffect)`： 画笔 `Paint` 在绘制路径时，可以通过设置不同的 `PathEffect` 策略实现虚线（`DashPathEffect`）、圆角线（`CornerPathEffect`）等不同视觉效果。
- `OkHttpClient` 缓存策略与重试策略： 网络库中将请求缓存规则、重试机制封装为不同的策略拦截器（Interceptor）。
- `Collections.sort(List, Comparator)`： Java 标准库中的 `Comparator` 接口是策略模式最经典的运用，通过传入不同的 `Comparator` 动态改变排序算法。

## 一分钟识别该设计模式

当你阅读源码或设计业务逻辑时，满足以下 3 个特征即可判定为**策略模式**：

1. **组合代替继承**：Context 类内部持有某个行为/算法接口的引用（如 `setXxx(Strategy)`）；
2. **接口多实现**：存在一个算法接口，且有一系列平行的类实现了该接口；
3. **动态可替换**：可以在运行时随时调用 Setter 方法替换掉具体的算法实现对象。

## 一句话总结

**把易变的算法封装成独立锦囊，随时按需替换——策略模式是消除冗长条件分支、解耦具体算法的最佳实践。**
