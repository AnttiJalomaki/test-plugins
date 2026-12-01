# Plugins, UI, Clients, and Integrations

## Plugin registration, execution, and recovery

### External Enterprise plugins and environment precedence

Source batches: `1.19`, `change-tracker`.

Enterprise plugins can run externally with environment variables specific to the plugin process. Use 1.19.4 or later if a standby needs to run an external Enterprise plugin after becoming active.

Starting in 1.16.0, environment variables configured for an external plugin override the same variables inherited from the Vault server process.

### Plugin signature verification

Source batches: `1.19`.

Enterprise 1.19.17 can fail plugin signature verification. Enterprise 1.19.18 fixes the issue.

### Signing key rollover

Source batches: `important-changes`, `upgrade-safety`.

Enterprise 2.0.1 can return `openpgp: key expired` when registering an external Enterprise plugin released from April 21, 2026 onward and signed with the renewed key. Upgrade to 2.0.2 or a later patch before registering an affected plugin.

When staying on Enterprise 1.20 or 1.21, upgrade to 1.20.12 or 1.21.7, respectively, before registering a plugin signed with the renewed key.

### Official plugin downloads

Source batches: `1.20`, `1.20-changelog`.

**1.20:** Enterprise beta endpoints can download official auth method and secrets engine plugins for external plugin registration.

Enterprise 1.20.1 adds the beta `vault plugin register -download` option for downloading a plugin during registration.

### Extracted plugin artifacts

Source batches: `1.20-changelog`.

Community supports registering plugins from an extracted artifact directory. When registering an Enterprise plugin from an artifact, place the extracted files in the plugin directory before registration, including on standbys that may become active.

### Pinned plugin version overrides

Source batches: `2.0-changelog`.

Enterprise can override a pinned plugin version when enabling or tuning an auth method or secrets engine, and when creating or updating a database engine.

### External plugin checksums

Source batches: `2.0-changelog`.

The JSON API response for listing external plugins includes a SHA-256 checksum.

### Recovering external plugins after a load failure

Source batches: `2026-11-hashicorp-vault-release-notes`.

If an external plugin fails to load at startup or unseal, restore the missing binary or plugin registration and reload the plugin to resume writes while Vault is running.

### External plugin management in the GUI

Source batches: `2.0`.

Manage external versions of built-in Vault plugins through the GUI.

### Mount request and response headers

Source batches: `1.20-changelog`, `1.21-changelog`.

In Enterprise 1.20.10, include `Authorization` explicitly in a mount's passthrough request headers to forward it to a plugin. Vault strips Vault tokens from the forwarded header.

**1.21-changelog:** Mount tuning can unset `allowed_response_headers`.

## GUI login, policy editing, and namespaces

### Default and backup GUI login methods

Source batches: `1.20`.

Enterprise administrators can configure a default login method and backup methods for the Vault GUI.

### Root-namespace GUI login defaults after upgrade

Source batches: `important-changes`.

After upgrading from Enterprise 1.20.0–1.20.7 or 1.21.0–1.21.2, rules targeting the root namespace can cause `GET /v1/sys/internal/ui/default-auth-methods` to return `data: null`. [GUI default authentication remediation](https://developer.hashicorp.com/vault/docs/v1.21.x/updates/important-changes#ui-default-auth-namespace-path)

### Login URLs and role selection

Source batches: `1.20-changelog`, `1.21-changelog`.

**1.20-changelog:** `/vault/auth?with=team-oidc` opens a simplified login form for the mount at `team-oidc`. Selecting another method in the login form leaves the query parameter as it was.

**1.21-changelog:** Add `role` to the Vault login URL to prefill the role on the OIDC or SAML sign-in form, for example `/vault/auth?with=team-oidc&role=engineering`.

### TLS certificate login in the GUI

Source batches: `2.0-changelog`.

The GUI supports signing in through the `cert` authentication method.

### GUI namespace navigation

Source batches: `1.20`.

The Enterprise namespace picker supports searching, filtering, and switching namespaces without reauthenticating.

### Guided namespace creation

Source batches: `2.0`.

Create Enterprise namespaces through the GUI's guided onboarding workflow and continue managing them in the GUI, CLI, or Terraform.

### Visual ACL policy generator

Source batches: `2.0`.

The Enterprise Vault GUI can generate ACL policy snippets through its visual policy editor.

### Workload identity federation in the GUI

Source batches: `1.19`.

The Enterprise GUI can enable and configure workload identity federation for AWS, Azure, and GCP plugins.

## GUI secrets and client usage

### Secrets engine GUI routes

Source batches: `2.0-changelog`.

Update bookmarks to use `/secrets-engines` in place of `/secrets`. Disable secrets engines individually.

### Secrets Engines page size

Source batches: `important-changes`.

In the 2.0.0 GUI, return to page 1 of **Secrets Engines** before increasing **Items per page** to avoid an empty or incomplete table. If results are already missing, refresh and retry from page 1.

### KV v2 listing in the 1.21 GUI

Source batches: `upgrade-safety`.

Upgrade to 1.21.1 if the 1.21.0 GUI cannot list KV v2 metadata under an affected policy or if an Enterprise namespace cannot list its KV v2 secrets in the GUI.

### KV v2 YAML view

Source batches: `2.0.4`.

The KV v2 secret details page includes a read-only YAML view alongside its UI and JSON views.

### TOTP in the GUI

Source batches: `1.20`.

Users with access to the TOTP secrets engine can view or add accounts in the GUI, reveal codes that are hidden by default, and see when each code expires.

### Database roles in the GUI

Source batches: `2026-11-hashicorp-vault-release-notes`.

The database overview lists both dynamic and static roles and supports credential generation. Users with permissions only for static roles can now see the **Roles** tab.

### Individual clients in the client count dashboard

Source batches: `1.21`.

Open the client count dashboard's **Client list** tab to see the individual clients behind a client count aggregate.

## Vault Agent, Vault Proxy, and distribution

### Vault Client distribution

Source batches: `2026-11-hashicorp-vault-release-notes`.

Vault Client is generally available as the client-only Enterprise distribution. It packages Vault Agent, Vault Proxy, and selected Vault CLI commands and is available through Passport Advantage Online or the Entitled Registry. [Vault Client](https://developer.hashicorp.com/vault/docs/client)

### Vault Agent API proxy

Source batches: `deprecation-notices`.

Move API proxy traffic from Vault Agent's built-in proxy to Vault Proxy. The deprecation notice targets Q2 2026 for removal of the Agent feature.

### Vault Proxy cache reads from secondaries

Source batches: `1.21-changelog`.

Enterprise Vault Proxy uses `vault_index` on events to refresh cached static secrets from performance secondaries before trying to forward the read to the primary.

### Vault Agent ACME and certificate templates

Source batches: `2.0-changelog`.

Vault Agent supports public CA ACME workflows. Vault Agent automatically rerenders templates when a PKI External CA certificate is issued or renewed.

### Vault Agent renewal of external CA certificates

Source batches: `2026-11-hashicorp-vault-release-notes`.

Vault Agent keeps Enterprise PKI External CA certificates on their `percent_renew_before_expiry` renewal schedule across auto-auth reauthentication. [External CA certificate reissuance](https://developer.hashicorp.com/vault/docs/v2.x/updates/important-changes#agent-pki-external-ca-reissue-on-reauth)

### Vault Proxy TPM auto-auth

Source batches: `2026-11-hashicorp-vault-release-notes`.

Vault Proxy supports the TPM method in its `auto_auth` block.

### HTML responses through Vault Agent and Vault Proxy

Source batches: `2026-11-hashicorp-vault-release-notes`.

Custom plugins and integrations that return HTML through Vault Agent or Vault Proxy lose interactive rendering in the browser.

## CLI, Go APIs, and test clusters

### Token helper execution

Source batches: `1.20-changelog`.

Vault executes the `token_helper` command directly. Put shell expansions or pipelines in an executable script and configure that script as the helper.

### API client retry timing

Source batches: `1.19-changelog`.

Starting in 1.19.6, the default API client waits for the `Retry-After` delay when retrying a response that provides one. The server rounds rate-limit quota delays up to the nearest second.

### Community Go module compatibility

Source batches: `1.20`.

The 1.20.4 Community release has a Go module compatibility issue that causes `go mod tidy` to fail.

### Go plugin registration responses

Source batches: `1.20-changelog`.

In 1.20.1, the Go API client adds `RegisterPluginDetailed` and a context-aware counterpart that return the registration response alongside the error. `RegisterPlugin` and `RegisterPluginWithContext` are deprecated.

### SDK policy locking

Source batches: `2.0-changelog`.

In 2.0.3, the `sdk/helper/keysutil` lock manager’s `GetPolicy` always returns a locked policy, including when caching is enabled. Use `PolicyRequest` to indicate when the caller needs a write lock.

### Docker test-cluster SDK compatibility and options

Source batches: `1.19-changelog`, `2.0-changelog`.

In 1.19.16, the SDK's Docker helpers move from `github.com/docker/docker` to `github.com/moby/moby`. In 1.19.17, `DockerClusterNode.UpdateConfig` takes the full cluster options rather than the previous node-only configuration.

`NewTestDockerCluster` can run external plugins in the server container and let them expose their own listeners. In 2.0.1, Docker test-cluster options also support seals, KMS libraries, and entropy augmentation.

## Terraform, Kubernetes, and Service Broker

### Terraform ephemeral resources and write-only attributes

Source batches: `1.20`.

The Terraform Vault provider supports ephemeral resources and write-only attributes for Enterprise KV and database secrets engines, so supported secret values can be kept out of Terraform state.

### Protected volumes through Vault Secrets Operator

Source batches: `1.21`.

Vault Secrets Operator can deliver protected secrets directly to application pods through shared CSI volumes. Use this delivery mode in clusters that restrict native Kubernetes Secrets.

### Vault Service Broker

Source batches: `deprecation-notices`.

The Vault Service Broker is listed as pending removal, with end of support and removal both targeted for October 2026.
