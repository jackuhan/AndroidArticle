原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NDQ3OTI1Mg==&mid=2247483788&idx=1&sn=02e0912399b9d2ab877462006e5c3d42&chksm=f40bf177c37c78612c69f4d98ae89cf9bb37bc63a42d920426c6740dc2d69a16486e566a3cc2

# Android面试笔记12：Perfetto使用详解

公众号：Q先生的奇思妙想 | 作者：Q先生的感恩 | 发布时间：2026-11-16 11:48

![封面图](Android面试笔记12：Perfetto使用详解_img_01.jpg)


Android Perfetto

抓取 · 数据源 · 分析 · 实战场景 · 面试题

Android 官方系统级 trace 平台（替代 systrace / atrace）

涵盖：架构 → 三种抓取方式 → 数据源速查 → UI 与 SQL 分析 → 六大实战场景 → 面试应答

# 一、Perfetto 是什么：架构组成

Perfetto 是 Android 官方统一的系统级 trace 平台（Android 10 起逐步替代 systrace/atrace），覆盖 CPU 调度、图形帧、binder、内存、功耗等数据源，是排查卡顿、启动慢、ANR、功耗问题的首选工具。

| 组件 | 角色 |
| --- | --- |
| traced | 守护进程，收集各数据源（Android 12 起默认运行） |
| traced_probes | 采集系统级数据源（ftrace、/proc、power rails） |
| perfetto（命令行） | 触发抓取、写配置、输出 trace 文件 |
| ui.perfetto.dev | 官方 Web UI：抓取 + 可视化分析（Chrome 打开即可） |
| trace_processor | 本地 SQL 分析引擎（trace 变成可查询数据库） |
| Tracing SDK | 应用/原生库自定义打点（TRACE_EVENT 宏、android.os.Trace） |

·权限：user 版可直接抓基本 trace，无需 root；全量 ftrace、power rails 等需 root/debuggable（车机 eng/userdebug 版一般放开）。

·时钟：trace 内统一 boottime 时钟，可与 dumpsys/logcat 时间戳直接对齐。

# 二、三种抓取方式

## 方式一：Web UI（最常用）

·Chrome 打开 ui.perfetto.dev → Record new trace；

·连接设备（自动 adb，或 Add ADB device 授权）；

·选预设或分类 → Start → 操作设备复现问题 → Stop → 自动加载分析。

## 方式二：命令行一行抓取（面试必会）

# 抓 20 秒, 含常用分类, 输出到设备

adb shell perfetto -o /data/misc/perfetto-traces/trace.pftrace --time 20s \

sched freq idle am wm gfx view binder_driver binder_lock input res dalvik camera hal

adb pull /data/misc/perfetto-traces/trace.pftrace .    # 拖进 ui.perfetto.dev 打开

##

## 方式三：配置文件（可复现、可定制）

adb shell perfetto --txt -c /data/misc/perfetto.cfg \

-o /data/misc/perfetto-traces/trace.pftrace

配置文件示例

# perfetto.cfg

buffers: { size_kb: 65536 fill_policy: RING_BUFFER }

data_sources: {

config { name: "track_event" }                 # 应用自定义打点

}

data_sources: {

config {

name: "linux.ftrace"

ftrace_config {

ftrace_events: "sched/sched_switch"

ftrace_events: "sched/sched_wakeup"

ftrace_events: "power/cpu_frequency"

atrace_categories: "view"

atrace_categories: "gfx"

atrace_categories: "input"

atrace_categories: "am"

atrace_categories: "wm"

atrace_apps: "*"

}

}

}

duration_ms: 15000

#

# 三、数据源与分类速查

| 分类 | 内容 | 典型用途 |
| --- | --- | --- |
| sched / freq / idle | CPU 调度、频点、idle 状态 | 线程跑没跑、被谁抢占、是否降频 |
| view / gfx | measure/layout/draw、RenderThread/HWUI | UI 卡顿定位 |
| surfaceflinger | SF 合成、HWC、latch | 掉帧归因（配合 Frame Timeline） |
| input | IMS 打点（采样→分发→ACK） | 输入延迟、输入型 ANR |
| am / wm | AMS/WMS 生命周期、启动 | 启动耗时、Activity 切换 |
| binder_driver | 内核级 binder 事务 | 跨进程阻塞、锁竞争 |
| dalvik | GC、JIT | 内存抖动导致卡顿 |
| memory / memtrack | RSS、ION/GPU 内存 | 内存泄漏 |
| power / battery_stats | 电流轨、耗电统计 | 待机功耗 |
| camera / hal | HAL 调用 | 相机/HAL 延迟 |

# 四、分析技巧

## 1. UI 分析

·左侧 track：CPU（每核调度）、进程/线程 slice、Frame Timeline、内存曲线。

·Frame Timeline：掉帧分析神器，每帧标注预期 vsync 与实际呈现时间，jank 类型直接给责任方：AppDeadlineMissed / SurfaceFlingerScheduling / DisplayHAL。

·常用操作：W/S 缩放、点击 slice 看 wall time / thread time、展开 slice 参数看 binder 目标进程。

## 2. SQL 分析（trace_processor）

-- UI 中的 Query (SQL) 面板可直接执行

select s.name, s.ts, s.dur, t.name as thread, p.name as process

from slice s

join thread_track tt on s.track_id = tt.id

join thread t using(utid)

join process p using(upid)

where s.name like '%doFrame%' and s.dur > 16.6e6;   -- 超出帧预算的绘制

# 命令行批量跑内置指标

trace_processor_shell --run-metrics android_startup trace.pftrace

# 其他指标: android_frame_timeline / android_mem / android_cpu...

#

# 五、六大实战场景

## 场景 1：掉帧 / 滑动卡顿

抓取: view + gfx + surfaceflinger + input + sched + binder_driver

步骤:

1. UI 看 Frame Timeline, 找出 jank 帧

2. 按 jank 类型归因:

AppDeadlineMissed        → 主线程 slice: 谁超时/被谁抢占 (GC、锁、IO)

SurfaceFlingerScheduling → SF 合成耗时、CLIENT 层比例过高

DisplayHAL               → 面板/HWC 固件问题

##

## 场景 2：冷启动耗时

抓取: am + view + gfx + dalvik + sched + binder_driver

步骤:

1. 点击图标前开始抓取, 稳定后停止

2. 找 am: activity_launch / process start 时间戳, 分三段:

fork+zygote → Application.onCreate → 首帧渲染 (ReportFullyDrawn)

3. 直接出报告: trace_processor_shell --run-metrics android_startup

##

## 场景 3：ANR / 主线程卡死

·抓取 am + binder_driver + sched；

·看主线程 slice 卡在哪个 binder call / 锁 / IO；

·binder slice 点开看 server 端是谁，实现跨进程归因；

·与 /data/anr 的 trace、dumpsys input 交叉验证。

##

## 场景 4：待机功耗

·root/debuggable 增加 power rails 数据源（电流测点）；

·配合 battery_stats、wakeup、suspend 事件；

·定位频繁唤醒源（alarm/wakelock）与 CPU 长期高频。

##

## 场景 5：开机优化（车机常用）

adb shell setprop persist.traced.enable 1     # traced 常驻

抓取: am + view + dalvik + sched

分析: SystemServer 各服务 startService slice、zygote 预加载、首帧时间

##

## 场景 6：应用自定义打点

// Native

#include

TRACE_EVENT("render", "DecodeFrame", "size", size);

// Java (android.os.Trace, 归入 view/gfx 类)

Trace.beginSection("loadConfig");

...

Trace.endSection();

#

# 六、注意事项（踩坑点）

·buffer 溢出：默认 ring buffer 会覆盖旧数据，长时抓取要调大 size_kb 或分段导出。

·分类不能全开：全量 ftrace 本身开销大，会引入额外掉帧，按需选择。

·抓取时机：必须在问题复现过程中抓；抓前确认没有旧 buffer 残留。

·user 版限制：atrace_apps 与部分 ftrace 事件需 root；量产问题一般用 userdebug 复现。

·旧工具关系：systrace 已废弃，atrace 数据源被 perfetto 封装（本质是配置化的 atrace + ftrace）。

# 七、高频面试题详解

### Q1　Perfetto 和 systrace 是什么关系？为什么取代它？

systrace 是 atrace + Python 脚本 + HTML 报告的旧方案，数据源与可视化能力有限、只能看调度与 atrace 打点。Perfetto 是统一平台：守护进程架构、支持 ftrace/atrace/binder/内存/功耗多数据源、Web UI 可在线抓取、trace_processor 支持 SQL 与指标自动化，systrace 已废弃，atrace 被封装为 perfetto 的一个数据源。

【追问链】

·老的 atrace 命令还能用吗？——能（内核 atrace 仍在），但推荐直接用 perfetto。

### Q2　Perfetto 抓取有哪几种方式？各自适用场景？

·Web UI：交互式调试、即时看结果，适合本地开发。

·命令行 perfetto --time + 分类：CI/远程设备、脚本化复现，最常用。

·配置文件（--txt -c）：需要精细控制数据源/buffer/时长，可版本化管理，适合量产问题归档。

【追问链】

·远程设备无 adb 怎么办？——用配置 + 设备端 perfetto 输出，事后 pull；或 UI 通过网络 adb 连接。

### Q3　trace 里怎么区分“线程在跑”和“在等”？

看 slice 的 wall time 与 thread time：wall time 包含等待，thread time 只算实际占用 CPU；再结合 sched 的 Running/Uninterruptible Sleep（D 状态）与唤醒链，判断是等锁、等 binder、等 IO 还是等 vsync。binder 调用可展开看目标进程与事务耗时。

【追问链】

·D 状态多说明什么？——不可中断睡眠，通常是 IO（存储/驱动）阻塞，车机上常见于 eMMC/UFS 或外设。

### Q4　掉帧怎么用 Perfetto 定位到责任方？

看 Frame Timeline：每帧有预期 vsync 与实际呈现时间，超时即 jank，并标注类型。AppDeadlineMissed 说明应用没画完（看主线程 slice）；SurfaceFlingerScheduling 说明 SF 没合成完（看 CLIENT 层比例/GPU 负载）；DisplayHAL 说明硬件侧延迟。再顺着 slice 往前后看依赖关系，即可定位到具体函数与线程。

【追问链】

·jank 类型能自定义扩展吗？——系统侧类型固定，应用可用 Trace 打点补充语义。

### Q5　冷启动分析用哪些分类？怎么分段？

分类用 am + view + gfx + dalvik + sched + binder_driver。分段：进程 fork/zygote → Application.onCreate（含 ContentProvider 初始化）→ Activity onCreate/onStart/onResume → 首帧渲染 → ReportFullyDrawn。可用 am: activity_launch 事件对齐，或直接跑 trace_processor 的 android_startup 指标出结构化报告。

【追问链】

·为什么 ContentProvider 初始化常是瓶颈？——它在 Application.onCreate 之前由系统安装，多 Provider 串行会线性拉长启动。

### Q6　ANR 现场 Perfetto 能提供什么别的工具给不了的信息？

ANR trace 只有某一时刻的线程栈快照，Perfetto 能给出**前因**：主线程被谁抢占了 CPU、在哪个 binder 调用上等了多久、binder 对端在干什么、是否 GC 抖动、是否 IO 阻塞。相当于把“结果快照”变成“时间线”，能定位到真正的根因而不是现场表象。

【追问链】

·trace 里 binder 事务耗时怎么看？——binder_driver 数据源给出 transaction 的发送/接收与阻塞时长，可跨进程串联。

### Q7　量产 user 版上怎么抓 Perfetto？

·基本分类（sched/view/gfx/am）在 user 版可用，无需 root；

·受限数据源（部分 ftrace 事件、power rails）需 debuggable 或 root；

·工程手段：常驻轻量抓取（环形 buffer + 触发保存，如“卡顿自动 dump”）；

·临时方案：push userdebug 固件复现，或加系统埋点 + 日志。

【追问链】

·常驻抓取会不会影响性能？——会，需控制 buffer 与分类，通常只在问题机型上开启并设置触发条件。

### Q8　Perfetto 的 SQL 分析有什么实际价值？

trace 被 trace_processor 转成关系数据库（slice/thread/process/counter 等表），可以批量统计而不是人工看图：例如统计所有超 16.6ms 的 doFrame、按进程汇总 binder 阻塞时长、计算掉帧率、跑内置 metrics（android_startup/android_frame_timeline）。可脚本化，适合做版本间对比与 CI 回归基线。

【追问链】

·数据量大时 SQL 会不会慢？——trace_processor 是列式内存引擎，百万级 slice 查询通常在秒级；超大 trace 建议先裁剪时间窗。

# 附录 A　常用命令速查

# 1. 快速抓取（最常用）

adb shell perfetto -o /data/misc/perfetto-traces/t.pftrace --time 20s \

sched freq idle am wm gfx view binder_driver input

# 2. 配置文件抓取

adb shell perfetto --txt -c /data/misc/perfetto.cfg \

-o /data/misc/perfetto-traces/t.pftrace

# 3. 导出

adb pull /data/misc/perfetto-traces/t.pftrace .

# 4. 指标报告（本地 trace_processor_shell）

trace_processor_shell --run-metrics android_startup t.pftrace

trace_processor_shell --run-metrics android_frame_timeline t.pftrace

# 5. 确认 traced 状态

adb shell getprop persist.traced.enable     # 1 = 已启用

adb shell ps -A | grep traced

# 6. 清理旧 trace

adb shell rm -f /data/misc/perfetto-traces/*.pftrace

# 附录 B　答题模板

1. 定位：Perfetto 是 Android 官方统一 trace 平台（traced/traced_probes + Web UI + trace_processor）。

2. 抓取：UI 在线、命令行分类、配置文件三种；按问题选数据源，不能全开。

3. 分析：UI 看 CPU/slice/Frame Timeline；复杂统计用 SQL 或内置 metrics。

4. 场景：掉帧（jank 归因）、冷启动（三段分解）、ANR（时间线找前因）、功耗（唤醒源）、开机（服务耗时）。

5. 边界：user 版数据源受限，量产靠常驻轻量抓取 + 触发保存。

# 附录 C　一句话杀手锏

·本质：把“某一刻的栈快照”升级成“整条时间线”，能回答谁抢了 CPU、等了谁多久。

·关键能力：Frame Timeline 的 jank 归类，直接把责任分到 App / SF / DisplayHAL。

·效率手段：trace_processor 的 SQL 与 metrics，让性能分析可脚本化、可做版本基线。

·实战顺序：先定问题类型 → 选最小分类集 → 抓 → 看 timeline → 顺依赖链定位到函数。

·替代关系：systrace/atrace 已并入 Perfetto，面试不要再把 systrace 当主方案。