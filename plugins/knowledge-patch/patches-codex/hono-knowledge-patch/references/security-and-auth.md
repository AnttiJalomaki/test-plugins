# Security and Authentication

## JWT and JWK verification configuration

### Required JWT and JWK verification algorithms

(4.11.0 batch.) Starting in 4.11.4, `jwt()` requires a single `alg`, and `jwk()` requires an `alg` array of allowed asymmetric algorithms. Match these settings to the issuer's signing configuration. [4.11.4 release](https://github.com/honojs/hono/releases/tag/v4.11.4)

```ts
import { jwt } from 'hono/jwt'
import { jwk } from 'hono/jwk'

app.use('/session/*', jwt({ secret, alg: 'HS256' }))
app.use('/api/*', jwk({ jwks_uri: 'https://issuer.example.com/jwks.json', alg: ['RS256'] }))
```

### JWT algorithm type export

(4.11.0 batch.) Starting in 4.11.5, import `AlgorithmTypes` as a type from `hono/jwt` to type JWT algorithm settings. [#4642](https://github.com/honojs/hono/pull/4642)

### Custom JWT token header

(4.8.0 batch.) Set `headerName` in the `hono/jwt` middleware options to read the token from another request header, as in `jwt({ secret, headerName: 'X-Auth-Token' })`.

### Custom JWK token header

(4.9.0 batch.) Set `headerName` in the JWK middleware options to read tokens from a custom request header, as in `jwk({ ...options, headerName: 'X-Auth-Token' })`. [#4279](https://github.com/honojs/hono/pull/4279)

### Optional JWK authentication and dynamic keys

(4.8.0 batch.) Set `allow_anon: true` in `jwk()` to let requests without a token reach the handler, where `c.get('jwtPayload')` identifies an authenticated request when a payload is present. Both `keys` and `jwks_uri` can be functions that receive the request's Hono context.

### JWT issuer and claim verification

(4.9.0 batch.) JWT verification can now check the token's `iss` claim against an expected issuer. [#4253](https://github.com/honojs/hono/pull/4253)

Set `verifyOptions.iss` on `jwt()` to an issuer string or a regular expression. The `verifyOptions.nbf`, `verifyOptions.iat`, and `verifyOptions.exp` flags default to `true` and check their corresponding claims when present. [JWT verification options](https://hono.dev/docs/middleware/builtin/jwt#verifyoptions-verifyoptions)

```ts
import { Hono } from 'hono'
import { jwt } from 'hono/jwt'

export function createApp(secret: string) {
  return new Hono().get(
    '/account',
    jwt({
      secret,
      alg: 'HS256',
      verifyOptions: { iss: /^https:\/\/issuer\.example\.com$/ },
    }),
    (c) => c.text('OK')
  )
}
```

### JWT type header verification

(2026-11-hono-release-notes batch.) Starting in 4.13.19, set the expected JWT header type with `jwt({ secret, alg: 'HS256', verifyOptions: { typ: 'JWT' } })`. [#5639](https://github.com/honojs/hono/pull/5639)

### Standalone JWKS verification

(4.9.0 batch.) Use the public `verifyWithJwks` utility to verify a JWT against a JSON Web Key Set outside the JWK middleware. [#4302](https://github.com/honojs/hono/pull/4302)

### JWT and JWK challenge realms

(4.13.0 batch.) Set `realm: 'members'` in the options to `jwt()` or `jwk()` to name the realm in the `WWW-Authenticate` challenge on 401 responses. [#5141](https://github.com/honojs/hono/pull/5141)

## JWT inputs, signatures, and keys

### JWT key and input handling

(4.12.0 batch.) The JWT utilities accept single-line PEM keys in 4.12.15 and reject nonnumeric or nonfinite `exp`, `nbf`, and `iat` values during verification in 4.12.18. Starting in 4.12.21, JWT and JWK middleware require the Bearer scheme when reading a token from `Authorization`. [#4889](https://github.com/honojs/hono/pull/4889) · [4.12.18 release](https://github.com/honojs/hono/releases/tag/v4.12.18) · [4.12.21 release](https://github.com/honojs/hono/releases/tag/v4.12.21)

### JWT signature decoding errors

(2026-09-hono-release-notes batch.) Starting in 4.13.9, JWT verification throws `JwtTokenInvalid` when the signature fails base64url decoding. [#5379](https://github.com/honojs/hono/pull/5379)

### JWT signature encoding and critical headers

(2026-11-hono-release-notes batch.) Starting in 4.13.16, JWT verification rejects a header containing `crit`. Starting in 4.13.21, it requires canonical unpadded base64url signature encoding with zero unused bits. [#5597](https://github.com/honojs/hono/pull/5597) · [4.13.21 release](https://github.com/honojs/hono/releases/tag/v4.13.21)

## Basic and bearer authentication

### Basic Auth credential types

(2026-11-hono-release-notes batch.) Starting in 4.13.22, `basicAuth()` throws at setup if `username` or `password` is anything other than a string. Check that the corresponding environment variables are set before calling it. [4.13.22 release](https://github.com/honojs/hono/releases/tag/v4.13.22)

### Basic Auth success callback

(4.12.0 batch.) Set `onAuthSuccess(c, username)` to run code after Basic Auth accepts a user. The callback also supports async functions and works with `verifyUser`. [#4645](https://github.com/honojs/hono/pull/4645)

```ts
app.use('/admin/*', basicAuth({
  username,
  password,
  onAuthSuccess: (c, user) => c.set('user', user),
}))
```

### Typed bearer verification context

(4.12.0 batch.) Starting in 4.12.19, pass your app's environment type as `bearerAuth<AppEnv>(…)` so the `verifyToken` callback can access typed bindings and context variables. [#4913](https://github.com/honojs/hono/pull/4913)

### Bearer authentication error responses

(2026-10-hono-release-notes batch.) Starting in 4.13.14, a `bearerAuth()` error-message callback (`MessageFunction`) can return a `Response` directly, for example `() => Response.json({ error: 'Unauthorized' }, { status: 401 })`. [#5269](https://github.com/honojs/hono/pull/5269)

## Cookies

### Cookie header generation

Use `generateCookie()` and `generateSignedCookie()` from `hono/cookie` to build `Set-Cookie` header values for responses you construct yourself. [#4285](https://github.com/honojs/hono/pull/4285)

### Duplicate cookie names

(4.12.0 batch.) Starting in 4.12.19, cookie lookup returns the first value when the request contains multiple cookies with the same name. [#4922](https://github.com/honojs/hono/pull/4922)

### Cookie option validation

Starting in 4.12.21, `hono/cookie` rejects semicolons, carriage returns, and line feeds in the `sameSite` and `priority` options when serializing a `Set-Cookie` header. [GHSA-3hrh-pfw6-9m5x](https://github.com/advisories/GHSA-3hrh-pfw6-9m5x)

### Case-insensitive cookie prefix constraints

(2026-11-hono-release-notes batch.) Starting in 4.13.17, Hono applies the `__Secure-` and `__Host-` cookie constraints case-insensitively at runtime and in the TypeScript `CookieConstraint` type. [#5608](https://github.com/honojs/hono/pull/5608) · [#5611](https://github.com/honojs/hono/pull/5611)

## CORS and CSRF

### Credentialed CORS origin

(4.12.0 batch.) Use 4.12.25 or later and configure an explicit trusted origin for credentialed cross-origin requests, for example `cors({ credentials: true, origin: 'https://app.example.com' })`. This patch stops the default wildcard from reflecting arbitrary origins with credentials. [4.12.25 release](https://github.com/honojs/hono/releases/tag/v4.12.25)

### Origin-dependent CORS methods

(4.8.0 batch.) Pass an origin callback as `allowMethods` to `cors()` to vary the preflight method list, as in `allowMethods: (origin) => origin === 'https://admin.example' ? ['GET', 'DELETE'] : ['GET']`.

### CORS preflight methods and variation

(4.13.0 batch.) The default `cors()` method list is now `GET, HEAD, PUT, POST, DELETE, PATCH, QUERY`. Starting in 4.13.3, CORS appends `Origin` to `Vary` on `OPTIONS` preflights. [#5115](https://github.com/honojs/hono/pull/5115) · [#5235](https://github.com/honojs/hono/pull/5235)

### CSRF preflight exemption

(4.13.0 batch.) Starting in 4.13.3, `csrf()` exempts `OPTIONS` requests from validation, allowing CORS preflights through the middleware. [#5250](https://github.com/honojs/hono/pull/5250)

### CSRF checks for hyperlink auditing

(2026-11-hono-release-notes batch.) Starting in 4.13.16, `csrf()` checks `Origin` and `Sec-Fetch-Site` on hyperlink auditing requests with media type `text/ping`. [4.13.16 release](https://github.com/honojs/hono/releases/tag/v4.13.16)

## Security headers

### CSP reporting directives

(4.11.0 batch.) In `secureHeaders()`, set `contentSecurityPolicy.reportTo` for the `report-to` directive or `contentSecurityPolicy.reportUri` for `report-uri`. [#4555](https://github.com/honojs/hono/pull/4555)

### Disabled Permissions-Policy directives

(4.13.0 batch.) Starting in 4.13.2, `secureHeaders()` serializes disabled `Permissions-Policy` directives using the standard empty allowlist syntax `()`. [#5197](https://github.com/honojs/hono/pull/5197)

### Preserving existing security headers

(2026-11-hono-release-notes batch.) Starting in 4.13.19, use `secureHeaders({ overwrite: false })` to preserve security headers already set on the response. [#5634](https://github.com/honojs/hono/pull/5634)

## Body limits and IP restrictions

### Request body limits

(4.12.0 batch.) Use 4.12.16 or later for `bodyLimit()` enforcement on requests of unknown length. For `hono/aws-lambda` and `hono/lambda-edge`, use 4.12.25 or later for enforcement based on the buffered body size when `Content-Length` is inaccurate. [4.12.16 release](https://github.com/honojs/hono/releases/tag/v4.12.16) · [4.12.25 release](https://github.com/honojs/hono/releases/tag/v4.12.25)

(2026-11-hono-release-notes batch.) Use 4.13.18 or later to keep `bodyLimit()` memory use bounded by `maxSize` when buffering chunked request bodies. [4.13.18 release](https://github.com/honojs/hono/releases/tag/v4.13.18)

### IPv6 static deny rules

Use 4.12.21 or later with static deny rules in `hono/ip-restriction`. Equivalent IPv6 spellings, including compressed forms and alternate forms of IPv4-mapped addresses, now match the same denied address. [GHSA-xrhx-7g5j-rcj5](https://github.com/advisories/GHSA-xrhx-7g5j-rcj5)

### IPv6 expansion with embedded IPv4

(4.13.3 batch.) Hono preserves the full IPv4 portion when expanding IPv6 addresses that contain an embedded IPv4 address. [4.13.3 release](https://github.com/honojs/hono/releases/tag/v4.13.3)

## Additional security fixes

### Security upgrades in the 4.11 line

(4.11.0 batch.) Use 4.11.7 or later for fixes to IP restriction, Cloudflare Workers static serving, and JSX `ErrorBoundary`. Version 4.11.10 also includes a timing-safety fix. [4.11.7 release](https://github.com/honojs/hono/releases/tag/v4.11.7) · [4.11.10 release](https://github.com/honojs/hono/releases/tag/v4.11.10)
