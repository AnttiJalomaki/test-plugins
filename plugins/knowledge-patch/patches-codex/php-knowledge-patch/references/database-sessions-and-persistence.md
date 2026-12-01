# Database, Sessions, and Persistence

## PDO connections, SQL parsing, and fetch modes

### PDO URI DSNs (8.5-migration)

The `uri:` DSN scheme is deprecated. Pass the driver's DSN directly to the PDO constructor.

### Boolean PDO driver attributes (8.4-migration)

PDO attribute getters and setters now use booleans for `Pdo\Dblib::ATTR_STRINGIFY_UNIQUEIDENTIFIER` and `Pdo\Dblib::ATTR_DATETIME_CONVERT`, for `PDO::ATTR_AUTOCOMMIT` on Firebird and MySQL, and for `PDO::ATTR_EMULATE_PREPARES` and `PDO::MYSQL_ATTR_DIRECT_QUERY` on MySQL.

### Driver-specific PDO SQL parsing (8.4.0)

PDO's fallback parser recognizes doubled delimiters in single- and double-quoted literals, `--` comments, and non-nested block comments, while MySQL also recognizes backslash escapes in quoted strings, doubled backticks in identifiers, and `#` comments and requires whitespace after `--`. PostgreSQL recognizes `E'…'` literals and accepts `??` as an escape for the `?` operator, and SQLite recognizes doubled backticks and square-bracketed identifiers.

### PDO fetch constructor arguments (8.5-migration)

`PDO::FETCH_CLASS` interprets string keys in the constructor arguments array as parameter names and requires explicit references for by-reference parameters. For a constructor with an `&$count` parameter, pass `['count' => &$count]` as the third argument to `setFetchMode(PDO::FETCH_CLASS, ...)`.

### PDO fetch modes (8.5-migration)

Calling `setFetchMode()` from inside `fetch()`, `fetchObject()`, or `fetchAll()` now throws `Error`. `FETCH_PROPS_LATE` with a mode other than `FETCH_CLASS`, and `FETCH_INTO` with `fetchAll()`, now throw `ValueError`. Use the named PDO fetch constants because several flag values changed.

### PDO Firebird build requirements (8.4-migration)

Building PDO_FIREBIRD now requires a C++ compiler and fbclient 3.0 or newer.

### PDO ODBC server information

PHP 8.1 implements `PDO::ATTR_SERVER_VERSION` and `PDO::ATTR_SERVER_INFO` for `PDO::getAttribute()` on ODBC connections.

## MySQL and MySQLi

### MySQL wait-timeout error code (8.4-migration)

With MySQL Server 8.0.24 or newer, mysqlnd now reports a server wait timeout as error `4031`, previously reported as `2006`.

### MySQLi result buffering mode (8.4-migration)

Omit the `mode` argument to `mysqli_store_result()`. Passing it explicitly is deprecated, along with `MYSQLI_STORE_RESULT_COPY_DATA`.

### MySQLi statement initialization (2026-11-php-release-notes)

`mysqli_stmt_init()`, `mysqli::stmt_init()`, and constructing `mysqli_stmt` without a query are deprecated. Prepare the query directly with `$mysqli->prepare($sql)`.

### MySQLi charset metadata (2026-11-php-release-notes)

`mysqli_get_charset()` and `mysqli::get_charset()` are deprecated.

### Directory-scoped MySQL file loading

PHP 8.1 lets MySQLi restrict `LOAD DATA LOCAL INFILE` to a directory. Leave `MYSQLI_OPT_LOCAL_INFILE` disabled and set `mysqli_options($mysqli, MYSQLI_OPT_LOAD_DATA_LOCAL_DIR, '/srv/imports')` before connecting.

## PostgreSQL connections and results

### PDO PostgreSQL credentials (8.4-migration)

Credentials supplied in a PostgreSQL DSN now take precedence over the corresponding `PDO` constructor arguments.

### PDO PostgreSQL dollar quoting (8.4-migration)

Write a single `?` for a literal question mark inside a dollar-quoted SQL string. PDO_PGSQL recognizes dollar quotes, and the old `??` escape inside them is deprecated.

### PostgreSQL field lookups (8.4-migration)

The two-argument forms of `pg_fetch_result()`, `pg_field_prtlen()`, and `pg_field_is_null()` are deprecated. Pass `null` in the row position to preserve implicit row selection, as in `pg_fetch_result($result, null, 'id')`.

### PostgreSQL conversion errors

In PHP 8.3, type errors reported by `pg_convert()` and `pg_insert()` as warnings can now throw `ValueError` or `TypeError`. Update warning-only error handling around these calls.

### Lazy PostgreSQL PDO fetching

PHP 8.5 lets `Pdo\Pgsql` fetch rows without buffering the whole result set. Set `PDO::ATTR_PREFETCH` to `0` on the connection or for an individual statement.

```php
$stmt = $db->prepare('SELECT generate_series(1, 100000)', [PDO::ATTR_PREFETCH => 0]);
$stmt->execute();
while (($row = $stmt->fetch(PDO::FETCH_NUM)) !== false) {
    echo $row[0], "\n";
}
```

### PostgreSQL PDO chunked fetching (2026-11-php-release-notes)

Set `Pdo\Pgsql::ATTR_CHUNK_SIZE` to the number of rows to fetch per chunk.

### PostgreSQL persistent connection cleanup (2026-11-php-release-notes)

PDO_PGSQL clears session-local state as part of disconnect-equivalent cleanup. The persistent connection cleanup also fixes the loss of PgBouncer prepared statements caused by `DISCARD ALL`.

### PostgreSQL large object offsets (2026-11-php-release-notes)

`pg_lo_truncate()` and `pg_lo_tell()` support 64-bit lengths and offsets when the server supports them.

### PostgreSQL protocol traces

PHP 8.3 accepts `PGSQL_TRACE_SUPPRESS_TIMESTAMPS` and `PGSQL_TRACE_REGRESS_MODE` as trace flags. For a trace without timestamps, call `pg_trace('/tmp/pg.trace', 'w', $connection, PGSQL_TRACE_SUPPRESS_TIMESTAMPS)`.

## SQLite connections and statements

### SQLite PDO quoting (8.5-migration)

With PDO_SQLITE, `PDO::quote()` now raises an exception or warning for a string containing a NUL byte, according to the connection's error mode.

### SQLite transaction modes (8.5.0)

Set `Pdo\Sqlite::ATTR_TRANSACTION_MODE` to choose how `beginTransaction()` starts a transaction. The modes are `TRANSACTION_MODE_DEFERRED`, `TRANSACTION_MODE_IMMEDIATE`, and `TRANSACTION_MODE_EXCLUSIVE`.

```php
$db = new Pdo\Sqlite('sqlite::memory:');
$db->setAttribute(Pdo\Sqlite::ATTR_TRANSACTION_MODE, Pdo\Sqlite::TRANSACTION_MODE_IMMEDIATE);
$db->beginTransaction();
```

### SQLite PDO statement diagnostics

PHP 8.5 adds `Pdo\Sqlite::ATTR_BUSY_STATEMENT` for checking whether a statement is still executing and `Pdo\Sqlite::ATTR_EXPLAIN_STATEMENT` for choosing an explain mode. For a query plan, call `$stmt->setAttribute(Pdo\Sqlite::ATTR_EXPLAIN_STATEMENT, Pdo\Sqlite::EXPLAIN_MODE_EXPLAIN_QUERY_PLAN)` before executing the statement.

### SQLite3 defensive mode at runtime

PHP 8.2 makes `sqlite3.defensive` a `PHP_INI_USER` directive. A script can set it with `ini_set()` before opening its SQLite3 connection.

### SQLite statement authorization

PHP 8.0 adds `SQLite3::setAuthorizer()` for accepting or denying SQL operations on a connection.

```php
$db = new SQLite3(':memory:');
$db->setAuthorizer(static fn (int $action): int =>
    $action === SQLite3::DELETE ? SQLite3::DENY : SQLite3::OK);
```

### SQLite3 text with NUL bytes (2026-11-php-release-notes)

SQLite3 TEXT results preserve embedded NUL bytes. Code reading a string can see bytes after the NUL.

## Session configuration and handlers

### Session ID configuration (8.4-migration)

Changing `session.sid_length` or `session.sid_bits_per_character` is deprecated. Prepare session storage for 32-character hexadecimal IDs and remove overrides of these settings.

### Session URL propagation (8.4-migration)

Changing `session.use_only_cookies`, `session.use_trans_sid`, `session.trans_sid_tags`, `session.trans_sid_hosts`, or `session.referer_check` is deprecated. The `SID` constant is also deprecated.

### Session save handler callbacks (8.4-migration)

Calling `session_set_save_handler()` with more than two arguments is deprecated. Migrate individual callbacks to the two-argument handler form.

### Session startup options (8.5-migration)

`session_start()` now throws `ValueError` when its options array is not a map and `TypeError` when `read_and_close` has a value incompatible with `int`.

### Session defaults (2026-11-php-release-notes)

PHP now enables session strict mode and the HttpOnly cookie flag by default and sets SameSite to Lax. The corresponding INI defaults are `session.use_strict_mode=1`, `session.cookie_httponly=1`, and `session.cookie_samesite=Lax`.

### Session save handler validation (2026-11-php-release-notes)

`SessionHandler::validateId()` now implements validation for strict mode on the built-in handler. Custom save handler objects must provide both `create_sid()` and `validateId()` to avoid deprecation, including implementations of `SessionHandlerInterface`.

### Session cookie settings (2026-11-php-release-notes)

`session.cookie_samesite` accepts `Strict`, `Lax`, `None`, or an empty string. Invalid lifetime values and NUL bytes in `session.cookie_path`, `session.cookie_domain`, or `session.cache_limiter` are now rejected with warnings.

### Nested session file cleanup (2026-11-php-release-notes)

Session file garbage collection now descends into subdirectories when `session.save_path` uses its directory-depth prefix.
