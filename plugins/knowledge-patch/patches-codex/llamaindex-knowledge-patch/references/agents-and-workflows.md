# Agents and Workflows

## Memory and chat history

### Agent memory deprecations

Source batch: `llamaindex-v0.11-v0.12-api`.

Later documentation recommends `Memory` for new agents and marks `ChatMemoryBuffer`, `ChatSummaryMemoryBuffer`, and `VectorMemory` as deprecated.

### Multiblock chat history

Source batch: `0.14.24`.

Chat history writes retain all blocks in a message.

### Streaming response text in memory

Source batch: `0.14.24`.

The streaming chat response exposes its accumulated text when the response is written to memory.

### Fact memory condensation

Source batch: `0.14.24`.

The `FactExtractionMemoryBlock` condense prompt requests a full snapshot of retained facts. Use the condensed result as a replacement snapshot.

### Custom asynchronous chat stores

Source batch: `0.14.24`.

`Memory` accepts any `AsyncDBChatStore` implementation, including application-provided stores.

## Workflow configuration and execution

### Standalone Workflows package

Source batch: `llamaindex-v0.11-v0.12-api`.

Install `llama-index-workflows` to use the standalone import below. `llama-index-core` includes a compatible dependency and keeps `llama_index.core.workflow` available.

```python
import workflows
```

### Agent-level structured output in workflows

Source batch: `0.14.24`.

`AgentWorkflow` honors `output_cls` and `structured_output_fn` configured on the agent.

### Finite event batches

Source batch: `llamaindex-agents-workflows`.

A workflow step can return a list of typed events to dispatch a finite batch. A downstream step can consume the collected results together.

### Shared state within a workflow run

Source batch: `llamaindex-agents-workflows`.

Steps in the same run share an asynchronous key/value store at `ctx.store`. Use the store's edit pattern for coordinated updates when steps run concurrently.

```python
await ctx.store.set("attempt", 1)
attempt = await ctx.store.get("attempt")
```

### Workflow resource factories

Source batch: `llamaindex-agents-workflows`.

Use workflow resources to inject dependencies such as clients, indexes, or models. Resource factories support dependency validation and let tests supply replacements while the context store holds serializable run state.

### Event graph validation

Source batch: `llamaindex-agents-workflows`.

Workflows validate the event graph inferred from step annotations before execution. Call `workflow.validate()` in tests or at startup to catch routing issues such as events with no producer or consumer.

## Function tools

### Variadic parameters in tool schemas

Source batch: `0.14.24`.

Generated tool schemas exclude `*args` and `**kwargs` from the list of required inputs.

### Failed function tools run once per invocation

Source batch: `2026-09-llamaindex-python-release-notes`.

Core 0.14.25 skips automatic retries when a function tool fails. Handle transient failures explicitly if a tool needs retries.

## AG-UI protocol and conversation history

### AG-UI tool result IDs

Source batch: `0.14.24`.

Supply the matching `tool_call_id` on tool result messages. AG-UI raises `ValueError` when the ID is missing.

### AG-UI frontend tool result history

Source batch: `2026-09-llamaindex-python-release-notes`.

`llama-index-protocols-ag-ui` 0.4.0 persisted frontend tool messages in conversation history. `llama-index-protocols-ag-ui` 0.5.0 excludes frontend tool results from server-side conversation history. Applications that need to retain those results must store them separately.

### Multimodal AG-UI input

Source batch: `0.14.24`.

AG-UI user messages can carry images, audio, video, and documents.

### AG-UI 1.0 producer content

Source batch: `2026-11-llamaindex-python-release-notes`.

`llama-index-protocols-ag-ui` 0.6.0 converts producer content using the AG-UI 1.0 protocol. Clients that consume this content should handle the 1.0 format.
