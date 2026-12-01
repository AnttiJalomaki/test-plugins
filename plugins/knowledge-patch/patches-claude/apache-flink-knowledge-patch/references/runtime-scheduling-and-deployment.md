# Runtime, Scheduling, and Deployment

## Java and runtime dependencies

### Java 11 is the minimum and Java 17 is the default (2.0.0)

Flink switches the default and recommended Java version from 11 to 17 for Docker images and source builds. Java 21 is officially supported, and support for Java 8 ends.

### Pekko RPC uses Netty 4 (1.20.1)

Flink upgrades Pekko from 1.0.1 to 1.1.2 and removes Netty 3. Netty 4 allocates slightly more memory by default, which can affect deployments with tight memory limits.

### LZ4 dependency version (2.2.1)

Flink updates its `lz4-java` dependency to `1.10.3`. [FLINK-39139](https://issues.apache.org/jira/browse/FLINK-39139)

## Application lifecycle and high availability

### Application lifecycle and archives (2.3-migration)

Applications group jobs and have their own **Applications** tab, with links from jobs to their owning application. The REST API supports listing, inspection, cancellation, and asynchronous submission. [FLINK-38755](https://issues.apache.org/jira/browse/FLINK-38755)

- `GET /applications/overview`
- `GET /applications/:applicationid`
- `POST /applications/:applicationid/cancel`
- `POST /jars/:jarid/run-application`

Archives are keyed by both cluster and application ID. `cluster.id` defaults to the all-zero UUID, `historyserver.archive.clean-expired-applications` to `false`, and `historyserver.archive.retained-applications` to `-1`. The default `execution.terminate-application-on-any-job-terminated-exceptionally: true` terminates an application when any of its jobs terminates exceptionally. [Application lifecycle](https://nightlies.apache.org/flink/flink-docs-release-2.3/docs/internals/application_lifecycle/)

### Application high-availability recovery (2.3-migration)

During HA recovery, Flink automatically re-executes incomplete session-mode applications and matches jobs by name when recovering an application with multiple batch jobs. The REST API also exposes application-level failures and JobManager configuration. [FLINK-38972](https://issues.apache.org/jira/browse/FLINK-38972)

## Submission, user libraries, and Kubernetes deployment

### User-library symlinks are followed (1.20.1)

Flink follows symbolic links in `usrlib` when loading user libraries.

### Native Kubernetes accepts job JARs on the system classpath (2.0.1)

Jobs in native Kubernetes mode can start with a job JAR already on the system classpath. [FLINK-33926](https://issues.apache.org/jira/browse/FLINK-33926)

### Embedded SQL Client deployment works on Kubernetes (2.0.1)

Flink fixes a `FileNotFoundException` when deploying the SQL Client in embedded mode on Kubernetes. [FLINK-37337](https://issues.apache.org/jira/browse/FLINK-37337)

### `flink run -sae` preserves the job at submission (1.20.3)

Flink fixes a regression where submitting a job with `flink run -sae` could kill the job during submission. [FLINK-38098](https://issues.apache.org/jira/browse/FLINK-38098)

## YARN filesystem and REST configuration

### YARN jobs accept `fs.default-scheme` (1.20.1)

Flink jobs can run on YARN with `fs.default-scheme` set.

### REST binding on dual-network YARN clusters (1.20.4)

Flink honors an explicitly configured `rest.bind-address` on Hadoop YARN clusters with two networks. [FLINK-35332](https://issues.apache.org/jira/browse/FLINK-35332)

## Scheduling, resource changes, and partition selection

### Adaptive Scheduler can wait for resources before scaling (2.0-migration)

`jobmanager.adaptive-scheduler.executing.resource-stabilization-timeout` controls how long the JobManager can wait after a resource change for sufficient resources before scaling. `jobmanager.adaptive-scheduler.min-parallelism-increase` is deprecated.

### Kubernetes downscaling packs tasks onto fewer TaskManagers (1.20.2)

During downscaling, the Adaptive Scheduler now tries by default to concentrate tasks on fewer TaskManagers so that whole TaskManagers can be released. Set this option to retain the previous placement strategy. [FLINK-33977](https://issues.apache.org/jira/browse/FLINK-33977)

```yaml
jobmanager.adaptive-scheduler.prefer-minimal-taskmanagers: false
```

### Balanced task scheduling (2.2-migration)

Flink offers a scheduling strategy that spreads task load across TaskManagers. [Balanced task scheduling](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/deployment/tasks-scheduling/balanced_tasks_scheduling/)

### TaskManager allocation after failover (1.20.4)

Flink fixes a failover case where slot reallocation could start extra TaskManagers and then fail to release them. [FLINK-37813](https://issues.apache.org/jira/browse/FLINK-37813)

### Adaptive downstream channel selection

**2.3-migration.**

Enable `taskmanager.network.adaptive-partitioner.enabled` to select the least-loaded channel among those examined. The option defaults to `false`, and `taskmanager.network.adaptive-partitioner.max-traverse-size` defaults to four channels. [FLINK-31655](https://issues.apache.org/jira/browse/FLINK-31655)

**2.3.0.**

Adaptive downstream channel selection applies to edges that use `RebalancePartitioner` or `RescalePartitioner`. [FLIP-339](https://cwiki.apache.org/confluence/x/nYyzDw)

## Watermark idleness and alignment

### Backpressure pauses watermark idleness accounting (1.20.1)

Time spent backpressured or blocked is excluded from a subtask's watermark idleness timeout.

### Watermark alignment buffers updates by default (2.3-migration)

`pipeline.watermark-alignment.buffer-size` defaults to `3`, delaying alignment by three update intervals so sources pause later during backlog processing. This can increase state in windowed and temporal operators. Set it to `0` to restore Flink 2.2 behavior. [FLINK-37399](https://issues.apache.org/jira/browse/FLINK-37399)

### Watermark alignment progresses after split assignment (1.20.2)

Flink fixes a watermark-alignment deadlock that could occur when the source had no more splits to assign. [FLINK-37670](https://issues.apache.org/jira/browse/FLINK-37670)

### Custom watermark strategies can use metrics (1.20.2)

Using a `MetricGroup` in a custom `WatermarkStrategy` works without the stack overflow fixed in this release. [FLINK-37545](https://issues.apache.org/jira/browse/FLINK-37545)

## Batch job graphs and exchanges

### Batch job graphs accept broadcast edges (2.0.1)

Batch jobs can start when their submitted `JobGraph` contains a broadcast edge. [FLINK-37576](https://issues.apache.org/jira/browse/FLINK-37576)

### Batch exchanges shuffle binary keys correctly (1.20.2)

Batch SQL exchanges route records correctly when the shuffle key is binary. [FLINK-37833](https://issues.apache.org/jira/browse/FLINK-37833)

## Kubernetes Operator deployment and job lifecycle

### `FlinkDeployment` reports a `Running` condition (Kubernetes Operator 1.15.0)

The operator exposes a Kubernetes `Running` condition in `FlinkDeployment.status.conditions`, so scripts and controllers can wait for the deployment to become ready.

```sh
kubectl wait flinkdeployment/my-job --for=condition=Running --timeout=120s
```

### Supported Flink versions (Kubernetes Operator 1.15.0)

Kubernetes Operator 1.15.0 supports Flink 2.2.x, 2.1.x, 2.0.x, 1.20.x, and 1.19.x.

### Stateful upgrades tolerate slow JobManager startup (Kubernetes Operator 1.15.0)

Savepoint and last-state upgrades preserve job state when the JobManager is slow to start.

### Health checks respect terminal job states (Kubernetes Operator 1.15.0)

Cluster and job health checks leave jobs in `FINISHED` or `FAILED` state stopped.

### Session-job deletion can cancel a running job (Kubernetes Operator 1.15.0)

The operator can be configured to cancel a running session job when its `FlinkSessionJob` resource is deleted. Deletion cleanup can proceed when the session cluster is temporarily unreachable.

### Recovered session clusters retain JobManager ownership (Kubernetes Operator 1.15.0)

JobManager Deployments recreated during session-cluster recovery receive `ownerReferences` so Kubernetes can garbage-collect them.

### Archived Kubernetes Operator Helm charts

The release archive publishes the operator's versioned Helm chart as `flink-kubernetes-operator-<version>-helm.tgz`. The 1.14.0 chart is available for deployments pinned to that operator release, which lists Flink 1.19.x, 1.20.x, 2.0.x, and 2.1.x as compatible runtimes. [Archived Helm chart](https://archive.apache.org/dist/flink/flink-kubernetes-operator-1.14.0//flink-kubernetes-operator-1.14.0-helm.tgz) [Operator 1.14.0 downloads](https://flink.apache.org/downloads/#apache-flink-kubernetes-operator-1140)

## Flink Agents distribution and submission

### Flink 2.3 is the default distribution (Flink Agents 0.3.1)

Flink Agents 0.3.1 adds a distribution for Flink 2.3 and makes it the default. [#856](https://github.com/apache/flink-agents/pull/856)

### Custom job names (Flink Agents 0.3.0)

Flink Agents jobs can be submitted with a custom name.

### Installation Import Wizard (Flink Agents 0.3.0)

Flink Agents adds an Import Wizard for installation.

## Flink archives and maintenance policy

### Flink binary and source archives

The Flink 2.3.0 binary is `flink-2.3.0-bin-scala_2.12.tgz` and the source archive is `flink-2.3.0-src.tgz`. Use the release archive for older builds such as 2.0.2, including their checksums and signatures. [Flink 2.3.0 downloads](https://flink.apache.org/downloads/#apache-flink-230) [Release archive](https://archive.apache.org/dist/flink/)

### Maintenance window for older Flink minors

The current and previous minor lines receive critical bug fixes. When a new minor ships, the line leaving that window gets one final patch release for resolved critical or blocker issues. [Update policy](https://flink.apache.org/downloads/#update-policy-for-old-releases)
