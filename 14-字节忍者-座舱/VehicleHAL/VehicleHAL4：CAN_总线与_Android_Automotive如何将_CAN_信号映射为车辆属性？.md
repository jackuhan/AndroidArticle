原文地址：http://mp.weixin.qq.com/s?__biz=MzkwODYyNzk1NQ==&mid=2247493870&idx=1&sn=b279397a9e8a72073fd58a58c8c9bc28&chksm=c14e5f3cbbb8ea35c7fc79d1a32a4248dc5daf9c83551e86d5ffe9edf9ced9952e80439cce9d

# VehicleHAL4：CAN 总线与 Android Automotive如何将 CAN 信号映射为车辆属性？

公众号：字节忍者 | 作者：字节忍者 | 发布时间：2026-11-24 07:00

![封面图](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_25.jpg)


在 Android Automotive OS（AAOS）车载系统中，仪表盘需要显示车速，空调界面需要控制温度，车辆设置需要获取车门、车窗和挡位状态。但这些数据最初并不是 Android 定义的 VehicleProperty，而是来自车辆内部的 CAN 总线。

例如，某个 ECU 通过 CAN 报文发送车辆速度：

| CAN · 一帧原始报文 | CAN ID: 0x100   DLC: 8      DATA:   00 00 58 02 00 00 00 00

Android 应用并不认识这个 CAN ID，也不知道第几个字节代表车速，更不知道原始数值应该乘以多少比例系数。它只认识：

| Java · 应用侧标准属性 | VehiclePropertyIds.PERF_VEHICLE_SPEED

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_01.png)

图 1　一条 CAN 报文与一个车辆属性之间的鸿沟

那么，中间究竟发生了什么？CAN 报文如何解析？如何转换成标准车辆属性？如何通过 VHAL 上报给 CarService，最终让 Android 应用获取数据？这就是本文要解决的问题。

| 一、CAN 总线与 VehicleProperty 的关系 | 概念边界   CAN 是车辆内部的通信协议，VehicleProperty 是 Android 定义的车辆数据抽象。两者并不是同一个层面的技术。

CAN 主要负责 ECU 之间的数据交换，而 VehicleProperty 负责将这些底层数据转换成 Android 可以统一访问的属性（见图 2）。

| 车速传感器 → 控制单元 | BMS → 整车控制器 | 空调控制器 ← 温度 / 风量 | 车身控制器 → 车门 / 车窗

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_02.png)

图 2　CAN 是通信协议，VehicleProperty 是数据抽象

整体分层架构见图 3：VHAL 之下还有车厂实现的 Vendor CAN Adapter 与 CAN Driver / SocketCAN。

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_03.png)

图 3　从 Android 应用到 CAN 总线的完整分层

需要注意，AOSP 并没有规定所有车型必须使用某一种 CAN 驱动，也没有提供一个通用的 CAN 报文解析框架。Android 定义的是 VHAL 接口和车辆属性语义，真正与 CAN 总线交互的部分属于车厂或 Tier 1 的硬件适配实现。

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_04.png)

图 4　AOSP 定义什么，车厂实现什么

Android 官方参考实现也采用了分层设计：上层 DefaultVehicleHal 实现通用 VHAL 逻辑，下层 IVehicleHardware 负责具体硬件适配。这个边界把订阅、配置、分发与车型协议解析彻底解耦。

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_05.png)

图 5　DefaultVehicleHal 与 IVehicleHardware 的分层

| 二、CAN 信号映射需要解决什么问题？

实际开发中，CAN 报文并不能直接转换成 VehicleProperty，中间至少需要解决五个问题（见图 6）。

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_06.png)

图 6　CAN 信号映射必须解决的五个问题

| 1. CAN ID 与车辆信号对应关系

每条 CAN 报文都有自己的标识符，解析器先按 CAN ID 判断这一帧是什么报文。

| CAN ID | 数据内容 |
| --- | --- |
| 0x100 | 车辆速度 |
| 0x101 | 挡位状态 |
| 0x200 | 电池信息 |
| 0x300 | 空调状态 |

这里仅作为示例，实际 ID 由车型通信矩阵定义。同一个 ID 内还可以包含多个不同信号。

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_07.png)

图 7　CAN ID 与车辆信号的对应关系

| 2. 信号起始位置和长度 | CAN · 一帧多信号的字节布局 | CAN ID: 0x100      Byte 0-1：车速   Byte 2： 挡位   Byte 3： 制动状态   Byte 4： 加速踏板   Byte 5-7：其他信号

解析时必须知道每个信号的起始位、长度和字节顺序。

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_08.png)

图 8　一条报文里的多个信号：起始位与长度

| 3. 数值转换

CAN 报文中的数值通常不是最终物理值，需要按协议定义的比例系数与偏移量换算。

| 物理值 = 原始值 × Factor + Offset | CAN · 数值换算示例 | Raw Value = 6000   Factor = 0.01   Offset = 0      实际车速 = 60 km/h

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_09.png)

图 9　Raw × Factor + Offset = 物理值

如果忽略 Factor 和 Offset，车辆数据显示就会出现严重错误。

| 4. 单位转换

CAN 信号和 VehicleProperty 可能使用不同单位。CAN 侧常用 km/h，而 PERF_VEHICLE_SPEED 的属性值单位是 m/s，因此还需要：

| C++ · 单位换算 | float speedMs = speedKmh / 3.6f;

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_10.png)

图 10　CAN 的 km/h 与 VehicleProperty 的 m/s

单位必须服从 VehicleProperty 的定义，而不是底层报文的单位；反向写入与界面显示时同样要做换算。

| 5. 数据有效性

CAN 报文可能出现各种异常，这些问题不能简单地转换成一个默认数值上报。

| 校验错误 | 计数器异常 | 信号超出有效范围 | 报文超时 | ECU 离线 |

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_11.png)

图 11　数据有效性：五类异常不能默认成 0

| 状态边界   VHAL 需要维护数据状态，避免应用将无效数据当成真实车辆状态。属性状态与数据值必须一起维护，而不是把异常填成 0 或沿用上一次的值。 | 三、建立 CAN 信号映射表

实际项目中，不建议把所有 CAN ID、字节位置和比例系数直接写在代码中，更合理的方式是建立统一的信号映射表。

| CAN 信号 | CAN ID | 起始位 | 长度 | 转换公式 | VehicleProperty |
| --- | --- | --- | --- | --- | --- |
| VehicleSpeed | 0x100 | 0 | 16 | Raw×0.01 | PERF_VEHICLE_SPEED |
| GearPosition | 0x101 | 0 | 8 | 枚举映射 | GEAR_SELECTION |
| BatteryLevel | 0x200 | 0 | 16 | Raw×0.1 | EV_BATTERY_LEVEL |
| HvacTemperature | 0x300 | 0 | 8 | Raw×0.5-40 | HVAC_TEMPERATURE_SET |

以上映射仅用于说明设计方法，不代表任何真实车型的 CAN 协议。

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_12.png)

图 12　建立统一的 CAN 信号映射表

在工程项目中，映射表还应该增加以下字段：

| 01　字节序：Intel / Motorola。   02　数据类型：Unsigned / Signed。   03　Factor 和 Offset。   04　最小值、最大值。   05　周期和超时时间。   06　校验规则与计数器规则。   07　VehicleProperty Area ID。   08　单位定义。

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_13.png)

图 13　映射表还应补充的工程字段

如果车型已经提供 DBC 文件，可以使用 DBC 作为信号定义来源，解析 CAN ID、信号起始位、长度、字节序、比例系数和偏移量。这样就可以将 CAN 协议解析与 VHAL 属性映射分开管理，换车型时主要更新配置与协议文件，而不是重写解析代码。

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_14.png)

图 14　用 DBC 作为信号定义来源

| 四、实战：解析 CAN 车速信号

下面通过一个完整的小案例，说明如何将 CAN 车速转换成 VehicleProperty。假设车型定义如下：

| CAN · 示例车型协议定义 | CAN ID: 0x100   DLC: 8      Byte 0-1：VehicleSpeed      数据格式：Unsigned   字节序：Intel   Factor：0.01   Offset：0      单位：km/h

CAN 原始数据为：

| CAN · 原始 8 字节 | 00 00 58 02 00 00 00 00

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_15.png)

图 15　0x100 车速报文的解析设定

假设车速信号位于 Byte 0-1，那么实际数值需要根据协议定义进行提取。为了演示，使用简化的 Intel 字节序解析：

| C++ · 从原始字节到 m/s | uint16_t rawSpeed =   　　　　data[0] | (data[1] << 8);      float speedKmh = rawSpeed * 0.01f;      float speedMs = speedKmh / 3.6f;

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_16.png)

图 16　原始字节到车速的四步换算

完整解析代码如下，其中也包含 ID、DLC 与取值范围校验：

| C++ · parseVehicleSpeed() 完整实现 | struct CanFrame {   　　uint32_t id;   　　uint8_t data[8];   　　uint8_t dlc;   };      bool parseVehicleSpeed(   　　　　const CanFrame& frame,   　　　　float& speedMs) {      　　if (frame.id != 0x100) {   　　　　return false;   　　}      　　if (frame.dlc < 2) {   　　　　return false;   　　}      　　uint16_t raw =   　　　　　　static_cast(frame.data[0]) |   　　　　　　(static_cast(frame.data[1]) << 8);      　　float speedKmh = raw * 0.01f;      　　if (speedKmh < 0 || speedKmh > 300) {   　　　　return false;   　　}      　　speedMs = speedKmh / 3.6f;      　　return true;   }

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_17.png)

图 17　parseVehicleSpeed() 的解析与校验流程

| 协议边界   这里使用的是简化的 Intel 字节序解析示例。真实 DBC 信号可能采用非零起始位、Motorola 字节序、有符号数以及跨字节位域，不能直接套用这段代码。 | 五、将 CAN 信号转换成 VehicleProperty

CAN 解析完成后，下一步就是建立映射关系。数据形态在每一层都发生一次明确变化：

| 映射 | CAN 报文 | → | speedKmh | → | speedMs | → | 车速属性 | → | PropValue | → | VHAL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_18.png)

图 18　从 CAN VehicleSpeed 到 VehiclePropValue

在 VHAL 硬件适配层中，可以将解析后的数据封装为标准属性值。下面使用 AOSP AIDL VHAL 的 C++ 类型展示核心思路：

| C++ · 构造标准属性值 | using aidl::android::hardware::automotive::vehicle::   　　　　VehiclePropValue;   using aidl::android::hardware::automotive::vehicle::   　　　　VehicleProperty;   using aidl::android::hardware::automotive::vehicle::   　　　　VehiclePropertyStatus;      VehiclePropValue buildSpeedProperty(float speedMs) {      　　VehiclePropValue value;      　　value.prop = static_cast(   　　　　　　VehicleProperty::PERF_VEHICLE_SPEED);      　　value.areaId = 0;      　　value.value.floatValues = {speedMs};      　　value.timestamp = elapsedRealtimeNano();      　　value.status =   　　　　　　VehiclePropertyStatus::AVAILABLE;      　　return value;   } | 01　Property ID 必须使用正确的标准属性定义。   02　车速单位必须符合 VehicleProperty 的定义。   03　Area ID 必须与属性配置保持一致。   04　时间戳应使用符合 VHAL 要求的单调时间基准。   05　数据无效时不能继续标记为 AVAILABLE。

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_19.png)

图 19　构造 VehiclePropValue 的五个注意点

最终，硬件适配层需要将这个属性值交给 VHAL 通用层处理。在 AOSP 参考架构中，IVehicleHardware 是硬件适配边界。具体的上报入口应结合所使用的 Android 分支和接口实现，例如通过硬件属性更新机制将数据交给 DefaultVehicleHal，再由它负责订阅分发。

| 六、VHAL 如何将数据推送给 Android 应用？

当 CAN 信号已经转换为 VehicleProperty 后，剩下的流程就与上一篇介绍的 VHAL 订阅机制衔接起来（见图 20）。

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_20.png)

图 20　VHAL 把属性推送到 Android 应用

例如，Android 应用订阅车速：

| Java · 订阅车速属性 | propertyManager.subscribePropertyEvents(   　　　　VehiclePropertyIds.PERF_VEHICLE_SPEED,   　　　　0,   　　　　10.0f,   　　　　speedCallback   );

VHAL 收到新的 CAN 车速后，将对应属性推送到 CarService。应用最终收到回调，把 m/s 换算为 km/h 再更新仪表盘：

| Java · onChangeEvent() 中换算单位 | @Override   public void onChangeEvent(   　　　　CarPropertyValue value) {      　　if (value.getStatus() !=   　　　　　　CarPropertyValue.STATUS_AVAILABLE) {   　　　　return;   　　}      　　float speedMs =   　　　　　　(Float) value.getValue();      　　float speedKmh = speedMs * 3.6f;      　　updateDashboard(speedKmh);   }

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_21.png)

图 21　应用侧订阅与 onChangeEvent 回调

| 核心价值   这样，应用就完全不需要知道底层 CAN ID、报文格式和信号解析规则。这正是 Vehicle HAL 的核心价值：屏蔽车型差异，提供统一的车辆数据接口。 | 七、反向映射：Android 如何通过 VehicleProperty 控制 CAN 设备？

前面介绍的是 CAN → VehicleProperty，实际上车载系统还需要反方向的数据流。例如，用户在空调界面设置驾驶员空调温度为 24℃，应用调用：

**Java · 设置驾驶员侧目标温度**

```java
propertyManager.setFloatProperty(     VehiclePropertyIds.HVAC_TEMPERATURE_SET,     VehicleAreaSeat.ROW_1_LEFT,     24.0f );
```

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_22.png)

图 22　反向映射：设置空调温度到 HVAC ECU

VHAL 硬件适配层需要完成反向映射，把属性值编码成 CAN 帧：

| C++ · 温度属性编码为 CAN 帧 | bool encodeHvacTemperature(   　　　　float temperature,   　　　　CanFrame& frame) {      　　if (temperature < 16.0f ||   　　　　　　temperature > 32.0f) {   　　　　return false;   　　}      　　uint8_t raw =   　　　　　　static_cast(   　　　　　　　　　　(temperature + 40.0f) / 0.5f   　　　　　　);      　　frame.id = 0x300;   　　frame.dlc = 8;      　　frame.data[0] = raw;      　　return true;   }

这里仅演示数值编码过程，实际项目还需要实现完整 CAN 帧组装、校验、计数器、发送调度和 ECU 应答处理。

| 控制边界   setValues() 请求成功不等于空调已经真正执行了操作。对于需要确认的控制命令，应该等待 CAN 应答或者 ECU 状态反馈，再通过属性事件向应用更新实际状态。控制请求和车辆实际状态必须分开处理。 | 八、生产项目中必须解决的四个问题

前面的代码只是最小实现，真正的量产项目还需要重点处理以下问题（见图 23）。

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_23.png)

图 23　量产项目必须解决的四个问题

| 1. CAN 报文超时

假设车速报文每 20ms 发送一次，正常情况下按周期到达。

| CAN · 报文周期与超时 | 20ms 收到报文   40ms 收到报文   60ms 收到报文   80ms 收到报文      200ms 仍无报文 → 数据异常

建议为每个 CAN 信号维护一份状态，每次收到有效报文后更新时间戳：

| C++ · 信号状态 | struct SignalState {      　　float value;      　　int64_t lastUpdateTime;      　　bool available;      };

超时后，将信号状态标记为不可用，并通过符合 VHAL 属性状态约定的方式向上层反映，不能继续把上一次车速当作实时车速使用。

| 2. CAN 校验和计数器

很多车型的 CAN 报文包含 CRC 校验、Rolling Counter 与 Alive Counter，用于检测报文损坏、丢失、重复以及部分通信异常。

| CRC 校验 | Rolling Counter | Alive Counter

解析流程不能只是提取数值，还应该先完成报文有效性检查，检查不通过的帧不应进入属性映射环节。

| 3. 多 ECU 数据融合

例如，车辆速度可能来自多个 ECU：

| 来源 | 轮速传感器 | → | ABS ECU | → | 整车控制器 | → | VehicleSpeed |
| --- | --- | --- | --- | --- | --- | --- | --- |

CAN 接收线程不应该直接执行复杂的 VHAL 业务逻辑，建议采用分层队列：

| 线程 | CAN Rx | → | Frame Queue | → | Decoder | → | Mapper | → | VHAL | → | Dispatch |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

通过有界队列、合理的线程划分和背压控制，避免 CAN 报文高峰导致系统内存持续增长。

| 安全边界   对于车速、制动等关键车辆信号，还必须结合整车安全架构设计数据有效性、故障处理和控制权限，不能把 Android UI 当成车辆安全控制链路。 | 九、总结

CAN 总线与 Android Automotive 之间并不是简单的数据转发关系，而是一套完整的协议适配和属性映射体系。从实际工程角度看，可以将整个过程拆成五个步骤：

| 01CAN 接收：通过 CAN Driver 或 SocketCAN 获取底层报文。   02信号解析：根据 DBC 或通信矩阵提取 CAN 信号。   03数据转换：完成字节序、比例系数、偏移量和单位转换。   04属性映射：将车辆信号转换成标准 VehicleProperty。   05VHAL 上报：通过硬件适配层交给 VHAL，再由 CarService 分发给应用。

![](VehicleHAL4：CAN_总线与_Android_Automotive如何将_CAN_信号映射为车辆属性？_img_24.png)

图 24　总结：CAN → VehicleProperty 的五个步骤

真正值得关注的不是如何解析某一个 CAN ID，而是如何建立一套可扩展的 CAN Signal → VehicleProperty 映射架构。当车型从一款扩展到多款，当 CAN 总线从传统网络扩展到 CAN FD、车载以太网，应用层仍然可以继续使用统一的 CarPropertyManager 接口。

| 结论   这才是 AAOS 车辆硬件抽象层真正的工程价值：把车型差异挡在适配层之内，让上层的车辆数据接口保持稳定。