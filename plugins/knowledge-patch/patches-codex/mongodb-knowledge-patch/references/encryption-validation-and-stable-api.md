# Encryption, validation, and Stable API

## Encrypted string query preview

From batch `8.2`: Queryable Encryption can run prefix, suffix, and substring queries on encrypted string fields in preview. Use them only outside production and plan to drop the affected collections before adopting the generally available feature. For `mongosh`, install the Automatic Encryption Shared Library version 8.2 or later separately and pass its path with `--cryptSharedLibPath`.

## Encrypted string queries are generally available

From batch `2026-09-mongodb-release-notes`: Queryable Encryption prefix, suffix, and substring queries are generally available in 9.0. Using them in `mongosh` requires Automatic Encryption Shared Library 9.0 or later.

## Encrypted collections in `$lookup`

From batch `8.2`: the 8.1 changes allow a `$lookup` stage to reference multiple encrypted collections.

## Automatic encryption query analysis

From batch `2026-09-mongodb-release-notes`: `mongocryptd` is deprecated in 9.0. Use the Automatic Encryption Shared Library for automatic encryption query analysis.

## X.509 authorization backend

From batch `2026-09-mongodb-release-notes`: set `useInternalAuthzForX509` to `true` to use internal authorization for `MONGODB-X509` clients even when LDAP authorization is configured. Pass the optional `authenticatedMechanism` string to `usersInfo` to select an authorization backend for a lookup.

## BSON validation on ingestion

From batch `2026-09-mongodb-release-notes`: the server now validates all incoming BSON objects by default and rejects invalid data. The `net.wireObjectCheck` setting and its corresponding CLI flags are deprecated.

## Collection-wide schema constraints

From batch `2026-09-mongodb-release-notes`: set `validationLevel: "constraint"` to apply the validator to all inserts and updates and guarantee that every document in the collection satisfies it.

```javascript
db.createCollection("orders", {
  validator: { total: { $gte: 0 } },
  validationLevel: "constraint"
})
```

## Reject and log document validation failures

From batch `8.2`: use `validationAction: "errorAndLog"`, introduced in 8.1, to reject invalid writes and record the errors in the `mongod` log.

```javascript
db.runCommand({ collMod: "orders", validationAction: "errorAndLog" })
```

## Validation diagnostics

From batch `8.2`: `validate` and `db.collection.validate()` report `repairMode`, which identifies the types of inconsistencies validation attempted to repair. The 8.1 changes also add index specifications to `validate.indexDetails`.

## Geospatial key extraction errors

From batch `2026-09-mongodb-release-notes`: key extraction failures on `2dsphere` indexes report `GeoKeyExtractionFailed` (510) or `GeoKeyExtractionFailedTimeseries` (511). Failed inserts and index builds expose `failingPath`, `underlyingCode`, `underlyingReason`, and `failingElement` in `writeErrors[].errInfo`, with error reasons bounded to 256 characters.

## Geospatial validation diagnostics

From batch `2026-09-mongodb-release-notes`: `validate.errors` groups identical geospatial key extraction failures on the same index and path into one message. Find full per-document details in the `mongod` log when log redaction is disabled.

## `renameCollection` in Stable API V1

From batch `8.2`: starting in 8.1, Stable API V1 covers the `renameCollection` command and `db.collection.renameCollection()`.
