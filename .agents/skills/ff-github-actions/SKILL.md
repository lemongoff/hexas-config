---
name: ff-github-actions
description: 编写、审查 GitHub Actions，追溯失败检查、误触发、跨仓通知或制品缺失，核对预检任务的源码提交、稀疏检出、输入锁及回执。
---

# FF GitHub Actions

从目标仓根目录读 `AGENTS.md`、知识库索引、当前状态和 CI 手册。先查 `.github/workflows/` 里的实际文件和它调用的脚本。离线分析用已有的脱敏日志或本地测试，缺失的运行记录列为待核实。

## 沿事件追踪一次运行

1. 记录事件、来源仓、分支或标签、提交 SHA 和运行次数。依次检查 `on`、分支与路径过滤、作业 `if`、`needs` 及并发取消策略。区分没有触发、依赖跳过、执行失败和发布后通知失败。
2. PR 先对齐 head SHA 和受测合并提交，再从失败的检查定位 run ID、attempt、job 和 step。整场日志未就绪时查对应 job 的脱敏片段，第三方检查保留详情链接。找出第一条失败命令的工作目录、依赖锁、输入和退出码。区分初次失败与重跑结果。
3. 对照 PR、主分支、标签和手动运行分别标明可读凭据、可写目标及产物。复核 Action 固定版本、检出来源和凭据持久化，避免非受信代码接触发布凭据。不要用扩大权限或跳过检查解决失败。

## 按仓选择检查

- **Delivery**。运行 `ruby scripts/test-workflows.rb` 核对 `checks.yml` 与 `contracts.yml`。普通 PR 检查不读取私有兄弟仓。跨仓契约保留指定仓库 main 手动触发及 `delivery-contracts` 环境。`colormatch-preflight.yml` 另按 `docs/ci.md` 核查领取任务、固定源码 SHA、回执归档和失败回调，勿用分支最新提交替代已审核版本。
- **Auth**。`image.yml` 的 main 推送通过检查后可发布 GHCR 镜像。核对镜像摘要与源码，部署仍需另行授权。
- **Center、DataAnalytics 与 GameServer**。前两者查 `acr-release.yml`，后者查 `server-release.yml`。核实同一次构建的全部镜像，再查 FF-Ops 接收结果。GitHub 接受通知只确认已受理。

## 跨仓预检的四份证据

1. **任务**。以 Delivery 为例，先读领取结果的 `sourceCommit`。区分后台已保存版本、`internal/registry/catalog.go` 的内置初值和拟升级提交。
2. **检出与输入**。从目标提交的 `scripts/match3-preview/build.py` 按实际平台列出读取的脚本、媒体及元数据。分别核对 `colormatch-preflight.yml` 的稀疏检出、`internal/preview/snapshot.go` 的归档选择和 `inputs.lock`。逐个比较 Git 对象内容的 SHA-256，标为 `-` 的媒体仍核对存在性。关卡另按归档规则检查。
3. **候选差异**。用 ColorMatch 的 `a7c5edd` 与 `629104f` 演练。前者为受审基线，后者须核查 MatchImporter.cs、IslandGame.Panels.cs、BuildIslandPreview.cs 和 build.py 四份摘要变化。默认 Android 另需 Brand 目录的 3 组 PNG 与 .meta，iOS 只用 MatchSail 一组。即使工作区有文件，也要确认隔离归档能取到。其他提交按实际差异重算。
4. **回执**。对齐同一 run 与 attempt 的任务、上传产物 ID 和摘要、结束回调。缺少证据时报告未知。候选不兼容只说明升级需要复审，保留受审输入锁。

交付时列出触发矩阵、证据路径、未验证的外部步骤和最小修复。审查不触发远程工作流，不重放通知、不发布或修改仓库权限。文档维护遵循 `KBRules.md`。

参考 [GitHub Actions 工作流示例](https://github.com/wshobson/agents/blob/6bd882757248cbe78282d8625b61fec169bf3045/plugins/cicd-automation/skills/github-actions-templates/SKILL.md)和 [OpenAI 失败检查追溯](https://github.com/openai/skills/blob/49f948faa9258a0c61caceaf225e179651397431/skills/.curated/gh-fix-ci/SKILL.md)。离线使用无需获取上游文件。
