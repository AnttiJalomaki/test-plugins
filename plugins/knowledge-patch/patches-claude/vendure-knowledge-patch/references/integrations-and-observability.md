# Integrations and observability

## Email generation and transport

### Email transport and generation

*Source: `official-changelog-2025-current`.*

The email plugin supports asynchronous generators from 3.6.0, and 3.6.5 adds pooled SMTP settings to `SMTPTransportOptions`. When upgrading to 3.7.0, check custom MJML templates and Nodemailer transport settings against MJML v5 and Nodemailer v9.

## Health checks and monitoring

### Custom health checks

*Source: `official-changelog-2025-current`.*

External-component health checks were deprecated in 3.6.0, and 3.7.0 removes the transitive `@nestjs/terminus` dependency. Install it directly if custom health checks import it.

### Health endpoint

*Source: `2026-10-vendure-core-release-notes`.*

The `/health` endpoint skips health-check strategies, so run any dependency checks separately.

### Sentry plugin configuration

*Source: `official-changelog-2025-current`.*

Version 3.5.0 migrates `@vendure/sentry-plugin` to `@sentry/nestjs` and changes its configuration. It adds log capture and logs an error for a missing DSN while allowing startup to continue.

### Tracing and usage telemetry

*Source: `official-changelog-2025-current`.*

Version 3.3.0 introduces `@vendure/telemetry-plugin` for tracing. Core adds anonymous usage telemetry in 3.6.0, covering strategy, integration, and feature adoption, with a v2 schema and heartbeat in 3.7.2.

## GraphiQL plugin and request routing

### GraphiQL plugin

*Source: `official-changelog-2025-current`.*

GraphiQL is available through the `@vendure/graphiql-plugin` package from 3.3.0.

### GraphiQL asset paths

*Source: `2026-10-vendure-core-release-notes`.*

Version 3.8.1 fixes disclosure of file existence outside the GraphiQL plugin's asset directory. [Security advisory](https://github.com/vendurehq/vendure/security/advisories/GHSA-fw8w-3xpv-rg9p)

### GraphiQL request origin

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

The GraphiQL page sends API requests to the server origin that served the page, independent of `apiOptions.hostname`. The plugin also honors a custom `route`.

## MCP tools and authentication

### MCP stock adjustments

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

The MCP `adjust_stock` tool locks stock levels during the read and update, preventing concurrent calls from overwriting one another.

### MCP asset uploads

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

The MCP `upload_asset` tool publishes a `created` `AssetEvent`, so asset creation handlers also receive uploads from MCP clients.

### MCP OAuth sessions

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

The MCP plugin accepts OAuth bearer tokens on PostgreSQL with `UuidIdStrategy`. MCP sessions record the caller's API type.

### MCP SDK numeric IDs

*Source: `2026-11-vendure-core-release-notes` (3.8.2).*

With the auto-increment ID strategy, the MCP SDK's `idSchema` converts digit-only string IDs such as `"9"` to numbers before passing them to tools.
