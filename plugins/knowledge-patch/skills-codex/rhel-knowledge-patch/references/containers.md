# Containers

## Runtime, network, and database migrations

### Podman runtime and network migration (10.0)

RHEL 10 uses `crun` and removes `runc`. For Podman, change a configured `network_backend = "cni"` to `"netavark"` or unset it and recreate CNI-backed containers and networks. Rootless Podman now defaults to `pasta`, and `slirp4netns` is deprecated.

### Podman BoltDB migration (10.2)

Podman 5.8 attempts to migrate older BoltDB state to SQLite on reboot. If automatic migration cannot complete, use `podman system migrate --migrate-db` before moving to Podman 6, which drops BoltDB support.

## Connections, storage configuration, and pod inspection

### Podman-managed connections and storage configuration (10.0)

Podman stores writable connection and farm state in `podman.connections.json`. It still reads entries from `containers.conf`, but `podman system connection rm` cannot remove those entries. Packaged storage defaults are in `/usr/share/containers/storage.conf`, and global administrator overrides use `/etc/containers/storage.conf`.

### Podman pod inspect output (10.0)

`podman pod inspect` returns a JSON array even for one pod. Update scripts to read `.[0]` for a single pod.

## Containerfile behavior and minimal images

### Containerfile VOLUME compatibility (10.0)

`RUN` changes under `VOLUME` paths now persist by default. Pass `--compat-volumes` to `podman build`, `buildah build`, or `podman farm build` when a build needs the former behavior of keeping `ADD` and `COPY` changes and discarding `RUN` changes under those paths.

### Linked Containerfile layers and VRF networks (10.1)

Podman and Buildah support `COPY --link src /dest/` and `ADD --link` to put the added content in its own layer. With Netavark, `podman network create --opt vrf=blue appnet` attaches a bridge to the named VRF as a Technology Preview.

### Minimal UBI time zone data (10.0)

`ubi10-minimal` omits `tzdata`. In derived images, use `microdnf install tzdata` in place of `microdnf reinstall tzdata` when zoneinfo files are required.

## Namespaces, bridge interfaces, and runtime controls

### Podman namespaces and bridge configuration (10.0)

Set a namespace size with `podman run --userns=keep-id:size=1024 …`. To reuse an existing bridge without reconfiguring it, pass `--opt mode=unmanaged` to `podman network create`. For a managed bridge connection, `host_interface_name` in the `--network` options sets the host-side interface name.

### Podman storage and runtime controls (10.0)

`podman update` persists resource settings with SQLite and BoltDB, and can replace a running container's health command using `--health-cmd`. Set `healthcheck_events=false` under `[engine]` in `containers.conf` to suppress health status events.

### Podman kube workload controls (10.1)

For `podman kube play`, set `io.podman.annotations.cpuset/$ctrname` and `io.podman.annotations.memory-nodes/$ctrname` to limit the container's CPU and NUMA placement. Use `lifecycle.stopSignal` in Pod YAML to select the container's stop signal.

## Quadlet pods, management, and bundles

### Podman Quadlet pods (10.0)

Quadlet now supports `.pod` units, including in the `podman` system role. `ServiceName` can override the generated service name and `DefaultDependencies` can disable the implicit `network-online.target` dependency. Container units can set `StartWithPod` or share another container's network by pointing `Network` to its `.container` file.

### Podman Quadlet management and configuration (10.1)

`podman quadlet install` installs for the current user, and `podman quadlet list`, `print`, and `rm` manage installed definitions. Container units support `Memory=`, `ReloadCmd=`, and `ReloadSignal=`, container, image, and build units support `Retry=` and `RetryDelay=`, and dependencies can refer directly to Quadlet names such as `Wants=my.container`.

### Quadlet bundles (10.2)

`podman quadlet install` accepts multiple unit definitions in one file. Start each definition with `# FileName=<name>` and separate definitions with a line containing only `---`.

```ini
# FileName=app.network
[Network]
---
# FileName=app.container
[Container]
Image=registry.example.com/example/app:10.2
Network=app.network
```

## Image pulls, OCI artifacts, and transient packages

### Podman partial pulls (10.0)

Partial pulls of `zstd:chunked` images are a Technology Preview. Enable them with `enable_partial_images = "true"` in the `[storage.options.pull_options]` section of `/etc/containers/storage.conf`.

### Podman OCI artifacts (10.1)

OCI artifacts are a Technology Preview. Use `podman artifact extract` to copy files out, `--mount type=artifact` to mount an artifact into a container, or `GET /libpod/artifacts/{name}/json` to inspect it through the REST API.

### Transient DNF transactions on bootc (10.0)

Run `dnf install --transient make` or set `persistence=transient` in `dnf.conf` to perform a temporary transaction without first unlocking `/usr`. The `/usr` changes disappear at reboot, and `/usr` stays read-only to other processes during the transaction.

## Image signatures and verification

### Container image signature verification (10.0)

Container Tools use Sigstore signatures for image verification in place of GPG simple signing. Update signature workflows that rely on the former format.

### Container OpenPGP signing and verification (10.2)

Podman and Skopeo use Sequoia-PGP for OpenPGP image verification. Use `--sign-by-sq-fingerprint` to sign with a Sequoia key, including supported composite schemes such as ML-DSA-87+Ed448.

## Testing packages and API compatibility

### Podman test package repository (10.1-update-2)

`podman-tests` is deprecated in AppStream and available from CodeReady Linux Builder. Enable CRB on test hosts that still install the package.

### Podman Docker API support (10.1-update-2)

Podman’s compatibility with Docker API versions 1.41 and 1.43 is a Technology Preview in RHEL 10.1.
