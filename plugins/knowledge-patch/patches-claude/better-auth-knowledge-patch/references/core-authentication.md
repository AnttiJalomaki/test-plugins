# Core Authentication

## Server calls and client behavior

### Response headers from server calls

Pass `returnHeaders: true` to an `auth.api` method to get `{ headers, response }`, with the decoded result in `response`. Pass `asResponse: true` when you need a Fetch `Response`.

```ts
const { headers, response } = await auth.api.getSession({
  headers: request.headers,
  returnHeaders: true,
});
const cookies = headers.getSetCookie();
```

### Client fetch controls

Set `disableDefaultFetchPlugins: true` on `createAuthClient` to turn off behavior such as automatic browser redirects. Pass `{ disableSignal: true }` as a call's second argument or its `fetchOptions` to suppress the automatic session-hook update, as in `await authClient.updateUser({ name: "Ada" }, { disableSignal: true })`.

### Vanilla session subscriptions

With the vanilla client from `better-auth/client`, subscribe to the session store directly with `authClient.useSession.subscribe(({ data }) => renderSession(data))`.

## Email sign-up, verification, and password recovery

### Email and password flow changes

_Source: `1.5-guide`._

Email sign-in and sign-up accept form data in addition to JSON. With required email verification, sign-up conceals existing accounts. Use `customSyntheticUser` to include plugin fields in the synthetic response. `/change-email` returns `{ status: true }` on the enumeration-protected path, so the response cannot confirm that a verification message was sent.

### Duplicate email sign-ups

`emailAndPassword.autoSignIn: false` also enables the indistinguishable `200` response for duplicate sign-ups. On this path, `onExistingUserSignUp({ user }, request)` can notify the account owner, and the synthetic response should match the database field order.

```ts
// Inside emailAndPassword, with the admin plugin enabled
customSyntheticUser: ({ coreFields, additionalFields, id }) => ({
  ...coreFields,
  role: "user",
  banned: false,
  banReason: null,
  banExpires: null,
  ...additionalFields,
  id,
})
```

### Verification email at signup

`emailVerification.sendOnSignUp` has three states. `true` sends at signup, `false` suppresses the signup message, and the default `undefined` follows `emailAndPassword.requireEmailVerification`. Set `emailVerification.expiresIn` in seconds to override the one-hour token lifetime.

### Verification for social and password sign-in

`emailVerification.sendOnSignIn: true` can resend verification on a blocked password sign-in when required verification and a mail callback are configured. With `sendOnSignUp: true`, a social provider that reports an unverified email can trigger verification mail while still allowing sign-in.

### Verification error responses

An invalid email verification link redirects to its `callbackURL` with `?error=invalid_token`. A password sign-in blocked by required email verification returns HTTP `403`.

### Verification email errors during sign-up

_Source: `2026-11-better-auth-release-notes`._

As of 1.7.21, a thrown `sendVerificationEmail` error is logged and sign-up succeeds. To reject a sign-up, enforce the condition in `databaseHooks.user.create.before`. [Sign-up and email delivery](https://github.com/better-auth/better-auth/pull/12052)

### Immediate email changes for unverified users

Set `user.changeEmail.updateEmailWithoutVerification: true` only if users whose current email is unverified should be able to change it immediately.

### Password reset redirects and sessions

Pass `redirectTo` to `requestPasswordReset({ email, redirectTo })`. On that page, pass the `token` query parameter to `resetPassword({ newPassword, token })`, or handle `?error=INVALID_TOKEN` if the reset link was invalid or expired.

Under `emailAndPassword`, `resetPasswordTokenExpiresIn` defaults to 3,600 seconds, `revokeSessionsOnPasswordReset: true` opts in to session revocation, and `onPasswordReset({ user }, request)` runs after a successful reset.

### Password reset retries and session revocation

_Source: `2026-10-better-auth-release-notes`._

In 1.7.8, password reset links and OTPs survive a failed password save. If database session revocation fails during a password reset or change, the new password is rolled back. [Reset credential consumption](https://github.com/better-auth/better-auth/pull/11646) · [Password rollback](https://github.com/better-auth/better-auth/pull/11626)

### Server-side password verification

_Source: `1.5.0`._

Use `verifyPassword` on the server to check the signed-in user's password before a sensitive operation.

### Password length enforcement

_Source: `2026-09-better-auth-release-notes`._

In 1.7.6, a password longer than `maxPasswordLength` returns `PASSWORD_TOO_LONG` before hashing or verification, including when a user signs in.

### Password-compromise checks in custom flows

_Source: `2026-09-better-auth-release-notes`._

Use the server-side `isPasswordCompromised` helper to check a password against Have I Been Pwned in a custom flow. [Helper details](https://github.com/better-auth/better-auth/pull/11147)

## Account linking and deletion

### Account linking without email

_Source: `1.3.0`._

Account linking can proceed when the provider omits the email address.

### Linking and unlinking credentials

Use `authClient.linkSocial({ provider: "google", idToken: { token } })` for providers that support direct ID-token verification. To add a password credential for a signed-in social user, call `auth.api.setPassword({ headers: request.headers, body: { newPassword } })` on the server. `unlinkAccount({ providerId, accountId })` can target a specific provider account and preserves the last login method unless `account.accountLinking.allowUnlinkingAll` is enabled.

### Account deletion confirmation

With `user.deleteUser.sendDeleteAccountVerification` configured, the emailed deletion URL still requires a session for the account being deleted. A custom confirmation page can complete deletion with `await authClient.deleteUser({ token })` while that user is signed in.

### Failed user deletion

_Source: `2026-11-better-auth-release-notes`._

In 1.7.28, deletion returns `FAILED_TO_DELETE_USER` if a hook vetoes the delete or the database skips it. Check the result before treating the user as deleted. [Deletion result](https://github.com/better-auth/better-auth/pull/12858)

## Social sign-in and profile configuration

### Built-in social providers

_Source: `1.3.0`._

Use `notion`, `slack`, `linear`, or `faceit` as keys under `socialProviders`.

### OAuth provider and account-linking options

_Source: `1.5-guide`._

Railway is available as a social provider. Social-provider configuration can be asynchronous. Trusted providers can be resolved by a callback, and email matching during social account linking is case-insensitive.

### Social-provider profile callbacks

`getUserInfo(tokens)` returns `{ user, data }`, where `user` is the normalized profile and `data` can carry the original provider payload. Declare custom fields populated by `mapProfileToUser` in `user.additionalFields`, including for stateless setups, and set `overrideUserInfoOnSignIn: true` when existing profiles should be refreshed at sign-in.

### Social sign-in account fields

_Source: `2026-11-better-auth-release-notes`._

In 1.7.26, configure `getAccountFields` on a social provider to store custom values on the provider account during sign-in. [Account field option](https://github.com/better-auth/better-auth/pull/12734)

### Explicit social sign-up

With a provider's `disableImplicitSignUp: true`, ordinary sign-in only admits existing users. Use `await authClient.signIn.social({ provider: "google", requestSignUp: true })` on the explicit registration path.

### Sign-up policy for social ID tokens

_Source: `2026-09-better-auth-release-notes`._

As of 1.7.7, sign-in with a provider ID token honors the provider's `disableSignUp` option.

### Provider client IDs required for ID-token sign-in

_Source: `2026-10-better-auth-release-notes`._

Before upgrading to 1.7.12, configure the provider's `clientId` with the IDs of all apps that use ID-token sign-in. The provider needs these IDs to verify the audience. OIDC SSO also requires a configured client ID and ID tokens with both `exp` and `iat`. [Social sign-in requirements](https://github.com/better-auth/better-auth/pull/11931) · [OIDC SSO requirements](https://github.com/better-auth/better-auth/pull/11935)

### Application data in OAuth state

_Source: `1.4.0`._

Pass `additionalData` when starting social sign-in. Read the data in server hooks, middleware, or endpoints with `getOAuthState<T>()` from `better-auth/api`.

```ts
await authClient.signIn.social({
  provider: "google",
  additionalData: { referralCode: "ABC123" },
})
```

On the server, call `await getOAuthState<{ referralCode: string }>()` to retrieve it.

### GitHub email access

Request the `user:email` scope for a GitHub OAuth app. For a GitHub App, set **Permissions and Events → Account Permissions → Email Addresses** to **Read-only** to avoid `email_not_found`.

### Incremental Google scopes

On Better Auth 1.2.7 or later, a signed-in user can request more scopes for an already linked Google account. The OAuth flow saves the granted scopes on the account.

```ts
await authClient.linkSocial({
  provider: "google",
  scopes: ["https://www.googleapis.com/auth/drive.file"],
});
```

### Apple web and native sign-in

Add `https://appleid.apple.com` to `trustedOrigins` and use the registered Services ID for `socialProviders.apple.clientId` on the web. Set `socialProviders.apple.appBundleIdentifier` to the native iOS bundle ID when accepting native ID tokens so their `aud` claim validates.

### Discord bot permissions

When the Discord authorization request includes the `bot` scope, set `socialProviders.discord.permissions` to a numeric permission bitmask, for example `2048 | 16384` for Send Messages and Embed Links.

### Twitter email access

Request the `user.email` scope in the Twitter app to retrieve email addresses through API v2.

### Cloudflare social sign-in

_Source: `2026-09-better-auth-release-notes`._

Cloudflare is a built-in social provider in 1.7.3 and supports client-secret authentication and PKCE. [Provider configuration](https://github.com/better-auth/better-auth/pull/9908)

### Cloudflare OAuth token endpoint authentication

_Source: `2026-10-better-auth-release-notes`._

In 1.7.13, move the value of the Cloudflare provider's `tokenEndpointAuthMethod` into `tokenEndpointAuth: { method }`. The old option is deprecated and continues to work. [Cloudflare provider options](https://github.com/better-auth/better-auth/pull/11997)

### Vercel OAuth token endpoint authentication

_Source: `2026-10-better-auth-release-notes`._

In 1.7.13, the built-in Vercel provider supports token endpoint authentication with dynamic OIDC tokens and private-key JWT client assertions while retaining its normal sign-in flow. [Vercel provider options](https://github.com/better-auth/better-auth/pull/11948)

### Kakao native ID tokens

_Source: `2026-11-better-auth-release-notes`._

In 1.7.26, pass an ID token from Kakao's native SDK to `await authClient.signIn.social({ provider: "kakao", idToken: { token } })`. [Kakao ID-token support](https://github.com/better-auth/better-auth/pull/12316)

## Generic OAuth and token requests

### Generic OAuth provider presets

_Source: `1.4.0`._

Register preset helpers in `genericOAuth({ config: [...] })`. For example, import `keycloak` from `better-auth/plugins/generic-oauth` and pass `keycloak({ clientId, clientSecret, issuer })` as a config entry.

### Manual Generic OAuth configuration

A `genericOAuth` config entry can use an OIDC `discoveryUrl` or specify `authorizationUrl`, `tokenUrl`, and `scopes` explicitly. With `genericOAuthClient()` from `better-auth/client/plugins` registered, start the flow with `await authClient.signIn.oauth2({ providerId: "my-provider", callbackURL: "/dashboard" })`, using the same `providerId` as the server entry.

### OAuth token options

_Source: `1.3.0`._

Generic OAuth supports extra query parameters on the token URL and configurable OAuth token encryption. OAuth2 token responses can include `refresh_token_expires_in`.

### Custom OAuth token endpoint authentication

_Source: `2026-09-better-auth-release-notes`._

Core OAuth providers can supply a custom token endpoint authentication strategy when a provider requires nonstandard request parameters. [Strategy support](https://github.com/better-auth/better-auth/pull/11101)

### Generic OAuth discovery and refresh headers

_Source: `2026-11-better-auth-release-notes`._

In 1.7.21, `discoveryHeaders` also go to same-origin `jwks_uri` endpoints, and discovery redirects must stay on the `discoveryUrl` origin. Configure `discoveryUrl` with the final URL if a deployment redirects across origins. Refreshes also send `authorizationHeaders`, and `refreshAccessToken` and `refreshAccessTokenRequest` accept an optional `headers` input. [Discovery headers](https://github.com/better-auth/better-auth/pull/12179) · [Refresh headers](https://github.com/better-auth/better-auth/pull/12401)
