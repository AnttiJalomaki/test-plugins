# Audit, Events, Reporting, and Telemetry

## Audit devices, headers, and sensitive fields

### File audit permissions and unseal

Source batches: `1.19`, `upgrade-safety`, `1.19-changelog`, `1.20-changelog`.

Starting in 1.19.7, file audit devices reject executable permission bits. Use a file mode such as `0600`.

Vault 1.16.23 and 1.18.12 also reject executable permission bits on file audit devices. Check file audit modes before upgrading to those patches.

In 1.19.16, unseal warns about executable bits on an existing audit file and clears them so unseal can proceed.

In 1.20.1, Vault refuses to unseal if its only configured file audit device has executable permissions. Enterprise 1.20.10 warns and clears those bits on existing audit files so unseal can proceed.

### Token values in audit logs

Source batches: `change-tracker`.

Affected releases can record client tokens and token accessors in plaintext in audit logs. The fixes are 1.16.9 and 1.17.5, and logs from affected releases can still contain those values.

### Default audit headers

Source batches: `change-tracker`.

Starting in 1.17.0, the audit request-header configuration includes defaults that cannot be removed.

### User-Agent in audit records

Source batches: `1.19-changelog`.

Requests with a User-Agent header have its raw value recorded in audit logs by default. Enable HMAC for the header if its contents should be masked.

```sh
vault write sys/config/auditing/request-headers/user-agent hmac=true
```

### Supplemental audit data

Source batches: `2.0-changelog`.

Response-type audit entries can include `supplemental_audit_data` in the request and response objects, including OCSP response fields such as `ocsp_status` and `serial_number`. Values are HMACed by default, and the corresponding `audit-non-hmac-request-keys` and `audit-non-hmac-response-keys` settings also apply to these supplemental fields.

### Oversized syslog audit payloads

Source batches: `2026-11-hashicorp-vault-release-notes`.

The syslog audit device splits payloads that exceed the Unix datagram size limit and retries sends when the socket buffer is temporarily full.

## Event delivery and rotation evidence

### Event delivery and subscriptions

Source batches: `1.19`.

Enterprise sends events to subscribers connected to any node within the cluster, and secret-deletion subscriptions support non-root tokens. Deployments with multiple event clients can still miss events in the 1.19 series.

### Consistent reads and event indexes

Source batches: `1.20`, `1.20-changelog`.

**1.20:** Enterprise event notifications include `vault_index` metadata that consumers can use to avoid stale reads from secondary nodes after receiving an event.

**1.20-changelog:** An event includes `vault_index` when its metadata contains `modified=true`. Consumers should account for events without the index.

### Replicated event notifications

Source batches: `1.21-changelog`.

Enterprise 1.21.5 forwards event notifications from primary clusters to secondaries.

### Lease event subscriptions

Source batches: `2.0-changelog`.

Enterprise event subscriptions can include lease events.

### Bounded event notification queues

Source batches: `2.0.4`.

Set `VAULT_EVENT_NOTIFICATIONS_BOUNDED_QUEUE_SIZE` in the server environment to buffer up to that many events per subscriber. It defaults to `0` for unbuffered delivery, accepts positive sizes up to `1000`, and can cause subscribers to miss events if their queue fills.

### Credential rotation evidence in server logs

Source batches: `1.21`.

Review Vault server logs for successful and failed automated root rotations and for static-role rotations in the database and LDAP secrets engines.

### LDAP rotation events

Source batches: `1.21`.

The LDAP secrets engine emits events when rotations succeed or fail. Subscribe to those events to monitor rotation outcomes.

## Operational telemetry and reports

### HTTP response status telemetry

Source batches: `1.20`, `1.20-changelog`.

The Enterprise `vault.core.response_status_code` metric tracks cumulative response counts by HTTP status code and has `code` and `type` labels.

### Secret Sync operation counters

Source batches: `1.20-changelog`.

Enterprise 1.20.8 exposes sync and unsync counters in the destinations list API and tracks outcomes by destination type. Reconciliation telemetry also tracks corrections, retries, and outcomes.

### Vault state scan

Source batches: `1.21-changelog`.

In 1.21.1, the `sys/reporting/scan` endpoint requires `sudo` and writes files describing Vault state to the server directory set by `reporting_scan_directory`, for example `reporting_scan_directory = "/var/lib/vault/reports"`.

### Namespace IDs in mount diagnostics

Source batches: `2026-11-hashicorp-vault-release-notes`.

Mount setup failure logs now include the namespace ID.

### Feature utilization report

Source batches: `1.20`, `1.21-changelog`.

Use the Enterprise `/sys/utilization-report` API to identify which Vault features a cluster uses. `sys/utilization-report` supports filtering by namespace and returns more granular Secret Sync data.

## Client activity and counts

### Removed token counter

Source batches: `1.20-changelog`.

Calls to `/sys/internal/counters/tokens` return HTTP 403 with `unsupported path` in 1.20.0.

### Default report months deprecated

Source batches: `change-tracker`.

Vault 1.17.9 deprecates the default reporting period for `sys/internal/counters`. Specify the reporting dates explicitly when querying activity.

### Activity API query dates

Source batches: `1.20-changelog`.

Enterprise aligns `start_time` and `end_time` on `sys/internal/counters/activity` to the corresponding billing period and can return actual current-month new-client counts. The activity API caps `end_time` at the end of the last completed month for queries without current-month data.

### Activity API mount attribution

Source batches: `1.20-changelog`.

The mount attribution in `sys/internal/counters/activity` includes `mount_type`. Enterprise 1.20.5 corrects this field for queries from non-root namespaces.

### Client activity export timestamps

Source batches: `1.21-changelog`.

Update activity export consumers to read `token_creation_time` in place of `timestamp`. The export also reports when the client was first used within the requested period, which can differ from token creation time.

### Activity export end time

Source batches: `2.0.4`.

The activity export API normalizes `end_time` to the end of the specified month.

### Cumulative namespace client counts

Source batches: `1.21`, `1.21-changelog`.

Query `sys/internal/counters/activity/cumulative` for Enterprise client usage counts for a namespace and all its descendants.

```sh
vault read sys/internal/counters/activity/cumulative
```

### Cluster-wide client telemetry

Source batches: `1.20`.

The Enterprise `vault.client.billing_period.activity` metric reports the total number of distinct clients cluster-wide for the billing period. It updates every ten minutes.

### Client count after billing cycle rollover

Source batches: `2026-11-hashicorp-vault-release-notes`.

During the first month after the Enterprise billing start date automatically advances, the `previous_month_complete` census gauge reports the final client count from the previous billing cycle.

## Licensing, billing, and product usage

### Passport Advantage Online licenses

Source batches: `2.0`, `2.0-changelog`.

Vault Enterprise accepts Passport Advantage Online license keys. To use one, add the `license_entitlement` stanza to the Vault server configuration.

### License utilization data

Source batches: `1.19`.

Enterprise license utilization responses include anonymized cluster data starting in 1.19.0.

### Production and development cluster designation

Source batches: `1.20`, `1.20-changelog`.

Enterprise license reporting supports designating individual clusters as production or non-production. In 1.20.0, reloading a secondary cluster could overwrite its development-cluster setting. The issue is fixed in 1.20.1.

**1.20-changelog:** Set `development_cluster = true` in Enterprise server HCL to identify a development cluster in utilization reports. The setting defaults to `false`.

### Client usage billing period and partial-month counts

Source batches: `1.20`.

The Enterprise client usage dashboard uses the billing period from Vault's configuration. Partial-month client counts exclude estimates.

### License utilization history

Source batches: `2.0`.

In 2.0.1, `/sys/billing/overview` retains 37 months of usage data and accepts `start_month` and `end_month` query parameters. The Vault GUI adds a dashboard for this data.

### Billing overview API response

Source batches: `2.0-changelog`.

Use `client.Sys().BillingOverview()` to query `sys/billing/overview` from Go. In 2.0.1, that endpoint also works in the admin namespace and rounds `float64` values to four decimal places, and `sys/internal/billing/overview` returns every metric type, including those with a zero value.

### Billing data retention configuration

Source batches: `2.0-changelog`.

In 2.0.3, use `sys/billing/config` to set the billing data retention period. It accepts a minimum of 13 months and a maximum of six years.

### License utilization report schema

Source batches: `2.0-changelog`.

Enterprise bundles generated by `vault operator utilization` replace `snapshots` with `snapshot_records` and put the human-readable data in each record’s `decoded_snapshot` field. Utilization reports also include `issuer`, `edition`, `add_ons`, `license_start_time`, `license_expiration_time`, and `license_termination_time`.

### License termination telemetry

Source batches: `2.0-changelog`.

Enterprise exposes the license termination time as `vault.core.license.termination_time_epoch`.

### License utilization metrics

Source batches: `2.0`.

Vault 2.0.1 adds the `.current_month_estimate` and `.previous_month_complete` series for each of these measurements.

- `gcp_kms_operation_count` counts GCP KMS data protection calls.
- `normalized_oidc_tokens_issued` measures duration-adjusted OIDC token issuance.
- `normalized_spiffe_jwt_token_units` measures duration-adjusted SPIFFE JWT issuance.
- `os_local_static_max_role_count` tracks the high watermark of managed local account static roles.
- `normalized_external_ca_cert_units` measures duration-adjusted external CA certificate issuance.

### Product usage metrics

Source batches: `2.0`.

Vault 2.0.1 adds counts across all namespaces for OS local account static roles, agent registrations, and OAuth resource server configurations.

- OS local account static roles use `secret.engine.os.local.account.static.role.count`.
- Agent registrations use `vault.agentregistry.agent.registrations.count`, `vault.agentregistry.agent.registrations.with_rar_off.count`, and `vault.agentregistry.agent.registrations.with_rar_on.count`.
- OAuth resource server configurations use `vault.oauth.resource.server.config.count`, `vault.oauth.resource.server.config.with_rar_off.count`, and `vault.oauth.resource.server.config.with_rar_on.count`.

### LDAP library set license utilization

Source batches: `release-notes`.

Vault 2.0.4 tracks monthly high watermarks for service account library sets managed by LDAP and OpenLDAP. The `ldap_library_max_set_count` and `openldap_library_max_set_count` metrics each have `.current_month_estimate` and `.previous_month_complete` series.

### LDAP library set product usage

Source batches: `release-notes`.

Vault 2.0.4 reports service account library set counts across all namespaces as `vault.secret.engine.ldap.library.set.count` and `vault.secret.engine.openldap.library.set.count`.

### Monthly PKI certificate issuance

Source batches: `1.21`, `1.21-changelog`.

The PKI issuance counter tracks the total number of certificates issued across the cluster each month. Use `vault read sys/billing/certificates` to retrieve Enterprise PKI issuance counts.
