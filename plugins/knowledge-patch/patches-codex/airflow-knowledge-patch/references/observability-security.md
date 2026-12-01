# Observability and security

## Authentication, authorization, and API credentials

### FAB authentication and SSO

*(3.0-upgrade)*

Airflow 3 defaults to Simple Auth, so install the FAB provider and set `auth_manager` to `airflow.providers.fab.auth_manager.fab_auth_manager.FabAuthManager` to keep FAB. In a custom `webserver_config.py`, use `FabAirflowSecurityManagerOverride` from `airflow.providers.fab.auth_manager.security_manager.override` in place of `AirflowSecurityManager`, and update external OAuth callback paths such as `/oauth-authorized/google` to `/auth/oauth-authorized/google`.

### Custom auth manager base class

*(3.0-upgrade)*

Implement custom auth managers against the public `airflow.api_fastapi.auth.managers.base_auth_manager.BaseAuthManager` interface.

### Compatibility of auth manager subclasses

*(public-interface)*

Subclasses of concrete auth managers such as `FabAuthManager` can break when Airflow changes those implementations.

### Custom auth manager methods

*(release-notes-part-004)*

In 2.9.0, rename `BaseAuthManager.get_permitted_menu_items()` overrides to `filter_permitted_menu_items()`. Implement `is_authorized_custom_view()` in concrete managers because it became abstract.

### Backfill authorization uses DAG-run permissions

*(3.1.0)*

In 3.1.8, grant `DagAccessEntity.Run` to users who need to perform backfills. Remove `is_authorized_backfill` from custom auth managers because Airflow now checks DAG-run access for those operations.

### DAG listing permissions

*(release-notes-part-002)*

From 3.2.1, reading `GET /dags` also requires read access to DAG runs (`DagAccessEntity.RUN`), HITL details (`DagAccessEntity.HITL_DETAIL`), and task instances (`DagAccessEntity.TASK_INSTANCE`). Update custom roles that need to keep access to the listing.

### Backfill lookup and mutation responses

*(2026-09-apache-airflow-release-notes)*

`GET /backfills/{backfill_id}` and the ID-based pause, unpause, and cancel routes authorize against the DAG of the backfill named in the path. An unknown ID or a backfill on a DAG the caller cannot read returns HTTP 404 with `Backfill not found`. A caller with DAG read access still gets HTTP 403 for a write they lack permission to make.

### Team permissions on bulk resource changes

*(release-notes-part-002)*

In 3.3.0, bulk API changes to Connections, Variables, and pools require permission on the destination team. Check that the caller can write to the target team when moving resources across teams.

### Permissions for bulk writes to existing resources

*(release-notes-part-003)*

Airflow 3.1.1 accounts for `action_on_existence` when checking bulk API permissions. A caller that overwrites existing Connections, Variables, or pools needs permission to update those resources.

### Explicit API credentials take precedence

*(2026-09-apache-airflow-release-notes)*

Core API authentication checks bearer tokens, OAuth2 tokens, and the `_token` session cookie in that order. An invalid or expired explicit credential causes HTTP 401 or 403 even when the session cookie is valid.

### Logout credential revocation

*(2026-09-apache-airflow-release-notes)*

The logout endpoint revokes every credential presented in the request, including an explicit token sent alongside a session cookie.

### FAB logout requests

*(release-notes-part-004)*

Use `POST /logout` with a CSRF token in Airflow 2.10.0. Update custom logout links or auth views that previously sent a GET request.

### API requests in Simple Auth Manager's all-admin mode

*(release-notes-part-003)*

From 3.0.1, Simple Auth Manager's all-admin mode accepts API requests without an `Authorization` header. Airflow 3.1.6 also makes `ApprovalOperator` work in this mode.

### Self-service API and CLI tokens

*(release-notes-part-002)*

Airflow 3.2.0 lets users generate JWTs from the UI for API and CLI access.

### Reparsing files without a registered DAG

*(2026-11-apache-airflow-release-notes)*

`PUT /parseDagFile/{file_token}` authorizes reparses of files without a registered DAG against `AccessView.REPARSE_ALL` and returns HTTP 403 when that view is denied. Simple Auth Manager grants it to `ADMIN`, and custom FAB roles need `All Reparses.can_read`.

## TLS, proxies, and secrets

### API transport security

*(3.3.0)*

The API client and server support mutual TLS and private certificate authorities. CORS exposes `allow_credentials` for credentialed requests, which require explicitly configured origins.

### Execution API trust roots

*(2026-11-apache-airflow-release-notes)*

With `[api] client_use_public_certs` enabled by default, the Task SDK trusts the worker OS certificate store and the CAs configured through `[api] ssl_ca_file` and `ssl_cert`. Install required public roots in the OS store and check private-CA server certificates for `serverAuth` on macOS and Windows.

### Trusted forwarding proxies under Gunicorn

*(2026-09-apache-airflow-release-notes)*

The Gunicorn API server honors `FORWARDED_ALLOW_IPS`. For example, set `FORWARDED_ALLOW_IPS=192.0.2.10` in the API server environment to trust forwarded headers from that proxy.

### SMTP STARTTLS certificate validation

*(release-notes-part-002)*

Airflow 3.2.2 makes `airflow.utils.email.send_email` validate the SMTP server certificate against the system trust store for STARTTLS. The default `[email] ssl_context = default` applies to both STARTTLS and SMTP-over-SSL. Set `[email] ssl_context = none` only if a deployment intentionally needs to preserve the previous behavior for an untrusted certificate.

### Individual secrets backend arguments

*(3.2.0)*

Set `AIRFLOW__SECRETS__BACKEND_KWARG__<KEY>` to configure one secrets backend keyword argument through the environment.

### Connection and Variable lookup in API extensions

*(3.1.0)*

In 3.1.3, hooks used by API server plugins, middleware, and log handlers can resolve Connections and Variables through the server's secrets backends, including the metadata store.

### Sensitive values in CLI listings

*(3.2.0)*

`airflow connections list` and `airflow variables list` hide sensitive values by default and accept `--show-values` and `--hide-sensitive`.

### Masking sensitive team configuration

*(3.3.1)*

The config API, `airflow config list`, and `AirflowConfigParser.as_dict(display_sensitive=False)` return `< hidden >` for sensitive team overrides set via `[<team>=<section>]` or `AIRFLOW__<TEAM>___<SECTION>__<KEY>`. Team-scoped `_cmd` and `_secret` entries are masked in place without resolving them, and Python callers that need raw values can pass `display_sensitive=True`.

### Proxy settings are masked by default

*(release-notes-part-003)*

Airflow 3.1.6 adds `proxy` and `proxies` to the secret masker's default sensitive fields. Connection extras with those keys are treated as sensitive without adding custom masking keywords.

### Secret masking in logs

*(release-notes-part-001)*

Secret masking covers sensitive Variables stored as JSON lists and sensitive values nested in lists, tuples, or sets in logs. Bulk Variable and Connection updates also mask secrets in the audit log.

## Audit logs and visibility

### Variables and Connections audit logging

*(release-notes-part-006)*

The web views for Variables and Connections now write audit-log entries.

### Audit log event names

*(release-notes-part-004)*

When filtering REST API actions in the audit log in 2.9.0, match the `event` prefix `api.` for external calls or `ui.` for actions from the Airflow UI.

### Audit log access

*(release-notes-part-004)*

From 2.8.2, default roles such as Viewer and Op lose access to audit logs in both the Browse menu and DAG run views. Admin retains access.

### Audit logs without a DAG

*(2026-11-apache-airflow-release-notes)*

Reading audit entries with no DAG now requires `AccessView.AUDIT_LOGS_ALL`, granted to Simple Auth Manager's `ADMIN` role and to FAB roles with `All Audit Logs.can_read`. `GET /eventLogs` filters these entries from results and totals for callers without the view, and direct reads of those entries return HTTP 403.

### Usage telemetry opt-out

*(release-notes-part-004)*

Disable the usage telemetry introduced in 2.10.0 with `[usage_data_collection] enabled = False` or `SCARF_ANALYTICS=false`.

## Logs, handlers, and retention

### Structured task and hook logging

*(3.1.0)*

Operators and hooks can attach searchable key-value fields through the `structlog` logger exposed as `self.log`.

```python
self.log.info("Registered adapter", name=item.name)
```

### Structured API server logs

*(3.2.0)*

Set `[logging] json_logs = True` to emit newline-delimited JSON for Gunicorn or Uvicorn output, including access logs, warnings, and unhandled exceptions. Celery worker output has incomplete JSON logging support in this release.

### API server access logging

*(3.1.0)*

Replace `[api] access_logfile` with `[api] log_config` and set it to the path of a logging configuration file compatible with `logging.config.fileConfig`.

### Remote log handler discovery

*(3.3.0)*

Airflow checks the custom `[logging] logging_config_class` for `REMOTE_TASK_LOG` and `DEFAULT_REMOTE_CONN_ID` first, then uses the scheme of `[logging] remote_base_log_folder` to select a provider's `RemoteLogIO`, then falls back to `airflow_local_settings.py`. Implement a no-argument `from_config()` classmethod that reads `airflow.providers.common.compat.sdk.conf` for provider handlers. Direct calls to `airflow.logging_config.load_logging_config()` are deprecated, and handler resolution now happens on first use.

### Write task logs to OpenSearch

*(release-notes-part-002)*

In 3.2.1, use `write_to_os` in the OpenSearch logging setup to write task logs into OpenSearch. The release also restores the OpenSearch integration in `airflow_local_settings.py`.

### Elasticsearch remote logging

*(3.1.0)*

Use `apache-airflow-providers-elasticsearch>=6.5.0` with Airflow 3.1.8 for Elasticsearch remote logging compatibility.

### Stackdriver task logging compatibility

*(release-notes-part-004)*

On Airflow 2.9.1, Stackdriver logging requires `apache-airflow-providers-google>=10.17.0`. Airflow passes `gcp_log_name` to `StackdriverTaskHandler`, which older provider releases cannot accept.

### Scheduler log format

*(release-notes-part-001)*

Custom scheduler log formats can omit process and thread fields.

### Scheduler-served logs with multiple executors

*(2026-09-apache-airflow-release-notes)*

With multiple executors configured, the scheduler serves local task logs if any executor is `LocalExecutor`.

### New task log permissions

*(release-notes-part-005)*

From 2.6.0, new file task handler logs and directories are writable by their owner and group. Set `[logging] file_task_handler_new_file_permissions` and `file_task_handler_new_folder_permissions` for deployments that need different modes.

### Historical task log filenames

*(release-notes-part-004)*

Airflow 2.11.1 disables historical filename templates by default. To keep retrieval disabled, rename older log files to match the active template. To re-enable retrieval, set `[core] use_historical_filename_templates = True` in 2.11.1 or `[logging] use_historical_filename_templates = True` in 2.11.2. Airflow 3 supports historical templates and removes both options.

### Webserver cache hash for FIPS

*(release-notes-part-005)*

In 2.6.0 on Python 3.9 or later, set `[webserver] caching_hash_method` to select the Flask cache's hash algorithm for a FIPS deployment.

## Metrics and traces

### OpenTelemetry timers and head sampling

*(3.3.0)*

Update OpenTelemetry queries to read timer and timing metrics as histograms. Custom head samplers can make decisions using `dag_id`, `run_id`, and `run_type`.

### DAG-processing age metric tags

*(3.3.0)*

Use `dag_processing.last_run.seconds_ago` with `file_path`, `bundle_name`, and `file_name` tags. Set `[metrics] legacy_names_on` to `False` to stop emitting `dag_processing.last_run.seconds_ago.{dag_file}`.

### Task and DAG run telemetry

*(3.3.1)*

Use the `task.execute` OpenTelemetry span to trace task execution. The `dagrun.duration.failed` metric now includes a `run_type` tag.

### OpenTelemetry imports

*(release-notes-part-002)*

Airflow 3.2.0 removes the legacy wrappers in `airflow.traces` and adds the OpenTelemetry import shim `airflow.sdk.observability.trace`.

### Timing metric units

*(release-notes-part-004)*

Airflow 2.9.3 switches `scheduled_duration` and `queued_duration` from seconds to milliseconds. In 2.11, set `[metrics] timer_unit_consistency = True` to emit all timers in milliseconds across backends and adjust queries and thresholds that expect seconds. Airflow 3.0 always emits timers in milliseconds and removes the setting.

### Metric allowlist and blocklist settings

*(release-notes-part-005)*

In 2.6.0, replace `[metrics] statsd_allow_list` and `statsd_block_list` with `metrics_allow_list` and `metrics_block_list`.

### Removed scheduler gauge

*(release-notes-part-005)*

Airflow 2.6.0 removes `scheduler.tasks.running`. Update dashboards and alerts that query that gauge.

### Deprecated DAG parsing metric

*(release-notes-part-006)*

The `dag_file_processor_timeouts` metric is deprecated.
