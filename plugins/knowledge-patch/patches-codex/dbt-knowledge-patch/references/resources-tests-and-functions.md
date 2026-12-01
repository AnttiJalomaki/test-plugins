# Resources, Tests, Snapshots, and Functions

## Resolve relations, contracts, and model versions

### Foreign-key relation references (`1.9`)

Foreign-key constraints can resolve their target relation with `ref()` or `source()`, so the target can follow the project's environment-specific relation naming.

```yaml
constraints:
  - type: foreign_key
    columns: [customer_id]
    to: ref('customers')
    to_columns: [id]
```

### Deferred foreign-key references (`1.11.0`)

Foreign-key targets declared with `ref()` honor deferral when you run with `--defer --state path/to/artifacts`.

### Foreign keys to models selected for build (`1.12.0`)

With deferral enabled, a foreign-key constraint's `ref()` resolves to the current build's relation when the target model is selected for that build.

### Contracted model renames and removals (`1.9`)

Renaming or removing a contracted model can raise a breaking-change warning or error during state comparison. Core 1.9.2 runs the contract modification check for `state:modified`.

### Contract checks for type parameters (`1.11`)

Model contract checks accept type-parameter changes such as widening a column from `varchar(3)` to `varchar(10)`.

### Fractional model versions (`1.12.0`)

An unquoted YAML version such as `v: 4.5` is recognized as a model version.

### Per-model latest-version pointers (`1.12`)

Set `config: {latest_version_pointer: true}` on a versioned model such as `dim_customers` to create an unversioned relation pointing to its latest version. On case-insensitive warehouses, a pointer name can collide with an unquoted latest-version alias that differs only in case.

### Latest-version pointers by default (`1.10-behavior-changes`)

Core 1.12.0 adds `latest_version_pointer_enabled_by_default` as an opt-in to enable latest-version pointers by default.

### Package-first ref lookup (`1.10-behavior-changes`)

Core 1.11.0 adds the disabled-by-default `require_ref_searches_node_package_before_root` flag. With it enabled, `ref()` searches the calling node's package before the root project.

### Package access restrictions (`1.9.0`)

The package `restrict-access` setting applies across package boundaries. References within the same package are exempt from that setting.

## Build and inspect snapshots

### Empty-run behavior (`1.9`)

Snapshots support `--empty`, and Jinja can read the option as `flags.EMPTY`. Unit-test fixture rendering for `ref()` and `source()` ignores the option.

### Snapshot hard-delete compatibility (`1.9-guides`)

The `dbt-postgres`, `dbt-bigquery`, `dbt-snowflake`, and `dbt-redshift` adapters support `hard_deletes`. When enabling it on an existing snapshot, migrate the snapshot table manually and remove any legacy `invalidate_hard_deletes` setting.

```yaml
snapshots:
  - name: customers_snapshot
    config:
      hard_deletes: new_record
```

### Hard-delete snapshot timestamps (`2026-11-dbt-labs-dbt-release-notes`)

Core 1.12.7 identifies hard-delete timestamps in the snapshot timestamp type mismatch warning. Override `snapshot_get_time` to address the mismatch.

### Snapshot compilation artifacts (`1.12`)

`dbt compile --select customers_snapshot` writes the compiled snapshot SQL under `target/compiled/`.

## Configure and create seeds

### Empty seed tables (`1.12`)

Use `dbt seed --empty --select country_codes` to create the seed table without loading its CSV rows.

### Seed file size threshold (`1.12`)

Core makes the seed file size threshold `MAXIMUM_SEED_SIZE_MIB` configurable.

### Seed column type overrides (`1.12.0`)

Core filters out `column_types` entries for columns missing from the seed CSV. Match the CSV header names when setting type overrides.

## Configure data tests and unit tests

### Generic data test arguments (`1.10`)

From 1.10.5, top-level test arguments are deprecated. From 1.10.8, `require_generic_test_arguments_property` defaults to `true`, so dbt passes keys under `arguments` as keyword arguments to the test.

```yaml
models:
  - name: orders
    columns:
      - name: status
        data_tests:
          - accepted_values:
              arguments:
                values: [paid, shipped]
```

### Data test YAML key (`1.9.0`)

Core 1.9.0 accepts `tests:` as an alias for `data_tests:` and removes the deprecation warning for the alias.

### SQL headers in test configuration (`1.10-behavior-changes`)

Core 1.12.0 adds `require_sql_header_in_test_configs` as a disabled-by-default opt-in for handling `sql_header` in test configs.

### Adapter configuration for tests (`1.9`)

Data-test configs can carry adapter-specific keys. Both data and unit tests invoke the adapter's `pre_model` and `post_model` hooks, allowing the adapter to apply settings around test execution.

### Disabling unit tests in project configuration (`1.9.0`)

Set `+enabled: false` under `unit_tests` in `dbt_project.yml` to disable unit tests.

```yaml
unit_tests:
  +enabled: false
```

### Unit tests of disabled models (`1.11`)

Disabling a model also disables its unit tests.

### Custom `ref()` keywords in tests (`1.12`)

Set `flags: {support_custom_ref_kwargs: true}` in `dbt_project.yml` to allow custom `ref()` keyword arguments in unit tests and generic data tests.

## Supply fixtures and document tests

### Empty values in unit-test fixtures (`1.9`)

An empty field in a CSV unit-test fixture is read as SQL `NULL`.

### Versioned references in unit test inputs (`1.9.0`)

A unit test fixture can target a specific model version. For example, set a `given` entry's input to `input: ref('orders', version=1)` to supply rows for version 1 of `orders`.

### Source fixtures in unit tests (`1.11.0`)

A unit test can provide separate fixtures for source tables with the same table name. Use each table's `source()` expression in the test's `given` list.

```yaml
given:
  - input: source('raw_a', 'orders')
    rows: [{id: 1}]
  - input: source('raw_b', 'orders')
    rows: [{id: 2}]
```

### Jinja in version-specific data tests (`1.12.0`)

Jinja in a model version's `data_tests` renders with the full context after schema parsing.

### Singular data test descriptions (`1.9.0`)

Document a singular SQL data test in a properties YAML file by naming the test after its SQL filename stem.

```yaml
data_tests:
  - name: assert_positive_order_totals
    description: Returns orders whose total is zero or negative.
```

### Generic data test instance descriptions (`1.9.0`)

A generic data test invocation can have its own description in the properties YAML that declares it.

```yaml
models:
  - name: orders
    columns:
      - name: order_id
        data_tests:
          - not_null:
              description: Every order must have an ID.
```

### Unit tests in the Jinja graph (`1.12`)

The Jinja `graph` object now includes unit-test nodes, so macros can inspect unit-test declarations alongside other resources.

## Define managed functions and arguments

### Managed SQL and Python functions (`1.11`)

Core can create SQL and Python UDFs as `function` nodes during DAG execution. Use `{{ function('add_one') }}(order_id)` in a model to call a managed function, and use `ref()` inside a SQL function to reference a model.

### Supported adapters and function types (`1.11-udfs`)

Core supports UDFs on BigQuery, Snowflake, Redshift, Postgres, and Databricks. Fusion supports them on BigQuery, Snowflake, Redshift, and Databricks, and the dbt platform requires the Fusion Stable or Latest release track. Supported function types are `scalar` and `aggregate`. Python UDFs are limited to Snowflake, BigQuery, and Databricks.

### Function properties and configuration (`1.11`)

Define argument and return types with `arguments[].data_type` and `returns.data_type`. Functions support argument defaults and volatility settings, and function `type` belongs under `config`, which can also be set in `dbt_project.yml`.

```yaml
functions:
  - name: add_one
    arguments:
      - name: n
        data_type: integer
    returns:
      data_type: integer
```

### Function body files (`1.11-udfs`)

Put the body in `functions/` and match its filename stem to the function’s `name` in the properties YAML. For SQL UDFs, use an expression such as `n + 1` on BigQuery, Snowflake, and Databricks, or a query such as `select n + 1` on Redshift and Postgres. SQL body files also accept inline `{{ config(...) }}`.

### Argument defaults (`1.11-udfs`)

Snowflake and Postgres support `arguments[].default_value` as a SQL expression. To default a string argument to `1`, write `default_value: "'1'"` so the value includes the SQL string quotes.

### Jinja macros and SQL UDFs (`udfs`)

When dbt builds a SQL UDF, it expands project macros and resolves `var()` in the body before the warehouse evaluates the stored SQL with the function's arguments. A project macro can also use `function()` to call a managed UDF, for example to supply a default scale for a two-argument `cents_to_dollars` UDF.

```sql
{% macro format_cents(column_name, scale=2) %}
  {{ function('cents_to_dollars') }}({{ column_name }}, {{ scale }})
{% endmacro %}
```

## Choose function languages and warehouse settings

### Python runtimes, handlers, and packages (`1.11-udfs`)

Snowflake and BigQuery require `config.runtime_version` and `config.entry_point`. The entry point names the callable in the `.py` file. BigQuery supports Python `3.11`, and Snowflake supports `3.10` through `3.13`. List optional warehouse-installed dependencies in `config.packages`. Versions can be pinned. Snowflake packages from Anaconda may require accepting its terms of service.

```yaml
config:
  runtime_version: "3.11"
  entry_point: main
  packages: ["pandas==1.5.0"]
```

### Databricks Python function bodies (`1.11-udfs`)

Databricks requires Unity Catalog and evaluates the `.py` file verbatim as the UDF body. End it with a top-level `return`, such as `return n + 1`. Setting `runtime_version` or `entry_point` emits a warning and has no effect.

### JavaScript functions in Core 1.12 (`1.11-udfs`)

Core 1.12+ supports JavaScript UDFs in `functions/*.js` on Snowflake and BigQuery. The file contains the function body, such as `return n + 1;`. Other adapters reject JavaScript UDFs at parse time. Set `snowflake: {quote_args: true}` under the function’s `config` to quote generated argument names on Snowflake.

### Volatility by warehouse (`1.11-udfs`)

Snowflake applies the supported `config.volatility` values. BigQuery warns and ignores the setting for SQL and Python UDFs. For JavaScript UDFs, BigQuery applies `deterministic` and `non-deterministic`, and does not support `stable`.

## Build overloads and resolve function dependencies

### Overloaded functions in Core 1.12 (`1.11-udfs`)

Core 1.12+ supports `overloads` for SQL on Snowflake and Postgres and for Python and JavaScript on Snowflake. Under the primary function’s `overloads`, point each signature’s `defined_in` at a separate body file by its extensionless name. Each entry can declare its own `arguments` and `returns`. If `returns` is omitted, it inherits the primary function’s return type.

```yaml
functions:
  - name: is_positive
    arguments: [{name: value_text, data_type: varchar}]
    returns: {data_type: integer}
    overloads:
      - defined_in: is_positive_number
        arguments: [{name: value_number, data_type: numeric}]
```

On Snowflake, `functions/is_positive.sql` can contain `CASE WHEN TRY_TO_NUMBER(value_text) > 0 THEN 1 ELSE 0 END`, and `functions/is_positive_number.sql` can contain `CASE WHEN value_number > 0 THEN 1 ELSE 0 END`. dbt selects and builds the signatures as a single DAG node, and `dbt retry` reruns only failed signatures.

### UDF overload dependencies (`1.12`)

References made with `ref()`, `source()`, or `function()` inside an overload body add dependencies to the root function's DAG node.

### Function selection and execution (`1.11`)

List functions with `dbt ls --resource-type function`, select them by name or file path, or exclude them with `--exclude-resource-type function`. Functions can be dependencies of unit-tested models and are exempt from `--empty` and `event_time` filtering.

### Preparing functions for unit tests (`1.11-udfs`)

A model unit test that calls a UDF requires the function to exist in the warehouse before the test runs. Build the function and the model’s other ancestors with `--empty` to prepare them.

```sh
dbt build --select "+my_model_to_test" --empty
```

### Function deferral and state selection (`1.11`)

Starting in 1.11.8, `--defer` can resolve UDFs from the state manifest. Starting in 1.11.9, `state:modified` detects changes to function properties in YAML.

### Deferred UDF aliases (`1.12.0`)

When a deferred UDF has a custom alias, the function reference resolves to that alias in the state relation.
