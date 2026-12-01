# Administration and Desktop

## Administration and service configuration

### Cockpit replaces YaST

*Leap 16.0 (leap-16.0-guide).*

Install the `cockpit` pattern for browser-based administration after YaST's removal. It includes `cockpit-packages` for searching, installing, and removing packages, while `cockpit-packagekit` can select individual packages to update.

### systemd configuration defaults

*Leap 16.0 (leap-16.0-guide).*

The packaged main configuration files moved to `/usr`, where package-supplied drop-ins can override them. Use drop-ins under `/etc` for local settings, for example in `/etc/systemd/coredump.conf.d/`.

### Overrides for defaults in `/usr/etc`

*SLES 16.0 (sles-16-migration).*

For services using this layout, place a complete override in `/etc` or use the service's `/etc` drop-in directory to augment the vendor defaults. A generated empty `/etc/ssh/sshd_config` can shadow the packaged file and disrupt SSH access.

### systemd 254 compatibility changes

*SLES 15 SP6 (sles-15-sp6-release-notes).*

`busctl capture` now writes pcapng, and `udevadm hwdb` is deprecated in favor of `systemd-hwdb`. Mount `/proc` before using `systemctl` in a chroot, review overlapping `hwdb` entries because `60-evdev.rules` now loads every matching modalias, and migrate `after-local` customizations to units for fresh deployments because only upgrades install the compatibility hook.

### Legacy service controls and cgroups

*Leap 16.0 (leap-16.0-guide).*

Use native systemd units and `systemctl` in place of SysV `init.d` scripts and `rc<service>` commands, which were removed. Workloads that rely on cgroup v1 must migrate to cgroup v2.

### Temporary files across reboots

*Leap 16.0 (leap-16.0-guide).*

`/tmp` uses `tmpfs` and loses its contents at reboot. Use a persistent location for state that a job needs after restarting.

### Caps Lock setting removal

*SLES 15 SP7 (sles-15-sp7-release-notes).*

`/etc/sysconfig/keyboard` no longer honors `KBD_DISABLE_CAPS_LOCK`. Remove reliance on that variable from keyboard provisioning.

### Legacy services file

*SLES 16.0 (sles-16-release-notes).*

`/etc/services` is a placeholder scheduled for removal. Update scripts that append entries to create the file if it is absent.

## Accounts and authentication defaults

### Primary groups for new users

*Leap 16.0 (leap-16.0-guide).*

`USERGROUPS_ENAB` in `/usr/etc/login.defs` makes newly created accounts use a primary group matching their username, including on upgrades that kept the default login configuration. Add accounts to `users` explicitly where existing policy requires that membership, and update group ownership on inherited home files when needed.

```sh
find "$HOME" -group users -exec chgrp myuser {} \;
```

### Wheel authentication policy

*SLES 16.0 (sles-16-migration).*

New installations include `sudo-policy-wheel-auth-self` and put the first user in `wheel`. The policy prompts `wheel` members for their own password when authenticating with `sudo -i`, `kexec`, or Polkit and prompts other users for the root password.

## Desktop sessions and applications

### Desktop sessions in the installer

*Leap 16.0 (leap-16.0-guide).*

The installer offers Wayland desktop variants only. Its experimental Xfce session uses `gtkgreet` with `greetd`, and the LXQt Wayland session and Xorg-based desktops can be installed manually after setup.

### Local graphical display

*SLES 16.0 (sles-16-release-notes).*

SLES 16.0 removes the Xorg server and uses Wayland for graphical sessions. X11 applications can still run through XWayland.

### Desktop product and remote access

*SLES 16.0 (sles-16-migration).*

SLES 16.0 includes a minimal GNOME desktop, and the separate Enterprise Desktop product is outside the 16.0 plan. Migrate VNC-based desktop access and screen sharing to RDP because the VNC server was dropped.

### Removed desktop toolkits

*SLES 16.0 (sles-16-migration).*

SLES 16 drops GTK2, Qt5, and wxWidgets. Plan migrations of affected applications to a shipped toolkit such as GTK4 or Qt6.

### Desktop welcome launcher

*Leap 16.0 (leap-16.0-guide).*

`opensuse-welcome-launcher` starts the desktop-specific greeter, such as `gnome-tour` or `plasma-welcome`. Remove the launcher package to suppress the greeter on managed systems.

### PipeWire migration

*Leap 16.0 (leap-16.0-guide).*

Upgrades should replace PulseAudio with PipeWire automatically, and the migration tool has a post-migration script for systems that miss the switch. If audio is missing, check whether `wireplumber-video-only-profile` is installed.

### IBus autostart in KDE Plasma

*Leap 15.6 (leap-15.6).*

IBus needs a manual autostart entry under Plasma. In System Settings → Startup and Shutdown → Autostart, choose **Add Application** and enter `ibus-daemon -x`.

### KDE pattern after migration

*SLES 15 SP7 (sles-15-sp7-release-notes).*

The full `kde` pattern requires a Workstation Extension subscription and can block migration when the subscription is missing. Finish the upgrade, then switch to `kde_minimal` on systems without that subscription.

```sh
zypper rm -t pattern kde
zypper in -t pattern kde_minimal
```

### FreeRDP 2 package option

*SLES 15 SP7 (sles-15-sp7-release-notes).*

At SP7 GA, `freerdp` moves to 3.10.3. The separate `freerdp2` package provides 2.11.7 for clients that require the 2.x series.

### X11 forwarding across byte orders

*SLES 15 SP6 (sles-15-sp6-release-notes).*

The X.Org and Xwayland defaults reject byte-swapped clients, which can break forwarding X11 over SSH between hosts with different byte orders. [X11 byte-swapping configuration](https://documentation.suse.com/sles/15-SP6/single-html/SLES-deployment/#adm-ssh-x-byte-swapping)

### GNOME Software updates

*SLES 16.0 (16.0-rev-2026-08-04).*

GNOME Software supports online updates and detects transactional systems.

## Fleet management and monitoring

### Salt package transition

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

SP6 supports both `python3-salt` and `python311-salt` during the transition. Move to `python311-salt` before the deprecated `python3-salt` package is removed.

### Salt package removals

*SLES 15 SP7 (sles-15-sp7-release-notes).*

SP7 GA removes `python3-salt` and `salt-cloud`. Move installations that still use `python3-salt` to `python311-salt` and review jobs that depend on `salt-cloud`.

### Fleet automation without Salt RPMs

*SLES 16.0 (sles-16-migration).*

SLES 16 hosts can be managed with Ansible or Multi-Linux Manager. Multi-Linux Manager uses Salt internally, while the SLES 16 distribution drops the Salt RPMs.

### WBEM removal

*SLES 16.0 (sles-16-migration).*

SLES 16 drops WBEM support, previously provided by the SBLIM packages. Replace WBEM-dependent monitoring and inventory integrations before migrating.

### MCP host preview

*SLES 16.0 (sles-16-release-notes).*

`mcphost` is available as a technology preview with no permissions configured by default. Set the required permissions and configure a model connection before use.

## Slurm deployment and upgrade

### Slurm 23.02 package option

*SLES 15 SP7 (sles-15-sp7-release-notes).*

At SP7 GA the `slurm` package moves to 24.11.1. Install the explicitly versioned `slurm_23_02` package if a deployment still needs 23.02.7.

### Slurm 24.11 upgrade order

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

Direct upgrades preserve jobs and state from 23.02, 23.11, and 24.05. If you use `slurmdbd`, upgrade and start it before any dependent cluster, start the primary before the backup so it can convert the database, and rebuild all SPANK plugins for 24.11.

### Slurm controller and scheduler configuration

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

In `slurm.conf`, `SchedulerParameters=bf_allow_magnetic_slot` lets backfill plan jobs in magnetic reservations, `TopologyParam=TopoMaxSizeUnroll=4` enables node-count ranges such as `--nodes=2-4` with `topology/block`, and `DataParserParameters` sets defaults for CLI `--json` and `--yaml`. Under `SlurmctldParameters`, the new `conmgr_*` settings default to 150 connections, 64 threads, epoll on Linux, and `MessageTimeout` for the connection and I/O timing settings.

### Slurm Slingshot and submission validation

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

Hardware collectives with `switch/hpe_slingshot` now require `enable_stepmgr`, and the plug-in drops instant-on support. `SlurmctldParameters=ignore_constraint_validation` skips constraint and feature validation at submission.

### Slurm job submission and reporting

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

Submit jobs with multiple configured QoS values, for example `sbatch --qos=normal,high job.sh`, and Slurm orders them by priority. The filename pattern `%b` expands to the array task ID modulo 10, and `sreport cluster AccountUtilizationByQOS` adds per-QoS reporting while `AccountUtilizationByUser` can filter by QoS.

### Slurm CLI compatibility

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

Remove `srun --cpu-bind=rank` and `salloc --get-user-env` from scripts, and account for `sacct` now honoring `--noheader` with `--batch-script` and `--env-vars`. Use `sbcast --nodelist` to choose destination nodes and `--no-allocation` for transfers outside a job allocation.

### Slurm diagnostics

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

Use `sacctmgr ping` to query `slurmdbd` and `slurmdbd -u` to check whether a restart will trigger database conversion. `slurmd -C` includes autodetected GPUs, and `scontrol` adds `listjobs`, `liststeps`, and JSON and YAML output for `listpids`.

### Slurm Lua plug-ins

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

In `job_submit/lua`, read `job_desc.assoc_qos` for the QoS choices associated with a job and use `slurm.get_qos_priority()` to retrieve a QoS priority. Remove calls to `slurm.job_info_to_string()` from `burst_buffer/lua` scripts.

### Slurm REST API compatibility

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

Slurm 24.11 removes the v0.0.39 plug-ins and drops fields deprecated in 23.11 from v0.0.42 endpoints. Update v0.0.42 clients to use `required_switches` in place of `minimum_switches` and `association` in place of `assocation`, and treat the `pid` field on `slurmdb/v0.0.42/jobs` as deprecated.

### Slurm OpenAPI schema references

*SLES 15 SP6 (sles-15-sp6-release-notes-current).*

The v0.0.42 data parser defaults to `prefer_refs`. Select `data_parser/v0.0.42+minimize_refs` to inline schemas referenced only once, as in the v0.0.41 default.
