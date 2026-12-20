# Tooling and Platforms

## Server Components bundlers

### Unbundled Webpack entry points
Version boundary: Removed in 19.3.0

The `react-server-dom-webpack/*.unbundled` entry points moved to the private `react-server-dom-unbundled` package.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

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

## Profiling React

### React tracks in Chrome DevTools
Version boundary: Added in 19.2.0

In a Chrome DevTools performance recording, the Scheduler track shows what triggered updates and when they rendered at each priority. The Components track shows renders and Effects, and a `Blocked` entry there means rendering yielded to work outside React.

Source: <https://react.dev/blog/2025/10/01/react-19-2>

## React Native

### Experimental Hermes V1 support
Version boundary: Added in React Native 0.82

React Native 0.82 introduced experimental support for the Hermes V1 JavaScript engine.

Source: <https://react.dev/blog/2025/10/16/react-conf-2025-recap>

### Web-aligned DOM Node APIs
Version boundary: Added in React Native 0.82

React Native added DOM Node APIs aligned with the web to improve compatibility between native and web React code.

Source: <https://react.dev/blog/2025/10/16/react-conf-2025-recap>

### Web Performance APIs in Canary
Version boundary: Added in React Native 0.82

React Native introduced web-aligned Performance APIs in Canary. The keynote also announced a network panel and a desktop app.

Source: <https://react.dev/blog/2025/10/16/react-conf-2025-recap>

### Virtual View rendering modes
Version boundary: unversioned, documented as of 2026-12-20

Virtual View is a React Native list primitive that manages visibility using hidden, pre-render, and visible modes.

Source: <https://react.dev/blog/2025/10/16/react-conf-2025-recap>

## Legacy packages and environment support

### Bower releases
Version boundary: Removed in 16.1.0

React stopped publishing new releases to Bower. The release points Bower users to older Bower releases or to the React UMD builds on unpkg that mirror the corresponding npm releases.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### CommonJS add-on entry point
Version boundary: Removed in 15.0.0

Replace CommonJS imports from `react/addons` with individual `react-addons-*` packages, such as `require('react-addons-css-transition-group')`. The removal applies only to CommonJS builds.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### ES5 compatibility in older environments
Version boundary: Changed in 15.0.0

Older environments still require ES5 shims. React drops its dependency on the ES5 shams for `Object.create` and `Object.freeze`.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Browser bundle for server rendering APIs
Version boundary: Added in 0.14.3

The Bower distribution includes `react-dom-server.js`, which exposes `renderToString` and `renderToStaticMarkup` for use in the browser.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### React DOM peer dependency
Version boundary: Changed in 0.14.2

`react-dom` declares `react` as a peer dependency, matching the `react-addons-*` packages. Install both packages for a web app.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

## Original JSX tools

### Migration from the original JSX tools
Version boundary: Deprecated in 0.14.0

React recommends migrating from `react-tools` and the browser build `JSXTransformer.js` to Babel. You can continue to use version 0.13.3 of those tools, which are no longer supported.

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### ECMAScript target for the original JSX compiler
Version boundary: Added in 0.13.0

The `jsx` CLI defaults to ES5, where transformed class methods are non-enumerable and require `Object.defineProperty`. Target ES3 to restore the previous behavior for browsers such as IE8 and rewrite reserved-word property references.

```sh
jsx --harmony --target es3 src build
```

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>

### Stripping type annotations with the original JSX tools
Version boundary: Added in 0.11.2

Pass `--strip-types` to the `jsx` CLI to remove TypeScript-like annotations. The programmatic transform takes the equivalent `stripTypes` option.

```js
require('react-tools').transform('var count: number = 0;', { stripTypes: true });
```

Source: <https://raw.githubusercontent.com/react/react/main/CHANGELOG.md>
