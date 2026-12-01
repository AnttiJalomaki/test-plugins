# Migration and Platform Notes

## Checking library compatibility

### libdnf5 5.2 compatibility

The move from libdnf5 5.1 to 5.2 breaks API and ABI compatibility. Port and rebuild applications that target 5.1. [libdnf5 5.2 migration guide](https://dnf5.readthedocs.io/en/latest/api/changes_dnf5.2.html)

### libdnf5 ABI in 5.4.3.0[^v5400]

Skip 5.4.3.0 when upgrading. It can crash applications built against 5.4.2.1 or earlier, including PackageKit, and 5.4.4.0 restores compatibility by removing `libdnf5::base::Transaction::persistence`.

### libdnf5-cli library version[^v5300]

The `libdnf5-cli` RPM and shared-library version were bumped in 5.3.0.0.

## Operating across Fedora and DNF generations

### Install reason migration

DNF4 and DNF5 share the RPM database and keep separate transaction histories. DNF5 attempts to import DNF4's install reasons on its first transaction, but if you keep using both tools, one can treat the other's dependencies as user-installed and keep them during autoremove.

### DNF4 plugin compatibility

On Fedora 41, `python3-dnf` provides `dnf4` as a symlink to `dnf-3`. Use `dnf4` to run existing `dnf-plugins-core` and `dnf-plugins-extras` plugins that still target DNF4.

### RPM scriptlet output

DNF5 records RPM scriptlet output in its log files, identified by scriptlet and package. When a transaction fails, scriptlet output also appears on stdout.

### Progress on redirected stderr

On Fedora 41, `dnf5 install` can write download and transaction progress with terminal escape sequences to redirected stderr even on success. Use the command's exit status to detect failures when capturing diagnostics with `2>>install.log`.

### Group commands in Fedora buildroots

Mock and Koji use DNF5 for Fedora 40 and later buildroots. Use `group install`, `group list`, and `group remove` in build scripts, since Koji added its own `groupinstall` compatibility alias.

### Position-sensitive build dependencies

`builddep --spec` and `--srpm` apply to arguments that follow them. Use `dnf5 builddep --spec pkg1.spec.in --srpm pkg2.src.rpm` to mix inputs in one invocation.

### Build dependency source repositories

Starting in 5.2.17.0, `builddep` accepts `--from-repo` to select the repositories for the requested source packages.

```sh
sudo dnf5 builddep --from-repo=fedora-source bash
```

### Bootc deployment detection

In 5.4.1.0, DNF5 uses `bootc status` to distinguish a bootc deployment from another system with a read-only `/usr`. It checks whether `/usr` is mounted read-only.

## Managing RHEL systems

### Application Stream installation

RHEL 10 ships initial Application Stream versions as RPMs installable with `dnf install`. Each stream has its own lifecycle, which can end before the RHEL 10 lifecycle does.

### Subscription CDN plugins

Keep both `product-id` and `subscription-manager` enabled for installs and updates from the RHEL 10 subscription CDN. Per-plugin configuration lives in `/etc/dnf/plugins/<plugin-name>.conf`, where `enabled=False` under `[main]` disables that plugin.

### GRUB updates on BIOS and IBM Power

Reinstall GRUB after upgrading its packages on RHEL 10 systems that boot with BIOS or run on IBM Power.

### History downgrade support

RHEL 10 excludes system package downgrades through `dnf history undo` or `dnf history rollback` from support, including downgrades of `kernel`, `selinux-policy-*`, `glibc`, and `gcc`. Using these commands to return to an earlier RHEL 10 minor release can leave the system inconsistent.

## Building and packaging DNF5

### RPM packaging requirements[^v5400]

RPM 4.19.0 or later is required for `sysusers`, `%preuntrans`, and `%postuntrans`. The 5.4.1.0 RPM spec requires `rpm-libs >= 5.99.90` for `rpmteSetVfyLevel()`.

### Build-dependent platform support[^v5400]

DNF5 supports musl builds. From 5.4.1.0, systemd service files are installed only with `WITH_SYSTEMD`, and from 5.4.3.0, builds without modulemd disable modularity.

### RPM configuration file upgrades[^september-notes]

The 5.4.5.0 RPM spec marks configuration files under `/etc` as `%config(noreplace)`. When the packaged version of a locally modified file changes, RPM preserves the local file and writes the new version as `.rpmnew`.

### Versioned RPM provides[^september-notes]

The 5.4.5.0 RPM spec adds versions to its `Provides` capabilities so dependent packages can match them by version.

### Systemd inhibitor RPM build default[^september-notes]

The 5.4.5.0 RPM spec enables the `plugin_systemd_inhibit` build condition by default.

### Build tool requirements[^september-notes]

Building the language bindings in 5.4.5.0 requires SWIG 4.3 or later. The 5.4.6.0 RPM spec requires GCC 14.1 or later.

### HTML documentation builds[^november-notes]

Starting in 5.4.7.0, HTML documentation is disabled by default and has separate dependencies from the man pages. Set `-DWITH_HTML=ON` when configuring the build to generate HTML.

### Warnings in CMake builds[^november-notes]

Starting in 5.4.8.0, pass `--compile-no-warning-as-error` to CMake when configuring a build to stop compiler warnings from failing it.

[^v5300]: Source batch: 5.3.0.0. Specific release qualifications are retained in the guidance.
[^v5400]: Source batch: 5.4.0.0. Specific release qualifications are retained in the guidance.
[^september-notes]: Source batch: 2026-09-rpm-software-management-dnf5-release-notes. Specific release qualifications are retained in the guidance.
[^november-notes]: Source batch: 2026-11-rpm-software-management-dnf5-release-notes. Specific release qualifications are retained in the guidance.
