# Middleware and Context

Load this reference for middleware and context. Version labels distinguish migration steps and behavior changes; unstable and experimental labels are retained where applicable.

## Enabling middleware and migrating server context

### Middleware is always enabled

*Source: `8.0.0`.*

Remove `future.v8_middleware`, the Data Mode `Future.v8_middleware` module augmentation, and references to `UNSAFE_MiddlewareEnabled` (`MiddlewareEnabled`). Loaders, actions, and middleware always receive a `RouterContextProvider` as `context`, so custom servers must make `getLoadContext` return a provider instance.

### Removed `AppLoadContext` export in 8.0.1

*Source: `8.0.0`.*

Starting in 8.0.1, `react-router` removes the obsolete `AppLoadContext` export. Use `RouterContextProvider` for server request context.

### Stable middleware and context APIs

*Source: `7.9.0`.*

Replace `unstable_createContext`, `unstable_RouterContextProvider`, and the browser router option or `<HydratedRouter>` prop `unstable_getContext` with `createContext`, `RouterContextProvider`, and `getContext`. In Framework Mode, opt in with `future.v8_middleware` and use the route exports `middleware` and `clientMiddleware`. Version 7.9.1 aligns the TypeScript `Future` key with `v8_middleware`. [Middleware guide](https://reactrouter.com/how-to/middleware)

```ts
// react-router.config.ts
export default { future: { v8_middleware: true } };
```

### Incremental migration from `AppLoadContext` in v7

Move the legacy fields to a `RouterContextProvider` module augmentation and copy them onto the provider returned by `getLoadContext` so existing handlers can keep using property access during migration. The augmentation also affects browser types, so client handlers that read those fields need client `getContext` to supply them. [Migrating from AppLoadContext](https://reactrouter.com/how-to/middleware#migration-from-apploadcontext)

```ts
import { RouterContextProvider } from "react-router";

declare module "react-router" {
  interface RouterContextProvider {
    locale: string;
  }
}

export function getLoadContext() {
  return Object.assign(new RouterContextProvider(), { locale: "en" });
}
```

### Middleware context factories (unstable)

*Source: `7.8.0`.*

Return an `unstable_RouterContextProvider` from client `unstable_getContext` callbacks and, with `future.unstable_middleware`, from server adapters' `getLoadContext`. The `unstable_InitialContext` type is removed, and loaders, actions, and middleware receive a `Readonly<unstable_RouterContextProvider>` whose values you write with `context.set(key, value)`.

```tsx
import { createBrowserRouter, unstable_createContext, unstable_RouterContextProvider } from "react-router";

const locale = unstable_createContext<string>();
const router = createBrowserRouter(routes, {
  unstable_getContext() {
    const context = new unstable_RouterContextProvider();
    context.set(locale, "en");
    return context;
  },
});
```

### Client-side data context (unstable)

*Source: `7.3.0`.*

Framework Mode's `clientLoader` and `clientAction`, and Library Mode's `loader` and `action`, receive an `unstable_RouterContextProvider` as `context`, with typed keys created by `unstable_createContext`. Each navigation or fetcher call gets a fresh provider, which you can seed with an `unstable_InitialContext` map returned by `unstable_getContext` on `createBrowserRouter` or `<HydratedRouter>`.

```ts
import { createBrowserRouter, unstable_createContext } from "react-router";

const localeContext = unstable_createContext<string>();

const router = createBrowserRouter(routes, {
  unstable_getContext: () => new Map([[localeContext, "en"]]),
});
// In a loader or action, read the value with context.get(localeContext).
```

### Server context migration with middleware (unstable)

*Source: `7.3.0`.*

Enabling middleware replaces the `AppLoadContext` object in server loaders and actions with a typed context provider. A custom server's `getLoadContext` must return an `unstable_InitialContext` map whose keys can be read with `context.get()` in middleware and route handlers.

```ts
import { unstable_createContext, type unstable_InitialContext } from "react-router";

export const requestIdContext = unstable_createContext<string>();

export function getLoadContext(): unstable_InitialContext {
  return new Map([[requestIdContext, crypto.randomUUID()]]);
}
```

### Route middleware registration (unstable)

*Source: `7.3.0`.*

In `react-router.config.ts`, set `future.unstable_middleware` and augment React Router's `Future` interface to enable its types. Framework route modules export `unstable_middleware` and `unstable_clientMiddleware` arrays for server and client middleware respectively, while Library Mode route objects use `unstable_middleware` for client middleware.

```ts
import type { Config } from "@react-router/dev/config";

declare module "react-router" {
  interface Future {
    unstable_middleware: true;
  }
}

export default {
  future: { unstable_middleware: true },
} satisfies Config;
```

### Automatic future-flag types

*Source: `7.6.0`.*

Framework type generation now derives the `react-router` `Future` augmentation from `react-router.config.ts`. Remove the manual `interface Future` augmentation previously needed for `future.unstable_middleware`.

### Data Mode middleware registration in 7.8.2 (unstable)

*Source: `7.8.0`.*

Register Data Mode client middleware on route objects with `unstable_middleware` and remove `future.unstable_middleware` from `createBrowserRouter` options. Framework Mode uses the flag in `react-router.config.ts`.

## Registering and lazily loading middleware

### Middleware on JSX routes

*Source: `7.9.0`.*

Starting in 7.9.2, `createRoutesFromElements` supports the `middleware` prop on `<Route>` when building routes for a data router.

### Lazy client middleware migration (unstable)

*Source: `7.5.0`.*

React Router removed `route.unstable_lazyMiddleware` in 7.5.0. Move the function that loads the middleware array to `route.lazy.unstable_middleware` using the object form of `lazy`.

### Lazy route middleware migration in 7.4.1 (unstable)

*Source: `7.4.0`.*

If you returned `unstable_middleware` from `route.lazy`, move that middleware loading to the route object's `unstable_lazyMiddleware` function in 7.4.1.

## Context and middleware in route stubs

### Middleware-enabled route stubs

*Source: `7.9.0`.*

Starting in 7.9.2, pass `future={{ v8_middleware: true }}` to the component returned by `createRoutesStub` to enable middleware context typing in tests.

```tsx
<RoutesStub future={{ v8_middleware: true }} />
```

### Context in `createRoutesStub` with unstable middleware

*Source: `7.7.0`.*

With `unstable_middleware` enabled, replace any context factory passed as the second argument with an instantiated `unstable_RouterContextProvider`. With middleware disabled, pass an `AppLoadContext` object as the second argument.

```tsx
import {
  createRoutesStub,
  unstable_createContext,
  unstable_RouterContextProvider,
} from "react-router";

const locale = unstable_createContext<string>();
const context = new unstable_RouterContextProvider();
context.set(locale, "en");
const Stub = createRoutesStub([{ path: "/", Component: () => null }], context);
```

## Execution and request scope

### Server middleware on client navigation

Framework Mode runs server middleware for document requests even when there are no loaders. After hydration, server middleware runs only when the router makes a `.data` request, so add a server loader to the route with the middleware when a client navigation would otherwise have no server handler to call. [When server middleware runs](https://reactrouter.com/how-to/middleware#server-middleware)

```ts
export function loader() {
  return null;
}
```

### Context sharing on form submissions

A document POST shares one server context between the action and the loaders that follow. A hydrated submission uses separate server contexts for the action POST and the loader revalidation GET, while the client action and client loaders can share the browser context for that submission. [Sharing context between action and loader](https://reactrouter.com/how-to/middleware#sharing-context-between-action-and-loader)

### Calling `next()` once

Calling `next()` a second time in the same middleware invocation throws. [The next function](https://reactrouter.com/how-to/middleware#the-next-function)

### Middleware continuation and responses (unstable)

*Source: `7.3.0`.*

Call `await next()` to run the remaining middleware and route handlers, omit it for work that only runs before the handlers, or throw `redirect(...)` to stop the chain. For `Route.unstable_MiddlewareFunction`, `next()` yields the outgoing `Response`, which middleware can modify or replace, while for `Route.unstable_ClientMiddlewareFunction`, `next()` resolves without a response.

### Short-circuiting server middleware (unstable)

*Source: `7.8.0`.*

Server middleware can end the chain by returning a `Response` or a `data()` value before calling `next()`. Starting in 7.8.1, returned and thrown `data()` values in resource routes and middleware are converted using `Response.json()`.

### Redirects returned from client middleware

*Source: `7.11.0`.*

Client middleware can start a redirect by returning `redirect("/login")`. [Client middleware redirects](https://github.com/remix-run/react-router/pull/14598)

### Client middleware execution (unstable)

*Source: `7.8.0`.*

Client middleware now runs on client navigations even when no loaders exist. In 7.8.1, errors thrown before `next()` bubble from the shallowest ancestor that needs to load, which determines the error boundary lookup.

### Middleware on routes without loaders

*Source: `7.9.0`.*

Starting in 7.9.2, client middleware runs when the router needs an initial data load even if no route has a loader. Version 7.9.3 fixes the resulting initial 404 in Data Mode, and 7.9.5 ensures actions run on routes with middleware and no loader.

### Client middleware results in 7.8.2 (unstable)

*Source: `7.8.0`.*

`await next()` yields the router's `dataStrategy` results in client middleware, so an ancestor can post-process the results from downstream handlers.

### Single Fetch redirects through middleware in 7.8.2 (unstable)

*Source: `7.8.0`.*

Server middleware can inspect a `.data` redirect before React Router encodes it as a 202 response after the chain completes.

## Errors and lazy boundaries

### Error boundary lookup for server middleware

If server middleware throws before `next()`, boundary lookup starts at the shallowest matched route with a loader when there are loaders to run, because loader data is unavailable. If it throws after `next()`, lookup starts at the route whose middleware threw. [Middleware error handling](https://reactrouter.com/how-to/middleware#next-and-error-handling)

### Lazy boundaries for client middleware errors

*Source: `8.0.0`.*

When client middleware throws, the router loads lazy route error boundaries before propagating the error.

### Server middleware errors (unstable)

*Source: `7.8.0`.*

After React Router handles a downstream middleware error at the appropriate `ErrorBoundary`, ancestor server middleware receives the resulting `Response` from `await next()`. Starting in 7.8.1, a non-redirect `Response` thrown from middleware on a document or data request also reaches the error boundary.

### Errors thrown through middleware `next()` (unstable)

*Source: `7.4.0`.*

When downstream middleware throws, `await next()` rejects with the original error. Update any catch blocks that unwrap a `MiddlewareError` to handle the thrown value directly.

## Handler and middleware types

### Custom request-handler context typing (unstable)

*Source: `7.4.0`.*

The `RequestHandler` type now gives the `loadContext` parameter the middleware-enabled type when `unstable_middleware` is enabled.

### Server middleware return typing (unstable)

*Source: `7.4.0`.*

In 7.4.0, the result in `Route.unstable_MiddlewareFunction` is typed as `Response | undefined`. Version 7.4.1 also accepts functions that omit a return value.

### Loader and action argument types in 7.5.1 (unstable)

*Source: `7.5.0`.*

With middleware enabled, `LoaderFunctionArgs` and `ActionFunctionArgs` type `context` as the middleware context provider.

## Manual SSR responses

### Middleware responses in manual SSR (unstable)

*Source: `7.8.0`.*

Replace the `unstable_respond` option on `createStaticHandler().query()` and `.queryRoute()` with `unstable_generateMiddlewareResponse`. The callback now invokes the supplied `query(request)` or `queryRoute(request)` itself, so it can wrap loader or action execution and return the final `Response`.

```ts
const response = await staticHandler.queryRoute(request, {
  requestContext: new unstable_RouterContextProvider(),
  unstable_generateMiddlewareResponse: (queryRoute) => queryRoute(request),
});
```

## Custom data strategies

### Stable data strategy match APIs

*Source: `7.10.0`.*

In a custom `dataStrategy`, rename `match.unstable_shouldCallHandler()` and `match.unstable_shouldRevalidateArgs` to `match.shouldCallHandler()` and `match.shouldRevalidateArgs`. `match.shouldLoad` is deprecated. Use `matches.filter((match) => match.shouldCallHandler())` to select the matches that should run. [Data strategy guide](https://reactrouter.com/7.10.0/how-to/data-strategy)

### Custom data strategy hooks in 7.5.1 (unstable)

*Source: `7.5.0`.*

A custom `dataStrategy` receives `unstable_runClientMiddleware` to run client middleware. It can also use `unstable_shouldCallHandler` and `unstable_shouldRevalidateArgs` when deciding which route handlers to call.

### Missing custom data strategy results

*Source: `7.11.0`.*

When a custom `dataStrategy` leaves out a required route result, the router produces an error for that route. Include a result keyed by route ID for each handler the strategy runs. [Data strategy results](https://github.com/remix-run/react-router/pull/14627)
