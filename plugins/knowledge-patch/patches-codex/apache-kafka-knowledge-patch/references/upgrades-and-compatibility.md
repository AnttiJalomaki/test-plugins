# Upgrades and compatibility

## Cluster upgrade prerequisites and finalization

### Upgrade path for early KRaft clusters (upgrade-guide)

For a KRaft cluster older than 3.3.x, the recommended intermediate upgrade is 3.9.x before moving to 4.x. [Kafka upgrade guide](https://kafka.apache.org/43/getting-started/upgrade/#upgrading-servers-to-430-from-any-version-33x-through-420)

### KRaft upgrade and finalization (4.0-upgrade)

The running software and cluster metadata must both be at least 3.3.x in KRaft mode before upgrading to 4.0. Roll the brokers one at a time and verify the cluster before finalizing, since the 4.0 metadata changes prevent a metadata downgrade.

```sh
bin/kafka-features.sh --bootstrap-server localhost:9092 upgrade --release-version 4.0
```

### KRaft metadata downgrade (4.2-upgrade)

Kafka 4.2 preserves the cluster metadata format. After finalizing 4.2, a metadata downgrade is supported only if every metadata version crossed also preserves the format.

### KRaft metadata finalization (4.3-upgrade)

Finalize after verifying the rolling upgrade. `4.3-IV0` changes the metadata format, so finalizing 4.3 blocks a metadata downgrade across that boundary.

```sh
bin/kafka-features.sh --bootstrap-server localhost:9092 upgrade --release-version 4.3
```

### Consumer protocol downgrade floor (4.0-upgrade)

Finalization automatically enables the new consumer rebalance protocol on the server. Once a group uses it, the protocol imposes a 3.4.1 floor on broker downgrades, in addition to the cluster metadata restrictions.

### Java client and broker compatibility (4.0.0)

Upgrade Java clients to at least 2.1 before moving their brokers to 4.0, and upgrade brokers to at least 2.1 before deploying 4.0 Java clients. This wire-protocol floor also applies to the Java clients used by Connect and Streams.

### ZooKeeper and KRaft behavior in 3.9.2 (release-announcements)

Kafka 3.9.2 includes KIP-1252, which addresses a behavioral inconsistency between ZooKeeper and KRaft modes. [Kafka 3.9.2 release announcement](https://kafka.apache.org/blog/2026/02/21/apache-kafka-3.9.2-release-announcement/)

## Patch selection and release caveats

### Rolling upgrades with transactional producers (4.2-upgrade)

Use 4.2.1 or later for rolling upgrades to 4.2 on clusters with transactional producers. It fixes a mixed-version upgrade issue that could surface as `UnsupportedVersionException`. [KAFKA-20322](https://issues.apache.org/jira/browse/KAFKA-20322)

### Producer record routing fix (4.1-upgrade)

Kafka 4.1.2 fixes a rare producer issue that could send a record to the wrong topic. [KAFKA-19012](https://issues.apache.org/jira/browse/KAFKA-19012)

### Admin requests after a partition leader leaves (upgrade-guide)

Upgrade the Admin client to 4.3.1 to fix partition-leader requests that can hang after a cached leader leaves the cluster. [KAFKA-20673](https://issues.apache.org/jira/browse/KAFKA-20673)

### Kafka Streams patch upgrade (4.1-upgrade)

Use at least Kafka Streams 4.1.1 on the 4.1 line to fix the 4.1.0 memory leak affecting range scans, session and sliding windows, stream-stream joins, and foreign-key joins. The same patch addresses a potential data-loss issue. [KAFKA-19748](https://issues.apache.org/jira/browse/KAFKA-19748) · [KAFKA-19479](https://issues.apache.org/jira/browse/KAFKA-19479)

### Streams upgrade target (4.3-upgrade)

Upgrade Streams applications directly to 4.3.1 to pick up the fix for the critical native RocksDB memory leak in 4.3.0 and a fix for stale offsets that can cause `OffsetOutOfRangeException` on restart. [KAFKA-20616](https://issues.apache.org/jira/browse/KAFKA-20616) · [KAFKA-20663](https://issues.apache.org/jira/browse/KAFKA-20663)

### Unannounced releases to avoid (downloads-and-release-notes)

Use 3.3.1 in place of 3.3.0 and 3.2.3 in place of 3.2.2. The older versions had significant bugs discovered after their artifacts were published, so Kafka skipped their release announcements. [3.3.0 download notice](https://kafka.apache.org/community/downloads/#330) · [3.2.2 download notice](https://kafka.apache.org/community/downloads/#322)

## Java runtime compatibility

### Java 23 support (3.9.1)

Kafka 3.9.1 adds support for running on Java 23. [Release announcement](https://kafka.apache.org/blog/2025/05/20/apache-kafka-3.9.1-release-announcement/)

### Java 25 support (4.2.0)

Kafka 4.2 supports running on Java 25.

### Java runtime in Docker images (2026-12-apache-kafka-documentation)

Kafka 4.4 Docker images use Java 25. [KAFKA-20857](https://issues.apache.org/jira/browse/KAFKA-20857)

## Streams rolling upgrades and serialization

### Rolling upgrade across the 3.5 serialization change (streams-upgrade-guide)

For a rolling upgrade to Streams 4.3 from 2.4 through 3.4, set `upgrade.from` to the old major/minor version (for example, `upgrade.from=3.4`) during the first rollout, then remove it and roll every instance again. This stages the foreign-key join and repartition serialization changes. [KIP-904](https://cwiki.apache.org/confluence/x/P5VbDg)

### Downgrading across the 3.5 repartition format change (streams-upgrade-guide)

Before downgrading to 3.4 or earlier, roll out `upgrade.from` set to the target version while still running the newer binaries. Wait for the application to process all in-flight repartition records written in the new format before deploying the older binaries. [Streams upgrade guide](https://kafka.apache.org/43/streams/upgrade-guide/#notable-compatibility-changes-in-past-releases)

### Rolling migration from exactly-once v1 (streams-upgrade-guide)

For an application using `processing.guarantee=exactly_once`, first roll to Streams 3.0.x with that value, then roll again with `processing.guarantee=exactly_once_v2` on brokers 2.5 or later. A Streams 2.6–2.8 deployment already using `exactly_once_beta` can switch to `exactly_once_v2` during the 3.x upgrade rollout. [Streams upgrade guide](https://kafka.apache.org/43/streams/upgrade-guide/#notable-compatibility-changes-in-past-releases)

### Removing a custom partition grouper (streams-upgrade-guide)

Check whether removing `partition.grouper` changes which tasks the topology creates. If tasks change, reset the application as part of the upgrade to remove state and offsets associated with the previous grouping. [KIP-528](https://cwiki.apache.org/confluence/x/BwzABw)

## Streams local-state rollback

### Streams rollback and local RocksDB state (4.0-upgrade)

Kafka Streams 4.0 can write RocksDB format 6, which requires the newer RocksDB library. To roll back a changelog-backed store, remove its local RocksDB state written by 4.0 so the older application can restore the store from its changelog.

### Streams downgrade to 4.2 or earlier (4.3-upgrade)

Older Streams versions fail to open a RocksDB store containing the 4.3 `offsets` column family. For a downgrade, stop each instance, delete its local `state.dir`, and start the older version to restore state from the changelogs. [KIP-1035](https://cwiki.apache.org/confluence/x/uYvOEg)

### RocksDB downgrade across Streams 3.0 (streams-upgrade-guide)

When rolling back from 3.0 or later to 2.8 or earlier, stop each instance and remove its newer local RocksDB stores before starting it on the older version. The older RocksDB can then rebuild changelog-backed stores in its own format. [Streams upgrade guide](https://kafka.apache.org/43/streams/upgrade-guide/#notable-compatibility-changes-in-past-releases)
