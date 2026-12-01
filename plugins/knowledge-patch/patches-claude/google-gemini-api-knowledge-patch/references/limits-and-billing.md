# Limits and Billing

## Select tiers and manage shared billing

### Tier qualification, review, and upgrade timing

*Attribution: `billing` (2026-12-01); `rate-limits` (2026-12-01); `limits-and-billing` (2026-12-01).*

Tier 1 requires an active billing account linked to the project. The published Tier 2 and Tier 3 qualifications are $100 and $1,000 of payments respectively, with at least 3 and 30 days respectively since the first successful payment. [Tier qualifications](https://ai.google.dev/gemini-api/docs/billing#about-billing)

An upgrade can be denied on review even when the billing account meets the published requirements. Check the applied tier on the AI Studio **Projects** page before relying on higher limits. [Usage tiers](https://ai.google.dev/gemini-api/docs/rate-limits#usage-tiers) · [AI Studio Projects](https://aistudio.google.com/projects)

Cumulative spending across Cloud services on the linked billing account counts toward Tier 2 and Tier 3 qualification. Tier 1 usually takes effect immediately, while later upgrades typically take effect within 10 minutes of qualification.

### Billing inheritance across projects and keys

*Attribution: `billing` (2026-12-01).*

Projects inherit their billing account's tier and rate limits, and all keys in a project use its billing settings and count toward its spend. Moving a project to a different billing account changes the tier and limits it inherits, and disabling billing on the project returns it to the Free Tier. [Projects and API keys](https://ai.google.dev/gemini-api/docs/billing#projects-api-keys)

### AI Studio charges and paid data terms

*Attribution: `billing` (2026-12-01).*

Using a paid API key for paid features in AI Studio incurs charges on that key. The Paid Services data terms apply to AI Studio prompts once at least one API project has billing enabled. [Billing FAQ](https://ai.google.dev/gemini-api/docs/billing#faq) · [Paid Services terms](https://ai.google.dev/gemini-api/terms#paid-services)

### Free Tier availability in Europe

*Attribution: `limits-and-billing` (2026-12-01).*

The API offers both Free and Paid tiers in the EEA, the UK, and Switzerland.

### Usage tiers and billing account spend caps

*Attribution: `rolling-2026-03-16` (2026-03-16).*

The API revised its usage tiers and introduced spend caps that apply across the projects on a billing account. Check the account's tier and cap when budgeting API usage across those projects. [Usage tiers](https://ai.google.dev/gemini-api/docs/billing#about-billing) · [Billing account spend caps](https://ai.google.dev/gemini-api/docs/billing#tier-spend-caps)

### Monthly tier cap enforcement

*Attribution: `billing` (2026-12-01).*

The preset monthly caps are $250 for Tier 1, $2,000 for Tier 2, and $20,000 to $100,000 for Tier 3, with increases available by request. Reaching the cap pauses Gemini API service for every project on the billing account until the first of the next month, even with Prepay credit available. [Billing account tier spend caps](https://ai.google.dev/gemini-api/docs/billing#tier-spend-caps)

### Project-level spend caps

*Attribution: `rolling-2026-03-12` (2026-03-12).*

Use AI Studio billing to set a spend cap for an individual API project. [Project spend caps](https://ai.google.dev/gemini-api/docs/billing#project-spend-caps)

### Project cap portability and overages

*Attribution: `billing` (2026-12-01).*

Project editors, owners, and admins can edit **Monthly spend cap** on the AI Studio **Spend** page, and moving the project to another billing account carries over the cap and resets accrued spend to $0. Batch jobs, agent sessions, and billing data delays of up to about 10 minutes can push costs past the cap. [Project spend caps](https://ai.google.dev/gemini-api/docs/billing#project-spend-caps)

### Invoiced accounts

*Attribution: `billing` (2026-12-01).*

Invoiced (offline) accounts are ineligible for Prepay and exempt from Gemini API spend caps. [Prepay eligibility](https://ai.google.dev/gemini-api/docs/billing#prepay) · [Spend caps](https://ai.google.dev/gemini-api/docs/billing#spend-caps)

## Fund Prepay and manage Postpay

### Prepay and Postpay billing plans

*Attribution: `rolling-2026-03-23` (2026-03-23).*

AI Studio rolled out Prepay and Postpay plans for API billing. The rollout may affect existing billing accounts. [Billing documentation](https://ai.google.dev/gemini-api/docs/billing)

### Prepay activation, purchases, and expiry

*Attribution: `billing` (2026-12-01); `limits-and-billing` (2026-12-01).*

New users default to Prepay, with an initial purchase of at least $5 or the local equivalent, and eligible accounts may be offered Postpay during setup. If your Postpay account receives a cutover notice, use **Switch to Prepay** on the AI Studio **Billing** page and fund it before the date in the notice. [Billing setup](https://ai.google.dev/gemini-api/docs/billing#setup-billing) · [Prepay migration](https://ai.google.dev/gemini-api/docs/billing#migrate-to-prepay)

In AI Studio **Billing**, select **Buy credits** to load Gemini API credit, with a published $5 minimum purchase and a $5,000 maximum balance. Credits expire 12 months after purchase, and closing the Cloud Billing account forfeits the balance. [Credit purchases](https://ai.google.dev/gemini-api/docs/billing#buy-credits) · [Refund policy](https://ai.google.dev/gemini-api/docs/billing#refunds)

The purchase screen shows the minimum for your region and tier.

### Recovering from a canceled Prepay setup

*Attribution: `billing` (2026-12-01).*

Confirming the addition of Prepay to an existing account changes the account before payment, so abandoning setup after confirmation can disrupt existing linked projects. To restore access, complete the Prepay setup and wait for payment to clear, or have Cloud Billing Support manually reset the account to Postpay. [Canceled Prepay setup](https://docs.cloud.google.com/billing/docs/in-product-billing-setup#prepay-issue)

### Auto-reload and its monthly limit

*Attribution: `billing` (2026-12-01).*

In **Manage auto-reload**, set the balance that triggers a reload, the reload amount, and the monthly limit for automatic purchases. Hitting this limit pauses auto-reload until the next month, and manual purchases leave the auto-reload allowance intact. [Auto-reload](https://ai.google.dev/gemini-api/docs/billing#auto-reload) · [Monthly auto-charge limit](https://ai.google.dev/gemini-api/docs/billing#monthly-auto-charge-limit)

### Depleted Prepay balance

*Attribution: `billing` (2026-12-01).*

At $0, Gemini API access pauses for all projects on the account until a confirmed credit purchase restores a positive balance. Delayed metering can take the balance below $0, in which case the next purchase first covers the shortfall. [Prepay balance and processing](https://ai.google.dev/gemini-api/docs/billing#faq) · [Payment confirmation](https://ai.google.dev/gemini-api/docs/billing#processing-times)

### Cloud credits for API usage

*Attribution: `api-changelog` (2026-12-01).*

Google Cloud credits can be used toward Gemini API usage. [API changelog](https://ai.google.dev/gemini-api/docs/changelog#09-19-24)

### Cloud credits with Prepay

*Attribution: `billing` (2026-12-01).*

Fund Prepay before using eligible Cloud credits, which are consumed first while the Prepay balance stays positive. The $300 Cloud Free Trial Welcome credit became ineligible for Gemini API usage in March 2026, with earlier grants usable only through their original 90-day expiry. [Cloud credits](https://ai.google.dev/gemini-api/docs/billing#cloud-credits) · [Billing FAQ](https://ai.google.dev/gemini-api/docs/billing#faq)

### Postpay charges

*Attribution: `billing` (2026-12-01).*

Postpay automatically charges the payment method at month-end or when costs reach the assigned tier threshold. [Postpay](https://ai.google.dev/gemini-api/docs/billing#postpay)

### Switching from Prepay to Postpay

*Attribution: `limits-and-billing` (2026-12-01).*

The manual switch for eligible Tier 3 accounts is temporarily disabled. When available, the switch permanently moves the billing account and all linked projects to Postpay, disables auto-reload, and refunds unused Prepay credit to the payment method on file.

### Missed payments on shared billing accounts

*Attribution: `billing` (2026-12-01).*

An overdue balance, declined payment, or invalid payment method for Postpay Cloud services can suspend Gemini API access even with a positive Prepay balance. Resolve the Postpay issue in Cloud Billing to restore access. [Missed payments](https://ai.google.dev/gemini-api/docs/billing#missed-payment)

### Usage reporting and Prepay transactions

*Attribution: `billing` (2026-12-01).*

Manage the Prepay balance and transaction history in AI Studio **Billing**. For Gemini API costs by SKU, open Cloud Billing **Reports**, filter **Services** to **Gemini API**, and group by **SKU**. Cost details typically arrive within a day and can take longer. [Billing reports](https://ai.google.dev/gemini-api/docs/billing#tier-spend-caps) · [Billing FAQ](https://ai.google.dev/gemini-api/docs/billing#faq)

## Handle rate limits and inference quota

### Rolling spend-based rate limits

*Attribution: `limits-and-billing` (2026-12-01); `rate-limits` (2026-12-01).*

Depending on billing history and account standing, paid usage can hit a spend throttle over a rolling 10-minute window. The threshold is $10 on Tier 1, $50 on Tier 2, and $200 on Tier 3. A breach returns `429 RESOURCE_EXHAUSTED` even with request and token quota available, so delay retries or reduce the rate of expensive calls.

[Spend-based rate limits](https://ai.google.dev/gemini-api/docs/rate-limits#spend-rate-limits)

### Model-specific quota dimensions

*Attribution: `limits-and-billing` (2026-12-01).*

Rate limiting evaluates each applicable quota independently. Image generation can have an images-per-minute limit, and some models also have a tokens-per-day limit.

### Active quotas and increases

*Attribution: `limits-and-billing` (2026-12-01).*

Use the AI Studio **Rate Limit** page to check active limits, which can change with account standing and usage tier. Use **Request paid tier rate limit increase** to ask for a higher limit for a paid model.

### Flex and Priority inference tiers

*Attribution: `rolling-2026-04-01` (2026-04-01).*

Use Flex for cost-sensitive inference and Priority for latency-sensitive inference. [Flex documentation](https://ai.google.dev/gemini-api/docs/flex-inference) [Priority documentation](https://ai.google.dev/gemini-api/docs/priority-inference)

### Priority inference quota

*Attribution: `limits-and-billing` (2026-12-01).*

Priority requests consume both the overall interactive quota and a separate Priority quota. The default Priority limit is 30% of the standard interactive limit for the same model and usage tier.

### Failed requests and token-counting quota

*Attribution: `billing` (2026-12-01).*

HTTP 400 and 500 responses still count against request quota and incur zero token charges. `GetTokens` calls are free and consume zero inference quota. [Billing FAQ](https://ai.google.dev/gemini-api/docs/billing#faq)

## Submit batch jobs and budget enqueued tokens

### Batch embeddings

*Attribution: `rolling-2025-09-10` (2025-09-10).*

Use the Batch API to generate embeddings for multiple inputs in one job. [Batch embeddings documentation](https://ai.google.dev/gemini-api/docs/batch-api#batch-embedding)

### Batch jobs through the compatibility API

*Attribution: `rolling-2025-09-10` (2025-09-10).*

Clients using the compatibility API can submit batch jobs through the same interface. [Compatibility API batch documentation](https://ai.google.dev/gemini-api/docs/openai#batch)

### Batch API quotas

*Attribution: `limits-and-billing` (2026-12-01).*

Batch jobs draw from separate quota. The limits are 100 concurrent batch requests, 2 GB per input file, and 20 GB of file storage. The enqueued-token ceiling depends on the model and usage tier and applies across all active jobs for that model.

### Batch token ceilings for text generation

*Attribution: `rate-limits` (2026-12-01).*

For Tiers 1, 2, and 3 respectively, the enqueued-token ceilings are 3 million, 400 million, and 1 billion for 3.8, 3.7, 3.6, 3.5, and 2.5 Flash. The corresponding ceilings are 10 million, 500 million, and 1 billion for 3.5, 3.1, and 2.5 Flash-Lite, and 5 million, 500 million, and 1 billion for 3.1 Pro Preview and 2.5 Pro. [Batch quota tables](https://ai.google.dev/gemini-api/docs/rate-limits#batch-api)

### Batch token ceilings for image generation

*Attribution: `rate-limits` (2026-12-01).*

In Tier 1, 2, and 3 order, 3.1 Flash Image Preview allows 1 million, 250 million, and 750 million enqueued tokens. Both 3.1 Flash-Lite Image and 3 Pro Image Preview allow 2 million, 270 million, and 1 billion enqueued tokens in that order. [Batch quota tables](https://ai.google.dev/gemini-api/docs/rate-limits#batch-api)

### Batch token ceilings for speech and embeddings

*Attribution: `rate-limits` (2026-12-01).*

In Tier 1, 2, and 3 order, 2.5 Pro TTS allows 25,000, 100,000, and 1 million enqueued tokens, and 2.5 Flash TTS allows 100,000, 100,000, and 4 million. The published embedding row lists 500,000, 5 million, and 10 million enqueued tokens in that order. [Batch quota tables](https://ai.google.dev/gemini-api/docs/rate-limits#batch-api)

## Token pricing and grounding charges

### Search grounding billing start date

*Attribution: `rolling-2025-12-05` (2025-12-05).*

The API scheduled billing for Search grounding on 3-series requests to begin on January 5, 2026. [Search grounding documentation](https://ai.google.dev/gemini-api/docs/google-search)

### Introductory token rates

*Attribution: `gemini-3.7` (2026-12-01).*

`gemini-3.7-flash` introductory rates are $0.75 per million input tokens and $3.75 per million output tokens. `gemini-3.6-flash` also switches to standard pricing on January 1, 2027. [Pricing schedule](https://ai.google.dev/gemini-api/docs/latest-model#pricing)

### 3.8 Flash pricing

*Attribution: `latest-model` (2026-12-01).*

Through December 31, 2026, `gemini-3.8-flash` costs $0.75 per million input tokens and $3.75 per million output tokens. Starting January 1, 2027, the rates are $1.50 and $7.50 per million input and output tokens, respectively. [Pricing schedule](https://ai.google.dev/gemini-api/docs/latest-model#pricing)
