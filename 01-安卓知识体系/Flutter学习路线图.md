学习路程Android-Guide

### Flutter学习路线图

* [Flutter开发者文档](https://flutter.cn/docs/get-started/install/windows)
* [Flutter实战](https://book.flutterchina.club/chapter2/first_flutter_app.html)
* [Flutter核心技术与实战](https://www.kancloud.cn/alex_wsc/flutter_demo/1570992)（已完成）
* [闲鱼Flutter系列](https://www.yuque.com/xytech/flutter)
* [Dart Flutter入门实战视频教程](https://www.bilibili.com/video/BV1S4411E7LY?p=31&t=1842)
* https://github.com/CarGuo/gsy_flutter_book
* Flutter移动电商实战(已完成)
* [实战携程网App](https://coding.imooc.com/class/321.html)
* [BiliBili实战]()
* [慕课网架构师课程-阶段4混合开发Flutter篇章]()

### 文章输出 

所有的已经学习的资料都会进行文章或者xmind脑图的记录。文章输出路径：

[输出](输出文章)

建仓

对应自己需要学习的知识体系和所需要阅读的文章、学习的方向总是没有一个重点。所以打算建仓来记录自己的学习历程。

仓库会不断的收录看到的博文或者视频。然后进行分类记录

---

## 面试追问补充：Flutter 学习路线

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：Flutter 学习路线 的核心抽象是什么，边界在哪里？**  
**答：** 先给出职责与数据/线程边界，再说明它与相邻层的契约；工程上关注版本差异、失败模式和可观测性，避免只背 API。

**问 2：如果出现性能或稳定性问题，如何定位？**  
**答：** 建立“现象→指标→调用链→最小复现→修复→回归”闭环，优先用 Perfetto、日志、trace、heap dump 或网络抓包确认证据，并区分平均值与 P95/P99 长尾。

**问 3：有哪些容易被忽略的边界条件？**  
**答：** 重点检查生命周期重建、进程被杀、并发取消、异常传播、低内存/弱网、厂商差异和 API level 兼容；任何缓存、重试或异步回调都必须有上限和清理策略。

**问 4：方案如何做取舍和灰度？**  
**答：** 比较复杂度、包体/功耗、可回滚性、维护成本和安全面；通过 feature flag、分阶段发布、崩溃/ANR/耗时监控验证，异常时能快速关闭或回退。

**问 5：面试官继续追问实现细节时怎么答？**  
**答：** 沿“入口 API→关键数据结构→线程模型→系统调用→失败处理”展开，明确哪些是源码事实、哪些是项目经验，并给出一个可执行的验证实验。

### 针对本章的深入方向
- 结合本章已有内容补充：Dart、渲染、状态管理、原生互操作与工程化。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

