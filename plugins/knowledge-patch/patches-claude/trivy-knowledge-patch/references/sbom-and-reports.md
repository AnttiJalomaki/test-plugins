# SBOM and Reports

## Package inventories and SBOM relationships

### Applications from SBOMs (0.59.0)

SBOM analysis attaches nested packages to their applications. Applications of the same type from different SBOM files are preserved.

### SBOM application paths (0.60.0)

When an application's file path cannot be determined from an SBOM, Trivy uses the SBOM file's path for the application.

### Unknown SBOM dependencies (0.59.0)

SBOM analysis uses the root package for `unknown` dependencies when a root package is present.

### OS packages from multiple SBOMs (0.60.0)

Scan analysis retains OS packages from all contributing SBOMs.

### OS packages outside SBOM dependency graphs (0.65.0)

SBOM scan results merge OS packages connected to the dependency graph with OS packages listed outside it.

### CoreOS SBOM support (0.67.0)

Trivy's SBOM support now covers CoreOS.

### Python distribution SBOMs (0.69.0)

Trivy excludes PEP 770 SBOMs stored under `.dist-info/sboms/` from SBOM discovery.

## Image SBOMs and build information

### SBOM attestations (0.68.0)

Image scans can use SBOMs packaged in Sigstore bundles. Trivy also supports SPDX SBOM attestations.

### Layer information from image SBOMs (0.59.0)

Scan results from SBOMs generated from container images retain layer information.

### Red Hat build information in SBOM scans (0.70.0)

Trivy preserves Red Hat `BuildInfo` when reading an SBOM that lacks layer information.

## CycloneDX reading and writing

### CycloneDX framework components

Trivy 0.56.0 treats CycloneDX components whose type is `framework` as libraries when reading an SBOM.

### CycloneDX file components (0.66.0)

Trivy accepts components with `type` set to `file` when reading a CycloneDX SBOM.

### CycloneDX license entries (0.66.0)

Trivy handles multiple license entry types when processing CycloneDX SBOMs.

### CycloneDX structure preservation (0.67.0)

When scanning a CycloneDX SBOM file and writing updated vulnerability information to CycloneDX, Trivy preserves the input SBOM's structure.

### CycloneDX 1.7 SBOMs (0.71.0)

Trivy supports CycloneDX 1.7, so SBOM workflows can use that specification version.

### CycloneDX tool manufacturer (0.64.0)

CycloneDX SBOM output includes a `manufacturer` field in the tool metadata.

### SHA-512 in CycloneDX (0.65.0)

CycloneDX SBOMs support SHA-512 hashes.

### CycloneDX CVSS v4 ratings (0.70.0)

CycloneDX output includes available CVSS v4 ratings for reported vulnerabilities.

## SPDX licenses, annotations, and serialization

### Vulnerabilities in SPDX reports

Trivy 0.54.0 supports vulnerability data in SPDX reports.

### SPDX annotations

Starting in 0.57.0, data previously stored in `AttributionTexts` is written as SPDX annotations. Update consumers that read that metadata.

### SPDX identifier validation (0.68.0)

SBOM processing validates SPDX license identifiers against the SPDX License List.

### Licenses outside the SPDX License List (0.59.0)

SPDX output records licenses outside the SPDX License List in `hasExtractedLicensingInfos`.

### SPDX extracted license text (0.61.0)

SPDX export writes extracted license text verbatim.

### SPDX license assertions for non-library packages (0.70.0)

SPDX output uses `NOASSERTION` for `licenseDeclared` and `licenseConcluded` on non-library packages.

### SHA-512 in SPDX output (0.71.0)

Trivy can serialize SHA-512 hashes in SPDX SBOMs.

### SPDX output without a root component (0.72.0)

Trivy can serialize an SPDX SBOM even when it has no root component.

## JSON inventories and report identity

### Package listing is enabled by default (0.67.0)

`--list-all-pkgs` now defaults to `true`, so JSON scan reports include packages without findings. To omit the full package list, set the flag explicitly to false.

```sh
trivy image --format json --list-all-pkgs=false alpine:3.22
```

### Modified findings in JSON

Trivy 0.55.0 can export modified findings in JSON through `ExperimentalModifiedFindings`. The collection can include license and secret findings filtered by Rego.

### Scanner version in JSON reports (0.69.0)

JSON reports record the Trivy version that generated them.

### Server version in JSON scan reports (0.70.0)

JSON reports from client/server scans include the Trivy server version.

### Scan target and report IDs (0.68.0)

Use `ArtifactID` to identify a scan target across reports. Image artifact IDs account for the registry and repository, and each individual report has a UUIDv7 `ReportID`.

### Vulnerability fingerprints (0.68.0)

Scan reports generate fingerprints for vulnerability findings so consumers can correlate findings across reports.

### CVSS v4 in scan responses

Scan responses include CVSS v4 scores and vectors when available starting in 0.58.0.

### Image layer metadata (0.62.0)

Container image scan reports include metadata for the image layers.

### Image references and archive tags (0.68.0)

Image scan reports include the image reference in their metadata. Trivy reads `RepoTags` from Docker image archives, so locally saved images can retain their tags during scanning.

## Repository metadata and locations

### Git metadata in reports (0.65.0)

Repository scan reports include Git repository metadata.

### Repository metadata on filesystem cache hits (0.66.0)

Filesystem scan reports retain Git repository metadata on a cache hit.

### Sanitized Git repository URLs (0.66.0)

Trivy sanitizes Git repository URLs before including them in report metadata.

### Repository artifact type in filesystem scans (0.68.0)

A `trivy fs` scan reports the artifact type as `repository` when it detects Git information.

### SARIF paths for Git scans (0.70.0)

SARIF reports for Git repository scans set the `ROOTPATH` URI to the repository root so consumers can resolve relative finding locations.

## Table, SARIF, JUnit, and template output

### Report summary table (0.60.0)

Table-format scan reports include a summary alongside the individual findings.

### SARIF description escaping (0.60.0)

SARIF reports preserve the original text in `shortDescription` and `fullDescription` without HTML escaping.

### CVSS vectors in SARIF (0.65.0)

SARIF vulnerability reports include CVSS vector strings.

### Misconfiguration locations in JUnit (0.63.0)

JUnit reports include the location of each misconfiguration finding.

### Report template file validation (0.70.0)

Trivy validates the filename extension when loading a report template from a file.

### GitLab report link arrays (0.71.0)

The `gitlab.tpl` report template emits `links` arrays without trailing commas so strict JSON parsers can read them.
