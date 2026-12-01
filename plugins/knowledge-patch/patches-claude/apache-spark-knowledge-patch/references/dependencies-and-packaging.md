# Dependencies, runtimes, and packaging

Guidance is grouped by task. Each attribution identifies the source batch for that behavior.

## Contents

- [Python, pandas, NumPy, and Arrow requirements](#python-pandas-numpy-and-arrow-requirements)
- [Java, Scala, R, and container runtimes](#java-scala-r-and-container-runtimes)
- [Builds, artifacts, packages, and release tooling](#builds-artifacts-packages-and-release-tooling)
- [Hadoop, Hive, and connector compatibility](#hadoop-hive-and-connector-compatibility)
- [Bundled libraries and dependency versions](#bundled-libraries-and-dependency-versions)

## Python, pandas, NumPy, and Arrow requirements

### Arrow JVM option on JDK 9 or later

*Attribution: `3.0.0`.*

Supply `-Dio.netty.tryReflectionSetAccessible=true` to JVMs that use Arrow on JDK 9 or later. [SPARK-29923](https://issues.apache.org/jira/browse/SPARK-29923)

### Default Python for Kubernetes

*Attribution: `3.0.0`.*

PySpark's Kubernetes bindings use Python 3 by default. [SPARK-24516](https://issues.apache.org/jira/browse/SPARK-24516)

### Java 7 and Python 2.6 deprecation

*Attribution: `2.0.0`.*

Spark 2.0 deprecates Java 7 and Python 2.6.

### NumPy compatibility

*Attribution: `3.4.4`.*

PySpark workloads that use NumPy require `numpy>=1.15,<2`. Install a compatible version with `python -m pip install "numpy>=1.15,<2"`. [SPARK-48710](https://issues.apache.org/jira/browse/SPARK-48710)

### NumPy minimum version

*Attribution: `1.0.0`.*

The PySpark NumPy minimum drops from 1.7 to 1.4.

*Attribution: `4.1.0-update-2`.*

PySpark's minimum NumPy version is `1.22`. [SPARK-52844](https://issues.apache.org/jira/browse/SPARK-52844)

### pandas conversion requirements

*Attribution: `2.3.0`.*

PySpark requires pandas 0.19.2 or newer for conversions such as `toPandas()` and `createDataFrame()` from a pandas DataFrame. Timestamp conversions now honor the Spark SQL session time zone.

### Py4J compatibility

*Attribution: `3.5.8`.*

PySpark accepts the dependency requirement `py4j>=0.10.9.7,<0.10.9.10`.

### PyArrow minimum version

*Attribution: `4.2-migration`.*

The minimum supported PyArrow version for PySpark is now `18.0.0`.

### PyArrow version cap

*Attribution: `3.5.2`.*

PySpark 3.5.2 requires `pyarrow<13.0.0` for workloads that use PyArrow. To install a compatible version, run `python -m pip install "pyarrow<13.0.0"`. [SPARK-47432](https://issues.apache.org/jira/browse/SPARK-47432)

### PyPI preview versions

*Attribution: `4.0.1`.*

Use the `X.Y.Z.dev1` version form when pinning the first PySpark preview on PyPI. The `pyspark-client` package also supports preview uploads.

### PyPy support

*Attribution: `4.2-migration`.*

Spark 4.2 drops official PyPy support. Run PySpark on CPython.

### PySpark Connect Protobuf packaging

*Attribution: `3.5.2`.*

The PySpark distribution includes `pyspark.sql.connect.protobuf`, which provides the generated Protobuf bindings for the Connect client. [SPARK-47762](https://issues.apache.org/jira/browse/SPARK-47762)

### PySpark installation from PyPI

*Attribution: `2.2.0`.*

Spark 2.2 is available as a Python package. To install this release, run `pip install pyspark==2.2.0`.

### PySpark pandas and PyArrow minimum versions

*Attribution: `4.1-migration`.*

The minimum supported versions for PySpark are pandas `2.2.0` and PyArrow `15.0.0`.

### PySpark runtime requirements

*Attribution: `3.3.0`.*

PySpark drops Python 3.6 support and raises the minimum supported pandas version to 1.0.5. [SPARK-36977](https://issues.apache.org/jira/browse/SPARK-36977), [SPARK-37465](https://issues.apache.org/jira/browse/SPARK-37465)

### Python 3 support in Spark 1.4

*Attribution: `news`.*

Spark 1.4 is the first release to support running PySpark on both Python 2 and Python 3. [Spark news archive](https://spark.apache.org/news/index.html)

### Python runtime compatibility

*Attribution: `4.1.0`.*

PySpark requires Python 3.10 or later. Python 3.14 is supported in Spark Classic, `pyspark-client`, and `pyspark-connect`.

### Python runtime requirements

*Attribution: `2026-10-apache-spark-release-notes`.*

Spark 4.3 drops Python 3.10 support and raises the minimum NumPy version to `1.23.2`.


## Java, Scala, R, and container runtimes

### Arrow 1.0.0 support in SparkR

*Attribution: `3.0.1`.*

SparkR supports version 1.0.0 of the Arrow R package. [SPARK-32451](https://issues.apache.org/jira/browse/SPARK-32451)

### Binary distribution with a Java runtime

*Attribution: `0.8.0`.*

Spark can be packaged as a binary distribution that requires only a Java runtime on the cluster machines.

### Bundled Scala and Hadoop versions

*Attribution: `4.1.0-update-2`.*

Spark 4.1.0 bundles Scala `2.13.17` and Hadoop client artifacts at `3.4.2`. [SPARK-53585](https://issues.apache.org/jira/browse/SPARK-53585), [Release dependency changes](https://spark.apache.org/releases/spark-release-4.1.0.html#version-upgrade-of-java-and-scala-libraries)

### Default Scala build version

*Attribution: `0.5.1`.*

Spark builds against Scala 2.9.2 by default.

### Docker image manifests

*Attribution: `3.2.4`.*

Spark's `docker-image-tool.sh` publishes images without OCI manifests, which matters for registries and deployment tools that expect Docker manifests. [SPARK-42462](https://issues.apache.org/jira/browse/SPARK-42462)

### Java 17 Docker base image

*Attribution: `3.4.4`.*

Spark's Java 17 Docker build uses the `17-jammy` base tag to avoid pulling in Python 3.12. [SPARK-49005](https://issues.apache.org/jira/browse/SPARK-49005)

### Java 17 Kubernetes image

*Attribution: `3.5.2`.*

The Kubernetes Dockerfile uses a full Java 17 JDK base image. [SPARK-47636](https://issues.apache.org/jira/browse/SPARK-47636)

### Java and R runtime support

*Attribution: `4.2.0`.*

Spark builds and runs on Java 25, including with SparkR, and its Kubernetes image uses a `25-jre` base. SparkR drops support for R 3.x.

### Java in the Kubernetes image

*Attribution: `4.0.0`.*

Spark’s Kubernetes Dockerfile uses a Java 21 JRE. Check custom image layers and JVM flags against Java 21 when rebuilding on the supplied image.

### JDK 8 `jmap` discovery

*Attribution: `3.5.8`.*

Spark prefers the JDK directory specified by `JAVA_HOME` when looking for `jmap` on JDK 8.

### JDK Cleaner access on Java 9 and later

*Attribution: `3.3.4`.*

Spark's Java 9+ options open `jdk.internal.ref` for access to the JDK's Cleaner. Include `--add-opens=java.base/jdk.internal.ref=ALL-UNNAMED` when supplying the JVM options for a direct launch. [SPARK-45508](https://issues.apache.org/jira/browse/SPARK-45508)

### Kafka version and Scala compatibility

*Attribution: `1.4.0`.*

The Spark Streaming Kafka integration supports Kafka `0.8.2.1` and Scala `2.11` builds. [SPARK-2808](https://issues.apache.org/jira/browse/SPARK-2808)

### Minimum R version

*Attribution: `3.0.1`.*

SparkR requires R 3.5 or later. [SPARK-32073](https://issues.apache.org/jira/browse/SPARK-32073)

### Runtime requirements

*Attribution: `2.2.0`.*

Use Java 8 and Hadoop 2.6 or later. PySpark drops support for Python 2.6.

### Scala 2.10 requirement

*Attribution: `0.9.0`.*

Rebuild Scala applications against Scala 2.10 when upgrading from Spark 0.8. Scala 2.9 was the previous requirement.

### Scala 2.10 support removed

*Attribution: `2.3.0`.*

Spark drops Scala 2.10 support. Use a supported Scala binary version for both the application and its dependencies when upgrading.

### Scala 2.11 builds

*Attribution: `1.2.0`.*

Spark can now be built for Scala 2.11. [Spark 1.2 Scala 2.11 build guide](https://spark.apache.org/docs/1.2.0/building-spark.html#building-for-scala-211)

### Scala 2.12 runtime requirements

*Attribution: `2.4.1`.*

Scala 2.12 support is generally available in Spark 2.4.1. The Scala 2.12 build uses Scala 2.12.8 and requires a recent Java 8 release. [SPARK-26266](https://issues.apache.org/jira/browse/SPARK-26266)

### Scala 2.9 builds

*Attribution: `0.3`.*

Spark 0.3 adds a Scala 2.9 build and still ships a separate Scala 2.8 build. Choose the build matching your Scala version. [Scala 2.9 build](https://github.com/mesos/spark/tarball/0.3-scala-2.9) · [Scala 2.8 build](https://github.com/mesos/spark/tarball/0.3-scala-2.8)

### Scala 2.9.3 builds

*Attribution: `0.7.2`.*

Spark 0.7.2 builds against Scala 2.9.3. Use that version when building Scala applications against this release.

### Scala discovery on Debian

*Attribution: `0.6.1`.*

Spark can locate Scala installations on Debian distributions.

### Scala lint failures

*Attribution: `3.5.5-update-2`.*

`lint-scala` now fails when `scalastyle` reports errors, so CI can detect lint failures from the command’s exit status. [SPARK-50784](https://issues.apache.org/jira/browse/SPARK-50784)

### Scala package and Maven group

*Attribution: `0.8.0`.*

When upgrading from Spark 0.7, move Spark imports and the Spark Maven group to `org.apache.spark`. The Scala `RDD` class now lives in the `rdd` subpackage.

```scala
import org.apache.spark.SparkContext
import org.apache.spark.rdd.RDD
```

### Scala version in prebuilt distributions

*Attribution: `2.4.2`.*

Spark 2.4.2's prebuilt distributions use Scala 2.12. Scala 2.11 support is deprecated, with Scala 2.11 artifacts still published in Maven Central and Scala 2.11 builds still possible from source.

*Attribution: `2.4.3`.*

Spark 2.4.3 prebuilt binaries return to Scala 2.11, so use Scala 2.11 builds of your application and its Scala dependencies with those binaries. Maven Central still carries Spark artifacts for both Scala 2.11 and 2.12, and you can build a Scala 2.12 distribution from source.

### Spark Docker image defaults

*Attribution: `2026-10-apache-spark-release-notes`.*

Spark Docker images now use Eclipse Temurin on Ubuntu 26.04 with Python 3.14. The images also support opt-in `jemalloc`.

### Spark packages at SparkR initialization

*Attribution: `1.4.1`.*

Pass Maven coordinates via `sparkPackages` in `sparkR.init()` to load Spark packages when the R application starts. [SPARK-8506](https://issues.apache.org/jira/browse/SPARK-8506)

### SparkR Arrow version floor

*Attribution: `3.1.1`.*

SparkR’s Arrow integration requires version 1.0.0 or newer of the R `arrow` package. [SPARK-32452](https://issues.apache.org/jira/browse/SPARK-32452)

### SparkR distribution

*Attribution: `1.4.0`.*

Spark 1.4 packages SparkR, which gives R programs access to distributed DataFrames, Spark's input and output formats, and Spark SQL. [Spark 1.4 R programming guide](https://spark.apache.org/docs/1.4.0/sparkr.html)

### SparkR runtime requirements

*Attribution: `4.0.0-update-2`.*

SparkR requires at least Java 17. When using Arrow with SparkR, install version 10.0.0 or later of the R `arrow` package. [SPARK-45284](https://issues.apache.org/jira/browse/SPARK-45284), [SPARK-47923](https://issues.apache.org/jira/browse/SPARK-47923)

### Standalone SparkR installation

*Attribution: `2.1.0`.*

The Spark 2.1 release builds a separately installable SparkR package.

### Startup on Java 9 and later

*Attribution: `3.1.3`.*

Spark fixes a startup failure that raised `InaccessibleObjectException` on Java 9 and later. [SPARK-36704](https://issues.apache.org/jira/browse/SPARK-36704)


## Builds, artifacts, packages, and release tooling

### Archive extraction at submission

*Attribution: `3.1.1`.*

`spark-submit --archives env.tar.gz#environment app.py` distributes the archive and unpacks it into `environment` in the executor working directory. [SPARK-33530](https://issues.apache.org/jira/browse/SPARK-33530), [SPARK-33615](https://issues.apache.org/jira/browse/SPARK-33615)

### Building against Hadoop 2

*Attribution: `0.5.2`.*

Spark 0.5.2 can compile against Hadoop 2 distributions. In `project/SparkBuild.scala`, set both `HADOOP_VERSION` and `HADOOP_MAJOR_VERSION` to match your target Hadoop distribution, then recompile Spark.

### Building from source

*Attribution: `0.8.0`.*

Run the `assembly` task to build Spark.

```sh
sbt/sbt assembly
```

### Building Spark Streaming

*Attribution: `0.7.3`.*

Spark Streaming builds can proceed when the Twitter4J repository is unreachable.

### Checkstyle in source builds

*Attribution: `3.5.8`.*

Set `NOLINT_ON_COMPILE=true` in the build environment to skip Checkstyle during compilation.

### Checksum verification without `shasum`

*Attribution: `3.0.3`.*

Spark skips the checksum check when `shasum` is unavailable. Keep `shasum` installed on hosts that rely on this check. [SPARK-35463](https://issues.apache.org/jira/browse/SPARK-35463)

### Dependency and build versions

*Attribution: `3.2.1`.*

Spark 3.2.1 upgrades Parquet to `1.12.2`, ORC to `1.6.12`, and `dev.ludovic.netlib` to `2.2.1`. The sbt build uses `1.5.7`. [SPARK-37113](https://issues.apache.org/jira/browse/SPARK-37113), [SPARK-37238](https://issues.apache.org/jira/browse/SPARK-37238), [SPARK-37534](https://issues.apache.org/jira/browse/SPARK-37534), [SPARK-37656](https://issues.apache.org/jira/browse/SPARK-37656)

### `description_file` key spelling

*Attribution: `3.5.6`.*

Use `description_file` in place of `description-file`.

### EC2 script branch pointer

*Attribution: `1.4.0`.*

The `spark-ec2` script in Spark 1.4.0 points to the wrong branch. [SPARK-8310](https://issues.apache.org/jira/browse/SPARK-8310)

### GraphX in Maven assemblies

*Attribution: `0.9.1`.*

The Spark assembly JAR produced by a Maven build now includes GraphX.

### Hadoop 2 builds on the Spark 0.6 branch

*Attribution: `news`.*

Spark 0.6.1 supports building from source against Hadoop 2 distributions. [Spark news archive](https://spark.apache.org/news/index.html)

### Hive LLAP scope in source builds

*Attribution: `3.5.5-update-2`.*

Spark’s root Maven POM uses `hive.llap.scope` to set the scope of `hive-llap-common`. For example, pass `-Dhive.llap.scope=provided` to Maven to use `provided` scope. [SPARK-51039](https://issues.apache.org/jira/browse/SPARK-51039)

### Hive metastore JARs on HDFS

*Attribution: `3.1.1`.*

Spark can load Hive metastore client JARs from HDFS. Set `spark.sql.hive.metastore.jars=path` and `spark.sql.hive.metastore.jars.path=hdfs:///apps/hive/lib/*.jar`. [SPARK-32852](https://issues.apache.org/jira/browse/SPARK-32852)

### Installing R packages on workers

*Attribution: `2.1.0`.*

Use `spark.addFile` to distribute a third-party R package archive to workers for installation. [SPARK-17577](https://issues.apache.org/jira/browse/SPARK-17577)

### Ivy user directory

*Attribution: `4.0-migration`.*

Spark resolves packages using `~/.ivy2.5.2` as its default Ivy user directory. Set `spark.jars.ivy=~/.ivy2` to reuse the previous directory.

### JVM memory for SBT builds

*Attribution: `3.3.2`.*

`build/sbt` honors a JVM memory override in `SBT_OPTS`. For example, run `SBT_OPTS="-Xmx4g" build/sbt compile` to build with a 4 GiB maximum heap. [SPARK-42201](https://issues.apache.org/jira/browse/SPARK-42201)

### Maven and Okio versions

*Attribution: `3.4.4`.*

Spark's build uses Maven `3.8.8`, and its Okio dependency is `1.17.6`. [SPARK-43394](https://issues.apache.org/jira/browse/SPARK-43394), [SPARK-45590](https://issues.apache.org/jira/browse/SPARK-45590)

### Maven artifacts for REPL and YARN

*Attribution: `1.2.1`.*

The Spark REPL and YARN artifacts are published to Maven for 1.2.1, so projects can resolve these dependencies through Maven. [SPARK-5289](https://issues.apache.org/jira/browse/SPARK-5289)

### Maven build profiles

*Attribution: `0.7.0`.*

Use the Maven profile `-Phadoop1` or `-Phadoop2` to choose a Hadoop major version when building Spark. Build a Debian package for Hadoop 1 with the `deb` profile.

```sh
mvn -Phadoop1,deb install
```

### Maven dependency management

*Attribution: `0.3`.*

Spark builds fetch dependencies through Maven and can publish Maven artifacts for downstream builds.

### Maven version for source builds

*Attribution: `3.5.2`.*

Spark's source build uses Maven `3.9.6`. [SPARK-46335](https://issues.apache.org/jira/browse/SPARK-46335)

### Nexus token for release finalization

*Attribution: `3.5.8-update-2`.*

Set `ASF_NEXUS_TOKEN` when finalizing a Spark release candidate. The release tooling uses it to release and drop the Nexus staging repository. [SPARK-54982](https://issues.apache.org/jira/browse/SPARK-54982)

### Prebuilt Hadoop packages

*Attribution: `0.7.2`.*

Spark 0.7.2 shipped separate prebuilt packages for Hadoop 1 / CDH3 and for CDH4.

### Prebuilt package for CDH5 and HDP2

*Attribution: `0.9.2`.*

For CDH5 or HDP2, use the Hadoop 2 prebuilt package, `spark-0.9.2-bin-hadoop2.tgz`.

### Preview release finalization

*Attribution: `4.0.1-update-2`.*

The release build script accepts preview releases in its finalization step. [SPARK-52584](https://issues.apache.org/jira/browse/SPARK-52584)

### Recompiling Spark 0.5 applications

*Attribution: `0.6.0`.*

Spark 0.5 application source is compatible with 0.6, and upgrading requires recompiling the application against Spark 0.6.

### Recovery from corrupted local Maven artifacts

*Attribution: `3.4.3`.*

When Spark encounters a corrupt artifact in the local Maven repository while resolving packages, it retries resolution with that repository excluded. [SPARK-46400](https://issues.apache.org/jira/browse/SPARK-46400)

### Release documentation location

*Attribution: `4.0.1-update-2`.*

Look in the release directory for that version's Spark documentation. [SPARK-52324](https://issues.apache.org/jira/browse/SPARK-52324)

### Release mirror cleanup

*Attribution: `4.0.1-update-2`.*

The release tooling automatically removes old releases from the mirror. [SPARK-52454](https://issues.apache.org/jira/browse/SPARK-52454)

### Release-candidate vote email

*Attribution: `4.0.1-update-2`.*

The release tooling sends the release-candidate vote email automatically. [SPARK-52421](https://issues.apache.org/jira/browse/SPARK-52421)

### Script locations

*Attribution: `0.9.0`.*

Update launch paths to `bin/spark-shell` and `bin/pyspark`. Standalone cluster start and stop scripts now live in `sbin`.

### Source-build JAR collection

*Attribution: `4.0.1`.*

Run `NO_PROVIDED_SPARK_JARS=1 sbt package` to skip collecting `spark-avro.jar` and `spark-protobuf.jar` in a source build.

### Spark Core on Maven Central

*Attribution: `0.5.1`.*

Add this dependency to your POM to use the published Spark Core JAR.

```xml
<dependency>
  <groupId>org.spark-project</groupId>
  <artifactId>spark-core_2.9.2</artifactId>
  <version>0.5.1</version>
</dependency>
```

### Spark Packages repository

*Attribution: `3.0.3`.*

The Spark Packages resolver used by `spark-submit --packages` moves from Bintray to the replacement Spark Packages repository service. [SPARK-35227](https://issues.apache.org/jira/browse/SPARK-35227)

### Spark session extension discovery

*Attribution: `3.2.0`.*

An extension JAR can register a `SparkSessionExtensionsProvider` through Java's service loader. Put the implementation's fully qualified class name in `META-INF/services/org.apache.spark.sql.SparkSessionExtensionsProvider` in the JAR. [SPARK-35380](https://issues.apache.org/jira/browse/SPARK-35380)

### Spark shell startup script

*Attribution: `0.9.0`.*

Use `-i` to run a Scala script when the Spark shell starts.

```sh
bin/spark-shell -i init.scala
```

### SQL builds without Hive

*Attribution: `2.0.0`.*

Builds without Hive support can use the native SQL parser and DDL. Hive connectivity, Hive UDFs, and script transforms still require Hive support.

### SQL session archives

*Attribution: `3.2.0`.*

Run `ADD ARCHIVE '/tmp/env.zip' '/tmp/config.zip'` to register archives in a SQL session and `LIST ARCHIVES` to list them. `ADD FILE` and `ADD JAR` also accept multiple space-separated paths. [SPARK-34603](https://issues.apache.org/jira/browse/SPARK-34603), [SPARK-35105](https://issues.apache.org/jira/browse/SPARK-35105)

### Windows JAR paths

*Attribution: `0.7.3`.*

Spark now accepts Windows paths with backslashes when adding JARs.

### Windows run scripts

*Attribution: `0.6.0`.*

Spark 0.6.0 includes scripts for running Spark on Windows.

### YARN external shuffle service packaging

*Attribution: `4.0.1`.*

The YARN external shuffle service JAR includes `scala-library`, so it carries the Scala runtime needed by the service.


## Hadoop, Hive, and connector compatibility

### Default Hadoop dependency

*Attribution: `0.7.0`.*

Spark 0.7.0 defaults to Hadoop 1.0.4.

### Default Hadoop version

*Attribution: `3.1.1`.*

The default Spark distribution uses Hadoop 3.2.0. [SPARK-32058](https://issues.apache.org/jira/browse/SPARK-32058)

*Attribution: `3.2.0`.*

The default Spark distribution uses Hadoop 3.3.1. [SPARK-29250](https://issues.apache.org/jira/browse/SPARK-29250)

### Hadoop cloud storage dependencies

*Attribution: `4.2.0`.*

The Hadoop client artifacts move to `3.5.0`, and `hadoop-gcp` `3.5.0` is added while the bundled `gcs-connector` is removed. Deployments that override Spark’s cloud-storage dependencies should check which GCS artifact they supply.

### Hadoop support floor

*Attribution: `2.0.0`.*

Spark drops support for Hadoop 2.1 and earlier.

### Hive execution and metastore versions

*Attribution: `3.0.0`.*

Spark's bundled Hive execution libraries move to 2.3.7. Spark SQL can also connect to external Hive 3.0 and 3.1 metastores. [SPARK-31381](https://issues.apache.org/jira/browse/SPARK-31381), [SPARK-27970](https://issues.apache.org/jira/browse/SPARK-27970), [SPARK-24360](https://issues.apache.org/jira/browse/SPARK-24360)

### Hive metastore and LLAP dependency

*Attribution: `4.0-migration`.*

Spark requires Hive metastore 2.0.0 or later and removes its bundled `hive-llap-common` dependency. Add the `hive-llap-common` JAR to the classpath if your application relies on it.

### Kafka and ORC dependency versions

*Attribution: `4.0.1`.*

Spark's Kafka integration uses Kafka `3.9.1`. Its ORC integration uses ORC `2.1.3` and ORC Format `1.1.1`.

### Linking against a Hadoop version

*Attribution: `0.8.0`.*

Add a `hadoop-client` dependency at the Hadoop version your application needs. The same published `spark-core` artifact can be used across Hadoop versions. [Linking with Spark](http://spark.incubator.apache.org/docs/0.8.0/scala-programming-guide.html#linking-with-spark)

### S3N signing after the SDK upgrade

*Attribution: `3.0.0`.*

On Hadoop 2.7.3, the SDK upgrade to 1.11.655 can cause HTTP 403 responses for S3N paths containing `+` or for requests signed with Signature V2. Configure Signature V4 and the bucket endpoint, or switch the path to `s3a://`. [SPARK-30968](https://issues.apache.org/jira/browse/SPARK-30968)

### Streaming connector dependencies

*Attribution: `0.9.0`.*

Add separate Maven modules for your Spark Streaming inputs, such as Twitter, Kafka, and Flume.

### YARN classpath with bundled Hadoop

*Attribution: `3.1.1`.*

On YARN, the distribution that bundles Hadoop leaves the cluster’s Hadoop classpath out by default. To include it, submit with `--conf spark.yarn.populateHadoopClasspath=true`. [SPARK-31960](https://issues.apache.org/jira/browse/SPARK-31960)


## Bundled libraries and dependency versions

### Akka dependency

*Attribution: `2.0.0`.*

Spark drops its Akka dependency. Applications that use Akka should declare their own version.

### Avro dependency

*Attribution: `3.5.5`.*

Spark 3.5.5 uses Avro `1.11.4`.

### Bundled dependency versions

*Attribution: `3.5.8`.*

Spark 3.5.8 bundles Avro `1.11.5`, Jersey `2.47`, and ORC `1.9.8`.

*Attribution: `2.4.8`.*

The release includes `zstd-jni` `1.4.4-3`, `commons-compress` `1.20`, and `snappy-java` `1.1.8.2`. [SPARK-30228](https://issues.apache.org/jira/browse/SPARK-30228), [SPARK-33405](https://issues.apache.org/jira/browse/SPARK-33405), [SPARK-33725](https://issues.apache.org/jira/browse/SPARK-33725)

*Attribution: `3.0.2`.*

Spark 3.0.2 bundles `commons-crypto` 1.1.0 and Jetty 9.4.34. The release notes list the upgrade to Jetty 9.4.36 as outstanding. [SPARK-32691](https://issues.apache.org/jira/browse/SPARK-32691), [SPARK-33831](https://issues.apache.org/jira/browse/SPARK-33831), [SPARK-34449](https://issues.apache.org/jira/browse/SPARK-34449)

*Attribution: `3.1.3`.*

Spark 3.1.3 upgrades ORC to `1.5.13` and `commons-compress` to `1.21`. [SPARK-36734](https://issues.apache.org/jira/browse/SPARK-36734), [SPARK-36129](https://issues.apache.org/jira/browse/SPARK-36129)

*Attribution: `3.2.2`.*

Spark 3.2.2 upgrades Kafka to `2.8.1`, Jetty to `9.4.44`, Py4J to `0.10.9.5`, ORC to `1.6.14`, and Xerces Java to `2.12.2`. [SPARK-36808](https://issues.apache.org/jira/browse/SPARK-36808), [SPARK-37934](https://issues.apache.org/jira/browse/SPARK-37934), [SPARK-38563](https://issues.apache.org/jira/browse/SPARK-38563), [SPARK-38905](https://issues.apache.org/jira/browse/SPARK-38905), [SPARK-39183](https://issues.apache.org/jira/browse/SPARK-39183)

*Attribution: `3.3.1`.*

Spark 3.3.1 bundles Jersey `2.36`, ORC `1.7.6`, Jetty `9.4.48.v20220622`, and Jackson `2.13.4`, with `jackson-databind` at `2.13.4.1`. [SPARK-39947](https://issues.apache.org/jira/browse/SPARK-39947), [SPARK-40134](https://issues.apache.org/jira/browse/SPARK-40134), [SPARK-39725](https://issues.apache.org/jira/browse/SPARK-39725), [SPARK-40326](https://issues.apache.org/jira/browse/SPARK-40326), [SPARK-40782](https://issues.apache.org/jira/browse/SPARK-40782)

*Attribution: `3.3.2`.*

This release upgrades Jackson Databind to `2.13.4.2`, `org.tukaani:xz` to `1.9`, and ORC to `1.7.8`. [SPARK-40886](https://issues.apache.org/jira/browse/SPARK-40886), [SPARK-41031](https://issues.apache.org/jira/browse/SPARK-41031), [SPARK-42179](https://issues.apache.org/jira/browse/SPARK-42179)

*Attribution: `3.4.1`.*

The release bundles `snappy-java` `1.1.10.1`, `cloudpickle` `2.2.1`, and ORC `1.8.4`. [SPARK-44070](https://issues.apache.org/jira/browse/SPARK-44070), [SPARK-43949](https://issues.apache.org/jira/browse/SPARK-43949), [SPARK-44053](https://issues.apache.org/jira/browse/SPARK-44053)

*Attribution: `3.4.2`.*

Spark bundles `snappy-java` `1.1.10.3` and ORC `1.8.6`. [SPARK-44513](https://issues.apache.org/jira/browse/SPARK-44513), [SPARK-45884](https://issues.apache.org/jira/browse/SPARK-45884)

*Attribution: `3.4.3`.*

Spark bundles `snappy-java` `1.1.10.5`, Jetty `9.4.54.v20240208`, and ORC `1.8.7`. [SPARK-45445](https://issues.apache.org/jira/browse/SPARK-45445), [SPARK-47428](https://issues.apache.org/jira/browse/SPARK-47428), [SPARK-47844](https://issues.apache.org/jira/browse/SPARK-47844)

*Attribution: `3.5.1`.*

Spark 3.5.1 upgrades `aircompressor` to `0.26` and ORC to `1.9.2`. [Dependency changes](sources/apache-spark-3.5.1-releases.md#dependency-changes)

*Attribution: `3.5.4`.*

Spark 3.5.4 bundles Jetty `9.4.56.v20240826` and ORC `1.9.5`. [Dependency changes](sources/apache-spark-3.5.4-releases.md#dependency-changes)

### Bundled Jetty version

*Attribution: `3.0.3`.*

Spark bundles Jetty 9.4.40 to address an `ERR_CONNECTION_RESET` issue. [SPARK-35210](https://issues.apache.org/jira/browse/SPARK-35210)

### Bundled ORC and Aircompressor versions

*Attribution: `3.5.2`.*

Spark 3.5.2 bundles ORC `1.9.4` and `aircompressor` `0.27`. [SPARK-48920](https://issues.apache.org/jira/browse/SPARK-48920), [SPARK-48494](https://issues.apache.org/jira/browse/SPARK-48494)

### Bundled ORC version

*Attribution: `3.3.4`.*

Spark 3.3.4 upgrades ORC to `1.7.10`. [SPARK-45885](https://issues.apache.org/jira/browse/SPARK-45885)

### Commons Text dependency

*Attribution: `3.2.3`.*

Spark 3.2.3 upgrades Commons Text to `1.10`. [SPARK-40801](https://issues.apache.org/jira/browse/SPARK-40801)

### Dependencies already on workers

*Attribution: `0.8.1`.*

Use a `local://` URI for a dependency JAR at an existing path on the workers, for example `local:///opt/spark/lib/example.jar`.

### Dependency versions

*Attribution: `2.4.6`.*

Spark 2.4.6 upgrades `netty-all` to `4.1.47.Final`, Janino to `3.0.16`, and Snappy to `1.1.7.5`. The Kinesis client upgrade requires `aws-java-sdk-sts` `1.11.655`.

### Direct ASM dependency removed

*Attribution: `0.9.1`.*

Spark drops its direct dependency on ASM. If your application uses ASM directly, declare it in your application’s dependencies. [SPARK-782](https://issues.apache.org/jira/browse/SPARK-782)

### Ganglia metrics dependency

*Attribution: `0.9.1`.*

The default Spark build omits `metrics-ganglia`. Deployments using the Ganglia metrics sink must supply that dependency explicitly. [SPARK-1167](https://issues.apache.org/jira/browse/SPARK-1167)

### Ivy dependency version

*Attribution: `3.2.4`.*

Spark uses Apache Ivy `2.5.1` to resolve package dependencies. [SPARK-41030](https://issues.apache.org/jira/browse/SPARK-41030)

### Jetty dependency isolation

*Attribution: `1.3.0`.*

Spark shades its Jetty dependency, so applications can bring their own Jetty version without sharing Spark's Jetty classes. [SPARK-3996](https://issues.apache.org/jira/browse/SPARK-3996)

### Kryo version

*Attribution: `2.0.0`.*

Spark ships Kryo 3.0. Build custom Kryo serializers against that version.

### MLlib native linear algebra dependencies

*Attribution: `3.2.0`.*

Spark replaces the `com.github.fommil.netlib` dependencies with `dev.ludovic.netlib` 2.0. Update classpath overrides that target the old Netlib artifacts. [SPARK-35295](https://issues.apache.org/jira/browse/SPARK-35295)

### MySQL JDBC driver

*Attribution: `3.5.2`.*

Spark's MySQL integration switches to MySQL Connector/J. [SPARK-47537](https://issues.apache.org/jira/browse/SPARK-47537)

### ORC and Jetty dependencies

*Attribution: `3.5.7`.*

Spark 3.5.7 uses ORC `1.9.7` and Jetty `9.4.58.v20250814`.

### ORC dependency

*Attribution: `3.5.6`.*

Spark 3.5.6 bundles ORC `1.9.6`.

### Tachyon in distribution tarballs

*Attribution: `0.9.1`.*

When building a Spark distribution tarball, you can bundle Tachyon so both ship in the same archive.
