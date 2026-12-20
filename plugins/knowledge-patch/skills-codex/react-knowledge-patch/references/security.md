# React Server Components Security

## Affected releases and deployments

### React Server Components security upgrade
Version boundary: Changed in 19.0.1, 19.1.2, and 19.2.1

The December 3, 2025 advisory lists these patch releases as containing the fix for an unauthenticated remote code execution vulnerability in React Server Components. It recommends upgrading immediately.

Source: <https://react.dev/blog>

### Affected Server Components deployments
Version boundary: Changed in 19.0.1, 19.1.2, and 19.2.1

CVE-2025-55182 affects versions `19.0`, `19.1.0`, `19.1.1`, and `19.2.0` of `react-server-dom-webpack`, `react-server-dom-parcel`, and `react-server-dom-turbopack`. Server-backed apps using a framework, bundler, or plugin with React Server Components support, such as `@parcel/rsc`, may be affected even without their own Server Function endpoints.

Source: <https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components>

## Framework and integration upgrades

### Next.js release-line upgrades
Version boundary: Changed in Next.js 14.2.35, 15.0.8, 15.1.12, 15.2.9, 15.3.9, 15.5.10, 16.0.11, 16.1.5, and 16.1.0-canary.19

Users should upgrade to the latest patched version in their release line, with `14.2.35` for Next.js `13.3.x`, `13.4.x`, `13.5.x`, and stable `14.x`. For `14.3.0-canary.77` or later 14.x Canary builds, downgrade to the latest stable 14.x with `npm install next@14`.

Source: <https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components>

### Direct RSC integration upgrades
Version boundary: unversioned, documented as of 2026-12-20

The advisory’s updated instructions cover subsequent denial-of-service and source-code exposure advisories. Upgrade `react` and `react-dom` to `@latest` alongside the RSC dependency your project uses, whether it is `react-server-dom-parcel`, `react-server-dom-turbopack`, `react-server-dom-webpack`, or `@vitejs/plugin-rsc`.

Source: <https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components>

### React Router unstable RSC dependency upgrades
Version boundary: unversioned, documented as of 2026-12-20

If you use React Router’s unstable RSC APIs, upgrade whichever of `react`, `react-dom`, `react-server-dom-parcel`, `react-server-dom-webpack`, and `@vitejs/plugin-rsc` appear in your `package.json` to `@latest`.

Source: <https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components>

### Waku and Redwood SDK upgrades
Version boundary: unversioned, documented as of 2026-12-20

For Waku, upgrade `waku`, `react`, `react-dom`, and `react-server-dom-webpack` to `@latest` together. For Redwood SDK, use `rwsdk` `1.0.0-alpha.0` or later (`rwsdk@latest` for the latest beta) and upgrade `react`, `react-dom`, and `react-server-dom-webpack` to `@latest`.

Source: <https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components>

### React Native upgrade scope
Version boundary: unversioned, documented as of 2026-12-20

Standalone React Native projects without `react-dom` should keep `react` pinned in `package.json`. In a React Native monorepo, update only the affected installed packages among `react-server-dom-webpack`, `react-server-dom-parcel`, and `react-server-dom-turbopack`, while `react` and `react-dom` can stay at their existing versions to avoid a React Native version mismatch.

Source: <https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components>
