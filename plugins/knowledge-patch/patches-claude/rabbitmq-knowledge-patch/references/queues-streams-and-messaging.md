# Queues, Streams, and Messaging

Batch attributions identify the source of each item; version-specific conditions remain in the guidance.

## Declarations, routing, exchanges, and leadership

### Broker-side message interceptors

*Source batch: `4.2.0`.*

Broker plugins can intercept incoming and outgoing messages on AMQP 1.0, AMQP 0-9-1, MQTT 3, and MQTT 5 to validate or modify message metadata. Two optional built-in interceptors can timestamp outgoing messages or attach the publishing MQTT client's ID. [Message interceptors](https://www.rabbitmq.com/docs/next/message-interceptors)

### Consistent hashing exchange binding weights

*Source batch: `4.2.6`.*

The consistent hashing exchange plugin now rejects binding weights above 10,000. [#16118](https://github.com/rabbitmq/rabbitmq-server/pull/16118)

### Custom prefixes for server-named queues

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

In AMQP 0-9-1, declare a queue with an empty name and pass an argument such as `{"x-name-prefix":"worker."}` to choose the generated name's prefix. The prefix is capped at 64 bytes and defaults to `amq.gen`. [#16233](https://github.com/rabbitmq/rabbitmq-server/pull/16233)

### Default queue type metadata and validation

*Source batch: `4.1.1`.*

RabbitMQ records the default queue type in a virtual host's metadata when the virtual host is created. This makes the default queue type consistent across definition export methods.

*Source batch: `4.1.8`.*

When a queue declaration relies on the default queue type and the virtual host has none set, RabbitMQ falls back to `classic` in cases that previously returned `PRECONDITION_FAILED`. [#11541](https://github.com/rabbitmq/rabbitmq-server/issues/11541) [#12109](https://github.com/rabbitmq/rabbitmq-server/issues/12109) [#12821](https://github.com/rabbitmq/rabbitmq-server/issues/12821) [#13837](https://github.com/rabbitmq/rabbitmq-server/issues/13837)

*Source batch: `4.3.2`.*

`rabbitmqctl add_vhost` now validates the supplied default queue type. RabbitMQ treats an empty default queue type as unset and falls back to `classic`. [#16481](https://github.com/rabbitmq/rabbitmq-server/pull/16481) [#16488](https://github.com/rabbitmq/rabbitmq-server/pull/16488)

### Empty topic binding keys

*Source batch: `4.3.1`.*

After upgrading every cluster node to 4.3.1, enable `topic_binding_projection_v5` to keep empty-key topic routing scoped to the exchange that owns the binding. [#16271](https://github.com/rabbitmq/rabbitmq-server/pull/16271)

```sh
rabbitmqctl enable_feature_flag topic_binding_projection_v5
```

### Exclusive queues redeclared after reconnect

*Source batch: `4.1.8`.*

If a client disconnects, promptly reconnects, and successfully redeclares an exclusive queue under the same name, cleanup of the original connection preserves the new queue. Clients affected by this race previously had to use server-named exclusive queues. [#15276](https://github.com/rabbitmq/rabbitmq-server/pull/15276)

### Leadership transfer for individual queues and streams

*Source batch: `4.2.9`.*

Use `rabbitmq-queues transfer_leadership` for an individual queue and `rabbitmq-streams transfer_leadership` for an individual stream. [#16757](https://github.com/rabbitmq/rabbitmq-server/pull/16757)

### Modulus hash routing and per-key ordering

*Source batch: `4.3-guides`.*

Use an `x-modulus-hash` exchange with the entity ID as the routing key and enable single active consumer on each destination queue to process different keys concurrently. Set a delivery limit on quorum queues to return requeued messages to the front. [Queue ordering guide](https://github.com/rabbitmq/rabbitmq-website/blob/main/versioned_docs/version-4.3/queues.md)

*Source batch: `4.3.0`.*

Declare `x-modulus-hash` with the core broker. Routing remains stable across node restarts as long as the set of bindings stays the same. [#15849](https://github.com/rabbitmq/rabbitmq-server/pull/15849)

### Multiple AMQP 1.0 routing keys

*Source batch: `4.1.0`.*

Use the `x-cc` message annotation to supply additional routing keys as an AMQP list of strings, for example `["orders.created", "orders.audit"]`.

### Plugin-protected queues and streams

*Source batch: `4.1.0`.*

Plugins can mark queues and streams as protected from deletion by applications.

### Quorum queue consumer counts in passive declarations

*Source batch: `4.3.0-update-2`.*

A passive AMQP 0-9-1 `queue.declare` now reports the correct consumer count for quorum queues. [#16185](https://github.com/rabbitmq/rabbitmq-server/pull/16185)

### Topic binding wildcard limit

*Source batch: `4.3.5-update-2`.*

A topic exchange binding key can contain at most two `#` wildcards. For a wildcard suffix, use one `#` as the final segment, as in `orders.#`. [#17039](https://github.com/rabbitmq/rabbitmq-server/pull/17039)

### Unknown queue type errors

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

An operation that refers to an unknown queue type now raises a `precondition_failed` channel exception. [#17327](https://github.com/rabbitmq/rabbitmq-server/pull/17327)

## Classic queue storage, flow control, and consumers

### AMQP 1.0 delivery headers on classic queues

*Source batch: `4.3.0-update-2`.*

Classic queues now populate the AMQP 1.0 `delivery-count` and `first-acquirer` header fields correctly, so consumers can use them to identify repeat deliveries. [#15020](https://github.com/rabbitmq/rabbitmq-server/pull/15020)

### Classic queue disk cleanup for large messages

*Source batch: `4.0.7`.*

RabbitMQ 4.0.7 fixes cases where the classic queue message store left segment files on disk for messages larger than 4 MB.

### Classic queue expiration across restart

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

RabbitMQ 4.3.7 preserves classic queue expiration timestamps across node restarts, so queues whose `x-expires` TTL outlives a restart expire on schedule. [#17759](https://github.com/rabbitmq/rabbitmq-server/pull/17759)

### Classic queue flow control

*Source batch: `4.1.0`.*

RabbitMQ again applies transient flow control between classic queue replicas and AMQP 0-9-1 channels or MQTT connections. Publishers using either protocol can experience backpressure from classic queues.

### Classic queue index path errors

*Source batch: `4.3.3`.*

RabbitMQ fixes an `enametoolong` error caused by accumulating slashes in classic queue index directory paths. [#16833](https://github.com/rabbitmq/rabbitmq-server/pull/16833)

### Classic queue message loss

*Source batch: `4.1.5`.*

4.1.5 fixes a rare classic queue message-store exception that could cause message loss. [#14576](https://github.com/rabbitmq/rabbitmq-server/pull/14576)

### Classic queue recovery on Windows

*Source batch: `4.2.3`.*

Classic queue recovery retries additional file-lock failures on Windows, allowing it to proceed if the lock clears during a retry. [#15136](https://github.com/rabbitmq/rabbitmq-server/pull/15136)

### Classic queue single active consumer status

*Source batch: `4.3.2`.*

RabbitMQ now updates and reports which consumer is active correctly for classic queues with single active consumer enabled. [#16532](https://github.com/rabbitmq/rabbitmq-server/pull/16532) [#16450](https://github.com/rabbitmq/rabbitmq-server/issues/16450)

## Quorum queue replicas, delivery counters, dead lettering, and storage

### Forced quorum queue checkpoints

*Source batch: `4.1.1`.*

Use `rabbitmq-queues force_checkpoint` to checkpoint quorum queues and remove on-disk segment files where possible. The optional `--vhost-pattern` and `--queue-pattern` flags select which queues to checkpoint.

```sh
rabbitmq-queues force_checkpoint --vhost-pattern '^production$' --queue-pattern '^orders-'
```

### Quorum queue consumer priority handoff

*Source batch: `4.1.2`.*

When a quorum queue's outgoing single active consumer returns or requeues its last outstanding delivery, RabbitMQ activates the waiting higher-priority consumer.

### Quorum queue dead lettering after replica changes

*Source batch: `4.3.3`.*

Quorum queues using `at-least-once` dead lettering can continue forwarding dead letters after repeated changes to the queue's replica membership. [#16652](https://github.com/rabbitmq/rabbitmq-server/issues/16652)

### Quorum queue dead-letter ordering

*Source batch: `4.2.1`.*

With `drop-head` overflow and at-most-once dead lettering, quorum queues now preserve the order of messages they dead-letter on overflow. [#14926](https://github.com/rabbitmq/rabbitmq-server/pull/14926)

### Quorum queue delivery limits and counters

*Source batch: `4.3-guides`.*

`acquired-count` increments on every requeue. Only failed deliveries increment `delivery-count`, which is the counter used by `delivery-limit` (default 20). AMQP 0-9-1 `basic.nack` with requeue and AMQP 1.0 `released` or `modified` with `delivery-failed=false` count as returns. `basic.reject` with requeue, AMQP 1.0 `rejected` or `modified` with `delivery-failed=true`, and client crashes or connection loss count as failures. Consumer timeouts and intra-cluster partitions that make the consumer node appear down count as returns. [Return semantics](https://github.com/rabbitmq/rabbitmq-website/blob/main/blog/2026-04-23-rabbitmq-4.3-release/index.md)

*Source batch: `4.3.0`.*

Change the delivery limit on existing quorum queues by updating their policy without redeclaring them. For example, use the policy definition `{"delivery-limit":5}`. [#16035](https://github.com/rabbitmq/rabbitmq-server/pull/16035)

*Source batch: `4.3.0-update-2`.*

Quorum queues preserve `acquired-count` when dead-lettering a message, so downstream consumers can still read the acquisition count. [#16039](https://github.com/rabbitmq/rabbitmq-server/pull/16039)

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

Use a quorum queue policy definition such as `{"delivery-limit":-1}` to disable the delivery limit. Removing the policy restores the default limit of 20. [#16035](https://github.com/rabbitmq/rabbitmq-server/pull/16035)

### Quorum queue disk usage with unlimited redeliveries

*Source batch: `4.1.5`.*

4.1.5 fixes excessive Raft log segment accumulation in quorum queues with poison message handling disabled. [#14458](https://github.com/rabbitmq/rabbitmq-server/pull/14458)

### Quorum queue leadership transfers

*Source batch: `4.2.0-update-2`.*

RabbitMQ staggers quorum queue leadership transfers in clusters with many quorum queues. This reduces election timeouts that can leave queues without a leader. [#14401](https://github.com/rabbitmq/rabbitmq-server/pull/14401)

### Quorum queue publishing during network partitions

*Source batch: `4.1.5`.*

RabbitMQ retries internal publishing in cases where a message routed to a quorum queue during or just before a network partition previously missed that retry. [#14589](https://github.com/rabbitmq/rabbitmq-server/pull/14589)

### Quorum queue purge scope

*Source batch: `4.3.0`.*

Purging a quorum queue also removes messages still pending at-least-once dead-letter delivery. [#13885](https://github.com/rabbitmq/rabbitmq-server/pull/13885)

### Quorum queue Raft WAL default

*Source batch: `4.3.1`.*

The default maximum number of entries in the quorum queue Raft write-ahead log is again 500,000. [#16382](https://github.com/rabbitmq/rabbitmq-server/pull/16382)

### Quorum queue replica addition

*Source batch: `4.1.0`.*

Adding a quorum queue replica waits for the membership change to finish before returning. This avoids an early success response followed by `cluster_change_not_permitted` on the next replica addition.

### Quorum queue shrink filter

*Source batch: `4.2.3`.*

`rabbitmq-queues shrink` now accepts a queue-name regular expression to remove replicas from the selected node for matching quorum queues. [#15021](https://github.com/rabbitmq/rabbitmq-server/pull/15021)

### Raft storage configuration

*Source batch: `4.3.0`.*

`rabbitmq.conf` now exposes the Khepri snapshot interval and additional quorum queue Raft settings, including the maximum segment size. [#16011](https://github.com/rabbitmq/rabbitmq-server/pull/16011) · [#15962](https://github.com/rabbitmq/rabbitmq-server/pull/15962)

### Retrying quorum queue declarations after a metadata timeout

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

On 4.3.7, a quorum queue declaration that times out waiting for a remote Khepri projection can be retried under the same name. [#17550](https://github.com/rabbitmq/rabbitmq-server/pull/17550)

## Consumer timeouts, priorities, and delayed delivery

### AMQP 1.0 single active consumer notifications

*Source batch: `4.3-guides`.*

For a quorum queue with single active consumer enabled, RabbitMQ reports transitions between waiting and active states in AMQP 1.0 flow frame properties.

### Consumer acknowledgement timeouts

*Source batch: `4.3-guides`.*

Quorum queues and commercial JMS queues enforce consumer timeouts in 4.3. Classic queues and streams stop enforcing them. Quorum queues requeue the timed-out deliveries and send AMQP 1.0 `DISPOSITION(state=released)` while keeping the link open. For AMQP 0-9-1 they send `basic.cancel` to the affected consumer if the client advertised `consumer_cancel_notify`, and close the channel otherwise.

From highest to lowest precedence, set `x-consumer-timeout` on the consumer, `x-consumer-timeout` on the queue, `consumer-timeout` in a queue policy, or `consumer_timeout` in `rabbitmq.conf`. All values are in milliseconds. The global default is `1800000` (30 minutes).

*Source batch: `4.3.0-update-2`.*

The quorum queue consumer acknowledgement timeout also applies to MQTT consumers. Unacknowledged deliveries return to the queue when the timeout expires. [#13885](https://github.com/rabbitmq/rabbitmq-server/pull/13885)

*Source batch: `4.3.2`.*

RabbitMQ now validates `x-consumer-timeout` and `x-consumer-disconnected-timeout` when declaring a queue. Invalid values can cause the declaration to fail. [#16557](https://github.com/rabbitmq/rabbitmq-server/pull/16557)

*Source batch: `4.3.3`.*

An invalid `consumer_timeout` in `rabbitmq.conf` now falls back to 24 hours. [#16799](https://github.com/rabbitmq/rabbitmq-server/pull/16799)

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

In 4.3.7, `consumer_timeout_response = notify_consumer` in `rabbitmq.conf` is the default and sends `basic.cancel` to clients that advertise `consumer_cancel_notify`, closing the channel for other clients. Set `consumer_timeout_response = close_channel` to always close the channel, or keep the default to let the broker clear timed-out consumers even if they omit `basic.cancel-ok`. [#17734](https://github.com/rabbitmq/rabbitmq-server/pull/17734)

### Native delayed retries for quorum queues

*Source batch: `4.3-guides`.*

Set `delayed-retry-type` to `failed`, `returned`, or `all` to select which requeues to delay. The default is `disabled`. Set `delayed-retry-min` and `delayed-retry-max` in milliseconds, or prefix these three keys with `x-` to use them as queue arguments. Failed deliveries use `min(delayed-retry-min * delivery-count, delayed-retry-max)`, and the maximum defaults to the minimum. An AMQP 1.0 consumer can override the computed delay for a message by supplying `x-opt-delivery-time` as a Unix timestamp in milliseconds in its `modified` outcome.

Example quorum queue policy definition with a 30-second step and a two-minute cap.

```json
{"delayed-retry-type":"failed","delayed-retry-min":30000,"delayed-retry-max":120000}
```

*Source batch: `4.3.1`.*

Reapply quorum queue delayed-retry policies that failed validation before the upgrade. RabbitMQ 4.3.1 accepts the delayed-retry keys in policy definitions. [#16395](https://github.com/rabbitmq/rabbitmq-server/pull/16395) [#16398](https://github.com/rabbitmq/rabbitmq-server/pull/16398)

### Quorum queue timeout for disconnected consumers

*Source batch: `4.3.0`.*

When a network partition makes a consumer's node unreachable, the quorum queue waits 60 seconds by default before returning its unacknowledged deliveries. Set `consumer_disconnected_timeout` in `rabbitmq.conf`, `consumer-disconnected-timeout` in a queue policy, or `x-consumer-disconnected-timeout` on the queue declaration. [#13885](https://github.com/rabbitmq/rabbitmq-server/pull/13885)

### Scheduled delivery from quorum queues

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

Set `x-opt-delivery-time` to a future Unix timestamp in milliseconds using an AMQP 1.0 message annotation or an AMQP 0-9-1 header of type `long`. RabbitMQ 4.4.0 routes and enqueues the publish immediately, and each target quorum queue holds delivery until that time. [#16583](https://github.com/rabbitmq/rabbitmq-server/pull/16583)

### Strict quorum queue priorities

*Source batch: `4.3-guides`.*

Quorum queues now honor 32 strict message priorities. Higher-priority ready messages are delivered first, replacing the previous two-level weighted ordering. The queue detail page in the management UI shows message counts by priority. [Priority changes](https://github.com/rabbitmq/rabbitmq-website/blob/main/blog/2026-04-23-rabbitmq-4.3-release/index.md)

## Streams, filtering, retention, replicas, and single active consumers

### Advertised TLS hostname in Stream metadata

*Source batch: `4.1.4`.*

The Stream protocol metadata response now carries the configured advertised TLS hostname, so clients that discover broker endpoints through metadata can use it for TLS connections. [#14345](https://github.com/rabbitmq/rabbitmq-server/pull/14345)

### AMQP 1.0 stream filters

*Source batch: `4.1-guides`.*

AMQP 1.0 stream consumers can use the Working Draft 09 `properties` and `application-properties` filters to receive a subset of messages in stream order.

*Source batch: `4.1.0`.*

AMQP 1.0 stream filters support string prefix and suffix matching. A filter can match at most 16 properties.

*Source batch: `4.2-guides`.*

RabbitMQ 4.2 evaluates SQL predicates on the broker before delivering matching stream messages. In the Java AMQP 1.0 client, pass the expression to `.filter().sql(...)` on the stream consumer. Use `properties.` and `header.` for AMQP fields and bare names for application properties. [SQL filtering guide](https://github.com/rabbitmq/rabbitmq-website/blob/main/blog/2025-09-23-sql-filter-expressions/index.md)

```java
String sql = "properties.subject = 'order.created' AND "
    + "properties.creation_time > UTC() - 3600000 AND "
    + "region IN ('AMER', 'EMEA') AND (header.priority > 4 OR price >= 99.99)";

Consumer consumer = connection.consumerBuilder()
    .queue("orders")
    .stream()
    .offset(FIRST)
    .filter()
        .sql(sql)
    .stream()
    .builder()
    .messageHandler((ctx, msg) -> ctx.accept())
    .build();
```

To skip chunks before evaluating SQL on individual messages, set the publisher annotation with `.annotation("x-stream-filter-value", "order.created")` and add `.filterValues("order.created")` before `.filter()` on the consumer.

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

For `LIKE` patterns with several wildcards, RabbitMQ limits the size of the value being matched independently of the message size limit. [#17332](https://github.com/rabbitmq/rabbitmq-server/pull/17332)

### Bulk stream replica management

*Source batch: `4.2.3`.*

Use `rabbitmq-streams grow` to add stream replicas to a node and `rabbitmq-streams shrink` to remove stream replicas from a node. [#15189](https://github.com/rabbitmq/rabbitmq-server/pull/15189)

### Empty properties in Stream open frames

*Source batch: `4.2.7`.*

Stream protocol clients can send an `open` frame with an empty properties map. [#16341](https://github.com/rabbitmq/rabbitmq-server/pull/16341)

### Minimum stream segment size

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

Stream segment size settings have a minimum of 4096 bytes in 4.3.8 and 4.4.1. [#18023](https://github.com/rabbitmq/rabbitmq-server/pull/18023)

### Stream chunk redelivery

*Source batch: `4.2.2`.*

A failed stream chunk delivery can now be retried without the previous cooldown delay. [#14766](https://github.com/rabbitmq/rabbitmq-server/pull/14766)

### Stream connections after coordinator exceptions

*Source batch: `4.1.2`.*

An unhandled exception in the stream coordinator closes the affected stream connections so clients can reconnect and reestablish their stream state.

### Stream consumer cleanup after replica failure

*Source batch: `4.1.2`.*

When a stream replica fails, RabbitMQ preserves consumers connected to other nodes during cleanup.

### Stream data directory

*Source batch: `4.2.2`.*

You can now select the directory where the broker stores stream data in `rabbitmq.conf`. [#15014](https://github.com/rabbitmq/rabbitmq-server/pull/15014)

### Stream declarations and initial offset

*Source batch: `4.1.5`.*

Stream declaration responses include the leader field for streams declared via AMQP 1.0 or AMQP 0-9-1. [#14476](https://github.com/rabbitmq/rabbitmq-server/pull/14476)

*Source batch: `4.3.0-update-2`.*

Concurrent declarations and retries of the same stream are idempotent. They no longer report a spurious error when creation succeeds. [#15706](https://github.com/rabbitmq/rabbitmq-server/pull/15706)

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

To start a stream at offset 100, set `x-stream-initial-offset` to `100` on queue declaration or pass `stream-initial-offset` in the Stream protocol's `Create` command. While the stream is empty, both `first` and `next` resolve to that offset, which is fixed at creation and must match on redeclaration. [#17300](https://github.com/rabbitmq/rabbitmq-server/pull/17300)

### Stream read-ahead

*Source batch: `4.2.1`.*

Set `stream.read_ahead` to control how much data RabbitMQ prefetches from disk when consumers read a stream. [#14948](https://github.com/rabbitmq/rabbitmq-server/pull/14948)

### Stream replication address family

*Source batch: `4.0.6`.*

In 4.0.8, set the replica IP address family in `advanced.config` when stream replication needs IPv6.

```erlang
[
    {osiris, [{replica_ip_address_family, inet6}]}
].
```

*Source batch: `4.2.2`.*

You can now select IPv4 or IPv6 for stream replica connections in `rabbitmq.conf`. [#15012](https://github.com/rabbitmq/rabbitmq-server/pull/15012)

### Stream retention and redeclaration

*Source batch: `4.0.6`.*

`rabbitmq-streams set_stream_retention_policy` is a no-op in 4.0.7. Set stream retention through a policy.

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

RabbitMQ compares `x-max-age` as a duration when redeclaring a stream. For example, a stream declared with `24h` can be redeclared with `1D`. [#17259](https://github.com/rabbitmq/rabbitmq-server/pull/17259)

### Stream single active consumer recovery

*Source batch: `4.0.8`.*

When a connection carrying consumers in a Stream single active consumer group drops, RabbitMQ 4.0.8 skips the disconnected consumers during promotion so a remaining consumer can take over delivery.

*Source batch: `4.1.2`.*

For emergency recovery, use `rabbitmq-streams activate_stream_consumer` to force activation of a specific single active consumer by stream name and reference.

```sh
rabbitmq-streams activate_stream_consumer --stream orders --reference orders-indexer
```

*Source batch: `4.1.4`.*

When the stream coordinator is unavailable, RabbitMQ retries a single active consumer's request to leave its group a few times before returning an error to the client. [#14341](https://github.com/rabbitmq/rabbitmq-server/pull/14341)

*Source batch: `4.2.4`.*

A stream single active consumer group can complete a handoff if the outgoing active consumer disconnects during deactivation. [#15353](https://github.com/rabbitmq/rabbitmq-server/pull/15353)

*Source batch: `4.3.4`.*

The Stream coordinator sends an activation notification when it reselects a consumer that is still deactivating, so the group can resume delivery. [#16976](https://github.com/rabbitmq/rabbitmq-server/pull/16976)

## Commercial messaging features and JMS selector limits

### Commercial JMS queues

*Source batch: `4.3-guides`.*

The commercial edition's JMS queue type supports broker-side selectors for consumers and non-destructive `QueueBrowser` reads. Declare the selectable message properties with the `x-selector-fields` queue argument or the `selector-fields` policy. JMS producers can set a delivery delay with `setDeliveryDelay`, and AMQP 1.0, AMQP 0-9-1, STOMP, and MQTT publishers can send to JMS queues. [JMS queue guide](https://techdocs.broadcom.com/us/en/vmware-tanzu/data-solutions/tanzu-rabbitmq-oci/4-3/tanzu-rabbitmq-oci-image/site-jms.html)

```json
{"selector-fields":["category","price","in_stock"]}
```

### JMS selector evaluation limits

*Source batch: `4.2.9`.*

The JMS Topic Exchange plugin now applies substantially lower limits when evaluating selectors. [#16951](https://github.com/rabbitmq/rabbitmq-server/pull/16951)

### RabbitMQ Stream connector for Spark

*Source batch: `4.3-guides`.*

The commercial connector exposes streams and super streams to Spark for batch and streaming processing. Choose a starting position by offset or timestamp, and use `rmq.stream.select.fields` to select message fields. [Connector guide](https://techdocs.broadcom.com/us/en/vmware-tanzu/data-solutions/tanzu-rmq-apache-spark/1-0/rmq-apache-spark-connector/overview.html)

```java
Dataset<Row> events = spark.readStream()
    .format("rabbitmq-stream")
    .option("uris", "rabbitmq-stream://guest:guest@localhost:5552/%2f")
    .option("super.stream", "events")
    .option("starting.offsets", "next")
    .option("rmq.stream.select.fields", "timestamp,payload")
    .load();
```

### Scheduled publishing with Delayed Queues

*Source batch: `4.3-guides`.*

The commercial Delayed Queue plugin lets AMQP 1.0 publishers schedule a publish with `x-opt-delivery-time` for an absolute time or `x-opt-delivery-delay` for a relative delay. The broker routes the message through the target exchange when due, and operators can browse or selectively purge pending messages. The older `rabbitmq-delayed-message-exchange` plugin is archived. [Delayed Queue guide](https://techdocs.broadcom.com/us/en/vmware-tanzu/data-solutions/tanzu-rabbitmq-oci/4-3/tanzu-rabbitmq-oci-image/site-delayed-queues.html)

### Stream Browser in the management UI

*Source batch: `4.3-guides`.*

The commercial **Stream Browser** tab lets operators inspect streams and super streams from a specific offset, timestamp, head, or tail. Expand a message to inspect its AMQP 1.0 sections and choose which sections to download. [Stream Browser guide](https://techdocs.broadcom.com/us/en/vmware-tanzu/data-solutions/tanzu-rabbitmq-oci/4-3/tanzu-rabbitmq-oci-image/site-stream-browser.html)
