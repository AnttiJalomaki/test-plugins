# Placement, Jurisdictions, and Limits

## Account and query limits

### Daily limits on the Workers Free plan (2025)

Enforcement began on February 10, 2025. When a Workers Free account exceeds its daily D1 limits, queries through the Workers binding and the REST API fail until the next reset at 00:00 UTC.

### Workers Free row-limit diagnostics

The error starts with `Your account has exceeded D1's free tier daily row read limit.` or `Your account has exceeded D1's free tier daily row write limit.`, depending on which quota was reached. D1 also sends an email when either daily limit is reached.

### Workers Paid account storage limit (2025)

The combined D1 storage limit for a Workers Paid account increased from 250 GB to 1 TB.

### 50 MB query result limit (2026-10-cloudflare-d1-release-notes)

Starting November 4, 2026, D1 rejects query results larger than 50 MB with the error below (REST API imports and exports are exempt). Select only the columns you need and paginate large results with `LIMIT` and `OFFSET`.

```text
D1 query result exceeded the maximum response size limit of 50 MB
```

## Choose primary placement and jurisdiction

### Primary placement and location hints

By default, D1 places the primary near the origin of the database creation request. Use `--location` at creation to prefer a region. D1 places the primary at the nearest available location by latency to the hint.

```sh
wrangler d1 create example-db --location=weur
```

Supported hints are `wnam` (western North America), `enam` (eastern North America), `weur` (western Europe), `eeur` (eastern Europe), `apac` (Asia-Pacific), and `oc` (Oceania). D1 does not run in South America (`sam`), Africa (`afr`), or the Middle East (`me`).

### Database jurisdictions, values, and precedence

(2025) Set a jurisdiction when creating a D1 database to guarantee where it runs and stores data.

Use `eu` for the European Union or `fedramp` for FedRAMP-compliant data centers. An existing database cannot gain or change a jurisdiction. If both a jurisdiction and a location hint are supplied at creation, the jurisdiction takes precedence. Workers can still access a jurisdiction-restricted database from anywhere.

```sh
wrangler d1 create example-db --jurisdiction=eu
```

For `POST /accounts/<account_id>/d1/database`, set `jurisdiction` in the JSON body.

```json
{"name": "example-db", "jurisdiction": "eu"}
```

### United States jurisdiction (2026-10-cloudflare-d1-release-notes)

Create a D1 database with `--jurisdiction=us` to keep database execution and stored data within the United States.

```sh
npx wrangler@latest d1 create db-with-us-jurisdiction --jurisdiction=us
```

### Terraform location hint updates

With the updated Terraform provider, changing `primary_location_hint` on a `cloudflare_d1_database` resource no longer forces Terraform to replace the database.
