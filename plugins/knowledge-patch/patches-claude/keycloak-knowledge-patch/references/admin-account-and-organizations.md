# Admin, Account, and Organization APIs

Load this reference for the topics below. Release-specific behavior is attributed beside the guidance.

## Client administration and configuration

### Client Admin API v2 and Operator client resources

Attribution: `26.7.0` — Admin API v2 for clients.

Enable `--features=client-admin-api:v2` for experimental declarative management and strict validation of OIDC and SAML clients, including the Operator’s `KeycloakOIDCClient` and `KeycloakSAMLClient` resources. Java and JavaScript clients and a CLI can use the API, and enabling it exposes the OpenAPI specification on the management interface so the CLI can adapt to the server version.

Attribution: `2026-10-keycloak-keycloak-release-notes` — Client Admin API and Operator resource preview.

Enable the Client Admin API v2 preview with `--features=preview` or `--features=client-admin-api:v2`. The Operator's `KeycloakOIDCClient` and `KeycloakSAMLClient` resources are also preview. [Managing clients with the Operator](https://www.keycloak.org/operator/managing-clients)

### Client filters, collection matching, and response projection

Attribution: `admin-and-account-rest-apis` — Admin API v2 client filters.

On `GET /admin/api/{realmName}/clients/v2`, `q` takes a subset of SCIM filter syntax with case-sensitive string comparisons, `eq`, `ne`, `co`, `sw`, `ew`, `pr`, and logical grouping with `and`, `or`, `not`, and parentheses, with double quotes around strings and bare booleans and `null`. Invalid syntax, unregistered fields, and unsupported operators such as `gt`, `ge`, `lt`, and `le` return HTTP 400 with a JSON `error` message.

```http
GET /admin/api/acme/clients/v2?q=auth.method%20eq%20%22client-secret%22%20and%20enabled%20eq%20true
```

Attribution: `admin-and-account-rest-apis` — Matching collections and protocol-specific fields.

On collection fields such as `roles`, `redirectUris`, and `loginFlows`, `eq`, `co`, `sw`, and `ew` match if any element qualifies, while `ne` matches if no element equals the value. Protocol-specific fields resolve to `null` for clients of the other protocol and can match `eq null` or a negated presence test such as `not (signDocuments pr)`.

```http
GET /admin/api/acme/clients/v2?q=roles%20eq%20%22admin%22%20and%20roles%20eq%20%22user%22
```

Attribution: `admin-and-account-rest-apis` — Client response projection.

On the same endpoint, pass a comma-separated `fields` list to limit the response. The filter evaluates the full client representation before projection, so the example can filter on `enabled` and return only `clientId` and `displayName`.

```http
GET /admin/api/acme/clients/v2?q=enabled%20eq%20true&fields=clientId,displayName
```

### 26.7.4 derived client attributes

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.4 derived client attributes.

Treat `realm_client` as derived client metadata. In 26.7.4, saving a client through the Admin API leaves this computed attribute out of persistent storage. [Client attribute fix](https://github.com/keycloak/keycloak/issues/52173)

### Client labels and consent-screen text

Attribution: `identity-model` — Localizing client labels.

Use a message reference such as `${myapp}` in the OIDC client's **Name** or **Description** to localize the label in the server UI.

Attribution: `identity-model` — Client item on the consent screen.

Enable **Display client on screen** to add an item for the client itself alongside the configured scopes on the consent page. With **Consent required** also enabled, set **Client consent screen text** to customize that item.

## Administrative authorization and visibility

### 26.8.2 Admin API token audience

Attribution: `2026-11-keycloak-keycloak-release-notes` — 26.8.2 Admin API token audience.

The Admin API now checks the audience of the access token. [Admin API audience check](https://github.com/keycloak/keycloak/issues/54713)

### Full server information permissions in 26.7

Attribution: `major-version-migrations` — Full server information permissions in 26.7.

The `view-system` role was removed. Use a trusted user or service account in the `master` realm with `manage-realm` for access to full server information.

### Role, user, and group visibility

Attribution: `26.7.2` — Fine-grained permissions on role group listings.

The Admin REST endpoint that lists groups for a role now enforces Fine-Grained Admin Permissions.

Attribution: `26.7.2` — Parent group visibility in hierarchy searches.

With Fine-Grained Admin Permissions V2 enabled, group hierarchy searches now respect visibility restrictions on parent groups.

Attribution: `releases` — 26.7.3 fine-grained role and user visibility.

Under Fine-Grained Admin Permissions V2, the Admin API filters hidden client roles in user and group role mappings and hidden child roles in composite role reads. Listing users assigned to a role applies per-user view permissions.

### 26.8.2 delegated administration checks

Attribution: `2026-11-keycloak-keycloak-release-notes` — 26.8.2 delegated administration checks.

Fine-Grained Admin Permissions V2 checks the roles inside a composite when authorizing role assignment and applies group permission denials when moving groups to the top level. Realm client-session statistics respect client visibility, and updates to the internal `admin-permissions` client are restricted for delegated administrators. [Composite roles](https://github.com/keycloak/keycloak/issues/54710) · [Group moves](https://github.com/keycloak/keycloak/issues/54699) · [Client-session statistics](https://github.com/keycloak/keycloak/issues/50917) · [Internal permissions client](https://github.com/keycloak/keycloak/issues/51630)

### 26.8.1 delegated user administration

Attribution: `2026-10-keycloak-keycloak-release-notes` — 26.8.1 delegated user administration.

Admin credential deletion and user updates now enforce `reset-password` denials. User creation and group membership changes by delegated admins also enforce administrative role assignment restrictions. [Credential deletion](https://github.com/keycloak/keycloak/issues/53057) · [User updates](https://github.com/keycloak/keycloak/issues/53158) · [Role assignment](https://github.com/keycloak/keycloak/issues/53060)

### 26.6 permissions for changing a user's group memberships

Attribution: `releases` — 26.6 permissions for changing a user's group memberships.

In Fine-Grained Admin Permissions, use the Groups scope `manage-membership-of-members` to derive a user's `manage-group-membership` permission from their current groups. Use `manage-membership` for operations on the target group.

### Custom `admin` realm roles

Attribution: `26.7.2` — Custom `admin` realm roles.

Custom realm-level roles named `admin` can be updated again in non-master realms.

## Account REST access and consent

### Account REST feature gates

Attribution: `admin-and-account-rest-apis` — Account REST feature gates.

Disabling `account-api` makes the account resource return HTTP 404 for its `/sessions`, `/credentials`, `/resources`, `/organizations`, `/verifiable-credentials`, `/issued-verifiable-credentials`, `/applications`, and consent routes. The `/resources` route additionally returns 403 when the realm disallows user-managed access, and `/organizations` returns 404 when Organizations is disabled.

### Account profile metadata

Attribution: `admin-and-account-rest-apis` — Account profile metadata.

`GET /realms/{realm}/account` includes user profile metadata by default. Pass `userProfileMetadata=false` to omit it.

```http
GET /realms/acme/account?userProfileMetadata=false
```

### Account application discovery

Attribution: `admin-and-account-rest-apis` — Account application discovery.

`GET /realms/{realm}/account/applications` requires `manage-account` or `view-applications` and combines clients from active sessions, offline sessions, saved consents, and clients configured to always display in the Account Console, excluding bearer-only clients and empty client IDs. The optional `name` filter matches a case-insensitive substring of the configured client name and omits unnamed clients.

```http
GET /realms/acme/account/applications?name=portal
```

### Account group membership

Attribution: `admin-and-account-rest-apis` — Account group membership.

`GET /realms/{realm}/account/groups` returns the caller’s memberships without pagination and accepts either `manage-account` or `view-groups`. The response is brief by default, with `briefRepresentation=false` requesting the full group representation.

```http
GET /realms/acme/account/groups?briefRepresentation=false
```

### Reading, revoking, and updating account consent

Attribution: `admin-and-account-rest-apis` — Reading and revoking account consent.

At `/realms/{realm}/account/applications/{clientId}/consent`, `GET` with `manage-account`, `manage-consent`, or `view-consent` returns 200 with the saved consent or 204 when the client exists without consent. `DELETE` with `manage-account` or `manage-consent` returns 204 for an existing client even without consent, and both methods return 404 for an unknown public `clientId`.

```http
GET /realms/acme/account/applications/my-app/consent?briefRepresentation=false
```

Attribution: `admin-and-account-rest-apis` — Creating or updating account consent.

With `manage-account` or `manage-consent`, `POST` and `PUT` to the same consent endpoint both upsert consent and return 200 with the saved brief representation. Send `grantedScopes` entries by realm client scope ID, or use the internal client ID for the client’s own scope when it requires consent, and expect HTTP 400 for unknown or parameterized scope IDs.

```json
{"grantedScopes":[{"id":"<realm-client-scope-id>"}]}
```

Attribution: `admin-and-account-rest-apis` — Scope entries in account consent responses.

Consent GET returns brief scope entries by default and includes scope descriptions and protocols with `briefRepresentation=false`. Existing parameterized grants produce one entry per granted parameter, so a response can contain repeated scope IDs with parameter-specific display text when configured.

## Organization administration and membership

### Delegated organization administration

Attribution: `26.7.0` — Delegated organization administration.

Use `manage-organizations` for full organization and member administration, `view-organizations` for read access, and `query-organizations` for search and listing. Fine-Grained Admin Permissions can grant view or manage access per organization and filter member queries by user-level permission, with member visibility requiring `view-users` or the corresponding fine-grained user permissions.

Attribution: `releases` — 26.7.3 delegated organization administration permissions.

Creating managed members through organization registration links requires `manage-users`. Binding an identity provider to an organization when creating the provider requires `manage-organizations`.

### Organization group isolation, federation, and roles

Attribution: `releases` — 26.6 organization group isolation and federation.

Each organization can have its own group hierarchy, with names isolated from other groups in the realm. Identity provider mappers can assign federated users to organization groups from external claims, and membership is included in OIDC tokens and SAML assertions when an organization context is requested. [Managing organization groups](https://www.keycloak.org/docs/26.6.0/server_admin/#_managing_groups_)

Attribution: `26.7.0` — Organization group role inheritance.

Realm and client roles assigned to organization groups are inherited by members and appear in `realm_access` and `resource_access`. Enable **Add group role mappings** on the OIDC or SAML **Organization Group Membership** mapper to include the roles per organization in `organization`.

Attribution: `major-version-migrations` — Organization group role fields in 26.7.

Admin REST organization groups now return `realmRoles` and `clientRoles`, using an empty list and map when the group has no assigned mappings. Update deserializers that treated null role fields as an organization-group marker.

### Organization member list representation in 26.7

Attribution: `major-version-migrations` — Organization member list representation in 26.7.

The organization member list now returns brief users by default. Request full users with the following query, or use the single-member endpoint for an individual full representation.

```http
GET /admin/realms/acme/organizations/{org-id}/members?briefRepresentation=false
```

### Invitation filtering and redemption

Attribution: `major-version-migrations` — Organization invitation filters in 26.7.

On the invitations list, `email`, `firstName`, and `lastName` now perform case-insensitive exact matching. Use `search` for case-insensitive substring matching across all three fields.

```http
GET /admin/realms/acme/orgs/{org-id}/invitations?search=ada
```

Attribution: `2026-10-keycloak-keycloak-release-notes` — 26.8.1 organization invitation redemption.

Organization invitation links are single-use. The link in the plain-text email part is usable as sent. [Single-use invitations](https://github.com/keycloak/keycloak/issues/49786) · [Plain-text email fix](https://github.com/keycloak/keycloak/issues/52449)

### 26.7.3 organizations without domains

Attribution: `releases` — 26.7.3 organizations without domains.

Organization creation accepts an organization with no domain. [Organization creation fix](https://github.com/keycloak/keycloak/issues/50825)

### Organization membership with stateless clustering

Attribution: `26.7.2` — Organization membership with stateless clustering.

Adding an organization member now works with `stateless:v1` enabled.

### Shared identity providers across organizations

Attribution: `2026-10-keycloak-keycloak-release-notes` — Shared identity providers across organizations.

An identity provider can be linked to several organizations, with auto-membership and membership type configured per link and the provider and automatic redirect configured per domain. Auto-membership requires the organization to claim the user's email domain, and new links default to Unmanaged membership while existing links migrate as Managed. [Organization setup recipes](https://www.keycloak.org/docs/26.8.0/server_admin/#common-organization-setup-recipes_server_administration_guide)

### Organization group targets and authentication lookups

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 organization group targets in identity provider mappers.

26.7.5 restores lookup of organization group targets in identity provider mappers. [Mapper target fix](https://github.com/keycloak/keycloak/issues/52193)

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 organization lookup during end-user authentication.

In 26.7.5, organization lookups during end-user authentication are independent of Admin Permissions filtering. [Organization lookup fix](https://github.com/keycloak/keycloak/issues/52309)

## Identity provider and realm administration

### Identity provider REST representations in 26

Attribution: `major-version-migrations` — Identity providers in realm responses in 26.

For Admin REST clients that read providers from the realm representation, query `/admin/realms/{realm}/identity-provider/instances` with its filters and pagination.

Attribution: `major-version-migrations` — Identity provider organization and visibility fields in 26.

On `IdentityProviderRepresentation`, use `getOrganizationId` and `setOrganizationId` for organization association and `isHideOnLogin` and `setHideOnLogin` for login visibility. Migrate clients that write the legacy `kc.org` or `hideOnLoginPage` config keys.

### Identity provider aliases in 26.7

Attribution: `major-version-migrations` — Identity provider aliases in 26.7.

Admin REST updates that attempt to change the alias of an existing identity provider now return HTTP 400. Choose the alias when creating the provider.

### 26.7.5 identity provider management in the Admin Console

Attribution: `2026-09-keycloak-keycloak-release-notes` — 26.7.5 identity provider management in the Admin Console.

26.7.5 fixes an Admin Console regression that required client roles in the realm to manage identity providers. [Admin Console permissions fix](https://github.com/keycloak/keycloak/issues/52487)

### Service account lookup in 26.7

Attribution: `major-version-migrations` — Service account lookup in 26.7.

Admin REST user-by-ID queries now exclude service accounts. Use the associated client's dedicated service-account endpoint.

### Realm display names in 26.7

Attribution: `major-version-migrations` — Realm display names in 26.7.

Admin Console realm search includes display names. The database migration truncates realm `displayName` values longer than 255 characters.

### Escaped group paths in 25

Attribution: `major-version-migrations` — Escaped group paths in 25.

Enable slash escaping to represent a child named `group/slash` under `top` as `/top/group~/slash`.

```bash
bin/kc.sh start --spi-group-jpa-escape-slashes-in-group-path=true
```

## SCIM provisioning

### SCIM configuration, capabilities, and support status

Attribution: `26.7.0` — SCIM provisioning.

Enable the SCIM preview in the default profile with `--features=scim-api`. The realm API supports user and group CRUD and `PATCH`, filtering, pagination, schema discovery, and extensions such as Enterprise User.

Attribution: `2026-10-keycloak-keycloak-release-notes` — Supported SCIM provisioning.

SCIM is now supported and handles multivalued user attributes. Reads and writes enforce User Profile permissions, and search filters respect Fine-Grained Admin Permissions. [Managing users and groups through SCIM](https://www.keycloak.org/docs/26.8.0/server_admin/#_managing_scim)

### SCIM formatted name

Attribution: `26.7.2` — SCIM formatted name.

Use `name.formatted` for the formatted name in SCIM user representations. Update clients that relied on Keycloak’s earlier `name.formated` spelling.

```json
{"name": {"formatted": "Ada Lovelace"}}
```

## Administrative workflows

### Resource lifecycle workflows and invitations

Attribution: `releases` — 26.6 administrative workflows.

Workflows are supported. Define them in YAML to automate the lifecycle of realm resources such as users and clients using events, conditions, and schedules. [Managing workflows](https://www.keycloak.org/docs/26.6.0/server_admin/#_managing_workflows)

Attribution: `2026-10-keycloak-keycloak-release-notes` — Invitations from workflows.

Use the `invite-user` workflow step to send an action-token email on user creation. It defaults to password update and email verification, and supports custom required actions plus a client and redirect URI for the completion flow. [Workflow steps](https://www.keycloak.org/docs/26.8.0/server_admin/#_workflow_steps_)
