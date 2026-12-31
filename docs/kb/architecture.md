# 从来源到快照

[知识库](README.md) · [操作手册](runbook.md)

## 一次加载经过哪些边界

1. `Load` 串行读取调用方给出的 [Source](../../source.go)，按声明顺序合并，最后应用临时内存覆盖。`SetMemory` 和 `ClearMemory` 只改待应用的值，需再次加载才生效。[实现](../../manager.go) · [覆盖失败用例](../../manager_test.go)
2. [解码器](../../decoder.go)把结果写入默认值的深拷贝，拒绝未知字段，可转换部分输入类型。若类型实现 `Validate() error`，解码后还要通过该校验。业务范围限制由配置类型表达。
3. 读取、解码、校验和计算校验和均完成后，[Manager](../../manager.go) 才原子替换快照并通知订阅者。发布前失败保留原快照。第一次加载失败时 `Current` 的布尔值为 `false`。收到回调时新值已发布，回调返回错误不会回滚。修改回调前阅读[已知持锁差异](status.md)。
4. 调用方用 [Snapshot](../../snapshot.go) 读取副本和来源元数据。共享诊断前按[诊断示例](../../README.md#安全诊断)补充项目敏感键，避免记录原始配置。

## 远端变化如何触发重载

[etcd 来源](../../source/etcd/source.go)读取单个键的 YAML，记录该键的 `ModRevision`。已有 revision 时从下一版开始监听。首次 `Load` 成功后再启动 `Watch`，才有这条起始依据。收到有效事件会重新读取全部来源，避免仅用某个键的事件替代完整快照。

调用方负责关闭 etcd 客户端，并读取 `Manager.Watch` 返回的只读错误通道。全部监听退出后由 Manager 关闭通道。监听返回错误或关闭时核对 context 与 revision。单个来源的监听已结束时，不能仅凭进程仍存活推断后续变更会被接收。[事件处理](../../manager.go) · [provider](../../source/etcd/source.go)
