---
name: ff-go-concurrency
description: 排查或设计 Go 的锁、回调、goroutine、工作队列和取消机制。用于阻塞、死锁、竞争、退出泄漏或并发回归。
---

# Go 并发与生命周期

先读 [AGENTS.md](../../../AGENTS.md) 中的并发契约。按一次请求、重载或退出过程列出持锁顺序、状态可见时刻、通知顺序和负责收尾的 goroutine。

## 证明风险

- 对锁内间接调用逐层检查 defer 的释放点。分别跟踪订阅锁、更新锁与实际回调；回调能取消订阅不等于能同步重入更新。画出谁在等待谁。
- 对 channel 检查关闭权、缓冲上限、生产速度、取消分支和消费者提前退出。明确队列满时是背压、拒绝还是丢弃，沿用已确认的处理语义。
- 读写共享快照时检查嵌套 map、切片与指针的所有权。调整锁范围时同时验证版本顺序、失败回滚、并发通知及 panic 隔离，避免通过无界启动 goroutine 掩盖阻塞。

## 验证

用通道或屏障安排确定顺序，分别等待进入、放行和退出。用例设置有界超时与清理路径。回调场景至少区分取消订阅、慢消费者和同步重入。可能永久阻塞的复现放入可终止的独立测试进程。

在对应包执行选定回归用例后，用 `go test -race -count=1 .` 复查共享访问。竞态检测器无法证明无死锁，另需记录哪条等待链已被打断及如何验证退出。

方法参考 [wshobson/agents · go-concurrency-patterns](https://github.com/wshobson/agents/blob/6bd882757248cbe78282d8625b61fec169bf3045/plugins/systems-programming/skills/go-concurrency-patterns/SKILL.md)。
