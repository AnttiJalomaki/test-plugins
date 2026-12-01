# Helm and Deployment

## Workload naming, namespaces, and configuration rendering

### Templated Helm name override (3.7.0)

The chart evaluates `nameOverride` with Helm's `tpl`, so the name can use release metadata. [Name override templating](https://github.com/grafana/loki/issues/19590)

```yaml
nameOverride: '{{ .Release.Name }}-logs'
```

### Helm ingester naming prefixes (3.4.0)

The chart supports prefixing ingester names and the `rollout-group` value.

### Namespaces and namespace override

(3.6.0-update-2) Set `namespaceOverride` to render Loki resources into a namespace other than the Helm release namespace. [Namespace override](https://github.com/grafana/loki/issues/18707)

(3.4.0-update-2) The chart sets the namespace on ruler and index-gateway resources.

### Helm ownership labels (3.4.0)

The installation manager supplies the `managed-by` label at install time.

### Helm configuration checksums (3.4.0)

The chart computes ConfigMap and Secret checksums from `.data` alone. Change the data to trigger a rollout through these checksum annotations.

### Helm templates and extra objects

(3.5.0) The chart restores Helm's `tpl` evaluation for read, write, and backend pod settings. [Pod template change](https://github.com/grafana/loki/issues/16664)

(3.6.0) The chart evaluates Helm template expressions in `loki.operational_config`, `pattern_ingester`, and `ingester_client`. It also accepts `extraObjects` as a list or a dictionary. [Operational configuration](https://github.com/grafana/loki/issues/17045) · [Ingester templating](https://github.com/grafana/loki/issues/16759) · [Extra objects](https://github.com/grafana/loki/issues/13252)

### Global environment variables in Helm (3.6.0-update-2)

The chart applies `global.extraEnv` and `global.extraEnvFrom` consistently across workloads. Use these values to share environment variables or references to Secrets and ConfigMaps across components. [Global environment settings](https://github.com/grafana/loki/issues/16828)

## Scheduling, autoscaling, and disruption budgets

### Topology spread constraints

(3.4.0) The chart exposes `topologySpreadConstraints` for distributed deployments and admin-api pods.

(3.7.0) Set `singleBinary.topologySpreadConstraints` to spread single-binary pods across Kubernetes topology domains. [Single-binary topology settings](https://github.com/grafana/loki/issues/19534)

### Zone-aware ingester autoscaling in Helm (3.4.0)

With zone-aware replication enabled, the chart creates a separate HorizontalPodAutoscaler for each ingester zone.

### Pattern ingester disruption budget in Helm (3.6.0-update-2)

The chart supports a PodDisruptionBudget for the pattern ingester, so deployments can limit voluntary disruptions to those pods. [Pattern ingester disruption budget](https://github.com/grafana/loki/issues/17058)

### Ksonnet scheduling option (3.5.0)

Set `no_schedule_constraints` for distributors in ksonnet to omit their scheduling constraints.

## Persistent volumes and container settings

### Helm PVC lifecycle (3.6.0)

The chart configures PVC deletion on StatefulSet deletion and retains PVCs when scaling down. Changing `volumeClaimTemplates` can cause the chart to delete and recreate the StatefulSet. [PVC retention](https://github.com/grafana/loki/issues/19097) · [StatefulSet replacement](https://github.com/grafana/loki/issues/19217)

### PVC access modes, labels, and volume attributes classes

(3.6.0-update-2) The chart lets you configure access modes for PVCs and StatefulSet claim templates. It also exposes labels on `volumeClaimTemplates`. [Access modes](https://github.com/grafana/loki/issues/13474) · [Claim template labels](https://github.com/grafana/loki/issues/13317)

(3.7.0) The chart supports `volumeAttributesClassName` in StatefulSet volume claim templates, including the zone B ingester template. [Volume attributes class](https://github.com/grafana/loki/issues/19719) · [Zone B template](https://github.com/grafana/loki/issues/20188)

### Helm volume ownership policy (3.7.0)

The chart sets `fsGroupChangePolicy: OnRootMismatch`. Kubernetes can skip recursive ownership and permission changes when the volume root already matches the expected settings. [Volume ownership policy](https://github.com/grafana/loki/issues/13942)

### Host volumes and user namespaces

(3.6.0-update-2) The chart supports mounting node directories in Loki pods through Kubernetes `hostPath` volumes. [Host volume support](https://github.com/grafana/loki/issues/17680)

(3.6.0-update-2) The chart can enable Kubernetes user namespaces for Loki pods. [User namespace support](https://github.com/grafana/loki/issues/18661)

### Backend sidecars in Helm (3.5.0)

Set `backend.extraContainers` to run sidecars in the backend pods.

```yaml
backend:
  extraContainers:
    - name: example-sidecar
      image: busybox:1.37
      command: ["sleep", "3600"]
```

### Init containers in Helm (3.6.0-update-2)

The chart accepts init-container configuration for the backend, bloom builder, distributor, query frontend, query scheduler, read, and write workloads. [Init-container configuration](https://github.com/grafana/loki/issues/18709)

## Object storage, caches, ruler, and compactor

### Helm object storage and ruler storage (3.6.0)

The chart can bypass its S3, GCS, and Azure defaults in `object_store` and accepts a separate storage configuration for the ruler. [Object-store overrides](https://github.com/grafana/loki/issues/17597) · [Ruler storage](https://github.com/grafana/loki/issues/18510)

### Bucket validation and exceptions

(3.6.0) The chart validates `loki.storage.bucketNames`. Bucket names are optional with the bundled MinIO, and the ruler bucket check applies when the ruler uses an object storage bucket. [Bucket validation](https://github.com/grafana/loki/issues/13781) · [MinIO exception](https://github.com/grafana/loki/issues/18653) · [Ruler validation](https://github.com/grafana/loki/issues/18665)

(3.7.0) If your S3 URL supplies the bucket, you can omit `loki.storage.bucketNames.chunks`. Filesystem storage also works without a bucket name. [S3 URL exception](https://github.com/grafana/loki/issues/19873) · [Filesystem exception](https://github.com/grafana/loki/issues/19675)

### Helm Memcached options (3.6.0)

The chart can use external Memcached and supports a second-level Memcached chunk cache. [External Memcached](https://github.com/grafana/loki/issues/17432) · [Second-level chunk cache](https://github.com/grafana/loki/issues/17556)

### Ruler configuration and rule sidecars

(3.4.0-update-2) The chart renders the ruler configuration only when the ruler is enabled and supplies a default write-ahead log directory.

(3.6.0) The chart supports the rules sidecar on ruler pods and provides `FOLDER_ANNOTATION` handling for assigning rule folders. Sidecar enablement creates namespaced RBAC. [Ruler sidecar](https://github.com/grafana/loki/issues/17231) · [Folder annotations](https://github.com/grafana/loki/issues/13289) · [Sidecar RBAC](https://github.com/grafana/loki/issues/16776)

### Helm block builder (3.6.0)

The chart exposes Loki's `block_builder` configuration. [Block builder configuration](https://github.com/grafana/loki/issues/17451)

### Helm compactor address (3.6.0)

The chart uses the compactor's gRPC address. Account for the gRPC port when overriding the address. [Compactor gRPC address](https://github.com/grafana/loki/issues/17454)

## Networking, ingress, and access

### Backend and query-frontend Service ports

(3.4.0-update-2) The chart sets `appProtocol: tcp` on gRPC ports in the headless backend Service.

(3.7.0) The chart lets you toggle the query-frontend Service's `grpclb` port. [Service port toggle](https://github.com/grafana/loki/issues/19609)

### Distributor service traffic distribution in Helm (3.6.0-update-2)

The chart exposes the Kubernetes Service `trafficDistribution` setting for the distributor, so you can set a routing preference for distributor traffic. [Distributor Service](https://github.com/grafana/loki/issues/17742)

### Helm pod DNS settings (3.7.0)

The chart renders `dnsConfig` for backend, read, write, single-binary, and table-manager pods. [Pod DNS rendering](https://github.com/grafana/loki/issues/20013)

### Metrics NetworkPolicy and DNS egress

(3.6.0-update-2) A chart-managed metrics NetworkPolicy can select which clients may scrape metrics by namespace alone. [Metrics NetworkPolicy](https://github.com/grafana/loki/issues/17555)

(3.6.0-update-2) The chart’s NetworkPolicy permits DNS egress using UDP port 53. Clusters no longer need a matching named port for this rule. [DNS egress rule](https://github.com/grafana/loki/issues/19073)

### Gateway location snippets in Helm (3.6.0-update-2)

The chart accepts an NGINX location snippet for customizing the directives in gateway locations. [Gateway location snippet](https://github.com/grafana/loki/issues/18105)

### Helm tenant password hashes (3.6.0)

Supply a precomputed password hash for a tenant in the Helm chart. [Tenant password values](https://github.com/grafana/loki/issues/17049)

### Helm admin API deployment (3.6.0)

The chart deploys the admin API only in microservices mode and drops the deprecated `admin_api_directory` setting. [Deployment mode](https://github.com/grafana/loki/issues/13655) · [Configuration removal](https://github.com/grafana/loki/issues/18731)

### Provisioner namespaces and enterprise tokens

(3.5.0) The chart supports deploying the provisioner in a specified namespace. [Provisioner namespace support](https://github.com/grafana/loki/issues/16091)

(3.6.0-update-2) The chart integrates the enterprise provisioner. Enterprise deployments drop the `tokengen` job and its `kubectl` dependency. [Provisioner integration](https://github.com/grafana/loki/issues/17616) · [Job removal](https://github.com/grafana/loki/pull/18803)

## Probes, shutdown, tests, and canaries

### Liveness, startup, and readiness probes

(3.6.0-update-2) The single-binary StatefulSet and Simple Scalable read pods support `livenessProbe`. Memcached and its exporter also support `startupProbe`. [Single-binary probe](https://github.com/grafana/loki/issues/19072) · [Read probe](https://github.com/grafana/loki/issues/17063) · [Memcached startup probe](https://github.com/grafana/loki/issues/19166) · [Exporter startup probe](https://github.com/grafana/loki/issues/19165)

(3.7.0) The distributor and Simple Scalable read workloads support `startupProbe`. Set `readinessProbe` in the Loki Canary values to customize its readiness check. [Distributor](https://github.com/grafana/loki/issues/20073) · [Read workload](https://github.com/grafana/loki/issues/19708) · [Canary](https://github.com/grafana/loki/issues/19328)

### Flush on shutdown in Helm (3.6.0-update-2)

The chart passes `flush=true` in its `preStop` hook to request a flush when a pod shuts down. [Shutdown hook](https://github.com/grafana/loki/issues/16063)

### Helm test pod and image publication

(3.4.0-update-2) Set the following chart value to omit the test pod.

```yaml
test:
  enabled: false
```

(3.7.0-update-2) The `loki-helm-test` image is published with the Loki release. [Image publication](https://github.com/grafana/loki/issues/19939)

### Canary workloads, pushes, and query labels

(3.6.0) The chart can run Loki Canary as a Deployment with a configurable replica count or as a DaemonSet. Canary can run with the gateway disabled and supports batched pushes. [Workload type](https://github.com/grafana/loki/issues/17364) · [Replicas](https://github.com/grafana/loki/issues/19095) · [Gateway setting](https://github.com/grafana/loki/issues/16758) · [Batched pushes](https://github.com/grafana/loki/pull/17558)

(3.7.0) Loki Canary accepts a custom set of labels for its queries. Use them to select the canary streams in your deployment. [Canary query labels](https://github.com/grafana/loki/issues/17008)

## Shared network settings and server lifecycle

### Common IPv6 setting (3.6.0)

Set the following to enable IPv6 through the common configuration for all components. [IPv6 configuration](https://github.com/grafana/loki/issues/18254)

```yaml
common:
  instance_enable_ipv6: true
```

### Memberlist advertise address (3.4.0)

Memberlist respects the configured interface names when selecting its advertise address.

### Server TLS curve preferences (2026-11-grafana-loki-release-notes)

Loki 3.7.10 lets you configure the server's TLS curve preferences to control which groups it uses for key exchange. [TLS curve preferences](https://github.com/grafana/loki/issues/25796)

### Shutdown with the internal server enabled (2026-11-grafana-loki-release-notes)

Loki 3.7.10 fixes a hang during shutdown when the internal server is enabled. [Shutdown fix](https://github.com/grafana/loki/issues/25721)
