# Containers and runtime

Source-batch labels attribute the guidance below; explicit patch versions in the text retain their specific scope.

## Removed options and runtime configuration

### Real-time CPU flags

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Remove `--cpu-rt-period` and `--cpu-rt-runtime` from scripts that use `create`, `run`, `update`, or `container clone`. The flags have had no effect since cgroups v1 support was removed, are now hidden, and are scheduled for removal in Podman 7.

### Default OCI runtime flags

*Source batch: 5.7.0.*

Set `runtimes_flags` in `containers.conf` to pass default flags to the OCI runtime.

### Inherited resource limits

*Source batch: 5.3.0.*

Podman leaves inherited resource limits in place when no explicit limit is configured, preserving higher limits. Podman 5.3.1 fixes container startup failures caused by attempts to raise limits inside a user namespace.

### Updating container ulimits

*Source batch: 5.8.0.*

Use `podman update --ulimit nofile=1024:4096 app` to change the soft and hard open-file limits configured for an existing container.

### Block-device I/O limits

*Source batch: 5.6.0.*

`podman create` and `podman run` require block devices for `--blkio-weight-device`, `--device-read-bps`, `--device-write-bps`, `--device-read-iops`, and `--device-write-iops`.

### Updating container environment variables

*Source batch: 5.5.0.*

Use `podman update --env APP_MODE=production --unsetenv OLD_MODE app` to add or replace a variable and remove another from an existing container's configuration.

### Runtime and hostname compatibility in 5.6.1

*Source batch: 5.6.0.*

Podman 5.6.1 restores container startup with runc 1.3.0 and later. It also lets containers with names longer than 64 characters start when `container_name_as_hostname=true` and no hostname is set explicitly.

## Health checks and logging

### Health checks on existing containers

*Source batch: 5.4.0.*

Use `podman update --health-cmd='test -f /tmp/ready' app` to add or replace a container's health check. Use `podman update --no-healthcheck app` to disable it.

### Startup health check intervals

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Podman honors `StartInterval` from the image health check and accepts `--health-start-interval` as an alias for `--health-startup-interval` on `create`, `run`, and `update`. With a startup interval and no separate startup command, Podman runs the regular health check during startup.

### Health check logging

*Source batch: 5.3.0.*

For `podman run` and `podman create`, set `--health-log-destination` to choose where health check logs go. Use `--health-max-log-count` to limit retained check results and `--health-max-log-size` to limit log size.

### Health checks during stop and pause

*Source batch: 5.5.0.*

A health check reports `stopped` if its container stops before the check completes. Paused containers no longer run health checks.

### Signal handling and health check timeouts

*Source batch: 5.6.0.*

`--sig-proxy` on `podman run` and `podman attach` filters out `SIGSTOP`. A timed-out health check receives `SIGTERM`, followed by `SIGKILL` after a delay if it is still running.

### Default container log location

*Source batch: 5.7.0.*

Set `log_path = "/var/log/podman"` under `[containers]` in `containers.conf` to choose the default location for `k8s-file` logs.

### Journald labels and tags

*Source batch: 6.0.0.*

Use `--log-driver=journald --log-opt label=LABEL` with `podman create` or `podman run` to attach an additional label to log messages. The `label` and `tag` log options require the journald driver.

## Exec sessions, signals, and container lifecycle

### Container exec options and groups

*Source batch: 5.5.0.*

Run `podman exec --cidfile app.cid id` to select the container by an ID file. Exec sessions also now receive the user's supplementary groups when Podman selects the user implicitly.

### Untracked exec sessions

*Source batch: 5.8.0.*

Use `podman exec --no-session app true` to run a command without having Podman track the exec session.

### Signals in attached exec sessions

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Attached `podman exec` sessions now forward signals to the processes they start inside the container. Ctrl+C can therefore terminate those processes.

### Disabling remote detach keys

*Source batch: 5.8.0.*

Pass `--detach-keys=''` to `podman run` on the remote client to disable the detach sequence.

### Wait for any matching container

*Source batch: 5.7.0.*

Run `podman wait --condition=exited --return-on-first web worker` to return as soon as either container exits.

### Remote stop with a missing CID file

*Source batch: 5.3.0.*

On the remote client, `podman stop --ignore --cidfile FILE` now ignores a missing CID file. Earlier versions could stop every container with this combination.

### SIGTERM exit status

*Source batch: 5.3.0.*

By default, the Podman process now exits with a nonzero status on `SIGTERM`.

### Stop timeouts for systemd scopes

*Source batch: 5.2.0.*

When systemd stops a container's cgroup scope, it now honors the container's configured stop timeout.

### Restart after reboot in 5.8.2

*Source batch: 5.8.0.*

With `podman-restart.service` enabled, containers using the `unless-stopped` policy now restart after reboot if they were running beforehand.

## Pod lifecycle

### Pod shutdown order

*Source batch: 5.5.0.*

Pod shutdown respects container dependencies and stops the infra container last so the workload containers retain networking during shutdown.

### Default pod infra and service containers

*Source batch: 5.5.0.*

Podman now uses a root filesystem containing only `catatonit` by default for pod infra and service containers.

### Pod start and stop output

*Source batch: 5.2.0.*

`podman pod start` and `podman pod stop` echo the identifier supplied on the command line. For example, `podman pod start b` prints `b`.

## Namespaces and devices

### User namespace size with keep-id

*Source batch: 5.4.0.*

Set `--userns=keep-id:size=65536` on `podman run`, `podman create`, or `podman pod create` to limit the size of the user namespace.

### Joining existing user namespaces

*Source batch: 5.7.0.*

`podman create` and `podman run` can use `--userns=ns:/path` with runc 1.1.11 and later.

### Experimental rootless namespace lifetime

*Source batch: 6.0.0.*

On Linux 6.18 and later, set the `drop-pause-process` environment variable to keep the rootless user namespace open without a pause process.

### Rootless namespace recovery in 5.7.1

*Source batch: 5.7.0.*

Podman 5.7.1 fixes automatic recreation of the rootless user namespace after Conmon and the rootless pause process are unexpectedly killed.

### Device selection in privileged containers

*Source batch: 5.2.0.*

`podman create` and `podman run` honor explicit `--device` mappings when used with `--privileged`.

### Additional CDI search paths

*Source batch: 5.5.0.*

Set the global `--cdi-spec-dir=/opt/cdi` option before the subcommand to add a directory to the Container Device Interface specification search path.

### AMD GPUs

*Source batch: 6.0.0.*

`podman create` and `podman run` now accept AMD GPUs through `--gpus`.

## Security settings and secrets

### Default masked paths

*Source batch: 5.5.0.*

Containers now mask `/proc/interrupts` and `/sys/devices/system/cpu/$CPU/thermal_throttle` by default.

### Container security option parsing

*Source batch: 5.6.0.*

`--security-opt unmask=` accepts a comma-separated list of paths on `podman create` and `podman run`. Windows clients can pass a seccomp profile path to `create`, `run`, and `pod create`. Podman 5.6.1 also restores `--security-opt seccomp=unconfined` on Windows.

### runc security update

*Source batch: 5.7.0.*

Podman 5.7.0 addresses CVE-2025-52881, a runc vulnerability that can lead to container escape or denial of service.

### Host environment isolation in 5.8.4

*Source batch: 5.8.0.*

Podman 5.8.4 fixes CVE-2026-57231, which could leak host environment variables into containers started from a malicious image.

### Idempotent secret creation

*Source batch: 5.6.0.*

Run `podman secret create --ignore api-key ./api-key` to make the command succeed when `api-key` already exists.

### Interactive secret creation

*Source batch: 5.8.0.*

Run `podman secret create api-key -` and enter the secret directly in the terminal. The `-` input still accepts piped data.

### Secrets on read-only containers

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

Podman 5.8.11 and 6.2.1 restore startup of read-only containers that use secrets.

## Checkpoints and commits

### Checkpoint images removed from `podman run`

*Source batch: 2026-09-podman-container-tools-podman-release-notes.*

Podman 5.8.8 and 6.1.3 remove support for starting checkpoint images with `podman run`. The old behavior could bypass sandboxing requested by the caller (CVE-2026-94603).

### Restoring containers in pods

*Source batch: 5.2.0.*

`podman container restore` can restore a checkpointed container that belongs to a pod.

### Repeated checkpoint restores

*Source batch: 5.7.0.*

Use `podman container restore --tcp-close app` to restore without retaining the checkpointed TCP connections. This lets you restore a checkpoint made with active TCP connections more than once.

### Pausing during commits and checkpoints

*Source batch: 6.0.0.*

`podman commit` pauses the container by default. Pass `--pause=false` if the container must keep running during a commit. `podman container checkpoint --leave-running` now resumes the container only after the root filesystem and named volume diffs finish.

### Checkpoint restore port publishing

*Source batch: 6.0.0.*

Use `podman container restore --publish` with `--import` or a checkpoint image. Podman now rejects the option when restoring a local checkpoint without either input.

## Automatic updates

### Remote and selective auto-updates

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

`podman auto-update` now works with the remote client, and `--filter` limits updates to matching containers. API clients can call `POST /libpod/autoupdate` to update containers labeled with `io.containers.autoupdate`.
