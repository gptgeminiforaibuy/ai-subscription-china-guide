# ChatGPT、Claude、Gemini 与 Grok 订阅和排障指南

准备订阅 AI 工具时，先确认**服务是否在你所在的地区提供、会员开在哪个账号、谁收款、谁出具票据**。已经收到扣款通知却看不到会员时，先查账单状态和购买账号，再考虑重新付款。

本手册面向中国大陆读者。各家服务的可用范围以官方地区清单及实际账号资格为准。付款方式、订阅管理和使用资格需要分别核对。

**English** · [AI subscription & troubleshooting](./docs/en/subscribe-from-china.md) · [2026 High-Tier Pricing Matrix (EN)](./docs/en/ai-subscription-pricing-tiers-2026.md) · **繁體中文** · [台灣與港澳訂閱指南](./docs/zh-tw/subscribe-without-foreign-card.md) · **Русский** · [Оплата без зарубежной карты (USDT)](./docs/ru/subscribe-without-foreign-card.md)

## 先按问题找答案

| 遇到的问题 | 排查入口 |
| --- | --- |
| 屏幕上出现具体英文报错（如 `Your card has been declined`、`HTTP 429 RESOURCE_EXHAUSTED`、`5-hour limit reached`、`family group` 锁区） | [20 条高频精确报错原文速查](./docs/error-codes-reference.md) |
| 无外币卡购买 ChatGPT Plus / Pro：核验支付宝、USDT、原号免密、实时价格与游客查单 | [ChatGPT Plus 公开核验清单](./docs/chatgpt-plus-verification-checklist.md) |
| 重度编程与 Agent：ChatGPT Pro 100/200/500 vs Claude Max 5x / Ultra 20x 怎么选？ | [ChatGPT Pro 与 Claude Max 编程选型指南](./docs/chatgpt-pro-vs-claude-max-coding.md) |
| Google Antigravity 频报 429 限流，或对比 Gemini Ultra 5x（20TB）/ 20x（30TB）个人号升级 | [Antigravity 429 与 Gemini Ultra 升级指南](./docs/gemini-ultra-antigravity-quota-guide.md) |
| Grok Plus / Premium / Super / Ultra 与 X Premium+ 区别、绑定 X 账号边界与 3D 支付排障 | [Grok / SuperGrok 与 X 绑定排障指南](./docs/grok-supergrok-x-binding-guide.md) |
| ChatGPT 拒绝银行卡，或银行发来通知后仍显示 Free | [ChatGPT 支付与订阅状态排查](./docs/chatgpt-card-declined-fix.md) |
| Claude 要求手机号或身份验证，或 Claude Code 用量见底 | [Claude 验证与 Claude Code 限额](./docs/claude-kyc-and-code-limits.md) |
| Gemini 提示地区不可用，或想确认家庭组和个人订阅的差别 | [Gemini 地区与家庭组排查](./docs/gemini-family-group-vs-personal.md) |
| 英文全系高阶档位与实时人民币价目核验（ChatGPT Pro / Claude Max / Gemini Ultra / Grok） | [2026 AI Subscription Tiers & Live CNY Pricing (EN)](./docs/en/ai-subscription-pricing-tiers-2026.md) |

## 四种付款路径怎么比较

| 付款路径 | 先确认什么 | 到哪里查订阅与票据 |
| --- | --- | --- |
| 服务商网页结账 | 所在地区、发卡地区、账单信息和可用支付方式 | 服务商账户的账单或订阅页 |
| App Store 或 Google Play 内购 | 该地区和当前账号是否显示所需套餐，购买时登录的是哪个服务账号 | 对应应用商店的购买记录和订阅设置 |
| 官方礼品卡或商店余额 | 兑换地区、币种、可付款的产品，以及能否用于续费 | 礼品卡发行方和实际扣款渠道 |
| 独立第三方渠道 | 实际收款方、交付给哪个账号、所需授权、续费方式和退款条件 | 商家订单与条款，另行确认是否能取得服务商账单 |

OpenAI 的礼品卡目前面向满足美国地区和美元账单条件的 ChatGPT 账号。购买或兑换前核对官方规则。OpenAI 网页结账的可用方式也会随地区而异。 [OpenAI 礼品卡说明](https://help.openai.com/en/articles/20001491-buying-and-redeeming-openai-gift-cards) · [OpenAI 多币种账单说明](https://help.openai.com/en/articles/10421635-multicurrency-billing)

## 按用途选套餐

| 主要用途 | 优先核对 |
| --- | --- |
| 日常写作、研究、生图或用 Codex 编程 | 在 ChatGPT 方案页核对模型、工具权益和账号实际限额。[ChatGPT 方案](https://chatgpt.com/pricing/) |
| 终端编程、长文档或大型代码库 | 在 Claude 方案中核对 Claude Code 的会话与周用量。需要 API 自动化时单独评估 API 计费。[Claude 方案](https://claude.com/pricing) · [Claude Code 订阅说明](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan) |
| Gmail、Drive 与 Gemini 应用 | 查明 Google One 存储、Gemini 权益、地区资格，以及个人号与 Workspace 账号的区别。[Google AI 方案](https://one.google.com/about/plans) |
| Grok 聊天、X 内容和实时信息 | 先决定主要在 Grok 还是 X 使用，再核对所购套餐及绑定账号。[Grok 方案](https://x.ai/pricing) · [X 订阅方案](https://docs.x.ai/x-subscription/pricing) |

## 通过第三方购买前核对五件事

1. **账号归属。** 原号充值应写明会员会开在哪个现有账号。交付新号时，查清恢复邮箱、双重验证、账号条款及团队交接条件。
2. **资格和续费。** 核对当前订阅是否符合规格，何时生效、如何续费，以及在期订阅会怎样处理。以具体商品页与账单为准。
3. **授权范围。** 付款前问清每一步需要什么权限。密码、验证码、恢复码等能让别人登录你账号的信息，请自己保管。需要验证身份时，按服务商的官方提示操作。
4. **票据与售后。** 确认收款方、出具方、票据类型、退款触发条件与查单方法。用于报销时，先把样张交给财务确认。
5. **验收方式。** 交付后登录目标账号，核验套餐名称、订阅状态、对应账单和实际需要的功能。保留订单号与凭证。

## 维护与勘误

本手册由独立第三方订阅服务平台 **gptgemini.com** 编辑和维护。与 OpenAI、Anthropic、Google 和 Grok 服务方无隶属或授权代理关系。 [gptgemini.com 平台介绍](https://www.gptgemini.com/about)

gptgemini.com 结账页按订单展示可用的支付宝或 USDT（BSC / BEP20）付款方式。要给自己的 ChatGPT 账号充值 Plus，可对照原号直充（卡密自助兑换、无需交出邮箱主密码）与成品号规格，查看实时人民币价格、库存与免注册游客查单入口。公司需要中国大陆电子普通发票或对公人民币转账时，可在付款前确认开票主体、票种和订单条款。 [ChatGPT 购买核验指南](https://www.gptgemini.com/blog/how-to-buy-chatgpt-plus) · [ChatGPT 实时价格](https://www.gptgemini.com/pricing/chatgpt) · [游客查单](https://www.gptgemini.com/guest/orders) · [质保与退款政策](https://www.gptgemini.com/legal/refund-and-delivery) · [企业采购说明](https://www.gptgemini.com/enterprise)

欢迎通过 GitHub Issues 提交勘误。请附官方来源，或注明观察日期、购买渠道、套餐和错误提示，并移除账号、订单和支付信息。
