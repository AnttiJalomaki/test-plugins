---
name: helm-knowledge-patch
description: Helm
version: "4.3.2"
license: MIT
metadata:
  author: Nevaberry
---


# Helm Knowledge Patch

Load this skill when migrating Helm integrations, working with chart templates
and values, or using release operations, chart packaging, and OCI delivery.
Use the references for SDK, plugin, and Kubernetes compatibility details.

## Reference index

| Reference | Topics |
| --- | --- |
| [Charts, Templates, and Values](references/charts-and-values.md) | Chart APIs, template functions, lookups, values, version constraints, archive limits |
| [Migration, SDK, Plugins, and Compatibility](references/migration-sdk-and-plugins.md) | Post-renderers, Go SDK, plugin verification, binaries, Kubernetes compatibility, maintenance |
| [Operations and Chart Delivery](references/operations-and-delivery.md) | Install, apply, wait, uninstall, rollback, tests, packaging, verification, OCI, registry output |

## Migration and deprecations

### Post-renderer integrations

Helm 4 supports WebAssembly-based plugins and runs post-renderers through the
plugin system. Migrate Helm 3 post-renderer integrations to Helm 4 plugins.

### Deprecated template flags

The unused `helm template` flags `--hide-notes` and `--render-subchart-notes`
are deprecated. Remove them from template invocations.

### Embedded Go applications

Helm 4 changes public Go SDK APIs and adds support for multiple chart API
versions. The SDK uses Go's `slog` for structured logging in applications that
embed Helm.

## Installation, apply, and resource lifecycle

### Clean up failed installations

Helm 4.2 restores `helm install --atomic` to clean up a failed installation
automatically.

```sh
helm install my-release ./chart --atomic
```

### Server-side apply

Helm 4 supports Kubernetes server-side apply. In Helm 4.2, SDK actions use
the same server-side apply defaults as their CLI counterparts.
Helm 4.2.4 retries conflicts during server-side apply.

### Resource waiting

Helm 4 uses kstatus to watch resources while waiting. Helm 4.2 adds finer-grained
wait context options and ends the wait when a resource reports failure.
Helm 4.3.1 waits for newly installed CustomResourceDefinitions (CRDs) to become
established under `HookOnlyStrategy` before continuing with chart installation.

### Generated names in dry runs

`--dry-run=server` accepts manifests that rely on `metadata.generateName`
for resource names.

### Uninstall ownership checks

Helm 4.3.0 checks that resources belong to the release before deleting them
during `helm uninstall`. Inspect the checks without deleting resources:

```sh
helm uninstall my-release --dry-run --debug
```

## Charts, templates, and values

### Experimental chart API v3

Set `HELM_EXPERIMENTAL_CHART_V3` to enable `helm create --chart-api-version`
for creating experimental v3 charts.

```sh
HELM_EXPERIMENTAL_CHART_V3=1 helm create demo --chart-api-version=v3
```

### TOML with error propagation

Helm 4.2 adds `mustToToml`: it renders a value as TOML and fails template
execution if encoding fails.

```gotemplate
{{ dict "port" 8080 | mustToToml }}
```

### Values handling

Helm 4.2 preserves an explicit `null` override when the chart default is an
empty map (`{}`). It omits chart-default `null` values when copying defaults
into the coalesced result.
Helm 4.3.0 reads values files whose size is an exact multiple of 4096 bytes;
earlier code could silently drop these values.

### Template diagnostics and functions

Helm 4.3.0 logs when `lookup` returns an empty result. Enable `--debug` when
troubleshooting a template that depends on a cluster lookup.
Helm 4.3.0 also adds functions for working with durations in chart templates.
In Helm 3.21.4, `.Files.Lines` accepts an empty chart file without panicking
during template rendering.

## Rollbacks and test logs

### Record a rollback reason

In Helm 4.3.0, `helm rollback --description` records a reason for the rollback.
The limit is 256 Unicode code points.

```sh
helm rollback my-release 3 --description "Restore the last working configuration"
```

### Show rollback targets in history

Helm 4.3.0 adds an opt-in column showing the target revision for rollback
entries in `helm history`.

```sh
helm history my-release --show-rollback-revision
```

### Collect test logs

In Helm 4.2.4, `helm test --logs` collects logs from every container in a test
pod. In Helm 4.3.0, it skips non-Pod test hooks during log collection.

## Packaging, verification, and OCI delivery

### Reproducible archives

Helm 4 produces reproducible chart archives. Repeated packaging with the same
inputs can be verified by comparing archive checksums.
Helm 4.3.0 honors `SOURCE_DATE_EPOCH`; set it to a Unix timestamp in seconds
to fix the archive timestamp across builds.

```sh
SOURCE_DATE_EPOCH=1700000000 helm package ./chart
```

### GnuPG keyboxes

Helm 4.3.0 accepts GnuPG keybox files as keyrings for chart provenance
verification. Pass `pubring.kbx` directly when verifying a signed chart:

```sh
helm verify ./chart-1.0.0.tgz --keyring ~/.gnupg/pubring.kbx
```

### OCI authentication and transport

When `helm push` uses token authentication, Helm 4.2.4 requests both `pull`
and `push` permissions on the target OCI repository.
The dependency downloader uses the `helm upgrade` registry client, so OCI
chart dependencies can be fetched with the configured registry authentication.
Helm 4.3.2 consistently uses a configurable HTTP transport for OCI registry
connections so it can apply its connection settings.

### Registry output in scripts

Helm 4.3.0 sends registry messages from `helm template` and `helm show` to
stderr, so scripts can read command output from stdout separately.

## Compatibility and maintenance

Helm 4 supports the Kubernetes minor version it was compiled against and the
preceding three minors. Newer Kubernetes minors fall outside the compatibility
guarantee. See the migration reference for the concrete compatibility windows,
Helm 3 transition cutoffs, and release-branch maintenance policy.
