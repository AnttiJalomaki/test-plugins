# Semantic Metadata and Artifacts

## Set and read resource metadata

### Column configuration (`1.9`)

From 1.9.6, a column can have a `config` mapping. For example, a column entry can set `config: {meta: {pii: true}}`.

### Metadata on additional resources (`1.10`)

Groups accept `description` and `config.meta`. Exposures accept `config.tags` and `config.meta`, saved queries accept `config.tags`, and semantic dimensions, measures, and entities accept `config.meta`.

### Metadata propagation (`1.10`)

From 1.10.5, source `config.meta` and `config.tags` are copied to the source node's top-level metadata. From 1.10.13, data tests inherit column tags and metadata set under the column's `config`.

### Metadata access in Jinja (`1.10`)

From 1.10.18, use `config.meta_get('owner')` to read a model's custom metadata. Use `config.meta_require('owner')` to require the key and return its value.

## Define semantic models, metrics, and time spines

### Semantic Layer v2 YAML (`1.12`)

The v2 parser for Semantic Layer YAML reads `semantic_model` objects on models, column-level dimensions and entities, `derived_semantics`, and metrics declared either on a model or separately. Semantic models support `primary_entity` and `defaults.agg_time_dimension`. Column-level dimensions and entities default to the column name and can expose a different semantic name while still querying that column.

### Semantic manifest fields (`1.9`)

The semantic manifest supports `cumulative_type_params`, a metric `time_granularity`, and sub-daily granularities. Time-spine YAML accepts `custom_granularities`, whose names must be unique.

### Custom grains in metric offsets (`1.10`)

Metric offset windows can use a custom time granularity defined on the time spine.

### Cumulative metric parameter nesting (`1.10-behavior-changes`)

Core 1.12.0 enables `require_nested_cumulative_type_params` by default. Legacy cumulative metric definitions with unnested parameters can now fail to parse.

### MetricFlow time spine warnings (`1.10-behavior-changes`)

Core 1.12.0 defaults `require_yaml_configuration_for_mf_time_spines` to `true`. The effect of enabling this flag is to suppress a time-spine deprecation warning.

### Metric-name validation (`1.11`)

Core rejects metric names containing hyphens and reports invalid metric names as validation errors.

### Generated metric configuration (`1.11.0`)

When a semantic measure sets `create_metric: true`, the generated metric inherits the measure's `config`.

### Jinja in semantic metric filters (`1.12.0`)

Semantic Layer v2 filters can use `Dimension()` in nested filters under `input_metrics`, `numerator`, and `denominator`. List-form filters on metrics declared on models also preserve filter Jinja through YAML parsing.

### Documentation in derived semantics (`1.12.0`)

Descriptions of dimensions and entities under `derived_semantics` can use `doc()` references.

### Custom semantic model names in metric origins (`1.12.0`)

When a model sets a custom `semantic_model.name`, v2 metric parsing uses that name in `generated_from` so conversion metric validation resolves the semantic model correctly.

### Windows on v2 cumulative metrics (`2026-10-dbt-labs-dbt-release-notes`)

In Core 1.12.6, a v2 cumulative metric can set `window: 7 days` alongside `input_metric` at the top level of the metric definition.

### OSI semantic documents (`1.12`)

Core reads OSI documents from the project's `OSI/` or `osi/` directory into the manifest and writes an OSI document at the end of parsing. The input directory is configurable in the project.

## Configure and select saved queries

### Saved-query configuration and selection (`1.9`)

Set `order_by` and `limit` under a saved query's `query_params`, for example `order_by: [order_total]` and `limit: 10`. Saved queries also participate in `state:modified`, including changes to their exports.

## Consume manifests and execution artifacts

### Inferred primary keys in artifacts (`1.9`)

Model nodes serialize the inferred `primary_key` in the manifest as a list of column names.

### Artifact metadata, documentation blocks, and checksums (`1.10`, `1.11.0`)

Artifact metadata includes the invocation start time. The manifest includes quoting metadata and `doc_blocks` for nodes and columns, and structured logs expose `node_checksum` in `node_info`.

Read the invocation start time with `jq -r '.metadata.run_started_at' target/manifest.json`.

### Static-analysis values in manifests (`1.11`)

Starting in 1.11.9, `static_analysis: off` is serialized as the JSON string `"off"` in `manifest.json`.

### Metric visibility in manifests (`1.12`)

Artifact consumers can read `is_private` in the manifest for a metric declared with `hidden` in YAML.

### Operation failure artifacts (`1.12`)

When `dbt run-operation` fails, `run_results.json` includes the exception message.

### State decision ID (`2026-11-dbt-labs-dbt-release-notes`)

Core 1.12.7 exposes `state_decision_id` on `RunResult`.

## Generate and upload artifacts

### Artifact uploads (`1.10.0`)

dbt Core supports uploading artifacts to dbt Cloud.

### Artifact uploads to Azure Blob Storage (`1.12.0-update-2`)

Core 1.12.3 supports uploading artifacts to signed Azure Blob Storage URLs in Azure-hosted regions. Failed uploads now report the storage provider's error code alongside the HTTP status.

### Semantic manifest in artifact uploads (`2026-10-dbt-labs-dbt-release-notes`)

Core 1.11.16 and 1.12.6 include `semantic_manifest.json` in the artifacts sent by `--upload-to-artifacts-ingest-api`.

### Catalog generation during builds (`2026-10-dbt-labs-dbt-release-notes`)

In dbt 2.0.8, `dbt build --write-catalog` writes `catalog.json`. The explicit flag takes precedence over the implied index default.

## Read structured logs and OpenTelemetry

### Group metadata in structured logs (`1.9.0-update-2`)

Reads of structured logs can use group metadata in `LogModelResult`, `LogTestResult`, `RunResultError`, `RunResultFailure`, and `RunResultWarning` to associate results with their dbt groups.

### UDF overload log events (`1.12`)

Read `LogStartOverload` and `LogOverloadResult` from structured logs to track each UDF signature's execution.

### OpenTelemetry for node and hook execution (`1.12`)

From Core 1.12.1, pass `--snowflake-projects-otel` to enable node and hook spans. Hook spans identify the hook and transaction phase and carry node context and status.

### OpenTelemetry IDs in Jinja (`2026-09-dbt-labs-dbt-release-notes`)

Core 1.12.4 exposes `otel_trace_id()` and `otel_span_id()` in Jinja. Use them in query comments or model SQL to correlate warehouse queries with OpenTelemetry traces and spans.

```sql
/* trace_id={{ otel_trace_id() }} span_id={{ otel_span_id() }} */
select 1 as id
```

### Microbatch and queue-wait logs (`2026-11-dbt-labs-dbt-release-notes`)

In dbt 2.0.11, look for `MicrobatchEvaluated` spans in telemetry, file logs, and Core-compatible JSON logs. For runtime pool waits, look for `ThreadPoolWait`, which replaces `ConnectionLimitWait` and includes the node's `unique_id` and the `batch_id` for microbatch waits.

## Inspect resources in generated documentation

### Additional resources in generated docs (`1.11.0`)

Starting in Core 1.11.8, generated docs can display unit tests and saved-query nodes. The lineage graph can also display managed functions.
