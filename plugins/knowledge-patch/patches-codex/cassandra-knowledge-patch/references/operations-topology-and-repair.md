# Operations, Topology, and Repair

## Topology, bootstrap, and failure detection

### Token metadata consistency check

(5.0.3)

Run `nodetool checktokenmetadata` to check whether the node's token metadata is in sync with its gossip endpoint state.

### StorageService JMX during bootstrap

(5.0.5)

The `StorageService` MBean is available through JMX while a node is bootstrapping.

### Default maximum interval for the failure detector

(5.0.7)

Cassandra corrects the calculation of the failure detector’s default maximum interval.

## Hint delivery and batchlog selection

### Hint expiry timing

(5.0.3)

A hint's TTL starts when the original request begins. Time spent waiting for the request to time out counts toward that TTL.

### Hint delivery during schema mismatch

(5.0.3)

Cassandra can deliver hints while the sender's and recipient's schemas differ.

### Configurable batchlog endpoint strategies

(5.0.3)

The batchlog endpoint selection strategy can be configured as `random_remote`, `prefer_local`, `dynamic_remote`, or `dynamic`.

## Repair scheduling and progress

### Long-running repairs

(5.0.4)

Long-running repairs can continue past the point where earlier versions failed them automatically.

### Built-in automated repair

(5.0.8)

Cassandra 5.0.8 backports CEP-37, which lets Cassandra schedule repairs itself.

### AutoRepair during major-version upgrades

(5.0.8)

The AutoRepair scheduler stops when it detects two Cassandra major versions in the cluster.

### Disk protection for automated full repair

(5.0.8)

Full repairs scheduled by AutoRepair respect disk protection.

### Minimum AutoRepair task duration

(5.0.8)

The AutoRepair scheduler supports a configurable minimum repair task duration.

### Previewing repaired data with AutoRepair

(5.0.8)

The `preview_repaired` AutoRepair type checks repaired data for inconsistencies without repairing it.

### Planned and actual AutoRepair work

(5.0.8)

AutoRepair reports both expected and actual repair bytes and keyspaces, so operators can compare what was scheduled with what ran.

### Parallel AutoRepair

(5.0.9)

AutoRepair can run with `parallel_repair_count` greater than `1` without triggering an assertion when checking whether a replica already has a repair in progress.

## Paxos and startup integrity

### Mixed-mode Paxos commits

(5.0.4)

Mixed-mode Paxos fixes a hang on commits that use a TTL and a separate infinite loop.

### Paxos v2 configuration

(4.1.12)

The shipped `cassandra.yaml` now includes the option and guidance for selecting Paxos v2.

### Heartbeat writes for the data resurrection check

(4.1.12)

The data resurrection startup check writes its heartbeat file atomically when possible and has a fallback write path.

## Streaming legacy data

### Zero-copy streaming for legacy SSTables

(5.0.7)

Cassandra automatically falls back to regular streaming for legacy SSTables that use the old Bloom filter format.
