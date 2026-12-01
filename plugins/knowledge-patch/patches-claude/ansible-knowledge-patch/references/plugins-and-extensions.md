# Plugins and Extensions

## Deprecated and removed extension interfaces

### External strategy plugins

Source batch: `2.19-2.20`.

2.19 deprecates strategy plugins outside `ansible.builtin`, ends their backward-compatibility guarantees, and plans to remove support for them in a future release.

### Vars plugin API

Source batch: `2.19-2.20`.

2.20 removes the legacy `get_host_vars` and `get_group_vars` fallback, so inherit from `BaseVarsPlugin` and implement `get_vars` in custom vars plugins. Use the `vars` and `varnames` lookups for playbook access as the internal variable cache is scheduled for removal in 2.24.

### Module utility migrations

Source batch: `2.21.2`.

`ansible.module_utils.six` and the `basic` platform helper APIs are deprecated for removal in 2.24. Migrate to native Python, `platform.system()`, `ansible.module_utils.common.sys_info.get_platform_subclass()`, and `ansible.module_utils.common._utils.get_all_subclasses()` as applicable.

### Removed compatibility options and APIs

Source batch: `2.21.2`.

The Paramiko plug-in and `ansible.module_utils.compat.paramiko` have been removed, and `connection: smart` or `connection: persistent` no longer falls back to Paramiko. Remove the `required` argument to `get_bin_path`, imports of `safe_eval` from module utilities, use of the `auto_legacy` interpreter modes, and the `git` module's `gpg_whitelist` alias.

## Lookups and collection imports

### Lookup plugin signatures

Source batch: `2.19-2.20`.

2.19 always passes a list as the first positional argument to a lookup plugin's `run` method. Calls made with `with_<lookup>` also stop setting the plugin's `_subdir` attribute.

### First-found lookup inputs

Source batch: `2.19-2.20`.

In 2.19, templated `files` or `paths` lists discard individual undefined entries with a warning and still try the remaining candidates. Pass lists explicitly, since splitting paths on commas, semicolons, or colons is deprecated.

### Discovering compiled Python extensions in collections

Source batch: `2.21.3`.

`pkgutil.iter_modules()` now discovers compiled Python extension modules in packages on a collection path.

## Action and connection plugin interfaces

### Registering host variables from action plugins

Source batch: `2.21.2`.

Custom action plugins can call `ActionBase.register_host_variables()` to register variables at different precedence layers. This gives plugin authors a direct route to host variables independent of fact injection.

### Connection plugin pipelining

Source batch: `2.21.2`.

The connection attributes `has_native_async` and `always_pipeline_modules` are soft-deprecated. Override `is_pipelining_enabled(self, wrap_async=False)` to customize pipelining.

### Controller plugin terminal I/O

Source batch: `2.19-2.20`.

In 2.19, worker processes have detached standard streams. Controller-side plugins running in a worker must use `Display` to interact with the terminal.

## Callbacks and plugin configuration

### Callback and inventory configuration

Source batch: `2.21.2`.

Callback plugins can use extra variables for configuration, and the default callback has `display_included_hosts` to control `included:` banners, variable support for `display_skipped_hosts`, and configurable YAML line width. The `generator` inventory plugin also supports extra variables.

### Deprecated callback plugins

Source batch: `2.21.3`.

The `tree` and `oneline` callback plugin documentation now marks both plugins as deprecated.

### Plugin option masking and sanity tests

Source batch: `2026-10-ansible-core-release-notes`.

In 2.21.5, `ansible-test sanity --test validate-modules` accepts `secret` in plugin option documentation. Masking the option value in output takes effect in ansible-core 2.22 and later.

```yaml
options:
  access_token:
    description: API token used to authenticate requests.
    type: str
    secret: true
```
