# Federation, Shovels, and extensions

## Shovel protocols, definitions, and credentials

### AMQP 1.0 Shovel consumption past 65,535 messages

Source: `4.0.8`.

AMQP 1.0 shovels can continue consuming past 65,535 messages. Earlier versions could stall at that count.

### Complex headers in AMQP Shovels

Source: `4.1.1`.

AMQP 0-9-1 to AMQP 1.0 shovels can forward messages with complex header structures that previously caused conversion failures.

### AMQP 1.0 Shovel deletion settings

Source: `4.1.4`.

Shovel definition validation now rejects `src-delete-after` values that AMQP 1.0 shovels do not support. Check this setting when migrating an AMQP 0-9-1 shovel to AMQP 1.0, which accepts a narrower set of values. [#14420](https://github.com/rabbitmq/rabbitmq-server/pull/14420)

### Local Shovels

Source: `4.2.0`.

Use the `local` Shovel protocol for consumption and publishing within a single cluster. It uses intra-cluster connections for message transfer. [Release notes](https://github.com/rabbitmq/rabbitmq-server/blob/main/release-notes/4.2.0.md#local-shovels)

### SASL selection for AMQP 1.0 shovels

Source: `4.2.1`.

AMQP 1.0 shovels now honor the `sasl` query parameter in their connection URIs. A value already present in a shovel URI can take effect after upgrading. [#14867](https://github.com/rabbitmq/rabbitmq-server/pull/14867)

### Multiple queue arguments in dynamic shovels

Source: `4.2.5`.

Dynamic shovel declarations now handle multiple queue arguments in `src-queue-args` or `dest-queue-args` without the previous validation exception. [#8356](https://github.com/rabbitmq/rabbitmq-server/pull/8356)

### Shovel source consumer names

Source: `4.3.0`.

Set the optional `src-consumer-name` in a shovel definition, for example `"src-consumer-name": "orders-in"`. It sets the consumer tag for `amqp091` and `local` sources and the link identifier for `amqp10` sources. [Release notes](https://github.com/rabbitmq/rabbitmq-server/blob/main/release-notes/4.3.0.md)

### AMQP 1.0 Shovel source consumer arguments

Source: `4.3.3`.

Set `src-consumer-args` in a Shovel definition to pass consumer arguments to an AMQP 1.0 source. [#16800](https://github.com/rabbitmq/rabbitmq-server/pull/16800)

### Static Shovels with preconfigured topology

Source: `4.3.5-update-2`.

Static Shovels can start with `declarations` omitted, allowing them to use topology provisioned separately. [#17067](https://github.com/rabbitmq/rabbitmq-server/pull/17067)

### Dynamic Shovel TTL

Source: `4.3.5-update-2`.

Set `src-delete-after-duration` in a dynamic Shovel definition to have the Shovel delete itself after at least the specified duration. [#17055](https://github.com/rabbitmq/rabbitmq-server/pull/17055) [#17064](https://github.com/rabbitmq/rabbitmq-server/pull/17064)

### Shovel HTTP API URI handling

Source: `4.3.5`.

The Shovel HTTP API now processes Shovel URIs using the same rules as Federation upstream URIs. [#17134](https://github.com/rabbitmq/rabbitmq-server/issues/17134)

### Shovel TLS hostname matching

Source: `2026-09-rabbitmq-rabbitmq-server-release-notes`.

Use the `customize_hostname_check` query parameter in a Shovel's AMQP URI to control how the target hostname is matched against the server certificate, including wildcard matching. [#17221](https://github.com/rabbitmq/rabbitmq-server/pull/17221)

### Plugin-provided Shovel protocols

Source: `2026-09-rabbitmq-rabbitmq-server-release-notes`.

Shovel definitions accept installed plugins' Shovel types as values for `src-protocol` and `dest-protocol`. [#17341](https://github.com/rabbitmq/rabbitmq-server/issues/17341) [#17343](https://github.com/rabbitmq/rabbitmq-server/pull/17343)

### Credentials in Shovel direct URIs

Source: `2026-11-rabbitmq-rabbitmq-server-release-notes`.

Non-administrators must supply a password or token in a Shovel direct URI, even when it uses their own username. Administrators may omit the password. [#18004](https://github.com/rabbitmq/rabbitmq-server/pull/18004)

## Shovel delivery, resource alarms, and status

### Shovel message count

Source: `4.1.0`.

The Shovel plugin exposes a metric for the number of messages it forwards.

### Shovel status with metrics

Source: `4.1.4`.

`rabbitmqctl shovel_status` can now report the status of shovels whose status data includes metrics. [#14298](https://github.com/rabbitmq/rabbitmq-server/pull/14298)

### Prometheus Shovel status during startup

Source: `4.1.5`.

The Shovel Prometheus plugin handles the transient starting state when collecting status, preventing that state from raising an exception during a scrape. [#14481](https://github.com/rabbitmq/rabbitmq-server/pull/14481)

### Deleting Shovels from the CLI

Source: `4.2.0-update-2`.

RabbitMQ 4.2.0 fixes cases where `rabbitmqctl` failed to delete a Shovel. [#14623](https://github.com/rabbitmq/rabbitmq-server/issues/14623)

### Shovel pending message counts

Source: `4.2.0-update-2`.

Shovel reports the pending message count as an integer. [#14710](https://github.com/rabbitmq/rabbitmq-server/pull/14710)

### Destination resource alarms for shovels

Source: `4.2.1`.

AMQP 1.0 and `local` shovels handle resource alarms on the destination node more reliably in 4.2.1. [#14886](https://github.com/rabbitmq/rabbitmq-server/pull/14886)

### Stopping or deleting a shovel after its worker exits

Source: `4.2.4`.

You can stop or delete a shovel whose worker process has already exited. [#15408](https://github.com/rabbitmq/rabbitmq-server/pull/15408)

### AMQP 1.0 Shovel status URIs

Source: `4.2.6`.

AMQP 1.0 Shovel status omits full connection URIs from management API responses and CLI output. [#16108](https://github.com/rabbitmq/rabbitmq-server/pull/16108)

### Shovel status after deletion during startup

Source: `4.3.3`.

Deleting a Shovel in the `starting` state now removes its status entry even if it has yet to connect. [#16767](https://github.com/rabbitmq/rabbitmq-server/pull/16767)

### Static Shovel credentials in logs

Source: `4.3.3`.

The Shovel plugin fixes a case where broker logs could expose credentials from a static Shovel URI. [#16855](https://github.com/rabbitmq/rabbitmq-server/pull/16855) [#16835](https://github.com/rabbitmq/rabbitmq-server/issues/16835)

### Shovel topology setup errors

Source: `4.3.5`.

When a topology setup failure stops a Shovel worker, the error report now identifies the specific cause. [#17135](https://github.com/rabbitmq/rabbitmq-server/issues/17135)

### Shovel handling of destination rejections

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

In 4.3.7 and 4.4.0, a Shovel returns a destination-rejected message to the source as a failed delivery, including when the source uses AMQP 1.0. A quorum source queue dead-letters it once the delivery limit is exceeded, while a classic source queue keeps redelivering it until the destination accepts it. [#17794](https://github.com/rabbitmq/rabbitmq-server/pull/17794)

### Shovel delivery above the destination size limit

Source: `2026-11-rabbitmq-rabbitmq-server-release-notes`.

In 4.4.1, a Shovel drops a message when the destination refuses it for exceeding its maximum message size. [#18279](https://github.com/rabbitmq/rabbitmq-server/pull/18279)

### Shovel and Federation connection timeout

Source: `2026-11-rabbitmq-rabbitmq-server-release-notes`.

The connection timeout for both Shovel and Federation is capped at 180 seconds in 4.3.8 and 4.4.1. [#18037](https://github.com/rabbitmq/rabbitmq-server/pull/18037)

## Federation topology, URIs, and recovery

### Federation status queries

Source: `4.0.9`.

RabbitMQ 4.0.9 fixes an exception that could interrupt federation status queries through either the CLI or the management HTTP API.

### Exchange federation for MQTT 5.0 consumers

Source: `4.1.0`.

MQTT 5.0 subscribers can receive messages through federated exchanges.

### Exchange federation during mixed-version upgrades

Source: `4.1.8`.

RabbitMQ 4.1.8 restores exchange federation compatibility within a multi-node cluster running a mix of RabbitMQ 4.1.x and 4.2.x nodes. [#15252](https://github.com/rabbitmq/rabbitmq-server/pull/15252)

### Federation link recovery during shutdown

Source: `4.1.8`.

RabbitMQ suppresses federation link restarts during plugin or node shutdown. [#15258](https://github.com/rabbitmq/rabbitmq-server/pull/15258)

### Federation connection close timeout

Source: `4.1.8`.

The AMQP 0-9-1 connection close timeout for federation links was previously fixed at 10 seconds. In `rabbitmq.conf`, set it separately for exchange and queue federation in milliseconds, up to 5,000 ms. [#15268](https://github.com/rabbitmq/rabbitmq-server/pull/15268)

```ini
federation.exchanges.connection_close_timeout = 3000
federation.queues.connection_close_timeout = 3000
```

### Federation links during rolling restarts

Source: `4.2.7`.

RabbitMQ 4.2.7 fixes a startup failure that could leave federation links down during rolling cluster restarts. [#16234](https://github.com/rabbitmq/rabbitmq-server/pull/16234)

### Federation upstream URI validation

Source: `4.2.9`.

The Federation plugin validates upstream URIs more strictly, so some previously accepted URI configurations can be rejected. [#16942](https://github.com/rabbitmq/rabbitmq-server/pull/16942)

### Upstream removal for same-named federated queues and exchanges

Source: `4.3.4`.

When a federated queue and exchange share a name in the same virtual host, the exchange continues to federate through its remaining upstreams after an upstream is removed. [#16997](https://github.com/rabbitmq/rabbitmq-server/pull/16997)

### Federation upstream URI fallback

Source: `4.3.5-update-2`.

A Federation link can continue to other candidate upstream URIs when one is malformed. [#17046](https://github.com/rabbitmq/rabbitmq-server/pull/17046)

## Plugins, event messages, and interceptors

### AMQP 1.0 event exchange format

Source: `4.1.0`.

Configure `rabbitmq_event_exchange` to publish AMQP 1.0 messages to `amq.rabbitmq.event` so AMQP 1.0 consumers can receive structured event properties such as queue arguments and client-provided connection properties as lists or maps.

### Broker-side message interceptors

Source: `4.2.0`.

Broker plugins can intercept incoming and outgoing messages on AMQP 1.0, AMQP 0-9-1, MQTT 3, and MQTT 5 to validate or modify message metadata. Two optional built-in interceptors can timestamp outgoing messages or attach the publishing MQTT client's ID. [Message interceptors](https://www.rabbitmq.com/docs/next/message-interceptors)

### Plugin commands with missing installations

Source: `4.2.9`.

`rabbitmq-plugins` commands now tolerate enabled plugins whose files are missing. [#16896](https://github.com/rabbitmq/rabbitmq-server/pull/16896)

### Plugin commands targeting remote nodes

Source: `4.2.9`.

`rabbitmq-plugins list` now reports an unreachable target node. Plugin commands use the remote node's file paths, validate the target in offline mode, and report enabled status more accurately in `rabbitmq-plugins is_enabled`. [#16791](https://github.com/rabbitmq/rabbitmq-server/pull/16791) [#16842](https://github.com/rabbitmq/rabbitmq-server/pull/16842)

### JMS selector evaluation limits

Source: `4.2.9`.

The JMS Topic Exchange plugin now applies substantially lower limits when evaluating selectors. [#16951](https://github.com/rabbitmq/rabbitmq-server/pull/16951)

### AMQP 0-9-1 channel interceptor priorities

Source: `2026-09-rabbitmq-rabbitmq-server-release-notes`.

Interceptors can share an operation if they have distinct priorities. Lower numbers run first, and an interceptor with no configured priority uses `0`. Set persistent priorities by module in `rabbitmq.conf`. [#17182](https://github.com/rabbitmq/rabbitmq-server/pull/17182)

```ini
channel_interceptor.priorities.rabbit_timestamp_interceptor = 1
channel_interceptor.priorities.rabbit_routing_node_stamp_interceptor = 2
```

Run `rabbitmqctl list_channel_interceptors` to inspect active interceptors. Changes made with `rabbitmqctl set_channel_interceptor_priorities` last until the node restarts. [#17182](https://github.com/rabbitmq/rabbitmq-server/pull/17182)

### Runtime parameter values in event exchange messages

Source: `2026-11-rabbitmq-rabbitmq-server-release-notes`.

Event exchange messages omit runtime parameter values by default. Set `event_exchange.runtime_parameters.include_value = true` in `rabbitmq.conf` if event consumers need those values. [#18148](https://github.com/rabbitmq/rabbitmq-server/pull/18148)

### Sharding plugin limit

Source: `2026-11-rabbitmq-rabbitmq-server-release-notes`.

In 4.4.1, the Sharding plugin limits each node to 4096 shards. [#17927](https://github.com/rabbitmq/rabbitmq-server/pull/17927)

## Commercial queues, stream inspection, and Spark

### Commercial JMS queues

Source: `4.3-guides`.

The commercial edition's JMS queue type supports broker-side selectors for consumers and non-destructive `QueueBrowser` reads. Declare the selectable message properties with the `x-selector-fields` queue argument or the `selector-fields` policy. JMS producers can set a delivery delay with `setDeliveryDelay`, and AMQP 1.0, AMQP 0-9-1, STOMP, and MQTT publishers can send to JMS queues. [JMS queue guide](https://techdocs.broadcom.com/us/en/vmware-tanzu/data-solutions/tanzu-rabbitmq-oci/4-3/tanzu-rabbitmq-oci-image/site-jms.html)

```json
{"selector-fields":["category","price","in_stock"]}
```

### RabbitMQ Stream connector for Spark

Source: `4.3-guides`.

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

### Stream Browser in the management UI

Source: `4.3-guides`.

The commercial **Stream Browser** tab lets operators inspect streams and super streams from a specific offset, timestamp, head, or tail. Expand a message to inspect its AMQP 1.0 sections and choose which sections to download. [Stream Browser guide](https://techdocs.broadcom.com/us/en/vmware-tanzu/data-solutions/tanzu-rabbitmq-oci/4-3/tanzu-rabbitmq-oci-image/site-stream-browser.html)

### Scheduled publishing with Delayed Queues

Source: `4.3-guides`.

The commercial Delayed Queue plugin lets AMQP 1.0 publishers schedule a publish with `x-opt-delivery-time` for an absolute time or `x-opt-delivery-delay` for a relative delay. The broker routes the message through the target exchange when due, and operators can browse or selectively purge pending messages. The older `rabbitmq-delayed-message-exchange` plugin is archived. [Delayed Queue guide](https://techdocs.broadcom.com/us/en/vmware-tanzu/data-solutions/tanzu-rabbitmq-oci/4-3/tanzu-rabbitmq-oci-image/site-delayed-queues.html)
