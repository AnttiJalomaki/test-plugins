# Architecture and setup

## Core architecture and project setup

### Core plugin and block ownership

(2.0.0) Mercur 2.0 ships marketplace fundamentals in `@mercurjs/core-plugin`, including Custom Fields and workflows for carts, orders, pricing, and vendors that projects can extend, hook into, or replace. Registry blocks copy source into the project and can include modules, links, workflows, API routes, and Admin and Vendor UI extensions.

### Local setup and panel URLs

(2.0.0) The starter uses Bun and Turborepo with the backend and both panels in one workspace. Install Node.js 20+, PostgreSQL, Redis, and Git.

```bash
bunx @mercurjs/cli create my-marketplace
cd my-marketplace
npm run dev
```

The scaffold also supports `npx @mercurjs/cli create my-marketplace`. The backend serves the API at `http://localhost:9000`, Admin at `/dashboard`, and Vendor at `/seller`.

### Database setup during scaffolding

(2026-11-mercurjs-mercur-release-notes) `create-mercur-app` checks PostgreSQL and creates the database before scaffolding. It reports server, credential, or database-name errors during setup.

### Seed data and default configuration

(0.9.0) The release includes a seed script for populating a Mercur instance with initial data.

(1.0.0) The seed script now creates default configuration rules.

## Runtime compatibility and database upgrades

### Medusa baseline and beta limitations

(0.9.0) Mercur 0.9.0 is the first marketplace release and its Medusa baseline is 2.7.0. The release notes identify open edge cases in multi-vendor order processing, commission calculation in some currency scenarios, and input validation on some API endpoints.

### Medusa version and database migrations

(2026-09-mercurjs-mercur-release-notes) Mercur v2.3.4 updates Medusa to `2.20.1`. Run the database migrations when upgrading to pick up the new columns on offers, sellers, and commission lines.

### Medusa 2.21.2 and Zod 4

(2026-10-mercurjs-mercur-release-notes) Mercur v2.3.6 pins `@medusajs/*` packages to `2.21.2` and upgrades the workspace to Zod 4. Update single-argument `z.record(value)` calls in custom validators to supply both the key and value schemas, for example `z.record(z.string(), z.number())`.

### Node and Medusa upgrade

(2026-11-mercurjs-mercur-release-notes) Mercur v2.4.0 moves to Medusa 2.22.0, requires Node 22.22+, and needs database migrations for the payout tables, seller region links, order-group metadata, and nullable seller lead times. The release recommends Node 24.22.1+ or 22.23.4+ for the October security updates.

### Medusa numeric input and body parser errors

(2026-11-mercurjs-mercur-release-notes) Mercur v2.4.1 uses Medusa 2.22.3, where `BigNumber` and `MathBN` throw on invalid input. A malformed `bodyParser.sizeLimit` throws when the route is hit.

### Medusa workflow patches in configuration imports

(2026-10-mercurjs-mercur-release-notes) Blocks imported in `medusa-config.ts` see the patched Medusa workflows because Mercur applies the patches on import.

## Storefront dependencies and pricing

### Storefront Next.js update

(2026-09-mercurjs-mercur-release-notes) Mercur v2.3.5 updates `next` to `15.5.24` in `apps/storefront` to address security advisories. Apply that dependency update to storefronts based on this app.

### Storefront upgrade and pricing

(2026-11-mercurjs-mercur-release-notes) The Next 16 storefront uses Cache Components and fetches catalog prices anonymously, so customer-group prices appear only in the cart. Set `NEXT_PUBLIC_BASE_URL` for canonical and structured-data URLs.

## Caching and telemetry

### Caching enabled by default

(2026-11-mercurjs-mercur-release-notes) In v2.4.1, `withMercur` enables the Medusa Caching Module, with product-list TTLs of 300 seconds for Store and 60 seconds for Admin and Vendor. Caching defaults to an in-memory store per instance, and `projectConfig.redisUrl` enables shared Redis caching across instances.

Disable caching with this config.

```ts
withMercur({ featureFlags: { caching: false } })
```

### Telemetry payloads and controls

(2026-11-mercurjs-mercur-release-notes) By default the server sends a startup event and daily heartbeat with a random installation ID, version and environment details, feature flags, one-time milestones, and marketplace counts in ranges. The CLI reports command and flag names, exit code, and duration, with values limited to boolean or fixed-choice flags.

(2026-11-mercurjs-mercur-release-notes) Telemetry is disabled in CI, with `NODE_ENV=test`, and in worker processes, and `MERCUR_TELEMETRY_DEBUG=true` prints payloads in place of sending them. Opt out with `MERCUR_DISABLE_TELEMETRY`, `DO_NOT_TRACK`, or this config.

```ts
withMercur({ projectConfig: { mercur: { telemetry: false } } })
```
