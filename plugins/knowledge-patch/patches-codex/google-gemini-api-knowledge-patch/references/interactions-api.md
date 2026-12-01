# Interactions API

Use this reference for the Interactions schema, stored or stateless conversations, SSE, and request observability.

## Schema migration and response parsing

### SDK and REST schema cutover

_Source: `interactions-2026-05`._

Python and JavaScript SDK 2.0.0 and later use the new schema exclusively starting May 7, 2026. SDK 1.x continues to use the legacy schema until its Interactions calls break on June 8. For REST, send `Api-Revision: 2026-05-20` to opt in before the May 26 default switch, or `Api-Revision: 2026-05-07` to opt out after the switch. On June 8 the API removes the legacy schema and starts ignoring the header.

### Interactions API token usage field rename

_Source: `rolling-2025-12-19`._

The v1beta Interactions API renamed `total_reasoning_tokens` to `total_thought_tokens`. Update response parsers to read `total_thought_tokens`.

### Typed response steps

_Source: `interactions-2026-05`._

Read `interaction.steps` in place of the flat `outputs` array. The create response contains output steps, and `GET /interactions/{id}` includes the initial `user_input` step. A `model_output` step holds typed blocks in `content`, and `thought` and `function_call` are separate steps. In the SDK, use `interaction.output_text`, `interaction.output_image`, or `interaction.output_audio` for direct access to the corresponding output.

```json
{"steps": [{"type": "model_output", "content": [{"type": "text", "text": "Phobos."}]}]}
```

### Unary thought summaries in REST

_Source: `interactions-2026-migration`._

In a non-streaming response, read thought summary text from the typed blocks in the `thought` step's `summary` array. The same step can carry a `signature`. [Function calling response example](https://ai.google.dev/gemini-api/docs/interactions-breaking-changes-may-2026#function-calling)

```json
{"type": "thought", "summary": [{"type": "text", "text": "I need to check the weather."}], "signature": "abc123..."}
```

### JavaScript Interactions field names

_Source: `interactions-2026-migration`._

Use snake_case for Interactions fields in the JavaScript SDK, including `response_format`, `mime_type`, and `output_text`. Stream events expose their name as `event.event_type`. [Structured output example](https://ai.google.dev/gemini-api/docs/interactions-breaking-changes-may-2026#structured-output) · [Streaming example](https://ai.google.dev/gemini-api/docs/interactions-breaking-changes-may-2026#streaming)

```javascript
const interaction = await client.interactions.create({
    model,
    input: "Summarize how DNS works.",
    response_format: {
        type: "text",
        mime_type: "application/json",
        schema: { type: "object", properties: { summary: { type: "string" } } },
    },
});
console.log(interaction.output_text);
```

## Conversation history

### Stateless conversation history

_Source: `interactions-2026-05`._

For client-managed history, send prior steps in the next request's `input` array and append the new message as a `user_input` step. When building history from create responses, keep the original user inputs alongside the returned steps.

```python
first = client.interactions.create(model=model_id, input="Name a moon of Mars.")
followup = client.interactions.create(
    model=model_id,
    input=[
        {"type": "user_input", "content": [{"type": "text", "text": "Name a moon of Mars."}]},
        *first.steps,
        {"type": "user_input", "content": [{"type": "text", "text": "Name another."}]},
    ],
)
```

### Server-side conversation history

_Source: `gemini-3.7`._

When migrating multi-turn conversations to `gemini-3.7-flash`, pass the preceding interaction’s `id` as `previous_interaction_id` and send the new user turn as `input`. The service carries the stored conversation forward. [Migration checklist](https://ai.google.dev/gemini-api/docs/latest-model#migration-checklist)

```python
from google import genai

client = genai.Client()
first = client.interactions.create(model="gemini-3.7-flash", input="Explain DNS.")
follow_up = client.interactions.create(
    model="gemini-3.7-flash",
    previous_interaction_id=first.id,
    input="Give an example.",
)
```

## Streaming lifecycle and dispatch

### Step-based SSE lifecycle

_Source: `interactions-2026-05`._

Set `stream: true` and handle `interaction.created`, then `step.start`, `step.delta`, and `step.stop` by `index`, in place of `interaction.start` and `content.*`. Include any content already delivered in `step.start.step.content` when assembling the step. The new `interaction.completed` event replaces `interaction.complete` and carries final status and usage without assembled steps. On the wire, `event: done` carries the `[DONE]` sentinel.

```python
text_by_step = {}
for event in client.interactions.create(model=model_id, input="Tell me a story.", stream=True):
    if event.event_type == "step.start" and event.step.type == "model_output":
        text_by_step[event.index] = "".join(
            part.text for part in (event.step.content or []) if part.type == "text"
        )
    elif event.event_type == "step.delta" and event.delta.type == "text":
        text_by_step[event.index] = text_by_step.get(event.index, "") + event.delta.text
```

### Interaction IDs in REST streams

_Source: `interactions-2026-migration`._

Read the ID from `interaction.id` in the `interaction.created` payload. The migration guide’s `interaction.in_progress` example carries the ID in the top-level `interaction_id` field. [Streaming response example](https://ai.google.dev/gemini-api/docs/interactions-breaking-changes-may-2026#streaming)

```text
event: interaction.created
data: {"event_type":"interaction.created","interaction":{"id":"int_123","status":"in_progress"}}

event: interaction.in_progress
data: {"event_type":"interaction.in_progress","interaction_id":"int_123"}
```

### Stream status, usage, and errors

_Source: `interactions-2026-05`._

The REST migration guide describes `interaction.in_progress` and `interaction.requires_action`. The streaming reference shows `interaction.status_update` with top-level `interaction_id` and `status` fields. Confirm the intermediate event shape against the schema you use. Both guides show `interaction.completed` for the end of the turn. Read final status from `event.interaction.status`. Handle `error` events using `error.code` and `error.message`. When reported on `step.stop`, `usage` is cumulative and `step_usage` is for that step. [REST migration examples](https://ai.google.dev/gemini-api/docs/interactions-breaking-changes-may-2026#streaming) · [Streaming event reference](https://ai.google.dev/gemini-api/docs/streaming#event-interaction-status-update)

### Unknown event and delta types

_Source: `streaming-interactions`._

The stream can gain new `event_type` and `delta.type` values under the API's versioning policy. Log and skip unknown values in both dispatchers so the consumer can continue processing the stream. [Handling unknown events](https://ai.google.dev/gemini-api/docs/streaming#handling-unknown-events)

### Streaming Interactions in Java

_Source: `streaming-interactions`._

Wrap the streaming request with `CreateInteractionRequestBody.of(params)` and close the returned `response.events()` stream with try-with-resources. Each stream entry wraps an optional event in `data()`, and a `StepDelta` wraps its optional typed payload in `delta()`. [Java streaming example](https://ai.google.dev/gemini-api/docs/streaming#java)

```java
import com.google.genai.Client;
import com.google.genai.gaos.models.interactions.CreateModelInteraction;
import com.google.genai.gaos.models.interactions.InteractionsInput;
import com.google.genai.gaos.models.interactions.Model;
import com.google.genai.gaos.models.interactions.StepDelta;
import com.google.genai.gaos.models.interactions.TextDelta;
import com.google.genai.gaos.models.operations.CreateInteractionRequestBody;

static void streamText(Client client, String modelId) throws Exception {
    var params = CreateModelInteraction.builder()
        .model(Model.of(modelId))
        .input(InteractionsInput.of("Count from 1 to 5."))
        .stream(true)
        .build();
    var response = client.interactions.create(CreateInteractionRequestBody.of(params));
    try (var events = response.events()) {
        for (var entry : events) {
            var event = entry.data().orElse(null);
            if (event instanceof StepDelta) {
                var delta = ((StepDelta) event).delta().orElse(null);
                if (delta instanceof TextDelta) {
                    ((TextDelta) delta).text().ifPresent(System.out::print);
                }
            }
        }
    }
}
```

## Streaming functions, tools, and thinking

### Client-side function argument assembly and continuation

_Source: `interactions-2026-05`, `function-calling`, `streaming-interactions`._

Record the `function_call` step's `id` and `name` from `step.start`, append `event.delta.arguments` for the same index when `event.delta.type == "arguments_delta"`, and parse the combined JSON after `step.stop`. When `interaction.completed` reports `requires_action`, execute the function and send a `function_result` in a new interaction using the ID from `interaction.created`.

```python
stream = client.interactions.create(
    model=model_id, stream=True, previous_interaction_id=interaction_id,
    input=[{
        "type": "function_result", "name": name, "call_id": call_id,
        "result": [{"type": "text", "text": "18 °C"}],
    }],
)
```

When a `function_call` opens with `step.arguments: {}`, initialize the JSON buffer to an empty string. The following `arguments_delta` strings supply the JSON object. Otherwise, seed the buffer from `step.start.step.arguments` if present, serializing objects to JSON first. For REST, use `?alt=sse` with `"stream": true`. [Function call start event](https://ai.google.dev/gemini-api/docs/streaming#event-step-start) · [Argument deltas](https://ai.google.dev/gemini-api/docs/streaming#event-step-delta)

### Server-side tool steps and citations

_Source: `interactions-2026-05`._

In unary responses, match a `google_search_result.call_id` to a `google_search_call.id` and read the queries from the call's `arguments.queries`. The examples expose rendered suggestions as `result.search_suggestions` in REST and `result[0].search_suggestions` in the SDK. Grounded text blocks in `model_output.content` carry `url_citation` annotations with a `url`, `title`, and text offsets. For streaming, the same tool-specific types appear in step deltas, with call arguments or result status.

### Search tool deltas

_Source: `streaming-interactions`._

Read search call and result IDs from the opening steps, then read the structured `delta.arguments.queries` list and the result's `delta.is_error` from their respective deltas. When assembling history, retain the populated `delta.signature` values because the opening signatures can be empty. [Streaming with multiple tools](https://ai.google.dev/gemini-api/docs/streaming#streaming-with-multiple-tools)

```jsonl
{"event_type":"step.start","index":0,"step":{"type":"google_search_call","id":"search1","signature":""}}
{"event_type":"step.delta","index":0,"delta":{"type":"google_search_call","arguments":{"queries":["largest mountain in Europe"]},"signature":"..."}}
{"event_type":"step.start","index":1,"step":{"type":"google_search_result","call_id":"search1","signature":""}}
{"event_type":"step.delta","index":1,"delta":{"type":"google_search_result","is_error":false,"signature":"..."}}
```

### Thought summaries and signatures

_Source: `interactions-2026-05`, `streaming-interactions`._

Set `generation_config={"thinking_summaries": "auto"}` to receive `thought_summary` deltas in `thought` steps. Read summary text from `delta.content.text` for a text block, and capture the signature from `delta.signature` on the final `thought_signature` delta before `step.stop`. The migration guide also shows a signature carried directly on the opening step.

A `thought_summary` delta can carry text or an image. Check `delta.content.type` before accessing `delta.content.text`. [Streaming with thinking](https://ai.google.dev/gemini-api/docs/streaming#streaming-with-thinking)

### Background agent streams

_Source: `interactions-2026-05`._

Create an interaction with `agent`, `background=True`, and `stream=True` to receive progress and output over the step stream. For a research agent, request summaries in `agent_config={"type": "deep-research", "thinking_summaries": "auto"}`.

### Interleaved image and text streaming

_Source: `interactions-2026-05`._

With `stream=True` and `response_format=[{"type": "text"}, {"type": "image"}]`, text and images can arrive in the same `model_output` step. Dispatch each delta by `delta.type` and decode the image delta's base64 `data` using its `mime_type` to interpret the resulting bytes.

### Search types for streamed illustrations

_Source: `streaming-interactions`._

To enable both web and image search in an interleaved illustration request, set `search_types` on the `google_search` tool. [Streaming image generation](https://ai.google.dev/gemini-api/docs/streaming#streaming-image-generation)

```json
{"tools":[{"type":"google_search","search_types":["web_search","image_search"]}]}
```

## Batch jobs, logs, and datasets

### Batch embeddings

_Source: `rolling-2025-09-10`._

Use the Batch API to generate embeddings for multiple inputs in one job. [Batch embeddings documentation](https://ai.google.dev/gemini-api/docs/batch-api#batch-embedding)

### Batch jobs through the compatibility API

_Source: `rolling-2025-09-10`._

Clients using the compatibility API can submit batch jobs through the same interface. [Compatibility API batch documentation](https://ai.google.dev/gemini-api/docs/openai#batch)

### Webhooks for asynchronous jobs

_Source: `rolling-2026-05-04`._

Use webhooks to replace status polling for Batch API jobs and long-running operations. [Webhook documentation](https://ai.google.dev/gemini-api/docs/webhooks)

### Logging, datasets, and Interactions developer logs

_Source: `rolling-2025-10-29`, `rolling-2026-07-06`._

The API now offers a logging and datasets tool for inspecting request logs and creating datasets. [Logging and datasets documentation](https://ai.google.dev/gemini-api/docs/logs-datasets)

You can now view logs for supported Interactions API calls in the AI Studio dashboard. [AI Studio dashboard](https://aistudio.google.com/logs) · [Developer logs documentation](https://ai.google.dev/gemini-api/docs/logs-datasets)
