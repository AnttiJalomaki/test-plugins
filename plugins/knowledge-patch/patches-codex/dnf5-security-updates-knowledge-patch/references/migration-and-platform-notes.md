# Migration and Platform Notes

## Library compatibility

### libdnf5 ABI in 5.4.3.0

Release-note attribution: `5.4.0.0`.

Skip 5.4.3.0 when upgrading. It can crash applications built against 5.4.2.1 or earlier, including PackageKit, and 5.4.4.0 restores compatibility by removing `libdnf5::base::Transaction::persistence`.

### libdnf5 5.2 compatibility

The move from libdnf5 5.1 to 5.2 breaks API and ABI compatibility. Port and rebuild applications that target 5.1. [libdnf5 5.2 migration guide](https://dnf5.readthedocs.io/en/latest/api/changes_dnf5.2.html)

### libdnf5-cli library version

Release-note attribution: `5.3.0.0`.

The `libdnf5-cli` RPM and shared-library version were bumped in this release.

## Command-line migration

### Short option values

With a short option, an equals sign becomes part of the value. Use `dnf5 -x bash upgrade` or `dnf5 --exclude=bash upgrade`, since `-x=bash` passes the pattern `=bash`.

### Invalid repository IDs

An invalid repository ID now fails both `--disable-repo=REPO_ID` and repository-scoped overrides such as `--setopt=REPO_ID.enabled=0`. Check IDs in scripts that used either option with optional repositories.

### Configuration replacements for global flags

Use the `ip_resolve`, `obsoletes`, and `rpmverbosity` configuration settings via `--setopt` in place of `-4`/`-6`, the global `--obsoletes`, and `--rpmverbosity`, respectively. `--noautoremove` applies only to `remove`, so for other commands use `--setopt=clean_requirements_on_remove=False`.

### Transaction strictness and upgrade candidates

Replace `strict=False` with `skip_broken=True` to skip packages with unsolvable dependencies and `skip_unavailable=True` to skip unavailable package requests. For `upgrade`, the CLI drops `--skip-broken` and uses `--best` or `--no-best` to control candidate selection, with upstream `best` defaulting to true.

### Unmatched installed-package arguments

`upgrade`, `downgrade`, `distro-sync`, and `mark` now fail if any supplied argument matches no installed package. Pass `--skip-unavailable` to skip those arguments.

### Dependency downgrades during resolution

Use `--allow-downgrade` or `--no-allow-downgrade` on commands such as `install` and `upgrade` to control whether the solver can downgrade dependencies. The corresponding configuration setting is `allow_downgrade`.

### Multiple actions in a single transaction

The `do` command replaces `shell` for queuing multiple actions in a single transaction. Pass the actions as arguments to `dnf5 do`. Scripts that fed a command file to `dnf shell` must supply its actions on the command line.

### Query aliases

For the Fedora 41 transition, replace `whatprovides` with `dnf5 provides /usr/bin/bash` for a file lookup. The standalone `list-updateinfo` command was removed, while `dnf5 updateinfo list` still works through the `updateinfo` alias.

5.4.7.0 restores `whatprovides` as an alias for `provides`. For example, `dnf5 whatprovides /usr/bin/bash` looks up packages that provide that file.

### End of option parsing

Starting in 5.4.3.0, the libdnf5-cli parser treats arguments after `--` as positional arguments, including those that start with a hyphen.

```sh
dnf5 search -- --example
```

### Argument parsing exit status

DNF5 returns `2` for argument parsing errors and generally returns `1` for errors while processing a command. Individual commands can define additional statuses.

## Fedora integration

### Install reason migration

DNF4 and DNF5 share the RPM database and keep separate transaction histories. DNF5 attempts to import DNF4's install reasons on its first transaction, but if you keep using both tools, one can treat the other's dependencies as user-installed and keep them during autoremove.

### DNF4 plugin compatibility

On Fedora 41, `python3-dnf` provides `dnf4` as a symlink to `dnf-3`. Use `dnf4` to run existing `dnf-plugins-core` and `dnf-plugins-extras` plugins that still target DNF4.

### Group commands in Fedora buildroots

Mock and Koji use DNF5 for Fedora 40 and later buildroots. Use `group install`, `group list`, and `group remove` in build scripts, since Koji added its own `groupinstall` compatibility alias.

### Zsh completion

DNF5 5.4.1.0 adds native zsh completion.

## RHEL package management

### Application Stream installation

RHEL 10 ships initial Application Stream versions as RPMs installable with `dnf install`. Each stream has its own lifecycle, which can end before the RHEL 10 lifecycle does.

### Subscription CDN plugins

Keep both `product-id` and `subscription-manager` enabled for installs and updates from the RHEL 10 subscription CDN. Per-plugin configuration lives in `/etc/dnf/plugins/<plugin-name>.conf`, where `enabled=False` under `[main]` disables that plugin.

### GRUB updates on BIOS and IBM Power

Reinstall GRUB after upgrading its packages on RHEL 10 systems that boot with BIOS or run on IBM Power.

### History downgrade support

RHEL 10 excludes system package downgrades through `dnf history undo` or `dnf history rollback` from support, including downgrades of `kernel`, `selinux-policy-*`, `glibc`, and `gcc`. Using these commands to return to an earlier RHEL 10 minor release can leave the system inconsistent.

## Platform detection and packaging

### Bootc deployment detection

In 5.4.1.0, DNF5 uses `bootc status` to distinguish a bootc deployment from another system with a read-only `/usr`. It checks whether `/usr` is mounted read-only.

### RPM packaging requirements

Release-note attribution: `5.4.0.0`.

RPM 4.19.0 or later is required for `sysusers`, `%preuntrans`, and `%postuntrans`. The 5.4.1.0 RPM spec requires `rpm-libs >= 5.99.90` for `rpmteSetVfyLevel()`.

### Build-dependent platform support

Release-note attribution: `5.4.0.0`.

DNF5 supports musl builds. From 5.4.1.0, systemd service files are installed only with `WITH_SYSTEMD`, and from 5.4.3.0, builds without modulemd disable modularity.

### RPM configuration file upgrades

The 5.4.5.0 RPM spec marks configuration files under `/etc` as `%config(noreplace)`. When the packaged version of a locally modified file changes, RPM preserves the local file and writes the new version as `.rpmnew`.

### Versioned RPM provides

The 5.4.5.0 RPM spec adds versions to its `Provides` capabilities so dependent packages can match them by version.

### Build tool requirements

Building the language bindings in 5.4.5.0 requires SWIG 4.3 or later. The 5.4.6.0 RPM spec requires GCC 14.1 or later.

### HTML documentation builds

Starting in 5.4.7.0, HTML documentation is disabled by default and has separate dependencies from the man pages. Set `-DWITH_HTML=ON` when configuring the build to generate HTML.

### Warnings in CMake builds

Starting in 5.4.8.0, pass `--compile-no-warning-as-error` to CMake when configuring a build to stop compiler warnings from failing it.

Release-note attributions for this topic: `2026-09-rpm-software-management-dnf5-release-notes`, `2026-11-rpm-software-management-dnf5-release-notes`.
