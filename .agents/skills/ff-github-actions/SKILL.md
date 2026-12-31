---
name: ff-github-actions
description: 在 FF 仓库编写、审查 GitHub Actions 工作流，或定位 CI 失败、误触发、制品缺失及跨仓通知问题时使用。重点核对触发条件、作业授权和产物来源。
---

# FF GitHub Actions

从目标仓根目录读 `AGENTS.md`、知识库索引、当前状态和 CI 手册。先查 `.github/workflows/` 里的实际文件和它调用的脚本。离线分析用已有的脱敏日志或本地测试，缺失的运行记录列为待核实。

## 沿事件追踪一次运行

1. 记录事件、来源仓、分支或标签、提交 SHA 和运行次数。依次检查 `on`、分支与路径过滤、作业 `if`、`needs` 及并发取消策略。区分没有触发、依赖跳过、执行失败和发布后通知失败。
2. 找出第一条失败命令的工作目录、依赖锁文件、输入和退出码。核对上一步输出的名称与作用域。用相同提交的本地测试缩小范围，保留失败用例和修复后结果。
3. 对照 PR、主分支、标签和手动运行分别标明可读凭据、可写目标及产物。复核 Action 固定版本、检出来源和凭据持久化，避免非受信代码接触发布凭据。不要用扩大权限或跳过检查解决失败。

## 按仓选择检查

- **Delivery**。运行 `ruby scripts/test-workflows.rb` 核对 `checks.yml` 与 `contracts.yml`。普通 PR 检查不读取私有兄弟仓。跨仓契约保留指定仓库 main 手动触发及 `delivery-contracts` 环境。`colormatch-preflight.yml` 另按 `docs/ci.md` 核查领取任务、固定源码 SHA、回执归档和失败回调，勿用分支最新提交替代已审核版本。
- **Auth**。`image.yml` 的 main 推送通过检查后可发布 GHCR 镜像。核对镜像摘要与源码，部署仍需另行授权。
- **Center、DataAnalytics 与 GameServer**。前两者查 `acr-release.yml`，后者查 `server-release.yml`。核实同一次构建的全部镜像，再查 FF-Ops 接收结果。GitHub 接受通知只确认已受理。

交付时列出触发矩阵、证据路径、未验证的外部步骤和最小修复。审查不触发远程工作流，不重放通知、不发布或修改仓库权限。文档维护遵循 `KBRules.md`。

参考 [GitHub Actions 工作流示例](https://github.com/wshobson/agents/blob/6bd882757248cbe78282d8625b61fec169bf3045/plugins/cicd-automation/skills/github-actions-templates/SKILL.md)。离线使用无需获取上游文件。
