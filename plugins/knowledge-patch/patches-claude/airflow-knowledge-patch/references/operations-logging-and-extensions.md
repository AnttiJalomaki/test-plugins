# Operations, Logging, and Extensions

## API server deployment and configuration

### API server configuration (3.0.0)

Move `workers` and `access_logfile` from `[webserver]` to `[api]`. Move `web_server_host`, `web_server_port`, `web_server_worker_timeout`, `web_server_ssl_cert`, and `web_server_ssl_key` there as `host`, `port`, `worker_timeout`, `ssl_cert`, and `ssl_key`. In 3.0.2, `secret_key` also moves to `[api]`.

### API server settings (3.1.0)

Move `log_fetch_timeout_sec`, `hide_paused_dags_by_default`, `page_size`, `default_wrap`, `require_confirmation_dag_change`, and `auto_refresh_interval` from `[webserver]` to `[api]`. Remove `[webserver] instance_name_has_markup` and `warn_deployment_exposure`.

### API server access logging (3.1.0)

Replace `[api] access_logfile` with `[api] log_config` and set it to the path of a logging configuration file compatible with `logging.config.fileConfig`.

### API server worker default (3.1.0)

`[api] workers` now defaults to `1`, down from `4`. Set it explicitly if your deployment expects four workers per API server.

### API server database connections (2026-11-apache-airflow-release-notes)

Each API server worker has separate sync and async pools, sized by the same `[database] sql_alchemy_pool_size` and `sql_alchemy_max_overflow` settings. Budget for up to 30 connections per worker with the defaults, including when `airflow api-server --apps` serves only `core` or only `execution`.

### Gunicorn for rolling API server worker restarts (3.2.0)

Install `apache-airflow-core[gunicorn]` and configure the API server as shown to recycle one worker at a time every 12 hours. The default server type is Uvicorn.

```ini
[api]
server_type = gunicorn
worker_refresh_interval = 43200
worker_refresh_batch_size = 1
```

### Separate Execution API deployment (release-notes-part-003)

From 3.0.1, the default Execution API server URL is relative to the API base URL. Airflow 3.0.4 honors the API server's `--apps` selection when the Execution API is deployed separately.

```bash
airflow api-server --apps execution
```

### Execution API URL configuration alias (release-notes-part-002)

Airflow 3.3.0 restores `[core] execution_api_server_url` as a deprecated alias for `[workers] execution_api_server_url`.

### API transport security (3.3.0)

The API client and server support mutual TLS and private certificate authorities. CORS exposes `allow_credentials` for credentialed requests, which require explicitly configured origins.

### Execution API trust roots (2026-11-apache-airflow-release-notes)

With `[api] client_use_public_certs` enabled by default, the Task SDK trusts the worker OS certificate store and the CAs configured through `[api] ssl_ca_file` and `ssl_cert`. Install required public roots in the OS store and check private-CA server certificates for `serverAuth` on macOS and Windows.

### Trusted forwarding proxies under Gunicorn (2026-09-apache-airflow-release-notes)

The Gunicorn API server honors `FORWARDED_ALLOW_IPS`. For example, set `FORWARDED_ALLOW_IPS=192.0.2.10` in the API server environment to trust forwarded headers from that proxy.

### API server DAG cache expiration (2026-09-apache-airflow-release-notes)

The API server honors the configured DAG cache TTL even when the cache has no size limit.

### API fallback page limit (3.2.0)

Use `[api] fallback_page_limit` in place of the deprecated `[api] page_size`.

## DAG processor and discovery configuration

### DAG processor configuration (3.0.0)

Move `dag_file_processor_timeout` from `[core]` and `parsing_processes`, `file_parsing_sort_mode`, `max_callbacks_per_loop`, `min_file_process_interval`, `stale_dag_threshold`, and `print_stats_interval` from `[scheduler]` to `[dag_processor]`. Remove the old `[scheduler] processor_poll_interval` and `[logging]` options `dag_processor_manager_log_location`, `dag_processor_manager_log_stdout`, and `log_processor_filename_template`.

### Scheduler parsing cleanup interval (release-notes-part-006)

Set `[scheduler] parsing_cleanup_interval` in place of `deactivate_stale_dags_interval`. The old name still works with a deprecation warning and is scheduled for removal in Airflow 3.

### Removed stale-DAG setting (release-notes-part-003)

Remove `dag_stale_not_seen_duration` from Airflow 3.1.0 configurations. The option has been removed.

### Removed scheduler and webserver settings (release-notes-part-004)

Remove `[scheduler] use_job_schedule` and `use_local_tz` when upgrading to Airflow 3.0. The API server also drops the old `[webserver]` settings `allow_raw_html_descriptions`, `cookie_samesite`, `error_logfile`, `access_logformat`, and `web_server_master_timeout`.

### DAG file discovery uses glob patterns (3.0.0)

Update regular expressions in existing `.airflowignore` files for the new default glob syntax.

### Pattern precedence in .airflowignore (release-notes-part-003)

Airflow 3.1.1 restores pattern-order precedence in `.airflowignore`. From 3.1.6, negated glob patterns also work in subfolders.

## Executors, scheduler limits, and worker lifecycle

### Executor workload queues (2026-11-apache-airflow-release-notes)

Custom executors should declare `supported_workload_types`, implement `trigger_workloads`, and use `BaseExecutor.executor_queues` keyed by `WorkloadType`. Compatibility shims such as `queued_tasks`, `queued_callbacks`, `supports_callbacks`, and `trigger_tasks` warn ahead of Airflow 4.0 removal, and connection tests now take priority over tasks within the shared per-heartbeat budget.

### Kubernetes executor configuration (release-notes-part-006)

Move executor settings from `[kubernetes]` to `[kubernetes_executor]`. Configure `KubernetesPodOperator` separately because the renamed section applies only to the executor.

### Celery application path (release-notes-part-005)

In 2.7.0, use the provider path in `[celery]` and point Celery health checks at `airflow.providers.celery.executors.celery_executor.app`.

```ini
[celery]
celery_app_name = airflow.providers.celery.executors.celery_executor
```

### Multiple executors in one DAG (release-notes-part-004)

In 2.10.0, experimental multi-executor support lets tasks in one DAG select different executors. List the installed executors in `[core]`, for example `executor = LocalExecutor,CeleryExecutor`, then select one on a task with `executor="CeleryExecutor"`.

### Available pool slots cap task priority (3.0.0)

The scheduler caps a task's effective `priority_weight` by the number of available slots in its pool.

### Priority weight bounds (release-notes-part-004)

Airflow 2.10.4 clamps stored task-instance `priority_weight` values to the signed 32-bit range, from `-2147483648` to `2147483647`. Custom priority strategies should account for values outside this range collapsing to the corresponding bound.

### Priority weight strategy methods removed (3.2.0)

Remove calls to `serialize()` and `deserialize()` on custom `PriorityWeightStrategy` implementations. Airflow has removed both methods from the experimental base class.

### Scheduler task-instance query limit (release-notes-part-005)

Airflow 2.7.0 lowers `[scheduler] max_tis_per_query` from 512 to 16. Set it to `0` to use `[core] parallelism` as the limit.

### Queued task timeout (release-notes-part-005)

Airflow 2.6.0 consolidates queued-task timeouts under `[scheduler] task_queued_timeout`. Migrate `[kubernetes] worker_pods_pending_timeout` and `[celery] stalled_task_timeout` or `task_adoption_timeout`. While old values are present, Airflow uses the longest configured timeout.

### Worker heartbeat failure budget (2026-11-apache-airflow-release-notes)

`[workers] max_failed_heartbeats` is now the sole failure budget for task heartbeats and defaults to 30, up from 3. At the default 5-second interval, a worker tolerates roughly `5 × max_failed_heartbeats` seconds before terminating a task, so review explicit overrides against `[scheduler] task_instance_heartbeat_timeout`.

### Multiprocessing settings by component (3.3.0)

Configure the startup method with `[core] mp_start_method` and forkserver preloads with `[core] mp_forkserver_preload`. Override either setting per component in `[scheduler]`, `[triggerer]`, or `[dag_processor]`.

```ini
[dag_processor]
mp_start_method = forkserver
```

### Scheduler idle-loop limits (3.2.0)

Use `--only-idle` with `--num-runs` to count only idle iterations toward the exit limit, so the scheduler can first process triggered DAGs and queued tasks.

```bash
airflow scheduler --num-runs 1 --only-idle
```

### External component health checks (release-notes-part-005)

The 2.6.1 release notes specify `airflow jobs check` as the external health-check interface for the scheduler and other job-based components. Migrate probes that import ORM classes such as `SchedulerJob` to that command.

### Job checks with `--limit 0` (2026-09-apache-airflow-release-notes)

Use `airflow jobs check --allow-multiple --limit 0` to run a job check with that limit and allow multiple matches.

## Triggerer operations

### Trigger routing by task queue (3.2.0)

Start triggerers with `--queues` to route triggers to specific hosts according to their tasks’ queues. In triggerer HA deployments, `max_trigger_to_select_per_loop` controls how many triggers are selected per loop.

### Triggerer subprocess watchdog (release-notes-part-002)

In 3.2.2, `[triggerer] runner_health_check_threshold` defaults to 30 seconds. When the trigger runner goes silent for longer than that, the parent stops heartbeating so the scheduler can reassign triggers. Set the value to `0` to disable the watchdog.

### Shared-stream trigger restart grace period (3.3.0)

Tune `[triggerer] shared_stream_cohort_grace_period` to reduce missed shared-stream events during triggerer restarts.

## Configuration and secrets

### Task SDK configuration file (release-notes-part-002)

From 3.2.1, the Task SDK reads the configuration file selected by `AIRFLOW_CONFIG`. Component environments that set this variable now also affect the SDK.

### Programmatic configuration keys (release-notes-part-005)

In 2.7.1, `conf.set()` lowercases section and key names just as `conf.get()` does. `conf.get()` now requires both names to be strings, so use `conf.get("section", "123")` for a numeric-looking key.

### Individual secrets backend arguments (3.2.0)

Set `AIRFLOW__SECRETS__BACKEND_KWARG__<KEY>` to configure one secrets backend keyword argument through the environment.

### Masking sensitive team configuration (3.3.1)

The config API, `airflow config list`, and `AirflowConfigParser.as_dict(display_sensitive=False)` return `< hidden >` for sensitive team overrides set via `[<team>=<section>]` or `AIRFLOW__<TEAM>___<SECTION>__<KEY>`. Team-scoped `_cmd` and `_secret` entries are masked in place without resolving them, and Python callers that need raw values can pass `display_sensitive=True`.

### Team-scoped environment secrets (release-notes-part-001)

A team-namespaced environment secret resolves only for its own team.

### Proxy settings are masked by default (release-notes-part-003)

Airflow 3.1.6 adds `proxy` and `proxies` to the secret masker's default sensitive fields. Connection extras with those keys are treated as sensitive without adding custom masking keywords.

### Secret masking in logs (release-notes-part-001)

Secret masking covers sensitive Variables stored as JSON lists and sensitive values nested in lists, tuples, or sets in logs. Bulk Variable and Connection updates also mask secrets in the audit log.

### Connection and Variable lookup in API extensions (3.1.0)

In 3.1.3, hooks used by API server plugins, middleware, and log handlers can resolve Connections and Variables through the server's secrets backends, including the metadata store.

## Team isolation and administration

### Experimental multi-team deployments (3.2.0)

A single deployment can isolate DAGs, Connections, Variables, pools, and executors by team. Multi-team support is experimental in 3.2.0.

### Team-scoped execution and administration (3.3.0)

Use `--team-name` on pool commands and when starting a triggerer for a specific team, and use `airflow teams sync` to synchronize team definitions. In multi-team mode the scheduler enforces pool ownership, trigger assignment and the XCom Execution API are team-scoped, and task context includes `team_name`.

### Team access to assets (3.3.0)

Use `Asset(access_control=...)` with `AssetAccessControl` to configure which teams can access an asset, using `consumer_teams` for consumers and `allow_global` for global access. REST clients can also filter assets by consumer team.

### Team names during migration (2026-11-apache-airflow-release-notes)

`airflow teams create` and `airflow teams sync` now require 3–50 lowercase letters, digits, hyphens, or underscores, with no consecutive underscores. `airflow db migrate` lowercases existing names and stops if they collide, while already stored names with consecutive underscores keep working but must be renamed for `airflow teams sync` to succeed.

### Multi-team administration (2026-11-apache-airflow-release-notes)

Use `airflow teams sync --dry-run` to preview a sync, `airflow teams inspect` to show resources, and `airflow teams verify` to validate configuration. Airflow creates and assigns default pools for teams.

## Task, scheduler, and server logs

### Structured task and hook logging (3.1.0)

Operators and hooks can attach searchable key-value fields through the `structlog` logger exposed as `self.log`.

```python
self.log.info("Registered adapter", name=item.name)
```

### Structured API server logs (3.2.0)

Set `[logging] json_logs = True` to emit newline-delimited JSON for Gunicorn or Uvicorn output, including access logs, warnings, and unhandled exceptions. Celery worker output has incomplete JSON logging support in this release.

### Scheduler log format (release-notes-part-001)

Custom scheduler log formats can omit process and thread fields.

### Remote log handler discovery (3.3.0)

Airflow checks the custom `[logging] logging_config_class` for `REMOTE_TASK_LOG` and `DEFAULT_REMOTE_CONN_ID` first, then uses the scheme of `[logging] remote_base_log_folder` to select a provider's `RemoteLogIO`, then falls back to `airflow_local_settings.py`. Implement a no-argument `from_config()` classmethod that reads `airflow.providers.common.compat.sdk.conf` for provider handlers. Direct calls to `airflow.logging_config.load_logging_config()` are deprecated, and handler resolution now happens on first use.

### Elasticsearch remote logging (3.1.0)

Use `apache-airflow-providers-elasticsearch>=6.5.0` with Airflow 3.1.8 for Elasticsearch remote logging compatibility.

### Write task logs to OpenSearch (release-notes-part-002)

In 3.2.1, use `write_to_os` in the OpenSearch logging setup to write task logs into OpenSearch. The release also restores the OpenSearch integration in `airflow_local_settings.py`.

### Stackdriver task logging compatibility (release-notes-part-004)

On Airflow 2.9.1, Stackdriver logging requires `apache-airflow-providers-google>=10.17.0`. Airflow passes `gcp_log_name` to `StackdriverTaskHandler`, which older provider releases cannot accept.

### Historical task log filenames (release-notes-part-004)

Airflow 2.11.1 disables historical filename templates by default. To keep retrieval disabled, rename older log files to match the active template. To re-enable retrieval, set `[core] use_historical_filename_templates = True` in 2.11.1 or `[logging] use_historical_filename_templates = True` in 2.11.2. Airflow 3 supports historical templates and removes both options.

### New task log permissions (release-notes-part-005)

From 2.6.0, new file task handler logs and directories are writable by their owner and group. Set `[logging] file_task_handler_new_file_permissions` and `file_task_handler_new_folder_permissions` for deployments that need different modes.

### Scheduler-served logs with multiple executors (2026-09-apache-airflow-release-notes)

With multiple executors configured, the scheduler serves local task logs if any executor is `LocalExecutor`.

## Metrics and tracing

### Timing metric units (release-notes-part-004)

Airflow 2.9.3 switches `scheduled_duration` and `queued_duration` from seconds to milliseconds. In 2.11, set `[metrics] timer_unit_consistency = True` to emit all timers in milliseconds across backends and adjust queries and thresholds that expect seconds. Airflow 3.0 always emits timers in milliseconds and removes the setting.

### OpenTelemetry timers and head sampling (3.3.0)

Update OpenTelemetry queries to read timer and timing metrics as histograms. Custom head samplers can make decisions using `dag_id`, `run_id`, and `run_type`.

### OpenTelemetry imports (release-notes-part-002)

Airflow 3.2.0 removes the legacy wrappers in `airflow.traces` and adds the OpenTelemetry import shim `airflow.sdk.observability.trace`.

### Task and DAG run telemetry (3.3.1)

Use the `task.execute` OpenTelemetry span to trace task execution. The `dagrun.duration.failed` metric now includes a `run_type` tag.

### DAG-processing age metric tags (3.3.0)

Use `dag_processing.last_run.seconds_ago` with `file_path`, `bundle_name`, and `file_name` tags. Set `[metrics] legacy_names_on` to `False` to stop emitting `dag_processing.last_run.seconds_ago.{dag_file}`.

### Deprecated DAG parsing metric (release-notes-part-006)

The `dag_file_processor_timeouts` metric is deprecated.

### Metric allowlist and blocklist settings (release-notes-part-005)

In 2.6.0, replace `[metrics] statsd_allow_list` and `statsd_block_list` with `metrics_allow_list` and `metrics_block_list`.

### Removed scheduler gauge (release-notes-part-005)

Airflow 2.6.0 removes `scheduler.tasks.running`. Update dashboards and alerts that query that gauge.

### Usage telemetry opt-out (release-notes-part-004)

Disable the usage telemetry introduced in 2.10.0 with `[usage_data_collection] enabled = False` or `SCARF_ANALYTICS=false`.

## Email delivery and SMTP configuration

### SMTP helper imports (2026-11-apache-airflow-release-notes)

Import email helpers from `airflow.providers.smtp.utils.emailer` and update mocks to patch that module, with `apache-airflow-providers-smtp>=3.2.0`. Keep `[email] email_backend = airflow.utils.email.send_email_smtp` for Connection-based task mail, because the provider path as an email backend uses `[smtp]` settings.

### SMTP helpers in standalone scripts (2026-11-apache-airflow-release-notes)

When calling SMTP helpers outside Airflow processes, expose the SMTP Connection through an environment variable or secrets backend. Configure the helpers via `airflow.cfg` or environment variables, since runtime calls to `airflow.configuration.conf.set()` do not reach the Task SDK configuration they read.

### SMTP STARTTLS certificate validation (release-notes-part-002)

Airflow 3.2.2 makes `airflow.utils.email.send_email` validate the SMTP server certificate against the system trust store for STARTTLS. The default `[email] ssl_context = default` applies to both STARTTLS and SMTP-over-SSL. Set `[email] ssl_context = none` only if a deployment intentionally needs to preserve the previous behavior for an untrusted certificate.

### Email notifications run in the DAG processor (3.1.0)

Configure the email backend and any credentials it needs on the DAG processor, which takes over email notifications from the scheduler.

### Custom task alert email backend (3.3.1)

Task alerts from `email_on_failure` and `email_on_retry` use the configured `[email] email_backend`. An unimportable backend now raises an error.

## Plugins, operator links, and listeners

### Web plugin compatibility (3.0-upgrade)

Use the FAB provider compatibility layer for plugins registering `appbuilder_views`, `appbuilder_menu_items`, or `flask_blueprints`. To migrate a plugin to the Airflow 3 interface, use `external_views`, `fastapi_apps`, or `fastapi_root_middlewares` as appropriate.

### React and iframe plugins (3.1.0)

Experimental React Apps can extend Airflow navigation and dashboards, with subpages supported from 3.1.1. Register iframe integrations through `iframe_views` and organize external views under `admin`, `browse`, `docs`, or `user`.

### Plugin scope and row actions (2026-11-apache-airflow-release-notes)

Plugins can declare `team_name`, scope views to DAGs, tasks, or assets, and add actions to DAG, run, and task-instance rows. React plugin views receive the relevant DAG, run, task instance, or asset object.

### Top-level plugin navigation (release-notes-part-002)

In 3.3.0, plugin navigation items can set `nav_top_level=True` to appear at the top level.

### Plugin route and name validation (3.3.0)

Avoid `/auth` and `/pluginsv2` as plugin URL prefixes because Airflow reserves them. Duplicate plugin names are now reported as import errors.

### Authentication for plugin FastAPI apps (2026-09-apache-airflow-release-notes)

FastAPI apps registered by plugins must enforce authentication and authorization on the routes they want to protect.

### Extra operator links are stored in XCom (3.0.0)

Return the complete URL from `get_link(self, operator, *, ti_key)` and assign an `xcom_key` to the link. Airflow stores that URL in XCom, which the UI reads when displaying task details.

```python
from airflow.sdk import BaseOperatorLink

class RunbookLink(BaseOperatorLink):
    name = "Runbook"
    xcom_key = "runbook"

    def get_link(self, operator, *, ti_key):
        return "https://example.com/runbooks/workflow"
```

### Link schemes and trigger response fields (3.3.0)

Owner links and extra links must use HTTP, HTTPS, mailto, or a relative URL. Trigger responses in the REST API no longer include trigger kwargs.

### DAG run listener hooks (release-notes-part-006)

Listener plugins can react to DAG run state changes, so a plugin can respond to the outcome of a whole run.

### Skipped task instance listener (3.1.0)

In 3.1.8, listener plugins can implement `on_task_instance_skipped` to respond when a task instance is skipped.

### DAG run and task state listeners (3.3.1)

DAG-run state-change events include `dag` and `note`, and task-instance state-change listeners receive the task's note. Setting a DAG run's state manually also calls listeners for a running task instance.

## Connection forms and webserver compatibility

### Custom connection form fields (release-notes-part-006)

Provider connection form behavior can refer to extra fields by their bare names. The `extra__conn_type__` prefix is optional for UI behavior declarations.

### Provider connection-form hook deprecations (3.2.0)

`get_connection_form_widgets` and `get_ui_field_behaviour` are deprecated on hooks.

### Password fields in `FlexibleForm` (2026-09-apache-airflow-release-notes)

`FlexibleForm` supports a password field type for password inputs.

### Webserver cache hash for FIPS (release-notes-part-005)

In 2.6.0 on Python 3.9 or later, set `[webserver] caching_hash_method` to select the Flask cache's hash algorithm for a FIPS deployment.

### Early gevent monkey patching (release-notes-part-005)

Starting in 2.5.1, set `_AIRFLOW_PATCH_GEVENT=1` in the gevent webserver environment to apply monkey patching early in startup.

## Database cleanup and archives

### Database cleanup selectors (2026-11-apache-airflow-release-notes)

`airflow db clean` supports filtering by asset ID and accepts schema-qualified table names in `--tables`.

### Scope database cleanup to particular DAGs (release-notes-part-002)

Airflow 3.2.0 adds DAG inclusion and exclusion arguments to `airflow db clean`. Use `airflow db clean --help` to see the selectors before cleaning a subset of DAGs.

### Callback cleanup (2026-09-apache-airflow-release-notes)

`airflow db clean` now purges eligible entries from the `callback` table.

### Database cleanup archives (release-notes-part-005)

In 2.6.0, use `airflow db export-archived` in place of `airflow db export-cleaned` to export archived rows to CSV. Pass `--yes` for unattended export or use `airflow db drop-archived` to discard archive tables.
