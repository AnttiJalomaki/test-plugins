# AuthKit for Next.js

## PKCE, callbacks, and cookie configuration

### Next.js v3 PKCE verifier cookie

v3 enables PKCE on every authorization request, so remove `WORKOS_ENABLE_PKCE`. Preserve `Set-Cookie` through redirects and return `wos-auth-verifier` on the callback. A missing cookie fails with `Auth cookie missing`, and a cookie that differs from the URL `state` fails with `OAuth state mismatch`. The callback clears the verifier cookie after use.

### Next.js App Router callback configuration

In the App Router, use `WORKOS_CLIENT_ID`, `WORKOS_API_KEY`, and a `WORKOS_COOKIE_PASSWORD` of at least 32 characters to configure the server and encrypt the session cookie. Set `NEXT_PUBLIC_WORKOS_REDIRECT_URI` to the registered callback URL, then export `handleAuth()` as the `GET` handler at that path.

```ts
// app/auth/callback/route.ts
import { handleAuth } from '@workos-inc/authkit-nextjs';

export const GET = handleAuth({ returnPathname: '/dashboard' });
```

### Next.js redirect overrides

The proxy's `redirectUri` option overrides the callback URL from the environment, for example on a preview deployment. In the callback handler, `handleAuth({ baseURL: 'https://app.example.com' })` sets the public origin for redirects when the incoming request uses an internal hostname.

### Next.js session cookie settings

`WORKOS_COOKIE_NAME` defaults to `wos-session`, `WORKOS_COOKIE_MAX_AGE` defaults to `34560000` seconds (400 days), and leaving `WORKOS_COOKIE_DOMAIN` unset scopes the cookie to the current host. Apps sharing a session cookie through a parent domain need the same `WORKOS_COOKIE_PASSWORD`. `WORKOS_COOKIE_SAMESITE` defaults to `lax`, accepts `strict` or `none`, and forces Secure with `none`.

### Next.js callback payload and custom state

`getSignInUrl()` and `getSignUpUrl()` accept application `state` as a string, and `handleAuth({ onSuccess })` receives it with `user`, `accessToken`, `refreshToken`, and optional `oauthTokens`, `impersonator`, `organizationId`, and initial-login `authenticationMethod`. Use `handleAuth({ onError })` to handle the callback error and request.

```ts
import { getSignInUrl } from '@workos-inc/authkit-nextjs';

export async function getPricingSignInUrl() {
  return getSignInUrl({ state: JSON.stringify({ referrer: 'pricing' }) });
}
```

## Route protection, proxy composition, and caching

### Next.js proxy and route protection

Use `authkitProxy()` in `proxy.ts` on Next.js 16+ and `authkitMiddleware()` in `middleware.ts` on Next.js 15 and earlier. `middlewareAuth.enabled` requires sign-in for matched routes except those listed in `unauthenticatedPaths`, which uses Next.js matcher syntax. `signUpPaths` requests the sign-up screen for selected paths that redirect to AuthKit.

```ts
// proxy.ts
import { authkitProxy } from '@workos-inc/authkit-nextjs';

export default authkitProxy({
  middlewareAuth: { enabled: true, unauthenticatedPaths: ['/'] },
  signUpPaths: ['/account/sign-up'],
});

export const config = { matcher: ['/', '/admin/:path*', '/account/sign-up'] };
```

### Composing AuthKit with another Next.js proxy

`authkit(request)` returns `session`, `headers`, and `authorizationUrl`. Return `handleAuthkitHeaders(request, headers, { redirect: authorizationUrl })` when redirecting and `handleAuthkitHeaders(request, headers)` to continue. The helper keeps session headers on the downstream request, preserves allowlisted response headers such as `Set-Cookie`, and sets `Cache-Control: no-store` when cookies are present. For a rewrite, pass `partitionAuthkitHeaders(request, headers).requestHeaders` to `NextResponse.rewrite()` as the request headers, then apply the returned `responseHeaders` with `applyResponseHeaders(response, responseHeaders)`.

### Next.js authenticated caching

A session cookie, an `Authorization` request header, or an active authenticated session triggers cache protection. Preserve the proxy's `Cache-Control` with `private` and `no-store`, `Vary: Cookie`, and `x-middleware-cache: no-cache` through any custom response logic and CDN.

## Server sessions and API keys

### Saving a custom Next.js session

After authenticating through a custom flow, pass `{ accessToken, refreshToken, user, impersonator }` to `saveSession(session, requestOrUrl)` to write the session cookie. The second argument accepts a `NextRequest` or a URL string.

### Next.js bearer API-key validation

In an App Router handler, `const { apiKey } = await validateApiKey()` reads and validates the incoming bearer API key. Return a 401 when `apiKey` is absent.

### Next.js session refresh and organization switching

Call `refreshSession({ organizationId })` in a server action or route handler, or `useAuth().refreshAuth({ organizationId })` in a client component, to switch organization and refresh roles and permissions. An unauthorized organization switch results in an authentication error, which the client method exposes on `result?.error`.

### Next.js proxy refresh callbacks

When calling `authkit(request, options)` directly, pass `onSessionRefreshSuccess: ({ accessToken, user, impersonator }) => …` or `onSessionRefreshError: ({ error, request }) => …` for side effects during proxy-driven session refresh.

## Client hydration, tokens, and impersonation

### Hydrating the Next.js client provider

Seed the provider from server-side `withAuth()` to avoid an auth server action on mount. Pass the session without the access token to `initialAuth`.

```tsx
// app/admin/layout.tsx
import { withAuth } from '@workos-inc/authkit-nextjs';
import { AuthKitProvider } from '@workos-inc/authkit-nextjs/components';

export default async function Layout({ children }: { children: React.ReactNode }) {
  const { accessToken, ...initialAuth } = await withAuth();
  return <AuthKitProvider initialAuth={initialAuth}>{children}</AuthKitProvider>;
}
```

### Next.js client token lifecycle

`useAccessToken()` from `@workos-inc/authkit-nextjs/components` automatically refreshes tokens before expiry and exposes `accessToken`, `loading`, `error`, and `refresh()`, which resolves to `string | undefined`. Calling `refresh()` updates the auth session, and `useAuth().refreshAuth()` updates the hook's token.

### Next.js eager client tokens

Set `eagerAuth: true` in the proxy configuration when a browser integration needs the access token on first render. On initial page loads, the proxy sets a JavaScript-readable, 30-second cookie that the client consumes and deletes immediately.

### Next.js impersonation controls

Render `Impersonation` from `@workos-inc/authkit-nextjs/components` inside `AuthKitProvider` to show who is being impersonated and provide a control to end impersonation.

Source batches: `authkit-frameworks`.
