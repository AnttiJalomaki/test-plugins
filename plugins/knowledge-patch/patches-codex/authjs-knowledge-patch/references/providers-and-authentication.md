# Providers and Authentication

## Credentials failure codes

Returning `null` from `authorize` redirects to sign-in with `?error=CredentialsSignin&code=credentials` when using the built-in pages. In server form actions, catch the thrown `CredentialsSignin`. To set a custom public `code`, throw an instance of a subclass from `authorize`.

```ts
class InvalidLogin extends CredentialsSignin {
  code = "invalid_credentials"
}
```

## API key inference for email providers

Add `ForwardEmail`, `Sendgrid`, `Postmark`, or `Mailgun` to `providers` and set the matching key in the environment. The provider IDs for sign-in are `forwardemail`, `sendgrid`, `postmark`, and `mailgun`.

```dotenv
AUTH_FORWARDEMAIL_KEY=your-api-key
AUTH_SENDGRID_KEY=your-api-key
AUTH_POSTMARK_KEY=your-api-key
AUTH_MAILGUN_KEY=your-api-key
```

## Loops magic-link template

The Loops transactional template receives the magic link as its only data variable, case-sensitive `url`. Pass the API key and the template's Transactional ID in the provider options.

```ts
Loops({
  apiKey: process.env.AUTH_LOOPS_KEY,
  transactionalId: process.env.AUTH_LOOPS_TRANSACTIONAL_ID,
})
```

## Custom HTTP email delivery

Configure an `email` provider alongside a database adapter and implement `sendVerificationRequest` to send the generated `url` to `identifier`. Start the flow with `signIn("http-email", { email })`.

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

## Unicode normalization in email sign-in (4.24.15)

Email sign-in applies Unicode NFKC normalization to the address before validating it.

## Magic-link token lifecycle

An email address can have several outstanding `VerificationToken` rows at once. Each token is single-use and expires after one day by default, configurable through the email provider's `maxAge` in seconds. Periodically remove expired rows left by unfinished sign-ins.

```ts
Postmark({ maxAge: 15 * 60 })
```

## Apple callback configuration

Register the application's Apple callback URL directly and leave `redirectProxyUrl` unset for Apple.

## GitHub OAuth issuer in NextAuth.js v4

`next-auth@4.24.14` sets the built-in GitHub provider's default issuer to `https://github.com/login/oauth`. Upgrade if GitHub sign-in on an older v4 release fails when `openid-client` validates the `iss` authorization callback parameter. [Release notes](https://github.com/nextauthjs/next-auth/releases/tag/next-auth%404.24.14)

## Linking and unlinking OAuth accounts

To link a second OAuth account with the same email, sign in to the existing user first, then complete sign-in with the second provider. Manual unlinking requires an adapter that implements `unlinkAccount`.

## Native OAuth clients

Auth.js runs OAuth on the server as a confidential client. Native mobile and desktop apps that run OAuth directly need a public-client flow.

## Experimental Passkey setup

Use Node.js 20 or later, `@simplewebauthn/server@9.0.3`, and a compatible database adapter. The provider guide lists minimum versions of `next-auth@5.0.0-beta.17` or `@auth/sveltekit@1.0.2`, with `@auth/prisma-adapter@1.3.3`, `@auth/unstorage-adapter@2.1.0`, or `@auth/drizzle-adapter@1.1.1`.

```ts
export default {
  adapter: PrismaAdapter(prisma),
  providers: [Passkey],
  experimental: { enableWebAuthn: true },
}
```

## Passkey authenticator migration

Apply the authenticator migration for your adapter before enabling Passkey. In Prisma, add `Authenticator Authenticator[]` to the existing `User` model and add the authenticator model.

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
