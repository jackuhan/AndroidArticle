原文地址：http://mp.weixin.qq.com/s?__biz=MzU0NTkxOTM2MQ==&mid=2247485056&idx=1&sn=9248b577f873e35a2ad2b5810b77249b&chksm=fb64de6ecc135778c26ada7cedcd8218980e378fb20c2ce1c2a5eefccd2d758c3b6044c94430

# Android源码通关录30：Android Automotive、TV 与桌面模式

公众号：Android镇魔司 | 作者：阿杰m | 发布时间：2026-12-03 13:52

![封面图](Android源码通关录30：Android_Automotive、TV_与桌面模式_img_05.jpg)

同一个 Android App，放到车机上想读车速，放到电视上想切输入源，放到桌面环境里又想拖动窗口。三件事都能从 Java 或系统界面开始，却各自有一套能力入口：车速由 CarService 与 Vehicle HAL 管理，电视由 TV Input Framework 协调输入会话，桌面由 WM Shell 与窗口管理服务安排任务和显示。

**先确认产品提供了什么，再沿这项能力找服务和后端。** 一台设备能运行 Android，并不意味着它一定装有 CarService、电视输入服务或桌面策略。即使上层调用成功，车速来自模拟属性库、视频源尚未出画、窗口事务仍在动画中，也都有可能。本章沿这三件事分别追到可观察的结果，并把硬件相关的边界留在真实位置。

## 30.1 先用一项能力，再确认它的产品条件

### 先在普通模拟器观察自己的窗口

先用公共 SDK 建立一个可观察的应用窗口。用 Android Studio 新建 Java 的 **Empty Views Activity**，将 app 模块的 namespace 与 applicationId 设为 dev.aosp.deviceform，minSdk 设为 30，保留模板已有的插件与 compileSdk。下面这一个 Activity 使用公共 SDK，动态创建页面，不需要 XML 布局、Car API 或系统签名。

将代码保存到 app/src/main/java/dev/aosp/deviceform/MainActivity.java：

```
package dev.aosp.deviceform;

import android.app.Activity;
import android.content.pm.PackageManager;
import android.content.res.Configuration;
import android.hardware.display.DisplayManager;
import android.os.Bundle;
import android.os.Handler;
import android.os.Looper;
import android.os.SystemClock;
import android.util.Log;
import android.view.Display;
import android.widget.Button;
import android.widget.LinearLayout;
import android.widget.TextView;

/** 观察本应用的产品能力、显示和窗口；不请求车辆或硬件控制权限。 */
public final class MainActivity extends Activity {
    private TextView output;
    private DisplayManager displays;
    private boolean listening;
    private final DisplayManager.DisplayListener displayListener =
            new DisplayManager.DisplayListener() {
                @Override public void onDisplayAdded(int id) { show("display added " + id); }
                @Override public void onDisplayRemoved(int id) { show("display removed " + id); }
                @Override public void onDisplayChanged(int id) { show("display changed " + id); }
            };

    @Override public void onCreate(Bundle state) {
        super.onCreate(state);
        displays = getSystemService(DisplayManager.class);
        LinearLayout root = new LinearLayout(this);
        root.setOrientation(LinearLayout.VERTICAL);
        Button refresh = new Button(this);
        refresh.setText("刷新能力与窗口");
        output = new TextView(this);
        root.addView(refresh);
        root.addView(output);
        setContentView(root);
        refresh.setOnClickListener(v -> show("button"));
        root.post(() -> show("first layout"));
    }

    @Override public void onStart() {
        super.onStart();
        if (!listening) {
            displays.registerDisplayListener(displayListener, new Handler(Looper.getMainLooper()));
            listening = true;
        }
    }

    @Override public void onResume() {
        super.onResume();
        show("resume");
    }

    @Override public void onConfigurationChanged(Configuration next) {
        super.onConfigurationChanged(next);
        show("configuration changed");
    }

    @Override public void onMultiWindowModeChanged(boolean active, Configuration next) {
        super.onMultiWindowModeChanged(active, next);
        show("multi-window changed " + active);
    }

    private void show(String event) {
        PackageManager pm = getPackageManager();
        StringBuilder text = new StringBuilder(event)
                .append(" uptimeMs=").append(SystemClock.uptimeMillis())
                .append("\ntaskId=").append(getTaskId())
                .append(" displayId=").append(getDisplay().getDisplayId())
                .append("\nautomotive=").append(pm.hasSystemFeature(PackageManager.FEATURE_AUTOMOTIVE))
                .append(" leanback=").append(pm.hasSystemFeature(PackageManager.FEATURE_LEANBACK))
                .append("\nmultiWindow=").append(isInMultiWindowMode())
                .append(" bounds=").append(getWindowManager().getCurrentWindowMetrics().getBounds());
        Configuration config = getResources().getConfiguration();
        text.append("\nsizeDp=").append(config.screenWidthDp).append('x').append(config.screenHeightDp);
        for (Display display : displays.getDisplays()) {
            text.append("\nvisibleDisplay=").append(display.getDisplayId())
                    .append(' ').append(display.getName()).append(" state=").append(display.getState());
        }
        output.setText(text);
        Log.i("DeviceFormProbe", text.toString());
    }

    @Override public void onStop() {
        if (listening) {
            displays.unregisterDisplayListener(displayListener);
            listening = false;
        }
        super.onStop();
    }
}
```

在模板原有 <application> 中，launcher Activity 使用下面的声明；保留其余应用配置，不要新增第二个 Application：

```
<activity android:name=".MainActivity"
    android:exported="true"
    android:resizeableActivity="true"
    android:configChanges="orientation|screenSize|smallestScreenSize|screenLayout">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```

选择 API 30 以上模拟器后点击 **Run**，页面应列出本应用 task ID、当前 display ID、窗口 bounds、dp 尺寸和本应用可见的显示。页面中的 bounds 用像素表示，sizeDp 使用 dp；观察变化时，分别比较前后同名字段。点击刷新，日志中的 uptimeMs 应变化。再用模拟器工具栏旋转屏幕，记录同一 task 的尺寸和配置事件；若产品提供分屏或桌面菜单，使用系统菜单调整本应用窗口，再刷新对照。没有这些菜单时，完成旋转对照即可，不把它记成已验证桌面迁移。

成功判据是“本应用确实运行，产生本轮记录，窗口变化后读到相应的新配置或 bounds”。multiWindow=true 不能独自证明是桌面模式，显示列表也只包含本应用可见的显示。本例没有读取车速、建立 TV 输入会话或验证车辆/显示硬件。下面的进阶链路分别要求匹配的产品能力。

### 在车机读取一次车速

CarPropertyManager 按属性 ID 和区域 ID 访问车辆属性。车速 PERF_VEHICLE_SPEED 是全局区域的 Float 值，单位为米每秒，方向会影响正负号；该属性只读。0 表示全局区域，不是“第零个车轮”。所选源码要求 android.car.permission.CAR_SPEED，这是危险权限，还要通过设备的权限授予流程。

下面是**已连接 CarService 且已有权限时的调用片段**。它需要 AAOS 的 Car API 依赖，不能直接粘到普通手机 SDK 工程里运行。同步取值应放到工作线程；应用界面更新再回主线程。

```
// car 已由 Car.createCar 的 ready 回调交付，当前线程是应用工作线程。
CarPropertyManager properties =
        (CarPropertyManager) car.getCarManager(Car.PROPERTY_SERVICE);
CarPropertyValue<Float> value = properties.getProperty(
        Float.class, VehiclePropertyIds.PERF_VEHICLE_SPEED, 0);
float metersPerSecond = value.getValue();
```

Car.createCar(context, handler, timeout, lifecycleListener) 的生命周期回调告诉应用连接是否就绪；ready=false 时停止使用原 manager，重新就绪后再按需要取得。应用不再需要连接时调用 car.disconnect()。权限未授予、属性未提供、车辆状态暂不可用或远端失联，分别需要处理，不能用一个默认 0 把它们都伪装成“车辆静止”。 Car 连接与回调 · 车速类型与权限

同步读取适合解释一次请求；仪表持续显示车速则需要订阅。订阅还涉及采样率、变化模式、区域和回调调度，30.5 节会接着解释这条返回链。应用只读车速，不要为了跟做擅自写入任何车辆控制属性。

### 在电视选择一个真实输入源

TvInputManager.getTvInputList() 返回当前登记的输入源，TvInputInfo.getId() 才是传给 TvView.tune() 的 inputId。频道 URI 和输入源必须匹配：调谐器频道通常来自 TvContract 数据；HDMI 等直通输入使用 passthrough URI。不能自己拼一个“频道 1”，期待所有设备都能播放。

```
// 已从 TvInputManager 选出实际存在的直通输入 inputInfo。
String inputId = inputInfo.getId();
Uri channel = TvContract.buildChannelUriForPassthroughInput(inputId);
tvView.setCallback(new TvView.TvInputCallback() {
    @Override
    public void onVideoAvailable(String id) {
        Log.i("DeviceFormProbe", "video available: " + id);
    }

    @Override
    public void onVideoUnavailable(String id, int reason) {
        Log.w("DeviceFormProbe", "video unavailable: " + reason);
    }
});
tvView.tune(inputId, channel);
```

这里的 tvView 是布局中已经附加的 TvView。输入源由系统和输入服务登记；若它不是直通源，就不能使用本片段的 URI。tune() 返回只代表请求已经交出，应用要继续看会话、视频状态和实际画面。不再播放时调用 tvView.reset()，让会话及 Surface 得到释放。 TvView 发起调谐

### 桌面窗口要看系统策略

普通应用可以用 ActivityOptions 表达启动边界等请求，但这不保证设备进入自由窗口模式。产品配置、显示类型、应用是否可调整大小以及 WM Shell 的桌面策略共同决定结果。通过系统的窗口菜单或桌面入口移动现有任务，是本章跟踪的场景；DesktopTasksController 属于系统 Shell 实现，并不是应用可以直接获取的 SDK manager。

三种入口放在一起，“设备形态”改变的首先是**可用能力及策略**。输入、显示、音频、Binder 等公共机制依然会被复用，但不能据此把三条业务链画成同一条。

## 30.2 整体架构看清扩展服务与公共底座

![Android Automotive、TV 与桌面模式整体架构，按标准 Android 职责层次标明进程与可选后端](Android源码通关录30：Android_Automotive、TV_与桌面模式_img_01.png)

从上往下读每一列，再看底部的公共边界。Car API 随应用运行，CarService 在独立服务进程维护车辆属性客户端与订阅，AIDL Vehicle HAL 则在 Native 服务进程承接 IVehicle 请求。图里选用 AOSP FakeVehicleHardware 作为可定位的参考后端：它从进程内属性库取值，**没有经过真实车载总线或车辆驱动**。量产 VHAL 可以接 SocketCAN、串口、共享内存、虚拟机通信或其他厂商接口，需要产品证据才能继续画下去。

TV 一列有两类服务：system_server 内的 TvInputManagerService 管用户、输入和会话；实现 TvInputService 的包负责具体输入源。Java onTune() 并不规定底下必经某个 HAL。HDMI 输入、调谐器与网络流分别可能使用 TV Input HAL、Tuner/MediaCodec 或网络媒体组件，再进入各自的驱动与显示路径。

桌面一列的 WM Shell 负责用户动作与窗口转换策略，system_server 中的 ATMS/WMS 维护任务、窗口和显示状态。应用窗口继续通过 Surface、SurfaceFlinger 与 Composer HAL 显示。没有一个通用的“Desktop HAL”，也没有“切到桌面后所有业务都进入桌面驱动”的实现。

本章 Java 摘录固定在 Framework 提交 94b4c163…，CarService 摘录固定在 9f04df65…，AIDL VHAL 摘录固定在 0162af69…。这些版本用来定位源码关系；具体设备是否选中这些实现，要再核对它的构建、服务和 VINTF 声明。

## 30.3 全章时序区分取值、出画和窗口完成

![全章时序图，在同一组参与者上分别展开车速请求、电视会话和桌面窗口事务的返回与收尾](Android源码通关录30：Android_Automotive、TV_与桌面模式_img_02.png)

图中的三段是三个独立场景，并非先读车速才能播放电视或进入桌面。共同的观察方法是找出“谁接收了请求”和“谁报告结果”。车速同步 API 内部可以等待异步 VHAL 结果；电视先建立会话，再投递调谐；窗口先提交状态变化，再通过转换和显示链完成视觉变化。

调用返回、业务就绪和屏幕呈现分别有自己的证据。后面的源码按图中的请求或会话展开，把每次交接和等待分别说清。

## 30.4 车速请求怎样从 Java 到达 VHAL

### 属性 ID 和区域先经过服务端检查

CarPropertyManager 持有的 mService 是 CarService 交给客户端的 ICarProperty 接口。应用的 manager 是进程内包装，不保存一份可绕过服务端权限的车辆数据库。同步 getProperty() 中的关键交接如下，摘录保留实际远端调用，省去兼容性异常转换及日志：

```
// CarPropertyManager.getProperty(int propertyId, int areaId)，删节。
CarPropertyValue<E> carPropertyValue = (CarPropertyValue<E>) (runSyncOperation(() -> {
    return mService.getProperty(propertyId, areaId);
}));
```

**Binder 事务把调用交到 CarService 的 Binder 线程；应用调用线程会等待结果。** 服务端不能因为客户端已经检查过参数就直接读取。CarPropertyService 依据当前配置检查属性是否存在、区域是否支持、是否可读以及调用方权限：

```
// CarPropertyService.validateGetParameters()，原文。
private void validateGetParameters(int propertyId, int areaId) {
    CarPropertyConfig<?> carPropertyConfig = assertConfigNotNullAndGetConfig(propertyId);
    assertAreaIdIsSupported(carPropertyConfig, areaId);
    assertPropertyIsReadable(carPropertyConfig, areaId);
    assertReadPermissionGranted(propertyId);
}
```

检查通过后，CarPropertyService.getProperty() 经同步操作并发限制进入 mPropertyHalService.getProperty(propertyId, areaId)。限制并发，是为了避免大量同步请求占满服务能力；它不会把属性本身变成缓存结果。 客户端同步入口 · 服务端读取 · 参数与权限

### 属性包装转换后，VehicleHal 选择已连接的实现

PropertyHalService 将 manager 使用的属性 ID 映射为 HAL 属性 ID，取得对应配置，再向 VehicleHal.get() 请求。静态系统属性存在专门的缓存分支；车速是连续变化属性，不能把那条缓存捷径推广到它。

```
// PropertyHalService.getProperty()，删节。
int halPropId = managerToHalPropId(mgrPropId);
// 取得 halPropConfig；静态系统属性可先检查缓存。
halPropValue = mVehicleHal.get(halPropId, areaId);
// result 与 halPropConfig 已由当前方法声明。
result = halPropValue.toCarPropertyValue(mgrPropId, halPropConfig,
        /* isSimulationPropId= */ false, /* readVendorStatus= */ false);
```

这段的输入仍是同一对属性与区域。VehicleHal 构造 HAL 请求值，交给已经选择的 VehicleStub；后者封装 AIDL 或 HIDL 差异。本章继续展开 AidlVehicleStub。HAL 配置、属性 ID 映射和状态转换都在 CarService 里发生，没有把 Java 对象地址交给另一个进程直接解引用。 PropertyHalService 取值及转换 · VehicleHal 读取

### 同步 Java 接口怎样等待异步 VHAL

AIDL IVehicle.getValues() 允许批量请求，结果通过 callback 返回。AidlVehicleStub 要把它适配成上层的同步读取，因此先创建请求 ID，并把一个 AndroidFuture 登记到待完成请求池，再发给 VHAL。

```
// AidlVehicleStub.getOrSetSync()，摘录。
long vhalRequestId = mRequestId.getAndIncrement();
AndroidFuture<VhalResultType> resultFuture = pendingSyncRequestPool.addRequest(
        vhalRequestId);

requestsHandler.allocateVhalRequestSize(1);
requestsHandler.addVhalRequest(vhalRequestId, requestedPropValue);
requestsHandler.sendRequestsToVhal(mAidlVehicle, mGetSetValuesCallback);
```

发送 get 请求的处理器构造 GetValueRequests，必要时使用 LargeParcelable，并调用 iVehicle.getValues(callbackForVhal, largeParcelableRequest)。callback 是服务进程导出的 Binder 对象；请求 ID 是结果回到 CarService 后找到等待者的钥匙。LargeParcelable 使用的共享内存文件描述符按代码在 finally 中关闭，不能据此推断结果就是与请求共用同一个 Parcel。

```
// 同一个 getOrSetSync() 的等待段，摘录。
VhalResultType result = resultFuture.get(mSyncOpTimeoutInMs,
        TimeUnit.MILLISECONDS);
gotResult = true;
return resultHandler.apply(result);
```

**等待发生在 CarService 执行该读取的线程，VHAL callback 可以在另一条 Binder 线程完成 Future。** 因而“上层同步”与“底层异步”并不矛盾。这里必须按 try 的实际范围判断清理：上面的 sendRequestsToVhal() 在等待段的 try 之前；只有进入等待段以后，超时、中断或 Future 异常才会到达下面的 finally。同步发送阶段抛出的远端异常不受这段 finally 保护，不能把本版实现解释成所有异常都必然撤销登记。

```
// getOrSetSync() 的等待与清理边界，删去 catch 的异常转换。
boolean gotResult = false;
try {
    VhalResultType result = resultFuture.get(mSyncOpTimeoutInMs, TimeUnit.MILLISECONDS);
    gotResult = true;
    return resultHandler.apply(result);
} finally {
    // 此前还有 Trace 收尾；这里只展示 pending 项的处理。
    if (!gotResult) {
        resultFuture = pendingSyncRequestPool.finishRequestIfFound(vhalRequestId);
        resultFuture.cancel(/* mayInterruptIfRunning= */ false);
    }
}
```

这段清理针对尚未取得结果的等待者。gotResult=true 之后的结果状态检查又有自己的异常终点，不能等同于 Future 等待失败。超时表示本次等待没有及时完成，不自动证明车辆没有变化。 建立请求与等待 · 发送 getValues 与关闭描述符

## 30.5 后端取值、事件返回与订阅清理

### 参考 VHAL 的终点是模拟属性库

DefaultVehicleHal.getValues() 校验请求与配置、登记待返回请求，然后调用 mVehicleHardware->getValues(...)。本章参考实现注入的是 FakeVehicleHardware，它把请求加入处理队列，返回 StatusCode::OK；之后由处理线程取值并形成带原 request ID 的 GetValueResult。

```
// FakeVehicleHardware::getValues()，删节。
for (auto& request : requests) {
    mPendingGetValueRequests.addRequest(request, callback);
}
return StatusCode::OK;
```

这里的 OK 表示请求被后端接受，不是每个属性已经成功读到。后续 handleGetValueRequest() 调用 getValue(request.prop)，根据结果填充 getValueResult.status 与 getValueResult.prop，再沿 callback 回到 CarService。上层 resultHandler 检查属性结果状态，转换回 HalPropValue、CarPropertyValue，最后唤醒原应用线程。

FakeVehicleHardware 的普通属性由 VehiclePropertyStore 维护，并有 OBD、HVAC 等专门分支。这个终点足以学习请求和订阅，但**不能据模拟器里出现车速数值，就声称 CAN 驱动或真实车速传感器已经验证**。量产后端至少要补上 VHAL 到车辆网关的协议、进程/设备边界以及实际回包证据。 DefaultVehicleHal.getValues · Fake 后端排队与取值

![车辆属性原理图，区分一次读取的请求 ID 匹配和持续订阅的属性区域路由及各自清理责任](Android源码通关录30：Android_Automotive、TV_与桌面模式_img_03.png)

左边沿 request ID 找到一次等待者，右边沿属性、区域和客户端路由事件。同一个车速属性可以同时被多个应用订阅，不能把 request ID 当成某一车辆属性的永久身份。属性值里的时间戳、区域与状态也要保留，值相同并不等于两次事件来自同一次采样。

### 订阅先到 Binder，再到应用回调

AidlVehicleStub 为订阅创建独立的 IVehicleCallback.Stub 包装，向 IVehicle.subscribe() 登记选项。收到 onPropertyEvent() 后，它解出属性集合，交给 VehicleHal；后者按属性的处理服务分发，PropertyHalService 转成 CarPropertyEvent，CarPropertyService 再按已登记客户端回传。

应用端持有的 CarPropertyEventListenerToService 是一个 Binder Stub。它在收到事务时取得 manager 的弱引用，再调用 handleEvents()。所选版本包含一个会影响线程的开关：

```
// CarPropertyManager.handleEvents()，摘录，前面还有 mHandler 空值检查。
if (mFeatureFlags.handlePropertyEventsInBinderThread()) {
    handleCarPropertyEvents(carPropertyEvents);
} else {
    mHandler.sendEvents(carPropertyEvents);
}
```

因此不能笼统承诺“所有 CarProperty 回调一定在主线程”。旧式注册按 manager 事件 Handler 分发；新式订阅还涉及 callback 对应的 Executor，最终要结合注册 API、开关和 handleCarPropertyEvents() 的分派核对。自己的 UI 更新始终显式投递到主线程。 订阅 Stub 与事件 · Java 回调 Stub · 事件调度分支

退出页面时注销自己登记的 callback，再在整体不需要 Car 连接时 disconnect。注销一个客户端不意味着停止整个 VHAL；当其他客户端仍订阅相同属性时，服务还要维持相应需求。进程死亡也需要服务端移除该客户端的订阅；这是 Binder 生命周期责任，不能只依赖 Activity 一定收到 onDestroy()。 服务端注销客户端 · VHAL 客户端死亡清理

## 30.6 TV 怎样从会话走到视频状态

### TvView 先等会话，随后发送 tune

首次调用 TvView.tune() 时，View 请求 TvInputManager.createSession() 并暂存输入 ID、URI 和参数。TvInputManagerService 校验用户和输入服务、绑定对应 TvInputService。服务创建自己的 Session，系统为它登记会话 token，再通过客户端回调交回应用。TvView.MySessionCallback.onSessionCreated() 收到 Session 后，才设置 Surface 并执行之前保存的调谐请求。再次调用同一输入的 tune 可以复用会话，切换输入则涉及旧会话释放。 TvView 会话就绪 · 服务创建输入会话

已经取得 Session 时，应用调用仍然先到 system_server：

```
// TvInputManager.Session.tune()，摘录，前面已检查 token 并清空旧轨道元数据。
try {
    mService.tune(mToken, channelUri, params, mUserId);
} catch (RemoteException e) {
    throw e.rethrowFromSystemServer();
}
```

TvInputManagerService.BinderService.tune() 根据 token 和调用者取得目标会话，再调用输入服务导出的 ITvInputSession.tune()。token 标识会话归属，channelUri 标识这次要调的内容，两者不能互换。 客户端 tune · 系统转发到输入会话

### 输入服务的主线程接住请求，再选择真实媒体后端

输入服务进程内的 ITvInputSessionWrapper 接收 Binder 调用。它使用 HandlerCaller 把消息交给关联的执行线程；当前实现的 Session wrapper 关联服务主 Looper。关键投递如下：

```
// ITvInputSessionWrapper.tune()，原文。
public void tune(Uri channelUri, Bundle params) {
    mCaller.removeMessages(DO_TUNE);
    mCaller.executeOrSendMessage(mCaller.obtainMessageOO(DO_TUNE, channelUri, params));
}
```

Handler 消费 DO_TUNE 后调用 Session 的内部 tune()，再到输入服务实现的 onTune(channelUri, params)。移除尚未执行的旧 tune 消息让新频道替换旧请求，但已经交给后端的解码、设备占用等仍由输入实现处理，不能靠删 Handler 消息自动撤销硬件。

onTune() 是服务扩展点：网络输入可以打开媒体流，调谐器可以配置 Tuner，直通输入可以选择 HDMI 等硬件流。这些路径都有产品条件。比如 TvInputHardwareManager 和 JNI/TV Input HAL 能管理硬件输入的流配置与 Surface，但不构成每个 TV 输入都必经的一条链。视频最终进入应用持有的 Surface，再由显示链呈现；网络、解码、音频和显示的进一步实现应分别沿前面章节对应后端回查。 Wrapper 投递 · Session 调谐扩展点

### 硬件直通分支怎样绑定 sideband stream

把范围进一步固定到硬件直通输入。**选择硬件、取得硬件控制对象和设置 Surface，都是具备权限的输入实现要做的事，onTune() 不会自动替它打开 HDMI。**TvInputManager.acquireTvInputHardware() 是需要 TV_INPUT_HARDWARE 的 SystemApi，设备 ID 来自该产品的实际硬件登记，不能拿逻辑 input ID 当整数 device ID。

系统输入实现提供 TvInputInfo、会话 ID、优先级和硬件 callback；包装器把请求发给 manager service，接住 ITvInputHardware 后才建立客户端 Hardware 对象。其内部方法的关键交接如下，省略 callback 的 Binder 包装细节：

```
// acquireTvInputHardwareInternal()，末尾原文；hardware 为服务返回的 ITvInputHardware。
if (hardware == null) {
    return null;
}
return new Hardware(hardware);
```

HardwareCallback.onStreamConfigChanged(configs) 交回当前可用的 TvStreamConfig[]。输入实现从其中选择适合的流配置，并把会话获得的 Surface 交给这个 Hardware；配置可能随硬件更新而变化，不能长期复用失效的 config。Hardware.setSurface() 再跨一次 Binder：

```
// TvInputManager.Hardware.setSurface()，实际远端调用。
return mInterface.setSurface(surface, config);
```

服务端接收者是 TvInputHardwareManager.TvInputHardwareImpl。它先检查对象是否已经 release；非空 Surface 却没有 config 时返回 false，切换配置前可能移除旧流。只有前面的操作成功，才把同一设备、Surface 和 config 交给 HAL 包装：

```
// TvInputHardwareImpl.setSurface() 的成功分支。
if (result == TvInputHal.SUCCESS) {
    result = mHal.addOrUpdateStream(mInfo.getDeviceId(), surface, config);
    if (result == TvInputHal.SUCCESS) {
        mActiveConfig = config;
    }
}
```

传 surface=null 时，服务会移除当前活动流；更完整的硬件归还还要配对 releaseTvInputHardware()，并处理硬件 callback 报告的释放。上述对象和流的持有者是输入实现，不是普通 TvView 应用。 获取硬件与配置回调 · Hardware 包装与 setSurface · 服务端选择与移除流

此时才进入现有 Native 链：TvInputHal.addOrUpdateStream() 经 com_android_server_tv_TvInputHal.cpp 进入 JTvInputHal.addOrUpdateStream()。它检查设备、stream ID 和 Surface，向已连接的 ITvInput HAL 打开流：

```
// JTvInputHal::addOrUpdateStream()，两处关键原文；中间省略状态与句柄检查。
status = mTvInput->openStream(deviceId, streamId, &sidebandStream);
// 将返回的句柄转换并保存在 connection.mSourceHandle 后：
connection.mSurface->setSidebandStream(connection.mSourceHandle);
```

这里的 Surface 关联的是 **sideband stream 句柄**，不能把这条分支画成应用逐帧复制 HDMI 图像。显示端需要产品的 Composer/sideband 支持，真正的视频采集或传输由 HAL 与厂商实现决定。当前 JTvInputHal::ITvInputWrapper 可以转向 AIDL，也保留 HIDL 适配；具体选中哪一种要看设备服务。

AOSP 的 AIDL 默认 TvInput::openStream() 校验 stream 配置和 isOpen，创建参考句柄并返回，再由 closeStream() 删除句柄、更新开关。这个默认实现不证明真实 HDMI 采集器已经出画。若设备采用厂商 HAL，需要从它的 openStream 继续查设备节点、驱动和显示契约。停止硬件流时，框架关闭流并解除 Surface 的 sideband 关联。 Java 硬件流入口 · Native 打开与绑定流 · 默认 AIDL HAL 的流状态

### notifyVideoAvailable 怎样返回原 TvView

当后端有可用视频时，输入服务调用 Session.notifyVideoAvailable()，经主线程执行段调用 mSessionCallback.onVideoAvailable()。TvInputManagerService 收到这条 callback，再用会话中的客户端和序号回传 ITvInputClient.onVideoAvailable(seq)；应用端 manager 把事件投递到创建会话时指定的 Handler，TvView 最后调用业务的 TvInputCallback.onVideoAvailable(inputId)。 输入服务报告视频 · 系统向原客户端转发 · TvView 通知业务

**视频可用通知是输入服务对视频状态的报告，不是 Android 显示面板的 present fence。** 回调到了却仍黑屏，要继续核对 Surface、窗口可见性、缓冲区以及硬件路径；不能把服务发出的通知替代画面呈现证据。会话释放后，token 失效，输入服务的 onRelease() 应释放媒体和设备资源，框架也会归还 Surface。服务死亡、输入断开和显式 reset 都要能收尾。 Session 释放

## 30.7 桌面模式怎样改任务，再由公共图形链显示

桌面菜单的业务入口来自产品 UI，实际策略在 WM Shell 中落实。当前 Framework 源码的核心文件是 DesktopTasksController.kt，并非章节规划里 packages/modules/desktop 就包含全部桌面窗口逻辑。后者在本工作树里还有 Serviceability 等内容，目录名不能代替调用证据。

以把后台任务移入桌面的分支为例，Shell 查找任务、目标桌面与 display layout，计算初始边界，再用 WindowContainerTransaction 安排启动参数：

```
// DesktopTasksController.moveBackgroundTaskToDesktop()，摘录。
wct.startTask(
    taskId,
    ActivityOptions.makeBasic()
        .apply {
            launchWindowingMode = WINDOWING_MODE_FREEFORM
            launchBounds = initialBounds
            launchDisplayId = targetDisplayId
        }
        .toBundle(),
)
```

如果任务不存在或目标 display layout 不可用，这个分支可以直接返回失败，不会凭空创建一份任务。运行中任务则走 moveRunningTaskToDesk() 等分支，向同一类事务加入重设层级、边界和桌面激活等变化。随后 Shell 调用 transition 入口，把事务交到窗口管理侧：

```
// moveBackgroundTaskToDesktop() 中 remoteTransition 分支，摘录。
transition = transitions.startTransition(transitionType, wct, remoteTransitionHandler)
remoteTransitionHandler.setTransition(transition)
```

没有 remote transition 时由对应的桌面 transition handler 接手，不能把上面这两行当成所有配置下唯一入口。继续沿本版未启用 transitMixpatcherBase() 的常规分支，Transitions.startTransition() 创建 ActiveTransition，其 token 来自 WindowOrganizer：

```
// Transitions.startTransition()，常规分支。
final ActiveTransition active =
        new ActiveTransition(mOrganizer.startNewTransition(type, wct));
active.mHandler = handler;
mKnownTransitions.put(active.mToken, active);
mPendingTransitions.add(active);
```

WindowOrganizer.startNewTransition() 通过 controller Binder 发送同一份 WCT。WindowOrganizerController.startNewTransition() 转到私有的 startTransition(type,null,wct)，先执行 enforceTaskPermission("startTransition()")，再在窗口全局锁内建立或安排 transition。它返回 token，不是完成通知。排到可收集阶段后才执行事务，关键点是：

```
// WindowOrganizerController.startTransition() 内排队回调，删节。
nextTransition.start();
nextTransition.mLogger.mStartWCT = wct;
applyTransaction(wct, -1 /* syncId */, chain, caller, deferred);
wctApplied.meet();
```

这里的 applyTransaction 是 transition 组织内调用的私有实现，不能直接跳到公开 applyTransaction(wct)，把两种入口的前置状态混为一谈。WMS/ATMS 修改任务、边界和显示容器，应用随后处理配置与窗口变化；图层准备及应用重绘又可能与 Shell 动画并行。 Shell 建立 transition · WindowOrganizer Binder 桥梁 · Controller 的准确入口

准备就绪后，系统把 TransitionInfo 和 start/finish SurfaceControl transaction 交给注册的 Shell player，handler 播放动画。handler 的 finish callback 回到 Transitions.onFinish()；在无 Mixpatch 动画的本分支，它合并并提交结束事务，释放本轮动画 Surface 引用，再通知窗口管理侧结束：

```
// Transitions.onFinish()，mMixpatchAnimations.isEmpty() 分支。
if (fullFinish != null) {
    fullFinish.apply();
}
releaseSurfaces(active.mInfo);
mOrganizer.finishTransition(active.mToken, wct);
```

WindowOrganizer.finishTransition() 再经 Binder 进入 controller；服务端在权限和锁保护下先应用非空的收尾 WCT，再调用 mTransitionController.finishTransition(chain)。它结束的是容器转换与参与者状态，不能单凭这个返回就认定显示器 present fence 已信号。启用 Mixpatcher 的配置有另外的 planner/finish 组织，本节不把常规分支强行推广过去。 Shell 的 finish 与 Surface 引用释放 · Controller 收尾

后台任务进入桌面 · 运行任务分支

接下来仍是熟悉的图形和输入链。应用重绘窗口，SurfaceFlinger 合成窗口图层，Composer HAL 对接产品的显示后端。鼠标或触摸从输入设备经 InputReader、InputDispatcher，按当前窗口位置与输入区域送达目标应用。坐标改变不表示输入绕开了 system_server，窗口进入桌面也不意味着 GPU、显示或输入驱动被重新创建了一套。

公共显示链在这里有具体连接点：应用的 ViewRootImpl.performTraversals() 因尺寸/配置变化重新布局并绘制，普通 buffer 路径由应用进程的 Surface/BLAST 向目标 Layer 提交 setBuffer 事务，再由 SurfaceFlinger 消费。章节七使用同一 Framework 固定提交和 Native 提交 ae266dcb… 已展开这组对象及释放回调；桌面复用它们，不另造一组桌面 buffer 队列。

作为可查到驱动接口的**阅读对照后端**，继续选章节七已有来源记录的 ranchu/Goldfish：Composer3 的 ComposerClient.executeDisplayCommand() 把 present 命令交给所选 FrameComposer；在 HostFrameComposer 的非 minigbm、pipe 分支，renderControl 经 QemuPipeStream 的 qemu_pipe_write 进入 write() 系统调用，Guest goldfish_pipe 处理页面与虚拟设备请求，再交给 Host 图形后端。Guest DRM/minigbm 走其他分支；当前手机或桌面设备是否采用 Goldfish，需要单独核对。

```
// Guest qemu_pipe_write() 的用户空间交接，固定 gfxstream 版本原文。
const ssize_t r = write(pipe, buffer, size);
return (r >= 0) ? r : -checkErr(errno, EIO);
```

ViewRootImpl 的布局入口、BLAST 取得 buffer 并形成事务、Goldfish Composer 的 present、pipe 的 write 边界 和 Guest 驱动提交 给出对应源码入口。完整后端条件、Host 处理及 fence 回程见第七章 7.7～7.10，来源是历史设备识别与固定源码，不是本章新采的桌面呈现 Trace。要对桌面真机下结论，仍须替换为本产品匹配的 Composer/Driver 并另取证。

系统能列出外接显示，也不一定允许把任意应用拖过去。显示已连接、任务可迁移、桌面策略允许以及目标窗口已呈现，至少是四个不同的检查点。排障应按顺序找实际缺失的能力，而不是先改一个全局开发者选项碰运气。

## 30.8 按产品能力和结果信号排查

![设备形态排查流程，先确认产品能力，再分别走车辆属性、电视会话和桌面任务的权限、后端及结果判定](Android源码通关录30：Android_Automotive、TV_与桌面模式_img_04.png)

从入口开始选择当前场景。车辆请求重点看配置、权限、属性状态与 request ID；电视看输入 ID、会话、Surface 及视频状态；桌面看策略、任务、显示和转换。图中的“结果不足”不会自动连到“重试成功”：必须先找出缺失的前提，再决定是否重试本次操作。

### 在自己的试验设备只读盘点

以下命令在有 Android SDK platform-tools 的宿主终端运行。先把 SERIAL 换成 adb devices -l 中的一台专用试验设备。它们只读取状态，不切输入源、不写车辆属性，也不修改桌面配置。

```
adb devices -l
SERIAL=your-test-device
adb -s "$SERIAL" shell pm list features
adb -s "$SERIAL" shell service list
adb -s "$SERIAL" shell dumpsys car_service
adb -s "$SERIAL" shell dumpsys tv_input
adb -s "$SERIAL" shell dumpsys activity activities
adb -s "$SERIAL" shell dumpsys window displays
adb -s "$SERIAL" shell dumpsys SurfaceFlinger
```

android.hardware.type.automotive、android.software.leanback、实际服务名与输出内容能帮助判断产品提供了什么。feature 声明并不替代后端可用性；服务不存在时，先看产品能力，不把报错当成文章指令错误。dumpsys car_service 是常见 CarService 入口，仍以当前 service list 和权限结果为准。shell 可能无权获取某些细节，此时记录权限错误，不能据空输出声称没有实现。

在**已有匹配源码**的 AOSP 宿主，还可以用只读搜索确认当前工程选择的配置与 HAL。这里不执行构建：

```
cd /path/to/aosp
rg -n 'android.hardware.automotive.vehicle' device hardware/interfaces/automotive
rg -n 'FakeVehicleHardware|DefaultVehicleHal' \
    hardware/interfaces/automotive/vehicle/aidl/impl/current
rg -n 'CarPropertyManager|PERF_VEHICLE_SPEED' packages/services/Car
rg -n 'DesktopTasksController|WINDOWING_MODE_FREEFORM' \
    frameworks/base/libs/WindowManager/Shell
```

这组结果证明源码和配置入口存在。要说明“运行设备已经选中它”，还要把设备构建指纹、服务实例、VINTF 声明和运行日志对应起来。源码目录包含某个产品，不代表当前镜像已打包它。

### 跟踪一次操作，留下哪几项证据

| 场景 | 操作前记录 | 结果判断 | 不足时继续查 |
| --- | --- | --- | --- |
| 读取车速 | 产品、权限、property ID、area ID、VHAL 实例 | CarPropertyValue 的值、状态和时间戳，失败则具体异常 | CarService 参数检查、VHAL request ID/结果与真实后端 |
| 订阅车速 | callback、采样选项、区域、注册 API | 收到对应属性区域事件，退出后自己的订阅被注销 | 事件状态、调度线程、其他订阅者与服务死亡 |
| 切 TV 输入 | input ID、匹配 URI、原会话与 Surface | 会话创建、视频状态、实际画面分别记录 | 输入服务 onTune、后端、Surface 与显示 |
| 任务进桌面 | task ID、display ID、产品策略和窗口状态 | 任务边界/窗口模式变化及屏幕结果 | Shell 的失败分支、WMS 事务、转换及输入区域 |

本章本轮完成的是固定源码的阅读与图文静态核对。没有运行上述设备命令，没有连接真实车辆、电视调谐器或外接显示。命令后的判断是复做方法，不能当成已经取得的实验结果。

## 30.9 从设备标签回到实际接口

读车速时，沿属性与 request ID 找到 VHAL 结果；切电视时，沿输入 ID 与会话 token 找到视频状态；移动窗口时，沿 task ID 与 display ID 找到事务和显示结果。把这些身份记录下来，“Android 支持某种设备”就能变成可验证的一次请求。

本篇已展开 Automotive、TV 和桌面三类；Wear、折叠形态及其他产品扩展仍要按 manifest 中的实际模块另选场景登记，不表示本篇已覆盖全部设备产品。

遇到新的设备形态也沿用这套方法：先找到实际产品启用的上层能力，再确定服务、可选 HAL 和真实后端。上层控制链与公共显示、输入、音频机制分别核对，哪里没有产品证据，就把追踪停在哪里。

## 参考资料

• Android Automotive 架构

• Vehicle HAL 概览

• Vehicle HAL 属性配置

• TV Input Framework

• TvInputService API

• 桌面窗口与应用适配

• CarPropertyManager 固定源码

• DesktopTasksController 固定源码
