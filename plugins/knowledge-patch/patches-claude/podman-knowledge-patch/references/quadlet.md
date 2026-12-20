# Quadlet

## Install, list, and manage Quadlets

### Quadlet management commands
Version boundary: Added in 5.6.0

Use `podman quadlet install` to install a Quadlet for the current user, `podman quadlet list` to list installed Quadlets, `podman quadlet print` to display a Quadlet file, and `podman quadlet rm` to remove one. The remote Podman client does not support these commands in 5.6.0.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Installing multiple Quadlets from one file
Version boundary: Added in 5.8.0

`podman quadlet install` accepts a file containing multiple Quadlets. Each section must begin with `# FileName=<name>`, and the sections must be separated by `---` on its own line.

```ini
# FileName=web.container
[Container]
Image=docker.io/library/nginx:alpine
---
# FileName=cache.container
[Container]
Image=docker.io/library/redis:alpine
```

Source: <https://github.com/containers/podman/releases/tag/v5.8.0>

### Installed Quadlet layout
Version boundary: Changed in 6.0.0

`podman quadlet install` places Quadlets and companion files in subdirectories. The management commands previously tracked the companion files through a `.app` file.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Replacing a Quadlet with a shorter file
Version boundary: Changed in 6.0.0

The fix for CVE-2026-19730 makes `podman quadlet install --replace` truncate the previous file when a shorter Quadlet replaces it.

Source: <https://github.com/containers/podman/releases>

### Quadlet replacement security fix on the 5.8 release line
Version boundary: Changed in 5.8.6

Podman 5.8 includes the fix for CVE-2026-19730 in `podman quadlet install --replace` starting with 5.8.6.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v5.8.6>

### Quadlet list filtering and output
Version boundary: Added in 6.0.0

`podman quadlet list` supports the `status=` filter and shows a `Pod` field for container units that belong to a pod. `--noheading` suppresses the table header and is applied automatically with `--format`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Managing uninstantiated Quadlet templates
Version boundary: Changed in 6.1.0

`podman quadlet list` and `podman quadlet rm` work with template Quadlets that have no instances.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

### Installing Quadlets with companion files
Version boundary: Changed in 6.1.0

`podman quadlet install` requires `--application` when the installation includes files that are not Quadlets.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

## Discover unit files and drop-ins

### Quadlet drop-in discovery
Version boundary: Changed in 5.2.0

Use `container.d/override.conf` or `pod.d/override.conf` for settings shared by all units of that type. For a unit named `app-web.container`, Quadlet also searches the truncated directory `app-.container.d/` for drop-ins.

Source: <https://github.com/containers/podman/releases/tag/v5.2.0>

### Quadlet comment syntax
Version boundary: Changed in 5.4.0

Quadlet recognizes `#` and `;` as comment markers, matching systemd. Replace any existing `:` comment markers with one of those characters.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Rootless Quadlet subdirectories
Version boundary: Changed in 5.4.0

Quadlet running as a non-root user can generate units from files in subdirectories of `/etc/containers/systemd/users/`.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Packaged user Quadlets
Version boundary: Added in 6.0.0

Quadlet searches `/usr/share/containers/systemd/users` and `/usr/share/containers/systemd/users/${UID}` for packaged user units.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Quadlet instances from drop-ins
Version boundary: Changed in 6.2.0

With a template such as `worker@.container`, an instance-specific drop-in such as `worker@blue.container.d/override.conf` can create the `blue` instance. An explicit instance file or symlink is optional.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Drop-ins for symlinked Quadlets
Version boundary: Changed in 6.2.0

Quadlet also searches the parent directory of the symlinked unit file for drop-ins. This lets rootless users pick up overrides for Quadlets defined by root.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Service names, dependencies, and lifecycle

### Quadlet image network dependency
Version boundary: Changed in 5.2.0

Quadlet `.image` units now depend on `network-online.target`.

Source: <https://github.com/containers/podman/releases/tag/v5.2.0>

### Quadlet service names
Version boundary: Added in 5.3.0

All Quadlet file types accept `ServiceName=` to set the generated systemd service name. For example, `ServiceName=web` generates `web.service`.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Quadlet network readiness
Version boundary: Changed in 5.3.0

Set `DefaultDependencies=false` to disable the implicit `network-online.target` dependency in any Quadlet file type. Quadlet user units now wait for network readiness through `podman-user-wait-network-online.service`.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Quadlet container startup with a pod
Version boundary: Added in 5.3.0

Set `StartWithPod=false` in a `.container` file to keep the container from starting when its Quadlet pod starts.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Quadlet build service state
Version boundary: Changed in 5.3.0

Quadlet `.build` units no longer default to `RemainAfterExit=yes`. By default, the generated service does not stay active after the build process exits.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Quadlet pod infrastructure container names
Version boundary: Changed in 5.3.0

Quadlet names a pod's infrastructure container by appending `-infra` to the pod name. A pod named `web` has an infrastructure container named `web-infra`.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Quadlet Kubernetes startup failure reporting
Version boundary: Changed in 5.4.1

A Quadlet `.kube` unit reports an error when a pod fails to start.

Source: <https://github.com/containers/podman/releases/tag/v5.4.1>

### Reloading Quadlet containers
Version boundary: Added in 5.5.0

A Quadlet `.container` file can use `ReloadCmd=` to run a command or `ReloadSignal=SIGHUP` to send a signal to the container through systemd's `ExecReload`.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Quadlet dependency names
Version boundary: Changed in 5.5.0

Quadlet translates Quadlet filenames in systemd dependency directives to their corresponding service names. For example, `Wants=my.container` resolves to the service generated for `my.container`.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Network removal when stopping a Quadlet
Version boundary: Changed in 5.5.0

Stopping a Quadlet `.network` unit removes its network if no containers are actively using it.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Quadlet service identity warnings
Version boundary: Changed in 5.6.0

Quadlet warns when generating units with potentially incompatible service settings, including `User=`, `Group=`, and `DynamicUser=` in `[Service]`.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Templated Quadlet dependencies
Version boundary: Added in 5.7.0

Quadlet supports templated dependencies on volume and network units.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### Quadlet generator errors on standard error
Version boundary: Changed in 6.1.0

The Quadlet generator writes errors to standard error so `systemd-analyze --generators verify` and other tools that invoke the generator directly can report them.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

### Quadlet dependencies on source mounts
Version boundary: Added in 6.2.0

All Quadlet file types support `SetMountsDependency`. For required source paths, it controls whether the generated unit uses `RequiresMountsFor`, `WantsMountsFor`, or no mount dependency.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Container, pod, and network settings

### Quadlet logging and stop signals
Version boundary: Added in 5.2.0

In the `[Container]` section of a `.container` file, set `LogOpt=max-size=10mb` to configure the log size limit or `StopSignal=SIGINT` to set the signal sent to stop the container.

Source: <https://github.com/containers/podman/releases/tag/v5.2.0>

### Quadlet network aliases
Version boundary: Added in 5.2.0

Set `NetworkAlias=web` in a `.container` or `.pod` file to add a network alias for that container or pod.

Source: <https://github.com/containers/podman/releases/tag/v5.2.0>

### Quadlet container network sharing
Version boundary: Added in 5.3.0

Set `Network=web.container` in a `.container` file to share the network of the container defined by `web.container`.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Variables in Quadlet port mappings
Version boundary: Changed in 5.3.0

`PublishPort=` in `.container` and `.pod` files accepts variables in its value.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Quadlet pod shared memory
Version boundary: Added in 5.4.0

Set `ShmSize=256m` in the `[Pod]` section of a `.pod` file to size the pod's shared memory.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Host environment variables in Quadlet containers
Version boundary: Added in 5.6.0

In the `[Container]` section of a `.container` file, write `Environment=APP_MODE` to read `APP_MODE` from the host environment when the container starts.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### AppArmor profiles in Quadlet containers
Version boundary: Added in 5.8.0

Set `AppArmor=web-profile` in the `[Container]` section of a `.container` file to select that AppArmor profile.

Source: <https://github.com/containers/podman/releases/tag/v5.8.0>

### Clearing an entrypoint in a Quadlet
Version boundary: Changed in 5.8.2

Set `Entrypoint=""` in the `[Container]` section of a `.container` file to clear the container's entrypoint.

Source: <https://github.com/containers/podman/releases/tag/v5.8.2>

### Quadlet container umask
Version boundary: Added in 6.2.0

Set `Umask=0027` in the `[Container]` section of a Quadlet `.container` file to set the created container's default umask.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Images, builds, artifacts, and volumes

### Quadlet image mounts
Version boundary: Added in 5.3.0

A `.container` file can mount an image managed by an `.image` file. For example, `Mount=type=image,source=assets.image,destination=/assets` mounts the image managed by `assets.image` at `/assets`.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Multiple tags in a Quadlet image unit
Version boundary: Changed in 5.3.0

Repeat `ImageTag=` in an `.image` file to assign multiple tags to the image. For example, put `ImageTag=localhost/app:stable` and `ImageTag=localhost/app:5.3` on separate lines.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Quadlet image pull retries
Version boundary: Added in 5.5.0

In a Quadlet `.container`, `.image`, or `.build` file, set `Retry=3` to allow three retries after an image pull fails. Set `RetryDelay=` to control the wait between attempts.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Quadlet OCI artifact units
Version boundary: Added in 5.7.0

Use a Quadlet `.artifact` unit to manage an OCI artifact through systemd.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### Quadlet proxy, stop timeout, and build settings
Version boundary: Added in 5.7.0

Set `HttpProxy=false` in a `.container` file to disable automatic forwarding of the host's HTTP proxy settings, or `StopTimeout=30` in a `.pod` file to set the pod's stop timeout. In a `.build` file, set `BuildArg=APP_MODE=production` to pass a build argument or `IgnoreFile=/srv/app/build.ignore` to select an ignore file.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### Quadlet volume declarations
Version boundary: Added in 6.0.0

In a `.volume` unit, set `UID=1000` and `GID=1000` to choose the volume's ownership at creation, or use `Options=` for generic volume options. In a `.container` unit, use `Mount=type=volume,destination=/cache` to mount an anonymous volume.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Image volumes in Quadlet containers
Version boundary: Added in 6.1.0

Set `ImageVolume=` in a Quadlet `.container` unit to control how Podman handles volumes declared by the container image.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>
