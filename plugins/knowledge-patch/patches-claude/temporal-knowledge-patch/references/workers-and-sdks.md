# Workers and SDK Replay APIs

## SDK availability and Rust definitions

### SDK support and Rust crate

Rust is listed among the officially supported SDKs. Community SDKs are available for the following languages. [Swift](https://github.com/apple/swift-temporal-sdk) · [Haskell](https://github.com/MercuryTechnologies/hs-temporal-sdk) · [Clojure](https://github.com/manetu/temporal-clojure-sdk) · [Scala](https://github.com/vitaliihonta/zio-temporal)

The Rust SDK is published as the `temporalio-sdk` crate and is referenced in Rust code as `temporalio_sdk`. [Rust SDK API reference](https://docs.rs/temporalio-sdk/latest/temporalio_sdk/)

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

## Workflow initialization and sandbox configuration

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

## Replay verification and observability APIs

### Replay checks in Queries and Update validators

For logging or metrics that should also run in read-only handlers, use `workflow.unsafe.is_replaying_history_events()` in Python or `workflowInfo().unsafe.isReplayingHistoryEvents` in TypeScript as the replay guard. Both flags report `false` during Queries and Update validators. Keep replay checks confined to observability code so Workflow commands remain deterministic.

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

## Worker identity, discovery, and Task Queue operations

### Worker identity in containers

The default Worker Identity is `<pid>@<hostname>` and appears in Event History and Task Queue poller lists. On ECS, set a custom identity based on the ECS Task ID so you can trace those entries to a specific container task and its logs.

### Worker discovery

*Server 1.32.*

`CountWorkers` counts Workers matching a query without fetching their details. `ListWorkers` omits system Workers by default, so set `include_system_workers` to include them.

### Task Queue priority and fairness

*Server 1.31.0.*

The default matcher now respects priority keys, and setting `matching.newUseMatcher` to `false` immediately reloads affected Task Queues with the previous matcher. Enable fairness at the Task Queue, Namespace, or Cluster level with `matching.enableFairness`, with migration between fairness modes enabled by default.

*Server 1.32.*

Fairness migration is always active and `matching.enableMigration` has been removed. `matching.fairnessPassDither` spreads low-weight keys after a counter reset and can change cross-key FIFO ordering for bursts of new equal-weight keys.

### Server-side poller autoscaling

*Server 1.32.*

Set `frontend.pollerAutoscalingAutoEnroll` for a Namespace to turn on SDK poller autoscaling for Workers without a fixed poller count. Tune the scale-up threshold with `matching.pollerScalingTaskAddToDispatchRatio` (default `1.2`), and opt in to the `poller_scale_decision` counter per Namespace or Task Queue to see decision reasons.

### Matching task metrics

*Server 1.32.*

Replace `tasks_expired` alerts with `tasks_dropped` filtered to `reason=expired_read` or `reason=expired_memory` to track expirations. The new drop counter covers backlog tasks and also reports `internal_error`, `data_loss`, `not_found`, and `invalid`; use `tasks_added` with `task_add_result` and `forwarded` to track arrivals.

## Serverless Workers and Workflow Task completion

### Serverless Workers on AWS Lambda

*Server 1.31.0.*

The AWS Lambda preview requires enabling the Worker Controller Instance, which watches Task Queues and invokes or scales Workers based on demand. For self-hosted setups, Lambda needs network access to the Temporal Frontend, and the server needs AWS credentials to assume a role in the target account that grants `lambda:GetFunction` and `lambda:InvokeFunction`.

```yaml
workercontroller.enabled:
  - value: true
```

### AgentCore Runtime Serverless Workers preview

*Server 1.32.*

Server 1.32 can scale Temporal Workers hosted in AWS Bedrock AgentCore Runtime to zero. Self-hosted setups require network access from AgentCore to the Temporal Frontend and server AWS credentials to assume a target-account role granting `bedrock-agentcore:GetAgentRuntimeEndpoint` and `bedrock-agentcore:InvokeAgentRuntime`. [Self-hosted setup guide](https://docs.temporal.io/production-deployment/worker-deployments/serverless-workers/agentcore/self-hosted-setup)

### Workflow Task completion pagination preview

*Server 1.32.*

Enable `history.enableWorkflowTaskCompletionPagination` and set `history.maximumEventBatchSizeInBytes` to a positive value below `system.transactionSizeLimit` so Workers can split oversized `RespondWorkflowTaskCompleted` requests into pages. Check for the `workflow_task_completion_pagination` capability in `DescribeNamespace`.

`history.workflowTaskCompletionBufferSizeLimit` defaults to 40 MiB per Workflow Task, failing larger completions with `REQUEST_TOO_LARGE`. The process budget is 1 GiB by default (`history.workflowTaskCompletionBufferTotalSizeLimit`), with each Namespace limited to half (`history.workflowTaskCompletionBufferNamespaceRatio`).

Source batches: `1.31.0`, `2026-09-temporalio-temporal-release-notes`, `sdk-api-reference`, `workers-sdks-and-api`, `workflow-code-versioning`, `workflows-and-activities`.
