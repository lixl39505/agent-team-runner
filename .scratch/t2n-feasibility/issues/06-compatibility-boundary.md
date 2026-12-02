# 确定三类 agent 的兼容承诺与产品边界

Parent: [T2N：确定 ACP 桥梁的技术可行性与产品形态](../map.md)
Labels: wayfinder:grilling
Type: grilling
Blocked by: 01, 02, 03, 04, 08

## Question

前置证据：[ACP 会话与人工介入能力](01-acp-contract.md)、[Codex 与 Claude Code 的 ACP 接入](02-codex-claude-access.md)、[OpenCode 的 ACP 接入](03-opencode-access.md)、[CLI 与 MCP 的多轮桥接](04-host-integration.md)。

用户于 2026-12-02 要求先完成[CLI 与 stdio MCP 的 Claude Code 人工往返实测](08-claude-interaction-prototype.md)，再继续产品边界讨论；原型结论不能直接推广为全部主机和目标 agent 的兼容保证。

研究揭示的适配器依赖、自由提问差异、预检局限和模型配置差异，哪些是用户可接受的限制，哪些使 T2N 不成立？是否要求三类 agent 完全对等，或允许逐能力声明与明确失败？如何解释「任意主 Agent」「提前识别不可用」「多 profile 管理模型」这几个产品承诺而不超出事实？

与用户确认 profile 的产品含义、必须留下的两侧交互证据，以及本轮必须支持和可暂缓的能力；不规定配置文件格式、日志 schema 或工程实现。
