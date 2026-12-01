# Compatibility, Security, and Release Policy

Parenthetical labels identify source batches; version conditions in the text govern the guidance.

## Runtime, compiler, and browser compatibility

### Node.js, TypeScript, and RxJS version limits (release-policy-and-migrations; 22)

Angular v22 supports TypeScript 6.

Use the ranges for your exact Angular minor when choosing a runtime and compiler. All the releases listed here accept RxJS `^6.5.3` or `^7.4.0`. [Version compatibility](https://angular.dev/reference/versions)

- Angular 22.0.x requires Node.js `^22.22.3`, `^24.15.0`, or `^26.0.0` and TypeScript `>=6.0.0 <6.1.0`.
- Angular 21.0.x–21.2.x requires Node.js `^20.19.0`, `^22.12.0`, or `^24.0.0` and TypeScript `>=5.9.0 <6.0.0`.
- Angular 20.0.x–20.3.x accepts the same Node.js ranges as 21. TypeScript starts at 5.8.0, with an exclusive upper bound of 5.9.0 in 20.0.x–20.1.x and 6.0.0 in 20.2.x–20.3.x.
- For existing Angular 19 projects, the historical Node.js ranges are `^18.19.1`, `^20.11.1`, or `^22.0.0`. TypeScript starts at 5.5.0, with exclusive upper bounds of 5.7.0 in 19.0.x, 5.8.0 in 19.1.x, and 5.9.0 in 19.2.x.

### Compiler source map dependency (2026-10-angular-core-release-notes)

In 22.2.4, `@angular/compiler-cli` requires `@jridgewell/sourcemap-codec` 1.6.0 or later. Update any dependency override that pins an older version. [Compiler requirement](https://github.com/angular/angular/commit/4b82200c4e08f4100d202c25cac0039ff2543dbd)

### Browser support is tied to a Baseline date (release-policy-and-migrations)

From v20 onward, each Angular major fixes its supported Chrome, Edge, Firefox, and Safari versions to a Web Platform Baseline “widely available” snapshot, which covers browsers released within the preceding 30 months. The snapshot dates are April 30, 2025 for v20, October 20, 2025 for v21, and May 7, 2026 for v22. [Browser compatibility](https://angular.dev/reference/versions#browser-support)

### TypeScript polyfills in CLI targets (release-policy-and-migrations)

Use `options.polyfills` on the build or test target to load workspace-relative files or module specifiers such as `zone.js`. For a TypeScript polyfill file, also list it under `files` in the target’s `tsconfig`. [CLI polyfills](https://angular.dev/reference/versions#enabling-polyfills-with-cli-projects)

```json
{
  "polyfills": ["src/polyfills.ts"]
}
```

## Upgrade and support policy

### Supported upgrade hops (release-policy-and-migrations)

Run `ng update` one major at a time for a multi-major upgrade. Each destination version must still be supported for the hop to qualify under Angular’s update policy. [Update policy](https://angular.dev/reference/releases#breaking-change-policy-and-update-paths)

### Compatibility exceptions (release-policy-and-migrations)

Developer Preview and Experimental APIs can change even in patch releases, and Experimental APIs may never stabilize. Critical security fixes can also introduce breaking changes to public APIs, with explicit notice through Angular’s official channels. [Preview policy](https://angular.dev/reference/releases#developer-preview) · [Compatibility policy](https://angular.dev/reference/releases#compatibility-policy)

### Deprecation and removal timing (release-policy-and-migrations)

Angular can announce a deprecation in any release. The deprecated API remains available in at least the next major release for at least 12 months, receives only critical and security fixes, and can be removed only in a major release. [Deprecation policy](https://angular.dev/reference/releases#deprecation-policy)

### Peer dependency updates in minor releases (release-policy-and-migrations)

Angular minor releases can widen the supported npm peer dependency ranges. Angular can require npm dependency updates that force changes to an application or library only in a major release. [Dependency policy](https://angular.dev/reference/releases#deprecation-policy)

### Annual major releases (release-policy-and-migrations)

Starting with v22, Angular targets one major release every 12 months and four to six minor releases per major. Patch releases and prerelease builds are still planned nearly every week. [Release frequency](https://angular.dev/reference/releases#release-frequency)

### Support windows and end dates (release-policy-and-migrations)

A major release now typically gets 12 months of active support followed by 12 months of long-term support (LTS). The published schedule ends v20 LTS on November 28, 2026, and v21 LTS in June 2027. For v22, active support ends in June 2027 and LTS ends in June 2028. [Support schedule](https://angular.dev/reference/releases#actively-supported-versions)

### LTS fix eligibility (release-policy-and-migrations)

Angular generally considers LTS fixes for newly identified security vulnerabilities and for regressions caused by third-party changes since LTS began, such as a new browser release. [LTS fixes](https://angular.dev/reference/releases#lts-fixes)

## URL, DOM, and HTTP security

### URL checks for object and SVG bindings (22.0.0)

A bound `data` on `<object>` now requires a trusted resource URL. Angular applies URL security checks to SVG animation attributes and rejects unsafe bindings. [Security changes](https://github.com/angular/angular/pull/67797)

### Translated iframe and form attributes (22.0.0)

The compiler rejects translation of an iframe's `src` attribute. Angular also sanitizes translated form attributes. [Translation release notes](https://github.com/angular/angular/releases/tag/v22.0.0-next.3)

### Host binding sanitization (21.2.20)

Angular now sanitizes DOM host bindings using the security context of the concrete host element. [Core fix](https://github.com/angular/angular/commit/6afe6fa781c2f0931f0aedd729b9884a8fe212ee)

### Namespaced script elements (22.1.2)

The template compiler removes namespaced MathML `script` elements, and Angular rejects prefixed SVG `script` elements as hosts. [MathML fix](https://github.com/angular/angular/commit/6f9a64e6f5b1e3faada6514e8b090f9d61aa8e54) · [SVG fix](https://github.com/angular/angular/commit/7b404567924840aabdb955704a9bc04778b14f73)

### URL sanitization for data URLs (2026-09-angular-core-release-notes)

The 22.2.1 URL sanitizer blocks `vbscript:` and accepts `data:` URLs only for allowlisted MIME types. [URL sanitizer change](https://github.com/angular/angular/commit/7c634ecec442d71e023ad8ec1976c2791d547bf8) · [MIME allowlist update](https://github.com/angular/angular/commit/9aeef8df6f8c49270ff67aa7656419b65d4df993)

### Nullish values in URL bindings (2026-11-angular-core-release-notes)

In 22.2.5, `[attr.src]` on `<img>` and `<video>` removes the attribute when the bound value is `null` or `undefined`. In 22.2.6, resource URL property bindings also accept `null` and `undefined`. [Source attributes](https://github.com/angular/angular/commit/ca3afffbdc3378e8b5597aa04b6502d1b875db20) · [Resource URL properties](https://github.com/angular/angular/commit/7c883e02bdde46041b729906fec537ea4e57636b)

### XSRF protection for same-origin absolute URLs (2026-10-angular-core-release-notes)

In 20.3.34, `HttpClient` applies XSRF protection to eligible requests with absolute same-origin URLs. A `POST` to `https://app.example/api/orders` can therefore carry the XSRF header when the app is served from `https://app.example`. [XSRF change](https://github.com/angular/angular/commit/933ce817d53e25926844fa56af8230816763d08e)

### Build-generated strict Content Security Policy (19.0.0)

Set `"security": {"autoCsp": true}` in the application build target’s `options` in `angular.json` to opt into developer-preview generation of a hash-based strict CSP from the scripts in `index.html`.

## HTTP request and response behavior

### HTTP QUERY requests (2026-11-angular-core-release-notes)

Angular 22.3.0 adds `HttpClient.query()` for sending an HTTP `QUERY` request with a body, for example `const matches$ = http.query('/api/books', {author: 'Octavia Butler'})`. [HTTP client method](https://github.com/angular/angular/commit/effbe56432499b961b0c8ad97e4777c310923cad)

### Exact HTTP header value deletion (21.2.20)

`HttpHeaders.delete(name, value)` now removes only exact value matches. For a header containing `alpha` and `alphabet`, deleting `alphabet` leaves `alpha`. [HTTP fix](https://github.com/angular/angular/commit/fec5977df4dda3a10d5ce2923e3e06d86ba11ee7)

### Immutability of HTTP clones (21.2.20)

Changes to a clone of an immutable HTTP value stay local to the clone when a read materializes it. [HTTP fix](https://github.com/angular/angular/commit/e33d69a71c5beb8fe5785b53fd6b37658334e8e0)

### Root HTTP interceptor placement (21.2.20)

Root interceptors now run in the terminal request chain. When a child `HttpClient` delegates with `withRequestsMadeViaParent()`, these interceptors run in the chain that sends the request to the backend. [HTTP fix](https://github.com/angular/angular/commit/caf616670fd20d528aa69e0131cc17d60f0cc27d)

### UTF-8 decoding for JSON responses (22.1.2)

`HttpClient` decodes JSON responses as UTF-8 even when the response's `Content-Type` declares another charset. [HTTP fix](https://github.com/angular/angular/commit/4f7e9987fa35888de43895bfd859382dfa436e51)

### Multiple Cache-Control headers (2026-10-angular-core-release-notes)

In 22.2.4, Angular's HTTP cache handling considers all `Cache-Control` header values when directives are split across multiple header fields. [Cache-Control handling](https://github.com/angular/angular/commit/2251098d520c8825965cecabe54792a0c9949fcc)

### Empty arrays in HTTP parameters (2026-11-angular-core-release-notes)

In 22.2.6, `new HttpParams({fromObject: {tag: []}})` omits the `tag` parameter. [HTTP parameter handling](https://github.com/angular/angular/commit/5cd5f0b76094eb6e1d456371d25371561f60b594)
