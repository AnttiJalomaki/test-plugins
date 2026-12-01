# Operations and Observability

## Configuration loading and workers

### Config path from the environment

Set `CONFIG_FILE_PATH` to start the proxy with a mounted config file using its regular startup command.

```sh
CONFIG_FILE_PATH=/path/to/config.yaml litellm
```

### Config from an object-storage bucket

Set the bucket name and object key in the proxy process's environment before starting it. Set `LITELLM_CONFIG_BUCKET_TYPE=gcs` for GCS and omit the type for S3.

```sh
export LITELLM_CONFIG_BUCKET_NAME=proxy-configs
export LITELLM_CONFIG_BUCKET_OBJECT_KEY=proxy_config.yaml
```

### Reloading database-backed configuration

When `general_settings.store_model_in_db` is enabled, all supported object types load from the database by default, and `supported_db_objects: [models, guardrails]` limits loading to those types. Set `general_settings.proxy_config_reload_interval_seconds` or `PROXY_CONFIG_RELOAD_INTERVAL_SECONDS` at startup to control the per-pod refresh interval, which defaults to 30 seconds.

### Periodic reload schedules

Source batch: `1.97.0`.

The proxy persists periodic reload schedule state across restarts. Scheduled reloads also run with `store_model_in_db` disabled.

### Worker startup hooks

Set `LITELLM_WORKER_STARTUP_HOOKS` to a comma-separated list such as `app.startup:init_worker,app.metrics:init_worker_metrics`. Each worker runs those callables before it loads configuration or connects to the database.

### Global Control Plane worker registration

Define `worker_registry` at the top level of the control plane config with a unique `worker_id`, display `name`, and full HTTP(S) `url` for every worker. On each worker, set `general_settings.control_plane_url: https://control.example.com` to enable cross-origin sign-in through `/v3/login` and `/v3/login/exchange` while keeping the worker's state independent.

```yaml
worker_registry:
  - worker_id: eu
    name: Europe
    url: https://eu.proxy.example.com
```

### Background job deployment roles

Set `LITELLM_JOB_ROLE=serving` on serving replicas to leave single-owner jobs such as key rotation, budget resets, and spend-log cleanup to a dedicated deployment with `LITELLM_JOB_ROLE=worker`. `all` is the default, and both `all` and `worker` register every job.

### Staggered background jobs

`general_settings.scheduled_job_stagger` spreads job start times across replicas by default in a 300-second window. Set `window_seconds` to change it, `identity` to override the pod or host identity used for the offset, or `offsets` to map scheduler job IDs to explicit offsets in seconds. A job offset of `0` pins it to its original schedule.

### Sovereign cloud storage endpoints

Source batch: `1.97.0`.

Set `AZURE_STORAGE_ENDPOINT_SUFFIX` to select the storage endpoint suffix for a sovereign cloud.

## Database connections and migrations

### Per-worker database pool

Under `general_settings`, `database_connection_pool_limit` defaults to 10 connections per worker process. Multiply the limit by the total number of workers across replicas to size the database connection budget, and set `database_connection_timeout` in seconds to bound connection calls.

### Prisma connection URL settings

In `general_settings`, `database_connect_timeout` bounds opening a new connection and `database_socket_timeout` sets the socket timeout, both in seconds. The proxy applies them to `DATABASE_URL` and `DIRECT_URL`, leaves Prisma's defaults in effect when they are unset, and lets `database_extra_connection_params` pass through arbitrary URL parameters that override proxy-added values for the same keys.

```yaml
general_settings:
  database_connect_timeout: 15
  database_socket_timeout: 300
  database_extra_connection_params:
    sslmode: require
```

### Prepared statements with transaction pooling

Set `general_settings.database_disable_prepared_statements: true` to add `pgbouncer=true` to the Prisma URL and prevent reuse of server-side prepared statements with transaction pooling or across schema changes. An explicit `pgbouncer` in `database_extra_connection_params` takes precedence.

### Database reader endpoint

Set `DATABASE_URL_READ_REPLICA` to send read-only queries to a replica while writes continue to use `DATABASE_URL`. With `IAM_TOKEN_DB_AUTH=True`, reader and writer tokens are refreshed together, and experimental componentized deployments can assemble the reader URL from `DATABASE_HOST_READ_REPLICA` and related `DATABASE_*_READ_REPLICA` variables.

### Database statement and lock deadlines

Set `general_settings.database_statement_timeout` to limit how long a PostgreSQL statement can run and `database_lock_timeout` to limit how long it can wait for a lock. Both values are in seconds and default to no limit, and the statement deadline applies to `DATABASE_URL` while migrations use `DIRECT_URL` without that deadline.

```yaml
general_settings:
  database_statement_timeout: 30
  database_lock_timeout: 5
```

### Database startup failures

Source batch: `1.97.0`.

The proxy can start without its database after a recoverable outage. Other database startup errors prevent it from serving without the database.

### Offline container migrations

Source batch: `1.93.0`.

The runtime image bundles the migration CLI and engines at a fixed path, so fresh-database migrations can run offline under arbitrary user IDs.

### Migration failure mode

The standalone migration entrypoint used by Docker and Helm fails the job on a migration error by default. For migrations run at proxy startup, set `ENFORCE_PRISMA_MIGRATION_CHECK=true` or pass `--enforce_prisma_migration_check` to exit on failure. Standalone migrations accept `ENFORCE_PRISMA_MIGRATION_CHECK=false` to log the error and continue.

### Prisma migration command timeouts

`LITELLM_PRISMA_BOOTSTRAP_TIMEOUT` sets the toolchain bootstrap deadline in seconds and defaults to `600`, while `LITELLM_PRISMA_COMMAND_TIMEOUT` defaults to `60` for ordinary Prisma commands. `LITELLM_PRISMA_MIGRATE_DEPLOY_TIMEOUT` overrides the deadline for `prisma migrate deploy`, which otherwise uses the greater of 600 seconds and the ordinary command timeout.

### Migration checks and spend-log indexes

Source batch: `2026-10-litellm-release-notes`.

On the v1.103 branch, v1.103.3 enforces the proxy migration check by default. The migrations and the sanity check leave creation of the hand-built `SpendLogs` indexes to separate provisioning.

### Migration dry run and spend-log indexes

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, the pre-migration check runs pending migrations and rolls them back, and the upgrade checks whether existing spend-log rows would prevent creation of the `(api_key, startTime)` index. Versions v1.103.11 and v1.104.9 build missing spend-log lookup indexes after migrations.

### Vector-store metadata cleanup

Source batch: `2026-10-litellm-release-notes`.

When upgrading to v1.106.1, run `db_scripts/strip_vector_store_internal_metadata.py` for vector stores created before that release. It removes proxy-added metadata keys that can cause HTTP `400` on metadata updates.

## Health checks and shared infrastructure

### Health-based routing across replicas

Under `general_settings`, set `use_shared_health_check: true` to share health check results in Redis, and `enable_health_check_routing: true` to filter unhealthy deployments when routing. `health_check_staleness_threshold` sets the maximum result age in seconds, and `health_check_ignore_transient_errors: true` keeps probe HTTP `408` and `429` failures out of routing and cooldown decisions.

### Health probe scope and token budgets

Set `general_settings.health_check_skip_disabled_background_models: true` to honor `model_info.disable_background_health_check` on on-demand `GET /health` checks too. For background probes without a model-specific `health_check_max_tokens`, `BACKGROUND_HEALTH_CHECK_MAX_TOKENS` sets a global cap including for wildcard deployments, and `BACKGROUND_HEALTH_CHECK_MAX_TOKENS_REASONING` takes precedence for non-wildcard reasoning deployments.

### Background health-check model groups

Set `general_settings.background_health_check_model_groups: [chat]` to restrict both background probes and health-aware routing to the listed model groups. By default both apply to all groups when enabled.

### Separate coordination Redis

Source batch: `1.93.0`.

Configure the usage and coordination cache through `REDIS_*` environment variables independently of response caching.

### Redis circuit breaker

The Redis circuit breaker opens after five consecutive failures and tries recovery after 60 seconds by default. Set `REDIS_CIRCUIT_BREAKER_FAILURE_THRESHOLD` and `REDIS_CIRCUIT_BREAKER_RECOVERY_TIMEOUT` to change those values, or set `REDIS_CIRCUIT_BREAKER_ENABLED=false` to disable it.

## Pricing, spend reports, and retention

### Model cost map refreshes

Source batch: `1.97.0`.

Cost map fetch retries honor `Retry-After`, and the proxy keeps its current map if a reload fails. Price data reloads preserve custom `model_info`.

### Startup with an unreachable model cost map

Source batch: `2026-10-litellm-release-notes`.

Versions 1.104.7, 1.105.5, and 1.106.4 let the proxy start when it cannot reach the remote model cost map. That condition could cause an `ImportError` at startup from v1.104.0.

### Catalog pricing and custom cost maps

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, set `model_info.pricing_provider` to use another provider's catalog rates for a deployment. `LITELLM_MODEL_COST_MAP_URL` accepts `s3://` URIs, and custom cost maps should use `max_input_tokens` and `max_output_tokens` in place of the removed `max_tokens` field.

### Cost accounting for deployment aliases

For an `azure/` deployment, `model_info.base_model` also selects the catalog entry used to calculate response cost when the upstream response reports a generic model name. An SDK success callback can read the calculated cost from `kwargs["response_cost"]`.

### Spend accounting

Source batch: `1.97.0`.

Spend calculations use the cost recorded for each request. Batch accounting includes Responses API usage.

### Pass-through spend attribution

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, pass-through upstreams can return `x-litellm-upstream-model` with the serving model name for spend tracking.

### Agent session budgets on pass-through calls

Source batch: `2026-11-litellm-release-notes-2`.

Starting in v1.108.17, Agents API session calls through `/openai` record spend and count toward key and team budgets.

### Spend for canceled response streams

Source batch: `2026-11-litellm-release-notes-2`.

In v1.108.20, canceled `/v1/responses` streams on the `openai/` and `azure/` adapters are billed using provider-reported usage.

### Failed request accounting

Source batch: `2026-11-litellm-release-notes-2`.

In v1.108.21 and v1.111.1, failed requests no longer produce zero-cost rows in spend logs or daily usage.

### Spend reports filtered by team

Source batch: `1.93.0`.

Pass `team_id` alongside `group_by=team` to scope `/global/spend/report` to one team.

### Caller-scoped spend reports

Source batch: `1.97.0`.

The proxy adds caller-scoped spend report endpoints for keys, users, teams, and organizations.

### Scope of spend lists

By default, `/spend/keys` and `/spend/users` return only the caller's rows for non-admin API keys, and `general_settings.scope_spend_list_endpoints_to_caller: false` disables scoping. Setting `general_settings.legacy_unscoped_spend_list_endpoints: true` or `LITELLM_LEGACY_UNSCOPED_SPEND_LIST_ENDPOINTS=true` restores access to all rows and overrides the scoping flag.

### Auto-router savings

Source batch: `1.97.0`.

The cost-optimization dashboard shows net auto-router savings. The default savings baseline comes from the hardest complexity tier, and benchmarks aggregate by session.

### Cost polling and expiration

`PROXY_BATCH_POLLING_ENABLED=false` disables the batch and Responses cost polling jobs, and `MAX_OBJECTS_PER_POLL_CYCLE` caps managed objects fetched per cycle at 50 by default. Non-terminal objects older than `MANAGED_OBJECT_STALENESS_CUTOFF_DAYS` (default 7) are marked `stale_expired` and skipped by polling.

### Spend-log cleanup and partition scheduling

Set `general_settings.maximum_spend_logs_retention_period: 30d` for a 30-day retention window and `maximum_spend_logs_cleanup_cron` to schedule deletion. For an already partitioned spend-log table, `SPEND_LOG_PARTITION_INTERVAL` sets `day`, `week`, or `month` granularity (default `day`), and `SPEND_LOG_PARTITION_PRECREATE_AHEAD` controls the number of future partitions created per cleanup run (default 7).

### Spend-log cleanup limits

Under `general_settings`, tune `maximum_spend_logs_cleanup_batch_size` (default `1000` rows), `maximum_spend_logs_cleanup_max_batches` (default `500` per table), `maximum_spend_logs_cleanup_run_budget` (default `5m` across all tables), and `maximum_spend_logs_cleanup_batch_timeout` (default `30s` for each delete statement). Cleanup resumes from the same cutoff on the next run when the time budget expires. In `maximum_spend_logs_cleanup_cron`, use weekday names such as `sun`, since the scheduler numbers weekdays starting with Monday at `0`.

### Spend-log size limit

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, set `maximum_spend_logs_size` to enable size-based retention. Cleanup deletes the oldest spend logs first when the limit is exceeded.

### Spend-log queue during database outages

Failed spend-log writes are requeued, and the proxy drops the oldest queued logs when `SPEND_LOG_QUEUE_MAX_BYTES` is exceeded (default `64000000`). The proxy splits individual writes at either `SPEND_LOG_WRITE_BATCH_MAX_BYTES` (default `2000000`) or `SPEND_LOG_WRITE_BATCH_MAX_ROWS` (default `100`).

## Tracing and logging

### OpenTelemetry GenAI convention opt-in

Set `OTEL_SEMCONV_STABILITY_OPT_IN=gen_ai_latest_experimental` to use the newer GenAI conventions. LLM-call spans use the name `{operation} {model}`, carry `gen_ai.provider.name`, and omit `raw_gen_ai_request`.

### OpenTelemetry error and streaming attributes

Source batch: `1.93.0`.

Update trace queries for proxy-specific error details to use the `litellm.*` attribute namespace. Version 2 error spans also carry standard `error.*` attributes, failed calls emit the `gen_ai.client.operation.exception` event, and streaming spans report `gen_ai.response.time_to_first_chunk`.

### Inference service-tier tracing

Source batch: `1.97.0`.

OpenTelemetry inference spans now include service-tier attributes.

### OpenTelemetry content and metadata

`OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` defaults to `NO_CONTENT` and also accepts `SPAN_ONLY`, `EVENT_ONLY`, or `SPAN_AND_EVENT`. `LITELLM_OTEL_BAGGAGE_TEAM_METADATA_KEYS` takes a comma-separated allowlist of team metadata keys to attach under `litellm.team.metadata` and defaults to an empty list.

### OpenTelemetry request span layout

By default, LLM-call attributes are on the proxy request root span. Set `USE_OTEL_LITELLM_REQUEST_SPAN=true` to restore the per-call child span `litellm_request`, or set `OTEL_IGNORE_CONTEXT_PROPAGATION=true` to start each proxy trace at its own root regardless of incoming parent context.

### OpenTelemetry callback compatibility

Source batch: `2026-10-litellm-release-notes`.

In v1.103.8, the `otel` callback can initialize with OpenTelemetry 1.44 and newer.

### Request correlation in logs

Set `litellm_settings.request_correlation_in_logs: true` to add `trace_id` and `session_id` to request log lines in either plain text or JSON and to expose `session_id` in `StandardLoggingPayload`.

### Guardrail information in spend logs

Source batch: `1.93.0`.

The `store_prompts_in_spend_logs` setting also controls whether spend logs retain `guardrail_information`.

### Team callback logging

Source batch: `1.97.0`.

Calling `disable_logging` in team callbacks now stops logging for the team.

### Credential redaction in logs

Source batch: `1.97.0`.

The proxy redacts credential headers in request-log copies. Secret redaction also covers log records emitted outside the library’s own logger.

### Failure logs for rejected requests

Source batch: `2026-10-litellm-release-notes`.

In v1.103.10, v1.104.8, v1.105.6, and v1.106.5, failure logs for rejected requests retain only core request fields, `tags`, and guardrail details.

### GCS logger configuration

Source batch: `2026-10-litellm-release-notes`.

In v1.103.10, v1.104.8, v1.105.6, and v1.106.5, the GCS logger uses the bucket and credentials configured on the proxy.

### Router debug logging

`Router(set_verbose=True)` enables router logging at `INFO` by default. Pass `debug_level="DEBUG"` alongside it to enable debug logs.

### SDK router webhook alerts

Pass an `AlertingConfig` to the router to send provider API exceptions and slow-response alerts to a webhook.

```python
from litellm import Router
from litellm.types.router import AlertingConfig

router = Router(
    model_list=model_list,
    alerting_config=AlertingConfig(alerting_threshold=10, webhook_url=webhook_url),
)
```

## Dashboard and client workflows

### Admin UI build runtime

Source batch: `1.97.0`.

Use Node.js 24 to build the Admin UI. The dashboard bootstrap selects the supported Node version through `nvm` or `fnm`.

### Dashboard read access

Source batch: `1.97.0`.

`proxy_admin_viewer` has the same read access as `proxy_admin`. The dashboard shows guardrail review buttons to administrators only.

### Playground access and response mode

Source batch: `1.97.0`.

Viewer roles cannot open the Playground by navigating directly to its URL. Playground users can toggle non-streaming responses.

### Chat UI default

Source batch: `2026-11-litellm-release-notes-1`.

The Chat page is enabled by default in v1.109.0. Set `enable_chat_ui: false` to hide it. Chat supports document uploads, and replies can keep running after the browser closes.

### CLI token helper

Source batch: `1.93.0`.

Use the signed-in CLI as a token source for clients that support `apiKeyHelper`.

```json
{"apiKeyHelper": "lite auth print-token"}
```

### Subscription login through the gateway

Source batch: `2026-11-litellm-release-notes-1`.

In v1.109.0, `lite claude --subscription` and `lite codex --subscription` preserve the client's subscription login while routing through the gateway.
