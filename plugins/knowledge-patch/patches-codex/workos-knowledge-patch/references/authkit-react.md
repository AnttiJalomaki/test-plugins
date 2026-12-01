# AuthKit for React

## Setup and sign-in routing

### Browser React setup and external sign-in

Configure both the callback Redirect URI and the app's origin under allowed origins. For dashboard impersonation and other external login flows, also register the app's `/login` URL as the sign-in endpoint and have that route call `signIn()` inside `AuthKitProvider`.

```jsx
import { useAuth } from '@workos-inc/authkit-react';
import { useEffect } from 'react';

export function LoginRoute() {
  const { signIn } = useAuth();
  useEffect(() => {
    signIn();
  }, [signIn]);
  return <p>Redirecting…</p>;
}
```

### Browser React redirect state and sign-in options

Pass an object directly as `signIn({ state: { returnTo: '/dashboard' } })` and read it from the provider's `onRedirectCallback(({ state }) => …)`. The `signIn` and `signUp` options also accept `organizationId`, `loginHint`, `invitationToken`, and `screenHint`. Use `getSignInUrl()` or `getSignUpUrl()` to obtain the URL for a link.

## Token lifecycle and claims

### Browser React token storage and refresh

`AuthKitProvider` accepts `apiHostname` for a custom authentication domain. `devMode` stores tokens in `localStorage` and is enabled automatically on `localhost` and `127.0.0.1`. Set `refreshBufferInterval` in seconds before token expiry, return `false` from `onBeforeAutoRefresh` to skip automatic refresh, or use `onRefreshFailure={({ signIn }) => { signIn(); }}` to prompt for reauthentication. `onRefresh(response)` runs after a successful refresh.

### Browser React access tokens and claims

`getAccessToken()` refreshes as needed and throws `LoginRequiredError` when no user is authenticated. The package's `getClaims(accessToken)` decodes claims such as `org_id` and `permissions`.

## Organization switching and auth state

### Browser React organization switching

Change organization with `await switchToOrganization({ organizationId, signInOpts })`, where `signInOpts` is optional. `useAuth()` exposes `isLoading` during initialization and supplies `organizationId`, `role`, `roles`, `permissions`, `featureFlags`, `impersonator`, and `authenticationMethod`.

Source batches: `authkit-frameworks`.
