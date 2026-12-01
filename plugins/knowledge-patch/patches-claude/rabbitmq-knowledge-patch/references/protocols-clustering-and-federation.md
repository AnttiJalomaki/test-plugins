# Protocols, Clustering, and Federation

Batch attributions identify the source of each item; version-specific conditions remain in the guidance.

## Cluster formation, peer discovery, and node membership

### AWS peer discovery hostname resolution

*Source batch: `4.2.4`.*

The AWS peer discovery plugin accepts multiple hostname resolution paths. Configure them when migrating between hostname schemes. [#14705](https://github.com/rabbitmq/rabbitmq-server/pull/14705)

### AWS peer discovery response ordering

*Source batch: `4.2.0-update-2`.*

The AWS peer discovery plugin handles EC2 responses with reordered entries in `networkInterfaceSet` or `privateIpAddressesSet`, preventing the ordering from disrupting cluster formation. [#14557](https://github.com/rabbitmq/rabbitmq-server/pull/14557)

### AWS signing for requests without a body

*Source batch: `4.3.3`.*

The AWS peer discovery plugin now signs requests without a body correctly using SigV4, fixing `SignatureDoesNotMatch` errors for requests such as S3 `GET`. [#16759](https://github.com/rabbitmq/rabbitmq-server/pull/16759)

### Cluster operations during node boot

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

CLI tools and peer discovery refuse to remove a cluster member while it is booting. In 4.4.1, `rabbitmqctl reset`, `rabbitmqctl join_cluster`, and similar commands also check the node's boot state. [#18232](https://github.com/rabbitmq/rabbitmq-server/pull/18232) [#18081](https://github.com/rabbitmq/rabbitmq-server/pull/18081)

### Consul peer discovery on HTTP 404

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

If the Consul API returns `404`, the node retries peer discovery during boot. [#17215](https://github.com/rabbitmq/rabbitmq-server/pull/17215)

### Consul peer discovery without service registration

*Source batch: `4.0.6`.*

From 4.0.6, the Consul backend can discover peers while another tool manages service registration. Disable registration in `rabbitmq.conf`.

```ini
cluster_formation.registration.enabled = false
```

### EC2 instance state in AWS peer discovery

*Source batch: `4.2.4`.*

AWS peer discovery excludes peers on EC2 instances in the `stopping`, `stopped`, `shutting-down`, and `terminated` states. [#15388](https://github.com/rabbitmq/rabbitmq-server/pull/15388)

### etcd peer discovery credentials

*Source batch: `4.2.3`.*

The etcd peer discovery plugin now authenticates with the configured password when connecting to an etcd endpoint that requires credentials. [#15191](https://github.com/rabbitmq/rabbitmq-server/issues/15191)

### Infinite peer discovery retries

*Source batch: `4.0.6`.*

In 4.0.8, set the peer discovery retry limit to `infinity` in `rabbitmq.conf` to retry without a limit.

```ini
cluster_formation.discovery_retry_limit = infinity
```

### IPv6-only AWS peer discovery

*Source batch: `4.2.2`.*

The AWS peer discovery plugin uses IPv6 discovery endpoints in IPv6-only environments. [#14974](https://github.com/rabbitmq/rabbitmq-server/issues/14974)

### Khepri cluster formation timeout

*Source batch: `4.0.6`.*

RabbitMQ 4.0.6 gives Khepri five minutes by default to form a cluster, matching Mnesia.

### Khepri startup with bound exclusive queues

*Source batch: `4.0.7`.*

RabbitMQ 4.0.7 fixes a startup failure on Khepri nodes whose metadata store contains an exclusive queue with at least one binding.

### Kubernetes peer discovery

*Source batch: `4.1.0`.*

On initial cluster formation, the Kubernetes peer discovery plugin uses the pod with ordinal `0` as the seed. Discovery no longer queries the Kubernetes API.

### Mixed-version Khepri clusters

*Source batch: `4.0.9`.*

RabbitMQ 4.0.9 improves compatibility when nodes in a cluster run different Khepri versions, as can happen during rolling upgrades.

### Node startup with incomplete quorum queue metadata

*Source batch: `4.3.3`.*

Nodes can start when a stored quorum queue record has its decorators set to `undefined`. This metadata condition previously caused startup to fail with `bad_generator`. [#16843](https://github.com/rabbitmq/rabbitmq-server/issues/16843) [#16844](https://github.com/rabbitmq/rabbitmq-server/pull/16844)

### Rejoining a Mnesia cluster after resetting a node

*Source batch: `4.0.6`.*

From 4.0.8, a reset Mnesia node that previously belonged to a cluster tries to leave the cluster and then retries joining it. Khepri already handled this case.

### Replica removal when forgetting a node

*Source batch: `4.3.0`.*

`rabbitmqctl forget_cluster_node` now removes the departing node's quorum queue and stream replicas before removing it from the metadata store cluster. [#15729](https://github.com/rabbitmq/rabbitmq-server/pull/15729)

### Startup safeguard for possible node resets

*Source batch: `4.1.2`.*

An opt-in setting makes a node refuse to boot when RabbitMQ finds evidence that the node may have been reset. [RabbitMQ pull request #14125](https://github.com/rabbitmq/rabbitmq-server/pull/14125)

## AMQP links, clients, message conversion, and Direct Reply-To

### AMQP 0-9-1 channel interceptor priorities

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

Interceptors can share an operation if they have distinct priorities. Lower numbers run first, and an interceptor with no configured priority uses `0`. Set persistent priorities by module in `rabbitmq.conf`. [#17182](https://github.com/rabbitmq/rabbitmq-server/pull/17182)

```ini
channel_interceptor.priorities.rabbit_timestamp_interceptor = 1
channel_interceptor.priorities.rabbit_routing_node_stamp_interceptor = 2
```

Run `rabbitmqctl list_channel_interceptors` to inspect active interceptors. Changes made with `rabbitmqctl set_channel_interceptor_priorities` last until the node restarts. [#17182](https://github.com/rabbitmq/rabbitmq-server/pull/17182)

### AMQP 0-9-1 to AMQP 1.0 body conversion

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

RabbitMQ 4.4.0 converts an AMQP 0-9-1 payload to a single AMQP 1.0 data section unless the payload already consists of valid AMQP 1.0 body sections. It ignores an unparseable `expiration` during that conversion. [#17272](https://github.com/rabbitmq/rabbitmq-server/pull/17272)

### AMQP 0-9-1 URI parameter validation

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

The Erlang client, Shovel, and Federation reject unsupported values at URI parsing time. `auth_mechanism` accepts `plain`, `amqplain`, `external`, or `crdemo`, and `verify` accepts `verify_peer` or `verify_none`. [#17466](https://github.com/rabbitmq/rabbitmq-server/pull/17466)

### AMQP 1.0 Direct Reply-To

*Source batch: `4.2.0`.*

AMQP 1.0 supports Direct Reply-To, including when the requester and responder use different AMQP versions. For AMQP 0-9-1 responders, a mandatory publish addressed only to `amq.rabbitmq.reply-to.*` counts as routed even if the requester has disconnected, so the broker sends no `basic.return` in that case. [Direct Reply-To](https://www.rabbitmq.com/docs/next/direct-reply-to)

*Source batch: `4.3.0`.*

RabbitMQ now rejects attempts to bind a Direct Reply-To pseudo-queue. Remove those binding calls from requester setup. [#15935](https://github.com/rabbitmq/rabbitmq-server/pull/15935)

*Source batch: `4.3.5-update-2`.*

When multiple routing targets for a single Direct Reply-To publish resolve to the same process, RabbitMQ delivers at most one copy to that process. [#17071](https://github.com/rabbitmq/rabbitmq-server/pull/17071)

### AMQP 1.0 durability with an omitted header

*Source batch: `4.2.0`.*

When an AMQP 1.0 sender omits the header section, RabbitMQ now treats the message as non-durable. Set the header's `durable` field to `true` for messages that require durability. [#13918](https://github.com/rabbitmq/rabbitmq-server/pull/13918)

### AMQP 1.0 floating-point serialization

*Source batch: `4.1.3`.*

4.1.3 fixes two exceptions that could occur when serializing IEEE 754-2008 values in AMQP 1.0. [#14213](https://github.com/rabbitmq/rabbitmq-server/pull/14213)

### AMQP 1.0 input validation

*Source batch: `4.3.5-update-2`.*

RabbitMQ returns a framing error to the AMQP 1.0 client for a malformed frame. The message parser also validates message sections more strictly. [#17101](https://github.com/rabbitmq/rabbitmq-server/pull/17101) [#17049](https://github.com/rabbitmq/rabbitmq-server/pull/17049)

### AMQP 1.0 pre-authentication frame limit

*Source batch: `4.1.0-update-2`.*

The higher default frame limit on AMQP 1.0 connections lets clients present larger OAuth 2 JWTs during authentication without broker configuration changes.

### AMQP 1.0 publisher rejection diagnostics

*Source batch: `4.3-guides`.*

When a publish fans out to multiple queues, AMQP 1.0 publishers can inspect the `Rejected` outcome for the rejecting queue's name and the reason, such as a queue being full or unavailable. [Rejection details](https://github.com/rabbitmq/rabbitmq-website/blob/main/blog/2026-04-23-rabbitmq-4.3-release/index.md)

*Source batch: `4.3.0`.*

Read `queue` and `reason` from the `error.info` map of the `Rejected` outcome. The reason is `maxlen` or `unavailable`. [#15075](https://github.com/rabbitmq/rabbitmq-server/pull/15075)

### AMQP 1.0 queue purge response

*Source batch: `4.0.6`.*

From 4.0.6, a purge of a nonexistent queue through the Erlang AMQP 1.0 client returns `404`.

### AMQP 1.0 settlement on failed link attachment

*Source batch: `4.2.2`.*

When attachment fails because the source queue or stream is missing, the AMQP 1.0 link error response now includes settlement information. [#15004](https://github.com/rabbitmq/rabbitmq-server/pull/15004)

### AMQP cross-protocol header values

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

Conversion between AMQP 0-9-1 and AMQP 1.0 now handles `decimal` and `null` headers, as well as `float`, `double`, and `null` annotations set by the AMQP 1.0 `modified` outcome. [#18042](https://github.com/rabbitmq/rabbitmq-server/pull/18042) [#18156](https://github.com/rabbitmq/rabbitmq-server/pull/18156)

### Concurrent queue declarations in the Erlang AMQP 1.0 client

*Source batch: `4.0.9`.*

The Erlang AMQP 1.0 client fixes an exception that could cause concurrent queue declarations to fail.

### Duplicate AMQP 1.0 link handles

*Source batch: `4.3.0-update-2`.*

Attaching a link with a handle already in use on the same AMQP 1.0 session now raises a `handle-in-use` session error. Use distinct handles for simultaneous links on a session. [#16039](https://github.com/rabbitmq/rabbitmq-server/pull/16039)

### Durable declarations in the Erlang AMQP 1.0 client

*Source batch: `4.1.0`.*

The Erlang AMQP 1.0 client's declaration API only supports durable entities.

### Dynamic AMQP 1.0 links

*Source batch: `4.1.0`.*

Set the `dynamic` field to `true` on an AMQP 1.0 source or target to create an exclusive queue for the link. This lets RPC clients obtain a reply queue when they attach a receiver.

### Erlang AMQP 1.0 client frame size

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

The Erlang AMQP 1.0 client shipped with 4.4.1 limits the maximum frame size to 512 bytes through 16 MiB. [#18096](https://github.com/rabbitmq/rabbitmq-server/pull/18096)

### Erlang AMQP 1.0 connection timeout

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

Set `connect_timeout` in milliseconds in the Erlang AMQP 1.0 client's connection configuration to bound the socket connect and TLS handshake. The defaults are `infinity` for TCP and TLS and 5000 ms for WebSockets. [#17549](https://github.com/rabbitmq/rabbitmq-server/pull/17549)

### Exclusive AMQP 1.0 container IDs

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

An AMQP 1.0 client can request exclusive ownership of its container ID, with a choice of refusing the new connection or closing the existing one on conflict. Use `rabbitmqctl sole_connection_status` to inspect sole connections and `rabbitmqctl sole_connection_force_delete` to manage them. [Connection Uniqueness extension](https://docs.oasis-open.org/amqp/soleconn/v1.0/soleconn-v1.0.html) [#16669](https://github.com/rabbitmq/rabbitmq-server/pull/16669)

### Legacy cross-protocol message metadata

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

When converting messages stored before 4.0, RabbitMQ 4.4.0 treats `x-amqp-1.0-properties`, `x-amqp-1.0-app-properties`, `x-amqp-1.0-message-annotations`, and `x-amqp-1.0-footer` as ordinary extension headers. Reading pre-4.0 stream entries also stops restoring delivery mode, priority, and expiration from `x-basic-delivery-mode`, `x-basic-priority`, and `x-basic-expiration`. [4.4.0 release notes](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.0)

### Passive declarations with non-ASCII names

*Source batch: `4.1.0-update-2`.*

When a passive AMQP 0-9-1 declaration fails for a queue or stream with a non-ASCII name, RabbitMQ can now return the channel exception. This also applies to passive declarations made by the Shovel plugin.

## MQTT, STOMP, and WebSocket behavior

### Exclusive queues for STOMP subscriptions

*Source batch: `4.3.0`.*

Some STOMP destinations that used transient non-exclusive queues now create exclusive subscription queues tied to the subscribing connection. [#13016](https://github.com/rabbitmq/rabbitmq-server/pull/13016)

### HTTP/2 for WebSocket connections

*Source batch: `4.2.0`.*

The Web MQTT and Web STOMP plugins enable HTTP/2 for WebSocket connections by default. [#14500](https://github.com/rabbitmq/rabbitmq-server/pull/14500)

### MQTT 3.1 over WebSocket

*Source batch: `4.2.2`.*

Web MQTT clients can request the `mqttv3.1` WebSocket subprotocol as well as `mqtt`. [#15009](https://github.com/rabbitmq/rabbitmq-server/pull/15009)

### MQTT 5.0 property validation

*Source batch: `4.3.5-update-2`.*

RabbitMQ rejects MQTT 5.0 properties that are invalid for their packet type. It also rejects `Receive Maximum` set to `0`. [#17039](https://github.com/rabbitmq/rabbitmq-server/pull/17039) [#17035](https://github.com/rabbitmq/rabbitmq-server/pull/17035)

### MQTT 5.0 QoS 0 queue cleanup

*Source batch: `4.1.1`.*

RabbitMQ deletes the transient queue backing an MQTT 5.0 QoS 0 subscription when the client connection closes.

### MQTT 5.0 queue length rejection

*Source batch: `4.3.0`.*

An MQTT 5.0 publisher receives a `Quota exceeded` reason code in `PUBACK` when the target queue rejects the publish because it has reached its maximum length. [#15075](https://github.com/rabbitmq/rabbitmq-server/pull/15075)

### MQTT authorization failure handling

*Source batch: `4.1.8`.*

Set `mqtt.disconnect_on_unauthorized` to `false` in `rabbitmq.conf` to keep MQTT connections open and return a protocol-level response on authorization failure. The default `true` closes the connection. [#15201](https://github.com/rabbitmq/rabbitmq-server/pull/15201)

```ini
mqtt.disconnect_on_unauthorized = false
```

### MQTT retained messages during metadata migration

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

Retained MQTT messages now survive migration of the metadata store to Khepri. [#18185](https://github.com/rabbitmq/rabbitmq-server/issues/18185) [#18186](https://github.com/rabbitmq/rabbitmq-server/pull/18186)

### MQTT topic permission variables

*Source batch: `4.2.4`.*

RabbitMQ escapes regular expression metacharacters in values substituted into MQTT topic permission patterns. Those characters in the substituted values match literally. [#15442](https://github.com/rabbitmq/rabbitmq-server/pull/15442)

### Peer host detection with PROXY protocol

*Source batch: `4.3.3`.*

MQTT, Web MQTT, and Web STOMP now detect the peer host correctly when PROXY protocol is enabled. [#16933](https://github.com/rabbitmq/rabbitmq-server/pull/16933)

### STOMP and Web STOMP frame size enforcement

*Source batch: `4.3.5-update-2`.*

STOMP enforces its frame size limit earlier in connection setup. After authentication, Web STOMP checks the accumulated frame size against `max_frame_size`. [#17116](https://github.com/rabbitmq/rabbitmq-server/pull/17116) [#17065](https://github.com/rabbitmq/rabbitmq-server/pull/17065)

### Web MQTT login and frame limits

*Source batch: `4.3.0`.*

The TCP listener's `login_timeout` now also applies to Web MQTT connections. Their decompressed WebSocket frame size limit starts at `mqtt.max_packet_size_unauthenticated` and increases after a successful MQTT CONNECT. [#16120](https://github.com/rabbitmq/rabbitmq-server/pull/16120) · [#16180](https://github.com/rabbitmq/rabbitmq-server/pull/16180)

### Web STOMP login and frame limits

*Source batch: `4.2.6`.*

Web STOMP now enforces `login_timeout` on WebSocket connections. The default `max_frame_size` starts with a smaller pre-authentication limit and increases after a successful STOMP `CONNECT`. [#16120](https://github.com/rabbitmq/rabbitmq-server/pull/16120) · [#16180](https://github.com/rabbitmq/rabbitmq-server/pull/16180)

## Shovel and Federation transfer, topology, status, and recovery

### AMQP 1.0 Shovel consumption past 65,535 messages

*Source batch: `4.0.8`.*

AMQP 1.0 shovels can continue consuming past 65,535 messages. Earlier versions could stall at that count.

### AMQP 1.0 Shovel deletion settings

*Source batch: `4.1.4`.*

Shovel definition validation now rejects `src-delete-after` values that AMQP 1.0 shovels do not support. Check this setting when migrating an AMQP 0-9-1 shovel to AMQP 1.0, which accepts a narrower set of values. [#14420](https://github.com/rabbitmq/rabbitmq-server/pull/14420)

### AMQP 1.0 Shovel source consumer arguments

*Source batch: `4.3.3`.*

Set `src-consumer-args` in a Shovel definition to pass consumer arguments to an AMQP 1.0 source. [#16800](https://github.com/rabbitmq/rabbitmq-server/pull/16800)

### AMQP 1.0 Shovel status URIs

*Source batch: `4.2.6`.*

AMQP 1.0 Shovel status omits full connection URIs from management API responses and CLI output. [#16108](https://github.com/rabbitmq/rabbitmq-server/pull/16108)

### Complex headers in AMQP Shovels

*Source batch: `4.1.1`.*

AMQP 0-9-1 to AMQP 1.0 shovels can forward messages with complex header structures that previously caused conversion failures.

### Deleting Shovels from the CLI

*Source batch: `4.2.0-update-2`.*

RabbitMQ 4.2.0 fixes cases where `rabbitmqctl` failed to delete a Shovel. [#14623](https://github.com/rabbitmq/rabbitmq-server/issues/14623)

### Destination resource alarms for shovels

*Source batch: `4.2.1`.*

AMQP 1.0 and `local` shovels handle resource alarms on the destination node more reliably in 4.2.1. [#14886](https://github.com/rabbitmq/rabbitmq-server/pull/14886)

### Dynamic Shovel TTL

*Source batch: `4.3.5-update-2`.*

Set `src-delete-after-duration` in a dynamic Shovel definition to have the Shovel delete itself after at least the specified duration. [#17055](https://github.com/rabbitmq/rabbitmq-server/pull/17055) [#17064](https://github.com/rabbitmq/rabbitmq-server/pull/17064)

### Exchange federation during mixed-version upgrades

*Source batch: `4.1.8`.*

RabbitMQ 4.1.8 restores exchange federation compatibility within a multi-node cluster running a mix of RabbitMQ 4.1.x and 4.2.x nodes. [#15252](https://github.com/rabbitmq/rabbitmq-server/pull/15252)

### Exchange federation for MQTT 5.0 consumers

*Source batch: `4.1.0`.*

MQTT 5.0 subscribers can receive messages through federated exchanges.

### Federation connection close timeout

*Source batch: `4.1.8`.*

The AMQP 0-9-1 connection close timeout for federation links was previously fixed at 10 seconds. In `rabbitmq.conf`, set it separately for exchange and queue federation in milliseconds, up to 5,000 ms. [#15268](https://github.com/rabbitmq/rabbitmq-server/pull/15268)

```ini
federation.exchanges.connection_close_timeout = 3000
federation.queues.connection_close_timeout = 3000
```

### Federation link recovery during shutdown

*Source batch: `4.1.8`.*

RabbitMQ suppresses federation link restarts during plugin or node shutdown. [#15258](https://github.com/rabbitmq/rabbitmq-server/pull/15258)

### Federation links during rolling restarts

*Source batch: `4.2.7`.*

RabbitMQ 4.2.7 fixes a startup failure that could leave federation links down during rolling cluster restarts. [#16234](https://github.com/rabbitmq/rabbitmq-server/pull/16234)

### Federation status queries

*Source batch: `4.0.9`.*

RabbitMQ 4.0.9 fixes an exception that could interrupt federation status queries through either the CLI or the management HTTP API.

### Federation upstream URI handling

*Source batch: `4.2.9`.*

The Federation plugin validates upstream URIs more strictly, so some previously accepted URI configurations can be rejected. [#16942](https://github.com/rabbitmq/rabbitmq-server/pull/16942)

*Source batch: `4.3.5-update-2`.*

A Federation link can continue to other candidate upstream URIs when one is malformed. [#17046](https://github.com/rabbitmq/rabbitmq-server/pull/17046)

*Source batch: `4.3.5`.*

The Shovel HTTP API now processes Shovel URIs using the same rules as Federation upstream URIs. [#17134](https://github.com/rabbitmq/rabbitmq-server/issues/17134)

### Local Shovels

*Source batch: `4.2.0`.*

Use the `local` Shovel protocol for consumption and publishing within a single cluster. It uses intra-cluster connections for message transfer. [Release notes](https://github.com/rabbitmq/rabbitmq-server/blob/main/release-notes/4.2.0.md#local-shovels)

### Multiple queue arguments in dynamic shovels

*Source batch: `4.2.5`.*

Dynamic shovel declarations now handle multiple queue arguments in `src-queue-args` or `dest-queue-args` without the previous validation exception. [#8356](https://github.com/rabbitmq/rabbitmq-server/pull/8356)

### Plugin-provided Shovel protocols

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

Shovel definitions accept installed plugins' Shovel types as values for `src-protocol` and `dest-protocol`. [#17341](https://github.com/rabbitmq/rabbitmq-server/issues/17341) [#17343](https://github.com/rabbitmq/rabbitmq-server/pull/17343)

### Publishing during resource alarms

*Source batch: `4.2.0`.*

Direct AMQP 0-9-1 Shovel connections within a cluster now block on resource alarms. MQTT, Web MQTT, and STOMP connections blocked by simultaneous memory and disk alarms stay blocked until both clear. [#14657](https://github.com/rabbitmq/rabbitmq-server/issues/14657) [#14795](https://github.com/rabbitmq/rabbitmq-server/pull/14795)

### SASL selection for AMQP 1.0 shovels

*Source batch: `4.2.1`.*

AMQP 1.0 shovels now honor the `sasl` query parameter in their connection URIs. A value already present in a shovel URI can take effect after upgrading. [#14867](https://github.com/rabbitmq/rabbitmq-server/pull/14867)

### Shovel and Federation connection timeout

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

The connection timeout for both Shovel and Federation is capped at 180 seconds in 4.3.8 and 4.4.1. [#18037](https://github.com/rabbitmq/rabbitmq-server/pull/18037)

### Shovel destination rejection and message size

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

In 4.3.7 and 4.4.0, a Shovel returns a destination-rejected message to the source as a failed delivery, including when the source uses AMQP 1.0. A quorum source queue dead-letters it once the delivery limit is exceeded, while a classic source queue keeps redelivering it until the destination accepts it. [#17794](https://github.com/rabbitmq/rabbitmq-server/pull/17794)

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

In 4.4.1, a Shovel drops a message when the destination refuses it for exceeding its maximum message size. [#18279](https://github.com/rabbitmq/rabbitmq-server/pull/18279)

### Shovel pending message counts

*Source batch: `4.2.0-update-2`.*

Shovel reports the pending message count as an integer. [#14710](https://github.com/rabbitmq/rabbitmq-server/pull/14710)

### Shovel source consumer names

*Source batch: `4.3.0`.*

Set the optional `src-consumer-name` in a shovel definition, for example `"src-consumer-name": "orders-in"`. It sets the consumer tag for `amqp091` and `local` sources and the link identifier for `amqp10` sources. [Release notes](https://github.com/rabbitmq/rabbitmq-server/blob/main/release-notes/4.3.0.md)

### Shovel status after deletion during startup

*Source batch: `4.3.3`.*

Deleting a Shovel in the `starting` state now removes its status entry even if it has yet to connect. [#16767](https://github.com/rabbitmq/rabbitmq-server/pull/16767)

### Shovel status with metrics

*Source batch: `4.1.4`.*

`rabbitmqctl shovel_status` can now report the status of shovels whose status data includes metrics. [#14298](https://github.com/rabbitmq/rabbitmq-server/pull/14298)

### Shovel TLS hostname matching

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

Use the `customize_hostname_check` query parameter in a Shovel's AMQP URI to control how the target hostname is matched against the server certificate, including wildcard matching. [#17221](https://github.com/rabbitmq/rabbitmq-server/pull/17221)

### Shovel topology setup errors

*Source batch: `4.3.5`.*

When a topology setup failure stops a Shovel worker, the error report now identifies the specific cause. [#17135](https://github.com/rabbitmq/rabbitmq-server/issues/17135)

### Static Shovel credentials in logs

*Source batch: `4.3.3`.*

The Shovel plugin fixes a case where broker logs could expose credentials from a static Shovel URI. [#16855](https://github.com/rabbitmq/rabbitmq-server/pull/16855) [#16835](https://github.com/rabbitmq/rabbitmq-server/issues/16835)

### Static Shovels with preconfigured topology

*Source batch: `4.3.5-update-2`.*

Static Shovels can start with `declarations` omitted, allowing them to use topology provisioned separately. [#17067](https://github.com/rabbitmq/rabbitmq-server/pull/17067)

### Stopping or deleting a shovel after its worker exits

*Source batch: `4.2.4`.*

You can stop or delete a shovel whose worker process has already exited. [#15408](https://github.com/rabbitmq/rabbitmq-server/pull/15408)

### Upstream removal for same-named federated queues and exchanges

*Source batch: `4.3.4`.*

When a federated queue and exchange share a name in the same virtual host, the exchange continues to federate through its remaining upstreams after an upstream is removed. [#16997](https://github.com/rabbitmq/rabbitmq-server/pull/16997)
