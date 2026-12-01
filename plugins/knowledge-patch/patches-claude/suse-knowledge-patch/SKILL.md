---
name: suse-knowledge-patch
description: SUSE / openSUSE
version: null
license: MIT
metadata:
  author: Nevaberry
---


# SUSE / openSUSE Compatibility Guidance

Load this skill when installing, migrating, administering, or packaging workloads
for SUSE Linux Enterprise or openSUSE Leap. Use the topic references for the
product-specific requirements, commands, support boundaries, and migration details.

## Reference index

| Reference | Topics |
| --- | --- |
| [Installation and migration](references/installation-migration.md) | Upgrade paths, Agama, registration, media, firmware, support windows |
| [Administration and desktop](references/administration-desktop.md) | Cockpit, systemd, accounts, desktop sessions, automation, Slurm |
| [Packages and runtimes](references/packages-runtimes.md) | Repositories, package removals, language runtimes, compilers, databases |
| [Networking and services](references/networking-services.md) | NetworkManager, firewalls, routing, DNS, NFS, mail, transport changes |
| [Security and identity](references/security-identity.md) | SELinux, AppArmor, SSH, PAM, SSSD, signing, OpenSSL, FIPS |
| [Storage and filesystems](references/storage-filesystems.md) | Transactional updates, Immutable Mode, mounts, encryption, filesystem support |
| [Kernel and hardware](references/kernel-hardware.md) | Cgroups, CPU limits, Kdump, BPF, tuning, live patching, graphics |
| [Architecture-specific platforms](references/platforms.md) | Arm, POWER, s390x, Raspberry Pi, hardware requirements, cryptographic tools |
| [Virtualization and containers](references/virtualization-containers.md) | KVM, libvirt, QEMU, confidential guests, container images, High Availability |

## Migration constraints and removed interfaces

- SLES 16.0 accepts only SLE 15 SP7 as a migration source and has limited
  migration coverage. Broader coverage and additional source releases are
  placed in 16.1 by the migration guide.
- Run `run_migration` on the source host for the Distribution Migration System.
  It reboots into a live image and upgrades over the network with Zypper.
  It returns to the original system state if preparation fails before package
  migration starts.
- For SLES 15 SP6, patch the source with `zypper patch` or YaST Online Update
  and reach SP5 first unless an LTSS contract covers skipping service packs.
- The `opensuse-migration-tool` supports Leap 15 to Leap 16 upgrades and
  migration to SLES, Slowroll, or Tumbleweed. Slowroll and Tumbleweed are options
  for x86 systems below Leap 16's `x86-64-v2` minimum.
- On Leap 15.6, install it with `zypper in opensuse-migration-tool`; older Leap
  release instructions direct users to its Git checkout.
- SLES 16 removes the Salt RPMs and WBEM support. Ansible and Multi-Linux
  Manager can manage SLES 16 hosts; Multi-Linux Manager uses Salt internally.

## Security defaults during upgrades

- SLES 16 removes AppArmor and defaults to enforcing SELinux. Review profiles
  flagged by migration and convert required policies. Configuring the system
  for SAP applications automatically sets SELinux to permissive mode.
- Leap 16.0 defaults to SELinux but permits switching to AppArmor after
  installation. Manual upgrades from Leap 15.6 retain AppArmor by default;
  the migration tool prompts after migration to keep it or switch to SELinux.
- Leap 16.0 enables `sshd` automatically only when a root SSH key is configured.
  Upgrades preserve the earlier SSH login behavior. The package
  `openssh-server-config-rootlogin` restores password-based root login where needed.
- On Leap 15.6, Cockpit disables password-based root login. To enable it, remove
  `root` from `/etc/cockpit/disallowed-users` and restart `cockpit.socket` with
  `systemctl restart cockpit.socket`.
- SLES 15 SP6 OpenSSH 9.6p1 follows `crypto-policies`, whose default rejects RSA
  keys under 2,048 bits. Inventory saved RSA host keys and verify and record valid
  replacements before upgrading.

## Administration and configuration changes

- On Leap 16.0, install the `cockpit` pattern after YaST's removal.
  `cockpit-packages` searches, installs, and removes packages;
  `cockpit-packagekit` can select individual packages to update.
- Leap 16.0 removes SysV `init.d` scripts and `rc<service>` commands. Use native
  systemd units and `systemctl`; cgroup v1 workloads must migrate to cgroup v2.
- Leap 16.0's packaged main systemd configuration files moved to `/usr`, where
  package-supplied drop-ins can override them. Use `/etc` drop-ins for local settings,
  such as `/etc/systemd/coredump.conf.d/`.
- For SLES 16 services using `/usr/etc`, put a complete override in `/etc` or
  augment defaults through the service's `/etc` drop-in directory. An empty
  `/etc/ssh/sshd_config` can shadow the packaged file and disrupt SSH access.
- On Leap 16.0, `USERGROUPS_ENAB` in `/usr/etc/login.defs` gives new accounts a
  username-matching primary group, including upgrades retaining the default login
  configuration. Add `users` membership explicitly where policy requires it.
- New SLES 16 installations include `sudo-policy-wheel-auth-self` and put the first
  user in `wheel`. For `sudo -i`, `kexec`, or Polkit, wheel members authenticate with
  their own password; other users are prompted for the root password.

## Networking migrations

- Leap 16.0 uses NetworkManager as its sole network configuration stack and
  systemd predictable interface names. Use `systemd.link` for custom names.
- `virt-bridge-setup` replaces YaST's automatic bridge creation for simple IPv4
  configurations. On Leap 16.0, run it locally just after installation, before
  networking customization; create VLAN or bond bridges manually.
- SLES 16.0 removes `teamd`; use NetworkManager bonding for link aggregation.
- SLES 16.0 applies `/etc/hostname` verbatim, including domain suffixes. Keep the
  unqualified hostname there and use DNS or `/etc/hosts` for the FQDN.
- SLES 15 SP7 removes `quagga` and `quagga-devel`; move those routing deployments
  to `frr` before migrating. Install `kea` to replace end-of-life `dhcpd`.

## Storage and runtime compatibility

- On Leap 16.0, an initial `mount -o ro` can make the underlying filesystem
  read-only and prevent later read-write mounts. Scope that first read-only mount
  to the VFS layer:

  ```sh
  mount -o ro=vfs /dev/sdb1 /mnt/readonly
  ```

- Leap 16.0 uses `tmpfs` for `/tmp`; its contents disappear at reboot. Put state
  needed after restart in a persistent location.
- Before upgrading to SLES 16, move ReiserFS, HFS Plus, and UFS volumes to a
  supported filesystem such as Btrfs, XFS, or ext4, and replace quota v1.
- SLES 16 removes 32-bit x86 and POWER libraries. Package Hub's
  `grub2-compat-ia32` supplies 32-bit x86 kernel system calls only; migrate workloads
  requiring the removed libraries to 64-bit builds.
- On Leap 16.0, install Steam through Flatpak, install `grub2-compat-ia32`, and
  reboot to enable 32-bit execution. SELinux users may also need
  `selinux-policy-targeted-gaming`.
- Leap 16.0's `libnsl-stub1` satisfies the old ABI dependency only for programs
  loading `libnsl.so.1` without using its functionality. Callers need an updated build.
- Leap 16.0 Dovecot 2.4 requires manual conversion of earlier configurations.

## Package and build selection

- Build Leap 16.0's kernel and external modules with GCC 13, matching the shipped
  kernel. Install `gcc13` and invoke `gcc-13` explicitly; the default compiler differs.
- SLES 15 SP6 defaults to OpenSSL 3.1.4 instead of 1.1.1. Select
  `libopenssl1_1-devel` for removal during upgrade to resolve the mutually exclusive
  development-package conflict left for the administrator.
- SLES 15 SP7 GA replaces `redis` and `redis7` with `valkey` 8.0.2. Update package
  dependencies and service provisioning to use Valkey.
- SP7 GA moves `docker` from 24 to 27; `docker-stable` provides the separate 24 series.
  It moves `freerdp` to 3.10.3; `freerdp2` provides 2.11.7 for 2.x clients.
- Leap 16.0's `/usr/bin/python3` points to Python 3.13 and may change in a later minor
  release. Leap 16.1 offers Python 3.14 alongside the default Python 3.13.

## Transactional updates and Immutable Mode

- Leap 15.6's Transactional Server role requires at least 12 GB and mounts the
  Btrfs root read-only. Use `transactional-update` for package changes and reboot
  to activate the snapshot. RPM `%post` scripts writing to `/var` or `/srv` are incompatible.

  ```sh
  transactional-update up
  transactional-update pkg in PACKAGE
  transactional-update pkg rm PACKAGE
  ```

- Boot the snapshot to keep and run `transactional-update rollback`, or pass the
  target snapshot ID. The role updates and reboots daily between 03:30 and 05:00
  by default; disable both with
  `systemctl disable --now transactional-update.timer rebootmgr.service`.
- For Leap 16.1, select **Immutable Mode** in Agama 24 on the regular installation
  image for a read-only root and snapshot-based `transactional-update` updates.
  It replaces standalone Leap Micro and shares Leap's lifecycle and maintenance.
- Migration from Leap Micro 6.2 to Leap 16.1 Immutable Mode through
  `opensuse-migration-tool` is experimental. Back up the system before migrating.
- SLES 16 requires standard package updates. Use SLE Micro for hosts requiring
  transactional updates.

## Agama provisioning

- On SLES 16, review and adjust AutoYaST profiles before use with Agama, or define
  JSON or Jsonnet profiles. Agama accepts repeated configuration imports and
  supports automated profile generation and validation.
- For SLES 16 netboot, replace `install=` with `inst.install_url=` for the
  installation source and `root=live:` for the installer ISO. In an s390x online
  `parmfile`, point `root=live:` at the ISO itself and remove `agama.install_url=`.
- The SLES 16 installer UI configures existing NetworkManager connections only.
  Create connections for unconfigured interfaces through the CLI or a profile.
- Pass `rd.ntp=ntp.example.org` to synchronize before Agama starts. Store persistent
  settings in the profile's `ntp` section, which also imports AutoYaST `ntp-client`.
- SLES 16's installer can set SSH public keys for every created account and report
  installation status over IPMI.

## Virtualization and support boundaries

- SLES 16.0 guests need x86-64-v2 or newer and may crash at boot with older QEMU
  CPU models. Use `-cpu host` on a host meeting that baseline.
- SLES 15 SP6 libvirt 10.0 defaults to modular daemons. To return to the monolithic
  setup, disable the individual daemons and enable `libvirtd`.
- SP7 removes split SEV firmware files `ovmf-x86_64-sev-code.bin` and
  `ovmf-x86_64-sev-vars.bin`; update pinned paths to `ovmf-x86_64-sev.bin`.
- Leap 16.0's kernel includes TDX support while its release notes still list QEMU
  and libvirt integration as pending. The SLES 16.0 virtualization stack includes
  both integrations for TDX confidential guests.
- SLE HA 16 ships Pacemaker 3 and Corosync 3 with individually packaged fence
  agents. Provision each required agent; read-write GFS2 is available only with SLE HA.
- SLES 16.0's filesystem-based HA solution for ENSA1 and ENSA2 central services
  is outside support. Its `mcphost` package is a technology preview with no default
  permissions; configure required permissions and a model connection before use.

## Inspection and diagnostics

- Install `lifecycle-data-openSUSE` and run `zypper lifecycle` on Leap 15.6 to find
  installed packages that are no longer maintained.
- On SLES 15 SP6, `zypper search-packages` searches even disabled modules and is
  available to RMT-registered clients.
- Use `osdiff` to compare source package versions in Leap 16.1, Leap 16.0, and
  Tumbleweed against upstream, filter changes since Leap 16.0, or export JSON or CSV.
- Kdump starts disabled on SLES 16.0. Enable and verify it where needed; configure
  `KDUMP_CRASHKERNEL` and `KDUMP_UPDATE_BOOTLOADER` in `/etc/sysconfig/kdump`.
- For Slurm 24.11, if using `slurmdbd`, upgrade and start it before dependent clusters,
  start the primary before the backup for database conversion, and rebuild all SPANK plugins.
  Use `slurmd -C` for autodetected GPUs and `slurmdbd -u` to check whether a restart
  will trigger database conversion.
