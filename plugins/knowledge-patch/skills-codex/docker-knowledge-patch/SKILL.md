---
name: docker-knowledge-patch
description: "Docker"
---

# Docker knowledge patch

## Reference index

- [BuildKit and Dockerfile Frontend](references/buildkit-dockerfile.md)
- [Buildx, Bake, Imagetools, and Builders](references/buildx.md)
- [Docker Compose 5](references/compose.md)
- [Engine API Compatibility and Deprecations](references/engine-api.md)
- [Go SDK and Docker CLI Integration](references/go-sdk-cli.md)
- [Images, Manifests, Archives, and Registries](references/images-registry.md)
- [Networking, DNS, IPAM, and Firewalls](references/networking.md)
- [Engine Runtime, Daemon, and Platform](references/runtime.md)

## Breaking changes and deprecations

- Engine upgrades and downgrades. [Userland proxy compatibility on upgrade](references/networking.md#userland-proxy-compatibility-on-upgrade), [Linux kernel ipset and downgrade cleanup](references/networking.md#linux-kernel-ipset-and-downgrade-cleanup), and [encrypted overlays during mixed-version upgrades](references/networking.md#encrypted-overlays-during-mixed-version-upgrades).
- Daemon and container defaults. [Cgroup v1 support window](references/runtime.md#cgroup-v1-support-window), [containerd image store on fresh installs](references/images-registry.md#containerd-image-store-on-fresh-installs), [container open-file limits](references/runtime.md#container-open-file-limits), and [environment variables from legacy links](references/networking.md#environment-variables-from-legacy-links).
- Mount, storage-driver, and registry configuration. [Nonrecursive bind mount option](references/runtime.md#nonrecursive-bind-mount-option), [external graph-driver plugins](references/images-registry.md#external-graph-driver-plugins), and [loopback registry defaults](references/images-registry.md#loopback-registry-defaults).
- Engine API and SDK migrations. [API compatibility and daemon endpoints](references/engine-api.md#api-compatibility-and-daemon-endpoints), [network requests and responses](references/engine-api.md#network-requests-and-responses), [legacy fields in the event stream](references/engine-api.md#legacy-fields-in-the-event-stream), and [Go SDK migration](references/go-sdk-cli.md#go-sdk-migration).
- Compose upgrades. [Internal builder removal](references/compose.md#internal-builder-removal) and [image digest reconciliation on upgrade](references/compose.md#image-digest-reconciliation-on-upgrade).
- Buildx deprecations. [Builder alias commands](references/buildx.md#builder-alias-commands-are-deprecated) and [policy file flag rename](references/buildx.md#policy-file-flag-rename).

## Common workflows

- Configure container networks. [Network attachments and addressing](references/networking.md#network-attachments-and-addressing), [IPv6 and address pools](references/networking.md#ipv6-and-address-pools), and [bridge firewalls and published ports](references/networking.md#bridge-firewalls-and-published-ports).
- Configure container mounts. [Mounts and filesystem behavior](references/runtime.md#mounts-and-filesystem-behavior).
- Select image platforms and transfer images. [Image selection and manifests](references/images-registry.md#image-selection-and-manifests), [multiple platforms in image save and load requests](references/engine-api.md#multiple-platforms-in-image-save-and-load-requests), and [Imagetools and registry credentials](references/buildx.md#imagetools-and-registry-credentials).
- Configure builds, provenance, and source policies. [Bake variables, paths, and inputs](references/buildx.md#bake-variables-paths-and-inputs), [provenance and source metadata](references/buildkit-dockerfile.md#provenance-and-source-metadata), and [source policies and verification](references/buildx.md#source-policies-and-verification).
- Run Compose services and publish projects. [Project configuration and resources](references/compose.md#project-configuration-and-resources), [lifecycle and service commands](references/compose.md#lifecycle-and-service-commands), and [publishing and registry access](references/compose.md#publishing-and-registry-access).
