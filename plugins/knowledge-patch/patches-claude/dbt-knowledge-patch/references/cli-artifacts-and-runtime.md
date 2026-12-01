# CLI, Artifacts, and Runtime

## Inline SQL and operations

### Quiet text, JSON, and inline compilation

(1.9) Quiet mode provides parseable text and JSON for `dbt show` and `dbt compile`. For example, `dbt --quiet show --inline "select 1 as id" --output json` produces JSON suitable for a script to consume.

(2026-09-dbt-labs-dbt-release-notes) In dbt 2.0.0, `dbt --quiet compile --inline 'select 1 as id'` still prints the compiled SQL, so scripts can capture it in quiet mode.

### Direct inline SQL and unlimited results

(1.9.0) The `--inline-direct` option on `dbt show` requests direct execution of inline SQL, bypassing the preview query wrapper.

(1.10.0) Use `dbt show --inline "select 1 as id" --inline-direct --limit -1` to execute inline SQL without a row limit.

### Selection in show and compile output

(1.12.0) `dbt show` and `dbt compile` emit node events for the resolved selection, including graph expressions such as `+orders` and method expressions such as `tag:nightly`. Consumers can read the matching `ShowNode` or `CompiledNode` events for those selections.

### Ad hoc SQL operations

(1.12) Use `dbt run-operation --sql 'select 1'` to execute inline SQL. The statement can include Jinja.

### Model access from operations

(1.12) A macro invoked by `dbt run-operation` can use `ref()` to resolve private and protected models.

### Missing macros in run-operation

(1.10.0) `dbt run-operation` raises `UndefinedMacroError` when the requested macro does not exist.

### Operation failure artifacts

(1.12) When `dbt run-operation` fails, `run_results.json` includes the exception message.

### Retrying run-operation

(1.11.0) `dbt retry` skips a previous `dbt run-operation` invocation that succeeded.

### Thread count on retry

(1.9.0-update-2) Starting in Core 1.9.4, `dbt retry` honors `--threads` when rerunning failed work.

### Inline access to private models

(2026-11-dbt-labs-dbt-release-notes) In dbt 2.0.11, SQL passed to `dbt show --inline` or `dbt compile --inline` can `ref()` private and protected models.

### Local SQL access restrictions

(2026-11-dbt-labs-dbt-release-notes) In dbt 2.0.11, the DuckDB execution used by checks and `dbt show --info` or `dbt show --inline` can read only project metadata. It blocks other file reads, network access, and extension installation.

## Listing, structured logs, and tracing

### Nested keys in JSON list output

(1.11) Use dot-separated paths in `--output-keys` to include specific nested fields in `dbt ls` JSON output.

```sh
dbt ls --resource-type model --output json --output-keys name config.materialized
```

### Direct model lineage

(1.12) Read `direct_parents` from model records in `dbt ls --resource-type model --output json` to get the nearest public ancestors as graph edges. The field is available in the runtime and CLI output only.

### Group metadata in structured logs

(1.9.0-update-2) Reads of structured logs can use group metadata in `LogModelResult`, `LogTestResult`, `RunResultError`, `RunResultFailure`, and `RunResultWarning` to associate results with their dbt groups.

### OpenTelemetry for node and hook execution

(1.12) From Core 1.12.1, pass `--snowflake-projects-otel` to enable node and hook spans. Hook spans identify the hook and transaction phase and carry node context and status.

### OpenTelemetry IDs in Jinja

(2026-09-dbt-labs-dbt-release-notes) Core 1.12.4 exposes `otel_trace_id()` and `otel_span_id()` in Jinja. Use them in query comments or model SQL to correlate warehouse queries with OpenTelemetry traces and spans.

```sql
/* trace_id={{ otel_trace_id() }} span_id={{ otel_span_id() }} */
select 1 as id
```

### Microbatch and queue-wait logs

(2026-11-dbt-labs-dbt-release-notes) In dbt 2.0.11, look for `MicrobatchEvaluated` spans in telemetry, file logs, and Core-compatible JSON logs. For runtime pool waits, look for `ThreadPoolWait`, which replaces `ConnectionLimitWait` and includes the node's `unique_id` and the `batch_id` for microbatch waits.

## Artifacts, result statuses, and callbacks

### Inferred primary keys in artifacts

(1.9) Model nodes serialize the inferred `primary_key` in the manifest as a list of column names.

### Artifact metadata, documentation blocks, and checksums

(1.10) Artifact metadata includes the invocation start time. The manifest includes quoting metadata and `doc_blocks` for nodes and columns, and structured logs expose `node_checksum` in `node_info`.

(1.11.0) Read the invocation start time with `jq -r '.metadata.run_started_at' target/manifest.json`.

### Static-analysis values in manifests

(1.11) Starting in 1.11.9, `static_analysis: off` is serialized as the JSON string `"off"` in `manifest.json`.

### Reused execution status

(1.12) Execution result consumers can receive `Reused` in `NodeStatus` and `RunStatus`. Include it when handling result statuses or aggregating run summaries.

### Execution after a parent error

(1.12.0) A child node can continue running after its parent errors. Execution result consumers can receive a child result alongside the parent error.

### Runner callback errors

(1.11) `dbtRunner` propagates exceptions raised by callbacks handling `NodeFinished` events.

### State decision ID

(2026-11-dbt-labs-dbt-release-notes) Core 1.12.7 exposes `state_decision_id` on `RunResult`.

### Artifact uploads

(1.10.0) dbt Core supports uploading artifacts to dbt Cloud.

### Artifact uploads to Azure Blob Storage

(1.12.0-update-2) Core 1.12.3 supports uploading artifacts to signed Azure Blob Storage URLs in Azure-hosted regions. Failed uploads now report the storage provider's error code alongside the HTTP status.

### Semantic manifest in artifact uploads

(2026-10-dbt-labs-dbt-release-notes) Core 1.11.16 and 1.12.6 include `semantic_manifest.json` in the artifacts sent by `--upload-to-artifacts-ingest-api`.

## External parser integration

### External parser command and package requirements

(1.12) Run `dbt parse --use-v2-parser` to load the external parser's manifest. The default command is `dbt-core-experimental-parser parse`. Override it with `--v2-parser` or `DBT_ENGINE_V2_PARSER`. The parser package minimum is `2.0.0a4` in Core 1.12.0 and `2.0.0b1` from Core 1.12.1.

(2026-11-dbt-labs-dbt-release-notes) Core 1.12.7 requires `dbt-core-experimental-parser>=2.0.11` when using the external parser.

### External parser paths and environment

(1.12.0) Core removes its CLI-bound `DBT_ENGINE_*` settings, including `DBT_ENGINE_USE_V2_PARSER`, from the parser subprocess environment and passes state, recorder, and dependency variables through. Paths passed to `--v2-parser` support `~` expansion.

### External parser events

(1.12.0) `V2ParserStart` and `V2ParserEnd` track the parser handoff, including startup failures, and require `dbt-protos>=1.0.514`. Subprocess telemetry uses the host invocation ID and `DBT_INVOCATION_ENV=dbt-core-v2-parser`.

### Installed adapter macros with the v2 parser

(1.12.0-update-2) Starting in Core 1.12.1, `--use-v2-parser` loads adapter macros from the installed `dbt-<adapter>` package after reading the generated manifest. The installed adapter version therefore determines which macros Core runs.

### Built-in generic tests with the external parser

(2026-09-dbt-labs-dbt-release-notes) Core 1.12.4 makes `not_null`, `unique`, `accepted_values`, and `relationships` available at test compile time when loading a Fusion-generated manifest.

### Manifest artifact with the external parser

(2026-09-dbt-labs-dbt-release-notes) Starting in Core 1.12.4, `target/manifest.json` written after loading a Fusion-generated manifest includes the adapter macros from the installed adapter that Core uses to compile the project.

### External parser log routing

(2026-09-dbt-labs-dbt-release-notes) Core 1.12.4 routes Fusion parser subprocess output through Core's event system. Core applies the severity from each line's JSON-compatible log record when available.

### External parser log format and warning escalation

(2026-10-dbt-labs-dbt-release-notes) Core 1.12.6 requests `--log-format otel` from the external parser, preserves its error and warning codes, and filters out span records. A stray parser stderr line on its own is nonfatal under `--warn-error`.

### Compiled SQL in external-parser manifests

(2026-10-dbt-labs-dbt-release-notes) Core 1.12.6 persists `compiled_code` in `manifest.json` for compiled nodes when using `--use-v2-parser`.

## Project initialization, documentation, and catalog output

### Project initialization checks

(1.12.0) After creating a project, `dbt init` runs the `dbt debug` checks and prints instructions for changing into the new project directory.

### Docs server bind address

(1.9.0) `dbt docs serve` binds to `127.0.0.1` by default. To expose the server on all interfaces, for example when running it in a container, use `dbt docs serve --host 0.0.0.0`.

### Docs assets outside the project directory

(1.10.0) `dbt docs generate` copies configured assets when you run it from outside the project directory with `--project-dir`.

### Additional resources in generated docs

(1.11.0) Starting in Core 1.11.8, generated docs can display unit tests and saved-query nodes. The lineage graph can also display managed functions.

### Docs server Docker builds

(2026-09-dbt-labs-dbt-release-notes) The `dbt-docs-server` image build selects the newest release with a Linux binary by default and verifies the download against the release's `SHA256SUMS`. Pin a release with `--build-arg DBT_VERSION=<version>` when building the image, which runs as an unprivileged user and has a health check.

### Docs UI in Python wheels

(2026-09-dbt-labs-dbt-release-notes) dbt 2.0.2 bundles the docs UI in its Python wheels, restoring a working site from `dbt docs generate` for pip installations.

### Catalog generation during builds

(2026-10-dbt-labs-dbt-release-notes) In dbt 2.0.8, `dbt build --write-catalog` writes `catalog.json`. The explicit flag takes precedence over the implied index default.

### v2 CLI branding

(2026-09-dbt-labs-dbt-release-notes) The v2 CLI reports the proprietary edition as `dbt` and the open-source edition as `dbt-oss` in `--version` and `--help` output. Some diagnostics previously branded `Fusion` now say `dbt`.

## Python and dependency compatibility

### Upgrade compatibility

(1.9) Core 1.9 drops Python 3.8 support and requires `dbt-adapters` 1.9.0 and `dbt-common` 1.6 or newer. From 1.9.7, it can read a `package-lock.yml` containing `name`, and 1.9.9 upgrades Protobuf to 6.0.

### Python 3.13 support

(1.10.0) dbt Core supports Python 3.13.

### Dependency version constraints

(1.10) Core 1.10.1 raises the `jsonschema` minimum to 4.19.1, and 1.10.2 allows either Pydantic 1 or 2. Core 1.10.17 caps `sqlparse` below 0.5.5, while 1.10.21 temporarily caps `dbt-adapters` below 1.24 and 1.10.22 restores the cap below 2.0.

### Patch-release dependencies

(1.10.0) Core 1.10.9 upgrades Protobuf to 6.0, and 1.10.10 raises the `dbt-adapters` minimum to 1.16.5. The `dbt-common` minimum rises to 1.25.1 in 1.10.3, 1.37.2 in 1.10.18, and 1.37.3 in 1.10.20.

### Semantic Layer dependency constraints

(1.10.0-update-2) Core 1.10.4 pins `dbt-semantic-interfaces` to `0.9.0`. Core 1.10.13 relaxes the pin to a minimum of `0.9.0`.

### Runtime and dependency requirements

(1.11) Core 1.11 requires Python 3.10 or later. The `click` minimum rises to 8.2.0 in 1.11.1 and to 8.3.0 in 1.11.3. Core 1.11.10 caps `dbt-adapters` below 1.24, and 1.11.11 restores the upper bound below 2.0.

### Dependency minimums

(1.11.0) Core 1.11.0 requires `dbt-adapters` 1.16.5 or later and `dbt-common` 1.37.2 or later. Core 1.11.7 raises the `dbt-common` minimum to 1.37.3.

### Runtime and dependency changes

(1.12) Core adds Python 3.14 support, requires `dbt-adapters>=1.24.5`, and takes a direct dependency on MetricFlow in place of `dbt-semantic-interfaces`.

### MetricFlow compatibility

(2026-09-dbt-labs-dbt-release-notes) Core 1.12.5 requires `metricflow>=0.213.0` and makes `Dimension()` compatible with the `metricflow-semantic-interfaces` protocol.

### Python version for v2 wheels

(2026-10-dbt-labs-dbt-release-notes) Starting in 2.0.8, the `dbt` and `dbt-oss` wheels on PyPI support Python 3.10 and later.

### SQL parser versions, limits, and security fixes

(1.11) Core 1.11.8 lifts the `sqlparse<0.5.5` cap from 1.11.2 and introduces `--sqlparse` to configure parser limits. Core 1.11.14 requires `sqlparse>=0.5.5,<0.7.0`.

(1.11.0-update-2) Starting in Core 1.11.8, `MAX_GROUPING_TOKENS` and `MAX_GROUPING_DEPTH` default to `None` independently. You can configure either limit on its own.

(1.11.0-update-2) For deployments that pin dependencies, `sqlparse` 0.6.0 contains the parser denial-of-service fixes cited in the Core 1.11.14 release notes.

(1.12.0-update-2) Core 1.12.3 requires `sqlparse>=0.5.5,<0.7.0`.

## Environment variables, authentication, and updates

### Engine environment variables

(1.11) Core reserves the `DBT_ENGINE` prefix for engine environment variables, including record-mode settings. Starting in 1.11.8, the CLI recognizes this prefix.

### Engine state environment variables

(1.12.0) Core recognizes `DBT_ENGINE_STATE_EMIT_REUSED_STATUS`, `DBT_ENGINE_STATE_OAUTH_CLIENT_ID`, `DBT_ENGINE_STATE_AUTH_URL`, `DBT_ENGINE_STATE_TOKEN_URL`, and `DBT_ENGINE_STATE_API_URL`.

### Engine environment variable names

(2026-11-dbt-labs-dbt-release-notes) In dbt 2.0.11, use `DBT_ENGINE_AI_PROVIDER` for the AI provider, `DBT_ENGINE_GENERATE_INFO_SCHEMA` for `--generate-info-schema`, and `DBT_ENGINE_INFO_SCHEMA_DIR` for `--info-schema-dir`. Update scripts that set `DBT_AI_PROVIDER`, `DBT_GENERATE_INFO_SCHEMA`, or `DBT_INFO_SCHEMA_DIR`.

### Private S3 updates

(2026-11-dbt-labs-dbt-release-notes) The dbt 2.0.11 updater supports authenticated downloads of release manifests and binaries from private S3 locations.

### Account-host SSO login

(2026-11-dbt-labs-dbt-release-notes) For SSO accounts that the registration page cannot route, set `DBT_CLOUD_LOGIN_HOST` and optionally `DBT_CLOUD_LOGIN_ACCOUNT_ID` before running `dbt login` in dbt 2.0.11. The CLI uses the account host's `/oauth/authorize` endpoint.

### HTTPS certificate trust

(2026-11-dbt-labs-dbt-release-notes) dbt 2.0.11 uses the operating system's certificate store for HTTPS certificate verification. Install a TLS-inspecting proxy's CA certificate in that store.
