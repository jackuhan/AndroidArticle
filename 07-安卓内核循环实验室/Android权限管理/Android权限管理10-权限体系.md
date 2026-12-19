原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484300&idx=1&sn=52f33d2d620773ade98db02c0246e861&chksm=c3d6b6c9f4a13fdfcb52e300aeb286442efa87676c17290b8e6041c7b27777768ce0767b7231

# Android权限管理10-权限体系

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-10-05 00:00

![封面图](Android权限管理10-权限体系_img_05.jpg)


## 前言

本文把权限体系从定义到检查完整过一遍。第 1 章总体概览，说明权限是什么、生命周期怎么分段；第 2 章讲 protectionLevel 的基线与标志位，这是全部分类规则的来源；第 3 章讲授予，即权限记录怎么写进去，按四个授予来源展开；第 4 章讲检查，即每次访问怎么判定，覆盖三类判定者；第 5 章讲 sharedUserId 对权限记录和 SELinux 的影响；第 6 章用两组权限对比标志位组合的效果；第 7 章给出调试命令；第 8 章列出待验证的问题。

权限体系里"声明"与"授予"必须分开看。应用 manifest 的 `<uses-permission>` 只是申请，安装时系统把申请的权限逐条登记进包的权限记录；授予是系统或用户决定给不给的动作。两者可能相隔很久。dangerous 权限安装时只登记，授予要等用户首次使用时的弹窗。

## 1. 总体概览

### 1.1 权限的定义与解决的问题

每个应用运行在独立的沙箱中：拥有独立的数据目录与独立的 Linux 用户编号（uid），无法访问其他应用的文件与内存。该隔离由内核强制执行，应用与框架层均无法绕过。

应用的功能依赖沙箱之外的资源：拍照需要访问相机，通话需要访问 modem，浏览需要建立网络连接。这些操作都需要跨沙箱边界。权限（permission）是跨沙箱访问的授权机制：应用在 manifest 中声明所需权限，系统依据签名、安装位置或用户授权决定是否授予。

这套机制有两个要点。跨沙箱访问以权限记录为准，权限授予与否由 PackageManagerService 决定；访问时的检查不依赖授予阶段的结果缓存，每次都重新查，由各系统服务的 Java 代码、AppOps、SELinux 三处分别执行。

> PackageManagerService：包管理器，下文简称 PMS，system_server 中管理应用元数据与权限记录的服务。

### 1.2 权限的生命周期

权限的生命周期为：**定义 → 声明 → 授予 → 检查 → 撤销**。

- **定义**：framework 或权限所有方在自己的 manifest 中声明权限，标注 protectionLevel（保护等级）
- **声明**：应用在 manifest 中写 `<uses-permission>`，仅表示申请，不代表已获得
- **授予**：PMS 在安装、开机扫描、多用户创建时按 protectionLevel 逐项裁决；运行时权限等待用户授权
- **检查**：后续每次使用，由服务端、AppOps、SELinux 分别执行，不再区分保护等级
- **撤销**：用户或系统可收回权限，权限记录即时更新

![](Android权限管理10-权限体系_img_01.jpg)

图中上半部分为授予环节，在安装、开机等时机一次性完成；下半部分为运行时检查环节，在每次访问时执行。用户在设置中关闭权限的撤销路径只修改权限记录，不影响检查代码。

### 1.3 检查的两个阶段

权限检查分两个阶段。授予阶段的检查在特定时机一次性执行，依据 protectionLevel 裁决是否写入权限记录；运行时检查在每次访问时执行，向 PMS 查询授予状态，不重新走 protectionLevel 的裁决。两个阶段共用同一份记录，划分依据与检查者均不同：

| 阶段 | 检查者 | 检查代码位置 | 时机 | 是否依据 protectionLevel |
| --- | --- | --- | --- | --- |
| 授予检查 | PMS / PermissionManagerService | system_server | 安装、开机扫描、用户创建、OTA | 是，基线与标志位共同决定 |
| 运行时检查 | 服务端 Java 代码 | 各系统服务 | 每次 binder 调用 | 否 |
| 运行时检查 | AppOps | AppOpsService（system_server 内） | 带 appop 标志的操作发生时 | 否，仅由标志位决定是否介入 |
| 运行时检查 | SELinux | 内核 / native 守护进程 | 每次资源访问 | 否，与权限框架无关 |

第 2 章说明分类依据 protectionLevel 的结构，第 3 章展开授予阶段，第 4 章展开运行时检查阶段。

### 1.4 权限框架与 SELinux：两套独立的访问控制

Android 的访问控制包含权限与 SELinux 两套机制。权限记录保存在 system_server 的 Java 层；内核与 init 无法识别包名，也无法查询 system_server 中的权限记录，只能获取进程的 SELinux 标签。

> SELinux：Linux 的强制访问控制框架，给每个进程和资源分配标签，由内核和 native 守护进程执行检查。

因此文件、设备节点、系统属性、Binder 服务注册等资源的访问由 SELinux 管控。两套机制相互独立：权限框架以包与签名为判定对象，SELinux 以进程标签为判定对象。一次操作可能需要同时通过两套机制的检查。SELinux 检查的详细分析见第 4 章。

## 2. protectionLevel：基线与标志位

### 2.1 protectionLevel 的结构

每个权限的声明都带有 `android:protectionLevel` 属性。该属性的取值是基线等级与标志位的组合。源码树中的声明示例都在 `frameworks/base/core/res/AndroidManifest.xml` 里：

- INTERNET：`normal|instant`（:2385）
- CAMERA：`dangerous|instant`（:1973）
- ACCESS_FINE_LOCATION：`dangerous|instant`（:1595）
- WRITE_SETTINGS：`signature|preinstalled|appop|pre23|role`（:5013）
- WRITE_SECURE_SETTINGS：`signature|privileged|development|role|installer`（:5364）

其中 `|` 为**按位或**（bitmask）。取值结构为：一个基线等级加若干标志位。基线决定授予的主路径，标志位追加额外的授予路径或附加检查。基线只能有一个，标志位可叠加多个。

### 2.2 三个基线

| 基线 | 授予方 | 授予条件 | 授予时机 | 典型权限 |
| --- | --- | --- | --- | --- |
| normal | 系统 | 无附加条件，manifest 声明即授予 | 安装时 | INTERNET |
| dangerous | 用户 | 用户在弹窗或设置界面中授权 | 首次使用时 | CAMERA、ACCESS_FINE_LOCATION |
| signature | 系统 | 申请者与权限定义方签名同源 | 安装/开机扫描时 | CAMERA_HEADLESS_SYSTEM_USER（:2020） |

**normal** 级权限不涉及用户数据，比如网络、震动、壁纸，安装完成即自动授予，无需用户交互，用户亦不可撤销。

**dangerous** 级权限涉及用户数据，相机、定位都在此列。安装时仅登记申请，不授予；应用首次使用时由 PermissionController 向用户弹窗请求授权，用户同意后写入授权记录。弹窗 UI 的调用链在另一篇文档中分析。dangerous 权限通常也叫"运行时权限"，因为它要等应用运行起来、用户在弹窗里点头才授予，本文两种叫法混用，指的都是这个基线。

> PermissionController：系统权限管理界面应用。

**signature** 级权限检查申请者与权限定义方的签名是否同源：签名证书一致，或属于同一签名轮转谱系。全程无用户参与。

三个基线在安装扫描中的裁决流程见第 3 章。基线等级还包括 internal 与 system（如 AndroidManifest.xml:1991、:2001），不授予普通应用，internal 的裁决分支在第 3 章一并展开。

### 2.3 标志位

**标志位**扩展权限的授予对象：每个标志位对应一条额外的授予路径。各标志位的判定条件集中在 `shouldGrantPermissionByProtectionFlags`（PermissionManagerServiceImpl.java:3386-3499）：

| 标志位 | 含义 | 判定条件（源码行） |
| --- | --- | --- |
| privileged | 特权应用可获 | priv-app 目录 + 白名单 xml（:3392、:3414） |
| preinstalled | 预装应用可获 | 系统镜像内的应用（:3456） |
| pre23 | 旧应用直接授予 | targetSdk < 23（:3428） |
| appop | 授予后附加操作开关 | 不是授予路径，只附加运行时检查，见「AppOps 操作级开关」一节 |
| role | 持有对应角色可获 | 默认浏览器等，细节待验证 |
| knownSigner | 签名在信任清单可获 | 证书摘要匹配（:3460-3463） |
| development | 调试时经 `pm grant` 授予 | 扫描只维持已有授予，不新授（:3466-3470） |
| installer / setup / verifier 等 | 系统角色路径 | 已知包名匹配（:3437、:3471、:3448） |

以 WRITE_SETTINGS 为例，其 protectionLevel 为 `signature|preinstalled|appop|pre23|role`，对应五条授予路径，彼此为或的关系，满足其一即授予：平台签名匹配、预装应用、普通应用在设置界面打开"修改系统设置"开关、targetSdk 低于 23 的旧应用、持有对应角色。第三条是 appop 路径，见「设置页开关」一节。

privileged 标志位的两级判定、privapp 白名单的强制逻辑见「来源一的判定流程」一节。

### 2.4 各 protectionLevel 的申请路径

应用声明权限之后，每一类 protectionLevel 需要采取什么动作、能否获得授权，由下表汇总：

| protectionLevel | 应用侧动作 | 授予决定方 | 对应机制 |
| --- | --- | --- | --- |
| normal | 仅声明 `uses-permission` | 安装时系统自动授予 | 来源一的判定流程 |
| dangerous（runtime） | 声明 + 运行时调用 `requestPermissions`，用户在弹窗同意 | 用户 | 运行时弹窗申请 |
| signature / internal / privileged | 仅声明，普通应用没有申请入口 | 系统按规则 | 来源一的判定流程 |
| 带 appop 位，如 WRITE_SETTINGS、SYSTEM_ALERT_WINDOW | 声明 + 跳转设置页，由用户打开开关 | 用户 | 设置页开关路径 |
| 带 role 位 | RoleManager 发起角色请求，如设为默认电话应用 | 用户 | 用户授予的三种入口 |
| 带 development 位 | `adb pm grant` | 开发者 | 开发工具授予 |

**基本约束**是，dangerous 权限只在 manifest 中声明、运行时不请求，就不会被授予，只能经由运行时弹窗获得。

## 3.权限授予

### 3.1 权限授予的四个来源

授予按决定方分为四个来源。四个来源写入同一份权限记录，授予结果相同，差别只在触发者、时机与适用的权限范围。表中"适用权限范围"一列说的是能授的权限类型：

| 来源 | 决定方 | 时机 | 入口 | 适用权限范围 |
| --- | --- | --- | --- | --- |
| 系统按规则自动授予 | 系统 | 安装、开机扫描 | `restorePermissionState` | normal、signature、internal 及各标志位路径 |
| 用户授予 | 用户 | 运行时 | `grantRuntimePermission` | dangerous（runtime）、development、role |
| OEM 预授 | 设备厂商 | 用户创建、OTA 后 | `grantDefaultPermissions` | dangerous（runtime） |
| 开发工具授予 | 开发者 | 运行时 | `pm grant` / `pm revoke` | dangerous（runtime）与带 development 标志的权限 |

四个来源在时间轴上的先后与汇聚关系如下图，纵向为时间顺序，四条箭头汇入同一份权限记录：

![](Android权限管理10-权限体系_img_02.jpg)

- **记录唯一**：四个来源都写入 PMS 的同一份权限记录，运行时检查无法区分授予来自哪个来源
- **开机确认**：每次开机扫描，来源一读取持久化记录，把其余来源写入的运行时授予重新确认一遍（:2877-2881）；development 与 role 的已有授予也在此处得到保留（:2777-2780）
- **权限标记决定后续可变更性**：`FLAG_PERMISSION_SYSTEM_FIXED` 使用户侧的授予与撤销均被拒绝，仅 system uid 可撤销（:1445-1449、:1632-1637）；`FLAG_PERMISSION_POLICY_FIXED` 需调用方持有 `ADJUST_RUNTIME_PERMISSIONS_POLICY` 才能覆盖（:1342-1344）
- **授予与撤销对称**：撤销走 `revokeRuntimePermissionInternal`，类型限制与标记检查同授予路径（:1598-1599）
- **重新评估时机**：OTA 后系统指纹变化触发默认授予策略重跑（`PackageManagerService.java:4326`），开机扫描重算安装时权限

### 3.2 来源一：系统按规则自动授予

#### 3.2.1 判定流程

这个来源在应用安装、开机扫描、OTA 后系统指纹变化、新建用户四个时机起作用。裁决都集中在 `restorePermissionState`（PermissionManagerServiceImpl.java），对应用声明的每条权限逐个判定。normal、signature、internal 三个级别在这里完成判定；dangerous 级不在这里授予，只登记申请（:2817），留给运行时的用户授予。

**判定分三步**，先按级别分路，在各分支内完成判定，通过的记入准予名单，写入授予记录前还要查一次白名单。图中 ①②③ 标出三步各自的位置。

![](Android权限管理10-权限体系_img_03.png)

三步与图一一对应，由粗到细展开。

**①按级别分路**（:2768-2791）。每条权限按权限声明里写的 protection level 分成四条路径，级别决定走哪条：

- **normal**：`shouldGrantNormalPermission`（:2748）通过就直接授予，不查签名、标志位和白名单。
- **signature**：先由 `shouldGrantPermissionBySignature`（:3359-3384）查签名是否同源，不同源再看标志位，两者是"或"的关系（:2569-2575）。
- **internal**：不查签名，只看标志位（:2577-2579）。
- **dangerous（runtime）**：不授予，只登记申请（:2817），等运行时的用户授予。

signature 与 internal 分支内的判定展开如下。

查签名的是 `shouldGrantPermissionBySignature`。protection level 为 signature 的权限，比较应用签名和定义该权限的系统包是否同源，或两者存在证书轮换的信任链。源码注释列出五种通过情形（:3366-3374），分别是同证书集、证书轮换、`PERMISSION` 标志、共有证书、与系统包的签名关系。满足任一情形即通过；全部不满足时才轮到标志位检查。

查标志位的是 `shouldGrantPermissionByProtectionFlags`（:3386-3499），函数体是并排的标志位分支，每个分支先看权限带不带这个标志，再看应用够不够格，有一个分支成立即通过。privileged 和 oem 分支的门槛分两级，标志在分支入口先读出（:3390-3391）：

a. 先粗筛（:3392），权限带 privileged 或 oem 标志，且应用是系统包（`pkgSetting.isSystem()`）；

b. 再细查（:3414），带 privileged 的要求包在 priv-app 目录（`pkgSetting.isPrivileged()`），带 oem 的要求满足 oem 白名单。两级只看标志和安装位置，不查签名，签名同源的应用走签名检查那条路，不需要过这里。

分支里还有两条附带规则：系统包被 OTA 更新后，授予资格沿用原始包的属性（`isUpdatedSystemApp`，:3396-3412）；vendor/odm 分区的 priv-app 应用，权限未带 `vendorPrivileged` 标志会被拒（:3420-3426）。

**②进入准予名单**（signature、internal 分支各一处）。通过分支内判定的权限记入对应名单，即 signature 名单（:2569-2575）与 internal 名单（:2577-2583）。名单是中间结果，能否写入授予记录由第三步决定。

**③写入前的白名单检查**。进入准予名单不等于能写入。带 privileged 标志的权限还要查白名单，由 `checkPrivilegedPermissionAllowlist`（:3262-3318）在 `restorePermissionState` 里逐权限调用（:2562-2568），结果决定能否写入授予记录（:2770-2772、:2782-2783）。它只约束 signature 和 internal 里带 privileged 标志的权限，不在 priv-app 的包直接放行（:3271-3272）。行为由 `ro.control_privapp_permissions` 决定（RoSystemProperties.java:76-81）：

| 属性取值 | 白名单缺失时的行为 | 源码位置 |
| --- | --- | --- |
| disable | 跳过检查，正常授予 | :3264-3266 |
| log | 打印警告，正常授予 | :3303-3305、:3317 |
| enforce | 不授予，并记录违规 | :3306-3313、:3317 |

enforce 模式下，开机阶段（`!mSystemReady`，:3299）记录的违规若非空，`systemReady` 会抛出 IllegalStateException（:4394-4397），system_server 无法启动。平台包 `android`（:3268-3270）和被 OTA 更新过的系统包（:3287-3296）豁免检查。

三步全部通过后，才写入授予记录（:2793）。

#### 3.2.2 signature 与 privileged 组合时的白名单

| 包的属性 | 结果 |
| --- | --- |
| 签名同源，不在 priv-app | 授予，白名单直接放行 |
| 签名同源，在 priv-app | 权限已进白名单授予，enforce 下未进白名单拒绝 |
| 签名不同源，在 priv-app | 权限已进白名单授予，enforce 下未进白名单拒绝 |
| 签名不同源，不在 priv-app | 不授予 |

纯 signature 权限不带 privileged 标志，没有这步检查（:2771 的 `!bp.isPrivileged()` 恒真），priv-app 应用未进白名单也能获得授予。privileged 标志给 signature 权限增加的约束只有一条：应用在 priv-app 时，权限必须进白名单。ROM 定制中常见的失误是把应用放进 priv-app 目录、声明 protectionLevel 带 privileged 标志的权限，但未在 privapp-permissions xml 里申报这条权限；enforce 模式下它无法授予，严重时 system_server 开机抛出异常。

#### 3.2.3 其它标志位

前面三步只处理 normal、signature、internal、dangerous 四种基线。development、role、appop、instant 四个标志位也出现在权限声明里，但它们不参与这套判定，处理方式各不相同：

- **development 和 role**：这台设备上已经有这条权限的应用，扫描时保持授予不收回；但扫描不会新授。要新授只能从外部走运行时入口，development 权限用 `pm grant`，role 权限经角色授予进入运行时入口。典型例子：SYSTEM_ALERT_WINDOW 带 development 位，应用装好后用 `pm grant` 给它；设为默认电话应用时，角色框架连带授予电话相关权限。
- **appop**：不影响授予，影响每次使用时的检查。授予照常进行，运行时还要过一道 AppOps 的开关判定，详见「AppOps 操作级开关」一节。用户在设置页打开开关的申请路径见「设置页开关」一节。
- **instant**：授予和检查都照常，但临时应用（用完即删的免安装应用）声明的权限会被过滤掉一部分，见「授予与检查的衔接」一节。

#### 3.2.4 应用侧：只声明

应用侧唯一的动作是在 manifest 里写 `<uses-permission>` 声明，剩下的交给系统。安装和开机扫描时，`restorePermissionState` 按级别分路自动判定给不给。应用没有任何"申请"接口可调用。结果按权限级别分两种。normal 权限只要声明了就给；signature、internal 权限要满足条件才给，条件是签名与定义该权限的系统包同源，或者应用装在 priv-app 目录。普通应用从商店装进 `/data`，签名不同源、也不在 priv-app，两个条件都不满足，声明了也拿不到。想实现同类能力，只能改用平台为此提供的公开接口，比如拿不到 WRITE_SECURE_SETTINGS 就用 `Settings.Global.putString` 这类公开 API 写自己能写的设置项。确需 signature 权限本身的，走 ROM 侧定制，把应用放进 priv-app 目录并申报白名单，或预装时用平台签名。

### 3.3 来源二：用户授予

#### 3.3.1 授予入口与类型限制

用户授予发生在应用运行之后，用户在三个地方做出决定，对应三种入口：

- 应用调 `requestPermissions` 触发的首次使用弹窗，用户点"允许"或"拒绝"，这是最常见的一种，完整链路下面展开；
- 系统设置的"应用权限"页，权限逐条列出，用户拨动开关改变授权，随时可改。弹窗被拒或选了"不再询问"后弹窗不再出现，这里是用户重新打开权限的唯一途径，应用用 `ACTION_APPLICATION_DETAILS_SETTINGS` 跳转引导；
- 选择默认应用时的连带授权，比如把某应用设为默认电话应用，角色框架连带授予电话相关的权限。

三种入口最后都调到同一个方法 `grantRuntimePermission`（PermissionManagerServiceImpl.java:1339），由它写入授权记录。

这个方法对权限类型有硬性限制，能通过的只有三类权限（:1410-1421），即基线为 dangerous 的权限、带 development 位的权限、带 role 位的权限，其余类型抛出 SecurityException，撤销同理（:1598-1599）。基线为 dangerous 的权限就是通常说的"运行时权限"，代码里 `isRuntime()` 直接比较基线是否等于 dangerous（Permission.java:221-224），不是一个独立的标志位。role 权限还需通过 `mayManageRolePermission` 检查（:1394-1395、:1414-1417）；hardRestricted 与 softRestricted 权限需满足豁免策略（:1456-1467）。这就是 `adb shell pm grant` 对 signature 权限无效的原因，它底层走的也是这个入口。

#### 3.3.2 运行时弹窗申请

`checkSelfPermission` 自查 → `requestPermissions` 发起申请 → `onRequestPermissionsResult` 处理结果。各步骤的实现如下：

1. `checkSelfPermission` 调用服务端按 uid 查询的接口，即第 4 章的 `checkUidPermission`，每次调用都经过一次 binder 通信，结果实时反映授权记录，应用不应缓存判定结果。
2. `Activity.requestPermissions`（`Activity.java:5776`）先做几项前置检查，targetSdk 低于 23 的应用不再弹窗，直接回调空结果（:5780-5784）；同一 Activity 存在未完成的请求时取消本次（:5789-5795）；短路开关启用时先查询每个权限的可申请状态，全部不可申请则不弹窗、直接回调拒绝（:5799-5834）。
3. 正常路径构造 `ACTION_REQUEST_PERMISSIONS` Intent，目标包名固定为 PermissionController（`PackageManager.java:7285-7292`），随后 `startActivityForResult` 启动（`Activity.java:5839`）。
4. PermissionController 的 GrantPermissionsActivity 展示弹窗；用户同意后经 `grantRuntimePermission` 写入授权记录，PermissionController 侧的入口是 `KotlinUtils.kt:805`。

#### 3.3.3 设置页开关（appop 位）

WRITE_SETTINGS、SYSTEM_ALERT_WINDOW、REQUEST_INSTALL_PACKAGES 这类带 appop 位的权限不走弹窗，用户授予发生在系统设置页。应用申请的方式是发起一个跳转系统设置页的 Intent，由用户自己在设置页里打开开关。整条链路分三步：

1. 自查。跳转前先确认当前状态，免得用户到设置页发现开关已经打开。查 `Settings.System.canWrite`（Settings.java:6998-7002），内部走 AppOps 的 `OP_WRITE_SETTINGS`；悬浮窗用 `Settings.canDrawOverlays`（Settings.java:4029-4033），走 `OP_SYSTEM_ALERT_WINDOW`，持有 SYSTEM_APPLICATION_OVERLAY 权限时直接放行。
2. 跳转。`ACTION_MANAGE_WRITE_SETTINGS`（Settings.java:1592）到 WRITE_SETTINGS 的开关页；`ACTION_MANAGE_OVERLAY_PERMISSION`（:1550）到悬浮窗开关页，可携带 `package:` URI 直达本应用的开关，省得用户在列表里找。
3. 用户在设置页打开开关。开关打开后，授予状态与 AppOps uid 模式同步，写入授权记录的入口仍是 `grantRuntimePermission`。AppOps 的逐操作判定与 mode 取值见「AppOps 操作级开关」一节。

#### 3.3.4 拒绝之后："不再询问"

用户在弹窗勾选"不再询问"，对应 GrantPermissionsViewModel 的 `DENIED_DO_NOT_ASK_AGAIN` 分支，给权限写入 `USER_FIXED` 标志（GrantPermissionsViewModel.kt:937-964）。此后应用再调 `requestPermissions` 不弹窗、直接回调拒绝。应用无法区分"从未申请过"和"被设为不再询问"，两种情况都只能发起跳转，让用户到设置页自己打开权限。硬受限权限同理，要等用户在设置中显式解除限制后才能通过运行时申请获得。

#### 3.3.5 授予之后的维持：一次性权限与自动回收

用户授予不是一劳永逸，有两种机制会把授出去的权限收回来：

- **一次性权限**：用户在弹窗选"仅本次允许"时写入 FLAG_PERMISSION_ONE_TIME（PackageManager.java:5432）。应用退到后台且相关操作不再发生时，系统自动收回。应用每次使用前应重新检查授权状态，不缓存结果。
- **自动回收**：应用长期未使用时，PermissionController 的自动重置机制撤销其运行时权限，用户下次使用需重新授予。重置周期等执行细节本文档未展开；撤销阶段的完整链路见 Android16 系列的权限撤销篇。

### 3.4 来源三：OEM 预授

dangerous 权限默认要等用户弹窗同意，但新手机开箱就有的拨号、短信应用不能一上来就挨个弹窗。OEM 预授解决的就是这个问题，设备厂商在出厂时预设权限，用户创建完成或 OTA 后由系统统一执行，跳过逐条弹窗。实现类是 DefaultPermissionGrantPolicy，入口 `grantDefaultPermissions`（`DefaultPermissionGrantPolicy.java:418-430`），内部按四种方式预授：

- **系统组件全量预授**：把"可信系统组件"声明的全部运行时权限一次性给齐。可信的判定条件是 priv-app、persistent、平台签名三者任一（`isSysComponentOrPersistentPlatformSignedPrivApp`，:1794-1813），执行在 `grantPermissionsToSysComponentsAndPrivApps`（:477）。授予时打上 `FLAG_PERMISSION_SYSTEM_FIXED` 标记（:1352-1355）
- **平台签名的系统应用**：单独预授通知权限（:432-445）
- **默认应用**：给默认电话、短信等角色应用授予角色必需的权限（:422）
- **XML 显式申报**：厂商在 `/etc/default-permissions/*.xml` 里逐条写明包名、权限名、授予与否，各分区均可放置（:424、:1535-1555）；``

触发时机有两个，新用户创建时（`PackageManagerService.java:4490`，`onNewUserCreated` 内）和 OTA 后系统指纹变化时重新评估（:4326）。

第一条路径打的 `FLAG_PERMISSION_SYSTEM_FIXED` 表示该权限是出厂决策，用户无法更改，设置界面中对应开关为禁用状态。

应用侧没有对应动作，预授在用户创建或 OTA 时由系统完成，应用既无法主动请求，也感知不到自己是被预授的。

### 3.5 来源四：开发工具授予

开发工具授予指 `adb shell pm grant` 和 `pm revoke`，底层共用 `grantRuntimePermission` 入口，因此受同样的类型限制，能授的只有基线为 dangerous 的权限和带 development、role 位的权限。这是调试阶段的常用手段。

应用侧的动作就是 adb 命令本身。基线不是 dangerous、又不带 appop 位的权限，弹窗和设置页开关都覆盖不到，其中带 development 位的，`pm grant` 是唯一的授予途径，典型是 WRITE_SECURE_SETTINGS（AndroidManifest.xml:5364）。SYSTEM_ALERT_WINDOW 同时带 development 和 appop 位（:4653），除 `pm grant` 外还有设置页开关路径。

### 3.6 未获授权的原因与处置

| 现象 | 原因 | 处置 |
| --- | --- | --- |
| 申请后仍拒绝，再申请无弹窗 | 用户选择了"不再询问"（USER_FIXED）或权限被固定 | 跳转设置页，由用户手动打开 |
| 普通应用申请 signature / internal / privileged 权限 | 该类权限没有申请路径 | 改用平台公开接口实现同类能力；确需权限本身时由 ROM 侧定制 |
| priv-app 仍未获得 privileged 权限 | 未进入 privapp 白名单 | ROM 侧把权限加入对应白名单文件 |
| `pm grant` 报错 | 目标不是 runtime / development / role 权限，运行时授予只收这三类 | 仅对带 development 位的非运行时权限使用 pm grant |

## 4. 权限检查

权限检查发生在每次访问时，读取的是授予阶段写入的权限记录，两阶段的划分见第 1 章。判定者有三类，分别是服务端按 uid 查询、AppOps 的操作开关、SELinux 的域裁决，相互独立，一次访问可能依次经过其中两类。前两类不依据 protectionLevel 裁决，normal、signature、privileged 权限在运行时走同一路径；SELinux 覆盖权限框架之外的资源，放在本章开头单独展开。

### 4.1 SELinux 检查：权限框架之外的资源

权限记录的检查依赖服务端 Java 代码调用 `checkPermission`。部分资源的访问路径不经过任何 Java 服务：内核中的文件与设备节点、init 管理的系统属性、servicemanager 管理的 Binder 服务注册。native 守护进程与内核无法查询 system_server 中的权限记录，只能获取进程的 SELinux 标签。此类资源由 SELinux 管控。

应用进程的标签分配链分三步：

![](Android权限管理10-权限体系_img_04.jpg)

**第一步**，签名证书映射到 seinfo，平台密钥对应 `seinfo=platform`（`system/sepolicy/private/mac_permissions.xml:50-52`）。**第二步**，seapp_contexts 按 uid 与 seinfo 决定进程落入哪个域，普通 uid 加 platform seinfo 落入 `platform_app`（`system/sepolicy/private/seapp_contexts:199`），uid 为 system（1000）时落入 `system_app`（:180）。

**第三步**，`.te` 规则文件定义该域可访问的资源。

> seinfo：SELinux 为签名分配的类别标记。domain：进程的 SELinux 标签。

两个已核实的例子：

1. **写系统属性**：`SystemProperties.set`（`SystemProperties.java:230`）经 JNI 向 init 发送请求，init 在 `CheckMacPerms` 中调用 `selinux_check_access(..., "property_service", "set")` 裁决（`system/core/init/property_service.cpp:169-183`，入口 `CheckPermissions` :505）。`system_app` 域持有 `set_prop(system_app, system_prop)` 授权（`system/sepolicy/private/system_app.te:43`）；`platform_app` 域仅持有几个 debug 属性的授权（`platform_app.te:44-54`）；`untrusted_app` 域被 neverallow 规则禁止（`app_neverallows.te:44-46`）。
2. **注册 Binder 服务**：servicemanager 在 add/find 服务时调用 `selinux_check_access`，class 为 `service_manager`（`frameworks/native/cmds/servicemanager/Access.cpp:130-152`）。untrusted_app 无法注册服务（`app_neverallows.te:36`）。

检查代码位于 Java 系统服务的，由权限框架管控；位于内核或 native 守护进程的，由 SELinux 管控。

### 4.2 运行时检查之一：服务端按 uid 查询

权限按包名授予，检查时服务端却拿不到包名，binder 事务只带调用方的 uid。要把访问者对应到权限记录，只能从 uid 入手，运行时查询入口因此是按 uid 的 `checkUidPermission`（PermissionManagerServiceImpl.java:1007）；按包名查询的 `checkPermission`（:936）是另一个入口，服务端处理请求时用不上。

> binder：Android 的跨进程通信机制，事务携带调用方的 uid 与 pid。

`checkUidPermission` 先用 uid 找到包（:1013）。权限状态按 userId 加 appId 两级索引（:4463-4468），查哪份记录由包的 appId 决定，查询用的 uid 也是从 userId 加包的 appId 重建的（:962）。包对象还带过滤所需的信息，普通包查调用方可见性，看不见的直接拒绝（:951-955）；共享 uid 的包改查调用方身份，instant 应用一律拒绝（:956-959）。判定本身只查一个授予位，`isPermissionGranted`（:990）为真即 GRANTED，为假即 DENIED，全程不读 protectionLevel。同一 uid 的多个包共享这份记录，sharedUserId 的权限共享效果就来自这一点，应用并入 uid 1000 后，检查命中的是该 uid 聚合的记录。

uid 上找不到包时，`getPackage(uid)` 返回 null（ComputerEngine.java:948-956），改查 `mSystemPermissions`（:1044-1063）。这张表是给 mediaserver 这类守护进程准备的，它们不装 apk、没有授予记录，权限由 ROM 在 platform.xml 里按 uid 指派，形如 `<assign-permission name="android.permission.MODIFY_AUDIO_SETTINGS" uid="media" />`（:163）。

以 SettingsProvider 为例。应用写 Global 或 Secure 表时，SettingsProvider 用 `enforceHasAtLeastOnePermission(WRITE_SECURE_SETTINGS)`（`SettingsProvider.java:1557、:1842`）拦截，底层是 `checkCallingOrSelfPermission`（:2153），查的就是 binder 送来的调用方 uid 的权限记录。

> SettingsProvider：Settings 数据的提供方，管控 Global/Secure/System 三张表的读写。

### 4.3 运行时检查之二：AppOps 操作级开关

部分能力在权限授予之外还需支持单独关闭：用户可能希望仅禁用某个应用的一项操作，而不撤销整个权限。AppOps 为此提供操作级别的控制。

每个操作有一个 **mode**（`AppOpsManager.java`）：`MODE_ALLOWED = 0`（:428）放行；`MODE_IGNORED = 1`（:435）静默跳过，调用方得到"操作未生效"的结果且不抛异常；`MODE_ERRORED = 2`（:442）抛出 SecurityException；`MODE_DEFAULT = 3`（:449）回退到该操作关联权限的授予状态；`MODE_FOREGROUND = 4`（:467）仅前台允许。

WRITE_SETTINGS 写 System 表的路径是标准案例（`SettingsProvider.java:1993-2005` 的 `mutateSystemSetting`）：

1. 先检查 WRITE_SECURE_SETTINGS（:1996），持有则直接放行
2. 未持有则检查 AppOps：`Settings.checkAndNoteWriteSettingsOperation`（`Settings.java:22012`）→ 检查 `OP_WRITE_SETTINGS`（`AppOpsManager.java:1007`）
3. 两项检查均未通过时拒绝请求并记录日志（:2002-2004）

设置界面中的"修改系统设置"开关控制的即该 appop 状态。该检查入口同样被 PowerManagerService（:6938）与 ActivityManagerService（:15141）使用。protectionLevel 中的 appop 标志位表示该权限附加 AppOps 检查。

干预 AppOps 检查结果即修改 mode，有三条路径：

- **adb 命令**：`appops get/set <包名> android:write_settings allow|ignore|deny|default`，用于调试
- **代码调用**：`AppOpsManager.setMode / setUidMode`，入口 enforce `MANAGE_APP_OPS_MODES`（`AppOpsService.java:2158、:4889-4894`）。该权限为 `signature|privileged`，仅平台签名且位于 priv-app 的调用方可持有，或通过 sharedUserId 并入 uid 1000 共享
- **权限授予状态自动同步**：带 appop 标志的权限在授予或撤销时调用 `appOpsManager.setUidMode(appOp, uid, mode)`（`PermissionManagerServiceImpl.java:3627-3669`），用户在设置中开启开关即驱动 op 变为 allowed

mode 为 IGNORED 时调用静默失败且无日志提示，易被误判为权限未授予，排查时应先用 `appops get` 确认状态。

### 4.4 运行时检查之三：SELinux 域裁决

内核与 native 守护进程管辖的资源由 SELinux 检查，判定对象是进程的域标签，与 protectionLevel 无关。检查代码位置与两个已核实的例子见「SELinux 检查」一节。

一次跨进程请求可能依次经过两项运行时检查：SELinux 先裁决进程间能否通信、资源能否访问，服务端再查询权限记录。两项检查是且的关系，任一层拒绝即失败，且互不替代：持有权限记录不能绕过 SELinux，SELinux 域也不能替代权限授予。

### 4.5 授予与检查的衔接

- 授予按 protectionLevel 划分，运行时检查不按：protectionLevel 决定权限如何进入记录，进入后运行时检查只读授予状态
- instant 标志位是运行时检查中唯一的例外：instant app 在 `checkSinglePermissionInternalLocked`（:994-997）中仍要求 `permission.isInstant()` 为真才返回 GRANTED，授予侧同样过滤（:2483、:3634）
- appop 标志位同时作用于两个阶段：授予侧提供一条设置页开关路径，见「设置页开关」一节；运行时侧决定是否附加 AppOps 检查
- SELinux 与两个阶段均无关：独立按域裁决，sharedUserId 改变的是这一侧的访问能力

## 5. sharedUserId 的作用机制：uid 变更与 SELinux 域映射

`android:sharedUserId="android.uid.system"` 的直接效果是应用与系统共用 uid 1000。经 seapp_contexts 的映射，进程落入 `system_app` 域（seapp_contexts:180），其在 SELinux 侧的可访问资源随之变化，比如可写 system_prop，见「SELinux 检查」一节。权限记录一侧，同 uid 的多个包共享一份授予记录，检查时按 uid 查询，见「服务端按 uid 查询」一节。

"加入该属性后才能调用 SystemProperties.set"的机制需要区分两层：生效原因是进程迁入 `system_app` 域（SELinux 侧），权限记录本身未变化。这也解释了在 WebView 冲突场景下，把数据载体换成 Settings.Global 的影响范围小于用 sharedUserId 更换进程身份：前者不涉及 SELinux 检查，后者改变进程的全部访问能力。

## 6. 案例：两组权限的对比

### 6.1 WRITE_SETTINGS 与 WRITE_SECURE_SETTINGS

| 维度 | WRITE_SETTINGS | WRITE_SECURE_SETTINGS |
| --- | --- | --- |
| protectionLevel | signature\ | preinstalled\ |
| 平台签名授予 | 是 | 是 |
| 商店安装的普通应用能否获得 | 能。用户在设置中开启 appop 开关 | 不能。没有用户开关路径，priv-app 白名单面向 ROM 预装，pm grant 只用于调试 |
| AppOps 检查 | 有（OP_WRITE_SETTINGS） | 无 |
| 可写的表 | Settings.System | Settings.Global / Secure |

**差异来自标志位组合**。WRITE_SETTINGS 的 appop 标志位提供用户手动开关路径，普通应用可通过该路径获得授权；WRITE_SECURE_SETTINGS 的标志位组合提供的都是系统侧授予路径。System 表自 API 17 起不再接受新 key，新设置项应放入 Global。

### 6.2 SystemProperties.set 与 Settings.Global

写系统状态的两种载体，检查机制不同：

| 写入方式 | SystemProperties.set | Settings.Global |
| --- | --- | --- |
| 检查层 | SELinux（init 裁决） | 权限记录（SettingsProvider 检查 WRITE_SECURE_SETTINGS） |
| 决定因素 | 进程的 SELinux 域 | uid 是否持有权限 |
| 平台签名的效果 | 间接：经 seinfo 落入 platform_app 域，还需 .te 中存在对应 set_prop 规则 | 直接：签名匹配即授予 |
| 是否 public API | 否（hidden） | 是 |

该对比即移除 sharedUserId 场景的选型依据：选用 Settings.Global 时，平台签名与预装两步即可完成授权，无需修改 sepolicy；继续使用 SystemProperties 时，需要靠 sharedUserId 保留 `system_app` 域，或为 `platform_app` 域新增 set_prop 规则。

## 7. 调试命令

```
# 授予结果
adb shell dumpsys package <包名> | grep -iE "versionCode|granted=true"

# 运行时权限的 flags（检查有无 SYSTEM_FIXED、USER_SET）
adb shell dumpsys package <包名> | grep -iA3 "runtime permissions"

# 手动授予 / 收回（development 路径）
adb shell pm grant <包名> android.permission.<权限名>
adb shell pm revoke <包名> android.permission.<权限名>

# AppOps 开关状态：查看与修改
adb shell appops get <包名> android:write_settings
adb shell appops set <包名> android:write_settings allow|ignore|deny|default

# SELinux 拒绝记录
adb shell dmesg | grep -i "avc.*denied"
```
