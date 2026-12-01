# Infrastructure and Observability

[Return to the skill index](../SKILL.md).

## Infrastructure setup and dashboard

### Self-service SAML onboarding (1.5.0)

Organization admins on the Infrastructure Pro or Business tier can open `https://better-auth.com/dashboard/[project]/organization/[orgId]/enterprise` and generate a link that guides a customer through configuring their SAML identity provider. The same page shows connection status and lets admins manage provider configurations.

### Infrastructure plugin setup

Install `@better-auth/infra` and set `BETTER_AUTH_API_KEY` from the infrastructure project's dashboard. Register `dash({ apiKey })` for automatic audit logging and dashboard administration or `sentinel({ apiKey, security })` for Pro-and-up abuse protection. The plugins can run independently and both accept `apiUrl` and `kvUrl` overrides. Pair them with `dashClient()` for audit queries and `sentinelClient()` for browser challenges.

### Dashboard activity tracking

Enable `dash({ activityTracking: { enabled: true, updateInterval: 300_000 } })` and migrate the user schema before deploying it. The plugin adds the `lastActiveAt` date field and updates it on user activity, with a default update interval of five minutes.

### Dashboard audit queries

Register `dashClient()` to call `authClient.dash.getAuditLogs()`. Queries can combine `organizationId`, `identifier`, and `eventType`. To query for a user, provide `userId`, a `user` with an ID, or `session`. Customize how those inputs resolve to a user ID with `dashClient({ resolveUserId })`. Results expose `events`, `total`, `limit`, and `offset` under `data`. Pagination starts at offset `0` with a default limit of `50` and a maximum of `100`.

```ts
const { data: session } = await authClient.getSession();
if (session) {
  const { data } = await authClient.dash.getAuditLogs({
    session,
    eventType: "user_signed_in",
    limit: 50,
    offset: 0,
  });
  console.log(data?.events);
}
```

### Dashboard administration routes

`dash()` registers authenticated management routes under `/dash` and event queries under `/events`. Use `GET /events/types` to find event types and `GET /events/audit-logs` to query logs. Operational routes include `POST /dash/sessions/revoke-all`, `POST /dash/organization/directory/token` for directory token regeneration, and `POST /dash/organization/log-drain/test` to test a log drain, all relative to the auth mount.

## Sentinel abuse protection

### Sentinel credential and signup policies

Under `sentinel({ security })`, `credentialStuffing` counts failed logins per visitor and resets that count after a successful login. The rules are configurable independently.

- `credentialStuffing` accepts `thresholds.challenge`, `thresholds.block`, `windowSeconds`, and `cooldownSeconds`.
- `freeTrialAbuse` tracks accounts per visitor fingerprint and accepts `thresholds`, `maxAccountsPerVisitor`, and `action`.
- `velocity` accepts `thresholds`, `action`, `windowSeconds`, `maxSignupsPerVisitor`, `maxPasswordResetsPerIp`, and `maxSignInsPerIp`.

```ts
sentinel({
  security: {
    credentialStuffing: {
      enabled: true,
      thresholds: { challenge: 3, block: 5 },
      windowSeconds: 3600,
      cooldownSeconds: 900,
    },
    velocity: { enabled: true, maxPasswordResetsPerIp: 10, windowSeconds: 3600 },
  },
});
```

### Sentinel password and email checks

Set `compromisedPassword: { enabled: true, minBreachCount: 1, action: "block" }` to reject breached passwords. The breach lookup sends a five-character hash prefix. Enable `emailValidation` with `strictness: "low"` for known disposable domains, `"medium"` to check MX records as well, or `"high"` to add heuristic checks.

### Sentinel location and network rules

Use `impossibleTravel: { enabled: true, maxSpeedKmh: 1000, action: "challenge" }` to configure the travel-speed check. `geoBlocking` takes an `allowList` or `denyList` of ISO 3166-1 alpha-2 codes and a `"challenge"` or `"block"` action. `botBlocking` and `suspiciousIpBlocking` accept a boolean or `{ action }`, with `"log"`, `"challenge"`, and `"block"` available.

### Sentinel dormant-account notifications

Configure `security.staleUsers` with `enabled`, `staleDays`, and `action` to detect activity on dormant accounts, then set `notifyUser`, `notifyAdmin`, and `adminEmail` to control email delivery. Set `security.unknownDeviceNotification: true` to enable unknown-device notifications.

```ts
sentinel({
  security: {
    unknownDeviceNotification: true,
    staleUsers: {
      enabled: true,
      staleDays: 90,
      action: "log",
      notifyUser: true,
      notifyAdmin: true,
      adminEmail: "security@example.com",
    },
  },
});
```

### Sentinel browser challenges

`sentinelClient()` supplies the visitor fingerprint as `X-Visitor-ID` and defaults `autoSolveChallenge` to `true`, submitting proof-of-work answers in `X-PoW-Solution`. Configure `security.challengeDifficulty` on the server, where it defaults to `18`. A missing `BETTER_AUTH_API_KEY` can leave checks in allow mode. Audit filters include `security_blocked`, `security_allowed` for requests allowed after a challenge, `security_velocity_exceeded`, and `security_stale_account`.

### Password-compromise checks in custom flows (2026-09-better-auth-release-notes)

Use the server-side `isPasswordCompromised` helper to check a password against Have I Been Pwned in a custom flow. [Helper details](https://github.com/better-auth/better-auth/pull/11147)

## Managed email and SMS

### Managed transactional email

On Pro and above, use `sendEmail({ to, template, variables })` or `createEmailSender({ apiKey, apiUrl }).send(...)` from `@better-auth/infra`. The service reads `BETTER_AUTH_API_KEY` and optionally `BETTER_AUTH_API_URL`. Check `success`, `messageId`, and `error` on the result. In auth callbacks, defer delivery with the runtime's background-task mechanism to keep delivery time out of the response.

```ts
const result = await sendEmail({
  to: "user@example.com",
  template: "reset-password",
  variables: {
    resetLink: "https://app.example.com/reset?token=example",
    userEmail: "user@example.com",
  },
});
```

### Managed email template variables

Pass the flow-specific keys through `variables`. Optional duration labels use strings, with `expirationMinutes` for time-limited codes and links and `expirationDays` for invitations.

- `verify-email` takes `verificationUrl` and `userEmail`, with optional `verificationCode`.
- `reset-password`, `magic-link`, and `delete-account` take `userEmail` plus `resetLink`, `magicLink`, or `deletionLink`, respectively.
- `change-email` takes `confirmationLink`, `newEmail`, and `currentEmail`.
- `sign-in-otp`, `verify-email-otp`, `reset-password-otp`, and `two-factor` take `otpCode` and `userEmail`.
- `invitation` takes `inviteLink`, `inviterName`, `inviterEmail`, `organizationName`, and `role`.
- `application-invite` takes `inviteLink`, `inviterName`, `inviterEmail`, and `inviteeEmail`.
- `stale-account-user` takes `userEmail`, `daysSinceLastActive`, and `loginTime`. `stale-account-admin` also takes `userId` and `adminEmail`.

### Managed authentication SMS

On Pro and above, call `sendSMS({ to, code, template }, config?)` with an E.164 number and a string code, or use `createSMSSender({ apiKey, apiUrl }).send(...)`. The service uses the same infrastructure environment variables and returns `{ success, messageId?, error? }`. Templates are `"phone-verification"`, `"two-factor"`, and `"sign-in-otp"`, with a generic verification message when `template` is omitted.

```ts
const result = await sendSMS({
  to: "+14155550123",
  code: "123456",
  template: "phone-verification",
});
```

### Automatic SMS delivery

With the phone authentication plugin and either `dash()` or `sentinel()`, infrastructure handles SMS for phone verification, phone-based two-factor authentication, and phone OTP sign-in. A custom `phoneNumber({ sendOTP })` callback can call `sendSMS` when the application needs to control delivery explicitly.

## Telemetry and tracing

### OpenTelemetry tracing

Register an OpenTelemetry tracer provider at startup to enable experimental endpoint, database, and hook spans. The library emits them via the `better-auth` tracer, and `better_auth.operation_id` can be used to group spans by operation.

```ts
import { NodeTracerProvider } from "@opentelemetry/sdk-trace-node";
import { ConsoleSpanExporter, SimpleSpanProcessor } from "@opentelemetry/sdk-trace-base";

const provider = new NodeTracerProvider({
  spanProcessors: [new SimpleSpanProcessor(new ConsoleSpanExporter())],
});
provider.register();
```

### Telemetry opt-in

Library telemetry is off by default. Set `telemetry.enabled: true` to opt in.

### OpenTelemetry span filters

Filter plugin middleware and lifecycle spans on `better_auth.hook.type` (`"middleware"`, `"onRequest"`, or `"onResponse"`) or `better_auth.context` (`"plugin:<id>"`). Database spans expose `db.operation` and `db.collection.name`.

### Per-instance OpenTelemetry controls (2026-09-better-auth-release-notes)

Turn off span creation for a single auth instance with `betterAuth({ experimental: { instrumentation: { enabled: false } } })` in 1.7.4. The 1.6 line gained per-instance span control in 1.6.31.

## Error page customization

### Built-in error page customization

Set `onAPIError.customizeDefaultErrorPage` to customize the built-in page at `/api/auth/error`. It accepts `colors`, `size`, `font`, and switches such as `disableBackgroundGrid`.

```ts
const auth = betterAuth({
  onAPIError: {
    customizeDefaultErrorPage: {
      colors: { background: "#ffffff", foreground: "#1d2433" },
      font: { defaultFamily: "system-ui, sans-serif" },
      disableBackgroundGrid: true,
    },
  },
});
```
