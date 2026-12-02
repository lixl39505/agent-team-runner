# OpenCode ACP 接入研究

调研日期：2026-12-01。仅查资料、源码；未安装、运行 agent 或读取凭据。版本边界：官方 releases 页面显示 v2.4.3 于 2026-11-29 发布、提交 `4e517ca`；以下在线手册与 `dev` 源码是随时间变化的快照，不能断言全部行为已经进入该二进制，也不能套用于 1.x。上线前应记录被测二进制版本并验证能力。 [发布记录](https://github.com/anomalyco/opencode/releases/tag/v2.4.3) [ACP 手册](https://opencode.ai/docs/cli/acp/) [源码入口](https://github.com/anomalyco/opencode/blob/dev/packages/cli/src/acp/agent.ts)

## 结论

**事实（官方当前实现文档）**：原生 `opencode acp` 走本地子进程 stdin/stdout 的逐行 JSON-RPC、ACP v1，不需另装第三方适配器；一个进程可服务多个 session，内部启动私有 OpenCode server，不为 ACP 开网络端口；stdin 关闭即退出。stderr 可用于日志，stdout 保留协议。OpenCode 本身和其配置的 provider、插件、MCP 等仍有各自依赖。 [ACP transport](https://opencode.ai/docs/cli/acp/#transport)

**推断**：多 profile 若仅意味着每任务选择现有 provider/model，可在同一进程创建多个 session 并逐个设置 model；完整的账户、插件、配置或数据隔离不能由 model 选择保证。应把 profile 显式建模为启动环境、工作目录、OpenCode 配置和模型的组合，实际隔离强度依赖版本和 provider；不要默认将所有 profile 合并在同一进程。 [配置](https://opencode.ai/docs/config/) [ACP config options](https://opencode.ai/docs/cli/acp/#config-options)

## 模型、配置与认证

- **事实**：创建 session 指定绝对 cwd；使用该目录配置，包括模型、agent、命令、skills、指令、插件及 MCP。配置合并而非整体替换：全局和项目配置按层叠加，项目从远及近发现，机器级系统配置优先级最高；不能将单个目录配置视作完全隔离。默认模型格式 `provider/model`。 [ACP sessions](https://opencode.ai/docs/cli/acp/#sessions) [配置位置](https://opencode.ai/docs/config/#locations) [model](https://opencode.ai/docs/config/#model)
- **事实**：new/load/resume/fork 返回 `model`、`mode`，有变体时返回 `effort`；可用 `session/set_config_option` 按 `provider/model` 选择，模型值可附 `/variant`；选择的是已启用列表内选项。列表变化会发 `config_option_update`。 [ACP config options](https://opencode.ai/docs/cli/acp/#config-options)
- **事实与限制**：官方旧版源码文档列 `OPENCODE_CONFIG_DIR`、`OPENCODE_CONFIG_CONTENT`；但 1.17.11 的 [上游实测报告](https://github.com/anomalyco/opencode/issues/34638) 称 ACP 忽略环境覆盖、项目 cwd 配置生效，维护者当时未能在 dev 重现。该报告是用户复现而非官方保证，不能推广到当前版本。配置目录、环境覆盖、不同 cwd 的 provider 及并发隔离需要指定版本实测；项目配置可能影响其他进程，不应为实现 profile 改写用户共享配置。 [当前配置文档](https://opencode.ai/docs/config/)
- **事实**：沿用 OpenCode 已有 provider 凭据。ACP `authenticate` 的 `opencode-login` 不收集凭据；若 provider 请求缺少认证，prompt 返回 `auth_required`。手册另有终端登录流程；本项目边界是用户自行管理，不调用或接管该流程。 [ACP authentication](https://opencode.ai/docs/cli/acp/#authentication)
- **事实与推断**：插件异步加载导致启动后模型目录可能短暂为空或不完整，官方建议按更新事件刷新或等待；缺少某模型不总是立即证明不可用。不同 provider 使用的账户与认证存储是否隔离需个别验证。 [v2.4.0 版本说明](https://github.com/anomalyco/opencode/releases/tag/v2.4.0)

## 交互、恢复与差异

- **事实**：审批通过 `session/request_permission` 提供一次允许、始终允许、拒绝，文件变更可能带 diff；子 session 的审批和问题也到达客户端。始终允许会影响后续权限，桥梁必须如实转达选项及范围。 [ACP permissions](https://opencode.ai/docs/cli/acp/#permissions) [child sessions](https://opencode.ai/docs/cli/acp/#child-sessions)
- **事实**：客户端声明 `elicitation.form` 后，普通 `question` 通过 `elicitation/create` 表单提问，可包含选项、自定义输入、多选；客户端取消或拒绝会取消该问题。不能展示时 OpenCode 取消问题并告知模型无答案继续；可能收集秘密的表单不会发送，相关措辞的选择题可发送但不带自由输入。由此**不能保证任意问题均能转达**，也不能假定只支持审批即可支持提问。交互式工具本身会暂停等待用户。 [ACP questions](https://opencode.ai/docs/cli/acp/#questions) [工具文档](https://opencode.ai/docs/tools/)
- **事实/历史风险**：旧版 ACP 曾有用户报告 question 挂起，后续版本又有用户报告部分措辞被过滤；它们只作为历史回归信号，并非当前实现事实。当前文档明确的是有条件表单与失败回退。 [历史报告](https://github.com/anomalyco/opencode/issues/17920) [过滤报告](https://github.com/anomalyco/opencode/issues/61283)
- **事实**：同 session 可多轮，每次仅允许一个活动 prompt；`session/load` 恢复并重放已保存消息，`resume`/`fork` 不重放；cwd 必须是原目录或同一项目目录。`close` 中断活动工作并保留保存的 session。`session/cancel` 或取消 prompt 请求以 cancelled 结束，拒绝待处理审批，未完成工具标记 failed。 [sessions and cancellation](https://opencode.ai/docs/cli/acp/#sessions) [ACP 入口源码](https://github.com/anomalyco/opencode/blob/dev/packages/cli/src/acp/agent.ts)
- **推断**：维持进程和正在等待的请求时，桥梁可把审批/表单转交主 agent，收到回复后回原请求；若每次调用结束就关闭 stdin，进程会退出，不能承诺未决审批或表单在重连后原样继续。可保存 session ID、cwd、profile、对话和结果，load 后另发新 prompt，但这是恢复已保存会话，不等于恢复断开的在途请求；副作用和已完成工具须核对。 [transport](https://opencode.ai/docs/cli/acp/#transport) [sessions](https://opencode.ai/docs/cli/acp/#sessions)
- **事实**：ACP 客户端可传 stdio/HTTP MCP server，不能走 MCP over ACP，也不宣告 SSE；传入的服务器会在进程生命期内作用于该目录的其他 session，同名覆盖配置项。因此同目录 session 的 MCP 设置不是天然独立。 [ACP MCP servers](https://opencode.ai/docs/cli/acp/#mcp-servers)

## 目标不可用：预检和实际请求

- **可预检/协议握手**：可执行文件路径、可启动性与退出、协议初始化和能力、绝对 cwd、配置解析错误、目录权限、目标是否出现在稳定后的模型选项以及 set-config 是否成功；缺项要考虑异步加载。上述只能发现本地和协议可见问题，无法证明远端可用。 [ACP 故障排查和 capabilities](https://opencode.ai/docs/cli/acp/#troubleshooting) [ACP config options](https://opencode.ai/docs/cli/acp/#config-options) [版本说明](https://github.com/anomalyco/opencode/releases/tag/v2.4.0)
- **真实请求才可能暴露**：失效/无权限凭据、订阅或模型权限、额度、服务端限流、网络与远端服务异常、provider 不接受参数/工具能力；手册注明认证错误在 prompt 时报 `auth_required`，provider 错误可能含状态和重试时间。模型列表或配置存在不等于真正可调用。 [认证](https://opencode.ai/docs/cli/acp/#authentication) [session 错误](https://opencode.ai/docs/cli/acp/#sessions) [模型能力是默认假设](https://opencode.ai/docs/models/)

## 待实测

指定实际 OpenCode 版本和 ACP 客户端，验证：环境覆盖与各 profile 继承、隔离及并发；模型目录稳定和指定 provider 的实际路由；form 的选择/自由文本/秘密过滤、子 session 交互；保持进程跨主 agent 调用时的待处理请求、断连和 load 后行为；取消与副作用、认证/权限错误以及同目录 MCP 干扰。这里的文档研究未验证二进制行为，尤其不能从 dev 手册推断旧版本兼容性。
