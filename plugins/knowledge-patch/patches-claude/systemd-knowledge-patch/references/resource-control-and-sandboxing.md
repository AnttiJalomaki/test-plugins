# Resource Control and Sandboxing

## Namespaces, identities, and filesystem restrictions

### User namespace resource delegation
Version boundary: Added in v256

`systemd-nsresourced.service` provides a Varlink API that assigns a transient 64K UID/GID range to a client-supplied uninitialized user namespace. The API can also delegate mount file descriptors, cgroups, and network interfaces to a namespace initialized this way.

Source: <https://github.com/systemd/systemd/releases/tag/v256>

### Identity mapping in service user namespaces
Version boundary: Added in v257

Set `PrivateUsers=identity` in `[Service]` to create a user namespace that maps the first 65,536 UIDs and GIDs to the same numeric IDs as on the host.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Private cgroup namespaces for services
Version boundary: Added in v257

Set `ProtectControlGroups=private` in `[Service]` to give the service its own cgroup namespace and mount cgroupfs accordingly. Use `ProtectControlGroups=strict` to put cgroupfs in that namespace on a read-only mount.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Managed service directories can be read-only
Version boundary: Added in v257

Use the `ro` flag on an individual managed directory, for example `StateDirectory=example::ro` in `[Service]`. The flag also applies to `RuntimeDirectory=`, `CacheDirectory=`, `LogsDirectory=`, and `ConfigurationDirectory=`.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Dynamic users use ID-mapped mounts for managed directories
Version boundary: Changed in v257

With `DynamicUser=` and `StateDirectory=`, `RuntimeDirectory=`, `CacheDirectory=`, or `LogsDirectory=`, systemd prefers an ID-mapped mount when the path supports it. The mount maps ownership from the host’s `nobody` user to the dynamic user and avoids a recursive ownership change.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Services can change their hostname privately
Version boundary: Added in v258

Set `ProtectHostname=private:worker` in `[Service]` to create a private UTS namespace with initial hostname `worker`. The service can change the hostname in that namespace without changing the host's hostname.

Source: systemd-v258-news.md

### Private user namespaces can map the full UID range
Version boundary: Added in v258

Use `PrivateUsers=full` in `[Service]` to identity-map the full 32-bit UID range into the unit's private user namespace.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Services can join an existing user namespace
Version boundary: Added in v259

Set `UserNamespacePath=/run/namespaces/example` in `[Service]` to run the service in the user namespace pinned at that path.

Source: systemd-v259-news.md

### Transient services can receive their root directory as a descriptor
Version boundary: Added in v259

Set the `RootDirectoryFileDescriptor=` property when creating a transient service to pass an open file descriptor for its root directory.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Transient commands can inherit the caller's root directory
Version boundary: Added in v259

`systemd-run --same-root-dir` (short form `-R`) and `run0 --same-root-dir` use the caller's root directory for the new service. `systemd-run --root-directory=/path/to/root` can set an explicit root directory.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Private user namespaces can use transient IDs
Version boundary: Added in v260

Set `PrivateUsers=managed` in `[Service]` to allocate a transient range of 65,536 UIDs and GIDs through `systemd-nsresourced`.

Source: systemd-v260-news.md

### Early-boot units can get a disconnected private tmp
Version boundary: Changed in v260

A unit with `PrivateTmp=yes` and `DefaultDependencies=no` gets a disconnected `/tmp/` unless it explicitly requires `/tmp/`. With those settings, systemd also skips the private `/var/tmp/` mount unless the unit explicitly orders itself with respect to `/var/`.

Source: systemd-v260-news.md

### A unit can bind all its sockets to an interface
Version boundary: Added in v260

Set `BindNetworkInterface=vrf-blue` in `[Service]` to bind all sockets the service creates to that interface, for example when running it in a VRF.

Source: systemd-v260-news.md

### PrivateUsers=full drops a nested-manager workaround
Version boundary: Changed in v260

`PrivateUsers=full` drops the workaround that let nested systemd versions older than v257 detect the ID mapping correctly.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### Delegated namespaces can access inodes outside their ID range
Version boundary: Changed in v260

The nsresourced BPF-LSM policy now allows processes in namespaces with delegated transient IDs to access inodes owned by UIDs or GIDs outside that range. The policy still prevents transient ownership from being persisted to disk.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### Filesystem execution restrictions recognize verified overlay data
Version boundary: Changed in v262

With Linux 7.2 or newer, `RestrictFileSystemAccess=` can allow execution from overlayfs when the file data resides on a signed, verified dm-verity filesystem. Files in a writable upper layer remain denied. On older kernels, the restriction denies execution from overlayfs entirely.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Cgroup accounting, quotas, and memory pressure

### Per-unit duration for managed OOM pressure
Version boundary: Added in v257

Set `ManagedOOMMemoryPressureDurationSec=30s` in a service unit to specify the pressure duration that systemd-oomd uses for that unit.

Source: <https://github.com/systemd/systemd/releases/tag/v257>

### Service directories can carry project quotas
Version boundary: Added in v258

Use `StateDirectoryQuota=`, `CacheDirectoryQuota=`, or `LogsDirectoryQuota=` for unit-specific limits on ext4 and XFS. The corresponding `StateDirectoryAccounting=`, `CacheDirectoryAccounting=`, and `LogsDirectoryAccounting=` settings expose usage in `systemctl status`. Project quotas for these settings are unavailable on Btrfs.

Source: systemd-v258-news.md

### Cgroup memory accounting includes HugeTLB
Version boundary: Changed in v259

On Linux 6.6 and later, systemd mounts cgroup v2 with `memory_hugetlb_accounting`, so HugeTLB memory is counted toward the cgroup's memory-controller usage.

Source: systemd-v259-news.md

### Unit properties count OOM kills by source
Version boundary: Added in v259

`OOMKills` counts process kills by the kernel and `ManagedOOMKills` counts those by `systemd-oomd`. The two properties are available on services and other unit types that spawn processes.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Oomd supports synchronous prekill hooks
Version boundary: Added in v260

Other components can register a Varlink socket in the hook directory to run synchronously before `systemd-oomd` kills a cgroup.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

## Scheduling and activation limits

### Slices can queue or reject excess unit starts
Version boundary: Added in v258

In a `.slice` unit's `[Slice]` section, `ConcurrencySoftMax=4` keeps excess start jobs queued until space opens, and `ConcurrencyHardMax=12` rejects jobs beyond the hard limit.

Source: systemd-v258-news.md

### Services can use the SCHED_EXT scheduler
Version boundary: Added in v260

Set `CPUSchedulingPolicy=ext` in `[Service]` to select the kernel's `SCHED_EXT` scheduling policy.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### Limit simultaneous activations in a slice hierarchy
Version boundary: Added in v262

Set `ActivatingConcurrencyMax=4` in `[Slice]` to limit the number of units simultaneously in the activating state in that hierarchy. Further activations queue and start automatically as slots open.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### NUMA policies for multiple preferred nodes and weighted interleave
Version boundary: Added in v262

`NUMAPolicy=preferred-many` requires Linux 5.15 or newer. `NUMAPolicy=weighted-interleave` requires Linux 6.9 or newer and takes its weights from the kernel's `weighted_interleave` sysfs files.

Source: <https://github.com/systemd/systemd/releases/tag/v262>
