# Operations, Security, and Observability

- [Kubernetes deployment and resources](#kubernetes-deployment-and-resources)
- [Logs, metrics, UI, and History Server](#logs-metrics-ui-and-history-server)
- [Mesos, EC2, and other deployment environments](#mesos-ec2-and-other-deployment-environments)
- [Scheduling, executors, shuffle, and storage](#scheduling-executors-shuffle-and-storage)
- [Security, authentication, and redaction](#security-authentication-and-redaction)
- [Standalone services and REST interfaces](#standalone-services-and-rest-interfaces)
- [Submission, launchers, and shells](#submission-launchers-and-shells)
- [YARN deployment and resources](#yarn-deployment-and-resources)

## Kubernetes deployment and resources

### Block manager port on Kubernetes (3.0.3)

Kubernetes driver and executor pods honor `spark.blockManager.port`. Preserve the capital `M` in the configuration key. [SPARK-35482](https://issues.apache.org/jira/browse/SPARK-35482), [SPARK-35493](https://issues.apache.org/jira/browse/SPARK-35493)

### ConfigMap mounts for Kubernetes executors (3.2.3)

Kubernetes executor pods now mount the executor ConfigMap when they use a non-default resource profile. [SPARK-40065](https://issues.apache.org/jira/browse/SPARK-40065)

### Custom executor log URLs on Kubernetes (3.4.4)

Kubernetes deployments support `spark.ui.custom.executor.log.url` for custom executor log links in the Spark UI. [SPARK-49176](https://issues.apache.org/jira/browse/SPARK-49176)

### Custom Kubernetes schedulers (3.3.0)

Set `spark.kubernetes.scheduler.name` to use a custom scheduler for Spark pods. Spark includes experimental integration with Volcano. [SPARK-36057](https://issues.apache.org/jira/browse/SPARK-36057), [SPARK-36061](https://issues.apache.org/jira/browse/SPARK-36061)

### Default Kubernetes service account token (3.3.4)

Spark keeps the default service account token file as a file reference. This lets the Kubernetes client use a fresh token when the file is rotated. [SPARK-44925](https://issues.apache.org/jira/browse/SPARK-44925)

### Default Python for Kubernetes (3.0.0)

PySpark's Kubernetes bindings use Python 3 by default. [SPARK-24516](https://issues.apache.org/jira/browse/SPARK-24516)

### Docker image manifests (3.2.4)

Spark's `docker-image-tool.sh` publishes images without OCI manifests, which matters for registries and deployment tools that expect Docker manifests. [SPARK-42462](https://issues.apache.org/jira/browse/SPARK-42462)

### Driver pod IP in Kubernetes executors (3.5.0)

Read `SPARK_DRIVER_POD_IP` from the executor pod environment to get the driver's pod IP. [SPARK-42769](https://issues.apache.org/jira/browse/SPARK-42769)

### Executor rolling on Kubernetes (3.3.0)

Set `spark.kubernetes.executor.rollInterval` to configure periodic replacement of Kubernetes executors during a running application. [SPARK-37810](https://issues.apache.org/jira/browse/SPARK-37810)

### Idle timeout for pending Kubernetes executor pods (3.1.3)

With dynamic allocation on Kubernetes, `spark.dynamicAllocation.executorIdleTimeout` also applies to executor pods that are still pending. [SPARK-37049](https://issues.apache.org/jira/browse/SPARK-37049)

### Java 17 Docker base image (3.4.4)

Spark's Java 17 Docker build uses the `17-jammy` base tag to avoid pulling in Python 3.12. [SPARK-49005](https://issues.apache.org/jira/browse/SPARK-49005)

### Java 17 Kubernetes image (3.5.2)

The Kubernetes Dockerfile uses a full Java 17 JDK base image. [SPARK-47636](https://issues.apache.org/jira/browse/SPARK-47636)

### Java in the Kubernetes image (4.0.0)

Spark’s Kubernetes Dockerfile uses a Java 21 JRE. Check custom image layers and JVM flags against Java 21 when rebuilding on the supplied image.

### Kubernetes application shutdown (3.1.2)

On Kubernetes, returning from the application’s main method can end the application even if user code leaves its `SparkContext` running. [SPARK-34674](https://issues.apache.org/jira/browse/SPARK-34674)

### Kubernetes client deploy mode (2.4.0)

Use `spark-submit --master k8s://https://api.example.com:6443 --deploy-mode client` to run a client-mode driver with executor pods on Kubernetes. Set `spark.driver.host` to an address the executor pods can resolve and reach. [SPARK-23146](https://issues.apache.org/jira/browse/SPARK-23146)

### Kubernetes ConfigMap size limit (3.3.2)

The default size limit Spark uses for generated Kubernetes ConfigMaps is capped at 1 MiB (1,048,576 bytes). [SPARK-42344](https://issues.apache.org/jira/browse/SPARK-42344)

### Kubernetes container privilege escalation (2026-10-apache-spark-release-notes)

Spark defaults `allowPrivilegeEscalation` to `false` for both driver and executor containers.

### Kubernetes custom pod feature steps (3.2.0)

Set `spark.kubernetes.driver.pod.featureSteps` or `spark.kubernetes.executor.pod.featureSteps` to a comma-separated list of custom feature-step classes to extend the driver or executor pod specification. [SPARK-33261](https://issues.apache.org/jira/browse/SPARK-33261)

### Kubernetes deployment and executor sizing (4.2.0)

Spark supports the Kubernetes Deployment API and accepts a Volcano PodGroup template through `spark.kubernetes.scheduler.volcano.podGroupTemplateJson`. Heterogeneous executors can use the built-in `ExecutorResizePlugin` and `ExecutorPVCResizePlugin`, with support for recovery-mode executors and reuse of resized PVCs.

### Kubernetes driver pod addressing and exit diagnostics

**2026-10-apache-spark-release-notes.** `spark.kubernetes.executor.useDriverPodIP` now defaults to `true`.

**4.1.0.** Set `spark.kubernetes.executor.useDriverPodIP=true` to have executors connect to the driver pod IP. Set `spark.kubernetes.driver.annotateExitException=true` to annotate the driver pod with exit exception information.

### Kubernetes driver pod proxy user (2026-10-apache-spark-release-notes)

On Kubernetes, `--proxy-user` sets the driver pod’s `SPARK_USER`.

### Kubernetes executor allocation and status

**4.0-migration.** Spark allocates executor pods in batches of 10 and checks all containers when reporting pod status. Set `spark.kubernetes.allocation.batch.size=5` and `spark.kubernetes.executor.checkAllContainers=false` to restore the previous defaults.

**4.2-migration.** Spark allocates executor pods in batches of 20 by default. Set `spark.kubernetes.allocation.batch.size=10` to keep the 4.1 batch size.

### Kubernetes executor ConfigMap cleanup (3.1.2)

Executor ConfigMaps carry an owner reference so Kubernetes can garbage-collect them when their owner is deleted. [SPARK-34948](https://issues.apache.org/jira/browse/SPARK-34948)

### Kubernetes executor exit codes (3.4.4)

Spark reports the exit code of the executor container in a Kubernetes pod, including pods with multiple containers. [SPARK-49804](https://issues.apache.org/jira/browse/SPARK-49804)

### Kubernetes executor ingress (4.2-migration)

Spark creates a `NetworkPolicy` by default that limits executor pod ingress to the driver and peer executors in the same job. Set `spark.kubernetes.driver.pod.excludedFeatureSteps=org.apache.spark.deploy.k8s.features.NetworkPolicyFeatureStep` to skip this policy.

### Kubernetes executor native libraries (2026-10-apache-spark-release-notes)

Use `spark.executor.extraLibraryPath` to add native-library paths for Kubernetes executors.

### Kubernetes executor PVC reuse (3.4.4)

Spark uses the pod creation timeout to decide when a Kubernetes executor's persistent volume claim is old enough to reuse. [SPARK-49385](https://issues.apache.org/jira/browse/SPARK-49385)

### Kubernetes pod names (3.3.2)

Spark follows Kubernetes DNS subdomain rules for pod names. A dotted name such as `etl.daily` is valid for `spark.kubernetes.driver.pod.name`. [SPARK-39614](https://issues.apache.org/jira/browse/SPARK-39614)

### Kubernetes PVC access mode (4.0-migration)

Spark requests `ReadWriteOncePod` for persistent volume claims by default. Set `spark.kubernetes.legacy.useReadWriteOnceAccessMode=true` to request `ReadWriteOnce`.

### Kubernetes PVC cleanup (3.2.3)

With `spark.kubernetes.driver.ownPersistentVolumeClaim=false`, the Spark driver skips PVC cleanup. [SPARK-39965](https://issues.apache.org/jira/browse/SPARK-39965)

### Kubernetes PVC reuse and shuffle recovery (3.2.0)

Set `spark.kubernetes.driver.ownPersistentVolumeClaim=true` and `spark.kubernetes.driver.reusePersistentVolumeClaim=true` to let the driver retain and reassign on-demand executor claims. For shuffle recovery from a reused local-storage PVC, set `spark.shuffle.sort.io.plugin.class=org.apache.spark.shuffle.KubernetesLocalDiskShuffleDataIO`. [SPARK-35182](https://issues.apache.org/jira/browse/SPARK-35182), [SPARK-35593](https://issues.apache.org/jira/browse/SPARK-35593)

### Kubernetes resource name prefixes (3.2.4)

Spark replaces a leading digit in a Kubernetes resource name prefix with `x`. For example, `1job` becomes `xjob`. [SPARK-42906](https://issues.apache.org/jira/browse/SPARK-42906)

### Kubernetes service accounts and image pulls (2.4.8)

Kubernetes executor pods can use the same service account as the driver pod, so image pull secrets attached to that account work for both. [SPARK-27872](https://issues.apache.org/jira/browse/SPARK-27872)

### Kubernetes volume mounts (2.4.0)

Set `spark.kubernetes.executor.volumes.emptyDir.scratch.mount.path=/scratch` to give each executor an `emptyDir` volume at `/scratch`. Use the `spark.kubernetes.driver.volumes` prefix for driver pod mounts. [SPARK-23529](https://issues.apache.org/jira/browse/SPARK-23529)

### Kubernetes volume subpaths (3.0.0)

Use `spark.kubernetes.executor.volumes.persistentVolumeClaim.data.mount.subPath=training` alongside the volume's mount path to mount only its `training` directory. Driver volumes accept the same `mount.subPath` setting under the driver prefix. [SPARK-25960](https://issues.apache.org/jira/browse/SPARK-25960)

### Kubernetes volumes in client mode (3.2.2)

Kubernetes client-mode applications can mount persistent volumes configured with a storage class. [SPARK-38379](https://issues.apache.org/jira/browse/SPARK-38379)

### Newly created Kubernetes PVCs (3.2.4)

Spark excludes recently created claims from the previous executor allocation batch when selecting Kubernetes PVCs for reuse. [SPARK-41388](https://issues.apache.org/jira/browse/SPARK-41388)

### On-demand Kubernetes volume claims (3.1.1)

Spark can create persistent volume claims for executors on demand and delete them when the owning pods are removed. Set the executor `persistentVolumeClaim` volume’s `options.claimName` to `OnDemand` and supply its storage class, size limit, and mount path. [SPARK-32971](https://issues.apache.org/jira/browse/SPARK-32971), [SPARK-32997](https://issues.apache.org/jira/browse/SPARK-32997)

### Optional Kubernetes deploy mode (3.2.4)

Kubernetes submissions can omit `--deploy-mode` and use the default client mode. [SPARK-42785](https://issues.apache.org/jira/browse/SPARK-42785)

### Pending Kubernetes executor pods (3.2.0)

Set `spark.kubernetes.allocation.maxPendingPods` to cap the number of executor pods that can be pending during allocation, for example `--conf spark.kubernetes.allocation.maxPendingPods=20`. [SPARK-36052](https://issues.apache.org/jira/browse/SPARK-36052)

### Proxy users on Kubernetes (3.2.4)

Kubernetes cluster submissions honor the proxy user supplied with `spark-submit --proxy-user alice`. [SPARK-39399](https://issues.apache.org/jira/browse/SPARK-39399)

### RDD resource profiles on Kubernetes (3.1.1)

Kubernetes supports stage-level resource scheduling. Attach an executor and task `ResourceProfile` to the RDD with `rdd.withResources(profile)` in Scala or PySpark to request resources for its stage. [SPARK-29150](https://issues.apache.org/jira/browse/SPARK-29150), [SPARK-33288](https://issues.apache.org/jira/browse/SPARK-33288), [SPARK-29641](https://issues.apache.org/jira/browse/SPARK-29641)

### Remote JARs on Kubernetes (3.2.4)

Kubernetes cluster submissions honor remote dependency URIs in `spark.jars`, such as `--conf spark.jars=https://artifacts.example.org/dependency.jar`. [SPARK-40817](https://issues.apache.org/jira/browse/SPARK-40817)

### Spark Docker image defaults (2026-10-apache-spark-release-notes)

Spark Docker images now use Eclipse Temurin on Ubuntu 26.04 with Python 3.14. The images also support opt-in `jemalloc`.

### Stable Kubernetes resource manager API (4.2.0)

`SparkPod`, `KubernetesConf`, `KubernetesUtils`, and the driver specification and builder are stable API surfaces with Java-friendly factories and getters.

### Total executor cores on Kubernetes (3.4.2)

`spark-submit` accepts `--total-executor-cores` for Kubernetes deployments. [SPARK-45670](https://issues.apache.org/jira/browse/SPARK-45670)

### User-provided Hadoop on Kubernetes (2.4.8)

Spark 2.4.8 supports running on Kubernetes with a user-provided Hadoop installation. [SPARK-29574](https://issues.apache.org/jira/browse/SPARK-29574)

## Logs, metrics, UI, and History Server

### Application links in the Standalone UI (3.5.4)

The Standalone master and application pages hide links to the application UI when that UI is disabled. [SPARK-50021](https://issues.apache.org/jira/browse/SPARK-50021), [SPARK-50022](https://issues.apache.org/jira/browse/SPARK-50022)

### Application status and Prometheus metrics (4.0.0)

`spark.metrics.appStatusSource.enabled` and `spark.ui.prometheus.enabled` default to `true`, enabling the application status metrics source and the application UI’s Prometheus endpoint.

### Archivable job logs (0.8.0)

Use `JobLogger` to produce workload logs for archiving.

### Default console logging stream (3.4.0)

Spark's default console logging goes to standard error. Include stderr when redirecting application output to capture Spark logs. [SPARK-40406](https://issues.apache.org/jira/browse/SPARK-40406)

### Event log exclusions (4.1.0-update-2)

Set `spark.eventLog.excludedPatterns` to filter matching entries from the event log. [SPARK-52458](https://issues.apache.org/jira/browse/SPARK-52458)

### Event log rolling and compression (4.0-migration)

Spark rolls and compresses event logs by default. Set `spark.eventLog.rolling.enabled=false` or `spark.eventLog.compress=false` to disable each behavior independently.

### Exit status in application-end events (4.0.0-update-2)

Spark listeners can read the application's exit status from `SparkListenerApplicationEnd` when the status is available. [SPARK-46399](https://issues.apache.org/jira/browse/SPARK-46399)

### File commit time in the SQL UI (3.2.1)

The SQL tab shows file commit time for file writes, so you can see how much time a write spent committing its output. [SPARK-34399](https://issues.apache.org/jira/browse/SPARK-34399)

### History Server (1.0.0)

Use the Spark History Server to view an application's web UI after the application finishes.

### History Server event-log scan batches (3.4.0)

Set `spark.history.fs.update.batchSize=100` to limit the number of event-log entries parsed in one History Server update. [SPARK-39225](https://issues.apache.org/jira/browse/SPARK-39225)

### History Server hybrid store backend (3.4.0)

When the History Server hybrid store is enabled, `spark.history.store.hybridStore.diskBackend` defaults to `ROCKSDB`. Set it to `LEVELDB` to select the previous disk backend. [SPARK-42277](https://issues.apache.org/jira/browse/SPARK-42277)

### History Server log directories (4.2.0)

A History Server can read from multiple log directories and exclude directories from scanning by path pattern. It also exposes the Spark Connect tab.

### Job and executor dashboards (0.8.0)

Open the driver's web UI on port `4040` by default to inspect running, succeeded, and failed jobs. The UI shows percentiles for task runtime, shuffle data, and garbage collection, plus storage and task information per executor.

### Large strings in History UI event logs (3.5.7)

The Spark History UI can load event logs containing strings longer than the previous 20,000,000-character parser limit.

### Large strings in the status store (3.5.8)

Spark lifts Jackson’s JSON string-length limit for records read by `KVStoreScalaSerializer`.

### Log level at startup (3.5.0)

Set `--conf spark.log.level=WARN` to apply the application log level when the Spark context starts. [SPARK-43782](https://issues.apache.org/jira/browse/SPARK-43782)

### Metrics integrations (0.8.0)

Spark's metrics library can expose metrics through JMX and Ganglia.

### Named accumulators in the Spark UI (1.1.0)

Give an accumulator a name to make it visible in the Spark UI. [SPARK-2380](https://issues.apache.org/jira/browse/SPARK-2380)

### Observation blocking (3.5.8)

Spark fixes a deadlock in `Observation` and adds a guard against unexpected blocking when collecting observed metrics.

### Observed metric collection failures (4.2-migration)

`Observation.get` now raises the underlying exception if metric collection fails. Handle the exception where your code previously expected an empty result.

### On-demand loading of rolling event logs (4.1.0-update-2)

The History Server supports loading rolling event logs on demand. [SPARK-52914](https://issues.apache.org/jira/browse/SPARK-52914)

### OpenTelemetry push metrics sink (4.0.0-update-2)

Enable the `opentelemetry` Maven build profile with `-Popentelemetry` to build Spark with the OpenTelemetry push metrics sink. [SPARK-49241](https://issues.apache.org/jira/browse/SPARK-49241)

### Process names in Linux metrics (4.0.1-update-2)

Spark can collect process-tree metrics for Linux processes whose `/proc/<pid>/stat` `comm` field contains spaces. [SPARK-52776](https://issues.apache.org/jira/browse/SPARK-52776)

### RDD and job origins in logs (0.6.0)

Spark logs identify which operation in the application produced each RDD or job they report.

### RDD memory dashboard (0.7.0)

Find the dashboard URL in the `BlockManagerUI: Started BlockManager web UI at ...` log entry to inspect memory use per RDD. Set `spark.ui.port` to choose the dashboard port.

### Removed Spark logging trait (2.0.0)

Replace references to `org.apache.spark.Logging` with SLF4J calls.

### Removed SparkContext metrics accessor (2.0.0)

`SparkContext.metricsSystem` was removed. Update application code that calls the accessor.

### Rolling event logs with missing status files (3.3.4)

The History Server skips a rolling application event log if its application status file is missing. Keep the status file with the event segments when moving or restoring rolling logs. [SPARK-46012](https://issues.apache.org/jira/browse/SPARK-46012)

### Spark UI shutdown timeout (4.0.0-update-2)

Set `spark.ui.jettyStopTimeout` to control how long the Spark UI's Jetty server has to shut down. [SPARK-46456](https://issues.apache.org/jira/browse/SPARK-46456)

### SQL plan comparison in the Spark UI (4.2.0-update-2)

The SQL execution page supports searching for plan nodes and comparing the initial and final Adaptive Query Execution plans side by side.

### SQL plan downloads (4.1.0-update-2)

The Spark UI's SQL execution page can download a query plan in SVG, DOT, or text format. [SPARK-51629](https://issues.apache.org/jira/browse/SPARK-51629)

### Stage metrics with `SparkListener` (0.7.2)

Use `SparkListener` to collect stage metrics, including task durations and bytes shuffled.

### Standalone application history (2.0.0)

Use the Spark History Server for completed applications. The standalone Master no longer serves application history.

### Standalone application links to the History Server (4.0.0-update-2)

Set `spark.master.ui.historyServerUrl` on the Standalone master to point application pages to the History Server. [SPARK-45774](https://issues.apache.org/jira/browse/SPARK-45774)

### StatsD metric filtering (4.0.0)

The StatsD sink can filter metric names with a regular expression. In `metrics.properties`, set `*.sink.statsd.regex=.*jvm.*` for a sink configured as `statsd` to publish only matching metrics.

### Task names in logging (4.0-migration)

The MDC key for task names is now `task_name`. Update log layouts or set `spark.log.legacyTaskNameMdc.enabled=true` to keep `mdc.taskName`.

### Worker exceptions in the master log (0.5.0)

Spark reports worker exceptions in the master log and automatically marks and filters duplicate errors.

## Mesos, EC2, and other deployment environments

### Application user in standalone and Mesos modes (0.8.1)

Spark applications can run as a different user in standalone and Mesos modes.

### Automatic EC2 memory limit (0.5.1)

The EC2 launch script sets Spark's memory limit automatically based on the machine's available RAM.

### Deploying Spark on Mesos (0.8.0)

Include the Spark assembly JAR with a Mesos job to supply Spark to the workers. The default Mesos version is `0.13`.

### Docker on Mesos (1.4.0)

Spark can use Docker containers when running on Mesos. [SPARK-2691](https://issues.apache.org/jira/browse/SPARK-2691)

### EC2 C3 instances (0.9.1)

Spark’s EC2 launch scripts accept C3 instance types when provisioning a cluster.

### EC2 cluster launch (0.7.0)

The EC2 scripts can launch either standalone or Mesos clusters and start Ganglia for cluster monitoring.

### EC2 instance and release selection (0.8.0)

The EC2 launcher supports HVM instances, including the `cc1` and `cc2` families, and can launch clusters running a Spark maintenance release.

### EC2 launch scripts (2.0.0)

Obtain the EC2 scripts from the standalone repository. [spark-ec2](https://github.com/amplab/spark-ec2)

### EC2 launch scripts and AMI discovery (0.5.0)

The main Spark package includes the EC2 launch scripts. They can discover and launch the latest Spark AMI automatically.

### EC2 launches across availability zones (0.6.2)

The EC2 launch scripts can deploy a single Spark cluster across multiple availability zones.

### EC2 r3.xlarge support (1.0.1)

The EC2 launcher supports `r3.xlarge` instances when provisioning Spark clusters. [SPARK-1790](https://issues.apache.org/jira/browse/SPARK-1790)

### EC2 script branch pointer (1.4.0)

The `spark-ec2` script in Spark 1.4.0 points to the wrong branch. [SPARK-8310](https://issues.apache.org/jira/browse/SPARK-8310)

### EC2 security group cleanup (0.6.2)

The EC2 scripts can delete a cluster's security groups when you terminate the cluster.

### EC2 T2 instances (1.0.2)

The EC2 launcher supports T2 instance types when provisioning Spark clusters.

### Mesos 0.9 compatibility (0.5.0)

Spark 0.5.0 runs on Mesos 0.9. The Mesos web UI keeps a task history so you can find traces and logs for completed tasks.

### Mesos authentication and placement (1.5.0)

Mesos deployments support framework authentication and Mesos roles. They can also constrain placement using Mesos agent attributes. [SPARK-6284](https://issues.apache.org/jira/browse/SPARK-6284), [SPARK-6707](https://issues.apache.org/jira/browse/SPARK-6707)

### Mesos cluster deploy mode (1.4.0)

Mesos supports cluster deploy mode, which runs the Spark driver on the cluster. [SPARK-6338](https://issues.apache.org/jira/browse/SPARK-6338)

### Mesos executor modes (2.0.0)

Coarse-grained Mesos mode can launch multiple executors. Fine-grained mode is deprecated.

### Mesos task result classpath (0.7.3)

On Mesos, JARs added to a job are now on the classpath when Spark deserializes task results.

### Pausing EC2 spot clusters (0.8.1)

The EC2 scripts support pausing clusters that use spot instances.

### Restrictive firewall rules (1.1.0)

Spark supports deployments with tight firewall rules across all of its network ports. [SPARK-2157](https://issues.apache.org/jira/browse/SPARK-2157)

### Running Spark through SIMR (0.8.1)

Spark supports deployment through SIMR (Spark in MapReduce).

## Scheduling, executors, shuffle, and storage

### `Accumulable` for different input and result types (0.5.1)

Use `Accumulable` when the values you add have a different type from the accumulated result. For example, tasks can add individual elements to a set-valued accumulator.

### Accumulator update exceptions (1.0.2)

An exception during an accumulator update no longer crashes the scheduler and `SparkContext`. [SPARK-2323](https://issues.apache.org/jira/browse/SPARK-2323)

### CRC32C shuffle checksums (4.0.0)

Select CRC32C for shuffle checksums with `--conf spark.shuffle.checksum.algorithm=CRC32C`.

### Custom ordering in `RangePartitioner` (1.0.2)

When `RangePartitioner` locates a partition by binary search, it compares keys using the supplied `Ordering`. [SPARK-2598](https://issues.apache.org/jira/browse/SPARK-2598)

### Default shuffle partition count (0.7.0)

When you omit the partition count for a shuffle such as `groupByKey` or `reduceByKey`, Spark uses the parent RDD's partition count. Set `spark.default.parallelism` to override that default.

### Deleted RDD blocks and the external shuffle service (3.5.4)

Removing an RDD block from a node also removes that node's external shuffle service endpoint from the block's advertised locations. [SPARK-47702](https://issues.apache.org/jira/browse/SPARK-47702)

### Driver and executor JVM defaults (1.5.0)

The default heap for both the driver and executors rises from `512m` to `1g`. The default JVM `MaxPermSize` rises from `128m` to `256m`.

### Dynamic allocation beyond YARN (1.5.0)

Dynamic allocation now supports standalone clusters and Mesos coarse-grained mode. On YARN, it now honors preferred task locations. [SPARK-4751](https://issues.apache.org/jira/browse/SPARK-4751), [SPARK-6287](https://issues.apache.org/jira/browse/SPARK-6287), [SPARK-4352](https://issues.apache.org/jira/browse/SPARK-4352)

### Dynamic allocation shuffle tracking (3.4.0)

`spark.dynamicAllocation.shuffleTracking.enabled` now defaults to `true`. With dynamic allocation enabled, Spark can retain executors that hold shuffle data needed by active jobs. [SPARK-3984](https://issues.apache.org/jira/browse/SPARK-3984)

### Executor direct-memory checks (3.2.4)

The executor's Netty direct-memory check respects `spark.shuffle.io.preferDirectBufs`. Setting it to `false` also skips that check. [SPARK-41376](https://issues.apache.org/jira/browse/SPARK-41376)

### Executor heartbeat interval compatibility

**2.4.1.** Set `spark.executor.heartbeatInterval` to at least one second, for example `--conf spark.executor.heartbeatInterval=1s`. Spark 2.4.1 treats sub-second values as zero, causing timeouts. [SPARK-27419](https://issues.apache.org/jira/browse/SPARK-27419)

**2.4.2.** Spark 2.4.2 supports sub-second executor heartbeat intervals, for example `--conf spark.executor.heartbeatInterval=500ms`. [SPARK-27419](https://issues.apache.org/jira/browse/SPARK-27419)

### Executor storage memory in the status tracker (3.3.2)

`SparkStatusTracker.getExecutorInfos` reports on-heap and off-heap storage memory under their corresponding fields. Earlier reports could have those values swapped. [SPARK-41327](https://issues.apache.org/jira/browse/SPARK-41327)

### External shuffle service defaults (4.0-migration)

The external shuffle service defaults to RocksDB and deletes unneeded shuffle blocks for deallocated executors. Set `spark.shuffle.service.db.backend=LEVELDB` to select the previous backend and `spark.shuffle.service.removeShuffle=false` to disable this cleanup.

### Fair scheduling within an application (0.8.0)

Enable fair scheduling to let concurrent jobs share resources within a single Spark application. This lets short jobs make progress while longer jobs are running. [Job scheduling within an application](http://spark.incubator.apache.org/docs/0.8.0/job-scheduling.html#scheduling-within-an-application)

### Fetch failures during decommissioning (4.0.0)

`spark.stage.ignoreDecommissionFetchFailure` defaults to `true`. Fetch failures caused by executor decommissioning are excluded from the consecutive stage-attempt limit.

### File fetching with NFS local directories (1.3.1)

Spark can fetch files when its local directories reside on NFS. [SPARK-6313](http://issues.apache.org/jira/browse/SPARK-6313)

### Fractional task CPUs (2026-10-apache-spark-release-notes)

`spark.task.cpus` accepts fractional values, as in `--conf spark.task.cpus=0.5`.

### Graceful executor decommissioning (3.1.1)

Kubernetes and Standalone support experimental graceful decommissioning. Enable it with `spark.decommission.enabled=true` and enable block migration with `spark.storage.decommission.enabled=true`. A decommissioning executor can migrate RDD and shuffle blocks before exiting, with `spark.storage.decommission.fallbackStorage.path` available as a fallback for shuffle data. [SPARK-20624](https://issues.apache.org/jira/browse/SPARK-20624), [SPARK-31197](https://issues.apache.org/jira/browse/SPARK-31197), [SPARK-33545](https://issues.apache.org/jira/browse/SPARK-33545)

### Idle executors holding both cached and shuffle data (3.4.1)

For an idle executor holding both cached RDD blocks and tracked shuffle data, dynamic allocation honors the longer of `spark.dynamicAllocation.cachedExecutorIdleTimeout` and `spark.dynamicAllocation.shuffleTracking.timeout` before the executor can be removed. [SPARK-43398](https://issues.apache.org/jira/browse/SPARK-43398)

### Keys in external aggregation (1.0.1)

External aggregation preserves keys that could be missing in earlier results. [SPARK-2043](https://issues.apache.org/jira/browse/SPARK-2043)

### Kryo registration for reversed Scala orderings (3.3.2)

Spark's Kryo serializer includes a registration for Scala's `Ordering$Reverse`. Reversing an ordering can therefore work with `spark.kryo.registrationRequired=true` when the underlying ordering is registered. [SPARK-42071](https://issues.apache.org/jira/browse/SPARK-42071)

### Kryo serializer default (3.4.0)

`spark.kryo.unsafe` now defaults to `true`. Set it to `false` to use Kryo's previous I/O implementation. [SPARK-42137](https://issues.apache.org/jira/browse/SPARK-42137)

### Large task results (0.8.1)

Tasks can return large results without increasing Akka buffer sizes. The Spark UI shows a “result fetching” state while results are being retrieved.

### Local IP binding (0.6.1)

Spark can bind to a configurable local IP address.

### Local shuffle output buffer (4.0-migration)

Use `spark.shuffle.localDisk.file.output.buffer` to configure the local disk shuffle output buffer. Spark deprecates the earlier `spark.shuffle.unsafe.file.output.buffer` key.

### Native Netty I/O (4.1-migration)

Spark's default Netty I/O mode is native. Set `spark.io.mode.default=NIO` to restore the previous default.

### Native port bind conflicts (3.5.8)

Spark recognizes native `NativeIoException` port conflicts as bind collisions so its normal port retry logic can handle them.

### Netty block manager port (1.2.1)

The Netty shuffle service now honors `spark.blockManager.port`, so deployments that pin the block manager port can use Netty with that setting. [SPARK-4837](https://issues.apache.org/jira/browse/SPARK-4837)

```properties
spark.blockManager.port=32000
```

### Netty shuffle transfers (1.2.0)

`spark.shuffle.blockTransferService` changes from `nio` to `netty` by default. Netty ignores secured shuffle port configuration in 1.2.0, so set `spark.shuffle.blockTransferService=nio` on deployments that rely on those port settings. [SPARK-4837](https://issues.apache.org/jira/browse/SPARK-4837)

### Off-heap caching and execution (2.0.0)

Spark can use off-heap memory for caching as well as execution.

### OpenMP defaults for executors

**3.2.3.** Spark defaults `OMP_NUM_THREADS` in executor JVM environments to `spark.task.cpus`. Set `spark.executorEnv.OMP_NUM_THREADS` to choose a different OpenMP thread count. [SPARK-41188](https://issues.apache.org/jira/browse/SPARK-41188)

**3.2.4.** The default `OMP_NUM_THREADS` for executors follows the executor's core count. [SPARK-42596](https://issues.apache.org/jira/browse/SPARK-42596)

### Opt-in shuffle file consolidation (0.8.1)

Shuffle file consolidation is off by default. Enable it to reduce the number of files created by large shuffles on ext4 or XFS. Leave it off on ext3.

```properties
spark.shuffle.consolidateFiles=true
```

### Opt-in sort-based shuffle (1.1.0)

Sort-based shuffle is available as an opt-in for jobs with many reducers. It is scheduled to become the default in the next release. [SPARK-2045](https://issues.apache.org/jira/browse/SPARK-2045)

### Opt-in torrent broadcast (0.8.1)

Spark 0.8.1 offers a torrent-based broadcast implementation for large objects. It is disabled by default.

### Parallel LZF compression (4.1-migration)

When Spark uses the LZF codec, compression uses multiple threads by default. Set `spark.io.compression.lzf.parallel.enabled=false` to restore single-threaded LZF compression.

### Partial barrier-stage launches (2.4.6)

Spark 2.4.6 fixes a hang that could occur when only some tasks in a barrier stage launch. [SPARK-31485](https://issues.apache.org/jira/browse/SPARK-31485)

### Per-RDD storage levels (0.6.0)

Use `rdd.persist(storageLevel)` to choose memory and disk storage, serialization, and replication for each RDD. Spark now warns when you set the former application-wide `spark.cache.class` parameter. [RDD persistence guide](https://spark.apache.org/docs/0.6.0/scala-programming-guide.html#rdd-persistence)

### RDD checkpoint compression (4.1-migration)

Spark compresses RDD checkpoints by default. Set `spark.checkpoint.compress=false` to keep writing uncompressed checkpoints.

### RDD compression default (2026-10-apache-spark-release-notes)

`spark.rdd.compress` now defaults to `true`, matching the existing PySpark default.

### RDD operations `mapWith` and `filterWith` (0.7.2)

Spark 0.7.2 adds `mapWith` and `filterWith` to the RDD API.

### RDD sorting and sampling (0.5.0)

Spark 0.5.0 adds `sortByKey` for parallel sorting of key-value RDDs and `takeSample` for requesting a fixed-size sample.

### Remote RDD blocks through the external shuffle service (3.5.6)

The external shuffle service can fetch disk-persisted RDD blocks from remote executors.

### Shuffle retry checksums (4.2-migration)

Order-independent shuffle output checksums are enabled by default for indeterminate stage retries. A mismatch causes Spark to roll back and rerun dependent stages, or fail the job if rollback is impossible.

Set both `spark.sql.shuffle.orderIndependentChecksum.enabled=false` and `spark.sql.shuffle.orderIndependentChecksum.enableFullRetryOnMismatch=false` to restore the previous retry behavior.

### Shuffle-file cleanup without adaptive execution (4.0.1)

The `RemoveFiles` shuffle-cleanup mode also deletes shuffle files when adaptive execution is disabled.

### Snappy compression by default (1.1.0)

`spark.io.compression.codec` now defaults to `snappy`. Set `spark.io.compression.codec=lzf` to retain the Spark 1.0 default.

### Sort-based shuffle default (1.2.0)

`spark.shuffle.manager` changes from `hash` to `sort` by default. Set `spark.shuffle.manager=hash` to keep the previous behavior. [SPARK-3280](https://issues.apache.org/jira/browse/SPARK-3280)

### Speculative execution thresholds (4.0-migration)

The speculation defaults are now `spark.speculation.multiplier=3` and `spark.speculation.quantile=0.9`. The previous values were `1.5` and `0.75` respectively.

### Stage retries with nondeterministic partitioning keys (3.5.6-update-2)

Spark 3.5.6 fixes a scheduler race that could prevent Spark from retrying all partitions of a stage with a nondeterministic partitioning key. [SPARK-51272](https://issues.apache.org/jira/browse/SPARK-51272)

### Stage-level task resources with fixed executors (3.5.1)

On YARN and Kubernetes, attach a task-only `ResourceProfile` with `rdd.withResources(profile)` to set a stage's task resource requirements while running with `spark.dynamicAllocation.enabled=false`. The tasks use existing executors that meet those requirements. [SPARK-45250](https://issues.apache.org/jira/browse/SPARK-45250), [SPARK-45495](https://issues.apache.org/jira/browse/SPARK-45495)

### Successive barrier operations (3.3.2)

`BarrierTaskContext.allGather(message)` returns the messages from its own round even when another task has entered the next barrier operation. [SPARK-40932](https://issues.apache.org/jira/browse/SPARK-40932)

### Tachyon in distribution tarballs (0.9.1)

When building a Spark distribution tarball, you can bundle Tachyon so both ship in the same archive.

### Tachyon off-heap storage (1.0.0)

Use the special build target to enable Tachyon-backed off-heap storage.

### Tachyon storage integration (2.0.0)

Access Tachyon through its filesystem integration. Spark removed the block-oriented integration.

### Task scheduling blacklist (2.2.0)

Set `spark.blacklist.enabled=true` to let the scheduler avoid executors and nodes associated with repeated task failures.

### Torrent broadcast by default (1.1.0)

`spark.broadcast.factory` now defaults to `org.apache.spark.broadcast.TorrentBroadcastFactory`. Set `spark.broadcast.factory=org.apache.spark.broadcast.HttpBroadcastFactory` to retain HTTP broadcasts.

### Total stage-attempt limit (3.5.0)

Set a total stage-attempt limit with `--conf spark.stage.maxAttempts=8` to bound retries that can keep going under the consecutive failure limit. [SPARK-42577](https://issues.apache.org/jira/browse/SPARK-42577)

### Tree aggregation on RDDs (1.3.0)

Use `treeAggregate` or `treeReduce` to combine RDD partition results in a multi-level tree. [SPARK-5430](https://issues.apache.org/jira/browse/SPARK-5430)

### Zero GPU or FPGA resource requests (3.4.2)

A resource amount of `0` overrides a GPU or FPGA request inherited from `spark-defaults.conf`. For example, submit with `--conf spark.executor.resource.gpu.amount=0` to cancel an inherited executor GPU request. [SPARK-44134](https://issues.apache.org/jira/browse/SPARK-44134)

### Zstandard buffer pooling (3.4.3)

Set `spark.io.compression.zstd.bufferPool.enabled=false` to disable buffer pooling for Spark's Zstandard I/O codec. [SPARK-46286](https://issues.apache.org/jira/browse/SPARK-46286)

## Security, authentication, and redaction

### Access-key redaction (3.4.4)

Spark's default redaction pattern matches `accesskey`, so it covers keys such as `awsAccessKeyId`. [SPARK-48930](https://issues.apache.org/jira/browse/SPARK-48930)

### AES network authentication (2.2.0)

With `spark.authenticate=true`, set `spark.network.crypto.enabled=true` to enable AES-based authentication and encryption for Spark's internal RPC connections.

### AES-GCM for RPC encryption (3.4.4)

Spark 3.4.4 supports AES-GCM as an authenticated-encryption cipher for internal RPC traffic. [SPARK-47172](https://issues.apache.org/jira/browse/SPARK-47172)

### Classpath settings with a proxy user (3.4.0)

Spark rejects custom classpath settings when submitting with `--proxy-user` in cluster deploy mode. Remove the custom classpath settings from affected submissions. [SPARK-41958](https://issues.apache.org/jira/browse/SPARK-41958)

### Credential redaction defaults (2.4.8)

The default `spark.redaction.regex` covers configuration keys such as `oauthToken` and `fs.s3a.access.key`. [SPARK-26625](https://issues.apache.org/jira/browse/SPARK-26625), [SPARK-34811](https://issues.apache.org/jira/browse/SPARK-34811)

### Delegation tokens without Kerberos (2026-10-apache-spark-release-notes)

Spark supports renewing and distributing delegation tokens without Kerberos. [Delegation tokens](https://issues.apache.org/jira/browse/SPARK-38954)

### Delegation-token diagnostics (4.0.1-update-2)

When Hive or HBase delegation-token acquisition raises an exception, Spark logs the full stack trace. [SPARK-52613](https://issues.apache.org/jira/browse/SPARK-52613)

### History Server application log redaction (3.0.3)

The History Server redacts sensitive attributes such as passwords in application logs. [SPARK-33504](https://issues.apache.org/jira/browse/SPARK-33504)

### History Server name escaping (3.5.8)

The History Server escapes application and user names when rendering them as HTML.

### JKS key passwords for RPC SSL (4.0.0-update-2)

Use `spark.ssl.rpc.keyPassword` when the private key in an RPC JKS keystore has its own password. `spark.ssl.rpc.keyStorePassword` supplies the password for the keystore itself. [SPARK-46132](https://issues.apache.org/jira/browse/SPARK-46132)

### Launcher command redaction (3.4.4)

The launcher redacts sensitive values when it prints the `Spark Command` line. [SPARK-49197](https://issues.apache.org/jira/browse/SPARK-49197)

### Permissions after `TRUNCATE TABLE` (2.4.5)

`TRUNCATE TABLE` preserves the permissions and access control lists on the affected storage paths. [SPARK-30312](https://issues.apache.org/jira/browse/SPARK-30312)

### Redaction of map options in query plans (3.0.3)

`explain()` applies redaction to map-valued options in its output. [SPARK-34970](https://issues.apache.org/jira/browse/SPARK-34970)

### S3 credentials from the environment (0.7.0)

Set `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in the environment to supply credentials for S3 access.

### SASL retries for block transfers (3.2.4)

Spark can retry SASL requests during block transfers and counts those retries separately from other transfer retries. [SPARK-41415](https://issues.apache.org/jira/browse/SPARK-41415), [SPARK-42090](https://issues.apache.org/jira/browse/SPARK-42090)

### Spark UI configuration and redaction (4.2.0)

Set `spark.ui.showErrorStacks=false` to hide stack traces on UI error pages or `spark.ui.contentSecurityPolicy.enabled=true` to send a Content-Security-Policy header, and use `spark.ui.jetty.sniHostCheckEnabled` to configure the Jetty SNI host check. Job descriptions on the Jobs and SQL execution pages honor `spark.sql.redaction.string.regex`, and Spark redacts credentials embedded in JDBC URLs.

### Spark UI security defaults (2026-10-apache-spark-release-notes)

The Spark UI sends a Content-Security-Policy header by default through `spark.ui.contentSecurityPolicy.enabled`. The default for `spark.ui.xXssProtection` is now `0`.

### SQL reflection allowlist (2026-10-apache-spark-release-notes)

Use `spark.sql.reflect.allowList` to restrict the Java methods that SQL `reflect` and `java_method` can invoke.

### SSL for Spark endpoints (1.3.0)

Spark adds SSL encryption support for some of its communication endpoints. [SPARK-3883](https://issues.apache.org/jira/browse/SPARK-3883)

### Standalone Worker JSON redaction (4.2.0-update-2)

The standalone Worker UI's JSON endpoint redacts sensitive environment values and Java options.

### Temporary storage permissions (1.2.1)

Spark creates temporary storage with more restrictive file permissions, limiting access on shared hosts.

## Standalone services and REST interfaces

### Application durations in the REST API (3.2.4)

The `/api/v1/applications` endpoint reports elapsed durations for application attempts that previously returned `0`. [SPARK-42697](https://issues.apache.org/jira/browse/SPARK-42697)

### Application names in Standalone REST submissions (3.5.4)

The Standalone REST submission server passes the submitted `spark.app.name` property through to `spark-submit`. [SPARK-50195](https://issues.apache.org/jira/browse/SPARK-50195)

### Failed nodes can rejoin (0.6.2)

A node that recovers from a failure can rejoin the running cluster.

### HDFS data locality in standalone mode (0.6.1)

The standalone scheduler now receives worker hostnames so it can place tasks near their HDFS input.

### Multiple standalone workers per host (0.7.2)

In standalone mode, you can launch more than one worker process on a single host.

### REST Submission API server information (3.5.5)

The REST Submission API omits Jetty server information from its responses.

### Standalone cluster deployment (0.6.0)

Deploy Spark and install Java on each machine to run a standalone Spark cluster without an external cluster manager. [Standalone deployment guide](https://spark.apache.org/docs/0.6.0/spark-standalone.html)

### Standalone cluster state as JSON (0.7.0)

The standalone deployment web UI exposes JSON endpoints for querying cluster state.

### Standalone daemon memory (0.6.2)

Standalone cluster daemons now use `SPARK_DAEMON_MEMORY` in place of `SPARK_MEM`. The default is 512 MB.

```sh
export SPARK_DAEMON_MEMORY=512m
```

### Standalone default core limit (0.9.0)

Standalone administrators can set a default core limit for applications that omit their own limit. These applications previously took every available core.

### Standalone driver submission (0.9.0)

Use `org.apache.spark.deploy.Client` to submit a driver that runs on a standalone cluster. [Standalone driver submission](https://spark.apache.org/docs/0.9.0/spark-standalone.html#launching-applications-inside-the-cluster)

### Standalone job placement

**0.6.1.** Set `spark.deploy.spreadOut=true` to spread jobs across more standalone workers.

**0.7.0.** Standalone deployment spreads jobs across workers by default.

### Standalone master failover (0.8.1)

Use ZooKeeper-backed high availability to let a standalone cluster recover from a master failure. [Standalone high-availability setup](https://spark.apache.org/docs/0.8.1/spark-standalone.html#high-availability)

### Standalone Master REST API virtual threads (4.2-migration)

The Standalone Master REST API uses virtual threads by default on Java 21 and later. Set `spark.master.rest.virtualThread.enabled=false` to use the previous thread model.

### Standalone REST submission defaults

**2.4.0.** The Standalone master's REST submission endpoint is disabled by default. To accept REST submissions, set `spark.master.rest.enabled=true` on the master. [SPARK-25088](https://issues.apache.org/jira/browse/SPARK-25088)

**4.1-migration.** The Standalone Master provides its REST API by default. Set `spark.master.rest.enabled=false` to disable it.

### Standalone REST submission restrictions (2026-10-apache-spark-release-notes)

Use `spark.master.rest.allowedAppResourcePatterns` to restrict application resources accepted by the Standalone Master REST server. The server also limits request body size.

### Standalone worker kill requests (3.5.1)

The Standalone master rejects worker kill requests when worker decommissioning is disabled. [SPARK-46888](https://issues.apache.org/jira/browse/SPARK-46888)

### Task resource profiles on Standalone (3.4.0)

Standalone supports stage-level profiles for task resources with dynamic allocation disabled. For example, in Scala use `rdd.withResources(new ResourceProfileBuilder().require(new TaskResourceRequests().cpus(2)).build())` to request two CPUs per task from the existing executors. [SPARK-39853](https://issues.apache.org/jira/browse/SPARK-39853), [SPARK-39062](https://issues.apache.org/jira/browse/SPARK-39062)

### Windows standalone executor cleanup (0.7.3)

On Windows, standalone Spark clusters now terminate the executors when a job finishes or fails.

### Worker directory cleanup (4.0-migration)

Standalone workers periodically clean up worker and stopped-application directories by default. Set `spark.worker.cleanup.enabled=false` to restore the previous behavior.

## Submission, launchers, and shells

### Archive extraction at submission (3.1.1)

`spark-submit --archives env.tar.gz#environment app.py` distributes the archive and unpacks it into `environment` in the executor working directory. [SPARK-33530](https://issues.apache.org/jira/browse/SPARK-33530), [SPARK-33615](https://issues.apache.org/jira/browse/SPARK-33615)

### Case classes in the Scala shell (1.0.1)

You can define case classes directly in the Scala shell. [SPARK-1199](https://issues.apache.org/jira/browse/SPARK-1199)

### Checkpoint directory at application startup (4.0.0)

Set `--conf spark.checkpoint.dir=hdfs:///spark/checkpoints` to configure the SparkContext checkpoint directory for RDD checkpoints at startup.

### Dependent statements in the Scala shell (1.0.1)

A single REPL input such as `val x = 10; val y = x + 10` raises an exception when the second statement references the first. Enter the statements at separate prompts. [SPARK-2452](https://issues.apache.org/jira/browse/SPARK-2452)

```scala
val x = 10
val y = x + 10
```

### Distributing JARs from the Spark shell (0.7.3)

Set `ADD_JARS` when launching `spark-shell` to add JARs to the cluster. Spark sends those JARs to the workers.

```sh
ADD_JARS=/path/to/example.jar spark-shell
```

### Failed commands in the Spark SQL CLI (3.0.2)

A failing command can now stop the Spark SQL CLI's command-processing loop before subsequent commands run. [SPARK-33358](https://issues.apache.org/jira/browse/SPARK-33358)

### Java module arguments for launched processes (4.0.1)

Spark's launcher applies its Java module arguments to JVM processes it launches outside `SparkSubmit` as well.

### Launcher exit after application main (4.1.0-update-2)

`SparkSubmit` has an opt-in setting to call `System.exit` when the application's `main` returns. This lets the launcher process exit even if non-daemon threads remain. [SPARK-48547](https://issues.apache.org/jira/browse/SPARK-48547)

### Launcher properties and defaults (4.0.1)

The launcher consults properties files when determining whether to use remote mode. Pass `--load-spark-defaults` with `--properties-file` to load `spark-defaults.conf` alongside the specified file.

### Local paths for distributed files (0.7.0)

Files distributed with `SparkContext.addFile` may be outside the executor's working directory. Use `SparkFiles.getRootDirectory` for the containing directory or `SparkFiles.get` for a particular file.

```scala
sc.addFile("/path/to/settings.txt")
val localPath = SparkFiles.get("settings.txt")
```

### REST kill responses in spark-submit (3.5.4)

`spark-submit --kill` displays the response from the Standalone REST API. [SPARK-50210](https://issues.apache.org/jira/browse/SPARK-50210)

### Spark shell startup script (0.9.0)

Use `-i` to run a Scala script when the Spark shell starts.

```sh
bin/spark-shell -i init.scala
```

### Terminal and pipe detection in Spark launch scripts (3.5.6-update-2)

`load-spark-env.sh` uses a portable check to detect terminals and pipes when launching Spark. [SPARK-50416](https://issues.apache.org/jira/browse/SPARK-50416)

### Unified application submission (1.0.0)

Use `spark-submit` to submit applications through the same command across cluster managers, including local mode, Mesos, and YARN.

```sh
spark-submit --class example.Main --master local app.jar
```

### Windows JAR paths (0.7.3)

Spark now accepts Windows paths with backslashes when adding JARs.

### Windows run scripts (0.6.0)

Spark 0.6.0 includes scripts for running Spark on Windows.

## YARN deployment and resources

### Auxiliary shuffle service on secure YARN (1.2.2)

Spark 1.2.2 fixes an issue with the YARN auxiliary shuffle service when YARN runs in secure mode. [SPARK-5655](http://issues.apache.org/jira/browse/SPARK-5655)

### Custom YARN GPU and FPGA resource names (3.2.1)

Spark's `gpu` and `fpga` resource requests can map to custom YARN resource types, so applications can use Spark's resource names on clusters that use different names. [SPARK-37208](https://issues.apache.org/jira/browse/SPARK-37208)

### Dynamic executor allocation on YARN (1.2.0)

Spark can add and remove executors as application demand changes. In 1.2.0, dynamic allocation is available only on YARN. [SPARK-3174](https://issues.apache.org/jira/browse/SPARK-3174)

### Executor decommissioning on YARN (3.4.0)

YARN supports executor decommissioning with `spark.shuffle.service.enabled=false`. When storage decommissioning is enabled, both `spark.storage.decommission.rddBlocks.enabled` and `spark.storage.decommission.shuffleBlocks.enabled` now default to `true`. [SPARK-30835](https://issues.apache.org/jira/browse/SPARK-30835), [SPARK-40198](https://issues.apache.org/jira/browse/SPARK-40198)

### Experimental YARN deployment (0.6.0)

Running Spark on Hadoop YARN requires the separate experimental YARN branch. [YARN deployment guide](https://spark.apache.org/docs/0.6.0/running-on-yarn.html)

### Extra files on YARN (0.9.0)

YARN submissions can now distribute extra files with the application.

### Launching on YARN 2.5.0 and later (1.2.2)

Spark 1.2.2 fixes a launch failure on YARN 2.5.0 and later. [SPARK-4267](http://issues.apache.org/jira/browse/SPARK-4267)

### Long-running applications on secured YARN (1.4.0)

Spark supports running long-lived applications on secured YARN clusters. [SPARK-5342](https://issues.apache.org/jira/browse/SPARK-5342)

### YARN 2.2 and newer (0.8.1)

Spark 0.8.1 supports the YARN 2.2+ API and ships a precompiled binary for YARN 2.2. For a source build, use the build instructions for your YARN version. [YARN deployment guide](https://spark.apache.org/docs/0.8.1/running-on-yarn.html)

### YARN application master user override (3.4.4)

The YARN application master honors the `SPARK_USER` environment variable when it is explicitly set. [SPARK-49760](https://issues.apache.org/jira/browse/SPARK-49760)

### YARN ApplicationMaster JVM defaults (4.2.0)

Use `spark.yarn.am.defaultJavaOptions` to supply default JVM options for the YARN ApplicationMaster.

### YARN authentication and HDFS credentials (1.0.0)

Spark authenticates job submission on secured Hadoop/YARN clusters, securely transfers HDFS credentials, and authenticates communication between components.

### YARN classpath with bundled Hadoop (3.1.1)

On YARN, the distribution that bundles Hadoop leaves the cluster’s Hadoop classpath out by default. To include it, submit with `--conf spark.yarn.populateHadoopClasspath=true`. [SPARK-31960](https://issues.apache.org/jira/browse/SPARK-31960)

### YARN executor classpath (0.9.2)

Secondary JARs supplied with a YARN application are now on the executors’ classpath, so tasks can load classes from those JARs. [SPARK-1870](https://issues.apache.org/jira/browse/SPARK-1870)

### YARN external shuffle service packaging (4.0.1)

The YARN external shuffle service JAR includes `scala-library`, so it carries the Scala runtime needed by the service.

### YARN on EC2 (1.4.0)

The Spark EC2 scripts support launching clusters that run Spark on YARN. [SPARK-3674](https://issues.apache.org/jira/browse/SPARK-3674)

### YARN resource distribution (2.4.8)

Spark merges submitted resources into existing `spark.yarn.dist.*` lists, preserving the resources already configured for distribution. [SPARK-27575](https://issues.apache.org/jira/browse/SPARK-27575)

### YARN support in the main distribution (0.8.0)

The main Spark distribution supports running Spark jobs on YARN, including on secured YARN clusters.
