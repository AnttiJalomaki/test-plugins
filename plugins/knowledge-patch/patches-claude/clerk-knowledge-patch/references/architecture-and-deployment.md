# Architecture and deployment

## Keys, instances, and deployment

### Next.js development key claim

If the Next.js quickstart generates development keys for you, select **Configure your application** in the running app to claim the instance and manage its settings from your Dashboard account.

### Publishable key and Frontend API host

The publishable key encodes the Frontend API hostname. Strip `pk_test_` or `pk_live_`, base64-decode the remaining text, and remove the trailing `$` from the decoded value to find the host. You can also find it under **Domains** in the Dashboard.

### Development and production instances

Development instances cap the user pool at 100 and keep their user data separate from production. They expose paid features for testing, use shared credentials for some social connections, and are the only instances that use `__clerk_db_jwt`. To deploy a production instance, associate your domain and supply your own SSO credentials. Paid features require a paid plan in production.

### Staging and preview domains

For persistent staging, create a separate application and activate its production instance on a staging domain, for example `staging.example.com`. Apply settings changes to each application separately. To share production users and settings with previews, use the production keys on preview subdomains of the production root domain. For independent previews, use development keys on the host's default preview domain, or configure a separate root domain for previews and use production keys from a separate instance.

### Organization tenancy

B2B Organizations use one shared user pool. A user can belong to several organizations with different roles and can use organization-scoped enterprise connections. Store the Organization ID on tenant-owned records and scope queries to the active Organization. The managed Platforms model with a separate user pool, branding, and authentication policies per customer is currently unavailable.

### SDK and Frontend API overrides

Set `CLERK_JS_VERSION` to pin the npm version of `@clerk/clerk-js`, or `CLERK_JS_URL` to load it from a specific URL. The latter replaces deprecated `CLERK_JS`. Set `CLERK_FAPI` for an explicit Frontend API URL or `CLERK_PROXY_URL` to use a proxy. Use `NEXT_PUBLIC_` on the frontend variables in Next.js and `VITE_` in Vite.

### Satellite domain configuration

Set `CLERK_DOMAIN` to the satellite application's domain and enable `CLERK_IS_SATELLITE` to identify it as a satellite. In Next.js use `NEXT_PUBLIC_CLERK_DOMAIN` and `NEXT_PUBLIC_CLERK_IS_SATELLITE`. In Vite use `VITE_CLERK_DOMAIN` and `VITE_CLERK_IS_SATELLITE`.

### Telemetry controls

Set `CLERK_TELEMETRY_DISABLED=1` to turn off collection or `CLERK_TELEMETRY_DEBUG=1` to send events to the local console only. Use the `NEXT_PUBLIC_` or `VITE_` variants in those frameworks.

## Hosted pages, redirects, cookies, and routing

### Hosted Account Portal

The Account Portal is enabled by default. The unconfigured `<SignInButton />` and `<SignUpButton />` take users to the hosted pages, which default to `accounts.<your-domain>` in production and a generated `accounts.dev` domain in development. In development the portal detects the app's home origin at runtime and associates it with the browser.

### Account Portal direct links

Include `redirect_url` when sharing a hosted page so the user can return after completing the flow. Configure sign-in and sign-up fallback URLs for visits without this parameter. Use `email_address`, `phone_number`, `username`, `first_name`, or `last_name` to prefill supported fields.

```text
https://accounts.example.com/sign-in?redirect_url=https%3A%2F%2Fapp.example.com%2Fdashboard&username=nick
```

### Frontend redirect configuration

Use `signInForceRedirectUrl` and the corresponding provider props in a plain React app. In frameworks that read redirect environment variables, migrate `CLERK_AFTER_SIGN_IN_URL` and `CLERK_AFTER_SIGN_UP_URL` to the corresponding `CLERK_SIGN_IN_*` or `CLERK_SIGN_UP_*` variables, with the framework's prefix. A `FALLBACK_REDIRECT_URL` applies when the request lacks a return URL. A `FORCE_REDIRECT_URL` overrides it.

### Component routing defaults

The Next.js, TanStack React Start, and React Router SDKs default to path routing for components with internal steps, such as `<SignUp />` at `/sign-up/verify-email-address`. Other SDKs default to hash routing, such as `/sign-up#verify-email-address`. Set `routing="path"` or `routing="hash"` on the component to override the default.

### Next.js sign-in page and fallback destinations

Render `<SignIn />` in `app/sign-in/[[...sign-in]]/page.tsx` to serve its nested steps. `clerkMiddleware()` starts with all routes public. If you protect routes by default, allow `/sign-in(.*)` through your public route matcher. Set separate fallback destinations for sign-in and sign-up on the shared page.

```dotenv
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_IN_FALLBACK_REDIRECT_URL=/dashboard
NEXT_PUBLIC_CLERK_SIGN_UP_FALLBACK_REDIRECT_URL=/onboarding
```

### Browser session cookies

In production, the Frontend API's HTTP-only `__client` cookie lets it renew an active session. The frontend SDK sets `__session` on the app's host, so same-origin requests carry it automatically. For a different origin, including an API on another subdomain, send the session token in the `Authorization: Bearer <token>` header.

### Server-rendered session renewal

With an expired session token, the server SDK can send an HTTP 307 through the browser to the Frontend API's `/v1/client/handshake` endpoint. The return redirect carries cookie directives in the URL in development and in a cookie in production. Let the SDK apply them so an active session gets a new `__session` and an inactive session has its old cookie cleared.

### Browser tokens with partitioned cookies

With `partitionedCookies` enabled in development, `@clerk/clerk-js` 6.3.3 uses the current browser token for Frontend API requests even when a stale non-partitioned cookie is present.

## Framework configuration and typing

### Expo access outside components

Import `getClerkInstance` from `@clerk/expo` for utilities, request interceptors, or background tasks that cannot use a React hook. Read the token at request time with `const token = await getClerkInstance().session?.getToken()` and attach the bearer header only when a token exists.

### Astro endpoint helpers

In an Astro endpoint, use `const { isAuthenticated, userId, getToken } = locals.auth()` and check `isAuthenticated` before using `userId` or calling `await getToken({ template: 'supabase' })` for an integration. Use `await locals.currentUser()` for the backend user and return only the fields needed by the client. Pass the full endpoint context to `clerkClient(context)` to use Backend SDK methods.

### Astro environment lookup on Cloudflare Pages

Starting in `@clerk/astro` 3.0.7, a missing key in the `cloudflare:workers` environment falls back to `locals.runtime.env`. This lets the SDK read settings supplied through Cloudflare Pages' runtime bindings.

### Next.js request-time auth rendering

Calling `await auth()` in a Server Component makes its route dynamic. For request-time auth in a Client Component that calls `useAuth()`, put `<ClerkProvider dynamic>` in the relevant route's layout. With Partial Prerendering, put a `<Suspense>` boundary around that provider to prerender its fallback.

### React Router declarative mode

Install `react-router` and `@clerk/react-router`. Place the provider from `@clerk/react-router` inside `<BrowserRouter>` and pass the Vite publishable key explicitly. A plain Vite React app using the provider from `@clerk/react` can read `VITE_CLERK_PUBLISHABLE_KEY` automatically.

```tsx
import { ClerkProvider } from '@clerk/react-router'
import { BrowserRouter, Route, Routes } from 'react-router'

export default function App() {
  return (
    <BrowserRouter>
      <ClerkProvider publishableKey={import.meta.env.VITE_CLERK_PUBLISHABLE_KEY}>
        <Routes>
          <Route path="/" element={<main>Home</main>} />
        </Routes>
      </ClerkProvider>
    </BrowserRouter>
  )
}
```

### TypeScript role and metadata interfaces

Augment the global `ClerkAuthorization` interface in a project declaration file. Its `role` union replaces the default roles, so list `org:admin` and `org:member` if you still use them. Its `permission` union is merged with system permissions. The same declaration pattern applies to `OrganizationPublicMetadata`, `OrganizationInvitationPublicMetadata`, `OrganizationMembershipPublicMetadata`, `SignUpUnsafeMetadata`, `UserPublicMetadata`, `UserPrivateMetadata`, and `UserUnsafeMetadata`.

```ts
export {}

declare global {
  interface ClerkAuthorization {
    role: 'org:admin' | 'org:teacher'
    permission: 'org:quiz:grade'
  }
}
```

## Workspace administration

### Dashboard workspace roles

Hobby and Pro offer Owner and Viewer. Business also offers Admin, Developer, and Support. Owners handle application deletion and transfer. Admins can manage applications, keys, and billing. Developers can manage restrictions, with configuration writes and user impersonation limited to development instances. Support can manage restrictions and impersonate users, with read-only access to app configuration. Viewers can read workspace and application configuration.

### Application ownership transfer

Use **Settings → Danger zone → Transfer ownership** to move an application between workspaces in place. A paid application requires active billing in the destination workspace. If needed, add a payment method there through **Manage → Billing → Upgrade to unlimited members** to meet the transfer requirement.
