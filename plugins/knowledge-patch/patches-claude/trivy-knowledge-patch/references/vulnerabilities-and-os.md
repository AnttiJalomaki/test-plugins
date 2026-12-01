# Vulnerabilities and Operating Systems

## Distribution overrides and advisory selection

### OS distribution override (0.59.0)

The `--distro` flag sets the OS distribution to use for vulnerability matching, overriding automatic detection.

### Package URLs after an OS override (0.71.0)

When `--distro` overrides the detected operating system, Trivy updates the OS packages' package URLs (PURLs) to reflect the override.

### OS aliases (0.60.0)

OS aliases map to their corresponding OS families during scan analysis.

### Vulnerability severity source (0.60.0)

Use `--vuln-severity-source` to choose which advisory source supplies vulnerability severity ratings.

### Missing vulnerability details (0.72.0)

Trivy assigns `UNKNOWN` severity when vulnerability details are unavailable.

### Architecture-specific Oracle Linux advisories (0.59.0)

Oracle Linux vulnerability matching accounts for the architectures covered by an advisory.

### Third-party Debian and Ubuntu packages (0.69.0)

Trivy uses maintainer metadata to identify third-party packages on Debian. OS vulnerability scanning skips third-party packages on Debian and Ubuntu.

### Third-party packages in shared OS vulnerability detection (0.70.0)

The common OS vulnerability detector skips advisory matching for packages identified as third-party.

### Driver-specific advisory feeds (0.74.0)

Packages covered by a vulnerability driver's own advisory feed remain eligible for matching.

### CentOS Stream vulnerability scanning (0.69.0)

Scans can complete on CentOS Stream while skipping OS vulnerability detection for that distribution.

## RHEL-family packages and build information

### RHEL content sets (0.59.0)

RHEL content set detection also checks `usr/share/buildinfo/`.

### RHEL build information and content sets (0.63.0)

RHEL image analysis also looks for build information in the root layer. Filesystem and VM scans retain content sets for RHEL OS packages.

### RHEL-based image detection (0.67.0)

Trivy can identify RHEL-based images from their `os-release` metadata.

### AlmaLinux 10 and RPM epochs (0.65.0)

Trivy supports vulnerability scanning on AlmaLinux 10. AlmaLinux package analysis also reads RPM epochs from `rpmqa` data so version matching can account for them.

### Rocky Linux modular packages (0.69.0)

Vulnerability matching covers Rocky Linux modular packages.

## APK, Debian, and Bottlerocket packages

### Alpine APK repositories and mixed versions

Trivy 0.26.0 recognizes Alpine `apk` repositories during OS package scanning. It warns when an image mixes Alpine versions.

### Alpine APK maintainers (0.63.0)

APK package analysis extracts maintainer metadata for Alpine packages.

### Wolfi APK database (0.63.0)

Wolfi package analysis recognizes the newer APK database location.

### Debian package file metadata (0.65.0)

Trivy reads `*.md5sums` files for `dpkg` package file metadata.

### Bottlerocket OS packages (0.63.0)

Trivy analyzes installed OS packages on Bottlerocket.

### Bottlerocket vulnerability matching (0.72.0)

Trivy matches Bottlerocket OS packages against vulnerability advisories.

## Specialized images and package providers

### Echo images (0.63.0)

Trivy supports scanning Echo images.

### Echo package versions (0.68.0)

The Echo detector uses the source package version (`SrcVersion`) for vulnerability matching.

### MinimOS (0.63.0)

Trivy supports scanning MinimOS.

### Root.io container images (0.64.0)

Trivy supports vulnerability scanning for Root.io container images.

### Root.io package detection (0.65.0)

Trivy examines the full package version when identifying Root.io packages.

### Root.io advisory severity (0.69.0)

Trivy's vulnerability database can use severity ratings from the Root.io advisory feed.

### Seal package support (0.67.0)

Trivy recognizes Seal packages during scans.

### Vendor-aware Seal package detection (0.71.0)

Seal detection uses vendor information when identifying packages from language files.

### Seal packages without a prefix (0.74.0)

Trivy can identify Seal packages by their version suffix when their names lack a Seal prefix.

### ActiveState images (0.69.0)

Trivy supports scanning ActiveState container images.

### RapidFort curated images (0.74.0)

Trivy supports vulnerability scanning for RapidFort curated container images.

## OS detection and support lifecycles

### OS end-of-life detection (0.64.0)

Trivy includes end-of-life dates for RHEL 10, Ubuntu 25.04, and Ubuntu 20.04 ESM.

### Ubuntu 25.10 lifecycle tracking (0.70.0)

Trivy has end-of-life data for Ubuntu 25.10, so it can check that release's support status.

### Ubuntu 26.04 LTS detection (0.71.0)

Trivy recognizes Ubuntu 26.04 LTS when detecting the operating system.

### Photon OS 5.0 (0.68.0)

Trivy recognizes Photon OS 5.0 as a supported operating system.

### SUSE release lifecycle coverage (0.68.0)

End-of-life detection includes additional openSUSE, Micro, and SLES releases.

## Language package vulnerability matching

### NuGet package names (0.67.0)

Vulnerability matching compares NuGet package names case-insensitively.

### Julia vulnerability scanning (0.69.0)

Trivy can match Julia packages against vulnerability advisories.
