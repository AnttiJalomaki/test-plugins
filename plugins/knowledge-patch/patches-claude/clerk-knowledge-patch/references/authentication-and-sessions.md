# Authentication and sessions

## Authentication methods and sign-in-or-up

### Disabling password sign-in

Disabling **Password** affects new users and preserves password sign-in for existing users.

### SMS country allowlist

New instances allow only US and Canadian numbers by default. Change the countries under **SMS → Settings**. A disabled country code is blocked for OTP delivery, password and passkey notifications, sign-up, and adding a number to a profile.

### Email verification links

Email verification links expire after 10 minutes. Use email codes for email verification on Expo.

### Biometric sign-in on trusted mobile devices

*Batch attribution: `2026-07-31-2026-08-17`.*

Signed-in users can enroll their current device to sign in later with Face ID, Touch ID, or Android biometrics. Prebuilt auth and profile views can show enrollment, biometric sign-in, and a current-device toggle.

In an Expo component, use `useTrustedDevices()` from `@clerk/expo` and call `await enroll()` in the enrollment handler. On iOS call `try await Clerk.shared.trustedDevices.enroll()`. On Android call `Clerk.trustedDevices.enroll()` from a coroutine.

### Native OTP sign-in

On iOS, start with `try await clerk.auth.signInWithPhoneCode(phoneNumber: phoneNumber)` or use `signInWithEmailCode` for email. Get the attempt from `clerk.auth.currentSignIn` and call `try await signIn.verifyCode(code)`. On Android, start with `Clerk.auth.signInWithOtp { phone = phoneNumber }` or set `email` in the builder. Use `Clerk.auth.currentSignIn` to call `verifyCode(code)`.

### Sign-in-or-up with strict enumeration protection

*Batch attribution: `2026-07-31-2026-08-17`.*

Enable strict protection under **Protect → Rules** and use an in-app `<SignIn />` with **Open** access mode and either **Password** disabled or **OTP** preferred. The existing component verifies the visitor's email address or phone number before signing them in or continuing sign-up.

Use `signUpIfMissing` to opt in from a custom flow, with or without strict protection. Development instances log `sign_up_if_missing_password_preferred` if Password is preferred with this configuration.

### Verified sign-in-or-up transfer

After `signIn.create({ identifier, signUpIfMissing: true })` and successful proof of the identifier, check for `sign_up_if_missing_transfer` in the verification result's `error.errors`. Call `signUp.create({ transfer: true })` to carry over verification. If the result is `missing_requirements`, collect the fields and call `signUp.update()`. The option requires public sign-ups and a strategy with a separate verification step.

### Provider access after sign-up

To let users link a provider solely for API access, turn off **Enable for sign-up and sign-in** on the social connection and let users connect through `<UserProfile />`. Set `additionalOAuthScopes` on `<UserProfile />` or under `userProfileProps` on `<UserButton />` to prompt existing users to reconnect with the requested scopes.

### X/Twitter v2 email and development setup

The X/Twitter v2 connection now supplies the user's email during sign-in, removing the manual email prompt. Development instances can enable the connection without additional configuration.

## OAuth provider applications

### OAuth registration and consent

Enable **Public** on an OAuth application so the client can exchange an authorization code with PKCE and omit `client_secret`. Consent is on by default and mandatory when **Dynamic client registration** is enabled, which exposes an unauthenticated registration endpoint.

### OAuth Client ID Metadata Documents

*Batch attribution: `2026-07-31-2026-08-17`.*

The OAuth provider's Client ID Metadata Documents (CIMD) beta accepts an HTTPS URL as `client_id` and validates redirect URIs against the fetched document. Contact support to enable the beta for your workspace, then configure it under **OAuth applications → CIMD Clients**.

- Enable **Advertise CIMD support** to publish support in authorization server metadata and admit and record clients on first connection.
- Also enable **Only allow pre-registered clients to connect** to restrict admission to clients you explicitly allow by URL and assign scopes to. The tab also lets you review metadata fetch health and block previously admitted clients.

### OAuth scopes

OAuth applications currently accept five scopes, namely `openid`, `profile`, `email`, `public_metadata`, and `private_metadata`. The `public_metadata` scope exposes both public and unsafe user metadata.

### OAuth token defaults

Access and ID tokens expire after one day, authorization codes after 10 minutes, and refresh tokens have no expiry. Access tokens default to JWTs. Turn off **Generate access tokens as JWTs** to issue opaque tokens for immediate revocation.

### OAuth token verification

Use the `acceptsToken` option on `auth()`, `auth.protect()`, or `authenticateRequest()` to opt into OAuth access tokens. The SDK handles JWT and opaque tokens. Outside the SDK, `POST /oauth_applications/access_tokens/verify` to the Backend API with the instance secret as bearer authorization and a JSON body containing `access_token`.

## Reverification, restrictions, and pending session tasks

### Server reverification response

After a failed freshness check, return `reverificationError('strict')` from a Next.js Server Action or `reverificationErrorResponse('strict')` from a Route Handler, using the same preset as the check. A custom backend can return HTTP 403 with `{"clerk_error":{"type":"forbidden","reason":"reverification-error"}}`.

### Reverification factor availability

A request for `second_factor` or `multi_factor` falls back to `first_factor` if the user lacks a second factor. Reverification supports password, email code, and phone code for the first factor, and phone code, authenticator app, and backup code for the second factor.

### Custom sign-up CAPTCHA

If **Bot sign-up protection** is enabled, mount `<div id="clerk-captcha" />` in custom browser sign-up forms. Disable this protection for non-browser clients such as native Expo and Chrome extensions.

### Restriction matching

Allowlist and blocklist identifiers are case-insensitive, and the allowlist wins when the same identifier appears in both. Enabling an empty allowlist blocks all sign-ups. Use `*@*.example.com` to block addresses at all depths of subdomains. Blocking a specific email address also blocks its `+`, `#`, and `=` subaddresses.

### Waitlist routing

Point `waitlistUrl` at the route hosting `<Waitlist />`. Set it on `<ClerkProvider />` or `<SignIn />`, in the Astro integration or Vue plugin options, or as `clerk.waitlistUrl` in Nuxt config. Leaving it unset sends users to the hosted Account Portal waitlist.

### Session task routing

Map task keys in `taskUrls` to custom routes or use `<RedirectToTasks />`. The task components are `<TaskChooseOrganization />` for `choose-organization`, `<TaskResetPassword />` for `reset-password`, and `<TaskSetupMFA />` for `setup-mfa`, which is triggered by **Require multi-factor authentication**.

### Pending session access

Pending sessions are signed out by default. Use `sessionStatus === 'pending'` to route them to a task page, or `await auth({ treatPendingAsSignedOut: false })` in Next.js when a task handler needs the pending user's ID.

## Session claims and manual verification

### Session token v2 organization permissions

The active Organization is encoded as `o`, with `id`, `slg`, `rol` (for example, `admin`), `per`, and `fpm`. Each integer in `o.fpm` corresponds to the same-position feature in `fea`. Its least significant bit corresponds to the first permission in `o.per`. For example, `o.per = "manage,read"` and a mask of `2` grant `read` for that feature.

### Session-bound custom claims

Use **Sessions → Customize session token → Claims** to add claims alongside session-bound fields such as `sid` and `fea`. Read custom claims from `Auth.sessionClaims` and augment the global `CustomJwtSessionClaims` interface to type them. Keep custom claims below about 1.2 KB to leave room in the browser's 4 KB session cookie.

### JWT template shortcodes

A standalone shortcode such as `"{{user.public_metadata.roles}}"` preserves the value's JSON type. Interpolating into a string yields a string. In `"{{user.public_metadata.role || 'member'}}"`, only `null` and `false` trigger fallback, and the final operand is returned if every operand is falsy.

### Manual session verification

For manual verification, check a present `azp` against allowed origins and enforce the `sts` policy when pending users must finish session tasks. For networkless JavaScript verification, supply `jwtKey` to `authenticateRequest()` and configure the publishable key.
