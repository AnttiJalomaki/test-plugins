---
name: podman-knowledge-patch
description: "Podman"
---

# Podman knowledge patch

Load this skill when checking which Podman release adds, changes, deprecates, or removes a behavior.

## Reference index

- [APIs, bindings, and observability](references/apis-bindings-and-observability.md)
- [Containers and runtime](references/containers-and-runtime.md)
- [Images, builds, and artifacts](references/images-builds-and-artifacts.md)
- [Kubernetes, network, and storage](references/kubernetes-network-and-storage.md)
- [Machines and platforms](references/machines-and-platforms.md)
- [Migration and configuration](references/migration-and-configuration.md)
- [Quadlet](references/quadlet.md)

## Breaking changes and deprecations

- Podman 6.0.0 upgrades. [Component and build requirements](references/machines-and-platforms.md#component-and-build-requirements), [retired platforms and networking backends](references/machines-and-platforms.md#retired-platforms-and-networking-backends), and [BoltDB state backend removal](references/migration-and-configuration.md#boltdb-state-backend).
- Machine upgrades and deprecations. [Windows MSI upgrade](references/machines-and-platforms.md#windows-msi-upgrade), [machine provider selection](references/machines-and-platforms.md#machine-provider-selection), [machine mounts and host configuration](references/machines-and-platforms.md#machine-mounts-and-host-configuration), and [machine volume driver option](references/machines-and-platforms.md#machine-volume-driver-option).
- API and binding changes. [Go module and artifact binding](references/apis-bindings-and-observability.md#go-module-and-artifact-binding), [Docker-compatible image inspection](references/apis-bindings-and-observability.md#docker-compatible-image-inspection), and [secret deletion through the Compat API](references/apis-bindings-and-observability.md#secret-deletion-through-the-compat-api).
- Podman 6.0.0 management changes. [Installed Quadlet layout](references/quadlet.md#installed-quadlet-layout) and [volume pruning](references/kubernetes-network-and-storage.md#volume-pruning).
- Removal in 5.8.8 and 6.1.3. [Checkpoint image support in podman run](references/containers-and-runtime.md#checkpoint-image-support-in-podman-run).
- Podman 6.2.0 compatibility changes. [Real-time CPU flags](references/containers-and-runtime.md#real-time-cpu-flags), [default handling of image volumes](references/kubernetes-network-and-storage.md#default-handling-of-image-volumes), and [seccomp profiles in Kubernetes YAML](references/kubernetes-network-and-storage.md#seccomp-profiles-in-kubernetes-yaml).
- Configuration proposals. [Podman 6.0 configuration design target](references/migration-and-configuration.md#podman-60-configuration-design-target).

## Common workflows

- [Migrate BoltDB to SQLite](references/migration-and-configuration.md#boltdb-to-sqlite-migration).
- Install and configure Quadlets. [Installation and management](references/quadlet.md#installation-and-management) and [discovery, drop-ins, and templates](references/quadlet.md#discovery-drop-ins-and-templates).
- Create and manage VMs. [Machine providers and provisioning](references/machines-and-platforms.md#machine-providers-and-provisioning) and [Windows installation, WSL, and Hyper-V](references/machines-and-platforms.md#windows-installation-wsl-and-hyper-v).
- [Configure container health checks](references/containers-and-runtime.md#health-checks).
- Build and distribute images. [Image builds](references/images-builds-and-artifacts.md#image-builds) and [image pulls, pushes, and transfers](references/images-builds-and-artifacts.md#image-pulls-pushes-and-transfers).
- Run Kubernetes workloads and configure their resources. [YAML generation and replay](references/kubernetes-network-and-storage.md#kubernetes-yaml-generation-and-replay) and [storage, devices, and container settings](references/kubernetes-network-and-storage.md#kubernetes-storage-devices-and-container-settings).
- Configure networking and volumes. [Networks and DNS](references/kubernetes-network-and-storage.md#networks-and-dns), [port forwarding](references/kubernetes-network-and-storage.md#port-forwarding), and [volume mounts, transfers, and pruning](references/kubernetes-network-and-storage.md#volume-mounts-transfers-and-pruning).
- [Connect to Podman remotely](references/apis-bindings-and-observability.md#remote-connections-and-version-reporting).
