原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483679&idx=1&sn=e9978c541c966fe8fcf059e10fa5830f&chksm=c3d6b45af4a13d4c9f820e22c38beefe1dc03383c082c7a39bcc576344b09bf46e2580bf37cc

# Android Binder2-aidl生成文件解析

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-06-22 18:30

![封面图](Android_Binder2-aidl生成文件解析_img_01.jpg)


## 引言

上一篇中，我们创建了一个Add服务程序，定义了IAddService.aidl文件，这个接口文件通过aidl命令被编译成IAddService.java文件，下面将对此文件每个部分做一个说明。

## 注释部分

```
/*
 * This file is auto-generated.  DO NOT MODIFY.
 * Using: aidl -Iframeworks/base/core/java frameworks/base/core/java/android/os/IAddService.aidl /tmp/IAddService.java
 *
 * DO NOT CHECK THIS FILE INTO A CODE TREE (e.g. git, etc..).
 * ALWAYS GENERATE THIS FILE FROM UPDATED AIDL COMPILER
 * AS A BUILD INTERMEDIATE ONLY. THIS IS NOT SOURCE CODE.
 */
```

这段注释是 AIDL 编译器的“官方警告”和“身份说明”。这个 .java 文件是由 aidl 工具根据 .aidl 文件“翻译”出来的，而不是开发者手写的。也就是业务逻辑（比如真正的加法计算）应该写在继承 Stub 的子类里，而不是写在这里面。如果直接在这个文件里加代码，下一次编译时，这个文件会被覆盖，修改会丢失。

## IAddService接口声明

```
package android.os;
/** @hide */
public interface IAddService extends android.os.IInterface
{
```

android.os.IInterface 是 Android Binder 机制中所有跨进程接口的根接口。这个接口的asBinder()方法对于客户端可以得到binder引用，对于服务端可以得到binder实体对象。

## Default

```
  /** Default implementation for IAddService. */
  public static class Default implements android.os.IAddService
  {
    @Override public int add(int a, int b) throws android.os.RemoteException
    {
      return 0;
    }
    @Override
    public android.os.IBinder asBinder() {
      return null;
    }
  }
```

Default默认空实现，仅用于避免编译报错（常用作抽象占位）。

## 服务端Stub

```
  /** Local-side IPC implementation stub class. */
  public static abstract class Stub extends android.os.Binder implements android.os.IAddService
  {
    /** Construct the stub and attach it to the interface. */
    @SuppressWarnings("this-escape")
    public Stub()
    {
      this.attachInterface(this, DESCRIPTOR);
    }
    /**
     * Cast an IBinder object into an android.os.IAddService interface,
     * generating a proxy if needed.
     */
    public static android.os.IAddService asInterface(android.os.IBinder obj)
    {
      if ((obj==null)) {
        return null;
      }
       // 1. 尝试在当前进程的 Binder 内核缓存中，查询该 IBinder 是否由本地实现
      android.os.IInterface iin = obj.queryLocalInterface(DESCRIPTOR);
      if (((iin!=null)&&(iin instanceof android.os.IAddService))) {
        // 同一进程调用，直接返回 Stub 实例，不走驱动
        return ((android.os.IAddService)iin);
      }
      // 2. 不在同一进程，返回远程代理（Proxy）
      return new android.os.IAddService.Stub.Proxy(obj);
    }
    @Override public android.os.IBinder asBinder()
    {
      return this;
    }
```

Stub 继承自 Binder，并实现了业务接口。它的核心是 onTransact() 方法，这个方法运行在服务端 Binder 线程池中，是驱动分发数据的入口。

asInterface是一个很重要的静态方法，它的逻辑揭示了 Binder 的本地对象复用机制：

- 进程内调用

如果客户端和服务端在同一个进程，直接返回 Stub 对象，调用 add 方法完全走 Java 栈，不经过 Binder 驱动

- 跨进程调用

返回 Proxy 对象，每一次 add 都会陷入内核binder驱动

## 服务端Stub.onTransact()方法

```
    @Override public boolean onTransact(int code, android.os.Parcel data, android.os.Parcel reply, int flags) throws android.os.RemoteException
    {
      java.lang.String descriptor = DESCRIPTOR;
      if (code >= android.os.IBinder.FIRST_CALL_TRANSACTION && code <= android.os.IBinder.LAST_CALL_TRANSACTION) {
        data.enforceInterface(descriptor);
      }
      if (code == INTERFACE_TRANSACTION) {
        reply.writeString(descriptor);
        return true;
      }
      switch (code)
      {
        case TRANSACTION_add:
        {
          int _arg0;
          _arg0 = data.readInt();
          int _arg1;
          _arg1 = data.readInt();
          int _result = this.add(_arg0, _arg1);
          reply.writeNoException();
          reply.writeInt(_result);
          break;
        }
        default:
        {
          return super.onTransact(code, data, reply, flags);
        }
      }
      return true;
    }
```

- 入口分发

当 Binder 驱动将数据传给服务端时，会回调此方法。参数 code 是操作码，data 是从客户端传来的序列化数据包，reply 是准备返回给客户端的数据包。

- 接口校验

data.enforceInterface(DESCRIPTOR) 确保调用方的接口描述符匹配，防止 Binder 对象混淆（避免一个 Binder 引用被误当成另一个接口调用）。

- 业务分发

通过 switch (code) 匹配 TRANSACTION_add（值为 FIRST_CALL_TRANSACTION + 0）。

（1）从 data 中按顺序读取 int _arg0 和 int _arg1（与客户端写入顺序对应）。

（2）回调 this.add(_arg0, _arg1)，执行真正的加法逻辑。

（3）将结果 _result 写入 reply（先写 writeNoException() 表示无异常，再写结果）。

## 客户端代理Stub.Proxy类

```
    private static class Proxy implements android.os.IAddService
    {
      private android.os.IBinder mRemote;
      Proxy(android.os.IBinder remote)
      {
        mRemote = remote;
      }
      @Override public android.os.IBinder asBinder()
      {
        return mRemote;
      }
      public java.lang.String getInterfaceDescriptor()
      {
        return DESCRIPTOR;
      }
      @Override public int add(int a, int b) throws android.os.RemoteException
      {
        android.os.Parcel _data = android.os.Parcel.obtain();
        android.os.Parcel _reply = android.os.Parcel.obtain();
        int _result;
        try {
          _data.writeInterfaceToken(DESCRIPTOR);
          _data.writeInt(a);
          _data.writeInt(b);
          boolean _status = mRemote.transact(Stub.TRANSACTION_add, _data, _reply, 0);
          _reply.readException();
          _result = _reply.readInt();
        }
        finally {
          _reply.recycle();
          _data.recycle();
        }
        return _result;
      }
    }
```

Proxy 类属于stub的子类，持有远程 Binder 的引用（mRemote），运行在 客户端进程。在客户端调用 iAddService.add(1, 2) 时，实际调用的是这个内部类的方法。

- 数据打包

(1)调用 Parcel.obtain() 获取 _data（输出参数）和 _reply（接收返回值）。

(2)_data.writeInterfaceToken(DESCRIPTOR) 写入描述符（"android.os.IAddService"）

(3)_data.writeInt(a) 和 _data.writeInt(b) 将两个整数写入数据包。

- 发起远程调用

调用 mRemote.transact(Stub.TRANSACTION_add, _data, _reply, 0)。这里的 0 代表 flags，表示同步阻塞调用（等待服务端返回）。这个方法的底层会触发 ioctl(fd, BINDER_WRITE_READ, ...)，从而陷入内核调用binder_transaction()。

- 接收返回

(1)_reply.readException() 检查服务端是否抛出了异常。

(2)_reply.readInt() 读取计算结果并返回。

> 客户端调用 transact 的那一刻，驱动中的 binder_thread_write() 会解析到 BC_TRANSACTION 命令，并调用 binder_transaction()。

## 定义与声明

```
    static final int TRANSACTION_add = (android.os.IBinder.FIRST_CALL_TRANSACTION + 0);
  }
  /** @hide */
  public static final java.lang.String DESCRIPTOR = "android.os.IAddService";
  public int add(int a, int b) throws android.os.RemoteException;
}
```
