原文地址：http://mp.weixin.qq.com/s?__biz=Mzk1Nzg1MDY2Ng==&mid=2247483906&idx=1&sn=d34292b23e28b0c0a11697fbd5e4c43e&chksm=c3d6b747f4a13e519ccbacd2ae7958f53995eac1d7abcc8bb9d4a8de38eaa99366253a13ef9a

# Android设计模式5 - 建造者模式

公众号：Android内核循环实验室 | 作者：东晓白 | 发布时间：2026-08-02 17:00

![封面图](Android设计模式5_-_建造者模式_img_02.jpg)


## 生活故事引入

想象你去买三明治。如果店员问你想要什么，你不能直接扔过去一串包含 10 个参数的长句子：

*“我要 9 寸小麦面包不要洋葱要双份牛肉加芝士不要黄瓜加辣酱烤热过！”*

店员绝对一头雾水，而且极易记错或者漏掉参数。

标准的做法是**按步骤链式对话**：

1. 选面包（小麦）
2. 选肉类（双份牛肉）
3. 选蔬菜（不要洋葱、不要黄瓜）
4. 选酱料（辣酱）
5. **打包出餐（**`build()`**）**

在写代码时，如果一个类有十几个属性（比如网络请求配置、弹窗参数、通知栏设置），如果你用传统构造函数 `new Dialog(context, "标题", "内容", null, null, true, false, listener)`，这在软件工程中被称为“构造函数膨胀（Telescoping Constructor）”。

**建造者模式（Builder Pattern）** 就是让你像**拼积木/买定制三明治**一样，把复杂对象的创建步骤拆开，用流畅的链式调用一步步设置配置，最后调用 `build()` 一键生成最终对象！

## 一张图秒懂模式

建造者模式的核心是将参数的收集组装（Builder）**与**对象的真正生成（Product）解耦拆离：

![Builder模式](Android设计模式5_-_建造者模式_img_01.png)

Builder模式
1. Builder 容器 : 专门负责搜集、校验各种可选参数（链式调用，返回 this）
2. build() / create() : 参数收集完毕，一次性将参数注入 Product
3. Product 实体 : 最终生成的不可变/复杂对象，只读且状态安全

## Android Framework 真实案例

在 Android 开发中，最极其经典的建造者模式实现非 `AlertDialog.Builder` 莫属。

一个对话框可以配置：标题、正文、自定义 View、确认按钮及回调、取消按钮及回调、中立按钮、图标、是否可按返回键取消（Cancelable）等等。

如果不用 Builder 模式，你可能需要重写几十个不同参数组合的 `AlertDialog` 构造方法；而有了 Builder 模式，你只需点哪配哪：

```
// 链式拼装配置，最后 create() 或 show()
AlertDialog dialog = new AlertDialog.Builder(context)
        .setTitle("提示")
        .setMessage("确定要删除此文件吗？")
        .setIcon(R.drawable.ic_warning)
        .setPositiveButton("确定", (dialogInterface, which) -> deleteFile())
        .setNegativeButton("取消", null)
        .setCancelable(false)
        .create(); // 触发最终构建
```

## Framework 源码解析

让我们深入 Android Framework 中 `AlertDialog` 的源码，看看系统是如何通过 `Builder` 与 `AlertParams` 拆解构建过程的：

```
// android.app.AlertDialog.java

public class AlertDialog extends Dialog {

    // 真正持有的控制器对象，用于存储和展现 UI 逻辑
    final AlertController mAlert;

    protected AlertDialog(Context context, int themeResId) {
        super(context, themeResId);
        mAlert = new AlertController(getContext(), this, getWindow());
    }

    // ================= 核心：静态内部建造者 Builder =================
    public static class Builder {
        // 1. Builder 内部持有一个只在创建期使用的参数集对象 (AlertParams)
        private final AlertController.AlertParams P;

        public Builder(Context context) {
            P = new AlertController.AlertParams(context);
        }

        // 2. 各种配置方法：将参数存入 P，并返回 this 以支持链式调用
        public Builder setTitle(CharSequence title) {
            P.mTitle = title;
            return this;
        }

        public Builder setMessage(CharSequence message) {
            P.mMessage = message;
            return this;
        }

        public Builder setPositiveButton(CharSequence text, final OnClickListener listener) {
            P.mPositiveButtonText = text;
            P.mPositiveButtonListener = listener;
            return this;
        }

        public Builder setCancelable(boolean cancelable) {
            P.mCancelable = cancelable;
            return this;
        }

        // 3. 核心收尾方法：将参数一次性“刷入”真正的 AlertDialog 中
        public AlertDialog create() {
            // 实例化真正的 AlertDialog
            final AlertDialog dialog = new AlertDialog(P.mContext, 0);
            
            // 将 P 中收集到的所有参数应用 (apply) 到 AlertDialog 的 Controller 中
            P.apply(dialog.mAlert);
            
            dialog.setCancelable(P.mCancelable);
            if (P.mCancelable) {
                dialog.setCanceledOnTouchOutside(true);
            }
            dialog.setOnCancelListener(P.mOnCancelListener);
            dialog.setOnDismissListener(P.mOnDismissListener);
            return dialog;
        }

        public AlertDialog show() {
            final AlertDialog dialog = create();
            dialog.show();
            return dialog;
        }
    }
}
```

## 调用流程图

```
开发者代码 (Client)
   │
   ├─► 1. new AlertDialog.Builder(context) ──► 创建 AlertParams (P)
   │
   ├─► 2. .setTitle("...") ─────────────────► P.mTitle = "..." (返回 this)
   │
   ├─► 3. .setMessage("...") ───────────────► P.mMessage = "..." (返回 this)
   │
   ├─► 4. .setPositiveButton(...) ──────────► P.mPositiveButtonText = ... (返回 this)
   │
   └─► 5. .create() / .build()
          │
          ├─► new AlertDialog(context)
          │
          ├─► P.apply(dialog.mAlert) ──► 将 P 中的配置一口气赋值给 AlertController
          │
          └─► 返回构建完毕的 AlertDialog 实体对象
```

## 为什么这样设计

1. **彻底告别构造函数重载地狱** 如果一个类有 8 个可选参数，传统的构造函数需要穷举各种组合（参数重载）。建造者模式将可选参数的设置化繁为简，点哪配哪。
2. **提升代码可读性与自解释性（Self-documenting）** 在普通构造函数里传入 `new Dialog(ctx, "a", "b", true, false, null)`，外部调用者根本看不懂 `true` 和 `false` 代表什么含义；而 `setCancelable(true)` 则一目了然。
3. **方便构建不可变对象（Immutable Object）** 如果你希望一个配置对象在创建后**只读、不可被随意改动**，可以把该对象的属性设为 `final` 且只留 Getter，所有的赋值和合法性校验（如非空检查）全部放在 `Builder` 的 `build()` 时刻完成。
4. **分离“组装过程”与“最终产品”** 参数如何校验、顺序如何组装属于 `Builder` 的职责；对象生成后的展示逻辑属于 `Product` 的职责。两者职责明确、高内聚低耦合。

## Android 中的更多应用

在 Android 生态中，建造者模式被广泛运用于各类配置对象与通知系统的构建：

1. `NotificationCompat.Builder`： 系统通知栏消息构建，设置图标、小标题、大图预览、PendingIntent 点击事件等。
2. `OkHttpClient.Builder` & `Request.Builder`： 网络请求库 OkHttp 中的网络客户端与 Request 构建，配置超时时间、拦截器、Header 头部等。
3. `Retrofit.Builder`： 配置 BaseUrl、ConverterFactory（Gson 解析器）、CallAdapterFactory 等。
4. `WorkRequest.Builder` (WorkManager)： Jetpack 中后台任务配置（如设置网络约束、延迟执行时间、重试策略等）。

## 一分钟识别该设计模式

当你看到代码符合以下三大特征，即可判定为**建造者模式**：

1. **存在静态内部类或配套的 **`Builder`** 类**（如 `AlertDialog.Builder`）。
2. Setter 方法返回 `this`，支持连续的点（`.`）链式调用。
3. **存在一个显式的收尾构建方法**，名称通常为 `build()`、`create()` 或 `show()`，调用后返回最终的目标产品对象。

## 一句话总结

**“拼积木式定制对象”——将复杂对象的构建步骤拆解，用流畅的链式调用替代臃肿的构造函数，让创建过程清晰、自解释又安全！**
