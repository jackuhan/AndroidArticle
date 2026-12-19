原文地址：http://mp.weixin.qq.com/s?__biz=Mzg5NDgzNjU4Mw==&mid=2247489696&idx=1&sn=973bbd48a7e949eb4271225869eb8864&chksm=c018d2a8f76f5bbe53c7351835757cf0b673c128b7b4da885e81d00d28d4c61d2c92b0e5338d

# 06 内网渗透-CobaltStrike之CS上线获取Shell

公众号：菜鸟学安全 | 作者：炫彩之星 | 发布时间：2026-11-20 00:20

![封面图](06_内网渗透-CobaltStrike之CS上线获取Shell_img_01.jpg)


![](06_内网渗透-CobaltStrike之CS上线获取Shell_img_02.png)

## 前言

做内网渗透最怕的就是打点之后「站不稳」：刚拿到的 Shell 一断线就没了，命令敲一条少一条，多台靶机更是管不过来。这时候就需要一套稳定可控的远控体系，把会话长期保持住、把多台机器统一管起来。

CobaltStrike（业界简称 CS）就是为这件事而生的经典团队远控平台：服务端挂监听、客户端多人协作、Payload 一键生成、Beacon 心跳回连，一条链路把「上线」做成标准动作。

这篇文章就从零把这条链路完整跑通一遍：Kali 起服务端、Win10 开客户端、Win7 当靶机，从装环境、配监听器，到生成 PowerShell Payload 打进靶机拿到 Shell，最后用 `shell ipconfig`、`shell netstat -ano` 验证控制权。跟着做一遍，CS 上线的全流程就掌握了。

## 一、什么是 CobaltStrike

CobaltStrike 是一款渗透测试神器，被业界称为 CS 神器。它分为客户端与服务端：服务端只有一个，客户端可以有多个，支持团队进行分布式协同操作。

CobaltStrike 集成了端口转发、服务扫描、自动化溢出、多模式端口监听、Windows exe 木马生成、Windows dll 木马生成、Java 木马生成、Office 宏病毒生成、木马捆绑等强大的功能；钓鱼攻击方面则包括站点克隆、目标信息获取、Java 执行、浏览器自动攻击等等。

## 二、CS 上线获取 Shell

**1. 环境搭建**

本次实验的三台机器分工如下：

• 服务器端：Kali

• 客户端：Win10

• 靶机：Win7

注意：CS 基于 Java 环境运行，需要先安装 JDK 1.8。

```
# 查看可安装的 Java 列表
yum -y list java*
# 安装 1.8 版本的 Java 环境
yum install java-1.8.0-openjdk-demo.x86_64
```

**CS 安装**

先把 CS 下载到 Kali 中：

![下载 CS 到 Kali](06_内网渗透-CobaltStrike之CS上线获取Shell_img_03.png)

打开 CS 所在目录：

![打开 CS 目录](06_内网渗透-CobaltStrike之CS上线获取Shell_img_04.png)

我们在 Win10 机器上也要下载一份 CS，用于后面打开 cs.bat 图形客户端。接着赋予 teamserver 执行权限：

```
chmod +x teamserver
```

运行方式是在命令后面跟服务端 IP 和连接密码，这里的 IP 就是 Kali 的地址，密码自定义、连接客户端时要填：

```
./teamserver 192.168.1.123 133438
```

**Windows 连接**

Win10 上的客户端我用 cs.bat 启动：

![Win10 上准备 cs.bat](06_内网渗透-CobaltStrike之CS上线获取Shell_img_05.png)

![双击 cs.bat 启动客户端](06_内网渗透-CobaltStrike之CS上线获取Shell_img_06.png)

点击 cs.bat 后出现登录框，IP、端口、密码都填 Kali 上 teamserver 启动时设置的值，点击连接：

![CS 客户端登录框](06_内网渗透-CobaltStrike之CS上线获取Shell_img_07.png)

![CS 客户端连接成功](06_内网渗透-CobaltStrike之CS上线获取Shell_img_08.png)

连接成功，CS 服务端与客户端就都就绪了。

**2. CS 上线获取 Shell**

接下来设置监听器：点击左上角 CobaltStrike 菜单，再点击「监听器」，就会弹出配置窗口：

![打开监听器菜单](06_内网渗透-CobaltStrike之CS上线获取Shell_img_09.png)

![监听器配置窗口](06_内网渗透-CobaltStrike之CS上线获取Shell_img_10.png)

Host 填 Kali 的 IP，设置好端口后点击 Save，列表里就会出现刚创建的监听器：

![监听器保存后的列表](06_内网渗透-CobaltStrike之CS上线获取Shell_img_11.png)

然后点击「攻击」构造 Payload：

![攻击菜单](06_内网渗透-CobaltStrike之CS上线获取Shell_img_12.png)

![构造 Payload 窗口](06_内网渗透-CobaltStrike之CS上线获取Shell_img_13.png)

![生成的 Payload 命令](06_内网渗透-CobaltStrike之CS上线获取Shell_img_14.png)

![Payload 文件内容](06_内网渗透-CobaltStrike之CS上线获取Shell_img_15.png)

打开生成的 Payload 后是这样的界面，复制整段命令，回到 Win7 靶机打开 cmd，先输入 powershell 进入 PowerShell 环境，把命令粘贴进去回车执行。

但 Win7 靶机出了点问题，一直上线不了，于是我改用自己的 Win10 做实验，把杀毒软件全部关闭后发现上线成功：

![Win10 靶机成功上线](06_内网渗透-CobaltStrike之CS上线获取Shell_img_16.png)

成功上线后，右击上线的主机，选择进入 Beacon，就会出现会话框：

![右击主机进入 Beacon](06_内网渗透-CobaltStrike之CS上线获取Shell_img_17.png)

在会话框输入 `sleep 0`：Beacon 默认 60 秒才回连回显一次，把它设成 0 就能实时回显。等了几分钟后出现显示结果，说明上线成功了。

接着输入命令，查看靶机 IP 试试：

```
shell ipconfig
```

![shell ipconfig 回显](06_内网渗透-CobaltStrike之CS上线获取Shell_img_18.png)

回显正常。再查看一下端口开放情况：

```
shell netstat -ano
```

![shell netstat -ano 回显](06_内网渗透-CobaltStrike之CS上线获取Shell_img_19.png)

可以看到 80 端口处于开启状态，后面就可以进入内网渗透阶段了。这里先简单介绍 CS 的使用步骤和方法，下次再介绍内网渗透的步骤和方法，实验结束。

## 写在最后

本次实验完整跑通了 CS 上线的一条最小链路：装 Java 环境 → 起团队服务器 → 客户端连接 → 配监听器 → 生成 PowerShell Payload → 靶机执行回连拿到 Beacon 会话 → 用 `shell` 命令验证控制权。这套流程练熟之后，后期做内网渗透就有了稳定的落脚点，下一步的横向移动和信息收集都可以在 Beacon 里展开。

另外提一句防守视角：CS 能上线，本质是被控机器执行了可疑 PowerShell 又没有触发拦截，防守侧要盯的就是可疑 PowerShell 进程和周期性外连的 Beacon 心跳流量。学会利用渗透测试工具是为了提高渗透测试能力，工具之外，对流量和行为的理解才是内网渗透真正的功夫。
