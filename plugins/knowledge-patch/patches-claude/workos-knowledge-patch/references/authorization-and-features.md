# Authorization, Roles, Groups, and Feature Flags

## Authorization migrations and resource models

### Legacy FGA removal

v8.4.0 adds Authorization resources and deprecates FGA. Migrate legacy FGA integrations before upgrading to v9, which removes the package. [v9 migration guide](https://github.com/workos/workos-node/blob/main/docs/V9_MIGRATION_GUIDE.md)

### Authorization resource search

Remove `search` from calls to Authorization's `listResources()` when upgrading to v10.

### Authorization list pagination

v9 standardizes pagination across Authorization list endpoints. Review existing list calls when upgrading. [v9 migration guide](https://github.com/workos/workos-node/blob/main/docs/V9_MIGRATION_GUIDE.md)

### Authorization resource creation type

Use `CreateAuthorizationResourceOptions` for Authorization resource creation options in v8.10.0.

### Resource-scoped authorization models

From v8.7.0, permissions, environment roles, and organization roles expose `resourceTypeSlug`. From v8.13.0, `createOrganizationRole()` supports the `resource_type_slug` request field for creating a resource-scoped custom role. [Role creation change](https://github.com/workos/workos-node/issues/1549)

### Legacy FGA schema development

Legacy FGA supports schema-based policies and the `jwt_claim` helper to read a claim from the access token used in a check. Use its development Docker image for local or test environments and the CLI's FGA test command to validate schema changes.

## Groups, role assignments, and events

### Groups API and timestamps

v9.0.0 adds Groups endpoints and group event types. From v10.0.0, treat `Group.createdAt` and `Group.updatedAt` as `Date` objects when formatting or comparing timestamps.

### Group role assignments (10.10.0)

The Authorization API exposes group role assignment endpoints. Role assignments include `source`, which identifies grants that come from groups.

### Resource role assignment filters

SDK v9.2.0 adds resource role assignment methods. v9.3.0 adds resource and `role_slug` filters to role assignment listing. [Filter change](https://github.com/workos/workos-node/issues/1585)

### Multiple roles and identity-provider mapping

Assign multiple roles to an AuthKit organization membership. Identity-provider assignment supports multiple roles through SSO and Directory Sync, and IT admins can map identity-provider groups to roles during SSO setup in the Admin Portal.

### Resource type on role events (10.10.0)

Deserialized `RoleEvent` values expose `resourceTypeSlug`.

### Organization role and permission events

v8.3.0 adds organization role and permission events. From v8.5.0, use dedicated deserialized organization role event types.

## Organization memberships

### Directory-managed organization memberships

From v8.9.0, read `OrganizationMembership.directoryManaged` to identify memberships managed by Directory Sync.

### Nested organization membership user

Starting in v12.0.0, `OrganizationMembership` exposes a nested `user` field. [Release change](https://github.com/workos/workos-node/issues/1732) [^sdk-oct]

### Optional organization name on memberships

From v12.3.0, `OrganizationMembership.organizationName` can be `undefined`. Use a fallback such as `membership.organizationName ?? fallbackName` where a string is required. [Release change](https://github.com/workos/workos-node/issues/1757) [^sdk-nov]

## User and organization API keys

### User API keys (10.10.0)

The SDK adds methods for user API keys. `ApiKey.owner` now includes the user owner variant and `organizationId`.

### Organization API key management

Manage organization API keys programmatically through the API.

### Organization API key expiration

From v12.3.0, pass `expiresAt` to `createOrganizationApiKey()` to set an expiration when creating the key. [Release change](https://github.com/workos/workos-node/issues/1761) [^sdk-nov]

### API key revocation event

Starting with v8.3.1, match `api_key.revoked` in handlers that previously matched `api_key.deleted`.

## Feature flag evaluation and management

### Local feature flag evaluation

Use the feature flags runtime client for local evaluation starting in v8.11.0. Upgrade to v10.11.0 or later to evaluate custom targets in that client.

### Feature flag management and targeting

Manage flags through the Feature Flag Management API and fetch flags for an organization through the API. Target flags at individual users as well as organizations.

### Ordered feature flag targeting

In v12.0.0, the feature flag client evaluates targeting rules in order. Review the configured order when targets overlap. [Release change](https://github.com/workos/workos-node/issues/1717) [^sdk-oct]

### Feature flag rule and target contracts

When upgrading to v12.3.0, check feature flag rule and target management calls against the updated SDK contracts, which now follow the API definitions. [Release change](https://github.com/workos/workos-node/issues/1719) [^sdk-nov]

### Feature flag polling after errors

Starting in v12.0.0, the feature flag client continues polling after an error even if it has no error listener. [Release change](https://github.com/workos/workos-node/issues/1728) [^sdk-oct]

### Feature flag polling timeouts

Starting in v12.3.0, the feature flag client reports polling timeouts and cancels abandoned requests. [Release change](https://github.com/workos/workos-node/issues/1754) [^sdk-nov]

### Feature flag events

From v8.7.0, the SDK deserializes feature flag events.

### Feature flag notifications

Use the Slack app to receive notifications about flag updates in a workspace.

[^sdk-oct]: Source batch `2026-10-workos-workos-node-release-notes`.

[^sdk-nov]: Source batch `2026-11-workos-workos-node-release-notes`.
