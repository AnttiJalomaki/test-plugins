# Swaps and Responses

## Public swap API (2.0.0)

The public `htmx.swap()` replaces the internal `selectAndSwap()` and lets code insert HTML using an htmx swap style.

```js
htmx.swap(document.getElementById("status"), "<strong>Saved</strong>", {
  swapStyle: "innerHTML"
});
```

## Template-wrapped out-of-band swaps (2.0.0)

Wrap a standalone table row in a response `<template>` so the HTML parser preserves the row for an out-of-band replacement.

```html
<template>
  <tr id="result-row" hx-swap-oob="true"><td>Saved</td></tr>
</template>
```

## Nested out-of-band swaps (2.0.0)

Set `htmx.config.allowNestedOobSwaps = false` to suppress out-of-band swaps nested within the main response fragment. This lets you reuse a fragment containing out-of-band markers as ordinary page content.

## Plain-text template contents (2.0.1)

htmx accepts template contents consisting entirely of plain text during swaps.

## `<hx-partial>` response elements

htmx 2.0.11 backports the released `<hx-partial>` tag from htmx 4. Set `hx-target` on each partial in the response to direct it to a separate element. [2.0.11 release notes](https://github.com/bigskysoftware/htmx/releases/tag/v2.0.11)

```html
<hx-partial hx-target="#status">Saved</hx-partial>
```

In 4.0.1, responses containing only partials leave the main body intact, and partials honor `ignoreTitle`. [4.0.1 release notes](https://github.com/bigskysoftware/htmx/releases/tag/v4.0.1)

Source batch: `2026-11-htmx.org-release-notes`.

## November 2025 roadmap: partial response elements

The proposed `<htmx-partial>` is a template-like response element that uses standard `hx-target` and `hx-swap` attributes to update a secondary target. Move custom out-of-band swap styles to partials, since `hx-swap-oob` returns to whole-element replacement by matching ID. [Partial responses](https://htmx.org/essays/the-fetchening/#explicit-htmx-partial-tag-support)

```html
<htmx-partial hx-target="#messages" hx-swap="beforeend">
  <li>Message sent</li>
</htmx-partial>
```

## Ordered response status rules

htmx uses the first matching `code` regex in `htmx.config.responseHandling`. Add a rule before the default `[45]..` rule to render a validation fragment returned with status 422 and treat it as a normal response. [Configuring response handling](https://htmx.org/docs/#response-handling)

```js
htmx.config.responseHandling.unshift({ code: "^422$", swap: true, error: false });
```

## Scroll and show targets

In 4.0.1, `scrollTarget` and `showTarget` accept `window`, `document`, and relative selectors. [Window and document targets](https://github.com/bigskysoftware/htmx/pull/4159) · [Relative targets](https://github.com/bigskysoftware/htmx/pull/4089)

## JSON responses that update HTML

Use the `htmx-json` extension to transform HTML directly from a JSON response. [htmx-json](https://github.com/mariusGundersen/htmx-json)

## Mock responses in demos

The htmx demo script serves the contents of `<template url="…">` as a mock response for that URL. Set `delay` in milliseconds to exercise loading states. [Creating demos](https://htmx.org/docs/#creating-demos)

```html
<script src="https://demo.htmx.org"></script>
<button hx-post="/demo" hx-target="#result">Run demo</button>
<output id="result"></output>
<template url="/demo" delay="500">Saved</template>
```

## November 2025 roadmap: morphing swaps in core

The roadmap introduces the idiomorph-based core swap styles `hx-swap="morphInner"` for morphing the target's children and `hx-swap="morphOuter"` for morphing the target itself. [Morphing swaps](https://htmx.org/essays/the-fetchening/#morphing-swap-in-core)

## November 2025 roadmap: streaming responses and SSE in core

The roadmap adds incremental DOM swaps from streamed responses and brings server-sent events (SSE) back into core. [Streaming responses and SSE](https://htmx.org/essays/the-fetchening/#streaming-responses-sse-in-core)
