# State, Checkpoints, and Watermarks

## Remote and asynchronous working state

### Disaggregated state can use remote primary storage (Flink 2.0-migration)

Flink can use remote storage as the primary store for working state. SQL operators can access disaggregated state asynchronously.

### SQL asynchronous state is opt-in (Flink 2.0.0)

Enable asynchronous state access for supported SQL operators, including joins, window aggregations, and group aggregations. Flink switches supported operators automatically when the setting is enabled.

```sql
SET 'table.exec.async-state.enabled' = 'true';
```

### DataStream process functions support asynchronous state (Flink 2.0.1)

DataStream jobs can use asynchronous state access in `process()` operators. [FLINK-37623](https://issues.apache.org/jira/browse/FLINK-37623)

### ForSt group aggregation with asynchronous state (Flink 2.0.2)

Flink fixes a ForSt state backend failure when a SQL `GROUP BY` runs with asynchronous state enabled. [FLINK-38567](https://issues.apache.org/jira/browse/FLINK-38567)

### Query keyed state with SQL (Flink 2.1-migration)

The keyed-state SQL connector reads keyed state from a checkpoint or savepoint, so SQL queries can inspect state and validate migrations. [FLINK-36929](https://issues.apache.org/jira/browse/FLINK-36929)

## ForSt state files and transfers

### ForSt cleans up partial checkpoint uploads (Flink 2.0.1)

The ForSt state backend removes files left by a partially uploaded checkpoint when using path copying. [FLINK-37867](https://issues.apache.org/jira/browse/FLINK-37867)

### ForSt path copying respects the transfer limit (Flink 2.0.1)

ForSt honors the `maxTransferBytes` limit when copying state by path. [FLINK-37868](https://issues.apache.org/jira/browse/FLINK-37868)

### ForSt preserves pre-existing directories (Flink 2.0.1)

The ForSt state backend keeps its directory when it finds that the directory already exists. [FLINK-38433](https://issues.apache.org/jira/browse/FLINK-38433)

## RocksDB state and recovery

### RocksDB recovery can use `s5cmd` (Flink 2.0-migration)

Flink can be configured to use `s5cmd` to download state files from S3 when restoring a RocksDB-backed job.

### RocksDB state serializes nulls consistently (Flink 1.20.3)

The RocksDB state backend fixes a `NullPointerException` when serializing nulls and makes serialization and deserialization agree on how to handle them. [FLINK-38137](https://issues.apache.org/jira/browse/FLINK-38137)

### RocksDB TTL compaction can load user classes (Flink 2.0.1)

The native RocksDB compaction thread can use the user-code class loader during state TTL cleanup. [FLINK-16686](https://issues.apache.org/jira/browse/FLINK-16686)

### RocksDB ingest-based restores avoid an intermittent failure (Flink 2.0.1)

Flink fixes an intermittent `IndexOutOfBoundsException` when restoring RocksDB state with ingest-based restore mode enabled. [FLINK-38415](https://issues.apache.org/jira/browse/FLINK-38415)

## Unaligned checkpoints and recovery

### Sink topologies are excluded from unaligned checkpoints (Flink 1.20.1)

When unaligned checkpoints are enabled, sinks with an added topology are excluded from unaligned checkpointing.

### Eligible connections retain unaligned checkpoints (Flink 1.20.2)

Flink fixes a case where unaligned checkpoints were unexpectedly disabled for every connection. [FLINK-37870](https://issues.apache.org/jira/browse/FLINK-37870)

### Unaligned checkpoints restore after rescaling with multiple exchanges (Flink 1.20.3)

A rescaled job can recover from an unaligned checkpoint when a task has multiple exchanges. [FLINK-38267](https://issues.apache.org/jira/browse/FLINK-38267)

### Unaligned checkpoints can restore when a descriptor has no state (Flink 2.0.1)

Flink fixes an unaligned checkpoint restore failure that could report `Cannot get old subtasks from a descriptor that represents no state`. [FLINK-38483](https://issues.apache.org/jira/browse/FLINK-38483)

### Custom partitioning with unaligned checkpoints (Flink 2.2.1)

Flink fixes data corruption that could occur in jobs using a custom partitioner with unaligned checkpoints enabled. [FLINK-39162](https://issues.apache.org/jira/browse/FLINK-39162)

### Checkpointing during unaligned checkpoint recovery (Flink 2.3-migration)

Enable both options below to take a new checkpoint before restored channel state is fully consumed. Both default to `false`, and checkpointing during recovery requires downstream output recovery. [FLINK-35761](https://issues.apache.org/jira/browse/FLINK-35761)

```yaml
execution.checkpointing.unaligned.recover-output-on-downstream.enabled: true
execution.checkpointing.unaligned.during-recovery.enabled: true
```

## Checkpoint files, sink commits, and savepoints

### File-merged checkpoints survive failover and lost RPCs (Flink 1.20.3)

Flink fixes a `NullPointerException` when restoring a file-merged checkpoint after failover. It also fixes a case where lost RPC messages could make the file-merging manager delete a checkpoint directory prematurely. [FLINK-38327](https://issues.apache.org/jira/browse/FLINK-38327) [FLINK-38347](https://issues.apache.org/jira/browse/FLINK-38347)

### Checkpoint file reuse after delayed notifications (Flink 2.0.2)

When a checkpoint notification is delayed, Flink avoids reusing SST files that have been uploaded again. [FLINK-38574](https://issues.apache.org/jira/browse/FLINK-38574)

### State Processor API works with exactly-once Kafka sinks (Flink 1.20.2)

This release fixes an `InvalidPidMappingException` when using the State Processor API with a Kafka sink configured for exactly-once delivery. [FLINK-37460](https://issues.apache.org/jira/browse/FLINK-37460)

### Sink writers detect end of input correctly during rescaling (Flink 1.20.2)

Flink fixes a case where a `SinkWriter` could treat its input as complete prematurely during a rescale. [FLINK-37605](https://issues.apache.org/jira/browse/FLINK-37605)

### Sink global commits resume after rescaling (Flink 1.20.3)

A sink's global committer can commit after the writer or committer is rescaled. [FLINK-37747](https://issues.apache.org/jira/browse/FLINK-37747)

### Sink checkpoints retain pending committables (Flink 1.20.3)

The sink committer includes all pending committables in its checkpoint state so the pending work can be recovered. [FLINK-38370](https://issues.apache.org/jira/browse/FLINK-38370)

### Savepoint history tracks successful disposal (Kubernetes Operator 1.15.0)

The operator keeps a savepoint in status history until it successfully disposes of the savepoint file.

## Watermark idleness and alignment

### Backpressure pauses watermark idleness accounting (Flink 1.20.1)

Time spent backpressured or blocked is excluded from a subtask's watermark idleness timeout.

### Custom watermark generators can use the input activity clock (Flink 2.0-migration)

`WatermarkGeneratorSupplier.Context.getInputActivityClock()` exposes the clock for measuring input activity. The two-argument `WatermarksWithIdleness(generator, timeout)` constructor was removed.

### Custom watermark strategies can use metrics (Flink 1.20.2)

Using a `MetricGroup` in a custom `WatermarkStrategy` works without the stack overflow fixed in this release. [FLINK-37545](https://issues.apache.org/jira/browse/FLINK-37545)

### Watermark alignment progresses after split assignment (Flink 1.20.2)

Flink fixes a watermark-alignment deadlock that could occur when the source had no more splits to assign. [FLINK-37670](https://issues.apache.org/jira/browse/FLINK-37670)

### Watermark alignment buffers updates by default (Flink 2.3-migration)

`pipeline.watermark-alignment.buffer-size` defaults to `3`, delaying alignment by three update intervals so sources pause later during backlog processing. This can increase state in windowed and temporal operators. Set it to `0` to restore Flink 2.2 behavior. [FLINK-37399](https://issues.apache.org/jira/browse/FLINK-37399)

## Flink Agents durable actions and memory

### Action state store backends must be configured (Flink Agents 0.3.0)

Configure the action state store backend explicitly when upgrading. Apache Fluss is now supported alongside Kafka.

### Durable execution reconcilers (Flink Agents 0.3.0)

Durable blocks in Python and Java can register a reconciler callable to reconcile in-flight side effects during failure recovery. Flink persists reconciler exceptions as failures.

### Long-term memory moves to Mem0 (Flink Agents 0.3.0)

Migrate existing long-term memory configurations to Mem0. It replaces the previous vector-store-based implementation in both Python and Java.

### Short-term memory expiration (Flink Agents 0.3.0)

Short-term memory supports a configurable time to live.

### Durable recovery accepts built-in event subclasses (Flink Agents 0.3.1)

Durable action recovery can deserialize subclasses of built-in events from saved action state. [#868](https://github.com/apache/flink-agents/issues/868)
