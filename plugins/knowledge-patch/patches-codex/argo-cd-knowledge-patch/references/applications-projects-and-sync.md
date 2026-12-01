# Applications, Projects, and Sync

## Diff and managed-resource selection

### Comparison defaults

*Source batch: 3.0.0.*

Argo CD 3.0 changes the built-in comparison defaults. Check diff output after upgrading installations that rely on implicit `resource.compareoptions` settings. [Change #22230](https://github.com/argoproj/argo-cd/pull/22230)

### Server-side diff with server-side apply

*Source batch: 2026-11-argoproj-argo-cd-release-notes-2.*

Argo CD 3.6.0 defaults to Server-Side Diff for Applications using Server-Side Apply and removes Structured Merge Diff. Server-Side Diff honors configured impersonation. [Diff default #29103](https://github.com/argoproj/argo-cd/pull/29103) · [Impersonation #28821](https://github.com/argoproj/argo-cd/pull/28821)

### Server-side diff after another manager removes fields

*Source batch: 2026-10-argoproj-argo-cd-release-notes.*

In Argo CD 3.4.12 and 3.5.6, server-side diff reports fields removed by other field managers as differences. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.6)

### Resource generation in server-side diff

*Source batch: 2026-11-argoproj-argo-cd-release-notes-1.*

Argo CD 3.5.7 excludes `metadata.generation` from server-side diff comparisons. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

### Diff after an Unknown sync status

*Source batch: 2026-11-argoproj-argo-cd-release-notes-3.*

Argo CD 3.6.2 recomputes the diff after a sync reports `Unknown` status. [3.6.2 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.2)

### Managed fields in webhook-filtered diffs

*Source batch: 3.4.6.*

When Argo CD filters webhook mutations from a diff, it preserves manager-owned descendant fields for comparison.

### Resource-level diff exceptions

*Source batch: 2026-11-argoproj-argo-cd-release-notes-2.*

Use the ignore-differences annotation on an individual managed resource to scope a comparison exception to that resource. [Change #29616](https://github.com/argoproj/argo-cd/pull/29616)

### Interim resources excluded by default

*Source batch: 3.0.0.*

Argo CD excludes known interim resources by default. Check the effective `resource.exclusions` rules if a resource you previously tracked disappears from the application view after upgrading.

### Managed resource filtering by label

*Source batch: 2026-11-argoproj-argo-cd-release-notes-2.*

Argo CD can exclude managed resources using a label selector. [Change #29423](https://github.com/argoproj/argo-cd/pull/29423)

## Apply and resource mutation

### Server-side apply field-manager migration

*Source batch: 3.1.0.*

Argo CD exposes field-manager migration options for existing resources moving to server-side apply. Use them to control how Argo CD takes over field ownership during the transition. [Change #23337](https://github.com/argoproj/argo-cd/pull/23337)

### Server-side apply for RBAC resources

*Source batch: 3.3.13.*

Syncs using `ServerSideApply=true` skip `kubectl auth reconcile` for Kubernetes RBAC resources.

### Ignored differences during replace syncs

*Source batch: 3.3.13.*

When a sync uses `Replace=true` with `RespectIgnoreDifferences=true`, Argo CD keeps the desired values for fields outside the ignore rules.

### Annotation backfill preserves live values

*Source batch: 3.4.6.*

Argo CD backfills an annotation only when it is unset on the live resource.

## Sync windows, retries, and rollback

### Sync window selector matching

*Source batch: 3.0.0.*

Sync windows can opt into AND matching across selector types. A window with both application and cluster selectors can require a match in both.

### Sync window overruns

*Source batch: 3.5.0.*

Sync windows can control whether a sync that is already running may continue past the permitted window. [Change #25510](https://github.com/argoproj/argo-cd/pull/25510)

### Terminating syncs blocked by a sync window

*Source batch: 2026-11-argoproj-argo-cd-release-notes-1.*

Argo CD 3.3.19, 3.4.13, and 3.5.7 can terminate a sync operation while a sync window is blocking it. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

### Retrying a failed sync with a newer revision

*Source batch: 3.2.0.*

A failed sync can pick up a newer revision on retry. This allows a corrective commit to take effect during the retry cycle. [Change #23038](https://github.com/argoproj/argo-cd/pull/23038)

### Sync retry status

*Applies to [3.4.9](https://github.com/argoproj/argo-cd/releases/tag/v3.4.9) and [3.5.3](https://github.com/argoproj/argo-cd/releases/tag/v3.5.3); source batch: 2026-09-argoproj-argo-cd-release-notes.*

Argo CD updates the Application's `status.operationState` to reflect the retried sync attempt.

### Preserving sync termination requests

*Source batch: 2026-11-argoproj-argo-cd-release-notes-3.*

The controller in 3.4.15, 3.5.9, and 3.6.3 preserves sync termination requests when a stale operation update still reports the sync as running. [3.6.3 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.3)

### Pruning during rollback

*Source batch: 3.2.0.*

The Application rollback dialog has a prune option. Enable it to remove resources that are absent from the revision you are rolling back to. [Change #23932](https://github.com/argoproj/argo-cd/pull/23932)

## Project destinations and deletion hooks

### Destination service accounts in global projects

*Source batch: 3.5.0.*

Global AppProjects support `destinationServiceAccounts`, so matching projects can inherit destination service account rules. [Change #23059](https://github.com/argoproj/argo-cd/pull/23059)

### AppProject destination denies

*Source batch: 2026-11-argoproj-argo-cd-release-notes-2.*

In 3.4.14 and 3.5.8, a matching negated destination name or server vetoes an allow rule. The following destination rules allow all clusters except the one at the sandbox API endpoint. [3.4 fix #30895](https://github.com/argoproj/argo-cd/pull/30895) · [3.5 fix #30894](https://github.com/argoproj/argo-cd/pull/30894)

```yaml
spec:
  destinations:
    - server: '*'
      namespace: '*'
    - server: '!https://sandbox.example.com'
      namespace: '*'
```

### AppProject checks for deletion hooks

*Source batch: 2026-10-argoproj-argo-cd-release-notes.*

Argo CD 3.3.15, 3.4.10, and 3.5.4 enforce AppProject restrictions on resources used as `PreDelete` and `PostDelete` hooks. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.4)

### Sync hook finalizer cleanup

*Source batch: 2026-11-argoproj-argo-cd-release-notes-1.*

Argo CD 3.4.13 and 3.5.7 can remove a sync hook finalizer when the live hook is absent from the reconciliation cache. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

### Deletion hook phase on AlreadyExists

*Source batch: 2026-11-argoproj-argo-cd-release-notes-3.*

In 3.4.15, 3.5.9, and 3.6.3, an `AlreadyExists` response leaves the Application deletion hook phase incomplete. [3.6.3 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.3)

## Application status, refresh, and UI

### Container images in sync results

*Source batch: 3.1.0.*

Consumers of Application status can read container images from individual resource entries in `status.operationState.syncResult.resources`.

### Revisions in multi-source sync events

*Source batch: 2026-11-argoproj-argo-cd-release-notes-1.*

In 3.4.13 and 3.5.7, the sync completion event for a multi-source Application includes the source revisions. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

### Refresh after a managed CRD changes

*Source batch: 2026-11-argoproj-argo-cd-release-notes-3.*

In 3.4.15, 3.5.9, and 3.6.3, a change to a managed `CustomResourceDefinition` triggers a refresh of the Application that manages it. [3.6.3 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.3)

### Multi-source Application creation in the UI

*Source batch: 3.5.0.*

Use **New App** to create an Application with multiple sources from the web UI. [Change #27095](https://github.com/argoproj/argo-cd/pull/27095)

### Multi-source panel defaults

*Source batch: 2026-11-argoproj-argo-cd-release-notes-3.*

Argo CD 3.6.2 opens each source panel by default on the **Sources** tab of a multi-source Application. [3.6.2 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.2)

### Automated sync resource action

*Source batch: 3.5.0.*

The Application `toggle-auto-sync` resource action is available from the Application details page. The top-bar auto-sync toggle has moved to this action. [Action #26477](https://github.com/argoproj/argo-cd/pull/26477), [Application details #27226](https://github.com/argoproj/argo-cd/pull/27226), [Top bar #27868](https://github.com/argoproj/argo-cd/pull/27868)

### Ingress links with TLS and a default certificate

*Source batch: 2026-11-argoproj-argo-cd-release-notes-1.*

Argo CD 3.3.19, 3.4.13, and 3.5.7 use `https` for Ingress links when TLS is enabled and `secretName` is omitted. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)
