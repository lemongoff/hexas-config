# 本地构建与验证

[知识库](README.md) · [接入示例](../../README.md)

## 2026-12-31 已验证

在仓库根目录使用 [Go 1.24.0](../../go.mod)，依赖已缓存。以下命令在 macOS arm64 通过。`go build ./...` 编译库，本仓没有需要启动的独立服务。

```sh
go version
go build ./...
go vet ./...
go test -race ./...
git diff --check
```

[CI](../../.github/workflows/go.yml)在 main 推送和针对 main 的 PR 上执行 vet 和竞态测试。根包用例覆盖加载顺序、失败保留旧值、快照隔离、回调取消和脱敏。请单独核对[回调覆盖缺口](status.md)。

## 本轮未验证

- `go fmt ./...` 会重写源码。本次只整理文档，未执行格式化。完整要求见[工程约束](../../AGENTS.md)。
- 在业务模块安装或升级依赖会更改其模块文件，见[安装说明](../../README.md#安装)。未修改任何下游依赖或上线配置。
- [etcd 测试](../../source/etcd/source_test.go)使用空客户端验证构造参数。真实集群上的变更通知、压缩后的恢复、断线和调用方退出行为均未联调。
