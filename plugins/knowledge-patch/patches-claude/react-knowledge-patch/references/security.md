# React Server Components Security

## RSC vulnerabilities and patch scope

### Affected RSC package versions

Source: `server-components-security`.

CVE-2025-55182 allows unauthenticated remote code execution in versions `19.0.0`, `19.1.0`, `19.1.1`, and `19.2.0` of `react-server-dom-webpack`, `react-server-dom-parcel`, and `react-server-dom-turbopack`. Audit server deployments with RSC support even if the app defines no Server Functions or the framework supplies the affected package. [Security advisory](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components)

### Patch levels after the initial fix

Source: `server-components-security`.

Versions `19.0.1`, `19.1.2`, and `19.2.1` fixed the original RCE, and the updated guidance also covers denial of service (CVE-2025-55184, CVE-2025-67779, CVE-2026-23864) and source exposure (CVE-2025-55183). Upgrade the installed integration to a current patched release even if your hosting provider has applied a mitigation. [Updated guidance](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components#update-instructions)

## Framework and deployment upgrade paths

### Next.js upgrade paths

Source: `server-components-security`.

The January 26, 2026 guidance sets `14.2.35` as the minimum for Next.js `13.3.x` through `13.5.x`, and directs users on `14.3.0-canary.77` and later 14.x canaries to the latest stable 14.x. On a stable 14.x, 15.x, or 16.x line, install the latest patched release for that line. [Next.js upgrade guidance](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components#update-next-js)

### React Router and direct bundler upgrades

Source: `server-components-security`.

For React Router's unstable RSC APIs, upgrade whichever of `react`, `react-dom`, `react-server-dom-parcel`, `react-server-dom-webpack`, and `@vitejs/plugin-rsc` are installed. For a direct Parcel, Turbopack, Webpack, or Vite integration, upgrade `react` and `react-dom` together with the installed transport package or Vite RSC plugin. [React Router](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components#update-react-router) · [Bundler upgrades](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components#vitejs-plugin-rsc)

### Waku and Redwood SDK upgrades

Source: `server-components-security`.

Both frameworks update `react`, `react-dom`, and `react-server-dom-webpack` together. Waku includes `waku@latest` in the same install, and Redwood SDK requires `rwsdk` at `1.0.0-alpha.0` or later. [Waku](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components#update-waku) · [Redwood SDK](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components#update-redwood-sdk)

### React Native monorepo patch scope

Source: `server-components-security`.

A standalone React Native app without `react-dom` can keep its pinned `react` version. In a React Native monorepo, patch only the installed affected `react-server-dom-*` packages to preserve React Native’s version pairing. [React Native](https://react.dev/blog/2025/12/03/critical-security-vulnerability-in-react-server-components#react-native)

## Trusted Types and Content Security Policy

### Trusted Types integration

Source: `2026-09-react-release-notes`.

React DOM enables Trusted Types integration. With a Trusted Types CSP, you can pass your policy's `TrustedHTML` value directly as `dangerouslySetInnerHTML={{ __html: trustedHtml }}`. [Trusted Types integration](https://github.com/react/react/pull/35816)
