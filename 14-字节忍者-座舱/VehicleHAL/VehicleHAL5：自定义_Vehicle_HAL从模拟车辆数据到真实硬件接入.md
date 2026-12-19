原文地址：http://mp.weixin.qq.com/s?__biz=MzkwODYyNzk1NQ==&mid=2247493895&idx=1&sn=d7dc7bae797d5ed75823e2384466133e&chksm=c1bb6236c5ad78545d441774143530aeec0777afd8accfa66e32415ea3c4fa87c12962bd3c4a

# VehicleHAL5：自定义 Vehicle HAL从模拟车辆数据到真实硬件接入

公众号：字节忍者 | 作者：字节忍者 | 发布时间：2026-11-25 07:00

![封面图](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_25.jpg)


在 Android Automotive OS（AAOS）开发中，很多开发者刚开始接触 Vehicle HAL 时，都会遇到一个问题：没有真实车机硬件，怎么开发和调试车辆数据功能？

| 车速显示界面 · 获取车速 | 空调控制界面 · 读写温度 | 能源管理模块 · 电池电量

如果没有真实 ECU、CAN 总线和车辆控制器，整个应用开发似乎就无法进行。实际上，AAOS 提供了完整的 Vehicle HAL 抽象机制：开发者可以先使用模拟车辆数据完成应用开发，再逐步替换底层硬件适配实现，最终接入真实 CAN 设备和 ECU。

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_01.png)

图 1　没有真实车机硬件，如何开发车辆数据功能？

本文从自定义 VHAL 的工程结构入手，搭建一个可以模拟车速、挡位、电池电量和空调温度的 Vehicle HAL，并进一步介绍如何从模拟数据迁移到真实硬件。

| 本文目标   核心目标是建立一套可测试、可替换、可扩展的车辆数据接入架构。重点不是尽早接上真实 CAN，而是先把接口、属性配置、数据状态和订阅机制设计正确。 | 一、先理解自定义 VHAL 的整体架构

在 Android Automotive 中，VHAL 是 Android Framework 与底层车辆硬件之间的桥梁。标准 Android 应用不直接访问 CAN 总线，而是通过 CarPropertyManager 获取车辆属性。自定义 VHAL 的主要工作有六项：

| 定义车辆属性 | 提供属性配置 | 处理属性读取 |
| --- | --- | --- |
| 处理属性写入 | 订阅与分发变化 | 底层数据转标准属性 |

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_02.png)

图 2　自定义 VHAL 要完成的六件事

整体架构见图 3。VHAL 之上是应用、CarPropertyManager 与 CarService，VHAL 之下则以 IVehicleHardware 为边界，分出模拟实现与真实硬件两个分支。

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_03.png)

图 3　自定义 VHAL 的整体分层架构

| 关键设计   模拟车辆数据和真实硬件数据应该共用同一套 VHAL 上层接口，只替换底层硬件适配层。这样，Android 应用不需要知道当前数据来自模拟器还是真实车辆。

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_04.png)

图 4　共用上层接口，只替换底层硬件适配层

| 1. AIDL VHAL 与 HIDL VHAL

Android Automotive 的 VHAL 经历了 HIDL 到 AIDL 的演进，新项目建议以 AIDL VHAL 为基础。

| Android 版本 | VHAL 主要接口 |
| --- | --- |
| Android 10 | HIDL |
| Android 11 | HIDL |
| Android 12 | HIDL |
| Android 13 | AIDL 开始成为新实现方向 |
| Android 14 及以后 | 优先采用 AIDL VHAL |

AIDL VHAL 的核心接口包括：

| IVehicle | IVehicleCallback | IVehicleHardware | DefaultVehicleHal | •IVehicle：向 Framework 提供车辆属性访问接口。   •IVehicleCallback：向订阅者推送车辆属性变化。   •IVehicleHardware：定义底层车辆硬件适配能力。   •DefaultVehicleHal：负责通用 VHAL 逻辑。

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_05.png)

图 5　从 HIDL 到 AIDL：版本演进与四个核心接口

AOSP 参考实现已经将通用 VHAL 逻辑与具体硬件实现分开，开发者可以基于该架构实现自己的硬件适配层。

| 二、搭建自定义 VHAL 开发环境

首先准备 AOSP 源码环境。建议使用对应目标 Android 版本的 AOSP 分支，以下示例以 Android 14 及以上的 AIDL VHAL 架构为基础。重点关注以下目录：

| AOSP · VHAL 源码目录 | hardware/interfaces/automotive/vehicle/   　aidl/   　　android/hardware/automotive/vehicle/   　　　IVehicle.aidl   　　　IVehicleCallback.aidl   　　　VehiclePropValue.aidl   　　　VehiclePropConfig.aidl      　aidl/impl/current/default/   　　DefaultVehicleHal.cpp / .h   　　FakeVehicleHardware.cpp / .h   　　config/

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_06.png)

图 6　需要重点关注的 AOSP 源码目录

不同 Android 分支的目录组织和文件名称可能存在差异，阅读源码时应以目标分支为准。AOSP 已经提供 FakeVehicleHardware 参考实现，可以先研究它的属性配置、数据生成和属性分发方式。

| 参考实现边界   它是测试参考实现，主要通过内存中的属性映射保存车辆数据，不需要连接真实 CAN 总线，可以在模拟器环境中运行，但不能直接作为量产车辆的硬件实现。

实际开发中，不建议一开始就重写整个 IVehicle 服务。更合理的方式是：

| 01　复用 AOSP 的 DefaultVehicleHal。   02　实现自己的 IVehicleHardware。   03　提供车辆属性配置。   04　实现模拟数据生成。   05　逐步替换为真实硬件数据源。

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_07.png)

图 7　不要一上来重写整个 IVehicle 服务

这样可以减少重复开发，也更容易跟随 Android 版本升级。

| 三、第一阶段：使用模拟车辆数据开发 VHAL

没有真实车辆硬件时，可以先使用模拟数据。AOSP 提供的 FakeVehicleHardware 就是一个很好的参考：它主要通过内存中的属性映射保存车辆数据，不需要连接真实 CAN 总线。

| 1. 设计模拟车辆属性

先选择四个典型属性：

| 属性 | VehicleProperty | 数据类型 | 变化模式 |
| --- | --- | --- | --- |
| 车速 | PERF_VEHICLE_SPEED | FLOAT | CONTINUOUS |
| 挡位 | GEAR_SELECTION | INT32 | ON_CHANGE |
| 电池电量 | EV_BATTERY_LEVEL | FLOAT | CONTINUOUS 或按实际属性定义 |
| 空调温度 | HVAC_TEMPERATURE_SET | FLOAT | ON_CHANGE |

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_08.png)

图 8　第一阶段：设计四个典型模拟属性

| 属性边界   属性的变化模式、访问权限和区域必须符合对应系统属性定义，不能为了方便随意修改。 | 2. 建立模拟数据模型

可以先定义一个统一的车辆状态结构：

| C++ · 模拟器内部状态 | struct SimVehicleState {      　　float speedMs = 0.0f;      　　int gear = 4;      　　float batteryLevel = 75.0f;      　　float hvacTemperature = 24.0f;      　　bool hvacPower = true;   };

这个结构只是模拟器内部的数据模型，不直接暴露给 Android 应用。模拟数据生成器负责修改这些值，VHAL 再将它们转换为标准 VehicleProperty。

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_09.png)

图 9　建立统一的模拟数据模型

| 3. 实现模拟车速变化

真实车辆行驶时，车速会随着加速、减速和制动不断变化。模拟器可以使用定时任务生成数据：

| C++ · 周期性更新车速 | void MockVehicle::updateSpeed() {      　　mState.speedMs += 0.5f;      　　if (mState.speedMs > 30.0f) {   　　　　mState.speedMs = 0.0f;   　　}      　　publishSpeed(mState.speedMs);   }

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_10.png)

图 10　模拟车速：定时任务驱动属性变化

| 接口边界   publishSpeed() 是项目自行封装的数据更新接口，不是 AIDL VHAL 的标准方法。实际开发中，可以使用独立工作线程或定时任务驱动模拟数据，并通过 VHAL 硬件适配层的数据更新机制提交属性变化。 | 4. 模拟挡位切换

挡位不需要高频更新，可以设计一个简单的状态变化：

| C++ · 循环切换挡位演示值 | void MockVehicle::updateGear() {      　　static int gears[] = {   　　　　4, 8, 2, 1   　　};      　　static int index = 0;      　　mState.gear = gears[index];      　　index = (index + 1) % 4;      　　publishGear(mState.gear);   }

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_11.png)

图 11　模拟挡位：ON_CHANGE 式的状态切换

| 枚举边界   上面的整数仅用于模拟器演示，真实挡位应该使用 Android 定义的 VehicleGear 枚举值，不能直接把任意整数当成标准挡位。 | 5. 模拟空调温度

空调温度属于可读写属性，可以先实现一个简单的设置接口：

| C++ · 设置空调目标温度 | bool MockVehicle::setHvacTemperature(   　　　　float temperature) {      　　if (temperature < 16.0f ||   　　　　　　temperature > 32.0f) {   　　　　return false;   　　}      　　mState.hvacTemperature = temperature;      　　publishHvacTemperature(   　　　　　　temperature   　　);      　　return true;   }

这样，应用修改空调温度后，模拟器可以更新内部状态，再通过属性事件通知应用。

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_12.png)

图 12　模拟空调温度：可读写属性的处理

| 配置边界   真实项目中，温度范围不能写死为 16～32℃，应该由车辆属性配置和车型能力决定。 | 四、第二阶段：实现自己的 IVehicleHardware

模拟数据运行起来之后，就需要研究 VHAL 的核心硬件适配接口。在 AOSP AIDL VHAL 参考架构中，IVehicleHardware 是连接通用 VHAL 与具体车辆硬件的边界。它负责：

| 提供属性配置 | 读取车辆属性 | 设置车辆属性 |
| --- | --- | --- |
| 处理属性订阅 | 接收硬件变化 | 提供健康状态 |

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_13.png)

图 13　IVehicleHardware 承担什么职责

参考架构中，DefaultVehicleHal 负责通用 VHAL 逻辑，IVehicleHardware 负责设备相关实现。这意味着我们不需要重新实现整个 AIDL 服务，只需要重点实现硬件适配部分。

| 1. 设计硬件抽象接口

为了方便模拟器和真实硬件切换，可以在项目内部再抽象一层。注意，这里的 IVehicleDataSource 是自行设计的内部接口，不是 Android 官方接口。

| C++ · 项目内部数据源接口 | class IVehicleDataSource {      public:      　　virtual ~IVehicleDataSource() = default;      　　virtual bool initialize() = 0;      　　virtual bool readProperty(   　　　　　　int propertyId,   　　　　　　int areaId,   　　　　　　VehiclePropValue& value) = 0;      　　virtual bool writeProperty(   　　　　　　const VehiclePropValue& value) = 0;      　　virtual void shutdown() = 0;   };

然后实现两个不同的数据源：

| C++ · 模拟数据源 | class MockVehicleSource :   　　　　public IVehicleDataSource {      public:      　　bool initialize() override;   　　bool readProperty(int propertyId,   　　　　　　int areaId,   　　　　　　VehiclePropValue& value) override;   　　bool writeProperty(   　　　　　　const VehiclePropValue& value) override;   　　void shutdown() override;   }; | C++ · 真实硬件数据源 | class RealVehicleSource :   　　　　public IVehicleDataSource {      public:      　　bool initialize() override;   　　bool readProperty(int propertyId,   　　　　　　int areaId,   　　　　　　VehiclePropValue& value) override;   　　bool writeProperty(   　　　　　　const VehiclePropValue& value) override;   　　void shutdown() override;   };

这样，业务层只需要知道当前使用哪一种数据源，不需要关心具体实现。

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_14.png)

图 14　为切换方便再抽象一层 IVehicleDataSource

| 2. 连接 AOSP IVehicleHardware

在正式 VHAL 工程中，自定义的 IVehicleHardware 实现可以组合上面的内部数据源，三层关系见图 15。

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_15.png)

图 15　三层接口的关系，别把两个 IVehicle 搞混

| 两层接口的区别   IVehicleHardware 是 AOSP 定义的硬件适配接口，而 IVehicleDataSource 是为了方便工程内部切换而设计的二次抽象，不要把两者混为一谈。实际编码时，应根据目标 Android 分支中的 IVehicleHardware.h 实现其要求的完整方法，包括配置获取、异步读写、订阅和健康检查等，而不是只实现上面的简化接口。 | 五、第三阶段：从模拟数据切换到真实 CAN 硬件

当模拟数据已经能够通过 VHAL 正常上报，下一步就是接入真实车辆硬件。这一阶段最重要的工作不是修改 Android 应用，而是替换底层数据源。建议采用图 16 所示的双向架构：接收链与发送链分开。

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_16.png)

图 16　第三阶段：真实 CAN 硬件的双向架构

| 1. 接入 CAN Driver

如果硬件平台使用 Linux SocketCAN，可以通过 SocketCAN 接收车辆报文。先创建套接字：

| C++ · 创建 CAN 套接字 | int socketFd = socket(   　　　　PF_CAN,   　　　　SOCK_RAW,   　　　　CAN_RAW   );

绑定 CAN 网络设备：

| C++ · 绑定 can0 网络接口 | struct ifreq ifr {};      strncpy(ifr.ifr_name, "can0", IFNAMSIZ - 1);      ioctl(   　　　　socketFd,   　　　　SIOCGIFINDEX,   　　　　&ifr   );      struct sockaddr_can addr {};      addr.can_family = AF_CAN;   addr.can_ifindex = ifr.ifr_ifindex;      bind(   　　　　socketFd,   　　　　(struct sockaddr*)&addr,   　　　　sizeof(addr)   );

读取 CAN 报文：

| C++ · 读取并处理一帧 | struct can_frame frame {};      int len = read(   　　　　socketFd,   　　　　&frame,   　　　　sizeof(frame)   );      if (len == sizeof(frame)) {      　　processCanFrame(frame);   }

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_17.png)

图 17　接入 CAN Driver：Linux SocketCAN 示例

| 平台差异   这只是标准 Linux SocketCAN 的基础示例。真实 Android 车机还需要处理驱动加载、设备节点权限、SELinux 策略、CAN 接口初始化、总线错误和 CAN FD 等问题。 | 2. 建立 CAN 信号解析层

CAN 接收线程不应该直接操作 VehicleProperty，建议增加独立解析层，先按 CAN ID 分派到不同解析函数：

| C++ · 按 CAN ID 分派解析 | void processCanFrame(   　　　　const can_frame& frame) {      　　switch (frame.can_id) {      　　case 0x100:   　　　　parseSpeed(frame);   　　　　break;      　　case 0x101:   　　　　parseGear(frame);   　　　　break;      　　case 0x200:   　　　　parseBattery(frame);   　　　　break;      　　default:   　　　　break;   　　}   }

解析完成后，再交给统一属性映射层：

| C++ · 单位换算后更新属性 | void onSpeedChanged(float speedKmh) {      　　float speedMs = speedKmh / 3.6f;      　　updateVehicleProperty(   　　　　　　VehicleProperty::PERF_VEHICLE_SPEED,   　　　　　　speedMs   　　);   }

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_18.png)

图 18　建立独立的 CAN 信号解析层

这样可以避免 CAN 驱动、协议解析和 VHAL 属性管理相互耦合。

| 3. 实现反向控制

读取车辆数据只是第一步。例如空调控制，需要将 Android 写入的目标温度转换成 CAN 控制报文：

| 控制 | App | → | setValues() | → | RealSource | → | CAN 编码 | → | HVAC ECU |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_19.png)

图 19　实现反向控制：属性写入到 HVAC ECU

| 控制边界   车辆控制不能只依赖 CAN 报文成功发送。对于需要确认的控制操作，还应该等待 ECU 应答或实际状态反馈，并处理超时、拒绝、车辆运行条件和安全策略。模拟器中可以直接修改内存状态，真实硬件中则必须区分控制请求与实际车辆状态。 | 六、车辆属性配置与服务启动

VHAL 实现完成后，还需要配置系统能够识别的车辆属性。从 Android 14 开始，AOSP FakeVehicleHardware 支持在初始化阶段读取 JSON 风格的属性配置文件。

| 1. 车辆属性配置文件 | 配置 · 两个目录 | 默认配置目录：   /vendor/etc/automotive/vhalconfig/      测试覆盖配置目录：   /vendor/etc/automotive/vhaloverride/

可以参考 AOSP 的 default_config 配置文件组织自己的车型属性配置。配置文件需要描述属性的基本信息：

| Property ID | Access | Change Mode |
| --- | --- | --- |
| Data Type | Area Configuration | Initial Value |

例如，车速属性需要配置为：

| 配置 · 车速属性含义示意 | Property:   PERF_VEHICLE_SPEED      Access:   READ      ChangeMode:   CONTINUOUS      Area:   GLOBAL      Type:   FLOAT | 格式边界   这里只是配置含义示意，不是可以直接部署的完整 JSON 文件。实际格式应以目标 AOSP 分支的 default_config README 和配置解析代码为准。 | 2. VHAL 服务注册

自定义 VHAL 还需要完成服务构建和系统集成：

| 01Android.bp：定义服务及依赖库。   02init RC：配置服务启动。   03VINTF Manifest：声明 AIDL HAL 服务实例。   04SELinux：配置服务访问和硬件设备访问权限。   05Vendor 镜像：安装服务二进制、配置文件和相关依赖。

AIDL VHAL 默认实例通常为：

| AIDL · 默认服务实例 | android.hardware.automotive.vehicle.IVehicle/default

系统启动后，CarService 才能通过对应的 VHAL 服务实例访问车辆属性。

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_20.png)

图 20　车辆属性配置与 VHAL 服务注册

| 七、第四阶段：模拟环境与真实硬件如何切换？

这是整个架构最值得关注的地方。如果前面已经建立了统一的 IVehicleDataSource，那么模拟环境和真实硬件环境就可以通过配置选择：

| C++ · 数据源工厂 | std::unique_ptr   createVehicleDataSource(bool useMock) {      　　if (useMock) {   　　　　return std::make_unique<   　　　　　　　　MockVehicleSource>();   　　}      　　return std::make_unique<   　　　　　　RealVehicleSource>();   }

在开发阶段与接入真实车辆时，只是同一个工厂的开关取值不同：

| C++ · 切换开关 | // 开发阶段   auto source = createVehicleDataSource(true);      // 接入真实车辆   auto source = createVehicleDataSource(false);

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_21.png)

图 21　模拟环境与真实硬件如何切换

这只是内部工厂模式示意，真实项目还应该根据硬件初始化结果处理失败、重试和资源释放。推荐将整个开发过程分成三个阶段：

| 阶段 | 数据来源 | 开发目标 |
| --- | --- | --- |
| 第一阶段 | MockVehicleSource | 验证应用和属性接口 |
| 第二阶段 | Fake ECU / CAN 模拟器 | 验证协议解析与信号映射 |
| 第三阶段 | 真实 CAN / ECU | 验证完整车辆通信链路 |

VHAL 开发不能只看应用有没有显示数据，还需要验证 HAL 接口本身是否正确。建议从五个层次进行测试（见图 22）。

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_22.png)

图 22　自定义 VHAL 的五层调试与验证

| 1. 检查 VHAL 服务

先检查车辆 HAL 服务是否正常注册：

| ADB · 服务与状态检查 | adb shell service list | grep vehicle      adb shell dumpsys \   　　android.hardware.automotive.vehicle.IVehicle/default

参考 VHAL 支持通过 dumpsys 查看服务状态和部分属性信息。

| 2. 检查车辆属性配置

重点验证以下六项：

| 属性 ID | 数据类型 | READ / WRITE 权限 |
| --- | --- | --- |
| ON_CHANGE / CONTINUOUS | Area ID | 初始值 |

可以使用 Android 提供的 VHAL 原生客户端或应用测试程序验证属性读取和写入。建议先测试：

| 车速读取 | 挡位读取 | 电池电量读取 |
| --- | --- | --- |
| 空调温度读取 | 空调温度写入 |  |

然后检查属性变化通知是否正常。

| 4. 执行 VTS 测试 | VTS · VHAL 接口测试 | VtsHalAutomotiveVehicle_TargetTest

AOSP 提供该测试用于验证 VHAL 接口实现，包括属性配置、读写和订阅等行为。不能只依赖自己的应用测试，因为应用可能只使用了少量属性，无法覆盖 VHAL 的接口规范。

| 5. 建立故障注入测试

模拟环境还有一个非常大的优势：可以主动制造异常。

| 模拟故障 | 验证目标 |
| --- | --- |
| CAN 报文停止 | 属性超时处理 |
| ECU 离线 | 数据不可用状态 |
| 数据越界 | 信号有效性检查 |
| CRC 错误 | 报文校验机制 |
| 写入失败 | setValues 错误返回 |
| VHAL 重启 | 数据恢复和重新订阅 |

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_23.png)

图 23　模拟环境最大的优势：可主动制造异常

这些测试在真实车辆上往往不容易重复执行，而在模拟环境中可以自动化完成。

| 九、生产级自定义 VHAL 的工程建议

真正的自定义 VHAL 不只是实现几个属性读写函数，还需要考虑长期运行能力。建议重点关注四个方面：

01配置与代码分离：车辆属性配置、CAN 信号映射、Factor、Offset、超时时间等，尽量通过配置管理，避免大量硬编码。 02数据源与 VHAL 分离：Mock、CAN、Ethernet 等数据源应该采用统一的内部抽象接口，避免底层硬件变化影响 Android 应用。 03建立统一数据状态管理：每个属性都应该维护 Property ID / Area ID / Value / Timestamp / Status / Source，尤其要正确处理数据不可用、超时和恢复。 04建立完整的可观测性：记录关键运行指标，支撑量产车机的现场故障定位。

| CAN 接收报文数量 | 属性更新次数 | 读写失败次数 |
| --- | --- | --- |
| 数据超时次数 | ECU 离线次数 | 服务异常次数 |
| 订阅回调延迟 |  |  |

这些指标对于量产车机的现场故障定位非常重要。

| 十、总结

从模拟车辆数据到真实硬件接入，是 AAOS 自定义 Vehicle HAL 开发中非常重要的一条实践路线。整个过程可以概括为五步：

| 01模拟数据开发：用 Mock 数据跑通应用与属性接口。   02硬件适配实现：实现 IVehicleHardware 与内部数据源抽象。   03配置与服务启动：属性配置、服务注册与系统集成。   04渐进验证：Fake ECU 验证协议解析、映射、超时与校验。   05替换真实数据源：接入 CAN Driver、Parser 与真实 ECU。

![](VehicleHAL5：自定义_Vehicle_HAL从模拟车辆数据到真实硬件接入_img_24.png)

图 24　总结：从模拟数据到真实硬件的路线

开发过程中最重要的不是一开始就接入真实 CAN，而是先把 VHAL 的接口、属性配置、数据状态和订阅机制设计正确。这样，后续无论使用模拟器、真实 CAN 总线还是其他车辆通信接口，都可以复用同一套 Android 车辆属性体系。

| 结论   上层应用始终只面对 CarPropertyManager 与标准 VehicleProperty，车型差异被稳定地挡在硬件适配层之内。