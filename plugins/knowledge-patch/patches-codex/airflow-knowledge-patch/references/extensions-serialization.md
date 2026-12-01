# Extensions, serialization, and XCom

## Public extension interfaces and imports

### Task SDK imports for extensions

*(3.0-upgrade)*

Move imports of `BaseNotifier`, `BaseOperatorLink`, and `ParamsDict` to `airflow.sdk`, and move imports under `airflow.io` to `airflow.sdk.io`.

```python
from airflow.sdk import BaseNotifier, BaseOperatorLink, ParamsDict
```

### Operator extension compatibility

*(3.0-upgrade)*

Extend `airflow.sdk.BaseOperator` or `airflow.sdk.BaseSensorOperator` for a public base class. Airflow applies semantic versioning to concrete operators' parameters and behavior and may change their methods between releases.

### Import extension classes directly

*(3.0.0)*

Remove operator, sensor, hook, and executor registrations from `AirflowPlugin` classes. Import the extension from its own package, for example `from my_plugin import MyHook` for a hook formerly exposed under `airflow.hooks.my_plugin`.

### Task exceptions move into the Task SDK

*(3.2.0)*

Import task-facing exceptions such as `AirflowSkipException` and `TaskDeferred` from `airflow.sdk.exceptions`. The old `airflow.exceptions` imports emit `DeprecatedImportWarning`, and providers spanning Airflow versions can use `airflow.providers.common.compat.sdk`.

### Serialization imports move into the Task SDK

*(3.2.0)*

Use `from airflow.sdk.serde import deserialize, serialize` and import individual serializer modules through `airflow.sdk.serde.serializers`. The old `airflow.serialization.serde` and `airflow.serialization.serializers` paths warn and are scheduled for removal in Airflow 4.

### Priority weight strategy methods removed

*(3.2.0)*

Remove calls to `serialize()` and `deserialize()` on custom `PriorityWeightStrategy` implementations. Airflow has removed both methods from the experimental base class.

### ORM TaskInstance methods removed

*(3.2.0)*

Update extensions that call `TaskInstance.run()`, `render_templates()`, or `get_template_context()` on the core ORM class. These methods have been removed.

### Legacy modules removed

*(3.2.0)*

Imports from `airflow.datasets`, `airflow.timetables.datasets`, and `airflow.utils.dag_parsing_context` must be migrated because these modules were removed.

### Compatibility of executor subclasses

*(public-interface)*

Build custom executors against `BaseExecutor`. If you need to modify a shipped executor, keep a copy of its implementation in your project since classes such as `KubernetesExecutor` and `LocalExecutor` can change in minor or patch releases.

### Executor workload queues

*(2026-11-apache-airflow-release-notes)*

Custom executors should declare `supported_workload_types`, implement `trigger_workloads`, and use `BaseExecutor.executor_queues` keyed by `WorkloadType`. Compatibility shims such as `queued_tasks`, `queued_callbacks`, `supports_callbacks`, and `trigger_tasks` warn ahead of Airflow 4.0 removal, and connection tests now take priority over tasks within the shared per-heartbeat budget.

### Task instance mutation hook

*(3.3.0)*

`task_instance_mutation_hook` now receives a `DagRun`, so custom hooks can base their changes on the run.

### Resumable job subclasses

*(3.3.1)*

`ResumableJobMixin` is now an abstract base class. Custom subclasses must implement its abstract methods before they can be instantiated.

### Resumable job status context

*(release-notes-part-002)*

In 3.3.0, `ResumableJobMixin.get_job_status` receives context. Update custom implementations to accept it.

### Subclassing secrets backends

*(public-interface)*

Concrete secrets backend implementations are public and can be subclassed. Implement a new Connection or Variable lookup backend by deriving from `airflow.secrets.base_secrets.BaseSecretsBackend`.

### Key validation errors

*(2026-11-apache-airflow-release-notes)*

Catch `ValueError` when `airflow.utils.helpers.validate_key` rejects a key's format or length.

## Web plugins and connection forms

### Web plugin compatibility

*(3.0-upgrade)*

Use the FAB provider compatibility layer for plugins registering `appbuilder_views`, `appbuilder_menu_items`, or `flask_blueprints`. To migrate a plugin to the Airflow 3 interface, use `external_views`, `fastapi_apps`, or `fastapi_root_middlewares` as appropriate.

### React and iframe plugins

*(3.1.0)*

Experimental React Apps can extend Airflow navigation and dashboards, with subpages supported from 3.1.1. Register iframe integrations through `iframe_views` and organize external views under `admin`, `browse`, `docs`, or `user`.

### Plugin route and name validation

*(3.3.0)*

Avoid `/auth` and `/pluginsv2` as plugin URL prefixes because Airflow reserves them. Duplicate plugin names are now reported as import errors.

### Authentication for plugin FastAPI apps

*(2026-09-apache-airflow-release-notes)*

FastAPI apps registered by plugins must enforce authentication and authorization on the routes they want to protect.

### Top-level plugin navigation

*(release-notes-part-002)*

In 3.3.0, plugin navigation items can set `nav_top_level=True` to appear at the top level.

### Plugin scope and row actions

*(2026-11-apache-airflow-release-notes)*

Plugins can declare `team_name`, scope views to DAGs, tasks, or assets, and add actions to DAG, run, and task-instance rows. React plugin views receive the relevant DAG, run, task instance, or asset object.

### Custom connection form fields

*(release-notes-part-006)*

Provider connection form behavior can refer to extra fields by their bare names. The `extra__conn_type__` prefix is optional for UI behavior declarations.

### Provider connection-form hook deprecations

*(3.2.0)*

`get_connection_form_widgets` and `get_ui_field_behaviour` are deprecated on hooks.

### Password fields in `FlexibleForm`

*(2026-09-apache-airflow-release-notes)*

`FlexibleForm` supports a password field type for password inputs.

### Link schemes and trigger response fields

*(3.3.0)*

Owner links and extra links must use HTTP, HTTPS, mailto, or a relative URL. Trigger responses in the REST API no longer include trigger kwargs.

## Listeners and custom triggers

### DAG run listener hooks

*(release-notes-part-006)*

Listener plugins can react to DAG run state changes, so a plugin can respond to the outcome of a whole run.

### Skipped task instance listener

*(3.1.0)*

In 3.1.8, listener plugins can implement `on_task_instance_skipped` to respond when a task instance is skipped.

### DAG run and task state listeners

*(3.3.1)*

DAG-run state-change events include `dag` and `note`, and task-instance state-change listeners receive the task's note. Setting a DAG run's state manually also calls listeners for a running task instance.

### Asynchronous trigger cleanup

*(release-notes-part-005)*

In 2.6.0, `BaseTrigger.cleanup()` becomes asynchronous. Define custom overrides with `async def cleanup(self)` and await asynchronous resource cleanup.

### User actions on triggers

*(3.3.0)*

Implement `BaseTrigger.on_kill()` when a trigger needs to respond to a user action that kills it.

### Triggers can write Variables and XComs

*(3.0.0)*

Support for setting and deleting Variables and XComs from triggers was added in 3.0.5.

## XCom reads, results, and serialization

### XCom pull defaults to the current task

*(3.0-upgrade)*

Omitting `task_ids` now reads only from the current task. Supply the producer's ID when pulling a value from a different task.

```python
value = ti.xcom_pull(task_ids="upstream_task", key="shared_state")
```

### Pulling XCom values by map index

*(release-notes-part-006)*

Use `ti.xcom_pull(task_ids="produce", map_indexes=0)` to retrieve the XCom value for a specific mapped instance. XComArg resolution can also select specific map indexes.

### Slice mapped XCom results

*(release-notes-part-003)*

Airflow 3.0.2 supports slicing a mapped task's `LazyXComSequence`. For example, use `results[:5]` to select the first five outputs passed to a downstream task.

### Declared DAG results

*(3.3.0)*

Mark a TaskFlow task with `@result` to designate its return-value XCom as the DAG result. The DAG-run wait endpoint can return the declared result and orders mapped-task results by task ID and map index.

### Structured XCom output

*(3.3.0)*

Structured output through XCom can return Pydantic model instances to downstream tasks, including nested models. Airflow recognizes declared XCom `output_type` classes when reconstructing values.

### Custom deserializer signature

*(3.1.0)*

Change registered deserializers to `deserialize(cls: type, version: int, data: Any)`. Airflow now loads the class and passes it in place of the old class-name string.

### Non-finite values serialize as strings

*(3.0.0)*

From 3.0.4, expect strings when reading serialized NaN and infinity values.

### XCom keys must be nonempty

*(3.1.0)*

Use a nonempty key with `XCom.set()` and `XCom.get()`.

### Reserved keys in XCom JSON

*(release-notes-part-001)*

Airflow applies XCom serialization's reserved-key restrictions even when the value is submitted as a JSON string literal.

### Slashes in Variable and XCom keys

*(release-notes-part-003)*

Airflow 3.0.2 restores support for keys such as `imports/orders` on the Variable API. Airflow 3.1.6 fixes XCom key handling for slashes and other special characters.

### Native values in REST XCom writes

*(release-notes-part-002)*

In 3.2.2, XCom POST and PATCH store the submitted value directly. Send a native JSON value in the request, such as an object, without first JSON-encoding that value into a string.

### XCom response compatibility field

*(release-notes-part-002)*

In 3.1.8, `XComResponse` exposes the `run_after` alias for compatibility with existing clients.

### Extra operator links are stored in XCom

*(3.0.0)*

Return the complete URL from `get_link(self, operator, *, ti_key)` and assign an `xcom_key` to the link. Airflow stores that URL in XCom, which the UI reads when displaying task details.

```python
from airflow.sdk import BaseOperatorLink

class RunbookLink(BaseOperatorLink):
    name = "Runbook"
    xcom_key = "runbook"

    def get_link(self, operator, *, ti_key):
        return "https://example.com/runbooks/workflow"
```

### DataFrame XCom compatibility with pandas 3

*(3.3.1)*

Upgrade every Airflow component to 3.3.1 before introducing pandas 3 so readers recognize both `pandas.core.frame.DataFrame` and `pandas.DataFrame`. Older Airflow readers raise an allow-list `ImportError` on DataFrame XComs written under pandas 3, including after a rollback, and must be upgraded to read those rows.

### String dtypes in pulled DataFrames

*(3.3.1)*

The reader's pandas version determines the dtypes and missing-value representation of a pulled DataFrame. With pandas 3, string columns come back with dtype `str` and missing values as `NaN`, so review checks for `object` dtype, `is None`, and comparisons using `DataFrame.equals()`.

## Deserialization permissions and custom backends

### Deserialization import allowlist

*(release-notes-part-006)*

Airflow checks an allowlist before importing classes during deserialization. If serialized values use custom classes, include the required classes in that allowlist.

### Whole-class deserialization allowlist matches

*(release-notes-part-002)*

In 3.2.2, `[core] allowed_deserialization_classes_regexp` matches the entire fully qualified class name. Add an explicit suffix match if an existing pattern relied on matching only the beginning of a name, for example to allow classes under `airflow.models`.

```ini
[core]
allowed_deserialization_classes_regexp = airflow\.models\..*
```

### REST XCom deserialization

*(release-notes-part-005)*

In 2.7.0, the `xcomEntries` endpoint disables its `deserialize` query flag by default. REST clients can deserialize on the client side. `[api] enable_xcom_deserialize_support = True` restores the flag for legacy clients.

*(3.1.0)*

Remove `enable_xcom_deserialize_support` from deployment configuration. The API displays custom XCom values without deserializing arbitrary Python objects.

### XCom base class import

*(release-notes-part-002)*

Airflow 3.2.0 exports `BaseXcom` from the Task SDK for custom backends.

```python
from airflow.sdk import BaseXcom
```

### Storage backends for task loops

*(2026-11-apache-airflow-release-notes)*

Loop DAGs fail to start with an XCom backend that still writes through `serialize_value`, including `XComObjectStorageBackend` from `apache-airflow-providers-common-io` 1.10.1 or earlier. Move custom backends to `store_value` and `load_value` with paths from `XComCoordinate.build_path`, and include `scope.region_id` in custom task state backend keys to handle mapped tasks and regenerated iterations.

## Connection representation

### Connection dictionaries

*(release-notes-part-005)*

In Airflow 2.8.0, use `conn.to_dict()` for the dictionary representation of a Connection. This method was named `to_json_dict()` before the rename.

### Nested JSON in Connection extras

*(release-notes-part-004)*

In 2.10.0, use `conn.get_extra_dejson(nested=True)` to also decode JSON stored as strings within a Connection's extras.
