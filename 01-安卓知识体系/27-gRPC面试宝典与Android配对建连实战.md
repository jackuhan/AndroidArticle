# gRPC 面试宝典：原理、Android 实战与「BLE/WiFi 配对后建连」全流程

> 面向资深 Android 工程师。四大板块：核心原理 / Android 实战代码 / 配对建连全流程（BLE、WiFi）/ 面试宝典问答。
> 案例贯穿 MagicDog 机器狗项目（BLE 配对 → WiFi 配网 → gRPC 控制 192.168.12.1:50051），代码可直接改造复用。
> 依赖版本为 2025 年示例（grpc-java 1.68.x / grpc-kotlin 1.4.x），落地时以官方最新为准。

## 一、gRPC 核心知识点

### 1. gRPC 是什么

gRPC 是 Google 开源的 RPC（Remote Procedure Call）框架，核心主张：**像调用本地方法一样调用远程服务**。一个 `.proto` 文件同时定义服务接口和消息结构，`protoc` 为多语言生成客户端/服务端代码，调用方只面对本地 Stub 对象，不面对 HTTP 细节。

诞生背景：Google 内部大量服务间调用最初基于 Protobuf 自研 RPC（Stubby），gRPC 是 Stubby 的标准化开源版，把传输层从私有协议切换到标准 HTTP/2，换取防火墙友好、多语言生态和云原生兼容。

### 2. 协议栈：HTTP/2 + Protobuf 双支柱

```text
┌─────────────────────────────────────────────┐
│ 业务代码（只面对 Stub，像调本地对象）            │
├─────────────────────────────────────────────┤
│ gRPC 层：Channel / Stub / Call / Interceptor  │  ← 连接复用、流控、取消、重试
├─────────────────────────────────────────────┤
│ 序列化：Protobuf（二进制，schema 驱动）          │  ← 替代 JSON/XML
├─────────────────────────────────────────────┤
│ 传输：HTTP/2（单连接多路复用、头部压缩、流）      │  ← 替代 HTTP/1.1 短连接
├─────────────────────────────────────────────┤
│ 安全：TLS（默认）/ plaintext（局域网内网）       │
└─────────────────────────────────────────────┘
```

两个关键设计决策：
- **Protobuf 二进制编码**：同样结构比 JSON 小 30%~60%，解析快数倍，且强类型契约由 schema 约束，接口演进可前后兼容
- **HTTP/2 作为载体**：不是为 Web 浏览器服务，而是为了复用成熟的传输层（TLS、连接管理、多路复用），同时获得流式语义（Stream）

### 3. gRPC 与同类技术选型对比

| 维度 | gRPC | REST/HTTP+JSON | WebSocket | MQTT | DDS(FastDDS) |
| --- | --- | --- | --- | --- | --- |
| 传输 | HTTP/2 | HTTP/1.1 | TCP（自定义帧） | TCP | UDP 组播/单播 |
| 序列化 | Protobuf 二进制 | JSON 文本 | 任意 | 二进制/文本 | CDR 二进制 |
| 交互模式 | 一元+三种流 | 请求响应 | 双工消息 | 发布订阅 | 发布订阅 |
| 接口契约 | .proto 强契约 | OpenAPI（弱约束） | 无标准 | Topic 约定 | IDL 契约 |
| 实时控制 | 强（流式 RPC） | 弱（轮询/长轮询） | 强 | 中（依赖 broker） | 强（无 broker） |
| 浏览器支持 | 需 gRPC-Web 代理 | 原生 | 原生 | 需库 | 无 |
| 典型场景 | 微服务、设备控制 | 开放 API、CRUD | 即时通讯、推送 | 物联网上报 | 车载/机器人总线 |

选型结论：**设备实时控制（高频、低延迟、双向流）选 gRPC 或 DDS；开放给第三方/浏览器选 REST；弱网上报选 MQTT**。MagicDog 项目用 gRPC 正是看中流式 RPC + 强契约。

### 4. 四种通信模式

| 模式 | 语义 | proto 写法 | 适用场景 | MagicDog 对应 |
| --- | --- | --- | --- | --- |
| 一元（Unary） | 一请求一响应 | `rpc A(Request) returns (Reply)` | 命令下发、查询 | setMode / setPattern / setExtmonOrder |
| 服务端流 | 一请求，流式响应 | `rpc B(Request) returns (stream Reply)` | 状态订阅、事件推送 | subscribeRobotState（电量/姿态持续上报） |
| 客户端流 | 流式请求，一响应 | `rpc C(stream Request) returns (Reply)` | 批量上传、数据汇总 | 离线轨迹上报 |
| 双向流 | 双方流式 | `rpc D(stream Request) returns (stream Reply)` | 实时连续控制 | 摇杆控制（100ms 周期收发） |

### 5. 核心对象模型

```text
ManagedChannel（连接池，全局唯一，可复用）
   │  create
   ├──▶ BlockingStub（阻塞调用，适合后台线程一次性调用）
   ├──▶ Stub / FutureStub（异步 StreamObserver 回调）
   ├──▶ CoroutineStub（Kotlin 协程 / Flow 封装）
   └──▶ Interceptor 链（ClientInterceptors.intercept(channel, i1, i2)）
            │
            ▼
       ClientCall（单次调用）
            ├── CallOptions（deadline / 压缩 / headers）
            ├── Metadata（自定义 header，如 token）
            └── Status（code + description + trailers）
```

要点：
- **Channel 是重资源**：内部管理 HTTP/2 连接、线程池、DNS 解析，全局复用；**Stub 是轻量门面**，每次调用创建成本可忽略
- 一个 Channel 到 `192.168.12.1:50051`，所有 RPC 复用同一条 TCP 连接（HTTP/2 多路复用），这就是摇杆 100ms 高频下发不重建连接的原因

### 6. HTTP/2 多路复用为什么对机器人控制重要

HTTP/1.1 一次连接同时只能处理一个请求，6 个并发请求要开 6 条 TCP；HTTP/2 在一条连接上用 Stream ID 并行交错多路帧。对机器狗控制意味着：
- 摇杆流、状态订阅流、命令调用**三者共享一条 TCP**，不互相阻塞
- 头部用 HPACK 压缩（静态表 + 动态表 + 哈夫曼编码），重复请求头几乎零开销
- 服务端可主动 push（Server Push / Stream），状态变化实时推给 App，无需轮询

### 7. Protobuf 编码与 schema 演进

(1) 编码原理：每个字段是 `tag + value`，tag = `field_number << 3 | wire_type`。varint 用 7 bit 表示数据、最高位作延续标志，小数字 1 字节搞定。field_number < 16 时 tag 只占 1 字节——这就是为什么**高频字段编号要分配在 1~15**。

(2) schema 演进三原则：
- **字段编号永久绑定语义**，一旦发布绝不复用；废弃字段用 `reserved 4, 5;` 占位，防止后人误用旧编号导致新旧版本解析错乱
- 只增字段不删字段，旧版遇到新字段跳过（未知字段保留），保证前后向兼容
- 需要显式判空用 `optional`（proto3 支持）；互斥字段用 `oneof`（省空间且天然互斥）

### 8. 版本与生态选型（Android/Flutter）

| 组件 | 选型 | 说明 |
| --- | --- | --- |
| 传输实现 | `io.grpc:grpc-okhttp` | Android 官方推荐；Netty 在 Android 的 NIO selector 有兼容坑 |
| 消息生成 | `grpc-protobuf-lite` + `protoc` builtins `lite` | protobuf-lite 体积约为完整版 1/3，移动端必选 |
| 阻塞/异步 Stub | `grpc-stub` | Java 风格 API |
| 协程 API | `grpc-kotlin-stub` | 生成 `XxxCoroutineStub`，流式映射为 Flow |
| 车机 Flutter 端 | `grpc-dart` | `ClientChannel` + 生成 client，与 grpc-java 互通 |
| 服务端 | grpc-java / grpc-go | 同一份 proto 跨语言，机器狗固件常用 C++/Go |

## 二、Android 端 gRPC 实战（关键代码全解）

### 1. 工程配置：proto + Gradle

`src/main/proto/magicdog.proto`：

```protobuf
syntax = "proto3";
package magicdog;
option java_package = "com.magicdog.grpc";
option java_multiple_files = true;

service MagicDogService {
  rpc setMode(CheckoutModeRequest) returns (CheckoutModeReply);
  rpc setPattern(CheckoutPatternRequest) returns (CheckoutPatternReply);
  rpc setExtmonOrder(ExtMonOrderRequest) returns (ExtMonOrderReply);
  rpc subscribeRobotState(StateRequest) returns (stream RobotState);  // 服务端流
  rpc sendRocker(stream Rocker) returns (RockerReply);                // 客户端流
  rpc joystickControl(stream Rocker) returns (stream RockerReply);    // 双向流
}

message CheckoutModeRequest { string sender_ip = 1; int32 mode = 2; }
message CheckoutModeReply   { bool succeed = 1; string message = 2; }
message Rocker              { string sender_ip = 1; float left_h = 2; float left_v = 3; float right_h = 4; float right_v = 5; }
message RockerReply         { int32 code = 1; }
message StateRequest        { string sender_ip = 1; }
message RobotState          { int32 batt_soc = 1; bool is_remote_mode = 2; }
```

`build.gradle.kts`：

```kotlin
plugins {
    id("com.android.application")
    id("com.google.protobuf") version "0.9.5"
}

android {
    sourceSets["main"].proto.srcDir("src/main/proto")
}

protobuf {
    protoc { artifact = "com.google.protobuf:protoc:3.25.5" }
    plugins {
        create("grpc-java") { artifact = "io.grpc:protoc-gen-grpc-java:1.68.1" }
        create("grpc-kotlin") { artifact = "io.grpc:protoc-gen-grpc-kotlin:1.4.1:jdk8@jar" }
    }
    generateProtoTasks {
        all().forEach { task ->
            task.builtins { create("java") { option("lite") } }   // Android 用 lite 运行时
            task.plugins { create("grpc-kotlin") }                // 生成 CoroutineStub
        }
    }
}

dependencies {
    implementation("io.grpc:grpc-okhttp:1.68.1")          // Android 传输层
    implementation("io.grpc:grpc-protobuf-lite:1.68.1")   // lite 消息
    implementation("io.grpc:grpc-stub:1.68.1")            // 同步/异步 Stub
    implementation("io.grpc:grpc-kotlin-stub:1.4.1")      // Flow 风格 API
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.9.0")
}
```

### 2. Channel 构建：Android 必须用 OkHttp 传输

```kotlin
object DogGrpcFactory {
    fun createChannel(dogIp: String, port: Int = 50051): ManagedChannel =
        OkHttpChannelBuilder.forAddress(dogIp, port)
            .usePlaintext()                                  // 局域网无 TLS
            .keepAliveTime(30, TimeUnit.SECONDS)             // 与 Socket 心跳对齐：30s
            .keepAliveTimeout(10, TimeUnit.SECONDS)          // 10s 未响应判超时
            .keepAliveWithoutCalls(true)                     // 空闲也 PING，及早发现狗断电
            .maxInboundMessageSize(4 * 1024 * 1024)          // 限制入站消息，防 OOM
            .build()

    fun coroutineStub(channel: ManagedChannel) =
        MagicDogServiceGrpcKt.MagicDogServiceCoroutineStub(channel)
}
```

为什么不用 NettyChannel：Netty 的 NIO selector 在部分 Android 版本有空转耗电问题，且 Netty 的 handler 线程模型与 Android 主线程模型叠加后调试困难；`grpc-okhttp` 基于 OkHttp，与 Retrofit/OkHttp 连接池生态一致，包体更小。

### 3. 一元调用三种写法

```kotlin
// 写法一：协程（推荐，grpc-kotlin 生成）
suspend fun switchMode(stub: MagicDogServiceCoroutineStub, senderIp: String, mode: Int) {
    val reply = stub.withDeadlineAfter(2, TimeUnit.SECONDS).setMode(
        CheckoutModeRequest.newBuilder().setSenderIp(senderIp).setMode(mode).build()
    )
    if (!reply.succeed) toast("切换失败: ${reply.message}")
}

// 写法二：阻塞（适合 WorkerThread 中一次性调用，切勿放主线程）
fun switchModeBlocking(stub: BlockingStub, senderIp: String, mode: Int) {
    try {
        val reply = stub.setMode(
            CheckoutModeRequest.newBuilder().setSenderIp(senderIp).setMode(mode).build()
        )
    } catch (e: StatusRuntimeException) {
        when (e.status.code) {
            Status.Code.DEADLINE_EXCEEDED -> retryLater()
            Status.Code.UNAVAILABLE -> reconnect()
            else -> log(e)
        }
    }
}

// 写法三：异步回调（Java 风格，无协程环境）
fun switchModeAsync(stub: MagicDogServiceStub, senderIp: String, mode: Int) {
    stub.setMode(
        CheckoutModeRequest.newBuilder().setSenderIp(senderIp).setMode(mode).build(),
        object : StreamObserver<CheckoutModeReply> {
            override fun onNext(v: CheckoutModeReply) { /* 主线程 post */ }
            override fun onError(t: Throwable) { /* 错误处理 */ }
            override fun onCompleted() {}
        }
    )
}
```

### 4. 服务端流：状态订阅

```kotlin
fun subscribeState(scope: CoroutineScope, stub: MagicDogServiceCoroutineStub, senderIp: String) {
    scope.launch {
        stub.subscribeRobotState(StateRequest.newBuilder().setSenderIp(senderIp).build())
            .catch { e -> logGrpcError(e) }          // Flow 的 catch 对应 onError
            .collect { state ->                       // 每次 onNext
                batteryFlow.value = state.battSoc     // 驱动 UI
            }
    }
}
```

### 5. 双向流：摇杆连续控制（MagicDog 案例）

核心诉求：100ms 周期持续下发摇杆量，松手发全 0 并关闭流。用 `callbackFlow` 产输入、双向流 RPC 收发，协程取消即关闭 gRPC 流：

```kotlin
class JoystickStreamManager(private val stub: MagicDogServiceCoroutineStub) {
    private var job: Job? = null

    fun start(scope: CoroutineScope, senderIp: String) {
        if (job?.isActive == true) return
        val rockerInput: Flow<Rocker> = callbackFlow {
            val timer = Timer()
            timer.scheduleAtFixedRate(100, 100) {      // 100ms 周期
                trySend(currentRocker(senderIp))
            }
            awaitClose { timer.cancel() }              // 协程取消 → 停 timer → 关流
        }
        job = scope.launch {
            try {
                stub.joystickControl(rockerInput)       // 双向流：Flow in, Flow out
                    .catch { e -> handleStreamError(e) }
                    .collect { reply -> /* 狗的运动状态回执 */ }
            } catch (e: CancellationException) {
                stub.sendRocker(flowOf(zeroRocker(senderIp)))  // 收尾：发停车帧
                throw e
            }
        }
    }

    fun stop() {
        job?.cancel()   // 取消协程 → grpc-kotlin 自动 cancel 底层 ClientCall
    }
}
```

要点：grpc-kotlin 的 Flow 取消会传播为 gRPC `Call` 的 cancel，**不需要手动关流**；对比专利里 Flutter 侧的 `GrpcStreamManager().closeStickStream()`，Android 侧用协程结构化并发更稳。

### 6. Deadline、取消与 Scope

```kotlin
// 单次调用 deadline（覆盖 stub 级默认）
val reply = stub.withDeadlineAfter(2, TimeUnit.SECONDS).setExtmonOrder(orderRequest { orderId = 115 })

// 全局 scope 管理：页面级 scope + try/finally 保证退出时 channel 不泄漏
class DogControlFragment : Fragment() {
    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main.immediate)
    override fun onDestroyView() { scope.cancel(); super.onDestroyView() }
}
```

### 7. Interceptor：鉴权 token + 日志

```kotlin
// 方式一：MetadataUtils 附加全局 header（最简）
fun attachToken(channel: ManagedChannel, token: String): ManagedChannel {
    val header = Metadata().apply {
        put(Metadata.Key.of("x-dog-token", Metadata.ASCII_STRING_MARSHALLER), token)
    }
    return ClientInterceptors.intercept(channel, MetadataUtils.newAttachHeadersInterceptor(header))
}

// 方式二：自定义 Interceptor 打点（耗时/状态码，供 APM 采集）
class GrpcMetricsInterceptor : ClientInterceptor {
    override fun <Req, Resp> interceptCall(
        method: MethodDescriptor<Req, Resp>,
        options: CallOptions,
        next: Channel
    ): ClientCall<Req, Resp> = object : ForwardingClientCall.SimpleForwardingClientCall<Req, Resp>(
        next.newCall(method, options)
    ) {
        override fun start(responseListener: Listener<Resp>?, headers: Metadata?) {
            val startNs = System.nanoTime()
            super.start(object : Listener<Resp>() {
                override fun onClose(status: Status, trailers: Metadata?) {
                    Metrics.report(method.fullMethodName, status.code, System.nanoTime() - startNs)
                    responseListener?.onClose(status, trailers)
                }
            }, headers)
        }
    }
}
```

### 8. Status Code 与错误处理

| Status Code | 含义 | 典型原因 | 处理策略 |
| --- | --- | --- | --- |
| OK | 成功 | — | — |
| DEADLINE_EXCEEDED | 超过 deadline | 狗执行慢/网络差 | 特技类可重查状态，控制类不盲目重发（防重复动作） |
| UNAVAILABLE | 连接不可用 | 狗关机/WiFi 断开 | 触发重连状态机 |
| CANCELLED | 调用被取消 | 协程 cancel/页面退出 | 静默处理 |
| INVALID_ARGUMENT | 参数错误 | 步态 ID 不存在 | 前端 bug，上报 |
| UNIMPLEMENTED | 固件无此 RPC | 狗固件版本旧 | 提示升级固件 |
| PERMISSION_DENIED | 鉴权失败 | token 过期 | 重新配对取 token |
| RESOURCE_EXHAUSTED | 流/资源超限 | 双向流未关 | 检查流泄漏 |

### 9. 连接状态监听与重连

gRPC Channel 内部自带断线重连（TRANSIENT_FAILURE 时自动退避重试），业务层监听状态用于 UI 提示和极端场景（狗重启换 IP）重建：

```kotlin
fun monitorChannel(channel: ManagedChannel, onChange: (ConnectivityState) -> Unit) {
    val callback = object : Runnable {
        override fun run() {
            val state = channel.state ?: return
            onChange(state)
            if (state != ConnectivityState.SHUTDOWN) {
                channel.notifyWhenStateChanged(state, this)   // 重新注册，形成回调环
            }
        }
    }
    channel.notifyWhenStateChanged(channel.state, callback)
}
// 用法：READY → 隐藏"重连中"；TRANSIENT_FAILURE → 显示横幅；IDLE 久无调用 → 发探测 RPC 唤醒
```

### 10. 车机 Flutter 端对照（grpc-dart）

```dart
final channel = ClientChannel('192.168.12.1', port: 50051,
  options: ChannelOptions(credentials: ChannelCredentials.insecure()));
final client = MagicDogServiceClient(channel);
await client.setMode(CheckoutModeRequest(senderIp: carIp, mode: 1));   // 遥控模式
final stateStream = client.subscribeRobotState(StateRequest(senderIp: carIp));
```

## 三、配对建连全流程：BLE/WiFi 配对后如何切到 gRPC（重点）

### 1. 三种配对拓扑对比

| 方案 | 流程 | 优点 | 缺点 | 适用 |
| --- | --- | --- | --- | --- |
| A：BLE 配对 + 手机连狗 AP | BLE 发现配对 → GATT 写 AP 凭据 → WifiNetworkSpecifier 连狗热点 → gRPC 到狗 IP | 不依赖外网，狗可带出门；配对信息一次存储 | 手机占用了 WiFi（连狗 AP 期间不能上外网） | MagicDog 手机 App 实证路线 |
| B：BLE 配对 + 狗入家庭 WiFi | BLE 写家庭 WiFi 凭据 → 狗 station 接入路由器 → 手机与狗同网段 → gRPC | 手机正常上网，可远程控制 | 依赖路由器，狗不能离网 | 家庭固定场景 |
| C：BLE 直连控制（降级） | GATT notify 收发控制帧 | 无 WiFi 也能基础控制 | 带宽低（MTU 限制）、无视频 | 配网失败兜底 |

### 2. 端到端时序（方案 A）

```text
[手机 App]                      [机器狗]                      [网络层]
   |  BLE scan(过滤厂商 UUID)      |                            |
   |----------------------------->|  广播                        |
   |  connectGatt(TRANSPORT_LE)   |                            |
   |----------------------------->|  GATT 连接                   |
   |  discoverServices            |                            |
   |----------------------------->|  返回 service/characteristic|
   |  配对/bond（需要时）           |                            |
   |  writeCharacteristic(凭据)    |                            |
   |----------------------------->|  狗开 SoftAP（SSID/密码即凭据）|
   |                              |                            |
   |  WifiNetworkSpecifier 请求     |                            |
   |---------------------------------------------------------->|  连上狗 AP
   |  onAvailable → bindProcessToNetwork(network)              |
   |                              |                            |
   |  gRPC Channel: dogIp:50051   |                            |
   |----------------------------->|  setMode(REMOTE) / 摇杆流    |
   |  gRPC server stream: RobotState 持续回传                    |
   |<-----------------------------|                            |
```

### 3. 阶段一：BLE 配对与凭据下发（Kotlin）

```kotlin
class DogBleProvisioner(private val context: Context) {
    companion object {
        val SVC_UUID: UUID = UUID.fromString("0000fff0-0000-1000-8000-00805f9b34fb")
        val CH_WRITE: UUID = UUID.fromString("0000fff2-0000-1000-8000-00805f9b34fb")
    }
    private var gatt: BluetoothGatt? = null

    // 权限：API 31+ 需 BLUETOOTH_SCAN / BLUETOOTH_CONNECT 运行时权限；≤30 需 ACCESS_FINE_LOCATION
    fun startScan(onFound: (BluetoothDevice) -> Unit) {
        val scanner = BluetoothAdapter.getDefaultAdapter()?.bluetoothLeScanner ?: return
        val filter = ScanFilter.Builder().setServiceUuid(ParcelUuid(SVC_UUID)).build()
        val settings = ScanSettings.Builder().setScanMode(ScanSettings.SCAN_MODE_LOW_LATENCY).build()
        scanner.startScan(listOf(filter), settings, object : ScanCallback() {
            override fun onScanResult(callbackType: Int, result: ScanResult) {
                scanner.stopScan(this)
                result.device?.let(onFound)
            }
        })
    }

    fun connectAndProvision(device: BluetoothDevice, apSsid: String, apPassword: String) {
        gatt = device.connectGatt(context, false, object : BluetoothGattCallback() {
            override fun onConnectionStateChange(g: BluetoothGatt, status: Int, newState: Int) {
                when (newState) {
                    BluetoothProfile.STATE_CONNECTED -> g.discoverServices()   // 连接成功 → 发现服务
                    BluetoothProfile.STATE_DISCONNECTED -> ProvisionStateMachine.onBleLost()
                }
            }
            override fun onServicesDiscovered(g: BluetoothGatt, status: Int) {
                if (status != BluetoothGatt.GATT_SUCCESS) return
                val ch = g.getService(SVC_UUID)?.getCharacteristic(CH_WRITE) ?: return
                val payload = JSONObject()
                    .put("ssid", apSsid).put("pwd", apPassword)
                    .toString().toByteArray()
                ch.value = payload
                g.writeCharacteristic(ch)     // 凭据经 BLE 下发给狗
            }
            override fun onCharacteristicWrite(g: BluetoothGatt, ch: BluetoothGattCharacteristic, status: Int) {
                if (status == BluetoothGatt.GATT_SUCCESS) ProvisionStateMachine.onProvisioned()
            }
        }, BluetoothDevice.TRANSPORT_LE)   // 显式 LE 传输，避免双模设备歧义
    }
}
```

要点：凭据用 JSON 而非裸字节，便于固件侧扩展字段（如固定 IP、gRPC 端口）；写完后可再 read 一个特征值做校验；配对（bond）按狗的安全要求决定，仅加密链路可不 bond。

### 4. 阶段二：WiFi 连接狗 AP（WifiNetworkSpecifier）

```kotlin
fun connectDogAp(ssid: String, password: String, onReady: () -> Unit, onLost: () -> Unit) {
    val specifier = WifiNetworkSpecifier.Builder()
        .setSsidPattern(PatternMatcher(ssid, PatternMatcher.PATTERN_LITERAL))
        .setWpa2Passphrase(password)
        .build()
    val request = NetworkRequest.Builder()
        .addTransportType(NetworkCapabilities.TRANSPORT_WIFI)
        .removeCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET)   // 关键：狗 AP 无外网
        .setNetworkSpecifier(specifier)
        .build()
    val cm = context.getSystemService(ConnectivityManager::class.java)
    cm.requestNetwork(request, object : ConnectivityManager.NetworkCallback() {
        override fun onAvailable(network: Network) {
            cm.bindProcessToNetwork(network)   // 关键：进程级绑定，gRPC socket 才会走这张网卡
            onReady()
        }
        override fun onLost(network: Network) { onLost() }
    })
}
```

两个关键点：
- **removeCapability(NET_CAPABILITY_INTERNET)**：Android 默认网络优选有外网的网络，不声明"这张网不需要外网"，系统可能不切过去，或连上后立刻回落到移动数据
- **bindProcessToNetwork**：多网络环境下进程默认走 default network；绑定后本进程所有 socket（含 gRPC 的 OkHttp 连接）强制走狗 AP。API 23+ 可用；配网结束/页面销毁时 `bindProcessToNetwork(null)` 解除

API 28 及以下没有 WifiNetworkSpecifier，降级用 `WifiConfiguration` + `WifiManager.addNetwork`/`enableNetwork`（已废弃但兼容老设备），或引导用户手动连。

### 5. 阶段三：gRPC Channel 建立与首次调用

```kotlin
class DogSession {
    @Volatile private var channel: ManagedChannel? = null
    @Volatile private var stub: MagicDogServiceCoroutineStub? = null

    fun onWifiReady(dogIp: String = "192.168.12.1", port: Int = 50051) {
        // 狗 IP 来源：① BLE 凭据里约定固定 IP（MagicDog 专利即 192.168.12.1）
        //          ② NetworkCallback.onLinkPropertiesChanged 读网段路由辅助确认
        channel = DogGrpcFactory.createChannel(dogIp, port).also {
            stub = DogGrpcFactory.coroutineStub(it)
        }
        monitorChannel(it) { state -> ConnectionUi.update(state) }
        scope.launch { probe() }   // 发一次轻量 RPC 把 IDLE channel 唤醒到 READY
    }

    private suspend fun probe() {
        try {
            stub?.withDeadlineAfter(2, TimeUnit.SECONDS)
                ?.subscribeRobotState(StateRequest.newBuilder().setSenderIp(localIp()).build())
                ?.first()   // 只取第一帧，验证链路+唤醒 channel
        } catch (e: StatusException) { /* UNAVAILABLE → 走重连状态机 */ }
    }

    fun shutdown() { channel?.shutdownNow(); channel = null; stub = null }
}
```

### 6. 连接状态机与断线恢复

```text
IDLE ──scan──▶ BLE_SCANNING ──found──▶ BLE_CONNECTING ──connected──▶ BLE_PROVISIONING
                                                                          │ 凭据写入成功
                                                                          ▼
WIFI_LOST ◀──onLost── WIFI_CONNECTING ──onAvailable──▶ GRPC_CONNECTING ──READY──▶ 控制中
   │                                            │                          │
   │                          WIFI_LOST ◀───────┘                          │ gRPC TRANSIENT_FAILURE
   └── 重新 connectDogAp（退避 2/4/8...60s，最多 10 次）                      ▼
                                                              狗可能重启 → 重建 Channel
                                                              （狗重启后 IP 不变则自动重连；
                                                                换 IP 则需重新 BLE 配网）
```

级联处理原则：**BLE 断 → 重连 GATT（BLE 层重连）；WiFi 断 → requestNetwork 重新连 AP（WiFi 层重连）；gRPC TRANSIENT_FAILURE → 框架自动重试，超过 N 次或狗重启 → 重建 Channel**。三层各自退避，避免共用一个定时器互相干扰。

### 7. 安全设计：为什么局域网 plaintext + 应用层 token

(1) 狗 AP 场景没有公网证书体系，给每台狗签证书并让 App 内置 CA 不现实；先用 BLE 配对阶段完成设备身份确认（人在旁边、物理距离即授权）。

(2) gRPC 走 `usePlaintext()`，但在 Metadata 里带应用层 token（配对时狗生成、BLE 通道下发），Intercepctor 统一附加（见 7. 的代码），固件侧校验 token，防止同网段其他 App 乱发控制指令。

(3) 需要更高安全（如家庭 WiFi 方案 B）时再升级 TLS：狗内置自签证书，App 侧 pinned，或 mTLS 双向认证。

### 8. 常见坑清单

| 坑 | 现象 | 根因 | 解法 |
| --- | --- | --- | --- |
| channel 建了但调用卡住 | 首次 RPC 不返回 | Channel 默认 IDLE，不主动建连 | 发探测 RPC 唤醒，或 `channel.getState(true)` 触发连接 |
| WiFi 连了狗 AP 但 gRPC 不通 | socket 走错网卡 | 多网络未绑定进程 | `bindProcessToNetwork(network)` |
| 连上立刻断 | 系统回落默认网 | 未 remove INTERNET capability | requestNetwork 时去掉该 capability |
| 摇杆流越用越卡 | 流未关闭累积 | 每次按下都新建双向流 | 单例 Manager 复用流，松手 cancel |
| 主线程 ANR | 阻塞调用卡死 | BlockingStub 放主线程 | 全部协程/后台线程 |
| 息屏后断连 | Doze 冻结网络 | 无前台服务 | 控制期间开前台 Service + WAKE_LOCK |

## 四、面试宝典（问：/答：）

**问：gRPC 是什么？和 REST 的本质区别？**
答：gRPC 是用 .proto 定义服务契约、用 Protobuf 二进制序列化、跑在 HTTP/2 上的 RPC 框架，客户端生成的是"像本地对象一样的 Stub"。与 REST 的本质区别：REST 是面向资源 + HTTP 动词语义、文本协议、弱契约；gRPC 是面向动作 + 强契约、二进制协议、原生支持四种流式模式。所以微服务内部通信、设备实时控制选 gRPC；对外开放 API、浏览器直连选 REST。

**问：gRPC 为什么选择 HTTP/2？HTTP/1.1 不行吗？**
答：HTTP/1.1 没有多路复用（一个连接同时只能一个在途请求），无法支撑"摇杆流 + 状态流 + 命令"三条逻辑通道共享一条 TCP；也没有服务端推送语义。HTTP/2 的 Stream 帧、头部压缩（HPACK）、优先级正好映射 gRPC 的流式需求，且 TLS/连接管理可以复用成熟生态。

**问：四种 RPC 模式？各自适用场景？**
答：一元 = 命令/查询（setMode）；服务端流 = 状态订阅（电量姿态推送）；客户端流 = 批量上报（日志/轨迹）；双向流 = 实时连续控制（摇杆 100ms 收发）。判断标准：请求是否流、响应是否流，两端各自独立。

**问：Protobuf 相比 JSON 优劣势？**
答：优势：二进制编码体积小 30%~60%、解析快数倍、强类型编译期检查、schema 演进兼容（只增字段+reserved）。劣势：不可读（调试要 protoc --decode）、需要代码生成环节、生态依赖 protoc、浏览器不原生支持（要 gRPC-Web）。机器人控制场景延迟和带宽敏感，优势正好命中。

**问：Protobuf 的 varint 和 tag 编码原理？**
答：每个字段是 tag + value。tag 是 varint：低 3 位是 wire_type（0=varint 1=fixed64 2=长度前缀 5=fixed32），高位是 field_number。varint 每字节 7 bit 数据、最高位 1 表示还有后续字节。所以小数字 1 字节、field_number<16 时 tag 1 字节——高频字段编号要放 1~15。

**问：proto3 字段编号为什么不能复用？reserved 做什么？**
答：字段编号一旦随版本发布就与语义永久绑定。旧版本固件按编号解析，若把废弃编号分给新字段，新旧混跑时会把新字段解析成旧语义，造成静默数据错乱。`reserved 4, 5;` 显式占位，防止后人误用，也让 protoc 在有人用时直接报错。

**问：gRPC 的 Deadline 和超时控制？**
答：Deadline 是调用级截止时间（`withDeadlineAfter` 或 CallOptions），超时抛 DEADLINE_EXCEEDED 并取消底层 call；它比 TCP 超时更可靠，因为传播链路全程有效（client→server 逐跳递减）。设置原则：特技类动作（跳舞有固定时长）deadline 放宽到 3~5s；摇杆流不加 deadline 但靠协程取消控制生命周期。

**问：流式 RPC 如何取消？背压怎么处理？**
答：取消：grpc-kotlin 中协程 cancel 会传播为 ClientCall.cancel()，底层流自动关闭，不需要手动 close。背压：gRPC 默认按 HTTP/2 流控窗口自动限速，业务侧通过 Flow 的背压语义（Buffer/ conflate / sample）控制生产速率——摇杆场景可用 `conflate()` 只保留最新一帧，天然防堆积。

**问：Channel 能否复用？Stub 创建开销？**
答：Channel 是重资源（TCP 连接 + 线程池 + 解析器），全局单例复用；Stub 只是 Channel 的轻量门面（持有 callOptions），创建成本可忽略。MagicDog 项目里一个进程一个 Channel 到 192.168.12.1:50051，模式/步态/特技/摇杆全部复用。

**问：Android 上 gRPC 为什么用 OkHttpChannel 而不是 Netty？**
答：Netty 的 NIO selector 在部分 Android 版本上有兼容性和空转耗电问题，handler 链与 Android 线程模型叠加后难调试；grpc-okhttp 基于 OkHttp，包体小、与 Retrofit/连接池生态一致，是 Android 官方推荐传输。

**问：gRPC keepalive 参数怎么设？和 NAT 超时什么关系？**
答：`keepAliveTime` 决定多久发一次 HTTP/2 PING，`keepAliveTimeout` 是 PING 无响应的判超时，`keepAliveWithoutCalls(true)` 让空闲 channel 也保活。家用路由器 NAT 表项通常 30s~5min 过期，狗 AP 场景还有狗自己的休眠策略；30s PING + 10s 超时能在多数 NAT 环境下维持映射，同时不至于太耗电。注意服务端也要允许 keepalive（grpc-java 服务端默认 5min 才允许一次，太频繁会被 GOAWAY 拒绝）。

**问：gRPC 断线重连怎么做？channel 状态怎么监听？**
答：两层。框架层：gRPC 自己在 TRANSIENT_FAILURE 时自动指数退避重连，业务无感。业务层：用 `channel.notifyWhenStateChanged` 回调环监听 ConnectivityState（IDLE/CONNECTING/READY/TRANSIENT_FAILURE/SHUTDOWN），驱动 UI 横幅；READY 时重置退避计数；狗重启导致 IP 变化时才需要 shutdown 重建 Channel。指数退避公式与 Socket 侧对齐：`delay = 2 * 2^(n-1)`，上限 60s，最多 10 次。

**问：UNAVAILABLE 和 DEADLINE_EXCEEDED 怎么区分处理？**
答：UNAVAILABLE 是链路层问题（狗关机、WiFi 断、端口不通），处理=走重连状态机；DEADLINE_EXCEEDED 是调用层超时（狗忙、网络慢），处理=先查状态再决定是否重发。控制类指令（特技）宁可漏发不可重发，避免狗重复做动作；查询类指令可以安全重试。

**问：Intercepctor 有哪些典型用途？**
答：统一附加 Metadata（token、traceId）、耗时与状态码打点（APM）、失败重试策略（仅对查询类）、mock/测试替身。注意 Interceptor 是 Channel 级包装，全局生效，鉴权类用 `MetadataUtils.newAttachHeadersInterceptor` 最简。

**问：BLE 配对后怎么切换到 gRPC？完整流程？**
答：四步。① BLE 扫描过滤厂商 UUID，connectGatt(TRANSPORT_LE)，discoverServices；② 通过写特征值把 WiFi 凭据（方案 A 是狗自己的 AP SSID/密码，方案 B 是家庭 WiFi）下发给狗；③ 手机用 WifiNetworkSpecifier 连对应 AP/路由器，onAvailable 后 bindProcessToNetwork；④ 用狗的 IP（BLE 约定固定 IP 或 DHCP 网段确认）建 plaintext gRPC Channel，发一次探测 RPC 唤醒连接，之后模式/步态/特技走一元 RPC，摇杆走双向流，状态走服务端流。

**问：为什么用 WifiNetworkSpecifier？和 WifiManager.addNetwork 区别？**
答：WifiNetworkSpecifier 是 API 29+ 的"请求式"连网：不修改系统 WiFi 列表、不需要定位权限、请求期间网络只归本 App 用、用户无感知，特别适合连设备热点；addNetwork 是"配置式"（已废弃路径），会把网络写进系统列表、需要用户手动切换。低于 API 29 只能降级用 WifiConfiguration 或引导手动连。

**问：为什么 removeCapability(NET_CAPABILITY_INTERNET)？**
答：狗的 AP 没有外网。不声明去掉 INTERNET capability，Android 会认为这张网"不满足默认网络条件"，要么不切过去，要么连上后因验证失败立刻回落到移动数据，表现为"WiFi 显示已连但 gRPC 不通"。声明后系统明确这是专用网络，ConnectivityManager 才会把它作为 default network 交给 bindProcessToNetwork。

**问：bindProcessToNetwork 解决什么问题？**
答：多网络并发时（狗 AP + 移动数据同时在线），进程默认走系统 default network，socket 可能走错网卡。bindProcessToNetwork(network) 做进程级绑定，之后所有 socket（含 gRPC 的 OkHttp 连接）强制走狗 AP 这张网。控制结束要 bindProcessToNetwork(null) 释放，否则影响 App 其他联网功能。

**问：狗作为 AP 和 station 两种拓扑下 gRPC 建连差异？**
答：AP 模式（方案 A）：狗是 DHCP server，固定 IP（专利即 192.168.12.1），手机地址由狗分配，建连前必须 bindProcessToNetwork；狗可带出门、无路由器依赖，但手机占网。station 模式（方案 B）：狗和手机都在路由器网段，双方 IP 都可能变（DHCP），要么狗用固定 IP/mDNS 域名，要么 App 缓存 + 探活；手机可同时上外网，适合家庭固定场景。

**问：局域网 plaintext 安全吗？怎么加固？**
答：纯 plaintext 在同网段等于裸奔，任何设备可冒充控制端。加固分层：① 配对即授权——BLE 物理距离 + 配对码作为身份确认；② 应用层 token——配对时狗生成 token 经 BLE 下发，gRPC Interceptor 统一放 Metadata，固件校验；③ 高安全场景升级 mTLS（狗内置证书，App pinned CA）。视频流因带宽大可 plaintext，控制流必须 token。

**问：gRPC 和 MQTT/DDS/WebSocket 在物联网控制场景怎么选型？**
答：需要 broker 解耦、海量设备上报、弱网容忍 → MQTT；需要无 broker 的发布订阅总线、多组件实时共享状态（车载座舱）→ DDS；需要强契约、流式 RPC、请求响应语义 → gRPC；只需要简单双工消息 → WebSocket。MagicDog 的分层就是范例：座舱内组件间用 DDS，车机到狗用 gRPC，狗的状态上报预留 MQTT 上云通道。

**问：grpc-kotlin 的 Flow API 和 Java 的 StreamObserver 怎么映射？**
答：一元：suspend fun ↔ StreamObserver.onNext/onCompleted；服务端流：`Flow<T>` ↔ 迭代 onNext；客户端流：suspend fun 接收 `Flow<T>` ↔ 通过返回的 StreamObserver 写请求；双向流：`Flow<T> in, Flow<R> out` ↔ 双 StreamObserver。协程的取消/异常传播比手写回调链更可靠，Android 侧优先 grpc-kotlin。

**问：gRPC 消息大小限制、性能调优参数？**
答：默认 maxInboundMessageSize 4MB，超大消息（视频帧直传）要么调大要么分片——更推荐视频走 RTMP/RTSP 专用通道，gRPC 只走控制与小状态。调优点：keepAliveTime/Timeout、maxInboundMessageSize、压缩（`withCompression("gzip")` 对文本型消息有效，二进制 Protobuf 收益小）、Channel 的 flow control window。

**问：结合 MagicDog 项目，双协议（Socket+gRPC）架构怎么设计？为什么不是只用 gRPC？**
答：三层：语音 App/PC 通过 Socket TCP + JSON（换行符分帧）把简化命令发给车机 Flutter 中心，车机做三级命令映射后转 gRPC 下发机器狗。只用 gRPC 不行：第三方集成方（语音、PC）用 Socket+JSON 零依赖，nc 都能联调；而车机到狗是强类型高频控制面，需要 Protobuf 契约和流式 RPC。双协议在中间层转换，两侧各用最合适的技术——这正是该专利的核心创新点。

**问：Flutter 车机端 grpc-dart 和 Android grpc-java 有差异吗？**
答：API 语义一致（同 proto 生成），差异在工程侧：Dart 侧 `ClientChannel` + `ChannelOptions(credentials: ChannelCredentials.insecure())`，异常是 `GrpcError`（code/message/details）；Java 侧是 `StatusRuntimeException`。流式在 Dart 是 `Stream`，协程取消即 cancel。两侧共用一份 .proto，接口演进一处修改两端生效。

**问：端侧 AI 场景 gRPC 有什么新演进？**
答：两个方向：① HTTP/2 → HTTP/3（QUIC），gRPC over QUIC 解决弱网下的队头阻塞和连接迁移，适合移动机器人跨 AP 漫游；② gRPC 成为端侧模型服务标准接口（本地 LLM/VLM 推理服务化），Triton/vLLM 都暴露 gRPC 端点，Android 端可通过 localhost channel 复用同一套 Stub 代码调用本地模型——控制流和 AI 推理流可以共用一条 localhost 连接。
