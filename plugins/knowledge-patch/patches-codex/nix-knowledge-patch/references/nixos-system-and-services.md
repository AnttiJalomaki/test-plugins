# NixOS System and Service Migrations

Read each entry with its release or state-version condition. Batch labels attribute the guidance; historical migrations retain their original release context.

## System configuration, rebuilds, and activation

### Activation scripts during dry activation (21.11)

*Batch: nixos-release-notes-part-005.*

Activation scripts can opt into `nixos-rebuild dry-activate`. In an opted-in script, inspect `$NIXOS_ACTION` so the dry run reports the changes it would make without applying them.

### Building NixOS from an existing package set (18.09–19.03)

*Batch: nixos-release-notes-part-006.*

NixOS accepts an instantiated package set through `nixpkgs.pkgs` from 18.09. As of 19.03 it also applies `nixpkgs.overlays` to that set. To use the supplied set by itself, set `nixpkgs.overlays = lib.mkForce [ ];`.

```nix
(pkgs.nixos {
  boot.loader.grub.enable = false;
  fileSystems."/".device = "/dev/xvda1";
}).toplevel
```

### Channel disabling and Nix search paths (24.11)

*Batch: nixos-release-notes-part-002.*

`nix.channel.enable = false;` no longer sets `nix.settings.nix-path = [];`. An explicit `nix-path` in `nix.conf` takes precedence over `NIX_PATH`.

### Channel-free `system.nix`

*Batch: nixos-26.05.*

`nixos-rebuild` and `nixos-install` can read `/etc/nixos/system.nix` (overridable via `<nixos-system>`), or load it from a directory passed to `--file`. The file can return one NixOS system or an attribute set of systems selected by `--attr NAME`. Use `--attr` to discover `system.nix` in the current directory. With a pinned Nixpkgs checkout alongside the file:

```nix
import ./nixpkgs/nixos {
  configuration = ./configuration.nix;
}
```

### D-Bus broker and switch inhibitors

*Batch: nixos-26.05.*

`services.dbus.implementation` defaults to `"dbus-broker"`. Changing it inhibits a live switch, so activate the new generation at boot or set `services.dbus.implementation = "dbus";` to keep the classic daemon. Switch inhibitors compare lists of strings between generations and refuse a live switch when the lists differ.

### External package sets and `nixpkgs.config` (23.11)

*Batch: nixos-release-notes-part-003.*

Supplying an already instantiated package set while also setting NixOS `nixpkgs.config` now raises an evaluation error. Apply package configuration when importing Nixpkgs, before providing the package set to NixOS.

### Extra modules from the evaluation environment (25.11)

*Batch: nixos-release-notes-part-001.*

Automatic imports via `NIXOS_EXTRA_MODULE_PATH` are deprecated. To keep an environment-driven import, add it explicitly to a module.

```nix
{ lib, ... }:
let
  extraModule = builtins.getEnv "NIXOS_EXTRA_MODULE_PATH";
in {
  imports = lib.optional (extraModule != "") extraModule;
}
```

### Isolated system activation (23.11)

*Batch: nixos-release-notes-part-003.*

`nixos-rebuild switch`, `boot`, `test`, and `dry-activate` run activation inside `systemd-run`, so switch hooks can lose access to variables from the calling shell. For the 23.11 transition, set `NIXOS_SWITCH_USE_DIRTY_ENV=1` when an existing hook needs the old environment.

### Local hosts in nixos-rebuild (23.05)

*Batch: nixos-release-notes-part-004.*

Omit `--build-host` for a local build and `--target-host` for local activation. Passing `localhost` to either flag now selects the remote workflow against that hostname.

### Named NixOS specialisations (20.09)

*Batch: nixos-release-notes-part-005.*

Move `nesting.clone` entries into `specialisation.<name>.configuration` and set `specialisation.<name>.inheritParentConfig = false;` for former `nesting.children` entries. To try the built configuration at runtime, run `sudo /run/current-system/specialisation/<name>/bin/switch-to-configuration test`.

### NixOS rebuild and activation implementations

*Batch: nixos-25.11.*

`nixos-rebuild` now uses the Python implementation by default. Set `system.rebuild.enableNg = false;` to use the old rebuild command in 25.11. System activation uses the Rust `switch-to-configuration` on all switchable systems, so remove any `system.switch.enableNg` setting.

### NixOS rebuild and service activation

*Batch: nixos-26.05.*

Remove `system.rebuild.enableNg` because the Bash implementation of `nixos-rebuild` is gone. Reloading or restarting units from activation scripts is deprecated for removal in 26.11. During a normal switch, a change confined to a unit's `ExecReload=` now triggers a reload, while removing `ExecReload=` takes no action.

### Opt in to the Python rebuild tool

*Batch: nixos-25.05.*

Set `system.rebuild.enableNg = true;` to use the Python implementation as `nixos-rebuild`. To try it alongside the existing command, add `pkgs.nixos-rebuild-ng` to `environment.systemPackages` and invoke `nixos-rebuild-ng`.

### Overriding a switch inhibitor (26.05)

*Batch: nixos-release-notes-part-001.*

To proceed with a live activation after a switch inhibitor refuses it, invoke the switch with `NIXOS_NO_CHECK=1` in the environment of the activation command.

### Perlless system activation (24.05)

*Batch: nixos-release-notes-part-003.*

The perlless profile replaces the Perl activation scripts for `/etc` and account creation with an overlay mount and systemd-sysusers, controlled by `system.etc.overlay.enable` and `systemd.sysusers.enable`. Import it from a module as follows.

```nix
{ modulesPath, ... }: {
  imports = [ "${modulesPath}/profiles/perlless.nix" ];
}
```

### State version validation (25.05)

*Batch: nixos-release-notes-part-002.*

`system.stateVersion` must now be a string in `"YY.MM"` format. A label such as `"unstable"` fails validation.

### Unit changes requested by activation scripts (22.05)

*Batch: nixos-release-notes-part-004.*

Write unit names to `/run/nixos/activation-restart-list` to apply their `restartIfChanged` and `reloadIfChanged` policies, or to `/run/nixos/activation-reload-list` to prefer a reload. Hand-written units must put `RefuseManualStop`, `X-OnlyManualStart`, `X-StopOnRemoval`, and `X-StopOnReconfiguration` in `[Unit]`, and `X-ReloadIfChanged`, `X-RestartIfChanged`, and `X-StopIfChanged` in `[Service]`.

### User D-Bus socket activation (21.05)

*Batch: nixos-release-notes-part-005.*

With `services.dbus` enabled, user buses become socket-activated even for non-graphical logins. Remove `services.dbus.socketActivated` and `services.xserver.startDbusSession`.

### ZRAM changes during activation (19.03)

*Batch: nixos-release-notes-part-006.*

Changing the compression algorithm can rebuild the active ZRAM device during `nixos-rebuild switch`. Have enough disk-backed swap available for the rebuild, or use `nixos-rebuild boot` and reboot so the new algorithm takes effect at boot.

## Boot, initrd, filesystems, and swap

### Additional files in the initrd (20.09)

*Batch: nixos-release-notes-part-005.*

Replace `boot.loader.grub.extraInitrd` with `boot.initrd.secrets`, which builds a secondary initrd from the specified files. Keep the referenced initrd file if rollback to a generation using `extraInitrd` is required.

### Automatic filesystem formatting and growth (23.11)

*Batch: nixos-release-notes-part-003.*

Remove `fileSystems.<name>.formatOptions` because `autoFormat` now uses `systemd-makefs`. `autoResize` runs during stage 2 using `systemd-growfs`, adding support for XFS and Btrfs while dropping it for F2FS and ext2.

### Bcachefs kernel and initrd support

*Batch: nixos-25.11.*

Bcachefs now uses an out-of-tree module, so select a kernel supported by that module. The systemd initrd honors `x-systemd.wants` and `x-systemd.requires` on filesystem entries for ordering multi-disk unlocks.

### Booting from Stratis (23.05)

*Batch: nixos-release-notes-part-004.*

For a filesystem on a Stratis volume needed at boot, set `fileSystems.<mountpoint>.stratis.poolUuid` to the UUID of its Stratis pool.

### Cgroup v1 boot settings (24.11)

*Batch: nixos-release-notes-part-002.*

Remove `systemd.enableUnifiedCgroupHierarchy` and migrate to cgroup v2. With systemd 256, legacy and hybrid cgroup v1 hierarchies prevent boot by default.

### Clevis unlocking in the initrd (26.05)

*Batch: nixos-release-notes-part-001.*

Set `boot.initrd.clevisLuksAskpass.enable = true;` to unlock LUKS devices during early boot using Clevis token bindings stored in their LUKS headers.

### CUPS configuration and state (15.09–19.09)

*Batch: nixos-release-notes-part-006.*

The service unit is `cups.service` from 15.09, with sharing and browsing controlled by `services.printing.defaultShared` and `services.printing.browsing`, both off by default. In 16.03 state moves from `/etc/cups` to `/var/lib/cups` automatically, and `services.printing.extraConf` and `extraFilesConf` replace the full-file options `cupsdConf` and `cupsdFilesConf`.

In 19.09 CUPS uses socket activation by default.

### Declarative CUPS printer queues (19.09)

*Batch: nixos-release-notes-part-006.*

`hardware.printers.ensurePrinters` configures the declared queues and preserves existing queues outside the list. Set `hardware.printers.ensureDefaultPrinter = "office";` to select an existing or declared queue named `office`.

### Explicit filesystem types

*Batch: nixos-26.05.*

Set `fileSystems.<mount>.fsType` on each mount because it has no default. Use `"auto"` if you need filesystem type detection.

### Filesystem overrides must retain the device

*Batch: nixos-25.05.*

Built-in modules now set `fileSystems` entries with `lib.mkDefault`. When overriding an entry such as `fileSystems."/"`, include its `device` so an override of `fsType` or `options` retains the mount source.

### Forced import of non-root ZFS pools (21.05)

*Batch: nixos-release-notes-part-005.*

`boot.zfs.forceImportAll` now takes effect for non-root pools and defaults to `false`. Remove an old explicit `true` if forced imports were unintended.

### Formatting newly opened dm-crypt devices (26.05)

*Batch: nixos-release-notes-part-001.*

Nixpkgs systemd dropped device-unit dependencies on open but unformatted dm-crypt devices. Update provisioning that orders `systemd-makefs` against such a device unit.

### Installer boot menu options (17.09)

*Batch: nixos-release-notes-part-006.*

Select `copytoram` to boot an installer that can continue after the install medium is removed. Select `debug` to restore verbose kernel messages in the installer.

### Kernel and filesystem support

*Batch: nixos-26.05.*

Linux 6.18 is the default and `linux_hardened` and `linux-rt` have been removed. ReiserFS and eCryptfs support and the `profiles/hardened` profile have also been removed.

### Limine Secure Boot (25.11)

*Batch: nixos-release-notes-part-001.*

Enable `boot.loader.limine.secureBoot.enable = true;` to sign the bootloader at install time and hash the permitted NixOS kernels during rebuilds.

### LUKS device timeout at boot (26.05)

*Batch: nixos-release-notes-part-001.*

If the systemd initrd times out while waiting for an encrypted root device, add `systemd.default_device_timeout_sec=infinity` to the kernel command line for a recovery boot.

### MinIO legacy filesystem backend (23.05)

*Batch: nixos-release-notes-part-004.*

MinIO fails to start on data in its old filesystem format. Select `services.minio.package = pkgs.minio_legacy_fs;` to export the data before switching to the new package. [MinIO migration instructions](https://min.io/docs/minio/windows/operations/install-deploy-manage/migrate-fs-gateway.html)

### NixOps autoLuks evaluation and boot (19.09)

*Batch: nixos-release-notes-part-006.*

Legacy NixOps `autoLuks` configurations fail evaluation unless `nixops.enableDeprecatedAutoLuks = true;` is set. When retaining it, include `"_netdev"` in the mount options of every filesystem backed by an autoLuks device so systemd orders the mounts correctly.

### Rebooting into systemd 253 (23.05)

*Batch: nixos-release-notes-part-004.*

When upgrading to 23.05, use `nixos-rebuild boot` and reboot. Switching a running system directly into the new generation can fail when mount units are missing.

### Resume device paths (14.12)

*Batch: nixos-release-notes-part-006.*

`boot.resumeDevice` now requires an absolute path, so replace values such as `"8:6"` with a device path. Leave the option unset to use the configured swap devices automatically.

### Shell-free NixOS initialization

*Batch: nixos-25.11.*

Set `system.nixos-init.enable = true;` to use the Rust-based initialization for the systemd initrd, which lets a system boot without a shell interpreter. If `boot.initrd.enable` is false with `boot.initrd.systemd.enable` set, the system's init script is now at `$toplevel/init`.

### Software RAID in the initrd (23.11)

*Batch: nixos-release-notes-part-003.*

New configurations default to software RAID support being off. If a custom configuration relies on mdraid detection and activation at boot, set `boot.swraid.enable = true;` explicitly.

### SSH host keys in the initrd (20.09)

*Batch: nixos-release-notes-part-005.*

Initrd SSH switches from Dropbear to OpenSSH. Convert legacy host keys or generate a new one and list at least one pre-generated OpenSSH host key in `boot.initrd.network.ssh.hostKeys`, in place of the old `host*Key` options.

### Supported filesystems as attribute sets (24.05)

*Batch: nixos-release-notes-part-003.*

`boot.supportedFilesystems` and `boot.initrd.supportedFilesystems` still accept list definitions, but their evaluated values are attribute sets. To test for support, use `config.boot.initrd.supportedFilesystems.zfs or false`.

### Sysctl precedence and systemd defaults (19.09)

*Batch: nixos-release-notes-part-006.*

NixOS now loads systemd's `/etc/sysctl.d/50-*.conf` snippets, which configure loose reverse-path filtering, the `fq_codel` queue discipline, and core dump handling. `boot.kernel.sysctl` writes to the later `/etc/sysctl.d/60-nixos.conf` and takes precedence over those snippets.

### Sysfs configuration (25.11)

*Batch: nixos-release-notes-part-001.*

Use `boot.kernel.sysfs` to declare sysfs attribute values in a NixOS module.

### Systemd initrd by default

*Batch: nixos-26.05.*

For LUKS root, set `fileSystems."/".device` to `"/dev/mapper/<name>"` using the name from `boot.initrd.luks.devices.<name>`. Use a stable device path wherever you used `/dev/root`. For stacks such as LVM on LUKS, set `"x-systemd.device-timeout=infinity"` in the root mount's options if passphrase entry can time out.
In an initrd shell, use `systemctl default` for passphrase prompts in place of `cryptsetup-askpass` and use `ssh -o RequestTTY=force` when piping a passphrase over SSH. Setting `boot.initrd.systemd.enable = false;` still selects the scripted initrd until its scheduled removal in 26.11.

### Systemd initrd dm-verity devices (24.11)

*Batch: nixos-release-notes-part-002.*

Set `boot.initrd.systemd.dmVerity.enable = true;` to support mounting filesystems on dm-verity block devices in the systemd initrd.

### systemd-boot mount checks (24.05)

*Batch: nixos-release-notes-part-003.*

Set `boot.loader.systemd-boot.xbootldrMountPoint = "/boot";` to store boot files on a separate XBOOTLDR partition, with the EFI System Partition mounted separately at `efiSysMountPoint`. Both configured mount points must be mounted when installing or updating systemd-boot.

### Testing the systemd initrd (23.11)

*Batch: nixos-release-notes-part-003.*

With `boot.initrd.systemd.enable = true;`, set `testing.initrdBackdoor = true;` in a NixOS test machine to pause at `initrd.target` and run Python test-driver commands against stage 1. Call `machine.switch_root()` to continue to stage 2.

### UPS configuration files are generated (24.05)

*Batch: nixos-release-notes-part-003.*

The `power.ups` module now generates `upsd.conf`, `upsd.users`, and `upsmon.conf` from module options. Back up hand-written copies before upgrading and migrate their settings into the module.

### UPS power-off after an outage (24.11)

*Batch: nixos-release-notes-part-002.*

`power.ups` now powers off the UPS during an outage so hosts can restart when power returns. Set `power.ups.upsmon.settings.POWERDOWNFLAG = null;` to leave the UPS on after hosts shut down.

### Verified Nix store block device (25.11)

*Batch: nixos-release-notes-part-001.*

The initrd can use `boot.initrd.nix-store-veritysetup.enable = true;` to activate a dm-verity-protected store block device through a systemd generator.

### Xen boot requirements (24.11)

*Batch: nixos-release-notes-part-002.*

The restored `virtualisation.xen` module supports EFI boot with a systemd initrd. Migrate away from the deprecated BIOS and script-based initrd paths and configure bridges through the regular networking options in place of `virtualisation.xen.bridge`.

### XFS formatting defaults

*Batch: nixos-26.05.*

`xfsprogs` 6.18 enables parent pointers and exchange-range by default on new XFS filesystems. When formatting for a kernel older than 6.18 or for a filesystem GRUB needs to read, account for those features' compatibility limits.

### XFS formatting for older kernels and GRUB (24.05)

*Batch: nixos-release-notes-part-003.*

`xfsprogs` 6.6.0 enables reverse mapping and large extent counts on newly formatted filesystems. When formatting for a kernel older than 5.19 or GRUB older than 2.12, pass `-i nrext64=0` to `mkfs.xfs` to disable large extent counts.

### ZFS hibernation default (22.11)

*Batch: nixos-release-notes-part-004.*

The ZFS module disables hibernation by default to guard against data loss. The explicit opt-in is `boot.zfs.allowHibernation = true;`.

### ZFS kernel pinning (24.11)

*Batch: nixos-release-notes-part-002.*

`zfs.latestCompatibleLinuxPackages` is deprecated and now resolves to the default kernel. If you need a specific compatible kernel, pin `boot.kernelPackages` explicitly.

### ZFS pool imports in the scripted initrd (24.11)

*Batch: nixos-release-notes-part-002.*

Move scripted initrd hooks that depend on imported ZFS pools from `postDeviceCommands` to `postResumeCommands`, where the pools are now imported.

### ZFS pools marked `noauto`

*Batch: nixos-25.05.*

A ZFS filesystem entry with `"noauto"` in `fileSystems.<mount>.options` now keeps its pool out of `zfs-import.target`, so the pool is no longer imported automatically at boot.

### ZRAM device count (23.05)

*Batch: nixos-release-notes-part-004.*

The swap module switches to `zram-generator` and removes `zramSwap.numDevices`. Provision general-purpose ZRAM block devices separately if a configuration used that option to allocate them.

## Containers, virtualization, images, and tests

### Azure image module imports (25.05)

*Batch: nixos-release-notes-part-002.*

Configurations that imported `virtualisation/azure-common.nix` for its filesystem and GRUB settings must also import `virtualisation/azure-image.nix`. Migrate the deprecated `virtualisation.azure.agent` configuration to `services.waagent`.

### Build NixOS images and locate their artifacts

*Batch: nixos-25.05.*

Both rebuild tools support `build-image` for platform-specific disk images. Several `system.build` image builders changed their output filenames, so use `config.image.filePath` for the path relative to the build output and `image.baseName`, `image.extension`, or `image.fileName` to customize the name.

### Container-backed NixOS tests

*Batch: nixos-26.05.*

The integration test driver can run tests in `systemd-nspawn` instead of QEMU. The container backend works on builders without KVM and can bind host device nodes for GPU tests.

### CoreDNS image package

*Batch: nixos-26.05.*

Replace the attribute set at `services.kubernetes.addons.dns.coredns` with a package at `services.kubernetes.addons.dns.corednsImage`. The default image is built from Nixpkgs CoreDNS. To pin a registry image, supply the result of `pkgs.dockerTools.pullImage`.

### Docker Registry configuration schema (18.09)

*Batch: nixos-release-notes-part-006.*

`services.docker-registry.extraConfig` now takes an attribute set matching the registry's YAML schema. Translate old environment keys such as `REGISTRY_STORAGE_DELETE_ENABLED` into nested settings.

```nix
{ services.docker-registry.extraConfig.storage.delete.enabled = true; }
```

### EC2 metadata and instance storage (23.05)

*Batch: nixos-release-notes-part-004.*

Units that read `/etc/ec2-metadata` now need ordering after `fetch-ec2-metadata.service` because the image fetches metadata in stage 2. Configure instance-store mounts and swap yourself if you relied on the image's stage-1 autodetection, including the automatic use of ext3 instance storage for `/tmp`.

### Foreign execution without foreign local builds (24.11)

*Batch: nixos-release-notes-part-002.*

Set `boot.binfmt.addEmulatedSystemsToNixSandbox = false;` to keep local binary emulation while leaving emulated systems out of `nix.settings.extra-platforms`. This lets builds for those systems go to native remote builders.

### GitLab 16 database and container registry (23.05)

*Batch: nixos-release-notes-part-004.*

GitLab 16 requires PostgreSQL 13.6 or newer. If `services.gitlab.registry.enable` is set, back up the registry state and migrate from `pkgs.docker-distribution` to `services.gitlab.registry.package = pkgs.gitlab-container-registry;`.

### Imperative NixOS containers

*Batch: nixos-25.11.*

Systems without declarative `containers` entries must set `boot.enableContainers = true;` to use `nixos-container`. The declarative module and non-flake `nixos-container` set `boot.isNspawnContainer` in the guest. For an existing imperative guest, run `nixos-container update <name> --config-file <existing-config>`, or set `boot.isNspawnContainer = true;` in a flake guest configuration.

### Kubernetes API and Dashboard options (18.09–19.03)

*Batch: nixos-release-notes-part-006.*

In 18.09, rename `services.kubernetes.apiserver.admissionControl` to `enableAdmissionPlugins`, rename `address` to `bindAddress`, and drop `publicAddress`. The API server's `bindAddress` defaults to `0.0.0.0`. The Dashboard switches to HTTPS on service port 443 and container port 8443, with minimal RBAC and `services.kubernetes.addons.dashboard.rbac.enable` replacing `enableRBAC`. Remove the old `kubernetes-dashboard` ClusterRoleBinding on upgrades for the reduced permissions to take effect.

In 19.03, the module enables mutual TLS and RBAC by default. The API server and controller manager `port` options become `insecurePort` and default to `0`. The API server and kubelet `allowPrivileged` settings default to `false`.

### Kubernetes kubelet options (24.11)

*Batch: nixos-release-notes-part-002.*

Set `services.kubernetes.kubelet.clusterDns` to a list of resolver addresses and use `services.kubernetes.kubelet.extraConfig` to extend the kubelet configuration file. Convert `featureGates` from a list of names to boolean attributes, for example `services.kubernetes.kubelet.featureGates.CSIMigration = false;`.

### Kubernetes runtime and kubelet transport (21.05–21.11)

*Batch: nixos-release-notes-part-005.*

The Kubernetes module defaults to containerd in 21.05 and supports remote runtimes. Check that image `CMD` and `ENTRYPOINT` values use OCI list form. Remove `kubernetes.apiserver.kubeletHttps` in 21.11 because the API server now always uses HTTPS for kubelet connections.

### Libvirt firewall backend (25.11)

*Batch: nixos-release-notes-part-001.*

Set `virtualisation.libvirtd.firewallBackend = "nftables";` to use nftables for libvirt's virtual network firewall.

### Libvirt QEMU configuration (21.11)

*Batch: nixos-release-notes-part-005.*

Move flat `virtualisation.libvirtd.qemu*` options into `virtualisation.libvirtd.qemu`. The new submodule has `swtpm` settings for a software TPM and `ovmf.package` for selecting firmware such as `pkgs.OVMFFull`.

### Libvirt UEFI firmware paths

*Batch: nixos-25.11.*

Remove `virtualisation.libvirtd.qemu.ovmf` and use the firmware shipped with the selected QEMU package under `/run/libvirt/nix-ovmf`. For domains with `<os firmware='efi'>`, delete the old `<loader>` and `<nvram>` entries in `virsh edit` so libvirt regenerates the paths. For manually configured x86-64 firmware, for example, replace `OVMF_CODE.fd` and `OVMF_VARS.fd` with `edk2-x86_64-code.fd` and `edk2-i386-vars.fd`.

### Nginx image filter and GeoIP builds (24.11)

*Batch: nixos-release-notes-part-002.*

If an Nginx configuration uses the image filter or GeoIP modules, set the package override arguments `withImageFilter = true;` and `withGeoIP = true;` for the modules it needs. Both are off in the default package.

### NixOS container directory migration (22.05)

*Batch: nixos-release-notes-part-004.*

NixOS containers move configuration and state to `/etc/nixos-containers` and `/var/lib/nixos-containers`. If you manually raise an existing system's `system.stateVersion` to 22.05, migrate its data from `/etc/containers` and `/var/lib/containers` yourself.

### Nspawn user namespaces (22.05)

*Batch: nixos-release-notes-part-004.*

Units using `systemd-nspawn@.service` now enable user namespaces by default. Set `systemd.nspawn.<name>.execConfig.PrivateUsers = false;` for containers that need the former behavior.

### OCI container backend default (22.05)

*Batch: nixos-release-notes-part-004.*

Starting at `system.stateVersion` 22.05, the OCI container module defaults to Podman. Set `virtualisation.oci-containers.backend = "docker";` to choose Docker explicitly.

### OCI container configuration (20.09)

*Batch: nixos-release-notes-part-005.*

Migrate declarative `docker-containers` entries to `virtualisation.oci-containers.containers`. The shared module can run the same declarations through Podman using `virtualisation.oci-containers.backend = "podman";`.

### Persistent VM state in test runs (20.09)

*Batch: nixos-release-notes-part-005.*

`nixos-run-vms` deletes the machines' previous state at startup. Pass `--keep-vm-state` to retain it across runs.

### Podman migration to Netavark (23.05)

*Batch: nixos-release-notes-part-004.*

Save any data you need to keep and run `podman system reset --force` before upgrading to the Netavark-based Podman package. The reset deletes local containers, images, and volumes.

### Proxmox image firmware (22.11)

*Batch: nixos-release-notes-part-004.*

Set `proxmox.qemuConf.bios = "ovmf";` to build a UEFI image. The partition table default follows the BIOS selection, and `proxmox.partitionTableType = "hybrid";` lets the image boot with either `"bios"` or `"ovmf"`.

### Python VM test driver and detached commands (20.03–21.11)

*Batch: nixos-release-notes-part-005.*

The Python driver arrived in 20.03 and replaced the Perl driver in 20.09. Port `make-test.nix` and `testing.nix` imports to `make-test-python.nix` and `testing-python.nix`. Starting in 21.11, commands that leave a background process running must release the driver's stdout pipe, for example `machine.succeed("foo >&2 &")`.

### QEMU interface names at upgrade (17.09)

*Batch: nixos-release-notes-part-006.*

QEMU/KVM guests can switch from names like `enp0s3` to `ens3` at boot. Update references to the affected interfaces, run `nixos-rebuild boot`, and reboot into the new generation so the naming change and configuration take effect together.

### QEMU VM store and extra paths (21.11)

*Batch: nixos-release-notes-part-005.*

Rename `virtualisation.pathsInNixDB` to `virtualisation.additionalPaths`. Set `virtualisation.useNixStoreImage = true;` to use a disk image for the guest's Nix store in place of the default 9P mount.

### SSH over VM sockets

*Batch: nixos-25.05.*

The systemd SSH generator supports SSH to guests over `AF_VSOCK` when the hypervisor provides it. Normal SSH authentication still applies, and the `ssh.authorized_keys.root` systemd credential can provision the root key. Disable the client proxy with `programs.ssh.systemd-ssh-proxy.enable = false;`.

### VM disks and external images (23.11)

*Batch: nixos-release-notes-part-003.*

The QEMU VM module identifies the root device by filesystem label, so format a custom root before boot or set `virtualisation.fileSystems."/".autoFormat = true;` with the systemd initrd. For an external disk image whose `fileSystems` declarations should be used directly, set `virtualisation.fileSystems = lib.mkForce { };`.

### VM-only configuration (22.05)

*Batch: nixos-release-notes-part-004.*

Use `virtualisation.vmVariant` for options that should apply only to `nixos-rebuild build-vm` and `virtualisation.vmVariantWithBootLoader` for the bootloader variant. Explicitly importing `virtualisation/qemu-vm.nix` overrides the default `system.build.vm` and bypasses `vmVariant`.

## Networking, DNS, wireless, and firewalls

### BIRD module and default package (25.05)

*Batch: nixos-release-notes-part-002.*

Move configuration from `services.bird2` to `services.bird`, which defaults to BIRD 3. Set `services.bird.package = pkgs.bird2;` to keep BIRD 2 while migrating.

### Build-time nftables validation (23.05)

*Batch: nixos-release-notes-part-004.*

The NixOS nftables module checks the ruleset during the build. Use `networking.nftables.preCheckRuleset` to prepare dependencies for the check or set `networking.nftables.checkRuleset = false;` if the ruleset requires an environment the sandbox cannot provide.

### Chrony real-time clock trimming (23.11)

*Batch: nixos-release-notes-part-003.*

The module enables RTC drift tracking and trims the clock once the error exceeds `services.chrony.autotrimThreshold`, which defaults to 30 seconds. Remove conflicting RTC directives such as `rtcsync` from `services.chrony.extraConfig`, or set `services.chrony.enableRTCTrimming = false;` to disable trimming.

### Cloudflare DDNS token file (25.05)

*Batch: nixos-release-notes-part-002.*

The file referenced by `services.cloudflare-dyndns.apiTokenFile` must contain the raw API token. Remove the old `CLOUDFLARE_API_TOKEN=` prefix from the file contents.

### DHCP fallback with systemd-networkd (22.05)

*Batch: nixos-release-notes-part-004.*

When using networkd, `networking.useDHCP` enables a priority-99 fallback for interfaces matching `en*`, `eth*`, or `wl*`. A matching `.network` unit with a lower priority number takes precedence.

### DHCP on bridge and TAP interfaces (20.03)

*Batch: nixos-release-notes-part-005.*

Dhcpcd stops requesting IPv4 addresses for bridge and TAP devices by default. Set `networking.useDHCP = false;` and explicitly set `networking.interfaces.<name>.useDHCP = true;` for each interface that needs a DHCP address, including the bridge.

### DHCP with networkd (19.09)

*Batch: nixos-release-notes-part-006.*

With `networking.useNetworkd = true;` on this release, set `networking.useDHCP = false;` and enable DHCP per interface with a setting such as `networking.interfaces.ens3.useDHCP = true;`.

### dhcpcd hook privileges and lease storage (24.11)

*Batch: nixos-release-notes-part-002.*

`networking.dhcpcd.runHook` now runs as `dhcpcd`, so use specific sudo or polkit rules for hooks that require privileges. The service migrates leases from `/var/db/dhcpcd` to `/var/lib/dhcpcd`, so update backup paths.

### Disabling systemd-resolved fallback resolvers (24.05)

*Batch: nixos-release-notes-part-003.*

Set `services.resolved.fallbackDns = [];` to suppress upstream fallback resolvers. The new default `null` retains the upstream fallback list.

### DNS discovery for captive portals (26.05)

*Batch: nixos-release-notes-part-001.*

Captive Browser requires NetworkManager, dhcpcd, systemd-networkd, or an explicit `programs.captive-browser.dhcp-dns` value to obtain the network DNS server.

### DNSCrypt Proxy option rename (25.11)

*Batch: nixos-release-notes-part-001.*

Move configuration from `services.dnscrypt-proxy2` to `services.dnscrypt-proxy`. The canonical systemd unit is now `dnscrypt-proxy.service`, with the old unit name available as an alias.

### DNSCrypt v2 module (20.03–21.05)

*Batch: nixos-release-notes-part-005.*

On these releases, replace the v1 `services.dnscrypt-proxy` module with `services.dnscrypt-proxy2`, using either `.settings` or a TOML `.configFile`. In 21.05 the module starts with the upstream example configuration and overlays user settings.

### Duplicate address detection on static IPv6 (25.11)

*Batch: nixos-release-notes-part-001.*

IPv6 addresses configured statically through `networking.interfaces` skip duplicate address detection. Ensure those addresses are unique when provisioning hosts.

### Firewall refusal logging

*Batch: nixos-26.05.*

Set `networking.firewall.logRefusedConnections = true;` to keep logging refused or dropped incoming connections. The default is now `false`.

### FirewallD integration

*Batch: nixos-25.11.*

`networking.firewall.backend` lets existing NixOS firewall options use FirewallD as the backend. Configure FirewallD directly through `services.firewalld` when running it as a standalone service.

### FRP configuration moves to TOML (24.05)

*Batch: nixos-release-notes-part-003.*

Lift entries from `services.frp.settings.common` into `services.frp.settings` and convert keys such as `server_addr` and `server_port` to `serverAddr` and `serverPort`. Define proxies as a list in `services.frp.settings.proxies`.

### FRR integrated configuration (24.11)

*Batch: nixos-release-notes-part-002.*

Move per-daemon configuration into FRR's integrated vtysh configuration and use daemon names such as `ospfd` for submodules. Use `options` for the old `vtyListenAddress` setting and `extraOptions` for `vtyListenPort`.

### Global and interface-specific firewall rules (19.03)

*Batch: nixos-release-notes-part-006.*

Global `networking.firewall.allowedTCPPorts` and similar settings remain effective alongside interface-specific rules. Explicitly assigning the corresponding `networking.firewall.interfaces.default` settings overrides the global values.

### Hostapd radio and network configuration (23.11)

*Batch: nixos-release-notes-part-003.*

Replace `services.hostapd.interface` with entries under `services.hostapd.radios.<radio>.networks.<network>`. The default authentication is WPA3-SAE, configured with `authentication.saePasswords`, and `authentication.wpaPassword` supplies the password for WPA2-PSK configurations.

### iproute2 files replace upstream configuration (24.05)

*Batch: nixos-release-notes-part-003.*

`networking.iproute2.enable` no longer populates `environment.etc."iproute2/rt_tables".text`. Include every entry you need in `environment.etc."iproute2/rt_tables".text` or another iproute2 configuration file under `environment.etc`, since the supplied file replaces the upstream file in full.

### IPv6 router advertisements with dhcpcd (23.05)

*Batch: nixos-release-notes-part-004.*

`dhcpcd` stops soliciting and accepting IPv6 router advertisements on interfaces with static IPv6 addresses. Set `networking.dhcpcd.IPv6rs = true;` if the interface needs both a static unique local address and a global address assigned through SLAAC.

### IPv6 settings in systemd-networkd (22.11)

*Batch: nixos-release-notes-part-004.*

Under `systemd.network.networks.<name>`, rename `dhcpV6PrefixDelegationConfig` to `dhcpPrefixDelegationConfig` and move `networkConfig.IPv6Token` to `ipv6AcceptRAConfig.Token`. Replace `dhcpV6Config.ForceDHCPv6PDOtherInformation` with the applicable `dhcpV6Config.WithoutRA`, `dhcpV6Config.UseDelegatedPrefix`, and `ipv6AcceptRAConfig.DHCPv6Client` settings.

### IPv6 temporary addresses on undeclared interfaces (19.09)

*Batch: nixos-release-notes-part-006.*

Interfaces omitted from `networking.interfaces` now prefer IPv6 temporary addresses too. To prefer the stable address on a given interface, set `networking.interfaces.eth0.preferTempAddress = false;` with the actual interface name.

### IPvlan interfaces (26.05)

*Batch: nixos-release-notes-part-001.*

Use `networking.ipvlans` to declare IPvlan interfaces through the NixOS networking module.

### ISC DHCP server state directories (22.05)

*Batch: nixos-release-notes-part-004.*

`services.dhcpd4` and `services.dhcpd6` now run with systemd's `DynamicUser`. Remove custom `stateDir` settings and account for the fixed `/var/lib/dhcpd4` and `/var/lib/dhcpd6` paths when moving state or updating hooks.

### Knot Resolver 6 (26.05)

*Batch: nixos-release-notes-part-001.*

Use `services.knot-resolver.enable = true;` for Knot Resolver 6. The `services.kresd` module targets version 5.

### Local hostname resolution (20.09)

*Batch: nixos-release-notes-part-005.*

Set `networking.hostName` to a single DNS label and put the suffix in `networking.domain`. NixOS inserts the resulting FQDN into `/etc/hosts` and changes the loopback address for the hostname to `127.0.0.2`.

### ModemManager independent of NetworkManager (25.05)

*Batch: nixos-release-notes-part-002.*

Use `networking.modemmanager.enable` to control ModemManager separately. NetworkManager still enables it by default, so set the option to `false` on hosts that should run NetworkManager alone.

### Naming interfaces and configuring links (20.03–21.05)

*Batch: nixos-release-notes-part-005.*

`systemd.network.links` works with networkd disabled as of 20.03, and scripted networking uses `.link` files for MAC addresses and MTUs in 20.09. Move naming rules from `services.udev.extraRules` to `services.udev.initrdRules` or match the original interface in an early `.link` file and set its name and link settings there. With iwd in 21.05, `systemd.network.links."80-iwd" = lib.mkForce { };` removes the shipped rule that preserves kernel names for WLAN devices.

### NAT port forwards with a specified destination IP

*Batch: nixos-25.05.*

When `networking.nat.externalIP` or `networking.nat.externalIPv6` is set, `networking.nat.forwardPorts` now matches only packets destined for the configured address. Review forwards that previously accepted traffic addressed to other IPs.

### Nebula per-network service accounts (23.05)

*Batch: nixos-release-notes-part-004.*

Nebula now runs under a separate user and group for each network, named `nebula-${networkName}` by default. Check that the corresponding account can read the certificate, key, and other files required by each instance.

### NetBird client migration (25.05)

*Batch: nixos-release-notes-part-002.*

Move client definitions from `services.netbird.tunnels` to `services.netbird.clients`. The client service now runs with dedicated, less-privileged users.

### NetworkManager VPN plugins

*Batch: nixos-25.11.*

NetworkManager ships without a default VPN plugin set. Declare each required plugin in `networking.networkmanager.plugins`.

### nftables backend for iptables (21.11)

*Batch: nixos-release-notes-part-005.*

`iptables` now uses `iptables-nft`. A live upgrade can leave rules active in both backends, so reboot if `iptables-save` reports legacy tables or inspect those rules with `pkgs.iptables-legacy`. Use `nft list ruleset` to see networkd rules in `io.systemd.*` tables, which `iptables-save` omits.

### nftables reload scope (23.11)

*Batch: nixos-release-notes-part-003.*

The NixOS nftables service preserves unrelated tables on reload by default. Set `networking.nftables.flushRuleset = true;` if the installation relies on clearing the entire ruleset.

### NTP server defaults (24.11)

*Batch: nixos-release-notes-part-002.*

`services.timesyncd.servers` defaults to `null` so DHCP-advertised NTP servers can be used. `services.timesyncd.fallbackServers` defaults to `networking.timeServers`.

### OpenSnitch rules directory (26.05)

*Batch: nixos-release-notes-part-001.*

`services.opensnitch.settings.Rules.Path` defaults to `/var/lib/opensnitch/rules`. Move existing rules from `/etc/opensnitchd/rules` or pin the old path explicitly.

### PowerDNS Authoritative schema migration (22.11)

*Batch: nixos-release-notes-part-004.*

Upgrading the authoritative server to PowerDNS 4.7 requires manually applying the Catalog Zones schema change when using a GSQL backend. [PowerDNS upgrade notes](https://doc.powerdns.com/authoritative/upgrading.html#to-4-7-0-or-master)

### PowerDNS Recursor option migration

*Batch: nixos-26.05.*

`services.pdns-recursor.old-settings` has been removed and `services.pdns-recursor.yaml-settings` has moved to `services.pdns-recursor.settings`.

### PowerDNS Recursor YAML migration (25.05)

*Batch: nixos-release-notes-part-002.*

Move legacy `services.pdns-recursor.settings` to `services.pdns-recursor.old-settings` to continue using `recursor.conf` temporarily. Convert the settings to the YAML schema under `services.pdns-recursor.yaml-settings` to generate `recursor.yml`. [Conversion guide](https://doc.powerdns.com/recursor/appendices/yamlconversion.html)

### Scripted networking and resolver setup

*Batch: nixos-26.05.*

Scripted networking now brings up addresses and routes asynchronously as devices appear, and its services join `network.target` in place of `network-setup.service`. Both scripted and networkd backends configure name servers in `network-local-commands.service`. If you provide `environment.etc."resolv.conf"`, explicitly set `networking.resolvconf.enable = false;` because it now defaults to `true`.

### Services that need the network at startup

*Batch: nixos-25.05.*

`multi-user.target` no longer waits for `network-online.target`. Give each service that needs connectivity its own dependency and ordering.

```nix
systemd.services.my-service = {
  wants = [ "network-online.target" ];
  after = [ "network-online.target" ];
};
```

### Systemd networkd DHCP option names (20.09)

*Batch: nixos-release-notes-part-005.*

Rename `systemd.network.networks.<name>.dhcpConfig` to `.dhcpV4Config`. Replace the removed `.dhcp.CriticalConnection` option with `.networkConfig.KeepConfiguration`.

### Timesyncd state migration (19.09)

*Batch: nixos-release-notes-part-006.*

The activation script migrates timesyncd state from `/var/lib/private/systemd/timesync` to `/var/lib/systemd/timesync` only with `system.stateVersion` below 19.09. Keep the existing state version when upgrading so timesyncd can start.

### Tor onion services backed by Unix sockets (26.05)

*Batch: nixos-release-notes-part-001.*

Bind sockets into the Tor service namespace explicitly. Use `JoinsNamespaceOf=` for sockets in a shared `/tmp` or `BindPaths=` with a persistent parent directory for each socket.

### Unbound declarative settings (21.05)

*Batch: nixos-release-notes-part-005.*

Replace `services.unbound.extraConfig` with `.settings` and move `.interfaces` to `.settings.server.interface`, along with migrating `.forwardAddresses` and `.allowedAccess` into the new settings tree. Set `.localControlSocketPath` for a UNIX control socket and use `systemctl reload unbound` for a live configuration reload.

### Wi-Fi diagnostic commands (26.05)

*Batch: nixos-release-notes-part-001.*

Install `pkgs.iw` or `pkgs.wirelesstools` explicitly if diagnostics or scripts depend on them. Enabling wireless networking no longer adds those packages.

### Wide-area discovery in Avahi (26.05)

*Batch: nixos-release-notes-part-001.*

`services.avahi.wideArea` now defaults to `false`. Deployments using wide-area DNS-SD must explicitly enable it.

### WireGuard backend and command availability

*Batch: nixos-25.05.*

`networking.useNetworkd = true;` now selects the networkd backend for `networking.wireguard` by default. Set `networking.wireguard.useNetworkd = true;` to opt in with scripted networking. If you only use WireGuard tools manually, add `pkgs.wireguard-tools` yourself since enabling WireGuard without configuring interfaces no longer installs its tools.

### Wireless daemon permissions

*Batch: nixos-26.05.*

`wpa_supplicant` now runs as its own unprivileged user. The generated config is `/etc/wpa_supplicant/nixos.conf`. Put imperative configuration in `/etc/wpa_supplicant/imperative.conf` and keep needed keys and certificates under `/etc/wpa_supplicant` owned by `wpa_supplicant`. Remove custom `ctrl_interface` overrides that the daemon cannot write to.
Use `networking.wireless.userControlled` in place of `networking.wireless.userControlled.enable` and the dedicated `wpa_supplicant` group in place of `networking.wireless.userControlled.group`. NetworkManager now relies on this module for its supplicant, so drop explicit `networking.wireless.enable = false;` when using NetworkManager with that backend.

### wpa_supplicant defaults and service instances (21.11)

*Batch: nixos-release-notes-part-005.*

The module enables WPA3, 802.11r and low-signal scanning by default. Override authentication for an individual network with `networking.wireless.networks.<name>.authProtocols` and check per-interface units such as `wpa_supplicant-wlan0` when multiple interfaces are declared.

### wpa_supplicant secrets file (24.11)

*Batch: nixos-release-notes-part-002.*

Replace `networking.wireless.environmentFile` with `networking.wireless.secretsFile` and update secret references to the new wpa_supplicant syntax.

### Yggdrasil private key loading

*Batch: nixos-26.05.*

Replace `services.yggdrasil.configFile` with `services.yggdrasil.settings` and replace `persistentKeys` or inline `settings.PrivateKey` with `settings.PrivateKeyPath`. Store the existing key as a root-readable PKCS #8 PEM file to preserve the node's address.

## Users, authentication, SSH, and security

### AppArmor policy state (25.05)

*Batch: nixos-release-notes-part-002.*

Replace `security.apparmor.policies.<name>.enable` and `.enforce` with the single tristate option `security.apparmor.policies.<name>.state`.

### Declarative user type and group (21.05–21.11)

*Batch: nixos-release-notes-part-005.*

From 21.05, declare either `isNormalUser` or `isSystemUser` for each user unless the user has an explicit UID below 500. From 21.11, `.group` loses its `nogroup` default, so declare the primary group for out-of-tree system users.

```nix
{
  users.groups.example = { };
  users.users.example = {
    isSystemUser = true;
    group = "example";
  };
}
```

### Diffie–Hellman parameter paths (18.09)

*Batch: nixos-release-notes-part-006.*

Set `security.dhparams.stateless = true;` to generate parameters in the Nix store. Services should read `config.security.dhparams.params.<name>.path` for either storage mode and let users choose the default size via `security.dhparams.defaultBitSize`.

```nix
{ config, ... }: {
  security.dhparams.params.example = { };
  environment.etc."example.conf".text = ''
    dhparams = ${config.security.dhparams.params.example.path}
  '';
}
```

### Firejail wrappers on the system path (18.09)

*Batch: nixos-release-notes-part-006.*

Enable `programs.firejail` and set `wrappedBinaries` to an attribute set mapping names to executables on this release. The wrapper is installed under each specified name on the global path.

```nix
{
  programs.firejail = {
    enable = true;
    wrappedBinaries.firefox = "${lib.getBin pkgs.firefox}/bin/firefox";
  };
}
```

### Glibc nscd cache defaults (19.03)

*Batch: nixos-release-notes-part-006.*

The glibc nscd service disables `passwd` and `group` caching and negative host caching by default. Set `services.nscd.config` explicitly when a deployment requires those caches.

### GNOME session and SSH agent changes

*Batch: nixos-25.11.*

GNOME 49 removes the X11 session and runs X11 applications through XWayland. Its SSH agent moves to `services.gnome.gcr-ssh-agent.enable`, which defaults to the value of `services.gnome.gnome-keyring.enable`.

### Installer SSH access (20.09)

*Batch: nixos-release-notes-part-005.*

Installation media enable `sshd` by default. Set a password or install an SSH key for `root` or `nixos` before connecting remotely.

### Kanidm component options (26.05)

*Batch: nixos-release-notes-part-001.*

Move `enableServer`, `enableClient`, and `enableUnix` to `server.enable`, `client.enable`, and `unix.enable` under `services.kanidm`, and move the corresponding settings to `<component>.settings`. Set `services.kanidm.unix.sshIntegration = true;` to use Kanidm-managed SSH keys.

### Kerberos module settings (24.05)

*Batch: nixos-release-notes-part-003.*

Use `security.krb5.enable` and `security.krb5.package` to select the Kerberos module and package, and move the Kerberos configuration into `security.krb5.settings`.

### Kerberos-enabled OpenSSH packages (24.11)

*Batch: nixos-release-notes-part-002.*

The default `openssh` and `openssh_hpn` builds drop Kerberos and GSSAPI support. Select `pkgs.opensshWithKerberos` or `pkgs.openssh_hpnWithKerberos` where needed, for example through `programs.ssh.package` for the client.

### LDAP bind password files (19.03)

*Batch: nixos-release-notes-part-006.*

Replace `users.ldap.bind.password` with `users.ldap.bind.passwordFile`. Make that file and any file set by `users.ldap.daemon.rootpwmodpwFile` readable by the `nslcd` user.

### Legacy OpenSSH key files and MAC defaults (23.05)

*Batch: nixos-release-notes-part-004.*

The SSH modules no longer read `/etc/ssh/ssh_known_hosts2` or `~/.ssh/authorized_keys2`, so move keys to the corresponding files without the `2` suffix. If a client requires a MAC removed from the defaults, such as `"hmac-sha2-256"`, include it alongside the other algorithms you need in `services.openssh.settings.Macs`.

### NSS lookup dispatcher (22.11–23.05)

*Batch: nixos-release-notes-part-004.*

`services.nscd.enableNsncd` opts into the non-caching NSS dispatcher on 22.11 and defaults to true on 23.05. Set it to false on 23.05 if you need to fall back to glibc's `nscd`.

### OpenLDAP backend migration (22.05)

*Batch: nixos-release-notes-part-004.*

OpenLDAP 2.6 removes the `bdb`, `hdb`, `ndb`, and `shell` backends. Export affected databases with `slapcat -n 1` before upgrading, update `services.openldap.settings` for the replacement backend before reimporting, and change any `olcModuleLoad` entry for `pw-argon2` to `argon2`.

### OpenLDAP online configuration (21.05)

*Batch: nixos-release-notes-part-005.*

Migrate `services.openldap.extraConfig` and `.extraDatabaseConfig` to OLC configuration. If retaining `configDir`, set `olcPidFile` to `/run/slapd/slapd.pid` in that configuration.

### OpenSSH settings and host key generation

*Batch: nixos-26.05.*

Set `services.openssh.settings.AcceptEnv` to a list of strings such as `[ "LANG" "LC_*" ]` and move `services.openssh.banner` to `services.openssh.settings.Banner`. Use `services.openssh.generateHostKeys = true;` to create host keys even with the daemon disabled, or `services.openssh.enableRecommendedAlgorithms = false;` to use upstream algorithm defaults.

### PAM account and password module controls (19.03)

*Batch: nixos-release-notes-part-006.*

The `pam_unix` account entry uses `required`, so subsequent account modules run even when local verification succeeds. Its password entry uses `sufficient`, allowing a later password module such as `pam_ldap` to handle a password change when the local entry cannot.

### PAM authentication with an SSH agent (24.05)

*Batch: nixos-release-notes-part-003.*

Replace `security.pam.enableSSHAgentAuth` with `security.pam.sshAgentAuth.enable`. Put trusted keys in the per-user files matching `/etc/ssh/authorized_keys.d/%u` or set `security.pam.sshAgentAuth.authorizedKeysFiles` explicitly, and ensure `services.openssh.authorizedKeysFiles` is nonempty.

### PAM services for screen lockers

*Batch: nixos-25.05.*

The PAM services for `i3lock` and `i3lock-color`, `vlock`, `xlock`, and `xscreensaver` now depend on `programs.i3lock.enable`, `console.enable`, `services.xserver.enable`, and `services.xscreensaver.enable`, respectively. To enable one directly, use its PAM service option, for example `security.pam.services.xlock.enable = true;`.

### Quarkus-based Keycloak configuration (22.05)

*Batch: nixos-release-notes-part-004.*

Move WildFly-specific `extraConfig` and `frontendUrl` to `services.keycloak.settings`, where ports are integers and the default context path is `/`. Preserve `/auth` explicitly for clients that use it, as in this reverse-proxy migration.

```nix
services.keycloak.settings = {
  hostname = "keycloak.example.com";
  http-port = 8080;
  http-relative-path = "/auth";
  proxy = "edge";
};
```

### Removing declarative users in mutable mode (14.12)

*Batch: nixos-release-notes-part-006.*

With `users.mutableUsers = true;`, removing a previously declared user from the configuration now removes the corresponding account on rebuild. With mutable mode disabled, omitted UIDs and GIDs can be allocated automatically.

### Required security wrapper attributes (21.11)

*Batch: nixos-release-notes-part-005.*

Set `owner`, `group`, and the appropriate `setuid` or `setgid` flag explicitly for privileged programs declared under `security.wrappers`.

### Retiring weak password hashes (22.11–23.05)

*Batch: nixos-release-notes-part-004.*

NixOS 22.11 warns about password hashes that 23.05 removes from `crypt(3)` support. Before upgrading, use `mkpasswd` to replace weak `users.users.<name>.hashedPassword` values with yescrypt hashes, reset interactively managed passwords with `passwd`, and check applications that also use `crypt(3)`, such as Apache Basic Auth and Dovecot.

### SSH host keys and the initial state-version gate (15.09)

*Batch: nixos-release-notes-part-006.*

DSA and ECDSA host keys are disabled by default for new installations. The new `system.stateVersion` option preserves the earlier host-key defaults at `"14.12"` for upgrades that still rely on those keys.

### Subordinate UID reallocation

*Batch: nixos-25.05.*

Activation warns if it reallocates overlapping subordinate UID ranges. If a workload used the old ranges, such as a rootless container, update ownership on the affected files.

### System CA bundle for modules (25.05)

*Batch: nixos-release-notes-part-002.*

Use the read-only `config.security.pki.caBundle` to give a service the system trust bundle. NixOS services that require a root CA bundle now use this option.

### User lingering ownership

*Batch: nixos-25.11.*

`users.users.<name>.linger` now defaults to `null`, leaving that account's lingering state to `loginctl` unless explicitly configured. Set `users.manageLingering = false;` to disable declarative lingering management for the system.

## Systemd units, dependencies, and service lifecycle

### Dependencies on individual NixOps keys (19.09)

*Batch: nixos-release-notes-part-006.*

Services such as Dovecot, NSD and httpd stop waiting on `keys.target` by default. Pull in the unit for each key a service needs and order the service after it.

```nix
{
  systemd.services.httpd = {
    requires = [ "tls-key.service" ];
    after = [ "tls-key.service" ];
  };
}
```

### Disk-backed systemd unit search paths (21.05)

*Batch: nixos-release-notes-part-005.*

Systemd stops reading `/etc/systemd-mutable/system` by default. Add the directory to `boot.extraSystemdUnitPaths` for a configuration that uses it.

### Dovecot systemd overrides (25.11)

*Batch: nixos-release-notes-part-001.*

Move unit overrides to `systemd.services.dovecot`. The old `dovecot2.service` name is an alias for `dovecot.service`.

### Nix daemon scheduling options (21.11)

*Batch: nixos-release-notes-part-005.*

Replace `nix.daemonNiceLevel` with `nix.daemonCPUSchedPolicy`. Replace `nix.daemonIONiceLevel` with `nix.daemonIOSchedClass` and `nix.daemonIOSchedPriority`.

### Packaged systemd generators (19.09)

*Batch: nixos-release-notes-part-006.*

Move generator packages from `systemd.generator-packages` to `systemd.packages`. That option now installs packaged generators and shutdown scripts as well as units.

### Post-resume hooks (26.05)

*Batch: nixos-release-notes-part-001.*

Replace dependencies on the removed `post-resume.target` with a service that is ordered before and kept active through `sleep.target` and runs the resume hook in `ExecStop=`. [systemd.special(7)](https://www.freedesktop.org/software/systemd/man/systemd.special.html)

### Service chroot confinement (19.03)

*Batch: nixos-release-notes-part-006.*

The `systemd.services.<name>.confinement` options can run a service inside a chroot populated with the store paths in its runtime closure.

### Service triggers for local files (24.05)

*Batch: nixos-release-notes-part-003.*

File paths in `systemd.services.<name>.restartTriggers` and `reloadTriggers` are copied individually into the Nix store. A trigger such as `restartTriggers = [ ./config.txt ];` now follows changes to that file's contents in both flake and non-flake configurations.

### ShellCheck for NixOS systemd scripts (24.11)

*Batch: nixos-release-notes-part-002.*

`systemd.enableStrictShellChecks = true;` makes ShellCheck warnings and errors fail the build for scripts generated from service options such as `script` and `preStart`. The setting excludes raw `ExecStart`-style directives, and `systemd.services.<name>.enableStrictShellChecks` overrides it per unit.

### Systemd drop-ins for packaged units (22.11)

*Batch: nixos-release-notes-part-004.*

Set `overrideStrategy = "asDropin";` on a service, socket, or other systemd unit to generate a drop-in for a main unit file supplied externally, such as one from `systemd.packages`.

### Systemd manager and logind settings

*Batch: nixos-25.11.*

Move raw manager settings from `systemd.extraConfig` and `boot.initrd.systemd.extraConfig` to `systemd.settings.Manager` and `boot.initrd.systemd.settings.Manager`, respectively. The old watchdog fields `runtimeTime`, `device`, `rebootTime`, and `kexecTime` become `RuntimeWatchdogSec`, `WatchdogDevice`, `RebootWatchdogSec`, and `KExecWatchdogSec` under `systemd.settings.Manager`.
Set individual `*Accounting` settings there in place of `systemd.enableCgroupAccounting`. Move `services.logind.extraConfig` entries to `services.logind.settings.Login`.

### Systemd sleep and coredump settings

*Batch: nixos-26.05.*

Move raw `systemd.sleep.extraConfig` and `systemd.coredump.extraConfig` to the structured `systemd.sleep.settings.Sleep` and `systemd.coredump.settings.Coredump` tables. For example, use `systemd.coredump.settings.Coredump.Storage = "journal";`.

### systemd unit options with mixed scalar and list definitions (24.05)

*Batch: nixos-release-notes-part-003.*

A `unitOption` with any list definition now lifts scalar definitions into singleton lists, allowing multiple modules to contribute values. For example, a scalar `serviceConfig.ExecStartPre` and a list-valued definition can merge into multiple pre-start commands.

### Systemd units in imperative profiles (26.05)

*Batch: nixos-release-notes-part-001.*

Systemd no longer discovers units installed through `nix-env -i`. Declare the unit in the system configuration or expose packaged system units through `systemd.packages`.

### systemd-oomd policy and user slices (24.05)

*Batch: nixos-release-notes-part-003.*

Rename `systemd.oomd.enableUserServices` to `systemd.oomd.enableUserSlices`. The module drops its swap policy and sets an 80% memory-pressure threshold for `system.slice`, `user-.slice`, and user-owned slices.

## Desktop, hardware, console, and printing

### Additional locales and their character sets

*Batch: nixos-25.05.*

Use `i18n.extraLocales` for extra locales. `i18n.defaultCharset` and `i18n.localeCharsets` configure character sets. A manually maintained `i18n.supportedLocales` now warns if it omits a locale requested by `i18n.defaultLocale`, `i18n.extraLocales`, or `i18n.extraLocaleSettings`.

### AMD GPU overdrive (25.11)

*Batch: nixos-release-notes-part-001.*

Move GPU overclock enablement from `programs.corectrl.gpuOverclock.enable` or `programs.tuxclocker.enableAMD` to `hardware.amdgpu.overdrive.enable`. Set `hardware.amdgpu.overdrive.ppfeaturemask` to customize the driver feature mask.

### Console option namespace (20.03)

*Batch: nixos-release-notes-part-005.*

Move `i18n.consoleFont`, `consoleKeyMap`, `consoleColors`, `consolePackages` and `consoleUseXkbConfig` to `console.font`, `.keyMap`, `.colors`, `.packages` and `.useXkbConfig`. Move `boot.earlyVconsoleSetup` and `boot.extraTTYs` to `console.earlySetup` and `console.extraTTYs`.

### Console shortcut to rescue mode (25.11)

*Batch: nixos-release-notes-part-001.*

The kernel keyboard request target is unset by default. Restore the console shortcut to rescue mode with `systemd.targets.rescue.aliases = [ "kbrequest.target" ];`.

### Declarative ALSA configuration (25.05)

*Batch: nixos-release-notes-part-002.*

On ALSA-only systems, set `hardware.alsa.enable = true;` to configure default capture and playback devices, card aliases, and volume controls declaratively.

### Default libraries for nix-ld (24.05)

*Batch: nixos-release-notes-part-003.*

`programs.nix-ld.libraries` now merges extra libraries with the base set. Clear the base set with `programs.nix-ld.libraries = lib.mkForce [];` or supply your complete library list to `lib.mkForce`.

### Device-tree overlay compatibility (24.11)

*Batch: nixos-release-notes-part-002.*

`hardware.deviceTree.overlays` applies an overlay if at least one full string in its `compatible` list equals a string in the device tree's list. For example, `"foo"` matches `[ "foo" "bar" ]` and fails to match `[ "foobar" ]`.

### Display manager virtual terminal

*Batch: nixos-25.11.*

Display managers now reserve tty1 and no longer accept a VT override. With a display manager enabled, `getty@tty1.service` stays off even when booting into `multi-user.target`.

### GNOME core applications and extensions (25.05)

*Batch: nixos-release-notes-part-002.*

Rename `services.gnome.core-utilities.enable` to `services.gnome.core-apps.enable`. Add `pkgs.gnome-shell-extensions` to `services.xserver.desktopManager.gnome.sessionPath` if you rely on the bundled GNOME Classic extensions, which are no longer installed by default.

### Less input preprocessing (25.05)

*Batch: nixos-release-notes-part-002.*

`programs.less.lessopen` now defaults to `null`. Restore preprocessing by setting it to `''|${lib.getExe' pkgs.lesspipe "lesspipe.sh"} %s''`.

### MinIO data directories and admin console (21.05–21.11)

*Batch: nixos-release-notes-part-005.*

In 21.05, `services.minio.dataDir` becomes a list of paths, even for one directory. In 21.11, `services.minio.consoleAddress` controls the web UI listener and defaults to `":9001"`, so permit access to the console port in the firewall if remote administration requires it.

### NVIDIA driver branches and module output

*Batch: nixos-26.05.*

Select the driver branch with `hardware.nvidia.branch`, or override it with `hardware.nvidia.package`. The package set exposes `production`, `new_feature`, and `beta` as distinct branches. For older GPUs that require the 580 driver, set `hardware.nvidia.package = config.boot.kernelPackages.nvidiaPackages.legacy_580;`. The proprietary kernel modules now live in `nvidia_x11.mod` and module options go in `hardware.nvidia.moduleParams` for modprobe.

### PipeWire configuration drop-ins (23.05)

*Batch: nixos-release-notes-part-004.*

Replace `services.pipewire.config` with JSON drop-ins under `/etc/pipewire/<config filename>.d/` and move changed properties and added modules or rules into those files. To remove an upstream module, use its disabling property when available, such as `module.x11.bell`, or supply a full replacement for the affected configuration file. [PipeWire migration examples](https://nixos.org/manual/nixos/stable/release-notes#sec-release-23.05-migration-pipewire)

```nix
environment.etc."pipewire/pipewire.conf.d/99-custom.conf".text = builtins.toJSON {
  "context.properties"."module.x11.bell" = "false";
};
```

### PulseAudio module namespace (25.05)

*Batch: nixos-release-notes-part-002.*

Move settings from `hardware.pulseaudio` to `services.pulseaudio`. The old namespace still works with a warning in 25.05.

### Sound option removal (24.11)

*Batch: nixos-release-notes-part-002.*

Replace the removed `sound` options with sound-server settings or, on ALSA-only systems, set `hardware.alsa.enablePersistence = true;` to retain volumes and put the former `sound.extraConfig` in `environment.etc."asound.conf".text`. Load `snd_pcm_oss` through `boot.kernelModules` if an application still needs OSS emulation. [Media-key and sound migration](https://nixos.org/manual/nixos/stable/release-notes#sec-release-24.11-migration-sound)

## Databases, caches, and storage services

### Declarative MySQL users and databases (17.09)

*Batch: nixos-release-notes-part-006.*

`services.mysql.ensureDatabases` and `services.mysql.ensureUsers` add resources without deleting any when declarations are removed. Ensured users authenticate over a Unix socket as the identically named operating-system user. An existing password-only MySQL root account needs socket-authenticated administrative access before these options can be used.

### Declarative PostgreSQL database ownership (23.11–24.05)

*Batch: nixos-release-notes-part-003.*

The `ensurePermissions` field in `services.postgresql.ensureUsers` was deprecated in 23.11 and removed in 24.05. Use `ensureDBOwnership` when the declared database and its local owner have the same name, and manage finer-grained grants separately.

```nix
services.postgresql.ensureDatabases = [ "app" ];
services.postgresql.ensureUsers = [ { name = "app"; ensureDBOwnership = true; } ];
```

### Memcached Unix socket (18.03)

*Batch: nixos-release-notes-part-006.*

Replace the custom-path `services.memcached.socket` option with `services.memcached.enableUnixSocket = true;` and point clients to `/run/memcached/memcached.sock`.

### MongoDB initial superuser (25.05)

*Batch: nixos-release-notes-part-002.*

Replace `services.mongodb.initialRootPassword` with `services.mongodb.initialRootPasswordFile`. With authentication enabled, initialization uses `mongosh`, which you can select with `services.mongodb.mongoshPackage`.

### MySQL 8.0 package removal (26.05)

*Batch: nixos-release-notes-part-001.*

Migrate instances pinned to `pkgs.mysql80` to `pkgs.mysql84` or MariaDB using the database's upgrade procedure.

### MySQL backup scheduling (17.09)

*Batch: nixos-release-notes-part-006.*

Replace `services.mysqlBackup.period` with `services.mysqlBackup.calendar`, using systemd calendar syntax. Backups run as the `mysqlbackup` system account by default and can be tested with `systemctl start mysql-backup`.

### MySQL service account on upgrade (20.09)

*Batch: nixos-release-notes-part-005.*

The service starts as `services.mysql.user` (default `mysql`), so provision that identity as a socket-authenticated database administrator before upgrading an existing database. Use `unix_socket` for MariaDB or `auth_socket` for MySQL and substitute the configured user if it differs.

```sql
CREATE USER IF NOT EXISTS 'mysql'@'localhost' IDENTIFIED WITH unix_socket;
GRANT ALL PRIVILEGES ON *.* TO 'mysql'@'localhost' WITH GRANT OPTION;
```

### Nextcloud Redis and notify_push defaults

*Batch: nixos-25.11.*

`services.nextcloud.configureRedis` now defaults to `true` for file-lock caching. Enabling `services.nextcloud.notify_push.enable` installs the app declaratively and disables the app store by default through `services.nextcloud.appstoreEnable`.

### PgBouncer settings (24.11)

*Batch: nixos-release-notes-part-002.*

Move PgBouncer module configuration into the freeform `services.pgbouncer.settings` tree. The systemd unit supports configuration reloads without restarting PgBouncer.

### PostgreSQL and encryption requirements for GitLab

*Batch: nixos-25.05.*

GitLab 18 requires PostgreSQL 16 or newer. Also supply the three new `services.gitlab` options `activeRecordPrimaryKeyFile`, `activeRecordDeterministicKeyFile`, and `activeRecordSaltFile` before upgrading.

### PostgreSQL configuration checked in builds (20.09)

*Batch: nixos-release-notes-part-005.*

The generated PostgreSQL configuration is now syntax-checked at build time. Set `services.postgresql.checkConfig = false;` if it references a file unavailable inside the build sandbox.

### PostgreSQL data directory and administrator (20.09)

*Batch: nixos-release-notes-part-005.*

The service expects `/var/lib/postgresql/${cfg.package.psqlSchema}` and the `postgres` superuser regardless of state version. On installations with `system.stateVersion` at 17.03 or earlier, keep the old data location with `services.postgresql.dataDir = "/var/db/postgresql";` if that is where the cluster resides, and use `CREATE ROLE postgres LOGIN SUPERUSER;` if the expected role is missing.

### PostgreSQL package names and sockets (19.03–19.09)

*Batch: nixos-release-notes-part-006.*

In 19.03, change versioned package attributes such as `pkgs.postgresql96` to `pkgs.postgresql_9_6`. In 19.09, clients configured with an explicit Unix socket directory must use `/run/postgresql` in place of `/tmp`.

### PostgreSQL version and service readiness

*Batch: nixos-25.11.*

PostgreSQL 17 is the default with `system.stateVersion` at 25.11 or later. Order database-writing services after `postgresql.target` and pull it in as a dependency so PostgreSQL is writable and the initialization and ensure scripts have finished.

```nix
systemd.services.my-app = {
  requires = [ "postgresql.target" ];
  after = [ "postgresql.target" ];
};
```

### Redis service instances and persistence (22.05–22.11)

*Batch: nixos-release-notes-part-004.*

Applications can use named `services.redis.servers.<name>` instances, which default to a Unix socket at `/run/redis-<name>/redis.sock` accessible to the `redis-<name>` group. Legacy settings map to the unnamed instance with its loopback TCP listener, and starting in 22.11 setting `save = [ ];` on an instance disables RDB snapshots.

### State-gated MySQL data directory (17.09)

*Batch: nixos-release-notes-part-006.*

The default `services.mysql.dataDir` changes from `/var/mysql` to `/var/lib/mysql` when `system.stateVersion` is 17.09 or later. Preserve the existing state version or set the data directory explicitly when the database still lives at the old path.

### Synapse PostgreSQL provisioning (20.03)

*Batch: nixos-release-notes-part-005.*

The Synapse module stops automatically provisioning PostgreSQL because the database must use `LC_COLLATE` and `LC_CTYPE` of `C`. Explicitly enable `services.postgresql.enable` if the old module was enabling your local PostgreSQL instance, and configure the database yourself for a fresh deployment.

### TimescaleDB upgrade SQL (25.05)

*Batch: nixos-release-notes-part-002.*

Run the linked hypertable foreign-key fix after `ALTER EXTENSION` when upgrading TimescaleDB. TimescaleDB 2.16 drops PostgreSQL 13 support. [Upgrade SQL](https://github.com/timescale/timescaledb-extras/blob/master/utils/2.15.X-fix_hypertable_foreign_keys.sql)

## Nextcloud data, configuration, and upgrades

### Nextcloud 16 through 21 upgrade path (20.03–21.11)

*Batch: nixos-release-notes-part-005.*

For installations coming from NixOS 19.09, apply Nextcloud 17 before 18 on 20.03, where the versioned packages and `services.nextcloud.package` replaced generic `pkgs.nextcloud` selection. Finish the 18→19→20→21 upgrades one major at a time with the versioned packages, and complete the Nextcloud 20 step before moving to 21.11, which removes `pkgs.nextcloud20`.

### Nextcloud 24 through 26 upgrade path (22.05–23.05)

*Batch: nixos-release-notes-part-004.*

NixOS 22.05 defaults to Nextcloud 24, and 22.11 defaults to Nextcloud 25 starting at state version 22.11. On 23.05, state version 22.11 still selects 25, while 23.05 and later select 26, so when upgrading an instance from 24 to 26, finish the intermediate upgrade with `services.nextcloud.package = pkgs.nextcloud25;` before selecting 26.

### Nextcloud 27 through 29 upgrade path (23.11–24.05)

*Batch: nixos-release-notes-part-003.*

On 23.11, the module defaults to Nextcloud 26 for state version 23.05 and 27 starting at 23.11. The 24.05 release removes `pkgs.nextcloud26` and defaults to 27 for state version 23.11 and 29 starting at 24.05, so pin `services.nextcloud.package = pkgs.nextcloud28;` for the intermediate upgrade from 27 to 29.

### Nextcloud 32 upgrade path

*Batch: nixos-25.11.*

With no explicit `services.nextcloud.package`, 25.11 selects `pkgs.nextcloud32` for `system.stateVersion >= "25.05"` and `pkgs.nextcloud31` for state version 24.11. Complete the migration to v31 before selecting v32 when upgrading from v30, which was removed from this release.

### Nextcloud 33 upgrade path

*Batch: nixos-26.05.*

`pkgs.nextcloud33` is the default from `system.stateVersion` 26.05, while state version 25.11 defaults to `pkgs.nextcloud32`. To upgrade a v31 instance, run the v32 upgrade with `services.nextcloud.package = pkgs.nextcloud32;` before selecting v33. The v31 package has been removed.

### Nextcloud app source hashes (24.11)

*Batch: nixos-release-notes-part-002.*

`fetchNextcloudApp` now hashes the downloaded archive through `fetchurl`, so regenerate existing hashes or set `unpack = true;` to retain the previous unpacked hashing behavior.

### Nextcloud credentials in maintenance commands

*Batch: nixos-25.05.*

`nextcloud-occ` now uses systemd credentials. Run it as root or with `$CREDENTIALS_DIRECTORY` set. Running it as the `nextcloud` user alone no longer provides access to the credentials.

### Nextcloud local database authentication (23.05)

*Batch: nixos-release-notes-part-004.*

`services.nextcloud.database.createLocally` now uses socket authentication, so unset `services.nextcloud.config.dbpassFile` and `services.nextcloud.config.dbhost` for a module-managed database. If you need password authentication with a local database, manage it separately with `services.mysql`.

### Nextcloud major upgrades

*Batch: nixos-25.05.*

Set `services.nextcloud.package` explicitly during upgrades and proceed one major version at a time. When coming from 29, set `services.nextcloud.package = pkgs.nextcloud30;` and complete that upgrade before selecting `pkgs.nextcloud31`. Set `services.nextcloud.config.dbtype` explicitly for your database since it no longer defaults to SQLite.

### Nextcloud PHP option overrides (23.11)

*Batch: nixos-release-notes-part-003.*

Setting an individual `services.nextcloud.phpOptions` key now preserves the other defaults, for example `services.nextcloud.phpOptions."opcache.interned_strings_buffer" = "23";`. Use `lib.mkForce` on the whole attribute set to replace every default, including the limits derived from `services.nextcloud.maxUploadSize`.

### Nextcloud server-side encryption and OpenSSL (22.11)

*Batch: nixos-release-notes-part-004.*

For state versions before 22.11, Nextcloud's PHP OpenSSL extension retains OpenSSL 1.1 for access to files encrypted with older ciphers. Set `services.nextcloud.enableBrokenCiphersForSSE = false;` to use OpenSSL 3 if you do not depend on those ciphers.

### Nextcloud settings and database port (24.05)

*Batch: nixos-release-notes-part-003.*

Move `logLevel`, `logType`, `defaultPhoneRegion`, `overwriteProtocol`, `skeletonDirectory`, `globalProfiles`, `extraTrustedDomains`, and `trustedProxies` to `services.nextcloud.settings` under the keys `loglevel`, `log_type`, `default_phone_region`, `overwriteprotocol`, `skeletondirectory`, `"profile.enabled"`, `trusted_domains`, and `trusted_proxies`, respectively. Move the database port from `config.dbport` into `services.nextcloud.config.dbhost`, for example `"db.example.net:5433"`.

## Web servers, certificates, and proxies

### ACME account storage after upgrading (24.05)

*Batch: nixos-release-notes-part-003.*

The explicit production CA default for `security.acme.defaults.server` changes the account data directory, prompting a new account and certificate issuance. If a CAA record pins the existing account URL, set `security.acme.defaults.server = null;` to keep using its existing account data.

### ACME certificate readiness

*Batch: nixos-25.11.*

Initial self-signed certificates are always generated and `security.acme.preliminarySelfsigned` was removed. Use `acme-<certname>.service` when a service needs a syntactically valid certificate to start, and replace dependencies on `acme-finished-<certname>.target` with `acme-order-renew-<certname>.service` for issuance or renewal. System activation can finish before issuance or renewal completes.

### ACME renewal from a CSR (25.05)

*Batch: nixos-release-notes-part-002.*

Set `csr` and `csrKey` in the ACME certificate configuration to renew it from a certificate signing request.

### ACME transition to lego and group access (20.03–20.09)

*Batch: nixos-release-notes-part-005.*

The 20.03 switch to lego requires `security.acme.acceptTerms = true;` and `security.acme.email` or `security.acme.certs.<name>.email`, and reissues the certificates with fresh account and key material. DNS-01 uses `.dnsProvider` and `.credentialsFile` under the certificate, and from 20.09 the certificate runs under the `acme` user, so replace per-certificate `.user` settings with group-based access.

### Advertising HTTP/3 in Nginx (24.05)

*Batch: nixos-release-notes-part-003.*

Configure the `Alt-Svc` header explicitly on an HTTP/3 virtual host so clients can discover its QUIC listener. For example, add it to each applicable location, especially locations that already set response headers.

```nix
services.nginx.virtualHosts."example.com".locations."/".extraConfig = ''
  add_header Alt-Svc 'h3=":$server_port"; ma=86400';
'';
```

### Apache virtual hosts and service identity (20.03–20.09)

*Batch: nixos-release-notes-part-005.*

Define sites with the named `services.httpd.virtualHosts.<name>` attribute set from 20.03, which also makes `logPerVirtualHost` default to `true`. In 20.09, all httpd processes run as `services.httpd.user` and `.group`, so make TLS keys and configuration fragments readable by that identity. The default MPM becomes `event` and HTTP/2 defaults to enabled for virtual hosts.

### Automatic HTTPS for DokuWiki and WordPress (25.05)

*Batch: nixos-release-notes-part-002.*

The Caddy integrations for these modules enable automatic HTTPS. Move DokuWiki overrides from `services.caddy.virtualHosts."http://example.com"` to `services.caddy.virtualHosts."example.com"`, and set the latter's `hostName` to `"http://example.com"` for sites that must stay HTTP-only.

### Caddy configuration reloads (23.11)

*Batch: nixos-release-notes-part-003.*

Caddy now reloads by default when only its configuration changes. If you have disabled Caddy's admin API, set `services.caddy.enableReload = false;` so configuration changes restart the service.

### Caddy state directory layout (17.09)

*Batch: nixos-release-notes-part-006.*

Move the contents of the old `.caddy` subdirectory directly into the directory specified by `services.caddy.dataDir`. This lets the service find its existing state after upgrading.

### InvoicePlane HTTPS with Caddy (26.05)

*Batch: nixos-release-notes-part-001.*

`services.invoiceplane.webserver = "caddy";` now uses automatic HTTPS. Migrate overrides from `services.caddy.virtualHosts."http://example.com"` to `services.caddy.virtualHosts."example.com"`, and set the latter's `hostName` to `"http://example.com"` if HTTP-only service is required.

### Lifetime-based ACME renewal

*Batch: nixos-26.05.*

When `security.acme.defaults.validMinDays` is unset, renewal occurs after two thirds of a certificate's lifetime for certificates valid at least ten days, and after half its lifetime for shorter certificates.

### Multiple fcgiwrap instances (24.11)

*Batch: nixos-release-notes-part-002.*

Move existing `services.fcgiwrap` options under `services.fcgiwrap.instances.<name>`. Instances default to dynamic users and private Unix sockets, so configure socket ownership and mode to permit access from the web server.

### Nginx file permissions and paths (20.03–20.09)

*Batch: nixos-release-notes-part-005.*

Starting in 20.03, the Nginx master and workers run as `services.nginx.user` and `.group`, which need to read certificates, keys and included configuration. In 20.09 remove `services.nginx.stateDir`, use `/var/log/nginx` and `/var/cache/nginx`, and allow extra write directories through `systemd.services.nginx.serviceConfig.ReadWritePaths`. Serving files under home directories also requires a suitable `ProtectHome` setting.

### Nginx SSO secrets on disk

*Batch: nixos-25.11.*

The Nginx SSO module now generates its configuration in `/run`. Delete the old `/var/lib/nginx-sso/config.yaml` after upgrading to remove the copy containing secrets.

### Nginx upstream server header (25.11)

*Batch: nixos-release-notes-part-001.*

`services.nginx.recommendedProxySettings` now sends the proxy's own hostname as `X-Forwarded-Server`. Review upstream applications that depended on the incoming hostname in that header.

### Nginx virtual-host listeners (17.09)

*Batch: nixos-release-notes-part-006.*

Use `onlySSL` in place of `enableSSL` for HTTPS-only hosts, `forceSSL` to redirect HTTP to HTTPS, and `addSSL` to serve both protocols with the same configuration. If an old host sets both `enableSSL` and `forceSSL`, keep only `forceSSL`. Replace the virtual host's scalar `port` with `listen` for explicit address, port and SSL selections.

### Per-certificate ACME paths and units (19.09)

*Batch: nixos-release-notes-part-006.*

Read the certificate path from `config.security.acme.certs.<name>.directory`, a read-only subdirectory of `/var/lib/acme` that replaces `security.acme.directory`. The `acme-certificates.target` and the delay options `preDelay` and `activationDelay` are gone. Use the corresponding `acme-<name>.service` for dependencies, and use `requiredBy` on any prerequisite service that used a delay option.

```nix
{
  systemd.services.lighttpd = {
    requires = [ "acme-example.org.service" ];
    after = [ "acme-example.org.service" ];
  };
}
```

### Secret files for OAuth2 Proxy

*Batch: nixos-26.05.*

Replace `services.oauth2-proxy.clientSecret` and `services.oauth2-proxy.cookie.secret` with `services.oauth2-proxy.clientSecretFile` and `services.oauth2-proxy.cookie.secretFile` so secret values stay out of the store.

### Structured Varnish listeners (25.11)

*Batch: nixos-release-notes-part-001.*

Migrate `services.varnish.http_address` to `services.varnish.listen`, which represents the variations of Varnish's `-a` argument as structured configuration.

### Unprivileged uWSGI emperor (21.05)

*Batch: nixos-release-notes-part-005.*

Emperor mode now defaults to running as `uwsgi`. Use `services.uwsgi.capabilities` for additional capabilities, and set `immediate-uid` and `immediate-gid` on vassals that need a different identity.

### WordPress and DokuWiki virtual hosts (20.09–21.11)

*Batch: nixos-release-notes-part-005.*

DokuWiki switched to named instances in 20.09, with SSL and ACME requiring explicit configuration. In 21.11 put site definitions in `services.dokuwiki.sites` or `services.wordpress.sites` and select the server with the corresponding `.webserver` option. Both support `"nginx"` and `"caddy"`, and WordPress also supports `"httpd"`.

### WordPress plugins and themes (23.05)

*Batch: nixos-release-notes-part-004.*

The `wordpress` derivation drops its bundled plugins and themes. Declare any you rely on through `services.wordpress.sites.<name>.plugins` and `services.wordpress.sites.<name>.themes`, using attribute sets keyed by the desired installation names and packages from `pkgs.wordpressPackages.plugins` or `pkgs.wordpressPackages.themes`.

## Mail, chat, identity, and collaboration services

### Dovecot 2.4 and structured settings

*Batch: nixos-26.05.*

`pkgs.dovecot` points to the incompatible 2.4 release, and `services.dovecot2` accepts structured settings. For a deployment still on 2.3, the packages are `dovecot_2_3` and `dovecot_pigeonhole_0_5`.

### Dovecot mailbox declarations (20.09–21.05)

*Batch: nixos-release-notes-part-005.*

Convert mailbox lists to a named attribute set before 21.05, using each old `name` value as its key.

```nix
services.dovecot2.mailboxes.Junk.auto = "create";
```

### Forgejo dump retention

*Batch: nixos-25.11.*

`services.forgejo.dump.age` now defaults to `"4w"`. Set the retention explicitly before upgrading if you need to keep dumps older than four weeks.

### Forgejo secrets and default package (24.11)

*Batch: nixos-release-notes-part-002.*

Use `services.forgejo.secrets.mailer.PASSWD` in place of `services.forgejo.mailerPasswordFile`, supplying a credential file path at the corresponding key in the freeform `secrets` tree. `services.forgejo.package` now defaults to `pkgs.forgejo-lts`.

### GitLab maintenance commands (16.09–19.03)

*Batch: nixos-release-notes-part-006.*

Use `gitlab-run` and `gitlab-rake` for maintenance in place of the old GitLab `gitlab-runner` wrapper. From 19.03, regenerate `authorized_keys` with `sudo -u git -H gitlab-rake gitlab:shell:setup` if old entries still point into the Nix store.

### GitLab state path and runtime secrets (16.03–19.09)

*Batch: nixos-release-notes-part-006.*

In 16.03, rename `services.gitlab.stateDir` to `services.gitlab.statePath` and drop `satellitesDir`.

In 19.09, use runtime file paths in `services.gitlab.smtp.passwordFile`, `databasePasswordFile`, `initialRootPasswordFile`, and `secrets.{secretFile,dbFile,otpFile,jwsFile}` in place of the old literal secrets. Copy the existing values into the files and ensure the state directory and its parents are owned by root or the configured GitLab user.

### Matrix Synapse dependencies and workers (23.11)

*Batch: nixos-release-notes-part-003.*

`services.matrix-synapse.package` is now read-only and points to the wrapper with the selected `extras` and `plugins`, so use it when running a worker and overlay `matrix-synapse-unwrapped` for package changes. Set `services.matrix-synapse.workers` to declare workers and `services.matrix-synapse.configureRedisLocally = true;` to provision Redis locally.

### Mattermost 11 default

*Batch: nixos-26.05.*

`services.mattermost` now defaults to v11 and removes MySQL support, so migrate any remaining MySQL deployment to PostgreSQL first. The default user limit is now 250. The `pkgs.mattermost` override accepts `removeUserLimit` and `removeFreeBadge` for use with `services.mattermost.package`.

### Mattermost listener and state-version defaults

*Batch: nixos-25.05.*

Replace `services.mattermost.listenAddress` with `services.mattermost.host` and `.port`. With `system.stateVersion` at 25.05 or later, `preferNixConfig` defaults to `true`, so declarative settings take precedence over Admin Console edits even with `mutableConfig` enabled. Local database connections default to peer authentication for MySQL and PostgreSQL.

### Postfix integration for sender rewriting (25.11)

*Batch: nixos-release-notes-part-001.*

Enabling either SRS daemon configures the local Postfix instance automatically. Set `services.pfix-srsd.configurePostfix = false;` or `services.postsrsd.configurePostfix = false;` to manage the corresponding Postfix integration separately.

### Postfix parameter expansion (18.03)

*Batch: nixos-release-notes-part-006.*

Dollar signs in list-valued `services.postfix` options now reach Postfix verbatim, as they already did in string-valued options. Use `$$` where Postfix must treat a dollar sign literally.

### Postfix TLS configuration

*Batch: nixos-25.11.*

Replace the removed `services.postfix.sslCert` and `services.postfix.sslKey` options with `services.postfix.settings.main.smtpd_tls_chain_files` for server TLS and `services.postfix.settings.main.smtp_tls_chain_files` for client TLS.

### Prosody 13 module migration (25.11)

*Batch: nixos-release-notes-part-001.*

Replace `vcard_muc` with `muc_vcard` and move `http_upload` to `http_file_share` using the expanded `httpFileShare` options. Set `http_files_dir` and explicitly enable `http_files` if needed.

### Prosody module names and loading (18.03)

*Batch: nixos-release-notes-part-006.*

Rename `services.prosody.modules.httpserver` to `http_files` and `console` to `admin_telnet`. `withCommunityModules` now adds modules to `services.prosody.extraModules`, so use `withOnlyInstalledCommunityModules` for helpers that should only be installed.

### Stalwart module and state version

*Batch: nixos-26.05.*

Rename `services.stalwart-mail` to `services.stalwart` and set `services.stalwart.stateVersion` to the existing system's `system.stateVersion`. From state version 26.05, the account, data directory and tracer default to `stalwart:stalwart`, `/var/lib/stalwart` and `journal`, respectively. Older versions keep `stalwart-mail:stalwart-mail`, `/var/lib/stalwart-mail` and `stdout`.

### Stalwart state directory and storage (24.11)

*Batch: nixos-release-notes-part-002.*

Move `/var/lib/private/stalwart-mail` to `/var/lib/stalwart-mail` and give ownership of the tree to the new static `stalwart-mail` user. For `system.stateVersion` 24.11 or later, the module defaults to RocksDB for storage.

### Synapse configuration and media path (22.05)

*Batch: nixos-release-notes-part-004.*

Move homeserver settings into `services.matrix-synapse.settings` and use list-valued `bind_addresses` on listeners in place of `bind_address`. Keep secrets in YAML files referenced by quoted runtime paths in `services.matrix-synapse.extraConfigFiles`, and move existing files from `media` to `media_store` under the service data directory if you manually raise `system.stateVersion` to 22.05.

### Synapse database default (18.03)

*Batch: nixos-release-notes-part-006.*

Synapse defaults to PostgreSQL at `system.stateVersion` 18.03 or greater. For existing SQLite deployments adopting that default, migrate the database before switching. [Synapse SQLite migration](https://github.com/matrix-org/synapse/blob/master/docs/postgres.rst#porting-from-sqlite)

## Monitoring, logging, backups, and build services

### Borg backup hooks receive Bash arrays

*Batch: nixos-25.05.*

`services.borgbackup.jobs.<name>.extra*Args` variables are now Bash arrays inside hooks. In `preHook`, append each argument separately, for example `extraCreateArgs+=("--exclude" "/some/path")`.

### Buildkite agent instances (20.03)

*Batch: nixos-release-notes-part-005.*

Move `services.buildkite-agent` to `services.buildkite-agents.<name>` and replace `meta-data` with a `tags` attribute set of strings. Move `openssh.privateKeyPath` to `privateSshKeyPath` and remove `openssh.publicKeyPath`.

### Debug symbols from substituters (25.11)

*Batch: nixos-release-notes-part-001.*

Replace `services.nixseparatedebuginfod.enable` with `services.nixseparatedebuginfod2.enable` and list additional HTTPS caches in `services.nixseparatedebuginfod2.substituters`. For an SSH substituter, run debuginfod on the substituter and add its URL to `environment.debuginfodServers`.

### Grafana database encryption key (26.05)

*Batch: nixos-release-notes-part-001.*

The default for `services.grafana.settings.security.secret_key` was removed. Use Grafana variable expansion to supply the key outside the Nix store, and preserve the existing key or re-encrypt stored secrets when migrating a database. [Grafana key rotation](https://grafana.com/docs/grafana/latest/setup-grafana/configure-security/configure-database-encryption/#re-encrypt-secrets)

### Grafana settings and provisioning (22.11–23.05)

*Batch: nixos-release-notes-part-004.*

Move `extraOptions` entries to INI-style `services.grafana.settings`, for example `services.grafana.settings.security.admin_user = "operator";`. Put provisioning lists under `services.grafana.provision.datasources.settings.datasources` and `services.grafana.provision.dashboards.settings.providers`, and configure the listen address explicitly if Grafana must accept remote connections, since 23.05 restores the localhost-only default.

### Jenkins package list (26.05)

*Batch: nixos-release-notes-part-001.*

`services.jenkins.packages` defaults to an empty list. Add tools required by jobs explicitly, for example `services.jenkins.packages = [ pkgs.git ];`.

### Journal gateway defaults (25.11)

*Batch: nixos-release-notes-part-001.*

`services.journald.gateway.user` and `services.journald.gateway.system` now default to `false`. Enable each journal scope that the gateway should serve.

### Logrotate settings migration (22.05–22.11)

*Batch: nixos-release-notes-part-004.*

Move `services.logrotate.paths` and `services.logrotate.extraConfig` to `services.logrotate.settings`. The legacy options warn in 22.05 and are removed in 22.11.

### Multiple GitHub runners and service overrides (22.11)

*Batch: nixos-release-notes-part-004.*

Declare multiple runners under `services.github-runners.<name>` or keep a single runner under `services.github-runner`. Move service configuration overrides into the runner's `serviceOverrides`, for example `services.github-runners.build.serviceOverrides.SupplementaryGroups = [ "docker" ];`.

### OpenTelemetry Collector config validation (25.11)

*Batch: nixos-release-notes-part-001.*

The module validates store-backed configurations during the build by default. Set `services.opentelemetry-collector.validateConfigFile` explicitly to control validation.

### Prometheus exporter configuration and accounts (18.03–19.09)

*Batch: nixos-release-notes-part-006.*

From 18.03, configure exporters under `services.prometheus.exporters.<name>`. In 19.09 they run with `DynamicUser` by default, with dedicated accounts such as `node-exporter` and `postfix-exporter` for exporters that require a static identity. Update file access and group grants that assume the previous `nobody:nogroup` identity.

### Prometheus reloads and credential files (21.11)

*Batch: nixos-release-notes-part-005.*

Set `services.prometheus.enableReload = true;` to reload on configuration changes. Replace `services.prometheus.environmentFile` with Prometheus credential-file settings such as `basic_auth.password_file` or `authorization.credentials_file`.

### Promtail module removal (26.05)

*Batch: nixos-release-notes-part-001.*

Migrate configurations using `services.promtail` to `services.alloy` or `services.fluent-bit` for shipping logs to Loki.

### Restic backups from a command (25.11)

*Batch: nixos-release-notes-part-001.*

Set `services.restic.backups.<name>.command` to supply a command whose standard output is backed up through Restic's `--stdin-from-command` mode.

### Rsync daemon settings layout

*Batch: nixos-25.05.*

Put module sections in `services.rsyncd.settings.sections` and move `services.rsyncd.settings.global` to `services.rsyncd.settings.globalSection`.

### Slurm controller state and configuration (19.03)

*Batch: nixos-release-notes-part-006.*

`slurmctld` now runs as `slurm`, and `services.slurm.stateSaveLocation` defaults to `/var/spool/slurm`. Move the controller state or explicitly set its previous location and give the service user access. Set `services.slurm.nodeName` and `services.slurm.partitionName` as sets of strings.

### Slurm database password files (21.05)

*Batch: nixos-release-notes-part-005.*

Replace `services.slurm.dbdserver.storagePass` with `.storagePassFile` and move custom `.configFile` settings into `.extraConfig`. The module assembles the database daemon configuration at service startup to keep the password out of the store.

### Snapper subvolume settings (23.05)

*Batch: nixos-release-notes-part-004.*

Move each `services.snapper.configs` entry to Snapper's native keys. Replace `subvolume` with `SUBVOLUME` and convert `extraConfig` into attributes such as `ALLOW_USERS`.

```nix
services.snapper.configs.example = {
  SUBVOLUME = "/example";
  ALLOW_USERS = [ "alice" ];
};
```

## Application services and persistent data

### cgit export control

*Batch: nixos-26.05.*

When leaving cgit's Git HTTP backend enabled, explicitly set `services.cgit.<name>.gitHttpBackend.checkExportOkFiles` to choose whether exports require `git-daemon-export-ok`.

### Earlyoom service arguments (25.05)

*Batch: nixos-release-notes-part-002.*

Set each argument in `services.earlyoom.extraArgs` as a separate list element, for example `[ "--prefer" "spaced pat" ]`. The upstream service unit also isolates the filesystem, so review unit hardening such as `ProtectSystem` if a custom kill hook needs write access.

### ESPHome persistent state (26.05)

*Batch: nixos-release-notes-part-001.*

The service now runs as the static `esphome` user, and systemd migrates data from `/var/lib/private/esphome` to `/var/lib/esphome`. Update impermanence configurations to persist the new directory.

### Fail2ban structured jail options (23.11)

*Batch: nixos-release-notes-part-003.*

Replace `services.fail2ban.daemonConfig` with `services.fail2ban.daemonSettings` and `services.fail2ban.extraSettings` with `services.fail2ban.jails.DEFAULT.settings`. Jail entries can now use attribute sets for their settings and filters.

### Home Assistant Lovelace configuration (26.05)

*Batch: nixos-release-notes-part-001.*

Remove explicit `services.home-assistant.config.lovelace.mode` assignments. The module generates the `lovelace.dashboards` and `lovelace.resource_mode` entries required by the newer format.

### Homepage Dashboard allowed hosts (25.05)

*Batch: nixos-release-notes-part-002.*

Set `services.homepage-dashboard.allowedHosts` for hostnames used to access the dashboard. The module now requires it. [Allowed hosts documentation](https://gethomepage.dev/installation/#homepage_allowed_hosts)

### Homepage environment files (26.05)

*Batch: nixos-release-notes-part-001.*

Replace the former single-file option with a list, for example `services.homepage-dashboard.environmentFiles = [ "/run/secrets/homepage.env" ];`.

### Immich requires VectorChord

*Batch: nixos-26.05.*

VectorChord is always used and the database module's vector-extension toggles have been removed. Complete the migration and drop the pgvecto.rs extension from the database before upgrading.

### Immich VectorChord migration

*Batch: nixos-25.11.*

For Immich's module-managed PostgreSQL, `services.immich.database.enableVectorChord` controls the replacement for pgvecto-rs. The old extension is disabled by default in this release and can be controlled with `services.immich.database.enableVectors` during migration.

### Inspect and generate flake-based NixOS configurations

*Batch: nixos-25.05.*

`nixos-generate-config --flake` writes `flake.nix` alongside the system and hardware configuration. `nixos-option` now supports flake-based configurations, can descend into `attrsOf` and `listOf` submodules, and accepts `--show-trace`.

### IP-in-IP tunnels (25.11)

*Batch: nixos-release-notes-part-001.*

Use `networking.ipips` for IPv4-in-IPv6, IPv6-in-IPv6, or IPv4-in-IPv4 tunnels. Use `networking.sits` for IPv6-in-IPv4.

### Kafka structured configuration and KRaft (23.11)

*Batch: nixos-release-notes-part-003.*

Move broker properties under `services.apache-kafka.settings`, following the settings migration for existing clusters. The module now also supports running Kafka in KRaft mode. [Settings migration](https://nixos.org/manual/nixos/stable/#module-services-apache-kafka-migrating-to-settings) · [KRaft configuration](https://nixos.org/manual/nixos/stable/#module-services-apache-kafka-kraft)

### Kubo configuration and API socket (22.11–23.05)

*Batch: nixos-release-notes-part-004.*

On 22.11, migrate `services.ipfs` to `services.kubo` and move `extraConfig` to `settings`. On 23.05, removed settings revert to defaults and the HTTP API defaults to a Unix socket, so retain any settings you still need and configure `services.kubo.settings.Addresses.API` explicitly if a client requires TCP. [API address option](https://nixos.org/manual/nixos/stable/options#opt-services.kubo.settings.Addresses.API)

### Legacy 32-bit installation media (16.03)

*Batch: nixos-release-notes-part-006.*

For `i686-linux`, use the minimal ISO. This release stops providing graphical ISO and VirtualBox images for that platform.

### LXD module removal

*Batch: nixos-25.11.*

`virtualisation.lxd` was removed. Use `virtualisation.incus` for new deployments and follow the Incus data migration procedure for existing LXD installations.

### Miniflux externally managed databases (25.11)

*Batch: nixos-release-notes-part-001.*

A remaining `hstore` extension prevents Miniflux from starting. For an externally managed database, run `DROP EXTENSION IF EXISTS hstore;` in the Miniflux database.

### Mosquitto authentication plugins (26.05)

*Batch: nixos-release-notes-part-001.*

`services.mosquitto` now generates per-listener authentication and access control through the `password-file` and `acl-file` plugins. Custom `services.mosquitto.package` selections require Mosquitto 2.1 or later.

### Nested Traccar settings (25.11)

*Batch: nixos-release-notes-part-001.*

Convert flat `services.traccar.settings` keys to nested attributes manually. For example, `services.traccar.settings.loggerConsole` becomes `services.traccar.settings.logger.console`.

### NetBox state-version defaults (23.11–24.05)

*Batch: nixos-release-notes-part-003.*

On 23.11, the module defaults to NetBox 3.5 for state versions before 23.11 and to 3.6 otherwise. On 24.05, it defaults to 3.6 for state versions before 24.05 and to 3.7 otherwise, so select `services.netbox.package` explicitly when ready to run the automatic database migrations.

### Nix configuration validation (22.11)

*Batch: nixos-release-notes-part-004.*

`nix.checkConfig = false;` now disables the entire configuration check. Use `nix.checkAllErrors` to control the stricter error checking that the former option controlled.

### Nix store bind mount options

*Batch: nixos-25.11.*

Replace the removed `boot.readOnlyNixStore` option with `boot.nixStoreMountOpts` to control the bind mount options for `/nix/store`.

### Paperless management command and listener (25.05)

*Batch: nixos-release-notes-part-002.*

The `paperless-manage` command replaces the old link under `/var/lib/paperless`, switches to the service user automatically, and is exposed as a package at `services.paperless.manage`. Set `services.paperless.address` to an IP address because hostnames and Unix sockets are no longer accepted.

### Paperless to Paperless-ng (21.11)

*Batch: nixos-release-notes-part-005.*

Move the service to `services.paperless-ng`, set `extraConfig.PAPERLESS_OCR_LANGUAGE` to a string such as `"deu+eng"` in place of `ocrLanguages`, and recreate `PAPERLESS_CONSUME_MAIL_*` settings in the admin UI. After the first start, run `./paperless-ng-manage document_index reindex` as `paperless` from the data directory, `/var/lib/paperless` by default, and use the same script with `createsuperuser` if a login is needed.

### Per-listener Mosquitto settings (21.11)

*Batch: nixos-release-notes-part-005.*

The Mosquitto module now supports multiple listeners, each with its own configuration. Rewrite old single-listener `services.mosquitto` configurations before upgrading.

### Randomly encrypted swap parameters (23.05)

*Batch: nixos-release-notes-part-004.*

Set `cipher`, `keySize`, and `sectorSize` under a swap device's `randomEncryption` attributes to control the plain encryption device.

```nix
swapDevices = [{
  device = "/dev/disk/by-partlabel/swapspace";
  randomEncryption = {
    enable = true;
    cipher = "aes-xts-plain64";
    keySize = 512;
    sectorSize = 4096;
  };
}];
```

### Samba settings migration (24.11)

*Batch: nixos-release-notes-part-002.*

Move shares from `services.samba.shares` into `services.samba.settings`. Move global options such as `invalidUsers` and `securityType` to `settings.global."invalid users"` and `settings.global."security type"`, and use `winbindd.enable` and `nmbd.enable` in place of `enableWinbindd` and `enableNmbd`.

### Seerr module and data path

*Batch: nixos-26.05.*

Move `services.jellyseerr` configuration to `services.seerr` and update references to its systemd unit to `seerr.service`. From state version 26.05 the default data directory is `/var/lib/seerr/`. Older state versions keep `/var/lib/jellyseerr/config`.

### Source addresses for default routes (25.11)

*Batch: nixos-release-notes-part-001.*

Set `networking.defaultGateway.source` or `networking.defaultGateway6.source` to choose the preferred source address for the IPv4 or IPv6 default route, respectively.

### Syncthing data and configuration directories (16.03–19.03)

*Batch: nixos-release-notes-part-006.*

In 16.03, set `services.syncthing.dataDir` to the exact directory Syncthing wrote to, such as `/home/alice/.syncthing`. In 19.03 the module separates state and configuration into `services.syncthing.configDir`, which defaults to `/var/lib/syncthing/.config/syncthing`, leaving `dataDir` for synchronized data.

### Tandoor Recipes media directory (26.05)

*Batch: nixos-release-notes-part-001.*

The default layout places media in a separate subdirectory. Move existing media out of the data directory and set `services.tandoor-recipes.extraConfig.MEDIA_ROOT` to the new location. [Media migration](https://nixos.org/manual/nixos/stable/#module-services-tandoor-recipes-migrating-media)

### TaskChampion dynamic account (26.05)

*Batch: nixos-release-notes-part-001.*

`services.taskchampion-sync-server.dynamicUser` defaults to `true` from `system.stateVersion` 26.05. When enabling it on an existing installation, migrate `/var/lib/taskchampion-sync-server` to `/var/lib/private/taskchampion-sync-server`.

### TOML policies for angrr (26.05)

*Batch: nixos-release-notes-part-001.*

Replace `services.angrr.period`, `ownedOnly`, and `removeRoot` with policies in `services.angrr.settings` or reference an existing TOML file through `services.angrr.configFile`.

### Transmission download paths and RPC (20.09)

*Batch: nixos-release-notes-part-005.*

The service sandbox restricts alternate download directories, which can be made available with `systemd.services.transmission.serviceConfig.BindPaths = [ "/srv/downloads" ];`. RPC listens locally by default, so set `services.transmission.settings.rpc-bind-address` explicitly if administering it remotely.

### UniFi service directories (21.11)

*Batch: nixos-release-notes-part-005.*

Move custom `services.unifi.dataDir` contents to `/var/lib/unifi/data` and remove the option. Update tooling to use `/var/log/unifi` and `/run/unifi` for logs and runtime files.

### Vaultwarden names and existing data (21.11)

*Batch: nixos-release-notes-part-005.*

Move Bitwarden RS settings and overrides to `services.vaultwarden`, `pkgs.vaultwarden` and its matching package variants, and the `vaultwarden` service and `backup-vaultwarden` service and timer. The service user and group become `vaultwarden`, while existing data stays in `/var/lib/bitwarden_rs`.

### Vikunja 1.0 startup requirements (26.05)

*Batch: nixos-release-notes-part-001.*

CORS is enabled by default, so custom configurations must preserve `services.vikunja.settings.service.publicurl` or disable CORS. Relative SQLite paths now resolve under `service.rootpath`, and startup validates file storage and OAuth providers.

### Virtual-user configuration in vsftpd (26.05)

*Batch: nixos-release-notes-part-001.*

The module dropped automatic PAM setup. Deployments using `services.vsftpd.localUsers` need an explicit authentication setup, such as enabling `services.vsftpd.enableVirtualUsers` and supplying `services.vsftpd.userDbPath`.
