# Worker Versioning

## Migration, API stability, and permissions

### Legacy Worker Versioning migration and removal

*Server 1.32; removal planned for 1.33.*

Server 1.32 is the last release with legacy routing support. Before upgrading to 1.33, migrate to the current Worker Deployment APIs and drain or complete all executions that depend on legacy Build IDs, Version Sets, Assignment Rules, Redirect Rules, or deprecated Deployment routing. Build ID Compatibility and Versioning Rules management RPCs are disabled by default in 1.32, and the prerelease Deployment RPCs (`SetCurrentDeployment`, `GetCurrentDeployment`, `DescribeDeployment`, `ListDeployments`, and `GetDeploymentReachability`) already return `Unimplemented`.

Migrate Version Sets (V1) and Assignment Rules (V2) to Worker Deployment and Worker Deployment Version APIs. The earlier Server 1.31.0 guidance named `UpdateWorkerBuildIdCompatibility`, `GetWorkerBuildIdCompatibility`, `UpdateWorkerVersioningRules`, `GetWorkerVersioningRules`, and `GetWorkerTaskReachability` for removal in Server 1.32.0. That deadline is superseded by the later guidance above, which moves removal to 1.33.

### Worker Versioning requirements

The minimum self-hosted versions are Server 1.29.1, CLI 1.4.1, and UI 2.38.0. The SDK minimums are Go 1.35.0, Python 1.11, Java 1.29, TypeScript 1.12, .NET 1.7.0, and Ruby 0.5.0.

### Worker Deployment APIs reach GA

*Server 1.31.0.*

The stable APIs are `DescribeWorkerDeployment`, `DeleteWorkerDeployment`, `ListWorkerDeployments`, `SetWorkerDeploymentManager`, `DescribeWorkerDeploymentVersion`, `DeleteWorkerDeploymentVersion`, `SetWorkerDeploymentCurrentVersion`, `SetWorkerDeploymentRampingVersion`, and `UpdateWorkerDeploymentVersionMetadata`.

### Experimental Worker Deployment APIs

*Server 1.31.0.*

`CreateWorkerDeployment`, `CreateWorkerDeploymentVersion`, `UpdateWorkerDeploymentVersionComputeConfig`, and `ValidateWorkerDeploymentVersionComputeConfig` are experimental in Server 1.31.0.

### Write access for Worker Deployment compute validation

In Server 1.31.5 and 1.32.2, `ValidateWorkerDeploymentVersionComputeConfig` requires Write access to the target Namespace because the call can persist changes. Update callers using read-only credentials before upgrading. [Release note](https://github.com/temporalio/temporal/pull/12843)

### Worker Deployment read quotas

*Server 1.31.0.*

Worker Deployment read APIs are rate-limited, and `ListWorkerDeployments` uses the visibility quota.

## Worker registration and Workflow routing

### Versioned Worker registration

A versioned poll registers its Task Queue with the Worker Deployment Version, identified by deployment name and Build ID. Run versions side by side to keep Workers available for executions still pinned to earlier builds.

```ts
const worker = await Worker.create({
  connection: nativeConnection,
  taskQueue: 'orders',
  workflowsPath: require.resolve('./workflows'),
  workerDeploymentOptions: {
    useWorkerVersioning: true,
    version: { deploymentName: 'orders', buildId: 'v2' },
  },
})
```

### Workflow Type behavior

With the Worker default unspecified, declare a Versioning Behavior for each Workflow Type. Child Workflows of an Auto-Upgrade parent default to Auto-Upgrade.

```ts
import { setWorkflowOptions } from '@temporalio/workflow'

export async function order(): Promise<string> {
  return 'ready'
}
setWorkflowOptions({ versioningBehavior: 'PINNED' }, order)
```

### Lambda-backed Deployment Versions

Set the compute provider for each Deployment Version to a qualified Lambda function ARN that includes a published version number so pinned Workflows stay on the code they started with.

### Eager Workflow starts bypass version routing

An eagerly started Workflow can run on any available local Worker, including one outside the Current and Ramping Deployment Versions. Use a regular start when the Workflow must follow Deployment Version routing.

### One-time and Child Workflow Versioning Overrides

*Server 1.32.*

A one-time override routes to a specified Deployment Version and clears after a Workflow Task completes successfully on that version. A Child Workflow start can explicitly select Pinned, Auto-Upgrade, or one-time routing independently of its parent.

## Testing, ramping, and moving executions

### Pre-rollout tests

Start synthetic executions with a pinned Versioning Override to exercise a Worker Deployment Version before making it Current or Ramping.

```ts
await client.workflow.start('order', {
  taskQueue: 'orders',
  workflowId: 'orders-v2-smoke-test',
  versioningOverride: { pinnedTo: { deploymentName: 'orders', buildId: 'v2' } },
})
```

### Ramping and promotion

Use deployment routing to ramp a newly polling build before promoting it to Current. During a ramp, an unavailable or undersized Current or Ramping Version can block tasks headed for the other version on the same queue.

```bash
temporal worker deployment describe --name orders
temporal worker deployment set-ramping-version --deployment-name orders --build-id v2 --percentage=5
temporal worker deployment set-current-version --deployment-name orders --build-id v2
```

### Versioning Overrides for running Workflows

Use `update-options` with `--workflow-id` or a Visibility `--query` to move pinned executions to a specific build. Switching the override to `auto_upgrade` resumes work on each execution's Target Version, which must be able to replay its existing history.

```bash
temporal workflow update-options --query "TemporalWorkerDeploymentVersion = 'orders:v1'"   --versioning-override-behavior pinned   --versioning-override-deployment-name orders --versioning-override-build-id v2
temporal workflow update-options --workflow-id "$WORKFLOW_ID"   --versioning-override-behavior auto_upgrade
```

### Reset and move in one operation

When a rollback requires discarding incompatible history, reset to a compatible event and set a pinned override on the new run atomically.

```bash
temporal workflow reset with-workflow-update-options --workflow-id "$WORKFLOW_ID"   --event-id "$RESET_EVENT_ID" --reason "Rollback to v1"   --versioning-override-behavior pinned   --versioning-override-deployment-name orders --versioning-override-build-id v1
```

### Opting into an upgrade at Continue-as-New

Pinned Workflows keep their version across Continue-as-New by default, and the public-preview SDK option lets them start the next run on the Target Version. The target-change flag refreshes after Workflow Tasks, so signal idle runs to wake them and pass arguments that the new Workflow can accept.

```ts
import { InitialVersioningBehavior } from '@temporalio/common'
import { makeContinueAsNewFunc, workflowInfo } from '@temporalio/workflow'

// Run this at a checkpoint inside the pinned processBatch Workflow.
if (workflowInfo().targetWorkerDeploymentVersionChanged) {
  return await makeContinueAsNewFunc<typeof processBatch>({
    initialVersioningBehavior: InitialVersioningBehavior.AUTO_UPGRADE,
  })(checkpoint)
}
```

### Continue-as-New on the ramping version

*Server 1.31.0.*

A new Continue-as-New versioning behavior can start the next Workflow run on the Ramping Version.

### Worker Deployment backlog labels

Server 1.31.0 adds separate backlog metric labels for deployment name and build ID, so dashboards can group backlog by deployment or by build. [Server 1.31.0 release notes](https://github.com/temporalio/temporal/releases/tag/v1.31.0)

## Drainage, reactivation, and deletion

### Versioning Override reactivation defaults

*Server 1.31.0.*

By default, the transition from Inactive or Drained to Draining is disabled for Workflow starts and moves through a Versioning Override.

*Server 1.32.*

Pinning or moving a Workflow to a Drained or Inactive Deployment Version can now return the version to Draining by default. Set `history.enableVersionReactivationSignals` to `false` to disable this behavior.

### Deployment Version demotion during upgrades

*Server 1.32.*

`matching.enableWorkerDeploymentVersionDemotionSignal` defaults to `false` in 1.32 and is expected to default to `true` in 1.33. Enabling it before older Deployment Version Workflows have Continued-as-New can leave versions stuck in `Draining`.

### Retiring drained versions

A version can remain `Draining` until the next status refresh after its last open pinned Workflow closes. Check for `Drained` before stopping Workers, and keep pollers if closed pinned executions still need to answer Queries.

```bash
temporal worker deployment describe-version --deployment-name orders --build-id v1
```

### Deployment version garbage collection

At `matching.maxVersionsInDeployment` (100 in Cloud), a new version evicts the oldest Drained version that has had no pollers for five minutes, and its polls fail if no version qualifies. The deployment itself persists, and polling with a deleted version's original deployment name and Build ID recreates it.

### Deleting an already-missing Deployment Version

*Server 1.32.*

Deleting a Deployment Version that is already missing now succeeds and removes any stale reference from its deployment.

Source batches: `1.31.0`, `2026-09-temporalio-temporal-release-notes`, `2026-11-temporalio-temporal-release-notes`, `server-releases`, `worker-versioning`, `workflow-code-versioning`.
