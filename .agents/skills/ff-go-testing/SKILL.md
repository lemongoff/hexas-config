---
name: ff-go-testing
description: 为 Go 包选择单测、表驱动用例、模糊测试、基准及竞态验证。用于新增测试、复现缺陷或评估性能变化。
---

# Go 测试与性能验证

先读[本仓入口](../../../AGENTS.md)，核对 Go 版本、最近的 go.mod 和工作区。Center 的服务模块在 Server/，FF-GameServer 在仓根，Hexas 根模块和 tools/goctl 要分别验证。遇到本仓专用构建标签或生成前置条件，优先使用仓内手册。

## 选择验证方式

- 纯函数和解析器用具名子测试，覆盖缺失值、零值、边界和无效输入。对可逆编码增加往返不变量，对过滤逻辑核对拒绝项。模糊测试先固定种子用例，在独立包里限定时间，再把最小失败样例纳入回归。
- 服务测试从公开入口断言响应和持久化副作用。隔离时钟、外部依赖与存储，使用 t.Cleanup 回收。使用进程级环境变量或全局注册表的用例避免并行互相污染。
- 性能问题用相同工具链、输入规模、并发度和 CPU 设置比较多次基准值。基准夹具与计时循环分离，同时记录每次分配和吞吐。

## 从单测提取模糊测试的断言

对单向转换分别检查任意输入的健壮性与合法输入的业务性质。以 FF-DataAnalytics 的 `internal/chdb/layout_test.go` 为例，保留 `FuzzSQLDoesNotPanic` 的畸形输入覆盖，从 `TestSQLIdentifierMappingPreservesValues` 提取以下语义验证。

1. 用输入决定合法标识符、字符串和注释，按 SQL 上下文转义后填入固定模板。分别拼出原文与预期结果，避免用被测函数计算期望。
2. 断言只改目标库名，注释和字面量原样保留。再次映射结果不变，dev 空前缀下整条 SQL 与原文一致。
3. 用最小失败语料和工具输出的 `-run` 名称在同一模块重放。影响输入的字典、种子和环境一并固定，确保普通测试能复现。

## 复验

在待测包目录先检查 `go test -count=1 .` 是否真正命中测试。复现时用 `-run` 选择已存在的用例，按需加 `-race`。性能检查可运行 `go test -run '^$' -bench . -benchmem -count=5 .`，确认基准不会访问真实外部资源。最后按仓库要求扩大范围，单列因环境或构建标签跳过的验证。

方法参考 [affaan-m/ECC · golang-testing](https://github.com/affaan-m/ECC/blob/e6e43109fa6c1226ccdfa479bb968d3fa311b21e/skills/golang-testing/SKILL.md)。
