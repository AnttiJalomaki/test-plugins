# Structured Streaming and state

Guidance is grouped by task. Each attribution identifies the source batch for that behavior.

## Contents

- [Real-Time Mode, triggers, and admission control](#real-time-mode-triggers-and-admission-control)
- [Stateful operators, state stores, and state inspection](#stateful-operators-state-stores-and-state-inspection)
- [Checkpoints, recovery, logs, and source identities](#checkpoints-recovery-logs-and-source-identities)
- [Kafka, Kinesis, Flume, Twitter, and source integration](#kafka-kinesis-flume-twitter-and-source-integration)
- [Query plans, output modes, and streaming APIs](#query-plans-output-modes-and-streaming-apis)

## Real-Time Mode, triggers, and admission control

### Admission control for streaming sources

*Attribution: `3.0.0`.*

A custom Structured Streaming source can implement `SupportsAdmissionControl` and use the `ReadLimit` passed to `latestOffset` to bound the input to each micro-batch. [SPARK-30669](https://issues.apache.org/jira/browse/SPARK-30669)

### AvailableNow with unsupported sources

*Attribution: `4.0-migration`.*

A `Trigger.AvailableNow` streaming query falls back to single-batch execution if any source lacks AvailableNow support. All sources must support AvailableNow to use its multi-batch processing.

### Byte limits for file streaming triggers

*Attribution: `4.0.0-update-2`.*

Set `maxBytesPerTrigger` on a streaming file reader to target a byte limit per micro-batch, as in `spark.readStream.option("maxBytesPerTrigger", 10485760).text(path)`. [SPARK-46641](https://issues.apache.org/jira/browse/SPARK-46641)

### Kafka AvailableNow restart recovery

*Attribution: `3.5.7`.*

A Kafka streaming query using `Trigger.AvailableNow` can resume from its checkpoint and retry an uncommitted batch after a restart.

### Minimum Kafka records per streaming trigger

*Attribution: `3.2.0`.*

Set `.option("minOffsetsPerTrigger", "1000")` to let the Kafka source wait for at least 1,000 offsets before triggering a batch. `maxTriggerDelay` bounds the wait when data is arriving slowly. [SPARK-35312](https://issues.apache.org/jira/browse/SPARK-35312)

### Stateful streaming during idle triggers

*Attribution: `2.4.0`.*

A stateful micro-batch query can emit results or expire state during a trigger with no new input rows. The behavior applies to operations such as stream-stream joins, aggregations, deduplication, and `mapGroupsWithState`. [SPARK-24156](https://issues.apache.org/jira/browse/SPARK-24156)

### Stateful Structured Streaming Real-Time Mode

*Attribution: `2026-10-apache-spark-release-notes`.*

Real-Time Mode now supports streaming aggregations, `dropDuplicates`, Scala and Java `transformWithState`, and asynchronous progress tracking. Provision enough task slots for the stages that run concurrently, since Spark rejects the stage group if it cannot schedule the group together.

### Streaming backpressure

*Attribution: `1.5.0`.*

Set `spark.streaming.backpressure.enabled=true` to enable experimental automatic rate control for receiver-based streams and Direct Kafka streams. [SPARK-7398](https://issues.apache.org/jira/browse/SPARK-7398)

### Streaming receiver rate limit

*Attribution: `1.0.2`.*

Spark Streaming supports capping a receiver's input rate to keep incoming data from overwhelming the application. [SPARK-1341](https://issues.apache.org/jira/browse/SPARK-1341)

### Streaming trigger and output coverage

*Attribution: `4.2.0`.*

PySpark supports the Structured Streaming real-time trigger, and Python streaming data source readers support admission control and `Trigger.AvailableNow`. Non-outer stream-stream joins can use Update output mode.

### Streaming trigger factories

*Attribution: `3.0.0`.*

Replace the removed `org.apache.spark.sql.streaming.ProcessingTime` class with `Trigger.ProcessingTime`. Use `Trigger.Continuous` and `Trigger.Once` in place of the old `ContinuousTrigger` and `OneTimeTrigger` classes. [SPARK-28199](https://issues.apache.org/jira/browse/SPARK-28199)

### Structured Streaming real-time mode

*Attribution: `4.1.0`.*

Real-time mode is available for stateless Structured Streaming queries written in Scala.


## Stateful operators, state stores, and state inspection

### Adaptive execution for stateless streaming

*Attribution: `4.1-migration`.*

Adaptive Query Execution is enabled by default for stateless Structured Streaming queries. Set `spark.sql.adaptive.streaming.stateless.enabled=false` to restore the previous behavior for those queries.

### Avro-encoded streaming state evolution

*Attribution: `4.0.0`.*

Use `spark.sql.streaming.stateStore.encodingFormat=avro` to enable schema evolution for `transformWithState` state variables.

### Case-insensitive schemas in `foreachBatch`

*Attribution: `3.0.3`.*

With `spark.sql.caseSensitive=false`, `foreachBatch` no longer throws `ArrayIndexOutOfBoundsException` due to case-insensitive schema handling. [SPARK-35096](https://issues.apache.org/jira/browse/SPARK-35096)

### Chaining stateful streaming operators

*Attribution: `3.4.0`.*

Append-mode streaming queries can chain supported stateful operators with late-record filtering at each operator. Set `spark.sql.streaming.statefulOperator.allowMultiple=false` to restore the previous late-record filtering behavior. [SPARK-40925](https://issues.apache.org/jira/browse/SPARK-40925)

### Closing RocksDB state-store iterators

*Attribution: `4.0.1-update-2`.*

A RocksDB state-store iterator exposes `close()` for callers to release it when they finish reading, including when they stop before exhausting it. [SPARK-52989](https://issues.apache.org/jira/browse/SPARK-52989)

### Datetime timeouts in stateful pandas processing

*Attribution: `3.4.4`.*

In `applyInPandasWithState`, `GroupState.setTimeoutTimestamp` correctly converts a Python `datetime.datetime` value to the event-time timeout timestamp. [SPARK-48934](https://issues.apache.org/jira/browse/SPARK-48934)

### Dropping event time after streaming deduplication

*Attribution: `3.5.4`.*

A projection after `dropDuplicatesWithinWatermark` can omit the event-time column without causing `NoSuchElementException`. [SPARK-50492](https://issues.apache.org/jira/browse/SPARK-50492)

### Group timeouts in a micro-batch

*Attribution: `3.2.2`.*

With `mapGroupsWithState` and `flatMapGroupsWithState`, new input takes precedence over a pending timeout for the same group in that micro-batch. [SPARK-38320](https://issues.apache.org/jira/browse/SPARK-38320)

### Initial state for DStreams

*Attribution: `1.3.0`.*

Pass an initial state RDD to `updateStateByKey` to start stateful processing with existing per-key values. [SPARK-3660](https://issues.apache.org/jira/browse/SPARK-3660)

### Initial state for grouped stateful processing

*Attribution: `3.2.0`.*

Pass a keyed `KeyValueGroupedDataset` as the initial state when calling Scala's `flatMapGroupsWithState`, as in `events.flatMapGroupsWithState(OutputMode.Append(), GroupStateTimeout.NoTimeout(), initialState)(update)`. The overload works with streaming and batch input. [SPARK-35896](https://issues.apache.org/jira/browse/SPARK-35896), [SPARK-36132](https://issues.apache.org/jira/browse/SPARK-36132)

### Inspecting map and list state

*Attribution: `4.0.0-update-2`.*

The `statestore` reader can select a `transformWithState` map or list state variable by name. Use `spark.read.format("statestore").option("stateVarName", "sessions").option("flattenCollectionTypes", True).load(checkpoint_dir)` to return separate rows for entries in that collection. [SPARK-49191](https://issues.apache.org/jira/browse/SPARK-49191), [SPARK-49467](https://issues.apache.org/jira/browse/SPARK-49467), [SPARK-49630](https://issues.apache.org/jira/browse/SPARK-49630)

### Leftover state when starting a streaming query

*Attribution: `4.1.0-update-2`.*

Spark rejects the start of a new streaming query if the checkpoint already contains a nonempty state directory. Use a fresh checkpoint directory for a new query. [SPARK-53103](https://issues.apache.org/jira/browse/SPARK-53103)

### Nested Python value state

*Attribution: `4.0.1`.*

A Python stateful processor can use nested structs in a value-state schema. In `init`, declare one with `handle.getValueState("counts", "totals STRUCT<seen: BIGINT, kept: BIGINT>")`.

### Null first columns in stateful pandas output

*Attribution: `3.4.2`.*

`applyInPandasWithState` preserves output rows whose first column is null, so a nullable field can be first in the declared output schema. [SPARK-44464](https://issues.apache.org/jira/browse/SPARK-44464)

### Python row-based stateful processing

*Attribution: `4.1.0`.*

PySpark exposes a row-based `transformWithState` API alongside the pandas-based API. Spark Connect also adds `transformWithState` support.

### Reading streaming state

*Attribution: `4.1.0`.*

The state data source can read checkpoint format v2 and stream-stream join state that uses virtual column families.

### Reading v1 state-store changelogs

*Attribution: `4.0.1-update-2`.*

Spark can read v1 state-store changelog entries that previously failed with `NumberFormatException`. [SPARK-52553](https://issues.apache.org/jira/browse/SPARK-52553)

### Restarting streaming deduplication

*Attribution: `3.0.0`.*

A streaming query with `dropDuplicates` may fail to restart on Spark 3.0.0 from a checkpoint written by Spark 2.x. The release notes target 3.0.1 for the fix. [SPARK-31990](https://issues.apache.org/jira/browse/SPARK-31990)

### RocksDB state-store write buffers

*Attribution: `3.5.0`.*

With the RocksDB state-store provider, set `spark.sql.streaming.stateStore.rocksdb.writeBufferSizeMB` for the size of each write buffer and `spark.sql.streaming.stateStore.rocksdb.maxWriteBufferNumber` for the number of buffers RocksDB can maintain. [SPARK-42819](https://issues.apache.org/jira/browse/SPARK-42819)

### Scala callback overloads for `foreachBatch`

*Attribution: `3.0.0`.*

On Scala 2.12, an untyped lambda can be ambiguous between the Scala and Java `foreachBatch` overloads. Pass a callback with an explicit Scala function type. [SPARK-26132](https://issues.apache.org/jira/browse/SPARK-26132)

```scala
import org.apache.spark.sql.{Dataset, Row}

val showBatch: (Dataset[Row], Long) => Unit = (batch, _) => batch.show()
events.writeStream.foreachBatch(showBatch)
```

### Scala visibility of `transformWithState`

*Attribution: `4.0.1-update-2`.*

Scala application code outside `org.apache.spark.sql` can access the `transformWithState` API types that were previously scoped to that package. [SPARK-52329](https://issues.apache.org/jira/browse/SPARK-52329)

### Session in PySpark foreachBatch

*Attribution: `3.3.2`.*

The callback's DataFrame carries the micro-batch's Spark session. Use `batch_df.sparkSession` when SQL inside the callback needs that session's settings. [SPARK-41379](https://issues.apache.org/jira/browse/SPARK-41379)

### Shuffle partitions for stateless streaming

*Attribution: `4.1.0`.*

A stateless query can restart from its checkpoint with a different `spark.sql.shuffle.partitions` value.

### State commits with foreachBatch

*Attribution: `4.1.0`.*

Spark raises an error if a stateful micro-batch ends without committing its state stores. A `foreachBatch` callback must fully consume the batch output so the stores can commit.

### State store inspection

*Attribution: `4.0.0`.*

Read checkpoint operator metadata with `spark.read.format("state-metadata").load(checkpoint_dir)` and stored values with `spark.read.format("statestore").load(checkpoint_dir)`. The state reader supports a change feed and accepts `snapshotStartBatchId` with `snapshotPartitionId` to start replay from a snapshot for a single partition.

### State store snapshot recovery

*Attribution: `4.2.0`.*

The state store can repair snapshots automatically and detect row corruption through checksums. For RocksDB and HDFS providers, forcing a snapshot on a subsequent commit when snapshot uploads lag is enabled by default.

### Stateful DStream transformations

*Attribution: `1.6.0`.*

Use `mapWithState` to maintain state across batches for each key in a DStream. It supersedes `updateStateByKey` for stateful processing. [SPARK-2629](https://issues.apache.org/jira/browse/SPARK-2629)

### Stateful processing in batch and streaming

*Attribution: `4.0.0`.*

`transformWithState` and PySpark’s `transformWithStateInPandas` support batch queries. In streaming queries, other stateful operators can follow the transform.

### Streaming deduplication checkpoint schemas

*Attribution: `3.2.2`.*

On restart, streaming deduplication limits state schema validation to the stored key schema. A change to the value schema alone can pass this check. [SPARK-39650](https://issues.apache.org/jira/browse/SPARK-39650)

### Streaming state cleanup

*Attribution: `1.0.0`.*

Spark Streaming automatically cleans up state for long-running jobs.

### Streaming state schema on restart

*Attribution: `3.1.1`.*

Structured Streaming checks the stored state schema when a query restarts from a checkpoint. Changing the state schema incompatibly requires a fresh checkpoint. [SPARK-27237](https://issues.apache.org/jira/browse/SPARK-27237), [SPARK-31894](https://issues.apache.org/jira/browse/SPARK-31894)

### Streaming state store compression

*Attribution: `3.1.1`.*

Use `spark.sql.streaming.stateStore.compression.codec` to choose the codec for the file-backed state store, for example `--conf spark.sql.streaming.stateStore.compression.codec=zstd`. [SPARK-33263](https://issues.apache.org/jira/browse/SPARK-33263)

### Watermarks across multiple streams

*Attribution: `2.4.0`.*

The default global watermark is the minimum across input streams. Set `spark.sql.streaming.multipleWatermarkPolicy=max` to use the fastest watermark, which can cause rows from slower inputs to be dropped as late. [SPARK-24730](https://issues.apache.org/jira/browse/SPARK-24730)


## Checkpoints, recovery, logs, and source identities

### Bypassing the streaming file sink log

*Attribution: `3.2.0`.*

Set `spark.sql.streaming.fileStreamSink.metadata.ignored=true` to make file reads list files directly, bypassing the sink's `_spark_metadata` log of committed files. [SPARK-35565](https://issues.apache.org/jira/browse/SPARK-35565)

### Checkpoint file manager for abortable streams

*Attribution: `3.4.0`.*

For a filesystem that supports Hadoop's `Abortable` output streams, set `spark.sql.streaming.checkpointFileManagerClass=org.apache.spark.internal.io.cloud.AbortableStreamBasedCheckpointFileManager` with the Spark Hadoop cloud module available. This lets Structured Streaming abort an incomplete checkpoint file write. [SPARK-40039](https://issues.apache.org/jira/browse/SPARK-40039)

### Checkpoint retention for stale version files

*Attribution: `4.0-migration`.*

`spark.sql.streaming.ratioExtraSpaceAllowedInCheckpoint` defaults to `0.3` and controls additional checkpoint space for stale version files awaiting batch deletion during maintenance. Set it to `0` to restore the earlier cleanup behavior.

### Checkpointing with queueStream

*Attribution: `1.5.0`.*

In 1.5.0, enabling checkpointing for a streaming context that uses `queueStream` raises an exception. The release notes schedule this validation change for reversal in 1.5.1.

### Custom streaming write-ahead logs

*Attribution: `1.4.0`.*

Spark Streaming supports custom write-ahead log implementations through a pluggable interface. [SPARK-7056](https://issues.apache.org/jira/browse/SPARK-7056)

### Directories in streaming metadata logs

*Attribution: `3.4.3`.*

Structured Streaming skips directories whose names match batch numbers when it looks for batch entries in a metadata log. [SPARK-46339](https://issues.apache.org/jira/browse/SPARK-46339)

### Kinesis recovery without a write-ahead log

*Attribution: `1.5.0`.*

The Kinesis receiver tracks sequence numbers in each batch and uses them to reread records during recovery. A receiver write-ahead log is no longer required for this. [SPARK-9215](https://issues.apache.org/jira/browse/SPARK-9215)

### Missing streaming checkpoint metadata

*Attribution: `4.2-migration`.*

Restarting a query with missing checkpoint metadata fails with `STREAMING_CHECKPOINT_MISSING_METADATA_FILE` when an offset or commit log contains data. Restore the metadata file or use a new checkpoint location.

Set `spark.sql.streaming.checkpoint.verifyMetadataExists.enabled=false` to restore automatic query ID generation in this case, which can duplicate data in exactly-once sinks.

### Named streaming sources and sinks

*Attribution: `4.2.0`.*

Use `DataStreamReader.name()` or SQL `IDENTIFIED BY` to keep source identities stable across checkpoint restarts when sources are added, removed, or reordered. A streaming sink can be named through `DataStreamWriter.name()`, with the name persisted in a V3 commit log.

### Receiver write-ahead logging

*Attribution: `1.2.0`.*

Enable the optional receiver write-ahead log on a fault-tolerant filesystem such as HDFS to recover received data that was still unprocessed when the streaming driver restarted. [SPARK-3129](https://issues.apache.org/jira/browse/SPARK-3129), [Spark 1.2 streaming guide](https://spark.apache.org/docs/1.2.0/streaming-programming-guide.html)

### Standalone streaming recovery

*Attribution: `0.9.0`.*

With standalone high availability enabled, Spark can automatically recover a streaming application submitted with a cluster-hosted driver after a driver or master crash. [Standalone high availability](https://spark.apache.org/docs/0.9.0/spark-standalone.html#high-availability)

### Streaming file sink retention

*Attribution: `3.1.1`.*

Set `.option("retention", "7d")` on a streaming file writer to expire old entries from the sink’s metadata log. Readers that use the log can omit files from expired batches. [SPARK-27188](https://issues.apache.org/jira/browse/SPARK-27188)

### Streaming write-ahead log cleanup

*Attribution: `1.2.1`.*

Spark Streaming removes obsolete write-ahead log files, reclaiming the space they use in long-running applications. [SPARK-5147](https://issues.apache.org/jira/browse/SPARK-5147)

### Streaming write-ahead log recovery

*Attribution: `1.3.1`.*

Spark Streaming fixes a case where data could be lost during recovery from the write-ahead log. [SPARK-6222](http://issues.apache.org/jira/browse/SPARK-6222)


## Kafka, Kinesis, Flume, Twitter, and source integration

### Arrow writes in Python streaming data sources

*Attribution: `4.1.0`.*

A Python streaming data source can supply an Arrow writer to receive record batches for writes.

### Committed Kafka records in streaming queries

*Attribution: `2.4.0`.*

For a Kafka streaming source, use `.option('kafka.isolation.level', 'read_committed')` to read only committed records from transactional producers. [SPARK-25005](https://issues.apache.org/jira/browse/SPARK-25005)

### Direct Kafka ingestion

*Attribution: `1.3.0`.*

The direct Kafka API can provide exactly-once ingestion without a receiver write-ahead log. [Spark 1.3 Kafka integration guide](http://spark.apache.org/docs/1.3.0/streaming-kafka-integration.html)

### Direct Kafka ingestion in PySpark

*Attribution: `1.4.0`.*

PySpark streaming applications can use the receiverless Kafka direct API. [SPARK-5946](https://issues.apache.org/jira/browse/SPARK-5946)

### Flume event bodies over 1,020 bytes

*Attribution: `0.9.2`.*

Spark Streaming now reads `SparkFlumeEvent` bodies larger than 1,020 bytes correctly. [SPARK-1916](https://issues.apache.org/jira/browse/SPARK-1916)

### Flume polling input

*Attribution: `1.1.0`.*

Spark Streaming can poll Flume for events. The pull mode supports highly available ingestion. [SPARK-1729](https://issues.apache.org/jira/browse/SPARK-1729)

### Kafka 0.10 support in Structured Streaming

*Attribution: `2.0.2`.*

In Spark 2.0.2, experimental Structured Streaming can use Kafka 0.10.

### Kafka batch reads and writes

*Attribution: `2.2.0`.*

The Kafka connector supports batch reads and can write from both batch DataFrames and streaming queries. Kafka writes take a `value` column of strings or binary values.

```scala
messages.write.format("kafka")
  .option("kafka.bootstrap.servers", "broker:9092")
  .option("topic", "events")
  .save()
```

### Kafka ingestion in Spark Streaming

*Attribution: `0.8.1`.*

This release fixes a concurrency edge case that could cause data loss during Kafka ingestion.

### Kafka offset fetching default

*Attribution: `3.4.0`.*

`spark.sql.streaming.kafka.useDeprecatedOffsetFetching` now defaults to `false`, so the streaming query driver fetches offsets through Kafka's AdminClient. Set it to `true` to use the previous KafkaConsumer-based mechanism. [SPARK-40844](https://issues.apache.org/jira/browse/SPARK-40844)

### Kafka offsets by timestamp

*Attribution: `3.0.0`.*

Set `startingOffsetsByTimestamp` on a Kafka batch or streaming reader and `endingOffsetsByTimestamp` on a batch reader. Both accept epoch milliseconds keyed by topic and partition, as in `.option("startingOffsetsByTimestamp", '{"events":{"0":1594857600000}}')`. [SPARK-26848](https://issues.apache.org/jira/browse/SPARK-26848)

### Kafka read parallelism in batch and V1 streaming

*Attribution: `3.0.0`.*

Kafka batch reads and the V1 streaming source accept `.option("minPartitions", "16")` as a hint to split the read into roughly 16 Spark partitions when there are fewer Kafka topic partitions. [SPARK-30656](https://issues.apache.org/jira/browse/SPARK-30656)

### Kafka starting timestamps with no matching offset

*Attribution: `3.2.0`.*

When a starting timestamp has no matching offset for a Kafka partition, Spark fails by default. Set `.option("startingOffsetsByTimestampStrategy", "latest")` to start that partition at its latest offset. [SPARK-35611](https://issues.apache.org/jira/browse/SPARK-35611)

### Kafka streaming input API

*Attribution: `0.7.3`.*

The Kafka input API for Spark Streaming now supports non-string messages. This is a breaking change for callers of the previous Kafka input API.

### Kafka streams in PySpark

*Attribution: `1.3.0`.*

PySpark applications can now use Kafka as a Spark Streaming input. [SPARK-5047](https://issues.apache.org/jira/browse/SPARK-5047)

### Kinesis credentials

*Attribution: `1.4.0`.*

Spark Streaming can pass credentials to its Kinesis integration. [SPARK-5960](https://issues.apache.org/jira/browse/SPARK-5960)

### Kinesis producer record aggregation

*Attribution: `1.6.0`.*

The Kinesis connector uses KCL 1.4.0 and automatically unpacks records aggregated by the Kinesis Producer Library. [SPARK-11198](https://issues.apache.org/jira/browse/SPARK-11198)

### Kinesis receiver message handlers

*Attribution: `1.6.0`.*

Supply a message handler to transform incoming Kinesis records in the receiver before the stream stores the resulting values in memory. [SPARK-10891](https://issues.apache.org/jira/browse/SPARK-10891)

### Kinesis streaming input

*Attribution: `1.1.0`.*

Spark Streaming can consume records from Amazon Kinesis as a stream input. [SPARK-1981](https://issues.apache.org/jira/browse/SPARK-1981)

### Null keys in Kafka Data Source V2

*Attribution: `2.4.3`.*

The Kafka Data Source V2 reader now handles records with a `NULL` key correctly. [SPARK-27494](https://issues.apache.org/jira/browse/SPARK-27494)

### OAuth for Twitter streams

*Attribution: `0.8.0`.*

Use OAuth credentials with the Spark Streaming Twitter input API.

### PySpark streaming connectors

*Attribution: `1.5.0`.*

PySpark can read Kafka offsets from Direct Kafka streams and adds streaming input APIs for Kinesis, Flume, and MQTT. [SPARK-8389](https://issues.apache.org/jira/browse/SPARK-8389), [SPARK-8564](https://issues.apache.org/jira/browse/SPARK-8564), [SPARK-8378](https://issues.apache.org/jira/browse/SPARK-8378), [SPARK-5155](https://issues.apache.org/jira/browse/SPARK-5155)

### Removed DStream connectors

*Attribution: `2.0.0`.*

Spark removes its Twitter, Akka, MQTT, and ZeroMQ connectors. Migrate DStreams that depend on them to another input source.

### Streaming Data Source V2

*Attribution: `2.3.0`.*

The experimental V2 connector API covers batch, micro-batch, and continuous execution for custom sources and sinks. Connector interfaces may change between releases.

### Twitter streaming input API

*Attribution: `0.7.3`.*

The Twitter input API for Spark Streaming changed incompatibly after Twitter disabled username and password authentication. Update applications that use the old receiver API.


## Query plans, output modes, and streaming APIs

### Active session during streaming queries

*Attribution: `3.1.2`.*

Structured Streaming sets the active `SparkSession` on the query execution thread to the session associated with the running query. Code that looks up the active session there uses the query’s session context. [SPARK-34482](https://issues.apache.org/jira/browse/SPARK-34482)

### Binary file streams

*Attribution: `1.3.0`.*

Use `StreamingContext.binaryRecordsStream` to read fixed-length binary records from a file stream. [SPARK-4969](https://issues.apache.org/jira/browse/SPARK-4969)

### Commit coordination for V2 streaming sinks

*Attribution: `3.5.0`.*

Override `StreamingWrite.useCommitCoordinator()` to return `false` when a V2 streaming sink handles task commit coordination itself. [SPARK-42968](https://issues.apache.org/jira/browse/SPARK-42968)

### Compatibility with existing PySpark streaming listeners

*Attribution: `3.5.1`.*

`StreamingQueryListener.onQueryIdle` is optional in PySpark. Existing listeners that implement the start, progress, and termination callbacks can still be instantiated without adding an idle callback. [SPARK-45631](https://issues.apache.org/jira/browse/SPARK-45631)

### DISTINCT in Structured Streaming

*Attribution: `3.0.1`.*

When validating a streaming `SELECT DISTINCT` query, Spark applies the aggregation rules for the query’s output mode. [SPARK-32456](https://issues.apache.org/jira/browse/SPARK-32456)

### DStream imports and output callbacks

*Attribution: `0.9.0`.*

Move `DStream` and pair-stream imports to `org.apache.spark.streaming.dstream`. Replace `DStream.foreach` with `foreachRDD` to run a callback on each batch RDD.

```scala
import org.apache.spark.streaming.dstream.DStream

def printBatchSizes[A](stream: DStream[A]): Unit =
  stream.foreachRDD(rdd => println(rdd.count()))
```

### File metadata in streaming batches

*Attribution: `3.3.2`.*

A streaming source that exposes `_metadata` can resolve it even when its `getBatch` DataFrame contains multiple logical operators. Project it with `stream.select("_metadata")`. [SPARK-39404](https://issues.apache.org/jira/browse/SPARK-39404)

### Fixed-size streaming test batches

*Attribution: `3.3.0`.*

`spark.readStream.format("rate-micro-batch").option("rowsPerBatch", 100).load()` generates 100 rows per micro-batch, so tests can rely on a fixed row count per batch. [SPARK-37062](https://issues.apache.org/jira/browse/SPARK-37062)

### Idle events in streaming query listeners

*Attribution: `3.5.0`.*

Implement `StreamingQueryListener.onQueryIdle(event)` to observe a running query while it waits for new data. [SPARK-43183](https://issues.apache.org/jira/browse/SPARK-43183)

### Job tags on streaming query starts

*Attribution: `4.1.0-update-2`.*

The streaming listener's `QueryStartedEvent` includes Spark job tags, which listeners can use to correlate a query start with its tagged jobs. [SPARK-51981](https://issues.apache.org/jira/browse/SPARK-51981)

### Left outer joins between streams

*Attribution: `2.4.6`.*

A Structured Streaming left outer join between two streams can produce inconsistent output in Spark 2.4.6. [SPARK-26154](https://issues.apache.org/jira/browse/SPARK-26154)

### No-op streaming sink

*Attribution: `3.0.0`.*

Use `events.writeStream.format("noop").option("checkpointLocation", "/tmp/noop-checkpoint").start()` to exercise a streaming query while discarding its output. [SPARK-26649](https://issues.apache.org/jira/browse/SPARK-26649)

### PySpark streaming listeners

*Attribution: `1.6.0`.*

Use the Python streaming listener API to collect DStream batch statistics such as scheduling delay and batch processing time. [SPARK-6328](https://issues.apache.org/jira/browse/SPARK-6328)

### Python DStream inputs

*Attribution: `1.2.0`.*

Python DStreams can read text files and text from sockets. Python support for Kafka and Flume inputs is slated for a later release. [SPARK-2377](https://issues.apache.org/jira/browse/SPARK-2377)

### Queue stream consumption

*Attribution: `1.0.2`.*

With `oneAtATime = false`, `QueueInputDStream` removes the queued RDDs as it consumes them for the batch. [SPARK-2343](https://issues.apache.org/jira/browse/SPARK-2343)

### Relative streaming output paths

*Attribution: `4.0-migration`.*

`DataStreamWriter` resolves relative output paths to absolute paths on the driver. Use an absolute path to avoid any dependency on the driver's working directory.

### Simple streaming reader offsets

*Attribution: `4.2-migration`.*

Spark raises `SIMPLE_STREAM_READER_OFFSET_DID_NOT_ADVANCE` when `SimpleDataSourceStreamReader.read()` returns a non-empty batch without advancing the end offset. Return an end offset greater than the start offset for each non-empty batch.

### Skipping existing files in a file stream

*Attribution: `1.0.2`.*

With `newFilesOnly = true`, a file input stream skips files already present in the watched directory when the stream starts. [SPARK-2362](https://issues.apache.org/jira/browse/SPARK-2362)

### Socket receiver shutdown

*Attribution: `1.2.1`.*

Calling `StreamingContext.stop()` now also stops the socket receiver. [SPARK-2892](https://issues.apache.org/jira/browse/SPARK-2892)

### Spark Streaming alpha

*Attribution: `0.7.0`.*

The first Spark Streaming alpha provides Scala and Java APIs for operations such as sliding windows. Fault recovery provides exactly-once semantics for stream transformations. [Streaming programming guide](https://spark.apache.org/docs/0.7.0/streaming-programming-guide.html)

### Streaming batch monitoring

*Attribution: `0.9.0`.*

Use `org.apache.spark.streaming.scheduler.StreamingListener` to observe statistics for streaming computations. [StreamingListener API](https://spark.apache.org/docs/0.9.0/api/streaming/index.html#org.apache.spark.streaming.scheduler.StreamingListener)

### Streaming block replica placement

*Attribution: `1.1.1`.*

Spark Streaming chooses peer executors as replica targets for received blocks and can continue replicating blocks when a target executor goes down. [SPARK-3495](https://issues.apache.org/jira/browse/SPARK-3495), [SPARK-3496](https://issues.apache.org/jira/browse/SPARK-3496)

### Streaming context lifecycle

*Attribution: `0.9.0`.*

Call `StreamingContext.awaitTermination()` to wait for shutdown and receive exceptions from the streaming computation. `StreamingContext.stop()` can stop streaming while keeping the underlying `SparkContext` available.

### Streaming filter pruning and its configuration

*Attribution: `3.5.4`.*

Structured Streaming skips the `PruneFilters` optimizer rule, so a filter that the rule would remove from a batch plan can remain in a streaming plan. [SPARK-49699](https://issues.apache.org/jira/browse/SPARK-49699)

*Attribution: `3.5.5-update-2`.*

Spark 3.5.5 deprecates the configuration introduced by the Structured Streaming `PruneFilters` change in 3.5.4 (SPARK-49699). [SPARK-51187](https://issues.apache.org/jira/browse/SPARK-51187)

### Streaming LIMIT output modes

*Attribution: `2.4.0`.*

Structured Streaming accepts `LIMIT` in Append and Complete output modes. [SPARK-24662](https://issues.apache.org/jira/browse/SPARK-24662)

### Streaming receiver retries

*Attribution: `1.5.0`.*

Failed receivers are relaunched until the `StreamingContext` stops, independently of the Spark task-attempt limit.

### Streaming termination error class

*Attribution: `3.5.0`.*

Read `QueryTerminatedEvent.errorClassOnException` to classify a streaming failure when the underlying exception provides an error class. [SPARK-43482](https://issues.apache.org/jira/browse/SPARK-43482)

### Structured Streaming file formats

*Attribution: `2.1.0`.*

Structured Streaming adds support for Spark's file formats, including CSV output.

```scala
val query = events.writeStream.format("csv")
  .option("checkpointLocation", "/data/checkpoints/events")
  .start("/data/events")
```

### Structured Streaming in the History Server

*Attribution: `3.2.2`.*

The History Server can display Structured Streaming query information when its store uses LevelDB. [SPARK-38056](https://issues.apache.org/jira/browse/SPARK-38056)

### Structured Streaming over Spark Connect

*Attribution: `3.5.0`.*

Use `spark.readStream` and the resulting DataFrame's `writeStream` from a Spark Connect session in Python or Scala. [SPARK-42938](https://issues.apache.org/jira/browse/SPARK-42938)

### Structured Streaming runtime metrics

*Attribution: `2.0.2`.*

Use the new runtime metrics to monitor experimental Structured Streaming queries while they run.

### Structured Streaming startup errors

*Attribution: `2.1.0`.*

Check standard error for the cause when a Structured Streaming query fails to start.

### Structured Streaming status and progress

*Attribution: `2.1.0`.*

Use `query.status` for the query's instantaneous state and `query.lastProgress` for the most recent progress report.

### Transforming and joining DStreams

*Attribution: `0.8.1`.*

Use `transformWith` to apply an RDD transformation across two DStreams. For keyed streams, `rightOuterJoin` preserves records from the right stream that have no matching key on the left.

### Windows over existing time windows

*Attribution: `3.5.4`.*

A `window` result can serve as the time input to another `window` or to `session_window`. [SPARK-49836](https://issues.apache.org/jira/browse/SPARK-49836)
