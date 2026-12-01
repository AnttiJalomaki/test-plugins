# Identity and Policy

## Allocation authentication and ACLs

### Consul and Vault allocation authentication

Use workload identities for allocation authentication to Consul and Vault because the deprecated token-based workflows were removed. Tasks whose templates read Consul need a Consul workload identity configured explicitly because a `template` block no longer triggers automatic identity injection.

Remove `vault.allow_unauthenticated`, `vault.task_token_ttl`, `vault.token`, and `consul.allow_unauthenticated` from agent configurations before upgrading. Replace the job's `vault.policies` with a Vault role that specifies the policies and task token TTL.

(Source batch: `1.10.0`; `upgrade-guide`.)

### ACL policy write validation

Starting in 1.10.6, ACL policy writes fail when the policy contains duplicate or invalid keys. Existing policies with those keys continue to work, but you must correct the source policy before writing it again.

Strict validation of policy writes applies from 1.11.0 in the 1.11 line and from 1.8.18 in the 1.8 line.

(Source batch: `1.10-upgrade`; `upgrade-guide`.)

### Explicit namespace ACL labels

Before upgrading to 1.6.0, 1.5.7, or 1.4.11, label every ACL `namespace` block with its intended namespace. Once the policies are corrected, their existing tokens work again.

```hcl
namespace "default" {
  policy = "read"
}
```

(Source batch: `upgrade-guide`.)

### ACL self-token status codes

In 1.10.1, `/v1/acl/token/self` returns HTTP 200 with a body indicating that ACLs are disabled when ACLs are off, and HTTP 403 when ACLs are on and the request lacks a valid token. Both cases previously returned HTTP 404.

(Source batch: `1.10-upgrade`.)

### Workload identity ACL policies

Starting in 1.10.2, ACL policies can be attached to workload identities at namespace scope, and the API can list workload-attached policies. In 1.10.6, the ACL API accepts authorized workload identity tokens for policy list and get requests.

(Source batch: `1.10.0-update-2`.)

### Workload identities for agent, recommendation, and plan requests

In 1.11.1, the Agent and Recommendations APIs accept authorized workload identity tokens. Enterprise 1.11.8 and Community Edition 2.0.4 also accept them on the job plan endpoint.

(Source batch: `1.11.0`; `changelog`.)

### Namespace-controlled workload identity claims

In 2.0.3, define `required_extra_claims` and `optional_extra_claims` in the namespace specification to control the extra claims in workload identities.

(Source batch: `2.0.0`.)

### Task API socket address

Starting in 1.10.3, tasks can use `NOMAD_UNIX_ADDR` to find the task API Unix socket when making requests with a workload identity.

(Source batch: `1.10.0-update-2`.)

### Fine-grained job submission permissions

In 1.11.2, namespace ACL policies can delegate individual operations previously covered by `submit-job` through separate capabilities.

(Source batch: `1.11.0`.)

### Autoscaler permissions

In Enterprise 1.11.1, the ACL `scale` policy includes `read-job` and `submit-recommendation`, which the Autoscaler needs for Nomad targets.

(Source batch: `1.11.0`.)

### Snapshot and license permissions

In 1.11.3, use `snapshot-save` in the ACL `operator` block for `nomad operator snapshot save` and `license-read` for `nomad license get`. `operator:write` and `operator:read` also authorize those commands, respectively. The snapshot agent accepts either `operator:write` or both fine-grained capabilities.

```hcl
operator {
  capabilities = ["snapshot-save", "license-read"]
}
```

(Source batch: `1.11.0`.)

### Keyring rotation permission

In 1.11.3, grant `keyring-rotate` in the ACL `operator` block to authorize `nomad operator root keyring rotate`.

(Source batch: `1.11.0`.)

### Sentinel management permissions

In Enterprise 1.11.3, use the ACL `sentinel` block to delegate policy management. The `sentinel-submit` capability authorizes `nomad sentinel apply`, `sentinel-delete` authorizes `delete`, and `sentinel-read` authorizes `list` and `read`.

(Source batch: `1.11.0`.)

### Custom client ACL token values

In 2.0.3, pass `-token` to `nomad acl token create` to supply the value for a new client ACL token.

```sh
nomad acl token create -name=worker -type=client -policy=worker -token="$new_token"
```

(Source batch: `2.0.0`.)

### Namespace authorization for search, volumes, and scaling policies

In 2.1.1, the Prefix Search API returns IDs for jobs, deployments, allocations, evaluations, scaling policies, and volumes only from namespaces the caller is authorized to search. The Read Dynamic Host Volume and Read Scaling Policy APIs also enforce namespace authorization.

(Source batch: `2026-10-hashicorp-nomad-release-notes`.)

### Wildcard namespace queries for native services

Starting in 2.0.7, the default workload identity policy permits `namespace=*` queries for Nomad-native services.

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)

### Go event stream authorization

Starting in Enterprise 1.10.7, authorized Go API clients can request the event stream without specifying a topic filter using a token with ordinary event-stream permissions.

(Source batch: `1.10.0-update-2`.)

## OIDC authentication

### OIDC client assertions and PKCE

OIDC ACL auth methods support private-key JWT client assertions. To use PKCE with a client secret or a client assertion, set `OIDCEnablePKCE` to `true` in the auth method configuration and enable PKCE at the identity provider if it requires a separate setting.

(Source batch: `1.10.0`.)

### OIDC issuer in authorization responses

Enterprise 1.10.7 supports the RFC 9207 `iss` authorization response parameter for OIDC providers that require it.

(Source batch: `1.10.0-update-2`.)

### Array-based OIDC claims

Starting in 1.11.1, OIDC auth methods support array-valued claims.

(Source batch: `1.11.0`.)

## Client registration and RPC identity

### Client node introduction

Set the server's `client_introduction` enforcement level to control client registration alongside mTLS. Generate a signed JWT with `nomad node intro create` or `/v1/acl/identity/client-introduction-token`, optionally restricting it by node name, node pool, and TTL, then pass it to the client for initial registration.

```sh
nomad agent -config=client.hcl -client-intro-token="$intro_token"
```

(Source batch: `1.11.0`.)

### Client RPC identity

Servers issue and rotate a client identity token for RPC authentication and authorization after registration. Set the TTL with `node_identity_ttl` in the node pool and inspect it with `nomad node pool info`. Use `nomad node identity get` to inspect claims and `nomad node identity renew` to request rotation on the client's next heartbeat. The corresponding API paths are `/v1/client/identity` and `/v1/client/identity/renew`.

(Source batch: `1.11.0`.)

### Client identity renewal after server upgrades

Nomad 2.0.0 fixes a client identity token renewal failure following server upgrades to 1.11.0 or later.

(Source batch: `2.0.0-update-2`.)

### Expired client node identities

In 2.0.7, clients attempt to recreate expired node identities.

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)

### Node heartbeat authorization

Starting in 2.1.0, a client heartbeat can update only the sending client's own node.

(Source batch: `2026-10-hashicorp-nomad-release-notes`.)

## Consul and Vault integration

### Consul workload identity fallback

In Enterprise 1.10.14, Enterprise 1.11.8, and Community Edition 2.0.4, `service`, `template`, and `connect` blocks can fall back to the Nomad client agent's Consul token when a workload identity is unavailable.

(Source batch: `1.10.0-update-2`; `changelog`.)

### Per-cluster Consul tokens

Enterprise 1.10.9 supports supplying a separate Consul token through an environment variable for each configured Consul cluster.

In Enterprise 1.11.3, name the variable `CONSUL_HTTP_TOKEN_<name>`, substituting the configured `consul.name` for `<name>`.

(Source batch: `1.10.0-update-2`; `1.11.0`.)

### Consul sidecar workload identities

Starting in 1.11.1, add an `identity` block inside `sidecar_task` to make an additional workload identity available to the sidecar for third-party services. Nomad continues to configure the identity that the sidecar needs for Consul.

(Source batch: `1.11.0`.)

### Consul workload identity token metadata

Consul tokens created via workload identity now carry the issuing Nomad client's node ID in their metadata.

(Source batch: `2.0.5`.)

### Multiple Vault namespaces per job

Enterprise 1.11.5 restores support for using multiple Vault namespaces within a single job.

(Source batch: `1.11.0`.)

### Vault setup KV mount

In 2.0.4, pass `-kv-path` to `nomad setup vault` to select the Vault KV mount referenced by the generated workload policy.

```sh
nomad setup vault -kv-path=team-secrets
```

(Source batch: `2.0.0`.)

### Vault token renewal retries

The client can retry failed Vault token renewals starting in 2.0.3, Enterprise 1.11.7, and Enterprise 1.10.13.

(Source batch: `changelog`.)

### Vault token renewal behavior

In 2.0.6, renewing a Vault token no longer triggers the task's `change_mode`. Nomad also stops renewing tokens for dead tasks.

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)

### Vault template lease duration

In 2.0.4, clients can override the default lease duration for Vault template reads from paths that return no lease.

(Source batch: `2.0.0`.)

## Task secrets

### Job specification secrets

A `secret` block fetches named values from Nomad, Vault, or a custom secret provider. Reference a fetched key as `${secret.<name>.<key>}` in the task specification, for example when a secret named `download` provides the artifact URL.

```hcl
artifact {
  source = "${secret.download.url}"
}
```

Starting in 1.11.1, the secret provider plugin receives the job ID and namespace in its environment. Enterprise 1.11.4 and Community Edition 2.0.0 allow secrets plugins up to 60 seconds to execute.

(Source batch: `1.11.0`; `2.0.0-update-2`.)

### Secret refetch during prestart

The client can now refetch task secrets during prestart.

(Source batch: `2.0.5`.)

### Task secret interpolation in services

Task secret references such as `${secret.settings.value}` now resolve in service `tags` and in a service check's `header` and `args`.

(Source batch: `2.0.5`.)

### Allocation filesystem access to task secrets

In 2.0.6, the allocation filesystem API blocks access to task secrets directories through symlinks.

(Source batch: `2026-09-hashicorp-nomad-release-notes`.)

## Keyrings and TLS verification

### Vault Transit TLS verification

In 1.11.0, the Vault Transit keyring provider defaults `tls_skip_verify` to `false`, so it verifies the Vault server's certificate when the setting is omitted.

(Source batch: `1.11.0-update-2`.)

### Keyring configuration blocks

Starting in 1.11.3, agent configuration can contain more than two `keyring` blocks.

(Source batch: `1.11.0`.)

### Root-key prepublication

In 1.8.3, Enterprise 1.7.11, and Enterprise 1.6.14, automatic rotation prepublishes a key halfway through `root_key_rotation_threshold` and activates it at the threshold. Manual rotation requires `-prepublish <duration>` or `-now`. Prepublish to give external workload identity verifiers time to pick up the key.

```sh
nomad operator root keyring rotate -prepublish 10m
```

(Source batch: `upgrade-guide`.)

### RSA workload identity signing keys

New keys generated from 1.7 use `RS256`. On an upgraded cluster, check `/.well-known/jwks.json` for `"kty": "RSA"` and rotate the root key if you need RSA for an external verifier and the cluster has yet to publish an RSA key.

(Source batch: `upgrade-guide`.)

### Abbreviated root key IDs

In Enterprise 1.10.15, `nomad operator root keyring remove` accepts an abbreviated key ID.

(Source batch: `1.10.0-update-2`.)

### Regional DNS names in generated certificates

Starting in 1.10.3, the automatic `<role>.global.nomad` DNS name from `nomad tls cert create` is limited to certificates for the `global` region.

(Source batch: `changelog`.)

### Reloading TLS hostname verification

Starting in 1.10.3, reloading the server applies changes to `tls.verify_server_hostname` to its internal RPC verification.

(Source batch: `changelog`.)

## Sentinel and quotas

### Sentinel policy scope

`nomad sentinel apply` now requires `-scope` to specify which operation the policy applies to. The web UI also provides a Sentinel policy scope selector.

(Source batch: `1.10.0`.)

### Enterprise host volume governance

Sentinel can evaluate a dynamic host volume specification at creation, and namespace quotas can limit provisioned host storage based on the volumes' requested maximum capacities. Volume creation targeting a node pool also checks the namespace's `node_pool_config` placement rules.

(Source batch: `1.10.0`.)

### Sentinel policies for volumes

In Enterprise 1.10.4, use `-scope=csi-volumes` with `nomad sentinel apply` to target CSI volumes. Starting in 1.10.11, overriding a soft-mandatory volume policy requires the `sentinel-override` ACL capability.

(Source batch: `1.10.0-update-2`.)

### Sentinel policy imports

In Enterprise 1.11.2, enable the `http` Sentinel import with `sentinel.additional_enabled_modules` to call an external validation service. Use the built-in `nomad_var` import to read Nomad variables under `nomad/sentinel` during policy evaluation.

```hcl
sentinel {
  additional_enabled_modules = ["http"]
}
```

(Source batch: `1.11.0`.)

### Custom Sentinel plugin protocol

Before upgrading to Enterprise 1.8.1, rebuild custom Sentinel plugins with an SDK that supports Sentinel Plugin Protocol Version 3.

(Source batch: `upgrade-guide`.)

### Quota storage schema and Go API

Move `variables_limit` to the `variables` field in a `storage` block inside `region_limit`. In the Go API, `QuotaSpec.RegionLimit` changes from `Resources` to `QuotaResources`, and `QuotaSpec.RegionLimit.Storage.Variables` replaces `QuotaSpec.VariablesLimit`. The deprecated fields are scheduled for removal in 1.12.0.

Upgrading Enterprise servers to 1.10.0 automatically migrates stored variable quota limits. Update quota files used by deployment tooling separately.

(Source batch: `1.10.0`; `upgrade-guide`.)

### Node pool quotas

Starting in 1.11.2, set resource limits for particular node pools using `node_pool` in the quota specification.

(Source batch: `1.11.0`.)

### CPU quotas with reserved cores disabled

In Enterprise 1.10.15, a quota can disallow reserved cores while still allowing jobs to request shared CPU through `resources.cpu`.

(Source batch: `1.10.0-update-2`.)
