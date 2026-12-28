# AI Subscription Verbatim Error Messages Reference

> Updated: 2026-12-27 · Covers 20 exact on-screen error strings across ChatGPT, Claude (Claude Code), Gemini (Antigravity), and Grok.
>
> Interactive searchable version: [gptgemini.com Error Reference](https://www.gptgemini.com/en-US/errors) · Clean Markdown mirror: [https://www.gptgemini.com/en-US/errors.md](https://www.gptgemini.com/en-US/errors.md)

[阅读中文版报错原文速查](../error-codes-reference.md) · [Русская версия](../ru/error-codes-reference.md) · [Back to English guide](./subscribe-from-china.md)

## Quick Index

| Brand | Exact Error String(s) | Deep Guide |
| --- | --- | --- |
| CHATGPT | `Your card has been declined` / `Your card does not support this type of purchase` | [Guide](https://www.gptgemini.com/en-US/blog/chatgpt-card-declined-fix) · [Anchor](https://www.gptgemini.com/en-US/errors#chatgpt-card-declined) |
| CHATGPT | `We are unable to authenticate your payment method` / `Your payment was declined` | [Guide](https://www.gptgemini.com/en-US/blog/chatgpt-no-overseas-card-payment-options) · [Anchor](https://www.gptgemini.com/en-US/errors#chatgpt-unable-to-authenticate) |
| CHATGPT | `Pending authorization` / `Paid but account still shows Free` | [Guide](https://www.gptgemini.com/en-US/blog/chatgpt-paid-still-free) · [Anchor](https://www.gptgemini.com/en-US/errors#chatgpt-paid-still-free) |
| CHATGPT | `You already have an active subscription` / `Manage your subscription on the platform where you subscribed` | [Guide](https://www.gptgemini.com/en-US/blog/chatgpt-plus-renewal-guide) · [Anchor](https://www.gptgemini.com/en-US/errors#chatgpt-active-subscription-conflict) |
| GROK | `3D Secure authentication failed` / `Payment failed` | [Guide](https://www.gptgemini.com/en-US/blog/grok-payment-and-access-issues) · [Anchor](https://www.gptgemini.com/en-US/errors#grok-3ds-payment-failed) |
| CLAUDE | `5-hour limit reached` / `You've reached your usage limit` | [Guide](https://www.gptgemini.com/en-US/blog/claude-code-usage-limits) · [Anchor](https://www.gptgemini.com/en-US/errors#claude-5hour-limit) |
| CLAUDE | `You've reached your weekly usage limit` / `Weekly limit reached` | [Guide](https://www.gptgemini.com/en-US/blog/claude-pro-max-ultra-coding-guide) · [Anchor](https://www.gptgemini.com/en-US/errors#claude-weekly-cap) |
| CLAUDE | `Credit balance is too low` / `rate_limit_error` | [Guide](https://www.gptgemini.com/en-US/blog/how-to-buy-claude-pro) · [Anchor](https://www.gptgemini.com/en-US/errors#claude-code-credit-low) |
| GEMINI | `HTTP 429` / `RESOURCE_EXHAUSTED` | [Guide](https://www.gptgemini.com/en-US/blog/antigravity-quota-limit-guide) · [Anchor](https://www.gptgemini.com/en-US/errors#antigravity-429-exhausted) |
| GEMINI | `Model quota exhausted` / `Quota exceeded` | [Guide](https://www.gptgemini.com/en-US/blog/gemini-pro-vs-ultra-guide) · [Anchor](https://www.gptgemini.com/en-US/errors#antigravity-model-quota) |
| CHATGPT | `You've reached our limit of messages` / `You've hit the Free plan limit` | [Guide](https://www.gptgemini.com/en-US/blog/chatgpt-plans-compared) · [Anchor](https://www.gptgemini.com/en-US/errors#chatgpt-usage-limit) |
| GEMINI | `Gemini isn't currently supported in your country` / `Not available in your region` | [Guide](https://www.gptgemini.com/en-US/blog/gemini-region-unavailable-fix) · [Anchor](https://www.gptgemini.com/en-US/errors#gemini-country-unsupported) |
| GEMINI | `This account isn't eligible for Google AI Pro` / `Offer not available for this account` | [Guide](https://www.gptgemini.com/en-US/blog/how-to-buy-gemini-pro) · [Anchor](https://www.gptgemini.com/en-US/errors#gemini-not-eligible-pro) |
| GEMINI | `Can't join family group` / `It looks like you're not in the same country as the person who invited you` | [Guide](https://www.gptgemini.com/en-US/blog/gemini-family-group-issues) · [Anchor](https://www.gptgemini.com/en-US/errors#gemini-family-country-mismatch) |
| GEMINI | `You can only switch family groups once in a 12-month period` / `You can only switch family groups once every 12 months` | [Guide](https://www.gptgemini.com/en-US/blog/gemini-family-group-issues) · [Anchor](https://www.gptgemini.com/en-US/errors#gemini-family-12month-lock) |
| GEMINI | `Your student discount has ended` / `Student verification expired` | [Guide](https://www.gptgemini.com/en-US/blog/gemini-student-discount-expired) · [Anchor](https://www.gptgemini.com/en-US/errors#gemini-student-expired) |
| CLAUDE | `Your account has been disabled` / `Account suspended` | [Guide](https://www.gptgemini.com/en-US/blog/claude-account-suspended-refund) · [Anchor](https://www.gptgemini.com/en-US/errors#claude-account-disabled) |
| CLAUDE | `Unable to verify phone number` / `Phone number already in use` | [Guide](https://www.gptgemini.com/en-US/blog/claude-phone-kyc-verification) · [Anchor](https://www.gptgemini.com/en-US/errors#claude-phone-kyc-failed) |
| GROK | `SuperGrok not active` / `Subscription not linked to X account` | [Guide](https://www.gptgemini.com/en-US/blog/grok-x-account-binding) · [Anchor](https://www.gptgemini.com/en-US/errors#grok-x-not-syncing) |
| CHATGPT | `Account not eligible for code redemption` / `Code already redeemed or expired` | [Guide](https://www.gptgemini.com/en-US/blog/chatgpt-top-up-card-activation-security) · [Anchor](https://www.gptgemini.com/en-US/errors#chatgpt-code-redemption-check) |

## Payment Declines & 3D Secure

### `Your card has been declined` / `Your card does not support this type of purchase`

- **Typical prompt**: Card rejected at Stripe checkout or recurring charge unsupported
- **Root cause**: The issuing bank blocked cross-border recurring charges, Stripe rejected the prepaid or virtual card BIN, or the billing region mismatched.
- **Verification steps**:
  1. Check your bank or card app to verify whether the charge is pending or settled before retrying.
  2. Confirm the card allows international online recurring billing and avoid switching network regions mid-checkout.
  3. If the card keeps failing, compare mobile in-app billing or verify own-account top-up options for a Free account.
- **References**: [OpenAI: Why was my credit card declined?](https://help.openai.com/en/articles/7232916-why-was-my-credit-card-declined) · [Full guide](https://www.gptgemini.com/en-US/blog/chatgpt-card-declined-fix) · [Online entry](https://www.gptgemini.com/en-US/errors#chatgpt-card-declined)

### `We are unable to authenticate your payment method` / `Your payment was declined`

- **Typical prompt**: 3D Secure challenge failed or Stripe risk block
- **Root cause**: 3D Secure authentication timed out, browser extensions blocked the bank verification modal, or Stripe risk scoring flagged the card and IP.
- **Verification steps**:
  1. Disable pop-up or ad blockers so the 3D Secure challenge loads cleanly and confirm SMS/app OTP delivery.
  2. Wait 24 hours after multiple failed attempts instead of retrying repeatedly on the same session.
  3. If you do not have a supported foreign card, compare mobile in-app billing or check own-account top-up requirements.
- **References**: [OpenAI: Multicurrency billing](https://help.openai.com/en/articles/10421635-multicurrency-billing) · [Full guide](https://www.gptgemini.com/en-US/blog/chatgpt-no-overseas-card-payment-options) · [Online entry](https://www.gptgemini.com/en-US/errors#chatgpt-unable-to-authenticate)

### `Pending authorization` / `Paid but account still shows Free`

- **Typical prompt**: Card SMS received, yet ChatGPT still shows Free tier
- **Root cause**: Usually caused by a pending bank authorization that never settled, signing into a different email (such as Apple Hide My Email), or an unsynced in-app receipt.
- **Verification steps**:
  1. Verify whether the charge is pending or posted and identify the billing merchant (OpenAI, Apple, or Google).
  2. Check the exact email address inside ChatGPT settings against the receipt or redeemed account.
  3. Use Restore Purchases in the mobile app, or check your order status in Guest Order Lookup if purchased here.
- **References**: [OpenAI: Upgrading on iOS and restoring purchases](https://help.openai.com/en/articles/7905739-chatgpt-ios-app-upgrading-to-a-paid-subscription) · [Full guide](https://www.gptgemini.com/en-US/blog/chatgpt-paid-still-free) · [Online entry](https://www.gptgemini.com/en-US/errors#chatgpt-paid-still-free)

### `You already have an active subscription` / `Manage your subscription on the platform where you subscribed`

- **Typical prompt**: Existing active plan managed by another billing channel
- **Root cause**: The account currently has an active subscription or is billed via Apple App Store / Google Play, preventing direct web stacking.
- **Verification steps**:
  1. Check your renewal date and original billing provider (web, Apple, or Google Play) in ChatGPT settings.
  2. Cancel auto-renewal in the original store and wait until the account returns to Free before switching channels.
  3. Card top-up codes require a Free personal account, while iOS overwrite renewals start from activation date—check SKU rules before ordering.
- **References**: [OpenAI: Avoid double charging across iOS, Android, and web](https://help.openai.com/en/articles/20001043-how-do-i-avoid-being-charged-twice-if-i-subscribe-to-chatgpt-on-ios-android-and-the-web) · [Full guide](https://www.gptgemini.com/en-US/blog/chatgpt-plus-renewal-guide) · [Online entry](https://www.gptgemini.com/en-US/errors#chatgpt-active-subscription-conflict)

### `3D Secure authentication failed` / `Payment failed`

- **Typical prompt**: xAI or X checkout rejected 3DS verification
- **Root cause**: Both xAI and X require strict 3D Secure verification; many virtual cards and mismatched billing regions fail authentication.
- **Verification steps**:
  1. Check whether you are paying on grok.com (standalone xAI billing) or x.com (X Premium+), as they are billed separately.
  2. Inspect your card app for pending authorizations and confirm 3DS OTP prompts are enabled.
  3. If your card continues to fail, verify existing X Premium entitlements first and compare standalone Grok plans.
- **References**: [X Help Center: About X Premium billing](https://help.x.com/en/using-x/x-premium) · [Full guide](https://www.gptgemini.com/en-US/blog/grok-payment-and-access-issues) · [Online entry](https://www.gptgemini.com/en-US/errors#grok-3ds-payment-failed)

## Usage Caps & HTTP 429 Limits

### `5-hour limit reached` / `You've reached your usage limit`

- **Typical prompt**: Rolling 5-hour session cap reached in Claude or Claude Code
- **Root cause**: Claude web and Claude Code share a rolling 5-hour usage window; large codebases, long threads, and heavy models consume it quickly.
- **Verification steps**:
  1. Check the reset timestamp displayed in the banner—this is a temporary rate limit, not an account ban.
  2. Run /compact or start a fresh thread to cut repeated context tokens per turn.
  3. If 5-hour caps interrupt work daily, compare Claude Max 5x and Ultra 20x tiers.
- **References**: [Anthropic: Using Claude Code with Pro, Max, or Ultra](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan) · [Full guide](https://www.gptgemini.com/en-US/blog/claude-code-usage-limits) · [Online entry](https://www.gptgemini.com/en-US/errors#claude-5hour-limit)

### `You've reached your weekly usage limit` / `Weekly limit reached`

- **Typical prompt**: 7-day cumulative usage cap reached
- **Root cause**: Alongside the 5-hour window, Claude enforces a 7-day rolling usage cap that heavy multi-day Claude Code workloads can hit.
- **Verification steps**:
  1. Open Claude usage settings to check the exact weekly reset date—this is not a suspension.
  2. Route lighter tasks to smaller models or keep prompts focused to stretch remaining budget.
  3. For sustained daily coding, compare Claude Max 5x and Ultra 20x pricing.
- **References**: [Anthropic: Claude subscription weekly limits](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan) · [Full guide](https://www.gptgemini.com/en-US/blog/claude-pro-max-ultra-coding-guide) · [Online entry](https://www.gptgemini.com/en-US/errors#claude-weekly-cap)

### `Credit balance is too low` / `rate_limit_error`

- **Typical prompt**: Claude Code asks for API credits despite having Pro or Max
- **Root cause**: The CLI is reading an ANTHROPIC_API_KEY environment variable or Console billing account instead of your personal Pro/Max subscription.
- **Verification steps**:
  1. Check whether ANTHROPIC_API_KEY is exported in your shell profile or project .env file.
  2. Unset the API key and sign in again with your personal Claude subscription account.
  3. If using a company-managed workspace, verify billing policy with your admin before buying a personal plan.
- **References**: [Anthropic: Subscription vs API billing in Claude Code](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan) · [Full guide](https://www.gptgemini.com/en-US/blog/how-to-buy-claude-pro) · [Online entry](https://www.gptgemini.com/en-US/errors#claude-code-credit-low)

### `HTTP 429` / `RESOURCE_EXHAUSTED`

- **Typical prompt**: Rate limit or quota pool exhausted in Google Antigravity
- **Root cause**: Either burst concurrency triggered a temporary RPM throttle or your free / Pro quota pool has been depleted.
- **Verification steps**:
  1. Pause for a few minutes and lower concurrent tasks to separate burst throttling from pool exhaustion.
  2. Confirm the Google account signed into Antigravity matches the Gmail holding your Google AI Pro or Ultra plan.
  3. If you hit limits daily on the free tier, compare Google AI Pro and Ultra plans.
- **References**: [Google Antigravity official pricing and quotas](https://antigravity.google/pricing/) · [Full guide](https://www.gptgemini.com/en-US/blog/antigravity-quota-limit-guide) · [Online entry](https://www.gptgemini.com/en-US/errors#antigravity-429-exhausted)

### `Model quota exhausted` / `Quota exceeded`

- **Typical prompt**: Selected frontier model quota depleted
- **Root cause**: High-tier models track separate refresh windows and weekly budgets; exhausting one pool requires waiting or switching models.
- **Verification steps**:
  1. Check the reset countdown in your client to confirm whether only one model tier is depleted.
  2. Switch routine tasks to a lighter model to preserve flagship quota.
  3. If Pro limits are consistently too tight, compare Google AI Pro vs Ultra tiers.
- **References**: [Google: Changes to Antigravity plans](https://antigravity.google/blog/changes-to-antigravity-plans/) · [Full guide](https://www.gptgemini.com/en-US/blog/gemini-pro-vs-ultra-guide) · [Online entry](https://www.gptgemini.com/en-US/errors#antigravity-model-quota)

### `You've reached our limit of messages` / `You've hit the Free plan limit`

- **Typical prompt**: Message or advanced model cap reached for the current window
- **Root cause**: Your Free or Plus account hit the per-window cap for flagship reasoning, image generation, or deep research.
- **Verification steps**:
  1. Confirm in settings that you are signed into your paid account rather than a secondary Free account.
  2. Check the reset time shown in the prompt and use a lighter model for basic tasks.
  3. If you hit Plus caps regularly, compare ChatGPT Go, Plus, and Pro tiers.
- **References**: [OpenAI: What is ChatGPT Plus?](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus) · [Full guide](https://www.gptgemini.com/en-US/blog/chatgpt-plans-compared) · [Online entry](https://www.gptgemini.com/en-US/errors#chatgpt-usage-limit)

## Region Locks & Google Family Group

### `Gemini isn't currently supported in your country` / `Not available in your region`

- **Typical prompt**: Region restriction on Gemini access
- **Root cause**: Your current network IP, Google account country association, or cached session resolves to an unsupported location.
- **Verification steps**:
  1. Switch to a supported country network location and test in a private browser window.
  2. Review your Google account country association and age/Workspace eligibility.
  3. Buying Google AI Pro does not bypass Google region rules—verify free Gemini access first.
- **References**: [Google Help: Where Gemini is available](https://support.google.com/gemini/answer/13575153) · [Full guide](https://www.gptgemini.com/en-US/blog/gemini-region-unavailable-fix) · [Online entry](https://www.gptgemini.com/en-US/errors#gemini-country-unsupported)

### `This account isn't eligible for Google AI Pro` / `Offer not available for this account`

- **Typical prompt**: Google account ineligible for AI Pro or introductory offer
- **Root cause**: Usually triggered by a Workspace school/work account, age restriction, or trying to claim a new-subscriber offer on an account with past Google One billing.
- **Verification steps**:
  1. Verify you are using a personal @gmail.com account rather than an admin-managed Workspace account.
  2. Check Google One subscription history for any past trial, paid plan, or student offer.
  3. If the account had a prior subscription, select a regular monthly top-up option rather than a first-time offer.
- **References**: [Google One: Google AI plan eligibility](https://support.google.com/googleone/answer/14534406) · [Full guide](https://www.gptgemini.com/en-US/blog/how-to-buy-gemini-pro) · [Online entry](https://www.gptgemini.com/en-US/errors#gemini-not-eligible-pro)

### `Can't join family group` / `It looks like you're not in the same country as the person who invited you`

- **Typical prompt**: Family group country mismatch between invitee and manager
- **Root cause**: Google requires all family members to share the exact same Google Play country and payment profile region.
- **Verification steps**:
  1. Open pay.google.com and check for leftover payment profiles in another country.
  2. Keep in mind Google Play country changes are generally limited to once per 12 months.
  3. To avoid shared-group lockouts altogether, consider an individual own-Gmail Google AI Pro subscription.
- **References**: [Google One: Share with family group requirements](https://support.google.com/googleone/answer/9004015) · [Full guide](https://www.gptgemini.com/en-US/blog/gemini-family-group-issues) · [Online entry](https://www.gptgemini.com/en-US/errors#gemini-family-country-mismatch)

### `You can only switch family groups once in a 12-month period` / `You can only switch family groups once every 12 months`

- **Typical prompt**: 12-month Google family group switch cooldown triggered
- **Root cause**: Google restricts accounts to one family group switch per 12 months; hopping between shared groups locks the account out of joining new groups.
- **Verification steps**:
  1. Check your Google Drive / Gmail storage usage so you stay below 15 GB and keep receiving email.
  2. Do not buy another family-share invite—the 12-month cooldown cannot be bypassed.
  3. You can still activate an individual Google AI Pro subscription on your own Gmail without joining a family group.
- **References**: [Google Help: Leave or switch a family group](https://support.google.com/families/answer/6317858) · [Full guide](https://www.gptgemini.com/en-US/blog/gemini-family-group-issues) · [Online entry](https://www.gptgemini.com/en-US/errors#gemini-family-12month-lock)

### `Your student discount has ended` / `Student verification expired`

- **Typical prompt**: Gemini student offer ended or eligibility revoked
- **Root cause**: The promotional student term ended or student verification failed; unless canceled, Google One typically renews at standard pricing.
- **Verification steps**:
  1. Sign into Google One with the enrolled Gmail to inspect the next charge date, amount, and plan status.
  2. Cancel before renewal if you do not want standard billing, and review Drive storage above 15 GB.
  3. Once the student plan ends, the Gmail is no longer eligible for first-time offers—check regular monthly top-up options.
- **References**: [Google One: Google AI plans and renewal](https://one.google.com/about/google-ai-plans/) · [Full guide](https://www.gptgemini.com/en-US/blog/gemini-student-discount-expired) · [Online entry](https://www.gptgemini.com/en-US/errors#gemini-student-expired)

## Account Holds, Verification & Redemption

### `Your account has been disabled` / `Account suspended`

- **Typical prompt**: Claude account disabled or suspended by Anthropic
- **Root cause**: Triggered by high-risk IP patterns, billing disputes, or policy review—distinct from temporary 5-hour or weekly usage caps.
- **Verification steps**:
  1. Check your inbox for Anthropic's official notice to confirm an account hold rather than a usage cap.
  2. Submit Anthropic's official appeal form and check your original payment channel for any automatic refund.
  3. If ordered through gptgemini.com, keep your order number and screenshot and review the SKU terms and refund policy.
- **References**: [Anthropic: Paid plan billing and account FAQs](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs) · [Full guide](https://www.gptgemini.com/en-US/blog/claude-account-suspended-refund) · [Online entry](https://www.gptgemini.com/en-US/errors#claude-account-disabled)

### `Unable to verify phone number` / `Phone number already in use`

- **Typical prompt**: SMS verification rejected or phone number limit reached
- **Root cause**: Anthropic blocks most VoIP and public SMS-receiver numbers, or the number has already reached its account verification limit.
- **Verification steps**:
  1. Pause repeated OTP requests to avoid temporary throttling and use a standard carrier SIM in a supported region.
  2. Keep SMS verification codes and account credentials private.
  3. If you cannot complete registration on a new account, review the rules and limits of ready-made accounts before ordering.
- **References**: [Anthropic: Account verification & billing FAQs](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs) · [Full guide](https://www.gptgemini.com/en-US/blog/claude-phone-kyc-verification) · [Online entry](https://www.gptgemini.com/en-US/errors#claude-phone-kyc-failed)

### `SuperGrok not active` / `Subscription not linked to X account`

- **Typical prompt**: SuperGrok subscription does not appear on X or vice versa
- **Root cause**: Signing into grok.com with a standalone email or Google/Apple login that is not linked to your X handle, or confusing standalone SuperGrok with X Premium+.
- **Verification steps**:
  1. Check your sign-in method inside grok.com settings (email, Google/Apple, or X).
  2. Confirm whether your plan is billed through xAI (grok.com) or X Premium+, as blue-check verification is reviewed separately by X.
  3. Sign out and log back in with the exact account that holds the active subscription.
- **References**: [X Help Center: X Premium and Grok access](https://help.x.com/en/using-x/x-premium) · [Full guide](https://www.gptgemini.com/en-US/blog/grok-x-account-binding) · [Online entry](https://www.gptgemini.com/en-US/errors#grok-x-not-syncing)

### `Account not eligible for code redemption` / `Code already redeemed or expired`

- **Typical prompt**: Redemption failed due to account state or code status
- **Root cause**: Own-account top-up codes typically require a personal Free account with no active subscription or Team workspace conflict.
- **Verification steps**:
  1. Open ChatGPT settings in the same browser and verify the email, personal account type, and Free status.
  2. Check your order and code status in Guest Order Lookup.
  3. If all SKU requirements are met and redemption still fails, contact support with your order number and screenshot.
- **References**: [OpenAI: Buying and redeeming gift cards](https://help.openai.com/en/articles/20001491-buying-and-redeeming-openai-gift-cards) · [Full guide](https://www.gptgemini.com/en-US/blog/chatgpt-top-up-card-activation-security) · [Online entry](https://www.gptgemini.com/en-US/errors#chatgpt-code-redemption-check)

---

Maintained by [gptgemini.com](https://www.gptgemini.com/en-US/about), an independent third-party AI subscription store with no affiliation with OpenAI, Anthropic, Google, or xAI. Check [Live Pricing & Plans](https://www.gptgemini.com/en-US/pricing/chatgpt) and order terms before paying.
