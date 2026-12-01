# Charts, Templates, and Values

## Experimental chart API v3

Set `HELM_EXPERIMENTAL_CHART_V3` to enable `helm create --chart-api-version`
for creating experimental v3 charts. (Batch `4.2.3`.)

```sh
HELM_EXPERIMENTAL_CHART_V3=1 helm create demo --chart-api-version=v3
```

## Template functions and diagnostics

### TOML rendering with error propagation

Helm 4.2 adds the `mustToToml` template function. It renders a value as TOML
and fails template execution if encoding fails. (Batch `4.2.3`.)

```gotemplate
{{ dict "port" 8080 | mustToToml }}
```

### Duration functions

Helm 4.3.0 adds functions for working with durations in chart templates.
[Upstream change](https://github.com/helm/helm/pull/31695).
(Batch `2026-09-helm-helm-release-notes`.)

### Empty chart files

In Helm 3.21.4, `.Files.Lines` accepts an empty chart file without panicking
during template rendering. (Batch `3.21.4`.)

### Empty lookup results

Helm 4.3.0 logs when the `lookup` template function returns an empty result.
Enable `--debug` when troubleshooting a template that depends on a cluster
lookup. (Batch `2026-09-helm-helm-release-notes`.)

### Deprecated template notes flags

The unused `helm template` flags `--hide-notes` and `--render-subchart-notes`
are deprecated. Remove them from template invocations. (Batch `4.2.3`.)

### Registry output streams

Helm 4.3.0 sends registry messages from `helm template` and `helm show` to
stderr, so scripts can read the command output from stdout separately.
(Batch `2026-09-helm-helm-release-notes`.)

## Values and coalescing

### Null overrides and defaults

Helm 4.2 preserves an explicit `null` override when the chart default is an
empty map (`{}`). It omits chart-default `null` values when copying defaults
into the coalesced result. (Batch `4.2.3`.)

### Values files ending at a block boundary

Helm 4.3.0 reads values files whose size is an exact multiple of 4096 bytes.
Earlier code could silently drop these values.
(Batch `2026-09-helm-helm-release-notes`.)

## Packaging and loading chart archives

### Reproducible archives

Helm 4 produces reproducible chart archives. Repeated packaging with the same
inputs can be verified by comparing archive checksums. (Batch `4.2.3`.)

### Fixed archive timestamps

Helm 4.3.0 honors `SOURCE_DATE_EPOCH` when packaging charts. Set it to a Unix
timestamp in seconds to fix the archive timestamp across builds.
(Batch `2026-09-helm-helm-release-notes`.)

```sh
SOURCE_DATE_EPOCH=1700000000 helm package ./chart
```

### Per-file decompression limit

Helm 4.3.0 removes the per-file decompression size limit for files in chart
archives. (Batch `2026-09-helm-helm-release-notes`.)

## Chart provenance verification

Helm 4.3.0 accepts GnuPG keybox files as keyrings for chart provenance
verification. You can pass `pubring.kbx` directly when verifying a signed chart.
(Batch `2026-09-helm-helm-release-notes`.)

```sh
helm verify ./chart-1.0.0.tgz --keyring ~/.gnupg/pubring.kbx
```

## Chart version constraints

Helm 4.3.0 accepts `||` without surrounding spaces in chart version
constraints, as in `--version '1.2.3||2.0.0'`. When Helm resolves a range,
`--debug` reports the version it selected.
(Batch `2026-09-helm-helm-release-notes`.)
