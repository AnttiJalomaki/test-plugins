# Runtime, Adapters, and Packages

## Match Python and dependency requirements

### Upgrade compatibility (`1.9`)

Core 1.9 drops Python 3.8 support and requires `dbt-adapters` 1.9.0 and `dbt-common` 1.6 or newer. From 1.9.7, it can read a `package-lock.yml` containing `name`, and 1.9.9 upgrades Protobuf to 6.0.

### Python 3.13 support (`1.10.0`)

dbt Core supports Python 3.13.

### Runtime and dependency requirements (`1.11`)

Core 1.11 requires Python 3.10 or later. The `click` minimum rises to 8.2.0 in 1.11.1 and to 8.3.0 in 1.11.3. Core 1.11.10 caps `dbt-adapters` below 1.24, and 1.11.11 restores the upper bound below 2.0.

### Runtime and dependency changes (`1.12`)

Core adds Python 3.14 support, requires `dbt-adapters>=1.24.5`, and takes a direct dependency on MetricFlow in place of `dbt-semantic-interfaces`.

### Python version for v2 wheels (`2026-10-dbt-labs-dbt-release-notes`)

Starting in 2.0.8, the `dbt` and `dbt-oss` wheels on PyPI support Python 3.10 and later.

### Dependency version constraints (`1.10`)

Core 1.10.1 raises the `jsonschema` minimum to 4.19.1, and 1.10.2 allows either Pydantic 1 or 2. Core 1.10.17 caps `sqlparse` below 0.5.5, while 1.10.21 temporarily caps `dbt-adapters` below 1.24 and 1.10.22 restores the cap below 2.0.

### Patch-release dependencies (`1.10.0`)

Core 1.10.9 upgrades Protobuf to 6.0, and 1.10.10 raises the `dbt-adapters` minimum to 1.16.5. The `dbt-common` minimum rises to 1.25.1 in 1.10.3, 1.37.2 in 1.10.18, and 1.37.3 in 1.10.20.

### Dependency minimums (`1.11.0`)

Core 1.11.0 requires `dbt-adapters` 1.16.5 or later and `dbt-common` 1.37.2 or later. Core 1.11.7 raises the `dbt-common` minimum to 1.37.3.

### Semantic Layer dependency constraints (`1.10.0-update-2`)

Core 1.10.4 pins `dbt-semantic-interfaces` to `0.9.0`. Core 1.10.13 relaxes the pin to a minimum of `0.9.0`.

### MetricFlow compatibility (`2026-09-dbt-labs-dbt-release-notes`)

Core 1.12.5 requires `metricflow>=0.213.0` and makes `Dimension()` compatible with the `metricflow-semantic-interfaces` protocol.

### SQL parser limits, dependencies, and security (`1.11`, `1.11.0-update-2`, `1.12.0-update-2`)

Core 1.11.8 lifts the `sqlparse<0.5.5` cap from 1.11.2 and introduces `--sqlparse` to configure parser limits. Core 1.11.14 and Core 1.12.3 require `sqlparse>=0.5.5,<0.7.0`.

Starting in Core 1.11.8, `MAX_GROUPING_TOKENS` and `MAX_GROUPING_DEPTH` default to `None` independently. You can configure either limit on its own.

For deployments that pin dependencies, `sqlparse` 0.6.0 contains the parser denial-of-service fixes cited in the Core 1.11.14 release notes.

## Install and authenticate packages

### Dependency installation with required project variables (`1.10`)

From 1.10.16, `dbt deps` can install packages when variables referenced in `dbt_project.yml` lack defaults.

### Package names in generated lockfiles (`1.10.0`)

`dbt deps` can write a `name` field on package entries in `package-lock.yml`.

### Adding packages with unpinned revisions (`1.11.0`)

`dbt deps --add-package` works when an existing package entry in `packages.yml` sets `warn-unpinned: false`.

### Private Git dependencies (`1.12`)

Core supports private Git packages in both `packages.yml` and `dependencies.yml`. During resolution it uses a URL from a configured environment variable when available and constructs an SSH URL otherwise.

### Private Git package credentials (`2026-11-dbt-labs-dbt-release-notes`)

Core 1.11.17 and 1.12.7 supply `dbt deps` Git credentials through a Git credential helper. This supports redirecting repositories with libcurl `7.81.0-1ubuntu1.30` and later, and supplies credentials during checkout for packages that specify `subdirectory`.

### Package installation paths (`2026-09-dbt-labs-dbt-release-notes`)

In Core 1.11.15 and 1.12.4, `dbt deps` rejects a resolved package destination outside the configured `packages-install-path`.

### Tarball package download paths (`2026-10-dbt-labs-dbt-release-notes`)

Core 1.11.16 and 1.12.6 require tarball package download destinations to resolve within the dbt downloads directory.

### Installing agent skills with packages (`2026-09-dbt-labs-dbt-release-notes`)

With the `ai_provider` flag enabled, dbt 2.0.0 installs AgentSkills-format directories containing `SKILL.md` during package installation. Skills can come from installed packages or paths set in the project, for example `skill-paths: [skills]` for a skill at `skills/example/SKILL.md`.

## Update installations and configure HTTPS trust

### Private S3 updates (`2026-11-dbt-labs-dbt-release-notes`)

The dbt 2.0.11 updater supports authenticated downloads of release manifests and binaries from private S3 locations.

### HTTPS certificate trust (`2026-11-dbt-labs-dbt-release-notes`)

dbt 2.0.11 uses the operating system's certificate store for HTTPS certificate verification. Install a TLS-inspecting proxy's CA certificate in that store.

## Configure and load catalog integrations

### Catalog integration configuration (`1.10`)

Catalog integrations support a `file_format` setting in `catalogs.yml`. From 1.10.12, `dbt parse`, `dbt seed`, and `dbt test` also load that file.

### Catalog integrations with an existing manifest (`1.10.0-update-2`)

Starting in Core 1.10.19, dbt registers configured catalog integrations with the adapter even when a manifest already exists.

### Catalog integrations in compile (`1.11`)

Starting in 1.11.8, `dbt compile` loads catalog integrations for REST catalog-linked databases.

### Custom catalog integrations in tests (`1.11.0`)

Starting in Core 1.11.8, `dbt test` supports custom catalog integrations.

### Catalog loading for manifest commands (`1.12.0`)

Core loads `catalogs.yml` for every command that loads a manifest.

### Catalog schema v2 (`1.12`)

Set `flags: {use_catalogs_v2: true}` in `dbt_project.yml` to opt in to v2 `catalogs.yml` handling in Core. The adapter supplies the v2 catalog implementation.

### Fusion catalog configuration (`1.10-behavior-changes`)

Fusion preview.174 adds `use_catalogs_v2` as a disabled-by-default opt-in across adapters.

### Catalog database overrides (`1.12`)

In a v1 `catalogs.yml` write integration, set `catalog_database: analytics` to override the relation database. The override takes highest priority in `generate_database_name`.

## Configure Databricks

### Databricks column discovery and Python notebooks (`1.10-behavior-changes`)

In `dbt-databricks` 1.9.0, enable `use_info_schema_for_columns` to get column metadata from the information schema. Enable `use_user_folder_for_python` to place Python model notebooks in the user's folder.

### Databricks materializations (`1.10-behavior-changes`)

In `dbt-databricks` 1.10.0, set `flags: {use_materialization_v2: true}` in `dbt_project.yml` to opt into the restructured materializations.

### Databricks managed Iceberg (`1.10-behavior-changes`)

`use_managed_iceberg` is available in `dbt-databricks` 1.11.0 and enabled by default in adapter 1.12.0.

### Databricks insert overwrite (`1.10-behavior-changes`)

`dbt-databricks` 1.11.0 introduces and enables `use_replace_on_for_insert_overwrite` by default, so the `insert_overwrite` strategy uses `REPLACE ON`.

### Databricks relation metadata (`1.10-behavior-changes`)

In `dbt-databricks` 1.12.0, enable `use_describe_as_json_for_relation_metadata` to look up relation metadata with `DESCRIBE AS JSON`.

### Databricks configuration warnings (`1.12.0-update-2`)

Starting in Core 1.12.2, JSON Schema validation recognizes the Databricks adapter settings `query_tags`, `zorder`, `options`, `unique_tmp_table_suffix`, and `skip_optimize`. These settings no longer trigger `CustomKeyInConfigDeprecation`.

### Databricks configuration validation (`2026-11-dbt-labs-dbt-release-notes`)

Core 1.12.7 recognizes `access_control_list` and `notebook_access_control_list` for Databricks Python models and accepts `use_materialization_v2` during JSON Schema validation.

### Databricks metric views (`2026-09-dbt-labs-dbt-release-notes`)

dbt 2.0.0 can materialize native Databricks metric views.

### Databricks Unity Catalog with Lake Compute (`2026-11-dbt-labs-dbt-release-notes`)

dbt 2.0.11 reads and publishes AWS Databricks Unity Catalog tables through Lake Compute with profile PAT or OAuth M2M credentials. Use lowercase relation names and run a full refresh on existing models when adopting propagation with mixed-case database or schema names.

### Databricks views in Iceberg catalogs (`2026-11-dbt-labs-dbt-release-notes`)

dbt 2.0.11 supports Databricks views and metric views in Iceberg catalogs with v2 `catalogs.yml` enabled.

## Configure BigQuery

### BigQuery partition SQL (`1.10-behavior-changes`)

`dbt-bigquery` 1.12.0 introduces and enables `bigquery_use_standard_sql_for_partitions` by default.

### Fusion BigQuery relation comments (`1.10-behavior-changes`)

Fusion preview.124 adds the disabled-by-default `bigquery_noop_alter_relation_comment` flag to skip relation-comment changes on BigQuery.

### BigQuery incremental merges (`2026-09-dbt-labs-dbt-release-notes`)

dbt 2.0.5 continues on `ADBC.GetObjects` responses of 403 or 404 in both the Legacy and Foundry BigQuery drivers. This prevents those metadata errors from causing a merge-based incremental run to issue `REPLACE TABLE`.

### BigQuery query reservations (`2026-11-dbt-labs-dbt-release-notes`)

In dbt 2.0.11, configure a BigQuery query reservation at the connection level or for an individual model.

### BigQuery profile region settings (`2026-11-dbt-labs-dbt-release-notes`)

dbt 2.0.11 accepts `compute_region` and the legacy `dataproc_region` together in a BigQuery profile.

## Configure Snowflake

### Snowflake project quoting (`1.10`)

From 1.10.11, project-level `quoting.snowflake_ignore_case` has no effect.

### Snowflake dynamic tables (`1.10-behavior-changes`)

In `dbt-snowflake` 1.12.0, enable `snowflake_default_transient_dynamic_tables` to make dynamic tables transient by default.

### Snowflake grants and transient seeds (`2026-11-dbt-labs-dbt-release-notes`)

In dbt 2.0.11, set `copy_grants: true` in a Snowflake dynamic table's model config to preserve grants. Snowflake seeds honor their `transient` setting.

## Configure Redshift

### Redshift autocommit statements (`1.10-behavior-changes`)

In `dbt-redshift` 1.12.0, enable `redshift_skip_autocommit_transaction_statements` to skip transaction statements for autocommit.

## Configure ClickHouse

### ClickHouse connections (`2026-09-dbt-labs-dbt-release-notes`)

With the `adbc_clickhouse` driver in dbt 2.0.0, the profile's `schema` sets the default database, and `custom_settings` applies at connection level alongside the v1 synchronous-operation defaults. SQL can contain a literal `?`, and `system.query_log.http_user_agent` records `dbt/<version>`.

## Run local SQL checks

### Local SQL access restrictions (`2026-11-dbt-labs-dbt-release-notes`)

In dbt 2.0.11, the DuckDB execution used by checks and `dbt show --info` or `dbt show --inline` can read only project metadata. It blocks other file reads, network access, and extension installation.
