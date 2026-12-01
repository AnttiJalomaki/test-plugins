# OpenAI Integration

## Tool arguments, structured answers, and discovery

### Raw-string tools with grammars

With `langchain-openai>=0.3.29`, use `custom_tool` for a single free-form string argument in a Responses API agent. Constrain the string with `format` using `regex` or `lark`. A raw call appears as `custom_tool_call` in `response.content`, with the input under `__arg1` in the normalized `response.tool_calls` entry.

```python
from langchain_openai import custom_tool

@custom_tool(format={"type": "grammar", "syntax": "regex", "definition": "[0-9]{5}"})
def lookup_zip(zip_code: str) -> str:
    """Look up a five-digit ZIP code."""
    return zip_code
```

### Structured answers alongside tool calls

Bind ordinary tools and a Pydantic output schema together with `llm.bind_tools([lookup], response_format=Answer, strict=True)`. A turn can return `response.tool_calls` or a structured answer in `response.additional_kwargs["parsed"]`.

### Server-side tool search

With `langchain-openai>=1.1.11`, add `{"type": "tool_search"}` alongside tools marked with `@tool(extras={"defer_loading": True})` in a Responses API agent. Discovery can return a tool definition and a call to that tool in the same response.

### Client-executed tool search

Set `"execution": "client"` on the `tool_search` definition and supply its search description and parameter schema. When a `tool_search_call` appears in `response.content`, use its `arguments` to select tools and return their flattened function definitions in a `HumanMessage` with this content. In an agent, an `after_model` hook with `@hook_config(can_jump_to=["model"])` can append that message and jump back to the model.

```python
from langchain.messages import HumanMessage

search_result = HumanMessage(content=[{
    "type": "tool_search_output",
    "execution": "client",
    "call_id": search_call["call_id"],
    "status": "completed",
    "tools": tool_definitions,
}])
```

## Provider tools and their results

### Web search citations

Pass `tools=[{"type": "web_search_preview"}]` to `llm.invoke(...)`. Read citations in the text blocks’ `annotations` in `response.content_blocks`, where each web citation includes a URL and text offsets.

### File search results

Bind `{"type": "file_search", "vector_store_ids": [store_id]}` to search an existing managed vector store. Set `include=["file_search_call.results"]` on `ChatOpenAI` to request the retrieved results, and read cited filenames and file IDs from text block annotations under `title` and `extras["file_id"]`.

### Generated image blocks

With `langchain-openai>=0.3.19`, bind `{"type": "image_generation"}` and decode the image data from a returned content block.

```python
from base64 import b64decode

response = llm.bind_tools([{"type": "image_generation"}]).invoke("Draw a sunflower.")
image = next(block for block in response.content_blocks if block["type"] == "image")
image_bytes = b64decode(image["base64"])
```

### Computer-use screenshot results

Reply to a `computer_call` from `response.content` with a screenshot `ToolMessage` whose `tool_call_id` is the block’s `call_id`. Set `additional_kwargs={"type": "computer_call_output"}` to serialize the screenshot as a computer-use result.

```python
from langchain.messages import ToolMessage

screenshot_result = ToolMessage(
    content=f"data:image/png;base64,{screenshot_base64}",
    tool_call_id=computer_call["call_id"],
    additional_kwargs={"type": "computer_call_output"},
)
```

### Code interpreter container reuse

Bind `{"type": "code_interpreter", "container": {"type": "auto"}}` to create a container. To reuse it, read `block["extras"]["container_id"]` from the `code_interpreter_call` block in `response.content` and bind `{"type": "code_interpreter", "container": container_id}`. Set `include=["code_interpreter_call.outputs"]` on `ChatOpenAI` to request execution outputs.

### Remote MCP approvals

Set `"require_approval": {"always": {"tool_names": ["update_record"]}}` in an `mcp` tool definition to request approval for selected tools. After reviewing an `mcp_approval_request` in `response.content`, send an `mcp_approval_response` in a user message and continue the same response chain.

```python
llm_with_mcp.invoke(
    [{"role": "user", "content": [{
        "type": "mcp_approval_response",
        "approval_request_id": approval_request["id"],
        "approve": approved,
    }]}],
    previous_response_id=response.response_metadata["id"],
)
```

## Conversation continuation, compaction, and caching

### Automatic response-ID continuation

Set `ChatOpenAI(model=model_id, use_previous_response_id=True)` and keep passing the message history. The integration uses the last response ID as `previous_response_id` and sends only the messages after that response. Prior input still counts toward billing.

### Server-side context compaction

Set `context_management=[{"type": "compaction", "compact_threshold": 100_000}]` on `ChatOpenAI` to compact the conversation at a token threshold. Keep returned `compaction` blocks when passing history forward. You can drop messages before the latest compaction item.

### Prompt cache key defaults

Set `model_kwargs={"prompt_cache_key": "support-v1"}` on `ChatOpenAI` for a default key and override it per request with `llm.invoke(messages, prompt_cache_key="support-es-v1")`. Cache hits still require an exact prompt-prefix match.

## PDF and audio messages

### Filenames on PDF inputs

Include a top-level `filename` on a standard base64 PDF block sent to `ChatOpenAI`, for example `{"type": "file", "mime_type": "application/pdf", "base64": pdf_base64, "filename": "report.pdf"}`.

### Audio output and replay

For a model that supports generated audio, set `model_kwargs={"modalities": ["text", "audio"], "audio": {"voice": "alloy", "format": "wav"}}` on `ChatOpenAI`. Read the base64 data and transcript from `response.additional_kwargs["audio"]`, and pass the response back in the history before the audio’s `expires_at` timestamp.

## Response handling, token counting, and moderation

### Reasoning item boundaries

*Attribution: `openai-1.5.2`.*

When a response contains multiple reasoning items, the chat integration preserves their boundaries so callers can process each item separately.

### Gateway metadata from response headers

*Attribution: `openai-1.5.2`.*

The chat integration extracts gateway metadata from response headers when those headers are present.

### Token counting for o-series models

*Attribution: `openai-1.5.2`.*

Use the chat model's `get_num_tokens_from_messages(messages)` to estimate token usage for a message history with an o-series model.

### JavaScript model-level moderation

Set `moderateContent` on `ChatOpenAI` in `@langchain/openai` 1.2 to enable content moderation in the model integration.
