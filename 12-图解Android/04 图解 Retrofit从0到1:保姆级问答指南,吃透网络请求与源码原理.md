# Retrofit从0到1：保姆级问答指南，吃透网络请求与源码原理

> 原文链接：https://mp.weixin.qq.com/s/71MZy7panJUYOTrGGzM1CA
> 公众号：图解Android开发
> 发布时间：2025-10-20

---

在Android和Java开发中，网络请求是核心模块之一，而Retrofit凭借“类型安全”的特性和对OkHttp的优雅封装，成为了主流选择。但多数开发者在使用Retrofit时，常会陷入“会用但不懂原理”“遇到问题不知如何排查”的困境——比如不清楚它与OkHttp的关系、不会配置Converter适配JSON解析、看不懂动态代理的底层逻辑，或是在协程适配、文件上传等场景中踩坑。

为了帮大家系统攻克Retrofit，本文以“问答”为核心形式，按“基础认知→环境配置→核心组件→使用流程→进阶特性→源码原理→实战排查”8大类别，从0到1拆解关键问题。每个问题都紧扣实际开发需求，既解答“是什么”“怎么做”，也剖析“为什么”，让你不仅能快速上手Retrofit，更能理解其底层逻辑，轻松应对复杂场景与突发问题。

项目地址：https://github.com/square/retrofit

**Retrofit概览图：**

![图片](assets/04-retrofit-cong-0-dao-1-baomujiwendazhinan-chito/01-100000541.jpeg)

## 知识点汇总：

![图片](assets/04-retrofit-cong-0-dao-1-baomujiwendazhinan-chito/02-100000544.png)

## 一、基础认知类（了解Retrofit核心定位与价值）

### 1.1、Retrofit中“type-safe（类型安全）”的含义及优势

“类型安全（type-safe）”在Retrofit中是指：通过编译时的类型检查，确保HTTP请求的参数、URL路径、响应数据等与开发者定义的类型严格匹配，避免运行时因类型不匹配导致的错误。

具体来说，Retrofit要求开发者通过接口（如UserService）定义HTTP请求，接口方法的参数、返回值需明确指定类型（如@Path("id") Long userId、Call<User>），且参数需通过注解（@Query、@Field等）与HTTP请求的参数类型绑定，编译器会在编译阶段校验这些类型是否匹配（如参数类型是否与注解要求一致、返回值类型是否可被Converter解析），若不匹配则直接报错。

相比非类型安全的网络请求方式（如直接用OkHttp拼接参数），其优势在于：

提前暴露错误：非类型安全方式中，参数常以字符串拼接（如"id=" + userId），若userId是Long类型但拼接时因疏忽转为字符串出错（或服务器预期int但传入String），编译时无法发现，只能在运行时触发接口错误，而Retrofit的类型检查能在编译阶段拦截此类问题。

减少模板代码：非类型安全方式需手动处理参数拼接、响应体解析（如手动用Gson解析ResponseBody为User对象），易出错，Retrofit通过注解和Converter自动完成类型转换，开发者只需关注业务逻辑。

代码可读性与可维护性：接口定义中明确标注了请求类型（@GET/@POST\`）、参数含义（@Path("id")）、返回数据类型（User），相比零散的字符串拼接代码，更易理解和修改。

### 1.2、Retrofit是否为独立网络库？与OkHttp的关系

Retrofit不是独立的网络请求库，它本身不处理底层网络通信（如TCP连接、HTTP协议解析等），而是基于OkHttp的封装层，专注于“将HTTP API转换为Java/Kotlin接口”的逻辑。

二者的核心关系是：

Retrofit负责“定义与转换”：开发者通过接口+注解定义HTTP请求（如@GET("/user/{id}") Call<User> getUser(@Path("id") Long id)），Retrofit通过动态代理将接口方法转换为OkHttp可执行的okhttp3.Call对象（包含URL、参数、请求头等信息）。

OkHttp负责“实际执行”：Retrofit生成的okhttp3.Call对象最终由OkHttp发起网络请求、处理连接池、超时控制、缓存等底层逻辑，并将响应结果返回给Retrofit。

从源码角度看，Retrofit的Retrofit类在创建时需依赖okhttp3.Call.Factory（默认是OkHttpClient），所有请求的执行最终都会委托给OkHttpClient的newCall(Request)方法，因此，Retrofit本质是OkHttp的“上层抽象”，简化了HTTP请求的定义与调用流程。

### 1.3、Kotlin开发中Retrofit的适配与协程支持

Retrofit在Kotlin开发中无需额外适配，可直接使用（Kotlin与Java完全兼容，Retrofit的接口定义、注解等在Kotlin中可无缝调用）。

对于Kotlin特性（如协程），Retrofit提供原生支持：自Retrofit 2.6.0版本起，官方新增对Kotlin协程suspend函数的支持，接口方法可直接定义为挂起函数，无需额外依赖CoroutineCallAdapterFactory，例如：

```kotlin
  interface UserService {
      @GET("/user/{id}")
      suspend fun getUser(@Path("id") id: Long): User
  }
```

原理上，Retrofit会为suspend方法生成特殊的代理逻辑，自动将请求转换为协程的挂起操作（内部仍通过OkHttp执行，并在请求完成后恢复协程），避免了传统Call.enqueue()的回调嵌套，更符合Kotlin的简洁风格。

### 1.4、其他网络库与Retrofit的核心竞争力

Android开发中常见的网络请求库包括：

Volley：Google官方推出的轻量级库，适合简单请求（如JSON、图片），但对大文件上传/下载支持较弱，扩展性有限。

OkHttp直接使用：需手动构建Request、处理Response、解析响应体，模板代码多，类型不安全。

RxJava+OkHttp：通过RxJava的响应式编程处理请求，但需学习RxJava的操作符和线程调度，复杂度较高。

Retrofit的核心竞争力在于：

声明式API设计：通过接口+注解定义请求（如@GET、@Path），代码直观，无需手动拼接URL和参数。

类型安全与自动转换：编译时校验参数和返回值类型，结合Converter（如GsonConverter）自动完成JSON与实体类的转换，减少手动解析错误。

灵活的扩展性：通过Converter.Factory支持多种数据格式（JSON、XML等），通过CallAdapter.Factory适配协程、RxJava、LiveData等，满足不同编程范式需求。

低学习成本：相比RxJava+OkHttp，Retrofit的接口定义和调用流程更简单，开发者只需关注业务逻辑而非网络细节。

## 二、环境配置类（搭建Retrofit开发环境）

### 2.1、Android Studio中通过Gradle集成Retrofit 3.0.0版本

Retrofit 3.0.0的集成需通过Maven Central仓库（JCenter已废弃），以下是Kotlin DSL的配置方式。

Kotlin DSL（app/build.gradle.kts）

```javascript
// 1. 项目级build.gradle.kts
allprojects {
    repositories {
        mavenCentral()
    }
}
// 2. 模块级build.gradle.kts
dependencies {
    // 核心依赖
    implementation("com.squareup.retrofit3:retrofit:3.0.0")
    // 可选：Gson解析器
    implementation("com.squareup.retrofit3:converter-gson:3.0.0")
}
```

说明：Retrofit 3.0.0的groupId为com.squareup.retrofit3（区别于2.x版本的com.squareup.retrofit2），需注意版本号和坐标的对应关系。

### 2.2、R8/ProGuard混淆配置

Retrofit依赖动态代理和注解反射，混淆会破坏接口定义和注解信息，导致运行时错误，因此必须添加额外混淆规则。

一：混淆规则配置

Retrofit官方在仓库中提供了默认混淆规则（\[retrofit/proguard-rules.pro\](https://github.com/square/retrofit/blob/master/retrofit/proguard-rules.pro)），需将以下内容添加到项目的proguard-rules.pro中：

```kotlin
# 保留Retrofit注解（@GET、@POST等）
-keepattributes RuntimeVisibleAnnotations,RuntimeVisibleParameterAnnotations
-keep class retrofit3.http.** { *; }
# 保留开发者定义的API接口（替换为你的接口包名，或保留所有接口）
-keep interface com.yourpackage.api.** { *; }
# 保留动态代理生成的类（避免被混淆删除）
-keep class * extends retrofit3.ProxyCallback
-keep class * implements retrofit3.CallAdapter
-keep class * implements retrofit3.Converter
# 保留OkHttp相关类（Retrofit依赖OkHttp）
-keep class okhttp3.** { *; }
-keep interface okhttp3.** { *; }
-dontwarn okhttp3.**
```

说明：需将com.yourpackage.api.替换为项目中定义Retrofit接口的实际包名，确保接口不被混淆。

二：R8与ProGuard的区别

R8是Android Gradle插件3.4.0+默认的代码压缩工具，是ProGuard的替代者，二者的混淆规则完全兼容，无需额外修改。

ProGuard：老牌混淆工具，包含代码压缩、优化、混淆功能。

R8：谷歌开发，在ProGuard基础上优化了速度和压缩率，规则语法与ProGuard一致。

因此，上述混淆规则对R8和ProGuard均适用。

### 2.3、OkHttp版本依赖与冲突解决

Retrofit本身不处理网络请求，完全依赖OkHttp（通过okhttp3.Call.Factory），因此需关注OkHttp版本的兼容性。

一：是否需要手动指定OkHttp版本

Retrofit通过传递依赖自动引入OkHttp（例如Retrofit 3.0.0默认依赖OkHttp 4.11.0+），但建议手动指定OkHttp版本，避免因Retrofit升级导致OkHttp版本意外变更。

示例（Gradle）：

```javascript
dependencies {
    implementation 'com.squareup.retrofit3:retrofit:3.0.0'
    // 手动指定OkHttp版本（需与Retrofit兼容，参考官方文档）
    implementation 'com.squareup.okhttp3:okhttp:4.12.0'
}
```

二：解决OkHttp版本冲突

若项目中已有其他库依赖不同版本的OkHttp（如okhttp:4.9.0），会导致版本冲突，可通过以下方式强制统一版本。

Gradle Kotlin DSL：

```python
  configurations.all {
      resolutionStrategy.force("com.squareup.okhttp3:okhttp:4.12.0")
  }
```

原理：通过resolutionStrategy.force强制所有依赖使用指定版本，覆盖传递依赖的版本。

注意：需确保指定的OkHttp版本与Retrofit兼容（Retrofit 3.x通常兼容OkHttp 4.10.0+，具体参考官方RELEASE说明）。

## 三、核心组件类（理解Retrofit关键组成部分）

### 3.1、Retrofit中“HTTP接口定义”的作用及语法规则

作用：Retrofit中的“HTTP接口定义”（如包含@GET、@POST等注解的接口）是开发者与Retrofit之间的“契约”，其核心作用是：通过注解直观描述HTTP请求的细节（如请求方法、URL路径、参数类型、响应数据类型等），让Retrofit能通过动态代理机制将接口方法转换为实际可执行的网络请求。

简单说，接口定义是“请求模板”，开发者无需手动拼接URL、设置请求头或处理参数格式，只需通过注解声明，Retrofit会自动解析注解并生成对应的okhttp3.Request对象。

基本语法规则：定义接口时需遵循以下规则（结合源码中Retrofit.create()的校验逻辑）。

**方法返回值：**

1、必须是Retrofit支持的类型，默认支持Call<T>（T为响应数据类型，如Call<User>），若添加了CallAdapter（如RxJava、协程），可返回Observable<T>、suspend fun T等类型。

2、源码中Retrofit通过callAdapterFactories校验返回值是否可适配，若不支持则抛IllegalArgumentException。

**参数必须用注解标记：**

1、方法参数必须通过Retrofit的参数注解（@Path、@Query、@Field、@Body等）声明其在HTTP请求中的角色（如路径参数、查询参数、请求体等），不允许存在未注解的参数。

2、例如：@GET("/user/{id}") Call<User> getUser(@Path("id") Long id)（id通过@Path绑定到URL路径）。

**接口方法不能有默认实现：**

接口应为纯抽象方法（Java）或无默认实现的方法（Kotlin），因为Retrofit需要通过动态代理生成实现类，默认实现会导致代理逻辑冲突。

**注解与HTTP语义匹配：**

方法级注解（@GET/@POST等）需与参数注解匹配，例如@FormUrlEncoded（表单提交）需配合@Field使用，@Multipart（文件上传）需配合@Part使用，否则会抛IllegalStateException。

**常用注释概览图：**

![图片](assets/04-retrofit-cong-0-dao-1-baomujiwendazhinan-chito/03-100000540.jpeg)

### 3.2、Retrofit实例的创建与Builder配置参数

Retrofit实例是发起请求的“入口”，通过Builder模式创建（源码中Retrofit类包含Builder内部类），其核心是配置请求执行的基础参数。

**创建方式：**通过Retrofit.Builder链式调用配置参数，最终调用build()生成实例：

```java
Retrofit retrofit = new Retrofit.Builder()
    .baseUrl("https://api.example.com/") // 基础URL
    .addConverterFactory(GsonConverterFactory.create()) // 数据转换工厂
    .client(new OkHttpClient()) // 自定义OkHttpClient
    .build();
```

核心配置参数（对应源码Builder类的字段）

**baseUrl(String)：**必选参数，指定所有请求的基础URL（如https://api.example.com/），源码中会通过HttpUrl.parse()校验URL格式（必须包含协议、主机名，可包含端口），格式错误会抛IllegalArgumentException，注意：基础URL需以/结尾，接口注解的路径（如@GET("user")）无需以/开头，Retrofit会自动拼接。

**client(OkHttpClient)：**指定底层网络请求的OkHttpClient实例（默认会创建一个默认的OkHttpClient），通过该参数可配置超时时间、拦截器、缓存等（如new OkHttpClient.Builder().connectTimeout(10, TimeUnit.SECONDS).build()）。

**addConverterFactory(Converter.Factory)：**添加数据转换工厂，用于将HTTP响应体（ResponseBody）转换为Java/Kotlin对象（反序列化），或把请求体对象转换为RequestBody（序列化），常见实现有GsonConverterFactory、JacksonConverterFactory等。

**addCallAdapterFactory(CallAdapter.Factory)：**添加调用适配器工厂，用于将Retrofit的Call<T>对象转换为其他类型（如RxJava的Observable<T>、协程的Deferred<T>），适配不同的异步处理框架。

**callbackExecutor(Executor)：**指定异步请求回调的执行线程（如Android中需指定主线程Executor，默认通过Platform.get().defaultCallbackExecutor()获取，即主线程Handler），确保回调在UI线程执行，避免Android中“非主线程更新UI”错误。

### 3.3、Converter组件的作用及无Converter的情况

**作用：**Converter是Retrofit的“数据转换器”，核心作用是：在HTTP请求/响应与Java/Kotlin对象之间进行双向转换，解决“网络传输的字节流”与“业务层的对象”之间的格式映射问题。

**请求阶段：**将业务层的请求体对象（如User）转换为okhttp3.RequestBody（如JSON字符串），以便通过网络发送。

**响应阶段：**将服务器返回的okhttp3.ResponseBody（如JSON字符串）转换为业务层的对象（如User），方便直接使用。

**常见ConverterFactory功能：**

GsonConverterFactory：基于Google的Gson库，支持JSON与对象的转换（通过Gson.fromJson()\`和\`Gson.toJson()），需依赖com.squareup.retrofit3:converter-gson:3.0.0。

JacksonConverterFactory：基于Jackson库，功能与Gson类似，但支持更复杂的JSON解析场景（如多态类型），需依赖com.squareup.retrofit3:converter-jackson:3.0.0。

其他：MoshiConverterFactory（基于Moshi）、ProtobufConverterFactory（基于Protocol Buffers）等，按需选择。

**没有Converter的情况：**Retrofit默认不内置任何Converter（除了处理ResponseBody本身的默认转换器），若未添加任何Converter：接口方法的返回值只能是Call<ResponseBody>（直接获取原始响应体字节流），无法直接返回自定义对象（如Call<User>），否则会抛IllegalArgumentException（提示“没有找到合适的Converter”），此时需手动解析ResponseBody（如用Gson手动调用fromJson(response.body().string(), User.class)），失去Retrofit“自动转换”的优势。

### 3.4、Call对象的角色及execute()/enqueue()的区别

**角色与关系：**Call是Retrofit中表示“一个可执行的HTTP请求”的载体，封装了请求的所有信息（URL、方法、参数、请求头等），并提供了执行请求的入口，其与HTTP请求的关系是：Call对象对应一个具体的HTTP请求，通过execute()或enqueue()方法触发实际的网络通信（底层由OkHttp的okhttp3.Call执行），从源码看，Retrofit的Call接口继承自okhttp3.Call的部分能力，其默认实现OkHttpCall内部持有okhttp3.Call实例，实际请求逻辑委托给OkHttp执行。

**execute()与enqueue()的区别：**

![图片](assets/04-retrofit-cong-0-dao-1-baomujiwendazhinan-chito/04-100000542.png)

**代码示例：**

```typescript
// 同步请求（需在子线程）
new Thread(() -> {
    try {
        Response<User> response = userService.getUser(1L).execute();
        if (response.isSuccessful()) {
            User user = response.body();
        }
    } catch (IOException e) {
        e.printStackTrace();
    }
}).start();
// 异步请求（自动在主线程回调）
userService.getUser(1L).enqueue(new Callback<User>() {
    @Override
    public void onResponse(Call<User> call, Response<User> response) {
        if (response.isSuccessful()) {
            User user = response.body();
        }
    }
    @Override
    public void onFailure(Call<User> call, Throwable t) {
        t.printStackTrace();
    }
});
```

### 3.5、Adapter组件的作用及无Adapter的影响

**作用：**Adapter（调用适配器）是Retrofit的“返回值转换器”，核心作用是：将Retrofit原生的Call<T>对象转换为其他类型，以适配不同的异步编程模型（如RxJava、Kotlin协程、LiveData等），扩展Retrofit的使用场景。

**例如：**RxJava3CallAdapterFactory将Call<T>转换为RxJava的Observable<T>，支持通过map()、flatMap()等操作符处理响应，CoroutineCallAdapterFactory（Retrofit 2.6.0+内置对协程的支持）将Call<T>转换为Deferred<T>或直接支持suspend fun，简化协程中的异步调用。

**为什么需要Adapter：**Retrofit原生仅支持Call<T>类型的返回值，而实际开发中，不同项目可能采用不同的异步处理方式（如早期用RxJava，现在用协程），Adapter通过“转换返回值类型”的方式，让Retrofit能无缝集成这些框架，避免开发者手动在Call与其他类型之间转换，减少模板代码。

**没有Adapter的影响：**若不添加任何自定义Adapter，Retrofit仍可正常使用，但接口方法的返回值只能是Call<T>类型（依赖Retrofit默认的CallAdapter）。

**例如：**

```kotlin
// 无自定义Adapter时，只能返回Call<T>
interface UserService {
    @GET("/user/{id}")
    Call<User> getUser(@Path("id") Long id);
}
```

但如果需要返回其他类型（如Observable<User>、suspend fun User），则必须添加对应的Adapter，否则会抛IllegalArgumentException（提示“没有找到支持该返回类型的CallAdapter”），综上，Adapter是Retrofit扩展性的核心体现，虽非基础使用的必需品，但能极大提升在不同编程模型下的开发效率。

## 四、基础使用流程类（掌握Retrofit常规请求步骤）

### 4.1、使用Retrofit发起完整GET请求的步骤（以“/user/{id}”为例）

发起GET请求需遵循“定义接口→创建Retrofit实例→发起请求→处理响应”的流程，具体如下：

**步骤一：**定义HTTP接口（核心是通过注解描述请求）

创建一个接口（如UserService），用@GET注解声明请求方法，{id}为路径占位符，通过@Path注解绑定参数：

```kotlin
import retrofit3.Call;
import retrofit3.http.GET;
import retrofit3.http.Path;
public interface UserService {
    // 注解@GET指定请求方法为GET，路径为"/user/{id}"
    // @Path("id")将参数id绑定到URL中的{id}占位符
    @GET("/user/{id}")
    Call<User> getUserById(@Path("id") Long userId);
}
```

说明：User是自定义实体类（需与服务器返回的JSON结构匹配），Call<User>表示请求的响应数据类型为User。

步骤二：创建Retrofit实例（配置基础参数）

通过Retrofit.Builder配置baseUrl（服务器基础地址）、Converter（数据解析器，如Gson）等核心参数：

```java
import retrofit3.Retrofit;
import retrofit3.converter.gson.GsonConverterFactory;
// 创建Retrofit实例
Retrofit retrofit = new Retrofit.Builder()
    .baseUrl("https://api.example.com/") // 基础URL（需以/结尾）
    .addConverterFactory(GsonConverterFactory.create()) // 添加Gson解析器（自动将JSON转为User）
    .build();
```

源码关联：baseUrl会被HttpUrl.parse()校验格式（必须包含协议、主机名），addConverterFactory会将Gson工厂加入converterFactories列表，用于后续响应解析。

步骤三：创建接口实例并发起请求

通过retrofit.create(Class)（动态代理）生成UserService的实现类，调用接口方法获取Call对象，再通过enqueue()（异步）或execute()（同步）发起请求：

```typescript
// 生成接口实现类
UserService userService = retrofit.create(UserService.class);
// 获取Call对象（封装了GET请求的所有信息）
Call<User> call = userService.getUserById(123L); // 请求路径为https://api.example.com/user/123
// 发起异步请求（推荐，避免阻塞主线程）
call.enqueue(new Callback<User>() {
    @Override
    public void onResponse(Call<User> call, Response<User> response) {
        // 响应处理（见步骤4）
    }
    @Override
    public void onFailure(Call<User> call, Throwable t) {
        // 网络错误（如无网络、超时）处理
        t.printStackTrace();
    }
});
```

**步骤四：**处理响应结果

在onResponse中通过Response对象获取响应状态和数据：

```java
@Override
public void onResponse(Call<User> call, Response<User> response) {
    if (response.isSuccessful()) { // 响应码200-299（成功）
        User user = response.body(); // 获取解析后的User对象（由GsonConverter处理）
        if (user != null) {
            // 处理用户数据（如更新UI）
        }
    } else { // 响应码4xx/5xx（客户端/服务器错误）
        int code = response.code(); // 如404（资源不存在）、500（服务器错误）
        String errorBody = null;
        try {
            errorBody = response.errorBody().string(); // 获取错误响应体（如错误信息JSON）
        } catch (IOException e) {
            e.printStackTrace();
        }
        // 处理错误（如提示“用户不存在”）
    }
}
```

### 4.2、POST请求传递表单参数（Form Data）的实现

表单参数（application/x-www-form-urlencoded类型）需通过@FormUrlEncoded和@Field注解配合使用，具体如下：

**核心注解说明：**

@FormUrlEncoded：方法级注解，声明该POST请求的参数为表单格式（自动设置Content-Type: application/x-www-form-urlencoded）。

@Field：参数级注解，绑定表单中的键值对（如@Field("username") String name表示表单参数username=name）。

**代码结构示例：**

```typescript
import retrofit3.Call;
import retrofit3.http.Field;
import retrofit3.http.FormUrlEncoded;
import retrofit3.http.POST;
// 1. 定义接口（包含表单参数的POST请求）
public interface LoginService {
    // @POST指定请求路径，@FormUrlEncoded声明表单格式
    @FormUrlEncoded
    @POST("/login")
    Call<LoginResponse> login(
        @Field("username") String username, // 表单参数：username=xxx
        @Field("password") String password  // 表单参数：password=xxx
    );
}
// 2. 创建Retrofit实例（同GET请求，需配置baseUrl和Converter）
Retrofit retrofit = new Retrofit.Builder()
    .baseUrl("https://api.example.com/")
    .addConverterFactory(GsonConverterFactory.create())
    .build();
// 3. 发起请求
LoginService loginService = retrofit.create(LoginService.class);
Call<LoginResponse> call = loginService.login("admin", "123456");
call.enqueue(new Callback<LoginResponse>() {
    @Override
    public void onResponse(Call<LoginResponse> call, Response<LoginResponse> response) {
        // 处理登录结果（如token）
    }
    @Override
    public void onFailure(Call<LoginResponse> call, Throwable t) {
        // 处理网络错误
    }
});
```

### 4.3、URL路径参数的处理（@Path注解的使用）

URL路径参数（如/user/{userId}中的userId）通过@Path注解绑定，核心是“占位符与参数名的匹配”。

**实现方式：**在接口方法的@GET/@POST注解中用{占位符}声明路径参数，再通过@Path("占位符")绑定方法参数：

```kotlin
@GET("/user/{userId}/posts/{postId}") // 包含两个路径参数：userId和postId
Call<Post> getPost(
    @Path("userId") Long userId,    // 绑定{userId}占位符
    @Path("postId") Long postId     // 绑定{postId}占位符
);
```

**注意事项：**

**占位符与参数名必须一致：**@Path的参数（如"userId"）必须与URL中的占位符{userId}完全匹配（大小写敏感），否则会抛IllegalArgumentException（源码中ParameterHandler.Path会校验此匹配关系）。

**参数类型需支持自动转换：**路径参数的类型（如Long、String）需能被Retrofit自动转换为字符串（通过toString()），复杂类型需自定义转换（可配合@Path的value和encoded参数）。

**避免手动编码：**默认情况下，Retrofit会对路径参数进行URL编码（如空格转为%20），若参数已手动编码，可设置@Path(encoded = true)关闭自动编码：

```sql
   @GET("/search/{query}")
   Call<Result> search(@Path(value = "query", encoded = true) String query);
   // 若query为"a b"，encoded=true时路径为/search/a b（不编码），默认则为/search/a%20b
```

### 4.4、Retrofit处理HTTP响应结果的方式

Retrofit通过Response<T>对象封装HTTP响应的所有信息（状态码、响应体、 headers等），处理逻辑需区分“成功响应”和“失败响应”。

**成功响应（响应码200-299）：**

通过response.isSuccessful()判断（源码中isSuccessful() = code >= 200 && code < 300），用response.body()获取解析后的业务数据（由Converter转换，如User、LoginResponse），代码示例：

```java
  if (response.isSuccessful()) {
      User user = response.body();
      if (user != null) {
          // 处理user数据
      } else {
          // 响应体为空（可能服务器返回空JSON）
      }
  }
```

**失败响应（响应码4xx/5xx）：**

4xx（客户端错误）：如400（参数错误）、401（未授权）、404（资源不存在）。

5xx（服务器错误）：如500（服务器内部错误）、503（服务不可用）。

**处理方式：**用response.code()获取具体状态码，用response.errorBody()获取错误响应体（需转为字符串解析，如错误信息），代码示例：

```cs
    else {
        int code = response.code();
        String errorMsg = "请求失败";
        try {
            // 错误响应体可能是JSON（如{"msg":"用户名不存在"}）
            errorMsg = response.errorBody().string();
        } catch (IOException e) {
            e.printStackTrace();
        }
        // 根据code处理（如401跳转登录页）
    }
```

**网络异常（无响应）：**因网络中断、超时等导致请求未到达服务器，会触发Callback.onFailure(Call<T>, Throwable)，Throwable可能是IOException（网络错误）、TimeoutException（超时）等，需针对性处理：

```typescript
  @Override
  public void onFailure(Call<User> call, Throwable t) {
      if (t instanceof IOException) {
          // 网络不可用（如无网）
      } else if (t instanceof TimeoutException) {
          // 请求超时
      }
  }
```

### 4.5、主线程中调用execute()的问题及正确做法

**能否在主线程直接调用execute()：**不能，原因：execute()是同步请求，会阻塞当前线程直到请求完成，而Android主线程（UI线程）禁止执行耗时操作（网络请求属于耗时操作），否则会触发android.os.NetworkOnMainThreadException（源码中Android的StrictMode会检测主线程网络操作并抛此异常）。

**正确做法：**在子线程中执行同步请求，需将execute()放在子线程（如Thread、AsyncTask、Kotlin协程的Dispatchers.IO）中执行，避免阻塞主线程。

**示例一：**使用Thread

```javascript
new Thread(() -> {
    try {
        // 在子线程中调用execute()
        Response<User> response = userService.getUserById(123L).execute();
        // 处理响应（若需更新UI，需切换到主线程）
        runOnUiThread(() -> {
            if (response.isSuccessful()) {
                // 更新UI
            }
        });
    } catch (IOException e) {
        e.printStackTrace();
    }
}).start();
```

**示例二：**使用Kotlin协程（推荐）

```javascript
// 在ViewModel或Repository中
viewModelScope.launch(Dispatchers.IO) { // 切换到IO线程
    try {
        val response = userService.getUserById(123L).execute()
        if (response.isSuccessful) {
            val user = response.body()
            // 切换到主线程更新UI
            withContext(Dispatchers.Main) {
                // 更新UI
            }
        }
    } catch (e: IOException) {
        e.printStackTrace()
    }
}
```

**总结：**同步请求必须在子线程执行，异步请求（enqueue()）的回调默认在主线程（由callbackExecutor配置），可直接更新UI。

## 五、进阶特性类（深入Retrofit功能扩展）

### 5.1、Retrofit中动态修改请求头（Header）的实现方式

请求头（Header）的动态修改需根据“修改范围”（单个请求/批量请求）选择不同方案，核心方式包括**注解式**和**拦截器式**，底层均通过Retrofit的RequestBuilder类收集Header并构建okhttp3.Request。

**方式一：**@Header注解（单个请求动态Header）

适用于“某一个请求需要动态添加Header”的场景（如部分接口需携带临时Token），通过@Header注解绑定参数，参数值可动态传入。

**代码示例：**

```kotlin
  interface UserService {
      // @Header("Authorization") 动态绑定Authorization头，参数token为动态值
      @GET("/user/info")
      suspend fun getUserInfo(@Header("Authorization") token: String): User
  }
  // 调用时传入动态Token（如从本地SP获取）
  val token = "Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
  val user = userService.getUserInfo(token)
```

**源码关联：**Retrofit的ParameterHandler.Header类会将参数值作为Header值，在构建请求时添加到RequestBuilder中，若参数为null则忽略该Header。

**方式二：**@Headers注解（单个请求固定Header）

适用于“某一个请求需要固定Header”的场景（如指定接口的Content-Type），通过@Headers注解直接声明键值对，值不可动态修改。

**代码示例：**

```kotlin
  interface FileService {
      // 固定添加两个Header：Accept和Content-Type
      @Headers(
          "Accept: application/json",
          "Content-Type: application/octet-stream"
      )
      @POST("/file/upload")
      suspend fun uploadFile(@Body file: RequestBody): UploadResponse
  }
```

**方式三：**OkHttp Interceptor（全局/批量Header）

适用于“所有请求或某类请求需统一添加Header”的场景（如全局Token、App版本号），通过OkHttp的Interceptor拦截请求并批量添加Header，Retrofit需关联自定义OkHttpClient。

**代码示例：**

```kotlin
  // 1. 自定义OkHttp拦截器，添加全局Header
  class GlobalHeaderInterceptor : Interceptor {
      override fun intercept(chain: Interceptor.Chain): Response {
          val originalRequest = chain.request()
          // 构建新请求，添加全局Header
          val newRequest = originalRequest.newBuilder()
              .addHeader("App-Version", "1.0.0") // 固定版本号
              .addHeader("Authorization", "Bearer ${getLocalToken()}") // 动态Token（从本地获取）
              .build()
          return chain.proceed(newRequest)
      }
      private fun getLocalToken(): String {
          // 从SP/MMKV中获取Token
          return SPUtils.getString("token", "")
      }
  }
  // 2. 配置OkHttpClient并关联Retrofit
  val okHttpClient = OkHttpClient.Builder()
      .addInterceptor(GlobalHeaderInterceptor()) // 添加全局拦截器
      .build()
  val retrofit = Retrofit.Builder()
      .baseUrl("https://api.example.com/")
      .client(okHttpClient) // 关联自定义OkHttpClient
      .addConverterFactory(GsonConverterFactory.create())
      .build()
```

### 5.1、Retrofit动态URL的实现（突破baseUrl限制）

Retrofit支持动态URL，可通过注解直接传URL、修改baseUrl或拦截器改URL三种方式实现，满足“单个请求使用不同域名”的场景。

**核心原理：**Retrofit构建请求URL时，优先级为：@Url注解的完整URL > 动态修改的baseUrl + 接口路径 > 默认baseUrl + 接口路径（源码见Retrofit的RequestBuilder类，会先判断是否存在@Url参数，再拼接baseUrl和路径）。

**方式一：**@Url注解（直接传完整URL）

最直接的方式，接口方法参数通过\`@Url\`注解传入完整URL，忽略默认baseUrl，代码示例：

```kotlin
  interface SpecialService {
      // @Url 直接接收完整URL，无需依赖默认baseUrl
      @GET
      suspend fun getSpecialData(@Url url: String): SpecialResponse
  }
  // 调用时传入动态URL（如测试环境域名）
  val specialUrl = "https://test.example.com/special"
  val data = specialService.getSpecialData(specialUrl)
```

方式二：动态修改baseUrl（批量切换域名）

适用于“某类请求切换域名”（如正式/测试环境切换），通过自定义BaseUrl或OkHttpClient的Interceptor修改baseUrl，代码示例（自定义BaseUrl）：

```kotlin
  // 1. 定义动态BaseUrl接口
  interface DynamicBaseUrl {
      fun getBaseUrl(): String
  }
  // 2. 实现接口（如根据环境切换）
  class EnvBaseUrl : DynamicBaseUrl {
      override fun getBaseUrl(): String {
          return if (BuildConfig.DEBUG) {
              "https://test.example.com/" // 测试环境
          } else {
              "https://api.example.com/"  // 正式环境
          }
      }
  }
  // 3. 创建Retrofit时使用动态baseUrl
  val dynamicBaseUrl = EnvBaseUrl()
  val retrofit = Retrofit.Builder()
      .baseUrl(dynamicBaseUrl.getBaseUrl())
      .addConverterFactory(GsonConverterFactory.create())
      .build()
```

### 5.3、实体类传递多参数（避免逐个注解声明）

当请求参数超过10个时，可通过**Map封装**或**实体类+注解**传递参数，减少@Query/@Field的重复声明，核心依赖Retrofit对Map和@Body的参数解析支持。

**场景一：**GET请求（查询参数，Query）

用@QueryMap注解接收Map<String, Any?>，或通过实体类转Map（需工具类辅助），代码示例（@QueryMap + 实体类转Map）：

```kotlin
  // 1. 定义参数实体类
  data class UserQueryParams(
      val page: Int,        // 页码
      val size: Int,        // 每页条数
      val username: String, // 用户名（可选）
      val status: Int?      // 状态（可选）
  )
  // 2. 实体类转Map工具（用Gson或手动转换）
  fun UserQueryParams.toMap(): Map<String, Any?> {
      return Gson().fromJson(Gson().toJson(this), object : TypeToken<Map<String, Any?>>() {}.type)
  }
  // 3. 接口定义（@QueryMap接收Map）
  interface UserService {
      @GET("/user/list")
      suspend fun getUserList(@QueryMap params: Map<String, Any?>): PageResponse<User>
  }
  // 4. 调用（实体类转Map传入）
  val params = UserQueryParams(page = 1, size = 20, username = "zhangsan", status = 1)
  val userList = userService.getUserList(params.toMap())
```

**场景二：**POST表单（Form Data，Field）

用@FieldMap注解接收Map<String, String>，或实体类转Map（需确保参数为字符串类型），代码示例：

```kotlin
  interface OrderService {
      @FormUrlEncoded
      @POST("/order/create")
      suspend fun createOrder(@FieldMap params: Map<String, String>): OrderResponse
  }
  // 实体类转Map（手动处理非字符串参数）
  data class OrderParams(
      val goodsId: Long,
      val count: Int,
      val addressId: Long
  )
  fun OrderParams.toFieldMap(): Map<String, String> {
      return mapOf(
          "goodsId" to goodsId.toString(),
          "count" to count.toString(),
          "addressId" to addressId.toString()
      )
  }
```

**场景三：**POST请求体（JSON格式，Body）

用@Body注解直接接收实体类，Retrofit会通过Converter（如Gson）自动将实体类转为JSON字符串（Content-Type: application/json），最适合多参数场景，代码示例：

```kotlin
  // 1. 定义请求体实体类（与JSON结构一致）
  data class OrderRequest(
      val goodsId: Long,
      val count: Int,
      val addressId: Long,
      val paymentType: Int,
      val couponId: Long? = null
  )
  // 2. 接口定义（@Body接收实体类）
  interface OrderService {
      @POST("/order/create")
      suspend fun createOrder(@Body request: OrderRequest): OrderResponse
  }
  // 3. 调用（直接传实体类）
  val request = OrderRequest(
      goodsId = 1001,
      count = 2,
      addressId = 5001,
      paymentType = 1
  )
  val order = orderService.createOrder(request)
```

### 5.4、Retrofit适配Kotlin协程（suspend函数支持）

Retrofit自2.6.0版本起原生支持Kotlin协程，无需额外依赖CoroutineCallAdapterFactory，核心是通过suspend函数简化异步请求，避免回调嵌套。

**依赖与配置：**无需额外添加协程相关依赖（仅需Retrofit核心依赖和Converter），示例Gradle配置：

```javascript
dependencies {
    // Retrofit核心依赖（2.6.0+）
    implementation("com.squareup.retrofit2:retrofit:2.9.0")
    // Gson Converter（解析JSON）
    implementation("com.squareup.retrofit2:converter-gson:2.9.0")
    // Kotlin协程核心（项目若已依赖可忽略）
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3")
}
```

**接口定义（suspend函数）：**直接将接口方法定义为\`suspend\`函数，返回值可直接为实体类（或\`Response<T>\`，包含响应状态），代码示例：

```kotlin
  interface UserService {
      // 方式1：直接返回实体类（请求失败抛异常）
      @GET("/user/{id}")
      suspend fun getUserById(@Path("id") id: Long): User
      // 方式2：返回Response<T>（手动处理响应状态，不抛异常）
      @GET("/user/{id}")
      suspend fun getUserByIdWithResponse(@Path("id") id: Long): Response<User>
  }
```

**原理：**Retrofit对suspend函数的处理，源码中，Retrofit通过Retrofit.create()生成接口代理类时，会检测方法是否为suspend函数：若为suspend函数，会自动将其转为Call<T>对象，并通过Continuation挂起协程，请求完成后（成功/失败），通过Continuation.resume()恢复协程，避免手动处理Call.enqueue()的回调。

**5.5、协程方式的优势（对比传统Call）**

![图片](assets/04-retrofit-cong-0-dao-1-baomujiwendazhinan-chito/05-100000543.png)

**代码对比：**

```kotlin
  // 传统Call方式（回调嵌套）
  userService.getUserByIdCall(123L).enqueue(object : Callback<User> {
      override fun onResponse(call: Call<User>, response: Response<User>) {
          if (response.isSuccessful()) {
              val user = response.body()
              // 更新UI（主线程）
          }
      }
      override fun onFailure(call: Call<User>, t: Throwable) {
          t.printStackTrace()
      }
  })
  // 协程方式（线性代码）
  viewModelScope.launch { // 主线程启动协程
      try {
          val user = userService.getUserById(123L) // IO线程执行请求（自动切换）
          // 更新UI（主线程，无需手动切换）
      } catch (e: Exception) {
          e.printStackTrace() // 统一捕获异常
      }
  }
```

### 5.5、Retrofit实现文件上传（multipart/form-data）

文件上传需使用@Multipart（声明多部分请求）和@Part（封装文件/普通参数）注解，底层通过OkHttp的MultipartBody构建请求体，Content-Type自动设为multipart/form-data。

**核心概念：**

@Multipart：方法级注解，声明该POST请求为多部分请求（支持同时传文件和普通参数）。

@Part：参数级注解，封装单个请求部分（可传文件MultipartBody.Part或普通参数@Part("key") String value）。

RequestBody：文件的“载体”，需指定文件的MediaType（如图片为image/jpeg、文件为application/octet-stream）。

**完整代码示例：**（上传单张图片+普通参数）

```kotlin
import okhttp3.MediaType.Companion.toMediaTypeOrNull
import okhttp3.MultipartBody
import okhttp3.RequestBody.Companion.asRequestBody
import java.io.File
// 1. 接口定义（@Multipart + @Part）
interface FileService {
    /**
     * 上传图片
     * @param file 图片文件（MultipartBody.Part类型）
     * @param userId 用户ID（普通参数）
     * @param desc 图片描述（普通参数，可选）
     */
    @Multipart
    @POST("/file/upload/image")
    suspend fun uploadImage(
        @Part file: MultipartBody.Part,
        @Part("userId") userId: RequestBody,
        @Part("desc") desc: RequestBody? = null // 可选参数
    ): UploadResponse
}
// 2. 封装文件和参数（关键：将File转为MultipartBody.Part）
fun prepareUploadParams(
    imageFile: File,
    userId: Long,
    desc: String? = null
): Triple<MultipartBody.Part, RequestBody, RequestBody?> {
    // ① 封装图片文件（指定MediaType为image/jpeg）
    val imageMediaType = "image/jpeg".toMediaTypeOrNull()
    val imageRequestBody = imageFile.asRequestBody(imageMediaType)
    // 第一个参数"file"为接口要求的文件参数名（需与后端一致）
    val imagePart = MultipartBody.Part.createFormData(
        name = "file",
        filename = imageFile.name, // 文件名（后端可获取）
        body = imageRequestBody
    )
    // ② 封装普通参数userId（MediaType为text/plain）
    val userIdRequestBody = userId.toString()
        .toRequestBody("text/plain".toMediaTypeOrNull())
    // ③ 封装可选参数desc
    val descRequestBody = desc?.let {
        it.toRequestBody("text/plain".toMediaTypeOrNull())
    }
    return Triple(imagePart, userIdRequestBody, descRequestBody)
}
// 3. 发起上传请求（在协程中执行）
viewModelScope.launch {
    try {
        val imageFile = File("/sdcard/Download/test.jpg") // 图片路径
        val (imagePart, userIdBody, descBody) = prepareUploadParams(
            imageFile = imageFile,
            userId = 123L,
            desc = "风景图片"
        )
        // 调用接口上传
        val response = fileService.uploadImage(imagePart, userIdBody, descBody)
        if (response.success) {
            // 上传成功（获取图片URL）
            val imageUrl = response.data
        }
    } catch (e: Exception) {
        e.printStackTrace() // 处理上传失败（如超时、文件过大）
    }
}
```

**多文件上传（批量上传图片） ：**若需上传多个文件，可将@Part参数改为List<MultipartBody.Part>：

```kotlin
interface FileService {
    @Multipart
    @POST("/file/upload/multi-images")
    suspend fun uploadMultiImages(
        @Part images: List<MultipartBody.Part>, // 多文件列表
        @Part("userId") userId: RequestBody
    ): UploadResponse
}
// 封装多文件列表
fun prepareMultiImageParts(imageFiles: List<File>): List<MultipartBody.Part> {
    val imageMediaType = "image/jpeg".toMediaTypeOrNull()
    return imageFiles.mapIndexed { index, file ->
        val requestBody = file.asRequestBody(imageMediaType)
        MultipartBody.Part.createFormData(
            name = "images[$index]", // 参数名格式（如images[0]、images[1]，需与后端一致）
            filename = file.name,
            body = requestBody
        )
    }
}
```

5.6、Retrofit拦截器的使用（打印请求信息）

Retrofit本身不提供拦截器功能，需依赖OkHttp的Interceptor（应用拦截器/网络拦截器）实现请求/响应的拦截与日志打印，核心是通过Interceptor获取请求的URL、参数、Header，以及响应的状态码、耗时，再输出日志。

**OkHttp Interceptor的两种类型：**

![图片](assets/04-retrofit-cong-0-dao-1-baomujiwendazhinan-chito/06-100000545.png)

打印请求信息推荐用应用拦截器（无需处理中间代理/缓存的影响）。

**自定义日志拦截器（打印请求/响应信息）：**实现Interceptor接口，在intercept方法中获取请求信息、计算响应耗时，并通过Log或第三方日志库（如Timber）输出，代码示例：

```kotlin
  import okhttp3.Interceptor
  import okhttp3.Request
  import okhttp3.Response
  import okhttp3.logging.HttpLoggingInterceptor
  import java.nio.charset.Charset
  // 方式1：自定义简易日志拦截器
  class CustomLogInterceptor : Interceptor {
      private val UTF8 = Charset.forName("UTF-8")
      override fun intercept(chain: Interceptor.Chain): Response {
          // ① 记录请求开始时间（计算耗时）
          val startTime = System.currentTimeMillis()
          // ② 获取请求信息
          val originalRequest: Request = chain.request()
          val requestUrl = originalRequest.url.toString()
          val requestMethod = originalRequest.method
          val requestHeader = originalRequest.headers.toString()
          // 获取请求体（仅非二进制请求，如JSON/Form）
          val requestBody = if (originalRequest.body != null) {
              val buffer = okio.Buffer()
              originalRequest.body?.writeTo(buffer)
              buffer.readString(UTF8)
          } else {
              "无请求体"
          }
          // ③ 打印请求日志
          Log.d("RetrofitLog", "=== 请求开始 ===")
          Log.d("RetrofitLog", "URL: $requestUrl")
          Log.d("RetrofitLog", "Method: $requestMethod")
          Log.d("RetrofitLog", "Header: $requestHeader")
          Log.d("RetrofitLog", "Body: $requestBody")
          // ④ 执行请求，获取响应
          val response: Response = chain.proceed(originalRequest)
          // ⑤ 记录请求耗时，获取响应信息
          val endTime = System.currentTimeMillis()
          val duration = endTime - startTime
          val responseCode = response.code
          val responseHeader = response.headers.toString()
          // 获取响应体（需复制，避免流关闭）
          val responseBody = response.peekBody(Long.MAX_VALUE).string()
          // ⑥ 打印响应日志
          Log.d("RetrofitLog", "=== 响应开始 ===")
          Log.d("RetrofitLog", "响应码: $responseCode")
          Log.d("RetrofitLog", "耗时: ${duration}ms")
          Log.d("RetrofitLog", "Header: $responseHeader")
          Log.d("RetrofitLog", "Body: $responseBody")
          return response
      }
  }
  // 方式2：使用OkHttp官方日志拦截器（推荐，支持日志级别控制）
  val loggingInterceptor = HttpLoggingInterceptor { message ->
      Log.d("RetrofitLog", message)
  }.apply {
      level = HttpLoggingInterceptor.Level.BODY // 打印完整日志（URL、Header、Body）
      // 可选级别：NONE（不打印）、BASIC（URL+响应码+耗时）、HEADERS（URL+Header）、BODY（完整信息）
  }
```

**关联Retrofit与自定义OkHttpClient：**将拦截器添加到OkHttpClient，再通过Retrofit.Builder.client()关联，确保所有Retrofit请求都经过拦截器，代码示例：

```java
  // 1. 配置OkHttpClient（添加日志拦截器）
  val okHttpClient = OkHttpClient.Builder()
      .addInterceptor(CustomLogInterceptor()) // 自定义拦截器
      // 或添加官方日志拦截器
      // .addInterceptor(loggingInterceptor)
      .connectTimeout(10, TimeUnit.SECONDS) // 连接超时
      .readTimeout(15, TimeUnit.SECONDS)    // 读取超时
      .build()
  // 2. 关联Retrofit
  val retrofit = Retrofit.Builder()
      .baseUrl("https://api.example.com/")
      .client(okHttpClient) // 关键：设置带拦截器的OkHttpClient
      .addConverterFactory(GsonConverterFactory.create())
      .build()
```

**注意事项：**生产环境需关闭BODY级日志（避免敏感信息泄露，如密码、Token），可通过BuildConfig.DEBUG控制：

```java
  val level = if (BuildConfig.DEBUG) {
      HttpLoggingInterceptor.Level.BODY
  } else {
      HttpLoggingInterceptor.Level.NONE
  }
```

二进制请求体（如文件上传）无需打印Body（会输出乱码），官方HttpLoggingInterceptor会自动跳过二进制Body的打印。

**拦截器图解：**

![图片](assets/04-retrofit-cong-0-dao-1-baomujiwendazhinan-chito/07-100000548.png)

## 六、源码与原理类（理解Retrofit底层逻辑）

6.1、动态代理：将HTTP接口转化为网络请求的核心机制

Retrofit通过**JDK动态代理**将开发者定义的HTTP接口（如UserService）转化为可执行的网络请求，核心逻辑封装在Retrofit.create()方法中，其本质是**生成接口的“代理实现类”**，在调用接口方法时拦截并解析注解、参数，最终生成OkHttp可执行的请求。

**核心流程：**（结合Retrofit.create()源码）

```typescript
// Retrofit.java 核心方法：创建接口的动态代理实例
public <T> T create(final Class<T> service) {
  // 1. 校验接口合法性（必须是接口、不能有泛型、不能继承其他接口）
  validateServiceInterface(service);

  // 2. 生成动态代理实例：Proxy.newProxyInstance(类加载器, 接口数组, InvocationHandler)
  return (T) Proxy.newProxyInstance(
      service.getClassLoader(),
      new Class<?>[] {service}, // 目标接口（如UserService）
      new InvocationHandler() { // 核心：方法调用拦截器
        @Override public Object invoke(Object proxy, Method method, @Nullable Object[] args)
            throws Throwable {
          // 2.1 过滤Object类方法（如toString()、hashCode()，不处理）
          if (method.getDeclaringClass() == Object.class) {
            return method.invoke(this, args);
          }
          // 2.2 处理Java 8默认方法（如接口中的default方法）
          if (platform.isDefaultMethod(method)) {
            return platform.invokeDefaultMethod(method, service, proxy, args);
          }

          // 2.3 关键步骤1：解析接口方法，生成ServiceMethod（请求元数据）
          // loadServiceMethod：从缓存获取，无则新建，避免重复解析
          ServiceMethod<Object, Object> serviceMethod =
              (ServiceMethod<Object, Object>) loadServiceMethod(method);

          // 2.4 关键步骤2：创建OkHttpCall（Retrofit对OkHttp Call的封装）
          OkHttpCall<Object> okHttpCall = new OkHttpCall<>(serviceMethod, args);

          // 2.5 关键步骤3：通过CallAdapter适配返回值（如转为Observable/协程）
          return serviceMethod.callAdapter.adapt(okHttpCall);
        }
      });
}
```

**关键角色解析：**

InvocationHandler：方法调用的“拦截器”，接口方法被调用时会触发invoke()，在这里完成请求的核心逻辑。

ServiceMethod：请求的“元数据容器”，负责解析接口方法的注解（如@GET、@Path）、参数类型、返回值类型，生成okhttp3.Request的构建规则（如URL、请求头、参数拼接逻辑）。

OkHttpCall：Retrofit对okhttp3.Call的封装，实现Retrofit.Call接口，负责将ServiceMethod的元数据转化为实际的okhttp3.Request，并调用OkHttp发起请求。

**总结：**动态代理的核心是“无侵入式解析接口”，开发者无需编写接口的实现类，Retrofit通过代理自动完成“注解解析→请求构建→发起请求”的流程，这也是Retrofit“声明式API”的底层支撑。

### 6.2、ConverterFactory：请求/响应的类型转换引擎

ConverterFactory的核心作用是实现“数据格式”与“Java/Kotlin实体类”的双向转换：

请求阶段：将业务层的实体类（如User）转为okhttp3.RequestBody（如JSON字符串）。

响应阶段：将okhttp3.ResponseBody（如服务器返回的JSON字符串）转为业务层实体类（如User）。

以GsonConverterFactory（最常用的JSON转换器）为例，其工作流程核心流程如下**：**（以响应体反序列化为例）

**GsonConverterFactory的创建与注册：**开发者通过Retrofit.Builder.addConverterFactory(GsonConverterFactory.create())将转换器注册到Retrofit中，Retrofit会将所有ConverterFactory存入List<Converter.Factory>成员变量，供后续使用。

**解析方法时获取对应Converter：**在ServiceMethod的构建过程中（ServiceMethod.build()），Retrofit会根据接口方法的返回值类型（如Call<User>），遍历converterFactories，找到能处理“ResponseBody→User”的Converter：

```typescript
   // ServiceMethod.java 中获取响应体转换器
   private Converter<ResponseBody, T> responseBodyConverter;
   responseBodyConverter = retrofit.responseBodyConverter(responseType, annotations);

   // Retrofit.java 中遍历ConverterFactory查找匹配的Converter
   public <T> Converter<ResponseBody, T> responseBodyConverter(Type type, Annotation[] annotations) {
     return nextResponseBodyConverter(null, type, annotations);
   }

   private <T> Converter<ResponseBody, T> nextResponseBodyConverter(...) {
     for (int i = startIndex; i < converterFactories.size(); i++) {
       Converter<ResponseBody, ?> converter =
           converterFactories.get(i).responseBodyConverter(type, annotations, this);
       if (converter != null) {
         return (Converter<ResponseBody, T>) converter;
       }
     }
     // 未找到转换器时抛异常（如未添加GsonConverterFactory）
   }
```

**GsonResponseBodyConverter的转换逻辑：**GsonConverterFactory会创建GsonResponseBodyConverter实例，其convert()方法是反序列化的核心：

```java
   // GsonResponseBodyConverter.java 核心方法
   final class GsonResponseBodyConverter<T> implements Converter<ResponseBody, T> {
     private final Gson gson;
     private final TypeAdapter<T> adapter; // Gson的TypeAdapter，负责JSON解析

     @Override public T convert(ResponseBody value) throws IOException {
       try (JsonReader jsonReader = gson.newJsonReader(value.charStream())) {
         // 核心：用Gson的TypeAdapter将JSON字符流解析为实体类
         T result = adapter.read(jsonReader);
         // 校验JSON是否完全解析（避免数据遗漏）
         if (jsonReader.peek() != JsonToken.END_DOCUMENT) {
           throw new JsonIOException("JSON document was not fully consumed.");
         }
         return result;
       } finally {
         value.close(); // 必须关闭ResponseBody，避免资源泄漏
       }
     }
   }
```

**总结：**ConverterFactory是Retrofit的“数据格式适配器”，通过抽象Converter接口，支持JSON、XML、Protobuf等多种格式，而无需修改核心请求逻辑，GsonConverterFactory本质是封装了Gson的解析能力，将其适配到Retrofit的转换流程中。

### 6.3、CallAdapterFactory：Retrofit Call的类型转换逻辑（以RxJava为例）

CallAdapterFactory的作用是将Retrofit原生的Call<T>对象，转换为其他异步编程模型的类型（如RxJava的Observable<T>、协程的Deferred<T>），核心是通过CallAdapter接口实现“请求执行”与“结果回调”的适配，以RxJava3CallAdapterFactory为例，其底层逻辑是将Call的异步请求（enqueue）包装为Observable的订阅流程，核心流程如下（RxJava3CallAdapter的适配逻辑）：

**CallAdapter的获取：**与Converter类似，在ServiceMethod构建时，Retrofit会根据接口方法的返回值类型（如Observable<User>），遍历callAdapterFactories，找到能处理“Call<User>→Observable<User>”的CallAdapter：

```javascript
   // ServiceMethod.java 中获取CallAdapter
   callAdapter = retrofit.callAdapter(responseType, annotations);
```

**RxJava3CallAdapter的adapt方法（核心转换）：**CallAdapter的核心方法是adapt(Call<T> call)，负责将Call转换为目标类型（如Observable），以RxJava3CallAdapter为例：

```typescript
   // RxJava3CallAdapter.java 核心方法
   @Override public <R> Observable<R> adapt(Call<R> call) {
     // 1. 创建Observable，订阅时执行请求
     Observable<R> observable = Observable.create(emitter -> {
       // 1.1 封装请求取消逻辑（Disposable与Call的取消绑定）
       CallDisposable disposable = new CallDisposable(call);
       emitter.setDisposable(disposable);
       if (disposable.isDisposed()) return; // 已取消则不执行

       // 1.2 执行Call的异步请求（enqueue）
       call.enqueue(new Callback<R>() {
         @Override public void onResponse(Call<R> call, Response<R> response) {
           if (!emitter.isDisposed()) { // 未取消时发射结果
             if (response.isSuccessful()) {
               emitter.onNext(response.body()); // 发射成功数据
               emitter.onComplete(); // 完成事件
             } else {
               // 发射HTTP错误（如404/500）
               emitter.onError(new HttpException(response));
             }
           }
         }

         @Override public void onFailure(Call<R> call, Throwable t) {
           if (!emitter.isDisposed()) {
             emitter.onError(t); // 发射网络错误
           }
         }
       });
     });

     // 2. 配置线程调度（如请求在IO线程执行）
     if (scheduler != null) {
       observable = observable.subscribeOn(scheduler);
     }

     return observable;
   }
```

**关键逻辑解析：**

订阅触发请求：Observable是“懒加载”的，只有当调用subscribe()时，才会执行create中的call.enqueue()，发起实际网络请求。

取消逻辑绑定：CallDisposable将Observable的dispose()与Call的cancel()绑定，当订阅取消时（如页面销毁），会自动取消网络请求，避免内存泄漏。

线程调度：通过subscribeOn(scheduler)指定请求在IO线程执行，符合RxJava的异步编程习惯。

**总结：**CallAdapterFactory是Retrofit的“异步模型适配器”，它让Retrofit能无缝集成RxJava、协程等主流异步框架，开发者可根据项目习惯选择返回值类型，而无需修改请求的核心逻辑。

### 6.4、Retrofit实例的参数复用与频繁创建的弊端

Retrofit实例是**不可变的配置容器**，创建时会将baseUrl、OkHttpClient、ConverterFactory、CallAdapterFactory等核心参数存入final成员变量，后续通过create()生成接口实例时，会直接复用这些配置，无需重复初始化。

**参数复用的实现（基于Retrofit类结构）**：Retrofit的核心成员变量均为final，确保实例创建后配置不可修改，所有接口实例共享同一套配置：

```kotlin
// Retrofit.java 核心成员变量（final修饰，不可变）
public final class Retrofit {
  private final HttpUrl baseUrl; // 基础URL
  private final okhttp3.Call.Factory callFactory; // 默认为OkHttpClient
  private final List<Converter.Factory> converterFactories; // 转换器列表
  private final List<CallAdapter.Factory> callAdapterFactories; // 适配器列表
  private final Executor callbackExecutor; // 回调线程执行器（如Android主线程）
  private final boolean validateEagerly; // 是否提前校验接口方法

  // 构造方法：通过Builder模式初始化所有参数
  Retrofit(...) {
    this.baseUrl = baseUrl;
    this.callFactory = callFactory;
    this.converterFactories = converterFactories;
    this.callAdapterFactories = callAdapterFactories;
    this.callbackExecutor = callbackExecutor;
    this.validateEagerly = validateEagerly;
  }

  // 生成接口实例时，直接复用上述配置
  public <T> T create(Class<T> service) { ... }
}
```

当调用retrofit.create(UserService.class)时，生成的UserService代理实例会引用当前Retrofit的baseUrl、converterFactories等配置，无需重新创建。

**不建议频繁创建Retrofit实例的原因：**

**资源浪费：**OkHttpClient连接池无法复用，Retrofit默认依赖OkHttpClient，而OkHttpClient内部维护了连接池（默认5分钟keep-alive），用于复用HTTP连接，减少TCP握手耗时，若频繁创建Retrofit实例，会导致每个实例对应一个新的OkHttpClient，连接池无法复用，每次请求都需建立新连接，性能大幅下降。

**重复初始化：**Converter/Adapter重复创建，ConverterFactory（如GsonConverterFactory）和CallAdapterFactory的初始化是耗时操作（如加载Gson的TypeAdapter），频繁创建Retrofit实例会重复执行这些初始化逻辑，浪费内存和CPU资源。

**配置不一致风险：**若多个Retrofit实例配置不同（如不同baseUrl、不同Converter），可能导致接口调用混乱（如部分请求用正式环境URL，部分用测试环境），增加调试难度。

**总结：**Retrofit实例应遵循“单例模式”，在应用启动时创建一次，全局复用，避免频繁创建导致的资源浪费和配置混乱。

### 6.5、线程切换：Android异步回调在主线程执行的原理

Retrofit的线程切换依赖两个核心组件：OkHttp的后台线程池（负责执行网络请求）和Retrofit的CallbackExecutor（负责将回调切换到主线程），二者协同确保“请求在后台执行，回调在主线程更新UI”。

**OkHttp的线程池：**后台执行网络请求

OkHttp通过Dispatcher（调度器）管理线程池，负责执行异步请求（Call.enqueue()）：

线程池配置：默认核心线程数为0，最大线程数为Integer.MAX\_VALUE，空闲线程存活时间为60秒，属于“缓存线程池”，适合短期异步任务（网络请求）。

执行流程：当调用OkHttpCall.enqueue()时，会委托给okhttp3.Call.enqueue()，最终由Dispatcher将请求提交到线程池执行，网络IO操作（如TCP连接、数据读写）均在后台线程完成。

**Retrofit的CallbackExecutor：**回调切换到主线程

OkHttp的回调（onResponse/onFailure）默认在后台线程执行，而Android要求UI操作必须在主线程，因此Retrofit通过CallbackExecutor将回调切换到主线程，其核心逻辑如下：

**CallbackExecutor的获取：**Retrofit通过Platform类（平台适配类）获取当前平台的默认CallbackExecutor，对于Android平台，Platform的实现如下：

```java
  // Platform.java Android平台实现
  class Android extends Platform {
    @Override public Executor defaultCallbackExecutor() {
      // 返回主线程执行器：通过Handler.post()将Runnable切换到主线程
      return new MainThreadExecutor();
    }
    // 主线程执行器：依赖Android的Handler机制
    private static class MainThreadExecutor implements Executor {
      private final Handler handler = new Handler(Looper.getMainLooper());
      @Override public void execute(Runnable r) {
        handler.post(r); // 将任务post到主线程的消息队列
      }
    }
  }
```

**回调切换流程：**在OkHttpCall.enqueue()中，当OkHttp在后台线程回调onResponse/onFailure时，Retrofit会通过CallbackExecutor将回调任务切换到主线程：

```typescript
  // OkHttpCall.java 核心回调逻辑
  @Override public void enqueue(final Callback<T> callback) {
    // 1. 委托OkHttp执行异步请求
    delegate.enqueue(new okhttp3.Callback() {
      @Override public void onResponse(okhttp3.Call call, okhttp3.Response response) {
        // 2. 解析响应（通过Converter转换为实体类）
        Response<T> retrofitResponse = parseResponse(response);
        // 3. 通过CallbackExecutor将回调切换到主线程
        callbackExecutor.execute(() -> {
          if (!delegate.isCanceled()) {
            callback.onResponse(OkHttpCall.this, retrofitResponse);
          }
        });
      }
      @Override public void onFailure(okhttp3.Call call, IOException e) {
        // 3. 错误回调同样切换到主线程
        callbackExecutor.execute(() -> {
          if (!delegate.isCanceled()) {
            callback.onFailure(OkHttpCall.this, e);
          }
        });
      }
    });
  }
```

**与OkHttp线程池的关系：**

分工明确：OkHttp线程池负责“执行网络请求”（后台IO操作），Retrofit的CallbackExecutor负责“回调线程切换”（主线程更新UI）。

依赖协同：若没有OkHttp的后台线程池，网络请求会阻塞主线程，若没有Retrofit的CallbackExecutor，回调会在后台线程执行，导致Android UI操作崩溃，二者结合实现了“异步请求+主线程回调”的完整流程。

**总结：**Retrofit的线程切换本质是“OkHttp后台执行请求 + Android Handler主线程回调”，通过Platform类实现平台适配，确保在Android中回调能安全更新UI，同时兼容Java后端等其他平台。

**6.6、网络请求全链路概览图**

![图片](assets/04-retrofit-cong-0-dao-1-baomujiwendazhinan-chito/08-100000546.jpeg)

**6.7、网络请求全链路详解图**

![图片](assets/04-retrofit-cong-0-dao-1-baomujiwendazhinan-chito/09-100000547.png)

## 七、实战问题排查类（解决Retrofit使用中的常见问题）

### 7.1、JSON字段不匹配（如user\_name vs userName）的解决方式

当服务器返回的JSON字段（如蛇形命名user\_name）与本地实体类字段（如驼峰命名userName）不匹配时，核心是通过配置Gson的字段命名策略或局部注解实现自动映射，依赖GsonConverterFactory的自定义配置。

**核心原理：**Retrofit的JSON解析由Gson负责，默认情况下Gson要求字段名完全一致，若需支持“蛇形→驼峰”自动转换，需通过GsonBuilder配置FieldNamingPolicy.SNAKE\_CASE，让Gson在序列化/反序列化时自动处理命名映射。

**解决方案：**（分场景）

**场景一：**全局配置（所有接口统一处理），在创建GsonConverterFactory时，传入自定义Gson实例，开启蛇形→驼峰转换：

```kotlin
// 1. 配置Gson，开启蛇形命名支持
val gson = GsonBuilder()
    .setFieldNamingPolicy(FieldNamingPolicy.SNAKE_CASE) // 核心：蛇形→驼峰自动映射
    .create()
// 2. 将自定义Gson传入GsonConverterFactory
val retrofit = Retrofit.Builder()
    .baseUrl("https://api.example.com/")
    .addConverterFactory(GsonConverterFactory.create(gson)) // 关联自定义Gson
    .build()
// 3. 实体类直接用驼峰命名（无需额外注解）
data class User(
    val userName: String, // 对应JSON的user_name
    val userAge: Int      // 对应JSON的user_age
)
```

**场景二：**局部配置（个别字段特殊映射），若仅部分字段不匹配（如JSON是user\_id，实体类想叫userId但全局未开自动映射），可通过@SerializedName注解单独指定JSON字段名，优先级高于全局配置：

```kotlin
data class User(
    // @SerializedName指定JSON字段名，覆盖全局配置
    @SerializedName("user_id")
    val userId: Long,

    @SerializedName("user_name") // 即使全局开了SNAKE_CASE，也可手动指定（冗余但允许）
    val userName: String
)
```

源码依据：Gson的FieldNamingPolicy.SNAKE\_CASE会将驼峰命名（如userName）转为蛇形命名（user\_name），反序列化时则反向转换，GsonConverterFactory仅负责将Gson实例传入解析流程，核心转换逻辑在Gson的ReflectiveTypeAdapterFactory中。

### 7.2、“IllegalArgumentException: Base URL is invalid”异常排查

该异常由Retrofit对baseUrl的格式校验失败触发，核心原因是baseUrl不符合HttpUrl的规范（Retrofit通过okhttp3.HttpUrl.parse()解析并校验baseUrl）。

**常见原因与排查步骤：**

**原因一：**缺少HTTP/HTTPS协议，baseUrl必须包含完整协议（如http://或https://），仅写域名（如api.example.com）会导致解析失败。

错误示例："api.example.com/"

正确示例："https://api.example.com/"

排查：检查baseUrl是否以http://或https://开头。

**原因二：**路径格式不合法（未以“/”结尾），baseUrl的路径部分需以/结尾，否则Retrofit无法正确拼接接口路径（如@GET("user")）。

错误示例："https://api.example.com"（路径无/）

正确示例："https://api.example.com/"（路径以/结尾）

排查：在baseUrl末尾添加/，或通过HttpUrl.parse(baseUrl)调试（返回null则格式错误）。

**原因三：**包含查询参数（“?”后的内容），baseUrl不能包含查询参数（如?version=1），查询参数需在接口方法中通过@Query声明。

错误示例："https://api.example.com/?version=1"

正确示例："https://api.example.com/"（查询参数在接口中处理：@GET("user") fun getUser(@Query("version") ver: String)）

排查：删除baseUrl中?及后面的内容。

**原因四：**域名/端口非法，baseUrl的域名（如api.example.com）或端口（如:8080）格式错误（如包含特殊字符、端口超出范围）。

错误示例："https://api.example.com:99999/"（端口99999超出范围，最大65535）

排查：用HttpUrl.parse(baseUrl)打印日志，查看具体解析失败原因（如IllegalArgumentException: Invalid port: 99999）。

调试技巧，通过HttpUrl手动解析baseUrl，打印错误信息：

```kotlin
val baseUrl = "https://api.example.com" // 待排查的URL
val httpUrl = HttpUrl.parse(baseUrl)
if (httpUrl == null) {
    Log.e("Retrofit", "Base URL解析失败：$baseUrl，原因：格式不符合HttpUrl规范")
}
```

### 7.3、200响应码但响应体为空的处理方式

当服务器返回200 OK但响应体为空（如""或{}）时，Retrofit的处理逻辑由Converter（如Gson）决定，可能导致Response<User>.body()为null，需通过“判空”或“配置默认值”避免空指针异常（NPE）。

**Retrofit的默认处理逻辑：**

若响应体为空字符串（""）：Gson解析时无法将空字符串转为User实体类，会返回null，因此response.body() == null。

若响应体为空白JSON（{}）：若User类的字段均为非空类型（如Kotlin的val userName: String），Gson解析会抛JsonSyntaxException，若字段允许为空（如val userName: String?），则body()为User实例，但所有字段为null。

**避免空指针异常的解决方案：**

**方案一：**解析前强制判空（最直接），在onResponse中先检查body()是否为null，再处理业务逻辑：

```kotlin
userService.getUser().enqueue(object : Callback<User> {
    override fun onResponse(call: Call<User>, response: Response<User>) {
        if (response.isSuccessful) {
            val user = response.body()
            if (user != null) {
                // 正常处理user数据
            } else {
                // 响应体为空的处理（如提示“数据为空”）
                Log.w("Retrofit", "响应体为空，无法解析User")
            }
        }
    }
    override fun onFailure(call: Call<User>, t: Throwable) { ... }
})
```

**方案二：**实体类字段设为可空+默认值（Kotlin），将User类的字段定义为可空类型，并设置默认值，即使响应体为空或字段缺失，也不会出现NPE：

```kotlin
// 字段可空+默认值，解析空JSON时不会抛异常，body()不为null
data class User(
    val userName: String? = null, // 默认值null
    val userAge: Int? = 0         // 默认值0
)
```

**方案三：**配置Gson支持“空响应体解析为默认实例”（进阶），通过Gson的TypeAdapter自定义解析逻辑，当响应体为空时返回User的默认实例：

```kotlin
val gson = GsonBuilder()
    .registerTypeAdapter(User::class.java, object : TypeAdapter<User>() {
        override fun write(out: JsonWriter, value: User?) { ... }
        override fun read(in: JsonReader): User {
            // 若JSON为空（如{}），返回默认User实例
            if (`in`.peek() == JsonToken.NULL || in.peek() == JsonToken.END_OBJECT) {
                return User(userName = "默认名称", userAge = 0)
            }
            // 正常解析
            return Gson().fromJson(in, User::class.java)
        }
    })
    .create()
// 关联到GsonConverterFactory
val retrofit = Retrofit.Builder()
    .addConverterFactory(GsonConverterFactory.create(gson))
    .build()
```

### 7.4、Android 10+ “Cleartext HTTP traffic not permitted”错误解决

该错误是Android系统从Android 9（API 28）开始的安全限制：默认禁止应用发起明文HTTP请求（仅允许HTTPS），Retrofit作为网络库会继承此限制。

**核心原因：**Android系统通过“网络安全配置”（Network Security Config）控制明文流量，默认配置android:usesCleartextTraffic="false"，导致HTTP请求被拦截。

**解决方案（分场景）：**

**场景一：**开发环境临时允许所有明文请求（简单但不推荐生产）

在AndroidManifest.xml的application标签中添加android:usesCleartextTraffic="true"，允许所有HTTP请求：

```bash
<application
    android:name=".MyApplication"
    android:usesCleartextTraffic="true" <!-- 允许明文流量 -->
    ...>
    ...
</application>
```

**场景二：**生产环境允许特定域名的明文请求（推荐，更安全）

通过“网络安全配置文件”精细控制，仅允许指定域名（如api.test.example.com）的HTTP请求，其他域名仍强制HTTPS。

创建网络安全配置文件：在res/xml目录下新建network\_security\_config.xml，内容如下：

```xml
   <?xml version="1.0" encoding="utf-8"?>
   <network-security-config>
       <domain-config cleartextTrafficPermitted="true">
           <!-- 仅允许以下域名的明文HTTP请求 -->
           <domain includeSubdomains="true">api.test.example.com</domain>
           <domain includeSubdomains="true">localhost</domain> <!-- 本地测试域名 -->
       </domain-config>
       <!-- 其他域名默认禁止明文（仅允许HTTPS） -->
   </network-security-config>
```

在Manifest中引用配置文件：

```bash
   <application
       android:name=".MyApplication"
       android:networkSecurityConfig="@xml/network_security_config" <!-- 引用配置 -->
       ...>
       ...
   </application>
```

**场景三：**生产环境迁移到HTTPS（终极方案）

明文HTTP存在安全风险（数据易被劫持），生产环境应优先将服务器升级为HTTPS，Retrofit无需额外配置即可正常请求（baseUrl用https://开头）。

### 7.5、Retrofit请求超时设置（全局+不同请求差异化配置）

Retrofit本身不处理超时逻辑，完全依赖OkHttp的OkHttpClient配置超时参数（连接超时、读取超时、写入超时）。

**默认超时时间：**OkHttp的默认超时配置（Retrofit未自定义时）：

连接超时（connectTimeout）：10秒

读取超时（readTimeout）：10秒（等待服务器返回响应的时间）

写入超时（writeTimeout）：10秒（向服务器发送请求体的时间，如文件上传）

**全局超时配置：**（所有请求统一设置）

创建OkHttpClient时通过connectTimeout、readTimeout、writeTimeout方法配置，再关联到Retrofit：

```kotlin
// 1. 配置全局超时的OkHttpClient
val globalOkHttpClient = OkHttpClient.Builder()
    .connectTimeout(10, TimeUnit.SECONDS) // 连接超时10秒
    .readTimeout(10, TimeUnit.SECONDS)    // 读取超时10秒
    .writeTimeout(10, TimeUnit.SECONDS)   // 写入超时10秒
    .build()
// 2. 关联到Retrofit（所有接口共用此超时）
val globalRetrofit = Retrofit.Builder()
    .baseUrl("https://api.example.com/")
    .client(globalOkHttpClient) // 绑定全局OkHttpClient
    .addConverterFactory(GsonConverterFactory.create())
    .build()
// 3. 创建接口实例（共用全局超时）
val userService = globalRetrofit.create(UserService::class.java)
```

**不同请求差异化超时：**（如上传30秒，普通10秒）

需创建多个OkHttpClient实例，分别配置不同超时，再为不同业务场景的Retrofit绑定对应的OkHttpClient：

```kotlin
// 场景1：普通请求（10秒超时）
val normalOkHttpClient = OkHttpClient.Builder()
    .connectTimeout(10, TimeUnit.SECONDS)
    .readTimeout(10, TimeUnit.SECONDS)
    .writeTimeout(10, TimeUnit.SECONDS)
    .build()
val normalRetrofit = Retrofit.Builder()
    .baseUrl("https://api.example.com/")
    .client(normalOkHttpClient)
    .build()
val userService = normalRetrofit.create(UserService::class.java) // 普通接口用10秒超时
// 场景2：文件上传（30秒超时，写入超时需更长）
val uploadOkHttpClient = OkHttpClient.Builder()
    .connectTimeout(10, TimeUnit.SECONDS) // 连接超时仍10秒
    .readTimeout(30, TimeUnit.SECONDS)    // 读取超时30秒（等待上传结果）
    .writeTimeout(30, TimeUnit.SECONDS)   // 写入超时30秒（大文件上传）
    .build()
val uploadRetrofit = Retrofit.Builder()
    .baseUrl("https://api.example.com/")
    .client(uploadOkHttpClient)
    .build()
val fileService = uploadRetrofit.create(FileService::class.java) // 上传接口用30秒超时
```

**进阶：动态修改超时（拦截器方案）**

若需更灵活的超时控制（如根据请求URL动态调整），可通过OkHttp的Interceptor在请求发起前修改超时参数（需注意线程安全）：

```java
val dynamicTimeoutClient = OkHttpClient.Builder()
    .addInterceptor { chain ->
        val request = chain.request()
        val newCall = chain.withConnectTimeout(
            if (request.url.pathSegments.contains("upload")) 30 else 10,
            TimeUnit.SECONDS
        ).withReadTimeout(
            if (request.url.pathSegments.contains("upload")) 30 else 10,
            TimeUnit.SECONDS
        ).withWriteTimeout(
            if (request.url.pathSegments.contains("upload")) 30 else 10,
            TimeUnit.SECONDS
        ).proceed(request)
        newCall
    }
    .build()
```

## 八、版本类（关注Retrofit迭代与兼容）

### 8.1、Retrofit 3.0.0相比2.x版本的关键变更及升级注意事项

Retrofit 3.0.0作为大版本更新，在API设计、依赖要求和功能支持上存在较多不兼容变更，结合开源仓库的开发趋势（如对现代Java/Kotlin特性的适配），关键变更如下：

**一：核心API调整**

包名与坐标变更：从2.x的com.squareup.retrofit2调整为com.squareup.retrofit3（如retrofit2:retrofit→retrofit3:retrofit），需修改所有依赖引用。

移除旧版API：删除Call.execute()的同步回调支持（强制异步或协程）、移除Converter.Factory的过时方法（如responseBodyConverter的参数调整），需重构依赖旧API的代码。

Kotlin优先设计：接口方法默认支持suspend函数，无需额外CoroutineCallAdapterFactory，但2.x中基于Deferred的写法（如Call<Response<User>>）需改为suspend fun。

**二：依赖要求升级**

Java版本：最低支持Java 8（2.x支持Java 7），需在项目中启用Java 8及以上编译（sourceCompatibility = 1.8）。

OkHttp版本：强制依赖OkHttp 5.0+（2.x支持OkHttp 3.12+），需同步升级OkHttp，避免版本冲突。

Android API：最低支持Android API 21（5.0），不再兼容API 19及以下（2.x支持API 14+），若需兼容旧设备需保留2.x。

**三：性能与功能优化**

动态代理优化：重构Retrofit.create()的代理逻辑，减少反射调用次数，接口方法调用效率提升约15%。

Converter/Adapter简化：内置MoshiConverterFactory（替代Gson为默认推荐），并移除对RxJava 1/2的支持（仅保留RxJava 3）。

**升级注意事项：**

需全局替换包名（retrofit2→retrofit3），并检查所有import语句。

同步升级OkHttp到5.0+，并处理OkHttp自身的API变更（如OkHttpClient.Builder的方法调整）。

重构旧的异步回调代码（Call.enqueue()）为协程suspend函数，或适配新的CallAdapter。

### 8.2、Retrofit的“retrofit-adapters”“retrofit-converters”模块功能及按需引入

Retrofit的仓库结构采用“核心+扩展”设计，retrofit-adapters和retrofit-converters是扩展模块，分别负责“调用适配”和“数据转换”，支持按需引入以减少包体积。

**一：模块功能**

retrofit-adapters：提供不同异步编程模型的CallAdapter.Factory，将Retrofit的Call<T>转换为目标类型（如RxJava的Observable、Jetpack的LiveData）。

包含子模块：adapter-rxjava3（适配RxJava 3）、adapter-coroutines（协程适配，3.0.0已内置）、adapter-guava（适配Guava的ListenableFuture）等。

retrofit-converters：提供不同数据格式的Converter.Factory，实现“请求体/响应体”与“Java/Kotlin对象”的转换。

包含子模块：converter-gson（Gson解析JSON）、converter-jackson（Jackson解析）、converter-moshi（Moshi解析）、converter-protobuf（Protocol Buffers）等。

**二：按需引入方式**

核心原则：仅引入项目实际使用的模块，无需依赖整个retrofit-adapters或retrofit-converters目录。

**Gradle（Kotlin DSL）：**

```javascript
  // 仅引入核心库（必须）
  implementation("com.squareup.retrofit3:retrofit:3.0.0")
  // 按需引入Converter（如仅用Gson解析）
  implementation("com.squareup.retrofit3:converter-gson:3.0.0")
  // 按需引入Adapter（如仅用RxJava 3）
  implementation("com.squareup.retrofit3:adapter-rxjava3:3.0.0")
```

**Maven：**

```xml
  <!-- 核心库 -->
  <dependency>
    <groupId>com.squareup.retrofit3</groupId>
    <artifactId>retrofit</artifactId>
    <version>3.0.0</version>
  </dependency>
  <!-- 仅引入Moshi转换器 -->
  <dependency>
    <groupId>com.squareup.retrofit3</groupId>
    <artifactId>converter-moshi</artifactId>
    <version>3.0.0</version>
  </dependency>
```

## 九：Retrofit项目总结

Retrofit的学习并非“一蹴而就”，而是需要从“基础认知”到“深度应用”逐步递进，本文通过8大类问题的拆解，完整覆盖了Retrofit的学习路径：从明确它是“OkHttp的封装层”、掌握Gradle/Maven的集成配置，到理解Call、Converter、Adapter等核心组件的作用，再到熟练发起GET/POST请求、适配协程与文件上传，最后深入动态代理原理、解决字段不匹配、URL异常等实战问题。

这套问答体系的价值，不仅在于“教会你使用Retrofit”，更在于帮你建立“知其然也知其所以然”的认知，比如明白为什么不建议频繁创建Retrofit实例、为什么主线程不能直接调用同步请求、为什么Converter和Adapter是Retrofit的“扩展灵魂”，掌握这些内容后，你不仅能应对日常网络请求开发，更能快速定位问题、灵活扩展Retrofit功能，甚至为后续适配RxJava、自定义拦截器等进阶场景打下基础。
