# Sessions and Framework Integrations

## Omitting the Session model with JWTs

You can use an adapter for user and account storage and omit the database `Session` model by explicitly selecting JWT sessions.

```ts
session: { strategy: "jwt" },
```

## Expired database sessions

When Auth.js reads a database session, it checks `expires` and deletes the session row if it has expired.

## JWT session cookie chunking

Auth.js splits session cookies that exceed the roughly 4 KB per-cookie limit and reassembles the chunks when it reads them.

## Session endpoint caching

GET requests to the Auth.js session endpoint include headers that prevent caching by default.

## Refreshing provider tokens with database sessions

In `callbacks.session({ session, user })`, look up the provider account using `user.id` and compare its `expires_at` in Unix seconds with the current time. After a successful refresh, update the account identified by `(provider, providerAccountId)` with the new `access_token` and `expires_at`, preserving the stored `refresh_token` if the response omits a replacement.

## Qwik session access and route guards

Export `onRequest` and `useSession` from `QwikAuth$` in `src/routes/plugin@auth.ts`. In a component, read the session from `useSession().value`. In a page or layout request handler, read it from `event.sharedMap`.

```ts
import type { RequestHandler } from "@builder.io/qwik-city"

export const onRequest: RequestHandler = (event) => {
  const session = event.sharedMap.get("session")
  if (!session || new Date(session.expires) <= new Date()) {
    throw event.redirect(302, "/login")
  }
}
```

## Qwik authentication form actions

Export `useSignIn` and `useSignOut` from the same route plugin and pass their return values to Qwik City's `<Form>`. Use `providerId` and `options.redirectTo` for sign-in fields, and use the top-level `redirectTo` field for sign-out.

```tsx
const signIn = useSignIn()
const signOut = useSignOut()

return (
  <>
    <Form action={signIn}>
      <input type="hidden" name="providerId" value="github" />
      <input type="hidden" name="options.redirectTo" value="/dashboard" />
      <button type="submit">Sign in</button>
    </Form>
    <Form action={signOut}>
      <input type="hidden" name="redirectTo" value="/" />
      <button type="submit">Sign out</button>
    </Form>
  </>
)
```

## SvelteKit session access

Re-export the `SvelteKitAuth` handle from `hooks.server.ts` to make `event.locals.auth()` available in `+page.server.ts`, `+layout.server.ts`, and `+server.ts`. Return `{ session: await locals.auth() }` from a server load to expose the session as `data.session` in the page.

## SvelteKit authentication components

`SignIn` and `SignOut` from `@auth/sveltekit/components` post to `/signin` and `/signout` by default. Change the form destinations with the respective `signInPage` and `signOutPage` props, set a post-sign-in destination with `SignIn`'s `options.redirectTo`, or use the request-based helpers from `@auth/sveltekit/client`.

```ts
// src/routes/signin/+page.server.ts
import { signIn } from "../../auth"
export const actions = { default: signIn }
```

```ts
// src/routes/signout/+page.server.ts
import { signOut } from "../../auth"
export const actions = { default: signOut }
```

## Express session access and endpoints

Mount `ExpressAuth(authConfig)` under `/auth` to serve endpoints such as `/auth/signin` and `/auth/signout`. Read the session with `getSession` from `@auth/express`, passing the incoming request and the same config, and store it on `res.locals` if downstream handlers need it.

```ts
app.use(async (req, res, next) => {
  try {
    res.locals.session = await getSession(req, authConfig)
    next()
  } catch (error) {
    next(error)
  }
})
```

## Framework integration scaffold

Run the monorepo's `setup-fw-integration` script to create an integration package from the framework template. The package's main module needs a named export, and the deployed example lives under `apps/examples/<framework-name>`.

```bash
npm run setup-fw-integration -- my-framework
```
