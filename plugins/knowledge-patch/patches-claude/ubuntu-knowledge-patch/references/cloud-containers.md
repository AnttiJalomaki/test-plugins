# Cloud Images, Provisioning, and Containers

## Cloud images and access

### Cloud image package diffs
Version boundary: unversioned, documented as of 2024-10-10

Read the `.image_changelog.json` files accompanying public cloud images to see package additions, removals, updates, changelog entries, and addressed CVEs. Ubuntu publishes comparisons against both the previous daily image and the previous release image, including for earlier Ubuntu releases.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### Azure offer and socket receive buffer defaults
Version boundary: Changed in Ubuntu 24.10

Use the `ubuntu-24_10` Azure offer for all 24.10 images, with variants such as minimized Server exposed as plans. Newly published Azure images set both `net.core.rmem_max` and `net.core.rmem_default` to `1048576`, a change also backported to 20.04, 22.04, and 24.04 images.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### Intel TDX support on Google Compute Engine
Version boundary: Added in Ubuntu 24.10

Ubuntu images supporting Intel TDX Confidential VMs advertise `TDX_CAPABLE` in their guest OS feature metadata. Support is also available on Ubuntu 22.04 and 24.04 Google Compute Engine images.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### DHCP search domains on cloud images
Version boundary: Changed in Ubuntu 25.04

Cloud images set `UseDomains=true` in `/etc/systemd/networkd.conf.d/50-cloudimg-settings.conf`, so DHCP-provided search domains are again added to `/etc/resolv.conf`.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Azure VM utilities
Version boundary: Added in Ubuntu 25.10

Azure images include `azure-vm-utils`, which supplies consistent disk names across SCSI and NVMe and handles MANA and Mellanox accelerated networking. These setups no longer require custom udev or Netplan configuration.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### Google Compute Engine browser SSH
Version boundary: Changed in Ubuntu 25.10

The Google Cloud console’s browser SSH fails on 25.10 because it relies on `diffie-hellman-group-exchange-sha256` and `diffie-hellman-group14-sha1`, which the release deprecates.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### Cloud image package defaults
Version boundary: Changed in Ubuntu 26.10

Google Compute Engine minimal images omit recommended packages. The `server-cloud-minimal` seed drops `pollinate`, and minimal images also lose `xxd`, which it previously pulled in.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## cloud-init provisioning and boot

### cloud-init provisioning support
Version boundary: Added in Ubuntu 24.10 with cloud-init 24.3.1

NoCloud accepts FTP and FTP over TLS and supports a `network-config` seed. cloud-init also validates network configuration v2 against a schema, supports NVMe devices in disk setup, and accepts remote URIs in `write_files`.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### cloud-init boot stage invocation
Version boundary: Changed in Ubuntu 24.10 with cloud-init 24.3.1

`cloud-init-main.service` shares one Python process across all four boot stages. The stages are expected to be called by systemd units, and calls by a PID other than the root process in systemd environments produce a warning.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### cloud-init dependency packages
Version boundary: Changed in Ubuntu 25.04 with cloud-init 25.1.1

`cloud-init-base` installs the Debian package dependencies shared across platforms, and `cloud-init-<cloudname>` metapackages supply platform-specific dependencies for clouds such as CloudSigma and SmartOS. Seeding the `cloud-init` metapackage still installs all dependencies supplied by `cloud-init` on Ubuntu 24.04 and 24.10.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### cloud-init datasource declaration on non-x86
Version boundary: Changed in Ubuntu 25.10 with cloud-init 25.3

On non-x86 platforms, cloud-init disables itself unless a known datasource is declared early in boot through DMI, kernel boot parameters, filesystem configuration, or environment files. Image builders and OpenStack administrators may need to supply that declaration to keep newly launched VMs reachable over SSH.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### cloud-init platform provisioning
Version boundary: Added in Ubuntu 25.10 with cloud-init 25.3

CloudStack supports ephemeral networking during early boot, EC2 can fetch metadata over multiple NICs, and GCE supports rendering templates from instance data. VMware can apply network configuration updates on each boot and on hotplug, while WSL can provision a Landscape installation request ID.

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### cloud-init networking and platform settings
Version boundary: Changed in Ubuntu 26.10 with cloud-init 26.2

The NetworkManager renderer supports `route-metric`. Azure can disable network `set-name` and has an experimental `skip_ready_report` option. OpenNebula accepts global `SEARCH_DOMAIN` and `ETHx_ROUTES` static routes. On Oracle, cloud-init detects iSCSI root via iBFT for dracut images.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## Raspberry Pi Server first-boot networking

### Netplan wait-online and Raspberry Pi provisioning
Version boundary: Changed in Netplan 1.1

Netplan’s new `systemd-networkd-wait-online` logic waits for link-local addresses and one routable interface. On Raspberry Pi Server images whose first-boot cloud-init tasks require networking, at least one interface must have `optional: false` in `network-config` on the boot partition.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### Raspberry Pi Server first-boot Wi-Fi
Version boundary: unversioned, documented as of 2026-12-20

On the Server image, `wlan0` may fail to activate on the first boot, causing cloud-init tasks that require it to fail. You can run `sudo netplan apply` after boot to bring up the interface.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>

## LXD, runc, and Docker

### LXD host requirements for Oracular containers
Version boundary: Changed in Ubuntu 24.10

Oracular containers require a cgroup v2 host (any Ubuntu 22.04 or 24.04 kernel, or the Ubuntu 20.04 HWE kernel with cgroup v2 enabled). LXD ships support for systemd credentials in `latest/stable`, `5.21/stable`, and `5.0/edge`. On `5.0/stable`, you can boot an Oracular container on a cgroup v2 host by passing `-c security.nesting=true` when launching it. An Oracular host cannot launch LXD guests that lack cgroup v2 support, including Ubuntu 18.04 and older.

Source: <https://discourse.ubuntu.com/t/oracular-oriole-release-notes/44878>

### AppArmor confinement in LXD containers
Version boundary: unversioned, documented as of 2026-12-21

Inside Ubuntu 25.10 LXD containers, AppArmor confinement may unexpectedly appear to apply to another process, preventing operations such as redirecting a tool’s output to a file (LP #2121552).

Source: <https://discourse.ubuntu.com/t/questing-quokka-release-notes/59220>

### runc bind-mount options
Version boundary: Changed in Ubuntu 25.04 with runc 1.2.5

Generic bind-mount options that clear flags, such as `rw,exec,dev`, now apply even when they are the only options supplied. Bind-mount configurations containing filesystem-specific superblock flags now return an error.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### runc checkpoint and signal options
Version boundary: Changed in Ubuntu 25.04 with runc 1.2.5

`--criu` now emits a warning and is ignored. The `-a` option to `runc kill` is deprecated because a SIGKILL request now signals all processes automatically when the container has no private PID namespace.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Docker network inspection
Version boundary: Changed in Ubuntu 25.04 with Docker 27.5.1

`Aliases` in `docker inspect` now contains only names supplied via `--network-alias`. Read `DNSNames` for the short ID, hostname, network aliases, and container name if one was specified.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Docker IPv6 firewall defaults
Version boundary: Changed in Ubuntu 25.04 with Docker 27.5.1

`ip6tables` is enabled by default for Linux bridge networks. It no longer requires experimental mode, so you may remove the `experimental` setting if no other feature uses it.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

## WSL images and Ubuntu Pro

### WSL image downloads
Version boundary: Changed in Ubuntu 25.04

WSL images are now published at <https://cdimage.ubuntu.com/ubuntu-wsl/>.

Source: <https://discourse.ubuntu.com/t/plucky-puffin-release-notes/48687>

### Ubuntu Pro for WSL on ARM64
Version boundary: Added in Ubuntu 26.10

The Ubuntu Pro for WSL app is published for ARM64 as well as AMD64.

Source: <https://documentation.ubuntu.com/release-notes/26.10/>
