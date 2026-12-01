# Configuration, Validation, and Parsing

## Migrate behavior flags and defaults

### Behavior flag opt-outs after maturity (`1.10-behavior-changes`)

Set the flag explicitly to `false` under `flags` in `dbt_project.yml` to keep the legacy behavior after its default changes to `true`. The opt-out can still emit deprecation warnings.

### Core 1.12 defaults for hooks, state comparison, and warnings (`1.10-behavior-changes`)

Core 1.12.0 defaults `skip_nodes_if_on_run_start_fails`, `state_modified_compare_more_unrendered_values`, `require_all_warnings_handled_by_warn_error`, and `validate_macro_args` to `true`. The documented date for the corresponding rollout on the platform's Latest release track is September 1, 2026.

### Behavior switches removed in Core 2.0 (`1.10-behavior-changes`)

Core 2.0 makes the new behavior permanent for `require_explicit_package_overrides_for_builtin_materializations`, `require_resource_names_without_spaces`, `source_freshness_run_project_hooks`, `skip_nodes_if_on_run_start_fails`, `state_modified_compare_more_unrendered_values`, `require_yaml_configuration_for_mf_time_spines`, and `require_batched_execution_for_custom_microbatch_strategy`. The Databricks switches `use_info_schema_for_columns` and `use_user_folder_for_python` are also listed for removal in 2.0.

### Project flags in dependencies (`2026-11-dbt-labs-dbt-release-notes`)

In dbt 2.0.11, set behavior and adapter flags in the root `dbt_project.yml`. dbt ignores `flags:` in installed packages' project files.

## Validate resource names and generated schemas

### Spaces in resource names (`1.10`)

Resource names containing spaces are rejected by default. Rename those resources or set `flags.require_resource_names_without_spaces: false` during migration.

### Unique project resource names (`1.10-behavior-changes`)

Core 1.11.0 adds the disabled-by-default `require_unique_project_resource_names` flag to enforce unique resource names within a project.

### Spaces in source and semantic model names (`1.10-behavior-changes`, `1.12`)

In Core 1.12.0, source and semantic model names containing spaces emit a warning by default. Enable `require_source_and_semantic_model_names_without_spaces` to raise an error instead.

### Resource names starting with `+` (`behavior-changes`)

Fusion `2.0.0-preview.208` adds a flag to reject resource names that start with `+`. It defaults to `false` across adapters. Enable it in `dbt_project.yml`.

```yaml
flags:
  require_resource_names_without_plus_prefix: true
```

### Generated schema validation and null schema names (`1.10-behavior-changes`, `1.12.0`)

Starting in Core 1.12.0a1, enable `require_valid_schema_from_generate_schema_name` to enforce valid schema names returned by `generate_schema_name`.

With `require_valid_schema_from_generate_schema_name` enabled, a null return from `generate_schema_name` triggers a deprecation warning. Return a schema name on every branch of a custom override.

### Analysis fully qualified names (`1.10-behavior-changes`)

In Core 1.12.0, enable `require_corrected_analysis_fqns` to use corrected fully qualified names for analyses.

## Validate YAML and SQL configuration

### YAML deprecation event names (`1.10.0`)

Starting in 1.10.5, a missing `+` prefix on a configuration key in `dbt_project.yml` emits `MissingPlusPrefixDeprecation`. Starting in 1.10.7, `PropertyMovedToConfigDeprecation` flags valid node configuration keys that belong under `config`.

### Schema and deprecation diagnostics (`1.10`)

dbt checks project and resource YAML for duplicate keys and unsupported properties or configs, and reports unexpected Jinja blocks. From 1.10.5, JSON Schema validation is adapter-gated and `GenericJSONSchemaValidationDeprecation` is a preview warning. From 1.10.16, SQL model `config()` calls are also validated when the model falls back from static parsing.

### Configuration validation in SQL models (`1.10.0-update-2`)

Core 1.10.3 begins validating configuration declared in SQL model files.

### JSON Schema deprecation warnings (`1.11`)

JSON Schema-based deprecation warnings are enabled by default in 1.11. Starting in 1.11.12, valid model `state` configs such as `pre_clone`, `lag_tolerance`, and `require_fresh_data_from` pass the schema check.

### Invalid project configuration warnings (`1.11.0-update-2`)

Starting in Core 1.11.8, invalid configuration keys in `dbt_project.yml` emit `CustomKeyInConfigDeprecation`.

### Adapter configuration by resource type (`2026-11-dbt-labs-dbt-release-notes`)

In dbt 2.0.11, an adapter-specific config key used on an unsupported resource type emits `DeprecatedConfigKey`. dbt still applies the key from resource YAML or inline `config()` and drops it from `dbt_project.yml`.

### State configuration on snapshots and tests (`2026-11-dbt-labs-dbt-release-notes`)

Core 1.11.17 and 1.12.7 recognize supported dbt State settings on snapshots and data tests during JSON Schema validation.

### Shared projects with dbt v2 (`2026-11-dbt-labs-dbt-release-notes`)

Core 1.12.7 accepts the v2 project keys `info_schema`, `check-paths`, and `checks` and emits a note when it ignores them. When loading a manifest with `--state` or `--defer`, Core skips unsupported resource types such as v2 checks.

### Source override deprecation (`1.10`)

The `overrides` property on a source definition is deprecated starting in 1.10.4.

### Jinja itertools deprecation (`1.10`)

The Jinja context API `modules.itertools` is deprecated starting in 1.10.6.

## Control warnings and inspect deprecations

### Warning selection and escalation (`1.10`)

Use `error` and `warn` in `--warn-error-options` in place of the deprecated `include` and `exclude` keys. Set `flags.require_all_warnings_handled_by_warn_error: true` to apply warning escalation rules to all warning events.

### Silencing warnings in project flags (`1.9.0`)

Set `silence` under `flags.warn_error_options` in `dbt_project.yml` to suppress specific warning events.

```yaml
flags:
  warn_error_options:
    silence: [NoNodesForSelectionCriteria]
```

### Deprecation reporting (`1.10`)

Deprecation messages include the warning event name and dbt prints a summary by default. Run `dbt parse --show-all-deprecations` to see each occurrence.

### Warnings for deprecated Core releases (`1.9.0-update-2`, `1.10.0-update-2`, `1.11.0-update-2`, `1.12.0-update-2`)

dbt warns when the running Core release is deprecated, starting in Core 1.9.11, 1.10.23, 1.11.13, and 1.12.2 on their respective release lines.

### Fusion warning names in Core (`1.12`)

Core accepts shared `warn_error_options` containing Fusion-specific warning names and emits a note when it ignores those names.

## Configure variables, file extensions, and analyses

### Project variables in `vars.yml` (`1.12`)

Declare project variables in `vars.yml` and read them with `var()` in Jinja.

### Environment files (`1.12`)

Core loads variables from `.env`. For example, put `REPORTING_SCHEMA=analytics` in the file and read it with `env_var('REPORTING_SCHEMA')`.

### Jinja-suffixed SQL and Markdown files (`1.10-behavior-changes`, `1.12.0`)

With `allow_jinja_file_extensions` enabled in Core 1.12.0, dbt allows Jinja file extensions, including SQL and Markdown files named like `orders.sql.jinja` and `orders.md.jinja`.

### Jinja suffixes in dbt 2.0.11 (`2026-11-dbt-labs-dbt-release-notes`)

Set `flags: {allow_jinja_file_extensions: true}` in `dbt_project.yml` to use filenames such as `model.sql.j2` and `doc.md.j2`.

### Analysis configuration (`1.12`)

Set `+enabled` under `analyses` in `dbt_project.yml` to control which analyses are available, at either the project or folder level.

```yaml
analyses:
  my_project:
    ad_hoc:
      +enabled: false
```

## Parse changes and reuse cached state

### Singular data tests in partial parsing (`1.10.0`)

Partial parsing picks up YAML configuration for singular data tests.

### Newly versioned models in partial parsing (`1.10.0`)

When a referenced model becomes versioned, partial parsing reparses the nodes that reference it.

### Unit tests of versioned models (`1.11.0-update-2`)

Starting in Core 1.11.13, dbt resolves a unit test's versioned model independently of file parse order, preventing intermittent “references a model that does not exist” errors.

### Disabled data tests in partial parsing (`1.11.0-update-2`)

Starting in Core 1.11.13, partial parsing clears stale disabled generic and singular tests when their schema file is reparsed, preventing false “found two data_tests” errors.

### New files in cached runs (`2026-11-dbt-labs-dbt-release-notes`)

In dbt 2.0.11, `--write-index` and `--dirty` runs load resource files added since the last parse. `--dirty` selects new SQL models and analyses, and `--no-partial-load` disables the cached-state shortcut.

### Python model metadata parsing (`1.11`)

Starting in 1.11.6, the Python model parser recognizes `config.meta_get` calls.

## Use the external project parser

### External project parser (`1.12`)

Run `dbt parse --use-v2-parser` to load the external parser's manifest. The default command is `dbt-core-experimental-parser parse`. Override it with `--v2-parser` or `DBT_ENGINE_V2_PARSER`. The parser package minimum is `2.0.0a4` in Core 1.12.0 and `2.0.0b1` from Core 1.12.1.

### External parser version (`2026-11-dbt-labs-dbt-release-notes`)

Core 1.12.7 requires `dbt-core-experimental-parser>=2.0.11` when using the external parser.

### External parser paths and environment (`1.12.0`)

Core removes its CLI-bound `DBT_ENGINE_*` settings, including `DBT_ENGINE_USE_V2_PARSER`, from the parser subprocess environment and passes state, recorder, and dependency variables through. Paths passed to `--v2-parser` support `~` expansion.

### External parser events (`1.12.0`)

`V2ParserStart` and `V2ParserEnd` track the parser handoff, including startup failures, and require `dbt-protos>=1.0.514`. Subprocess telemetry uses the host invocation ID and `DBT_INVOCATION_ENV=dbt-core-v2-parser`.

### Installed adapter macros with the v2 parser (`1.12.0-update-2`)

Starting in Core 1.12.1, `--use-v2-parser` loads adapter macros from the installed `dbt-<adapter>` package after reading the generated manifest. The installed adapter version therefore determines which macros Core runs.

### Built-in generic tests with the external parser (`2026-09-dbt-labs-dbt-release-notes`)

Core 1.12.4 makes `not_null`, `unique`, `accepted_values`, and `relationships` available at test compile time when loading a Fusion-generated manifest.

### Manifest artifact with the external parser (`2026-09-dbt-labs-dbt-release-notes`)

Starting in Core 1.12.4, `target/manifest.json` written after loading a Fusion-generated manifest includes the adapter macros from the installed adapter that Core uses to compile the project.

### External parser log routing (`2026-09-dbt-labs-dbt-release-notes`)

Core 1.12.4 routes Fusion parser subprocess output through Core's event system. Core applies the severity from each line's JSON-compatible log record when available.

### External parser log format and warning escalation (`2026-10-dbt-labs-dbt-release-notes`)

Core 1.12.6 requests `--log-format otel` from the external parser, preserves its error and warning codes, and filters out span records. A stray parser stderr line on its own is nonfatal under `--warn-error`.

### Compiled SQL in external-parser manifests (`2026-10-dbt-labs-dbt-release-notes`)

Core 1.12.6 persists `compiled_code` in `manifest.json` for compiled nodes when using `--use-v2-parser`.

## Configure macros and override precedence

### Macro argument validation (`1.10`)

Set `flags: {validate_macro_args: true}` in `dbt_project.yml` to validate documented macro argument names and types.

### Macro configuration blocks (`1.11`)

Starting in 1.11.8, macro properties support `meta` and `docs` under `config`.

```yaml
macros:
  - name: normalize_text
    config:
      meta: {owner: analytics}
      docs: {show: false}
```

### Null equality in the equals macro (`1.10-behavior-changes`)

Core 1.9.0 adds the disabled-by-default `enable_truthy_nulls_equals_macro` flag. Enable it to make the `equals` macro treat two nulls as equal.

### Built-in macro override precedence (`2026-11-dbt-labs-dbt-release-notes`)

Core 1.12.7 leaves `builtin_macros_prefer_overrides` off by default. To let calls that search an internal package, such as built-in calls through `adapter.execute_macro`, prefer an adapter implementation over the base dbt macro and give root-project overrides highest precedence, set `flags: {builtin_macros_prefer_overrides: true}` in `dbt_project.yml`.

### Root project macro overrides (`2026-11-dbt-labs-dbt-release-notes`)

In dbt 2.0.11, adapter macro calls made by the engine also honor project-level overrides such as `create_schema`.

## Configure engine environment variables

### Engine environment variables (`1.11`)

Core reserves the `DBT_ENGINE` prefix for engine environment variables, including record-mode settings. Starting in 1.11.8, the CLI recognizes this prefix.

### Engine state environment variables (`1.12.0`)

Core recognizes `DBT_ENGINE_STATE_EMIT_REUSED_STATUS`, `DBT_ENGINE_STATE_OAUTH_CLIENT_ID`, `DBT_ENGINE_STATE_AUTH_URL`, `DBT_ENGINE_STATE_TOKEN_URL`, and `DBT_ENGINE_STATE_API_URL`.

### Engine environment variable names (`2026-11-dbt-labs-dbt-release-notes`)

In dbt 2.0.11, use `DBT_ENGINE_AI_PROVIDER` for the AI provider, `DBT_ENGINE_GENERATE_INFO_SCHEMA` for `--generate-info-schema`, and `DBT_ENGINE_INFO_SCHEMA_DIR` for `--info-schema-dir`. Update scripts that set `DBT_AI_PROVIDER`, `DBT_GENERATE_INFO_SCHEMA`, or `DBT_INFO_SCHEMA_DIR`.
