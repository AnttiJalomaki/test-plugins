# Plugins and Extensions

## API removals and migrations

### Removed compatibility options and APIs

The Paramiko plug-in and `ansible.module_utils.compat.paramiko` have been removed, and `connection: smart` or `connection: persistent` no longer falls back to Paramiko. Remove the `required` argument to `get_bin_path`, imports of `safe_eval` from module utilities, use of the `auto_legacy` interpreter modes, and the `git` module's `gpg_whitelist` alias.

(Batch `2.21.2`.)

### Vars plugin API

2.20 removes the legacy `get_host_vars` and `get_group_vars` fallback, so inherit from `BaseVarsPlugin` and implement `get_vars` in custom vars plugins. Use the `vars` and `varnames` lookups for playbook access as the internal variable cache is scheduled for removal in 2.24.

(Batch `2.19-2.20`.)

### Module utility migrations

`ansible.module_utils.six` and the `basic` platform helper APIs are deprecated for removal in 2.24. Migrate to native Python, `platform.system()`, `ansible.module_utils.common.sys_info.get_platform_subclass()`, and `ansible.module_utils.common._utils.get_all_subclasses()` as applicable.

(Batch `2.21.2`.)

### Connection plugin pipelining

The connection attributes `has_native_async` and `always_pipeline_modules` are soft-deprecated. Override `is_pipelining_enabled(self, wrap_async=False)` to customize pipelining.

(Batch `2.21.2`.)

### External strategy plugins

2.19 deprecates strategy plugins outside `ansible.builtin`, ends their backward-compatibility guarantees, and plans to remove support for them in a future release.

(Batch `2.19-2.20`.)

## Lookup and action plugin contracts

### Lookup plugin signatures

2.19 always passes a list as the first positional argument to a lookup plugin's `run` method. Calls made with `with_<lookup>` also stop setting the plugin's `_subdir` attribute.

(Batch `2.19-2.20`.)

### Registering host variables from action plugins

Custom action plugins can call `ActionBase.register_host_variables()` to register variables at different precedence layers. This gives plugin authors a direct route to host variables independent of fact injection.

(Batch `2.21.2`.)

### Explicit failure in custom modules and actions

Use `fail_json()` in modules or return `failed: true` from actions to report failure explicitly. Inferring failure from a nonzero `rc` when `failed` is absent is scheduled for deprecation in 2.22.

(Batch `2.21.2`.)

## Callbacks, inventory configuration, and terminal I/O

### Deprecated callback plugins

The `tree` and `oneline` callback plugin documentation now marks both plugins as deprecated.

(Batch `2.21.3`.)

### Callback and inventory configuration

Callback plugins can use extra variables for configuration, and the default callback has `display_included_hosts` to control `included:` banners, variable support for `display_skipped_hosts`, and configurable YAML line width. The `generator` inventory plugin also supports extra variables.

(Batch `2.21.2`.)

### Controller plugin terminal I/O

In 2.19, worker processes have detached standard streams. Controller-side plugins running in a worker must use `Display` to interact with the terminal.

(Batch `2.19-2.20`.)

## Collection extension discovery

### Discovering compiled Python extensions in collections

`pkgutil.iter_modules()` now discovers compiled Python extension modules in packages on a collection path.

(Batch `2.21.3`.)

## Credential masking and secret options

### URL credential masking in module utilities

2.21.4 adds the `mask_url` module utility to redact embedded authentication data before displaying or returning a URL. It also masks passwords in URLs with an empty username, such as `redis://:password@host`.

(Batch `2026-09-ansible-core-release-notes`.)

### URL masking when parsing fails

In 2.21.6, `mask_url` prevents disclosure of the original URL when parsing raises an exception.

(Batch `2026-11-ansible-core-release-notes`.)

### URL credentials in output and errors

In 2.21.4, `apt_key`, `get_url`, `rpm_key`, `uri`, and the `url` lookup mask URL authentication data in displayed output and returned values. Errors from `ansible.module_utils.urls` also mask authentication data in embedded URLs.

(Batch `2026-09-ansible-core-release-notes`.)

### Plugin option masking and sanity tests

In 2.21.5, `ansible-test sanity --test validate-modules` accepts `secret` in plugin option documentation. Masking the option value in output takes effect in ansible-core 2.22 and later.

```yaml
options:
  access_token:
    description: API token used to authenticate requests.
    type: str
    secret: true
```

(Batch `2026-10-ansible-core-release-notes`.)
