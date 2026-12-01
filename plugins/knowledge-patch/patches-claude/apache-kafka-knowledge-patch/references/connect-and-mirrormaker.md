# Kafka Connect and MirrorMaker

## Plugin and worker migration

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

### Kafka Connect internal topic creation (2026-12-apache-kafka-documentation)

Connect can configure whether it creates its internal topics, allowing deployments to provision those topics separately. [KAFKA-20430](https://issues.apache.org/jira/browse/KAFKA-20430)

## Client override policies

### Connect client overrides (downloads-and-release-notes)

Kafka Connect 3.0.0 enables per-connector client configuration overrides by default. Review the worker's override policy when upgrading a deployment that relied on the previous default to block overrides. [Kafka 3.0.0 downloads](https://kafka.apache.org/community/downloads/#300)

### Connector client override allowlist (4.2-upgrade)

Select `AllowlistConnectorClientConfigOverridePolicy` through `connector.client.config.override.policy` and specify the permitted client configuration keys in `connector.client.config.override.allowlist`. Kafka 5.0 makes this the default policy and removes `PrincipalConnectorClientConfigOverridePolicy`. [KIP-1188](https://cwiki.apache.org/confluence/x/2IkvFg)

## Record conversion and keys

### External JSON converter schemas (4.2.0)

Set `schema.content` on Connect's `JsonConverter` to supply a schema separately from the JSON payload. This lets records omit an embedded schema. [KIP-1054](https://cwiki.apache.org/confluence/x/q4tyEg)

### Nested fields in Connect record keys (2026-12-apache-kafka-documentation)

The `ValueToKey` transformation supports nested structures when deriving a record key from its value. [KAFKA-14228](https://issues.apache.org/jira/browse/KAFKA-14228)

## MirrorMaker replication and operations

### MirrorMaker 2 configuration sync (4.0-upgrade)

`MirrorSourceConnector` always uses incremental configuration updates, so the target brokers must be at least 2.3.0. Remove `use.incremental.alter.configs` and `add.source.alias.to.metrics` from connector settings, since the source alias is now always included in the metrics.

### MirrorMaker 2 user topics with internal suffixes (4.0.0)

MirrorMaker 2 can be configured to replicate user topics whose names end in `.internal` or `-internal`. [KIP-1074](https://cwiki.apache.org/confluence/x/jA3OEg)

### MirrorMaker 2 heartbeat replication (4.0.0)

Heartbeat-topic replication can be disabled per `MirrorSourceConnector`, so a single connector can handle heartbeats when several replicate between the same clusters. [KIP-1089](https://cwiki.apache.org/confluence/x/UwotEw)

### Batched remote offset translation (4.3.0)

Use `RemoteClusterUtils.translateOffsets()` to translate committed offsets for multiple consumer groups in one call. [KIP-1239](https://cwiki.apache.org/confluence/x/h4HMFw)

### MirrorMaker metric name migration (4.3.0)

Set `metric.names.formats` on `MirrorSourceConnector` and `MirrorCheckpointConnector` to opt in to the KIP-877 metric names. The existing metric names are deprecated and scheduled for removal in 5.0. [KIP-1280](https://cwiki.apache.org/confluence/x/a4s8G)
