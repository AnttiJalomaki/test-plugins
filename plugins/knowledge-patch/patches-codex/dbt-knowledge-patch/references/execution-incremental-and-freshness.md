# Execution, Incremental Models, and Freshness

## Size and bound microbatch runs

### Microbatch sizing and lookback (`1.9-guides`)

Initial and full-refresh builds start at the configured `begin`. Set `batch_size` to `hour`, `day`, `month`, or `year` and use `lookback` to reprocess batches before the latest bookmark for late-arriving data (default `1`).

```yaml
models:
  - name: events
    config:
      materialized: incremental
      incremental_strategy: microbatch
      event_time: occurred_at
      begin: '2024-12-01'
      batch_size: hour
      lookback: 2
```

### Microbatch bounds (`1.9`)

Supply `--event-time-start` and `--event-time-end` together, with the start before the end. For example, `dbt run --select events --event-time-start 2024-12-01 --event-time-end 2024-12-03` requests a bounded run.

### Bounded full refreshes (`microbatch`)

Supply both event-time bounds with `--full-refresh` to choose the historical batches a microbatch model rebuilds.

```bash
dbt run --select events --full-refresh --event-time-start 2024-01-01 --event-time-end 2024-02-01
```

### Microbatch time zones (`1.9-guides`)

dbt interprets `event_time`, `begin`, and both `--event-time-*` bounds as UTC.

## Configure microbatch writes and input filters

### Adapter requirements for microbatch (`1.9-guides`)

With `dbt-postgres`, set `unique_key` to identify rows for the merge. With `dbt-spark` or `dbt-bigquery`, set `partition_by` for partition replacement.

### Adapter write strategies (`microbatch`)

Snowflake and Redshift microbatch writes use `delete+insert`. Databricks microbatch writes use `replace_where`.

### Per-reference microbatch filtering (`1.9-guides`)

dbt filters direct `ref()` and `source()` inputs that declare `event_time` on their own time columns, including the batch start and excluding the batch end. Use `{{ ref('upstream_model').render() }}` to read the whole relation for that reference.

### Microbatch filters on derived relations (`2026-11-dbt-labs-dbt-release-notes`)

In dbt 2.0.11, deriving a relation from a `ref()` with `include()`, `quote()`, `replace_path()`, `incorporate()`, or `without_identifier()` preserves its microbatch event-time filter.

### Warning for missing microbatch filters (`1.9.0-update-2`)

Starting in Core 1.9.2, dbt consistently warns when a microbatch model has no input configured with `event_time`.

## Execute, retry, and inspect microbatches

### Batch execution for custom microbatch strategies (`1.10-behavior-changes`)

Core 1.12.0 enables `require_batched_execution_for_custom_microbatch_strategy` by default, so custom microbatch strategies execute in batches.

### Microbatch concurrency (`1.9-guides`)

Set `concurrent_batches: true` to override automatic detection and request parallel execution, or set `concurrent_batches: false` to run batches sequentially.

### Concurrent microbatch failures (`2026-11-dbt-labs-dbt-release-notes`)

In dbt 2.0.11, when a concurrent microbatch fails, dbt cancels that model's batches that have yet to start.

### Microbatch hooks (`1.9`)

Model pre-hooks run on the first batch and post-hooks on the last. During batch execution, Jinja can read the active batch through `model.batch`.

### Retrying failed microbatches (`1.9-guides`)

Run `dbt retry` to reprocess only the failed batches of a microbatch model.

### Retrying microbatch time windows (`1.10`)

From 1.10.20, `dbt retry` recalculates microbatch windows using the original invocation time so the retry uses the same time reference as the initial run.

### Microbatch partial-success exit status (`1.9`)

From 1.9.1, a `PartialSuccess` result makes the invocation exit with a nonzero status, so automation can detect a run with failed batches.

### Per-batch SQL artifacts (`1.9.0`)

For microbatch models, dbt writes compiled SQL and run SQL into separate files for each batch. Inspect the artifact for the batch you want to debug.

## Run project and model hooks

### Run hook failures (`1.9`)

Set `flags: {skip_nodes_if_on_run_start_fails: true}` in `dbt_project.yml` to skip node execution when an `on-run-start` hook fails. The `results` exposed to `on-run-end` omit hook results.

### Rendering hooks in properties YAML (`1.9.0`)

Pre-hooks and post-hooks declared in properties YAML render their Jinja when the hooks run, so they can use values from the execution context.

## Configure and check source freshness

### Source freshness configuration (`1.9`)

From 1.9.5, source freshness can be set under `config.freshness`. From 1.9.6, a table can use explicit `null` there to disable inherited freshness, and 1.9.8 keeps the source node's `freshness` and `config.freshness` values in sync.

```yaml
sources:
  - name: raw
    config:
      freshness:
        warn_after: {count: 24, period: hour}
    tables:
      - name: orders
        config:
          freshness: null
```

### SQL-driven source freshness (`1.10`)

Use `loaded_at_query` to return a single freshness timestamp from SQL. From 1.10.3, both `loaded_at_query` and `loaded_at_field` can go under source or table `config`, and from 1.10.13 dbt defers the initial rendering of a query configured there.

```yaml
sources:
  - name: raw
    tables:
      - name: orders
        config:
          freshness: {warn_after: {count: 24, period: hour}}
          loaded_at_query: "select max(loaded_at) from raw.orders"
```

### Source freshness on adapters without metadata support (`1.11.0-update-2`)

Starting in Core 1.11.5, setting `loaded_at_query` suppresses the freshness configuration warning on adapters that lack metadata-based freshness support.

### Project hooks on source freshness (`1.10`)

`dbt source freshness` runs `on-run-start` and `on-run-end` hooks by default. Set `flags.source_freshness_run_project_hooks: false` in `dbt_project.yml` to restore the previous behavior.

### BigQuery batched source freshness (`1.10-behavior-changes`)

`dbt-bigquery` introduces batched source freshness in 1.11.0rc2 behind the disabled-by-default `bigquery_use_batch_source_freshness` flag.

### BigQuery wildcard source freshness (`1.10-behavior-changes`)

In `dbt-bigquery` 1.12.0, enable `bigquery_reject_wildcard_metadata_source_freshness` to reject metadata-based freshness checks on wildcard sources.

### Freshness fallback (`2026-11-dbt-labs-dbt-release-notes`)

Core 1.12.7 falls back to checking selected sources individually when a batched metadata freshness check fails.

## Configure model freshness and adaptive builds

### Model freshness for adaptive jobs (`1.10`)

Set a model's adaptive build interval under `config.freshness.build_after`. The interval requires both `count` and `period`.

```yaml
models:
  - name: orders
    config:
      freshness:
        build_after: {count: 1, period: hour}
```

### Update-driven model freshness (`1.11`)

For update-driven model builds, set `config.freshness.build_after.updates_on` and omit `count` and `period`. A time interval also accepts zero, as in `build_after: {count: 0, period: hour}`.

### Model freshness parsing (`1.11.0`)

dbt skips model freshness definitions that omit `build_after`. Move any legacy top-level model `freshness` property into `config` when upgrading.

## Sample a build time window

### Time-window sampling for builds (`1.10`)

Use `dbt build --sample "3 days"` to build against a recent time window. Sampling can include referenced seeds, snapshots used as dependencies, and inputs to snapshots.
