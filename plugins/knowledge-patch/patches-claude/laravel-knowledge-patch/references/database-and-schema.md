# Database, Query Builder, Schema, and Transactions

## Aurora credential rotation

Source: `laravel-12.0.0-framework-changelog-12-part-002`.

In 12.9, Laravel recognizes connection failures caused by Aurora credential rotation as lost connections. Outside a transaction, the database connection can use its reconnect-and-retry path for these failures.

## Binary comparisons in queries

Source: `laravel-13-framework-changelog-part-001`.

Laravel 13.27 adds `whereBinary()` to the query builder for binary comparisons. For example, use `DB::table('tokens')->whereBinary('code', '=', $code)->first()` when the comparison must distinguish letter case.

## Client certificates for MySQL schema dumps

Source: `2026-02`.

MySQL schema dump and load commands honor the connection's client certificate and private key. Set `PDO::MYSQL_ATTR_SSL_CERT` and `PDO::MYSQL_ATTR_SSL_KEY` in the connection's PDO options.

## Current defaults for date and year columns

Source: `2025-05`.

Migrations can use `$table->date('placed_on')->useCurrent()` and `$table->year('fiscal_year')->useCurrent()` to default to the database's current date and year, respectively.

## Database constructors and table prefixes

Source: `12.0-upgrade`.

Custom database code must pass an `Illuminate\Database\Connection` as the first constructor argument to `Illuminate\Database\Schema\Blueprint` and to grammar classes. `Grammar::setConnection()` and `Connection::withTablePrefix()` were removed. Replace calls to the deprecated `Blueprint::getPrefix()` and `Grammar::getTablePrefix()` with `$connection->getTablePrefix()`. `Grammar::setTablePrefix()` is also deprecated.

```php
use Illuminate\Database\Query\Grammars\MySqlGrammar;
use Illuminate\Support\Facades\DB;

$connection = DB::connection('mysql');
$grammar = new MySqlGrammar($connection);
```

## Database reconnection events

Source: `2025-12`.

`Illuminate\Database\Events\ConnectionEstablished` now fires on reconnection as well as on the initial connection. Listeners can use it to reapply settings that belong to each database session.

## DatePeriod query ranges

Source: `2026-02`.

Pass a PHP `DatePeriod` directly to `->whereBetween('created_at', $period)`. This also supports periods constructed with a recurrence count and no explicit end date.

## Datetime precision defaults

Source: `12.0.0`.

Schema grammars can supply their own default fractional-second precision for date and time columns. When a migration requires a specific precision across connections, pass it explicitly with a call such as `$table->dateTime('captured_at', 6)`.

## Direct database connections in migrations

Source: `2026-09-laravel-framework-release-notes`.

In 13.31, Eloquent operations within a migration keep using the direct connection when the migration runs against it.

## Dropping custom-named foreign IDs

Source: `12.0.0`.

To reverse `foreignIdFor(User::class, 'author_id')`, call `$table->dropForeignIdFor(User::class, 'author_id')` with the same custom column name.

## Failed SQL with bindings

Source: `2025-03`.

On a caught `Illuminate\Database\QueryException`, call `$exception->getRawSql()` to inspect the failed SQL with its parameter bindings substituted.

## In-place index and foreign key changes

Source: `2026-09-laravel-framework-release-notes`.

In 13.33, use `inplace()` to request the in-place DDL algorithm for MySQL-family index and foreign key operations. For example, `$table->index('status')->inplace()` requests it when adding the index.

## Instant column additions

Source: `2025-11`.

Use the `instant()` column modifier when adding a column on a MySQL server that supports instant DDL. For example, use `$table->string('label')->nullable()->instant();` inside a `Schema::table()` callback.

## Limits and offsets in chunked queries

Source: `12.0.0`.

`chunk()` now honors the query’s offset and total limit. For example, setting `offset(20)->limit(50)` skips the first 20 rows and processes at most 50 rows across all chunks.

## Limits on lazy database queries

Source: `2026-09-laravel-framework-release-notes`.

In 13.31, `lazy()` and `lazyById()` honor the query's `limit()` and `offset()`. For example, `Order::query()->limit(100)->lazyById()` yields at most 100 records.

## Literal values between columns

Source: `2025-07`.

`whereValueBetween()` checks a supplied value against each row's two bounds. For example, `DB::table('plans')->whereValueBetween(100, ['minimum', 'maximum'])->get()` finds plans whose range includes `100`.

## MariaDB vector indexes and distance queries

Source: `2026-06`.

Laravel 13.13 adds vector index support for MariaDB connections.

Source: `laravel-13-framework-changelog-part-001`.

Laravel 13.27 supports vector distance queries on MariaDB connections. Use this support when querying for the closest vectors stored in MariaDB.

## Masking SQL bindings in exceptions

Source: `laravel-13-framework-changelog-part-001`.

Laravel 13.27 supports masking bound parameter values in query exception messages. This can keep those values out of logs that record the exception message.

## Middleware for stale database reads

Source: `2026-10-laravel-framework-release-notes`.

In 13.38, apply `PreventStaleDatabaseReads` middleware where reads need protection from replica lag in a read/write database setup.

## Migration filename ordering

Source: `2026-07`.

Starting in 13.20, `php artisan make:migration` assigns distinct, ordered timestamp prefixes to migrations generated in quick succession.

## Migration names in events

Source: `2026-05`.

`MigrationStarted` and `MigrationEnded` carry the migration name, so listeners can identify which migration ran.

## Multi-schema database inspection

Source: `12.0-upgrade`.

`Schema::getTables()`, `getViews()`, and `getTypes()` now inspect all schemas by default. Pass a schema name or an array of names to filter. `Schema::getTableListing()` also returns schema-qualified names by default, and `db:show` and `db:table` now include all schemas on MySQL, MariaDB, and SQLite.

```php
use Illuminate\Support\Facades\Schema;

$tables = Schema::getTables(schema: ['main', 'blog']);
$names = Schema::getTableListing(schema: 'main', schemaQualified: false);
```

## MySQL DDL lock modes

Source: `2026-01`.

MySQL schema operations support DDL lock options for choosing how concurrent access is handled during a schema change.

## MySQL query timeout

Source: `2026-02`.

Set a per-query execution timeout on a MySQL SELECT with `DB::table('reports')->timeout($timeout)->get()`.

## MySQL schema commands with SSL disabled

Source: `laravel-12.0.0-framework-changelog-12-part-001`.

Version 12.14 adds the option to disable SSL for MySQL schema dumps and restores. With SSL disabled, 12.52 uses `--ssl-mode=DISABLED` for modern MySQL clients.

## MySQL straight joins

Source: `laravel-13-framework-changelog-part-002`.

Laravel supports MySQL's `STRAIGHT_JOIN`, which directs MySQL to read the left table before the right table.

## Native MariaDB command-line clients

Source: `12.0.0`.

MariaDB connections use `mariadb` for the database shell and `mariadb-dump` for schema dumps. Install those clients on the `PATH` wherever you run the corresponding Artisan commands.

## Native PostgreSQL pooling on Laravel Cloud

Source: `2026-09-laravel-framework-release-notes`.

Laravel 13.33 adds opt-in native PostgreSQL pooling for Laravel Cloud. In 13.34, the connection preserves existing PDO options when enabling emulated prepares for the pool.

## Native SQLite JSON column types

Source: `2025-03`.

The SQLite schema builder supports native `JSON` and `JSONB` column declarations through its `json()` and `jsonb()` helpers.

## Non-empty upsert keys

Source: `13.0-upgrade`.

Pass a non-empty `uniqueBy` to `upsert()`, as in `DB::table('users')->upsert($rows, ['email'], ['name'])`, to avoid an `InvalidArgumentException`. MySQL and MariaDB detect conflicts using the table's primary and unique indexes.

## Online index creation

Source: `2025-08`.

Use `$table->index('email')->online();` for concurrent index creation on PostgreSQL or online index creation on SQL Server. On PostgreSQL, set `public $withinTransaction = false;` on the migration because `CREATE INDEX CONCURRENTLY` must run outside a transaction.

## Ordered or limited joined deletes

Source: `13.0-upgrade`.

The MySQL grammar includes `ORDER BY` and `LIMIT` when compiling joined deletes. Engines that reject these clauses on joined deletes can now throw a `QueryException`.

## Ordering by a supplied value list

Source: `2026-03-laravel-12`.

Use the query builder's `inOrderOf()` to sort by the order of values in a list. For example, `DB::table('tickets')->inOrderOf('status', ['urgent', 'open', 'closed'])->get()` puts urgent tickets before open and closed tickets.

Source: `laravel-13-framework-changelog-part-001`.

Starting in 13.26, `inOrderOf()` accepts enum cases in its value list. For example, use `Ticket::query()->inOrderOf('status', [TicketStatus::Urgent, TicketStatus::Open])->get()` with a backed status enum.

## Positioning polymorphic columns

Source: `2025-08`.

On MySQL or MariaDB, pass `after` to `morphs()` or `nullableMorphs()` to place the pair of polymorphic columns after an existing column. For example, `$table->nullableMorphs('subject', after: 'id');` places `subject_type` and `subject_id` after `id`.

## PostgreSQL `tsvector` columns

Source: `2026-03-laravel-12`.

Declare a PostgreSQL full-text vector column in a migration with `$table->tsvector('search_vector')`.

## PostgreSQL column conversions

Source: `2026-07`.

In 13.23, a PostgreSQL `change()` migration accepts `using()` for the SQL expression that converts existing values. For example, `$table->integer('score')->using('score::integer')->change()` converts a text column containing integer strings.

## PostgreSQL connection keepalives

Source: `laravel-13-framework-changelog-part-001`.

Starting in 13.27, PostgreSQL connection DSNs support keepalive options for tuning how idle connections detect a broken peer.

## PostgreSQL connection server options

Source: `2026-09-laravel-framework-release-notes`.

PostgreSQL connection configuration accepts server options in 13.33, so startup settings can be supplied when opening the connection.

## PostgreSQL extension tables during database wipes

Source: `2026-11-laravel-framework-release-notes`.

In 12.73 and 13.43, PostgreSQL's drop-all-tables operation preserves tables owned by extensions when commands such as `php artisan db:wipe` clear the schema.

## PostgreSQL full-text queries with tsquery syntax

Source: `2025-11`.

Pass `['mode' => 'none']` to use PostgreSQL's `to_tsquery` through the query builder. For example, `->whereFullText('body', 'laravel & queues', ['mode' => 'none'])` accepts PostgreSQL's full-text operators.

## PostgreSQL full-text search vectors

Source: `2026-02`.

Pass `['vector' => true]` when the search column already contains a `tsvector`. For example, `->whereFullText('search_vector', 'laravel', ['vector' => true])` searches the precomputed vector.

## PostgreSQL spatial index operator classes

Source: `2025-07`.

Set a GiST operator class on a PostgreSQL spatial index with `$table->spatialIndex('location')->operatorClass('gist_geometry_ops_nd')` to support n-dimensional PostGIS geometry operators.

## PostgreSQL transaction poolers

Source: `2026-06`.

Laravel 13.17 supports PostgreSQL connections through transaction-mode poolers.

## PostgreSQL unique indexes that treat nulls as equal

Source: `2025-03`.

Use `$table->unique('external_id')->nullsNotDistinct()` on PostgreSQL to make null values participate in uniqueness checks as equal values.

## PostgreSQL virtual generated columns

Source: `2025-10`.

Laravel's schema builder supports `virtualAs()` on PostgreSQL 18 and later. PostgreSQL computes the generated value when the column is read.

```php
Schema::table('order_items', function (\Illuminate\Database\Schema\Blueprint $table) {
    $table->integer('line_total_cents')->virtualAs('quantity * unit_price_cents');
});
```

## Prohibiting database seeding

Source: `2025-04`.

In a service provider’s `boot()` method, call `\Illuminate\Database\Console\Seeds\SeedCommand::prohibit($this->app->isProduction())` to prevent `db:seed` from running in production.

## Prohibiting schema dumps

Source: `2025-11`.

Call `\Illuminate\Database\Console\DumpCommand::prohibit($this->app->isProduction())` in a service provider's `boot()` method to block `schema:dump` in production.

## Query builder PDO fetch modes

Source: `12.0.0`.

Set the fetch mode on an individual query with `fetchUsing()`. `DB::table('users')->fetchUsing(PDO::FETCH_ASSOC)->get()` returns rows as associative arrays.

## Query builder pipes

Source: `2025-03`.

A query builder’s `pipe()` passes the builder to a callable and returns the callable’s result. For example, `DB::table('orders')->pipe(fn ($query) => $query->count())` returns the count.

## Read and write PDO diagnostics

Source: `2026-01`.

Query events identify whether the read or write PDO ran the query. Query exception messages include connection details and use the read connection's details when a query fails on that connection.

## Repeating migration repository installation

Source: `laravel-12.0.0-framework-changelog-12-part-002`.

Starting in 12.2, `php artisan migrate:install` handles an existing migrations table, so deployment scripts can rerun the command after the repository has been initialized.

## Reporting multiple records from `sole()`

Source: `2026-06`.

Laravel reports `MultipleRecordsFoundException` from `sole()` through its exception handler, so duplicate matches can appear in application error reporting.

## Savepoint rollback on concurrency errors

Source: `2026-11-laravel-framework-release-notes`.

In 13.40, Laravel rolls a nested transaction back to its savepoint when a concurrency error occurs.

## Schema dumps without migration records

Source: `2026-06`.

Run `php artisan schema:dump --without-migration-data` to dump the schema without the migration history rows.

## Scoped database stickiness

Source: `2026-11-laravel-framework-release-notes`.

In 13.43, use a connection's `withoutAffectingStickiness()` method for work that should be isolated from the surrounding sticky read routing state.

## Shared schema blueprint resolver

Source: `laravel-12.0.0-framework-changelog-12-part-002`.

Starting in 12.12, a custom resolver registered with `Schema::blueprintResolver()` is shared across schema builder instances. A resolver used with multiple database connections should handle the connection passed to it.

## Skipped migration events

Source: `2025-12`.

Listen for `Illuminate\Database\Events\MigrationSkipped` to observe migrations that Laravel skips, such as when a migration's `shouldRun()` returns `false`.

## Skipped migrations in status output

Source: `2026-10-laravel-framework-release-notes`.

In 13.37, `php artisan migrate:status` excludes skipped migrations from the pending list. Deployment checks can use the pending list without counting migrations that Laravel has skipped.

## Sort direction in queries

Source: `2026-05`.

Query builders accept a `SortDirection` enum case as the direction argument, for example `->orderBy('created_at', $direction)`.

## SQL Server connection options

Source: `laravel-13-framework-changelog-part-001`.

SQL Server connections accept DSN connection strings in 13.30. Version 13.26 also honors `'readonly' => false` in a SQL Server connection configuration.

## SQL Server limited and ordered writes

Source: `laravel-13-framework-changelog-part-001`.

Starting in 13.30.1, SQL Server updates honor the query builder's `limit()`. For example, `DB::connection('sqlsrv')->table('jobs')->where('state', 'queued')->limit(10)->update(['state' => 'running'])` updates at most ten matching rows.

Source: `2026-11-laravel-framework-release-notes`.

In 13.40, SQL Server applies `orderBy()` when selecting rows for an `update()` or `delete()` with `limit()`. The ordering controls which matching rows the write affects.

## SQLite connection URIs

Source: `2026-05`.

In 13.12, an SQLite connection's `database` setting accepts a `file:` URI, for example `'database' => 'file:/var/lib/app/database.sqlite'`.

## SQLite pragmas

Source: `2025-09`.

Set arbitrary SQLite pragmas in the connection's `pragmas` map in `config/database.php`. For example, add `'pragmas' => ['cache_size' => -20000]` to the SQLite connection.

## SQLite transaction modes

Source: `2025-08`.

Set `'transaction_mode' => 'IMMEDIATE'` on an SQLite connection in `config/database.php` to acquire the write reservation at the start of a transaction. SQLite also supports `DEFERRED` and `EXCLUSIVE`.

## Subqueries in range predicates

Source: `2026-01`.

Pass a scalar subquery as the value being tested by `whereBetween()` or `whereBetweenColumns()`.

```php
$amount = DB::table('adjustments')->selectRaw('max(amount)')
    ->whereColumn('order_id', 'orders.id');

$orders = DB::table('orders')->whereBetween($amount, [10, 100])->get();
```

## Table inspection when schemas share a name

Source: `2025-08`.

`php artisan db:table orders` prefers the current schema when several schemas contain an `orders` table. Use a qualified name such as `php artisan db:table reporting.orders` to select a different schema explicitly.

## Timestamp column definitions

Source: `2025-06`.

The schema builder's `timestamps()` returns a collection of the two column definitions. For example, `$table->timestamps()->each->comment('Stored in UTC')` applies the comment to both columns.

## Transaction rollback callbacks

Source: `2025-09`.

Register `DB::afterRollback()` inside an active transaction to run cleanup if it rolls back. For example, `DB::afterRollback(fn () => Storage::delete($stagedPath))` removes a file staged for the transaction.

## Unique constraint exception details

Source: `laravel-13-framework-changelog-part-001`.

In 13.2, `UniqueConstraintViolationException` can expose the columns and index involved in a uniqueness failure. Exception handlers can use that metadata to identify the constraint involved.

## Updating several timestamp columns with `touch()`

Source: `2026-03-laravel-12`.

Pass an array of timestamp columns to `touch()` to update them in one call, as in `->touch(['updated_at', 'last_seen_at'])`.

## UUID columns on older MariaDB

Source: `2025-04`.

On MariaDB versions before 10.7.0, a schema builder `uuid()` column uses `CHAR(36)`.

## Vector similarity queries

Source: `13.0.0`.

On PostgreSQL with `pgvector`, `whereVectorSimilarTo()` accepts a plain-text search string against an embedding column. To generate embeddings separately, use `\Illuminate\Support\Str::of($text)->toEmbeddings()`.

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', 'Best wineries in Napa Valley')
    ->limit(10)
    ->get();
```

## Vitess workload mode

Source: `2026-10-laravel-framework-release-notes`.

In 13.36, `MySqlConnection::isVitess()` detects Vitess and `olap()` selects the OLAP workload mode on a Vitess connection.
