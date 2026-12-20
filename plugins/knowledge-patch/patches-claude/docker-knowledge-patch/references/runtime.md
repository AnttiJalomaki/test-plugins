# Engine Runtime, Daemon, and Platform

## Daemon configuration, reloads, and upgrades

### Daemon configuration reload failures
Version boundary: Changed in 25.0.0

The daemon keeps the previous configuration if a reload encounters an error.

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Startup validation of the userland proxy path
Version boundary: Changed in 25.0.0

The daemon validates `userland-proxy-path` at startup. An invalid configured path can now prevent the daemon from starting.

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Userland proxy search directories
Version boundary: Changed in 27.0.1

When looking up a userland proxy binary by a name beginning with `docker-`, the daemon also searches `/usr/local/libexec` and `/usr/libexec`.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Daemon CORS header setting
Version boundary: Deprecated in 27.0.1

The daemon flag `--api-cors-header` and the `api-cors-header` setting in `daemon.json` will be removed in the next major release.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Userland proxy compatibility on upgrade
Version boundary: Changed in 28.0.0

Older `docker-proxy` binaries are incompatible with the new `dockerd`. Docker also stopped using and distributing `rootlesskit-docker-proxy`.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Daemon CORS header setting
Version boundary: Removed in 28.0.0

The daemon removes `--api-cors-header` and the `api-cors-header` field in `daemon.json`.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Experimental GraphDriver plugins
Version boundary: Deprecated in 27.0.1

The deprecation applies to experimental storage-driver plugins that use the GraphDriver interface.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### External graph-driver plugins
Version boundary: Removed in 28.0.0

Docker removes support for deprecated external storage-driver plugins that use the GraphDriver interface.

Source: <https://docs.docker.com/engine/release-notes/28/#2800>

### Preflight system checks with dockerd
Version boundary: Changed in 29.2.0

`dockerd --validate` also checks system requirements, so it can verify prerequisites before daemon startup.

Source: <https://docs.docker.com/engine/release-notes/#2920>

### systemd reload notifications
Version boundary: Added in 29.3.0

`dockerd` sends `RELOADING` through `sd_notify` when signaled to reload its configuration and supports the `Type=notify-reload` service protocol introduced in systemd 253.

Source: <https://docs.docker.com/engine/release-notes/#2930>

### Daemon default stop timeout
Version boundary: Added in 29.7.0

Set `default-stop-timeout` in the daemon configuration to assign a stop timeout to containers created without an explicit timeout.

```json
{
  "default-stop-timeout": 30
}
```

Source: <https://docs.docker.com/engine/release-notes/29/>

## Embedded containerd, CDI, and NRI

### CDI selection for GPU requests
Version boundary: Changed in 29.2.0

`--gpus` uses CDI for NVIDIA devices if possible. In 29.3.0, `--gpus` also uses CDI-based injection for AMD GPUs.

Source: <https://docs.docker.com/engine/release-notes/#2920>

### Experimental NRI support
Version boundary: Added in 29.2.0

Engine adds experimental NRI support. `docker info` includes an `NRI` section.

Source: <https://docs.docker.com/engine/release-notes/#2920>

### CDI search paths in rootless mode
Version boundary: Added in 29.2.0

Rootless Docker also checks `$XDG_CONFIG_HOME/cdi` and `$XDG_RUNTIME_DIR/cdi` when looking for CDI devices.

Source: <https://docs.docker.com/engine/release-notes/#2920>

### Experimental embedded containerd
Version boundary: Added in 29.7.0

The experimental `embedded-containerd` feature runs containerd inside the daemon process.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Automatic embedded containerd fallback
Version boundary: Changed in 29.8.0

The daemon now uses embedded containerd when no system containerd service is configured and containerd is absent.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Executable in NRI container arguments
Version boundary: Changed in 29.8.0

NRI container metadata includes the resolved executable as `argv[0]` in `Container.Args`, so the argument vector matches the process launched in the container.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Embedded containerd configuration directory
Version boundary: Added in 29.10.0

Put configuration files in `/etc/docker/containerd.d/` to customize the daemon's embedded containerd.

Source: <https://docs.docker.com/engine/release-notes/29/>

## Container lifecycle, mounts, and limits

Related rules in the skill

- [cgroup v1 support window](../SKILL.md#cgroup-v1-support-window)
- [Nonrecursive bind mount option](../SKILL.md#nonrecursive-bind-mount-option)
- [Container open-file limits](../SKILL.md#container-open-file-limits)
- [Mount an image or an image subdirectory](../SKILL.md#mount-an-image-or-an-image-subdirectory)
- [Image mounts no longer experimental](../SKILL.md#image-mounts-no-longer-experimental)
- [Create missing bind-mount source directories](../SKILL.md#create-missing-bind-mount-source-directories)

### Auto-removal and health checks with live restore
Version boundary: Changed in 25.0.0

With live restore enabled, a daemon restart no longer forces removal of containers started with `docker run --rm`. Live-restored containers get another health-check start period when the daemon restarts.

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Daemon OOM score adjustment flag
Version boundary: Removed in 25.0.0

`dockerd` no longer accepts `--oom-score-adjust`.

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### Rootless cgroup mounts with host networking
Version boundary: Changed in 29.7.0

Rootless containers started with `--net=host` keep their cgroup mount.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Forced removal of absent containers
Version boundary: Changed in 29.7.0

When `docker rm --force` succeeds for a nonexistent container, it suppresses the “No such container” error.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Container umask
Version boundary: Added in 29.8.0

Set `--umask <octal>` on `docker create` or `docker run`, or set `HostConfig.Umask` through the Engine API. The setting applies to the main process, exec processes, and health checks.

```sh
docker run --rm --umask 0027 alpine sh -c 'umask'
```

Source: <https://docs.docker.com/engine/release-notes/29/>

### Checkpoint ID validation
Version boundary: Changed in 29.8.0

Docker rejects checkpoint IDs containing path separators.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Anonymous read-only volumes
Version boundary: Changed in 29.2.0

A container can mount an anonymous volume read-only.

```sh
docker run --rm --mount type=volume,target=/data,readonly alpine ls /data
```

Source: <https://docs.docker.com/engine/release-notes/#2920>

### Experimental daemon-managed jobs
Version boundary: Added in 29.10.0

The experimental jobs extension lets the daemon run one-shot and cron-scheduled workloads. It is built in and opt-in.

```sh
dockerd --enable-extension org.mobyproject.jobs.v0
```

Source: <https://docs.docker.com/engine/release-notes/29/>

## Copying and committing containers

### Trailing separators when copying from Windows containers
Version boundary: Changed in 29.7.0

When copying from a Windows container, `docker cp` returns an error if the source path has a trailing separator and names a non-directory.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Absolute symlinks in container copy destinations
Version boundary: Changed in 29.7.1

`CopyToContainer` accepts destination paths inside the container that traverse absolute symlinks.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Skipping the pause during container commit
Version boundary: Deprecated in Docker CLI v29.0

Use `--no-pause` in place of `--pause=false` to commit without pausing the container. `--pause` still works with a warning in v29.0 and will be removed in v30.0.

```sh
docker commit --no-pause my-container my-image
```

Source: <https://docs.docker.com/engine/deprecated/>

### Hard links in Windows container commits
Version boundary: Changed in 29.8.1

On Windows, `docker commit` preserves hard links in the resulting image layer, storing the contents of a file with multiple names once.

Source: <https://docs.docker.com/engine/release-notes/29/>

## Container logging

### Logentries logging driver
Version boundary: Removed in 25.0.0

The `logentries` logging driver has been removed. This affects both the daemon’s default logging driver and per-container logging configuration when set to `logentries`.

Source: <https://github.com/moby/moby/releases/tag/v25.0.0>

### CloudWatch entities for container logs
Version boundary: Added in 29.8.0

The `awslogs` driver can attach service names, environments, and custom CloudWatch entity attributes to container logs.

Source: <https://docs.docker.com/engine/release-notes/29/>

## Swarm services

### OOM score adjustment for Swarm services
Version boundary: Added in 27.0.1

The Engine API accepts `OomScoreAdj` in `POST /services/create` and `POST /services/{id}/update`.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Swarm fallback to a local image
Version boundary: Changed in 29.7.0

A Swarm task can use an image already present on its node when a pull from the registry fails.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Mount order on forced Swarm updates
Version boundary: Changed in 29.8.0

A forced Swarm service update preserves the service's mount order, so the order alone does not trigger a rollout on the next stack deploy.

Source: <https://docs.docker.com/engine/release-notes/29/>

## Isolation, security fixes, and platform support

### Custom seccomp profiles on privileged containers
Version boundary: Changed in 27.0.1

Docker applies an explicitly supplied custom seccomp profile even when the container uses `--privileged`.

Source: <https://docs.docker.com/engine/release-notes/27/#2701>

### Packages for 32-bit ARM and Raspbian
Version boundary: Changed in 29.0.0

Debian `armhf` packages require ARMv7, and official 32-bit Raspbian packages are discontinued. Use Debian `arm64` packages for 64-bit devices or Debian `armhf` packages for 32-bit ARMv7 devices.

Source: <https://docs.docker.com/engine/release-notes/#2900>

### File permissions on older Linux kernels
Version boundary: Changed in 29.7.2

Image pulls and `docker cp` can apply file permissions on older Linux kernels in cases that failed in 29.7.0, including permissions on device nodes.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Default AppArmor profile template
Version boundary: Added in 29.8.0

The daemon can use a custom template for the default container AppArmor profile.

Source: <https://docs.docker.com/engine/release-notes/29/>

### 32-bit vsock policy
Version boundary: Changed in 29.8.0

Docker extends its AppArmor and SELinux restrictions on `AF_VSOCK` sockets to cover 32-bit container processes.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Security fixes in Engine and BuildKit
Version boundary: Changed in 29.8.2

Docker Engine 29.8.2 fixes Engine vulnerabilities and includes BuildKit 0.33.1, which ships additional security fixes.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Idempotent Windows service unregistration
Version boundary: Changed in 29.9.0

On Windows, `dockerd --unregister-service` is idempotent and can be repeated after the service has been removed.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Packages for AlmaLinux, Oracle Linux, and Rocky Linux
Version boundary: Added in 29.10.0

Docker Engine packages are available for AlmaLinux, Oracle Linux, and Rocky Linux.

Source: <https://docs.docker.com/engine/release-notes/29/>

### Rootless overlay2 with SELinux
Version boundary: Changed in 29.10.0

Rootless Docker allows the `overlay2` storage driver when SELinux is enabled.

Source: <https://docs.docker.com/engine/release-notes/29/>

### AppArmor rules for signalling and tracing within a container
Version boundary: Changed in 29.10.1

On hosts with `kernel.apparmor_restrict_unprivileged_unconfined=1`, such as recent Ubuntu releases, the default AppArmor profile allows processes in the same container to signal or trace each other.

Source: <https://docs.docker.com/engine/release-notes/29/>
