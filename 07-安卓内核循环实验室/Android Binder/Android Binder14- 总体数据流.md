原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484199&idx=1&sn=7e6bf55d51c4e2a5fa1437160ef9c245&chksm=c3d6b662f4a13f7440ce7acd3e01f03899c5750b90a91e7535a042540e9542862e731b773143

# Android Binder14- 总体数据流

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-09-19 12:00

![封面图](Android_Binder14-_总体数据流_img_02.jpg)


[Android Binder实践7- Binder主要对象（加强版）](https://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247484175&idx=1&sn=173dd3e02f074fcd3fa1fa12171b3e0d&scene=21#wechat_redirect)已经说明，同一个 Binder 对象在 Java、JNI、Native、Kernel 四层各有对应的对象形态，本文以 [AddService](https://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483679&idx=1&sn=e9978c541c966fe8fcf059e10fa5830f&scene=21#wechat_redirect) 为例，从数据流的角度来看这些对象和数据结构是如何流转的。这几个流程分别如下，这里主要说明后三个流程：

1. 流程① SM 启动注册 —— 服务端链路建立（ServiceManager 自注册）
2. 流程② 获取 SM 服务 —— 业务客户端获得 SM 代理（前置）
3. 流程③ AddService 注册服务及返回 —— 业务服务端链路建立
4. 流程④ 客户端获取 AddService —— 业务客户端链路建立
5. 流程⑤ 客户端调用服务及返回 —— 链路首次实际使用

![](Android_Binder14-_总体数据流_img_01.png)

binder-dataflow-overview

## 流程③（绿色箭头，注册方向：服务端 → 内核）

对象在这一步第一次跨进程，服务端真身和内核节点之间的对应关系也是这时候建起来的。

- `AddService` → `flat_binder_object(BINDER_TYPE_BINDER)`：注册时 `flattenBinder()` 把 Java 对象压成一份描述结构，`ptr` 填服务端的 `weakref_type*`，`cookie` 填 `BBinder*`（即 `JavaBBinder`）。这一步首次触发 `JavaBBinder` 的创建。
- `flat_binder_object` → `binder_node`：内核解析这份 BINDER 结构，在服务端 `proc->nodes` 红黑树上建一个 `binder_node`，登记 `ptr/cookie`。这两个值是服务端地址空间里的地址，客户端拿不到，只有内核以后投递时用。
- `binder_node` → `binder_ref(desc=1)`：这次注册事务是发给 SM 的，内核在 SM 进程的 `proc->refs` 上给这个 node 建一个引用，编号 desc=1。SM 收到后，把服务名 `"add"` 和这个编号 1 一起存进自己的名字表，以后有人按名字来查，它就拿这个编号去找服务。

## 流程④（蓝色箭头，返回代理：内核 → 客户端）

查询结果经过内核时，内核在客户端这一侧把代理链逐级建起来。

- `binder_node` → `binder_ref(desc=7)`：客户端 getService 的返回事务过内核时，内核在客户端 `proc->refs` 上新建引用，编号 desc=7，指向同一个 node。desc 按进程各自编号，所以 SM 那边是 1、客户端这边是 7，两者无关。
- `binder_ref(desc=7)` → `flat_binder_object(BINDER_TYPE_HANDLE)`：内核把发往客户端的结构类型改成 BINDER_TYPE_HANDLE，共用体里只写 `handle=7`。服务端地址空间里的 `ptr/cookie` 不会出现在这份结构中，客户端拿不到，也无法解读。
- `flat_binder_object` → `BpBinder(7)`：客户端 `unflattenBinder()` 识别出 HANDLE，在 native 层 new 一个 `BpBinder`，里面只存 handle=7 这个号码。
- `BpBinder(7)` → `BinderProxyNativeData`：`javaObjectForIBinder()` 建 JNI 支撑对象，其 `mObject` 持有这个 `BpBinder`。
- `BinderProxyNativeData` → `BinderProxy`：再包一层 Java 的 `BinderProxy`，`mNativeData` 指回 JNI 对象，Java 代码从此把它当 `IBinder` 用。
- `BinderProxy` → `IAddService.Proxy`：`asInterface()` 给通用的 `BinderProxy` 包上一层带业务方法的 `IAddService.Proxy`，其 `mRemote` 持有 `BinderProxy`。客户端的业务链和传输链到这里全部建好。

## 流程⑤（橙色实线，调用方向：客户端 → 内核 → 服务端）

这一步不产生新对象，只是让前面已经就位的双方第一次真正通信。

- `IAddService.Proxy` → 事务 `binder_transaction_data`：调 `add(1,2)` 时，参数写进 Parcel，再打成事务结构，目标填 `handle=7`、方法码 `code=ADD`，经 `ioctl(BINDER_WRITE_READ)` 进内核。
- 事务 → `binder_ref(desc=7)`：内核取 `target.handle=7`，在客户端自己的 `proc->refs` 里按编号查到 desc=7 这个引用。
- `binder_ref(desc=7)` → `binder_node`：顺着引用指向的目标，找到服务端那个 node。
- `binder_node` → `JavaBBinder`：从 node 取出登记的 cookie（`BBinder*`），把事务作为 `BR_TRANSACTION` 投给服务端等待中的 binder 线程。
- `JavaBBinder` → `AddService`：`JavaBBinder.onTransact()` 经 JNI 回到 Java，`IAddService.Stub` 按 code=ADD 分发，执行 `AddService.add(1,2)` 算出 3。

## 数据拷贝与返回（橙色虚线）

实线部分走的是命令和路由，业务数据和返回结果走虚线这两条路径。

- 事务 → `binder_buffer`：参数 1、2 由内核在服务端 mmap 出来的共享内存里切一块 `binder_buffer`，一次拷进去。服务端线程读到 `BR_TRANSACTION` 时直接在这块内存取数，全程只有这一次拷贝。
- `JavaBBinder` → `IAddService.Proxy`（图底部原路返回）：服务端把结果 3 打成 `BC_REPLY`，沿内核记录的 `transaction_stack` 反向投回客户端那个正在等待的线程，`transact()` 收到 `BR_REPLY` 后返回 3。
