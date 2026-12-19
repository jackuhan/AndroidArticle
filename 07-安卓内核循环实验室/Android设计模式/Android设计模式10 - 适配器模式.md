原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483943&idx=1&sn=ee6aad498603ca08635630089eac1340&chksm=c3d6b762f4a13e74dc72026e11dd0258853011438493d79286d1f424e54445731d9fefdb07f7

# Android设计模式10 - 适配器模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-08-11 22:30

![封面图](Android设计模式10_-_适配器模式_img_03.jpg)


在 Android 开发中，**适配器模式（Adapter Pattern）** 几乎无处不在。无论是日常开发中最频繁接触的 `RecyclerView.Adapter`，还是 `ViewPager2` 的 `FragmentStateAdapter`，抑或是 DataBinding 中的 `@BindingAdapter`，背后都贯穿着适配器模式的核心设计思想。

掌握适配器模式，不仅能帮我们写出解耦性更高、扩展性更强的业务代码，也是理解 Android UI 框架设计哲学的钥匙。

## 生活故事引入

假设你带着港版 MacBook 去内地出差，到了酒店准备充电时发现：

- **港版电源插头（Adaptee 被适配者）**：是英规的三脚方头插头。
- **酒店墙壁插座（Target 目标接口）**：是国标的两孔/三孔扁头插座。

由于插头与插座的物理规格不匹配，你**无法直接充电**。此时你有三种选择：

1. 把 Mac 充电线剪掉，重新焊一个国标插头（修改已有类，违反开闭原则 OCP，成本极高）。
2. 撬开酒店墙壁，把插座改成英规插座（修改客户端环境，极不现实）。
3. **买一个电源适配器/转换头（Adapter 适配器）**：一头接英规插头，一头插入国标插座。

在软件工程中，当**系统期望的接口**与**现有的数据/类接口**不兼容，且双方都不宜修改时，**适配器模式**就是那个起桥梁作用的“转换头”。

### 一张图秒懂模式

适配器模式的结构非常清晰，核心在于引入一个中间适配器类（`Adapter`）：

![适配器模式](Android设计模式10_-_适配器模式_img_01.png)

适配器模式| 角色 | 职责 | 实物类比 | Android 类比 | **Target（目标接口）** | 客户端期望的接口规范 | 两脚插座的规格 | `RecyclerView.Adapter` 需要实现的方法 | **Adaptee（被适配者）** | 已有的、但接口不兼容的类 | 三脚插头的吹风机 | 后台数据源（`List<User>`） | **Adapter（适配器）** | 将 Adaptee 接口转换为 Target 接口 | 三脚转两脚的转接头 | `UserAdapter` 继承 `RecyclerView.Adapter` | **Client（客户端）** | 调用 Target 接口完成工作 | 你（把吹风机插进插座） | `RecyclerView`（负责显示列表）

```
  [ 客户端 (Client / UI 控件) ]
             |
             v  调用接口
  [ 目标接口 (Target Interface) ]
             ^
             | 实现
  [ 适配器 (Adapter) ] ------ 持有/引用 ------> [ 被适配者 (Adaptee / 数据源) ]
```

### Android Framework 真实案例

Android 框架中最典型的案例就是 `RecyclerView` 与 `RecyclerView.Adapter`。

- UI 渲染组件 `RecyclerView`**（Client / Target）**：负责复杂的列表复用、滑动计算、布局测量与动画渲染。它只关心如何展示一个抽象的 `ViewHolder`，根本不知道具体的业务数据是 `List<User>`、数据库游标 `Cursor`，还是网络响应 JSON 对象。
- 业务数据源（Adaptee）：例如内存里的 `ArrayList<User>`。
- 中间适配器 `RecyclerView.Adapter`**（Adapter）**：将具体的 `List<User>` 转换适配为 `RecyclerView` 所需要的 `ViewHolder` 视图结构。

## Framework 源码解析

#### 1. 传统定义方式（Java 语言实现）

适配器模式在传统实现上有两种形式：**类适配器（继承方式）** 与 **对象适配器（组合方式，强烈推荐）**。

##### ① 类适配器（通过多重继承或继承+实现）

```
// Target: 目标接口（酒店插座）
public interface Target3PinSocket {
    void supplyPower220V();
}

// Adaptee: 已有的类（英规充电头）
public class UKPlug {
    public void providePowerUK() {
        System.out.println("输出英规 240V 电源");
    }
}

// Class Adapter: 类适配器（继承 Adaptee 并实现 Target）
public class ClassPowerAdapter extends UKPlug implements Target3PinSocket {
    @Override
    public void supplyPower220V() {
        // 调用父类已有的方法
        super.providePowerUK();
    }
}
```

##### ② 对象适配器（通过组合关系持有所需对象 - 最常用）

```
// Object Adapter: 对象适配器（持有 Adaptee 实例）
public class ObjectPowerAdapter implements Target3PinSocket {
    private final UKPlug mUkPlug; // 持有被适配对象的引用

    public ObjectPowerAdapter(UKPlug ukPlug) {
        this.mUkPlug = ukPlug;
    }

    @Override
    public void supplyPower220V() {
        // 将目标接口请求转发给 Adaptee 处理
        mUkPlug.providePowerUK();
    }
}
```

#### 2. Android Framework 源码实现

在 Android 源码 `androidx.recyclerview.widget.RecyclerView.java` 中，`RecyclerView` 采用的是**对象适配器模式**：

```
public abstract static class Adapter<VH extends ViewHolder> {
    // 抽象适配方法 1：创建 Item View 视图结构
    @NonNull
    public abstract VH onCreateViewHolder(@NonNull ViewGroup parent, int viewType);

    // 抽象适配方法 2：将 Adaptee 的数据绑定到 ViewHolder 上
    public abstract void onBindViewHolder(@NonNull VH holder, int position);

    // 抽象适配方法 3：获取数据源长度
    public abstract int getItemCount();
}
```

在 `RecyclerView` 内部的 `Recycler` 复用机制中，通过 Adapter 实例进行视图和数据的适配调用：

```
// RecyclerView 内部绘制与复用逻辑
ViewHolder holder = mAdapter.createViewHolder(RecyclerView.this, type);
mAdapter.bindViewHolder(holder, offsetPosition);
```

#### 3. 具体调用与使用方法

开发者在业务层使用适配器的标准步骤如下：

```
// 步骤 ①：定义数据模型 Adaptee
public class User {
    public String name;
    public User(String name) { this.name = name; }
}

// 步骤 ②：实现具体适配器类 UserAdapter (继承 RecyclerView.Adapter)
public class UserAdapter extends RecyclerView.Adapter<UserAdapter.UserViewHolder> {
    private final List<User> mData; // 持有被适配的数据源 Adaptee

    public UserAdapter(List<User> data) {
        this.mData = data;
    }

    @NonNull
    @Override
    public UserViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext())
        .inflate(R.layout.item_user, parent, false);
        return new UserViewHolder(view);
    }

    @Override
    public void onBindViewHolder(@NonNull UserViewHolder holder, int position) {
        User user = mData.get(position);
        holder.tvName.setText(user.name); // 适配过程：将 User 数据填充到 UI 控件
    }

    @Override
    public int getItemCount() {
        return mData != null ? mData.size() : 0;
    }

    static class UserViewHolder extends RecyclerView.ViewHolder {
        TextView tvName;
        public UserViewHolder(@NonNull View itemView) {
            super(itemView);
            tvName = itemView.findViewById(R.id.tv_name);
        }
    }
}

// 步骤 ③：在 Activity / Fragment 中完成调用设置
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        // 1. 获取 Target 视图容器
        RecyclerView recyclerView = findViewById(R.id.recycler_view);
        recyclerView.setLayoutManager(new LinearLayoutManager(this));

        // 2. 准备 Adaptee 数据源
        List<User> userList = Arrays.asList(new User("Alice"), new User("Bob"));

        // 3. 实例化 Adapter 并注入数据源
        UserAdapter adapter = new UserAdapter(userList);

        // 4. 为 Target 设置适配器
        recyclerView.setAdapter(adapter);
    }
}
```

## 调用流程图

下图展示了在 `RecyclerView` 列表绘制展示时，适配器模式内部的数据与视图转换流程：

![](Android设计模式10_-_适配器模式_img_02.png)

## 为什么这样设计

| 设计维度 | 带来的核心优势与解耦价值 |
| --- | --- |
| **解耦 UI 与 数据结构** | `RecyclerView`    只管列表复用与滚动渲染，不管数据是来自内存 `ArrayList`   、Room 数据库还是 Retrofit 网络响应，职责极其单一。 |
| **遵循开闭原则（OCP）** | 新增一种卡片样式或替换数据结构时，只需新增或修改 `Adapter`   ，完全不需要动 `RecyclerView`    的任何一行源码。 |
| **灵活的组合性** | 通过对象适配器（组合方式），同一个 `Adapter`    可以灵活注入不同的数据源，也方便单元测试（Mock 数据源）。 |

## Android 中的更多应用

1. **ViewPager / ViewPager2（**`PagerAdapter` / `FragmentStateAdapter`**）**：将 `List<Fragment>` 或自定义 View 列表适配给页面滑动容器。
2. **CursorAdapter**：将 SQLite 数据库查询出的 `Cursor` 游标直接转换为 ListView 的列表项 View。
3. **DataBinding（**`@BindingAdapter`**）**：将布局文件中的自定义属性（如 `app:imageUrl="@{user.avatar}"`）适配转换为 Glide 图片加载逻辑。
4. **InputStreamReader（Java IO）**：标准的对象适配器，将字节流（`InputStream`）转换为字符流（`Reader`）。

## 一分钟识别该设计模式

在阅读源码或设计业务代码时，符合以下特征的必为**适配器模式**：

1. 类名通常包含 `Adapter`、`Wrapper` 或 `Converter`。
2. 类内部**持有另一个不兼容对象的引用**（对象适配器）。
3. 核心方法的作用是将目标接口的方法调用**转译**为内部被适配对象的方法调用。

## 一句话总结

**“接口不匹配？不要改两头，加个 Adapter 装个转换头！”**
