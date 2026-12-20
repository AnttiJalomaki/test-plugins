# Kubernetes, network, and storage

## Kubernetes YAML

### Kubernetes Jobs
Version boundary: Added in 5.3.0

`podman kube generate` can produce Kubernetes Job YAML, and `podman kube play job.yaml` can run a Job from that YAML.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### User namespaces in Kubernetes YAML
Version boundary: Changed in 5.3.0

`podman kube generate` records pod and container user namespace settings in the YAML. `podman kube play` uses that information to reproduce the settings when it creates pods.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Kubernetes image volumes
Version boundary: Added in 5.3.0

`podman kube play` accepts Kubernetes volumes of type `image`, so a workload can mount content from an image as a volume.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Kubernetes Play API archive contexts
Version boundary: Added in 5.3.0

The Kubernetes Play API accepts compressed context directories with the media type `application/x-tar`.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### CDI devices in Kubernetes replay
Version boundary: Added in 5.4.0

`podman kube play` supports Container Device Interface (CDI) devices when replaying a workload.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Per-container PID limits in Kubernetes YAML
Version boundary: Added in 5.5.0

`podman kube generate` and `podman kube play` preserve each container's PID limit through the `io.podman.annotation.pids-limit/$containername` annotation. For a container named `web`, the annotation key is `io.podman.annotation.pids-limit/web`.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### CPU and memory placement in Kubernetes YAML
Version boundary: Added in 5.6.0

`podman kube play` accepts per-container placement constraints in `metadata.annotations`. For a container named `web`, set `io.podman.annotations.cpuset/web: "2-3"` to restrict it to CPU cores 2 and 3 and `io.podman.annotations.memory-nodes/web: "0"` to restrict it to memory node 0.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Container stop signals in Kubernetes YAML
Version boundary: Added in 5.6.0

`podman kube play` uses a container's `lifecycle.stopSignal` field to select the stop signal. For example, put `lifecycle: {stopSignal: SIGINT}` in the container entry.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Kubernetes volume security fix
Version boundary: Changed in 5.6.1

Podman fixes CVE-2025-9566 in the handling of `ConfigMap` and `Secret` volumes by `podman kube play`.

Source: <https://github.com/containers/podman/releases/tag/v5.6.1>

### Multiple Kubernetes YAML files
Version boundary: Added in 5.7.0

Pass several files to `podman kube play app.yaml worker.yaml` or `podman kube down app.yaml worker.yaml` to create or remove multiple pods or deployments in one command. A Quadlet `.kube` unit can also reference multiple YAML files.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### Container names in Kubernetes replay
Version boundary: Added in 5.7.0

Use `podman kube play --no-pod-prefix app.yaml` to keep Podman from prefixing container names with the pod name. Pod creation can fail if a container shares the pod's name.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### Health checks in generated Kubernetes YAML
Version boundary: Added in 6.1.0

`podman generate kube` can represent a container health check as a Kubernetes `livenessProbe`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

### Duplicate host ports in Kubernetes workloads
Version boundary: Changed in 6.1.0

`podman kube play` rejects duplicate requested `hostPort` bindings when creating containers.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

### Unrecognized Kubernetes YAML fields
Version boundary: Added in 6.2.0

Set `--validate` on `podman kube play` to control how it handles unrecognized YAML fields.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Labels on resources created by kube play
Version boundary: Added in 6.2.0

Use `podman kube play --label app=demo app.yaml` to apply a label to the containers, pods, volumes, and secrets created by the command.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Kubernetes deployment replicas
Version boundary: Added in 6.2.0

Run `podman kube play --multiple-pods app.yaml` to create multiple pods when a Deployment in the YAML requests more than one replica.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Kubernetes build context subdirectories
Version boundary: Added in 6.2.0

`podman kube play --build` can build images from subdirectories of the main context directory.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Seccomp profiles in Kubernetes YAML
Version boundary: Changed in 6.2.0

`podman kube play` reads seccomp configuration from `securityContext.seccompProfile` in the Kubernetes YAML. Annotation-based seccomp configuration is deprecated and will be removed in Podman 7.0.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Memory-backed Kubernetes emptyDir volumes
Version boundary: Changed in 6.2.0

`podman kube play` shares an `emptyDir` volume with `medium: Memory` among containers in the pod and honors its `sizeLimit`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Executable Kubernetes ConfigMap and Secret mounts
Version boundary: Changed in 6.2.1

With `podman kube play`, ConfigMap and Secret files mounted as executable can be executed immediately at pod launch.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.1>

## Network configuration and DNS

### Host aliases for one address
Version boundary: Changed in 5.3.0

`--add-host` accepts multiple semicolon-separated hostnames for one address in `podman run`, `podman create`, and `podman pod create`. For example, use `podman run --add-host 'web;web-alt:192.168.1.1' IMAGE`.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Base hosts file
Version boundary: Added in 5.4.0

Use `--hosts-file ./hosts` with `podman run`, `podman create`, or `podman pod create` to set the base file Podman uses to generate the container's `/etc/hosts`.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Container hostname file creation
Version boundary: Added in 5.4.0

`podman run`, `podman create`, and `podman pod create` accept `--no-hostname` to suppress creation of `/etc/hostname` in the container.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Unmanaged bridges
Version boundary: Added in 5.4.0

Use `--opt mode=unmanaged` with `podman network create` for a bridge network to attach to an existing host bridge without modifying it.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Host-side interface names on bridge networks
Version boundary: Added in 5.4.0

For bridge networks, `podman run`, `podman create`, and `podman pod create` accept the `host_interface_name` network option. For example, `--network appnet:host_interface_name=veth-web` names the interface outside the container.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Hostnames in DHCP requests
Version boundary: Changed in 5.4.0

Podman passes the container hostname to Netavark for use in DHCP requests for that container.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Search domains on non-default networks
Version boundary: Changed in 5.5.0

With Netavark 1.15 or later, Podman omits `dns.podman` from the default DNS search domains for containers on non-default networks. Queries for names in that domain still resolve.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Host DNS search domains
Version boundary: Changed in 5.5.1

Containers joined to a network with DNS enabled include the host's DNS search domains in their `resolv.conf`.

Source: <https://github.com/containers/podman/releases/tag/v5.5.1>

### Replacing DNS resolver options
Version boundary: Changed in 5.5.1

On `podman create`, `podman run`, and `podman pod create`, `--dns-opt` replaces the options in the container's `resolv.conf`.

Source: <https://github.com/containers/podman/releases/tag/v5.5.1>

### Network isolation
Version boundary: Changed in 6.0.0

Network isolation is enabled by default. The Docker-compatible API workaround for disabled isolation has been removed.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Multiple network addresses and attachment order
Version boundary: Changed in 6.0.0

Repeat `ip=` within one network option to assign several static addresses, as in `--net appnet:ip=10.0.0.2,ip=10.0.0.3`. Podman configures multiple network attachments in the order they appear on the command line.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Blocking routes on container networks
Version boundary: Added in 6.0.0

With Netavark 2.0 or newer, `podman network create --route` accepts `blackhole`, `unreachable`, and `prohibit` route types. For example, `podman network create --route 10.20.30.0/24,blackhole appnet` adds a blackhole route on `appnet`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Removing an absent network
Version boundary: Added in 6.1.0

Run `podman network rm --ignore mynet` to suppress the error if `mynet` does not exist.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

## Port forwarding and host access

### Host access through Pasta
Version boundary: Changed in 5.3.0

Podman uses Pasta's `--map-guest-addr` by default so containers can reach the host through the `host.containers.internal` entry in `/etc/hosts`.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Published port and host address defaults
Version boundary: Changed in 6.0.0

Set `default_host_ips` in `containers.conf`, for example `default_host_ips = ["127.0.0.1"]`, to control the host addresses for published ports when the port mapping omits an IP. Containers created with `--net=host` now use `127.0.0.1` as the `host.containers.internal` address.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Experimental Pasta bridge forwarding
Version boundary: Added in 6.0.0

Set `rootless_port_forwarder = "pasta"` in `containers.conf` to opt in to Pasta forwarding via Pesto for rootless bridge networks, which preserves the original client source IP. The default remains `rootlessport`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Pesto forwarding after restarts
Version boundary: Changed in 6.0.1

Pesto now cleans up forwarding rules on container restart and network reload, fixing traffic forwarding failures when the experimental `rootless_port_forwarder="pasta"` setting is enabled.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.1>

### IPv6 forwarding with Pesto
Version boundary: Changed in 6.1.0

Pesto can forward IPv6 ports for rootless Podman while preserving the original client source IP.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

### IPv4 and IPv6 port bindings with rootlessport
Version boundary: Changed in 6.1.1

When port mappings specify both `0.0.0.0` and `[::]`, `rootlessport` now binds separate IPv4 and IPv6 sockets. This should restore port forwarding for Podman Machine on WSL.

```sh
podman run --rm -p 0.0.0.0:8080:80 -p '[::]:8080:80' docker.io/library/nginx:alpine
```

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.1>

## Volumes and storage

### Rootless volumes with a symlinked home directory
Version boundary: Changed in 5.2.2

Rootless Podman can validate the runtime's volume path on systems where `/home` is a symlink.

Source: <https://github.com/containers/podman/releases/tag/v5.2.2>

### Named volume subpaths
Version boundary: Added in 5.4.0

Use `subpath=` on a volume mount to expose only a directory within the volume. For example, `podman run --mount type=volume,source=data,target=/logs,subpath=logs IMAGE` mounts the volume's `logs` directory at `/logs`.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Copying into volumes on stopped containers
Version boundary: Changed in 5.4.0

`podman cp` can copy into volumes that require a mount, such as image volumes or plugin-backed volumes, even when the target container is stopped. It also preserves correct volume permissions when copying into a fresh volume on a container that has never been started.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Remote volume transfers
Version boundary: Added in 5.6.0

`podman volume import` and `podman volume export` are available through the remote client.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Quick storage checks
Version boundary: Changed in 5.6.0

`podman system check --quick` skips checking layer digests.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Volume pruning
Version boundary: Changed in 6.0.0

`podman volume prune` defaults to removing unused anonymous volumes only. Use `--all` to include unused named volumes and `--dry-run` to see which volumes would be removed, for example `podman volume prune --all --dry-run`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Filter conjunction
Version boundary: Changed in 6.0.0

All filters passed to `podman volume list` must match for a volume to appear. Commands that accept repeated `label!=` filters also require all of those filters to match.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Mounts that require existing volumes
Version boundary: Added in 6.0.0

Use `nocreate` on a volume mount in `podman run`, `podman create`, or `podman pod create` to fail when the named volume is missing. For example, `podman run --mount type=volume,src=myvol,dst=/mnt,nocreate docker.io/library/alpine` requires `myvol` to exist.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Volume renaming
Version boundary: Added in 6.1.0

Use `podman volume rename old-data new-data` to rename a volume. Volumes created using volume drivers and volumes currently used by a container cannot be renamed.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

### Label filters when pruning named volumes
Version boundary: Changed in 6.1.0

`podman volume prune --all` now honors label filters. With `podman volume prune --all --filter label=foo`, only volumes with the `foo` label are eligible for pruning.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

### Tar extraction outside the destination
Version boundary: Changed in 6.1.1

Podman fixes CVE-2026-17106, which could let a crafted tar archive write outside the extraction directory.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.1>

### Host file protection during image and volume imports
Version boundary: Changed in 5.8.7 and 6.1.2

Podman fixes CVE-2025-11395 in `podman load` and `podman volume import`. Importing a crafted image or volume archive could overwrite files on the host.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v5.8.7>, <https://github.com/podman-container-tools/podman/releases/tag/v6.1.2>

### Default handling of image volumes
Version boundary: Changed in 6.2.0

On `podman create` and `podman run`, `--image-volume` defaults to `anonymous`. Passing `--image-volume=bind` now emits a deprecation warning.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>
