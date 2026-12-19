原文地址：http://mp.weixin.qq.com/s?__biz=MzkwODYyNzk1NQ==&mid=2247490909&idx=1&sn=659e374abc8aeb782dab9951c33b43a2&chksm=c1a4648d3c4d0797892212203f890e0b1349b44383251f0182f6948626a7970f9cb4db65caa2

# CarService1：Android CarService 架构---构建智能座舱的核心基石

公众号：字节忍者 | 作者：字节忍者 | 发布时间：2025-10-21 07:00

![封面图](CarService1：Android_CarService_架构---构建智能座舱的核心基石_img_02.jpg)


Android Automotive OS (AAOS) 作为车载信息娱乐系统的完整解决方案，其核心组件CarService承担着连接应用与车辆硬件的关键角色。本文将深入分析CarService的架构构成、启动链路及调用机制，并结合最新的车载技术发展趋势，全面剖析这一系统核心。

## 1. CarService架构全景

CarService是Android Automotive OS中实现特定汽车功能和策略的核心服务，通过它与车辆硬件进行交互。整个Car生态系统的架构可分为四个层次：应用层、Java框架层、Native层和BSP层。

![AAOS-Car-Service-flow.drawio.png](CarService1：Android_CarService_架构---构建智能座舱的核心基石_img_01.jpg)

### 1.1 核心组件构成

CarService相关组件构成了一个完整的工作链条，各个组件分工明确：

| Car相关组件 | 所属进程/包 | 作用 |
| --- | --- | --- |
| CarServiceHelperService | system_server | 启动CarService服务的系统服务 |
| CarService | com.android.car | Car核心服务 |
| Car API | android.car.jar | Car API SDK |
| Car Apps | Car Launcher等 | Car专门设计的一系列apps |

**CarServiceHelperService** 是SystemServer中专门为Automotive OS设立的系统服务，用于管理车机的核心服务CarService。该服务在系统启动过程中依据 `FEATURE_AUTOMOTIVE` 特性决定是否启动。

**CarService核心服务App** 实际上分为两个部分：一个是与系统服务直接交互的builtin app，另一个是提供实际实现的updatable app。builtin app位于 `packages/services/Car/service-builtin/`，具有系统权限并与system uid共享数据。updatable app包含所有具体实现及后续支持的服务，位于 `packages/services/Car/service/`。

**Car专用API** 提供给系统使用汽车相关能力的专用接口，源码实现在 `packages/services/Car/car-lib/`，最终会编译到android.car.jar中。这个jar包囊括了常用的Car、CarPowerManager、CarSettings等API，包括车辆后视镜、门、座位、窗口等基本API，以及车辆应用菜单、仪表盘、诊断、硬件、座舱、通风空调、属性、收音机、输入、多媒体、导航等专业API

### 1.2 Car Managers与Service的交互模型

CarService架构采用了Manager-Service模式：

- 每个CarXYZManager都对应一个CarXYZService
- CarXYZManager与CarXYZService通过binder通信
- CarXYZServices与CarService中的XYZHalServices交互

这种设计实现了车辆功能的模块化管理，提高了系统的可维护性和扩展性。

## 2. CarService启动链路深度解析

### 2.1 系统级启动流程

CarService的启动始于SystemServer，整个过程经过精心设计：

```
// SystemServer 判断是否为汽车系统并启动CarServiceHelperService
boolean isAutomotive = mPackageManager.hasSystemFeature(PackageManager.FEATURE_AUTOMOTIVE);
if (isAutomotive) {
    final SystemService cshs = mSystemServiceManager.startService(CAR_SERVICE_HELPER_SERVICE_CLASS);
}
```

## CarServiceHelperService在执行onStart()时，将后续工作交给CarServiceHelperServiceUpdatableImpl处理，通过bindService()绑定action为"android.car.ICar"、package为"com.android.car"的Service

### 2.2 CarService初始化过程

CarService的实现都在父类ServiceProxy中，onCreate()方法内部首先调用init()，构建mRealServiceClassName的实例。该变量来自于UpdatablePackageDependency中定义的CAR_SERVICE_IMPL_CLASS常量，即"com.android.car.CarServiceImpl"。

初始化后的CarServiceImpl实例在其onCreate()方法中创建关键类ICarImpl的实例并执行init()：

```
public class CarServiceImpl extends ProxiedService {
    @Override
    public void onCreate() {
        mICarImpl = new ICarImpl(this,
                getBuiltinPackageContext(),
                mVehicle,
                SystemInterface.Builder.defaultSystemInterface(this).build(),
                mVehicleInterfaceName);
        mICarImpl.init();
    }
}
```

ICarImpl的初始化完成了与vehicle HAL层交互的VehicleHal实例创建，并遍历初始化各个扩展自CarServiceBase的实例，包括：

- 掌管车辆硬件按键输入的CarInputService
- 掌管车辆属性的CarPropertyService
- 掌管车辆电源管理的CarPowerManagementService
- 掌管车辆驾驶状态的CarCarDrivingStateService

## 3. 车辆属性调用链路实战分析

### 3.1 Car API调用流程

应用要使用Car API，需要经过一系列准备步骤

```
private Car mCar;
private CarPropertyManager mCarPropertyManager;

// 1. 获取Car实例
mCar = Car.createCar(this, /* handler= */ null, Car.CAR_WAIT_TIMEOUT_WAIT_FOREVER,
        (car, ready) -> {
            mCar = car;
            if (ready) {
                // 2. 获取具体功能的Manager实例
                mCarPropertyManager = (CarPropertyManager) mCar.getCarManager(Car.PROPERTY_SERVICE);
            }
        });
```

createCar()首先检查当前OS是否属于Automotive版本，然后调用Car构造函数进行全局变量准备。connect()方法检查连接状态后，调用startCarService()绑定CarService服务。

### 3.2 属性读取的完整链路

以CarPropertyManager读取属性为例，其调用链路如下：

1. **应用层**：调用CarPropertyManager.getProperty()
2. **CarPropertyManager**：检查是否支持该属性，通过后向Service发出读取调用
3. **CarPropertyService**：检查Property ID是否存在，验证权限，调用PropertyHalService
4. **PropertyHalService**：将Property ID转为HAL定义，检查HAL ID有效性，通过VehicleHal读取值
5. **VehicleHal**：将调用委托给HalClient处理
6. **HalClient**：通过invokeRetriable()进行超时设置的内internalGet()调用
7. **VehicleStub**：最终调用HAL侧获取相应数据

在整个链路中，权限检查和安全验证贯穿始终，确保只有授权应用可以访问特定的车辆属性。

## 4. AAOS最新技术演进与CarService增强

### 4.1 Android Automotive 13核心增强

2025年发布的Android Automotive 13为CarService带来了显著增强：

**相机系统**：新增`camera2 API`支持第三方应用访问多个车载摄像头，同时优化热插拔事件处理，特别适合泊车环视场景。

**车辆数据交互**：VHAL（车辆硬件抽象层）迁移至AIDL，支持更大数据载荷和批量调用，提升了传感器数据（如车速、转向角）获取效率。

**导航与HUD集成**：扩展`Navigation State API`，新增导航元数据字段（如充电桩位置、实时路况），支持仪表盘动态导航投影。

### 4.2 开发框架升级

2025年谷歌推出的Android for Cars应用库为车载应用开发提供了更完善的框架：

- 开发框架要求开发者在清单文件中声明CarAppService组件
- 采用符合驾驶员分心预防标准的交互模板
- 支持导航、地图注点、物联网设备控制等核心功能

## 5. 车载系统交互设计的新趋势

### 5.1 物理控制与触控的平衡

尽管大屏触控成为现代车机的主流，但物理控制的重要性重新得到重视。大众汽车宣布回归物理控制，其技术负责人Kai Grünitz表示公司正在重新设计仪表板，以"纠正过去在触控化道路上偏离的方向"。

宝马的iDrive旋钮体现了"以驾驶者为中心"的设计理念，将传统机械质感与数字交互完美融合。这个直径不足10厘米的旋钮支持旋转、按压及手写输入，使驾驶员在行车过程中无需频繁转移视线，通过触觉反馈实现盲操。

### 5.2 安全性与合规性增强

2025年的车载系统在安全方面有显著提升：

**驾驶场景权限管理**：引入驾驶后权限提醒，系统自动记录行车期间的权限决策（如麦克风访问），停车后推送提醒供用户复核。

**分心驾驶合规要求**：模板化应用需满足DD-4质量指南，如视频应用在行驶时自动切换为音频模式

## 6. 开发实践与API使用示例

### 6.1 访问CarService的标准模式

应用访问CarService遵循标准化模式：

```
// 创建Car实例
Car mCar = Car.createCar(mContext);

// 获取具体的CarManager
mCarPropertyManager = (CarPropertyManager)mCar.getCarManager(CarPropertyManager.class);

// 使用API访问车辆属性
int propertyValue = mCarPropertyManager.getProperty(propId, areaId);
```

### 6.2 车载应用开发规范

开发符合车载环境的应用需要遵循特定规范：

- 使用Car API提供的模板（如导航/媒体/消息）
- 单次触控操作不超过2秒
- 禁止显示超过3行文本列表
- 必须支持驾驶模式

## 7. 总结

CarService作为Android Automotive OS的核心组件，构建了应用与车辆硬件之间的桥梁。其精心的架构设计确保了车辆功能的安全访问，清晰的模块划分提供了良好的可扩展性。

随着车载技术的不断发展，CarService也在持续演进。2025年的技术趋势显示，车辆数据交互效率提升、导航与HUD深度集成、驾驶安全规范增强成为重点发展方向。同时，交互设计正在寻找触控便捷与物理控制安全性的平衡点。

对于开发者而言，理解CarService的架构原理和调用链路，掌握最新的车载API开发规范，将有助于构建更安全、高效的车载应用，为未来智能汽车生态的发展做出贡献。