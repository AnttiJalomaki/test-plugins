# CLI and Runtime

## Command and configuration compatibility

### Removal of the AWS subcommand

Trivy 0.53.0 removed `trivy aws`. Remove that invocation from scripts when upgrading from earlier releases.

### Missing configuration files

Since 0.54.0, Trivy fails if the file explicitly supplied through `--config` is missing.

### Missing ignore files

Since 0.57.0, Trivy fails if the file explicitly supplied through `--ignorefile` is missing. Version 0.58.0 handles empty ignore files.

### SBOM command flags (0.63.0)

`trivy sbom` rejects `--skip-dir` and `--skip-files`.

### Server URL validation (0.65.0)

Trivy validates the URL passed to `--server`. Use a server URL with a scheme, such as `--server http://localhost:4954`.

### Cloud CLI (0.68.0)

Cloud functionality is available through the `trivy cloud` command.

### Configuration file JSON Schema (0.69.0)

Use the JSON Schema for `trivy.yaml` to validate configuration keys and values in editors and validation tools.

### Generated default configuration (0.59.0)

`--generate-default-config` omits hidden flags from the generated configuration.

### Config-only options (0.68.0)

For options available only through configuration, `IsSet()` reflects whether a value was explicitly supplied. Defaults leave those options unset.

### Compliance flag values (0.63.0)

CLI argument parsing accepts `--compliance` values outside the predefined list.

## Plugins and WebAssembly modules

### Plugin version selection

Starting in 0.52.0, you can select the Trivy plugin version to install.

### Nested plugin archives

Trivy 0.53.0 can install plugins distributed in nested archives.

### Plugin index updates (0.66.0)

Updating the plugin index (`index.yaml`) preserves installed plugins.

### WebAssembly module builds (0.61.0)

Build Trivy WebAssembly modules with the standard Go toolchain.

### WebAssembly module output (0.70.0)

Trivy stops forwarding WebAssembly module standard output to its own standard output.

## Diagnostics, lifecycle, and database access

### CLI version checks (0.63.0)

The CLI checks whether a newer Trivy release is available.

### Version-targeted CLI announcements (0.64.0)

CLI announcements can carry version constraints, so a notice can be shown only to users running a matching Trivy version.

### HTTP tracing (0.65.0)

Trivy supports tracing HTTP requests and responses when diagnosing HTTP interactions.

### Graceful shutdown (0.65.0)

Trivy handles shutdown signals so an interrupted run can shut down gracefully.

### Analysis errors when a scan is canceled (0.71.1)

When an analysis failure triggers cancellation, Trivy reports the original analysis error.

### Missing vulnerability database recovery (0.67.0)

Trivy downloads the vulnerability database again if the database file is missing and its cached metadata still exists.

### Concurrent vulnerability database access (0.68.0)

Multiple scans can read the same vulnerability database concurrently.

## Go integration and server metadata

### OS package detector options (0.71.0)

Go callers constructing an `ospkg` detector can supply a driver with `WithDriver` and a provider with `WithProvider`.

### OS package scanner options (0.71.1)

`ospkg.NewScanner` forwards detector options to the OS package detector, so Go callers can configure the detector through the scanner constructor.

### Server version endpoint (0.70.0)

The server's `/version` endpoint omits the `JavaDB` and `CheckBundle` fields. Account for their absence when consuming that endpoint.

## Release configuration and security updates

### Docker release configuration (0.72.0)

Trivy's Docker image release configuration uses `dockers_v2`. Migrate downstream copies of that release configuration to the new key.

### Certificate distrust after the eMudhra CA compromise (2026-10-aquasecurity-trivy-release-notes)

Official Trivy v0.76.1 binaries use Go 1.27.3, which includes the certificate distrust mitigation for CVE-2026-111943, and official container images ship an updated Alpine CA trust store that rejects the affected certificate chains. Upgrade to v0.76.1 and redeploy containers, and use Go 1.27.3 or later with an up-to-date runtime CA trust store for source builds.

### Container image security updates (2026-11-aquasecurity-trivy-release-notes)

Upgrade to Trivy v0.76.2 and redeploy the official container image. The image is rebuilt on Alpine 3.24.3 with fixes for `musl` and `musl-utils` (CVE-2026-107891) and includes fixed `libcurl` (24 CVEs, including high-severity CVE-2026-92392) and `brotli-libs` (CVE-2026-111497) from the Alpine `v3.24` package repository.

### Go dependency security updates (2026-11-aquasecurity-trivy-release-notes)

Trivy v0.76.2 uses `golang.org/x/net` v0.62.0 to fix CVE-2026-78661 and CVE-2026-97045 in `golang.org/x/net/html`. It also uses `github.com/go-jose/go-jose/v4` v4.1.6 to fix GHSA-mgcc-cww5-fp2q.
