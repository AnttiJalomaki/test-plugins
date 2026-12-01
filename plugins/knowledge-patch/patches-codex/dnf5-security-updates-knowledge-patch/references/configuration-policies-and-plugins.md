# Configuration, Policies, and Plugins

## Configuration precedence and variables

### Main configuration drop-in order

DNF5 merges `/usr/share/dnf5/libdnf.conf.d/*.conf` and `/etc/dnf/libdnf5.conf.d/*.conf` in filename order. An identical filename under `/etc` masks the packaged file, later files take precedence, and `/etc/dnf/dnf.conf` is read last.

### Repository definition order

The default `reposdir` search order is `/etc/yum.repos.d/`, `/etc/distro.repos.d/`, then `/usr/share/dnf5/repos.d/`. When a repository ID is defined more than once, DNF5 uses the first definition and logs an error for subsequent definitions.

### Repository drop-in overrides

Files in `/usr/share/dnf5/repos.override.d/` and `/etc/dnf/repos.override.d/` modify existing repositories after loading their definitions. DNF5 sorts the override filenames together, keeps the `/etc` file for each duplicate filename, and applies the last matching setting. For example, put this in `/etc/dnf/repos.override.d/90-internal.repo` to update all matching repository IDs.

```ini
[internal-*]
skip_if_unavailable = false
```

### List-valued command-line overrides

`--setopt` appends values for `excludepkgs`, `includepkgs`, `installonlypkgs`, and `tsflags`. Assign an empty value before adding entries to replace the configured list.

```sh
dnf5 --setopt=excludepkgs= --setopt='excludepkgs=kernel*' repoquery bash
```

### Custom repository variables

Define variables in files such as `/etc/dnf/vars/channel` or with a `DNF_VAR_` environment variable such as `DNF_VAR_channel=testing`, then reference `$channel` in repository options. Use `--setvar=channel=testing` for a one-run override. DNF5 also reads `/etc/yum/vars` for compatibility and reserves `arch` and `basearch` against file and environment overrides.

### Release version components

Release-note attribution: `5.3.0.0`.

`releasever_major` and `releasever_minor` are writable variables, and RPM `Provides` can override their detected values. Use `--releasever-major` and `--releasever-minor` to set the components for one invocation.

```sh
dnf5 --releasever-major=43 --releasever-minor=0 repo info
```

`--releasever` splits its value on the first dot and resets both release components. Put component overrides after it.

```sh
dnf5 --releasever=43.0 --releasever-minor=1 --dump-variables
```

### Architecture overrides

Use `dnf5 --forcearch=aarch64 repoquery bash` to override the detected architecture for a run. DNF5 no longer accepts `arch` and `basearch` overrides in configuration files.

### Main configuration deprecation

Release-note attribution: `5.3.0.0`.

`enabled` is deprecated in `ConfigMain`.

### Delta RPM configuration

`deltarpm`, `deltarpm_percentage`, and `retries` are deprecated. The old `retries` setting controlled package re-downloads after delta RPM errors.

## Exclusions and dependency policy

### Bypassing configured exclusions

Replace `--disableexcludes=all` with `dnf5 --setopt='disable_excludes=*' upgrade`. DNF5 uses the quoted glob `*` to bypass all configuration-file excludes.

### Selective exclusion bypasses

`excludegroups` and `excludeenvs` accept comma-separated IDs or globs and filter comps objects in all operations. Set `disable_excludes=main` to bypass filters from the main configuration or supply repository IDs or globs to bypass package filters for those repositories.

### Weak dependency exclusions

`exclude_from_weak` takes comma-separated package names or globs. With `exclude_from_weak_autodetect=true` (the default), DNF5 also skips providers of unmet recommends or supplements on the installed system when they would be pulled in as weak dependencies. A regular dependency can still pull them in.

## Vendor-change policies

### Vendor-change policies

Release-note attribution: `5.3.0.0`.

DNF5 loads vendor-change policies from TOML files in the packaged configuration directories. These policies control which package vendor changes are allowed.

### Command-line vendor controls

Release-note attribution: `5.4.0.0`.

Commands that support vendor selection accept `--from-vendor=<vendor>` to filter by the package's RPM vendor. In 5.4.3.0, use `--allow-vendor-change` or `--no-allow-vendor-change` to override the vendor-change setting for a run.

### Vendor-change setting coverage

The `allow_vendor_change` setting applies to upgrades. The `downgrade` and `distro-sync` commands do not support it.

### Vendor policy formats

Release-note attribution: `5.4.0.0`.

Vendor policy format `1.1` adds package-based filtering. The `1.2` format in 5.4.4.0 adds comparators.

5.4.5.0 adds a compact policy format and preserves vendor entry order in `VendorChangePolicy`. Starting in 5.4.6.0, the compact format also accepts empty policies.

### Persistent vendor policy management

5.4.7.0 adds vendor-policy management subcommands to `config-manager`. Pass `--create-missing-dir` to `dnf5 config-manager add-vendor-policy` to let it create a missing policy directory.

### Per-run vendor policy selection

Starting in 5.4.7.0, the global `--with-vendor-policy=…` option supplies a policy for the current run. Use `--clear-vendor-policies` to clear the policies for that run or `--disable-vendor-policy-source=…` to disable a particular source.

### Per-run vendor change exceptions

In 5.4.7.0, use `--allow-vendor-change-to=…` to allow changes to a specified vendor and `--allow-vendor-change-from=…` to allow changes away from one.

### Inspecting loaded vendor policies

In 5.4.7.0, run `dnf5 --dump-vendor-policies` to inspect the loaded vendor-change policies.

### Repository matching in vendor policies

In 5.4.7.0, a vendor policy's `repoid` filter checks the candidate's repository for an incoming package and the recorded installation repository for an outgoing package.

### Vendor policy management API

In 5.4.5.0, `libdnf5::base::VendorChangeManager` exposes methods to manage policy files, query policies, and convert policy formats. The `save_policy_from_*` methods accept `allow_replace`, and `remove_policy_file()` returns the removed file's path. `VendorChangeManagerError` is public and available through the SWIG bindings.

## Cache and metadata policy

### Makecache scheduling and refresh

Replace `makecache --timer` and `metadata_timer_sync` with `OnUnitInactiveSec` in `dnf5-makecache.timer` and `ConditionACPower` in `dnf5-makecache.service`. Use `dnf5 --refresh makecache` when you need to force a refresh.

### Separate user and system caches

The default user cache is `~/.cache/libdnf5` and the default `system_cachedir` is `/var/cache/libdnf5`. DNF5 copies metadata to the user cache when it is empty or invalid.

### Cache-only configuration

`cacheonly` takes `all`, `metadata`, or `none`. For example, use `dnf5 --setopt=cacheonly=metadata upgrade` to allow RPM downloads while using cached metadata.

### Optional repository metadata

`optional_metadata_types` defaults to `comps,updateinfo`. Add `filelists` when a workflow needs file-list metadata, as in `dnf5 --setopt=optional_metadata_types=comps,updateinfo,filelists repoquery --file=/usr/bin/bash`.

### Repository metadata expiration

Release-note attribution: `5.3.0.0`.

Repository metadata expires as soon as its age reaches `metadata_expire`, including at exact equality.

### Metadata expiry and read-only commands

With `check_config_file_age=true` (the default), a configuration file newer than its cached repository metadata can trigger expiry. Some commands, including `group list`, can use expired metadata, so run `dnf5 --refresh group list` when you need current results.

### Unavailable repositories

`skip_if_unavailable=true` lets DNF5 continue after disabling a repository it cannot synchronize. The upstream default is `false` and distributions can override it. Combine the setting with `--refresh` to check repository accessibility even when metadata is cached.

### Refresh with a custom cache

5.4.8.0 fixes repository metadata refresh when `cachedir` is set to a non-default path.

## Plugin configuration and lifecycle

### Plugin configuration directories and option name

Release-note attribution: `5.4.0.0`.

DNF5 supports loading plugin configuration from multiple directories.

In 5.4.7.0, use `plugin_conf_dir` for plugin configuration directories. The `pluginconfpath` spelling is deprecated.

### Disabling library and command plugins

`--disable-plugin` and `--enable-plugin` accept repeatable lists of libdnf5 plugin names or quoted globs, and `--no-plugins` disables all library plugins. To suppress loading DNF5 command plugins, run `DNF5_PLUGINS_DIR= dnf5 --help`.

### Plugin listing in version output

Starting in 5.2.17.0, `dnf5 --version` also lists libdnf5 plugins.

### RHSM container plugin name

5.4.7.0 renames the libdnf5 plugin `rhsm` to `rhsm-container`. Use the new name when selecting the plugin.

### Separate plugin configuration loading

Release-note attribution: `5.3.0.0`.

Applications using `libdnf5::Base` can load plugin configuration separately from loading the plugins.

### Python plugins

Release-note attribution: `5.3.0.0`.

`python_plugins_loader` is enabled by its default configuration. Each Python plugin requires a configuration file in `python_plugins_loader.d/`, which the loader reads.

The Python library module is named `libdnf5`. The loader passes wrapped `libdnf5::plugin::IPluginData` to Python plugins.

In 5.4.2.0, the Python plugin loader exports `libpython` symbols globally so native extensions imported by plugins can resolve them.

### Local plugin availability and restrictions

Release-note attribution: `5.3.0.0`, `5.4.0.0`.

The `local` plugin is available for DNF5 starting with 5.3.0.0.

The RPM spec disables the build of `libdnf5-plugin-local` on RHEL 10 and newer. In 5.4.1.0, the plugin uses a separate local repository for packages fetched from repositories with GPG checking disabled.

### Actions plugin communication

Release-note attribution: `5.3.0.0`.

The Actions plugin supports `json` communication mode. After a configuration write, the plugin replies with the actual configuration value.

### Snapper hooks

To retain Snapper snapshots around DNF5 transactions, configure the Actions plugin to invoke Snapper before and after each transaction. The plugin documentation includes a Snapper example. [Actions plugin documentation](https://dnf5.readthedocs.io/en/latest/libdnf5_plugins/actions.8.html)

### RPM transaction plugins

Release-note attribution: `5.4.0.0`.

In 5.4.1.0, set `tsflags=noplugins` to disable RPM transaction plugins for a run, as in `sudo dnf5 --setopt=tsflags=noplugins upgrade`.

### Systemd inhibitor plugin

Release-note attribution: `5.4.0.0`.

5.4.4.0 adds a plugin that acquires a systemd inhibitor lock during DNF5 transactions.

### Systemd inhibitor RPM build default

The 5.4.5.0 RPM spec enables the `plugin_systemd_inhibit` build condition by default.

## Terminal behavior and diagnostics

### Terminal interactivity override

Set `DNF5_FORCE_INTERACTIVE=0` to suppress questions even on a terminal. Set it to `1` to allow prompts with redirected input or output.

### Output width

Release-note attribution: `5.4.0.0`.

In 5.4.4.0, set `DNF5_FORCE_COLUMNS` in place of `FORCE_COLUMNS` to override terminal output width, as in `DNF5_FORCE_COLUMNS=100 dnf5 list --installed`.

5.4.5.0 removes the `FORCE_COLUMNS` fallback. 5.4.6.0 fixes how the transaction table handles `DNF5_FORCE_COLUMNS` and non-TTY output width.

### Terminal taskbar progress

5.4.6.0 reports progress to compatible terminal taskbars using the OSC `9;4` sequence.

### Taskbar progress during transactions

5.4.8.0 extends terminal taskbar progress reporting to the RPM transaction itself.

### RPM scriptlet output

DNF5 records RPM scriptlet output in its log files, identified by scriptlet and package. When a transaction fails, scriptlet output also appears on stdout.

### Progress on redirected stderr

On Fedora 41, `dnf5 install` can write download and transaction progress with terminal escape sequences to redirected stderr even on success. Use the command's exit status to detect failures when capturing diagnostics with `2>>install.log`.

Release-note attributions for this topic: `2026-09-rpm-software-management-dnf5-release-notes`, `2026-11-rpm-software-management-dnf5-release-notes`.
