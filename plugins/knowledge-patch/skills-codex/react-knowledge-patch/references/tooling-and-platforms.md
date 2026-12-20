# Tooling and Platforms

## Chrome DevTools

### React tracks in Chrome DevTools
Version boundary: Added in 19.2.0

In a Chrome DevTools performance recording, the Scheduler track shows what triggered updates and when they rendered at each priority. The Components track shows renders and Effects, and a `Blocked` entry there means rendering yielded to work outside React.

Source: <https://react.dev/blog/2025/10/01/react-19-2>

## Bun server rendering

### Node SSR APIs on Bun
Version boundary: Added in 19.3.0

The Bun entry point for `react-dom/server` exposes all of the Node.js APIs, including `renderToPipeableStream`.

Source: <https://raw.githubusercontent.com/facebook/react/main/CHANGELOG.md>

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
