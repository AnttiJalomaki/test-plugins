# Containers and Virtual Machines

## Nspawn ownership and cgroup migrations

### Nspawn defaults to unified cgroups for guests without systemd (257)

When nspawn finds no systemd installation in the guest root, it mounts the unified cgroup hierarchy by default. Set `SYSTEMD_NSPAWN_UNIFIED_HIERARCHY=0` in nspawn's environment to override that choice.

### Nspawn ownership defaults to auto for mapped users (2026-09-systemd-systemd-release-notes)

In `.nspawn` files, `PrivateUsers=pick` and `PrivateUsers=managed` now default to `PrivateUsersOwnership=auto`. Set `PrivateUsersOwnership=chown` or `PrivateUsersOwnership=off` explicitly to retain the previous respective behavior.

## Guest user mappings and namespace brokers

### Nspawn bind mounts can map directory owners (256-release-notes)

Use `systemd-nspawn -D ./rootfs --bind=/srv/data:/data:owneridmap` to map the owner of the host source directory to the owner of the target directory inside the container.

### Unprivileged nspawn can boot directory trees (258)

The tree must be owned by the foreign UID/GID range and its parent directory by the invoking user so that mountfsd can provide an ID-mapped mount. Use `systemd-nspawn --private-users=managed` to request a namespace from nsresourced even when running as root.

### Nested containers can use namespace and mount brokers (260)

Use nspawn's `--private-users-delegate=` option to make the nsresourced and mountfsd Varlink sockets available inside a container. Nsresourced can delegate additional UID/GID blocks in multiples of 65,536 for nested namespaces.

### Brokered namespaces can access inodes outside their ID range (260-release-notes)

Nsresourced no longer restricts access to inodes solely because their owning UID or GID is outside the namespace's transient range. Ordinary filesystem permissions still apply.

### Namespace broker mapping modes (260-release-notes)

Nsresourced can map just the client's UID, including when that mapping is combined with additional delegated blocks. When delegating transient IDs, it can also identity-map the foreign UID/GID range.

## Guest network namespaces and TAP devices

### Nspawn settings can select a network namespace (259)

Put `NamespacePath=/run/netns/demo` under `[Network]` in the container's `.nspawn` file to start it inside that existing network namespace.

### Nspawn initializes ping permissions in new namespaces (2026-09-systemd-systemd-release-notes)

When nspawn creates both the user and network namespaces, it sets `net.ipv4.ping_group_range` from the mapped GID range so mapped users can create ICMP echo sockets. An externally supplied network namespace keeps its existing settings.

### Unprivileged VMs can acquire a TAP interface (258-release-notes)

`systemd-vmspawn` can obtain a TAP device from `systemd-nsresourced` when launched without root. The matching `.link` and `.network` files let networkd configure routing and masquerading for the device.

## Guest accounts and OCI resource settings

### VMs can bind host user accounts (259)

Vmspawn accepts `--bind-user=` and `--bind-user-shell=` to make a host account available in the guest. Both vmspawn and nspawn accept `--bind-user-group=wheel` to add a bound account to the guest's `wheel` group.

### OCI memory swappiness in nspawn (258.10-261.2)

Use the OCI field `linux.resources.memory.swappiness` when specifying a memory swappiness value for a `systemd-nspawn` container.

## Image stores and VM launch options

### Unprivileged guests have a per-user image store (258)

Nspawn and vmspawn look in `~/.local/state/machines/` when run unprivileged. Use `systemd-dissect --discover --user` to list user images, adding `--all` to include directory trees.

### Hidden machine images default to read-only (259)

Machined exposes disk images with names beginning with a dot as read-only by default. Keep writes in a separate writable copy when using a hidden image as a download cache.

### Machinectl can start an image as a VM (256)

`machinectl --runner=vmspawn start demo` selects the VM runner for the named image. A VM launched directly with `systemd-vmspawn` can register with machined via `--register=`.

### Vmspawn boots QCOW2 images (260)

Run `systemd-vmspawn --image=guest.qcow2 --image-format=qcow2` to boot a QCOW2 image. An `--extra-drive=` argument can also include the format as a colon-separated field.

### Vmspawn can discard guest changes (260-release-notes)

Run `systemd-vmspawn --image=guest.raw --ephemeral` to boot a disposable instance whose disk changes are discarded on exit.

### VM disks expose their backing filenames as serials (259)

Vmspawn sets each file-backed block device's serial from its backing filename. Use the resulting `/dev/disk/by-id/` links inside the guest to identify disks independently of device enumeration order.

### Vmspawn GUI guests get a QEMU guest-agent channel (259-release-notes)

Start vmspawn with `--console=gui` to expose the `org.qemu.guest_agent.0` channel to the guest's QEMU guest agent.

### Vmspawn enables RSA-4096 in supported virtual TPMs (259-release-notes)

Vmspawn enables RSA-4096 in the guest's virtual TPM when the host's `swtpm` supports it.

### Vmspawn supports TDX confidential guests (2026-09-systemd-systemd-release-notes)

Vmspawn's `--coco=` also supports TDX. To use Secure Boot in a confidential VM, pass `--secure-boot=yes` with firmware that has pre-enrolled keys, since the guest firmware lacks writable NVRAM for enrollment.

## Machine registration and per-user daemons

### Machine management and image imports can use per-user daemons (259)

Use `machinectl --user` or `importctl --user` for the calling user's daemon and `--system` for the system daemon. Vmspawn and nspawn register with both machined instances when permissions allow, and SSH vsock name lookup checks both instances.

### Vmspawn can select a machined instance (260-release-notes)

Pass `--user` to `systemd-vmspawn` to register the VM with the calling user's machined instance. Pass `--system` to select the system instance.

### Machine registration has its own Polkit action (258-release-notes)

Use `org.freedesktop.machine1.register-machine` in Polkit rules authorizing registration. Rules scoped to `org.freedesktop.machine1.create-machine` need a separate registration grant if they previously covered both operations.

### Machined registration can identify leaders by pidfd (259)

D-Bus callers can use `RegisterMachineEx()` and `CreateMachineEx()` to identify a leader process by pidfd.

### Machined registration input (258.10-261.2)

Omit `supervisor` from calls to machined's Varlink `Register()` method. The method dropped that input field.

### Numeric UIDs for machine shells (258.10-261.2)

Machined's D-Bus shell-opening API accepts a numeric UID in the user argument.

## Guest lifecycle and journal notifications

### Guest PID 1 reports lifecycle events (256)

A supervising VM or container manager can watch for `X_SYSTEMD_UNIT_ACTIVE=ssh-access.target` to know when to attempt SSH and `X_SYSTEMD_SIGNALS_LEVEL=2` to know when PID 1 has installed its signal handlers. Boot notifications also carry `X_SYSTEMD_HOSTNAME=` and `X_SYSTEMD_MACHINE_ID=`. Shutdown notifications include `X_SYSTEMD_SHUTDOWN=` and, when supplied, `X_SYSTEMD_REBOOT_PARAMETER=`.

### Guest journal forwarding over vsock (256-release-notes)

Use `systemd-vmspawn --forward-journal=` to deliver the guest's journal entries to the host over vsock, including when the guest has no IP networking.

## SSH, vsock, and file transfer

### SSH can be socket-activated without guest networking (256)

With `sshd` installed, `systemd-ssh-generator` listens on vsock port 22 in supporting VMs and on `/run/host/unix-export/ssh` in containers that provide that directory. With the systemd SSH proxy configured, `ssh vsock/4711` connects to VM CID 4711. Additional listeners come from `systemd.ssh_listen=` or the `ssh.listen` credential, and generated `sshd@.service` units require the distribution's SSH privilege separation directory to exist.

### Local SSH over a UNIX socket (256-release-notes)

With the systemd SSH proxy configured, `ssh unix/run/ssh-unix-local/socket` connects to the local SSH listener at `/run/ssh-unix-local/socket`. The shipped sshd configuration drop-in can also authorize keys obtained through `userdbctl`, including keys in homed records.

### SSH can find a registered VM by name (257)

With the systemd SSH proxy configured, `ssh machine/demo` connects over vsock to the local VM registered as `demo` with systemd-machined.

### SSH over vsock works with UNIX-socket multiplexers (257-release-notes)

`systemd-ssh-proxy` can reach Cloud Hypervisor and Firecracker guests through the host-side AF_UNIX socket implementing VSOCK MUX. The guest can keep using its vsock SSH listener.

### Transient SSH keys for virtual machines (256-release-notes)

Use `systemd-vmspawn --pass-ssh-key=yes` to provision a transient SSH key for guest access. Select the key algorithm with `--ssh-key-type=`.

### Vsock addresses work with scp and rsync (258)

Use the percent form with the systemd SSH proxy to avoid the slash in the older SSH address syntax.

```sh
scp report.txt vsock%4711:
```
