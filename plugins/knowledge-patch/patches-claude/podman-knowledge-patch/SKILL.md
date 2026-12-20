---
name: podman-knowledge-patch
description: Podman 5.2 through 6.2.1 changes for upgrades, configuration, and day-to-day use.
---

# Podman knowledge patch

Load this skill when upgrading Podman or checking version-specific behavior for the CLI, Quadlet, Podman Machine, or APIs.

## Reference index

- [APIs, bindings, and observability](references/apis-bindings-and-observability.md)
- [Containers and runtime](references/containers-and-runtime.md)
- [Images, builds, and artifacts](references/images-builds-and-artifacts.md)
- [Kubernetes, network, and storage](references/kubernetes-network-and-storage.md)
- [Machines and platforms](references/machines-and-platforms.md)
- [Migration and configuration](references/migration-and-configuration.md)
- [Quadlet](references/quadlet.md)

## Breaking changes and deprecations

- **Podman 6.0 upgrade.** Check [retired platforms and networking backends](references/machines-and-platforms.md#retired-platforms-and-networking-backends), [component and build requirements](references/migration-and-configuration.md#component-and-build-requirements), [BoltDB migration](references/migration-and-configuration.md#boltdb-migration), and [Go module and artifact binding changes](references/apis-bindings-and-observability.md#go-module-and-artifact-binding).
- **Podman 6.0 defaults and layouts.** Check [network isolation](references/kubernetes-network-and-storage.md#network-isolation), [volume pruning](references/kubernetes-network-and-storage.md#volume-pruning), [installed Quadlet layout](references/quadlet.md#installed-quadlet-layout), [machine provider selection](references/machines-and-platforms.md#machine-provider-selection), and [machine mounts and host configuration](references/machines-and-platforms.md#machine-mounts-and-host-configuration).
- **Checkpoint image support.** Check the [removal from `podman run`](references/containers-and-runtime.md#checkpoint-image-support-in-podman-run).
- **Deprecated options and settings.** See the [machine volume driver option](references/machines-and-platforms.md#machine-volume-driver-option), [Kubernetes seccomp annotations](references/kubernetes-network-and-storage.md#seccomp-profiles-in-kubernetes-yaml), [real-time CPU flags](references/containers-and-runtime.md#real-time-cpu-flags), and [image volume handling](references/kubernetes-network-and-storage.md#default-handling-of-image-volumes).
- **Podman 6.0 configuration design.** See the [design-target rules](references/migration-and-configuration.md#podman-60-configuration-design) for file lookup, precedence, overrides, and deprecated configuration settings.

## Common workflows

- Migrate state or recover from a partial migration. [BoltDB migration](references/migration-and-configuration.md#boltdb-migration)
- Install or configure systemd units. [Quadlet installation and management](references/quadlet.md#installation-and-management) · [Discovery, drop-ins, and templates](references/quadlet.md#discovery-drop-ins-and-templates)
- Generate or play workload YAML. [Kubernetes YAML](references/kubernetes-network-and-storage.md#kubernetes-yaml)
- Set up a VM or diagnose connectivity. [Providers and VM setup](references/machines-and-platforms.md#providers-and-vm-setup) · [VM connections and networking](references/machines-and-platforms.md#vm-connections-and-networking)
- Build, transfer, or sign images and work with artifacts. [Image builds](references/images-builds-and-artifacts.md#image-builds) · [Image transfer](references/images-builds-and-artifacts.md#image-transfer) · [Registry credentials and image trust](references/images-builds-and-artifacts.md#registry-credentials-and-image-trust) · [OCI artifacts](references/images-builds-and-artifacts.md#oci-artifacts)
- Update containers or troubleshoot their health and behavior. [Container and pod lifecycle](references/containers-and-runtime.md#container-and-pod-lifecycle) · [Health checks](references/containers-and-runtime.md#health-checks) · [Inspection and diagnostics](references/apis-bindings-and-observability.md#inspection-and-diagnostics)
- Configure networking and manage volumes. [Network configuration and DNS](references/kubernetes-network-and-storage.md#network-configuration-and-dns) · [Port forwarding and host access](references/kubernetes-network-and-storage.md#port-forwarding-and-host-access) · [Volumes and storage](references/kubernetes-network-and-storage.md#volumes-and-storage)
- Connect a client or check API changes. [Connections and API compatibility](references/apis-bindings-and-observability.md#connections-and-api-compatibility) · [Go bindings](references/apis-bindings-and-observability.md#go-bindings) · [Events and logs](references/apis-bindings-and-observability.md#events-and-logs)
