原文地址：https://mp.weixin.qq.com/s/ikKFRD0nqXZVG7Hr9qIniQ

# VehicleHAL6：从零拆解 CarProperty：App 到 VHAL 的数据通路

公众号：字节忍者 | 作者：字节忍者 | 发布时间：2026-11-26 07:00

![封面图](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_23.jpg)


一、从一次属性读取失败说起

调试 Android Automotive 时，最常遇到的开场白是：“车速读不到”、“空调温度设不进去”。App 里一行 getProperty 返回 null，日志里只有一句 “property not available”。这行代码背后其实穿过六个进程边界，任何一层掉链子都会得到同样的表象。本篇就从这次失败出发，把 CarProperty 的整条数据通路拆开。

### 现场还原

先写一段最典型的读取。注意判断返回值与状态，而不是拿到值就直接用。

```
CarPropertyManager mgr = (CarPropertyManager)
        car.getCarManager(Car.PROPERTY_SERVICE);
CarPropertyValuev = mgr.getProperty(
        Float.class, VehiclePropertyIds.HVAC_TEMPERATURE_SET,
        VehicleAreaType.VEHICLE_AREA_TYPE_GLOBAL);
if (v == null || v.getStatus() != CarPropertyValue.STATUS_AVAILABLE) {
    Log.e(TAG, "property unavailable");
}
```

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_01.png)

图 2　一次 getProperty 的调用链这七行代码依次经过 Binder、系统服务、HAL 适配层，最后才抵达 VHAL。返回 null 可能意味着属性根本没在 VHAL 属性表里，也可能是 zone 填错，还可能是权限被拒后上层做了静默处理。

### 失败意味着什么

l返回值缺失：属性未暴露、areaId 不匹配、VHAL 数据源不可用。

l状态为 STATUS_ERROR：HAL 返回了错误码，需要查 logcat 与 dumpsys。

l直接抛异常：权限不足或参数非法，属于调用方错误。

| 定位属性问题的第一原则：先确认属性在不在列表里，再谈读写。

## 二、CarProperty 到底是什么

CarProperty 不是一个单独的类，而是一套贯穿 Framework、系统服务与 HAL 的属性抽象。它把车上成百上千个信号组织成“属性 ID + 区域 + 类型 + 状态”四元组，让 App 用统一的方式访问空调、车速、车窗等完全不同的数据。

### 属性是带语义的键值对

每个属性由一个整型 propertyId 唯一标识，常量集中在 VehiclePropertyIds。属性可以有多个 areaId（区域），同一个 propertyId 在不同区域有独立的值。CarPropertyConfig 描述属性的能力边界。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_02.png)

### 图 3　分层职责：Manager、Service、HAL、VHAL用属性列表摸清能力

```
Listconfigs = mgr.getPropertyList();
for (CarPropertyConfig c : configs) {
    Log.d(TAG, "id=" + c.getPropertyId()
        + " areas=" + c.getAreaIds().size()
        + " access=" + c.getAccessType());
}
```

表 1　CarProperty 体系里的四个核心概念

| 概念 | 真实载体 | 作用 |
| --- | --- | --- |
| 属性标识 | VehiclePropertyIds | 整型常量，全局唯一 |
| 属性配置 | CarPropertyConfig | 描述区域、权限、变更模式 |
| 属性值 | CarPropertyValue | 值、时间戳、状态三元组 |
| 属性服务 | CarPropertyService | 系统服务，Binder 服务端 |

isPropertyAvailable() 只能告诉你属性当前是否可用，不能替代 getPropertyList()。后者返回 VHAL 暴露的全部属性配置，是排查“属性不存在”的权威依据。

## 三、整体架构：App 到 VHAL 的全链路

把六层串起来看， CarProperty 的通路非常清晰：App 调 Framework API，经 Binder 进入 system_server 的 CarPropertyService，再通过 VehicleHal 与 PropertyHalService 翻译，最后交给 VHAL 守护进程操作真实硬件或模拟数据源。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_03.png)

### 图 1　整体架构全景：App 到 VHAL六层各司其职

lApp：业务代码，只关心取到值。

lFramework：CarPropertyManager，类型安全与线程切换。

lBinder：ICarProperty.AIDL，跨进程边界。

l系统服务：CarPropertyService，权限与参数校验。

lHAL 适配：PropertyHalService 管语义，VehicleHal 管通道。

lVHAL：IVehicle 后端，真正的数据源。

```
ReturnVehicleHal::getProperty(
        const VehiclePropValue& req,
        IVehicle::getProperty_cb cb) {
    VehiclePropValue out;
    StatusCode st = mVehicle->getProperty(req, &out);
    cb(st, out);
    return Void();
}
```

表 2　各层所在进程与关键类

| 层 | 所在进程 | 关键类 |
| --- | --- | --- |
| App | 应用进程 | CarPropertyManager |
| Framework | 应用进程 | ICarProperty |
| 系统服务 | system_server | CarPropertyService |
| HAL 适配 | system_server | VehicleHal |
| VHAL | 独立进程 | IVehicle 实现 |

## 四、CarPropertyManager：App 侧入口

CarPropertyManager 是 App 接触属性系统的唯一入口。它通过 Car API 获取，内部持有 ICarProperty 的 Binder 代理，并维护监听器列表与回调 Handler。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_04.png)

### 图 4　CarPropertyManager 类结构四类方法覆盖全部需求

l查询：getPropertyList、getPropertyConfig、getAreaIds、isPropertyAvailable。

l读取：getProperty、getPropertyFloatValue、getPropertyIntValue。

l写入：setProperty、setPropertyFloatValue。

l订阅：registerCallback、subscribeProperty、unregisterCallback。

```
mgr.registerCallback(
        new CarPropertyManager.CarPropertyEventCallback() {
    @Override
    public void onPropertyChangeEvent(
            List events) {
        for (CarPropertyEvent e : events) {
            handle(e.getCarPropertyValue());
        }
    }
});
```

getPropertyConfig() 返回单个属性的 CarPropertyConfig，可以用 getMinValue() 与 getMaxValue() 校验写入范围。这些校验在 App 侧先行一步，能省掉一次无谓的 Binder 往返。

## 五、CarPropertyService：系统服务层

CarPropertyService 运行在 carservice 进程，是 ICarProperty.Stub 的服务端实现。它在 CarService 启动时被创建并注册为系统Binder服务，服务名是 Car.PROPERTY_SERVICE。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_05.png)

### 图 5　CarPropertyService 注册与获取注册与跨进程访问

SystemService 的 onStart() 负责把 Binder 对象发布到 ServiceManager，App 侧 getCarManager() 则通过 ICarProperty.asInterface() 拿到代理。

```
public CarPropertyService(Context context,
        PropertyHalService hal) {
    super(context);
    mHal = hal;
}
@Override public void onStart() {
    publishBinderService(
        Car.PROPERTY_SERVICE, mBinder);
}
```

所有 App 请求先在这里汇聚。服务层不光转发，还承担权限检查、稳定属性缓存与 zone 合法性校验，是整条链路的“守门人”。

## 六、VehicleHal 与 PropertyHalService

进入 HAL 适配层后，职责被一分为二：PropertyHalService 负责属性语义，VehicleHal 负责与 IVehicle 的通信通道。理解这种分工，才能看懂事件是怎么回来的。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_06.png)

### 图 6　PropertyHalService 与 VehicleHal 关系语义与通道分离

PropertyHalService 维护 propertyId 到 VehiclePropConfig 的映射，把 CarPropertyValue 翻译成 VehiclePropValue；VehicleHal 则维护客户端订阅表，并把 IVehicleCallback 收到的事件分发给上层。

```
public void subscribeProperty(
        Client client, int propertyId,
        int areaId, float rateHz) {
    mHal.subscribeProperty(client,
        propertyId, areaId, rateHz);
}
```

表 3　HAL 适配层的职责划分

| 组件 | 职责 | 不负责 |
| --- | --- | --- |
| PropertyHalService | 语义映射、单位换算 | Binder 通信 |
| VehicleHal | 连接管理、事件接收 | 属性含义解释 |
| IVehicleCallback | 上报数据与错误 | 权限判断 |

## 七、IVehicle HIDL/AIDL 接口

IVehicle 是 VHAL 的边界接口。老版本基于 HIDL（android.hardware.vehicle@2.0），新版本逐步迁移到 AIDL（android.hardware.vehicle）。两者方法语义一致，底层分别是 HwBinder 与 Binder。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_07.png)

### 图 7　IVehicle 接口方法一览七个方法撑起全部交互

```
getAllProperties() generates (
    vec configs);
getPropConfigs(vecprops)
    generates (vec);
getProperty(VehiclePropValue req)
    generates (StatusCode s, VehiclePropValue v);
setProperty(VehiclePropValue v)
    generates (StatusCode s);
subscribe(IVehicleCallback cb,
    bitmask flags)
    generates (StatusCode s);
```

配置结构里会出现 ConfigDeclaration、VehiclePropConfig 与 VehiclePropValue 等类型，它们定义在 HIDL 的 types.hal 中。getAllProperties() 返回的正是属性表，这是上层构建 CarPropertyConfig 的数据来源。

```
struct VehiclePropConfig {
    int32_t prop;
    VehiclePropertyAccess access;
    VehiclePropertyChangeMode changeMode;
    vec supportedAreas;
    float maxSampleRate;
};
```

## 八、VHAL 实现与属性配置

VHAL 是独立守护进程，典型实现位于 hardware/interfaces/vehicle/2.0/default。它维护一张属性表，把每个 propertyId 映射到真实的车载总线信号或模拟数据源。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_08.png)

### 图 8　VHAL 属性表与配置配置决定能力

属性表用 XML 或代码声明。每个条目至少包含 prop、access、changeMode 与 supportedAreas。配置错了，上层就看不到属性，或者写入被拒。

```

  HVAC_TEMPERATURE_SET
  READ_WRITE
  ON_CHANGE
  GLOBAL
 
```

构建 VHAL 时，Android.bp 或 Makefile 决定链接哪些数据源。下面是一个典型的模块声明。

| Makefile | LOCAL_PATH := $(call my-dir)include $(CLEAR_VARS)LOCAL_MODULE := vehicle@2.0-serviceLOCAL_SRC_FILES := VehicleHal.cpp main.cppLOCAL_SHARED_LIBRARIES := libhidltransportinclude $(BUILD_EXECUTABLE)

表 4　属性配置字段与影响

| 配置字段 | 取值示例 | 影响 |
| --- | --- | --- |
| access | READ_WRITE | 决定能否 setProperty |
| changeMode | ON_CHANGE | 决定上报时机 |
| maxSampleRate | 10.0 | 限制订阅频率 |

## 九、属性 ID、区域与数据类型

VehiclePropertyIds 里的常量看起来像魔法数字，其实每一位的含义都有规定。理解编码规则，才能在 dumpsys 输出里读懂十六进制的属性 ID。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_09.png)

### 图 9　属性 ID 编码规则32 位编码规则

```
constexpr int32_t makeId(
        int group, int area,
        int type, int id) {
    return (group << 28) | (area << 24)
        | (type << 20) | id;
}
```

group 区分系统属性与供应商属性，area 指向区域类型，type 是车辆类型，低 20 位是唯一编号。VehiclePropertyGroup、VehicleArea、VehicleType 三者各占 4 位。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_10.png)

### 图 10　zone 区域与数据类型areaId 与数据类型

VehicleArea 定义区域类型：GLOBAL、WINDOW、SEAT、DOOR、MIRROR 等。areaId 由区域类型与索引组合而成。数据类型则常见 int32、float、string 与数组。HVAC_TEMPERATURE_SET 是 float，VEHICLE_SPEED 与 PERF_VEHICLE_SPEED 也是 float。

表 5　常见属性的类型与区域

| 属性 | 类型 | 典型 area |
| --- | --- | --- |
| HVAC_TEMPERATURE_SET | float | SEAT 主驾 |
| PERF_VEHICLE_SPEED | float | GLOBAL |
| INFO_VIN | string | GLOBAL |

## 十、同步读写与异步订阅

读取属性有两条路：同步 getProperty 与异步订阅。前者简单，适合一次性取值；后者高效，适合持续变化的信号。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_11.png)

### 图 11　同步 get 与 async 查询流程什么时候用哪种

```
Float t = mgr.getPropertyFloatValue(
        VehiclePropertyIds.HVAC_TEMPERATURE_SET,
        VehicleAreaType.VEHICLE_AREA_TYPE_GLOBAL);
mgr.subscribeProperty(Float.class,
        VehiclePropertyIds.PERF_VEHICLE_SPEED,
        VehicleAreaType.VEHICLE_AREA_TYPE_GLOBAL,
        10.0f);
```

同步读取会阻塞调用线程直到 Binder 返回，因此不要在主线程高频调用。subscribeProperty 把采样率作为 rateHz 传给 VHAL，由后者控制上报节奏；不需要时用 unsubscribeProperty 及时取消。

表 6　同步与异步的取舍

| 方式 | API | 适用场景 |
| --- | --- | --- |
| 同步 | getProperty | 一次性读取、配置查询 |
| 异步 | subscribeProperty | 连续变化信号 |

## 十一、变更监听：onPropertyChange 回调

订阅之后，数据不会主动“跳”进变量，而是通过回调送达。注册监听器与订阅属性是两步操作，顺序错了会漏掉首批事件。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_12.png)

### 图 12　订阅 setOnChangeListener 时序事件如何抵达 App

VHAL 调用 onPropertyEvent，经 IVehicleCallback 回传；VehicleHal 转成通用事件，PropertyHalService 映射成 CarPropertyValue，CarPropertyService 按订阅表筛选客户端，最后 App 收到 onPropertyChangeEvent。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_13.png)

### 图 13　onPropertyChange 回调传递回调中的事件分类

```
@Override
public void onPropertyChangeEvent(
        List events) {
    for (CarPropertyEvent e : events) {
        if (e.getEventType() ==
            CarPropertyEvent.EVENT_TYPE_CHANGED) {
            CarPropertyValue v =
                e.getCarPropertyValue();
            Log.d(TAG, "ts=" + v.getTimestamp());
        }
    }
}
```

## 十二、权限、稳定属性与 zone 访问

属性是敏感资源，车速、位置、空调控制都需要签名权限。权限校验发生在 CarPropertyService，App 侧无法绕过。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_14.png)

### 图 14　权限检查流程Manifest 声明签名权限

```
         <uses-permission< span>          </uses-permission<>
    android:name="android.car.permission.CAR_SPEED" />
         <uses-permission< span>          </uses-permission<>
    android:name="android.car.permission.CAR_HVAC" />
```

除了权限，还要用 getAreaIds() 确认目标 zone 是否存在。把 GLOBAL 属性写到 SEAT 区域，或反过来，都会得到参数错误。

稳定属性（Stable Properties）是另一层机制：VHAL 标记某些属性为稳定后，CarService 会缓存最后一次已知值，即使 VHAL 重启也能恢复状态。这类属性通常是配置类信号，而不是高频传感器数据。

## 十三、滤波、采样率与订阅策略

高频属性如果毫无节制地上报，会拖垮 Binder 与 App 主线程。采样率与滤波主要在 VHAL 完成，上层只负责按需订阅。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_15.png)

### 图 15　采样率与滤波策略采样率与变更模式

```
mgr.subscribeProperty(Float.class, propId,
        areaId, 20.0f);
CarPropertyConfig cfg =
        mgr.getPropertyConfig(propId);
float max = cfg.getMaxSampleRate(areaId);
```

lCHANGE_MODE_STATIC：配置类属性，很少变化。

lCHANGE_MODE_ON_CHANGE：值变化才上报，适合开关与设定。

lCHANGE_MODE_CONTINUOUS：按采样率周期上报，适合车速与转速。

VHAL 侧常做去抖与平滑滤波，上层则按 getTimestamp() 做二次去重。rateHz 不要盲目调高：它受 maxSampleRate 限制，过高只会增加负载。

## 十四、错误码与异常传播

错误从 VHAL 出发，经过 IVehicle、VehicleHal、CarPropertyService 的层层翻译，最终在 App 端表现为异常或属性状态。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_16.png)

### 图 16　错误码传播链路状态码到 Java 异常的映射

```
switch (status) {
  case StatusCode::OK:
    break;
  case StatusCode::TRY_AGAIN:
    retry(); break;
  case StatusCode::INVALID_ARG:
    return -EINVAL;
  case StatusCode::ACCESS_DENIED:
    return -EACCES;
  default:
    break;
}
```

表 7　状态码与上层异常对应

| VHAL 状态码 | 上层表现 |
| --- | --- |
| OK | 正常返回 CarPropertyValue |
| TRY_AGAIN | 短暂重试 |
| INVALID_ARG | IllegalArgumentException |
| ACCESS_DENIED | SecurityException |

如果 status 不是 STATUS_AVAILABLE，要区分 STATUS_UNAVAILABLE 与 STATUS_ERROR：前者是数据源暂时离线，后者是明确的错误。调用方还可能收到 CarInternalErrorException，表示服务内部出错。

## 十五、调试：dumpsys 与日志链

当读取失败时，最有效的手段是 dumpsys 与 logcat 组合。前者看静态配置与运行状态，后者看动态时序。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_17.png)

### 图 17　dumpsys car 输出结构第一现场：dumpsys car_service

```
adb shell dumpsys car_service | grep -i PropertyHalService
adb shell dumpsys car_service | grep -A 20 VehicleHal
adb logcat -s CarPropertyService:* VehicleHal:*
adb logcat -s PropertyHalService:* IVehicle:*
```

重点看三块：PropertyHalService 的属性配置、VehicleHal 的连接状态与最后一次已知值、Watchdog 报告的监控客户端。CarService 的 Watchdog 会监控 HAL 客户端的健康度。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_18.png)

### 图 20　调试日志链跨层追踪一次请求

按时间顺序串联 CarPropertyManager、CarPropertyService、PropertyHalService、VehicleHal 四个标签的日志，就能还原一次请求在各层的耗时。需要更精细的时序时用 Perfetto 抓取 Binder 与 HAL 的 trace；现场取证则用 bugreport 打包全部信息。

| 先看配置在不在，再看连接是否正常，最后看值是否正确——顺序不要乱。

## 十六、真实场景：空调与车速属性

用两个最常见的属性收尾：空调温度是典型的 ON_CHANGE 读写属性，车速是典型的 CONTINUOUS 订阅属性。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_19.png)

### 图 18　空调属性读写实例空调温度读写

```
int area = VehicleAreaType.VEHICLE_AREA_TYPE_GLOBAL;
mgr.setProperty(Float.class,
        VehiclePropertyIds.HVAC_TEMPERATURE_SET,
        area, 22.5f);
float cur = mgr.getPropertyFloatValue(
        VehiclePropertyIds.HVAC_TEMPERATURE_SET, area);
```

写入走 setProperty，读取走 getPropertyFloatValue。空调设定值变化后，VHAL 通过 onPropertyChange 把新值推回 App，形成闭环。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_20.png)

### 图 19　车速属性订阅实例车速订阅的 Kotlin 写法

```
val cb = object : CarPropertyManager
        .CarPropertyEventCallback() {
    override fun onPropertyChangeEvent(
        events: MutableList) {
        events.forEach { handleSpeed(it) }
    }
}
mgr.registerCallback(cb)
mgr.subscribeProperty(
    Float::class.java, SPEED_PROP, AREA, 10.0f)
```

每 100 毫秒收到一次车速回调，足够支撑驾驶状态判断，又不会压垮系统。

## 十七、总结：把数据通路刻进脑子里

回看开头那次读取失败，现在可以给出一套完整的排查顺序：属性在不在配置里、权限与 zone 是否正确、Binder 与 HAL 连接是否正常、VHAL 数据源是否就绪。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_21.png)

### 图 21　常见故障定位树六步闭环记忆法

l配置：VHAL 用 getPropConfigs 暴露属性表。

l查询：App 用 getPropertyList 与 getPropertyConfig 摸清能力。

l读取：getProperty 同步取值，检查 CarPropertyValue 的状态。

l订阅：subscribeProperty 指定 areaId 与 rateHz。

l上报：onPropertyChange 把变化送回 App。

l回写：setProperty 完成控制闭环。

![](VehicleHAL6：从零拆解_CarProperty：App_到_VHAL_的数据通路_img_22.png)

### 图 22　属性数据流闭环现场验证三板斧

```
adb shell dumpsys car_service | grep -i CarProperty
adb logcat -s VehicleHal:* | grep -i error
adb shell dumpsys car_service --hal
```

CarProperty 的复杂度不在 API 数量，而在它跨越的进程边界。把 CarPropertyManager、CarPropertyService、VehicleHal、PropertyHalService 与 IVehicle 这条链路刻进脑子，再遇到属性问题就能逐层对号入座，而不是盲目试错。

| 记住：属性系统是配置、读取、订阅、上报、回写构成的闭环，任何异常都能落在某一环上。