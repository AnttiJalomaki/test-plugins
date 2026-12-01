# Persistence and Subgraphs

## Durability, namespaces, and historical checkpoints

### Checkpoint namespaces

The root graph uses the empty string for `checkpoint_ns`. A subgraph uses `node_name:uuid`, and nested subgraphs join those segments with `|`. Inside a node, read the namespace from `config["configurable"]["checkpoint_ns"]` in Python or `config.configurable?.checkpoint_ns` in JavaScript.

### Synchronous durability and interrupted exits

In JavaScript, pass `durability: "sync"` in the execution options to finish writing each checkpoint before the next super-step starts. In both languages, `exit` durability also persists state when a run exits with an error or pauses at a human-in-the-loop interrupt.

```typescript
await graph.invoke(input, { ...config, durability: "sync" });
```

### Replay from historical checkpoints

*Source: `2026-10-langgraph-release-notes`.*

In 1.2.13, `update_state()` on an older checkpoint leaves its other branches intact. Replaying a checkpoint created by an update forks if the thread has since moved past it. In 1.2.15, runs started from a historical checkpoint with `durability="exit"` also stay on their own branch.

## Delta-backed state

### Delta-backed state channels

Python's beta `DeltaChannel` requires `langgraph>=1.2`. Use it for accumulating state such as a message history. The channel reconstructs its value by replaying saved writes from ancestor checkpoints.

### Delta channel writes at a plain-value seed

*Source: `1.2.11`.*

Delta channel history now includes writes from the checkpoint that holds the plain-value seed, so those writes are available when reconstructing the channel value.

### Message IDs in delta-backed state

*Source: `2026-10-langgraph-release-notes`.*

In 1.2.15, each message written to a messages `DeltaChannel` receives an ID, including messages supplied without one.

### Delta snapshot frequency

*Source: `2026-10-langgraph-release-notes`.*

In 1.2.18, `DeltaChannel` takes a full snapshot every 100 updates by default, down from 1,000. Pass `snapshot_frequency=1000` to keep the previous interval and storage behavior.

## Implementing and validating checkpoint savers

### Python custom saver contract

A custom `BaseCheckpointSaver` needs `delete_thread(thread_id)` or `adelete_thread(thread_id)` alongside its checkpoint read and write methods. Delete both checkpoints and pending writes across the thread's namespaces. Accept `task_path=""` in `put_writes` and `aput_writes`, and use `WRITES_IDX_MAP.get(channel, index)` from `langgraph.checkpoint.base` to assign reserved indices to writes such as `__error__` and `__interrupt__`.

Save the full checkpoint metadata and the incoming checkpoint ID as the parent ID, and return a config containing the newly saved checkpoint ID. Use `self.serde.dumps_typed()` and `loads_typed()` to round-trip checkpoints, writes, and metadata. A custom serializer must preserve `_DeltaSnapshot` from `langgraph.checkpoint.serde.types`.

### Delta history in custom savers

The inherited `get_delta_channel_history` follows `CheckpointTuple.parent_config` starting at the requested checkpoint's parent. Make `get_tuple` and its async counterpart return the exact checkpoint when an ID is supplied and the latest checkpoint in the requested namespace when it is omitted. A missing ancestor can silently truncate the reconstructed state.

An override of `get_delta_channel_history(*, config, channels)` or `aget_delta_channel_history` returns each channel's `writes` oldest first and its `seed` if one exists. Follow the actual parent chain so replay stays on the selected fork.

### Retention and copying with delta channels

When pruning or deleting runs, preserve the ancestor checkpoints and writes that surviving delta channels need, or store a reconstructed `_DeltaSnapshot` in the retained checkpoint before removing its history. When copying a thread, copy the ancestor chain and the writes needed to reconstruct each channel back to its seed or the root.

### Optional Agent Server saver methods

Agent Server detects optional async saver capabilities at startup. Implement `adelete_for_runs` for the rollback multitask strategy, `acopy_thread` for thread forking, and `aprune` for thread history pruning.

### Checkpointer conformance tests

Install `langgraph-checkpoint-conformance` and register an async saver factory with `checkpointer_test`. The suite checks the base contract and detects which optional capabilities to test.

```python
import asyncio
from langgraph.checkpoint.conformance import checkpointer_test, validate

@checkpointer_test(name="MyCheckpointer")
async def make_saver():
    async with MyCheckpointer.create() as saver:
        yield saver

report = asyncio.run(validate(make_saver))
if not report.passed_all_base():
    raise RuntimeError("Checkpointer failed base conformance tests")
```

## Checkpoint and store packages

### Additional checkpointer packages

For JavaScript, `@langchain/langgraph-checkpoint-redis` provides `RedisSaver`. The `@langchain/langgraph-checkpoint-mongodb` package also provides `MongoDBStore` for cross-thread memory with optional vector search. For Python, `langchain-azure-cosmosdb` provides the synchronous `CosmosDBSaverSync` and asynchronous `CosmosDBSaver`.

### Compact PostgreSQL thread IDs

If `PostgresSaver` or `AsyncPostgresSaver` rejects a long `thread_id`, keep IDs under 255 characters. A stable hash of a long external identifier lets later invocations derive the same thread ID.

### PostgreSQL checkpoint pruning

*Source: `2026-10-langgraph-release-notes`.*

`langgraph-checkpoint-postgres` 3.2.0 adds checkpoint pruning to both `PostgresSaver` and `AsyncPostgresSaver`.

## Child persistence and shared state

### Subgraph persistence modes

Compile the parent with a checkpointer to enable child persistence. On the child builder, use `compile(checkpointer=...)` in Python or `compile({ checkpointer: ... })` in JavaScript.

- Omit the option or use `None` / `null` for per-invocation persistence. Each call starts with fresh child state and inherits the parent's checkpointer for interrupts and durable execution within that call.
- Use `True` / `true` for per-thread persistence. Child state accumulates across calls on the same thread.
- Use `False` / `false` for stateless execution. Interrupts and durable execution require a checkpointed mode.

### Repeated calls to a per-thread subgraph

Use per-invocation persistence when one node needs to call the same child multiple times. Calls to the same per-thread child within a node can collide in its checkpoint namespace, including parallel calls when the child is exposed as a tool. For a tool backed by a per-thread child, cap calls per run on the outer agent.

```python
from langchain.agents.middleware import ToolCallLimitMiddleware

limit = ToolCallLimitMiddleware(tool_name="ask_expert", run_limit=1)
```

```ts
import { toolCallLimitMiddleware } from "langchain";

const limit = toolCallLimitMiddleware({ toolName: "ask_expert", runLimit: 1 });
```

### Stable namespaces for distinct per-thread children

Calling several per-thread children inside one node can tie their checkpoint namespaces to call order, so reordering calls can load the wrong history. Register each compiled child under a unique, stable node name. When a child needs to be invoked from a function, give it that named node inside a wrapper graph and invoke the compiled wrapper.

```python
from langgraph.graph import START, MessagesState, StateGraph

fruit_wrapper = (
    StateGraph(MessagesState)
    .add_node("fruit_expert", fruit_agent)  # Compiled with checkpointer=True.
    .add_edge(START, "fruit_expert")
    .compile()
)
```

### Shared state updates from a subgraph

When a subgraph returns a `Command` targeting `Command.PARENT`, define a reducer in the closest parent for each updated key that both schemas declare.

## Inspecting and discovering child state

### Inspecting child state

State inspection requires a statically discoverable child registered as a node or called directly inside a node function. A child invoked indirectly through a tool can still interrupt the top-level graph. With one paused task, read its child snapshot using `graph.get_state(config, subgraphs=True).tasks[0].state` in Python or `(await graph.getState(config, { subgraphs: true })).tasks[0].state` in JavaScript. Per-invocation inspection is limited to the paused call. A per-thread snapshot can include accumulated state from earlier calls on that thread.

### Subgraph discovery without source files

*Source: `2026-09-langgraph-release-notes`.*

In 1.2.12, Python can discover subgraphs for state inspection when the node's bytecode is available and its source text is missing.

### Subgraph namespace matching

*Source: `2026-11-langgraph-release-notes`.*

Starting in 1.2.21, `get_subgraphs()` matches whole namespace segments. A lookup for `review` no longer also matches `review_extra`.

### Reading undeclared subgraph namespaces

*Source: `2026-11-langgraph-release-notes`.*

In 1.2.21, a state read for an undeclared subgraph namespace uses the parent graph.
