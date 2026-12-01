# Dag and task authoring

## Scheduling, timetables, and logical dates

### Default DAG schedule

*(release-notes-part-004)*

Airflow 3.0 defaults an omitted schedule to `None`, so a DAG that relied on the old implicit `@once` needs `schedule="@once"` to run once automatically.

### Bare cron schedules change timetable

*(3.0-upgrade)*

Bare cron strings now use `CronTriggerTimetable`, which changes data intervals and can shift logical-date templates such as `ds` and `ts`. Set `create_cron_data_intervals=True` before upgrading to keep `CronDataIntervalTimetable` for those schedules, since switching back after Airflow 3 runs exist can skip one scheduled run due to a logical-date collision.

### Timedelta schedules and data intervals

*(release-notes-part-004)*

Airflow 2.11.0 defaults `schedule=timedelta(...)` to `DeltaDataIntervalTimetable`. Set the following in 2.11 to opt in to `DeltaTriggerTimetable`. Airflow 3.0 defaults the option to `False`, so set it to `True` if your timedelta schedules need the old data intervals.

```ini
[scheduler]
create_delta_data_intervals = False
```

### Cron trigger schedules after unpausing

*(release-notes-part-005)*

From 2.7.1, `CronTriggerTimetable` with `catchup=False` can still schedule the previous cron occurrence after a DAG is unpaused. Keep the DAG paused for the entire cron period to skip that run.

### Monthly and yearly data intervals without catchup

*(release-notes-part-001)*

In Airflow 3.3.1, monthly and yearly schedules that use data intervals keep their interval boundaries aligned when `catchup=False`.

### Past events and catchup

*(release-notes-part-005)*

In 2.8.1, a DAG using `EventsTimetable` with `catchup=False` skips past events when deciding which runs to schedule.

### Continuous schedules without a start date

*(3.2.0)*

A DAG with `schedule="@continuous"` can omit `start_date` and starts running as soon as it is unpaused.

### Custom timetable hooks

*(release-notes-part-003)*

Airflow 3.1.1 calls a custom timetable's `generate_run_id()` for manually triggered runs and restores enforcement of the timetable's `active_runs_limit`.

### Restrict allowed DAG run types

*(release-notes-part-002)*

Use `allowed_run_types` in Airflow 3.2.0 to restrict which run types a DAG accepts.

### Manual runs and logical dates

*(3.0-upgrade)*

Use `logical_date` for the date supplied on a manual run, including runs created by `TriggerDagRunOperator`. The trigger path and timetable determine `data_interval_start` and `data_interval_end`.

### Runs without a logical date

*(3.0.0)*

Asset-triggered runs and REST-triggered runs that omit `logical_date` can have no logical date or data interval. Read `dag_run.logical_date` (which can be `None`) and use `context.get("data_interval_start")` or `context.get("data_interval_end")` when the interval is optional. Airflow can create multiple runs with `logical_date=None`.

### Future logical dates are removed

*(3.0.0)*

Remove `[scheduler] allow_trigger_in_future` from configuration. To trigger a run immediately, supply `logical_date=None` instead of a future date.

### Removed task-context date keys

*(3.0-upgrade)*

Use `logical_date` in place of `execution_date` and migrate references to the removed keys `prev_execution_date`, `prev_execution_date_success`, `next_execution_date`, `prev_ds`, `next_ds`, `yesterday_ds`, and `tomorrow_ds`, including the `_nodash` variants of the four `*_ds` keys.

### Removed run metadata in task context

*(3.0.0)*

The `conf` context key and `dag_run.external_trigger` were removed. Use DAG params or DAG-run APIs for run configuration.

## Task context, parameters, and templating

### Task-context replacements for metadata queries

*(3.0-upgrade)*

Replace task-side ORM queries with methods such as `get_dr_count`, `get_dagrun_state`, or `get_task_states` on the runtime task instance. `airflow.sdk.types.DagRunProtocol` describes the run object available through the task context.

```python
from airflow.sdk import get_current_context, task

@task
def read_run_state():
    context = get_current_context()
    ti = context["ti"]
    return ti.get_dagrun_state(dag_id=ti.dag_id, run_id=context["dag_run"].run_id)
```

### Task instance identity in task code

*(public-interface)*

Read the five components of a task instance key from the runtime task instance in task context.

```python
from airflow.sdk import get_current_context, task

@task
def task_instance_identity():
    ti = get_current_context()["ti"]
    return (ti.dag_id, ti.task_id, ti.run_id, ti.try_number, ti.map_index)
```

### Task state, log URL, and callback exception

*(release-notes-part-003)*

Airflow 3.0.1 exposes `context["ti"].state` on the runtime task instance. Airflow 3.0.3 restores `context["ti"].log_url` in task code and `context.get("exception")` in task callbacks.

### Filter task state queries by map index

*(release-notes-part-003)*

Airflow 3.0.1 adds the `map_index` filter to `get_ti_count()` and `get_task_states()`. Airflow 3.1.1 restores access to both methods from callbacks.

### Triggering user's name in task context

*(3.1.0)*

From 3.1.2, tasks can read the triggering user's name with `get_current_context().get("triggering_user_name")`.

### Connection and Variable lookups in tasks

*(public-interface)*

Resolve a Connection with `airflow.sdk.Connection.get()` or the task context's `conn` accessor. Read a Variable's string value through the context's `var.value` accessor.

```python
from airflow.sdk import Connection, get_current_context

# Inside a task:
context = get_current_context()
warehouse = Connection.get("warehouse")
archive = context["conn"].get("archive")
region = context["var"].value.get("region")
```

### Construct a Task SDK Connection from a URI

*(release-notes-part-002)*

In 3.2.0, the Task SDK can construct a Connection from a URI. In 3.3.0, the URI constructor also correctly populates Connection extras.

### Prefix lookup for Variables

*(3.3.0)*

Use the Task SDK's `Variable.keys()` to discover Variable keys by prefix.

### Variable write and delete errors

*(release-notes-part-002)*

In 3.3.0, Task SDK calls to `Variable.set()` and `Variable.delete()` propagate failures. Handle the errors in task code if the operation is optional.

### Async task variables and state

*(2026-11-apache-airflow-release-notes)*

Async tasks can use asynchronous task-state accessors and the Variable methods `aget`, `aset`, `adelete`, and `akeys`.

### Task SDK task-group helpers

*(3.1.0)*

Remove imports of `get_task_group_children_getter` and `task_group_to_dict` from `airflow.sdk.definitions.taskgroup`. Both helpers are now internal to the server API.

### SDK imports for dependency labels

*(public-interface)*

Import `Label` and `EdgeModifier` from the Task SDK when adding labels or defining custom edge modifiers for task dependencies.

```python
from airflow.sdk import EdgeModifier, Label
```

### SDK import for DAG parsing context

*(public-interface)*

Import `get_parsing_context` from the Task SDK in dynamic DAG factories that inspect the current parsing context.

```python
from airflow.sdk import get_parsing_context
```

### Required TaskFlow context parameters

*(release-notes-part-005)*

From 2.8.0, a decorated task can declare an injected context parameter without a default, for example `def read_run_id(ti):` under `@task`.

### Defaults for TaskFlow context parameters

*(release-notes-part-004)*

Airflow 2.9.0 rejects a TaskFlow function at DAG parse time if a parameter named for a context key has a default other than `None`.

```python
from airflow.decorators import task

@task
def read_run_id(ti=None):
    return ti.run_id
```

### TaskFlow operator argument validation

*(release-notes-part-002)*

In 3.2.1, `@task` validates operator argument types when the function is decorated, so invalid options can fail during DAG parsing.

### Native template rendering per operator

*(3.2.0)*

Pass `render_template_as_native_obj=True` for native values or `False` for strings on an individual operator. The default `None` inherits the DAG setting.

### Skip template rendering for a literal

*(release-notes-part-002)*

From 3.1.8, import `literal` from `airflow.sdk` to protect a value from template rendering.

```python
from airflow.sdk import literal

command = literal("cat script.sh")
```

### Duration parameters

*(3.3.0)*

Pass `format="Duration"` when declaring a duration Param.

### Length limit for stored rendered fields

*(release-notes-part-004)*

Airflow 2.9.0 truncates rendered template fields before storing them if they exceed 4,096 characters. Set `[core] max_template_field_length` to change the limit.

### Rendered template field retention counts DAG runs

*(3.2.0)*

Rename `max_num_rendered_ti_fields_per_task` to `num_dag_runs_to_retain_rendered_fields`. Retention now uses the N most recent DAG runs, so tasks that run only in some of those runs can retain fewer records.

### Pendulum 3 and timestamp strings

*(release-notes-part-005)*

Airflow 2.8.1 targets Pendulum 3 while still supporting 2.1.2. Use `value.isoformat()` when DAG code requires a `T` separator, since Pendulum 3's default datetime string uses a space.

### Hive template macros

*(release-notes-part-005)*

Starting in 2.6.0, install the Apache Hive provider at a version newer than 5.1.0 to use `hive.max_partition` and `hive.closest_ds_partition` in templates.

## Mapping, TaskGroups, and loops

### Mapped TaskGroups

*(release-notes-part-006)*

A group defined with `@task_group` can be expanded over inputs, for example with `process.expand(value=[1, 2])`. Tasks inside the group run depth-first, so a downstream task can proceed as soon as its dependencies for the same input are ready. Nested task mapping inside a mapped group is disabled in this release.

### Mapped task count in the execution context

*(release-notes-part-006)*

Use `{{ expanded_ti_count }}` in a template to access the number of instances a mapped task expanded into.

### Joins in mapped task groups

*(release-notes-part-001)*

A task in a mapped task group using `trigger_rule="none_failed_min_one_success"` can run when its upstream states satisfy the rule. Airflow 3.3.1 fixes the erroneous skip in this case.

### Task loops

*(2026-11-apache-airflow-release-notes)*

Call `.loop()` on a decorated TaskGroup to repeat it a runtime-determined number of times, with each iteration able to use the previous result. A conditional loop with `until` and `max_iterations` runs its body at least once, and each retry keeps a separate attempt UUID so iteration data can be cleared selectively.

### Cyclic TaskGroup dependencies

*(2026-11-apache-airflow-release-notes)*

A path that leaves and reenters a TaskGroup now emits a parse-time `TaskGroupCycleDeprecationWarning`, even when the tasks themselves form an acyclic graph. To catch these DAGs in CI, load them into a `DagBag` with `-W error::airflow.sdk.exceptions.TaskGroupCycleDeprecationWarning` and assert that there are no import errors.

## Trigger rules, priority, and teardown

### Join after completion with at least one success

*(3.1.0)*

`ALL_DONE_MIN_ONE_SUCCESS` waits for upstream tasks to finish and requires at least one success, allowing other upstream tasks to fail. A skipped upstream task still causes the downstream task to skip.

### Upstream failures with the all-skipped trigger rule

*(release-notes-part-005)*

In 2.7.3, a task using `all_skipped` is marked `skipped` if any upstream task is `upstream_failed`.

### Available pool slots cap task priority

*(3.0.0)*

The scheduler caps a task's effective `priority_weight` by the number of available slots in its pool.

### Priority weight bounds

*(release-notes-part-004)*

Airflow 2.10.4 clamps stored task-instance `priority_weight` values to the signed 32-bit range, from `-2147483648` to `2147483647`. Custom priority strategies should account for values outside this range collapsing to the corresponding bound.

### Teardown during early termination

*(3.0.0)*

Teardown tasks still run when a DAG run is terminated early. Remove any `TriggerRule.ALWAYS` override from teardown tasks so their setup dependencies can govern execution.

### DAG run state while teardown is pending

*(release-notes-part-004)*

In 2.10.5, manually marking a DAG run successful or failed can leave it in `running` while the scheduler executes its teardown tasks. A teardown whose setup was skipped is also skipped.

## Sensors, retries, and triggered DAGs

### ExternalTaskSensor fails on a matching task state

*(release-notes-part-006)*

With `failed_states` and a custom execution-date function, `ExternalTaskSensor` raises `AirflowException` as soon as any watched task reaches a configured failure state. Catch `AirflowException` to handle both this failure and `AirflowSensorTimeout`.

### Sensor backoff limit

*(release-notes-part-006)*

With `exponential_backoff=True`, set `max_wait` to cap the interval between sensor checks. The sensor's `timeout` still controls the overall wait.

### Numeric retry backoff

*(3.2.0)*

Set `retry_exponential_backoff=3.5` for a custom multiplier or `retry_exponential_backoff=0` for a fixed `retry_delay`. Python DAGs map `True` to `2.0` and `False` to `0.0`, while REST clients must send numbers.

### Maximum exponential retry delay

*(release-notes-part-005)*

Airflow 2.6.0 defaults the maximum exponential task retry delay to 86,400 seconds. Set `[core] max_task_retry_delay` to change this global limit.

### Pluggable task retries

*(3.3.0)*

Set a task's `retry_policy` to decide whether and when it retries, for example to retry only on selected exceptions. A failed child DAG run can now retry its waiting `TriggerDagRunOperator` task, and non-deferrable waits honor the task's retry policy.

### Retry policies can reschedule tasks

*(2026-11-apache-airflow-release-notes)*

A retry policy can reschedule a task without consuming a retry.

### Soft-fail timeouts for deferrable sensors

*(release-notes-part-002)*

In 3.1.8, a deferrable sensor with `soft_fail=True` skips on timeout.

### Sensor argument validation errors

*(3.2.0)*

Catch `ValueError` in code that handles invalid sensor `poke_interval` or `timeout` arguments. These checks previously raised `AirflowException`.

### Task timeout exception handling

*(release-notes-part-004)*

In 2.8.2, `AirflowTaskTimeout` derives from `BaseException`, so it propagates through `except Exception` handlers. Use `finally` or a context manager for cleanup that must run on timeout.

### TriggerDagRunOperator configuration validation

*(release-notes-part-006)*

`TriggerDagRunOperator` validates `conf` when the task executes, so an invalid value is reported during task execution.

### Fail when the target DAG is paused

*(3.1.0)*

Set `fail_when_dag_is_paused=True` on `TriggerDagRunOperator` to fail the triggering task when its target DAG is paused.

### Scheduled start for triggered DAG runs

*(3.3.0)*

Set `run_after` on `TriggerDagRunOperator` to set the earliest time its triggered run can start.

### Triggering a DAG without waiting

*(release-notes-part-002)*

In 3.1.7, `TriggerDagRunOperator(wait_for_completion=False)` returns without deferring to wait for the triggered run.

### Task attempt numbers

*(release-notes-part-004)*

Airflow 2.10.0 assigns `try_number` when the scheduler schedules a new attempt. The value stays fixed through deferral, rescheduling, and completion. Direct calls to `ti.run()` or `airflow tasks run` leave it unchanged.

### Try identity during retry cooldown

*(2026-11-apache-airflow-release-notes)*

In `up_for_retry`, `try_number` and the task-instance UUID now identify the pending attempt. Read the failed attempt at `/api/v2/dags/{dag_id}/dagRuns/{dag_run_id}/taskInstances/{task_id}/tries/{try_number - 1}`.

## Human input, async tasks, and language SDKs

### Human-in-the-loop tasks and waiting states

*(3.1.0)*

Install `apache-airflow-providers-standard` to use `HITLOperator`, `ApprovalOperator`, or `HITLEntryOperator`. The task stays `deferred` while waiting for an authorized user to respond in Required Actions or through the API. In 3.1.6, auth managers gained `is_authorized_hitl_task()` to check approval permissions.

*(3.3.0)*

Check for `awaiting_input` when polling or filtering task instances waiting for a human response. The triggerer handles the wait.

### Async callables in PythonOperator

*(3.2.0)*

Pass an `async def` function directly as `PythonOperator(python_callable=...)`. The operator handles the event loop.

### Async task accessors

*(3.3.0)*

Async tasks can use async XCom accessors and await `BaseHook.aget_hook()` to resolve hooks.

### Task definitions implemented in other languages

*(3.2.0)*

Use `@task.stub` to declare a task in a DAG when the task implementation is in another language.

### Non-Python DAGs

*(2026-11-apache-airflow-release-notes)*

Experimental Task SDK importers let the DAG processor load complete DAGs from TypeScript, Go, and Java runtimes or native `.yaml` files. YAML DAGs declare a `$schema` marker and use explicit templating, and TypeScript SDK projects can build bundles with `airflow-ts-pack`.

## Deadline Alerts and custom references

### Deadline callbacks and execution environments

*(3.1.0)*

Experimental Deadline Alerts use a DAG run's queued time, logical date, or a fixed datetime as the reference and accept a positive or negative offset. In 3.1, configure the response as an `AsyncCallback` using an asynchronous notifier or custom callback.

*(3.2.0)*

`SyncCallback` runs through the executor and accepts an optional `executor` selection. A DAG can pass `deadline=[first_alert, second_alert]` and mix `SyncCallback` and `AsyncCallback` in the same list. Deadline Alerts are still experimental, and metadata-database Connections are unavailable to synchronous callbacks.

*(3.3.0)*

`SyncCallback` can now resolve Connections and Variables, and callbacks may be defined in the same module as the DAG. Use `callback_execution_timeout` to limit callback execution time.

### Deadline interval resolution

*(3.3.0)*

Deadline Alert intervals can be resolved dynamically from Variables, and `DeadlineReference.AVERAGE_RUNTIME` now uses only successful runs to calculate its reference time.

### Deadline Alert validation

*(2026-11-apache-airflow-release-notes)*

`DeadlineAlert` accepts exact `AsyncCallback` or `SyncCallback` instances at parse time. Numeric second counts are deprecated and booleans are rejected, so use `timedelta` or `VariableInterval`.

### Deadline callback arguments on workers

*(2026-11-apache-airflow-release-notes)*

Deadline callback kwargs are decoded where the callback runs, in the triggerer for `AsyncCallback` and on the worker for `SyncCallback`. Upgrade core and `apache-airflow-task-sdk` together on workers that run synchronous Deadline Alerts.

### Custom deadline references

*(release-notes-part-002)*

In 3.2.2, register custom `DeadlineReference` subclasses in an Airflow plugin's `deadline_references` list. Deserializing an unregistered reference raises `DeadlineReferenceNotRegistered`.

```python
from airflow.plugins_manager import AirflowPlugin
from my_deadlines import BusinessHoursReference

class DeadlinePlugin(AirflowPlugin):
    name = "business_deadlines"
    deadline_references = [BusinessHoursReference]
```

*(3.3.1)*

The bare `@deadline_reference` form works when you have no decorator arguments to supply.

*(2026-09-apache-airflow-release-notes)*

`BaseDeadlineReference` and `deadline_reference` are part of the Task SDK's public interface for custom deadline references.

*(2026-11-apache-airflow-release-notes)*

Implement `_evaluate_with()` with a `dagrun` parameter in place of declaring `required_kwargs`.

### Deadlines administration

*(3.3.0)*

Open **Browse → Deadlines** to inspect alerts if the role has `can_read` and `menu_access` on **Dag Runs**. Deadline information is also available through API endpoints.

## Callbacks and task lifecycle

### Skips no longer count as callback success

*(3.0.0)*

A task marked `SKIPPED` no longer invokes its `on_success_callback`.

### Queued-task failures invoke callbacks

*(3.0.0)*

From 3.0.5, tasks that fail after exhausting their requeue attempts invoke failure callbacks.

### Task callbacks on failed DAG triggers

*(release-notes-part-001)*

A 404 from `TriggerDagRunOperator` now goes through task callback handling so callbacks can observe the failure.

### Failure callbacks after heartbeat timeouts

*(release-notes-part-001)*

The scheduler skips `on_failure_callback` when a heartbeat timeout leaves the task eligible for retry. A heartbeat timeout that leads to terminal failure still invokes it.

### Callbacks for externally stopped tasks

*(release-notes-part-003)*

Airflow 3.0.4 restores `BaseOperator.on_kill()` for Task SDK tasks stopped externally and restores their failure callbacks in the DAG processor. Airflow 3.1.1 restores retry callbacks for externally killed tasks, and 3.1.2 restores retry execution.

### Task context in DAG callbacks

*(3.2.0)*

Airflow now chooses the task instance passed to a DAG callback based on the DAG run’s final state. The earlier selection was lexicographic.

### Callback delivery

*(2026-11-apache-airflow-release-notes)*

A 3.4 worker redeems a single-use token at `PATCH /execution/callbacks/{callback_id}/run` before running a callback, so duplicate deliveries for running or finished callbacks are refused. Workers negotiate the older behavior when the API server lacks the endpoint.
