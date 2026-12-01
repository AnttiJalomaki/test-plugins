# Upgrades and Deprecations

Batch attributions identify the source of each item; version-specific conditions remain in the guidance.

## Runtime compatibility

### Runtime compatibility

*Source batch: `4.0.6`.*

RabbitMQ 4.0.6 and 4.0.7 support Erlang/OTP through 27.2.x. RabbitMQ 4.0.8 and 4.0.9 support through 27.3.x.

*Source batch: `4.1-guides`.*

RabbitMQ 4.1.0 requires at least Erlang/OTP 26.2 and supports Erlang/OTP 27.x.

*Source batch: `4.2.9`.*

Upgrade to Erlang/OTP 27.0 or later before starting a 4.2.9 node. The broker fails to start on older Erlang/OTP versions. [#16914](https://github.com/rabbitmq/rabbitmq-server/pull/16914)

*Source batch: `4.3.4`.*

RabbitMQ 4.3.x requires Erlang/OTP 27.0 or later. Nodes running an older Erlang/OTP release fail to start. [Release notes](https://github.com/rabbitmq/rabbitmq-server/blob/main/release-notes/4.3.4.md#minimum-supported-erlang-version)

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

RabbitMQ 4.4.0 fully supports Erlang/OTP 28 and 29 on new clusters and during rolling upgrades. On those Erlang releases, CLI commands suppress terminal echo for interactive secret input where possible. [4.4.0 release notes](https://github.com/rabbitmq/rabbitmq-server/releases/tag/v4.4.0) [#17585](https://github.com/rabbitmq/rabbitmq-server/pull/17585)

## Upgrade paths, metadata migration, and feature flags

### Blue-green migration tooling

*Source batch: `4.2.0`.*

`rabbitmqadmin` v2 adds commands to automate parts of a blue-green migration from 3.13.x to 4.2.x, including migrations away from classic mirrored queues. [Migration guide](https://www.rabbitmq.com/blog/2025/07/29/latest-benefits-of-rmq-and-migrating-to-qq-along-the-way)

### Direct upgrades to 4.1

*Source batch: `4.1-guides`.*

The direct upgrade paths to 4.1.x are from 4.0.x and from 3.13.x on Mnesia, with all stable feature flags enabled before upgrading. Use a blue-green migration to a fresh cluster for 3.13.x with experimental Khepri enabled or for a direct migration from 3.12.x.

### Direct upgrades to 4.2

*Source batch: `4.2-guides`.*

With all stable feature flags enabled, upgrade directly to 4.2.x from 4.1.x, 4.0.x, or 3.13.x running Mnesia. A 3.13.x deployment with experimental Khepri enabled requires a blue-green migration to a fresh cluster. [Upgrade paths](https://www.rabbitmq.com/docs/4.2/upgrade#rabbitmq-version-upgradability)

### Feature flag activation with exchange-to-exchange bindings

*Source batch: `4.3.3`.*

RabbitMQ fixes a failure when enabling `tie_binding_to_dest_with_keep_while_cond` in clusters with certain exchange-to-exchange bindings. [#16824](https://github.com/rabbitmq/rabbitmq-server/pull/16824)

### Grow-then-shrink node replacement

*Source batch: `4.1-guides`.*

Reserve grow-then-shrink for replacing a single node when the versions can coexist. Add the replacement, place a replica of every quorum queue and stream on it, wait for replica synchronization to finish, then remove the old node with `rabbitmqctl forget_cluster_node`.

### Khepri metadata store default

*Source batch: `4.2-guides`.*

Fresh 4.2 installations default to Khepri. Deployments upgraded from Mnesia continue using Mnesia until an administrator explicitly enables Khepri. [Metadata store guide](https://github.com/rabbitmq/rabbitmq-website/blob/main/versioned_docs/version-4.2/metadata-store/index.md)

### Khepri migration with the log exchange

*Source batch: `4.2.0-update-2`.*

RabbitMQ 4.2.0 fixes an out-of-memory crash that could occur when enabling the `khepri_db` feature flag on a node with the log exchange enabled. [#14796](https://github.com/rabbitmq/rabbitmq-server/pull/14796)

### Local quorum queue queries during rolling upgrades

*Source batch: `4.3.5-update-2`.*

In clusters running both `4.2.x` and `4.3.x`, local quorum queue queries fall back to the older state machine version when needed. [#17128](https://github.com/rabbitmq/rabbitmq-server/pull/17128)

### Management UI data after an upgrade

*Source batch: `4.1-guides`.*

After a cluster upgrade, clear the browser cache, local storage, session storage, and cookies for each management UI domain to avoid JavaScript errors.

### Mixed-version rolling upgrades

*Source batch: `4.1-guides`.*

During a rolling upgrade, 4.1.0 nodes can coexist with 4.0.x nodes for a few hours. Finish upgrading every node to 4.1.x before enabling features specific to the new series.

### Mixed-version rolling upgrades to 4.3.0

*Source batch: `4.3.0`.*

A cluster can contain 4.2.x and 4.3.0 nodes during a rolling upgrade. Complete the rollout within a few hours. [Release notes](https://github.com/rabbitmq/rabbitmq-server/blob/main/release-notes/4.3.0.md)

### Plugin data during Khepri migration

*Source batch: `4.2.0`.*

Third-party plugins can keep persistent data in a dedicated directory preserved during Mnesia-to-Khepri migration. Move plugin data out of custom node data subdirectories subject to Mnesia cleanup before enabling Khepri. [#11304](https://github.com/rabbitmq/rabbitmq-server/issues/11304)

### Required feature flags at boot

*Source batch: `4.1-guides`.*

The feature flags required by 4.0.x also satisfy 4.1.0. At boot, 4.1 can automatically enable certain required flags once every node in the cluster supports them.

### Required upgrade flags and AMQP 1.0 upgrade ordering

*Source batch: `4.3.0`.*

Enable the required feature flags from 4.2.0 and earlier before upgrading, including `rabbitmq_4.2.0`, `rabbitmq_4.1.0`, `rabbitmq_4.0.0`, `quorum_queue_non_voters`, and `message_containers_deaths_v2`. If the cluster used the `rabbitmq_amqp1_0` plugin in 3.13.x and still serves AMQP 1.0 clients, perform at least one rolling update after enabling `rabbitmq_4.0.0` and before upgrading to 4.3.0. [Release notes](https://github.com/rabbitmq/rabbitmq-server/blob/main/release-notes/4.3.0.md)

### Rolling upgrades to 4.2

*Source batch: `4.2.0`.*

During a rolling upgrade, 4.2.0 nodes can coexist with 4.0.x and 4.1.x nodes for a few hours. Make 4.2-specific features available after all nodes are on 4.2.x. [Release notes](https://github.com/rabbitmq/rabbitmq-server/blob/main/release-notes/4.2.0.md#mixed-version-cluster-compatibility)

### Upgrading to 4.3 with Khepri

*Source batch: `4.3-guides`.*

Upgrade directly to 4.3.x from 4.2.x, with Khepri as the sole metadata store in 4.3. On a 4.2 cluster still using Mnesia, enable the `khepri_db` feature flag before upgrading to avoid doing the automatic migration during 4.3 startup. [Upgrade guide](https://www.rabbitmq.com/docs/4.3/upgrade#rabbitmq-version-upgradability)

## Removed features, changed defaults, and downgrade constraints

### Classic queue message store downgrade limit

*Source batch: `2026-10-rabbitmq-rabbitmq-server-release-notes`.*

RabbitMQ 4.4.0 automatically writes new classic queue shared message store files in the v2 `.sqs` format. A node with any `.sqs` files cannot downgrade to 4.3.x or earlier. [#17166](https://github.com/rabbitmq/rabbitmq-server/pull/17166)

### Classic queue v1 storage removal

*Source batch: `4.3.0`.*

Remove `x-queue-mode` and any `x-queue-version` set to `1` from classic queue declarations before upgrading. RabbitMQ 4.3 rejects declarations with either argument. [Release notes](https://github.com/rabbitmq/rabbitmq-server/blob/main/release-notes/4.3.0.md)

### Deprecated feature defaults

*Source batch: `4.3.0`.*

`amqp_address_v1`, `amqp_filter_set_bug`, `global_qos`, and `queue_master_locator` are now denied by default, and `ram_node_type` has been removed. If you use the transient non-exclusive queue opt-in, configure it on every cluster node and restart those nodes before upgrading. [Release notes](https://github.com/rabbitmq/rabbitmq-server/blob/main/release-notes/4.3.0.md)

### Deprecated-feature diagnostics

*Source batch: `4.1.0-update-2`.*

`rabbitmq-diagnostics check_if_any_deprecated_features_are_used` checks for more deprecated features in 4.1.0. It also fixes false positives for non-exclusive transient classic queues.

*Source batch: `4.1.3`.*

`rabbitmqctl list_deprecated_features` now reports whether each listed feature is `permitted` or `denied` in the target cluster. [#14229](https://github.com/rabbitmq/rabbitmq-server/pull/14229)

*Source batch: `4.2.2`.*

`GET /api/deprecated-features/used` now populates the `state` field, so API clients can read the state of each reported feature. [#14340](https://github.com/rabbitmq/rabbitmq-server/issues/14340)

### Force reset deprecation

*Source batch: `4.1.0`.*

`rabbitmqctl force_reset` is deprecated and incompatible with Khepri.

### Legacy all-in-one HTTP health check

*Source batch: `4.0.6`.*

The original all-in-one management HTTP health check is a no-op in 4.0.6. Use focused health checks that test the condition your probe needs.

### rabbitmqadmin v1 download endpoint removal

*Source batch: `4.3.0`.*

The management plugin no longer serves the `rabbitmqadmin` v1 script. Migrate to v2 or point scripts that still need v1 at the copy on the `v4.2.x` branch. [Management CLI](https://www.rabbitmq.com/docs/management-cli) · [v1 script](https://raw.githubusercontent.com/rabbitmq/rabbitmq-server/refs/heads/v4.2.x/deps/rabbitmq_management/bin/rabbitmqadmin)

### Removed etcd peer discovery TLS options

*Source batch: `4.1-guides`.*

Remove `cluster_formation.etcd.ssl_options.fail_if_no_peer_cert`, `cluster_formation.etcd.ssl_options.dh`, and `cluster_formation.etcd.ssl_options.dhfile` from `rabbitmq.conf` before upgrading.

### Removed management authentication endpoint

*Source batch: `4.3.0`.*

The management plugin removes the deprecated `GET /api/auth` endpoint, which had been unused since 3.11. [#16083](https://github.com/rabbitmq/rabbitmq-server/pull/16083)

### Removed TLS CA settings

*Source batch: `4.2.0`.*

Remove `*.cacerts` entries from `rabbitmq.conf` before upgrading. To configure a CA certificate file, use the applicable `cacertfile` setting. [#14655](https://github.com/rabbitmq/rabbitmq-server/pull/14655)

### Retired network partition strategies

*Source batch: `4.3-guides`.*

RabbitMQ 4.3 removes `pause_minority`, `pause_if_all_down`, and `autoheal`. Remove `cluster_partition_handling`, `cluster_partition_handling.pause_if_all_down.recover`, and `cluster_partition_handling.pause_if_all_down.nodes.$name` from `rabbitmq.conf` because the broker ignores them. Metadata writes require a majority of cluster nodes, and quorum queues and streams use their own replica majorities. [Partition guide](https://github.com/rabbitmq/rabbitmq-website/blob/main/versioned_docs/version-4.3/partitions.md)

### Transient non-exclusive classic queues

*Source batch: `4.3-guides`.*

RabbitMQ 4.3 rejects declarations of non-durable, non-exclusive classic queues by default. Use a durable queue with queue TTL for a shared temporary queue, or a non-durable exclusive queue for connection-local use. To temporarily allow legacy declarations, set this in `rabbitmq.conf`. [Queue guide](https://github.com/rabbitmq/rabbitmq-website/blob/main/versioned_docs/version-4.3/queues.md)

```ini
deprecated_features.permit.transient_nonexcl_queues = true
```

## Support lifecycle

### Community support cutoffs

*Source batch: `release-information`.*

Community support ended on 30 November 2026 for 4.3.x, 31 July 2026 for 4.2.x, 31 January 2026 for 4.1.x, 30 April 2025 for 4.0.x, and 30 September 2024 for 3.13.x. A patch can ship after its series reaches this cutoff, as 4.2.10 did on 17 August 2026. [Release information](https://www.rabbitmq.com/release-information#currently-supported)

### Extended commercial support

*Source batch: `release-information`.*

Long-term support requires a valid commercial support license. The indicative commercial support end dates are 30 April 2028 for 4.3.x, 30 June 2030 for 4.2.x, 30 April 2027 for 4.1.x, 30 September 2026 for 4.0.x, and 31 December 2029 for 3.13.x. [Release information](https://www.rabbitmq.com/release-information#currently-supported) [Official product lifecycle](https://support.broadcom.com/web/ecx/productlifecycle)
