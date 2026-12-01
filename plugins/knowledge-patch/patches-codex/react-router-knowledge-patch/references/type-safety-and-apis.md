# Type Safety and APIs

Load this reference for type safety and apis. Version labels distinguish migration steps and behavior changes; unstable and experimental labels are retained where applicable.

## Removed and renamed type exports

### Renamed and consolidated types

*Source: `7.0.0`.*

Use `NavigationType` for the former `@remix-run/router` `Action` export and `PageLinkDescriptor` for `PrefetchPageDescriptor`. Replace `AppData` with `unknown` and `ServerRuntimeMeta*` types with their `Meta*` equivalents. `RouteManifest` lookups can now be `undefined`.

### Router and path type exports (7.0.0)

Import `RemixRouter` from `react-router` for the type formerly exported as `Router` by `@remix-run/router`. The standalone `Hash`, `Pathname`, and `Search` type exports from `react-router` are removed. [Type export changes](https://github.com/remix-run/react-router/pull/11840)

### Removed generated `Info` export

*Source: `7.6.0`.*

Starting in 7.6.1, generated `+types/*` modules drop the unstable `Info` export. Use the generated `Route` types for route-module arguments and props.

### Remix adapter type for defining individual routes

*Source: `7.7.0`.*

Import `DefineRouteFunction` from `@react-router/remix-config-routes-adapter` to type a helper that receives the callback for defining a single route. `DefineRoutesFunction` remains available for the enclosing function.

### Network Information API typing (7.6.0)

React Router removes its global `Navigator` declaration for `navigator.connection.saveData`. If your TypeScript code relied on that declaration, supply the Network Information API types in your app. [Navigator declaration removal](https://github.com/remix-run/react-router/pull/13512)

### Node types in browser projects

*Source: `7.8.0`.*

React Router's declarations work in TypeScript projects that omit `@types/node`.

## Generating route types

### Type generation in a custom dev server

A custom development server that calls Vite's `createServer()` with the React Router plugin automatically keeps route types up to date. Run `react-router typegen --watch` when you need a standalone type watcher. [Typegen watch](https://reactrouter.com/explanation/type-safety#--watch)

### Route typegen inputs

*Source: `7.6.0`.*

Starting in 7.6.1, keep route files inside the configured app directory for type generation. Version 7.6.2 adds typegen support for route file extensions like `.mdx`.

### Types for the virtual server build

*Source: `7.4.0`.*

`@react-router/dev` generates types for `virtual:react-router/server-build`, so a custom server can import the virtual build with TypeScript checking. Use 7.4.1 if your TypeScript config sets `moduleDetection` to `"force"`.

### TypeScript module resolution in 7.0.2

*Source: `7.0.0`.*

`@react-router/dev` 7.0.2 supports the TypeScript `moduleResolution` settings `Node16` and `NodeNext`.

### Descendant route types in 7.0.2

*Source: `7.0.0`.*

Generated `matches` and `params` types in 7.0.2 are widened to account for child matches and their path parameters, which were already present at runtime.

### Generated types for repeated path parameters

*Source: `7.2.0`.*

Type generation now models the last occurrence of a repeated parameter as a single value. For `/a/:id/b/:id?/c/:id`, the generated `params.id` describes the final segment.

### Unions in generated route types

*Source: `7.6.0`.*

Starting in 7.6.1, typegen combines the types of alternate paths that reference the same route module. Generated `params` also preserve which descendant params occur together, so a `typeof params.first === "string"` check can narrow other required params from the same descendant branch.

### `matches` types in arrow-function route components

*Source: `2026-11-react-router-release-notes`.*

TypeScript now resolves `matches` from `Route.ComponentProps` when an arrow-function route component reads it, including when the component destructures `matches` from its props. [Route component types](https://github.com/remix-run/react-router/pull/15163)

## Metadata and match data

### Removed `data` fields from metadata and matches

*Source: `8.0.0`.*

Replace any remaining reads of the removed `data` field with `loaderData` in `MetaArgs`, `MetaMatch`, their generated `Route.*` equivalents, `Route.ComponentProps.matches`, and `UIMatch` values from `useMatches()`.

### `loaderData` on matches and metadata

*Source: `7.8.0`.*

Use `loaderData` in `MetaArgs`, `MetaMatch`, their generated `Route.*` equivalents, `Route.ComponentProps.matches`, and `UIMatch` values from `useMatches()`. The old `data` fields are deprecated, and a match's `loaderData` can be `undefined` when its loader throws to an error boundary.

### Generated metadata types in 7.8.1

*Source: `7.8.0`.*

The generated `Route.MetaArgs` type adds `undefined` to the type of `loaderData` only when the route exports an `ErrorBoundary`.

### Optional data in `Route.MetaArgs`

*Source: `7.6.0`.*

Starting in 7.6.1, `data` can be `undefined`. Account for a loader throwing to its own error boundary or a no-match 404 that renders root metadata without running the root loader.

### Multiple JSON-LD schemas in one meta script

*Source: `7.16.0`.*

A `MetaDescriptor` value for `"script:ld+json"` can be a single object or an array of objects. `<Meta />` emits the array in a single `<script type="application/ld+json">` element. [JSON-LD array support](https://github.com/remix-run/react-router/pull/15082)

```ts
import type { MetaDescriptor } from "react-router";

export function meta(): MetaDescriptor[] {
  return [
    {
      "script:ld+json": [
        { "@context": "https://schema.org", "@type": "WebSite", name: "Example" },
        { "@context": "https://schema.org", "@type": "Organization", name: "Example" },
      ],
    },
  ];
}
```

## Inferring loader, action, and fetcher data

### Fetcher generic migration

*Source: `7.0.0`.*

When migrating `useFetcher<LoaderData>()` from v6, use `useFetcher<typeof loader>()` to infer the fetcher's data from the loader. Use `typeof action` for action data.

### Loader data types exclude redirects

*Source: `7.1.0`.*

A loader that returns either data or `redirect(...)` contributes only the data branch to the inferred loader data type. Starting in 7.1.2, this inference also avoids the `redirectSymbol` type that caused TS4058 in some projects.

### Client-loader types in `useRouteLoaderData`

*Source: `7.6.0`.*

Starting in 7.6.3, annotate the `clientLoader` parameter with `Route.ClientLoaderArgs` so `useRouteLoaderData<typeof clientLoader>` preserves client-only values such as functions in its inferred result.

```tsx
import { useRouteLoaderData } from "react-router";
import type { Route } from "./+types/example";

export function clientLoader(_: Route.ClientLoaderArgs) {
  return { greeting: () => "hello" };
}

export default function Example() {
  const data = useRouteLoaderData<typeof clientLoader>("routes/example");
  return <p>{data?.greeting()}</p>;
}
```

### Read-only collection types in 7.8.2

*Source: `7.8.0`.*

Server response data preserves `ReadonlyMap` and `ReadonlySet` in its TypeScript types.

### Serialization types for library authors

*Source: `7.2.0`.*

Use the `unstable_SerializesTo` brand type from `react-router` to describe the serialized form of a type supported by `turbo-stream`.

### Required brand on `unstable_SerializesTo`

*Source: `7.3.0`.*

The brand is now required so that ordinary `Record` values retain their inferred types in loader and action data. If a direct assertion fails, use `value as unknown as unstable_SerializesTo<T>`.

### Typed route data (unstable)

*Source: `7.9.0`.*

In Framework Mode, 7.9.4 adds `unstable_useRoute(id)`, which uses generated route types to check the ID and infer optional `loaderData` and `actionData`. It returns `undefined` for unmatched routes except `root`, and calling it without an ID selects the current route with data typed as `unknown`. Version 7.9.5 also infers the route's `handle` type.

```tsx
import { unstable_useRoute } from "react-router";

export function AdminMessage() {
  const admin = unstable_useRoute("routes/admin");
  return <p>{admin?.loaderData?.message}</p>;
}
```

## Route component props and stubs

### Error boundary props in 7.0.1

*Source: `7.0.0`.*

Starting in 7.0.1, a Framework Mode route's `ErrorBoundary` receives its error as the `error` prop.

### Route component props in `createRoutesStub`

*Source: `7.6.0`.*

A component rendered by a route stub can read the stub's loader result from `loaderData`. Render `<RoutesStub />` in the test.

```tsx
import { createRoutesStub } from "react-router";

const RoutesStub = createRoutesStub([
  {
    path: "/",
    loader: () => ({ message: "hello" }),
    Component({ loaderData }) {
      const { message } = loaderData as { message: string };
      return <p>{message}</p>;
    },
  },
]);
```

### Framework route component types in `createRoutesStub`

*Source: `7.13.0`.*

Starting in 7.13.2, `createRoutesStub` accepts Framework Mode route components declared with the generated `Route.ComponentProps` type. [Route stub component typing](https://github.com/remix-run/react-router/pull/14892)

## Constructing typed links and paths

### Type-safe links to configured routes

*Source: `7.2.0`.*

In Framework Mode, `href` checks the path pattern and its parameter names against your route config. Pass the configured pattern, including the `?` for an optional segment.

```tsx
import { href, Link } from "react-router";

export function AboutLink() {
  return <Link to={href("/:lang?/about", { lang: "en" })}>About</Link>;
}
```

### `href()` optional segments and splats

*Source: `7.6.0`.*

Starting in 7.6.2, choose a concrete form for each optional static segment and keep `?` on optional dynamic segments. Version 7.6.1 briefly required concrete forms for dynamic segments too and fixed splat substitution via the `"*"` key.

```ts
import { href } from "react-router";

// Configured routes: /users/:id?/edit? and /products/*
href("/users/:id?", { id: 1 }); // /users/1
href("/users/:id?/edit"); // /users/edit
href("/products/*", { "*": "/1/edit" }); // /products/1/edit
```

### Suffixed and optional `href()` patterns

*Source: `7.9.0`.*

`href()` handles a dynamic parameter followed by a file extension and a route whose only segment is an optional parameter.

```ts
import { href } from "react-router";

href("/reports/:id.pdf", { id: "42" }); // /reports/42.pdf
href("/:lang?"); // /
```

### URL encoding in `href()`

*Source: `8.2.0`.*

`href()` now stringifies and URL-encodes raw parameter values like `generatePath()`. Splat values preserve slash separators and encode each segment separately.

```ts
import { href } from "react-router";

// With /products/:id and /files/* configured:
href("/products/:id", { id: "a/b" }); // "/products/a%2Fb"
href("/files/*", { "*": "reports/Q1 summary.pdf" }); // "/files/reports/Q1%20summary.pdf"
```

### Escaped `generatePath()` parameters in 7.8.2

*Source: `7.8.0`.*

`generatePath()` escapes interpolated parameter values when building the path.

### Suffixed parameters in `generatePath`

*Source: `7.12.0`.*

`generatePath()` interpolates a dynamic parameter followed by a literal suffix in the same segment. [Suffixed parameters](https://github.com/remix-run/react-router/pull/14269)

```ts
import { generatePath } from "react-router";

generatePath("/books/:id.json", { id: "42" }); // "/books/42.json"
```

### Parameter types for `generatePath` in 7.14.2

*Source: `7.14.0`.*

The parameter object must supply a string for each required path parameter. Optional parameters can be omitted, and the object can include extra keys. [Parameter type changes](https://github.com/remix-run/react-router/pull/14984)

```ts
import { generatePath } from "react-router";

generatePath("/items/:id?", {}); // "/items"
generatePath("/items/:id", { id: "42", category: "books" }); // "/items/42"
```

### Path parameter encoding (8.3.0)

`href()` and `generatePath()` now leave the path-segment characters `$ & + , ; = : @` literal. They still escape `/ ? # %`, whitespace, and non-ASCII characters in named parameters. [Encoding change](https://github.com/remix-run/react-router/pull/15310)

```ts
import { generatePath } from "react-router";

generatePath("/releases/:version", { version: "1.0.0+1" }); // "/releases/1.0.0+1"
```

## Navigation, router state, and search parameters

### Navigation state narrows TypeScript types

*Source: `7.16.0`.*

The return type of `useNavigation()` is a discriminated union. Checking `navigation.state` narrows the associated fields, so after handling `"idle"`, TypeScript knows that `navigation.location` is defined. [Navigation return type](https://github.com/remix-run/react-router/pull/15095)

```tsx
import { useNavigation } from "react-router";

export function PendingRoute() {
  const navigation = useNavigation();
  if (navigation.state === "idle") return null;
  return <p>Loading {navigation.location.pathname}</p>;
}
```

### Active and pending router state in 7.15.1 (unstable)

*Source: `7.15.0`.*

`unstable_useRouterState()` requires a data router and works in Data, Framework, and RSC modes. `active` always contains `location`, `searchParams`, `params`, `matches`, and navigation `type`, while `pending` is populated during navigation and also exposes loading or submission `state` and submission fields such as `formData`, `json`, and `text`. [Router state hook](https://github.com/remix-run/react-router/pull/15017)

```tsx
import { unstable_useRouterState } from "react-router";

export function RouteStatus() {
  const { active, pending } = unstable_useRouterState();
  return <p>{pending?.location.pathname ?? active.location.pathname}</p>;
}
```

### Isolated `setSearchParams` updater values

*Source: `7.7.0`.*

The functional updater passed to `setSearchParams` receives a copy of the current `URLSearchParams`. Mutating and returning that copy leaves the hook's current value in sync with the URL if a navigation blocker cancels the update.

### History constructors for v6 migrations

*Source: `7.12.0`.*

`react-router` exports `UNSAFE_createMemoryHistory` and `UNSAFE_createHashHistory` alongside `UNSAFE_createBrowserHistory`. Use these exports to carry a custom history through a v6-to-v7 migration with `unstable_HistoryRouter`. [History exports](https://github.com/remix-run/react-router/pull/14663)

## Form event and state types

### Form submit handler types (8.0.0)

React Router's form props inherit `onSubmit` from React's form element props after removing the override in `SharedFormProps`. The installed React types now determine the event type inferred in `<Form onSubmit={...}>`. [Form prop types](https://github.com/remix-run/react-router/pull/14932)

### React form-state typing

*Source: `8.2.0`.*

React Router's form-state typings now use `ReactFormState` in place of `unknown`.
