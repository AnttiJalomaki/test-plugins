# Replication and data location

## Primary placement and location hints

By default, D1 places the primary near the origin of the database creation request. Use `--location` at creation to prefer a region. D1 places the primary at the nearest available location by latency to the hint.

```sh
wrangler d1 create example-db --location=weur
```

Supported hints are `wnam` (western North America), `enam` (eastern North America), `weur` (western Europe), `eeur` (eastern Europe), `apac` (Asia-Pacific), and `oc` (Oceania). D1 does not run in South America (`sam`), Africa (`afr`), or the Middle East (`me`).

## Database jurisdictions, values, and precedence

Attribution: `2025`.

Set a jurisdiction when creating a D1 database to guarantee where it runs and stores data.

Use `eu` for the European Union or `fedramp` for FedRAMP-compliant data centers. An existing database cannot gain or change a jurisdiction. If both a jurisdiction and a location hint are supplied at creation, the jurisdiction takes precedence. Workers can still access a jurisdiction-restricted database from anywhere.

```sh
wrangler d1 create example-db --jurisdiction=eu
```

For `POST /accounts/<account_id>/d1/database`, set `jurisdiction` in the JSON body.

```json
{"name": "example-db", "jurisdiction": "eu"}
```

Attribution: `2026-10-cloudflare-d1-release-notes`.

Create a D1 database with `--jurisdiction=us` to keep database execution and stored data within the United States.

```sh
npx wrangler@latest d1 create db-with-us-jurisdiction --jurisdiction=us
```

## Terraform location hint updates

With the updated Terraform provider, changing `primary_location_hint` on a `cloudflare_d1_database` resource no longer forces Terraform to replace the database.

## Database replication controls

In the dashboard, open the database's **Settings** and choose **Enable Read Replication**. Use `PUT` on the database endpoint with a `D1:Edit` token and set `read_replication.mode` to `auto` or `disabled`. A `GET` on the same endpoint with a `D1:Read` token reports the setting in `result.read_replication.mode`.

```sh
curl -X PUT "https://api.cloudflare.com/client/v4/accounts/${ACCOUNT_ID}/d1/database/${DATABASE_ID}" \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"read_replication":{"mode":"auto"}}'
```

## Read replica provisioning and placement

Attribution: `2025`.

When read replication is enabled, D1 provisions one read replica per supported region and automatically routes eligible reads made through the Workers Sessions API. Replicas activate based on query traffic and carry no additional charge.

Read replication includes a replica in the primary's own region. For a database created with a jurisdiction, D1 creates replicas only within that jurisdiction.

## Session routing and disablement

The Sessions API is available only through the D1 Workers binding. Queries outside a session go to the primary. Existing session code works with replication disabled, and replicas can take up to 24 hours to stop serving requests after disablement.

## Session starting constraints

`env.DB.withSession("first-primary")` starts with a query on the primary and allows subsequent reads to use replicas. The default, `"first-unconstrained"`, allows the first read to use any instance. Queries in either session are sequentially consistent.

## Resuming a session from a bookmark

`session.getBookmark()` returns the latest bookmark as a string, or `null` before the first query in a session started without a bookmark. Pass a saved bookmark directly to `withSession()` to start at a database version at least as recent as the one that bookmark identifies.

```js
const session = env.DB.withSession("first-primary");
await session.prepare("SELECT 1").run();
const bookmark = session.getBookmark();
const resumedSession = env.DB.withSession(bookmark ?? "first-primary");
```

## Query execution location

Remote query results include `meta.served_by_region` and `meta.served_by_primary` regardless of session use or replication settings. Both fields are `undefined` for local D1 queries in `wrangler dev`.
