# AAOS 与普通 Android 差异 & 车载 Framework 开发面试宝典

> 姊妹篇：`34-AAOS版本迭代与Android对应面试宝典`（版本对照）、`35-车载座舱一芯多屏与音频焦点面试宝典`（MUMD/音频）、`32/33-车控信号中间件`（中间件设计）、`workbuddy 系统应用差异.md` 第 7 节（车载系统应用/分区/多用户）。
> 本篇定位：讲清 AAOS 与 Android 的**结构性差异**、**与系统应用/分区/多用户的承接关系**、以及**Framework 开发的实质差别**。
> 取证口径：AOSP 主线的目录与类名随版本演进（VHAL HIDL→AIDL、MUMD、OccupantZone 等），文中标注"以源码/BOM 为准"处请按目标版本核对。

---

## 一、一句话定性

**AAOS 不是另一个操作系统**，它是同一份 AOSP 源码的 automotive 变体：

```text
AAOS = AOSP + Car 产品配置（car_product）+ Car 栈（car-lib / CarService / VHAL）
     + FEATURE_AUTOMOTIVE（android.hardware.type.automotive）
```

手机、TV、车机三者的 framework 底层（AMS / PMS / WMS / Binder / ART）完全一致，差异只在**产品配置层**和**Car 扩展栈**。车载 framework 开发不是"换一套框架"，而是"在标准 framework 上叠一层车辆域服务"。

判断代码：

```kotlin
val isAutomotive = packageManager.hasSystemFeature(PackageManager.FEATURE_AUTOMOTIVE)
```

---

## 二、先排掉三个高频混淆

| 名词 | 本质 | 应用跑在哪 | API |
| --- | --- | --- | --- |
| Android Auto | 手机投屏方案 | **手机** | `androidx.car.app` |
| AAOS | 车机本地完整 Android | **车机** | `android.car`（平台 API，随 ROM 提供） |
| `androidx.car.app` | 模板化应用库（导航/媒体/通信/充电/停车） | 两者皆可，写一次两端跑 | Jetpack |
| `android.car` | AAOS 平台 API（车控/座舱/电源/多用户） | 仅 AAOS | platform，多数需 platform/特权签名 |
| Android Automotive 与 AOSP | 同一源码树的不同 product | — | — |

---

## 三、架构分层对比（ASCII）

```text
【手机 Android】
┌───────────────────────────────────────────────────────────────┐
│ App ── android.* Manager（SDK 层）──► system_server            │
│        (LocationManager / WifiManager / TelephonyManager...)   │
│                              ├─ AMS / PMS / WMS / PKMS         │
│                              └─ 各 SystemService（单进程）      │
│                                     │ JNI / HIDL / AIDL        │
│                                     ▼ HAL(camera/audio/sensor) │
└───────────────────────────────────────────────────────────────┘

【AAOS 车机】
┌───────────────────────────────────────────────────────────────┐
│ 座舱 App / 三方 App                                            │
│   ├─ android.*   ──────────► system_server（与手机共用，无差异） │
│   └─ android.car ──► ┌─────────────────────────────────────┐  │
│                      │ CarService 进程：com.android.car     │  │
│        ICar/Binder   │ persistent=true, android.uid.system  │  │
│                      │ CarPropertyService ─► VHAL ─► CAN/车身│ │
│                      │ CarAudioService    ─► AudioControl   │  │
│                      │ CarInputService    ─► Rotary/方向盘键 │  │
│                      │ CarPowerManagement ─► 电源状态机      │  │
│                      │ CarUserService     ─► 多用户/多屏     │  │
│                      │ CarUxRestrictions  ─► 驾驶限制        │  │
│                      │ CarWatchdogService ─► carwatchdogd   │  │
│                      └─────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘
```

**为什么车辆域要拆成独立进程**：
1. 车辆 HAL 由 vendor 提供，稳定性不可控，崩了不能拖垮 system_server；
2. 车控是高频、长连接、跨用户，需要独立生命周期与独立重启能力；
3. Car API 需要**独立的版本治理与冻结机制**，不能跟着 SDK 一起动。

SystemServer 侧只保留一个桥：`CarServiceHelperService`（frameworks/base/services/core），负责拉起/绑定 CarService 并把系统侧事件（用户切换、显示、电源）转给车辆域。

---

## 四、承接前文：四个方向的扩展

### 4.1 系统应用：多出一整套 Car 全家桶

| 应用 | 作用 | 运行用户 |
| --- | --- | --- |
| CarService | 车辆域服务宿主，`com.android.car` | user0（persistent） |
| CarSystemUI | 状态栏/通知/HVAC 快捷/音量/多屏 | user0 |
| CarLauncher | 桌面 | 当前前台用户（10/11…） |
| CarSettings | 车载设置（网络/蓝牙/账号/车辆） | 前台用户 |
| CarDialerApp / CarMediaApp / CarRadioApp | 通话、媒体、收音机 | 前台用户 |
| CarNotification | 通知中心 | user0（聚合多用户） |
| CarSetupWizard | 首次开机引导（绑定账号/用户） | 首次前台用户 |
| CarClusterHome / CarKeyboard | 仪表屏桌面、车载输入法 | 按 display/zone 绑定 |

共同特征：platform 签名 + `privileged` + privapp 白名单里带 `android.car.permission.CAR_*`，且**用户归属明确区分**（服务类在 user0，UI 类在 10/11）。

### 4.2 分区：car_product 在 /product，HAL 在 /vendor

```text
/system/priv-app            CarService、SystemUI（AOSP 通用）
/product(/priv-app)         CarSystemUI、CarLauncher、CarSettings…（car_product 聚合）
/system_ext                 OEM 与 system 耦合的扩展
/vendor                     VHAL、EVS、AudioControl、OccupantAwareness 等车载 HAL
/vendor/etc/permissions     vendor 侧 privapp 白名单
```

AAOS 特有 HAL（手机上没有，全部在 vendor、受 Treble 约束、VTS 覆盖）：
`vehicle`（VHAL）、`evs`（外部摄像头/倒车影像）、`audiocontrol`（音区与焦点）、`occupant_awareness`（乘员感知，较新版本）、车辆诊断相关。

### 4.3 多用户：从"能用"升级为"一等公民"

| 机制 | 手机上 | AAOS 上 |
| --- | --- | --- |
| 多用户 | 少用（工作资料为主） | 默认多用户，主驾/副驾/访客各一份 |
| system user | 通常有 UI | **headless**（Android 10+ 默认），user0 无界面 |
| 用户与屏幕 | 无映射 | MUMD：OccupantZone = (Display + User + AudioZone)（Android 14 正式） |
| 用户切换 | 手动 | CarUserService 按点火/人脸/钥匙/蓝牙设备自动切换 |
| 用户生命周期 | AMS 管理 | `CarUserManager` + `UserLifecycleEvent`，驱动车控（座椅/后视镜/空调记忆） |

```text
OccupantZone 0 ── displayId 0(中控) + user 10 + audioZone 0 ── 主驾
OccupantZone 1 ── displayId 2(副驾屏) + user 11 + audioZone 1 ── 副驾
OccupantZone 2 ── displayId 1(仪表) + user 0  + audioZone 0 ── 仪表（由 user0 服务渲染）
```

### 4.4 权限：从两层变三层，且落到"属性级"

| 层 | 谁管 | 例子 |
| --- | --- | --- |
| ① Android 基础权限 | PMS / AppOps | `BLUETOOTH_CONNECT`、`ACCESS_FINE_LOCATION` |
| ② 车辆专属 `android.car.permission.CAR_*` | CarService 内 enforceCallingPermission | `CONTROL_CAR_CLIMATE`、`CAR_SPEED` |
| ③ CarUxRestrictions 驾驶限制 | CarUxRestrictionsManagerService | 行驶中禁止视频/键盘/复杂列表 |

第 ② 层关键是**属性级映射**：CarService 内部维护 `propId → CAR_* 权限` 映射表。OEM 新增 vendor 属性必须补映射，否则按最高等级拦截，App 直接 `SecurityException`。

第 ③ 层拦截实现：CarPackageManagerService 向 AMS 注册 Activity 启动拦截器，把受限 Activity 替换为 `ActivityBlockingActivity`（"驾驶中不可用"蒙层）。**车载合规不是靠自觉，而是框架强制**。

---

## 五、编译差异

| 项 | 手机 | AAOS |
| --- | --- | --- |
| 选择产品 | `lunch aosp_<board>-userdebug` | `lunch <board>-car-userdebug`；模拟器 `aosp_car_x86_64` / `sdk_car_x86_64` |
| 全编译 | `m` | `m`（**没有通用的 `make car` target**，该说法不严谨） |
| 单模块 | `m Settings` | `m CarService`、`m CarSystemUI`、`m CarLauncher` |
| 产品聚合 | `device/<oem>/<board>/device.mk` | 额外继承 `packages/services/Car/car_product/build/` 下的 car mk |
| Feature 声明 | — | `PRODUCT_COPY_FILES` 拷入 `android.hardware.type.automotive.xml` |
| 代码位置 | `frameworks/base`、`packages/apps/*` | 额外：`packages/services/Car/**`、`packages/apps/Car/**`、`hardware/interfaces/automotive/**` |

---

## 六、Framework 开发的实质差别（核心）

| 维度 | 手机 AOSP FWK | 车载 AAOS FWK |
| --- | --- | --- |
| 服务宿主 | system_server 单进程 | `com.android.car` 独立进程 + `CarServiceHelperService` 桥 |
| 客户端 API | `android.*`（framework.jar，SDK + @SystemApi） | `android.car`（car-lib 独立 jar），`libs: ["android.car"]` |
| API 治理 | 跟 SDK，hidden API 三段名单 | Car API 有**独立冻结文件 + @AddedIn/@DeprecatedIn**，改动需同步更新并过 CTS |
| HAL 交互 | 通用 HAL | VHAL / EVS / AudioControl / OccupantAwareness，均在 vendor（Treble） |
| 鉴权 | `checkCallingPermission` + AppOps | 再加：属性级 CAR_* 映射 + 驾驶状态拦截 |
| 生命周期 | 开机 → 解锁 → 前后台 | 开机 → **电源状态机（suspend/shutdown-prepare/garage mode）** → **用户切换** → **驾驶状态** |
| 稳定性 | system_server Watchdog | CarWatchdog（`carwatchdogd` 监控 CPU/IO/内存/GPU）+ system_server Watchdog |
| 调试 | `dumpsys activity/meminfo` | `dumpsys car_service`、`lshal debug`、VHAL 属性 dump |

### 6.1 新增一个车辆信号的标准链路（Fwk 视角）

```text
① 定属性：优先复用 AOSP VehiclePropertyIds；没有则用 VENDOR 段(0x2xxxxxxx)自定义
        ↓
② VHAL 实现：vendor 进程里实现 onGet/onSet/subscribe，声明
   VehiclePropConfig{access, changeMode, areaConfigs, min/max, supportedEnumValues}
        ↓
③ 权限映射：propId → CAR_* 权限，补进 CarService 的属性权限表
   （不补 = 默认最高等级拦截，App 拿不到）
        ↓
④ CarService：普通属性透传即可，无需改动；
   只有静态属性缓存/类型转换/多信号聚合才改 CarPropertyService
        ↓
⑤ SELinux：vendor HAL 服务进程声明 hal_vehicle 域 + hwservice 规则
        ↓
⑥ App：CarPropertyManager 读写/订阅，处理 CarNotConnectedException、
   PropertyNotSupportedException、SecurityException
        ↓
⑦ 验证：lshal debug / dumpsys car_service / VTS 跑 VHAL 用例
```

### 6.2 属性 ID 与区域规则

```text
0x1xxxxxxx  SYSTEM 属性（AOSP 定义，不可改）
0x2xxxxxxx  VENDOR 属性（OEM 自定义，VehiclePropertyGroup.VENDOR）
AreaId     = (areaType << 24) | areaIndex
             areaType ∈ {GLOBAL, WINDOW, SEAT, DOOR, MIRROR, WHEEL}
             e.g. VehicleAreaSeat.ROW_1_LEFT → 主驾区
access     ∈ {READ, WRITE, READ_WRITE}
changeMode ∈ {STATIC, ON_CHANGE, CONTINUOUS}
```

---

## 七、代码 Demo

### 7.1 App 侧：读车速、设空调、订阅变化

```kotlin
class CarPropertySample(context: Context) {
    private val car = Car.createCar(context, Handler(Looper.getMainLooper())) // 异步连接 CarService
    private val pm: CarPropertyManager by lazy {
        car.getCarManager(Car.PROPERTY_SERVICE) as CarPropertyManager
    }

    fun readSpeed(): Float? = try {
        // 需要 android.car.permission.CAR_SPEED
        pm.getFloatProperty(VehiclePropertyIds.PERF_VEHICLE_SPEED,
            VehicleAreaType.VEHICLE_AREA_TYPE_GLOBAL)
    } catch (e: SecurityException) {
        Log.w("Car", "缺少 CAR_SPEED 权限"); null
    } catch (e: CarNotConnectedException) {
        Log.w("Car", "CarService 未就绪，需监听生命周期后重试"); null
    }

    fun setHvac(celsius: Float) = try {
        // 需要 android.car.permission.CONTROL_CAR_CLIMATE
        pm.setFloatProperty(VehiclePropertyIds.HVAC_TEMPERATURE_SET,
            VehicleAreaSeat.ROW_1_LEFT, celsius)
    } catch (e: PropertyAccessDeniedSecurityException) {
        Log.w("Car", "权限不足或驾驶状态受限")
    }

    private val callback = object : CarPropertyManager.CarPropertyEventCallback {
        override fun onChangeEvent(event: CarPropertyValue<*>) {
            Log.i("Car", "prop=${event.propertyId} area=${event.areaId} v=${event.value}")
        }
        override fun onErrorEvent(propId: Int, areaId: Int) {
            Log.e("Car", "订阅错误 prop=$propId area=$areaId")
        }
    }

    fun subscribe() = pm.registerCallback(callback, VehiclePropertyIds.GEAR_SELECTION, 0f) // 0=ON_CHANGE
    fun release() { pm.unregisterCallback(callback); car.disconnect() }
}
```

### 7.2 驾驶限制与电源状态

```kotlin
// CarUxRestrictions：行驶中隐藏分心内容
val uxr = car.getCarManager(Car.CAR_UX_RESTRICTION_SERVICE) as CarUxRestrictionsManager
uxr.registerListener { r ->
    val blocked = r.isRequiresDistractionOptimization ||
            r.getInactiveRestrictions(CarUxRestrictions.UX_RESTRICTIONS_NO_VIDEO) != 0
    binding.videoView.isVisible = !blocked
}
Log.i("Car", "当前限制=${uxr.currentCarUxRestrictions.activeRestrictions}")

// 电源状态机：与 Garage Mode / Deep Sleep 联动
val power = car.getCarManager(Car.POWER_SERVICE) as CarPowerManager
power.setListener { state ->
    when (state) {
        CarPowerManager.STATE_SHUTDOWN_PREPARE -> persistStateAndReleaseFocus()
        CarPowerManager.STATE_SUSPEND_ENTER    -> stopPolling()
        CarPowerManager.STATE_SUSPEND_EXIT     -> resumeAndResyncFromVehicle()
    }
}
```

### 7.3 Framework 侧：vendor 属性 + 权限映射（示意，以源码为准）

```aidl
// hardware/interfaces/automotive/vehicle/aidl/.../VehicleProperty.aidl（示意）
const int VENDOR_HVAC_REAR_TEMP = 0x21400501;   // 0x2 = VENDOR group
```

```java
// packages/services/Car/service/.../PropertyHalServiceIds（示意）
// propId -> 读写权限映射；OEM 新增属性必须在此登记，否则按最高等级拦截
mProps.put(VENDOR_HVAC_REAR_TEMP, new Pair<>(
        Car.PERMISSION_CAR_VENDOR_EXTENSION,          // 读
        Car.PERMISSION_CONTROL_CAR_CLIMATE));         // 写
```

```java
// CarPropertyService 读路径鉴权（简化）
private void assertReadPermission(int propId) {
    String perm = mHalService.getReadPermission(propId);
    if (perm != null) mContext.enforceCallingOrSelfPermission(perm, "read prop " + propId);
}
```

### 7.4 环境判定 / 用户归属判定

```kotlin
val myUser = UserHandle.myUserId()                      // 0 = system user
val isSystemProcess = myUser == UserHandle.USER_SYSTEM  // 服务类组件应返回 true
val zone = (car.getCarManager(Car.CAR_OCCUPANT_ZONE_SERVICE) as CarOccupantZoneManager)
    .getMyOccupantZone()                                // 我这个 App 属于哪个乘客区
```

---

## 八、调试速查

```text
adb shell dumpsys car_service --services                 # 列出车载所有子服务
adb shell dumpsys car_service --services CarPropertyService
adb shell lshal debug android.hardware.automotive.vehicle.IVehicle/default --dump   # AIDL VHAL
adb shell pm has-system-feature android.hardware.type.automotive
adb shell cmd car_service help                           # 以实际版本支持为准
adb shell dumpsys car_service --list-display-occupant    # MUMD 下屏幕与用户绑定
adb logcat -s CarServiceHelper CarPropertySvc CarUxR
```

---

## 九、高频 Q&A

**Q1：AAOS 是 Android 的分支吗？**
A：不是。同一份 AOSP，靠 `PRODUCT` 配置（car_product）+ `android.hardware.type.automotive` feature + Car 栈区分。frameworks/base 与手机共用，改通用 framework 会同时影响手机变体，所以车载特性应尽可能收在 `packages/services/Car` 内。

**Q2：为什么 CarService 要独立进程而不是塞进 system_server？**
A：车辆 HAL 在 vendor 分区、由供应商实现，稳定性不可控；独立进程崩溃只影响车辆域，可独立重启、独立做看门狗与资源监控，不拖垮 system_server。

**Q3：`android.car` 和 `androidx.car.app` 怎么选？**
A：要车控/座舱/电源/多用户这类车机原生能力 → `android.car`（仅 AAOS，多需特权权限）。要写一次同时跑手机（Android Auto）和车机的模板类应用（导航/媒体）→ `androidx.car.app`，但它拿不到车辆信号。

**Q4：OEM 新增一个 vendor 车辆属性，最容易漏什么？**
A：三件事：① propId → CAR_* 权限映射没登记（App 被 SecurityException）；② VHAL 的 `VehiclePropConfig` 里 changeMode/areaConfigs 声明错（订阅不到或采样率异常）；③ 忽略 VTS —— vendor HAL 有接口冻结与 VTS 用例约束。

**Q5：车载 App 为什么在行驶时被强制加蒙层？能不能绕？**
A：CarPackageManagerService 注册了 Activity 启动拦截器，受限 Activity 被替换为 `ActivityBlockingActivity`。绕过需要系统签名 + 白名单配置（distraction optimized / 乘客区豁免），普通三方应用无解；乘客屏（非主驾 OccupantZone）可豁免。

**Q6：Garage Mode 解决什么问题？**
A：车辆熄火后系统不能立刻断电也不能长期唤醒。CarPowerManagementService 在进入 Deep Sleep 前开一个维护窗口，让 JobScheduler 的 idle 任务（OTA 下载、数据上传、备份）集中执行，然后向 VHAL 上报可挂起。

**Q7：车载的"多用户"比手机难在哪？**
A：① user0 是 headless，服务与 UI 分离，跨用户通信是常态；② 用户切换由车辆事件（点火/钥匙/人脸）驱动，且要联动座椅/后视镜/空调等执行器；③ MUMD 下每个屏幕+音区绑定一个用户，音区焦点、输入法、通知都要按用户隔离。

**Q8：车载 framework 的稳定性手段和手机有什么不同？**
A：除 system_server Watchdog 外，AAOS 有 `carwatchdogd`（CPU/IO/内存/GPU 资源预算与过载上报），还有 CarService 自身的崩溃重启；并且电源状态机要求组件在 SHUTDOWN_PREPARE 时限内完成状态保存，超时会被强制挂起。

**Q9：车载 FWK 改一个 API，为什么比手机麻烦？**
A：Car API 是平台 API 且有独立冻结文件与版本注解（@AddedIn / @DeprecatedIn），改动需更新 API 描述文件、兼容旧版本车机（同一套 App 可能要跑在多代 ROM 上），并过车载 CTS。手机侧改 SDK 外的 API 影响面主要在自家 ROM，车载侧还要考虑 OEM 三方应用生态的兼容承诺。

**Q10：一芯多屏下，仪表屏的内容属于哪个用户？**
A：仪表通常绑定 system user（user0）侧的渲染服务，由 CarService/CarNavigationStatus 推送导航与车况；中控与副驾屏分别绑定 user10/user11。因此仪表内容**不能依赖某个人类用户的数据目录**，否则用户切换时会闪断。

**Q11：怎么看某个车载信号到底通不通？**
A：三层取证：① `lshal debug` 看 VHAL 是否有该属性与配置；② `dumpsys car_service --services CarPropertyService` 看 CarService 是否拿到/订阅；③ App 侧 `CarPropertyManager.getCarPropertyConfig()` 看权限与 areaConfigs。任一层缺失都能定位到具体环节。

**Q12：车载 App 也要考虑 Direct Boot 吗？**
A：要，而且比手机更关键。车辆点火到用户解锁之间有较长空窗（用户可能不解锁就开车），倒车影像、空调、车速等必须在 `directBootAware` 下可用，数据要放进 device-protected storage（DE），用户数据才进 credential-encrypted（CE）。

---

## 十、记忆锚点（面试收口用）

1. AAOS = AOSP + car_product + Car 栈 + FEATURE_AUTOMOTIVE，**不是分支**。
2. 车辆域服务独立进程 `com.android.car`，system_server 只留 `CarServiceHelperService` 桥。
3. 三层权限：Android 权限 / CAR_*（属性级映射）/ CarUxRestrictions（框架强制）。
4. 生命周期三轴：电源状态机、用户切换、驾驶状态 —— 车载独有的三个状态维度。
5. 多用户一等公民：user0 headless + user10+ 人类用户 + MUMD 按 OccupantZone 绑定。
6. FWK 改动收口在 `packages/services/Car`，避免污染通用 framework；HAL 全在 vendor 并受 VTS 约束。
