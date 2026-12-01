# Structured Streaming and State

- [DStreams, receivers, and legacy connectors](#dstreams-receivers-and-legacy-connectors)
- [Declarative Pipelines and change data capture](#declarative-pipelines-and-change-data-capture)
- [Sources, sinks, triggers, and recovery](#sources-sinks-triggers-and-recovery)
- [Stateful operators, state stores, and checkpoints](#stateful-operators-state-stores-and-checkpoints)

## DStreams, receivers, and legacy connectors

### Binary file streams (1.3.0)

Use `StreamingContext.binaryRecordsStream` to read fixed-length binary records from a file stream. [SPARK-4969](https://issues.apache.org/jira/browse/SPARK-4969)

### Building Spark Streaming (0.7.3)

Spark Streaming builds can proceed when the Twitter4J repository is unreachable.

### Checkpointing with queueStream (1.5.0)

In 1.5.0, enabling checkpointing for a streaming context that uses `queueStream` raises an exception. The release notes schedule this validation change for reversal in 1.5.1.

### Custom streaming write-ahead logs (1.4.0)

Spark Streaming supports custom write-ahead log implementations through a pluggable interface. [SPARK-7056](https://issues.apache.org/jira/browse/SPARK-7056)

### DStream imports and output callbacks (0.9.0)

Move `DStream` and pair-stream imports to `org.apache.spark.streaming.dstream`. Replace `DStream.foreach` with `foreachRDD` to run a callback on each batch RDD.

```scala
import org.apache.spark.streaming.dstream.DStream

def printBatchSizes[A](stream: DStream[A]): Unit =
  stream.foreachRDD(rdd => println(rdd.count()))
```

### Flume event bodies over 1,020 bytes (0.9.2)

Spark Streaming now reads `SparkFlumeEvent` bodies larger than 1,020 bytes correctly. [SPARK-1916](https://issues.apache.org/jira/browse/SPARK-1916)

### Flume polling input (1.1.0)

Spark Streaming can poll Flume for events. The pull mode supports highly available ingestion. [SPARK-1729](https://issues.apache.org/jira/browse/SPARK-1729)

### Initial state for DStreams (1.3.0)

Pass an initial state RDD to `updateStateByKey` to start stateful processing with existing per-key values. [SPARK-3660](https://issues.apache.org/jira/browse/SPARK-3660)

### Kinesis credentials (1.4.0)

Spark Streaming can pass credentials to its Kinesis integration. [SPARK-5960](https://issues.apache.org/jira/browse/SPARK-5960)

### Kinesis producer record aggregation (1.6.0)

The Kinesis connector uses KCL 1.4.0 and automatically unpacks records aggregated by the Kinesis Producer Library. [SPARK-11198](https://issues.apache.org/jira/browse/SPARK-11198)

### Kinesis receiver message handlers (1.6.0)

Supply a message handler to transform incoming Kinesis records in the receiver before the stream stores the resulting values in memory. [SPARK-10891](https://issues.apache.org/jira/browse/SPARK-10891)

### Kinesis recovery without a write-ahead log (1.5.0)

The Kinesis receiver tracks sequence numbers in each batch and uses them to reread records during recovery. A receiver write-ahead log is no longer required for this. [SPARK-9215](https://issues.apache.org/jira/browse/SPARK-9215)

### Kinesis streaming input (1.1.0)

Spark Streaming can consume records from Amazon Kinesis as a stream input. [SPARK-1981](https://issues.apache.org/jira/browse/SPARK-1981)

### OAuth for Twitter streams (0.8.0)

Use OAuth credentials with the Spark Streaming Twitter input API.

### PySpark streaming connectors (1.5.0)

PySpark can read Kafka offsets from Direct Kafka streams and adds streaming input APIs for Kinesis, Flume, and MQTT. [SPARK-8389](https://issues.apache.org/jira/browse/SPARK-8389), [SPARK-8564](https://issues.apache.org/jira/browse/SPARK-8564), [SPARK-8378](https://issues.apache.org/jira/browse/SPARK-8378), [SPARK-5155](https://issues.apache.org/jira/browse/SPARK-5155)

### PySpark streaming listeners (1.6.0)

Use the Python streaming listener API to collect DStream batch statistics such as scheduling delay and batch processing time. [SPARK-6328](https://issues.apache.org/jira/browse/SPARK-6328)

### Python DStream inputs (1.2.0)

Python DStreams can read text files and text from sockets. Python support for Kafka and Flume inputs is slated for a later release. [SPARK-2377](https://issues.apache.org/jira/browse/SPARK-2377)

### Queue stream consumption (1.0.2)

With `oneAtATime = false`, `QueueInputDStream` removes the queued RDDs as it consumes them for the batch. [SPARK-2343](https://issues.apache.org/jira/browse/SPARK-2343)

### Receiver write-ahead logging (1.2.0)

Enable the optional receiver write-ahead log on a fault-tolerant filesystem such as HDFS to recover received data that was still unprocessed when the streaming driver restarted. [SPARK-3129](https://issues.apache.org/jira/browse/SPARK-3129), [Spark 1.2 streaming guide](https://spark.apache.org/docs/1.2.0/streaming-programming-guide.html)

### Removed DStream connectors (2.0.0)

Spark removes its Twitter, Akka, MQTT, and ZeroMQ connectors. Migrate DStreams that depend on them to another input source.

### Skipping existing files in a file stream (1.0.2)

With `newFilesOnly = true`, a file input stream skips files already present in the watched directory when the stream starts. [SPARK-2362](https://issues.apache.org/jira/browse/SPARK-2362)

### Socket receiver shutdown (1.2.1)

Calling `StreamingContext.stop()` now also stops the socket receiver. [SPARK-2892](https://issues.apache.org/jira/browse/SPARK-2892)

### Spark Streaming alpha (0.7.0)

The first Spark Streaming alpha provides Scala and Java APIs for operations such as sliding windows. Fault recovery provides exactly-once semantics for stream transformations. [Streaming programming guide](https://spark.apache.org/docs/0.7.0/streaming-programming-guide.html)

### Standalone streaming recovery (0.9.0)

With standalone high availability enabled, Spark can automatically recover a streaming application submitted with a cluster-hosted driver after a driver or master crash. [Standalone high availability](https://spark.apache.org/docs/0.9.0/spark-standalone.html#high-availability)

### Streaming backpressure (1.5.0)

Set `spark.streaming.backpressure.enabled=true` to enable experimental automatic rate control for receiver-based streams and Direct Kafka streams. [SPARK-7398](https://issues.apache.org/jira/browse/SPARK-7398)

### Streaming batch monitoring (0.9.0)

Use `org.apache.spark.streaming.scheduler.StreamingListener` to observe statistics for streaming computations. [StreamingListener API](https://spark.apache.org/docs/0.9.0/api/streaming/index.html#org.apache.spark.streaming.scheduler.StreamingListener)

### Streaming block replica placement (1.1.1)

Spark Streaming chooses peer executors as replica targets for received blocks and can continue replicating blocks when a target executor goes down. [SPARK-3495](https://issues.apache.org/jira/browse/SPARK-3495), [SPARK-3496](https://issues.apache.org/jira/browse/SPARK-3496)

### Streaming connector dependencies (0.9.0)

Add separate Maven modules for your Spark Streaming inputs, such as Twitter, Kafka, and Flume.

### Streaming context lifecycle (0.9.0)

Call `StreamingContext.awaitTermination()` to wait for shutdown and receive exceptions from the streaming computation. `StreamingContext.stop()` can stop streaming while keeping the underlying `SparkContext` available.

### Streaming receiver rate limit (1.0.2)

Spark Streaming supports capping a receiver's input rate to keep incoming data from overwhelming the application. [SPARK-1341](https://issues.apache.org/jira/browse/SPARK-1341)

### Streaming receiver retries (1.5.0)

Failed receivers are relaunched until the `StreamingContext` stops, independently of the Spark task-attempt limit.

### Streaming write-ahead log cleanup (1.2.1)

Spark Streaming removes obsolete write-ahead log files, reclaiming the space they use in long-running applications. [SPARK-5147](https://issues.apache.org/jira/browse/SPARK-5147)

### Streaming write-ahead log recovery (1.3.1)

Spark Streaming fixes a case where data could be lost during recovery from the write-ahead log. [SPARK-6222](http://issues.apache.org/jira/browse/SPARK-6222)

### Transforming and joining DStreams (0.8.1)

Use `transformWith` to apply an RDD transformation across two DStreams. For keyed streams, `rightOuterJoin` preserves records from the right stream that have no matching key on the left.

### Twitter streaming input API (0.7.3)

The Twitter input API for Spark Streaming changed incompatibly after Twitter disabled username and password authentication. Update applications that use the old receiver API.

## Declarative Pipelines and change data capture

### Auto CDC in Declarative Pipelines (4.2.0)

Use Auto CDC flows to apply incoming changes as SCD Type 1 upserts, maintaining the latest state of each key. The flow is available through the Python pipeline API and Spark Connect.

### Auto CDC per-flow configuration (2026-10-apache-spark-release-notes)

Pass `spark_confs` to `create_auto_cdc_flow` to supply Spark settings for the flow.

### Change data capture reads (4.2.0)

Read row-level changes from a CDC-capable Data Source V2 table in batch or streaming through the SQL `CHANGES` clause, the DataFrame API, or PySpark’s `changes()` API, including over Spark Connect. Streaming CDC reads also support `netChanges`.

### SCD Type 2 Auto CDC (2026-10-apache-spark-release-notes)

SCD Type 2 retains each key’s history in rows bounded by `__START_AT` and `__END_AT` and requires a target catalog that supports Data Source V2 row-level operations. Set `stored_as_scd_type=2` in Python or Spark Connect, with `track_history_column_list` to choose which columns trigger a new version.

### Spark Declarative Pipelines (4.1.0)

Define datasets and their queries in a declarative pipeline. Spark builds the dependency graph and manages execution order, checkpoints, and retries.

### SQL Auto CDC flows (2026-10-apache-spark-release-notes)

Define flows with `CREATE FLOW ... AS AUTO CDC INTO`. For Type 2 history, add `STORED AS SCD TYPE 2` and optionally `TRACK HISTORY ON` to select the tracked columns. [Declarative Pipelines](https://spark.apache.org/releases/spark-release-4-3-0.html#declarative-pipelines)

## Sources, sinks, triggers, and recovery

### Active session during streaming queries (3.1.2)

Structured Streaming sets the active `SparkSession` on the query execution thread to the session associated with the running query. Code that looks up the active session there uses the query’s session context. [SPARK-34482](https://issues.apache.org/jira/browse/SPARK-34482)

### Adaptive execution for stateless streaming (4.1-migration)

Adaptive Query Execution is enabled by default for stateless Structured Streaming queries. Set `spark.sql.adaptive.streaming.stateless.enabled=false` to restore the previous behavior for those queries.

### Admission control for streaming sources (3.0.0)

A custom Structured Streaming source can implement `SupportsAdmissionControl` and use the `ReadLimit` passed to `latestOffset` to bound the input to each micro-batch. [SPARK-30669](https://issues.apache.org/jira/browse/SPARK-30669)

### Arrow writes in Python streaming data sources (4.1.0)

A Python streaming data source can supply an Arrow writer to receive record batches for writes.

### AvailableNow with unsupported sources (4.0-migration)

A `Trigger.AvailableNow` streaming query falls back to single-batch execution if any source lacks AvailableNow support. All sources must support AvailableNow to use its multi-batch processing.

### Bypassing the streaming file sink log (3.2.0)

Set `spark.sql.streaming.fileStreamSink.metadata.ignored=true` to make file reads list files directly, bypassing the sink's `_spark_metadata` log of committed files. [SPARK-35565](https://issues.apache.org/jira/browse/SPARK-35565)

### Byte limits for file streaming triggers (4.0.0-update-2)

Set `maxBytesPerTrigger` on a streaming file reader to target a byte limit per micro-batch, as in `spark.readStream.option("maxBytesPerTrigger", 10485760).text(path)`. [SPARK-46641](https://issues.apache.org/jira/browse/SPARK-46641)

### Case-insensitive schemas in `foreachBatch` (3.0.3)

With `spark.sql.caseSensitive=false`, `foreachBatch` no longer throws `ArrayIndexOutOfBoundsException` due to case-insensitive schema handling. [SPARK-35096](https://issues.apache.org/jira/browse/SPARK-35096)

### Commit coordination for V2 streaming sinks (3.5.0)

Override `StreamingWrite.useCommitCoordinator()` to return `false` when a V2 streaming sink handles task commit coordination itself. [SPARK-42968](https://issues.apache.org/jira/browse/SPARK-42968)

### Compatibility with existing PySpark streaming listeners (3.5.1)

`StreamingQueryListener.onQueryIdle` is optional in PySpark. Existing listeners that implement the start, progress, and termination callbacks can still be instantiated without adding an idle callback. [SPARK-45631](https://issues.apache.org/jira/browse/SPARK-45631)

### Directories in streaming metadata logs (3.4.3)

Structured Streaming skips directories whose names match batch numbers when it looks for batch entries in a metadata log. [SPARK-46339](https://issues.apache.org/jira/browse/SPARK-46339)

### DISTINCT in Structured Streaming (3.0.1)

When validating a streaming `SELECT DISTINCT` query, Spark applies the aggregation rules for the query’s output mode. [SPARK-32456](https://issues.apache.org/jira/browse/SPARK-32456)

### File metadata in streaming batches (3.3.2)

A streaming source that exposes `_metadata` can resolve it even when its `getBatch` DataFrame contains multiple logical operators. Project it with `stream.select("_metadata")`. [SPARK-39404](https://issues.apache.org/jira/browse/SPARK-39404)

### Fixed-size streaming test batches (3.3.0)

`spark.readStream.format("rate-micro-batch").option("rowsPerBatch", 100).load()` generates 100 rows per micro-batch, so tests can rely on a fixed row count per batch. [SPARK-37062](https://issues.apache.org/jira/browse/SPARK-37062)

### Group timeouts in a micro-batch (3.2.2)

With `mapGroupsWithState` and `flatMapGroupsWithState`, new input takes precedence over a pending timeout for the same group in that micro-batch. [SPARK-38320](https://issues.apache.org/jira/browse/SPARK-38320)

### Idle events in streaming query listeners (3.5.0)

Implement `StreamingQueryListener.onQueryIdle(event)` to observe a running query while it waits for new data. [SPARK-43183](https://issues.apache.org/jira/browse/SPARK-43183)

### Job tags on streaming query starts (4.1.0-update-2)

The streaming listener's `QueryStartedEvent` includes Spark job tags, which listeners can use to correlate a query start with its tagged jobs. [SPARK-51981](https://issues.apache.org/jira/browse/SPARK-51981)

### Left outer joins between streams (2.4.6)

A Structured Streaming left outer join between two streams can produce inconsistent output in Spark 2.4.6. [SPARK-26154](https://issues.apache.org/jira/browse/SPARK-26154)

### Named streaming sources and sinks (4.2.0)

Use `DataStreamReader.name()` or SQL `IDENTIFIED BY` to keep source identities stable across checkpoint restarts when sources are added, removed, or reordered. A streaming sink can be named through `DataStreamWriter.name()`, with the name persisted in a V3 commit log.

### No-op streaming sink (3.0.0)

Use `events.writeStream.format("noop").option("checkpointLocation", "/tmp/noop-checkpoint").start()` to exercise a streaming query while discarding its output. [SPARK-26649](https://issues.apache.org/jira/browse/SPARK-26649)

### Relative streaming output paths (4.0-migration)

`DataStreamWriter` resolves relative output paths to absolute paths on the driver. Use an absolute path to avoid any dependency on the driver's working directory.

### Scala callback overloads for `foreachBatch` (3.0.0)

On Scala 2.12, an untyped lambda can be ambiguous between the Scala and Java `foreachBatch` overloads. Pass a callback with an explicit Scala function type. [SPARK-26132](https://issues.apache.org/jira/browse/SPARK-26132)

```scala
import org.apache.spark.sql.{Dataset, Row}

val showBatch: (Dataset[Row], Long) => Unit = (batch, _) => batch.show()
events.writeStream.foreachBatch(showBatch)
```

### Session in PySpark foreachBatch (3.3.2)

The callback's DataFrame carries the micro-batch's Spark session. Use `batch_df.sparkSession` when SQL inside the callback needs that session's settings. [SPARK-41379](https://issues.apache.org/jira/browse/SPARK-41379)

### Shuffle partitions for stateless streaming (4.1.0)

A stateless query can restart from its checkpoint with a different `spark.sql.shuffle.partitions` value.

### Simple streaming reader offsets (4.2-migration)

Spark raises `SIMPLE_STREAM_READER_OFFSET_DID_NOT_ADVANCE` when `SimpleDataSourceStreamReader.read()` returns a non-empty batch without advancing the end offset. Return an end offset greater than the start offset for each non-empty batch.

### Streaming Data Source V2 (2.3.0)

The experimental V2 connector API covers batch, micro-batch, and continuous execution for custom sources and sinks. Connector interfaces may change between releases.

### Streaming file sink retention (3.1.1)

Set `.option("retention", "7d")` on a streaming file writer to expire old entries from the sink’s metadata log. Readers that use the log can omit files from expired batches. [SPARK-27188](https://issues.apache.org/jira/browse/SPARK-27188)

### Streaming filter pruning

**3.5.4.** Structured Streaming skips the `PruneFilters` optimizer rule, so a filter that the rule would remove from a batch plan can remain in a streaming plan. [SPARK-49699](https://issues.apache.org/jira/browse/SPARK-49699)

**3.5.5-update-2.** Spark 3.5.5 deprecates the configuration introduced by the Structured Streaming `PruneFilters` change in 3.5.4 (SPARK-49699). [SPARK-51187](https://issues.apache.org/jira/browse/SPARK-51187)

### Streaming LIMIT output modes (2.4.0)

Structured Streaming accepts `LIMIT` in Append and Complete output modes. [SPARK-24662](https://issues.apache.org/jira/browse/SPARK-24662)

### Streaming termination error class (3.5.0)

Read `QueryTerminatedEvent.errorClassOnException` to classify a streaming failure when the underlying exception provides an error class. [SPARK-43482](https://issues.apache.org/jira/browse/SPARK-43482)

### Streaming trigger and output coverage (4.2.0)

PySpark supports the Structured Streaming real-time trigger, and Python streaming data source readers support admission control and `Trigger.AvailableNow`. Non-outer stream-stream joins can use Update output mode.

### Streaming trigger factories (3.0.0)

Replace the removed `org.apache.spark.sql.streaming.ProcessingTime` class with `Trigger.ProcessingTime`. Use `Trigger.Continuous` and `Trigger.Once` in place of the old `ContinuousTrigger` and `OneTimeTrigger` classes. [SPARK-28199](https://issues.apache.org/jira/browse/SPARK-28199)

### Structured Streaming file formats (2.1.0)

Structured Streaming adds support for Spark's file formats, including CSV output.

```scala
val query = events.writeStream.format("csv")
  .option("checkpointLocation", "/data/checkpoints/events")
  .start("/data/events")
```

### Structured Streaming in the History Server (3.2.2)

The History Server can display Structured Streaming query information when its store uses LevelDB. [SPARK-38056](https://issues.apache.org/jira/browse/SPARK-38056)

### Structured Streaming real-time mode (4.1.0)

Real-time mode is available for stateless Structured Streaming queries written in Scala.

### Structured Streaming runtime metrics (2.0.2)

Use the new runtime metrics to monitor experimental Structured Streaming queries while they run.

### Structured Streaming startup errors (2.1.0)

Check standard error for the cause when a Structured Streaming query fails to start.

### Structured Streaming status and progress (2.1.0)

Use `query.status` for the query's instantaneous state and `query.lastProgress` for the most recent progress report.

### Watermarks across multiple streams (2.4.0)

The default global watermark is the minimum across input streams. Set `spark.sql.streaming.multipleWatermarkPolicy=max` to use the fastest watermark, which can cause rows from slower inputs to be dropped as late. [SPARK-24730](https://issues.apache.org/jira/browse/SPARK-24730)

## Stateful operators, state stores, and checkpoints

### Avro-encoded streaming state evolution (4.0.0)

Use `spark.sql.streaming.stateStore.encodingFormat=avro` to enable schema evolution for `transformWithState` state variables.

### Chaining stateful streaming operators (3.4.0)

Append-mode streaming queries can chain supported stateful operators with late-record filtering at each operator. Set `spark.sql.streaming.statefulOperator.allowMultiple=false` to restore the previous late-record filtering behavior. [SPARK-40925](https://issues.apache.org/jira/browse/SPARK-40925)

### Checkpoint file manager for abortable streams (3.4.0)

For a filesystem that supports Hadoop's `Abortable` output streams, set `spark.sql.streaming.checkpointFileManagerClass=org.apache.spark.internal.io.cloud.AbortableStreamBasedCheckpointFileManager` with the Spark Hadoop cloud module available. This lets Structured Streaming abort an incomplete checkpoint file write. [SPARK-40039](https://issues.apache.org/jira/browse/SPARK-40039)

### Checkpoint retention for stale version files (4.0-migration)

`spark.sql.streaming.ratioExtraSpaceAllowedInCheckpoint` defaults to `0.3` and controls additional checkpoint space for stale version files awaiting batch deletion during maintenance. Set it to `0` to restore the earlier cleanup behavior.

### Closing RocksDB state-store iterators (4.0.1-update-2)

A RocksDB state-store iterator exposes `close()` for callers to release it when they finish reading, including when they stop before exhausting it. [SPARK-52989](https://issues.apache.org/jira/browse/SPARK-52989)

### Datetime timeouts in stateful pandas processing (3.4.4)

In `applyInPandasWithState`, `GroupState.setTimeoutTimestamp` correctly converts a Python `datetime.datetime` value to the event-time timeout timestamp. [SPARK-48934](https://issues.apache.org/jira/browse/SPARK-48934)

### Dropping event time after streaming deduplication (3.5.4)

A projection after `dropDuplicatesWithinWatermark` can omit the event-time column without causing `NoSuchElementException`. [SPARK-50492](https://issues.apache.org/jira/browse/SPARK-50492)

### Initial state for grouped stateful processing (3.2.0)

Pass a keyed `KeyValueGroupedDataset` as the initial state when calling Scala's `flatMapGroupsWithState`, as in `events.flatMapGroupsWithState(OutputMode.Append(), GroupStateTimeout.NoTimeout(), initialState)(update)`. The overload works with streaming and batch input. [SPARK-35896](https://issues.apache.org/jira/browse/SPARK-35896), [SPARK-36132](https://issues.apache.org/jira/browse/SPARK-36132)

### Inspecting map and list state (4.0.0-update-2)

The `statestore` reader can select a `transformWithState` map or list state variable by name. Use `spark.read.format("statestore").option("stateVarName", "sessions").option("flattenCollectionTypes", True).load(checkpoint_dir)` to return separate rows for entries in that collection. [SPARK-49191](https://issues.apache.org/jira/browse/SPARK-49191), [SPARK-49467](https://issues.apache.org/jira/browse/SPARK-49467), [SPARK-49630](https://issues.apache.org/jira/browse/SPARK-49630)

### Leftover state when starting a streaming query (4.1.0-update-2)

Spark rejects the start of a new streaming query if the checkpoint already contains a nonempty state directory. Use a fresh checkpoint directory for a new query. [SPARK-53103](https://issues.apache.org/jira/browse/SPARK-53103)

### Missing streaming checkpoint metadata (4.2-migration)

Restarting a query with missing checkpoint metadata fails with `STREAMING_CHECKPOINT_MISSING_METADATA_FILE` when an offset or commit log contains data. Restore the metadata file or use a new checkpoint location.

Set `spark.sql.streaming.checkpoint.verifyMetadataExists.enabled=false` to restore automatic query ID generation in this case, which can duplicate data in exactly-once sinks.

### Nested Python value state (4.0.1)

A Python stateful processor can use nested structs in a value-state schema. In `init`, declare one with `handle.getValueState("counts", "totals STRUCT<seen: BIGINT, kept: BIGINT>")`.

### Null first columns in stateful pandas output (3.4.2)

`applyInPandasWithState` preserves output rows whose first column is null, so a nullable field can be first in the declared output schema. [SPARK-44464](https://issues.apache.org/jira/browse/SPARK-44464)

### Python row-based stateful processing (4.1.0)

PySpark exposes a row-based `transformWithState` API alongside the pandas-based API. Spark Connect also adds `transformWithState` support.

### Reading streaming state (4.1.0)

The state data source can read checkpoint format v2 and stream-stream join state that uses virtual column families.

### Reading v1 state-store changelogs (4.0.1-update-2)

Spark can read v1 state-store changelog entries that previously failed with `NumberFormatException`. [SPARK-52553](https://issues.apache.org/jira/browse/SPARK-52553)

### Restarting streaming deduplication (3.0.0)

A streaming query with `dropDuplicates` may fail to restart on Spark 3.0.0 from a checkpoint written by Spark 2.x. The release notes target 3.0.1 for the fix. [SPARK-31990](https://issues.apache.org/jira/browse/SPARK-31990)

### RocksDB state-store write buffers (3.5.0)

With the RocksDB state-store provider, set `spark.sql.streaming.stateStore.rocksdb.writeBufferSizeMB` for the size of each write buffer and `spark.sql.streaming.stateStore.rocksdb.maxWriteBufferNumber` for the number of buffers RocksDB can maintain. [SPARK-42819](https://issues.apache.org/jira/browse/SPARK-42819)

### Scala visibility of `transformWithState` (4.0.1-update-2)

Scala application code outside `org.apache.spark.sql` can access the `transformWithState` API types that were previously scoped to that package. [SPARK-52329](https://issues.apache.org/jira/browse/SPARK-52329)

### State commits with foreachBatch (4.1.0)

Spark raises an error if a stateful micro-batch ends without committing its state stores. A `foreachBatch` callback must fully consume the batch output so the stores can commit.

### State store inspection (4.0.0)

Read checkpoint operator metadata with `spark.read.format("state-metadata").load(checkpoint_dir)` and stored values with `spark.read.format("statestore").load(checkpoint_dir)`. The state reader supports a change feed and accepts `snapshotStartBatchId` with `snapshotPartitionId` to start replay from a snapshot for a single partition.

### State store snapshot recovery (4.2.0)

The state store can repair snapshots automatically and detect row corruption through checksums. For RocksDB and HDFS providers, forcing a snapshot on a subsequent commit when snapshot uploads lag is enabled by default.

### Stateful DStream transformations (1.6.0)

Use `mapWithState` to maintain state across batches for each key in a DStream. It supersedes `updateStateByKey` for stateful processing. [SPARK-2629](https://issues.apache.org/jira/browse/SPARK-2629)

### Stateful processing in batch and streaming (4.0.0)

`transformWithState` and PySpark’s `transformWithStateInPandas` support batch queries. In streaming queries, other stateful operators can follow the transform.

### Stateful streaming during idle triggers (2.4.0)

A stateful micro-batch query can emit results or expire state during a trigger with no new input rows. The behavior applies to operations such as stream-stream joins, aggregations, deduplication, and `mapGroupsWithState`. [SPARK-24156](https://issues.apache.org/jira/browse/SPARK-24156)

### Stateful Structured Streaming Real-Time Mode (2026-10-apache-spark-release-notes)

Real-Time Mode now supports streaming aggregations, `dropDuplicates`, Scala and Java `transformWithState`, and asynchronous progress tracking. Provision enough task slots for the stages that run concurrently, since Spark rejects the stage group if it cannot schedule the group together.

### Streaming deduplication checkpoint schemas (3.2.2)

On restart, streaming deduplication limits state schema validation to the stored key schema. A change to the value schema alone can pass this check. [SPARK-39650](https://issues.apache.org/jira/browse/SPARK-39650)

### Streaming state cleanup (1.0.0)

Spark Streaming automatically cleans up state for long-running jobs.

### Streaming state schema on restart (3.1.1)

Structured Streaming checks the stored state schema when a query restarts from a checkpoint. Changing the state schema incompatibly requires a fresh checkpoint. [SPARK-27237](https://issues.apache.org/jira/browse/SPARK-27237), [SPARK-31894](https://issues.apache.org/jira/browse/SPARK-31894)

### Streaming state store compression (3.1.1)

Use `spark.sql.streaming.stateStore.compression.codec` to choose the codec for the file-backed state store, for example `--conf spark.sql.streaming.stateStore.compression.codec=zstd`. [SPARK-33263](https://issues.apache.org/jira/browse/SPARK-33263)
