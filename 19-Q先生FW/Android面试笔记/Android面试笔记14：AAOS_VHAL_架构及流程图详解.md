原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NDQ3OTI1Mg==&mid=2247483856&idx=1&sn=876c3b1566c010cc356c371b5457a371&chksm=f40bf12bc37c783d03656ec6918023e018b324407d4250bb4257d74ad405da0fe7795f62373b

# Android面试笔记14：AAOS_VHAL_架构及流程图详解

公众号：Q先生的奇思妙想 | 作者：Q先生的感恩 | 发布时间：2026-11-23 17:30

![封面图](Android面试笔记14：AAOS_VHAL_架构及流程图详解_img_08.jpg)


AAOS 系统 VHAL

架构图及流程图

Vehicle HAL · 车辆属性 · 订阅与事件上报机制深度解析

技术文档

# 1  概述

AAOS（Android Automotive OS）中的 VHAL（Vehicle Hardware Abstraction Layer）是连接 Android 框架与车辆硬件（CAN、LIN、以太网等车载总线）的核心抽象层。它把车上异构的信号抽象成统一的"车辆属性（Vehicle Property）"，让上层应用通过一套 API 即可读写车速、空调温度、车门状态等数据，而无需关心底层总线协议。

核心设计思想：上层（Car App / CarService）通过 Binder 调用 VHAL 的 get/set 接口下发控制指令；底层状态变化由 VHAL 通过 subscribe + onPropertyEvent 反向回调异步上报。控制下行与状态上行构成完整的双向通路。

## 1.1  关键特征

•统一抽象：车辆信号被建模为带 ID、类型、权限、变更模式的属性，屏蔽底层协议差异。

•跨进程：CarService 与 VHAL Daemon 分属不同进程，通过 Binder / HW Binder 通信。

•双向数据流：get/set 同步控制下行，subscribe/onPropertyEvent 异步状态上行。

•Vendor 可插拔：厂商只需实现属性配置表与各属性的读写逻辑即可接入 AAOS。

# 2  VHAL 整体架构

下图展示从 Car App 到车载 ECU 的完整分层，以及各层的核心职责与跨进程边界。

![](Android面试笔记14：AAOS_VHAL_架构及流程图详解_img_01.png)

图 1  AAOS VHAL 整体分层架构

分层职责：应用层通过 Car API 访问车辆能力；Car Framework（CarPropertyService）负责权限校验、配置缓存与事件分发；VHAL Client 是 Binder 代理；VHAL Daemon 由厂商实现，负责属性读写与底层总线适配。

# 3  核心概念

理解 VHAL 的关键是掌握"车辆属性"这一核心抽象，以及它的标识、分组、变更模式与数据结构。

![](Android面试笔记14：AAOS_VHAL_架构及流程图详解_img_02.png)

图 2  车辆属性核心概念

## 3.1  车辆属性（Vehicle Property）

车辆属性是 VHAL 的核心抽象，每个属性用一个 32 位整数 ID 唯一标识，按功能划分为 INFO、PERF、HVAC、BODY、POSITION、SENSOR、POWER、DIAGNOSTIC、ADAS 等属性组。

•Global 属性：areaId = 0，全车只有一个值，如车速、VIN。

•Zone 属性：用 areaId 区分多个实例，如左前门温度、主驾座椅加热。

## 3.2  变更模式与访问权限

| 变更模式 | 含义 | 典型属性 |
| --- | --- | --- |
| STATIC | 启动时读取一次，永不变化 | VIN、厂商、型号 |
| ON_CHANGE | 值发生变化时才上报 | 车门开关、档位、车锁 |
| CONTINUOUS | 按固定频率连续采样上报 | 车速、发动机转速 |

•访问权限：READ（只读，如车速）、WRITE（只写）、READ_WRITE（读写，如空调温度设定）。

## 3.3  核心数据结构 VehiclePropValue

struct VehiclePropValue {

int32_t prop;       // 属性 ID

int32_t area;       // 区域 ID（Global 属性为 0）

int64_t timestamp;  // 纳秒时间戳

union { int32/float/bool/string/vec ... } value;  // 值载体

};

属性配置（VehiclePropConfig）描述"属性是什么"（类型、权限、变更模式、范围），而 VehiclePropValue 描述"属性当前的值"。

# 4  关键接口

VHAL 接口从早期 HIDL 演进到 AIDL（Android 12+），核心方法如下表。

| 接口方法 | 作用 |
| --- | --- |
| getAllPropConfigs() | 获取 VHAL 支持的全部属性配置（类型 / 权限 / 变更模式） |
| getPropConfigs(propIds) | 获取指定属性的配置 |
| get(VehiclePropValue) | 同步读取属性值 |
| set(VehiclePropValue) | 设置属性值，写到底层硬件 |
| subscribe(callback, props) | 订阅属性变化（VHAL 2.0+ 引入） |
| unSubscribe(...) | 取消订阅 |
| IVehicleCallback::onPropertyEvent() | 属性变化事件上报回调 |
| IVehicleCallback::onPropertySetError() | 属性设置失败通知回调 |

#

# 5  核心流程详解

## 5.1  初始化与属性配置发现

CarService 启动后绑定 VHAL 并拉取全部属性配置，缓存后供上层做权限校验与属性存在性判断。

![](Android面试笔记14：AAOS_VHAL_架构及流程图详解_img_03.png)

图 3  初始化与属性配置发现流程

1.CarService 通过 getService("vehicle") 获取 VHAL 代理。

2.调用 getAllPropConfigs() 经 Binder 到达 VHAL Daemon。

3.VHAL Daemon 读取属性配置表，返回全部配置数据。

4.CarPropertyService 缓存配置，作为后续读写与校验的基础。

## 5.2  属性读取（get）

get 是同步调用，适合一次性读取属性当前值，完整链路如下。

![](Android面试笔记14：AAOS_VHAL_架构及流程图详解_img_04.png)

图 4  属性读取（get）流程

5.App 调用 CarPropertyManager.getProperty(propId, areaId)。

6.CarPropertyService 校验 READ 权限后，经 Binder 调用 IVehicle.get()。

7.VHAL Daemon 根据 prop 查找处理函数，通过 CAN/Socket 读取 ECU 数据。

8.填充 VehiclePropValue 并逐层返回给 App。

提示：高频数据不建议轮询 get，应使用下面介绍的 subscribe 订阅机制。

## 5.3  属性设置（set）

set 把控制指令下发到底层硬件，返回成功仅表示命令已下发。

![](Android面试笔记14：AAOS_VHAL_架构及流程图详解_img_05.png)

图 5  属性设置（set）流程

9.App 调用 setProperty()，CarPropertyService 校验 WRITE 权限。

10.VHAL Daemon 校验值的合法性（范围、类型）后，编码为 CAN 报文下发到 ECU。

11.ECU 执行后返回状态；最终执行结果通常由后续属性变化事件确认。

12.设置失败时通过 onPropertySetError() 回调通知客户端。

## 5.4  订阅与事件上报

这是 VHAL 最核心的异步机制：先建立订阅关系，再由 VHAL 在属性变化时主动回调客户端。

![](Android面试笔记14：AAOS_VHAL_架构及流程图详解_img_06.png)

图 6  订阅与事件上报流程

•订阅阶段：App 注册回调 → CarPropertyService 记录订阅 → VHAL 记录客户端的 BnVehicleCallback 与订阅属性表。

•上报阶段：底层信号变化 → VHAL 监听线程检测 → 按订阅表过滤 → 调用 onPropertyEvent() 回调 → 分发给所有订阅的 App。

•频率控制：ON_CHANGE 模式做变化去重；CONTINUOUS 模式按固定频率上报，避免总线风暴。

## 5.5  属性变更检测机制

•VHAL Daemon 内部有专门线程监听底层总线（socketCAN、厂商协议）。

•收到的报文被解析并映射为 Vehicle Property，再按 Change Mode 决定是否上报。

•上报时携带纳秒级时间戳，供上层做时序分析。

# 6  Vendor VHAL Daemon 实现组成

厂商实现的 VHAL Daemon 通常由接口实现、属性配置表、处理逻辑、订阅管理、监听线程与通信适配层组成。

![](Android面试笔记14：AAOS_VHAL_架构及流程图详解_img_07.png)

图 7  Vendor VHAL Daemon 内部组成

| 组件 | 职责 |
| --- | --- |
| IVehicle 接口实现 | 实现 get / set / subscribe / getAllPropConfigs |
| 属性配置表 | 声明本车支持的属性及元数据 |
| 属性处理逻辑 | 每个属性的读写实现，映射到底层信号 |
| 订阅管理 | 维护客户端回调列表与订阅关系 |
| 总线监听 / 上报线程 | 监听底层变化并触发 onPropertyEvent |
| 通信适配层 | CAN / LIN / SOME-IP / 私有协议适配 |

# 7  版本演进

| 阶段 | 主要变化 |
| --- | --- |
| VHAL 1.0（HIDL，Android 8.0） | 基础 get/set，属性配置固定 |
| VHAL 2.0（HIDL，Android 10） | 引入 subscribe 异步订阅、属性可变配置 |
| VHAL AIDL（Android 12+） | 从 HIDL 迁移到 AIDL，稳定性与兼容性更好，错误码细化 |
| 持续演进 | 支持更多属性组（ADAS、电池管理）、更细粒度权限控制 |

# 8  关键源码路径速查

hardware/interfaces/automotive/vehicle/          # HIDL/AIDL 接口定义

frameworks/base/car/                              # Car API / CarService

packages/services/Car/service/                    # CarService 实现

hardware/vendor//automotive/vehicle/      # Vendor VHAL 实现

vendor//.../vhal/                         # 厂商定制 VHAL