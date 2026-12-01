# Frontend resources

## Custom-flow errors and legacy authentication resources

### Custom-flow errors

Use `errors.fields` for parsed field errors such as `errors.fields.identifier` on sign-in or `errors.fields.emailAddress` on sign-up. `errors.global` reports non-field errors, while `errors.raw` retains the original errors. Branch on the stable `code` and display `longMessage` when available.

### Client Trust during legacy sign-in

Handle `needs_client_trust` when a user signs in from a new device. Read `signIn.clientTrustState` for the challenge state and prompt for the required second-factor verification before proceeding.

### Legacy OAuth and enterprise SSO redirects

In `authenticateWithRedirect()`, set `continueSignIn` or `continueSignUp` to update the corresponding existing attempt, and pass `enterpriseConnectionId` for `enterprise_sso` when the instance has multiple enterprise connections.

On the callback route, `await clerk.handleRedirectCallback({ transferable: false })` opts out of the default transfer from an unknown OAuth sign-in to sign-up.

### Reauthorize a linked account

Call `await externalAccount.reauthorize({ additionalScopes: ['calendar.read'], redirectUrl: '/sso-callback' })` to request additional scopes on an already linked account. The same method accepts `oidcPrompt` and `oidcLoginHint` for the provider redirect.

### Legacy passkey sign-in

Use `await signIn.authenticateWithPasskey({ flow: 'autofill' })` for browser autofill or `flow: 'discoverable'` for user-initiated sign-in. A parameterless call requires an earlier `signIn.create({ strategy: 'passkey' })`.

### Wallet signature strategies

`clerk.authenticateWithWeb3()` supports strategies including `web3_base_signature`, `web3_okx_wallet_signature`, and `web3_solana_signature`. The Solana strategy requires `walletName`, as in `await clerk.authenticateWithWeb3({ strategy: 'web3_solana_signature', walletName, redirectUrl: '/dashboard' })`.

On the legacy `SignIn` and `SignUp` resources, `authenticateWithWeb3()` takes the wallet address as `identifier` and a `generateSignature` callback that receives the `identifier` and `nonce` and returns a signature.

### One Tap credentials

`clerk.authenticateWithGoogleOneTap({ token: credential })` accepts the credential returned by One Tap and resolves to a `SignIn` or `SignUp` resource. Pass that resource and the redirect options to `clerk.handleGoogleOneTapCallback(attempt, { signInUrl: '/sign-in', signUpUrl: '/sign-up' })` to finish the callback flow.

### Legacy password policy validation

Legacy `SignIn` and `SignUp` support `validatePassword(password, callback?)` for sign-up or password-reset forms. The check uses the instance policy, returns `boolean | undefined`, and passes a `string[]` of validation errors to the optional callback.

### Legacy phone sign-up delivery channel

Choose the delivery channel when preparing the code. `await signUp.preparePhoneNumberVerification({ strategy: 'phone_code', channel: 'whatsapp' })` requests delivery through that channel. Use `channel: 'sms'` for SMS.

### Email-link polling and cross-device verification

`createEmailLinkFlow()` returns `startEmailLinkFlow()` and `cancelEmailLinkFlow()`. Starting sends the link and polls for verification, while cancellation stops polling. Pass `{ redirectUrl, emailAddressId }` on the legacy `SignIn` resource or `{ redirectUrl }` on `SignUp` and `EmailAddress`.

On the landing route, `clerk.handleEmailLinkVerification({ redirectUrlComplete, redirectUrl, onVerifiedOnOtherDevice })` reads `__clerk_status` and any `__clerk_created_session` from the URL. The two URLs handle completed and incomplete same-device attempts, and the callback handles successful verification on another device. A session created on another device may be absent from `clerk.client.sessions`, and an expired or failed link causes an `EmailLinkError`. With same-device verification enabled, a device or browser mismatch yields `client_mismatch`.

### Enterprise SSO email linking

On an `EmailAddress` resource, call `createEnterpriseSSOLinkFlow()` and then `startEnterpriseSSOLinkFlow({ redirectUrl })` to send the link and poll for verification. Call the returned `cancelEnterpriseSSOLinkFlow()` to stop polling.

## User changes, resource notifications, and session activation

### Frontend user mutations

`user.update({ unsafeMetadata })` replaces the metadata object. Preserve existing keys with `await user.update({ unsafeMetadata: { ...user.unsafeMetadata, ...changes } })`. `await user.reload()` refetches the user and forces a session-token refresh so updated claims can be used immediately.

### Readiness and resource notifications

`clerk.loaded` is true in both `ready` and `degraded` states. Use `clerk.on('status', handler, { notify: true })` for status changes and the last dispatched status, then remove the handler with `clerk.off('status', handler)`.

`clerk.addListener(handler, { skipInitialEmit: true })` returns an unsubscribe function and passes `{ client, session, user, organization }` to the handler on resource changes. Omit the option to receive an immediate callback on registration.

### Navigation after session activation

Pass custom destinations through `decorateUrl()` in `setActive()` so the session cookie can be refreshed through the Frontend API when needed. Use full-page navigation for the absolute refresh URL and client-side routing for a relative path.

```ts
await clerk.setActive({
  session: sessionId,
  navigate: ({ decorateUrl }) => {
    const url = decorateUrl('/dashboard')
    if (url.startsWith('http')) window.location.assign(url)
    else router.push(url)
  },
})
```

### Session lists and targeted sign-out

`useSessionList()` returns sessions registered on the current client device, while `user.getSessions()` lists the user's active sessions as `SessionWithActivities` objects. For a multi-session client, use `await clerk.signOut({ sessionId })` to sign out one session. Omitting the ID signs out across the client's sessions.

### Session token organization, caching, and Session Minter

`session.getToken({ organizationId, skipCache: true })` requests a fresh token scoped to the specified organization while preserving the active organization. The normal frontend token lifetime is one minute, and exhausted retries while offline throw `ClerkOfflineError`. On the backend `Auth` object, `getToken({ template })` makes a network request that counts toward Backend API rate limits.

In `@clerk/clerk-js` 6.3.3, `skipCache: true` sets `force_origin=true` in the `/tokens` request body so the Frontend API proxy routes the request to the origin. The SDK skips the `expired_token` retry when Session Minter is enabled.

### Agent-created sessions

`session.agent` is an `AgentActClaim | null` and exposes agent and task information when `session.actor` has `type: 'agent'`.

## Reverification and API keys

### Reverification checks and factor age

`Auth.has()` on the server and `session.checkAuthorization()` on the client accept a `reverification` check, for example `has({ reverification: { level: 'second_factor', afterMinutes: 15 } })`. The `strict_mfa` preset requires both factors within 10 minutes, while `strict`, `moderate`, and `lax` check the second factor within 10 minutes, one hour, and one day respectively. The `reverification` check is in public beta.

`factorVerificationAge` is a nullable `[firstFactorAge, secondFactorAge]` tuple in minutes. In the token's `fva` claim, `0` means verification within the last minute and `-1` in the second slot marks an unregistered second factor.

### Reverification hook and custom UI

`useReverification(actionOrFetcher)` retries the wrapped call after successful verification. Fetch the token inside the wrapped fetcher so the retry gets the updated token, and handle cancellation with `isReverificationCancelledError()`.

The prebuilt UI is available on Expo web. For a custom UI, use `onNeedsReverification` to receive `level`, `complete`, `cancel`, and `inProgress`. Start with `await session.startVerification({ level })` and choose from the factors on the returned resource. For a first-factor email code, use `await session.prepareFirstFactorVerification({ strategy: 'email_code', emailAddressId })` followed by `await session.attemptFirstFactorVerification({ strategy: 'email_code', code })`. Call `complete()` after the required factors succeed.

### Frontend API key ownership and secrets

`clerk.apiKeys.create()` and `getAll()` default to the active organization, then the current user. For a fixed owner and a one-hour lifetime, use `const key = await clerk.apiKeys.create({ name: 'Reporting', subject: userId, secondsUntilExpiration: 3600 })`. Capture `key.secret` at creation, the only time it is returned. Omit `secondsUntilExpiration` or set it to `null` for a key that never expires. Revoke with `await clerk.apiKeys.revoke({ apiKeyID: key.id })`.
