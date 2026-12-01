# MCP Adapters and Workflows

## Integrated adapter migration and configuration

### Python MCP package migration

LangChain 1.4 replaces `MultiServerMCPClient` from `langchain-mcp-adapters` with `MCPAdapter` from `langchain.mcp`. Install with `pip install "langchain[mcp]"` and use `await MCPAdapter(target).list_tools()` for tools ready to pass to `create_agent`. The adapter infers the transport from a URL, a local stdio script, an in-process server, a multiserver `MCPConfig`, or a `fastmcp.Client`. Importing the beta namespace raises `LangChainBetaWarning`.

### FastMCP minimum version

*Attribution: `2026-10-langchain-ai-langchain-release-notes`.*

LangChain 1.4.4 raises the FastMCP minimum to `4.0.11`. Update older FastMCP pins when upgrading the MCP integration.

### Integrated MCP authentication and tool metadata

The FastMCP-backed adapter supports bearer tokens, OAuth 2.1 with dynamic registration, and `httpx.Auth`, including per-user authentication in deployments. The tools returned by `list_tools()` carry server provenance and annotations such as `destructive_hint` under `tool.metadata["mcp"]`, which can inform approval decisions.

### Open MCP object arguments

*Attribution: `2026-09-langchain-ai-langchain-release-notes`.*

In 1.4.1, the MCP adapter preserves additional keys in tool arguments whose object schema allows them.

### MCP elicitation through graph interrupts

The integrated `MCPAdapter` turns a server's request for input during a tool call into a LangGraph `interrupt()`. Resume the run with the human response to continue the tool call.

## Standalone adapter connections and interceptors

### HTTP authentication for MCP servers

Put an `httpx.Auth` instance in the server's `auth` connection field to customize HTTP authentication.

```python
from httpx import BasicAuth
from langchain_mcp_adapters.client import MultiServerMCPClient

def connect_docs(url, username, password):
    return MultiServerMCPClient({
        "docs": {"transport": "http", "url": url, "auth": BasicAuth(username, password)},
    })
```

### Runtime-aware MCP tool interceptors

Register async `(request, handler)` functions with `MultiServerMCPClient(..., tool_interceptors=[...])`, with the first interceptor wrapping the rest. In an agent, `request.runtime` exposes the `ToolRuntime`, and `request.override(...)` can replace tool `args` or set HTTP `headers` before calling the handler.

```python
from langchain_mcp_adapters.interceptors import MCPToolCallRequest

async def set_search_language(request: MCPToolCallRequest, handler):
    if request.name == "search":
        language = request.runtime.context.language
        request = request.override(args={**request.args, "language": language})
    return await handler(request)
```

### Graph commands from MCP tool interceptors

Short-circuit a call by returning a `ToolMessage` with `tool_call_id=request.runtime.tool_call_id`. To update graph state or route execution, return a `langgraph.types.Command` and put the matching tool message in `update["messages"]`, as in `Command(update={"messages": [reply]}, goto="summarize")`.

## Tool results, resources, and prompts

### Structured MCP tool results

The adapter places the server's `structuredContent` in an `MCPToolArtifact` under `ToolMessage.artifact["structured_content"]`. To expose it to the model, have an interceptor serialize the raw result's `structuredContent` and append it to `result.content` as an `mcp.types.TextContent` block.

### Multimodal MCP tool results

Use `ToolMessage.content_blocks` to read standardized text and image blocks from a multipart MCP tool result. Image blocks can carry `url` or `base64` data.

### MCP resources

`await client.get_resources("docs", uris=["file:///guide.txt"])` returns `Blob` objects with the source URI in `blob.metadata["uri"]` and text available through `blob.as_string()`. Omit `uris` to load all resources, or use `langchain_mcp_adapters.resources.load_mcp_resources(session, uris=...)` with a managed session.

### MCP prompt templates

`await client.get_prompt("docs", "summarize", arguments={"topic": "installation"})` returns LangChain messages populated by the server's prompt template. For an open session, await `langchain_mcp_adapters.prompts.load_mcp_prompt(session, "summarize", arguments=...)`.

## Callbacks and elicitation

### MCP progress and logging callbacks

Pass `Callbacks` from `langchain_mcp_adapters.callbacks` as the client's `callbacks` argument. Both callbacks receive a `CallbackContext` with `server_name` and, during a tool call, `tool_name`.

```python
from langchain_mcp_adapters.callbacks import Callbacks

async def report_progress(progress, total, message, context):
    print(context.server_name, context.tool_name, progress, total, message)

async def report_log(params, context):
    print(context.server_name, params.level, params.data)

callbacks = Callbacks(on_progress=report_progress, on_logging_message=report_log)
```

### MCP elicitation

In a FastMCP tool, `await ctx.elicit(message=..., schema=Form)` requests user input against a Pydantic schema and exposes accepted values through `result.data`. Register the client's async handler with `Callbacks(on_elicitation=...)` and return `ElicitResult` with action `accept` and the submitted `content`, `decline` for skipped input, or `cancel` for a cancelled operation.

```python
from mcp.types import ElicitResult

def elicitation_handler(ask_user):
    async def on_elicitation(mcp_context, params, context):
        data = await ask_user(params.message, params.requestedSchema)
        if data is None:
            return ElicitResult(action="decline")
        return ElicitResult(action="accept", content=data)

    return on_elicitation
```
