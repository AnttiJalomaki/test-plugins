# Storage, Drivers, and Plugins

## Host volumes and CSI

### Dynamic host volumes and stateful deployments

Create a dynamic host volume with `nomad volume create ./data.volume.hcl` or the API while the clients are running. Reference the volume in the task group's `volume` block and set `volume = "data"` in the task's `volume_mount` block. For stateful deployments, `sticky = true` keeps replacement allocations associated with the same volume.

```hcl
volume "data" {
  type   = "host"
  source = "data"
  sticky = true
}
```

(Source batch: `1.10.0`.)

### Volume deletion by ID prefix or across namespaces

`nomad volume delete` accepts an ID prefix and `-namespace='*'` for a search across namespaces.

```sh
nomad volume delete -type csi -namespace='*' aeea91a0
```

(Source batch: `1.10.0`.)

### CSI capabilities and events

`nomad volume status` shows CSI volume capabilities. CSI volume and plugin events are available on the event stream.

In 2.1.0, the CSI capabilities shown by `nomad plugin status -verbose` are limited to those the plugin supports.

(Source batch: `1.10.0`; `2026-10-hashicorp-nomad-release-notes`.)

### Host volume cleanup after node garbage collection

In 1.10.2, `gc_volumes_on_node_gc` enables host volume cleanup when Nomad garbage-collects a node. Use `nomad volume delete -type=host -force <volume-id>` for manual cleanup after the node has already been collected.

(Source batch: `1.10.0-update-2`.)

### Per-allocation host volume protection

Enterprise 1.10.14, Enterprise 1.11.8, and Community Edition 2.0.4 block deletion of a host volume claimed by an allocation using `per_alloc`.

(Source batch: `1.10.0-update-2`; `changelog`.)

### Dynamic host volume claim deletion permissions

Nomad checks the `host-volume-delete` capability in the namespace that owns the claim when authorizing deletion of a dynamic host volume claim.

(Source batch: `2.0.4`.)

### Static host volume feasibility

In 2.0.4, a request with `sticky = true` for a static host volume is rejected during node feasibility checks, so the unsupported request no longer fails the entire evaluation.

(Source batch: `2.0.0`.)

### Feasibility checks for multiple host volumes

For a task group that requests multiple host volumes, the scheduler checks the remaining volume requests after finding a match for a sticky volume.

(Source batch: `2.0.4`.)

### Feasibility checks for per-allocation volumes

In 2.0.6, the scheduler still checks feasibility for later allocations in a task group with `per_alloc` volumes after a placement in that group fails.

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)

### CSI volume mounts during shutdown

In 1.11.0, CSI volumes stay mounted while tasks that use them are shutting down.

(Source batch: `1.11.0-update-2`.)

### Storage available for scheduling

Starting in 1.11.1, Nomad computes schedulable storage as `totalBytes - client.reserved.disk` and removes the `unique.storage.bytesfree` node attribute. Set `client.reserved.disk` to cover at least the disk space the host OS uses.

In 1.11.1, `client.disk_free_mb` is deprecated. Move the reservation to `client.reserved.disk`.

(Source batch: `1.11-upgrade`; `1.11.0`.)

## Task driver plugins

### External plugin configuration

Binaries in `plugin_dir` require a matching agent `plugin` block to run. An empty block such as `plugin "my-driver" {}` is sufficient when the plugin needs no settings.

(Source batch: `1.10.0`.)

### Remote task-driver support removed

The task-driver interface drops remote task support. Migrate driver integrations that depend on remote tasks before upgrading.

(Source batch: `1.10.0`.)

### Driver network hash method removed

Enterprise 1.10.15 and Community Edition 2.0.5 remove `DriverNetwork.Hash` from the task-driver Go API. Update Go integrations that call it before rebuilding against the new API.

(Source batch: `1.10.0-update-2`; `changelog`.)

### Task-driver lifecycle hooks

Task-driver plugins can implement the optional `Init` and `Shutdown` functions in Enterprise 1.10.14, Enterprise 1.11.8, and Community Edition 2.0.4.

(Source batch: `1.10.0-update-2`; `changelog`.)

### Task driver mount request names

In 2.0.1, task driver plugins can read the volume request name from the mount configuration's `RequestName` field when Nomad supplies it.

(Source batch: `2.0.0`.)

### Hostname in external driver network requests

Starting in 1.11.2 and Enterprise 1.10.8, external driver plugins receive the requested hostname in `NetworkCreateRequest`.

(Source batch: `changelog`.)

### Executor failure exit code

The `exec`, `raw_exec`, `java`, and `qemu` drivers report an exit code of `-1` when their executor fails.

(Source batch: `1.10.0`.)

## Docker tasks

### Docker registry email setting removed

Enterprise 1.10.7 removes the deprecated `email` field from Docker registry authentication configuration. Drop that field from task configurations before upgrading.

(Source batch: `1.10.0-update-2`.)

### Docker host namespace authorization

Starting in Enterprise 1.10.14, Enterprise 1.11.8, and Community Edition 2.0.4, a Docker task can select host namespace modes only if the Docker plugin permits them through `allowed_modes` or `allow_privileged`.

(Source batch: `1.10.0-update-2`; `changelog`.)

### Docker volume restrictions on symlink paths

The Docker driver enforces the mount restrictions from `volumes.enabled = false` when a mount path resolves through a symlink (CVE-2026-14896).

(Source batch: `2.0.4`.)

### Docker image pull timeout

Set `image_pull_timeout` in the Docker plugin configuration to adjust how long the driver waits for an image pull.

```hcl
plugin "docker" {
  config {
    image_pull_timeout = "10m"
  }
}
```

Starting in 2.0.7, the Docker driver honors `image_pull_timeout` values above five minutes.

(Source batch: `1.10.0`; `2026-09-hashicorp-nomad-release-notes`.)

### Docker cgroup namespaces

The Docker driver's task `config` supports cgroup namespaces starting in 1.10.3.

(Source batch: `changelog`.)

### Default Docker pause image

From 1.8.4, Docker clients using the default `infra_image` pull `registry.k8s.io/pause-<arch>:3.3`. Update registry allowlists or configure a mirrored image before upgrading clients with restricted egress.

(Source batch: `upgrade-guide`.)

### Windows Docker isolation and administrator user

In 1.8.2, Enterprise 1.7.10, and Enterprise 1.6.13, Windows Docker tasks default to `hyperv` isolation. A task using process isolation as `ContainerAdmin` requires `windows_allow_insecure_container_admin = true` in the Docker plugin configuration or `privileged = true` on the task.

(Source batch: `upgrade-guide`.)

## Exec and Java tasks

### Raw exec task environment filtering

The `raw_exec` driver accepts `denied_envvars` in both its driver configuration and the task's `config` block.

(Source batch: `1.10.0`.)

### Raw exec task user on Windows

On Windows, `raw_exec` now honors the task's `user` setting.

(Source batch: `1.10.0`.)

### Linux raw_exec memory limits

In 1.7.0, `raw_exec` starts enforcing memory limits through cgroups on Linux. Remove the obsolete `no_cgroups` option from the plugin configuration before 1.8.0, where it causes agent startup to fail.

(Source batch: `upgrade-guide`.)

### Memory locking in exec tasks

From 1.6.0, the `exec` driver honors the host's locked-memory limit. Before upgrading, add `"ipc_lock"` to the client's existing `exec` plugin `allow_caps` list and to the `config.cap_add` list of each `exec` task that uses `mlock`.

(Source batch: `upgrade-guide`.)

### Java task working directory

The Java task driver now honors the `work_dir` option in the task's `config` block.

(Source batch: `2.0.5`.)

## QEMU tasks

### QEMU emulator, machine type, and CPU arguments

In 1.11.1, QEMU tasks can set `emulator` and `machine_type` in their `config` block. The example shows the defaults. With `accelerator = "kvm"`, QEMU now honors the configured machine type, so set `machine_type = "host"` to retain the previously forced value. For KVM tasks that request `resources.cores`, Nomad derives `-smp` from the core count only when the task supplies no custom `-smp` flag.

```hcl
config {
  emulator     = "qemu-system-x86_64"
  machine_type = "pc"
}
```

(Source batch: `1.11-upgrade`.)

### QEMU filesystem environment paths

Starting in 1.11.2, QEMU filesystem environment variables hold host file paths. Update job specifications that expect values such as `/alloc` or `/local`.

(Source batch: `1.11-upgrade`.)

### QEMU emulator allowlist

In 1.11.2, use the QEMU plugin's `emulators_allowlist` to restrict the emulator binaries tasks may select. The `driver.qemu.emulators` client attribute reports the advertised emulators.

(Source batch: `1.11.0`.)

### QEMU graceful shutdown timing

With `graceful_shutdown` enabled, QEMU waits for `kill_timeout` before Nomad signals the process in 1.11.2 and Enterprise 1.10.8.

(Source batch: `changelog`.)

## Artifacts and task directories

### Artifact downloader environment

In 1.5.0, the downloader starts with a fixed `PATH=/usr/local/bin:/usr/bin:/bin` and task-local `TMPDIR` on Linux and macOS. On Windows it inherits `PATH`, `HOMEPATH`, `HOMEDRIVE`, and `USERPROFILE` and sets task-local `TMP` and `TEMP`. Configure downloads via `artifact.options` and `artifact.headers`, or use the client artifact setting `set_environment_variables` to pass selected client environment variables through.

(Source batch: `upgrade-guide`.)

### Artifact filesystem isolation

From 1.5.0, downloads run in a subprocess that uses Landlock on supported Linux systems, and 1.5.1 restores execution as root on Linux. For Git over SSH, put the required host keys in `/etc/ssh/ssh_known_hosts`. The client artifact setting `disable_filesystem_isolation` controls the filesystem sandbox.

(Source batch: `upgrade-guide`.)

### Artifact decompression limits

From 1.5.0, each extracted artifact is limited to 100 GB and 4,096 files by default. Adjust `decompression_size_limit` and `decompression_file_count_limit` in the client artifact configuration when larger payloads are expected.

(Source batch: `upgrade-guide`.)

### Artifact checksums from remote files

Starting in 2.0.6, job validation accepts `file:<url>` in an artifact's `checksum` option. Nomad fetches the expected checksum from that URL.

```hcl
artifact {
  source = "https://downloads.example.com/app.tar.gz"
  options {
    checksum = "file:https://downloads.example.com/app.tar.gz.sha256"
  }
}
```

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)

### Migration of symlinked task directories

Starting in 2.1.1, Nomad clients refuse to migrate task directories that are symlinks.

(Source batch: `2026-10-hashicorp-nomad-release-notes`.)
