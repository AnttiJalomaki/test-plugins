# Anthropic Integration

## Schemas and tool definitions

### Native schema enforcement

On supported models with `langchain-anthropic>=1.1.0`, use `model.with_structured_output(Schema, method="json_schema")` for native JSON schema output. The default method uses function calling. For ordinary tool calls, `model.bind_tools(tools, strict=True)` enforces the tool input schema and rejects unsupported schema features with HTTP 400.

### Tool input examples

Pass representative argument dictionaries in `@tool(extras={"input_examples": [...]})` to show the model how to populate a tool's parameters.

```python
from langchain.tools import tool

@tool(extras={"input_examples": [{"city": "Seattle", "units": "metric"}]})
def forecast(city: str, units: str) -> str:
    """Get a forecast for the given city and units."""
    return f"Clear skies in {city} ({units})."
```

### Client-side built-in tool definitions

Attach a native definition through `@tool(extras={"provider_tool_definition": tool_spec})` and pass the decorated executor to `create_agent`. For example, the memory definition is `{"type": "memory_20250818", "name": "memory"}`. When binding the native definition directly, execute `response.tool_calls` in the application and return a `ToolMessage` with the matching `tool_call_id`. Binding a built-in beta tool adds its required beta header automatically.

### Deferred tool discovery

Bind `{"type": "tool_search_tool_regex_20251119", "name": "tool_search_tool_regex"}` or the BM25 variant with type `tool_search_tool_bm25_20251119` and name `tool_search_tool_bm25`. Include the actual tools in the same list and set `@tool(extras={"defer_loading": True})` on each tool that should load only after discovery.

## Response effort and streaming

### Provider-specific response effort

`ChatAnthropic(effort="medium", ...)` sets response effort on supported models. Omitting `effort` uses the same behavior as `"high"`. The available settings include `"low"`, `"medium"`, and `"high"`, with `"max"` restricted to models that support it.

### Fine-grained tool argument streaming

Initialize `ChatAnthropic` with `betas=["fine-grained-tool-streaming-2025-05-14"]` to receive `input_json_delta` blocks in `chunk.content`. Assemble each call's `partial_json` fragments before decoding and handle incomplete JSON if generation ends at the token limit.

### Token usage during streaming

Streaming includes usage chunks by default. Set `stream_usage=False` on `ChatAnthropic` or pass it to `.stream()` to omit those chunks.

### Counting tool definitions in a request

Pass `tools=[...]` to `ChatAnthropic.get_num_tokens_from_messages(messages, tools=[...])` to include tool definitions in the count from the server's token-counting API.

## Code execution, retrieval, and remote tools

### Programmatic calls from code execution

With `langchain-anthropic>=1.3.0`, initialize the model with `betas=["advanced-tool-use-2025-11-20"]`. Pass `{"type": "code_execution_20250825", "name": "code_execution"}` alongside tools decorated with `@tool(extras={"allowed_callers": ["code_execution_20250825"]})` so code running in the container can call those tools. Set `reuse_last_container=True` on the model to carry container IDs forward from prior responses.

### Files in server-side code execution

Bind `{"type": "code_execution_20250825", "name": "code_execution"}` with `langchain-anthropic>=1.0.3`. Upload with `client.beta.files.upload(file=...)` and put `{"type": "container_upload", "file_id": uploaded.id}` in the user message content. For downloads, look for file IDs in `block["content"]["content"]` inside `bash_code_execution_tool_result` blocks and pass each ID to `client.beta.files.download(file_id)`.

### Server-side web retrieval

Bind `{"type": "web_fetch_20250910", "name": "web_fetch", "max_uses": 3}` to retrieve the contents of a specified page or PDF, or bind `{"type": "web_search_20250305", "name": "web_search", "max_uses": 3}` for search. Both tools can ground responses with citations.

### Server-side remote MCP

Configure `mcp_servers=[{"type": "url", "url": server_url, "name": "docs"}]` on `ChatAnthropic`, then pass `tools=[{"type": "mcp_toolset", "mcp_server_name": "docs"}]` to the invocation or agent. The toolset name must match the server entry. Set `authorization_token` in that entry when the server requires authentication.

### Citable documents and retrieval results

Set `"citations": {"enabled": True}` on a user message's `document` block or on a `search_result` block in a user message or tool result. Read the resulting `citations` on text blocks in `response.content`. A retrieval tool can return a list of blocks in this format.

```python
return [{
    "type": "search_result",
    "title": "Leave policy",
    "source": "Employee handbook",
    "content": [{"type": "text", "text": "Submit leave requests in the HR portal."}],
    "citations": {"enabled": True},
}]
```

## Caching and context management

### Prompt cache placement and lifetime

Apply `cache_control={"type": "ephemeral"}` at invocation time, on a content block, or inside a tool's `extras`. In a conversation, mark the last content block of the latest user message so the next request can reuse the longest cached prefix. For a one-hour lifetime, enable `betas=["extended-cache-ttl-2025-04-11"]` and mark the block with `{"type": "ephemeral", "ttl": "1h"}`. Read hits and writes through `response.usage_metadata["input_token_details"]` using `cache_read` and `cache_creation`.

### Clearing old tool results

On `ChatAnthropic`, set `betas=["context-management-2025-06-27"]` and `context_management={"edits": [{"type": "clear_tool_uses_20250919"}]}` to clear old tool results from the provider's context. This configuration requires `langchain-anthropic>=0.3.21`.

### Automatic context compaction

With `langchain-anthropic>=1.3.0` and a supported model, set `betas=["compact-2026-01-12"]` and configure the edit below as `context_management`. Preserve the returned compaction blocks in the message history sent on subsequent turns.

```python
context_management = {
    "edits": [{"type": "compact_20260112", "trigger": {"type": "input_tokens", "value": 50000}}],
}
```
