# Operations and observability

## Worker lifecycle and request admission

### Global Control Plane worker registration

Define `worker_registry` at the top level of the control plane config with a unique `worker_id`, display `name`, and full HTTP(S) `url` for every worker. On each worker, set `general_settings.control_plane_url: https://control.example.com` to enable cross-origin sign-in through `/v3/login` and `/v3/login/exchange` while keeping the worker's state independent.

```yaml
worker_registry:
  - worker_id: eu
    name: Europe
    url: https://eu.proxy.example.com
```

### Worker startup hooks

Set `LITELLM_WORKER_STARTUP_HOOKS` to a comma-separated list such as `app.startup:init_worker,app.metrics:init_worker_metrics`. Each worker runs those callables before it loads configuration or connects to the database.

### Per-worker request admission

Set `general_settings.max_in_flight_requests_per_worker` to enable a concurrency cap with a bounded wait queue. `max_queued_requests_per_worker` defaults to the concurrency cap and `admission_queue_timeout_seconds` defaults to one second. A full queue returns HTTP `503` with `Retry-After: 1`, and a queue wait that times out also returns `503`.

```yaml
general_settings:
  max_in_flight_requests_per_worker: 100
  max_queued_requests_per_worker: 25
  admission_queue_timeout_seconds: 0.5
```

### Graceful shutdown drain

Set `general_settings.enable_drain_endpoint: true` to expose `GET /health/drain` for a Kubernetes `preStop` hook, and set `DRAIN_ENDPOINT_TOKEN` or `general_settings.drain_endpoint_token` to require a matching `X-Drain-Token`. `GRACEFUL_SHUTDOWN_TIMEOUT` bounds draining on the hook or `SIGTERM` and defaults to 30 seconds.

### Cancellation on client disconnect

Set `general_settings.cancel_on_disconnect: true` to cancel an in-flight non-streaming provider call on client disconnect and log it as a `499`.

### Background job deployment roles

Set `LITELLM_JOB_ROLE=serving` on serving replicas to leave single-owner jobs such as key rotation, budget resets, and spend-log cleanup to a dedicated deployment with `LITELLM_JOB_ROLE=worker`. `all` is the default, and both `all` and `worker` register every job.

### Staggered background jobs

`general_settings.scheduled_job_stagger` spreads job start times across replicas by default in a 300-second window. Set `window_seconds` to change it, `identity` to override the pod or host identity used for the offset, or `offsets` to map scheduler job IDs to explicit offsets in seconds. A job offset of `0` pins it to its original schedule.

## Health checks and shared caches

### Health-based routing across replicas

Under `general_settings`, set `use_shared_health_check: true` to share health check results in Redis, and `enable_health_check_routing: true` to filter unhealthy deployments when routing. `health_check_staleness_threshold` sets the maximum result age in seconds, and `health_check_ignore_transient_errors: true` keeps probe HTTP `408` and `429` failures out of routing and cooldown decisions.

### Health probe scope and token budgets

Set `general_settings.health_check_skip_disabled_background_models: true` to honor `model_info.disable_background_health_check` on on-demand `GET /health` checks too. For background probes without a model-specific `health_check_max_tokens`, `BACKGROUND_HEALTH_CHECK_MAX_TOKENS` sets a global cap including for wildcard deployments, and `BACKGROUND_HEALTH_CHECK_MAX_TOKENS_REASONING` takes precedence for non-wildcard reasoning deployments.

### Background health-check model groups

Set `general_settings.background_health_check_model_groups: [chat]` to restrict both background probes and health-aware routing to the listed model groups. By default both apply to all groups when enabled.

### Separate coordination Redis

(1.93.0) Configure the usage and coordination cache through `REDIS_*` environment variables independently of response caching.

### Redis circuit breaker

The Redis circuit breaker opens after five consecutive failures and tries recovery after 60 seconds by default. Set `REDIS_CIRCUIT_BREAKER_FAILURE_THRESHOLD` and `REDIS_CIRCUIT_BREAKER_RECOVERY_TIMEOUT` to change those values, or set `REDIS_CIRCUIT_BREAKER_ENABLED=false` to disable it.

## Cost maps, accounting, and spend reports

### Cost map refreshes and startup availability

(1.97.0) Cost map fetch retries honor `Retry-After`, and the proxy keeps its current map if a reload fails. Price data reloads preserve custom `model_info`.

Versions 1.104.7, 1.105.5, and 1.106.4 let the proxy start when it cannot reach the remote model cost map. That condition could cause an `ImportError` at startup from v1.104.0.

### Catalog pricing and custom cost maps

In v1.109.0, set `model_info.pricing_provider` to use another provider's catalog rates for a deployment. `LITELLM_MODEL_COST_MAP_URL` accepts `s3://` URIs, and custom cost maps should use `max_input_tokens` and `max_output_tokens` in place of the removed `max_tokens` field.

### Cost accounting for deployment aliases

For an `azure/` deployment, `model_info.base_model` also selects the catalog entry used to calculate response cost when the upstream response reports a generic model name. An SDK success callback can read the calculated cost from `kwargs["response_cost"]`.

### Spend accounting

(1.97.0) Spend calculations use the cost recorded for each request. Batch accounting includes Responses API usage.

### Agent session budgets on pass-through calls

Starting in v1.108.17, Agents API session calls through `/openai` record spend and count toward key and team budgets.

### Spend for canceled response streams

In v1.108.20, canceled `/v1/responses` streams on the `openai/` and `azure/` adapters are billed using provider-reported usage.

### Failed request accounting

In v1.108.21 and v1.111.1, failed requests no longer produce zero-cost rows in spend logs or daily usage.

### Pass-through spend attribution

In v1.109.0, pass-through upstreams can return `x-litellm-upstream-model` with the serving model name for spend tracking.

### Cost polling and expiration

`PROXY_BATCH_POLLING_ENABLED=false` disables the batch and Responses cost polling jobs, and `MAX_OBJECTS_PER_POLL_CYCLE` caps managed objects fetched per cycle at 50 by default. Non-terminal objects older than `MANAGED_OBJECT_STALENESS_CUTOFF_DAYS` (default 7) are marked `stale_expired` and skipped by polling.

### Spend reports filtered by team

(1.93.0) Pass `team_id` alongside `group_by=team` to scope `/global/spend/report` to one team.

### Caller-scoped spend reports

(1.97.0) The proxy adds caller-scoped spend report endpoints for keys, users, teams, and organizations.

### Scope of spend lists

By default, `/spend/keys` and `/spend/users` return only the caller's rows for non-admin API keys, and `general_settings.scope_spend_list_endpoints_to_caller: false` disables scoping. Setting `general_settings.legacy_unscoped_spend_list_endpoints: true` or `LITELLM_LEGACY_UNSCOPED_SPEND_LIST_ENDPOINTS=true` restores access to all rows and overrides the scoping flag.

### Auto-router savings

(1.97.0) The cost-optimization dashboard shows net auto-router savings. The default savings baseline comes from the hardest complexity tier, and benchmarks aggregate by session.

## Spend-log retention, queues, and audit records

### Spend-log cleanup and partition scheduling

Set `general_settings.maximum_spend_logs_retention_period: 30d` for a 30-day retention window and `maximum_spend_logs_cleanup_cron` to schedule deletion. For an already partitioned spend-log table, `SPEND_LOG_PARTITION_INTERVAL` sets `day`, `week`, or `month` granularity (default `day`), and `SPEND_LOG_PARTITION_PRECREATE_AHEAD` controls the number of future partitions created per cleanup run (default 7).

### Spend-log cleanup limits

Under `general_settings`, tune `maximum_spend_logs_cleanup_batch_size` (default `1000` rows), `maximum_spend_logs_cleanup_max_batches` (default `500` per table), `maximum_spend_logs_cleanup_run_budget` (default `5m` across all tables), and `maximum_spend_logs_cleanup_batch_timeout` (default `30s` for each delete statement). Cleanup resumes from the same cutoff on the next run when the time budget expires. In `maximum_spend_logs_cleanup_cron`, use weekday names such as `sun`, since the scheduler numbers weekdays starting with Monday at `0`.

### Spend-log size limit

In v1.109.0, set `maximum_spend_logs_size` to enable size-based retention. Cleanup deletes the oldest spend logs first when the limit is exceeded.

### Spend-log queue during database outages

Failed spend-log writes are requeued, and the proxy drops the oldest queued logs when `SPEND_LOG_QUEUE_MAX_BYTES` is exceeded (default `64000000`). The proxy splits individual writes at either `SPEND_LOG_WRITE_BATCH_MAX_BYTES` (default `2000000`) or `SPEND_LOG_WRITE_BATCH_MAX_ROWS` (default `100`).

### Guardrail information in spend logs

(1.93.0) The `store_prompts_in_spend_logs` setting also controls whether spend logs retain `guardrail_information`.

### Team callback logging

(1.97.0) Calling `disable_logging` in team callbacks now stops logging for the team.

### Failure logs for rejected requests

In v1.103.10, v1.104.8, v1.105.6, and v1.106.5, failure logs for rejected requests retain only core request fields, `tags`, and guardrail details.

### GCS logger configuration

In v1.103.10, v1.104.8, v1.105.6, and v1.106.5, the GCS logger uses the bucket and credentials configured on the proxy.

### Management audit logging

Enterprise deployments record audit entries for creates, updates, and deletes of management objects such as keys, teams, and users by default. Set `litellm_settings.store_audit_logs` to control it, or use `LITELLM_STORE_AUDIT_LOGS` when the YAML setting is unset.

## Tracing and request diagnostics

### OpenTelemetry error, stream, and service-tier attributes

(1.93.0) Update trace queries for proxy-specific error details to use the `litellm.*` attribute namespace. Version 2 error spans also carry standard `error.*` attributes, failed calls emit the `gen_ai.client.operation.exception` event, and streaming spans report `gen_ai.response.time_to_first_chunk`.

(1.97.0) OpenTelemetry inference spans now include service-tier attributes.

### OpenTelemetry content and metadata

`OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT` defaults to `NO_CONTENT` and also accepts `SPAN_ONLY`, `EVENT_ONLY`, or `SPAN_AND_EVENT`. `LITELLM_OTEL_BAGGAGE_TEAM_METADATA_KEYS` takes a comma-separated allowlist of team metadata keys to attach under `litellm.team.metadata` and defaults to an empty list.

### OpenTelemetry request span layout

By default, LLM-call attributes are on the proxy request root span. Set `USE_OTEL_LITELLM_REQUEST_SPAN=true` to restore the per-call child span `litellm_request`, or set `OTEL_IGNORE_CONTEXT_PROPAGATION=true` to start each proxy trace at its own root regardless of incoming parent context.

### OpenTelemetry GenAI convention opt-in

Set `OTEL_SEMCONV_STABILITY_OPT_IN=gen_ai_latest_experimental` to use the newer GenAI conventions. LLM-call spans use the name `{operation} {model}`, carry `gen_ai.provider.name`, and omit `raw_gen_ai_request`.

### OpenTelemetry callback compatibility

In v1.103.8, the `otel` callback can initialize with OpenTelemetry 1.44 and newer.

### Handling missing session IDs

Set `general_settings.missing_session_id: generate` to give each LLM request without a session ID one ID shared by its trace, spend log, and logging callbacks, or set it to `reject` to return HTTP `400`. This policy applies to LLM routes, and clients can supply their own session ID with `x-litellm-session-id` or `metadata.session_id`.

### Request correlation in logs

Set `litellm_settings.request_correlation_in_logs: true` to add `trace_id` and `session_id` to request log lines in either plain text or JSON and to expose `session_id` in `StandardLoggingPayload`.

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

### Provider request inspection

Use the proxy's `/utils/transform_request` endpoint to inspect the request it builds for a provider, including prompt formatting, headers, and provider-specific parameters.

## Source attribution

Versioned source batches represented here: `1.93.0`, `1.97.0`, `2026-10-litellm-release-notes`, `2026-11-litellm-release-notes-1`, `2026-11-litellm-release-notes-2`.
