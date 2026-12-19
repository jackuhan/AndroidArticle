原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484046&idx=1&sn=0e478a7907bda501021848e31d006399&chksm=c3d6b7cbf4a13edd219987c55e916d3c52b46d4b9672892abb3fa128422894cc9da02cc624fd

# Android设计模式17-责任链模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-03 08:25

![封面图](Android设计模式17-责任链模式_img_03.jpg)


## 生活故事引入

在公司申请报销时：如果你报销 200 元，组长（Leader）权限足够，直接审批通过；如果报销 2000 元，超出组长权限，组长会将申请递交给部门经理（Manager）；如果报销 20000 元，经理继续向上递交给总监（Director）。

每一个审批人就是一个“节点”，请求沿着这条链条依次传递，直到某个人处理了它或者到达链尾。

这种“把处理请求的对象连成一条链，请求沿着链条传递，直到有对象接手处理”**的设计，就是**责任链模式（Chain of Responsibility Pattern）。

## 一张图秒懂模式

![](Android设计模式17-责任链模式_img_01.png)

| 角色 | 职责 | 报销审批类比 | Android 事件分发类比 |
| --- | --- | --- | --- |
| **Handler（抽象处理者）** | 定义处理请求的接口，持有下一个处理者的引用 | “审批人”这个概念 | `View`    的 `dispatchTouchEvent`    方法 |
| **ConcreteHandler（具体处理者）** | 决定自己处理还是传给下一个 | 组长/经理/总监 | `ViewGroup`    / `View`    / `Activity` |
| **Client（客户端）** | 发起请求，交给链条第一个处理者 | 你（提交报销单） | 系统把触摸事件传给 `DecorView` |

## Android Framework / 实战真实案例

在 Android 开发中，责任链模式有两个经典的绝佳落地场景：

1. **Android 事件分发机制**：触摸事件（`MotionEvent`）从 `Activity` 传递给 `PhoneWindow` ➔ `DecorView` ➔ `ViewGroup` ➔ `View`，层层向下传递（`dispatchTouchEvent`）；处理时从 `View` 向上传递（`onTouchEvent`），哪个控件消费了事件，链条就终止。
2. **OkHttp 拦截器链（Interceptor Chain）**：发起一个 HTTP 请求时，请求会依次穿过重试拦截器 ➔ 桥接拦截器 ➔ 缓存拦截器 ➔ 连接拦截器 ➔ 网络服务拦截器。每个拦截器处理各自职责（加 Header、处理 Cookie、查缓存、记录日志等）并决定是否交给下一个拦截器。

## 源码解析（以 OkHttp 拦截器链为例）

### 1. 传统源码实现方法（未引入责任链模式）

如果不使用责任链模式，发送网络请求时需要在一个类中顺序硬编码所有网络处理逻辑：

```
// 传统硬编码方式：在一个方法里写死所有处理流程
public Response executeRequest(Request request) {
    // 1. 硬编码重试与重定向
    Request retryReq = processRetry(request);
    
    // 2. 硬编码添加 Header 和 Cookie
    Request headerReq = processHeaders(retryReq);
    
    // 3. 硬编码处理缓存
    Response cacheResp = processCache(headerReq);
    if (cacheResp != null) return cacheResp; // 缓存命中返回
    
    // 4. 硬编码连接网络并获取响应
    Response netResp = processNetwork(headerReq);
    return netResp;
}
```

- **痛点分析**：

- **违背开闭原则（OCP）**：如果想要新增或修改某个步骤（如添加日志拦截器、自定义 Token 刷新的 Mock 拦截器），必须修改核心流程代码。
- **无法动态扩展与排序**：步骤顺序被死死固化，外部调用者无法根据业务动态插入自定义的拦截逻辑。

### 2. 设计模式源码实现（OkHttp 拦截器链解耦）

OkHttp 提出了 `Interceptor` 抽象接口和 `RealInterceptorChain` 链条驱动器，将每一个处理步骤抽象为独立的拦截器节点。

#### 步骤 ①：定义拦截器接口 `Interceptor`

```
// okhttp3/Interceptor.java (拦截器抽象接口)
public interface Interceptor {
    // 核心拦截方法
    Response intercept(Chain chain) throws IOException;

    // 链条抽象接口
    interface Chain {
        Request request();
        Response proceed(Request request) throws IOException;
    }
}
```

#### 步骤 ②：链条驱动者 `RealInterceptorChain`（递归驱动）

```
// okhttp3/internal/http/RealInterceptorChain.java (链条实现类)
public final class RealInterceptorChain implements Interceptor.Chain {
    private final List<Interceptor> interceptors; // 存放所有拦截器的集合
    private final int index;                       // 当前拦截器索引
    private final Request request;

    public RealInterceptorChain(List<Interceptor> interceptors, int index, Request request) {
        this.interceptors = interceptors;
        this.index = index;
        this.request = request;
    }

    @Override
    public Response proceed(Request request) throws IOException {
        if (index >= interceptors.size()) throw new AssertionError();

        // 1. 创建下一个链条节点（index + 1）
        RealInterceptorChain next = new RealInterceptorChain(interceptors, index + 1, request);

        // 2. 获取当前索引下的拦截器
        Interceptor interceptor = interceptors.get(index);

        // 3. 触发当前拦截器的 intercept 方法，并将下一个链条 next 传递过去
        Response response = interceptor.intercept(next);

        return response;
    }
}
```

#### 步骤 ③：具体拦截器实现（以 `CacheInterceptor` 为例）

```
// okhttp3/internal/cache/CacheInterceptor.java (具体拦截器节点)
public class CacheInterceptor implements Interceptor {
    @Override
    public Response intercept(Chain chain) throws IOException {
        // 前置处理：拦截请求，检查缓存
        Response cacheCandidate = getCache(chain.request());
        if (cacheCandidate != null) {
            return cacheCandidate; // 节点直接截断链条并返回缓存响应！
        }

        // 递归调用：把请求交给链条中的下一个拦截器处理
        Response networkResponse = chain.proceed(chain.request());

        // 后置处理：获取到下一个节点的响应后，写入缓存
        putCache(networkResponse);

        return networkResponse;
    }
}
```

### 3. 客户端调用方法

客户端在配置 `OkHttpClient` 时，可以自由向责任链中添加自定义拦截器：

#### Kotlin 调用代码：

```
// 1. 自定义日志拦截器（责任链节点）
class LoggingInterceptor : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val request = chain.request()
        println("--> 发送请求: ${request.url}")

        // 交给下一个节点处理
        val response = chain.proceed(request)

        println("<-- 收到响应: ${response.code}")
        return response
    }
}

// 2. 将自定义拦截器加入 OkHttp 责任链
val okHttpClient = OkHttpClient.Builder()
    .addInterceptor(LoggingInterceptor())    // 插入应用拦截器
    .addInterceptor(TokenHeaderInterceptor())// 插入 Token 注入拦截器
    .build()

// 3. 发起请求，自动触发责任链的递归调用
val request = Request.Builder().url("https://api.github.com").build()
val response = okHttpClient.newCall(request).execute()
```

#### Java 调用代码：

```
OkHttpClient client = new OkHttpClient.Builder()
    .addInterceptor(new LoggingInterceptor())
    .build();

Request request = new Request.Builder()
    .url("https://api.github.com")
    .build();

Response response = client.newCall(request).execute();
```

> 通过 `okHttpClient.Builder().addInterceptor(...)` 可以将自定义节点插入到责任链的最头部。拦截器按照添加顺序依次组装。调用 `client.newCall(request).execute()` 时，OkHttp 底层将自定义拦截器与系统内置拦截器（重试重定向、桥接、缓存、连接等）串联为 `RealInterceptorChain` 链条。请求沿着链条逐级传递，直至最深处的网络服务拦截器（`CallServerInterceptor`）完成物理传输，随后 Response 再原路递归回传给各个拦截器处理。

## 调用流程图

![](Android设计模式17-责任链模式_img_02.jpg)

客户端调用与拦截器（如 `LoggingInterceptor` 和 `CacheInterceptor`）的对接，是在调用 `.execute()` 时通过 OkHttp 底层的 `getResponseWithInterceptorChain()` 方法与 `RealInterceptorChain`（链条驱动类）* 穿针引线完成的。四步对接全流程机制：

- **步骤 ①：参数收集（配置阶段）**

调用 `OkHttpClient.Builder().addInterceptor(new LoggingInterceptor())` 时，OkHttp 仅是将自定义拦截器存入内部的 `interceptors` 列表中。

- **步骤 ②：链条缝合（执行 `execute()`）**

当执行 `client.newCall(request).execute()` 时，`RealCall` 底层会调用 `getResponseWithInterceptorChain()`，将所有拦截器按照固定顺序组装进一个全局 List 中：

（1）应用拦截器：开发者添加的自定义拦截器（如 `LoggingInterceptor`、`TokenHeaderInterceptor`）。
（2）`RetryAndFollowUpInterceptor`：重试重定向拦截器。
（3）`BridgeInterceptor`：请求头/响应头补全拦截器。
（4）`CacheInterceptor`：系统缓存拦截器（即前面代码展示的 `CacheInterceptor`）。
（5）`ConnectInterceptor`：网络 Socket 建立连接拦截器。
（6）`CallServerInterceptor`：网络 IO 读写终点拦截器。

- **步骤 ③：正向递进（调用 `chain.proceed()`）**

组装完成后，OkHttp 创建初始 `RealInterceptorChain(index = 0)` 并调用其 `proceed()` 方法：
（1）调用 `index = 0` 的 `LoggingInterceptor.intercept(chain)`
（2）`LoggingInterceptor` 执行前置日志打印后调用 `chain.proceed(request)`，触发 `index + 1` 的下一个节点。
（3）请求沿着链条一路向下传递，到达 `CacheInterceptor`。`CacheInterceptor` 拦截请求并检查缓存；若无缓存，继续调用 `chain.proceed()` 往下传递。

- **步骤 ④：反向回溯（响应原路返回）**

（1）若 `CacheInterceptor` 命中缓存，它会直接 return 缓存响应截断链路，不再触发后面的 `ConnectInterceptor` 和网络请求。
（2）若未命中缓存，请求最终到达 `CallServerInterceptor` 拿到网络响应，`Response` 开始沿原路逆序回传：`CacheInterceptor` 接收到 response 后执行 `putCache()` 保存缓存 ➔ `LoggingInterceptor` 打印响应日志 ➔ 最终作为 `execute()` 的返回值赋值给客户端的 `response` 变量。

## 为什么这样设计

1. **解耦请求发送者与处理者**：发起请求的代码（如 ViewModel/Repository）完全不需要知道请求经历了哪些拦截器，也不需要知道究竟是缓存拦截器还是网络拦截器返回了数据。
2. **极佳的扩展性（符合 OCP 原则）**：开发者可以像搭积木一样，随意通过 `.addInterceptor()` 添加自定义的拦截器（如加密签名、全链路追踪、网络 Mock 等），无需侵入 OkHttp 核心逻辑。
3. **“洋葱圈”递归模型（前置 + 后置拦截）**：每个节点既可以在 `chain.proceed()` 之前对 **Request** 进行加工（前置操作），又可以在 `chain.proceed()` 之后对 **Response** 进行加工（后置操作），完美实现了双向代理与切面编程（AOP）。

## Android 中的更多应用

- **Android Touch 事件分发**：`ViewGroup.dispatchTouchEvent()` 按照 View 树层层分发，若子 View 的 `onTouchEvent()` 返回 `true`，则直接截断（拦截）后续事件。
- **有序广播（Ordered Broadcast）**：系统通过 `sendOrderedBroadcast()` 发送广播，优先级最高的 `BroadcastReceiver` 优先接收，并可以通过 `abortBroadcast()` 截断广播向下一个接收者传递。
- **WorkManager 任务链**：`WorkManager.beginWith(workA).then(workB).enqueue()`，实现多个 WorkRequest 像链条一样按顺序挨个执行。

## 一分钟识别该设计模式

当你阅读源码或设计架构时，满足以下 3 个特征即可判定为**责任链模式**：

1. **节点统一接口**：链条上的各个处理者（Interceptor/Handler）实现同一个接口或抽象类；
2. **持有下一个节点/链条引用**：节点方法参数中持有下一个节点或链条对象的引用（如 `chain` 或 `next`）；
3. **显式控制权下发或截断**：节点有权选择调用 `chain.proceed()` 将请求传递给下一关，或者直接 `return` 截断整条链。

## 一句话总结

**把处理流程连成接力链条，请求沿链分发，谁能处理谁接手——责任链模式是实现高扩展管道（Pipeline）与事件分发的绝佳利器。**
