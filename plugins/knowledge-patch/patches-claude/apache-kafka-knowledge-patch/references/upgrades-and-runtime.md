# Upgrades and Runtime Compatibility

## Runtime and wire compatibility

### Java client and broker compatibility (4.0.0)

Upgrade Java clients to at least 2.1 before moving their brokers to 4.0, and upgrade brokers to at least 2.1 before deploying 4.0 Java clients. This wire-protocol floor also applies to the Java clients used by Connect and Streams.

### Java 23 support (3.9.1)

Kafka 3.9.1 adds support for running on Java 23. [Release announcement](https://kafka.apache.org/blog/2025/05/20/apache-kafka-3.9.1-release-announcement/)

### Java 25 support (4.2.0)

Kafka 4.2 supports running on Java 25. (Release announcement)

### Java runtime in Docker images (2026-12-apache-kafka-documentation)

Kafka 4.4 Docker images use Java 25. [KAFKA-20857](https://issues.apache.org/jira/browse/KAFKA-20857)

## Cluster upgrades and metadata boundaries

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

### ZooKeeper and KRaft behavior in 3.9.2 (release-announcements)

Kafka 3.9.2 includes KIP-1252, which addresses a behavioral inconsistency between ZooKeeper and KRaft modes. [Kafka 3.9.2 release announcement](https://kafka.apache.org/blog/2026/02/21/apache-kafka-3.9.2-release-announcement/)

## Release selection and corrective upgrades

### Unannounced releases to avoid (downloads-and-release-notes)

Use 3.3.1 in place of 3.3.0 and 3.2.3 in place of 3.2.2. The older versions had significant bugs discovered after their artifacts were published, so Kafka skipped their release announcements. [3.3.0 download notice](https://kafka.apache.org/community/downloads/#330) · [3.2.2 download notice](https://kafka.apache.org/community/downloads/#322)

### Rolling upgrades with transactional producers (4.2-upgrade)

Use 4.2.1 or later for rolling upgrades to 4.2 on clusters with transactional producers. It fixes a mixed-version upgrade issue that could surface as `UnsupportedVersionException`. [KAFKA-20322](https://issues.apache.org/jira/browse/KAFKA-20322)

### Producer record routing fix (4.1-upgrade)

Kafka 4.1.2 fixes a rare producer issue that could send a record to the wrong topic. [KAFKA-19012](https://issues.apache.org/jira/browse/KAFKA-19012)

### Admin requests after a partition leader leaves (upgrade-guide)

Upgrade the Admin client to 4.3.1 to fix partition-leader requests that can hang after a cached leader leaves the cluster. [KAFKA-20673](https://issues.apache.org/jira/browse/KAFKA-20673)
