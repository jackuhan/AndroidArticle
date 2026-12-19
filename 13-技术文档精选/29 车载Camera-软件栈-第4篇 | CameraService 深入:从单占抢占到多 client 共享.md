https://mp.weixin.qq.com/s/E2AroEw-elhYN2R3fjLkig

> **导读**：写车载相机应用，多半撞过两类报错——相机被别的应用抢占（`onDisconnected`），或者相机根本打不开（`ERROR_CAMERA_DISABLED`）。这两件事的裁决，都发生在一个应用从不直接打交道的进程里：**cameraserver / CameraService**。本篇深入这个服务层，按"内部架构 → 争用仲裁 → 多 client 共享 → 访问资格"拆开它，重点落在车载最关键的两件事：**多方共用一颗相机，以及安全相机的特权**。类名、方法均以 AOSP 源码与 AAOS 官方文档为准（链接见文末）。

***

> **阅读前提**
>
> - **系列内**：承接第2篇《相机全链路》（一次请求如何跨三进程走完，框架 AIDL / HAL AIDL 两套接口）与第3篇《Camera2 核心》（应用侧的能力与逐帧控制）。本篇深入那三进程中间的**服务层：CameraService**。
>
> - **系列外**：需要一点 **Binder**（跨进程调用）、**AIDL**（接口定义语言）、**进程状态 procState**（ActivityManagerService 为每个进程标注的前台/后台重要性）、**AppOps**（运行时权限记账）——不熟悉时按字面理解即可。

写车载相机应用，多半见过这两类报错：一类是 `onDisconnected`「Camera has been disconnected」——相机被其他 client 抢占；另一类是 `onError` 携 `ERROR_CAMERA_DISABLED`、甚至直接 `SecurityException`——相机根本无法打开。相机本身连接正常，为什么会打不开、或被断开？

答案在一个应用从不直接打交道的进程里：**cameraserver**，以及它内部的 **CameraService**。它统一管理相机的访问，决定一颗相机**被哪个 client 占用、能否被多方共用、以及如何避免被驱逐或禁用**。这一篇按"**内部架构 → 争用仲裁 → 多 client 共享 → 访问资格**"的顺序拆开这个服务——重点落在车载最关键的两件事：**多方共用一颗相机，以及安全相机的特权**。

> 本篇类名、接口、方法均以 AOSP 源码（`frameworks/av/services/camera/libcameraservice`）与 AAOS 官方文档为准（链接见文末），锚定 **Android 16 / AAOS 16**。

***

## 一、内部架构：CameraService 与核心组件

先把服务层这一圈组件与关系铺开——**这套架构手机与车载是同一套**（通用基础），车载的特殊都建立在它之上，后面几节展开。

应用侧的 Camera2 调用跨进程落到 **cameraserver 进程**里的 **CameraService**（native C++，`CameraService.cpp`；Android 8 Treble 之后与 system\_server 分家、独立成进程）。为什么需要一个独立进程集中管理？因为**相机是受限的共享硬件**——车上需要用相机的不止一个（相机应用、倒车、行车记录、DMS……），它们各自使用不同相机、或先后争用同一颗，多颗相机又共用 ISP 与带宽。"哪个能打开、占用哪颗、争用同一颗时谁优先"，都需要一个统一的系统服务集中裁决。

一次打开在服务内部串起一条对象链：`ICameraService::connectDevice()`（应用的 `openCamera` 落到此处）→ 服务为这次连接创建一个 \*\*`CameraDeviceClient`\*\*（这台已打开设备在服务侧的代表，接收其后的 `submitRequest`）→ 它持有一个 \*\*`Camera3Device`**（抽象一台 HAL3 设备）→ 其内部的 **`RequestThread`** 将请求持续下发到 HAL。此外还有两个关键组件：**`ClientManager`\*\*（管理所有活动 client、执行争用仲裁）与 \*\*`CameraServiceProxy`\*\*（位于 system\_server 侧，将进程 procState 优先级传入）。

![](assets/image_040_596c33aba305.jpg)

**记住这条链：`CameraService → CameraDeviceClient → Camera3Device → RequestThread`，`ClientManager` 在旁决定哪个 client 能占用。下面三节，就是 CameraService 把关的三件事——先是最关键的争用与共享，再是访问资格。**

***

## 二、争用仲裁：单占、优先级与驱逐

有资格打开，不等于能够占用。一颗相机默认**单占**——两个应用争用同一颗，由谁占用、谁被断开？做这个裁决的是 \*\*`ClientManager`\*\*（`utils/ClientManager.h`）。它管理所有活动 client，用两个属性裁决：

- **priority（优先级）**：来自**进程重要性**。CameraService 不自行判断，而是从 **ActivityManagerService** 取得进程 **procState**（前台 / 可感知 / 后台……），在服务内部换算为优先级——**前台高、后台低**。这条 procState 由 **`CameraServiceProxy`** 从 system\_server 传入 cameraserver。

- **cost（资源开销）**：该 client 占用的相机资源成本，用于多相机 / ISP 容量约束。

新 client 连入时，`ClientManager` 用 **`wouldEvict()`** 计算需要驱逐哪些 client。规则三条（`ClientManager.h` 头注释原文，译）：

1. **同一颗相机（同 key）**：新 client 打开一颗已被占用的相机，**两者中较低优先级的一方被移除**。

2. **冲突相机（conflicting keys）**：与新 client 冲突的，**优先级同等或更低的被移除**。

3. **总成本超上限**：**cost 非零、优先级同等或更低、且属不同 owner 的 client，按 LRU 顺序被驱逐**，直至腾出空间。

此处有一个**容易记错的点**：三条规则的措辞并不一致。争用**同一颗相机**（最常见的场景）是"**较低优先级的一方出局**"（严格更低）；只有**冲突相机**与**成本超限**两种，才是"**同等或更低**"——那两种情形下优先级持平也可能被 LRU 淘汰。不要把后两种的"同等亦移除"套用到"争用同一颗"上。

往 `ClientManager` 内部再看一层，这套仲裁其实相当简洁。它把每个活动 client 存为一个 **`ClientDescriptor`**——其中包含 `key`（哪颗相机）、`cost`（资源成本）、`priority`（由 procState 换算的优先级）、`ownerId`（所属进程）、`conflicting`（冲突相机集合），以及一个 `sharedMode` 标志（下一节使用）；这些描述符按 **LRU 排在一个向量中，最近使用的置于末尾**。核心方法 **`wouldEvictLocked(newClient)`** 遍历现有描述符，按上述三条规则挑出需要驱逐者，返回一个驱逐列表。它有一个**巧妙的返回约定**：若计算结果是**新 client 本身不应进入**（例如它去争用一颗被更高优先级占用的相机），返回列表中放入的**就是新 client 自己**。上层 `addAndEvict()` 检查列表首元素是否为新 client：若是，直接拒绝；否则将列表中的旧 client 逐个移除（触发 `onClientRemoved`），再纳入新 client。而 `cost` 配合 `mMaxCost`（默认 100）使用：多颗相机的总成本超过上限时，才按"成本 + 优先级 + LRU"驱逐——这正是"并发能打开多少颗"所受的约束。

被 `wouldEvict()` 选中的 client，服务侧断开其设备连接，应用侧即收到 `onDisconnected()`——日志中的 "The camera device has been disconnected"（`CAMERA_DISCONNECTED`）。**相机本身正常，是被更高优先级的 client 驱逐了。** 一次抢占的内部时序如下：

![](assets/image_041_1708dc64186d.jpg)

**争用仲裁：`ClientManager` 按进程优先级（procState）+ cost + LRU 裁决——争用同一颗相机时较低优先级的一方出局。想避免被断开，就让自身进程优先级（前台）高于对手；`CAMERA_DISCONNECTED` 的服务侧成因即在于此。**

***

## 三、多 client 共享：从抢占到共存

上一节的抢占是**零和**的——同一颗相机同一时刻只能归一个 client。手机场景够用（一次一个相机应用），但**车载天生需要多方同时使用一颗**：行车记录在后台持续录制、环视在中控显示、感知算法在读取、DMS 在取流——它们需要**同时访问同一颗相机，而非互相驱逐**。这是车载相机服务与手机最本质的区别，也是本篇的重点。

AAOS 的答案是**多 client 共享（`openSharedCamera`，Android 17 起，比本系列锚定的 Android 16 新一档）**：多个 client 以共享模式连上同一颗相机，服务按优先级选出一个 **primary**，其余为 **secondary**——

- **primary**（优先级最高、通常为前台）：可创建 capture 请求、可修改 capture 参数（曝光、帧率）。

- **secondary**：**不能创建请求、不能修改参数**，只能通过 `startStreaming` / `stopStreaming` 控制取流的启停。

- 参数取用：secondary 取流使用**默认预览模板参数**；一旦 primary 在取流，服务即使用 **primary 指定的参数**。

- 共享会话开哪些输出流（分辨率、格式），由 **`shared_session_config.xml`** 配置定义。

```
// AAOS：以共享方式打开，同一颗相机可被多个 client 同时连上manager.openSharedCamera(cameraId, executor, new CameraDevice.StateCallback() {    @Override public void onOpened(CameraDevice device) {        // 能否修改 capture 参数，取决于自身是否为 primary    }    @Override public void onDisconnected(CameraDevice device) {}    @Override public void onError(CameraDevice device, int error) {}});
```

服务内部如何实现这套共存？关键就在上一节那个 `ClientDescriptor` 的 **`sharedMode` 标志**——`ClientManager` 借它区分"共享 client"与"普通 client"：**多个共享 client 之间不触发驱逐**，因此能共存于同一颗相机（仍是第二节那套仲裁，只是共享标志让它们彼此放行）。共享会话本身是一个专门的 **`CameraSharedCaptureSession`**（创建会话需使用 `SESSION_SHARED` 类型）。谁是 primary 由优先级**动态**决定：`onOpenedInSharedMode` 回调告知每个 client 自身是 primary 还是 secondary；当更高优先级的 client 加入 / 退出、导致 primary 易主时，触发 `onClientSharedAccessPriorityChanged`。secondary 不能创建请求，改用 `startStreaming(surfaces)` / `stopStreaming` 控制自身那几路取流；服务以 **primary 的 capture 参数驱动设备**，secondary 仅在自身的 surface 上接收帧。

需要注意：**共享并未取消抢占**。当一个更高优先级的 client 以"**普通模式**"（非共享）打开这颗相机，服务会**驱逐所有共享 client**——共存是共享 client 之间的事，普通模式的抢占（第二节那套）依然生效。把这套共享的建立与 primary 易主摆成时序，即一目了然：

![](assets/image_042_867f73acbd07.jpg)

**多 client 共享（`openSharedCamera`）把手机默认的"抢占"改为"共存"：primary 调参、secondary 只取流，后台 DVR 与前台 app 共用一颗而不互相驱逐——这是车载相机服务区别于手机的核心。但以普通模式打开仍会驱逐所有共享 client。**

***

## 四、访问资格与安全相机

争用之外还有一道门：**在争用之前，是否有资格打开？** CameraService 在打开设备前会执行一遍 **`validateClientPermissionsLocked()`**，检查三项：`CAMERA` 权限（缺失则 `SecurityException`）、AppOps（`OP_CAMERA`，被收回也无法打开）、以及**相机隐私开关**。

**相机隐私开关**是 Android 12 起的系统级 sensor privacy（快捷设置中一键"关闭相机访问"）。一旦开启，CameraService 收到 `SensorPrivacyPolicy::onSensorPrivacyChanged`、执行 \*\*`blockAllClients()`\*\*，相机对所有应用不可用；此时打开，回调为 `onError · ERROR_CAMERA_DISABLED`。设备策略（`DevicePolicyManager.setCameraDisabled()`，如 MDM 管控）同样走这条、报同一错误。

于是"相机打不开 / 被断开"可以对号入座——**看报错即知哪一关未过**：

应用侧现象

成因

`SecurityException`

无 CAMERA 权限 / AppOps 被收回

`onError · ERROR_CAMERA_DISABLED`

相机隐私开关 / 设备策略禁用

`onError · ERROR_CAMERA_IN_USE`

 / `MAX_CAMERAS_IN_USE`

相机被占用 / 打开的相机过多

`onDisconnected · CAMERA_DISCONNECTED`

被更高优先级 client 抢占（见第二节）

而这道资格门，车载为**安全相机**开了三处特例——正是本节的车载重点：

- **系统相机（`SYSTEM_CAMERA`）**：车外安全相机被标记为 system camera，**普通应用枚举不到、也无法打开**，仅持 `android.permission.SYSTEM_CAMERA` 的特权系统应用可用。

- **Headless System User（`CAMERA_HEADLESS_SYSTEM_USER`）**：安全应用可以 \*\*User 0（无界面系统用户）\*\*身份取流，**不随多用户切换而中断**——切换用户时，倒车影像不能黑屏。

- **隐私白名单（`camera-privacy-allowlisted-app`）**：OEM 在 `etc/sysconfig` 将倒车这类安全应用加入白名单（需 `CAMERA_PRIVACY_ALLOWLIST` 权限），**用户无法对其开启隐私开关**——官方原文："OEM 需要相机访问以保障安全"。

**资格门检查权限 + AppOps + 隐私开关，`ERROR_CAMERA_DISABLED` 即出自此处——与被抢占（`CAMERA_DISCONNECTED`）是两回事。车载为安全相机开了三处特例：系统相机、Headless System User、隐私白名单，使其不被普通权限、用户切换、隐私开关挡住。**

***

## 五、关键 API 速查

一张表汇总本篇涉及的接口、权限、错误码与服务内部方法（代码位置除标注外，均位于 `frameworks/av/services/camera/libcameraservice/`）：

类别

关键 API / 常量

说明

框架 AIDL

`ICameraService`

（`connectDevice`）/ `ICameraDeviceUser`（`submitRequest`）/ `ICameraDeviceCallbacks`

应用 ↔ 服务的接口

打开

`CameraManager.openCamera`

 / `openSharedCamera`（共享）

普通打开 / 共享打开

共享（AAOS）

`CameraSharedCaptureSession`

（`SESSION_SHARED`）· `startStreaming` / `stopStreaming` · `onOpenedInSharedMode` · `onClientSharedAccessPriorityChanged` · `shared_session_config.xml`

共享会话、secondary 取流、primary 定/易主回调、共享流配置

车载权限

`SYSTEM_CAMERA`

 / `CAMERA_HEADLESS_SYSTEM_USER` / `CAMERA_PRIVACY_ALLOWLIST`

系统相机 / 无界面用户取流 / 隐私白名单

车载特性

`AUTOMOTIVE_LOCATION`

 / `AUTOMOTIVE_LENS_FACING` / `LENS_POSE_*`

相机的车身位置、朝向、姿态（环视分路 / 多摄标定）

错误码

`ERROR_CAMERA_DISABLED`

 / `ERROR_CAMERA_IN_USE` / `MAX_CAMERAS_IN_USE` / `CAMERA_DISCONNECTED`

对号入座见第四节表

服务内部

`CameraDeviceClient`

 · `Camera3Device` · `RequestThread` · `ClientManager`（`ClientDescriptor` · `wouldEvict` · `addAndEvict`）· `validateClientPermissionsLocked` · `blockAllClients`

架构与仲裁的实现点

***

## 小结

CameraService 是相机访问的集中管理者：一次打开在其内部串起 `CameraDeviceClient → Camera3Device → RequestThread`，`ClientManager` 决定哪个 client 能占用。它把关的几件事，对车载轻重不同——

- **争用仲裁**（谁占用、为何被断开）：按 procState 优先级抢占，争用同一颗时较低优先级出局；

- **多 client 共享**（车载核心）：`openSharedCamera` 把"抢占"改为"共存"，primary 调参、secondary 取流；

- **访问资格与安全相机**：权限 / 隐私门，加上车载为安全相机开的三处特例。

一句判断：**不要把手机的"单占 + 抢占"模型套用到车载。** 车载相机需要多方共用、需要安全常驻——这些无法在应用层绕过，是服务层这个 CameraService 替你管理的。

`CameraService` 内部再往下，就是厂商 HAL 在芯片上的实现——那是本系列后续要打开的一层。

***

## 参考资料

- Android Camera 架构 — source.android.com：CameraService、CameraProvider、HAL 分层。

- CameraService / ClientManager 源码 — Android Code Search：`CameraService.cpp`、`utils/ClientManager.h`（`wouldEvict` 驱逐规则头注释）、`api2/CameraDeviceClient.cpp`。

- 多 client 共享相机 — AAOS 官方：`openSharedCamera`、primary / secondary、`shared_session_config.xml`。

- Android Camera Service（ACS）— AAOS 官方：系统相机、Headless System User、隐私白名单、车身位置感知。

- CameraDevice.StateCallback — developer.android.com：错误码常量。

***

如果觉得有帮助，欢迎点赞、在看、转发三连。

> 这是《车载Camera·软件栈》系列第 4 篇。如果你在做车载摄像头、Android / QNX 相机开发，欢迎关注追更。

***

**系列导航**：《车载Camera·软件栈》讲应用层如何拿到摄像头画面、软件栈如何分层；另一个系列《车载Camera·技术全栈》讲一帧数据怎么流（硬件 → 驱动 → 框架 → 跨 VM 共享）。公众号点「合集」看全部。
