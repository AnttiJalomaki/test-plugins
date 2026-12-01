# Binding and SQL

## Prepare and bind values

### Positional placeholders

D1 accepts only anonymous `?` and numbered `?NNN` placeholders. For numbered placeholders, supply values to `bind()` in parameter-number order.

```js
const stmt = env.DB
  .prepare("SELECT * FROM Customers WHERE CompanyName = ?2 AND CustomerId = ?1")
  .bind(11, "Bs Beverages");
```

### Binding conversion for booleans and blobs

D1 stores bound booleans as SQLite `INTEGER` values and reads them back as JavaScript numbers (`0` or `1`). Bind an `ArrayBuffer` or an `ArrayBuffer` view such as `Uint8Array` for a `BLOB`, which D1 reads back as a JavaScript array.

### `BigInt` parameters

The Workers binding rejects `BigInt` parameters even though D1 stores signed 64-bit SQLite integers.

### Large integer precision

D1 can return a less precise value when you retrieve a large SQLite `int64` because numeric results use JavaScript numbers.

## Read results and execute statements

### `run()` and `all()` equivalence

`run()` and `all()` are aliases. Either returns a `D1Result` with query rows in `results` and execution metadata in `meta`.

### Row data in `D1Result`

`results` is `[]` for an empty row set and `null` when row results do not apply. `meta.last_row_id` reports the last inserted row ID for tables with a rowid.

### Column names in `raw()` results

Pass `columnNames: true` to make the first inner array contain the column names, followed by the row arrays.

```js
const [columns, ...rows] = await stmt.raw({ columnNames: true });
```

### Empty results from `first(columnName)`

A call such as `stmt.first("CustomerId")` resolves to `null` when the query returns no rows. D1 checks whether the requested column exists only when there is a row to read.

### Per-statement batch results

`batch()` returns one `D1Result` per prepared statement in input order. Each result has its own `results` and `meta`, with fields such as `meta.changed_db` and `meta.size_after`. In a Python Worker, call `.to_py()` on the statement's row array to convert it to native Python values.

```python
stmt = self.env.DB.prepare("SELECT CompanyName FROM Customers WHERE CustomerId = ?")
batch = await self.env.DB.batch([stmt.bind(11), stmt.bind(4)])
rows = batch[1].results.to_py()
```

### `exec()` statement boundaries and failures

Supply newline-separated statements without parameter bindings. `exec()` returns `{ count, duration }`, with duration in milliseconds. If a statement fails, the exception includes the query and error messages, and execution stops before the remaining statements.

```js
const { count, duration } = await env.DB.exec(
  "CREATE TABLE IF NOT EXISTS items (id INTEGER PRIMARY KEY);\n" +
  "CREATE TABLE IF NOT EXISTS tags (id INTEGER PRIMARY KEY);"
);
```

## Inspect schema, search terms, and consistency

### Listing tables and views

`PRAGMA table_list` is supported in D1 and includes D1-managed tables such as `_cf_KV` alongside application tables and views.

```sql
PRAGMA table_list;
```

### Extended schema inspection

Use `PRAGMA table_xinfo("users")` to include generated columns in table metadata. Use `PRAGMA index_xinfo("users_email_idx")` to see auxiliary columns as well as key columns in an index.

### Database consistency checks

Run `PRAGMA quick_check` to check database structure and consistency. A clean check returns a single row containing `ok`.

### Foreign key inspection

Use `PRAGMA foreign_key_check("members")` to find invalid references in a table and `PRAGMA foreign_key_list("members")` to list its foreign key definitions.

### FTS5 vocabulary tables

D1 supports `fts5vocab` for inspecting the terms indexed by an FTS5 table.

```sql
CREATE VIRTUAL TABLE docs USING fts5(body);
CREATE VIRTUAL TABLE docs_vocab USING fts5vocab(docs, 'row');
SELECT term, doc, cnt FROM docs_vocab;
```

### SQLite math functions

D1 supports SQLite's built-in math functions in SQL expressions, such as `SELECT sqrt(81);`.

## Control SQL behavior

### Case-sensitive LIKE

Set `PRAGMA case_sensitive_like = ON` to make `'a' LIKE 'A'` evaluate to false. The default is `OFF`.

### CHECK constraint enforcement

Set `PRAGMA ignore_check_constraints = ON` to suspend enforcement of `CHECK` constraints. The default is `OFF`.

### Legacy table renames

Set `PRAGMA legacy_alter_table = ON` to use SQLite's legacy rename behavior, which rewrites only the initial occurrence of the table name in its `CREATE TABLE` statement and associated index and trigger definitions.

### Recursive triggers

Set `PRAGMA recursive_triggers = ON` to allow a trigger to fire recursively, including on the same row.

### Testing unordered queries

Set `PRAGMA reverse_unordered_selects = ON` to expose assumptions about result order in queries without `ORDER BY`.

### Cascading deletes with deferred foreign keys

`ON DELETE CASCADE` actions still execute when `PRAGMA defer_foreign_keys = ON`.

### `LIMIT` on `UPDATE` and `DELETE`

D1 accepts `LIMIT` on `UPDATE` and `DELETE` to cap the number of rows changed by one statement.

```sql
UPDATE jobs SET status = 'archived' WHERE status = 'done' LIMIT 100;
DELETE FROM jobs WHERE status = 'archived' LIMIT 100;
```

### `PRAGMA optimize` support and dry-run availability

(2025) D1 supports `PRAGMA optimize`. Run it after a schema change such as adding an index.

```sql
PRAGMA optimize;
```

`PRAGMA optimize(-1)`, SQLite's dry-run form, is unavailable in D1.

## Index D1 rows with AI Search

### D1 as an AI Search data source (beta) (2026-11-cloudflare-d1-release-notes)

AI Search runs a read-only SQL query against the D1 database and indexes each returned row as a document. Scheduled syncs update the index as rows are added, changed, or removed.

```sh
curl -X POST "https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/default/instances" \
  -H "Authorization: Bearer $API_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{
    "id": "help-center",
    "type": "d1",
    "source": "<D1_DATABASE_ID>",
    "token_id": "<SERVICE_TOKEN_ID>",
    "source_params": {
      "d1": {
        "query": "SELECT article_id AS id, title, content, category AS meta_category FROM articles WHERE published = 1"
      }
    }
  }'
```
