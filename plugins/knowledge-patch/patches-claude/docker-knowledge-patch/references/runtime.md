# Engine Runtime, Daemon, and Platform

## Daemon migrations, TLS, and service management

### Debian Upstart support removed (Engine/CLI 25.0.0 notes)

Deployments that start the daemon through Debian Upstart need a supported service manager.

### Daemon OOM-score option removed (Engine/CLI 25.0.0 notes)

Remove `--oom-score-adjust` from daemon startup arguments before upgrading.

### Daemon CORS migration (Engine/CLI 27.0.1 notes)

Engine 27.0.1 deprecates `--api-cors-header` and its `daemon.json` counterpart for removal in the next major release. In Engine v27, `api-cors-header` takes effect only when the daemon has a nonempty `DOCKERD_DEPRECATED_CORS_HEADER` environment variable. A browser integration can set its CORS policy through a reverse proxy after upgrading.

Before upgrading to Engine 28.0.0, remove `--api-cors-header` from daemon arguments and `api-cors-header` from `daemon.json`.

### External graph-driver plugin retirement (Engine/CLI 27.0.1 notes)

Engine 27.0.1 deprecates experimental GraphDriver plugins. Engine 28.0.0 no longer loads external graph-driver plugins.

### Remote TCP without TLS (Engine/CLI 26.0.0 notes)

Remote TCP connections without TLS are deprecated. The CLI and daemon emit warnings when this configuration is used.

### TLS verification for remote daemon listeners

Engine v27.0 and later reject explicit `--tls=false` or `--tlsverify=false` alongside a remote TCP listener, including equivalent `daemon.json` settings. Configure TLS verification for remote TCP, with `tcp://localhost` excepted from the mandatory verification requirement.

### Encrypted TLS private keys

Engine v23.0 removes support for password-encrypted legacy PEM keys. Use an unencrypted private key for daemon TLS.

### cgroup v1 support window

Engine v29.0 deprecates cgroup v1, and at least one maintained branch will support it through May 2029. Check `Cgroup Version` in `docker info` before planning an upgrade.

### Legacy links on the default bridge

Engine v29 disables link-generated environment variables by default and temporarily restores them with `DOCKER_KEEP_DEPRECATED_LEGACY_LINKS_ENV_VARS=1` in the daemon environment. Both the variables and the default-bridge use of `--link` are targeted for removal in v30.0, and v29.6 warns when `--link` is used on that bridge.

### Atomic daemon configuration reloads (Engine/CLI 25.0.0 notes)

If a reload encounters an error, the daemon applies none of the configuration changes in that reload.

### Daemon preflight checks

Use `dockerd --validate --config-file=/etc/docker/daemon.json` as a preflight. From Engine 29.2.0 it checks system requirements as well as configuration.

### systemd reload notifications

Engine 29.3.0 supports the systemd 253 reload protocol. Set `Type=notify-reload` in the service unit's `[Service]` section to use the daemon's reload notifications.

### Windows service removal (2026-10-docker-release-notes)

Starting with Engine 29.9.0, `dockerd --unregister-service` is idempotent and can be repeated after the service has already been removed.

## Containerd configuration and daemon-managed jobs

### Experimental embedded containerd (Engine/CLI 29.7.0 notes)

Enable the `embedded-containerd` feature in `daemon.json` to run containerd inside the `dockerd` process.

```json
{"features":{"embedded-containerd":true}}
```

### Automatic embedded containerd fallback (2026-09-docker-release-notes)

In Engine 29.8.0, `dockerd` uses its embedded containerd when no system containerd service is configured and containerd is absent.

### Embedded containerd configuration files (2026-11-docker-release-notes)

Engine 29.10.0 reads configuration files in `/etc/docker/containerd.d/` when running its embedded containerd.

### Experimental daemon-managed jobs (2026-11-docker-release-notes)

Engine 29.10.0 can run one-shot and cron-scheduled workloads through an opt-in extension. Enable it when starting the daemon.

```sh
dockerd --enable-extension org.mobyproject.jobs.v0
```

## Mounts, cgroups, and container copies

### Image mounts and subdirectories (Engine/CLI 28.0.0 notes)

Use `type=image` to mount the filesystem of an image inside a container. Set `image-subpath` to mount only a directory within that image. The Engine API also accepts `image` as a mount type in `POST /containers/create`.

```sh
docker run --rm --mount type=image,source=alpine,target=/image-etc,image-subpath=etc alpine ls /image-etc
```

In Engine 29.7.0, `type=image` mounts are generally available and work with experimental features disabled.

### Recursive read-only bind mounts and older clients (Engine/CLI 26.0.0 notes)

On Linux 5.12 or newer with a supporting runtime, API v1.44 makes read-only bind mounts recursively read-only. Set `BindOptions.ReadOnlyNonRecursive` to keep submounts' own access modes or `BindOptions.ReadOnlyForceRecursive` to require recursive read-only support.

For clients using an API version below v1.44, read-only mounts default to non-recursive, so their submounts retain their own access modes.

### Create a missing bind mount source

From API v1.42, set `BindOptions.CreateMountpoint` on a `type=bind` mount in `POST /containers/create` to create a missing source path. The endpoint rejects option objects whose type does not match the mount.

CLI 29.3.0 adds `bind-create-src` to `--mount` for bind mounts. For example, `docker run --rm --mount "type=bind,source=$PWD/cache,target=/cache,bind-create-src" alpine ls /cache` creates the source directory on the daemon host if it is missing.

### Mount a subdirectory of a named volume

API v1.45 accepts `VolumeOptions.Subpath` in a `HostConfig.Mounts` entry on `POST /containers/create`, for example `{"Type":"volume","Source":"appdata","Target":"/data","VolumeOptions":{"Subpath":"logs"}}`.

### Additional tmpfs mount options (Engine/CLI 27.0.1 notes)

Mounts in `POST /containers/create` and `POST /services/create` accept `TmpfsOptions.Options` for additional tmpfs options. On container creation this is under `HostConfig.Mounts`.

### Anonymous read-only volumes

Engine 29.2.0 permits read-only volume mounts with an automatically assigned volume name, for example `docker run --rm --mount type=volume,target=/data,readonly alpine ls /data`.

### Bind mounts without submounts

CLI v29.0 rejects `bind-nonrecursive`. Use `docker run --rm --mount type=bind,source="$PWD",target=/work,bind-recursive=disabled alpine ls /work` to exclude submounts.

### Volume subpaths in Swarm stacks (Engine/CLI 28.0.0 notes)

`docker stack deploy` now honors `volume.subpath` in long-form volume mounts.

### Writable container cgroups (Engine/CLI 28.0.0 notes)

Set `"HostConfig":{"SecurityOpt":["writable-cgroups=true"]}` in a `POST /containers/create` request to mount that container’s cgroups writable.

### Cgroup mounts with rootless host networking (Engine/CLI 29.7.0 notes)

Rootless containers started with `--net=host` retain their cgroup mount.

### Copy ownership with user namespace remapping (Engine/CLI 29.7.0 notes)

When user namespace remapping is enabled, `docker cp -a` preserves file ownership when copying into a container.

### Trailing separators in Windows copy paths (Engine/CLI 29.7.0 notes)

When copying out of a Windows container with `docker cp`, a source path ending in a separator must refer to a directory. The command returns an error if the path resolves to a file.

### Copies through absolute symlinks in 29.7.1 (Engine/CLI 29.7.0 notes)

29.7.1 restores copying into a container through absolute symlinks with `docker cp` and `CopyToContainer`, including paths through `/var/run` when it points to `/run`.

## Lifecycle, health checks, stats, and Swarm tasks

### Live restore and container health checks (Engine/CLI 25.0.0 notes)

Containers started with `--rm` survive a daemon restart under live restore. Live-restored containers get a fresh health-check start period when the daemon restarts.

### Health-check start interval (Engine/CLI 27.0.1 notes)

The default `Healthcheck.StartInterval` is now `5s`. A Swarm service update through an API version below v1.44 ignores this field.

### Container start and finish timestamps (Engine/CLI 27.0.1 notes)

The daemon records `StartedAt` before launching the container, so `StartedAt` precedes `FinishedAt` even for containers that exit immediately.

### Default container stop timeout (Engine/CLI 29.7.0 notes)

Set `default-stop-timeout` in `daemon.json` to supply a stop timeout for containers without an explicit one. This example sets the default to 30 seconds.

```json
{"default-stop-timeout":30}
```

### Force-removing absent containers (Engine/CLI 29.7.0 notes)

For an absent container, `docker rm --force` treats `No such container` as a silent success.

### Local image fallback for Swarm tasks (Engine/CLI 29.7.0 notes)

A Swarm task can start using an image already on its node if the registry pull fails.

### Statistics for Windows containers using containerd (Engine/CLI 29.7.0 notes)

`docker stats` reports resource usage and network statistics for running Windows containers using the containerd runtime.

### Swarm OOM score in the CLI and stacks (Engine/CLI 28.0.0 notes)

Set the OOM score adjustment with `docker service create --oom-score-adj` or `oom_score_adj` in a stack service definition.

### Mount order on forced Swarm updates (2026-09-docker-release-notes)

Docker 29.8.0 preserves service mount order during a forced service update so that a subsequent stack deploy does not roll out tasks because of mount reordering.

### Checkpoint ID validation (2026-09-docker-release-notes)

Engine 29.8.0 rejects checkpoint IDs containing path separators. Use a simple name for the checkpoint ID.

### Container listings with partial size failures (2026-10-docker-release-notes)

In Engine 29.9.1, `docker ps -s` and `GET /containers/json?size=true` still return the container list if the daemon cannot calculate one container's size.

### Umask from the CLI (2026-09-docker-release-notes)

Docker 29.8.0 adds the octal `--umask` flag to `docker create` and `docker run`.

```sh
docker run --rm --umask 027 alpine sh -c 'umask'
```

### Filter `docker ps` by annotation (2026-09-docker-release-notes)

Docker 29.8.0 accepts the `annotation` filter in `docker ps`.

```sh
docker ps --filter 'annotation=com.example.team=ops'
```

## Security profiles, devices, and namespaces

### Seccomp profiles for privileged containers (Engine/CLI 27.0.1 notes)

An explicitly selected seccomp profile takes effect with `--privileged`, so `--privileged --security-opt seccomp=./profile.json` still enforces the supplied profile.

### Custom default AppArmor template (2026-09-docker-release-notes)

Engine 29.8.0 lets administrators configure the daemon's default AppArmor profile template for containers. [Configure the default profile](https://docker.docker.com/engine/security/apparmor/#customize-the-default-profile)

### Container policy for 32-bit vsock (2026-09-docker-release-notes)

Engine 29.8.0 tightens the AppArmor and SELinux container policies to block 32-bit `AF_VSOCK` socket creation.

### Obsolete socket families in default profiles (2026-11-docker-release-notes)

The default AppArmor and seccomp profiles in Engine 29.10.0 block obsolete socket families.

### Same-container signaling and tracing under AppArmor (2026-11-docker-release-notes)

On hosts with `kernel.apparmor_restrict_unprivileged_unconfined=1`, such as recent Ubuntu releases, the default AppArmor profile in Engine 29.10.1 lets processes in the same container signal and trace each other.

### CDI for GPU requests

Engine 29.2.0 uses CDI injection for `--gpus` requests for NVIDIA devices when possible. Engine 29.3.0 adds CDI-based injection for AMD GPUs.

### Rootless CDI search directories

Engine 29.2.0 looks in `$XDG_CONFIG_HOME/cdi` and `$XDG_RUNTIME_DIR/cdi` for CDI specifications in rootless mode.

### Duplicate GPU counts (2026-11-docker-release-notes)

CLI 29.10.0 rejects mixed shorthand and explicit counts in a single GPU request, such as `--gpus '2,count=2'`. Use `--gpus 2` or `--gpus count=2`.

### NRI process arguments (2026-09-docker-release-notes)

In Engine 29.8.0, NRI plugins receive the resolved executable at `Container.Args[0]`, followed by the process arguments.

### Domain names in user namespaces (2026-10-docker-release-notes)

Engine 29.9.1 honors `--domainname` with user namespaces and in rootless mode when the OCI runtime supports the `domainname` field, as runc 1.2.0 and later do.

### Rootless overlay2 with SELinux (2026-11-docker-release-notes)

Engine 29.10.0 lets rootless daemons select `--storage-driver=overlay2` on hosts with SELinux enabled.

## Logging drivers

### Logentries logging driver removed (Engine/CLI 25.0.0 notes)

Containers configured with `logentries` need a different logging driver.

### Fluentd async connection option removed (Engine/CLI 28.0.0 notes)

Remove `fluentd-async-connect` from Fluentd log options before upgrading.

### Fluentd acknowledgement timeout

Set `--log-opt fluentd-read-timeout=5s` with the `fluentd` driver in Engine 29.0 to bound reads of acknowledgements from Fluentd.

### CloudWatch entities for container logs (2026-09-docker-release-notes)

In Engine 29.8.0, the `awslogs` driver can attach service names, environments, and custom CloudWatch entity attributes to container logs. [Driver change](https://github.com/moby/moby/pull/52632)

## Platform runtime and package installation

### Runtime selection on Windows

Engine 29.0 supports `docker run --runtime RUNTIME` on Windows, so containers can select a configured runtime at launch.

### Debian ARM packages

Engine 29.0's Debian `armhf` packages require ARMv7, and the 32-bit Raspbian packages end. Use Debian `arm64` packages on supported 64-bit systems or Debian `armhf` on 32-bit ARMv7.

### Packages for AlmaLinux, Oracle Linux, and Rocky Linux (2026-11-docker-release-notes)

Engine packages are available for [AlmaLinux](https://docs.docker.com/engine/install/almalinux/), [Oracle Linux](https://docs.docker.com/engine/install/oraclelinux/), and [Rocky Linux](https://docs.docker.com/engine/install/rockylinux/) starting with 29.10.0.

## Security fixes and bundled dependencies

### Docker 29.8.2 security upgrade (2026-09-docker-release-notes)

Upgrade Engine to 29.8.2 for fixes to registry TLS verification, encrypted Swarm overlay isolation, and resource limits when pulling OCI indexes. This release bundles BuildKit v0.33.1 with fixes for source policy enforcement, cache integrity, and build input handling.

### Engine 29.9.0 runtime security fixes (2026-10-docker-release-notes)

Engine 29.9.0 ships Go 1.26.9 with fixes for HTTP/2 denial of service and a Windows data-root containment issue. Its `golang.org/x/net` v0.60.0 update also applies the HTTP/2 fixes to the deprecated `/grpc` endpoint and the BuildKit frontend gRPC server.

### Containerd pull security fixes (2026-10-docker-release-notes)

The Engine 29.9.1 static binaries ship containerd v2.4.2 with fixes for crashes during pulls and imports and for disk exhaustion during pulls.

### Engine 29.9.3 security fixes (2026-11-docker-release-notes)

Engine 29.9.3 restores Swarm overlay encryption and spoofing protections after firewalld flushes iptables rules and fixes Swarm worker-to-manager certificate isolation. It also fixes resource-handling issues in RSA key parsing and zstd decompression and bundles BuildKit v0.34.2 with fixes for Git source resolution and host filesystem isolation. [Security release notes](https://docs.docker.com/engine/release-notes/29/#security-1)

### Engine 29.10.1 security fixes (2026-11-docker-release-notes)

Engine 29.10.1 bounds reads when parsing user, group, and ID mapping files and preserves read-only bind mount protection during `docker cp` into a running container. [Security release notes](https://docs.docker.com/engine/release-notes/29/#security)
