# Components

## Authentication controls and redirect behavior

### User button sign-out destinations

Move `afterSignOutUrl` and `afterMultiSessionSingleSignOutUrl` from `<UserButton />` to `<ClerkProvider />`. Keep `afterSwitchSessionUrl` on `<UserButton />` to set the destination after switching between signed-in accounts.

### Top-level sign-out button props

Starting in `@clerk/react` 6.1.3 and `@clerk/vue` 2.0.7, pass `redirectUrl` and `sessionId` directly to `<SignOutButton />`. The nested `signOutOptions` prop still works and emits a deprecation warning.

```tsx
<SignOutButton redirectUrl="/" sessionId={sessionId} />
```

### Combined sign-in and sign-up

The `<SignIn />` prop `withSignUp` defaults to `true` when `CLERK_SIGN_IN_URL` is set and to `false` otherwise. Set `<SignIn withSignUp />` to explicitly enable the combined flow.

### OAuth behavior in the prebuilt forms

`<SignIn />` and `<SignUp />` accept `oauthFlow="popup"` or `oauthFlow="redirect"`, and the default `"auto"` selects the presentation based on the current domain. Set `<SignIn transferable={false} />` to disable automatic sign-up for an unknown OAuth user.

### Google One Tap credentials

`<GoogleOneTap />` requires the Google social connection to use custom OAuth credentials. Use the regular Google OAuth flow when your application needs a provider access or refresh token for Google API calls.

### Google One Tap browser settings

`fedCmSupport`, `itpSupport`, and `cancelOnTapOutside` all default to `true`. If closing the prompt triggers a cooldown during development, clear the `g_state` cookie to test again.

### Custom OAuth callback branches

Place `<AuthenticateWithRedirectCallback />` on the `redirectUrl` used in `authenticateWithRedirect()`. Set `continueSignUpUrl` for missing sign-up fields, `firstFactorUrl` or `secondFactorUrl` for sign-in verification, `resetPasswordUrl` for a required reset, and `verifyEmailAddressUrl` or `verifyPhoneNumberUrl` for contact verification.

### Authentication redirect history

`<RedirectToSignIn />` and `<RedirectToSignUp />` replace the current history entry with the configured auth URL. In Chrome extensions, these components require React Router.

## Profiles, organizations, and conditional rendering

### Profile catch-all routes

In path routing, mount `<UserProfile />` and `<OrganizationProfile />` on optional catch-all routes in Next.js, such as `app/user-profile/[[...user-profile]]/page.tsx`. In TanStack React Start, use a splat route such as `app/routes/user-profile.$.tsx` with `createFileRoute('/user-profile/$')`.

### Organization list destinations

`<OrganizationList />` substitutes `:slug` in organization destinations and `:id` in the personal-account destination. For a computed organization destination, `afterCreateOrganizationUrl` and `afterSelectOrganizationUrl` also accept a function from the organization to a URL.

```tsx
<OrganizationList
  afterCreateOrganizationUrl="/organizations/:slug"
  afterSelectOrganizationUrl={(org) => `/organizations/${org.slug}`}
  afterSelectPersonalUrl="/users/:id"
/>
```

### Invitation screen after organization creation

`<CreateOrganization />` and `<OrganizationList />` accept `skipInvitationScreen` to hide the post-creation invitation step. Omit the prop to let the component hide the step automatically when the organization allows only one member.

### Conditional access in Show

Pass a callback to `<Show when={...}>` to compose multiple `has()` checks. On a task route, pass `treatPendingAsSignedOut={false}` to include pending sessions in the signed-in check.

```tsx
<Show when={(has) => has({ role: 'org:admin' }) || has({ permission: 'org:invoices:read' })}>
  <InvoiceLink />
</Show>
```

## Framework-specific components

### Loading controls in Astro

Import `<ClerkLoading />` and `<ClerkLoaded />` from `@clerk/astro/react` in an Astro app with React and hydrate them with `client:load`.

```astro
---
import { ClerkLoaded } from '@clerk/astro/react'
---
<ClerkLoaded client:load><p>Authentication is ready.</p></ClerkLoaded>
```

### Prebuilt components on Expo web

Use `@clerk/expo/web` on Expo web routes for prebuilt components such as `<SignUp />`, `<GoogleOneTap />`, `<UserButton />`, and `<OrganizationSwitcher />`.

### Billing drawer buttons in Vue

Import `CheckoutButton`, `PlanDetailsButton`, and `SubscriptionDetailsButton` from `@clerk/vue/experimental` in Vue components.
