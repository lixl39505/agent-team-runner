# CLI 与 MCP 如何承载主 Agent 的多轮桥接

Parent: [T2N：确定 ACP 桥梁的技术可行性与产品形态](../map.md)
Labels: wayfinder:research
Type: research
Status: resolved
Assignee: host_research


## Question

基于主机端一手文档、MCP 规范和有代表性的 ACP CLI 实现，研究 CLI + Skill、stdio MCP、本机按需 worker／常驻服务这几种候选形态如何交付同一段交互：启动任务 → 返回进度或人工请求 → 主 Agent 等用户 → 提交回答 → 继续原任务 → 获取结果。

区分工具接口与实际维持 ACP 连接的进程生命周期，不把 CLI 等同于一次性无状态进程，也不把 MCP 等同于系统常驻服务；核实 MCP elicitation、通知与长期任务能力在 Codex、Claude Code、OpenCode 主机侧的实际支持和版本边界。跨工具调用保留权限请求、普通用户回复、取消、任务发现和日志所需的最低机制分别是什么？哪些能力只能通过显式轮询的工具契约普遍实现，哪些依赖 host 特性？

记录已有同类工具（若存在）的已解决问题与局限，为选择轻量形态提供事实和候选对比，不替用户锁定架构。只读资料研究，不编写产品代码，不承诺 MCP 推送必然能唤醒主对话。

## Answer

见 [主机集成研究报告](../research/04-host-integration.md)。报告比较接口与连接生命周期，列出候选往返契约、主机与协议版本证据、acpx 的实现和待验证边界；不预选架构。

## Context

研究文档已单独归档到本地分支 `research/t2n-host-integration`，最新提交 `d15688420aa10273732dfcedaab65a8c5dd0e21a`（追加一次空格清理）；2026-12-02 用户明确授权后已推送至 origin，不合并。

[远端研究分支](https://github.com/lixl39505/agent-team-runner/tree/research/t2n-host-integration)
