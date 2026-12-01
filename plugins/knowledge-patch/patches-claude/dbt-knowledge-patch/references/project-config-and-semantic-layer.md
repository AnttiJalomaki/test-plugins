# Project Configuration and Semantic Layer

## Variables, file extensions, analyses, and hooks

### Project variables in `vars.yml`

(1.12) Declare project variables in `vars.yml` and read them with `var()` in Jinja.

### Environment files

(1.12) Core loads variables from `.env`. For example, put `REPORTING_SCHEMA=analytics` in the file and read it with `env_var('REPORTING_SCHEMA')`.

### Jinja file extensions

(1.10-behavior-changes; 1.12.0; 2026-11-dbt-labs-dbt-release-notes) Enable `allow_jinja_file_extensions` in Core 1.12.0 to recognize Jinja-suffixed SQL and Markdown files such as `orders.sql.jinja` and `orders.md.jinja`.

In dbt 2.0.11, set `flags: {allow_jinja_file_extensions: true}` in `dbt_project.yml` to use filenames such as `model.sql.j2` and `doc.md.j2`.

### Analysis configuration

(1.12) Set `+enabled` under `analyses` in `dbt_project.yml` to control which analyses are available, at either the project or folder level.

```yaml
analyses:
  my_project:
    ad_hoc:
      +enabled: false
```

### Rendering hooks in properties YAML

(1.9.0) Pre-hooks and post-hooks declared in properties YAML render their Jinja when the hooks run, so they can use values from the execution context.

## Resource metadata and Jinja access

### Column configuration

(1.9) From 1.9.6, a column can have a `config` mapping. For example, a column entry can set `config: {meta: {pii: true}}`.

### Metadata on additional resources

(1.10) Groups accept `description` and `config.meta`. Exposures accept `config.tags` and `config.meta`, saved queries accept `config.tags`, and semantic dimensions, measures, and entities accept `config.meta`.

### Metadata propagation

(1.10) From 1.10.5, source `config.meta` and `config.tags` are copied to the source node's top-level metadata. From 1.10.13, data tests inherit column tags and metadata set under the column's `config`.

### Metadata access in Jinja

(1.10) From 1.10.18, use `config.meta_get('owner')` to read a model's custom metadata. Use `config.meta_require('owner')` to require the key and return its value.

### Python model metadata parsing

(1.11) Starting in 1.11.6, the Python model parser recognizes `config.meta_get` calls.

### Macro configuration blocks

(1.11) Starting in 1.11.8, macro properties support `meta` and `docs` under `config`.

```yaml
macros:
  - name: normalize_text
    config:
      meta: {owner: analytics}
      docs: {show: false}
```

## Model constraints, versions, and pointers

### Foreign-key relation references

(1.9) Foreign-key constraints can resolve their target relation with `ref()` or `source()`, so the target can follow the project's environment-specific relation naming.

```yaml
constraints:
  - type: foreign_key
    columns: [customer_id]
    to: ref('customers')
    to_columns: [id]
```

### Deferred foreign-key references

(1.11.0) Foreign-key targets declared with `ref()` honor deferral when you run with `--defer --state path/to/artifacts`.

### Foreign keys to models selected for build

(1.12.0) With deferral enabled, a foreign-key constraint's `ref()` resolves to the current build's relation when the target model is selected for that build.

### Per-model latest-version pointers

(1.12) Set `config: {latest_version_pointer: true}` on a versioned model such as `dim_customers` to create an unversioned relation pointing to its latest version. On case-insensitive warehouses, a pointer name can collide with an unquoted latest-version alias that differs only in case.

### Latest-version pointers by default

(1.10-behavior-changes) Core 1.12.0 adds `latest_version_pointer_enabled_by_default` as an opt-in to enable latest-version pointers by default.

### Fractional model versions

(1.12.0) An unquoted YAML version such as `v: 4.5` is recognized as a model version.

### Contract checks for type parameters

(1.11) Model contract checks accept type-parameter changes such as widening a column from `varchar(3)` to `varchar(10)`.

## Semantic definitions, metrics, and saved queries

### Semantic Layer v2 YAML

(1.12) The v2 parser for Semantic Layer YAML reads `semantic_model` objects on models, column-level dimensions and entities, `derived_semantics`, and metrics declared either on a model or separately. Semantic models support `primary_entity` and `defaults.agg_time_dimension`. Column-level dimensions and entities default to the column name and can expose a different semantic name while still querying that column.

### Semantic manifest fields

(1.9) The semantic manifest supports `cumulative_type_params`, a metric `time_granularity`, and sub-daily granularities. Time-spine YAML accepts `custom_granularities`, whose names must be unique.

### Saved-query configuration and selection

(1.9) Set `order_by` and `limit` under a saved query's `query_params`, for example `order_by: [order_total]` and `limit: 10`. Saved queries also participate in `state:modified`, including changes to their exports.

### Custom grains in metric offsets

(1.10) Metric offset windows can use a custom time granularity defined on the time spine.

### Cumulative metric parameter nesting

(1.10-behavior-changes) Core 1.12.0 enables `require_nested_cumulative_type_params` by default. Legacy cumulative metric definitions with unnested parameters can now fail to parse.

### MetricFlow time spine warnings

(1.10-behavior-changes) Core 1.12.0 defaults `require_yaml_configuration_for_mf_time_spines` to `true`. The effect of enabling this flag is to suppress a time-spine deprecation warning.

### Metric-name validation

(1.11) Core rejects metric names containing hyphens and reports invalid metric names as validation errors.

### Generated metric configuration

(1.11.0) When a semantic measure sets `create_metric: true`, the generated metric inherits the measure's `config`.

### Metric visibility in manifests

(1.12) Artifact consumers can read `is_private` in the manifest for a metric declared with `hidden` in YAML.

### Jinja in semantic metric filters

(1.12.0) Semantic Layer v2 filters can use `Dimension()` in nested filters under `input_metrics`, `numerator`, and `denominator`. List-form filters on metrics declared on models also preserve filter Jinja through YAML parsing.

### Documentation in derived semantics

(1.12.0) Descriptions of dimensions and entities under `derived_semantics` can use `doc()` references.

### Custom semantic model names in metric origins

(1.12.0) When a model sets a custom `semantic_model.name`, v2 metric parsing uses that name in `generated_from` so conversion metric validation resolves the semantic model correctly.

### OSI semantic documents

(1.12) Core reads OSI documents from the project's `OSI/` or `osi/` directory into the manifest and writes an OSI document at the end of parsing. The input directory is configurable in the project.

### Windows on v2 cumulative metrics

(2026-10-dbt-labs-dbt-release-notes) In Core 1.12.6, a v2 cumulative metric can set `window: 7 days` alongside `input_metric` at the top level of the metric definition.

## Catalog configuration and integrations

### Catalog schema v2

(1.12) Set `flags: {use_catalogs_v2: true}` in `dbt_project.yml` to opt in to v2 `catalogs.yml` handling in Core. The adapter supplies the v2 catalog implementation.

### Fusion catalog configuration

(1.10-behavior-changes) Fusion preview.174 adds `use_catalogs_v2` as a disabled-by-default opt-in across adapters.

### Catalog database overrides

(1.12) In a v1 `catalogs.yml` write integration, set `catalog_database: analytics` to override the relation database. The override takes highest priority in `generate_database_name`.

### Catalog file format, loading, and registration

(1.10) Catalog integrations support a `file_format` setting in `catalogs.yml`. From 1.10.12, `dbt parse`, `dbt seed`, and `dbt test` also load that file.

(1.10.0-update-2) Starting in Core 1.10.19, dbt registers configured catalog integrations with the adapter even when a manifest already exists.

(1.11) Starting in 1.11.8, `dbt compile` loads catalog integrations for REST catalog-linked databases.

(1.11.0) Starting in Core 1.11.8, `dbt test` supports custom catalog integrations.

(1.12.0) Core loads `catalogs.yml` for every command that loads a manifest.

### Databricks metric views

(2026-09-dbt-labs-dbt-release-notes) dbt 2.0.0 can materialize native Databricks metric views.

### Databricks Unity Catalog with Lake Compute

(2026-11-dbt-labs-dbt-release-notes) dbt 2.0.11 reads and publishes AWS Databricks Unity Catalog tables through Lake Compute with profile PAT or OAuth M2M credentials. Use lowercase relation names and run a full refresh on existing models when adopting propagation with mixed-case database or schema names.

### Databricks views in Iceberg catalogs

(2026-11-dbt-labs-dbt-release-notes) dbt 2.0.11 supports Databricks views and metric views in Iceberg catalogs with v2 `catalogs.yml` enabled.

## Packages and access boundaries

### Package access restrictions

(1.9.0) The package `restrict-access` setting applies across package boundaries. References within the same package are exempt from that setting.

### Dependency installation with required project variables

(1.10) From 1.10.16, `dbt deps` can install packages when variables referenced in `dbt_project.yml` lack defaults.

### Package names in generated lockfiles

(1.10.0) `dbt deps` can write a `name` field on package entries in `package-lock.yml`.

### Adding packages with unpinned revisions

(1.11.0) `dbt deps --add-package` works when an existing package entry in `packages.yml` sets `warn-unpinned: false`.

### Private Git dependencies

(1.12) Core supports private Git packages in both `packages.yml` and `dependencies.yml`. During resolution it uses a URL from a configured environment variable when available and constructs an SSH URL otherwise.

### Package installation paths

(2026-09-dbt-labs-dbt-release-notes) In Core 1.11.15 and 1.12.4, `dbt deps` rejects a resolved package destination outside the configured `packages-install-path`.

### Tarball package download paths

(2026-10-dbt-labs-dbt-release-notes) Core 1.11.16 and 1.12.6 require tarball package download destinations to resolve within the dbt downloads directory.

### Private Git package credentials

(2026-11-dbt-labs-dbt-release-notes) Core 1.11.17 and 1.12.7 supply `dbt deps` Git credentials through a Git credential helper. This supports redirecting repositories with libcurl `7.81.0-1ubuntu1.30` and later, and supplies credentials during checkout for packages that specify `subdirectory`.

### Installing agent skills with packages

(2026-09-dbt-labs-dbt-release-notes) With the `ai_provider` flag enabled, dbt 2.0.0 installs AgentSkills-format directories containing `SKILL.md` during package installation. Skills can come from installed packages or paths set in the project, for example `skill-paths: [skills]` for a skill at `skills/example/SKILL.md`.

## Warehouse profiles and Snowflake configuration

### ClickHouse connections

(2026-09-dbt-labs-dbt-release-notes) With the `adbc_clickhouse` driver in dbt 2.0.0, the profile's `schema` sets the default database, and `custom_settings` applies at connection level alongside the v1 synchronous-operation defaults. SQL can contain a literal `?`, and `system.query_log.http_user_agent` records `dbt/<version>`.

### BigQuery query reservations

(2026-11-dbt-labs-dbt-release-notes) In dbt 2.0.11, configure a BigQuery query reservation at the connection level or for an individual model.

### BigQuery profile region settings

(2026-11-dbt-labs-dbt-release-notes) dbt 2.0.11 accepts `compute_region` and the legacy `dataproc_region` together in a BigQuery profile.

### Snowflake grants and transient seeds

(2026-11-dbt-labs-dbt-release-notes) In dbt 2.0.11, set `copy_grants: true` in a Snowflake dynamic table's model config to preserve grants. Snowflake seeds honor their `transient` setting.

## Seed tables and column types

### Empty seed tables

(1.12) Use `dbt seed --empty --select country_codes` to create the seed table without loading its CSV rows.

### Seed file size threshold

(1.12) Core makes the seed file size threshold `MAXIMUM_SEED_SIZE_MIB` configurable.

### Seed column type overrides

(1.12.0) Core filters out `column_types` entries for columns missing from the seed CSV. Match the CSV header names when setting type overrides.
