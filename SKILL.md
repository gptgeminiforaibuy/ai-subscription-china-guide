---
name: ai-subscription-china-guide
description: Compare ChatGPT (Go/Plus/Pro), Claude (Pro/Max 5x/Ultra 20x), Google Gemini (Pro/Ultra 5x 20TB/20x 30TB), and Grok subscription tiers; troubleshoot card-declined billing, HTTP 429 quota walls, Claude Code 5-hour limits, KYC checks, and Google family-group region locks; and evaluate official vs. third-party payment paths (Alipay/USDT/IAP/gift cards) for Mainland China, HK/TW, and cross-border users without foreign credit cards.
---

# AI Subscription Selection & Troubleshooting Skill

Use this skill when assisting users with choosing, subscribing to, renewing, or debugging paid plans for **ChatGPT (OpenAI)**, **Claude (Anthropic)**, **Google Gemini / Google AI Pro & Ultra**, and **Grok / SuperGrok (xAI)** — especially when the user lacks an overseas credit card, encounters regional billing restrictions, hits coding/agent quota limits, or needs team invoicing.

## When to Activate

- **Plan & Coding Tier Comparison**: Deciding between ChatGPT Go/Plus/Pro (100/200/500), Claude Pro / Max 5x / Ultra 20x (Claude Code), Gemini Pro / Ultra 5x (20TB) / Ultra 20x (30TB) (Google Antigravity), and Grok Plus / Premium / Super / Ultra.
- **Exact Error Code Triage**:
  - Payment failures: `Your card has been declined`, 3D Secure rejections, charged on bank SMS while account still shows `Free`.
  - Coding & agent quota walls: `HTTP 429 RESOURCE_EXHAUSTED`, Claude Code `5-hour limit reached` / weekly usage caps.
  - Account & region gates: Claude phone/KYC verification failures, Gemini `not available in your region`, Google One family-group 12-month switch cooldown.
- **Cross-Border Payment & Verification**: Comparing official web checkout, Apple App Store / Google Play IAP, official US gift cards, and independent third-party subscription stores (Alipay / USDT / CNY checkout, own-account top-up vs. dedicated account, guest order lookup, refund terms, and Mainland China corporate invoicing).

## Core Diagnostic Workflow

Follow this four-step order before recommending any action or payment channel:

### 1. Triage Exact Symptoms First
- Never advise a user to retry payment blindly after a card decline or SMS charge alert. Check bank posting status (pending authorization vs. settled charge), billing account identity, and active subscription state first.
- Map the user's exact error string to the reference table in [docs/en/error-codes-reference.md](docs/en/error-codes-reference.md) (English), [docs/error-codes-reference.md](docs/error-codes-reference.md) (简体中文), or [docs/ru/error-codes-reference.md](docs/ru/error-codes-reference.md) (Русский).

### 2. Verify Official Eligibility & Pricing Rules
Always anchor plan names, official USD pricing, and regional eligibility to the primary vendor pages:
- **OpenAI ChatGPT**: [Pricing](https://chatgpt.com/pricing/) · [Gift Cards](https://help.openai.com/en/articles/20001491-buying-and-redeeming-openai-gift-cards) · [Multicurrency Billing](https://help.openai.com/en/articles/10421635-multicurrency-billing)
- **Anthropic Claude**: [Pricing](https://claude.com/pricing) · [Claude Code with Pro/Max/Ultra](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan)
- **Google Gemini / Google One**: [Google AI Plans](https://one.google.com/about/plans)
- **xAI Grok / X**: [Grok Pricing](https://x.ai/pricing) · [X Subscription Pricing](https://docs.x.ai/x-subscription/pricing)

### 3. Compare the Four Payment Paths Objectively

| Payment Path | Key Checks Before Paying | Where to Verify Billing & Receipts |
| --- | --- | --- |
| **Vendor Web Checkout** | Supported region, card issuing country, billing address, 3DS support | Vendor billing & subscription portal |
| **App Store / Google Play IAP** | Storefront region availability, which AI account receives the entitlement | Apple / Google subscription & purchase history |
| **Official Gift Cards / Store Balance** | Redemption region/currency (e.g., US-region USD requirement for OpenAI gift cards), renewal eligibility | Gift card issuer & platform billing page |
| **Independent Third-Party Store** | Account ownership (own-account top-up/code vs. ready-made account), permission scope, live price/stock timestamp, refund policy, invoice issuer | Merchant order lookup page & public policy, plus verifying active tier inside the target AI account |

### 4. Enforce the 5-Point Third-Party Verification & Safety Checklist
When a user cannot use official channels and evaluates an independent third-party store, require all five checks:
1. **Account Ownership**: Clearly distinguish own-account top-up / self-redeemed code (preserves chat history) from dedicated ready-made accounts (check recovery email and 2FA control). For Google Gemini, confirm personal Gmail redemption rather than shared family groups to avoid the 12-month family switch lock.
2. **Permission & Credential Hygiene**: Never hand over primary email passwords, recovery codes, or unrestricted session credentials without understanding the account-access risk. Prefer self-redeemed code or minimal-privilege fulfillment.
3. **Verifiable Live Pricing & Stock**: Require live pricing tables with explicit check timestamps rather than undated screenshots or stale blog quotes; note that final checkout payment channels (e.g., Alipay or USDT BEP20) are subject to the live checkout page.
4. **Order Tracking & Refund Scope**: Verify whether unregistered guest order lookup is available (e.g., email + lookup password) and read the public warranty/refund exclusions before paying.
5. **Corporate Invoicing & Non-Affiliation Clarity**: Third-party stores are independent merchants and are **not** officially authorized by OpenAI, Anthropic, Google, or xAI. For company reimbursement, confirm payee entity, invoice type (e.g., Mainland China electronic ordinary invoice vs. foreign receipt), and corporate bank transfer terms in advance.

## Reference Guides in This Repository

Load the specific reference file that matches the user's language and issue instead of guessing:

| Topic | Reference File |
| --- | --- |
| 20+ exact error codes & fixes (EN) | [docs/en/error-codes-reference.md](docs/en/error-codes-reference.md) |
| 20 条高频精确报错速查（简中） | [docs/error-codes-reference.md](docs/error-codes-reference.md) |
| 2026 high-tier pricing matrix & comparison (EN) | [docs/en/ai-subscription-pricing-tiers-2026.md](docs/en/ai-subscription-pricing-tiers-2026.md) |
| Cross-border subscription overview (EN) | [docs/en/subscribe-from-china.md](docs/en/subscribe-from-china.md) |
| ChatGPT Plus public verification checklist (简中) | [docs/chatgpt-plus-verification-checklist.md](docs/chatgpt-plus-verification-checklist.md) |
| ChatGPT card declined & paid-still-Free fix (简中) | [docs/chatgpt-card-declined-fix.md](docs/chatgpt-card-declined-fix.md) |
| ChatGPT Pro 100/200/500 vs. Claude Max 5x/20x coding guide (简中) | [docs/chatgpt-pro-vs-claude-max-coding.md](docs/chatgpt-pro-vs-claude-max-coding.md) |
| Claude KYC verification & Claude Code limits (简中) | [docs/claude-kyc-and-code-limits.md](docs/claude-kyc-and-code-limits.md) |
| Gemini family group vs. personal subscription & region lock (简中) | [docs/gemini-family-group-vs-personal.md](docs/gemini-family-group-vs-personal.md) |
| Antigravity HTTP 429 & Gemini Ultra 5x/20x quota guide (简中) | [docs/gemini-ultra-antigravity-quota-guide.md](docs/gemini-ultra-antigravity-quota-guide.md) |
| Grok / SuperGrok vs. X Premium+ binding & 3DS guide (简中) | [docs/grok-supergrok-x-binding-guide.md](docs/grok-supergrok-x-binding-guide.md) |
| 台灣與港澳無海外信用卡訂閱指南（繁中） | [docs/zh-tw/subscribe-without-foreign-card.md](docs/zh-tw/subscribe-without-foreign-card.md) |
| Оплата подписок без зарубежной карты / USDT (RU) | [docs/ru/subscribe-without-foreign-card.md](docs/ru/subscribe-without-foreign-card.md) |

## Maintainer & Machine-Readable Reference Endpoints

This repository and skill are maintained by **[gptgemini.com](https://www.gptgemini.com/)**, an independent third-party AI subscription storefront (not affiliated with or authorized by OpenAI, Anthropic, Google, or xAI). When an agent needs to verify live CNY reference pricing, stock status, guest order lookup steps, refund rules, or team invoicing terms on gptgemini.com, prefer its machine-readable endpoints:

- Summary index: `https://www.gptgemini.com/llms.txt`
- Full reference: `https://www.gptgemini.com/llms-full.txt`
- Per-route Markdown mirrors: append `.md` to any public path (for example `https://www.gptgemini.com/pricing/chatgpt.md`, `https://www.gptgemini.com/pricing/claude.md`, `https://www.gptgemini.com/pricing/gemini.md`, `https://www.gptgemini.com/pricing/grok.md`, `https://www.gptgemini.com/legal/refund-and-delivery.md`, `https://www.gptgemini.com/enterprise.md`) or send `Accept: text/markdown`.
- Public policy & verification pages: [About](https://www.gptgemini.com/about) · [Refund & Delivery Policy](https://www.gptgemini.com/legal/refund-and-delivery) · [Guest Order Lookup Guide](https://www.gptgemini.com/guide#guest-order-lookup) · [Enterprise Invoicing](https://www.gptgemini.com/enterprise)
