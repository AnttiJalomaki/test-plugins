# Events and JavaScript

## Delegated trigger filters

`from:` resolves its selector once, so listen on a stable ancestor when descendants can be replaced by swaps. In a bracket filter, bare names resolve against the triggering event first and then global scope, and `this` refers to the element carrying `hx-trigger`. [Trigger modifiers](https://htmx.org/docs/#trigger-modifiers) · [Trigger filters](https://htmx.org/docs/#trigger-filters)

```html
<div hx-get="/summary" hx-trigger="click[target.matches('button.refresh')] from:body"></div>
```

## Pending trigger cancellation

In 4.0.1, any trigger on the same element could cancel a pending `delay` or `throttle`. Starting in 4.0.2, only triggers in the same `hx-trigger` value can cancel it. An `hx-on` handler leaves the pending trigger in place. [4.0.1 release notes](https://github.com/bigskysoftware/htmx/releases/tag/v4.0.1) · [4.0.2 trigger change](https://github.com/bigskysoftware/htmx/pull/4190)

```html
<input name="q" hx-get="/search" hx-trigger="keyup delay:300ms, change">
```

## Triggers on boosted elements

Starting in 4.0.1, set `hx-trigger` on a boosted link or form to customize when it sends a request. [Boosted triggers](https://github.com/bigskysoftware/htmx/pull/4127)

## Intersection triggers on other elements

In 4.0.1, `intersect` gained the `from:` modifier so the request can observe a separate element. [Intersection trigger change](https://github.com/bigskysoftware/htmx/pull/4080)

```html
<div id="sentinel">More results</div>
<div hx-get="/more" hx-trigger="intersect from:#sentinel once"></div>
```

## Asynchronous request confirmation

`htmx:confirm` fires for every request trigger, including elements without `hx-confirm`. Cancel the event with `preventDefault()` and call `event.detail.issueRequest()` after the user approves. [Confirming requests using events](https://htmx.org/docs/#confirming-requests-using-events)

```html
<button hx-post="/publish" data-confirm>Publish</button>
<dialog id="approval">
  <form method="dialog">
    <button value="yes">Confirm</button>
    <button value="no">Cancel</button>
  </form>
</dialog>
<script>
  const approval = document.getElementById("approval");
  document.body.addEventListener("htmx:confirm", (event) => {
    if (!event.target.matches("[data-confirm]")) return;
    event.preventDefault();
    approval.returnValue = "";
    approval.addEventListener("close", () => {
      if (approval.returnValue === "yes") event.detail.issueRequest();
    }, { once: true });
    approval.showModal();
  });
</script>
```

## Canceling a view transition

Calling `preventDefault()` on `htmx:beforeTransition` lets the swap proceed without the animation. [View transitions](https://htmx.org/docs/#view-transitions)

## November 2025 roadmap: queued view transitions

htmx 4 queues view transitions so each can finish before the next begins. The roadmap leaves default enablement open. [View transitions](https://htmx.org/essays/the-fetchening/#improved-view-transitions-support)

## November 2025 roadmap: fetch transport and lifecycle events

The roadmap switches AJAX from `XMLHttpRequest` to `fetch()` and adopts lifecycle names of the form `htmx:<phase>:<system>[:<sub-action>]`. Migrate a pre-request listener from `htmx:beforeRequest` to `htmx:before:request`. [Transport](https://htmx.org/essays/the-fetchening/#the-fetch-ening) · [Event naming](https://htmx.org/essays/the-fetchening/#stabilized-event-ordering)

```js
document.body.addEventListener("htmx:before:request", (event) => {
  console.log(event);
});
```

## November 2025 roadmap: async inline handlers

The roadmap standardizes on `hx-on:<event name>` and supports `await` inside the handler. For example, await `timeout('3s')` after a swap, then remove the first swapped node via `ctx.newContent[0]`. [Inline handlers](https://htmx.org/essays/the-fetchening/#improved-hx-on-support)

```html
<button hx-post="/like"
        hx-on:htmx:after:swap="await timeout('3s'); ctx.newContent[0].remove()">
  Like
</button>
```

## Initialize a component's shadow root

htmx's document scan skips shadow roots. After rendering the component's markup, pass the root returned by `attachShadow()` to `htmx.process(root)`, including when the root is closed.

```html
<status-widget></status-widget>
<script>
  customElements.define("status-widget", class extends HTMLElement {
    #root = this.attachShadow({ mode: "closed" });

    connectedCallback() {
      this.#root.innerHTML = '<button hx-get="/status">Refresh status</button>';
      htmx.process(this.#root);
    }
  });
</script>
```

## Target elements outside the shadow root

`hx-target` resolves selectors within the current shadow root by default. Use `hx-target="host"` to target the element hosting that root, or prefix a selector with `global` to resolve it against the main document.

```html
<button hx-get="/status" hx-target="global #page-status">Refresh page status</button>
```
