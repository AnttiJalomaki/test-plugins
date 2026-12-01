# Quadlet

Attributions identify the source batch; explicit patch-release and design qualifiers in the guidance apply.

## Install, replace, and inspect units

### Local Quadlet management (5.6.0)

Run `podman quadlet install ./app.container` to install a Quadlet for the current user. Use `podman quadlet list`, `podman quadlet print`, and `podman quadlet rm` to list installed units, show their source, and remove them. The commands are local-only in 5.6.

### Multi-file Quadlet installation (5.8.0)

Pass a bundle to `podman quadlet install FILE` to install multiple Quadlets at once. Start each definition with `# FileName=<name>` and separate definitions with a line containing only `---`.

```ini
# FileName=app.container
[Container]
Image=docker.io/library/alpine:latest
Volume=app-data.volume:/data
Exec=sleep infinity
---
# FileName=app-data.volume
[Volume]
Label=app=demo
```

### Replacing installed units and companion-file layout

(5.7.0)

Run `podman quadlet install --replace ./app.container` to replace an installed Quadlet with the same name.

(6.0.0)

`podman quadlet install` now groups Quadlets and companion files in subdirectories, replacing the `.app` tracking files. Replacing a longer Quadlet with a shorter one clears the old trailing content, addressing CVE-2026-19730.

(5.8.6-6.1.0)

Upgrade to Podman 5.8.6 for the fix to CVE-2026-19730 on the 5.8 series.

### Quadlet installation with companion files (5.8.6-6.1.0)

Pass `--application` to `podman quadlet install` when the installation includes companion files that are not Quadlet units.

### Quadlet list output (6.0.0)

`podman quadlet list` accepts `--filter status=VALUE`, and its `Pod` field identifies the pod of a `.container` unit. Use `--noheading` to suppress the table header. `--format` now suppresses it automatically.

### Uninstantiated Quadlet templates (5.8.6-6.1.0)

`podman quadlet list` and `podman quadlet rm` work with uninstantiated templates such as `app@.container`.

### Quadlet generator diagnostics (5.8.6-6.1.0)

The Quadlet generator writes errors to stderr, making them visible in tools such as `systemd-analyze --generators verify`.

## Search paths, drop-ins, and instances

### Runtime and packaged unit discovery

(5.3.0)

Put runtime Quadlets in `/run/containers/systemd`. Quadlet also discovers files through symlinked subdirectories of unit search directories.

(5.4.0)

Rootless Quadlet generates units from files in subdirectories of `/etc/containers/systemd/users/`.

(6.0.0)

Install packaged Quadlets in `/usr/share/containers/systemd/users` for all users or `/usr/share/containers/systemd/users/${UID}` for a specific user.

### Drop-in directories and precedence

(5.2.0)

Use `container.d/` or `pod.d/` in a Quadlet search directory to apply drop-ins to units of that type. For example, `unit-.container.d/` applies to `unit-api.container` and other container units with the `unit-` prefix.

(5.6.0)

A higher-priority drop-in overrides a same-named drop-in even when their parent directories differ.

### Quadlet instances from drop-ins [^november-notes]

Given `app@.container`, create a drop-in under `app@blue.container.d/` to generate the `blue` instance without creating `app@blue.container` or a symlink.

### Quadlet comment syntax (5.4.0)

Start Quadlet comments with `#` or `;`. Replace any leading `:` used as a comment marker.

## Service names, dependencies, and lifecycle

### Quadlet service naming (5.3.0)

Set `ServiceName=web` to generate `web.service` from a Quadlet with a different filename. The key is available in all supported Quadlet unit types.

### Quadlet dependencies (5.5.0)

Quadlet translates dependency references such as `Wants=my.container` in `[Unit]` to the corresponding generated service. Use `UpheldBy=` in `[Install]` to establish the inverse of systemd's `Upholds=` relationship when the unit is enabled.

### Quadlet template dependencies (5.7.0)

Quadlet now supports dependencies on templated `.volume` and `.network` units.

### Network readiness dependencies

(5.2.0)

Quadlet-generated services for `.image` units now depend on `network-online.target`.

(5.3.0)

Rootless Quadlet services wait for `podman-user-wait-network-online.service`. Set `DefaultDependencies=false` in the Quadlet to disable its implicit network-online dependency.

### Quadlet-generated service behavior (5.6.0)

Quadlet warns about `[Service]` settings such as `User=`, `Group=`, and `DynamicUser=` that can conflict with Podman. Generated stop commands address containers and pods by name. Containers that reference a bind-backed `.volume` unit now get a `RequiresMountsFor=` dependency.

### Quadlet mount dependencies [^november-notes]

All Quadlet file types accept `SetMountsDependency=` to control whether the generated service uses `RequiresMountsFor=`, `WantsMountsFor=`, or neither for required source paths.

### Quadlet container startup and cgroups (5.3.0)

In a `.container` unit that joins a pod, set `StartWithPod=false` to control the container's startup independently. Use `CgroupsMode` to set the container's cgroup mode.

### Quadlet infra container names (5.3.0)

The infra container for a Quadlet-managed pod is named `<pod-name>-infra`.

### Quadlet build service state (5.3.0)

Quadlet `.build` services now leave the active state after completing by default. Set `RemainAfterExit=yes` in `[Service]` to keep a completed build service active.

### Quadlet network cleanup (5.5.0)

Stopping a generated `.network` service now removes the network if no containers are actively using it.

### Quadlet Kubernetes startup failure reporting (5.4.0)

In 5.4.1, a Quadlet `.kube` unit reports an error when its pod fails to start.

## Container behavior and security

### Quadlet container logging and stop signals (5.2.0)

Set `LogOpt` and `StopSignal` in the `[Container]` section of a `.container` file.

```ini
[Container]
LogDriver=k8s-file
LogOpt=max-size=10mb
StopSignal=SIGINT
```

### Quadlet container memory and reload (5.5.0)

In `[Container]`, set `Memory=512m` to cap container memory. Set `ReloadSignal=SIGHUP` to send a signal on `systemctl reload`, or set `ReloadCmd=/usr/local/bin/reload` to run a command in the container.

### Quadlet environment, pod, image, and network settings (5.6.0)

Set `Environment=APP_MODE` in `[Container]` to read `APP_MODE` from the host environment at container startup. In `[Pod]`, set `Label=app=demo` to label the pod and `ExitPolicy=stop` to stop it when its workload containers exit. In `[Image]`, use `Policy=newer` to pull when a newer image is available. In `[Network]`, use `InterfaceName=appbr0` to name the interface the network creates.

### Quadlet proxy forwarding (5.7.0)

Set `HttpProxy=false` in `[Container]` to stop forwarding the host's HTTP proxy settings into the container.

### Quadlet AppArmor profiles (5.8.0)

Set `AppArmor=app-profile` in the `[Container]` section of a `.container` unit to use the named AppArmor profile.

### Quadlet container umask [^november-notes]

Set `Umask=0027` in the `[Container]` section of a `.container` file to configure the umask inside the container.

### Clearing a Quadlet entrypoint in 5.8.2 (5.8.0)

Set `Entrypoint=""` in `[Container]` to clear the image's entrypoint.

### Quoted Quadlet health checks in 5.8.2 (5.8.0)

A `.container` unit's `HealthCmd` can contain double quotes. The corrected parser preserves those commands so the health check can run.

## Pod resources and networking

### Quadlet network aliases (5.2.0)

Add `NetworkAlias=api` in `[Container]` or `[Pod]` to give the container or pod a network alias.

### Quadlet host entries and port variables (5.3.0)

Both `.container` and `.pod` units accept host mappings such as `AddHost=api:192.0.2.10`. Their `PublishPort` values can contain variables.

### Shared container networking in Quadlet (5.3.0)

Set `Network=proxy.container` in a `.container` unit to use the network namespace of the container defined by `proxy.container`.

### Quadlet pod settings (5.3.0)

Set `DNS`, `DNSOption`, or `DNSSearch` in a `.pod` unit to configure the pod's resolver. Use `IP` and `IP6` for static addresses and `UserNS` for the pod's user namespace.

### Quadlet pod shared memory (5.4.0)

Set `ShmSize=256m` in the `[Pod]` section of a `.pod` unit to size the pod's shared memory.

### Quadlet pod stop timeouts (5.7.0)

Set `StopTimeout=30` in `[Pod]` to give the pod 30 seconds to stop.

## Images, artifacts, builds, and volumes

### Quadlet image builds (5.2.0)

A `.build` unit lets Quadlet build an image for use by a `.container` unit.

### Quadlet artifact units (5.7.0)

Use a `.artifact` Quadlet to manage an OCI artifact through systemd.

### Quadlet image mounts and tags (5.3.0)

Use `Mount=type=image,source=assets.image,target=/assets` in a `.container` unit to mount an image managed by `assets.image`. Repeat `ImageTag=` in a `.image` unit to assign multiple tags.

### Quadlet image pull retries (5.5.0)

Set `Retry=5` and `RetryDelay=10s` in the `[Container]`, `[Image]`, or `[Build]` section to configure retries when an image pull fails.

### Quadlet build inputs (5.7.0)

Set `BuildArg=APP_MODE=production` and `IgnoreFile=/srv/app/build.ignore` in `[Build]` to pass a build argument and select an ignore file. Quadlet now also accepts systemd specifiers in `[Build]` values.

### Quadlet volume declarations (6.0.0)

Use `UID=` and `GID=` in `[Volume]` to set ownership at creation and `Options=` to pass volume options. In `[Container]`, `Mount=type=volume,target=/data` mounts an anonymous volume.

### Quadlet image volumes (5.8.6-6.1.0)

Set `ImageVolume=` in the `[Container]` section of a `.container` unit to control how Podman handles volumes declared by the image.

[^november-notes]: Source batch: 2026-11-podman-container-tools-podman-release-notes.
