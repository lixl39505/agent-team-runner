# 主机集成与跨调用交互研究

检索日期：2026-12-01。以下主机能力为所引文档所述，不代表本机已安装版本；未安装、运行或验证任何产品。GitHub `main` 为移动目标，不能当作特定发布版本。

## 结论与边界

**事实**：MCP 是接口/传输协议，stdio 服务可以由主机作为子进程启动，不要求系统 daemon；CLI 是入口，同样可以连接一个跨调用存活的按需 owner。**推断**：要在主 Agent 问用户期间保留 *同一个未答复 ACP JSON-RPC 请求*，必须有进程继续持有原连接、请求 ID 和待答上下文；仅将会话 ID 写入磁盘、下次重启并恢复会话，并不能证明原请求仍存在。进程退出、连接关闭、超时或取消应显式报告原请求已失效，不能假装续答成功。传输层通知是否能送达、被展示和触发模型新一轮行动是三件事；没有找到三种主机都保证通知能唤醒已结束主对话的证据。

| 候选 | 接口与运行负担（推断） | 生命周期边界 |
|---|---|---|
| CLI + Skill | 主机可运行命令并遵循交互说明；首次调用按需启动本机 owner，短 CLI 走本地 IPC；无需开机服务。 | owner 至少活到待答请求结束；主机命令沙箱/进程清理可能影响脱离的子进程，须逐主机实测。 |
| stdio MCP | 主机启动 MCP 子进程并暴露工具；可在同一进程内承载 ACP owner。无需系统 daemon。 | 存活限于主机保留 MCP 进程与连接的时期；重连/重启后原 pending 不自动恢复。也可转接独立按需 owner，增加 IPC。 |
| 独立按需 worker | 第一次启动，提供本机受限 IPC、任务索引和空闲退出；CLI/MCP 均可作为薄入口。 | 等待用户时不能因为普通空闲 TTL 退出；需检测崩溃、清理过期租约。 |
| 常驻服务 | 主机之外长期持有连接，允许多入口/任务共享；额外的安装、启动、更新及空闲资源管理。 | 同样无法保证崩溃后重建一个原有 in-flight 请求。 |

## 候选交互契约（设计推断，非已选架构）

1. `start(target, profile, cwd, prompt)` 返回不可猜测的 `task_id`，以及 `running`、`needs_input`、`completed`、`failed`、`cancelled` 之一。耗时过程可按需 `status(task_id, cursor)` 读取状态、事件和日志增量，返回稳定游标，避免依赖推送。
2. 遇到权限请求时保留原 ACP 请求及其候选 option ID，返回 `request_id`、请求类型、可读动作/目标和原始可用选项；普通提问返回问题、允许的回答类型及关联 ID。主 Agent 将请求转达给用户，并在其回答后调用 `respond(task_id, request_id, answer)`。回答须对应同一存活请求；权限选择映射回原 option ID，拒绝/取消不可被解释为批准。普通自由文本不应冒充权限选择。
3. `respond` 可返回新的待答请求、运行中或结果；幂等键/请求状态用于处理重试和重复提交。`cancel` 对运行中的原任务发送取消并报告实际终态；`list` 按本地用户/项目范围发现任务；日志保留发起、状态、人工回答、ACP 事件及错误的关联和顺序，控制访问及敏感内容。读状态、取消和答复须校验 task/request 归属。请求超时、连接断开或 worker 崩溃返回明确失效原因；会话可恢复与待答请求可恢复分开报告。
4. 最低运行负担是至少一个持有 ACP 连接的活进程、同用户可访问的 IPC（如果入口与 owner 分离）、短期任务状态及按需日志；并不需要系统级常驻服务。同步长工具调用加 elicitation 可以减少显式 `respond`，但受主机支持、超时和 UI 限制；显式状态查询仍是跨主机可移植的候选，不保证主机一定调用它。

## MCP 规范及主机证据

- [MCP 2025-11-25 Tasks](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/tasks) 自该版引入且明确为 **experimental**，支持状态读取、结果、取消和状态通知，须能力协商；不能把实验机制视为三主机已支持。[MCP 2026-07-28 发布候选说明](https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/) 描述 Tasks 移为扩展并改为 `tasks/get`, `tasks/update`, `tasks/cancel`；[扩展草案](https://tasks.extensions.modelcontextprotocol.io/specification/draft/tasks) 明确不再有 `tasks/list`。这些形态不可混为同一个稳定 API；对 2026 版本实际发布状态以所部署主机/规范为准。
- [MCP 2025-11-25 elicitation](https://modelcontextprotocol.io/specification/2025-11-25/client/elicitation) 允许服务器请求 form 或 URL 交互，依赖客户端声明能力；[stdio 传输](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports) 由客户端启动子进程并使用 stdin/stdout。通知是协议消息，不能单凭协议推断模型会自动重新开始一轮。
- **Codex**：OpenAI 官方 [Codex MCP 文档](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) 和 [插件服务器指南](https://developers.openai.com/plugins/build/mcp-server) 描述 MCP 与使用 elicitation 的建议；后者还建议用稳定 ID 在后续工具调用引用数据。这支持存在相关产品路径，但没有给出 Codex CLI 各版本中 form/URL、Tasks、后台通知唤醒的完整支持矩阵；不能由 ChatGPT 插件或 API 的能力推断全部 Codex 表面。需对目标版本核验协商结果与 UI。 
- **Claude Code**：官方 [MCP 文档](https://code.claude.com/docs/en/mcp#respond-to-mcp-elicitation-requests) 说明终端中途 form/URL 交互；对于 2025-11-25 及更早的用户配置 stdio、sse、http、ws 连接，两个模式声明需 v2.1.287 或更新；其他较早连接可能只声明 form。2026-07-28 连接声明两个模式。云端卡片是否出现有表面限制。该文档未建立 Tasks 或通知自动续跑的普遍保证。
- **OpenCode**：官方 [MCP 文档](https://opencode.ai/docs/mcp-servers/) 标为 V2，说明本机 stdio 子进程、调用中表单/URL elicitation、关闭表单取消，以及默认探测 2026-07-28、失败回退旧握手；文档未给可据以推断旧版本同样支持的最早发布版本，也未证明 Tasks 和通知自动续跑。`ai.opencode/sessionID` 是关联元数据，不可单独用于鉴权。不要把 [OpenCode 作为 ACP agent 发出的问题](https://github.com/anomalyco/opencode/blob/dev/services/site/src/docs/content/cli/acp.mdx) 与它作为 MCP host 的能力混淆。

## 现成 ACP CLI 的可复用事实及局限

[OpenClaw/acpx](https://github.com/openclaw/acpx) 是现成无头 ACP CLI。其维护者的 [session 文档](https://github.com/openclaw/acpx/blob/main/docs/sessions.md) 记录 detached queue owner、Unix socket / Windows named pipe、仅属主可访问的 socket 与租约、心跳/进程健康检查、空闲 TTL 默认 300 秒、会话发现及跨命令提交；[客户端源码](https://github.com/openclaw/acpx/blob/main/src/acp/client.ts) 持有 agent 子进程、ACP connection、permission 回调及事件处理。它证明 CLI 前台退出与 ACP owner 跨调用存活可以共存，并提供并发所有权、状态和本地 IPC 的实现参考。

但 [CLI 权限文档](https://github.com/openclaw/acpx/blob/main/docs/CLI.md) 明确非交互 escalation **拒绝当前请求**并将细节放入 JSON，供编排方以更宽策略恢复；不是保留原始 permission request 待用户答复。其 session 可恢复、排队下一个 prompt 与当前原子请求无损续答是不同性质。现有代码具备许多基础设施，不能据此宣称已实现本题要求的完整异步人工往返。版本未固定，以上为检索日 main 源码/文档行为；具体版本和适配器差异须核验。

## 未知与验证范围

未对 Codex、Claude Code、OpenCode 的具体安装版本、MCP Tasks 协商、后台通知到主对话、主机对子进程回收、跨主机重启时权限原请求生存性做运行验证。实际 ACP 适配器是否发出权限请求、如何承载普通问题及中断语义因目标而异；以上候选仅说明需要验证的边界，不保证所有目标适配器支持。适合后续小规模验证的关键链路是：保留原请求 → 主工具调用返回 → 用户答复 → 回到同一 ACP 请求并继续，同时测试拒绝、取消、超时及 worker 死亡；分别记录主机版本、协商能力和适配器版本。
