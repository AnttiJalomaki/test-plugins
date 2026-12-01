---
name: helm-knowledge-patch
description: Helm
version: "4.3.2"
license: MIT
metadata:
  author: Nevaberry
---


# Helm Knowledge Patch

Load this skill when migrating Helm integrations, working with charts and
templates, or diagnosing release operations and OCI chart delivery.

## Reference index

| Reference | Topics |
| --- | --- |
| [Migration, SDK, Plugins, and Compatibility](references/migration-sdk-and-plugins.md) | Post-renderer migration, WebAssembly plugins, Go SDK, plugin verification, binaries, Kubernetes compatibility, maintenance and Helm 3 support |
| [Charts, Templates, and Values](references/charts-and-values.md) | Experimental chart API, template functions and diagnostics, values coalescing, chart archives, provenance verification and version constraints |
| [Operations and Chart Delivery](references/operations-and-delivery.md) | Install, apply, wait, uninstall, rollback, history, tests, caching, OCI authentication, downloads and transport |

## Migration and deprecations

### Post-renderers and plugins

Helm 4 supports WebAssembly-based plugins and runs post-renderers through the
plugin system. Migrate Helm 3 post-renderer integrations to Helm 4 plugins.

Helm 4.2 enforces the presence of provenance when plugin verification applies
and hardens plugin version path handling.

### Embedded Go SDK

Helm 4 changes public Go SDK APIs and adds support for multiple chart API
versions. The SDK uses Go's `slog` for structured logging in applications that
embed Helm.

### Deprecated template notes flags

The unused `helm template` flags `--hide-notes` and `--render-subchart-notes`
are deprecated. Remove them from template invocations.

## Release operations

### Clean up failed installations

Helm 4.2 restores `helm install --atomic` to clean up a failed installation
automatically.

```sh
helm install my-release ./chart --atomic
```

### Server-side apply

Helm 4 supports Kubernetes server-side apply. In Helm 4.2, SDK actions use
the same server-side apply defaults as their CLI counterparts.
Helm retries conflicts during server-side apply in Helm 4.2.4.

### Waiting and CRD establishment

Helm 4 uses kstatus to watch resources while waiting. Helm 4.2 adds
finer-grained wait context options and ends the wait when a resource reports
failure.

Helm 4.3.1 waits for newly installed CustomResourceDefinitions (CRDs) to become
established under `HookOnlyStrategy` before continuing with chart installation.

### Uninstall ownership checks

Helm 4.3.0 checks that resources belong to the release before deleting them
during `helm uninstall`. Inspect the ownership checks without deleting resources:

```sh
helm uninstall my-release --dry-run --debug
```

### Rollback reasons and history

In Helm 4.3.0, `helm rollback --description` records a reason for the rollback.
The limit is 256 Unicode code points.

```sh
helm rollback my-release 3 --description "Restore the last working configuration"
```

An opt-in `helm history` column shows the target revision for rollback entries:

```sh
helm history my-release --show-rollback-revision
```

### Generated resource names in dry runs

`--dry-run=server` accepts manifests that rely on `metadata.generateName`
for resource names.

## Chart creation, templates, and values

### Experimental chart API v3

Set `HELM_EXPERIMENTAL_CHART_V3` to enable `helm create --chart-api-version`
for creating experimental v3 charts.

```sh
HELM_EXPERIMENTAL_CHART_V3=1 helm create demo --chart-api-version=v3
```

### TOML rendering with error propagation

Helm 4.2 adds `mustToToml`. It renders a value as TOML and fails template
execution if encoding fails.

```gotemplate
{{ dict "port" 8080 | mustToToml }}
```

### Explicit null overrides

In Helm 4.2 chart coalescing:

- An explicit `null` override is preserved when the chart default is an empty
  map (`{}`).
- Chart-default `null` values are omitted when copying defaults into the
  coalesced result.

### Template and values diagnostics

Helm 4.3.0 logs when `lookup` returns an empty result. Enable `--debug`
when troubleshooting a template that depends on a cluster lookup.

Helm 4.3.0 reads values files whose size is an exact multiple of 4096 bytes;
earlier code could silently drop these values.

## Chart packaging and verification

### Reproducible archives and fixed timestamps

Helm 4 produces reproducible chart archives. Repeated packaging with the same
inputs can be verified by comparing archive checksums.

Helm 4.3.0 honors `SOURCE_DATE_EPOCH` when packaging charts. Set it to a Unix
timestamp in seconds to fix the archive timestamp across builds.

```sh
SOURCE_DATE_EPOCH=1700000000 helm package ./chart
```

### GnuPG keyboxes

Helm 4.3.0 accepts GnuPG keybox files as keyrings for chart provenance
verification. Pass `pubring.kbx` directly when verifying a signed chart:

```sh
helm verify ./chart-1.0.0.tgz --keyring ~/.gnupg/pubring.kbx
```

### Chart version constraints

Helm 4.3.0 accepts `||` without surrounding spaces in chart version constraints,
as in `--version '1.2.3||2.0.0'`. When Helm resolves a range, `--debug`
reports the version it selected.

## OCI delivery and command output

### Downloads and authentication

Helm 4.2 can pull charts through OCI image indices. The chart downloader also
handles the algorithm prefix in OCI digests, such as `sha256:`.

In Helm 4.2.4, token-authenticated `helm push` requests both `pull` and `push`
permissions on the target OCI repository. The dependency downloader uses the
`helm upgrade` registry client, so OCI chart dependencies can be fetched with
the configured registry authentication.

### Registry transport

Helm 4.3.2 consistently uses a configurable HTTP transport for OCI registry
connections so it can apply its connection settings.

### Registry diagnostics

Helm 4.3.0 sends registry messages from `helm template` and `helm show` to
stderr, so scripts can read the command output from stdout separately.

### Test logs

In Helm 4.2.4, `helm test --logs` collects logs from every container in a test
pod. In Helm 4.3.0, it skips non-Pod test hooks during log collection.
