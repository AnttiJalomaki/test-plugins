# SBOM, VEX, and Attestations

## Discover SBOMs and preserve applications and packages

### Python distribution SBOMs

(0.69.0) Trivy excludes PEP 770 SBOMs stored under `.dist-info/sboms/` from SBOM discovery.

### Applications from SBOMs

(0.59.0) SBOM analysis attaches nested packages to their applications. Applications of the same type from different SBOM files are preserved.

### SBOM application paths

(0.60.0) When an application's file path cannot be determined from an SBOM, Trivy uses the SBOM file's path for the application.

### Unknown SBOM dependencies

(0.59.0) SBOM analysis uses the root package for `unknown` dependencies when a root package is present.

### OS packages from multiple SBOMs

(0.60.0) Scan analysis retains OS packages from all contributing SBOMs.

(0.65.0) SBOM scan results merge OS packages connected to the dependency graph with OS packages listed outside it.

### Layer information from image SBOMs

(0.59.0) Scan results from SBOMs generated from container images retain layer information.

(0.70.0) Trivy preserves Red Hat `BuildInfo` when reading an SBOM that lacks layer information.

### Package build information

(0.68.0) Client/server scans preserve `buildInfo` in `BlobInfo`. Trivy includes build information as properties in SBOM output.

### CoreOS SBOM support

(0.67.0) Trivy's SBOM support now covers CoreOS.

## Read and update CycloneDX documents

### CycloneDX 1.7 SBOMs

(0.71.0) Trivy supports CycloneDX 1.7, so SBOM workflows can use that specification version.

### CycloneDX framework components

Trivy 0.56.0 treats CycloneDX components whose type is `framework` as libraries when reading an SBOM.

### CycloneDX file components

(0.66.0) Trivy accepts components with `type` set to `file` when reading a CycloneDX SBOM.

### CycloneDX license entries

(0.66.0) Trivy handles multiple license entry types when processing CycloneDX SBOMs.

### CycloneDX structure preservation

(0.67.0) When scanning a CycloneDX SBOM file and writing updated vulnerability information to CycloneDX, Trivy preserves the input SBOM's structure.

### CycloneDX tool manufacturer

(0.64.0) CycloneDX SBOM output includes a `manufacturer` field in the tool metadata.

### SHA-512 in CycloneDX

(0.65.0) CycloneDX SBOMs support SHA-512 hashes.

### CycloneDX CVSS v4 ratings

(0.70.0) CycloneDX output includes available CVSS v4 ratings for reported vulnerabilities.

## Export SPDX documents and license metadata

### Vulnerabilities in SPDX reports

Trivy 0.54.0 supports vulnerability data in SPDX reports.

### SPDX annotations

Starting in 0.57.0, data previously stored in `AttributionTexts` is written as SPDX annotations. Update consumers that read that metadata.

### Licenses outside the SPDX License List

(0.59.0) SPDX output records licenses outside the SPDX License List in `hasExtractedLicensingInfos`.

### SPDX extracted license text

(0.61.0) SPDX export writes extracted license text verbatim.

### SPDX identifier validation

(0.68.0) SBOM processing validates SPDX license identifiers against the SPDX License List.

### SPDX license assertions for non-library packages

(0.70.0) SPDX output uses `NOASSERTION` for `licenseDeclared` and `licenseConcluded` on non-library packages.

### SHA-512 in SPDX output

(0.71.0) Trivy can serialize SHA-512 hashes in SPDX SBOMs.

### SPDX output without a root component

(0.72.0) Trivy can serialize an SPDX SBOM even when it has no root component.

## Load attestations and discover VEX documents

### SBOM attestations

(0.68.0) Image scans can use SBOMs packaged in Sigstore bundles. Trivy also supports SPDX SBOM attestations.

### External VEX referenced by CycloneDX

(0.60.0) When scanning a CycloneDX SBOM, Trivy can load external VEX documents referenced by the SBOM.

### OCI-hosted VEX discovery

(0.74.0) Trivy can discover VEX documents stored as OCI artifacts. It also recognizes OpenVEX carried in generic in-toto OCI referrers.

### OpenVEX for non-root components

Starting in 0.52.0, an OpenVEX statement can target a component below the root product in the SBOM.

## Configure VEX repositories and evaluate dependencies

### TLS per VEX repository

(0.69.0) Configure TLS settings separately for each VEX repository.

### VEX repository document paths

(0.71.1) Trivy loads VEX documents from within their repository directory.

### VEX repository names

(0.74.0) Trivy rejects non-local names in VEX repository configuration.

### VEX handling of dependency cycles

(0.67.0) Trivy retains vulnerability findings for packages whose VEX evaluation encounters a dependency cycle.

### VEX on shared dependencies

(0.68.0) VEX evaluation tracks visits separately for each dependency path, so a package shared by multiple branches can be evaluated along each path.
