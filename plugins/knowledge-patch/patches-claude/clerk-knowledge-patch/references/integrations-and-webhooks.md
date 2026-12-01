# Integrations and webhooks

## Framework route protection and auth state

### Express route protection

`clerkMiddleware()` populates request auth state for `getAuth(req)`. `requireAuth()` redirects unauthenticated callers to the homepage. For a JSON API that should return 401, check `getAuth(req).isAuthenticated` and return the status from the handler.

### React Router framework middleware

Set `future: { v8_middleware: true }` in `react-router.config.ts` and export the middleware array from the root route. Pass the full loader arguments to `getAuth(args)` when reading auth state in a loader.

```ts
import { clerkMiddleware } from '@clerk/react-router/server'
import type { Route } from './+types/root'

export const middleware: Route.MiddlewareFunction[] = [clerkMiddleware()]
```

### TanStack React Start request middleware

In `src/start.ts`, register `clerkMiddleware()` in the `requestMiddleware` array so `auth()` can read auth state in server functions and API routes.

```ts
export const startInstance = createStart(() => ({
  requestMiddleware: [clerkMiddleware()],
}))
```

### Astro middleware route matching

Export `onRequest = clerkMiddleware(...)` in `src/middleware.ts`. In its `(auth, context)` callback, pass `context.request` to the predicate returned by `createRouteMatcher()` and return `auth().redirectToSignIn()` when a matched route requires sign-in.

### Astro auth controls on prerendered pages

In server output mode, pair `prerender = true` with `isStatic={true}` on auth control components to read auth from client nanostores. In hybrid output mode, pair `prerender = false` with `isStatic={false}` to read auth from server middleware locals. Static controls emit a custom-element wrapper such as `<clerk-signed-in>`. Apply layout styles to that wrapper when it participates in a flex or grid layout.

```astro
---
export const prerender = true
---
<Show when="signed-in" isStatic={true}>Signed in</Show>
```

### Nuxt page protection

In Nuxt route middleware, pass the target route object to `createRouteMatcher()`'s predicate and read the auth ref with `isSignedIn.value`.

```ts
const isProtected = createRouteMatcher(['/dashboard(.*)'])
export default defineNuxtRouteMiddleware((to) => {
  const { isSignedIn } = useAuth()
  if (isProtected(to) && !isSignedIn.value) return navigateTo('/sign-in')
})
```

## Webhook verification, delivery, and Inngest

### Webhook signature verification

Keep the webhook POST route public to session middleware and verify the request with `verifyWebhook()` from the framework SDK's `/webhooks` entry point. Set the endpoint's `CLERK_WEBHOOK_SIGNING_SECRET` separately for each instance. Nuxt uses `NUXT_CLERK_WEBHOOK_SIGNING_SECRET` and passes the event to the verifier, while Astro passes `{ signingSecret: import.meta.env.CLERK_WEBHOOK_SIGNING_SECRET }` alongside the request.

In Express, register the route before JSON parsing and use `express.raw()` to preserve the signed body.

```ts
import express from 'express'
import { verifyWebhook } from '@clerk/express/webhooks'

const app = express()

app.post('/api/webhooks', express.raw({ type: 'application/json' }), async (req, res) => {
  try {
    const event = await verifyWebhook(req)
    res.status(200).json({ type: event.type })
  } catch {
    res.sendStatus(400)
  }
})
```

### Webhook event typing

Narrow the verified `WebhookEvent` on `event.type` to get its specific `event.data` type. For example, `event.type === 'user.created'` gives you the user JSON with fields such as `primary_email_address_id`. The top-level `instance_id` identifies the emitting instance and `timestamp` records the event time in milliseconds.

### Webhook retries and replay

Delivery uses the registered hostname as-is, so enter the exact endpoint URL, including its canonical hostname. Disabling or removing the endpoint also stops its retries. Under the endpoint's **Message Attempts**, **Replay** can resend one message or recover failed or missing messages from the first failure in the selected range.

### Inngest webhook transformation

In **Webhooks → Add Endpoint**, choose the **Inngest** transformation template, connect your account, and create the endpoint. The template creates the webhook in Inngest's production environment. Subscribe to `clerk/user.created` in the function's trigger, for example `{ event: 'clerk/user.created' }`. The function receives the original webhook's `data` as `event.data`. Use **Send to Dev Server** on a received event to replay it locally, with the option to edit the payload.

## MCP snippets and endpoint authentication

### Hosted SDK snippets over MCP

The hosted MCP endpoint is `https://mcp.clerk.com/mcp` and uses Streamable HTTP exclusively. A stdio client can connect through `npx mcp-remote https://mcp.clerk.com/mcp`. Use `list_clerk_sdk_snippets` to discover snippets and bundles, then `clerk_sdk_snippet` to retrieve one.

### Authenticating an MCP endpoint in Next.js

Most MCP clients need dynamic client registration enabled. In an App Router MCP route, wrap the result of `createMcpHandler()` with `withMcpAuth()` and use `verifyClerkToken()` from `@clerk/mcp-tools/next` to make the authenticated user ID available as `authInfo.extra.userId` in tools.

```ts
import { auth } from '@clerk/nextjs/server'
import { verifyClerkToken } from '@clerk/mcp-tools/next'
import { withMcpAuth } from 'mcp-handler'

export const POST = withMcpAuth(
  handler,
  async (_request, token) => verifyClerkToken(await auth({ acceptsToken: 'oauth_token' }), token),
  { required: true, resourceMetadataPath: '/.well-known/oauth-protected-resource/mcp' },
)
```

Serve public GET metadata at `/.well-known/oauth-protected-resource/mcp` using `protectedResourceHandlerClerk({ scopes_supported: ['profile', 'email'] })`. For legacy clients, also expose `authServerMetadataHandlerClerk()` at `/.well-known/oauth-authorization-server`. Export `metadataCorsOptionsRequestHandler()` as `OPTIONS` on the metadata routes for browser clients.

### Authenticating an MCP endpoint in Express

After `clerkMiddleware()` and `express.json()`, mount `app.post('/mcp', mcpAuthClerk, streamableHttpHandler(server))` using `@clerk/mcp-tools/express`. Mount `protectedResourceHandlerClerk({ scopes_supported: ['email', 'profile'] })` as a public GET at `/.well-known/oauth-protected-resource/mcp`. Expose the `WWW-Authenticate` response header in CORS so browser clients can discover the OAuth metadata when challenged.

## Frontend API proxies and satellite applications

### Frontend API proxy in Express

Enable the built-in production proxy with `app.use(clerkMiddleware({ frontendApiProxy: { enabled: true } }))`. The middleware derives the server-side handshake URL. Configure the browser SDK with the public proxy URL so its requests use that route.

### Manual Frontend API proxy

Use a same-domain path in production, such as `/__clerk`. Strip that prefix when forwarding to `https://frontend-api.clerk.dev`, preserve the request body and headers, and set `Clerk-Proxy-Url` to the full public proxy URL, `Clerk-Secret-Key` to the server's secret key, and `X-Forwarded-For` to the original client IP. Once the proxy is running, register it in **Domains** or send `PATCH /v1/domains/{domain_id}` with `{"proxy_url":"https://app.example.com/__clerk"}` to trigger validation.

### Proxied cookies and asset responses

`@clerk/backend` 3.2.3 preserves multiple `Set-Cookie` headers through the Frontend API proxy. The same release fixes `ERR_CONTENT_DECODING_FAILED` on proxied assets by requesting uncompressed responses and removing headers invalidated by automatic decompression.

### Satellite session synchronization

Sign-in and sign-up run on the primary domain. With the default `satelliteAutoSync: false`, generate the satellite's auth links using `buildSignInUrl()` and `buildSignUpUrl()`. These helpers add the `__clerk_synced=false` sync trigger to the return URL. Set `satelliteAutoSync: true` to sync on the first visit by redirecting through the primary even for signed-out visitors. After initial sync, signing out from either domain signs out across the domains.

`@clerk/clerk-js` 6.3.3 and `@clerk/backend` 3.2.3 fix a Core 3 regression where omitting `satelliteAutoSync` could still trigger automatic synchronization.

### Satellite deployment and redirect configuration

Share the instance keys across apps and add satellite origins to `allowedRedirectOrigins` on the primary provider. In development, point the satellite's `signInUrl` and `signUpUrl` to absolute URLs on the primary. When configuring a Next.js satellite through properties, apply the satellite options on both `<ClerkProvider>` and `clerkMiddleware()`. Next.js, TanStack Start, and Nuxt support server-rendered satellites. Other React setups can use client-only rendering.

In production, add the satellite's `clerk` CNAME through the Dashboard's DNS instructions. For a proxied satellite, register the proxy URL on the satellite's domain record and use `proxyUrl` in place of `domain` in the satellite app.

## Chrome extension clients and synchronization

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
