# Clustering, configuration, and operations

## Metadata readiness, boot, and node replacement

### Khepri cluster formation timeout

Source: `4.0.6`.

RabbitMQ 4.0.6 gives Khepri five minutes by default to form a cluster, matching Mnesia.

### Rejoining a Mnesia cluster after resetting a node

Source: `4.0.6`.

From 4.0.8, a reset Mnesia node that previously belonged to a cluster tries to leave the cluster and then retries joining it. Khepri already handled this case.

### Khepri startup with bound exclusive queues

Source: `4.0.7`.

RabbitMQ 4.0.7 fixes a startup failure on Khepri nodes whose metadata store contains an exclusive queue with at least one binding.

### Grow-then-shrink node replacement

Source: `4.1-guides`.

Reserve grow-then-shrink for replacing a single node when the versions can coexist. Add the replacement, place a replica of every quorum queue and stream on it, wait for replica synchronization to finish, then remove the old node with `rabbitmqctl forget_cluster_node`.

### Quorum checks before shutdown

Source: `4.1-guides`.

Run `rabbitmq-diagnostics check_if_node_is_quorum_critical` against the node you plan to stop. It exits nonzero and lists any quorum queues, streams, or internal components that would lose quorum if the node stopped.

For automated shutdowns, `rabbitmq-upgrade await_online_quorum_plus_one` waits until enough nodes are online to preserve quorum. The Kubernetes Cluster Operator already runs this command in its `preStop` hook.

### Maintenance mode across restarts

Source: `4.1-guides`.

A node put into maintenance mode with `rabbitmq-upgrade drain` is excluded from new primary replica placement across all queue types and returns to service automatically when restarted. Use `rabbitmq-upgrade revive` to return it to service if you cancel the restart, and check its maintenance state with `rabbitmqctl cluster_status` or `rabbitmqctl status`.

### Startup safeguard for possible node resets

Source: `4.1.2`.

An opt-in setting makes a node refuse to boot when RabbitMQ finds evidence that the node may have been reset. [RabbitMQ pull request #14125](https://github.com/rabbitmq/rabbitmq-server/pull/14125)

### Replica removal when forgetting a node

Source: `4.3.0`.

`rabbitmqctl forget_cluster_node` now removes the departing node's quorum queue and stream replicas before removing it from the metadata store cluster. [#15729](https://github.com/rabbitmq/rabbitmq-server/pull/15729)

### Node startup with incomplete quorum queue metadata

Source: `4.3.3`.

Nodes can start when a stored quorum queue record has its decorators set to `undefined`. This metadata condition previously caused startup to fail with `bad_generator`. [#16843](https://github.com/rabbitmq/rabbitmq-server/issues/16843) [#16844](https://github.com/rabbitmq/rabbitmq-server/pull/16844)

### Cluster operations during node boot

Source: `2026-11-rabbitmq-rabbitmq-server-release-notes`.

CLI tools and peer discovery refuse to remove a cluster member while it is booting. In 4.4.1, `rabbitmqctl reset`, `rabbitmqctl join_cluster`, and similar commands also check the node's boot state. [#18232](https://github.com/rabbitmq/rabbitmq-server/pull/18232) [#18081](https://github.com/rabbitmq/rabbitmq-server/pull/18081)

## Peer discovery

### Consul peer discovery without service registration

Source: `4.0.6`.

From 4.0.6, the Consul backend can discover peers while another tool manages service registration. Disable registration in `rabbitmq.conf`.

```ini
cluster_formation.registration.enabled = false
```

### Infinite peer discovery retries

Source: `4.0.6`.

In 4.0.8, set the peer discovery retry limit to `infinity` in `rabbitmq.conf` to retry without a limit.

```ini
cluster_formation.discovery_retry_limit = infinity
```

### Kubernetes peer discovery

Source: `4.1.0`.

On initial cluster formation, the Kubernetes peer discovery plugin uses the pod with ordinal `0` as the seed. Discovery no longer queries the Kubernetes API.

### AWS peer discovery response ordering

Source: `4.2.0-update-2`.

The AWS peer discovery plugin handles EC2 responses with reordered entries in `networkInterfaceSet` or `privateIpAddressesSet`, preventing the ordering from disrupting cluster formation. [#14557](https://github.com/rabbitmq/rabbitmq-server/pull/14557)

### IPv6-only AWS peer discovery

Source: `4.2.2`.

The AWS peer discovery plugin uses IPv6 discovery endpoints in IPv6-only environments. [#14974](https://github.com/rabbitmq/rabbitmq-server/issues/14974)

### etcd peer discovery credentials

Source: `4.2.3`.

The etcd peer discovery plugin now authenticates with the configured password when connecting to an etcd endpoint that requires credentials. [#15191](https://github.com/rabbitmq/rabbitmq-server/issues/15191)

### EC2 instance state in AWS peer discovery

Source: `4.2.4`.

AWS peer discovery excludes peers on EC2 instances in the `stopping`, `stopped`, `shutting-down`, and `terminated` states. [#15388](https://github.com/rabbitmq/rabbitmq-server/pull/15388)

### AWS peer discovery hostname resolution

Source: `4.2.4`.

The AWS peer discovery plugin accepts multiple hostname resolution paths. Configure them when migrating between hostname schemes. [#14705](https://github.com/rabbitmq/rabbitmq-server/pull/14705)

### AWS signing for requests without a body

Source: `4.3.3`.

The AWS peer discovery plugin now signs requests without a body correctly using SigV4, fixing `SignatureDoesNotMatch` errors for requests such as S3 `GET`. [#16759](https://github.com/rabbitmq/rabbitmq-server/pull/16759)

### Consul peer discovery on HTTP 404

Source: `2026-09-rabbitmq-rabbitmq-server-release-notes`.

If the Consul API returns `404`, the node retries peer discovery during boot. [#17215](https://github.com/rabbitmq/rabbitmq-server/pull/17215)

## Listeners, buffers, and resource limits

### AMQP TCP buffer auto-tuning

Source: `4.1-guides`.

The AMQP 0-9-1 and 1.0 listeners auto-tune their user-space TCP buffers and ignore `tcp_listen_options.buffer`. The `recbuf` and `sndbuf` options configure kernel socket buffers.

### Open-file soft limit

Source: `4.1.4`.

On Linux, macOS, and BSD, set `RABBITMQ_MAX_OPEN_FILES` for the `rabbitmq-server` startup script to raise its soft open-file limit within the operating system's hard limit. [Release notes](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.1.4)

```sh
RABBITMQ_MAX_OPEN_FILES=65536 rabbitmq-server
```

### AMQP channel and connection limits

Source: `4.3.1`.

Use `max_channels` and `max_connections` in `rabbitmq.conf`. The old names `channel_max` and `connection_max` remain aliases, and the per-node connection cap now includes AMQP 1.0 alongside AMQP 0-9-1. [#16347](https://github.com/rabbitmq/rabbitmq-server/pull/16347) [#16300](https://github.com/rabbitmq/rabbitmq-server/pull/16300)

```ini
max_channels = 512
max_connections = 2000
```

### Stream and MQTT connection limits

Source: `4.3.1`.

Set `stream.max_connections` and `mqtt.max_connections` in `rabbitmq.conf` to cap concurrent client connections for each protocol. [#16341](https://github.com/rabbitmq/rabbitmq-server/pull/16341) [#16367](https://github.com/rabbitmq/rabbitmq-server/pull/16367)

```ini
stream.max_connections = 500
mqtt.max_connections = 1000
```

### Management and Prometheus listener connection limits

Source: `4.3.1`.

Use the `.tcp.max_connections` and `.ssl.max_connections` settings in `rabbitmq.conf` to cap concurrent HTTP and HTTPS connections separately for the management API and Prometheus endpoints. [#16407](https://github.com/rabbitmq/rabbitmq-server/pull/16407)

```ini
management.tcp.max_connections = 100
management.ssl.max_connections = 100
prometheus.tcp.max_connections = 20
prometheus.ssl.max_connections = 20
```

### Shovel and Federation channels count toward the node limit

Source: `4.3.2`.

The per-node `channel_max_per_node` limit now includes channels opened over direct Erlang client connections by Shovel and Federation. [#16616](https://github.com/rabbitmq/rabbitmq-server/pull/16616) [#16618](https://github.com/rabbitmq/rabbitmq-server/pull/16618)

### MQTT TCP listener options

Source: `4.3.2`.

The MQTT plugin now applies `mqtt.tcp_listen_options.*` settings from `rabbitmq.conf`. Existing settings in this namespace can take effect after upgrading. [#16529](https://github.com/rabbitmq/rabbitmq-server/pull/16529)

### Client listener startup delay

Source: `2026-09-rabbitmq-rabbitmq-server-release-notes`.

To delay opening client connection listeners by 10 seconds during node boot, set `listeners.startup_delay = 10` in `rabbitmq.conf`. [#17289](https://github.com/rabbitmq/rabbitmq-server/pull/17289)

### AMQP listeners on Unix domain sockets

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

Use the `listeners.tcp.*` settings in `rabbitmq.conf` to bind an AMQP listener to a Unix domain socket. [#16963](https://github.com/rabbitmq/rabbitmq-server/pull/16963)

```ini
listeners.tcp.1 = unix:/var/run/rabbitmq/rabbitmq.sock:0
```

### Multiple HTTP listeners

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

RabbitMQ 4.4.0 supports multiple listeners for the management HTTP API and all HTTP-based protocols, including Web MQTT and Web STOMP. [#17365](https://github.com/rabbitmq/rabbitmq-server/pull/17365)

### STOMP connection limit

Source: `2026-10-rabbitmq-rabbitmq-server-release-notes`.

Set `stomp.max_connections = 500` in `rabbitmq.conf` to cap concurrent STOMP client connections at 500. [#16368](https://github.com/rabbitmq/rabbitmq-server/pull/16368)

### Management TLS bind address

Source: `2026-11-rabbitmq-rabbitmq-server-release-notes`.

RabbitMQ 4.3.8 fixes a startup failure when `management.ssl.ip` is set for the management plugin's TLS listener. [#18288](https://github.com/rabbitmq/rabbitmq-server/issues/18288) [#18311](https://github.com/rabbitmq/rabbitmq-server/pull/18311)

## Configuration validation and storage settings

### Startup validation for credit flow

Source: `4.1.0`.

If `rabbit.credit_flow_default_credit` specifies an incompatible pair of values in `advanced.config`, the node fails to start.

### Additional `aten` settings

Source: `4.2.5`.

`rabbitmq.conf` now exposes additional `aten` settings alongside the existing poll interval. [#15564](https://github.com/rabbitmq/rabbitmq-server/pull/15564)

### Raft storage configuration

Source: `4.3.0`.

`rabbitmq.conf` now exposes the Khepri snapshot interval and additional quorum queue Raft settings, including the maximum segment size. [#16011](https://github.com/rabbitmq/rabbitmq-server/pull/16011) · [#15962](https://github.com/rabbitmq/rabbitmq-server/pull/15962)

### Tagged values in broker configuration

Source: `4.2.6`.

Additional `rabbitmq.conf` keys now accept tagged values such as `encrypted:...`. [#15808](https://github.com/rabbitmq/rabbitmq-server/pull/15808)

### Policy and global runtime parameter size limits

Source: `2026-11-rabbitmq-rabbitmq-server-release-notes`.

In 4.4.1, policy and global runtime parameter names default to a 1 KiB limit. Policy definitions default to 64 KiB and global parameter values to 128 KiB. Override these limits in `rabbitmq.conf`. [#18221](https://github.com/rabbitmq/rabbitmq-server/pull/18221) [#18261](https://github.com/rabbitmq/rabbitmq-server/pull/18261)

```ini
policies.max_name_length = 1024
policies.max_definition_size = 65536
runtime_parameters.global.max_name_length = 1024
runtime_parameters.global.max_value_size = 131072
```
