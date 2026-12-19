被 90% 性能开发者忽略的 Perfetto 功能：Trigger 触发器

https://mp.weixin.qq.com/s/W-BngsRQlz9zAceWJA-hpA
## 背景

正常情况下Perfetto抓取的命令一般如下：

```
cat config.txtpb | adb shell perfetto -c - --txt -o /data/misc/perfetto-traces/trace.pftrace
```

相关的config内容为如下：

```
buffers {  size_kb: 65536  fill_policy: DISCARD}buffers {  size_kb: 4096  fill_policy: DISCARD}data_sources {  config {    name: "linux.ftrace"    ftrace_config {      ftrace_events: "raw_syscalls/sys_enter"      ftrace_events: "raw_syscalls/sys_exit"      ftrace_events: "power/gpu_frequency"      atrace_apps: "com.example.virtualscreendemo"      symbolize_ksyms: true      disable_generic_events: true    }  }}data_sources {  config {    name: "linux.process_stats"    target_buffer: 1    process_stats_config {      scan_all_processes_on_start: true    }  }}duration_ms: 10000
```

这里perfetto开始抓取靠Perfetto手动启动和结束抓取是靠duration\_ms的时间控制结束。

也就是正常情况下的Perfetto抓取开始和结束的控制情况：

开始：手动调用Perfetto命令抓取 

结束：靠config中的duration\_ms限制

明显这个抓取方式局限性是比较多的，要求用户手动抓取而且时间一到就停止。 

如果现在有如下需求：

 想要由app程序（没有shell权限无法直接运行Perfetto命令）可以在程序中动态控制抓取时机，而且结束的时机也是可以由app程序动态控制，这种应该如何实现呢？

在这里插入图片描述(assets/image_002_ec58783ae19a.png

在这里插入图片描述

这个需求的实现就是我们要讲解的触发器部分内容。

## 触发器

在正常条件下，trace 会话的生命周期与 `perfetto` 命令行客户端的调用简单匹配：当 TraceConfig 传递给 `perfetto` 时 trace 数据采集开始，当 `TraceConfig.duration_ms` 已经过去或命令行客户端终止时结束。

Perfetto 支持基于触发器的替代启动或停止 trace 模式。总体思想是在 trace 配置本身中声明：

- 一组触发器，它们只是自由形式的字符串。

- 给定触发器是否应该导致 trace 启动或停止，以及启动/停止延迟。

为什么要使用触发器？为什么不能在需要时直接启动 perfetto 或 kill（SIGTERM）它？所有这一切的基本原理是安全模型：在大多数 Perfetto 部署中（例如，在 Android 上），只有特权实体（例如，adb shell）可以配置/启动/停止 trace。应用程序在这方面是非特权的，它们无法控制 trace。

触发器提供了一种让非特权应用程序以有限方式控制 trace 会话生命周期的方法。概念模型是：

- 特权 Consumer（参见 *服务模型*），即通常被授权启动 trace 的实体（例如，Android 中的 adb shell），预先声明 trace 的可能触发器名称及其将执行的操作。

- 非特权实体（任何随机应用程序进程）可以激活这些触发器。非特权实体对触发器将执行的操作没有发言权，它们只是传达事件已发生。

触发器可以通过命令行工具发出信号：

`/system/bin/trigger_perfetto "trigger_name"`

（或者也可以通过启动一个仅使用配置中的 `activate_triggers: "trigger_name"` 字段的独立 trace 会话）

本质这里trigger\_perfetto也是调用api

```
perfetto::Tracing::ActivateTriggers
```

有两种类型的触发器：

**启动开始触发器**

启动触发器允许仅在发生某些重大事件后才激活 trace 会话。传递具有 `START_TRACING` 触发器的 trace 配置会导致 trace 会话保持空闲（即不记录任何数据），直到触发器被击中或 `trigger_timeout_ms` 超时被击中。

`duration_ms` 和触发的 trace 不能同时使用。

示例配置：

`# 如果击中 "myapp_is_slow"，trace 开始记录数据并将在`\
`# 5 秒后停止。`\
`trigger_config {`\
  `trigger_mode: START_TRACING`\
  `triggers {`\
    `name: "myapp_is_slow"`\
    `stop_delay_ms: 5000`\
  `}`\
 `# 如果没有触发器被击中，trace 将在 30 秒后结束而不记录任何数据`\
  `trigger_timeout_ms: 30000`\
`}`

`# 配置的其余部分照常。`\
`buffers { ... }`\
`data_sources { ... }`

**停止触发器**

STOP\_TRACING 触发器允许在触发器被击中时过早地完成 trace。在此模式下，trace 在调用 `perfetto` 客户端时立即启动（就像在正常情况下一样）。触发器充当过早完成信号。

这可以用于以飞行记录器模式使用 perfetto。通过启动一个在 `RING_BUFFER` 模式下配置缓冲区并使用 `STOP_TRACING` 触发器的 trace，trace 将被循环记录并在检测到罪魁祸首事件时完成。这对于根本原因在最近过去的事件（例如，应用程序检测到滚动缓慢或丢失帧）是关键。

示例配置：

`# 如果击中 "missed_frame"，trace 将在 1 秒后停止。`\
`trigger_config {`\
  `trigger_mode: STOP_TRACING`\
  `triggers {`\
    `name: "missed_frame"`\
    `stop_delay_ms: 1000`\
  `}`\
 `# 如果没有触发器被击中，trace 将在 30 秒后结束。`\
  `trigger_timeout_ms: 30000`\
`}`

`# 配置的其余部分照常。`\
`buffers { ... }`\
`data_sources { ... }`

## 实战验证部分

第一步：准备jank\_capture-start.pbtxt

准备一个开始抓取的触发器，添加如下代码到jank\_capture-start.pbtxt

```
#省略trigger_config {  trigger_mode: START_TRACING  triggers {    name: "myapp_is_slow"    stop_delay_ms: 5000  }  trigger_timeout_ms: 30000   # 30s 内没人点，就不带数据结束}
```

当然停止Perfetto抓取的触发器也一样，添加如下代码：

```
# --- Stop on trigger: GlobalJankDetector -> PerfettoTrigger.trigger("jank_stop") ---trigger_config {  trigger_mode: STOP_TRACING  trigger_timeout_ms: 300000        # safety net: stop after 5 min even if no jank  triggers {    name: "jank_stop"    stop_delay_ms: 5000             # keep recording 5s after the jank    max_per_24_h: 100  }}
```

第二步：启动相关的perfetto命令，但是这个时候 trigger\_mode: START\_TRACING其实是空转，需要等触发

```
adb shell perfetto --txt -c /data/misc/perfetto-configs/jank_capture-start.pbtxt -o /data/misc/perfetto-traces/trace.perfetto-trace -d8325
```

这里返回的8325是Perfetto命令进程的进程号。

如何不触发30s后Perfetto也会自动停止，但是trace.perfetto-trace大小为0。

```
test@test:~$ adb shell ls -l /data/misc/perfetto-traces/trace.perfetto-trace-rw------- 1 shell shell 0 2026-10-08 11:29 /data/misc/perfetto-traces/trace.perfetto-trace
```

如果有触发器进行触发，那么Perfetto就会真实的抓取，最后抓取的trace.perfetto-trace文件就是有对应大小的。

触发抓取：

```
adb shell trigger_perfetto "myapp_is_slow"
```

注意要使用trigger\_perfetto命令，而且名字一定要和上面config的名字匹配都是myapp\_is\_slow，如果代码的话就可以调用接口：

```
perfetto::Tracing::ActivateTriggers比如：perfetto::Tracing::ActivateTriggers({"trigger2", "trigger1"}, 10000);
```

查看一下最后的Perfetto抓取的trace文件大小：

```
test@test:~$ adb shell ls -l /data/misc/perfetto-traces/trace.perfetto-trace-rw------- 1 shell shell 4670341 2026-10-08 11:33 /data/misc/perfetto-traces/trace.perfetto-trace
```

更多vip性能优化干货独享知识清单课表讨论请点击如下链接：

为什么性能优化是必学课？这些优化成果就是答案

[安卓系统性能优化高级实战开发专题发布啦](https://mp.weixin.qq.com/s?__biz=MzkzOTQ4NDUyNg==\&mid=2247495662\&idx=1\&sn=034d778503708ba2213f7690d5c07b9a\&scene=21#wechat_redirect)

面试题讨论，及面试定制指导上岸fw工程师服务，课程优惠购买成为vip学员进入vip群，积极讨论各种行业难点痛点疑难问题，答疑服务等。

请联系马哥
