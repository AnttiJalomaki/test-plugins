# Cloud Images, Provisioning, and Containers

## Image contents and publication changes

### Cloud image package changelogs (Ubuntu 24.10)

Public cloud images have accompanying `.image_changelog.json` files with package additions, removals, updates, and relevant changelog entries. Compare each publication against the preceding daily or release image using the corresponding diff.

### Minimal cloud image package selection

Declare `pollinate` explicitly if a workload needs it on Ubuntu 26.10 cloud images, and declare `xxd` if needed on minimal images. Google Compute Engine minimal images also omit recommended packages from the preinstalled package set.

### Install unminimize on minimal images (Ubuntu 24.10)

If the `unminimize` command is absent from a minimal image, install the dedicated package with `sudo apt install unminimize` before running it.

## Azure images and devices

### Azure image offer and receive buffers (Ubuntu 24.10)

Use offer `ubuntu-24_10` for 24.10 images, with variants such as minimized server exposed as plans. Newly published Azure images set both `net.core.rmem_max` and `net.core.rmem_default` to `1048576`, including images with the backport for 20.04, 22.04, and 24.04.

### Azure image device configuration (Ubuntu 25.10)

Azure images now include `azure-vm-utils`, which supplies consistent SCSI and NVMe disk names and handles MANA and Mellanox accelerated networking. Image builders can use the packaged configuration in place of custom udev and Netplan rules for these devices.

## Google Cloud image selection and access

### Google Cloud TDX image selection (Ubuntu 24.10)

Check for the `TDX_CAPABLE` guest OS feature in image metadata when selecting an Ubuntu image for an Intel TDX confidential VM.

### Google Compute Engine browser SSH (Ubuntu 25.10)

The browser SSH button cannot connect to 25.10 instances with the release defaults because it relies on older key-exchange algorithms. Use a command-line SSH client to connect.

## cloud-init inputs, dependencies, and boot stages

### cloud-init provisioning inputs (Ubuntu 24.10)

cloud-init 24.3.1 accepts NoCloud seeds served over FTP or FTP over TLS, including `network-config` seed data. `write_files` supports remote URI sources, and disk setup supports NVMe devices.

### cloud-init dependency packages (Ubuntu 25.04)

Custom images can seed `cloud-init-base` for common dependencies and the applicable `cloud-init-<cloudname>` package for platform-specific dependencies. The `cloud-init` metapackage still installs the full dependency set shipped with 24.04 and 24.10.

### cloud-init datasource declarations on non-x86 (Ubuntu 25.10)

cloud-init 25.3 disables itself on non-x86 systems unless early boot declares a known datasource through DMI, kernel parameters, filesystem configuration, or environment files. Custom images should declare the datasource so provisioning can install SSH keys and apply other instance configuration.

### cloud-init boot-stage invocation (Ubuntu 24.10)

`cloud-init-main.service` runs the four boot stages in a shared process. Leave stage invocation to the systemd units because calling the stages from other processes produces a warning.

## cloud-init networking and templates

### VMware cloud-init network updates (Ubuntu 25.10)

The VMware datasource can apply network configuration on every boot and in response to network hotplug events.

### cloud-init network configuration and templates

The NetworkManager renderer supports `route-metric`, Azure provisioning can disable `set-name` and use the experimental `skip_ready_report` option, and OpenNebula supports `SEARCH_DOMAIN` and `ETHx_ROUTES`. cloud-init 26.2 runs Jinja user-data rendering in a sandbox. [cloud-init releases](https://github.com/canonical/cloud-init/releases)

## Docker storage and networking

### Docker storage drivers and registries (Ubuntu 24.10)

Docker 26.1.3 removes the `aufs`, legacy `overlay`, and `devicemapper` storage drivers and support for V1 registries. Check the daemon's storage driver and registry dependencies before upgrading.

### Docker network inspection (Ubuntu 25.04)

For scripts that need the short container ID among DNS names, read `DNSNames` in the network endpoint data returned by `docker inspect`. `Aliases` now contains only explicitly configured network aliases.

### Docker IPv6 firewall defaults (Ubuntu 25.04)

Docker 27 enables `ip6tables` by default for Linux bridge networks. IPv6 firewalling can be used without the daemon's `experimental` setting.

## runc mounts and process options

### runc bind-mount options (Ubuntu 25.04)

runc 1.2 applies flag-clearing bind-mount options such as `rw,exec,dev` even when those are the only options given, and rejects filesystem-specific superblock options on bind mounts. It also supports ID-mapped bind mounts with per-mount mappings.

### runc process and checkpoint options (Ubuntu 25.04)

`--criu` is ignored with a warning. `runc kill -a` is deprecated because runc automatically sends SIGKILL to all container processes when the container shares its PID namespace.

## LXD host compatibility

### LXD host requirements for Oracular containers (Ubuntu 24.10)

Oracular containers require a cgroup v2 host and the LXD systemd-credential support available in `latest/stable`, `5.21/stable`, and `5.0/edge` at release. On Ubuntu 20.04 use the HWE kernel with cgroup v2 enabled. A cgroup v2 host on `5.0/stable` can launch the container with `-c security.nesting=true`.

## WSL images and Ubuntu Pro

### WSL image downloads (Ubuntu 25.04)

Point WSL image download scripts at [cdimage.ubuntu.com/ubuntu-wsl/](https://cdimage.ubuntu.com/ubuntu-wsl/).

### Ubuntu Pro for WSL on Arm

Ubuntu Pro for WSL is now published for ARM64 as well as AMD64.
