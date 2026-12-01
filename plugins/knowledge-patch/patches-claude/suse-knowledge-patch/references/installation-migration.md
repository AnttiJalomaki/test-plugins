# Installation, Migration, and Lifecycle

## Migration paths and execution

### Supported migration path

*SLES 16.0 (sles-16-migration).*

SLES 16.0 accepts only SLE 15 SP7 as a migration source and has limited migration coverage. The migration guide places broader coverage and additional source releases in 16.1. [Migration scope](https://documentation.suse.com/sles/16.0/html/SLE-differences-faq/index.html#migration-guide-sle16-migration)

### Distribution Migration System

*SLES 16.0 (sles-16-migration).*

Run `run_migration` on the source host to reboot into the live migration image and upgrade over the network with Zypper. The workflow mounts the installed system and configures networking and SSH before upgrading, and returns to the original system state if preparation fails before package migration starts.

### Supported service-pack upgrade path

*SLES 15 SP6 (sles-15-sp6-release-notes).*

Bring the source system to its latest patch level with `zypper patch` or YaST Online Update. Reach SP5 before upgrading to SP6 unless you have an LTSS contract that covers skipping service packs.

### HPC product and installer roles

*SLES 15 SP6 (sles-15-sp6-release-notes).*

SLES 15 SP6 is the sole migration target from SLE for HPC 15 SP3 through SP5 and carries forward enabled modules. Enable HPC, Development Tools, Server Applications, Web and Scripting, and Desktop Applications on SLES, then use Text Mode or Minimal System in place of the former HPC roles and select components such as `slurm` for management nodes, `slurm-node` for compute nodes, and `patterns-hpc-libraries` for login or compute nodes.

### Migration destinations

*Leap 16.0 (leap-16.0).*

The `opensuse-migration-tool` supports upgrading from Leap 15 to Leap 16 and migrating to SLES, Slowroll, or Tumbleweed. Slowroll and Tumbleweed are migration options for x86 systems below Leap 16's `x86-64-v2` minimum. [Migration tool](https://github.com/openSUSE/opensuse-migration-tool)

### Installing the migration tool on Leap 15.6

*Leap 16.0 (leap-16.0-guide).*

Install the tool on the source system with `zypper in opensuse-migration-tool`. For older Leap releases, the release notes direct users to run it from its Git checkout.

### Migration from Leap Micro 6.2

*Leap 16.1 (2026-11-suse-linux-opensuse-release-notes).*

The `opensuse-migration-tool` supports an experimental migration from Leap Micro 6.2 to Leap 16.1 in Immutable Mode. Back up the system before migrating. [Migration tool](https://github.com/openSUSE/opensuse-migration-tool)

## Media, registration, and recovery

### Agama installation media

*SLES 16.0 (sles-16-migration).*

Use the minimal image for network installation, the full image for complete repositories for all product variants, or the remote image for PXE deployments. The live installer uses dracut, systemd, and NetworkManager, with compatibility for selected `linuxrc` options.

### Installing without registration

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

Use the Full Installation Medium for a disconnected install and enable the required modules manually. To use the Online Installation Medium without registration, point `install=` at the product repository or full media tree and `instsys=` at the installer image under `/boot/ARCHITECTURE/root`.

### Installer self-update endpoint

*SLES 15 SP6 (sles-15-sp6-release-notes).*

Installation media now contact `installer-updates.suse.com` for self-updates. Update installer egress rules that only allow `updates.suse.com`.

### RMT for SLE 12 client migrations

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

Use Repository Mirroring Tool (RMT) to migrate managed SLE 12 clients to SLE 15. Subscription Management Tool (SMT) leaves all installation modules enabled on migrated clients, and RMT supports mirroring SLE 12 and 15 but cannot serve SLE 11 or earlier.

### RMT server placement

*SLES 16.0 (sles-16-migration).*

Register SLES 16.0 clients against Repository Mirroring Tool (RMT) running on SLE 15, which also serves as a supported installation source. The migration guide lists RMT server hosting on SLES 16 as planned for 16.1.

### Recovery shell from installation media

*SLES 16.0 (sles-16-migration).*

Boot the Agama image and open a terminal, or switch to another virtual console and log in as root. To boot directly to a text-mode recovery environment, append `3` to the installer kernel command line.

### Preconfigured Immutable Mode images

*Leap 16.1 (2026-11-suse-linux-opensuse-release-notes).*

The Leap download page's alternative downloads include a self-install image recommended for USB installation, preconfigured images for KVM/Xen, Hyper-V, VMware, Harvester, and cloud environments, and a fully encrypted raw disk image. [Leap downloads](https://get.opensuse.org/leap/)

## Installer profiles, networking, and automation

### Agama unattended profiles

*SLES 16.0 (sles-16-migration).*

Review and adjust existing AutoYaST profiles before using them with Agama, or define new profiles in JSON or Jsonnet. Agama accepts repeated configuration imports during an installation workflow.

### Agama profile automation

*SLES 16.0 (16.0-rev-2026-08-04).*

Agama supports automated generation and validation of installation profiles.

### Installer SSH public keys

*SLES 16.0 (16.0-rev-2026-08-04).*

The installer can set SSH public keys for every account created during installation.

### Installer status over IPMI

*SLES 16.0 (sles-16-release-notes).*

The installer can report installation status over IPMI for remote provisioning.

### New network connections in Agama

*SLES 16.0 (sles-16-release-notes).*

The installer UI can configure existing NetworkManager connections only. Create connections for unconfigured interfaces through the Agama CLI or an installer profile.

### Netboot parameters

*SLES 16.0 (sles-16-release-notes).*

Replace the SLE 15 `install=` argument with `inst.install_url=` for the installation source and `root=live:` for the installer ISO. In an s390x online-install `parmfile`, point `root=live:` at the ISO itself and remove the obsolete `agama.install_url=` entry.

```text
root=live:http://install.example.org/install/agama-online.iso
```

[Netboot compatibility](https://documentation.suse.com/sles/16.0/html/SLES-PXE-server/index.html#sles-pxe-server-backward-compatibility-with-sle-15) · [s390x online installation](https://documentation.suse.com/releasenotes/sles/16.0/index.html#bsc-1235858)

### Early-boot and installer NTP

*SLES 16.0 (16.0-rev-2026-08-04); SLES 16.0 (sles-16-release-notes).*

NTP configuration is supported during early boot and in the Agama installer.

Pass `rd.ntp=ntp.example.org` to synchronize the clock before Agama starts. Put persistent settings in the profile's `ntp` section, where Agama also imports the legacy AutoYaST `ntp-client` configuration.

## Installation storage, firmware, and graphics

### Partitioning on small installation disks

*Leap 15.6 (leap-15.6).*

The installer proposes a partition layout only when the available disk is larger than 12 GB. Use the guided partitioner to set the layout manually for smaller disks and VM images.

### Reusing LVM during installation

*SLES 15 SP6 (sles-15-sp6-release-notes).*

YaST's default storage proposal no longer tries to reuse existing LVM configurations. Select reuse explicitly when the volume groups need to be preserved. [YaST storage proposal](https://documentation.suse.com/sles/15-SP6/single-html/SLES-deployment/#yast-installer-reuse-lvm)

### Firmware for new installs and migrations

*SLES 16.0 (sles-16-migration).*

Fresh SLES 16.0 installations default to UEFI. Legacy BIOS support is deprecated and retained for migrating existing BIOS VMs, select public cloud instances, and upgrades from SLE 15.

### Boot loader and TPM-backed disk unlock

*SLES 16.0 (sles-16-migration).*

Target GRUB 2.12 for 16.0 boot configuration because this release does not use Boot Loader Specification entries or `systemd-boot`. For x86-64 disk unlock using PCRs, the migration guide specifies a TPM 2.1 or later chip. [Boot loader requirements](https://documentation.suse.com/sles/16.0/html/SLE-differences-faq/index.html#migration-boot-loaders)

### Installation graphics and automatic driver setup

*Leap 16.0 (leap-16.0-guide).*

GPUs supported by the open `nvidia` driver get that driver, its graphics repository, and userspace drivers automatically. If the installer fails with `nouveau`, boot with `rd.driver.blacklist=nouveau`. Use `nomodeset` for general graphics boot failures.

## Maintenance and workload portability

### Maintenance and release schedule

*Leap 16.0 (leap-16.0).*

Leap 16.0 receives 24 months of maintenance and security updates. The announced plan calls for annual minor releases through Leap 16.6 in 2031 and a successor in 2032, with Leap Micro following the same schedule.

### Enterprise support windows

*SLES 16.0 (sles-16-migration).*

SLES 16 minor releases are scheduled annually in November and generally receive 24 months of support with 12 months of overlap. The final minor release, 16.6, gets 48 months of general support, expected to end in November 2035. [Support windows](https://documentation.suse.com/sles/16.0/html/SLE-differences-faq/index.html#migration-changes-support)

### Extended support options

*SLES 16.0 (sles-16-migration).*

SLES for SAP applications 16 has two years of general support followed by three years of extended support. Long-Term Support and Extreme LTS options for the SLES 16 series extend coverage beyond 2040.

### SLES workload compatibility

*Leap 16.0 (leap-16.0).*

Leap 16 and SLES 16 share identical sources and binaries for their common base. You can develop and test workloads on Leap before deploying them on SLES.
