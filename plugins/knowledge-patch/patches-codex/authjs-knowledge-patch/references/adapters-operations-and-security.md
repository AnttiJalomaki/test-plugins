# Adapters, Operations, and Security

## Persisted OAuth account fields

By default, Auth.js stores `access_token`, `expires_at`, `refresh_token`, `id_token`, `token_type`, `scope`, and `session_state` when supplied by the provider. Use the provider's `account()` callback to choose which token fields to persist, and add matching columns to your adapter schema for any extra fields you return.

```ts
import GitHub from "next-auth/providers/github"

const providers = [
  GitHub({
    account({ access_token, expires_at }) {
      return { access_token, expires_at }
    },
  }),
]
```

## Database adapter return values

Return plain JavaScript objects from adapter methods and normalize ORM-specific values, such as converting serialized timestamps to `Date` on reads. Official adapters must implement the full `Adapter` interface and pass the shared adapter test suite.

## Kysely adapter peer dependency

`@auth/kysely-adapter@1.11.2` requires `kysely@^0.28.15` to address CVE-2026-33468. When upgrading the adapter, update the application's `kysely` dependency and lockfile to satisfy that range. [Release notes](https://github.com/nextauthjs/next-auth/releases/tag/%40auth%2Fkysely-adapter%401.11.2)

## SvelteKit Nodemailer security update

Upgrade to `@auth/sveltekit@1.11.1` or later for the Nodemailer security fix. [Release notes](https://github.com/nextauthjs/next-auth/releases/tag/%40auth%2Fsveltekit%401.11.1)

## OAuth requests through a corporate proxy

Set the provider's `[customFetch]` option to route its OAuth requests through a proxy. With Undici, pass a `ProxyAgent` as the fetch dispatcher.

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

## Custom logger precedence

When you configure `logger`, Auth.js ignores the top-level `debug` option.

## Provider-bound OAuth check cookies (4.24.15)

OAuth state, nonce, and PKCE check cookies are bound to the provider that created them. A callback handled by another provider rejects those cookies. Restart OAuth sign-ins that were in progress during the upgrade if their callbacks fail.

## Malformed Bearer values in `getToken()` (4.24.15)

`getToken()` now returns `null` when the `Authorization` header contains a malformed Bearer value. Handle it through the same path as a missing token.

## `NEXTAUTH_URL` precedence in trusted-host mode (4.24.15)

An explicitly configured `NEXTAUTH_URL` takes precedence over the host auto-detected from forwarded headers.

## CommonJS compatibility (4.24.15)

This release uses `uuid@^11.1.1`, restoring support for loading `next-auth` via `require()` on Node.js versions earlier than 20.19.
