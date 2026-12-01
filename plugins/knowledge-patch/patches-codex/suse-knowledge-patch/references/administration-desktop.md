# Administration and Desktop

## Package update models

### Transactional Server operations

Leap 15.6 (`leap-15.6`).

The installer’s Transactional Server role requires at least 12 GB and mounts the Btrfs root read-only. Use `transactional-update` for package changes and reboot to activate the new snapshot. RPMs whose `%post` scripts write to `/var` or `/srv` are incompatible with this role.

```sh
transactional-update up
transactional-update pkg in PACKAGE
transactional-update pkg rm PACKAGE
```

Boot into the snapshot you want to keep and run `transactional-update rollback` to make it the default, or pass the target snapshot ID to `transactional-update rollback`.

The role updates and reboots daily by default between 03:30 and 05:00. Disable both actions with `systemctl disable --now transactional-update.timer rebootmgr.service`.

### Transactional update availability

SLES 16 migration (`sles-16-migration`).

Use SLE Micro for hosts that require transactional updates. SLES 16 requires standard package updates.

### Immutable Mode in the standard installer

Leap 16.1 (`2026-11-suse-linux-opensuse-release-notes`).

Boot the regular Leap 16.1 installation image and select **Immutable Mode** in Agama 24 for a read-only root filesystem with snapshot-based `transactional-update` updates. Immutable Mode replaces standalone Leap Micro and shares Leap's release lifecycle and maintenance updates.

### GNOME Software updates

SLES 16.0 (`16.0-rev-2026-08-04`).

GNOME Software supports online updates and detects transactional systems.

## Administration and service configuration

### Cockpit replaces YaST

Leap 16.0 (`leap-16.0-guide`).

Install the `cockpit` pattern for browser-based administration after YaST's removal. It includes `cockpit-packages` for searching, installing, and removing packages, while `cockpit-packagekit` can select individual packages to update.

### systemd configuration defaults

Leap 16.0 (`leap-16.0-guide`).

The packaged main configuration files moved to `/usr`, where package-supplied drop-ins can override them. Use drop-ins under `/etc` for local settings, for example in `/etc/systemd/coredump.conf.d/`.

### Overrides for defaults in `/usr/etc`

SLES 16 migration (`sles-16-migration`).

For services using this layout, place a complete override in `/etc` or use the service's `/etc` drop-in directory to augment the vendor defaults. A generated empty `/etc/ssh/sshd_config` can shadow the packaged file and disrupt SSH access.

### Legacy service controls and cgroups

Leap 16.0 (`leap-16.0-guide`).

Use native systemd units and `systemctl` in place of SysV `init.d` scripts and `rc<service>` commands, which were removed. Workloads that rely on cgroup v1 must migrate to cgroup v2.

### systemd 254 compatibility changes

SLES 15 SP6 (`sles-15-sp6-release-notes`).

`busctl capture` now writes pcapng, and `udevadm hwdb` is deprecated in favor of `systemd-hwdb`. Mount `/proc` before using `systemctl` in a chroot, review overlapping `hwdb` entries because `60-evdev.rules` now loads every matching modalias, and migrate `after-local` customizations to units for fresh deployments because only upgrades install the compatibility hook.

### Encrypted systemd credentials

SLES 15 SP6 (`sles-15-sp6-release-notes`).

The systemd update adds support for encrypted and authenticated service credentials.

### Effective limits in systemd

SLES 15 SP6 (`sles-15-sp6-release-notes`).

Use `EffectiveMemoryMax`, `EffectiveMemoryHigh`, and `EffectiveTasksMax` when inspecting the limits in effect for a session.

### SAP tuning migration

Leap 16.0 (`leap-16.0-guide`).

`saptune` replaces `sapconf` and applies base tuning when no SAP Notes or Solutions are already selected.

### Default tuning daemon

SLES 16.0 (`sles-16-release-notes`).

The `tuned` package is installed by default on SLES 16.0 and can apply system tuning dynamically.

### Fleet automation without Salt RPMs

SLES 16 migration (`sles-16-migration`).

SLES 16 hosts can be managed with Ansible or Multi-Linux Manager. Multi-Linux Manager uses Salt internally, while the SLES 16 distribution drops the Salt RPMs.

### WBEM removal

SLES 16 migration (`sles-16-migration`).

SLES 16 drops WBEM support, previously provided by the SBLIM packages. Replace WBEM-dependent monitoring and inventory integrations before migrating.

### Prometheus removal

SLES 16.0 (`16.0-rev-2026-08-04`).

SLES 16.0 removed its previously shipped unsupported Prometheus package.

## Desktop sessions and access

### Desktop sessions in the installer

Leap 16.0 (`leap-16.0-guide`).

The installer offers Wayland desktop variants only. Its experimental Xfce session uses `gtkgreet` with `greetd`, and the LXQt Wayland session and Xorg-based desktops can be installed manually after setup.

### Desktop welcome launcher

Leap 16.0 (`leap-16.0-guide`).

`opensuse-welcome-launcher` starts the desktop-specific greeter, such as `gnome-tour` or `plasma-welcome`. Remove the launcher package to suppress the greeter on managed systems.

### PipeWire migration

Leap 16.0 (`leap-16.0-guide`).

Upgrades should replace PulseAudio with PipeWire automatically, and the migration tool has a post-migration script for systems that miss the switch. If audio is missing, check whether `wireplumber-video-only-profile` is installed.

### IBus autostart in KDE Plasma

Leap 15.6 (`leap-15.6`).

IBus needs a manual autostart entry under Plasma. In System Settings → Startup and Shutdown → Autostart, choose **Add Application** and enter `ibus-daemon -x`.

### X11 forwarding across byte orders

SLES 15 SP6 (`sles-15-sp6-release-notes`).

The X.Org and Xwayland defaults reject byte-swapped clients, which can break forwarding X11 over SSH between hosts with different byte orders. [X11 byte-swapping configuration](https://documentation.suse.com/sles/15-SP6/single-html/SLES-deployment/#adm-ssh-x-byte-swapping)

### KDE pattern after migration

SLES 15 SP7 (`sles-15-sp7-release-notes`).

The full `kde` pattern requires a Workstation Extension subscription and can block migration when the subscription is missing. Finish the upgrade, then switch to `kde_minimal` on systems without that subscription.

```sh
zypper rm -t pattern kde
zypper in -t pattern kde_minimal
```

### FreeRDP 2 package option

SLES 15 SP7 (`sles-15-sp7-release-notes`).

At SP7 GA, `freerdp` moves to 3.10.3. The separate `freerdp2` package provides 2.11.7 for clients that require the 2.x series.

### Caps Lock setting removal

SLES 15 SP7 (`sles-15-sp7-release-notes`).

`/etc/sysconfig/keyboard` no longer honors `KBD_DISABLE_CAPS_LOCK`. Remove reliance on that variable from keyboard provisioning.

### Desktop product and remote access

SLES 16 migration (`sles-16-migration`).

SLES 16.0 includes a minimal GNOME desktop, and the separate Enterprise Desktop product is outside the 16.0 plan. Migrate VNC-based desktop access and screen sharing to RDP because the VNC server was dropped.

### Removed desktop toolkits

SLES 16 migration (`sles-16-migration`).

SLES 16 drops GTK2, Qt5, and wxWidgets. Plan migrations of affected applications to a shipped toolkit such as GTK4 or Qt6.

### Local graphical display

SLES 16.0 (`sles-16-release-notes`).

SLES 16.0 removes the Xorg server and uses Wayland for graphical sessions. X11 applications can still run through XWayland.

### HPLIP removal

SLES 16.0 (`16.0-rev-2026-08-04`).

SLES 16.0 removed HPLIP.

## Desktop application compatibility

### Steam and 32-bit execution

Leap 16.0 (`leap-16.0`); Leap 16.0 (`leap-16.0-guide`).

Leap 16.0 disables 32-bit x86 (`ia32`) support by default. Enable it manually to run Steam, which still depends on 32-bit libraries. [Steam documentation](https://en.opensuse.org/Steam)

The Steam RPM was removed from Non-OSS. Install Steam via Flatpak, install `grub2-compat-ia32`, and reboot to enable 32-bit execution. SELinux users may also need `selinux-policy-targeted-gaming`.

### Wine packaging

Leap 16.0 (`leap-16.0-guide`).

Leap 16.0 ships Wine 10.10 only in the WoW64 flavor. The release notes point to Flatpak for workflows that need a different build for 32-bit execution.
