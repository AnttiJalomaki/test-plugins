# Server Rendering and Cache Lifetimes

## Cache cancellation, prerendering, and browser handoff

### `cacheSignal` cancellation in Server Components

*Source batch: `19.2`.*

`cacheSignal()` returns a signal tied to the Server Components cache. It aborts when rendering finishes successfully, is aborted, or fails, so cached work can release resources as soon as the render stops using them.

```js
import { cache, cacheSignal } from "react";

export const loadData = cache(async (url) => {
  const response = await fetch(url, { signal: cacheSignal() });
  return response.json();
});
```

### Partial prerendering and resuming

*Source batch: `19.2`.*

Pass an abort signal to `prerender` to capture a static `prelude` and any `postponed` state. Serve the prelude as the shell, then pass the same tree and the saved state to `resume` to stream deferred content.

```jsx
import { resume } from "react-dom/server";
import { prerender } from "react-dom/static";

const { prelude, postponed } = await prerender(<App />, {
  signal: AbortSignal.timeout(100),
});
// Serve prelude and retain postponed for the later request.
const continuation = postponed ? await resume(<App />, postponed) : null;
```

`react-dom/server` also exports `resumeToPipeableStream` for Node streams. For static HTML, `react-dom/static` exports `resumeAndPrerender` for Web Streams and `resumeAndPrerenderToNodeStream` for Node streams.

### Experimental Server Components prerendering

*Source batch: `react-19.0.0-versions-part-001`.*

React 19.1 adds experimental `unstable_prerender` for prerendering Server Components on the server. [Server Components prerendering](https://github.com/facebook/react/pull/31724)

### Browser-only rendering with `browser()`

*Source batch: `2026-09-react-release-notes`.*

Call `use(browser())` inside a `<Suspense>` boundary to render its fallback on the server and run the gated component in the browser. React treats this handoff as intentional, and `react-dom/server` exposes an optional `onBrowserBailout` callback to observe it. [Browser API](https://github.com/react/react/pull/37143) · [Server callback](https://github.com/react/react/pull/37193)

```jsx
import { Suspense, use } from "react";
import { browser } from "react-dom";

function BrowserLanguage() {
  use(browser());
  return <p>Browser language: {navigator.language}</p>;
}

export default function App() {
  return (
    <Suspense fallback={<p>Loading language…</p>}>
      <BrowserLanguage />
    </Suspense>
  );
}
```

## Streaming, hydration, and render errors

### Suspense reveals during streaming SSR

*Source batch: `19.2`.*

React briefly batches nearby server-rendered Suspense reveals so several fallbacks can be replaced together. It can reveal content immediately as page load approaches the 2.5-second Largest Contentful Paint threshold.

### Suspense content visibility during hydration

*Source batch: `19.2.0`.*

When a dehydrated `<Suspense>` boundary suspends again, React hides its server-rendered content and shows it again once the boundary resolves.

### Third-party tags during hydration

*Source batch: `19`.*

React skips unexpected tags in `<head>` and `<body>` during hydration. If a separate mismatch forces a full-document re-render, React preserves stylesheets inserted by third-party scripts and browser extensions.

### Web Streams rendering on Node.js

*Source batch: `19.2`.*

Node.js now supports `renderToReadableStream` from `react-dom/server` and `prerender` from `react-dom/static`, alongside the Web Stream resume APIs. The original Node stream entry points are `renderToPipeableStream` and `prerenderToNodeStream`. Configure compression explicitly when serving compressed Web Stream responses.

### Node SSR APIs on Bun

*Source batch: `2026-09-react-release-notes`.*

The Bun entry point for `react-dom/server` now exposes the full Node SSR API set, including `renderToPipeableStream`. [Bun SSR exports](https://github.com/react/react/pull/34193)

### Streaming SSR chunk size

*Source batch: `react-19.0.0-versions-part-001`.*

React 19.2 enables the `progressiveChunkSize` option for server rendering. Specify the chunk size in bytes in the render options, for example `renderToReadableStream(<App />, { progressiveChunkSize: 32 * 1024 })`. [Chunk size option](https://github.com/facebook/react/pull/33027)

### Error metadata for SSR and hydration

*Source batch: `react-19.0.0-versions-part-001`.*

React 19.0 adds `componentStack` to the metadata passed as the second argument of the server renderer's `onError` callback. The client root's `onRecoverableError` callback loses `errorInfo.digest`. [Server error metadata](https://github.com/facebook/react/pull/27761) · [Recovery metadata](https://github.com/facebook/react/pull/28222)

### SSR shell errors and `onAllReady`

*Source batch: `2026-09-react-release-notes`.*

`renderToPipeableStream` skips `onAllReady` when rendering the shell fails. Handle that case in `onShellError` when waiting for all content before piping. [Shell error behavior](https://github.com/react/react/pull/36903)

## Styles, scripts, resource hints, and response headers

### Stylesheet precedence and reveal timing

*Source batch: `19`.*

React groups stylesheet links in `<head>` by `precedence`, ordering groups by first appearance. It waits for external stylesheets before revealing dependent content, even when a stylesheet is discovered after server streaming has begun.

```jsx
import { Suspense } from "react";

export default function Article() {
  return (
    <Suspense fallback="Loading…">
      <link rel="stylesheet" href="/base.css" precedence="default" />
      <link rel="stylesheet" href="/overrides.css" precedence="high" />
      <link rel="stylesheet" href="/article.css" precedence="default" />
      <article>Article content</article>
    </Suspense>
  );
}
```

React places `/article.css` with `/base.css`, before `/overrides.css`.

### Async script placement in server-rendered HTML

*Source batch: `19`.*

React emits external async scripts in `<head>` during server rendering, even when a component in `<body>` declares them with `<script async src="/widget.js" />`. Multiple components can render the same script and React loads and executes it once.

### SSR response headers

*Source batch: `react-19.0.0-versions-part-001`.*

React 19.0 adds `onHeaders` so streaming SSR can pass generated resource hints to the HTTP response. Starting with React 19.1, look in the HTML for responsive image preloads. [Header callback](https://github.com/facebook/react/pull/27641) · [Responsive image preloads](https://github.com/facebook/react/pull/32445)

```jsx
import { renderToReadableStream } from "react-dom/server";

async function renderPage(app) {
  const headers = new Headers({ "content-type": "text/html; charset=utf-8" });
  const stream = await renderToReadableStream(app, {
    onHeaders(hints) {
      hints.forEach((value, name) => headers.append(name, value));
    },
  });
  return new Response(stream, { headers });
}
```

### Bootstrap script integrity and cross-origin loading

*Source batch: `react-19.0.0-versions-part-001`.*

React 19.0 accepts script descriptors with `integrity` in the SSR `bootstrapScripts` and `bootstrapModules` options. Bootstrap scripts also support `crossOrigin` and receive the renderer's `nonce`. [Integrity support](https://github.com/facebook/react/pull/25104) · [Cross-origin support](https://github.com/facebook/react/pull/26844) · [Nonce support](https://github.com/facebook/react/pull/26738)

```jsx
import { renderToReadableStream } from "react-dom/server";

function renderPage(app, nonce, integrity) {
  return renderToReadableStream(app, {
    nonce,
    bootstrapModules: [{ src: "/client.js", integrity, crossOrigin: "anonymous" }],
  });
}
```

### Module resource priority and nonce

*Source batch: `2026-09-react-release-notes`.*

`preloadModule()` now forwards `nonce`, and module resources support `fetchPriority`. For example, call `preloadModule("/editor.js", { nonce, fetchPriority: "high" })` from `react-dom`. [Module preload nonce](https://github.com/react/react/pull/36851) · [Module resource priority](https://github.com/react/react/pull/36835)

### CSP nonce on import maps

*Source batch: `2026-09-react-release-notes`.*

Server-rendered import maps now carry the renderer's CSP nonce. [Import map nonce](https://github.com/react/react/pull/37339)

## Server Components transport and integration

### Unbundled Webpack entry points became private

*Source batch: `react-19.0.0-versions-part-001`.*

React 19.1.3 and 19.2.2 remove the `react-server-dom-webpack/*.unbundled` imports and move their implementation to the private `react-server-dom-unbundled` package. Use the supported entry point for your bundler and runtime when updating an integration. [Entry point change](https://github.com/facebook/react/pull/35290)

### Server Components bundler compatibility

*Source batch: `react-19.0.0-versions-part-001`.*

React 19.2 adds `.mjs` support to the Webpack Server Components integration and lets Turbopack resolve Server References in async modules. [Webpack support](https://github.com/facebook/react/pull/33028) · [Turbopack support](https://github.com/facebook/react/pull/34531)

### Turbopack chunk format

*Source batch: `2026-09-react-release-notes`.*

The Turbopack Server Components integration accepts Turbopack's experimental array format for chunks. [Chunk format support](https://github.com/react/react/pull/37095)

### Client context providers in Server Components

*Source batch: `2026-09-react-release-notes`.*

A Server Component can import a context exported by a `"use client"` module and render its provider directly as `<ThemeContext value={theme}>…</ThemeContext>`. [Context provider support](https://github.com/react/react/pull/35675)

### Error fields in Server Components

*Source batch: `2026-09-react-release-notes`.*

Server Components can transport `Error.cause` and `AggregateError.errors` when serializing errors. [Error cause](https://github.com/react/react/pull/35810) · [Aggregate errors](https://github.com/react/react/pull/36156)

### Partial Server Components streams

*Source batch: `2026-09-react-release-notes`.*

Flight clients can opt into consuming a partial stream with `createFromReadableStream(stream, { unstable_allowPartialStream: true })`. [Partial stream option](https://github.com/react/react/pull/35731)

## Legacy server rendering

### Legacy server-rendering entry points

*Source batch: `react-19.0.0-versions-part-002`.*

React 0.9 makes `React.renderComponentToString(element)` synchronous and requires server markup to mount a full-page `<html>` tree. React 0.10 adds `React.renderComponentToStaticMarkup(element)` for HTML that React cannot mount, and 0.12 renames the two methods to `renderToString` and `renderToStaticMarkup`. [Static markup API](https://reactjs.org/docs/top-level-api.html#react.rendercomponenttostaticmarkup)
