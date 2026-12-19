原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483877&idx=1&sn=98ce3553af7fe2ea83e650bb717341ec&chksm=c3d6b4a0f4a13db67ea214485c024860ecb9c4acdeaf33cb096083ab532a39fabac090b9e768

# Android权限管理7 - protectionLevel简介

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-07-23 22:30

![封面图](Android权限管理7_-_protectionLevel简介_img_01.jpg)


根据 Android 16（以及近代版本）的 AOSP 源码，特别是 `frameworks/base/core/java/android/content/pm/PermissionInfo.java` 中的定义，`protectionLevel` 的设计远比我们在开发者官网上看到的 `normal`、`dangerous` 复杂得多。

在底层源码中，`protectionLevel` 实际上是一个**位掩码（Bitmask）**，它由两部分组合而成：**基础保护级别（Base Protection Level）** 和 **附加标志位（Protection Flags）**。

其核心构成（`Base Level | Flags`）如下：

## 基础保护级别 (Base Protection Level)

系统通过 `PROTECTION_MASK_BASE`（掩码值 `0x0f`）来提取基础级别。一个权限**必须且只能**拥有以下四种基础级别之一：

1. `PROTECTION_NORMAL` (0)

- **对应 XML:**`normal`
- **说明:** 风险最低的权限。只要应用在清单中声明，系统在安装时就会自动授予，无需用户感知。

1. `PROTECTION_DANGEROUS` (1)

- **对应 XML:**`dangerous`
- **说明:** 涉及用户核心隐私（如相机、位置）。安装时不会自动授予，必须在运行时动态请求（Runtime Permission）。

1. `PROTECTION_SIGNATURE` (2)

- **对应 XML:**`signature`
- **说明:** 签名权限。系统仅在请求权限的应用与定义该权限的应用（或系统）拥有**相同开发者签名**时，才会在安装时自动授予。这是组件隔离的核心。

1. `PROTECTION_INTERNAL` (4)

- **对应 XML:**`internal`
- **说明:** 这是后期版本（Android 10+ 引入）新增的系统级 API 基础级别。它专门用于系统内部组件之间的授权，普通第三方应用完全无法获取。

> **注**：早期的 `PROTECTION_SIGNATURE_OR_SYSTEM (3)` 在源码中已被标记为 `@Deprecated` 并被废弃，系统在底层会自动将其转换为 `signature|privileged`。

## 附加标志位 (Protection Flags)

除了基础级别，源码中定义了大量的 Flag。这些 Flag 通过 `PROTECTION_MASK_FLAGS`（掩码值 `0xffffff0` 及以上）提取，通常与 `signature` 或 `internal` 结合使用，用于给特定场景开“绿灯”。

以下是源码中最核心、最常见的几个附加标志：

1. `PROTECTION_FLAG_PRIVILEGED` (0x10)

- **对应 XML:**`privileged` (旧版称为 `system`)
- **说明:** 授予存放在系统特权目录（如 `/system/priv-app`）下的预装应用。常与 signature 结合，即 `signature|privileged`，意味着你要么有系统签名，要么是核心预装应用才能获取。

1. `PROTECTION_FLAG_APPOP` (0x40)

- **对应 XML:**`appop`
- **说明:** 极其重要的标志，代表该权限受到 `AppOpsManager` 的双重管控。通常用于特殊权限（如悬浮窗、修改系统设置），必须通过系统设置专页引导用户开启。

1. `PROTECTION_FLAG_ROLE` (0x4000000)

- **对应 XML:**`role`
- **说明:** 与我们在上一节聊到的 `RoleManager` 深度绑定。如果权限带有此标志，说明只要应用被授予了某个特定的角色（如默认短信、智能助手），系统就会自动赋予该权限。

1. `PROTECTION_FLAG_DEVELOPMENT` (0x20)

- **对应 XML:**`development`
- **说明:** 开发测试权限。允许通过 ADB 命令行（`adb shell pm grant`）或者开发者选项直接授予应用，常用于 Mock Location 等调试场景。

1. `PROTECTION_FLAG_KNOWN_SIGNER`(0x8000000)

- **对应 XML:**`knownSigner`
- **说明:** 允许 OEM 或系统指定一组“受信任的签名”。如果应用的签名在白名单内，即使不是系统签名也能获取该权限（常用于将某些系统级能力开放给特定的合作伙伴 App）。

1. `PROTECTION_FLAG_INSTALLER` (0x100) / `PREINSTALLED` (0x400)

- **对应 XML:**`installer` / `preinstalled`
- **说明:** 专门豁免给系统包安装器（如应用商店）或出厂预装应用的权限。

## 总结：源码视角的权限本质

在 Android 16 的源码世界里，当你在 `AndroidManifest.xml` 中写下：

```
<permission android:name="com.example.MY_PERMISSION"
            android:protectionLevel="signature|privileged|appop" />
```

在底层 `PackageManagerService` 解析时，它实际上执行了位或运算，将这个权限的等级算成了一个 `int` 值：
`PROTECTION_SIGNATURE (2) | PROTECTION_FLAG_PRIVILEGED (0x10) | PROTECTION_FLAG_APPOP (0x40) = 0x52`。

这种“基础等级 + 多维豁免标志（Flags）”的设计，就是 Android 权限机制能够支撑起庞大复杂的设备生态（涵盖普通 App、系统 App、OEM 定制、智能 AI 助手）的最底层原因。
