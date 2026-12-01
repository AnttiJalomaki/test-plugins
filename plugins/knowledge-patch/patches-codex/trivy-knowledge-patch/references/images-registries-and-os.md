# Images, Registries, and Operating Systems

## Retrieve images and configure registry access

### Registry mirrors

(0.59.0) Container image scans can pull images through configured registry mirrors.

### Registry login scope

(0.60.0) `trivy registry login` authenticates without requesting a repository scope.

### GHCR artifact authentication

(0.59.0) Artifact downloads from GHCR use `GITHUB_TOKEN` when it is set.

### Custom CA certificates

(0.68.0) Use `--cacert` to supply a CA certificate file for TLS verification.

```sh
trivy image --cacert ./ca.pem registry.example.com/app:latest
```

### Dual-stack ECR endpoints

(0.68.0) Trivy accepts dual-stack ECR registry endpoints for image scans over IPv4 or IPv6.

### Docker context resolution

(0.65.0) Image scans can resolve a Docker context to locate the Docker daemon.

### Unsupported remote artifacts

(0.64.0) Remote image retrieval rejects unsupported artifact types. Use a container image reference when scanning images from a registry that also stores other artifacts.

### OCI artifact filename validation

(0.71.1) Trivy validates OCI artifact filenames and rejects invalid names.

### Misconfiguration checks registry

Trivy 0.58.0 uses `mirror.gcr.io` as the default registry for the `trivy-checks` bundle. Account for that host when configuring registry access.

## Inspect image layers and package inventory

### Image layer size limit

(0.59.0) Image scans fail early when the combined size of the image layers exceeds the scan limit.

### Image layer metadata

(0.62.0) Container image scan reports include metadata for the image layers.

### Image references and archive tags

(0.68.0) Image scan reports include the image reference in their metadata. Trivy reads `RepoTags` from Docker image archives, so locally saved images can retain their tags during scanning.

### Duplicate dpkg packages across layers

(0.59.0) Image scans deduplicate the same `dpkg` package when it appears at different paths in different layers.

### OS package deduplication with embedded SBOMs

(0.72.0) Image scans deduplicate OS packages deterministically when the image contains an embedded SBOM.

### Layer attribution for custom resources

(0.72.0) Image scans attribute custom resources found in the merged filesystem to their originating layers.

## Scan virtual machines and package archives

### Ext2 and Ext3 filesystem images

Trivy 0.55.0 can scan a filesystem image directly with `trivy vm`, including images containing Ext2 or Ext3 filesystems without a partition table.

### Standalone RPM archives

Trivy 0.56.0 can analyze `.rpm` archive files directly.

## Override the operating system and choose advisories

### OS distribution override

(0.59.0) The `--distro` flag sets the OS distribution to use for vulnerability matching, overriding automatic detection.

(0.71.0) When `--distro` overrides the detected operating system, Trivy updates the OS packages' package URLs (PURLs) to reflect the override.

### Vulnerability severity source

(0.60.0) Use `--vuln-severity-source` to choose which advisory source supplies vulnerability severity ratings.

### Missing vulnerability details

(0.72.0) Trivy assigns `UNKNOWN` severity when vulnerability details are unavailable.

### OS aliases

(0.60.0) OS aliases map to their corresponding OS families during scan analysis.

### Architecture-specific Oracle Linux advisories

(0.59.0) Oracle Linux vulnerability matching accounts for the architectures covered by an advisory.

### Third-party Debian and Ubuntu packages

(0.69.0) Trivy uses maintainer metadata to identify third-party packages on Debian. OS vulnerability scanning skips third-party packages on Debian and Ubuntu.

(0.70.0) The common OS vulnerability detector skips advisory matching for packages identified as third-party.

### Driver-specific advisory feeds

(0.74.0) Packages covered by a vulnerability driver's own advisory feed remain eligible for matching.

### OS package detector options

(0.71.0) Go callers constructing an `ospkg` detector can supply a driver with `WithDriver` and a provider with `WithProvider`.

### OS package scanner options

(0.71.1) `ospkg.NewScanner` forwards detector options to the OS package detector, so Go callers can configure the detector through the scanner constructor.

## Detect distributions and match their packages

### Bottlerocket OS packages

(0.63.0) Trivy analyzes installed OS packages on Bottlerocket.

(0.72.0) Trivy matches Bottlerocket OS packages against vulnerability advisories.

### Echo images

(0.63.0) Trivy supports scanning Echo images.

(0.68.0) The Echo detector uses the source package version (`SrcVersion`) for vulnerability matching.

### MinimOS

(0.63.0) Trivy supports scanning MinimOS.

### AlmaLinux 10 and RPM epochs

(0.65.0) Trivy supports vulnerability scanning on AlmaLinux 10. AlmaLinux package analysis also reads RPM epochs from `rpmqa` data so version matching can account for them.

### RHEL content sets

(0.59.0) RHEL content set detection also checks `usr/share/buildinfo/`.

(0.63.0) RHEL image analysis also looks for build information in the root layer. Filesystem and VM scans retain content sets for RHEL OS packages.

(0.67.0) Trivy can identify RHEL-based images from their `os-release` metadata.

### Rocky Linux modular packages

(0.69.0) Vulnerability matching covers Rocky Linux modular packages.

### Debian package file metadata

(0.65.0) Trivy reads `*.md5sums` files for `dpkg` package file metadata.

### Alpine APK repositories and mixed versions

Trivy 0.26.0 recognizes Alpine `apk` repositories during OS package scanning. It warns when an image mixes Alpine versions.

(0.63.0) APK package analysis extracts maintainer metadata for Alpine packages.

### Wolfi APK database

(0.63.0) Wolfi package analysis recognizes the newer APK database location.

### CentOS Stream vulnerability scanning

(0.69.0) Scans can complete on CentOS Stream while skipping OS vulnerability detection for that distribution.

### Photon OS 5.0

(0.68.0) Trivy recognizes Photon OS 5.0 as a supported operating system.

### Ubuntu 26.04 LTS detection

(0.71.0) Trivy recognizes Ubuntu 26.04 LTS when detecting the operating system.

## Scan vendor images and recognize vendor packages

### Root.io container images

(0.64.0) Trivy supports vulnerability scanning for Root.io container images.

(0.65.0) Trivy examines the full package version when identifying Root.io packages.

(0.69.0) Trivy's vulnerability database can use severity ratings from the Root.io advisory feed.

### Seal package support

(0.67.0) Trivy recognizes Seal packages during scans.

(0.71.0) Seal detection uses vendor information when identifying packages from language files.

(0.74.0) Trivy can identify Seal packages by their version suffix when their names lack a Seal prefix.

### ActiveState images

(0.69.0) Trivy supports scanning ActiveState container images.

### RapidFort curated images

(0.74.0) Trivy supports vulnerability scanning for RapidFort curated container images.

## Check operating-system lifecycle data

### OS end-of-life detection

(0.64.0) Trivy includes end-of-life dates for RHEL 10, Ubuntu 25.04, and Ubuntu 20.04 ESM.

### Ubuntu 25.10 lifecycle tracking

(0.70.0) Trivy has end-of-life data for Ubuntu 25.10, so it can check that release's support status.

### SUSE release lifecycle coverage

(0.68.0) End-of-life detection includes additional openSUSE, Micro, and SLES releases.

## Collect Kubernetes workloads and reports

### Kubernetes workloads with multiple containers

Kubernetes scans cover multiple containers in a workload starting in 0.57.0. The release marks this as a breaking change.

### Kubernetes node collection on unknown platforms

Kubernetes node collection supports platform-dependent commands. From 0.58.0, it falls back to default commands when the platform is unrecognized.

### Kubernetes controller coverage

(0.61.0) Kubernetes scans now cover controllers.

### Kubernetes namespaced resources

(0.63.0) Kubernetes scans discover components from namespaced resources.

### Kubernetes package relationships

(0.60.0) Kubernetes scans honor the `PkgRelationships` option when selecting which packages to include by dependency relationship.

### Kubernetes configuration annotations

(0.62.0) Kubernetes scans ignore the `last-applied-configuration` annotation when inspecting resources.

### Full Kubernetes reports

(0.61.0) Kubernetes scans emit the full report when you request `--report all`, for example with `trivy k8s --report all cluster`.

### Kubernetes summary reports

(0.62.0) The Kubernetes summary report omits misconfiguration checks that passed.
