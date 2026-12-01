# Extensions and Security

## SSE and WebSocket attribute prefixes

For 4.0.2, migrate `sse-*` and `ws-*` attributes to `hx-sse:*` and `hx-ws:*`. For example, use `hx-sse:swap="message"` and `hx-ws:send`. [Attribute migration](https://github.com/bigskysoftware/htmx/pull/4218)

## Live API registration

Starting in 4.0.2, load the `hx-live` extension before calling `htmx.live`. The extension registers the API when it loads. [Live API registration](https://github.com/bigskysoftware/htmx/pull/4207)

## Removed extension files

4.0.1 removes the stale `hx-compat` and `hx-optimistic` files from `dist/ext`. [Distribution cleanup](https://github.com/bigskysoftware/htmx/pull/4042)

## Reconnection after an unresponsive server

In 4.0.1, `hx-sse` and `hx-multipart` gained a timeout that lets them reconnect when a server fails to respond. [Reconnect timeout](https://github.com/bigskysoftware/htmx/pull/4099)

## Boolean attributes in live bindings

In 4.0.1, `hx-live` supports `:?attr` for boolean attribute bindings. Use `:?disabled` to toggle a button's `disabled` attribute with its bound value. [Boolean bindings](https://github.com/bigskysoftware/htmx/pull/4022)

## Download events and filenames

In 4.0.1, `hx-download` exposes `ctx` in its events and prefers `filename*` when `Content-Disposition` supplies both filename parameters. [Download events](https://github.com/bigskysoftware/htmx/pull/4152) · [Filename precedence](https://github.com/bigskysoftware/htmx/pull/4043)

## Arbitrary attribute changes

Use `attributes` or `data-attributes` with the `attribute-tools` extension to add or remove HTML attributes on elements. [attribute-tools](https://github.com/jamcole/htmx-ext-attribute-tools/blob/main/README.md)

## Cross-origin request allowlisting

`selfRequestsOnly` defaults to `true`. To allow specific extra origins, register `htmx:validateUrl` before disabling that setting and cancel requests whose `event.detail.url` is outside the allowlist. [Security events](https://htmx.org/docs/#events-1) · [Configuration reference](https://htmx.org/reference/#config)

```js
document.body.addEventListener("htmx:validateUrl", (event) => {
  const { sameHost, url } = event.detail;
  if (!sameHost && url.origin !== "https://api.example.com") event.preventDefault();
});
htmx.config.selfRequestsOnly = false;
```

## Nonce for the injected stylesheet (2.0.0)

Set `inlineStyleNonce` before htmx initializes so its request-indicator stylesheet carries the nonce from the page's Content Security Policy.

```html
<meta name="htmx-config" content='{"inlineStyleNonce":"SERVER_NONCE"}'>
```

## Streaming responses and SSE in core (November 2025 roadmap)

The roadmap adds incremental DOM swaps from streamed responses and brings server-sent events (SSE) back into core. [Streaming responses and SSE](https://htmx.org/essays/the-fetchening/#streaming-responses-sse-in-core)

## Extension request context (November 2025 roadmap)

The roadmap opens the request, response, and swap context to extensions, including the ability to replace `fetch()` for an individual request. It also adds an optimistic-update extension to the core extension set. [Extension support](https://htmx.org/essays/the-fetchening/#improved-extension-support)
