原文地址：http://mp.weixin.qq.com/s?__biz=MzU0NTkxOTM2MQ==&mid=2247484977&idx=1&sn=57ab3d0b34e3620711a8f1db5b0143f5&chksm=fb64dedfcc1357c9fa59b1143528ca369751e20ab8ba0d03f82a5a4e86a6b796ef6d8aa2e9bf

# Android源码通关录19：Android Keystore 与 KeyMint——私钥在哪里？

公众号：Android镇魔司 | 作者：阿杰m | 发布时间：2026-11-18 16:09

![封面图](Android源码通关录19：Android_Keystore_与_KeyMint——私钥在哪里？_img_06.jpg)

应用拿到一个 PrivateKey，用它签出了数据，但 getEncoded() 返回 null。这两个结果可以同时成立。Android Keystore 给应用的是一份**可以引用、受使用规则约束的私钥对象**。应用把待签名数据交给系统，拿回的是签名。实际密钥材料位于哪条边界内，要先确定设备采用的 KeyMint 后端。

想象一个需要当场盖章的窗口。申请者可以把文件交过去，带走盖过章的文件，印章继续留在窗口后面。同一个签名接口可以接到普通测试台，也可以接到有独立隔离的工作区。这正是本章要区分的两个问题：应用能导出什么，后端在哪里处理私钥。

![手机提交文件，签名结果返回，钥匙留在装置中](Android源码通关录19：Android_Keystore_与_KeyMint——私钥在哪里？_img_01.jpg)

## 19.1 先用一对密钥完成签名和验签

创建一对 EC P-256 密钥，生成参数允许签名和验签，摘要选 SHA-256。密钥使用本轮生成的 alias 命名。在 App 里通过 KeyStore 重新加载私钥引用后，调用 JCA 的 initSign → update → sign；再从证书取出公钥，用普通 EC 公钥验原消息和变更后的消息。完整可运行的 Activity 在 19.9。

```
// 教学节选，alias 为本轮测试别名，message 为待签名数据。
KeyPairGenerator generator = KeyPairGenerator.getInstance("EC", "AndroidKeyStore");
generator.initialize(new KeyGenParameterSpec.Builder(
        alias, KeyProperties.PURPOSE_SIGN | KeyProperties.PURPOSE_VERIFY)
        .setAlgorithmParameterSpec(new ECGenParameterSpec("secp256r1"))
        .setDigests(KeyProperties.DIGEST_SHA256)
        .build());
generator.generateKeyPair();

KeyStore store = KeyStore.getInstance("AndroidKeyStore");
store.load(null);
PrivateKey key = (PrivateKey) store.getKey(alias, null);
Signature signer = Signature.getInstance("SHA256withECDSA");
signer.initSign(key);
signer.update(message);
byte[] signature = signer.sign();
```

应用侧有三个独立观察：私钥接口是否提供编码、原消息能否验签、改动消息后验签能否拒绝。最后读 KeyInfo.getSecurityLevel()，记录后端报告的保护级别。**不提供编码和由硬件保护是两件事**，API 约束相同的两台测试设备可以采用不同实现。

| 概念 | 在这个实验里负责什么 |
| --- | --- |
| JCA 与 AndroidKeyStore Provider | JCA 提供 Java 入口，Provider 将密钥生成、条目读取和私钥签名转成对系统服务的请求。 |
| keystore2 | 管理调用身份、alias、条目和权限，选取相应 KeyMint 实例，维护正在进行的操作。 |
| KeyMint HAL | 提供 IKeyMintDevice 和 IKeyMintOperation，承接生成、操作初始化、分段输入和结束。 |
| TA 与 KeyMint 后端 | TA 是 Trusted Application。参考代码把密码学实现和 HAL 的 Binder 适配分开，产品可以将 TA 放在隔离运行环境内。 |

## 19.2 一张图看清系统分层和数据边界

![Android Keystore、认证服务与 KeyMint 后端分层](Android源码通关录19：Android_Keystore_与_KeyMint——私钥在哪里？_img_02.png)

应用进程里同时有 App 自己的 Java 代码和 Framework 提供的 JCA Provider。第一次跨进程通过 Binder 到 keystore2，第二次通过 Binder 到 KeyMint HAL。非安全参考 HAL 把消息交给**同一 HAL 进程里的 LocalTa 线程**。Trusty Rust HAL 则可以把序列化消息通过 Linux Trusty IPC 驱动交给独立运行的 TA。这两条后端分支共用 AIDL 契约，设备按自己的配置选择实现。

接上第二章的 Binder 路径。在 Java 一侧，AIDL 代理将参数装进 Parcel，进入 BinderProxy.transactNative。JNI 把事务交给本地 libbinder，IPCThreadState 用 BINDER_WRITE_READ 与 Binder Driver 交换请求和回复。主实验的 App 工作线程等待同步结果，事务由对应服务的 Binder 工作线程承接。同一次签名的多笔事务未必由同一条服务线程执行，密钥处理则在 HAL 后端完成。 BinderProxy JNI 事务 · libbinder 与 Binder Driver 交互

右侧认证支线由 LockSettings、Gatekeeper 或生物识别组件产生身份材料。对配置了认证策略的私钥，Keystore 和 KeyMint 把该材料与所请求的操作对应起来。普通签名实验不要求用户认证。RKP 是证书供应支线，只有进入相应的密钥认证分支才会用到它。

![生成、读取、开始签名、写入、结束与删除全程](Android源码通关录19：Android_Keystore_与_KeyMint——私钥在哪里？_img_03.png)

先沿同一条 alias 看生成和加载，再沿同一个操作对象看签名。**Key ID 表示哪把钥匙，operation 表示这一次签名**。每次需要继续输入数据时，客户端调用当次操作，不重复按名字找钥匙。

## 19.3 生成密钥时，Java 端只得到可用的对象

### 从参数和 alias 找到安全级别

固定 Framework 的 AndroidKeyStoreKeyPairGeneratorSpi.java · generateKeyPair 里，alias 和应用命名域先组成描述符。Provider 请求对应安全级别的 Binder 接口，使用该接口生成密钥。

```
KeyDescriptor descriptor = new KeyDescriptor();
descriptor.alias = mEntryAlias;
descriptor.domain = mEntryNamespace == KeyProperties.NAMESPACE_APPLICATION
        ? Domain.APP
        : Domain.SELINUX;
descriptor.nspace = mEntryNamespace;
descriptor.blob = null;

// 省略 try 块内的其他语句。
KeyStoreSecurityLevel iSecurityLevel = mKeyStore.getSecurityLevel(securityLevel);

KeyMetadata metadata = iSecurityLevel.generateKey(descriptor, mAttestKeyDescriptor,
        constructKeyGenerationArguments(), flags, additionalEntropy);
```

在本版本中，普通路径请求 TRUSTED_ENVIRONMENT，显式配置 StrongBox 才请求 STRONGBOX。这个请求级别用于查找已登记的实例。实例找不到时，服务端返回 HARDWARE_TYPE_UNAVAILABLE；应用需处理生成失败。**客户端提供 alias，服务端从 Binder 身份确定 APP namespace**。因此两个普通应用可以各自有同名 alias。

security_level.rs · generate_key 中，Domain::APP 的 nspace 改为调用者 UID，随后检查重新绑定的权限。

```
let caller_uid = AppUid::calling();

let key = match key.domain {
    Domain::APP => KeyDescriptor {
        domain: key.domain,
        nspace: caller_uid.0,
        alias: key.alias.clone(),
        blob: None,
    },
    _ => key.clone(),
};
// 下游还有数量检查和证明密钥选择。
```

### KeyMint 生成私钥，返回可保存的 blob

Keystore 的普通生成分支经 generate_key_and_retry_on_att_id_mismatch 进入 HAL 的 generateKey。Rust HAL 将 AIDL 参数转换为 GenerateKeyRequest，由所选传输通道交给 TA。参考实现的 generate_key 将材料生成和 blob 封装分开。NIST EC 分支由 self.imp.ec.generate_nist_key 产生材料。

```
let (key_material, chars) = self.generate_key_material(params)?;
self.finish_keyblob_creation(
    params,
    attestation_key,
    chars,
    key_material,
    keyblob::SlotPurpose::KeyGeneration,
)
```

KeyMint TA · keys.rs · Rust HAL · generateKey

HAL 返回 KeyCreationResult，包含 blob、密钥特征及可能的证书。keystore2 把结果存入条目，再把供客户端使用的 KeyMetadata 返回 Provider。这里的 blob 是后端包封后的数据，Keystore 能保存并在下一次请求时交回后端。硬件隔离路径下，明文私钥仍在受保护的边界内。

```
let user = caller_uid.owning_user();
self.store_new_key(key, creation_result, user, Some(flags)).context(ks_err!())
```

security_level.rs · 归档生成结果

## 19.4 加载 alias，把名字换成稳定的 Key ID

应用随后执行 getKey(alias, null)。Provider 造出 APP 域描述符，调用 KeyStore2.getKeyEntry。服务以调用 UID 加载 PUBLIC 信息，执行 GetInfo 权限检查。应当留意下面三个字段。**返回的 iSecurityLevel 指向已有条目对应的 Keystore 安全级别接口，metadata.key 是 KEY_ID，证书承载可公开使用的公钥**。

```
Ok(KeyEntryResponse {
    iSecurityLevel: i_sec_level,
    metadata: KeyMetadata {
        key: KeyDescriptor {
            domain: Domain::KEY_ID,
            nspace: key_id_guard.id(),
            ..Default::default()
        },
        keySecurityLevel: self.uuid_to_sec_level(key_entry.km_uuid()),
        certificate: key_entry.take_cert(),
        certificateChain: key_entry.take_cert_chain(),
        // 省略其余元数据字段。
    },
})
```

service.rs · get_key_entry · AndroidKeyStoreProvider.java · 加载并构造密钥对象

Provider 用返回的 ID、授权和接口构造 Java 密钥对象。以后该对象调用 getKeyIdDescriptor()，把 mKeyId 写入 Domain.KEY_ID 描述符的 nspace 字段，alias 和 blob 留空。对比两类描述符：在 APP 域，nspace 代表应用 UID；在 KEY_ID 域，同名字段承载数据库的条目 ID。若 alias 重新绑定到新钥匙，已加载的旧对象仍指向原 ID，后续访问可能失败，不会自动改用新钥匙。服务在 ID 路径也要核对使用权限。

![alias、Key ID、KeyMint blob 和签名操作各自保存的位置](Android源码通关录19：Android_Keystore_与_KeyMint——私钥在哪里？_img_04.png)

```
KeyDescriptor getKeyIdDescriptor() {
    KeyDescriptor descriptor = new KeyDescriptor();
    descriptor.nspace = mKeyId;
    descriptor.domain = Domain.KEY_ID;
    descriptor.alias = null;
    descriptor.blob = null;
    return descriptor;
}
```

AndroidKeyStoreKey.java · getKeyIdDescriptor 与 getEncoded

## 19.5 从 begin 追到签名返回

### initSign 取得一次操作

平台 Provider 的 engineInitSign 保存这把钥匙，调用 ensureKeystoreOperationInitialized。后者构造 PURPOSE_SIGN 和 ECDSA 的摘要参数，经密钥对象持有的安全级别 Binder 代理，用 KEY_ID 打开一次操作。

```
mOperation = mKey.getSecurityLevel().createOperation(
        mKey.getKeyIdDescriptor(),
        parameters);
```

AndroidKeyStoreSignatureSpiBase.java · 初始化操作

keystore2 此时读取密钥 blob，检查 KeyPerm::Use，按需要解开 Keystore 自己的外层保护，再把 blob、用途、操作参数和可能已有的认证 token 送到 IKeyMintDevice.begin。这一步取回的是**受本次生命周期约束的操作代理**。Rust HAL 把 TA 返回的内部操作句柄包装为 IKeyMintOperation，keystore2 再包装为面向 Framework 的 IKeystoreOperation。

```
self.keymint.begin(
    purpose,
    blob,
    operation_parameters,
    immediate_hat.as_ref(),
)
```

security_level.rs · create_operation · HAL · begin 与 Binder 包装

### update 和 finish 共用刚才的状态

Java 的 streamer 会攒小块。当前实现没有旧余量时，单次输入至少 2 KiB 才会主动发送，单块最多 32 KiB。有旧余量时，先尝试把旧块填满。样例的一次 update 送入 64 KiB，在没有旧余量的初次写入里会分成两次 32 KiB 更新。对照时把输入改成短消息，数据可能一直保留到 finish 才送出。只看一条 Java 方法日志，无法数出 HAL 收到多少次调用。

```
map_km_error(self.km_op.update(input, hat.as_ref(), tst.as_ref()))
```

消息全部交给当前操作后，finish 再传入可能剩余的最后一块，并等待运算结果。

```
map_km_error(self.km_op.finish(
    input,
    signature,
    hat.as_ref(),
    tst.as_ref(),
    confirmation_token.as_deref(),
))
```

ChunkedStreamer · 缓冲和分块 · operation.rs · update 和 finish

在签名路径里，finish 的 signature 参数为空，签名字节由后端计算后返回。Rust HAL 会按序列化通道的容量再次分块，每个消息都带上同一个内部 op_handle。TA 的 op_finish 先从操作表取出并移除这笔操作，再按算法分派。当前参考实现的 EcSign 将尾块交给已初始化的签名状态，随后执行 finish。P-256 配 SHA-256 的 BoringSSL 路径使用 EVP_DigestSignFinal 得到 DER 编码的签名字节，然后将它沿 HAL 和 keystore2 的回包返回 Java。 Rust HAL · update 分批 · KeyMint TA · op_finish · BoringSSL 实现 · finish

```
CryptoOperation::EcSign(mut op) => {
    if let Some(data) = data {
        op.update(data)?;
    };
    op.finish()
}
```

成功结束会将服务端操作标记为 Success，Java 清除本次操作状态但保留初始化用的密钥。主动放弃和资源回收可走 abort；keystore2 的操作实现还处理错误、驱逐及 Binder 对象丢失时的终止。已经结束的操作不应继续喂数据，重做一次签名要重新开始操作。样例之后用普通 EC 公钥做本地验签，验签阶段无需这把 Keystore 私钥。

## 19.6 同一接口，两种后端落点

### AOSP 非安全参考实现的进程内队列

AOSP 非安全参考 HAL · LocalTa 属于构建模块 android.hardware.security.keymint-service.nonsecure，创建两条消息队列。Binder 服务线程把请求写入队列后同步等待，HAL 进程中的单独 TA 线程执行 process 并返回序列化结果。这里没有从 HAL 额外跨到物理 TEE。

```
std::thread::spawn(move || {
    let mut ta = kmr_ta_nonsecure::build_ta();
    loop {
        let req_data: Vec<u8> = in_rx.recv().expect("failed to receive next req");
        let rsp_data = ta.process(&req_data);
        out_tx.send(rsp_data).expect("failed to send out rsp");
    }
});
```

**该非安全参考实现在 HardwareInfo 里也填 TrustedEnvironment**。因此开发镜像上的 KeyInfo 可用于观察软件报告值，但单凭一个枚举不能证明设备有真实硬件隔离。生产设备上的级别解释见官方接口契约。若业务需要向服务端证明安全属性，应在独立信任方验证可信证书链、挑战和适用状态。生产环境的硬件证明以证书链、挑战及对应的设备状态为依据。 默认 TA 的硬件信息 · KeyInfo 契约 · 验证密钥认证链

### Trusty 路径进入 Linux 驱动再到 TA

以下读的是采用 AOSP Trusty Rust HAL 的条件路径。入口 keymint_hal_main.rs 用 TipcChannel::connect 连接 com.android.trusty.keymint，设备默认是 /dev/trusty-ipc-dev0。消息的操作码和参数由 HAL 序列化，TIPC 负责通道传输。

```
let tipc_channel = Arc::new(Mutex::new(TipcChannel(connection)));

// 省略按构建特性发送启动信息的步骤。
register_binder_services(&tipc_channel, ALL_HALS, SERVICE_INSTANCE)?;
```

Trusty Rust KeyMint HAL · 建立连接和注册 · libtrusty-rs · TipcChannel

打开字符设备后，连接服务使用 TIPC_IOC_CONNECT。共享 virtio 队列传递消息，Linux 端的 vds_queue_txbuf 把发送缓冲送入 tx 队列。这个片段完成传递；ECDSA 由 TA 执行。

```
err = virtqueue_add_outbuf(vds->txvq, &sg, 1, mb, GFP_KERNEL);
need_notify = virtqueue_kick_prepare(vds->txvq);
```

Trusty IPC Driver · 发送队列 · 字符设备操作

Trusty 侧的 KeyMint TA 从端口接收请求，handle_message 进入同一套 km_ta.process(req_data)，回复可拆分后沿通道返回。HAL 收发失败会给出事务错误。这个固定驱动提交用于阅读接口，和所列系统源码不构成已部署的硬件组合。底层通知采用哪种传输、实际跑在什么执行环境，要对照产品的 VINTF、启动配置、内核模块和运行证据核实。 Trusty KeyMint TA · main · TA 接收和响应

## 19.7 认证和证书怎样接入

![Gatekeeper 与强生物识别把认证结果交给 Keystore 的流程](Android源码通关录19：Android_Keystore_与_KeyMint——私钥在哪里？_img_05.png)

### 锁屏凭据产生有时效的 HAT

以启用了锁屏凭据的设备为例，LockSettingsService 经 SyntheticPasswordManager 解锁 Synthetic Password 之后，可以用它派生的 Gatekeeper password 执行真实用户的 Gatekeeper 验证。读这条链要分开“用用户输入解开保护器”和“用派生材料执行 Gatekeeper 验证”两步。没有这层区分，容易把送到 HAL 的 providedPassword 误当成面向 App 暴露的原始 PIN。

```
return verifyChallengeInternal(gatekeeper, sp.deriveGkPassword(), challenge, userId);
```

SyntheticPasswordManager.java · verifyChallenge

固定版本的 gatekeeperd 查验调用权限和输入，向 AIDL Gatekeeper HAL 的 verify 传用户标识、challenge、句柄和待验证材料。目标设备若部署 Trusty Gatekeeper，参考 HAL 还有独立 Gatekeeper IPC 端口；实际设备可用其他经认证的实现。验证成功且带 token 时，daemon 通过 IKeystoreAuthorization.addAuthToken 将 HAT 交给 keystore2，失败或要求稍后重试走 Gatekeeper 的状态返回。

```
auto result = aidl_hw_device->verify(hw_userId, challenge, curPwdHandle, enteredPwd, &rsp);
```

HAL 返回成功并带有 token 时，gatekeeperd 将响应里的 HAT 转成授权接口的类型，再提交给 keystore2。

```
auto result = authzService->addAuthToken(authToken);
```

gatekeeperd.cpp · HAL verify · gatekeeperd.cpp · 提交 token · Trusty Gatekeeper IPC

HAT 包含 challenge、secure user ID、authenticator ID、类型、时间戳和 MAC 等字段。启用了时间窗口的密钥可在匹配成功的凭据认证后使用一段时间。keystore2 可先筛掉不满足策略的请求；KeyMint 对收到的 HAT 校验 MAC，并按密钥授权检查认证者身份、类型和时效。重新锁屏、改凭据、超时和计次属于不同机制，判断失败原因应回到密钥参数和设备状态。

### BiometricPrompt 把认证绑到某一次签名

按次认证的例子使用独立 alias，把 setUserAuthenticationRequired(true) 与 setUserAuthenticationParameters(0, KeyProperties.AUTH_BIOMETRIC_STRONG) 一起配置。设备先具备已录入的强生物识别和相应应用权限。以平台 BiometricPrompt 和 AIDL 强指纹为例，App 初始化 Signature，将同一个对象交给 BiometricPrompt.CryptoObject，在成功回调里从结果取回该对象继续签名。单次指纹未匹配时，系统可继续等待。用户取消、超时或收到终止错误时，放弃本次签名请求。19.9 的实验使用无认证的密钥，这条分支单独阅读或在符合条件的设备上验证。

这笔签名的 challenge 来自 KeyMint 的 begin 返回值。keystore2 的 finalize_create_authorization 将这个值登记为等待 HAT 的索引，并经 CreateOperationResponse.operationChallenge 返回给 Framework。Signature SPI 持有同一 challenge，CryptoObject.getOpId() 再从该 Signature 取得它。只在当前按次认证分支沿这条链追同一个值；普通操作在系统没有返回 challenge 时，Java 可能用另行生成的句柄供接口标识。 keystore2 · 登记并返回 challenge · Framework · 提取 challenge · CryptoObject.java · getOpId

```
mCryptoObject = crypto;
final long operationId = crypto != null ? crypto.getOpId() : 0L;
authenticateInternal(operationId, cancel, executor, callback, userId);
```

BiometricPrompt.java · 传递操作 ID

Framework 将 operation ID 交给认证服务。AIDL Fingerprint 客户端把它交给 HAL session 的 authenticateWithContext 或 authenticate。HAL 的成功回调带回 HAT，Fingerprint 的 AIDL 响应处理器交还给认证客户端，再由 BiometricPrompt 会话处理强传感器返回的 token，尝试注入授权服务后才回调应用。本次身份证明回调成功，后续操作仍要等实际 token 校验。传感器原始采样与匹配实现位于产品后端，公开 Framework 到 HAL 路径可读，具体 sensor 芯片、驱动和 TA 需要对应设备材料。

```
final int result = mKeyStoreAuthorization.addAuthToken(mTokenEscrow);
```

FingerprintAuthenticationClient.java · HAL session 调用 · AidlResponseHandler.java · HAT · AuthSession.java · 注入并回调

keystore2 用 challenge 查找等候这一认证的操作，update 或 finish 带上匹配 token 送 KeyMint。对于按次认证，TA 核对 challenge 是否对应当前操作，还会核对 MAC、允许的认证类型和 SID。完成一次身份识别并不自动放行另一笔独立签名。这条按次认证路径中，token 未抵达、challenge 或身份不匹配，可能在 update 或 finish 返回 KEY_USER_NOT_AUTHENTICATED。如果建立操作时就发现不存在可用认证资格，应用也可能更早在 initSign 收到异常。 enforcements.rs · 按操作等待 token · KeyMint TA · 检查 HAT

### RKP 给证明链准备证书

App 的普通签名使用业务私钥。若请求生成一把带硬件证明的密钥，例如设置 setAttestationChallenge，系统才可能从 RKP 取得用于证明的密钥与证书材料。当前固定版本里，无调用者指定的证明密钥（attestation key）、存在 attestation challenge、没有 device-unique attestation 标签时，Keystore 进入 RKPD 查询分支。能否得到结果还取决于安全级别对应的组件及设备配置。

```
None if challenge_present && !is_device_unique_attestation => rem_prov_state
    .get_rkpd_attestation_key_and_certs(key, caller_uid, params)
    .context(ks_err!("Trying to get attestation key from RKPD."))
    .map(|result| {
        result.map(|(attestation_key, attestation_certs)| {
            AttestationKeyInfo::RkpdProvisioned { attestation_key, attestation_certs }
        })
    }),
```

attestation_key_utils.rs · 选择证明密钥

RKPD 检查现有密钥池。需要补充时，调用 IRemotelyProvisionedComponent 生成待证明的密钥材料，通过该组件生成 CSR，再把 CSR 发给配置的服务器签出证书。当 IRemotelyProvisionedComponent 的接口版本至少为 3 时，SystemInterface 调用 generateCertificateRequestV2，由服务器回复证书链，系统关联后存入池，最后经回调把相应 key blob 和证书链提供给系统消费者。旧版本可有另一套 CSR 调用。连接失败、服务拒绝、池为空和返回不匹配分别在对应节点排查。主实验没有设置 attestation challenge，因此不依赖这条 RKP 网络路径。

```
byte[] csrBytes = mBinder.generateCertificateRequestV2(macedKeysToSign, challenge);
```

RKP HAL 契约 · SystemInterface.java · CSR · Provisioner.java · 请求证书并匹配结果

## 19.8 清理条目，按失败位置排查

验签结束后，App 调用 deleteEntry(alias)；Provider 将它送到 keystore2 的 deleteKey。服务读取调用者，检查删除权限，然后在 Keystore 数据库解除条目绑定。遗留 blob 按清理流程处理，是否需要另行调用 HAL 做清理要看条目状态和后端。这轮只验证**该 alias 查不到私钥**。此前复制到 App 的公钥和签名仍可用于验签。

```
db.borrow_mut().unbind_key(key, KeyType::Client, caller_uid, |k, av| {
    check_key_permission(KeyPerm::Delete, k, &av)
        .context(ks_err!("During delete_key."))
})
```

service.rs · delete_key · database.rs · unbind_key

| 看到的结果 | 从哪一段开始排查 |
| --- | --- |
| 生成抛出 ProviderException，原因指向硬件类型不可用 | 查看请求的安全级别及设备所声明的实例。StrongBox 是显式选择，设备支持要单独确认。 |
| getKey 返回空 | 核对 alias、调用 UID、生成是否完成及条目是否刚删除；别名属于其命名空间。 |
| initSign 或 sign 失败 | 核对用途与摘要，检查密钥是否失效、操作是否为活动状态，认证密钥还要检查 HAT 和挑战。 |
| 同一消息验签失败，或改过的消息也验过 | 对照公钥、算法、签名格式以及消息字节是否为同一个输入；不要只比对文本显示。 |
| 只看到接口存在或级别值 | 补看 VINTF 与运行日志，再决定是否需要验证 Trusty 驱动、TA 和产品的隔离边界。 |

## 19.9 一个普通 App 的完整对照实验

在 Android Studio 用 Empty Views Activity 新建 Java 工程，包名 com.example.keystoretrace，minSdk 31。使用下方完整类替换 MainActivity.java，保留生成的 Activity 声明。主实验无额外 Android 权限，在 Android 12 或更新的模拟器或测试机运行。IDE 选择对应设备并运行 App 后，先在 Host 终端用同一设备的 serial 开始观察，随后再点击界面按钮。

```
adb devices -l
read -r -p '输入本轮设备 serial：' serial
adb -s "$serial" shell getprop ro.build.fingerprint
adb -s "$serial" logcat -s KeystoreTrace:I '*:S'
```

观察同一个 start alias=chapter19-… 开始的单次操作。成功时应有 nonExportable=true verified=true changedVerified=false，随后出现同一 alias 的 deleted。securityLevel 记录设备报告的值。常见值为 0（软件）、1（TEE）和 2（StrongBox）。对非安全参考镜像，仍按 19.6 的方法确认实际后端。本样例运行在 App 的单一工作线程，按钮只发起请求及显示结果。每轮 alias 随机生成，finally 清理该轮条目；若进程被系统终止，仍可能来不及清理。失败时看 run failed 的异常及 cleanup failed 的独立记录。

需要确认产品后端时，在另一 Host 终端输入同一设备的 serial 后读取服务名、镜像配置及 Trusty 节点。权限不足、没有节点、只有服务名都各自记录，不能由单一结果反推出隔离情况。

```
read -r -p '输入本轮设备 serial：' serial
adb -s "$serial" shell service list | grep -E 'keystore2|keymint|gatekeeper|fingerprint'
adb -s "$serial" shell 'ls -l /dev/trusty-ipc-dev0'
adb -s "$serial" shell 'grep -ril keymint /vendor/etc/vintf /odm/etc/vintf 2>/dev/null'
```

当你只有普通模拟器时，签名验签对照仍有意义。日志能证明本轮 App 请求与结果，具体经过的内核或硬件实现要有匹配的设备证据。本文示例已用 SDK 35 的 android.jar 编译核对 Java 接口，本轮没有安装或执行设备实验。认证和 RKP 是源码阅读支线，没有用主实验的预期结果代替验证。

```
package com.example.keystoretrace;

import android.app.Activity;
import android.os.Bundle;
import android.security.keystore.KeyGenParameterSpec;
import android.security.keystore.KeyInfo;
import android.security.keystore.KeyProperties;
import android.util.Log;
import android.widget.Button;
import android.widget.LinearLayout;
import android.widget.TextView;

import java.security.KeyFactory;
import java.security.KeyPairGenerator;
import java.security.KeyStore;
import java.security.PrivateKey;
import java.security.PublicKey;
import java.security.Signature;
import java.security.spec.ECGenParameterSpec;
import java.security.spec.X509EncodedKeySpec;
import java.util.UUID;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

public final class MainActivity extends Activity {
    private static final String TAG = "KeystoreTrace";
    private static final String PROVIDER = "AndroidKeyStore";
    private static final String ALGORITHM = "SHA256withECDSA";
    private final ExecutorService worker = Executors.newSingleThreadExecutor();

    @Override
    public void onCreate(Bundle state) {
        super.onCreate(state);
        LinearLayout layout = new LinearLayout(this);
        layout.setOrientation(LinearLayout.VERTICAL);
        Button run = new Button(this);
        run.setText("生成、签名、验签并清理");
        TextView output = new TextView(this);
        layout.addView(run);
        layout.addView(output);
        setContentView(layout);

        run.setOnClickListener(view -> {
            run.setEnabled(false);
            output.setText("运行中");
            worker.execute(() -> {
                String result;
                try {
                    result = sample();
                } catch (Exception e) {
                    Log.e(TAG, "run failed", e);
                    result = "失败，查看 KeystoreTrace 日志";
                }
                String displayed = result;
                runOnUiThread(() -> {
                    if (isDestroyed()) return;
                    output.setText(displayed);
                    run.setEnabled(true);
                });
            });
        });
    }

    private static String sample() throws Exception {
        String alias = "chapter19-" + UUID.randomUUID();
        KeyStore store = KeyStore.getInstance(PROVIDER);
        store.load(null);
        Log.i(TAG, "start alias=" + alias);
        boolean cleanupNeeded = false;
        Exception originalFailure = null;
        try {
            KeyPairGenerator generator = KeyPairGenerator.getInstance(
                    KeyProperties.KEY_ALGORITHM_EC, PROVIDER);
            generator.initialize(new KeyGenParameterSpec.Builder(
                    alias, KeyProperties.PURPOSE_SIGN | KeyProperties.PURPOSE_VERIFY)
                    .setAlgorithmParameterSpec(new ECGenParameterSpec("secp256r1"))
                    .setDigests(KeyProperties.DIGEST_SHA256)
                    .build());
            cleanupNeeded = true;
            generator.generateKeyPair();

            PrivateKey privateKey = (PrivateKey) store.getKey(alias, null);
            if (privateKey == null || store.getCertificate(alias) == null) {
                throw new IllegalStateException("generated entry could not be loaded");
            }
            KeyInfo info = KeyFactory.getInstance(privateKey.getAlgorithm(), PROVIDER)
                    .getKeySpec(privateKey, KeyInfo.class);
            boolean nonExportable = privateKey.getEncoded() == null;
            PublicKey publicKey = KeyFactory.getInstance("EC").generatePublic(
                    new X509EncodedKeySpec(store.getCertificate(alias).getPublicKey().getEncoded()));

            byte[] message = new byte[64 * 1024];
            message[0] = 19;
            Signature signer = Signature.getInstance(ALGORITHM);
            signer.initSign(privateKey);
            signer.update(message);
            byte[] signature = signer.sign();

            Signature verifier = Signature.getInstance(ALGORITHM);
            verifier.initVerify(publicKey);
            verifier.update(message);
            boolean verified = verifier.verify(signature);
            message[0] = 20;
            verifier.initVerify(publicKey);
            verifier.update(message);
            boolean changedVerified = verifier.verify(signature);

            String result = "securityLevel=" + info.getSecurityLevel()
                    + " nonExportable=" + nonExportable
                    + " verified=" + verified + " changedVerified=" + changedVerified;
            Log.i(TAG, result);
            if (!nonExportable || !verified || changedVerified) {
                throw new IllegalStateException("unexpected signature result");
            }
            return result + "\n本轮别名已清理";
        } catch (Exception e) {
            originalFailure = e;
            throw e;
        } finally {
            if (cleanupNeeded) {
                try {
                    store.deleteEntry(alias);
                    if (store.getKey(alias, null) != null) {
                        throw new IllegalStateException("entry still resolves after deletion");
                    }
                    Log.i(TAG, "deleted alias=" + alias);
                } catch (Exception e) {
                    if (originalFailure == null) throw e;
                    originalFailure.addSuppressed(e);
                    Log.e(TAG, "cleanup failed alias=" + alias, e);
                }
            }
        }
    }

    @Override
    protected void onDestroy() {
        // 已开始的一轮继续执行 finally，退出页面不取消其清理。
        worker.shutdown();
        super.onDestroy();
    }
}
```

回到开头的问题。应用只握有描述符所标识的私钥对象，服务用对应 blob 让 KeyMint 完成指定操作。原消息验过、修改后验不过，说明签名与该消息、公钥相符。要回答私钥明文处于哪条边界内，还得沿 HAL 实例追到实际后端。下次看到同一个应用 API 在两台设备上都能工作，可以先问这两台设备各部署了哪一个实现。

## 参考资料

• Android Keystore 系统

• Android 硬件支持的 Keystore 与 KeyMint

• Android 身份认证与 HardwareAuthToken

• Gatekeeper 架构

• BiometricPrompt 与密码学操作

• KeyInfo.getSecurityLevel

• 验证硬件支持的密钥对

• Keystore2/KeyMint 系统服务固定源码

• Rust KeyMint 固定源码及 HAL、TA 分工

• Trusty 文档

• Trusty KeyMint 驱动参考
