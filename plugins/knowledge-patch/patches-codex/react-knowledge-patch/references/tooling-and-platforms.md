# Tooling and Platforms

## Performance and development diagnostics

### React Performance track markers

*Source batch: `19.2.0`.*

In Chrome DevTools' Performance panel, the Scheduler track distinguishes an update waiting on work of another priority from React waiting for paint. A `Blocked` entry in the Components track means rendering yielded to work outside React.

### Source locations in Server Components stack filters

*Source batch: `react-19.0.0-versions-part-001`.*

In React 19.2, the Server Components `filterStackFrame` callback also receives line and column numbers, so development tools can filter frames by source location. [Stack filter change](https://github.com/facebook/react/pull/33707)

### Server Components render timing

*Source batch: `2026-09-react-release-notes`.*

Server Components renderers accept a development-only `startTime` option to override the request's profiling time origin. [Start time option](https://github.com/react/react/pull/34912) · [Time origin](https://github.com/react/react/pull/35598)

## React Native architecture, runtimes, and tooling

### React Native 0.82 requires the New Architecture

*Source batch: `react-conf-2025`.*

Migrate apps running on the Legacy Architecture before upgrading to React Native 0.82, which runs exclusively on the New Architecture. [React Native 0.82 architecture requirement](https://reactnative.dev/blog/2025/10/08/react-native-0.82#new-architecture-only)

### Experimental Hermes V1 support

*Source batch: `react-conf-2025`.*

React Native 0.82 adds experimental support for the Hermes V1 runtime. [Hermes V1](https://reactnative.dev/blog/2025/10/08/react-native-0.82#experimental-hermes-v1)

### Web-aligned DOM Node APIs in React Native

*Source batch: `react-conf-2025`.*

React Native 0.82 adds web-aligned DOM Node APIs for code that needs similar node access on native and web. [DOM Node APIs](https://reactnative.dev/blog/2025/10/08/react-native-0.82#dom-node-apis)

### React Native performance and network tooling

*Source batch: `react-conf-2025`.*

React Native 0.82 introduces web Performance APIs in Canary. The keynote also announced a network panel and a desktop app for inspecting React Native apps. [Web Performance APIs](https://reactnative.dev/blog/2025/10/08/react-native-0.82#web-performance-apis-canary)

### Virtual View list rendering modes

*Source batch: `react-conf-2025`.*

Virtual View was introduced as a React Native list primitive that manages item visibility in three modes: hidden, pre-render, and visible. [Reimagining Lists in React Native](https://www.youtube.com/watch?v=p9OcztRyDl0&t=10382s)

## Legacy JSX build migration

### Legacy JSX spread helper

*Source batch: `react-19.0.0-versions-part-002`.*

React 15.0.1 restores the deprecated `React.__spread` helper for bundles compiled by older JSX tools. Recompile code that emits calls to the helper when migrating the build. [Helper restoration](https://github.com/facebook/react/pull/6444)

### Babel migration for legacy JSX tools

*Source batch: `react-19.0.0-versions-part-002`.*

React 0.14 deprecates `react-tools` and the browser `JSXTransformer.js`; their last supported release was 0.13.3. Babel 5.8.24's `optimisation.react.inlineElements` and `optimisation.react.constantElements` transforms drop development checks, so enable them only for production. [Tooling deprecation](https://reactjs.org/blog/2015/06/12/deprecating-jstransform-and-react-tools.html)

### JSX target for ES3 runtimes

*Source batch: `react-19.0.0-versions-part-002`.*

In `react-tools` 0.13, the default `es5` target uses `Object.defineProperty` for non-enumerable class methods. Use `jsx --target es3 src lib` for IE8-era compatibility, including rewriting reserved-word property accesses such as `this.static`.

### Legacy JSX source maps

*Source batch: `react-19.0.0-versions-part-002`.*

In `react-tools` 0.11, `jsx --source-map-inline` embeds source maps and `transformWithDetails` exposes the raw map programmatically. In 0.13, `JSXTransformer.transform` returns `sourceMap` as a plain object, so code expecting a `SourceMapGenerator` can consume that object directly.

### Stripping type annotations with react-tools

*Source batch: `react-19.0.0-versions-part-002`.*

In 0.11.2, use `jsx --strip-types src lib` or `require("react-tools").transform(source, { stripTypes: true })` to remove type annotations during the JSX build.

### Literal brackets in JSX

*Source batch: `react-19.0.0-versions-part-002`.*

React 0.13's JSX parser rejects bare `>` and `}` in element text. Put them inside a JSX string expression, as in `<p>{"Use > or }."}</p>`. [Migration tool](https://www.npmjs.com/package/jsx_orphaned_brackets_transformer)

### JSX spacing between adjacent tags

*Source batch: `react-19.0.0-versions-part-002`.*

The React 0.9 JSX compiler preserves whitespace between tags on the same line and removes newlines between tags. Use an explicit `{" "}` between inline elements if they need to stay separated when the JSX is reformatted.

## Release and documentation lookup

### June 2026 React 19 patch releases

*Source batch: `news-and-versions`.*

The June 1, 2026 patch releases were `19.0.7` for the 19.0 line, `19.1.8` for 19.1, and `19.2.7` for 19.2. [React 19 release index](https://react.dev/versions#react-19)

### Documentation archives for older React versions

*Source batch: `news-and-versions`.*

React lists major-version archives at `17.react.dev`, `16.react.dev`, and `15.react.dev`. For releases older than 15, start with the React 15 archive. [React version archives](https://react.dev/versions#legacy-docs)
