---
name: suse-knowledge-patch
description: SUSE / openSUSE
version: null
license: MIT
metadata:
  author: Nevaberry
---


# SUSE / openSUSE compatibility

Use this skill when installing, migrating, administering, or developing workloads
for SUSE Linux and openSUSE. Load the relevant topic reference for commands,
package names, support limits, and product-specific behavior.
Keep the named product and release attached to each recommendation.

## Topic index

| Reference | Topics |
| --- | --- |
| [Installation, Migration, and Lifecycle](references/installation-migration.md) | Upgrade paths, registration, media, Agama profiles, firmware, support windows |
| [Administration and Desktop](references/administration-desktop.md) | Transactional updates, Immutable Mode, Cockpit, systemd, desktop sessions, Steam |
| [Kernel and Hardware Behavior](references/kernel-hardware.md) | Kernel limits, cgroups, diagnostics, Kdump, graphics, module builds |
| [Networking and Network Services](references/networking-services.md) | NetworkManager, firewalls, routing, DNS, NFS, mail, time synchronization |
| [Packages, Repositories, and Runtimes](references/packages-runtimes.md) | Removed RPMs, repositories, language runtimes, databases, Slurm, previews |
| [Architecture-Specific Platforms](references/platforms.md) | POWER, s390x, Arm, Raspberry Pi, firmware and installer workarounds |
| [Security, Identity, and Cryptography](references/security-identity.md) | SELinux, AppArmor, login, PAM, SSSD, LDAP, signing keys, crypto policy |
| [Storage and Filesystems](references/storage-filesystems.md) | Mount semantics, filesystem support, LVM, encryption, RAID, storage clients |
| [Virtualization, Containers, and High Availability](references/virtualization-containers.md) | Hypervisors, virtual networks, confidential guests, container images, KubeVirt, HA |

## Migration boundaries and removed components

SLES 16.0 accepts only SLE 15 SP7 as a migration source and has limited migration
coverage. Run `run_migration` on the source host for the live-image network upgrade.
The workflow returns to the original system state if preparation fails before
package migration starts.

For SP6, patch the source with `zypper patch` or YaST Online Update and reach SP5
before upgrading unless an LTSS contract covers skipping service packs.
On Leap 15.6, install the migration tool with `zypper in opensuse-migration-tool`.
It supports Leap 15 to Leap 16 and migration to SLES, Slowroll, or Tumbleweed.

Leap 16.0 removes SysV `init.d` scripts and `rc<service>` commands: use native
systemd units and `systemctl`. Workloads relying on cgroup v1 must migrate to v2.
Install the `cockpit` pattern for browser administration after YaST's removal.

SLES 16 removes Salt RPMs and WBEM support. Hosts can be managed with Ansible or
Multi-Linux Manager, which uses Salt internally. Replace WBEM-dependent integrations.
Remove SLE 15 module and separate pool/update channel assumptions from scripts:
SLES 16 uses separate repositories for each minor release.

## Security policy and login changes

Leap 16.0 defaults to SELinux but permits switching to AppArmor after installation.
Manual upgrades from Leap 15.6 retain AppArmor; the migration tool prompts afterward.
SLES 16 removes AppArmor and defaults to enforcing SELinux. Convert required policies
flagged by migration. Configuring SAP applications sets SELinux to permissive mode.

On new Leap 16.0 installations, `sshd` is enabled automatically only when a root SSH
key is configured. Upgrades keep previous SSH login behavior;
`openssh-server-config-rootlogin` restores password-based root login where needed.
In Leap 15.6 Cockpit, enable password-based root login by removing `root` from
`/etc/cockpit/disallowed-users` and running `systemctl restart cockpit.socket`.

New SLES 16 installations put the first user in `wheel` and install
`sudo-policy-wheel-auth-self`. For `sudo -i`, `kexec`, and Polkit, wheel members
authenticate with their own password; other users are prompted for the root password.

## Package and runtime migrations

On SP7 GA, move `python3-salt` installations to `python311-salt`, review jobs using
removed `salt-cloud`, and replace `redis`/`redis7` dependencies with Valkey.
The `docker` package moves to 27; `docker-stable` supplies the separately packaged 24 series.
On SP7, the listed Ceph client packages, including `ceph-common`, moved to the Legacy Module.

Leap 16.0 replaces `crun` with `runc` and removes `nscd`, `criu`, `ansible-9`, and
`ansible-core-2.16`. Its Dovecot 2.4 requires manual conversion of older configurations.
Programs using old `libnsl.so.1` functionality need updated builds; `libnsl-stub1`
only satisfies the ABI dependency for programs that load it without using it.

SLES 16 drops GTK2, Qt5, wxWidgets, and `compat-libpthread-nonshared`.
Migrate affected applications to a shipped toolkit such as GTK4 or Qt6 and remove
dependencies on the retired pthread RPM from build and provisioning manifests.

## Networking and storage changes

Leap 16.0 uses NetworkManager as its sole network configuration stack and systemd
predictable interface names. Use `systemd.link` files for custom naming.
SLES 16 removes `teamd`; use NetworkManager bonding for link aggregation.
SP7 removes Quagga: move installations of `quagga` and `quagga-devel` to `frr`.
Use `kea` to move DHCP service off the end-of-life `dhcpd` implementation on SP7.

On SLES 16.0, keep an unqualified hostname in `/etc/hostname` and use DNS or
`/etc/hosts` for the FQDN: the hostname file's contents are now applied verbatim.
Update scripts appending to `/etc/services` to create it if absent; its placeholder
is scheduled for removal.

On Leap 16.0, an initial `mount -o ro` can make the underlying filesystem read-only
and prevent later read-write mounts. Scope that first mount to the VFS layer:

```sh
mount -o ro=vfs /dev/sdb1 /mnt/readonly
```

Leap 16.0 uses `tmpfs` for `/tmp`; state needed after a reboot belongs in a persistent
location. Before SLES 16 migration, move ReiserFS, HFS Plus, and UFS volumes to a
supported filesystem such as Btrfs, XFS, or ext4, and replace quota v1.

## Installer and configuration automation

For SLES 16 netboot, replace `install=` with `inst.install_url=` for the installation
source and use `root=live:` for the installer ISO. In an s390x online-install
`parmfile`, point `root=live:` at the ISO itself and remove `agama.install_url=`.
The Leap s390x recipe is separately attributed in the platform reference.

For SLES 16, review and adjust AutoYaST profiles for Agama or define JSON/Jsonnet profiles.
Agama accepts repeated configuration imports and supports profile generation and
validation. Its UI configures existing NetworkManager connections only; create
connections for unconfigured interfaces through the CLI or an installer profile.

For SLES 16.0, use `rd.ntp=ntp.example.org` to synchronize before Agama starts;
persistent settings belong in the profile's `ntp` section. The installer can set SSH
public keys for every account created during installation.

Leap 16.0 systemd defaults moved to `/usr`; use `/etc` drop-ins for local settings.
For SLES 16 services using `/usr/etc`, use a complete `/etc` override or service
drop-ins. An empty `/etc/ssh/sshd_config` can shadow packaged defaults and disrupt SSH.

## Transactional updates and Immutable Mode

Leap 15.6's Transactional Server requires at least 12 GB and mounts Btrfs root
read-only. Use `transactional-update` for package changes and reboot to activate the
snapshot. RPMs whose `%post` scripts write to `/var` or `/srv` are incompatible.

```sh
transactional-update up
transactional-update pkg in PACKAGE
transactional-update pkg rm PACKAGE
```

Select **Immutable Mode** in Agama 24 on regular Leap 16.1 media for a read-only
root with snapshot-based updates. It replaces standalone Leap Micro and shares
Leap's lifecycle. Migration from Leap Micro 6.2 through `opensuse-migration-tool`
is experimental; back up first. SLES 16 requires standard package updates;
use SLE Micro for hosts that require transactional updates.

## Language and package selection

Leap 16.0's `/usr/bin/python3` selects Python 3.13 and may change in a later minor
release. Leap 16.1 offers Python 3.14 alongside the still-default Python 3.13.
SP7 Python 3.13 has an 18-month support window for workloads using `pip` packages.
For Leap 16.0 external kernel modules, install `gcc13` and invoke `gcc-13`
explicitly to match the shipped kernel's compiler.

SP7 GA's `postgresql` selects PostgreSQL 17; match pgvector to the server major.
Use the installed MariaDB package version to choose an SP7 upgrade path: GA shipped
11.4.5, while updated notes report 11.8 LTS.
Use `osdiff` to compare Leap 16.1, Leap 16.0, and Tumbleweed source-package versions
with upstream, filter changes since Leap 16.0, and export JSON or CSV.

## Virtual machines and image tooling

On Leap 16.0, `virt-bridge-setup` replaces YaST's automatic bridge creation for
simple IPv4 configurations. Run it locally just after installation, before network
customization; create bridges with VLANs or bonds manually.
For guests losing networking alongside Docker, use the libvirt backend and firewalld
recipe in the virtualization reference.

SLES 16.0 guests require x86-64-v2 or newer and may crash with an older QEMU CPU
model. Use `-cpu host` on a host meeting that baseline. A Cockpit direct-attached
SR-IOV virtual function can fail to obtain IPv4; configure it as `hostdev`.
UEFI guests can fail to start under KVM on SLES 16.0.

SP7 removes split SEV firmware images: update pinned paths to `ovmf-x86_64-sev.bin`.
The SLES 16.0 stack integrates TDX with QEMU and libvirt; the Leap guide describes
that integration as pending. The confidential-guest reference preserves these scopes.
Kiwi supports KubeVirt `containerdisk` images and places the disk at `/disk`.

## Hardware, diagnostics, and support limits

SLES 16 production support starts at POWER10 and z15; POWER9 and z14 can boot
outside the supported range. Leap 16.0's minimums are POWER10, Armv8.0-A, and z14.
SP6/SP7 POWER installation requires at least 2 GB RAM.

SLES 16.0 installs Kdump disabled; enable and verify it where crash dumps are needed.
SP7 changes `KDUMP_CPUS` from 1 to 32. SP7's `smc` driver can freeze the system,
and PMU features can give unreliable results on hybrid P-core/E-core processors.

SP7 supports `himmelblau` Device Authorization Grant; its experimental MFA flow is
outside support. SSSD 2.10 runs as root by default; running as `sssd` requires
filesystem POSIX capabilities. Keep root configuration on filesystems such as NFS.
SLES 16.0 FIPS mode is available, with certification still pending in the July 2026 notes.

## Slurm upgrade and automation checks

For Slurm 24.11, direct upgrades preserve jobs and state from 23.02, 23.11, and
24.05. Upgrade and start `slurmdbd` before dependent clusters; start its primary
before its backup for database conversion. Rebuild all SPANK plugins for 24.11.
Remove `srun --cpu-bind=rank` and `salloc --get-user-env` from scripts.

The v0.0.39 REST plug-ins are removed. v0.0.42 endpoints drop fields deprecated in
23.11: use `required_switches` for `minimum_switches` and `association` for
`assocation`. The packages reference covers submission, Lua, diagnostics, schemas,
and additional CLI changes.
