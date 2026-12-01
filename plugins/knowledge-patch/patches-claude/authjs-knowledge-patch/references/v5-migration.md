# Auth.js v5 Migration and Next.js Integration

## Next.js 16 Proxy runtime

Next.js 16 moves `middleware.ts` to `proxy.ts` and runs Proxy on Node.js. Proxy
can use the main Auth.js configuration with an adapter that requires Node.js.

```ts
// proxy.ts
export { auth as proxy } from "./auth"
```

## Passkeys on custom Next.js pages

For the experimental Passkey setup and authenticator migration, see
[Providers and Authentication](providers-and-authentication.md#experimental-passkey-setup).

Install `@simplewebauthn/browser@9.0.1` for custom pages and import `signIn` from
`next-auth/webauthn` in a client component. Use the registration handler for
signed-in users adding a passkey and the sign-in handler for signed-out users.

```ts
import { signIn } from "next-auth/webauthn"

const registerPasskey = () => signIn("passkey", { action: "register" })
const signInWithPasskey = () => signIn("passkey")
```
