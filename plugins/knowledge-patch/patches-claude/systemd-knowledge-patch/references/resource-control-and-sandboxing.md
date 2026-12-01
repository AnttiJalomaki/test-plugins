# Resource Control and Sandboxing

## Legacy cgroup configuration

### Legacy cgroup settings require a boot override (257)

Systemd ignores configuration enabling legacy or hybrid cgroup hierarchies by default. To retain either mode on v257, keep its existing configuration and also pass `SYSTEMD_CGROUP_ENABLE_LEGACY_FORCE=1` on the kernel command line.

## Effective limits, huge pages, and OOM monitoring

### Units report effective resource limits (256-release-notes)

`systemctl show -p EffectiveMemoryMax -p EffectiveMemoryHigh -p EffectiveTasksMax demo.service` reports the most stringent memory and task limits known to systemd for that unit.

### HugeTLB usage counts toward cgroup memory limits (259)

Systemd mounts cgroup v2 with `memory_hugetlb_accounting` on kernels that support it, starting with Linux 6.6. HugeTLB allocations now contribute to the memory controller's usage totals and limits.

### Units expose separate OOM kill counters (259)

`OOMKills` counts kernel OOM kills and `ManagedOOMKills` counts kills by systemd-oomd for units that spawn processes. Inspect a service with `systemctl show -p OOMKills -p ManagedOOMKills example.service`.

### Managed OOM pressure duration can vary by unit (257-release-notes)

Set `ManagedOOMMemoryPressureDurationSec=45s` on a unit to override the interval over which systemd-oomd evaluates that unit's memory pressure.

### Oomd prekill hooks (260-release-notes)

Components can register a Varlink socket in systemd-oomd's prekill hook directory to receive a synchronous callback before it kills a cgroup.

## User namespaces and delegated identity mappings

### User namespaces can retain the first 65536 identities (257)

Set `PrivateUsers=identity` to map UIDs and GIDs 0 through 65535 to the same numeric IDs inside the service's user namespace.

### Private user namespaces can preserve the full ID range (258-release-notes)

Set `PrivateUsers=full` to identity-map the full 32-bit UID/GID range. Use this when the service needs identities above the first 65,536 mapped by `PrivateUsers=identity`.

### Services can request managed user IDs (260)

Set `PrivateUsers=managed` in a service to acquire a transient range of 65,536 UIDs and GIDs from nsresourced. With `PrivateUsers=full`, the detection workaround for nested systemd versions older than v257 has been dropped.

### Services can join an existing user namespace (259)

Set `UserNamespacePath=/run/demo/userns` in `[Service]` to join the user namespace pinned at that path. The path can also refer to a process's `/proc/PID/ns/user` entry.

### Units can choose which namespaces to delegate (258-release-notes)

`DelegateNamespaces=` selects namespace types owned by the unit's private user namespace. The service can modify those delegated namespaces, while namespaces owned by the host user namespace stay under host control.

### Brokered namespaces can access inodes outside their ID range (260-release-notes)

Nsresourced no longer restricts access to inodes solely because their owning UID or GID is outside the namespace's transient range. Ordinary filesystem permissions still apply.

### Namespace broker mapping modes (260-release-notes)

Nsresourced can map just the client's UID, including when that mapping is combined with additional delegated blocks. When delegating transient IDs, it can also identity-map the foreign UID/GID range.

## Private temporary directories

### Private temporary directories can use a separate tmpfs (257)

Set `PrivateTmp=disconnected` to have systemd provide the unit's `/tmp` and `/var/tmp` from a separate tmpfs.

### Early-boot units get different private temporary mounts (260)

With `PrivateTmp=yes` and `DefaultDependencies=no`, a unit without an explicit requirement for `/tmp` gets a disconnected `/tmp`. The private `/var/tmp` mount is omitted if the unit has no explicit ordering for `/var`.

## Private cgroup and PID views

### Services can have a private cgroup filesystem (257)

Set `ProtectControlGroups=private` for a new cgroup namespace with its own cgroupfs mount. Set `ProtectControlGroups=strict` to mount that view read-only.

### A service can get a private PID namespace (257-release-notes)

Set `PrivatePIDs=yes` in `[Service]` to run the process as PID 1 in its own PID namespace. The unit gets a `/proc` view limited to that namespace.

## Private hostname and BPF delegation

### A service can manage its private hostname (258)

Use `ProtectHostname=private:worker` in `[Service]` to initialize the service's own hostname to `worker`. The process can then change its hostname locally.

### Services can delegate operations on a private BPF filesystem (258-release-notes)

`PrivateBPF=yes` gives the service a private bpffs mount. Use `BPFDelegateCommands=`, `BPFDelegateMaps=`, `BPFDelegatePrograms=`, and `BPFDelegateAttachments=` to select the BPF operations available to unprivileged workloads through that mount.

## Logging sockets in mount namespaces

### Services can control logging sockets in their mount sandbox (257-release-notes)

Use `BindLogSockets=yes` in `[Service]` to bind-mount the AF_UNIX sockets needed for logging into the service's mount namespace.

## Managed directory permissions, mappings, and quotas

### Managed service directories can be read-only (257-release-notes)

For example, set `StateDirectory=demo::ro` in `[Service]` to make the managed directory read-only inside the unit. The `:ro` flag also applies to `RuntimeDirectory=`, `CacheDirectory=`, `LogsDirectory=`, and `ConfigurationDirectory=`.

### Dynamic users can get ID-mapped service directories (257-release-notes)

With `DynamicUser=yes`, systemd prefers ID-mapped mounts for managed state, runtime, cache, and log directories on filesystems that support them. The backing files can be owned by `nobody` on the host while the dynamic UID owns them in the unit's view.

### Services can set quotas on managed directories (258)

In `[Service]`, set `StateDirectoryQuota=2G` to limit the managed state directory and `StateDirectoryAccounting=yes` to show its use in `systemctl status`. The `CacheDirectory` and `LogsDirectory` settings have matching quota and accounting options, backed by XFS or ext4 project quotas.

## Slice concurrency limits

### Slice limits can queue or reject starts (258)

Set `ConcurrencySoftMax=` to keep excess start jobs queued until space opens and `ConcurrencyHardMax=` to fail jobs above the hard limit. For example, give batch workers `Slice=batch.slice` and define these limits in `batch.slice`.

```ini
[Slice]
ConcurrencySoftMax=4
ConcurrencyHardMax=12
```

### Slice limits can count only activating units (2026-09-systemd-systemd-release-notes)

In a slice's `[Slice]` section, `ActivatingConcurrencyMax=4` permits four units in its hierarchy to be activating at once. Queued activations start automatically as slots become free.

## CPU scheduling, NUMA, and transparent huge pages

### Services can select SCHED_EXT (260-release-notes)

Set `CPUSchedulingPolicy=ext` in `[Service]` to select the kernel's `SCHED_EXT` scheduling policy.

### NUMA policies include preferred-many and weighted interleave (2026-09-systemd-systemd-release-notes)

`NUMAPolicy=preferred-many` requires Linux 5.15 or later. `NUMAPolicy=weighted-interleave` requires Linux 6.9 or later and uses the kernel's `weighted_interleave` sysfs weights.

### Transparent huge pages can be disabled per service (260)

Set `MemoryTHP=no` in `[Service]` to disable transparent huge pages for the service.

## Verified overlay execution

### Overlay execution can use verified lower layers (2026-09-systemd-systemd-release-notes)

With Linux 7.2 or newer, `RestrictFileSystemAccess=` can permit execution of overlayfs files backed by a signed, verified dm-verity filesystem. It still denies execution from a writable upper layer, and older kernels deny execution from the overlay entirely.
