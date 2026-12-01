# Identity, Access Control, and Enterprise Operations

## Cloud Migration

### Cloud Migration default and permissions

(11.5.0)

The Cloud Migration feature toggle is enabled by default. A dedicated RBAC role is available for the migration assistant.

### Cloud Migration resource selection

(12.0.0)

Select which resource types to migrate and sort or filter snapshot results to find errors. The `onPremToCloudMigrations` toggle reached general availability.

### Cloud Migration notification policy dependencies

(12.1.0)

Migrating notification policies also includes the mute timings those policies depend on.

### Cloud Migration configuration

(12.4.0)

The Cloud Migration feature toggle was removed. Use the server configuration setting to disable Cloud Migration.

## Authentication and sessions

### Login lockout threshold

(11.5.0)

Administrators can configure how many failed login attempts trigger a user lockout.

### OAuth client authentication and refresh failures

(11.5.0)

OAuth token exchange supports `client_secret_jwt` client authentication. Token refresh returns an error when it exhausts its retries.

### SAML entity ID and single logout

(11.5.0)

Enterprise SAML supports a configurable `EntityID`. Single logout uses `NameID` and `SessionIndex` to identify the session.

### API key migration at startup

(11.6.0)

Upgrading triggers automatic migration of existing API keys to service accounts at server startup.

### Login attempts by IP address

(11.6.0)

Login-attempt validation also checks the source IP address.

### TLS verification for JWT authentication

(11.6.0)

JWT authentication supports the `TlsSkipVerify` parameter to skip TLS certificate verification.

### SAML settings default

(11.6.0)

The `ssoSettingsSAML` feature is generally available and enabled by default.

### JWT organization roles

(12.0.0)

JWT authentication supports organization role mapping from token claims.

### API key removal

(12.1.0)

The API key endpoints and API key authentication have been removed. Use service account tokens for API clients.

### SSO defaults

(12.1.0)

Improved session handling is enabled by default for OAuth and SAML, and the `ssoSettingsLDAP` feature toggle defaults to enabled.

### OAuth user info extraction

(12.1.0)

OAuth can extract user information from the access token as a third source.

### Azure workload identity

(12.1.0)

Authentication supports Azure/Entra workload identity.

### Avatar access

(12.1.0)

Starting in 12.1.6, avatar requests require sign-in.

### Username-based login protection

(12.2.0)

A server setting can disable the username-based login attempt check independently of the IP-based check.

### JWT authentication settings

(12.2.0)

When JWT authentication fetches a remote JWK set, `tls_client_ca` can supply a CA certificate file and `jwk_set_bearer_token_file` can supply a bearer token from disk.

```ini
[auth.jwt]
jwk_set_url = https://identity.example.com/keys
tls_client_ca = /etc/grafana/jwks-ca.pem
jwk_set_bearer_token_file = /etc/grafana/jwks-token
```

### OAuth token validation

(12.4.0)

OAuth login supports validating ID token signatures. With `use_refresh_token` enabled, administrators can also require the provider to return a refresh token.

### SSO settings API

(12.4.0)

Use `PATCH` to update SSO settings through the API.

### Sign-in changes

(13.0.0)

Passwordless sign-in through emailed magic links has been removed. SSO sign-ins now remember the user's last organization.

### JWT verification keys

(13.1.0)

JWT authentication accepts an inline public key for token verification.

## Roles and authorization

### Snapshot permissions

(11.5.0)

RBAC adds roles for creating and deleting dashboard snapshots.

### Enterprise data source query permission

(11.6.0)

Running a data source query now requires the **Query** permission. Grant it explicitly to users or roles that need to run queries.

### Drilldown access

(11.6.0)

Grant the `datasources:explore` RBAC action to roles that need Drilldown access.

### Plugin role permissions

(11.6.0)

A plugin-defined role can grant the `plugins:write` action.

### Annotation authorization

(11.6.0)

Enabling `annotationPermissionUpdate` removes the folder access check from annotation authorization.

### Viewer access

(12.0.0)

Anonymous access uses the **Viewer** organization role. The `viewers_can_edit` setting has been removed.

### Data source label-based access control

(12.0.0)

Label-based access control for data sources is in public preview and supports self-service enablement.

### Library panels and variables

(12.1.0)

Library panel RBAC is always enabled, and the `libraryPanelRBAC` feature toggle has been removed. The option to mark a library element as a library variable has also been removed.

### Data source LBAC team filters

(12.1.0)

In Enterprise, filter the data source label-based access control rules by team.

### Organization role selection

(12.1.0)

The **None** role is unavailable in the role picker when advanced access control is disabled.

### Enterprise plugin app permissions

(12.2.0)

The plugin role seeder no longer grants app access through basic roles. Grant app access explicitly where users need it.

### RBAC action sets

(12.3.0)

RBAC now writes only action sets.

### Service account role display

(12.3.0-update-2)

The service account role display includes hidden roles when you review an account’s access.

### RBAC seed assignments

(12.4.0)

Use `grafana cli admin flush-rbac-seed-assignment` to clear RBAC seed assignment records.

### Custom RBAC role enforcement

(13.0-upgrade)

Deprecated permissions can block role creation, updates, deletion, or assignment through Terraform, the API, or provisioning.

- For a Terraform `grafana_role` with `global = true` and a `datasources:uid:<uid>` scope, recreate it as a non-global role with a new UID. Set `datasource_type` on data source permission resources where possible.
- Remove `fixed:annotations.dashboard:writer`, `fixed:annotations.dashboard:reader`, and `annotations:type:dashboard` from custom role configuration. Use dashboard or folder permissions to control dashboard annotation access.
- Replace `annotations:*` with `annotations:type:organization` for organization annotations and use dashboard or folder permissions for dashboard annotations.

### Live push permissions

(13.0.0)

Publishing to Live is now subject to RBAC checks. Review the permissions of service accounts used to push streams.

### Enterprise access control APIs

(13.0.0)

Role writes increment the version automatically, and supplying a version is deprecated. `GET /access-control/users/{userId}/roles` no longer accepts `IncludeMapped`, and `/access-control/assignments/search` has been removed.

### Data source type in permissions

(13.0.0)

Enterprise role provisioning accepts `datasourceType`. The data source permissions API also accepts a data source type through the `ds_type` query parameter.

### Enterprise global roles

(2026-10-grafana-grafana-release-notes)

13.3.0 rejects creation of global roles in single-organization mode. Scope new roles to the organization.

### Enterprise permission removal

(2026-10-grafana-grafana-release-notes)

The 13.3.0 access-control APIs allow removal of unowned permissions.

## Audit logging and query caching

### Audit logging of data source query bodies

(11.5.0)

Version 11.5.9 adds Enterprise audit settings for recording data source query request and response bodies.

### Memcached configuration

(12.1.0)

Enterprise caching has removed the Memcached `reconnect_interval` setting.

### Enterprise caching with OAuth passthrough

(12.3.0)

Enterprise query caching skips data sources configured with `oauthPassThru=true`.

### Enterprise audit delivery to Loki

(12.4.0-update-2)

Enterprise audit logging lets you configure the retry count and timeout for delivery to Loki.

### Enterprise audit body logging

(13.0.0)

Enterprise audit logs omit data source query request and response bodies by default. Enable body logging explicitly if audit processing depends on those fields.

### Enterprise audit logs

(13.2.0)

User deletion events now record the deleted user's name.

## SCIM provisioning and lifecycle

### SCIM PATCH operations

(12.1.0)

Enterprise SCIM group PATCH can add or remove members and add or update a team's `externalId`. User PATCH ignores unsupported fields.

### Enterprise SCIM PUT operations

(12.1.0-update-2)

A user `PUT` can deactivate the user. A group `PUT` can clear all group members in one request.

### Enterprise SCIM login and lifecycle

(12.2.0)

SCIM can reject sign-ins from users who were not provisioned through SCIM. Updates accept an empty `externalId`, and a SCIM user `DELETE` now removes the account.

### GroupAttributeSync routes

(13.1.0)

The `GroupAttributeSync` routes have been removed. Update any automation that calls them.
