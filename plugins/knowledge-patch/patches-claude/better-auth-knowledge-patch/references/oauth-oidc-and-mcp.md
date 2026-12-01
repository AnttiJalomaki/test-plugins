# OAuth, OIDC, Device Authorization, and MCP

## Authorization server setup and discovery

### OAuth 2.1 authorization server

_Source: `1.5-guide`._

`@better-auth/oauth-provider` is the successor to the OIDC Provider plugin. It supports authorization-code, refresh-token, and client-credentials grants, dynamic registration for public and confidential clients, per-endpoint rate limits, introspection, revocation, and remote JWT verification via `/jwks`.

```ts
import { betterAuth } from "better-auth";
import { jwt } from "better-auth/plugins";
import { oauthProvider } from "@better-auth/oauth-provider";

export const auth = betterAuth({
  plugins: [jwt(), oauthProvider({ loginPage: "/sign-in", consentPage: "/consent" })],
});
```

Redirect URIs require HTTPS except on localhost. Admin-created clients can opt out of PKCE for legacy compatibility. The provider includes `iss` in authorization responses, accepts OIDC `prompt=none`, and lets users narrow scopes during consent.

### OAuth and OIDC discovery paths

With an issuer at `https://auth.example.com/api/auth`, mount `oauthProviderAuthServerMetadata(auth)` at `/.well-known/oauth-authorization-server/api/auth`. If serving `openid`, mount `oauthProviderOpenIdConfigMetadata(auth)` at `/api/auth/.well-known/openid-configuration`.

### OAuth URLs behind proxies and on private networks

_Source: `2026-11-better-auth-release-notes`._

In 1.7.20, discovery and the `iss` parameter preserve the configured issuer scheme. Behind a TLS-terminating proxy, set `baseURL` to the public HTTPS URL and use HTTPS in `jwt.issuer` if you override it. For an OAuth Provider served over HTTP on a private network, `allowInsecureRedirectUri: true` permits HTTP redirect URIs. [Issuer and redirect configuration](https://github.com/better-auth/better-auth/pull/11904)

### Advertised token endpoint authentication

_Source: `2026-11-better-auth-release-notes`._

In 1.7.27, set `advertisedMetadata.token_endpoint_auth_methods_supported` on the OAuth Provider to publish the accepted client authentication methods in discovery. For example, `advertisedMetadata: { token_endpoint_auth_methods_supported: ["client_secret_basic", "none"] }` advertises HTTP Basic and public clients. [Discovery configuration](https://github.com/better-auth/better-auth/pull/12732)

### Enforcing OpenID authorization

_Source: `2026-11-better-auth-release-notes`._

In 1.7.27, `oauthProvider({ loginPage: "/sign-in", consentPage: "/consent", requireOpenId: true })` makes `/oauth2/authorize` return `invalid_scope` when the request lacks `openid`. [OpenID requirement](https://github.com/better-auth/better-auth/pull/12729)

## Client registration, ownership, and administration

### OAuth client ownership and privileges

Set `clientReference: ({ session }) => session?.activeOrganizationId ?? undefined` to bind a new client to the selected organization. The ownership reference is fixed at creation, and `clientPrivileges({ action, headers, user, session })` lets the application restrict client CRUD by role.

### Client-specific OAuth administration policies

_Source: `2026-10-better-auth-release-notes`._

Starting in 1.7.8, `clientPrivileges` receives `clientId` for operations on existing OAuth clients. Use it alongside `action` to apply a policy to the targeted client. [Privilege callback](https://github.com/better-auth/better-auth/pull/11658)

### OAuth client administration

Use server-only `adminCreateOAuthClient` or `adminUpdateOAuthClient` for restricted fields such as `skip_consent`, `enable_end_session`, `client_secret_expires_at`, and private `metadata`. `cachedTrustedClients` takes a set of client IDs and protects those clients from CRUD changes.

```ts
await auth.api.adminCreateOAuthClient({
  headers,
  body: {
    redirect_uris: ["https://client.example.com/callback"],
    enable_end_session: true,
  },
})
```

### Pause and resume OAuth clients

_Source: `2026-10-better-auth-release-notes`._

In 1.7.8, administrators can pause and resume an existing OAuth client through `auth.api.adminUpdateOAuthClient`. [Client lifecycle](https://github.com/better-auth/better-auth/pull/11654)

### Link protected resources at client creation

_Source: `2026-10-better-auth-release-notes`._

In 1.7.8, `auth.api.adminCreateOAuthClient` can link protected resources during client registration. The provider validates resource identifiers supplied through `adminCreateOAuthResource` and the configured `resources` list. [Resource administration](https://github.com/better-auth/better-auth/pull/11655)

### OAuth public client details before login

Enable `allowPublicClientPrelogin` to display an application's public details on the login screen. `POST /oauth2/public-client-prelogin` requires `client_id` and the valid flow's `oauth_query`, which the provider client sends automatically.

### Dynamic OAuth registration policy

Enable `allowDynamicClientRegistration` for dynamic registration and additionally set `allowUnauthenticatedClientRegistration` to accept public-client registration without a user session. Set `clientRegistrationDefaultScopes` for omitted scopes, use `clientRegistrationAllowedScopes` for additional scopes clients may request, and set `clientRegistrationClientSecretExpiration` to expire dynamically registered confidential-client secrets.

### OAuth client metadata storage

_Source: `2026-11-better-auth-release-notes`._

In 1.7.19, OAuth client `metadata` is written as an object, so PostgreSQL JSONB queries can use `->` and `@>` with adapters that pass JSON through natively, such as Drizzle `pg`. Previously stored string values remain readable. [Metadata persistence](https://github.com/better-auth/better-auth/pull/12328)

### Native OAuth loopback ports

_Source: `2026-09-better-auth-release-notes`._

The OAuth Provider in 1.7.3 accepts ephemeral callback ports for native clients using `localhost` loopback redirect URIs.

### Native OAuth redirects

_Source: `2026-10-better-auth-release-notes`._

In 1.7.8, native OAuth clients can register custom-scheme redirects with a host, such as `com.example.app://oauth/callback`. In 1.7.10, HTTP loopback callbacks also work with application type inference enabled. [Custom schemes](https://github.com/better-auth/better-auth/pull/10956) · [Loopback inference](https://github.com/better-auth/better-auth/pull/11798)

### Dynamic OAuth redirect validation

_Source: `2026-09-better-auth-release-notes`._

In the 1.7.7 OAuth Provider, trusted deployments with dynamic redirect URIs can supply `validateRedirectUri` to validate them.

### OAuth logout redirect validation errors

_Source: `2026-11-better-auth-release-notes`._

In 1.7.21, OAuth client registration and updates return `invalid_redirect_uri` for rejected `post_logout_redirect_uris`. Update callers that match the previous `invalid_client_metadata` code. [Redirect errors](https://github.com/better-auth/better-auth/pull/12391)

### Self-service OAuth client key rotation

_Source: `2026-10-better-auth-release-notes`._

The OAuth Provider in 1.7.10 adds optional self-service signing-key rotation for clients that authenticate using `private_key_jwt`. [Client key rotation](https://github.com/better-auth/better-auth/pull/11695)

### Private-key JWT clock tolerance

_Source: `2026-11-better-auth-release-notes`._

In 1.7.26, the OAuth Provider accepts `assertionClockTolerance` to accommodate clock drift when clients use `private_key_jwt` at token exchange. [Assertion validation](https://github.com/better-auth/better-auth/pull/12720)

## Authorization continuation and consent

### OAuth continuation and organization consent

Configure `signUp.page` for `prompt=create`, `selectAccount.page` for account selection, or `postLogin.page` for tenant selection and use `postLogin.consentReferenceId({ session, scopes })` to bind consent to the chosen organization. Resume via `authClient.oauth2.oauth2Continue` with `created`, `selected`, or `postLogin` set to true for the completed step.

```ts
await authClient.organization.setActive({ organizationId })
await authClient.oauth2.oauth2Continue({ postLogin: true })
```

### Organization selection during OAuth continuation

_Source: `2026-10-better-auth-release-notes`._

In 1.7.9, `postLogin.shouldRedirect` receives `isContinuation`. Return false when it is true to let a resumed authorization flow proceed after organization selection. For a flow that always requires that selection, use `shouldRedirect: async ({ isContinuation }) => !isContinuation`. [Continuation callback](https://github.com/better-auth/better-auth/pull/11185)

### Consent scope with no reference

_Source: `2026-10-better-auth-release-notes`._

In 1.7.10, an OAuth consent flow with no reference uses its own consent record. Consent for a specific organization stays separate from unscoped consent. [Consent isolation](https://github.com/better-auth/better-auth/pull/11801)

### OAuth consent withdrawal

Denying a new request preserves any existing consent. Delete the user's `oauthConsent` for that client to withdraw a previous grant.

### Verify custom OAuth consent queries

_Source: `2026-09-better-auth-release-notes`._

Use the 1.7.7 OAuth Provider's `verifyOAuthQueryParams` to verify the signed authorization query before rendering a custom consent page. [Consent query verification](https://github.com/better-auth/better-auth/pull/11402)

## Tokens, claims, refresh, and resource verification

### OAuth token format and resource verification

Request an allowed `resource` to get a JWT access token and verify it with `verifyAccessToken` from `better-auth/oauth2` using the expected issuer, audience, and scopes. With `disableJwtPlugin: true`, access tokens are always opaque and can be checked through `/oauth2/introspect`, while only confidential clients receive ID tokens, signed with their client secret.

```ts
import { verifyAccessToken } from "better-auth/oauth2"

const payload = await verifyAccessToken(token, {
  verifyOptions: { issuer: "https://auth.example.com", audience: "https://api.example.com" },
  scopes: ["read:post"],
})
```

### OAuth token claims and expiration

Set `customIdTokenClaims`, `customAccessTokenClaims`, and `customUserInfoClaims` for the respective claim sets, and list custom ID token and UserInfo claims in `advertisedMetadata.claims_supported`. `scopeExpirations` accepts values such as `"5m"` to shorten access-token lifetime, with the earliest applicable expiration taking precedence.

### OAuth pairwise subjects

Set `pairwiseSecret` to a stable secret of at least 32 characters and opt clients in at registration with `subject_type: "pairwise"`. A pairwise client must use one host across its redirect URIs, and clients sharing that host receive the same pairwise subject for a user, while JWT access tokens use the internal user ID.

### OAuth refresh token formatting

Provide `formatRefreshToken.encrypt(token, sessionId)` and `formatRefreshToken.decrypt(value)` to customize the issued format. Return `{ token, sessionId }` from the decoder as applicable, and accept the old format during a rollout to preserve existing refresh tokens.

### Refresh tokens tied to sessions

_Source: `2026-11-better-auth-release-notes`._

In 1.7.27, an OAuth refresh token issued without `offline_access` stops working when its session expires or is deleted. A rejected refresh using that session-bound token after sign-out leaves existing `offline_access` grants on other devices intact. [Refresh token lifetime](https://github.com/better-auth/better-auth/pull/12812)

### Missing OAuth scopes in MCP responses

_Source: `1.7.1`._

The OAuth Provider returns HTTP 403 with an RFC 6750 `WWW-Authenticate` challenge carrying `insufficient_scope` and every missing scope. MCP clients can use the challenge to request all required scopes in one authorization request.

### OAuth DPoP

The 1.7 release candidate includes OAuth DPoP support, which binds access tokens to a client-held key. [1.7 RC release notes](https://better-auth.com/blog/1-7-rc)

### Authorization challenges in browsers

_Source: `2026-11-better-auth-release-notes`._

By 1.7.25, OAuth Provider and MCP responses expose `WWW-Authenticate` to cross-origin browser clients. Include `WWW-Authenticate` in `Access-Control-Expose-Headers` if your CORS layer sets that header. OAuth resource servers send DPoP challenges for failed DPoP requests, including `insufficient_scope` when a required scope is missing. [Failed DPoP requests](https://github.com/better-auth/better-auth/pull/12447) · [Scope challenges](https://github.com/better-auth/better-auth/pull/12525) · [CORS configuration](https://github.com/better-auth/better-auth/pull/12521) · [Provider endpoints](https://github.com/better-auth/better-auth/pull/12603)

### DPoP binding and replay storage

_Source: `2026-11-better-auth-release-notes`._

For custom endpoints accepting DPoP-bound tokens, use `requireActiveAccessToken` for token verification and call `enforceDpopBinding` from `better-auth/oauth2` with the request and a shared replay store. In a multi-instance or serverless deployment, configure `createMcpProtectedRequestHandler` with `dpop: { replayStore: createDpopReplayStore(internalAdapter) }` to share replay checks across instances. [Binding enforcement](https://github.com/better-auth/better-auth/pull/12498) · [MCP replay store](https://github.com/better-auth/better-auth/pull/12504)

## MCP and resource-server key lookup

### OAuth access tokens for MCP

_Source: `2026-10-better-auth-release-notes`._

Starting in 1.7.12, send an OAuth access token to routes protected by `requireMcpAuth`. A session JWT fails validation even when it shares the OAuth token's issuer and audience. [MCP token validation](https://github.com/better-auth/better-auth/pull/11934)

### OAuth and MCP key lookup

_Source: `2026-11-better-auth-release-notes`._

With an origin-only `baseURL`, `oauthProviderResourceClient(auth)` includes the auth path in its default issuer, JWKS and introspection URLs as of 1.7.20. `requireMcpAuth` and `oauthProviderResourceClient(auth)` use in-process keys when available starting in 1.7.23 and 1.7.25 respectively. Set `jwksUrl` to keep HTTP key fetching, or configure the JWT plugin's `jwks.remoteUrl` for `requireMcpAuth` to use published remote keys. [Resource defaults](https://github.com/better-auth/better-auth/pull/12234) · [MCP verification](https://github.com/better-auth/better-auth/pull/12501) · [Resource-client verification](https://github.com/better-auth/better-auth/pull/12578)

### Custom JWKS adapter caching

_Source: `2026-11-better-auth-release-notes`._

As of 1.7.26, the OAuth Provider and `requireMcpAuth` pass the request to the JWT plugin's custom `adapter.getJwks` on each verification. Cache expensive reads inside the custom key store if needed. [JWKS adapter behavior](https://github.com/better-auth/better-auth/pull/12624)

## Client ID Metadata Documents

### Client ID Metadata Document freshness

_Source: `1.7.1`._

The CIMD plugin gives `s-maxage` precedence over `max-age` and `Expires`. It treats `s-maxage=0` and invalid or duplicate freshness directives as immediately stale and uses `ETag` or `Last-Modified` for conditional revalidation.

### CIMD URL origin policy

_Source: `2026-11-better-auth-release-notes`._

In 1.7.27, `originBoundFields` defaults to `["post_logout_redirect_uris"]`. To keep requiring `client_uri` to share the `client_id` origin, set `originBoundFields: ["post_logout_redirect_uris", "client_uri"]`. Use the `isCrossOriginJwksUriAllowed` option on `cimd()` to permit a `jwks_uri` on a different origin from `client_id`. [Origin-bound fields](https://github.com/better-auth/better-auth/pull/12822) · [Cross-origin JWKS](https://github.com/better-auth/better-auth/pull/12823)

### Cached client metadata and assertion keys

_Source: `2026-11-better-auth-release-notes`._

In 1.7.27, `metadataStaleIfError` lets known CIMD clients use stored registration during a brief metadata host outage. Use `jwksStaleIfError` to continue verifying client assertions with cached `jwks_uri` keys when a refetch fails transiently. [Stale cache options](https://github.com/better-auth/better-auth/pull/12824)

## Device authorization

### Device authorization

_Source: `1.4.0`._

Import `deviceAuthorization` from `better-auth/plugins` and register `plugins: [deviceAuthorization()]` to enable the OAuth 2.0 Device Authorization Grant (RFC 8628).

### Device authorization approval and polling

After adding `deviceAuthorizationClient()` and migrating the schema, use `authClient.device({ query: { user_code } })` on the `verificationUri` page (default `/device`), then send an authenticated `device.approve({ userCode })` or `device.deny({ userCode })`. Poll `device.token` at the interval returned by `device.code`, adding five seconds on `slow_down`.

```ts
await authClient.device.token({
  grant_type: "urn:ietf:params:oauth:grant-type:device_code",
  device_code,
  client_id,
})
```

### Device authorization client policy

Configure `validateClient(clientId)` to check which clients can initiate the flow, and `onDeviceAuthRequest(clientId, scope)` to observe issuance requests. The server defaults `expiresIn` to `"30m"` and the minimum polling `interval` to `"5s"`.

### Device-flow resources on refresh

_Source: `2026-10-better-auth-release-notes`._

In 1.7.10, a device-code client can refresh access for an approved resource even if it omitted that resource when polling for the token. [Device grant refresh](https://github.com/better-auth/better-auth/pull/11815)

## Legacy OIDC and bundled MCP integrations

### OIDC provider and MCP authorization

_Source: `1.3.0`._

The plugins advertise the refresh-token grant in discovery and support it at the token endpoint. They also support JWKs, PKCE for public clients, trusted clients, and encrypted or hashed client secrets. The OIDC provider accepts `offline_access` without `prompt=consent`.

### OIDC provider logout

_Source: `1.4.0`._

The OIDC plugin supports RP-initiated logout to end the session at the provider.

### Remote MCP authentication

_Source: `1.5-guide`._

An MCP server running separately from the auth service can wrap its request handler with the remote client. The callback receives a session with `userId`, `scopes`, `accessToken`, and `clientId`. For direct token verification, call `await mcpAuth.verifyToken(token)`. The Hono adapter `mcpAuthHono(mcpAuth)` is exported from `better-auth/plugins/mcp/client/adapters`.

```ts
import { createMcpAuthClient } from "better-auth/plugins/mcp/client";

const mcpAuth = createMcpAuthClient({ authURL: "https://app.example.com/api/auth" });
export const handler = mcpAuth.handler(async (request, session) => {
  return Response.json({ userId: session.userId });
});
```

### Legacy MCP discovery on a remote server

With the bundled MCP plugin, mount `mcpAuth.discoveryHandler()` at `/.well-known/oauth-authorization-server` and `mcpAuth.protectedResourceHandler(resource)` at `/.well-known/oauth-protected-resource` on the remote MCP server. `createMcpAuthClient` defaults `allowedOrigin` to the auth server's origin.
