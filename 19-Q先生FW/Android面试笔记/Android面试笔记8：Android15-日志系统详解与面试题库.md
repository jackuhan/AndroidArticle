原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NDQ3OTI1Mg==&mid=2247483742&idx=1&sn=e6ec9fc76f978a7d97a02512015f07b8&chksm=f40bf1a5c37c78b3857a73f83e997ac2d69e3cd12d3d37d43f5be4028ddb5f83aafb7732a9c5

# Android面试笔记8：Android15-日志系统详解与面试题库

公众号：Q先生的奇思妙想 | 作者：Q先生 | 发布时间：2026-11-05 15:57

![封面图](Android面试笔记8：Android15-日志系统详解与面试题库_img_01.jpg)


ANDROID  ·  技术专题

Android 日志系统详解

从 Log.d 到 logd、pstore 与 bugreport 的完整链路

liblog  ·  logdw / logdr  ·  环形缓冲区  ·  chatty  ·  events

配套 20 道高频面试题

标准答案  ·  加分点  ·  常见陷阱  ·  考前速查表

适用版本：Android 15（API 35）

整理日期：2026 年 11 月 5 日

文档版本：v1.0

目　录

第一部分　原理详解

1  全局架构：四个角色与一条日志的旅程

2  写入路径：Java、Native、Kernel 与二进制格式

3  logd 内部：环形缓冲区、淘汰与 chatty 折叠

4  读取路径：logcat、events 与日志持久化

5  日志级别与工程实践

6  Android 15 到底变了什么

7  常见故障排查对照表

8  速查卡

第二部分　面试题库

一  答题方法论

二  基础必答（Q1 – Q7）

三  源码与架构（Q8 – Q13）

四  工程实践（Q14 – Q17）

五  Android 15 与可观测性（Q18 – Q20）

六  考前速查表

附录

A  术语表

说明：本文描述的是 Android 15（API 35）上的日志链路。日志子系统自 Android 5.0 引入 logd 以来结构高度稳定，版本差异集中在权限与会话策略，文中单独标注。

PART 01

原理详解

一条日志从 Log.d 到 logcat，中间到底经过了谁。

# 1  全局架构：四个角色与一条日志的旅程

先把结论摆出来：Android 15 的日志系统没有重构。链路仍然是 liblog 写入 /dev/socket/logdw → logd 维护内存环形缓冲区 → logcat 从 /dev/socket/logdr 订阅读取。Android 5.0 引入 logd 取代内核 logger 驱动之后，这套架构十年未变。

## 1.1 一张图看清全链路

Java 层                 Native 层                Kernel

Log.d / Log.i          __android_log_print()     printk / pr_err

Log.println                ALOGx 宏                   |

StatsLog.write                 |                      v

|                        |                 /dev/kmsg

v                        v                      |

Log.println_native ---->  liblog (LogWriter)          |

|                        |                      |

+------------+-----------+                      |

|                                  |

v                                  v

/dev/socket/logdw  (SOCK_DGRAM + SCM_CREDENTIALS)

|

v

+----------------------------------------------------+

|                       logd                         |

|  LogListener -> LogBuffer[main/system/crash/...]   |

|  LogKlog -> kernel   LogAudit -> audit              |

|  LogStatistics（chatty 折叠 / 丢弃统计）            |

+----------------------------------------------------+

|                  |                  |

/dev/socket/logdr   /dev/socket/logd      statsd

|            （clear / size 命令）        |

logcat / Studio / bugreport              stats 缓冲

## 1.2 四个角色

| 角色 | 职责 | 关键位置 |
| --- | --- | --- |
| 写入端 | Java Log、native liblog、内核 printk | 各进程 / kernel |
| 传输层 | Unix domain socket，内核附带真实凭证 | logdw |
| logd | 环形缓冲、过滤、chatty 折叠、丢弃统计 | system/core/logd/ |
| 消费端 | logcat、statsd、DropBox、bugreport | 系统与工具 |

## 1.3 三个需要纠正的认知

▪“日志就是 /dev/log/main”：这个设备节点在 Android 5.0 随 logger 驱动一起移除了，现在是 socket 通信。

▪“logcat 只是个文本查看器”：它背后有 7 个缓冲区，其中 events 与 stats 是二进制结构化数据，statsd 也依赖同一份数据做指标。

▪“日志只用于调试”：DropBox、bugreport、ApplicationExitInfo、线上崩溃聚合都以日志为数据源，它是可观测性的底座。

记忆锚点：Log.d → liblog → logdw → logd 环形缓冲 → logdr → logcat。中间没有任何字符设备。

# 2  写入路径：Java、Native、Kernel 与二进制格式

## 2.1 Java 层

// 调用是无条件的，不会判断是否 debug 包

Log.d("MyTag", "msg " + value);

// 等价于

Log.println(LOG_ID_MAIN, LOG_PRIORITY_DEBUG, "MyTag", "msg " + value);

// -> printlns() -> println_native()  [JNI]

// -> __android_log_buf_write(LOG_ID_MAIN, prio, tag, msg)

▪进哪个缓冲区由 LOG_ID 决定，与级别无关：MAIN=0、RADIO=1、EVENTS=2、SYSTEM=3、CRASH=4、STATS=5、SECURITY=6、KERNEL=7。

▪system_server 使用 Slog，写入 LOG_ID_SYSTEM，所以 AMS/PMS 的日志要 logcat -b system 才看得到。

▪Log.wtf() 使用 ASSERT 级别（打印为 A），语义是“本不该发生的事发生了”，会进入崩溃处理流程。

▪拼接发生在调用之前：即使日志最终被过滤，StringBuilder 也已经执行。高频路径必须先用 isLoggable 守卫。

## 2.2 Native 层

#define LOG_TAG "MyNative"

#include

__android_log_print(ANDROID_LOG_ERROR, LOG_TAG,

"fd=%d err=%s", fd, strerror(errno));

// 或使用提供的宏：ALOGD / ALOGI / ALOGW / ALOGE

liblog 内部维护 LogWriter：首次调用时连接 logdw，之后把记录序列化后 sendmsg。发送时内核会通过 SCM_CREDENTIALS 附带调用方的真实 uid / gid / pid —— 这就是日志归属不可伪造的技术基础。

## 2.3 内核层

printk() 写入内核环形缓冲区，logd 的 LogKlog 线程读取 /dev/kmsg，加上标记后写入 kernel 缓冲，于是 logcat -b kernel 能看到内核日志。

崩溃现场的持久化靠 pstore/ramoops：/sys/fs/pstore/console-ramoops-0 在重启后依然存在，logcat -L 导出的就是上次启动的内核日志。老设备上的 /proc/last_kmsg 已被 pstore 取代。

## 2.4 一条日志的二进制格式

写入 logdw 的记录由 28 字节头 + payload 组成（logger_entry v4）：

struct logger_entry {

uint16_t len;       // payload 长度

uint16_t hdr_size;  // 头长度，用于版本兼容

int32_t  pid;

uint32_t tid;

uint32_t sec;       // 秒级时间戳

uint32_t nsec;      // 纳秒

uint32_t lid;       // 缓冲区 id

uint32_t uid;       // 有效 uid，内核凭证填充

};

payload = priority(1B) + tag + '\0' + message + '\0'

单条 payload 上限 4068 字节（4096 − 28）。这就是“长日志被截断”的根因：打印大 JSON、堆栈或 Base64 时必须在应用层分段，logd 不会帮你拆。

## 2.5 写入的背压

logdw 是 SOCK_DGRAM。socket 发送缓冲满时写入会失败，liblog 不会无限阻塞业务线程，因此日志可能直接被丢弃 —— 这是“日志丢失”的第一层来源，而且不会在 logcat 里留下任何痕迹。

所以“日志打得多”并不等于“日志记得全”，反而会因为挤占缓冲导致关键日志被覆盖。

# 3  logd 内部：环形缓冲区、淘汰与 chatty 折叠

## 3.1 组件与线程

| 组件 | 作用 |
| --- | --- |
| LogListener | 监听 logdw，接收写入（epoll） |
| LogBuffer | 每个缓冲区一个实例，环形结构 + 时间索引 |
| LogReader | 每个 logcat 客户端一个线程，处理订阅与历史回溯 |
| LogStatistics | 统计、chatty 折叠、丢弃计数 |
| LogKlog | 读 /dev/kmsg 并入 kernel 缓冲 |
| LogAudit | 接收内核 audit 消息 |
| CommandListener | 监听 logd socket，处理 clear / size 等命令 |

注意：写路径是集中串行的 —— LogListener 收包后按缓冲区加锁写入。因此日志风暴会直接表现为 logd 的 CPU 占用与锁竞争，而不是“某个应用自己慢”。

## 3.2 缓冲区

| 缓冲区 | 内容 | 可读性 |
| --- | --- | --- |
| main | 应用与大部分系统日志 | shell / root / 有 READ_LOGS |
| system | system_server 的 Slog | 同上 |
| crash | Java FATAL EXCEPTION、native 崩溃摘要 | 同上 |
| events | EventLog 二进制事件（AMS/WMS/PMS 状态机） | 同上 |
| stats | statsd 原子指标 | 同上 |
| security | 安全事件 | 仅系统 / root |
| kernel | 内核日志 | 取决于 dmesg_restrict |

默认大小通常为 256KB/缓冲区（64 位设备常见 1MB，厂商可能调整），以 logcat -g 的实测值为准。

## 3.3 淘汰策略与 chatty

LogBuffer 有两道水位：一是按大小，超过上限后从最老条目开始淘汰；二是按时间，超过保留时限的条目会被批量裁掉，避免低频缓冲区长期占用内存。

chatty 是最容易被误解的机制：同一 uid + tag 的高频重复日志（约 5 条 / 10 秒）会被折叠，logcat 中表现为：

chatty   : uid=10234 com.example.app expire 37 lines

这不是缓冲区满，也不是 bug，而是去重保护。正确做法是降低打印频率或合并日志 —— logd 侧没有关闭 chatty 的开关。

## 3.4 丢弃统计

adb shell logcat -S

输出包含每个缓冲区的 size / read / write / prune / dropped 与速率。dropped 不为 0 意味着确有日志丢失：先看是不是 chatty，再看是不是高频大日志把环形缓冲冲掉了。

# 4  读取路径：logcat、events 与日志持久化

## 4.1 logcat 如何读日志

▪连接 /dev/socket/logdr，发送 logger_list 订阅请求（要哪些缓冲区、起始时间、pid/uid 过滤、是否阻塞）。

▪logd 侧的 LogReader 线程先从环形缓冲回溯历史，再持续推送新条目。

▪客户端按 -v 指定的格式渲染（brief / threadtime / time / long / raw / epoch / UTC 等）。

▪pid / uid 过滤在 logd 侧完成，tag 与正则主要在客户端完成 —— 所以 --pid 对性能友好，大量 -e 正则反而吃 CPU。

## 4.2 高频命令

# 只看某个进程（最常用，进程重启后需重新取 pid）

adb logcat --pid=$(adb shell pidof -s com.example.app)

# 多缓冲区 + 完整时间格式

adb logcat -b main,system,crash -v threadtime -v UTC

# tag 过滤（冒号后是级别）

adb logcat -s ActivityManager:I MyTag:V

# 事件日志（结构化二进制，不是文本）

adb logcat -b events | grep am_proc_start

# 崩溃现场

adb logcat -b crash -d

adb shell dumpsys dropbox --print system_app_crash

# 查看 / 调整缓冲区（调整需要权限）

adb shell logcat -g

adb shell logcat -G 16M

## 4.3 events 缓冲区的格式

EventLog.writeEvent(tag, ...) 写入的是二进制，不是字符串：

[int32 tag][type byte + value] ...

type: 0=int32   1=int64   2=string   3=list   4=float

logcat -b events 会渲染成 am_proc_start: [0,1234,10086,com.example.app,activity,default] 这种形式。它字段位置固定、schema 稳定，适合做线上指标；Log.d 适合人类阅读。

## 4.4 持久化

logd 的缓冲区是内存环形结构，重启即丢。需要跨重启保留时：

| 方案 | 做法 | 限制 |
| --- | --- | --- |
| logpersist | setprop persist.logd.logpersistd logcatd + logpersist.start | 需 root / userdebug，文件在 /data/misc/logd/ |
| logcat 滚动文件 | logcat -f /sdcard/log.txt -r 10240 -n 5 | 需存储权限，注意隐私 |
| pstore | 内核崩溃现场写入 ramoops | 只保留 kernel 日志 |
| bugreport | 一次性归档系统状态 | 体积大，适合问题反馈 |

# 5  日志级别与工程实践

## 5.1 级别

| 级别 | 常量 | 使用场景 | 线上保留 |
| --- | --- | --- | --- |
| V | VERBOSE | 逐帧 / 逐条数据的调试 | 否 |
| D | DEBUG | 开发期诊断 | 否 |
| I | INFO | 关键状态流转 | 可保留（低频） |
| W | WARN | 可恢复异常、降级 | 是 |
| E | ERROR | 功能失败 | 是 |
| F / A | FATAL / ASSERT | 不可恢复错误，wtf 触发 | 是，接入崩溃平台 |

## 5.2 让日志可控

private static final boolean DEBUG =

BuildConfig.DEBUG && Log.isLoggable("MyTag", Log.DEBUG);

if (DEBUG) Log.d(TAG, "state=" + state);

isLoggable 读取 log.tag.属性，可用 adb shell setprop log.tag.MyTag DEBUG 动态打开，适合 userdebug 设备定位问题。但 release 包不应依赖运行时判断，应该在编译期整段删除：

-assumenosideeffects class android.util.Log {

public static int d(...);

public static int v(...);

}

## 5.3 六条硬性经验

▪单条不超过 4KB：超出部分会被截断，长内容分段或落文件后只打印路径。

▪不要在 onDraw、onBindViewHolder、循环体内打日志：每帧数十条会造成 chatty 折叠与 CPU 抖动，反而掩盖真实问题。

▪日志要能回答“谁、什么状态、什么结果”：“error” 是无用日志，“upload fail: code=500 retry=2” 才可诊断（并注意脱敏）。

▪隐私合规：手机号、IMEI、位置、剪贴板、token 一律不得进日志。Android 15 的隐私收紧让日志泄漏成为合规风险。

▪结构化优先：需要统计与告警的埋点用 EventLog / statsd / 自建上报，不要用正则解析文本日志。

▪生产环境要采样与限流：本地环形缓冲 + 采样上报，避免日志吃掉流量、电量与存储。

# 6  Android 15 到底变了什么

## 6.1 没有变的

▪Log / liblog 的 API，logdw 与 logdr 的协议。

▪logcat 的参数体系与缓冲区划分。

▪READ_LOGS 权限模型：signature | privileged | development。普通应用读不到别人的日志 —— 这条从 API 16 起就已限制，Android 8.0 只是进一步收紧了后台与 SELinux 策略，并非“8.0 才移除”。

网上“Android 15 日志系统大改”的说法，多数是把 Android 5.0 用 logd 取代 logger 驱动这件事重新包装了一遍。

## 6.2 新增或强化的可观测性能力

| 能力 | 说明 | 与日志的关系 |
| --- | --- | --- |
| ApplicationStartInfo（API 35） | 查询启动原因、启动阶段耗时、启动时进程状态 | 替代自己在 onCreate 打时间戳日志 |
| ProfilingManager（API 35） | 由系统代为采集堆转储、方法追踪、native 采样 | 替代自己抓 trace 再导出 |
| FrameTimeline / JankStats | 逐帧归因：应用生产 / RenderThread / SF 合成 | 卡顿定位不再依赖 Log 打点 |
| 强制 edge-to-edge | targetSdk 35 起内容延伸到系统栏下方 | 会让窗口尺寸 / Insets 类日志的含义变化 |

## 6.3 一句话总结

日志负责“发生了什么”，trace 负责“慢在哪”，ExitInfo 负责“为什么死的”。Android 15 的进步在后两者，前者保持稳定。

# 7  常见故障排查对照表

| 现象 | 可能原因 | 处理方式 |
| --- | --- | --- |
| 日志突然没了 | chatty 折叠 / 缓冲被冲掉 / dropped 增长 | logcat -S 看 dropped；降低频率；加大缓冲 |
| 日志被截断 | 单条超过 4068 字节 | 分段打印或落文件 |
| adb logcat 无输出 | USB 调试关闭 / 过滤条件错误 | adb devices；logcat -g 验证 |
| 时间戳对不上 | 设备时区差异 | 加 -v UTC 或 -v epoch |
| 只看得到自己的日志 | 默认只读 main | 加 -b system,crash,events |
| 崩溃找不到栈 | 栈在 crash 缓冲或 tombstone | -b crash、/data/tombstones/、dumpsys dropbox |
| ANR 无线索 | 需要 traces 而非 logcat | /data/anr/、dumpsys activity lastanr |
| tag 显示异常 | tag 过长或含非法字符 | 控制在 23 字符内，只用字母数字与 _ . - |

# 8  速查卡

写入  Log.d -> println_native -> liblog -> /dev/socket/logdw -> logd

格式  logger_entry(28B) + priority + tag + '\0' + msg + '\0'，上限 4068B

缓冲  main / system / crash / events / stats / security / kernel

读取  logcat -> /dev/socket/logdr -> LogReader -> 回溯 + 流式推送

命令  -g 大小  -G 改大小  -S 统计  -b 选缓冲  --pid 选进程  -v 格式

持久  logpersist / logcat -f -r -n / pstore / bugreport

权限  READ_LOGS = signature|privileged|development；写端靠 SCM_CREDENTIALS

PART 02

面试题库

20 道高频题：标准答案 + 加分点 + 常见陷阱。

# 一  答题方法论

日志系统的题不难在“记”，难在“讲清链路与取舍”。建议固定三段式：

▪结论先行：先一句话定位，例如“写入走 liblog + logdw socket，logd 维护环形缓冲，logcat 从 logdr 订阅”。

▪机制依据：给组件名与关键字段（LogBuffer、logger_entry、SCM_CREDENTIALS、chatty），证明不是只会用 API。

▪工程取舍：说明这个设计解决了什么问题，以及它的代价（丢日志、性能、权限）。

基础题 1~2 分钟讲完，源码题 3~5 分钟讲“为什么这样设计”，场景题主动画链路。

使用建议：先遮住答案口述一遍，再对照“加分点”补差异。面试官通常会在你没提到的那一层继续追问。

# 二  基础必答（Q1 – Q7）

## Q1  描述一条 Log.d 从调用到出现在 logcat 的完整链路。

标准答案

Log.d 等价于 Log.println(LOG_ID_MAIN, DEBUG, tag, msg)，经 printlns → println_native（JNI）进入 native 的 __android_log_buf_write，由 liblog 的 LogWriter 序列化成 logger_entry + payload，通过 /dev/socket/logdw 发给 logd。logd 的 LogListener 收包后按 lid 写入对应 LogBuffer 的环形缓冲区；logcat 连接 /dev/socket/logdr 订阅，LogReader 先回溯历史再流式推送，客户端按 -v 格式渲染。

加分点

▪指出缓冲区由 LOG_ID 决定，而不是由日志级别决定。

▪提到写入端是 socket 而不是字符设备，logcat 读的也是 socket。

## Q2  为什么 Android 5.0 之后没有 /dev/log/main 了？logd 相比 logger 驱动解决了什么？

标准答案

Android 5.0 用用户态守护进程 logd 取代了内核 logger 驱动，原来的字符设备节点随之移除。动机有四点：一是驱动层多缓冲区与并发写入的锁竞争严重；二是权限与隔离只能在驱动里做粗粒度控制，而 logd 可以结合 SELinux、uid/pid 白黑名单做精细管控；三是用户态更容易实现 chatty 折叠、丢弃统计、动态调整缓冲大小；四是内核代码维护成本高，出问题只能靠改内核。

加分点

▪指出兼容性是通过“保留 socket 接口 + 重写 liblog 客户端”完成的，应用层 API 完全没变。

陷阱：回答“为了省内存”。真正的驱动力是权限模型、可维护性与并发性能，不是内存。

## Q3  logcat 有哪些缓冲区？分别存什么？

标准答案

共 7 个：main（应用与多数系统日志）、system（system_server 的 Slog）、crash（Java 未捕获异常栈与 native 崩溃摘要）、events（EventLog 二进制事件）、stats（statsd 指标）、security（安全事件）、kernel（内核日志）。logcat 默认只读 main，需要 -b 显式指定，-b all 会尽可能读取全部。

加分点

▪说明 security 与 kernel 受权限限制，普通 adb shell 未必能读。

▪说明 events/stats 是二进制结构化数据，不是给人读的文本。

## Q4  日志级别有哪几种？F 和 A 有什么区别？

标准答案

V、D、I、W、E、F、A 七级。F 是 FATAL，表示不可恢复的错误；A 是 ASSERT，由 Log.wtf 触发，语义是“本不该发生的事发生了”。两者都会进入崩溃处理流程，区别在于 F 通常由运行时主动报告致命错误，A 是开发者断言失败。

加分点

▪指出 wtf 的全称是 What a Terrible Failure，不是脏话缩写。

▪说明 release 包也应保留 W/E/A，它们是线上问题的主要线索。

## Q5  日志为什么会丢失或被截断？chatty 是什么？

标准答案

三层原因：其一，单条 payload 上限 4068 字节（4096 − 28 字节头），超出被截断；其二，logd 是环形缓冲区，超出容量会淘汰最老条目，高频日志会把关键日志冲掉；其三，logdw 是 SOCK_DGRAM，发送缓冲满时写入失败，日志直接被丢弃。此外还有 chatty 折叠：同一 uid + tag 的高频重复日志（约 5 条 / 10 秒）会被折叠成 “chatty ... expire N lines”，这是去重保护而非故障。

加分点

▪用 logcat -S 的 dropped 字段区分“被淘汰”和“被折叠”。

▪指出 logd 侧没有关闭 chatty 的开关，只能从打印频率入手。

## Q6  logcat -b events 和普通日志有什么区别？

标准答案

events 是 EventLog.writeEvent 写入的二进制结构化数据，格式为 [int32 tag][type+value]...，type 区分 int32、int64、string、list、float；普通日志是 priority + tag + message 的文本。events 字段位置固定、schema 稳定，适合做统计与线上指标；文本日志适合人类阅读与排障。statsd 也消费这类结构化数据。

加分点

▪举例 am_proc_start 这类系统事件，说明它记录的是状态机变迁。

▪指出 events 缓冲区同样受环形淘汰影响，不能当持久化存储。

## Q7  应用能读取其他应用的日志吗？READ_LOGS 权限现状如何？

标准答案

不能。READ_LOGS 属于 signature | privileged | development 级别，普通三方应用无法申请；Android 16 起限制更早（实际从 API 16 就已限制），Android 8.0 又进一步收紧了后台与 SELinux 策略。logd 的 logdr socket 受 SELinux 域隔离，untrusted_app 无法连接读取，logcat 命令在应用进程内执行也拿不到数据。

加分点

▪说明“自己的日志”也只能通过应用内日志框架落文件，不能靠 logcat 读回。

▪提到 debuggable 包 + adb 是开发期唯一可靠方式。

陷阱：说“Android 8.0 移除了 READ_LOGS”。它是被限制，不是被移除，且时间点更早。

# 三  源码与架构（Q8 – Q13）

## Q8  logd 如何保证日志归属不可伪造？

标准答案

写入端通过 Unix domain socket 发送，内核在 sendmsg 时自动填充 SCM_CREDENTIALS（struct ucred：pid、uid、gid），logd 读取该辅助数据作为日志归属，而不是信任 payload 里自报的字段。应用即使伪造 tag 或内容，也无法伪造 uid，因此 chatty 统计、per-uid 限流与安全审计都建立在这个可信凭证上。

加分点

▪指出这也是为什么“日志冒充系统进程”在 SELinux 与凭证双重限制下不可行。

## Q9  一条日志的二进制结构是什么？4068 这个数字怎么来的？

标准答案

logger_entry v4 头 28 字节：len（2）、hdr_size（2）、pid（4）、tid（4）、sec（4）、nsec（4）、lid（4）、uid（4）；payload 为 priority（1 字节）+ tag + '\0' + message + '\0'。整条记录上限 4096 字节，减去 28 字节头即 4068 字节 payload，这是 liblog 与 logd 的硬限制。hdr_size 字段用于版本兼容，未来扩展头时旧读者可以跳过。

加分点

▪指出长日志必须在应用层分段，logd 不做拆分。

▪提到 tag 建议控制在 23 字符内，避免部分工具显示异常。

## Q10  logd 的线程模型是怎样的？日志风暴为什么会拖慢系统？

标准答案

LogListener 用 epoll 监听 logdw，收包后按缓冲区加锁写入 LogBuffer；每个 logcat 客户端对应一个 LogReader 线程；此外还有 LogKlog（读 /dev/kmsg）、LogAudit、LogStatistics、CommandListener 等线程。写路径是集中串行的，所有进程的日志都要经过同一个 logd 进程与同一把缓冲区锁，因此高频日志会造成锁竞争、CPU 占用升高，进而影响整机响应，而不是只影响打印日志的那个应用。

加分点

▪指出读端慢不会阻塞写端：环形缓冲会覆盖旧数据，代价是丢日志。

▪提到线上应做日志限流，而不是靠“反正 logd 会丢”来兜底。

## Q11  logcat 的过滤在哪一侧执行？为什么 --pid 更高效？

标准答案

pid / uid 过滤通过 logger_list 传给 logd，在 LogReader 侧完成，减少跨进程拷贝；tag 过滤与 -e 正则主要在客户端完成，需要先拿到数据再匹配。因此 --pid 在高频场景下更省 CPU 与内存带宽，而大量正则匹配反而会成为 logcat 进程的负担。

加分点

▪提醒 --pid 依赖进程存活，应用重启后 pid 变化需要重新获取。

## Q12  环形缓冲区的淘汰策略是什么？prune 和 dropped 有什么区别？

标准答案

LogBuffer 有两道水位：按大小超过上限时从最老条目开始 prune；按时间超过保留时限时批量裁剪。prune 是正常的内存管理行为，说明旧日志被新日志覆盖；dropped 统计的是写入时因空间或链路问题未能成功入队的记录数，是真正的“丢失”。logcat -S 同时给出两者，判断问题要看 dropped 是否增长。

加分点

▪指出即使 dropped 为 0，也可能因为 prune 导致关键日志已被覆盖，排障要及时抓取。

## Q13  内核日志如何进入 logcat？为什么崩溃重启后还能看到上次的内核日志？

标准答案

printk 写入内核环形缓冲区，logd 的 LogKlog 线程读取 /dev/kmsg，加上标记后写入 logd 的 kernel 缓冲区，logcat -b kernel 即可读取。崩溃或重启后仍能看到，是因为内核把控制台输出写入了 pstore/ramoops（/sys/fs/pstore/console-ramoops-0），logcat -L 就是导出这份上次启动的日志。

加分点

▪指出 pstore 只保留内核侧信息，用户态崩溃要看 tombstone 与 dropbox。

▪提到 dmesg_restrict 会影响普通用户读取内核日志。

# 四  工程实践（Q14 – Q17）

## Q14  release 包如何彻底关闭调试日志？

标准答案

三层手段：一是用 BuildConfig.DEBUG 作为常量开关，R8 会做常量折叠把分支整段删除；二是用 -assumenosideeffects 声明 Log.d/Log.v 无副作用，让 R8 直接移除调用（连字符串拼接一起消失）；三是封装统一 Logger 门面，release 变体提供 no-op 实现，避免业务代码散落 Log 调用。

-assumenosideeffects class android.util.Log {

public static int v(...);

public static int d(...);

}

加分点

▪强调字符串拼接在调用前执行，只有删除调用点才能省下这部分开销。

▪提醒不要 remove Log.e/w，线上仍需要错误线索。

## Q15  日志打印有哪些性能陷阱？

标准答案

常见有五类：一是在 onDraw、onBindViewHolder、循环体内打印，直接放大成百上千倍；二是字符串拼接与大对象 toString 在过滤前就执行；三是用 new Throwable 打印调用栈，构造栈本身开销极大；四是同步写文件或网络，阻塞主线程；五是日志风暴造成 logd 锁竞争与 chatty 折叠，反而丢失关键信息。

加分点

▪提出用条件守卫（isLoggable / DEBUG 常量）或惰性 Supplier，把开销推迟到真正需要时。

## Q16  线上日志系统应该如何设计？

标准答案

按四层设计：采集层分级（I/W/E 常开，D/V 采样或关闭），用令牌桶限流；存储层用本地环形缓冲 + 按大小滚动，崩溃后优先落盘；上报层做采样、压缩、批量与失败重试，区分诊断日志与统计埋点；治理层做字段级脱敏、体积上限、过期清理与合规审计。

加分点

▪指出诊断日志与业务埋点应该走不同通道：前者重上下文，后者重聚合与低开销。

▪提到脱敏要在写入前完成，而不是上报时补救。

## Q17  崩溃、ANR、重启分别去哪里找日志？

标准答案

| 场景 | 入口 | 说明 |
| --- | --- | --- |
| Java 崩溃 | logcat -b crash | FATAL EXCEPTION 栈 |
| Native 崩溃 | /data/tombstones/、logcat -b crash | 完整现场在 tombstone |
| ANR | /data/anr/、dumpsys activity lastanr | 主线程栈与 CPU 使用 |
| system_server 崩溃 | dumpsys dropbox --print | DropBox 归档 |
| 重启 / 内核 panic | pstore、logcat -L | 上次启动的内核日志 |
| 整体现场 | adb bugreport | 一次打包全部状态 |

加分点

▪补充 ApplicationExitInfo 可在应用内拿到历史退出原因，不需要 adb。

# 五  Android 15 与可观测性（Q18 – Q20）

## Q18  Android 15 的日志系统有什么变化？

标准答案

日志系统本身没有结构性变化：Log API、liblog、logdw/logdr 协议、logd 的缓冲区划分与 READ_LOGS 权限模型都保持稳定。变化集中在可观测性外围 —— API 35 新增 ApplicationStartInfo 与 ProfilingManager，FrameTimeline 与 JankStats 持续完善，定位问题的重心从“读文本日志”转向“读结构化 trace 与退出原因”。

加分点

▪主动澄清“Android 15 重构日志系统”是误传，实际重构发生在 Android 5.0（logd 取代 logger 驱动）。

▪能说出权限模型从 API 16 起就已限制，而非某个新版本突然移除。

## Q19  ApplicationStartInfo 与 ProfilingManager 解决什么问题？

标准答案

ApplicationStartInfo 提供启动原因、启动阶段耗时与启动时的进程状态，替代“在 onCreate 里打时间戳日志”的土办法，能区分冷启动、温启动、被系统拉起等场景。ProfilingManager 允许应用请求系统代为采集堆转储、Java/Kotlin 方法追踪与 native 采样，把“抓 trace”从手工操作变成受控 API，减少对 adb 与 root 的依赖。

加分点

▪指出二者的定位是“系统代采 + 结构化结果”，与日志互补而非替代。

## Q20  如何用 logcat 与 Perfetto/FrameTimeline 联合定位卡顿？

标准答案

三步：先用 logcat 定位时间点与业务上下文（哪个页面、哪次请求、哪个 tag 报错），再用 FrameTimeline 判断这一帧超时发生在应用生产、RenderThread 还是 SF 合成，最后用 Perfetto 看具体调度、锁竞争、IO 与 Binder 调用。日志回答“发生了什么”，trace 回答“慢在哪”，两者靠时间戳对齐。

加分点

▪强调先量化（掉帧率、P99 帧耗时）再改代码，改完同场景回归。

▪提到用 Choreographer 的 FrameData 把应用侧与合成侧的时间线对齐。

# 六  考前速查表

| 关键词 | 一句话答案 |
| --- | --- |
| 整体链路 | Log → liblog → logdw → logd → logdr → logcat |
| logd 由来 | Android 5.0 取代 logger 驱动，设备节点 /dev/log/main 消失 |
| 缓冲区 | main / system / crash / events / stats / security / kernel |
| 记录格式 | logger_entry 28B + priority + tag + msg，payload 上限 4068B |
| 归属可信 | SCM_CREDENTIALS 由内核填充 pid/uid/gid |
| chatty | 同 uid+tag 高频重复（约 5 条/10 秒）被折叠 |
| prune vs drop | prune 是淘汰旧日志；dropped 才是真丢失 |
| events | 二进制 [tag][type+value]，适合指标 |
| 持久化 | logpersist / -f -r -n / pstore / bugreport |
| 权限 | READ_LOGS = signature |
| privileged | development |
| 崩溃现场 | crash 缓冲 + tombstone + dropbox |
| Android 15 | 日志栈未变；新增 StartInfo / ProfilingManager |

# A  附录：术语表

| 术语 | 含义 |
| --- | --- |
| liblog | native 日志库，负责序列化并写入 logdw |
| logdw | 写入端 socket，SOCK_DGRAM + SCM_CREDENTIALS |
| logdr | 读取端 socket，logcat 订阅日志流 |
| LogBuffer | logd 中每个缓冲区的环形结构实现 |
| logger_entry | 日志记录的二进制头结构（v4 为 28 字节） |
| chatty | logd 对高频重复日志的折叠机制 |
| EventLog | 结构化二进制事件日志，写入 events 缓冲 |
| pstore | 内核崩溃现场的持久化存储（ramoops） |
| tombstone | native 崩溃的完整现场文件 |

本文基于 Android 15（API 35）的 AOSP 实现整理；不同厂商 ROM 可能调整缓冲区默认大小、logd 白黑名单与持久化策略。