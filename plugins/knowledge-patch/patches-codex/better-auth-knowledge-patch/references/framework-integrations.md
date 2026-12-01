# Framework and Runtime Integrations

[Return to the skill index](../SKILL.md).

## SvelteKit

### Explicit SvelteKit integration inputs (1.3.0)

Pass SvelteKit’s `building` flag and `getRequestEvent` explicitly. Register the server-action cookie helper with `getRequestEvent` as its argument.

```ts
import { getRequestEvent } from "$app/server";
import { betterAuth } from "better-auth";
import { sveltekitCookies } from "better-auth/svelte-kit";

export const auth = betterAuth({ plugins: [sveltekitCookies(getRequestEvent)] });
```

### SvelteKit request locals and cookie helper compatibility

To make auth data available to server loads and actions, call `auth.api.getSession({ headers: event.request.headers })` in `handle`, then assign its `user` and `session` to `event.locals` before delegating to `svelteKitHandler`. The server-action cookie plugin goes last in `plugins` and requires SvelteKit 2.20.0 or later for `getRequestEvent`.

### SvelteKit 3 compatibility (2026-10-better-auth-release-notes)

The core package includes SvelteKit 3 in its supported peer dependency range as of 1.7.8. [Peer dependency range](https://github.com/better-auth/better-auth/pull/11488)

## TanStack Start

### TanStack Start cookies for Solid

In a TanStack Start app using Solid, import `tanstackStartCookies` from `better-auth/tanstack-start/solid` and register `tanstackStartCookies()` last in `plugins` so server-side sign-in and sign-up can set cookies.

### TanStack Start session checks on navigation

Call a server function from a route's `beforeLoad` so it checks the session on client navigation as well as the initial load. Use a pathless layout to share the redirect across routes and validate the session inside protected server functions as well.

```ts
const getSession = createServerFn({ method: "GET" }).handler(() =>
  auth.api.getSession({ headers: getRequestHeaders() }),
);
```

## Expo

### Expo session dependency (1.4.0)

Run `npx expo install expo-network` for `useSession` polling on Expo.

### Expo native client and cookie matching

Pair `expo()` from `@better-auth/expo` on the server with `expoClient()` from `@better-auth/expo/client` in the React auth client. Register the scheme in `app.json` and in the server's `trustedOrigins` as `myapp://`. If a custom server cookie prefix or passkey challenge cookie is used, include its prefix in the client's `cookiePrefix` list so the client picks up those cookies.

```ts
import { createAuthClient } from "better-auth/react";
import { expoClient } from "@better-auth/expo/client";
import * as SecureStore from "expo-secure-store";

export const authClient = createAuthClient({
  baseURL: "https://auth.example.com",
  plugins: [expoClient({ scheme: "myapp", storage: SecureStore })],
});
```

### Expo social callbacks and native requests

The Expo client converts a relative social `callbackURL` to a deep link. On iOS and Android, navigate explicitly after `signIn.social` resolves successfully. For native fetches to your own protected endpoints, pass the stored cookie explicitly.

```ts
await fetch("https://auth.example.com/api/me", {
  headers: { Cookie: authClient.getCookie() },
  credentials: "omit",
});
```

## Cloudflare Workers

### Cloudflare Workers and AsyncLocalStorage (1.4.0)

Enable AsyncLocalStorage in `wrangler.toml` with `nodejs_compat` and a compatibility date of `2024-09-23` or later. The `nodejs_als` flag enables AsyncLocalStorage alone.

```toml
compatibility_flags = ["nodejs_compat"]
compatibility_date = "2024-09-23"
```

## Electron

### Electron browser sign-in (1.5-guide)

Add `electron()` from `@better-auth/electron` to the server's plugins. Set the client plugin's `protocol` to your app's custom scheme. `requestAuth()` opens the system browser and handles the authorization-code callback and cookie exchange.

```ts
import { createAuthClient } from "better-auth/client";
import { electronClient } from "@better-auth/electron/client";

const authClient = createAuthClient({
  plugins: [electronClient({ protocol: "com.example.myapp" })],
});
await authClient.requestAuth();
```

### Electron browser callback

Register `electronProxyClient` from `@better-auth/electron/proxy` on the web client. Match its `protocol` and `callbackPath` with the desktop client, trust the registered scheme on the server as `com.example.app:/`, and keep `clientID` consistent across all three plugins.

Run `authClient.ensureElectronRedirect()` on the web callback page. Preserve `client_id`, `state`, `code_challenge`, and `code_challenge_method` in `fetchOptions.query` when starting web sign-in or calling `authClient.electron.transferUser` for someone already signed in.

### Electron preload and renderer access

Call the desktop client's `setupMain()` before Electron is ready and call `setupRenderer()` from `@better-auth/electron/preload` in the preload script. In a sandboxed renderer, bundle that import into the preload and use the IPC bridges to keep the auth client and session cookies in the main process.

`authClient.$Infer.Bridges` supplies types for the bridged `Window` methods. Use `electronClient({ sanitizeUser })` to remove sensitive user fields before they cross the bridge.

### Electron manual code exchange

If a deep link fails, display the short-lived 32-character code returned by `authClient.electron.getAuthorizationCode()` on the web. After initiating the flow with `requestAuth()`, call `window.authenticate({ token: code })` in Electron to exchange it using the stored PKCE verifier and state.

## Express, Fastify, Elysia, and Encore

### Express 5 auth route

Mount the auth handler on a named wildcard before `express.json()` so the handler can read the original request body.

```ts
import { toNodeHandler } from "better-auth/node";

app.all("/api/auth/{*any}", toNodeHandler(auth));
app.use(express.json());
```

### Elysia session macros

Mount the handler in an Elysia plugin and use an `auth` macro to inject the validated user and session into routes that opt in.

```ts
const betterAuth = new Elysia({ name: "better-auth" }).mount(auth.handler).macro({
  auth: {
    async resolve({ status, request }) {
      const session = await auth.api.getSession({ headers: request.headers });
      return session ?? status(401);
    },
  },
});
new Elysia().use(betterAuth).get("/me", ({ user }) => user, { auth: true });
```

### Encore raw auth routes and gateway sessions

Use `api.raw` with the Node adapter for the auth endpoint. For app endpoints, install a `Gateway` auth handler that passes the incoming cookie to `auth.api.getSession` and throws `APIError.unauthenticated` when the session is missing, then mark the endpoints `auth: true` and read the returned identity with `getAuthData()`.

```ts
import { toNodeHandler } from "better-auth/node";

export const authEndpoint = api.raw(
  { expose: true, path: "/api/auth/*path", method: "*" },
  toNodeHandler(auth),
);
```

### Fastify request conversion

For a Fastify `GET` and `POST` auth catch-all, construct a Fetch `Request` with `fromNodeHeaders(request.headers)` from `better-auth/node` and serialize any parsed JSON body. Pass it to `auth.handler` and send its status, headers, and body back through `reply`. The same header conversion works for `auth.api.getSession` in Fastify or Express routes.

## Convex and Next.js

### Convex local component

Install `@convex-dev/better-auth`, register `defineComponent("betterAuth")` from `convex/betterAuth/convex.config.ts` with `app.use(betterAuth)`, and set the Convex auth provider to `getAuthConfigProvider()`. Build the auth options from the Convex function context using the component adapter and `convex({ authConfig })`, with `SITE_URL` and `BETTER_AUTH_SECRET` set on the Convex deployment.

```ts
// convex/betterAuth/auth.ts
const authComponent = createClient<DataModel, typeof schema>(
  components.betterAuth,
  { local: { schema } },
);
```

Export `options = createAuthOptions({} as GenericCtx<DataModel>)` for `npx auth generate --config ./convex/betterAuth/auth.ts --output ./convex/betterAuth/schema.ts`. Export the component's adapter operations from `createApi(schema, createAuthOptions)` and register its HTTP routes with `authComponent.registerRoutes(http, createAuth)`.

### Convex authentication in Next.js

Initialize `convexBetterAuthNextJs({ convexUrl, convexSiteUrl })` with the Convex deployment and HTTP-action URLs respectively, then export `{ GET, POST } = handler` from the auth catch-all route. Pair the browser's `convexClient()` plugin with `ConvexBetterAuthProvider`, and pass it the token returned by the server's `getToken()` for SSR.

Run direct `auth.api` calls inside Convex functions. Next.js server code calls those functions through helpers such as `fetchAuthQuery` and `fetchAuthMutation`. Use `preloadAuthQuery` with `usePreloadedAuthQuery` for SSR data and check `ctx.auth.getUserIdentity()` inside Convex functions that expose protected data.

### Next.js proxy and cookie checks

Next.js 16 uses the Node.js runtime for `proxy.ts` and renames the exported `middleware` function to `proxy`. If you use `getSessionCookie` for optimistic redirects, pass your custom `cookieName` and `cookiePrefix` explicitly. Validate the session with `auth.api.getSession({ headers: await headers() })` inside protected pages and actions.

## Hono, Lynx, and NestJS

### Cross-site cookies with Hono

For an auth server on a different site, set `advanced.defaultCookieAttributes` to `{ sameSite: "none", secure: true, partitioned: true }` for partitioned cookies. To target just the session token, set those attributes under `advanced.cookies.sessionToken.attributes`. Register credentialed CORS before the Hono routes and set `init.credentials` on the RPC client.

```ts
const client = hc<AppType>("https://auth.example.com", {
  init: { credentials: "include" },
});
```

### Lynx reactive auth client

Import `createAuthClient` from `better-auth/lynx` in projects using `@lynx-js/react`. The client provides a reactive `useSession()` hook for Lynx components and accepts the usual client plugins.

### NestJS auth module and global guard

Install `@thallesp/nestjs-better-auth` and add `AuthModule.forRoot({ auth })` to your root module. Start Nest with its body parser disabled so the auth handler receives the raw request.

```ts
const app = await NestFactory.create(AppModule, { bodyParser: false });
```

The module protects routes by default. Use `@AllowAnonymous()` for public routes, `@OptionalAuth()` for routes that accept either identity state, and `@Session()` to inject the session into a controller method.

## Nitro and Nuxt

### Nitro and Nuxt auth handlers

Forward the Web Request from `toWebRequest(event)` to `auth.handler`. Place the catch-all in `server/routes/api/auth/[...all].ts` for Nitro or `server/api/auth/[...all].ts` for Nuxt.

```ts
export default defineEventHandler((event) => auth.handler(toWebRequest(event)));
```

### Nuxt SSR sessions

In Nuxt setup code and route middleware, use `await authClient.useSession(useFetch)` for SSR and read `session.value` when checking the returned data ref in middleware.

## Waku

### Waku server-action cookies

Add a last-in-order auth plugin with an after hook that stores `Set-Cookie` values in Waku's request context. In Waku middleware, append them after `await next()` so direct `auth.api` calls in server actions can set browser cookies.

```ts
// In the plugin's after hook, with matcher: () => true
handler: createAuthMiddleware(async (ctx) => {
  if ("_flag" in ctx && ctx._flag === "router") return;
  const cookies = ctx.context.responseHeaders?.getSetCookie() ?? [];
  if (cookies.length) getContextData().betterAuthSetCookies = cookies;
})

// In the Waku middleware
await next();
for (const cookie of (getContextData().betterAuthSetCookies as string[] | undefined) ?? []) {
  c.header("set-cookie", cookie, { append: true });
}
```

### Waku request-scoped sessions

Read headers from `getContext().req.headers` and memoize the `auth.api.getSession` promise in `getContextData()` to share one lookup among server components and actions in the request. Waku uses file-level `"use server"` for actions. Handle authentication redirects for React Server Component requests inside the server component, since the `.txt` requests do not handle ordinary middleware redirects.

## Routing and scaffolding

### Trailing-slash route matching

Set `advanced.skipTrailingSlashes: true` to ignore trailing slashes during auth route matching. The default is `false`.

### Remix and React Router auth scaffolding (2026-11-better-auth-release-notes)

In 1.7.15, `auth init` generates `app/routes/api.auth.$.ts` as a resource route that mounts the existing `auth.handler`. [Route scaffolding](https://github.com/better-auth/better-auth/pull/12118)
