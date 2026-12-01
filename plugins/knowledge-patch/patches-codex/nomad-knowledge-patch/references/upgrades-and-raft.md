# Upgrades and Raft

## Upgrade readiness and restart windows

### Version skew and downgrades

Nomad aims to interoperate across at least two point releases, such as 1.7.x with 1.5.x. Downgrades are unsupported. Moving clients back requires draining allocations and removing the client data directory, and moving servers back safely requires reprovisioning the cluster.

(Source batch: `upgrade-procedure`.)

### Feature readiness in federated upgrades

In a federated cluster, upgrade every agent in the affected region and every server in the authoritative region before relying on new features.

(Source batch: `upgrade-procedure`.)

### Minimum client version for 1.9 servers

Bring clients up to at least 1.6.0 before upgrading servers to 1.9.0. Older clients fail heartbeats, and their workloads are marked lost and rescheduled under the job's reschedule policy.

(Source batch: `upgrade-guide`.)

### Client restart window

An in-place client upgrade may reschedule all allocations on that client if the restart takes longer than the server's `heartbeat_grace`, which defaults to `10s`.

(Source batch: `upgrade-procedure`.)

### Garbage collection and server clocks

Use 1.9.3 or later if passing through the 1.9 series because 1.9.2 could lose cluster state during an upgrade. From 1.9.3, garbage collection uses wall-clock time, so synchronize server clocks, including followers.

(Source batch: `upgrade-guide`.)

### Enterprise upgrade license check

Starting with Enterprise 1.6.0, the target binary's build date is checked against the license expiration date. Before upgrading servers, run `nomad license inspect` with the binary you are about to install.

(Source batch: `upgrade-guide`; `upgrade-procedure`.)

### Client state backups from before 0.9

A Nomad 2.1.0 client fails to start if its state database was restored from a backup created before Nomad 0.9.

(Source batch: `2026-10-hashicorp-nomad-release-notes`.)

## Server membership and federation

### Server membership during upgrades

For an in-place upgrade, use a shutdown signal that keeps the server in the cluster, such as `SIGINT` when `leave_on_terminate` is enabled and `leave_on_interrupt` is disabled. When replacing a host, stop the old server and check its status with `nomad server members`, then run `nomad server force-leave <server-name>` if the member has yet to reach `left`.

(Source batch: `upgrade-procedure`.)

### Server replication checks

Before moving to the next server, run `nomad agent-info` on the new or restarted server and confirm that its Raft `last_log_index` is close to the other servers' values. Repeat the check after removing an old server.

(Source batch: `upgrade-procedure`.)

### Server join authentication and targeting

Nomad 2.0.4 deprecates unauthenticated `nomad server join` and Join Agent API requests, and 2.1.0 will require a token with `agent:write` permission. Run the join command against the region leader when adding a node or against the authoritative region when federating, and use `server.server_join` with gossip encryption and mTLS enabled to bootstrap a new cluster.

(Source batch: `2.0-upgrade`.)

### Legacy server join settings

Nomad 2.1.0 will remove `server.retry_join`, `server.retry_interval`, `server.retry_max`, and `server.start_join`. Move join configuration into `server.server_join` before upgrading.

(Source batch: `2.0-upgrade`.)

### Server rejoin after an explicit leave

From 1.5.0, explicit leaves such as `nomad server force-leave` honor `server.rejoin_after_leave`, which defaults to `false`. Set it to `true` if your workflow depends on the earlier automatic rejoin behavior.

(Source batch: `upgrade-guide`.)

### Namespace and node pool replication

Nomad 2.0.7 fixes stalled replication of namespaces and node pools between federated regions. An invalid replication token can no longer cause namespaces or node pools to be deleted in a follower region.

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)

### Blocking queries for automatically created node pools

In 2.0.7, blocking node pool queries wake up when a node registers and automatically creates a pool.

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)

## Raft storage, snapshots, and key migration

### Raft log store configuration

Nomad 2.0.0 deprecates `server.raft_boltdb` in favor of `server.raft_logstore`.

Use `nomad operator raft migrate-backend` to migrate a server's Raft log store from BoltDB to WAL, and check the log store details in `/v1/agent/self`. Take a snapshot before migrating because reverting to BoltDB requires restoring a pre-migration snapshot.

(Source batch: `2.0-upgrade`; `2.0.0`.)

### Raft peer removal by address flag

Nomad 1.10.1 removes `-peer-address` from `nomad operator raft remove-peer` and removes the corresponding option from the API. Remove the flag from scripts and identify the peer with `-peer-id`.

(Source batch: `1.10.0-update-2`.)

### Root key migration to Raft

After all servers reach 1.9.0, Nomad migrates signing and variable-encryption keys to Raft on the next `root_key_gc_interval`. Keep backing up the on-disk keystore for as long as you retain pre-migration snapshots that you might restore.

(Source batch: `upgrade-guide`.)

### Snapshot file filtering

Starting in 2.1.0, use `nomad operator snapshot filter` to edit saved snapshot files.

(Source batch: `2026-10-hashicorp-nomad-release-notes`.)

### Gossip keyring CLI migration

Nomad 1.5.0 removes `nomad keyring`, `nomad keygen`, `nomad operator keyring`, and `nomad operator keygen`. Update automation to use commands under `nomad operator gossip keyring`.

(Source batch: `upgrade-guide`.)

## Raft protocol migration

### Raft protocol 3 compatibility

Raft protocol 3 requires Nomad 0.8.0 or later on every server. It identifies quorum members by node ID and, once all servers use it, blocks servers on older Raft protocols from joining. Nomad 1.4.0 removes protocol 2. For upgrade targets before 1.3.0, set `raft_protocol = 3` in the `server` block before restarting.

(Source batch: `upgrade-procedure`.)

### Rolling migration to Raft protocol 3

For an in-place migration on a cluster of at least three servers, stop each server, remove it with `nomad server force-leave <server-name>`, then restart it with protocol 3, leaving the leader for last. Before moving to the next server, verify `RaftProtocol` is `3` in `nomad operator raft list-peers` and confirm that replication has caught up.

(Source batch: `upgrade-procedure`.)

### Single-server migration to Raft protocol 3

A single server needs a protocol 3 `peers.json` before restarting or it will fail to elect itself. While the existing server is still running as leader, write the file on that host using its node ID and Raft address.

```bash
#!/usr/bin/env bash
set -e

agent_info=$(nomad agent-info -json)
data_dir=$(jq -er '.config.DataDir' <<< "$agent_info")
raft_address=$(jq -er '.stats.nomad.leader_addr' <<< "$agent_info")
server_id=$(cat "$data_dir/server/node-id")

jq -n --arg id "$server_id" --arg address "$raft_address" \
  '[{id: $id, address: $address, non_voter: false}]' \
  > "$data_dir/server/raft/peers.json"
```

(Source batch: `upgrade-procedure`.)

## Release numbering and support

### Version numbering and release cadence

Starting with 2.0.0, Nomad uses Version-Modification-Fix (`V.M.F`) numbering. April `V` releases start a new support lifecycle, October `M` releases add features under the existing lifecycle, and monthly `F` releases supply patches as needed.

(Source batch: `release-notes`.)

### Support deadlines

Nomad 1.10.x is the last LTS release. All listed support tiers end April 30, 2026 for 1.8.x LTS, October 31, 2026 for 1.11.x, and April 30, 2027 for 1.10.x LTS.

For 2.0.x, Base Support ends April 30, 2028, Extended Support ends April 30, 2029, and Ongoing Extended Support ends April 30, 2032. The two extended tiers are optional paid packages for Enterprise customers.

(Source batch: `release-notes`.)

### Supported version floor

The release changelog lists versions before 1.10.0 as unsupported.

(Source batch: `changelog`.)
