原文地址：http://mp.weixin.qq.com/s?__biz=MzU0NTkxOTM2MQ==&mid=2247484983&idx=1&sn=e023becfe667f2e01ffa8c3697cc4693&chksm=fb64ded9cc1357cfc0a8f256da8166e859f67ab5a848616ab72b403f8ce0649d0a4fd58347b2

# Android源码通关录21：LocationManager 与 GNSS——坐标从哪来？

公众号：Android镇魔司 | 作者：阿杰m | 发布时间：2026-11-19 11:39

![封面图](Android源码通关录21：LocationManager_与_GNSS——坐标从哪来？_img_06.jpg)

在模拟器里改一个坐标，应用收到的 Location 可能写着 provider=gps、isMock=false。模拟器显然没用天线搜星，为什么框架还是把它当作 GPS 位置？

gps 是 Android 注册的 provider（定位来源）名称。GNSS 是全球卫星导航系统的统称，GPS 是其中一种。模拟器可以把主机给定的坐标送进这个 provider 的 GNSS HAL，再沿和硬件实现相同的上层接口返回。框架的测试 provider 则直接在系统服务里生成带 isMock=true 的位置。想分清两者，就同时看**这次向谁订阅、位置带的来源与 mock 标志、位置的采样时间，以及用什么方式给设备输入坐标**。

![夜里城市上空有一颗卫星，栏杆上的手机屏幕显示一个蓝色位置点](Android源码通关录21：LocationManager_与_GNSS——坐标从哪来？_img_01.jpg)

这是定位场景示意。本文的模拟器实验由主机给设备送坐标。

## 1. 先让应用收到坐标

在一个前台 Activity 里，用 LocationManager 显式订阅 GPS_PROVIDER，让回调在主线程执行。下面是完整示例里的关键调用。先获得位置权限，确认设备开启定位并提供 gps，随后再注册。

```
LocationRequest request = new LocationRequest.Builder(1_000)
        .setMinUpdateIntervalMillis(1_000)
        .setMinUpdateDistanceMeters(0)
        .build();

manager.requestLocationUpdates(
        LocationManager.GPS_PROVIDER, request, getMainExecutor(), listener);
```

**注册调用返回，表示订阅已提交，坐标要等 onLocationChanged()。**1_000 是请求的毫秒间隔，既影响 provider 的共享工作，也受客户端投递条件约束。它不会让接收机在 1 秒内必然给出首个位置。应用选择精确位置时才注册额外的 GnssStatus.Callback。仅获大致位置时，普通位置订阅在满足其他条件时仍可工作，应用可能得到经过降精度的坐标。

跟做需要 Android 12（API 31）或更高版本的模拟器。在 Android Studio 新建 Java 的 **Empty Views Activity**，包名填 com.example.chapter21location，把第 7.4 节的完整 Java 文件放到 app/src/main/java/com/example/chapter21location/MainActivity.java，同时把两条权限写入 Manifest。点击 Run，在模拟器里授予前台精确位置，点击「监听 gps」，再给虚拟设备发送一个位置。第 7.1 节有完整命令和判据。 LocationManager API · 位置权限

## 2. 从总图找出控制和数据的分界

### 2.1 整体架构

![整体架构，从应用的 LocationManager，经系统服务、GNSS JNI、Ranchu HAL 和 Guest 内核到模拟器主机](Android源码通关录21：LocationManager_与_GNSS——坐标从哪来？_img_02.png)

左侧是本章跟踪的 Ranchu 主路。应用进程用 Binder 提交一份请求，system_server 合并同一 provider 的活动订阅。内置的 GnssLocationProvider 再通过 JNI 和 AIDL 访问供应商 GNSS HAL。Ranchu HAL 用 Guest 的 AF_VSOCK 接收主机 NMEA 文本。NMEA 是定位设备常用的文本输出格式，这里的数据由模拟器提供。

右侧说明 Android 还可以把不同来源挂在各自的 LocationProviderManager 下。平台的 network 和 fused 可能绑定产品配置的服务。测试 provider 则由系统服务直接挂载。三条路径在上层共用位置回调的契约，各自的数据来源和权限条件不同。

### 2.2 一次订阅从开始到停止

![完整时序，依次展示注册、共享请求、HAL 配置、主机注入、坐标回调、解除订阅及最后请求停机](Android源码通关录21：LocationManager_与_GNSS——坐标从哪来？_img_03.png)

沿图跟踪两组数据。去程是 provider=gps、监听器 Binder 和 1 秒的请求参数。回程是解析出来的经纬度和单调时钟时间戳。状态与坐标分别回调。状态订阅自身不会为普通应用创建位置请求。读到 onFirstFix() 只能说明这条 GNSS 状态回调已到，应用仍应等实际的 Location 并核对来源。

## 3. 应用订阅怎样变成一份 HAL 配置

### 3.1 LocationManager 为监听器创建 Binder 回调对象

LocationManager 在应用进程保存监听器与 LocationListenerTransport 的对应关系。Transport 继承 ILocationListener.Stub，也持有真正的 Java 监听器和 Executor。第一次注册会创建 Transport，复用同一个监听器时会复用它并更新 Executor。服务拿到的是这个 Binder 回调对象。下面是从四参重载摘出的关键部分，省略校验和异常处理。

```
LocationListenerTransport transport = reference != null ? reference.get() : null;
if (transport == null) {
    transport = new LocationListenerTransport(listener, executor);
} else {
    Preconditions.checkState(transport.isRegistered());
    transport.setExecutor(executor);
}
mService.registerLocationListener(provider, locationRequest, transport,
        mContext.getPackageName(), mContext.getAttributionTag(),
        AppOpsManager.toReceiverId(listener));
```

服务端的 LocationManagerService.registerLocationListener() 从 Binder 调用方构造 CallerIdentity，检查权限、校验请求，再按字符串 provider 找管理器。**一次普通订阅在这个位置还没直达 HAL。** 每个 provider 的管理器维护自己的注册。注册是否变成活动请求，还取决于权限状态、应用前后台策略、用户和 provider 当前状态。 应用注册 · 服务注册 · 活动条件

### 3.2 LocationProviderManager 合并活动请求

同一台设备的两位客户端可以同时请求 gps。一位要每秒一次，另一位要每五秒一次。若二者都处于活动状态，provider 级别会按有效请求合并，选较短的间隔。回程再按每项注册的最小上报间隔、位移与权限分别决定交付，慢请求无需接收快请求的所有回调。被动请求不参与开启或提高 provider 的工作频率。

```
// LocationProviderManager.mergeRegistrations 的核心循环，省略 bypass 与 lowPower。
for (Registration registration : registrations) {
    LocationRequest request = registration.getRequest();
    if (request.getIntervalMillis() == LocationRequest.PASSIVE_INTERVAL) {
        continue;
    }
    intervalMs = min(request.getIntervalMillis(), intervalMs);
    quality = min(request.getQuality(), quality);
    maxUpdateDelayMs = min(request.getMaxUpdateDelayMillis(), maxUpdateDelayMs);
}
```

ProviderRequest 还携带聚合后的批量延迟、低功耗设置和用于电量归因的 WorkSource。没有贡献者时产生 EMPTY_REQUEST。服务在注册事务内更新活动集合并计算合并请求。管理器可以立即下发，也可能根据最近可用位置等条件推迟更新。请求经 Controller 和 MockableLocationProvider 交给当前实现，GnssLocationProvider 用自己的 Executor 落地 onSetRequest()。因此应用收到注册响应时，HAL 配置可能尚未执行。在启用内置 GNSS 硬件 provider 且没有测试实现覆盖的配置里，这个实现是 GnssLocationProvider。产品也有可按配置选用代理 GNSS provider 的分支。 合并与 WorkSource · 分发请求 · 转交当前 provider · Controller 异步交接 · 平台选择 GNSS provider

### 3.3 Provider 经 JNI 启动 GNSS HAL

GnssLocationProvider.onSetRequest() 保存请求，刷新启用状态并应用要求。持续更新的普通路径进入 startNavigating()，先调用 setPositionMode() 交付模式、周期和低功耗配置，再调用 GnssNative.start()。不支持 HAL 调度时，Java provider 会采用不同的节奏控制；有批处理能力且合并后的延迟足够时，也可能走批处理分支。

```
// GnssLocationProvider.startNavigating，保留设置模式与启动失败的分支。
int interval = mGnssNative.getCapabilities().hasScheduling() ? mFixInterval : 1000;
if (!setPositionMode(mPositionMode, GNSS_POSITION_RECURRENCE_PERIODIC,
        interval, mProviderRequest.isLowPower())) {
    setStarted(false);
    return;
}
if (!mGnssNative.start()) {
    setStarted(false);
    return;
}
```

JNI 的 GnssHal 按设备声明寻找 AIDL GNSS 服务，有旧版 HIDL 兼容分支。匹配 Ranchu 配置时，VINTF 声明的是 android.hardware.gnss.IGnss/default，AIDL 版本为 2；本章的 JNI start() 因而对 AIDL HAL 发起 Binder 调用。用于回程的 IGnssCallback 则在初始化阶段由 JNI 创建并通过 setCallback() 交给 HAL，应用每次新订阅无需另建 HAL 回调。 应用请求到 GNSS · 启动定位 · JNI 选择与调用 · HAL 回调注册 · Ranchu VINTF

## 4. Ranchu 如何从主机拿到坐标

### 4.1 HAL 把定位会话接到 Guest 内核

Goldfish 产品在启用 GNSS 的配置中安装 android.hardware.gnss-service.ranchu。这个实现的 Gnss::start() 检查回调，首次启动时创建 GnssHwConn。连接对象打开 NMEA 流，再创建供自身退出的本地 socketpair。后台线程分别监听主机数据 fd 和退出命令 fd。

```
// GnssHwConn 构造时打开定位通道。
mDevFd.reset(qemu_pipe_open_ns("qemud", "gps", O_RDWR));
if (!mDevFd.ok()) {
    // 省略错误日志。
    return;
}
```

当前源码版本的 qemu_pipe_open_ns() 让非图形通道连接 AF_VSOCK 的主机地址 VMADDR_CID_HOST:5000，写入带 NUL 结尾的握手 pipe:qemud:gps。Ranchu GNSS 随后直接 read() 字节流。尽管通道命名含 qemud，这里并未通过 qemud_channel_recv() 读带长度头的消息，不能照搬上一章 Sensors 的应用层协议。

在选用 virtio-vsock 的 Guest 里，Linux vsock 层建立连接，virtio_transport_rx_work() 从接收 virtqueue 取包，再由 virtio_transport_recv_pkt() 定位对应 socket。已连接的普通数据进入 socket 接收队列并产生可读通知。HAL 线程从 epoll_wait() 返回，才读到主机送来的 NMEA 流。Goldfish x86_64 构建配置列出了相应 virtio-vsock 模块，实际运行的镜像仍应核对内核和服务实例。 产品模块 · HAL start · 设备连接与线程 · Guest vsock · virtio 接收线程 · 读缓冲与通知 · Guest 内核配置

主机端也有可查的实现。公开 Emulator 源码的 do_geo_fix() 解析坐标并调用 gpsSendLoc。在所链的传统 NMEA 分支里，主机先写 GGA，再写 RMC。主机版本和所用的 Emulator 二进制需要另行匹配。 主机 Console · 主机生成 NMEA

### 4.2 RMC 生成位置，GGA 补充海拔与卫星状态

![Ranchu 原理图，主机文本进入按行解析，GGA 写海拔缓存，RMC 生成坐标并经 HAL 回调上报](Android源码通关录21：LocationManager_与_GNSS——坐标从哪来？_img_04.png)

GnssHwListener 把字节攒成一行后识别 GPRMC 或 GPGGA。RMC 与 GGA 在这个实现里各有用途。

• **RMC** 带纬度、经度、速度和航向。解析条件满足且状态为 A 时输出 GnssLocation。代码把度分格式换算成十进制度，把节换算成米每秒。

• **GGA** 提供质量字段、卫星数和海拔等。Ranchu 保存解析到的米制海拔，下一条可用 RMC 可以带上该值。它还按卫星数合成状态条目，当前实现没有用已解析的 fixQuality 决定是否报这个结果。

• **时间戳与精度**用的是此实现自己的数据。墙上时间和 elapsedRealtime 在 Guest 收到完整行时生成，水平精度是代码设置的常量。它们不能当作卫星实测质量指标。

```
// GnssHwListener::parseGPRMC 节选，省略格式解析、状态位与其他字段。
if (validity != 'A') {
    return false;
}
const double lat = convertDMMF(latdmm, latf, latfConsumed - latdmmConsumed) * sign(ns, 'N');
const double lon = convertDMMF(londmm, lonf, lonfConsumed - londmmConsumed) * sign(ew, 'E');
GnssLocation loc;
loc.elapsedRealtime = ert;
loc.latitudeDegrees = lat;
loc.longitudeDegrees = lon;
// 省略精度、速度、状态位与可选海拔的赋值。
mSink.onGnssLocationCb(loc);
```

HAL 自己仍检查会话状态、预热时间和最小上报间隔，随后调用 IGnssCallback.gnssLocationCb()。服务进程的 JNI 收到 AIDL 回调，把 HAL 结构转成 Java 对象。JNI 的转换函数用等价于 new Location("gps") 的构造确定来源名，再写入墙上时间、单调时钟，以及有效位标明的经纬度和精度等字段。AIDL 回调复用了名字带 Hidl 的 C++ 模板辅助函数，这个调用仍从 AIDL 到达。 按行解析 · RMC · GGA · HAL 位置闸门 · JNI 回调和转换 · Location 字段转换

实体设备的实现可能直接输出已解算的坐标，也可能通过厂商守护进程接收串口、USB 或共享内存里的数据。要把文章里的虚拟驱动段换成量产设备的路径，先从该机的 VINTF、HAL 实例和进程定位传输，再根据 ioctl、设备节点或服务边界查匹配的驱动与固件。Ranchu 的 vsock、NMEA 解析和合成卫星计数都只适用于选定的模拟器后端。

## 5. 系统怎样决定把这笔位置给谁

### 5.1 GNSS 回调进入 Handler，再进入 provider

JNI 将新建的 Location 交给 GnssNative.reportLocation()。它在清理 Binder 调用身份的范围内分发位置，并可独立发出首定位状态事件。对普通单点路径，GnssLocationProvider.onReportLocation() 再将处理投递到自己的 Handler。随后 handleReportLocation() 增加 extras，构造并校验 LocationResult，有效结果经 provider 的监听关系回到 LocationProviderManager.onReportLocation()。

```
@Override
public void onReportLocation(boolean hasLatLong, Location location) {
    postWithWakeLockHeld(() -> handleReportLocation(hasLatLong, location));
}
```

GnssNative 也有高速输出限制等额外分支，状态事件可先于业务位置校验和应用投递发生。这里跟的普通坐标回调以 LocationResult 通过校验为起点。 GnssNative 分发 · Handler 投递 · 验证位置 · Provider 回到 Manager

### 5.2 服务过滤，再通过 Binder 和 Executor 交给应用

![交付流程，按位置校验、监听活动、精度、间隔与 AppOps 进入回调或停止交付](Android源码通关录21：LocationManager_与_GNSS——坐标从哪来？_img_05.png)

管理器更新最后位置缓存，向活动注册尝试交付，也把处理后的位置交给 passive provider。对每个注册，按有效权限选原定位数据或粗化后的数据，再按间隔、位移与 AppOps 决定是否派发。**同一笔 HAL 样本可能到达应用甲，却被应用乙的条件过滤。** 因为缓存与订阅是两道逻辑，getLastKnownLocation() 有值也无法证明已经收到这一轮新回调。 位置分发与缓存 · 按注册过滤与回调 · 粗化

应用返回链路采用 oneway ILocationListener。服务端的 Transport 调用其 onLocationChanged(List<Location>, onCompleteCallback)，应用端 Transport 再交给注册时提供的 Executor。本例用主线程 Executor，日志里的 thread=main 标出了应用回调的执行线程。这和 HAL 工作线程、GNSS provider 的 Handler 及应用进程的 Binder 接收线程各有不同职责。

```
// LocationManager.LocationListenerTransport，保留数据和回执交接。
executeSafely(mExecutor, () -> mListener, new ListenerOperation<LocationListener>() {
    @Override
    public void operate(LocationListener listener) {
        listener.onLocationChanged(locations);
    }

    @Override
    public void onComplete(boolean success) {
        if (onCompleteCallback != null) {
            try {
                onCompleteCallback.sendResult(null);
            } catch (RemoteException e) {
                throw e.rethrowFromSystemServer();
            }
        }
    }
});
```

应用完成交付后调用 onCompleteCallback.sendResult(null)。对于需要持唤醒锁的非被动交付，服务提供完成回调以释放该投递的唤醒锁。这个确认对应一次位置分发的收尾，与下一次定位是否完成无关。 ILocationListener · 服务端 Transport · 应用端 Transport

### 5.3 退出自己的订阅，共享定位按剩余需求收尾

removeUpdates(listener) 先在应用端失效 Transport，再请求服务清理相应注册。服务给 Binder 监听器设置了死亡监听，客户端进程退出也可清理。剩余的活动请求重新合并；如果没有需求或 provider 不可用，GnssLocationProvider 才考虑停普通定位和批处理。Ranchu 的停止调用销毁连接对象，向本地命令 fd 送出退出通知，等待工作线程结束，由所有权对象关闭 fd。 应用注销 · 服务注销 · 监听器死亡 · Ranchu 关闭 · 连接析构

## 6. 把 GNSS、测试、网络与融合定位放在一起看

| 来源 | 请求交给谁 | 如何辨认 |
| --- | --- | --- |
| gps，本章 Ranchu 配置 | 内置 GNSS provider，然后是 GNSS HAL | 注入命令走主机仿真通道。应用预期看到 source=gps，该路径没有设置框架 mock 位。 |
| chapter21_mock | 系统服务内的 MockLocationProvider | 测试坐标由框架注入，位置标记为 mock。 |
| network | 配置选中的网络定位 provider 服务 | 取决于是否有实现可绑定。Android 平台代理本身不提供 Wi-Fi 或蜂窝定位算法。 |
| fused | 产品配置选中的融合 provider 服务 | AOSP 有用 GPS 与 network 的参考实现。实际产品可能使用覆盖实现。 |
| passive | PassiveLocationProviderManager | 接收其他来源已经产生的位置。它不会为自己打开 GNSS，结果可保留原位置的 provider 名。 |

### 6.1 测试 provider 在框架层直接报告位置

addTestProvider() 通过 mock location AppOps 后，将 MockLocationProvider 挂在指定名字的管理器下。如果用 gps 作为名字，它会暂时覆盖同名来源。本章选独立名字 chapter21_mock，让两路更容易对照。测试 provider 的 setProviderLocation() 复制输入、设置 mock 位，再通过同一 provider 框架报告，整段没有经过 GNSS HAL。

```
// MockLocationProvider.setProviderLocation，节选。
Location location = new Location(l);
location.setIsFromMockProvider(true);
mLocation = location;
reportLocation(LocationResult.wrap(location).validate());
```

因此，isMock() 回答的是 Android 这次有没有设置 mock 标志。**false 无法验证信号来自真卫星。** Ranchu 主机注入的虚拟硬件路径正好可以演示这个区别。 测试 provider 权限和注册 · mock 位置标志

### 6.2 设备也可以把位置交给服务代理

LocationManagerService 分别为 network、fused 选择服务。绑定成功后，ProxyLocationProvider 向外部 provider 转交请求并接收结果。AOSP 的 FusedLocation 参考代码订阅可用的 GPS 与网络来源，比较两个位置的新鲜度和精度，再报告选中的结果。设备上的闭源定位或 Google Play 服务的融合 API 不能从这段参考代码推定内部算法。

GNSS 的 A-GNSS 辅助定位也可能用网络数据，例如 PSDS（预测辅助数据）下载完成后注入 GNSS 引擎。这条数据帮助 GNSS 获取位置，最终上报仍是 GNSS provider 的结果。它与订阅 NETWORK_PROVIDER 的入口和回程不同。 平台初始化 · Provider 代理 · AOSP FusedLocation · PSDS 下载与注入

## 7. 亲手给两条路径各送一个坐标

### 7.1 模拟器主机给 gps 送坐标

用 Android Studio 运行第 7.4 节的应用。模拟器中打开定位，点「请求位置权限」，这组对照选精确位置，保持页面前台，然后点「监听 gps」。在开发机终端先确认 adb 序列号，以下将 emulator-5554 换成实际值。第一个终端持续看日志，Ctrl+C 停止。

```
adb devices -l
SERIAL=emulator-5554
adb -s "$SERIAL" logcat -s Ch21Location:I
```

看到 registered 后，在另一个终端向同一模拟器发送模拟器控制台位置。**geo fix 参数是经度在前、纬度在后。** 本文参考的 Ranchu 设有 3.5 秒预热。可在注册后先等约 4 秒再注入；若恰遇节流，稍等后再发一次，或使用 Extended controls → Location 持续播放一小段路线。

```
SERIAL=emulator-5554
adb -s "$SERIAL" emu geo fix 121.47370 31.23040
adb -s "$SERIAL" shell dumpsys location
```

判据是本轮回调中出现 request=gps source=gps mock=false，经纬度接近新输入、afterStart=true，并且从采样到应用打印的 age 合理。示例里的 afterStart 只说明样本时间不早于应用发起本轮请求前记下的起点。重跑时给另一组坐标，并核对同一个 registered #N 和 fix #N，再结合注入顺序认出这一笔。原样收到的旧回调、仅有 gnss=started 或仅有命令 OK，都不算成功。匹配 Ranchu 源码还需核对运行镜像的 ro.build.fingerprint、service list 里的 HAL 实例及实际镜像构建来源。 Ranchu 预热时限 · 模拟器控制台

### 7.2 框架测试 provider 直接给应用送坐标

只在专用的测试模拟器操作。以下流程由开发机终端运行，要求设备接受 cmd location providers 且 Shell 身份拥有 mock location AppOps。先查看现状，确认设备上没有 chapter21_mock。若已有同名来源，换一台干净的测试模拟器，避免覆盖已有测试 provider 并在收尾时误删它。测试 provider 命令会检查 AppOps，若被拒绝，服务可能直接返回，命令退出 0 也不能证明 provider 存在。

```
SERIAL=emulator-5554
adb -s "$SERIAL" shell cmd location help
adb -s "$SERIAL" shell cmd appops get com.android.shell android:mock_location
adb -s "$SERIAL" shell dumpsys location
```

如果测试模拟器的 Shell 没有该能力，记录原模式后，仅在这台设备用 adb -s "$SERIAL" shell cmd appops set com.android.shell android:mock_location allow 临时授权。运行下面前两条后，在应用点「监听 chapter21_mock」。确认 registered 出现再运行注入命令。这里的 --location 使用**纬度,经度**，与 geo fix 相反。

```
SERIAL=emulator-5554
adb -s "$SERIAL" shell cmd location providers add-test-provider chapter21_mock
adb -s "$SERIAL" shell cmd location providers set-test-provider-enabled chapter21_mock true
# 等应用开始监听 chapter21_mock 后，再执行最后一条。
adb -s "$SERIAL" shell cmd location providers set-test-provider-location chapter21_mock \
  --location 31.23120,121.47430 --accuracy 10
```

与上一轮相比，预期 request=chapter21_mock source=chapter21_mock mock=true，坐标匹配本次输入。结束时在应用点「停止」，再删除本轮创建的 provider。如果本轮修改过 Shell 的 mock location AppOps，取消下面恢复命令的注释，把 ORIGINAL_MODE 替换为先前记录的值。之前没有单独设置则用 default。检查 dumpsys location 中的测试 provider 已消失，且 Shell 权限恢复。

```
SERIAL=emulator-5554
adb -s "$SERIAL" shell cmd location providers remove-test-provider chapter21_mock
# 仅当本轮改过 AppOps 时执行接下来两行。
# ORIGINAL_MODE=default
# adb -s "$SERIAL" shell cmd appops set com.android.shell android:mock_location "$ORIGINAL_MODE"
adb -s "$SERIAL" shell dumpsys location
adb -s "$SERIAL" shell cmd appops get com.android.shell android:mock_location
```

Shell 位置命令 · 测试定位 AppOps 检查

### 7.3 位置没到，先看停在哪一段

| 现象 | 先查 | 可以判断什么 |
| --- | --- | --- |
| 位置权限不足或 provider 不存在 | 应用提示、定位开关、镜像是否提供该来源 | 检查订阅是否有可能建立 |
| 注册完成，只有 GNSS 状态 | provider 活动请求、输入坐标与 HAL 是否仍在预热/节流 | 还缺业务位置回调的证据 |
| 首个坐标没变或很旧 | afterStart、age、本轮坐标与应用日志 | 区分历史数据、上一轮结果和本轮新样本 |
| 有坐标，精度较低 | App 只获大致位置，还是 provider 自己给的精度低 | 区分框架粗化和来源精度 |
| 测试位置命令退出 0，应用提示来源不存在 | mock AppOps 和 dumpsys location 的 provider 列表 | 确认是否真正注册测试来源 |

以上是按选定源码得到的预期。普通应用示例已做 SDK 静态编译检查，本轮未运行模拟器，也未采集实机首定位或卫星数据。

### 7.4 完整示例

将以下权限放到 app/src/main/AndroidManifest.xml 的 <manifest> 内、<application> 外。保留模板里声明的 Activity，编译和运行使用 Android Studio。

```
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

```
package com.example.chapter21location;

import android.Manifest;
import android.app.Activity;
import android.content.pm.PackageManager;
import android.location.GnssStatus;
import android.location.Location;
import android.location.LocationListener;
import android.location.LocationManager;
import android.location.LocationRequest;
import android.os.Bundle;
import android.os.SystemClock;
import android.util.Log;
import android.widget.Button;
import android.widget.LinearLayout;
import android.widget.TextView;

import java.util.Locale;

public final class MainActivity extends Activity {
    private static final String TAG = "Ch21Location";
    private static final String MOCK_PROVIDER = "chapter21_mock";

    private LocationManager manager;
    private TextView status;
    private LocationListener listener;
    private boolean statusRegistered;
    private int runId;

    private final GnssStatus.Callback gnssStatus = new GnssStatus.Callback() {
        @Override public void onStarted() {
            Log.i(TAG, "gnss=started");
        }

        @Override public void onStopped() {
            Log.i(TAG, "gnss=stopped");
        }

        @Override public void onFirstFix(int ttffMillis) {
            Log.i(TAG, "gnss=firstFix ttffMs=" + ttffMillis);
        }

        @Override public void onSatelliteStatusChanged(GnssStatus value) {
            Log.i(TAG, "gnss=sv count=" + value.getSatelliteCount());
        }
    };

    @Override protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        manager = getSystemService(LocationManager.class);
        LinearLayout panel = new LinearLayout(this);
        panel.setOrientation(LinearLayout.VERTICAL);
        int padding = Math.round(16 * getResources().getDisplayMetrics().density);
        panel.setPadding(padding, padding, padding, padding);
        status = new TextView(this);
        status.setText("先授予位置权限，再选择来源");
        addButton(panel, "请求位置权限", () -> requestPermissions(new String[] {
                Manifest.permission.ACCESS_FINE_LOCATION,
                Manifest.permission.ACCESS_COARSE_LOCATION
        }, 21));
        addButton(panel, "监听 gps", () -> start(LocationManager.GPS_PROVIDER));
        addButton(panel, "监听 chapter21_mock", () -> start(MOCK_PROVIDER));
        addButton(panel, "停止", this::stop);
        panel.addView(status);
        setContentView(panel);
    }

    private void addButton(LinearLayout panel, String title, Runnable action) {
        Button button = new Button(this);
        button.setText(title);
        button.setOnClickListener(v -> action.run());
        panel.addView(button);
    }

    private void start(String provider) {
        stop();
        boolean precise = hasPermission(Manifest.permission.ACCESS_FINE_LOCATION);
        if (!precise && !hasPermission(Manifest.permission.ACCESS_COARSE_LOCATION)) {
            report("缺少位置权限");
            return;
        }
        if (!manager.hasProvider(provider)) {
            report("provider 不存在: " + provider);
            return;
        }
        if (!manager.isProviderEnabled(provider)) {
            report("provider 未启用: " + provider);
            return;
        }

        int currentRun = ++runId;
        long startedNs = SystemClock.elapsedRealtimeNanos();
        listener = location -> showLocation(currentRun, startedNs, provider, location);
        LocationRequest request = new LocationRequest.Builder(1_000)
                .setMinUpdateIntervalMillis(1_000)
                .setMinUpdateDistanceMeters(0)
                .build();

        try {
            manager.requestLocationUpdates(provider, request, getMainExecutor(), listener);
            report("registered #" + currentRun + " provider=" + provider + " precise=" + precise);
            if (precise && LocationManager.GPS_PROVIDER.equals(provider)) {
                statusRegistered = manager.registerGnssStatusCallback(getMainExecutor(), gnssStatus);
            }
        } catch (IllegalArgumentException | SecurityException error) {
            stop();
            report("request failed: " + error.getClass().getSimpleName());
        }
    }

    private boolean hasPermission(String permission) {
        return checkSelfPermission(permission) == PackageManager.PERMISSION_GRANTED;
    }

    private void showLocation(int currentRun, long startedNs, String requested, Location value) {
        if (listener == null || currentRun != runId) {
            return;
        }
        long elapsedNs = value.getElapsedRealtimeNanos();
        long ageMs = (SystemClock.elapsedRealtimeNanos() - elapsedNs) / 1_000_000;
        report(String.format(Locale.ROOT,
                "fix #%d request=%s source=%s mock=%s lat=%.5f lon=%.5f "
                        + "accuracy=%.1fm age=%dms afterStart=%s thread=%s",
                currentRun, requested, value.getProvider(), value.isMock(),
                value.getLatitude(), value.getLongitude(), value.getAccuracy(), ageMs,
                elapsedNs >= startedNs, Thread.currentThread().getName()));
    }

    private void report(String line) {
        status.setText(line);
        Log.i(TAG, line);
    }

    private void stop() {
        LocationListener registered = listener;
        listener = null;
        if (registered != null) {
            manager.removeUpdates(registered);
            report("removed #" + runId);
        }
        if (statusRegistered) {
            manager.unregisterGnssStatusCallback(gnssStatus);
            statusRegistered = false;
        }
    }

    @Override protected void onStop() {
        stop();
        super.onStop();
    }
}
```

## 8. 回到那一个蓝点

回到开篇插画里的蓝点。两次对照都能给应用送来坐标，区别在数据在哪一层进入 Android。要追这笔坐标，先找到订阅的 provider，再对照输入位置、isMock() 和样本时间。Ranchu 把主机输入经 GNSS HAL 送回，框架测试 provider 则在系统服务内直接报告位置。两者都能到 onLocationChanged()，经过的层和可证明的结论完全不同。

## 参考资料

• Android LocationManager API

• Android 位置权限与精确度

• Android Emulator 控制台

• GNSS AIDL 接口

• Ranchu NMEA 解析

• Linux virtio-vsock Guest 接收

• 完整 Java 示例
