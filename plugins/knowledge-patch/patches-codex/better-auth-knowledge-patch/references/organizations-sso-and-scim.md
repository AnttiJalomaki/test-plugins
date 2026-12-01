# Organizations, SSO, SAML, and SCIM

[Return to the skill index](../SKILL.md).

## Organization fields, membership, invitations, and roles

### Organization fields and client inference (1.3.0)

Set `additionalFields` under `organization.schema` for each of the `organization`, `member`, or `invitation` models. Pass the server auth type to the client plugin to infer the custom fields.

```ts
import { createAuthClient } from "better-auth/client";
import { organizationClient } from "better-auth/client/plugins";
import type { auth } from "./auth";

export const authClient = createAuthClient({
  plugins: [organizationClient({ $inferAuth: {} as typeof auth })],
});
```

### Organization membership limits (1.5-guide)

The organization plugin accepts a function for `membershipLimit`. Use `permissions` in place of the removed singular `permission` field.

### Organization creation and active workspace

To create an organization for another user, call `auth.api.createOrganization` with `body.userId` and omit session headers. Session headers make the caller the creator regardless of `userId`, and `keepCurrentActiveOrganization: true` preserves the caller's current selection.

```ts
await auth.api.createOrganization({
  body: { name: "Acme", slug: "acme", userId: targetUserId },
})
```

### Organization creation limits

`allowUserToCreateOrganization(user)` returns true to permit creation. A function supplied as `organizationLimit(user)` returns true when the user has reached their cap and further creation should be blocked.

### Initial active organization

A new session's active organization starts as `null`. Seed `activeOrganizationId` in `databaseHooks.session.create.before` to choose an initial workspace, or call `authClient.organization.setActive({ organizationId: null })` to clear the session's selection.

### Organization lifecycle hooks

Move legacy `organizationCreation` callbacks to `organizationHooks.beforeCreateOrganization` and `afterCreateOrganization`. The same option covers member, invitation, and team lifecycle events, and before hooks such as `beforeUpdateOrganization` can return `{ data }` to rewrite the payload or throw to stop the operation.

```ts
organization({
  organizationHooks: {
    beforeUpdateOrganization: async ({ organization }) => ({
      data: { ...organization, name: organization.name?.trim() },
    }),
  },
})
```

### Organization invitation delivery and acceptance

Build the acceptance link with `data.id` inside `sendInvitationEmail(data)`, then pass it as `invitationId` to `authClient.organization.acceptInvitation` after sign-in. Invitations expire after 48 hours by default, and `requireEmailVerificationOnInvitation: true` gates both acceptance and rejection on verified email.

### Listing, reissuing, and looking up organization invitations (1.3.0)

Pass `resend: true` to `inviteMember` to resend an outstanding invitation, or configure `cancelPendingInvitationsOnReInvite` to cancel the old invitation when sending a new one. To look up invitations for another email from trusted server code, use `auth.api.listUserInvitations({ query: { email } })`.

### Direct organization membership

`auth.api.addMember` is server-only and adds an existing user directly. Supply `userId`, an explicit `organizationId` when calling without session headers, and a role string or array, with optional `teamId` for team membership.

```ts
await auth.api.addMember({
  body: { userId, organizationId, role: ["member"] },
})
```

### Organization member queries

`getFullOrganization` accepts `membersLimit`, which defaults to the configured membership limit. Use `listMembers` for `limit` and `offset` pagination, `sortBy` and `sortDirection` ordering, or filtering with `filterField`, `filterOperator`, and `filterValue`.

### Extending built-in organization roles

Overriding a built-in role replaces its permissions. Merge `defaultStatements` and the built-in role's `.statements` to retain the built-in permissions, then share the access controller and roles between the server and client plugins.

```ts
import { createAccessControl } from "better-auth/plugins/access"
import { adminAc, defaultStatements } from "better-auth/plugins/organization/access"

const ac = createAccessControl({ ...defaultStatements, project: ["create"] } as const)
const admin = ac.newRole({ ...adminAc.statements, project: ["create"] })
```

### Runtime organization roles

Enable `dynamicAccessControl.enabled` in both organization plugins, define an `ac` on the server, and migrate the `organizationRole` table. Callers with `ac: ["create"]` can create roles with permissions they already hold, and `hasPermission` accounts for those roles while the synchronous `checkRolePermission` checks static roles only.

```ts
await authClient.organization.createRole({
  organizationId,
  role: "project-editor",
  permission: { project: ["create"] },
})
```

### Team configuration and invitations

Enable `teams.enabled` on both organization plugins. Set `teams.allowRemovingAllTeams: false` to protect the last team, and pass `teamId` to `inviteMember` to add the recipient to that team upon acceptance.

### Team and role field inference

Custom fields also work under `schema.team.additionalFields` and `schema.organizationRole.additionalFields`. Use `organizationClient({ schema: inferOrgAdditionalFields<typeof auth>() })`, or pass the schema object to `inferOrgAdditionalFields` when the server auth type is unavailable.

## SSO registration, routing, and provisioning

### Standalone SSO package (1.3.0)

Install `@better-auth/sso` and import `sso` from it. The plugin supports both OIDC and SAML 2.0, and `providersLimit` can be an async callback that receives the user and returns their provider cap.

```ts
import { sso } from "@better-auth/sso";

sso({ providersLimit: async () => 3 });
```

### SSO domain verification and DNS workflow (1.4.0)

Register `sso({ domainVerification: { enabled: true } })` to let the SSO plugin trust a new provider after it verifies ownership of the provider's domain.

Enable domain verification on the client, migrate the `domainVerified` field, then publish the issued token as a TXT record at `_better-auth-token-<providerId>` and submit `{ providerId }` to `POST /sso/verify-domain`. Tokens expire in one week and can be reissued through `POST /sso/request-domain-verification`.

### SSO provider management and SAML validation (1.5-guide)

SSO providers can bind multiple domains. The plugin exposes endpoints to list, fetch, update, and delete providers and supports a shared redirect URI for OIDC providers. SAML supports signed AuthnRequests with configurable signature and digest algorithms, `InResponseTo` validation, configurable clock skew, and size limits for responses and metadata.

### OIDC discovery during SSO registration

`registerSSOProvider` discovers authorization, token, and JWKS URLs from the issuer, checks the discovery and resolved endpoints against `trustedOrigins`, and lets explicit `oidcConfig` values override discovered values. It supports `client_secret_basic` and `client_secret_post` for token authentication.

```ts
await auth.api.registerSSOProvider({
  headers,
  body: {
    providerId: "acme",
    issuer: "https://idp.example.com",
    domain: "example.com",
    oidcConfig: { clientId, clientSecret },
  },
})
```

### SSO sign-in routing

`authClient.signIn.sso` takes `email`, `domain`, `organizationSlug`, or `providerId` to select the provider, plus a destination `callbackURL`. For OIDC, a supplied `email` also becomes the upstream login hint unless you explicitly pass `loginHint`.

### SSO user and membership provisioning

`provisionUser({ user, userInfo, token, provider })` runs for new users by default, and `provisionUserOnEveryLogin: true` also runs it for returning users. A provider registered with `organizationId` can provision membership in that organization, with `organizationProvisioning.defaultRole` or `getRole({ user, userInfo, provider })` selecting the new member's role.

### SSO provider registration and updates (2026-10-better-auth-release-notes)

In 1.7.8, SSO registration and updates accept partial `mapping` values and use defaults for omitted fields. OIDC registration rejects a configured issuer that differs from the discovery issuer. [Partial mappings](https://github.com/better-auth/better-auth/pull/11378) · [Issuer validation](https://github.com/better-auth/better-auth/pull/11438)

## SAML validation and logout

### SAML single logout (1.5-guide)

Enable `saml.enableSingleLogout` for both service-provider- and identity-provider-initiated logout. Require signed logout requests and responses with the corresponding SAML options.

```ts
import { sso } from "@better-auth/sso";

const ssoPlugin = sso({
  saml: {
    enableSingleLogout: true,
    wantLogoutRequestSigned: true,
    wantLogoutResponseSigned: true,
  },
});
```

### SAML signing algorithm restrictions (1.5.0)

The SSO plugin rejects deprecated SAML signature and digest algorithms. Update a legacy identity provider's signing configuration if it uses an algorithm the plugin now blocks.

### SAML assertion signing and SP metadata (1.7.1)

Set `wantAssertionsSigned` to require signatures on SAML assertions themselves. The SSO plugin also enforces signing policy and size limits on service-provider metadata.

### SAML response correlation by default

Service-provider-initiated sign-in now validates `InResponseTo` by default, tying the response to its original request. The SSO plugin accepts an explicit override.

```ts
sso({ saml: { enableInResponseToValidation: false } });
```

### SAML destination and metadata

Configure the IdP to post to `/api/auth/sso/saml2/callback/<providerId>` and set `samlConfig.callbackUrl` to the application destination, such as `/dashboard`. The built-in callback handles GET and POST, and the IdP can obtain SP metadata at `/api/auth/sso/saml2/sp/metadata?providerId=<providerId>`.

### SAML unsolicited responses and assertion timestamps

`saml.allowIdpInitiated: false` rejects unsolicited responses when request correlation is enabled. `saml.requireTimestamps: true` requires assertion timestamps, and `saml.requestTTL` and `saml.clockSkew` default to five minutes and use milliseconds.

```ts
sso({ saml: { allowIdpInitiated: false, requireTimestamps: true } })
```

### Edit SAML providers with linked accounts (2026-10-better-auth-release-notes)

Starting in 1.7.8, you can rotate the IdP signing certificate or change the provider's post-login `samlConfig.callbackUrl` while keeping the existing account links. [Certificate rotation](https://github.com/better-auth/better-auth/pull/11687) · [Callback updates](https://github.com/better-auth/better-auth/pull/11743)

## SCIM provisioning and credentials

### SCIM provisioning (1.4.0)

Install `@better-auth/scim`, import `scim` from that package, and register it with `plugins: [scim()]` to provision identities over SCIM.

### SCIM connection management (1.5-guide)

SCIM connections can be owned by users. The plugin adds list, get, and delete operations for provider connections and supports Microsoft Entra ID provisioning.

### SCIM-managed tenant connections (1.7.1)

Configure the SCIM plugin's `managedConnections` catalog so trusted server code can create tenant connections at runtime and issue, rotate, or revoke their bearer credentials through server-only `auth.api` methods. The catalog handles credential verification for these connections and removes the need to define each connection in code.

### Decommissioning unused SCIM connections (1.7.1)

Supply the provisioning domain when decommissioning a dynamic SCIM connection that has never authenticated. Trusted server code can now retain its terminal binding during decommissioning.

### SCIM Boolean strings (1.7.1)

SCIM HTTP requests accept case-insensitive Boolean strings for a user's `active` field and the `primary` field on emails, phone numbers, addresses, roles, and entitlements. For example, `"False"` is parsed as `false`.

### SSO provider IDs and SCIM connection IDs (1.7.1)

SSO provider registration can reuse a SCIM connection ID. SCIM connections have their own namespace.

### SCIM management endpoint authorization

SCIM connection-management endpoints now require authenticated, authorized callers.

### SCIM Groups and role projections

Version 1.7 supports SCIM Groups and role projections for identity provisioning. [1.7 release notes](https://better-auth.com/blog/1-7)

### SCIM bearer credentials

Use `/api/auth/scim/v2` as the SCIM base path and call `POST /scim/generate-token` with `providerId` and optionally `organizationId` when the organization plugin is installed. For a static entry under `defaultSCIM`, the bearer value is the Base64 encoding of `scimToken:providerId` with `:organizationId` appended when set.

### SCIM token storage and issuance policy

Set `storeSCIMToken: "hashed"` or `"encrypted"` to override the documented plaintext storage default. Enforce application-specific issuance permissions in `beforeSCIMTokenGenerated({ user, member, scimToken })`, and use `afterSCIMTokenGenerated` for work that requires the persisted `scimProvider`.

### SCIM identity mapping

Provisioned account IDs come from SCIM `externalId`, with `userName` as the fallback. The auth user email comes from the primary email or first available email, and display name prefers `name.formatted` over the combined given and family names.

### SCIM on adapters without native transactions (2026-11-better-auth-release-notes)

In 1.7.21, the auth instance can start with SCIM enabled on an adapter without native transactions, such as Cloudflare D1. Requests to `/scim/v2` return 501 on those adapters, so use an adapter with native transactions for SCIM provisioning. [Transaction requirement](https://github.com/better-auth/better-auth/pull/12413)

### SCIM connection event pagination (2026-11-better-auth-release-notes)

In 1.7.26, `listSCIMManagedConnectionEvents` accepts optional `limit`, `offset` and `sortDirection` fields and includes `total` in the response. [Event pagination](https://github.com/better-auth/better-auth/pull/10793)
