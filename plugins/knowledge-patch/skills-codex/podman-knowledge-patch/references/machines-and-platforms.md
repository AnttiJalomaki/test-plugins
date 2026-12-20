# Machines and platforms

## Host requirements and platform support

### Linux host requirements
Version boundary: Changed in 5.2.0

Podman requires Linux kernel 5.2 or newer for the kernel mount API. Ancestor directories of the storage root and runroot no longer need to be world-executable.

Source: <https://github.com/containers/podman/releases/tag/v5.2.0>

### Intel Mac support
Version boundary: Changed in 5.4.0

Intel Mac bug fixes are on a best-effort basis. Binaries and machine images continue to be produced, and maintainers continue to merge Intel macOS pull requests. The `libkrun` machine provider is selectable only on Arm systems.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Retired platforms and networking backends
Version boundary: Removed in 6.0.0

Podman drops support for Intel Macs, Windows 10, and cgroups v1. Use cgroups v2 on Linux and switch from iptables to nftables, CNI to Netavark, and `slirp4netns` to Pasta. The global `--network-cmd-path` option is also removed.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Remote client on Linux without cgroups v2
Version boundary: Changed in 6.0.2

The remote Podman client can run on Linux hosts without cgroups v2.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.2>

## Machine providers and provisioning

### macOS machine backend
Version boundary: Added in 5.2.0

Podman Machine on macOS supports `libkrun`, which allows GPUs to be mounted into the VM. The default backend is `applehv`.

Source: <https://github.com/containers/podman/releases/tag/v5.2.0>

### Machine reset scope
Version boundary: Changed in 5.2.0

`podman machine reset` resets all providers available on the operating system. On Windows, it removes machines from both Hyper-V and WSL.

Source: <https://github.com/containers/podman/releases/tag/v5.2.0>

### Machine volume driver option
Version boundary: Deprecated in 5.2.0

`podman machine init --volume-driver` is deprecated.

Source: <https://github.com/containers/podman/releases/tag/v5.2.0>

### macOS libkrun memory limit
Version boundary: unversioned, documented as of 2024-11-13

The 5.3.0 release notes report that the `libkrun` provider is unusable on macOS hosts with 64 GB of RAM or more.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Custom Ignition files for Podman Machine
Version boundary: Changed in 5.3.1

`podman machine init --ignition-path FILE` now creates the files the VM needs to start.

Source: <https://github.com/containers/podman/releases/tag/v5.3.1>

### Ansible provisioning on first boot
Version boundary: Added in 5.4.0

`podman machine init --playbook setup.yml` configures the new VM to run the Ansible playbook on its first boot.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Swap size for a new machine
Version boundary: Added in 5.6.0

`podman machine init --swap 2048 dev` enables swap in the new VM and sets its size to 2048 megabytes.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Rosetta default in Podman Machine
Version boundary: Changed in 5.6.0

Podman Machine disables Rosetta by default because of issues with newer Linux kernels.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Nested virtualization with libkrun
Version boundary: Changed in 5.6.0

Podman Machine enables nested virtualization by default for VMs using `libkrun` on M3 or newer hosts running macOS 15 or later.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Unexpected VM shutdowns with libkrun
Version boundary: Changed in 5.8.5

Podman Machine fixes unexpected shutdowns during host port scans for VMs that use the `libkrun` provider on macOS.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v5.8.5>

### Machine provider selection
Version boundary: Changed in 6.0.0

Machine commands can manage VMs across providers, and `podman machine list` drops `--all-providers`. The configured provider applies only to new VMs and can be overridden with `podman machine init --provider`. On macOS, the default is `libkrun`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Interrupted Podman Machine startup on macOS
Version boundary: Changed in 5.8.9

Podman Machine fixes a case where a signal interrupting `podman machine start` could leave the VM in an inconsistent state on macOS.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v5.8.9>

## Machine mounts, certificates, and connections

### Linux machine host mounts
Version boundary: Changed in 5.2.0

Podman Machine on Linux uses `virtiofs` for host filesystem mounts and requires `virtiofsd` on the host. Existing `9p` mounts switch to `virtiofs` at machine restart or recreation.

Source: <https://github.com/containers/podman/releases/tag/v5.2.0>

### Podman Machine mounts over /tmp
Version boundary: Changed in 5.5.0

Podman rejects a host mount over the VM's `/tmp` directory when creating a Podman Machine VM.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Machine mounts and host configuration
Version boundary: Changed in 6.0.0

Linux Podman Machine VMs now use systemd to mount host volumes. Existing Linux VMs with host volume mounts must be recreated to restore those mounts. Newly created machines mount the host user's container configuration directory, such as `~/.config/containers` on Linux, at `/etc/containers` inside the VM.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Machine CA trust
Version boundary: Added in 6.0.0

Pass `--import-native-ca` to `podman machine init` or `podman machine set` to import the host's trusted CA certificates each time the VM boots. This works on Windows, Linux, and macOS.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Default connection on machine start
Version boundary: Added in 6.0.0

`podman machine start` and `podman machine init --now` prompt to switch the default connection when the starting VM's connection differs from the current default. Set `--update-connection=true` or `--update-connection=false` to choose the behavior without a prompt.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

## Machine guest OS updates

### Machine guest OS management
Version boundary: Changed in 6.0.0

`podman machine os update` updates the guest OS and is unavailable for the WSL provider. `podman machine os apply` now uses `bootc switch` and accepts any image transport it supports.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Machine guest OS upgrades
Version boundary: Changed in 6.0.1

Podman fixes `podman machine os upgrade`, which could fail to upgrade the guest OS.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.1>

## Windows installation, WSL, and Hyper-V

### Windows VM API sockets
Version boundary: Added in 5.3.0

Podman Machine VMs on Windows expose a Unix socket on the host filesystem that forwards API requests into the VM.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Windows installer provider selection
Version boundary: Added in 5.3.0

The Windows installer offers a choice between WSLv2 and Hyper-V. The 5.3.0 installer installs WSLv2 even when Podman is configured to use Hyper-V.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Windows upgrades with Hyper-V
Version boundary: Changed in 5.3.1

The installer fixes a case where upgrading an existing Hyper-V installation could install WSLv2.

Source: <https://github.com/containers/podman/releases/tag/v5.3.1>

### Windows VM provider installation
Version boundary: Changed in 5.5.0

Installing WSLv2 or Hyper-V is now a separate step from running the Podman installer on Windows.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Windows WSL machine image source
Version boundary: Changed in 5.6.0

When creating a VM on Windows with the WSL 2 provider, Podman Machine pulls its OS image as an artifact from `quay.io/podman/machine-os`.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Windows MSI upgrade
Version boundary: Changed in 5.7.0

The new single MSI supports per-user installs without administrator privileges and machine-wide installs. You must uninstall any existing Podman installation before using the new MSI, which preserves containers, images, machines, and other data. The old installer remains available and is slated for removal in a future release.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### Hyper-V image initialization
Version boundary: Changed in 5.8.2

This release fixes CVE-2026-33414 in `podman machine init --image` on Windows with Hyper-V. The flaw could allow command execution on the Windows host.

Source: <https://github.com/containers/podman/releases/tag/v5.8.2>

### Hyper-V privileges
Version boundary: Changed in 6.0.0

Windows administrators can prepare a host with `podman system hyperv-prep`. Standard users can start and stop newly created Hyper-V machines, while machine creation still requires administrator access and operations that need elevation prompt for it.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Nested rootless Podman on WSL
Version boundary: Changed in 6.0.0

The Windows WSL provider can now run nested rootless Podman containers.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Windows machine initialization and startup
Version boundary: Changed in 6.0.1

`podman machine init` can initialize Hyper-V VMs without WSL installed and WSL VMs for a Hyper-V administrator when Hyper-V is disabled. This release also restores startup for rootful WSL machines.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.1>

### Cleanup after a failed WSL machine initialization
Version boundary: Changed in 6.0.2

If `podman machine init` fails on Windows, the WSL provider now cleans up the VM it created.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.2>

### System PATH for Windows installations
Version boundary: Changed in 6.0.2

A Windows installation for all users now updates the system `PATH`.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.2>

### Port forwarding from the Windows host to WSL
Version boundary: Added in 6.1.0

Podman on WSL must have `force_port_listen` set in `containers.conf` for port forwarding from the Windows host. Podman sets it automatically on newly created Windows `podman machine` VMs that use the WSL provider.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.1.0>

### Running Podman under WSL 3
Version boundary: Changed in 5.8.9 and 6.1.4

Podman fixes a failure that prevented it from running under WSL 3.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v5.8.9>, <https://github.com/podman-container-tools/podman/releases/tag/v6.1.4>

### Systemd on Podman Machine for WSL
Version boundary: Changed in 6.2.0

The Podman Machine WSL provider uses native systemd. Existing machines using Podman's custom systemd setup remain supported for now. The provider requires WSL 2.5.1 or later and recommends at least 2.7.5 for proper nftables networking support.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

### Windows VM connectivity after host shutdown
Version boundary: Changed in 5.8.11 and 6.2.0

On Windows, `podman machine start` fixes a case where the VM could be unreachable if the host shut down or restarted while the VM was running.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v5.8.11>, <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>

## Building Podman

### Go build requirement
Version boundary: Changed in 5.3.0

Building Podman requires Go 1.22 or newer.

Source: <https://github.com/containers/podman/releases/tag/v5.3.0>

### Build origin in version and info output
Version boundary: Added in 5.4.0

Packagers can set `BUILD_ORIGIN` when building Podman with the Makefile, for example `BUILD_ORIGIN='Example distribution' make`. `podman version` and `podman info` report that value.

Source: <https://github.com/containers/podman/releases/tag/v5.4.0>

### Go build requirement
Version boundary: Changed in 5.5.0

Building Podman requires Go 1.23 or later.

Source: <https://github.com/containers/podman/releases/tag/v5.5.0>

### Dynamic SQLite linking for builds
Version boundary: Changed in 5.6.0

The Makefile attempts to link SQLite dynamically when the local library and header are installed. Packagers building without the Makefile can force dynamic linking with the `libsqlite3` build tag.

Source: <https://github.com/containers/podman/releases/tag/v5.6.0>

### Go build requirement
Version boundary: Changed in 5.7.0

Building Podman requires Go 1.24.

Source: <https://github.com/containers/podman/releases/tag/v5.7.0>

### Component and build requirements
Version boundary: Changed in 6.0.0

Podman 6.0.0 must be used with Buildah 1.44.0, Skopeo 1.23, Netavark and Aardvark 2.0.0, and the configuration files from the container-libs `common/v0.68.0` release. Building Podman requires Go 1.25 or newer.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.0.0>

### Go build requirement
Version boundary: Changed in 6.2.0

Building Podman requires Go 1.26 or later.

Source: <https://github.com/podman-container-tools/podman/releases/tag/v6.2.0>
