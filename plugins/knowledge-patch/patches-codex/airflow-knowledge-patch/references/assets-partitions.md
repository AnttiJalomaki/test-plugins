# Assets, partitions, and state

## Asset imports, identifiers, and event mappings

### Top-level Dataset alias removed

*(2026-11-apache-airflow-release-notes)*

Replace `from airflow import Dataset` with `from airflow.sdk import Asset`.

### Dataset timetable and listener migrations

*(3.0.0)*

Import `AssetOrTimeSchedule` from `airflow.timetables.assets` and `AssetTriggeredTimetable` from `airflow.timetables.simple`. Rename dataset listener methods to `on_asset_created` and `on_asset_changed` in the `airflow.listeners.spec.asset` interface. Rename custom manager settings to `[core] asset_manager_class` and `asset_manager_kwargs`.

### Asset event mappings need typed keys

*(3.0.0)*

Replace string lookups in asset event mappings with `Asset`, `AssetAlias`, or `Asset.ref(...)`. For outlet lookups, `outlet_events.for_asset(name="orders")` and `outlet_events.for_asset_alias(name="exports")` are shortcuts for an asset reference and an alias respectively.

```python
from airflow.sdk import Asset

outlet_events[Asset.ref(name="orders")].extra = {"rows": 42}
```

### Asset metadata through aliases

*(release-notes-part-003)*

From 3.1.5, publishing an asset through an `AssetAlias` preserves the asset's `Asset.extra` metadata.

### Dataset URI normalization

*(release-notes-part-004)*

From 2.9.0, Airflow validates and normalizes dataset URIs at DAG parse time. Review identifiers that rely on a case-sensitive scheme or URI user information. From 2.9.2, ordinary validation failures produce warnings, and strict URI checks can still raise exceptions.

### Unreferenced datasets

*(release-notes-part-006)*

Airflow soft-deletes a dataset once it has no references from DAG schedules or task outlets.

### Asset API response field

*(3.1.0)*

Update clients to read `scheduled_dags` in place of `consuming_dags`. The response lists the DAGs that use the asset in their `schedule` argument.

## Asset schedules and event history

### One run per asset event

*(2026-11-apache-airflow-release-notes)*

Single-asset and asset OR schedules now create one run per event, including with `AssetOrTimeSchedule` and `PartitionedAssetTimetable`, while already serialized timetables retain batching until reparsed. To preserve batching after reparse, set `batch_asset_events=True` on the timetable or enable `[scheduler] batch_asset_events`, and leave batching enabled for asset AND, asset lists, and `RollupMapper`, which reject `batch_asset_events=False`.

### Combined asset and time schedule

*(2026-11-apache-airflow-release-notes)*

Use `AssetAndTimeSchedule` when a schedule must combine an asset condition with a time condition.

### Historical asset events and catchup

*(3.3.1)*

Asset-triggered DAGs now honor the DAG's `catchup` setting when deciding whether to schedule runs for historical asset events.

### Dataset events while a DAG is inactive

*(release-notes-part-004)*

From 2.10.0, a dataset event can satisfy a DAG's schedule only if the DAG was active when the event occurred. Unpausing or restoring the DAG no longer schedules a run from events emitted during its inactive period.

### Pending asset events

*(2026-11-apache-airflow-release-notes)*

`airflow db clean` also removes deleted asset events from downstream scheduling queues, which can prevent a waiting multi-asset condition from being met. An event already queued for a DAG can still trigger it and appear among its triggering events after the asset is removed from the DAG's schedule.

### Query historical inlet events

*(release-notes-part-002)*

In 3.2.0, inlet events support lazy time-range filtering, ordering, and limits. Apply those constraints before consuming the events when a task only needs a subset of the history.

## Partition mapping and run metadata

### Asset partitioning

*(3.2.0)*

Partition-aware scheduling lets an asset update trigger downstream work for the affected partition. Use `AllowedKeyMapper` to validate partition keys and `ChainMapper` to compose mappings. The timezone-aware temporal mappers use `StartOf…Mapper` names in place of `To…Mapper`.

### Partition mappers and wait policies

*(3.3.0)*

Use `RollupMapper` for many-to-one mapping, `FanOutMapper` for one-to-many mapping, and `FixedKeyMapper` with `SegmentWindow` for categorical rollups. Set `wait_policy` to `WaitForAll` to wait for every upstream partition in a window or use `wait_policy=MinimumCount(2)` to run after two arrive.

### Partition windows and fan-out limits

*(3.3.0)*

Time windows can span days, weeks, months, quarters, or years. Set `forward=True` on a `Window` to fan out forward in time, use a plugin to register custom `Window` subclasses, and set `max_fan_out` on a mapper to override the `[scheduler] partition_mapper_max_downstream_keys` cap.

### Rollup mapper and window validation

*(3.3.1)*

Airflow rejects incompatible rollup mapper and window combinations at DAG parse time.

### Partition mapper imports

*(3.3.1)*

`airflow.partition_mappers` now exports `FanOutMapper` and the wait policies.

```python
from airflow.partition_mappers import FanOutMapper
```

### Runtime partition assignment

*(3.3.0)*

Use the `PartitionedAtRuntime` timetable when a DAG's partition keys are assigned at run start. Tasks can emit partition keys on asset events for downstream scheduling.

### Partition metadata in tasks and events

*(3.3.0)*

Read the current run's `partition_key` from task context and upstream keys from `triggering_asset_events` or `dag_run.consumed_asset_events`. Producer runs pass `partition_date` to consumers of partitioned assets, and runs with a composite key can have a `partition_date` when the key has a single time-based dimension.

### Partition key restrictions for asset aliases

*(3.3.1)*

The create asset events API rejects a partition key on an asset alias event. Attach the partition key to an event for the asset itself.

### Execution API version for asset event partition keys

*(2026-09-apache-airflow-release-notes)*

Use Execution API version `2026-06-30` or later to access `partition_key` on asset events.

### Reprocess or reset partitions

*(3.3.0)*

Use `airflow dags clear` to reprocess a partition range, or use backfill to run a partition-date range. To reset DAG-run partition fields, use `airflow partitions clear` or the REST API's `clearPartitions` operation. The API also supports `partition_key` and `partition_date` window selectors on `POST /dags/{dag_id}/clearDagRuns`.

## Persistent state and accessors

### Persistent task and asset state

*(3.3.0)*

Use the Task SDK's `task_state_store` and `asset_state_store` to persist JSON values across retries and runs. Both stores accept a fallback via `get(..., default=...)`.

```python
from airflow.sdk import get_current_context, task

@task
def read_cursor():
    return get_current_context()["task_state_store"].get("cursor", default=None)
```

### State store backends

*(3.3.0)*

State defaults to the metadata database, and workers can use a custom backend configured via `[workers] state_store_backend`. Custom `BaseStateBackend` implementations must accept a session parameter, while Core API state routes operate on the database.

### State retention and administration

*(3.3.0)*

Set retention per key, pass `expires_at` to the state set API for explicit expiry, or use `clear_on_success` to wipe task state after a successful run. Airflow periodically collects expired state, and `airflow db clean` now covers the `task_state_store` table.

### State store scope in tasks and triggers

*(3.3.0)*

Triggers can call `get`, `set`, `delete`, and `clear` on `AssetStateStoreAccessor`. Calls to `task_state_store.clear()` from task context no longer accept `all_map_indices`.

### Slashes in task state keys

*(3.3.1)*

Task state store keys can contain slashes, so a key such as `imports/orders` can be used directly.

### Task state PATCH requests

*(release-notes-part-002)*

Airflow 3.3.0 adds a task state PATCH operation for updating existing entries. Task and asset state row size limits are configurable.

### Asset state lookup by name or URI

*(release-notes-part-002)*

Airflow 3.3.0 adds by-name and by-URI asset state routes and supports `AssetUriRef`. The asset state accessor can also work with outlets.

### Async asset state access

*(2026-09-apache-airflow-release-notes)*

Async tasks and watcher triggers can use asynchronous asset store accessors.

### Task state when clearing

*(2026-11-apache-airflow-release-notes)*

Clearing individual task instances now deletes their stored state by default, so the next attempt starts without a saved checkpoint. Set `keep_task_state=True` or select **Keep task state** in the clear dialog to retain it, as retries and whole-DAG-run clears still do.

## Asset APIs and team access

### Team access to assets

*(3.3.0)*

Use `Asset(access_control=...)` with `AssetAccessControl` to configure which teams can access an asset, using `consumer_teams` for consumers and `allow_global` for global access. REST clients can also filter assets by consumer team.

### Asset event permissions

*(2026-09-apache-airflow-release-notes)*

`/assets/events` returns events for DAGs the caller can read. Deleting queued asset events requires edit access to the DAG.

### Asset API filters

*(2026-11-apache-airflow-release-notes)*

`GET /assets` supports exact matching on `uri`. Asset-event listings can filter on extra fields, `partition_key`, and `partition_key_regexp_pattern`.

### Asset materialization body

*(2026-11-apache-airflow-release-notes)*

`POST /assets/{asset_id}/materialize` requires a JSON body and returns HTTP 422 when the body is omitted. Send `{}` to use the defaults.
