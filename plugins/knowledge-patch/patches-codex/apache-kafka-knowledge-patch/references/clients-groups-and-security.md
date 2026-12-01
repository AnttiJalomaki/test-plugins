# Clients, groups, transactions, and security

## Producer routing, callbacks, and transactions

### Idempotent producer request limit (4.0-upgrade)

Set `enable.idempotence=false` explicitly when `max.in.flight.requests.per.connection` is greater than `5`. For idempotent producers, keep the in-flight limit at `5` or below.

### Producer flush from callbacks (4.1-upgrade)

Call `KafkaProducer.flush()` outside send callbacks. Kafka 4.1 rejects calls from within a callback to prevent a deadlock.

### Producer adaptive partitioning constant (4.2-upgrade)

Use `ProducerConfig.PARTITIONER_ADAPTIVE_PARTITIONING_ENABLE_CONFIG`. The misspelled `PARTITIONER_ADPATIVE_PARTITIONING_ENABLE_CONFIG` constant is deprecated for removal in 5.0.

### Producer rack-aware partitioning (2026-12-apache-kafka-documentation)

Kafka producers support rack-aware partitioning, so partition selection can take rack placement into account. [KAFKA-19193](https://issues.apache.org/jira/browse/KAFKA-19193)

### Transaction protocol and abort handling (4.0-upgrade)

Finalization enables the strengthened protocol for 4.0 producer clients, and the transaction protocol can be downgraded safely. Abort the current transaction on `TransactionAbortableException` or on a timeout during transactional work before commit to avoid duplicates from retrying the work.

### Transactional ID pattern filtering (4.1.0)

Supply a transactional ID pattern to `ListTransactions` to retrieve matching transactions without fetching the full list and filtering locally. [KIP-1152](https://cwiki.apache.org/confluence/x/4gm9F)

## Client discovery and consumer lifecycle

### Client DNS lookup default (downloads-and-release-notes)

Kafka 2.6.0 changes the default of `client.dns.lookup` to `use_all_dns_ips`, allowing clients to try each address returned for a hostname. [Kafka 2.6.0 downloads](https://kafka.apache.org/community/downloads/#260)

### Metadata rebootstrap triggers (4.0.0)

Clients can rebootstrap when metadata updates stall for the timeout or when a broker explicitly requests it. These triggers let clients rediscover the cluster even if some known brokers remain reachable.

### Bootstrap DNS resolution (2026-12-apache-kafka-documentation)

Clients can wait for bootstrap server names that fail to resolve immediately. The `bootstrap.resolve.timeout.ms` setting is experimental in 4.4. [KAFKA-14648](https://issues.apache.org/jira/browse/KAFKA-14648) · [KAFKA-20969](https://issues.apache.org/jira/browse/KAFKA-20969)

### Consumer shutdown and group membership (4.1.0)

Use `Consumer.close(CloseOptions)` to control whether the consumer explicitly leaves its group on shutdown and triggers a rebalance. `Consumer.close(Duration)` is deprecated. [KIP-1092](https://cwiki.apache.org/confluence/x/JQstEw)

### Consumer unsubscribe and offset commits (2026-12-apache-kafka-documentation)

To save current positions before calling `Consumer.unsubscribe()`, commit them explicitly even when auto-commit is enabled. [KAFKA-20119](https://issues.apache.org/jira/browse/KAFKA-20119)

### Concurrent record-header reads (4.2-upgrade)

Multiple threads can now read the same individual `RecordHeader` in a `ConsumerRecord` concurrently. [KIP-1205](https://cwiki.apache.org/confluence/x/nYmhFg)

### Consumer group metadata constructor deprecation (4.2.0)

The `ConsumerGroupMetadata` constructors are deprecated and scheduled for removal in 5.0. [KIP-1136](https://cwiki.apache.org/confluence/x/r45EF)

### Rack-topology rebalances (4.1.0)

With the consumer rebalance protocol, rack topology changes can trigger a rebalance so the group can update its rack-aware partition assignments. [KIP-1101](https://cwiki.apache.org/confluence/x/FouMEw)

### Classic consumer protocol migration message (4.3.0)

Starting a `KafkaConsumer` with the `classic` rebalance protocol logs a message recommending the consumer rebalance protocol ahead of the planned deprecation of `classic`. [KIP-1274](https://cwiki.apache.org/confluence/x/PoY8G)

## Share-group activation and record handling

### Share groups preview (4.1-upgrade)

Enable the share-group preview by finalizing `share.version` at level 1. [KIP-932](https://cwiki.apache.org/confluence/x/4hA0Dw)

```sh
bin/kafka-features.sh --bootstrap-server localhost:9092 upgrade --feature share.version=1
```

### Production share groups on small clusters (4.2-upgrade)

Share groups are production-ready in 4.2. Use 4.2.1 or later to pick up the share-group deadlock fix, and set both broker properties below before first using share groups on a cluster with fewer than three brokers, so Kafka can create `__share_group_state`. [KAFKA-20505](https://issues.apache.org/jira/browse/KAFKA-20505)

```properties
share.coordinator.state.topic.replication.factor=1
share.coordinator.state.topic.min.isr=1
```

### Strict share-fetch record limits (4.2.0)

Use the `record_limit` share acquisition mode to enforce the record count limit for a fetch. The `batch_optimized` mode treats the limit as soft. [KIP-1206](https://cwiki.apache.org/confluence/x/p4mhFg)

### Share-record lock renewal (4.2.0)

In explicit acknowledgement mode, acknowledge an in-progress record with `RENEW` to extend its acquisition lock when processing needs more time. [KIP-1222](https://cwiki.apache.org/confluence/x/pwkuFw)

### Share group overrides (4.3-upgrade)

Configure delivery attempts, per-partition record locks, and renewal acknowledgements per group using `share.delivery.count.limit`, `share.partition.max.record.locks`, and `share.renew.acknowledge.enable`, respectively. Broker settings set the bounds for the numeric overrides. [KIP-1240](https://cwiki.apache.org/confluence/x/tIHMFw)

### Share-group dead-letter queues (2026-12-apache-kafka-documentation)

Share groups can send records they could not process to a dead-letter topic. Dead-letter records copy the original record data. [KAFKA-19469](https://issues.apache.org/jira/browse/KAFKA-19469) · [KAFKA-20613](https://issues.apache.org/jira/browse/KAFKA-20613)

### Share-group starting offsets (2026-12-apache-kafka-documentation)

Initialize a share group from a specified offset or load its starting offsets from a file. [KAFKA-20524](https://issues.apache.org/jira/browse/KAFKA-20524)

## Admin group, topic, feature, and log-directory APIs

### Missing consumer groups in Admin (4.0-upgrade)

Handle `GroupIdNotFoundException` from `Admin.describeConsumerGroups` for missing group IDs and replace checks for a returned `DEAD` description. For group state handling across group types, switch from `ConsumerGroupState` to `GroupState`.

### Listing consumer groups with Admin (4.1-upgrade)

Replace the deprecated `Admin.listConsumerGroups()` overloads with `admin.listGroups(ListGroupsOptions.forConsumerGroups())` to restrict the result to consumer groups.

### Admin per-group offset filters (4.0-upgrade)

Put each group's partition filters in `ListConsumerGroupOffsetsSpec` and call `Admin.listConsumerGroupOffsets(Map<String, ListConsumerGroupOffsetsSpec>, ListConsumerGroupOffsetsOptions)`.

### Admin topic results (4.0-upgrade)

For name-based requests, replace `values()` on `DeleteTopicsResult` and `DescribeTopicsResult` with `topicNameValues()`. Replace `DescribeTopicsResult.all()` with `allTopicNames()` for those requests.

### Group-member rack IDs (4.2.0)

The Admin API exposes `rackId` in `MemberDescription` and `ShareMemberDescription`. Use it to inspect rack placement for consumer and share group members. [KIP-1227](https://cwiki.apache.org/confluence/x/nwpeFw)

### Admin feature updates (upgrade-guide)

Use `UpdateFeaturesOptions.validateOnly(...)` in place of `dryRun(...)` in 4.0. Construct `FeatureUpdate` with the target level and an `UpgradeType` enum value, since the boolean constructor and `allowDowngrade()` were removed. [Kafka 4.0 upgrade guide](https://kafka.apache.org/43/getting-started/upgrade/#notable-changes-in-400)

### Admin log-directory results (upgrade-guide)

Kafka 4.0 removes the legacy `DescribeLogDirsResponse.LogDirInfo` and `ReplicaInfo` types. Use `DescribeLogDirsResult.descriptions()` for per-broker futures or `allDescriptions()` for a single future. [Kafka 4.0 upgrade guide](https://kafka.apache.org/43/getting-started/upgrade/#notable-changes-in-400)

### DescribeLogDirs response errors (downloads-and-release-notes)

When decoding `DescribeLogDirsResponse` from Kafka 3.2.0 onward, check the top-level error code on response versions that expose it as well as errors for individual log directories. [Kafka 3.2.0 downloads](https://kafka.apache.org/community/downloads/#320)

### Endpoint listener-name accessor (4.1.0)

The `Optional<String>`-returning `Endpoint.listenerName()` is deprecated. Migrate callers to the replacement accessor that returns a `String`. [KIP-1143](https://cwiki.apache.org/confluence/x/LwqWF)

## OAuth, JAAS, and TLS configuration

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

### TLS protocol defaults on Java 11 (downloads-and-release-notes)

Kafka 2.5.0 supports TLS 1.3 and defaults to TLS 1.2. Kafka 2.6.0 enables TLS 1.3 by default on Java 11 or later. [Kafka 2.5.0 downloads](https://kafka.apache.org/community/downloads/#250) · [Kafka 2.6.0 downloads](https://kafka.apache.org/community/downloads/#260)

## Principals, ACLs, paths, and quota callbacks

### Custom principal builders (4.2-upgrade)

`KafkaPrincipalBuilder` now extends `KafkaPrincipalSerde`. Custom builders must implement principal serialization and deserialization. [KIP-1157](https://cwiki.apache.org/confluence/x/1gq9F)

### CIDR host patterns in ACLs (2026-12-apache-kafka-documentation)

ACL host patterns accept CIDR ranges such as `192.0.2.0/24`. CIDR matching also applies to `Authorizer.authorizeByResourceType`. [KAFKA-20088](https://issues.apache.org/jira/browse/KAFKA-20088) · [KAFKA-20816](https://issues.apache.org/jira/browse/KAFKA-20816)

### Path allowlist and symbolic links (2026-12-apache-kafka-documentation)

Kafka resolves symbolic links before validating paths against `allowed.paths`. A path reached through a symbolic link is checked against its resolved location. [KAFKA-20700](https://issues.apache.org/jira/browse/KAFKA-20700)

### Client quota callback deprecation (2026-12-apache-kafka-documentation)

The `ClientQuotaCallback.updateClusterMetadata` hook is deprecated in 4.4. [KAFKA-19566](https://issues.apache.org/jira/browse/KAFKA-19566)
