# Containers, CI, Terraform, and Log Storage

## Container startup, authentication, and networking

### Container startup timeout (changelog, 2026-12-01)

Set `TS_BOOT_TIMEOUT` to change how long the container waits for its initial coordination-server connection. The default is `60s`. [Container parameters](https://tailscale.com/docs/features/containers/docker/docker-params)

```yaml
environment:
  TS_BOOT_TIMEOUT: "90s"
```


### Container authentication (1.94.1)

The v1.94.1 container image supports OAuth and workload identity federation for container authentication.


### Container networking on iptables-only hosts (1.92.1)

Container image v1.92.3 restores `iptables` support on hosts without `nftables`.


### HTTP-only Serve configuration in containers (1.80.0)

The v1.80.0 container image loads `TS_SERVE_CONFIG` on tailnets with HTTPS disabled when the configuration omits HTTPS endpoints.


### Container Service advertisement (1.96.2)

Containers automatically advertise Services at startup. Set the following environment variable on the container to disable automatic advertisement.

```yaml
environment:
  TS_EXPERIMENTAL_SERVICE_AUTO_ADVERTISEMENT: "false"
```


### Alpine base images (1.82.0)

The v1.82.0 Docker image and Kubernetes Operator image use Alpine 3.19.


## Kubernetes container state and API access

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


## CI runners and authentication

### GitHub Action runner support (1.82.0)

The GitHub Action is generally available on macOS and Windows runners.


### GitHub Action runner requirement (1.88.1)

GitHub Action v4.0.0 uses a JavaScript action runtime and requires runners that can install Node.js 24.


### GitHub Action OAuth tags (1.90.1)

GitHub Action v4.0.3 validates that tags are specified when using an OAuth client.


### GitOps workload identity federation (1.94.1)

GitOps workflows in GitHub Actions and GitLab CI can authenticate using their provider-native identity tokens.


## CI connectivity and console output

### GitHub Action tailnet connectivity check (1.88.1)

GitHub Action v4.0.0 accepts a `ping` input to check whether the runner can reach a tailnet device.

```yaml
with:
  ping: my-node.my-tailnet.ts.net
```


### GitHub Action DNS on macOS (1.88.1)

GitHub Action v4.0.0 configures DNS on macOS runners so they can resolve full tailnet device names such as `my-node.my-tailnet.ts.net`.


### GitHub Action status output (1.88.1)

From v4.0.1, the GitHub Action omits `tailscale status` output from the runner console.


## CI caching and cleanup

### GitHub Action binary caching

(1.82.0) Set the GitHub Action's `use-cache` input to `'true'` to cache the Tailscale binaries.

(1.88.1) GitHub Action v4.0.0 enables Tailscale binary caching by default.


### GitHub Action ephemeral node cleanup (1.88.1)

GitHub Action v4.0.0 logs the ephemeral node out at the end of the CI run, removing it from the tailnet immediately.


### GitHub Action process cleanup (1.90.1)

GitHub Action v4.0.3 stops background client processes when the CI job finishes.


## Terraform log streaming and policy lifecycle

### Terraform log streaming to S3 (1.80.0)

In provider v0.18.0, `tailscale_logstream_configuration` can manage log streaming to S3 and S3-compatible services.


### Terraform log streaming options (1.82.0)

In provider v0.19.0, `tailscale_logstream_configuration` can set the upload interval in minutes (`uploadPeriodMinutes`) and the compression format (`compressionFormat`).


### Terraform policy reset on destroy (1.80.0)

In provider v0.18.0, set `reset_acl_on_destroy = true` on a `tailscale_acl` resource to restore the default tailnet policy when Terraform destroys the resource.


## Terraform credentials, identities, and keys

### Terraform tailnet key import (1.80.0)

In provider v0.18.0, existing tailnet keys can be imported into Terraform state as `tailscale_tailnet_key` resources.


### Terraform tailnet key refresh and recreation (1.98.1)

Provider v0.29.1 preserves the `tailscale_tailnet_key.key` value on refresh. Recreate any affected resource whose key was cleared by a v0.29.0 refresh. Version 0.29.2 restores the `recreate_if_invalid` check when a key is missing.


### Terraform provider credentials (1.98.1)

In provider v0.29.0, use `identity_token_environment_variable_name` to read an OIDC token from a named environment variable, or set `audience` to obtain a token from a supported runtime. Credential arguments can read values from disk using a path such as `file:/run/secrets/tailscale-credential`.

```hcl
provider "tailscale" {
  identity_token_environment_variable_name = "OIDC_TOKEN"
}
```


### Terraform federated identity audience (1.98.1)

Starting in provider v0.29.0, omit `audience` or set it to `null` on `tailscale_federated_identity` to have an audience generated. Supply a non-empty string to choose it explicitly.


## Terraform Services

### Terraform management of Services (1.98.1)

Terraform provider v0.29.0 adds the `tailscale_service` resource and data source.


## Network flow logs and cloud storage

### Node metadata in network flow logs (1.92.1)

Network flow logs automatically include information about the reporting node and the peers it communicates with.


### Log streaming to Google Cloud Storage (1.94.1)

Network flow logs and configuration audit logs can be streamed to a Google Cloud Storage bucket.


### Azure Blob Storage log streaming (1.98.1)

Network flow logs and configuration audit logs can be streamed to Azure Blob Storage.


## Aperture retention, export, and audit logs

### Aperture log retention and audit logs (changelog, 2026-12-01)

Request and response capture supports zero retention and S3-compatible export. The API and dashboard expose audit logs for configuration changes and for admins viewing another user's logs. [Log export](https://tailscale.com/docs/aperture/how-to/export-usage-data-to-s3) · [Audit logs](https://tailscale.com/docs/aperture/observe-and-export)
