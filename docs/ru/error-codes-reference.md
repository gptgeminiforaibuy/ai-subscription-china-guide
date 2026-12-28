# Справочник точных ошибок оплаты и лимитов ChatGPT, Claude, Gemini и Grok

> Обновлено: 2026-12-27 · 20 точных текстов ошибок (Card Declined, 3D Secure, HTTP 429 RESOURCE_EXHAUSTED, 5-hour limit, семейная группа Google).
>
> Интерактивный поиск: [Справочник ошибок gptgemini.com](https://www.gptgemini.com/ru-RU/errors) · Чистый Markdown: [https://www.gptgemini.com/ru-RU/errors.md](https://www.gptgemini.com/ru-RU/errors.md)

[English Reference](../en/error-codes-reference.md) · [中文版](../error-codes-reference.md)

## Быстрый список ошибок

| Сервис | Точный текст ошибки | Подробный разбор |
| --- | --- | --- |
| CHATGPT | `Your card has been declined` / `Your card does not support this type of purchase` | [Разбор](https://www.gptgemini.com/ru-RU/blog/chatgpt-card-declined-fix) · [Якорь](https://www.gptgemini.com/ru-RU/errors#chatgpt-card-declined) |
| CHATGPT | `We are unable to authenticate your payment method` / `Your payment was declined` | [Разбор](https://www.gptgemini.com/ru-RU/blog/chatgpt-no-overseas-card-payment-options) · [Якорь](https://www.gptgemini.com/ru-RU/errors#chatgpt-unable-to-authenticate) |
| CHATGPT | `Pending authorization` / `Paid but account still shows Free` | [Разбор](https://www.gptgemini.com/ru-RU/blog/chatgpt-paid-still-free) · [Якорь](https://www.gptgemini.com/ru-RU/errors#chatgpt-paid-still-free) |
| CHATGPT | `You already have an active subscription` / `Manage your subscription on the platform where you subscribed` | [Разбор](https://www.gptgemini.com/ru-RU/blog/chatgpt-plus-renewal-guide) · [Якорь](https://www.gptgemini.com/ru-RU/errors#chatgpt-active-subscription-conflict) |
| GROK | `3D Secure authentication failed` / `Payment failed` | [Разбор](https://www.gptgemini.com/ru-RU/blog/grok-payment-and-access-issues) · [Якорь](https://www.gptgemini.com/ru-RU/errors#grok-3ds-payment-failed) |
| CLAUDE | `5-hour limit reached` / `You've reached your usage limit` | [Разбор](https://www.gptgemini.com/ru-RU/blog/claude-code-usage-limits) · [Якорь](https://www.gptgemini.com/ru-RU/errors#claude-5hour-limit) |
| CLAUDE | `You've reached your weekly usage limit` / `Weekly limit reached` | [Разбор](https://www.gptgemini.com/ru-RU/blog/claude-pro-max-ultra-coding-guide) · [Якорь](https://www.gptgemini.com/ru-RU/errors#claude-weekly-cap) |
| CLAUDE | `Credit balance is too low` / `rate_limit_error` | [Разбор](https://www.gptgemini.com/ru-RU/blog/how-to-buy-claude-pro) · [Якорь](https://www.gptgemini.com/ru-RU/errors#claude-code-credit-low) |
| GEMINI | `HTTP 429` / `RESOURCE_EXHAUSTED` | [Разбор](https://www.gptgemini.com/ru-RU/blog/antigravity-quota-limit-guide) · [Якорь](https://www.gptgemini.com/ru-RU/errors#antigravity-429-exhausted) |
| GEMINI | `Model quota exhausted` / `Quota exceeded` | [Разбор](https://www.gptgemini.com/ru-RU/blog/gemini-pro-vs-ultra-guide) · [Якорь](https://www.gptgemini.com/ru-RU/errors#antigravity-model-quota) |
| CHATGPT | `You've reached our limit of messages` / `You've hit the Free plan limit` | [Разбор](https://www.gptgemini.com/ru-RU/blog/chatgpt-plans-compared) · [Якорь](https://www.gptgemini.com/ru-RU/errors#chatgpt-usage-limit) |
| GEMINI | `Gemini isn't currently supported in your country` / `Not available in your region` | [Разбор](https://www.gptgemini.com/ru-RU/blog/gemini-region-unavailable-fix) · [Якорь](https://www.gptgemini.com/ru-RU/errors#gemini-country-unsupported) |
| GEMINI | `This account isn't eligible for Google AI Pro` / `Offer not available for this account` | [Разбор](https://www.gptgemini.com/ru-RU/blog/how-to-buy-gemini-pro) · [Якорь](https://www.gptgemini.com/ru-RU/errors#gemini-not-eligible-pro) |
| GEMINI | `Can't join family group` / `It looks like you're not in the same country as the person who invited you` | [Разбор](https://www.gptgemini.com/ru-RU/blog/gemini-family-group-issues) · [Якорь](https://www.gptgemini.com/ru-RU/errors#gemini-family-country-mismatch) |
| GEMINI | `You can only switch family groups once in a 12-month period` / `You can only switch family groups once every 12 months` | [Разбор](https://www.gptgemini.com/ru-RU/blog/gemini-family-group-issues) · [Якорь](https://www.gptgemini.com/ru-RU/errors#gemini-family-12month-lock) |
| GEMINI | `Your student discount has ended` / `Student verification expired` | [Разбор](https://www.gptgemini.com/ru-RU/blog/gemini-student-discount-expired) · [Якорь](https://www.gptgemini.com/ru-RU/errors#gemini-student-expired) |
| CLAUDE | `Your account has been disabled` / `Account suspended` | [Разбор](https://www.gptgemini.com/ru-RU/blog/claude-account-suspended-refund) · [Якорь](https://www.gptgemini.com/ru-RU/errors#claude-account-disabled) |
| CLAUDE | `Unable to verify phone number` / `Phone number already in use` | [Разбор](https://www.gptgemini.com/ru-RU/blog/claude-phone-kyc-verification) · [Якорь](https://www.gptgemini.com/ru-RU/errors#claude-phone-kyc-failed) |
| GROK | `SuperGrok not active` / `Subscription not linked to X account` | [Разбор](https://www.gptgemini.com/ru-RU/blog/grok-x-account-binding) · [Якорь](https://www.gptgemini.com/ru-RU/errors#grok-x-not-syncing) |
| CHATGPT | `Account not eligible for code redemption` / `Code already redeemed or expired` | [Разбор](https://www.gptgemini.com/ru-RU/blog/chatgpt-top-up-card-activation-security) · [Якорь](https://www.gptgemini.com/ru-RU/errors#chatgpt-code-redemption-check) |

## Отклонение карты и 3D Secure

### `Your card has been declined` / `Your card does not support this type of purchase`

- **Как выглядит на экране**: Карта отклонена или не поддерживает регулярные списания
- **Причина**: Банк-эмитент блокирует зарубежные регулярные платежи, Stripe отклоняет BIN виртуальной карты или регион биллинга не совпадает с картой.
- **Шаги проверки**:
  1. Проверьте в приложении банка, зависла ли сумма в холде (pending) или списалась окончательно, прежде чем повторять попытку.
  2. Убедитесь, что карта поддерживает международные рекуррентные платежи онлайн.
  3. Если карта без зарубежного биллинга не проходит, сравните оплату через мобильный магазин или пополнение своего аккаунта через USDT.
- **Ссылки**: [OpenAI: почему карта была отклонена](https://help.openai.com/en/articles/7232916-why-was-my-credit-card-declined) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/chatgpt-card-declined-fix) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#chatgpt-card-declined)

### `We are unable to authenticate your payment method` / `Your payment was declined`

- **Как выглядит на экране**: Не удалось подтвердить способ оплаты / сбой 3DS
- **Причина**: Не прошла проверка 3D Secure, браузер заблокировал окно банка или антифрод Stripe отклонил связку карты и IP.
- **Шаги проверки**:
  1. Отключите блокировщики всплывающих окон, чтобы открылось окно 3DS, и проверьте получение SMS-кода.
  2. После нескольких неудачных попыток подряд сделайте паузу на 24 часа.
  3. Если нет подходящей иностранной карты, сравните оплату в приложении или пополнение аккаунта через USDT.
- **Ссылки**: [OpenAI: мультивалютная оплата](https://help.openai.com/en/articles/10421635-multicurrency-billing) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/chatgpt-no-overseas-card-payment-options) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#chatgpt-unable-to-authenticate)

### `Pending authorization` / `Paid but account still shows Free`

- **Как выглядит на экране**: Деньги списались, но в ChatGPT по-прежнему тариф Free
- **Причина**: Чаще всего это временный холд банка (pending), вход под другим email (например, Apple Hide My Email) или несинхронизированная покупка в приложении.
- **Шаги проверки**:
  1. Проверьте статус операции в банке и определите получателя платежа (OpenAI, Apple или Google).
  2. Сверьте email в настройках ChatGPT с адресом в квитанции или активированным аккаунтом.
  3. Нажмите Restore Purchases в приложении либо проверьте статус заказа в гостевом поиске.
- **Ссылки**: [OpenAI: подписка на iOS и восстановление покупки](https://help.openai.com/en/articles/7905739-chatgpt-ios-app-upgrading-to-a-paid-subscription) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/chatgpt-paid-still-free) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#chatgpt-paid-still-free)

### `You already have an active subscription` / `Manage your subscription on the platform where you subscribed`

- **Как выглядит на экране**: У вас уже есть активная подписка на другой платформе
- **Причина**: Подписка ещё активна или оформлена через Apple / Google Play, поэтому веб-продление и коды активации не суммируются.
- **Шаги проверки**:
  1. Проверьте дату окончания и исходный канал оплаты (веб, Apple или Google Play) в настройках ChatGPT.
  2. Отмените автопродление в прежнем магазине и дождитесь перехода аккаунта в статус Free.
  3. Коды пополнения требуют статус Free, а продление через iOS начинается со дня активации — сверьте условия варианта перед оплатой.
- **Ссылки**: [OpenAI: как избежать двойного списания](https://help.openai.com/en/articles/20001043-how-do-i-avoid-being-charged-twice-if-i-subscribe-to-chatgpt-on-ios-android-and-the-web) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/chatgpt-plus-renewal-guide) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#chatgpt-active-subscription-conflict)

### `3D Secure authentication failed` / `Payment failed`

- **Как выглядит на экране**: Ошибка 3D Secure / платёж Grok или X не прошёл
- **Причина**: xAI и X требуют обязательную проверку 3DS; виртуальные карты и карты с несовпадающим регионом часто отклоняются.
- **Шаги проверки**:
  1. Уточните, где идёт оплата: на grok.com (xAI) или x.com (X Premium+) — это разные биллинги.
  2. Проверьте в банке, нет ли временного холда, и включён ли 3DS.
  3. Если нет подходящей зарубежной карты, сравните тарифы Grok и пополнение через USDT.
- **Ссылки**: [Справка X: оплата и условия X Premium](https://help.x.com/en/using-x/x-premium) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/grok-payment-and-access-issues) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#grok-3ds-payment-failed)

## Лимиты запросов и ошибка HTTP 429

### `5-hour limit reached` / `You've reached your usage limit`

- **Как выглядит на экране**: Достигнут лимит 5-часового окна Claude / Claude Code
- **Причина**: Веб-версия Claude и Claude Code делят общее 5-часовое окно лимитов; большие репозитории и длинные чаты быстро его исчерпывают.
- **Шаги проверки**:
  1. Посмотрите время сброса в уведомлении — это временный лимит, а не блокировка аккаунта.
  2. Используйте /compact и открывайте новые сессии для снижения расхода контекста.
  3. Если лимит регулярно мешает разработке, сравните тарифы Claude Max 5x и Ultra.
- **Ссылки**: [Anthropic: лимиты Claude Code в Pro, Max и Ultra](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/claude-code-usage-limits) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#claude-5hour-limit)

### `You've reached your weekly usage limit` / `Weekly limit reached`

- **Как выглядит на экране**: Исчерпан недельный лимит использования Claude
- **Причина**: Помимо 5-часового окна, действует 7-дневный лимит, который быстро достигается при ежедневной работе в Claude Code.
- **Шаги проверки**:
  1. Проверьте дату сброса в разделе Usage — это ограничение объёма, а не бан аккаунта.
  2. Для простых задач временно используйте более лёгкие модели.
  3. При регулярной нагрузке рассмотрите переход на Claude Max 5x или Ultra.
- **Ссылки**: [Anthropic: недельные лимиты подписки Claude](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/claude-pro-max-ultra-coding-guide) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#claude-weekly-cap)

### `Credit balance is too low` / `rate_limit_error`

- **Как выглядит на экране**: Claude Code просит пополнить баланс API при активной подписке
- **Причина**: В терминале задана переменная ANTHROPIC_API_KEY или выполнен вход через Console API вместо личной подписки Pro/Max.
- **Шаги проверки**:
  1. Проверьте переменные окружения (ANTHROPIC_API_KEY) в оболочке и локальном .env.
  2. Удалите переменную API-ключа и заново авторизуйтесь под личной подпиской Claude.
  3. Если проект рабочий, уточните политику биллинга у администратора.
- **Ссылки**: [Anthropic: подписка или API-биллинг в Claude Code](https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/how-to-buy-claude-pro) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#claude-code-credit-low)

### `HTTP 429` / `RESOURCE_EXHAUSTED`

- **Как выглядит на экране**: Ошибка 429 / исчерпан ресурс в Google Antigravity
- **Причина**: Превышена частота запросов либо исчерпан пул квот бесплатного тарифа или Google AI Pro.
- **Шаги проверки**:
  1. Подождите несколько минут и уменьшите число параллельных запросов, чтобы отличить троттлинг от исчерпания квоты.
  2. Проверьте, что в Antigravity выполнен вход под тем же Gmail, где активна подписка Google AI Pro или Ultra.
  3. При регулярной нехватке лимитов сравните тарифы Google AI Pro и Ultra.
- **Ссылки**: [Официальные тарифы и лимиты Google Antigravity](https://antigravity.google/pricing/) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/antigravity-quota-limit-guide) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#antigravity-429-exhausted)

### `Model quota exhausted` / `Quota exceeded`

- **Как выглядит на экране**: Квота выбранной старшей модели исчерпана
- **Причина**: У старших моделей отдельные окна обновления и недельные лимиты; при исчерпании одного пула нужно дождаться сброса или переключить модель.
- **Шаги проверки**:
  1. Проверьте таймер обновления квоты в клиенте.
  2. Переведите рутинные запросы на более лёгкую модель.
  3. Если лимитов Pro не хватает регулярно, сравните тарифы Gemini Pro и Ultra.
- **Ссылки**: [Google: изменения тарифов и квот Antigravity](https://antigravity.google/blog/changes-to-antigravity-plans/) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/gemini-pro-vs-ultra-guide) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#antigravity-model-quota)

### `You've reached our limit of messages` / `You've hit the Free plan limit`

- **Как выглядит на экране**: Достигнут лимит сообщений для текущего окна
- **Причина**: Исчерпан лимит запросов к старшим моделям, генерации изображений или исследованию для тарифа Free или Plus.
- **Шаги проверки**:
  1. Убедитесь в настройках, что вы вошли в оплаченный аккаунт, а не в запасной Free.
  2. Посмотрите время сброса в сообщении и временно переключитесь на более лёгкую модель.
  3. При регулярной нехватке лимитов сравните тарифы ChatGPT Plus и Pro.
- **Ссылки**: [OpenAI: условия подписки ChatGPT Plus](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/chatgpt-plans-compared) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#chatgpt-usage-limit)

## Региональные ограничения и семейная группа Google

### `Gemini isn't currently supported in your country` / `Not available in your region`

- **Как выглядит на экране**: Gemini сейчас недоступен в вашей стране или регионе
- **Причина**: Текущий IP-адрес, привязанная страна аккаунта Google или кэш браузера определяются как неподдерживаемый регион.
- **Шаги проверки**:
  1. Подключитесь через поддерживаемую страну (например, США или ЕС) и проверьте в режиме инкогнито.
  2. Проверьте страну аккаунта Google и платёжного профиля.
  3. Подписка Google AI Pro сама по себе не снимает региональные ограничения — сначала убедитесь, что открывается бесплатный Gemini.
- **Ссылки**: [Справка Google: доступность Gemini по странам](https://support.google.com/gemini/answer/13575153) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/gemini-region-unavailable-fix) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#gemini-country-unsupported)

### `This account isn't eligible for Google AI Pro` / `Offer not available for this account`

- **Как выглядит на экране**: Аккаунт не подходит для Google AI Pro или промо-тарифа
- **Причина**: Часто возникает на корпоративных/учебных аккаунтах Workspace, при возрастных ограничениях или если на Gmail уже была подписка Google One.
- **Шаги проверки**:
  1. Убедитесь, что используется личный @gmail.com, а не Google Workspace.
  2. Проверьте историю подписок Google One на наличие прошлых пробных периодов или студенческих скидок.
  3. Для аккаунтов с прошлой историей выбирайте обычный месячный тариф, а не тариф для нового аккаунта.
- **Ссылки**: [Google One: требования к аккаунту для Google AI](https://support.google.com/googleone/answer/14534406) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/how-to-buy-gemini-pro) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#gemini-not-eligible-pro)

### `Can't join family group` / `It looks like you're not in the same country as the person who invited you`

- **Как выглядит на экране**: Не удаётся присоединиться к семейной группе: разные страны
- **Причина**: Google требует полного совпадения страны Google Play и платёжного профиля у всех участников семейной группы.
- **Шаги проверки**:
  1. Проверьте в pay.google.com наличие старых платёжных профилей других стран.
  2. Учтите, что сменить страну Google Play обычно можно лишь раз в 12 месяцев.
  3. Чтобы не зависеть от семейной группы, рассмотрите индивидуальное пополнение на свой Gmail.
- **Ссылки**: [Google One: требования к семейной группе](https://support.google.com/googleone/answer/9004015) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/gemini-family-group-issues) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#gemini-family-country-mismatch)

### `You can only switch family groups once in a 12-month period` / `You can only switch family groups once every 12 months`

- **Как выглядит на экране**: Блокировка смены семейной группы Google на 12 месяцев
- **Причина**: Google разрешает менять семейную группу не чаще одного раза в 12 месяцев.
- **Шаги проверки**:
  1. Проверьте объём Google Диска и Gmail, чтобы не превысить бесплатные 15 ГБ.
  2. Не покупайте повторные приглашения в чужие семейные группы — ограничение на 12 месяцев не обходится.
  3. При этом вы по-прежнему можете оформить индивидуальную подписку Google AI Pro на свой личный Gmail.
- **Ссылки**: [Справка Google: смена семейной группы](https://support.google.com/families/answer/6317858) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/gemini-family-group-issues) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#gemini-family-12month-lock)

### `Your student discount has ended` / `Student verification expired`

- **Как выглядит на экране**: Студенческая скидка Gemini закончилась
- **Причина**: Завершился льготный период или не прошла повторная верификация; без отмены подписка обычно продлевается по полной цене.
- **Шаги проверки**:
  1. Проверьте дату следующего списания и сумму в Google One под тем же Gmail.
  2. При необходимости отмените автопродление и проверьте занятое место на Диске.
  3. После студенческого тарифа аккаунт считается с историей подписок — выбирайте стандартное продление.
- **Ссылки**: [Google One: тарифы и продление Google AI](https://one.google.com/about/google-ai-plans/) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/gemini-student-discount-expired) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#gemini-student-expired)

## Статус аккаунта, проверка номера и активация кода

### `Your account has been disabled` / `Account suspended`

- **Как выглядит на экране**: Аккаунт Claude отключён или заблокирован
- **Причина**: Обычно вызвано подозрительным IP, платёжным спором или проверкой безопасности Anthropic (это не лимит сообщений).
- **Шаги проверки**:
  1. Проверьте почту на наличие официального письма от Anthropic.
  2. Подайте апелляцию через форму поддержки Anthropic и проверьте возврат по исходному каналу оплаты.
  3. Если заказ оформлялся в gptgemini.com, сохраните номер заказа и скриншот и сверьте условия политики возврата.
- **Ссылки**: [Anthropic: вопросы по оплате и статусу аккаунта](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/claude-account-suspended-refund) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#claude-account-disabled)

### `Unable to verify phone number` / `Phone number already in use`

- **Как выглядит на экране**: Не удаётся подтвердить номер телефона в Claude
- **Причина**: Anthropic блокирует большинство VoIP и публичных сервисов приёма SMS либо номер уже использовался слишком часто.
- **Шаги проверки**:
  1. Не запрашивайте коды повторно без паузы и используйте обычную SIM-карту поддерживаемой страны.
  2. Не передавайте одноразовые SMS-коды третьим лицам.
  3. Если не удаётся зарегистрировать новый аккаунт самостоятельно, изучите условия готовых аккаунтов перед заказом.
- **Ссылки**: [Anthropic: проверка аккаунта и оплата](https://support.claude.com/en/articles/8325618-paid-plan-billing-faqs) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/claude-phone-kyc-verification) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#claude-phone-kyc-failed)

### `SuperGrok not active` / `Subscription not linked to X account`

- **Как выглядит на экране**: Подписка SuperGrok не отображается в X или наоборот
- **Причина**: Вход на grok.com выполнен через отдельный email (или Google/Apple), не привязанный к аккаунту X, либо перепутаны SuperGrok и X Premium+.
- **Шаги проверки**:
  1. Проверьте способ входа в настройках grok.com (почта, Google/Apple или X).
  2. Уточните, оформлена ли подписка на grok.com или через X Premium+ (синяя галочка проверяется X отдельно).
  3. Выйдите и войдите заново под тем аккаунтом, на котором активирована подписка.
- **Ссылки**: [Справка X: доступ к Grok через X Premium](https://help.x.com/en/using-x/x-premium) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/grok-x-account-binding) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#grok-x-not-syncing)

### `Account not eligible for code redemption` / `Code already redeemed or expired`

- **Как выглядит на экране**: Ошибка активации кода: неподходящий статус аккаунта
- **Причина**: Коды пополнения на свой аккаунт обычно требуют личный аккаунт в статусе Free без активной подписки или Team.
- **Шаги проверки**:
  1. Откройте настройки ChatGPT в том же браузере и сверьте email, тип аккаунта и статус Free.
  2. Проверьте статус кода и инструкцию в гостевом поиске заказа.
  3. Если все условия соблюдены, обратитесь в поддержку с номером заказа и скриншотом ошибки.
- **Ссылки**: [OpenAI: правила активации подарочных карт](https://help.openai.com/en/articles/20001491-buying-and-redeeming-openai-gift-cards) · [Подробное руководство](https://www.gptgemini.com/ru-RU/blog/chatgpt-top-up-card-activation-security) · [Карточка на сайте](https://www.gptgemini.com/ru-RU/errors#chatgpt-code-redemption-check)

---

Справочник поддерживается независимым магазином [gptgemini.com](https://www.gptgemini.com/ru-RU/about) (без аффилиации с OpenAI, Anthropic, Google и xAI). Актуальные тарифы в юанях (доступна оплата USDT / Alipay) — на [странице тарифов](https://www.gptgemini.com/ru-RU/pricing/chatgpt).
