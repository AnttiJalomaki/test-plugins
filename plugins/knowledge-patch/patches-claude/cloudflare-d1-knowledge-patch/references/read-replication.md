# Read Replication

## Provision and control replicas

### Read replica provisioning and placement

(2025) When read replication is enabled, D1 provisions one read replica per supported region and automatically routes eligible reads made through the Workers Sessions API. Replicas activate based on query traffic and carry no additional charge.

Read replication includes a replica in the primary's own region. For a database created with a jurisdiction, D1 creates replicas only within that jurisdiction.

### Database replication controls

In the dashboard, open the database's **Settings** and choose **Enable Read Replication**. Use `PUT` on the database endpoint with a `D1:Edit` token and set `read_replication.mode` to `auto` or `disabled`. A `GET` on the same endpoint with a `D1:Read` token reports the setting in `result.read_replication.mode`.

```sh
curl -X PUT "https://api.cloudflare.com/client/v4/accounts/${ACCOUNT_ID}/d1/database/${DATABASE_ID}" \
  -H "Authorization: Bearer ${TOKEN}" \
  -H "Content-Type: application/json" \
  -d '{"read_replication":{"mode":"auto"}}'
```

### Session routing and disablement

The Sessions API is available only through the D1 Workers binding. Queries outside a session go to the primary. Existing session code works with replication disabled, and replicas can take up to 24 hours to stop serving requests after disablement.

## Start and resume sessions

### Session starting constraints

`env.DB.withSession("first-primary")` starts with a query on the primary and allows subsequent reads to use replicas. The default, `"first-unconstrained"`, allows the first read to use any instance. Queries in either session are sequentially consistent.

### Resuming a session from a bookmark

`session.getBookmark()` returns the latest bookmark as a string, or `null` before the first query in a session started without a bookmark. Pass a saved bookmark directly to `withSession()` to start at a database version at least as recent as the one that bookmark identifies.

```js
const session = env.DB.withSession("first-primary");
await session.prepare("SELECT 1").run();
const bookmark = session.getBookmark();
const resumedSession = env.DB.withSession(bookmark ?? "first-primary");
```

## Observe request placement

### Query execution location

Remote query results include `meta.served_by_region` and `meta.served_by_primary` regardless of session use or replication settings. Both fields are `undefined` for local D1 queries in `wrangler dev`.

### Regional database metrics

The database dashboard breaks down metrics by the region that processed D1 requests.
