原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483674&idx=1&sn=27fd494b450449910f99d9ae1a74d429&chksm=c3d6b45ff4a13d491b2b515f319611998dd03e3f668a383ca5a7143949612a3166276569857a

# Android Binder1-创建java binder demo

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-06-22 08:12

![封面图](Android_Binder1-创建java_binder_demo_img_02.jpg)


## 引言

一直以来对Android binder通信的过程似懂非懂，看过很多文章，也听过一些讲座，仍然感觉很模糊。于是想通过笔记的方式记录binder通信的一些细节，逐步澄清自己的疑惑。本文主要实现了一个简单java demo服务，用于实现两个数的相加，基于这个demo来加深理解binder通信的过程。

## java binder文件修改汇总

### AIDL 接口定义 - IAddService.aidl

> 文件：frameworks/base/core/java/android/os/IAddService.aidl（新建）

定义 Binder 服务接口，声明 add(int a, int b) 方法供客户端通过 Binder 代理调用。修改前后对比：

```
// === 新建文件 ===
+package android.os;
+
+/** @hide */
+interface IAddService {
+    int add(int a, int b);
+}
```

改动要点：@hide 注解使接口不暴露在 SDK public API 中，仅限 framework 内部使用。

### 服务端实现 - AddService.java

> 文件：frameworks/base/services/core/java/com/android/server/AddService.java（新建）

实现 IAddService.Stub，提供 add(a, b) 的实际计算逻辑，运行在 system_server 进程中。 修改前后对比：

```
// === 新建文件 ===
+package com.android.server;
+
+import android.os.IAddService;
+
+public class AddService extends IAddService.Stub {
+    @Override
+    public int add(int a, int b) {
+        return a + b;
+    }
+}
```

改动要点：继承 IAddService.Stub（AIDL 编译生成的抽象类），实现 add() 返回两数之和。

### 服务注册 - SystemServer.java

> 文件：frameworks/base/services/java/com/android/server/SystemServer.java(修改)

将 AddService 注册到 ServiceManager，使客户端可通过 getService("add_service") 获取 Binder 代理。 修改前后对比：

```
            if (CoverageService.ENABLED) {
                 t.traceBegin("AddCoverageService");
                 ServiceManager.addService(CoverageService.COVERAGE_SERVICE, new CoverageService());
                 t.traceEnd();
             }
 
+            t.traceBegin("AddAddService");
+            ServiceManager.addService("add_service", new AddService());
+            t.traceEnd();
+
             if (mPackageManager.hasSystemFeature(PackageManager.FEATURE_PRINTING)) {
                 t.traceBegin("StartPrintManager");
```

改动要点：紧跟 CoverageService 注册之后插入，遵循 traceBegin → addService → traceEnd 三段式模式。服务名 "add_service"。AddService 在 com.android.server 包下，无需额外 import。

### 客户端 Activity

> 文件：MainActivity.java（新建）

用户输入两个加数，点击计算按钮，可实现对Add服务add方法的调用。 修改前后对比：

```
// === 新建文件 ===
+package com.example.binderdemo;
+
+import androidx.appcompat.app.AppCompatActivity;
+import android.os.Bundle;
+import android.os.IBinder;
+import android.os.IAddService;
+import android.os.RemoteException;
+import android.os.ServiceManager;
+import android.view.View;
+import android.widget.Button;
+import android.widget.EditText;
+import android.widget.TextView;
+import android.widget.Toast;
+
+public class MainActivity extends AppCompatActivity {
+    ...
+    private void compute() {
+        String sa = mEditA.getText().toString().trim();
+        String sb = mEditB.getText().toString().trim();
+
+        if (sa.isEmpty() || sb.isEmpty()) {
+            Toast.makeText(this, "请输入两个数字", Toast.LENGTH_SHORT).show();
+            return;
+        }
+
+        int a, b;
+        try {
+            a = Integer.parseInt(sa);
+            b = Integer.parseInt(sb);
+        } catch (NumberFormatException e) {
+            Toast.makeText(this, "请输入有效数字", Toast.LENGTH_SHORT).show();
+            return;
+        }
+
+        IBinder binder = ServiceManager.getService("add_service");
+        if (binder == null) {
+            mTextResult.setText("错误：服务未就绪");
+            return;
+        }
+
+        IAddService service = IAddService.Stub.asInterface(binder);
+        try {
+            int result = service.add(a, b);
+            mTextResult.setText("结果：" + result);
+        } catch (RemoteException e) {
+            mTextResult.setText("错误：" + e.getMessage());
+        }
+    }
+}
```

## 运行效果

![图片](Android_Binder1-创建java_binder_demo_img_01.png)

图片
