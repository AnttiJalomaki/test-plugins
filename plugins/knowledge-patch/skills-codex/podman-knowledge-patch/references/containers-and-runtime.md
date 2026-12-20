# Containers and runtime

## Container and pod lifecycle

### Pod start and stop output
Version boundary: Changed in 5.2.0

`podman pod start` and `podman pod stop` print the pod selector as supplied. For example, `podman pod start web` prints `web`.

Source: <https://github.com/containers/podman/releases/tag/v5.2.0>

### Updating an existing container's environment
Version boundary: Added in 5.5.0

Use `podman update --env LOG_LEVEL=debug --unsetenv LEGACY_MODE web` to set `LOG_LEVEL` and remove `LEGACY_MODE` from the existing container's environment configuration.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Pod shutdown order
Version boundary: Changed in 5.5.0

Podman stops containers in a pod according to their dependencies and stops the infrastructure container last, keeping the network available while the application containers shut down.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Default filesystem for infrastructure and service containers
Version boundary: Changed in 5.5.0

By default, Podman uses a root filesystem containing only the `catatonit` binary for pod infrastructure and service containers, replacing the pause image.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Waiting for the first matching container
Version boundary: Added in 5.7.0

`podman wait --return-on-first web worker` returns as soon as any of the specified containers meets the wait condition.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### Labels and swappiness in scripts
Version boundary: Changed in 6.0.0

`podman ps`, `podman pod ps`, and `podman volume ls` now render `--format='{{json .Labels}}'` as comma-separated `key=value` pairs. In `podman inspect`, `MemorySwappiness` is nil when the user has left it unset.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Container and pod creation checks
Version boundary: Changed in 6.0.0

Podman now rejects duplicate host port mappings when creating a container or pod. Containers with artifact mounts are checked for missing artifacts at creation time.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

## Container filtering

### Filtering containers by executable
Version boundary: Added in 5.5.0

The `command` filter checks the first element of the container's command (`argv[0]`), as in `podman ps --filter command=nginx`. It also works with `podman pause`, `restart`, `rm`, `start`, `stop`, and `unpause`.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Filtering containers by annotation
Version boundary: Added in 6.0.0

`podman ps` and `podman container prune` accept `--filter annotation=...` to select containers by their annotations.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Excluding a container status
Version boundary: Added in 6.2.0

The `status!` filter matches containers outside the specified state. For example, `podman ps -a --filter 'status!=running'` selects containers that are not running.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Exec and detach

### Exec without session tracking
Version boundary: Added in 5.8.0

Use `podman exec --no-session web true` to run a command with exec session tracking disabled.

Source: <https://github.com/containers/podman/releases/tag/v5.8.0>

### Disabling detach keys in remote runs
Version boundary: Changed in 5.8.0

The remote client accepts an empty detach key sequence, for example `podman --remote run -it --detach-keys='' docker.io/library/alpine sh`.

Source: <https://github.com/containers/podman/releases/tag/v5.8.0>

### Signals for attached exec sessions
Version boundary: Changed in 6.2.0

Attached `podman exec` sessions now proxy signals. Pressing Ctrl+C should also terminate the processes that the `exec` command started inside the container.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Health checks

### Health check log controls
Version boundary: Added in 5.3.0

`podman run` and `podman create` accept `--health-log-destination` for log location, `--health-max-log-count` for how many health check results to retain, and `--health-max-log-size` for the maximum log size.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Health checks on existing containers
Version boundary: Added in 5.4.0

`podman update` can add, change, or disable a health check on an existing container. For example, `podman update --health-cmd='test -f /ready' web` sets the check and `podman update --no-healthcheck web` disables it.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Stopped health checks
Version boundary: Added in 5.5.0

A health check reports `stopped` if its container stops before the check completes.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Overriding image health check settings
Version boundary: Changed in 5.5.0

When creating a container from an image with a health check, individual health check settings can override the image's settings without requiring a replacement command via `--health-cmd`.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Health check timeouts
Version boundary: Changed in 5.6.0

A health check that exceeds its timeout receives `SIGTERM`, followed by `SIGKILL` after a delay if it is still running.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Startup health checks
Version boundary: Changed in 6.2.0

Podman honors the image health check's `StartInterval` field. When a startup interval is set and the startup command is omitted, Podman uses the standard health check command. On `podman create`, `podman run`, and `podman update`, `--health-start-interval=5s` is an alias for `--health-startup-interval=5s`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Systemd health check unit names
Version boundary: Changed in 6.2.0

Podman-created health check services use the name pattern `libpod-healthcheck-$CONTAINERID-$randsuffix.service`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Systemd, restart, and auto-update

### Container stop timeouts in systemd scopes
Version boundary: Changed in 5.2.0

Systemd honors the container's stop timeout when it stops the container's scope, including during system shutdown.

Source: <https://github.com/containers/podman/releases/tag/v5.2.0>

### Restarting containers after reboot
Version boundary: Changed in 5.8.2

Containers with the `unless-stopped` policy can restart after reboot when `podman-restart.service` is enabled.

Source: <https://github.com/containers/podman/releases/tag/v5.8.2>

### Systemd unit selection during auto-update
Version boundary: Changed in 5.8.10 and 6.2.0

Podman fixes CVE-2026-121885 in the systemd unit selection used during container auto-updates.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v5.8.10>, <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Remote and selective auto-updates
Version boundary: Added in 6.2.0

`podman --remote auto-update` runs auto-update through the remote client, and `podman auto-update --filter` limits updates to matching containers. The Libpod endpoint `POST /libpod/autoupdate` updates containers with the `io.containers.autoupdate` label.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Resource limits, devices, and namespaces

### Explicit device mappings in privileged containers
Version boundary: Changed in 5.2.0

`podman create` and `podman run` honor `--device` when `--privileged` is also specified.

Source: <https://github.com/containers/podman/releases/tag/v5.2.0>

### Inherited resource limits
Version boundary: Changed in 5.3.0

Podman no longer explicitly resets resource limits to defaults, so higher limits already in force can remain available to containers.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Resource limits in user namespaces
Version boundary: Changed in 5.3.1

Podman fixes container startup failures caused by attempts to raise resource limits when starting containers in a user namespace.

Source: <https://github.com/containers/podman/releases/tag/v5.3.1>

### User namespace size with keep-id
Version boundary: Added in 5.4.0

`podman run`, `podman create`, and `podman pod create` accept `--userns=keep-id:size=65536` to set the user namespace size while using `keep-id`.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Additional CDI spec search paths
Version boundary: Added in 5.5.0

Use the global `--cdi-spec-dir` option, for example `--cdi-spec-dir=/etc/cdi-extra`, to give Podman's CDI loader an additional directory to search for device specs.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Changing resource limits on existing containers
Version boundary: Added in 5.8.0

Use `podman update --ulimit nofile=1024:2048 web` to change the container's soft and hard limits for open files.

Source: <https://github.com/containers/podman/releases/tag/v5.8.0>

### Device selection and discovery
Version boundary: Added in 6.0.0

`podman run` and `podman create` support AMD GPUs through `--gpus`. `podman info` reports CDI spec directories and the devices it discovered.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Experimental rootless operation without a pause process
Version boundary: Added in 6.0.0

On Linux kernel 6.18 or newer, rootless Podman can keep its user namespace open without a pause process. Set the `drop-pause-process` environment variable to opt in, for example `env 'drop-pause-process=1' podman info`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Real-time CPU flags
Version boundary: Changed in 6.2.0

The deprecated `--cpu-rt-period` and `--cpu-rt-runtime` options are hidden and undocumented for `podman create`, `podman run`, `podman update`, and `podman container clone`. They have had no effect since cgroups v1 support was removed and will be removed in Podman 7.0.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Container identity with keep-id
Version boundary: Changed in 6.2.0

When a container is created with `--userns=keep-id`, the caller's host UID and GID take precedence over the user specified in the image.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Unlimited container processes with runc
Version boundary: Changed in 6.2.0

With the `runc` runtime, `--pids-limit=0` on `podman run` or `podman create` removes the container's process limit.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Runtime security and compatibility

### Masked paths inside containers
Version boundary: Changed in 5.5.0

Podman masks `/proc/interrupts` and `/sys/devices/system/cpu/$CPU/thermal_throttle` in containers by default.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Container startup with runc 1.3
Version boundary: Changed in 5.6.1

Podman fixes a container startup failure when using runc 1.3.0 or later as the OCI runtime.

Source: <https://github.com/containers/podman/releases/tag/v5.6.1>

### runc security update
Version boundary: Changed in 5.7.0

This release addresses CVE-2025-52881, a runc vulnerability that could allow container escape or denial of service.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### Host environment isolation
Version boundary: Changed in 5.8.4

This release fixes CVE-2026-57231, which could leak host environment variables into containers started from a malicious image.

Source: <https://github.com/containers/podman/releases/tag/v5.8.4>

### Default seccomp socket rule
Version boundary: Changed in 5.8.10 and 6.2.0

Podman fixes CVE-2026-123876 in enforcement of the default seccomp profile's socket deny rule.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v5.8.10>, <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Secrets

### Secret entry from a terminal
Version boundary: Changed in 5.8.0

Run `podman secret create app-token -` to type the secret at the terminal. The command also accepts piped input.

Source: <https://github.com/containers/podman/releases/tag/v5.8.0>

### Secrets in read-only containers
Version boundary: Changed in 5.8.11 and 6.2.1

Podman fixes a startup failure that could affect read-only containers using secrets.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v5.8.11>, <https://github.com/podman-container-tools/podman/releases/tag/v6.2.1>

## Checkpoints and restores

### Repeated restores with active TCP connections
Version boundary: Added in 5.7.0

Use `podman container restore --tcp-close web` to allow a checkpoint of a container with active TCP connections to be restored multiple times.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### Pausing during commits and checkpoints
Version boundary: Changed in 6.0.0

`podman commit` pauses the container by default. Use `podman commit --pause=false web localhost/web:backup` to keep it running during the commit. With `podman container checkpoint --leave-running`, the container now stays paused until the checkpoint is complete.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Checkpoint restore port publishing
Version boundary: Changed in 6.0.0

`podman container restore --publish` requires `--import` or a checkpoint image. Podman returns an error if neither is supplied.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Checkpoint image support in podman run
Version boundary: Removed in 5.8.8 and 6.1.3

Podman removed checkpoint image support from `podman run`. This addresses CVE-2026-94603, where running a checkpoint image could bypass sandboxing, including settings supplied by the user.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v5.8.8>, <https://github.com/podman-container-tools/podman/releases/tag/v6.1.3>
