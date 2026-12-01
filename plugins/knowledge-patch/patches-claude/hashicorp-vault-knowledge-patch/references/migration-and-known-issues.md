# Migration and Known Issues

## Upgrade planning and removed integrations

### Enterprise upgrade path analyzer

*Source batches: 2026-11-hashicorp-vault-release-notes.*

In Vault Enterprise 2.2.2, use the GUI upgrade path analyzer to plan a move between Enterprise versions. It shows version-specific breaking changes, behavior changes, and known issues, along with ordered upgrade steps and rollback guidance. [Upgrade path analyzer](https://developer.hashicorp.com/vault/docs/ui/upgrade-path-analyzer)

### Enterprise long-term support

*Source batches: 1.19.*

1.19 becomes the current Enterprise LTS release, with 1.16.x moving to long-term support.

### Deprecation warnings and plugin status

*Source batches: deprecation-notices.*

Newly deprecated built-in auth and secrets plugins log warnings on unseal, and affected `POST`, `GET`, and `LIST` responses include warnings. Inspect built-in plugin status via `/sys/plugins/catalog` or with `vault plugin info auth <name>` or `vault plugin info secret <name>`.

### Pending-removal mounts

*Source batches: deprecation-notices.*

Features pending removal fail and log errors, and affected built-in auth and secrets plugins cause an immediate Vault core shutdown. In an emergency, setting `VAULT_ALLOW_PENDING_REMOVAL_MOUNTS` in the server environment can temporarily restore deprecated behavior for eligible mounts.

### Upgrades blocked by removed features

*Source batches: deprecation-notices.*

If an upgrade fails because a removed feature is still in use, downgrade to a version that can load it if needed, replace the feature, and retry the upgrade.

### Centrify authentication

*Source batches: deprecation-notices.*

Official support for the Centrify auth plugin has ended. Migrate login workflows that rely on Centrify mounts before upgrading to a release that removes the plugin.

### Active Directory secrets engine

*Source batches: deprecation-notices.*

The Active Directory secrets engine is listed as removed, with removal targeted for Q1 2025. Replace mounts that still use this engine before upgrading.

### Vault Service Broker

*Source batches: deprecation-notices.*

The Vault Service Broker is listed as pending removal, with end of support and removal both targeted for October 2026.

### Beta request limiter removed

*Source batches: change-tracker.*

Vault deprecated the beta request limiter in 1.17.0 and removed it in 1.18.0. Remove its configuration when upgrading to 1.18 or later.

## Configuration and policy migrations

### Duplicate HCL attributes

*Source batches: 1.19-changelog, 1.21-changelog, 2.0.4, upgrade-safety.*

1.19.6 deprecates repeated attributes in HCL server configuration and ACL policy definitions. Consolidate assignments to the same attribute within a block.

1.21 rejects duplicate attributes. During that migration, setting `VAULT_ALLOW_PENDING_REMOVAL_DUPLICATE_HCL_ATTRIBUTES` in the Vault server environment downgrades these errors to warnings. In 2.0.4, that switch is removed: duplicate attributes in HCL server configuration or policies are unconditional parse errors.

Before upgrading, search Vault server logs for `policy contains duplicate attributes` and correct the affected policies. Once the upgrade enforces unique attributes, creating or using a token that references an affected policy can fail.

### List-valued policy parameters

*Source batches: 1.19-changelog, 1.21, deprecation-notices.*

Enterprise 1.19.12 lets servers opt in to per-element matching for list inputs checked by `allowed_parameters` and `denied_parameters`. Set the environment variable when starting the server.

```sh
VAULT_NEW_PER_ELEMENT_MATCHING_ON_LIST=true vault server -config=vault.hcl
```

Whole-list exact matching is retired in 1.21.x. Review policies that rely on whole-list equality and update them for per-element matching. During the 1.21 deprecation window, temporarily keep whole-list comparison while migrating policies with:

```sh
VAULT_LEGACY_EXACT_MATCHING_ON_LIST=true vault server -config=vault.hcl
```

### Snowflake authentication migration

*Source batches: 1.20, 1.21.*

Snowflake database password authentication is deprecated in 1.20 and retired by the Snowflake database plugin in 1.21.x. The database secrets engine supports key-pair authentication in Community as well as Enterprise. Move password-based connections to key-pair authentication before upgrading.

## Operator authentication and API compatibility

### Authentication for operator endpoints

*Source batches: 1.19, 1.19-changelog, upgrade-safety.*

In 1.19.17, previously unauthenticated `sys/generate-root`, `sys/replication/dr/secondary/generate-operation-token`, and `sys/rekey` require authentication by default. Update affected automation to send a token. To retain unauthenticated access to a specific operation in that release, include its corresponding value in the server's `enable_unauthenticated_access` setting: `generate-root`, `generate-operation-token`, or `rekey`.

Vault 2.0.0 requires a valid Vault token alongside seal or recovery key fragments for rekey, root-token generation, and DR operation-token generation. Update clients that submit fragments without a token before upgrading.

### Rekey cancellation nonce

*Source batches: 1.19, upgrade-safety.*

Include the in-progress rekey operation's nonce when cancelling it starting in 1.19.6. The same requirement applies after upgrading to 1.16.21, 1.17.18, 1.18.11, or 1.20.0 on those release lines.

### Canonical request paths and redirects

*Source batches: 1.19, 1.19-changelog, upgrade-safety, 1.21-changelog, important-changes, 2.0.4.*

Send canonical paths when calling the API. Vault 1.19.16 rejects uncleaned request paths; 1.19.19 redirects paths containing repeated slashes or dot segments to their canonical form. Clients sending these paths can see a redirect during an upgrade from 1.19.16.

Vault 1.20.10 rejects noncanonical paths. Normalize dot segments and repeated slashes in API clients before upgrading to that patch.

Enterprise 1.21.5 rejects noncanonical paths, including URL-encoded paths that fail canonical validation. Enterprise 1.21.8 restores redirects to cleaned paths for requests containing dot segments or repeated slashes.

Vault 2.0.0 rejects requests with path components such as `/../`, `/./`, or `//`. Normalize paths in callers that relied on redirects from patched 1.x releases. In 2.0.4, API redirects that clean up repeated slashes preserve query parameters such as `?list=true`.

### API client retry timing

*Source batches: 1.19-changelog.*

Starting in 1.19.6, the default API client waits for the `Retry-After` delay when retrying a response that provides one. The server rounds rate-limit quota delays up to the nearest second.

## Upgrade regressions and fixes

### AWS auto-join at startup

*Source batches: 1.20.*

AWS auto-join can fail at startup in 1.20.0. The failure is fixed in 1.20.3.

### Autopilot upgrades in 1.16

*Source batches: upgrade-safety.*

In 1.16.0, Autopilot upgrades can provision added nodes with the wrong Vault version. The fix is in 1.16.4.

### Static-role rotation during upgrades

*Source batches: 1.19.*

Early 1.19 releases could unexpectedly rotate database and LDAP static roles during upgrades or restarts. 1.19.3 fixes both cases and restores automated rotation after unseal.

### LDAP rotations on standby check-in

*Source batches: 1.20.*

In 1.20.0, standby node check-in can trigger duplicate LDAP password rotations. The issue is fixed in 1.20.1.

### Snowflake key-pair credential refresh

*Source batches: 1.19.*

Snowflake database mounts using key-pair authentication can encounter credential refresh failures. The issue dates to 1.18.4 and remains open in the 1.19 release notes.

### Local auth mount configuration

*Source batches: 1.19.*

Configuration writes to local LDAP, AWS, GCP, and Azure auth mounts can ignore the local flag in 1.19.

### Standby identity alias removal

*Source batches: upgrade-safety.*

A removed entity alias can remain in the standby's in-memory identity database. Upgrade affected clusters to 1.16.7 or 1.17.3 on the respective release line so standby nodes honor the removal.

### Identity group creation across clusters

*Source batches: change-tracker.*

In Enterprise 1.16.x and 1.17.x, concurrent identity group creation on the primary and a performance replication secondary can create duplicates. Send group creation requests to one cluster.

### Manual identity merges on performance secondaries

*Source batches: change-tracker.*

Send manual entity merges to the primary in Enterprise 1.16.x and 1.17.x. Merges sent to a performance replication secondary can fail to persist.

### AWS auth role external ID

*Source batches: change-tracker.*

Affected AWS auth role configuration requests in 1.17 can require `external_id`. Upgrade to 1.17.4 or later if a role without an external ID cannot be configured.

### KV v2 listing in the 1.21 GUI

*Source batches: upgrade-safety.*

Upgrade to 1.21.1 if the 1.21.0 GUI cannot list KV v2 metadata under an affected policy or if an Enterprise namespace cannot list its KV v2 secrets in the GUI.

### Azure static-role metadata in 1.21

*Source batches: upgrade-safety.*

Enterprise 1.21.1 fixes Azure static-role operations that fail in 1.21.0 because the engine cannot parse metadata as a map.

### Root-namespace GUI login defaults after upgrade

*Source batches: important-changes.*

After upgrading from Enterprise 1.20.0–1.20.7 or 1.21.0–1.21.2, rules targeting the root namespace can cause `GET /v1/sys/internal/ui/default-auth-methods` to return `data: null`. [GUI default authentication remediation](https://developer.hashicorp.com/vault/docs/v1.21.x/updates/important-changes#ui-default-auth-namespace-path)
