# Execution and routing

## Node types and runtime context

### Typing JavaScript nodes and routers

For a node defined outside the builder, `typeof State.Node` is shorthand for `GraphNode<typeof State>`. Use the `InputSchema` and `Nodes` type parameters to constrain destinations for nodes returning a `Command` and for conditional-edge routers.

```ts
import { Command, END, type ConditionalEdgeRouter, type GraphNode } from "@langchain/langgraph";

type Routing = { InputSchema: typeof State; Nodes: "review" };
const choose: ConditionalEdgeRouter<Routing> = (state) =>
  state.steps.length > 0 ? "review" : END;
const sendToReview: GraphNode<Routing> = () => new Command({ goto: "review" });
```

### Typed runtime context in JavaScript

Pass the context schema as the second argument to `StateGraph`, supply its value in the invocation's `context` option, and read it from the node's `config.context`.

```ts
import { START, StateGraph } from "@langchain/langgraph";

const Context = z.object({ userId: z.string() });
const graph = new StateGraph(State, Context)
  .addNode("recordUser", (_state, config) => ({
    steps: config.context?.userId ?? "anonymous",
  }))
  .addEdge(START, "recordUser")
  .compile();

await graph.invoke({}, { context: { userId: "123" } });
```

### Execution information in Python nodes

Accept a `runtime: Runtime` argument using `Runtime` from `langgraph.runtime` to read `runtime.execution_info.thread_id`. The runtime also exposes `runtime.heartbeat` for refreshing an idle timeout.

### Retry attempts and server identity

In Python, `runtime.execution_info.node_attempt` starts at 1 and `node_first_attempt_time` stays fixed across retries. JavaScript exposes the corresponding fields as `runtime.executionInfo.nodeAttempt` and `nodeFirstAttemptTime`, along with `threadId`, `runId`, `checkpointId`, `checkpointNs`, and `taskId`. On Agent Server, `runtime.server_info` in Python or `runtime.serverInfo` in JavaScript provides the assistant ID, graph ID, and custom-auth user if present. Guard the server info access when running locally.

## Tracing and node diagnostics

### Per-node tracing policy (1.2.11)

Python's `StateGraph.add_node()` accepts `trace_policy=` to configure tracing for the node being registered.

```python
builder.add_node("review", review, trace_policy=policy)
```

### Node metadata

For execution diagnostics, read `langgraph_node`, `langgraph_triggers`, `langgraph_path`, and `langgraph_checkpoint_ns` from the node's `config["metadata"]` in Python or `config.metadata` in JavaScript.

### Tool names in graph metadata (2026-10-langgraph-release-notes)

In 1.2.19, the graph node metadata for a `ToolNode` includes the names of its configured tools.

## Retries, timeouts, recovery, and draining

### Default retry filters

Python's default retry filter excludes `OSError`, `RuntimeError`, `ValueError`, `TypeError`, `ArithmeticError`, `ImportError`, `LookupError`, `NameError`, `SyntaxError`, `ReferenceError`, `StopIteration`, and `StopAsyncIteration`. For HTTP status errors from libraries such as `requests` and `httpx`, it retries only 5xx responses. The JavaScript default excludes `TypeError`, `SyntaxError`, and `ReferenceError`.

### Python per-attempt node timeouts

In LangGraph 1.2+, pass `timeout=` when registering an async node. Seconds or a `timedelta` set a run limit, and `TimeoutPolicy` can set both run and idle limits. Each attempt gets its own timer, and a timed-out attempt discards its buffered writes and raises `NodeTimeoutError` (a subclass of `TimeoutError`) for the retry policy to handle.

```python
from langgraph.types import TimeoutPolicy

builder.add_node("fetch", fetch, timeout=TimeoutPolicy(run_timeout=60, idle_timeout=15))
```

### Python node error handlers

In LangGraph 1.2+, register `error_handler=` on a node to handle a failure after its retries are exhausted. The handler receives state and a `NodeError` and can return a `Command` to update state and route to recovery.

```python
from langgraph.errors import NodeError
from langgraph.types import Command

def recover(state: State, error: NodeError) -> Command:
    return Command(update={"status": str(error.error)}, goto="finalize")

builder.add_node("fetch", fetch, error_handler=recover)
```

### Python graph-wide node defaults

In LangGraph 1.2+, `StateGraph.set_node_defaults()` supplies `retry_policy`, `timeout`, `cache_policy`, and `error_handler` at compile time. Per-node settings take precedence and each subgraph needs its own defaults. Error-handler nodes get the retry and timeout defaults, while cache and handler defaults apply only to regular nodes.

### Python drain status

In LangGraph 1.2+, use `runtime.drain_requested` to skip expensive work once a run has been asked to drain. `runtime.drain_reason` carries the optional reason passed to `RunControl.request_drain()`.

## Caching and checkpointed tasks

### JavaScript node caching

Set `cachePolicy` when registering a node and provide a cache at compile time. The policy's optional `keyFunc` derives a key from the node input, and `ttl` is measured in seconds and defaults to no expiration.

```ts
import { InMemoryCache } from "@langchain/langgraph-checkpoint";

builder.addNode("lookup", lookup, { cachePolicy: { ttl: 30 } });
const graph = builder.compile({ cache: new InMemoryCache() });
```

### Checkpointing cached node results (2026-10-langgraph-release-notes)

In 1.2.15, cache hits persist node writes to the checkpoint just as running the node would.

### Checkpointed tasks inside nodes

Graph API nodes can call Functional API tasks, and a checkpointer lets the node reuse completed task results on resume. Keep task and interrupt calls in the same order before the resume point so replay retrieves the intended values.

## Routing, tools, and fan-in

### Shared state updates from a subgraph

When a subgraph returns a `Command` targeting `Command.PARENT`, define a reducer in the closest parent for each updated key that both schemas declare.

### Tool routing with `Command`

A `goto` returned by a tool schedules its destination alongside any static outgoing edges from the calling node. Use tool-driven routing alone when the tool should choose the next node.

### JavaScript tool-call identity

When a tool returns a `Command` with a tool result in its message update, set the result's `tool_call_id` to `runtime.toolCall.id` so it matches the call that produced it.

### State for tools dispatched with Send (2026-11-langgraph-release-notes)

In LangGraph 1.2.23 and `langgraph-prebuilt` 1.1.3, tool calls dispatched with `Send` receive the same graph state they would receive through an edge to `ToolNode`.

### Deferred fan-in

Register a Python node with `builder.add_node("collect", collect, defer=True)` so that, once triggered, it waits for pending tasks to finish. This lets a collector run once after branches of unequal length finish.

## Recursion and clean exits

### Recursion limit and step metadata

Python 1.0.6 raised the default recursion limit to 1,000 super-steps. Read the current step in a node from `config["metadata"]["langgraph_step"]` in Python or `config.metadata?.langgraph_step` in JavaScript.

### Returning state near the recursion limit

Annotate a Python state field with `RemainingSteps` and route to `END` while enough steps remain to exit the loop cleanly.

```python
from langgraph.graph import END
from langgraph.managed.is_last_step import RemainingSteps

class State(TypedDict):
    remaining_steps: RemainingSteps

def route(state: State):
    return END if state["remaining_steps"] <= 2 else "work"

builder.add_conditional_edges("check", route, ["work", END])
```

## Graph visualization

### JavaScript Mermaid PNG output

Get the drawable graph with `getGraphAsync()`. Its `drawMermaidPng()` renders through Mermaid.ink and returns a blob.

```ts
import { writeFile } from "node:fs/promises";

const drawable = await graph.getGraphAsync();
const png = await drawable.drawMermaidPng();
await writeFile("graph.png", new Uint8Array(await png.arrayBuffer()));
```
