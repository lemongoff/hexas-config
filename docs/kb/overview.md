# 给进程接入配置

[知识库](README.md) · [实现与约束的差异](status.md)

这是供 Go 进程导入的库。调用方提供类型、默认值和校验逻辑，通过 `Manager[T]` 获取当前配置。库把不同来源合并为一个可读取的快照。最小接入见[静态配置](../../README.md#静态配置)，可运行的例子见 [TestManagerLoadsOrderedSourcesAndDetachesSnapshots](../../manager_test.go)。

## 何时建立独立的 Manager

按可以一起更新、一起失败的配置划分。监听地址、连接参数与服务发现属于启动配置。区服策略和活动开关若来自远端，交给独立的运行时 Manager。合并在同一实例中会使后加入的来源能够覆盖已有键。[设计边界](../../AGENTS.md#设计边界)和[合并实现](../../manager.go)给出依据。

需要业务审批、审计或旧版接口时先对照[明确不支持的范围](../../README.md#明确不支持)。当前可本地验证库和 provider 的构造，真实集群行为见[验证边界](runbook.md)。
