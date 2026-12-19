https://mp.weixin.qq.com/s/IsuFM4qk--uuL5sZhnHJBg

> **导读**：订阅空调温度，回调里 `getValue()` 总能读到一个浮点数——即使空调控制器已经离线；用公开常量去解码属性 ID 的区域位，会发现座椅是 5 而不是 3。本篇讲清车属性的数据模型：属性 ID 的四个位段、区域 ID 的组合规则，以及 `CarPropertyValue`、`CarPropertyConfig`、`AreaIdConfig` 的用法与陷阱。

> 本文基于 Android 16 QPR2（android-16.0.0\_r4，VHAL V4）源码。car-lib 类位于 `packages/services/Car/car-lib/src/android/car/`，VHAL 属性定义位于 `hardware/interfaces/automotive/vehicle/aidl_property/`；API 可见性依据 `car-lib/api/current.txt` 与 `system-current.txt`，行号均以该 tag 为准。

***

订阅主驾设定温度，应用在回调中收到的是一个 `CarPropertyValue<Float>`。直接调用 `getValue()` 取出 22.0，大多数时候没有问题；但当空调控制器暂时离线时，回调中的 `getValue()` 返回的仍是一个浮点数，只是这个数已经没有意义。再比如，想把 `HVAC_TEMPERATURE_SET` 的属性 ID 解码出区域类型，按公开常量 `VehicleAreaType.VEHICLE_AREA_TYPE_SEAT = 3` 去比对，会发现 ID 里对应的位是 5，两者对不上。

这些问题都出在对车属性数据模型的理解上。上一篇解决了"如何获得 `CarPropertyManager`"，本篇在调用它的读写和订阅接口之前，先把它传递的数据结构讲清楚：属性 ID 如何编码，区域 ID 如何组合，`CarPropertyValue`、`CarPropertyConfig`、`AreaIdConfig` 三个类各自有哪些 API、分别在什么场景下使用。

***

## 一、数据模型全景

车属性模型由四个概念组成：

- **属性 ID（propertyId）**：是哪个信号。`int`，公开常量定义在 `VehiclePropertyIds`

- **区域 ID（areaId）**：信号在车上的哪个位置。`int`，由 `VehicleAreaSeat`、`VehicleAreaWheel` 等常量按位组合

- **属性值**：这个信号现在是多少、是否可用。`CarPropertyValue<T>`

- **属性配置**：这辆车是否支持这个信号、支持哪些区域、能否读写、如何变化。`CarPropertyConfig<T>`，以及每个区域一份的 `AreaIdConfig<T>`

四者的关系如下：

![](assets/image_043_ae36b1cc81a5.jpg)

一个属性有一份 `CarPropertyConfig`，其中每个支持的区域对应一份 `AreaIdConfig`；读取或订阅时，每个 `[propertyId, areaId]` 组合对应一个 `CarPropertyValue`。配置描述"能做什么"，值描述"现在是什么"。

***

## 二、属性 ID：VehiclePropertyIds

### 2.1 四段编码

属性 ID 是一个 32 位整数，由四个位段组成。以空调设定温度 `HVAC_TEMPERATURE_SET` 为例，它在 VHAL 中的定义是（`VehicleProperty.aidl:1425-1426`）：

```
HVAC_TEMPERATURE_SET = 0x0503 + 0x10000000 + 0x05000000 + 0x00600000// VehiclePropertyGroup:SYSTEM, VehicleArea:SEAT, VehiclePropertyType:FLOAT
```

![](assets/image_044_3ab53c8ffb98.jpg)

- **属性组（bit 28–31）**，掩码 `0xF0000000`：`0x1` 系统属性（SYSTEM）、`0x2` 厂商属性（VENDOR）、`0x3` 向后移植属性（BACKPORTED）。本例为 `0x1`，系统属性

- **区域类型（bit 24–27）**，掩码 `0x0F000000`：`0x1` GLOBAL、`0x3` WINDOW、`0x4` MIRROR、`0x5` SEAT、`0x6` DOOR、`0x7` WHEEL、`0x8` VENDOR。本例为 `0x5`，按座椅区分

- **值类型（bit 16–23）**，掩码 `0x00FF0000`：见下表。本例为 `0x60`，浮点数

- **序号（bit 0–15）**，掩码 `0x0000FFFF`：组内编号。本例为 `0x0503`

合在一起就是 `0x15600503`，也就是 car-lib 中的公开常量 `VehiclePropertyIds.HVAC_TEMPERATURE_SET = 358614275`（`VehiclePropertyIds.java:2058`）。值类型位段的取值（`VehiclePropertyType.java:31-41`）：

值类型

编码

Java 类型

`STRING`

`0x00100000`

`String`

`BOOLEAN`

`0x00200000`

`Boolean`

`INT32`

`0x00400000`

`Integer`

`INT32_VEC`

`0x00410000`

`Integer[]`

`INT64`

`0x00500000`

`Long`

`INT64_VEC`

`0x00510000`

`Long[]`

`FLOAT`

`0x00600000`

`Float`

`FLOAT_VEC`

`0x00610000`

`Float[]`

`BYTES`

`0x00700000`

`byte[]`

`MIXED`

`0x00E00000`

`Object[]`

再看三个例子：

属性

十六进制

解码

`INFO_VIN`

`0x11100100`

系统属性、全局、字符串

`PERF_VEHICLE_SPEED`

`0x11600207`

系统属性、全局、浮点数

`TIRE_PRESSURE`

`0x17600309`

系统属性、按车轮区分、浮点数

日志中只打印了一个十六进制数时，按这张表就能判断它是系统属性还是厂商属性、按什么区域寻址、值是什么类型。需要把 ID 转成可读名称时，使用 `VehiclePropertyIds.toString(int)`：已定义的属性返回常量名，未定义的（例如厂商属性）返回十六进制字符串（`VehiclePropertyIds.java:8400-8402`）。

### 2.2 两套区域类型编码

`CarPropertyConfig.getAreaType()` 返回的是公开常量 `VehicleAreaType`，它的取值与属性 ID 中区域类型位段的取值**不是同一套编码**：

区域类型

ID 中的编码

VehicleAreaType

GLOBAL

`0x1`

`GLOBAL = 0`

WINDOW

`0x3`

`WINDOW = 2`

SEAT

`0x5`

`SEAT = 3`

DOOR

`0x6`

`DOOR = 4`

MIRROR

`0x4`

`MIRROR = 5`

WHEEL

`0x7`

`WHEEL = 6`

VENDOR

`0x8`

`VENDOR = 7`

（flag）

属性 ID 中的编码沿用 VHAL 接口的定义（car-lib 内部的 `CarPropertyHelper.java:46-59` 注释写明 "same values as defined in VHAL interface"）；`VehicleAreaType` 则是 car-lib 对应用暴露的另一套枚举。**判断一个属性按什么区域寻址，应当使用 `CarPropertyConfig.getAreaType()`，而不是用 `VehicleAreaType` 的值去解码属性 ID。**

### 2.3 公开与非公开的属性

`VehiclePropertyIds` 中进入公开 SDK 的常量有 250 个（依据 `current.txt`），其余为 `@SystemApi` 或 `@hide`。常量是否公开，与应用能否访问该属性是两回事：访问一个属性，还需要持有它要求的读或写权限，例如空调设定温度要求 `android.car.permission.CONTROL_CAR_CLIMATE`，属于 signature|privileged 级别。厂商属性（属性组为 `0x2`）没有公开常量，只能由系统应用按数值访问，默认权限为 `PERMISSION_VENDOR_EXTENSION`。

**属性 ID 用四个位段编码了属性组、区域类型、值类型和序号；其中区域类型位段与公开枚举 `VehicleAreaType` 是两套不同的编码。**

***

## 三、区域 ID：按位组合的位置

### 3.1 区域常量

不同区域类型的属性，用不同的常量类表示具体位置：

- **GLOBAL**：区域 ID 固定为 0

- **SEAT**：`VehicleAreaSeat`（公开）。`SEAT_ROW_1_LEFT = 0x1`、`SEAT_ROW_1_CENTER = 0x2`、`SEAT_ROW_1_RIGHT = 0x4`、`SEAT_ROW_2_LEFT = 0x10` …

- **WHEEL**：`VehicleAreaWheel`（公开）。`WHEEL_LEFT_FRONT = 0x1`、`WHEEL_RIGHT_FRONT = 0x2`、`WHEEL_LEFT_REAR = 0x4`、`WHEEL_RIGHT_REAR = 0x8`

- **WINDOW**：`VehicleAreaWindow`（SystemApi）。`WINDOW_FRONT_WINDSHIELD = 0x1`、`WINDOW_ROW_1_LEFT = 0x10` …

- **DOOR**：`VehicleAreaDoor`（SystemApi）。`DOOR_ROW_1_LEFT = 0x1`、`DOOR_HOOD = 0x10000000`、`DOOR_REAR = 0x20000000` …

- **MIRROR**：`VehicleAreaMirror`（SystemApi）。`MIRROR_DRIVER_LEFT = 0x1`、`MIRROR_DRIVER_RIGHT = 0x2`、`MIRROR_DRIVER_CENTER = 0x4`

每个常量占一个独立的比特位，这是区域 ID 可以按位组合的前提。

### 3.2 组合规则

一个区域 ID 可以由同一类型的多个区域按位"或"组合而成。`CarPropertyConfig.getAreaIds()` 的注释给出了四条规则（`CarPropertyConfig.java:300-323`）：

1. 一个属性映射到一组区域 ID，每个区域 ID 表示属性值变化时会受影响的范围；

2. 一个区域只能属于一个区域 ID，不会同时出现在两个区域 ID 中；

3. 区域 ID 中任意一个区域的值发生变化，其余区域会同时变化；

4. 不同区域 ID 之间的值可以独立控制。

此外，不同区域类型不能混在同一个区域 ID 中，例如车轮区域不能和座椅区域组合；全局属性只有一个区域 ID，值为 0。

这套规则直接对应车辆的实际硬件。AOSP 参考实现的配置中有三种典型情况（`DefaultProperties.json`，常量定义见 `PropertyUtils.h:97-101`）：

- \*\*`HVAC_TEMPERATURE_SET`\*\*：`SEAT_1_LEFT`、`SEAT_1_RIGHT`、`SEAT_2_LEFT`、`SEAT_2_RIGHT`、`SEAT_2_CENTER` 各自独立。五个座位的温度可以分别设定

- \*\*`HVAC_MAX_DEFROST_ON`\*\*：`HVAC_FRONT_ROW` = `SEAT_1_LEFT \。SEAT_1_RIGHT` = `0x05`\
  `HVAC_REAR_ROW` = \`SEAT\_2\_LEFT \\

- \*\*`HVAC_DUAL_ON`\*\*：`HVAC_ALL` = 全部座位组合。全车只有一个"双温区联动"开关

读写 `HVAC_MAX_DEFROST_ON` 时，必须传入 `0x05` 或 `0x70` 这样的组合值；单独传 `SEAT_ROW_1_LEFT` 会被视为不支持的区域。已知一个具体位置、需要找到它所属的区域 ID 时，可以使用 `CarPropertyManager.getAreaId(int propertyId, int area)`：全局属性返回 0，其他属性返回配置中包含该位置的区域 ID；属性不支持、调用方缺少权限或找不到对应区域时，抛出 `IllegalArgumentException`（`CarPropertyManager.java:2196` 起）。

**区域 ID 是同一区域类型下若干位置的按位组合，组合方式反映了车辆硬件上哪些位置被一起控制；读写时必须使用配置中列出的区域 ID 原值。**

***

## 四、CarPropertyValue：属性值

`CarPropertyValue<T>`（`android.car.hardware.CarPropertyValue`）是读取结果和订阅事件的载体。

### 4.1 API

- `int getPropertyId()`（公开）：属性 ID

- `int getAreaId()`（公开）：区域 ID

- `int getPropertyStatus()`（公开，flag `car_property_value_property_status`）：属性状态，见 4.2

- `int getStatus()`（公开，**已废弃**）：旧的状态接口，使用 `getPropertyStatus()` 替代

- `long getTimestamp()`（公开）：时间戳，单位纳秒，与 `SystemClock.elapsedRealtimeNanos()` 使用同一时基

- `@NonNull T getValue()`（公开）：属性值，仅当状态为 `STATUS_AVAILABLE` 时有意义

- `int getPropertyVendorStatus()`（SystemApi，flag `car_property_status_detailed_not_available`）：厂商自定义的状态码

- `boolean isPropertyIdSimulationPropId()`（SystemApi，flag `car_property_simulation`）：是否为模拟注入的属性值

- `CarPropertyValue.Builder<T>`（TestApi）：仅供测试构造

`CarPropertyValue` 的构造函数全部是 `@hide`，应用不需要也无法直接构造它：写入属性时，`setProperty()` 接收的是原始值，car-lib 在内部完成封装。

### 4.2 属性状态

`getPropertyStatus()` 的返回值有以下几种（`CarPropertyValue.java:103-164`）：

- `STATUS_AVAILABLE`（0）：可用，`getValue()` 有效

- `STATUS_UNAVAILABLE` / `STATUS_NOT_AVAILABLE_GENERAL`（1）：暂时不可用，未说明原因

- `STATUS_ERROR`（2）：出错

- `STATUS_NOT_AVAILABLE_DISABLED`（3）：功能被关闭

- `STATUS_NOT_AVAILABLE_SPEED_LOW`（4）：车速过低，功能不可用

- `STATUS_NOT_AVAILABLE_SPEED_HIGH`（5）：车速过高，功能不可用

- `STATUS_NOT_AVAILABLE_POOR_VISIBILITY`（6）：能见度差，功能不可用

- `STATUS_NOT_AVAILABLE_SAFETY`（7）：出于安全原因不可用

- `STATUS_NOT_AVAILABLE_SUBSYSTEM_NOT_CONNECTED`（8）：对应的子系统未连接

值为 3 到 8 的细分状态，源码注释标注为"Since Android 25Q4"，并由 aconfig flag `car_property_status_detailed_not_available` 控制；与 `STATUS_UNAVAILABLE` 同值的 `STATUS_NOT_AVAILABLE_GENERAL` 也受该 flag 控制。它们主要用于驾驶辅助类属性，例如车速过低时某项功能不可用，应用可以据此给用户具体提示，而不是笼统地显示"不可用"。

`getValue()` 的注释明确要求：**只有在 `getPropertyStatus()` 为 `STATUS_AVAILABLE` 时才使用 `getValue()`，否则返回的值没有意义**（`CarPropertyValue.java:553-563`）。由于 `getValue()` 被标注为 `@NonNull`，状态不可用时它依然会返回一个对象，调用方如果不检查状态，就会把一个无效值当作真实数据显示出来。开篇提到的"空调控制器离线时仍然读到一个浮点数"，就是这种情况。

需要检查状态的主要场景是订阅：属性事件中的值随时可能处于不可用状态。对同步读取而言，targetSdk 为 34 及以上的应用，状态不可用时 `getProperty()` 会直接抛出异常，不会返回这样的值；更早的应用则仍可能读到状态为不可用的值。同步读取的完整行为，在读写 API 篇中展开。

```
@Overridepublic void onChangeEvent(CarPropertyValue value) {    if (value.getPropertyStatus() == CarPropertyValue.STATUS_AVAILABLE) {        showTemperature((Float) value.getValue());    } else {        showUnavailable(value.getPropertyStatus());    }}
```

时间戳的注释还要求：同一属性的时间戳单调递增，并与定位、传感器等其他信号的时间同步，误差最好在 1 毫秒以内（`CarPropertyValue.java:540-547`）。需要把车辆信号与定位、传感器数据对齐时，应使用这个时间戳，而不是应用收到事件的时间。

**`CarPropertyValue` 携带属性 ID、区域 ID、状态、时间戳和值；值只有在状态为可用时才有意义，读取前必须先检查状态。**

***

## 五、CarPropertyConfig：属性配置

`CarPropertyConfig<T>`（`android.car.hardware.CarPropertyConfig`）描述一个属性在这辆车上的能力。同一个属性，在不同车型上的配置可以完全不同。

### 5.1 API

- `int getPropertyId()`：属性 ID

- `Class<T> getPropertyType()`：值的 Java 类型，与属性 ID 中的值类型位段对应，见 2.1

- `int getAreaType()`：区域类型，取值为 `VehicleAreaType` 常量

- `boolean isGlobalProperty()`：是否为全局属性

- `int[] getAreaIds()`：支持的全部区域 ID

- `AreaIdConfig<T> getAreaIdConfig(int areaId)`：指定区域的配置；该区域不受支持时抛出 `IllegalArgumentException`

- `List<AreaIdConfig<T>> getAreaIdConfigs()`：全部区域的配置

- `int getAccess()`：属性整体的读写方式

- `int getChangeMode()`：值的变化方式

- `float getMinSampleRate()` / `getMaxSampleRate()`：采样率范围，单位 Hz，只对连续变化的属性有意义，其他属性返回 0

- `List<Integer> getConfigArray()`：属性专属的附加配置，含义因属性而异

- `T getMinValue()` / `getMaxValue()` 及带 `areaId` 的重载：**已废弃**，使用 `AreaIdConfig` 与 supported value 系列接口替代

另有两个 SystemApi：`isPropertyIdSimulationPropId()`（flag 控制）和已废弃的 `newBuilder(...)`。

### 5.2 读写方式与变化方式

读写方式（`getAccess()`）：

常量

值

`VEHICLE_PROPERTY_ACCESS_NONE`

0

`VEHICLE_PROPERTY_ACCESS_READ`

1

`VEHICLE_PROPERTY_ACCESS_WRITE`

2

`VEHICLE_PROPERTY_ACCESS_READ_WRITE`

3

VHAL 属性定义中，`HVAC_TEMPERATURE_SET` 同时列出了 `READ_WRITE` 和 `READ` 两种访问方式，注释说明 OEM 可以选择只实现为只读（`VehicleProperty.aidl:1416-1423`）。因此，同样是这个属性，在某些车型上可能无法写入，应用在提供"调节温度"按钮之前，应先检查它的读写方式。

变化方式（`getChangeMode()`）决定了订阅时的行为：

- `VEHICLE_PROPERTY_CHANGE_MODE_STATIC`（0）：静态值，例如 VIN、车辆尺寸。无需订阅，读取一次即可

- `VEHICLE_PROPERTY_CHANGE_MODE_ONCHANGE`（1）：值变化时上报，例如空调设定温度、档位。订阅时采样率参数不起作用

- `VEHICLE_PROPERTY_CHANGE_MODE_CONTINUOUS`（2）：连续变化的值，例如车速。订阅时按采样率上报，采样率须在 `getMinSampleRate()` 到 `getMaxSampleRate()` 之间

订阅接口如何使用采样率，留到订阅篇展开。

### 5.3 configArray

`getConfigArray()` 返回的整数列表没有统一的格式，每个属性在 VHAL 定义中单独规定其含义。以 `HVAC_TEMPERATURE_SET` 为例，它的 configArray 描述了摄氏度和华氏度两套可设温度范围以及换算关系（`VehicleProperty.aidl:1365-1379`）：

下标

含义

0 / 1 / 2

摄氏度的下限、上限、步长，均乘以 10

3 / 4 / 5

华氏度的下限、上限、步长，均乘以 10

例如车辆支持摄氏 16.0 到 28.0 度、步长 0.5 度，华氏 60.5 到 84.5 度、步长 1 度，configArray 就是 `{160, 280, 5, 605, 845, 10}`。空调应用可以据此生成温度选择器的刻度，并在摄氏与华氏之间换算。使用某个属性的 configArray 之前，需要查阅它在 `VehicleProperty.aidl` 中的定义。

***

## 六、AreaIdConfig：区域配置

`AreaIdConfig<T>`（`android.car.hardware.property.AreaIdConfig`）是 `CarPropertyConfig` 中每个区域的配置。

- `int getAreaId()`（公开）：区域 ID

- `int getAccess()`（公开，flag `area_id_config_access`）：该区域的读写方式，取值同 `CarPropertyConfig` 的访问常量

- `boolean isVariableUpdateRateSupported()`（公开，flag `variable_update_rate`）：该区域是否支持"值变化才上报"（VUR）

- `boolean hasMinSupportedValue()` / `hasMaxSupportedValue()` / `hasSupportedValuesList()`（公开，flag `car_property_supported_value`）：该区域是否提供动态的最小值、最大值和可选值列表

- `T getMinValue()` / `T getMaxValue()` / `List<T> getSupportedEnumValues()`（公开，**已废弃**）：静态的取值范围，被 supported value 系列接口取代

有三点需要说明：

- **读写方式可以按区域不同。**`CarPropertyConfig.getAccess()` 描述属性整体，`AreaIdConfig.getAccess()` 描述单个区域。车辆可以把同一属性的某些区域配置为只读、其余区域可写，这种差异只有在区域配置中才能体现。

- **VUR 能否开启由车辆按区域声明。** 返回 `false` 时，该区域始终关闭 VUR；返回 `true` 时，由订阅方决定是否开启。订阅篇会展开这一点。

- **取值范围从静态变为动态。** 早期的 `getMinValue()` / `getMaxValue()` 只能表达启动时确定的固定范围；Android 16 引入的 supported value 系列接口，允许车辆在运行时更新取值范围，并通知关心它的客户端。`AreaIdConfig` 中的三个 `has*` 方法只说明"是否提供"，具体的值要通过 `CarPropertyManager.getMinMaxSupportedValue()`、`getSupportedValuesList()` 查询，这部分在 VHAL 接口篇中，结合 VHAL 侧的契约一并展开。

***

## 七、获取配置的入口

应用通过 `CarPropertyManager` 获取属性配置：

- `List<CarPropertyConfig> getPropertyList()`：返回全部可访问属性的配置；调用方没有读写权限的属性不会出现在列表中，即使车辆支持

- `List<CarPropertyConfig> getPropertyList(ArraySet<Integer> propertyIds)`：只查询指定的属性

- `CarPropertyConfig<?> getCarPropertyConfig(int propertyId)`：查询单个属性；**车辆不支持该属性，或调用方缺少权限时，返回 null**（`CarPropertyManager.java:2143-2152`）

- `int getAreaId(int propertyId, int area)`：由具体位置查找所属的区域 ID，见 3.2

把本篇的内容合在一起，一个空调应用在显示主驾温度调节控件之前，可以这样检查车辆能力：

```
CarPropertyConfig<?> config =        carPropertyManager.getCarPropertyConfig(VehiclePropertyIds.HVAC_TEMPERATURE_SET);if (config == null) {    return; // 车辆不支持，或缺少 CONTROL_CAR_CLIMATE 权限}// 1. 找到主驾所在的区域 ID（可能是单独的主驾，也可能与其他座位组合）int driverAreaId = carPropertyManager.getAreaId(        VehiclePropertyIds.HVAC_TEMPERATURE_SET, VehicleAreaSeat.SEAT_ROW_1_LEFT);// 2. 检查该区域能否写入AreaIdConfig<?> areaConfig = config.getAreaIdConfig(driverAreaId);boolean writable = (areaConfig.getAccess() & CarPropertyConfig.VEHICLE_PROPERTY_ACCESS_WRITE) != 0;// 3. 读取温度刻度：{摄氏下限, 上限, 步长, 华氏下限, 上限, 步长} × 10List<Integer> scale = config.getConfigArray();
```

这里用按位与判断写权限，是因为 `READ_WRITE`（3）同时包含了 `WRITE`（2）的位。

***

## 结语：数据模型检查清单

- **解码属性 ID**：按四个位段拆解；区域类型以 `CarPropertyConfig.getAreaType()` 为准，不用 `VehicleAreaType` 的值解码 ID

- **打印属性 ID**：使用 `VehiclePropertyIds.toString()`

- **选择区域 ID**：使用 `getAreaIds()` 中的原值，或用 `getAreaId(propertyId, area)` 查找，不自行拼接

- **读取属性值**：先检查 `getPropertyStatus()`，为 `STATUS_AVAILABLE` 时再用 `getValue()`

- **对齐时间**：使用 `getTimestamp()`，它与 `SystemClock.elapsedRealtimeNanos()` 同一时基

- **判断能否写入**：检查区域级的 `AreaIdConfig.getAccess()`，同一属性在不同车型上可能只读

- **判断订阅方式**：看 `getChangeMode()`：静态属性读一次即可，连续属性才需要设置采样率

- **使用附加配置**：`getConfigArray()` 的含义以 `VehicleProperty.aidl` 中该属性的定义为准

- **取值范围**：不再使用已废弃的 `getMinValue()` / `getMaxValue()`，改用 supported value 系列接口

有了这套数据模型，就可以调用 `CarPropertyManager` 的读写接口了。后续篇目将从同步与异步的读写 API 开始。

***

## 参考资料

- Property configurations：属性配置、区域类型与区域 ID

- System properties：系统属性定义位置

- Special properties：厂商属性与权限

- CarPropertyValue、CarPropertyConfig、AreaIdConfig、VehiclePropertyIds：公开 API 说明

- AOSP 源码（`android-16.0.0_r4`）：car-lib/src/android/car/hardware、VehicleProperty.aidl、DefaultProperties.json

***

如果觉得有帮助，欢迎点赞、在看、转发三连。

***

**系列导航**：《车载 Android 车控软件栈》从 CarService 全景出发，沿应用 → car-lib → CarService → VHAL 这条链路逐层拆解 Android Automotive 的车控框架；另一个系列《车载 Camera 软件栈》讲应用层如何获取摄像头画面。公众号点「合集」看全部。
