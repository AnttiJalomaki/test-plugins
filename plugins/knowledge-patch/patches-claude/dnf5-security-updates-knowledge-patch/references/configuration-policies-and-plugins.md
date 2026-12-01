# Configuration, Policies, and Plugins

## Loading configuration and variables

### Main configuration drop-in order

DNF5 merges `/usr/share/dnf5/libdnf.conf.d/*.conf` and `/etc/dnf/libdnf5.conf.d/*.conf` in filename order. An identical filename under `/etc` masks the packaged file, later files take precedence, and `/etc/dnf/dnf.conf` is read last.

### Main configuration deprecation[^v5300]

`enabled` is deprecated in `ConfigMain`.

### List-valued command-line overrides

`--setopt` appends values for `excludepkgs`, `includepkgs`, `installonlypkgs`, and `tsflags`. Assign an empty value before adding entries to replace the configured list.

```sh
dnf5 --setopt=excludepkgs= --setopt='excludepkgs=kernel*' repoquery bash
```

### Host configuration for an installroot

`--installroot` requires an absolute path. Pass `--use-host-config` to read configuration and variable definitions from the host when operating on that root.

### COPR installroot diagnostic[^september-notes]

In 5.4.5.0, COPR prints a `--use-host-config` hint when no repositories are configured for an installroot.

### Custom repository variables

Define variables in files such as `/etc/dnf/vars/channel` or with a `DNF_VAR_` environment variable such as `DNF_VAR_channel=testing`, then reference `$channel` in repository options. Use `--setvar=channel=testing` for a one-run override. DNF5 also reads `/etc/yum/vars` for compatibility and reserves `arch` and `basearch` against file and environment overrides.

### Release version components and option order[^v5300]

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

### State and history paths

`system_state_dir` defaults to `/usr/lib/sysimage/libdnf5`. The history database follows this path by default, and `transaction_history_dir` can set its location independently.

## Selecting vendor changes

### Vendor-change policies[^v5300]

DNF5 loads vendor-change policies from TOML files in the packaged configuration directories. These policies control which package vendor changes are allowed.

### Vendor-change setting coverage

The `allow_vendor_change` setting applies to upgrades. The `downgrade` and `distro-sync` commands do not support it.

### Command-line vendor controls[^v5400]

Commands that support vendor selection accept `--from-vendor=<vendor>` to filter by the package's RPM vendor. In 5.4.3.0, use `--allow-vendor-change` or `--no-allow-vendor-change` to override the vendor-change setting for a run.

### Vendor-change policy formats[^v5400]

Vendor policy format `1.1` adds package-based filtering. The `1.2` format in 5.4.4.0 adds comparators.

### Compact vendor policies[^september-notes]

5.4.5.0 adds a compact policy format and preserves vendor entry order in `VendorChangePolicy`. Starting in 5.4.6.0, the compact format also accepts empty policies.

### Persistent vendor policy management[^november-notes]

5.4.7.0 adds vendor-policy management subcommands to `config-manager`. Pass `--create-missing-dir` to `dnf5 config-manager add-vendor-policy` to let it create a missing policy directory.

### Per-run vendor policy selection[^november-notes]

Starting in 5.4.7.0, the global `--with-vendor-policy=…` option supplies a policy for the current run. Use `--clear-vendor-policies` to clear the policies for that run or `--disable-vendor-policy-source=…` to disable a particular source.

### Per-run vendor change exceptions[^november-notes]

In 5.4.7.0, use `--allow-vendor-change-to=…` to allow changes to a specified vendor and `--allow-vendor-change-from=…` to allow changes away from one.

### Inspecting loaded vendor policies[^november-notes]

In 5.4.7.0, run `dnf5 --dump-vendor-policies` to inspect the loaded vendor-change policies.

### Repository matching in vendor policies[^november-notes]

In 5.4.7.0, a vendor policy's `repoid` filter checks the candidate's repository for an incoming package and the recorded installation repository for an outgoing package.

## Exclusions and dependency policy

### Bypassing configured exclusions

Replace `--disableexcludes=all` with `dnf5 --setopt='disable_excludes=*' upgrade`. DNF5 uses the quoted glob `*` to bypass all configuration-file excludes.

### Selective exclusion bypasses

`excludegroups` and `excludeenvs` accept comma-separated IDs or globs and filter comps objects in all operations. Set `disable_excludes=main` to bypass filters from the main configuration or supply repository IDs or globs to bypass package filters for those repositories.

### Weak dependency exclusions

`exclude_from_weak` takes comma-separated package names or globs. With `exclude_from_weak_autodetect=true` (the default), DNF5 also skips providers of unmet recommends or supplements on the installed system when they would be pulled in as weak dependencies. A regular dependency can still pull them in.

## Configuring library, command, and RPM plugins

### Plugin configuration directories and option naming[^v5400][^november-notes]

DNF5 supports loading plugin configuration from multiple directories.

In 5.4.7.0, use `plugin_conf_dir` for plugin configuration directories. The `pluginconfpath` spelling is deprecated.

### Separate plugin configuration loading[^v5300]

Applications using `libdnf5::Base` can load plugin configuration separately from loading the plugins.

### Disabling library and command plugins

`--disable-plugin` and `--enable-plugin` accept repeatable lists of libdnf5 plugin names or quoted globs, and `--no-plugins` disables all library plugins. To suppress loading DNF5 command plugins, run `DNF5_PLUGINS_DIR= dnf5 --help`.

### RPM transaction plugins[^v5400]

In 5.4.1.0, set `tsflags=noplugins` to disable RPM transaction plugins for a run, as in `sudo dnf5 --setopt=tsflags=noplugins upgrade`.

### Plugin listing in version output

Starting in 5.2.17.0, `dnf5 --version` also lists libdnf5 plugins.

### RHSM container plugin name[^november-notes]

5.4.7.0 renames the libdnf5 plugin `rhsm` to `rhsm-container`. Use the new name when selecting the plugin.

### Local plugin availability and restrictions[^v5300][^v5400]

The `local` plugin is available for DNF5 starting with 5.3.0.0.

The RPM spec disables the build of `libdnf5-plugin-local` on RHEL 10 and newer. In 5.4.1.0, the plugin uses a separate local repository for packages fetched from repositories with GPG checking disabled.

### Systemd inhibitor plugin[^v5400]

5.4.4.0 adds a plugin that acquires a systemd inhibitor lock during DNF5 transactions.

## Actions and Python plugins

### Actions plugin communication[^v5300]

The Actions plugin supports `json` communication mode. After a configuration write, the plugin replies with the actual configuration value.

### Snapper hooks

To retain Snapper snapshots around DNF5 transactions, configure the Actions plugin to invoke Snapper before and after each transaction. The plugin documentation includes a Snapper example. [Actions plugin documentation](https://dnf5.readthedocs.io/en/latest/libdnf5_plugins/actions.8.html)

### Python plugin configuration[^v5300]

`python_plugins_loader` is enabled by its default configuration. Each Python plugin requires a configuration file in `python_plugins_loader.d/`, which the loader reads.

### Python plugin bindings and native extensions[^v5300]

The Python library module is named `libdnf5`. The loader passes wrapped `libdnf5::plugin::IPluginData` to Python plugins.

In 5.4.2.0, the Python plugin loader exports `libpython` symbols globally so native extensions imported by plugins can resolve them.

## Command parsing and terminal output

### Short option values

With a short option, an equals sign becomes part of the value. Use `dnf5 -x bash upgrade` or `dnf5 --exclude=bash upgrade`, since `-x=bash` passes the pattern `=bash`.

### Configuration replacements for global flags

Use the `ip_resolve`, `obsoletes`, and `rpmverbosity` configuration settings via `--setopt` in place of `-4`/`-6`, the global `--obsoletes`, and `--rpmverbosity`, respectively. `--noautoremove` applies only to `remove`, so for other commands use `--setopt=clean_requirements_on_remove=False`.

### End of option parsing

Starting in 5.4.3.0, the libdnf5-cli parser treats arguments after `--` as positional arguments, including those that start with a hyphen.

```sh
dnf5 search -- --example
```

### Argument parsing exit status

DNF5 returns `2` for argument parsing errors and generally returns `1` for errors while processing a command. Individual commands can define additional statuses.

### Terminal interactivity override

Set `DNF5_FORCE_INTERACTIVE=0` to suppress questions even on a terminal. Set it to `1` to allow prompts with redirected input or output.

### Terminal and transaction table width[^v5400][^september-notes]

In 5.4.4.0, set `DNF5_FORCE_COLUMNS` in place of `FORCE_COLUMNS` to override terminal output width, as in `DNF5_FORCE_COLUMNS=100 dnf5 list --installed`.

5.4.5.0 removes the `FORCE_COLUMNS` fallback. 5.4.6.0 fixes how the transaction table handles `DNF5_FORCE_COLUMNS` and non-TTY output width.

### Terminal taskbar progress[^september-notes][^november-notes]

5.4.6.0 reports progress to compatible terminal taskbars using the OSC `9;4` sequence.

5.4.8.0 extends terminal taskbar progress reporting to the RPM transaction itself.

### Zsh completion

DNF5 5.4.1.0 adds native zsh completion.

[^v5300]: Source batch: 5.3.0.0. Specific release qualifications are retained in the guidance.
[^v5400]: Source batch: 5.4.0.0. Specific release qualifications are retained in the guidance.
[^september-notes]: Source batch: 2026-09-rpm-software-management-dnf5-release-notes. Specific release qualifications are retained in the guidance.
[^november-notes]: Source batch: 2026-11-rpm-software-management-dnf5-release-notes. Specific release qualifications are retained in the guidance.
