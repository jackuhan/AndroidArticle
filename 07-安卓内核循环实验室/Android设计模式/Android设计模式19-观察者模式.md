原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484063&idx=1&sn=b6a7ce1f3fb075dce6461a621f0c257b&chksm=c3d6b7daf4a13ecc8edcf9ee7aa3dab519e23ac83b03f507fe84b63c5301f2240acfa9f2d53e

# Android设计模式19-观察者模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-04 18:00

![封面图](Android设计模式19-观察者模式_img_03.jpg)


## 生活故事引入

当你关注了一个微信公众号，只要作者更新了文章，微信就会自动把新消息推送给所有关注者。你不需要每隔 5 分钟主动刷新一次主页去检查“出新文章了吗”。

这里包含两个角色：**公众号（被观察者 / 主题）** 和 **粉丝（观察者）**。公众号负责产生内容，粉丝只需要等通知。

这种 **“定义对象间一种一对多的依赖关系，当一个对象状态发生改变时，所有依赖于它的对象都会自动得到通知并按需更新”** 的设计，就是 **观察者模式（Observer Pattern）**。

## 一张图秒懂模式

![](Android设计模式19-观察者模式_img_01.png)

| 角色 | 职责 | B站类比 | Android 类比 |
| --- | --- | --- | --- |
| **Subject（被观察者/主题）** | 维护观察者列表，状态变化时通知所有人 | UP主（科技美学） | `LiveData`、`Observable`、`BroadcastReceiver` |
| **Observer（观察者）** | 定义收到通知时的更新接口 | 粉丝（收到通知后打开视频） | `Observer<T>`、`Subscriber`、`BroadcastReceiver` |
| **ConcreteSubject（具体被观察者）** | 存储状态，触发通知 | UP主发布新视频这个动作 | `MutableLiveData`   、`Observable.create()` |
| **ConcreteObserver（具体观察者）** | 实现更新逻辑，响应状态变化 | 你点开视频看 | `LiveData` 的 `observe` 回调块 |

## Android Framework 真实案例

在 Android 中，观察者模式是 **响应式架构（Reactive Architecture）** 的基石，涵盖了极其丰富的应用场景：

1. `LiveData`：Jetpack 中用于感知生命周期的组件。数据变化时自动通知 UI 界面更新。
2. `BroadcastReceiver`：Android 系统级事件的观察者模式。应用订阅“网络变化”、“电量变低”等系统广播，系统状态变化时统一通知。
3. `DataSetObserver`：`ListView` / `Adapter` 的刷新机制，数据源改变时通知 View 重新绘制。
4. `RxJava` / `Flow`：经典的响应式流框架，通过 `Observable.subscribe(Observer)` 建立数据订阅链条。

## Framework 源码解析（以 `LiveData` 为例）

### 1. 传统源码实现方法（未引入观察者模式）

如果数据层没有观察者模式，数据发生改变后，需要手动持有 UI 控件引用进行硬编码刷新：

```
// 传统硬编码方式：数据请求成功后直接强行修改 UI
public class UserRepository {
    private TextView mNameTextView;
    private ImageView mAvatarImageView;

    // 强耦合：数据层必须直接持有具体 UI 组件的引用
    public void fetchUserData() {
        User user = api.getUser();

        // 数据变了，手动一个个去更新 UI
        mNameTextView.setText(user.getName());
        mAvatarImageView.setImageURI(user.getAvatar());
    }
}
```

- **痛点分析**：

- **严重耦合**：数据层逻辑强依赖 UI 控件。如果界面销毁或替换控件，数据层代码必须随之修改。
- **难以支持多端更新**：如果同一个数据更新需要同时同步给 `Activity`、`Fragment` 和 `FloatingWindow`，代码会迅速恶化。

### 2. 设计模式源码实现（Android `LiveData` 解耦）

Android 框架抽象出了 `LiveData`（被观察者）与 `Observer`（观察者），通过内部容器维护订阅关系。

#### 步骤 ①：定义观察者接口 `Observer`

```
// androidx.lifecycle.Observer.java (观察者接口)
public interface Observer<T> {
    /**
     * 当 LiveData 持有的数据发生改变时触发
     */
    void onChanged(T t);
}
```

#### 步骤 ②：被观察者 `LiveData` 内部维护观察者集合

```
// androidx.lifecycle.LiveData.java (被观察者抽象)
public abstract class LiveData<T> {

    // 1. 内部维护一个存储 Observer 的 Map 集合
    private SafeIterableMap<Observer<? super T>, ObserverWrapper> mObservers =
    new SafeIterableMap<>();

    // 2. 注册观察者（订阅）
    @MainThread
    public void observe(@NonNull LifecycleOwner owner, @NonNull Observer<? super T> observer) {
        // 将 Observer 包装并存入 mObservers 映射表中
        LifecycleBoundObserver wrapper = new LifecycleBoundObserver(owner, observer);
        ObserverWrapper existing = mObservers.putIfAbsent(observer, wrapper);

        // 绑定 Lifecycle 生命周期，实现生命周期感知能力
        owner.getLifecycle().addObserver(wrapper);
    }

    // 3. 数据变更入口
    @MainThread
    protected void setValue(T value) {
        assertMainThread("setValue");
        mData = value;
        // 分发数据变更通知
        dispatchingValue(null);
    }

    // 4. 遍历观察者集合并发送通知
    void dispatchingValue(@Nullable ObserverWrapper initiator) {
        for (Iterator<Map.Entry<Observer<? super T>, ObserverWrapper>> iterator =
             mObservers.iteratorWithAdditions(); iterator.hasNext(); ) {

            // 逐个调用具体的观察者变更回调
            considerNotify(iterator.next().getValue());
        }
    }

    private void considerNotify(ObserverWrapper observer) {
        // 核心通知：触发具体的 Observer.onChanged()
        observer.mObserver.onChanged((T) mData);
    }
}
```

### 3. 客户端调用方法

数据层只需要把数据丢给 `LiveData`，视图层直接注册观察，实现数据与 UI 的彻底解耦：

#### Kotlin 调用代码：

```
// 1. 在 ViewModel (被观察者) 中定义 LiveData
class UserViewModel : ViewModel() {
    val userData = MutableLiveData<User>()

    fun loadUser() {
        // 更新数据，自动触发通知
        userData.value = User(name = "张三")
    }
}

// 2. 在 Activity (观察者) 中订阅数据变化
class UserActivity : AppCompatActivity() {
    private val viewModel: UserViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // 建立订阅关系：当 userData 变化时，自动执行 Lambda 表达式中的 UI 刷新
        viewModel.userData.observe(this) { user ->
            nameTextView.text = user.name
        }
    }
}
```

> 当 `userData.value = xxx` 被执行时，`LiveData` 内部会遍历所有注册的观察者，逐个回调它们的 `onChanged()` 方法。

#### Java 调用代码：

```
// 注册观察者
viewModel.getUserData().observe(this, new Observer<User>() {
    @Override
    public void onChanged(User user) {
        nameTextView.setText(user.getName());
    }
});
```

## 调用流程图

![](Android设计模式19-观察者模式_img_02.png)

## 为什么这样设计

1. **业务逻辑与 UI 层的彻底解耦**：数据层（ViewModel/Model）只管更新数据，不需要知道有哪些界面正在展示这些数据。
2. **支持一对多广义播送**：一个 `LiveData` 可以同时被多个 `Fragment` 或 `View` 订阅，只要数据发生改变，所有组件都能同时收到更新。
3. **配合生命周期避免内存泄漏**：如 `LiveData` 结合 `Lifecycle`，当页面不可见或被销毁时（`DESTROYED`），会自动注销订阅，从源头上杜绝了 NullPointer 与内存泄漏问题。

## Android 中的更多应用

- `BroadcastReceiver` 广播机制：应用通过 `registerReceiver()` 注册广义观察者，系统底层通过 `ActivityManagerService (AMS)` 维护观察者列表，事件触发时集中调度通知。
- `DataSetObserver`：`Adapter.registerDataSetObserver()` 监听数据集合变化，当调用 `notifyDataSetChanged()` 时遍历通知 ListView/RecyclerView 重新 Bind View。
- `RxJava` 响应式编程：`Observable.subscribe()` 建立了极具扩展力的链式观察者模型，支持复杂的事件流变换与线程调度。

## 一分钟识别该设计模式

当你阅读源码或设计架构时，满足以下 3 个特征即可判定为**观察者模式**：

1. **显式的订阅关系**：存在 `addObserver()`、`register()`、`subscribe()` 或 `observe()` 等注册方法；
2. **持有观察者集合**：被观察者对象内部维护了一个存放 `Observer` 接口的集合（如 `List`、`Set`、`Map`）；
3. **状态改变触发广播 loop**：当数据状态发生变化时，会循环遍历集合并依次调用观察者定义的抽象接口（如 `onChanged()`、`onNext()`）。

## 一句话总结

**被动拉取不如主动推送，让变动者集中通知，让关注者按需响应——观察者模式是现代事件驱动架构与响应式 UI 的核心桥梁。**
