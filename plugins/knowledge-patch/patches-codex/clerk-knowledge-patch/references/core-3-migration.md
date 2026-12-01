# Core 3 migration

## Password, OTP, and OAuth custom flows

### Core 3 password and OTP flow methods

For password sign-in or sign-up, call `signIn.password({ emailAddress, password })` or `signUp.password({ emailAddress, password })`. Sign-in OTP uses `signIn.emailCode` or `signIn.phoneCode` with `sendCode()` and `verifyCode({ code })`. Sign-up OTP starts with `signUp.create({ emailAddress })` or `signUp.create({ phoneNumber })`, then uses `signUp.verifications.sendEmailCode()` and `verifyEmailCode({ code })`, or their phone equivalents. Call `finalize()` on the attempt once its status is `complete`. The minimum SDK versions are React 6, Next.js 7, Expo 3, React Router 3, and TanStack React Start 0.26.

### Core 3 second-factor methods

For `needs_second_factor`, use `signIn.mfa.sendPhoneCode()` and `verifyPhoneCode({ code })`, or submit a TOTP or backup code with `verifyTOTP({ code })` or `verifyBackupCode({ code })`. For `needs_client_trust` with an `email_code` in `supportedSecondFactors`, use `signIn.mfa.sendEmailCode()` and `verifyEmailCode({ code })`.

### OAuth redirects and transfer in Core 3

Start with `await signIn.sso({ strategy, redirectCallbackUrl: '/sso-callback', redirectUrl: '/dashboard' })`. The callback handles additional requirements and attempt transfers. When `signIn.isTransferable` is true, call `signUp.create({ transfer: true })`. When `signUp.isTransferable` is true, call `signIn.create({ transfer: true })`. For an `existingSession`, activate its `sessionId` with `setActive()`.

### Expo password sign-in in two steps

With the Core 3 Expo hook, call `signIn.create({ identifier })` to collect the email first, then submit only the password. Pass a `navigate` callback to `finalize()` to route after the attempt completes.

```tsx
import { useSignIn } from '@clerk/expo'

function usePasswordSignIn(goHome: () => void) {
  const { signIn } = useSignIn()

  return async (email: string, password: string) => {
    await signIn.create({ identifier: email })
    await signIn.password({ password })
    if (signIn.status === 'complete') {
      await signIn.finalize({ navigate: () => goHome() })
    }
  }
}
```

## Expo native UI and sessions

### Expo native UI setup

`@clerk/expo` 3.1 requires Expo SDK 53 or later. Add the `@clerk/expo` config plugin to include the iOS and Android SDKs required by the native UI.

```json
{
  "expo": {
    "plugins": ["@clerk/expo"]
  }
}
```

### Expo native authentication

Import `AuthView` from `@clerk/expo/native` and set `mode` to `"signIn"`, `"signUp"`, or `"signInOrUp"`. The native session syncs to JavaScript automatically, so observe changes with `useAuth()`.

```tsx
import { AuthView } from '@clerk/expo/native'

export function SignInScreen() {
  return <AuthView mode="signInOrUp" />
}
```

### Expo native profile UI

Import `UserProfileView` from `@clerk/expo/native` for an inline profile, or use `UserButton` from the same entry point to open the native profile modal from an avatar that fills its parent. To open the modal from your own control, use `const { presentUserProfile, isAvailable } = useUserProfileModal()` from `@clerk/expo`.

### Expo native session hooks

Use `useNativeSession()` from `@clerk/expo` to read `isSignedIn`, `sessionId`, and `user` from the native SDK and call `refresh()`. The same entry point exports `useNativeAuthEvents()` for native `signedIn` and `signedOut` events.

### Expo native Google Sign-In

The Expo config plugin includes native Google Sign-In through ASAuthorization on iOS and Credential Manager on Android. Configure Google OAuth credentials in the Dashboard for this integration.

## Expo build and plugin compatibility

### Expo iOS sign-in entitlement opt-out

In `@clerk/expo` 3.1.5, set `appleSignIn: false` in the config plugin options to omit the Sign in with Apple entitlement if your app has no Apple sign-in flow.

```json
{
  "expo": {
    "plugins": [["@clerk/expo", { "appleSignIn": false }]]
  }
}
```

### Expo Android build compatibility

`@clerk/expo` 3.1.5 adds `-Xskip-metadata-version-check` to resolve `:app:compileDebugKotlin` failures with Expo SDK 54 and 55, which ship Kotlin 2.1.x while `clerk-android` is built with Kotlin 2.3.x. It also fixes the Android New Architecture codegen failure.

### Expo config plugin in nested pnpm workspaces

`@clerk/expo` 3.1.5 fixes the config plugin's lookup of `ClerkViewFactory.swift` for apps nested two or more levels deep in pnpm workspaces.

## Chrome extension clients

### Chrome extension background client migration

For service workers in React or vanilla extensions, replace the deprecated `@clerk/chrome-extension/background` import with `@clerk/chrome-extension/client` and pass `background: true`.

```ts
import { createClerkClient } from '@clerk/chrome-extension/client'

const clerk = await createClerkClient({
  publishableKey: process.env.CLERK_PUBLISHABLE_KEY,
  background: true,
})
const token = (await clerk.session?.getToken()) ?? null
```

### Chrome extension client for vanilla JavaScript

Use `createClerkClient()` from `@clerk/chrome-extension/client` in a popup or side panel without React. Allow the extension URL scheme when loading the client.

```ts
import { createClerkClient } from '@clerk/chrome-extension/client'

const clerk = createClerkClient({
  publishableKey: process.env.CLERK_PUBLISHABLE_KEY,
})
await clerk.load({ allowedRedirectProtocols: ['chrome-extension:'] })
```

### Chrome extension session synchronization

Set `syncHost` on the extension's `<ClerkProvider />` to the URL of the web app whose authentication state the extension should follow, for example `syncHost="https://app.example.com"`.
