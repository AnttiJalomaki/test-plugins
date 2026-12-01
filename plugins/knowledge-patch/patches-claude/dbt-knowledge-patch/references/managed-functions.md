# Managed Functions

## Function nodes, platforms, and properties

### Managed SQL and Python functions

(1.11) Core can create SQL and Python UDFs as `function` nodes during DAG execution. Use `{{ function('add_one') }}(order_id)` in a model to call a managed function, and use `ref()` inside a SQL function to reference a model.

### Supported adapters and function types

(1.11-udfs) Core supports UDFs on BigQuery, Snowflake, Redshift, Postgres, and Databricks. Fusion supports them on BigQuery, Snowflake, Redshift, and Databricks, and the dbt platform requires the Fusion Stable or Latest release track. Supported function types are `scalar` and `aggregate`. Python UDFs are limited to Snowflake, BigQuery, and Databricks.

### Function properties and configuration

(1.11) Define argument and return types with `arguments[].data_type` and `returns.data_type`. Functions support argument defaults and volatility settings, and function `type` belongs under `config`, which can also be set in `dbt_project.yml`.

```yaml
functions:
  - name: add_one
    arguments:
      - name: n
        data_type: integer
    returns:
      data_type: integer
```

## SQL function bodies, defaults, and Jinja

### Function body files

(1.11-udfs) Put the body in `functions/` and match its filename stem to the function’s `name` in the properties YAML. For SQL UDFs, use an expression such as `n + 1` on BigQuery, Snowflake, and Databricks, or a query such as `select n + 1` on Redshift and Postgres. SQL body files also accept inline `{{ config(...) }}`.

### Argument defaults

(1.11-udfs) Snowflake and Postgres support `arguments[].default_value` as a SQL expression. To default a string argument to `1`, write `default_value: "'1'"` so the value includes the SQL string quotes.

### Jinja macros and SQL UDFs

(udfs) When dbt builds a SQL UDF, it expands project macros and resolves `var()` in the body before the warehouse evaluates the stored SQL with the function's arguments. A project macro can also use `function()` to call a managed UDF, for example to supply a default scale for a two-argument `cents_to_dollars` UDF.

```sql
{% macro format_cents(column_name, scale=2) %}
  {{ function('cents_to_dollars') }}({{ column_name }}, {{ scale }})
{% endmacro %}
```

## Python and JavaScript functions

### Python runtimes, handlers, and packages

(1.11-udfs) Snowflake and BigQuery require `config.runtime_version` and `config.entry_point`. The entry point names the callable in the `.py` file. BigQuery supports Python `3.11`, and Snowflake supports `3.10` through `3.13`. List optional warehouse-installed dependencies in `config.packages`. Versions can be pinned. Snowflake packages from Anaconda may require accepting its terms of service.

```yaml
config:
  runtime_version: "3.11"
  entry_point: main
  packages: ["pandas==1.5.0"]
```

### Databricks Python function bodies

(1.11-udfs) Databricks requires Unity Catalog and evaluates the `.py` file verbatim as the UDF body. End it with a top-level `return`, such as `return n + 1`. Setting `runtime_version` or `entry_point` emits a warning and has no effect.

### JavaScript functions in Core 1.12

(1.11-udfs) Core 1.12+ supports JavaScript UDFs in `functions/*.js` on Snowflake and BigQuery. The file contains the function body, such as `return n + 1;`. Other adapters reject JavaScript UDFs at parse time. Set `snowflake: {quote_args: true}` under the function’s `config` to quote generated argument names on Snowflake.

### Volatility by warehouse

(1.11-udfs) Snowflake applies the supported `config.volatility` values. BigQuery warns and ignores the setting for SQL and Python UDFs. For JavaScript UDFs, BigQuery applies `deterministic` and `non-deterministic`, and does not support `stable`.

## Overloads, dependencies, and logs

### Overloaded functions in Core 1.12

(1.11-udfs) Core 1.12+ supports `overloads` for SQL on Snowflake and Postgres and for Python and JavaScript on Snowflake. Under the primary function’s `overloads`, point each signature’s `defined_in` at a separate body file by its extensionless name. Each entry can declare its own `arguments` and `returns`. If `returns` is omitted, it inherits the primary function’s return type.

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

### UDF overload dependencies

(1.12) References made with `ref()`, `source()`, or `function()` inside an overload body add dependencies to the root function's DAG node.

### UDF overload log events

(1.12) Read `LogStartOverload` and `LogOverloadResult` from structured logs to track each UDF signature's execution.

## Selection, unit tests, state, and deferral

### Function selection and execution

(1.11) List functions with `dbt ls --resource-type function`, select them by name or file path, or exclude them with `--exclude-resource-type function`. Functions can be dependencies of unit-tested models and are exempt from `--empty` and `event_time` filtering.

### Preparing functions for unit tests

(1.11-udfs) A model unit test that calls a UDF requires the function to exist in the warehouse before the test runs. Build the function and the model’s other ancestors with `--empty` to prepare them.

```sh
dbt build --select "+my_model_to_test" --empty
```

### Function deferral and state selection

(1.11) Starting in 1.11.8, `--defer` can resolve UDFs from the state manifest. Starting in 1.11.9, `state:modified` detects changes to function properties in YAML.

### Deferred UDF aliases

(1.12.0) When a deferred UDF has a custom alias, the function reference resolves to that alias in the state relation.
