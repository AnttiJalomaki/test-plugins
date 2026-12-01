# Prisma Postgres and product surfaces

## Hosted and temporary database provisioning

### Prisma Postgres provisioning and availability

(5.22.0; Early Access)

Prisma Postgres is available as a managed, serverless PostgreSQL service with pay-as-you-go billing.

(6.0.0)

Prisma Postgres is free to use during Early Access.

(6.4.0)

Prisma Postgres is generally available. Use the new `--db` flag to provision a hosted database when initializing a project.

```sh
npx prisma init --db
```

### Prompt-based schema and database setup

(6.6.0)

`prisma init --prompt` generates a Prisma schema from a description and deploys it to a new Prisma Postgres instance. `--vibe` is an alias.

```sh
npx prisma init --prompt "Simple habit tracker application"
```

### Link an existing project to Prisma Postgres

(7.6.0)

Run `prisma postgres link` from a local project to connect it to a Prisma Postgres database.

```sh
npx prisma postgres link
```

### Temporary databases and JSON output

(6.13.0)

Run `npx create-db` to provision a database without signing in. The instance is deleted after 24 hours unless you claim it in Prisma Console. [Temporary database setup](https://www.prisma.io/docs/postgres/introduction/npx-create-db)

(6.15.0)

Pass `--json` to get database details, including connection information, in JSON for scripts and CI workflows.

```sh
npx create-db --json
```

## Local Prisma Postgres databases

### Starting and persisting local databases

(6.8.0; Early Access)

Run `npx prisma dev` to start a local Prisma Postgres instance without Docker. Set the PostgreSQL datasource `url` to the `prisma+postgres://` URL the command prints, then run migrations and queries against that instance.

```prisma
datasource db {
  provider = "postgresql"
  url      = "prisma+postgres://localhost:51213/?api_key=ey..."
}
```

(6.9.0; Preview)

`prisma dev` preserves databases across invocations and supports running multiple local instances concurrently. `prisma init` now defaults to local Prisma Postgres.

### Direct connections to local Prisma Postgres (Early Access)

(6.10.0)

Use the direct `postgres://` URL printed by `prisma dev` to connect a standard PostgreSQL client or another ORM to the local instance.

### Stop and remove local Prisma Postgres instances

(6.11.0)

`prisma dev stop` stops local instances, including those started from VS Code. `prisma dev rm` deletes their files. Both commands accept name globs to target one or more instances.

```sh
npx prisma dev stop mydb
npx prisma dev rm mydb
```

## Direct connections, pooling, and serverless access

### Direct TCP connection availability

(6.9.0; Preview)

New Prisma Postgres instances provide a `postgres://` TCP connection URL that standard PostgreSQL tools and ORMs can use. Serverless environments can use the Early Access Prisma Postgres serverless driver.

(6.17.0)

Direct connections have graduated from Preview. Standard PostgreSQL clients, ORMs, and migration tools can use them in production.

### Connection pooling for direct Prisma Postgres connections

(6.19.0)

Add `pool=true` to the query string of a direct Prisma Postgres connection URL to enable pooling for standard PostgreSQL clients.

```text
postgres://USER:PASSWORD@HOST/postgres?sslmode=require&pool=true
```

### Prisma Postgres serverless driver

(7.0.0)

The updated driver supports row streaming, query pipelining, transactions, batch operations, and parameterized SQL tagged templates. It runs on Cloudflare Workers, Vercel Edge Functions, Deno Deploy, AWS Lambda, and Bun. [Serverless driver documentation](https://www.prisma.io/docs/postgres/database/serverless-driver)

## Regions, backups, billing, and metrics

### Prisma Postgres regions

(6.8.0)

Select Asia Pacific (Singapore), region `ap-southeast-1`, when provisioning a new Prisma Postgres instance in Singapore.

(6.9.0)

Select San Francisco (`us-west-1`) when provisioning a Prisma Postgres instance in that region.

(6.11.0)

Select Frankfurt (`eu-central-1`) when provisioning a new Prisma Postgres instance in that region.

### Restore backups in Prisma Console

(6.9.0)

Open the database's **Backups** tab in Prisma Console and select an available backup to restore a previous database state.

### Estimate Prisma Postgres costs

(6.11.0)

Enter expected storage and operation count in the Pricing Calculator to compare estimated charges across plans. [Pricing Calculator](https://www.prisma.io/pricing?calculator)

### Billing and usage in Prisma Console

(6.17.0)

Open the Prisma Console Dashboard to see the estimated upcoming invoice, total storage used, database count, cumulative operations, and operations per day.

### Per-database metrics in Prisma Console

(6.18.0)

Open an individual database in Prisma Console to see total egress, average response size, and average query duration.

## Console access and OAuth applications

### Compliance records and audit logs

(5.21.0)

Open Organization Settings to view compliance documentation, certifications, and audit logs.

### Listing and revoking OAuth access

(6.14.0)

Remove an app from your connected apps list in Prisma Console to revoke its OAuth access immediately.

(6.16.0)

In Prisma Console, open **Integrations** in the sidebar to see which third-party OAuth apps currently have access to your account.

## Management API and workflow integrations

### Management API operations and availability

(6.13.0)

Use the REST API to provision or delete instances, create or retrieve connection strings, and manage projects from automation. [Management API reference](https://www.prisma.io/docs/postgres/database/api-reference/management-api)

(6.15.0)

The Prisma Postgres Management API is generally available. You can now create a project without provisioning a database at the same time. [Management API guide](https://www.prisma.io/docs/guides/management-api-basic)

### Prisma Postgres GitHub Actions

(6.13.0)

Use the marketplace actions to provision a database for pull request tests and delete it when it is no longer needed. [Create action](https://github.com/marketplace/actions/create-prisma-postgres-database) · [Delete action](https://github.com/marketplace/actions/delete-prisma-postgres-database)

### Prisma Postgres in Vercel Marketplace

(6.7.0)

Use the Vercel Marketplace integration to provision Prisma Postgres from the Vercel Dashboard, connect an instance to a Vercel app, and manage its billing through your Vercel account. [Marketplace integration](https://vercel.com/marketplace/prisma)

### Prisma Postgres support for all Vercel PostgreSQL templates

(6.11.0)

You can now use Prisma Postgres as the database for any Vercel template that requires PostgreSQL, including templates that use Drizzle ORM or Postgres.js. [Vercel PostgreSQL templates](https://vercel.com/templates?search=postgres)

### Prisma Postgres integration for Pipedream

(6.15.0)

Pipedream workflows can provision Prisma Postgres databases in response to app events and connect Prisma Postgres with other apps in the workflow.

## Security rules and PostgreSQL search extensions

### TypeScript security rules for frontend access (Early Access)

(6.7.0)

Prisma Postgres supports direct access from frontend apps using fine-grained security rules defined in TypeScript. Apply to the private Early Access program to use the feature. [Early Access application](https://pris.ly/sr-form)

### `pgvector` on Prisma Postgres (Early Access)

(6.13.0)

Enable `pgvector` with a custom migration and query vector data with TypedSQL while native Prisma ORM support is pending. [Postgres extensions](https://www.prisma.io/docs/postgres/database/postgres-extensions)

### Trigram search on Prisma Postgres

(product-updates)

Prisma Postgres supports the `pg_trgm` extension for typo-tolerant matching alongside full-text search using `tsvector` and GIN indexes. [Full-text search guide](https://www.prisma.io/blog/you-dont-need-elasticsearch-postgres-already-has-full-text-search)

## Accelerate, Optimize, and Pulse

### Prisma Accelerate on-demand cache invalidation

(5.20.0)

Prisma Accelerate lets you invalidate cached query results on demand after the underlying data changes. This lets you keep longer cache lifetimes while refreshing affected results when needed.

### Configurable Prisma Accelerate query limits

(5.20.0)

Prisma Accelerate lets you configure limits for query duration and response size. The limits you can set depend on your pricing plan.

### Static IPs for Prisma Accelerate

(product-updates)

Prisma Accelerate introduced static IP support in 5.13.0 so you can allowlist Accelerate's outbound addresses on your database firewall. [Release notes](https://www.prisma.io/changelog/2024-04-25)

### New Optimize recommendations

(5.21.0)

Optimize flags repeated queries as candidates for caching and flags over-fetching so you can use `select` to fetch only the fields you need.

### Optimize starter project in `try-prisma`

(5.22.0)

Use `try-prisma` to get the Optimize starter project.

### Prisma Pulse event persistence

(product-updates)

Prisma Pulse added event persistence in 5.15.0 to guarantee delivery of database change events. [Release notes](https://www.prisma.io/changelog/2024-06-06)

## Compute deployment and environments

### Compute deployment and availability

(7.9.0; public beta)

Compute runs apps as long-lived Bun processes colocated with Prisma Postgres and supports other databases. Deploy through the CLI or GitHub integration to get a versioned release with a preview URL, and roll back by promoting a previous release.

(product-updates; generally available)

You can deploy production apps on Prisma Compute. The Free plan includes one million requests per month. [Release notes](https://www.prisma.io/changelog/2026-08-28)

### Prisma Compute environments and domains

(7.9.0)

Each branch gets its own app and database. Add a CNAME for a custom domain and Compute provisions and renews its TLS certificate.

### Import existing repositories into Prisma Compute

(product-updates)

Compute can import any existing GitHub repository for deployment. [Release notes](https://www.prisma.io/changelog/2026-08-02)

### Pin a Compute preview branch

(product-updates)

You can pin a preview branch for a Prisma Compute app. [Release notes](https://www.prisma.io/changelog/2026-07-17)

### Configure Compute deployments in TypeScript

(product-updates)

Use `prisma.compute.ts` to configure Prisma Compute deployments. [Release notes](https://www.prisma.io/changelog/2026-06-19)

### Manage Compute apps and deployments through the API

(product-updates)

Use the Management API's `/v1/apps` and `/v1/deployments` to manage Compute apps and deployments from automation. The deployments API includes a logs endpoint. [Release notes](https://www.prisma.io/changelog/2026-06-24)

## Object Store

### Object Store buckets

(product-updates)

Use S3-compatible Object Store buckets to store files in a Prisma project. Manage buckets through Prisma Console or the Management API. [Release notes](https://www.prisma.io/changelog/2026-07-24) · [Object Store buckets](https://www.prisma.io/blog/object-store-buckets)

## Prisma 8 integrations

### Supabase support in Prisma 8

(product-updates)

Use the `@prisma/orm-extension-supabase` extension to run Prisma 8 with a standard Supabase project. [Release notes](https://www.prisma.io/changelog/2026-07-17)

### Searchable field-level encryption in Prisma 8

(product-updates)

The CipherStash integration supports equality, free-text, and range queries over encrypted fields, with identity-based key management. [Integration overview](https://www.prisma.io/blog/search-encrypted-data-with-prisma-next-and-cipherstash)

### Typed PostgreSQL paths in Prisma 8

(product-updates)

Use the `prisma-ltree` extension for typed PostgreSQL `ltree` columns and ancestor or descendant queries. [Extension overview](https://www.prisma.io/blog/prisma-next-ltree-extension)
