原文地址：http://mp.weixin.qq.com/s?__biz=MzY5NTI4MzA1Mw==&mid=2247487866&idx=1&sn=e24dd1eef2a71f96268ed101e741cade&chksm=f47f2d78c308a46e5d7a6aeceb91c4c24c1d4d37495e74036a1c3b1221fa9a4c55342ba24468

# 高通8397量产架构实战3：8屏、12路Camera和7B Agent需要多少算力、带宽与内存

公众号：AI架构前哨 | 作者：AI架构前哨 | 发布时间：2026-07-31 12:32

![封面图](高通8397量产架构实战3：8屏、12路Camera和7B_Agent需要多少算力、带宽与内存_img_02.jpg)


📖 **导读｜先给判断：参考座舱R1选择8397，不是因为一张TOPS表，而是8屏、12路Camera、四音区和端侧Agent同时争用DDR、I/O、热与QoS以后，平台仍要保住仪表、CMS/RVC、DMS和电话。** TOPS只描述某类NPU运算峰值，量产座舱需要的是异构系统在最坏合法并发下的可持续余量。

![](高通8397量产架构实战3：8屏、12路Camera和7B_Agent需要多少算力、带宽与内存_img_01.jpg)

我先给一个真实得不能再真实的瞬间。

车辆正在导航，仪表、HUD、双CMS和DMS持续运行；蓝牙电话刚接通，ECNR与Audio Route完成切换；驾驶员紧接着挂入R挡，四路AVM开始拉流、拼接并抢占中控；后排双屏还在播放，端侧Agent正在生成答案。

这些功能单独测，可能全部通过。

组合到同一个500ms时间窗里，系统却可能出现：RVC首帧变慢、中控掉帧、电话破音、CMS抖动、Agent卡住，最后再来一次热降频。

很多团队第一反应是：NPU不够，换更大TOPS。

**但最先爆掉的往往不是NPU，而是Buffer、DDR搬运、接口聚合、跨VM Copy和热稳态。**

第②篇已经回答了“车型究竟要什么”，把12个场景冻结成产品合同。第③篇只回答下一层问题：这些合同会消耗多少资源，哪些资源必须被P0链路提前保留。我们不把所有Feature峰值粗暴相加，而是选择一个“最坏但合法”的并发，分别计算Display、Camera、Audio、AI、Memory、I/O和Thermal，最后再做平台预选。

约25分钟阅读 · 6本资源账 · 20组可复核计算读完能独立计算Frame Buffer、DSI/DP与CSI链路、Camera/Display搬运、Audio周期、模型权重和KV Cache，并建立一份可用于芯片选型的Workload Model。