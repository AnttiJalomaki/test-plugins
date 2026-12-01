# Operations and Chart Delivery

## Installation and resource lifecycle

### Atomic installs

Helm 4.2 restores `helm install --atomic` to clean up a failed installation
automatically (4.2.3 batch).

```sh
helm install my-release ./chart --atomic
```

### Server-side apply defaults and conflicts

Helm 4 supports Kubernetes server-side apply. In Helm 4.2, SDK actions use
the same server-side apply defaults as their CLI counterparts (4.2.3 batch).
Helm 4.2.4 retries conflicts during server-side apply.

### Resource waiting with kstatus

Helm 4 uses kstatus to watch resources while waiting. Helm 4.2 adds finer-grained
wait context options and ends the wait when a resource reports failure
(4.2.3 batch).

### CRD establishment under the hook-only wait strategy

Helm 4.3.1 waits for newly installed CustomResourceDefinitions (CRDs) to become
established under `HookOnlyStrategy` before continuing with chart installation
(batch `2026-10-helm-helm-release-notes`).

### Generated resource names in server-side dry runs

`--dry-run=server` accepts manifests that rely on `metadata.generateName`
for resource names (4.2.3 batch).

### Ownership checks during uninstall

Helm 4.3.0 checks that resources belong to the release before deleting them
during `helm uninstall`. Use the following command to inspect ownership checks
without deleting resources (batch `2026-09-helm-helm-release-notes`):

```sh
helm uninstall my-release --dry-run --debug
```

## Rollback records and release history

### Rollback descriptions

In Helm 4.3.0, `helm rollback --description` records a reason for the rollback.
The limit is 256 Unicode code points.

```sh
helm rollback my-release 3 --description "Restore the last working configuration"
```

### Rollback revisions in history

Helm 4.3.0 adds an opt-in column to `helm history` that shows the target
revision for rollback entries.

```sh
helm history my-release --show-rollback-revision
```

## Test log collection

In Helm 4.2.4, `helm test --logs` collects logs from every container in a test
pod. In Helm 4.3.0, `helm test --logs` skips non-Pod test hooks during log
collection.

## Chart caching and packaging

### Local content caching

Helm 4 caches chart data locally by content, so references to identical chart
content can share cached data (4.2.3 batch).

### Reproducible chart archives

Helm 4 produces reproducible chart archives. Repeated packaging with the same
inputs can be verified by comparing archive checksums (4.2.3 batch).

### Fixed archive timestamps

Helm 4.3.0 honors `SOURCE_DATE_EPOCH` when packaging charts. Set it to a Unix
timestamp in seconds to fix the archive timestamp across builds.

```sh
SOURCE_DATE_EPOCH=1700000000 helm package ./chart
```

## Chart provenance verification

Helm 4.3.0 accepts GnuPG keybox files as keyrings for chart provenance
verification. You can pass `pubring.kbx` directly when verifying a signed chart.

```sh
helm verify ./chart-1.0.0.tgz --keyring ~/.gnupg/pubring.kbx
```

## OCI downloads, authentication, and transport

### Chart downloads and digest prefixes

Helm 4.2 can pull charts through OCI image indices. The chart downloader also
handles the algorithm prefix in OCI digests, such as `sha256:` (4.2.3 batch).

### Token scopes for pushes

When `helm push` uses token authentication, Helm 4.2.4 requests both `pull`
and `push` permissions on the target OCI repository.

### Dependency downloads during upgrades

In Helm 4.2.4, the dependency downloader uses the `helm upgrade` registry
client, so OCI chart dependencies can be fetched with the configured registry
authentication.

### Credentials on plain HTTP fallback

Helm 3.22.0 keeps registry credentials when its OCI client falls back to
plain HTTP (batch `2026-09-helm-helm-release-notes`).

### Registry transport configuration

Helm 4.3.2 consistently uses a configurable HTTP transport for OCI registry
connections so it can apply its connection settings
(batch `2026-11-helm-helm-release-notes`).

## Registry diagnostics and command output

Helm 4.3.0 sends registry messages from `helm template` and `helm show` to
stderr, so scripts can read the command output from stdout separately.
