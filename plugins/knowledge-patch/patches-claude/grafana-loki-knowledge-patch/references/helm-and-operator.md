# Helm and Operator deployment

## Operational UI and tenant monitoring

### Distributed operational UI (3.5.0-update-2)

The Loki Helm chart can optionally deploy the distributed operational UI for cluster administration. The UI can be served behind a reverse proxy. [Distributed UI](https://github.com/grafana/loki/issues/16097) · [Helm deployment](https://github.com/grafana/loki/issues/16317) · [Reverse proxy support](https://github.com/grafana/loki/issues/16364)

### Operational UI plugin (3.6.0)

Install the Loki Operational app plugin for the browser UI. The chart's UI switch enables the supporting APIs on the queriers, and the gateway routes UI requests to those queriers. [Operational UI plugin](https://grafana.com/grafana/plugins/grafana-lokioperational-app/) · [Routing change](https://github.com/grafana/loki/issues/19390)

### Operational UI through native ingress (3.6.0-update-2)

The Helm chart’s native Kubernetes ingress can expose the operational UI endpoints for deployments without an NGINX gateway. [Native ingress routing](https://github.com/grafana/loki/issues/18400)

### Overrides exporter in Helm (3.4.0)

The Helm chart can deploy the overrides exporter to expose tenant limits as metrics.

### NGINX ServiceMonitor in Helm (3.5.0)

The chart disables the ServiceMonitor for the NGINX Service. Check the scrape configuration after upgrading if you rely on that ServiceMonitor for gateway metrics.

## Names, namespaces, templates, and environment

### Templated Helm name override (3.7.0)

The chart evaluates `nameOverride` with Helm's `tpl`, so the name can use release metadata. [Name override templating](https://github.com/grafana/loki/issues/19590)

```yaml
nameOverride: '{{ .Release.Name }}-logs'
```

### Helm ingester naming prefixes (3.4.0)

The chart supports prefixing ingester names and the `rollout-group` value.

### Helm ownership labels (3.4.0)

The installation manager supplies the `managed-by` label at install time.

### Helm namespace override (3.6.0-update-2)

Set `namespaceOverride` to render Loki resources into a namespace other than the Helm release namespace. [Namespace override](https://github.com/grafana/loki/issues/18707)

### Namespaces for ruler and index-gateway in Helm (3.4.0-update-2)

The chart sets the namespace on ruler and index-gateway resources.

### Helm configuration checksums (3.4.0)

The chart computes ConfigMap and Secret checksums from `.data` alone. Change the data to trigger a rollout through these checksum annotations.

### Template expressions in Helm pod settings (3.5.0)

The chart restores Helm's `tpl` evaluation for read, write, and backend pod settings. [Pod template change](https://github.com/grafana/loki/issues/16664)

### Helm configuration rendering (3.6.0)

The chart evaluates Helm template expressions in `loki.operational_config`, `pattern_ingester`, and `ingester_client`. It also accepts `extraObjects` as a list or a dictionary. [Operational configuration](https://github.com/grafana/loki/issues/17045) · [Ingester templating](https://github.com/grafana/loki/issues/16759) · [Extra objects](https://github.com/grafana/loki/issues/13252)

### Global environment variables in Helm (3.6.0-update-2)

The chart applies `global.extraEnv` and `global.extraEnvFrom` consistently across workloads. Use these values to share environment variables or references to Secrets and ConfigMaps across components. [Global environment settings](https://github.com/grafana/loki/issues/16828)

## Object storage, cache, and component configuration

### Helm object storage and ruler storage (3.6.0)

The chart can bypass its S3, GCS, and Azure defaults in `object_store` and accepts a separate storage configuration for the ruler. [Object-store overrides](https://github.com/grafana/loki/issues/17597) · [Ruler storage](https://github.com/grafana/loki/issues/18510)

### Helm bucket name validation (3.6.0)

The chart validates `loki.storage.bucketNames`. Bucket names are optional with the bundled MinIO, and the ruler bucket check applies when the ruler uses an object storage bucket. [Bucket validation](https://github.com/grafana/loki/issues/13781) · [MinIO exception](https://github.com/grafana/loki/issues/18653) · [Ruler validation](https://github.com/grafana/loki/issues/18665)

### Helm bucket name exceptions (3.7.0)

If your S3 URL supplies the bucket, you can omit `loki.storage.bucketNames.chunks`. Filesystem storage also works without a bucket name. [S3 URL exception](https://github.com/grafana/loki/issues/19873) · [Filesystem exception](https://github.com/grafana/loki/issues/19675)

### Helm Memcached options (3.6.0)

The chart can use external Memcached and supports a second-level Memcached chunk cache. [External Memcached](https://github.com/grafana/loki/issues/17432) · [Second-level chunk cache](https://github.com/grafana/loki/issues/17556)

### Ruler configuration in Helm (3.4.0-update-2)

The chart renders the ruler configuration only when the ruler is enabled and supplies a default write-ahead log directory.

### Helm block builder (3.6.0)

The chart exposes Loki's `block_builder` configuration. [Block builder configuration](https://github.com/grafana/loki/issues/17451)

### Helm compactor address (3.6.0)

The chart uses the compactor's gRPC address. Account for the gRPC port when overriding the address. [Compactor gRPC address](https://github.com/grafana/loki/issues/17454)

### Helm admin API deployment (3.6.0)

The chart deploys the admin API only in microservices mode and drops the deprecated `admin_api_directory` setting. [Deployment mode](https://github.com/grafana/loki/issues/13655) · [Configuration removal](https://github.com/grafana/loki/issues/18731)

## Persistent volumes and shutdown hooks

### Helm PVC lifecycle (3.6.0)

The chart configures PVC deletion on StatefulSet deletion and retains PVCs when scaling down. Changing `volumeClaimTemplates` can cause the chart to delete and recreate the StatefulSet. [PVC retention](https://github.com/grafana/loki/issues/19097) · [StatefulSet replacement](https://github.com/grafana/loki/issues/19217)

### PVC access modes and labels in Helm (3.6.0-update-2)

The chart lets you configure access modes for PVCs and StatefulSet claim templates. It also exposes labels on `volumeClaimTemplates`. [Access modes](https://github.com/grafana/loki/issues/13474) · [Claim template labels](https://github.com/grafana/loki/issues/13317)

### Helm volume attributes classes (3.7.0)

The chart supports `volumeAttributesClassName` in StatefulSet volume claim templates, including the zone B ingester template. [Volume attributes class](https://github.com/grafana/loki/issues/19719) · [Zone B template](https://github.com/grafana/loki/issues/20188)

### Helm volume ownership policy (3.7.0)

The chart sets `fsGroupChangePolicy: OnRootMismatch`. Kubernetes can skip recursive ownership and permission changes when the volume root already matches the expected settings. [Volume ownership policy](https://github.com/grafana/loki/issues/13942)

### Host volumes in Helm (3.6.0-update-2)

The chart supports mounting node directories in Loki pods through Kubernetes `hostPath` volumes. [Host volume support](https://github.com/grafana/loki/issues/17680)

### Flush on shutdown in Helm (3.6.0-update-2)

The chart passes `flush=true` in its `preStop` hook to request a flush when a pod shuts down. [Shutdown hook](https://github.com/grafana/loki/issues/16063)

## Scheduling, scaling, and health probes

### Topology spread constraints in Helm (3.4.0)

The chart exposes `topologySpreadConstraints` for distributed deployments and admin-api pods.

### Single-binary topology spread in Helm (3.7.0)

Set `singleBinary.topologySpreadConstraints` to spread single-binary pods across Kubernetes topology domains. [Single-binary topology settings](https://github.com/grafana/loki/issues/19534)

### Zone-aware ingester autoscaling in Helm (3.4.0)

With zone-aware replication enabled, the chart creates a separate HorizontalPodAutoscaler for each ingester zone.

### Pattern ingester disruption budget in Helm (3.6.0-update-2)

The chart supports a PodDisruptionBudget for the pattern ingester, so deployments can limit voluntary disruptions to those pods. [Pattern ingester disruption budget](https://github.com/grafana/loki/issues/17058)

### Health probes in Helm (3.6.0-update-2)

The single-binary StatefulSet and Simple Scalable read pods support `livenessProbe`. Memcached and its exporter also support `startupProbe`. [Single-binary probe](https://github.com/grafana/loki/issues/19072) · [Read probe](https://github.com/grafana/loki/issues/17063) · [Memcached startup probe](https://github.com/grafana/loki/issues/19166) · [Exporter startup probe](https://github.com/grafana/loki/issues/19165)

### Helm probes (3.7.0)

The distributor and Simple Scalable read workloads support `startupProbe`. Set `readinessProbe` in the Loki Canary values to customize its readiness check. [Distributor](https://github.com/grafana/loki/issues/20073) · [Read workload](https://github.com/grafana/loki/issues/19708) · [Canary](https://github.com/grafana/loki/issues/19328)

### Canary deployments (3.6.0)

The chart can run Loki Canary as a Deployment with a configurable replica count or as a DaemonSet. Canary can run with the gateway disabled and supports batched pushes. [Workload type](https://github.com/grafana/loki/issues/17364) · [Replicas](https://github.com/grafana/loki/issues/19095) · [Gateway setting](https://github.com/grafana/loki/issues/16758) · [Batched pushes](https://github.com/grafana/loki/pull/17558)

### Ksonnet scheduling option (3.5.0)

Set `no_schedule_constraints` for distributors in ksonnet to omit their scheduling constraints.

## Sidecars, init containers, and test images

### Backend sidecars in Helm (3.5.0)

Set `backend.extraContainers` to run sidecars in the backend pods.

```yaml
backend:
  extraContainers:
    - name: example-sidecar
      image: busybox:1.37
      command: ["sleep", "3600"]
```

### Helm rule sidecars (3.6.0)

The chart supports the rules sidecar on ruler pods and provides `FOLDER_ANNOTATION` handling for assigning rule folders. Sidecar enablement creates namespaced RBAC. [Ruler sidecar](https://github.com/grafana/loki/issues/17231) · [Folder annotations](https://github.com/grafana/loki/issues/13289) · [Sidecar RBAC](https://github.com/grafana/loki/issues/16776)

### Helm sidecar image registry (3.7.0)

The sidecar image uses the chart's global registry setting. Include the sidecar image when mirroring images to that registry. [Sidecar registry handling](https://github.com/grafana/loki/issues/19347)

### Init containers in Helm (3.6.0-update-2)

The chart accepts init-container configuration for the backend, bloom builder, distributor, query frontend, query scheduler, read, and write workloads. [Init-container configuration](https://github.com/grafana/loki/issues/18709)

### Helm test pod (3.4.0-update-2)

Set the following chart value to omit the test pod.

```yaml
test:
  enabled: false
```

### Helm test image releases (3.7.0-update-2)

The `loki-helm-test` image is published with the Loki release. [Image publication](https://github.com/grafana/loki/issues/19939)

## Network routing and access

### Headless backend gRPC ports in Helm (3.4.0-update-2)

The chart sets `appProtocol: tcp` on gRPC ports in the headless backend Service.

### Helm query-frontend gRPC load-balancing port (3.7.0)

The chart lets you toggle the query-frontend Service's `grpclb` port. [Service port toggle](https://github.com/grafana/loki/issues/19609)

### Distributor service traffic distribution in Helm (3.6.0-update-2)

The chart exposes the Kubernetes Service `trafficDistribution` setting for the distributor, so you can set a routing preference for distributor traffic. [Distributor Service](https://github.com/grafana/loki/issues/17742)

### Helm pod DNS settings (3.7.0)

The chart renders `dnsConfig` for backend, read, write, single-binary, and table-manager pods. [Pod DNS rendering](https://github.com/grafana/loki/issues/20013)

### Gateway location snippets in Helm (3.6.0-update-2)

The chart accepts an NGINX location snippet for customizing the directives in gateway locations. [Gateway location snippet](https://github.com/grafana/loki/issues/18105)

### Namespace selectors for metrics in Helm (3.6.0-update-2)

A chart-managed metrics NetworkPolicy can select which clients may scrape metrics by namespace alone. [Metrics NetworkPolicy](https://github.com/grafana/loki/issues/17555)

### DNS egress in Helm (3.6.0-update-2)

The chart’s NetworkPolicy permits DNS egress using UDP port 53. Clusters no longer need a matching named port for this rule. [DNS egress rule](https://github.com/grafana/loki/issues/19073)

### User namespaces in Helm (3.6.0-update-2)

The chart can enable Kubernetes user namespaces for Loki pods. [User namespace support](https://github.com/grafana/loki/issues/18661)

### Helm tenant password hashes (3.6.0)

Supply a precomputed password hash for a tenant in the Helm chart. [Tenant password values](https://github.com/grafana/loki/issues/17049)

## Enterprise provisioning

### Namespaced provisioner in Helm (3.5.0)

The chart supports deploying the provisioner in a specified namespace. [Provisioner namespace support](https://github.com/grafana/loki/issues/16091)

### Enterprise token provisioning in Helm (3.6.0-update-2)

The chart integrates the enterprise provisioner. Enterprise deployments drop the `tokengen` job and its `kubectl` dependency. [Provisioner integration](https://github.com/grafana/loki/issues/17616) · [Job removal](https://github.com/grafana/loki/pull/18803)

## Operator authentication, storage, and image sources

### Managed GCP Workload Identity (3.4.0)

The Loki Operator supports managed GCP Workload Identity for authenticating workloads to GCP.

### Swift TLS CA in the Operator (3.5.0)

Operator-managed Loki stacks can specify a CA for verifying the Swift object store's TLS certificate. [Swift CA configuration](https://github.com/grafana/loki/issues/15260)

### Operator S3 endpoint configuration (3.6.0)

LokiStack S3 secrets support virtual-host-style requests. Use an endpoint URL without a path because the Operator rejects endpoints that contain one. [S3 addressing](https://github.com/grafana/loki/issues/17363) · [Endpoint validation](https://github.com/grafana/loki/issues/19356)

### Operator image sources (3.4.0-update-2)

Operator release images are published to Docker Hub. The Operator uses the upstream registry for its `kube-rbac-proxy` image.

## Operator ingestion and deletion

### OTLP attribute dropping in LokiStack (3.5.0)

The Operator supports configuring which OTLP attributes to drop. The release flags this as a breaking change, so review existing LokiStack OTLP configuration before upgrading. [OTLP configuration change](https://github.com/grafana/loki/issues/15857)

### Log level in Operator-managed deployments (3.4.0-update-2)

The Operator includes the log-level attribute in structured metadata so it can be used in query filters.

### Time sharding in Operator-managed deployments (3.5.0)

The Operator enables time-based stream sharding in the Loki configuration it generates.

### Delete workers in Operator size presets (3.5.0)

Every Operator size preset now sets a nonzero worker count for processing log deletions.

## Operator resources, ingress, and policies

### Operator resource limits (3.6.0)

The Operator can use resource request values as container limits for LokiStack workloads. [Resource limits](https://github.com/grafana/loki/issues/17484)

### Optional Operator ingress (3.7.0)

Disable Operator-managed ingress when another component supplies ingress for the stack. [Ingress option](https://github.com/grafana/loki/issues/19382)

### Operator-managed network policies (3.6.0)

The Operator can deploy NetworkPolicies with a LokiStack. [LokiStack network policies](https://github.com/grafana/loki/issues/19099)

### Operator NetworkPolicies on OpenShift 4.20 (3.7.0)

On OpenShift 4.20, supply any NetworkPolicies your LokiStack needs. The Operator skips automatic NetworkPolicy deployment on that version. [OpenShift NetworkPolicy handling](https://github.com/grafana/loki/issues/19680)

### Operator policies for OPA v1 (3.6.0-update-2)

The Operator’s OPA policies use v1-compatible syntax. [OPA policy update](https://github.com/grafana/loki/issues/18795)
