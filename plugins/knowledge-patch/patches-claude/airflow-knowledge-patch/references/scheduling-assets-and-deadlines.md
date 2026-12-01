# Scheduling, Assets, and Deadlines

## Schedules, logical dates, and intervals

### Default DAG schedule (release-notes-part-004)

Airflow 3.0 defaults an omitted schedule to `None`, so a DAG that relied on the old implicit `@once` needs `schedule="@once"` to run once automatically.

### Bare cron schedules change timetable (3.0-upgrade)

Bare cron strings now use `CronTriggerTimetable`, which changes data intervals and can shift logical-date templates such as `ds` and `ts`. Set `create_cron_data_intervals=True` before upgrading to keep `CronDataIntervalTimetable` for those schedules, since switching back after Airflow 3 runs exist can skip one scheduled run due to a logical-date collision.

### Timedelta schedules and data intervals (release-notes-part-004)

Airflow 2.11.0 defaults `schedule=timedelta(...)` to `DeltaDataIntervalTimetable`. Set the following in 2.11 to opt in to `DeltaTriggerTimetable`. Airflow 3.0 defaults the option to `False`, so set it to `True` if your timedelta schedules need the old data intervals.

```ini
[scheduler]
create_delta_data_intervals = False
```

### Manual runs and logical dates (3.0-upgrade)

Use `logical_date` for the date supplied on a manual run, including runs created by `TriggerDagRunOperator`. The trigger path and timetable determine `data_interval_start` and `data_interval_end`.

### Runs without a logical date (3.0.0)

Asset-triggered runs and REST-triggered runs that omit `logical_date` can have no logical date or data interval. Read `dag_run.logical_date` (which can be `None`) and use `context.get("data_interval_start")` or `context.get("data_interval_end")` when the interval is optional. Airflow can create multiple runs with `logical_date=None`.

### Future logical dates are removed (3.0.0)

Remove `[scheduler] allow_trigger_in_future` from configuration. To trigger a run immediately, supply `logical_date=None` instead of a future date.

### Continuous schedules without a start date (3.2.0)

A DAG with `schedule="@continuous"` can omit `start_date` and starts running as soon as it is unpaused.

### Monthly and yearly data intervals without catchup (release-notes-part-001)

In Airflow 3.3.1, monthly and yearly schedules that use data intervals keep their interval boundaries aligned when `catchup=False`.

### Cron trigger schedules after unpausing (release-notes-part-005)

From 2.7.1, `CronTriggerTimetable` with `catchup=False` can still schedule the previous cron occurrence after a DAG is unpaused. Keep the DAG paused for the entire cron period to skip that run.

### Past events and catchup (release-notes-part-005)

In 2.8.1, a DAG using `EventsTimetable` with `catchup=False` skips past events when deciding which runs to schedule.

### Custom timetable hooks (release-notes-part-003)

Airflow 3.1.1 calls a custom timetable's `generate_run_id()` for manually triggered runs and restores enforcement of the timetable's `active_runs_limit`.

### Restrict allowed DAG run types (release-notes-part-002)

Use `allowed_run_types` in Airflow 3.2.0 to restrict which run types a DAG accepts.

### Drain a DAG before pausing (2026-11-apache-airflow-release-notes)

Set `scheduling_state` to `draining` to stop new scheduled and asset-triggered runs, keep explicit triggers available, and automatically pause the DAG when outstanding runs finish. For manual triggers, backfills, and asset materialization on paused DAGs, send `"drain_dag": true` in the REST body or select **Drain** in the UI, and resume any paused backfills whose unfinished runs prevent draining from completing.

## Backfills and rerun code selection

### Scheduler-managed backfills (3.0.0)

Create and monitor backfills in the UI or through the REST API. The scheduler now runs them as regular DAG runs. As of 3.0.2, the UI enables backfill only for DAGs with a defined schedule.

### Backfill without task retries (release-notes-part-006)

Use `--disable-retry` with `airflow dags backfill` to suppress task retries for that backfill.

### Backfills use the latest DAG version by default (3.1.0)

Starting with 3.1.6, `run_on_latest_version` defaults to `True`. Set it explicitly to `False` when a backfill needs to retain the earlier version.

### Backfill configuration on existing runs (release-notes-part-002)

In 3.2.2, backfill parameters override an existing DAG run's configuration, and backfill dry runs validate the supplied configuration.

### Clear a DAG with newer bundle code (3.0.0)

In 3.0.2, clearing tasks for a rerun can select the latest DAG bundle version. Use this when the rerun needs code changes made after the original run.

### DAG bundle version selection for reruns (3.3.0)

Airflow checks an explicit request parameter or CLI flag first, then the DAG's `rerun_with_latest_version`, then `[core] rerun_with_latest_version`. With all three unset, clear and rerun use the original bundle version, and backfill keeps its existing default. This resolution also applies to reruns via `TriggerDagRunOperator`.

### Rerun version selection for non-versioned bundles (release-notes-part-001)

The UI hides the run-on-latest-version option for DAG bundles without versioning.

## Asset definitions and event lookup

### Asset event mappings need typed keys (3.0.0)

Replace string lookups in asset event mappings with `Asset`, `AssetAlias`, or `Asset.ref(...)`. For outlet lookups, `outlet_events.for_asset(name="orders")` and `outlet_events.for_asset_alias(name="exports")` are shortcuts for an asset reference and an alias respectively.

```python
from airflow.sdk import Asset

outlet_events[Asset.ref(name="orders")].extra = {"rows": 42}
```

### Dataset timetable and listener migrations (3.0.0)

Import `AssetOrTimeSchedule` from `airflow.timetables.assets` and `AssetTriggeredTimetable` from `airflow.timetables.simple`. Rename dataset listener methods to `on_asset_created` and `on_asset_changed` in the `airflow.listeners.spec.asset` interface. Rename custom manager settings to `[core] asset_manager_class` and `asset_manager_kwargs`.

### Asset metadata through aliases (release-notes-part-003)

From 3.1.5, publishing an asset through an `AssetAlias` preserves the asset's `Asset.extra` metadata.

### Query historical inlet events (release-notes-part-002)

In 3.2.0, inlet events support lazy time-range filtering, ordering, and limits. Apply those constraints before consuming the events when a task only needs a subset of the history.

### Dataset URI normalization (release-notes-part-004)

From 2.9.0, Airflow validates and normalizes dataset URIs at DAG parse time. Review identifiers that rely on a case-sensitive scheme or URI user information. From 2.9.2, ordinary validation failures produce warnings, and strict URI checks can still raise exceptions.

### Unreferenced datasets (release-notes-part-006)

Airflow soft-deletes a dataset once it has no references from DAG schedules or task outlets.

## Asset scheduling and event lifecycle

### One run per asset event (2026-11-apache-airflow-release-notes)

Single-asset and asset OR schedules now create one run per event, including with `AssetOrTimeSchedule` and `PartitionedAssetTimetable`, while already serialized timetables retain batching until reparsed. To preserve batching after reparse, set `batch_asset_events=True` on the timetable or enable `[scheduler] batch_asset_events`, and leave batching enabled for asset AND, asset lists, and `RollupMapper`, which reject `batch_asset_events=False`.

### Combined asset and time schedule (2026-11-apache-airflow-release-notes)

Use `AssetAndTimeSchedule` when a schedule must combine an asset condition with a time condition.

### Historical asset events and catchup (3.3.1)

Asset-triggered DAGs now honor the DAG's `catchup` setting when deciding whether to schedule runs for historical asset events.

### Dataset events while a DAG is inactive (release-notes-part-004)

From 2.10.0, a dataset event can satisfy a DAG's schedule only if the DAG was active when the event occurred. Unpausing or restoring the DAG no longer schedules a run from events emitted during its inactive period.

### Pending asset events (2026-11-apache-airflow-release-notes)

`airflow db clean` also removes deleted asset events from downstream scheduling queues, which can prevent a waiting multi-asset condition from being met. An event already queued for a DAG can still trigger it and appear among its triggering events after the asset is removed from the DAG's schedule.

## Partition mappers, windows, and metadata

### Asset partitioning (3.2.0)

Partition-aware scheduling lets an asset update trigger downstream work for the affected partition. Use `AllowedKeyMapper` to validate partition keys and `ChainMapper` to compose mappings. The timezone-aware temporal mappers use `StartOf…Mapper` names in place of `To…Mapper`.

### Partition mappers and wait policies (3.3.0)

Use `RollupMapper` for many-to-one mapping, `FanOutMapper` for one-to-many mapping, and `FixedKeyMapper` with `SegmentWindow` for categorical rollups. Set `wait_policy` to `WaitForAll` to wait for every upstream partition in a window or use `wait_policy=MinimumCount(2)` to run after two arrive.

### Partition windows and fan-out limits (3.3.0)

Time windows can span days, weeks, months, quarters, or years. Set `forward=True` on a `Window` to fan out forward in time, use a plugin to register custom `Window` subclasses, and set `max_fan_out` on a mapper to override the `[scheduler] partition_mapper_max_downstream_keys` cap.

### Runtime partition assignment (3.3.0)

Use the `PartitionedAtRuntime` timetable when a DAG's partition keys are assigned at run start. Tasks can emit partition keys on asset events for downstream scheduling.

### Partition metadata in tasks and events (3.3.0)

Read the current run's `partition_key` from task context and upstream keys from `triggering_asset_events` or `dag_run.consumed_asset_events`. Producer runs pass `partition_date` to consumers of partitioned assets, and runs with a composite key can have a `partition_date` when the key has a single time-based dimension.

### Partition key restrictions for asset aliases (3.3.1)

The create asset events API rejects a partition key on an asset alias event. Attach the partition key to an event for the asset itself.

### Rollup mapper and window validation (3.3.1)

Airflow rejects incompatible rollup mapper and window combinations at DAG parse time.

### Partition mapper imports (3.3.1)

`airflow.partition_mappers` now exports `FanOutMapper` and the wait policies.

```python
from airflow.partition_mappers import FanOutMapper
```

### Reprocess or reset partitions (3.3.0)

Use `airflow dags clear` to reprocess a partition range, or use backfill to run a partition-date range. To reset DAG-run partition fields, use `airflow partitions clear` or the REST API's `clearPartitions` operation. The API also supports `partition_key` and `partition_date` window selectors on `POST /dags/{dag_id}/clearDagRuns`.

## Deadline Alert callbacks

### Deadline Alerts (3.1.0)

Experimental Deadline Alerts use a DAG run's queued time, logical date, or a fixed datetime as the reference and accept a positive or negative offset. In 3.1, configure the response as an `AsyncCallback` using an asynchronous notifier or custom callback.

### Synchronous and multiple Deadline Alerts (3.2.0)

`SyncCallback` runs through the executor and accepts an optional `executor` selection. A DAG can pass `deadline=[first_alert, second_alert]` and mix `SyncCallback` and `AsyncCallback` in the same list. Deadline Alerts are still experimental, and metadata-database Connections are unavailable to synchronous callbacks.

### Deadline callback configuration (3.3.0)

`SyncCallback` can now resolve Connections and Variables, and callbacks may be defined in the same module as the DAG. Use `callback_execution_timeout` to limit callback execution time.

### Deadline Alert validation (2026-11-apache-airflow-release-notes)

`DeadlineAlert` accepts exact `AsyncCallback` or `SyncCallback` instances at parse time. Numeric second counts are deprecated and booleans are rejected, so use `timedelta` or `VariableInterval`.

### Deadline callback arguments on workers (2026-11-apache-airflow-release-notes)

Deadline callback kwargs are decoded where the callback runs, in the triggerer for `AsyncCallback` and on the worker for `SyncCallback`. Upgrade core and `apache-airflow-task-sdk` together on workers that run synchronous Deadline Alerts.

### Deadline interval resolution (3.3.0)

Deadline Alert intervals can be resolved dynamically from Variables, and `DeadlineReference.AVERAGE_RUNTIME` now uses only successful runs to calculate its reference time.

## Custom deadline references and administration

### Public Deadline reference extensions (2026-09-apache-airflow-release-notes)

`BaseDeadlineReference` and `deadline_reference` are part of the Task SDK's public interface for custom deadline references.

### Custom deadline reference registration (release-notes-part-002)

In 3.2.2, register custom `DeadlineReference` subclasses in an Airflow plugin's `deadline_references` list. Deserializing an unregistered reference raises `DeadlineReferenceNotRegistered`.

```python
from airflow.plugins_manager import AirflowPlugin
from my_deadlines import BusinessHoursReference

class DeadlinePlugin(AirflowPlugin):
    name = "business_deadlines"
    deadline_references = [BusinessHoursReference]
```

### Deadline reference decorator (3.3.1)

The bare `@deadline_reference` form works when you have no decorator arguments to supply.

### Custom deadline reference arguments (2026-11-apache-airflow-release-notes)

Implement `_evaluate_with()` with a `dagrun` parameter in place of declaring `required_kwargs`.

### Deadlines administration (3.3.0)

Open **Browse → Deadlines** to inspect alerts if the role has `can_read` and `menu_access` on **Dag Runs**. Deadline information is also available through API endpoints.
