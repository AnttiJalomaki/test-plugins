# APIs, CLI, and UI

## REST clients and request formats

### Metadata REST API and client

*(3.0-upgrade)*

Migrate callers of `/api/v1` to `/api/v2`. For metadata operations outside the task context, install `apache-airflow-client` to call the REST API from Python and obtain an access token from `/auth/token`.

### REST request validation

*(3.0.0)*

REST API v2 reports invalid inputs with HTTP 422. Update callers that handle validation failures as HTTP 400 or send `execution_date` in place of `logical_date`.

### RFC 3339 date-time inputs

*(release-notes-part-005)*

From 2.5.2, send RFC 3339 date-time API parameters and URL-encode `+` in query-string offsets as `%2B`, as in `2023-03-15T12:00:00%2B01:00`. DAG Params still accept looser ISO 8601 date-time strings with a deprecation warning.

### Cursor pagination for run and task lists

*(release-notes-part-002)*

The DAG run and task instance listing endpoints support cursor-based pagination starting in 3.2.2.

### Task-instance REST API

*(release-notes-part-006)*

The REST API supports task-instance updates and includes triggerer information in task-instance responses.

### Batch task-instance filters

*(release-notes-part-005)*

From 2.7.0, the batch task-instance REST endpoint accepts `dag_run_ids` and `task_ids` selectors.

### REST search filters

*(3.2.0)*

API search parameters support OR expressions. DAG queries can filter by timetable type, and task instance search accepts `operator_name_pattern`, `pool_pattern`, and `queue_pattern`.

### Bulk REST selectors and partial updates

*(3.2.0)*

Bulk task-instance requests accept wildcards in `dag_id` and `dag_run_id`. Bulk PATCH requests support `update_mask` to select the fields to change, and mask entries must identify valid model fields.

### Prefix search on list endpoints

*(release-notes-part-002)*

In 3.2.2, the UI's search-as-you-type filters use `*_prefix_pattern` query parameters. Turn on **Match anywhere** for an individual search field or filter pill to search by substring. Existing REST clients can keep using `*_pattern` for substring matches.

### REST filters for DAGs, runs, and task groups

*(release-notes-part-003)*

In Airflow 3.1.0, use `GET /api/v2/dags?has_import_errors=true` to find DAGs with import errors and `dag_version` on the DAG-run listing to narrow runs by version. From 3.1.6, task-instance queries can filter by task group ID.

### DAG run partition date filters

*(3.3.1)*

The DAG run API supports filtering runs by partition date.

### Bundle version on DAG runs

*(release-notes-part-003)*

From 3.0.1, a DAG run's API response includes `bundle_version`. Use it to identify the bundle revision associated with that run.

### Task-instance summaries stream by run

*(3.2.0)*

Use `GET /ui/grid/ti_summaries/{dag_id}?run_ids=...` for one or more run IDs. It returns `application/x-ndjson`, with one `GridTISummaries` JSON object per run. The old `/ui/grid/ti_summaries/{dag_id}/{run_id}` route has been removed.

### Rendered fields for stale task instances

*(3.3.1)*

Treat HTTP 410 as a stale task instance when setting its rendered fields through the API.

### DAG run ID validation

*(release-notes-part-005)*

From 2.6.3, custom run IDs must match the default `^[A-Za-z0-9_.~:+-]+$` pattern. Set `[scheduler] allowed_run_id_pattern` if external triggers need a different naming convention.

## Backfills, reruns, and clearing tasks

### Scheduler-managed backfills

*(3.0.0)*

Create and monitor backfills in the UI or through the REST API. The scheduler now runs them as regular DAG runs. As of 3.0.2, the UI enables backfill only for DAGs with a defined schedule.

### Backfill without task retries

*(release-notes-part-006)*

Use `--disable-retry` with `airflow dags backfill` to suppress task retries for that backfill.

### Backfills use the latest DAG version by default

*(3.1.0)*

Starting with 3.1.6, `run_on_latest_version` defaults to `True`. Set it explicitly to `False` when a backfill needs to retain the earlier version.

### Backfill configuration on existing runs

*(release-notes-part-002)*

In 3.2.2, backfill parameters override an existing DAG run's configuration, and backfill dry runs validate the supplied configuration.

### Backfill API responses

*(3.3.1)*

Creating a backfill for an empty window returns HTTP 422. If SQLite is locked during backfill creation, the API returns HTTP 503.

### Clear a DAG with newer bundle code

*(3.0.0)*

In 3.0.2, clearing tasks for a rerun can select the latest DAG bundle version. Use this when the rerun needs code changes made after the original run.

### DAG bundle version selection for reruns

*(3.3.0)*

Airflow checks an explicit request parameter or CLI flag first, then the DAG's `rerun_with_latest_version`, then `[core] rerun_with_latest_version`. With all three unset, clear and rerun use the original bundle version, and backfill keeps its existing default. This resolution also applies to reruns via `TriggerDagRunOperator`.

### Rerun version selection for non-versioned bundles

*(release-notes-part-001)*

The UI hides the run-on-latest-version option for DAG bundles without versioning.

### Clear only new task instances

*(3.2.0)*

Pass `only_new=True` to DAG clear to select only newly added task instances.

### Clear specific mapped task instances

*(release-notes-part-003)*

From 3.1.1, the REST API accepts map indexes when clearing task instances, so a failed mapped instance can be cleared on its own.

### Preserve finished tasks when clearing a DAG run

*(3.3.1)*

The API can clear a DAG run while preserving its finished task states.

### Bulk DAG-run and task administration

*(3.3.0)*

Bulk operations can clear, delete, or mark DAG runs as successful or failed through the REST API. In the UI, select multiple task instances to clear, delete, or mark them, and add a note when clearing DAG runs or task instances.

### Clear a TaskGroup

*(release-notes-part-006)*

Clear a TaskGroup in Grid view to clear its task instances together.

## Triggering and following DAG runs

### Stream a DAG run until completion

*(3.1.0)*

`GET /api/v2/dags/{dag_id}/dagRuns/{dag_run_id}/wait` streams newline-delimited JSON until the run finishes. Pass a task ID as `result` to include its XCom result.

```bash
curl -N -H 'Accept: application/x-ndjson' \
  'http://localhost:8080/api/v2/dags/ml_pipeline/dagRuns/manual_run/wait?result=inference_task'
```

### XCom permission for streamed DAG results

*(3.2.0)*

When requesting `result` on the DAG-run wait endpoint, the caller also needs permission to read the corresponding XCom.

### Drain a DAG before pausing

*(2026-11-apache-airflow-release-notes)*

Set `scheduling_state` to `draining` to stop new scheduled and asset-triggered runs, keep explicit triggers available, and automatically pause the DAG when outstanding runs finish. For manual triggers, backfills, and asset materialization on paused DAGs, send `"drain_dag": true` in the REST body or select **Drain** in the UI, and resume any paused backfills whose unfinished runs prevent draining from completing.

## CLI migration, reports, and local testing

### CLI migrations

*(3.0.0)*

Use `airflowctl` for remote operations such as triggering DAGs and managing Connections. Replace `--ignore-depends-on-past` with `--depends-on-past ignore`, pass the DAG ID positionally to `airflow dags list-runs`, and replace `airflow tasks list --tree` with `airflow dags show`. Use `airflow db migrate` to initialize or upgrade the database and `airflow connections create-default-connections` to populate default Connections.

### DAG selection in CLI scripts

*(3.0-upgrade)*

Airflow 3 replaces the `--subdir` (`-S`) option on DAG commands with DAG bundles.

### Structured CLI output

*(3.3.1)*

Airflow CLI commands invoked with `-o` send logs to stderr, so stdout can be parsed as structured output.

### DAG loading reports move to the CLI

*(3.1.0)*

Use `airflow dags report` in place of `/api/v2/dagReports`, which was removed by 3.1.3.

### Anonymized CLI reports

*(2026-11-apache-airflow-release-notes)*

`airflow info` removes `--file-io`, which implicitly anonymized reports. Use `airflow info --anonymize > airflow-info.txt` when collecting a report to share.

### Pool command flags

*(2026-11-apache-airflow-release-notes)*

Remove `--output` from scripts that run `airflow pools set` or `airflow pools delete`.

### Limit DAG run listings

*(2026-11-apache-airflow-release-notes)*

Use `airflow dags list-runs --limit` to cap the number of runs listed.

### Local DAG testing

*(release-notes-part-006)*

`airflow dags test` runs tasks with a local task runner for testing and debugging. Use `airflow dags backfill` when you need a backfill job.

### Testing DAG files and deferred tasks

*(release-notes-part-003)*

Airflow 3.0.2 supports running `airflow dags test` from a local DAG file. The same release restores deferred task resumption in `dag.test()`.

### Local testing of human-in-the-loop tasks

*(release-notes-part-002)*

In 3.3.0, `airflow dags test` waits for input when a human-in-the-loop task is parked. Supply the required response to continue the test.

### Test mode in task code

*(2026-09-apache-airflow-release-notes)*

`airflow tasks test` exports `AIRFLOW_TEST_MODE` by default, including invocations that omit `--env-vars`.

### List local DAGs and import errors

*(release-notes-part-003)*

Airflow 3.0.2 restores local parsing for both listing commands.

```bash
airflow dags list --local
airflow dags list-import-errors --local
```

### Scheduler idle-loop limits

*(3.2.0)*

Use `--only-idle` with `--num-runs` to count only idle iterations toward the exit limit, so the scheduler can first process triggered DAGs and queued tasks.

```bash
airflow scheduler --num-runs 1 --only-idle
```

### External component health checks

*(release-notes-part-005)*

The 2.6.1 release notes specify `airflow jobs check` as the external health-check interface for the scheduler and other job-based components. Migrate probes that import ORM classes such as `SchedulerJob` to that command.

### Job checks with `--limit 0`

*(2026-09-apache-airflow-release-notes)*

Use `airflow jobs check --allow-multiple --limit 0` to run a job check with that limit and allow multiple matches.

## Connections, Variables, pools, and teams

### Single-Connection CLI lookup

*(3.2.0)*

Replace `airflow connections list --conn-id my_conn` with `airflow connections get my_conn`.

### Duplicate keys during CLI imports

*(3.2.0)*

Use `--action-on-existing-key` with `airflow pools import` or `airflow connections import` to choose how to handle a key that already exists.

### Partial pool updates

*(release-notes-part-003)*

From 3.1.5, a pool PATCH can omit `description`. To change capacity alone, send a body such as `{"slots": 20}`.

### Import Variables with JSON values

*(release-notes-part-003)*

From 3.0.1, a Variable import file can contain values such as `{"limits": {"attempts": 3}}`, with a JSON object as the Variable's value. Airflow 3.0.2 also supports JSON serialization of Variables created through the bulk API.

### Connection test availability

*(release-notes-part-005)*

Airflow 2.7.0 gates connection testing in the UI, API, and CLI through `[core] test_connection` (`AIRFLOW__CORE__TEST_CONNECTION`). `Disabled` is the default and leaves the UI button disabled, `Hidden` also hides the button, and `Enabled` permits testing.

### Connection test exit status

*(2026-09-apache-airflow-release-notes)*

`airflow connections test` exits with a nonzero status if the connection test fails.

### Async connection testing

*(3.3.0)*

Connection tests can run asynchronously on workers. A test that updates an existing connection requires edit permission on that connection.

### Permission to test a stored connection

*(2026-09-apache-airflow-release-notes)*

Testing an existing connection requires read permission on that connection.

### Connection tests with a host or port override

*(3.3.1)*

Connection tests skip stored credentials when the test overrides the host or port. Supply credentials for the test target if it requires them.

### Role permissions from the CLI

*(release-notes-part-006)*

The `airflow roles` command group supports adding and removing permissions on roles. Use `airflow roles --help` to find the permission subcommands.

### Multi-team administration

*(2026-11-apache-airflow-release-notes)*

Use `airflow teams sync --dry-run` to preview a sync, `airflow teams inspect` to show resources, and `airflow teams verify` to validate configuration. Airflow creates and assigns default pools for teams.

### Team names during migration

*(2026-11-apache-airflow-release-notes)*

`airflow teams create` and `airflow teams sync` now require 3–50 lowercase letters, digits, hyphens, or underscores, with no consecutive underscores. `airflow db migrate` lowercases existing names and stops if they collide, while already stored names with consecutive underscores keep working but must be renamed for `airflow teams sync` to succeed.

## Database cleanup and configuration lookup

### Scope database cleanup to particular DAGs

*(release-notes-part-002)*

Airflow 3.2.0 adds DAG inclusion and exclusion arguments to `airflow db clean`. Use `airflow db clean --help` to see the selectors before cleaning a subset of DAGs.

### Database cleanup selectors

*(2026-11-apache-airflow-release-notes)*

`airflow db clean` supports filtering by asset ID and accepts schema-qualified table names in `--tables`.

### Callback cleanup

*(2026-09-apache-airflow-release-notes)*

`airflow db clean` now purges eligible entries from the `callback` table.

### Database cleanup archives

*(release-notes-part-005)*

In 2.6.0, use `airflow db export-archived` in place of `airflow db export-cleaned` to export archived rows to CSV. Pass `--yes` for unattended export or use `airflow db drop-archived` to discard archive tables.

### Effective configuration endpoint

*(release-notes-part-005)*

In 2.6.0, the configurations view displays the running configuration and deprecates `/configuration?raw=true`. Use the stable REST API's `/config` endpoint for programmatic access.

## Views, forms, and execution details

### DAG run details in Grid

*(release-notes-part-006)*

Open Grid view to inspect a DAG run's details. The standalone DAG run details page has been removed.

### Notes on task instances and DAG runs

*(release-notes-part-006)*

Add notes to individual task instances and DAG runs to record context for a specific execution.

### DAG list filter for any run state

*(3.3.1)*

Use the Dags list's any-run state filter to find DAGs with a successful or failed run regardless of the latest run's state.

### Active runs in DAG details

*(release-notes-part-001)*

The active-run count in DAG details excludes queued runs.

### XCom editing in the UI

*(3.2.0)*

Add, edit, or delete XCom values directly in the Airflow UI.

### Human-in-the-loop approval history

*(3.2.0)*

The HITL detail view shows the history of approvals and rejections for a task.

### UI themes without tokens

*(release-notes-part-002)*

The `tokens` field is optional in 3.2.1. `AIRFLOW__API__THEME` can specify CSS overrides or an icon on their own, and setting it to `{}` restores the default theme.

### Asset relationships in the UI

*(2026-09-apache-airflow-release-notes)*

Use the Consuming Tasks, Aliases, and Watchers sections on the asset pages to inspect those relationships.

### Graph colors

*(2026-11-apache-airflow-release-notes)*

Operators and TaskGroups can set `ui_color` for the node fill and `ui_fgcolor` for the label in the graph view. Both accept CSS colors or theme tokens such as `blue.500` and `brand.solid`.

### Markdown in DAG parameter descriptions

*(release-notes-part-005)*

Airflow 2.8.0 disables raw HTML in DAG documentation and parameter descriptions by default through `[webserver] allow_raw_html_descriptions = False`. Move trigger form descriptions from `description_html` to `description_md` and replace any use of the deprecated `custom_html_form`.

### Trigger forms for DAGs without Params

*(release-notes-part-005)*

Airflow 2.7.0 skips the trigger form for DAGs that define no Params. Add DAG Params or enable `show_trigger_form_if_no_params` to keep entering `dag_run.conf` as JSON in the web UI.

### Webserver hostname visibility

*(release-notes-part-005)*

In 2.5.2, `[webserver] expose_hostname` defaults to `False`. Set it to `True` to expose the webserver hostname in the UI.
