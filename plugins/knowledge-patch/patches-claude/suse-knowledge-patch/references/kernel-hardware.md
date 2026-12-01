# Kernel and Hardware Behavior

## Removed settings and kernel interfaces

### Obsolete SCSI block queue setting

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

Remove `scsi_mod.use_blk_mq` from inherited kernel command lines and modprobe configuration. SLES 15 SP4 removed the option, so the kernel always uses multiqueue block I/O and logs an unknown-parameter warning if it still sees the setting.

### Externally supported kernel modules

*SLES 15 SP6 (sles-15-sp6-release-notes).*

Loading an externally supported kernel module no longer sets a kernel taint flag for that support status. Taint checks alone cannot detect that such a module was loaded.

### BPF tool support boundaries

*SLES 15 SP6 (sles-15-sp6-release-notes).*

Use libbpf and bpftool from the same product as each other and the running kernel. Match bcc/libbcc and bpftrace to the kernel product too, and use matching `kernel-*-devel` headers to access kernel types, with built-in kernel BTF also supported for bpftrace.

### Cgroup hierarchy default

*SLES 15 SP6 (sles-15-sp6-release-notes).*

SP6 boots with the unified cgroup v2 hierarchy and supports selecting hybrid mode at boot for workloads that still need v1 controllers. Reading `/proc/cgroups` or using legacy attributes such as `freezer.state` and `memory.swappiness` produces deprecation messages. [Hybrid hierarchy setup](https://documentation.suse.com/sles/15-SP6/html/SLES-all/cha-tuning-cgroups.html#sec-cgroups-hybrid-hierarchy)

### Cgroup v2 CPU load balancing

*SLES 15 SP7 (sles-15-sp7-release-notes).*

The SP7 kernel backports cgroup v2 CPU load balancing to its 6.4 kernel.

### Real-time group scheduling at boot

*SLES 15 SP7 (sles-15-sp7-release-notes).*

Use the `rt_group_sched` kernel command-line parameter to enable real-time group scheduling at boot with the SP7 kernel.

## Sizing, scheduling, and CPU tools

### Kernel sizing limits

*SLES 15 SP6 (sles-15-sp6-release-notes).*

The 6.4 kernel limits logical CPUs to 8,192 on x86-64, 512 on s390x, 2,048 on POWER, and 768 on AArch64. Certified RAM limits are 64 TiB on x86-64 and POWER and 256 GiB on s390x, with no certified AArch64 RAM limit listed in the notes.

### POWER logical CPU limit

*SLES 15 SP7 (sles-15-sp7-release-notes).*

SP7 raises the POWER kernel limit from 2,048 to 8,192 logical CPUs.

### PMU profiling on hybrid x86 CPUs

*SLES 15 SP7 (sles-15-sp7-release-notes).*

PMU features can give unreliable results on hybrid processors with P-cores and E-cores under the SP7 kernel. Full support for these processors requires changes introduced in Linux 6.9.

### Shared Memory Communications freeze

*SLES 15 SP7 (sles-15-sp7-release-notes).*

Using the `smc` driver in SP7 can freeze the system.

### hwloc CPU-set formats

*SLES 15 SP7 (sles-15-sp7-release-notes).*

In hwloc 2.11.2, `--cpuset-output-format` supersedes `--taskset` and can encode a CPU set for the systemd D-Bus `AllowedCPUs` property. Use `--cpuset-input-format list` to read a CPU list, and account for `--best-memattr` returning multiple nodes in scripts.

```sh
hwloc-calc --cpuset-output-format systemd-dbus-api core:0
```

### EPYC frequency scaling default

*SLES 16.0 (sles-16-release-notes).*

EPYC Turin and later processors default to the AMD P-State driver. The driver exposes Energy Performance Preference controls.

### POWER userspace address limit

*SLES 16.0 (sles-16-release-notes).*

On POWER, userspace defaults to a 128 TiB address-space limit and can explicitly request mappings up to 4 PiB.

### 32-bit kernel ABI switches

*SLES 16.0 (sles-16-release-notes).*

The arm64 kernel leaves 32-bit system calls enabled by default. On x86-64 the `ia32_emulation` boot parameter can enable them, and the other architectures provide no enable switch.

### Lightweight guard regions

*SLES 16.0 (sles-16-release-notes).*

The shipped kernel supports `madvise(addr, len, MADV_GUARD_INSTALL)` to install a guard region within a mapped address range. [madvise reference](https://manpages.opensuse.org/Leap-16.0/man-pages/madvise.2.en.html#MADV_GUARD_INSTALL)

### Year 2038 readiness

*Leap 16.0 (leap-16.0).*

Leap 16.0 is Year 2038 safe and supports system dates beyond the January 2038 cutoff.

## Crash dumps and diagnostics

### Kdump output directory names

*SLES 15 SP6 (sles-15-sp6-release-notes).*

Kdump directories use `YYYY-MM-DD-HH-MN` in SP6. Update collectors and retention scripts that look for a colon between the hour and minute.

### Kdump CPU default

*SLES 15 SP7 (sles-15-sp7-release-notes).*

`KDUMP_CPUS` now defaults to 32 instead of 1, so a deployment that relies on the old single-CPU behavior needs an explicit setting.

### Kdump default and configuration without YaST

*SLES 16.0 (sles-16-release-notes); SLES 16.0 (sles-16-migration).*

Kdump starts disabled on SLES 16.0. Enable and verify it on hosts that need crash dumps.

Set `KDUMP_CRASHKERNEL` and `KDUMP_UPDATE_BOOTLOADER` in `/etc/sysconfig/kdump`. Use `kdumptool` to check the running kernel's reservation, update the boot loader configuration, or remove the `crashkernel` settings to disable Kdump.

### POWER crash-kernel CPU limits

*SLES 15 SP6 (sles-15-sp6-release-notes).*

Use `nr_cpus=` in custom kdump kernel arguments on POWER. The SP6 kdump package already uses it in place of `maxcpus=`.

### Monitoring sysctl changes

*SLES 15 SP6 (sles-15-sp6-release-notes).*

Install `sysctl-logger` to track changes to sysctl values using BPF.

### Effective limits in systemd

*SLES 15 SP6 (sles-15-sp6-release-notes).*

Use `EffectiveMemoryMax`, `EffectiveMemoryHigh`, and `EffectiveTasksMax` when inspecting the limits in effect for a session.

## System tuning and live patching

### Default tuning daemon and kernel hardening

*SLES 16.0 (sles-16-release-notes); SLES 16.0 (16.0-rev-2026-08-04).*

The `tuned` package is installed by default on SLES 16.0 and can apply system tuning dynamically.

A `tuned` profile centralizes activation of kernel hardening settings.

### SAP tuning migration

*Leap 16.0 (leap-16.0-guide).*

`saptune` replaces `sapconf` and applies base tuning when no SAP Notes or Solutions are already selected.

### Userspace live patching

*Leap 16.0 (leap-16.0-guide).*

`libpulp` can live-patch `glibc` and `openssl` binaries on x86-64 and ppc64le.

## Graphics drivers

### Turing and Ampere graphics drivers

*Leap 15.6 (leap-15.6).*

`nouveau` is disabled by default on Turing and Ampere GPUs. For the recommended openGPU driver, install `nvidia-open-driver-G06-signed-kmp-default` and `kernel-firmware-nvidia-gsp-G06`, then uncomment this line in `/etc/modprobe.d/50-nvidia-default.conf`.

```conf
options nvidia NVreg_OpenRmEnableUnsupportedGpus=1
```

To use `nouveau`, leave the openGPU kernel module package uninstalled and add `nouveau.force_probe=1` to the kernel boot parameters.
