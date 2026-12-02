## Agent 协作指南

- 复杂任务、任务委派或 Goal 执行：[任务编排](reference/orchestration.md)
- 创建子 Agent 或重大技术决策：[模型路由](reference/model-routing.md)
- 并行修改文件或创建 Worktree：[工作空间](reference/workspace.md)
- 测试、审查或 Goal 验收：[质量验证](reference/verification.md)
- 未特别指定保存位置时，临时文件统一放在项目根目录 `tmp/`，按需创建。

## Agent skills

### Issue tracker

Issue 和规格以本地 Markdown 文件存放在 `.scratch/`。见 `docs/agents/issue-tracker.md`。

### Triage labels

使用默认的五个分类标签。见 `docs/agents/triage-labels.md`。

### Domain docs

使用单上下文布局。见 `docs/agents/domain.md`。
