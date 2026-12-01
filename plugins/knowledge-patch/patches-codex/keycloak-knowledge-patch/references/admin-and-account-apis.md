# Admin and Account APIs

## Client Admin API and query semantics

### Client Admin API v2 and Operator client resources (26.7.0; 2026-10-keycloak-keycloak-release-notes)

In 26.7.0, `--features=client-admin-api:v2` enables experimental declarative management and strict validation of OIDC and SAML clients, including the Operator’s `KeycloakOIDCClient` and `KeycloakSAMLClient` resources. Java and JavaScript clients and a CLI can use the API, and enabling it exposes the OpenAPI specification on the management interface so the CLI can adapt to the server version.

The October release notes move Client Admin API v2 and both Operator resources to preview. Enable the API with `--features=preview` or `--features=client-admin-api:v2`. [Managing clients with the Operator](https://www.keycloak.org/operator/managing-clients)

### Admin API v2 client filters

On `GET /admin/api/{realmName}/clients/v2`, `q` takes a subset of SCIM filter syntax with case-sensitive string comparisons, `eq`, `ne`, `co`, `sw`, `ew`, `pr`, and logical grouping with `and`, `or`, `not`, and parentheses, with double quotes around strings and bare booleans and `null`. Invalid syntax, unregistered fields, and unsupported operators such as `gt`, `ge`, `lt`, and `le` return HTTP 400 with a JSON `error` message.

```http
GET /admin/api/acme/clients/v2?q=auth.method%20eq%20%22client-secret%22%20and%20enabled%20eq%20true
```

### Matching collections and protocol-specific fields

On collection fields such as `roles`, `redirectUris`, and `loginFlows`, `eq`, `co`, `sw`, and `ew` match if any element qualifies, while `ne` matches if no element equals the value. Protocol-specific fields resolve to `null` for clients of the other protocol and can match `eq null` or a negated presence test such as `not (signDocuments pr)`.

```http
GET /admin/api/acme/clients/v2?q=roles%20eq%20%22admin%22%20and%20roles%20eq%20%22user%22
```

### Client response projection

On the same endpoint, pass a comma-separated `fields` list to limit the response. The filter evaluates the full client representation before projection, so the example can filter on `enabled` and return only `clientId` and `displayName`.

```http
GET /admin/api/acme/clients/v2?q=enabled%20eq%20true&fields=clientId,displayName
```

### 26.7.4 derived client attributes (2026-09-keycloak-keycloak-release-notes)

Treat `realm_client` as derived client metadata. In 26.7.4, saving a client through the Admin API leaves this computed attribute out of persistent storage. [Client attribute fix](https://github.com/keycloak/keycloak/issues/52173)

## Account resources, applications, and consent

### Account REST feature gates

Disabling `account-api` makes the account resource return HTTP 404 for its `/sessions`, `/credentials`, `/resources`, `/organizations`, `/verifiable-credentials`, `/issued-verifiable-credentials`, `/applications`, and consent routes. The `/resources` route additionally returns 403 when the realm disallows user-managed access, and `/organizations` returns 404 when Organizations is disabled.

### Account profile metadata

`GET /realms/{realm}/account` includes user profile metadata by default. Pass `userProfileMetadata=false` to omit it.

```http
GET /realms/acme/account?userProfileMetadata=false
```

### Account application discovery

`GET /realms/{realm}/account/applications` requires `manage-account` or `view-applications` and combines clients from active sessions, offline sessions, saved consents, and clients configured to always display in the Account Console, excluding bearer-only clients and empty client IDs. The optional `name` filter matches a case-insensitive substring of the configured client name and omits unnamed clients.

```http
GET /realms/acme/account/applications?name=portal
```

### Account group membership

`GET /realms/{realm}/account/groups` returns the caller’s memberships without pagination and accepts either `manage-account` or `view-groups`. The response is brief by default, with `briefRepresentation=false` requesting the full group representation.

```http
GET /realms/acme/account/groups?briefRepresentation=false
```

### Reading and revoking account consent

At `/realms/{realm}/account/applications/{clientId}/consent`, `GET` with `manage-account`, `manage-consent`, or `view-consent` returns 200 with the saved consent or 204 when the client exists without consent. `DELETE` with `manage-account` or `manage-consent` returns 204 for an existing client even without consent, and both methods return 404 for an unknown public `clientId`.

```http
GET /realms/acme/account/applications/my-app/consent?briefRepresentation=false
```

### Creating or updating account consent

With `manage-account` or `manage-consent`, `POST` and `PUT` to the same consent endpoint both upsert consent and return 200 with the saved brief representation. Send `grantedScopes` entries by realm client scope ID, or use the internal client ID for the client’s own scope when it requires consent, and expect HTTP 400 for unknown or parameterized scope IDs.

```json
{"grantedScopes":[{"id":"<realm-client-scope-id>"}]}
```

### Scope entries in account consent responses

Consent GET returns brief scope entries by default and includes scope descriptions and protocols with `briefRepresentation=false`. Existing parameterized grants produce one entry per granted parameter, so a response can contain repeated scope IDs with parameter-specific display text when configured.

## Delegated administration and visibility

### 26.8.2 Admin API token audience (2026-11-keycloak-keycloak-release-notes)

The Admin API now checks the audience of the access token. [Admin API audience check](https://github.com/keycloak/keycloak/issues/54713)

### Fine-grained permissions on role group listings (26.7.2)

The Admin REST endpoint that lists groups for a role now enforces Fine-Grained Admin Permissions.

### Parent group visibility in hierarchy searches (26.7.2)

With Fine-Grained Admin Permissions V2 enabled, group hierarchy searches now respect visibility restrictions on parent groups.

### 26.7.3 fine-grained role and user visibility

Under Fine-Grained Admin Permissions V2, the Admin API filters hidden client roles in user and group role mappings and hidden child roles in composite role reads. Listing users assigned to a role applies per-user view permissions.

### 26.6 permissions for changing a user's group memberships

In Fine-Grained Admin Permissions, use the Groups scope `manage-membership-of-members` to derive a user's `manage-group-membership` permission from their current groups. Use `manage-membership` for operations on the target group.

### Custom `admin` realm roles (26.7.2)

Custom realm-level roles named `admin` can be updated again in non-master realms.

### 26.8.1 delegated user administration (2026-10-keycloak-keycloak-release-notes)

Admin credential deletion and user updates now enforce `reset-password` denials. User creation and group membership changes by delegated admins also enforce administrative role assignment restrictions. [Credential deletion](https://github.com/keycloak/keycloak/issues/53057) · [User updates](https://github.com/keycloak/keycloak/issues/53158) · [Role assignment](https://github.com/keycloak/keycloak/issues/53060)

### 26.8.2 delegated administration checks (2026-11-keycloak-keycloak-release-notes)

Fine-Grained Admin Permissions V2 checks the roles inside a composite when authorizing role assignment and applies group permission denials when moving groups to the top level. Realm client-session statistics respect client visibility, and updates to the internal `admin-permissions` client are restricted for delegated administrators. [Composite roles](https://github.com/keycloak/keycloak/issues/54710) · [Group moves](https://github.com/keycloak/keycloak/issues/54699) · [Client-session statistics](https://github.com/keycloak/keycloak/issues/50917) · [Internal permissions client](https://github.com/keycloak/keycloak/issues/51630)

### Full server information permissions in 26.7

The `view-system` role was removed. Use a trusted user or service account in the `master` realm with `manage-realm` for access to full server information.

### Admin email verification in 24

`PUT /admin/realms/{realm}/users/{id}/send-verify-email` now renders `email-verification.ftl` and accepts a `lifespan` override for its 12-hour default. To use the generic action email, send the following body to `PUT /admin/realms/{realm}/users/{id}/execute-actions-email`.

```json
["VERIFY_EMAIL"]
```

### Service account lookup in 26.7

Admin REST user-by-ID queries now exclude service accounts. Use the associated client's dedicated service-account endpoint.

## Client secrets and registration controls

### Client secret storage, rotation, and disclosure (2026-10-keycloak-keycloak-release-notes; 26.7.2)

Client secrets can be managed in a vault and resolved through the Vault SPI (26.6). In 26.7.2, the Admin REST API suppresses the Vault-resolved value of rotated OIDC client secrets, and disabling client secret rotation invalidates the previously rotated OIDC client secret.

The October release notes make client secret rotation supported. Configure it through client policies to keep up to two secrets active during a transition. [Client secret rotation guide](https://www.keycloak.org/docs/26.8.0/server_admin/#_secret_rotation)

### 26.7.5 confidential client secrets in registration reads (2026-09-keycloak-keycloak-release-notes)

A Client Registration GET authorized only by `view-clients` no longer returns the confidential client's secret. [Client Registration fix](https://github.com/keycloak/keycloak/issues/52692)

### 26.7.5 protocol changes through Dynamic Client Registration (2026-09-keycloak-keycloak-release-notes)

26.7.5 rejects OIDC-to-SAML protocol changes authorized by a Dynamic Client Registration access token. [Registration update fix](https://github.com/keycloak/keycloak/issues/51340)

### Admin REST protocol mapper allowlist (2026-10-keycloak-keycloak-release-notes)

Add the `allowed-protocol-mappers` client policy executor to restrict the types that can be created or updated through the dedicated Admin REST protocol mapper endpoints.

### 26.8.2 token claims from Dynamic Client Registration mappers (2026-11-keycloak-keycloak-release-notes)

Dynamic Client Registration now protects built-in identity and role claims such as `sub`, `aud`, and `realm_access.roles` from being overwritten by registered protocol mappers. [Identity claim fix](https://github.com/keycloak/keycloak/issues/54705) · [Role claim fix](https://github.com/keycloak/keycloak/issues/54698)

### 26.8.2 backchannel logout settings in Dynamic Client Registration (2026-11-keycloak-keycloak-release-notes)

An OIDC Dynamic Client Registration read-modify-write round trip now preserves the setting that revokes offline tokens on backchannel logout. [Registration round-trip fix](https://github.com/keycloak/keycloak/issues/53749)

## Authorization Services and administrative workflows

### AuthZEN Evaluation API (26.7.0)

Enable `--features=authzen` to expose experimental single and batch AuthZEN evaluation endpoints. Applications submit a subject, resource, and action and receive a permit or deny decision based on configured authorization policies.

### Authorization Services URI template validation in 26.7

Resource creation and updates now require balanced, nonempty placeholders with slash-free names and wildcards only at the end of a path or in a suffix pattern. Inspect each authorization resource's `uris` before upgrading, since an existing malformed template must be corrected when the resource is updated.

```http
GET /admin/realms/acme/clients/{client-id}/authz/resource-server/resource
```

### 26.7.5 child groups in authorization policies (2026-09-keycloak-keycloak-release-notes)

When a group policy extends to children, inherited access applies only to actual descendants of the selected group. [Group policy fix](https://github.com/keycloak/keycloak/issues/51280)

### 26.6 administrative workflows

Workflows are supported. Define them in YAML to automate the lifecycle of realm resources such as users and clients using events, conditions, and schedules. [Managing workflows](https://www.keycloak.org/docs/26.6.0/server_admin/#_managing_workflows)

### Invitations from workflows (2026-10-keycloak-keycloak-release-notes)

Use the `invite-user` workflow step to send an action-token email on user creation. It defaults to password update and email verification, and supports custom required actions plus a client and redirect URI for the completion flow. [Workflow steps](https://www.keycloak.org/docs/26.8.0/server_admin/#_workflow_steps_)
