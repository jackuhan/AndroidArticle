原文地址：http://mp.weixin.qq.com/s?__biz=MzkwODYyNzk1NQ==&mid=2247493559&idx=1&sn=6524ef23d8ea3219b4bc38a301072422&chksm=c14a820ef63fef708bdc4c106919f8fd537a57be1f621c86df093bf19bca0e4b484572f651ec

# VehicleHAL1：Android Vehicle HAL 架构解析从 CAN 信号到 Android 应用，车辆数据如何进入车机

公众号：字节忍者 | 作者：字节忍者 | 发布时间：2026-11-20 07:00

![封面图](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_25.jpg)


在 Android Automotive OS（AAOS）车载系统开发中，有一个非常核心的问题：

| 核心问题   汽车上的车速、发动机转速、档位、空调温度、车门状态等数据，究竟是如何进入 Android 系统，并最终被一个普通车载 App 读取的？

例如，车辆正在以 60km/h 行驶，仪表盘需要显示当前车速，中控屏需要显示车辆状态，空调页面需要实时显示各个区域的温度。这些数据最初可能来自不同 ECU，通过 CAN 总线或其他车载网络传输。

但 Android 应用并不能直接读取 CAN 报文，也不应该直接操作底层车辆硬件。在 AAOS 中，这套机制由一个非常重要的组件负责：

| 本文主角   Vehicle HAL（Vehicle Hardware Abstraction Layer），简称 VHAL。它是 Android Automotive 与车辆硬件之间的桥梁，也是整个车载数据通信体系的核心。

本文从实际数据流出发，拆解 VHAL 的整体架构、VehicleProperty、数据读写流程，以及它与 CarService、Android 应用之间的关系。

| 一、先看一条完整的车辆数据链路

假设我们要在车机屏幕上显示当前车速。车辆行驶过程中，车速信号由车辆控制系统产生，经过车载网络传输，最终进入 Android 系统。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_01.png)

图 1　一条完整的车辆数据链路

| ECU　→　CAN　→　VHAL　→　CarService　→　Car API　→　Android App

这里需要注意，CAN 并不是所有车辆数据的唯一来源。实际 OEM 项目中，还可能通过车载以太网、MCU、网关服务或其他车载通信机制获取数据。VHAL 的任务就是将这些底层差异统一抽象成 Android 能够理解的车辆属性。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_02.png)

图 2　VHAL 把底层差异收敛成统一属性

| 二、Vehicle HAL 到底解决什么问题？

先思考一个问题：不同汽车厂商的硬件架构完全不一样。A 厂商使用某种 CAN 控制器，B 厂商使用另一种通信芯片；不同车型的 ECU 地址、报文 ID、信号定义也可能完全不同。如果 Android Framework 直接依赖这些硬件细节，每更换一套硬件，都可能需要修改上层系统代码。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_03.png)

图 3　如果没有 VHAL：Framework 直接耦合硬件

VHAL 就是为了解决这个问题。它定义统一的车辆属性接口，让 Android Framework 不必关心底层使用什么通信协议、什么 ECU、什么 CAN 报文。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_04.png)

图 4　VHAL 定义的统一车辆属性接口

| 车辆信号 | VHAL 属性 |
| --- | --- |
| 车辆速度 | PERF_VEHICLE_SPEED |
| 档位 | GEAR_SELECTION |
| 发动机转速 | ENGINE_RPM |
| 燃油液位 | FUEL_LEVEL |
| 空调温度 | HVAC_TEMPERATURE_SET |
| 车门状态 | DOOR_LOCK |

底层可以完全不同，但只要按照 VHAL 规范实现，上层就可以通过统一接口访问。这就是 HAL 抽象的价值。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_05.png)

图 5　车辆信号与 VHAL 属性的对应关系

| 三、VHAL 在 AAOS 中处于什么位置？

理解 VHAL，首先要理解 Android Automotive 的分层架构。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_06.png)

图 6　VHAL 在 AAOS 分层架构中的位置

| 1. Car API

提供给 Android 应用使用的 Java API，例如 CarPropertyManager。应用不需要了解 CAN 报文格式。

| 2. CarService

负责车辆属性管理、权限检查、数据分发和订阅管理等工作。它是 Android Framework 与 VHAL 之间的重要服务层。

| 3. Vehicle HAL

负责将统一的 VehicleProperty 接口映射到具体车辆硬件。真正与 OEM 硬件通信的实现通常由供应商提供。

| 易错点   三者职责不同，不能简单地把 CarService 和 VHAL 理解成同一个组件。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_07.png)

图 7　三个关键角色，职责不能混为一谈

| 四、VehicleProperty：VHAL 最核心的数据模型

VHAL 并不是简单地把 CAN 报文转发给 Android，它有自己的一套属性模型：VehicleProperty。每个属性都有明确的属性 ID、数据类型、访问方式、变化模式和区域定义。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_08.png)

图 8　VehicleProperty 的五个关键维度

| 1. Property ID

用于唯一标识车辆属性，例如 VehiclePropertyIds.PERF_VEHICLE_SPEED。应用不需要知道底层 CAN 报文 ID，只需要使用对应的属性 ID。

| 2. Property Type

定义属性值的数据类型，常见类型包括 BOOLEAN、INT32、INT64、FLOAT、STRING、BYTES、MIXED 七种。

例如车速通常使用 FLOAT，档位通常使用 INT32。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_09.png)

图 9　Property Type 与 Access 的常见取值

| 3. Access

定义属性的访问方式：READ、WRITE、READ_WRITE。例如车速是 READ，空调目标温度是 READ_WRITE。

| 权限边界   并不是所有车辆属性都可以由 Android 应用修改。 | 4. Change Mode

定义属性的变化模式，三种模式有不同含义：

| 模式 | 说明 | 示例 |
| --- | --- | --- |
| STATIC | 属性值固定 | 某些硬件配置 |
| ON_CHANGE | 值变化时通知 | 车门状态 |
| CONTINUOUS | 按频率持续更新 | 车辆速度 |

例如车速属于持续变化的数据，车门状态通常只有在状态改变时才需要通知。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_10.png)

图 10　三种 Change Mode 的区别

| 5. Area ID

这是车载系统中非常重要的概念。有些车辆属性并不是全车只有一个值。例如四温区空调：左前 22℃、右前 24℃、左后 23℃、右后 24℃。因此需要通过 Area ID 区分不同区域。VHAL 不只是定义了属性，还定义了属性属于哪个车辆区域。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_11.png)

图 11　Area ID：同一属性在车上可以有多个值

| 五、VHAL 如何把 CAN 报文转换成 VehicleProperty？

这是整个架构中最有技术含量的部分。假设车辆 ECU 发送了一帧 CAN 报文，OEM 协议规定 Byte 2~3 为车速原始值，单位 0.01 km/h：

| 示例 CAN 帧（仅用于说明转换过程） | CAN ID: 0x120      Data:   00 00 17 70 00 00 00 00      Byte 2~3: 车速原始值，单位 0.01 km/h | 0x1770 = 6000　　→　　6000 × 0.01 = 60.0 km/h

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_12.png)

图 12　一帧 CAN 报文如何变成 60.0 km/h

VHAL 需要完成 CAN Frame → CAN Driver → CAN Decoder → Signal Mapping → VehicleProperty → CarService 这一整条转换流水线。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_13.png)

图 13　从 CAN Frame 到 CarService 的转换流水线

实际项目中，通常还需要处理：

| •　大小端转换。   •　信号起始位和长度。   •　有符号与无符号数。   •　比例系数和偏移量。   •　超时与无效值。   •　信号质量和有效性。   •　不同车型的信号差异。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_14.png)

图 14　真实项目里 VHAL 还要处理的信号细节

因此，VHAL 不应该只是一个简单的 CAN 收发模块，它还承担了车辆信号与 Android 属性之间的语义转换。

| 务必注意   上述 CAN ID 和数据仅用于说明转换过程，真实车型的 CAN 报文定义必须以 OEM 提供的 DBC 或通信协议为准。 | 六、AIDL VHAL 与 HIDL VHAL 有什么区别？

这是阅读 AOSP 源码时必须搞清楚的问题。Android Automotive 的 VHAL 接口经历过一次重要演进。

| Android 版本 | VHAL 接口 |
| --- | --- |
| Android 12 及以前 | HIDL（IVehicle.hal） |
| Android 13 及以后 | AIDL（IVehicle.aidl） |

从 Android 13 开始，VHAL 迁移到 AIDL。对于新项目，应该优先使用 AIDL VHAL；已有 HIDL 实现则需要结合目标 Android 版本制定迁移方案。官方也明确建议新 VHAL 实现使用 AIDL。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_15.png)

图 15　AIDL VHAL 与 HIDL VHAL 的版本演进

| 七、IVehicle 提供了哪些核心能力？

VHAL 的核心操作可以归纳为三类：读取、写入、订阅。在 AIDL 接口中，可以看到以下核心方法：getAllPropConfigs()、getPropConfigs()、getValues()、setValues()、subscribe()、unsubscribe()。分别对应：

| 接口 | 作用 |
| --- | --- |
| getAllPropConfigs | 获取支持的全部属性配置 |
| getPropConfigs | 查询指定属性配置 |
| getValues | 获取车辆属性值 |
| setValues | 设置车辆属性值 |
| subscribe | 订阅属性变化 |
| unsubscribe | 取消属性订阅 |

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_16.png)

图 16　IVehicle 的三类核心能力：读、写、订阅

与旧版 HIDL 接口相比，新版 AIDL 对读写操作采用异步请求和回调机制。对于高频车辆数据，订阅机制尤其重要——不需要应用每隔几毫秒主动查询一次车速，而是由系统根据订阅配置接收属性更新。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_17.png)

图 17　AIDL VHAL 的异步请求与回调机制

| 八、CarService 如何把 VHAL 数据交给 Android 应用？

应用一般不会直接调用 IVehicle，而是通过 CarPropertyManager 访问车辆属性。例如读取车速：

| 读取车速 · Java | Car car = Car.createCar(context);      CarPropertyManager manager =   　　　　(CarPropertyManager) car.getCarManager(   　　　　　　　　Car.PROPERTY_SERVICE   　　　　);      CarPropertyValuespeed =   　　　　manager.getProperty(   　　　　　　　　Float.class,   　　　　　　　　VehiclePropertyIds.PERF_VEHICLE_SPEED,   　　　　　　　　0   　　　　);      if (speed != null) {   　　Float value = speed.getValue();   　　Log.d("Vehicle", "Speed = " + value);   }

这里 VehiclePropertyIds.PERF_VEHICLE_SPEED 代表车辆速度属性，而参数 0 表示对应的 Area ID。实际项目还需要检查 API 版本、属性支持情况、权限以及属性状态。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_18.png)

图 18　应用通过 CarPropertyManager 读取车速

对于持续变化的车速，更推荐使用订阅方式，而不是频繁调用 getProperty：

| 不推荐 | getProperty() | → | 主动轮询 | → | 适合静态 / 低频属性 |
| --- | --- | --- | --- | --- | --- |

注册监听：

| 注册订阅 · Java | manager.registerCallback(   　　　　callback,   　　　　VehiclePropertyIds.PERF_VEHICLE_SPEED,   　　　　CarPropertyManager.SENSOR_RATE_NORMAL   ); | 版本差异   不同 Android 版本的 Car API 在回调注册和属性访问接口上可能存在差异，实际开发应以目标版本的 android.car API 为准。

整个过程是：VHAL 收到车速变化 → IVehicleCallback → PropertyHalService → CarPropertyService → CarPropertyManager → App Callback → 更新车速 UI。这样应用只需要关注车辆属性，不需要了解底层通信细节。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_19.png)

图 19　订阅机制下的属性事件分发链

| 九、VHAL 如何处理 Android 写入车辆的请求？

读取只是一个方向，车机还需要控制车辆功能。例如用户在中控屏上将空调温度设置为 22℃。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_20.png)

图 20　用户在中控屏把空调设为 22℃ 的写入链路

VHAL 接收到写入请求后，需要完成属性到车辆信号的转换：属性为 HVAC_TEMPERATURE_SET，区域为左前空调区域，值为 22.0℃。

经过 OEM 的信号映射，最终转换为对应的车辆控制报文。但要注意：

| 重要   Android 发起写入，不代表车辆一定执行成功。 | •　属性不支持写入。   •　当前区域不支持。   •　权限不足。   •　车辆处于禁止操作的状态。   •　ECU 没有响应。   •　CAN 通信超时。   •　车辆控制器拒绝执行。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_21.png)

图 21　Android 发起写入，不代表车辆一定执行成功

因此，工业级 VHAL 必须正确处理同步错误、异步执行结果和属性更新，不能简单地认为 setValues 返回就代表车辆已经完成操作。

| 十、AOSP 中 VHAL 的参考实现值得研究

如果准备真正开发自己的 VHAL，建议先看 AOSP 提供的参考实现。重点关注：

| AOSP VHAL 参考实现目录 | hardware/interfaces/   　　automotive/   　　　　vehicle/   　　　　　　aidl/   　　　　　　　　impl/

参考实现中有两个非常重要的类：DefaultVehicleHal 与 FakeVehicleHardware。它们采用分层设计：

| •DefaultVehicleHal：负责通用 VHAL 逻辑，实现 AIDL 接口（属性配置 / 读写 / 订阅管理）。   •FakeVehicleHardware：模拟底层车辆硬件行为，实现硬件访问接口。

供应商可以复用通用 VHAL 逻辑，再实现自己的硬件适配层。对于 OEM 项目，通常需要把 FakeVehicleHardware 替换为真实硬件实现。这也是理解 VHAL 参考架构最直接的入口。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_22.png)

图 22　AOSP 参考实现 DefaultVehicleHal 的分层设计

| 十一、实际开发中如何定位 VHAL 问题？

车载数据链路比较长，遇到问题不能只盯着 Android App。建议按照数据流逐层排查。

| 第一步：检查 VHAL 服务是否正常

确认车辆 HAL 服务已经正常注册，这是后面所有排查的前提。

第二步：检查属性配置

| Property ID | Property Type | Access Mode |
| --- | --- | --- |
| Change Mode | Area Config | Supported Property |

如果属性没有正确配置，CarService 就无法正常使用它。

| 第三步：检查 CarService

重点查看 CarService 的初始化状态和车辆属性相关服务信息。

| 第四步：检查 Android 日志

日志中重点关注以下四条主线：

| VHAL | CarService | CarPropertyService | PropertyHalService | 第五步：检查底层通信

如果 Android 层没有收到数据，还需要继续往下检查：

| CAN Driver | CAN Frame | Signal Decoder |
| --- | --- | --- |
| Property Mapping | VHAL Callback | ECU / CAN Bus |

推荐建立一套从上往下的完整排查路径：

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_23.png)

图 23　VHAL 问题的五步排查法与逐层路径

| 结论   从上往下逐层检查，通常比直接修改代码更加高效。 | 十二、总结：VHAL 是 Android 与车辆之间的数据桥梁

通过这篇文章，我们梳理了 AAOS 中最核心的一条车辆数据链路。需要记住几个核心概念：

| 01VHAL 是车辆硬件抽象层，负责屏蔽不同车型、不同硬件和底层通信协议的差异。   02VehicleProperty 是统一的数据模型，定义车辆属性、类型、访问方式、变化模式和区域。   03IVehicle 是 VHAL 的核心接口，提供属性配置查询、读写和订阅能力。   04CarService 是车辆服务管理层，负责权限控制、属性管理和数据分发。   05CarPropertyManager 是应用访问车辆属性的入口，应用不应该绕过系统服务直接访问 VHAL。

![](VehicleHAL1：Android_Vehicle_HAL_架构解析从_CAN_信号到_Android_应用，车辆数据如何进入车机_img_24.png)

图 24　总结：VHAL 是 Android 与车辆之间的数据桥梁

真正的 AAOS 车载开发，不仅需要理解 Android Framework，还需要理解车辆通信协议、ECU、CAN 信号和硬件抽象。而 VHAL 正好处于这两个世界的交界处。

| 结语   理解了 VHAL，才算真正进入 Android Automotive 的车辆数据通信领域。 | Vehicle HAL 与车载数据通信系列

接下来将围绕 VHAL 的源码、接口、数据模型和实际项目开发，逐步深入。

| 篇章 | 主题 | 核心内容 |
| --- | --- | --- |
| 01 | Android Vehicle HAL 架构解析 | 从车辆信号到 Android 应用 |
| 02 | AIDL VHAL 源码解析 | IVehicle、IVehicleCallback 与服务注册 |
| 03 | VHAL 属性配置实战 | VehiclePropertyConfig、AreaConfig 与属性定义 |
| 04 | CAN 信号到 VehicleProperty | 报文解析、信号映射与数据转换 |
| 05 | VHAL 数据读取机制 | getValues、异步回调与批量读取 |
| 06 | VHAL 数据写入机制 | setValues、执行结果与错误处理 |
| 07 | VHAL 订阅机制 | subscribe、采样频率与事件分发 |
| 08 | CarPropertyManager 源码解析 | 从 Car API 到 PropertyHalService |
| 09 | Vendor Property 扩展 | 自定义车辆属性与 OEM 扩展 |
| 10 | VHAL 稳定性设计 | 超时、断线、重连与异常恢复 |
| 11 | VHAL 性能优化 | 高频信号、缓存、批处理与数据合并 |
| 12 | VHAL 调试与测试 | ADB、VTS、模拟硬件与故障定位 |

后续将从 AIDL VHAL 源码开始，真正进入 IVehicle 的实现细节，看看 Android 是如何通过 Binder 与供应商实现的车辆 HAL 通信的。