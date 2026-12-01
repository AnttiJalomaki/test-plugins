# Resource Health and Actions

## Built-in health check additions

### Built-in resource health checks

*Attribution: `3.1.0`.*

Argo CD ships checks for SpinKube SpinApp, OpenTelemetryCollector, Logstash, Kyverno Policy, Contour HTTPProxy, Grafana dashboards and folders, and selected RabbitMQ topology, Crossplane, Upbound, Gateway API, and CloudNativePG resources. KEDA ScaledObject health assessment now considers the Fallback condition.

*Attribution: `3.2.0`.*

Argo CD adds built-in health checks for CronJobs, `DatadogMetric`, and resources from GitOps Promoter, 3scale, Coralogix, and the ClickHouse operator. [CronJob](https://github.com/argoproj/argo-cd/pull/23991), [DatadogMetric](https://github.com/argoproj/argo-cd/pull/23464), [GitOps Promoter](https://github.com/argoproj/argo-cd/pull/23663), [3scale](https://github.com/argoproj/argo-cd/pull/24326), [Coralogix](https://github.com/argoproj/argo-cd/pull/23853), [ClickHouse](https://github.com/argoproj/argo-cd/pull/24017)

*Attribution: `3.5.0`.*

Argo CD adds health checks for Gardener `Shoot`, Gateway API `GatewayClass` and `BackendTLSPolicy`, Karpenter `NodeClaim`, and VictoriaMetrics resources. GitOps Promoter checks can also report finalizer messages. [Gardener #25750](https://github.com/argoproj/argo-cd/pull/25750), [GatewayClass #26591](https://github.com/argoproj/argo-cd/pull/26591), [BackendTLSPolicy #27385](https://github.com/argoproj/argo-cd/pull/27385), [Karpenter #26876](https://github.com/argoproj/argo-cd/pull/26876), [VictoriaMetrics #27451](https://github.com/argoproj/argo-cd/pull/27451), [Promoter #27478](https://github.com/argoproj/argo-cd/pull/27478)

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

Argo CD adds checks for Gateway API `TLSRoute` and `ListenerSet`, CloudNativePG `Backup` and `Database`, Prometheus Operator `Alertmanager` and `ThanosRuler`, cert-manager `CertificateRequest`, ACME `Order` and `Challenge`, and trust-manager `Bundle`. It also adds checks for Tekton `PipelineRun` and `TaskRun`, Velero `Backup`, `Restore`, and `Schedule`, Flink `FlinkSessionJob`, Pulumi `Stack`, KServe `LLMInferenceService`, and resources from ACK, kro, Medusa, Envoy Gateway, Airlock Microgateway, and Project Capsule. [3.6.0 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.0)

### Config Connector health checks

*Attribution: `3.3.13`.*

Argo CD corrects its built-in health assessments for `ConfigConnector` and `ConfigConnectorContext` resources.

### Config Connector customization health

*Attribution: `2026-11-argoproj-argo-cd-release-notes-1`.*

Argo CD 3.3.19, 3.4.13, and 3.5.7 use `status.healthy` to assess resources in the `customize.core.cnrm.cloud.google.com` API group. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

## Readiness, generations, and health conditions

### GRPCRoute health conditions

*Attribution: `2026-09-argoproj-argo-cd-release-notes`.*

(In 3.4.9 and 3.5.3.) Argo CD ignores `GRPCRoute` status conditions with a stale `observedGeneration` when assessing route health.

### GrafanaFolder health conditions

*Attribution: `2026-09-argoproj-argo-cd-release-notes`.*

(In 3.4.9 and 3.5.3.) The `GrafanaFolder` health check now handles negative-polarity conditions, where `True` signals a problem.

### SealedSecret health after updates

*Attribution: `2026-11-argoproj-argo-cd-release-notes-1`.*

Argo CD 3.3.19, 3.4.13, and 3.5.7 wait for the SealedSecret controller to report on the current generation before assessing health. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

### CRD health before establishment

*Attribution: `2026-11-argoproj-argo-cd-release-notes-1`.*

Argo CD 3.5.7 reports a `CustomResourceDefinition` as `Progressing` while it waits for establishment. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

### Kyverno Policy health

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

Argo CD 3.4.15, 3.5.9, and 3.6.3 report `kyverno.io/Policy` resources as `Degraded` when their `Ready` condition is `False`. [3.6.3 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.3)

### Kyverno deleting policy readiness

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

The built-in health checks in 3.6.3 recognize readiness for Kyverno `DeletingPolicy` and `NamespacedDeletingPolicy` resources. [3.6.3 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.3)

## Provisioning, inactive resources, and workload lifecycle

### Stopped KubeVirt virtual machines

*Attribution: `2026-09-argoproj-argo-cd-release-notes`.*

Argo CD reports a KubeVirt `VirtualMachine` as `Healthy` when its desired state is stopped. [3.4.9](https://github.com/argoproj/argo-cd/releases/tag/v3.4.9) and [3.5.3](https://github.com/argoproj/argo-cd/releases/tag/v3.5.3) include this change.

### Suspended Flink deployments

*Attribution: `2026-09-argoproj-argo-cd-release-notes`.*

(In 3.4.9 and 3.5.3.) Argo CD reports a suspended `FlinkDeployment` as `Healthy`.

### Crossplane managed resource provisioning

*Attribution: `2026-09-argoproj-argo-cd-release-notes`.*

(In 3.4.9 and 3.5.3.) Argo CD reports a Crossplane managed resource as `Progressing` while it is being provisioned.

### Inactive Crossplane managed resource definitions

*Attribution: `2026-11-argoproj-argo-cd-release-notes-1`.*

Argo CD 3.3.19, 3.4.13, and 3.5.7 report an inactive Crossplane `ManagedResourceDefinition` as `Healthy`. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

### Cluster API health during provisioning

*Attribution: `2026-10-argoproj-argo-cd-release-notes`.*

Argo CD 3.3.15 suppresses a `Degraded` assessment based solely on `Ready=False` while a Cluster API `Cluster` is provisioning. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.3.15)

### Unreferenced Envoy Gateway backends

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

Argo CD 3.6.3 treats an unreferenced Envoy Gateway `Backend` as `Healthy`. [3.6.3 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.3)

### Resumed Job health

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

Argo CD 3.6.3 reports a resumed Kubernetes `Job` as `Progressing` until it finishes. [3.6.3 release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.6.3)

### Pod health checks and restart policy

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

A Pod annotation can make the health check ignore its restart policy. This override is alpha in 3.6. [Change #28249](https://github.com/argoproj/argo-cd/pull/28249)

## Resource actions

### Parameterized workload scaling actions

*Attribution: `3.1.0`.*

Workload scaling actions accept the desired replica count when invoked. [Change #20097](https://github.com/argoproj/argo-cd/pull/20097)

### Automated sync resource action

*Attribution: `3.5.0`.*

The Application `toggle-auto-sync` resource action is available from the Application details page. The top-bar auto-sync toggle has moved to this action. [Action #26477](https://github.com/argoproj/argo-cd/pull/26477), [Application details #27226](https://github.com/argoproj/argo-cd/pull/27226), [Top bar #27868](https://github.com/argoproj/argo-cd/pull/27868)

### Rollout pause and skip actions

*Attribution: `3.1.0`.*

Argo CD adds the `pause` and `skip-current-step` actions for Argo Rollouts. Operators can pause a rollout or advance it past its current step from Argo CD.

### Rollout actions before status is populated

*Attribution: `2026-11-argoproj-argo-cd-release-notes-1`.*

Argo CD 3.3.19, 3.4.13, and 3.5.7 list resource actions for an Argo Rollouts `Rollout` before it has a status. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

### Job resource actions

*Attribution: `3.2.0`.*

The built-in Job actions can suspend, resume, or terminate a Kubernetes Job from Argo CD. [Change #23991](https://github.com/argoproj/argo-cd/pull/23991)

### CloudNativePG and CronJob actions

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

CloudNativePG `Cluster` resources have hibernate and rehydrate actions. The CronJob action for creating a Job supports clusters using `OwnerReferencesPermissionEnforcement`. [CloudNativePG #28478](https://github.com/argoproj/argo-cd/pull/28478) · [CronJobs #26009](https://github.com/argoproj/argo-cd/pull/26009)

### Scheduled time in the CronWorkflow action

*Attribution: `2026-10-argoproj-argo-cd-release-notes`.*

Argo CD 3.3.16, 3.4.11, and 3.5.5 correct the scheduled-time format written by the `CronWorkflow` resource action `create-workflow`. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.5)

### Built-in workload resource actions

*Attribution: `3.5.0`.*

Argo CD adds pause and unpause for Percona Server for MongoDB, suspend and resume for MariaDB, restart for Strimzi `StrimziPodSet`, and deletion for recyclable Numaflow pipelines. [Percona #27616](https://github.com/argoproj/argo-cd/pull/27616), [MariaDB #27674](https://github.com/argoproj/argo-cd/pull/27674), [Strimzi #27266](https://github.com/argoproj/argo-cd/pull/27266), [Numaflow #25900](https://github.com/argoproj/argo-cd/pull/25900)
