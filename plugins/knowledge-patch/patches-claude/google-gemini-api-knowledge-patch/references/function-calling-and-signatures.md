# Function Calling and Thought Signatures

## Declare and select tools

### Custom function declarations and tool choice

*Attribution: `function-calling` (2026-12-01).*

Declare each custom function directly in `tools` with `type: "function"` and a JSON Schema `parameters` object. Set `generation_config.tool_choice` to `auto` (the default), `any` (require a call), `none` (disable calls), or `validated` (preview schema enforcement). Use the nested `allowed_tools` form to restrict callable names. The API can reject very large or deeply nested schemas in `any` mode.

```python
tools = [{
    "type": "function",
    "name": "get_weather",
    "description": "Gets the weather for a city.",
    "parameters": {
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"],
    },
}]
generation_config = {
    "tool_choice": {"allowed_tools": {"mode": "any", "tools": ["get_weather"]}},
}
```

### Built-in tools with custom function calling

*Attribution: `rolling-2026-03-18` (2026-03-18).*

Declare built-in tools and custom function-calling tools together in a single API request. [Tool combination documentation](https://ai.google.dev/gemini-api/docs/tool-combination)

### Remote MCP tool configuration

*Attribution: `function-calling` (2026-12-01).*

Add a `type: "mcp_server"` entry to `tools` with a Streamable HTTP endpoint and a snake_case name. Use `headers` for per-request HTTP headers such as authentication and `allowed_tools` to restrict the server's callable tools.

```json
{
  "type": "mcp_server",
  "name": "weather_service",
  "url": "https://weather.example.com/mcp",
  "allowed_tools": ["get_weather"]
}
```

### Progress notes before tool calls

*Attribution: `function-calling` (2026-12-01).*

Requiring XML, YAML, or JSON immediately before a tool call can trigger `Malformed_Function_Call`. Declare an `update` function with the note fields as parameters and prompt the model to emit that call first, alongside the intended call in the same step.

> Before calling any other tool, call `update` with `previous_step`, `plan`, `next_step`, and `external`.

For plain-text notes, a Markdown heading such as `## UPDATE` also works.

### Custom function calls in Java

*Attribution: `function-calling-update-2` (2026-12-01).*

Build a `CreateModelInteraction` and wrap it with `CreateInteractionRequestBody.of(...)` for `client.interactions.create`. Unwrap `interaction()` and inspect the returned steps for `FunctionCallStep` to read the function name and arguments. [Java example](https://ai.google.dev/gemini-api/docs/function-calling#step-2)

```java
import com.google.genai.gaos.models.interactions.CreateModelInteraction;
import com.google.genai.gaos.models.interactions.Function;
import com.google.genai.gaos.models.interactions.FunctionCallStep;
import com.google.genai.gaos.models.interactions.InteractionsInput;
import com.google.genai.gaos.models.interactions.Model;
import com.google.genai.gaos.models.operations.CreateInteractionRequestBody;
import java.util.List;
import java.util.Map;

Function tool = Function.builder()
    .name("get_status")
    .description("Returns the current status.")
    .parameters(Map.of("type", "object"))
    .build();
CreateModelInteraction request = CreateModelInteraction.builder()
    .model(Model.of(modelId))
    .input(InteractionsInput.of("Get the current status."))
    .tools(List.of(tool))
    .build();
var interaction = client.interactions.create(CreateInteractionRequestBody.of(request))
    .interaction().orElseThrow();
for (var step : interaction.steps().orElse(List.of())) {
    if (step instanceof FunctionCallStep) {
        FunctionCallStep call = (FunctionCallStep) step;
        System.out.println(call.name().orElse("") + " " + call.arguments().orElse(null));
    }
}
```

## Return results and continue conversations

### Typed blocks in function results

*Attribution: `function-calling` (2026-12-01).*

On third-generation models, send inline images as typed blocks directly in the `function_result` step's `result` array. Include the MIME type and base64 data on the image block.

```python
result_step = {
    "type": "function_result",
    "name": call.name,
    "call_id": call.id,
    "result": [
        {"type": "text", "text": "instrument.jpg"},
        {"type": "image", "mime_type": "image/jpeg", "data": image_base64},
    ],
}
```

### Text-only function results

*Attribution: `function-calling-update-2` (2026-12-01).*

For a function that returns JSON, serialize the value into a text block and put that block directly in the `function_result.result` array. [Function result example](https://ai.google.dev/gemini-api/docs/function-calling#step-4)

```json
{"result": [{"type": "text", "text": "{\"status\": \"ready\"}"}]}
```

### Function result payloads

*Attribution: `gemini-3.6` (2026-07-21).*

When migrating function calling to Flash, put multimodal assets inside the function result payload. Format inline instructions with a blank line (`\n\n`).

### Function response identity

*Attribution: `gemini-3.6` (2026-07-21).*

For `generateContent`, include both `call_id` and `name` on every `FunctionResponse` to identify the originating call.

### Multimodal function responses in 3 Flash Preview

*Attribution: `api-changelog` (2026-12-01).*

With `gemini-3-flash-preview`, a function response can include multimodal data for the model to use in its next step. [Multimodal function calling](https://ai.google.dev/gemini-api/docs/function-calling#multimodal)

### Stateless function-call continuation

*Attribution: `function-calling` (2026-12-01).*

Set `store=False` on each request. Append every returned step unchanged, including `thought` and `function_call`, to the previous input history, then append the `function_result` and send the full list back as `input`.

```python
history.extend(step.model_dump() for step in interaction.steps)
history.append(result_step)
followup = client.interactions.create(
    model=model_id, store=False, input=history, tools=tools,
)
```

### Plain-text user input in stateless REST history

*Attribution: `function-calling-update-2` (2026-12-01).*

A `user_input` step inside the `input` history array can carry plain text directly as its `content` string. [Stateless REST example](https://ai.google.dev/gemini-api/docs/function-calling#stateless-function-calling)

```json
{"type": "user_input", "content": "Get the current status."}
```

### Built-in tool context on continuation

*Attribution: `function-calling` (2026-12-01).*

When returning a custom function result in an interaction that also used built-in tools, pass `previous_interaction_id` to carry their context forward automatically.

### Assemble streamed calls and return results

*Attribution: `interactions-2026-05` (2026-05-06); `function-calling` (2026-12-01); `streaming-interactions` (2026-12-01).*

Record the `function_call` step's `id` and `name` from `step.start`.
Append `event.delta.arguments` for the same index when
`event.delta.type == "arguments_delta"`, and parse the combined JSON after
`step.stop`. When a call opens with `step.arguments: {}`, initialize the JSON
buffer to an empty string; the following `arguments_delta` strings supply the
JSON object. For other populated opening arguments, seed the buffer from
`step.start.step.arguments`, serializing objects to JSON first.
For REST, use `?alt=sse` with `"stream": true`.

When `interaction.completed` reports `requires_action`, execute the function
and send a `function_result` in a new interaction using the ID from
`interaction.created`. Put the result blocks directly in the `result` array.

```python
stream = client.interactions.create(
    model=model_id, stream=True, previous_interaction_id=interaction_id,
    input=[{
        "type": "function_result", "name": name, "call_id": call_id,
        "result": [{"type": "text", "text": "18 °C"}],
    }],
)
```

## Replay signatures in generateContent and the compatibility API

### Current-turn signature validation

*Attribution: `gemini-3-thought-signatures` (2025-11-18).*

The 3-series validator scans back to the latest user message with ordinary content such as text, so a `functionResponse`-only message keeps the current turn open. To avoid HTTP 400, replay the original `thoughtSignature` on the first `functionCall` part of every model step with calls in that turn, including earlier steps in a sequential call chain and calls made with `minimal` thinking.

### Parallel function-call replay

*Attribution: `gemini-3-thought-signatures` (2025-11-18).*

Keep all parallel `functionCall` parts in one model message, followed by all corresponding `functionResponse` parts in one user message. The signature stays on the first call part, and interleaving calls with their results causes HTTP 400.

### Chat-completions signature placement

*Attribution: `gemini-3-thought-signatures` (2025-11-18).*

When replaying a signed assistant tool call through the compatibility API, preserve `extra_content.google.thought_signature` on that tool call.

```json
{
  "role": "assistant",
  "tool_calls": [
    {
      "id": "call_1",
      "type": "function",
      "function": {"name": "check_flight", "arguments": "{\"flight\":\"AA100\"}"},
      "extra_content": {"google": {"thought_signature": "<signature from response>"}}
    }
  ]
}
```

### Streamed signatures without function calls

*Attribution: `gemini-3-thought-signatures` (2025-11-18).*

On 3-series responses without function calls, the final part can carry a signature even if its text is empty. Read the stream through the finish reason and retain that part when replaying history. Replaying signatures on non-call parts is optional.

### Unsigned function-call history

*Attribution: `gemini-3-thought-signatures` (2025-11-18).*

When importing a trace or inserting a client-executed call that has no original signature, set `thoughtSignature` on the `functionCall` part to `"skip_thought_signature_validator"` or `"context_engineering_is_the_way_to_go"` to skip signature validation.

### 2.5-series signature placement

*Attribution: `gemini-3-thought-signatures` (2025-11-18).*

When the response contains a function call, 2.5-series models attach the signature to the first response part, whatever its type, and replaying it is optional. Responses without function calls carry no signature.
