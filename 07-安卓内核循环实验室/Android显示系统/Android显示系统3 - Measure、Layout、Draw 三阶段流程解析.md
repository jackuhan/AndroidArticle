原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484336&idx=1&sn=dda0a149f5c7fbd2e97d0b41705e864b&chksm=c3d6b6f5f4a13fe31348ae8360760fca35372a85ff999c003b89fce57aa6238b266c4d69e5bd

# Android显示系统3 - Measure、Layout、Draw 三阶段流程解析

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-10-16 06:00

![封面图](Android显示系统3_-_Measure、Layout、Draw_三阶段流程解析_img_06.jpg)


> 本文基于 Android 16（AOSP）源码解析 View 树渲染的测量、布局、绘制三个阶段，覆盖三阶段解决的问题、核心架构、关键对象、调用链和设计取舍。关键结论标注源码文件与行号，均可在本地源码树核对。

## 一、总体概览

测量、布局、绘制是 View 树每帧渲染的三个阶段。测量把父容器的约束自顶向下传递，收集每个 View 的期望尺寸；布局把最终尺寸与位置写入每个 View；绘制把整棵树的绘制指令录制为显示列表并交给渲染线程执行。三个阶段属于框架层，核心实现位于 `frameworks/base/core/java/android/view/View.java` 与 `ViewGroup.java`，由 ViewRootImpl 在每次遍历中按此次序驱动整棵树。

控件画出来之前，得先定下大小和位置。这两件事一趟遍历定不完，因为它们互相等着对方先给：

1. 尺寸常常由内容决定，文本长度决定 TextView 的宽度就是一例；
2. 位置由父容器分配，分配前要先拿到每个子控件的尺寸；
3. 而子控件测量时又要先知道父容器能给多少空间。

这两个方向的要求在同一次传递里无法同时满足。框架把决定权分给两方：父容器通过 MeasureSpec 给出可用空间，子控件在 onMeasure 中按内容给出期望尺寸，测量与布局各遍历一次树，两次都在同一次 `performTraversals()` 调用内完成。

会议室排座可以类比这两个方向：

管理员向每个参会者通告可用的桌面大小，参会者按自己材料的多少回复需要多大桌面，管理员汇总后给每人指定座位，最后大家把材料摆上桌。父容器承担管理员的角色，MeasureSpec 是通告出去的桌面大小，测量结果是参会者的回复，布局对应指定座位，绘制对应摆放材料。类比只说明约束自上而下、尺寸自下而上，不涉及实现。

绘制独立成一个阶段的动因与前两个阶段不同。测量与布局的结果是写在 View 字段上的尺寸和坐标，绘制的结果是一串绘制指令。录制指令的开销远高于给字段赋值，内容未变化时上一帧的录制结果仍然有效。把绘制单列一个阶段，未失效的子树就能整棵复用录制结果，跳过绘制代码的执行，复用机制见 5.3 绘制阶段。触发与调度机制见[ViewRootImpl 绘制流程解析](https://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484327&idx=1&sn=25e8fddaa2876fc2f7a2c25882caa578&scene=21#wechat_redirect)。

> 遍历（Traversal）是一次完整的 `performTraversals()` 调用，测量、布局、绘制三个阶段都在其中完成。

> MeasureSpec 指父容器传给子 View 的尺寸约束，一个 32 位整数，高 2 位是模式、低 30 位是尺寸（View.java:31727-31728）。

> EXACTLY、AT_MOST、UNSPECIFIED 是三种模式，EXACTLY 表示父容器已确定子的精确尺寸，AT_MOST 表示子最大可取给定尺寸，UNSPECIFIED 表示父容器未施加约束（View.java:31739-31752）。

> measuredWidth 与 measuredHeight 表示测量阶段得出的期望尺寸（View.java:2724、2732）。

> LayoutParams 是子 View 声明的尺寸要求，取值 MATCH_PARENT、WRAP_CONTENT 或具体数值。

> RenderNode 持有绘制属性与录制结果，是绘制阶段复用的单位。

> 显示列表（DisplayList）是绘制指令的录制清单，录制与执行分离的载体。

## 二、总体架构

三阶段的调用从 ViewRootImpl 发起，经 View 与 ViewGroup 递归到整棵树，录制结果由 RenderNode 缓存并交给 RenderThread 执行。

![](Android显示系统3_-_Measure、Layout、Draw_三阶段流程解析_img_01.png)

1. ViewRootImpl 调用 View 的 measure、layout、draw 方法，驱动整棵树的三阶段遍历。
2. View 把调用递归分发给 ViewGroup，容器再对每个子 View 调用相同方法。
3. ViewGroup 在 onMeasure 中调用 getChildMeasureSpec 生成子的约束，在 onLayout 中调用 child.layout 写入子的位置。
4. View 在绘制阶段把绘制指令录制到 RenderNode，未失效的子树直接以 RenderNode 引用加入父节点。
5. RenderNode 的显示列表经 syncAndDrawFrame 提交到 RenderThread 执行，主线程不等待 GPU。

## 三、设计思想

两趟遍历拆分以后，约束沿父到子传递，尺寸沿子到父返回，测量与布局各走一趟。measure 声明为 final，子类只能重写 onMeasure，模板方法中的测量缓存查询和 PFLAG_MEASURED_DIMENSION_SET 标志检查因此不会被绕过。

另一条路径是把尺寸写成固定数值。固定数值避开了双向依赖，但文本切换语言、字体缩放和屏幕尺寸变化都会让数值失效，每种屏幕要单独维护一套布局。MeasureSpec 引入了一层编码与组合规则，同一套布局代码因此能在不同屏幕上得出正确尺寸。

重复测量由测量缓存和跳过条件避免。同一组 MeasureSpec 命中缓存时直接恢复上次的结果；MeasureSpec 未变、模式为 EXACTLY 且约束尺寸与已测尺寸一致时，整次测量都不执行。测量缓存是懒创建的 LongSparseLongArray，key 由宽高两个 MeasureSpec 拼成一个 long，value 把测得的宽高同样打包成一个 long。这份内存和每次 measure 中的一次查表比较就是它的开销。

绘制指令录制进 RenderNode 后由渲染线程执行，主线程不参与。未失效的子树以 RenderNode 引用加入父节点的显示列表，整棵子树的绘制代码都不执行。每个 View 都持有一份 RenderNode 及其录制结果，这部分内存是该机制的开销。

**源码位置**

- `View.java:25143-25145、28542、28553-28554、28561-28568、28600-28605、28609-28616、28622-28623`

## 四、关键对象

ViewRootImpl 发起遍历并驱动 View 与 ViewGroup 递归，MeasureSpec 承载父容器给出的约束，RenderNode 承载录制结果。

![](Android显示系统3_-_Measure、Layout、Draw_三阶段流程解析_img_02.png)

1. **ViewRootImpl** 持有窗口根 View，在 performTraversals 中依次调用 performMeasure、performLayout、performDraw，发起并驱动整棵树的三阶段遍历。源码位置 `frameworks/base/core/java/android/view/ViewRootImpl.java`。
2. **View** 是控件基类。measure 是 final 模板方法，测量逻辑由子类重写 onMeasure 实现；layout 写入坐标后调用 onLayout；draw 把绘制指令录制到 RenderNode。源码位置 `frameworks/base/core/java/android/view/View.java`。
3. **ViewGroup** 是容器基类，继承 View，把 onLayout 声明为抽象方法交给子类实现，在 onMeasure 中递归调用子 View。getChildMeasureSpec 按父模式与子 View 的 LayoutParams 组合生成子的 MeasureSpec。源码位置 `frameworks/base/core/java/android/view/ViewGroup.java`。
4. **MeasureSpec** 编码父容器给出的尺寸约束，高 2 位是模式，低 30 位是尺寸，由父容器在 getChildMeasureSpec 中合成。源码位置 `frameworks/base/core/java/android/view/View.java:31727-31728`。
5. **RenderNode** 持有 View 的绘制属性和显示列表，绘制属性包括坐标与透明度，绘制阶段据它判断是否需要重新录制。源码位置 `frameworks/base/core/java/android/view/RenderNode.java`。

## 五、调用流

### 5.1 测量阶段

![](Android显示系统3_-_Measure、Layout、Draw_三阶段流程解析_img_03.png)

1. ViewRootImpl.measureHierarchy 先用 getRootMeasureSpec 把窗口尺寸与根布局参数合成根 MeasureSpec，MATCH_PARENT 合成 EXACTLY 加窗口尺寸，WRAP_CONTENT 合成 AT_MOST 加窗口尺寸，具体数值合成 EXACTLY 加该数值。合成结果交给 performMeasure，后者直接调用根 View 的 measure。
2. View.measure 是 final 模板方法。它先判断是否需要重新测量，条件是 requestLayout 置位的 PFLAG_FORCE_LAYOUT，或 MeasureSpec 发生变化且旧结果不可复用，即模式不全为 EXACTLY，或已测尺寸与约束尺寸不一致。需要测量时先清除 PFLAG_MEASURED_DIMENSION_SET 标志，再以两个 MeasureSpec 拼成 key 查询测量缓存，未命中则调用 onMeasure，命中则直接恢复缓存尺寸。onMeasure 返回后检查该标志是否被置回，随后置 PFLAG_LAYOUT_REQUIRED，表示该 View 需要布局。
3. 容器的 onMeasure 负责递归。以 measureChildWithMargins 为代表，容器把自身的 MeasureSpec 连同内边距、子 View 的外边距和 LayoutParams 交给 getChildMeasureSpec，得到子的 MeasureSpec 后调用 child.measure。getChildMeasureSpec 按父模式与子 View 的 LayoutParams 组合生成结果，父模式三种、LayoutParams 取值三种。其中最常见的两条组合是，父为 EXACTLY 且子为 MATCH_PARENT 时生成 EXACTLY 加父尺寸，父为 EXACTLY 且子为 WRAP_CONTENT 时生成 AT_MOST 加父尺寸。
4. 测量不一定一轮完成。对话框窗口宽度为 WRAP_CONTENT 时，measureHierarchy 先用较小的基准宽度测量，View 报告 MEASURED_STATE_TOO_SMALL 后改用更大的宽度再次测量。LinearLayout 使用高度权重时，第一轮测量完成后用测得的总高度对高度为 MATCH_PARENT 的子 View 再测量一遍。约束从父容器传向子 View，尺寸从子 View 返回父容器，父容器在布局时已经拿到全部子 View 的尺寸。

**源码位置**

- `ViewRootImpl.java:3388-3427、3430-3433、5088、5319-5330`
- `View.java:28542、28556、28561-28568、28572、28577-28605、28609-28616`
- `ViewGroup.java:7019、7024-7029、7031、7053-7112`
- `LinearLayout.java:1539-1541、1544-1567`

### 5.2 布局阶段

![](Android显示系统3_-_Measure、Layout、Draw_三阶段流程解析_img_04.png)

1. performLayout 把根 View 布局到 (0, 0, measuredWidth, measuredHeight)。View.layout 先经 setFrame 把四个坐标写入 mLeft、mTop、mRight、mBottom，并同步给 RenderNode；坐标变化或 PFLAG_LAYOUT_REQUIRED 置位时调用 onLayout。
2. View.onLayout 是空实现，ViewGroup 把它声明为抽象方法，容器必须实现。实现的内容是按自身规则对每个子 View 调用 child.layout，参数取自测量结果。getWidth 与 getHeight 返回这四个坐标的差值，首次布局完成前两者为 0，读取尺寸的正确时机是 onLayout、onSizeChanged 或布局完成之后。
3. 布局变化自动引发重绘。setFrame 检测到坐标或尺寸变化时调用 invalidate，坐标写入后对新旧位置各失效一次，旧位置需要重画以免残留，新位置需要绘制新内容。失效沿父链上传到 ViewRootImpl，使同一次遍历接着执行绘制阶段。

**源码位置**

- `ViewRootImpl.java:5164`
- `View.java:19148-19150、19158-19160、25818-25822、25915、25953、25955-25959、25968-25979`
- `ViewGroup.java:6465`

### 5.3 绘制阶段

![](Android显示系统3_-_Measure、Layout、Draw_三阶段流程解析_img_05.png)

1. performDraw 经 ViewRootImpl.draw 的硬件路径调用 ThreadedRenderer.draw。后者经 updateRootDisplayList 与 updateViewTreeDisplayList 从根 View 开始调用 updateDisplayListIfDirty。
2. 复用判断发生在 updateDisplayListIfDirty。显示列表缓存有效且未被失效时，只递归通知子节点恢复缓存，本节点不重新录制；需要录制时调用 renderNode.beginRecording 取得 RecordingCanvas，执行 draw(canvas)，最后 endRecording。invalidate 的效果在这一步生效，invalidateInternal 置位 PFLAG_INVALIDATED，updateViewTreeDisplayList 把该标志转存进 mRecreateDisplayList，updateDisplayListIfDirty 读到这个字段后判定必须重新录制。
3. View.draw(Canvas) 按固定次序执行，次序列于源码注释。无渐隐边缘时的常例路径依次为背景 drawBackground、自身内容 onDraw、子节点 dispatchDraw、前景与滚动条 onDrawForeground 以及焦点高亮 drawDefaultFocusHighlight。ViewGroup.dispatchDraw 遍历子数组，对可见子 View 调用 drawChild，drawChild 转调子 View 的内部 draw 重载。该重载先调用子 View 的 updateDisplayListIfDirty，子节点显示列表有效时直接以 drawRenderNode 把子 RenderNode 引用加入父节点的录制画布，子树不执行任何绘制代码。
4. 录制完成后，整棵树的指令清单经 syncAndDrawFrame 提交渲染线程执行，主线程不等待 GPU，渲染路径的后续环节见[ViewRootImpl 绘制流程解析](https://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484327&idx=1&sn=25e8fddaa2876fc2f7a2c25882caa578&scene=21#wechat_redirect)。

**源码位置**

- `ViewRootImpl.java:5927`
- `ThreadedRenderer.java:722-727、724-726、731-733`
- `View.java:21298、24064、24071-24083、24097、24135、25010、25143-25145、25256-25266、25271、25279、25282、25292、25295`
- `ViewGroup.java:4307-4325、4566-4568`

## 六、典型场景

应用代码不直接调用三阶段，接入方式是重写回调和主动触发失效，常见的写法有三种。

- 继承 View 并重写 `onMeasure()`、`onDraw()`，自定义叶控件
- 继承 ViewGroup 并额外重写 `onLayout()`，自定义容器
- 调用 `requestLayout()` 或 `invalidate()` 控制触发；前者沿父链上传并引发下一帧的测量、布局、绘制，后者只登记失效区域并引发绘制

下面的 SquareView 期望 100 像素见方，边长取宽高约束中的较小值，代码可直接放入工程运行。

```
public class SquareView extends View {
    public SquareView(Context context, AttributeSet attrs) {
        super(context, attrs);
    }

    @Override
    protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
        int width = resolveSize(100, widthMeasureSpec);
        int height = resolveSize(100, heightMeasureSpec);
        int side = Math.min(width, height);
        setMeasuredDimension(side, side);
    }

    @Override
    protected void onDraw(Canvas canvas) {
        canvas.drawColor(0xFF3F51B5);
    }
}
```

```
<com.example.demo.SquareView
    android:layout_width="wrap_content"
    android:layout_height="match_parent" />
```

`resolveSize()` 按模式取值，EXACTLY 时返回约束尺寸，AT_MOST 时返回期望值与约束中的较小值，wrap_content 与固定尺寸两种写法因此都能得到正确结果。验证执行情况可以在 onMeasure 首行加 `Log.d("Square", MeasureSpec.toString(widthMeasureSpec))` 打印收到的约束，ViewRootImpl 的调试日志使用同一个输出方法。也可以用 Perfetto 抓帧，主线程上依次出现 measure、layout 与 draw- 前缀的 slice，分别来自 performMeasure、performLayout 与 performDraw 的 Trace 标记。

**源码位置**

- `View.java:28737、28762-28770`
- `ViewRootImpl.java:3408、5086、5162、5571`

### 6.1 onMeasure 未调用 setMeasuredDimension 触发异常

布局时抛出 IllegalStateException，消息是 "did not set the measured dimension"。measure() 在调用 onMeasure 前清除 PFLAG_MEASURED_DIMENSION_SET 标志，onMeasure 内部调用 setMeasuredDimension 才会经 setMeasuredDimensionRaw 把该标志置回，measure() 在 onMeasure 返回后检查该标志，未置回即抛出异常。onMeasure 的每条返回路径都要先调用 setMeasuredDimension，再判断分支。

**源码位置**

- `View.java:28572、28609-28613、28718`

### 6.2 默认 onMeasure 使 wrap_content 占满父容器

自定义 View 声明了 `layout_width="wrap_content"`，实际宽度却等于父容器给出的可用宽度。父容器对 wrap_content 的子 View 生成 AT_MOST 模式的 MeasureSpec，未重写 onMeasure 时执行默认实现，默认实现经 getDefaultSize 取值，而 getDefaultSize 对 AT_MOST 与 EXACTLY 返回同一个约束尺寸 specSize，子 View 的期望尺寸在这一步被丢弃。重写 onMeasure，在 AT_MOST 下按内容计算尺寸并取与约束中的较小值即可，示例中的 resolveSize 就是这个用法。

**源码位置**

- `View.java:28672-28675、28797-28800`
- `ViewGroup.java:7072-7076`

### 6.3 布局期间调用 requestLayout 触发二次布局

日志出现 "requestLayout() improperly called by ... during layout: running second layout pass"。布局期间收到的 requestLayout 被 requestLayoutDuringLayout 登记进 mLayoutRequesters，首轮布局结束后仍持有布局请求标志的 View 会被再次调用 requestLayout，ViewRootImpl 随后再执行一次 measureHierarchy 与 layout，二次布局期间收到的请求提交到下一帧执行。布局期间子 View 的新尺寸尚未确定，同帧反复布局难以收敛，框架为此增加了这层保护。把 requestLayout 移出布局路径即可避免，例如用 `post()` 延迟到布局完成后执行。

**源码位置**

- `ViewRootImpl.java:5134-5135、5183-5192、5202-5213`

## 七、总结

三阶段以同步、单线程、全树遍历为前提。测量与布局的耗时随节点数线性增长，条目数达到万级时一次性测量会超出一帧的可用时间，120Hz 屏幕下一帧约 8.3 毫秒，这一判断未经实测，仍待验证。长列表因此应使用 RecyclerView，它只测量与布局可见区间加缓存区间的子集，滑出屏幕的条目被回收复用。游戏、视频与相机预览不宜进入 View 树，应使用 SurfaceView 在独立 Surface 与独立线程自绘，完全绕开三阶段。translationX 与 alpha 这类只影响绘制、不改变尺寸的属性，修改时只需调用 invalidate，不经过 requestLayout，这类动画因此跳过测量与布局两个阶段，改动由 RenderNode 属性承载。

| 维度 | View 三阶段 | RecyclerView | SurfaceView |
| --- | --- | --- | --- |
| 测量与布局范围 | 整棵 View 树 | 可见区间与缓存区间 | 不参与 |
| 绘制路径 | DisplayList 录制后交渲染线程 | 与 View 三阶段相同，条目是普通 View | 独立 Surface，独立线程 |
| 与父容器的尺寸协商 | 参与 | 条目内部仍参与 | 不参与 |
| 适用场景 | 常规界面 | 长列表、网格 | 游戏、视频、相机预览 |
