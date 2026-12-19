原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483885&idx=1&sn=d85294a29c554302a44dddf3b88ac19b&chksm=c3d6b4a8f4a13dbe43735732f3f12c4afe7ab905041f06cfac4ce8936eefb7c9342bf349e68b

# Android权限管理8 - APK签名机制

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-07-27 21:00

![封面图](Android权限管理8_-_APK签名机制_img_01.jpg)


在前面的几篇文章中，我们分析了 Android 权限系统在应用安装阶段的工作流程。从 `PackageManagerService` 开始，到 `ParsingPackageUtils` 解析 Manifest，再到 `PermissionManagerService` 完成权限注册，我们已经能够理解 Android 是如何建立权限数据模型的。

但是，一个新的问题随之而来：

**PackageManager 为什么能够相信 APK 中声明的权限？**

例如，一个普通应用完全可以在 AndroidManifest.xml 中声明：

```
<permission
    android:name="com.demo.permission.TEST"
    android:protectionLevel="signature"/>
```

也可以声明：

```
<uses-permission
    android:name="android.permission.READ_CONTACTS"/>
```

Android 为什么能够判断这些声明是否合法？为什么能够识别 APK 是否被篡改？为什么 Signature 权限只允许同一开发者签名的应用访问？

答案都离不开 APK 签名机制。

很多开发者认为，APK 签名只是发布应用时的一步操作。但实际上，APK 签名不仅用于验证安装包的完整性，更是 Android 建立应用身份（Identity）的基础，也是整个权限模型能够建立信任关系的重要前提。

本文将从 APK 文件结构开始，逐步分析 APK 签名在整个安装流程中的作用，以及 Android Framework 如何完成签名验证。

## 一、为什么需要 APK 签名？

Android 是一个开放平台，任何开发者都可以构建 APK 并安装到设备。

如果没有签名机制，系统将无法解决以下几个问题：

- APK 是否来自真正的开发者？
- APK 在下载或传播过程中是否被篡改？
- 两个应用是否属于同一个开发者？
- 是否允许新版本覆盖安装旧版本？
- Signature 权限应该授予谁？

因此，Android 在安装 APK 的第一步，就是建立对 APK 的信任。

需要注意的是：

**APK 签名不是为了加密 APK，而是为了证明 APK 的身份和完整性。**

## 二、APK 签名解决了哪些问题？

APK 签名主要承担四项职责。

**第一，完整性（Integrity）**

Android 会校验 APK 中参与签名的数据是否发生变化。

如果 APK 中任意一个字节被修改，无论是 `classes.dex`、`resources.arsc`，还是 `AndroidManifest.xml`，签名验证都会失败，安装立即终止。

**第二，身份认证（Identity）**

每个 APK 都对应一张开发者证书。Android 并不关心这张证书是否由权威 CA 签发，而是关心：

当前 APK 是否仍然由同一把私钥签名。

因此，开发者证书就是 Android 中应用身份的唯一标识。

**第三，升级校验（Update）**

当安装同包名的新版本 APK 时，PackageManager 会比较新旧 APK 的签名。

只有签名一致，系统才允许覆盖安装，否则会提示：

```
INSTALL_FAILED_UPDATE_INCOMPATIBLE
```

这样可以防止其他开发者使用相同包名替换已有应用。

**第四，权限信任（Trust）**

Signature 权限、Shared UID、部分系统权限等，都建立在 APK 签名之上。

可以说：

**APK 签名是 Android 权限体系的信任根（Root of Trust）。**

## 三、APK 文件结构：签名到底放在哪里？

很多开发者知道 APK 有 V1、V2、V3、V4 签名，但并不知道签名到底存放在 APK 的什么位置。

事实上，APK 本质上就是一个 ZIP 文件。

其整体布局如下：

```
+------------------------------------------------+
|                 APK (ZIP Format)               |
+------------------------------------------------+
| AndroidManifest.xml                            |
+------------------------------------------------+
| classes.dex                                    |
+------------------------------------------------+
| classes2.dex                                   |
+------------------------------------------------+
| resources.arsc                                 |
+------------------------------------------------+
| res/                                           |
+------------------------------------------------+
| lib/                                           |
+------------------------------------------------+
| assets/                                        |
+------------------------------------------------+
| META-INF/                                      |  ← V1 Signature
|    MANIFEST.MF                                 |
|    CERT.SF                                     |
|    CERT.RSA                                    |
+------------------------------------------------+
| APK Signing Block                              |  ← V2/V3/V4 Signature
+------------------------------------------------+
| ZIP Central Directory                          |
+------------------------------------------------+
| End Of Central Directory（EOCD）                |
+------------------------------------------------+
```

从这张图可以看出：

- **V1 签名**保存在 `META-INF/` 目录中；
- **V2/V3/V4 签名**则位于 APK 文件尾部，在 **ZIP Central Directory** 前插入了一块新的区域，称为 **APK Signing Block**。

## 四、V1 与 V2/V3/V4 签名有什么区别？

Android 早期采用的是 V1（JAR）签名方案。

它的签名文件保存在 `META-INF` 目录中，包括：

```
META-INF/
    MANIFEST.MF
    CERT.SF
    CERT.RSA
```

这种方案只能保护 ZIP 中的文件内容，而无法保护 ZIP 本身的结构，因此存在一定的安全隐患。Android 7.0 开始，引入了 APK Signing Block，将签名数据放置在 ZIP Central Directory 之前。这样，整个 APK（包括 dex、资源文件、Manifest 等）都参与签名计算。 任何一个字节发生变化，签名都会失效。因此，现代 Android 设备通常优先验证 V2/V3/V4 签名，仅在兼容旧版本时才使用 V1。

## 五、APK Signing Block 长什么样？

APK Signing Block 并不是简单保存一张证书，而是一块具有固定格式的数据结构。

其整体结构如下：

```
+--------------------------------------+
| uint64 size                          |
+--------------------------------------+
| ID-Value Pair                        |
+--------------------------------------+
| ID-Value Pair                        |
+--------------------------------------+
| ID-Value Pair                        |
+--------------------------------------+
| ......                               |
+--------------------------------------+
| uint64 size                          |
+--------------------------------------+
| APK Sig Block Magic                  |
| "APK Sig Block 42"                   |
+--------------------------------------+
```

Android 正是通过最后的 **Magic："APK Sig Block 42"** 来定位整个 Signing Block。

在 Signing Block 内部，每个 ID-Value Pair Signer 又包含以下信息：

```
Signer
 ├── Certificate
 ├── Public Key
 ├── Digest
 ├── Signature
 └── Signature Algorithm
```

安装过程中，系统会读取开发者证书、公钥、摘要算法和数字签名，并逐项完成验证。

## 六、Android 如何找到 APK 签名？

理解 APK Signing Block 的位置后，就很容易理解 Android 的查找过程。

由于 ZIP 文件最后一定存在 **EOCD（End Of Central Directory）**，因此 Android 的查找过程实际上是从文件尾部开始逆向搜索。

整体流程如下：

```
APK
 │
 ▼
EOCD
 │
 ▼
Central Directory
 │
 ▼
APK Signing Block
 │
 ▼
Signer
 │
 ▼
Certificate
```

源码中，这部分逻辑主要由 **ApkSigningBlockUtils** 完成。

它首先定位 EOCD，再找到 Central Directory，随后向前搜索 `"APK Sig Block 42"`，最终定位 Signing Block，并解析其中的签名数据。

## 七、Android Framework 如何验证 APK 签名？

完成定位后，Android 开始真正的签名验证。

整体调用流程如下：

```
PackageManagerService
        │
        ▼
InstallPackageHelper
        │
        ▼
ApkLiteParseUtils
        │
        ▼
ApkSignatureVerifier
        │
        ▼
ApkSigningBlockUtils
        │
        ▼
VerifiedSigner
        │
        ▼
SigningDetails
        │
        ▼
AndroidPackage
```

其中：

- **ApkSignatureVerifier** 是签名验证入口；
- **ApkSigningBlockUtils** 负责解析 APK Signing Block；
- **VerifiedSigner** 保存验证后的签名信息；
- **SigningDetails** 封装应用最终的签名数据，并保存到 `AndroidPackage` 中。

后续无论是升级安装、Signature 权限校验，还是 Shared UID 判断，都直接使用 `SigningDetails` 中保存的信息，而无需再次解析 APK。

## 八、APK 签名与权限系统的关系

很多人认为：APK 签名只是安装阶段的一次校验。事实上并非如此。

安装阶段完成签名验证后，签名信息会一直伴随应用整个生命周期。

例如：

- 判断 Signature Permission；
- 判断 Shared UID；
- 校验升级安装是否合法；
- 判断两个应用是否属于同一开发者。

因此可以理解为：安装阶段建立信任，运行阶段消费信任。整个 Android 权限体系正是建立在这份可信身份之上。

## 九、与APK签名机制相关的类

如果希望深入理解 APK 签名机制，则要重点阅读以下几个核心类：

| 类名 | 主要职责 |
| --- | --- |
| PackageManagerService | 安装流程入口 |
| InstallPackageHelper | 安装调度 |
| ApkLiteParseUtils | APK 基本信息解析 |
| ApkSignatureVerifier | 签名验证入口 |
| ApkSigningBlockUtils | 解析 Signing Block |
| VerifiedSigner | 保存验证结果 |
| SigningDetails | 保存应用签名信息 |

阅读顺序可以为：

```
PackageManagerService
        ↓
InstallPackageHelper
        ↓
ApkLiteParseUtils
        ↓
ApkSignatureVerifier
        ↓
ApkSigningBlockUtils
        ↓
SigningDetails
```

按照这条调用链进行 Debug，可以比较容易理解 Android 安装阶段的签名验证过程。

## 总结

APK 签名不仅用于验证 APK 是否被篡改，更重要的是为 Android 建立了一套完整的应用身份模型。Android 通过开发者证书确定应用身份，通过数字签名保证安装包完整性，并以此实现应用升级校验、Signature 权限、Shared UID 以及应用间信任关系。

因此，从 Android Framework 的角度来看，APK 签名并不是一个独立模块，而是 **PackageManager、PermissionManagerService 乃至整个权限体系能够正常工作的信任基础**。
