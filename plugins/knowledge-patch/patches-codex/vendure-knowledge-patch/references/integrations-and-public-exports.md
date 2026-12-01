# Integrations and Public Exports

## Email transport and templates

### Email transport and generation [^o]

The email plugin supports asynchronous generators from 3.6.0, and 3.6.5 adds pooled SMTP settings to `SMTPTransportOptions`. When upgrading to 3.7.0, check custom MJML templates and Nodemailer transport settings against MJML v5 and Nodemailer v9.

## Payment providers and transitions

### Mollie Payments API [^o]

For `MolliePlugin` in 3.4.0, install `@mollie/api-client@4.3.3` for the move to the Payments API. Version 3.5.3 allows overriding `immediateCapture` at plugin level.

### Stripe payment extensions [^o]

The payments plugin exports `StripeService` from 3.4.0 for custom payment flows, and the Stripe handler passes metadata to `createPayment` from 3.3.8.

### Payment state transitions [^o]

From 3.4.0, payment state transitions use the channel-specific context with the default channel as a fallback. The payments plugin accounts for `ArrangingAdditionalPayment` from 3.5.1.

## GraphiQL configuration

### GraphiQL plugin [^o]

GraphiQL is available through the `@vendure/graphiql-plugin` package from 3.3.0.

### GraphiQL request origin [^n]

The GraphiQL page sends API requests to the server origin that served the page, independent of `apiOptions.hostname`. The plugin also honors a custom `route`.

## Tracing, telemetry, and Sentry

### Tracing and usage telemetry [^o]

Version 3.3.0 introduces `@vendure/telemetry-plugin` for tracing. Core adds anonymous usage telemetry in 3.6.0, covering strategy, integration, and feature adoption, with a v2 schema and heartbeat in 3.7.2.

### Sentry plugin configuration [^o]

Version 3.5.0 migrates `@vendure/sentry-plugin` to `@sentry/nestjs` and changes its configuration. It adds log capture and logs an error for a missing DSN while allowing startup to continue.

## Public service exports

### Province entity and service [^o]

From 3.7.1, plugins can import `Province` and `ProvinceService` from `@vendure/core` for province data and operations.

```ts
import { Province, ProvinceService } from '@vendure/core'
```

### API key service export [^t]

In 3.7.4, plugins can import `ApiKeyService` from `@vendure/core`.

## MCP tools and authentication

### MCP stock adjustments [^n]

The MCP `adjust_stock` tool locks stock levels during the read and update, preventing concurrent calls from overwriting one another.

### MCP asset uploads [^n]

The MCP `upload_asset` tool publishes a `created` `AssetEvent`, so asset creation handlers also receive uploads from MCP clients.

### MCP OAuth sessions [^n]

The MCP plugin accepts OAuth bearer tokens on PostgreSQL with `UuidIdStrategy`. MCP sessions record the caller's API type.

### MCP SDK numeric IDs [^n]

With the auto-increment ID strategy, the MCP SDK's `idSchema` converts digit-only string IDs such as `"9"` to numbers before passing them to tools.

[^o]: Source: `official-changelog-2025-current`. Versions are stated in the individual guidance.
[^t]: Source: `2026-10-vendure-core-release-notes`. Version-specific guidance identifies 3.7.4 or 3.8.1 where supplied.
[^n]: Source: `2026-11-vendure-core-release-notes` (3.8.2).
