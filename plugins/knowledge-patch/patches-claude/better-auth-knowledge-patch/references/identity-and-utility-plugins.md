# Identity and Utility Plugins

## API keys

### API key creation and verification

_Source: `1.3.0`._

Set `requireName: true` to make the name mandatory at key creation. `verifyKey` supports async functions.

### Organization-owned keys and configuration routing

_Source: `1.5-guide`._

Pass an array to `apiKey` to define multiple configurations. Select one with `body.configId` at creation and provide `body.organizationId` for an organization-owned key. The list endpoint supports pagination.

```ts
import { betterAuth } from "better-auth";
import { apiKey } from "@better-auth/api-key";

const auth = betterAuth({
  plugins: [apiKey([
    { configId: "user-keys", prefix: "usr_" },
    { configId: "org-keys", prefix: "org_", references: "organization" },
  ])],
});
await auth.api.createApiKey({
  body: { configId: "org-keys", organizationId: "org_123" },
});
```

### API key organization permissions

Organization membership and an appropriate `apiKey` permission are required for key administration. Owners receive all actions by default, and other roles need explicit `create`, `read` for both get and list, `update`, or `delete` grants in their organization role.

### API key configuration lookup

To use the matching storage backend for a named configuration, pass its `configId` in `query` for get and list or in `body` for update, delete, and verify. Pass plugin-wide options such as `schema` as the second argument to `apiKey(configs, options)`.

### API keys in secondary storage

_Source: `1.4.0`._

Configure `secondaryStorage` on the auth instance, then register `apiKey({ storage: "secondary-storage" })` to use that store for API keys.

### API key secondary storage fallback

With `fallbackToDatabase: true`, a lookup that misses in secondary storage reads from the database and fills the cache, while writes update both stores. Use `customStorage: { get, set, delete }` to override the global secondary store for that key configuration.

```ts
apiKey({ storage: "secondary-storage", fallbackToDatabase: true })
```

### API key sessions

_Source: `1.4.0`._

API-key mock sessions are disabled by default. Explicitly enable session support in the API Key plugin configuration if your application relies on those sessions.

`enableSessionForAPIKeys` applies only to user-owned keys and looks for `x-api-key` by default, with extraction configurable through `apiKeyHeaders` or `customAPIKeyGetter(ctx)`. Calling both `verifyApiKey` and key-backed `getSession` for one request counts twice against the key's rate limit.

### API key lifetime and refill units

Pass key-level `expiresIn` in seconds, `keyExpiration.defaultExpiresIn` in milliseconds, and `keyExpiration.minExpiresIn` and `maxExpiresIn` in days. `remaining: null` allows unlimited usage, and with both `refillInterval` in milliseconds and `refillAmount` set, the first use after the interval resets the remaining count to the refill amount.

### API key deferred counter writes

Set `deferUpdates: true` alongside `advanced.backgroundTasks.handler` to persist rate-limit counters, timestamps, and remaining counts after responding. The response can reflect changes before the backing store sees them.

### API key generator and validator contracts

`customKeyGenerator` receives `{ length, prefix }`, and a generator that uses its own length must set `defaultKeyLength` to that length. `customAPIKeyValidator({ ctx, key })` can reject a key early, while accepted keys still need a matching stored key.

## Passkeys and WebAuthn

### Passkey plugin package

_Source: `1.4.0`._

Install `@better-auth/passkey` and switch your passkey imports to the standalone package.

### Passkey registration before sign-in

Set `registration.requireSession` to `false` to let users register a passkey before they have a session. In `registration.resolveUser`, validate the onboarding context, then create or load the user and return their `id` and `name`.

```ts
import { passkey } from "@better-auth/passkey";
import { resolveOnboardingUser } from "./onboarding";

const passkeyPlugin = passkey({
  registration: {
    requireSession: false,
    resolveUser: async ({ ctx, context }) => {
      const user = await resolveOnboardingUser({ ctx, context });
      return { id: user.id, name: user.email };
    },
  },
});
```

For passkey-first onboarding, pass the same opaque `context` used for registration options to `authClient.passkey.addPasskey({ name: "Primary passkey", context })` so `registration.resolveUser` can resolve the user during verification.

### WebAuthn extensions and client responses

The passkey plugin accepts server-defined WebAuthn extensions for both registration and authentication. For example, registration can request `credProps`.

Both `passkey.addPasskey` and `signIn.passkey` return errors in the result even with `throw: true`. Pass `extensions` to supply WebAuthn client inputs and `returnWebAuthnResponse: true` to read `result.webauthn?.clientExtensionResults`.

### Passkey conditional UI

Start `authClient.signIn.passkey({ autoFill: true })` when the sign-in form mounts on a browser that supports conditional mediation. Include at least one input where `webauthn` is the last autocomplete token.

```html
<input name="username" autocomplete="username webauthn">
```

### Passkey origin configuration

_Source: `2026-11-better-auth-release-notes`._

Since 1.7.16, passkey verification takes the expected WebAuthn origin from server configuration, and `userVerification: "required"` applies to registration and authentication. In 1.7.21, when a wildcard in `baseURL.allowedHosts` covers `rpID`, use an explicit `origin` or supply exact origins through `trustedOrigins`. For dynamic tenants, return their exact origins from a `trustedOrigins` callback that checks tenant records. [Origin and verification requirements](https://github.com/better-auth/better-auth/pull/12198) · [Exact trusted origins](https://github.com/better-auth/better-auth/pull/12388)

## Two-factor authentication

### Two-factor setup URI

_Source: `1.3.0`._

Two-factor setup can generate the URI before 2FA is enabled.

### Two-factor enrollment for passwordless accounts

Set `twoFactor({ allowPasswordless: true })` to let users without a credential account manage 2FA without a password. `twoFactor.enable` returns `totpURI` and `backupCodes`, and sets `twoFactorEnabled` after TOTP verification unless `skipVerificationOnEnable: true` enables it immediately.

### Two-factor sign-in continuation

`twoFactorClient({ twoFactorPage: "/two-factor" })` performs a full-page redirect on `twoFactorRedirect`, and `onTwoFactorRedirect` supports in-app navigation. For `auth.api.signInEmail`, narrow the response with `"twoFactorRedirect" in response` and forward the cookies from the sign-in response to the next server-side 2FA call.

### Two-factor OTP delivery

Configure `otpOptions.sendOTP({ user, otp }, ctx)` for delivered codes and `otpOptions.storeOTP` for their storage format (plain by default, with encryption and hashing available). Set `otpOptions.period` in minutes (default 3) and `totpOptions.period` in seconds (default 30).

### Two-factor backup codes

Regenerating codes replaces the previous set, and `verifyBackupCode({ code, disableSession: true })` consumes a code without setting the session cookie. Retrieve existing codes with server-only `auth.api.viewBackupCodes({ body: { userId } })` after checking session freshness.

### Two-factor trusted devices

Passing `trustDevice: true` to `verifyTotp` or `verifyOtp` remembers the device for 30 days by default and renews that window on successful sign-in.

### TOTP re-enrollment

_Source: `2026-09-better-auth-release-notes`._

Starting in 1.7.3, re-enrollment preserves the active authenticator and its backup codes.

### Import Base32 TOTP secrets

_Source: `2026-10-better-auth-release-notes`._

Starting in 1.7.14, store an imported authenticator secret in the two-factor TOTP record as `base32:<secret>`, with the original Base32 value after the prefix. [TOTP import format](https://github.com/better-auth/better-auth/pull/12031)

## OTP configuration and email codes

### OTP and two-factor configuration

_Source: `1.5-guide`._

The email-OTP plugin's sign-in accepts name, image, and additional fields. The phone-number plugin accepts extra user data in `signUpOnVerification`. Configure `twoFactorCookieMaxAge` for the two-factor cookie lifetime. Trusted-device expiry is enforced server-side.

### Email OTP with sign-up disabled

_Source: `1.5.0`._

When the email-OTP plugin has sign-up disabled, the OTP request no longer reveals whether the address belongs to an existing account.

### Email OTP purposes and password reset

Send `emailOtp.sendVerificationOtp({ email, type })` with `"sign-in"` for `signIn.emailOtp({ email, otp })` or `"email-verification"` for `emailOtp.verifyEmail({ email, otp })`. For recovery, `emailOtp.requestPasswordReset({ email })` sends a `"forget-password"` code for `emailOtp.resetPassword({ email, otp, password })`, with `emailOtp.checkVerificationOtp({ email, otp, type })` available as a preliminary check.

### Replacing email verification links

Set `emailOTP({ overrideDefaultEmailVerification: true, sendVerificationOTP })` to use codes when standard email verification is triggered. `sendVerificationOnSignUp` separately controls sending a code on sign-up and defaults to `false`.

### Email-address change codes

After configuring `emailOTP({ sendVerificationOTP, changeEmail: { enabled: true } })`, call `emailOtp.requestEmailChange({ newEmail })` in a signed-in session and submit the new address's code with `emailOtp.changeEmail({ newEmail, otp })`. With `changeEmail.verifyCurrentEmail` enabled, first send an `"email-verification"` code to the current address and pass it as `otp` to `requestEmailChange`.

### Email OTP resends

`resendStrategy: "reuse"` resends an active, recoverable code and extends its expiry. The plugin generates a new code with the default `"rotate"` strategy, or when the previous code is hashed or its attempts are exhausted.

### Email OTP storage and limits

`storeOTP` defaults to `"plain"` and accepts `"encrypted"`, `"hashed"`, `{ encrypt, decrypt }`, or `{ hash }`. By default codes have six digits and expire after 300 seconds, and exceeding `allowedAttempts` (default 3) returns `TOO_MANY_ATTEMPTS`.

### Email OTP as a last login method

_Source: `2026-09-better-auth-release-notes`._

The last login method plugin records email OTP sign-ins starting in 1.7.3.

## Phone verification and recovery

### Phone number assignment and admin permissions

_Source: `2026-11-better-auth-release-notes`._

In 1.7.16, sign-up and sign-in reject a `phoneNumber` input, and social profiles cannot populate an unverified number. Use the phone verification flow for user-driven updates and add `set-phone` to the `user` statements and relevant roles in custom access control for admin updates. [Phone number controls](https://github.com/better-auth/better-auth/pull/12198)

### Phone verification as sign-in or account update

After `phoneNumber.sendOtp({ phoneNumber })`, `phoneNumber.verify({ phoneNumber, code })` creates a session by default, accepts `disableSession: true` for verification alone, and accepts `updatePhoneNumber: true` to change the signed-in user's number. To create accounts on verification, provide `signUpOnVerification.getTempEmail(phoneNumber)` and optionally `getTempName(phoneNumber)`.

### Phone password sign-in and recovery

With `requireVerification: true`, phone-and-password sign-in for an unverified number triggers an OTP and returns `401 PHONE_NUMBER_NOT_VERIFIED`. For recovery, configure `sendPasswordResetOTP`, then call `phoneNumber.requestPasswordReset({ phoneNumber })` and `phoneNumber.resetPassword({ phoneNumber, otp, newPassword })`.

### Phone OTP verification limits

The built-in verifier deletes the OTP and returns `403` when `allowedAttempts` (default 3) is exceeded, so the user must request a new code. Supply `verifyOTP({ phoneNumber, code }, ctx)` returning a boolean or promise to replace the built-in verification logic with a provider.

### Custom phone OTP verification during password reset

_Source: `2026-10-better-auth-release-notes`._

The phone-number plugin invokes the configured `verifyOTP` callback for password resets starting in 1.7.8. [Phone reset verification](https://github.com/better-auth/better-auth/pull/10698)

## Magic links

### Magic-link metadata and verification

`signIn.magicLink` forwards `metadata` to `sendMagicLink` and supports distinct `newUserCallbackURL` and `errorCallbackURL` destinations. With a custom emailed URL, call `authClient.magicLink.verify({ query: { token } })` for a session response, or add `callbackURL` to redirect on success.

### Magic-link token storage and verification attempts

_Source: `1.5.0`._

Set `allowedAttempts` on the magic-link plugin to limit how many verification attempts a link allows.

```ts
magicLink({ ...magicLinkOptions, allowedAttempts: 1 });
```

`storeToken` defaults to `"plain"`. Set `"hashed"` or supply `{ type: "custom-hasher", hash }` to hash the stored token. Links expire after `expiresIn` seconds (default 300), and exhausting verification attempts deletes the token and redirects with `error=ATTEMPTS_EXCEEDED`.

## Usernames and anonymous accounts

### Username sign-in redirects

_Source: `1.3.0`._

`signInUsername` accepts `callbackURL`.

### Username normalization and validation

`signUp.email` and `updateUser` accept `username`, which defaults to 3–30 alphanumeric, underscore, or dot characters and is stored in lowercase while an omitted `displayUsername` takes the original casing. Set `validationOrder.username` or `validationOrder.displayUsername` to `"post-normalization"` to apply the validator after `usernameNormalization` or `displayUsernameNormalization`, respectively.

### Username availability endpoint

Add `"/is-username-available"` to the top-level `disabledPaths` to disable public availability checks.

### Anonymous account conversion and deletion

_Source: `1.5.0`._

The anonymous plugin exposes an endpoint for deleting the current anonymous user, so a guest can remove their account when ending a guest session.

When a signed-in guest signs in or signs up with another method, use `anonymous({ onLinkAccount: async ({ anonymousUser, newUser }) => { /* move guest data */ } })` to transfer app data before the guest record is deleted. Set `disableDeleteAnonymousUser: true` to preserve that record after linking and disable guest self-deletion.

### Anonymous email addresses

Generated addresses default to `temp@{id}.com`, or `temp-{id}@example.com` with `emailDomainName: "example.com"`. A sync or async `generateRandomEmail` overrides the domain option and must return a unique, valid address.

## Administration

### Admin user creation without a password

_Source: `1.5.0`._

Omit `password` when creating a user through the admin plugin if the account does not need a password credential at creation.

### Admin user queries

`admin.listUsers` defaults to 100 rows and returns `{ users, total, limit, offset }`, with `total` counting users after search and filters. Search `email` or `name` with `searchField` and `searchOperator`, and apply an additional filter with `filterField`, `filterValue`, and `filterOperator`.

```ts
const { data } = await authClient.admin.listUsers({
  query: { limit: 10, offset: 10, filterField: "banned", filterValue: false, filterOperator: "eq" },
});
```

### Admin role configuration

`adminUserIds` grants all admin operations to the listed users. Custom roles get their actions from `ac` and `roles` independently of `adminRoles`, and redefining a built-in role replaces its grants unless they are merged from `better-auth/plugins/admin/access`.

### Admin permission checks

Use `authClient.admin.hasPermission({ permissions: { user: ["ban"] } })` for a server-backed user check, or pass `role` to `auth.api.userHasPermission` to check that role on the server. `authClient.admin.checkRolePermission({ role: "admin", permissions: { user: ["ban"] } })` checks the configured role's grants synchronously on the client.

### Admin impersonation

Use `user: ["impersonate-admins", ...adminAc.statements.user]` in a role based on the built-in admin grants to allow impersonating admins, replacing the deprecated `allowImpersonatingAdmins` option. Impersonation ends when the browser session closes or after `impersonationSessionDuration` seconds (default 3600).

### Admin bans

`banUser` revokes the user's existing sessions, and bans are permanent by default. Set `banExpiresIn` on the request or `defaultBanExpiresIn` in the plugin config to make them expire after a specified number of seconds.

### Custom ban messages

_Source: `2026-09-better-auth-release-notes`._

In 1.7.6 the admin plugin accepts a `bannedUserMessage` function that receives the banned user. For example, `admin({ bannedUserMessage: (user) => user.banReason ?? "This account is suspended." })` uses the stored reason when available.

## Google One Tap, CAPTCHA, and translations

### Google sign-in button

_Source: `1.5.0`._

The One Tap plugin supports a button mode for displaying a Google sign-in button.

### One Tap redirects and retry behavior

`authClient.oneTap` redirects to `/` by default, accepts `callbackURL` for a different destination, and lets `fetchOptions.onSuccess` handle navigation without a page reload. Control dismissal retries via `oneTapClient({ promptOptions: { baseDelay: 1000, maxAttempts: 5 } })` and supply `onPromptNotification` to handle exhausted attempts.

### Google One Tap configuration

_Source: `2026-10-better-auth-release-notes`._

In 1.7.10, One Tap honors plugin-level `autoSelect` and `cancelOnTapOutside`, along with the Google provider's profile mapping and user-info update settings. It also records `google` as the last login method. [Prompt options](https://github.com/better-auth/better-auth/pull/11820) · [Profile settings](https://github.com/better-auth/better-auth/pull/11819) · [Login method](https://github.com/better-auth/better-auth/pull/11393)

### CAPTCHA request integration

The `captcha` plugin verifies the `x-captcha-response` header for POST requests, with remote IP detected server-side. Supplying `endpoints` replaces the default set of `/sign-up/email`, `/sign-in/email`, and `/request-password-reset`.

```ts
import { captcha } from "better-auth/plugins"

captcha({ provider: "cloudflare-turnstile", secretKey, endpoints: ["/sign-in/email"] })
```

### BotID for auth routes

_Source: `2026-09-better-auth-release-notes`._

The CAPTCHA plugin supports Vercel BotID for protected authentication routes as of 1.7.6. [BotID integration](https://github.com/better-auth/better-auth/pull/11016)

### Typed error translations

_Source: `1.5-guide`._

Register `i18n` from `@better-auth/i18n` and key translations by locale and error code. It can detect locales from headers, cookies, or sessions, and the error codes include those from registered plugins.

```ts
import { i18n } from "@better-auth/i18n";

const translationPlugin = i18n({
  defaultLocale: "en",
  detection: ["header", "cookie"],
  translations: { fr: { USER_NOT_FOUND: "Utilisateur non trouvé" } },
});
```

## Service JWTs and signing keys

### Service JWT issuance and claims

Use `authClient.token()` with `jwtClient()` to get `data.token` from `/token`, or read `set-auth-jwt` on a `getSession` response. The token defaults to a 15-minute lifetime, the auth base URL as issuer and audience, the user ID as subject, and the full user object as claims.

```ts
jwt({ jwt: { definePayload: ({ user }) => ({ id: user.id }), expirationTime: "5m" } });
```

### OAuth-only JWT issuance

When OAuth endpoints handle issuance, add `"/token"` to the top-level `disabledPaths` and configure `jwt({ disableSettingJwtHeader: true })` to suppress the session-response JWT header.

### Custom JWKS path

Use the same `jwks.jwksPath` in `jwt()` and `jwtClient()` so `authClient.jwks()` reaches the customized endpoint.

```ts
jwt({ jwks: { jwksPath: "/.well-known/jwks.json" } });
jwtClient({ jwks: { jwksPath: "/.well-known/jwks.json" } });
```

### Remote JWKS and custom signing

`jwks.remoteUrl` disables the local endpoint and advertises the remote URL in discovery, and requires an asymmetric `jwks.keyPairConfig.alg`. A custom `jwt.sign(payload)` requires that remote JWKS to publish every active verification key with the corresponding `kid`.

### JWT key storage

Local signing defaults to EdDSA with Ed25519 and encrypts the stored private key, with automatic rotation disabled and a 30-day default grace period when enabled. To override persistence, supply `adapter.getJwks(ctx)` and `adapter.createJwk(ctx, webKey)` to `jwt()`.

### JWT signing key rotation

_Source: `1.4.0`._

Set `jwks.rotationInterval` and `jwks.gracePeriod` in the JWT plugin, in seconds. The grace period keeps older keys available for verification after rotation.

```ts
jwt({ jwks: { rotationInterval: 30 * 24 * 60 * 60, gracePeriod: 7 * 24 * 60 * 60 } })
```

### Default signing algorithm for unpinned JWTs

_Source: `2026-11-better-auth-release-notes`._

In 1.7.27, ID tokens, `/token` JWTs and cookie-cache JWTs signed without a pinned key prefer `jwks.keyPairConfig.alg`. When no key for the primary algorithm exists and the newest key uses another `jwks.keyPairConfigs` algorithm, the next signature can change `alg` and `kid`. Update verifiers that pin the previous algorithm or never refresh JWKS for an unknown `kid`. [Signing key selection](https://github.com/better-auth/better-auth/pull/12655)
