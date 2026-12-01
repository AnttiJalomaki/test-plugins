# Vectors, geometry, and classifiers

Each batch attribution scopes the guidance that follows it; related changes are grouped by topic.

## AI functions, providers, and quotas

### AI function grants

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

Calling an AI function requires its function privilege and `NAMED COLLECTION` access to the selected credentials. Grant `AI FUNCTIONS` on `*.*` for the full group or grant individual functions.

```sql
GRANT aiGenerate, aiClassify ON *.* TO analyst;
```

### AI function profiling

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

`ProfileEvents` records AI request time, retry backoff time, and prompt-cache token counts. Cached prompt tokens can now count toward input-token usage and per-query quotas.

### AI request limits, quotas, and retries

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

**Experimental:** Experimental AI functions now require HTTPS for remote endpoints by default and cap outbound calls per query at `ai_function_max_api_calls_per_query = 1000`. `ai_function_allow_insecure_endpoint` allows remote HTTP when explicitly enabled.

*Batch: `2026-08-clickhouse-clickhouse-release-notes-4`.*

**Experimental:** `ai_function_max_input_tokens_per_query` and `ai_function_max_output_tokens_per_query` are best-effort limits. The API-call cap is exact, and each server or fragment of a distributed query enforces its own limits across its blocks and threads.

*Batch: `2026-09-clickhouse-clickhouse-release-notes-1`.*

The AI functions and `ai_function_*` settings now use the beta feature tier, and `allow_experimental_ai_functions` is obsolete. The default `ai_function_max_retries = 1` allows one retry after a transient provider error.

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

`ai_function_max_input_tokens_per_query`, `ai_function_max_output_tokens_per_query`, and `ai_function_max_api_calls_per_query` now default to `0` for unlimited usage. To retain the previous caps, set them to `1000000`, `500000`, and `1000`, respectively, or use `compatibility = '26.9'`.

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

`ai_function_max_thread_pool_size` sizes a server-wide pool for provider requests, with `ai_function_max_concurrent_requests_per_thread` defaulting to eight in-flight requests per query thread and `ai_function_max_retries` defaulting to three retries. `compatibility = '26.10'` retains both new defaults.

### Disabling AI functions

*Batch: `2026-11-clickhouse-clickhouse-release-notes-2`.*

Set `allow_ai_functions = 0` to disable AI functions in 26.10.8.34 stable.

### embedding API calls from SQL

*Batch: `26.3-26.6`; 26.6.*

Experimental `aiEmbed` gets embeddings from the endpoint and model configured in a named collection. Set the model to one served by the configured embeddings endpoint.

```sql
CREATE NAMED COLLECTION embedding_api AS
    provider = 'openai', endpoint = 'http://localhost:11434/v1/embeddings',
    model = '<embedding model>', api_key = 'ollama';
SET allow_experimental_ai_functions = 1;
SET ai_function_credentials = 'embedding_api';
SELECT aiEmbed('Hello world');
```

### Experimental AI response validation

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

`aiGenerate`, `aiClassify`, `aiExtract`, and `aiTranslate` treat truncated or incomplete provider responses as errors. `ai_function_throw_on_error` controls their error handling.

### Single-field aiExtract results

*Batch: `2026-11-clickhouse-clickhouse-release-notes-9`.*

An `aiExtract` schema whose only field is `result` returns the JSON object. A null result is represented as `{"result":null}`.

## Dictionary classifiers

### Naive Bayes dictionary models

*Batch: `26.7`.*

Rebuild XML-configured models for `naiveBayesClassifier` as dictionaries with the `NAIVE_BAYES` layout sourced from a table of pre-aggregated per-class n-gram counts. Use `naiveBayesNgrams` to tokenize labeled training text, and `naiveBayesClassifierWithProb` or `naiveBayesClassifierWithAllProbs` to return the winning class or every class with probabilities.

## Geometry, coordinate systems, and geospatial formats

### Empty WKT points

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

`readWKT` and `readWKTPoint` reject `POINT EMPTY` and dimension-tagged forms such as `POINT M EMPTY` with `CANNOT_PARSE_TEXT`.

### GeoJSON feature collections

*Batch: `26.3-26.6`; 26.6.*

`SELECT id, properties.name, geometry FROM file('places.geojson', GeoJSON)` reads one row per feature. Native geometry support covers Point, LineString, MultiLineString, Polygon, and MultiPolygon.

### GeoJSON geometry validation and ID inference

*Batch: `26.7`.*

GeoJSON reads and writes now reject invalid geometries, such as unclosed polygon rings, by default under `format_geojson_validate_geometry`. Input schema inference gives `id` the type `Nullable(String)`, so missing and null IDs become `NULL` and empty strings stay distinct.

### GeoJSON output

*Batch: `26.7`.*

`FORMAT GeoJSON` emits a `FeatureCollection` with one feature per row, using the single geo-typed column for `geometry` and a column named `id` for the feature ID. A `Ring` is written as a single-ring `Polygon`, and the remaining non-ID columns become `properties`, with a lone `JSON`, `Map`, or named `Tuple` column called `properties` written directly as the object.

```sql
SELECT 1 AS id, (13.37, 52.52)::Point AS geometry, 'Berlin' AS city FORMAT GeoJSON;
```

### Geometry casts

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

`CAST` and `ALTER TABLE ... MODIFY COLUMN` can promote `Point`, `LineString`, and `Polygon` to single-element `MultiPoint`, `MultiLineString`, and `MultiPolygon` respectively, including within composite types.

### Geometry intersections across types

*Batch: `26.7`.*

`geometryIntersectCartesian` and `geometryIntersectSpherical` accept any native geometry type, including `Geometry`, and can test two different types against each other.

### Geometry parts written before 26.8

*Batch: `2026-11-clickhouse-clickhouse-release-notes-1`.*

The 26.10.4.207 patch can read, merge, and mutate parts containing `Geometry` written by versions 25.11 through 26.7, including `Geometry` in arrays, typed JSON paths, and `Nested` columns.

### GeoParquet coordinate reference system

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

GeoParquet output omits `crs`, which selects the GeoParquet default `OGC:CRS84` with longitude first and latitude second.

### Geospatial length units

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

For `LineString`, `MultiLineString`, `Ring`, and `Geometry`, use `lengthCartesian` (alias `ST_Length`) for planar length, `lengthSpherical` for radians on a sphere, or `lengthSpheroid` for meters on WGS84.

### MultiPoint geometry

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

`MultiPoint` stores an `Array(Point)` and is a member of `Geometry`. For example, `SELECT [(0.0, 0.0), (1.0, 1.0)]::MultiPoint` constructs two points as one geometry.

### Native GeoParquet geometry

*Batch: `2026-11-clickhouse-clickhouse-release-notes-6`.*

The `Parquet` and `Arrow` readers support GeoParquet 1.1 native GeoArrow encodings for points, linestrings, polygons, and their multi-geometry equivalents.

### Parquet geospatial logical types

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Parquet `GEOMETRY` and `GEOGRAPHY` columns are read as geo types, with `GeospatialStatistics` used for spatial pruning. Use `output_format_parquet_geometry_logical_type` to write geo columns using the `GEOMETRY` logical type and its statistics.

### Perimeter functions on lines

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

`perimeterCartesian` and `perimeterSpherical` accept `LineString` and `MultiLineString` and return their length.

### UTM and MGRS coordinate conversions

*Batch: `26.7`.*

Use `geoToUTM` and `UTMToGeo` to convert between WGS84 and UTM, or `geoToMGRS` and `MGRSToGeo` to convert between WGS84 and MGRS.

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

`UTMToGeo` accepts the latitude band letter from `geoToUTM` as its fourth argument. The integer hemisphere flag is still accepted.

### vector tile encoding

*Batch: `26.3-26.6`; 26.6.*

`MVTEncodeGeom(geometry, zoom, x, y)` projects longitude and latitude into tile coordinates. `MVTEncode` aggregates projected points, lines, or polygons into a binary tile, and `MVTBoundingBox(zoom, x, y)` returns geographic bounds for filtering.

```sql
SELECT MVTEncode(MVTEncodeGeom((13.37, 52.52)::Point, 10, 550, 335));
SELECT MVTBoundingBox(10, 550, 335);
```

### WKT coordinate precision

*Batch: `2026-11-clickhouse-clickhouse-release-notes-7`.*

`wkt` writes each coordinate with the shortest representation that round-trips to the same `Float64`.

### WKT geometry in columnar files

*Batch: `2026-08-clickhouse-clickhouse-release-notes-3`.*

GeoParquet, Arrow, and ArrowStream accept lowercase geometry keywords such as `point(1 2)` in WKT columns. Empty line and polygon geometries can use forms such as `LINESTRING EMPTY`, `LINESTRING()`, and `POLYGON(())`.

## Vector representations, search, and quantization

### Array vector normalization

*Batch: `2026-08-clickhouse-clickhouse-release-notes-2`.*

`L1Normalize`, `L2Normalize`, `LinfNormalize`, and `LpNormalize` accept arrays as well as tuples. For example, `SELECT L1Normalize([1.0, -3.0])` returns `[0.25, -0.75]`.

### HNSW index configuration limits

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

`vector_similarity` limits `hnsw_max_connections_per_layer` to 512 and `hnsw_candidate_list_size_for_construction` to 3200. Drop indexes above either limit and recreate them with supported values before upgrading so existing tables load.

### QBit element access

*Batch: `2026-08-clickhouse-clickhouse-release-notes-1`.*

Use `qbit[n]` to read a full-precision element or `arraySlice(qbit, offset, length)` to select dimensions. Transposed distance functions also accept a full-length reference vector for prefix search and ignore trailing elements beyond the selected dimensions.

### QBit inner product

*Batch: `26.7`.*

`dotProductTransposed`, also available as `scalarProductTransposed`, computes an approximate inner product between a `QBit` column and a reference vector.

### QBit Int8 and quantized distance

*Batch: `26.7`.*

`QBit` now supports `Int8` elements with `L2DistanceTransposed` and `cosineDistanceTransposed`. For codes produced by `quantizeBFloat16ToInt8`, use `cosineDistanceTransposedQuantized`, `L2DistanceTransposedQuantized`, or `dotProductTransposedQuantized` to dequantize stored codes on the fly, comparing them with a floating-point reference at `Float32` precision or dequantizing an `Array(Int8)` reference as well.

### QBit stride and prefix search

*Batch: `26.7`.*

`QBit(T, dimension, stride)` stores groups of dimensions separately. Pass `used_dims` as the fourth argument to a transposed distance function to compare only the leading dimensions.

### Randomized Hadamard transform

*Batch: `26.7`.*

`randomHadamardTransform(vector[, seed[, output_dims]])` deterministically rotates a float vector before quantization. Set `output_dims` to a smaller dimension count to use the transform as a random projection.

### Recomputing numeric indexed vector states

*Batch: `2026-09-clickhouse-clickhouse-release-notes-5`.*

Recompute stored `groupNumericIndexedVectorState` values after upgrading to correct overcounting of repeated indexes. `numericIndexedVectorPointwiseMultiply` and `numericIndexedVectorPointwiseDivide` retain indexes whose result is zero, and division yields zero for an index missing from the divisor.

### scalar embedding quantization

*Batch: `26.3-26.6`; 26.6.*

`quantizeBFloat16ToInt8` encodes a component in eight bits. Decode it with `dequantizeInt8ToBFloat16`, as in `SELECT dequantizeInt8ToBFloat16(quantizeBFloat16ToInt8(1.5::BFloat16))`.

### Table-scoped vector index cache clearing

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

Append `FOR TABLE` to clear one table's vector similarity index cache, for example `SYSTEM DROP VECTOR SIMILARITY INDEX CACHE ON CLUSTER analytics FOR TABLE db.items`.

### Vector indexes on specialized MergeTree engines

*Batch: `2026-11-clickhouse-clickhouse-release-notes-4`.*

New `vector_similarity` indexes are allowed by default only on `MergeTree` and `ReplicatedMergeTree`. Existing indexes still load. To opt in on other variants, set `allow_vector_similarity_index_in_specialized_merge_tree = 1` or pin `compatibility` through 26.10 in the default profile.

### Vector search after deletes

*Batch: `2026-10-clickhouse-clickhouse-release-notes-1`.*

A vector index is skipped for a part that still holds deleted rows after a lightweight `DELETE` or when a delete mutation is applied on the fly. This prevents those rows from consuming nearest-neighbor result slots.
