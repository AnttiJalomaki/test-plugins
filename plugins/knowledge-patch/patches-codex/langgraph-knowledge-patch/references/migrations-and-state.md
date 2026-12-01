# Migrations and State

## Package and type migrations

### JavaScript deep imports

*Source: `langgraph-v1`.*

The packages now ship bundled output. Migrate imports that reach into a LangGraph package’s `dist/` directory to its public package exports.

### Python prebuilt agent state types

*Source: `langgraph-v1`.*

Replace the deprecated `AgentState`, `AgentStatePydantic`, `AgentStateWithStructuredResponse`, and `AgentStateWithStructuredResponsePydantic` from `langgraph.prebuilt` with `langchain.agents.AgentState`. The replacement uses `TypedDict` state.

### Python human-in-the-loop types

*Source: `langgraph-v1`.*

`HumanInterruptConfig`, `ActionRequest`, and `HumanInterrupt` are deprecated. In `langchain.agents.middleware.human_in_the_loop`, use `InterruptOnConfig` for per-tool approval settings and `HITLRequest` for the interrupt payload.

### Dependency version bounds

*Source: `2026-10-langgraph-release-notes`.*

LangGraph 1.2.17 removes precautionary upper version bounds on third-party dependencies, allowing dependency resolvers to select newer versions where other constraints permit.

## State schemas and reducers

### Separate input and output schemas in JavaScript

Pass `{ state, input, output }` to `StateGraph` to define internal channels separately from the invocation input and returned output. A node can write to graph channels outside its own input schema, and a node schema can declare additional channels.

```ts
import { END, START, StateGraph, StateSchema } from "@langchain/langgraph";
import { z } from "zod/v4";

const Input = new StateSchema({ text: z.string() });
const Output = new StateSchema({ length: z.number() });
const Internal = new StateSchema({
  text: z.string(),
  normalized: z.string(),
  length: z.number(),
});

const graph = new StateGraph({ state: Internal, input: Input, output: Output })
  .addNode("normalize", ({ text }) => ({ normalized: text.trim() }))
  .addNode("measure", ({ normalized }) => ({ length: normalized.length }))
  .addEdge(START, "normalize")
  .addEdge("normalize", "measure")
  .addEdge("measure", END)
  .compile();

await graph.invoke({ text: " hello " }); // { length: 5 }
```

### Separate stored and update types in JavaScript

A `StateSchema` field can use `ReducedValue` with an `inputSchema` for updates that have a different type from the accumulated value. Extract the full state with `typeof State.State` and the partial update with `typeof State.Update`, which uses the reducer's input type.

```ts
import { ReducedValue, StateSchema } from "@langchain/langgraph";
import { z } from "zod/v4";

const State = new StateSchema({
  steps: new ReducedValue(z.array(z.string()).default(() => []), {
    inputSchema: z.string(),
    reducer: (steps, step) => [...steps, step],
  }),
});
```

### Message state in JavaScript

Use `MessagesValue` directly as a `StateSchema` field. Its reducer converts plain message objects into message instances, appends new messages, replaces existing messages by ID, and handles deletions.

```ts
import { MessagesValue, StateSchema } from "@langchain/langgraph";

const State = new StateSchema({ messages: MessagesValue });
const update: typeof State.Update = {
  messages: [{ role: "human", content: "Hello" }],
};
```

### Reducers on plain Zod schemas

Zod v3 attaches reducers through the `.langgraph` plugin. Zod v4 uses `.register()` with the registry from `@langchain/langgraph/zod`, which also accepts `MessagesZodMeta` from `@langchain/langgraph` for message fields.

```ts
import "@langchain/langgraph";
import { z as z3 } from "zod/v3";
import { z as z4 } from "zod/v4";
import { registry } from "@langchain/langgraph/zod";

const V3 = z3.object({ count: z3.number().default(0).langgraph.reducer((a, b) => a + b) });
const V4 = z4.object({
  count: z4.number().default(0).register(registry, { reducer: (a: number, b: number) => a + b }),
});
```

### Serialized reducer bypass

Return `Overwrite(value)` from `langgraph.types` to replace a Python reducer-backed value, or use the JSON form below. A second overwrite of the same key in the same super-step raises `InvalidUpdateError`.

```python
return {"items": {"__overwrite__": []}}
```

### Pydantic validation boundaries

With a Pydantic state schema, runtime validation covers input to the first node. Validate later updates explicitly and construct the Pydantic model from the result if you need a validated output object.

### JavaScript state excluded from checkpoints

Declare a field with `UntrackedValue` to use it during execution and start fresh on resume. The default `guard: true` rejects multiple writes in the same super-step, while `guard: false` keeps the last write.

```ts
import { UntrackedValue } from "@langchain/langgraph";

const ScratchState = new StateSchema({
  scratch: new UntrackedValue(z.record(z.string(), z.unknown()), { guard: false }),
});
```

## Changing checkpointed state

### Changing graphs with existing checkpoints

Completed threads support topology changes including renaming and removing nodes, and interrupted threads need existing nodes and names preserved to resume. State fields can be added or removed across versions, a renamed field loses its saved value, and an incompatible type change can break existing threads.

### Migrating a delta-backed field to a reducer

*Source: `2026-10-langgraph-release-notes`.*

Starting in 1.2.16, changing a state field from `DeltaChannel` to a plain reducer preserves its existing checkpointed value.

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
