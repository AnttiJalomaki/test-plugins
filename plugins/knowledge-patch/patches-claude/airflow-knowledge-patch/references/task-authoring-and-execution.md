# Task Authoring and Execution

## Task context and identity

### Task instance identity in task code (public-interface)

Read the five components of a task instance key from the runtime task instance in task context.

```python
from airflow.sdk import get_current_context, task

@task
def task_instance_identity():
    ti = get_current_context()["ti"]
    return (ti.dag_id, ti.task_id, ti.run_id, ti.try_number, ti.map_index)
```

### Try identity during retry cooldown (2026-11-apache-airflow-release-notes)

In `up_for_retry`, `try_number` and the task-instance UUID now identify the pending attempt. Read the failed attempt at `/api/v2/dags/{dag_id}/dagRuns/{dag_run_id}/taskInstances/{task_id}/tries/{try_number - 1}`.

### Task attempt numbers (release-notes-part-004)

Airflow 2.10.0 assigns `try_number` when the scheduler schedules a new attempt. The value stays fixed through deferral, rescheduling, and completion. Direct calls to `ti.run()` or `airflow tasks run` leave it unchanged.

### Removed task-context date keys (3.0-upgrade)

Use `logical_date` in place of `execution_date` and migrate references to the removed keys `prev_execution_date`, `prev_execution_date_success`, `next_execution_date`, `prev_ds`, `next_ds`, `yesterday_ds`, and `tomorrow_ds`, including the `_nodash` variants of the four `*_ds` keys.

### Removed run metadata in task context (3.0.0)

The `conf` context key and `dag_run.external_trigger` were removed. Use DAG params or DAG-run APIs for run configuration.

### Task state, log URL, and callback exception (release-notes-part-003)

Airflow 3.0.1 exposes `context["ti"].state` on the runtime task instance. Airflow 3.0.3 restores `context["ti"].log_url` in task code and `context.get("exception")` in task callbacks.

### Triggering user's name in task context (3.1.0)

From 3.1.2, tasks can read the triggering user's name with `get_current_context().get("triggering_user_name")`.

### Connection and Variable lookups in tasks (public-interface)

Resolve a Connection with `airflow.sdk.Connection.get()` or the task context's `conn` accessor. Read a Variable's string value through the context's `var.value` accessor.

```python
from airflow.sdk import Connection, get_current_context

# Inside a task:
context = get_current_context()
warehouse = Connection.get("warehouse")
archive = context["conn"].get("archive")
region = context["var"].value.get("region")
```

### Prefix lookup for Variables (3.3.0)

Use the Task SDK's `Variable.keys()` to discover Variable keys by prefix.

### Variable write and delete errors (release-notes-part-002)

In 3.3.0, Task SDK calls to `Variable.set()` and `Variable.delete()` propagate failures. Handle the errors in task code if the operation is optional.

### Async task accessors (3.3.0)

Async tasks can use async XCom accessors and await `BaseHook.aget_hook()` to resolve hooks.

### Async task variables and state (2026-11-apache-airflow-release-notes)

Async tasks can use asynchronous task-state accessors and the Variable methods `aget`, `aset`, `adelete`, and `akeys`.

### Construct a Task SDK Connection from a URI (release-notes-part-002)

In 3.2.0, the Task SDK can construct a Connection from a URI. In 3.3.0, the URI constructor also correctly populates Connection extras.

### Connection dictionaries (release-notes-part-005)

In Airflow 2.8.0, use `conn.to_dict()` for the dictionary representation of a Connection. This method was named `to_json_dict()` before the rename.

### Nested JSON in Connection extras (release-notes-part-004)

In 2.10.0, use `conn.get_extra_dejson(nested=True)` to also decode JSON stored as strings within a Connection's extras.

## TaskFlow, templates, and parameters

### TaskFlow operator argument validation (release-notes-part-002)

In 3.2.1, `@task` validates operator argument types when the function is decorated, so invalid options can fail during DAG parsing.

### Required TaskFlow context parameters (release-notes-part-005)

From 2.8.0, a decorated task can declare an injected context parameter without a default, for example `def read_run_id(ti):` under `@task`.

### Defaults for TaskFlow context parameters (release-notes-part-004)

Airflow 2.9.0 rejects a TaskFlow function at DAG parse time if a parameter named for a context key has a default other than `None`.

```python
from airflow.decorators import task

@task
def read_run_id(ti=None):
    return ti.run_id
```

### Native template rendering per operator (3.2.0)

Pass `render_template_as_native_obj=True` for native values or `False` for strings on an individual operator. The default `None` inherits the DAG setting.

### Skip template rendering for a literal (release-notes-part-002)

From 3.1.8, import `literal` from `airflow.sdk` to protect a value from template rendering.

```python
from airflow.sdk import literal

command = literal("cat script.sh")
```

### Duration parameters (3.3.0)

Pass `format="Duration"` when declaring a duration Param.

### Length limit for stored rendered fields (release-notes-part-004)

Airflow 2.9.0 truncates rendered template fields before storing them if they exceed 4,096 characters. Set `[core] max_template_field_length` to change the limit.

### Rendered template field retention counts DAG runs (3.2.0)

Rename `max_num_rendered_ti_fields_per_task` to `num_dag_runs_to_retain_rendered_fields`. Retention now uses the N most recent DAG runs, so tasks that run only in some of those runs can retain fewer records.

### Async callables in PythonOperator (3.2.0)

Pass an `async def` function directly as `PythonOperator(python_callable=...)`. The operator handles the event loop.

### Key validation errors (2026-11-apache-airflow-release-notes)

Catch `ValueError` when `airflow.utils.helpers.validate_key` rejects a key's format or length.

## TaskGroups, mapping, and loops

### Task loops (2026-11-apache-airflow-release-notes)

Call `.loop()` on a decorated TaskGroup to repeat it a runtime-determined number of times, with each iteration able to use the previous result. A conditional loop with `until` and `max_iterations` runs its body at least once, and each retry keeps a separate attempt UUID so iteration data can be cleared selectively.

### Storage backends for task loops (2026-11-apache-airflow-release-notes)

Loop DAGs fail to start with an XCom backend that still writes through `serialize_value`, including `XComObjectStorageBackend` from `apache-airflow-providers-common-io` 1.10.1 or earlier. Move custom backends to `store_value` and `load_value` with paths from `XComCoordinate.build_path`, and include `scope.region_id` in custom task state backend keys to handle mapped tasks and regenerated iterations.

### Cyclic TaskGroup dependencies (2026-11-apache-airflow-release-notes)

A path that leaves and reenters a TaskGroup now emits a parse-time `TaskGroupCycleDeprecationWarning`, even when the tasks themselves form an acyclic graph. To catch these DAGs in CI, load them into a `DagBag` with `-W error::airflow.sdk.exceptions.TaskGroupCycleDeprecationWarning` and assert that there are no import errors.

### Mapped TaskGroups (release-notes-part-006)

A group defined with `@task_group` can be expanded over inputs, for example with `process.expand(value=[1, 2])`. Tasks inside the group run depth-first, so a downstream task can proceed as soon as its dependencies for the same input are ready. Nested task mapping inside a mapped group is disabled in this release.

### Mapped task count in the execution context (release-notes-part-006)

Use `{{ expanded_ti_count }}` in a template to access the number of instances a mapped task expanded into.

### Joins in mapped task groups (release-notes-part-001)

A task in a mapped task group using `trigger_rule="none_failed_min_one_success"` can run when its upstream states satisfy the rule. Airflow 3.3.1 fixes the erroneous skip in this case.

## XCom values and serialization

### XCom pull defaults to the current task (3.0-upgrade)

Omitting `task_ids` now reads only from the current task. Supply the producer's ID when pulling a value from a different task.

```python
value = ti.xcom_pull(task_ids="upstream_task", key="shared_state")
```

### Pulling XCom values by map index (release-notes-part-006)

Use `ti.xcom_pull(task_ids="produce", map_indexes=0)` to retrieve the XCom value for a specific mapped instance. XComArg resolution can also select specific map indexes.

### Slice mapped XCom results (release-notes-part-003)

Airflow 3.0.2 supports slicing a mapped task's `LazyXComSequence`. For example, use `results[:5]` to select the first five outputs passed to a downstream task.

### Structured XCom output (3.3.0)

Structured output through XCom can return Pydantic model instances to downstream tasks, including nested models. Airflow recognizes declared XCom `output_type` classes when reconstructing values.

### XCom keys must be nonempty (3.1.0)

Use a nonempty key with `XCom.set()` and `XCom.get()`.

### Reserved keys in XCom JSON (release-notes-part-001)

Airflow applies XCom serialization's reserved-key restrictions even when the value is submitted as a JSON string literal.

### Non-finite values serialize as strings (3.0.0)

From 3.0.4, expect strings when reading serialized NaN and infinity values.

### DataFrame XCom compatibility with pandas 3 (3.3.1)

Upgrade every Airflow component to 3.3.1 before introducing pandas 3 so readers recognize both `pandas.core.frame.DataFrame` and `pandas.DataFrame`. Older Airflow readers raise an allow-list `ImportError` on DataFrame XComs written under pandas 3, including after a rollback, and must be upgraded to read those rows.

### String dtypes in pulled DataFrames (3.3.1)

The reader's pandas version determines the dtypes and missing-value representation of a pulled DataFrame. With pandas 3, string columns come back with dtype `str` and missing values as `NaN`, so review checks for `object` dtype, `is None`, and comparisons using `DataFrame.equals()`.

### XCom base class import (release-notes-part-002)

Airflow 3.2.0 exports `BaseXcom` from the Task SDK for custom backends.

```python
from airflow.sdk import BaseXcom
```

### Deserialization import allowlist (release-notes-part-006)

Airflow checks an allowlist before importing classes during deserialization. If serialized values use custom classes, include the required classes in that allowlist.

### Whole-class deserialization allowlist matches (release-notes-part-002)

In 3.2.2, `[core] allowed_deserialization_classes_regexp` matches the entire fully qualified class name. Add an explicit suffix match if an existing pattern relied on matching only the beginning of a name, for example to allow classes under `airflow.models`.

```ini
[core]
allowed_deserialization_classes_regexp = airflow\.models\..*
```

### Custom deserializer signature (3.1.0)

Change registered deserializers to `deserialize(cls: type, version: int, data: Any)`. Airflow now loads the class and passes it in place of the old class-name string.

## Persistent task and asset state

### Persistent task and asset state (3.3.0)

Use the Task SDK's `task_state_store` and `asset_state_store` to persist JSON values across retries and runs. Both stores accept a fallback via `get(..., default=...)`.

```python
from airflow.sdk import get_current_context, task

@task
def read_cursor():
    return get_current_context()["task_state_store"].get("cursor", default=None)
```

### State store backends (3.3.0)

State defaults to the metadata database, and workers can use a custom backend configured via `[workers] state_store_backend`. Custom `BaseStateBackend` implementations must accept a session parameter, while Core API state routes operate on the database.

### State retention and administration (3.3.0)

Set retention per key, pass `expires_at` to the state set API for explicit expiry, or use `clear_on_success` to wipe task state after a successful run. Airflow periodically collects expired state, and `airflow db clean` now covers the `task_state_store` table.

### State store scope in tasks and triggers (3.3.0)

Triggers can call `get`, `set`, `delete`, and `clear` on `AssetStateStoreAccessor`. Calls to `task_state_store.clear()` from task context no longer accept `all_map_indices`.

### Slashes in task state keys (3.3.1)

Task state store keys can contain slashes, so a key such as `imports/orders` can be used directly.

### Task state when clearing (2026-11-apache-airflow-release-notes)

Clearing individual task instances now deletes their stored state by default, so the next attempt starts without a saved checkpoint. Set `keep_task_state=True` or select **Keep task state** in the clear dialog to retain it, as retries and whole-DAG-run clears still do.

### Async asset state access (2026-09-apache-airflow-release-notes)

Async tasks and watcher triggers can use asynchronous asset store accessors.

## Sensors, retries, and trigger rules

### Pluggable task retries (3.3.0)

Set a task's `retry_policy` to decide whether and when it retries, for example to retry only on selected exceptions. A failed child DAG run can now retry its waiting `TriggerDagRunOperator` task, and non-deferrable waits honor the task's retry policy.

### Retry policies can reschedule tasks (2026-11-apache-airflow-release-notes)

A retry policy can reschedule a task without consuming a retry.

### Numeric retry backoff (3.2.0)

Set `retry_exponential_backoff=3.5` for a custom multiplier or `retry_exponential_backoff=0` for a fixed `retry_delay`. Python DAGs map `True` to `2.0` and `False` to `0.0`, while REST clients must send numbers.

### Maximum exponential retry delay (release-notes-part-005)

Airflow 2.6.0 defaults the maximum exponential task retry delay to 86,400 seconds. Set `[core] max_task_retry_delay` to change this global limit.

### Deferred task failures and retries (3.3.1)

A deferred task whose saved state cannot be resumed now fails. A trigger-emitted `TaskFailedEvent` now honors the task's retries.

### ExternalTaskSensor fails on a matching task state (release-notes-part-006)

With `failed_states` and a custom execution-date function, `ExternalTaskSensor` raises `AirflowException` as soon as any watched task reaches a configured failure state. Catch `AirflowException` to handle both this failure and `AirflowSensorTimeout`.

### Sensor argument validation errors (3.2.0)

Catch `ValueError` in code that handles invalid sensor `poke_interval` or `timeout` arguments. These checks previously raised `AirflowException`.

### Sensor backoff limit (release-notes-part-006)

With `exponential_backoff=True`, set `max_wait` to cap the interval between sensor checks. The sensor's `timeout` still controls the overall wait.

### Soft-fail timeouts for deferrable sensors (release-notes-part-002)

In 3.1.8, a deferrable sensor with `soft_fail=True` skips on timeout.

### Task timeout exception handling (release-notes-part-004)

In 2.8.2, `AirflowTaskTimeout` derives from `BaseException`, so it propagates through `except Exception` handlers. Use `finally` or a context manager for cleanup that must run on timeout.

### Join after completion with at least one success (3.1.0)

`ALL_DONE_MIN_ONE_SUCCESS` waits for upstream tasks to finish and requires at least one success, allowing other upstream tasks to fail. A skipped upstream task still causes the downstream task to skip.

### Upstream failures with the all-skipped trigger rule (release-notes-part-005)

In 2.7.3, a task using `all_skipped` is marked `skipped` if any upstream task is `upstream_failed`.

## Triggering child DAGs

### TriggerDagRunOperator configuration validation (release-notes-part-006)

`TriggerDagRunOperator` validates `conf` when the task executes, so an invalid value is reported during task execution.

### Fail when the target DAG is paused (3.1.0)

Set `fail_when_dag_is_paused=True` on `TriggerDagRunOperator` to fail the triggering task when its target DAG is paused.

### Triggering a DAG without waiting (release-notes-part-002)

In 3.1.7, `TriggerDagRunOperator(wait_for_completion=False)` returns without deferring to wait for the triggered run.

### Scheduled start for triggered DAG runs (3.3.0)

Set `run_after` on `TriggerDagRunOperator` to set the earliest time its triggered run can start.

### Task callbacks on failed DAG triggers (release-notes-part-001)

A 404 from `TriggerDagRunOperator` now goes through task callback handling so callbacks can observe the failure.

## Deferral and trigger execution

### Start directly from a trigger (3.3.0)

`start_from_trigger` is available again, with rendering support for templated trigger fields.

### Starting directly from a trigger is disabled (3.0.0)

Version 3.0.4 disables `start_from_trigger` unconditionally. Use ordinary task execution and defer from the task when it needs to wait on a trigger.

### Deferred tasks across SDK versions (2026-11-apache-airflow-release-notes)

Workers running Task SDK 1.1.x or earlier cannot resume deferred tasks with custom class instances in `next_kwargs`. Upgrade those workers to 1.2.0 or later, or pass only built-in values, assets, and asset aliases through defer kwargs and trigger events.

### Trigger code lives outside DAG bundles (3.0.0)

The triggerer does not initialize DAG bundles. Install custom triggers in a package on the triggerer's Python path so it can import them when resuming deferred tasks.

### Triggers can write Variables and XComs (3.0.0)

Support for setting and deleting Variables and XComs from triggers was added in 3.0.5.

### Asynchronous trigger cleanup (release-notes-part-005)

In 2.6.0, `BaseTrigger.cleanup()` becomes asynchronous. Define custom overrides with `async def cleanup(self)` and await asynchronous resource cleanup.

### User actions on triggers (3.3.0)

Implement `BaseTrigger.on_kill()` when a trigger needs to respond to a user action that kills it.

## Callbacks and teardown behavior

### Skips no longer count as callback success (3.0.0)

A task marked `SKIPPED` no longer invokes its `on_success_callback`.

### Queued-task failures invoke callbacks (3.0.0)

From 3.0.5, tasks that fail after exhausting their requeue attempts invoke failure callbacks.

### Callbacks for externally stopped tasks (release-notes-part-003)

Airflow 3.0.4 restores `BaseOperator.on_kill()` for Task SDK tasks stopped externally and restores their failure callbacks in the DAG processor. Airflow 3.1.1 restores retry callbacks for externally killed tasks, and 3.1.2 restores retry execution.

### Failure callbacks after heartbeat timeouts (release-notes-part-001)

The scheduler skips `on_failure_callback` when a heartbeat timeout leaves the task eligible for retry. A heartbeat timeout that leads to terminal failure still invokes it.

### Callback delivery (2026-11-apache-airflow-release-notes)

A 3.4 worker redeems a single-use token at `PATCH /execution/callbacks/{callback_id}/run` before running a callback, so duplicate deliveries for running or finished callbacks are refused. Workers negotiate the older behavior when the API server lacks the endpoint.

### Task context in DAG callbacks (3.2.0)

Airflow now chooses the task instance passed to a DAG callback based on the DAG run’s final state. The earlier selection was lexicographic.

### Task instance mutation hook (3.3.0)

`task_instance_mutation_hook` now receives a `DagRun`, so custom hooks can base their changes on the run.

### Teardown during early termination (3.0.0)

Teardown tasks still run when a DAG run is terminated early. Remove any `TriggerRule.ALWAYS` override from teardown tasks so their setup dependencies can govern execution.

### DAG run state while teardown is pending (release-notes-part-004)

In 2.10.5, manually marking a DAG run successful or failed can leave it in `running` while the scheduler executes its teardown tasks. A teardown whose setup was skipped is also skipped.

## Human input

### Human-in-the-loop waiting state (3.3.0)

Check for `awaiting_input` when polling or filtering task instances waiting for a human response. The triggerer handles the wait.

### Human-in-the-loop tasks (3.1.0)

Install `apache-airflow-providers-standard` to use `HITLOperator`, `ApprovalOperator`, or `HITLEntryOperator`. The task stays `deferred` while waiting for an authorized user to respond in Required Actions or through the API. In 3.1.6, auth managers gained `is_authorized_hitl_task()` to check approval permissions.

### Human-in-the-loop approval history (3.2.0)

The HITL detail view shows the history of approvals and rejections for a task.

### Local testing of human-in-the-loop tasks (release-notes-part-002)

In 3.3.0, `airflow dags test` waits for input when a human-in-the-loop task is parked. Supply the required response to continue the test.

## Task runtimes and resumable jobs

### Non-Python DAGs (2026-11-apache-airflow-release-notes)

Experimental Task SDK importers let the DAG processor load complete DAGs from TypeScript, Go, and Java runtimes or native `.yaml` files. YAML DAGs declare a `$schema` marker and use explicit templating, and TypeScript SDK projects can build bundles with `airflow-ts-pack`.

### Task definitions implemented in other languages (3.2.0)

Use `@task.stub` to declare a task in a DAG when the task implementation is in another language.

### Experimental Java and native task execution (3.3.0)

Workers can route task stubs by queue to `JavaCoordinator` for JVM tasks or `ExecutableCoordinator` for native binaries such as Go executables. Author the DAG in Python and use the language SDK to access Variables, Connections, and XComs through the Execution API.

### Language SDK handler bundles (2026-11-apache-airflow-release-notes)

Replace Java's `jars_root` and Go's `executables_root` coordinator arguments with a bundle registered in `[dag_processor] dag_bundle_config_list`. Set `task_handler_bundle_name` in the coordinator's `kwargs` or omit it to use the task's own DAG bundle.

### Resumable external jobs (3.3.0)

`SparkSubmitOperator` uses `ResumableJobMixin` to resume monitoring a submitted job after a worker failure. Set `durable=False` to opt out of resumable execution.

### Resumable job status context (release-notes-part-002)

In 3.3.0, `ResumableJobMixin.get_job_status` receives context. Update custom implementations to accept it.

### Resumable job subclasses (3.3.1)

`ResumableJobMixin` is now an abstract base class. Custom subclasses must implement its abstract methods before they can be instantiated.

### Fresh task interpreters (2026-11-apache-airflow-release-notes)

Setting `[core] execute_tasks_new_python_interpreter = True` now starts a fresh interpreter for each Airflow 3 task, including when the setting carries over from Airflow 2. Set the global option to `False` to keep running task processes in forked interpreters.

### Task impersonation (3.0.0)

Version 3.0.3 restores task execution with `run_as_user`. From 3.0.6, impersonated tasks no longer inherit the `KRB5CCNAME` environment variable.

## Local task and DAG testing

### Local DAG testing (release-notes-part-006)

`airflow dags test` runs tasks with a local task runner for testing and debugging. Use `airflow dags backfill` when you need a backfill job.

### Testing DAG files and deferred tasks (release-notes-part-003)

Airflow 3.0.2 supports running `airflow dags test` from a local DAG file. The same release restores deferred task resumption in `dag.test()`.

### Test mode in task code (2026-09-apache-airflow-release-notes)

`airflow tasks test` exports `AIRFLOW_TEST_MODE` by default, including invocations that omit `--env-vars`.
