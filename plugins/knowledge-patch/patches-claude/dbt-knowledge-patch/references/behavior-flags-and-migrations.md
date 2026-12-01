# Behavior Flags and Migrations

## Behavior defaults and migration controls

### Behavior flag opt-outs after maturity

(1.10-behavior-changes) Set the flag explicitly to `false` under `flags` in `dbt_project.yml` to keep the legacy behavior after its default changes to `true`. The opt-out can still emit deprecation warnings.

### Core 1.12 defaults for hooks, state comparison, and warnings

(1.10-behavior-changes) Core 1.12.0 defaults `skip_nodes_if_on_run_start_fails`, `state_modified_compare_more_unrendered_values`, `require_all_warnings_handled_by_warn_error`, and `validate_macro_args` to `true`. The documented date for the corresponding rollout on the platform's Latest release track is September 1, 2026.

### Run hook failures

(1.9) Set `flags: {skip_nodes_if_on_run_start_fails: true}` in `dbt_project.yml` to skip node execution when an `on-run-start` hook fails. The `results` exposed to `on-run-end` omit hook results.

### Behavior switches removed in Core 2.0

(1.10-behavior-changes) Core 2.0 makes the new behavior permanent for `require_explicit_package_overrides_for_builtin_materializations`, `require_resource_names_without_spaces`, `source_freshness_run_project_hooks`, `skip_nodes_if_on_run_start_fails`, `state_modified_compare_more_unrendered_values`, `require_yaml_configuration_for_mf_time_spines`, and `require_batched_execution_for_custom_microbatch_strategy`. The Databricks switches `use_info_schema_for_columns` and `use_user_folder_for_python` are also listed for removal in 2.0.

### Project flags in dependencies

(2026-11-dbt-labs-dbt-release-notes) In dbt 2.0.11, set behavior and adapter flags in the root `dbt_project.yml`. dbt ignores `flags:` in installed packages' project files.

### Unstable feature flags

(2026-11-dbt-labs-dbt-release-notes) In dbt 2.0.11, set registered unstable features using `--feature NAME[=VALUE]` or the `DBT_ENGINE_FEATURES` environment variable.

## Deprecated options and properties

### CLI option deprecations

(1.10) Replace the deprecated model selection aliases `--models`, `--model`, and `-m` with `--select`. The `--output` and `-o` options for `dbt source freshness` are also deprecated.

### Source override deprecation

(1.10) The `overrides` property on a source definition is deprecated starting in 1.10.4.

### Jinja itertools deprecation

(1.10) The Jinja context API `modules.itertools` is deprecated starting in 1.10.6.

### Snowflake project quoting

(1.10) From 1.10.11, project-level `quoting.snowflake_ignore_case` has no effect.

## Resource naming

### Spaces in resource names

(1.10) Resource names containing spaces are rejected by default. Rename those resources or set `flags.require_resource_names_without_spaces: false` during migration.

### Spaces in source and semantic model names

(1.10-behavior-changes; 1.12) Core 1.12.0 adds a separate opt-in check for spaces in source and semantic model names. These names emit a warning by default; enable `require_source_and_semantic_model_names_without_spaces` to raise an error instead.

### Unique project resource names

(1.10-behavior-changes) Core 1.11.0 adds the disabled-by-default `require_unique_project_resource_names` flag to enforce unique resource names within a project.

### Resource names starting with `+`

(behavior-changes) Fusion `2.0.0-preview.208` adds a flag to reject resource names that start with `+`. It defaults to `false` across adapters. Enable it in `dbt_project.yml`.

```yaml
flags:
  require_resource_names_without_plus_prefix: true
```

## Configuration validation

### Schema and deprecation diagnostics

(1.10) dbt checks project and resource YAML for duplicate keys and unsupported properties or configs, and reports unexpected Jinja blocks. From 1.10.5, JSON Schema validation is adapter-gated and `GenericJSONSchemaValidationDeprecation` is a preview warning. From 1.10.16, SQL model `config()` calls are also validated when the model falls back from static parsing.

### Configuration validation in SQL models

(1.10.0-update-2) Core 1.10.3 begins validating configuration declared in SQL model files.

### YAML deprecation event names

(1.10.0) Starting in 1.10.5, a missing `+` prefix on a configuration key in `dbt_project.yml` emits `MissingPlusPrefixDeprecation`. Starting in 1.10.7, `PropertyMovedToConfigDeprecation` flags valid node configuration keys that belong under `config`.

### JSON Schema deprecation warnings

(1.11) JSON Schema-based deprecation warnings are enabled by default in 1.11. Starting in 1.11.12, valid model `state` configs such as `pre_clone`, `lag_tolerance`, and `require_fresh_data_from` pass the schema check.

### Invalid project configuration warnings

(1.11.0-update-2) Starting in Core 1.11.8, invalid configuration keys in `dbt_project.yml` emit `CustomKeyInConfigDeprecation`.

### Databricks configuration warnings

(1.12.0-update-2) Starting in Core 1.12.2, JSON Schema validation recognizes the Databricks adapter settings `query_tags`, `zorder`, `options`, `unique_tmp_table_suffix`, and `skip_optimize`. These settings no longer trigger `CustomKeyInConfigDeprecation`.

### Databricks configuration validation

(2026-11-dbt-labs-dbt-release-notes) Core 1.12.7 recognizes `access_control_list` and `notebook_access_control_list` for Databricks Python models and accepts `use_materialization_v2` during JSON Schema validation.

### Adapter configuration by resource type

(2026-11-dbt-labs-dbt-release-notes) In dbt 2.0.11, an adapter-specific config key used on an unsupported resource type emits `DeprecatedConfigKey`. dbt still applies the key from resource YAML or inline `config()` and drops it from `dbt_project.yml`.

### Generated schema validation and null returns

(1.10-behavior-changes; 1.12.0) Starting in Core 1.12.0a1, enable `require_valid_schema_from_generate_schema_name` to enforce valid schema names returned by `generate_schema_name`. In Core 1.12.0, with this flag enabled, a null return triggers a deprecation warning. Return a schema name on every branch of a custom override.

## Warning reporting and escalation

### Deprecation reporting

(1.10) Deprecation messages include the warning event name and dbt prints a summary by default. Run `dbt parse --show-all-deprecations` to see each occurrence.

### Warning selection and escalation

(1.10) Use `error` and `warn` in `--warn-error-options` in place of the deprecated `include` and `exclude` keys. Set `flags.require_all_warnings_handled_by_warn_error: true` to apply warning escalation rules to all warning events.

### Silencing warnings in project flags

(1.9.0) Set `silence` under `flags.warn_error_options` in `dbt_project.yml` to suppress specific warning events.

```yaml
flags:
  warn_error_options:
    silence: [NoNodesForSelectionCriteria]
```

### Fusion warning names in Core

(1.12) Core accepts shared `warn_error_options` containing Fusion-specific warning names and emits a note when it ignores those names.

### Warnings for deprecated Core releases

(1.9.0-update-2; 1.10.0-update-2; 1.11.0-update-2; 1.12.0-update-2) dbt warns when the running Core release is deprecated, starting in Core 1.9.11, 1.10.23, 1.11.13, and 1.12.2 for their respective release lines.

## Macro validation, null equality, and lookup precedence

### Macro argument validation

(1.10) Set `flags: {validate_macro_args: true}` in `dbt_project.yml` to validate documented macro argument names and types.

### Null equality in the equals macro

(1.10-behavior-changes) Core 1.9.0 adds the disabled-by-default `enable_truthy_nulls_equals_macro` flag. Enable it to make the `equals` macro treat two nulls as equal.

### Package-first ref lookup

(1.10-behavior-changes) Core 1.11.0 adds the disabled-by-default `require_ref_searches_node_package_before_root` flag. With it enabled, `ref()` searches the calling node's package before the root project.

### Built-in macro override precedence

(2026-11-dbt-labs-dbt-release-notes) Core 1.12.7 leaves `builtin_macros_prefer_overrides` off by default. To let calls that search an internal package, such as built-in calls through `adapter.execute_macro`, prefer an adapter implementation over the base dbt macro and give root-project overrides highest precedence, set `flags: {builtin_macros_prefer_overrides: true}` in `dbt_project.yml`.

### Root project macro overrides

(2026-11-dbt-labs-dbt-release-notes) In dbt 2.0.11, adapter macro calls made by the engine also honor project-level overrides such as `create_schema`.

## Test and analysis opt-ins

### SQL headers in test configuration

(1.10-behavior-changes) Core 1.12.0 adds `require_sql_header_in_test_configs` as a disabled-by-default opt-in for handling `sql_header` in test configs.

### Analysis fully qualified names

(1.10-behavior-changes) In Core 1.12.0, enable `require_corrected_analysis_fqns` to use corrected fully qualified names for analyses.

## Adapter behavior flags

### Databricks column discovery and Python notebooks

(1.10-behavior-changes) In `dbt-databricks` 1.9.0, enable `use_info_schema_for_columns` to get column metadata from the information schema. Enable `use_user_folder_for_python` to place Python model notebooks in the user's folder.

### Databricks materializations

(1.10-behavior-changes) In `dbt-databricks` 1.10.0, set `flags: {use_materialization_v2: true}` in `dbt_project.yml` to opt into the restructured materializations.

### Databricks managed Iceberg

(1.10-behavior-changes) `use_managed_iceberg` is available in `dbt-databricks` 1.11.0 and enabled by default in adapter 1.12.0.

### Databricks insert overwrite

(1.10-behavior-changes) `dbt-databricks` 1.11.0 introduces and enables `use_replace_on_for_insert_overwrite` by default, so the `insert_overwrite` strategy uses `REPLACE ON`.

### Databricks relation metadata

(1.10-behavior-changes) In `dbt-databricks` 1.12.0, enable `use_describe_as_json_for_relation_metadata` to look up relation metadata with `DESCRIBE AS JSON`.

### Redshift autocommit statements

(1.10-behavior-changes) In `dbt-redshift` 1.12.0, enable `redshift_skip_autocommit_transaction_statements` to skip transaction statements for autocommit.

### BigQuery batched source freshness

(1.10-behavior-changes) `dbt-bigquery` introduces batched source freshness in 1.11.0rc2 behind the disabled-by-default `bigquery_use_batch_source_freshness` flag.

### BigQuery wildcard source freshness

(1.10-behavior-changes) In `dbt-bigquery` 1.12.0, enable `bigquery_reject_wildcard_metadata_source_freshness` to reject metadata-based freshness checks on wildcard sources.

### BigQuery partition SQL

(1.10-behavior-changes) `dbt-bigquery` 1.12.0 introduces and enables `bigquery_use_standard_sql_for_partitions` by default.

### Snowflake dynamic tables

(1.10-behavior-changes) In `dbt-snowflake` 1.12.0, enable `snowflake_default_transient_dynamic_tables` to make dynamic tables transient by default.

### Fusion BigQuery relation comments

(1.10-behavior-changes) Fusion preview.124 adds the disabled-by-default `bigquery_noop_alter_relation_comment` flag to skip relation-comment changes on BigQuery.
