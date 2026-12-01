# Models and Reasoning

## Model routing, capabilities, and rates

### November Responses and Chat Completions models

Source batches: `changelog-2026-11`.

Use `gpt-6.2-astra` or `gpt-6.2-sol` on `/v1/responses` or `/v1/chat/completions`. Both models require Responses for tool calling.

### Rolling chat alias and production recommendations

Source batches: `2026-08-04-2026-08-13`, `changelog-2026-11`.

The August 6 snapshot update made `chat-latest` track the latest model available to Plus and Pro chat users, with regular updates to the backing snapshot; its production API recommendation was `gpt-5.6-sol`. The November 24 refresh also tracks the latest chat model available to Business and Enterprise subscribers, and recommends `gpt-6.2-astra` or `gpt-6.2-sol` for production API requests.

### October 26 Responses and Chat Completions model ID

Source batches: `changelog-2026-10`.

Set `model` to `"gpt-6.1-terra"` in either `/v1/responses` or `/v1/chat/completions`.

### September 29 text model and token rates

Source batches: `changelog-2026-09`.

Use `gpt-6.1-sol` in Responses or Chat Completions, with Responses required for tool calling and beta multi-agent delegation. For prompts of up to 272K input tokens, Standard rates per million tokens are $2 for input, $0.10 for cached input, $2.50 for cache writes, and $10 for output.

### September 22 text models and token rates

Source batches: `changelog-2026-09`.

Use `gpt-6-sol` or `gpt-6-luna` with text and image inputs and text output in Responses or Chat Completions. For prompts of up to 272K input tokens, Standard rates per million tokens are $2 input, $0.20 cached input, and $10 output for `gpt-6-sol`, and $0.10 input, $0.01 cached input, and $0.50 output for `gpt-6-luna`.

### Model routing and context limits

Source batches: `gpt-5.6`.

The `gpt-5.6` alias routes to `gpt-5.6-sol`, which shares an approximately 1.05M-token context limit with `gpt-5.6-terra`, while `gpt-5.6-luna` has a 400K-token context limit. All three cap output at 128K tokens, and requests to the first two tiers above 272K input tokens can change the pricing of the full request.

### Sol promotional token rates

Source batches: `changelog-2026-08`.

The August 21 price update set `gpt-5.6-sol` at $4 per million input tokens and $20 per million output tokens. The announced rates applied through at least November 21, 2026.

### Standard and Fast pricing for `gpt-6-astra`

Source batches: `gpt-6`.

Standard API pricing is $10 per million input tokens and $50 per million output tokens, with separate rates for cache reads and writes. Fast mode is available at twice the Standard price.

## Reasoning and parameter migration

### GPT-5.6 effort choices and Chat Completions function tools

Source batches: `gpt-5.6`.

The supported efforts are `none`, `low`, `medium`, `high`, `xhigh`, and `max`, with `medium` as the default. Chat Completions requires `reasoning_effort: "none"` for function tools, so use Responses with `reasoning.effort` when function tools need a higher effort.

```json
{"reasoning_effort": "none"}
```

### Legacy reasoning defaults

Source batches: `gpt-5.6-update-2`.

Generation 5.4 and mini or nano routes commonly defaulted to `none`. If a migrated request relied on that default, set its effort to `none` explicitly to preserve its behavior.

### Tool calls with reasoning disabled

Source batches: `responses-api`.

Use Responses for tool calls at reasoning effort `none` on models from the 5.4 generation onward.

### September 3 request restrictions

Source batches: `api-changelog`.

For the September 3 model release, use Responses for tool calls and select a reasoning effort above `none`. Omit custom `temperature` and `top_p` settings and requests for `logprobs`.

### Effort migration in the latest-model guidance

Source batches: `latest-model`.

If an existing request uses `none` or `minimal`, start with `{"reasoning":{"effort":"low"}}` in Responses or `{"reasoning_effort":"low"}` in Chat Completions.

### Log probability fields in the latest-model migration

Source batches: `latest-model`.

Remove `top_logprobs` from migrated requests and remove `message.output_text.logprobs` from the Responses `include` array.

### Current model migration: sampling and log probability fields

Source batches: `latest-model-current`.

For this release, omit `temperature` and `top_p` in both Responses and Chat Completions. In Chat Completions, also omit the `logprobs` request field.

### GPT-5.6 Pro mode in Responses

Source batches: `gpt-5.6`.

Enable Pro on the selected family model with `reasoning.mode: "pro"` and select effort independently from `medium`, `high`, `xhigh`, or `max`. The response reports aggregate usage for the work behind its single final answer, billed at the selected model's standard token rates.

```json
{"reasoning": {"mode": "pro", "effort": "medium"}}
```

### April 24 model migration

Source batches: `api-changelog`.

Use extended cache retention for the April 24 release and Responses for its Pro variant. The base variant defaults to `medium` reasoning and uses original image detail when it is set to `auto` or omitted.

## Specialized models and access requirements

### Provisioned security model access

Source batches: `2026-08-04-2026-08-13`.

These models require approval and provisioning for use with `/v1/responses`. Blue provides `daybreak-blue-latest` for general defensive security work, and Red requires separate approval for `daybreak-red-latest` and purpose-trained models such as `gpt-5.6-cyber`.

### Defensive security model setup

Source batches: `changelog-2026-11`.

Complete the Daybreak setup before using `gpt-6-cyber` to investigate vulnerabilities defensively and verify fixes.

### Cybersecurity safeguards at the `gpt-6-astra` launch

Source batches: `gpt-6`.

The launch configuration supports secure code review and patching and refuses requests to create proof-of-concept exploits. Safety checks can end an API task even during legitimate defensive work.

### Trusted access for life sciences research

Source batches: `changelog-2026-09`.

The generally available `gpt-rosalind-research` requires trusted-access approval for internal life sciences research. Billing begins October 5, 2026, at Standard rates of $5 input, $0.50 cached input, and $25 output per million tokens.

### October research model ID

Source batches: `changelog-2026-10`.

Organizations with trusted-access approval for Rosalind Research can use `gpt-6-rosalind` for internal research by authorized users.

### Healthcare configurations in Responses

Source batches: `changelog-2026-11`.

Set `model` to `gpt-6.2-astra-healthcare`, `gpt-6.2-sol-healthcare`, `gpt-6-astra-healthcare`, or `gpt-6.1-sol-healthcare` on `POST /v1/responses` to use a configuration tailored to clinical questions. When the model uses web search, it searches a dedicated index of medical sources.

## Zero Data Retention eligibility

### `gpt-6-astra` eligibility

Source batches: `gpt-6`.

Zero Data Retention is available for eligible API customers using this release.

### Current model migration eligibility

Source batches: `latest-model-current`.

Approved organizations can use Zero Data Retention with either model on eligible endpoints and features.
