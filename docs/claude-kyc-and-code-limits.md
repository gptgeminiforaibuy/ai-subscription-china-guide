# Claude 手机号、身份验证和 Claude Code 限额排查

Claude 登录时要求验证码、功能入口要求身份验证、Claude Code 提示用量上限，这三类提示分别对应登录验证、资格验证和用量管理。先保留提示原文，再按对应流程处理。

## 手机号和身份验证

| 页面提示 | 怎么处理 |
| --- | --- |
| 要求接收手机号验证码 | 确认手机号由本人长期控制，核对国家区号、号码格式和短信拦截。持续收不到时，联系 Claude 支持并说明错误。 |
| Claude 内出现身份验证入口 | 从 Claude 登录后的官方入口发起验证，按页面提示使用本人证件。Anthropic 使用 Persona 提供身份验证服务。 |
| 证件无法提交或验证失败 | 记录错误、时间、验证类型和所用设备，去官方帮助中心排查。证件只在官方验证流程中上传，联系支持时先描述问题。 |

账号或地区资格不满足时，向服务商核对当前政策。请自己保管验证码、证件照片和登录信息。验证进度可以在 Claude 的官方页面查看。 [Claude 身份验证说明](https://support.claude.com/en/articles/14328960-identity-verification-on-claude)

## Claude Code 提示用量不足

- **确认计费来源。** 使用 Claude 订阅时，Claude 与 Claude Code 共用订阅用量。使用 Console API 密钥时，按 API 账单管理用量和费用，订阅方案与 API 分别管理。
- **看触发的是哪一类限制。** Anthropic 的当前说明中，Pro 与 Max 有五小时会话限额和周限额。完成验证的 Ultra 账号没有五小时限额，仍有周限额，也可能遇到特定模型的限制。Max 20x 已改名为 Ultra，可用量以官方当前方案和账户提示为准。
- **分清上下文与套餐用量。** 上下文接近上限时，可以缩小任务范围或用 `/compact` 继续当前任务。看到套餐限额提示时，查剩余用量和重置时间。清理上下文不会重置套餐额度。

[Claude Code 订阅与限额](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan) · [Ultra 方案变更公告](https://claude.com/changelog/ultra-plan) · [Claude Code 模型、用量和限额](https://support.claude.com/en/articles/14552983-models-usage-and-limits-in-claude-code)

## 减少无关上下文

先在终端定位路径与首个错误，再把相关文件和需要验证的结果交给 Claude Code。任务切换时用 `/clear` 开新会话，继续同一任务时可用 `/compact` 保留当前进度。把常用测试命令、关键约束和目录范围写进精简的 `CLAUDE.md`，并把临时日志留在需要时再读。 [Claude Code 命令](https://code.claude.com/docs/en/commands) · [Claude Code 项目记忆](https://code.claude.com/docs/en/memory)
