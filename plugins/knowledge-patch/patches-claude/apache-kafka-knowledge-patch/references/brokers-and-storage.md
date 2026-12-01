# Brokers, Coordinators, and Storage

## Broker configuration and replication

### Broker ID configuration (2026-12-apache-kafka-documentation)

Kafka 4.4 deprecates the `broker.id` configuration. [KAFKA-18628](https://issues.apache.org/jira/browse/KAFKA-18628)

### Eligible Leader Replicas and minimum ISR (4.1-upgrade)

New clusters enable Eligible Leader Replicas (ELR) by default. Enabling ELR removes existing per-broker `min.insync.replicas` overrides, so set the value at cluster level if you need to customize the default.

### Replica fetcher minimum (4.2-upgrade)

`num.replica.fetchers` now requires a value of at least `1`.

### List configuration validation (4.2-upgrade)

Some settings formerly typed as strings are now lists, and list settings reject empty lists where a value is required and permit null defaults only for keys that already default to null. For settings that require unique entries, Kafka ignores duplicates and logs a warning. [KIP-1161](https://cwiki.apache.org/confluence/x/HArXF)

### Offset-commit acknowledgements (upgrade-guide)

Remove `offsets.commit.required.acks` from broker configuration when moving to 4.0. [KIP-1041](https://cwiki.apache.org/confluence/x/9YobEg)

## Log retention, timestamps, and recovery

### Broker log sizing and recovery (4.0-upgrade)

The minimum for `segment.bytes` and `log.segment.bytes` is now 1 MB. `num.recovery.threads.per.data.dir` defaults to `2`, up from `1`, which can increase disk I/O during recovery from an unclean shutdown.

### Broker record timestamp limits (upgrade-guide)

Replace `log.message.timestamp.difference.max.ms` with `log.message.timestamp.before.max.ms` and `log.message.timestamp.after.max.ms` in 4.0. Set the two bounds separately to control how far behind or ahead of the broker clock a record timestamp may be. [KIP-937](https://cwiki.apache.org/confluence/x/thQ0Dw)

### Future record timestamps (4.0-upgrade)

With `message.timestamp.type=CreateTime`, Kafka now rejects record timestamps more than one hour ahead by default. Change the budget with `message.timestamp.after.max.ms` on a topic or `log.message.timestamp.after.max.ms` on a broker.

### Indefinite topic retention (4.2-upgrade)

Set `cleanup.policy=` for indefinite retention. With `remote.storage.enable=true`, local segments still follow `log.local.retention.ms` and `log.local.retention.bytes`, while on topics without tiered storage you can still explicitly advance the log start offset with `deleteRecords`. [KIP-1161](https://cwiki.apache.org/confluence/x/HArXF)

### Log cleaner enablement (4.1-upgrade)

`log.cleaner.enable` is deprecated. Keep the cleaner enabled and plan for a minimum of one `log.cleaner.threads` when the deprecated setting is removed. [KIP-1148](https://cwiki.apache.org/confluence/x/XAyWF)

### Partition retention metrics (4.3.0)

Use the partition size percentage metrics to track how much of each topic partition's retention limit is in use. [KIP-1257](https://cwiki.apache.org/confluence/x/MAEXG)

## Log directory placement

### Cordoning log directories and excluding new partition placement (4.3-upgrade; 4.3.0)

Kafka 4.3 supports cordoning individual broker log directories. Set `cordoned.log.dirs` to prevent Kafka from placing new partitions in those directories when draining storage. [KIP-1066](https://cwiki.apache.org/confluence/x/Lg_TEg)

### Explicit assignments and cordoned log directories (2026-12-apache-kafka-documentation)

Kafka honors log-directory cordons when creating topics or partitions with explicit replica assignments. [KAFKA-20832](https://issues.apache.org/jira/browse/KAFKA-20832)

## Tiered storage workers and metadata

### Tiered storage worker settings (4.0-upgrade)

Replace any explicit `-1` for `remote.log.manager.copier.thread.pool.size` or `remote.log.manager.expiration.thread.pool.size` with a positive value, or use the new default of `10` for each. The default for `remote.log.manager.thread.pool.size` drops from `10` to `2`.

### Tiered storage follower pool migration and resizing (4.2-upgrade; 4.2.0)

Replace the deprecated `remote.log.manager.thread.pool.size` broker setting with `remote.log.manager.follower.thread.pool.size`.

Update `remote.log.manager.follower.thread.pool.size` dynamically to resize the follower partition thread pool while the broker is running. [KIP-1179](https://cwiki.apache.org/confluence/x/xAlWFQ)

### Remote log metadata startup hook (4.2.0)

Implement `BrokerReadyCallback` when a remote log metadata manager needs to wait for the broker before initializing. `TopicBasedRemoteLogMetadataManager` uses this hook to defer its initialization. [KIP-1197](https://cwiki.apache.org/confluence/x/Hg9JFg)

### Remote log metadata minimum ISR (4.3-upgrade)

`remote.log.metadata.topic.min.isr` defaults to `2`. For an existing `__remote_log_metadata` topic, update its `min.insync.replicas` with `kafka-configs.sh` if needed. [KIP-1235](https://cwiki.apache.org/confluence/x/yommFw)

### Remote log metadata Admin client (4.3-upgrade)

Prefix Admin client settings with `remote.log.metadata.admin.` to configure the Admin client used by `TopicBasedRemoteLogMetadataManager` independently. [KIP-1208](https://cwiki.apache.org/confluence/x/vYqhFg)

### Remote transaction index lookup (upgrade-guide)

Kafka 4.0 adds `RemoteLogMetadataManager.nextSegmentWithTxnIndex` for custom tiered-storage metadata managers. The broker uses it to find the next segment with a transaction index for consumers using `isolation.level=read_committed`. [KIP-1058](https://cwiki.apache.org/confluence/x/BwuTEg)

## Tiered storage replica bootstrap

### Tiered storage replica bootstrap (4.3-upgrade)

Set the dynamic broker property `follower.fetch.last.tiered.offset.enable=true` to let a new follower with no local data start fetching at the leader's earliest pending upload offset. The setting defaults to `false`. [KIP-1023](https://cwiki.apache.org/confluence/x/8op3EQ)

### Earliest pending tiered upload offset (4.3-upgrade)

Send `EARLIEST_PENDING_UPLOAD_TIMESTAMP` (`-6`) in a version 11 `ListOffsets` request to find the leader's earliest offset pending upload to tiered storage. [KIP-1023](https://cwiki.apache.org/confluence/x/8op3EQ)

## KRaft quorum operation

### Automatic KRaft controller joining (4.2-upgrade)

Set `controller.quorum.auto.join.enable=true` to let a controller join the voter set automatically. The setting defaults to `false`, and when enabled you must shut down a controller before removing it from the voter set to prevent it from rejoining. [KIP-853](https://cwiki.apache.org/confluence/x/nyH1D)

### KRaft controller registration (2026-12-apache-kafka-documentation)

KRaft supports unregistering controllers, so operators can remove a controller's registration when decommissioning it. [KAFKA-20395](https://issues.apache.org/jira/browse/KAFKA-20395)

### Configuration updates for dynamic KRaft controllers (4.3-upgrade)

Controllers in a dynamic quorum now support dynamic configuration updates. [KAFKA-18928](https://issues.apache.org/jira/browse/KAFKA-18928)

### KRaft fetch response limits (4.3.0)

Set `controller.quorum.fetch.max.bytes` and `controller.quorum.fetch.snapshot.max.bytes` to limit the data returned for KRaft `Fetch` and `FetchSnapshot` requests, respectively. [KIP-1219](https://cwiki.apache.org/confluence/x/yQkGFw)

## Group coordinator configuration

### Group protocol configuration (4.3-upgrade)

`group.coordinator.rebalance.protocols` is deprecated and will be removed in 5.0. In 5.0 all group protocols are enabled, with availability controlled by `group.version`, `streams.version`, and `share.version` through `kafka-features.sh`. [KIP-1237](https://cwiki.apache.org/confluence/x/jIqmFw)

### Group coordinator background threads (4.3-upgrade)

`group.coordinator.background.threads` controls the pool that updates regular expression subscriptions. It defaults to two threads, up from one. [KIP-1263](https://cwiki.apache.org/confluence/x/DIE8G)

### Group assignment intervals (4.3-upgrade)

Assignment updates now default to an interval of 1,000 ms, up from an effective value of zero. Tune the intervals for consumer, share, and Streams groups with `group.consumer.assignment.interval.ms`, `group.share.assignment.interval.ms`, and `group.streams.assignment.interval.ms`, with per-group overrides and broker-controlled bounds. [KIP-1263](https://cwiki.apache.org/confluence/x/DIE8G)

### Coordinator cached and append buffer caps (4.3-upgrade; 4.3.0)

Set `group.coordinator.cached.buffer.max.bytes` and `share.coordinator.cached.buffer.max.bytes` to cap the buffer size each coordinator retains for reuse. [KIP-1196](https://cwiki.apache.org/confluence/x/hA5JFg)

Set `group.coordinator.append.max.buffer.size` and `share.coordinator.append.max.buffer.size` to cap the buffers the group and share coordinators use for appends. Kafka also exposes metrics for buffer usage. [KIP-1196](https://cwiki.apache.org/confluence/x/hA5JFg)
