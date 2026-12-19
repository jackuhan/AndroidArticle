原文地址：http://mp.weixin.qq.com/s?__biz=MzU0NTkxOTM2MQ==&mid=2247485055&idx=1&sn=2d1e2fd581cfca72a0e1383784ac60c1&chksm=fb64de91cc135787f52d7a5899f89144799a5707926a2af2b2322c367b0d6cc1ac8beb85cfd5

# Android源码通关录29：SystemUI 与 Framework 系统服务

公众号：Android镇魔司 | 作者：阿杰m | 发布时间：2026-11-30 10:12

![封面图](Android源码通关录29：SystemUI_与_Framework_系统服务_img_05.jpg)

应用调用 notify() 没有报错，通知却可能没有出现在眼前；出现在通知栏里，也可能既不响也不振。**通知被系统接收、SystemUI 有可显示的内容、窗口帧真正呈现、声音或马达开始工作，是几件分别受条件约束的事。**

可以从这个现象开始读 SystemUI 与 Framework 服务：一个上层功能会组合多条已经熟悉的底层链。我们先沿同一条通知走通发布、显示、提示与取消，再用这套方法找到输入法、无障碍、账号、多用户和其他模块的真实下游。

## 29.1 先发一条能辨认的通知

Android 8.0 及以上，应用先创建 NotificationChannel。Android 13 及以上，普通通知还受 POST_NOTIFICATIONS 运行时权限控制。下面假定权限已经获得；完整权限处理放在后面的探针里。

```
NotificationManager manager = getSystemService(NotificationManager.class);
NotificationChannel channel = new NotificationChannel(
        "study29_quiet_v1", "源码实验：静默", NotificationManager.IMPORTANCE_LOW);
channel.setSound(null, null);
manager.createNotificationChannel(channel);

Notification notification = new Notification.Builder(this, channel.getId())
        .setSmallIcon(android.R.drawable.ic_dialog_info)
        .setContentTitle("通知链路实验")
        .setContentText("run=这一轮自己的标记")
        .setOnlyAlertOnce(true)
        .build();
manager.notify("study29", 29, notification);
```

把 tag="study29"、id=29、channelId、当前用户和内容里的 run 标记记下来。**同一应用、用户、tag 与 id 的再次发布通常更新原条目，而不是永远新增一行。** 改了 Java 对象地址并不会改变这项身份；换了用户或 tag，查到的又可能是另一条通知。

本例用 LOW 渠道，因此“出现了但没响”本来就是预期。已有 channel 的重要性和声音受用户设置及渠道持久状态控制，反复执行 createNotificationChannel() 不能当成重置用户选择的办法。想比较两种提示策略，应使用两个明确命名的试验渠道。

notify 的 Framework 入口 · 创建渠道 · 通知运行时权限

## 29.2 整体架构：SystemUI 负责界面，系统服务负责规则

![通知整体架构，区分应用、SystemUI进程、Framework服务、原生图形音频组件、各自HAL和设备后端](Android源码通关录29：SystemUI_与_Framework_系统服务_img_01.png)

SystemUI 是一个系统应用进程，常见包名为 com.android.systemui。它承载通知栏、快捷设置、锁屏等界面。NotificationManagerService 运行在 system_server，管理通知身份、渠道、权限、排序、可见性及提示效果策略。**通知没有专属的“Notification HAL”。** 文字和图标最后复用图形链，声音复用媒体与音频链，振动复用 Vibrator 链。

这张图按 Android 职责分层，同时把关键进程写进模块。Java 是实现语言，不能单独当成一个与 Framework 并列的软件层。SystemUI 虽然大量使用 Framework API，也不因此成为 system_server 的一部分。

显示链中，应用把 Notification 的内容交给服务，SystemUI 根据监听事件创建自己的通知视图，随后由它自己的窗口向 SurfaceFlinger 提交缓冲区。应用没有把原 Activity 的 View 直接“塞进状态栏”。即使用了 RemoteViews，其描述也要在宿主侧按规则加载，不能任意执行一棵来自 App 进程的 Java 视图树。

图中虚拟显示分支以 Ranchu 选择 Guest DRM 实现为例：Composer 后端打开 DRM 节点，经 ioctl 进入内核与 virtio_gpu。具体镜像还可能选其他后端，产品声明和源码分支都不能代替运行证据。音频驱动与马达驱动同样必须回查目标产品。

## 29.3 全章时序：notify 返回以后还有哪些交接

![通知从App跨Binder进入NMS，异步提示和监听事件进入SystemUI，窗口提交到显示后端，最后更新或取消的完整时序](Android源码通关录29：SystemUI_与_Framework_系统服务_img_02.png)

先看入队阶段：App 的 Binder 调用把内容交到服务，服务把后续工作放入 Handler。再看两类输出：声音、振动各自受策略控制；SystemUI 通过通知监听接口接收内容，走主线程中的集合、排序与视图加载，最后才进入渲染和显示。

图里的 Native 下游是展开方向，不是一个同时容纳所有组件的新进程。显示段的 HWUI 属于 SystemUI 的渲染路径，SurfaceFlinger 是独立进程；声音段另有媒体与音频服务；振动通过相应服务和 HAL wrapper 执行。长箭头已注明折叠的下游，下面分别补源码。

notify() 没有返回一个“通知已上屏”的 future。服务对监听者的分发完成统计，也不是对屏幕像素或 present fence 的确认。后面做实验时，要给每个观察点单独留证据。

## 29.4 从 App 的 Notification 走到服务的 NotificationRecord

### Binder 传的是内容与身份

NotificationManager.notify() 最终经 notifyAsUser() 调到 INotificationManager.enqueueNotificationWithTag()。Framework 带上包名、op package、tag、id、修正后的 Notification 和 userId。

```
// NotificationManager.notifyAsUser()，核心原文
service.enqueueNotificationWithTag(pkg, mContext.getOpPackageName(), tag, id,
        fixNotification(notification), user.getIdentifier());
```

服务在 Binder 入口读取真实 calling UID/PID，校验调用身份与目标用户，查询渠道并构造 StatusBarNotification、NotificationRecord 等服务侧状态。不能只信调用参数里的包名，也不能把应用提交的 Notification 对象当作服务内的同一份内存。

记录通过筛选以后，服务才把入队工作交给 Handler。

```
// NotificationManagerService.enqueueNotificationInternal()，摘录
final int packageImportance = getPackageImportanceWithIdentity(pkg);
boolean isAppForeground = packageImportance == IMPORTANCE_FOREGROUND;
mHandler.post(new EnqueueNotificationRunnable(userId, r, isAppForeground,
        /* isAppProvided= */ isAppProvided, tracker));
return true;
```

这里的 r 是服务建立的 NotificationRecord，tracker 记录本次处理过程。参数校验、权限或渠道失败可能早于投递，也有一些通知会被策略抑制。没有抛异常并不意味着能跳过这些条件。

服务入队与投递

### Handler 的两段任务分别做什么

EnqueueNotificationRunnable 在通知锁下处理延后状态、旧记录、分组、超时与排名相关信息，并进入 mEnqueuedNotifications。如果有启用的通知助手，它允许助手先处理一段时间，再 post PostNotificationRunnable；没有助手则直接投递。

```
// EnqueueNotificationRunnable.enqueueNotification()，无助手分支原文
mHandler.post(
        new PostNotificationRunnable(r.getKey(), r.getSbn().getPackageName(),
                r.getUid(), mTracker));
```

第二段 task 再检查应用和记录是否被禁用，更新服务中的已发布集合与 key 映射，按策略处理提示效果，最后准备通知监听者。**队列里的记录、已发布集合里的记录和 SystemUI 的界面条目不是同一个阶段。** 抓日志时，只有 enqueue 不能证明 post 已经通过。

本版对监听者分发的安排也明确保留异步边界：锁下准备好每个监听者的操作，再交 Handler 执行，不把远端调用直接塞进锁内逐个等待。

```
// notifyListenersPostedAndLogLocked()，摘录
List<Runnable> listenerCalls = mListeners.prepareNotifyPostedLocked(r, old, true);
mHandler.post(() -> {
    for (Runnable listenerCall : listenerCalls) {
        listenerCall.run();
    }
    long postDurationMillis = tracker.finish();
    // 省略指标上报
});
```

prepareNotifyPostedLocked() 还会判断监听者可见性、用户以及敏感内容的裁剪等条件。所以“某个 listener 没收到”也不能立刻推断通知根本不存在。

入队任务与助手分支 · post 阶段 · 监听者异步分派

## 29.5 SystemUI 如何把监听事件变成一行可见内容

### 从 Binder callback 切到主线程

SystemUI 的 NotificationListener 注册为系统通知监听服务。服务通过 INotificationListener 发送 StatusBarNotification 与 ranking update；Framework 的 NotificationListenerService.NotificationListenerWrapper 接住 Binder callback，更新 ranking，再通过 Handler 把消息交给子类。

```
// NotificationListenerWrapper.onNotificationPosted()，摘录
args.arg1 = sbn;
args.arg2 = mRankingMap;
mHandler.obtainMessage(MyHandler.MSG_ON_NOTIFICATION_POSTED,
        args).sendToTarget();
```

SystemUI 自己的 listener 随后再用注入的 MainExecutor 分发到通知处理器。这样界面集合的修改就回到明确的主线程上下文，而不是由 Binder 池中的任意线程直接动 View。

```
// SystemUI NotificationListener.onNotificationPosted()，摘录
mMainExecutor.execute(() -> {
    for (NotificationHandler handler : mNotificationHandlers) {
        handler.onNotificationPosted(sbn, rankingMap);
    }
});
```

进程切换和线程切换要分开看。Binder 先从 system_server 到 SystemUI，Handler/MainExecutor 再决定该进程里由哪个执行上下文继续。即使某个版本的两个投递最终使用同一主 Looper，也不能把 callback 的 Binder 接收端当成天然 UI 线程。

Framework listener 的 Binder 到 Handler · SystemUI 的主线程投递

### key 先找到 NotificationEntry，pipeline 再决定显示

NotifCollection 在主线程接收 posted 事件，用 notification key 查已有 entry。新通知创建 NotificationEntry，更新通知则复用或更新相应状态，再应用 ranking 并触发列表重建。

```
// NotifCollection.postNotification()，新 entry 分支摘录
NotificationEntry entry = mNotificationSet.get(sbn.getKey());
if (entry == null) {
    entry = new NotificationEntry(sbn, ranking, mClock.elapsedRealtime());
    mEventQueue.add(new InitEntryEvent(entry));
    mEventQueue.add(new BindEntryEvent(entry, sbn));
    mNotificationSet.put(sbn.getKey(), entry);
    // 随后产生 EntryAddedEvent
}
```

接下来的 pipeline 做筛选、分组、排序、准备与渲染，不能把服务的 ranking 简化成“照顺序画完”。一条通知可以存在于集合，却因锁屏隐私、用户或 profile、分组折叠等条件暂时不以你预期的方式出现。

视图也有明确创建点：NotificationRowBinderImpl.inflateViews() 在 row 不存在时启动 RowInflaterTask，创建并绑定 ExpandableNotificationRowController，然后加载内容。内容重绑定完成才通知 onAsyncInflationFinished()。已有 row 会走更新分支，不必每次 new 出一棵新视图树。

```
// NotificationRowBinderImpl 中，异步内容绑定完成后的摘录
mRowContentBindStage.requestRebind(entry, en -> {
    row.setIsMinimized(isMinimized);
    row.setRedactionType(redactionType);
    if (inflationCallback != null) {
        inflationCallback.onAsyncInflationFinished(en);
    }
});
```

最终 RenderStageManager 把列表交给 ShadeViewManager，后者建立期望节点规格并由 view differ 应用到视图层。该版渲染入口如下。

```
// ShadeViewManager 的 NotifViewRenderer.onRenderList()，核心原文
viewDiffer.applySpec(specBuilder.buildNodeSpec(rootController, notifList))
```

串起这些节点，就能看清服务记录如何成为界面对象：监听事件带 key 到达，集合建立 entry，pipeline 选择显示结果，row binder 创建或更新视图，render 阶段落实到容器。框架支持更多场景与 feature flag，这里沿常规通知视图路径读，不把它描述成所有 SystemUI 版本唯一不变的实现。

NotificationEntry 的创建 · 通知 row 加载与内容绑定 · Render 阶段交接 · Shade 视图应用

### 视图进入的是 SystemUI 自己的窗口

![App通知内容、NMS记录和SystemUI界面副本按key关联，通知行最终被绘制到SystemUI窗口缓冲区](Android源码通关录29：SystemUI_与_Framework_系统服务_img_03.png)

这张图保留三份不同状态。App 持有自己创建的 Notification；NMS 持有服务的规则和生命周期记录；SystemUI 持有显示用的 entry 和 row。最下方真正交给 SurfaceFlinger 的，是 SystemUI 窗口的 GraphicBuffer，不是其中某个 Java 对象。

常规硬件加速窗口的渲染继续经过 ViewRootImpl、HWUI、Surface 和 BufferQueue。ViewRootImpl 在适用路径创建 BLASTBufferQueue，并取得供绘制的 Surface。HWUI 将窗口 buffer 入队后，SystemUI 进程内的 BLAST 取出 buffer、acquire fence 与帧号，写入 SurfaceControl.Transaction 提交到 SurfaceFlinger。

```
// BLASTBufferQueue::acquireNextBufferLocked()，核心原文
// buffer、fence、frameNumber 来自本次取得的 BufferItem；另附释放回调与时间。
t->setBuffer(mSurfaceControl, buffer, fence, bufferItem.mFrameNumber, mProducerId,
             releaseBufferCallback, dequeueTime);
```

SurfaceFlinger 对 layer 状态与窗口 buffer 做合成，再通过 HWComposer 与 Composer HAL 向相应显示 present。源码会保存 present fence 并查询 release fences；这些同步对象控制显示与缓冲区复用，不能拿通知回调的到达时间替代它们。

选用 Ranchu Guest DRM 后端时，DrmClient 寻找 virtio GPU 的 /dev/dri/cardN，DrmAtomicRequest::Commit() 经 libdrm 的 drmModeAtomicCommit() 进入 DRM_IOCTL_MODE_ATOMIC。内核 DRM/KMS 与 virtio_gpu 再把相应显示请求交给虚拟显示后端。实体设备则换成自己的 Composer、GPU/显示驱动与面板。这里解释可查的后端分支，没有取得正在运行镜像的后端证据。

ViewRootImpl 创建 BLAST Surface · BLAST 提交 buffer · present 与 fences · Guest DRM 设备查找 · DRM 原子提交

DRM ioctl 之后仍有具体执行者。以固定内核参考提交中的 virtio GPU 为例，它把 atomic_commit 绑定到 DRM atomic helper，主 plane 的 update 依据 framebuffer 资源设置 scanout，再 flush 改动区域。这里展示非 blob 资源的设置动作；blob 资源走同文件的 set_scanout_blob 分支。

```
/* virtio_gpu_primary_plane_update()，非 blob 分支原文 */
virtio_gpu_cmd_set_scanout(vgdev, output->index,
                          bo->hw_res_handle,
                          plane->state->src_w >> 16,
                          plane->state->src_h >> 16,
                          plane->state->src_x >> 16,
                          plane->state->src_y >> 16);
```

flush 会通过 virtio 控制队列通知后端，而不是让 NMS 直接写屏幕。这里用的是独立固定的内核机制参考；本地没有匹配当前运行镜像的完整内核源码，不能据此宣称目标设备正在执行这版驱动。

virtio GPU 的 DRM atomic 接入 · 设置 scanout 与刷新

## 29.6 声音和振动为什么可能与显示结果不同

### 声音由策略服务请求播放器，音频服务负责输出

NMS 的 NotificationAttentionHelper.buzzBeepBlinkLocked() 根据重要性、渠道、免打扰、用户和当前提示状态决定是否发声或振动。不是每次 post 都会把三种输出一起触发。汽车场景还受专门的提示策略条件影响。

声音允许播放时，attention helper 取得 AudioManager 提供的 IRingtonePlayer，发起异步播放请求。

```
// NotificationAttentionHelper.playSound()，摘录
final IRingtonePlayer player = mAudioManager.getRingtonePlayer();
if (player != null) {
    player.playAsync(soundUri, record.getSbn().getUser(), looping,
            record.getAudioAttributes(), getSoundVolume(record));
    return true;
}
```

在本版 SystemUI 的 RingtonePlayer 中，playAsync() 检查调用者是 system UID，再交 NotificationPlayer。后者在工作线程准备 Looper，创建 MediaPlayer，设置 AudioAttributes、URI、looping、音量和完成/错误回调，然后 prepare、start。JNI 与 Native MediaPlayer 再进入媒体服务与实际音频输出路径，最终复用 AudioTrack、AudioFlinger、Audio HAL 和设备驱动。

```
// NotificationPlayer 的创建线程中，核心连续摘录
player.setAudioAttributes(mCmd.attributes);
player.setDataSource(mCmd.context, mCmd.uri);
player.setLooping(mCmd.looping);
player.setVolume(mCmd.volume);
player.setOnCompletionListener(NotificationPlayer.this);
player.setOnErrorListener(NotificationPlayer.this);
player.prepare();
```

playSound() 返回 true 只表示请求已经交给播放器，不能证明 URI 可读、解码成功、路由正确，或扬声器已经发声。NotificationPlayer 在完成、错误与 stop 路径释放 MediaPlayer，并管理相应音频焦点和唤醒责任。排查静音时，要先查通知策略和渠道，再追播放器、音频路由及目标 Audio HAL；“通知有图标”不能证明 AudioFlinger 中存在这一路声音。

音频的真实底层取决于本轮输出设备。常规 PCM 路径可在 AudioFlinger 到 Audio HAL 之后进入相应 ALSA/设备驱动，蓝牙等输出又有自己的传输链。第十四章的音频链与第十六章的播放链可承接这一段；本章增加的是通知系统如何选择并启动该链的证据，而不是用一条统一虚拟箭头替代所有音频后端。

通知提示策略与阈值 · 请求铃声播放器 · SystemUI 接收播放请求 · 播放器创建与准备

### 振动的 callback 也不天然是马达动作证明

attention helper 通过 VibratorHelper 提交效果与 notification 对应的 AudioAttributes，转成振动使用场景。VibratorManagerService 检查权限、AppOps、设置和策略，调度具体 vibrator；VibratorController 的 NativeWrapper 再通过 JNI 调 HAL wrapper，选择 on、perform 或 compose 等与效果类型对应的操作。

```
// VibratorHelper.vibrate()，原文
mVibrator.vibrate(Process.SYSTEM_UID, PackageManagerService.PLATFORM_PACKAGE_NAME,
        effect, reason, new VibrationAttributes.Builder(attrs).build());
```

对实体设备，应继续查它声明的 IVibrator 实现，确认效果怎样写给驱动、驱动怎样操作马达以及完成通知来自哪里。AOSP 的参考 vibrator HAL 可以只启动定时任务，在等待相应时长后调用 callback；它不是实体马达驱动。因此，模拟器里“有振动完成回调但摸不到振动”可以是该后端的正常边界。

取消通知时，attention helper 按当前声音/振动的 key 判断是否停止它持有的提示输出。取消一条别的通知不应误停当前拥有者；应用也不应假设退出自己的进程会自动清除由系统服务持有的通知。

通知转振动效果 · VibratorController 与 Native 方法 · JNI 到 HAL wrapper · 参考 HAL 的模拟效果

## 29.7 更新、点击、取消：谁结束哪一段生命周期

调用相同 tag/id 的 notify，服务按身份找到旧记录并处理更新，SystemUI 按同一 key 更新原 entry。setOnlyAlertOnce(true) 会影响更新时的重复提示，但它不跳过权限与渠道策略。换 channel 或重建 Java Builder，也不能保证覆盖用户已选择的提示规则。

显式 cancel(tag,id) 经服务的取消路径移除记录，向监听者发送 removal，SystemUI 在 onNotificationRemoved() 中记录原因、尝试移除 entry、应用 ranking 并重建列表。某些功能允许短暂延长界面生命周期，因此服务取消与界面动画完成也可能不是同一时刻。

```
// NotifCollection.onNotificationRemoved()，找到 entry 后的核心原文
entry.mCancellationReason = reason;
tryRemoveNotification(entry);
applyRanking(rankingMap);
dispatchEventsAndRebuildList("onNotificationRemoved");
```

用户点击 content PendingIntent 时，SystemUI 把点击交给系统调度目标。PendingIntent 的授权对象由系统管理；它不要求发布通知的 App 进程始终存活。设置 setAutoCancel(true) 可让通常的内容点击触发自动取消，但 action 按钮、ongoing、直回消息等场景还要按具体契约判断。

SystemUI 进程退出也不会让 App 侧持有的 Notification 对象变成唯一事实来源。服务的监听连接受 Binder 生命周期管理；SystemUI 重新连接时，onListenerConnected() 调 getActiveNotifications() 与 getCurrentRanking()，再经 MainExecutor 把活动通知交给处理器重建界面。该实现还补齐暂时缺失的 ranking，处理两次查询之间的竞态。恢复依赖服务中的活动记录；已经撤销的通知不会因为旧 App 对象还在就自动复活。

监听者连接后的状态恢复 · 监听服务 Binder 生命周期

不要在 Activity.onDestroy() 里无条件取消所有通知来“清内存”。通知是系统持有的用户可见状态，应该按业务结束、用户取消或明确超时撤销。对应的视图和播放器由其拥有者释放，App 只处理自己注册的观察者、任务与引用。

服务取消实现 · SystemUI 移除与重建

## 29.8 把同样的读法用于其他 Framework 能力

通知已经给出一套可复用的追踪方法：先确定调用者与权限，再找服务保存的状态、真正执行工作的对象、异步结果的接收者，以及最终设备或数据后端。下面保留本章其余学习范围的入口和交接要点，避免把一个通知实验当作所有系统能力的验收。

### 输入法与无障碍：输入连接和窗口是两条交接

输入法的 InputMethodManager 先把编辑器与窗口焦点等信息交给 InputMethodManagerService，再绑定选定的输入法服务。InputConnection 把文本编辑命令送回应用，InputChannel 承担相应输入事件，输入法自己的窗口继续走 WMS 与图形显示链。键盘能显示、应用收到字符、触摸正确分派是不同结果。

无障碍服务经用户授权后绑定到 AccessibilityManagerService 体系。节点查询、事件分发、动作与手势注入各有接口。比如 AccessibilityServiceConnection.dispatchGesture() 先验证服务是否具备相关能力，再把手势请求交给输入过滤/注入路径，完成或取消通过指定序号回到服务。它没有一个专属的 Accessibility HAL；触摸与窗口仍复用 Input 和 Graphics，下游不是重新创建一条硬件栈。

输入法启动输入入口 · 无障碍手势入口

### 账号与多用户：先定数据归属，再追文件和网络

AccountManager 的 getAuthToken() 可能命中账号服务维护的状态，也可能通过 Session 绑定相应 authenticator，由认证方返回 token、交互 Intent 或错误。认证方是否访问网络由它的实现决定，不能把一次获取 token 都画成必经网络请求。账号数据库还区分用户和可解锁时机，应用拿不到其他用户的认证数据。

UserManagerService 的创建用户路径需要相应权限，并协调用户记录、包与用户数据准备等工作。用户 ID 参与权限、通知、存储和服务实例的选择；“切换前台用户”“启动用户”“解锁凭据加密存储”是不同状态。文件操作最终经 VFS 到存储后端，纯粹读取当前用户状态的 API 则可能只返回服务已有数据。

账号 token 会话 · 用户创建与协调

### DevicePolicy 与 Backup：规则执行不等于底层任务完成

DevicePolicyManager 的管理调用受设备所有者、profile owner、调用者及用户范围约束。例如隐藏应用的策略会进入 DevicePolicyManagerService，再交包管理能力执行；策略记录如何持久化与系统状态怎样改变，要分别取证。普通应用声明一个权限不能成为设备管理者。

BackupManager 的 dataChanged() 是“这份数据需要备份”的调度信号，不是已经把数据上传。备份管理服务选择工作队列、代理与 transport，再由相应 transport 决定本地存储或网络去向。验收要把请求、调度、实际数据、transport 结果和恢复后的可用数据分开，不能只看客户端返回。

DevicePolicy 隐藏应用入口 · 备份变更调度入口

### AppSearch 与健康、广告、个性化模块：先读实际消费者

AppSearch 的系统存储入口 AppSearchManager.createSearchSession() 把 search context 交给 session 创建路径，再经服务与用户实例进入实际索引实现。Native Icing 是索引引擎，索引文件再由文件系统与存储承载。写入文档的结果、查询命中的文档和跨包可见性要分别核对；进程内 LocalStorage 的 Jetpack 用法不能直接套用系统服务的部署图。

Health Connect 的 readRecords() 进入 HealthConnectServiceImpl 后要核权限、调用者、记录类型和过滤范围，再交实际数据读取。读取历史健康记录不等于现场启动一次传感器采样，也不能拿 SensorService 的日志证明数据库已返回目标记录。

AdServices 与 OnDevicePersonalization 需要从真实 API 和被启用的模块查消费者、服务绑定与结果回调。它们可能涉及沙箱、隔离处理、存储、网络或推理，每条链的隐私与许可边界不同。把它们统一画成“App → AI → NPU”会同时丢掉系统服务与数据权限。本篇仅定位这些扩展入口，未把其所有任务、数据流与后端做成已验证实验。

系统 AppSearch session 创建 · Health Connect 记录读取 · AdServices 与个性化模块

### Print、Wallpaper、时间与文本：没有硬件动作也可以是完整结果

Launcher 和 Settings 同样是系统应用消费者：前者围绕任务、桌面与启动，后者调用对应设置、服务与 Provider；两者都不能直接绕过服务端权限。某个开关能否改变硬件，要从该开关实际调用的服务继续追，不能把 Settings 当成统一硬件控制层。

打印请求先变成打印任务，PrintSpooler 和被选择的 PrintService 再处理文档及目标打印机。底层可能是网络、USB 或服务提供的其他传输，并不存在对所有打印机通用的强制 Print HAL。

壁纸设置会涉及 WallpaperManagerService 持久化内容、绑定壁纸服务与窗口显示；时间 API 有些读现成的时钟状态，有些受权限限制并影响系统时间；文本测量与排版通常在进程内使用 Native 字体与渲染库。**完整链路的终点由操作定义，不必为了“跨层完整”强行补一个硬件写入。** 只读查询的缓存结果与真正驱动设备的命令，各自有合适的成功判据。

| 本章规划范围 | 本文落点 | 深度与下一份证据 |
| --- | --- | --- |
| SystemUI 与通知 | 29.1～29.7、29.9 | 通知对象、异步分发、UI、图形、声音/振动分支与收尾；真实设备输出仍待实验 |
| InputMethod 与 Accessibility | 29.8 前两段 | 已定位服务与关键接口；具体输入/手势另需同轮事件与窗口证据 |
| 账号、多用户 | 29.8 账号段 | 已解释会话与用户数据边界；未执行凭据/创建用户实验 |
| DevicePolicy、Backup | 29.8 管理段 | 已区分策略与异步任务；需专用设备授权和 transport 证据 |
| AppSearch 与数据模块 | 29.8 数据段 | 已定位系统 session 与记录读取；未覆盖每类索引和 Provider |
| AdServices、OnDevicePersonalization | 29.8 数据段 | 入口与数据边界定位；完整任务链待独立场景深入 |
| HealthFitness、其他模块 | 29.8 数据段 | 历史记录读取与实时采样分开；非整模块验证 |
| Launcher、Settings、Print、Wallpaper、时间、文本 | 29.8 本段 | 给出下游选择方法；没有虚构统一 HAL |

通知是本篇深入的贯穿案例，表中入口定位不等于这些长尾功能全部掌握或逐项验收完成。沿学习规划继续深入时，每个场景仍要补同一次操作的源码、控制/数据返回与实际后端证据。

## 29.9 用普通应用把“接收、显示、提示、取消”分开观察

### 建立带静默与提示渠道的完整探针

现在回到开头那条带 run 标记的通知：用一个普通应用，分别观察提交、显示、提示与取消。

Android Studio 新建 Java 的 Empty Views Activity，包名 dev.aosp.notificationprobe，最低 SDK 26，compile/target SDK 使用已安装的 35 或以上。沿用工程生成的 Gradle 配置和应用主题。给 Manifest 增加 POST_NOTIFICATIONS，把启动 Activity 改为下面的 .ProbeActivity，并保留 android:exported="true" 及原有 MAIN/LAUNCHER 过滤器。

```
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

下面整份保存为 app/src/main/java/dev/aosp/notificationprobe/ProbeActivity.java。应用有四个按钮，用户主动申请权限、发布静默通知、发布提示通知、取消本章通知。两种通知都用同一 tag/id，便于观察更新；不同渠道只用于比较规则。

```
package dev.aosp.notificationprobe;

import android.app.Activity;
import android.app.Notification;
import android.app.NotificationChannel;
import android.app.NotificationManager;
import android.app.PendingIntent;
import android.content.Intent;
import android.content.pm.PackageManager;
import android.os.Build;
import android.os.Bundle;
import android.os.SystemClock;
import android.widget.Button;
import android.widget.LinearLayout;
import android.widget.TextView;

/** 区分应用提交、SystemUI显示、提示效果及显式取消，不请求系统专有权限。 */
public final class ProbeActivity extends Activity {
    private static final String TAG = "study29";
    private static final int ID = 29;
    private static final String QUIET = "study29_quiet_v1";
    private static final String ALERT = "study29_alert_v1";
    private NotificationManager manager;
    private TextView status;

    @Override public void onCreate(Bundle state) {
        super.onCreate(state);
        manager = getSystemService(NotificationManager.class);
        LinearLayout root = new LinearLayout(this);
        root.setOrientation(LinearLayout.VERTICAL);
        status = new TextView(this);
        root.addView(status);
        addButton(root, "申请通知权限", this::askPermission);
        addButton(root, "发送/更新静默通知", () -> post(QUIET));
        addButton(root, "发送/更新提示通知", () -> post(ALERT));
        addButton(root, "取消本章通知", () -> {
            manager.cancel(TAG, ID);
            status.setText("已调用cancel；继续核对服务记录和通知栏");
        });
        setContentView(root);
        NotificationChannel quiet = new NotificationChannel(
                QUIET, "源码实验：静默", NotificationManager.IMPORTANCE_LOW);
        quiet.setSound(null, null);
        manager.createNotificationChannel(quiet);
        NotificationChannel alert = new NotificationChannel(
                ALERT, "源码实验：提示", NotificationManager.IMPORTANCE_HIGH);
        alert.enableVibration(true);
        manager.createNotificationChannel(alert);
        showPermissionState();
    }

    private void addButton(LinearLayout root, String text, Runnable action) {
        Button button = new Button(this);
        button.setText(text);
        button.setOnClickListener(view -> action.run());
        root.addView(button);
    }

    private void showPermissionState() {
        status.setText("应用通知开关=" + manager.areNotificationsEnabled());
    }

    private void askPermission() {
        if (Build.VERSION.SDK_INT >= 33
                && checkSelfPermission("android.permission.POST_NOTIFICATIONS")
                != PackageManager.PERMISSION_GRANTED) {
            requestPermissions(new String[]{"android.permission.POST_NOTIFICATIONS"}, 29);
        } else {
            showPermissionState();
        }
    }

    @Override public void onRequestPermissionsResult(
            int request, String[] permissions, int[] grants) {
        super.onRequestPermissionsResult(request, permissions, grants);
        showPermissionState();
    }

    private void post(String channelId) {
        if (!manager.areNotificationsEnabled()) {
            status.setText("通知未获允许；先申请权限或查看系统通知设置");
            return;
        }
        long run = SystemClock.elapsedRealtime();
        Intent intent = new Intent(this, ProbeActivity.class);
        PendingIntent open = PendingIntent.getActivity(this, ID, intent,
                PendingIntent.FLAG_UPDATE_CURRENT | PendingIntent.FLAG_IMMUTABLE);
        Notification notification = new Notification.Builder(this, channelId)
                .setSmallIcon(android.R.drawable.ic_dialog_info)
                .setContentTitle("SystemUI通知实验")
                .setContentText("run=" + run + " channel=" + channelId)
                .setContentIntent(open)
                .setAutoCancel(true)
                .setOnlyAlertOnce(true)
                .build();
        manager.notify(TAG, ID, notification);
        status.setText("已调用notify run=" + run + "；继续查看通知栏");
    }
}
```

提示渠道不保证一定响或振动，当前音量、免打扰、渠道用户设置、设备后端和更新策略仍有效。为了单独比较首次提示，可以先取消本章通知再发另一渠道；不要修改别的应用的通知设置。代码没有设置自动超时，因此实验结束要用取消按钮或点击通知清理。

在宿主终端、该 Android Studio 工程根目录执行。替换专用试验设备的 SERIAL；安装和启动只影响本示例。

```
adb devices -l
SERIAL=your-test-device
APK=app/build/outputs/apk/debug/app-debug.apk
./gradlew :app:assembleDebug && \
    test -s "$APK" && \
    adb -s "$SERIAL" install -r "$APK" && \
    adb -s "$SERIAL" shell am start -W -n dev.aosp.notificationprobe/.ProbeActivity
```

命令按条件推进：本轮构建成功、APK 非空且安装成功后才启动。任一步失败就停在该步，先处理错误，不继续用旧 APK 或旧安装包作本轮证据。

在 Android 13 及以上允许本示例的通知权限后，先发静默通知，再打开通知栏查看 run 标记。App 显示“已调用 notify”只确认调用路径没有在本地抛异常；通知栏显示该 run 才是这一轮内容可见的证据。再按发送更新，核对同一条通知内容变化；最后按取消并核对它消失。

### 用只读诊断逐段对齐证据

为每轮记录新建一个本地结果目录，进入该目录后再执行下面的命令，避免新一轮覆盖旧日志。在新开的宿主终端重新初始化设备变量，先保存服务记录。--noredact 可能包含其他应用的敏感通知，普通学习场景不需要使用它。

```
SERIAL=your-test-device
adb -s "$SERIAL" shell dumpsys notification > notification29.txt
adb -s "$SERIAL" shell dumpsys activity service com.android.systemui/.SystemUIService \
    > systemui29.txt
adb -s "$SERIAL" shell dumpsys window > windows29.txt
adb -s "$SERIAL" shell dumpsys SurfaceFlinger --list > layers29.txt
```

先用本章包名、当前用户、tag/id 和 channelId 定位服务记录，再比对能看到的 run 标记。默认 dump 可能对内容脱敏，看不到 run 不等于通知不存在；此时结合通知栏里的本轮内容核对，无须为取得标记关闭脱敏。不同构建的 dump 字段会变，第二条若服务名或导出能力不同，以 dumpsys activity services com.android.systemui 的实际结果定位。dump 成功、列表存在，都不能替代目标内容的可见性。

| 观察点 | 本次应该查到什么 | 不能独自证明什么 |
| --- | --- | --- |
| App 提交 | 当前 run 与 channelId，调用没有异常 | NMS 接收后一定允许展示 |
| dumpsys notification | 对应包、用户、tag/id 的活动记录与渠道状态 | SystemUI 已显示目标内容 |
| SystemUI dump/日志 | 对应 key/entry、ranking、内容绑定或错误线索 | 窗口帧已经呈现 |
| 设备上的通知栏 | 本轮 run 标记可见 | 声音/振动已经输出 |
| 音频/振动诊断与设备观察 | 对应策略、播放或振动状态及实际效果 | 其他输出分支也成功 |
| cancel 后回查 | 活动记录撤销，界面条目移除 | App 退出已自动完成清理 |

要分析“界面有 entry 却没更新”，再沿具体 SystemUI 窗口查帧、buffer 与 SurfaceFlinger。Perfetto 中对应窗口的 FrameTimeline 与屏幕内容标记应放在同一轮里；仅在时间上靠近一次通知事件，不足以认定某帧包含它。

![通知异常排查，从权限和渠道，到NMS记录、SystemUI条目、窗口呈现及提示设备，最后核对取消](Android源码通关录29：SystemUI_与_Framework_系统服务_img_04.png)

本章没有执行上述 Android 构建、安装或设备观察。源码与图解说明选定版本的机制，实际运行时仍须记录镜像、权限、渠道及后端。无声音的模拟器、没有实体马达的参考 HAL，也不能用“没有听到/摸到”直接判定 Framework 失败。

## 29.10 回到那条没有出现的通知

下次 notify() 返回后看不见内容，先用这一轮的身份找到服务记录，再查 SystemUI 的 entry、过滤与视图加载，最后才追窗口提交和合成。画面已经出现却没有声音或振动，就从对应渠道与提示策略进入各自的设备链。

SystemUI 和系统服务的分工，也适用于本章其他能力：服务保存规则与权威状态，具体消费者执行自己的任务，结果再跨进程或线程返回。**先说明你要证明的是哪一件事，再找负责这件事的对象和证据**，比给所有功能套上一条“Java 到驱动”的箭头更容易读通源码。

## 参考资料

• Android 通知概览

• 通知渠道

• 通知运行时权限

• 本章 Framework 与 SystemUI 固定源码

• 本章 SurfaceFlinger 与 BLAST 固定源码

• AOSP 图形架构

• NotificationListenerService API

• SystemUI 通知 pipeline 实现
