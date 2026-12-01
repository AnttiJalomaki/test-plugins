# API, CLI, and UI

## Authentication and authorization

### FAB authentication and SSO (3.0-upgrade)

Airflow 3 defaults to Simple Auth, so install the FAB provider and set `auth_manager` to `airflow.providers.fab.auth_manager.fab_auth_manager.FabAuthManager` to keep FAB. In a custom `webserver_config.py`, use `FabAirflowSecurityManagerOverride` from `airflow.providers.fab.auth_manager.security_manager.override` in place of `AirflowSecurityManager`, and update external OAuth callback paths such as `/oauth-authorized/google` to `/auth/oauth-authorized/google`.

### Custom auth manager base class (3.0-upgrade)

Implement custom auth managers against the public `airflow.api_fastapi.auth.managers.base_auth_manager.BaseAuthManager` interface.

### Custom auth manager methods (release-notes-part-004)

In 2.9.0, rename `BaseAuthManager.get_permitted_menu_items()` overrides to `filter_permitted_menu_items()`. Implement `is_authorized_custom_view()` in concrete managers because it became abstract.

### Self-service API and CLI tokens (release-notes-part-002)

Airflow 3.2.0 lets users generate JWTs from the UI for API and CLI access.

### Explicit API credentials take precedence (2026-09-apache-airflow-release-notes)

Core API authentication checks bearer tokens, OAuth2 tokens, and the `_token` session cookie in that order. An invalid or expired explicit credential causes HTTP 401 or 403 even when the session cookie is valid.

### Logout credential revocation (2026-09-apache-airflow-release-notes)

The logout endpoint revokes every credential presented in the request, including an explicit token sent alongside a session cookie.

### FAB logout requests (release-notes-part-004)

Use `POST /logout` with a CSRF token in Airflow 2.10.0. Update custom logout links or auth views that previously sent a GET request.

### API requests in Simple Auth Manager's all-admin mode (release-notes-part-003)

From 3.0.1, Simple Auth Manager's all-admin mode accepts API requests without an `Authorization` header. Airflow 3.1.6 also makes `ApprovalOperator` work in this mode.

### DAG listing permissions (release-notes-part-002)

From 3.2.1, reading `GET /dags` also requires read access to DAG runs (`DagAccessEntity.RUN`), HITL details (`DagAccessEntity.HITL_DETAIL`), and task instances (`DagAccessEntity.TASK_INSTANCE`). Update custom roles that need to keep access to the listing.

### Backfill authorization uses DAG-run permissions (3.1.0)

In 3.1.8, grant `DagAccessEntity.Run` to users who need to perform backfills. Remove `is_authorized_backfill` from custom auth managers because Airflow now checks DAG-run access for those operations.

### Backfill lookup and mutation responses (2026-09-apache-airflow-release-notes)

`GET /backfills/{backfill_id}` and the ID-based pause, unpause, and cancel routes authorize against the DAG of the backfill named in the path. An unknown ID or a backfill on a DAG the caller cannot read returns HTTP 404 with `Backfill not found`. A caller with DAG read access still gets HTTP 403 for a write they lack permission to make.

### Asset event permissions (2026-09-apache-airflow-release-notes)

`/assets/events` returns events for DAGs the caller can read. Deleting queued asset events requires edit access to the DAG.

### Team permissions on bulk resource changes (release-notes-part-002)

In 3.3.0, bulk API changes to Connections, Variables, and pools require permission on the destination team. Check that the caller can write to the target team when moving resources across teams.

### Permissions for bulk writes to existing resources (release-notes-part-003)

Airflow 3.1.1 accounts for `action_on_existence` when checking bulk API permissions. A caller that overwrites existing Connections, Variables, or pools needs permission to update those resources.

### Audit log access (release-notes-part-004)

From 2.8.2, default roles such as Viewer and Op lose access to audit logs in both the Browse menu and DAG run views. Admin retains access.

### Audit logs without a DAG (2026-11-apache-airflow-release-notes)

Reading audit entries with no DAG now requires `AccessView.AUDIT_LOGS_ALL`, granted to Simple Auth Manager's `ADMIN` role and to FAB roles with `All Audit Logs.can_read`. `GET /eventLogs` filters these entries from results and totals for callers without the view, and direct reads of those entries return HTTP 403.

### Reparsing files without a registered DAG (2026-11-apache-airflow-release-notes)

`PUT /parseDagFile/{file_token}` authorizes reparses of files without a registered DAG against `AccessView.REPARSE_ALL` and returns HTTP 403 when that view is denied. Simple Auth Manager grants it to `ADMIN`, and custom FAB roles need `All Reparses.can_read`.

## Request validation, filtering, and pagination

### REST request validation (3.0.0)

REST API v2 reports invalid inputs with HTTP 422. Update callers that handle validation failures as HTTP 400 or send `execution_date` in place of `logical_date`.

### RFC 3339 date-time inputs (release-notes-part-005)

From 2.5.2, send RFC 3339 date-time API parameters and URL-encode `+` in query-string offsets as `%2B`, as in `2023-03-15T12:00:00%2B01:00`. DAG Params still accept looser ISO 8601 date-time strings with a deprecation warning.

### DAG run ID validation (release-notes-part-005)

From 2.6.3, custom run IDs must match the default `^[A-Za-z0-9_.~:+-]+$` pattern. Set `[scheduler] allowed_run_id_pattern` if external triggers need a different naming convention.

### Prefix search on list endpoints (release-notes-part-002)

In 3.2.2, the UI's search-as-you-type filters use `*_prefix_pattern` query parameters. Turn on **Match anywhere** for an individual search field or filter pill to search by substring. Existing REST clients can keep using `*_pattern` for substring matches.

### Cursor pagination for run and task lists (release-notes-part-002)

The DAG run and task instance listing endpoints support cursor-based pagination starting in 3.2.2.

### REST search filters (3.2.0)

API search parameters support OR expressions. DAG queries can filter by timetable type, and task instance search accepts `operator_name_pattern`, `pool_pattern`, and `queue_pattern`.

### REST filters for DAGs, runs, and task groups (release-notes-part-003)

In Airflow 3.1.0, use `GET /api/v2/dags?has_import_errors=true` to find DAGs with import errors and `dag_version` on the DAG-run listing to narrow runs by version. From 3.1.6, task-instance queries can filter by task group ID.

### DAG run partition date filters (3.3.1)

The DAG run API supports filtering runs by partition date.

### Bulk REST selectors and partial updates (3.2.0)

Bulk task-instance requests accept wildcards in `dag_id` and `dag_run_id`. Bulk PATCH requests support `update_mask` to select the fields to change, and mask entries must identify valid model fields.

### Batch task-instance filters (release-notes-part-005)

From 2.7.0, the batch task-instance REST endpoint accepts `dag_run_ids` and `task_ids` selectors.

## DAG runs, task instances, and results

### Task-instance REST API (release-notes-part-006)

The REST API supports task-instance updates and includes triggerer information in task-instance responses.

### Stream a DAG run until completion (3.1.0)

`GET /api/v2/dags/{dag_id}/dagRuns/{dag_run_id}/wait` streams newline-delimited JSON until the run finishes. Pass a task ID as `result` to include its XCom result.

```bash
curl -N -H 'Accept: application/x-ndjson' \
  'http://localhost:8080/api/v2/dags/ml_pipeline/dagRuns/manual_run/wait?result=inference_task'
```

### Declared DAG results (3.3.0)

Mark a TaskFlow task with `@result` to designate its return-value XCom as the DAG result. The DAG-run wait endpoint can return the declared result and orders mapped-task results by task ID and map index.

### XCom permission for streamed DAG results (3.2.0)

When requesting `result` on the DAG-run wait endpoint, the caller also needs permission to read the corresponding XCom.

### Task-instance summaries stream by run (3.2.0)

Use `GET /ui/grid/ti_summaries/{dag_id}?run_ids=...` for one or more run IDs. It returns `application/x-ndjson`, with one `GridTISummaries` JSON object per run. The old `/ui/grid/ti_summaries/{dag_id}/{run_id}` route has been removed.

### Bundle version on DAG runs (release-notes-part-003)

From 3.0.1, a DAG run's API response includes `bundle_version`. Use it to identify the bundle revision associated with that run.

### Backfill API responses (3.3.1)

Creating a backfill for an empty window returns HTTP 422. If SQLite is locked during backfill creation, the API returns HTTP 503.

### Rendered fields for stale task instances (3.3.1)

Treat HTTP 410 as a stale task instance when setting its rendered fields through the API.

### Filter task state queries by map index (release-notes-part-003)

Airflow 3.0.1 adds the `map_index` filter to `get_ti_count()` and `get_task_states()`. Airflow 3.1.1 restores access to both methods from callbacks.

### Bulk DAG-run and task administration (3.3.0)

Bulk operations can clear, delete, or mark DAG runs as successful or failed through the REST API. In the UI, select multiple task instances to clear, delete, or mark them, and add a note when clearing DAG runs or task instances.

### Clear specific mapped task instances (release-notes-part-003)

From 3.1.1, the REST API accepts map indexes when clearing task instances, so a failed mapped instance can be cleared on its own.

### Clear only new task instances (3.2.0)

Pass `only_new=True` to DAG clear to select only newly added task instances.

### Preserve finished tasks when clearing a DAG run (3.3.1)

The API can clear a DAG run while preserving its finished task states.

## Asset and state endpoints

### Asset API response field (3.1.0)

Update clients to read `scheduled_dags` in place of `consuming_dags`. The response lists the DAGs that use the asset in their `schedule` argument.

### Asset API filters (2026-11-apache-airflow-release-notes)

`GET /assets` supports exact matching on `uri`. Asset-event listings can filter on extra fields, `partition_key`, and `partition_key_regexp_pattern`.

### Execution API version for asset event partition keys (2026-09-apache-airflow-release-notes)

Use Execution API version `2026-06-30` or later to access `partition_key` on asset events.

### Asset materialization body (2026-11-apache-airflow-release-notes)

`POST /assets/{asset_id}/materialize` requires a JSON body and returns HTTP 422 when the body is omitted. Send `{}` to use the defaults.

### Task state PATCH requests (release-notes-part-002)

Airflow 3.3.0 adds a task state PATCH operation for updating existing entries. Task and asset state row size limits are configurable.

### Asset state lookup by name or URI (release-notes-part-002)

Airflow 3.3.0 adds by-name and by-URI asset state routes and supports `AssetUriRef`. The asset state accessor can also work with outlets.

## XCom and Variable API values

### REST API XCom deserialization (3.1.0)

Remove `enable_xcom_deserialize_support` from deployment configuration. The API displays custom XCom values without deserializing arbitrary Python objects.

### XCom deserialization in REST API v1 (release-notes-part-005)

In 2.7.0, the `xcomEntries` endpoint disables its `deserialize` query flag by default. REST clients can deserialize on the client side. `[api] enable_xcom_deserialize_support = True` restores the flag for legacy clients.

### Native values in REST XCom writes (release-notes-part-002)

In 3.2.2, XCom POST and PATCH store the submitted value directly. Send a native JSON value in the request, such as an object, without first JSON-encoding that value into a string.

### XCom response compatibility field (release-notes-part-002)

In 3.1.8, `XComResponse` exposes the `run_after` alias for compatibility with existing clients.

### Slashes in Variable and XCom keys (release-notes-part-003)

Airflow 3.0.2 restores support for keys such as `imports/orders` on the Variable API. Airflow 3.1.6 fixes XCom key handling for slashes and other special characters.

### Import Variables with JSON values (release-notes-part-003)

From 3.0.1, a Variable import file can contain values such as `{"limits": {"attempts": 3}}`, with a JSON object as the Variable's value. Airflow 3.0.2 also supports JSON serialization of Variables created through the bulk API.

## Connection testing and pools

### Connection test availability (release-notes-part-005)

Airflow 2.7.0 gates connection testing in the UI, API, and CLI through `[core] test_connection` (`AIRFLOW__CORE__TEST_CONNECTION`). `Disabled` is the default and leaves the UI button disabled, `Hidden` also hides the button, and `Enabled` permits testing.

### Async connection testing (3.3.0)

Connection tests can run asynchronously on workers. A test that updates an existing connection requires edit permission on that connection.

### Permission to test a stored connection (2026-09-apache-airflow-release-notes)

Testing an existing connection requires read permission on that connection.

### Connection tests with a host or port override (3.3.1)

Connection tests skip stored credentials when the test overrides the host or port. Supply credentials for the test target if it requires them.

### Connection test exit status (2026-09-apache-airflow-release-notes)

`airflow connections test` exits with a nonzero status if the connection test fails.

### Partial pool updates (release-notes-part-003)

From 3.1.5, a pool PATCH can omit `description`. To change capacity alone, send a body such as `{"slots": 20}`.

## CLI administration and reports

### Role permissions from the CLI (release-notes-part-006)

The `airflow roles` command group supports adding and removing permissions on roles. Use `airflow roles --help` to find the permission subcommands.

### Single-Connection CLI lookup (3.2.0)

Replace `airflow connections list --conn-id my_conn` with `airflow connections get my_conn`.

### Sensitive values in CLI listings (3.2.0)

`airflow connections list` and `airflow variables list` hide sensitive values by default and accept `--show-values` and `--hide-sensitive`.

### Duplicate keys during CLI imports (3.2.0)

Use `--action-on-existing-key` with `airflow pools import` or `airflow connections import` to choose how to handle a key that already exists.

### Structured CLI output (3.3.1)

Airflow CLI commands invoked with `-o` send logs to stderr, so stdout can be parsed as structured output.

### Anonymized CLI reports (2026-11-apache-airflow-release-notes)

`airflow info` removes `--file-io`, which implicitly anonymized reports. Use `airflow info --anonymize > airflow-info.txt` when collecting a report to share.

### Pool command flags (2026-11-apache-airflow-release-notes)

Remove `--output` from scripts that run `airflow pools set` or `airflow pools delete`.

### Limit DAG run listings (2026-11-apache-airflow-release-notes)

Use `airflow dags list-runs --limit` to cap the number of runs listed.

### DAG loading reports move to the CLI (3.1.0)

Use `airflow dags report` in place of `/api/v2/dagReports`, which was removed by 3.1.3.

### List local DAGs and import errors (release-notes-part-003)

Airflow 3.0.2 restores local parsing for both listing commands.

```bash
airflow dags list --local
airflow dags list-import-errors --local
```

### Effective configuration endpoint (release-notes-part-005)

In 2.6.0, the configurations view displays the running configuration and deprecates `/configuration?raw=true`. Use the stable REST API's `/config` endpoint for programmatic access.

## UI inspection, forms, and presentation

### Clear a TaskGroup (release-notes-part-006)

Clear a TaskGroup in Grid view to clear its task instances together.

### DAG run details in Grid (release-notes-part-006)

Open Grid view to inspect a DAG run's details. The standalone DAG run details page has been removed.

### Notes on task instances and DAG runs (release-notes-part-006)

Add notes to individual task instances and DAG runs to record context for a specific execution.

### Active runs in DAG details (release-notes-part-001)

The active-run count in DAG details excludes queued runs.

### DAG list filter for any run state (3.3.1)

Use the Dags list's any-run state filter to find DAGs with a successful or failed run regardless of the latest run's state.

### XCom editing in the UI (3.2.0)

Add, edit, or delete XCom values directly in the Airflow UI.

### Asset relationships in the UI (2026-09-apache-airflow-release-notes)

Use the Consuming Tasks, Aliases, and Watchers sections on the asset pages to inspect those relationships.

### Graph colors (2026-11-apache-airflow-release-notes)

Operators and TaskGroups can set `ui_color` for the node fill and `ui_fgcolor` for the label in the graph view. Both accept CSS colors or theme tokens such as `blue.500` and `brand.solid`.

### UI themes without tokens (release-notes-part-002)

The `tokens` field is optional in 3.2.1. `AIRFLOW__API__THEME` can specify CSS overrides or an icon on their own, and setting it to `{}` restores the default theme.

### Markdown in DAG parameter descriptions (release-notes-part-005)

Airflow 2.8.0 disables raw HTML in DAG documentation and parameter descriptions by default through `[webserver] allow_raw_html_descriptions = False`. Move trigger form descriptions from `description_html` to `description_md` and replace any use of the deprecated `custom_html_form`.

### Trigger forms for DAGs without Params (release-notes-part-005)

Airflow 2.7.0 skips the trigger form for DAGs that define no Params. Add DAG Params or enable `show_trigger_form_if_no_params` to keep entering `dag_run.conf` as JSON in the web UI.

### Webserver hostname visibility (release-notes-part-005)

In 2.5.2, `[webserver] expose_hostname` defaults to `False`. Set it to `True` to expose the webserver hostname in the UI.

### Variables and Connections audit logging (release-notes-part-006)

The web views for Variables and Connections now write audit-log entries.

### Audit log event names (release-notes-part-004)

When filtering REST API actions in the audit log in 2.9.0, match the `event` prefix `api.` for external calls or `ui.` for actions from the Airflow UI.
