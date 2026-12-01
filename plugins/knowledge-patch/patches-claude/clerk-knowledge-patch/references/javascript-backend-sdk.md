# JavaScript Backend SDK

## Request authentication and middleware

### Session verification deprecation

`clerkClient.sessions.verifySession(sessionId, token)` is deprecated. Verify requests with `authenticateRequest()` or verify the session JWT directly.

### Request authentication state

`authenticateRequest()` now exposes `isAuthenticated` and deprecates `isSignedIn`. The returned state includes `status` (`signed-in`, `signed-out`, or `handshake`), diagnostic `reason` and `headers`, and `toAuth()` to obtain the `Auth` object.

### Backend Auth for machine tokens

Discriminate backend `Auth` by `tokenType`. Handle `session_token` as a user session and handle `api_key`, `oauth_token`, and `m2m_token` using the machine-auth shape and its `scopes`.

### Token-specific protection in Next.js

Use `await auth.protect({ token: 'api_key' })` to require an API key, or pass an array of token types or `'any'` to accept multiple types. For a non-document request with missing or invalid authentication, protection returns HTTP 404 when requiring a session token and HTTP 401 when requiring a machine token. To build a custom response, use `await auth({ acceptsToken: ['session_token', 'api_key'] })` and check `isAuthenticated`.

### Per-request middleware keys

Pass a request-dependent options callback to `clerkMiddleware(handler, req => tenantOptions(req.nextUrl.host))` to supply `publishableKey`, `secretKey`, `signInUrl`, and `signUpUrl` to server helpers. When supplying `secretKey` in middleware options, set `CLERK_ENCRYPTION_KEY` to a random 32-byte value generated with a command such as `openssl rand --hex 32`. Otherwise the encryption key defaults to `CLERK_SECRET_KEY`.

### Forwarded protocol for request authentication

Behind a reverse proxy, pass the original protocol through `X-Forwarded-Proto` or `CloudFront-Forwarded-Proto`. The SDK uses the forwarded request information to determine the auth state and whether a handshake is needed.

### Frontend API proxy in Next.js

Set `frontendApiProxy.enabled` in `proxy.ts` and include the proxy path in the middleware matcher. App Router applications can use a catch-all route with `createFrontendApiProxyHandlers()`, which returns `GET`, `POST`, `PUT`, `DELETE`, and `PATCH`, or call `clerkFrontendApiProxy(request)` inside an individual handler.

```ts
import { clerkMiddleware } from '@clerk/nextjs/server'

export default clerkMiddleware({
  frontendApiProxy: { enabled: true, path: '/custom-clerk-proxy' },
})
export const config = { matcher: ['/custom-clerk-proxy(.*)'] }
```

## Machine and provider tokens

### M2M token creation and verification

`clerkClient.m2m.createToken()` defaults to an opaque token with no expiry. Pass `tokenFormat: 'jwt'` for local verification, `secondsUntilExpiration` for a bounded lifetime, and `claims` to add payload claims. Both creation and the Backend API verification call, `clerkClient.m2m.verify({ token })`, use the machine secret from the environment or an explicit `machineSecretKey` option.

```ts
const issued = await clerkClient.m2m.createToken({
  tokenFormat: 'jwt',
  secondsUntilExpiration: 300,
  claims: { service: 'reporting' },
})
```

### M2M token revocation and Dashboard issuance

JWT M2M tokens remain valid until expiry, so issue opaque tokens when you need immediate revocation. To issue a JWT in the Dashboard, select the machine under **Machines**, choose **Generate token**, and enable **Generate token as JWT**.

### Social-provider token retrieval

On the server, call `client.users.getUserOauthAccessToken(userId, provider)` and read the token from `response.data[0]?.token`.

## User administration and imports

### User list filters

`getUserList()` accepts up to 100 entries each in `userId`, `externalId`, and `organizationId`, with `+` and `-` prefixes for inclusion and exclusion. The JavaScript sign-in range filters `lastSignInAtAfter` and `lastSignInAtBefore` take Unix milliseconds.

```ts
const { data, totalCount } = await clerkClient.users.getUserList({
  organizationId: ['+org_123', '-org_456'],
  lastSignInAtAfter: Date.now() - 7 * 24 * 60 * 60 * 1000,
  orderBy: '-last_sign_in_at',
})
```

### Identifiers on backend-created users

When calling `users.createUser()`, supply every required field and use only fields enabled in the instance's user settings. The method automatically verifies supplied email addresses and phone numbers and makes the first of each array primary. The endpoint allows 100 creation requests per 10 seconds in development and 1,000 per 10 seconds in production.

### Password imports

Pass `passwordDigest` and `passwordHasher` to import an existing hash. For plaintext migration, `skipPasswordChecks: true` skips password validation, and `skipPasswordRequirement: true` allows creation without a password when another sign-in method is available.

- `awscognito` takes `awscognito#<userpoolid>#<clientid>#<identifier>`.
- `scrypt_firebase` takes `<hash>$<salt>$<signer key>$<salt separator>$<rounds>$<memory cost>`. The hash and salt are per-user values, and the remaining values come from the project.
- `pbkdf2_sha256` takes `pbkdf2_sha256$<iterations>$<salt>$<hash>`, with base64 salt and hash. `pbkdf2_sha256_django` uses that same digest prefix and an unencoded salt.
- `bcrypt_sha256_django` takes the exported `bcrypt_sha256$$<algorithm version>$<cost>$<salt & hash>` digest.
- Imported `md5`, `md5_salted`, `sha256`, `sha256_salted`, and `sha512_symfony` hashes are upgraded to bcrypt after the first successful password sign-in.

### MFA credential imports

When the corresponding methods are enabled on the instance, supply `totpSecret` and `backupCodes` to `users.createUser()` to preserve a user's MFA enrollment. TOTP requires SHA-1, a 30-second period, and six digits. Backup codes can be plaintext or bcrypt digests.

### Primary identifiers on user updates

Set `primaryEmailAddressID`, `primaryPhoneNumberID`, or `primaryWeb3WalletID` in `users.updateUser(userId, params)` to select an existing verified identifier on that user. Pass `notifyPrimaryEmailAddressChanged: true` to notify the user of a primary email change. The default is silent.

### Session revocation during password updates

Use `await clerkClient.users.updateUser(userId, { password, signOutOfOtherSessions: true })` to sign the user out of all active sessions after changing their password. The sign-out flag requires the `password` parameter.

### Per-user organization creation

Use `users.updateUser(userId, { createOrganizationEnabled: true, createOrganizationsLimit: 0 })` to enable the user to create organizations through the Frontend API without a per-user limit. A positive integer sets the number of organizations the user can create.

### Deep user metadata updates

`users.updateUser()` replaces supplied public or private metadata. Use `users.updateUserMetadata()` to merge nested objects and set a key to `null` to delete it at any depth.

```ts
await clerkClient.users.updateUserMetadata(userId, {
  privateMetadata: { preferences: { oldSetting: null } },
})
```

## Session and template claims

### Scoped subscription claims

In v2 session tokens, `pla` uses `u:<plan-slug>` for a personal plan and `o:<plan-slug>` when an organization is active. The feature entries in `fea` use the same `u:` and `o:` scope prefixes.

### JWT template defaults and reserved claims

JWT templates default to a 60-second lifetime and 5 seconds of allowed clock skew, which is subtracted from issuance time for `nbf`. The template's automatic claims (`azp`, `exp`, `iat`, `iss`, `jti`, `nbf`, and `sub`) are reserved. To include `sid`, `v`, `pla`, or `fea`, customize the session token.
