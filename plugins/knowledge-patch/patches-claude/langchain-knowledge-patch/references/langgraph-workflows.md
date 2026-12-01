# LangGraph State, Execution, and Streaming

## State and checkpoint compatibility

### JavaScript LangGraph state schemas

Pass a `StateSchema` built from Standard JSON Schema-compatible validators to `StateGraph`. Use `ReducedValue` for fields with separately typed reducer inputs, `MessagesValue` for chat history, and `UntrackedValue` for transient fields excluded from checkpoints. The schema exposes `.State` and `.Update` types, and standalone functions can use `GraphNode<typeof State>` and `ConditionalEdgeRouter<typeof State>`.

```typescript
import { END, MessagesValue, ReducedValue, START, StateGraph, StateSchema } from "@langchain/langgraph";
import { z } from "zod";

const State = new StateSchema({
  messages: MessagesValue,
  tags: new ReducedValue(z.array(z.string()).default(() => []), {
    inputSchema: z.string(),
    reducer: (tags, tag) => [...tags, tag],
  }),
});

const graph = new StateGraph(State)
  .addNode("tag", () => ({ tags: "ready" }))
  .addEdge(START, "tag")
  .addEdge("tag", END)
  .compile();
```

### Delta checkpoint compatibility

`DeltaChannel` stores incremental writes, and `snapshot_frequency=K` saves a full snapshot every `K` steps. Deep Agents 0.6 uses this format for messages and files. Before downgrading, migrate persisted threads with [`delta-channel-dump`](https://github.com/langchain-ai/langgraph/tree/main/examples/delta-channel-dump) or discard them, since older releases cannot reconstruct delta checkpoints.

## Node execution and recovery

### Python LangGraph node timeouts

On async nodes, pass `timeout=TimeoutPolicy(run_timeout=30, idle_timeout=5)` to `StateGraph.add_node` for a 30-second per-attempt limit and a 5-second idle limit that resets on progress. A `NodeTimeoutError` clears writes from that attempt before the retry policy runs.

### Python LangGraph node recovery

Pass `error_handler=recover` to `StateGraph.add_node` to handle a node failure after its retries are exhausted. The handler receives a `NodeError` and can return `Command(update=..., goto=...)` to write state and route to a recovery node.

### Graceful LangGraph shutdown

Call `RunControl.request_drain()` from any thread to stop after the current superstep and save a resumable checkpoint. The run raises `GraphDrained` and can resume with the same configuration.

## Streaming and invocation results

### Python LangGraph v2 stream and invoke results

Pass `version="v2"` to `stream` or `astream` for `StreamPart` dictionaries with `type`, `ns`, and `data` fields for each mode. With the same option, `invoke` and `ainvoke` return `GraphOutput` with `.value` and `.interrupts`. Invocation values and `"values"` stream data are coerced to the declared Pydantic or dataclass type.

### Python v3 event stream projections

LangGraph 1.2, LangChain 1.3 agents, and Deep Agents 0.6 support the beta `stream_events(..., version="v3")` and `astream_events(..., version="v3")` protocols. The returned run exposes `.values`, `.messages`, `.lifecycle`, and `.subgraphs`. The `.messages` projection yields one `ChatModelStream` per model call, with separate projections for text, reasoning, tool calls, and usage.

### Internal middleware model calls in event streams

Source batch: `1.3.15`.

The streaming `messages` projection omits model calls made internally by middleware.

### Streaming tool call deltas

Source batch: `2026-10-langchain-ai-langchain-release-notes`.

The stream consumers updated in 1.4.7 read `tool-call-delta` entries, which carry incremental tool call data.

### Async streaming on Python 3.10

For `stream_mode="messages"`, accept the graph's `RunnableConfig` in your async node and forward it to `await model.ainvoke(messages, config=config)` so the streaming callbacks reach the model. For `stream_mode="custom"`, declare `writer: StreamWriter` using `langgraph.types.StreamWriter` in the async node signature and call `writer(payload)` to emit an update.

### Resumable LangGraph.js streams

Set `reconnectOnMount: true` on the React streaming hook to resume an active stream after a page reload or dropped connection.

### LangGraph.js interrupts in graph results

Read interrupts directly from the result of `.invoke()` and from chunks emitted in `"values"` stream mode.
