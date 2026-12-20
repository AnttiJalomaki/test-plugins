---
name: podman-knowledge-patch
description: Use when upgrading, configuring, or troubleshooting Podman 5.2 through 6.2 or checking version-specific CLI, Quadlet, Kubernetes, machine, or API behavior.
---

# Podman knowledge patch

## References

- [APIs, bindings, and observability](references/apis-bindings-and-observability.md)
- [Containers and runtime](references/containers-and-runtime.md)
- [Images, builds, and artifacts](references/images-builds-and-artifacts.md)
- [Kubernetes, network, and storage](references/kubernetes-network-and-storage.md)
- [Machines and platforms](references/machines-and-platforms.md)
- [Migration and configuration](references/migration-and-configuration.md)
- [Quadlet](references/quadlet.md)

## Breaking changes

### Component and build requirements
Version boundary: Changed in 6.0.0

Podman 6.0.0 must be used with Buildah 1.44.0, Skopeo 1.23, Netavark and Aardvark 2.0.0, and the configuration files from the container-libs `common/v0.68.0` release. Building Podman requires Go 1.25 or newer.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Retired platforms and networking backends
Version boundary: Removed in 6.0.0

Podman drops support for Intel Macs, Windows 10, and cgroups v1. Use cgroups v2 on Linux and switch from iptables to nftables, CNI to Netavark, and `slirp4netns` to Pasta. The global `--network-cmd-path` option is also removed.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Upgrade checks

- [BoltDB state backend](references/migration-and-configuration.md#boltdb-state-backend)
- [Network isolation](references/kubernetes-network-and-storage.md#network-isolation)
- [Installed Quadlet layout](references/quadlet.md#installed-quadlet-layout)
- [Go module and artifact binding](references/apis-bindings-and-observability.md#go-module-and-artifact-binding)
- [Docker-compatible image inspection](references/apis-bindings-and-observability.md#docker-compatible-image-inspection)
- [Checkpoint image support in podman run](references/containers-and-runtime.md#checkpoint-image-support-in-podman-run)

## Deprecations

- [Machine volume driver option](references/machines-and-platforms.md#machine-volume-driver-option)
- [BoltDB deprecation warning](references/migration-and-configuration.md#boltdb-deprecation-warning)
- [Rootless storage path](references/migration-and-configuration.md#rootless-storage-path) and [Registry library configuration type](references/migration-and-configuration.md#registry-library-configuration-type) in the 6.0 configuration design
- [Seccomp profiles in Kubernetes YAML](references/kubernetes-network-and-storage.md#seccomp-profiles-in-kubernetes-yaml)
- [Real-time CPU flags](references/containers-and-runtime.md#real-time-cpu-flags)
- [Default handling of image volumes](references/kubernetes-network-and-storage.md#default-handling-of-image-volumes)

## Common workflows

- [Move from BoltDB to SQLite](references/migration-and-configuration.md#move-from-boltdb-to-sqlite)
- [Find configuration files and drop-in precedence in the 6.0 design](references/migration-and-configuration.md#60-configuration-design-target)
- [Install, list, and manage Quadlets](references/quadlet.md#install-list-and-manage-quadlets) or [find unit files and drop-ins](references/quadlet.md#discover-unit-files-and-drop-ins)
- [Generate and run Kubernetes workloads](references/kubernetes-network-and-storage.md#generate-and-run-kubernetes-workloads)
- [Configure a Podman machine](references/machines-and-platforms.md#machine-initialization-and-lifecycle)
- [Configure remote connections](references/apis-bindings-and-observability.md#remote-connections-and-api-compatibility)
- [Adjust container health checks](references/containers-and-runtime.md#health-checks)
- [Work with build contexts](references/images-builds-and-artifacts.md#build-contexts-and-options)
- [Check volume pruning behavior](references/kubernetes-network-and-storage.md#volume-pruning) or [port forwarding](references/kubernetes-network-and-storage.md#port-forwarding-and-pasta)
