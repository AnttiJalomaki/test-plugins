# Security, Identity, and Governance

## ACL policy validation and capabilities

### ACL policy write validation (1.10-upgrade; upgrade-guide)

Starting in 1.10.6, ACL policy writes fail when the policy contains duplicate or invalid keys. Existing policies with those keys continue to work, but you must correct the source policy before writing it again.

Strict validation of policy writes applies from 1.11.0 in the 1.11 line and from 1.8.18 in the 1.8 line.

### Explicit namespace ACL labels (upgrade-guide)

Before upgrading to 1.6.0, 1.5.7, or 1.4.11, label every ACL `namespace` block with its intended namespace. Once the policies are corrected, their existing tokens work again.

```hcl
namespace "default" {
  policy = "read"
}
```

### Workload identity ACL policies (1.10.0-update-2)

Starting in 1.10.2, ACL policies can be attached to workload identities at namespace scope, and the API can list workload-attached policies. In 1.10.6, the ACL API accepts authorized workload identity tokens for policy list and get requests.

### Workload identities for agent, recommendation, and plan requests (1.11.0; changelog)

In 1.11.1, the Agent and Recommendations APIs accept authorized workload identity tokens. The job plan endpoint accepts them in Enterprise 1.11.8 and Community Edition 2.0.4.

### Fine-grained job submission permissions (1.11.0)

In 1.11.2, namespace ACL policies can delegate individual operations previously covered by `submit-job` through separate capabilities.

### Autoscaler permissions (1.11.0)

In Enterprise 1.11.1, the ACL `scale` policy includes `read-job` and `submit-recommendation`, which the Autoscaler needs for Nomad targets.

### Snapshot and license permissions (1.11.0)

In 1.11.3, use `snapshot-save` in the ACL `operator` block for `nomad operator snapshot save` and `license-read` for `nomad license get`. `operator:write` and `operator:read` also authorize those commands, respectively. The snapshot agent accepts either `operator:write` or both fine-grained capabilities.

```hcl
operator {
  capabilities = ["snapshot-save", "license-read"]
}
```

### Keyring rotation permission (1.11.0)

In 1.11.3, grant `keyring-rotate` in the ACL `operator` block to authorize `nomad operator root keyring rotate`.

### Sentinel management permissions (1.11.0)

In Enterprise 1.11.3, use the ACL `sentinel` block to delegate policy management. The `sentinel-submit` capability authorizes `nomad sentinel apply`, `sentinel-delete` authorizes `delete`, and `sentinel-read` authorizes `list` and `read`.

### Custom client ACL token values (2.0.0)

In 2.0.3, pass `-token` to `nomad acl token create` to supply the value for a new client ACL token.

```sh
nomad acl token create -name=worker -type=client -policy=worker -token="$new_token"
```

### Namespace authorization for search, volumes, and scaling policies (2026-10-hashicorp-nomad-release-notes)

In 2.1.1, the Prefix Search API returns IDs for jobs, deployments, allocations, evaluations, scaling policies, and volumes only from namespaces the caller is authorized to search. The Read Dynamic Host Volume and Read Scaling Policy APIs also enforce namespace authorization.

## Client registration, RPC identity, and heartbeats

### Client node introduction (1.11.0)

Set the server's `client_introduction` enforcement level to control client registration alongside mTLS. Generate a signed JWT with `nomad node intro create` or `/v1/acl/identity/client-introduction-token`, optionally restricting it by node name, node pool, and TTL, then pass it to the client for initial registration.

```sh
nomad agent -config=client.hcl -client-intro-token="$intro_token"
```

### Client RPC identity (1.11.0)

Servers issue and rotate a client identity token for RPC authentication and authorization after registration. Set the TTL with `node_identity_ttl` in the node pool and inspect it with `nomad node pool info`. Use `nomad node identity get` to inspect claims and `nomad node identity renew` to request rotation on the client's next heartbeat. The corresponding API paths are `/v1/client/identity` and `/v1/client/identity/renew`.

### Client identity renewal after server upgrades (2.0.0-update-2)

Nomad 2.0.0 fixes a client identity token renewal failure following server upgrades to 1.11.0 or later.

### Expired client node identities (2026-09-hashicorp-nomad-release-notes)

In 2.0.7, clients attempt to recreate expired node identities.

### Node heartbeat authorization (2026-10-hashicorp-nomad-release-notes)

Starting in 2.1.0, a client heartbeat can update only the sending client's own node.

## Workload identities, Consul, and Vault

### Consul and Vault allocation authentication (1.10.0; upgrade-guide)

Use workload identities for allocation authentication to Consul and Vault because the deprecated token-based workflows were removed. Tasks whose templates read Consul need a Consul workload identity configured explicitly because a `template` block no longer triggers automatic identity injection.

Remove `vault.allow_unauthenticated`, `vault.task_token_ttl`, `vault.token`, and `consul.allow_unauthenticated` from agent configurations before upgrading. Replace the job's `vault.policies` with a Vault role that specifies the policies and task token TTL.

### Consul workload identity fallback (1.10.0-update-2; changelog)

In Enterprise 1.10.14, Enterprise 1.11.8, and Community Edition 2.0.4, `service`, `template`, and `connect` blocks can fall back to the Nomad client agent's Consul token when a workload identity is unavailable.

### Per-cluster Consul tokens (1.10.0-update-2; 1.11.0)

Enterprise 1.10.9 supports supplying a separate Consul token through an environment variable for each configured Consul cluster.

In Enterprise 1.11.3, name the variable `CONSUL_HTTP_TOKEN_<name>`, substituting the configured `consul.name` for `<name>`.

### Consul workload identity token metadata (2.0.5)

Consul tokens created via workload identity now carry the issuing Nomad client's node ID in their metadata.

### Consul sidecar workload identities (1.11.0)

Starting in 1.11.1, add an `identity` block inside `sidecar_task` to make an additional workload identity available to the sidecar for third-party services. Nomad continues to configure the identity that the sidecar needs for Consul.

### Multiple Vault namespaces per job (1.11.0)

Enterprise 1.11.5 restores support for using multiple Vault namespaces within a single job.

### Vault setup KV mount (2.0.0)

In 2.0.4, pass `-kv-path` to `nomad setup vault` to select the Vault KV mount referenced by the generated workload policy.

```sh
nomad setup vault -kv-path=team-secrets
```

### Namespace-controlled workload identity claims (2.0.0)

In 2.0.3, define `required_extra_claims` and `optional_extra_claims` in the namespace specification to control the extra claims in workload identities.

### Task API socket address (1.10.0-update-2)

Starting in 1.10.3, tasks can use `NOMAD_UNIX_ADDR` to find the task API Unix socket when making requests with a workload identity.

### Wildcard namespace queries for native services (2026-09-hashicorp-nomad-release-notes)

Starting in 2.0.7, the default workload identity policy permits `namespace=*` queries for Nomad-native services.

### Vault token renewal retries (changelog)

The client can retry failed Vault token renewals starting in 2.0.3, Enterprise 1.11.7, and Enterprise 1.10.13.

### Vault token renewal behavior (2026-09-hashicorp-nomad-release-notes)

In 2.0.6, renewing a Vault token no longer triggers the task's `change_mode`. Nomad also stops renewing tokens for dead tasks.

## OIDC authentication

### OIDC client assertions and PKCE (1.10.0)

OIDC ACL auth methods support private-key JWT client assertions. To use PKCE with a client secret or a client assertion, set `OIDCEnablePKCE` to `true` in the auth method configuration and enable PKCE at the identity provider if it requires a separate setting.

### OIDC issuer in authorization responses (1.10.0-update-2)

Enterprise 1.10.7 supports the RFC 9207 `iss` authorization response parameter for OIDC providers that require it.

### Array-based OIDC claims (1.11.0)

Starting in 1.11.1, OIDC auth methods support array-valued claims.

## Sentinel and namespace quotas

### Sentinel policy scope (1.10.0)

`nomad sentinel apply` now requires `-scope` to specify which operation the policy applies to. The web UI also provides a Sentinel policy scope selector.

### Sentinel policies for volumes (1.10.0-update-2)

In Enterprise 1.10.4, use `-scope=csi-volumes` with `nomad sentinel apply` to target CSI volumes. Starting in 1.10.11, overriding a soft-mandatory volume policy requires the `sentinel-override` ACL capability.

### Sentinel policy imports (1.11.0)

In Enterprise 1.11.2, enable the `http` Sentinel import with `sentinel.additional_enabled_modules` to call an external validation service. Use the built-in `nomad_var` import to read Nomad variables under `nomad/sentinel` during policy evaluation.

```hcl
sentinel {
  additional_enabled_modules = ["http"]
}
```

### Custom Sentinel plugin protocol (upgrade-guide)

Before upgrading to Enterprise 1.8.1, rebuild custom Sentinel plugins with an SDK that supports Sentinel Plugin Protocol Version 3.

### Enterprise host volume governance (1.10.0)

Sentinel can evaluate a dynamic host volume specification at creation, and namespace quotas can limit provisioned host storage based on the volumes' requested maximum capacities. Volume creation targeting a node pool also checks the namespace's `node_pool_config` placement rules.

### Quota storage schema and Go API (1.10.0; upgrade-guide)

Move `variables_limit` to the `variables` field in a `storage` block inside `region_limit`. In the Go API, `QuotaSpec.RegionLimit` changes from `Resources` to `QuotaResources`, and `QuotaSpec.RegionLimit.Storage.Variables` replaces `QuotaSpec.VariablesLimit`. The deprecated fields are scheduled for removal in 1.12.0.

Upgrading Enterprise servers to 1.10.0 automatically migrates stored variable quota limits. Update quota files used by deployment tooling separately.

### Node pool quotas (1.11.0)

Starting in 1.11.2, set resource limits for particular node pools using `node_pool` in the quota specification.

### CPU quotas with reserved cores disabled (1.10.0-update-2)

In Enterprise 1.10.15, a quota can disallow reserved cores while still allowing jobs to request shared CPU through `resources.cpu`.

## Keyrings, signing keys, and TLS

### Vault Transit TLS verification (1.11.0-update-2)

In 1.11.0, the Vault Transit keyring provider defaults `tls_skip_verify` to `false`, so it verifies the Vault server's certificate when the setting is omitted.

### Keyring configuration blocks (1.11.0)

Starting in 1.11.3, agent configuration can contain more than two `keyring` blocks.

### Root-key prepublication (upgrade-guide)

In 1.8.3, Enterprise 1.7.11, and Enterprise 1.6.14, automatic rotation prepublishes a key halfway through `root_key_rotation_threshold` and activates it at the threshold. Manual rotation requires `-prepublish <duration>` or `-now`. Prepublish to give external workload identity verifiers time to pick up the key.

```sh
nomad operator root keyring rotate -prepublish 10m
```

### RSA workload identity signing keys (upgrade-guide)

New keys generated from 1.7 use `RS256`. On an upgraded cluster, check `/.well-known/jwks.json` for `"kty": "RSA"` and rotate the root key if you need RSA for an external verifier and the cluster has yet to publish an RSA key.

### Abbreviated root key IDs (1.10.0-update-2)

In Enterprise 1.10.15, `nomad operator root keyring remove` accepts an abbreviated key ID.

### Regional DNS names in generated certificates (changelog)

Starting in 1.10.3, the automatic `<role>.global.nomad` DNS name from `nomad tls cert create` is limited to certificates for the `global` region.

### Reloading TLS hostname verification (changelog)

Starting in 1.10.3, reloading the server applies changes to `tls.verify_server_hostname` to its internal RPC verification.

## Task filesystem and allocation logging

### Read-only allocation logs directory (1.10.0-update-2; changelog)

From Enterprise 1.10.11, Enterprise 1.11.5, and Community Edition 2.0.1, Nomad mounts the allocation logs directory read-only inside tasks whose drivers support filesystem isolation. Applications can write to stdout and stderr for Nomad to capture.

### Allocation log configuration (upgrade-guide)

From 1.5.5, use `logs.disabled = true` to opt out of allocation logging. The short-lived `logs.enabled` field is ignored from 1.5.5 and removed in 1.6.0.

### Allocation filesystem access to task secrets (2026-09-hashicorp-nomad-release-notes)

In 2.0.6, the allocation filesystem API blocks access to task secrets directories through symlinks.

### Migration of symlinked task directories (2026-10-hashicorp-nomad-release-notes)

Starting in 2.1.1, Nomad clients refuse to migrate task directories that are symlinks.

## Enterprise licenses and reporting

### Enterprise upgrade license check (upgrade-guide; upgrade-procedure)

Starting with Enterprise 1.6.0, the target binary's build date is checked against the license expiration date. Before upgrading servers, run `nomad license inspect` with the binary you are about to install.

### Enterprise 2.0 licensing messages (upgrade-guide)

Update scripts that match license output. Invalid license data now emits `invalid license data:`, license setup failures emit `failed to set nomad license:`, and missing reporting snapshots emit `no snapshots`. The inactive-license error is now `license is inactive, please update license`, while the expiry message `license expired, please update license` is emitted through the warning channel.

### Enterprise license utilization and product usage reporting (1.10-upgrade; 1.11.0)

In Enterprise 1.10.6, automated license utilization reports include detailed product usage information.

Set `disable_product_usage_reporting = true` in the agent's `reporting` configuration to omit detailed product usage metrics. If automated reporting is disabled, use `nomad operator utilization` to generate the report manually.

### Nonproduction and license configuration (1.11.0; 2.0.0-update-2)

Enterprise 1.11.4 adds `nonproduction` to server, license, and reporting configuration. It also recognizes PAO licenses and includes them in license reporting.

Community Edition 2.0.0 also supports the `nonproduction` agent configuration option.
