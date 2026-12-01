# Machines and platforms

Attributions identify the source batch; explicit patch-release and design qualifiers in the guidance apply.

## Provider selection and lifecycle

### Providers and discovery

(5.2.0)

The `libkrun` provider can expose GPUs to a Podman machine on macOS. The default macOS provider is `applehv`.

(5.3.0)

Run `podman machine list --all-providers` to list machines across virtualization providers.

(6.0.0)

Existing machines can be managed across all installed providers, and `podman machine list` now lists them together. Remove `--all-providers` from scripts. The configured provider applies to new VMs, `podman machine init --provider=applehv NAME` can override it, and macOS now defaults to `libkrun`.

### Machine reset scope (5.2.0)

`podman machine reset` removes Podman VMs across all providers available on the host. On Windows this includes both Hyper-V and WSL machines.

### Default connection on machine start (6.0.0)

`podman machine start` and `podman machine init --now` prompt to switch the default connection if the started VM uses a different connection. Pass `--update-connection=true` to switch automatically or `--update-connection=false` to keep the current default without a prompt.

### Machine volume driver deprecation (5.2.0)

The `--volume-driver` option to `podman machine init` is deprecated.

### Guest OS updates

(6.0.0)

Run `podman machine os update` to update the guest OS on providers other than WSL. `podman machine os apply` now accepts any image transport supported by `bootc switch`.

(6.0.1)

Podman 6.0.1 fixes the guest OS upgrade operation for Podman machines.

## Provisioning, mounts, and host trust

### Machine provisioning and SSH (5.3.0)

Podman 5.3.1 restores creation of usable VMs with `podman machine init --ignition-path FILE`. It also fixes connection failures with certain SSH configurations.

### Ansible provisioning on machine initialization (5.4.0)

Run `podman machine init --playbook ./setup.yml` to run an Ansible playbook inside the new VM on its first boot.

### Linux host mounts

(5.2.0)

Podman machines on Linux use VirtioFS for host filesystem mounts and require `virtiofsd` on the host. Existing 9p mounts switch automatically when the machine restarts or is recreated.

(6.0.0)

Linux `podman machine` now mounts host volumes through systemd. Recreate existing Linux VMs to restore their host mounts after upgrading.

### Machine mounts over /tmp (5.5.0)

`podman machine init` rejects a host volume mounted over the VM's `/tmp` directory. Choose a different guest mount path.

### Machine configuration and CA trust (6.0.0)

New VMs mount the host user's container configuration directory at `/etc/containers` inside the guest, so edit the host files to configure the VM. Set `--import-native-ca` on `podman machine init` or `podman machine set` to import the host's trusted CAs at each boot on Linux, macOS, and Windows.

### Machine image TLS verification

(5.5.0)

Podman 5.5.2 validates TLS certificates by default when pulling VM images for `podman machine`, addressing CVE-2025-6032.

(5.7.0)

Use `podman machine init --tls-verify=false` to permit pulling a machine image from a registry with an untrusted TLS certificate.

## macOS providers and virtualization

### Intel macOS support (5.4.0)

Intel Mac binaries and machine images remain available with best-effort bug fixes. The `libkrun` machine provider requires an Arm Mac.

### macOS libkrun memory limit (5.3.0)

The `libkrun` provider in 5.3.0 is unusable on macOS hosts with 64 GB of RAM or more.

### Machine swap and virtualization defaults (5.6.0)

Run `podman machine init --swap 2048` to enable 2048 MB of swap in the new VM. Rosetta is disabled by default. With `libkrun` on an M3 or newer Mac running macOS 15 or later, nested virtualization is enabled by default.

### macOS libkrun VM stability in 5.8.5 (5.8.0)

Podman 5.8.5 fixes unintended shutdowns of macOS libkrun machines caused by host port scanners.

### Interrupted machine startup on macOS [^october-notes]

Podman 5.8.9 fixes an issue where a signal interrupting `podman machine start` could leave the VM in an inconsistent state.

## Windows installation and virtualization

### Installer prerequisites

(5.3.0)

The Windows installer offers WSLv2 or Hyper-V, and 5.3.0 can install WSLv2 even when Hyper-V is configured. Podman 5.3.1 corrects this for upgrades of existing Hyper-V installations.

(5.5.0)

Install WSLv2 or Hyper-V separately on Windows before using that machine provider. The Podman installer no longer installs either component.

### Windows MSI transition (5.7.0)

The new MSI supports per-user installation without administrator privileges and machine-wide installation. Uninstall the existing Podman package before switching to the MSI, which preserves containers, images, machines, and other Podman data.

### Windows installer PATH (5.8.6-6.1.0)

The Podman 6.0.2 Windows installer updates `PATH` for all users when you choose the all-users installation.

### Hyper-V permissions and WSL compatibility (6.0.0)

Administrators can prepare a Windows host with `podman system hyperv-prep`. Users can start and stop newly created Hyper-V VMs without elevation, while creating them still requires administrator access. Podman 6.0.1 fixes Hyper-V initialization on hosts without WSL and WSL initialization for Hyper-V admins when Hyper-V is disabled.

### Hyper-V image initialization security in 5.8.2 (5.8.0)

Podman 5.8.2 fixes CVE-2026-33414, a host command-injection vulnerability in `podman machine init --image` on Windows with Hyper-V.

## WSL networking and guest behavior

### WSL machine image and executable selection (5.6.0)

New WSLv2 machines pull their images as OCI artifacts from `quay.io/podman/machine-os`. Podman prefers `C:\Program Files\Windows Subsystem for Linux\wsl.exe` over the WindowsApps copy.

### Windows machine API access (5.3.0)

A Windows Podman machine exposes a Unix socket on the host filesystem that forwards API requests into the VM.

### Rootless and rootful workloads on WSL (6.0.0)

WSL VMs can run nested rootless Podman containers. Podman 6.0.1 restores startup of rootful WSL VMs.

### Windows host port forwarding from WSL (5.8.6-6.1.0)

Enable `force_port_listen` in the WSL guest's `containers.conf` to support forwarding published ports from the Windows host. New WSL VMs created by `podman machine` enable it automatically.

### WSL 3 compatibility [^october-notes]

Podman 5.8.9 and 6.1.4 restore Podman operation under WSL 3.

### Native systemd on WSL [^november-notes]

The WSL machine provider in 6.2.0 uses native systemd for new machines and still supports existing machines with the older systemd setup. Use WSL 2.5.1 or later, with 2.7.5 or later recommended for nftables networking.

## Host and remote-client compatibility

### Remote clients on Linux cgroups v1 (5.8.6-6.1.0)

The Podman 6.0.2 remote client can connect to a Podman service from a Linux client host using cgroups v1.

### gvproxy security update [^october-notes]

Podman 5.8.9 and 6.1.4 include gvproxy 0.9.0, which resolves CVE-2026-107935.

[^october-notes]: Source batch: 2026-10-podman-container-tools-podman-release-notes.

[^november-notes]: Source batch: 2026-11-podman-container-tools-podman-release-notes.
