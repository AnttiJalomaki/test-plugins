# Kafka Streams

## Upgrade, rollback, and API migration

### Streams upgrade target (4.3-upgrade)

Upgrade Streams applications directly to 4.3.1 to pick up the fix for the critical native RocksDB memory leak in 4.3.0 and a fix for stale offsets that can cause `OffsetOutOfRangeException` on restart. [KAFKA-20616](https://issues.apache.org/jira/browse/KAFKA-20616) · [KAFKA-20663](https://issues.apache.org/jira/browse/KAFKA-20663)

### Kafka Streams patch upgrade (4.1-upgrade)

Use at least Kafka Streams 4.1.1 on the 4.1 line to fix the 4.1.0 memory leak affecting range scans, session and sliding windows, stream-stream joins, and foreign-key joins. The same patch addresses a potential data-loss issue. [KAFKA-19748](https://issues.apache.org/jira/browse/KAFKA-19748) · [KAFKA-19479](https://issues.apache.org/jira/browse/KAFKA-19479)

### Streams transformer migration (4.0-upgrade)

Use 4.0.1 or later when migrating from the removed `KStream.transformValues()` to `processValues()`. It contains the fix for the migration issue tracked in KAFKA-19668.

### Rolling upgrade across the 3.5 serialization change (streams-upgrade-guide)

For a rolling upgrade to Streams 4.3 from 2.4 through 3.4, set `upgrade.from` to the old major/minor version (for example, `upgrade.from=3.4`) during the first rollout, then remove it and roll every instance again. This stages the foreign-key join and repartition serialization changes. [KIP-904](https://cwiki.apache.org/confluence/x/P5VbDg)

### Downgrading across the 3.5 repartition format change (streams-upgrade-guide)

Before downgrading to 3.4 or earlier, roll out `upgrade.from` set to the target version while still running the newer binaries. Wait for the application to process all in-flight repartition records written in the new format before deploying the older binaries. [Streams upgrade guide](https://kafka.apache.org/43/streams/upgrade-guide/#notable-compatibility-changes-in-past-releases)

### Rolling migration from exactly-once v1 (streams-upgrade-guide)

For an application using `processing.guarantee=exactly_once`, first roll to Streams 3.0.x with that value, then roll again with `processing.guarantee=exactly_once_v2` on brokers 2.5 or later. A Streams 2.6–2.8 deployment already using `exactly_once_beta` can switch to `exactly_once_v2` during the 3.x upgrade rollout. [Streams upgrade guide](https://kafka.apache.org/43/streams/upgrade-guide/#notable-compatibility-changes-in-past-releases)

### RocksDB downgrade across Streams 3.0 (streams-upgrade-guide)

When rolling back from 3.0 or later to 2.8 or earlier, stop each instance and remove its newer local RocksDB stores before starting it on the older version. The older RocksDB can then rebuild changelog-backed stores in its own format. [Streams upgrade guide](https://kafka.apache.org/43/streams/upgrade-guide/#notable-compatibility-changes-in-past-releases)

### Streams rollback and local RocksDB state (4.0-upgrade)

Kafka Streams 4.0 can write RocksDB format 6, which requires the newer RocksDB library. To roll back a changelog-backed store, remove its local RocksDB state written by 4.0 so the older application can restore the store from its changelog.

### Streams downgrade to 4.2 or earlier (4.3-upgrade)

Older Streams versions fail to open a RocksDB store containing the 4.3 `offsets` column family. For a downgrade, stop each instance, delete its local `state.dir`, and start the older version to restore state from the changelogs. [KIP-1035](https://cwiki.apache.org/confluence/x/uYvOEg)

### Streams Scala deprecation (4.3-upgrade)

The `kafka-streams-scala` module, including `org.apache.kafka.streams.scala`, is deprecated in 4.3 and scheduled for removal in 5.0. Migrate to the Java API. (Streams upgrade guide)

### Streams join-window API exceptions (upgrade-guide)

Kafka Streams 4.0 removes public APIs deprecated in 3.6 or earlier, with two join-window exceptions that are still available in 4.0, `JoinWindows.of()` and `JoinWindows.grace()`. [KAFKA-17531](https://issues.apache.org/jira/browse/KAFKA-17531)

### Custom Streams RocksDB configuration (4.0-upgrade)

If you provide a `rocksdb.config.setter`, replace the removed compressed block cache setters with `BlockBasedTableConfig.setCache(...)` and adapt custom loggers to the `LoggerInterface` parameter of `Options.setLogger(...)`. The `number-open-files` metric now always returns `-1`.

### Streams source offset reset (4.0-upgrade)

Use `org.apache.kafka.streams.AutoOffsetReset` with the new `Topology` and `Consumed` overloads when setting a source's reset policy. This class replaces the deprecated `Topology.AutoOffsetReset`.

### Windowed SerDe configuration ownership (4.1.0)

Kafka moved the definitions of `window.size.ms` and `windowed.inner.class.serde` out of `StreamsConfig` and into the time- and session-windowed serializer and deserializer classes. Use those classes as the reference when configuring windowed keys. [KIP-1020](https://cwiki.apache.org/confluence/x/lAtYEQ)

### Streams BrokerNotFoundException deprecation (4.2-upgrade)

`org.apache.kafka.streams.errors.BrokerNotFoundException` is deprecated and scheduled for removal in the next major release. [KIP-1195](https://cwiki.apache.org/confluence/x/8AxJFg)

### Public Streams Bytes API (4.3.0)

The `Bytes` utility class is now part of the public Kafka Streams API and appears in its Javadoc. [KIP-1247](https://cwiki.apache.org/confluence/x/DYTMFw)

### Application reset flags (streams-upgrade-guide)

Pass `--bootstrap-server` to `kafka-streams-application-reset.sh` in place of `--bootstrap-servers`. With the removal of `KStream.through()` in 4.0, the reset tool deprecates `--intermediate-topics`. [KIP-865](https://cwiki.apache.org/confluence/x/UY9rDQ) · [KIP-1087](https://cwiki.apache.org/confluence/x/Vo39Eg)

## Rebalance protocols, assignment, and group administration

### Streams rebalance protocol activation (4.1-upgrade)

Try the disabled-by-default early-access protocol on a disposable Kafka 4.1 cluster with 4.1 clients. Set `unstable.feature.versions.enable=true` on controllers and brokers, `unstable.api.versions.enable=true` on brokers, and `group.protocol=streams` in the Streams application. [KIP-1071](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1071%3A+Streams+Rebalance+Protocol)

The feature can already be enabled when storage is formatted with unstable APIs enabled and without an explicit metadata version. Run `describe` to check `streams.version`, run `upgrade` only if its `FinalizedVersionLevel` is below `1`, then rerun `describe` to verify the result.

```sh
bin/kafka-features.sh --bootstrap-server localhost:9092 describe
bin/kafka-features.sh --bootstrap-server localhost:9092 upgrade --feature streams.version=1
```

### Streams group identity (4.1-upgrade)

Switching between the classic and Streams protocols requires a fresh group in either direction. For `group.protocol=streams`, choose an `application.id` unused by classic Streams applications, consumer groups, or share groups. To reuse the ID of an existing classic consumer group, delete that group with `kafka-consumer-groups.sh`, which also deletes its committed offsets.

### Early-access Streams limits (4.1-upgrade)

Use the sticky task assignor and explicit topic subscriptions. Early access excludes static membership and CLI offset resets, and significant topology changes such as adding source topics or changing the number of subtopologies require a new Streams group.

### Streams rebalance protocol migration (4.2-upgrade)

The core Streams Rebalance Protocol is production-ready in 4.2. You can create new Streams groups on 4.2.0, and offline migration from classic groups is safe starting with 4.2.1. [KAFKA-20254](https://issues.apache.org/jira/browse/KAFKA-20254)

### Static membership for Streams groups (2026-12-apache-kafka-documentation)

Static membership is available with `group.protocol=streams`, allowing a Streams instance to keep its member identity across restarts. [KAFKA-20169](https://issues.apache.org/jira/browse/KAFKA-20169)

### Streams group administration (4.1-upgrade)

Use `kafka-streams-groups.sh` to list, describe, or delete Streams groups. Set `streams.session.timeout.ms`, `streams.heartbeat.interval.ms`, and `streams.num.standby.replicas` on the group, since the broker ignores client-side values for these settings.

```sh
bin/kafka-configs.sh --bootstrap-server localhost:9092 --alter --entity-type groups --entity-name wordcount --add-config streams.num.standby.replicas=1
```

### Broker-side Streams assignors (2026-12-apache-kafka-documentation)

Brokers can run custom task assignors for groups using the Streams rebalance protocol. The Streams assignor API is exposed in a public module. [KAFKA-20683](https://issues.apache.org/jira/browse/KAFKA-20683) · [KAFKA-20790](https://issues.apache.org/jira/browse/KAFKA-20790)

### Streams group topology descriptions (2026-12-apache-kafka-documentation)

Implement `StreamsGroupTopologyDescriptionPlugin` to provide a topology description plugin, or use the supplied `InMemoryTopologyDescriptionPlugin`. Streams clients publish descriptions that operators can retrieve through the Admin client or CLI. [KAFKA-20622](https://issues.apache.org/jira/browse/KAFKA-20622) · [KAFKA-20625](https://issues.apache.org/jira/browse/KAFKA-20625) · [KAFKA-20626](https://issues.apache.org/jira/browse/KAFKA-20626)

### Public task assignor configuration (streams-upgrade-guide)

In Streams 3.8 or later, set `task.assignor.class` to the fully qualified name of an implementation of `org.apache.kafka.streams.processor.assignment.TaskAssignor`. Migrate from `internal.task.assignor.class` and use the public `StickyTaskAssignor` implementation to retain sticky assignment. Leaving the setting unset uses the high-availability assignor. [KIP-924](https://cwiki.apache.org/confluence/x/PxU0Dw)

### Rack-aware task placement (streams-upgrade-guide)

Set `rack.aware.assignment.tags=zone` and a per-instance value such as `client.tag.zone=us-east-1a` to spread standby tasks across zones. With 3.7, `rack.aware.assignment.strategy=balance_subtopology` is available for rack-aware assignment that also balances tasks by subtopology. [KIP-708](https://cwiki.apache.org/confluence/x/UQ5RCg) · [Streams configuration](https://kafka.apache.org/43/documentation/streams/developer-guide/config-streams.html#rack-aware-assignment-strategy)

## Topology construction, joins, and partitioning

### Explicit Streams internal resource names (4.1-upgrade)

Enable `StreamsConfig.ENSURE_EXPLICIT_INTERNAL_RESOURCE_NAMING_CONFIG` to reject a topology at startup if any internal topic or state store has a generated name. [KIP-1111](https://cwiki.apache.org/confluence/x/4Y_MEw)

```java
props.put(StreamsConfig.ENSURE_EXPLICIT_INTERNAL_RESOURCE_NAMING_CONFIG, true);
```

### Processor wrappers at topology construction (4.0-upgrade)

Set `StreamsConfig.PROCESSOR_WRAPPER_CLASS_CONFIG` to your `ProcessorWrapper` class or class name and pass those settings through `TopologyConfig` to the `StreamsBuilder(TopologyConfig)` or `Topology(TopologyConfig)` constructor. The wrapper can replace processor suppliers, including those for DSL operators, while the topology is built.

### KTable foreign-key extraction (4.0-upgrade)

Both Java and Scala foreign-key joins can extract the foreign key from the left table's key and value. The Java overload takes a `BiFunction`, as in `left.join(right, (key, value) -> key + "/" + value, (leftValue, rightValue) -> rightValue)` for string keys and values.

### Keys in stream–global-table joins (2026-12-apache-kafka-documentation)

A `KStream`–`GlobalKTable` join can expose both the original stream key and the mapped key used for the table lookup. [KAFKA-20787](https://issues.apache.org/jira/browse/KAFKA-20787)

### Null join keys in 3.7 (streams-upgrade-guide)

Left stream-stream and stream-table joins now pass left records with null keys to the joiner with a null right value. The same applies to a null mapped key in a left stream-global-table join or a null extracted foreign key in a left foreign-key table-table join. Outer stream-stream joins do this for either side. To preserve the previous behavior, filter the applicable null keys before joining. [KIP-962](https://cwiki.apache.org/confluence/x/f5CzDw)

### Stream-table join grace period (streams-upgrade-guide)

Starting in 3.6, configure a grace period with `Joined.with(keySerde, streamSerde, tableSerde).withGracePeriod(Duration.ofSeconds(30))`. The joined table must be materialized as a versioned store. [KIP-923](https://cwiki.apache.org/confluence/x/lAs0Dw)

### Versioned-store operator limits (streams-upgrade-guide)

Versioned stores are opt-in. A stream-table join against a versioned table looks up the table value as of the stream record's timestamp. Reserve versioned stores for topologies that can avoid `suppress()` and global KTables. [KIP-914](https://cwiki.apache.org/confluence/x/QorFDg)

### KTable aggregation updates to the same group (streams-upgrade-guide)

Starting in 3.5, a grouped KTable update whose old and new values map to the same group applies a single update to the aggregate. Downstream processors no longer receive an intermediate result between removing the old value and adding the new one. [KIP-904](https://cwiki.apache.org/confluence/x/P5VbDg)

### Custom partitioners in foreign-key table joins (streams-upgrade-guide)

For a foreign-key KTable join against inputs using custom partitioners, supply the matching `StreamPartitioner` implementations through `TableJoined`. This lets the join route records to the partitions holding the corresponding table rows. [KIP-775](https://cwiki.apache.org/confluence/x/-QhACw)

### Stream partitioner multicast (streams-upgrade-guide)

Migrate `StreamPartitioner.partition()` to `partitions()`, which returns an `Optional<Set<Integer>>`. Return `Optional.of(Set.of(0, 1))` to send to partitions 0 and 1 of a topic with both partitions, or `Optional.of(Set.of())` to drop the record. [KIP-873](https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=211883356)

### Headers in Streams partitioning (2026-12-apache-kafka-documentation)

Custom `StreamPartitioner` implementations can use record headers when selecting partitions. [KAFKA-20197](https://issues.apache.org/jira/browse/KAFKA-20197)

### Removing a custom partition grouper (streams-upgrade-guide)

Check whether removing `partition.grouper` changes which tasks the topology creates. If tasks change, reset the application as part of the upgrade to remove state and offsets associated with the previous grouping. [KIP-528](https://cwiki.apache.org/confluence/x/BwzABw)

## State stores, headers, and recovery

### Default DSL store suppliers (streams-upgrade-guide)

In 3.7, replace `default.dsl.store` with `dsl.store.suppliers.class` to set the default store implementation for the DSL. Use `BuiltInDslStoreSuppliers.RocksDBDslStoreSuppliers.class` for the legacy `ROCKS_DB` setting or `BuiltInDslStoreSuppliers.InMemoryDslStoreSuppliers.class` for `IN_MEMORY`. [Streams upgrade guide](https://kafka.apache.org/43/streams/upgrade-guide/#streams-api-changes-in-370)

```java
props.put("dsl.store.suppliers.class", BuiltInDslStoreSuppliers.InMemoryDslStoreSuppliers.class);
```

### Source-backed Processor API state stores (streams-upgrade-guide)

Streams 3.8 supports read-only Processor API stores backed by their source topic. Streams restores these stores from that topic without creating a dedicated changelog topic. [KIP-813](https://cwiki.apache.org/confluence/x/q53kCw)

### Store-managed changelog offsets (4.3-upgrade)

Streams 4.3 migrates per-task `.checkpoint` files automatically on first startup and tracks changelog offsets per store. Custom `StateStore` implementations can opt in through `managesOffsets()`, `commit(Map<TopicPartition, Long>)`, and `committedOffset(TopicPartition)`. [KIP-1035](https://cwiki.apache.org/confluence/x/uYvOEg)

### RocksDB offset durability (4.3-upgrade)

A Streams commit writes the offset to RocksDB, and it reaches disk on a memtable flush or clean store close. After an unclean shutdown, a persisted offset older than the changelog's start can surface as `OffsetOutOfRangeException` or `TaskCorruptedException` and trigger a full restore. [KIP-1035](https://cwiki.apache.org/confluence/x/uYvOEg)

### Startup cleanup of local Streams state (4.3-upgrade)

Set `state.cleanup.dir.max.age.ms` to purge local state directories and checkpoint files at startup when their last modification exceeds that age. [KIP-1259](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1259%3A+Add+configuration+to+wipe+Kafka+Streams+local+state+on+startup)

### Streams state-directory permissions (4.2-upgrade)

Set `allow.os.group.write.access=true` to let the OS group write to state-store directories that Kafka Streams creates. [KIP-1230](https://cwiki.apache.org/confluence/x/jgl3Fw)

### Header-aware Processor API stores (4.3-upgrade)

Opt in with matching supplier and builder factories on `Stores`. Adopt the format in a single rolling bounce using the existing changelog format. RocksDB migrates legacy rows on access and reads them with empty headers until rewritten. After migrating, clear local store data and restore from the changelog to roll back. Existing Interactive Queries `store()` facades expose only values or `ValueAndTimestamp`. [KIP-1271](https://cwiki.apache.org/confluence/x/QIM8G)

- `persistentTimestampedKeyValueStoreWithHeaders` with `timestampedKeyValueStoreWithHeadersBuilder`
- `persistentTimestampedWindowStoreWithHeaders` with `timestampedWindowStoreWithHeadersBuilder`
- `persistentSessionStoreWithHeaders` with `sessionStoreWithHeadersBuilder`

### Header-aware DSL stores (4.3-upgrade)

Set `dsl.store.format=HEADERS` to opt supported DSL operators into header-aware state stores. The configuration accepts `DEFAULT` and `HEADERS`, while store-supplier APIs take `DslStoreFormat.PLAIN`, `TIMESTAMPED`, or `HEADERS`. Customize an operator with `Materialized.withStoreType(...)` and custom `DslStoreSuppliers` or with an explicit header-aware supplier. [KIP-1285](https://cwiki.apache.org/confluence/x/4ow8G)

```java
Properties props = new Properties();
props.put(StreamsConfig.DSL_STORE_FORMAT_CONFIG, "HEADERS");
```

### DSL store supplier migration (4.3-upgrade)

Use `DslStoreFormat`-based constructors in place of the deprecated boolean constructors on `DslKeyValueParams` and `DslWindowParams` and the three-argument constructor on `DslSessionParams`. The two `isTimestamped()` accessors are also deprecated. [KIP-1285](https://cwiki.apache.org/confluence/x/4ow8G)

### DSL result headers (4.3-upgrade)

Aggregations, KTable-KTable joins, materialized `KTable.mapValues`, `KStream.toTable()`, and `StreamsBuilder.table()` write empty headers to their materialized stores. Stream-stream join window stores retain source headers, while join results may carry only the triggering record's headers. Suppression and left/outer stream-stream join buffers drop headers. [KIP-1285](https://cwiki.apache.org/confluence/x/4ow8G)

## Interactive Queries and isolation

### Interactive Query exceptions (streams-upgrade-guide)

Handle `UnknownStateStoreException` for a store absent from the topology, `StreamsNotStartedException` when the client is still in `CREATED`, and `InvalidStateStorePartitionException` for a nonexistent partition. These cases are separate from a known store that is temporarily unavailable. [KIP-216](https://cwiki.apache.org/confluence/x/0JpzB)

### IQv2 range bounds and order (streams-upgrade-guide)

Starting in 3.6, pass `null` to `RangeQuery.withRange(lower, upper)` for an open bound. In 3.7, add `.withAscendingKeys()` or `.withDescendingKeys()` to request key ordering within each partition. [KIP-941](https://cwiki.apache.org/confluence/x/_Rk0Dw) · [KIP-985](https://cwiki.apache.org/confluence/x/eKCzDw)

### Timestamped IQv2 results (streams-upgrade-guide)

In 3.7, use `TimestampedKeyQuery` or `TimestampedRangeQuery` to get `ValueAndTimestamp` results from a timestamped key-value store. `KeyQuery` and `RangeQuery` now return the underlying values for those stores. [KIP-992](https://cwiki.apache.org/confluence/x/TYxEE)

### Versioned-store IQv2 queries (streams-upgrade-guide)

For an as-of lookup, use `VersionedKeyQuery.withKey(key).asOf(instant)` to return the latest record whose timestamp is at or before the requested instant. Use `MultiVersionedKeyQuery.withKey(key)` with `fromTime(Instant)`, `toTime(Instant)`, or both to retrieve versions over a time range. [KIP-960](https://cwiki.apache.org/confluence/x/qo_zDw) · [KIP-968](https://cwiki.apache.org/confluence/x/WpSzDw)

### Header-aware Interactive Queries (2026-12-apache-kafka-documentation)

For IQv2 key-value lookups that need headers, use `TimestampedKeyWithHeadersQuery` or `TimestampedRangeWithHeadersQuery`. For timestamped window stores, use `TimestampedWindowKeyWithHeadersQuery` or `TimestampedWindowRangeWithHeadersQuery`. [KAFKA-20703](https://issues.apache.org/jira/browse/KAFKA-20703) · [KAFKA-20704](https://issues.apache.org/jira/browse/KAFKA-20704) · [KAFKA-20705](https://issues.apache.org/jira/browse/KAFKA-20705) · [KAFKA-20706](https://issues.apache.org/jira/browse/KAFKA-20706)

### Transactional Streams state and query isolation (2026-12-apache-kafka-documentation)

Streams state stores support transactional updates, and Interactive Queries support a configurable isolation level. On `TimestampedWindowStoreWithHeaders` and `SessionStoreWithHeaders`, pass an `IsolationLevel` to `store.readOnly(isolationLevel)` to select the read-only view's isolation. [KAFKA-14412](https://issues.apache.org/jira/browse/KAFKA-14412) · [KAFKA-20496](https://issues.apache.org/jira/browse/KAFKA-20496) · [KAFKA-20798](https://issues.apache.org/jira/browse/KAFKA-20798)

### Failed single-partition query results (2026-12-apache-kafka-documentation)

When the only queried partition returns a failure, `StateQueryResult.getOnlyPartitionResult()` returns the failed result. Check the result before reading its value. [KAFKA-15768](https://issues.apache.org/jira/browse/KAFKA-15768)

## Error handling and runtime control

### Streams exception handlers (4.0-upgrade)

Replace `default.deserialization.exception.handler` with `deserialization.exception.handler` and `default.production.exception.handler` with `production.exception.handler`. The production handler now receives retriable `TimeoutException`s and defaults to `RETRY`, while a custom handler can return `CONTINUE` or `FAIL` to stop retrying.

### Streams dead-letter queue and production handlers (4.2-upgrade)

Set `errors.dead.letter.queue.topic.name` to forward error records to a dead-letter topic when using `DefaultProductionExceptionHandler`. Custom handlers must build the dead-letter records themselves and may ignore the setting. Migrate custom production handlers to `handleError` and `handleSerializationError`, which return `ProductionExceptionHandler.Response` in place of `ProductionExceptionHandlerResponse`. [KIP-1034](https://cwiki.apache.org/confluence/x/HwviEQ)

### Raw source records in Streams error contexts (4.2.0)

Streams exception handlers can access raw source-record bytes through their error context. Use those bytes when a custom handler needs to preserve the original input in a dead-letter record. [KIP-1034](https://cwiki.apache.org/confluence/x/HwviEQ)

### Global store processing exception handler (4.3-upgrade)

Set `processing.exception.handler.global.enabled=true` to invoke the configured `ProcessingExceptionHandler` for failures during global store and global KTable processing. Dead-letter queues are unavailable for this path in 4.3. [KIP-1270](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1270%3A+Extend+ProcessExceptionalHandler+for+GlobalThread)

### Error state after stream-thread failure (streams-upgrade-guide)

`ERROR` is terminal, with `PENDING_ERROR` while resources close. A client with no live stream threads does not automatically enter `ERROR` because threads can be added at runtime. Return `REPLACE_THREAD` from a `StreamsUncaughtExceptionHandler` for failures where the thread should be restarted. [KIP-696](https://cwiki.apache.org/confluence/x/lCvZCQ)

### Per-task timeout (streams-upgrade-guide)

Use `task.timeout.ms` to bound how long a task can go without progress after a client timeout. The default is five minutes, and Streams retries the affected task on subsequent iterations until the budget expires. Streams forwards `retries` to its internal clients, while the task budget controls retries in the Streams runtime. [KIP-572](https://cwiki.apache.org/confluence/x/5ArcC)

### Streams thread removal timing (4.2-upgrade)

`KafkaStreams.removeStreamThread()` can return while the thread's consumer is still a group member. The consumer leaves the group after the stream thread finishes running.

### Streams close options (4.2-upgrade)

Pass the top-level `org.apache.kafka.streams.CloseOptions` to `KafkaStreams.close()` to specify the timeout and whether the consumer should leave the group. The nested `KafkaStreams.CloseOptions` type and its overload are deprecated. [KIP-1153](https://cwiki.apache.org/confluence/x/QAq9F)

### Pausing a Streams instance (streams-upgrade-guide)

`KafkaStreams.pause()` suspends record processing and punctuation on that instance. Polling continues to maintain group membership, and the instance may still commit offsets while paused. [KIP-834](https://cwiki.apache.org/confluence/pages/viewpage.action?pageId=211882832)

### Streams punctuator start time (4.2-upgrade)

A Streams processor can supply an explicit start time for punctuation, so its schedule can be anchored independently of when it registers the punctuator. [KIP-1146](https://cwiki.apache.org/confluence/x/9QqWF)

### Configuring a Kafka client supplier (streams-upgrade-guide)

Set `default.client.supplier` to your `KafkaClientSupplier` implementation to configure Streams' internal client creation without changing application code. [KIP-884](https://cwiki.apache.org/confluence/x/AZfGDQ)

### Repartition-topic purge interval (streams-upgrade-guide)

Set `repartition.purge.interval.ms` to control how often Streams issues delete-record requests for consumed data in its infinite-retention repartition topics. This interval can be set independently of `commit.interval.ms`. [KIP-811](https://cwiki.apache.org/confluence/x/JY-kCw)

## Metrics and diagnostics

### Broker-side Streams metrics (4.0-upgrade)

The KIP-714 broker plugin can collect Streams runtime metrics, including numeric counterparts of string metrics at the `INFO` recording level. Look up the global consumer UUID in `ClientInstanceIds` using the global stream-thread name with `-global-consumer` appended.

### Kafka Streams state metrics (4.0.0)

Kafka Streams exposes separate state metrics for the client instance and for each stream thread. [KIP-1091](https://cwiki.apache.org/confluence/x/IgstEw)

### Streams rebalance and client-state metrics (4.2-upgrade)

With the Streams Rebalance Protocol, update rebalance dashboards to use the thread-level `tasks-revoked-latency-avg`, `tasks-revoked-latency-max`, `tasks-assigned-latency-avg`, `tasks-assigned-latency-max`, `tasks-lost-latency-avg`, and `tasks-lost-latency-max` metrics. The Streams `client-state` metric also now carries an `application-id` tag. [KIP-1216](https://cwiki.apache.org/confluence/x/ywnxFg) · [KIP-1221](https://cwiki.apache.org/confluence/x/jQobFw)

### Streams ratio metrics (4.3-upgrade)

The Streams thread metrics `commit-ratio`, `process-ratio`, `punctuate-ratio`, and `poll-ratio` and the state updater metrics `active-restore-ratio`, `standby-restore-ratio`, `idle-ratio`, and `checkpoint-ratio` now divide time spent in the action by total elapsed time in a rolling measurement window. The window depends on `metrics.sample.window.ms` and `metrics.num.samples`.

### State-store iterator leak metrics (streams-upgrade-guide)

Use `num-open-iterators` and `oldest-iterator-open-since-ms` to detect unclosed iterators, and `iterator-duration-avg` and `iterator-duration-max` to track iterator lifetime. These 3.8 store-level metrics also cover in-memory and custom stores. [KIP-989](https://cwiki.apache.org/confluence/x/9KCzDw)

### In-memory state store key counts (4.3.0)

Kafka Streams exposes metrics that count the keys in in-memory state stores. [KIP-1250](https://cwiki.apache.org/confluence/x/noTMFw)

### Stream-thread summary interval (streams-upgrade-guide)

Set `log.summary.interval.ms` in Streams 3.9 or later to control the stream threads' runtime summary logging interval. It defaults to 120,000 ms. [KIP-1049](https://cwiki.apache.org/confluence/x/fwpeEg)
