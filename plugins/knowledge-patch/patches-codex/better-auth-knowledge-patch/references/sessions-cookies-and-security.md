# Sessions, Cookies, and Request Security

[Return to the skill index](../SKILL.md).

## Stateless sessions and cookie caches

### Stateless authentication (1.4.0)

Omit `database` from the auth configuration to use stateless sessions. With social sign-in, `authClient.getAccessToken()`, `authClient.accountInfo()`, and the refresh-token endpoint also work without a database.

### Account data in cookies (1.4.0)

Set `account.storeAccountCookie: true` to keep account data in a cookie for stateless flows or to defer database persistence.

### Stateless cookie-cache lifetime

In stateless mode, the session cookie cache now uses `session.expiresIn` as its `maxAge`. The session-management documentation shows `"jwe"` as part of the automatic no-database stateless configuration; set `session.cookieCache.strategy` explicitly when its encoding matters. The 1.4 announcement describes JWE as the session-store cookie-cache default without distinguishing deployment modes.

### Database-backed session cache encoding and revocation

For a database-backed session cache, `session.cookieCache.strategy` defaults to `"compact"`. Both `"compact"` and `"jwt"` are signed and readable, while `"jwe"` encrypts the payload. On a cache hit, revoked sessions can appear active until the cache expires. Use `await auth.api.getSession({ headers: request.headers, query: { disableCookieCache: true } })` when a current lookup is required.

### Session placement with secondary storage

Configuring `secondaryStorage` moves session storage there by default. Set `session.storeSessionInDatabase: true` to also persist sessions in the primary database. Set `session.preserveSessionInDatabase: true` to retain those database records after revocation clears the secondary store.

### Stateless cache renewal and invalidation

In cookie-only deployments, `session.cookieCache.refreshCache: true` renews the cached session when roughly 20% of its lifetime remains. Use `refreshCache: { updateAge: 60 }` to renew with 60 seconds remaining. Bump `session.cookieCache.version` to invalidate cookies issued under the previous version.

### Decrypted OAuth account cookie

With account-cookie storage enabled, read the decrypted payload using `await getAccountCookie(ctx)` inside an auth hook or middleware. Import the helper from `better-auth/cookies`. Storage defaults to enabled when no database is configured.

## Session persistence, refresh, and revocation

### Session persistence at sign-up (1.3.0)

`signUp` accepts `rememberMe` to control session persistence when creating an account.

### Updating additional session fields (1.5-guide)

Update custom session fields through `/update-session` without signing in again. For a session with a configured `theme` field, call `await authClient.updateSession({ theme: "dark" })`. The endpoint also syncs updates to secondary storage.

### Deferred session refresh (1.5-guide)

Use `deferSessionRefresh` for read-replica setups or `setShouldSkipSessionRefresh` to skip refresh for an individual request. Plugins reading sessions directly from secondary storage must account for the removal of the stored `id` field.

### Session freshness starts at creation

`session.freshAge` now measures time from the session's `createdAt`. When that window expires, actions that require a fresh session can prompt for a new sign-in even if the session has been refreshed regularly.

### Deferred session refresh responses

With deferred refresh enabled, `GET /get-session` returns `needsRefresh: true` when the session needs a write. The built-in client follows up with a POST so the GET can run against a read replica.

### Custom session response inference

Pass the auth options as the second argument to `customSession` to infer fields from other plugins in its callback. The callback runs on every session fetch, including cache hits. Use `customSessionClient<typeof auth>()` for the resulting client type, and pass `{ shouldMutateListDeviceSessionsEndpoint: true }` as the third server argument to shape the multi-session device list too.

### Session revocation across stores (2026-11-better-auth-release-notes)

As of 1.7.18, bulk revocation with `secondaryStorage` and `storeSessionInDatabase` covers sessions absent from the cached list and those created during revocation, with an exception for sessions created by a `session.delete.after` hook. In 1.7.28, revocation fails if the targeted session survives or if a bulk operation cannot clear the cached sessions. [Store checks](https://github.com/better-auth/better-auth/pull/12198) · [Concurrent sessions](https://github.com/better-auth/better-auth/pull/12259) · [Revocation failures](https://github.com/better-auth/better-auth/pull/12858)

## Client session behavior

### Client fetch controls

Set `disableDefaultFetchPlugins: true` on `createAuthClient` to turn off behavior such as automatic browser redirects. Pass `{ disableSignal: true }` as a call's second argument or its `fetchOptions` to suppress the automatic session-hook update, as in `await authClient.updateUser({ name: "Ada" }, { disableSignal: true })`.

### Client session revalidation

Configure `createAuthClient({ sessionOptions: { refetchInterval: 30, refetchOnWindowFocus: true, refetchWhenOffline: false } })` to control session polling and revalidation. By default, polling is off (`0` seconds), refetching on focus is on, and refetching while offline is off.

### Vanilla session subscriptions

With the vanilla client from `better-auth/client`, subscribe to the session store directly with `authClient.useSession.subscribe(({ data }) => renderSession(data))`.

## Dynamic URLs, cookies, and origins

### Request-derived base URLs (1.5-guide)

Pass an object as `baseURL` to resolve the auth URL from the request host. `allowedHosts` accepts wildcard patterns, `fallback` supplies a fixed URL, and `protocol: "auto"` derives the scheme. When the client has no explicit `baseURL`, it can also fall back to `VERCEL_URL` or `NEXTAUTH_URL`.

```ts
import { betterAuth } from "better-auth";

const auth = betterAuth({
  baseURL: {
    allowedHosts: ["example.com", "preview-*.example.com"],
    fallback: "https://example.com",
    protocol: "auto",
  },
});
```

### Cookie scope with dynamic hosts

Dynamic `baseURL.allowedHosts` entries also become trusted origins. With `advanced.crossSubDomainCookies.enabled: true` and no explicit `domain`, the resolved request hostname becomes the cookie domain. Set `domain: "example.com"` to share a cookie between sibling hosts such as `auth.example.com` and `app.example.com`.

### Cookie security with dynamic protocols

For a dynamic base URL, a fixed `protocol: "https"` or `"http"` determines the cookie's `Secure` flag. With `"auto"`, the flag follows `NODE_ENV === "production"`. Override it with `advanced.useSecureCookies`.

### Base URL paths and forwarded headers

A path embedded in `baseURL` takes precedence over `basePath`. With neither a configured nor an environment-provided base URL, `advanced.trustedProxyHeaders: true` lets `X-Forwarded-Host` and `X-Forwarded-Proto` determine the origin used for callbacks and verification links. The request origin is the fallback. Enable this only behind a proxy that controls both headers.

### Trusted-origin callbacks and patterns

`trustedOrigins` can be an async callback. It receives `undefined` at initialization and on direct `auth.api` calls, so return the appropriate default allowlist for those calls. HTTP(S) patterns match the origin, and `https://*.example.com` spans nested subdomains over HTTPS. Custom-scheme entries without wildcards match prefixes, while wildcard patterns are evaluated against the whole URL. `?` matches one character within a path segment, `*` spans zero or more characters within a segment, and `**` can span slashes.

```ts
const auth = betterAuth({
  trustedOrigins: async (request) => {
    const defaults = ["https://app.example.com", "myapp://"];
    if (!request) return defaults;
    return [...defaults, ...(await lookupTrustedOrigins(request))];
  },
});
```

### First-login CSRF checks

On cookieless email sign-in and sign-up, Fetch Metadata blocks cross-site navigations and triggers `Origin` or `Referer` validation for same-site and same-origin requests. Clients without Fetch Metadata are subject to the fallback origin check when cookies are present.

### Scope of the security flags

`advanced.disableCSRFCheck` disables the Fetch Metadata and cookie-origin checks. `advanced.disableOriginCheck` disables redirect URL validation and also disables CSRF protection for compatibility.

### Client IP headers

Set `advanced.ipAddress.ipAddressHeaders` to the header names your trusted proxy writes for IP-based rate limiting and session tracking. The documented default is `X-Forwarded-For`. With no usable header, development and test fall back to `127.0.0.1`.

## Rate limits

### Rate-limit defaults and IPv6 prefixes (1.5-guide)

Sign-in and sign-up default to three requests per 10 seconds. Password reset and OTP default to three per 60 seconds. Requests rejected by the limiter are excluded from its counters, and plugins can define their own rules. Set `advanced.ipAddress.ipv6Subnet` to a prefix length such as `64` to count IPv6 addresses by subnet.

### Rate limits on HTTP requests

The built-in limiter applies to HTTP requests handled by Better Auth. Apply any required limits separately when calling `auth.api` from your own routes. Set `rateLimit.customRules` by auth-relative path, for example `{ "/two-factor/*": async (request) => ({ window: 10, max: 3 }) }`, and read `X-Retry-After` on a 429 for the delay in seconds.

### Shared rate-limit counters

Counters are in memory by default. Use `rateLimit.storage: "secondary-storage"` with a configured shared store, or `storage: "database"` with a migrated `rateLimit` table. A plugin supplies its own rate-limit rules as `rateLimit: [{ pathMatcher: (path) => path === "/my-plugin/action", limit: 10, window: 60 }]`.

### Default rate-limit activation

Rate limiting defaults to enabled in production and disabled in development. The general rule is `max: 100` requests per `window: 10` seconds, with stricter limits on specific endpoints.

## Secret rotation

### Versioned secret rotation (1.5-guide)

Configure `secrets` as an ordered array of `{ version, value }` entries or set `BETTER_AUTH_SECRETS` to comma-separated `version:value` entries. Put the new key first for writes and retain previous keys for decryption during a rollout.

```sh
BETTER_AUTH_SECRETS="2:replace-with-new-secret-of-at-least-32-characters,1:replace-with-previous-secret-value"
```

### Legacy ciphertext during secret rotation

Keep the previous singular `secret` alongside versioned `secrets` during migration if you still need to decrypt ciphertext written before the versioned envelope was introduced. The singular secret serves as the fallback for that legacy data.

## Bearer tokens, handoffs, and device sessions

### One-time session handoff tokens

`oneTimeToken` generates a single-use token attached to the current session, and verification returns that session. `expiresIn` is in minutes and defaults to three, `disableClientRequest: true` limits issuance to server calls, and `storeToken: "hashed"` changes the default plaintext storage.

```ts
import { oneTimeToken } from "better-auth/plugins/one-time-token"

oneTimeToken({ disableClientRequest: true, storeToken: "hashed" })

const { token } = await auth.api.generateOneTimeToken({ headers })
const session = await auth.api.verifyOneTimeToken({ body: { token } })
```

### Bearer session tokens

With `bearer()` enabled, capture the `set-auth-token` response header at sign-in, send that session token as `Authorization: Bearer <token>`, and pass the incoming headers to `auth.api.getSession({ headers })` for lookup. Set `bearer({ requireSignature: true })` to accept only signed tokens.

### Multi-session account switching

Use `authClient.multiSession.listDeviceSessions()` to list the browser's sessions, then pass `{ sessionToken }` to `multiSession.setActive` or `multiSession.revoke`. `signOut()` revokes all tracked sessions and `maximumSessions` defaults to five per device.
