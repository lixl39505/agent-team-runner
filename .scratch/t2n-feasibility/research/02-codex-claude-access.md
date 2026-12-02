# Codex 与 Claude Code 的 ACP 接入研究

调查日期：2026-12-01。以下适配器资料是其仓库 `main` 当日快照，未锁定提交，可能领先已发布版本；不应据此假定安装包已具备全部功能。Claude 发布页所见 v0.109.1（2026-11-21）仅作版本参照，不代表下述 main 行为均在该版本。仅查阅文档和源码，未安装、启动 agent 或访问凭据。ACP v2 是 Preview，AIR 是特定客户端的实验性扩展。

## 可证实的接入路径

- **Codex**：已核实路径是由 agentclientprotocol 维护的外置 [codex-acp](https://github.com/agentclientprotocol/codex-acp)：stdio ACP server 启动 Codex app-server 并转换请求和事件。原 Zed 仓库说明[开发迁移至该仓库](https://github.com/zed-industries/codex-acp/blob/main/npm/README.md)。这不是 OpenAI 对 ACP 适配器的保证；[OpenAI 官方](https://developers.openai.com/blog/codex-as-a-platform)描述的是 app-server 等接口。未找到足以证明不存在其他原生 ACP 实现的官方穷尽声明。
- 其 [README](https://github.com/agentclientprotocol/codex-acp) 提供 `npx -y @agentclientprotocol/codex-acp`，npm 包带兼容的 Codex 依赖；`CODEX_PATH` 可选择已有 Codex 可执行文件。运行 npm 路径需 Node/npm；另有[独立二进制构建说明](https://github.com/agentclientprotocol/codex-acp/blob/main/readme-dev.md)。不应在 T2N 预检时使用会自动下载的 npx。
- **Claude**：可核实路径是 agentclientprotocol 维护的外置 [claude-agent-acp](https://github.com/agentclientprotocol/claude-agent-acp)，以 Anthropic Claude Agent SDK 实现 ACP，并运行 Claude CLI；并非 Anthropic 对 ACP 的产品保证。其 [package.json](https://github.com/agentclientprotocol/claude-agent-acp/blob/main/package.json) 定义 npm 包；发布的独立可执行包不需单独安装 Node，包含适配器和 Claude CLI，需放一起；`CLAUDE_CODE_EXECUTABLE` 可改用现有 CLI，Alpine 须有 libgcc/libstdc++。使用外部 CLI 时传入 MCP 服务的环境与 headers 会出现在进程命令行，其他本机用户可能读取（适配器 README）。未找到排除其他原生 ACP 实现的官方穷尽声明。

## 身份、配置与路由

- Codex 适配器支持 ChatGPT、API key、客户端提供的网关；可用既有同用户环境和 Codex 本身配置，但具体凭据存储和进程环境必须匹配，不能概括为所有配置完整继承。`CODEX_CONFIG` 合并会话配置，`MODEL_PROVIDER` 指定新会话 provider，`CODEX_PATH` 指定二进制；[session options](https://github.com/agentclientprotocol/codex-acp/blob/main/docs/session-options.md) 暴露模型、推理、审批、沙箱及已配置的权限 profile。权限 profile 不等同任意模型/provider profile。配置由工作目录、环境、进程和优先级影响；[OpenAI 配置文档](https://developers.openai.com/codex/local-config)是产品配置来源。
- Claude 官方列出用户、项目、组织设置及优先级，部署可使用 Anthropic 或云 provider 的不同身份，见 [settings](https://code.claude.com/docs/en/settings) 和 [deployment](https://code.claude.com/docs/en/third-party-integrations)。适配器基于 SDK/CLI 不等于能无条件继承所有 CLI 交互行为；main README 披露受组织 `disableSideloadFlags` 限制时客户端 MCP 服务器会被排除。ACP v2 Preview 宣称 providers 和会话选项，但具体 provider 路由、设置来源及已登录状态随版本和运行环境变化，需针对固定版本实测；T2N 不承担登录或读取密钥。[适配器 README](https://github.com/agentclientprotocol/claude-agent-acp)
- 列出的模型和配置是目录或选项，并非可用权限保证。OpenAI 明确指出 [model/list 可返回内置目录，只有真实推理成功才验证当次访问](https://developers.openai.com/siwc/token-sharing-open-source/codex-app-server)。不能由 provider 字符串保证上游接纳特定模型。

## 人工交互：事实与推断

- **审批事实**：Codex 适配器将命令、文件、权限和 MCP 请求映射为 ACP 权限/elicitation；选项 ID 对应具体原生决策，取消、错误、断连或无效选项 fail closed；不能从 `allow_always` 字面自行推断持久策略效果。结构化表单缺少客户端能力时会取消，不能降级成丢字段的审批。[适配器权限契约](https://github.com/agentclientprotocol/codex-acp/blob/main/docs/air-extensions.md)。Claude README 声明工具调用及 permission requests，适配器的[权限扩展](https://github.com/agentclientprotocol/claude-agent-acp/blob/main/docs/air-extensions.md)进一步定义呈现及效果。
- **Claude 提问事实**：适配器维护方的[示例源码](https://github.com/agentclientprotocol/claude-agent-acp/blob/main/examples/simple-client.ts)明确：客户端不声明 elicitation 时禁用 `AskUserQuestion`；[原 issue](https://github.com/agentclientprotocol/claude-agent-acp/issues/641)及其关闭的实现记录了从历史禁用改为实验性 elicitation。需完整传递表单字段与答复；历史 [0.44.0 的多问题 Other 丢失问题](https://github.com/agentclientprotocol/claude-agent-acp/issues/770)已关闭，不可假设旧版本没有该问题。
- **Codex 提问事实**：[异步问题文档](https://github.com/agentclientprotocol/codex-acp/blob/main/docs/async-questions.md)区分 Plan 模式阻塞式 `request_user_input` 与 `request_user_input_async`：后者发普通消息，也在支持表单时发带 `_meta.codex.delivery=async` 的 elicitation，不阻塞 turn；回答在运行中 steer，空闲时启动新 turn。不能把所有提问当阻塞，也不能把普通文本必然认定为结构化请求。阻塞式问题在当前 main 的完整逐字段映射尚需检查固定源码与实测。
- **产品推断**：保持适配器进程及其双向连接存活，保存未完成请求 ID、问题、选项和 session ID；T2N 返回待人工处理状态，主 Agent 转交并把答复回传，T2N 在原连接完成对应 JSON-RPC 响应，原任务可继续。这依赖实际主 Agent 能在调用结束后再次调用同一常驻 T2N，且需要超时、取消、失联处理；不能用新 `session/prompt` 冒充审批答复。异步提问须单独处理。普通消息中出现的问题可能通过后续 prompt 继续，但并不保证模型等待或保留结构化语义。

## 多轮、取消与恢复

- Claude 适配器 [main README](https://github.com/agentclientprotocol/claude-agent-acp) 描述 v2 Preview 的 new/list/resume（可重放）/prompt/cancel/close，v1 示例展示多轮与取消；steering 目前仅 v1。Codex 适配器 [开发文档](https://github.com/agentclientprotocol/codex-acp/blob/main/readme-dev.md)列出 v2 resume、prompt、cancel，v1 需按能力协商。协议 [v1 resume](https://github.com/agentclientprotocol/agent-client-protocol/blob/main/docs/protocol/v1/session-setup.mdx) 明确先检查 capability；v2 [session setup](https://github.com/agentclientprotocol/agent-client-protocol/blob/main/docs/protocol/v2/session-setup.mdx) 规定恢复状态快照，连接断开后前台工作可能继续或取消，待处理交互只能 SHOULD 重建或安全解决。
- Codex [恢复说明](https://github.com/agentclientprotocol/codex-acp/blob/main/readme-dev.md)：app-server 崩溃会让运行中的 prompt 失败并撤销待处理审批；下次请求重启并恢复已持久会话；首次消息前的会话未落盘，崩溃后丢失。取消会撤销受影响请求，迟到答复不能复活结束的 turn；请求响应丢失也不能盲目重发。恢复历史上下文不等同恢复正在等待的原审批。Claude 跨进程待处理请求能否保留、各种版本竞态均未实测。

## 最小预检和无法保证事项

1. 只读检查可执行文件存在、权限、目标工作目录以及声明的本地运行依赖；启动既有二进制并 `initialize`，检查版本和协商 capability。启动可能读配置、执行初始化或产生日志；不是零系统副作用，也不是执行用户任务。不自动安装、登录、发送 prompt 或加载 MCP。
2. Codex 支持 [auth/status](https://github.com/agentclientprotocol/codex-acp/blob/main/docs/auth-status.md)：无需新建会话、登录或刷新 token；结果是最近观察，可能先返回 `unknown` 并异步更新。`authenticated` 只表示观察到身份或配置，不验证凭据。检查能力后可用 [session/options](https://github.com/agentclientprotocol/codex-acp/blob/main/docs/session-options.md) 预览 cwd 选项，文档称不改变会话历史和列表；它仍会读配置及模型目录。Claude 具体固定版本的无副作用认证状态与选项查询需再核验，不能凭 CLI 二进制存在宣告已登录。
3. 拒绝明确缺失的二进制、权限、协议能力或已知 unauthenticated；unknown 表示未知而非成功。连接、密钥过期或撤销、账户资格、额度、provider 可用性、策略限制、模型实际访问、工作中断和后续审批不可从本地检查保证，须在真实请求捕获并明确失败。启动适配器、握手及查询实际副作用需按固定版本实测。

## 尚待验证

固定发布版本与 ACP v1/v2 的矩阵；Claude 配置层及 provider 的实际继承与 auth/status；Codex 阻塞问题的完整映射；两个适配器多轮中审批/表单回传、主 Agent 两次调用间进程保活、断连时请求归宿、取消竞态；认证及模型目录与实际授权不一致的错误。上述未安装/运行限制内无法将这些推断提升为端到端保证。

## 固定版本补核（2026-12-01）

- 发布页当时显示 [codex-acp v2.12.1](https://github.com/agentclientprotocol/codex-acp/releases/tag/v2.12.1)（2026-11-26，提交 `5fa267a`，Codex 0.172.0）和 [claude-agent-acp v0.113.0](https://github.com/agentclientprotocol/claude-agent-acp/releases/tag/v0.113.0)（2026-11-26，提交 `764fb84`）；前述 v0.109.1 仅为较早版本。仓库 tag 源码与安装包字节一致性、实际运行未核验。
- **Claude，固定 tag 源码**：[v0.113.0 elicitation.ts](https://github.com/agentclientprotocol/claude-agent-acp/blob/v0.113.0/src/elicitation.ts) 的 `answerAskUserQuestion` 等待 `elicit`，把结果转回 SDK 的 `PermissionResult`（`allow` 与 `updatedInput`）；呈现失败返回 deny，撤回或 cancel 中止工具。每个问题单选/多选和独立自由文本形成表单字段，返回按问题文字构造 answers；decline 返回空答案表示跳过。客户端必须支持表单，不能拿普通对话替代该回调。这个源码级验证证明了单次在线调用的映射，未证明进程死亡后恢复在途请求。适配器 [0.43.0 发布记录](https://github.com/agentclientprotocol/claude-agent-acp/pull/756)已包含最初实验性 elicitation；早期版本行为不能类推。
- **Codex，发布记录和合并源码差异**：[v2.12.1 发布记录及 changelog](https://github.com/agentclientprotocol/codex-acp/blob/main/CHANGELOG.md)列明 1.12.0 已纳入 [#299 的 request_user_input 表单改动](https://github.com/agentclientprotocol/codex-acp/pull/299/files)，2.6.0 新增异步提问，2.9.0 支持 auth/status，2.11.0 增加实验性 session/options；这些是发布记录证据，不把 main 后续变更归入二进制。#299 的合并 diff 是同步提问有表单映射的直接源码证据；当前 v2.12.1 逐字段及无表单 fallback 的源码页面获取失败，因此不声称其全部分支已核验。支持 form elicitation 是产品形态的必要条件，且异步与同步不能统一视为阻塞。
- **范围边界**：Claude v0.113.0 的配置来源与认证回调的固定 tag 主实现文件未能取得；现有官方文档及适配器 README 只能支撑条件性继承，不能证明全部生效值。模型选项不证明账户有权使用；进程/传输中断时在途审批不承诺自动恢复。最终采用时固定包版本并以最小受控交互实测映射、配置、权限、会话、撤回与重连。
