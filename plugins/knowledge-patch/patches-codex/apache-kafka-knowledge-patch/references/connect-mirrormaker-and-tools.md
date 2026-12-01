# Connect, MirrorMaker, and tools

## Command connections, configuration, and group inspection

### CLI arguments and configuration paths (4.0-upgrade)

Pass multiple endpoints as `--bootstrap-server host1:9092,host2:9092`. Update scripts to load the bundled KRaft properties from `config/` after the removal of `config/kraft/`, and use `--topics-include` with `kafka-replica-verification` and `--bootstrap-server` with `kafka-verifiable-consumer`.

### Broker configuration changes from the CLI (4.0-upgrade)

`kafka-configs.sh` uses `IncrementalAlterConfigs` for broker configuration changes. Altering broker configs with the 4.0 tool requires a broker at 2.3 or later.

### Idempotent configuration deletion (4.3-upgrade)

`kafka-configs.sh --alter --delete-config` treats an absent key as a no-op, allowing the same deletion to be retried. Use `--bootstrap-controller` to manage overrides for offline brokers. [KAFKA-20506](https://issues.apache.org/jira/browse/KAFKA-20506)

### Removed configuration command option (4.1-upgrade)

Remove `--force` from `kafka-configs.sh` invocations. The formerly inert option has been removed.

### Feature levels on a specific node (4.2-upgrade)

Supply `--node-id` to `kafka-features.sh describe` to select the node whose feature levels are shown. Otherwise the command chooses an arbitrary node.

### Controller API versions (2026-12-apache-kafka-documentation)

The broker API versions tool can also report the API versions supported by a controller. [KAFKA-19663](https://issues.apache.org/jira/browse/KAFKA-19663)

### Group administration commands (4.0.0)

Use `kafka-groups.sh` to see all group types in a cluster and identify their types and protocols. Use `kafka-consumer-groups.sh` and `kafka-share-groups.sh` for details about consumer and share groups, respectively.

### ACL command connections (upgrade-guide)

With `kafka-acls.sh` in 4.0, connect through `--bootstrap-server` or `--bootstrap-controller`. Remove the retired `--authorizer`, `--authorizer-properties`, and `--zk-tls-config-file` flags from scripts. [Kafka 4.0 upgrade guide](https://kafka.apache.org/43/getting-started/upgrade/#notable-changes-in-400)

## Console, performance, and reset-tool migration

### Console producer batch size (4.2-upgrade)

Replace `--max-partition-memory-bytes` with `--batch-size` in `kafka-console-producer.sh` before the old option is removed in 5.0.

### CLI option names (4.2-upgrade)

Update scripts to use the 4.2 options below. The deprecated spellings are scheduled for removal in 5.0. [KIP-1147](https://cwiki.apache.org/confluence/x/DguWF)

- Replace `--property` with `--formatter-property key=value` in `kafka-console-consumer.sh` and `kafka-console-share-consumer.sh`, or with `--reader-property key=value` in `kafka-console-producer.sh`.
- Use `--command-property key=value` in place of `--producer-property` or `--consumer-property` in the console tools and `--producer-props` in `kafka-producer-perf-test.sh`. Both consumer performance tools now accept `--command-property` too.
- Use `--command-config <file>` in place of `--producer.config` or `--consumer.config` in the console, performance, and verifiable producer and consumer tools, including the console and performance share-consumer tools. It also replaces `--config` in `kafka-cluster.sh`, `--admin.config` in `kafka-leader-election.sh`, and `--config-file` in `kafka-streams-application-reset.sh`.
- Replace `--messages` with `--num-records` in `kafka-consumer-perf-test.sh` and `kafka-share-consumer-perf-test.sh`. The producer performance tool now accepts `--bootstrap-server` and `--reporting-interval`.

### Consumer performance topic patterns (4.2-upgrade)

In `kafka-consumer-perf-test.sh`, use `--include '^orders[.].*$'` to benchmark a set of topics matched by a regular expression. This is an alternative to `--topic`.

### Producer benchmark warmup (4.2.0)

Pass `--warmup-records 10000` to the producer performance test to exclude the first 10,000 records from its steady-state statistics. [KIP-1052](https://cwiki.apache.org/confluence/x/iIxyEg)

### End-to-end latency test inputs (4.2.0)

Update `EndToEndLatency` invocations to use named arguments. Use the optional key and header arguments to benchmark records with those fields. [KIP-1172](https://cwiki.apache.org/confluence/x/Awu9F)

### Application reset flags (streams-upgrade-guide)

Pass `--bootstrap-server` to `kafka-streams-application-reset.sh` in place of `--bootstrap-servers`. With the removal of `KStream.through()` in 4.0, the reset tool deprecates `--intermediate-topics`. [KIP-865](https://cwiki.apache.org/confluence/x/UY9rDQ) · [KIP-1087](https://cwiki.apache.org/confluence/x/Vo39Eg)

## Custom readers, decoders, and formatters

### Custom console and log tools (4.0-upgrade)

Implement `org.apache.kafka.tools.api.RecordReader` for custom `kafka-console-producer` readers and `org.apache.kafka.tools.api.Decoder` for custom `kafka-dump-log` decoders. These replace `kafka.common.MessageReader` and `kafka.serializer.Decoder`, respectively.

### Console consumer formatter classes (upgrade-guide)

In 4.0, use the `org.apache.kafka.tools.consumer` package for `DefaultMessageFormatter`, `LoggingMessageFormatter`, `NoOpMessageFormatter`, `OffsetsMessageFormatter`, `GroupMetadataMessageFormatter`, and `TransactionLogMessageFormatter`. Update any formatter class names in console consumer scripts. [Kafka 4.0 upgrade guide](https://kafka.apache.org/43/getting-started/upgrade/#notable-changes-in-400)

### Transaction log formatter state names (2026-12-apache-kafka-documentation)

`TransactionLogMessageFormatter` and `TransactionLogMessageParser` now emit the transaction state name in `transactionStatus`. Update scripts that read this field as a number. [KAFKA-20712](https://issues.apache.org/jira/browse/KAFKA-20712)

## Connect REST, task APIs, and plugins

### Kafka Connect task configuration endpoint (4.0.0)

Fetch task configurations with `GET /connectors/{connector}/tasks`. Kafka Connect 4.0 removes `GET /connectors/{connector}/tasks-config`.

### Kafka Connect Jakarta APIs (4.0.0)

Kafka Connect moves to Jakarta EE 10 APIs. Update custom extensions that depend on the affected Java EE APIs to use their Jakarta EE equivalents. [KIP-1032](https://cwiki.apache.org/confluence/x/uwrPEQ)

### Connect task callbacks (upgrade-guide)

Kafka Connect 4.0 removes the `SinkTask.onPartitionsRevoked(Collection<TopicPartition>)` and `SinkTask.onPartitionsAssigned(Collection<TopicPartition>)` callbacks. It also removes the single-argument `SourceTask.commitRecord(SourceRecord)` overload. [Kafka 4.0 upgrade guide](https://kafka.apache.org/43/getting-started/upgrade/#notable-changes-in-400)

### Side-by-side Connect plugin versions (4.1.0)

Install and run multiple versions of the same connector, converter, transformation, or predicate on one Connect cluster. This lets you stage plugin upgrades and roll back individual connectors on that cluster. [KIP-891](https://cwiki.apache.org/confluence/x/qY0ODg)

### Common Connect plugin interface (4.3.0)

Use `ConnectPlugin` to access the methods shared by all Kafka Connect plugin types. [KIP-1273](https://cwiki.apache.org/confluence/x/J4U8G)

## Connect worker policy, records, and internal topics

### Connect client overrides (downloads-and-release-notes)

Kafka Connect 3.0.0 enables per-connector client configuration overrides by default. Review the worker's override policy when upgrading a deployment that relied on the previous default to block overrides. [Kafka 3.0.0 downloads](https://kafka.apache.org/community/downloads/#300)

### Connector client override allowlist (4.2-upgrade)

Select `AllowlistConnectorClientConfigOverridePolicy` through `connector.client.config.override.policy` and specify the permitted client configuration keys in `connector.client.config.override.allowlist`. Kafka 5.0 makes this the default policy and removes `PrincipalConnectorClientConfigOverridePolicy`. [KIP-1188](https://cwiki.apache.org/confluence/x/2IkvFg)

### External JSON converter schemas (4.2.0)

Set `schema.content` on Connect's `JsonConverter` to supply a schema separately from the JSON payload. This lets records omit an embedded schema. [KIP-1054](https://cwiki.apache.org/confluence/x/q4tyEg)

### Nested fields in Connect record keys (2026-12-apache-kafka-documentation)

The `ValueToKey` transformation supports nested structures when deriving a record key from its value. [KAFKA-14228](https://issues.apache.org/jira/browse/KAFKA-14228)

### Kafka Connect internal topic creation (2026-12-apache-kafka-documentation)

Connect can configure whether it creates its internal topics, allowing deployments to provision those topics separately. [KAFKA-20430](https://issues.apache.org/jira/browse/KAFKA-20430)

## MirrorMaker replication and offset translation

### MirrorMaker 2 configuration sync (4.0-upgrade)

`MirrorSourceConnector` always uses incremental configuration updates, so the target brokers must be at least 2.3.0. Remove `use.incremental.alter.configs` and `add.source.alias.to.metrics` from connector settings, since the source alias is now always included in the metrics.

### MirrorMaker 2 user topics with internal suffixes (4.0.0)

MirrorMaker 2 can be configured to replicate user topics whose names end in `.internal` or `-internal`. [KIP-1074](https://cwiki.apache.org/confluence/x/jA3OEg)

### MirrorMaker 2 heartbeat replication (4.0.0)

Heartbeat-topic replication can be disabled per `MirrorSourceConnector`, so a single connector can handle heartbeats when several replicate between the same clusters. [KIP-1089](https://cwiki.apache.org/confluence/x/UwotEw)

### Batched remote offset translation (4.3.0)

Use `RemoteClusterUtils.translateOffsets()` to translate committed offsets for multiple consumer groups in one call. [KIP-1239](https://cwiki.apache.org/confluence/x/h4HMFw)
