# Ray Data Execution

## API migration and dependency compatibility

### Bulk Parquet reader removal (2.53.0)

Ray Data removed `read_parquet_bulk()`. Use `ray.data.read_parquet()` for Parquet reads.

### Removed Ray Data APIs (2.54.0)

Ray Data removed the deprecated `TENSOR_COLUMN_NAME` constant and the `meta_provider` parameter.

### Output locality option removed (2.55.0)

Ray Data removed the `locality_with_output` execution option.

### Ray Data API deprecations (2.56.0)

Ray Data deprecates `ConcurrencyCapBackpressurePolicy`, `DataIterator.to_torch()`, and pandas batches for UDFs. `read_tfrecords()` removes support for the `tfx-bsl` backend.

### Ray Data scheduling deprecations (2.57.0)

Ray Data deprecates `DataContext.scheduling_strategy`, `actor_locality_enabled`, `exclude_resources`, and `local://` paths.

### Ray Data deprecations (2.58.0)

Ray Data deprecates `Dataset.zip()` and `ray_remote_args_fn`.

### Ray Data dependency versions (2.55.0)

Ray Data caps `pandas` below 3 and updates its Iceberg integration to `pyiceberg` 0.11.0.

### Daft dependency name (2.56.0-2.57.0)

Ray Data's Daft integration now uses the `daft` package. Replace `getdaft` with `daft` in environment specifications that use the integration.

### Local paths on zero-resource head nodes (2.55.0)

Ray Data raises an error for `local://` paths when the head node has zero resources.

## Execution, batching, and resource placement

### Shuffle boundaries in streaming pipelines

`Dataset.sort()` and `Dataset.groupby()` introduce a shuffle that materializes data before downstream operators can continue. Map stages can otherwise consume blocks while their upstream stages are still running.

### Whole-block batches and GPU batch sizes

Pass `batch_size=None` to `map_batches()` to give the UDF all rows of a block in one call. When requesting GPUs for a batch transform, pass an explicit integer batch size, for example `ds.map_batches(predict, num_gpus=1, batch_size=4)`.

### Automatic CPU batch sizing (2.56.0)

Use `dataset.map_batches(transform, batch_size="auto")` to let Ray Data choose the row count per batch for a CPU transform.

### Transform pool defaults and limits

Ray Data chooses task concurrency automatically for function transforms. Set `compute=ray.data.TaskPoolStrategy(size=2)` to cap it at two concurrent tasks. Callable classes default to an autoscaling actor pool. Set `compute=ray.data.ActorPoolStrategy(size=2)` to use two actors with one initialization per actor.

### Preserving block order

Transforms can emit blocks out of input order by default. To preserve input order, set `ray.data.DataContext.get_current().execution_options.preserve_order = True` before creating the dataset.

### Asynchronous batch transforms

Use a callable class with `async def __call__` and pass the class to `map_batches()`. This requires `uvloop==0.21.0`.

```python
import ray


class AsyncTransform:
    async def __call__(self, batch):
        return {"id": batch["id"] + 1}


ray.data.range(3).map_batches(AsyncTransform).take_all()
```

### Placement groups for individual transform replicas

For a `map_batches()` callable class using `ray_remote_args_fn`, have the callback create a placement group for each replica. Reserve resources for the replica and its child work, and enable child-task capture so the child work uses the same group.

```python
import ray
from ray.util.scheduling_strategies import PlacementGroupSchedulingStrategy


def replica_options():
    group = ray.util.placement_group([{"CPU": 1}, {"CPU": 1}])
    return {
        "scheduling_strategy": PlacementGroupSchedulingStrategy(
            placement_group=group,
            placement_group_capture_child_tasks=True,
        )
    }
```

Pass `ray_remote_args_fn=replica_options` and `num_cpus=1` to `map_batches()` to give a one-CPU replica a separate one-CPU bundle for child work.

### Ray Data subclusters (2.56.0)

Use the node label `ray-subcluster` to partition cluster resources among concurrently executing datasets. Replace the earlier label key `__subcluster__` in subcluster configurations.

### Default logical memory for map operators (2.56.0)

The `default_map_logical_memory_enabled` setting gives Ray Data map operators default logical memory requests so scheduling can account for their memory use.

### Non-strict streaming repartition (2.55.0)

Streaming repartitioning supports `strict=False` for pipelines that can tolerate variation in output block size.

### Weighted dataset mixing (2.56.0)

`Dataset.mix()` combines input datasets using relative weights to control how much each dataset contributes.

### Ray Data block constructor (2.56.0-2.57.0)

Import `from_blocks` from `ray.data` to construct a dataset from existing blocks.

## Autoscaling, retries, and recovery

### Cluster autoscaling

**Utilization-based Ray Data cluster autoscaling (2.53.0).**

Opt into the cluster autoscaler that scales Ray Data workloads based on utilization.

```sh
export RAY_DATA_CLUSTER_AUTOSCALER=V2
```

**Ray Data cluster autoscaler default (2.54.0).**

The utilization-based Ray Data cluster autoscaler is now enabled by default.

**Ray Data autoscaler v1 removal (2.57.0).**

Ray Data removes its v1 cluster autoscaler. The autoscaler also skips node groups dedicated to the head node.

**Placement groups and Ray Data autoscaling (2.58.0).**

Ray Data disables its cluster autoscaler when execution uses `PlacementGroupSchedulingStrategy`.

### Actor pool scaling controls

**Ray Data actor pool scaling step size.**

The actor pool autoscaler in Ray Data 2.53.0 supports a configurable scaling step size, which controls how many actors the pool changes by in a scaling step. [Scaling step size](https://github.com/ray-project/ray/pull/58726)

**Ray Data actor pool scale-up threshold.**

Ray 2.54.0 sets the default actor pool scale-up threshold to `1.75`. [Autoscaling default](https://github.com/ray-project/ray/pull/59512)

### Pipeline checkpointing

**Ray Data pipeline checkpointing (2.54.0).**

Ray Data can checkpoint pipeline progress so interrupted dataset processing can resume.

**Two-phase pipeline checkpoints (2.55.0).**

Ray Data pipeline checkpointing supports two-phase commits and loading checkpoints during recovery.

### Actor initialization retries and deaths

**Ray Data actor initialization retries (2.53.0).**

Ray Data can now retry actor initialization when `__init__` fails.

**Ray Data actor deaths during initialization (2.58.0).**

Set `ray.data.DataContext.get_current().max_consecutive_actor_init_deaths` to control how many consecutive actor deaths Ray Data tolerates during initialization.

### Retries for Ray Data transforms (2.56.0)

Ray Data can retry UDFs that raise transient exceptions during execution.

### Ray Data execution stalls (2.58.0)

Ray Data fails an execution when no operator makes progress within the timeout.

### Ray Data hanging issue detector

Ray 2.54.1 disables the hanging issue detector because its blocking State API calls could stall scheduling. The detector also defaults to disabled in Ray 2.55.0. [2.54.1 patch](https://github.com/ray-project/ray/pull/61895) · [2.55.0 default](https://github.com/ray-project/ray/pull/62405)

## Sources, catalog access, and file formats

### DataSourceV2 framework and reader defaults

**Ray Data source API (2.55.0).**

`DataSourceV2` adds a scanner and reader framework for implementing data sources, with support for file listing and partitioning.

**DataSourceV2 selection (2.56.0).**

Ray Data ships a V2 Parquet datasource with chunked readers and predicate splitting. `DataSourceV2` is disabled by default in 2.56.0.

**DataSourceV2 enabled by default (2.57.0).**

Ray Data now uses DataSourceV2 for supported readers such as `read_parquet()`. To revert to V1, set the context before creating the dataset.

```python
import ray.data

ray.data.DataContext.get_current().use_datasource_v2 = False
```

### Actor-backed datasource reads (2.55.0)

Pass an `ActorPoolStrategy` as `compute` to run a custom datasource's reads on an actor pool.

```python
from ray.data import ActorPoolStrategy, read_datasource

dataset = read_datasource(source, compute=ActorPoolStrategy(size=2))
```

### Path objects in Ray Data readers

In Ray Data 2.55.0, file readers accept `pathlib.Path` objects directly. [Reader change](https://github.com/ray-project/ray/pull/61126)

```python
from pathlib import Path

import ray.data

dataset = ray.data.read_parquet(Path("data/events.parquet"))
```

### Parquet reads and writes

**Parquet partition layout (2.54.0).**

`Dataset.write_parquet()` can set the partitioning style or flavor for the files it writes.

**Hive-partitioned Parquet column selection (2.54.0).**

Hive-partitioned Parquet reads return only the selected data columns.

**Parquet read options (2.56.0).**

Pass `include_row_hash=True` to include a hash for each row or `isolate_read_workers=True` to run reads in isolated worker processes. For example, `ray.data.read_parquet("data/", isolate_read_workers=True)` isolates the processes that read the Parquet files.

**Ray Data V2 Parquet read options (2.58.0).**

On DataSourceV2, `read_parquet()` accepts `ignore_missing_paths` and `skip_paths`. It also honors `isolate_read_workers` on the V2 read path.

```python
import ray.data

dataset = ray.data.read_parquet(["present.parquet", "optional.parquet"], ignore_missing_paths=True)
```

### Parquet and WebDataset deserialization (2.56.0-2.57.0)

Ray Data blocks pickled object columns when reading untrusted Parquet files. Unsafe WebDataset deserialization requires an opt-in.

### NumPy pickle loading defaults to off (2.57.0)

Use `ray.data.read_numpy("trusted.npy", allow_pickle=True)` when loading a trusted NumPy file that requires pickle deserialization.

### Kafka ingestion and writes

**Bounded Kafka ingestion (2.53.0).**

Ray Data can now read bounded data directly from Kafka for batch processing.

**Kafka reads and writes (2.55.0).**

Ray Data adds a Kafka sink, switches Kafka integration to `confluent-kafka`, and accepts `datetime` offsets for reads. The Kafka source clamps `end_offset` and no longer sets a default task-level timeout.

**Per-partition Kafka offsets (2.56.0).**

`ray.data.read_kafka()` accepts separate `start_offset` and `end_offset` values for individual partitions, so each partition can have its own bounded read range.

### Iceberg writes and overwrite branches

**Iceberg writes (2.53.0).**

Ray Data adds Iceberg schema evolution, upsert, and overwrite support.

**Iceberg overwrite branches (2.56.0-2.57.0).**

In 2.57.0, Ray Data commits an Iceberg overwrite to the branch selected for the write.

### Lance reads, predicate pushdown, and create mode

**Versioned Lance reads (2.53.0).**

`read_lance()` can read a specific version of a Lance dataset.

**Lance predicate pushdown (2.56.0-2.57.0).**

Ray Data can apply filters inside the Lance scan, reducing the rows returned to Ray Data.

**Lance create mode rejects existing destinations (2.57.0).**

`Dataset.write_lance()` now raises an error in `CREATE` mode when the destination already exists.

### Delta Lake writes, filters, and column mapping

**Catalog-backed Delta Lake writes (2.58.0).**

Ray Data adds `write_delta()` for writing Delta Lake tables, including catalog-backed destinations.

**Delta Lake column mapping (2026-11-ray-release-notes).**

In Ray 2.60.1, `ray.data.read_delta()` and `Dataset.write_delta()` reject Delta Lake tables with column mapping enabled. Earlier versions could silently produce null columns. [Ray 2.60.1 release notes](https://github.com/ray-project/ray/releases/tag/ray-2.60.1)

**Delta Lake partition filters (2026-11-ray-release-notes).**

Pass `partition_filters` to `ray.data.read_delta(path, partition_filters=filters)` to read only partitions matching the supplied filters.

### Unity Catalog access and credentials

**User delegation SAS for Unity Catalog.**

Ray Data 2.53.0 supports user delegation shared access signatures (SAS) for Unity Catalog storage access. [User delegation SAS support](https://github.com/ray-project/ray/pull/59393)

**Credential providers for Unity Catalog reads.**

Ray Data 2.54.0 adds a credential-provider interface to `DatabricksUCDatasource` for supplying credentials to Unity Catalog reads. [Datasource change](https://github.com/ray-project/ray/pull/60457)

**Unity Catalog reads and writes (2.57.0).**

Ray Data reader functions accept a `Catalog` implementation such as `UnityCatalog`. Unity Catalog also supports writes for Parquet and Iceberg tables.

**Unity Catalog credentials for AWS Parquet reads (2026-11-ray-release-notes).**

Parquet reads through Unity Catalog on AWS now require `region`. Ray Data keeps the catalog-issued AWS credentials out of the process environment, preserving the job's AWS identity for operations on other buckets.

### Parameterized SQL reads (2.54.0)

Pass query bindings to `ray.data.read_sql()` with `sql_params`, using the database driver's placeholder syntax.

```python
import sqlite3

import ray

dataset = ray.data.read_sql(
    "SELECT ? AS id",
    lambda: sqlite3.connect(":memory:"),
    sql_params=(42,),
)
```

### Zarr and LeRobot readers

**Zarr and LeRobot readers (2.57.0).**

Use `ray.data.read_zarr()` for Zarr datasets and `ray.data.read_lerobot()` for LeRobot v3 datasets.

**LeRobot temporal windows (2.58.0).**

Pass `delta_timestamps` to `ray.data.read_lerobot()` to read samples in temporal windows around each row's timestamp.

### Turbopuffer datasink

Ray Data 2.55.0 adds `TurbopufferDatasink` as a destination for dataset writes. [Datasink change](https://github.com/ray-project/ray/pull/58910)

## Expressions, aggregations, and preprocessing

### Compute expressions and callable UDFs

**Datetime expressions (2.53.0).**

Ray Data compute expressions now support datetime operations.

**Expressions in grouped column transforms (2.53.0).**

Grouped `with_column` operations now accept Ray Data expressions.

**Ray Data compute expressions (2.54.0).**

Compute expressions support list operations, fixed-size arrays, string padding, logarithms, trigonometry, arithmetic, and rounding. `UDFExpr` also accepts callable classes.

**Ray Data expression types and generators (2.55.0).**

Expressions can generate random values and UUIDs with `random()` and `uuid()`, cast values, and operate on map-typed columns.

**Struct expressions (2.56.0-2.57.0).**

Ray Data compute expressions now support Arrow struct columns.

**Custom column expression functions.**

Decorate a vectorized function with `ray.data.expressions.udf` and declare its output type with `return_dtype`. The function receives a PyArrow array per input column, and the resulting expression can be passed to `with_column()`.

```python
import pyarrow.compute as pc
import ray
from ray.data.datatype import DataType
from ray.data.expressions import col, udf


@udf(return_dtype=DataType.string())
def format_name(first, last):
    return pc.binary_join_element_wise(first, last, " ")


ds = ray.data.from_items([{"first": "Ada", "last": "Lovelace"}])
ds.with_column("full_name", format_name(col("first"), col("last"))).show()
```

### Ray Data expression filters (2.56.0)

`Dataset.filter(expr=..., compute=...)` now honors the compute strategy for expression filters. The `concurrency` parameter is deprecated.

### Filesystems for download expressions

In Ray 2.54.0, pass `filesystem=` to a Ray Data download expression to use a specific filesystem. Ray 2.56.0 also adds an asynchronous `obstore` backend for the download operator. [Filesystem argument](https://github.com/ray-project/ray/pull/60677) · [Download backend](https://github.com/ray-project/ray/pull/61735)

### Aggregation input types and operations

**Non-string approximate top-k aggregation (2.53.0).**

`ApproximateTopK` now accepts non-string items.

**List and distinct-count aggregations (2.54.0).**

Use `AsList` to collect values into a list and `CountDistinct` to count unique values in a Ray Data aggregation.

**List columns in Unique aggregations.**

Ray Data 2.53.0 supports list-typed input columns in the `Unique` aggregator. [List type support](https://github.com/ray-project/ray/pull/58916)

### Hash Shuffle V2

**Hash Shuffle V2 opt-in (2.57.0).**

Ray Data's environment-gated Hash Shuffle V2 supports `Dataset.join()` and reducer-specific Ray remote arguments. Its intermediate shards can spill from the object store under memory pressure.

**Hash Shuffle V2 for aggregations (2.58.0).**

Hash Shuffle V2 is now a selectable Ray Data shuffle strategy and supports aggregations. Ray Data exposes the map-task input size target in `DataContext` via `RAY_DATA_HASH_SHUFFLE_MAP_TASK_TARGET_INPUT_BYTES`.

### GPU shuffle, aggregation, and cuDF batches

**GPU shuffle (2.55.0).**

Ray Data supports GPU shuffle with `rapidsmpf` 26.2. GPU stages can also autoscale.

**GPU shuffle dependency compatibility.**

Ray Data 2.57.0 supports `rapidsmpf` 26.4.0 for GPU shuffle. [Dependency support](https://github.com/ray-project/ray/pull/64324)

**GPU aggregation (2.56.0-2.57.0).**

Ray Data's `Aggregate` operator can execute on GPU.

**cuDF batches (2.55.0).**

Pass `batch_format="cudf"` to work with cuDF batches in GPU transforms.

```python
dataset.map_batches(transform, batch_format="cudf")
```

### Monotonically increasing row IDs

Ray Data 2.55.0 can generate monotonically increasing IDs for dataset rows. [ID generation](https://github.com/ray-project/ray/pull/59290)

### Arrow input for preprocessors

Ray Data 2.54.0 adds Arrow-based transformations for preprocessors, including `StandardScaler` and `OneHotEncoder`. [StandardScaler](https://github.com/ray-project/ray/pull/59906) · [OneHotEncoder](https://github.com/ray-project/ray/pull/59890)

### One-hot category limits

In Ray Data 2.55.0, `OneHotEncoder(max_categories=...)` selects the most frequent categories across the whole dataset. [Category selection](https://github.com/ray-project/ray/pull/60790)

## Tensors, pandas conversion, and training iterators

### Ray Data tensor formats (2.55.0)

Ray Data supports Arrow's native fixed-shape tensor type and can write tensor columns to TFRecord files.

### Null tensor rows (2026-11-ray-release-notes)

Ray Data returns Python `None` for null tensor rows and can merge blocks containing those rows.

### Schema unification with nested nulls (2026-11-ray-release-notes)

Ray Data can unify a nested field that is null in one block and a struct in another. Unifying a list type with `null` preserves the list type.

### Arrow-backed pandas conversion

**Arrow-backed pandas conversion (2.56.0).**

Ray Data conversion can now produce Arrow-backed pandas dtypes. Starting in 2.56.1, restore the previous conversion behavior by setting `ray.data.DataContext.get_current().enable_arrow_backed_pandas_conversion = False` before converting, or by disabling `RAY_DATA_ENABLE_ARROW_BACKED_PANDAS_CONVERSION`.

**Arrow null columns in pandas conversion.**

Ray Data 2.58.0 skips Arrow-backed conversion for null-typed columns in `to_pandas()`. Code that checks for `null[pyarrow]` needs to account for the new conversion behavior. [Null column conversion](https://github.com/ray-project/ray/pull/65187)

**Nested nulls in Arrow-backed pandas conversion (2026-11-ray-release-notes).**

Arrow-backed `Dataset.to_pandas()` preserves every element of nested-null columns such as `list<null>`, including the full length of each list.

### JAX batches (2.56.0)

Use `iter_jax_batches()` on a Ray Data iterator to feed batches to a JAX training loop, including inside a `JaxTrainer` training function.

### Custom Torch collation and devices (2.58.0)

`iter_torch_batches()` accepts a custom `collate_fn` together with an explicit `device`.

## Batch inference

### Ray Data Torch inference (2.58.0)

Ray Data now has a Torch inference API for running PyTorch models over datasets. [API change](https://github.com/ray-project/ray/pull/65157)

### Continuation after errors and output schema

**Batch inference error handling (2.53.0).**

Batch inference supports `should_continue_on_error` to control whether processing continues after an error.

**Error handling in Serve-backed batch inference (2.54.0).**

`ServeDeploymentStage` honors `should_continue_on_error`. Ray LLM uses a common output schema for successful and failed rows.

### Pretokenized batch inference input (2.54.0)

`vLLMEngineStage` accepts `tokenized_prompt` on its own, making `prompt` optional when token IDs are supplied.

### Batch inference request timeouts (2.57.0)

Set `request_timeout_s` on `ServeDeploymentProcessor` to bound the wait for a Serve deployment to respond.

### Batch LLM stage migration (2.57.0)

Use `apply_chat_template_stage`, `tokenize_stage`, and `detokenize_stage` in place of the corresponding unsuffixed helpers. Ray removes `PrepareImageStage` and deprecates the `image` row column.

### Vision preprocessing and postprocessing

The Ray Data 2.53.0 documentation exposes `vision_preprocess` and `vision_postprocess` for vision-language model pipelines. [Vision processing guidance](https://github.com/ray-project/ray/pull/59012)

### Batch inference metrics

Ray Data LLM 2.55.0 exports vLLM metrics and provides a Grafana dashboard for batch inference. [Metrics export](https://github.com/ray-project/ray/pull/60385)

## Logs and execution metrics

### Ray Data log level (2.56.0-2.57.0)

Set `RAY_DATA_LOG_LEVEL` to change the verbosity of Ray Data logs.

```sh
export RAY_DATA_LOG_LEVEL=DEBUG
```

### Ray Data logs on Windows

Ray Data 2.55.0 defaults to UTF-8 for log encoding on Windows. [Encoding default](https://github.com/ray-project/ray/pull/61143)

### Ray Data batch iteration metrics

The Ray Data 2.53.0 dashboard shows `time_to_first_batch` and `get_ref_bundles`. Iteration statistics also include `iter_prefetched_bytes` for tracking prefetched data. [Dashboard metrics](https://github.com/ray-project/ray/pull/58912) · [Prefetch statistics](https://github.com/ray-project/ray/pull/58900)

### Dataset iteration metrics by split

Ray Data 2.57.0 exposes iteration metrics per dataset split, so consumers of a split dataset can be monitored separately. [Split metrics](https://github.com/ray-project/ray/pull/64608)

### Ray Data object locality statistics

Ray Data 2.53.0 reports zero as the default for object locality statistics. Monitoring that checked for the previous default of `-1` should check for zero. [Object locality default](https://github.com/ray-project/ray/pull/58754)
