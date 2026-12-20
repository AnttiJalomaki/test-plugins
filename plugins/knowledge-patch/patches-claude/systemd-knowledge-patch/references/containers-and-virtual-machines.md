# Containers and Virtual Machines

## Starting and connecting to guests

### Capsules run a service manager under a transient identity
Version boundary: Added in v256

Start a capsule with `systemctl start capsule@demo.service` and inspect its units with `systemctl --capsule=demo list-units`. The capsule has a user service manager with home `/var/lib/capsules/demo` and a dynamic user identity that exists while the manager runs. `systemd-run` also accepts `--capsule=` or `-C`.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### Socket-activated SSH for local guests
Version boundary: Added in v256

If `sshd` is installed, `systemd-ssh-generator` can activate it on vsock port 22 in a VM with `AF_VSOCK` support, or on `/run/host/unix-export/ssh` in a full-OS container whose manager pre-mounts `/run/host/unix-export/`. With the client-side `systemd-ssh-proxy` configured via `ProxyCommand` and `ProxyUseFdpass`, `ssh vsock/4711` connects to VM CID 4711 without guest networking. The generated `sshd@.service` fallback requires the distribution's SSH privilege separation directory to exist.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg49813.html>

### Machinectl can start images as VMs
Version boundary: Added in v256

Run `machinectl start --runner=vmspawn demo` or `machinectl start -V demo` to start the image with `systemd-vmspawn`. The default runner is still `nspawn`.

Source: systemd-v256-news.md

### SSH to a local VM by machine name
Version boundary: Added in v257

Use `ssh machine/foobar` with `systemd-ssh-proxy` to connect over AF_VSOCK to the local VM `foobar` registered with `systemd-machined`.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Unprivileged machine runners search a per-user image directory
Version boundary: Added in v258

`systemd-nspawn` and `systemd-vmspawn` now look in `~/.local/state/machines/` when run unprivileged. Use `systemd-dissect --discover --user` to discover user images, or `--system` to choose the system scope.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Vsock addresses work with scp and rsync
Version boundary: Added in v258

With `systemd-ssh-proxy` configured, use `scp foo.txt vsock%4711:` to copy a file to a VM with CID 4711. The percent separator also works for rsync.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Hidden machine images default to read-only
Version boundary: Changed in v259

`systemd-machined` now exposes disk images whose names start with a dot as read-only by default. These images can serve as pristine download copies while a separate writable copy is in use.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Vmspawn boots qcow2 images
Version boundary: Added in v260

Pass `--image-format=qcow2` to select qcow2 for the boot disk. The `--extra-drive=` option also accepts a colon-separated image-format parameter.

Source: systemd-v260-news.md

### Ephemeral VMs
Version boundary: Added in v260

Run `systemd-vmspawn --image=guest.raw --ephemeral` to boot a VM without persisting changes to its boot image. The option works analogously to `systemd-nspawn --ephemeral`.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### Vmspawn supports TDX and pre-enrolled Secure Boot keys
Version boundary: Added in v262

`systemd-vmspawn --coco=` supports TDX as well as SEV-SNP and selects confidential VM firmware through QEMU firmware descriptors. `--secure-boot=yes` can select firmware with pre-enrolled keys. Confidential VM firmware has no writable NVRAM for runtime key enrollment.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Machine management and guest integration

### Guest lifecycle notifications
Version boundary: Added in v256

PID 1 sends its supervising VM or container manager `X_SYSTEMD_HOSTNAME=` and `X_SYSTEMD_MACHINE_ID=` at boot, `X_SYSTEMD_UNIT_ACTIVE=` as it reaches each target, and `X_SYSTEMD_SIGNALS_LEVEL=2` after it installs its signal handlers. Before shutdown it sends `X_SYSTEMD_SHUTDOWN=` with `poweroff`, `halt`, or `reboot`, plus `X_SYSTEMD_REBOOT_PARAMETER=` if a reboot argument was supplied.

Source: <https://github.com/systemd/systemd/releases/tag/v256>

### Machine registration has a per-user scope
Version boundary: Added in v259

Use `machinectl --user` or `machinectl --system` to select the corresponding `systemd-machined` instance. Nspawn and vmspawn register with both the caller's user instance and the system instance as permissions allow, and `systemd-ssh-proxy` checks both for the vsock CID.

Source: systemd-v259-news.md

### Vmspawn uses backing filenames as disk serials
Version boundary: Changed in v259

`systemd-vmspawn` sets the serial of an attached block device to its backing filename on the host. This lets the guest identify file-backed devices through its `/dev/disk/by-id/` symlinks.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Host users can be bound into VMs with supplementary groups
Version boundary: Added in v259

`systemd-vmspawn` supports `--bind-user=` and `--bind-user-shell=` for sharing a host account with the guest. Both vmspawn and nspawn accept `--bind-user-group=wheel` to add the account bound via `--bind-user=` to the guest's `wheel` group.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Vmspawn enables the guest agent in GUI mode
Version boundary: Changed in v259

`systemd-vmspawn --console=gui` now enables the QEMU guest agent channel `org.qemu.guest_agent.0`.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Machined accepts pidfds in its extended registration calls
Version boundary: Added in v259

The D-Bus methods `RegisterMachineEx()` and `CreateMachineEx()` in `systemd-machined` accept pidfds for the machine's leader process.

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Vmspawn can select the machined instance
Version boundary: Added in v260

Pass `--user` or `--system` to `systemd-vmspawn` to select which `systemd-machined` instance registers the VM.

Source: <https://github.com/systemd/systemd/releases/tag/v260>

### Machined drops a Varlink registration argument
Version boundary: Removed in v261.2, v260.4, v259.8, v258.10

The machined Varlink registration method no longer accepts the `supervisor` input parameter.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>, <https://api.github.com/repos/systemd/systemd/compare/v260.3...v260.4>, <https://api.github.com/repos/systemd/systemd/compare/v259.7...v259.8>, <https://api.github.com/repos/systemd/systemd/compare/v258.9...v258.10>

### Machined accepts numeric UIDs for D-Bus shell requests
Version boundary: Changed in v261.2, v260.4, v259.8, v258.10

The machined D-Bus shell-opening call accepts a numeric user ID in the user argument.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>, <https://api.github.com/repos/systemd/systemd/compare/v260.3...v260.4>, <https://api.github.com/repos/systemd/systemd/compare/v259.7...v259.8>, <https://api.github.com/repos/systemd/systemd/compare/v258.9...v258.10>

### Administrators can register machines for other users
Version boundary: Changed in v262

Privileged machined callers authenticated through polkit as administrators may register machines for other users. The Varlink `Register` method derives the supervisor from the caller and ignores the deprecated `supervisorProcessId` input.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

## Guest cgroups, networking, and ownership

### Nspawn bind mounts map directory owners
Version boundary: Added in v256

Use `systemd-nspawn --bind=/srv/data:/data:owneridmap` to map the owner of the target directory inside the container to the owner of the source directory on the host.

Source: <https://github.com/systemd/systemd/releases/tag/v256>

### Unified cgroups in nspawn guests without systemd
Version boundary: Changed in v257

When a container root filesystem has no systemd installation, nspawn now mounts the unified cgroup hierarchy into the container. Set `SYSTEMD_NSPAWN_UNIFIED_HIERARCHY=0` in nspawn’s environment to override this behavior.

Source: <https://www.mail-archive.com/systemd-devel@lists.freedesktop.org/msg50398.html>

### Directory trees can back unprivileged containers
Version boundary: Added in v258

An unprivileged nspawn caller can use a directory tree owned by the reserved foreign UID/GID range when its parent directory is owned by the caller. The broker can create a suitable directory with `MakeDirectory()` and supply an ID-mapped mount with `MountDirectory()`.

Source: systemd-v258-news.md

### Nspawn always uses cgroup v2
Version boundary: Removed in v258

The legacy and hybrid cgroup v1 hierarchies have been removed. System boot and nspawn container initialization now always mount the unified cgroup v2 hierarchy.

Source: <https://github.com/systemd/systemd/releases/tag/v258>

### Nspawn files can select an existing network namespace
Version boundary: Added in v259

Set `NamespacePath=` in the `[Network]` section of a `.nspawn` file to boot the container in the network namespace at that path.

```ini
[Network]
NamespacePath=/run/netns/example
```

Source: <https://github.com/systemd/systemd/releases/tag/v259>

### Nested containers can request more delegated IDs
Version boundary: Added in v260

`systemd-nsresourced` can delegate extra UID/GID ranges in multiples of 64K, combine them with a mapping of only the client’s UID, and optionally identity-map the foreign UID/GID range. Nspawn’s `--private-users-delegate=` can automatically make the namespace and mount delegation Varlink sockets available inside the container for nested use.

Source: systemd-v260-news.md

### IMDS network mode defaults to unlocked
Version boundary: unversioned, documented as of 2026-07-23

The documented default IMDS network mode is `unlocked`.

Source: <https://api.github.com/repos/systemd/systemd/compare/v261.1...v261.2>

### Nspawn files default to automatic ownership handling
Version boundary: Changed in v262

In `.nspawn` files, `PrivateUsersOwnership=` defaults to `auto` for `PrivateUsers=pick` and `PrivateUsers=managed`. Their old defaults were `chown` and `off`, respectively.

Source: <https://github.com/systemd/systemd/releases/tag/v262>

### Nspawn enables unprivileged ping for mapped group IDs
Version boundary: Changed in v262

When nspawn creates both the user and network namespaces, it sets `net.ipv4.ping_group_range` to the mapped GID range so container users with mapped GIDs can make ICMP echo sockets. Externally supplied network namespaces keep their own setting.

Source: <https://github.com/systemd/systemd/releases/tag/v262>
