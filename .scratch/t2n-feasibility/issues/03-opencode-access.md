# OpenCode 的 ACP 接入能否满足多 profile 与交互连续性

Parent: [T2N：确定 ACP 桥梁的技术可行性与产品形态](../map.md)
Labels: wayfinder:research
Type: research
Status: resolved
Assignee: opencode_research

## Question

OpenCode 的 ACP 接入是否原生可用？核实启动方式、依赖、已有认证／配置继承、model 与 provider 的指定、配置隔离和多个 profile 的可行承载方式，以及 ACP 路径实际支持的审批、任意提问、多轮 session、取消和重连。

重点检查 ACP 与交互式 OpenCode 在 question 等工具上的差异，是否有失败、禁用或绕过行为，能否向主 Agent 往返转达。列明目标不可用可预检的范围以及需要实际请求才会失败的情况。对原生保证、源码行为、推断分别标注，提供一手链接与版本依据。仅资料／源码研究，不安装 agent、不改用户配置。

## Answer

原生 ACP 可行，但普通问题依赖表单能力，断线后的待处理交互不保证恢复；多 profile 隔离与实际版本需验证。详见 [研究报告](../research/03-opencode-access.md)。

## Context

研究文档已单独归档到本地分支 `research/t2n-opencode-access`，提交 `c22426e95d205563dfd70cd30ceefb3af91931b1`；2026-12-02 用户明确授权后已推送至 origin，不合并。

[远端研究分支](https://github.com/lixl39505/agent-team-runner/tree/research/t2n-opencode-access)
