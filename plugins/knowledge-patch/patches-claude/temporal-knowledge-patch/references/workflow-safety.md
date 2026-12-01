# Workflow Safety and Activity Recovery

## Replay-safe changes and Workflow recovery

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

### Workflow reset after an Update

Server 1.31.0 fixes a case where a Workflow could get stuck after a reset if it had used Workflow Update. [Server 1.31.0 release notes](https://github.com/temporalio/temporal/releases/tag/v1.31.0)

## Activity retries, cancellation, and eager execution

### Activity idempotency keys

Use the Workflow Run ID and Activity ID together as a downstream idempotency key. The pair stays the same across retry attempts of the Activity, so the receiving service can deduplicate repeated requests.

### Proactive Activity cancellation

*Server 1.32.*

Enable both namespace-scoped flags to have the server send cancellation commands for in-flight Workflow Activities when their Workflow closes or Continues-as-New, without waiting for heartbeats.

```yaml
frontend.WorkerCommandsEnabled:
  - value: true
system.enableCancelActivityWorkerCommand:
  - value: true
```

### Eager Activity execution default

*Server 1.32.*

`system.enableActivityEagerExecution` now defaults to `true`.

## Standalone Activity execution and recovery

### Standalone Activity availability and operator commands

*Server 1.31.0 preview.*

Standalone Activities can run without a parent Workflow and are disabled by default. This release removes the one-day retention limit, adds `DeleteStandaloneActivity`, and exposes `currentAttemptScheduledTime` and `namespace` on `PollActivityTaskQueueResponse` for workers handling these Activities.

```yaml
activity.enableStandalone:
  - value: true
```

*Server 1.32 GA.*

Server 1.32 enables Standalone Activities and delayed starts by default through `activity.enableStandalone` and `activity.startDelayEnabled`. Enable the namespace-scoped `history.enableStandaloneActivityOperatorCommands` to pause or resume an Activity, reset attempts with optional heartbeat cleanup or option restoration, or update selected options or restore the original options.

### Standalone Activity request IDs and cancellation identity

*Server 1.31.0.*

Server-generated request IDs survive restarts. Standalone Activity failure info carries the cancellation or termination identity.

### Standalone Activity batch operations

*Server 1.32.*

Enable the namespace-scoped `frontend.enableBatchOperationsForStandaloneActivities` to batch cancel, terminate, or delete Standalone Activities selected by a Visibility query or explicit executions. Update clients that compare deprecated Workflow batch operation enums, since Describe and List now return explicit `*_WORKFLOW` values.

## Nexus operation execution

### Standalone Nexus Operations preview

*Server 1.32.*

Start a durable Nexus Operation directly from a Client using existing Nexus handlers and Endpoints, with retries, cancellation, results, and Visibility in the caller Namespace. Enable the namespace-scoped `nexusoperation.enableStandalone` and keep `history.enableChasm` enabled.

The experimental `temporal nexus operation` command group requires CLI 1.9.0. UI Server 2.54.1 or later requires the `EnableStandaloneNexusOperations` feature flag. Minimum SDK versions are Go 1.46.0, Java 1.36.1, .NET 1.16.0, Python 1.30.0, and TypeScript 1.20.2.

### Nexus caller timeouts

*Server 1.31.0.*

With an upgraded SDK, callers can set schedule-to-start and start-to-close timeouts for Nexus operations.

### Nexus error messages

*Server 1.31.0.*

Nexus handler and operation errors can carry their own messages, which can change the exception structures surfaced by SDKs.

Source batches: `1.31.0`, `2026-09-temporalio-temporal-release-notes`, `server-releases`, `workflow-code-versioning`, `workflows-and-activities`.
