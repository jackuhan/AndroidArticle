原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483750&idx=1&sn=76e6878b5233e319caf8926aebc53667&chksm=c3d6b423f4a13d3569bcd10d3acfb2bc6a11cbf2fc5679142609e73387ab5e5e83675f04f4ef

# Android Binder10 JavaBBinder对象地址

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-07-02 00:59

![封面图](Android_Binder10_JavaBBinder对象地址_img_01.jpg)


## 引言

在 Android 的 Binder 跨进程通信（IPC）机制中，有一个让很多开发者困惑的问题： 当我们说“system_server 把服务对象地址传给驱动”时，这个地址到底是什么？驱动拿到它后，是真的把它原样传给其他进程了吗？

## new AddService.Stub()

在 system_server 进程中，当你写下这行 Java 代码时： new AddService.Stub() 底层会发生两件事情：

1. Java 层创建了一个 Binder 子类对象
2. Native 层会同步生成一个 JavaBBinder 对象（继承自 BBinder） 这个 JavaBBinder 对象，被分配在 system_server 进程的堆内存（虚拟地址空间） 中。它有一个确定的起始内存地址，例如：0x7a8b4c0000，这个地址，就是后续 Binder 驱动要打交道的“对象身份证”。

## addService

当你调用 ServiceManager.addService("add_service", binder) 时，关键环节发生在 Native 层：

1. JavaBBinder 对象的指针被封装进一个 flat_binder_object 结构体
2. 这个结构体里，binder 字段填入的，就是 0x7a8b4c0000
3. 同时 type 字段被标记为 BINDER_TYPE_BINDER，表示“这是一个 Binder 实体，不是句柄”
4. 整个 flat_binder_object 作为 BC_TRANSACTION 的一部分，通过 ioctl 送入 Binder 驱动 此时，驱动拿到的是一个“来自 system_server 用户空间的虚拟地址”。

## 驱动对 binder 地址的处理

驱动不会把这个地址直接转发给 servicemanager。原因很简单：servicemanager 进程的虚拟地址空间里，根本不存在 0x7a8b4c0000 这个有效地址。

1. 驱动做的第一件事情：

就会以 0x7a8b4c0000 为索引，在 system_server 进程（binder_proc）对应的红黑树 中执行一次查找：

如果找到了：说明这个服务之前已经注册过，直接复用已有的 binder_node

如果没找到：创建一个全新的 binder_node 内核对象 这个 binder_node 会做两件事：

(1)把 0x7a8b4c0000 存进自己的 ptr 字段(2)持有 system_server 进程的 内存描述符（mm_struct）

binder_proc 结构体管理，其中包含一个 binder_alloc 成员。这个 binder_alloc 结构体里就有一个名为 vma_vm_mm 的字段，它直接指向了该进程的 mm_struct。为什么驱动要持有内存描述符？因为将来客户端发起调用时，驱动需要通过这个描述符，安全地把数据拷贝到 system_server 的用户空间，并验证地址合法性。

2. 驱动做的第二件事：

生成引用，而不是转发地址。查完表、创建完 binder_node 后，驱动并没有把 0x7a8b4c0000 塞进返回包给 servicemanager。而是在 servicemanager 进程（binder_proc）的引用树中，创建一个 binder_ref 对象，并给它分配一个整数句柄（Handle）。 这个 Handle 是进程级的，例如：

● 在 servicemanager 看来，这个服务叫 handle = 5

● 在未来的 add_client 看来，可能是 handle = 7

但它们指向的是内核中同一个 binder_node。 驱动最终返回给 servicemanager 的 flat_binder_object 变成了：

```
type = BINDER_TYPE_HANDLE
handle = 5
```

原本的地址 0x7a8b4c0000 被抹掉，换成了 handle binder 对象地址的作用

既然地址最后没有传给任何其他进程，那为什么我们还要关注它？答案是这个地址是驱动内部做“对象去重”和“查找”的全局唯一标识符（GUID）。

假设 system_server 有 10 个不同的服务，分别对应 10 个不同的 JavaBBinder 对象。它们的虚拟地址各不相同，比如：

● 服务 A → 0x7a8b4c0000

● 服务 B → 0x7a8b4c1000

● 服务 C → 0x7a8b4c2000

当 system_server 再次向 servicemanager 注册服务 B 时：

1. 驱动比较 flat_binder_object 中的地址
2. 发现 0x7a8b4c1000 已经对应一个现存的 binder_node
3. 直接复用这个节点，只增加一个新的引用（ref），不再重复创建内核对象 这就是 binder 对象地址作为“主键”的意义。

## 总结

1. 服务注册时，JavaBBinder 地址（0x7a8b4c0000）通过flat_binder_object 传入驱动
2. 驱动根据JavaBBinder 地址在 binder_proc 的红黑树查找是否有对应的 binder_node，没有则创建，JavaBBinder 地址作为 binder_node 的唯一标识，且 binder_node.alloc 持有进程的 mm_struct
3. 驱动在 servicemanager 进程创建 binder_ref，且分配句柄(handle=5)
4. 客户端获取服务，servicemanager 传给驱动服务对应的 handle=5
5. 驱动根据 handle=5 查找 servicemanager 进程下的 binder_ref 找到对应的 binder_node
6. 驱动为客户端创建 binder_node 的引用 binder_ref，分配句柄( handle=7)
7. 客户端通过 handl=7 找到客户端进程 binder_proc 的 binder_ref，找到指向的 bidner_node，通过 binder_node.cookie 回调 JavaBinder

> 这个“内存地址”就是 system_server 堆上 BBinder 对象的指针值。它由驱动当作“主键”用来查找内核中的 binder_node，并最终转化为 servicemanager 能识别的整数句柄（Handle）。跨进程传递的永远是短小的整数 Handle，而非这个冗长的虚拟地址。Binder 驱动在跨进程传递时，不传递地址，只传递句柄。地址只存在于内核的 binder_node 中，作为唯一标识和后续调用的锚点。正是这个设计，让 Binder 在高效的同时，保证了跨进程地址空间的绝对隔离与安全。
