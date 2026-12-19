原文地址：http://mp.weixin.qq.com/s?__biz=MzkwODYyNzk1NQ==&mid=2247491077&idx=1&sn=8c0e1642ffa658c1018b23dc52464a00&chksm=c1b11d450d4cf314d88813b72f3360db96ffd5fad4fc9f83c80c29e00aec869553570111d7c3

# 车载应用开发5：Android副屏显示技术深度解析：从基础实现到底层优化

公众号：字节忍者 | 作者：字节忍者 | 发布时间：2025-12-12 07:00

![封面图](车载应用开发5：Android副屏显示技术深度解析：从基础实现到底层优化_img_01.jpg)


## 引言

在车载娱乐系统、多屏终端和展示设备等场景中，Android副屏显示技术已成为提升用户体验的核心能力。随着Android 13/14对多屏支持的增强，开发者拥有了更多实现副屏显示的技术选择。本文将系统剖析Android副屏显示的核心原理，从基础API使用到高级优化策略，提供全面的技术实现方案。

## 一、多屏技术基础与核心概念

### 1.1 显示设备管理模型

Android通过`DisplayManager`系统服务管理多屏幕，每个物理/虚拟屏幕对应一个`Display`对象：

```
val displayManager = getSystemService(Context.DISPLAY_SERVICE) as DisplayManager
val displays = displayManager.displays // 获取所有可用屏幕

// 打印屏幕信息
displays.forEach { display ->
    val mode = display.mode
    Log.d("DisplayInfo", """
        ID: ${display.displayId}
        Resolution: ${mode.physicalWidth}x${mode.physicalHeight}
        RefreshRate: ${mode.refreshRate}Hz
        HDR: ${display.hdrCapabilities?.supportedHdrTypes?.joinToString()}
    """)
}
```

### 1.2 屏幕状态实时监听

实现屏幕热插拔检测：

```
class MainActivity : AppCompatActivity() {
    private val displayListener = object : DisplayManager.DisplayListener {
        override fun onDisplayAdded(displayId: Int) {
            setupSecondaryDisplay(displayId) // 新屏幕连接
        }

        override fun onDisplayRemoved(displayId: Int) {
            releasePresentation(displayId) // 屏幕断开
        }

        override fun onDisplayChanged(displayId: Int) {
            reconfigurePresentation(displayId) // 屏幕参数变更
        }
    }

    override fun onStart() {
        (getSystemService(DISPLAY_SERVICE) as DisplayManager).apply {
            registerDisplayListener(displayListener, Handler(Looper.getMainLooper()))
        }
    }
}
```

### 1.3 副屏显示的核心挑战

- **方向适配**：主副屏可能采用不同方向（如主屏横屏、副屏竖屏）
- **性能优化**：副屏渲染需避免主屏卡顿
- **输入事件传递**：远程屏幕的触控/遥控事件处理
- **生命周期管理**：屏幕热插拔时的资源管理

## 二、原生方案：Presentation类深度实现

### 2.1 基础实现流程

```
class SecondaryPresentation(
    context: Context,
    display: Display
) : Presentation(context, display, R.style.SecondaryTheme) {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.presentation_secondary)

        // 副屏独立硬件加速
        window.setFlags(
            WindowManager.LayoutParams.FLAG_HARDWARE_ACCELERATED,
            WindowManager.LayoutParams.FLAG_HARDWARE_ACCELERATED
        )

        // 设置副屏刷新率（Android 11+）
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            window.preferredDisplayModeId = display.mode.modeId
        }
    }
}

// 主屏中启动
fun activateSecondaryScreen() {
    displays.find { it.displayId != Display.DEFAULT_DISPLAY }?.let { 
        SecondaryPresentation(this, it).show() 
    }
}
```

### 2.2 跨屏输入事件路由

```
class SecondaryPresentation(context: Context, display: Display) : Presentation(context, display) {
    private lateinit var inputChannel: InputChannel

    override fun onCreate(savedInstanceState: Bundle?) {
        // 创建独立输入通道
        inputChannel = InputChannel.openInputChannelPair("secondary_display")[0]
        window.setInputChannel(inputChannel)

        // 事件分发线程
        Thread {
            val receiver = object : InputEventReceiver(inputChannel, Looper.getMainLooper()) {
                override fun onInputEvent(event: InputEvent) {
                    when (event) {
                        is MotionEvent -> handleSecondaryTouch(event)
                        is KeyEvent -> handleSecondaryKey(event)
                    }
                    finishInputEvent(event, true)
                }
            }
            Looper.loop()
        }.start()
    }

    private fun handleSecondaryTouch(event: MotionEvent) {
        // 处理副屏触控逻辑
    }
}
```

### 2.3 横竖屏适配高级技巧

```
binding.textureView.apply {
    rotation = 90f  // 旋转90度
    translationX = -720f  // X轴位移补偿
    translationY = 420f   // Y轴位移补偿

    // 平滑过渡动画
    ObjectAnimator.ofFloat(this, "rotation", 0f, 90f).apply {
        duration = 300
        interpolator = AccelerateDecelerateInterpolator()
        start()
    }
}
```

## 三、Compose多屏架构实现

### 3.1 Compose适配方案

```
@Composable
fun SecondaryScreenContainer(display: Display, content: @Composable () -> Unit) {
    AndroidView(
        factory = { ctx ->
            Presentation(ctx, display).apply {
                setContent {
                    CompositionLocalProvider(
                        LocalViewConfiguration provides ViewConfiguration(ctx).apply {
                            // 降低副屏绘制精度要求
                            setMinimumWidth(1)
                            setMinimumHeight(1)
                        },
                        content = content
                    )
                }
                show()
            }
        },
        onRelease = { it.dismiss() }
    )
}

// 多屏状态管理
@Composable
fun MultiScreenApp(displayManager: DisplayManager) {
    val displays = remember { mutableStateListOf<Display>() }

    // 监听屏幕变化
    DisposableEffect(displayManager) {
        val callback = object : DisplayManager.DisplayListener {
            override fun onDisplayAdded(displayId: Int) {
                displayManager.getDisplay(displayId)?.let { displays.add(it) }
            }
            // 其他回调实现...
        }
        displayManager.registerDisplayListener(callback, Handler(Looper.getMainLooper()))
        onDispose { displayManager.unregisterDisplayListener(callback) }
    }

    displays.forEach { display ->
        if (display.isPrimary) {
            PrimaryScreen()
        } else {
            SecondaryScreenContainer(display) {
                // 副屏独立ViewModel
                val localViewModel: SecondaryViewModel = viewModel(
                    factory = object : ViewModelProvider.Factory {
                        override fun <T : ViewModel> create(modelClass: Class<T>): T {
                            return SecondaryViewModel(display) as T
                        }
                    }
                )
                SecondaryScreen(localViewModel)
            }
        }
    }
}
```

## 四、低延迟无线投屏技术实现

### 4.1 系统级投屏方案

```
# 通过ADB强制开启副屏
adb shell settings put global enable_secondary_display 1
adb shell settings put global secondary_display_resolution 1920x1080
# 重启后验证状态
adb shell dumpsys display
```

### 4.2 基于MediaCodec的帧编码传输

```
class ScreenEncoderService : Service() {
    private lateinit var encoder: MediaCodec
    private lateinit var virtualDisplay: VirtualDisplay

    override fun onCreate() {
        encoder = MediaCodec.createEncoderByType("video/avc").apply {
            configure(
                MediaFormat.createVideoFormat("video/avc", 1920, 1080).apply {
                    setInteger(MediaFormat.KEY_BIT_RATE, 5_000_000)
                    setInteger(MediaFormat.KEY_FRAME_RATE, 60)
                    setInteger(MediaFormat.KEY_COLOR_FORMAT, 
                        MediaCodecInfo.CodecCapabilities.COLOR_FormatSurface)
                },
                null, null, MediaCodec.CONFIGURE_FLAG_ENCODE
            )
        }

        virtualDisplay = displayManager.createVirtualDisplay(
            "SecondaryScreen",
            1920, 1080, 240, 
            encoder.createInputSurface(),
            DisplayManager.VIRTUAL_DISPLAY_FLAG_PUBLIC
        )

        encoder.setCallback(object : MediaCodec.Callback() {
            override fun onOutputBufferAvailable(
                codec: MediaCodec, 
                index: Int, 
                info: MediaCodec.BufferInfo
            ) {
                val buffer = codec.getOutputBuffer(index)
                // 通过Socket发送H.264帧
                socketChannel.write(buffer)
                codec.releaseOutputBuffer(index, false)
            }
            // 其他回调实现...
        })
        encoder.start()
    }
}
```

### 4.3 第三方SDK选型对比

| **方案** | 延迟 | 分辨率支持 | 开发成本 | 适用场景 |
| --- | --- | --- | --- | --- |
| **Spacedesk** | <50ms | 4K | 低 | 游戏投屏 |
| **ExtensoDesk** | <30ms | 4K/USB优先 | 中 | 办公扩展 |
| **Miracast** | 100ms+ | 1080P | 高 | 媒体分享 |

## 五、高级优化策略与实践

### 5.1 双屏独立渲染架构

```
// 主屏渲染线程
new Thread(() -> {
    Looper.prepare();
    mMainThread = new RenderThread("MainRender");
    mMainHandler = new Handler();
    Looper.loop();
}).start();

// 副屏渲染线程
new Thread(() -> {
    Looper.prepare();
    mSecondaryThread = new RenderThread("SecondaryRender");
    presentationWindow.getDecorView().post(() -> {
        // 绑定副屏视图到独立线程
        ViewCompat.setRenderThread(
            presentationWindow.getDecorView(), 
            mSecondaryThread
        );
    });
    Looper.loop();
}).start();
```

### 5.2 GL共享上下文优化

```
// OpenGL ES 上下文共享
EGLContext mainContext = eglCreateContext(display, config, EGL_NO_CONTEXT, contextAttribs);
EGLContext secondaryContext = eglCreateContext(display, config, mainContext, contextAttribs);

// 纹理共享
GLuint sharedTexture;
glGenTextures(1, &sharedTexture);

// 主屏写入
eglMakeCurrent(display, mainSurface, mainSurface, mainContext);
glTexImage2D(GL_TEXTURE_2D, 0, GL_RGBA, width, height, 0, GL_RGBA, GL_UNSIGNED_BYTE, data);

// 副屏读取
eglMakeCurrent(display, secondarySurface, secondarySurface, secondaryContext);
glBindTexture(GL_TEXTURE_2D, sharedTexture);
glDrawElements(GL_TRIANGLES, 6, GL_UNSIGNED_SHORT, indices);
```

### 5.3 性能优化黄金法则

1. **帧率解耦**：副屏单独设置帧率

```
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
    window.preferredDisplayModeId = highRefreshRateMode.modeId
}
```

**2. 内存复用**：共享GLContext减少纹理拷贝

**3. 渲染分离**：副屏启用独立RenderThread

**4. 负载均衡**：主屏优先策略，确保主屏60FPS时副屏不低于30FPS

## 六、调试与测试方案

### 6.1 多屏性能分析

```
# 监控主副屏帧率
adb shell dumpsys SurfaceFlinger --latency SurfaceView

# 查看各屏幕合成情况
adb shell dumpsys SurfaceFlinger --display-id 1

# GPU渲染分析
adb shell setprop debug.hwui.profile visual_bars
```

### 6.2 虚拟副屏调试

```
@RunWith(AndroidJUnit4.class)
public class MultiScreenTest {
    @Test
    public void testDualDisplay() {
        // 模拟副屏连接
        injectVirtualDisplay(1080, 1920, 420);

        onView(withId(R.id.secondary_content)).check(matches(isDisplayed()));

        // 触发跨屏交互
        onView(withId(R.id.btn_move_to_secondary)).perform(click());
        onSecondaryScreen().check(matches(withText("Content Moved")));
    }

    private void injectVirtualDisplay(int width, int height, int density) {
        InstrumentationRegistry.getInstrumentation().getUiAutomation()
            .executeShellCommand(
                "wm create-virtual-display -d " + density + " " + 
                width + "x" + height + " Secondary"
            );
    }
}
```

## 七、前沿技术适配

### 7.1 Android 14多屏增强

```
// 使用WindowContext绑定显示环境
val secondaryWindowContext = WindowContext.createWindowContext(
    display, 
    WindowManager.LayoutParams.TYPE_APPLICATION, 
    null
)

// 在副屏上下文启动Activity
secondaryWindowContext.startActivity(
    Intent(context, SecondaryActivity::class.java).addFlags(
        Intent.FLAG_ACTIVITY_NEW_TASK or 
        Intent.FLAG_ACTIVITY_MULTIPLE_TASK
    )
)
```

### 7.2 折叠屏设备适配

```
<!-- 资源文件配置 -->
<resources>
    <!-- 大屏设备启用副屏模式 -->
    <bool name="is_secondary_display_available" translatable="false">true</bool>
</resources>

<!-- 代码中动态判断 -->
val useDualMode = if (isFoldableDevice()) {
    resources.getBoolean(R.bool.is_secondary_display_available)
} else {
    displayManager.displays.size > 1
}
```

## 八、总结与最佳实践

Android副屏显示技术已从单纯的显示扩展向**场景感知**与**交互融合**演进。在实际开发中应注意：

1. **生命周期管理**：严格遵循`onDisplayAdded/Changed/Removed`状态机
2. **性能优先级**：主屏渲染优先于副屏，确保核心体验
3. **架构选择**：

- 有线连接：首选Presentation方案
- 无线投屏：MediaCodec编码传输
- 现代UI：Compose多屏架构

4. **性能指标**：

- 主屏60FPS时副屏≥30FPS
- 触控事件延迟<50ms
- 内存增量<15MB

随着Android 14对多屏协作的进一步增强，开发者应关注`WindowContext`等新API，为下一代多屏交互设备奠定技术基础。