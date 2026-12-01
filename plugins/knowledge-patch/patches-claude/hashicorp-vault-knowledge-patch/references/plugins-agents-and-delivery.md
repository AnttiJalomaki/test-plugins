# Plugins, Agents, and Delivery

## Container and binary distribution

### Container runtime user and OCI capabilities

*Source batches: 1.19-changelog, 2.0.*

In 1.19.16, the container image defaults to the `vault` user. Bind-mounted files and directories need permissions that allow that user to access them.

The official 2.0.2 OCI images run as the non-root `vault` user with the `IPC_LOCK` capability removed.

### Container memory-lock capability changes

*Source batches: 1.19, 1.20-changelog, change-tracker, 2.0-changelog.*

The 1.19.17 Docker image requires the `IPC_LOCK` capability. The 1.19.18 Enterprise image removes that requirement.

The Enterprise 1.20.11 container requires `IPC_LOCK`. Enterprise 1.20.12 removes the binary's memory-lock capability, so set `disable_mlock = true` for that image and disable swapping on the host if memory must stay out of swap.

Grant `IPC_LOCK` to containers running the 1.21.6 Docker image or the Community 1.20.11 image. Enterprise 1.21.7 removes the requirement.

When running the 2.0.1 container image, grant `IPC_LOCK` to the container. That release sets the capability on the Vault binary at build time.

### Container startup capability check

*Source batches: change-tracker, important-changes, upgrade-safety.*

Docker images for 2.0.0, 1.21.5, 1.20.10, and 1.19.16 can fail to start at the `setfcap` step. If the Enterprise 2.0.0 image fails at startup with `unable to set CAP_SETFCAP effective capability`, set `SKIP_SETCAP=1` in the container environment to bypass the entrypoint capability check. This setting also addresses the startup capability error in Enterprise 1.19.16, 1.20.10, and 1.21.5 images.

### Container image packaging

*Source batches: 1.20-changelog.*

Enterprise 1.20.7 exports container images in a compressed OCI layout and builds UBI images on UBI 10 Minimal.

### UBI container packages

*Source batches: 2.0.4.*

UBI-based Vault images remove `gnupg`, `openssl`, and `procps`. Install any of these packages explicitly in derived images that use them.

### Docker images omit curl

*Source batches: change-tracker.*

The 1.16.0 and 1.18.0 Docker images omit `curl`. Supply it explicitly if a health check or script invokes it inside the container.

### Vault Docker Hub image

*Source batches: deprecation-notices.*

From Vault 1.12 onward, use the `hashicorp/vault` repository with an explicit release tag when replacing images from the discontinued `vault` repository.

```sh
docker pull hashicorp/vault:1.12.0
```

### Community build availability

*Source batches: 2.0.*

Community 2.0.1 omits `darwin_amd64`, `darwin_arm64`, `freebsd_386`, `freebsd_amd64`, `linux_386`, `windows_386`, and `windows_amd64` artifacts. Use 2.0.2 for those targets.

### Vault Client distribution

*Source batches: 2026-11-hashicorp-vault-release-notes.*

Vault Client is generally available as the client-only Enterprise distribution. It packages Vault Agent, Vault Proxy, and selected Vault CLI commands and is available through Passport Advantage Online or the Entitled Registry. [Vault Client](https://developer.hashicorp.com/vault/docs/client)

## External plugin installation and execution

### External Enterprise plugins and environment precedence

*Source batches: 1.19, change-tracker.*

Enterprise plugins can run externally with environment variables specific to the plugin process. Use 1.19.4 or later if a standby needs to run an external Enterprise plugin after becoming active.

Starting in 1.16.0, environment variables configured for an external plugin override the same variables inherited from the Vault server process.

### Plugin signature verification

*Source batches: 1.19.*

Enterprise 1.19.17 can fail plugin signature verification. Enterprise 1.19.18 fixes the issue.

### External Enterprise plugin signing key rollover

*Source batches: important-changes, upgrade-safety.*

Enterprise 2.0.1 can return `openpgp: key expired` when registering an external Enterprise plugin released from April 21, 2026 onward and signed with the renewed key. Upgrade to 2.0.2 or a later patch before registering an affected plugin. When staying on Enterprise 1.20 or 1.21, upgrade to 1.20.12 or 1.21.7, respectively, before registering a plugin signed with the renewed key.

### Official plugin downloads

*Source batches: 1.20, 1.20-changelog.*

Enterprise beta endpoints can download official auth method and secrets engine plugins for external plugin registration. Enterprise 1.20.1 adds the beta `vault plugin register -download` option for downloading a plugin during registration.

### Extracted plugin artifacts

*Source batches: 1.20-changelog.*

Community supports registering plugins from an extracted artifact directory. When registering an Enterprise plugin from an artifact, place the extracted files in the plugin directory before registration, including on standbys that may become active.

### Pinned plugin version overrides

*Source batches: 2.0-changelog.*

Enterprise can override a pinned plugin version when enabling or tuning an auth method or secrets engine, and when creating or updating a database engine.

### External plugin checksums

*Source batches: 2.0-changelog.*

The JSON API response for listing external plugins includes a SHA-256 checksum.

### External plugin management in the GUI

*Source batches: 2.0.*

Manage external versions of built-in Vault plugins through the GUI.

### Recovering external plugins after a load failure

*Source batches: 2026-11-hashicorp-vault-release-notes.*

If an external plugin fails to load at startup or unseal, restore the missing binary or plugin registration and reload the plugin to resume writes while Vault is running.

### Authorization passthrough to plugins

*Source batches: 1.20-changelog.*

In Enterprise 1.20.10, include `Authorization` explicitly in a mount's passthrough request headers to forward it to a plugin. Vault strips Vault tokens from the forwarded header.

## Vault Agent and Vault Proxy

### Vault Agent API proxy

*Source batches: deprecation-notices.*

Move API proxy traffic from Vault Agent's built-in proxy to Vault Proxy. The deprecation notice targets Q2 2026 for removal of the Agent feature.

### Auto-auth after credential replacement

*Source batches: 1.19-changelog.*

Set `enable_reauth_on_new_credentials` to let a supported auto-auth method authenticate again when credentials change. The certificate method can watch its certificate and private key files.

### Vault Agent ACME and certificate templates

*Source batches: 2.0-changelog.*

Vault Agent supports public CA ACME workflows. Vault Agent automatically rerenders templates when a PKI External CA certificate is issued or renewed.

### Vault Agent renewal of external CA certificates

*Source batches: 2026-11-hashicorp-vault-release-notes.*

Vault Agent keeps Enterprise PKI External CA certificates on their `percent_renew_before_expiry` renewal schedule across auto-auth reauthentication. [External CA certificate reissuance](https://developer.hashicorp.com/vault/docs/v2.x/updates/important-changes#agent-pki-external-ca-reissue-on-reauth)

### Vault Proxy cache reads from secondaries

*Source batches: 1.21-changelog.*

Enterprise Vault Proxy uses `vault_index` on events to refresh cached static secrets from performance secondaries before trying to forward the read to the primary.

### HTML responses through Vault Agent and Vault Proxy

*Source batches: 2026-11-hashicorp-vault-release-notes.*

Custom plugins and integrations that return HTML through Vault Agent or Vault Proxy lose interactive rendering in the browser.

### Vault Proxy TPM auto-auth

*Source batches: 2026-11-hashicorp-vault-release-notes.*

Vault Proxy supports the TPM method in its `auto_auth` block.

## CLI, Go client, and SDK compatibility

### Community Go module compatibility

*Source batches: 1.20.*

The 1.20.4 Community release has a Go module compatibility issue that causes `go mod tidy` to fail.

### Go plugin registration responses

*Source batches: 1.20-changelog.*

In 1.20.1, the Go API client adds `RegisterPluginDetailed` and a context-aware counterpart that return the registration response alongside the error. `RegisterPlugin` and `RegisterPluginWithContext` are deprecated.

### Docker test-cluster SDK compatibility

*Source batches: 1.19-changelog.*

In 1.19.16, the SDK's Docker helpers move from `github.com/docker/docker` to `github.com/moby/moby`. In 1.19.17, `DockerClusterNode.UpdateConfig` takes the full cluster options rather than the previous node-only configuration.

### Docker test cluster options

*Source batches: 2.0-changelog.*

`NewTestDockerCluster` can run external plugins in the server container and let them expose their own listeners. In 2.0.1, Docker test-cluster options also support seals, KMS libraries, and entropy augmentation.

### SDK policy locking

*Source batches: 2.0-changelog.*

In 2.0.3, the `sdk/helper/keysutil` lock manager’s `GetPolicy` always returns a locked policy, including when caching is enabled. Use `PolicyRequest` to indicate when the caller needs a write lock.

### Token helper execution

*Source batches: 1.20-changelog.*

Vault executes the `token_helper` command directly. Put shell expansions or pipelines in an executable script and configure that script as the helper.

## Workload federation and secret delivery integrations

### Workload identity federation in the GUI

*Source batches: 1.19.*

The Enterprise GUI can enable and configure workload identity federation for AWS, Azure, and GCP plugins.

### Terraform ephemeral resources and write-only attributes

*Source batches: 1.20.*

The Terraform Vault provider supports ephemeral resources and write-only attributes for Enterprise KV and database secrets engines, so supported secret values can be kept out of Terraform state.

### Protected volumes through Vault Secrets Operator

*Source batches: 1.21.*

Vault Secrets Operator can deliver protected secrets directly to application pods through shared CSI volumes. Use this delivery mode in clusters that restrict native Kubernetes Secrets.
