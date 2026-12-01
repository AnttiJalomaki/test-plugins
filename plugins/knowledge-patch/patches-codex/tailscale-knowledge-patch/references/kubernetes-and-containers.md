# Kubernetes and Containers

## Container startup, state, and authentication

### Alpine base images (1.82.0)

The v1.82.0 Docker image and Kubernetes Operator image use Alpine 3.19.

### Container startup timeout (changelog, 2026-12-01)

Set `TS_BOOT_TIMEOUT` to change how long the container waits for its initial coordination-server connection. The default is `60s`. [Container parameters](https://tailscale.com/docs/features/containers/docker/docker-params)

```yaml
environment:
  TS_BOOT_TIMEOUT: "90s"
```

### HTTP-only Serve configuration in containers (1.80.0)

The v1.80.0 container image loads `TS_SERVE_CONFIG` on tailnets with HTTPS disabled when the configuration omits HTTPS endpoints.

### Container authentication (1.94.1)

The v1.94.1 container image supports OAuth and workload identity federation for container authentication.

### Container Service advertisement (1.96.2)

Containers automatically advertise Services at startup. Set the following environment variable on the container to disable automatic advertisement.

```yaml
environment:
  TS_EXPERIMENTAL_SERVICE_AUTO_ADVERTISEMENT: "false"
```

### Container state on Kubernetes (1.86.0)

The v1.86.2 container image clears Pod-specific state at startup when running in Kubernetes.

### Kubernetes sidecar initialization (1.88.1)

In container image v1.88.2, a Kubernetes sidecar can start for the first time before its state Secret exists.

### Empty Kubernetes state Secret setting (1.96.2)

The container skips creating a Kubernetes state Secret when `TS_KUBE_SECRET` is empty.

### Kubernetes state Secrets and Pod rescheduling (changelog, 2026-12-01)

The container image and Kubernetes Operator stop placing hardware attestation keys in state Secrets, allowing Pods to move to another Kubernetes node.

### Kubernetes API address for state Secrets (changelog, 2026-12-01)

Containers that store state in a Kubernetes Secret normally get the API address from the Kubernetes Service in the `default` namespace. Set `TS_KUBERNETES_READ_API_SERVER_ADDRESS_FROM_ENV=true` to use `KUBERNETES_SERVICE_HOST` and `KUBERNETES_SERVICE_PORT_HTTPS`.

### Container networking on iptables-only hosts (1.92.1)

Container image v1.92.3 restores `iptables` support on hosts without `nftables`.

## Operator configuration, identity, and scheduling

### Kubernetes Operator availability (1.82.0)

The Kubernetes Operator is generally available as of April 2, 2025.

### Dynamic Operator proxy configuration (1.80.0)

Operator proxies reload changed `tailscaled` configuration dynamically, reducing downtime. Changes such as hostname updates can take up to a minute to propagate.

### Kubernetes Operator workload identity federation (1.92.1)

Operator v1.92.3 can authenticate to a tailnet with a provider-native identity token through workload identity federation. Operator v1.92.4 fixes Helm template rendering when the OAuth client secret is unset.

### Workload identity for Tailnet resources (1.102.2)

Operator v1.102.2 supports configuring workload identity federation on a `Tailnet` custom resource.

### Operator access to multiple tailnets (1.96.2)

In Operator v1.96.5, use the `Tailnet` custom resource to enable access to multiple tailnets.

### Namespaced ProxyGroup creation controls (1.96.2)

In Operator v1.96.5, use the `ProxyGroupPolicy` custom resource to control `ProxyGroup` creation by namespace.

### ProxyClass selection (1.86.0)

Operator v1.86.2 supports using annotations to select a `ProxyClass`. Existing labels continue to work.

### Default Kubernetes ProxyClass (changelog, 2026-12-01)

Set the default class for Operator proxies with the Helm value `proxyConfig.defaultProxyClass` or the environment variable `PROXY_DEFAULT_CLASS`. [Operator customization](https://tailscale.com/kb/1445/kubernetes-operator-customization)

```yaml
proxyConfig:
  defaultProxyClass: my-proxy-class
```

### Kubernetes proxy Pod priority (1.88.1)

With Operator v1.88.2, set `priorityClassName` in a `ProxyClass` to assign a Kubernetes PriorityClass to the Pods it creates.

### Operator and nameserver scheduling (1.98.1)

Operator v1.98.3 supports a priority class for the Operator Pods through the Helm chart. The `DNSConfig` resource supports node affinity and node selectors for nameserver Pods.

### Operator Deployment annotations (1.102.2)

The v1.102.2 Helm chart can apply annotations to the Operator's Deployment.

### Kubernetes ProxyClass DNS settings (1.90.1)

Operator v1.90.5 adds `dnsConfig` and `dnsPolicy` fields to `ProxyClass` for configuring proxy DNS settings.

### IPv6 in the Operator's local address setting (1.96.2)

Operator v1.96.5 accepts unbracketed IPv6 addresses in `TS_LOCAL_ADDR_PORT`.

### Operator workload identity and proxy MTU (1.98.1)

Operator v1.98.4 fixes workload identity token exchange failures and corrects MTU clamping for ingress and egress ProxyGroup Pods.

### Proxy MTU clamping (1.102.2)

Operator v1.102.2 clamps MTU on both the input and output interfaces of proxies.

## Ingress, Services, and high availability

### High availability and multiplexing for Kubernetes proxies (1.84.0)

Use a `ProxyGroup` to expose one or more `Ingress` resources through the same set of active proxy Pods. Kubernetes `Service` resources can likewise expose multiple cluster apps through a shared set of active network-layer proxy Pods.

### Multi-cluster Kubernetes exposure (1.84.0)

The Operator can expose applications deployed across multiple clusters through `Ingress` and `Service` resources. It needs cluster-wide watch access to `EndpointSlice` objects to fail over when a cluster has no healthy backends.

### Highly available Kubernetes Connectors (1.88.1)

With Operator v1.88.2, a `Connector` can specify multiple replicas for a highly available subnet router, app connector, or exit node.

### Custom Kubernetes Ingress classes (1.86.0)

Operator v1.86.2 supports custom Ingress class names. The default class is `tailscale`.

### Kubernetes Ingress default path (1.84.0)

The Operator defaults an unset `Ingress` path to `/`.

### Kubernetes Service tag validation (1.86.0)

Operator v1.86.2 validates ACL tags supplied through the `tailscale.com/tags` annotation on Kubernetes Services.

### Kubernetes Service uniqueness (1.86.0)

Operator v1.86.2 rejects multiple Kubernetes `Service` objects in the same cluster that refer to the same tailnet Service.

### HTTP-to-HTTPS redirects for Kubernetes Ingress (1.92.1)

With Operator v1.92.3, use the `tailscale.com/http-redirect` annotation on an `Ingress` to redirect HTTP requests to HTTPS.

### Managed and unmanaged Ingresses in one namespace (1.92.1)

Operator v1.92.3 restores reconciliation of managed Ingresses that share a namespace with unmanaged Ingresses.

### Ingress deletion after Service removal (1.92.1)

With Operator v1.92.3, deleting an Ingress backed by a `ProxyGroup` can complete even if its tailnet Service has already been deleted.

### Operator reconciliation and dual-stack egress (1.98.1)

With Operator v1.98.3, Services and Ingresses with names longer than 63 characters reconcile, and ProxyGroup egress Services on dual-stack clusters receive both IPv4 and IPv6 addresses.

### ProxyGroup reconciliation (1.102.2)

With Operator v1.102.2, ProxyGroup-backed Services using the same hostname across multiple tailnets can reconcile. Static endpoint ordering no longer triggers repeated reconciliations.

### ProxyGroup authentication keys (1.96.2)

With Operator v1.96.5, ingress and egress `ProxyGroup` Pods can request new authentication keys when needed.

## Ingress certificates

### Kubernetes Ingress certificate staging (1.82.0)

Use the Kubernetes Operator's `ProxyClass` configuration to issue Ingress TLS certificates through Let's Encrypt's staging environment and avoid production rate limits during initial setup.

### Multi-cluster Ingress certificate status (1.88.1)

Operator v1.88.2 fixes a false **Invalid certificate** message for multi-cluster Ingress devices on the admin console's Machines page.

### Kubernetes certificate retries and issuance (1.102.2)

Kubernetes proxies honor Let's Encrypt's `Retry-After` header at rate limits and follow its recommended renewal retry backoff. Each issuance attempt has a 30-minute timeout, and deleting an Ingress skips issuance for the VIPService being torn down.

## Egress, DNS, and peer relays

### Egress ProxyGroup failover (1.80.0)

Cluster workloads can continue reaching tailnet targets through an egress `ProxyGroup` during proxy replica restarts.

### Kubernetes egress to Services (1.94.1)

Kubernetes Operator v1.94.1 egress proxies can forward cluster traffic to Service virtual IPs.

### Invalid Kubernetes egress destinations (1.94.1)

Operator v1.94.2 logs the error for a single invalid tailnet FQDN configured as an egress destination and continues serving traffic.

### Kubernetes 4via6 and IPv6 egress (1.102.2)

On dual-stack clusters, Operator v1.102.2 supports 4via6 egress through connector and egress proxy resources. Egress `ProxyGroup` resources also support IPv6.

### Egress EndpointSlice verification (1.102.2)

Operator v1.102.2 verifies the EndpointSlices for egress ProxyGroups on every reconciliation.

### DNSConfig nameserver addresses (1.86.0)

Operator v1.86.2 gives `DNSConfig` nameservers static cluster IP addresses.

### DNSConfig for egress ProxyGroups (1.88.1)

Operator v1.88.2 fixes `DNSConfig` for egress `ProxyGroup` resources.

### Kubernetes DNSConfig nameservers (1.90.1)

Operator v1.90.5 adds support for nameserver replica counts and Pod tolerations. DNSConfig nameservers also support Pods with IPv6 addresses and serve AAAA records.

### Stable image for DNSConfig nameservers (1.92.1)

Operator v1.92.3 defaults to the stable image for nameservers deployed through `DNSConfig`.

### Kubernetes DNS record reconciliation (1.102.2)

Operator v1.102.2 fixes dropped DNS reconcile events that left the `dnsrecords` ConfigMap stale.

### ProxyGroup static endpoints (1.86.0)

In v1.86.2, `ProxyGroup` Pods use external node IP addresses as static endpoints for direct connections.

### Peer relays in Kubernetes (1.102.2)

Operator v1.102.2 can deploy peer relays inside a cluster using a custom resource.

### Kubernetes Peer Relays on AWS (changelog, 2026-12-01)

The Operator makes a Peer Relay reachable regardless of the AWS availability zone where its Pod is scheduled, and pinning Elastic IPs requires a `ProxyClass` that pins the Pods to the same zone. Network Load Balancers in front of Peer Relays use HTTP health checks because the relay listens only on UDP. [Kubernetes Peer Relays](https://tailscale.com/docs/kubernetes-operator/peer-relay)

## API server proxy, session recording, and audit logs

### Highly available Kubernetes API server proxy (1.86.0)

With Kubernetes Operator v1.86.2, use a `ProxyGroup` of type `kube-apiserver` to run the Kubernetes API server proxy in high-availability mode.

### Argo CD compatibility for API server proxy values (1.92.1)

The Operator v1.92.3 Helm chart accepts both Boolean and string values for `apiServerProxyConfig.mode` and `apiServerProxyConfig.allowImpersonation`.

```yaml
apiServerProxyConfig:
  mode: true
  allowImpersonation: "false"
```

### Kubernetes exec session recording (1.82.0)

The Kubernetes Operator can record the contents of `kubectl exec` sessions that pass through its Kubernetes API server proxy. Session recording is in beta.

### Kubernetes attach and debug recording (1.86.0)

The v1.86.2 Operator can record `kubectl attach` and `kubectl debug` sessions through the Kubernetes API server proxy to `tsrecorder`.

### Kubernetes API server proxy audit logging (1.94.1)

Operator v1.94.1 adds beta audit logging for Kubernetes API events that pass through the API server proxy. You can use audit logging alongside or in place of full session recordings.

### Operator Kubernetes API event logging (1.96.2)

Operator v1.96.5 removes `TS_EXPERIMENTAL_KUBE_API_EVENTS`. Configure Kubernetes API event logging through the tailnet ACL policy.

### API server proxy and Recorder key renewal (1.98.1)

In v1.98.3, API server proxy ProxyGroup Pods and `tsrecorder` Pods can request new auth keys when needed.

### Kubernetes Recorder identity for S3 (1.84.0)

Configure the name and annotations of the `ServiceAccount` created for a `Recorder` to let its Pods authenticate to S3 using AWS IAM Roles for Service Accounts (IRSA).

### Highly available Kubernetes Recorders (1.92.1)

With Operator v1.92.3, a `Recorder` can specify multiple replicas. Deployments with more than one replica require an S3 storage backend.

### Recorder deployment defaults (1.96.2)

In v1.96.5, a `Recorder` defaults to deploying a StatefulSet with one replica and the filesystem storage backend.

### Recorder auth keys from files (1.92.1)

In `tsrecorder` v1.92.3, set `TS_AUTHKEY_FILE` to the path of a file containing the auth key, such as a mounted secret.

```sh
TS_AUTHKEY_FILE=/run/secrets/tailscale-authkey tsrecorder
```

### Recorder container settings (changelog, 2026-12-01)

Use `TS_STATE` or `--state` to select a Kubernetes Secret for `tsrecorder` state. Set `TSRECORDER_DST`, `TSRECORDER_BUCKET`, `TSRECORDER_HOSTNAME`, and `TSRECORDER_UI` for the recording destination, S3 bucket, hostname, and web UI respectively. [Recorder deployment](https://tailscale.com/kb/1263/session-recording-s3#deploy-the-recorder-node)

### Session recording reliability (1.90.1)

Recorder v1.90.5 restores `kubectl exec` recordings and keeps recording sessions that exceed one minute. Caching recordings also continues when it takes more than one minute.

### Session recording search (1.90.1)

The v1.90.5 recorder web interface supports filtering and free-text search over recording metadata such as user ID, date, and invoked commands.

### SSH session recorder connections (1.90.1)

Version 1.90.5 fixes a 10-second connection stall to `tsrecorder` on Linux in tailnets that use SSH session recording.

### Recorder startup indexing (1.102.2)

Recorder v1.102.2 skips empty recording placeholder files when building its index at startup.

## Proxy metrics and Operator logs

### Kubernetes proxy metrics endpoints (changelog, 2026-12-01)

Starting in Operator v1.82.0, `/metrics` and the deprecated `/debug/metrics` default to disabled independently. In a `ProxyClass`, set `spec.metrics.enable: true` for `/metrics` or `spec.statefulSet.pod.tailscaleContainer.debug.enable: true` for `/debug/metrics`. [Client metrics](https://tailscale.com/kb/1482/client-metrics)

### Proxy metrics ServiceMonitor labels (1.80.0)

The Kubernetes Operator supports user-specified labels on the optional `ServiceMonitor` it creates for proxy metrics.

### Kubernetes Operator log forwarding (1.90.1)

Operator v1.90.5 sends reconciler logs to the control plane alongside core client logs. To disable forwarding, set this environment variable on the operator container in its Deployment.

```yaml
env:
  - name: TS_NO_LOGS_NO_SUPPORT
    value: "true"
```
