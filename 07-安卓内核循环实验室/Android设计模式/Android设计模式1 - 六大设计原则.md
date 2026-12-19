原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483891&idx=1&sn=2a9d3ee58c1bb0eaa37abb8b96a6b25b&chksm=c3d6b4b6f4a13da0b44e02be66e185bcad42169ffb808b57caa568bbb2ae55c0c86514d1e6bd

# Android设计模式1 - 六大设计原则

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-07-29 18:45

![封面图](Android设计模式1_-_六大设计原则_img_01.jpg)


《Android源码设计模式解析与实战（第2版）》系统地讲解了面向对象的六大原则、23种经典设计模式以及MVC、MVP、MVVM应用架构模式。参考文中内容，我们先对六大原则进行说明。这六大原则不仅仅是Android设计的基本原则，对所有的软件设计都是设计准则之一。

## 一、 核心基础：面向对象六大原则

构建灵活软件的基础原则是设计模式的指导思想：

1. **单一职责原则 (SRP)：**一个类应该仅有一个引起它变化的原因，即一组相关性很高的函数、数据的封装。
2. **开闭原则 (OCP)：**软件中的对象应该对于扩展是开放的，对于修改是封闭的，尽量通过扩展来实现变化。
3. **里氏替换原则 (LSP)：**所有引用基类的地方必须能透明地使用其子类的对象，核心在于“抽象”。
4. **依赖倒置原则 (DIP)：**高层模块不应该依赖低层模块，两者都应该依赖其抽象；即面向接口编程。
5. **接口隔离原则 (ISP)：**客户端不应该依赖它不需要的接口，类间的依赖关系应建立在最小的接口上。
6. **迪米特原则 (LOD)：**一个对象应该对其他对象有最少的了解，只与直接的朋友通信。

## 二、六大原则拆解

### 1. 单一职责原则 (SRP)

- **一句话理解**

一个类只做一件事，只有一个引起它变化的原因。

- **Android 痛点**

经典的 God Activity（万能 Activity）——在 `MainActivity` 里既画 UI，又发起 Http 请求，还解析 JSON、读写数据库、处理点击事件。一旦接口变了或者 UI 换版，全在这个 Activity 里改，极易改出 Bug。

- **架构落地：MVVM 模式**

- `Activity / Fragment`：只负责 UI 绘制与用户交互。
- `ViewModel`：只负责 UI 状态维护与业务逻辑调度。
- `Repository`：只负责数据获取（网络或本地数据库）。

### 2. 开闭原则 (OCP)

- **一句话理解：**

对扩展开放（允许加功能），对修改关闭（尽量不改旧代码）。

- **Android 痛点**

在 `RecyclerView` 中处理多卡片类型时，如果用一大堆 `if-else` 或 `switch-case` 区分 `viewType`。每次增加一种新卡片，都必须去修改 `Adapter` 原有的条件判断逻辑。

- **架构落地：策略模式 / 适配器代理（AdapterDelegates）**

- 定义一个通用的 `ViewHolderDelegate` 接口。
- 每增加一种新样式，只需扩展一个新的 Delegate 类并注册进来，无需修改 Adapter 核心逻辑。

### 3. 里氏替换原则 (LSP)

- **一句话理解**

所有使用父类的地方，换成子类也必须能正常运行，核心是**继承不能破坏父类的行为约定**。

- **Android 痛点**

自定义 `View` 时继承了 `ImageView`，但重写了 `setImageBitmap()` 方法，在里面抛出了 `UnsupportedOperationException` 异常，或者修改了布局测量的默认行为，导致外部传入该子类时程序直接崩溃。

- **架构落地**

如果子类大幅度改变了父类的行为，说明它们之间不是真正的 **is-a** 关系，此时应该用**组合（Composition）代替继承（Inheritance）**。

### 4. 依赖倒置原则 (DIP)

- **一句话理解**

高层模块不应该依赖低层实现，两者都应该依赖抽象；即**面向接口编程，不要面向具体实现编程**。

- **Android 痛点**

`ViewModel` 内部直接写死 `val api = Retrofit.Builder()...build()`。这导致你在写单元测试（Unit Test）时，无法把真实的网络请求替换为 mock 数据。

- **架构落地：****依赖注入（Hilt / Dagger）**

- `ViewModel` 依赖 `ApiService` 接口，而不依赖具体的网络工具实现。
- 在生产环境注入真实 Api 实现，在测试环境注入 `FakeApiService`。

### 5. 接口隔离原则 (ISP)

- **一句话理解**

接口尽量小而精，不要让一个类去实现它不需要的方法。

- **Android 痛点**

Android 早期的 `TextWatcher` 接口包含 `beforeTextChanged`、`onTextChanged` 和 `afterTextChanged` 3 个方法。很多时候我们只需要监听文本改变后的状态，却不得不写两个空方法占位。

- **架构落地：****Kotlin 扩展函数 / SAM 转换**

- 官方的 `core-ktx` 库将其拆分扩展为 `doAfterTextChanged { ... }`，让开发者只需关注自己关心的那个接口回调。

### 6. 迪米特法则 / 最少知识原则 (LOD)

- **一句话理解：**

只与直接的朋友通信，不要和“陌生人”说话（减少类之间的过度了解）。

- **Android 痛点**

出现类似 `context.getApplicationContext().getGlobalManager().getUser().getProfile()` 的“连环调用”。一旦中间某个对象变动，这整条链上的代码全部失效。

- **架构落地：****链式解耦**

- 如果你需要 User Profile，直接把 `Profile` 对象或者特定的数据字段通过构造函数/参数传进来，而不是让当前类层层穿透去“掏”数据。

## 三、 六大原则正反面示范

为了更直观地理解这六大原则，下面用简单具体的 Java / Android 代码示例展示“反面示范（违反原则）”与“正面示范（遵循原则）”的对比：

### 1. 单一职责原则 (SRP)

一个类只做一件事。

❌ 反面示范： 一个 Activity 承担了网络请求、数据解析和 UI 绘制。

```
public class UserActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        // 1. 发起网络请求
        OkHttpClient client = new OkHttpClient();
        Request request = new Request.Builder().url("https://api.example.com/user").build();

        // 2. 解析 JSON 拼接数据
        try {
            Response response = client.newCall(request).execute();
            String json = response.body().string();
            String userName = new JSONObject(json).getString("name");

            // 3. 渲染 UI
            ((TextView) findViewById(R.id.tv_name)).setText(userName);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

✅ 正面示范： 职责分离（数据获取与 UI 逻辑拆分）。

```
// 只负责获取数据
public class UserRepository {
    public String fetchUserName() {
        // 网络/数据库获取逻辑
        return "Android";
    }
}

// 只负责 UI 绘制与交互
public class UserActivity extends AppCompatActivity {
    private UserRepository repository = new UserRepository();

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        String name = repository.fetchUserName();
        ((TextView) findViewById(R.id.tv_name)).setText(name);
    }
}
```

### 2. 开闭原则 (OCP)

对扩展开放，对修改关闭。

❌ 反面示范： 每新增一种类型，都必须改动现有的 `switch-case` 或 `if-else`。

```
public class MessageAdapter {
    public void bindViewHolder(String type) {
        if ("TEXT".equals(type)) {
            showTextMessage();
        } else if ("IMAGE".equals(type)) {
            showImageMessage();
        } 
            // ❌ 每加一种新消息类型（如 VIDEO），都必须修改 Adapter 源码
        else if ("VIDEO".equals(type)) {
            showVideoMessage();
        }
    }
}
```

✅ 正面示范： 抽象出 Render 接口，通过新增子类扩展新功能。

```
public interface MessageRender {
    void render();
}

public class TextMessageRender implements MessageRender {
    @Override
    public void render() { /* 渲染文本 */ }
}

public class ImageMessageRender implements MessageRender {
    @Override
    public void render() { /* 渲染图片 */ }
}

// ✅ 新增视频类型：只需新建实现类，无需改动 MessageAdapter
public class VideoMessageRender implements MessageRender {
    @Override
    public void render() { /* 渲染视频 */ }
}

public class MessageAdapter {
    public void bindViewHolder(MessageRender render) {
        render.render(); // 对扩展开放，对修改关闭
    }
}
```

### 3. 里氏替换原则 (LSP)

子类不能破坏父类的原有行为约定。

❌ 反面示范： 子类继承父类后抛出异常，破坏了外部对父类行为的预期。

```
public class CustomImageView extends ImageView {
    public CustomImageView(Context context) {
        super(context);
    }

    // ❌ 重写了父类合法方法，直接抛出异常导致崩溃
    @Override
    public void setImageBitmap(Bitmap bm) {
        throw new UnsupportedOperationException("本组件不支持设置 Bitmap!");
    }
}
```

✅ 正面示范： 如果不符合 is-a 关系，用组合替代继承。

```
// 改用组合模式，不继承 ImageView
public class CustomImageView {
    private ImageView imageView;

    public CustomImageView(Context context) {
        this.imageView = new ImageView(context);
    }

    public void setCustomData(String data) {
        // 提供合法且明确的自定义方法
    }
}
```

### 4. 依赖倒置原则 (DIP)

面向接口编程，不要面向具体实现编程。

❌ 反面示范： 高层 ViewModel 直接强绑定具体的实现类，无法自由更换或进行单元测试 Mock。

```
public class UserViewModel {
    // ❌ 直接在内部 new 具体的实现类
    private RetrofitApiImpl api = new RetrofitApiImpl();

    public void loadData() {
        api.getUser();
    }
}
```

✅ 正面示范： ViewModel 依赖抽象接口，具体实现由构造函数注入。

```
// 抽象接口
public interface ApiService {
    void getUser();
}

public class UserViewModel {
    private ApiService api; // 依赖抽象接口

    // 通过构造方法注入依赖
    public UserViewModel(ApiService api) {
        this.api = api;
    }

    public void loadData() {
        api.getUser();
    }
}
```

### 5. 接口隔离原则 (ISP)

接口要小而精，不要强迫实现不需要的方法。

❌ 反面示范： 庞大的接口设计，导致实现类不得不编写大量空方法。

```
public interface CustomListener {
    void onClick();
    void onLongClick();
    void onDoubleTap();
}

public class MyButton implements CustomListener {
    @Override
    public void onClick() {
        // 处理点击
    }

    @Override
    public void onLongClick() {} // ❌ 空实现

    @Override
    public void onDoubleTap() {} // ❌ 空实现
}
```

✅ 正面示范： 拆分为单一职能的细粒度接口。

```
public interface OnClickListener {
    void onClick();
}

public interface OnLongClickListener {
    void onLongClick();
}

// 只实现自己需要的接口
public class MyButton implements OnClickListener {
    @Override
    public void onClick() {
        // 处理点击
    }
}
```

### 6. 迪米特法则 / 最少知识原则 (LOD)

只与直接的朋友通信，不要和“陌生人”说话。

❌ 反面示范： 跨越层级连环调用，过度入侵外部类内部细节。

```
public class ProfileView {
    public void display(User user) {
        // ❌ 连环调用：ProfileView 对 User -> Address -> City 的内部嵌套结构过度了解
        String cityName = user.getAddress().getCity().getCityName();
        setText(cityName);
    }
}
```

✅ 正面示范： 封装深层结构，只与直接关联的对象 `User` 通信。

```
public class User {
    private Address address;

    // 内部封装调用细节，外部只管向直接朋友要结果
    public String getCityName() {
        if (address != null && address.getCity() != null) {
            return address.getCity().getCityName();
        }
        return "";
    }
}

public class ProfileView {
    public void display(User user) {
        // ✅ 只与直接的朋友 User 通信
        setText(user.getCityName());
    }
}
```

## 总结

| 原则 | 核心目标 | Android 典型解法/实现 |
| --- | --- | --- |
| SRP (单一职责) | 降低类的复杂度 | MVVM 分层设计 (View/ViewModel/Repo) |
| OCP (开闭原则) | 易于新增扩展，减少改动风险 | RecyclerView 多类型 Adapter 代理模式 |
| LSP (里氏替换) | 保障继承链的正确性 | 慎用继承，合理组合自定义 View |
| DIP (依赖倒置) | 解耦组件，便于单元测试 | Hilt / Dagger 依赖注入 |
| ISP (接口隔离) | 避免冗余代码 | Kotlin 高阶函数 / KTX 扩展函数 |
| LOD (迪米特法则) | 降低模块间耦合度 | 避免长链条引用，按需传入最小数据对象 |
