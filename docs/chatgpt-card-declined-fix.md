# ChatGPT 绑卡被拒，或扣款后仍显示 Free 怎么排查？

付款页提示 `Your card was declined` 时，先核对发卡地区、账单地址和银行验证。如果银行已经发来交易通知，暂停重复付款，先查这笔交易是否入账，再核对购买时登录的 ChatGPT 账号。 [OpenAI 绑卡拒付说明](https://help.openai.com/en/articles/7232916-why-was-my-credit-card-declined)

## 官网绑卡被拒

| 遇到的情况 | 下一步 |
| --- | --- |
| 所在地区或发卡地区不受支持 | 查 OpenAI 公布的地区和支付政策。向银行确认发卡地区，别只看卡面标志或结算币种。 |
| 银行弹出验证，或页面显示需要认证 | 在发卡行的验证页面或 App 完成确认。验证反复失败时，问银行是否允许这笔线上、跨境或周期扣款。 |
| 发卡行看不到这笔交易 | 核对付款页的持卡信息和真实账单地址。若页面卡在验证前，可换浏览器或用无痕窗口重新打开结账页。 |
| 续费失败后已换卡 | 回原购买渠道查续订状态。网页订阅核对是否仍有待付账单，手机内购去应用商店查。 |

通用的拒付提示给出的信息有限。发卡行能查交易授权，服务商能查订单与账户状态。联系支持时可提供时间、金额及经过脱敏的错误截图。 [OpenAI 续费付款排查](https://help.openai.com/en/articles/7242622-troubleshooting-chatgpt-plus-or-pro-renewal-payments)

## 收到银行通知，但还是 Free

1. **查交易状态。** 请银行确认交易是待入账、已撤销还是已入账。记录交易时间、金额与币种。
2. **找购买凭证。** 网页订阅去 ChatGPT 的账单设置查，内购到 Apple 或 Google 的收据与订阅记录查，第三方订单去收款方的订单页查。
3. **核对 ChatGPT 登录方式。** 用购买时的账号和登录方式重进。开着多个账号或工作区时，切到购买所用的个人账号与工作区查看。
4. **按渠道恢复或联系支持。** App Store 订阅可按 OpenAI 指引在 iOS App 里尝试恢复购买。已入账且仍无权益时，带收据或订单号联系原收款渠道核对。

联系支持前遮盖完整卡号、安全码和无关的个人信息。银行交易通知、平台收据与 ChatGPT 显示的套餐状态，分别用来判断支付、订单和权益。 [OpenAI 订阅访问排查](https://help.openai.com/en/articles/20001056-troubleshooting-chatgpt-subscription-access-and-account-changes) · [ChatGPT 账单管理](https://help.openai.com/en/articles/9039756-managing-billing-for-chatgpt-and-the-api-platform)

## 换付款渠道前

先确认原订单不会继续扣款，再核对新渠道是否支持你所在的地区和当前账号。从网页改为内购时，查看原订阅的到期与续费状态。通过第三方购买时，确认是给本人账号充值还是交付另一个账号，以及由谁处理发票与退款。 [ChatGPT 官方结账与内购说明](https://help.openai.com/en/articles/10421635-multicurrency-billing) · [gptgemini.com ChatGPT 规格说明](https://www.gptgemini.com/pricing/chatgpt)
