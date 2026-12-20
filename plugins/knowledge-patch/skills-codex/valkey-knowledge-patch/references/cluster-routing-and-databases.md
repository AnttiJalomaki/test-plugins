# Cluster routing, databases, and failover

## Numbered databases and connections

### Numbered databases in cluster mode
Version boundary: Added in 9.0.0

Clusters support numbered databases with `SELECT`, with 16 databases by default. Each hash slot spans all databases, so identical key names in different databases can hold different values while routing to the same slot and node.

```text
SELECT 0
SET somekey hi
CLUSTER KEYSLOT somekey
SELECT 5
SET somekey hello
CLUSTER KEYSLOT somekey
```

Source: <https://valkey.io/blog/numbered-databases>

### Database-wide commands in a cluster
Version boundary: Added in 9.0.0

`FLUSHDB`, `SCAN`, and `DBSIZE` operate on the selected database's keys on the connected node. Run the command on each node that holds part of the keyspace to cover the whole database.

Source: <https://valkey.io/blog/numbered-databases>

### Atomic replacement with MOVE
Version boundary: Added in 9.0.0

`MOVE key db` transfers a key and its existing value to another database on the same node. To replace a key atomically, build its replacement in a staging database, then delete the live key and move the staged one in a single transaction on the slot owner.

```text
SELECT 5
ZADD leaderboard 10 alice
SELECT 0
MULTI
DEL leaderboard
SELECT 5
MOVE leaderboard 0
EXEC
```

Source: <https://valkey.io/blog/numbered-databases>

### Replacing a destination key with MOVE
Version boundary: Added in 9.2.0

Pass `REPLACE` to overwrite an existing key in the destination database in the same `MOVE` call.

```text
MOVE leaderboard 0 REPLACE
```

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Cluster client compatibility
Version boundary: Added in 9.0.0

Some client libraries still restrict clusters to one database. A pooled connection can retain the database selected with `SELECT` when it is returned and reused, and multiplexed clients can have the same issue.

Source: <https://valkey.io/blog/numbered-databases>

### Resource sharing and ACL scope
Version boundary: Added in 9.0.0

Numbered databases share cluster resources. Database numbers are outside the scope of ACLs in Valkey 9.0.

Source: <https://valkey.io/blog/numbered-databases>

### Database selection after module notifications
Version boundary: Changed in 9.0.5

Clients retain their selected database after module keyspace notifications from commands such as `MOVE` and `COPY`.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.0.5/00-RELEASENOTES>

### Resetting pooled import connections
Version boundary: Changed in 9.0.6 and 9.1.2

`RESET` clears `CLIENT IMPORT-SOURCE` state, restoring normal key expiration on a connection when the pool reuses it.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.6>, <https://github.com/valkey-io/valkey/releases/tag/9.1.2>

## Cluster routing and scans

### CLUSTERSCAN cursors and slot routing
Version boundary: Added in 9.1.0

`CLUSTERSCAN cursor [MATCH pattern] [COUNT count] [TYPE type] [SLOT slot]` walks cluster slots one at a time. Start with `0`, then pass back the returned bulk-string cursor until it is `0` again, even if a page's key array is empty. The cursor has the form `fingerprint-{hashtag}-localcursor`, and the hash tag lets a cluster-aware client route the next call to the current slot owner.

`MATCH` applies a glob pattern, `COUNT` is a hint with a default of 10, and `TYPE` filters by key type. Supply `SLOT` once per call to scan a single slot. The command errors if the cursor points to a different slot. Distinct slots can be scanned in parallel.

```text
CLUSTERSCAN 0 SLOT 0
CLUSTERSCAN 0-{06S}-0 SLOT 0
```

On `MOVED`, follow the redirect with the same cursor. An unassigned slot returns `CLUSTERDOWN`. A fingerprint mismatch restarts the current slot. The fingerprint currently includes the engine version and `hash-seed`. Set the same `hash-seed` on all nodes to keep cursors valid across failovers and resharding. A full slot iteration returns every key present throughout that iteration at least once, and duplicates are possible.

Source: <https://valkey.io/commands/clusterscan/>

### Keyless routing from cluster replicas
Version boundary: Changed in 9.2.0

Cluster replicas redirect keyless commands such as `SCAN` and `FLUSHDB` to the primary for clients with `CAPA REDIRECT` until the client sends `READONLY`.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### MSETEX during cluster routing and migration
Version boundary: Changed in 9.2.0

In cluster mode, `MSETEX` applies `MOVED` and `CROSSSLOT` checks and forwards its writes during atomic slot migration.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## Cluster configuration and diagnostics

### Cluster port reporting
Version boundary: Changed in 8.1.2

`CLUSTER SLOTS` and `CLUSTER NODES` reflect changes to a node’s `port` or `tls-port`.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### Cluster address validation
Version boundary: Changed in 8.1.9

Valkey rejects invalid characters in `cluster-announce-ip` and cluster AUX fields to protect the integrity of `nodes.conf`.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### Cluster announcement address validation
Version boundary: Changed in 9.2.0

`cluster-announce-ip` must be a valid IP address or hostname. A value that includes a port, such as `ip:port`, is rejected.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Cluster configuration file locking
Version boundary: Changed in 7.2.15, 8.0.12, 8.1.11, 9.0.7, and 9.1.3

Cluster configuration locking uses a separate `nodes.conf.lock` file. The lock persists across saves, and `nodes.conf` saves work on SMB filesystems such as Azure Files.

Source: <https://github.com/valkey-io/valkey/releases/tag/7.2.15>, <https://github.com/valkey-io/valkey/releases/tag/8.0.12>, <https://github.com/valkey-io/valkey/releases/tag/8.1.11>, <https://github.com/valkey-io/valkey/releases/tag/9.0.7>, <https://github.com/valkey-io/valkey/releases/tag/9.1.3>

### Cluster bus packet limits
Version boundary: Changed in 7.2.16, 8.0.13, 8.1.12, 9.0.8, 9.1.4, and 9.2.0

The cluster bus rejects inbound packets larger than 16 MB. Pub/Sub and module messages are exempt from this limit.

Source: <https://github.com/valkey-io/valkey/releases/tag/7.2.16>, <https://github.com/valkey-io/valkey/releases/tag/8.0.13>, <https://github.com/valkey-io/valkey/releases/tag/8.1.12>, <https://github.com/valkey-io/valkey/releases/tag/9.0.8>, <https://github.com/valkey-io/valkey/releases/tag/9.1.4>, <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Cluster bus traffic metric
Version boundary: Added in 9.1.0

Valkey reports cluster bus network traffic in bytes.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/9.1.1/00-RELEASENOTES>

### Cluster link counters
Version boundary: Added in 9.2.0

`CLUSTER INFO` exposes `total_cluster_links_established_inbound` and `total_cluster_links_established_outbound` to help identify link flapping.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## Failover and Sentinel

### Starting a manual cluster failover
Version boundary: Changed in 8.0.5

`CLUSTER FAILOVER FORCE` starts the election immediately. Starting a new manual failover resets any election already in progress.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.0.10/00-RELEASENOTES>

### Cluster failover vote timing
Version boundary: Changed in 8.0.10

Manual and automatic failover votes are no longer restricted by twice the cluster node timeout.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.0.10/00-RELEASENOTES>

### Automatic cluster failover policy
Version boundary: Added in 9.2.0

`cluster-replica-priority` ranks candidates for automatic cluster failover, and non-default values persist in `nodes.conf`. Set `cluster-replica-no-failover` to `if-empty` to prevent automatic promotion of a replica that has never received data from its primary.

```conf
cluster-replica-no-failover if-empty
```

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Shutdown-triggered failover
Version boundary: Changed in 9.0.8, 9.1.4, and 9.2.0

Shutdown-triggered failover honors `cluster-replica-no-failover yes` and skips replicas with that setting.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.0.8>, <https://github.com/valkey-io/valkey/releases/tag/9.1.4>, <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

### Sentinel configuration validation
Version boundary: Changed in 7.2.14

Sentinel rejects control characters in `SENTINEL SET` values and escapes control characters when rewriting its configuration.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/7.2.14/00-RELEASENOTES>

### Sentinel configuration directory
Version boundary: Changed in 9.2.0

Sentinel refuses to start if its configuration directory is unwritable, since it needs to save state there.

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>

## Cluster CLI and repair

### Removing unreachable cluster nodes
Version boundary: Changed in 8.1.8

`valkey-cli --cluster del-node` can remove an unreachable node.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/8.1.9/00-RELEASENOTES>

### Uncovered slot assignment during cluster repair
Version boundary: Changed in 7.2.14

`valkey-cli --cluster fix` uses random primary selection when assigning uncovered slots.

Source: <https://raw.githubusercontent.com/valkey-io/valkey/7.2.14/00-RELEASENOTES>

### Cluster CLI IPv6 addresses
Version boundary: Added in 9.2.0

`valkey-cli --cluster` accepts bracketed IPv6 endpoints.

```sh
valkey-cli --cluster check '[::1]:7000'
```

Source: <https://github.com/valkey-io/valkey/releases/tag/9.2.0>
