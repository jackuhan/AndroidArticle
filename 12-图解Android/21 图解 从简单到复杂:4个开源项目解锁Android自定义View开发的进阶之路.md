# 从简单到复杂：4个开源项目解锁Android自定义View开发的进阶之路

> 原文链接：https://mp.weixin.qq.com/s/M3-BqMahTWP4875WeTpH8w
> 公众号：图解Android开发
> 发布时间：2025-12-01

---

在Android开发中，自定义View是实现个性化UI、提升用户体验的核心技能，而优秀的开源项目则是开发者进阶之路上的“优质教材”，本文聚焦四个广受欢迎的Android自定义View开源项目，轻量高效的圆形头像控件CircleImageView、颜值与实用性兼具的进度条NumberProgressBar、动态炫酷的水波动画WaveView，以及功能全面的播放器进度控件ProgressTimeBar，我们将以问答为引，从项目定位、核心原理、代码细节到实战扩展，由浅入深拆解每个项目的设计思路与实现技巧，带你穿透自定义View的表层用法，掌握从简单控件到复杂交互组件的开发逻辑，为你的Android技术栈注入实用且高阶的实战经验。

## 知识点汇总：

![图片](assets/21-congjiandandaofuza-4-gekaiyuanxiangmujiesuo-an/01-100001035.png)

## 一、CircleImageView项目解析

项目地址：https://github.com/hdodenhof/CircleImageView

项目运行：

![图片](assets/21-congjiandandaofuza-4-gekaiyuanxiangmujiesuo-an/02-100001041.png)

项目定位：一个简单、高效的圆形ImageView。

### 1.1、CircleImageView解决了Android开发中的什么常见问题？它相比使用ImageView加ShapeDrawable或Glide Transformation等方案有何优势？

CircleImageView主要解决了在Android应用中高效、便捷地展示圆形图片的问题，这在用户头像、图标等场景中非常常见。

相比其他方案的优势：

相比ImageView + ShapeDrawable：

性能更优：ShapeDrawable通常作为ImageView的background，而图片资源作为src，这会导致两次绘制（一次绘制背景，一次绘制图片），CircleImageView在onDraw中直接将图片裁剪成圆形并绘制，只需要一次绘制操作。

效果更纯粹：使用ShapeDrawable时，如果ImageView的scaleType不是centerCrop，图片可能无法完全填充圆形，会露出背景色，CircleImageView内部处理了缩放逻辑，能确保图片填满圆形区域。

相比Glide/Picasso等图片加载库的Transformation：

职责分离与灵活性：Transformation是在图片加载时进行处理，生成一个新的Bitmap，如果你需要在同一个ImageView上动态切换圆形和方形图片，使用Transformation就需要重新加载图片，而CircleImageView作为一个 View，只需设置setImageDrawable()或setImageResource() 即可，更加灵活。

性能优势（特定场景）：对于本地资源图片或者已经加载到内存中的 Bitmap，CircleImageView 可以直接进行裁剪绘制，避免了通过图片加载库进行额外的 Transformation 处理流程。

代码简洁：在布局文件中直接使用<de.hdodenhof.circleimageview.CircleImageView>即可，无需在代码中为每个图片加载请求都配置Transformation。

### 1.2、请简述在XML布局文件和Java/Kotlin代码中如何使用CircleImageView，它的主要自定义属性有哪些？

XML布局文件中使用：

1、在build.gradle文件中添加依赖。

2、在XML布局中，像使用普通ImageView一样声明CircleImageView，并使用其完整的包名。

```bash
<de.hdodenhof.circleimageview.CircleImageView
        android:id="@+id/profile_image"
        android:layout_width="96dp"
        android:layout_height="96dp"
        android:src="@drawable/profile"
        app:civ_border_width="2dp"
        app:civ_border_color="#FF0000" />
```

Java/Kotlin代码中使用：获取实例后，可以像操作普通 ImageView 一样设置图片资源、监听等。

```css
val circleImageView: CircleImageView = findViewById(R.id.profile_image)
circleImageView.setImageResource(R.drawable.profile)
circleImageView.borderColor = Color.RED
circleImageView.borderWidth = 2
```

主要自定义属性：在布局文件中使用时，需要在根元素添加

```makefile
xmlns:app="http://schemas.android.com/apk/res-auto"。
app:civ_border_width：设置圆形边框的宽度。
app:civ_border_color：设置圆形边框的颜色。
app:civ_shadow_radius：设置阴影的模糊半径（需要配合 setShadowColor 使用）。
app:civ_shadow_color：设置阴影的颜色。
app:civ_shadow_offset：设置阴影的偏移量，格式为 "width,height"。
```

### 1.3、CircleImageView的核心是在onDraw方法中绘制一个圆形的Bitmap，请描述它大致的实现步骤。

CircleImageView的核心原理并非直接裁剪Bitmap，而是利用Canvas的图层（Layer）和Paint的Shader来实现，大致步骤如下：

获取Drawable：从ImageView的src属性中获取Drawable对象。

绘制背景（如果有）：调用super.onDraw(canvas)，这会绘制background和padding等。

设置画笔（Paint）：创建一个Paint对象，并设置ANTI\_ALIAS\_FLAG以开启抗锯齿，保证圆形边缘平滑。

关键步骤：创建一个BitmapShader，BitmapShader可以将一个Bitmap作为纹理贴到绘制的图形上，CircleImageView会将src对应的Bitmap传入BitmapShader，并设置Shader.TileMode.CLAMP（当纹理超出绘制区域时，拉伸边缘像素）,将这个BitmapShader设置给Paint对象 (paint.setShader(bitmapShader))。

创建圆形裁剪区域：计算出View的中心坐标和半径（通常是 View 宽/高中的较小值的一半），使用canvas.saveLayer()创建一个新的图层，并指定一个圆形的裁剪区域（通过RectF和Path或者直接使用canvas.clipCircle()，但saveLayer + Path更灵活，便于后续绘制边框）。

绘制图片：在新创建的图层上，使用带有BitmapShader的Paint填充整个View的矩形区域 (canvas.drawRect())，由于Paint设置了BitmapShader，drawRect实际上会将Bitmap绘制出来，但由于图层被裁剪成了圆形，所以最终只显示出圆形部分。

恢复图层：调用canvas.restoreToCount()将图层栈恢复到之前的状态，这样后续的绘制（如边框）就不会受到圆形裁剪的影响。

绘制边框（如果有）：如果设置了边框宽度和颜色，重新配置Paint（清除Shader，设置边框颜色和宽度），以同样的中心和半径（注意要减去边框宽度的一半，以保证边框绘制在圆形图片的外围）绘制一个圆形 (canvas.drawCircle())。

总结：它不是先把图片切成圆形再画，而是先准备好要画的整幅图，然后在画布上“挖”一个圆形的“洞”，再把图从这个洞里“贴”上去，最后在洞的边缘再画一圈边框。

### 1.4、每次onDraw都创建新的Paint或BitmapShader会有性能问题吗？CircleImageView是如何处理Shader和Paint对象以优化性能的？

每次onDraw都创建新的Paint或BitmapShader对象会有严重的性能问题，onDraw方法可能会被频繁调用（如界面刷新、动画、滑动时），频繁的对象创建和销毁会给垃圾回收器（GC）带来巨大压力，导致应用卡顿（jank）。

CircleImageView的优化方式：

缓存Paint对象：它在类的内部声明了多个Paint对象作为成员变量，例如mBitmapPaint（用于绘制图片）、mBorderPaint（用于绘制边框）、mShadowPaint（用于绘制阴影），这些Paint对象在init()方法或第一次需要时被创建和配置，并被重复使用。

智能更新Shader：mBitmapShader也是一个成员变量，它不会在每次onDraw时都重新创建，而是在onSizeChanged()（View 大小改变时）或updateShaderMatrix()（图片或矩阵改变时）这些不频繁发生的时机，重新创建或更新mBitmapShader，在onDraw中，只是简单地将已有的mBitmapShader设置给mBitmapPaint。

延迟初始化：一些资源（如 mShadowRadius）是在真正需要绘制阴影时才进行计算和初始化的。

总结：通过这种方式，CircleImageView避免了在高频调用的onDraw方法中进行对象分配，极大地提升了性能。

### 1.5、当图片的宽高比与View的宽高比不一致时，CircleImageView是如何处理的？它内部使用了哪种ScaleType？

当图片的宽高比与CircleImageView的宽高比（即View的宽高比）不一致时，CircleImageView会采用“居中裁剪” (Center Crop)的策略来处理，这意味着：

1、图片会被缩放，使得其至少有一个维度（宽度或高度）能够填满View的对应维度。

2、然后，将缩放后的图片在View中居中放置。

3、最后，裁剪掉超出View边界（即圆形区域）的部分。

内部ScaleType：CircleImageView内部并没有直接使用Android标准的 ScaleType枚举，它通过自己的逻辑来计算BitmapShader的Matrix，从而实现了CENTER\_CROP的效果。

实现细节：在updateShaderMatrix()方法中，CircleImageView会计算一个缩放因子scale。

1、如果图片比View小，scale会大于1.0f，将图片放大。

2、如果图片比View大，scale会小于 1.0f，将图片缩小。

3、scale的计算会取viewWidth/bitmapWidth和viewHeight/bitmapHeight这两个值中的较大者，这样可以保证图片的至少一个边能完全覆盖View。

4、计算出缩放后的图片尺寸后，再计算出dx和dy（x和y方向的偏移量），以确保缩放后的图片在View中居中。

5、最后，将缩放和位移的变换应用到mShaderMatrix，并通过mBitmapShader.setLocalMatrix(mShaderMatrix)更新Shader。

### 1.6、如果想基于CircleImageView改造成一个可以设置任意圆角大小的RoundCornerImageView，需要修改哪些关键部分？

要将CircleImageView改造成RoundCornerImageView，核心的改动在于将“圆形裁剪区域”替换为“圆角矩形裁剪区域”，主要需要修改以下几个部分：

添加自定义属性：在attrs.xml文件中添加一个新的属性，用于接收圆角半径的值，例如app:rciv\_corner\_radius。

修改裁剪路径 (Path)：在CircleImageView中，用于裁剪的Path是通过 addCircle()创建的，你需要创建一个新的Path对象，并用path.addRoundRect()方法来创建一个圆角矩形的路径，这个方法需要传入一个RectF（定义矩形的位置和大小）和一个 float 类型的 radius（圆角半径）或 float\[\] 数组（可以为四个角设置不同的半径）。

调整onDraw方法：在onDraw中，原来调用canvas.clipPath(mCirclePath)的地方，需要替换成canvas.clipPath(mRoundRectPath)，绘制边框的逻辑也需要相应调整，原来的canvas.drawCircle()需要改成canvas.drawRoundRect()，并使用同样的RectF和圆角半径来绘制边框。

处理尺寸变化：在onSizeChanged()方法中，除了重新计算圆形的位置和半径，现在还需要重新计算圆角矩形的RectF和Path，你需要根据新的View尺寸和用户设置的圆角半径来更新mRoundRectPath。

总结：最关键的改动就是将所有与“圆”相关的绘制和裁剪逻辑，替换为与“圆角矩形”相关的逻辑，这包括创建Path的方式和最终draw/clip的方式。

### 1.7、CircleImageView支持设置边框宽度和颜色，它是如何绘制边框的？如果要添加阴影效果，应该如何实现？

边框绘制原理：

准备工作：CircleImageView维护了一个专门用于绘制边框的Paint对象 (mBorderPaint)，这个画笔会被设置为STROKE样式，并配置好边框的颜色和宽度。

绘制时机：边框是在图片绘制完成之后绘制的。

绘制位置：绘制边框的canvas.drawCircle()方法，使用的中心坐标和图片的中心坐标相同，但它的半径是mRadius - mBorderWidth/2f，为什么？假设View的半径是mRadius，边框宽度是mBorderWidth，为了让边框正好绘制在圆形图片的外围边缘，而不是一半画在图片上，一半画在图片外，就需要将绘制中心向外移动mBorderWidth/2的距离，通过减小绘制半径，可以达到同样的效果，这样计算起来更简单。

添加阴影效果：

CircleImageView本身已经支持阴影效果，通过以下属性和方法：

```makefile
app:civ_shadow_radius：设置阴影的模糊程度。值越大，阴影越模糊。
app:civ_shadow_color：设置阴影的颜色。通常是带有透明度的黑色（如
#33000000）。
app:civ_shadow_offset：设置阴影相对于 View 的偏移量。
```

对应的Java/Kotlin 方法：setShadowRadius(), setShadowColor(), setShadowOffset()。

阴影实现原理：阴影效果是通过Paint的setShadowLayer()方法实现的。

1、在初始化时，如果设置了阴影相关的属性，CircleImageView会为绘制图片的Paint (mBitmapPaint)或专门的mShadowPaint设置阴影层。

2、paint.setShadowLayer(shadowRadius, dx, dy, shadowColor)。

3、当使用带有阴影的Paint绘制图形（这里是圆形图片）时，Canvas会自动在该图形的下方绘制出指定样式的阴影。

注意：为了让阴影能够显示出来，View必须有足够的空间，如果View的padding太小，阴影可能会被父View或自身的边界裁剪掉，CircleImageView内部会处理padding，确保阴影有绘制的空间。

**1.8、CircleImageView的onDraw代码实现**

```java
@SuppressLint("CanvasSize")
@Override
protected void onDraw(Canvas canvas) {
    if (mDisableCircularTransformation) {
        super.onDraw(canvas);
        return;
    }
    if (mCircleBackgroundColor != Color.TRANSPARENT) {
        canvas.drawCircle(mDrawableRect.centerX(), mDrawableRect.centerY(), mDrawableRadius, mCircleBackgroundPaint);
    }
    if (mBitmap != null) {
        if (mDrawableDirty && mBitmapCanvas != null) {
            mDrawableDirty = false;
            Drawable drawable = getDrawable();
            drawable.setBounds(0, 0, mBitmapCanvas.getWidth(), mBitmapCanvas.getHeight());
            drawable.draw(mBitmapCanvas);
        }
        if (mRebuildShader) {
            mRebuildShader = false;
            BitmapShader bitmapShader = new BitmapShader(mBitmap, Shader.TileMode.CLAMP, Shader.TileMode.CLAMP);
            bitmapShader.setLocalMatrix(mShaderMatrix);
            mBitmapPaint.setShader(bitmapShader);
        }
        canvas.drawCircle(mDrawableRect.centerX(), mDrawableRect.centerY(), mDrawableRadius, mBitmapPaint);
    }
    if (mBorderWidth > 0) {
        canvas.drawCircle(mBorderRect.centerX(), mBorderRect.centerY(), mBorderRadius, mBorderPaint);
    }
}
```

## 二、NumberProgressBar项目解析

项目地址：https://github.com/daimajia/NumberProgressBar

项目运行：

![图片](assets/21-congjiandandaofuza-4-gekaiyuanxiangmujiesuo-an/03-100001039.png)

项目定位： 一个带有百分比数字显示的水平进度条。

### 2.1、NumberProgressBar相比系统自带的ProgressBar有什么特点和优势？

NumberProgressBar是一个第三方开源的进度条控件，它在系统自带ProgressBar的基础上提供了更丰富的功能和更灵活的定制性。

主要特点和优势：

内置文本显示：最核心的特点是进度条内部直接显示百分比文本（如 "50%"），而系统ProgressBar默认不支持，需要额外通过TextView等方式实现。

高度颜色可定制化：支持分别定制背景轨道颜色、进度条颜色和文本颜色，支持定制进度条高度、背景轨道高度和文本大小，支持定制进度文本的前缀和后缀（例如，将 "50%" 改为 "50/100" 或 "完成50%"）。

平滑的动画效果：调用setProgress()时，进度的变化带有平滑的过渡动画，用户体验更好，系统ProgressBar需要手动配合Animation或ValueAnimator才能实现类似效果。

简洁的 API：使用简单直观，通过 setProgress(), setProgressTextVisibility() 等方法即可轻松控制。

轻量级：代码量不大，集成简单，不依赖其他第三方库。

### 2.2、如何在布局文件中定义一个NumberProgressBar并设置其进度？它支持哪些自定义属性（如颜色、高度、文本大小等）？

XML布局文件中使用：

1、在build.gradle文件中添加依赖。

2、在XML布局中声明NumberProgressBar。

```bash
<com.daimajia.numberprogressbar.NumberProgressBar
     android:id="@+id/number_progress_bar"
     android:layout_width="match_parent"
     android:layout_height="wrap_content"
     app:progress="50"
     app:progress_unreached_color="#CCCCCC"
     app:progress_reached_color="#0099FF"
     app:progress_text_color="#0099FF"
     app:progress_text_size="12sp"
     app:progress_bar_height="3dp"
     app:progress_unreached_bar_height="2dp"
     app:progress_text_prefix="进度: "
     app:progress_text_suffix=" %"
     app:progress_text_visibility="visible"/>
```

代码中使用：

```python
val progressBar: NumberProgressBar = findViewById(R.id.number_progress_bar)
progressBar.progress = 75
progressBar.max = 100
progressBar.progressTextVisibility = ProgressTextVisibility.Visible
// ... 其他 setter 方法
```

主要自定义属性：

```makefile
app:progress: 当前进度值。
app:max: 最大进度值。
app:progress_reached_color: 已完成进度条的颜色。
app:progress_unreached_color: 未完成进度条（背景轨道）的颜色。
app:progress_text_color: 进度文本的颜色。
app:progress_text_size: 进度文本的字体大小。
app:progress_bar_height: 已完成进度条的高度。
app:progress_unreached_bar_height: 未完成进度条的高度。
app:progress_text_prefix: 进度文本的前缀字符串。
app:progress_text_suffix: 进度文本的后缀字符串。
app:progress_text_visibility: 进度文本的可见性 (visible, invisible, gone)。
app:progress_anim_duration: 进度变化动画的时长（毫秒）。
```

### 2.3、自定义View通常需要重写onMeasure来确定自身的尺寸，NumberProgressBar在onMeasure中主要做了哪些事情？它的默认高度是如何计算的？

NumberProgressBar重写了onMeasure方法来精确计算自身的尺寸，以确保进度条和文本都能正确显示。

onMeasure主要工作：

一、处理宽高的MeasureSpec

宽度 (widthMeasureSpec)：通常情况下，NumberProgressBar希望宽度尽可能大（MATCH\_PARENT或WRAP\_CONTENT时充满父容器），它会根据MeasureSpec的模式（EXACTLY, AT\_MOST, UNSPECIFIED）来计算最终的宽度。

高度 (heightMeasureSpec)：高度的计算是核心。

二、计算期望高度

它会计算出能完整容纳进度条（包括已完成和未完成部分）和进度文本所需的最小高度。

这个高度主要由两部分决定：Math.max(进度条总高度, 文本高度) + 上下内边距(padding)。

进度条总高度是progress\_bar\_height和progress\_unreached\_bar\_height中的较大值。

文本高度是通过Paint测量文本（例如 "100%"）得到的bounding box的高度。

三、调用 setMeasuredDimension()：

根据计算出的期望宽高，结合MeasureSpec的约束，最终确定并设置View的实际测量宽高。

默认高度计算：

如果在XML中没有明确设置android:layout\_height或者设置为wrap\_content，onMeasure会计算一个默认高度，这个默认高度就是上面提到的Math.max(默认的进度条高度, 默认的文本高度) + 默认的内边距，代码中会为这些属性（如 mReachedBarHeight、mTextSize）设置默认值，例如，mReachedBarHeight默认可能是2dp，mTextSize默认可能是14sp。

### 2.4、NumberProgressBar在onDraw中需要绘制三个部分：背景轨道、进度条和百分比文本，请大致描述它的绘制流程和顺序。

绘制顺序通常是从下到上，即先绘制背景，再绘制前景内容。

绘制背景轨道 (Unreached Bar)：使用mUnreachedPaint（颜色为progress\_unreached\_color，样式为FILL），计算绘制的矩形区域unreachedRect，这个矩形的宽度是整个View的宽度减去内边距和文本的宽度（如果文本可见且在进度条末端的话），高度是progress\_unreached\_bar\_height，调用canvas.drawRect(unreachedRect, mUnreachedPaint)。

绘制进度条 (Reached Bar)：使用mReachedPaint（颜色为progress\_reached\_color，样式为FILL），计算当前进度的百分比progressRatio = (float) getProgress() / getMax()，计算进度条的实际宽度reachedWidth = (int) (progressRatio \* (getMeasuredWidth() - mPaddingLeft - mPaddingRight - mTextWidth))，计算绘制的矩形区域reachedRect，它的宽度是reachedWidth，高度是progress\_bar\_height，位置与背景轨道对齐，调用 canvas.drawRect(reachedRect, mReachedPaint)。

绘制百分比文本 (Progress Text)：如果文本可见性为GONE，则跳过此步，使用mTextPaint（颜色为progress\_text\_color，大小为progress\_text\_size），拼接文本内容text = prefix + progress + suffix，计算文本的宽度textWidth = mTextPaint.measureText(text)，计算文本的绘制位置：

X坐标：通常在进度条的末端，即 reachedWidth + mPaddingLeft。为了让文本和进度条之间有一点间距，可能还会加上一个固定的偏移量。

Y坐标：为了让文本在进度条的垂直方向上居中，需要计算基线（baseline）的位置。这通常是 (getMeasuredHeight() - mTextBounds.height()) / 2 + mTextBounds.height()，其中 mTextBounds 是文本的边界矩形。

调用canvas.drawText(text, x, y, mTextPaint)。

注意：文本位置的计算是关键，NumberProgressBar会确保文本不会超出View的边界，例如，如果进度条快满了，文本可能会被绘制在View的最右侧，进度条的宽度也会相应缩短以给文本留出空间。

### 2.5、当调用setProgress() 时，进度条的变化是平滑的动画效果，这个动画是如何实现的？它使用了ValueAnimator吗？

NumberProgressBar的平滑动画效果是通过Android的ValueAnimator实现的。

实现方式：

1、NumberProgressBar内部维护了一个ValueAnimator的引用，例如mAnimator。

2、当调用setProgress(int progress)方法时，它并不会直接更新mProgress变量并立即重绘。

3、相反，它会检查是否启用了动画（通常是默认启用的），如果启用，它会：

3.1、取消当前可能正在运行的动画。

3.2、创建一个新的ValueAnimator，其值从当前进度 (mProgress) 过渡到目标进度 (progress)。

3.3、设置动画的时长（mAnimDuration）。

3.4、设置动画的插值器（Interpolator），默认通常是AccelerateDecelerateInterpolator。

3.5、为动画添加一个 AnimatorUpdateListener。

3.6、启动动画。

4、在onAnimationUpdate(ValueAnimator animation) 回调中，NumberProgressBar会获取动画当前帧的值（一个float或int），并将其设置为mCurrentProgress（或类似的变量），然后调用invalidate()来触发onDraw，从而实现进度的平滑更新。

5、动画结束后，mProgress会被更新到最终的目标值。

### 2.6、NumberProgressBar是如何将ValueAnimator的动画值更新到View的进度上的？onAnimationUpdate方法里做了什么？

这是NumberProgressBar动画实现的核心。

源码逻辑（简化）：

```java
// 在setProgress()方法内部
if(mUseAnimation){
    if(mAnimator != null && mAnimator.isRunning()) {
       mAnimator.cancel();
   }
if (mProgress==progress) {
    return;
}
mAnimator = ValueAnimator.ofInt(mProgress, progress);
mAnimator.setDuration(mAnimDuration);
mAnimator.setInterpolator(mInterpolator); // 例如 new AccelerateDecelerateInterpolator()
mAnimator.addUpdateListener(new ValueAnimator.AnimatorUpdateListener() {
        @Override
        public void onAnimationUpdate(ValueAnimator animation) {
        // 关键在这里
        int animatedValue = (int) animation.getAnimatedValue();
        // 更新一个用于绘制的临时进度变量，而不是直接更新 mProgress
        mCurrentProgress = animatedValue;
        // 触发重绘
        invalidate();
        }
      });
        mAnimator.start();
} else {
//如果不使用动画，则直接更新并立即重绘
       mProgress = progress;
       invalidate();
 }
```

onAnimationUpdate方法的作用：

**获取当前动画值：**通过animation.getAnimatedValue()获取ValueAnimator在当前时间点计算出的进度值，这个值是从起始进度到目标进度之间平滑过渡的。

**更新绘制进度：**将这个animatedValue赋值给一个专门用于绘制的成员变量，比如mCurrentProgress，注意：它通常不会直接更新mProgress（真正的进度值），直到动画结束，这样做是为了保证如果在动画期间再次调用setProgress，可以正确地从当前动画位置开始新的动画。

**触发重绘：**调用 invalidate()，这个方法会标记View的整个区域为“脏区域”，并请求系统在不久后调用onDraw方法。

**驱动onDraw：**每次invalidate()被调用，onDraw就会执行一次，在onDraw中，绘制进度条和文本时使用的是mCurrentProgress这个动态变化的值，从而视觉上呈现出平滑移动的效果。

### 2.7、如果想改变进度条的形状（比如从矩形变成圆角矩形或三角形）或者改变进度增长的动画插值器（Interpolator），需要修改哪些地方？

**改变进度条形状（例如，从矩形变为圆角矩形）：**

**修改Paint的Shader或使用Path：**

方法一（简单，适用于纯色）：对于纯色的进度条，可以在初始化mReachedPaint和mUnreachedPaint时，设置它们的style为STROKE并设置strokeCap为ROUND，但这只对线条两端起作用，如果进度条有一定高度，想让整个矩形的四个角都变圆，此方法不适用。

方法二（通用，推荐）：不使用canvas.drawRect()，而是使用canvas.drawRoundRect()或canvas.drawPath()。

在onDraw方法中，将绘制reachedRect和unreachedRect的canvas.drawRect()调用替换为canvas.drawRoundRect(rect, radius, radius, paint)，你需要为圆角半径增加一个自定义属性（例如 app:progress\_bar\_corner\_radius），或者，创建一个Path对象，用path.addRoundRect()添加圆角矩形路径，然后用canvas.drawPath(path, paint)绘制。

**主要修改文件：**NumberProgressBar.java的onDraw方法。

**改变进度增长的动画插值器 (Interpolator)：**

1、NumberProgressBar内部通常会有一个mInterpolator成员变量，它决定了动画的速度变化曲线。

2、你可以在代码中通过setInterpolator(Interpolator interpolator)方法来设置一个新的插值器。

3、常见的插值器有：

```nginx
AccelerateDecelerateInterpolator (默认)：先加速后减速。
LinearInterpolator：匀速。
AccelerateInterpolator：加速。
DecelerateInterpolator：减速。
BounceInterpolator：弹跳效果。
```

4、示例

```java
NumberProgressBar progressBar = findViewById(R.id.number_progress_bar);
progressBar.setInterpolator(new BounceInterpolator()); // 设置为弹跳插值器
progressBar.setProgress(80);
```

5、如果想让它可以通过XML属性设置，可以：在attrs.xml 中为NumberProgressBar添加一个enum或reference类型的属性，例如app:progress\_anim\_interpolator，在NumberProgressBar的构造函数中解析这个属性，并根据属性值创建对应的Interpolator对象赋值给mInterpolator。

### 2.8、百分比文本是如何精确地绘制在进度条末端的？它是如何计算文本的基线（baseline）位置以保证垂直居中的？

**文本绘制在进度条末端：**

1、首先，在onMeasure或专门的测量方法中，NumberProgressBar会预先计算出最长可能的文本（如 "100%"）的宽度mTextWidth，这通过mTextPaint.measureText("100%") 获得。

2、在onDraw中，计算进度条的可用宽度时，会留出mTextWidth的空间，例如，availableWidth = getMeasuredWidth() - mPaddingLeft - mPaddingRight - mTextWidth - mTextMargin（mTextMargin是文本和进度条之间的额外间距）。

3、进度条的实际宽度reachedWidth是基于这个availableWidth计算的。

4、文本的X坐标textX被设置为mPaddingLeft + reachedWidth + mTextMargin，这样，文本就紧跟在进度条的末端。

5、代码会确保textX不会超出View的右边界减去文本宽度和右边距，以防止文本被截断。

**文本基线 (Baseline) 计算与垂直居中：**绘制文本时，canvas.drawText(String text, float x, float y, Paint paint) 中的y参数并非文本的左上角或中心，而是文本的基线 (baseline)。

要实现垂直居中，需要精确计算这个基线的位置：

**获取文本边界：**使用mTextPaint.getTextBounds(String text, int start, int end, Rect bounds)方法，这个方法会将文本的边界矩形（包含ascent, descent, leading等）填充到传入的Rect 对象（bounds）中。

**计算中心位置：**

1、View在垂直方向上的可用高度中心是viewVerticalCenter = mPaddingTop + (getMeasuredHeight() - mPaddingTop - mPaddingBottom) / 2f;。

2、文本自身的高度是textHeight = bounds.height()。

3、文本的一半高度是 textHalfHeight = textHeight / 2f;。

**计算基线 (baseline)：**

1、bounds.top通常是一个负值，表示从baseline到文本顶部的距离（ascent）。

2、文本的视觉中心（中心轴线）在baseline下方 (bounds.bottom - bounds.top) / 2 - bounds.bottom 的位置，或者更简单地说是 -(bounds.top + bounds.bottom) / 2，这实际上是文本的ascent/2-descent/2。

3、为了让文本的视觉中心与View的垂直中心对齐，基线 y 坐标的计算公式通常是：float textY = viewVerticalCenter - (bounds.top + bounds.bottom) / 2f; 或者另一种等价且更易理解的方式：float baselineY = viewVerticalCenter + (textHeight / 2f) - bounds.bottom; 这里，bounds.bottom是descent（从baseline到文本底部的距离）。

通过上述复杂但精确的计算，NumberProgressBar能够将百分比文本完美地垂直居中绘制在进度条的末端。

**2.9、NumberProgressBar的onDraw代码实现**

```typescript
@Override
protected void onDraw(Canvas canvas) {
    if (mIfDrawText) {
        calculateDrawRectF();
    } else {
        calculateDrawRectFWithoutProgressText();
    }
    if (mDrawReachedBar) {
        canvas.drawRect(mReachedRectF, mReachedBarPaint);
    }
    if (mDrawUnreachedBar) {
        canvas.drawRect(mUnreachedRectF, mUnreachedBarPaint);
    }
    if (mIfDrawText)
        canvas.drawText(mCurrentDrawText, mDrawTextStart, mDrawTextEnd, mTextPaint);
}
```

三、WaveView项目解析

项目地址：https://github.com/gelitenight/WaveView

项目运行：

![图片](assets/21-congjiandandaofuza-4-gekaiyuanxiangmujiesuo-an/04-100001038.png)

项目定位：一个模拟水波动画效果的View。

### 3.1、WaveView通常用在什么场景？它的核心视觉效果是什么？

定义：WaveView是一个Android自定义视图，用于展示动态水波效果。

应用场景：常见于加载动画、进度指示（如音量条、水位显示）、数据可视化（如波动图表）等场景。

核心视觉效果：模拟水波的周期性起伏和水平移动，呈现出类似液体波动的动态效果，支持圆形或方形等形状的容器约束。

### 3.2、水波的动态效果是如何实现的？它是基于数学函数（如正弦/余弦函数）来计算波形的吗？

核心原理：基于正弦函数计算波形，通过周期性改变波形参数（如偏移量、振幅、水位），结合重绘实现动态效果。

数学基础：在createShader()方法中，使用正弦函数y = A\*sin(ωx + φ) + h 计算波形：

```css
A：振幅（mDefaultAmplitude）
ω：角频率（mDefaultAngularFrequency）
φ：相位偏移（通过 waveShiftRatio 控制）
h：水位基准线（mDefaultWaterLevel）
```

**代码依据：**

```cpp
// 计算波形的 Y 坐标
float beginY = (float) (mDefaultWaterLevel + mDefaultAmplitude * Math.sin(wx));
```

### 3.3、水波的移动和起伏是通过什么方式驱动的？是ValueAnimator还是Handler + Runnable？

**驱动方式：**使用ValueAnimator（属性动画）驱动，具体通过ObjectAnimator控制波形参数。

**动画类型：**

水平移动：通过 waveShiftRatio 控制波形水平偏移（无限循环）。

水位变化：通过 waterLevelRatio 控制水位上升/下降。

振幅变化：通过 amplitudeRatio 控制波浪高度变化（往返循环）。

**代码依据：**

```java
// 水平波动动画示例（WaveHelper.java）
ObjectAnimator waveShiftAnim = ObjectAnimator.ofFloat(mWaveView, "waveShiftRatio", 0f, 1f);
waveShiftAnim.setRepeatCount(ValueAnimator.INFINITE);
```

### 3.4、在onDraw方法中，WaveView是如何利用计算出的波形数据来绘制出波浪的？它使用了Path吗？

**绘制方式：**通过BitmapShader绘制预先生成的波形bitmap，而非直接使用Path。

**步骤解析：**

1、在createShader()中，生成包含前后两层波形的bitmap（基于正弦函数计算）。

2、将bitmap作为纹理（BitmapShader）设置给画笔mViewPaint。

3、在onDraw()中，通过矩阵mShaderMatrix调整纹理的偏移和缩放，再绘制对应形状（圆形/方形）的区域。

**代码依据：**

```javascript
// 生成波形bitmap并创建shader
mWaveShader = new BitmapShader(bitmap, Shader.TileMode.REPEAT, Shader.TileMode.CLAMP);
mViewPaint.setShader(mWaveShader);

// onDraw中绘制形状（简化）
canvas.drawCircle(centerX, centerY, radius, mViewPaint); // 圆形
// 或 canvas.drawRect(0, 0, width, height, mViewPaint); // 方形
```

### 3.5、WaveView是如何实现水波的渐变效果和透明度的？

透明度控制：通过颜色值的alpha通道实现，例如默认颜色#28FFFFFF（前两位为alpha值，0x28表示约16%透明度）。

渐变效果：通过叠加两层不同透明度的波形（frontWaveColor和behindWaveColor）实现层次感。

**代码依据：**

```php
// 默认颜色定义（WaveView.java）
public static final int DEFAULT_BEHIND_WAVE_COLOR = Color.parseColor("
#28FFFFFF
"); // 透明度较低
public static final int DEFAULT_FRONT_WAVE_COLOR = Color.parseColor("
#3CFFFFFF
");  // 透明度较高
// 设置颜色的方法
public void setWaveColor(int behindWaveColor, int frontWaveColor) { ... }
```

### 3.6、如果想在一个WaveView中实现两层不同频率和振幅的波浪叠加效果，应该如何修改代码？

**修改思路：**

**增加参数：**为第二层波形添加独立的振幅（amplitudeRatio2）、频率（waveLengthRatio2）等属性。

**调整波形计算：**在createShader()中，基于新参数计算第二层波形的Y坐标，与现有波形叠加。

**独立动画控制：**为第二层波形的参数（如偏移量、振幅）添加单独的ObjectAnimator。

**代码示例（核心修改）：**

```cpp
// 新增第二层波形计算（createShader() 中）
float[] waveY2 = new float[endX];
double angularFreq2 = 2.0f * Math.PI / waveLengthRatio2 / getWidth(); // 不同频率
for (int beginX = 0; beginX < endX; beginX++) {
    double wx = beginX * angularFreq2 + phase2; // 独立相位
    waveY2[beginX] = (float) (mDefaultWaterLevel + amplitude2 * Math.sin(wx));
}
// 绘制第二层波形
wavePaint.setColor(secondWaveColor);
for (int beginX = 0; beginX < endX; beginX++) {
    canvas.drawLine(beginX, waveY2[beginX], beginX, endY, wavePaint);
}
```

### 3.7、水波动画需要频繁地重绘，WaveView源码中是否有做过性能优化？例如，是否合理地使用了invalidate()或postInvalidateOnAnimation()？

**现有优化：**

1、仅在参数变化时调用invalidate()（如setWaveShiftRatio()中判断值变化后才重绘）。

2、使用BitmapShader复用波形bitmap，避免每次绘制重新计算像素。

**可改进点：**

1、目前使用invalidate()触发重绘，可替换为postInvalidateOnAnimation()，更适合动画场景（与屏幕刷新率同步）。

2、减少不必要的onSizeChanged()触发（如优化createShader()的调用时机）。

### 3.8、如何让WaveView响应触摸事件，比如根据用户的手指位置来改变波峰的位置？

**实现步骤：**

重写触摸事件：在WaveView中重写onTouchEvent()，记录手指X坐标。

关联相位偏移：将手指 X 坐标转换为波形的相位偏移（waveShiftRatio 或直接修改mShaderMatrix的平移）。

实时更新：在触摸事件中动态调整波形参数并调用 invalidate()。

**代码示例：**

```cs
@Override
public boolean onTouchEvent(MotionEvent event) {
    if (event.getAction() == MotionEvent.ACTION_MOVE) {
        float x = event.getX();
        // 将 X 坐标转换为 0~1 的偏移比例
        float shiftRatio = x / getWidth();
        setWaveShiftRatio(shiftRatio); // 触发重绘
        return true;
    }
   return super.onTouchEvent(event);
}
```

**3.9、WaveView的onDraw代码实现**

```java
@Override
protected void onDraw(Canvas canvas) {
    // modify paint shader according to mShowWave state
    if (mShowWave && mWaveShader != null) {
        // first call after mShowWave, assign it to our paint
        if (mViewPaint.getShader() == null) {
            mViewPaint.setShader(mWaveShader);
        }
        // sacle shader according to mWaveLengthRatio and mAmplitudeRatio
        // this decides the size(mWaveLengthRatio for width, mAmplitudeRatio for height) of waves
        mShaderMatrix.setScale(
                mWaveLengthRatio / DEFAULT_WAVE_LENGTH_RATIO,
                mAmplitudeRatio / DEFAULT_AMPLITUDE_RATIO,
                0,
                mDefaultWaterLevel);
        // translate shader according to mWaveShiftRatio and mWaterLevelRatio
        // this decides the start position(mWaveShiftRatio for x, mWaterLevelRatio for y) of waves
        mShaderMatrix.postTranslate(
                mWaveShiftRatio * getWidth(),
                (DEFAULT_WATER_LEVEL_RATIO - mWaterLevelRatio) * getHeight());
        // assign matrix to invalidate the shader
        mWaveShader.setLocalMatrix(mShaderMatrix);
        float borderWidth = mBorderPaint == null ? 0f : mBorderPaint.getStrokeWidth();
        switch (mShapeType) {
            case CIRCLE:
                if (borderWidth > 0) {
                    canvas.drawCircle(getWidth() / 2f, getHeight() / 2f,
                            (getWidth() - borderWidth) / 2f - 1f, mBorderPaint);
                }
                float radius = getWidth() / 2f - borderWidth;
                canvas.drawCircle(getWidth() / 2f, getHeight() / 2f, radius, mViewPaint);
                break;
            case SQUARE:
                if (borderWidth > 0) {
                    canvas.drawRect(
                            borderWidth / 2f,
                            borderWidth / 2f,
                            getWidth() - borderWidth / 2f - 0.5f,
                            getHeight() - borderWidth / 2f - 0.5f,
                            mBorderPaint);
                }
                canvas.drawRect(borderWidth, borderWidth, getWidth() - borderWidth,
                        getHeight() - borderWidth, mViewPaint);
                break;
        }
    } else {
        mViewPaint.setShader(null);
    }
}
```

四、ProgressTimeBar项目解析

项目地址：https://github.com/Wiser-Wong/ProgressTimeBar

项目运行：

![图片](assets/21-congjiandandaofuza-4-gekaiyuanxiangmujiesuo-an/05-100001040.png)

项目定位： 一个用于视频播放器等场景，支持拖动、点击，并带有时间刻度和缓存进度显示的复杂进度条。

### 4.1、ProgressTimeBar比NumberProgressBar复杂在哪里？它主要解决了哪些额外的问题？

**复杂度体现：**

NumberProgressBar通常是单一进度展示（如下载进度），而ProgressTimeBar更复杂，体现在：

1、支持多进度层（播放进度、缓冲进度、未播放区域）。

2、集成时间文本显示（左右两侧时间）。

3、复杂的触摸交互（拖动滑块、点击跳转）。

4、样式高度自定义（渐变颜色、阴影、图片资源替代颜色）。

5、支持缓冲进度独立展示。

**解决的额外问题：**

1、多媒体场景下的时间同步展示（如视频/音频播放进度与时间对应）。

2、拖动滑块时的精确时间计算与反馈。

3、多状态进度（已播放、缓冲、未播放）的视觉区分。

4、高度定制化UI需求（渐变、阴影、自定义图片等）。

4.2、从功能上看，ProgressTimeBar可以拆解为几个部分（例如：背景轨道、缓存进度、播放进度、拖动滑块、时间刻度、时间文本等），请列举你观察到的所有组成部分。

ProgressTimeBar的组成部分包括：

**基础轨道：**未播放区域（背景），支持颜色或图片绘制。

**缓冲进度条：**已缓冲但未播放的区域，独立于播放进度。

**播放进度条：**已播放的区域，可配置渐变颜色或图片。

**拖动滑块（Bar）：**用于交互的滑块，支持颜色、图片、阴影效果。

**时间文本：**左侧：当前播放时间（如 01:23），右侧：总时长（如 05:00）。

**交互区域：**滑块点击/拖动区域、进度条点击跳转区域。

**辅助样式：**滑块阴影、进度条圆角、各区域间距（如时间与进度条的间距）。

4.3、这个View涉及到大量的触摸交互和区域判断，它是如何管理各个功能区域（如滑块的点击区域、刻度的绘制区域）的坐标和尺寸的？

ProgressTimeBar通过以下方式管理坐标和尺寸：

矩形区域（RectF）：定义各组件的绘制范围，如：

```bash
progressUnPlayRect：未播放区域的矩形范围。
progressPlayRect：播放进度的矩形范围。
barRect：滑块的位置和大小。
lTimeRect/rTimeRect：左右时间文本的绘制区域。
```

**初始化与更新：**

1、在initRect()中初始化基础区域。

2、随View尺寸变化（如onMeasure或onSizeChanged）更新各区域坐标。

3、进度变化时（如setCurrentDuration）动态调整progressPlayRect和barRect的位置。

4、触摸区域判断：通过RectF.contains(x, y)检查触摸点是否在滑块（barRect）或进度条区域内。

4.4、onDraw方法中，各个组成部分的绘制顺序是怎样的？为什么？

绘制顺序及原因如下（结合代码中onDraw逻辑推测）：

**未播放区域：**作为底层背景，先绘制以避免覆盖其他元素。

**缓冲进度条：**绘制在未播放区域之上，体现已缓冲部分。

**播放进度条：**绘制在缓冲进度条之上，覆盖已播放部分。

**时间文本：**绘制在进度条两侧，避免被滑块遮挡（文本通常在最上层或独立区域）。

**滑块（Bar）：**作为交互核心元素，最后绘制以确保可见性，覆盖进度条。

**原因：**遵循“从底层到顶层”的绘制逻辑，确保视觉层次正确（如滑块在最上层，文本不被进度条遮挡）。

4.5、触摸事件 (OnTouchEvent)是ProgressTimeBar最核心的部分，请详细描述它是如何处理ACTION\_DOWN, ACTION\_MOVE, ACTION\_UP事件来实现拖动功能的？

**事件流程：**

**ACTION\_DOWN：**

1、记录触摸坐标（downX/downY）。

2、检查是否点击滑块：通过barRect.contains(downX, downY) 判断，若命中则标记isPressBar = true。

**ACTION\_MOVE：**

1、若isPressBar为true，计算当前X坐标与初始X的偏移量。

2、根据偏移量计算对应的时间：

进度条总宽度 = 控件宽度 - 左右时间文本宽度 - 间距。

时间占比 = （当前X - 进度条起始X）/ 进度条总宽度。

对应时间 = 时间占比 × 总时长（maxDuration）。

3、更新滑块位置（barRect）和播放进度，并触发重绘。

**ACTION\_UP：**

1、若存在拖动（isMove = true），通过seekListener回调最终时间。

2、重置状态（isPressBar = false、isMove = false）。

**关键细节：**

滑块命中判断：通过barRect.contains(x, y)检查触摸点是否在滑块的矩形区域内。

时间计算：基于触摸位置在进度条总宽度中的占比，映射到总时长范围内的时间。

磁吸效果：代码中未明确体现磁吸效果，若需实现，可在计算时间后对结果进行取整（如吸附到最近的秒数）。

4.6、拖动过程中，View的状态会发生变化（例如，从正常状态变为拖动状态），它是如何管理这些状态的？状态变化时，UI是如何响应的？

**核心状态变量：**

```bash
isPressBar：是否按压滑块；
isMove：是否正在拖动；
currentDuration/bufferDuration：当前播放/缓冲时间（数据状态）。
```

**状态变化与UI响应：**

按压滑块时（isPressBar = true）：可能通过调整滑块大小或阴影强度反馈（如touchBarHeight改变）。

拖动时（isMove = true）：实时更新barRect和progressPlayRect，并触发invalidate() 重绘。

释放时（ACTION\_UP）：通过seekListener通知外部状态变化，UI恢复正常样式。

### 4.7、性能优化

**重绘优化：**

代码中未明确使用invalidate(Rect)局部重绘，而是通过invalidate()全局重绘，但通过状态变量（如isMove）减少不必要的重绘触发。

关闭硬件加速（setLayerType(View.LAYER\_TYPE\_SOFTWARE, null)）避免渐变绘制异常，但可能影响性能（需权衡）。

**文本与刻度缓存：**

时间文本的绘制依赖currentDuration和maxDuration，每次进度变化需重新计算，未明显缓存。

若视图大小不变，时间文本的位置（lTimeRect/rTimeRect）仅在初始化时计算，减少重复计算。

4.8、如果想在进度条上增加一个 “标记点”（Bookmark）功能，你会如何修改代码架构来支持这个新功能？

**数据结构：**新增List<Long> bookmarks存储标记点的时间（或进度值），定义标记点样式（颜色、大小、图标等）的属性（如bookmarkColor、bookmarkSize）。

**绘制逻辑：**在onDraw中，在进度条上方/下方额外绘制标记点：根据标记点时间计算X坐标（同滑块位置计算逻辑），绘制圆形或图标（通过Canvas.drawCircle或Drawable.draw）。

**交互支持：**触摸事件中判断是否点击标记点（新增bookmarkRect区域判断），新增OnBookmarkClickListener回调点击事件。

**状态管理：**新增addBookmark(long time)、removeBookmark(long time)等方法管理标记点，标记点变化时触发invalidate()重绘。

通过上述修改，可在不破坏原有架构的前提下，扩展标记点功能。

**4.9、ProgressTimeBar的onDraw代码实现**

```typescript
@Override protected void onDraw(Canvas canvas) {
    super.onDraw(canvas);
    canvas.save();
    refreshRect();
    // 画时间
    canvasTime(canvas);
    // 画进度条
    canvasProgress(canvas);
    canvas.restore();
}
```

## 五、项目横向对比

### 5.1、复杂度梯度

这四个项目的复杂度梯度非常明显，大致可以排序为：CircleImageView < NumberProgressBar < WaveView < ProgressTimeBar

从CircleImageView到ProgressTimeBar，开发难度主要增加在以下几个方面：

**从“静态”到“动态”：**CircleImageView是纯静态的，一旦绘制完成就不再变化，NumberProgressBar、WaveView和ProgressTimeBar都是动态的，需要处理动画和频繁的重绘，这要求开发者理解动画原理（如ValueAnimator），并处理好性能问题。

**从“单一功能”到“多功能集成”：**CircleImageView和NumberProgressBar功能相对单一，分别专注于“圆形裁剪”和“带文本进度条”，ProgressTimeBar则集成了进度展示、缓存展示、时间文本、拖动交互、点击交互等多个功能于一体，这需要更复杂的状态管理和绘制逻辑。

**从“无交互”到“复杂手势交互”：**CircleImageView、NumberProgressBar（基本无交互）、WaveView（通常也无复杂交互）都不需要处理复杂的用户输入，ProgressTimeBar的核心就是交互。它需要精确处理onTouchEvent中的ACTION\_DOWN, ACTION\_MOVE, ACTION\_UP事件，涉及到点击区域判断、拖动逻辑、坐标计算、状态切换等，这是自定义View中比较高级和复杂的部分。

**从“简单绘制”到“复杂计算与绘制”：**

1、CircleImageView和NumberProgressBar的绘制逻辑相对直接，主要是绘制矩形、圆形和文本。

2、WaveView需要基于数学函数（正弦/余弦）计算波形数据，然后使用Path进行绘制。

3、ProgressTimeBar需要在同一onDraw中绘制多个层次（背景、缓存、进度、滑块、文本），并且要处理它们之间的位置关系和遮挡问题。

**从“独立 View”到“组件化思想”：**虽然它们都是单个View，但ProgressTimeBar的内部实现更像一个微型的组件系统，它将不同的绘制任务（如绘制时间、绘制滑块）分解成独立的方法，便于管理和维护，为其增加新功能（如书签）也需要考虑如何优雅地融入现有架构。

### 5.2、核心技术点

![图片](assets/21-congjiandandaofuza-4-gekaiyuanxiangmujiesuo-an/06-100001043.png)

### 5.3、最佳实践

从这些优秀的开源项目中，我们可以提炼出以下自定义View开发的最佳实践：

**一、清晰的自定义属性设计**

为所有可定制项提供属性：这四个项目都很好地展示了这一点，从CircleImageView的边框到ProgressTimeBar的滑块图片，几乎所有视觉元素都可以通过XML属性或代码进行设置。

使用declare-styleable：在attrs.xml中定义属性，使布局文件中的配置清晰明了。

提供默认值：确保即使不设置任何自定义属性，View也能有一个合理的默认外观。

**二、高效的对象管理**

避免在onDraw中创建对象：Paint, RectF, Path, Bitmap等对象的创建和销毁是有开销的，应将它们作为成员变量在构造函数或init()方法中初始化，并在onDraw中重复使用，CircleImageView和NumberProgressBar都很好地做到了这一点。

**三、合理的性能优化**

谨慎使用invalidate()：只在真正需要重绘时才调用 invalidate()，对于动画，可以使用postInvalidateOnAnimation()来与屏幕刷新率同步，获得更平滑的效果。

使用clipRect()减少绘制区域：如果View的某些部分在一帧内没有变化，可以使用canvas.clipRect()来限制绘制区域，提高效率（虽然这四个项目中未大量使用，但这是一个重要技巧）。

硬件加速：对于复杂的Canvas操作，默认开启硬件加速通常能带来性能提升，但也要注意某些操作在硬件加速下可能会有兼容性问题。

**四、健壮的测量逻辑 (onMeasure)**

正确处理MeasureSpec：理解EXACTLY, AT\_MOST, UNSPECIFIED三种模式，并为View计算出合理的宽高。

考虑padding：在计算实际绘制区域时，务必将padding考虑进去。

**五、优雅的交互处理 (onTouchEvent)**

状态机思想：将交互过程视为不同状态的转换（如ProgressTimeBar的空闲、按压、拖动状态），使逻辑更清晰。

使用MotionEvent的历史数据：在ACTION\_MOVE中，为了处理快速滑动，可以考虑使用event.getHistoricalX(i)来获取历史事件点，使拖动更流畅。

处理ACTION\_CANCEL：不要忘记处理ACTION\_CANCEL事件，以正确重置状态。

**六、模块化和可读性**

拆分复杂逻辑：将onDraw中复杂的绘制逻辑拆分成多个小方法（如drawBackground(), drawProgress(), drawThumb()），使代码更易于阅读和维护，ProgressTimeBar在这方面做得很好。

清晰的命名：使用有意义的变量名和方法名，让代码自己“说话”。

**七、良好的封装性**

暴露必要的API：提供清晰的setter和getter方法来更新View的状态（如setProgress(), setImageResource()），而不是让用户直接操作内部成员变量。

使用回调接口：当View内部发生重要事件（如ProgressTimeBar拖动结束）时，通过回调接口（OnSeekBarChangeListener）通知外部，实现解耦。

通过学习和模仿这些最佳实践，你可以开发出结构清晰、性能优异、易于维护和扩展的高质量自定义View。

## 六、Android自定义View总结

通过对CircleImageView、NumberProgressBar、WaveView和ProgressTimeBar四个开源项目的逐层拆解，我们不仅领略了Android自定义View从简单到复杂的演进脉络，更提炼出了核心开发方法论：入门级控件重基础（如CircleImageView的BitmapShader运用），功能型控件强定制（如NumberProgressBar的属性设计与动画实现），动态控件讲算法（如WaveView的正弦函数波形计算），复杂控件重架构（如ProgressTimeBar的事件处理与状态管理），这些项目共同印证了自定义View开发的核心逻辑，以onMeasure定尺寸、onDraw绘形态、onTouchEvent响交互，再结合动画、性能优化等技巧，即可实现从基础到高阶的各类组件，无论是日常开发中的UI定制需求，还是复杂交互场景的解决方案，这些开源项目的设计思想与最佳实践，都将为我们提供宝贵的参考，助力我们在自定义View的道路上稳步前行。
