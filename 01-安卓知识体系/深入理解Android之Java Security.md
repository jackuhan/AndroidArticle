# 深入理解Android之Java Security

## 一、书籍速览

**定位**：innost（邓凡平）《深入理解Android》系列的专题分册，主题是 **Java 安全体系在 Android 上的落地**，核心内容是 **JCA/JCE（加解密与签名）、JSSE（SSL/TLS）、证书与密钥管理，以及 Android 特有的 KeyChain / keystore 机制**。

**来源与作者**：作者为 Android 系统工程师，文本基于 Android 4.x~5.x 源码（`libcore`、`system/security/keystore`、`packages/apps/Settings`、`CertInstaller`），参考文献包括 *Java Security 2nd Edition*、《Java 加密与解密的艺术》、*Android Security Internals*。

**适合谁**：需要搞懂「Android 上密钥到底存在哪、证书链怎么校验、HTTPS 的 TrustManager 怎么工作」的 Android / 安全工程师；也适合做 SDK、支付、设备认证的开发者。

**前置知识**：Java 基础、基本的对称/非对称加密概念、X.509 证书、`adb shell` 使用经验。

**一句话价值判断**：这是**唯一一份把「JCA 抽象层 → Android Provider 实现 → native keystore daemon → keymaster 硬件」整条链路打通讲透的中文材料**，JCA 部分至今完全有效，Android keystore daemon 部分已过时但仍是理解 AndroidKeyStore 演化的最佳路径。

**在这条主线上的位置**：三份材料构成 **代码安全（Java Security） → 系统强制访问控制（SEAndroid） → 构建产物与流程（Gradle）** 的完整链条。本册处在**最上层的应用与框架层**：它解决「数据怎么保密、身份怎么证明」，而 SEAndroid 解决「进程能碰什么资源」，Gradle 解决「这些安全措施如何固化进构建产物（签名、混淆、变体）」。

## 二、知识地图

### 2.1 原书主线：JCA 分层与 Android 落地

```text
应用层        KeyStore.getInstance("PKCS12")   Signature.getInstance("MD5withRSA")
                            |  Cipher.getInstance("DES/CBC/PKCS5Padding")
                            v
JCA 引擎层     MessageDigest / Signature / Cipher / Mac / KeyGenerator
              KeyPairGenerator / KeyFactory / KeyStore / CertificateFactory
                            |  只定义 API，不含实现（SPI 委派）
                            v
SPI 层        MessageDigestSpi / SignatureSpi / CipherSpi ...（XXXSpi）
                            |  按优先级遍历已注册 Provider
                            v
Provider 层   [1] OpenSSLProvider      (com.android.org.conscrypt)
              [2] DRLCertFactory
              [3] BouncyCastleProvider
              [4] CryptoProvider
              [5] JSSEProvider
              + AndroidKeyStoreProvider（ActivityThread.main() 中
                Security.addProvider(new AndroidKeyStoreProvider())）
                            |
                            v
Android 实现   libcore(OpenSSL JNI) <----> keystore daemon(system/security/keystore)
                                              |
                                              v
                                          keymaster HAL -> TrustZone / SEE（硬件）
```

### 2.2 类加载与沙箱链路（原书未讲，面试必备补充）

```text
ClassLoader 双亲委派
  loadClass(name)
      -> 先查已加载缓存 findLoadedClass(name)
      -> 有 parent：parent.loadClass(name)
      -> parent 为 null：Bootstrap ClassLoader
      -> 都没找到：自己 findClass(name)
                          -> findClass 负责定位字节码（dex / jar / 网络）
                          -> defineClass() 把 byte[] 变成 Class 对象
      -> 链接：验证(verify) -> 准备(prepare, 静态字段置零) -> 解析(resolve)
      -> 初始化：<clinit> 执行
      -> 运行时权限检查：SecurityManager / AccessController.checkPermission
                          -> Policy 决定 ProtectionDomain 拥有哪些 Permission
      -> 沙箱：代码来源(CodeSource) + 签名者 + Permission 集合 共同决定能做什么
```

### 2.3 JCA 四大件的职责边界

| 组件 | 解决的问题 | 典型算法 |
| --- | --- | --- |
| `MessageDigest` | 完整性（防篡改），**不可逆** | MD5、SHA-1、SHA-256 |
| `Mac` | 完整性 + 身份认证（带密钥） | HmacSHA1、HmacSHA256 |
| `Signature` | 不可否认性（私钥签、公钥验） | MD5withRSA、SHA256withRSA |
| `Cipher` | 机密性（可逆加密） | DES、AES、RSA |

## 三、核心干货

### 3.1 Provider 机制：JCA 一切的地基

**核心设计**：JCA 引擎类只是**门面（Facade）**，真正的算法由 `Provider`（`java.security.Provider`，本质是 `Map<String,String>`）里的 SPI 实现提供。`Security.addProvider()` / `insertProviderAt()` 注册，`Security.getProviders()` 查看。

Android 默认注册顺序（原书 `Security.java` 中的 `registerDefaultProviders()`）：

| 序号 | Provider | 作用 |
| --- | --- | --- |
| 1 | `com.android.org.conscrypt.OpenSSLProvider` | 算法主力，JNI 调用 OpenSSL |
| 2 | `DRLCertFactory` | 证书/CRL 工厂 |
| 3 | `com.android.org.bouncycastle.jce.provider.BouncyCastleProvider` | 纯 Java 实现，兜底 |
| 4 | `CryptoProvider` | `SecureRandom`、`SHA1PRNG` 等 |
| 5 | `JSSEProvider` | SSL/TLS 相关 |

**AndroidKeyStoreProvider** 不走 `security.provider.N` 静态配置，而是在 `ActivityThread.main()` 里显式 `Security.addProvider(new AndroidKeyStoreProvider())`，因为它依赖 `Context` 与 binder 到 `keystore` daemon。

**面试要点**：Provider 查找顺序即优先级；`getInstance("AES")` 不指定 Provider 时按序号遍历，第一个匹配者胜出。同一算法名在不同 Provider 上行为可能不同（例如 `AndroidKeyStore` 的 `KeyPairGenerator` 生成的私钥**无法导出**）。

### 3.2 Key、证书与编码格式

| 概念 | 说明 |
| --- | --- |
| `SecretKey` | 对称密钥，`SecretKeySpec` 可直接从 byte[] 构造 |
| `PublicKey` / `PrivateKey` | 非对称密钥对，`KeyPair` 容器 |
| `KeySpec` | 密钥的**透明表示**（`RSAPublicKeySpec`、`PKCS8EncodedKeySpec`、`X509EncodedKeySpec`） |
| `KeyFactory` | `KeySpec <-> Key` 双向转换 |
| `CertificateFactory` | 解析 `X.509` 证书、CRL、证书链 |
| 证书格式 | `X.509`（单证书）、`PKCS#7`（证书链）、`PKCS#12`（证书+私钥，`.p12`/`.pfx`） |
| 密钥库格式 | JKS（Java 私有）、`PKCS12`（通用，Android/现代 JDK 首选）、BKS（BouncyCastle） |

**证书链校验**：终端实体证书 → 中间 CA → 根 CA；根 CA 预置在 `cacerts`（Android 上由系统 TrustStore 提供），自签名证书必须显式装入 `TrustStore` 否则 `SSLHandshakeException`。

### 3.3 MessageDigest 与 Mac

```text
MessageDigest：md.update(data); byte[] d = md.digest();
               -> 定长输出（MD5 16 字节 / SHA-1 20 字节 / SHA-256 32 字节）
               -> 不可逆、无密钥，任何人都能算，因此只能防「意外篡改」不能防「恶意伪造」
Mac：          Mac.getInstance("HmacSHA1") + SecretKeySpec
               -> 带密钥的摘要，能证明「消息确实来自持有密钥的一方」
```

**实践结论**：校验文件完整性用 `MessageDigest`；接口签名、防重放必须用 `Mac` 或 `Signature`。MD5 与 SHA-1 已被证明可碰撞，**新系统一律用 SHA-256 及以上**。

### 3.4 Signature：数字签名全流程

```text
签名方：KeyPairGenerator.getInstance("RSA") -> init(2048) -> generateKeyPair()
        Signature.getInstance("SHA256withRSA")
        signature.initSign(privateKey)
        signature.update(data)
        byte[] sig = signature.sign()
验签方：signature.initVerify(publicKey)
        signature.update(data)
        boolean ok = signature.verify(sig)
```

关键区别：`initSign(privateKey)` vs `initVerify(publicKey)`。**签名不是加密**：签名的输入是明文的摘要，输出是签名值，不含原文，不具备机密性。

### 3.5 Cipher：对称与非对称

| 维度 | 对称（DES/AES） | 非对称（RSA/EC） |
| --- | --- | --- |
| 密钥 | 同一个 `SecretKey` | `PublicKey` 加密、`PrivateKey` 解密 |
| 速度 | 快，适合大数据 | 慢，通常只加密对称密钥 |
| 典型用法 | 批量数据加密 | 密钥交换 / 数字签名 |

`Cipher.getInstance("DES/CBC/PKCS5Padding")` 三段式：**算法/模式/填充**。

- `ECB`：相同明文块出相同密文块，**不安全，不要用**。
- `CBC`：需要 IV，`encryptor.getIV()` 拿到后用 `IvParameterSpec` 传给解密方；IV 不必保密但必须不可预测。
- `PKCS5Padding`：补齐最后一个块。

**混合加密（现实做法）**：随机生成 AES `SecretKey` 加密数据，用 RSA 公钥加密这个 `SecretKey`，把「密文 + 加密后的密钥 + IV」一起发送。

### 3.6 KeyStore：密钥/证书的安全仓库

```text
KeyStore.getInstance("PKCS12") -> load(InputStream, char[] password)
    -> getKey(alias, password)         取私钥
    -> getCertificate(alias)           取证书
    -> getCertificateChain(alias)      取整条链
    -> setKeyEntry / setCertificateEntry
    -> store(OutputStream, char[] password)
```

**KeyStore vs TrustStore（JSSE 语境）**：

| | KeyStore | TrustStore |
| --- | --- | --- |
| 装什么 | 自己的私钥 + 证书（证明「我是我」） | 信任的 CA / 服务端证书（决定「我信任谁」） |
| 谁用 | `KeyManagerFactory` | `TrustManagerFactory` |
| 客户端 | 双向 TLS（mTLS）时才需要 | 始终需要 |

### 3.7 JSSE / SSL-TLS 握手

```text
SSLContext.getInstance("TLS")
    -> init(KeyManager[], TrustManager[], SecureRandom)
    -> getSocketFactory() -> SSLSocket / HttpsURLConnection
```

- `KeyManagerFactory`：初始化时传入自己的 KeyStore，向服务端出示客户端证书。
- `TrustManagerFactory`：初始化时传入 TrustStore，**校验服务端证书链的合法性**。常见「绕过证书校验」的写法就是替换成空的 `X509TrustManager`，属于严重安全缺陷。
- Android 上 `SSLSocket` 由 Conscrypt 提供，现代版本还支持 `SSLParameters` 设置 TLS 版本与 ALPN。

### 3.8 Android KeyChain 与 keystore daemon（原书最深的部分）

**两套体系，务必分清**：

| | `android.security.KeyChain` | `AndroidKeyStore`（JCA Provider） |
| --- | --- | --- |
| 引入 | API 14 | API 18 |
| 用途 | **系统级**凭据（Wi-Fi EAP、VPN、设备证书） | App 私有的、可硬件保护的密钥 |
| 交互 | 需要用户授权 UI | 无需 UI |
| 关键 API | `createInstallIntent()`、`choosePrivateKeyAlias()`、`getPrivateKey(ctx, alias)` | `KeyStore.getInstance("AndroidKeyStore")` + `KeyGenParameterSpec` |

**原书追踪的证书安装流程**：

```text
导入 .p12 / 证书
  -> Settings 或 Intent(android.credentials.INSTALL)
  -> CertInstallerMain -> CertInstaller
  -> CredentialHelper.extractPkcs12()  解析 PKCS#12
  -> Settings CredentialStorage.installIfAvailable()
  -> mKeyStore.importKey() / mKeyStore.put()
  -> Binder 到 native keystore daemon（/system/bin/keystore，system/security/keystore）
  -> keymaster_device_initialize / import_keypair / get_pubkey
```

**重要的坑（原书明确写出）**：`KeyChain.getPrivateKey()` 返回的是 **engine-based** 的 `OpenSSLRSAPrivateKey`，**`getEncoded()` 返回 `null`**，因为私钥材料根本不在进程内存里，而在 keystore daemon / keymaster 中，只保留一个句柄。想导出会直接失败。

**installd 与标签**：`/data/data/<pkg>` 的 SELinux 标签由 `installd` 在安装时打上，这一点与 SEAndroid 那一份直接衔接。

### 3.9 类加载与沙箱（原书未涉及，面试向补充）

| 概念 | 要点 |
| --- | --- |
| 双亲委派 | `loadClass` 先委托 parent，parent 失败才自己 `findClass`。保证 JDK 核心类不被篡改、类不重复加载 |
| 打破委派 | 重写 `loadClass`（如 OSGi、热修复）、线程上下文类加载器 `Thread.setContextClassLoader`（JDBC/SPI 场景） |
| Android 的 ClassLoader | `PathClassLoader` 只能加载**已安装 APK** 的 dex（`/data/app/...`）；`DexClassLoader` 可从**任意路径**（含外部存储/网络下载）加载 dex，是插件化的基础；Android 8+ 推荐 `BaseDexClassLoader` 子类 + `dexPath`/`optimizedDirectory` |
| `defineClass` | 把 byte[] 转成 Class，是「加载」的终点；不能重复定义同名的类（否则 `LinkageError`） |
| `SecurityManager` | 运行期权限检查入口，`checkPermission` 会在文件读写、网络连接、反射等关键调用点被触发 |
| `AccessController.doPrivileged` | 让**一段代码临时以自身权限执行**，而不是按调用栈取交集。典型场景：SDK 代码需要读自己的配置文件，但调用方 App 没有该权限 |
| `Policy` / `Permission` | `Policy` 定义「哪个 CodeSource/Principal 拥有哪些 `Permission`」；`ProtectionDomain` 是二者的绑定体 |

### 3.10 Android 权限模型与 sharedUserId（补充）

- Android 的 permission 是**框架层的安装期/运行期检查**，与 Java 沙箱的 `SecurityManager` 是**两套完全独立**的机制。Android **没有启用** `SecurityManager`。
- **`Signature` 级别权限**（`android:protectionLevel="signature"`）：只有**与声明方使用同一签名证书**的 App 才能获得，常用于系统 App 与自家 SDK 之间的能力开放。
- **`sharedUserId`**：多个 App 在 manifest 中声明相同的 `android:sharedUserId` 且**签名一致**，会被安装到同一个 Linux UID，从而共享进程与数据目录。**API 29 起已被标记废弃，Android 10+ 不建议使用**（包名/UID 绑定方式改变，升级路径受限），替代方案是 `ContentProvider` / `Service` 显式暴露 + `signature` 权限保护。
- **反编译与混淆**：ProGuard / R8 做**重命名、压缩、优化、混淆**四件事，只能提高逆向成本，不能阻止逆向；`mapping.txt` 必须保留用于还原堆栈。敏感逻辑应放服务端，或做 dex 加固 / Native 化。

## 四、精华提炼

1. **JCA 是门面 + SPI 的两层结构**，引擎类不含实现，算法全部由 `Provider` 提供，Provider 的注册序号就是优先级。
2. **AndroidKeyStoreProvider 在 `ActivityThread.main()` 里注册**，不走静态配置，因为它需要 `Context` 与 `keystore` daemon 通信。
3. **engine-based 私钥的 `getEncoded()` 返回 `null`**，因为密钥材料在 daemon / TEE 内，进程只持有句柄。
4. **MessageDigest 只能防篡改，`Mac`/`Signature` 才能防伪造**：区别在于有没有密钥。
5. **`Signature` 不是 `Cipher`**：签名不加密原文，只产出签名值，解决的是不可否认性而非机密性。
6. **对称快、非对称慢**，现实方案永远是混合加密：AES 加密数据，RSA 加密 AES 密钥。
7. **IV 不需要保密但必须不可预测**；`ECB` 模式因相同明文出相同密文而不可用。
8. **KeyStore 装自己的身份，TrustStore 装你信任的人**，二者分别喂给 `KeyManagerFactory` 与 `TrustManagerFactory`。
9. **KeyChain 面向系统级凭据（需用户授权），AndroidKeyStore 面向 App 私有密钥（无需 UI）**，别混用。
10. **双亲委派的价值是「类的唯一性 + 核心类不被替换」**，打破它靠重写 `loadClass` 或上下文类加载器。
11. **`doPrivileged` 的意义是「用我自己的权限，而不是调用链的交集」**，是 JDK 沙箱里唯一的权限提升手段。
12. **`sharedUserId` 要求签名一致才生效，且已在 API 29 废弃**；`signature` 级权限是更干净的替代。
13. **混淆只提高成本不提供安全**，敏感逻辑必须服务端化或硬件化。

## 五、知识点扩展（明确区分原书与扩展）

### 5.1 原书内容边界

**原书覆盖**：JCA/JCE 架构与 Provider、`MessageDigest`/`Mac`/`Signature`/`Cipher` 全套用法、Key 与证书体系、JSSE 握手、`KeyChain` 与 native `keystore` daemon 全链路。

**原书未覆盖**（以下内容全部为**我的扩展 / 面试向补充**，非原书内容）：`ClassLoader` 与双亲委派、`AccessController`/`SecurityManager`/`Policy`、Android `sharedUserId` 与 `signature` 权限、代码混淆、AndroidKeyStore 硬件背书、APK 签名方案、网络安全配置、生物识别。

### 5.2 扩展：从 KeyStore 到 AndroidKeyStore 硬件-backed

| 阶段 | 说明 |
| --- | --- |
| API 18 | `AndroidKeyStore` Provider 引入，密钥由系统 keystore 服务持有，App 拿不到私钥材料 |
| API 23 | `KeyGenParameterSpec` 取代 `KeyPairGeneratorSpec`，可精细设置用途、有效期、用户认证要求 |
| API 28 | **StrongBox Keymaster**（Android 9）：独立安全芯片，`setIsStrongBoxBacked(true)` |
| 现代 | **Keymaster HAL 演进为 KeyMint**（Android 12+，KeyMint 1.0/2.0），`KeyInfo.getSecurityLevel()` 可返回 `SOFTWARE` / `TRUSTED_ENVIRONMENT` / `STRONGBOX` |

关键 API：`KeyGenParameterSpec.Builder`、`setUserAuthenticationRequired(true)`、`setInvalidatedByBiometricEnrollment(true)`、`KeyInfo.isInsideSecurityHardware()`。

**原书对比**：原书讲的是 `system/security/keystore` 的老 daemon（keymaster0/keymaster1 时代）；现代 Android 是 **keystore2 + KeyMint + APEX 化**（`com.android.virt` 等 APEX 模块都有自己的 sepolicy 片段），但「私钥不出 TEE、App 只拿句柄」这一核心思想一脉相承。

### 5.3 扩展：网络传输安全

- **Android 7.0（API 24）** 引入 **Network Security Config**（`res/xml/network_security_config.xml` + `android:networkSecurityConfig`），可按域名配置信任的 CA（含用户 CA）、是否允许明文、是否启用证书固定（pin-set）。
- **Android 9（API 28）起 `cleartextTrafficPermitted` 默认为 `false`**，即 **HTTP 明文流量默认被禁**；`targetSdk >= 28` 的 App 用 HTTP 会直接抛异常。
- 调试期可用 `<domain-config cleartextTrafficPermitted="true">` 或 `android:usesCleartextTraffic="true"` 临时放开，但**上线必须关闭**。
- TLS 1.0/1.1 在现代 Android 上已被默认禁用；Android 10+ 起 `Conscrypt` 成为默认安全提供者。

### 5.4 扩展：APK 签名方案演进（面试高频）

| 方案 | 引入版本 | 机制 | 关键特性 |
| --- | --- | --- | --- |
| v1（JAR） | 最初 | 对 APK 内每个文件单独签名，存 `META-INF/` | **只保护部分文件**，`META-INF` 自身不保护；校验慢 |
| v2 | Android 7.0（N） | **APK Signing Block** 整包签名 | 覆盖除签名块外的全部字节，**防二次打包**；校验快 |
| v3 | Android 9（P） | v2 结构 + 签名历史 | 支持**密钥轮转（key rotation）**，换签名密钥不影响升级 |
| v3.1 | Android 13 | v3 + 更细的 SDK 版本 targeting | `--rotation-min-sdk-version`（默认 33，兼容旧平台用 28） |
| v4 | Android 11（R） | 独立 `.idsig` 文件 + Merkle 树 | 配合 **ADB 增量安装**（`adb install --incremental`），依赖 v2/v3 |

对应常量与工具：`SigningInfo.VERSION_JAR = 1`、`VERSION_SIGNING_BLOCK_V2 = 2`、`V3 = 3`、`V4 = 4`；`apksigner` 用 `--v1-signing-enabled` / `--v2-signing-enabled` / `--v3-signing-enabled` / `--v4-signing-enabled` 控制；AGP 7.0+ 通过 `signingConfig { enableV1Signing / enableV2Signing / enableV3Signing / enableV4Signing }` 配置。

**为什么 v2 更安全**：v1 只逐文件签名，攻击者可在 `META-INF` 之外增删文件而不破坏原签名；v2 对整个 APK 内容做签名，任何字节改动都会导致签名校验失败。

### 5.5 扩展：生物识别

`BiometricPrompt`（`androidx.biometric`）替代老的 `FingerprintManager`。要**把生物识别与密钥绑定**，应当：`KeyGenParameterSpec.Builder.setUserAuthenticationRequired(true)` 生成密钥 → 用该密钥初始化 `Cipher` → `BiometricPrompt.CryptoObject(cipher)` → 认证通过后才允许使用该密钥。这样即便生物识别被绕过，也无法取出密钥做离线使用。

### 5.6 扩展：SecurityManager 的终结（必须知道）

**JDK 17（2021-09-14 GA）通过 JEP 411，将 `SecurityManager` 标记为 `deprecated for removal`**，运行时默认打印警告（可通过 `-Djava.security.manager=allow` 暂时恢复）。后续 **JEP 486** 进一步将其**永久禁用**，不可再启用。

**对 Android 的影响为零**：Android 从未启用 `SecurityManager`，其权限完全由框架层实现（安装期授权 + 运行期 `checkPermission` + UID 隔离 + SELinux）。因此面试中说「Android 沙箱靠 SecurityManager」是**错误**的，正确说法是：**Android 靠 Linux UID 进程隔离 + 框架层权限检查 + SELinux MAC 三层**。

### 5.7 扩展：Android 14/15 的安全收紧

- **Android 14**：`targetSdk` 低于 23 的 App **无法安装**；限制后台启动 Activity；更严格的 `PendingIntent` 可变性要求。
- **Android 15**：最低可安装 `targetSdk` 提升到 **24**；进一步收紧后台广播与 `BOOT_COMPLETED`。
- 趋势总结：**最低 targetSdk 逐年抬高、隐式意图与后台行为持续收紧、明文与弱 TLS 全面禁用**。

## 六、关键代码/配置速查

### 6.1 在 AndroidKeyStore 中生成并存储 AES 密钥

```kotlin
val keyStore = KeyStore.getInstance("AndroidKeyStore").apply { load(null) }
val alias = "my_aes_key"
if (!keyStore.containsAlias(alias)) {
    val spec = KeyGenParameterSpec.Builder(
        alias,
        KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
    )
        .setKeySize(256)
        .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
        .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
        .setRandomizedEncryptionRequired(true)   // GCM 必须每次随机 IV
        .build()
    KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore")
        .apply { init(spec) }.generateKey()
}
// 取出
val secretKey = (keyStore.getEntry(alias, null) as KeyStore.SecretKeyEntry).secretKey
```

### 6.2 签名与验签

```kotlin
// 生成 RSA 密钥对（存 AndroidKeyStore，私钥不可导出）
val spec = KeyGenParameterSpec.Builder("sign_key",
        KeyProperties.PURPOSE_SIGN or KeyProperties.PURPOSE_VERIFY)
    .setKeySize(2048)
    .setDigests(KeyProperties.DIGEST_SHA256)
    .setSignaturePaddings(KeyProperties.SIGNATURE_PADDING_RSA_PKCS1)
    .build()
KeyPairGenerator.getInstance(KeyProperties.KEY_ALGORITHM_RSA, "AndroidKeyStore")
    .apply { initialize(spec) }.generateKeyPair()

// 签名
val entry = keyStore.getEntry("sign_key", null) as KeyStore.PrivateKeyEntry
val sig = Signature.getInstance("SHA256withRSA").apply {
    initSign(entry.privateKey); update(data)
}
val signed = sig.sign()

// 验签
val verify = Signature.getInstance("SHA256withRSA").apply {
    initVerify(entry.certificate.publicKey); update(data)
}
val ok = verify.verify(signed)
```

### 6.3 AES-GCM 加解密（带 IV 传递）

```kotlin
fun encrypt(key: SecretKey, plain: ByteArray): Pair<ByteArray, ByteArray> {
    val cipher = Cipher.getInstance("AES/GCM/NoPadding")
    cipher.init(Cipher.ENCRYPT_MODE, key)          // GCM 内部生成随机 IV
    return cipher.doFinal(plain) to cipher.iv      // IV 必须随密文一起存储/传输
}
fun decrypt(key: SecretKey, cipherText: ByteArray, iv: ByteArray): ByteArray =
    Cipher.getInstance("AES/GCM/NoPadding")
        .apply { init(Cipher.DECRYPT_MODE, key, GCMParameterSpec(128, iv)) }
        .doFinal(cipherText)
```

### 6.4 HTTPS 使用自定义 TrustStore（自签名证书）

```kotlin
val cf = CertificateFactory.getInstance("X.509")
val ca = context.resources.openRawResource(R.raw.my_ca).use {
    cf.generateCertificate(it)
}
val trustStore = KeyStore.getInstance(KeyStore.getDefaultType()).apply {
    load(null, null); setCertificateEntry("ca", ca)
}
val tmf = TrustManagerFactory.getInstance(TrustManagerFactory.getDefaultAlgorithm())
tmf.init(trustStore)                               // 只信任自家 CA
val sslContext = SSLContext.getInstance("TLS").apply { init(null, tmf.trustManagers, null) }
// 正确做法是把 SSLContext 接到 OkHttp 的 sslSocketFactory，而不是全局替换默认
```

### 6.5 网络安全配置（Android 7+）

```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <base-config cleartextTrafficPermitted="false" />
    <domain-config>
        <domain includeSubdomains="true">api.example.com</domain>
        <pin-set expiration="2030-01-01">
            <pin digest="SHA-256">AAAA...=</pin>   <!-- 证书固定，防中间人 -->
        </pin-set>
    </domain-config>
</network-security-config>
```

```xml
<!-- AndroidManifest.xml -->
<application android:networkSecurityConfig="@xml/network_security_config" ... />
```

### 6.6 检查密钥是否在硬件中

```kotlin
val factory = KeyFactory.getInstance(key.algorithm, "AndroidKeyStore")
val keyInfo = factory.getKeySpec(key, KeyInfo::class.java) as KeyInfo
val level = keyInfo.securityLevel          // SOFTWARE / TRUSTED_ENVIRONMENT / STRONGBOX
val inHw  = keyInfo.isInsideSecurityHardware
```

## 七、面试宝典

Q: 双亲委派模型是什么？为什么这样设计？如何打破？
A: 类加载器收到加载请求时，先把请求**委派给父加载器**，父加载器无法完成时才自己 `findClass`。设计目的是两点：一是**避免重复加载**（同一个类只被加载一次，类的唯一性由「类名 + 加载器」共同决定）；二是**保护核心类库**（`java.lang.Object` 永远由 Bootstrap 加载，防止用户用同名类替换）。打破方式有两种：重写 `loadClass()` 改变委派顺序（OSGi、热修复、插件化）；或使用**线程上下文类加载器** `Thread.getContextClassLoader()`（JDBC、SPI 等父加载器需要加载子加载器可见类的场景）。Android 上 `PathClassLoader` 加载已安装 APK，`DexClassLoader` 可从任意路径加载 dex，是插件化的基础。

Q: `loadClass`、`findClass`、`defineClass` 的分工？
A: `loadClass` 是入口，负责委派逻辑（查缓存 → 委派 parent → 自己 find）；`findClass` 只负责**找到字节码**（从 dex/jar/网络读成 byte[]），是留给子类扩展的钩子；`defineClass` 是 JVM 提供的 native 能力，把 byte[] **转换成 Class 对象**，是加载的终点。自定义 ClassLoader 的正确做法是**只重写 `findClass`**，保持委派模型不被破坏。

Q: `AccessController.doPrivileged` 解决什么问题？
A: JDK 的权限检查默认按**整个调用栈取权限交集**——栈上任何一帧没权限就整体拒绝。当一段受信任的库代码（有权限）被低权限 App 调用时，它自己想读一个配置文件也会被拒绝。`doPrivileged` 让这段代码**临时以自身 ProtectionDomain 的权限执行**，截断调用栈的传播。它是 JDK 沙箱中唯一的权限提升手段，必须包裹尽量小的代码块。注意：**Android 并未启用 `SecurityManager`**，这套机制在 Android 上不存在；且 **JDK 17 JEP 411 已将 SecurityManager 标记废弃**，JEP 486 永久禁用。

Q: `MessageDigest`、`Mac`、`Signature` 三者的区别？
A: `MessageDigest` 是无密钥的单向散列（MD5/SHA），只能保证完整性，**任何人都能重算，防不了伪造**；`Mac` 是带共享密钥的散列（HmacSHA1/HmacSHA256），能证明消息来自持有密钥的一方，但**双方共享密钥，不具备不可否认性**；`Signature` 用私钥签、公钥验，私钥只有一方持有，因此具备**不可否认性**。选型的判断标准就是：要不要密钥？要不要不可否认？

Q: 对称加密和非对称加密怎么配合？IV 怎么处理？
A: 非对称（RSA/EC）慢但能安全交换密钥；对称（AES）快适合大数据。现实方案是**混合加密**：随机生成 AES `SecretKey` 加密数据，用对方 RSA 公钥加密这个 `SecretKey`，把「密文 + 加密后的密钥 + IV」一起发送。IV 的作用是让相同明文产生不同密文，**不需要保密但必须不可预测**，因此每次加密随机生成并随密文传输；CBC 用 `IvParameterSpec`，GCM 用 `GCMParameterSpec(128, iv)`。**`ECB` 模式因相同明文块出相同密文而不可用。**

Q: JCA 的 Provider 机制是怎么回事？
A: JCA 的引擎类（`MessageDigest`、`Cipher` 等）只是门面，真正的算法由 `Provider` 提供的 SPI（`MessageDigestSpi`、`CipherSpi` 等）实现。`getInstance("AES")` 不指定 Provider 时，按 `Security.getProviders()` 的顺序遍历，第一个匹配算法名的胜出。`Security.addProvider()` 追加、`insertProviderAt()` 插队。Android 默认 5 个 Provider（OpenSSL、DRLCertFactory、BouncyCastle、Crypto、JSSE），`AndroidKeyStoreProvider` 额外在 `ActivityThread.main()` 中注册。

Q: KeyStore 和 TrustStore 有什么区别？
A: KeyStore 存**自己的私钥和证书**，用于向对方证明身份，喂给 `KeyManagerFactory`，只在双向 TLS（mTLS）时需要；TrustStore 存**你信任的 CA/服务端证书**，用于校验对方身份，喂给 `TrustManagerFactory`，**始终需要**。两者都是 `KeyStore` 类的实例，只是用途和配置不同（`javax.net.ssl.keyStore` vs `javax.net.ssl.trustStore`）。

Q: Android 的 `KeyChain` 和 `AndroidKeyStore` 分别用在哪？
A: `KeyChain`（API 14）面向**系统级凭据**（Wi-Fi EAP、VPN、设备证书），需要弹 UI 让用户授权（`createInstallIntent()` 安装、`choosePrivateKeyAlias()` 选择、`getPrivateKey()` 取用）；`AndroidKeyStore`（API 18）是 JCA Provider，面向 **App 私有密钥**，创建和使用都无需 UI，且可硬件保护。二者密钥的存储后端不同，不能互相取用。

Q: 为什么 `KeyChain.getPrivateKey()` 拿到的私钥 `getEncoded()` 返回 null？
A: 因为它返回的是一个 **engine-based** 的 `OpenSSLRSAPrivateKey`，私钥材料并不在 App 进程内存中，而是存放在 **`keystore` daemon**（现代为 keystore2）乃至 **keymaster/KeyMint 硬件（TEE/StrongBox）** 中，App 只持有一个句柄。所有签名运算通过 binder 发给 daemon 执行。这是设计上的安全保证——**密钥不可导出**——不是 bug。

Q: APK 签名方案 v1/v2/v3/v4 有什么区别？v2 为什么更安全？
A: v1（JAR 签名）对 APK 内**逐个文件**签名，结果放 `META-INF/`，但 `META-INF` 自身不参与保护，攻击者可以增删文件、加渠道包而不破坏签名。v2（Android 7.0）引入 **APK Signing Block**，对**整包内容**（除签名块本身）做签名，任何字节改动都会导致校验失败，且校验速度更快。v3（Android 9）在 v2 基础上增加签名历史，支持**密钥轮转**；v3.1（Android 13）增加按 SDK 版本的 targeting；v4（Android 11）是独立的 `.idsig` Merkle 树文件，用于 **ADB 增量安装**，依赖 v2/v3 存在。

Q: Android 上如何防止明文流量与中间人攻击？
A: 三层手段。一是 **`network-security-config`**（Android 7+）：Android 9 起 `cleartextTrafficPermitted` 默认 `false`，明文 HTTP 直接被拒。二是**证书固定（pin-set）**：把服务端证书的公钥摘要写进配置，只接受指定证书，防止装了恶意用户 CA 后中间人。三是**用户 CA 默认不信任**：Android 7+ 起 App 默认只信任系统 CA，用户安装的 CA 需要在配置中显式声明。

Q: Android 的沙箱是靠 SecurityManager 吗？
A: **不是**。Android 从未启用 `SecurityManager`。Android 的隔离是三层叠加：**Linux UID 进程隔离**（每个 App 一个 UID，文件权限天然隔离）、**框架层权限检查**（安装期授权 + 运行期 `checkPermission`，`signature` 级权限要求同签名）、**SELinux MAC**（SEAndroid，即便 root 也受策略约束）。另外，JDK 17 起 `SecurityManager` 已被 JEP 411 标记废弃，JEP 486 永久禁用。

Q: `sharedUserId` 是什么？现在还能用吗？
A: 多个 App 在 manifest 中声明相同的 `android:sharedUserId` **且签名一致**时，会被安装到同一个 Linux UID，从而共享进程、数据和权限，可用于自家 App 间免 IPC 的数据共享。但它会破坏 App 的独立升级路径、带来安全与稳定性风险，**API 29 起已废弃**，Android 10+ 不建议使用。现代替代是 `ContentProvider`/`Service` 显式暴露并用 `signature` 级权限保护，或直接用 `AndroidKeyStore` 之外的跨进程安全存储方案。

Q: 混淆能防止反编译吗？
A: **不能**。ProGuard/R8 做的四件事是**压缩（shrink）、优化（optimize）、混淆（obfuscate，重命名类/方法/字段）、预校验**，它只能**提高逆向成本**，无法阻止逆向——控制流、字符串常量、JNI 调用、资源都仍在 APK 中。真正敏感的逻辑应当放服务端、放进 TEE（StrongBox），或做 dex 加固/Native 化。同时必须保存 `mapping.txt` 以便还原线上崩溃堆栈。

## 八、篇幅评估与去留建议

**原文篇幅**：PDF 61 页，提取文本 2305 行 / 约 121 KB（约 8.3 万字符体量）。

**内容密度评估**：**中**。JCA/JCE 与 JSSE 部分（约占 60%）是体系化的、至今有效的硬知识；但 Android `keystore` daemon 的代码追踪（keymaster0/1 时代）已严重过时，且原书完全缺失类加载、Android 权限、APK 签名等面试高频内容——这些已由本 md 第五、六、七节补齐。

**建议**：**建议保留原 PDF**。理由是 JCA Provider 分层、`KeyChain` 到 native daemon 的完整调用链、以及「engine-based 私钥不可导出」这类细节，是本 md 之外的源码级补充，值得在需要深入排查密钥相关问题时回查；但日常复习与面试只看本 md 即可。

---

## 面试追问补充：Java Security

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：Java Security 的核心抽象是什么，边界在哪里？**  
**答：** 先给出职责与数据/线程边界，再说明它与相邻层的契约；工程上关注版本差异、失败模式和可观测性，避免只背 API。

**问 2：如果出现性能或稳定性问题，如何定位？**  
**答：** 建立“现象→指标→调用链→最小复现→修复→回归”闭环，优先用 Perfetto、日志、trace、heap dump 或网络抓包确认证据，并区分平均值与 P95/P99 长尾。

**问 3：有哪些容易被忽略的边界条件？**  
**答：** 重点检查生命周期重建、进程被杀、并发取消、异常传播、低内存/弱网、厂商差异和 API level 兼容；任何缓存、重试或异步回调都必须有上限和清理策略。

**问 4：方案如何做取舍和灰度？**  
**答：** 比较复杂度、包体/功耗、可回滚性、维护成本和安全面；通过 feature flag、分阶段发布、崩溃/ANR/耗时监控验证，异常时能快速关闭或回退。

**问 5：面试官继续追问实现细节时怎么答？**  
**答：** 沿“入口 API→关键数据结构→线程模型→系统调用→失败处理”展开，明确哪些是源码事实、哪些是项目经验，并给出一个可执行的验证实验。

### 针对本章的深入方向
- 结合本章已有内容补充：Provider、证书链、密钥生命周期与攻击面。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

