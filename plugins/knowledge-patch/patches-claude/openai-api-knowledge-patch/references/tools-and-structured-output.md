# Tools and Structured Output

## Function schemas and tool selection

### Function strictness fallback

Source batches: `responses-api`.

Omitting `strict` on a Responses function tool attempts strict mode. If the schema cannot be made compatible, the API falls back to best-effort calling and returns the resolved tool with `strict: false`. Set `strict: false` explicitly to preserve best-effort calling during migration.

### Strict schemas, parallel calls, and built-in tools

Source batches: `api-changelog`, `function-calling`.

Parallel function calls support strict schemas on non-fine-tuned models in Responses and Chat Completions.

On supported models from generation 5 onward, requests can offer built-in tools alongside functions while allowing parallel function calls. Each parallel function-call batch contains only function calls.

### Zero Data Retention for fine-tuned function schemas

Source batches: `function-calling`.

Strict function schemas for fine-tuned models are cached and ineligible for Zero Data Retention.

### Function namespaces

Source batches: `function-calling`.

Group related Responses tools in a `namespace` tool with its own name, description, and `tools` array. Set `defer_loading: true` on an individual function to load it through tool search.

```json
{
  "type": "namespace",
  "name": "inventory",
  "description": "Tools for checking stock.",
  "tools": [
    {
      "type": "function",
      "name": "check_stock",
      "description": "Get the available quantity for a SKU.",
      "defer_loading": true,
      "strict": true,
      "parameters": {
        "type": "object",
        "properties": {"sku": {"type": "string"}},
        "required": ["sku"],
        "additionalProperties": false
      }
    }
  ]
}
```

### Tool search and tool choice

Source batches: `function-calling`.

Tool search requires generation 5.4 or later and can emit `tool_search_call` and `tool_search_output` items before the ordinary `function_call`. A `tool_choice` restriction applies to tools currently callable in the turn, including functions loaded through search.

### Allowed tool choice in Responses

Source batches: `tool-and-structured-output`.

Set `tool_choice.type` to `"allowed_tools"` and list the callable tools as typed references in `tool_choice.tools`. With `mode: "auto"`, the model may make zero or more calls from that list.

```json
{
  "tool_choice": {
    "type": "allowed_tools",
    "mode": "auto",
    "tools": [{"type": "function", "name": "get_weather"}]
  }
}
```

### Images and files in function results

Source batches: `function-calling`.

In Responses, set `output` on a `function_call_output` item to an array of image or file content objects and match the original function call by `call_id`.

### Streamed function arguments in Responses

Source batches: `tool-and-structured-output`.

Track each call by `output_index` from `response.output_item.added` and use `response.function_call_arguments.delta` for incremental argument text. The `response.function_call_arguments.done` event carries the full JSON string in `arguments`, and `response.output_item.done` carries the complete call in `item`.

```python
def function_arguments(events):
    calls = {}
    for event in events:
        if (
            event.type == "response.output_item.added"
            and event.item.type == "function_call"
        ):
            calls[event.output_index] = event.item
        elif event.type == "response.function_call_arguments.done":
            call = calls[event.output_index]
            yield call.call_id, call.name, event.arguments
```

### Custom-tool grammars

Source batches: `function-calling`.

Constrain a custom tool's text input with `format.type: "grammar"`, `format.syntax: "lark"` or `"regex"`, and the pattern or grammar in `format.definition`. The generated text arrives in `custom_tool_call.input`.

```json
{
  "type": "custom",
  "name": "check_stock",
  "description": "Get the available quantity for a SKU.",
  "format": {
    "type": "grammar",
    "syntax": "lark",
    "definition": "start: /[A-Z]{2}-[0-9]{4}/"
  }
}
```

Both syntaxes use Rust regex syntax for patterns. Avoid lookarounds and lazy quantifiers, and pass `regex` definitions as a single plain pattern with no slash delimiters, using `\n` to match line breaks.

For Lark, use one bounded terminal for text between anchors because the lexer matches terminals greedily before applying parser rules. Use explicit whitespace terminals and keep imports to built-in `%import common` forms. Avoid terminal priorities, templates, and `%declare`.

## Programmatic, asynchronous, and multi-agent calls

### Programmatic Tool Calling

Source batches: `gpt-5.6`.

Add `programmatic_tool_calling` to the Responses tool list and opt eligible functions in via `allowed_callers` so hosted JavaScript can call them, with Zero Data Retention compatibility and no additional container charge. Handle `program`, program-issued `function_call`, `function_call_output`, and `program_output` items, retaining the original `call_id` and `caller` when returning function results.

```json
{
  "tools": [
    {"type": "programmatic_tool_calling"},
    {
      "type": "function",
      "name": "lookup_record",
      "parameters": {
        "type": "object",
        "properties": {"id": {"type": "string"}},
        "required": ["id"],
        "additionalProperties": false
      },
      "allowed_callers": ["programmatic"]
    }
  ]
}
```

### Asynchronous tool calling and opt-in

Source batches: `api-changelog`, `latest-model`.

Responses can continue generating while the client runs a function or custom tool. Return tool results as they become available.

Set `async: true` on a Responses function or custom tool. Track pending work in your application and use the original `call_id` when sending each result.

```json
{"type":"custom","name":"lookup_record","description":"Look up a record by ID.","async":true}
```

### Multi-agent Responses beta

Source batches: `gpt-5.6`.

Send the `OpenAI-Beta: responses_multi_agent=v1` header and set `multi_agent.enabled` and `multi_agent.max_concurrent_subagents` in the request. Execute developer-defined function calls from every agent and return their outputs, and preserve `multi_agent_call`, `multi_agent_call_output`, and `agent_message` items for replay and tracing.

```json
{"multi_agent": {"enabled": true, "max_concurrent_subagents": 3}}
```

## Hosted tools and MCP connections

### Web search images and longer reasoning searches

Source batches: `api-changelog`.

The Responses web search tool can return image results alongside text results for applications that need web-grounded visuals.

Set `return_token_budget` on the Responses web search tool to opt into longer reasoning searches on supported models.

### Skills in Responses

Source batches: `api-changelog`.

Responses can load Skills in both local execution and hosted containers.

### Hosted Shell networking

Source batches: `api-changelog`.

Responses offers a Hosted Shell tool, and hosted containers support networking.

### Private MCP servers

Source batches: `api-changelog`.

Enterprise organizations can connect Responses to private MCP servers using a customer-hosted `tunnel-client` via Secure MCP Tunnel. The servers can stay on private networks.

## Strict Structured Outputs and migration

### Strict schema size limits

Source batches: `structured-outputs`.

A schema can have up to 5,000 object properties in total, 10 levels of nesting, and 120,000 characters combined across property names, definition names, enum values, and `const` values. It can contain up to 1,000 enum values total, and a single string enum with more than 250 entries has a 15,000-character limit across its values.

### Constraint keywords and fine-tuned models

Source batches: `structured-outputs`.

On base models, strict schemas support string `pattern` and `format` (`date-time`, `time`, `date`, `duration`, `email`, `hostname`, `ipv4`, `ipv6`, `uuid`), numeric bounds including `exclusiveMinimum` and `exclusiveMaximum`, `multipleOf`, and `minItems` and `maxItems`. Strict requests reject `allOf`, `not`, `dependentRequired`, `dependentSchemas`, `if`, `then`, and `else`, and fine-tuned models also reject `minLength`, `maxLength`, `pattern`, `format`, `minimum`, `maximum`, `multipleOf`, `patternProperties`, `minItems`, and `maxItems`.

### String length in strict Structured Outputs

Source batches: `responses-migration`.

The migration example uses `minLength` on a string in a strict output schema. When moving the Chat Completions `json_schema` object, put `name`, `strict`, and `schema` directly under Responses `text.format`.

```json
{
  "text": {
    "format": {
      "type": "json_schema",
      "name": "person",
      "strict": true,
      "schema": {
        "type": "object",
        "properties": {"name": {"type": "string", "minLength": 1}},
        "required": ["name"],
        "additionalProperties": false
      }
    }
  }
}
```

## Parsing and streaming structured output

### Partial JSON in Chat Completions streams

Source batches: `structured-outputs`.

The JavaScript SDK's `content.delta` event exposes `snapshot` for accumulated text and `parsed` for partial JSON when using `zodResponseFormat`. Handle refusals through `refusal.done` and retrieve the final completion with `finalChatCompletion()`.

```typescript
const stream = client.chat.completions.stream({
  model,
  messages: [{ role: "user", content: "Extract the city from: Arrived in Paris." }],
  response_format: zodResponseFormat(z.object({ city: z.string() }), "city"),
});
stream.on("content.delta", ({ parsed }) => console.log(parsed));
stream.on("refusal.done", () => console.log("Request refused"));
const completion = await stream.finalChatCompletion();
```

### Parsed values on Responses content items

Source batches: `tool-and-structured-output`.

The Python and JavaScript `responses.parse()` helpers expose the schema-parsed value as `parsed` on each `output_text` content item inside an output `message`. This lets you inspect individual parsed items alongside any `refusal` items.

```javascript
for (const item of response.output) {
  if (item.type !== "message") continue;
  for (const part of item.content) {
    if (part.type === "output_text" && part.parsed != null) {
      console.log(part.parsed);
    }
  }
}
```

## Manual schema construction in SDKs

### Manual schemas in Java

Source batches: `structured-outputs`.

For a Responses request, convert a schema map to `ResponseFormatTextJsonSchemaConfig.Schema` through `JsonValue` before passing the format to the text config. For Chat Completions, a hand-written format can be passed through `putAdditionalBodyProperty("response_format", JsonValue.from(format))` on the request builder.

```java
var text = ResponseTextConfig.builder()
    .format(ResponseFormatTextJsonSchemaConfig.builder()
        .name("city")
        .strict(true)
        .schema(JsonValue.from(schema)
            .convert(ResponseFormatTextJsonSchemaConfig.Schema.class))
        .build())
    .build();
```

### Manual schemas in Go SDK v3

Source batches: `structured-outputs`.

For Responses, assign the schema through `ResponseTextConfigParam.Format.OfJSONSchema` and use the SDK boolean pointer helper for `Strict`.

```go
text := responses.ResponseTextConfigParam{
    Format: responses.ResponseFormatTextConfigUnionParam{
        OfJSONSchema: &responses.ResponseFormatTextJSONSchemaConfigParam{
            Name:   "city",
            Schema: schema,
            Strict: openai.Bool(true),
        },
    },
}
```

### Strict response formats in .NET

Source batches: `structured-outputs`.

Pass the serialized schema as `BinaryData` and set `jsonSchemaIsStrict: true` when creating the format. Chat Completions uses `ChatResponseFormat.CreateJsonSchemaFormat` on `ChatCompletionOptions.ResponseFormat`.

```csharp
var textOptions = new ResponseTextOptions
{
    TextFormat = ResponseTextFormat.CreateJsonSchemaFormat(
        "city", BinaryData.FromString(schemaJson), jsonSchemaIsStrict: true),
};
```

## Managed Agents and Sandboxes

## Sessions and tool updates

### Managed Agents API beta

Source batches: `changelog-2026-09`.

Use durable sessions to continue agent work across turns, stream progress, and connect custom tools and MCP servers while the service handles context compaction and recovery. The public beta can run agents in hosted sandboxes or connect a sandbox from your infrastructure or a supported provider.

### Update tools in an existing agent session

Source batches: `changelog-2026-10`.

A tool update replaces the entire list, so include every tool the session should retain. Function tools and MCP servers change on the next model call, and built-in tools change by the next turn.

### Per-turn agent item history

Source batches: `changelog-2026-10`.

Fetch item history for an individual root-agent turn to retrieve its messages and tool calls directly.

### Hosted browser computer use

Source batches: `changelog-2026-09`.

The Agents API can run computer-use tasks in a hosted browser. Your application handles website access approvals and sign-in.

### Ultrafast for managed agents

Source batches: `changelog-2026-10`.

Set `agent.service_tier` to `"ultrafast"` with a supported model to select Ultrafast for the agent.

```json
{"agent": {"service_tier": "ultrafast"}}
```

## Compaction, time awareness, and review

### Background context compaction

Source batches: `changelog-2026-10`.

Agent context compaction now runs in the background by default and may increase token usage. Set `compaction.async` to `false` in the agent configuration to make compaction blocking.

```json
{"compaction": {"async": false}}
```

### Experimental time awareness

Source batches: `changelog-2026-10`.

Set `experimental.time_awareness` to `true` in the agent configuration to provide periodic current-time reminders. It defaults to off.

```json
{"experimental": {"time_awareness": true}}
```

### Automatic review of agent requests

Source batches: `changelog-2026-10`.

Eligible Agents API projects can set the session's `review` field to `"auto_review"` to have supported tool and permission requests approved or denied based on conversation intent and risk. Automatic review incurs additional token charges.

```json
{"review": "auto_review"}
```

## Scheduling and Decisions

### Scheduled agent sessions

Source batches: `changelog-2026-10`.

Use `/v1/agents/automations` to schedule one-time or recurring tasks in new or existing sessions. Enable the `automations` tool to let the agent schedule follow-ups in its current session.

### Decisions API request capabilities

Source batches: `changelog-2026-10`.

`/v1/decisions` is generally available with `gpt-6-luna` and returns typed answers for up to 400 questions per request, up from 200 in beta. Requests support prompt caching for shared input, images in individual question instructions, and structured input via `input_json`.

## Sandboxes, documents, and compute

### Prewarmed agent sandboxes

Source batches: `changelog-2026-10`.

Create and configure a hosted sandbox ahead of time, then attach it to an Agents API session. This lets you provision the sandbox while the user's message is still coming in.

### Document editing in hosted agent sandboxes

Source batches: `changelog-2026-10`.

Hosted Agents API sandboxes include the Artifact SDK and skills for creating and editing spreadsheets, presentations, and Word documents.

### Hosted sandbox compute billing

Source batches: `changelog-2026-10`.

Hosted Agents API sandbox compute is billed only during active turns.

### Container session billing

Source batches: `api-changelog`.

Eligible container sessions are billed by the minute with a five-minute minimum as of June 2, 2026.

### Agents SDK sandbox execution

Source batches: `api-changelog`.

The Agents SDK supports controlled sandboxes, a customizable open-source harness, and controls for when memories are created and where they are stored. The sandbox and harness support is also available in TypeScript.
