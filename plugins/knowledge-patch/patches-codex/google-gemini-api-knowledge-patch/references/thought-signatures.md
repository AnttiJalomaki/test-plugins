# Thought signatures and history replay

Use this reference when replaying signed calls through generateContent or the compatibility API.

## Current-turn and parallel-call validation

### Current-turn signature validation

_Source: `gemini-3-thought-signatures`._

The 3-series validator scans back to the latest user message with ordinary content such as text, so a `functionResponse`-only message keeps the current turn open. To avoid HTTP 400, replay the original `thoughtSignature` on the first `functionCall` part of every model step with calls in that turn, including earlier steps in a sequential call chain and calls made with `minimal` thinking.

### Parallel function-call replay

_Source: `gemini-3-thought-signatures`._

Keep all parallel `functionCall` parts in one model message, followed by all corresponding `functionResponse` parts in one user message. The signature stays on the first call part, and interleaving calls with their results causes HTTP 400.

### Unsigned function-call history

_Source: `gemini-3-thought-signatures`._

When importing a trace or inserting a client-executed call that has no original signature, set `thoughtSignature` on the `functionCall` part to `"skip_thought_signature_validator"` or `"context_engineering_is_the_way_to_go"` to skip signature validation.

## Compatibility API placement

### Chat-completions signature placement

_Source: `gemini-3-thought-signatures`._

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

## Streaming and model-specific optional replay

### Streamed signatures without function calls

_Source: `gemini-3-thought-signatures`._

On 3-series responses without function calls, the final part can carry a signature even if its text is empty. Read the stream through the finish reason and retain that part when replaying history. Replaying signatures on non-call parts is optional.

### 2.5-series signature placement

_Source: `gemini-3-thought-signatures`._

When the response contains a function call, 2.5-series models attach the signature to the first response part, whatever its type, and replaying it is optional. Responses without function calls carry no signature.
