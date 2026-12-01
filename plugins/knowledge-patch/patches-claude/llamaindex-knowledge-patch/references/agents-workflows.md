# Agents and workflows

Source batches: `llamaindex-v0.11-v0.12-api`, `0.14.24`, `2026-09-llamaindex-python-release-notes`, `llamaindex-agents-workflows`, `2026-11-llamaindex-python-release-notes`.

## Choose and maintain agent memory

### Agent memory deprecations

Later documentation recommends `Memory` for new agents and marks `ChatMemoryBuffer`, `ChatSummaryMemoryBuffer`, and `VectorMemory` as deprecated.

### Custom asynchronous chat stores (0.14.24)

`Memory` accepts any `AsyncDBChatStore` implementation, including application-provided stores.

### Multiblock chat history (0.14.24)

Chat history writes retain all blocks in a message.

### Streaming response text in memory (0.14.24)

The streaming chat response exposes its accumulated text when the response is written to memory.

### Fact memory condensation (0.14.24)

The `FactExtractionMemoryBlock` condense prompt requests a full snapshot of retained facts. Use the condensed result as a replacement snapshot.

## Define and execute tools

### Variadic parameters in tool schemas (0.14.24)

Generated tool schemas exclude `*args` and `**kwargs` from the list of required inputs.

### Failed function tools run once per invocation

Core 0.14.25 skips automatic retries when a function tool fails. Handle transient failures explicitly if a tool needs retries.

## Build workflow steps and inject dependencies

### Standalone Workflows package

Install `llama-index-workflows` to use the standalone import below. `llama-index-core` includes a compatible dependency and keeps `llama_index.core.workflow` available.

```python
import workflows
```

### Finite event batches

A workflow step can return a list of typed events to dispatch a finite batch. A downstream step can consume the collected results together.

### Shared state within a workflow run

Steps in the same run share an asynchronous key/value store at `ctx.store`. Use the store's edit pattern for coordinated updates when steps run concurrently.

```python
await ctx.store.set("attempt", 1)
attempt = await ctx.store.get("attempt")
```

### Workflow resource factories

Use workflow resources to inject dependencies such as clients, indexes, or models. Resource factories support dependency validation and let tests supply replacements while the context store holds serializable run state.

### Event graph validation

Workflows validate the event graph inferred from step annotations before execution. Call `workflow.validate()` in tests or at startup to catch routing issues such as events with no producer or consumer.

### Agent-level structured output in workflows (0.14.24)

`AgentWorkflow` honors `output_cls` and `structured_output_fn` configured on the agent.

## Exchange AG-UI messages and producer content

### AG-UI tool result IDs (0.14.24)

Supply the matching `tool_call_id` on tool result messages. AG-UI raises `ValueError` when the ID is missing.

### AG-UI frontend tool result history

`llama-index-protocols-ag-ui` 0.4.0 persisted frontend tool messages in conversation history. `llama-index-protocols-ag-ui` 0.5.0 excludes frontend tool results from server-side conversation history. Applications that need to retain those results must store them separately.

### Multimodal AG-UI input (0.14.24)

AG-UI user messages can carry images, audio, video, and documents.

### AG-UI 1.0 producer content

`llama-index-protocols-ag-ui` 0.6.0 converts producer content using the AG-UI 1.0 protocol. Clients that consume this content should handle the 1.0 format.
