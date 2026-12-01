# Streaming and interrupts

## Stream migration and transports

### JavaScript server-sent event encoding (langgraph-v1)

The low-level `toLangGraphEventStream` helper was removed. For an HTTP handler that previously used `toLangGraphEventStreamResponse`, select SSE directly on `graph.stream` and use the returned stream as the response body.

```typescript
const stream = await graph.stream(input, {
  encoding: "text/event-stream",
  streamMode: ["values", "messages"],
});
return new Response(stream, {
  headers: { "Content-Type": "text/event-stream" },
});
```

### React stream transports (langgraph-v1)

Pass a transport to `useStream` to change how the hook connects. `FetchStreamTransport` takes the endpoint as `apiUrl`.

```typescript
const stream = useStream({
  transport: new FetchStreamTransport({ apiUrl: "http://localhost:2024" }),
});
```

## Event projections, private channels, and nested output

### Interrupts in v3 event streams

In Python, reading `stream.output` drives `graph.stream_events(..., version="v3")` to the end of the run and returns its output. Check `stream.interrupted` and `stream.interrupts` after the run, then open a new stream with `Command(resume=...)` on the same thread for each pause.

```python
from langgraph.types import Command

stream = graph.stream_events(inputs, config=config, version="v3")
while True:
    output = stream.output
    if not stream.interrupted:
        break
    answer = review(stream.interrupts[0].value)
    stream = graph.stream_events(Command(resume=answer), config=config, version="v3")
```

In Python and JavaScript, the v3 stream exposes state snapshots through `stream.values` and token deltas through each streamed message's `text` projection. Read nested messages from the `messages` projection of each entry in `stream.subgraphs`.

### Filtering private channels from streamed values

Values streaming includes private state channels by default, even when the graph's output schema omits them. Pass `output_keys` in Python or `outputKeys` in JavaScript to select the channels exposed in each snapshot.

```python
stream = graph.stream_events(inputs, version="v3", output_keys=["graph_output"])
for snapshot in stream.values:
    print(snapshot)
```

```ts
const stream = await graph.streamEvents(inputs, { version: "v3", outputKeys: ["graphOutput"] });
for await (const snapshot of stream.values) {
  console.log(snapshot);
}
```

### Nested state in v3 event streams

Python's `stream.subgraphs` exposes each nested run's `graph_name`, `path`, and `values` projection. In JavaScript, set `subgraphs: true` on `streamEvents` to include nested output.

```python
stream = graph.stream_events(inputs, version="v3")
for child in stream.subgraphs:
    for snapshot in child.values:
        print(child.graph_name, child.path, snapshot)
```

```ts
const stream = await graph.streamEvents(inputs, { version: "v3", subgraphs: true });
for await (const snapshot of stream.values) {
  console.log(snapshot);
}
```

### Raw Python v3 update events

Iterate the v3 event stream directly for node updates. For `updates` events, `params.namespace` identifies the emitting graph as an array of path segments, with `[]` for the root. `params.data` contains the update keyed by node name.

```python
for event in graph.stream_events(inputs, version="v3"):
    if event["method"] == "updates":
        params = event["params"]
        print(params["namespace"], params["data"])
```

## Typed interrupt payloads and responses

### Typed JavaScript interrupts (langgraph-v1)

Pass an `interrupts` map as the second argument to `StateGraph`. Each entry specifies the types of the payload sent to the caller and the value received on resume, in that order. Nodes call the named interrupt through `runtime.interrupt`.

```typescript
import { END, MemorySaver, START, StateGraph, interrupt } from "@langchain/langgraph";
import * as z from "zod";

const State = z.object({ approved: z.boolean() });

const graph = new StateGraph(State, {
  interrupts: {
    approve: interrupt<{ reason: string }, boolean>,
  },
})
  .addNode("review", (_state, runtime) => ({
    approved: runtime.interrupt.approve({ reason: "Review required" }),
  }))
  .addEdge(START, "review")
  .addEdge("review", END)
  .compile({ checkpointer: new MemorySaver() });
```

### Interrupt response schemas (2026-09-langgraph-release-notes)

In `langgraph` 1.2.12, pass `response_schema=` to Python's `interrupt()` to describe the expected resume value.

```python
from langgraph.types import interrupt

answer = interrupt("Approve this change?", response_schema=approval_schema)
```

## Interrupt identity and resuming state

### Resuming parallel interrupts by ID

When parallel branches pause in the same run, supply an interrupt-ID-to-answer map as `Command(resume=answers)` in Python or `new Command({ resume: answers })` in JavaScript. For JavaScript `invoke` results, use `isInterrupted(result)` to narrow the result and read the interrupt records with `result[INTERRUPT]`.

```ts
import { Command, INTERRUPT, isInterrupted } from "@langchain/langgraph";

const paused = await graph.invoke(inputs, config);
if (isInterrupted(paused)) {
  const answers: Record<string, string> = {};
  for (const { id, value } of paused[INTERRUPT]) {
    if (id != null) {
      answers[id] = await review(value);
    }
  }
  await graph.invoke(new Command({ resume: answers }), config);
}
```

### Per-call interrupt IDs (2026-11-langgraph-release-notes)

Starting in Python LangGraph 1.2.20, each `interrupt()` call within a task has its own ID. When a task pauses again at another call, use the ID from the new pause to address the next answer.

### Strict resume (2026-11-langgraph-release-notes)

Python LangGraph 1.2.20 adds an opt-in strict resume mode that rejects stale interrupt answers. Use it when separate clients can answer the same paused run.

### Pending interrupts in state inspection (2026-10-langgraph-release-notes)

Starting in 1.2.13, `get_state()` omits interrupts that have already been answered, so callers can use its interrupt records to identify outstanding responses.

### Applying state updates while resuming

An input `Command` can carry both `resume` and `update` to supply the interrupt answer and patch state in the same call. For a new turn on an existing thread, pass plain input to start from `START`.

```python
graph.invoke(Command(resume=True, update={"status": "reviewed"}), config)
```

### State updates on resume (2026-10-langgraph-release-notes)

Starting in 1.2.16, the state update carried by a resume `Command` is applied once, which matters for reducers that append or accumulate values.

### Invalid resume values (2026-10-langgraph-release-notes)

The October releases let invalid resume errors propagate through `ToolNode`. Starting in 1.2.16, other tasks can finish when a resume value is invalid.

## Re-prompting and debugging breakpoints

### Re-prompting after invalid input

Call `interrupt()` once per node invocation, then store the revised prompt in state and route back to the node on invalid input. A loop inside the node replays earlier iterations each time the node resumes.

```ts
import { END, START, StateGraph, StateSchema, interrupt } from "@langchain/langgraph";
import { z } from "zod/v4";

const State = new StateSchema({ age: z.number().nullable(), question: z.string() });
const builder = new StateGraph(State)
  .addNode("collectAge", ({ question }) => {
    const answer = interrupt(question);
    if (typeof answer === "number" && answer > 0) {
      return { age: answer };
    }
    return { question: "Enter a positive number." };
  })
  .addEdge(START, "collectAge")
  .addConditionalEdges("collectAge", ({ age }) => age === null ? "collectAge" : END);
```

### Per-invocation debugging breakpoints

With a checkpointer configured, set breakpoints for an individual invocation with `interrupt_before` and `interrupt_after` in Python or `interruptBefore` and `interruptAfter` in JavaScript. Continue from the breakpoint on the same thread by invoking with `None` in Python or `null` in JavaScript.

```ts
await graph.invoke(inputs, { ...config, interruptBefore: ["review"] });
await graph.invoke(null, config);
```

### Draining at a static breakpoint (2026-10-langgraph-release-notes)

Starting in 1.2.15, a run still stops at an `interrupt_before` breakpoint if a drain was requested before the breakpoint.

### Static breakpoints in Studio

In LangSmith Studio, set static interrupts in the UI before starting a graph run so you can inspect state at a breakpoint.

## Remote subgraphs and event namespaces

### Remote subgraph streaming (2026-10-langgraph-release-notes)

In 1.2.17, `RemoteGraph.stream(..., subgraphs=True)` preserves the calling graph's namespace. In 1.2.19, `subgraphs=False` suppresses remote subgraph streaming even when the parent is itself streaming.

### Streaming a child on its own thread (2026-11-langgraph-release-notes)

In 1.2.22, a caller that enables subgraph streaming also receives events from a child graph running on its own thread.

### Graph namespaces on message and tool events (2026-10-langgraph-release-notes)

In 1.2.19, message and tool events carry the namespace of the graph that emitted them, so consumers can attribute events to the right subgraph.

### Messages from a graph streamed inside a node (2026-10-langgraph-release-notes)

In 1.2.19, a graph streamed from inside a node emits messages returned in its node outputs.

## Control events, failures, checkpoints, and task results

### Interrupts in legacy async event streams (2026-10-langgraph-release-notes)

In 1.2.15, `astream_events()` delivers control and interrupt events in both v1 and v2 streams.

### Streamed task failures during recovery (2026-10-langgraph-release-notes)

In 1.2.18, graph streams emit failed task results when an `error_handler` recovers the run.

### Final checkpoints in streams (2026-10-langgraph-release-notes)

In 1.2.18, the stream includes the final checkpoint when an `interrupt_after` breakpoint or the recursion limit stops the run.

### Paused tools in the tools stream (2026-10-langgraph-release-notes)

In 1.2.19, pausing a tool for an interrupt no longer produces a tool failure event.

### Awaited task results during streaming (2026-10-langgraph-release-notes)

In 1.2.19, awaiting an async `@task` call returns the task's value while the graph is streaming.
