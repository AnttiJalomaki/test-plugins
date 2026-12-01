# Migration and runtime behavior

Guidance is grouped by task. Each attribution identifies the source batch for that behavior.

## Contents

- [Shuffle, blocks, retries, and decommissioning](#shuffle-blocks-retries-and-decommissioning)
- [RDD APIs, serialization, and checkpointing](#rdd-apis-serialization-and-checkpointing)
- [Memory, compression, and network defaults](#memory-compression-and-network-defaults)
- [Scheduling, resource limits, and executors](#scheduling-resource-limits-and-executors)
- [Configuration, compatibility, and core behavior](#configuration-compatibility-and-core-behavior)

## Shuffle, blocks, retries, and decommissioning

### Barrier tasks and Python worker reuse

*Attribution: `2.4.0`.*

With Python worker reuse enabled, a barrier task can run without `BarrierTaskContext`. Set `spark.python.worker.reuse=false` for PySpark jobs that rely on the barrier task context. [SPARK-25921](https://issues.apache.org/jira/browse/SPARK-25921)

### CRC32C shuffle checksums

*Attribution: `4.0.0`.*

Select CRC32C for shuffle checksums with `--conf spark.shuffle.checksum.algorithm=CRC32C`.

### Default shuffle partition count

*Attribution: `0.7.0`.*

When you omit the partition count for a shuffle such as `groupByKey` or `reduceByKey`, Spark uses the parent RDD's partition count. Set `spark.default.parallelism` to override that default.

### Deleted RDD blocks and the external shuffle service

*Attribution: `3.5.4`.*

Removing an RDD block from a node also removes that node's external shuffle service endpoint from the block's advertised locations. [SPARK-47702](https://issues.apache.org/jira/browse/SPARK-47702)

### Dynamic allocation shuffle tracking

*Attribution: `3.4.0`.*

`spark.dynamicAllocation.shuffleTracking.enabled` now defaults to `true`. With dynamic allocation enabled, Spark can retain executors that hold shuffle data needed by active jobs. [SPARK-3984](https://issues.apache.org/jira/browse/SPARK-3984)

### External shuffle service defaults

*Attribution: `4.0-migration`.*

The external shuffle service defaults to RocksDB and deletes unneeded shuffle blocks for deallocated executors. Set `spark.shuffle.service.db.backend=LEVELDB` to select the previous backend and `spark.shuffle.service.removeShuffle=false` to disable this cleanup.

### Fetch failures during decommissioning

*Attribution: `4.0.0`.*

`spark.stage.ignoreDecommissionFetchFailure` defaults to `true`. Fetch failures caused by executor decommissioning are excluded from the consecutive stage-attempt limit.

### Graceful executor decommissioning

*Attribution: `3.1.1`.*

Kubernetes and Standalone support experimental graceful decommissioning. Enable it with `spark.decommission.enabled=true` and enable block migration with `spark.storage.decommission.enabled=true`. A decommissioning executor can migrate RDD and shuffle blocks before exiting, with `spark.storage.decommission.fallbackStorage.path` available as a fallback for shuffle data. [SPARK-20624](https://issues.apache.org/jira/browse/SPARK-20624), [SPARK-31197](https://issues.apache.org/jira/browse/SPARK-31197), [SPARK-33545](https://issues.apache.org/jira/browse/SPARK-33545)

### Idle executors holding both cached and shuffle data

*Attribution: `3.4.1`.*

For an idle executor holding both cached RDD blocks and tracked shuffle data, dynamic allocation honors the longer of `spark.dynamicAllocation.cachedExecutorIdleTimeout` and `spark.dynamicAllocation.shuffleTracking.timeout` before the executor can be removed. [SPARK-43398](https://issues.apache.org/jira/browse/SPARK-43398)

### Local shuffle output buffer

*Attribution: `4.0-migration`.*

Use `spark.shuffle.localDisk.file.output.buffer` to configure the local disk shuffle output buffer. Spark deprecates the earlier `spark.shuffle.unsafe.file.output.buffer` key.

### Netty shuffle transfers

*Attribution: `1.2.0`.*

`spark.shuffle.blockTransferService` changes from `nio` to `netty` by default. Netty ignores secured shuffle port configuration in 1.2.0, so set `spark.shuffle.blockTransferService=nio` on deployments that rely on those port settings. [SPARK-4837](https://issues.apache.org/jira/browse/SPARK-4837)

### Opt-in shuffle file consolidation

*Attribution: `0.8.1`.*

Shuffle file consolidation is off by default. Enable it to reduce the number of files created by large shuffles on ext4 or XFS. Leave it off on ext3.

```properties
spark.shuffle.consolidateFiles=true
```

### Opt-in sort-based shuffle

*Attribution: `1.1.0`.*

Sort-based shuffle is available as an opt-in for jobs with many reducers. It is scheduled to become the default in the next release. [SPARK-2045](https://issues.apache.org/jira/browse/SPARK-2045)

### Partial barrier-stage launches

*Attribution: `2.4.6`.*

Spark 2.4.6 fixes a hang that could occur when only some tasks in a barrier stage launch. [SPARK-31485](https://issues.apache.org/jira/browse/SPARK-31485)

### Remote RDD blocks through the external shuffle service

*Attribution: `3.5.6`.*

The external shuffle service can fetch disk-persisted RDD blocks from remote executors.

### Removed hash shuffle

*Attribution: `2.0.0`.*

Remove `spark.shuffle.manager=hash` to use the supported sort-based shuffle.

### SASL retries for block transfers

*Attribution: `3.2.4`.*

Spark can retry SASL requests during block transfers and counts those retries separately from other transfer retries. [SPARK-41415](https://issues.apache.org/jira/browse/SPARK-41415), [SPARK-42090](https://issues.apache.org/jira/browse/SPARK-42090)

### Shuffle retry checksums

*Attribution: `4.2-migration`.*

Order-independent shuffle output checksums are enabled by default for indeterminate stage retries. A mismatch causes Spark to roll back and rerun dependent stages, or fail the job if rollback is impossible.

Set both `spark.sql.shuffle.orderIndependentChecksum.enabled=false` and `spark.sql.shuffle.orderIndependentChecksum.enableFullRetryOnMismatch=false` to restore the previous retry behavior.

### Shuffle-file cleanup without adaptive execution

*Attribution: `4.0.1`.*

The `RemoveFiles` shuffle-cleanup mode also deletes shuffle files when adaptive execution is disabled.

### Sort-based shuffle default

*Attribution: `1.2.0`.*

`spark.shuffle.manager` changes from `hash` to `sort` by default. Set `spark.shuffle.manager=hash` to keep the previous behavior. [SPARK-3280](https://issues.apache.org/jira/browse/SPARK-3280)

### Stage retries with nondeterministic partitioning keys

*Attribution: `3.5.6-update-2`.*

Spark 3.5.6 fixes a scheduler race that could prevent Spark from retrying all partitions of a stage with a nondeterministic partitioning key. [SPARK-51272](https://issues.apache.org/jira/browse/SPARK-51272)

### Stage-level task resources with fixed executors

*Attribution: `3.5.1`.*

On YARN and Kubernetes, attach a task-only `ResourceProfile` with `rdd.withResources(profile)` to set a stage's task resource requirements while running with `spark.dynamicAllocation.enabled=false`. The tasks use existing executors that meet those requirements. [SPARK-45250](https://issues.apache.org/jira/browse/SPARK-45250), [SPARK-45495](https://issues.apache.org/jira/browse/SPARK-45495)

### Successive barrier operations

*Attribution: `3.3.2`.*

`BarrierTaskContext.allGather(message)` returns the messages from its own round even when another task has entered the next barrier operation. [SPARK-40932](https://issues.apache.org/jira/browse/SPARK-40932)

### Total stage-attempt limit

*Attribution: `3.5.0`.*

Set a total stage-attempt limit with `--conf spark.stage.maxAttempts=8` to bound retries that can keep going under the consecutive failure limit. [SPARK-42577](https://issues.apache.org/jira/browse/SPARK-42577)


## RDD APIs, serialization, and checkpointing

### `Accumulable` for different input and result types

*Attribution: `0.5.1`.*

Use `Accumulable` when the values you add have a different type from the accumulated result. For example, tasks can add individual elements to a set-valued accumulator.

### Accumulator update exceptions

*Attribution: `1.0.2`.*

An exception during an accumulator update no longer crashes the scheduler and `SparkContext`. [SPARK-2323](https://issues.apache.org/jira/browse/SPARK-2323)

### Checkpoint directory at application startup

*Attribution: `4.0.0`.*

Set `--conf spark.checkpoint.dir=hdfs:///spark/checkpoints` to configure the SparkContext checkpoint directory for RDD checkpoints at startup.

### Custom ordering in `RangePartitioner`

*Attribution: `1.0.2`.*

When `RangePartitioner` locates a partition by binary search, it compares keys using the supplied `Ordering`. [SPARK-2598](https://issues.apache.org/jira/browse/SPARK-2598)

### Java 8 lambdas

*Attribution: `1.0.0`.*

Spark's Java API accepts Java 8 lambdas for Spark callbacks. Some pre-1.0 Java code needs source changes when upgrading. [Spark migration guide](https://spark.apache.org/docs/latest/programming-guide.html#migrating-from-pre-10-versions-of-spark)

### Java API

*Attribution: `0.6.0`.*

Java applications can use Spark's distributed datasets, parallel transformations, broadcast variables, and accumulators through the new Java API. [Java programming guide](https://spark.apache.org/docs/0.6.0/java-programming-guide.html)

### Java API optional values

*Attribution: `0.8.0`.*

Update Java code that used Scala's `Option` at Spark API boundaries to use Guava's `Optional`.

### Java countByKey value type

*Attribution: `2.0.0`.*

Use `Map<K, Long>` for the result of `JavaPairRDD.countByKey()`. Count values are now boxed longs.

### Java RDD iterator results

*Attribution: `2.0.0`.*

Java RDD `flatMap` and `mapPartitions` callbacks must return a Java `Iterator`. For example, return the iterator from a collection previously returned as an `Iterable`.

```java
JavaRDD<String> words = lines.flatMap(line ->
    java.util.Arrays.asList(line.split("\\s+")).iterator());
```

### Kryo registration for reversed Scala orderings

*Attribution: `3.3.2`.*

Spark's Kryo serializer includes a registration for Scala's `Ordering$Reverse`. Reversing an ordering can therefore work with `spark.kryo.registrationRequired=true` when the underlying ordering is registered. [SPARK-42071](https://issues.apache.org/jira/browse/SPARK-42071)

### Kryo serializer default

*Attribution: `3.4.0`.*

`spark.kryo.unsafe` now defaults to `true`. Set it to `false` to use Kryo's previous I/O implementation. [SPARK-42137](https://issues.apache.org/jira/browse/SPARK-42137)

### Local paths for distributed files

*Attribution: `0.7.0`.*

Files distributed with `SparkContext.addFile` may be outside the executor's working directory. Use `SparkFiles.getRootDirectory` for the containing directory or `SparkFiles.get` for a particular file.

```scala
sc.addFile("/path/to/settings.txt")
val localPath = SparkFiles.get("settings.txt")
```

### Per-RDD storage levels

*Attribution: `0.6.0`.*

Use `rdd.persist(storageLevel)` to choose memory and disk storage, serialization, and replication for each RDD. Spark now warns when you set the former application-wide `spark.cache.class` parameter. [RDD persistence guide](https://spark.apache.org/docs/0.6.0/scala-programming-guide.html#rdd-persistence)

### RDD checkpoint compression

*Attribution: `4.1-migration`.*

Spark compresses RDD checkpoints by default. Set `spark.checkpoint.compress=false` to keep writing uncompressed checkpoints.

### RDD compression default

*Attribution: `2026-10-apache-spark-release-notes`.*

`spark.rdd.compress` now defaults to `true`, matching the existing PySpark default.

### RDD operations `mapWith` and `filterWith`

*Attribution: `0.7.2`.*

Spark 0.7.2 adds `mapWith` and `filterWith` to the RDD API.

### RDD sorting and sampling

*Attribution: `0.5.0`.*

Spark 0.5.0 adds `sortByKey` for parallel sorting of key-value RDDs and `takeSample` for requesting a fixed-size sample.

### Removed closure serializer setting

*Attribution: `2.0.0`.*

Remove closure serializer overrides when upgrading. Spark no longer accepts a configurable closure serializer.

### Tree aggregation on RDDs

*Attribution: `1.3.0`.*

Use `treeAggregate` or `treeReduce` to combine RDD partition results in a multi-level tree. [SPARK-5430](https://issues.apache.org/jira/browse/SPARK-5430)


## Memory, compression, and network defaults

### Executor direct-memory checks

*Attribution: `3.2.4`.*

The executor's Netty direct-memory check respects `spark.shuffle.io.preferDirectBufs`. Setting it to `false` also skips that check. [SPARK-41376](https://issues.apache.org/jira/browse/SPARK-41376)

### Native Netty I/O

*Attribution: `4.1-migration`.*

Spark's default Netty I/O mode is native. Set `spark.io.mode.default=NIO` to restore the previous default.

### Native port bind conflicts

*Attribution: `3.5.8`.*

Spark recognizes native `NativeIoException` port conflicts as bind collisions so its normal port retry logic can handle them.

### Off-heap caching and execution

*Attribution: `2.0.0`.*

Spark can use off-heap memory for caching as well as execution.

### Opt-in torrent broadcast

*Attribution: `0.8.1`.*

Spark 0.8.1 offers a torrent-based broadcast implementation for large objects. It is disabled by default.

### Parallel LZF compression

*Attribution: `4.1-migration`.*

When Spark uses the LZF codec, compression uses multiple threads by default. Set `spark.io.compression.lzf.parallel.enabled=false` to restore single-threaded LZF compression.

### Remote-read buffer setting deprecation

*Attribution: `3.5.2`.*

The `spark.network.remoteReadNioBufferConversion` configuration is deprecated in 3.5.2. [SPARK-47847](https://issues.apache.org/jira/browse/SPARK-47847)

### Removed HTTP broadcast

*Attribution: `2.0.0`.*

Remove the `spark.broadcast.factory` override if it selects `org.apache.spark.broadcast.HttpBroadcastFactory`.

### Snappy compression by default

*Attribution: `1.1.0`.*

`spark.io.compression.codec` now defaults to `snappy`. Set `spark.io.compression.codec=lzf` to retain the Spark 1.0 default.

### Spark SQL automatic broadcast join threshold

*Attribution: `1.2.0`.*

`spark.sql.autoBroadcastJoinThreshold` rises from 10,000 to 10,485,760 bytes (10 MiB), so larger relations qualify for automatic broadcast joins.

### Spark SQL columnar cache defaults

*Attribution: `1.2.0`.*

The in-memory columnar cache is now compressed by default (`spark.sql.inMemoryColumnarStorage.compressed=true`). The cache batch size rises from 1,000 to 10,000 rows (`spark.sql.inMemoryColumnarStorage.batchSize=10000`).

### Tachyon off-heap storage

*Attribution: `1.0.0`.*

Use the special build target to enable Tachyon-backed off-heap storage.

### Tachyon storage integration

*Attribution: `2.0.0`.*

Access Tachyon through its filesystem integration. Spark removed the block-oriented integration.

### Torrent broadcast by default

*Attribution: `1.1.0`.*

`spark.broadcast.factory` now defaults to `org.apache.spark.broadcast.TorrentBroadcastFactory`. Set `spark.broadcast.factory=org.apache.spark.broadcast.HttpBroadcastFactory` to retain HTTP broadcasts.

### Zstandard buffer pooling

*Attribution: `3.4.3`.*

Set `spark.io.compression.zstd.bufferPool.enabled=false` to disable buffer pooling for Spark's Zstandard I/O codec. [SPARK-46286](https://issues.apache.org/jira/browse/SPARK-46286)


## Scheduling, resource limits, and executors

### Driver and executor JVM defaults

*Attribution: `1.5.0`.*

The default heap for both the driver and executors rises from `512m` to `1g`. The default JVM `MaxPermSize` rises from `128m` to `256m`.

### Dynamic allocation beyond YARN

*Attribution: `1.5.0`.*

Dynamic allocation now supports standalone clusters and Mesos coarse-grained mode. On YARN, it now honors preferred task locations. [SPARK-4751](https://issues.apache.org/jira/browse/SPARK-4751), [SPARK-6287](https://issues.apache.org/jira/browse/SPARK-6287), [SPARK-4352](https://issues.apache.org/jira/browse/SPARK-4352)

### Executor plugin task callbacks

*Attribution: `3.1.1`.*

An `ExecutorPlugin` can implement `onTaskStart()`, `onTaskSucceeded()`, and `onTaskFailed(TaskFailedReason)` to observe task lifecycle events on the executor. [SPARK-33088](https://issues.apache.org/jira/browse/SPARK-33088)

### Fair scheduling within an application

*Attribution: `0.8.0`.*

Enable fair scheduling to let concurrent jobs share resources within a single Spark application. This lets short jobs make progress while longer jobs are running. [Job scheduling within an application](http://spark.incubator.apache.org/docs/0.8.0/job-scheduling.html#scheduling-within-an-application)

### Fractional task CPUs

*Attribution: `2026-10-apache-spark-release-notes`.*

`spark.task.cpus` accepts fractional values, as in `--conf spark.task.cpus=0.5`.

### Minimum executor heartbeat interval

*Attribution: `2.4.1`.*

Set `spark.executor.heartbeatInterval` to at least one second, for example `--conf spark.executor.heartbeatInterval=1s`. Spark 2.4.1 treats sub-second values as zero, causing timeouts. [SPARK-27419](https://issues.apache.org/jira/browse/SPARK-27419)

### OpenMP defaults for executors

*Attribution: `3.2.3`.*

Spark defaults `OMP_NUM_THREADS` in executor JVM environments to `spark.task.cpus`. Set `spark.executorEnv.OMP_NUM_THREADS` to choose a different OpenMP thread count. [SPARK-41188](https://issues.apache.org/jira/browse/SPARK-41188)

*Attribution: `3.2.4`.*

The default `OMP_NUM_THREADS` for executors follows the executor's core count. [SPARK-42596](https://issues.apache.org/jira/browse/SPARK-42596)

### Speculative execution thresholds

*Attribution: `4.0-migration`.*

The speculation defaults are now `spark.speculation.multiplier=3` and `spark.speculation.quantile=0.9`. The previous values were `1.5` and `0.75` respectively.

### Sub-second executor heartbeats

*Attribution: `2.4.2`.*

Spark 2.4.2 supports sub-second executor heartbeat intervals, for example `--conf spark.executor.heartbeatInterval=500ms`. [SPARK-27419](https://issues.apache.org/jira/browse/SPARK-27419)

### Task scheduling blacklist

*Attribution: `2.2.0`.*

Set `spark.blacklist.enabled=true` to let the scheduler avoid executors and nodes associated with repeated task failures.


## Configuration, compatibility, and core behavior

### Artifact root directory

*Attribution: `4.0.1`.*

Spark places the artifact root under the temporary directory.

### Binary byte units

*Attribution: `4.2.0`.*

Byte-size configuration values accept `KiB`, `MiB`, `GiB`, `TiB`, and `PiB`, as in `--conf spark.executor.memory=4GiB`.

### Case classes in the Scala shell

*Attribution: `1.0.1`.*

You can define case classes directly in the Scala shell. [SPARK-1199](https://issues.apache.org/jira/browse/SPARK-1199)

### Concurrent access to SparkConf

*Attribution: `1.2.1`.*

Individual `SparkConf` operations are now thread-safe when an application shares a configuration instance across threads. [SPARK-5355](https://issues.apache.org/jira/browse/SPARK-5355)

### Core API stability

*Attribution: `1.0.0`.*

Spark guarantees core API stability across the 1.x release line. Check the experimental, alpha, and developer API annotations before relying on newer interfaces.

### Deduplication with adaptive repartitioning

*Attribution: `3.0.2`.*

Spark fixes duplicate output rows that could occur with adaptive query execution when a query deduplicated and repartitioned on the same column. [SPARK-32753](https://issues.apache.org/jira/browse/SPARK-32753)

### Default Hadoop file output committer algorithm

*Attribution: `3.0.2`.*

Spark defaults to `spark.hadoop.mapreduce.fileoutputcommitter.algorithm.version=1`. To keep using algorithm 2, submit with `--conf spark.hadoop.mapreduce.fileoutputcommitter.algorithm.version=2`. [SPARK-33019](https://issues.apache.org/jira/browse/SPARK-33019)

### Dependent statements in the Scala shell

*Attribution: `1.0.1`.*

A single REPL input such as `val x = 10; val y = x + 10` raises an exception when the second statement references the first. Enter the statements at separate prompts. [SPARK-2452](https://issues.apache.org/jira/browse/SPARK-2452)

```scala
val x = 10
val y = x + 10
```

### File fetching with NFS local directories

*Attribution: `1.3.1`.*

Spark can fetch files when its local directories reside on NFS. [SPARK-6313](http://issues.apache.org/jira/browse/SPARK-6313)

### Keys in external aggregation

*Attribution: `1.0.1`.*

External aggregation preserves keys that could be missing in earlier results. [SPARK-2043](https://issues.apache.org/jira/browse/SPARK-2043)

### Large task results

*Attribution: `0.8.1`.*

Tasks can return large results without increasing Akka buffer sizes. The Spark UI shows a “result fetching” state while results are being retrieved.

### Legacy reducer count setting

*Attribution: `3.0.3`.*

`mapred.reduce.tasks` maps to the SQL shuffle partition count. Set it directly with `SET spark.sql.shuffle.partitions=64`. [SPARK-35168](https://issues.apache.org/jira/browse/SPARK-35168)

### Maximum size for a single SQL partition

*Attribution: `4.0-migration`.*

`spark.sql.maxSinglePartitionBytes` defaults to `128m`. Set it to `9223372036854775807` to restore the previous `Long.MaxValue` limit.

### Nondeterministic values across coalesce and union

*Attribution: `2.1.0`.*

Values already generated by nondeterministic expressions such as `rand()` stay the same through a subsequent `coalesce` or `union`.

### Removed blacklist configuration aliases

*Attribution: `4.1-migration`.*

Spark ignores configuration aliases matching `*.blacklist.*`. Replace them with their corresponding configuration keys introduced in Spark 3.1.0.

### Removed Spark logging trait

*Attribution: `2.0.0`.*

Replace references to `org.apache.spark.Logging` with SLF4J calls.

### Removed SparkContext metrics accessor

*Attribution: `2.0.0`.*

`SparkContext.metricsSystem` was removed. Update application code that calls the accessor.

### Removed TTL-based metadata cleanup

*Attribution: `2.0.0`.*

Remove TTL-based metadata cleanup settings when migrating a Spark configuration to 2.0.

### SparkContext configuration

*Attribution: `0.9.0`.*

Pass a `SparkConf` to `SparkContext` to configure the application. Java system properties still work. In tests, using a separate `SparkConf` for each context avoids leaving settings in shared system properties.
