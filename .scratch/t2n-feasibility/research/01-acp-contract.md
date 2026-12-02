# ACP 会话和人工介入契约

调研环境日期：2026-12-01。以下是联网读取的官方页面及仓库状态，动态页面可能更新；页面抓取时间不等于规范发布时刻。仅做文档和源码研究，未安装或运行 agent；目标适配器是否实现这些能力须另行验证。

## 版本边界

**事实**：[ACP 仓库](https://github.com/agentclientprotocol/agent-client-protocol)称当前稳定 wire protocol 为 **1**；`initialize.protocolVersion` 决定线协议兼容，schema artifact 版本和 SDK 版本另行编号，不能混同。当前[协议目录](https://agentclientprotocol.com/protocol/v1/overview)标 v1 Latest、v2 Preview；[官方 TypeScript SDK](https://github.com/agentclientprotocol/typescript-sdk/blob/main/README.md)将 v1 稳定、unstable 增量及 v2 preview 分入口，unstable 可随版本改变或移除。下述 v1 页面是本次读取时的当前文档，并不意味着旧版 agent 或旧 SDK 支持新加入的可选方法。远程 Streamable HTTP 仍在 RFD 中，stdio 是当前规范传输。[传输规范](https://agentclientprotocol.com/protocol/v1/transports)

## 核心流程

- **事实**：客户端启动 agent 子进程，stdin/stdout 交换 UTF-8、每行一条 JSON-RPC 消息，stdout 不得混入日志，stderr 可用于日志；双向请求和单向通知并存。[传输](https://agentclientprotocol.com/protocol/v1/transports)、[概览](https://agentclientprotocol.com/protocol/v1/overview)
- **事实**：先 `initialize` 协商版本和双方能力，必要时处理 agent 的认证方式；再 `session/new` 传工作目录和 MCP server 列表，取得 session ID。同一 agent 可有多个独立会话。[初始化](https://agentclientprotocol.com/protocol/v1/initialization)、[会话建立](https://agentclientprotocol.com/protocol/v1/session-setup)
- **事实**：`session/prompt` 为一轮请求；期间 `session/update` 流式提供文本、工具状态、计划等，最后原请求返回 stop reason；可在同一会话发后续轮次。事件及可选能力由 agent 决定，不保证每种事件都会产生。[Prompt turn](https://agentclientprotocol.com/protocol/v1/prompt-turn)
- **事实**：会话可提供 `configOptions`，包括 model、mode、reasoning 等，客户端用 `session/set_config_option` 修改，处理后续 `config_option_update`；是否暴露模型及可选值由 agent 决定。规范优先推荐 config options，旧 modes 将来移除；不能由此推断每个 agent 的模型可以通过 ACP 指定。[配置](https://agentclientprotocol.com/protocol/v1/session-config-options)、[模式](https://agentclientprotocol.com/protocol/v1/session-modes)

## 人工介入和生命周期

- **事实**：`session/request_permission` 是 agent 发起的工具权限请求，客户端回复 `selected` 和 agent 提供的 `optionId`，或取消时回复 `cancelled`。选项 kind 如 allow/reject once/always 是提示；持久规则及范围由 agent 管理。普通文字 prompt 不是该 JSON-RPC 请求的响应。[工具权限](https://agentclientprotocol.com/protocol/v1/tool-calls)
- **事实**：当前 v1 文档还定义 `elicitation/create`：agent 可以请求受限 JSON Schema 的非敏感表单（包括字符串）或 URL 外部交互；客户端必须明确声明支持 form/URL，agent 不得请求未声明模式。客户端须标识 agent、提供拒绝和取消、表单发送前允许审阅修改；URL 要显示主机并在跳转前取得同意。敏感凭据不可通过表单或 ACP 返回。它是结构化信息请求，不等于保证任意 agent 会通过它提出所有自由问题。[Elicitation](https://agentclientprotocol.com/protocol/v1/elicitation)
- **事实**：elicitation 及关联状态必须绑定接收它的客户端连接；session ID 本身不足以识别或授权恢复该交互。[Elicitation](https://agentclientprotocol.com/protocol/v1/elicitation) JSON-RPC 请求由响应匹配请求 ID，stdio 通道依赖运行中的进程和管道。[概览](https://agentclientprotocol.com/protocol/v1/overview)、[传输](https://agentclientprotocol.com/protocol/v1/transports)
- **推断**：若主 agent 返回后用户稍后再次调用 T2N，而原 T2N 进程及连接消失，不能仅凭保存的 session ID 把审批选项作为旧请求的响应；要保持原连接及对应请求存活，或采用目标实现明确支持的重建策略。连接断开后的待答权限请求是否重发、何时超时、进程崩溃后是否保存，规范所引页面没有承诺，必须逐适配器实测。普通 agent 文本提问若已结束一轮，可以后续 `session/prompt` 回答，但不等价于完成挂起的权限或 elicitation 请求。
- **事实**：客户端可发 `session/cancel` 通知；必须以 cancelled 回复所有未决权限请求，agent 应尽快停止模型和工具，原 prompt 仍返回取消 stop reason。[取消](https://agentclientprotocol.com/protocol/v1/prompt-turn)；取消不是暂停并保留原审批。
- **事实**：`loadSession` 为真时 `session/load` 可跨重启加载会话并重放历史；`sessionCapabilities.resume` 存在时 `session/resume` 恢复上下文而不重放历史。两者均须检查能力，且与仍在等待的原请求恢复不是同一保证。[会话恢复](https://agentclientprotocol.com/protocol/v1/session-setup) **待实测**：具体 agent 是否持久化历史、支持 load/resume、重启或断连后对进行中工具及提问的处理。

## 客户端责任与最低负担

**事实**：文件读取和写入分别声明；未声明时 agent 不得调用对应方法。实现时处理绝对路径、读取行范围、写入及创建文件，路径范围与 session 相关。[文件系统](https://agentclientprotocol.com/protocol/v1/file-system) `terminal` 未声明则 agent 不得调用终端方法；声明后须处理命令创建、输出、等待、终止、释放等生命周期，输出截断须保持字符边界。[终端](https://agentclientprotocol.com/protocol/v1/terminals) 不声明不代表 agent 一定无法自行访问本地文件或执行命令，也不保证它有替代方案；这是实现相关问题。

**推断**：最小 Go 桥接仍需管理子进程和双向并发 JSON-RPC、请求 ID、能力与错误、事件消费、会话标识、权限和可选 elicitation 的异步应答、取消、日志与退出清理；若宣称 fs/terminal 能力，还需实现上述服务及资源管理。支持恢复必须针对 agent 能力和失败处理；支持稳定人工延迟应设计存活机制而非假设重连能续旧请求。SDK 能减少协议编解码负担，不能替产品承担用户授权、生命周期和兼容策略。

## Go 生态与版本

**事实**：ACP 官方库清单列 Kotlin、Java、Python、Rust、TypeScript；Go 在[社区库清单](https://agentclientprotocol.com/libraries/community)，不是官方维护 SDK。[官方仓库](https://github.com/agentclientprotocol/agent-client-protocol)列出官方库。社区实现举例：[coder/acp-go-sdk](https://github.com/coder/acp-go-sdk) README 示例为 v0.13.5（版本号本身表明尚未达到 v1）；其 [main go.mod](https://github.com/coder/acp-go-sdk/blob/main/go.mod) 声明 Go 1.21 且无外部模块 require。此 main 快照不等于所列发布 tag 的依赖或当前最新 tag。

另一个 [Caelis Labs SDK](https://github.com/caelis-labs/acp-go-sdk) 自述 v1.5.0、Go ≥1.23、基于官方 schema-v1.25.0、含客户端和进程管理与跨语言互操作测试；其 [main go.mod](https://github.com/caelis-labs/acp-go-sdk/blob/main/go.mod) 声明 `golang.org/x/sys v0.29.0`。上述成熟度与测试为维护者自述，并非本次独立执行的互操作认证；具体 tag 对当前协议能力、elicitation、恢复和终端覆盖尚待源码核对或测试，不能用主分支依赖代替锁定版本的依赖审计。

[Go 官方下载页](https://go.dev/dl/)本次抓取将 **go1.27.4** 列为最新稳定下载；[官方发布历史](https://go.dev/doc/devel/release)列 Go 1.27.0 发布于 2026-08-19。下载页是动态结果，须以目标执行时再次确认，不能将抓取时间当作版本发布时间。
