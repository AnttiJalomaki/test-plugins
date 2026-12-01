# Authentication, Identity, and Policy

## ACL and policy compatibility

### Templated policy paths

Source batches: `1.19`, `important-changes`, `upgrade-safety`, `2.0.4`.

1.19.17 rejects wildcards and globs in templated policy paths.

In 2.0.1, a `+` or `*` introduced by identity-template expansion causes `permission denied`. Use concrete identity metadata values and keep intentional wildcards directly in the policy path.

```hcl
path "group-kv/data/education/{{identity.groups.names.education.metadata.region}}/*" {
  capabilities = ["read"]
}
```

Vault 1.20.11 and 1.21.6 also reject identity template expansions that introduce `+` or `*` into an ACL path. Check identity metadata used in templates before moving to either version.

**2.0.4:** Set the following global HCL server option to reject slash characters introduced by rendered identity templates in policy paths. It defaults to `false`.

```hcl
deny_slash_in_templated_path = true
```

### List-valued policy parameters

Source batches: `1.19-changelog`, `1.21`, `deprecation-notices`.

Enterprise 1.19.12 lets servers opt in to per-element matching for list inputs checked by `allowed_parameters` and `denied_parameters`. Set the environment variable when starting the server.

```sh
VAULT_NEW_PER_ELEMENT_MATCHING_ON_LIST=true vault server -config=vault.hcl
```

Whole-list exact matching for `allowed_parameters` and `denied_parameters` is retired in 1.21.x. Review policies that rely on whole-list equality and update them for per-element matching.

During the 1.21 deprecation window, set `VAULT_LEGACY_EXACT_MATCHING_ON_LIST` in the server environment to temporarily keep whole-list comparison while migrating policies.

```sh
VAULT_LEGACY_EXACT_MATCHING_ON_LIST=true vault server -config=vault.hcl
```

### ACL policy parameter normalization

Source batches: `2.0.4`.

Vault lowercases policy names in the `policies` request parameter before checking `allowed_parameters` and `denied_parameters`. Use lowercase policy names in constraints on that field.

### Case-insensitive ACL denials

Source batches: `2026-11-hashicorp-vault-release-notes`.

Explicit ACL `deny` rules now match request paths case-insensitively under the usual path-specificity rules.

### LIST policy enforcement

Source batches: `1.20-changelog`.

In Enterprise 1.20.13, LIST requests with a trailing slash honor more-specific deny rules. Affected clients can start receiving permission errors after upgrading.

### Segment wildcards in resultant ACLs

Source batches: `1.20-changelog`.

Enterprise 1.20.5 includes segment-wildcard (`+`) paths in the `glob_paths` returned by resultant ACL queries alongside existing prefix rules.

### Sentinel soft-mandatory overrides

Source batches: `1.20-changelog`.

Enterprise 1.20.5 honors an explicit policy override for requests denied by a soft-mandatory Sentinel policy.

### Control Group response wrapping

Source batches: `2.0.4`.

When an Enterprise Control Group unwrap replays an approved request that returns a wrapped response, the replay preserves the wrapping metadata.

### Password-policy entropy source

Source batches: `1.21-changelog`.

Enterprise password policies can select `seal` as the entropy source to use seal entropy augmentation for generated passwords.

### Endpoint governing policies and KV access

Source batches: `change-tracker`, `important-changes`.

An endpoint governing policy can block access to KV even when the request uses a root token in Enterprise 2.0.0.

In Enterprise 2.0.0, GUI access to KV with a root token can fail on `sys/internal/ui/mounts` when an endpoint governing policy applies in a child namespace. Use the CLI or API for the workflow, or explicitly allow that mount-discovery request in the affected namespace's EGP when GUI access is required.

## LDAP, RADIUS, and cloud authentication

### LDAP aliases and distinguished-name lookup

Source batches: `change-tracker`, `1.19`.

Starting in 1.16.0, LDAP auth omits the `upndomain` suffix from entity alias names. Check existing alias mappings when upgrading an LDAP mount using that setting.

1.19.0 changes how LDAP auth searches for a user's distinguished name on mounts configured with `upndomain`.

### LDAP login passwords and null binds

Source batches: `2.0-changelog`, `deprecation-notices`.

**2.0-changelog:** LDAP auth requires a nonempty password at login.

Remove `deny_null_bind` from LDAP auth provisioning for the major upgrade targeted by the April 2026 removal notice. Vault enforces the password requirement even on mounts configured with `deny_null_bind=false`.

### LDAP root rotation and Active Directory

Source batches: `1.19-changelog`, `1.21`.

Enterprise 1.19.16 adds a `schema` field to LDAP auth configuration. Select the Active Directory schema to use its password encoding for root rotation. The field defaults to `openldap`.

**1.21:** Set a dedicated URL for LDAP auth root-account rotation when the auth mount uses an Active Directory forest's Global Catalog URL for login.

### RADIUS username matching

Source batches: `1.19`, `1.19-changelog`.

Starting in 1.19.0, RADIUS authentication matches usernames case-insensitively.

1.19.19 adds `case_insensitive_names` to control case-insensitive username handling and prevent case-based name collisions.

### Azure login validation and role binding

Source batches: `1.19`, `1.20`, `1.20-changelog`.

1.19.1 adds strict validation for Azure auth login requests. Uniform VM scale set authentication was affected by a regression fixed in 1.19.4.

Azure auth roles must bind at least one group or service principal ID starting in 1.20.0.

**1.20-changelog:** When Azure auth login requests supply `resource_group_name`, `vm_name`, or `vmss_name`, the values must match the corresponding token claims.

### Azure auth configuration precedence

Source batches: `change-tracker`.

Starting in 2.0.0, explicit Azure auth configuration takes precedence over environment variables. Check the stored auth mount configuration if changing the environment has no effect.

### Azure OIDC group lookup

Source batches: `2.0`.

The Azure OIDC provider supports `fetch_groups` to retrieve group memberships from the Azure Graph API.

### AWS auth role external ID

Source batches: `change-tracker`.

Affected AWS auth role configuration requests in 1.17 can require `external_id`. Upgrade to 1.17.4 or later if a role without an external ID cannot be configured.

### Kubernetes authentication audience warnings

Source batches: `1.20`.

Vault 1.20 warns when a Kubernetes auth role has no audience configured. Set the role's `audience` to match the audience in the service account token used to log in.

### Local auth mount configuration

Source batches: `1.19`.

Configuration writes to local LDAP, AWS, GCP, and Azure auth mounts can ignore the local flag in 1.19.

### JWKS refresh during JWT login

Source batches: `2.0`.

Starting in 2.0.1, JWT auth configured with `jwks_pairs` refreshes remote key sets during login only when the token's key ID is absent from every in-memory cache.

### Cloud Foundry auth client lifecycle

Source batches: `2.0`.

In 2.0.3, the Cloud Foundry auth plugin initializes its API client on demand for configuration writes and logins. Set `force_new_client` to `true` in the auth mount configuration to create a fresh client for each login.

### Centrify authentication

Source batches: `deprecation-notices`.

Official support for the Centrify auth plugin has ended. Migrate login workflows that rely on Centrify mounts before upgrading to a release that removes the plugin.

### AppRole SecretID expiration

Source batches: `2026-11-hashicorp-vault-release-notes`.

AppRole checks SecretID expiration during login, so Vault rejects an expired SecretID even if periodic tidy has yet to remove it.

### TPM auth verification setting

Source batches: `2026-11-hashicorp-vault-release-notes`.

The TPM auth method now honors its `InsecureSkipVerify` setting.

## Certificate authentication and auto-auth

### Forwarded client certificates

Source batches: `1.19-changelog`, `2.0.4`.

Starting in 1.19.10, `x_forwarded_for_client_cert_header` accepts RFC 9440 certificates encoded as Base64 between colons. This lets Vault use a certificate header from a Google Cloud Application Load Balancer for certificate authentication.

**2.0.4:** Certificate login accepts a forwarded client certificate even when the Vault listener has TLS disabled. The supported header formats now include those sent by Application Load Balancers (ALBs).

### Certificate metadata on failed login

Source batches: `1.19-changelog`.

Certificate auth's `enable_metadata_on_failures` option adds the client certificate metadata to failed login responses and audit records.

### Certificate login matching

Source batches: `1.21-changelog`.

Restrict a certificate auth role by subject organization with `allowed_organizations`, for example `allowed_organizations=Example`. For a directly configured non-CA certificate, login checks equality with the full certificate.

### Certificate authentication renewals

Source batches: `1.21-changelog`.

Starting in 1.21.3, the certificate presented for a certificate-auth renewal must match the session certificate.

### Certificate auth role quotas

Source batches: `1.21-changelog`.

Rate-limit quotas scoped to a role apply to certificate auth.

### Auto-auth after credential replacement

Source batches: `1.19-changelog`.

Set `enable_reauth_on_new_credentials` to let a supported auto-auth method authenticate again when credentials change. The certificate method can watch its certificate and private key files.

## Federation and login MFA

### SPIFFE workload authentication

Source batches: `1.21`.

The SPIFFE auth plugin lets workloads authenticate to Vault with SPIFFE Verifiable Identity Documents (SVIDs).

### SPIFFE peer certificate chain

Source batches: `2.0.4`.

Enterprise SPIFFE authentication verifies certificates using the full peer chain, including any intermediates presented by the client.

### SPIFFE JWT-SVID issuance

Source batches: `2.0`.

Authenticated workloads can request JWT-SVIDs from the Enterprise SPIFFE secrets engine for use as SPIFFE workload credentials.

### SAML internal URLs

Source batches: `1.21-changelog`.

Set `VAULT_SAML_DENY_INTERNAL_URLS` in the SAML auth plugin environment in 1.21.1 or later to reject `idp_metadata_url`, `idp_sso_url`, and `acs_urls` values that resolve to internal IP addresses.

### TOTP self-enrollment during login

Source batches: `1.21`, `1.21-changelog`.

Set `enable_self_enrollment=true` in the Enterprise TOTP login MFA method configuration to let users who lack a TOTP enrollment scan an enrollment QR code during sign-in.

## Identity entities, groups, and SCIM

### Identity deduplication

Source batches: `1.19`.

Identity deduplication is opt-in. Vault can resolve accidental duplicate identities, with force-deduplication gated separately.

### Standby identity alias removal

Source batches: `upgrade-safety`.

A removed entity alias can remain in the standby's in-memory identity database. Upgrade affected clusters to 1.16.7 or 1.17.3 on the respective release line so standby nodes honor the removal.

### Identity group creation across clusters

Source batches: `change-tracker`.

In Enterprise 1.16.x and 1.17.x, concurrent identity group creation on the primary and a performance replication secondary can create duplicates. Send group creation requests to one cluster.

### Manual identity merges on performance secondaries

Source batches: `change-tracker`.

Send manual entity merges to the primary in Enterprise 1.16.x and 1.17.x. Merges sent to a performance replication secondary can fail to persist.

### Identity entity merge capability

Source batches: `1.19-changelog`.

In 1.19.17, policies authorizing entity merges must grant `sudo` on `identity/entity/merge`.

### SCIM-managed entity merges

Source batches: `2.0.4`.

Enterprise `identity/entity/merge` rejects a merge if any entity involved is SCIM-managed.

### Entity batch deletion scope

Source batches: `2.0.4`.

`identity/entity/batch-delete` deletes entities only within the request's namespace. Run separate requests in each namespace when deleting entities across namespaces.

### Entity update selectors

Source batches: `2.0.4`.

When updating through `identity/entity/name`, any supplied `id` or `external_id` must match the entity selected by name.

### Identity entity list metadata

Source batches: `2.0.4`.

The entity list's `key_info` now includes entity status and timestamps for entities and aliases.

### Custom alias metadata

Source batches: `1.21-changelog`.

In Enterprise, `alias_metadata` populates custom identity alias metadata. Set it on AppRole, AWS, certificate, LDAP, Okta, RADIUS, or SCEP roles, on GitHub auth configuration, or on individual userpass users.

### SCIM identity provisioning

Source batches: `2.0`.

Vault Enterprise can provision identity entities and groups from an external identity platform over SCIM.

### SCIM PATCH operations

Source batches: `2.0-changelog`.

In 2.0.1, a group PATCH `remove` operation can target one member with the path `members[value eq "id"]`, using the actual member ID in place of `id`. In Enterprise 2.0.3, a PATCH to `scim/v2/Users` can include multiple operations and explicit `path` values, with edits to user metadata and name as well as active status.

### SCIM list filters

Source batches: `2.0.4`.

Enterprise `GET /scim/v2/Users` supports `eq` on `userName`, `externalId`, and `active`, while `GET /scim/v2/Groups` supports `eq` on `displayName`. Both support `gt`, `ge`, `lt`, and `le` on `meta.lastModified`, return HTTP 400 for unsupported expressions, and advertise `filter.supported: true` in `ServiceProviderConfig`.

```http
GET /scim/v2/Users?filter=userName%20eq%20%22alice%22
```

### SCIM user group memberships

Source batches: `2.0.4`.

SCIM user responses include a read-only `groups` field listing the user's direct memberships managed by the requesting SCIM client.

### SCIM group removal and recovery

Source batches: `change-tracker`, `important-changes`.

Removing a user from an Okta group through SCIM can leave the user's Vault group access in place in Enterprise 2.0.0. Upgrade to 2.0.1 and verify that the affected memberships have been removed from Vault.

To repair Vault group membership while still on Enterprise 2.0.0, unlink and relink the affected push group in the identity provider. This recreates the Vault group with the intended members.

## Agent Registry and OAuth resource servers

### Agent authorization and activation

Source batches: `2.0`, `2.0-changelog`, `release-notes`.

Vault 2.0.3 makes native AI agent support available to all customers as a public beta.

In Enterprise 2.0.3, register agents in the Agent Registry and configure Vault as an OAuth resource server. Registered agents can then authorize Vault requests directly with OAuth 2.0 JWTs.

Agentic IAM is generally available in Vault Enterprise 2.1.0. Neither Agentic IAM nor the OAuth resource server API requires an activation flag.

### Agent registration entity IDs

Source batches: `release-notes`.

In 2.0.4, the `key_info` entries returned by `/agent-registry/registration/id` and `/agent-registry/registration/display-name` include `entity_id`. Use it to associate listed registrations with their Vault identity entities.

### Agent registry ceiling policies

Source batches: `release-notes`.

In Enterprise 2.1.0, registered agents can use ceiling policies that contain `deny` statements. Vault applies the denials during authorization without failing requests merely because the ceiling contains a denial.

### OAuth resource server lookup by ID

Source batches: `2.0.4`.

Read an Enterprise OAuth resource server profile by its configuration ID with `GET /v1/sys/config/oauth-resource-server/id/<config_id>`.

### OAuth resource server JWT type

Source batches: `2.0.4`.

The Enterprise OAuth resource server accepts JWTs with no `typ` header. If present, `typ` must be `at+jwt`, `application/at+jwt`, or `JWT`.

### OAuth resource server issuers

Source batches: `release-notes`.

In Enterprise 2.1.0, set `issuer_id` when creating an OAuth resource server profile because profile updates cannot change it. Vault normalizes the issuer before looking up the profile during identity alias creation.

### OAuth JWT uniqueness claims

Source batches: `release-notes`.

Enterprise 2.1.0 lets OAuth resource servers use nonstandard JWT claims to determine token uniqueness, so they can work with identity providers that use different claims.

### Rich Authorization Request policy controls

Source batches: `2.0.4`.

In a Rich Authorization Request (RAR), use `allowed_parameters`, `denied_parameters`, and `required_parameters` inside `authorization_details` to constrain request parameters. RAR also supports identity template expressions such as `{{identity.entity.id}}`.

### Optional authorization details

Source batches: `2.0.4`.

When authorization details are optional on an Enterprise OAuth resource server, `"authorization_details": []` is treated as an omitted claim and the request proceeds through normal identity and policy authorization.

### OAuth JWT revocation

Source batches: `release-notes`.

In Enterprise 2.1.0, use Vault's token revoke APIs to revoke an OAuth 2.0 JWT for use with Vault. Other services can still accept the same JWT. [Token revoke API](https://developer.hashicorp.com/vault/api-docs/auth/token#revoke-a-token)

## Rate-limit quotas

### Entity and collective quotas

Source batches: `1.20`, `1.20-changelog`.

**1.20:** Enterprise can apply rate-limit quotas per identity entity ID, allowing clients behind the same IP address to have separate limits.

**1.20:** Enterprise can apply a shared rate limit to all matching requests. Scope a collective quota globally or to a namespace, mount, or path.

**1.20-changelog:** Use the `group_by` field in the Enterprise rate-limit quota API to select the quota's grouping mode.
