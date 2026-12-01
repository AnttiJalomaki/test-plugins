# Function calling and tools

Use this reference for Interactions function declarations, function results, tool continuation, and built-in tools.

## Function declarations and tool selection

### Custom function declarations and tool choice

_Source: `function-calling`._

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

### Custom function calls in Java

_Source: `function-calling-update-2`._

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

### Progress notes before tool calls

_Source: `function-calling`._

Requiring XML, YAML, or JSON immediately before a tool call can trigger `Malformed_Function_Call`. Declare an `update` function with the note fields as parameters and prompt the model to emit that call first, alongside the intended call in the same step.

> Before calling any other tool, call `update` with `previous_step`, `plan`, `next_step`, and `external`.

For plain-text notes, a Markdown heading such as `## UPDATE` also works.

## Function results and history continuation

### Typed blocks in function results

_Source: `function-calling`._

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

_Source: `function-calling-update-2`._

For a function that returns JSON, serialize the value into a text block and put that block directly in the `function_result.result` array. [Function result example](https://ai.google.dev/gemini-api/docs/function-calling#step-4)

```json
{"result": [{"type": "text", "text": "{\"status\": \"ready\"}"}]}
```

### Stateless function-call continuation

_Source: `function-calling`._

Set `store=False` on each request. Append every returned step unchanged, including `thought` and `function_call`, to the previous input history, then append the `function_result` and send the full list back as `input`.

```python
history.extend(step.model_dump() for step in interaction.steps)
history.append(result_step)
followup = client.interactions.create(
    model=model_id, store=False, input=history, tools=tools,
)
```

### Plain-text user input in stateless REST history

_Source: `function-calling-update-2`._

A `user_input` step inside the `input` history array can carry plain text directly as its `content` string. [Stateless REST example](https://ai.google.dev/gemini-api/docs/function-calling#stateless-function-calling)

```json
{"type": "user_input", "content": "Get the current status."}
```

### Built-in tool context on continuation

_Source: `function-calling`._

When returning a custom function result in an interaction that also used built-in tools, pass `previous_interaction_id` to carry their context forward automatically.

### 3.6 Flash function-result payloads

_Source: `gemini-3.6`._

When migrating function calling to `gemini-3.6-flash`, put multimodal assets inside the function result payload. Format inline instructions with a blank line (`\n\n`).

### Function response identity

_Source: `gemini-3.6`._

For `generateContent`, include both `call_id` and `name` on every `FunctionResponse` to identify the originating call.

### Multimodal function responses in 3 Flash Preview

_Source: `api-changelog`._

With `gemini-3-flash-preview`, a function response can include multimodal data for the model to use in its next step. [Multimodal function calling](https://ai.google.dev/gemini-api/docs/function-calling#multimodal)

## MCP and tool combinations

### Remote MCP tool configuration

_Source: `function-calling`._

Add a `type: "mcp_server"` entry to `tools` with a Streamable HTTP endpoint and a snake_case name. Use `headers` for per-request HTTP headers such as authentication and `allowed_tools` to restrict the server's callable tools.

```json
{
  "type": "mcp_server",
  "name": "weather_service",
  "url": "https://weather.example.com/mcp",
  "allowed_tools": ["get_weather"]
}
```

### Built-in tools with custom function calling

_Source: `rolling-2026-03-18`._

Declare built-in tools and custom function-calling tools together in a single API request. [Tool combination documentation](https://ai.google.dev/gemini-api/docs/tool-combination)

## Search, Maps, and File Search

### Search grounding for 2.0 Pro Experimental

_Source: `rolling-2025-02-28`._

Use Search as a tool with `gemini-2.0-pro-exp-02-05` to ground generated responses in search results. [Grounding documentation](https://ai.google.dev/gemini-api/docs/grounding)

### URL context general availability and 2.0 Flash cutoff

_Source: `rolling-2025-08-18`._

The URL context tool is generally available. Experimental URL context support for `gemini-2.0-flash` was scheduled to end on August 25, 2025. [URL context documentation](https://ai.google.dev/gemini-api/docs/url-context)

### Maps grounding

_Source: `rolling-2025-10-17`, `rolling-2026-03-18`._

The Maps grounding tool is generally available for generating responses informed by place data. [Maps grounding documentation](https://ai.google.dev/gemini-api/docs/maps-grounding)

The Maps grounding tool now supports 3-series models for responses grounded in place data. [Supported models](https://ai.google.dev/gemini-api/docs/maps-grounding#supported_models)

### GMP Contextual View shutdown

_Source: `rolling-2026-06-15`._

The experimental GMP Contextual View tool, a fixed interface for Maps grounding outputs, was scheduled to shut down on June 15, 2026. [Deprecation schedule](https://ai.google.dev/gemini-api/docs/deprecations)

### File Search and visual citations

_Source: `rolling-2025-11-06`, `rolling-2026-05-05`._

The File Search API entered public preview, enabling you to ground generated responses in your own data. [File Search documentation](https://ai.google.dev/gemini-api/docs/file-search)

File Search can now embed and search images directly using `gemini-embedding-2`. Grounding metadata includes `media_id` for visual citations and `page_numbers` to locate the supporting information. [File Search guide](https://ai.google.dev/gemini-api/docs/file-search)

## Code execution and Computer Use

### Code execution inputs, graphs, and Search grounding

_Source: `rolling-2025-02-05`, `rolling-2025-05-20`, `rolling-2025-12-17`._

Code execution can accept a file as input and return a graph generated by the code.

Configure code execution and Search grounding together in the same `generateContent` request. [Code execution](https://ai.google.dev/gemini-api/docs/code-execution) | [Search grounding](https://ai.google.dev/gemini-api/docs/grounding)

Use the code execution tool with `gemini-3-flash-preview` to process images during a generation request. [Code execution with images](https://ai.google.dev/gemini-api/docs/code-execution#images)

### Computer Use tool support

_Source: `rolling-2026-01-29`._

You can include the Computer Use tool in requests to `gemini-3-pro-preview` and `gemini-3-flash-preview`.

### Computer Use public preview

_Source: `rolling-2026-06-24`._

The Computer Use tool is in public preview on `gemini-3.5-flash`, with built-in support for browser, mobile, and desktop environments. The preview supports simplified actions with intents and configurable safety policies, and includes prompt injection detection. [Computer Use guide](https://ai.google.dev/gemini-api/docs/computer-use)
