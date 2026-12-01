# Machines and platforms

Source-batch labels attribute the guidance below; explicit patch versions in the text retain their specific scope.

## Provider selection and reset scope

### Provider defaults and discovery

*Source batch: 5.2.0.*

The `libkrun` provider can expose GPUs to a Podman machine on macOS. The default macOS provider is `applehv`.

*Source batch: 5.3.0.*

Run `podman machine list --all-providers` to list machines across virtualization providers.

*Source batch: 6.0.0.*

Existing machines can be managed across all installed providers, and `podman machine list` now lists them together. Remove `--all-providers` from scripts. The configured provider applies to new VMs, `podman machine init --provider=applehv NAME` can override it, and macOS now defaults to `libkrun`.

### Machine reset scope

*Source batch: 5.2.0.*

`podman machine reset` removes Podman VMs across all providers available on the host. On Windows this includes both Hyper-V and WSL machines.

### Machine volume driver deprecation

*Source batch: 5.2.0.*

The `--volume-driver` option to `podman machine init` is deprecated.

## Host mounts and guest configuration

### Linux host mounts

*Source batch: 5.2.0.*

Podman machines on Linux use VirtioFS for host filesystem mounts and require `virtiofsd` on the host. Existing 9p mounts switch automatically when the machine restarts or is recreated.

*Source batch: 6.0.0.*

Linux `podman machine` now mounts host volumes through systemd. Recreate existing Linux VMs to restore their host mounts after upgrading.

### Machine mounts over /tmp

*Source batch: 5.5.0.*

`podman machine init` rejects a host volume mounted over the VM's `/tmp` directory. Choose a different guest mount path.

### Machine configuration and CA trust

*Source batch: 6.0.0.*

New VMs mount the host user's container configuration directory at `/etc/containers` inside the guest, so edit the host files to configure the VM. Set `--import-native-ca` on `podman machine init` or `podman machine set` to import the host's trusted CAs at each boot on Linux, macOS, and Windows.

## Provisioning, connections, and guest OS updates

### Machine provisioning and SSH

*Source batch: 5.3.0.*

Podman 5.3.1 restores creation of usable VMs with `podman machine init --ignition-path FILE`. It also fixes connection failures with certain SSH configurations.

### Ansible provisioning on machine initialization

*Source batch: 5.4.0.*

Run `podman machine init --playbook ./setup.yml` to run an Ansible playbook inside the new VM on its first boot.

### Default connection on machine start

*Source batch: 6.0.0.*

`podman machine start` and `podman machine init --now` prompt to switch the default connection if the started VM uses a different connection. Pass `--update-connection=true` to switch automatically or `--update-connection=false` to keep the current default without a prompt.

### Guest OS updates

*Source batch: 6.0.0.*

Run `podman machine os update` to update the guest OS on providers other than WSL. `podman machine os apply` now accepts any image transport supported by `bootc switch`.

*Source batch: 6.0.1.*

Podman 6.0.1 fixes the guest OS upgrade operation for Podman machines.

### TLS verification for machine image pulls

*Source batch: 5.5.0.*

Podman 5.5.2 validates TLS certificates by default when pulling VM images for `podman machine`, addressing CVE-2025-6032.

### TLS verification on machine initialization

*Source batch: 5.7.0.*

Use `podman machine init --tls-verify=false` to permit pulling a machine image from a registry with an untrusted TLS certificate.

## macOS hardware and VM behavior

### Intel macOS support

*Source batch: 5.4.0.*

Intel Mac binaries and machine images remain available with best-effort bug fixes. The `libkrun` machine provider requires an Arm Mac.

### macOS libkrun memory limit

*Source batch: 5.3.0.*

The `libkrun` provider in 5.3.0 is unusable on macOS hosts with 64 GB of RAM or more.

### Machine swap and virtualization defaults

*Source batch: 5.6.0.*

Run `podman machine init --swap 2048` to enable 2048 MB of swap in the new VM. Rosetta is disabled by default. With `libkrun` on an M3 or newer Mac running macOS 15 or later, nested virtualization is enabled by default.

### macOS libkrun VM stability in 5.8.5

*Source batch: 5.8.0.*

Podman 5.8.5 fixes unintended shutdowns of macOS libkrun machines caused by host port scanners.

### Interrupted machine startup on macOS

*Source batch: 2026-10-podman-container-tools-podman-release-notes.*

Podman 5.8.9 fixes an issue where a signal interrupting `podman machine start` could leave the VM in an inconsistent state.

## Windows installation and provider permissions

### Windows virtualization prerequisites

*Source batch: 5.3.0.*

The Windows installer offers WSLv2 or Hyper-V, and 5.3.0 can install WSLv2 even when Hyper-V is configured. Podman 5.3.1 corrects this for upgrades of existing Hyper-V installations.

*Source batch: 5.5.0.*

Install WSLv2 or Hyper-V separately on Windows before using that machine provider. The Podman installer no longer installs either component.

### Windows MSI transition

*Source batch: 5.7.0.*

The new MSI supports per-user installation without administrator privileges and machine-wide installation. Uninstall the existing Podman package before switching to the MSI, which preserves containers, images, machines, and other Podman data.

### Windows installer PATH

*Source batch: 5.8.6-6.1.0.*

The Podman 6.0.2 Windows installer updates `PATH` for all users when you choose the all-users installation.

### Hyper-V permissions and WSL compatibility

*Source batch: 6.0.0.*

Administrators can prepare a Windows host with `podman system hyperv-prep`. Users can start and stop newly created Hyper-V VMs without elevation, while creating them still requires administrator access. Podman 6.0.1 fixes Hyper-V initialization on hosts without WSL and WSL initialization for Hyper-V admins when Hyper-V is disabled.

## WSL workloads, networking, and systemd

### WSL machine image and executable selection

*Source batch: 5.6.0.*

New WSLv2 machines pull their images as OCI artifacts from `quay.io/podman/machine-os`. Podman prefers `C:\Program Files\Windows Subsystem for Linux\wsl.exe` over the WindowsApps copy.

### Rootless and rootful workloads on WSL

*Source batch: 6.0.0.*

WSL VMs can run nested rootless Podman containers. Podman 6.0.1 restores startup of rootful WSL VMs.

### Windows host port forwarding from WSL

*Source batch: 5.8.6-6.1.0.*

Enable `force_port_listen` in the WSL guest's `containers.conf` to support forwarding published ports from the Windows host. New WSL VMs created by `podman machine` enable it automatically.

### WSL 3 compatibility

*Source batch: 2026-10-podman-container-tools-podman-release-notes.*

Podman 5.8.9 and 6.1.4 restore Podman operation under WSL 3.

### Native systemd on WSL

*Source batch: 2026-11-podman-container-tools-podman-release-notes.*

The WSL machine provider in 6.2.0 uses native systemd for new machines and still supports existing machines with the older systemd setup. Use WSL 2.5.1 or later, with 2.7.5 or later recommended for nftables networking.

## Host API access and proxy security

### Windows machine API access

*Source batch: 5.3.0.*

A Windows Podman machine exposes a Unix socket on the host filesystem that forwards API requests into the VM.

### gvproxy security update

*Source batch: 2026-10-podman-container-tools-podman-release-notes.*

Podman 5.8.9 and 6.1.4 include gvproxy 0.9.0, which resolves CVE-2026-107935.

### Hyper-V image initialization security in 5.8.2

*Source batch: 5.8.0.*

Podman 5.8.2 fixes CVE-2026-33414, a host command-injection vulnerability in `podman machine init --image` on Windows with Hyper-V.
