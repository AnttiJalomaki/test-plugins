# Migration and Configuration

- [Build tools, artifacts, and release tooling](#build-tools-artifacts-and-release-tooling)
- [Configuration changes and removed interfaces](#configuration-changes-and-removed-interfaces)
- [Runtime and bundled dependency compatibility](#runtime-and-bundled-dependency-compatibility)

## Build tools, artifacts, and release tooling

### Artifact root directory (4.0.1)

Spark places the artifact root under the temporary directory.

### Building against Hadoop 2 (0.5.2)

Spark 0.5.2 can compile against Hadoop 2 distributions. In `project/SparkBuild.scala`, set both `HADOOP_VERSION` and `HADOOP_MAJOR_VERSION` to match your target Hadoop distribution, then recompile Spark.

### Building from source (0.8.0)

Run the `assembly` task to build Spark.

```sh
sbt/sbt assembly
```

### Checkstyle in source builds (3.5.8)

Set `NOLINT_ON_COMPILE=true` in the build environment to skip Checkstyle during compilation.

### Checksum verification without `shasum` (3.0.3)

Spark skips the checksum check when `shasum` is unavailable. Keep `shasum` installed on hosts that rely on this check. [SPARK-35463](https://issues.apache.org/jira/browse/SPARK-35463)

### Custom data sources compiled against DataFrame (2.0.0)

Rebuild Java and Scala data sources that reference the former `DataFrame` class. Use `Dataset<Row>` in Java signatures. In Scala, `DataFrame` is an alias for `Dataset[Row]`.

### Default Scala build version (0.5.1)

Spark builds against Scala 2.9.2 by default.

### Dependency and build versions (3.2.1)

Spark 3.2.1 upgrades Parquet to `1.12.2`, ORC to `1.6.12`, and `dev.ludovic.netlib` to `2.2.1`. The sbt build uses `1.5.7`. [SPARK-37113](https://issues.apache.org/jira/browse/SPARK-37113), [SPARK-37238](https://issues.apache.org/jira/browse/SPARK-37238), [SPARK-37534](https://issues.apache.org/jira/browse/SPARK-37534), [SPARK-37656](https://issues.apache.org/jira/browse/SPARK-37656)

### `description_file` key spelling (3.5.6)

Use `description_file` in place of `description-file`.

### Hadoop 2 builds on the Spark 0.6 branch (news)

Spark 0.6.1 supports building from source against Hadoop 2 distributions. [Spark news archive](https://spark.apache.org/news/index.html)

### Hive LLAP scope in source builds (3.5.5-update-2)

Spark’s root Maven POM uses `hive.llap.scope` to set the scope of `hive-llap-common`. For example, pass `-Dhive.llap.scope=provided` to Maven to use `provided` scope. [SPARK-51039](https://issues.apache.org/jira/browse/SPARK-51039)

### JVM memory for SBT builds (3.3.2)

`build/sbt` honors a JVM memory override in `SBT_OPTS`. For example, run `SBT_OPTS="-Xmx4g" build/sbt compile` to build with a 4 GiB maximum heap. [SPARK-42201](https://issues.apache.org/jira/browse/SPARK-42201)

### Maven and Okio versions (3.4.4)

Spark's build uses Maven `3.8.8`, and its Okio dependency is `1.17.6`. [SPARK-43394](https://issues.apache.org/jira/browse/SPARK-43394), [SPARK-45590](https://issues.apache.org/jira/browse/SPARK-45590)

### Maven artifacts for REPL and YARN (1.2.1)

The Spark REPL and YARN artifacts are published to Maven for 1.2.1, so projects can resolve these dependencies through Maven. [SPARK-5289](https://issues.apache.org/jira/browse/SPARK-5289)

### Maven build profiles (0.7.0)

Use the Maven profile `-Phadoop1` or `-Phadoop2` to choose a Hadoop major version when building Spark. Build a Debian package for Hadoop 1 with the `deb` profile.

```sh
mvn -Phadoop1,deb install
```

### Maven dependency management (0.3)

Spark builds fetch dependencies through Maven and can publish Maven artifacts for downstream builds.

### Maven version for source builds (3.5.2)

Spark's source build uses Maven `3.9.6`. [SPARK-46335](https://issues.apache.org/jira/browse/SPARK-46335)

### Nexus token for release finalization (3.5.8-update-2)

Set `ASF_NEXUS_TOKEN` when finalizing a Spark release candidate. The release tooling uses it to release and drop the Nexus staging repository. [SPARK-54982](https://issues.apache.org/jira/browse/SPARK-54982)

### Preview release finalization (4.0.1-update-2)

The release build script accepts preview releases in its finalization step. [SPARK-52584](https://issues.apache.org/jira/browse/SPARK-52584)

### Recompiling Spark 0.5 applications (0.6.0)

Spark 0.5 application source is compatible with 0.6, and upgrading requires recompiling the application against Spark 0.6.

### Recovery from corrupted local Maven artifacts (3.4.3)

When Spark encounters a corrupt artifact in the local Maven repository while resolving packages, it retries resolution with that repository excluded. [SPARK-46400](https://issues.apache.org/jira/browse/SPARK-46400)

### Release documentation location (4.0.1-update-2)

Look in the release directory for that version's Spark documentation. [SPARK-52324](https://issues.apache.org/jira/browse/SPARK-52324)

### Release mirror cleanup (4.0.1-update-2)

The release tooling automatically removes old releases from the mirror. [SPARK-52454](https://issues.apache.org/jira/browse/SPARK-52454)

### Release-candidate vote email (4.0.1-update-2)

The release tooling sends the release-candidate vote email automatically. [SPARK-52421](https://issues.apache.org/jira/browse/SPARK-52421)

### Scala 2.11 builds (1.2.0)

Spark can now be built for Scala 2.11. [Spark 1.2 Scala 2.11 build guide](https://spark.apache.org/docs/1.2.0/building-spark.html#building-for-scala-211)

### Scala 2.9 builds (0.3)

Spark 0.3 adds a Scala 2.9 build and still ships a separate Scala 2.8 build. Choose the build matching your Scala version. [Scala 2.9 build](https://github.com/mesos/spark/tarball/0.3-scala-2.9) · [Scala 2.8 build](https://github.com/mesos/spark/tarball/0.3-scala-2.8)

### Scala 2.9.3 builds (0.7.2)

Spark 0.7.2 builds against Scala 2.9.3. Use that version when building Scala applications against this release.

### Scala lint failures (3.5.5-update-2)

`lint-scala` now fails when `scalastyle` reports errors, so CI can detect lint failures from the command’s exit status. [SPARK-50784](https://issues.apache.org/jira/browse/SPARK-50784)

### Scala package and Maven group (0.8.0)

When upgrading from Spark 0.7, move Spark imports and the Spark Maven group to `org.apache.spark`. The Scala `RDD` class now lives in the `rdd` subpackage.

```scala
import org.apache.spark.SparkContext
import org.apache.spark.rdd.RDD
```

### Script locations (0.9.0)

Update launch paths to `bin/spark-shell` and `bin/pyspark`. Standalone cluster start and stop scripts now live in `sbin`.

### Source-build JAR collection (4.0.1)

Run `NO_PROVIDED_SPARK_JARS=1 sbt package` to skip collecting `spark-avro.jar` and `spark-protobuf.jar` in a source build.

### Spark Core on Maven Central (0.5.1)

Add this dependency to your POM to use the published Spark Core JAR.

```xml
<dependency>
  <groupId>org.spark-project</groupId>
  <artifactId>spark-core_2.9.2</artifactId>
  <version>0.5.1</version>
</dependency>
```

### Spark Packages repository (3.0.3)

The Spark Packages resolver used by `spark-submit --packages` moves from Bintray to the replacement Spark Packages repository service. [SPARK-35227](https://issues.apache.org/jira/browse/SPARK-35227)

### SQL builds without Hive (2.0.0)

Builds without Hive support can use the native SQL parser and DDL. Hive connectivity, Hive UDFs, and script transforms still require Hive support.

## Configuration changes and removed interfaces

### Binary byte units (4.2.0)

Byte-size configuration values accept `KiB`, `MiB`, `GiB`, `TiB`, and `PiB`, as in `--conf spark.executor.memory=4GiB`.

### Concurrent access to SparkConf (1.2.1)

Individual `SparkConf` operations are now thread-safe when an application shares a configuration instance across threads. [SPARK-5355](https://issues.apache.org/jira/browse/SPARK-5355)

### Core API stability (1.0.0)

Spark guarantees core API stability across the 1.x release line. Check the experimental, alpha, and developer API annotations before relying on newer interfaces.

### Ivy user directory (4.0-migration)

Spark resolves packages using `~/.ivy2.5.2` as its default Ivy user directory. Set `spark.jars.ivy=~/.ivy2` to reuse the previous directory.

### Java API (0.6.0)

Java applications can use Spark's distributed datasets, parallel transformations, broadcast variables, and accumulators through the new Java API. [Java programming guide](https://spark.apache.org/docs/0.6.0/java-programming-guide.html)

### Java API optional values (0.8.0)

Update Java code that used Scala's `Option` at Spark API boundaries to use Guava's `Optional`.

### Java countByKey value type (2.0.0)

Use `Map<K, Long>` for the result of `JavaPairRDD.countByKey()`. Count values are now boxed longs.

### Java RDD iterator results (2.0.0)

Java RDD `flatMap` and `mapPartitions` callbacks must return a Java `Iterator`. For example, return the iterator from a collection previously returned as an `Iterable`.

```java
JavaRDD<String> words = lines.flatMap(line ->
    java.util.Arrays.asList(line.split("\\s+")).iterator());
```

### Remote-read buffer setting deprecation (3.5.2)

The `spark.network.remoteReadNioBufferConversion` configuration is deprecated in 3.5.2. [SPARK-47847](https://issues.apache.org/jira/browse/SPARK-47847)

### Removed blacklist configuration aliases (4.1-migration)

Spark ignores configuration aliases matching `*.blacklist.*`. Replace them with their corresponding configuration keys introduced in Spark 3.1.0.

### Removed closure serializer setting (2.0.0)

Remove closure serializer overrides when upgrading. Spark no longer accepts a configurable closure serializer.

### Removed hash shuffle (2.0.0)

Remove `spark.shuffle.manager=hash` to use the supported sort-based shuffle.

### Removed HTTP broadcast (2.0.0)

Remove the `spark.broadcast.factory` override if it selects `org.apache.spark.broadcast.HttpBroadcastFactory`.

### Removed TTL-based metadata cleanup (2.0.0)

Remove TTL-based metadata cleanup settings when migrating a Spark configuration to 2.0.

### Scala 2.10 support removed (2.3.0)

Spark drops Scala 2.10 support. Use a supported Scala binary version for both the application and its dependencies when upgrading.

### SparkContext configuration (0.9.0)

Pass a `SparkConf` to `SparkContext` to configure the application. Java system properties still work. In tests, using a separate `SparkConf` for each context avoids leaving settings in shared system properties.

### Tungsten setting removed (1.6.0)

Remove `spark.sql.tungsten.enabled` from Spark SQL configuration. Tungsten and expression code generation are always enabled in 1.6. [SPARK-11644](https://issues.apache.org/jira/browse/SPARK-11644)

## Runtime and bundled dependency compatibility

### Akka dependency (2.0.0)

Spark drops its Akka dependency. Applications that use Akka should declare their own version.

### Avro dependency (3.5.5)

Spark 3.5.5 uses Avro `1.11.4`.

### Binary distribution with a Java runtime (0.8.0)

Spark can be packaged as a binary distribution that requires only a Java runtime on the cluster machines.

### Bundled dependency versions

**2.4.8.** The release includes `zstd-jni` `1.4.4-3`, `commons-compress` `1.20`, and `snappy-java` `1.1.8.2`. [SPARK-30228](https://issues.apache.org/jira/browse/SPARK-30228), [SPARK-33405](https://issues.apache.org/jira/browse/SPARK-33405), [SPARK-33725](https://issues.apache.org/jira/browse/SPARK-33725)

**3.0.2.** Spark 3.0.2 bundles `commons-crypto` 1.1.0 and Jetty 9.4.34. The release notes list the upgrade to Jetty 9.4.36 as outstanding. [SPARK-32691](https://issues.apache.org/jira/browse/SPARK-32691), [SPARK-33831](https://issues.apache.org/jira/browse/SPARK-33831), [SPARK-34449](https://issues.apache.org/jira/browse/SPARK-34449)

**3.1.3.** Spark 3.1.3 upgrades ORC to `1.5.13` and `commons-compress` to `1.21`. [SPARK-36734](https://issues.apache.org/jira/browse/SPARK-36734), [SPARK-36129](https://issues.apache.org/jira/browse/SPARK-36129)

**3.2.2.** Spark 3.2.2 upgrades Kafka to `2.8.1`, Jetty to `9.4.44`, Py4J to `0.10.9.5`, ORC to `1.6.14`, and Xerces Java to `2.12.2`. [SPARK-36808](https://issues.apache.org/jira/browse/SPARK-36808), [SPARK-37934](https://issues.apache.org/jira/browse/SPARK-37934), [SPARK-38563](https://issues.apache.org/jira/browse/SPARK-38563), [SPARK-38905](https://issues.apache.org/jira/browse/SPARK-38905), [SPARK-39183](https://issues.apache.org/jira/browse/SPARK-39183)

**3.3.1.** Spark 3.3.1 bundles Jersey `2.36`, ORC `1.7.6`, Jetty `9.4.48.v20220622`, and Jackson `2.13.4`, with `jackson-databind` at `2.13.4.1`. [SPARK-39947](https://issues.apache.org/jira/browse/SPARK-39947), [SPARK-40134](https://issues.apache.org/jira/browse/SPARK-40134), [SPARK-39725](https://issues.apache.org/jira/browse/SPARK-39725), [SPARK-40326](https://issues.apache.org/jira/browse/SPARK-40326), [SPARK-40782](https://issues.apache.org/jira/browse/SPARK-40782)

**3.3.2.** This release upgrades Jackson Databind to `2.13.4.2`, `org.tukaani:xz` to `1.9`, and ORC to `1.7.8`. [SPARK-40886](https://issues.apache.org/jira/browse/SPARK-40886), [SPARK-41031](https://issues.apache.org/jira/browse/SPARK-41031), [SPARK-42179](https://issues.apache.org/jira/browse/SPARK-42179)

**3.4.1.** The release bundles `snappy-java` `1.1.10.1`, `cloudpickle` `2.2.1`, and ORC `1.8.4`. [SPARK-44070](https://issues.apache.org/jira/browse/SPARK-44070), [SPARK-43949](https://issues.apache.org/jira/browse/SPARK-43949), [SPARK-44053](https://issues.apache.org/jira/browse/SPARK-44053)

**3.4.2.** Spark bundles `snappy-java` `1.1.10.3` and ORC `1.8.6`. [SPARK-44513](https://issues.apache.org/jira/browse/SPARK-44513), [SPARK-45884](https://issues.apache.org/jira/browse/SPARK-45884)

**3.4.3.** Spark bundles `snappy-java` `1.1.10.5`, Jetty `9.4.54.v20240208`, and ORC `1.8.7`. [SPARK-45445](https://issues.apache.org/jira/browse/SPARK-45445), [SPARK-47428](https://issues.apache.org/jira/browse/SPARK-47428), [SPARK-47844](https://issues.apache.org/jira/browse/SPARK-47844)

**3.5.1.** Spark 3.5.1 upgrades `aircompressor` to `0.26` and ORC to `1.9.2`.

**3.5.4.** Spark 3.5.4 bundles Jetty `9.4.56.v20240826` and ORC `1.9.5`.

**3.5.8.** Spark 3.5.8 bundles Avro `1.11.5`, Jersey `2.47`, and ORC `1.9.8`.

### Bundled Jetty version (3.0.3)

Spark bundles Jetty 9.4.40 to address an `ERR_CONNECTION_RESET` issue. [SPARK-35210](https://issues.apache.org/jira/browse/SPARK-35210)

### Bundled ORC and Aircompressor versions (3.5.2)

Spark 3.5.2 bundles ORC `1.9.4` and `aircompressor` `0.27`. [SPARK-48920](https://issues.apache.org/jira/browse/SPARK-48920), [SPARK-48494](https://issues.apache.org/jira/browse/SPARK-48494)

### Bundled ORC version (3.3.4)

Spark 3.3.4 upgrades ORC to `1.7.10`. [SPARK-45885](https://issues.apache.org/jira/browse/SPARK-45885)

### Bundled Scala and Hadoop versions (4.1.0-update-2)

Spark 4.1.0 bundles Scala `2.13.17` and Hadoop client artifacts at `3.4.2`. [SPARK-53585](https://issues.apache.org/jira/browse/SPARK-53585), [Release dependency changes](https://spark.apache.org/releases/spark-release-4.1.0.html#version-upgrade-of-java-and-scala-libraries)

### Commons Text dependency (3.2.3)

Spark 3.2.3 upgrades Commons Text to `1.10`. [SPARK-40801](https://issues.apache.org/jira/browse/SPARK-40801)

### Default Hadoop dependency (0.7.0)

Spark 0.7.0 defaults to Hadoop 1.0.4.

### Default Hadoop version

**3.1.1.** The default Spark distribution uses Hadoop 3.2.0. [SPARK-32058](https://issues.apache.org/jira/browse/SPARK-32058)

**3.2.0.** The default Spark distribution uses Hadoop 3.3.1. [SPARK-29250](https://issues.apache.org/jira/browse/SPARK-29250)

### Dependencies already on workers (0.8.1)

Use a `local://` URI for a dependency JAR at an existing path on the workers, for example `local:///opt/spark/lib/example.jar`.

### Dependency versions (2.4.6)

Spark 2.4.6 upgrades `netty-all` to `4.1.47.Final`, Janino to `3.0.16`, and Snappy to `1.1.7.5`. The Kinesis client upgrade requires `aws-java-sdk-sts` `1.11.655`.

### Direct ASM dependency removed (0.9.1)

Spark drops its direct dependency on ASM. If your application uses ASM directly, declare it in your application’s dependencies. [SPARK-782](https://issues.apache.org/jira/browse/SPARK-782)

### Ganglia metrics dependency (0.9.1)

The default Spark build omits `metrics-ganglia`. Deployments using the Ganglia metrics sink must supply that dependency explicitly. [SPARK-1167](https://issues.apache.org/jira/browse/SPARK-1167)

### Hadoop cloud storage dependencies (4.2.0)

The Hadoop client artifacts move to `3.5.0`, and `hadoop-gcp` `3.5.0` is added while the bundled `gcs-connector` is removed. Deployments that override Spark’s cloud-storage dependencies should check which GCS artifact they supply.

### Hadoop support floor (2.0.0)

Spark drops support for Hadoop 2.1 and earlier.

### Ivy dependency version (3.2.4)

Spark uses Apache Ivy `2.5.1` to resolve package dependencies. [SPARK-41030](https://issues.apache.org/jira/browse/SPARK-41030)

### Java 7 and Python 2.6 deprecation (2.0.0)

Spark 2.0 deprecates Java 7 and Python 2.6.

### Java 8 lambdas (1.0.0)

Spark's Java API accepts Java 8 lambdas for Spark callbacks. Some pre-1.0 Java code needs source changes when upgrading. [Spark migration guide](https://spark.apache.org/docs/latest/programming-guide.html#migrating-from-pre-10-versions-of-spark)

### Java and R runtime support (4.2.0)

Spark builds and runs on Java 25, including with SparkR, and its Kubernetes image uses a `25-jre` base. SparkR drops support for R 3.x.

### JDK 8 `jmap` discovery (3.5.8)

Spark prefers the JDK directory specified by `JAVA_HOME` when looking for `jmap` on JDK 8.

### JDK Cleaner access on Java 9 and later (3.3.4)

Spark's Java 9+ options open `jdk.internal.ref` for access to the JDK's Cleaner. Include `--add-opens=java.base/jdk.internal.ref=ALL-UNNAMED` when supplying the JVM options for a direct launch. [SPARK-45508](https://issues.apache.org/jira/browse/SPARK-45508)

### Jetty dependency isolation (1.3.0)

Spark shades its Jetty dependency, so applications can bring their own Jetty version without sharing Spark's Jetty classes. [SPARK-3996](https://issues.apache.org/jira/browse/SPARK-3996)

### Kafka and ORC dependency versions (4.0.1)

Spark's Kafka integration uses Kafka `3.9.1`. Its ORC integration uses ORC `2.1.3` and ORC Format `1.1.1`.

### Kryo version (2.0.0)

Spark ships Kryo 3.0. Build custom Kryo serializers against that version.

### Linking against a Hadoop version (0.8.0)

Add a `hadoop-client` dependency at the Hadoop version your application needs. The same published `spark-core` artifact can be used across Hadoop versions. [Linking with Spark](http://spark.incubator.apache.org/docs/0.8.0/scala-programming-guide.html#linking-with-spark)

### ORC and Jetty dependencies (3.5.7)

Spark 3.5.7 uses ORC `1.9.7` and Jetty `9.4.58.v20250814`.

### ORC dependency (3.5.6)

Spark 3.5.6 bundles ORC `1.9.6`.

### Prebuilt Hadoop packages (0.7.2)

Spark 0.7.2 shipped separate prebuilt packages for Hadoop 1 / CDH3 and for CDH4.

### Prebuilt package for CDH5 and HDP2 (0.9.2)

For CDH5 or HDP2, use the Hadoop 2 prebuilt package, `spark-0.9.2-bin-hadoop2.tgz`.

### Runtime requirements (2.2.0)

Use Java 8 and Hadoop 2.6 or later. PySpark drops support for Python 2.6.

### Scala 2.10 requirement (0.9.0)

Rebuild Scala applications against Scala 2.10 when upgrading from Spark 0.8. Scala 2.9 was the previous requirement.

### Scala 2.12 runtime requirements (2.4.1)

Scala 2.12 support is generally available in Spark 2.4.1. The Scala 2.12 build uses Scala 2.12.8 and requires a recent Java 8 release. [SPARK-26266](https://issues.apache.org/jira/browse/SPARK-26266)

### Scala discovery on Debian (0.6.1)

Spark can locate Scala installations on Debian distributions.

### Scala version in prebuilt distributions

**2.4.2.** Spark 2.4.2's prebuilt distributions use Scala 2.12. Scala 2.11 support is deprecated, with Scala 2.11 artifacts still published in Maven Central and Scala 2.11 builds still possible from source.

**2.4.3.** Spark 2.4.3 prebuilt binaries return to Scala 2.11, so use Scala 2.11 builds of your application and its Scala dependencies with those binaries. Maven Central still carries Spark artifacts for both Scala 2.11 and 2.12, and you can build a Scala 2.12 distribution from source.

### Startup on Java 9 and later (3.1.3)

Spark fixes a startup failure that raised `InaccessibleObjectException` on Java 9 and later. [SPARK-36704](https://issues.apache.org/jira/browse/SPARK-36704)
