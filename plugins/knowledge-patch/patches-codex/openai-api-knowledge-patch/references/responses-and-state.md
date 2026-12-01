# Responses, State, and Safety

## Conversation state and storage

### Chat Completions storage default (responses-api)

Chat Completions stores responses by default for new accounts. Set `store: false` to disable storage.

### Stateless reasoning replay (responses-api)

Set `store: false` and replay every returned reasoning item in the next request's `input` to carry reasoning context between turns. Each item includes `encrypted_content` by default, and Zero Data Retention organizations have `store: false` enforced automatically.

### Persisted reasoning across turns (gpt-5.6)

Set `reasoning.context` to `all_turns` to reuse earlier reasoning, `current_turn` to limit it to the current turn, or `auto` (also the omitted behavior) to use the model default reported in the response's `reasoning.context`. With `all_turns`, continue with `previous_response_id` or replay all prior user inputs and response output items, preserving item types, IDs, `call_id`, `caller`, and assistant `phase` values.

```json
{"reasoning": {"context": "all_turns"}}
```

### Assistant message phases (api-changelog)

Use the Responses assistant message's `phase` field to distinguish intermediate `commentary` from the `final_answer`.

### Forking a response chain (responses-migration)

Reuse the same stored response ID as `previous_response_id` in multiple requests to fork from that turn. Resend top-level `instructions` on each continuation because the parent response's instructions are request-scoped.

### Replaying output items in Go and Java (responses-migration)

When building request history manually, convert each output item to the input union before appending it to the history. In Go SDK v3, decode the item's raw JSON into `ResponseInputItemUnion` and call `ToParam()`. In Java, convert the item to `ResponseInputItem` through `JsonValue`.

```go
// history already contains the input to first.
for _, item := range first.Output {
    var inputItem responses.ResponseInputItemUnion
    if err := json.Unmarshal([]byte(item.RawJSON()), &inputItem); err != nil {
        panic(err)
    }
    history = append(history, inputItem.ToParam())
}
```

```java
first.output().stream()
    .map(item -> JsonValue.from(item).convert(ResponseInputItem.class))
    .forEach(history::add);
```

### Responses migration for edited prefixes and instructions (changelog-2026-11)

The November text models change how Responses preserves reasoning when a conversation prefix is edited and how it handles top-level `instructions`. Check the migration guide linked in the November 17 entry before reusing continuation logic.

### Reasoning reuse after history changes (latest-model-current)

Starting with this release, Responses drops earlier reasoning items after edits to conversation history, certain model changes including downgrades, or changes to the end user or organization. Keep earlier input unchanged when updating settings between responses to preserve reasoning and keep that input eligible for prompt caching.

### Placement of Responses instructions (latest-model-current)

Responses appends top-level `instructions` after `input`. Put stable guidance in a `developer` message as the first `input` item so it can be cached, and use top-level `instructions` for guidance specific to the current request.

```json
{
  "input": [
    {"role": "developer", "content": "Use the support team’s house style."},
    {"role": "user", "content": "Explain how to reset a password."}
  ],
  "instructions": "Answer in Spanish for this request."
}
```

## Connections, steering, and streaming

### Incremental input over WebSockets (responses-api)

Responses supports persistent WebSocket connections that accept incremental inputs using `previous_response_id`.

### Mid-turn steering (api-changelog; latest-model)

Send additional instructions over a Responses WebSocket while a response is in progress to steer that same turn.

A steering continuation preserves work the response completed before the update.

### IPv6 API connections (api-changelog)

The public API hostname accepts IPv6 connections.

### Responses through Bedrock (api-changelog)

Bedrock exposes a Responses-compatible endpoint. Model and feature availability vary by region.

### .NET Responses streaming (streaming-responses)

Construct `ResponsesClient` with the API key and pass the model ID and input to `CreateResponseStreamingAsync`. Read `Delta` from `StreamingResponseOutputTextDeltaUpdate` to print generated text as it arrives.

```csharp
using System;
using OpenAI.Responses;

#pragma warning disable OPENAI001

ResponsesClient client = new(Environment.GetEnvironmentVariable("OPENAI_API_KEY")!);
var updates = client.CreateResponseStreamingAsync(
    Environment.GetEnvironmentVariable("MODEL")!, "Say hello.");

await foreach (StreamingResponseUpdate update in updates)
{
    if (update is StreamingResponseOutputTextDeltaUpdate text)
    {
        Console.Write(text.Delta);
    }
}
```

### Ruby stream iteration (streaming-responses)

Use `each` on the stream from `client.responses.stream` to read typed Responses events. For Chat Completions, `stream.text.each` yields just the text fragments.

```ruby
require "openai"

client = OpenAI::Client.new
stream = client.chat.completions.stream(
  model: ENV.fetch("MODEL"),
  messages: [{ role: :user, content: "Say hello." }]
)
stream.text.each { |text| print(text) }
```

## Safety and moderation

### Mid-stream safety checks (gpt-5.6)

Synchronous safety checks during generation can block or refuse some cyber and biology requests or pause the stream for several seconds. Allow for these gaps when setting stream timeouts.

### Asynchronous misalignment monitoring (api-changelog)

Supported Responses requests may be checked asynchronously during agent work. Checks can trigger safety alerts or stop a conversation for review.

### Safety Usage Dashboard (api-changelog)

The Safety Usage Dashboard shows blocked Responses requests using the `safety_identifier` values sent on those requests.

### Moderation within generation requests (api-changelog; responses-api)

Send a `moderation` object in Responses or Chat Completions to get moderation results for both the input and the generated output in the same response.

When moderation scores are requested with a streamed generation, they arrive after the full output is available. A client that gates display on those scores must buffer the generated text.

### Image moderation for review queues (changelog-2026-11)

Approved organizations can use `omni-moderation-csam-latest` on `POST /v1/moderations` at no charge to prioritize images for human review. The classifier returns separate signals for potential child sexual abuse material and potential AI-generated child sexual abuse material.

## Platform Administration and Access

## Identity, access, and geography

### Federated workload identity and mTLS (api-changelog)

Trusted workloads can exchange externally issued identity tokens for short-lived API access tokens. Mutual TLS and X.509 workload identity federation are generally available, with certificate and identity-provider configuration in the platform console governed by organization permissions.

### Per-request processing region (api-changelog)

Use a region-prefixed API domain with a key from a project whose geography is Global. The selected region's eligibility, data retention, endpoint, and model requirements still apply.

### Project and organization IP allowlists (api-changelog)

Create multiple IP allowlists and assign each one at project or organization scope in the platform security settings.

### API key creation policies (changelog-2026-09)

Organization and project administrators can restrict new API keys to service accounts, restrict them to user-owned project keys, or disable key creation. Organization restrictions take precedence over project settings and apply only at key creation.

### Project API key expiration (changelog-2026-09)

Set an expiration date when creating a project API key. Administrators can configure a maximum lifetime in organization or project Platform settings, which requires new keys to expire within that limit.

### Allowed service tiers (changelog-2026-10)

In Platform settings, choose which service tiers a project can use. Organization settings can restrict the tiers available across all projects.

### API Business Associate Agreement setup (changelog-2026-10)

Admins of eligible organizations can accept the standard Business Associate Agreement and enable API HIPAA compliance support in **Organization settings → General**.

## Administration and provisioning

### Terraform administration (api-changelog)

The Terraform provider manages projects, users, groups, roles, access assignments, service accounts, certificates, invitations, and project rate limits. Import existing resources to bring them under Terraform management.

### Admin API controls (api-changelog)

The Admin APIs manage spend alerts, model allowlists, data retention settings, and hosted tool permissions, and expose granular billing line items. SDK support covers Node.js, Python, Go, Ruby, and Java.

## Billing, reporting, and usage

### API-key reporting (2026-08-04-2026-08-13)

Filter and group data by API key in the Usage and Costs dashboards. The Usage API and Costs API also expose the API key dimension for programmatic reporting.

### Hard monthly spend limits (api-changelog)

Set a hard monthly cap at organization or project scope to make affected requests return HTTP `429` once tracked spend reaches the limit. Spend alerts can notify before traffic stops.

### Container session billing (api-changelog)

Eligible container sessions are billed by the minute with a five-minute minimum as of June 2, 2026.

### API usage tiers (changelog-2026-10)

The five API usage tiers are replaced by Build, Launch, and Grow. Organizations advance automatically when total credit purchases reach the applicable minimum.
