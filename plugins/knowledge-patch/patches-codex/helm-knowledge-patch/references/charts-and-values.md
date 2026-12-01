# Charts, Templates, and Values

## Chart APIs

Helm 4 adds support for multiple chart API versions (4.2.3 batch).

### Experimental chart API v3

Set `HELM_EXPERIMENTAL_CHART_V3` to enable `helm create --chart-api-version`
for creating experimental v3 charts (4.2.3 batch).

```sh
HELM_EXPERIMENTAL_CHART_V3=1 helm create demo --chart-api-version=v3
```

## Template functions and diagnostics

### TOML rendering with error propagation

Helm 4.2 adds `mustToToml`. It renders a value as TOML and fails template
execution if encoding fails (4.2.3 batch).

```gotemplate
{{ dict "port" 8080 | mustToToml }}
```

### Empty chart files

In Helm 3.21.4, `.Files.Lines` accepts an empty chart file without panicking
during template rendering.

### Empty lookup results

Helm 4.3.0 logs when the `lookup` template function returns an empty result.
Enable `--debug` when troubleshooting a template that depends on a cluster
lookup (batch `2026-09-helm-helm-release-notes`).

### Duration functions

Helm 4.3.0 adds functions for working with durations in chart templates.
The changelog links the [upstream change](https://github.com/helm/helm/pull/31695).

### Deprecated notes flags

The unused `helm template` flags `--hide-notes` and `--render-subchart-notes`
are deprecated. Remove them from template invocations (4.2.3 batch).

## Values and coalescing

### Explicit null overrides and chart defaults

Helm 4.2 preserves an explicit `null` override when the chart default is an
empty map (`{}`). It omits chart-default `null` values when copying defaults
into the coalesced result (4.2.3 batch).

### Values files ending at a block boundary

Helm 4.3.0 reads values files whose size is an exact multiple of 4096 bytes.
Earlier code could silently drop these values.

## Chart constraints and archive files

### Version range syntax and diagnostics

Helm 4.3.0 accepts `||` without surrounding spaces in chart version constraints,
as in `--version '1.2.3||2.0.0'`. When Helm resolves a range, `--debug` reports
the version it selected.

### Per-file decompression limit

Helm 4.3.0 removes the per-file decompression size limit for files in chart
archives.
