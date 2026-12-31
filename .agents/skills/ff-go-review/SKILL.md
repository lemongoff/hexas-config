---
name: ff-go-review
description: 审查 Go 服务、库或生成器的 API、错误语义、资源释放和上下文传播。适用于 Go PR 审查及接口重构。
---

# Go 代码与接口审查

读 [AGENTS.md](../../../AGENTS.md) 和变更目录最近的 go.mod。在该目录用 `go env GOMOD GOWORK` 确认真实模块。优先按本仓既有框架和生成边界审查，Hexas 的定制实现以本仓 ai/ 说明为准。

## 跟一条调用链

- 从调用方找到入口、存储或 RPC 和返回结果。标出授权范围、超时和每一处副作用。关注调用方是否能区分未找到、拒绝、取消、超时和已提交但回执丢失。
- 核对 context 是否传入实际阻塞调用，派生的取消函数、rows、响应体、事务和后台任务由谁关闭。检查提前返回与重试路径。事务完成前避免向调用方宣称成功。
- 逐项追踪跨请求复用的 map、slice、指针和缓存键。核对拷贝边界、租户隔离与并发访问。检查错误包装是否保留 errors.Is 或 errors.As 所需信息，日志和外部响应是否暴露私有值。
- 新增接口前找出真实消费者及替代实现。确认零值、nil、JSON 缺失字段和旧版本兼容含义。涉及协议时从契约源审查，避免只修生成文件。

按严重程度列出有具体触发条件、位置和影响的发现，每项给一个最小验证步骤。对未证实的风险给出判断条件。

方法参考 [affaan-m/ECC · golang-patterns](https://github.com/affaan-m/ECC/blob/e6e43109fa6c1226ccdfa479bb968d3fa311b21e/skills/golang-patterns/SKILL.md)。
