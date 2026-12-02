# ACP 是否具备桥接所需的会话与人工介入能力

Parent: [T2N：确定 ACP 桥梁的技术可行性与产品形态](../map.md)
Labels: wayfinder:research
Type: research
Status: resolved
Assignee: acp_research


## Question

ACP 的当前稳定协议、草案和 Go 生态，分别能为本机 T2N 提供哪些能力？核实初始化与能力协商、进程传输、会话与多轮 prompt、模型／配置选择、流式事件、权限请求、任意用户问题、取消及恢复；明确 pending request 是否依赖存活的连接或进程，权限响应与普通补充回答是否不同，客户端文件和终端能力有何责任。

以一手规范和源码列出稳定、草案、未保证的能力，回答最小 Go ACP 客户端的实现负担；查明调研时最新稳定 Go 版本与 Go ACP SDK 的归属、成熟度、依赖。给出后续产品形态选择需要的事实，不替用户决定形态。仅文档／源码研究，不安装或运行 code agent。

## Answer

见 [ACP 契约研究](../research/01-acp-contract.md)：稳定 v1 提供多轮会话、权限与可协商的结构化提问；待答请求与会话历史恢复不能混为一谈，连接和目标实现能力决定可行路径。文档区分规范事实、推断和待实测事项。

## Context

研究文档已单独归档到本地分支 `research/t2n-acp-contract`，提交 `5be2943fa6c8f98ff0949ea52eeb660b04cfd328`；2026-12-02 用户明确授权后已推送至 origin，不合并。

[远端研究分支](https://github.com/lixl39505/agent-team-runner/tree/research/t2n-acp-contract)
