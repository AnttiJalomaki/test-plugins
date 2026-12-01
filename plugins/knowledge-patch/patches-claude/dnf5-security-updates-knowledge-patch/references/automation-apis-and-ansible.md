# Automation, APIs, and Ansible

## Opening and authorizing D-Bus sessions

### D-Bus session options

`org.rpm.dnf.v0.SessionManager.open_session()` takes an `a{sv}` and returns the object path for subsequent calls on the session interfaces. The boolean `load_system_repo` and `load_available_repos` both default to true, `config` takes a string-to-string map (`a{ss}`), and the string options `releasever` and `locale` set repository substitutions and the language of session messages, respectively.

```python
import dbus

session_path = session_manager.open_session(dbus.Dictionary({
    "load_available_repos": dbus.Boolean(False),
    "locale": "C",
}, signature="sv"))
```

### D-Bus session ownership[^november-notes]

The 5.4.7.0 daemon enforces ownership of a session by its D-Bus sender. Use the same bus connection that opened the session for subsequent calls on its object path.

### Daemon authorization prompts[^v52160]

D-Bus callers can set the `interactive` option to control whether these operations may prompt for authorization: `Rpm::system_upgrade()`, `Offline::cancel()`, `Offline::clean()`, `Offline::set_finish_action()`, `Repo::confirm_key()`, `Repo::enable()`, `Repo::disable()`, `Goal::do_transaction()`, and `Base::clean()`.

### D-Bus authorization options

Use `Base.clean_with_options()`, `rpm.Repo.{enable,disable,confirm_key}_with_options()`, or `Offline.{cancel,set_finish_action}_with_options()` to pass the boolean `interactive` in the options dictionary. The default is true, the shorter forms use empty options, and an authentication prompt can hold the call open for up to two minutes.

### Transaction authorization[^v5400]

In 5.4.3.0, polkit rules can distinguish `execute_transaction` from `execute_trusted_transaction`. The `manifest install` and `module` subcommands require privileges.

### Daemon key imports for wheel users

Starting in 5.2.17.0, the daemon's authorization policy allows members of `wheel` to authorize an RPM key import without a password prompt.

## Querying repositories and packages over D-Bus

### Repository metadata and cache operations over D-Bus

On the session, `Base.read_all_repos()` explicitly loads repository metadata and reports success, and `Base.clean_with_options(cache_type, options)` returns `(success, error_msg)`. The cache types are `all`, `packages`, `metadata`, `dbcache`, and `expire-cache`.

### D-Bus cache update signals[^november-notes]

Starting in 5.4.8.0, the daemon emits `cache_updated` only when repository metadata has been loaded.

### D-Bus repository query scope

`rpm.Repo.list()` defaults to enabled repositories. Pass `enable_disable="disabled"` for disabled repositories or `"all"` for both, and use `patterns` to match repository IDs and `repo_attrs` to select returned fields.

### D-Bus package query scope and matching

`rpm.Rpm.list()` defaults to `scope="all"` and also accepts `installed`, `available`, `upgrades`, and `upgradable`. Pattern matching defaults to case-insensitive (`icase`), includes source RPMs (`with_src`), and enables all four matchers (`with_nevra`, `with_provides`, `with_filenames`, and `with_binaries`).

```python
packages = rpm.list({
    "scope": "available",
    "patterns": ["bash"],
    "with_src": dbus.Boolean(False),
    "latest-limit": dbus.Int32(1),
    "package_attrs": ["name", "evr", "arch", "repo_id"],
})
```

Use the list-valued `arch` and `repo` filters to restrict architectures and repositories, and the integer `latest-limit` to cap versions per name and architecture. The capability filter `whatdepends` covers requirements, enhancements, recommendations, suggestions, and supplements.

### Streaming D-Bus package queries and completion errors[^november-notes]

`rpm.Rpm.list_fd(options, writable_fd)` uses the same filters as `list()` and streams one JSON object per package to the descriptor. Drain the pipe while the daemon writes because a full pipe has a 30-second timeout, and match the returned transfer ID to `write_to_fd_finished(success, transfer_id, error_msg)` to check the result after the daemon closes its descriptor.

Starting in 5.4.8.0, errors from `rpm.Rpm.list_fd()` can arrive through that completion signal. A returned transfer ID alone does not establish that the query succeeded.

## Resolving and executing D-Bus transactions

### D-Bus package jobs and goal resolution

Queue package jobs on `rpm.Rpm`, then call `Goal.resolve()` before `Goal.do_transaction()`. The `install` and `upgrade` jobs take `repo_ids`, `install` also takes `skip_broken` and `skip_unavailable`, and the resolver takes `allow_erasing`, which defaults to false.

```python
rpm.install(["bash"], {"skip_unavailable": dbus.Boolean(False)})
items, result = goal.resolve({"allow_erasing": dbus.Boolean(False)})
```

### D-Bus resolution results

`Goal.resolve()` returns `(items, result)`, where result `0` is clean, `1` is resolved with informational messages or warnings, and `2` is failure. Each item is an `(object_type, action, reason, item_attrs, object_attrs)` tuple (`a(sssa{sv}a{sv})` for the array), with string enum values and optional item attributes such as `replaces` (package IDs) and `reason_change_group_id`.

### D-Bus resolution diagnostics

Use `Goal.get_transaction_problems_string()` for display text or `Goal.get_transaction_problems()` for maps with `action` and `problem`. Check for optional `spec`, `goal_job_settings`, `additional_data`, and `solver_problems` when consuming the structured reply.

### Daemon download-only transactions[^v52160]

The daemon can run a resolved transaction in download-only mode to fetch its packages without installing them.

### D-Bus transaction execution and cancellation

Pass the history comment as `comment` to `Goal.do_transaction()` and set both `offline` and `downloadonly` to true to prepare offline files without scheduling execution. `Goal.cancel()` returns `(success, error_msg)` and can cancel only during package download, while `Goal.reset()` clears the prepared RPM transaction so the session can be used again.

```python
goal.do_transaction({
    "offline": dbus.Boolean(True),
    "downloadonly": dbus.Boolean(True),
})
```

### D-Bus release upgrade mode

Open the session with `releasever` set to the target release before calling `rpm.Rpm.system_upgrade()` and resolving the goal. The default `mode="distrosync"` allows downgrades to match the new release, and `mode="upgrade"` keeps newer installed versions.

### Offline transaction ownership over D-Bus

`Offline.get_status()` returns `(pending, transaction_status)` for DNF5 offline work. Cancellation succeeds when there is nothing scheduled and refuses work scheduled by another tool, cleanup removes DNF5's stored offline files and downloaded packages, and `set_finish_action()` accepts `poweroff` or the default `reboot` and may fail unless libdnf5 scheduled the transaction.

### Offline transaction scheduling and cancellation[^v5400]

In 5.4.2.0, D-Bus clients can call `Offline.schedule_for_next_boot()` to schedule a staged transaction, and cancellation returns its status to `download-complete`. In 5.4.3.0, a successful online transaction invalidates the offline transaction.

### Invalid offline transactions in the daemon[^september-notes]

Starting in 5.4.6.0, DNF5 daemon clients only see valid offline transactions.

### D-Bus download and key-import events

Correlate `Base` download events by session path and download ID, and interpret `download_end` status `0` as downloaded, `1` as already present, and `2` as an error. For a `repo_key_import_request`, use the fingerprint and other key details from the signal to make the decision and send the request's key ID and the boolean decision to `rpm.Repo.confirm_key()` on that session.

### Daemon key-import events[^v5400]

In 5.4.2.1, D-Bus clients can listen for the informational `repo_key_imported` signal. The daemon also passes the caller's `interactive` option through to key-import callbacks.

### D-Bus transaction progress and completion

On `rpm.Rpm`, use `transaction_after_complete(session_path, success)` for the RPM result and `transaction_action_stop` to close out per-package progress. The daemon limits `transaction_action_progress` to one event per 400 ms, so small packages can finish with zero or only initial progress events.

## Querying groups, advisories, and history over D-Bus

### D-Bus group query matching

`comps.Group.list()` matches `patterns` against group IDs by default, with name matching and hidden groups disabled until `match_group_name` and `with_hidden` are enabled. Use `scope` (`all`, `installed`, or `available`), `contains_pkgs`, `attributes`, and `lang` to select the groups, result fields, and translation language.

### Daemon group and history attributes[^v5400]

Daemon comps group responses include `translated_name` and `translated_description`. 5.4.3.0 adds `History.list()`, includes `transaction_time` in `History.recent_changes()` responses, and exposes the package attribute `install_time`.

### D-Bus advisory availability

`Advisory.list()` defaults to `availability="available"`, which selects advisories containing newer versions of installed packages. Use `updates` to require an available update as well, `installed` for advisories with equal or older versions of installed packages, or `all` for all advisories.

### D-Bus advisory matching

Use exact advisory IDs in `names` and package base-name globs in `contains_pkgs`. Select output fields with `advisory_attrs`, classifications with `types` and `severities`, specific references with `reference_bzs` or `reference_cves` (both string lists), or reference presence with the booleans `with_bz` and `with_cve`.

```python
advisories = advisory.list({
    "availability": "updates",
    "contains_pkgs": ["kernel*"],
    "types": ["security"],
    "advisory_attrs": ["name", "severity", "references"],
})
```

### D-Bus recent package changes

`History.recent_changes()` takes a signed 64-bit Unix timestamp in `since` and returns a dictionary keyed by `installed`, `removed`, `upgraded`, or `downgraded`, each with an array of package dictionaries. Removed entries carry only `name`, `arch`, and `evr`, while upgrade and downgrade entries show the current version and add `original_evr`.

### D-Bus history filters and advisory ranges

Use the boolean flags `installed_packages`, `removed_packages`, `upgraded_packages`, and `downgraded_packages` to suppress individual categories (all are enabled by default), and `package_attrs` to change the default projection of `name`, `summary`, `evr`, and `arch`. Upgrades include advisories for the resulting version by default, and `all_advisories=true` with `include_advisory=true` expands that list to intervening versions.

## Developing against libdnf5

### Package access in libdnf5

Iterate over `PackageSet` after migrating callers of the removed `operator[]`. `Package::get_epoch()` returns `std::string`, and the old ambiguous size accessor is replaced by `Package::get_download_size()` and `Package::get_install_size()`.

### Priority and latest-version query filters

Combine `query.filter_priority()` with the relevant latest, upgrade, or obsoletes filter to replace the old priority-aware query selectors. `filter_latest_evr()` selects the latest per name and architecture, corresponding to the old `HY_PKG_LATEST_PER_ARCH`.

### Package query filter for installation repositories[^v52160]

Use `libdnf5::rpm::PackageQuery::filter_from_repo_id()` to filter packages by their recorded installation repository.

### Repository filters in libdnf5 goals[^v52160]

Upgrade, downgrade, distro-sync, reinstall, and remove jobs honor `set_from_repo_ids()` when selecting installed packages. The all-packages resolution path applies `to_repo_ids` when selecting available candidates.

### Package-query dependency checks[^v5400]

Use `libdnf5::rpm::PackageQuery::is_dep_satisfied()` to check a dependency against the query's package set. The `repoclosure` command uses this check.

### Dependency inspection API[^november-notes]

In 5.4.7.0, libdnf5's RPM `Reldep` API exposes a dependency's operator and operands.

### Install-only policy in libdnf5

Configure install-only packages and limits in the main configuration on `Base`. The `dnf_sack_*_installonly` and `dnf_sack_*_installonly_limit` accessors were removed.

### Comps type preference[^v5300]

Use `CompsTypePreferred` in libdnf5 to set the preferred comps type for operations that can match groups and environments.

### Repository overrides in libdnf5[^v5400]

In 5.4.3.0, applications can apply repository configuration overrides through the `RepoSack` API.

### Escaped string-container options[^v5400]

`OptionStringContainer::from_string()` recognizes escaped characters, and `to_string()` escapes entries and uses the corrected delimiter when serializing them.

### Configuration binding iteration[^v5400]

The libdnf5 language bindings support iterating over `OptionBinds` entries.

### Proxy authentication methods

`proxy_auth_method()` on `ConfigMain` and `ConfigRepo` now returns `OptionStringSet` in place of `OptionEnum<std::string>`. A configuration can select several methods, for example `proxy_auth_method=basic,digest`.

### Vendor policy management API[^september-notes]

In 5.4.5.0, `libdnf5::base::VendorChangeManager` exposes methods to manage policy files, query policies, and convert policy formats. The `save_policy_from_*` methods accept `allow_replace`, and `remove_policy_file()` returns the removed file's path. `VendorChangeManagerError` is public and available through the SWIG bindings.

## Developing plugins and interactive frontends

### Native plugin development

DNF5's C++ command plugins implement CLI commands, and its C++ libdnf5 plugins run library hooks. To test a command plugin, set `DNF5_PLUGINS_DIR` to its build directory, and for a library plugin set `LIBDNF_PLUGINS_CONFIG_DIR` or `pluginconfpath` for its configuration and `pluginpath` for its binary.

```sh
DNF5_PLUGINS_DIR="$PWD/build/dnf5-plugins/template_plugin" dnf5 --help
```

### Repository option helpers for command plugins

The DNF5 CLI helpers `create_from_repo_option` and `create_installed_from_repo_option` are public API in 5.2.17.0. Command plugins can reuse them when adding those repository filters.

### Plugin cleanup hooks[^v5400]

In 5.4.4.0, native plugins can implement the `IPlugin2_2` interface to receive cleanup hooks.

### Interaction callbacks[^v5400]

In 5.4.4.0, frontends can register `InteractionCallbacks` on `Base` with `set_interaction_callbacks()`, including through the SWIG bindings. The API supports the `ABORT` return value and provides `TextValidator` and `TextValidatorCallback` for validating input.

### Expired signing key prompts

In 5.4.4.0, frontends receive prompts from the `expired-pgp-keys` plugin through `InteractionCallbacks`.

## Using Ansible

### Ansible bindings and interpreter selection

`ansible.builtin.dnf5` needs `python3-libdnf5` on the module host and searches system-owned interpreters if the selected interpreter cannot import it. In ansible-core 2.19+, `auto_install_module_deps` defaults to true and permits an install attempt if the bindings are missing, after which the module can respawn under an interpreter that has them.

### Ansible bindings on clean installs

Early clean Fedora 41 installs could omit `python3-libdnf5`, which was present after an upgrade from Fedora 40. If an affected playbook cannot bootstrap the bindings, install them first with `sudo dnf5 install python3-libdnf5`.

### Ansible transaction plugin controls

`enable_plugin` and `disable_plugin` require `python3-libdnf5` 5.2.0.0 or later and apply to the transaction only. If both lists include the same plugin, `disable_plugin` wins.

### Ansible package specifications and downgrades

The module accepts `@Group name`, absolute paths to files provided by a package, and version comparisons such as `httpd >= 2.4` with spaces around the operator. Prefer an explicit package version when using `allow_downgrade` because wildcards can yield unexpected results and dependency changes can make the task non-idempotent.

```yaml
- name: Install Apache 2.4 or newer
  ansible.builtin.dnf5:
    name: httpd >= 2.4
    state: present
```

### Ansible update and download options

The `security` and `bugfix` filters apply with `state: latest` and also constrain dependencies. `update_only` covers `present` and `latest`, and `download_dir` takes effect with `download_only: true`.

### Ansible solver defaults and compatibility options

Since ansible-core 2.17, the distribution sets the default for `best` and its inverse `nobest`. `lock_timeout` and `validate_certs` are accepted no-ops, with DNF5 itself handling the download of HTTPS RPM URLs.

### Ansible task modes and result fields

The module supports check and diff modes and has no support for `async`. Its `rc` is `0` on success or `1` on failure, with strings in `results` on success or `failures` on failure.

[^v52160]: Source batch: 5.2.16.0. Specific release qualifications are retained in the guidance.
[^v5300]: Source batch: 5.3.0.0. Specific release qualifications are retained in the guidance.
[^v5400]: Source batch: 5.4.0.0. Specific release qualifications are retained in the guidance.
[^september-notes]: Source batch: 2026-09-rpm-software-management-dnf5-release-notes. Specific release qualifications are retained in the guidance.
[^november-notes]: Source batch: 2026-11-rpm-software-management-dnf5-release-notes. Specific release qualifications are retained in the guidance.
