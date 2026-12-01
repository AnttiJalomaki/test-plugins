# Operations and Chart Delivery

## Installation and server-side apply

### Atomic installations

Helm 4.2 restores `helm install --atomic` to clean up a failed installation
automatically. (Batch `4.2.3`.)

```sh
helm install my-release ./chart --atomic
```

### Server-side apply defaults and retries

Helm 4 supports Kubernetes server-side apply. In Helm 4.2, SDK actions use the
same server-side apply defaults as their CLI counterparts. (Batch `4.2.3`.)

Helm retries conflicts during server-side apply. (Batch `4.2.4`.)

### Generated names in server-side dry runs

`--dry-run=server` accepts manifests that rely on `metadata.generateName` for
resource names. (Batch `4.2.3`.)

## Resource waiting

### kstatus and failure handling

Helm 4 uses kstatus to watch resources while waiting. Helm 4.2 adds
finer-grained wait context options and ends the wait when a resource reports
failure. (Batch `4.2.3`.)

### CRD establishment with the hook-only wait strategy

Helm 4.3.1 waits for newly installed CustomResourceDefinitions (CRDs) to
become established under `HookOnlyStrategy` before continuing with chart
installation. (Batch `2026-10-helm-helm-release-notes`.)

## Uninstall ownership checks

Helm 4.3.0 checks that resources belong to the release before deleting them
during `helm uninstall`. Use the following command to inspect ownership
checks without deleting resources.
(Batch `2026-09-helm-helm-release-notes`.)

```sh
helm uninstall my-release --dry-run --debug
```

## Rollbacks and release history

### Rollback descriptions

In Helm 4.3.0, `helm rollback --description` records a reason for the rollback.
The limit is 256 Unicode code points.
(Batch `2026-09-helm-helm-release-notes`.)

```sh
helm rollback my-release 3 --description "Restore the last working configuration"
```

### Rollback target revisions

Helm 4.3.0 adds an opt-in column to `helm history` that shows the target
revision for rollback entries. (Batch `2026-09-helm-helm-release-notes`.)

```sh
helm history my-release --show-rollback-revision
```

## Test log collection

`helm test --logs` collects logs from every container in a test pod.
(Batch `4.2.4`.)

In Helm 4.3.0, `helm test --logs` skips non-Pod test hooks during log
collection. (Batch `2026-09-helm-helm-release-notes`.)

## Local chart caching

Helm 4 caches chart data locally by content, so references to identical chart
content can share cached data. (Batch `4.2.3`.)

## OCI chart delivery

### Image indices and digest prefixes

Helm 4.2 can pull charts through OCI image indices. The chart downloader also
handles the algorithm prefix in OCI digests, such as `sha256:`.
(Batch `4.2.3`.)

### Push token scopes

When `helm push` uses token authentication, it requests both `pull` and `push`
permissions on the target OCI repository. (Batch `4.2.4`.)

### Dependency downloads during upgrades

The dependency downloader uses the `helm upgrade` registry client, so OCI
chart dependencies can be fetched with the configured registry
authentication. (Batch `4.2.4`.)

### Credentials on plain HTTP fallback

Helm 3.22.0 keeps registry credentials when its OCI client falls back to
plain HTTP. (Batch `2026-09-helm-helm-release-notes`.)

### Registry transport configuration

Helm 4.3.2 consistently uses a configurable HTTP transport for OCI registry
connections so it can apply its connection settings.
(Batch `2026-11-helm-helm-release-notes`.)
