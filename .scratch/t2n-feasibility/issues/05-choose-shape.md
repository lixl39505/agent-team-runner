# 选择 T2N 的最小产品形态与会话归属

Parent: [T2N：确定 ACP 桥梁的技术可行性与产品形态](../map.md)
Labels: wayfinder:grilling
Type: grilling
Blocked by: 01, 02, 03, 04, 08

## Question

前置证据：[ACP 会话与人工介入能力](01-acp-contract.md)、[Codex 与 Claude Code 的 ACP 接入](02-codex-claude-access.md)、[OpenCode 的 ACP 接入](03-opencode-access.md)、[CLI 与 MCP 的多轮桥接](04-host-integration.md)。

用户于 2026-12-02 要求先完成[CLI 与 stdio MCP 的 Claude Code 人工往返实测](08-claude-interaction-prototype.md)，再继续本票讨论；尚未选择产品形态。

基于协议、适配器和主机研究，T2N 首选 CLI + Skill、MCP，还是共享内核的组合？谁在主 Agent 的两次调用之间持有运行中的 ACP 连接与待答请求，如何向主 Agent 呈现任务状态与人工请求，用户愿意承担什么安装／运行负担？

与用户讨论一个成功路径及审批、自由提问、主调用结束后继续的路径，选择足以满足已确认体验的最小形态。只决策可行的产品形态，不展开命令参数或内部实现规格。
