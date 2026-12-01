# Migration and Configuration

## Release-time npm tags (2.0.0)

At launch, npm's `latest` still selected htmx 1.x, and `next` selected 2.x. Pin the version to install this release.

```sh
npm install htmx.org@2.0.0
```

## Extension upgrade compatibility (2.0.0)

Extensions now have independent versions. The old `/dist/ext` files remain available for existing CDN URLs, and htmx 2 requires an updated SSE extension even though most 1.x extensions still work. [Extension catalog](https://extensions.htmx.org/)

## htmx 1 compatibility

Enable the `htmx-1-compat` extension during an htmx 2 upgrade to restore most htmx 1 behavioral defaults. [htmx-1-compat](https://htmx.org/extensions/htmx-1-compat)

## Removed extension files

4.0.1 removes the stale `hx-compat` and `hx-optimistic` files from `dist/ext`. [Distribution cleanup](https://github.com/bigskysoftware/htmx/pull/4042)

## Module-specific builds (2.0.0)

Use `dist/htmx.esm.js` for ESM, `dist/htmx.amd.js` for AMD, or `dist/htmx.cjs.js` for CommonJS. The ESM build exports htmx as its default export, and `dist/htmx.js` remains available for a classic browser script.

```js
import htmx from "/dist/htmx.esm.js";
```

## TypeScript declarations (2.0.1)

The htmx build now generates a `.d.ts` file for TypeScript consumers.

## Instant scrolling (2.0.0)

htmx scrolls instantly by default. Restore the 1.x smooth scrolling behavior with `htmx.config.scrollBehavior = "smooth"`.

## Opt-in attribute inheritance

Set `disableInheritance` to `true` to make inheritance opt-in, then use `hx-inherit` on the ancestor to name the attributes its descendants should inherit. [Attribute inheritance](https://htmx.org/docs/#inheritance)

```html
<meta name="htmx-config" content='{"disableInheritance":true}'>
<div hx-target="#results" hx-inherit="hx-target">
  <button hx-get="/results">Refresh results</button>
  <div id="results"></div>
</div>
```

## Implicit inheritance exceptions

Starting in 4.0.1, `implicitInheritance` excludes HTTP verb attributes, `hx-action`, and `hx-trigger`. Declare these attributes on the elements that use them. [4.0.1 release notes](https://github.com/bigskysoftware/htmx/releases/tag/v4.0.1)

## November 2025 roadmap: explicit inheritance by default

The roadmap makes inheritance opt-in per attribute using the `:inherited` suffix on the ancestor. It also plans a configuration option to restore implicit inheritance. [Explicit inheritance](https://htmx.org/essays/the-fetchening/#explicit-inheritance-by-default)

```html
<div hx-target:inherited="#result">
  <button hx-get="/status">Refresh status</button>
</div>
<output id="result"></output>
```

## November 2025 roadmap: htmx 4 rollout and npm tags

The November 2025 roadmap names 4.0 as the next major version and promises indefinite support for 2.x. It plans an extended rollout with 2.x on npm's `latest` tag and 4.x on `next`, giving existing applications time to migrate. [Upgrading](https://htmx.org/essays/the-fetchening/#upgrading)

## January 2025 roadmap: compatibility and configuration defaults

The January 2025 roadmap prioritizes compatibility with established APIs, defaults, and implementation quirks. It allows new configuration options for alternate behavior. [Stability policy](https://htmx.org/essays/future/#stability-as-a-feature)

## January 2025 roadmap: extensions for new functionality

The roadmap expects most new functionality to be delivered through the extensions API and plans to expand that API where needed. New browser capabilities can still prompt additions to core. [Core and extension policy](https://htmx.org/essays/future/#no-new-features-as-a-feature)

## January 2025 roadmap: release cadence and upgrades

The roadmap targets roughly quarterly releases. A working htmx 1.x deployment can stay on 1.x and upgrade when it needs a specific fix. [Release policy](https://htmx.org/essays/future/#quarterly-releases)
