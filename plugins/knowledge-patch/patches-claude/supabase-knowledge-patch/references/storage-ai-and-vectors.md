# Storage, AI, and Vectors

## Contents

- [Upload, download, listing, and object lifecycle](#upload-download-listing-and-object-lifecycle)
- [S3 credentials and multipart compatibility](#s3-credentials-and-multipart-compatibility)
- [CDN, image transforms, errors, and logs](#cdn-image-transforms-errors-and-logs)
- [Analytics buckets and Iceberg catalogs](#analytics-buckets-and-iceberg-catalogs)
- [Vector buckets and similarity queries](#vector-buckets-and-similarity-queries)
- [Embedding generation, queues, and inference](#embedding-generation-queues-and-inference)
- [Python collections, permissions, and vector-store RPCs](#python-collections-permissions-and-vector-store-rpcs)

## Upload, download, listing, and object lifecycle

### Signed upload overwrites

Set `upsert: true` when creating the signed upload URL to enable overwrites with its token.

```ts
const bucket = supabase.storage.from('uploads')
const { data, error } = await bucket.createSignedUploadUrl('report.txt', { upsert: true })
if (error) throw error
await bucket.uploadToSignedUrl('report.txt', data.token, new Blob(['Report']))
```

### Storage download fetch options

Pass fetch options such as an abort signal or cache mode as the third argument to `download()`. The second argument is for download options such as image transforms.

```ts
const controller = new AbortController()
const { data, error } = await supabase.storage
  .from('avatars')
  .download('profile.png', {}, { signal: controller.signal })
```

### Storage object modification time

Read the modification timestamp as `data.lastModified` in the JavaScript result of `storage.from(bucket).info(path)`. The Storage API field is `last_modified`.

### Cursor-based Storage listing

Call `listV2({ prefix, limit })` and pass `data.nextCursor` as `cursor` while `data.hasNext` is true. File metadata is in `data.objects`, and each entry in `data.folders` contains a `name` and an optional `key`.

```ts
const bucket = supabase.storage.from('avatars')
const { data, error } = await bucket.listV2({ prefix: 'profiles/', limit: 100 })
if (data?.hasNext) {
  await bucket.listV2({ prefix: 'profiles/', limit: 100, cursor: data.nextCursor })
}
```

### Resumable upload metadata and signing

Send TUS requests to `https://<project-ref>.storage.supabase.co/storage/v1/upload/resumable` with a chunk size of `6 * 1024 * 1024` bytes and TUS metadata keys `bucketName` and `objectName`. To set the object's custom metadata, add a TUS metadata field named `metadata` containing a JSON string. For presigned TUS uploads, send the token returned by `createSignedUploadUrl()` in the `x-signature` header.

### Resumable upload lifetime and conflicts

A TUS upload URL lasts up to 24 hours and accepts one writer at a time. When separate URLs target the same object path, the first completed upload wins and the others receive HTTP 409. With `x-upsert: true`, the last completed upload wins.

### Upload size ceilings

The global Storage setting can be raised to 50 MB on Free or 500 GB on Pro and Team, and per-bucket limits must fit within it. Standard uploads are capped at 5 GB, so use resumable or S3 uploads for larger objects.

### Cross-bucket copies and moves

Pass `{ destinationBucket: 'archive' }` as the third argument to `copy()` or `move()` on the source bucket. A copy requires `SELECT` on the source and `INSERT` on the destination, with `UPDATE` permission for an overwrite. A move requires `SELECT` and `UPDATE`. Both operations are capped at 5 GB per object and assign ownership to the user performing the operation.

### Object ownership policies

Use `storage.objects.owner_id` for ownership checks, for example `owner_id = (select auth.uid()::text)`. The older `owner` column is deprecated, and objects created through the Dashboard or with a service key have an unset owner.

### Bulk object deletion

Pass at most 1,000 paths per call to `storage.from(bucket).remove(paths)`.

### Bucket lifecycle configuration (supabase-js)

Release-note attribution: `2026-09-supabase-supabase-js-release-notes`.

v2.116.0 adds bucket lifecycle configuration to the Storage client. The lifecycle API in that release drops the legacy prefix.

### Version-specific Storage URLs (supabase-js)

Starting in v2.116.0, Storage URL creation methods accept `versionId` to target a specific object version.

### Storage multipart field order (supabase-js)

Release-note attribution: `2026-10-supabase-supabase-js-release-notes`.

Starting in v2.117.3, the Storage client sends form fields before file parts in multipart uploads, so a streaming receiver can read the fields before the file data arrives.

### Content encoding for Storage uploads (supabase-js)

Starting in v2.118.0, Storage uploads support declaring `Content-Encoding` for encoded objects, such as `gzip` for already gzipped bytes.

### Storage existence errors (supabase-js)

Release-note attribution: `2026-11-supabase-supabase-js-release-notes`.

Starting in v2.119.0, `storage.from(bucket).exists(path)` distinguishes an invalid JWT or a missing bucket from a missing object. Check `error` before using `data` as an existence result.

### Undefined Storage upload options (supabase-js)

Starting in v2.119.0, Storage uploads treat `FileOptions` fields explicitly set to `undefined` as omitted.

### Storage object URL validation (supabase-js)

Starting in v2.119.2, the Storage client validates URL boundaries for object requests.

### Storage safeguards for SQL deletes

Storage now prevents direct SQL deletes from leaving orphaned backing objects.

## S3 credentials and multipart compatibility

### Hosted S3 session credentials

For requests scoped by user RLS, configure a path-style S3 client at `https://<project-ref>.storage.supabase.co/storage/v1/s3` with the project reference as the access key ID, the project's anon key as the secret access key, and the user access JWT as the session token. Generated Storage S3 keys give server-side clients full access across buckets and bypass RLS.

### S3 presigning and write compatibility

Enable the S3 protocol in Storage Settings to use presigned URLs with SigV4 query parameters. Omit `Content-MD5` and ACL or tagging headers on `PutObject` and `CreateMultipartUpload`. The S3 and Storage APIs share objects, and S3 deletes are permanent.

### Multipart upload expiration

Storage aborts incomplete S3 multipart uploads after 24 hours. To cancel one earlier, call `AbortMultipartUpload`.

## CDN, image transforms, errors, and logs

### Smart CDN invalidation

Smart CDN is enabled automatically on Pro and above and can take up to 60 seconds to invalidate updates or deletes, including transformed images. Upload `cacheControl` still governs the browser's cache lifetime, and a fresh URL query value such as `version=2` can force an origin fetch.

### Signed image transforms

A signed URL's token fixes the transformation options at signing time. Generate a new URL to change them.

### Image transform limits

Image transforms accept integer dimensions from 1 to 2,500 and source images up to 25 MB and 50 MP. The default resize mode is `cover`, and `quality` accepts 20 to 100 and defaults to 80.

### Storage error response formats

Handle both the current REST body `{ code, message }` and the legacy body that also includes `httpStatusCode`. Look for HTTP 504 with current `DatabaseTimeout` errors and HTTP 544 with legacy `database_timeout` errors.

### Storage request and cache logs

In Logs Explorer, filter `storage_logs` by `statusCode` after unnesting `metadata` and its `res` array. For cache metrics, use `edge_logs` and read `cf_cache_status` from the nested response headers, counting `HIT`, `STALE`, `REVALIDATED`, and `UPDATING` as hits.

## Analytics buckets and Iceberg catalogs

### Analytics bucket client

Use the public-alpha `storage.analytics` namespace to manage Iceberg-backed buckets. Its `listBuckets()` only returns Analytics buckets, and a bucket must be empty before deletion.

```ts
await supabase.storage.analytics.createBucket('warehouse')
const { data } = await supabase.storage.analytics.listBuckets({
  limit: 10, offset: 0, sortColumn: 'created_at', sortOrder: 'desc',
})
```

### Iceberg catalog credentials

Use the Analytics bucket name as the Iceberg REST catalog's warehouse and the project service key as its bearer token. Supply generated Storage S3 credentials separately for reading and writing the bucket's data.

```python
from pyiceberg.catalog import load_catalog

storage = "https://<project-ref>.supabase.co/storage/v1"
catalog = load_catalog(
    "warehouse",
    type="rest",
    uri=f"{storage}/iceberg",
    warehouse="<bucket-name>",
    token="<service-key>",
    **{
        "py-io-impl": "pyiceberg.io.pyarrow.PyArrowFileIO",
        "s3.endpoint": f"{storage}/s3",
        "s3.access-key-id": "<s3-access-key>",
        "s3.secret-access-key": "<s3-secret-key>",
        "s3.region": "<project-region>",
        "s3.force-virtual-addressing": False,
    },
)
```

### Query Analytics buckets from Postgres

Populate Analytics buckets with your own ingestion pipeline following the removal of managed replication into them. Open the namespace's **Query with Postgres** action on the Analytics bucket page and choose the schema where the Iceberg foreign tables should be created.

### Analytics bucket limits

The alpha defaults are two Analytics buckets per project, ten namespaces per bucket, and ten tables per namespace.

### Iceberg REST catalog client

Use `iceberg-js` to work with Apache Iceberg REST catalogs from JavaScript.

## Vector buckets and similarity queries

### Vector bucket client

Use the public-alpha `storage.vectors` namespace for bucket management and `.from(bucket).index(name)` to scope vector operations. `putVectors()` inserts or updates by key, and `queryVectors()` can filter metadata and return distances.

```ts
await supabase.storage.vectors.createBucket('embeddings')
const bucket = supabase.storage.vectors.from('embeddings')
await bucket.createIndex({
  indexName: 'documents',
  dataType: 'float32',
  dimension: 1536,
  distanceMetric: 'cosine',
  metadataConfiguration: { nonFilterableMetadataKeys: ['raw_text'] },
})
const index = bucket.index('documents')
const embedding = { float32: Array(1536).fill(0.1) }
await index.putVectors({
  vectors: [{ key: 'doc-1', data: embedding, metadata: { category: 'guide' } }],
})
const { data } = await index.queryVectors({
  queryVector: embedding, topK: 5, filter: { category: 'guide' },
  returnDistance: true, returnMetadata: true,
})
```

### Vector index limits and changes

The alpha defaults are ten Vector buckets per project, ten indexes per bucket, and up to 4,096 dimensions. Create a replacement index to change the dimension, distance metric, or data type. Batch vector writes in groups of 500.

### Vector metadata comparisons

In `queryVectors()`, combine equality checks and operator objects in the same `filter`, for example `filter: { category: 'books', price: { $lte: 50 } }`.

### Vector listing pagination

Call `index.listVectors({ maxResults: 100, nextToken, returnData: false, returnMetadata: true })` with `nextToken` initially undefined. Read each page from `data.vectors` and pass `data.nextToken` back until it is absent.

### Vector similarity search from Postgres

Query a Vector bucket through the S3 Vector foreign data wrapper with `data <==> query_embedding::embd` in the `WHERE` clause. Read and sort the returned distances with `embd_distance(data)`, as in this query against a three-dimensional index.

```sql
select key, embd_distance(data) as distance
from s3_vectors.documents
where data <==> '[0.1, 0.2, 0.3]'::embd
order by distance
limit 5;
```

### Vector query result count (supabase-js)

Starting in v2.116.0, Storage vector queries support `topK` values up to 10,000.

## Embedding generation, queues, and inference

### Queue-backed embedding updates

Use row-level `AFTER INSERT` and `AFTER UPDATE OF` triggers to send jobs to `pgmq`, then use `pg_cron` and `pg_net` to send batches to an `embed` Edge Function. The guide's `util.queue_embeddings(content_function, embedding_column)` trigger expects a primary key named `id` and a SQL function that takes the row and returns text. List every input column in `UPDATE OF` so the worker's write to the embedding column leaves the queue alone.

Store the project API URL as `project_url` in Vault. The local worker URL starts with `http://api.supabase.internal:8000`, which is reachable from Postgres inside the local stack. A cron invocation needs its own worker credential because a scheduled SQL session has no incoming PostgREST authorization header to forward.

### Clearing embeddings when source text changes

The enqueue trigger leaves the previous embedding searchable until regeneration finishes. To clear it as part of the edit, use a row-level `BEFORE UPDATE OF` trigger on the same input columns and set the nullable embedding column to `NULL`. The guide's generic `util.clear_column('embedding')` trigger uses `hstore` for the assignment.

### Embedding retries and diagnostics

Set `pgmq.read`'s visibility timeout in seconds and delete each message only after writing its embedding. Failed messages become visible for the next scheduled read after that timeout. The worker can return HTTP `200` with failed jobs, so inspect `x-failed-jobs` and the response body in `net._http_response`. Use `x-deno-execution-id` to find the corresponding function logs.

### Built-in text embeddings in Edge Functions

The Edge Runtime generates 384-dimensional text embeddings without an external API key. Set `EMBEDDING_MODEL_ID` to the runtime's supported built-in text embedding model ID for this example and reuse the session across requests.

```ts
const session = new Supabase.ai.Session(Deno.env.get('EMBEDDING_MODEL_ID')!)

Deno.serve(async (request) => {
  const { input } = await request.json()
  const embedding = await session.run(input, { mean_pool: true, normalize: true })
  return Response.json({ embedding })
})
```

### Self-managed model inference

Set `AI_INFERENCE_API_HOST` to use a self-managed inference server through `Supabase.ai.Session`. For a local Ollama server use `http://host.docker.internal:11434` in the function's environment. For Llamafile, pass `{ mode: 'openaicompatible' }` to `run()` and use the model served by the running instance.

```ts
const session = new Supabase.ai.Session('mistral')
Deno.serve(async () => Response.json(await session.run('Hello', { stream: false })))
```

## Python collections, permissions, and vector-store RPCs

### Python vector collections

`vecs` connects over a PostgreSQL connection URI and creates collection tables in the `vecs` schema. Its record format is `(id, vector, metadata)`. For a schema managed by application migrations, register the `pgvector` type with the Python driver or ORM and define the vector columns in those migrations.

```python
import os
import vecs

client = vecs.create_client(os.environ['DATABASE_URL'])
docs = client.get_or_create_collection(name='docs', dimension=3)
docs.upsert([('doc-1', [0.1, 0.2, 0.3], {'year': 2012})])
docs.create_index()
ids = docs.query([0.4, 0.5, 0.6], limit=5, filters={'year': {'$eq': 2012}})
```

### Vector collections in secondary projects

Collections can live in separate projects and be queried through each project's PostgreSQL connection URI. To serve them through the primary project's Data API, map the API database role to a remote user with `postgres_fdw` and expose a foreign table backed by the secondary project's collection view.

### Vector search with external document permissions

Keep searchable sections and embeddings in the local database and check ownership through a `postgres_fdw` foreign table in the sections' `SELECT` RLS policy. Match the owner against `auth.uid()` for authenticated Data API requests. For direct SQL connections, use a role subject to the policy and set the verified user's ID for each request in a session setting such as `app.current_user_id`.

### Vector-store RPC metadata filters

For `SupabaseVectorStore`, the search RPC accepts `query_embedding`, `match_count`, and `filter` and returns `id`, `content`, `metadata`, and `similarity`. An object filter goes to the RPC's `filter jsonb` parameter for containment matching (`metadata @> filter`). A callback instead adds filters to the RPC query builder, using `->` and a cast for numeric comparisons and `->>` for text.

```ts
const matches = await store.similaritySearch(query, 5, (rpc) =>
  rpc.filter('metadata->year::int', 'gte', 2020).filter('metadata->>type', 'eq', 'guide'),
)
```
