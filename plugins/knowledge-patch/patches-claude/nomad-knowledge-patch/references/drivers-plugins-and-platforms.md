# Drivers, Plugins, and Platforms

## External plugin configuration and API compatibility

### External plugin configuration (1.10.0)

Binaries in `plugin_dir` require a matching agent `plugin` block to run. An empty block such as `plugin "my-driver" {}` is sufficient when the plugin needs no settings.

### Remote task-driver support removed (1.10.0)

The task-driver interface drops remote task support. Migrate driver integrations that depend on remote tasks before upgrading.

### Driver network hash method removed (1.10.0-update-2; changelog)

Enterprise 1.10.15 and Community Edition 2.0.5 remove `DriverNetwork.Hash` from the task-driver Go API. Update Go integrations that call it before rebuilding against the new API.

### Task-driver lifecycle hooks (1.10.0-update-2; changelog)

Task-driver plugins can implement optional `Init` and `Shutdown` functions in Enterprise 1.10.14, Enterprise 1.11.8, and Community Edition 2.0.4.

### Task driver mount request names (2.0.0)

In 2.0.1, task driver plugins can read the volume request name from the mount configuration's `RequestName` field when Nomad supplies it.

### Hostname in external driver network requests (changelog)

Starting in 1.11.2 and Enterprise 1.10.8, external driver plugins receive the requested hostname in `NetworkCreateRequest`.

### Executor failure exit code (1.10.0)

The `exec`, `raw_exec`, `java`, and `qemu` drivers report an exit code of `-1` when their executor fails.

## Docker configuration and isolation

### Docker registry email setting removed (1.10.0-update-2)

Enterprise 1.10.7 removes the deprecated `email` field from Docker registry authentication configuration. Drop that field from task configurations before upgrading.

### Docker host namespace authorization (1.10.0-update-2; changelog)

Starting in Enterprise 1.10.14, Enterprise 1.11.8, and Community Edition 2.0.4, a Docker task can select host namespace modes only if the Docker plugin permits them through `allowed_modes` or `allow_privileged`.

### Docker volume restrictions on symlink paths (2.0.4)

The Docker driver enforces the mount restrictions from `volumes.enabled = false` when a mount path resolves through a symlink (CVE-2026-14896).

### Docker image pull timeout (1.10.0; 2026-09-hashicorp-nomad-release-notes)

Set `image_pull_timeout` in the Docker plugin configuration to adjust how long the driver waits for an image pull.

```hcl
plugin "docker" {
  config {
    image_pull_timeout = "10m"
  }
}
```

Starting in 2.0.7, the Docker driver honors `image_pull_timeout` values above five minutes.

### Docker cgroup namespaces (changelog)

The Docker driver's task `config` supports cgroup namespaces starting in 1.10.3.

### Default Docker pause image (upgrade-guide)

From 1.8.4, Docker clients using the default `infra_image` pull `registry.k8s.io/pause-<arch>:3.3`. Update registry allowlists or configure a mirrored image before upgrading clients with restricted egress.

### Windows Docker isolation and administrator user (upgrade-guide)

In 1.8.2, Enterprise 1.7.10, and Enterprise 1.6.13, Windows Docker tasks default to `hyperv` isolation. A task using process isolation as `ContainerAdmin` requires `windows_allow_insecure_container_admin = true` in the Docker plugin configuration or `privileged = true` on the task.

## Exec, raw_exec, and Java tasks

### Raw exec task environment filtering (1.10.0)

The `raw_exec` driver accepts `denied_envvars` in both its driver configuration and the task's `config` block.

### Raw exec task user on Windows (1.10.0)

On Windows, `raw_exec` now honors the task's `user` setting.

### Linux raw_exec memory limits (upgrade-guide)

In 1.7.0, `raw_exec` starts enforcing memory limits through cgroups on Linux. Remove the obsolete `no_cgroups` option from the plugin configuration before 1.8.0, where it causes agent startup to fail.

### Memory locking in exec tasks (upgrade-guide)

From 1.6.0, the `exec` driver honors the host's locked-memory limit. Before upgrading, add `"ipc_lock"` to the client's existing `exec` plugin `allow_caps` list and to the `config.cap_add` list of each `exec` task that uses `mlock`.

### Java task working directory (2.0.5)

The Java task driver now honors the `work_dir` option in the task's `config` block.

## QEMU configuration and shutdown

### QEMU emulator, machine type, and CPU arguments (1.11-upgrade)

In 1.11.1, QEMU tasks can set `emulator` and `machine_type` in their `config` block. The example shows the defaults. With `accelerator = "kvm"`, QEMU now honors the configured machine type, so set `machine_type = "host"` to retain the previously forced value. For KVM tasks that request `resources.cores`, Nomad derives `-smp` from the core count only when the task supplies no custom `-smp` flag.

```hcl
config {
  emulator     = "qemu-system-x86_64"
  machine_type = "pc"
}
```

### QEMU filesystem environment paths (1.11-upgrade)

Starting in 1.11.2, QEMU filesystem environment variables hold host file paths. Update job specifications that expect values such as `/alloc` or `/local`.

### QEMU emulator allowlist (1.11.0)

In 1.11.2, use the QEMU plugin's `emulators_allowlist` to restrict the emulator binaries tasks may select. The `driver.qemu.emulators` client attribute reports the advertised emulators.

### QEMU graceful shutdown timing (changelog)

With `graceful_shutdown` enabled, QEMU waits for `kill_timeout` before Nomad signals the process in 1.11.2 and Enterprise 1.10.8.

## Client networking and fingerprints

### CNI plugin discovery (1.11.0)

Starting in 1.11.2, the default `client.cni_path` includes `/usr/libexec/cni`. Nomad searches the remaining paths after a lookup fails in one directory.

### Reloadable client fingerprints (1.11.0)

In 1.11.2, CPU, memory, network, CNI plugin, and cloud fingerprints can be reloaded without restarting the client. Configure cloud fingerprint retries in `client.fingerprint` for `env_aws`, `env_azure`, `env_digitalocean`, and `env_gcp`.

### Bridge and CNI networking on IPv6-only interfaces (1.11.0-update-2)

In 1.11.0, clients can detect IPv6-only interfaces for tasks using bridge or CNI network mode.

### Task networking after a client restart (1.11.0-update-2)

In 1.11.0, clients restore task network status after restarting. Restarted tasks receive the correct networking environment variables, hosts file, and `resolv.conf`.

### CNI requirement for networking recovery (upgrade-guide)

The 1.9.5 fix for restoring allocation networking after a client host reboot requires CNI reference plugins 1.2.0 or later. Older plugins fall back to the prior recovery behavior.

### Bridge networking placement checks (upgrade-guide)

Servers starting in 1.8.0 add CNI availability constraints when submitting jobs that use `bridge` networking. If upgrading from before 1.5.0, upgrade the clients too before submitting these jobs so eligible clients advertise their CNI plugins.

### CPU capacity detection (upgrade-guide)

From 1.7, Nomad uses CPU base frequency when available and accounts for heterogeneous cores, so schedulable CPU bandwidth can change on upgrade. On EC2, install `dmidecode` before starting the client because it supplies the CPU data formerly built into Nomad.

## Operating systems, images, and builds

### Windows agent service and event logging (1.10.0-update-2)

Nomad 1.10.5 adds CLI support for installing and uninstalling the agent as a Windows service. The agent can also log to the Windows Event Log.

### Timezone data in the Nomad image (1.11.0)

The Nomad Docker image includes `tzdata` for code that uses named time zones inside the agent container.

### Linux ppc64le support (2.0.0)

Nomad Enterprise 2.0.0 supports Linux on `ppc64le`.

### Static build targets (changelog)

The `dev-static` and `static-release` build targets disable CGO and produce statically linked binaries in 1.11.2 and Enterprise 1.10.8.
