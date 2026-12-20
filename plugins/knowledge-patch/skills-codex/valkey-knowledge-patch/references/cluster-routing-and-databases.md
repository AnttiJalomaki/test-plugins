# Cluster routing, databases, and failover

## Numbered databases and cross-database transfers

### Numbered databases in cluster mode

Source: `9.0-numbered-databases`.

Valkey 9.0 supports selecting numbered databases in cluster mode with `SELECT`. The same key name can hold a different value in each database, and all instances of that key map to the same hash slot.

```text
SELECT 0
SET somekey hi
CLUSTER KEYSLOT somekey
SELECT 5
SET somekey hello
CLUSTER KEYSLOT somekey
```

Run the example on the primary that owns slot `11058`, which both `CLUSTER KEYSLOT` calls return.

### Database-wide commands in a cluster

Source: `9.0-numbered-databases`.

`FLUSHDB`, `SCAN`, and `DBSIZE` operate on the selected database's keys on the connected node. For a cluster-wide operation, select the same database on each primary and run the command on each one, maintaining a separate `SCAN` cursor per primary when scanning.

### Cluster client compatibility

Source: `9.0-numbered-databases`.

Use a cluster client that supports nonzero databases and selects the intended database on its node connections. `SELECT` changes connection state, which can carry over between callers on pooled or multiplexed connections.

### Resource sharing and ACL scope

Source: `9.0-numbered-databases`.

Numbered databases share cluster resources. In Valkey 9.0, ACL permissions apply across database numbers.

### Atomic replacement with MOVE

Source: `9.0-numbered-databases`.

`MOVE key destination-db` transfers a key from the selected database to another database on the same node without copying its value. To publish a staged key atomically, build it in a separate database, then delete the live key and move the staged key into its place in one transaction on the slot owner.

```text
SELECT 5
ZADD leaderboard 10 alice 20 bob
SELECT 0
MULTI
DEL leaderboard
SELECT 5
MOVE leaderboard 0
EXEC
```

### Replacing a destination key with MOVE in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

`MOVE leaderboard 5 REPLACE` moves `leaderboard` from the selected database and overwrites an existing `leaderboard` in database 5 atomically.

## Cluster scanning and replica routing

### CLUSTERSCAN cursor routing

Source: `9.1.0`.

`CLUSTERSCAN` iterates through the cluster’s hash slots and returns `[next-cursor, keys]`. Start with `0`, pass each returned cursor back verbatim, and stop when it returns `0` again, even if an intermediate page has no keys. The cursor has the form `fingerprint-{hashtag}-localcursor`. Route each continuation by its hash tag to the slot owner.

### CLUSTERSCAN filters and single-slot scans

Source: `9.1.0`.

`MATCH` filters by glob, `TYPE` filters by key type, and `COUNT` is a size hint that defaults to 10. For a single-slot scan, pass the same `SLOT` on every call. A cursor for another slot causes an error. Separate slots can be scanned concurrently with separate cursors.

```text
CLUSTERSCAN 0 SLOT 0
CLUSTERSCAN 0-{06S}-0 SLOT 0
```

### CLUSTERSCAN during topology changes

Source: `9.1.0`.

Follow `MOVED` with the same cursor. An incompatible fingerprint restarts the current slot, so use the same `hash-seed` on every node to keep cursors compatible across migrations and failovers. An unassigned slot returns `CLUSTERDOWN`. A full slot iteration returns every key present throughout that iteration, with possible duplicates.

### Keyless routing from cluster replicas in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

For clients with the `REDIRECT` capability that have yet to send `READONLY`, cluster replicas redirect keyless commands such as `SCAN` and `FLUSHDB` to the primary.

## Failover and pause behavior

### Automatic cluster failover policy in 9.2

Source: `2026-11-valkey-io-valkey-release-notes`.

Use `cluster-replica-priority` to rank candidates for automatic failover. Non-default priorities persist in `nodes.conf`. Set `cluster-replica-no-failover if-empty` to prevent automatic promotion of a replica that has never received data from its primary.

### Failover on shutdown

Source: `2026-11-valkey-io-valkey-release-notes`.

Versions 9.0.8, 9.1.4, and 9.2.0 honor `cluster-replica-no-failover yes` when choosing a replica during shutdown-triggered failover.

### Cluster failover timing

Source: `8.0.3`.

In 8.0.5, `CLUSTER FAILOVER FORCE` starts the election immediately, and starting a new manual failover resets the ongoing election state. Version 8.0.10 removes the voting restriction tied to twice the node timeout for both manual and automatic failover.

### Paused clients in 7.2.10

Source: `7.2.9`.

Commands covered by a server pause stay paused, including when another client issues `CLIENT UNBLOCK`.

## Cluster configuration and transport

### Cluster configuration file locking

Source: `2026-10-valkey-io-valkey-release-notes`.

Versions 7.2.15, 8.0.12, 8.1.11, 9.0.7, and 9.1.3 hold the startup lock in a separate `nodes.conf.lock` file and avoid publishing a partially written `nodes.conf`. Cluster configuration saves also work on SMB filesystems such as Azure Files.

### Cluster address validation in 8.1.9

Source: `8.1.0`.

Version 8.1.9 rejects invalid characters in cluster AUX fields and `cluster-announce-ip` to prevent `nodes.conf` corruption.

### Cluster port reporting after runtime changes

Source: `8.0.3`.

Starting in 8.0.5, `CLUSTER SLOTS` and `CLUSTER NODES` report updated ports after runtime changes to `port` or `tls-port`.

### Cluster bus packet limits

Source: `2026-11-valkey-io-valkey-release-notes`.

The November maintenance releases and 9.2.0 reject inbound cluster bus packets larger than 16 MB, with exceptions for Pub/Sub and module messages.

