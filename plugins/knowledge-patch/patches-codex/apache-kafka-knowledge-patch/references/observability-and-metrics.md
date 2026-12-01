# Observability and metrics

## Logging migration and collection

### Log4j configuration migration (4.0.0)

Use `log4j-transform-cli` to convert a Log4j 1 configuration to Log4j 2. Existing Log4j 1 configurations can also run through the compatibility bridge, subject to its limitations. [Converter](https://logging.staged.apache.org/log4j/transform/cli.html) · [Bridge limitations](https://logging.apache.org/log4j/2.x/migrate-from-log4j1.html#limitations-of-the-log4j-1-x-bridge)

### Kafka appender migration (upgrade-guide)

Replace `KafkaLog4jAppender` with Log4j 2's `KafkaAppender` when moving to Kafka 4.0. [KafkaAppender documentation](https://logging.apache.org/log4j/2.x/manual/appenders.html#KafkaAppender)

### Rotated state-change log filename (4.0-upgrade)

The bundled Log4j2 configuration in 4.0.0 rotates `state-change.log` to `stage-change.log.[date]`. Match that filename when collecting rotated logs from 4.0.0 and switch back to `state-change.log.[date]` on 4.0.1.

### Log cleaner logging (4.1-upgrade)

In custom `log4j2.yaml` files, replace `kafka.log.LogCleaner` with `org.apache.kafka.storage.internals.log.LogCleaner`. The bundled configuration also routes `org.apache.kafka.storage.internals.log.LogCleaner$CleanerThread` and `org.apache.kafka.storage.internals.log.Cleaner` to `CleanerAppender`.

### Stream-thread summary interval (streams-upgrade-guide)

Set `log.summary.interval.ms` in Streams 3.9 or later to control the stream threads' runtime summary logging interval. It defaults to 120,000 ms. [KIP-1049](https://cwiki.apache.org/confluence/x/fwpeEg)

## Reporter configuration and metric-name migration

### JMX reporter configuration (upgrade-guide)

Kafka 4.0 removes `auto.include.jmx.reporter` and includes `org.apache.kafka.common.metrics.JmxReporter` by default through `metric.reporters`. Rename the reporter filters `metrics.jmx.whitelist` and `metrics.jmx.blacklist` to `metrics.jmx.include` and `metrics.jmx.exclude`, respectively. [Kafka 4.0 upgrade guide](https://kafka.apache.org/43/getting-started/upgrade/#notable-changes-in-400)

```properties
metric.reporters=org.apache.kafka.common.metrics.JmxReporter
metrics.jmx.include=kafka[.]producer:.*
```

### Client metric names (4.0-upgrade)

Update monitoring to use `bufferpool-wait-time-ns-total`, `io-wait-time-ns-total`, and `io-time-ns-total` in place of `bufferpool-wait-time-total`, `io-waittime-total`, and `iotime-total`, respectively.

### Consumer topic metric names (4.1.0)

Update dashboards and alerts to use consumer metrics with the original topic name, such as `orders.eu`. Kafka 4.1 also emits the legacy form with dots replaced by underscores, such as `orders_eu`, until its removal in 5.0. [KIP-1109](https://cwiki.apache.org/confluence/x/-42MEw)

### AppInfo metric tags (4.2-upgrade)

Use the `client-id` tag when looking up `start-time-ms`, `commit-id`, and `version` in the `app-info` metric group. Kafka 5.0 removes the untagged forms. [KIP-1120](https://cwiki.apache.org/confluence/x/3gn0Ew)

### Broker metric names (4.2-upgrade)

Update monitoring queries to use `kafka.server:type=AssignmentsManager.QueuedReplicaToDirAssignments`, `kafka.log.remote:type=RemoteStorageThreadPool.RemoteLogReaderTaskQueueSize`, and `kafka.log.remote:type=RemoteStorageThreadPool.RemoteLogReaderAvgIdlePercent`. Kafka 5.0 removes the forms under `org.apache.kafka.server` and `org.apache.kafka.storage.internals.log`. [KIP-1100](https://cwiki.apache.org/confluence/x/6oqMEw)

### MirrorMaker metric name migration (4.3.0)

Set `metric.names.formats` on `MirrorSourceConnector` and `MirrorCheckpointConnector` to opt in to the KIP-877 metric names. The existing metric names are deprecated and scheduled for removal in 5.0. [KIP-1280](https://cwiki.apache.org/confluence/x/a4s8G)

### Group coordinator metrics migration (2026-12-apache-kafka-documentation)

Kafka 4.4 deprecates the Yammer metrics in `GroupCoordinatorMetrics` and provides equivalent Kafka Metrics for monitoring the group coordinator. [KAFKA-20196](https://issues.apache.org/jira/browse/KAFKA-20196)

### MX4J support (4.2-upgrade)

MX4J support enabled with the `kafka_mx4jenable` system property is deprecated for removal in 5.0.

### Default metric values before samples (downloads-and-release-notes)

Kafka 2.2.0 reports `NaN` as the default for `-min`, `-avg`, and `-max` metrics. Handle it as an unmeasured value in monitoring queries. [Kafka 2.2.0 downloads](https://kafka.apache.org/community/downloads/#220)

## Client telemetry and plugin metrics

### Application metrics in client telemetry (4.0.0)

Applications that embed Kafka clients can send their own metrics alongside the built-in client metrics through KIP-714 telemetry. A broker-side metrics plugin can collect both. [KIP-1076](https://cwiki.apache.org/confluence/x/XA-OEg)

### Plugin-owned metrics (4.1.0)

Implement `Monitorable` in supported client plugins to register custom metrics with plugin-identifying tags and a JMX name of the form `kafka.CLIENT:type=plugins`, where `CLIENT` is `producer`, `consumer`, or `admin`. Connect connectors and tasks register metrics through their contexts, while other Connect plugins can implement `Monitorable`. [KIP-877](https://cwiki.apache.org/confluence/x/lY3GDQ)

### Telemetry push interval (4.2.0)

A `ClientTelemetryReceiver` plugin can use the push interval supplied in the telemetry context to decide when to expire a client's stale metrics. [KIP-1217](https://cwiki.apache.org/confluence/x/6QnxFg)

### Broker-side Streams metrics (4.0-upgrade)

The KIP-714 broker plugin can collect Streams runtime metrics, including numeric counterparts of string metrics at the `INFO` recording level. Look up the global consumer UUID in `ClientInstanceIds` using the global stream-thread name with `-global-consumer` appended.

## Broker, controller, feature, and share-group metrics

### Feature-level metrics (4.2.0)

For each production feature, Kafka exposes the finalized level and the minimum and maximum supported levels as metrics. Compare these levels when checking upgrade and downgrade readiness. [KIP-1180](https://cwiki.apache.org/confluence/x/Cwo-FQ)

### Controller and metadata loader idle metric (4.2-upgrade)

Use `AvgIdleRatio` in the `ControllerEventManager` and `MetadataLoader` metric groups to track how much time their event threads spend idle. The values run from `0.0` for fully busy to `1.0` for fully idle.

### Combined-role request-handler metrics (4.2.0)

On combined-role KRaft nodes, `RequestHandlerAvgIdlePercent` is now normalized by the total number of broker and controller request-handler threads. Use the separate broker and controller idle metrics to monitor either pool individually. [KIP-1207](https://cwiki.apache.org/confluence/x/E4qhFg)

### Partition retention metrics (4.3.0)

Use the partition size percentage metrics to track how much of each topic partition's retention limit is in use. [KIP-1257](https://cwiki.apache.org/confluence/x/MAEXG)

### Share-partition lag (4.2.0)

Use the per-partition lag metrics for a share group to monitor its consumption progress and identify partitions that are falling behind. [KIP-1226](https://cwiki.apache.org/confluence/x/DItKFw)

## Streams state, rebalance, and store metrics

### Kafka Streams state metrics (4.0.0)

Kafka Streams exposes separate state metrics for the client instance and for each stream thread. [KIP-1091](https://cwiki.apache.org/confluence/x/IgstEw)

### Streams rebalance and client-state metrics (4.2-upgrade)

With the Streams Rebalance Protocol, update rebalance dashboards to use the thread-level `tasks-revoked-latency-avg`, `tasks-revoked-latency-max`, `tasks-assigned-latency-avg`, `tasks-assigned-latency-max`, `tasks-lost-latency-avg`, and `tasks-lost-latency-max` metrics. The Streams `client-state` metric also now carries an `application-id` tag. [KIP-1216](https://cwiki.apache.org/confluence/x/ywnxFg) · [KIP-1221](https://cwiki.apache.org/confluence/x/jQobFw)

### Streams ratio metrics (4.3-upgrade)

The Streams thread metrics `commit-ratio`, `process-ratio`, `punctuate-ratio`, and `poll-ratio` and the state updater metrics `active-restore-ratio`, `standby-restore-ratio`, `idle-ratio`, and `checkpoint-ratio` now divide time spent in the action by total elapsed time in a rolling measurement window. The window depends on `metrics.sample.window.ms` and `metrics.num.samples`.

### In-memory state store key counts (4.3.0)

Kafka Streams exposes metrics that count the keys in in-memory state stores. [KIP-1250](https://cwiki.apache.org/confluence/x/noTMFw)

### State-store iterator leak metrics (streams-upgrade-guide)

Use `num-open-iterators` and `oldest-iterator-open-since-ms` to detect unclosed iterators, and `iterator-duration-avg` and `iterator-duration-max` to track iterator lifetime. These 3.8 store-level metrics also cover in-memory and custom stores. [KIP-989](https://cwiki.apache.org/confluence/x/9KCzDw)
