# Adapters, Operations, and Security

## Malformed Bearer values in getToken()

Since 4.24.15, `getToken()` returns `null` when the `Authorization` header contains
a malformed Bearer value. Handle it through the same path as a missing token.

## NEXTAUTH_URL precedence in trusted-host mode

In 4.24.15, an explicitly configured `NEXTAUTH_URL` takes precedence over the
host auto-detected from forwarded headers.

## CommonJS compatibility

The 4.24.15 release uses `uuid@^11.1.1`, restoring support for loading `next-auth`
via `require()` on Node.js versions earlier than 20.19.

## GitHub OAuth issuer in NextAuth.js v4

`next-auth@4.24.14` sets the built-in GitHub provider's default issuer to
`https://github.com/login/oauth`. Upgrade if GitHub sign-in on an older v4 release
fails when `openid-client` validates the `iss` authorization callback parameter.
[Release notes](https://github.com/nextauthjs/next-auth/releases/tag/next-auth%404.24.14)

## Kysely adapter peer dependency

`@auth/kysely-adapter@1.11.2` requires `kysely@^0.28.15` to address CVE-2026-33468.
When upgrading the adapter, update the application's `kysely` dependency and
lockfile to satisfy that range.
[Release notes](https://github.com/nextauthjs/next-auth/releases/tag/%40auth%2Fkysely-adapter%401.11.2)

## SvelteKit Nodemailer security update

Upgrade to `@auth/sveltekit@1.11.1` or later for the Nodemailer security fix.
[Release notes](https://github.com/nextauthjs/next-auth/releases/tag/%40auth%2Fsveltekit%401.11.1)

## OAuth requests through a corporate proxy

Set the provider's `[customFetch]` option to route its OAuth requests through a
proxy. With Undici, pass a `ProxyAgent` as the fetch dispatcher.

```js
import NextAuth, { customFetch } from "next-auth"
import GitHub from "next-auth/providers/github"
import { fetch, ProxyAgent } from "undici"

const dispatcher = new ProxyAgent("http://proxy.example.com:8080")
export const { handlers, auth } = NextAuth({
  providers: [
    GitHub({
      [customFetch]: (input, init) => fetch(input, { ...init, dispatcher }),
    }),
  ],
})
```

## Refreshing provider tokens with database sessions

In `callbacks.session({ session, user })`, look up the provider account using
`user.id` and compare its `expires_at` in Unix seconds with the current time.
After a successful refresh, update the account identified by
`(provider, providerAccountId)` with the new `access_token` and `expires_at`,
preserving the stored `refresh_token` if the response omits a replacement.

## Database adapter return values

Return plain JavaScript objects from adapter methods and normalize ORM-specific
values, such as converting serialized timestamps to `Date` on reads. Official
adapters must implement the full `Adapter` interface and pass the shared adapter
test suite.

## Framework integration scaffold

Run the monorepo's `setup-fw-integration` script to create an integration package
from the framework template. The package's main module needs a named export,
and the deployed example lives under `apps/examples/<framework-name>`.

```bash
npm run setup-fw-integration -- my-framework
```

## Custom logger precedence

When you configure `logger`, Auth.js ignores the top-level `debug` option.
