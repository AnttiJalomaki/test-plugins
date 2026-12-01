# Security, Observability, and Tools

## Authentication, authorization, and path validation

### SASL OAUTHBEARER endpoint allowlist (4.0-upgrade)

The JVM property `org.apache.kafka.sasl.oauthbearer.allowed.urls` defaults to an empty list in 4.0. Set it on each JVM that uses OAuth token or JWKS endpoints, for example `-Dorg.apache.kafka.sasl.oauthbearer.allowed.urls=https://id.example.org/oauth2/token`.

### OAuth callback handler class names (upgrade-guide)

In 4.0, update references to `OAuthBearerLoginCallbackHandler` and `OAuthBearerValidatorCallbackHandler` to use the `org.apache.kafka.common.security.oauthbearer` package. Both classes were removed from its `secured` subpackage. [Kafka 4.0 upgrade guide](https://kafka.apache.org/43/getting-started/upgrade/#notable-changes-in-400)

### OAuth JWT bearer grants (4.1.0)

Kafka supports the OAuth `jwt-bearer` grant for compatible providers. Use it to avoid putting cleartext secrets in Kafka configuration. [KIP-1139](https://cwiki.apache.org/confluence/x/uIxEF)

### OAuth client assertions (4.3.0)

Kafka supports authenticating to the OAuth token endpoint with a client assertion while using the `client_credentials` grant. [KIP-1258](https://cwiki.apache.org/confluence/x/dwEXG)

### JAAS login module allowlist (4.2-upgrade)

Use `org.apache.kafka.allowed.login.modules` to specify which JAAS login modules can be used. The `org.apache.kafka.disallowed.login.modules` setting is deprecated.

### Custom principal builders (4.2-upgrade)

`KafkaPrincipalBuilder` now extends `KafkaPrincipalSerde`. Custom builders must implement principal serialization and deserialization. [KIP-1157](https://cwiki.apache.org/confluence/x/1gq9F)

### CIDR host patterns in ACLs (2026-12-apache-kafka-documentation)

ACL host patterns accept CIDR ranges such as `192.0.2.0/24`. CIDR matching also applies to `Authorizer.authorizeByResourceType`. [KAFKA-20088](https://issues.apache.org/jira/browse/KAFKA-20088) · [KAFKA-20816](https://issues.apache.org/jira/browse/KAFKA-20816)

### Path allowlist and symbolic links (2026-12-apache-kafka-documentation)

Kafka resolves symbolic links before validating paths against `allowed.paths`. A path reached through a symbolic link is checked against its resolved location. [KAFKA-20700](https://issues.apache.org/jira/browse/KAFKA-20700)

### TLS protocol defaults on Java 11 (downloads-and-release-notes)

Kafka 2.5.0 supports TLS 1.3 and defaults to TLS 1.2. Kafka 2.6.0 enables TLS 1.3 by default on Java 11 or later. [Kafka 2.5.0 downloads](https://kafka.apache.org/community/downloads/#250) · [Kafka 2.6.0 downloads](https://kafka.apache.org/community/downloads/#260)

## Monitoring names, tags, and defaults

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

### Controller and metadata loader idle metric (4.2-upgrade)

Use `AvgIdleRatio` in the `ControllerEventManager` and `MetadataLoader` metric groups to track how much time their event threads spend idle. The values run from `0.0` for fully busy to `1.0` for fully idle.

### Combined-role request-handler metrics (4.2.0)

On combined-role KRaft nodes, `RequestHandlerAvgIdlePercent` is now normalized by the total number of broker and controller request-handler threads. Use the separate broker and controller idle metrics to monitor either pool individually. [KIP-1207](https://cwiki.apache.org/confluence/x/E4qhFg)

### Feature-level metrics (4.2.0)

For each production feature, Kafka exposes the finalized level and the minimum and maximum supported levels as metrics. Compare these levels when checking upgrade and downgrade readiness. [KIP-1180](https://cwiki.apache.org/confluence/x/Cwo-FQ)

### Group coordinator metrics migration (2026-12-apache-kafka-documentation)

Kafka 4.4 deprecates the Yammer metrics in `GroupCoordinatorMetrics` and provides equivalent Kafka Metrics for monitoring the group coordinator. [KAFKA-20196](https://issues.apache.org/jira/browse/KAFKA-20196)

### Client quota callback deprecation (2026-12-apache-kafka-documentation)

The `ClientQuotaCallback.updateClusterMetadata` hook is deprecated in 4.4. [KAFKA-19566](https://issues.apache.org/jira/browse/KAFKA-19566)

### Default metric values before samples (downloads-and-release-notes)

Kafka 2.2.0 reports `NaN` as the default for `-min`, `-avg`, and `-max` metrics. Handle it as an unmeasured value in monitoring queries. [Kafka 2.2.0 downloads](https://kafka.apache.org/community/downloads/#220)

### MX4J support (4.2-upgrade)

MX4J support enabled with the `kafka_mx4jenable` system property is deprecated for removal in 5.0.

## Application and plugin telemetry

### Application metrics in client telemetry (4.0.0)

Applications that embed Kafka clients can send their own metrics alongside the built-in client metrics through KIP-714 telemetry. A broker-side metrics plugin can collect both. [KIP-1076](https://cwiki.apache.org/confluence/x/XA-OEg)

### Plugin-owned metrics (4.1.0)

Implement `Monitorable` in supported client plugins to register custom metrics with plugin-identifying tags and a JMX name of the form `kafka.CLIENT:type=plugins`, where `CLIENT` is `producer`, `consumer`, or `admin`. Connect connectors and tasks register metrics through their contexts, while other Connect plugins can implement `Monitorable`. [KIP-877](https://cwiki.apache.org/confluence/x/lY3GDQ)

### Telemetry push interval (4.2.0)

A `ClientTelemetryReceiver` plugin can use the push interval supplied in the telemetry context to decide when to expire a client's stale metrics. [KIP-1217](https://cwiki.apache.org/confluence/x/6QnxFg)

## Logging and formatter migration

### Log4j configuration migration (4.0.0)

Use `log4j-transform-cli` to convert a Log4j 1 configuration to Log4j 2. Existing Log4j 1 configurations can also run through the compatibility bridge, subject to its limitations. [Converter](https://logging.staged.apache.org/log4j/transform/cli.html) · [Bridge limitations](https://logging.apache.org/log4j/2.x/migrate-from-log4j1.html#limitations-of-the-log4j-1-x-bridge)

### Kafka appender migration (upgrade-guide)

Replace `KafkaLog4jAppender` with Log4j 2's `KafkaAppender` when moving to Kafka 4.0. [KafkaAppender documentation](https://logging.apache.org/log4j/2.x/manual/appenders.html#KafkaAppender)

### Rotated state-change log filename (4.0-upgrade)

The bundled Log4j2 configuration in 4.0.0 rotates `state-change.log` to `stage-change.log.[date]`. Match that filename when collecting rotated logs from 4.0.0 and switch back to `state-change.log.[date]` on 4.0.1.

### Log cleaner logging (4.1-upgrade)

In custom `log4j2.yaml` files, replace `kafka.log.LogCleaner` with `org.apache.kafka.storage.internals.log.LogCleaner`. The bundled configuration also routes `org.apache.kafka.storage.internals.log.LogCleaner$CleanerThread` and `org.apache.kafka.storage.internals.log.Cleaner` to `CleanerAppender`.

### Console consumer formatter classes (upgrade-guide)

In 4.0, use the `org.apache.kafka.tools.consumer` package for `DefaultMessageFormatter`, `LoggingMessageFormatter`, `NoOpMessageFormatter`, `OffsetsMessageFormatter`, `GroupMetadataMessageFormatter`, and `TransactionLogMessageFormatter`. Update any formatter class names in console consumer scripts. [Kafka 4.0 upgrade guide](https://kafka.apache.org/43/getting-started/upgrade/#notable-changes-in-400)

### Transaction log formatter state names (2026-12-apache-kafka-documentation)

`TransactionLogMessageFormatter` and `TransactionLogMessageParser` now emit the transaction state name in `transactionStatus`. Update scripts that read this field as a number. [KAFKA-20712](https://issues.apache.org/jira/browse/KAFKA-20712)

## CLI connections and configuration changes

### CLI arguments and configuration paths (4.0-upgrade)

Pass multiple endpoints as `--bootstrap-server host1:9092,host2:9092`. Update scripts to load the bundled KRaft properties from `config/` after the removal of `config/kraft/`, and use `--topics-include` with `kafka-replica-verification` and `--bootstrap-server` with `kafka-verifiable-consumer`.

### Broker configuration changes from the CLI (4.0-upgrade)

`kafka-configs.sh` uses `IncrementalAlterConfigs` for broker configuration changes. Altering broker configs with the 4.0 tool requires a broker at 2.3 or later.

### Removed configuration command option (4.1-upgrade)

Remove `--force` from `kafka-configs.sh` invocations. The formerly inert option has been removed.

### Idempotent configuration deletion (4.3-upgrade)

`kafka-configs.sh --alter --delete-config` treats an absent key as a no-op, allowing the same deletion to be retried. Use `--bootstrap-controller` to manage overrides for offline brokers. [KAFKA-20506](https://issues.apache.org/jira/browse/KAFKA-20506)

### ACL command connections (upgrade-guide)

With `kafka-acls.sh` in 4.0, connect through `--bootstrap-server` or `--bootstrap-controller`. Remove the retired `--authorizer`, `--authorizer-properties`, and `--zk-tls-config-file` flags from scripts. [Kafka 4.0 upgrade guide](https://kafka.apache.org/43/getting-started/upgrade/#notable-changes-in-400)

### Group administration commands (4.0.0)

Use `kafka-groups.sh` to see all group types in a cluster and identify their types and protocols. Use `kafka-consumer-groups.sh` and `kafka-share-groups.sh` for details about consumer and share groups, respectively.

### Feature levels on a specific node (4.2-upgrade)

Supply `--node-id` to `kafka-features.sh describe` to select the node whose feature levels are shown. Otherwise the command chooses an arbitrary node.

### Controller API versions (2026-12-apache-kafka-documentation)

The broker API versions tool can also report the API versions supported by a controller. [KAFKA-19663](https://issues.apache.org/jira/browse/KAFKA-19663)

## Console and performance tools

### Custom console and log tools (4.0-upgrade)

Implement `org.apache.kafka.tools.api.RecordReader` for custom `kafka-console-producer` readers and `org.apache.kafka.tools.api.Decoder` for custom `kafka-dump-log` decoders. These replace `kafka.common.MessageReader` and `kafka.serializer.Decoder`, respectively.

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
