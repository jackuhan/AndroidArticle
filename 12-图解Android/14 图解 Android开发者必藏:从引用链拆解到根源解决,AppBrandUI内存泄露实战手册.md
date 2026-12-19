# Android开发者必藏：从引用链拆解到根源解决，AppBrandUI内存泄露实战手册

> 原文链接：https://mp.weixin.qq.com/s/Z0EA4VUJ2hnQW8PJytD6Eg
> 公众号：图解Android开发
> 发布时间：2025-11-18

---

Android平台的内存泄露是开发中高频出现的性能问题，其核心危害在于长生命周期对象不当持有短生命周期组件（如Activity、Fragment），导致组件无法被GC回收，进而引发内存占用膨胀、应用卡顿甚至OOM崩溃，本文聚焦三个典型的AppBrandUI（小程序核心UI组件）内存泄露案例，覆盖单例、WebView、对象池、线程、观察者模式等开发中常见的泄露场景，每个案例均从引用链拆解入手，精准定位泄露根源，再针对性给出可落地的解决方案，通过对这些真实场景的深度剖析，为开发者提供一套“定位-分析-解决”的内存泄露排查思路，助力规避同类问题，提升应用稳定性。

**知识点汇总：**

![图片](assets/14-android-kaifazhebicang-congyinyonglianchaijied/01-100000911.png)

**一、单例+WebView+原生全局变量联动导致AppBrandUI内存泄露分析**

```apache
com.tencent.mobileqq.mini.appbrand.ui.AppBrandUI
com.tencent.qqmini.miniapp.widget.InnerWebView -> g
com.tencent.qqmini.miniapp.core.page.NativeViewContainer -> innerWebView
android.view.View[] -> 1
com.tencent.qqmini.miniapp.core.page.PageWebview -> mChildren
com.tencent.tbs.core.webkit.tencent.TencentWebViewProxy$InnerWebView -> mParent
com.tencent.smtt.embeddedwidget.WebViewEmbeddedWidgetSet -> mWebView
java.util.HashMap -> instance @1877335560 of java.lang.Integer
com.tencent.smtt.embeddedwidget.EmbeddedWidgetManager -> mEmbeddedWidgetSets
com.tencent.smtt.embeddedwidget.EmbeddedWidgetManager -> sInstance
java.lang.Object[] -> 3376
com.tencent.smtt.export.external.DexLoader$TbsCorePrivateClassLoader -> runtimeInternalObjects
Global variable in native code
```

一、引用链分析（核心逻辑）

从泄露链来看，短生命周期的AppBrandUI（推测为Activity/Fragment等UI组件）被长生命周期的全局对象持有，导致无法回收，具体链路拆解如下。

起点（短生命周期）：com.tencent.mobileqq.mini.appbrand.ui.AppBrandUI，这是泄露的核心对象（UI组件），正常情况下在页面关闭后应被销毁回收。

中间引用链：AppBrandUI → InnerWebView（通过字段g持有） → NativeViewContainer（通过innerWebView持有） → View\[\]（数组第1位元素） → PageWebview（通过mChildren持有） → TencentWebViewProxy$InnerWebView（通过mParent持有） → WebViewEmbeddedWidgetSet（通过mWebView持有） → HashMap（存储WebViewEmbeddedWidgetSet的容器） → EmbeddedWidgetManager（通过mEmbeddedWidgetSets持有HashMap）。

终点（长生命周期）：EmbeddedWidgetManager的单例sInstance → 被DexLoader$TbsCorePrivateClassLoader的runtimeInternalObjects数组持有 → 最终被原生代码的全局变量持有，单例sInstance和原生全局变量是长生命周期对象（伴随应用进程存在），它们通过上述链路过长持有AppBrandUI，导致其无法被GC回收，造成内存泄露。

二、泄露根源定位

单例持有短生命周期对象：EmbeddedWidgetManager是单例（sInstance），其mEmbeddedWidgetSets（HashMap）持有WebViewEmbeddedWidgetSet，而WebViewEmbeddedWidgetSet又通过mWebView持有TencentWebViewProxy$InnerWebView，最终追溯到AppBrandUI，单例的生命周期远长于AppBrandUI，导致引用无法释放。

WebView相关对象未正确销毁：InnerWebView/TencentWebViewProxy$InnerWebView等WebView衍生类通常持有Context（可能是AppBrandUI的Context），且内部有线程、回调等资源，若未主动销毁，会成为泄露的“锚点”。

原生全局变量的强引用：最终链路指向“原生代码的全局变量”，说明可能存在JNI层未释放的引用（如jobject未调用DeleteLocalRef或DeleteGlobalRef），导致Java层对象被长期持有。

三、解决方案

针对上述根源，需从“切断长生命周期引用”“释放WebView资源”“清理原生引用”三个维度解决。

清理单例中对WebView相关对象的持有：目标：在AppBrandUI销毁时，从EmbeddedWidgetManager的mEmbeddedWidgetSets中移除对应的WebViewEmbeddedWidgetSet，打破引用链。

具体操作：

操作一：在AppBrandUI的onDestroy（或对应生命周期销毁方法）中，调用EmbeddedWidgetManager的“移除WidgetSet”方法（若有），传入当前页面关联的WebViewEmbeddedWidgetSet标识（如HashMap的key），若EmbeddedWidgetManager无现成移除方法，需修改其源码，新增removeEmbeddedWidgetSet(String key)方法，在内部从mEmbeddedWidgetSets（HashMap）中移除对应条目，并置空引用（避免残留）。

操作二：彻底销毁WebView，释放Context引用，WebView是泄露高发区，需确保在AppBrandUI销毁时完全释放其资源，避免持有Context，标准销毁步骤（在AppBrandUI.onDestroy中执行）。

```java
  // 1. 移除WebView的父容器（避免父布局持有引用）
  ViewParent parent = innerWebView.getParent();
  if (parent != null) {
      ((ViewGroup) parent).removeView(innerWebView);
  }

  // 2. 停止加载、清除历史和缓存
  innerWebView.stopLoading();
  innerWebView.clearHistory();
  innerWebView.clearCache(true);

  // 3. 移除所有回调（避免JS接口或内部回调持有引用）
  innerWebView.removeAllViews();
  innerWebView.setWebChromeClient(null);
  innerWebView.setWebViewClient(null);
  innerWebView.setJavaScriptInterface(null);

  // 4. 最终销毁
  innerWebView.destroy();
  innerWebView = null; // 置空引用，方便GC
```

注意：若InnerWebView或TencentWebViewProxy$InnerWebView有自定义逻辑（如内部线程），需额外停止线程并置空相关成员变量。

步骤三：清理原生代码的全局引用

若泄露链最终指向“原生代码的全局变量”，需检查JNI层代码：

排查JNI引用：检查是否存在未释放的jobject全局引用（NewGlobalRef创建后需用DeleteGlobalRef释放），避免在原生全局变量中存储Java层对象（如WebView、Context相关引用），若必须存储，需在Java层对象销毁时主动调用JNI方法释放原生引用。

工具辅助：使用Android Studio Profiler的“Native Memory”追踪原生内存分配，或通过adb shell dumpsys meminfo <包名>查看是否有异常的全局引用残留。

步骤四：弱引用优化（辅助方案）

若业务上无法立即移除单例对WebView的持有，可临时用弱引用（WeakReference）弱化引用关系：将WebViewEmbeddedWidgetSet在HashMap中的存储改为WeakReference<WebViewEmbeddedWidgetSet>，当WebViewEmbeddedWidgetSet及其关联的AppBrandUI被销毁时，弱引用不会阻止GC回收。

注意：需配合清理逻辑，定期移除HashMap中已被回收的弱引用条目（避免内存碎片）。

案例总结：

该泄露的核心是“单例+WebView+原生全局变量”形成的长生命周期引用链持有短生命周期的AppBrandUI，解决时需：

1、主动清理单例中对页面相关对象的引用。

2、严格按标准流程销毁WebView，释放Context。

3、排查并释放原生代码的全局引用。

通过这三步可切断泄露链，确保AppBrandUI在销毁后能被正常回收。

**二、播放器对象池长期持有Context引发AppBrandUI内存泄露问题解析**

```apache
com.tencent.mobileqq.mini.appbrand.ui.AppBrandUI
com.tencent.qqmini.sdk.launcher.widget.VideoGestureRelativeLayout -> mContext
com.tencent.superplayer.view.SPlayerVideoView -> mParent
com.tencent.superplayer.player.SuperPlayerMgr -> mVideoView
java.util.concurrent.ConcurrentHashMap -> "125507751-212257267"
com.tencent.superplayer.player.SuperPlayerPool -> mPoolMap
com.tencent.superplayer.api.SuperPlayerSDKMgr -> sPlayerRunningPool
java.lang.Object[] -> 2024
dalvik.system.PathClassLoader -> runtimeInternalObjects
Global variable in native code
```

一、引用链分析（核心逻辑）

泄露的核心是短生命周期的AppBrandUI（推测为Activity/Fragment等UI组件）被长生命周期的全局引用链持续持有，导致无法被GC回收\*\*，具体链路拆解如下：

起点（短生命周期）：com.tencent.mobileqq.mini.appbrand.ui.AppBrandUI，这是泄露的核心对象（UI组件），正常情况下在页面关闭后应被销毁回收。

中间引用链：AppBrandUI → VideoGestureRelativeLayout（通过mContext持有，推测mContext指向AppBrandUI的Context） → SPlayerVideoView（通过mParent持有VideoGestureRelativeLayout） → SuperPlayerMgr（通过mVideoView持有SPlayerVideoView） → ConcurrentHashMap（以键"125507751-212257267"存储SuperPlayerMgr） → SuperPlayerPool（通过mPoolMap持有上述HashMap） → SuperPlayerSDKMgr（通过静态成员sPlayerRunningPool持有SuperPlayerPool）。

终点（长生命周期）：SuperPlayerSDKMgr的静态成员 → 被PathClassLoader的runtimeInternalObjects数组持有 → 最终被原生代码的全局变量持有。

静态成员（sPlayerRunningPool）和原生全局变量是长生命周期对象（伴随应用进程存在），它们通过上述链路过长持有AppBrandUI，导致其无法回收。

二、泄露根源定位

Context被长生命周期对象持有：VideoGestureRelativeLayout的mContext持有AppBrandUI的Context（Activity Context），由于VideoGestureRelativeLayout被SPlayerVideoView的mParent持有，而SPlayerVideoView又被播放器管理类（SuperPlayerMgr）持有，最终进入全局对象池（SuperPlayerPool），导致AppBrandUI的Context被长期持有（Activity Context的生命周期应与页面一致，却被进程级对象持有）。

播放器对象池未及时清理：SuperPlayerPool的mPoolMap（ConcurrentHashMap）用于缓存SuperPlayerMgr实例（可能是为了复用播放器），但未在AppBrandUI销毁时移除对应的缓存实例，导致缓存的SuperPlayerMgr及其关联的View、Context被长期保留。

静态成员延长引用生命周期：SuperPlayerSDKMgr的sPlayerRunningPool是静态成员，持有SuperPlayerPool，而静态成员的生命周期与应用进程一致，进一步强化了对短生命周期对象的持有。

原生全局变量的强引用：最终链路指向“原生代码的全局变量”，可能存在JNI层未释放的引用（如播放器原生组件持有Java层对象的全局引用），导致Java层的AppBrandUI相关对象无法被回收。

三、解决方案

针对上述根源，需从“切断对象池引用”“释放播放器资源”“清理Context持有”“解除原生引用”四个维度解决：

方案一：及时清理播放器对象池中的缓存实例

目标：在AppBrandUI销毁时，从SuperPlayerPool的mPoolMap中移除当前页面关联的SuperPlayerMgr，打破长生命周期引用链。

具体操作：

在AppBrandUI的onDestroy（或对应生命周期销毁方法）中，获取当前页面使用的SuperPlayerMgr的唯一标识（即ConcurrentHashMap中的键"125507751-212257267"，需业务层提供获取方式）。

调用SuperPlayerPool的“移除缓存”方法（若有），传入上述标识，从mPoolMap中删除对应的SuperPlayerMgr条目。

若SuperPlayerPool无现成移除方法，需修改其源码，新增removePlayerMgr(String key)方法，内部执行mPoolMap.remove(key)，并确保移除后相关对象（SuperPlayerMgr、SPlayerVideoView等）的引用被置空。

方案二：彻底释放播放器及关联View的资源

播放器（SPlayerVideoView）和容器（VideoGestureRelativeLayout）是持有Context的关键节点，需在页面销毁时彻底释放。

标准释放步骤（在AppBrandUI.onDestroy中执行）：

```java
  // 1. 获取当前页面的SuperPlayerMgr实例（需业务层提供获取方式）
  SuperPlayerMgr playerMgr = SuperPlayerPool.getInstance().getPoolMap().get("125507751-212257267");
  if (playerMgr != null) {
      SPlayerVideoView videoView = playerMgr.getmVideoView();
      if (videoView != null) {
          // 2. 释放SPlayerVideoView的父容器引用
          VideoGestureRelativeLayout gestureLayout = (VideoGestureRelativeLayout) videoView.getmParent();
          if (gestureLayout != null) {
              // 移除父布局关联，避免布局持有View
              ViewParent parent = gestureLayout.getParent();
              if (parent instanceof ViewGroup) {
                  ((ViewGroup) parent).removeView(gestureLayout);
              }
              // 置空mContext（若允许修改源码）
              gestureLayout.setmContext(null); // 需为VideoGestureRelativeLayout新增setter方法
          }
          // 3. 停止播放器并释放资源
          videoView.stop(); // 停止播放
          videoView.release(); // 释放播放器内核资源
          videoView.setmParent(null); // 解除mParent引用
          playerMgr.setmVideoView(null); // 解除SuperPlayerMgr对VideoView的持有
      }
      // 4. 从对象池移除SuperPlayerMgr
      SuperPlayerPool.getInstance().removePlayerMgr("125507751-212257267");
  }
```

方案三：避免View持有Activity Context的长期引用

VideoGestureRelativeLayout的mContext若持有AppBrandUI（Activity）的Context，需确保在View不再使用时释放该引用：

修改VideoGestureRelativeLayout：

若mContext仅用于UI操作（如Inflate布局），可考虑在初始化时使用ApplicationContext（需注意：ApplicationContext不能用于显示Dialog、Toast等依赖Activity的操作，需评估业务场景），若必须使用Activity Context，需在View被销毁时（如onDetachedFromWindow）主动将mContext置空：

```typescript
@Override
protected void onDetachedFromWindow() {
    super.onDetachedFromWindow();
    this.mContext = null; // 解除对Activity Context的持有
}
```

方案四：清理原生代码的全局引用

若泄露链最终指向“原生代码的全局变量”，需排查播放器原生层（如JNI接口、原生播放器内核）的引用管理。

**检查JNI全局引用：**

1、排查是否通过NewGlobalRef创建了Java层对象（如SPlayerVideoView、AppBrandUI的Context）的全局引用，且未在对应Java对象销毁时调用DeleteGlobalRef释放。

2、新增原生方法（如releaseNativeReferences()），在Java层AppBrandUI销毁时调用，主动释放原生全局引用。

**监控原生内存：**使用Android Studio Profiler的“Native Memory”追踪原生内存分配，或通过ndk-stack分析是否有异常的引用残留。

方案五：优化对象池的缓存策略（长期方案）

SuperPlayerPool的缓存逻辑可能存在“只存不取”的问题，需优化缓存策略。

设置缓存过期时间：为mPoolMap中的条目添加时间戳，定期（如通过定时任务）清理超过阈值（如5分钟未使用）的SuperPlayerMgr实例。

限制缓存数量：当mPoolMap的大小超过上限（如10个）时，按LRU（最近最少使用）策略移除旧实例，避免缓存膨胀。

**案例总结：**

该泄露的核心是“播放器对象池（长生命周期）通过多级引用持有了AppBrandUI的Context（短生命周期）”，解决时需：

1、在页面销毁时主动从对象池中移除关联的播放器实例。

2、彻底释放播放器及关联View的资源，解除Context引用。

3、优化对象池缓存策略，避免无限制持有。

4、清理原生层的全局引用。

通过以上步骤可切断长生命周期引用链，确保AppBrandUI在销毁后能被正常回收。

**三、线程+观察者模式+内部类引用链导致AppBrandUI内存泄露排查**

```kotlin
com.tencent.mobileqq.mini.appbrand.ui.AppBrandUI
com.tencent.qqmini.sdk.widget.media.IVideoPlayerUIImpl -> mContext
com.tencent.qqmini.sdk.widget.media.MiniAppVideoController -> ui
com.tencent.qqmini.sdk.widget.media.MiniAppVideoController$14 -> this$0
java.lang.Object[] -> 0
java.util.Vector -> elementData
com.tencent.qqmini.sdk.core.manager.ObserverManager -> obs
java.util.HashMap -> class com.tencent.qqmini.sdk.core.manager.ObserverManager
com.tencent.qqmini.miniapp.core.AppBrandRuntime -> mManagerMap
com.tencent.qqmini.miniapp.plugin.VideoEmbeddedWidgetClient -> mMiniAppContext
android.os.Handler -> mCallback
com.tencent.qqmini.miniapp.util.TextureRender.VideoTextureRenderer -> mHandler
com.tencent.thread.monitor.plugin.proxy.BaseThread -> target
Thread object
```

一、引用链分析（核心逻辑）

泄露的核心是短生命周期的AppBrandUI（推测为Activity/Fragment等UI组件）被长生命周期的线程及全局对象链持续持有，导致无法被GC回收，具体链路拆解如下：

**起点（短生命周期）：**com.tencent.mobileqq.mini.appbrand.ui.AppBrandUI，这是泄露的核心对象（UI组件），正常情况下在页面关闭后应被销毁回收。

**中间引用链：**AppBrandUI → IVideoPlayerUIImpl（通过mContext持有，推测mContext指向AppBrandUI的Context） → MiniAppVideoController（通过ui字段持有IVideoPlayerUIImpl） → MiniAppVideoController$14（匿名内部类，通过this$0持有外部类MiniAppVideoController） → Object\[\]（数组第0位元素） → Vector（通过elementData数组持有上述内部类实例） → ObserverManager（通过obs字段持有Vector） → HashMap（以ObserverManager.class为key存储ObserverManager） → AppBrandRuntime（通过mManagerMap持有上述HashMap） → VideoEmbeddedWidgetClient（通过mMiniAppContext持有AppBrandRuntime） → Handler（通过mCallback持有VideoEmbeddedWidgetClient） → VideoTextureRenderer（通过mHandler持有Handler） → BaseThread（通过target持有VideoTextureRenderer）。

**终点（长生命周期）：**BaseThread最终指向一个Thread对象（线程实例），线程的生命周期通常与应用进程一致（若未主动终止，会长期存活），因此通过上述链路过长持有AppBrandUI，导致其无法回收。

二、泄露根源定位

**内部类持有外部类的强引用：**MiniAppVideoController$14是MiniAppVideoController的匿名内部类，默认会持有外部类MiniAppVideoController的强引用，而MiniAppVideoController通过ui持有IVideoPlayerUIImpl，后者通过mContext持有AppBrandUI的Context，形成“内部类→外部类→UI组件”的强引用链。

**观察者未及时移除：**ObserverManager的obs字段（Vector）用于存储观察者（此处为MiniAppVideoController$14实例），若AppBrandUI销毁时未从Vector中移除该观察者，Vector会持续持有内部类实例，进而保留整条引用链。

**Handler与线程的长期持有：**VideoTextureRenderer的mHandler（Handler）通过mCallback持有VideoEmbeddedWidgetClient，而Handler又被BaseThread的target持有，最终关联到Thread对象，线程若未正确终止（如后台线程长期运行），会导致Handler及关联的VideoEmbeddedWidgetClient、AppBrandRuntime等对象无法释放，间接持有AppBrandUI。

**全局管理器的引用残留：**AppBrandRuntime的mManagerMap（HashMap）用于存储ObserverManager等管理器，若AppBrandRuntime的生命周期长于AppBrandUI（如作为小程序运行时环境长期存在），且未在AppBrandUI销毁时清理mManagerMap中的ObserverManager，会导致引用链持续存在。

三、解决方案

针对上述根源，需从“移除观察者”“解除内部类强引用”“终止线程与清理Handler”“清理全局管理器”四个维度切断引用链：

**方案一：及时移除观察者，清理Vector中的引用**

目标：在AppBrandUI销毁时，从ObserverManager的obs（Vector）中移除MiniAppVideoController$14实例，打破“观察者→外部类→UI组件”的引用链，具体操作如下。

1、在MiniAppVideoController中，当AppBrandUI销毁（或视频控制器不再使用）时，调用ObserverManager的“移除观察者”方法（若有），传入MiniAppVideoController$14实例。

2、若ObserverManager无现成移除方法，需修改其源码，新增removeObserver(Object observer)方法，内部从obs（Vector）中移除该观察者：

```typescript
public class ObserverManager {
    private Vector obs = new Vector();

    public void removeObserver(Object observer) {
        if (observer != null) {
            obs.remove(observer); // 从Vector中移除观察者
        }
    }
}
```

在AppBrandUI.onDestroy中触发移除逻辑：

```typescript
@Override
protected void onDestroy() {
    super.onDestroy();
    // 获取当前页面的MiniAppVideoController实例
    MiniAppVideoController videoController = getVideoController();
    if (videoController != null) {
         // 移除其内部类观察者（需VideoController提供获取该观察者的方法）
         Object observer = videoController.getObserver();
         ObserverManager.getInstance().removeObserver(observer);
      }
   }
```

**方案二：弱化内部类对外部类的引用（解决内部类持有问题）**

MiniAppVideoController$14作为内部类持有外部类的强引用是关键节点，需通过“静态内部类+弱引用”优化。

修改MiniAppVideoController$14为静态内部类：静态内部类默认不持有外部类的引用，需手动通过弱引用关联外部类：

```java
public class MiniAppVideoController {
    // 将匿名内部类改为静态内部类，并通过弱引用持有外部类
    private static class MyObserver implements SomeObserverInterface {
    private WeakReference<MiniAppVideoController> outerRef;

    public MyObserver(MiniAppVideoController outer) {
          this.outerRef = new WeakReference<>(outer);
    }

    @Override
    public void onEvent() {
        MiniAppVideoController outer = outerRef.get();
        if (outer != null) {
            // 仅在外部类未被回收时执行逻辑
            outer.handleEvent();
         }
     }
}
    // 初始化观察者时使用静态内部类
    public MiniAppVideoController() {
      MyObserver observer = new MyObserver(this);
      ObserverManager.getInstance().addObserver(observer);
  }
  }
```

这样，内部类MyObserver仅通过弱引用持有MiniAppVideoController，不会阻止外部类及关联的AppBrandUI被回收。

**方案三：终止线程并清理Handler，切断长生命周期引用**

Thread对象的长期存活是引用链的终点，需确保线程在AppBrandUI销毁时终止，并清理Handler的引用。

**终止BaseThread线程：**在AppBrandUI.onDestroy中，获取关联的BaseThread实例，调用interrupt()（若线程内部有中断处理逻辑）或通过标志位终止线程：

```cpp
// 假设VideoTextureRenderer提供获取线程的方法
VideoTextureRenderer renderer = getVideoTextureRenderer();
if (renderer != null) {
    BaseThread thread = renderer.getBaseThread();
    if (thread != null && thread.isAlive()) {
        thread.interrupt(); // 中断线程（需线程内部响应中断）
        // 或设置终止标志位（线程内部循环需检查该标志）
        thread.setRunning(false);
    }
}
```

**清理Handler的回调与消息：**Handler若持有VideoEmbeddedWidgetClient的引用，需在销毁时移除所有回调和未处理消息：

```java
VideoTextureRenderer renderer = getVideoTextureRenderer();
if (renderer != null) {
    Handler handler = renderer.getmHandler();
    if (handler != null) {
        handler.removeCallbacksAndMessages(null); // 移除所有回调和消息
        renderer.setmHandler(null); // 置空Handler引用
    }
}
```

**方案四：清理AppBrandRuntime的mManagerMap，释放管理器引用**

AppBrandRuntime的mManagerMap若长期持有ObserverManager，需在AppBrandUI销毁时（或小程序退出时）清理对应条目。

**在AppBrandRuntime中新增清理方法：**

```typescript
public class AppBrandRuntime {
    private HashMap<Class<?>, Object> mManagerMap = new HashMap<>();

    public void removeManager(Class<?> managerClass) {
        mManagerMap.remove(managerClass); // 移除ObserverManager
    }
}
```

**在AppBrandUI销毁时调用清理：**

```typescript
@Override
protected void onDestroy() {
    super.onDestroy();
    // 获取当前小程序的AppBrandRuntime实例
    AppBrandRuntime runtime = getAppBrandRuntime();
    if (runtime != null) {
        runtime.removeManager(ObserverManager.class); // 移除ObserverManager
    }
}
```

**方案五：释放IVideoPlayerUIImpl的mContext引用**

IVideoPlayerUIImpl的mContext持有AppBrandUI的Context，需在不再使用时主动释放。

**在IVideoPlayerUIImpl中新增释放方法：**

```cs
public class IVideoPlayerUIImpl {
    private Context mContext;

    public void release() {
        this.mContext = null; // 置空Context引用
    }
}
```

**在MiniAppVideoController销毁时调用：**

```cs
public class MiniAppVideoController {
    private IVideoPlayerUIImpl ui;

    public void destroy() {
        if (ui != null) {
            ui.release(); // 释放Context
            ui = null;
        }
    }
}
```

**最终在AppBrandUI.onDestroy中触发：**

```typescript
@Override
protected void onDestroy() {
    super.onDestroy();
    MiniAppVideoController videoController = getVideoController();
    if (videoController != null) {
        videoController.destroy();
    }
}
```

**案例总结：**

该泄露的核心是“匿名内部类持有外部类引用+观察者未移除+线程长期存活”共同导致的长生命周期引用链，解决时需：

1、及时从ObserverManager中移除观察者，切断回调引用。

2、将内部类改为静态并使用弱引用，避免强引用外部类。

3、终止关联线程并清理Handler，消除长生命周期持有者。

4、清理AppBrandRuntime的管理器缓存，释放全局引用。

5、主动释放IVideoPlayerUIImpl的Context引用。

通过以上步骤可彻底切断引用链，确保AppBrandUI在销毁后能被正常回收。

**四、Android内存泄露分析总结**

本文通过三个AppBrandUI内存泄露案例的拆解，揭示了Android开发中内存泄露的核心共性，长生命周期对象（单例、对象池、线程等）通过多级引用链，不当持有短生命周期UI组件或其Context，最终导致组件无法回收。

案例一暴露了单例、WebView资源未释放与原生全局引用叠加的泄露风险，解决方案核心是切断单例持有、规范WebView销毁流程，案例二指向播放器对象池“只存不取”的缓存缺陷，关键在于页面销毁时主动清理对象池缓存、释放Context引用，案例三则凸显了内部类强引用、观察者未移除及线程未终止的叠加危害，优化方向集中在弱化内部类引用、及时移除观察者、终止后台线程。

综合来看，规避内存泄露需遵循三大核心原则：一是明确对象生命周期边界，避免长生命周期对象持有短周期组件，二是规范资源释放流程，在组件销毁时主动清理引用、终止线程、移除观察者，三是合理使用弱引用、设置缓存过期策略等技术手段，弱化不必要的强引用关系，掌握这些原则并结合案例中的排查思路，可有效降低内存泄露发生概率，保障应用长期稳定运行。
