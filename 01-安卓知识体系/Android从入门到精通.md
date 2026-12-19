# 《Android从入门到精通》精读总结

## 一、书籍速览

| 项目 | 内容 |
| --- | --- |
| 书名 | Android从入门到精通 |
| 编著 | 巅峰卓越 |
| 出版 | 人民邮电出版社 2016 年 8 月第 1 版，ISBN 978-7-115-41536-3（CIP 核字 (2016) 第 006950 号） |
| 篇幅 | 733 页（正文 5 篇 23 章），1342 千字，787×1092 1/16，印张 45.75，定价 79.00 元（附光盘：7 小时视频 + 184 个常见问题 + 571 个实战模块） |
| 定位 | 零基础入门书，全程 **Eclipse + ADT** 环境，Java 语言，每章配视频教学录像 |
| 适合谁 | 2016 年时完全没接触过 Android 的读者；今天基本只剩"了解十几年前的 Android 长什么样"的用途 |
| 一句话价值 | 一份 2016 年的 Android 全景图，从四大组件铺到传感器与 OpenGL，但**工具链与技术选型已被时代整体淘汰** |

**本总结的来源方式（重要）**：原 PDF 为 **733 页纯图片扫描件**，无文本层（正文提取为 0 字符），自带 712 条书签的标题是"1、2、3…"页码而非章节名，没有任何检索线索。因此本总结的章节结构、页码、版权信息与作者，来自**渲染该 PDF 的目录页（第 9–26 页共 18 页）与版权页后逐页识读**，均为真实内容；技术讲解部分为领域知识整理。凡超出原书范围的内容，均在第五节以「扩展」明确标注。

## 二、知识地图

### 2.1 Android 开发知识树（按原书真实章节组织，括号内为起页）

```
第0章  Android 学习指南 (1)  移动设备现状 / Android 发展 / 移动开发与 PC 开发的差异
  │
第1篇 基础知识
  ├ 第1章 环境搭建 (12)   JDK → Eclipse + Android SDK → ADT → AVD → 第一个工程
  └ 第2章 开发基础 (33)   系统架构(底层OS/HAL/中间层/框架层/应用层)
                          应用目录(src·gen·res·assets·Manifest)
                          五大组件(Activity / Intent / Service /
                                   BroadcastReceiver / ContentProvider)
  │
第2篇 核心技术
  ├ 第3章  UI 界面布局 (44)   View/ViewGroup/ViewManager；XML 与 Java 两种写法
  │                           Linear·Relative·Frame·Table·Absolute·GridLayout
  ├ 第4章  核心组件 (65)      Button/TextView/CheckBox/RadioGroup/Spinner/
  │                           AutoCompleteTextView/DatePicker/TimePicker/
  │                           ScrollView/ProgressBar/SeekBar/RatingBar/ImageView/
  │                           ImageSwitcher/Gallery/GridView/Menu/
  │                           ListView+SimpleAdapter/Dialog/Notification
  ├ 第5章  事件处理 (113)     监听模型(事件源·事件·监听器)/回调 onTouchEvent/
  │                           Configuration/Handler+MessageQueue+Looper/
  │                           线程通信/AsyncTask
  ├ 第6章  Activity (155)     状态与转换/Activity 栈/生命周期/数据交换/
  │                           四种加载模式 standard·singleTop·singleTask·
  │                           singleInstance
  ├ 第7章  Intent (179)       显式 vs 隐式/IntentFilter/Component·Action·
  │                           Category·Data·Type·Flag/返回值/本地动作
  ├ 第8章  Service&广播 (205) 生命周期/启动式 vs 绑定式/AIDL/
  │                           BroadcastReceiver/SmsManager/TelephonyManager
  ├ 第9章  资源管理 (229)     res/values(color·string·dimen·style)/
  │                           Drawable(StateList·Layer·Shape·Clip·Animation)/
  │                           属性动画/原始 XML
  └ 第10章 数据存储 (253)     5 种方式：SharedPreferences/文件/SQLite/
                              ContentProvider/网络
  │
第3篇 典型应用
  ├ 第11章 图形图像 (286)  SurfaceFlinger/Skia/Canvas/Tween·Frame·Property
  │                        Animation
  ├ 第12章 音频 (313)      AudioManager/MediaRecorder/AudioRecord/AudioTrack/
  │                        MediaPlayer/SoundPool/Ringtone/JetPlayer/AudioEffect/
  │                        TTS/振动/AlarmManager
  ├ 第13章 视频 (351)      MediaPlayer/VideoView/Camera
  ├ 第14章 网络 (379)      HTTP/URLConnection/SAX 解析 XML/图片下载/
  │                        Socket(TCP·UDP)/WebView
  └ 第15章 定位 (415)      Location/LocationManager/Google Maps/密钥
  │
第4篇 知识进阶
  ├ 第16章 传感器 (444)    光线·磁场·加速度·方向·陀螺仪·旋转向量·距离·
  │                        气压·温度·湿度；SensorSimulator 模拟器
  ├ 第17章 蓝牙 (481)      低功耗蓝牙/BluetoothAdapter·Socket·ServerSocket·
  │                        BluetoothClass.Service·BluetoothClass.Device
  ├ 第18章 Google Now 与 Android Wear (501)   通知/语音/手表交互
  ├ 第19章 为 Android 开发网页 (529)  HTML·CSS·JS·jQuery·Ajax·JQTouCh·PhoneGap
  └ 第20章 OpenGL ES 三维图形 (569)  投影·光照·纹理映射·坐标变换·Alpha·雾
  │
第5篇 综合实战
  └ 第21章 象棋游戏 (600) → 第22章 音乐播放器 (633) → 第23章 网络流量防火墙 (673)
```

## 三、核心干货

### 3.1 四大组件（原书 2.3 节称"五大组件"，把 Intent 也算作组件，这是该书的说法）

| 组件 | 职责 | 生命周期 | 启动方式 | 关键注意点 |
| --- | --- | --- | --- | --- |
| Activity | 带界面的"屏幕"，承载交互 | `onCreate`→`onStart`→`onResume`→`onPause`→`onStop`→`onDestroy`（外加 `onRestart`） | `startActivity(Intent)` / `startActivityForResult` | 必须在 Manifest 注册；横竖屏默认重建；栈内唯一性由 `launchMode` 决定 |
| Service | 无界面、长时间运行 | 启动式 `onCreate`→`onStartCommand`→`onDestroy`；绑定式 `onCreate`→`onBind`→`onUnbind`→`onDestroy` | `startService` / `bindService` | 默认在主线程，耗时操作必须自己开线程；`onStartCommand` 返回值决定被杀后是否重启 |
| BroadcastReceiver | 接收广播 | 只有 `onReceive`，**不能超过约 10 秒** | 静态注册（Manifest）/ 动态注册（`registerReceiver`） | `onReceive` 里做耗时操作会 ANR；`abortBroadcast()` 只对有序广播有效 |
| ContentProvider | 跨应用共享数据，底层 Binder | 由系统创建，无显式回调 | URI：`content://authority/path/id` | 必须用 `ContentResolver` 访问；`UriMatcher` 分发；`getType()` 返回 MIME 类型 |

### 3.2 Activity 关键知识点（原书第 6 章）

| 知识点 | 内容 |
| --- | --- |
| 生命周期 | `onCreate`（初始化）→ `onStart`（可见）→ `onResume`（可交互）→ `onPause`（失焦但可能仍可见）→ `onStop`（不可见）→ `onDestroy`；从 `onStop` 回来走 `onRestart`→`onStart` |
| Activity 栈 | 后进先出，`taskAffinity` 决定任务栈归属，`FLAG_ACTIVITY_NEW_TASK` 可重新起栈 |
| standard | 每次启动都新建实例，默认模式 |
| singleTop | 栈顶已是该 Activity 则复用（回调 `onNewIntent`），不新建 |
| singleTask | 栈内只允许一个实例，复用并把它之上的 Activity 全部弹出 |
| singleInstance | 独占一个任务栈，其他 Activity 不能进入该栈 |
| 数据交换 | 启动方 `startActivityForResult(intent, REQUEST_CODE)`；被启动方 `setResult(RESULT_OK, data)` + `finish()`；启动方 `onActivityResult(requestCode, resultCode, data)` 接收 |
| 数据传递 | `putExtra(key, value)` / `getStringExtra()`；复杂对象用 `Parcelable`（推荐）或 `Serializable` |
| 状态保存 | `onSaveInstanceState(Bundle)` 保存瞬时状态，`onCreate(Bundle)` 或 `onRestoreInstanceState` 恢复 |

### 3.3 Intent 的六个属性（原书第 7 章）

| 属性 | 作用 | 示例 |
| --- | --- | --- |
| Component | 指定目标组件（显式 Intent） | `new Intent(this, DetailActivity.class)` |
| Action | 要执行的动作（隐式 Intent） | `ACTION_VIEW`、`ACTION_SEND`、`ACTION_DIAL` |
| Category | 附加类别，通常必须有 `CATEGORY_DEFAULT` | `Intent.CATEGORY_DEFAULT` |
| Data | 操作的数据 URI | `Uri.parse("tel:10086")`、`"http://..."` |
| Type | 数据 MIME 类型 | `"image/*"`、`"text/plain"` |
| Flag | 启动行为标志 | `FLAG_ACTIVITY_NEW_TASK`、`FLAG_ACTIVITY_CLEAR_TOP` |

**隐式 Intent 匹配规则**：Action、Category、Data/Type 三者必须**同时**匹配 IntentFilter 才算命中；一个 Activity 可有多个 `<intent-filter>`。多个组件匹配时弹选择器，`PackageManager.resolveActivity()` 可先查询是否有匹配目标。

### 3.4 Service 与 AIDL（原书第 8 章）

| 场景 | 做法 |
| --- | --- |
| 启动式 Service | `startService(intent)` 启动，`stopService()`/`stopSelf()` 停止；调用方销毁后 Service 仍存活 |
| 绑定式 Service | `bindService(intent, conn, BIND_AUTO_CREATE)`，通过 `ServiceConnection.onServiceConnected(ComponentName, IBinder)` 拿 Binder；全部解绑后销毁 |
| 本地通信 | `Binder` 子类 + 自定义方法，客户端强转 `((MyBinder) service).getXxx()` |
| 跨进程通信 | AIDL：定义 `.aidl` 接口 → 系统生成 `Stub`（服务端）与 `Proxy`（客户端）→ 服务端 `onBind` 返回 `Stub` 实例 → 客户端 `Stub.asInterface(ibinder)` 拿代理 |
| 权限控制 | `<service android:permission="...">` 限制只有声明对应权限的应用可访问 |
| 通话/短信 | `TelephonyManager`（`getDeviceId`、`getLine1Number`）、`SmsManager`（`sendTextMessage`、`sendMultipartTextMessage`） |

### 3.5 事件处理与异步（原书第 5 章）

| 模型 | 做法 |
| --- | --- |
| 基于监听 | 事件源 `setOnClickListener(listener)`；三要素：事件源、事件（`MotionEvent`/`KeyEvent`）、事件监听器 |
| 基于回调 | 重写 `onTouchEvent(MotionEvent)`、`onKeyDown`、`onKeyUp`；返回值决定事件是否被消费及是否继续传递 |
| 配置变化 | `Configuration` + `onConfigurationChanged(newConfig)` 响应横竖屏、语言切换 |
| Handler 机制 | `Looper`（每线程一个，`prepareMainLooper` 建主线程 Looper）→ `MessageQueue` → `Handler.sendMessage/post` 入队 → `loop()` 取出分发到 `handleMessage`；**子线程更新 UI 只能经 Handler 或 `runOnUiThread`** |
| AsyncTask | 泛型 `AsyncTask<Params, Progress, Result>`；回调 `onPreExecute` → `doInBackground` → `onProgressUpdate` → `onPostExecute`；`execute()` 是串行；实例必须主线程创建且只能执行一次 |
| 线程通信 | `Handler`、`runOnUiThread`、`View.post`、`AsyncTask` |

### 3.6 数据存储五种方式（原书第 10 章）

| 方式 | 适用场景 | 关键 API |
| --- | --- | --- |
| SharedPreferences | 少量键值对（配置、登录态） | `getSharedPreferences(name, MODE_PRIVATE)` / `edit()` / `commit()` |
| 文件存储 | 文本、图片、任意文件 | `openFileOutput(name, mode)` / `openFileInput(name)`；`Environment.getExternalStorageDirectory()` |
| SQLite | 结构化、需增删改查 | `SQLiteOpenHelper`（`onCreate`/`onUpgrade`）、`getWritableDatabase`、`execSQL`、`rawQuery`、`Cursor`、`beginTransaction`/`setTransactionSuccessful`/`endTransaction` |
| ContentProvider | 跨应用共享 | 自定义 Provider + `UriMatcher`；客户端用 `ContentResolver.query/insert/update/delete` |
| 网络 | 数据在服务端 | 第 14 章内容 |

### 3.7 网络与多媒体（原书第 13、14 章）

| 主题 | 原书做法 |
| --- | --- |
| HTTP | `HttpURLConnection` / Apache `HttpClient`；`URLConnection` + `URL`（`openConnection`、`getInputStream`、`setRequestProperty`、`setDoOutput`） |
| 解析 | SAX 解析 XML（`SAXParserFactory` + `DefaultHandler` 的 `startElement`/`characters`/`endElement`） |
| Socket | TCP：`ServerSocket.accept()` + `Socket` + `InputStream/OutputStream`；UDP：`DatagramSocket` + `DatagramPacket` |
| WebView | `loadUrl` / `loadData` / `setWebViewClient` / `setWebChromeClient` / `addJavascriptInterface` |
| 音频 | 录制 `MediaRecorder`（封装好）或 `AudioRecord`（原始 PCM）；播放 `MediaPlayer`（文件）、`AudioTrack`（PCM）、`SoundPool`（短音效）、`Ringtone`、`JetPlayer`；音效用 `AudioEffect` |
| 语音 | `TextToSpeech` 合成、Google Voice Recognition 识别 |
| 视频 | `MediaPlayer` + `SurfaceView`，或更简单的 `VideoView`；拍照录像用 `Camera` + `SurfaceHolder` 预览 |
| 后台 | `AlarmManager`（定时）、`Vibrator`（振动） |

### 3.8 开发流程与发布

| 环节 | 原书做法 |
| --- | --- |
| 环境 | JDK + Eclipse + Android SDK + ADT 插件（**非 Android Studio**） |
| 调试 | Eclipse 的 DDMS、LogCat、ADB、AVD 模拟器 |
| 签名打包 | keystore 签名（`keytool` 生成）、`jarsigner`、`zipalign` |
| 发布 | 上传 Google Play / 国内应用市场 |
| 优化 | ProGuard 混淆与压缩 |

## 四、精华提炼

1. 四大组件解决四类根本问题：**有界面、无界面长跑、被动接收消息、跨应用共享数据**。任何 Android 架构最终都能拆回这四个问题。
2. Activity 生命周期就是"可见性"与"焦点"的变化史：`onStart` 管可见、`onResume` 管可交互、`onPause` 是唯一保证会被调用的回收前回调。
3. `onPause` 必须极快。它是"我失去焦点但还没走"的窗口，重活放在这里就是 ANR 的第一步。
4. `launchMode` 的本质是"任务栈里允不允许有第二个我"，四种模式的差别就在复用范围（栈顶 / 全栈 / 独占栈）。
5. 显式 Intent 靠 **Component** 定位；隐式 Intent 靠 **Action + Category + Data/Type 三者同时匹配**筛选。这是组件解耦的基石。
6. Service 不是线程。它默认跑在主线程，写耗时逻辑照样 ANR——最经典的入门误区。
7. `onReceive` 有约 10 秒生命线，只适合"知道发生了什么"，绝不适合"处理发生了什么"（应转给 Service/WorkManager）。
8. `ContentProvider` 是唯一为跨进程而生的组件，底层是 Binder + AIDL。看懂 AIDL 的 `Stub`/`Proxy`，就理解了 Android IPC 的骨架。
9. Handler 机制三角色缺一不可：`Looper` 循环、`MessageQueue` 排队、`Handler` 投递与消费。主线程 Looper 由系统在 `ActivityThread.main` 里准备好。
10. `AsyncTask` 的致命缺陷是**持有 Activity 引用**：旋转重建后回调打到已销毁的 Activity，内存泄漏与崩溃随之而来。
11. UI 列表的性能全在**复用**二字。`convertView` + `ViewHolder` 就是把"创建视图"降级为"改写内容"，也是 RecyclerView 思想的雏形。
12. 存储方案的选择标准只有两条：**是否结构化、是否跨应用**。前者决定用不用 SQLite，后者决定用不用 ContentProvider。

## 五、知识点扩展（超出原书，延伸到当下）

> 以下全部为**扩展**内容。本书记录的是 2016 年的 Android，工具链与 API 选型已有相当大比例废弃或受限。这张对照表是本分节最有价值的部分。

### 5.1 已过时内容 → 现代替代方案

| 原书内容 | 现代替代 | 断代时间 / 原因 |
| --- | --- | --- |
| Eclipse + ADT | **Android Studio** | ADT 插件 2015 年停止维护 |
| Java 写 Android | **Kotlin** | 2017 官方支持，2019 起 Kotlin-first |
| `findViewById(R.id.xxx)` | **ViewBinding** / DataBinding / Compose | 易空指针、无类型安全 |
| `ListView` + `SimpleAdapter` + `ViewHolder` | **RecyclerView** + `ListAdapter` + `DiffUtil`；Compose `LazyColumn` | 复用与局部刷新更优 |
| `GridView`、`Gallery` | RecyclerView + `GridLayoutManager`；Compose `LazyVerticalGrid` | Gallery 自 API 16 废弃 |
| `AsyncTask` | **Kotlin 协程** + `viewModelScope`；`WorkManager`；`ExecutorService` | **Android 11 (API 30) 正式废弃** |
| Apache `HttpClient` | **OkHttp / Retrofit**（或 Ktor） | API 22 从 bootclasspath 移除，compileSdk≥23 编译失败 |
| `HttpURLConnection` | OkHttp / Retrofit | 仍可用但不推荐，缺连接池/拦截器/重试 |
| SAX 解析 XML | **JSON + Gson / Moshi / kotlinx.serialization** | 现代接口几乎全是 JSON |
| `SharedPreferences` | **DataStore**（Preferences / Proto） | `commit()` 阻塞主线程、`apply()` 无事务 |
| `SQLiteOpenHelper` 裸写 SQL | **Room** | 模板代码多、易错、无类型安全 |
| 静态注册 Receiver | Android 8.0 起**大部分隐式广播禁止静态注册**，改 JobScheduler/WorkManager | API 26 后台限制 |
| `startService` 长期后台运行 | **前台服务 + 通知** 或 WorkManager | API 26 后台服务限制 |
| 安装时一次性授权 | **运行时权限**：`requestPermissions()` + `onRequestPermissionsResult` | API 23 起；API 33 起还需 `POST_NOTIFICATIONS` |
| `File` 直读外部存储 | **分区存储**：MediaStore / SAF(`ACTION_OPEN_DOCUMENT`) / FileProvider | API 29 |
| `PendingIntent` 不带可变性标志 | **必须显式声明** `FLAG_IMMUTABLE` 或 `FLAG_MUTABLE` | API 31，否则崩溃 |
| `startActivityForResult` | **ActivityResultContracts** | API 30 废弃 |
| `Notification.Builder` | `NotificationCompat.Builder` + **必须创建 NotificationChannel** | API 26 |
| `android.app.Fragment` | **androidx.fragment.app.Fragment** | API 28 废弃 |
| `AbsoluteLayout` | 已废弃 | API 3 起废弃 |
| Google Maps 直接填 Key | Google Maps SDK 已独立；国内用高德/百度/腾讯地图 | 政策与合规要求 |
| Google Now / Android Wear | **Google Assistant**（2017）/ **Wear OS**（2018） | 产品更名 |
| PhoneGap | **Apache Cordova** / Capacitor | Adobe 移交 Apache |
| 无 targetSdk 要求 | Google Play 逐年提高：2024 起新应用需 ≥34，2025 起 ≥35 | 上架硬性要求 |
| OpenGL ES 3.1 直接写 | 仍可用；主流已转向 **Vulkan**、游戏引擎或 Compose Canvas | 技术栈上移 |

### 5.2 现代 Android 面试真正在考什么

原书是"入门书"，而它所在的目录叫"面试资料"，这个错位很关键。今天面试的高频区几乎都不在原书范围内：

| 方向 | 高频考点 |
| --- | --- |
| 语言 | Kotlin 协程（结构化并发、`suspend`、`Dispatchers`、`Flow`）、扩展函数、密封类 |
| 架构 | MVVM/MVI、`ViewModel` + `LiveData`/`StateFlow`、Repository、Hilt/Koin、模块化 |
| Jetpack | Lifecycle、Room、DataStore、WorkManager、Navigation、Compose |
| Framework 原理 | `ActivityThread`/`ActivityManagerService`、Binder 一次拷贝、View 绘制三大流程、`Choreographer` 与 VSYNC、RecyclerView 四级缓存 |
| 性能 | 内存泄漏（LeakCanary）、ANR 分析、启动优化、卡顿掉帧、包体积 |
| 新版本适配 | 分区存储、前台服务类型、`PendingIntent` 可变性、通知权限、后台限制 |
| 工程与安全 | R8/ProGuard、组件暴露、`WebView` 安全、Gradle 构建优化 |

原书能提供的**有效支撑**只有四大组件概念、AIDL 骨架、Handler 机制、SQLite 基础——都是"及格线认知"，现代教材或官方文档讲得更准更深。

## 六、关键代码/命令速查

### 6.1 四大组件声明（AndroidManifest.xml）

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android" package="com.example.demo">
    <uses-permission android:name="android.permission.INTERNET"/>
    <application android:label="Demo">
        <!-- Activity：入口 + 一个可被隐式 Intent 命中的 Activity -->
        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN"/>
                <category android:name="android.intent.category.LAUNCHER"/>
            </intent-filter>
        </activity>
        <activity android:name=".DetailActivity" android:launchMode="singleTop">
            <intent-filter>
                <!-- 隐式匹配三要素：Action + Category + Data -->
                <action android:name="android.intent.action.VIEW"/>
                <category android:name="android.intent.category.DEFAULT"/>
                <data android:scheme="demo" android:host="detail"/>
            </intent-filter>
        </activity>
        <service android:name=".MyService" android:exported="false"/>
        <receiver android:name=".MyReceiver" android:exported="false">   <!-- API 26 后隐式广播受限 -->
            <intent-filter><action android:name="com.example.demo.PING"/></intent-filter>
        </receiver>
        <provider android:name=".MyProvider" android:authorities="com.example.demo.provider"
                  android:exported="false"/>
    </application>
</manifest>
```

### 6.2 四大组件最小可用示例（原书 Java 写法）

```java
// 1) Activity 生命周期骨架
public class MainActivity extends Activity {
    @Override protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);              // 绑定布局
    }
    @Override protected void onSaveInstanceState(Bundle out) { // 保存瞬时状态
        super.onSaveInstanceState(out); out.putString("key", "value");
    }
    @Override protected void onPause() { super.onPause(); }     // 必须极快
}

// 2) Service：启动式 + 绑定式共用
public class MyService extends Service {
    public class LocalBinder extends Binder { MyService get() { return MyService.this; } }
    private final IBinder binder = new LocalBinder();
    @Override public int onStartCommand(Intent i, int f, int s) { return START_STICKY; } // 被杀后重建
    @Override public IBinder onBind(Intent i) { return binder; }                          // 绑定式入口
}

// 3) BroadcastReceiver：只做"通知"，不做"处理"
public class MyReceiver extends BroadcastReceiver {
    @Override public void onReceive(Context ctx, Intent intent) {
        // 约 10 秒生命线，禁止耗时；需要干活就转给 Service / WorkManager
    }
}

// 4) ContentProvider：UriMatcher + 标准 CRUD
public class MyProvider extends ContentProvider {
    private static final int USER = 1, USER_ID = 2;
    private static final UriMatcher MATCHER = new UriMatcher(UriMatcher.NO_MATCH);
    static {
        MATCHER.addURI("com.example.demo.provider", "user",   USER);
        MATCHER.addURI("com.example.demo.provider", "user/#", USER_ID);
    }
    @Override public boolean onCreate() { return true; }
    @Override public Cursor query(Uri uri, String[] p, String s, String[] a, String o) {
        switch (MATCHER.match(uri)) {          // 用 UriMatcher 分发不同 URI
            case USER: return null; case USER_ID: return null;
            default: throw new IllegalArgumentException("Unknown URI: " + uri);
        }
    }
    @Override public String getType(Uri uri) { return "vnd.android.cursor.dir/vnd.demo.user"; }
    @Override public Uri insert(Uri u, ContentValues v) { return null; }
    @Override public int update(Uri u, ContentValues v, String s, String[] a) { return 0; }
    @Override public int delete(Uri u, String s, String[] a) { return 0; }
}
```

### 6.3 现代 Kotlin 写法对照

```kotlin
// ---- UI 初始化 ----
// 原书：TextView tv = (TextView) findViewById(R.id.tv_title);   // 易空指针
// 现代：ViewBinding，编译期生成、类型安全
class MainActivity : AppCompatActivity() {
    private lateinit var binding: ActivityMainBinding
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityMainBinding.inflate(layoutInflater)
        setContentView(binding.root)
        binding.tvTitle.text = "Hello"
    }
}

// ---- 异步任务 ----
// 原书：new AsyncTask<Void,Void,String>() { doInBackground / onPostExecute }
// 现代：协程 + 生命周期感知作用域，随宿主销毁自动取消
class MainViewModel(private val repo: Repo) : ViewModel() {
    private val _uiState = MutableStateFlow<UiState>(UiState.Loading)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()
    fun load() = viewModelScope.launch {
        runCatching { withContext(Dispatchers.IO) { repo.fetch() } }
            .onSuccess { _uiState.value = UiState.Success(it) }
            .onFailure { _uiState.value = UiState.Error(it) }
    }
}
lifecycleScope.launch {          // 只在可见时收集，自动处理生命周期
    repeatOnLifecycle(Lifecycle.State.STARTED) { viewModel.uiState.collect { render(it) } }
}

// ---- 数据库 / 网络 / 存储 ----
// 原书：SQLiteOpenHelper 裸写 SQL → 现代：Room（编译期校验、支持 Flow）
@Entity(tableName = "user") data class UserEntity(@PrimaryKey val id: Long, val name: String)
@Dao interface UserDao {
    @Query("SELECT * FROM user") fun observeAll(): Flow<List<UserEntity>>
    @Insert(onConflict = OnConflictStrategy.REPLACE) suspend fun upsert(u: UserEntity)
}
// 原书：HttpURLConnection + SAX → 现代：Retrofit + OkHttp + kotlinx.serialization
interface Api { @GET("user/{id}") suspend fun user(@Path("id") id: Long): User }
// 原书：SharedPreferences.edit().putString(...).apply() → 现代：DataStore
val Context.dataStore by preferencesDataStore(name = "settings")
suspend fun save(ctx: Context, v: String) {
    ctx.dataStore.edit { it[stringPreferencesKey("token")] = v }
}
```

## 七、面试宝典

**Q1：Activity 的完整生命周期，每个回调该做什么？**
A：`onCreate` → `onStart` → `onResume` → `onPause` → `onStop` → `onDestroy`，从 `onStop` 返回先走 `onRestart` 再走 `onStart`。`onCreate` 做一次性初始化（`setContentView`、绑定 ViewModel、恢复 `savedInstanceState`）；`onStart` 界面可见但不可交互，适合注册"可见即可用"的监听；`onResume` 进入前台可交互，适合恢复动画、相机预览、传感器；`onPause` 失去焦点但仍可能可见（被半透明 Activity 覆盖），必须极快返回，只做轻量落盘；`onStop` 完全不可见，适合释放重量级资源；`onDestroy` 做最终清理、注销监听、取消订阅。核心原则：**成对的注册/注销放在对应生命周期回调里，且必须严格配对**（否则内存泄漏）。

**Q2：`onSaveInstanceState` 和 `onPause` 有什么关系？为什么数据要在这里保存？**
A：`onSaveInstanceState(Bundle)` 在 `onPause` 之后、`onStop` 之前（严格说是在系统可能回收该 Activity 之前）被调用，用于保存**瞬时 UI 状态**，如输入框内容、滚动位置。系统可能在其后直接杀进程而不调 `onDestroy`，所以持久化的最后机会是 `onStop` 之前，恢复入口是 `onCreate(Bundle)` 或 `onRestoreInstanceState`。它**不适合保存大对象或需持久化的数据**（Bundle 有大小限制，且只在配置变更/系统回收时有效），这类数据应落数据库或文件。

**Q3：`launchMode` 四种模式的区别与使用场景？**
A：`standard` 每次启动都新建实例；`singleTop` 若目标 Activity 已在**栈顶**则复用并回调 `onNewIntent`，否则新建，适合通知栏入口页、搜索结果页；`singleTask` 在整个任务栈中只保留一个实例，复用时把它之上的所有 Activity 弹出并回调 `onNewIntent`，适合应用主页；`singleInstance` 让该 Activity 独占一个任务栈，其他 Activity 不能进同一栈，适合来电界面、闹钟等需全局唯一的场景。注意复用实例时系统不再调 `onCreate`，参数必须从 `onNewIntent(Intent)` 重新读取（先 `setIntent(intent)`）。

**Q4：显式 Intent 和隐式 Intent 的区别？隐式 Intent 的匹配规则是什么？**
A：显式 Intent 通过 `Component`（类对象或 `ComponentName`）直接指定目标组件，用于应用内部跳转，匹配精确。隐式 Intent 只描述"想做什么"（`Action` + `Category` + `Data`/`Type`），由系统在 `PackageManager` 中筛选能响应的组件。匹配规则：**Action 必须匹配**（IntentFilter 中声明的任一 Action 与 Intent 的 Action 相同）、**Category 必须全部被 IntentFilter 包含**（Intent 可以没有 Category，但 IntentFilter 若要被隐式匹配通常须声明 `CATEGORY_DEFAULT`）、**Data 与 Type 必须同时匹配**（URI 的 scheme/host/path 与 MIME 类型都要对得上）。命中多个组件时弹选择器；`resolveActivity()` 可在启动前判断是否有匹配目标。

**Q5：Service 和 Thread 的区别？Service 里能直接做耗时操作吗？**
A：不能。`Service` 是 Android 的一个**组件**，运行在应用主线程，解决的是"没有界面但需长期存活、且被系统认可（不易被杀）"的问题；`Thread` 是 Java 的并发执行单元，解决"并行做事"的问题。二者正交：Service 与 Thread 都不是"后台线程"，所以在 Service 里直接写网络请求照样 ANR，正确做法是在 Service 内部再开线程/协程，或用 `WorkManager`。面试里"Service 是后台线程"是典型错误认知。

**Q6：启动式 Service 和绑定式 Service 的生命周期区别？**
A：启动式：`startService()` 触发 `onCreate`（首次）→ `onStartCommand`，之后每次 `startService` 只回调 `onStartCommand`；`stopService()`/`stopSelf()` 触发 `onDestroy`；调用方销毁后 Service 仍存活。绑定式：`bindService()` 触发 `onCreate` → `onBind` 返回 `IBinder`；客户端通过 `ServiceConnection.onServiceConnected` 拿到 Binder；所有客户端解绑后系统自动销毁并回调 `onUnbind`（返回 true 表示希望后续重新绑定时收到 `onRebind`）→ `onDestroy`。二者可混用：既 `startService` 又 `bindService` 时，必须同时 `stopService` 且全部解绑才会销毁。

**Q7：为什么 `onReceive` 里不能做耗时操作？如何替代？**
A：`BroadcastReceiver.onReceive` 运行在主线程，系统给它约 10 秒硬性窗口，超时报 ANR；且动态注册的 Receiver 在 `onReceive` 返回后即被认为不再活跃，异步回调里再操作 Context 可能失效。替代方案：把真正的处理交给 `WorkManager`（推荐，可约束网络/电量、保证执行）、`JobScheduler`，或前台 Service（用户可见的长任务）。若确实需要更长时间，可在 `onReceive` 里用 `goAsync()` 拿 `PendingResult` 并在后台线程完成后调 `finish()`，但窗口仍有限，不是常规手段。

**Q8：`ContentProvider` 的作用与实现要点？**
A：它是 Android 唯一为跨应用数据共享设计的组件，底层通过 Binder 通信（本应用内也走 ContentResolver 统一接口）。实现要点：Manifest 中声明 `android:authorities`（全局唯一，通常用包名前缀）；用 `UriMatcher` 把 URI 映射到不同操作（如 `content://authority/user` 与 `.../user/#`）；实现 `query/insert/update/delete/getType/onCreate` 六个方法；`getType()` 返回 MIME 类型（`vnd.android.cursor.dir/...` 或 `vnd.android.cursor.item/...`）供系统与其他应用判断数据类型；通过 `android:permission` 或 `exported=false` 控制暴露面。现代开发中应用内数据一般用 Room，ContentProvider 主要用于 FileProvider（安全共享文件 URI）与真正的跨应用共享。

**Q9：Handler 机制的原理？为什么子线程不能直接更新 UI？**
A：四件套：`Looper`（每线程一个，通过 `ThreadLocal` 持有，`Looper.loop()` 是死循环）、`MessageQueue`（单链表实现）、`Message`、`Handler`。流程是 `sendMessage()` → `MessageQueue.enqueueMessage()` → `loop()` 中 `MessageQueue.next()` 取出 → `msg.target.dispatchMessage(msg)` → `handleMessage()`。子线程不能直接更新 UI 有两层原因：一是 View 体系不是线程安全的，并发修改会导致不可预期的绘制错误；二是 `ViewRootImpl.checkThread()` 会校验当前线程必须是创建 View 树的线程（主线程），否则抛 `CalledFromWrongThreadException`。跨线程更新必须把 UI 操作经 Handler 投递回主线程（`runOnUiThread`、`View.post` 的本质都是这个）。

**Q10：`AsyncTask` 为什么被废弃？现代替代方案是什么？**
A：三个硬伤。① **不是生命周期感知**：作为非静态内部类会隐式持有 Activity 引用，而 `doInBackground` 执行期间 Activity 可能已销毁（旋转重建），导致内存泄漏；`onPostExecute` 打回已销毁的 Activity 会崩溃或静默失效。② **行为不一致**：`execute()` 是串行执行的（`SERIAL_EXECUTOR`），`executeOnExecutor()` 才并行，很多人误以为它并行。③ **异常与取消语义薄弱**：`onCancelled` 与 `onPostExecute` 的竞争条件难以推理。它在 **Android 11 (API 30) 被正式废弃**。现代替代：短期并发用 **Kotlin 协程**（`viewModelScope`/`lifecycleScope`，宿主销毁时自动取消，天然生命周期安全）；需保证执行的后台任务（上传、同步）用 **WorkManager**；纯 CPU 密集任务用 `ExecutorService`。

**Q11：`ListView` 为什么要用 `convertView` + `ViewHolder`？RecyclerView 好在哪？**
A：`ListView.getView()` 会被反复调用，不复用 `convertView` 则每次滚动都 inflate 新视图，GC 压力大、卡顿；`convertView` 是系统回收的"离屏视图"，复用它只改写内容即可。`ViewHolder` 解决复用时的另一个问题：`findViewById` 是遍历视图树的 O(n) 操作，把它缓存进 `convertView.setTag()` 可避免重复查找。`RecyclerView` 在此之上更彻底：① 强制 `ViewHolder` 模式；② **四级缓存**（`mAttachedScrap`、`mCachedViews`、`ViewCacheExtension`、`RecycledViewPool`）比 ListView 的两级更细；③ `LayoutManager` 自由切换布局；④ 内置 `ItemAnimator` 增删动画；⑤ `ItemDecoration` 解耦分割线；⑥ `DiffUtil`/`ListAdapter` 局部刷新而非 `notifyDataSetChanged` 全量刷新。所以它是 ListView 的全面替代。

**Q12：SharedPreferences、文件、SQLite、ContentProvider 该怎么选？**
A：两条决策问题。第一问"数据是否结构化"：只有少量简单键值对（登录态、开关、配置）用 `SharedPreferences`（今天推荐 `DataStore`）；需按条件查询、有表结构和关联关系用 `SQLite`（今天推荐 `Room`）。第二问"是否跨应用共享"：要在应用间共享（系统通讯录、媒体库）必须用 `ContentProvider`；只在应用内则不需要。文件存储用于二进制内容（图片、音视频、下载文件）或纯文本日志，注意 Android 10 起的分区存储限制，不能再用 `File` 直接读写外部存储任意路径。此外要考虑数据量与并发写入：`SharedPreferences` 有全量加载到内存的开销且不支持多进程（`MODE_MULTI_PROCESS` 已废弃），大量或多进程数据应用 SQLite/DataStore。

## 八、篇幅评估与去留建议

| 维度 | 评估 |
| --- | --- |
| 原文件 | 733 页扫描 PDF，143 MB，无文本层；712 条书签标题全是页码数字，**等于没有目录** |
| 正文实量 | 5 篇 23 章，1342 千字 |
| 内容密度 | **低**。"入门到精通"系列的通病是面铺得极广（从 OpenGL ES 到蓝牙到 PhoneGap），但每章都停留在 API 罗列 + 一个示例的深度 |
| 时效性 | **极低**：Eclipse + ADT（2015 年即被 Android Studio 取代）、Java、`AsyncTask`（API 30 废弃）、`ListView` 主导、Google Now / Android Wear（产品已更名）、PhoneGap |
| 面试相关性 | **很低**。面试考的是 Framework 原理、性能优化、协程/Jetpack、新版本适配，本书全部不覆盖 |

**明确判断：建议删除，且这是三份中最应删除的一份。** 这是三者中"书名与目录用途"错位最严重的一份：它是一本 **2016 年的零基础入门书**，被放在 2026 年的"面试资料"目录里，两个前提都已不成立。具体理由：
- **照着学是负收益**。书里让你装 Eclipse + ADT、用 `AsyncTask` 写异步、用 Apache `HttpClient` 发请求、用 `AbsListView` 做列表——其中 `HttpClient` 在书出版时其实已从 bootclasspath 移除，其余在今天等于"教你写一个跑不起来或一上架就被限制的项目"。踩坑成本远高于收益。
- **它无法承担检索职能**。143 MB 图片、不可搜索、不可复制，而 PDF 自带的 712 条书签是"1、2、3…"页码，连章节目录都点不出来。想查一个 API，用它的成本是打开浏览器搜索的几十倍。
- **它的知识已被完全覆盖**。四大组件、Handler、SQLite、AIDL、列表复用这些概念，本 md 已用对照表 + 代码速查覆盖，并标注了每条的现代替代方案。

**唯一可考虑的例外**：第 21–23 章三个实战项目（象棋游戏、音乐播放器、网络流量防火墙）的**项目组织思路**尚有参考价值——但也仅限于"看看一个完整工程该分几个类"，而非代码本身。若想留点纪念，可把这三章页范围单独导出成小 PDF，再删原文件。

**替代推荐**：面试冲刺看《Android 开发艺术探索》（任玉刚，讲 Framework 与性能）；系统入门看《第一行代码（第 3 版）》（Kotlin + AndroidX）；日常查证用官方 Android Developer 文档与 "Now in Android" 示例工程。

---

## 面试追问补充：Android 基础到进阶

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：Android 基础到进阶 的核心抽象是什么，边界在哪里？**  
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
- 结合本章已有内容补充：生命周期、资源、并发、网络与工程实践。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

