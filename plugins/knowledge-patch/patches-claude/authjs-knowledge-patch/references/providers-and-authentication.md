# Providers and Authentication

## Provider-bound OAuth check cookies

In 4.24.15, OAuth state, nonce, and PKCE check cookies are bound to the provider
that created them. A callback handled by another provider rejects those cookies.
Restart OAuth sign-ins that were in progress during the upgrade if their
callbacks fail.

## Unicode normalization in email sign-in

Since 4.24.15, email sign-in applies Unicode NFKC normalization to the address
before validating it.

## Credentials failure codes

Returning `null` from `authorize` redirects to sign-in with
`?error=CredentialsSignin&code=credentials` when using the built-in pages.
In server form actions, catch the thrown `CredentialsSignin`. To set a custom
public `code`, throw an instance of a subclass from `authorize`.

```ts
class InvalidLogin extends CredentialsSignin {
  code = "invalid_credentials"
}
```

## API key inference for email providers

Add `ForwardEmail`, `Sendgrid`, `Postmark`, or `Mailgun` to `providers` and set the
matching key in the environment. The provider IDs for sign-in are `forwardemail`,
`sendgrid`, `postmark`, and `mailgun`.

```dotenv
AUTH_FORWARDEMAIL_KEY=your-api-key
AUTH_SENDGRID_KEY=your-api-key
AUTH_POSTMARK_KEY=your-api-key
AUTH_MAILGUN_KEY=your-api-key
```

## Loops magic-link template

The Loops transactional template receives the magic link as its only data
variable, case-sensitive `url`. Pass the API key and the template's Transactional
ID in the provider options.

```ts
Loops({
  apiKey: process.env.AUTH_LOOPS_KEY,
  transactionalId: process.env.AUTH_LOOPS_TRANSACTIONAL_ID,
})
```

## Custom HTTP email delivery

Configure an `email` provider alongside a database adapter and implement
`sendVerificationRequest` to send the generated `url` to `identifier`.
Start the flow with `signIn("http-email", { email })`.

```js
NextAuth({
  adapter,
  providers: [{
    id: "http-email",
    name: "Email",
    type: "email",
    async sendVerificationRequest({ identifier, url }) {
      const response = await fetch("https://mail.example.com/send-link", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ email: identifier, url }),
      })
      if (!response.ok) throw new Error("Could not send sign-in link")
    },
  }],
})
```

## Apple callback configuration

Register the application's Apple callback URL directly and leave
`redirectProxyUrl` unset for Apple.

## Experimental Passkey setup

Use Node.js 20 or later, `@simplewebauthn/server@9.0.3`, and a compatible database
adapter. The provider guide lists minimum versions of `next-auth@5.0.0-beta.17`
or `@auth/sveltekit@1.0.2`, with `@auth/prisma-adapter@1.3.3`,
`@auth/unstorage-adapter@2.1.0`, or `@auth/drizzle-adapter@1.1.1`.

```ts
export default {
  adapter: PrismaAdapter(prisma),
  providers: [Passkey],
  experimental: { enableWebAuthn: true },
}
```

### Passkey authenticator migration

Apply the authenticator migration for your adapter before enabling Passkey.
In Prisma, add `Authenticator Authenticator[]` to the existing `User` model and
add the authenticator model.

```prisma
model Authenticator {
  id                   String  @id @default(cuid())
  credentialID         String  @unique
  userId               String
  providerAccountId    String
  credentialPublicKey  String
  counter              Int
  credentialDeviceType String
  credentialBackedUp   Boolean
  transports           String?

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)
}
```

Custom Next.js page handlers are in
[Auth.js v5 Migration and Next.js Integration](v5-migration.md#passkeys-on-custom-nextjs-pages).

## Persisted OAuth account fields

By default, Auth.js stores `access_token`, `expires_at`, `refresh_token`,
`id_token`, `token_type`, `scope`, and `session_state` when supplied by the provider.
Use the provider's `account()` callback to choose which token fields to persist,
and add matching columns to your adapter schema for any extra fields you return.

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

## Linking and unlinking OAuth accounts

To link a second OAuth account with the same email, sign in to the existing user
first, then complete sign-in with the second provider. Manual unlinking requires
an adapter that implements `unlinkAccount`.

## Native OAuth clients

Auth.js runs OAuth on the server as a confidential client. Native mobile and
desktop apps that run OAuth directly need a public-client flow.
