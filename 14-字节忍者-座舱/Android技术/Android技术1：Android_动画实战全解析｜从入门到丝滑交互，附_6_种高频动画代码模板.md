原文地址：http://mp.weixin.qq.com/s?__biz=MzkwODYyNzk1NQ==&mid=2247491564&idx=1&sn=1236eaccdd9392a0f1a546992228f572&chksm=c180d8e14729f06c4e9823df56ef0b7c4541aa4ffac920f519b25e0edea5c2d497a7e33f5bba

# Android技术1：Android 动画实战全解析｜从入门到丝滑交互，附 6 种高频动画代码模板

公众号：字节忍者 | 作者：字节忍者 | 发布时间：2026-04-14 07:00

![封面图](Android技术1：Android_动画实战全解析｜从入门到丝滑交互，附_6_种高频动画代码模板_img_01.jpg)


不知道你有没有类似的体验：两款功能几乎一致的应用，一款点击按钮死气沉沉、页面切换干涩突兀，另一款按下时有细微缩放、弹窗优雅浮现、列表滑动自带惯性。哪怕前者功能再强大，你也会下意识觉得后者更「跟手」、更「高级」，甚至愿意多玩一会儿。

这就是动效设计的力量——它早已不是可有可无的点缀，而是影响留存与口碑的「隐形骨架」。现在的 Android 面试与项目评审中，能否写一手流畅的自定义动画，往往就是区分初级与资深工程师的分水岭。但许多同行要么止步于系统默认效果，要么被「动画 API 好难」的念头劝退。其实根本原因就两个：一是没理清动画体系的脉络，二是不懂得根据场景挑选最合适的 API。

本文专门为 Android 开发者准备了一份 **「动画实战路线图」**，同时兼顾传统 View 架构与 Jetpack Compose 体系。我们将拆解 6 种（实际 7 种）日常开发中最高频的动画样式，从基础的平移、缩放，到进阶的状态切换与手势联动，每种都提供可直接复用的代码片段、详细注释及适用场景。无论你是接手老项目，还是从零开始搭建新应用，都能迅速找到趁手的武器，让你的 App 交互立刻「活」起来。

## 一、先认清格局：View 动画 vs Compose 动画，我该用哪个？

目前 Android 平台并存两套动画解决方案，新手很容易迷茫。其实无需二选一，看项目阶段决定即可，二者的设计思想相通，掌握其一后再学另一套成本极低。

- **View 体系动画**   基于传统的 `View` / `ViewGroup` 实现，涵盖补间动画、帧动画与属性动画三大类。它是无数老项目的基石，兼容所有历史版本，核心思路是直接操作 `View` 的属性或渲染效果。
- **Compose 体系动画**   基于声明式 UI 的现代化方案，Google 主推。代码量更少、组合性更强，动画生命周期完全由状态驱动，你不再需要手动 `start()` 或 `cancel()`。是新项目与跨平台（Compose Multiplatform）开发的默认选择。

**建议路线**：若你在维护老代码库，优先吃透 **属性动画**（补间与帧动画作为辅助）；若项目已迁移至 Compose，直接学习 Compose 动画即可，语法更清爽，坑也更少。本文会双线并进，且重点放在 Compose 实战上（毕竟这是未来趋势）。

## 二、View 体系核心动画｜老项目的三把利刃

View 动画体系中，补间动画作为入门砖，属性动画是真正的灵魂（解决了补间动画的致命缺陷），帧动画则专治简单帧序列。下面我们通过可直接运行的代码，把这三类讲透彻。

### 1. 补间动画：平移 / 缩放 / 旋转 / 淡入淡出

补间动画（Tween Animation）只要求你定义「起点」与「终点」，中间过程由系统自动插值。它支持位移、缩放、旋转、透明度四种基础变换，既可单独使用也能组合叠加。

**适用场景**：按钮点击反馈、图标小范围晃动、页面元素淡出等非交互性修饰效果。
**重要限制**：它只改变 `View` 的绘制位置，不改变其实际布局坐标。也就是说，一个按钮平移后，点击原位置依然能触发事件，这一点务必留意。

#### 代码示范：点击登录按钮时同时缩放与变淡

**第一步：在 `res/anim` 目录新建 `click_feedback.xml`**

```
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android"
    android:duration="280"
    android:fillAfter="true">
    <!-- 以控件中心为锚点，缩小到 0.96 倍 -->
    <scale
        android:fromXScale="1.0"
        android:toXScale="0.96"
        android:fromYScale="1.0"
        android:toYScale="0.96"
        android:pivotX="50%"
        android:pivotY="50%" />
    <!-- 透明度从 1.0 降到 0.75 -->
    <alpha
        android:fromAlpha="1.0"
        android:toAlpha="0.75" />
</set>
```

# **第二步：在 Activity 或 Fragment 中触发动画**

```
import android.os.Bundle
import android.view.animation.AnimationUtils
import androidx.appcompat.app.AppCompatActivity
import kotlinx.android.synthetic.main.activity_main.*

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val clickAnim = AnimationUtils.loadAnimation(this, R.anim.click_feedback)
        btnSignIn.setOnClickListener {
            it.startAnimation(clickAnim)
            // 执行登录逻辑 ...
        }
    }
}
```

### 2. 属性动画：View 动画的「完全体」

补间动画的最大痛点是视觉与实际的割裂，而属性动画（`ObjectAnimator` / `ValueAnimator`）直接通过反射修改 `View` 的真实属性（例如 `translationX`、`alpha`、`scaleX`），动画结束后控件的新状态会被永久保留。它是 View 体系中出场率最高的成员。

**适用场景**：底部弹窗浮起、购物车商品抛物线飞入、进度条数值变化等需要真实交互的场景。

#### 代码示范：底部对话框从下向上滑出并淡入

无需 XML，纯 Kotlin 代码更灵活。

```
import android.animation.AnimatorSet
import android.animation.ObjectAnimator
import android.os.Bundle
import android.view.View
import androidx.appcompat.app.AppCompatActivity
import kotlinx.android.synthetic.main.activity_main.*

class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        dialogContainer.visibility = View.GONE

        btnShowDialog.setOnClickListener {
            dialogContainer.visibility = View.VISIBLE
            // 平移动画：从下方 600 像素处回归原位
            val slide = ObjectAnimator.ofFloat(dialogContainer, "translationY", 600f, 0f)
            // 透明度动画：从完全透明到不透明
            val fade = ObjectAnimator.ofFloat(dialogContainer, "alpha", 0f, 1f)

            AnimatorSet().apply {
                playTogether(slide, fade)
                duration = 300
                start()
            }
        }
    }
}
```

> 💡 提示：真实项目中应将像素值转换为 dp，以适配不同分辨率。

### 3. 帧动画：让静态图片动起来

帧动画（Frame Animation）通过按顺序播放多张图片来产生动画效果，类似 GIF。实现简单，但对内存敏感，切忌使用大尺寸图片或过多帧数。

**适用场景**：加载中的菊花转动、表情包动态效果、引导页小动效。

#### 代码示范：自定义 Loading 指示器

**第一步：在 `res/drawable` 创建 `loading_spinner.xml`**

```
<?xml version="1.0" encoding="utf-8"?>
<animation-list xmlns:android="http://schemas.android.com/apk/res/android"
    android:oneshot="false">
    <item android:drawable="@drawable/ic_loading_01" android:duration="80" />
    <item android:drawable="@drawable/ic_loading_02" android:duration="80" />
    <item android:drawable="@drawable/ic_loading_03" android:duration="80" />
    <item android:drawable="@drawable/ic_loading_04" android:duration="80" />
</animation-list>
```

# ****第二步：在代码中启动与停止****

```
import android.graphics.drawable.AnimationDrawable
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import kotlinx.android.synthetic.main.activity_main.*

class MainActivity : AppCompatActivity() {
    private lateinit var loadingDrawable: AnimationDrawable

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        ivLoading.setBackgroundResource(R.drawable.loading_spinner)
        loadingDrawable = ivLoading.background as AnimationDrawable
        loadingDrawable.start()
    }

    override fun onDestroy() {
        super.onDestroy()
        loadingDrawable.stop() // 及时释放资源
    }
}
```

## 三、Compose 体系动画｜新项目的四大金刚

Jetpack Compose 的动画哲学是 **「状态驱动」**：你只需声明一个状态变量，当它的值发生改变时，动画会无痕衔接。这大幅降低了代码量并避免了生命周期管理问题。以下四种 API 足以覆盖 90% 的 Compose 动画需求。

> 确保 `build.gradle` 已包含：

```
implementation "androidx.compose.animation:animation:1.6.0"
```

### 1. 基础属性动画：`animate*AsState`

这是 Compose 中最常用的动画 Hook，支持 `Float`、`Dp`、`Color`、`Int` 等多种类型。只需传入目标值，就能得到一段平滑的过渡。

**适用场景**：按钮悬浮缩放、文字颜色渐变、卡片阴影变化等单属性动画。

#### 代码示范：带动画的按钮组件

```
import androidx.compose.animation.animateFloatAsState
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material3.Text
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.scale
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp

@Composable
fun AnimatedLoginButton() {
    var pressed by remember { mutableStateOf(false) }

    val buttonScale by animateFloatAsState(
        targetValue = if (pressed) 0.94f else 1f,
        animationSpec = tween(durationMillis = 240)
    )

    Text(
        text = "立即登录",
        color = Color.White,
        fontSize = 18.sp,
        modifier = Modifier
            .size(220.dp, 52.dp)
            .background(Color(0xFF1976D2), RoundedCornerShape(12.dp))
            .scale(buttonScale)  // 应用缩放动画
            .clickable { pressed = !pressed }
    )
}
```

### 2. 显隐切换动画：`AnimatedVisibility`

专门处理组件的出现与消失，内置多种进入/退出动画效果，支持自定义组合。

**适用场景**：错误提示条、下拉筛选面板、操作成功弹窗等需要优雅显隐的组件。

#### 代码示范：从屏幕底部滑入的提示框

```
import androidx.compose.animation.*
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.material3.Button
import androidx.compose.material3.Text
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp

@Composable
fun SlideUpDialog() {
    var visible by remember { mutableStateOf(false) }

    Column(Modifier.padding(24.dp)) {
        Button(onClick = { visible = true }) {
            Text("弹出消息")
        }

        AnimatedVisibility(
            visible = visible,
            enter = slideInVertically(initialOffsetY = { it }) + fadeIn(),
            exit = slideOutVertically(targetOffsetY = { it }) + fadeOut()
        ) {
            Box(
                modifier = Modifier
                    .fillMaxWidth()
                    .height(180.dp)
                    .background(Color.LightGray.copy(alpha = 0.9f)),
                contentAlignment = Alignment.Center
            ) {
                Text("操作已成功！")
            }
        }
    }
}
```

### 3. 无限循环动画：`rememberInfiniteTransition`

当你需要一个永不停止的动画（例如旋转、脉冲）时，`InfiniteTransition` 是最佳选择，它无需手动管理循环。

**适用场景**：加载中图标旋转、列表骨架屏闪烁、轮播图自动滚动。

#### 代码示范：永动旋转的加载图标

```
import androidx.compose.animation.core.*
import androidx.compose.foundation.Image
import androidx.compose.foundation.layout.size
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.rotate
import androidx.compose.ui.res.painterResource
import androidx.compose.ui.unit.dp

@Composable
fun SpinningLoader() {
    val infiniteTransition = rememberInfiniteTransition()
    val rotationAngle by infiniteTransition.animateFloat(
        initialValue = 0f,
        targetValue = 360f,
        animationSpec = infiniteRepeatable(
            animation = tween(1000, easing = LinearEasing)
        )
    )

    Image(
        painter = painterResource(id = R.drawable.ic_loading),
        contentDescription = "加载中",
        modifier = Modifier
            .size(48.dp)
            .rotate(rotationAngle)
    )
}
```

### 4. 手势驱动动画：`animateOffsetAsState` 结合拖拽

当动画需要跟随用户手指滑动时，可以借助 `Modifier.draggable` 或 `pointerInput` 捕获位移增量，再通过 `animate*AsState` 实现松手后的平滑回弹。

**适用场景**：侧滑删除、拖动排序、下拉刷新头部。

#### 代码示范：可拖拽并自动归位的方块

```
import androidx.compose.animation.animateOffsetAsState
import androidx.compose.foundation.background
import androidx.compose.foundation.gestures.detectDragGestures
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.size
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.unit.dp

@Composable
fun DraggableBox() {
    var dragOffset by remember { mutableStateOf(Offset.Zero) }

    val animatedOffset by animateOffsetAsState(
        targetValue = dragOffset,
        animationSpec = spring(stiffness = Spring.StiffnessLow)
    )

    Box(
        modifier = Modifier
            .size(100.dp)
            .background(Color.Red)
            .pointerInput(Unit) {
                detectDragGestures { change, dragAmount ->
                    change.consume()
                    dragOffset += dragAmount
                }
            }
            .graphicsLayer {
                translationX = animatedOffset.x
                translationY = animatedOffset.y
            }
    )
}
```

## 四、综合实战：打造丝滑的登录流程动画（Compose 版）

下面我们整合前面所学的 `animateFloatAsState` 与 `AnimatedVisibility`，构建一个真实登录页的动画流程：点击按钮时缩放反馈 → 模拟网络请求 → 登录成功弹窗从底部优雅滑入。

```
import androidx.compose.animation.*
import androidx.compose.foundation.background
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.scale
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import kotlinx.coroutines.delay

@Composable
fun LoginScreen() {
    var username by remember { mutableStateOf("") }
    var password by remember { mutableStateOf("") }
    var isLogging by remember { mutableStateOf(false) }
    var showSuccess by remember { mutableStateOf(false) }

    val buttonScale by animateFloatAsState(
        targetValue = if (isLogging) 0.94f else 1f,
        animationSpec = tween(240)
    )

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Spacer(modifier = Modifier.height(80.dp))

        OutlinedTextField(
            value = username,
            onValueChange = { username = it },
            label = { Text("账号") },
            modifier = Modifier.fillMaxWidth(),
            singleLine = true
        )

        Spacer(modifier = Modifier.height(16.dp))

        OutlinedTextField(
            value = password,
            onValueChange = { password = it },
            label = { Text("密码") },
            modifier = Modifier.fillMaxWidth(),
            singleLine = true,
            keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Password)
        )

        Spacer(modifier = Modifier.height(48.dp))

        Box(
            modifier = Modifier
                .size(240.dp, 52.dp)
                .scale(buttonScale)
                .background(Color(0xFF1976D2), RoundedCornerShape(26.dp))
                .clickable(enabled = !isLogging) {
                    isLogging = true
                    // 模拟登录请求
                    kotlinx.coroutines.MainScope().launch {
                        delay(1200)
                        isLogging = false
                        showSuccess = true
                    }
                },
            contentAlignment = Alignment.Center
        ) {
            Text("登录", color = Color.White, fontSize = 18.sp)
        }

        AnimatedVisibility(
            visible = showSuccess,
            enter = slideInVertically(initialOffsetY = { it }) + fadeIn(),
            exit = slideOutVertically(targetOffsetY = { it }) + fadeOut()
        ) {
            Card(
                modifier = Modifier
                    .padding(top = 32.dp)
                    .fillMaxWidth()
                    .height(120.dp),
                colors = CardDefaults.cardColors(containerColor = Color(0xFFE8F5E9))
            ) {
                Box(contentAlignment = Alignment.Center) {
                    Text("登录成功！正在跳转...", color = Color(0xFF2E7D32))
                }
            }
        }
    }
}
```

# ****只需将 `LoginScreen` 放入 `setContent` 中即可运行，一个具备完整动画链的登录界面就完成了。****

## 五、写在最后

无论是维护老旧的 View 代码，还是拥抱全新的 Compose 世界，动画的本质始终如一：**它是对用户注意力的温柔引导，而不是炫技的舞台**。优秀的动效往往让用户「无感」——只觉得用起来顺手，却说不出哪里好。

从补间动画到 `animateFloatAsState`，从手动管理生命周期到状态驱动，Android 动画 API 一直在进化，但设计思想从未改变。建议新手先把本文提到的 6~7 种基础动画跑通，理解每个 API 的适用边界，再根据项目需要深入 Lottie 或 MotionLayout 等进阶领域。

现在，打开你的 IDE，挑一个场景把动画加进去。你会发现，让 App 「活」起来，真的没有那么难。