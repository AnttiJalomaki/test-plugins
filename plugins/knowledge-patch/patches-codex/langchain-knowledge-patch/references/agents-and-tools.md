# Agents, Middleware, Tools, State, and Runtime

## Model selection and prompts

### Model routing and auto mode

*Attribution: `2026-11-langchain-ai-langchain-release-notes`.*

LangChain 1.5.0 adds agent middleware for model routing and auto mode. `ModelRouterMiddleware` is beta.

### LangSmith provider in the chat model factory

*Attribution: `1.3.15`.*

Use `init_chat_model(model_id, model_provider="langsmith")` to initialize a model through the LangSmith provider.

### Bedrock Mantle chat models

*Attribution: `2026-09-langchain-ai-langchain-release-notes`.*

In 1.4.3, `init_chat_model` supports chat models served through Bedrock Mantle.

### Standard reasoning-effort parameter

*Attribution: `1.3.15`.*

Chat model configuration can use the standard `reasoning_effort` parameter for models that support it.

### Cache settings on model fallback

*Attribution: `2026-09-langchain-ai-langchain-release-notes`.*

In 1.4.3, LangChain sanitizes cache settings when switching to a fallback model.

### JavaScript middleware request replacement

*Attribution: `1.0.0`.*

In `wrapModelCall`, call `handler(request.replace(model, tools))` to change the model and tool list for that call. Middleware can make that choice using `request.runtime.context` with the agent's `contextSchema`.

```typescript
import { createMiddleware } from "langchain";

const useModelWithoutTools = (model: string) =>
  createMiddleware({
    wrapModelCall: async (request, handler) =>
      handler(request.replace(model, [])),
  });
```

### Additive JavaScript system prompts

`createAgent` accepts a `SystemMessage` as `systemPrompt`, and `SystemMessage.concat` extends a system message. Strings and `SystemMessage` instances returned by `dynamicSystemPromptMiddleware` are merged into the existing prompt, so multiple middleware can add instructions.

### Agent names in parent graphs

Set `create_agent(..., name="research_assistant")` to give the agent a node identifier when adding it as a subgraph. Use letters, digits, underscores, or hyphens for names that pass provider validation.

## Structured output

### Model binding with structured output

Pass unbound chat models to `create_agent` when using `response_format`. Middleware that switches models with `request.override(model=...)` must also supply an unbound model so the agent can configure structured output.

### Agent-level strict structured output

In Python, pass `response_format=ProviderStrategy(schema=Answer, strict=True)` to `create_agent` for provider-enforced schema adherence on supported models. JavaScript's `providerStrategy` also exposes a `strict` option.

### JavaScript structured-output errors

*Attribution: `1.0.0`.*

The structured-output tool strategy's `handleErrors` option controls both schema parsing failures and responses that make multiple structured-output tool calls.

### Structured output across checkpointed turns

*Attribution: `1.3.15`.*

Checkpointed agents clear the previous turn's `structured_response` before producing the current turn's result.

### Structured output without a model profile

*Attribution: `2026-09-langchain-ai-langchain-release-notes`.*

In 1.4.3, the agent can select native structured output without a capability profile for the model family identified in the release notes. [1.4.3 release notes](https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.4.3)

## Tool discovery, execution, and runtime

### Runtime-discovered tools

Expose a discovered tool to the model through `request.override(tools=...)` in `wrap_model_call`. For execution, match the requested name in `wrap_tool_call` and pass the tool to the handler through `request.override(tool=...)`. Tools registered at agent creation can be filtered in the model hook alone.

```python
from langchain.agents import create_agent
from langchain.agents.middleware import AgentMiddleware
from langchain.tools import tool


@tool
def minutes_to_seconds(minutes: int) -> int:
    """Convert minutes to seconds."""
    return minutes * 60


class RuntimeTools(AgentMiddleware):
    def wrap_model_call(self, request, handler):
        return handler(request.override(tools=[*request.tools, minutes_to_seconds]))

    def wrap_tool_call(self, request, handler):
        if request.tool_call["name"] == minutes_to_seconds.name:
            return handler(request.override(tool=minutes_to_seconds))
        return handler(request)


def build_agent(model, static_tools):
    return create_agent(model, tools=static_tools, middleware=[RuntimeTools()])
```

### Injected tool runtime

Declare `runtime: ToolRuntime` from `langchain.tools` to receive `state`, `context`, `store`, `config`, `stream_writer`, and `tool_call_id` in an agent or `ToolNode` tool. The injected parameter is hidden from the model's schema. Keep `runtime` and `config` reserved for framework injection in tool signatures.

```python
from langchain.tools import ToolRuntime, tool


@tool
def count_messages(runtime: ToolRuntime) -> int:
    """Count messages in the current conversation."""
    return len(runtime.state["messages"])
```

### Custom state for tool-call middleware

*Attribution: `1.3.15`.*

Pass `state_schema` to `@wrap_tool_call` to declare the agent state fields used by a function-style tool hook.

```python
from langchain.agents import AgentState
from langchain.agents.middleware import wrap_tool_call
from langchain.messages import ToolMessage


class ToolState(AgentState, total=False):
    tools_enabled: bool


@wrap_tool_call(state_schema=ToolState)
def check_tool_access(request, handler):
    if request.state.get("tools_enabled", True):
        return handler(request)
    return ToolMessage(
        content="Tools are disabled.",
        tool_call_id=request.tool_call["id"],
    )
```

### ToolNode error handling

By default, `ToolNode` turns tool invocation errors into tool messages and re-raises errors from tool execution. Set `ToolNode(tools, handle_tool_errors=True)` to return an error message for either kind of failure. A string supplies a fixed message, an exception-type tuple selects which exceptions to catch, and a callable can format the message for its annotated exception type.

### Invalid tool call repair

*Attribution: `2026-09-langchain-ai-langchain-release-notes`.*

In 1.4.3, `create_agent` can repair invalid tool calls generated by the model.

### Tool-call limit termination

*Attribution: `1.3.15`.*

The `end` behavior of `ToolCallLimitMiddleware` terminates the run with any recorded tool calls paired with tool results.

### Tool emulation in tests

Add `LLMToolEmulator` to the agent's middleware to simulate tool execution with a model when testing the agent.

## Conversation summarization

### JavaScript token-triggered summarization

*Attribution: `1.0.0`.*

Set `trigger: { tokens: ... }` when adding `summarizationMiddleware` to summarize conversation history once it reaches a token threshold.

```typescript
import { summarizationMiddleware } from "langchain";

const summarize = (model: string) =>
  summarizationMiddleware({ model, trigger: { tokens: 500 } });
```

### Profile-aware summarization

*Attribution: `1.1.0`.*

The summarization middleware uses the chat model’s capability profile when evaluating its trigger and deciding how to summarize.

### History preservation on summarization failure

*Attribution: `1.3.15`.*

`SummarizationMiddleware` preserves the conversation history if the summary call fails.

### Retry on summary context overflow

*Attribution: `2026-10-langchain-ai-langchain-release-notes`.*

In 1.4.4, `SummarizationMiddleware` retries the summary step if the summary request itself exceeds the context window.

### Custom summarizer

*Attribution: `2026-10-langchain-ai-langchain-release-notes`.*

In 1.4.5, pass `summarizer=` to `SummarizationMiddleware` to supply custom summarization logic.

## Human approvals and edits

### Approval gate failures

*Attribution: `1.3.15`.*

A human-in-the-loop approval gate blocks the gated action if the approval check fails.

### Human edits to tool calls

*Attribution: `2026-09-langchain-ai-langchain-release-notes`.*

In 1.4.2, a human edit to a tool call preserves the original model-generated call in the conversation. The resulting `ToolMessage` includes a notice about the edit.

### Per-call approval interrupts

*Attribution: `2026-10-langchain-ai-langchain-release-notes`.*

In 1.4.6, human-in-the-loop middleware can opt in to a separate interrupt for each tool call that requires approval.

### Source metadata on approval tool messages

*Attribution: `2026-11-langchain-ai-langchain-release-notes`.*

In 1.5.2, the human-in-the-loop middleware adds source metadata to its synthetic tool messages so consumers can identify them.

## Moderation and PII

### JavaScript PII redaction middleware

*Attribution: `1.0.0`.*

Add `piiRedactionMiddleware` to the agent's `middleware` array to redact selected categories of sensitive data before the model call.

```typescript
import { piiRedactionMiddleware } from "langchain";

const redactPII = piiRedactionMiddleware({
  patterns: ["email", "phone", "ssn"],
});
```

### Public PII match import

*Attribution: `1.3.15`.*

Import `PIIMatch` with `from langchain.agents.middleware import PIIMatch` when writing a custom detector.

### Moderation of tool results

*Attribution: `1.1.0`.*

The content moderation middleware can check tool results alongside user input and model responses.

## Middleware tracing

### Public middleware trace policy

*Attribution: `1.3.15`.*

Middleware authors can configure tracing through the public `AgentMiddleware.trace_policy` attribute.

### Refusal middleware trace inputs

*Attribution: `2026-11-langchain-ai-langchain-release-notes`.*

Starting in 1.4.10, `ModelRefusalMiddleware` omits its inputs from traces.
