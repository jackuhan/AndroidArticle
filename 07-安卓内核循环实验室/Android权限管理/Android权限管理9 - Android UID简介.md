原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483955&idx=1&sn=e3500db85c8de9bd897b136ec4fd2690&chksm=c3d6b776f4a13e60c690eacddcb7eae861c7547a63de5542f7ca1d03382a342572771d098092

# Android权限管理9 - Android UID简介

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-08-12 20:26

![封面图](Android权限管理9_-_Android_UID简介_img_01.jpg)


> 在 Linux 系统中，UID（User Identifier）用于区分不同的物理用户（如 root、admin）；而在 Android 的世界里，Google 巧妙地借用了这套机制，将其改造为**“单用户操作系统，多应用沙箱”**的安全架构。本文将深入拆解 Android UID 的底层原理、计算公式、权限隔离机制以及其实战调试方法。

## 一、 什么是 Android 应用 UID？

在传统的 Linux 操作系统中，不同用户拥有不同的资源访问权限。而 Android 将每一个安装到系统中的 **App 抽象为 Linux 系统里的一个独立“用户”**：

- **安装分配**：应用在首次安装时，系统的 `PackageManagerService` (PMS) 会为其分配一个唯一的 UID。
- **进程隔离**：当应用启动时，其所有组件（Activity、Service 等）均运行在分配了该 UID 的独立进程中。
- **默认沙箱**：依托 Linux 内核级的文件权限和进程隔离，Android 实现了默认的应用沙箱（Application Sandbox）机制。

简单来说，**UID 就是应用在 Android 操作系统底层通行的“身份证”**。

## 二、 UID 的分配规则与计算公式

### **1. 基础 AppId 分配范围**

**Android 系统的 UID 划分了严格的区间范围（定义在 **`android.os.Process`** 中）：**

| **UID 范围 / 常量** | **对应身份** | **说明** |
| --- | --- | --- |
| **0 (**`ROOT_UID`**)** | **Root 用户** | **拥有系统最高权限** |
| **1000 (**`SYSTEM_UID`**)** | **系统核心服务** | `system_server`    及核心系统应用 |
| **2000 (**`SHELL_UID`**)** | **ADB Shell** | **通过 ADB 命令行执行的身份** |
| **10000 (**`FIRST_APPLICATION_UID`**)** | **普通 App 起始 UID** | **第三方应用分配的起点** |
| **19999 (**`LAST_APPLICATION_UID`**)** | **普通 App 终点 UID** | **应用 ID 上限** |

> 表中列出的这些常量值，其核心身份是 `UID`，在默认（UserId=0）场景下，它们在数值上等同于 `AppId`

### 2. 多用户与应用分身场景下的 UID 计算公式

随着 Android 支持多用户（Multi-user）、工作资料（Work Profile）以及厂商常见的“应用分身”功能，同一个 App 在不同用户/分身下需要隔离。

系统引入了 ****UserId****（用户 ID）与 ****AppId****（应用 ID）的概念，计算公式如下：

- **主用户（Owner/User 0）：**`UserId = 0`

- 若 AppId 为 `10086`**，则其 ******** (显示为 **`u0_a86`**)。**

- **分身/工作资料用户（User 10）：**`UserId = 10`

- 同样的 App，在分身下的 **(显示为 **`u10_a86`**)。**

通过这种设计，系统无需为分身应用重新申请 AppId，直接在底层从 UID 维度实现了多用户间的数据与进程隔离。

## 三、 UID 的核心职责与底层安全拦截

在 Android 运行期，UID 贯穿了从 Java 框架层到 Linux 内核态的全链路安全防御：

```
+-------------------------------------------------------+
|                应用层 (Application)                    |
+-------------------------------------------------------+
                           |
                           v
+-------------------------------------------------------+
|  框架层 (Framework): PMS / PermissionManagerService    |
|  - 校验动态权限与 AppOps                                |
+-------------------------------------------------------+
                           |
                           v (切换 UID)
+-------------------------------------------------------+
|  内核态 (Linux Kernel Layer)                           |
|  - POSIX 文件权限 (rwxrwx---)                          |
|  - SELinux (Domain Transition & Context)              |
|  - eBPF (网络 Sock 过滤 / ACCESS_LOCAL_NETWORK)        |
+-------------------------------------------------------+
```

### 1. 进程身份标识与运行隔离

当应用启动时，系统通过 `Zygote` 进程 `fork` 出应用子进程，并调用系统原生函数 `setuid()` 与 `setgid()`，把进程身份强制切换为应用对应的 UID。进程一旦降权为普通 UID，就无法跨越沙箱去读取其他 UID 进程的内存。

### 2. 私有存储资源的防越权保护

应用的私有数据目录（如 `/data/data/<package_name>/`）在创建时，其 POSIX 属主（Owner）被标记为该应用的 UID：

```
drwx------ 1 u0_a86 u0_a86 4096 /data/data/com.example.myapp
```

只有匹配的 UID 才能对该目录进行读写，非授权 UID 在文件系统底层就会被直接拒绝（`Permission Denied`）。

### 3. 结合 SELinux 与 eBPF 实现内核级强管控

- SELinux：UID 是 SELinux 进程安全上下文（Security Context）绑定的重要依据，决定了进程能访问哪些内核节点。
- eBPF 网络拦截：例如在最新的 Android 版本中，局域网访问权限（`ACCESS_LOCAL_NETWORK`）采用内核级 eBPF 挂载。系统将 UID 的权限状态写入 BPF Map，当应用调用 `connect()` 建立 Socket 时，eBPF 程序在内核协议栈直接读取当前进程的 UID 进行零开销拦截。

## 四、 历史遗留：sharedUserId 的演进与废弃

在早期 Android 版本中，开发者可以在 `AndroidManifest.xml` 中配置 `android:sharedUserId`：

```
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
  package="com.example.appA"
  android:sharedUserId="com.example.shared">
```

### 1. 曾经的作用

如果两个 App 声明了相同的 `sharedUserId` 且使用相同的数字签名，系统会为它们分配相同的 UID。

- 优势：两个 App 可以直接互相访问私有目录文件、共享进程与内存。

### 2. 为什么 Google 决定全面废弃它？

- 打破沙箱原则：违背了“一个 App 一个沙箱”的安全设计初衷。
- 权限膨胀风险：若 App A 申请了摄像头权限，共享 UID 的 App B 可能会间接获得越权调用能力。
- 维护与升级难题：更改 `sharedUserId` 会导致应用升级时 UID 发生变更，进而失去对原有私有文件的访问权。

提示：从 Android 10 (API 29) 开始，`sharedUserId` 被标记为废弃（Deprecated）。官方推荐使用 FileProvider、ContentProvider 或 AIDL 跨进程通信来替代共享 UID。

## 五、 实战：如何在开发与调试中查看 UID？

在日常开发、安全测试或性能分析时，可以通过以下 ADB 命令快速排查 UID 状态：

### 1. 查看运行中进程的 UID 与 SELinux 标签

```
adb shell ps -AZ | grep com.example.myapp
```

*输出示例：*

```
u:r:untrusted_app:s0:c86,c256  u0_a86  31024  1200  com.example.myapp
```

（其中 **`u0_a86`** 即代表 `UserId=0`, `AppId=86`，实际 UID 为 `10086`）

### 2. 通过 dumpsys 查看 PMS 记录的静态 UID

```
adb shell dumpsys package com.example.myapp | grep userId
```

*输出示例：*

```
userId=10086
```

### 3. 查看应用私有文件的属主信息

```
adb shell su -c "ls -ld /data/data/com.example.myapp"
```

*输出示例：*

```
drwx------ 1 u0_a86 u0_a86 4096 2026-08-12 10:00 /data/data/com.example.myapp
```

## 六、 总结

Android 的安全模型之所以坚如磐石，正是因为它没有“重造轮子”，而是把 Linux 数十年积累的成熟 UID 隔离机制与现代沙箱架构（SELinux、AppOps、eBPF）有机结合在一起：

1. UID 是身份卡：贯穿进程隔离、文件权限、网络防护全链路。
2. 多用户公式：通过 巧妙支持多账号与分身。
3. 拥抱现代架构：弃用 `sharedUserId`，收敛权限边界，让系统更加安全可控。

理解 UID，是深入理解 Android 权限管理、沙箱机制以及系统安全防护的基础。
