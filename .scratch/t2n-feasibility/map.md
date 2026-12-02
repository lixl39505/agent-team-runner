# T2N：确定 ACP 桥梁的技术可行性与产品形态

Labels: wayfinder:map

## Destination

基于一手资料，判断以 Go 编写的 T2N 能否通过 ACP 桥接 Codex、Claude Code、OpenCode，并让主 Agent 在原对话内转达人工请求、继续子任务；确定值得推进的最小产品形态及其限制。
终点是可行性结论与产品形态选择，不是 v1 实现规格、工程任务拆分或产品代码。

## Notes

- 已与用户确认：先只确定技术可行性与产品形态；T2N 和被调用的 code agent 先运行在同一台机器；允许主 Agent 转达审批或问题，等用户回复后再次调用 T2N 继续同一任务；不要求逐条实时反馈全部执行细节。
- 2026-12-02 用户要求在继续产品形态讨论前，以真实 Claude Code 比较 CLI + 按需后台进程和主机启动的 stdio MCP 的人机交互，并对照 session ID 恢复与连接保活。当前讨论尚未结束；原型必须实际运行、保留用户体验环节，不以纯 HTML 或模拟事件替代。
- 用户要求：无 UI；通过 ACP 操作 code agent；可由任意 code agent 作为主 Agent 使用；支持多 agent、多 profile，便于管理模型；记录主 Agent 交互与子任务执行日志；使用最新稳定 Go，轻量、快速、依赖克制。
- 认证归 code agent 自身管理，T2N 不登录、不管理订阅或 API Key；不可用的目标应尽早识别并使任务失败。调研必须区分可预检的错误与首次真实请求才暴露的错误，不能承诺凭本机状态证明远端永远可用。
- 用户举出的模型名称仅表达路由诉求，不是需要本轮验证的特定模型发布、供应商兼容或定价承诺。
- 每次会话先读本地图；使用 wayfinder、grilling、domain-modeling。research 票按 research 技能委派，使用一手文档与源码，标注稳定协议、草案、适配器行为和推断。
- 本地图只保存索引；详细答案在各票的 Answer，资料证据在票链接的研究资产。未解决的票通过 issues/ 查询，不在地图重复列出。
- 本地追踪约定：开放未认领的票不写 Status；工作前写 Status: claimed，答案确认后写 Status: resolved；Assignee 记录实际执行者。Labels 仅使用 wayfinder 命名空间。Blocked by 使用票编号。
- Git 初始状态（2026-12-01）：用户已有 skills-lock.json 修改与未跟踪 .agents/skills/loop-me/，均保留；研究资产由主 Agent 单独保存至 research/* 分支并推送，不合并、不创建 PR，不切换共享工作区分支。
- 2026-12-02 用户明确授权提交本次成果并推送到当前 origin 仓库，包括此前等待授权的研究分支。原型按 prototype 技能保留独立可抛弃分支，main 保存验证问题、结论与上下文指针。

## Decisions so far

<!-- 仅列已解决票的名称链接和一句摘要。用户已明确的输入边界记于 Notes。 -->

- [ACP 是否具备桥接所需的会话与人工介入能力](issues/01-acp-contract.md)：协议提供多轮、权限与可协商的表单提问；恢复历史不保证恢复在途请求，Go 有社区 SDK。
- [Codex 与 Claude Code 能否通过 ACP 保留模型配置和人工请求](issues/02-codex-claude-access.md)：外置适配器提供在线审批与表单路径，配置继承及断线边界仍需按版本实测。
- [OpenCode 的 ACP 接入能否满足多 profile 与交互连续性](issues/03-opencode-access.md)：原生 ACP 提供模型配置与有条件的表单交互，版本与隔离边界需区分。
- [CLI 与 MCP 如何承载主 Agent 的多轮桥接](issues/04-host-integration.md)：入口与会话持有进程是两个维度，不能假设所有主机都支持推送或 elicitation。

## Not yet specified

- 双形态实测暴露后，可能还需验证的其他主机限制、profile 继承差异与维护负担；具体问题随原型观察再明确。

## Out of scope

- Go 产品实现、完整 v1 规格、实现任务拆分、发布与安装流程：超出本轮可行性与形态终点。
- 远程执行、团队服务、跨机器调度、UI：本轮按本机桥梁评估，用户确认。
- agent 的登录、认证、订阅与 API Key 管理：由已有可用的 agent 负责。
- 自动挑选最优模型、价格优化、自建代码执行器或替代 agent 自身工具系统：用户要求的是消费现有 agent 的桥梁。
