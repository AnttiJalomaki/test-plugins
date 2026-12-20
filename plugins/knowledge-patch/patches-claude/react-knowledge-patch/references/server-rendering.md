# Server Rendering and Cache Lifetimes

## React Server Components and bundlers

### Unbundled Webpack entry points
Version boundary: Removed in 19.3.0

The `react-server-dom-webpack/*.unbundled` entry points moved to the private `react-server-dom-unbundled` package.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Server Components in library exports
Version boundary: Added in 19

Libraries that ship Server Components can target React 19 as a peer dependency and expose a `react-server` export condition for frameworks that support the Full-stack React Architecture.

Source: <https://react.dev/blog/2024/12/05/react-19>

### Server Components bundler integration
Version boundary: Added in 19.1.0

Parcel projects can use `react-server-dom-parcel` to integrate Server Components. Server Components client builds also expose `registerServerReference` for registering server references.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Server Components bundler compatibility
Version boundary: Added in 19.2.0

The Webpack integration supports `.mjs` files, and Turbopack server references support async modules.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Turbopack chunk format
Version boundary: Added in 19.3.0

The Server Components integration supports Turbopack’s experimental array format for chunks.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Client context providers in Server Components
Version boundary: Added in 19.3.0

A Server Component can render a context provider imported from a client module.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Render an exported context object directly
Version boundary: unversioned, documented as of 2026-12-21

Server Components cannot create context. Export the context object itself from a `'use client'` module and use it as the JSX provider tag in the Server Component. Client Components inside the provider can read the value with `use` or `useContext`.

```jsx
// user-context.js
'use client';

import { createContext } from 'react';

export const UserContext = createContext(null);
```

```jsx
// layout.jsx
import { UserContext } from './user-context.js';

export default function Layout({ children }) {
  return <UserContext value="Ada">{children}</UserContext>;
}
```

Source: <https://react.dev/reference/rsc/server-components>

### Missing `FormData` entries in Server Actions
Version boundary: Changed in 19.0.7, 19.1.8, and 19.2.7

These releases restore `FormData` entries that could go missing in Server Actions in 19.0.6, 19.1.7, and 19.2.6, respectively.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Error fields in Server Components
Version boundary: Added in 19.3.0

The Server Components transport supports `Error.cause` and `AggregateError.errors` when serializing errors.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Source locations in Server Components stack filters
Version boundary: Changed in 19.2.0

The Server Components `filterStackFrame` callback now receives the frame’s line and column numbers, so it can filter individual source locations.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Server Components render time origin
Version boundary: Added in 19.3.0

In development, pass `startTime` in the Server Components render options to override the request’s time origin.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Partial Server Components streams
Version boundary: Added in 19.3.0

Use the unstable Flight client option `unstable_allowPartialStream: true` to accept a partial Server Components stream.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

## Prerendering and streaming

### Legacy static Node stream renderer
Version boundary: Removed in 19.0.0

React DOM Server removed `renderToStaticNodeStream()`. React 18.3.0 already emitted a deprecation warning for it.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Static HTML streams wait for data
Version boundary: Added in 19.0.0

Use `prerender` from `react-dom/static` for Web Streams or `prerenderToNodeStream` for Node.js streams. Both wait for all data to load before returning the static HTML stream, which you can send as a streaming response.

```jsx
import { prerender } from 'react-dom/static';

async function renderPage() {
  const { prelude } = await prerender(<p>Hello</p>);
  return new Response(prelude, {
    headers: { 'content-type': 'text/html' },
  });
}
```

Source: <https://react.dev/blog/2024/12/05/react-19>

### Experimental Server Components prerendering
Version boundary: Added in 19.1.0

The experimental `unstable_prerender` API prerenders React Server Components on the server.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Resume a partial prerender
Version boundary: Added in 19.2

Pass an `AbortController` signal to `prerender`, serve the returned `prelude` as the shell, and save `postponed` to resume rendering later. Use `resume` to stream the remaining content or `resumeAndPrerender` from `react-dom/static` to get a static HTML `prelude`. The Node Streams equivalents are `resumeToPipeableStream` from `react-dom/server` and `resumeAndPrerenderToNodeStream` from `react-dom/static`.

```jsx
import { resume } from 'react-dom/server';
import { prerender } from 'react-dom/static';
import App from './App.js';

export function renderShell(signal) {
  return prerender(<App />, { signal });
}

export function streamRemainingContent(postponed) {
  return resume(<App />, postponed);
}
```

Source: <https://react.dev/blog/2025/10/01/react-19-2>

### Web Streams APIs in Node.js
Version boundary: Added in 19.2

Node.js can use `renderToReadableStream` and `resume` from `react-dom/server`, and `prerender` and `resumeAndPrerender` from `react-dom/static`. React still strongly recommends the Node Streams APIs in Node.js, where Web Streams lack compression by default.

Source: <https://react.dev/blog/2025/10/01/react-19-2>

### Node SSR APIs on Bun
Version boundary: Added in 19.3.0

The Bun entry point for `react-dom/server` exposes all of the Node.js APIs, including `renderToPipeableStream`.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Streaming SSR chunk size
Version boundary: Changed in 19.2.0

Streaming server rendering now honors the `progressiveChunkSize` option. For example, pass `{ progressiveChunkSize: 16_384 }` as the options argument to `renderToPipeableStream`.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### SSR shell errors and `onAllReady`
Version boundary: Changed in 19.3.0

Server rendering no longer calls `onAllReady` after the shell errors.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Browser-only rendering with `browser()`
Version boundary: Added in 19.3.0

`browser()` from `react-dom` returns a usable that errors during server rendering and resolves in the browser, so `use(browser())` inside `<Suspense>` defers the subtree to the browser without reporting a recoverable error. The `react-dom/server` option `onBrowserBailout` lets you observe when this happens.

```jsx
import { Suspense, use } from 'react';
import { browser } from 'react-dom';

function Hostname() {
  use(browser());
  return <p>{window.location.hostname}</p>;
}

export default function App() {
  return (
    <Suspense fallback={<p>Loading hostname…</p>}>
      <Hostname />
    </Suspense>
  );
}
```

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

## Suspense and hydration

### Third-party tags during hydration
Version boundary: Changed in 19

React skips unexpected tags in `<head>` and `<body>` during hydration. If an unrelated mismatch forces a full-document client render, React preserves stylesheets inserted by third-party scripts or browser extensions.

Source: <https://react.dev/blog/2024/12/05/react-19>

### Suspense reveal timing during streaming SSR
Version boundary: Changed in 19.2

Streaming SSR briefly batches Suspense boundary reveals so content that becomes ready around the same time can appear together. React uses heuristics to stop batching and reveal content immediately, for example when total page load time approaches 2.5 seconds.

Source: <https://react.dev/blog/2025/10/01/react-19-2>

### Suspense content that suspends again before hydration
Version boundary: Changed in 19.2

React hides the content of a dehydrated Suspense boundary if it suspends again and shows it when the boundary is ready again.

Source: <https://react.dev/blog/2025/10/01/react-19-2>

### Error metadata for SSR and hydration
Version boundary: Changed in 19.0.0

Streaming SSR passes a component stack to `onError(error, errorInfo)` as `errorInfo.componentStack`. React removes `errorInfo.digest` from the client-side `onRecoverableError` callback.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

## Stylesheets, scripts, resource hints, and headers

### Stylesheet precedence and reveal timing
Version boundary: Added in 19

Set `precedence` to let React order stylesheets and include each linked sheet once. React waits for newly rendered external stylesheets before committing on the client and inserts stylesheets discovered late in an SSR stream into `<head>` before revealing the Suspense content that depends on them.

React places `/layout.css` with the other `default` sheet, before `/overrides.css`.

```jsx
function Article() {
  return (
    <>
      <link rel="stylesheet" href="/base.css" precedence="default" />
      <link rel="stylesheet" href="/overrides.css" precedence="high" />
      <link rel="stylesheet" href="/layout.css" precedence="default" />
      <article>Article text</article>
    </>
  );
}
```

Source: <https://react.dev/blog/2024/12/05/react-19>

### Async script placement in server-rendered HTML
Version boundary: Changed in 19

Render `<script async src="/widget.js" />` in the components that need it. React loads and executes the script once even when multiple components render it, and server rendering places it in `<head>` behind more critical resources such as stylesheets, fonts, and image preloads.

Source: <https://react.dev/blog/2024/12/05/react-19>

### Resource hint order in `<head>`
Version boundary: Added in 19.0.0

React prioritizes resource hints in `<head>` for early loading. The calls below emit the DNS prefetch link first, then the preconnect link, then the stylesheet preload link.

```jsx
import { preconnect, prefetchDNS, preload } from 'react-dom';

function Page() {
  preload('https://cdn.example.com/theme.css', { as: 'style' });
  preconnect('https://cdn.example.com');
  prefetchDNS('https://images.example.com');
  return <main>Home</main>;
}
```

Source: <https://react.dev/blog/2024/12/05/react-19>

### SSR bootstrap script attributes
Version boundary: Added in 19.0.0

Streaming SSR supports subresource integrity and cross-origin loading for bootstrap scripts and modules. Supply `integrity` and `crossOrigin` on a script descriptor and pass a CSP `nonce` as a render option.

```jsx
import { renderToReadableStream } from 'react-dom/server'

export function renderPage(integrity, nonce) {
  return renderToReadableStream(<main>Hello</main>, {
    bootstrapModules: [{ src: '/entry.js', integrity, crossOrigin: 'anonymous' }],
    nonce,
  })
}
```

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### SSR response headers
Version boundary: Added in 19.0.0

Use `onHeaders` to collect the headers React generates during server rendering and forward them in the response. This example uses the Web Streams renderer.

```jsx
import { renderToReadableStream } from 'react-dom/server'

export async function renderPage() {
  const headers = new Headers({ 'content-type': 'text/html' })
  const stream = await renderToReadableStream(<img src="/hero.jpg" alt="" />, {
    onHeaders(generated) {
      generated.forEach((value, name) => headers.append(name, value))
    },
  })
  return new Response(stream, { headers })
}
```

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Responsive image preloads during SSR
Version boundary: Changed in 19.1.0

React DOM moves responsive image preloads from HTTP response headers into the HTML as links.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### CSP nonce on hoistable styles
Version boundary: Added in 19.2

React DOM supports a `nonce` on hoistable styles, allowing those styles to carry a Content Security Policy nonce.

Source: <https://react.dev/blog/2025/10/01/react-19-2>

### Priority and nonce for module resources
Version boundary: Added in 19.3.0

Module resources support `fetchPriority`. React also forwards the `nonce` option in calls such as `preloadModule('/app.js', { nonce })` from `react-dom`.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### CSP nonces on import maps
Version boundary: Added in 19.3.0

Server-rendered import maps now support a `nonce` for Content Security Policy.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

### Referrer policy in image preload headers
Version boundary: Changed in 19.3.0

Server rendering now preserves `referrerPolicy` when emitting image preloads in response headers.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

## Cache lifetimes

### Cancel work when the render cache expires
Version boundary: Added in 19.2

In React Server Components only, pass `cacheSignal()` to work that should stop when the `cache()` lifetime ends. React aborts the signal when the render completes successfully, aborts, or fails.

```jsx
import { cache, cacheSignal } from 'react';

const loadTitle = cache(async (url) => {
  const response = await fetch(url, { signal: cacheSignal() });
  return response.text();
});

export default async function Title({ url }) {
  return <h1>{await loadTitle(url)}</h1>;
}
```

Source: <https://react.dev/blog/2025/10/01/react-19-2>
