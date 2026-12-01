# Artifacts and Registries

## Registry access and certificates

### Registry mirrors (0.59.0)

Container image scans can pull images through configured registry mirrors.

### Registry login scope (0.60.0)

`trivy registry login` authenticates without requesting a repository scope.

### GHCR artifact authentication (0.59.0)

Artifact downloads from GHCR use `GITHUB_TOKEN` when it is set.

### Dual-stack ECR endpoints (0.68.0)

Trivy accepts dual-stack ECR registry endpoints for image scans over IPv4 or IPv6.

### Custom CA certificates (0.68.0)

Use `--cacert` to supply a CA certificate file for TLS verification.

```sh
trivy image --cacert ./ca.pem registry.example.com/app:latest
```

### Misconfiguration checks registry

Trivy 0.58.0 uses `mirror.gcr.io` as the default registry for the `trivy-checks` bundle. Account for that host when configuring registry access.

## Image retrieval and validation

### Docker context resolution (0.65.0)

Image scans can resolve a Docker context to locate the Docker daemon.

### Unsupported remote artifacts (0.64.0)

Remote image retrieval rejects unsupported artifact types. Use a container image reference when scanning images from a registry that also stores other artifacts.

### OCI artifact filename validation (0.71.1)

Trivy validates OCI artifact filenames and rejects invalid names.

### Image layer size limit (0.59.0)

Image scans fail early when the combined size of the image layers exceeds the scan limit.

## Image layers and package deduplication

### Duplicate dpkg packages across layers (0.59.0)

Image scans deduplicate the same `dpkg` package when it appears at different paths in different layers.

### OS package deduplication with embedded SBOMs (0.72.0)

Image scans deduplicate OS packages deterministically when the image contains an embedded SBOM.

### Layer attribution for custom resources (0.72.0)

Image scans attribute custom resources found in the merged filesystem to their originating layers.

## Filesystem, VM, and archive inputs

### Ext2 and Ext3 filesystem images

Trivy 0.55.0 can scan a filesystem image directly with `trivy vm`, including images containing Ext2 or Ext3 filesystems without a partition table.

### Standalone RPM archives

Trivy 0.56.0 can analyze `.rpm` archive files directly.

### Filesystem analysis at known paths (0.61.0)

Filesystem scans include files at known static paths when running post-analyzers.

### Custom file patterns (0.61.0)

`--file-patterns` applies to all post-analyzers, so they honor custom file matches.

## Kubernetes collection and reports

### Kubernetes workloads with multiple containers

Kubernetes scans cover multiple containers in a workload starting in 0.57.0. The release marks this as a breaking change.

### Kubernetes controller coverage (0.61.0)

Kubernetes scans now cover controllers.

### Kubernetes namespaced resources (0.63.0)

Kubernetes scans discover components from namespaced resources.

### Kubernetes package relationships (0.60.0)

Kubernetes scans honor the `PkgRelationships` option when selecting which packages to include by dependency relationship.

### Kubernetes node collection on unknown platforms

Kubernetes node collection supports platform-dependent commands. From 0.58.0, it falls back to default commands when the platform is unrecognized.

### Kubernetes configuration annotations (0.62.0)

Kubernetes scans ignore the `last-applied-configuration` annotation when inspecting resources.

### Full Kubernetes reports (0.61.0)

Kubernetes scans emit the full report when you request `--report all`, for example with `trivy k8s --report all cluster`.

### Kubernetes summary reports (0.62.0)

The Kubernetes summary report omits misconfiguration checks that passed.

## Release signature verification

### Release signature bundles

For Trivy 0.74.0, download `trivy_0.74.0_checksums.txt.sigstore.json` to verify the signature on `trivy_0.74.0_checksums.txt`. Packages with their own bundle can be verified directly, for example `trivy_0.74.0_Linux-32bit.deb` with `trivy_0.74.0_Linux-32bit.deb.sigstore.json`.
