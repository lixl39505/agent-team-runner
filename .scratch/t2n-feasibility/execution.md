# 调研执行记录

## 基准与范围

- 资料调研日期：2026-12-01；归档与交接续记：2026-12-02。
- 当前分支：main；基准提交：9eec4daaa382a4a5428c063f8e6246f027858113。
- 用户已有变更：skills-lock.json 已修改，.agents/skills/loop-me/ 未跟踪。不得暂存、提交、覆盖或清理这些文件。
- 后续状态读取还发现非本任务创建的 workflows/agent-environment-setup.md；同样保留并排除归档。
- 本轮仅 chart the map 与 research；不解决需要用户参与的产品决策，不编写产品代码。
- 2026-12-02 用户明确授权提交及向当前 origin 推送；要求先做真实 Claude Code 双形态原型再继续产品讨论，并用 handoff 保存未完会话。本轮归档原型要求与交接，不宣称原型已执行。
- Git 在默认沙箱中因开发工具访问限制无法运行；只在受控升级权限后运行，已成功读取初始状态。

## 文件修改权

| 执行者 | 模型／推理 | 唯一可修改范围 | 状态 |
| --- | --- | --- | --- |
| /root | 当前主 Agent | map.md、execution.md、issues/05-07、GLOSSARY.md，研究分支归档 | 进行中 |
| /root/acp_research | gpt-6.1-terra / medium | issues/01-acp-contract.md、research/01-acp-contract.md | 已完成，写权交回主 Agent |
| /root/codex_claude_research | gpt-6.1-terra / medium | issues/02-codex-claude-access.md、research/02-codex-claude-access.md | 已完成，写权交回主 Agent |
| /root/opencode_research | gpt-6.1-terra / medium | issues/03-opencode-access.md、research/03-opencode-access.md | 已完成，写权交回主 Agent |
| /root/host_research | gpt-6.1-terra / medium | issues/04-host-integration.md、research/04-host-integration.md | 已完成，写权交回主 Agent |

研究者不操作 Git，不改地图，不递归委派。主 Agent 验收后才更新地图索引、保存研究分支并推送；不切换共享工作区分支。

## 验证

- 创建地图与独立子票后，第二遍写入真实文件依赖和交叉引用。
- 已核对四份研究报告的证据归属和未实测边界，并独立打开 ACP elicitation、Go 下载页、OpenCode ACP 手册和 acpx CLI 文档抽查关键事实。
- 文件引用、标签、状态、阻塞边、分支归档的自动校验首次发现研究报告一处末尾空格，已修正并重新归档；下方记录最终复核。
- 最终复核通过：14 份 Markdown 的本地链接、标签与状态、依赖无环、末尾空格，以及四个研究分支的报告快照和独立修改范围；四张研究票 resolved，两张 grilling 票位于前沿。当前分支 main，用户已有／并发产生的其他文件未纳入研究归档。

## 阻塞与限制

- 尚未运行真实 ACP agent 会话；资料调研不能视为实际三端兼容测试通过。
- 主 Agent 只在研究充分并验收后更新研究票和地图的已完成状态。
- 2026-12-01 自动审批曾拒绝研究分支远端推送，原因是远端归属未验证且缺少明确外传授权；未绕过。2026-12-02 用户明确说“提交，且允许推送到当前仓库”，随后四个研究分支已成功推送，该归档阻塞已解除。

## 研究归档

- `research/t2n-acp-contract`：`5be2943fa6c8f98ff0949ea52eeb660b04cfd328`。
- `research/t2n-codex-claude-access`：`b9ca2f01ac5f7f9708828623f3a196a420e88f9f`。
- `research/t2n-opencode-access`：`c22426e95d205563dfd70cd30ceefb3af91931b1`。
- `research/t2n-host-integration`：`d15688420aa10273732dfcedaab65a8c5dd0e21a`（含一次空格清理提交）。
- 以上各分支仅相对基准新增一份对应报告；归档时共享索引校验未变，当前分支保持 main。2026-12-02 已全部推送到 origin，未合并、未开 PR。

## 当前前沿

- 四张 research 票已完成资料调研并解决，答案与限制留在各票及其研究文档中。
- [实测 CLI 与 stdio MCP 能否流畅完成 Claude Code 人工往返](issues/08-claude-interaction-prototype.md)为当前未认领前沿；四张资料研究票完成并不表示原型验证完成。
- [选择 T2N 的最小产品形态与会话归属](issues/05-choose-shape.md)及[确定三类 agent 的兼容承诺与产品边界](issues/06-compatibility-boundary.md)根据用户要求改为依赖原型，仍未认领、未解决。
- [判定是否推进 T2N 以及还缺什么可行性证据](issues/07-go-no-go.md)仍依赖上述两项人机决策。
- 本轮不自行解决 grilling 票；遵守 wayfinder charting 阶段的停止边界。

## 提交前复核（2026-12-02）

- 明显私钥、GitHub token、OpenAI 风格密钥模式检查未发现匹配；报告不含实际运行会话转录或凭据。
- 已 fetch origin，提交前 main 相对 origin/main 为 ahead 1、behind 0，可正常快进推送，无需重写历史。
- 提交范围为本努力目录和根术语表；用户已有／并发产生的技能、锁文件及 workflows 改动保留，不纳入本次提交。
- 交接文档最初按 handoff 技能保存到 OS 临时目录；2026-12-02 用户进一步要求迁入项目 tmp/，同步修改 handoff 默认位置并以根 .gitignore 的 /tmp/ 规则保持未跟踪，不提交或推送交接内容。
