## 什么是FlinkX
**FlinkX**是袋鼠云内部广泛使用的基于flink的分布式离线数据同步框架，实现了多种异构数据源之间高效的数据迁移。不同的数据源头被抽象成不同的Reader插件，不同的数据目标被抽象成不同的Writer插件。理论上，FlinkX框架可以支持任意数据源类型的数据同步工作。作为一套生态系统，每接入一套新数据源该新加入的数据源即可实现和现有的数据源互通。
<div align=center>
    <img src=https://github.com/DTStack/flinkx/blob/1.8.3/docs/images/template.png width=400 />
</div>
在底层实现上，FlinkX依赖Flink，数据同步任务会被翻译成StreamGraph在Flink上执行，工作原理如下图：
<div align=center>
    <img src=https://github.com/DTStack/flinkx/blob/1.8.3/docs/images/diagram.png width=600 />
</div>
