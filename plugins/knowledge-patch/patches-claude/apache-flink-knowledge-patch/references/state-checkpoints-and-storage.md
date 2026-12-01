# State, Checkpoints, and Storage

## Remote working state and asynchronous access

### Disaggregated state and opt-in asynchronous SQL state

**2.0-migration.**

Flink can use remote storage as the primary store for working state. SQL operators can access disaggregated state asynchronously.

**2.0.0.**

Enable asynchronous state access for supported SQL operators, including joins, window aggregations, and group aggregations. Flink switches supported operators automatically when the setting is enabled.

```sql
SET 'table.exec.async-state.enabled' = 'true';
```

## ForSt checkpoint files and state access

### ForSt cleans up partial checkpoint uploads (2.0.1)

The ForSt state backend removes files left by a partially uploaded checkpoint when using path copying. [FLINK-37867](https://issues.apache.org/jira/browse/FLINK-37867)

### ForSt path copying respects the transfer limit (2.0.1)

ForSt honors the `maxTransferBytes` limit when copying state by path. [FLINK-37868](https://issues.apache.org/jira/browse/FLINK-37868)

### ForSt preserves pre-existing directories (2.0.1)

The ForSt state backend keeps its directory when it finds that the directory already exists. [FLINK-38433](https://issues.apache.org/jira/browse/FLINK-38433)

### ForSt group aggregation with asynchronous state (2.0.2)

Flink fixes a ForSt state backend failure when a SQL `GROUP BY` runs with asynchronous state enabled. [FLINK-38567](https://issues.apache.org/jira/browse/FLINK-38567)

## RocksDB restore, null handling, and TTL cleanup

### RocksDB recovery can use `s5cmd` (2.0-migration)

Flink can be configured to use `s5cmd` to download state files from S3 when restoring a RocksDB-backed job.

### RocksDB state serializes nulls consistently (1.20.3)

The RocksDB state backend fixes a `NullPointerException` when serializing nulls and makes serialization and deserialization agree on how to handle them. [FLINK-38137](https://issues.apache.org/jira/browse/FLINK-38137)

### RocksDB TTL compaction can load user classes (2.0.1)

The native RocksDB compaction thread can use the user-code class loader during state TTL cleanup. [FLINK-16686](https://issues.apache.org/jira/browse/FLINK-16686)

### RocksDB ingest-based restores avoid an intermittent failure (2.0.1)

Flink fixes an intermittent `IndexOutOfBoundsException` when restoring RocksDB state with ingest-based restore mode enabled. [FLINK-38415](https://issues.apache.org/jira/browse/FLINK-38415)

## Local recovery and SQL state restoration

### Adaptive Scheduler local recovery is opt-in (2.0-migration)

The Adaptive Scheduler now honors `execution.state-recovery.from-local`, which defaults to `false`. To enable task-local recovery, set `execution.state-recovery.from-local: true` and remove the old `state.backend.local-recovery` setting.

### Restoring queries with `LAG` from Flink 1.18 (1.20.1)

Flink 1.20.1 fixes a state restoration failure when upgrading from Flink 1.18 with a query that uses `LAG`.

### Restoring SQL jobs with `CURRENT_TIMESTAMP` (2.0.2)

Flink fixes a `CodeGenException` that could prevent restoring a SQL job that uses `CURRENT_TIMESTAMP`. [FLINK-38938](https://issues.apache.org/jira/browse/FLINK-38938)

## Unaligned checkpoint eligibility and recovery

### Sink topologies are excluded from unaligned checkpoints (1.20.1)

When unaligned checkpoints are enabled, sinks with an added topology are excluded from unaligned checkpointing.

### Eligible connections retain unaligned checkpoints (1.20.2)

Flink fixes a case where unaligned checkpoints were unexpectedly disabled for every connection. [FLINK-37870](https://issues.apache.org/jira/browse/FLINK-37870)

### Unaligned checkpoints restore after rescaling with multiple exchanges (1.20.3)

A rescaled job can recover from an unaligned checkpoint when a task has multiple exchanges. [FLINK-38267](https://issues.apache.org/jira/browse/FLINK-38267)

### Unaligned checkpoints can restore when a descriptor has no state (2.0.1)

Flink fixes an unaligned checkpoint restore failure that could report `Cannot get old subtasks from a descriptor that represents no state`. [FLINK-38483](https://issues.apache.org/jira/browse/FLINK-38483)

### Custom partitioning with unaligned checkpoints (2.2.1)

Flink fixes data corruption that could occur in jobs using a custom partitioner with unaligned checkpoints enabled. [FLINK-39162](https://issues.apache.org/jira/browse/FLINK-39162)

### Checkpointing during unaligned checkpoint recovery (2.3-migration)

Enable both options below to take a new checkpoint before restored channel state is fully consumed. Both default to `false`, and checkpointing during recovery requires downstream output recovery. [FLINK-35761](https://issues.apache.org/jira/browse/FLINK-35761)

```yaml
execution.checkpointing.unaligned.recover-output-on-downstream.enabled: true
execution.checkpointing.unaligned.during-recovery.enabled: true
```

## Checkpoint file merging and reuse

### File-merged checkpoints survive failover and lost RPCs (1.20.3)

Flink fixes a `NullPointerException` when restoring a file-merged checkpoint after failover. It also fixes a case where lost RPC messages could make the file-merging manager delete a checkpoint directory prematurely. [FLINK-38327](https://issues.apache.org/jira/browse/FLINK-38327) [FLINK-38347](https://issues.apache.org/jira/browse/FLINK-38347)

### Checkpoint file reuse after delayed notifications (2.0.2)

When a checkpoint notification is delayed, Flink avoids reusing SST files that have been uploaded again. [FLINK-38574](https://issues.apache.org/jira/browse/FLINK-38574)

## State inspection and sink recovery

### Query keyed state with SQL (2.1-migration)

The keyed-state SQL connector reads keyed state from a checkpoint or savepoint, so SQL queries can inspect state and validate migrations. [FLINK-36929](https://issues.apache.org/jira/browse/FLINK-36929)

### State Processor API works with exactly-once Kafka sinks (1.20.2)

This release fixes an `InvalidPidMappingException` when using the State Processor API with a Kafka sink configured for exactly-once delivery. [FLINK-37460](https://issues.apache.org/jira/browse/FLINK-37460)

### Sink writers detect end of input correctly during rescaling (1.20.2)

Flink fixes a case where a `SinkWriter` could treat its input as complete prematurely during a rescale. [FLINK-37605](https://issues.apache.org/jira/browse/FLINK-37605)

### Sink global commits resume after rescaling (1.20.3)

A sink's global committer can commit after the writer or committer is rescaled. [FLINK-37747](https://issues.apache.org/jira/browse/FLINK-37747)

### Sink checkpoints retain pending committables (1.20.3)

The sink committer includes all pending committables in its checkpoint state so the pending work can be recovered. [FLINK-38370](https://issues.apache.org/jira/browse/FLINK-38370)

## Kubernetes Operator savepoint history

### Savepoint history tracks successful disposal (Kubernetes Operator 1.15.0)

The operator keeps a savepoint in status history until it successfully disposes of the savepoint file.

## Flink Agents action state, memory, and durable recovery

### Action state store backends must be configured (Flink Agents 0.3.0)

Configure the action state store backend explicitly when upgrading. Apache Fluss is now supported alongside Kafka.

### Long-term memory moves to Mem0 (Flink Agents 0.3.0)

Migrate existing long-term memory configurations to Mem0. It replaces the previous vector-store-based implementation in both Python and Java.

### Short-term memory expiration (Flink Agents 0.3.0)

Short-term memory supports a configurable time to live.

### Durable execution reconcilers (Flink Agents 0.3.0)

Durable blocks in Python and Java can register a reconciler callable to reconcile in-flight side effects during failure recovery. Flink persists reconciler exceptions as failures.

### Durable recovery accepts built-in event subclasses (Flink Agents 0.3.1)

Durable action recovery can deserialize subclasses of built-in events from saved action state. [#868](https://github.com/apache/flink-agents/issues/868)

## Filesystems and tiered storage

### Experimental native S3 filesystem deployment and I/O

**2.3-migration.**

Install `flink-s3-fs-native` in the plugins directory to use `s3://` URIs, including for exactly-once streaming sinks. The plugin supports IAM Roles for Service Accounts and uses `s3.*` settings such as `s3.region`, `s3.endpoint`, `s3.path-style-access`, `s3.access-key`, and `s3.secret-key`. [Native S3 filesystem](https://nightlies.apache.org/flink/flink-docs-release-2.3/docs/deployment/filesystems/s3/)

**2.3.0.**

The native S3 plugin is experimental in 2.3 and also registers the `s3a://` URI scheme. Its `s3.*` options configure multipart uploads, asynchronous I/O, read buffering, and bulk copies. [Native S3 filesystem](https://nightlies.apache.org/flink/flink-docs-release-2.3/docs/deployment/filesystems/s3/)

```yaml
s3.upload.min.part.size: 5MB
s3.upload.max.concurrent.uploads: 4
s3.async.enabled: true
s3.read.buffer.size: 64KB
s3.bulk-copy.enabled: true
```

Flink 2.3's `flink-s3-fs-native` plugin provides S3 access without requiring Hadoop libraries for the filesystem. [Native S3 announcement](https://flink.apache.org/2026/06/26/announcing-native-s3-fs/)

### The `gs://` filesystem retries affected HTTP 503 responses (2.1.3)

The filesystem retries HTTP `503 Service Unavailable` responses that its previous storage client dependency failed to retry. [FLINK-39136](https://issues.apache.org/jira/browse/FLINK-39136)

### Tiered storage works with buffer debloating (2.0.1)

Flink supports using tiered storage and buffer debloating together. [FLINK-37783](https://issues.apache.org/jira/browse/FLINK-37783)
