# Audit, Events, Billing, and UI

## Audit devices and logged data

### File audit permissions and unseal

*Source batches: 1.19, 1.19-changelog, 1.20-changelog, upgrade-safety.*

Starting in 1.19.7, file audit devices reject executable permission bits. Use a file mode such as `0600`. Vault 1.16.23 and 1.18.12 also reject executable permission bits; check file audit modes before upgrading to those patches.

In 1.20.1, Vault refuses to unseal if its only configured file audit device has executable permissions. In 1.19.16 and Enterprise 1.20.10, unseal warns about executable bits on existing audit files and clears them so unseal can proceed.

### User-Agent in audit records

*Source batches: 1.19-changelog.*

Requests with a User-Agent header have its raw value recorded in audit logs by default. Enable HMAC for the header if its contents should be masked.

```sh
vault write sys/config/auditing/request-headers/user-agent hmac=true
```

### Default audit headers

*Source batches: change-tracker.*

Starting in 1.17.0, the audit request-header configuration includes defaults that cannot be removed.

### Token values in audit logs

*Source batches: change-tracker.*

Affected releases can record client tokens and token accessors in plaintext in audit logs. The fixes are 1.16.9 and 1.17.5, and logs from affected releases can still contain those values.

### Supplemental audit data

*Source batches: 2.0-changelog.*

Response-type audit entries can include `supplemental_audit_data` in the request and response objects, including OCSP response fields such as `ocsp_status` and `serial_number`. Values are HMACed by default, and the corresponding `audit-non-hmac-request-keys` and `audit-non-hmac-response-keys` settings also apply to these supplemental fields.

### Oversized syslog audit payloads

*Source batches: 2026-11-hashicorp-vault-release-notes.*

The syslog audit device splits payloads that exceed the Unix datagram size limit and retries sends when the socket buffer is temporarily full.

## Event delivery and consistency

### Event delivery and subscriptions

*Source batches: 1.19.*

Enterprise sends events to subscribers connected to any node within the cluster, and secret-deletion subscriptions support non-root tokens. Deployments with multiple event clients can still miss events in the 1.19 series.

### Event indexes and consistent reads

*Source batches: 1.20, 1.20-changelog.*

Enterprise event notifications include `vault_index` metadata that consumers can use to avoid stale reads from secondary nodes after receiving an event. An event includes the index when its metadata contains `modified=true`; consumers should account for events without it.

### Replicated event notifications

*Source batches: 1.21-changelog.*

Enterprise 1.21.5 forwards event notifications from primary clusters to secondaries.

### Lease event subscriptions

*Source batches: 2.0-changelog.*

Enterprise event subscriptions can include lease events.

### Bounded event notification queues

*Source batches: 2.0.4.*

Set `VAULT_EVENT_NOTIFICATIONS_BOUNDED_QUEUE_SIZE` in the server environment to buffer up to that many events per subscriber. It defaults to `0` for unbuffered delivery, accepts positive sizes up to `1000`, and can cause subscribers to miss events if their queue fills.

## HTTP and client telemetry

### HTTP response status telemetry

*Source batches: 1.20, 1.20-changelog.*

The Enterprise `vault.core.response_status_code` metric tracks cumulative response counts by HTTP status code and has `code` and `type` labels.

### Cluster-wide client telemetry

*Source batches: 1.20.*

The Enterprise `vault.client.billing_period.activity` metric reports the total number of distinct clients cluster-wide for the billing period. It updates every ten minutes.

## Licensing, billing, and utilization reports

### License utilization data

*Source batches: 1.19.*

Enterprise license utilization responses include anonymized cluster data starting in 1.19.0.

### Production and development cluster designation

*Source batches: 1.20, 1.20-changelog.*

Enterprise license reporting supports designating individual clusters as production or non-production. In 1.20.0, reloading a secondary cluster could overwrite its development-cluster setting. The issue is fixed in 1.20.1.

Set `development_cluster = true` in Enterprise server HCL to identify a development cluster in utilization reports. The setting defaults to `false`.

### Passport Advantage Online licenses

*Source batches: 2.0, 2.0-changelog.*

Vault Enterprise accepts Passport Advantage Online license keys.

To use a Passport Advantage Online license key, add the `license_entitlement` stanza to the Vault server configuration.

### Client usage billing period and partial-month counts

*Source batches: 1.20.*

The Enterprise client usage dashboard uses the billing period from Vault's configuration. Partial-month client counts exclude estimates.

### Activity API query dates

*Source batches: 1.20-changelog.*

Enterprise aligns `start_time` and `end_time` on `sys/internal/counters/activity` to the corresponding billing period and can return actual current-month new-client counts. The activity API caps `end_time` at the end of the last completed month for queries without current-month data.

### Activity API mount attribution

*Source batches: 1.20-changelog.*

The mount attribution in `sys/internal/counters/activity` includes `mount_type`. Enterprise 1.20.5 corrects this field for queries from non-root namespaces.

### Default report months deprecated

*Source batches: change-tracker.*

Vault 1.17.9 deprecates the default reporting period for `sys/internal/counters`. Specify the reporting dates explicitly when querying activity.

### Removed token counter

*Source batches: 1.20-changelog.*

Calls to `/sys/internal/counters/tokens` return HTTP 403 with `unsupported path` in 1.20.0.

### Client activity export timestamps

*Source batches: 1.21-changelog.*

Update activity export consumers to read `token_creation_time` in place of `timestamp`. The export also reports when the client was first used within the requested period, which can differ from token creation time.

### Activity export end time

*Source batches: 2.0.4.*

The activity export API normalizes `end_time` to the end of the specified month.

### Cumulative namespace client counts

*Source batches: 1.21, 1.21-changelog.*

Query `sys/internal/counters/activity/cumulative` for Enterprise client usage counts for a namespace and all its descendants.

```sh
vault read sys/internal/counters/activity/cumulative
```

### Individual clients in the client count dashboard

*Source batches: 1.21.*

Open the client count dashboard's **Client list** tab to see the individual clients behind a client count aggregate.

### Cluster feature utilization reporting

*Source batches: 1.20, 1.21-changelog.*

Use the Enterprise `/sys/utilization-report` API to identify which Vault features a cluster uses. `sys/utilization-report` supports filtering by namespace and returns more granular Secret Sync data.

### License utilization history

*Source batches: 2.0.*

In 2.0.1, `/sys/billing/overview` retains 37 months of usage data and accepts `start_month` and `end_month` query parameters. The Vault GUI adds a dashboard for this data.

### Billing overview API response

*Source batches: 2.0-changelog.*

Use `client.Sys().BillingOverview()` to query `sys/billing/overview` from Go. In 2.0.1, that endpoint also works in the admin namespace and rounds `float64` values to four decimal places, and `sys/internal/billing/overview` returns every metric type, including those with a zero value.

### Billing data retention configuration

*Source batches: 2.0-changelog.*

In 2.0.3, use `sys/billing/config` to set the billing data retention period. It accepts a minimum of 13 months and a maximum of six years.

### License utilization report schema

*Source batches: 2.0-changelog.*

Enterprise bundles generated by `vault operator utilization` replace `snapshots` with `snapshot_records` and put the human-readable data in each record’s `decoded_snapshot` field. Utilization reports also include `issuer`, `edition`, `add_ons`, `license_start_time`, `license_expiration_time`, and `license_termination_time`.

### License termination telemetry

*Source batches: 2.0-changelog.*

Enterprise exposes the license termination time as `vault.core.license.termination_time_epoch`.

### License utilization metrics

*Source batches: 2.0.*

Vault 2.0.1 adds the `.current_month_estimate` and `.previous_month_complete` series for each of these measurements.

- `gcp_kms_operation_count` counts GCP KMS data protection calls.
- `normalized_oidc_tokens_issued` measures duration-adjusted OIDC token issuance.
- `normalized_spiffe_jwt_token_units` measures duration-adjusted SPIFFE JWT issuance.
- `os_local_static_max_role_count` tracks the high watermark of managed local account static roles.
- `normalized_external_ca_cert_units` measures duration-adjusted external CA certificate issuance.

### Product usage metrics

*Source batches: 2.0.*

Vault 2.0.1 adds counts across all namespaces for OS local account static roles, agent registrations, and OAuth resource server configurations.

- OS local account static roles use `secret.engine.os.local.account.static.role.count`.
- Agent registrations use `vault.agentregistry.agent.registrations.count`, `vault.agentregistry.agent.registrations.with_rar_off.count`, and `vault.agentregistry.agent.registrations.with_rar_on.count`.
- OAuth resource server configurations use `vault.oauth.resource.server.config.count`, `vault.oauth.resource.server.config.with_rar_off.count`, and `vault.oauth.resource.server.config.with_rar_on.count`.

### LDAP library set license utilization

*Source batches: release-notes.*

Vault 2.0.4 tracks monthly high watermarks for service account library sets managed by LDAP and OpenLDAP. The `ldap_library_max_set_count` and `openldap_library_max_set_count` metrics each have `.current_month_estimate` and `.previous_month_complete` series.

### LDAP library set product usage

*Source batches: release-notes.*

Vault 2.0.4 reports service account library set counts across all namespaces as `vault.secret.engine.ldap.library.set.count` and `vault.secret.engine.openldap.library.set.count`.

### Client count after billing cycle rollover

*Source batches: 2026-11-hashicorp-vault-release-notes.*

During the first month after the Enterprise billing start date automatically advances, the `previous_month_complete` census gauge reports the final client count from the previous billing cycle.

## GUI navigation and workflows

### Default and backup GUI login methods

*Source batches: 1.20.*

Enterprise administrators can configure a default login method and backup methods for the Vault GUI.

### GUI namespace navigation

*Source batches: 1.20.*

The Enterprise namespace picker supports searching, filtering, and switching namespaces without reauthenticating.

### TOTP in the GUI

*Source batches: 1.20.*

Users with access to the TOTP secrets engine can view or add accounts in the GUI, reveal codes that are hidden by default, and see when each code expires.

### Login links selecting auth mounts and roles

*Source batches: 1.20-changelog, 1.21-changelog.*

`/vault/auth?with=team-oidc` opens a simplified login form for the mount at `team-oidc`. Selecting another method in the login form leaves the query parameter as it was.

Add `role` to the Vault login URL to prefill the role on the OIDC or SAML sign-in form, for example `/vault/auth?with=team-oidc&role=engineering`.

### Guided namespace creation

*Source batches: 2.0.*

Create Enterprise namespaces through the GUI's guided onboarding workflow and continue managing them in the GUI, CLI, or Terraform.

### Secrets engine GUI routes

*Source batches: 2.0-changelog.*

Update bookmarks to use `/secrets-engines` in place of `/secrets`. Disable secrets engines individually.

### Secrets Engines page size

*Source batches: important-changes.*

In the 2.0.0 GUI, return to page 1 of **Secrets Engines** before increasing **Items per page** to avoid an empty or incomplete table. If results are already missing, refresh and retry from page 1.

### KV v2 YAML view

*Source batches: 2.0.4.*

The KV v2 secret details page includes a read-only YAML view alongside its UI and JSON views.

### Database roles in the GUI

*Source batches: 2026-11-hashicorp-vault-release-notes.*

The database overview lists both dynamic and static roles and supports credential generation. Users with permissions only for static roles can now see the **Roles** tab.
