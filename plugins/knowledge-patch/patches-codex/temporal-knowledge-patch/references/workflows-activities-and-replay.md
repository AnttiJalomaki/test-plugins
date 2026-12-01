# Workflows, Activities, and Replay

## Workflow replay and code evolution

### Retiring a Workflow patch

Once histories that took the old path have left retention, replace `workflow.patched(id)` in Python or `patched(id)` in TypeScript with `workflow.deprecate_patch(id)` or `deprecatePatch(id)` at the same point, using the same ID and running the new path unconditionally. Replay requires a matching call for an original patch marker and can skip a deprecated marker, so keep the deprecation call until histories with the original marker have aged out.

```ts
import { deprecatePatch, sleep } from '@temporalio/workflow'

export async function order(): Promise<void> {
  deprecatePatch('order-delay')
  await sleep('1 minute')
}
```

### Infinite timers in .NET replay

Changing a timer's duration normally preserves replay compatibility. In .NET, changing the duration from or to `-1` (infinite) requires Workflow versioning for histories that reached the timer.

### Adding a Signal Handler during replay

Adding a handler for a Signal Type is replay-compatible for a Workflow Execution that has yet to receive a Signal of that Type.

### Workflow Memo and Search Attribute upserts

Upserting a Workflow Memo or Search Attributes can emit a Command. Version changes that add, remove, or reorder those calls so existing histories can still replay.

### Python deployment-time replay check

Run the candidate Workflow code in verification mode before the new Workers begin polling. Pass recent histories from `client.list_workflows(...).map_histories()` to `Replayer.replay_workflows()` and let replay errors fail the rollout.

```python
from datetime import datetime, timedelta, timezone

from temporalio.worker import Replayer


async def verify(client, workflows):
    since = (datetime.now(timezone.utc) - timedelta(hours=10)).isoformat(
        timespec="seconds"
    )
    executions = client.list_workflows(
        f"TaskQueue = 'orders' AND StartTime > '{since}'",
        limit=100,
    )
    await Replayer(workflows=workflows).replay_workflows(executions.map_histories())
```

### Workflow reset after an Update

Server 1.31.0 fixes a case where a Workflow could get stuck after a reset if it had used Workflow Update. [Server 1.31.0 release notes](https://github.com/temporalio/temporal/releases/tag/v1.31.0)

## SDK definitions and Workflow sandbox behavior

### Rust SDK crate and SDK support

The Rust SDK is published as the `temporalio-sdk` crate and is referenced in Rust code as `temporalio_sdk`. [Rust SDK API reference](https://docs.rs/temporalio-sdk/latest/temporalio_sdk/)

Rust is listed among the officially supported SDKs. Community SDKs are available for the following languages. [Swift](https://github.com/apple/swift-temporal-sdk) · [Haskell](https://github.com/MercuryTechnologies/hs-temporal-sdk) · [Clojure](https://github.com/manetu/temporal-clojure-sdk) · [Scala](https://github.com/vitaliihonta/zio-temporal)

### Rust Workflow definitions

Mark the state struct with `#[workflow]` and its implementation with `#[workflow_methods]`. The `#[init]` method receives the Workflow input and a `&WorkflowContextView`, and the async `#[run]` method receives a `&mut WorkflowContext<Self>` and returns `WorkflowResult<T>`.

```rust
use temporalio_macros::{workflow, workflow_methods};
use temporalio_sdk::{WorkflowContext, WorkflowContextView, WorkflowResult};

#[workflow]
pub struct OrderWorkflow {
    _order_id: String,
}

#[workflow_methods]
impl OrderWorkflow {
    #[init]
    fn new(_ctx: &WorkflowContextView, order_id: String) -> Self {
        Self { _order_id: order_id }
    }

    #[run]
    async fn run(_ctx: &mut WorkflowContext<Self>) -> WorkflowResult<String> {
        Ok(String::from("accepted"))
    }
}
```

### Rust Activity definitions

Put `#[activities]` on the implementation block and `#[activity]` on each Activity method. An async Activity can take `ActivityContext` by value before its input and return `Result<T, ActivityError>`.

```rust
use temporalio_macros::activities;
use temporalio_sdk::activities::{ActivityContext, ActivityError};

pub struct GreetingActivities;

#[activities]
impl GreetingActivities {
    #[activity]
    pub async fn greet(_ctx: ActivityContext, name: String) -> Result<String, ActivityError> {
        Ok(format!("Hello, {}!", name))
    }
}
```

### Python Workflow constructor inputs

Use `@workflow.init` to initialize state from Workflow inputs before message handlers run. The constructor and the `@workflow.run` method must have matching parameters and type annotations, and both receive the inputs.

```python
from temporalio import workflow

@workflow.defn
class OrderWorkflow:
    @workflow.init
    def __init__(self, order_id: str) -> None:
        self.order_id = order_id

    @workflow.query
    def get_order_id(self) -> str:
        return self.order_id

    @workflow.run
    async def run(self, order_id: str) -> str:
        return self.order_id
```

### Python sandbox import passthrough

Use `workflow.unsafe.imports_passed_through()` for imports such as data types and Activity definitions whose use from the Workflow is deterministic. To configure passthrough for the whole Worker, set the Workflow runner's restrictions with `SandboxRestrictions.with_passthrough_modules()`.

```python
from temporalio import workflow

with workflow.unsafe.imports_passed_through():
    from order_types import Order
```

### Replay checks in Queries and Update validators

For logging or metrics that should also run in read-only handlers, use `workflow.unsafe.is_replaying_history_events()` in Python or `workflowInfo().unsafe.isReplayingHistoryEvents` in TypeScript as the replay guard. Both flags report `false` during Queries and Update validators. Keep replay checks confined to observability code so Workflow commands remain deterministic.

### TypeScript Workflow bundle exclusions

Use `BundleOptions.ignoreModules` if a Workflow dependency references a disallowed module that is never used at Workflow runtime. [BundleOptions.ignoreModules](https://typescript.temporal.io/api/interfaces/worker.BundleOptions#ignoremodules)

```ts
import { Worker } from '@temporalio/worker'

const worker = await Worker.create({
  taskQueue: 'orders',
  workflowsPath: require.resolve('./workflows'),
  bundlerOptions: { ignoreModules: ['fs'] },
})
```

### TypeScript Workflow sandbox globals

Keep code that needs `WeakRef`, `FinalizationRegistry`, or `crypto.randomUUID()` in Activities. The Workflow sandbox provides a deterministic `Math.random()` for random values that must replay.

## Activity execution and lifecycle

### Activity idempotency keys

Use the Workflow Run ID and Activity ID together as a downstream idempotency key. The pair stays the same across retry attempts of the Activity, so the receiving service can deduplicate repeated requests.

### Standalone Activities: enablement and lifecycle

**Server 1.31.0.** Standalone Activities can run without a parent Workflow and are disabled by default. This release removes the one-day retention limit, adds `DeleteStandaloneActivity`, and exposes `currentAttemptScheduledTime` and `namespace` on `PollActivityTaskQueueResponse` for workers handling these Activities.

```yaml
activity.enableStandalone:
  - value: true
```

(Source batch: `1.31.0`.)

**Server 1.32.** Server 1.32 enables Standalone Activities and delayed starts by default through `activity.enableStandalone` and `activity.startDelayEnabled`. Enable the namespace-scoped `history.enableStandaloneActivityOperatorCommands` to pause or resume an Activity, reset attempts with optional heartbeat cleanup or option restoration, or update selected options or restore the original options.

(Source batch: `2026-09-temporalio-temporal-release-notes`.)

### Standalone Activity request IDs and cancellation identity

**Server 1.31.0.** Server-generated request IDs survive restarts. Standalone Activity failure info carries the cancellation or termination identity.

(Source batch: `1.31.0`.)

### Standalone Activity batch operations

**Server 1.32.** Enable the namespace-scoped `frontend.enableBatchOperationsForStandaloneActivities` to batch cancel, terminate, or delete Standalone Activities selected by a Visibility query or explicit executions. Update clients that compare deprecated Workflow batch operation enums, since Describe and List now return explicit `*_WORKFLOW` values.

(Source batch: `2026-09-temporalio-temporal-release-notes`.)

### Eager Activity execution default

**Server 1.32.** `system.enableActivityEagerExecution` now defaults to `true`.

(Source batch: `2026-09-temporalio-temporal-release-notes`.)

### Proactive Activity cancellation

**Server 1.32.** Enable both namespace-scoped flags to have the server send cancellation commands for in-flight Workflow Activities when their Workflow closes or Continues-as-New, without waiting for heartbeats.

```yaml
frontend.WorkerCommandsEnabled:
  - value: true
system.enableCancelActivityWorkerCommand:
  - value: true
```

(Source batch: `2026-09-temporalio-temporal-release-notes`.)

## Standalone Nexus Operations

### Standalone Nexus Operations preview

**Server 1.32.** Start a durable Nexus Operation directly from a Client using existing Nexus handlers and Endpoints, with retries, cancellation, results, and Visibility in the caller Namespace. Enable the namespace-scoped `nexusoperation.enableStandalone` and keep `history.enableChasm` enabled.

The experimental `temporal nexus operation` command group requires CLI 1.9.0. UI Server 2.54.1 or later requires the `EnableStandaloneNexusOperations` feature flag. Minimum SDK versions are Go 1.46.0, Java 1.36.1, .NET 1.16.0, Python 1.30.0, and TypeScript 1.20.2.

(Source batch: `2026-09-temporalio-temporal-release-notes`.)

## Workflow Task completion pagination

### Workflow Task completion pagination preview

**Server 1.32.** Enable `history.enableWorkflowTaskCompletionPagination` and set `history.maximumEventBatchSizeInBytes` to a positive value below `system.transactionSizeLimit` so Workers can split oversized `RespondWorkflowTaskCompleted` requests into pages. Check for the `workflow_task_completion_pagination` capability in `DescribeNamespace`.

`history.workflowTaskCompletionBufferSizeLimit` defaults to 40 MiB per Workflow Task, failing larger completions with `REQUEST_TOO_LARGE`. The process budget is 1 GiB by default (`history.workflowTaskCompletionBufferTotalSizeLimit`), with each Namespace limited to half (`history.workflowTaskCompletionBufferNamespaceRatio`).

(Source batch: `2026-09-temporalio-temporal-release-notes`.)
