# Issue 追踪：本地 Markdown

本仓库的 issue 和规格以 Markdown 文件存放在 `.scratch/`。

## 约定

- 每个功能使用一个目录：`.scratch/<feature-slug>/`。
- 规格文件为 `.scratch/<feature-slug>/spec.md`。
- 每个实现任务单独存为 `.scratch/<feature-slug>/issues/<NN>-<slug>.md`，从 `01` 开始编号，不使用合并的任务文件。
- 在每个 issue 文件顶部附近用 `Status:` 行记录分类状态（角色对应的字符串见 `triage-labels.md`）。
- 评论和对话历史追加到文件末尾的 `## Comments` 标题下。

## 当技能要求“发布到 issue 追踪器”时

在 `.scratch/<feature-slug>/` 下创建新文件；目录不存在时先创建目录。

## 当技能要求“获取相关任务”时

读取指定路径的文件。用户通常会直接提供路径或 issue 编号。

## Wayfinding 操作

供 `/wayfinder` 使用。**地图**是一个文件，每个任务对应一个**子文件**。

- **地图**：`.scratch/<effort>/map.md`，包含 Notes、Decisions-so-far 和 Fog 正文。
- **子任务**：`.scratch/<effort>/issues/NN-<slug>.md`，从 `01` 开始编号，正文记录问题。`Type:` 行记录任务类型（`research`、`prototype`、`grilling` 或 `task`）；`Status:` 行记录 `claimed` 或 `resolved`。
- **阻塞**：在文件顶部附近写 `Blocked by: NN, NN`。列出的每个文件都为 `resolved` 时，任务解除阻塞。
- **前沿**：扫描 `.scratch/<effort>/issues/`，找出开放、未阻塞且未认领的文件；按编号选择第一个。
- **认领**：开始工作前设置 `Status: claimed` 并保存。
- **解决**：在 `## Answer` 标题下追加答案，设置 `Status: resolved`，再向 `map.md` 的 Decisions-so-far 追加上下文指针（摘要和链接）。
