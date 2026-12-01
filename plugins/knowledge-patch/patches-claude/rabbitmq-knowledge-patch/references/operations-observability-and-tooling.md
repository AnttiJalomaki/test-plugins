# Operations, Observability, and Tooling

Batch attributions identify the source of each item; version-specific conditions remain in the guidance.

## Health probes, maintenance, and shutdown

### AMQP listener diagnostics

*Source batch: `4.1.0-update-2`.*

AMQP 1.0 and AMQP 0-9-1 listeners report more specific negotiation errors when a TLS client connects to a plaintext port or an HTTP GET reaches an AMQP port.

### Certificate expiration checks

*Source batch: `4.0.6-update-2`.*

The `rabbitmq-diagnostics` certificate expiration check evaluates every certificate it discovers.

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

`rabbitmq-diagnostics check_certificate_expiration` and the HTTP health check handle certificates using RFC 5280 `UTCTime` and unreadable certificate files consistently. This removes the HTTP `500` response for those cases. [#17345](https://github.com/rabbitmq/rabbitmq-server/pull/17345)

### Client readiness health check

*Source batch: `4.1.1`.*

`GET /api/health/checks/ready-to-serve-clients` returns HTTP 200 when the node has booted, is within its connection limit, and is out of maintenance mode.

### HTTP health checks for quorum queues without a leader

*Source batch: `4.1.0`.*

Under `/api/health/checks/quorum-queues-without-elected-leaders/`, use `all-vhosts/` or `vhost/{vhost}` to check all quorum queues in scope. Use `all-vhosts/pattern/{pattern}` or `vhost/{vhost}/pattern/{pattern}` to filter by queue name, with each path value percent-encoded.

```http
GET /api/health/checks/quorum-queues-without-elected-leaders/vhost/%2F/pattern/%5Eorders
```

### Maintenance mode across restarts

*Source batch: `4.1-guides`.*

A node put into maintenance mode with `rabbitmq-upgrade drain` is excluded from new primary replica placement across all queue types and returns to service automatically when restarted. Use `rabbitmq-upgrade revive` to return it to service if you cancel the restart, and check its maintenance state with `rabbitmqctl cluster_status` or `rabbitmqctl status`.

### Message size diagnostics

*Source batch: `4.2.0`.*

Run `rabbitmq-diagnostics message_size_stats` to estimate the size distribution of messages flowing through the cluster. [#14560](https://github.com/rabbitmq/rabbitmq-server/pull/14560)

### Metadata store readiness checks

*Source batch: `4.0.6`.*

In 4.0.6, use `rabbitmq-diagnostics check_if_metadata_store_is_initialized` or `GET /api/health/checks/metadata-store/initialized` to check initialization. To also require data, use `rabbitmq-diagnostics check_if_metadata_store_is_initialized_with_data` or `GET /api/health/checks/metadata-store/initialized/with-data`.

### Multiple protocols in a listener health check

*Source batch: `4.1.1`.*

Pass a comma-separated list such as `amqp,mqtt` to check multiple protocols in one protocol listener health check.

### Node connection limit health check

*Source batch: `4.1.1`.*

`GET /api/health/checks/below-node-connection-limit` returns HTTP 200 when the target node has fewer AMQP and AMQPS connections than the configured maximum.

### Quorum checks before shutdown

*Source batch: `4.1-guides`.*

Run `rabbitmq-diagnostics check_if_node_is_quorum_critical` against the node you plan to stop. It exits nonzero and lists any quorum queues, streams, or internal components that would lose quorum if the node stopped.

For automated shutdowns, `rabbitmq-upgrade await_online_quorum_plus_one` waits until enough nodes are online to preserve quorum. The Kubernetes Cluster Operator already runs this command in its `preStop` hook.

### Quorum queue leader health check

*Source batch: `4.0.6`.*

From 4.0.8, `rabbitmq-diagnostics check_for_quorum_queues_without_an_elected_leader` checks matching quorum queues for an elected leader. Scope the check with a virtual host and a queue-name regex, or use `--across-all-vhosts` to check every virtual host.

```sh
rabbitmq-diagnostics check_for_quorum_queues_without_an_elected_leader --vhost vh-1 '^naming-pattern'
```

### Status commands in maintenance mode

*Source batch: `4.2.5`.*

`rabbitmq-diagnostics status` and `rabbitmqctl status` now work against a node in maintenance mode, when the memory monitor is stopped. [#15680](https://github.com/rabbitmq/rabbitmq-server/pull/15680)

### Target cluster size check

*Source batch: `4.2.4`.*

Run `rabbitmq-upgrade has_reached_target_cluster_size` to check whether the cluster has reached the target size configured in `rabbitmq.conf`, for example before advancing an automated rolling upgrade. [#15404](https://github.com/rabbitmq/rabbitmq-server/pull/15404)

### TCP health probes for Stream listeners

*Source batch: `4.0.8`.*

A TCP-only load balancer probe can connect to a Stream listener and disconnect before completing the Stream protocol handshake without generating an exception in the broker log.

## Management HTTP API and UI

### AMQP 1.0 connection diagnostics in the management UI

*Source batch: `4.1.0`.*

Use a connection's detail page to inspect link names and source and target addresses, session and link flow control, and unconfirmed and unacknowledged message counts. The page highlights busy incoming links.

### Channels with management statistics disabled

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

The management UI channel list and individual channel pages show basic channel information when management statistics are disabled. [#17198](https://github.com/rabbitmq/rabbitmq-server/pull/17198)

### Classic queue policies in the management UI

*Source batch: `4.2.2`.*

Use the management UI policy form to declare a policy scoped to classic queues. The form now submits the valid `classic_queues` scope. [#15054](https://github.com/rabbitmq/rabbitmq-server/pull/15054)

### Clustering listener TLS status

*Source batch: `4.2.4`.*

The management plugin now correctly reports whether TLS is enabled on the clustering listener. [#15399](https://github.com/rabbitmq/rabbitmq-server/pull/15399)

### Connection information with statistics disabled

*Source batch: `4.3.0`.*

The management HTTP API reports static connection details such as peer address, TLS details, and authentication mechanism even when statistics collection is disabled. [#16009](https://github.com/rabbitmq/rabbitmq-server/pull/16009)

### Consumer counts in the management UI

*Source batch: `4.0.7`.*

Enable the consumer count column on the **Channels** tab to see how many consumers each channel has.

### Delayed messages in the queue list

*Source batch: `4.3.2`.*

The management UI's queue list can display a **Delayed** message count column, for example for quorum queues with a delayed retry policy. [#16639](https://github.com/rabbitmq/rabbitmq-server/pull/16639)

### Empty channel details in the HTTP API

*Source batch: `4.0.6`.*

From 4.0.6, the management API serializes empty `channel_details` as `{}`, so clients can decode the field as an object when it is empty.

### Feature flag controls in the management UI

*Source batch: `4.1.0`.*

The management UI enables flags asynchronously and indicates whether a flag has a migration function. Enabling an experimental flag requires explicit confirmation in the UI.

### HTTP API aggregation pool size

*Source batch: `4.0.6`.*

From 4.0.8, `management.delegate_count` in `rabbitmq.conf` controls the worker pool that aggregates data for management HTTP API responses. The default is `5`. For example, set `management.delegate_count = 10` on a node with more CPU cores.

### HTTP polling consumer limits

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

A single `POST /api/queues/{vhost}/{name}/get` request can return up to 1000 messages and 64 MiB of payload by default. Change either limit in `rabbitmq.conf`. [#17953](https://github.com/rabbitmq/rabbitmq-server/pull/17953)

```ini
management.polling_consumer.max_messages = 1000
management.polling_consumer.max_payload_bytes = 67108864
```

### HTTP publishing during resource alarms

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

The management HTTP API refuses publishes while a resource alarm is active. [#18057](https://github.com/rabbitmq/rabbitmq-server/pull/18057)

### HTTP status for invalid ranges or timeouts

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

Invalid range parameters or an invalid timeout header now produce `400 Bad Request` on the affected endpoints, as applicable. These are `GET /api/nodes/{node}`, `GET /api/healthchecks/node[/{node}]`, `GET /api/federation-links`, `GET /api/health/checks/alarms`, and `GET /api/health/checks/local-alarms`. [#17245](https://github.com/rabbitmq/rabbitmq-server/pull/17245) [#17247](https://github.com/rabbitmq/rabbitmq-server/pull/17247)

### Management API connection listing with STOMP

*Source batch: `4.2.7`.*

`GET /api/connections` can list connections when STOMP clients are connected. Earlier releases could return HTTP 500 in this case. [#16435](https://github.com/rabbitmq/rabbitmq-server/pull/16435)

### Management API HTTP 500 response bodies

*Source batch: `4.3.2`.*

The management HTTP API now omits internal error details from HTTP 500 response bodies. [#16544](https://github.com/rabbitmq/rabbitmq-server/pull/16544)

### Management API node validation for Federation and Tracing

*Source batch: `4.3.5-update-2`.*

The Federation and Tracing endpoints that accept a node name now validate that the target belongs to the cluster. [#17106](https://github.com/rabbitmq/rabbitmq-server/pull/17106) [#17118](https://github.com/rabbitmq/rabbitmq-server/pull/17118)

### Management API publisher confirm timeout

*Source batch: `4.2.9`.*

The HTTP API message publishing endpoint now limits how long it waits for publisher confirms. [#16911](https://github.com/rabbitmq/rabbitmq-server/pull/16911)

### Management API regex match limits

*Source batch: `4.2.6`.*

Management API name filters using `?name=...&use_regex=true` now enforce regular expression match limits. [#16074](https://github.com/rabbitmq/rabbitmq-server/pull/16074)

### Management HTTP API JSON content type

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

Send `Content-Type: application/json` when calling a management HTTP API endpoint that accepts a JSON request body. The header is required in 4.3.8 and 4.4.1. [#18196](https://github.com/rabbitmq/rabbitmq-server/pull/18196)

### Management HTTP API page size limit

*Source batch: `4.0.6-update-2`.*

Paginated management HTTP API requests support a maximum of 500 items per page. Fetch additional pages for larger result sets.

### Management HTTP API request validation

*Source batch: `4.2.5`.*

Several management API endpoints now reject unknown request fields or ignore node names outside the cluster. Send only fields accepted by the endpoint and use current cluster member names. [#15622](https://github.com/rabbitmq/rabbitmq-server/pull/15622) [#15623](https://github.com/rabbitmq/rabbitmq-server/pull/15623) [#15625](https://github.com/rabbitmq/rabbitmq-server/pull/15625) [#15627](https://github.com/rabbitmq/rabbitmq-server/pull/15627)

### Management HTTP response headers

*Source batch: `4.2.8`.*

Several management HTTP response header names are now consistently lowercase. The management API also adds `content-type` to some responses. [#16544](https://github.com/rabbitmq/rabbitmq-server/pull/16544)

### Management UI preference cookie expiry

*Source batch: `4.3.0-update-2`.*

The configured management session timeout now controls when the management UI's preference cookie expires. [#15814](https://github.com/rabbitmq/rabbitmq-server/pull/15814)

### Management UI sessions after password changes

*Source batch: `4.3.0-update-2`.*

The management UI automatically refreshes the current session when users change their own password. [#15730](https://github.com/rabbitmq/rabbitmq-server/pull/15730)

### MQTT QoS 0 queue members in the management API

*Source batch: `4.3.0`.*

Management API responses for MQTT QoS 0 queues now report member information. [#15656](https://github.com/rabbitmq/rabbitmq-server/pull/15656)

### Oldest stream message timestamp

*Source batch: `4.3.2`.*

A stream's page in the management UI now displays the timestamp of its oldest message. [#15412](https://github.com/rabbitmq/rabbitmq-server/pull/15412)

### Optional argument types in the management UI

*Source batch: `2026-09-rabbitmq-rabbitmq-server-release-notes`.*

Optional `x-*` argument values retain their types in the management UI, including numeric and Boolean values. [#17177](https://github.com/rabbitmq/rabbitmq-server/pull/17177)

### Queue details with management statistics disabled

*Source batch: `4.2.5`.*

Queue responses in the management HTTP API now include `policy`, `operator_policy`, `effective_policy_definition`, and `delivery_limit` even when management statistics collection is disabled in `rabbitmq.conf`. [#15651](https://github.com/rabbitmq/rabbitmq-server/pull/15651)

### Queue policy definition JSON type

*Source batch: `4.3.0`.*

Management API clients receive `"effective_policy_definition": {}` when no policy applies to a queue. [#16017](https://github.com/rabbitmq/rabbitmq-server/pull/16017)

### Quorum queue diagnostics in the management UI

*Source batch: `4.3.0`.*

The management UI shows delayed retry configuration and status, along with consumer timeout state. [#13885](https://github.com/rabbitmq/rabbitmq-server/pull/13885)

### Stream policy arguments in the management UI

*Source batch: `4.2.4`.*

The policy declaration form on the management UI's **Policies** page now displays stream arguments. [#15335](https://github.com/rabbitmq/rabbitmq-server/pull/15335)

### Super stream declaration in the management UI

*Source batch: `4.1.1`.*

Use the super stream declaration page in the management UI to create a partitioned stream.

### User queue list endpoint

*Source batch: `4.3.0`.*

Use `GET /api/users/{user}/queues` to list queues for a user, for example `GET /api/users/alice/queues`. [#15074](https://github.com/rabbitmq/rabbitmq-server/pull/15074)

### UTF-8 resource names in the HTTP API

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

The management HTTP API returns `400 Bad Request` for invalid UTF-8 in queue, stream, or exchange names. [#18234](https://github.com/rabbitmq/rabbitmq-server/pull/18234) [#18215](https://github.com/rabbitmq/rabbitmq-server/pull/18215)

### UTF-8 trace files in the management UI

*Source batch: `4.1.7`.*

Trace files served through the management UI now declare UTF-8, so browsers can decode non-ASCII text correctly. [#14972](https://github.com/rabbitmq/rabbitmq-server/pull/14972)

### Version information in the management API

*Source batch: `4.2.4`.*

`GET /api/overview` and `GET /api/nodes` now report the cryptographic library version. `GET /api/nodes` also reports the RabbitMQ and Erlang/OTP versions for each node. [#15468](https://github.com/rabbitmq/rabbitmq-server/pull/15468) [#15454](https://github.com/rabbitmq/rabbitmq-server/pull/15454)

## Definitions import and export

### Binding destination types in definitions imports

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

RabbitMQ 4.3.7 rejects a definitions import if a binding has an unrecognized `destination_type`. [#17587](https://github.com/rabbitmq/rabbitmq-server/pull/17587)

### Conditional definitions exports

*Source batch: `4.3.5-update-2`.*

To revalidate an export, send the `ETag` from `GET /api/definitions` back in `If-None-Match` on the next request. The tag tracks the metadata store's Raft index and can change when metadata is written. [#16724](https://github.com/rabbitmq/rabbitmq-server/issues/16724) [#17121](https://github.com/rabbitmq/rabbitmq-server/pull/17121)

### Definitions upload and download restrictions

*Source batch: `4.3.2`.*

Management definitions import enforces a size limit on multipart request bodies. Definitions export restricts download filenames to a safe character set. [#16544](https://github.com/rabbitmq/rabbitmq-server/pull/16544)

### Definitions upload filenames

*Source batch: `4.3.3`.*

When the filename check is enabled, definitions files uploaded through the management UI must have a `.json` extension. [#16946](https://github.com/rabbitmq/rabbitmq-server/pull/16946)

*Source batch: `4.3.5-update-2`.*

The `management.definitions.require_json_extension` setting defaults to `false`. Set `management.definitions.require_json_extension = true` in `rabbitmq.conf` to require a `.json` filename on HTTP API uploads, which are always validated as JSON. [#16946](https://github.com/rabbitmq/rabbitmq-server/pull/16946)

### Exporting policies and operator policies

*Source batch: `4.2.0-update-2`.*

`rabbitmqctl export_definitions` now correctly serializes policies and operator policies in the exported definitions. [#14800](https://github.com/rabbitmq/rabbitmq-server/pull/14800)

### Importing definitions from standard input

*Source batch: `4.0.6-update-2`.*

In 4.0.6, `rabbitmqctl import_definitions` no longer hangs when definitions are supplied on standard input, so scripts can pipe definitions into the command.

### Importing topic exchange permissions

*Source batch: `4.1.4`.*

Definition files that include topic exchange permissions can now be imported successfully, so those permissions can be restored from an export. [#14409](https://github.com/rabbitmq/rabbitmq-server/pull/14409)

### Queue bindings in definitions

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

RabbitMQ 4.3.8 and 4.4.1 omit bindings to exclusive queues and queues deleted during export. On import, they skip bindings to `amq.*` queues with a warning and skip bindings to missing server-named queues. [#17838](https://github.com/rabbitmq/rabbitmq-server/pull/17838) [#17841](https://github.com/rabbitmq/rabbitmq-server/pull/17841)

### Streamed definitions exports

*Source batch: `4.2.9`.*

The management HTTP API now streams the response body when exporting definitions. [#16734](https://github.com/rabbitmq/rabbitmq-server/pull/16734)

### UTF-8 BOM in definitions files

*Source batch: `4.2.5`.*

Definition import strips a leading UTF-8 byte order mark (BOM). You can import JSON definitions saved with a BOM without preprocessing the file. [#15550](https://github.com/rabbitmq/rabbitmq-server/pull/15550)

## Metrics, dashboards, logs, tracing, and events

### AMQP 1.0 event exchange format

*Source batch: `4.1.0`.*

Configure `rabbitmq_event_exchange` to publish AMQP 1.0 messages to `amq.rabbitmq.event` so AMQP 1.0 consumers can receive structured event properties such as queue arguments and client-provided connection properties as lists or maps.

### Authentication event log category

*Source batch: `4.3.5-update-2`.*

Authentication events use the `user` log category. Successful logins appear at `info` and failed attempts at `warning`. [#16907](https://github.com/rabbitmq/rabbitmq-server/pull/16907)

### Available file descriptors in Grafana

*Source batch: `4.2.5`.*

The **Overview** dashboard replaces **TCP sockets available** with **File descriptors available**, using `rabbitmq_process_max_fds` and `rabbitmq_process_open_fds`. [#15618](https://github.com/rabbitmq/rabbitmq-server/pull/15618)

### Concurrent tracing across virtual hosts

*Source batch: `4.2.9`.*

Enabling Firehose tracing concurrently on multiple virtual hosts now preserves each virtual host's tracing state change. [#16763](https://github.com/rabbitmq/rabbitmq-server/pull/16763)

### Erlang cookie hash in startup logs

*Source batch: `4.3.0-update-2`.*

The startup banner omits the Erlang cookie hash in 4.3. Update log checks that expect it there. [#16087](https://github.com/rabbitmq/rabbitmq-server/pull/16087)

### Grafana 11.3.x dashboards

*Source batch: `4.1.0-update-2`.*

The RabbitMQ Grafana dashboards are compatible with Grafana 11.3.x.

### Hourly log file rotation

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

Hourly file rotation works in 4.3.8 and 4.4.1. For example, set `log.file.rotation.date = $H30` in `rabbitmq.conf` to rotate hourly. [#18263](https://github.com/rabbitmq/rabbitmq-server/pull/18263)

### Log exchange declaration at boot

*Source batch: `4.2.4`.*

RabbitMQ declares `amq.rabbitmq.log` at every node boot. This prevents a deadlock that could occur when enabling feature flags while logging to the exchange. [#15320](https://github.com/rabbitmq/rabbitmq-server/pull/15320)

### Metrics for queues defined before 3.8.0

*Source batch: `4.1.3`.*

Queues originally defined before 3.8.0 can emit metrics without hitting the exception that affected those queues in earlier releases. [#14214](https://github.com/rabbitmq/rabbitmq-server/pull/14214)

### Per-object Raft metrics with Khepri and quorum queues

*Source batch: `4.2.5`.*

When Khepri and quorum queues are both in use, `/metrics/per-object` now emits a single `HELP` and `TYPE` line per Raft metric, so Prometheus can parse the scrape. [#15610](https://github.com/rabbitmq/rabbitmq-server/pull/15610)

### Policy change errors in broker logs

*Source batch: `4.2.5`.*

The broker now logs exceptions from policy change callbacks, including those used by federation. Check the broker log when troubleshooting a policy change. [#15525](https://github.com/rabbitmq/rabbitmq-server/pull/15525)

### Prometheus labels for overlapping metrics

*Source batch: `4.0.6`.*

In 4.0.7, new labels distinguish metrics with the same name scraped from the aggregated and per-object endpoints.

### Prometheus message-size histogram

*Source batch: `4.1.0`.*

RabbitMQ exposes a histogram of published message sizes with separate series for AMQP 1.0, AMQP 0-9-1, MQTT 5.0, MQTT 3.1.1, and MQTT 3.1.

### Prometheus queue identity

*Source batch: `4.1.0`.*

The `queue_identity_info` metric labels identify the queue type and whether the scraped node hosts the leader or a follower.

### Prometheus Ra metrics

*Source batch: `4.2.0`.*

Across Ra endpoints, update the `rabbitmq_raft_` or `rabbitmq_detailed_raft_` metric suffixes `log_snapshot_index` to `snapshot_index`, `log_last_applied_index` to `last_applied`, `log_commit_index` to `commit_index`, and `log_last_written_index` to `last_written_index`. [Ra metric changes](https://github.com/rabbitmq/rabbitmq-server/blob/main/release-notes/4.2.0.md#ra-metric-changes)

- `/metrics` removes `rabbitmq_raft_term_total` and `rabbitmq_raft_entry_commit_latency_seconds`. For Khepri and the Stream Coordinator, use `rabbitmq_raft_num_segments` and `rabbitmq_raft_commit_latency_seconds`. The corresponding maxima across quorum queues are `rabbitmq_raft_max_num_segments` and `rabbitmq_raft_max_commit_latency_seconds`.
- `/metrics/per-object` and `/metrics/detailed?family=ra_metrics` rename the `term_total` suffix to `term` and add `num_segments` for individual quorum queues and internal Ra components. Scrape these endpoints to identify individual queues behind high aggregate values.

### Prometheus Shovel status during startup

*Source batch: `4.1.5`.*

The Shovel Prometheus plugin handles the transient starting state when collecting status, preventing that state from raising an exception during a scrape. [#14481](https://github.com/rabbitmq/rabbitmq-server/pull/14481)

### Queue name filtering for detailed metrics

*Source batch: `4.3.0`.*

Prometheus scrapes of `/metrics/detailed` can filter queue metrics by queue name. [#15689](https://github.com/rabbitmq/rabbitmq-server/pull/15689)

### Queue replica crash logging

*Source batch: `4.2.0`.*

Use `log.summarize_process_state` and `log.error_logger_format_depth` in `rabbitmq.conf` to limit the replica state included in crash logs and reduce memory spikes during abnormal queue replica termination. [#14523](https://github.com/rabbitmq/rabbitmq-server/pull/14523)

### Quorum queue Grafana dashboard

*Source batch: `4.2.0-update-2`.*

Use a RabbitMQ 4.2-compatible revision of Grafana dashboard 11340, `RabbitMQ-Quorum-Queues-Raft`, to match the metrics exposed by 4.2. [Grafana dashboard](https://grafana.com/grafana/dashboards/11340-rabbitmq-quorum-queues-raft/)

### Quorum queue metrics and snapshots after upgrades

*Source batch: `4.3.4`.*

Quorum queues continue emitting metrics and taking snapshots after node restarts in clusters upgraded from `3.13.x` through `4.2.x` to `4.3.x`. [#16974](https://github.com/rabbitmq/rabbitmq-server/issues/16974) [#16990](https://github.com/rabbitmq/rabbitmq-server/pull/16990)

### Runtime parameter values in event exchange messages

*Source batch: `2026-11-rabbitmq-rabbitmq-server-release-notes`.*

Event exchange messages omit runtime parameter values by default. Set `event_exchange.runtime_parameters.include_value = true` in `rabbitmq.conf` if event consumers need those values. [#18148](https://github.com/rabbitmq/rabbitmq-server/pull/18148)

### Shovel message count

*Source batch: `4.1.0`.*

The Shovel plugin exposes a metric for the number of messages it forwards.

### UTF-8 encoding for traced messages

*Source batch: `4.2.4`.*

The Tracing plugin encodes traced messages as UTF-8. [#15439](https://github.com/rabbitmq/rabbitmq-server/pull/15439)

## CLI tools, diagnostics output, and distribution assets

### Cluster nodes in JSON diagnostics status

*Source batch: `4.1.5`.*

`rabbitmq-diagnostics status --formatter json` now formats cluster node information correctly in its JSON output. [#14509](https://github.com/rabbitmq/rabbitmq-server/issues/14509)

### Complete distribution source archive

*Source batch: `4.0.6-update-2`.*

Use the `rabbitmq-server-4.0.6.tar.xz` release asset to get the source code for the complete 4.0.6 distribution.

### JSON output for environment diagnostics

*Source batch: `4.1.2`.*

`rabbitmq-diagnostics environment --formatter=json` now correctly formats the environment output for scripts that consume it as JSON.

### Plugin commands targeting remote nodes

*Source batch: `4.2.9`.*

`rabbitmq-plugins list` now reports an unreachable target node. Plugin commands use the remote node's file paths, validate the target in offline mode, and report enabled status more accurately in `rabbitmq-plugins is_enabled`. [#16791](https://github.com/rabbitmq/rabbitmq-server/pull/16791) [#16842](https://github.com/rabbitmq/rabbitmq-server/pull/16842)

### Plugin commands with missing installations

*Source batch: `4.2.9`.*

`rabbitmq-plugins` commands now tolerate enabled plugins whose files are missing. [#16896](https://github.com/rabbitmq/rabbitmq-server/pull/16896)

### Quorum queue status without member metrics

*Source batch: `4.2.2`.*

`rabbitmq-queues quorum_status` can now report status when a queue member dies before recording any metrics. [#15003](https://github.com/rabbitmq/rabbitmq-server/pull/15003)

### rabbitmqadmin v2 configuration

*Source batch: `4.1.0`.*

Use TOML for the `rabbitmqadmin` v2 configuration file. Convert any INI configuration when migrating from v1.

### Running nodes in JSON cluster status

*Source batch: `4.1.4`.*

`rabbitmqctl cluster_status --formatter=json` now encodes `running_nodes` once. Scripts that worked around the double conversion can read the field directly from the parsed JSON. [#14382](https://github.com/rabbitmq/rabbitmq-server/pull/14382)

### Standalone rabbitmqadmin v2

*Source batch: `4.0.6`.*

Starting with RabbitMQ 4.0.8, install the generally available `rabbitmqadmin` 2.0.0 as a standalone binary.

### Status command output

*Source batch: `4.1.3`.*

`rabbitmq-diagnostics status` no longer emits a stray debug line, so scripts that read its output can drop any workaround for that line. [#14266](https://github.com/rabbitmq/rabbitmq-server/pull/14266)
