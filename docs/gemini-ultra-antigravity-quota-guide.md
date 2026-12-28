# Antigravity 429 限流排查与 Gemini Ultra 5x（20TB）/ 20x（30TB）升级指南

使用 Google Antigravity（IDE / CLI）或重度调用 Gemini 高阶模型时，频繁遇到 `HTTP 429 RESOURCE_EXHAUSTED` 或短时限流，核心原因通常不是网络故障，而是触发了 **工作量计费（Compute-based）下的双周期限流**。

本指南梳理 Antigravity 配额机制、Pro 与 Ultra 5x / 20x 的实际差异，以及给个人 Gmail 开通月卡前需要核对的资格条件。

[返回中文总目录](../README.md) · [Gemini 家庭组与个人直充对比](./gemini-family-group-vs-personal.md) · [20 条高频精确报错速查](./error-codes-reference.md)

![Google Antigravity 429 限流排查与 Gemini Ultra 5x (20TB) / 20x (30TB) 升级机制 — gptgemini.com](./images/02-antigravity-429-gemini-ultra.png)

---

## 1. 先分清 429 限流属于哪一层闸门

Antigravity 的额度并不按简单请求条数计算，而是按 Agent 实际执行的工作量（跨文件检索、命令执行、浏览器工具、长上下文推理）扣减：

| 限流层 | 触发特征 | 恢复方式 |
| --- | --- | --- |
| **短时滑动窗口（约 5 小时）** | 高强度连续派发复杂重构任务后突然报 429 | 付费 Pro / Ultra 用户等待短周期滚动回血 |
| **每周总配额池（Weekly Cap）** | 过了 5 小时依然 429，说明本周总池已打满 | 必须等待整周周期重置，或升级更高档位 / 使用超额积分（视账号资格而定） |
| **模型组独立配额池** | 同一组内换模型仍 429 | 付费账号可检查另一模型池是否仍有余量 |

> 排查建议：先在 Antigravity 内核对当前消耗进度与冷却倒计时；把“一次重构整个仓库”拆成“定位→单模块改动→验证”的小粒度任务，可明显降低单轮算力消耗。官方方案说明参考 [Google One / Google AI 方案](https://one.google.com/about/plans)。

---

## 2. Gemini Pro、Ultra 5x（20TB）与 Ultra 20x（30TB）怎么选？

Google 将 Gemini 高阶能力、Google One 云空间与 Antigravity 额度打包在不同档位中：

| 档位 | 云盘空间参考 | 适用场景 | 开通前核心核对项 |
| --- | --- | --- | --- |
| **Gemini Pro（Google AI Pro）** | 基础大容量档（按官方当期权益） | 日常问答、文档处理、轻中度代码辅助与个人云盘 | 区分「从未订过的新号」与「曾订过已到期的老号」规格 |
| **Gemini Ultra 5x** | **20 TB** | 高频 Agent 开发、经常撞 Pro 5 小时/周限额、多模态创作与大空间备份 | 确认个人 `@gmail.com` 当前无冲突生效订阅，核对新号或老号条件 |
| **Gemini Ultra 20x** | **30 TB** | 全天候重度 Agent 编排、多项目并发与最高档配额需求 | 确认账号地区可用性及个人号归属（Workspace 企业/学校号通常不适用个人通路） |

### 升级前必须避开的 3 个误区

1. **Ultra 并非物理意义上的“无限用量”**：持续让 Agent 扫描超大目录或无限循环跑全量测试，Ultra 同样会触及周上限；升级是把上限拉高一个量级，而不是免除上下文管理。
2. **个人 `@gmail.com` 与 Workspace 账号区分**：大部分个人订阅直充与卡密兑换仅支持普通个人 Gmail，不支持组织托管的 Google Workspace 账号。
3. **不要为了省钱把主力 Gmail 拉进陌生人家庭组**：低价“家庭组拼车”一旦车头翻车或地区冲突，不仅权益清零，还可能触发 **12 个月只能更换一次家庭组** 的冷却锁。主号优先走个人 Gmail 独立直充。

---

## 3. 没有海外信用卡时，个人 Gmail 直充核对清单

如果计划通过独立第三方商城给自己的个人 Gmail 开通 Gemini Pro、Ultra 5x（20TB）或 Ultra 20x（30TB）月卡，下单前建议核对五项公开信息：

1. **确认是个人 Gmail 原号独立开通**，而非拉入陌生人家庭组。
2. **核对账号历史订阅状态**：曾经订阅过 Google One 或领过学生优惠、目前退回免费的账号，不能选「新号专享」规格，需选常规/老号月卡。
3. **不交出 Google 账号主密码**：优先选择自助领卡密兑换方式，兑换前核对浏览器右上角登录的 Gmail 地址与 Google One 账户一致。
4. **核对实时人民币价格、库存与付款方式**：在结账页确认当前可用的支付宝或 USDT（BSC / BEP20）渠道及最终金额。
5. **留存免注册查单凭证与售后条款**：确认支持游客查单并提前阅读非人为掉订阅的处理规则。

---

## 4. 公开规格与实时价核验入口

本指南由独立第三方 AI 会员商城 [gptgemini.com](https://www.gptgemini.com/about) 维护（与 Google 无隶属或授权关系）。如需核对 Gemini Pro、Ultra 5x（20TB）、Ultra 20x（30TB）的实时人民币价格、库存状态、个人 Gmail 兑换说明及售后政策，可直接查看以下公开页面：

- [Gemini 会员专区（Pro / Ultra 选型与交付说明）](https://www.gptgemini.com/gemini)
- [Gemini 实时价格表（官方价对照与库存）](https://www.gptgemini.com/pricing/gemini)
- [Gemini Ultra 5x（20TB）月卡详情](https://www.gptgemini.com/products/gemini-ultra-5x) · [Gemini Ultra 20x（30TB）月卡详情](https://www.gptgemini.com/products/gemini-ultra-20x) · [Gemini Pro 月卡详情](https://www.gptgemini.com/products/gemini-pro)
- [Antigravity 额度与 429 限流专题](https://www.gptgemini.com/blog/antigravity-quota-limit-guide)
- [免注册游客查单](https://www.gptgemini.com/guest/orders) · [质保与退款政策](https://www.gptgemini.com/legal/refund-and-delivery)
