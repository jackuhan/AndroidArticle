# AAOS 系统迭代与 Android 版本对应关系（面试宝典）

> 事实基线：全部版本结论于 2026-11-02 联网核对 AOSP 官方文档（`source.android.com/docs/automotive`）与 `developer.android.com` API 参考；凡官方未明示的一律标注"待核实"，不编版本号。
> 姊妹篇：`32-车载车控信号中间件面试宝典.md`（通用设计）、`33-车控信号中间件面试实战与见招拆招.md`（答辩话术）。

## 一、先记结论

1. AAOS 与手机 Android 共用同一套代码库与 manifest（不是分叉），只是在原生 Android 之上叠加了汽车专属模块（CarService、Car API、car-lib、VHAL、EVS、CarAudio、CarPower 等）。升级 AAOS = 升级 Android 大版本 + 汽车模块同步演进。
2. 版本对应走"年份 + 季度"命名：Android 15 → AAOS 24Q3/24Q4，Android 16 → AAOS 25Q2/25Q4（API 36），Android 17 → AAOS 26Q2（API 37）。Android 13 及以后 VHAL 才有独立接口版本号：V1/V2/V3/V4 分别对应 Android 13/14/15/16。
3. 影像链路正在换轨：EVS（Extended View System）在 AAOS 26Q2（API 37）正式弃用，官方要求迁移到 Camera2 + 特权早期访问（AID_AUTOMOTIVE_EVS）。Android 16 源码里 EVS 仍在，属于"已宣告弃用、尚未删除"。
4. HAL 接口语言：Android 12 及以前是 HIDL（IVehicle.hal），Android 13 起迁移到 Stable AIDL（IVehicle.aidl），HIDL 进入"只维护、不新增"状态。
5. 大流量数据（摄像头帧、雷达点云）一律走硬件 buffer / 共享内存，避免 Binder 拷贝；VHAL 侧对应机制是 LargeParcelable。

## 二、AAOS 与 Android 的关系

### 2.1 分层结构

```text
+---------------------------------------------------------------+
| 应用层   SystemUI / HVAC / 媒体 / 导航 / OEM App / 后视影像 App  |
+---------------------------------------------------------------+
| Car API（car-lib）                                              |
| CarPropertyManager  CarAudioManager  CarPowerManager            |
| CarUxRestrictionsManager  CarOccupantZoneManager  CarEvsManager |
+---------------------------------------------------------------+
| CarService（进程 com.android.car，可独立更新）                    |
| CarPropertyService / CarAudioService / CarPowerManagementService|
| CarInputService / CarUserService / CarEvsService / ...          |
+---------------------------------------------------------------+
| Android Framework（system_server）                              |
| AMS / WMS / PMS / AudioFlinger / SurfaceFlinger / cameraserver  |
+---------------------------------------------------------------+
| HAL 层                                                          |
| VHAL(IVehicle AIDL)  AudioControl  EVS/Camera  Sensors  GNSS ...|
+---------------------------------------------------------------+
| Linux Kernel（GKI）+ vendor 驱动 → MCU / CAN / LIN / 车载以太网   |
+---------------------------------------------------------------+
```

启动链路上的关键扩展点：SystemServer 检查 `FEATURE_AUTOMOTIVE` → 启动 `CarServiceHelperService` → 通过 `bindServiceAsUser` 拉起 `com.android.car` → CarService 建立 AIDL VHAL 连接（IVehicle）→ 注册 `car_service` 到 ServiceManager。

### 2.2 关键源码位置

| 模块 | 路径 |
| --- | --- |
| Car API / CarService | `packages/services/Car/`（`car-lib/`、`service/`、`cpp/`） |
| VHAL 接口定义 | `hardware/interfaces/automotive/vehicle/aidl/`（AIDL）、`.../2.0/`（HIDL types.hal） |
| VHAL 参考实现 | `hardware/interfaces/automotive/vehicle/aidl/impl/`（DefaultVehicleHal + FakeVehicleHardware + GRPCVehicleHardware） |
| EVS 框架与 HAL | `packages/services/Car/cpp/evs/`、`hardware/interfaces/automotive/evs/` |
| 车辆属性常量（Java） | `car-lib/src/android/car/VehiclePropertyIds.java` |
| CarEvsService | `packages/services/Car/service/.../CarEvsService.java` |

## 三、版本对照总表

### 3.1 主表

| Android | API | AAOS 发布名 | 官方推荐版本 | VHAL 版本 | 该版本的标志性变化 |
| --- | --- | --- | --- | --- | --- |
| 11 | 30 | AAOS 11 | AAOS 11 | HIDL 2.0 | User HAL 属性引入（钥匙/ECU 关联 Android 用户） |
| 12 / 12L | 31 / 32 | AAOS 12L | AAOS 12L | HIDL 2.0 | 多屏与乘员区基础能力 |
| 13 | 33 | AAOS 13 | AAOS 13 QPR3 | AIDL V1 | **VHAL 从 HIDL 迁到 AIDL**；新增 `EVS_SERVICE_REQUEST` 属性 |
| 14 | 34 | AAOS 14 | AAOS 14 QPR1 | AIDL V2 | **EVS HIDL 1.0/1.1 弃用**；CarPropertyManager 异步 get/set；EVS 帧元数据 `CarEvsBufferDescriptor`；ADAS 属性（AEB/FCW/BSW/LDW/LKA/LCA）；并发多用户、动态音频区、电源策略组件、suspend-to-disk |
| 15 | 35 | AAOS 24Q3（推荐 24Q4） | AAOS 2024Q4 | AIDL V3 | **Camera2 早期访问**（`AID_AUTOMOTIVE_EVS` UID）、user 0 访问（CAMERA_HEADLESS_SYSTEM_USER）、摄像头隐私许可名单；EVS 多相机多客户端；超声波/驾驶员监控属性；VHAL 访问粒度细化到 propertyId+areaId；订阅采样率可配 |
| 16 | 36 | AAOS 25Q2（25Q4 为黄金版，标注 API 16.1） | AAOS 25Q4 | AIDL V4 | 车辆属性**动态配置** min/max/supported values；8 个属性开放给三方；`VehiclePropertyIds` 由 `@SystemApi` 转 public API；Scalable UI（SUI）引入；Minimal Telephony；手机 build 上的 AAOS 自 Android 16(B) 起弃用 |
| 17 | 37 | AAOS 26Q2 | 未列 | 未见官方文档明示 | **EVS 正式弃用**，迁移 Camera2；SDV / Display Safety（HAR、DriverUI、安全设计编译器）；System UI 模块化；MUMD 多屏多用户参考；音频焦点强制执行、音频增益回调 |

说明：

- AAOS 24Q4 相对 24Q3 是"收口"版本，增量较小（并发多用户 CMU MVP、媒体设计更新、位置时区检测 LTZP、蓝牙 PTT 配对）。
- AAOS 25Q4 是 Android 16 系列的黄金版本（8 项新功能 + 修复 180 个问题），AAOS 26Q2 同样是 8 项新功能 + 180 个问题。
- Android 13 起 VHAL 最低兼容版本一直是 V1，官方建议"针对目标 Android 版本实现其最新 VHAL 版本"。

### 3.2 时间线

```text
Android 11 ─ 12/12L ─ 13 ────── 14 ────── 15 ────── 16 ────── 17
   │           │       │          │          │          │         │
 HIDL       HIDL    AIDL V1    AIDL V2    AIDL V3    AIDL V4   (EVS 弃用)
                   EVS_SERVICE  EVS HIDL   Camera2    动态属性   SDV/HAR
                   _REQUEST     弃用       早期访问   三方属性    SUI 模块化
 AAOS 11    AAOS 12L  AAOS 13   AAOS 14   24Q3/24Q4  25Q2/25Q4  AAOS 26Q2
```

## 四、影像链路：EVS 与 Camera2

### 4.1 EVS 启动链路

```text
[MCU / 车身 CAN]
      │  档位信号 / EVS 请求
      ▼
[VHAL]  GEAR_SELECTION（官方口径）
        EVS_SERVICE_REQUEST（Android 13 起，int32Values[0]=EvsServiceType,
                             int32Values[1]=EvsServiceState，ON_CHANGE / READ）
      │  AIDL onPropertyEvent
      ▼
[CarEvsService]（Java，packages/services/Car）
      │  读 overlay：config_evsRearviewCameraId / config_evsCameraActivity
      ▼
[EVS App / OEM 后视 Activity]
      │  AIDL：IEvsEnumerator / IEvsCamera / IEvsDisplay
      ▼
[evsmanagerd]（EVS Manager，native 守护进程，启动早期即运行）
      │  IEvsEnumerator（AIDL；Android 14 前为 HIDL 1.0/1.1）
      ▼
[EVS HAL] hardware/interfaces/automotive/evs/aidl/impl/default
（EvsEnumerator / EvsCamera / EvsGlDisplay，V4L2 / UVC / 模拟 HAL）
      │  硬件 buffer 零拷贝（不经 Binder 拷贝）
      ▼
[EVS Display / DRM 显示通道] → 仪表或中控屏
```

要点：

- EVS 不经过 CameraService / cameraserver，是独立 native 栈，因此能在 Android 框架与 SystemUI 就绪前出图。
- EVS Manager 的第一个客户端是主 EVS 应用，只有它有权写显示数据，其他客户端只能只读共享相机帧。
- 官方给出的 KPI：参考平台完成 Android 启动后，EVS 通常 4~6 秒内可用；Camera2 特权早期访问的 KPI 与 EVS 相同。

### 4.2 EVS 弃用时间线

| 时间 | 事件 |
| --- | --- |
| Android 13 | 新增 `EVS_SERVICE_REQUEST` 属性，允许 VHAL/ECU 主动请求启停 EVS 服务 |
| Android 14 | EVS HIDL 1.0/1.1（含 EVSManager 1.0/1.1、Mock 与 V4L2 HAL）弃用，转 EVS AIDL |
| Android 15 | EVS 多相机多客户端优化；同时打开 Camera2 早期访问通道 |
| AAOS 26Q2（API 37） | EVS API 正式弃用，官方要求迁移 Camera2 |

迁移影响面：EVS HIDL/AIDL 接口与实现、`CarEvsManager`/`CarEvsService`、EVS Display 与 Car Display Service、EVS 模拟 HAL 与 V4L2 UVC HAL、基于 EVS 的超声波 API。

### 4.3 迁移要点与代码 Demo

迁移三原则：后视摄像头指定为系统摄像头（限制三方访问）；以 user 0 身份运行服务并使用 `CAMERA_HEADLESS_SYSTEM_USER` 权限（用户切换不断流）；加入摄像头隐私许可名单（隐私开关打开时仍可访问）。

Demo 1：监听档位、倒挡启动后视 Activity（替代 CarEvsService 的逻辑）

```java
public class ReverseCameraController {
    private static final int GEAR_SELECTION = VehiclePropertyIds.GEAR_SELECTION;
    private final CarPropertyManager mPropMgr;
    private final Executor mExecutor = Executors.newSingleThreadExecutor();

    public ReverseCameraController(Car car) {
        mPropMgr = (CarPropertyManager) car.getCarManager(Car.PROPERTY_SERVICE);
    }

    private final CarPropertyManager.CarPropertyEventCallback mGearCallback =
            new CarPropertyManager.CarPropertyEventCallback() {
                @Override
                public void onChangeEvent(CarPropertyValue value) {
                    int gear = (Integer) value.getValue();
                    if (gear == VehicleGear.GEAR_REVERSE) {
                        startRearView();   // 启动 OEM 后视 Activity
                    } else {
                        stopRearView();
                    }
                }
                @Override
                public void onErrorEvent(int propertyId, int areaId) {
                    Log.e("ReverseCam", "gear error: " + propertyId);
                }
            };

    public void start() {
        // ON_CHANGE 属性用 SENSOR_RATE_ONCHANGE；CONTINUOUS 属性传采样率 Hz
        mPropMgr.registerCallback(mGearCallback, GEAR_SELECTION,
                CarPropertyManager.SENSOR_RATE_ONCHANGE);
    }

    public void stop() {
        mPropMgr.unregisterCallback(mGearCallback);
    }

    private void startRearView() {
        Intent i = new Intent("com.oem.car.camera.REAR_VIEW")
                .addFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
        mContext.startActivityAsUser(i, UserHandle.SYSTEM); // user 0 常驻，避免用户切换断流
    }
}
```

Demo 2：Camera2 早期访问 + ImageReader 直取硬件 buffer（特权客户端 `AID_AUTOMOTIVE_EVS`）

```java
// 前置条件：UID = AID_AUTOMOTIVE_EVS，仅允许车身外部的系统摄像头，
// 可在 Android 启动完成前访问；声明 CAMERA_HEADLESS_SYSTEM_USER 以 user 0 运行。
CameraManager manager = (CameraManager) ctx.getSystemService(Context.CAMERA_SERVICE);
String cameraId = pickRearViewCameraId(manager);
manager.openCamera(cameraId, new CameraDevice.StateCallback() {
    @Override
    public void onOpened(@NonNull CameraDevice device) {
        ImageReader reader = ImageReader.newInstance(1280, 720,
                ImageFormat.YUV_420_888, 4); // 直接拿硬件 buffer，避免额外拷贝
        Surface surface = reader.getSurface();
        try {
            device.createCaptureSession(List.of(new Surface(surface) /* 或 DRM 侧 Surface */),
                    new CameraCaptureSession.StateCallback() { /* ... */ }, null);
            CaptureRequest.Builder req =
                    device.createCaptureRequest(CameraDevice.TEMPLATE_PREVIEW);
            req.addTarget(surface);
            // session.setRepeatingRequest(req.build(), null, null);
        } catch (CameraAccessException e) { /* ... */ }
    }
    @Override public void onDisconnected(@NonNull CameraDevice d) { d.close(); }
    @Override public void onError(@NonNull CameraDevice d, int error) { d.close(); }
}, null);
```

其他替换关系：EVS 模拟 HAL → `hardware/google/camera/devices/EmulatedCamera/`（`com.google.emulated.camera.provider.hal`）；V4L2 UVC HAL → Camera2 外部 USB 相机支持；EVS 超声波 API → Android 15 的 VHAL `ULTRASONICS_SENSOR_POSITION` 属性。

## 五、HIDL 与 AIDL

### 5.1 对比

| 维度 | HIDL | AIDL（for HALs） |
| --- | --- | --- |
| 定位 | Android 8 引入，为 Treble 设计，C++ 优先 | Android 11/13 起统一方向，与 Framework 共用 Binder 体系 |
| 传输方式 | Binderized + Passthrough；可选 FMQ / 共享内存 | 仅 Binderized（Stable AIDL，`@VintfStability`） |
| 语言绑定 | C++ / Java（Java 侧能力弱） | C++ / Java / NDK / **Rust**，与 Framework 一致 |
| 类型系统 | 相对原始，无 union | union、parcelable、enum 等现代类型 |
| 调用模型 | VHAL 侧单属性同步 `get`/`set` | VHAL 侧批量异步 `getValues`/`setValues` + 回调 |
| 大 payload | 需自行用 FMQ / 共享内存 | Binder 直传 + `LargeParcelable` 自动降级到共享内存 |
| 版本化 | 冻结式版本，发布后不可改 | `aidl_interface` 支持前后兼容演进 |
| 现状 | 自 Android 10/13 起弃用，不再新增 API，存量实现仍可运行 | 新 HAL 一律使用，VHAL 自 Android 13 起全面 AIDL |

### 5.2 时间线（含口径纠偏）

- Android 12 及以前：VHAL 在 `IVehicle.hal`（HIDL 2.0）。
- Android 13：VHAL 迁到 `IVehicle.aidl`；官方说明"所有新功能与新属性定义只会加到 AIDL 接口"。
- Android 14 起：HIDL 实现不再获得新 API（以 Audio HAL 为例，官方明确只有 AIDL 实现才支持 Android 14+ 的新 HAL API）。
- Android 16：CarService 与原生组件同时支持 HIDL 与 AIDL 后端，**优先使用 AIDL**；Audio HAL 走 AIDL V4。
- 纠偏：官方文档的表述是"HIDL 已弃用（deprecated），不再演进，存量实现继续支持"，并未写成"Android 16 删除 HIDL 工具链与运行时库"。后者目前只出现在二手技术博客中，面试时建议按官方口径回答，避免被追问时失分。

## 六、VHAL AIDL 演进

### 6.1 版本表

| Android | 最新 VHAL 版本 | 最新属性版本 | 最低兼容版本 |
| --- | --- | --- | --- |
| 13 | V1（属性接口未拆分） | V1 | V1 |
| 14 | V2 | V2 | V1 |
| 15 | V3 | V3 | V1 |
| 16 | V4 | V4 | V1 |

### 6.2 核心接口

`IVehicle.aidl` 主方法：

| 方法 | 说明 |
| --- | --- |
| `getAllPropConfigs()` / `getPropConfigs(int[] props)` | 查询属性配置（类型、变更模式、访问、min/max、supportedEnumValues） |
| `getValues(IVehicleCallback, GetValueRequests)` | **批量异步**读，结果通过 `onGetValues` 回调 |
| `setValues(IVehicleCallback, SetValueRequests)` | **批量异步**写，结果通过 `onSetValues` 回调 |
| `subscribe(callback, SubscribeOptions[], maxSharedMemoryFileCount)` | 订阅；选项含 propId、areaId、采样率 Hz；`maxSharedMemoryFileCount` 未使用 |
| `unsubscribe(callback, int[] propIds)` | 取消订阅 |
| `getSupportedValuesLists(...)`（V4/16） | 取支持的枚举/取值列表 |
| `getMinMaxSupportedValue(...)`（V4/16） | 取 min/max 支持值 |
| `registerSupportedValueChangeCallback(...)`（V4/16） | 支持值变化时回调 |

`IVehicleCallback.aidl` 回调：`onGetValues`、`onSetValues`、`onPropertyEvent`（`onPropertyEvent` 的 `sharedMemoryFileCount` 恒为 0）、`onPropertySetError`、`onSupportedValueChange`。

### 6.3 代码 Demo

Demo 3：VHAL 侧批量异步读写（C++，基于 DefaultVehicleHal 分层）

```cpp
// 上层：DefaultVehicleHal 实现 IVehicle，处理通用逻辑（输入校验、客户端对象池、
// 待处理请求池与超时、LargeParcelable 序列化、订阅管理、权限检查、心跳）
// 下层：OEM 实现 IVehicleHardware，负责与 CAN/MCU 的实际交互
::ndk::ScopedAStatus OemVehicleHardware::getValues(
        const std::shared_ptr<IVehicleCallback>& callback,
        const GetValueRequests& requests) {
    GetValueResults results;
    results.requests = requests.requests;   // 保持 requestId 一一对应
    for (auto& req : requests.requests) {
        VehiclePropValue v;
        v.prop   = req.prop.prop;
        v.areaId = req.prop.areaId;
        // 批量从缓存/总线取，避免每个属性一次 IPC
        if (readFromBusOrCache(v)) {
            v.status = VehiclePropertyStatus::AVAILABLE;
        } else {
            v.status = VehiclePropertyStatus::UNAVAILABLE;
        }
        results.values.push_back(std::move(v));
    }
    callback->onGetValues(results);   // oneway 回调，可分批返回
    return ::ndk::ScopedAStatus::ok();
}

// 上报连续/变化属性（车速、档位）
void OemVehicleHardware::onCanFrame(const CanFrame& f) {
    VehiclePropValues values;
    values.push_back(buildPropValue(PERF_VEHICLE_SPEED, 0, f.speedMps));
    mCallback->onPropertyEvent(values, /*sharedMemoryFileCount=*/0);
}
```

Demo 4：Java 侧异步批量读 + 订阅（Android 14+ API）

```java
// 批量异步读
GetPropertyRequest speed = mPropMgr.generateGetPropertyRequest(
        VehiclePropertyIds.PERF_VEHICLE_SPEED, 0);
GetPropertyRequest gear  = mPropMgr.generateGetPropertyRequest(
        VehiclePropertyIds.GEAR_SELECTION, 0);
mPropMgr.getPropertiesAsync(List.of(speed, gear),
        /*timeoutInMs=*/1000, new CancellationSignal(), mExecutor,
        new CarPropertyManager.GetPropertyCallback() {
            @Override public void onSuccess(List<GetPropertyResult<?>> results) {
                for (GetPropertyResult<?> r : results) {
                    Log.d(TAG, "prop=" + r.getPropertyId() + " value=" + r.getValue());
                }
            }
            @Override public void onFailure(List<PropertyAsyncError> errors) {
                // 区分 STATUS_ERROR_TIMEOUT / NOT_AVAILABLE / ACCESS_DENIED
            }
        });

// 订阅：ON_CHANGE 用 SENSOR_RATE_ONCHANGE，CONTINUOUS 传 Hz（AAOS 15 起可按分辨率订阅）
mPropMgr.registerCallback(mGearCallback, VehiclePropertyIds.GEAR_SELECTION,
        CarPropertyManager.SENSOR_RATE_ONCHANGE);
```

调试命令：

```bash
adb shell dumpsys android.hardware.automotive.vehicle.IVehicle/default --set 289408000 -i 4
# 289408000 = GEAR_SELECTION，4 = GEAR_DRIVE
adb shell dumpsys car_service --hal UserHalService | grep enabled
adb shell service list | grep -i vehicle
adb shell lshal 2>/dev/null | grep -i automotive   # 老版本查 HIDL
```

## 七、大流量数据：为什么必须走共享内存

- Binder 单次事务有容量上限，且默认走"一次拷贝"；摄像头帧（如 1280x720 RGBA ≈ 3.7 MB/帧）、雷达点云这类数据绝不能塞进 Binder parcel。
- VHAL AIDL 用 `LargeParcelable`：payload 超过阈值时自动切换到共享内存（ashmem/memfd）传递，参考实现由 `ParcelableUtils.h` 负责序列化与反序列化。
- 相机侧：EVS 与 Camera2 都通过硬件 buffer（`AHardwareBuffer` / `ImageReader`）在 HAL、EVS Manager / cameraserver 与显示合成之间零拷贝传递，只传句柄。
- 现状提示：VHAL `subscribe()` 的 `maxSharedMemoryFileCount` 参数官方标注"未使用"，`onPropertyEvent` 的 `sharedMemoryFileCount` 恒为 0；也就是说共享内存通道在接口上保留，但当前主流实现里高频属性仍是 "parcel 直传 + LargeParcelable 兜底"。这是很好的追问点。

## 八、面试问答

**Q1：AAOS 和手机 Android 是什么关系？是分叉吗？**

答：不是分叉。AAOS 与手机 Android 使用同一套代码库与 manifest，在原生 Android 之上叠加汽车专属模块：CarService（独立进程 `com.android.car`）、Car API（car-lib）、VHAL、EVS、CarAudioService、CarPowerManagementService、CarInputService 等。判断入口是 `FEATURE_AUTOMOTIVE`：SystemServer 在 `startOtherServices()` 中据此启动 `CarServiceHelperService`，再由它 bind 起 CarService。因此 Android 大版本的能力（ART、内核、权限、窗口、多用户）AAOS 天然继承，兼容性问题主要出现在汽车模块对这些能力的适配上（例如 Android 15 的 window insets 影响车机 Activity 渲染）。

**Q2：Android 13 / 14 / 15 / 16 分别对应哪个 AAOS 版本？**

答：Android 13 → AAOS 13（推荐 13 QPR3）；Android 14 → AAOS 14（推荐 14 QPR1）；Android 15 → AAOS 24Q3，官方推荐 24Q4；Android 16（API 36）→ AAOS 25Q2，黄金版 25Q4；Android 17（API 37）→ AAOS 26Q2。2026 年起 AOSP 改为"Q2 / Q4"两次主干稳定发布，所以命名从"版本号"过渡到"年份 + 季度"。

**Q3：倒挡影像是怎么拉起来的？**

答：两条触发源。其一是 `GEAR_SELECTION`（官方口径，CarEvsService / EVS App 订阅它）；其二是 Android 13 引入的 `EVS_SERVICE_REQUEST`（ON_CHANGE / READ，`int32Values[0]` 为 `EvsServiceType`、`int32Values[1]` 为 `EvsServiceState`，如 `[REAR_VIEW, ON]`），允许 VHAL 或车身 ECU 主动请求 Android 启停 EVS 服务。CarEvsService 读到变化后按 overlay 配置 `config_evsRearviewCameraId` / `config_evsCameraActivity` 拉起后视 Activity，下层由 `evsmanagerd`（EVS Manager）经 AIDL `IEvsEnumerator` 向 EVS HAL 取流，绕开 CameraService，因此可在 Android 启动早期出图。

**Q4：EVS 为什么能在开机早期显示，Camera2 早期为什么不行（现在又行了）？**

答：EVS 是独立 native 栈（EVS Manager + EVS HAL + 轻量 EVS App），由 init 早期拉起，不依赖 system_server、SystemUI 与 cameraserver，所以能在框架就绪前出图。Camera2 依赖 CameraService 及一系列 Android 服务，必须等 Android 完全启动。Android 15 起为 UID 为 `AID_AUTOMOTIVE_EVS` 的特权客户端开放了 Camera2 早期访问，且仅限车身外部的系统摄像头，KPI 与 EVS 相同（启动后 4~6 秒可用）。

**Q5：EVS 什么时候弃用？现在还能用吗？**

答：AAOS 26Q2（API 37）正式弃用 EVS API，官方要求迁移到 Camera2。Android 16 及更早的源码中 EVS 仍在（AIDL 接口、evsmanagerd、CarEvsService 都在），属于"已宣告弃用、尚未删除"。迁移要同时处理显示渲染（EVS Display / Car Display Service → Surface + DisplayManager）、模拟 HAL（→ `EmulatedCamera`）、V4L2 UVC（→ Camera2 外部 USB 相机）、超声波（→ Android 15 的 VHAL 属性）。

**Q6：HIDL 和 AIDL 的核心差别？Android 16 是不是彻底删了 HIDL？**

答：HIDL 是 Android 8 为 Treble 设计的接口语言，C++ 优先、支持 passthrough 与 FMQ/共享内存，但类型系统与语言绑定弱、维护成本高。AIDL 与 Framework 共用 Binder 体系，Stable AIDL（`@VintfStability`）支持 C++/Java/NDK/Rust 绑定、union 等现代类型、`aidl_interface` 版本化，调用模型也从"单属性同步"升级为"批量异步 + 回调"。关于删除：官方文档口径是 HIDL 已弃用、不再新增 API、存量实现继续支持；Android 16 是 AIDL 成为唯一前进路径（如 Audio HAL V4）。"Android 16 移除 HIDL 工具链与运行时库"目前只见于二手博客，回答时应按官方口径表述。

**Q7：AIDL VHAL 相比 HIDL VHAL 具体强在哪？**

答：四点。一是批量：`getValues`/`setValues` 一次携带多个 `GetValueRequest`/`SetValueRequest`，用 requestId 对应结果，减少 IPC 次数。二是异步：结果通过 `onGetValues`/`onSetValues`/`onPropertySetError` 回调，调用方不阻塞 Binder 线程。三是订阅可配：可对 CONTINUOUS 属性指定采样率 Hz（AAOS 15 起在 CarPropertyManager 层也可配置订阅分辨率），降低 CPU 与总线负载。四是分层与可扩展性：参考实现拆成 `DefaultVehicleHal`（通用逻辑：校验、客户端池、超时、LargeParcelable、订阅、权限、心跳）+ `IVehicleHardware`（OEM 对接总线），Android 16 还提供 `GRPCVehicleHardware` 把 VHAL 代理到远端 VM/机器，适配 SDV 与跨域部署。

**Q8：vendor 自定义属性怎么做？**

答：用 `VehiclePropertyGroup::VENDOR` 掩码的 ID 区间定义私有属性（系统属性与 vendor 属性各有区间，例如 vendor 属性在 0x2xxxxxxx 起始区间）。属性元数据写在配置里：Android 14 起 `FakeVehicleHardware` 支持在初始化时从 `/vendor/etc/automotive/vhalconfig/` 的 JSON 配置读取属性配置，避免硬编码；另有 `/vendor/etc/automotive/vhaloverride/` 用于测试覆盖。注意属性配置在 VHAL 初始化后必须保持静态。

**Q9：AAOS 16（25Q2）和 AAOS 26Q2 各自最值得记住的新东西是什么？**

答：16：Scalable UI（SUI）窗口框架、车辆属性动态配置（min/max/supported values，对应 VHAL V4 的 `getMinMaxSupportedValue`、`getSupportedValuesLists`、`registerSupportedValueChangeCallback`）、8 个车辆属性开放给三方应用、`VehiclePropertyIds` 从 `@SystemApi` 变成 public API、Minimal Telephony、音频控制 HAL 走 API 而非 XML。26Q2：EVS 弃用、SDV 与 Display Safety（HAR 高可用性渲染器 + DriverUI + 安全设计编译器）、System UI 模块化、MUMD 参考配置、音频焦点强制执行与音频增益回调、车辆属性可动态启停。

**Q10：大流量数据怎么过 Binder？**

答：不过 Binder 的数据区。VHAL 用 `LargeParcelable`，超过阈值自动切共享内存（ashmem/memfd）传句柄；相机帧用硬件 buffer，HAL 与显示/应用之间只传引用，实现零拷贝。EVS 与 Camera2 都是这个思路。需要注意的是 VHAL `subscribe()` 的 `maxSharedMemoryFileCount` 参数官方标注"未使用"，`onPropertyEvent` 的计数恒为 0。

**Q11：影像功能从 EVS 迁到 Camera2 时，最容易踩的坑是什么？**

答：三个。一是用户切换导致断流——必须以 user 0 常驻并声明 `CAMERA_HEADLESS_SYSTEM_USER`，否则前台用户切换时相机会被释放。二是隐私开关——要把应用加入摄像头隐私许可名单，否则用户打开隐私开关后后视不可用。三是启动时序与显示合成——早期访问要用 `ImageReader` 直接取硬件 buffer 并接入既有 DRM 显示实现，走标准 Surface 路径会退化为"等 Android 启动完成"，失去法规要求的快速出图能力（参考 FMVSS 111 对 2 秒内出后视图像的要求）。

**Q12：如果面试官追问"AAOS 与 Android 版本号不一致时以哪个为准"怎么答？**

答：以 Android API level 为准判断平台能力（如 API 36 = Android 16），以 AAOS 发布名（25Q2/25Q4/26Q2）为准判断汽车模块能力（EVS 是否可用、VHAL 版本、SUI 是否引入）。OEM 量产车常见的"系统版本 Android 16 + 汽车模块能力落后一两个 AAOS 版本"就是这两条线不同步造成的。

## 九、易错点与待核实项

1. AAOS 发布名 ≠ Android 版本号。25Q2 是 2025 年 Q2 的 AAOS 发布，对应 Android 16（API 36）；26Q2 对应 API 37。
2. "Android 16 全面删除 HIDL"缺少官方一手依据，按"弃用 + 不新增 + 存量可运行"表述更安全。
3. VHAL 版本号 ≠ AAOS 功能。V1~V4 只描述接口演进，AAOS 14/15 的功能增量（异步 get/set、访问粒度、订阅分辨率）不等于 V2/V3 的全部内容，官方文档未逐条列出 V2/V3 差异。
4. "VHAL 多 HAL 实例"：未在 AOSP 官方文档中检索到明确支持的表述，属待核实项。可确认的相近能力是 Android 16 的 `GRPCVehicleHardware`（VHAL 代理到远端服务）、AAOS 15 的按 propertyId+areaId 的访问粒度控制，以及 vendor 属性 ID 区间扩展机制。面试中如被问到，建议先说明这个边界，再讲可确认的机制。
5. EVS 触发属性要说全：官方 CarEvsService 文档写的是 `GEAR_SELECTION`，你的描述里若只讲 `EVS_SERVICE_REQUEST` 会被追问；两者都存在且用途不同（前者是档位状态，后者是服务启停请求）。
6. Android 16 起手机 build 上的 AAOS 已弃用，调试不再建议拿 Pixel 手机 build 当车机开发平台。

## 十、参考资料

- Android Automotive OS 版本（发布与推荐版本对应）：`source.android.com/docs/automotive/start/releases`
- Android Automotive 14 / 15 / 25Q2 / 25Q4 / 26Q2 release details
- VHAL 概览与 AIDL VHAL 接口：`source.android.com/docs/automotive/vhal/vhal-interface`
- VHAL 参考实现（DefaultVehicleHal / IVehicleHardware / GRPCVehicleHardware）
- 迁移到 Camera2（ACS）：`source.android.com/docs/automotive/camera/acs/camera2-migration`
- 系统属性列表（含 `EVS_SERVICE_REQUEST`）：`source.android.com/docs/automotive/vhal/system-properties`
- HAL 概览（HIDL 弃用口径）：`source.android.com/docs/core/architecture/hal`
- CarPropertyManager API reference：`developer.android.com/reference/android/car/hardware/property/CarPropertyManager`
