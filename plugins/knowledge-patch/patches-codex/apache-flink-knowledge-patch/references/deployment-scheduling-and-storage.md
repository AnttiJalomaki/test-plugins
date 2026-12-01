# Deployment, Scheduling, and Storage

## Application submission and recovery

### Application mode replaces per-job deployment (Flink 2.0-migration)

Per-job deployment is removed and SQL Gateway can submit SQL jobs in application mode. For Kubernetes application submissions, replace `flink run-application` with `flink run -t kubernetes-application`.

### Application lifecycle and archives (Flink 2.3-migration)

Applications group jobs and have their own **Applications** tab, with links from jobs to their owning application. The REST API supports listing, inspection, cancellation, and asynchronous submission. [FLINK-38755](https://issues.apache.org/jira/browse/FLINK-38755)

- `GET /applications/overview`
- `GET /applications/:applicationid`
- `POST /applications/:applicationid/cancel`
- `POST /jars/:jarid/run-application`

Archives are keyed by both cluster and application ID. `cluster.id` defaults to the all-zero UUID, `historyserver.archive.clean-expired-applications` to `false`, and `historyserver.archive.retained-applications` to `-1`. The default `execution.terminate-application-on-any-job-terminated-exceptionally: true` terminates an application when any of its jobs terminates exceptionally. [Application lifecycle](https://nightlies.apache.org/flink/flink-docs-release-2.3/docs/internals/application_lifecycle/)

### Application high-availability recovery (Flink 2.3-migration)

During HA recovery, Flink automatically re-executes incomplete session-mode applications and matches jobs by name when recovering an application with multiple batch jobs. The REST API also exposes application-level failures and JobManager configuration. [FLINK-38972](https://issues.apache.org/jira/browse/FLINK-38972)

### `flink run -sae` preserves the job at submission (Flink 1.20.3)

Flink fixes a regression where submitting a job with `flink run -sae` could kill the job during submission. [FLINK-38098](https://issues.apache.org/jira/browse/FLINK-38098)

### Native Kubernetes accepts job JARs on the system classpath (Flink 2.0.1)

Jobs in native Kubernetes mode can start with a job JAR already on the system classpath. [FLINK-33926](https://issues.apache.org/jira/browse/FLINK-33926)

### Embedded SQL Client deployment works on Kubernetes (Flink 2.0.1)

Flink fixes a `FileNotFoundException` when deploying the SQL Client in embedded mode on Kubernetes. [FLINK-37337](https://issues.apache.org/jira/browse/FLINK-37337)

### Batch job graphs accept broadcast edges (Flink 2.0.1)

Batch jobs can start when their submitted `JobGraph` contains a broadcast edge. [FLINK-37576](https://issues.apache.org/jira/browse/FLINK-37576)

## Task placement, scaling, and network exchanges

### Kubernetes downscaling packs tasks onto fewer TaskManagers (Flink 1.20.2)

During downscaling, the Adaptive Scheduler now tries by default to concentrate tasks on fewer TaskManagers so that whole TaskManagers can be released. Set this option to retain the previous placement strategy. [FLINK-33977](https://issues.apache.org/jira/browse/FLINK-33977)

```yaml
jobmanager.adaptive-scheduler.prefer-minimal-taskmanagers: false
```

### Adaptive Scheduler local recovery is opt-in (Flink 2.0-migration)

The Adaptive Scheduler now honors `execution.state-recovery.from-local`, which defaults to `false`. To enable task-local recovery, set `execution.state-recovery.from-local: true` and remove the old `state.backend.local-recovery` setting.

### Adaptive Scheduler can wait for resources before scaling (Flink 2.0-migration)

`jobmanager.adaptive-scheduler.executing.resource-stabilization-timeout` controls how long the JobManager can wait after a resource change for sufficient resources before scaling. `jobmanager.adaptive-scheduler.min-parallelism-increase` is deprecated.

### Balanced task scheduling (Flink 2.2-migration)

Flink offers a scheduling strategy that spreads task load across TaskManagers. [Balanced task scheduling](https://nightlies.apache.org/flink/flink-docs-release-2.2/docs/deployment/tasks-scheduling/balanced_tasks_scheduling/)

### TaskManager allocation after failover (Flink 1.20.4)

Flink fixes a failover case where slot reallocation could start extra TaskManagers and then fail to release them. [FLINK-37813](https://issues.apache.org/jira/browse/FLINK-37813)

### Adaptive downstream partition selection

*Flink 2.3-migration.*

Enable `taskmanager.network.adaptive-partitioner.enabled` to select the least-loaded channel among those examined. The option defaults to `false`, and `taskmanager.network.adaptive-partitioner.max-traverse-size` defaults to four channels. [FLINK-31655](https://issues.apache.org/jira/browse/FLINK-31655)

*Flink 2.3.0.*

Adaptive downstream channel selection applies to edges that use `RebalancePartitioner` or `RescalePartitioner`. [FLIP-339](https://cwiki.apache.org/confluence/x/nYyzDw)

### Batch exchanges shuffle binary keys correctly (Flink 1.20.2)

Batch SQL exchanges route records correctly when the shuffle key is binary. [FLINK-37833](https://issues.apache.org/jira/browse/FLINK-37833)

### Tiered storage works with buffer debloating (Flink 2.0.1)

Flink supports using tiered storage and buffer debloating together. [FLINK-37783](https://issues.apache.org/jira/browse/FLINK-37783)

## Filesystems, libraries, and container startup

### Experimental native S3 filesystem

*Flink 2.3.0.*

The native S3 plugin is experimental in 2.3 and also registers the `s3a://` URI scheme. Its `s3.*` options configure multipart uploads, asynchronous I/O, read buffering, and bulk copies. [Native S3 filesystem](https://nightlies.apache.org/flink/flink-docs-release-2.3/docs/deployment/filesystems/s3/)

```yaml
s3.upload.min.part.size: 5MB
s3.upload.max.concurrent.uploads: 4
s3.async.enabled: true
s3.read.buffer.size: 64KB
s3.bulk-copy.enabled: true
```

*Flink 2.3-migration.*

Install `flink-s3-fs-native` in the plugins directory to use `s3://` URIs, including for exactly-once streaming sinks. The plugin supports IAM Roles for Service Accounts and uses `s3.*` settings such as `s3.region`, `s3.endpoint`, `s3.path-style-access`, `s3.access-key`, and `s3.secret-key`. [Native S3 filesystem](https://nightlies.apache.org/flink/flink-docs-release-2.3/docs/deployment/filesystems/s3/)

*release-announcements.*

Flink 2.3's `flink-s3-fs-native` plugin provides S3 access without requiring Hadoop libraries for the filesystem. [Native S3 announcement](https://flink.apache.org/2026/06/26/announcing-native-s3-fs/)

### The `gs://` filesystem retries affected HTTP 503 responses (Flink 2.1.3)

The filesystem retries HTTP `503 Service Unavailable` responses that its previous storage client dependency failed to retry. [FLINK-39136](https://issues.apache.org/jira/browse/FLINK-39136)

### User-library symlinks are followed (Flink 1.20.1)

Flink follows symbolic links in `usrlib` when loading user libraries.

### YARN jobs accept `fs.default-scheme` (Flink 1.20.1)

Flink jobs can run on YARN with `fs.default-scheme` set.

### Pekko RPC uses Netty 4 (Flink 1.20.1)

Flink upgrades Pekko from 1.0.1 to 1.1.2 and removes Netty 3. Netty 4 allocates slightly more memory by default, which can affect deployments with tight memory limits.

### REST binding on dual-network YARN clusters (Flink 1.20.4)

Flink honors an explicitly configured `rest.bind-address` on Hadoop YARN clusters with two networks. [FLINK-35332](https://issues.apache.org/jira/browse/FLINK-35332)

### Docker images set the runtime user with `USER` (Flink 1.20.4)

Flink's Docker images set the runtime user through the Dockerfile `USER` instruction, replacing the use of `gosu` at startup. [FLINK-37881](https://issues.apache.org/jira/browse/FLINK-37881)

### Pre-bundled Hadoop JARs and checksums (downloads-and-release-history)

The pre-bundled Hadoop 2.8.3, 2.7.5, 2.6.5, and 2.4.1 JARs use the Maven artifact `org.apache.flink:flink-shaded-hadoop-2-uber` and append `-10.0` to the Hadoop version, for example `2.8.3-10.0`. The linked checksum sidecars end in `.jar.sha1` and use SHA-1. [Additional components](https://flink.apache.org/downloads/#additional-components)

## Kubernetes Operator lifecycle and runtime compatibility

### Supported Flink versions (Kubernetes Operator 1.15.0)

Kubernetes Operator 1.15.0 supports Flink 2.2.x, 2.1.x, 2.0.x, 1.20.x, and 1.19.x.

### `FlinkDeployment` reports a `Running` condition (Kubernetes Operator 1.15.0)

The operator exposes a Kubernetes `Running` condition in `FlinkDeployment.status.conditions`, so scripts and controllers can wait for the deployment to become ready.

```sh
kubectl wait flinkdeployment/my-job --for=condition=Running --timeout=120s
```

### Stateful upgrades tolerate slow JobManager startup (Kubernetes Operator 1.15.0)

Savepoint and last-state upgrades preserve job state when the JobManager is slow to start.

### Health checks respect terminal job states (Kubernetes Operator 1.15.0)

Cluster and job health checks leave jobs in `FINISHED` or `FAILED` state stopped.

### Session-job deletion can cancel a running job (Kubernetes Operator 1.15.0)

The operator can be configured to cancel a running session job when its `FlinkSessionJob` resource is deleted. Deletion cleanup can proceed when the session cluster is temporarily unreachable.

### Recovered session clusters retain JobManager ownership (Kubernetes Operator 1.15.0)

JobManager Deployments recreated during session-cluster recovery receive `ownerReferences` so Kubernetes can garbage-collect them.

### Archived Kubernetes Operator Helm charts (downloads-and-release-history)

The release archive publishes the operator's versioned Helm chart as `flink-kubernetes-operator-<version>-helm.tgz`. The 1.14.0 chart is available for deployments pinned to that operator release, which lists Flink 1.19.x, 1.20.x, 2.0.x, and 2.1.x as compatible runtimes. [Archived Helm chart](https://archive.apache.org/dist/flink/flink-kubernetes-operator-1.14.0//flink-kubernetes-operator-1.14.0-helm.tgz) [Operator 1.14.0 downloads](https://flink.apache.org/downloads/#apache-flink-kubernetes-operator-1140)

## Flink Agents declarations and submission

### YAML agent declarations (Flink Agents 0.3.0)

Python and Java agents can declare chat model connections, prompts, tools, and vector stores in YAML and reference action functions implemented in code. The published JSON Schema enables editor validation and autocompletion. [YAML schema](https://github.com/apache/flink-agents/blob/release-0.3/docs/yaml-schema.json)

### Custom job names (Flink Agents 0.3.0)

Flink Agents jobs can be submitted with a custom name.

### Installation Import Wizard (Flink Agents 0.3.0)

Flink Agents adds an Import Wizard for installation.

## Distribution archives and maintenance policy

### Flink binary and source archives (downloads-and-release-history)

The Flink 2.3.0 binary is `flink-2.3.0-bin-scala_2.12.tgz` and the source archive is `flink-2.3.0-src.tgz`. Use the release archive for older builds such as 2.0.2, including their checksums and signatures. [Flink 2.3.0 downloads](https://flink.apache.org/downloads/#apache-flink-230) [Release archive](https://archive.apache.org/dist/flink/)

### Maintenance window for older Flink minors (downloads-and-release-history)

The current and previous minor lines receive critical bug fixes. When a new minor ships, the line leaving that window gets one final patch release for resolved critical or blocker issues. [Update policy](https://flink.apache.org/downloads/#update-policy-for-old-releases)

### Maven wrapper checksum validation on macOS (Flink 1.20.3)

When building Flink from source on macOS, `mvnw` can validate the Maven wrapper's SHA-256 checksum. [FLINK-37181](https://issues.apache.org/jira/browse/FLINK-37181)
