# Deployment, security, and observability

Guidance is grouped by task. Each attribution identifies the source batch for that behavior.

## Contents

- [Kubernetes pods, resources, and lifecycle](#kubernetes-pods-resources-and-lifecycle)
- [YARN applications, resources, and credentials](#yarn-applications-resources-and-credentials)
- [Standalone clusters and REST submission](#standalone-clusters-and-rest-submission)
- [Mesos, EC2, and other deployment environments](#mesos-ec2-and-other-deployment-environments)
- [Security, authentication, and redaction](#security-authentication-and-redaction)
- [History Server, event logs, and application UI](#history-server-event-logs-and-application-ui)
- [Metrics, listeners, logs, and diagnostics](#metrics-listeners-logs-and-diagnostics)
- [Launchers, configuration, and application lifecycle](#launchers-configuration-and-application-lifecycle)

## Kubernetes pods, resources, and lifecycle

### Block manager port on Kubernetes

*Attribution: `3.0.3`.*

Kubernetes driver and executor pods honor `spark.blockManager.port`. Preserve the capital `M` in the configuration key. [SPARK-35482](https://issues.apache.org/jira/browse/SPARK-35482), [SPARK-35493](https://issues.apache.org/jira/browse/SPARK-35493)

### ConfigMap mounts for Kubernetes executors

*Attribution: `3.2.3`.*

Kubernetes executor pods now mount the executor ConfigMap when they use a non-default resource profile. [SPARK-40065](https://issues.apache.org/jira/browse/SPARK-40065)

### Custom executor log URLs on Kubernetes

*Attribution: `3.4.4`.*

Kubernetes deployments support `spark.ui.custom.executor.log.url` for custom executor log links in the Spark UI. [SPARK-49176](https://issues.apache.org/jira/browse/SPARK-49176)

### Custom Kubernetes schedulers

*Attribution: `3.3.0`.*

Set `spark.kubernetes.scheduler.name` to use a custom scheduler for Spark pods. Spark includes experimental integration with Volcano. [SPARK-36057](https://issues.apache.org/jira/browse/SPARK-36057), [SPARK-36061](https://issues.apache.org/jira/browse/SPARK-36061)

### Default Kubernetes service account token

*Attribution: `3.3.4`.*

Spark keeps the default service account token file as a file reference. This lets the Kubernetes client use a fresh token when the file is rotated. [SPARK-44925](https://issues.apache.org/jira/browse/SPARK-44925)

### Driver pod IP in Kubernetes executors

*Attribution: `3.5.0`.*

Read `SPARK_DRIVER_POD_IP` from the executor pod environment to get the driver's pod IP. [SPARK-42769](https://issues.apache.org/jira/browse/SPARK-42769)

### Executor rolling on Kubernetes

*Attribution: `3.3.0`.*

Set `spark.kubernetes.executor.rollInterval` to configure periodic replacement of Kubernetes executors during a running application. [SPARK-37810](https://issues.apache.org/jira/browse/SPARK-37810)

### Idle timeout for pending Kubernetes executor pods

*Attribution: `3.1.3`.*

With dynamic allocation on Kubernetes, `spark.dynamicAllocation.executorIdleTimeout` also applies to executor pods that are still pending. [SPARK-37049](https://issues.apache.org/jira/browse/SPARK-37049)

### Kubernetes application shutdown

*Attribution: `3.1.2`.*

On Kubernetes, returning from the application’s main method can end the application even if user code leaves its `SparkContext` running. [SPARK-34674](https://issues.apache.org/jira/browse/SPARK-34674)

### Kubernetes client deploy mode

*Attribution: `2.4.0`.*

Use `spark-submit --master k8s://https://api.example.com:6443 --deploy-mode client` to run a client-mode driver with executor pods on Kubernetes. Set `spark.driver.host` to an address the executor pods can resolve and reach. [SPARK-23146](https://issues.apache.org/jira/browse/SPARK-23146)

### Kubernetes ConfigMap size limit

*Attribution: `3.3.2`.*

The default size limit Spark uses for generated Kubernetes ConfigMaps is capped at 1 MiB (1,048,576 bytes). [SPARK-42344](https://issues.apache.org/jira/browse/SPARK-42344)

### Kubernetes container privilege escalation

*Attribution: `2026-10-apache-spark-release-notes`.*

Spark defaults `allowPrivilegeEscalation` to `false` for both driver and executor containers.

### Kubernetes custom pod feature steps

*Attribution: `3.2.0`.*

Set `spark.kubernetes.driver.pod.featureSteps` or `spark.kubernetes.executor.pod.featureSteps` to a comma-separated list of custom feature-step classes to extend the driver or executor pod specification. [SPARK-33261](https://issues.apache.org/jira/browse/SPARK-33261)

### Kubernetes deployment and executor sizing

*Attribution: `4.2.0`.*

Spark supports the Kubernetes Deployment API and accepts a Volcano PodGroup template through `spark.kubernetes.scheduler.volcano.podGroupTemplateJson`. Heterogeneous executors can use the built-in `ExecutorResizePlugin` and `ExecutorPVCResizePlugin`, with support for recovery-mode executors and reuse of resized PVCs.

### Kubernetes driver addressing and exit diagnostics

*Attribution: `4.1.0`.*

Set `spark.kubernetes.executor.useDriverPodIP=true` to have executors connect to the driver pod IP. Set `spark.kubernetes.driver.annotateExitException=true` to annotate the driver pod with exit exception information.

### Kubernetes driver pod addressing

*Attribution: `2026-10-apache-spark-release-notes`.*

`spark.kubernetes.executor.useDriverPodIP` now defaults to `true`.

### Kubernetes driver pod proxy user

*Attribution: `2026-10-apache-spark-release-notes`.*

On Kubernetes, `--proxy-user` sets the driver pod’s `SPARK_USER`.

### Kubernetes executor allocation and status

*Attribution: `4.0-migration`.*

Spark allocates executor pods in batches of 10 and checks all containers when reporting pod status. Set `spark.kubernetes.allocation.batch.size=5` and `spark.kubernetes.executor.checkAllContainers=false` to restore the previous defaults.

### Kubernetes executor allocation batch size

*Attribution: `4.2-migration`.*

Spark allocates executor pods in batches of 20 by default. Set `spark.kubernetes.allocation.batch.size=10` to keep the 4.1 batch size.

### Kubernetes executor ConfigMap cleanup

*Attribution: `3.1.2`.*

Executor ConfigMaps carry an owner reference so Kubernetes can garbage-collect them when their owner is deleted. [SPARK-34948](https://issues.apache.org/jira/browse/SPARK-34948)

### Kubernetes executor exit codes

*Attribution: `3.4.4`.*

Spark reports the exit code of the executor container in a Kubernetes pod, including pods with multiple containers. [SPARK-49804](https://issues.apache.org/jira/browse/SPARK-49804)

### Kubernetes executor ingress

*Attribution: `4.2-migration`.*

Spark creates a `NetworkPolicy` by default that limits executor pod ingress to the driver and peer executors in the same job. Set `spark.kubernetes.driver.pod.excludedFeatureSteps=org.apache.spark.deploy.k8s.features.NetworkPolicyFeatureStep` to skip this policy.

### Kubernetes executor native libraries

*Attribution: `2026-10-apache-spark-release-notes`.*

Use `spark.executor.extraLibraryPath` to add native-library paths for Kubernetes executors.

### Kubernetes executor PVC reuse

*Attribution: `3.4.4`.*

Spark uses the pod creation timeout to decide when a Kubernetes executor's persistent volume claim is old enough to reuse. [SPARK-49385](https://issues.apache.org/jira/browse/SPARK-49385)

### Kubernetes pod names

*Attribution: `3.3.2`.*

Spark follows Kubernetes DNS subdomain rules for pod names. A dotted name such as `etl.daily` is valid for `spark.kubernetes.driver.pod.name`. [SPARK-39614](https://issues.apache.org/jira/browse/SPARK-39614)

### Kubernetes PVC access mode

*Attribution: `4.0-migration`.*

Spark requests `ReadWriteOncePod` for persistent volume claims by default. Set `spark.kubernetes.legacy.useReadWriteOnceAccessMode=true` to request `ReadWriteOnce`.

### Kubernetes PVC cleanup

*Attribution: `3.2.3`.*

With `spark.kubernetes.driver.ownPersistentVolumeClaim=false`, the Spark driver skips PVC cleanup. [SPARK-39965](https://issues.apache.org/jira/browse/SPARK-39965)

### Kubernetes PVC reuse and shuffle recovery

*Attribution: `3.2.0`.*

Set `spark.kubernetes.driver.ownPersistentVolumeClaim=true` and `spark.kubernetes.driver.reusePersistentVolumeClaim=true` to let the driver retain and reassign on-demand executor claims. For shuffle recovery from a reused local-storage PVC, set `spark.shuffle.sort.io.plugin.class=org.apache.spark.shuffle.KubernetesLocalDiskShuffleDataIO`. [SPARK-35182](https://issues.apache.org/jira/browse/SPARK-35182), [SPARK-35593](https://issues.apache.org/jira/browse/SPARK-35593)

### Kubernetes resource name prefixes

*Attribution: `3.2.4`.*

Spark replaces a leading digit in a Kubernetes resource name prefix with `x`. For example, `1job` becomes `xjob`. [SPARK-42906](https://issues.apache.org/jira/browse/SPARK-42906)

### Kubernetes service accounts and image pulls

*Attribution: `2.4.8`.*

Kubernetes executor pods can use the same service account as the driver pod, so image pull secrets attached to that account work for both. [SPARK-27872](https://issues.apache.org/jira/browse/SPARK-27872)

### Kubernetes volume mounts

*Attribution: `2.4.0`.*

Set `spark.kubernetes.executor.volumes.emptyDir.scratch.mount.path=/scratch` to give each executor an `emptyDir` volume at `/scratch`. Use the `spark.kubernetes.driver.volumes` prefix for driver pod mounts. [SPARK-23529](https://issues.apache.org/jira/browse/SPARK-23529)

### Kubernetes volume subpaths

*Attribution: `3.0.0`.*

Use `spark.kubernetes.executor.volumes.persistentVolumeClaim.data.mount.subPath=training` alongside the volume's mount path to mount only its `training` directory. Driver volumes accept the same `mount.subPath` setting under the driver prefix. [SPARK-25960](https://issues.apache.org/jira/browse/SPARK-25960)

### Kubernetes volumes in client mode

*Attribution: `3.2.2`.*

Kubernetes client-mode applications can mount persistent volumes configured with a storage class. [SPARK-38379](https://issues.apache.org/jira/browse/SPARK-38379)

### Newly created Kubernetes PVCs

*Attribution: `3.2.4`.*

Spark excludes recently created claims from the previous executor allocation batch when selecting Kubernetes PVCs for reuse. [SPARK-41388](https://issues.apache.org/jira/browse/SPARK-41388)

### On-demand Kubernetes volume claims

*Attribution: `3.1.1`.*

Spark can create persistent volume claims for executors on demand and delete them when the owning pods are removed. Set the executor `persistentVolumeClaim` volume’s `options.claimName` to `OnDemand` and supply its storage class, size limit, and mount path. [SPARK-32971](https://issues.apache.org/jira/browse/SPARK-32971), [SPARK-32997](https://issues.apache.org/jira/browse/SPARK-32997)

### Optional Kubernetes deploy mode

*Attribution: `3.2.4`.*

Kubernetes submissions can omit `--deploy-mode` and use the default client mode. [SPARK-42785](https://issues.apache.org/jira/browse/SPARK-42785)

### Pending Kubernetes executor pods

*Attribution: `3.2.0`.*

Set `spark.kubernetes.allocation.maxPendingPods` to cap the number of executor pods that can be pending during allocation, for example `--conf spark.kubernetes.allocation.maxPendingPods=20`. [SPARK-36052](https://issues.apache.org/jira/browse/SPARK-36052)

### Proxy users on Kubernetes

*Attribution: `3.2.4`.*

Kubernetes cluster submissions honor the proxy user supplied with `spark-submit --proxy-user alice`. [SPARK-39399](https://issues.apache.org/jira/browse/SPARK-39399)

### RDD resource profiles on Kubernetes

*Attribution: `3.1.1`.*

Kubernetes supports stage-level resource scheduling. Attach an executor and task `ResourceProfile` to the RDD with `rdd.withResources(profile)` in Scala or PySpark to request resources for its stage. [SPARK-29150](https://issues.apache.org/jira/browse/SPARK-29150), [SPARK-33288](https://issues.apache.org/jira/browse/SPARK-33288), [SPARK-29641](https://issues.apache.org/jira/browse/SPARK-29641)

### Remote JARs on Kubernetes

*Attribution: `3.2.4`.*

Kubernetes cluster submissions honor remote dependency URIs in `spark.jars`, such as `--conf spark.jars=https://artifacts.example.org/dependency.jar`. [SPARK-40817](https://issues.apache.org/jira/browse/SPARK-40817)

### Stable Kubernetes resource manager API

*Attribution: `4.2.0`.*

`SparkPod`, `KubernetesConf`, `KubernetesUtils`, and the driver specification and builder are stable API surfaces with Java-friendly factories and getters.

### Total executor cores on Kubernetes

*Attribution: `3.4.2`.*

`spark-submit` accepts `--total-executor-cores` for Kubernetes deployments. [SPARK-45670](https://issues.apache.org/jira/browse/SPARK-45670)

### User-provided Hadoop on Kubernetes

*Attribution: `2.4.8`.*

Spark 2.4.8 supports running on Kubernetes with a user-provided Hadoop installation. [SPARK-29574](https://issues.apache.org/jira/browse/SPARK-29574)


## YARN applications, resources, and credentials

### Auxiliary shuffle service on secure YARN

*Attribution: `1.2.2`.*

Spark 1.2.2 fixes an issue with the YARN auxiliary shuffle service when YARN runs in secure mode. [SPARK-5655](http://issues.apache.org/jira/browse/SPARK-5655)

### Custom YARN GPU and FPGA resource names

*Attribution: `3.2.1`.*

Spark's `gpu` and `fpga` resource requests can map to custom YARN resource types, so applications can use Spark's resource names on clusters that use different names. [SPARK-37208](https://issues.apache.org/jira/browse/SPARK-37208)

### Dynamic executor allocation on YARN

*Attribution: `1.2.0`.*

Spark can add and remove executors as application demand changes. In 1.2.0, dynamic allocation is available only on YARN. [SPARK-3174](https://issues.apache.org/jira/browse/SPARK-3174)

### Executor decommissioning on YARN

*Attribution: `3.4.0`.*

YARN supports executor decommissioning with `spark.shuffle.service.enabled=false`. When storage decommissioning is enabled, both `spark.storage.decommission.rddBlocks.enabled` and `spark.storage.decommission.shuffleBlocks.enabled` now default to `true`. [SPARK-30835](https://issues.apache.org/jira/browse/SPARK-30835), [SPARK-40198](https://issues.apache.org/jira/browse/SPARK-40198)

### Experimental YARN deployment

*Attribution: `0.6.0`.*

Running Spark on Hadoop YARN requires the separate experimental YARN branch. [YARN deployment guide](https://spark.apache.org/docs/0.6.0/running-on-yarn.html)

### Extra files on YARN

*Attribution: `0.9.0`.*

YARN submissions can now distribute extra files with the application.

### Launching on YARN 2.5.0 and later

*Attribution: `1.2.2`.*

Spark 1.2.2 fixes a launch failure on YARN 2.5.0 and later. [SPARK-4267](http://issues.apache.org/jira/browse/SPARK-4267)

### Long-running applications on secured YARN

*Attribution: `1.4.0`.*

Spark supports running long-lived applications on secured YARN clusters. [SPARK-5342](https://issues.apache.org/jira/browse/SPARK-5342)

### PySpark on YARN

*Attribution: `1.0.0`.*

PySpark applications can now run on YARN.

### SparkR on YARN

*Attribution: `1.5.0`.*

SparkR applications can run in YARN cluster deploy mode. [SPARK-6797](https://issues.apache.org/jira/browse/SPARK-6797)

### YARN 2.2 and newer

*Attribution: `0.8.1`.*

Spark 0.8.1 supports the YARN 2.2+ API and ships a precompiled binary for YARN 2.2. For a source build, use the build instructions for your YARN version. [YARN deployment guide](https://spark.apache.org/docs/0.8.1/running-on-yarn.html)

### YARN application master user override

*Attribution: `3.4.4`.*

The YARN application master honors the `SPARK_USER` environment variable when it is explicitly set. [SPARK-49760](https://issues.apache.org/jira/browse/SPARK-49760)

### YARN ApplicationMaster JVM defaults

*Attribution: `4.2.0`.*

Use `spark.yarn.am.defaultJavaOptions` to supply default JVM options for the YARN ApplicationMaster.

### YARN authentication and HDFS credentials

*Attribution: `1.0.0`.*

Spark authenticates job submission on secured Hadoop/YARN clusters, securely transfers HDFS credentials, and authenticates communication between components.

### YARN executor classpath

*Attribution: `0.9.2`.*

Secondary JARs supplied with a YARN application are now on the executors’ classpath, so tasks can load classes from those JARs. [SPARK-1870](https://issues.apache.org/jira/browse/SPARK-1870)

### YARN on EC2

*Attribution: `1.4.0`.*

The Spark EC2 scripts support launching clusters that run Spark on YARN. [SPARK-3674](https://issues.apache.org/jira/browse/SPARK-3674)

### YARN resource distribution

*Attribution: `2.4.8`.*

Spark merges submitted resources into existing `spark.yarn.dist.*` lists, preserving the resources already configured for distribution. [SPARK-27575](https://issues.apache.org/jira/browse/SPARK-27575)

### YARN support in the main distribution

*Attribution: `0.8.0`.*

The main Spark distribution supports running Spark jobs on YARN, including on secured YARN clusters.


## Standalone clusters and REST submission

### Application links in the Standalone UI

*Attribution: `3.5.4`.*

The Standalone master and application pages hide links to the application UI when that UI is disabled. [SPARK-50021](https://issues.apache.org/jira/browse/SPARK-50021), [SPARK-50022](https://issues.apache.org/jira/browse/SPARK-50022)

### Application names in Standalone REST submissions

*Attribution: `3.5.4`.*

The Standalone REST submission server passes the submitted `spark.app.name` property through to `spark-submit`. [SPARK-50195](https://issues.apache.org/jira/browse/SPARK-50195)

### Application user in standalone and Mesos modes

*Attribution: `0.8.1`.*

Spark applications can run as a different user in standalone and Mesos modes.

### Failed nodes can rejoin

*Attribution: `0.6.2`.*

A node that recovers from a failure can rejoin the running cluster.

### HDFS data locality in standalone mode

*Attribution: `0.6.1`.*

The standalone scheduler now receives worker hostnames so it can place tasks near their HDFS input.

### Multiple standalone workers per host

*Attribution: `0.7.2`.*

In standalone mode, you can launch more than one worker process on a single host.

### REST kill responses in spark-submit

*Attribution: `3.5.4`.*

`spark-submit --kill` displays the response from the Standalone REST API. [SPARK-50210](https://issues.apache.org/jira/browse/SPARK-50210)

### REST Submission API server information

*Attribution: `3.5.5`.*

The REST Submission API omits Jetty server information from its responses.

### Standalone application history

*Attribution: `2.0.0`.*

Use the Spark History Server for completed applications. The standalone Master no longer serves application history.

### Standalone application links to the History Server

*Attribution: `4.0.0-update-2`.*

Set `spark.master.ui.historyServerUrl` on the Standalone master to point application pages to the History Server. [SPARK-45774](https://issues.apache.org/jira/browse/SPARK-45774)

### Standalone cluster deployment

*Attribution: `0.6.0`.*

Deploy Spark and install Java on each machine to run a standalone Spark cluster without an external cluster manager. [Standalone deployment guide](https://spark.apache.org/docs/0.6.0/spark-standalone.html)

### Standalone cluster state as JSON

*Attribution: `0.7.0`.*

The standalone deployment web UI exposes JSON endpoints for querying cluster state.

### Standalone daemon memory

*Attribution: `0.6.2`.*

Standalone cluster daemons now use `SPARK_DAEMON_MEMORY` in place of `SPARK_MEM`. The default is 512 MB.

```sh
export SPARK_DAEMON_MEMORY=512m
```

### Standalone default core limit

*Attribution: `0.9.0`.*

Standalone administrators can set a default core limit for applications that omit their own limit. These applications previously took every available core.

### Standalone driver submission

*Attribution: `0.9.0`.*

Use `org.apache.spark.deploy.Client` to submit a driver that runs on a standalone cluster. [Standalone driver submission](https://spark.apache.org/docs/0.9.0/spark-standalone.html#launching-applications-inside-the-cluster)

### Standalone job placement

*Attribution: `0.6.1`.*

Set `spark.deploy.spreadOut=true` to spread jobs across more standalone workers.

*Attribution: `0.7.0`.*

Standalone deployment spreads jobs across workers by default.

### Standalone master failover

*Attribution: `0.8.1`.*

Use ZooKeeper-backed high availability to let a standalone cluster recover from a master failure. [Standalone high-availability setup](https://spark.apache.org/docs/0.8.1/spark-standalone.html#high-availability)

### Standalone Master REST API

*Attribution: `4.1-migration`.*

The Standalone Master provides its REST API by default. Set `spark.master.rest.enabled=false` to disable it.

### Standalone Master REST API virtual threads

*Attribution: `4.2-migration`.*

The Standalone Master REST API uses virtual threads by default on Java 21 and later. Set `spark.master.rest.virtualThread.enabled=false` to use the previous thread model.

### Standalone PySpark scripts under IPython

*Attribution: `0.9.2`.*

You can now run standalone PySpark scripts under IPython. [SPARK-1134](https://issues.apache.org/jira/browse/SPARK-1134)

### Standalone REST submission default

*Attribution: `2.4.0`.*

The Standalone master's REST submission endpoint is disabled by default. To accept REST submissions, set `spark.master.rest.enabled=true` on the master. [SPARK-25088](https://issues.apache.org/jira/browse/SPARK-25088)

### Standalone REST submission restrictions

*Attribution: `2026-10-apache-spark-release-notes`.*

Use `spark.master.rest.allowedAppResourcePatterns` to restrict application resources accepted by the Standalone Master REST server. The server also limits request body size.

### Standalone Worker JSON redaction

*Attribution: `4.2.0-update-2`.*

The standalone Worker UI's JSON endpoint redacts sensitive environment values and Java options.

### Standalone worker kill requests

*Attribution: `3.5.1`.*

The Standalone master rejects worker kill requests when worker decommissioning is disabled. [SPARK-46888](https://issues.apache.org/jira/browse/SPARK-46888)

### Task resource profiles on Standalone

*Attribution: `3.4.0`.*

Standalone supports stage-level profiles for task resources with dynamic allocation disabled. For example, in Scala use `rdd.withResources(new ResourceProfileBuilder().require(new TaskResourceRequests().cpus(2)).build())` to request two CPUs per task from the existing executors. [SPARK-39853](https://issues.apache.org/jira/browse/SPARK-39853), [SPARK-39062](https://issues.apache.org/jira/browse/SPARK-39062)

### Windows standalone executor cleanup

*Attribution: `0.7.3`.*

On Windows, standalone Spark clusters now terminate the executors when a job finishes or fails.

### Worker exceptions in the master log

*Attribution: `0.5.0`.*

Spark reports worker exceptions in the master log and automatically marks and filters duplicate errors.


## Mesos, EC2, and other deployment environments

### Automatic EC2 memory limit

*Attribution: `0.5.1`.*

The EC2 launch script sets Spark's memory limit automatically based on the machine's available RAM.

### Deploying Spark on Mesos

*Attribution: `0.8.0`.*

Include the Spark assembly JAR with a Mesos job to supply Spark to the workers. The default Mesos version is `0.13`.

### Docker on Mesos

*Attribution: `1.4.0`.*

Spark can use Docker containers when running on Mesos. [SPARK-2691](https://issues.apache.org/jira/browse/SPARK-2691)

### EC2 C3 instances

*Attribution: `0.9.1`.*

Spark’s EC2 launch scripts accept C3 instance types when provisioning a cluster.

### EC2 cluster launch

*Attribution: `0.7.0`.*

The EC2 scripts can launch either standalone or Mesos clusters and start Ganglia for cluster monitoring.

### EC2 instance and release selection

*Attribution: `0.8.0`.*

The EC2 launcher supports HVM instances, including the `cc1` and `cc2` families, and can launch clusters running a Spark maintenance release.

### EC2 launch scripts

*Attribution: `2.0.0`.*

Obtain the EC2 scripts from the standalone repository. [spark-ec2](https://github.com/amplab/spark-ec2)

### EC2 launch scripts and AMI discovery

*Attribution: `0.5.0`.*

The main Spark package includes the EC2 launch scripts. They can discover and launch the latest Spark AMI automatically.

### EC2 launches across availability zones

*Attribution: `0.6.2`.*

The EC2 launch scripts can deploy a single Spark cluster across multiple availability zones.

### EC2 r3.xlarge support

*Attribution: `1.0.1`.*

The EC2 launcher supports `r3.xlarge` instances when provisioning Spark clusters. [SPARK-1790](https://issues.apache.org/jira/browse/SPARK-1790)

### EC2 security group cleanup

*Attribution: `0.6.2`.*

The EC2 scripts can delete a cluster's security groups when you terminate the cluster.

### EC2 T2 instances

*Attribution: `1.0.2`.*

The EC2 launcher supports T2 instance types when provisioning Spark clusters.

### Mesos 0.9 compatibility

*Attribution: `0.5.0`.*

Spark 0.5.0 runs on Mesos 0.9. The Mesos web UI keeps a task history so you can find traces and logs for completed tasks.

### Mesos authentication and placement

*Attribution: `1.5.0`.*

Mesos deployments support framework authentication and Mesos roles. They can also constrain placement using Mesos agent attributes. [SPARK-6284](https://issues.apache.org/jira/browse/SPARK-6284), [SPARK-6707](https://issues.apache.org/jira/browse/SPARK-6707)

### Mesos cluster deploy mode

*Attribution: `1.4.0`.*

Mesos supports cluster deploy mode, which runs the Spark driver on the cluster. [SPARK-6338](https://issues.apache.org/jira/browse/SPARK-6338)

### Mesos executor modes

*Attribution: `2.0.0`.*

Coarse-grained Mesos mode can launch multiple executors. Fine-grained mode is deprecated.

### Mesos task result classpath

*Attribution: `0.7.3`.*

On Mesos, JARs added to a job are now on the classpath when Spark deserializes task results.

### Pausing EC2 spot clusters

*Attribution: `0.8.1`.*

The EC2 scripts support pausing clusters that use spot instances.

### Running Spark through SIMR

*Attribution: `0.8.1`.*

Spark supports deployment through SIMR (Spark in MapReduce).


## Security, authentication, and redaction

### Access-key redaction

*Attribution: `3.4.4`.*

Spark's default redaction pattern matches `accesskey`, so it covers keys such as `awsAccessKeyId`. [SPARK-48930](https://issues.apache.org/jira/browse/SPARK-48930)

### AES network authentication

*Attribution: `2.2.0`.*

With `spark.authenticate=true`, set `spark.network.crypto.enabled=true` to enable AES-based authentication and encryption for Spark's internal RPC connections.

### AES-GCM for RPC encryption

*Attribution: `3.4.4`.*

Spark 3.4.4 supports AES-GCM as an authenticated-encryption cipher for internal RPC traffic. [SPARK-47172](https://issues.apache.org/jira/browse/SPARK-47172)

### Credential redaction defaults

*Attribution: `2.4.8`.*

The default `spark.redaction.regex` covers configuration keys such as `oauthToken` and `fs.s3a.access.key`. [SPARK-26625](https://issues.apache.org/jira/browse/SPARK-26625), [SPARK-34811](https://issues.apache.org/jira/browse/SPARK-34811)

### Delegation tokens without Kerberos

*Attribution: `2026-10-apache-spark-release-notes`.*

Spark supports renewing and distributing delegation tokens without Kerberos. [Delegation tokens](https://issues.apache.org/jira/browse/SPARK-38954)

### Delegation-token diagnostics

*Attribution: `4.0.1-update-2`.*

When Hive or HBase delegation-token acquisition raises an exception, Spark logs the full stack trace. [SPARK-52613](https://issues.apache.org/jira/browse/SPARK-52613)

### History Server application log redaction

*Attribution: `3.0.3`.*

The History Server redacts sensitive attributes such as passwords in application logs. [SPARK-33504](https://issues.apache.org/jira/browse/SPARK-33504)

### JKS key passwords for RPC SSL

*Attribution: `4.0.0-update-2`.*

Use `spark.ssl.rpc.keyPassword` when the private key in an RPC JKS keystore has its own password. `spark.ssl.rpc.keyStorePassword` supplies the password for the keystore itself. [SPARK-46132](https://issues.apache.org/jira/browse/SPARK-46132)

### Launcher command redaction

*Attribution: `3.4.4`.*

The launcher redacts sensitive values when it prints the `Spark Command` line. [SPARK-49197](https://issues.apache.org/jira/browse/SPARK-49197)

### Redaction of map options in query plans

*Attribution: `3.0.3`.*

`explain()` applies redaction to map-valued options in its output. [SPARK-34970](https://issues.apache.org/jira/browse/SPARK-34970)

### Refreshing Kerberos configuration for JDBC

*Attribution: `3.1.2`.*

Add `.option("refreshKrb5Config", "true")` to a Kerberos JDBC read or write to refresh the Kerberos configuration before connecting. [SPARK-35226](https://issues.apache.org/jira/browse/SPARK-35226)

### Restrictive firewall rules

*Attribution: `1.1.0`.*

Spark supports deployments with tight firewall rules across all of its network ports. [SPARK-2157](https://issues.apache.org/jira/browse/SPARK-2157)

### S3 credentials from the environment

*Attribution: `0.7.0`.*

Set `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in the environment to supply credentials for S3 access.

### Spark UI configuration and redaction

*Attribution: `4.2.0`.*

Set `spark.ui.showErrorStacks=false` to hide stack traces on UI error pages or `spark.ui.contentSecurityPolicy.enabled=true` to send a Content-Security-Policy header, and use `spark.ui.jetty.sniHostCheckEnabled` to configure the Jetty SNI host check. Job descriptions on the Jobs and SQL execution pages honor `spark.sql.redaction.string.regex`, and Spark redacts credentials embedded in JDBC URLs.

### Spark UI security defaults

*Attribution: `2026-10-apache-spark-release-notes`.*

The Spark UI sends a Content-Security-Policy header by default through `spark.ui.contentSecurityPolicy.enabled`. The default for `spark.ui.xXssProtection` is now `0`.

### SQL reflection allowlist

*Attribution: `2026-10-apache-spark-release-notes`.*

Use `spark.sql.reflect.allowList` to restrict the Java methods that SQL `reflect` and `java_method` can invoke.

### SSL for Spark endpoints

*Attribution: `1.3.0`.*

Spark adds SSL encryption support for some of its communication endpoints. [SPARK-3883](https://issues.apache.org/jira/browse/SPARK-3883)

### Temporary storage permissions

*Attribution: `1.2.1`.*

Spark creates temporary storage with more restrictive file permissions, limiting access on shared hosts.

### Thrift Server metadata authorization

*Attribution: `4.2.0-update-2`.*

With AuthV2 enabled, the Thrift Server applies metadata authorization to `GetPrimaryKeys` and `GetCrossReference` requests.

### Thrift Server session restrictions

*Attribution: `2026-10-apache-spark-release-notes`.*

Thrift Server sessions reject attempts to set JVM system properties, including through `set:hiveconf`.

### Thrift Server string redaction

*Attribution: `3.3.0`.*

Configure `spark.sql.redaction.string.regex` to redact matching strings in the Thrift Server. [SPARK-36400](https://issues.apache.org/jira/browse/SPARK-36400)


## History Server, event logs, and application UI

### Event log exclusions

*Attribution: `4.1.0-update-2`.*

Set `spark.eventLog.excludedPatterns` to filter matching entries from the event log. [SPARK-52458](https://issues.apache.org/jira/browse/SPARK-52458)

### Event log rolling and compression

*Attribution: `4.0-migration`.*

Spark rolls and compresses event logs by default. Set `spark.eventLog.rolling.enabled=false` or `spark.eventLog.compress=false` to disable each behavior independently.

### File commit time in the SQL UI

*Attribution: `3.2.1`.*

The SQL tab shows file commit time for file writes, so you can see how much time a write spent committing its output. [SPARK-34399](https://issues.apache.org/jira/browse/SPARK-34399)

### History Server

*Attribution: `1.0.0`.*

Use the Spark History Server to view an application's web UI after the application finishes.

### History Server event-log scan batches

*Attribution: `3.4.0`.*

Set `spark.history.fs.update.batchSize=100` to limit the number of event-log entries parsed in one History Server update. [SPARK-39225](https://issues.apache.org/jira/browse/SPARK-39225)

### History Server hybrid store backend

*Attribution: `3.4.0`.*

When the History Server hybrid store is enabled, `spark.history.store.hybridStore.diskBackend` defaults to `ROCKSDB`. Set it to `LEVELDB` to select the previous disk backend. [SPARK-42277](https://issues.apache.org/jira/browse/SPARK-42277)

### History Server log directories

*Attribution: `4.2.0`.*

A History Server can read from multiple log directories and exclude directories from scanning by path pattern. It also exposes the Spark Connect tab.

### History Server name escaping

*Attribution: `3.5.8`.*

The History Server escapes application and user names when rendering them as HTML.

### Job and executor dashboards

*Attribution: `0.8.0`.*

Open the driver's web UI on port `4040` by default to inspect running, succeeded, and failed jobs. The UI shows percentiles for task runtime, shuffle data, and garbage collection, plus storage and task information per executor.

### Large strings in History UI event logs

*Attribution: `3.5.7`.*

The Spark History UI can load event logs containing strings longer than the previous 20,000,000-character parser limit.

### Large strings in the status store

*Attribution: `3.5.8`.*

Spark lifts Jackson’s JSON string-length limit for records read by `KVStoreScalaSerializer`.

### Named accumulators in the Spark UI

*Attribution: `1.1.0`.*

Give an accumulator a name to make it visible in the Spark UI. [SPARK-2380](https://issues.apache.org/jira/browse/SPARK-2380)

### On-demand loading of rolling event logs

*Attribution: `4.1.0-update-2`.*

The History Server supports loading rolling event logs on demand. [SPARK-52914](https://issues.apache.org/jira/browse/SPARK-52914)

### PySpark call sites in the application UI

*Attribution: `0.9.0`.*

The application UI shows the Python call site for each running PySpark job, so you can trace it back to the code that launched it.

### RDD memory dashboard

*Attribution: `0.7.0`.*

Find the dashboard URL in the `BlockManagerUI: Started BlockManager web UI at ...` log entry to inspect memory use per RDD. Set `spark.ui.port` to choose the dashboard port.

### Rolling event logs with missing status files

*Attribution: `3.3.4`.*

The History Server skips a rolling application event log if its application status file is missing. Keep the status file with the event segments when moving or restoring rolling logs. [SPARK-46012](https://issues.apache.org/jira/browse/SPARK-46012)

### Spark UI shutdown timeout

*Attribution: `4.0.0-update-2`.*

Set `spark.ui.jettyStopTimeout` to control how long the Spark UI's Jetty server has to shut down. [SPARK-46456](https://issues.apache.org/jira/browse/SPARK-46456)

### SQL plan comparison in the Spark UI

*Attribution: `4.2.0-update-2`.*

The SQL execution page supports searching for plan nodes and comparing the initial and final Adaptive Query Execution plans side by side.

### Thrift Server activity in the History Server

*Attribution: `3.0.0`.*

The History Server's JDBC/ODBC tab can display session and statement activity from SQL Thrift Server event logs. [SPARK-29724](https://issues.apache.org/jira/browse/SPARK-29724), [SPARK-29726](https://issues.apache.org/jira/browse/SPARK-29726)


## Metrics, listeners, logs, and diagnostics

### Application durations in the REST API

*Attribution: `3.2.4`.*

The `/api/v1/applications` endpoint reports elapsed durations for application attempts that previously returned `0`. [SPARK-42697](https://issues.apache.org/jira/browse/SPARK-42697)

### Application status and Prometheus metrics

*Attribution: `4.0.0`.*

`spark.metrics.appStatusSource.enabled` and `spark.ui.prometheus.enabled` default to `true`, enabling the application status metrics source and the application UI’s Prometheus endpoint.

### Archivable job logs

*Attribution: `0.8.0`.*

Use `JobLogger` to produce workload logs for archiving.

### Default console logging stream

*Attribution: `3.4.0`.*

Spark's default console logging goes to standard error. Include stderr when redirecting application output to capture Spark logs. [SPARK-40406](https://issues.apache.org/jira/browse/SPARK-40406)

### Log level at startup

*Attribution: `3.5.0`.*

Set `--conf spark.log.level=WARN` to apply the application log level when the Spark context starts. [SPARK-43782](https://issues.apache.org/jira/browse/SPARK-43782)

### Metrics integrations

*Attribution: `0.8.0`.*

Spark's metrics library can expose metrics through JMX and Ganglia.

### OpenTelemetry push metrics sink

*Attribution: `4.0.0-update-2`.*

Enable the `opentelemetry` Maven build profile with `-Popentelemetry` to build Spark with the OpenTelemetry push metrics sink. [SPARK-49241](https://issues.apache.org/jira/browse/SPARK-49241)

### Periodic Python worker tracebacks

*Attribution: `4.1.0-update-2`.*

Python workers can dump tracebacks periodically to help diagnose calls that stall. [SPARK-52579](https://issues.apache.org/jira/browse/SPARK-52579)

### Process names in Linux metrics

*Attribution: `4.0.1-update-2`.*

Spark can collect process-tree metrics for Linux processes whose `/proc/<pid>/stat` `comm` field contains spaces. [SPARK-52776](https://issues.apache.org/jira/browse/SPARK-52776)

### PySpark context logging

*Attribution: `4.0.1`.*

The PySpark context logger stops propagating its records to stdout.

### Python worker logging

*Attribution: `4.1.0-update-2`.*

Spark can capture Python worker logs from pandas and Arrow UDFs, UDTFs, and driver-side workers. [SPARK-53975](https://issues.apache.org/jira/browse/SPARK-53975), [SPARK-53976](https://issues.apache.org/jira/browse/SPARK-53976), [SPARK-53977](https://issues.apache.org/jira/browse/SPARK-53977), [SPARK-53978](https://issues.apache.org/jira/browse/SPARK-53978)

### RDD and job origins in logs

*Attribution: `0.6.0`.*

Spark logs identify which operation in the application produced each RDD or job they report.

### Spark driver plugins and executor metrics

*Attribution: `3.0.0`.*

A `SparkPlugin` can supply both a driver plugin and an executor plugin. Register executor gauges and counters from `ExecutorPlugin.init` through `PluginContext.metricRegistry()` to publish them through Spark's metrics system. [SPARK-29396](https://issues.apache.org/jira/browse/SPARK-29396), [SPARK-28091](https://issues.apache.org/jira/browse/SPARK-28091)

### Stage metrics with `SparkListener`

*Attribution: `0.7.2`.*

Use `SparkListener` to collect stage metrics, including task durations and bytes shuffled.

### StatsD metric filtering

*Attribution: `4.0.0`.*

The StatsD sink can filter metric names with a regular expression. In `metrics.properties`, set `*.sink.statsd.regex=.*jvm.*` for a sink configured as `statsd` to publish only matching metrics.

### Task names in logging

*Attribution: `4.0-migration`.*

The MDC key for task names is now `task_name`. Update log layouts or set `spark.log.legacyTaskNameMdc.enabled=true` to keep `mdc.taskName`.


## Launchers, configuration, and application lifecycle

### Beeline commands in background jobs

*Attribution: `3.2.3`.*

Beeline accepts `-e` to execute inline SQL when started as a background job. [SPARK-8731](https://issues.apache.org/jira/browse/SPARK-8731)

### Classpath settings with a proxy user

*Attribution: `3.4.0`.*

Spark rejects custom classpath settings when submitting with `--proxy-user` in cluster deploy mode. Remove the custom classpath settings from affected submissions. [SPARK-41958](https://issues.apache.org/jira/browse/SPARK-41958)

### Distributing JARs from the Spark shell

*Attribution: `0.7.3`.*

Set `ADD_JARS` when launching `spark-shell` to add JARs to the cluster. Spark sends those JARs to the workers.

```sh
ADD_JARS=/path/to/example.jar spark-shell
```

### Executor storage memory in the status tracker

*Attribution: `3.3.2`.*

`SparkStatusTracker.getExecutorInfos` reports on-heap and off-heap storage memory under their corresponding fields. Earlier reports could have those values swapped. [SPARK-41327](https://issues.apache.org/jira/browse/SPARK-41327)

### Exit status in application-end events

*Attribution: `4.0.0-update-2`.*

Spark listeners can read the application's exit status from `SparkListenerApplicationEnd` when the status is available. [SPARK-46399](https://issues.apache.org/jira/browse/SPARK-46399)

### Java module arguments for launched processes

*Attribution: `4.0.1`.*

Spark's launcher applies its Java module arguments to JVM processes it launches outside `SparkSubmit` as well.

### Launcher exit after application main

*Attribution: `4.1.0-update-2`.*

`SparkSubmit` has an opt-in setting to call `System.exit` when the application's `main` returns. This lets the launcher process exit even if non-daemon threads remain. [SPARK-48547](https://issues.apache.org/jira/browse/SPARK-48547)

### Launcher properties and defaults

*Attribution: `4.0.1`.*

The launcher consults properties files when determining whether to use remote mode. Pass `--load-spark-defaults` with `--properties-file` to load `spark-defaults.conf` alongside the specified file.

### Local IP binding

*Attribution: `0.6.1`.*

Spark can bind to a configurable local IP address.

### Netty block manager port

*Attribution: `1.2.1`.*

The Netty shuffle service now honors `spark.blockManager.port`, so deployments that pin the block manager port can use Netty with that setting. [SPARK-4837](https://issues.apache.org/jira/browse/SPARK-4837)

```properties
spark.blockManager.port=32000
```

### Query plans and generated code in a file

*Attribution: `3.0.0`.*

In Scala, call `df.queryExecution.debug.toFile("/tmp/spark-plan.txt")` to save a query plan and its generated code together. [SPARK-26023](https://issues.apache.org/jira/browse/SPARK-26023)

### SQL plan downloads

*Attribution: `4.1.0-update-2`.*

The Spark UI's SQL execution page can download a query plan in SVG, DOT, or text format. [SPARK-51629](https://issues.apache.org/jira/browse/SPARK-51629)

### Terminal and pipe detection in Spark launch scripts

*Attribution: `3.5.6-update-2`.*

`load-spark-env.sh` uses a portable check to detect terminals and pipes when launching Spark. [SPARK-50416](https://issues.apache.org/jira/browse/SPARK-50416)

### Unified application submission

*Attribution: `1.0.0`.*

Use `spark-submit` to submit applications through the same command across cluster managers, including local mode, Mesos, and YARN.

```sh
spark-submit --class example.Main --master local app.jar
```

### Worker directory cleanup

*Attribution: `4.0-migration`.*

Standalone workers periodically clean up worker and stopped-application directories by default. Set `spark.worker.cleanup.enabled=false` to restore the previous behavior.

### Zero GPU or FPGA resource requests

*Attribution: `3.4.2`.*

A resource amount of `0` overrides a GPU or FPGA request inherited from `spark-defaults.conf`. For example, submit with `--conf spark.executor.resource.gpu.amount=0` to cancel an inherited executor GPU request. [SPARK-44134](https://issues.apache.org/jira/browse/SPARK-44134)
