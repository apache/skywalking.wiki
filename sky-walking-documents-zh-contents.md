# sky-walking中文文档

## 前言
从3.0开始，我们将提供完整的中文文档。方便国内的使用者。

* 全自动探针监控，**不需要修改应用程序代码**。[查看支持的中间件和组件库列表](https://github.com/wu-sheng/sky-walking/wiki/3.0-supported-list)
* 支持手动探针监控, 提供了支持OpenTracing标准的SDK。覆盖范围扩大到OpenTracing-Java 0.30.0支持的组件。[查看OpenTracing组件支持列表](https://github.com/opentracing-contrib/meta)
* 自动监控和手动监控可以同时使用，使用手动监控弥补自动监控不支持的组件，甚至私有化组件。
* 纯Java后端分析程序，提供RESTful服务，可为其他语言探针提供分析能力。
* 高性能纯流式分析。
* 对应的WEB页面由单独的工程进行发布，参考[wu-sheng/sky-walking-ui](https://github.com/wu-sheng/sky-walking-ui)
* QQ群：392443393

## 贡献者列表
* 吴晟 [@wu-sheng](https://github.com/wu-sheng) 
* 张鑫 [@ascrutae](https://github.com/ascrutae) 
* 谭真 [@mircoteam](https://github.com/mircoteam)
* 徐妍 [@TastySummer](https://github.com/TastySummer)
* 彭勇升 [@pengys5](https://github.com/pengys5)
* 戴文
* 柏杨 [@bai-yang](https://github.com/bai-yang)
* [其他贡献者](https://github.com/wu-sheng/sky-walking/graphs/contributors)

（以加入团队时间排序）

## 典型功能截图
- 基于Spring Cloud的应用集群，探查应用拓扑关系，调用方向以及调用流量
<img src="https://sky-walking.github.io/page-resources/3.1/topological_graph.png?forceUpdate=0"/>

- 基于Dubbo/Motan的应用集群，探查应用拓扑关系，调用方向以及调用流量
<img src="https://sky-walking.github.io/page-resources/3.1/topological_graph_test_project.png?forceUpdate=0"/>

- 分布式调用链查询
<img src="https://sky-walking.github.io/page-resources/3.1/trace_segment.png"/>

- 追踪点明细信息
<img src="https://sky-walking.github.io/page-resources/3.0/span.png" />

## 入门阅读资料
由于APM和分布式追踪对于很多使用者是全新的概念，强烈建议阅读以下资料，将有助于理解相关概念：
* [OpenTracing中文版](https://github.com/opentracing-contrib/opentracing-specification-zh)