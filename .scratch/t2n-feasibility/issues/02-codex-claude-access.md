# Codex 与 Claude Code 能否通过 ACP 保留模型配置和人工请求

Parent: [T2N：确定 ACP 桥梁的技术可行性与产品形态](../map.md)
Labels: wayfinder:research
Type: research
Status: resolved
Assignee: codex_claude_research


## Question

分别核实 Codex 与 Claude Code 的 ACP 接入方式：原生还是外置适配器、由谁维护、启动方式与运行时依赖、沿用已有认证与配置的方式、model／profile／provider 的控制边界，以及审批、任意用户提问、多轮会话、取消和重连的实际支持。区分 agent 官方产品保证、适配器源码行为、草案与未验证推断。

重点追踪子 agent 等待审批或回答时，T2N 能否将请求交给主 Agent 并在收到回答后继续原任务；核实已知不可用状态有哪些可以无任务副作用地预检，哪些必须在实际调用时识别。不得承担认证，也不验证用户举例的具体模型是否存在。仅查一手文档／源码，不安装或执行 agent。

## Answer

初步一手资料与证据边界见 [Codex 与 Claude Code ACP 接入研究](../research/02-codex-claude-access.md)。两者均有外置 ACP 适配器；保持连接时转交权限与表单请求具备协议路径，但断连、具体版本的配置继承和 Codex 阻塞式提问映射尚不足以证明端到端恢复。固定版本源码及发布记录支持在线交互路径；配置继承、断连在途恢复与运行行为的边界和待实测项已明确记录。

## Context

研究文档已单独归档到本地分支 `research/t2n-codex-claude-access`，提交 `b9ca2f01ac5f7f9708828623f3a196a420e88f9f`；2026-12-02 用户明确授权后已推送至 origin，不合并。

[远端研究分支](https://github.com/lixl39505/agent-team-runner/tree/research/t2n-codex-claude-access)
