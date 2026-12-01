# CLI, Reports, and Runtime

## Adapt scripts and configuration

### Removal of the AWS subcommand

Trivy 0.53.0 removed `trivy aws`. Remove that invocation from scripts when upgrading from earlier releases.

### Package listing is enabled by default

(0.67.0) `--list-all-pkgs` now defaults to `true`, so JSON scan reports include packages without findings. To omit the full package list, set the flag explicitly to false.

```sh
trivy image --format json --list-all-pkgs=false alpine:3.22
```

### Missing configuration files

Since 0.54.0, Trivy fails if the file explicitly supplied through `--config` is missing.

### Missing ignore files

Since 0.57.0, Trivy fails if the file explicitly supplied through `--ignorefile` is missing. Version 0.58.0 handles empty ignore files.

### SBOM command flags

(0.63.0) `trivy sbom` rejects `--skip-dir` and `--skip-files`.

### Server URL validation

(0.65.0) Trivy validates the URL passed to `--server`. Use a server URL with a scheme, such as `--server http://localhost:4954`.

### Generated default configuration

(0.59.0) `--generate-default-config` omits hidden flags from the generated configuration.

### Configuration file JSON Schema

(0.69.0) Use the JSON Schema for `trivy.yaml` to validate configuration keys and values in editors and validation tools.

### Config-only options

(0.68.0) For options available only through configuration, `IsSet()` reflects whether a value was explicitly supplied. Defaults leave those options unset.

### Compliance flag values

(0.63.0) CLI argument parsing accepts `--compliance` values outside the predefined list.

### Cloud CLI

(0.68.0) Cloud functionality is available through the `trivy cloud` command.

### CLI version checks

(0.63.0) The CLI checks whether a newer Trivy release is available.

### Version-targeted CLI announcements

(0.64.0) CLI announcements can carry version constraints, so a notice can be shown only to users running a matching Trivy version.

## Select files and run scans

### Filesystem analysis at known paths

(0.61.0) Filesystem scans include files at known static paths when running post-analyzers.

### Custom file patterns

(0.61.0) `--file-patterns` applies to all post-analyzers, so they honor custom file matches.

### JSONC input

(0.63.0) Trivy accepts comments and trailing commas in JSONC input.

```jsonc
{
  // Enable the feature.
  "enabled": true,
}
```

### Graceful shutdown

(0.65.0) Trivy handles shutdown signals so an interrupted run can shut down gracefully.

### Analysis errors when a scan is canceled

(0.71.1) When an analysis failure triggers cancellation, Trivy reports the original analysis error.

### HTTP tracing

(0.65.0) Trivy supports tracing HTTP requests and responses when diagnosing HTTP interactions.

### Missing vulnerability database recovery

(0.67.0) Trivy downloads the vulnerability database again if the database file is missing and its cached metadata still exists.

### Concurrent vulnerability database access

(0.68.0) Multiple scans can read the same vulnerability database concurrently.

## Consume report identities and package metadata

### Scan target and report IDs

(0.68.0) Use `ArtifactID` to identify a scan target across reports. Image artifact IDs account for the registry and repository, and each individual report has a UUIDv7 `ReportID`.

### Vulnerability fingerprints

(0.68.0) Scan reports generate fingerprints for vulnerability findings so consumers can correlate findings across reports.

### Package analyzer provenance

(0.69.0) Package metadata includes `AnalyzedBy`, which identifies the analyzer that detected the package.

### Package deduplication by path

(0.65.0) Package deduplication takes the file path into account, so copies found at different paths can be reported separately.

### Package relationship metadata

(0.63.0) Julia package analysis populates the `Relationship` field. Client/server scans preserve package `Relationship` values across RPC.

### Package repository class in client/server scans

(0.72.0) Client/server scans preserve a package's repository class when sending its metadata to the server.

### Scanner version in JSON reports

(0.69.0) JSON reports record the Trivy version that generated them.

### Server version in JSON scan reports

(0.70.0) JSON reports from client/server scans include the Trivy server version.

### Server version endpoint

(0.70.0) The server's `/version` endpoint omits the `JavaDB` and `CheckBundle` fields. Account for their absence when consuming that endpoint.

## Consume repository and formatted reports

### Git metadata in reports

(0.65.0) Repository scan reports include Git repository metadata.

(0.66.0) Filesystem scan reports retain Git repository metadata on a cache hit.

(0.66.0) Trivy sanitizes Git repository URLs before including them in report metadata.

(0.68.0) A `trivy fs` scan reports the artifact type as `repository` when it detects Git information.

### Report summary table

(0.60.0) Table-format scan reports include a summary alongside the individual findings.

### CVSS v4 in scan responses

Scan responses include CVSS v4 scores and vectors when available starting in 0.58.0.

### Modified findings in JSON

Trivy 0.55.0 can export modified findings in JSON through `ExperimentalModifiedFindings`. The collection can include license and secret findings filtered by Rego.

### SARIF description escaping

(0.60.0) SARIF reports preserve the original text in `shortDescription` and `fullDescription` without HTML escaping.

(0.65.0) SARIF vulnerability reports include CVSS vector strings.

(0.70.0) SARIF reports for Git repository scans set the `ROOTPATH` URI to the repository root so consumers can resolve relative finding locations.

### Misconfiguration locations in JUnit

(0.63.0) JUnit reports include the location of each misconfiguration finding.

### Report template file validation

(0.70.0) Trivy validates the filename extension when loading a report template from a file.

### GitLab report link arrays

(0.71.0) The `gitlab.tpl` report template emits `links` arrays without trailing commas so strict JSON parsers can read them.

## Install and maintain plugins

### Plugin version selection

Starting in 0.52.0, you can select the Trivy plugin version to install.

Trivy 0.53.0 can install plugins distributed in nested archives.

(0.66.0) Updating the plugin index (`index.yaml`) preserves installed plugins.

## Build and operate WebAssembly modules

### WebAssembly module builds

(0.61.0) Build Trivy WebAssembly modules with the standard Go toolchain.

(0.70.0) Trivy stops forwarding WebAssembly module standard output to its own standard output.

## Verify releases and update deployed Trivy

### Release signature bundles

For Trivy 0.74.0, download `trivy_0.74.0_checksums.txt.sigstore.json` to verify the signature on `trivy_0.74.0_checksums.txt`. Packages with their own bundle can be verified directly, for example `trivy_0.74.0_Linux-32bit.deb` with `trivy_0.74.0_Linux-32bit.deb.sigstore.json`.

### Docker release configuration

(0.72.0) Trivy's Docker image release configuration uses `dockers_v2`. Migrate downstream copies of that release configuration to the new key.

### Certificate distrust after the eMudhra CA compromise

Source batch: 2026-10-aquasecurity-trivy-release-notes.

Official Trivy v0.76.1 binaries use Go 1.27.3, which includes the certificate distrust mitigation for CVE-2026-111943, and official container images ship an updated Alpine CA trust store that rejects the affected certificate chains. Upgrade to v0.76.1 and redeploy containers, and use Go 1.27.3 or later with an up-to-date runtime CA trust store for source builds.

### Container image security updates

Source batch: 2026-11-aquasecurity-trivy-release-notes.

Upgrade to Trivy v0.76.2 and redeploy the official container image. The image is rebuilt on Alpine 3.24.3 with fixes for `musl` and `musl-utils` (CVE-2026-107891) and includes fixed `libcurl` (24 CVEs, including high-severity CVE-2026-92392) and `brotli-libs` (CVE-2026-111497) from the Alpine `v3.24` package repository.

### Go dependency security updates

Source batch: 2026-11-aquasecurity-trivy-release-notes.

Trivy v0.76.2 uses `golang.org/x/net` v0.62.0 to fix CVE-2026-78661 and CVE-2026-97045 in `golang.org/x/net/html`. It also uses `github.com/go-jose/go-jose/v4` v4.1.6 to fix GHSA-mgcc-cww5-fp2q.
