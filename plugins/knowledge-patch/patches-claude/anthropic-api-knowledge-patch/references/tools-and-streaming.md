# Tools, Betas, and Streaming

## Tool setup and migration

### Stable tools and retired headers

Attribution: `platform-release-notes`, `claude-5-migration`.

Web search, web fetch, code execution, programmatic tool calling, tool search, tool use examples, and the memory tool no longer require beta headers on the direct API.

Use `client.messages.create` for adaptive thinking and effort, and drop `effort-2025-11-24` and `interleaved-thinking-2025-05-14` when moving to adaptive thinking. Remove `token-efficient-tools-2025-02-19` and `output-128k-2025-02-19` from requests to 4.x and 5.x targets.

### Text editor and code execution versions

Attribution: `claude-5-migration`, `platform-release-notes`.

When migrating from 3.x to `claude-opus-5` or `claude-sonnet-5`, switch the text-editor tool's type to `text_editor_20250728` and name to `str_replace_based_edit_tool`, and remove calls to `undo_edit`. Set the code-execution tool type to `code_execution_20260521` for migrations to `claude-opus-5` or `claude-sonnet-5`, and use `code_execution_20250825` for a migration to `claude-haiku-4-5`.

In `text_editor_20250728`, set the optional `max_characters` parameter to control how much text a large-file view returns.

`code_execution_20260120` adds persistent REPL state and is the minimum for programmatic tool calling. `code_execution_20260521` exposes the 90-second limit per cell in the tool description, and both versions work without beta headers.

### Browser and computer toolsets

Attribution: `platform-release-notes`, `2026-10-anthropic-api-release-notes`.

Use `computer_toolset_20260801` in `tools` without a beta header and handle batches of actions in a turn. Zoom is enabled by default, and per-member options go in `configs`.

Use `browser_toolset_20260801` for an application-hosted browser with accessibility-tree and element references, form and tab actions, download reporting, and opt-in file uploads. Both browser and computer toolsets use identical `tools` entries on the direct API and Vertex AI, with support covering `claude-opus-4-8`, `claude-opus-5`, `claude-sonnet-5`, `claude-fable-5`, and `claude-mythos-5`.

Python SDK 1.12.0 and TypeScript SDK 0.132.0 add beta classes for application-hosted browser and computer tools. Subclass the toolset and implement one method per tool so the SDK can run the loop, apply browser URL and file policies, and invoke your approval callback. [SDK toolset guide](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-sdk)

### Computer-use compatibility by target and provider

Attribution: `2026-09-anthropic-api-release-notes`, `2026-10-anthropic-api-release-notes`, `2026-11-anthropic-api-release-notes`.

On the direct API and Google Cloud, `claude-opus-5-5` requires `computer_toolset_20260801`, and `claude-opus-5-5` and `claude-sonnet-5-5` reject `computer_20251124`. Bedrock accepts `computer_20251124` with `claude-opus-5-5`.

On `claude-haiku-5-5`, `computer_20250124` returns HTTP 400. Use `computer_toolset_20260801` on the direct API and GCP, or `computer_20251124` on Bedrock.

Use `computer_toolset_20260801` on `claude-fable-5-2` and `claude-mythos-5-2`. The older `computer_20251124` returns HTTP 400 except on Bedrock, where it still works.

### Forced tool choice and strict arguments

Attribution: `5.1`, `2026-09-anthropic-api-release-notes`.

`claude-fable-5-1` and `claude-mythos-5-1` reject `tool_choice` types `any` and `tool` with HTTP 400 `invalid_request_error` on Messages and token-counting requests. Use `auto` (the default) or `none`, with `strict: true` on tools called under `auto` when you need schema-valid arguments.

`claude-opus-5-5` and `claude-sonnet-5-5` return HTTP 400 for `tool_choice` types `any` and `tool`. Use `auto` with `strict: true` on the tool definition when you need schema-valid arguments.

### Advisor requests and compatible models

Attribution: `platform-release-notes`, `2026-09-anthropic-api-release-notes`, `2026-11-anthropic-api-release-notes`.

Send `anthropic-beta: advisor-tool-2026-03-01` to use the Messages advisor tool. Set `max_tokens` on its entry in `tools` to cap the advisor's output per call.

On `claude-sonnet-5-5`, the advisor tool rejects `claude-opus-4-8`, `claude-opus-4-7`, and `claude-sonnet-5` as advisors.

With `claude-fable-5-2` or `claude-mythos-5-2` as the executor, set the advisor's `model` to `claude-fable-5-2` or `claude-mythos-5-2` to avoid HTTP 400. Every executor that supports the advisor tool accepts Fable 5.2 as its advisor.

### Changing tools mid-conversation

Attribution: `claude-5-migration`, `2026-09-anthropic-api-release-notes`.

On `claude-opus-5`, send `anthropic-beta: mid-conversation-tool-changes-2026-07-01` to add or remove tools between turns while preserving prompt-cache hits for earlier turns.

On the direct API, send `anthropic-beta: inline-tools-2026-09-15` and put a full definition in a mid-conversation system message's `tool_addition` block to add a tool, change its schema, or upgrade a server tool while preserving the cached prefix. The same header supports adding and removing tools by reference.

```json
{
  "type": "tool_addition",
  "tool": {
    "type": "tool_definition",
    "definition": {
      "name": "lookup_store_hours",
      "input_schema": {
        "type": "object",
        "properties": {"store_id": {"type": "string"}},
        "required": ["store_id"]
      }
    }
  }
}
```

Also send `mcp-client-2026-09-15` to define an MCP toolset inline. Replay the response's `mcp_tool_listing` block to pin the tool list fetched for that server.

### Replaying tool history and argument strings

Attribution: `release-lifecycle`, `claude-5-migration`.

A Messages request can omit the top-level `tools` field even when its conversation history contains `tool_use` and `tool_result` blocks.

Model upgrades can change JSON escaping in serialized tool input, so decode arguments with a JSON parser before matching them. Starting with 4.5, tool argument strings preserve trailing newlines.

### Web search, fetch, filtering, and citations

Attribution: `4`, `claude-5-migration`, `platform-release-notes`.

Both version 4 models support a beta that lets them alternate between reasoning and tool calls, including web search, during extended thinking.

Keep web-fetch requests on a supported target such as `claude-sonnet-5`, or remove the tool when switching those requests to `claude-opus-5`.

Use `web_search_20260318` or `web_fetch_20260318` with `response_inclusion` to drop consumed result blocks from the API response. Web search and fetch also support code-execution-based filtering before results enter context, and code execution is free when used with either tool.

Send search results as citable content blocks on the direct API, Vertex AI, and Bedrock without `search-results-2025-06-09`.

## Tool-input streaming

### Per-tool eager input and legacy-header compatibility

Attribution: `fine-grained-tool-streaming`, `fine-grained-tool-streaming-2025-05-14`.

With any model, set `eager_input_streaming: true` on a user-defined tool in a streaming Messages request to receive its input without server-side buffering or JSON validation. An unset field defaults to buffered streaming and inherits opt-in from the legacy `fine-grained-tool-streaming-2025-05-14` beta header when present, and an explicit `false` selects buffered streaming even with that header.

```json
{
  "stream": true,
  "tools": [
    {
      "name": "save_text",
      "eager_input_streaming": true,
      "input_schema": {
        "type": "object",
        "properties": {"text": {"type": "string"}},
        "required": ["text"]
      }
    }
  ]
}
```

The API rejects a request that combines the `fine-grained-tool-streaming-2025-05-14` beta header with either a computer-use or a browser-use toolset entry. Remove the header and set `eager_input_streaming: true` on the user-defined tools that need it.

The per-tool `eager_input_streaming` opt-in also works on all documented hosted-provider APIs.

### Malformed or truncated tool input

Attribution: `fine-grained-tool-streaming`.

If the assembled input cannot be parsed, including when a `max_tokens` stop truncates it, send an error `tool_result` for the same `tool_use_id`. Use a JSON serializer to wrap the raw input under `INVALID_JSON` and pass the serialized string as `content`.

```python
import json

tool_result = {
    "type": "tool_result",
    "tool_use_id": tool_use_id,
    "is_error": True,
    "content": json.dumps({"INVALID_JSON": raw_input}),
}
```

### SDK accumulators

Attribution: `fine-grained-tool-streaming-update-2`, `streaming-messages`, `streaming-and-betas`.

The Go, Java, and Ruby SDKs can assemble tool input from streaming deltas with their stream accumulators. The helpers work with both buffered and eager tool-input streaming.

In Go, call `message.Accumulate(event)` for each event to build the complete `Message`. In Java, create an accumulator with `MessageAccumulator.create()` and call `accumulator.accumulate(event)` for each event.

Await `stream.Aggregate()` in C# or call `stream.accumulated_message` in Ruby to get the complete `Message`. In C#, pass a `MessageContentAggregator` to `CollectAsync()` to aggregate while handling events. With PHP's `createStream()`, assemble the message from the events yourself.

## Message stream events and recovery

### Thinking signatures and progress updates

Attribution: `streaming-and-betas`, `5.1`, `streaming-messages`.

With `thinking.display: "omitted"`, a thinking block streams a single delta of type `signature_delta` between `content_block_start` and `content_block_stop`. Save the delta's `signature` when assembling the block for replay.

With `anthropic-beta: thinking-display-updates-2026-08-18`, set `thinking.display` to `"updates"` to get user-facing status text in `thinking` blocks immediately before tool calls. In this mode, render non-empty thinking text as progress updates while reasoning stays hidden.

```json
{"thinking": {"type": "adaptive", "display": "updates"}}
```

With `thinking.display` set to `"updates"`, reasoning blocks stream a single `signature_delta` between their start and stop events. Only the progress updates emitted between tool calls produce `thinking_delta` events in this mode.

### Fallback boundaries and input transformations

Attribution: `streaming-and-betas`, `streaming-messages`.

Each server-side model switch streams a `fallback` block consisting solely of `content_block_start` and `content_block_stop` events with the same `index`.

With the `thinking-binding-controls-2026-08-01` beta header, read `input_transformations` from the `Message` inside `message_start`. After a mid-stream fallback, read the array again from the final `message_delta` for the serving model's entries.

### Web search results and final token usage

Attribution: `streaming-and-betas`, `streaming-messages`, `platform-release-notes`.

A web search `server_tool_use` block streams the query in `input_json_delta` chunks. Read the full `web_search_tool_result` payload from `content_block_start` and match its `tool_use_id` to the call's `id`.

Web search can increase the input token count after `message_start`. Use the final `message_delta.usage` for the updated `input_tokens` and the search count at `server_tool_use.web_search_requests` within that usage object.

Read `usage.output_tokens_details.thinking_tokens` for the thinking portion of billed output tokens. In streaming responses the breakdown appears only on the final `message_delta`.

### Resuming interrupted text

Attribution: `streaming-and-betas`.

On 4.6 and later, resume from the most recent text block by adding a `user` message with the received text and a continuation instruction, then starting a new stream. Recovery of unfinished blocks is limited to text.

```json
{"role": "user", "content": "Your previous response was interrupted and ended with \"The first step is to check the logs.\" Continue from where you left off."}
```

## Beta request headers

### CLI options, endpoint headers, and access errors

Attribution: `experimental-api-headers`.

Pass one comma-separated `--beta` option, as in `--beta feature1,feature2`. If you repeat the option, only the first value takes effect.

The SDK's `beta` namespace adds the required header automatically. For raw HTTP, send the matching `anthropic-beta` value on every request.

- `/v1/agents`, `/v1/sessions`, and `/v1/environments` use `managed-agents-2026-04-01`.
- `/v1/tunnels` uses `mcp-tunnels-2026-06-22`.
- `/v1/memory_stores` and its sub-resources use `agent-memory-2026-07-22`. Combining it with `managed-agents-2026-04-01` on a memory-store request returns HTTP 400.

A valid beta name still returns HTTP 400 if the organization lacks access to that beta.
