# Queries, Macros, and Types

Batch attribution: `0.8.0`, `changelog`, and `2026-11-sqlx-release-notes`.
Individual change versions are retained below where the guidance supplies them.

## Runtime SQL strings

In 0.9, the `query*()` functions accept `impl SqlSafeStr`. Static SQL strings
still work directly. For dynamically assembled statements, wrap trusted SQL
with `AssertSqlSafe` and bind values separately.

```rust
let sql = String::from("SELECT name FROM users WHERE id = $1");
let query = sqlx::query::<sqlx::Postgres>(sqlx::AssertSqlSafe(sql)).bind(42_i64);
```

## Owned query arguments

In 0.9, remove the lifetime parameter from `Arguments`, `SqliteArguments`,
and `AnyArguments` in custom implementations and signatures. Owned SQL and
owned arguments allow a function to return a `Query<'static, DB>`.

## Raw SQL method signatures

In 0.9, `RawSql` methods take a `DB` type parameter, which the compiler can
usually infer from the executor. `fetch_optional()` returns
`sqlx::Result<Option<DB::Row>>`.

## Smart pointers and Cow decoding

SQLx 0.9 adds `Type`, `Encode`, and `Decode` implementations for `Box`, `Arc`,
`Rc`, and `Cow`, including `Arc<str>`, `Arc<[u8]>`, and the corresponding `Rc`
types. Decoding a `Cow` now always produces `Cow::Owned`, with a lifetime
independent of the row.

## Macro inference and checking

### PostgreSQL nullability

In 0.9, the PostgreSQL query macros use generic plans for nullability inference.
This can change which query fields are generated as `Option<T>`.

### MySQL text and blobs

In 0.9, text with a nonbinary collation can now infer as `String` where query
macros previously inferred `Vec<u8>`. The MySQL-backed `Any` driver also
distinguishes text from blobs in `AnyTypeInfo`.

### SQLite integers

In 0.8, SQLite integer decoding reports overflow instead of truncating values.
The query macros can also infer `i64` for columns previously inferred as `i32`.

### Query macro environment lookup

In 0.9.1, query macros look for `.env` only within the Cargo workspace. Put
the file inside the workspace or export values such as `DATABASE_URL` in the
build environment.

### CockroachDB query checking

SQLx 0.9.1 restores compile-time query checking against CockroachDB with the
PostgreSQL driver.

## FromRow field behavior

### Nullable JSON fields

Use `#[sqlx(json(nullable))]`, available in 0.8.5, to decode SQL `NULL` as
`None` and a non-NULL JSON document as the inner type of an `Option<T>` field.

```rust
#[derive(sqlx::FromRow)]
struct User {
    #[sqlx(json(nullable))]
    tags: Option<Vec<String>>,
}
```

### Conversion errors and defaults

In 0.8, failed `#[sqlx(try_from = "T")]` conversions return `Error::ColumnDecode`.
A `#[sqlx(default)]` fallback therefore applies to a missing column and leaves
conversion errors visible.

## PostgreSQL type mappings

### Arrays of user-defined types

In 0.8, `PgTypeInfo::with_name("_status")` treats the leading underscore as array
notation. For a type literally named `_status`, use
`PgTypeInfo::with_name(r#""_status""#)`. The `sqlx::Type` derive generates
`PgHasArrayType` for enums in 0.8 and does so by default for newtype structs in
0.9. Use `#[sqlx(no_pg_array)]` to keep a manual array implementation.

### Network types with ipnet

In 0.8.4, enable `ipnet` alongside `postgres` to use types from the `ipnet`
crate for PostgreSQL `INET` and `CIDR` columns.

```toml
[dependencies]
sqlx = { version = "0.8.4", features = ["runtime-tokio", "postgres", "ipnet"] }
```

### Geometry bindings

SQLx 0.8.3 adds bindings for PostgreSQL `POINT` and `LINE`. The 0.8.4 additions,
also available in 0.8.5, cover `LSEG`, `BOX`, `PATH`, `POLYGON`, and `CIRCLE`.

## Fixed-size byte arrays

Fixed-size byte arrays (`[u8; N]`) now implement `sqlx::Type` for `MySql`,
`Sqlite`, and `Any`.

## Enum representation in type derives

In 0.9.1, deriving `sqlx::Type` on an enum with `#[repr(C)]` is a compile-time
error. For an integer-backed mapping, use an explicit integer representation
such as `#[repr(i32)]`.
