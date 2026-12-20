# Kubernetes, network, and storage

Source-batch labels attribute the guidance below; explicit patch versions in the text retain their specific scope.

## Kubernetes workload creation and validation

### Kubernetes workload replay

*Source batch: 5.3.0.*

`podman kube generate` records user namespace settings for pods and containers, and `podman kube play` uses them to recreate that configuration. `podman kube play` also accepts `kind: Job` manifests and volumes of type `image`.

### Multi-file Kubernetes manifests

*Source batch: 5.7.0.*

Use `podman kube play db.yaml app.yaml` and `podman kube down app.yaml db.yaml` to create or remove workloads from several files in one invocation. A Quadlet `.kube` unit can also reference multiple YAML files.

### Kubernetes container names

*Source batch: 5.7.0.*

Use `podman kube play --no-pod-prefix app.yaml` to keep container names from the manifest without adding the pod name. Choose distinct pod and container names to avoid creation failures.

### Kubernetes YAML validation

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Use `podman kube play --validate` to control how Podman handles unrecognized fields in the manifest.

### Labels on resources created by Kubernetes replay

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Run `podman kube play --label app=demo deployment.yaml` to label the containers, pods, volumes, and secrets created by replay.

### Kubernetes Deployment replicas

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Run `podman kube play --multiple-pods deployment.yaml` to create multiple pods for a Deployment that requests more than one replica.

### Kubernetes replay build contexts

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

`podman kube play --build` can build images from subdirectories of the main build context.

### Kubernetes host port validation

*Source batch: 5.8.6-6.1.0.*

`podman kube play` rejects conflicting `hostPort` bindings during workload creation.

## Kubernetes resources, devices, and health checks

### PID limits in Kubernetes YAML

*Source batch: 5.5.0.*

`podman kube generate` and `podman kube play` preserve per-container PID limits with pod metadata annotations such as `io.podman.annotation.pids-limit/app: "512"` for a container named `app`.

### CPU and memory placement in Kubernetes YAML

*Source batch: 5.6.0.*

`podman kube play` reads `io.podman.annotations.cpuset/<container>` and `io.podman.annotations.memory-nodes/<container>` from pod metadata. The annotations limit the container to specific CPU cores and NUMA memory nodes. Set `lifecycle.stopSignal` on the container to choose its shutdown signal.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: demo
  annotations:
    io.podman.annotations.cpuset/app: "0-2"
    io.podman.annotations.memory-nodes/app: "0"
spec:
  containers:
    - name: app
      image: docker.io/library/alpine:latest
      command: ["sleep", "3600"]
      lifecycle:
        stopSignal: SIGINT
```

### CDI device support

*Source batch: 5.4.0.*

`podman kube play` accepts Container Device Interface (CDI) devices. The Docker-compatible container Create API also honors CDI devices, including GPU requests from Docker Compose.

### Health checks in generated Kubernetes YAML

*Source batch: 5.8.6-6.1.0.*

`podman kube generate` can export a container's health check as a Kubernetes `livenessProbe`.

### Seccomp in Kubernetes manifests

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Set `securityContext.seccompProfile` in the YAML passed to `podman kube play`. Annotation-based seccomp configuration is deprecated and scheduled for removal in Podman 7.0.

## Kubernetes volumes and security fixes

### Volume subpaths in generated Kubernetes YAML

*Source batch: 5.5.0.*

`podman kube generate` now emits the subpath of a volume mount correctly, preserving which directory the container sees when the YAML is replayed.

### Shared memory-backed Kubernetes volumes

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

With `podman kube play`, an `emptyDir` volume declared with `medium: Memory` is shared by the pod's containers and honors `sizeLimit`.

### Executable ConfigMaps and Secrets at pod launch

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

In 6.2.1, files mounted as executable from ConfigMaps and Secrets are executable immediately when `podman kube play` launches the pod.

### Kubernetes YAML security update in 5.6.1

*Source batch: 5.6.0.*

Podman 5.6.1 fixes CVE-2025-9566, which allowed `ConfigMap` and `Secret` volumes in Kubernetes YAML to overwrite host files.

## Host aliases, resolver configuration, and DHCP

### Multiple names for one host entry

*Source batch: 5.3.0.*

`podman run`, `podman create`, and `podman pod create` accept multiple names in a single `--add-host` mapping. Quote the argument in the shell, for example `--add-host 'api;api.internal:192.0.2.10'`.

### Base hosts file

*Source batch: 5.4.0.*

Set `--hosts-file=./hosts` on `podman run`, `podman create`, or `podman pod create` to supply the base file for the generated `/etc/hosts`.

### Suppressing hostname file creation

*Source batch: 5.4.0.*

Pass `--no-hostname` to `podman run`, `podman create`, or `podman pod create` to skip creating `/etc/hostname` in the container.

### Host reachability with Pasta

*Source batch: 5.3.0.*

Podman now uses Pasta's `--map-guest-addr` by default, so containers using Pasta can reach the host through the `host.containers.internal` entry in `/etc/hosts`.

### Hostnames in DHCP requests

*Source batch: 5.4.0.*

Netavark uses the container hostname in DHCP requests for the container.

### DNS search domains

*Source batch: 5.5.0.*

With Netavark 1.15 or later, containers on non-default networks no longer receive `dns.podman` as a search domain. Names in that domain still resolve when queried directly. Podman 5.5.1 restores the host's search domains in the resolver configuration of containers on DNS-enabled networks.

### Resolver option replacement

*Source batch: 5.5.0.*

In 5.5.1, `--dns-opt=ndots:2` on `podman run`, `podman create`, or `podman pod create` replaces the options in the container's `/etc/resolv.conf`.

## Bridge networks, attachment addresses, and routing

### Unmanaged bridges

*Source batch: 5.4.0.*

Set `--opt mode=unmanaged` when creating a Podman bridge network to use an existing host bridge without modifying it.

### Host-side network interface names

*Source batch: 5.4.0.*

On `podman run`, `podman create`, or `podman pod create`, use `--network=app-net:host_interface_name=veth-app` to set the host-side interface name for an attachment to the bridge network `app-net`.

### Network isolation and host aliases

*Source batch: 6.0.0.*

Network isolation is now enabled by default, including for the Docker-compatible API. Containers using `--net=host` now resolve `host.containers.internal` to `127.0.0.1`.

### Network attachment addresses and order

*Source batch: 6.0.0.*

Repeat `ip=` to assign multiple static addresses on one network, for example `--net mynet:ip=10.0.0.2,ip=10.0.0.3`. Podman configures multiple network attachments in command-line order.

### Route types for container networks

*Source batch: 6.0.0.*

With Netavark 2.0, use `podman network create --route 10.20.30.0/24,blackhole app-net` to drop traffic for that destination. The same syntax accepts `unreachable` and `prohibit` route types.

### Idempotent network removal

*Source batch: 5.8.6-6.1.0.*

Use `podman network rm --ignore app-net` in cleanup scripts so an absent network is treated as success.

## Published ports and source IP preservation

### Default host IPs for published ports

*Source batch: 6.0.0.*

Set `default_host_ips` in `containers.conf` to choose which host addresses a published port binds to when the port mapping omits a host IP.

### Experimental Pasta bridge forwarding

*Source batch: 6.0.0.*

Set `rootless_port_forwarder = "pasta"` in `containers.conf` to preserve client source IPs on published ports of rootless bridge networks through Pesto. The default is `rootlessport`. Podman 6.0.1 fixes forwarding failures after container restarts and network reloads with this setting.

### IPv6 forwarding with Pesto

*Source batch: 5.8.6-6.1.0.*

Pesto now preserves client source IPs when forwarding published IPv6 ports for rootless containers.

### Dual-stack port publishing with rootlessport

*Source batch: 2026-09-podman-container-tools-podman-release-notes.*

In Podman 6.1.1, `-p 0.0.0.0:8080:80 -p '[::]:8080:80'` binds separate IPv4 and IPv6 sockets with rootlessport. This restores port forwarding for Podman Machine on WSL.

## Volume mounts and copying

### Named volume subpaths

*Source batch: 5.4.0.*

Use `subpath=` with `--mount type=volume` to expose only a directory within a volume. For example, `podman run --mount type=volume,source=app-data,target=/data,subpath=reports IMAGE` mounts the volume's `reports` directory at `/data`.

### Overlay mounts at image volume paths

*Source batch: 5.4.0.*

A container can use an overlay mount at a path declared as a volume in its image.

### Copying into volumes on stopped containers

*Source batch: 5.4.0.*

`podman cp` can copy into a named volume that must be mounted, such as a plugin-backed volume, while the container is stopped. Podman 5.4.2 fixes a deadlock when the destination volume on a stopped container already contains data.

### Symlinked home directories in rootless mode

*Source batch: 5.2.0.*

Podman 5.2.2 fixes runtime volume path validation in rootless mode on hosts where `/home` is a symlink.

### Mount options

*Source batch: 5.6.0.*

On `podman create` and `podman run`, `--mount source=app-data,target=/data` defaults to `type=volume`. Use `--tmpfs /run:noatime` to disable access-time updates on a tmpfs mount.

### Mounts that require existing volumes

*Source batch: 6.0.0.*

Add `nocreate` to a volume mount to fail when the source volume is absent. For example, `podman run --mount type=volume,source=app-data,target=/data,nocreate IMAGE`. This also works with `podman create` and `podman pod create`. Artifact mounts now validate the artifact at container creation.

### Image-declared volume default

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

`podman create` and `podman run` default to `--image-volume=anonymous` for volumes declared in the image. Explicit `--image-volume=bind` now emits a deprecation warning.

## Volume administration and archive security

### Volume pruning

*Source batch: 6.0.0.*

`podman volume prune` removes only unused anonymous volumes by default. Add `--all` to include unused named volumes and `--dry-run` to list the volumes that would be removed.

### Label filtering during all-volume pruning

*Source batch: 5.8.6-6.1.0.*

`podman volume prune --all --filter label=app=demo` now applies the label filter and limits removal to matching unused volumes.

### Volume renaming

*Source batch: 5.8.6-6.1.0.*

Run `podman volume rename old-data new-data` to rename an unused local volume. A container reference or an external volume driver prevents the rename.

### Volume export from a terminal

*Source batch: 5.6.0.*

`podman volume export` refuses to write the archive to a TTY. Redirect it with `podman volume export app-data > app-data.tar`.

### Host-file protection during image and volume imports

*Source batch: 2026-09-podman-container-tools-podman-release-notes.*

Podman 5.8.7 and 6.1.2 fix CVE-2025-11395, which could let an untrusted archive overwrite host files during `podman load` or `podman volume import`.

### Tar extraction boundaries

*Source batch: 2026-09-podman-container-tools-podman-release-notes.*

Podman 6.1.1 fixes CVE-2026-17106, which could let tar extraction write files outside the destination directory.
