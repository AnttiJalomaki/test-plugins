---
name: podman-knowledge-patch
description: "Podman"
---

# Podman knowledge patch

Check the version boundary on the relevant rule before applying it.

## References

- [Migration and configuration](references/migration-and-configuration.md)
- [Quadlet](references/quadlet.md)
- [Containers and runtime](references/containers-and-runtime.md)
- [Images, builds, and artifacts](references/images-builds-and-artifacts.md)
- [Kubernetes, network, and storage](references/kubernetes-network-and-storage.md)
- [Machines and platforms](references/machines-and-platforms.md)
- [APIs, bindings, and observability](references/apis-bindings-and-observability.md)

## Breaking changes and deprecations

- Podman 6.0.0 upgrade changes include [component and build requirements](references/migration-and-configuration.md#component-and-build-requirements), [retired platforms and networking backends](references/machines-and-platforms.md#retired-platforms-and-networking-backends), [BoltDB state backend removal](references/migration-and-configuration.md#boltdb-state-backend), [Go module and artifact binding changes](references/apis-bindings-and-observability.md#go-module-and-artifact-binding), and [machine mounts and host configuration](references/machines-and-platforms.md#machine-mounts-and-host-configuration).
- Check [checkpoint image support removal in 5.8.8 and 6.1.3](references/containers-and-runtime.md#checkpoint-image-support-in-podman-run).
- Podman 6.2.0 changes include [Kubernetes seccomp profiles](references/kubernetes-network-and-storage.md#seccomp-profiles-in-kubernetes-yaml), [real-time CPU flags](references/containers-and-runtime.md#real-time-cpu-flags), [image volume defaults](references/kubernetes-network-and-storage.md#default-handling-of-image-volumes), and [signing options on remote pushes](references/images-builds-and-artifacts.md#signing-options-on-remote-pushes).
- Check earlier changes to the [machine volume driver option](references/machines-and-platforms.md#machine-volume-driver-option), [Quadlet comment syntax](references/quadlet.md#quadlet-comment-syntax), and [Docker-compatible image inspection](references/apis-bindings-and-observability.md#docker-compatible-image-inspection).
- See the [Podman 6.0 configuration design target](references/migration-and-configuration.md#podman-60-configuration-design-target) for proposed configuration lookup, removals, and deprecations.

## Common workflows

- [Migrate BoltDB to SQLite](references/migration-and-configuration.md#boltdb-migration) and check the [conditions for recovering from a partial 5.8.0 migration](references/migration-and-configuration.md#recovery-from-partial-boltdb-migration).
- [Install and manage Quadlets](references/quadlet.md#install-and-manage-units), [locate drop-ins and templates](references/quadlet.md#file-discovery-drop-ins-and-templates), or use the [Kubernetes and Quadlet APIs](references/apis-bindings-and-observability.md#kubernetes-and-quadlet-apis).
- [Configure and manage machines](references/machines-and-platforms.md#configure-and-manage-machines) or [connect a remote client](references/apis-bindings-and-observability.md#connect-to-the-service).
- [Generate and run Kubernetes workloads](references/kubernetes-network-and-storage.md#generate-and-run-kubernetes-workloads), [publish ports](references/kubernetes-network-and-storage.md#publish-ports-and-forward-traffic), or [manage volumes](references/kubernetes-network-and-storage.md#manage-volumes-and-mounts).
- [Configure health checks](references/containers-and-runtime.md#configure-health-checks) or consult [events and logs](references/apis-bindings-and-observability.md#events-logs-and-exec).
- [Build images](references/images-builds-and-artifacts.md#build-images), [transfer images](references/images-builds-and-artifacts.md#list-import-and-transfer-images), or [manage OCI artifacts](references/images-builds-and-artifacts.md#manage-oci-artifacts).
