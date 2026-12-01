# Protocols and clients

## AMQP negotiation, validation, and delivery

### AMQP 0-9-1 pre-authentication frame limit

Source: `4.1-guides`.

The pre-authentication limit rises from 4096 to 8192 bytes, so clients that override `frame_max` must request at least 8192 bytes (the server default is 131072). For `amqplib`, use version 0.10.7 or later or explicitly set a compatible `frame_max`.

### Multiple AMQP 1.0 routing keys

Source: `4.1.0`.

Use the `x-cc` message annotation to supply additional routing keys as an AMQP list of strings, for example `["orders.created", "orders.audit"]`.

### Dynamic AMQP 1.0 links

Source: `4.1.0`.

Set the `dynamic` field to `true` on an AMQP 1.0 source or target to create an exclusive queue for the link. This lets RPC clients obtain a reply queue when they attach a receiver.

### AMQP 1.0 pre-authentication frame limit

Source: `4.1.0-update-2`.

The higher default frame limit on AMQP 1.0 connections lets clients present larger OAuth 2 JWTs during authentication without broker configuration changes.

### AMQP listener diagnostics

Source: `4.1.0-update-2`.

AMQP 1.0 and AMQP 0-9-1 listeners report more specific negotiation errors when a TLS client connects to a plaintext port or an HTTP GET reaches an AMQP port.

### Passive declarations with non-ASCII names

Source: `4.1.0-update-2`.

When a passive AMQP 0-9-1 declaration fails for a queue or stream with a non-ASCII name, RabbitMQ can now return the channel exception. This also applies to passive declarations made by the Shovel plugin.

### AMQP 1.0 floating-point serialization

Source: `4.1.3`.

4.1.3 fixes two exceptions that could occur when serializing IEEE 754-2008 values in AMQP 1.0. [#14213](https://github.com/rabbitmq/rabbitmq-server/pull/14213)

### AMQP 1.0 durability with an omitted header

Source: `4.2.0`.

When an AMQP 1.0 sender omits the header section, RabbitMQ now treats the message as non-durable. Set the header's `durable` field to `true` for messages that require durability. [#13918](https://github.com/rabbitmq/rabbitmq-server/pull/13918)

### AMQP 1.0 settlement on failed link attachment

Source: `4.2.2`.

When attachment fails because the source queue or stream is missing, the AMQP 1.0 link error response now includes settlement information. [#15004](https://github.com/rabbitmq/rabbitmq-server/pull/15004)

### AMQP 1.0 publisher rejection diagnostics

Source: `4.3-guides`.

When a publish fans out to multiple queues, AMQP 1.0 publishers can inspect the `Rejected` outcome for the rejecting queue's name and the reason, such as a queue being full or unavailable. [Rejection details](https://github.com/rabbitmq/rabbitmq-website/blob/main/blog/2026-04-23-rabbitmq-4.3-release/index.md)

Source: `4.3.0`.

Read `queue` and `reason` from the `error.info` map of the `Rejected` outcome. The reason is `maxlen` or `unavailable`. [#15075](https://github.com/rabbitmq/rabbitmq-server/pull/15075)

### Duplicate AMQP 1.0 link handles

Source: `4.3.0-update-2`.

Attaching a link with a handle already in use on the same AMQP 1.0 session now raises a `handle-in-use` session error. Use distinct handles for simultaneous links on a session. [#16039](https://github.com/rabbitmq/rabbitmq-server/pull/16039)

### Per-user channel limit errors

Source: `4.2.6`.

When a client exceeds its per-user channel limit, the channel limit error now identifies that limit as the cause. [#15750](https://github.com/rabbitmq/rabbitmq-server/pull/15750)

### AMQP 1.0 input validation

Source: `4.3.5-update-2`.

RabbitMQ returns a framing error to the AMQP 1.0 client for a malformed frame. The message parser also validates message sections more strictly. [#17101](https://github.com/rabbitmq/rabbitmq-server/pull/17101) [#17049](https://github.com/rabbitmq/rabbitmq-server/pull/17049)

### AMQP 0-9-1 transaction publish limit

Source: `2026-09-rabbitmq-rabbitmq-server-release-notes`.

A channel can buffer up to 10,000 publishes in an open transaction by default. Set `channel_tx_message_max = 10000` in `rabbitmq.conf` to select the limit explicitly. Exceeding it raises a `precondition_failed` channel exception. [#17331](https://github.com/rabbitmq/rabbitmq-server/pull/17331)

### Exclusive AMQP 1.0 container IDs

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

An AMQP 1.0 client can request exclusive ownership of its container ID, with a choice of refusing the new connection or closing the existing one on conflict. Use `rabbitmqctl sole_connection_status` to inspect sole connections and `rabbitmqctl sole_connection_force_delete` to manage them. [Connection Uniqueness extension](https://docs.oasis-open.org/amqp/soleconn/v1.0/soleconn-v1.0.html) [#16669](https://github.com/rabbitmq/rabbitmq-server/pull/16669)

## Direct Reply-To

### Direct Reply-To

Source: `4.2.0`.

AMQP 1.0 supports Direct Reply-To, including when the requester and responder use different AMQP versions. For AMQP 0-9-1 responders, a mandatory publish addressed only to `amq.rabbitmq.reply-to.*` counts as routed even if the requester has disconnected, so the broker sends no `basic.return` in that case. [Direct Reply-To](https://www.rabbitmq.com/docs/next/direct-reply-to)

### Direct Reply-To binding errors

Source: `4.3.0`.

RabbitMQ now rejects attempts to bind a Direct Reply-To pseudo-queue. Remove those binding calls from requester setup. [#15935](https://github.com/rabbitmq/rabbitmq-server/pull/15935)

### Direct Reply-To delivery through multiple targets

Source: `4.3.5-update-2`.

When multiple routing targets for a single Direct Reply-To publish resolve to the same process, RabbitMQ delivers at most one copy to that process. [#17071](https://github.com/rabbitmq/rabbitmq-server/pull/17071)

## Cross-protocol message conversion

### Legacy cross-protocol message metadata

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

When converting messages stored before 4.0, RabbitMQ 4.4.0 treats `x-amqp-1.0-properties`, `x-amqp-1.0-app-properties`, `x-amqp-1.0-message-annotations`, and `x-amqp-1.0-footer` as ordinary extension headers. Reading pre-4.0 stream entries also stops restoring delivery mode, priority, and expiration from `x-basic-delivery-mode`, `x-basic-priority`, and `x-basic-expiration`. [4.4.0 release notes](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.0)

### AMQP 0-9-1 to AMQP 1.0 body conversion

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

RabbitMQ 4.4.0 converts an AMQP 0-9-1 payload to a single AMQP 1.0 data section unless the payload already consists of valid AMQP 1.0 body sections. It ignores an unparseable `expiration` during that conversion. [#17272](https://github.com/rabbitmq/rabbitmq-server/pull/17272)

### AMQP cross-protocol header values

Source: `2026-11-rabbitmq-rabbitmq-server-release-notes`.

Conversion between AMQP 0-9-1 and AMQP 1.0 now handles `decimal` and `null` headers, as well as `float`, `double`, and `null` annotations set by the AMQP 1.0 `modified` outcome. [#18042](https://github.com/rabbitmq/rabbitmq-server/pull/18042) [#18156](https://github.com/rabbitmq/rabbitmq-server/pull/18156)

## Stream wire protocol and client limits

### TCP health probes for Stream listeners

Source: `4.0.8`.

A TCP-only load balancer probe can connect to a Stream listener and disconnect before completing the Stream protocol handshake without generating an exception in the broker log.

### Advertised TLS hostname in Stream metadata

Source: `4.1.4`.

The Stream protocol metadata response now carries the configured advertised TLS hostname, so clients that discover broker endpoints through metadata can use it for TLS connections. [#14345](https://github.com/rabbitmq/rabbitmq-server/pull/14345)

### Empty properties in Stream open frames

Source: `4.2.7`.

Stream protocol clients can send an `open` frame with an empty properties map. [#16341](https://github.com/rabbitmq/rabbitmq-server/pull/16341)

### Stream publisher and subscription limits

Source: `4.3.5-update-2`.

RabbitMQ rejects attempts to add more than 256 publishers or more than 256 subscriptions to a single Stream protocol connection. [#17123](https://github.com/rabbitmq/rabbitmq-server/pull/17123)

### Stream frame size before Open

Source: `4.3.5-update-2`.

Stream connections have a frame limit of 8192 bytes until `open` succeeds. Set `stream.initial_frame_max = 8192` in `rabbitmq.conf` to select that limit explicitly. [#17053](https://github.com/rabbitmq/rabbitmq-server/pull/17053)

### Stream sub-entry batch size

Source: `4.3.5-update-2`.

The broker caps a published sub-entry batch's declared uncompressed size at 64 MiB by default. To set the cap explicitly, use `stream.max_uncompressed_sub_entry_batch_size = 67108864` in `rabbitmq.conf` and match it in publishing clients, such as with the Java client's `maxUncompressedSubEntryBatchSize`. [#17103](https://github.com/rabbitmq/rabbitmq-server/pull/17103)

## MQTT, STOMP, and WebSocket behavior

### Authenticated MQTT maximum packet size

Source: `4.1-guides`.

The default drops from 256 MiB to 16 MiB. Set `mqtt.max_packet_size_authenticated` to override it, up to `max_message_size`, which also defaults to 16 MiB.

```ini
mqtt.max_packet_size_authenticated = 8388608
```

### MQTT 5.0 QoS 0 queue cleanup

Source: `4.1.1`.

RabbitMQ deletes the transient queue backing an MQTT 5.0 QoS 0 subscription when the client connection closes.

### Publishing during resource alarms

Source: `4.2.0`.

Direct AMQP 0-9-1 Shovel connections within a cluster now block on resource alarms. MQTT, Web MQTT, and STOMP connections blocked by simultaneous memory and disk alarms stay blocked until both clear. [#14657](https://github.com/rabbitmq/rabbitmq-server/issues/14657) [#14795](https://github.com/rabbitmq/rabbitmq-server/pull/14795)

### HTTP/2 for WebSocket connections

Source: `4.2.0`.

The Web MQTT and Web STOMP plugins enable HTTP/2 for WebSocket connections by default. [#14500](https://github.com/rabbitmq/rabbitmq-server/pull/14500)

### MQTT 3.1 over WebSocket

Source: `4.2.2`.

Web MQTT clients can request the `mqttv3.1` WebSocket subprotocol as well as `mqtt`. [#15009](https://github.com/rabbitmq/rabbitmq-server/pull/15009)

### MQTT 5.0 queue length rejection

Source: `4.3.0`.

An MQTT 5.0 publisher receives a `Quota exceeded` reason code in `PUBACK` when the target queue rejects the publish because it has reached its maximum length. [#15075](https://github.com/rabbitmq/rabbitmq-server/pull/15075)

### Web MQTT login and frame limits

Source: `4.3.0`.

The TCP listener's `login_timeout` now also applies to Web MQTT connections. Their decompressed WebSocket frame size limit starts at `mqtt.max_packet_size_unauthenticated` and increases after a successful MQTT CONNECT. [#16120](https://github.com/rabbitmq/rabbitmq-server/pull/16120) · [#16180](https://github.com/rabbitmq/rabbitmq-server/pull/16180)

### Exclusive queues for STOMP subscriptions

Source: `4.3.0`.

Some STOMP destinations that used transient non-exclusive queues now create exclusive subscription queues tied to the subscribing connection. [#13016](https://github.com/rabbitmq/rabbitmq-server/pull/13016)

### Web STOMP login and frame limits

Source: `4.2.6`.

Web STOMP now enforces `login_timeout` on WebSocket connections. The default `max_frame_size` starts with a smaller pre-authentication limit and increases after a successful STOMP `CONNECT`. [#16120](https://github.com/rabbitmq/rabbitmq-server/pull/16120) · [#16180](https://github.com/rabbitmq/rabbitmq-server/pull/16180)

### Peer host detection with PROXY protocol

Source: `4.3.3`.

MQTT, Web MQTT, and Web STOMP now detect the peer host correctly when PROXY protocol is enabled. [#16933](https://github.com/rabbitmq/rabbitmq-server/pull/16933)

### MQTT 5.0 property validation

Source: `4.3.5-update-2`.

RabbitMQ rejects MQTT 5.0 properties that are invalid for their packet type. It also rejects `Receive Maximum` set to `0`. [#17039](https://github.com/rabbitmq/rabbitmq-server/pull/17039) [#17035](https://github.com/rabbitmq/rabbitmq-server/pull/17035)

### STOMP and Web STOMP frame size enforcement

Source: `4.3.5-update-2`.

STOMP enforces its frame size limit earlier in connection setup. After authentication, Web STOMP checks the accumulated frame size against `max_frame_size`. [#17116](https://github.com/rabbitmq/rabbitmq-server/pull/17116) [#17065](https://github.com/rabbitmq/rabbitmq-server/pull/17065)

### MQTT retained message store limits

Source: `2026-09-rabbitmq-rabbitmq-server-release-notes`.

Each virtual host's MQTT retained message store defaults to a maximum of 100,000 messages and 1 GiB in total. Set the limits in `rabbitmq.conf`. [#17189](https://github.com/rabbitmq/rabbitmq-server/pull/17189)

```ini
mqtt.retained_message_store.max_messages = 100000
mqtt.retained_message_store.max_size_bytes = 1073741824
```

### MQTT per-packet limits

Source: `2026-11-rabbitmq-rabbitmq-server-release-notes`.

MQTT defaults to at most 512 topic filters and 512 user properties per packet. Adjust the limits independently in `rabbitmq.conf`. [#18025](https://github.com/rabbitmq/rabbitmq-server/pull/18025)

```ini
mqtt.max_topic_filters_per_packet = 512
mqtt.max_user_properties_per_packet = 512
```

### MQTT and STOMP message expiration

Source: `2026-11-rabbitmq-rabbitmq-server-release-notes`.

RabbitMQ 4.4.1 caps message expiration at 10 years for MQTT and STOMP. [#18141](https://github.com/rabbitmq/rabbitmq-server/pull/18141)

## Erlang client APIs and connection configuration

### AMQP 1.0 queue purge response

Source: `4.0.6`.

From 4.0.6, a purge of a nonexistent queue through the Erlang AMQP 1.0 client returns `404`.

### Concurrent queue declarations in the Erlang AMQP 1.0 client

Source: `4.0.9`.

The Erlang AMQP 1.0 client fixes an exception that could cause concurrent queue declarations to fail.

### Durable declarations in the Erlang AMQP 1.0 client

Source: `4.1.0`.

The Erlang AMQP 1.0 client's declaration API only supports durable entities.

### AMQP 0-9-1 URI parameter validation

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

The Erlang client, Shovel, and Federation reject unsupported values at URI parsing time. `auth_mechanism` accepts `plain`, `amqplain`, `external`, or `crdemo`, and `verify` accepts `verify_peer` or `verify_none`. [#17466](https://github.com/rabbitmq/rabbitmq-server/pull/17466)

### Erlang AMQP 1.0 connection timeout

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

Set `connect_timeout` in milliseconds in the Erlang AMQP 1.0 client's connection configuration to bound the socket connect and TLS handshake. The defaults are `infinity` for TCP and TLS and 5000 ms for WebSockets. [#17549](https://github.com/rabbitmq/rabbitmq-server/pull/17549)

### Erlang AMQP 0-9-1 client TLS files

Source: `2026-11-rabbitmq-rabbitmq-server-release-notes`.

The Erlang AMQP 0-9-1 client shipped with 4.4.1 requires its TLS certificate and key file paths to point to regular files. [#18109](https://github.com/rabbitmq/rabbitmq-server/pull/18109)

### Erlang AMQP 1.0 client frame size

Source: `2026-11-rabbitmq-rabbitmq-server-release-notes`.

The Erlang AMQP 1.0 client shipped with 4.4.1 limits the maximum frame size to 512 bytes through 16 MiB. [#18096](https://github.com/rabbitmq/rabbitmq-server/pull/18096)
