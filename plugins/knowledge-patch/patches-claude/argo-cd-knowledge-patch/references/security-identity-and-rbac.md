# Security, Identity, and RBAC

## Application, repository, and extension permissions

### Application log permissions

*Attribution: `3.0.0`.*

Argo CD enforces log RBAC by default. Grant roles that need application logs the `logs, get` permission for the relevant applications.

```csv
p, role:team-a, logs, get, team-a/*, allow
```

### Permissions on managed resources

*Attribution: `3.0.0`.*

Application-level `update` and `delete` grants now apply to the Application object itself by default. Grant actions on managed resources explicitly.

```csv
p, role:team-a, applications, update/apps/Deployment/team-a/storefront, team-a/*, allow
```

### Application rollback RBAC

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

Argo CD supports a dedicated RBAC permission for Application rollback. Use it to grant rollback access separately from sync access. [Change #28924](https://github.com/argoproj/argo-cd/pull/28924)

### RBAC role validation

*Attribution: `3.0.0`.*

RBAC validation checks that references between user-defined roles and policies resolve.

### Repository update permission for upserts

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

In 3.4.15, 3.5.9, and 3.6.3, a repository create request that uses upsert to overwrite an existing repository requires `update` permission on that repository. [Advisory](https://github.com/argoproj/argo-cd/security/advisories/GHSA-mfgm-4p7x-3ccr)

### ApplicationSet namespace checks on deletion

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

In 3.4.15, 3.5.9, and 3.6.3, the ApplicationSet delete API enforces the configured allowed ApplicationSet namespaces. [Advisory](https://github.com/argoproj/argo-cd/security/advisories/GHSA-rvmf-gjc9-wjgq)

### AppProject checks for deletion hooks

*Attribution: `2026-10-argoproj-argo-cd-release-notes`.*

Argo CD 3.3.15, 3.4.10, and 3.5.4 enforce AppProject restrictions on resources used as `PreDelete` and `PostDelete` hooks. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.4)

### Namespace-aware extension proxy RBAC

*Attribution: `2026-10-argoproj-argo-cd-release-notes`.*

When Applications in any namespace are enabled, Argo CD 3.3.15, 3.4.10, and 3.5.4 include the Application namespace in extension proxy RBAC checks. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.4)

### Impersonation for API server operations

*Attribution: `3.5.0`.*

Impersonation is beta and now covers API server operations such as reading logs and deleting resources. Strict enforcement can be disabled. [Operations #26898](https://github.com/argoproj/argo-cd/pull/26898), [Beta #27576](https://github.com/argoproj/argo-cd/pull/27576), [Enforcement #28595](https://github.com/argoproj/argo-cd/pull/28595)

## Source verification and transport security

### Source integrity verification

*Attribution: `3.5.0`.*

Argo CD can verify source integrity, and the CLI supports configuring it. Source Hydrator can also verify its dry source through an alpha feature that requires opt-in. [Verification #25371](https://github.com/argoproj/argo-cd/pull/25371), [CLI #26997](https://github.com/argoproj/argo-cd/pull/26997), [Hydrator #28084](https://github.com/argoproj/argo-cd/pull/28084)

### GPG key algorithm recognition

*Attribution: `2026-11-argoproj-argo-cd-release-notes-1`.*

GPG key parsing in Argo CD 3.5.7 recognizes additional key algorithms for Git signature verification. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

### Repo-server mutual TLS

*Attribution: `3.5.0`.*

Repo-server supports mutual TLS, allowing deployments to require clients connecting to repo-server to authenticate with certificates. [Change #26715](https://github.com/argoproj/argo-cd/pull/26715)

### TLS policy for Dex and Argo CD servers

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

Dex supports configuration of TLS cipher suites, curve preferences, and the minimum TLS version for its web endpoint. The Argo CD API server and repo-server also support configurable curve preferences. [Dex ciphers and curves #30217](https://github.com/argoproj/argo-cd/pull/30217) · [Dex minimum version #28712](https://github.com/argoproj/argo-cd/pull/28712) · [Server curves #28846](https://github.com/argoproj/argo-cd/pull/28846)

### eMudhra CA certificates

*Attribution: `2026-10-argoproj-argo-cd-release-notes`.*

Argo CD 3.3.18 includes a security fix for compromised eMudhra CA certificates. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.3.18)

## Azure repository and cluster identities

### Azure Workload Identity for repositories

*Attribution: `3.0.0`.*

Argo CD can use Azure Workload Identity to authenticate to Git and OCI repositories.

### Azure DevOps repository authentication

*Attribution: `3.5.0`.*

Argo CD can authenticate to Azure DevOps repositories using an Azure service principal. [Change #25324](https://github.com/argoproj/argo-cd/pull/25324)

### Azure credentials in repository templates

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

Azure credential templates in `repo-creds` accept the same key names as individual Azure repository credentials. [Change #29415](https://github.com/argoproj/argo-cd/pull/29415)

### Proof-of-possession tokens for hybrid AKS

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

Azure service-principal authentication can optionally use proof-of-possession tokens for Azure hybrid AKS clusters. [Change #26593](https://github.com/argoproj/argo-cd/pull/26593)

### Cluster exec credential plugin fields

*Attribution: `3.5.0`.*

Cluster `ExecProviderConfig` accepts `ProvideClusterInfo` and `Config` for supplying cluster information and plugin configuration to Kubernetes exec credential providers. [Change #27976](https://github.com/argoproj/argo-cd/pull/27976)

## Entra ID, OIDC, and session handling

### Azure Workload Identity for Entra SSO

*Attribution: `3.0.0`.*

Entra single sign-on can use Azure Workload Identity for OIDC client authentication.

### Entra ID token identifiers

*Attribution: `3.4.6`.*

Argo CD uses the Entra ID `uti` claim as the token identifier when `jti` is absent.

### Microsoft Entra ID group claim overflow

*Attribution: `3.5.0`.*

Argo CD can retrieve group memberships through Microsoft Graph when Entra ID signals group claim overflow in the token. [Change #27397](https://github.com/argoproj/argo-cd/pull/27397)

### Custom OIDC UserInfo URL

*Attribution: `3.5.0`.*

An OIDC integration can use a custom URL for UserInfo requests. [Change #27720](https://github.com/argoproj/argo-cd/pull/27720)

### OIDC UserInfo cache expiry

*Attribution: `2026-11-argoproj-argo-cd-release-notes-1`.*

Argo CD 3.3.19, 3.4.13, and 3.5.7 apply the configured UserInfo cache limit even when the identity provider's UserInfo response omits expiry. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

### OIDC session renewal

*Attribution: `3.4.6`.*

Argo CD can renew an expired OIDC session when it has a refresh token from the identity provider.

### Concurrent login rate limiting

*Attribution: `2026-10-argoproj-argo-cd-release-notes`.*

In Argo CD 3.3.15, 3.4.10, and 3.5.4, the failed-login rate limit also applies to concurrent login attempts. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.4)

### Bearer tokens for terminal connections

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

The terminal WebSocket endpoint accepts bearer-token authentication. [Change #28285](https://github.com/argoproj/argo-cd/pull/28285)

## Dex and SSO configuration

### Dex environment variable substitution

*Attribution: `3.3.13`.*

Argo CD again expands environment variable references in the Dex configuration.

### Literal dollar signs in Dex configuration

*Attribution: `2026-11-argoproj-argo-cd-release-notes-1`.*

With `DEX_EXPAND_ENV` disabled, Argo CD 3.3.19, 3.4.13, and 3.5.7 preserve literal dollar signs in the Dex configuration. [Release notes](https://github.com/argoproj/argo-cd/releases/tag/v3.5.7)

### Dex storage configuration

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

Configure the Dex storage type and backend settings through `argocd-cm`. [Change #28624](https://github.com/argoproj/argo-cd/pull/28624)

### Redirecting sign-in to a Dex connector

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

Argo CD can redirect sign-in to a selected Dex connector. This login flow is alpha in 3.6. [Change #24221](https://github.com/argoproj/argo-cd/pull/24221)

### SSO login button text

*Attribution: `2026-11-argoproj-argo-cd-release-notes-2`.*

Set `ui.loginButtonText` to customize the SSO button label. [Change #28254](https://github.com/argoproj/argo-cd/pull/28254)

```yaml
data:
  ui.loginButtonText: Sign in with company SSO
```

### Generated Dex configuration permissions

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

Argo CD 3.4.15, 3.5.9, and 3.6.3 restrict read access to the generated Dex configuration file, which can contain SSO secrets. [Advisory](https://github.com/argoproj/argo-cd/security/advisories/GHSA-8cfq-7w4v-ggm3)

## API, static assets, and credential protection

### Static asset symlink handling

*Attribution: `3.1.0`.*

The API server blocks symlink traversal when serving static assets. Keep files served by that endpoint within its configured asset directory. [Change #22936](https://github.com/argoproj/argo-cd/pull/22936)

### Bitbucket Cloud webhook credential handling

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

Argo CD 3.4.15, 3.5.9, and 3.6.3 prevent Bitbucket Cloud webhook payloads from choosing the host that receives stored repository credentials. [Advisory](https://github.com/argoproj/argo-cd/security/advisories/GHSA-q4f6-wc8m-r246)

### API server availability fix

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

Argo CD 3.4.15, 3.5.9, and 3.6.3 fix a crash that unauthenticated API requests could trigger. [Advisory](https://github.com/argoproj/argo-cd/security/advisories/GHSA-w7rw-fg89-2cjf)

### Helm chart home links

*Attribution: `2026-11-argoproj-argo-cd-release-notes-3`.*

Argo CD 3.4.15, 3.5.9, and 3.6.3 fix stored cross-site scripting in Helm chart home links on the Application details page. [Advisory](https://github.com/argoproj/argo-cd/security/advisories/GHSA-rxm8-qc6h-3c8h)
