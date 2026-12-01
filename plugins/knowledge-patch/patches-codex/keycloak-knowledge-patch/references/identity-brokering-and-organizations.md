# Identity, Brokering, and Organizations

## Identity brokering and assertion validation

### Identity Brokering API V2 (26.7.0)

V2 is supported and opt-in, and deprecated V1 is enabled by default. V2 accepts `POST` requests from authenticated confidential clients, uses the client’s **Allow retrieve external tokens** setting and identity provider allowlist in place of per-user broker roles, and returns OAuth JSON fields (`access_token`, `error`, `error_description`). **Store token in session** ties external token storage to session expiry, and database storage supports persistence across sessions.

### 26.8.2 verified email in identity brokering (2026-11-keycloak-keycloak-release-notes)

Automatic account linking by email and organization domain checks now require the brokered email to be verified. [Account linking](https://github.com/keycloak/keycloak/issues/54707) · [Organization domain checks](https://github.com/keycloak/keycloak/issues/53815)

### 26.8.2 SAML identity broker assertion checks (2026-11-keycloak-keycloak-release-notes)

Holder-of-Key assertions require proof of key possession. The SAML broker also honors an upstream assertion's `ProxyRestriction` when deciding whether it can issue a downstream assertion. [Holder-of-Key validation](https://github.com/keycloak/keycloak/issues/54711) · [ProxyRestriction enforcement](https://github.com/keycloak/keycloak/issues/54712)

### 26.8.2 SAML adapter issuer validation (2026-11-keycloak-keycloak-release-notes)

The SAML adapter checks the assertion issuer against the configured identity provider. [Issuer validation](https://github.com/keycloak/keycloak/issues/54703)

## Organization groups and delegated management

### 26.6 organization group isolation and federation

Each organization can have its own group hierarchy, with names isolated from other groups in the realm. Identity provider mappers can assign federated users to organization groups from external claims, and membership is included in OIDC tokens and SAML assertions when an organization context is requested. [Managing organization groups](https://www.keycloak.org/docs/26.6.0/server_admin/#_managing_groups_)

### Organization group role inheritance (26.7.0)

Realm and client roles assigned to organization groups are inherited by members and appear in `realm_access` and `resource_access`. Enable **Add group role mappings** on the OIDC or SAML **Organization Group Membership** mapper to include the roles per organization in `organization`.

### Organization group role fields in 26.7

Admin REST organization groups now return `realmRoles` and `clientRoles`, using an empty list and map when the group has no assigned mappings. Update deserializers that treated null role fields as an organization-group marker.

### Escaped group paths in 25

Enable slash escaping to represent a child named `group/slash` under `top` as `/top/group~/slash`.

```bash
bin/kc.sh start --spi-group-jpa-escape-slashes-in-group-path=true
```

### Delegated organization administration (26.7.0)

Use `manage-organizations` for full organization and member administration, `view-organizations` for read access, and `query-organizations` for search and listing. Fine-Grained Admin Permissions can grant view or manage access per organization and filter member queries by user-level permission, with member visibility requiring `view-users` or the corresponding fine-grained user permissions.

### 26.7.3 delegated organization administration permissions

Creating managed members through organization registration links requires `manage-users`. Binding an identity provider to an organization when creating the provider requires `manage-organizations`.

### Organization member list representation in 26.7

The organization member list now returns brief users by default. Request full users with the following query, or use the single-member endpoint for an individual full representation.

```http
GET /admin/realms/acme/organizations/{org-id}/members?briefRepresentation=false
```

### Organization invitation filters in 26.7

On the invitations list, `email`, `firstName`, and `lastName` now perform case-insensitive exact matching. Use `search` for case-insensitive substring matching across all three fields.

```http
GET /admin/realms/acme/orgs/{org-id}/invitations?search=ada
```

### 26.8.1 organization invitation redemption (2026-10-keycloak-keycloak-release-notes)

Organization invitation links are single-use. The link in the plain-text email part is usable as sent. [Single-use invitations](https://github.com/keycloak/keycloak/issues/49786) · [Plain-text email fix](https://github.com/keycloak/keycloak/issues/52449)

### 26.7.3 organizations without domains

Organization creation accepts an organization with no domain. [Organization creation fix](https://github.com/keycloak/keycloak/issues/50825)

### Organization membership with stateless clustering (26.7.2)

Adding an organization member now works with `stateless:v1` enabled.

### 26.7.5 organization group targets in identity provider mappers (2026-09-keycloak-keycloak-release-notes)

26.7.5 restores lookup of organization group targets in identity provider mappers. [Mapper target fix](https://github.com/keycloak/keycloak/issues/52193)

### 26.7.5 organization lookup during end-user authentication (2026-09-keycloak-keycloak-release-notes)

In 26.7.5, organization lookups during end-user authentication are independent of Admin Permissions filtering. [Organization lookup fix](https://github.com/keycloak/keycloak/issues/52309)

### 26.7.5 identity provider management in the Admin Console (2026-09-keycloak-keycloak-release-notes)

26.7.5 fixes an Admin Console regression that required client roles in the realm to manage identity providers. [Admin Console permissions fix](https://github.com/keycloak/keycloak/issues/52487)

### Shared identity providers across organizations (2026-10-keycloak-keycloak-release-notes)

An identity provider can be linked to several organizations, with auto-membership and membership type configured per link and the provider and automatic redirect configured per domain. Auto-membership requires the organization to claim the user's email domain, and new links default to Unmanaged membership while existing links migrate as Managed. [Organization setup recipes](https://www.keycloak.org/docs/26.8.0/server_admin/#common-organization-setup-recipes_server_administration_guide)

## User profiles and directory federation

### User profile and unmanaged attributes in 24

Version 24 replaces **User Profile Enabled** with **Unmanaged attributes**. On upgrade, realms with the old switch on get unmanaged attributes off, and realms with it off get unmanaged attributes on. New realms enable **Verify Profile** by default, while migrated realms keep their configured action state.

### User profile validation in 24

The default profile enforces 255-character limits on username, email, first name, and last name, with a three-character minimum and the `username-prohibited-characters` and `up-username-not-idn-homograph` validators for usernames. The `person-name-prohibited-characters` validator can require users with existing invalid first or last names to correct them on profile update.

### Long user attributes in 24

Custom user attribute values can exceed 255 characters, with a 2,048-character default limit and a configurable `length` validator for managed attributes. Declare longer editable LDAP or MySQL/MariaDB federated attributes as managed and set their length explicitly, allowing 33% for Base64 encoding of binary LDAP values.

### User representation attributes in 24

Both Java user representations now inherit the root fields from `AbstractUserRepresentation`. Use `getAttributes()` for custom attributes and server-side `getRawAttributes()` for a map that includes root attributes.

### 26.6 mandatory LDAP password changes

Turn on **Enable LDAP password policy** in the LDAP provider's advanced settings to prompt users to update their passwords when the directory reports that a change is required. This is the extent of the initial LDAP password policy control support.

### LDAP binary attribute decoding in 26.7

In the User Attribute LDAP mapper, **Decode Binary Attribute As** defaults to **auto** for new mappers and decodes the configured UUID attribute as a UUID and other values as Base64, while **uuid** falls back to Base64 for values other than 16 bytes. Existing binary user mappers migrate to **base64**, and the Group LDAP mapper's **Decode UUID Attribute to UUID Format** toggle defaults on for new mappers and off for migrated mappers.

### 26.8.2 periodic user storage synchronization (2026-11-keycloak-keycloak-release-notes)

Periodic user storage sync follows the configured interval for runs that take longer than about a second. [Sync scheduling fix](https://github.com/keycloak/keycloak/issues/53930)

## Client labels, redirects, consent, and origins

### Localizing client labels

Use a message reference such as `${myapp}` in the OIDC client's **Name** or **Description** to localize the label in the server UI.

### Redirect URI wildcard matching

Use a trailing wildcard such as `https://app.example.com/callback/*` to match multiple callback paths. Redirects with userinfo or a `/../` path segment require a case-sensitive exact match, and the standalone `*` allows any HTTP or HTTPS redirect and should be reserved for development.

### 26.6.3 redirect wildcard host boundaries

OIDC redirect matching enforces the hostname boundary when a wildcard immediately follows the hostname. List each intended redirect hostname explicitly.

### 26.7.3 OIDC redirect fragment validation

The authorization endpoint checks both the query string and fragment of an OIDC redirect URI for disallowed response parameters.

### Web Origins in access tokens

The server embeds the origins configured under **Web Origins** in access tokens. Keycloak client adapters can use that allowlist to enforce CORS at the client application.

### Client item on the consent screen

Enable **Display client on screen** to add an item for the client itself alongside the configured scopes on the consent page. With **Consent required** also enabled, set **Client consent screen text** to customize that item.

### 26.7.5 source-host wildcard matching (2026-09-keycloak-keycloak-release-notes)

A wildcard domain in the `source-host` client policy condition now matches on a subdomain boundary. [Source-host matching fix](https://github.com/keycloak/keycloak/issues/51278)

### 26.7.5 localhost exception for secure client URIs (2026-09-keycloak-keycloak-release-notes)

The `secure-client-uris` client policy executor now uses an exact hostname match for its `localhost` exception. [Localhost validation fix](https://github.com/keycloak/keycloak/issues/51285)

### 26.7.5 source-group client policy matching (2026-09-keycloak-keycloak-release-notes)

The `source-group` client policy condition now distinguishes groups that share a name and applies the configured negative logic. [Source-group matching fix](https://github.com/keycloak/keycloak/issues/51281)

### Adapter node registration policy (2026-10-keycloak-keycloak-release-notes)

Attach the opt-in `secure-client-node-hostname` executor to a client policy for deployments that use legacy adapter node registration. Its allowlist takes regex patterns for bare DNS hostnames and IPv4 addresses, and registrations with port suffixes or unmatched names are rejected.

## Browser and backchannel logout

### Front-channel logout URL and session parameters

With **Front channel logout** enabled, an empty **Front-channel logout URL** falls back to **Home URL**. Enable **Front-channel logout session required** to include the `sid` and `iss` request parameters.

### Backchannel logout delivery

With **Front channel logout** off, set **Backchannel logout URL** to receive standard OIDC logout tokens and enable **Backchannel logout session required** to include the `sid` claim. If the backchannel URL is empty, the server can use **Admin URL** as a fallback in the callback format supported by the legacy Java OIDC and WildFly Elytron OIDC adapters.

### Revoking offline sessions through backchannel logout

Enable **Backchannel logout revoke offline sessions** to add the `revoke_offline_access` event to the logout token sent to the backchannel URL. A receiving Keycloak instance revokes the associated offline sessions when it processes that event.

### Logout confirmation and redirects

Enable **Logout confirmation** to show the “You are logged out” page after browser logout, including RP-Initiated Logout. A validated `post_logout_redirect_uri` becomes a continuation link on that page.

## SCIM provisioning

### SCIM provisioning and permission checks (26.7.0; 2026-10-keycloak-keycloak-release-notes)

In 26.7.0, enable the SCIM preview in the default profile with `--features=scim-api`. The realm API supports user and group CRUD and `PATCH`, filtering, pagination, schema discovery, and extensions such as Enterprise User.

The October release notes make SCIM supported; it handles multivalued user attributes. Reads and writes enforce User Profile permissions, and search filters respect Fine-Grained Admin Permissions. [Managing users and groups through SCIM](https://www.keycloak.org/docs/26.8.0/server_admin/#_managing_scim)

### SCIM formatted name (26.7.2)

Use `name.formatted` for the formatted name in SCIM user representations. Update clients that relied on Keycloak’s earlier `name.formated` spelling.

```json
{"name": {"formatted": "Ada Lovelace"}}
```

## Verifiable credentials and wallet authentication

### Verifiable credential issuance and lifecycle (26.7.0; 2026-10-keycloak-keycloak-release-notes)

**26.7.0:**

Experimental OID4VCI now supports full Admin Console configuration and per-user credential assignments, with users able to start issuance in the Account Console. HAIP support adds `client-auth-abca` for attestation-based client authentication, and the pre-authorized code grant now requires `oid4vc-vci-preauth-code`.

Set the client scope attribute `vc.refresh_interval_in_seconds` to `86400` for a one-day refresh interval independent of credential lifetime. The default is the shorter of seven days and the credential lifetime.

**October release notes:**

Enable the OID4VCI preview with `--features=oid4vc-vci` or `--features=preview`. Revoking a refresh token can now revoke its issued credentials, and applications can initiate credential issuance as an Application Initiated Action in an authenticated session.

### OID4VCI attestation and mdoc (2026-10-keycloak-keycloak-release-notes)

Configure key attestation in the Admin Console to use HAIP validation of the `x5c` certificate chain. Enable `--features=oid4vc-mdoc` for experimental mdoc format support, or `--features=oid4vc-vci-rest-credential-offer` for the separate experimental REST credential offer endpoint.

### Wallet credential verification (2026-10-keycloak-keycloak-release-notes)

Enable experimental `--features=oid4vc-vp` to accept wallet credential presentations in authentication flows, including cross-device flows and encrypted `direct_post.jwt` responses. Reference an external identity provider by alias for verification trust material, and use the SD-JWT User Attribute or Session mapper to extract claims.

## Shared Signals Framework

### Shared Signals transmission and account events (26.7.0; 2026-10-keycloak-keycloak-release-notes)

**26.7.0:**

Enable `--features=ssf` for experimental transmission of signed Security Event Tokens under CAEP 1.0 and RISC 1.0, using push or poll delivery. Each realm opts in individually and can manage streams, subjects, and event types in the Admin Console or REST API.

**October release notes:**

SSF now emits RISC `account-disabled` and `account-enabled` when a user is disabled or enabled, and supports account purge events. [Shared Signals Framework guide](https://www.keycloak.org/securing-apps/ssf-support) · [Account purge event](https://github.com/keycloak/keycloak/issues/48899)
