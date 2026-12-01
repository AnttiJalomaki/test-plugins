# Database, Eloquent, and Schema

## Database extension contracts and inspection

### Database constructors and table prefixes

(`12.0-upgrade`)

Custom database code must pass an `Illuminate\Database\Connection` as the first constructor argument to `Illuminate\Database\Schema\Blueprint` and to grammar classes. `Grammar::setConnection()` and `Connection::withTablePrefix()` were removed. Replace calls to the deprecated `Blueprint::getPrefix()` and `Grammar::getTablePrefix()` with `$connection->getTablePrefix()`. `Grammar::setTablePrefix()` is also deprecated.

```php
use Illuminate\Database\Query\Grammars\MySqlGrammar;
use Illuminate\Support\Facades\DB;

$connection = DB::connection('mysql');
$grammar = new MySqlGrammar($connection);
```

### Shared schema blueprint resolver

(`laravel-12.0.0-framework-changelog-12-part-002`)

Starting in 12.12, a custom resolver registered with `Schema::blueprintResolver()` is shared across schema builder instances. A resolver used with multiple database connections should handle the connection passed to it.

### Multi-schema inspection and table selection

(`12.0-upgrade`)

`Schema::getTables()`, `getViews()`, and `getTypes()` now inspect all schemas by default. Pass a schema name or an array of names to filter. `Schema::getTableListing()` also returns schema-qualified names by default, and `db:show` and `db:table` now include all schemas on MySQL, MariaDB, and SQLite.

```php
use Illuminate\Support\Facades\Schema;

$tables = Schema::getTables(schema: ['main', 'blog']);
$names = Schema::getTableListing(schema: 'main', schemaQualified: false);
```

(`2025-08`)

`php artisan db:table orders` prefers the current schema when several schemas contain an `orders` table. Use a qualified name such as `php artisan db:table reporting.orders` to select a different schema explicitly.

### Native MariaDB command-line clients

(`12.0.0`)

MariaDB connections use `mariadb` for the database shell and `mariadb-dump` for schema dumps. Install those clients on the `PATH` wherever you run the corresponding Artisan commands.

### Query exception SQL and binding masking

(`2025-03`)

On a caught `Illuminate\Database\QueryException`, call `$exception->getRawSql()` to inspect the failed SQL with its parameter bindings substituted.

(`laravel-13-framework-changelog-part-001`)

Laravel 13.27 supports masking bound parameter values in query exception messages. This can keep those values out of logs that record the exception message.

### Read and write PDO diagnostics

(`2026-01`)

Query events identify whether the read or write PDO ran the query. Query exception messages include connection details and use the read connection's details when a query fails on that connection.

### Unique constraint exception details

(`laravel-13-framework-changelog-part-001`)

In 13.2, `UniqueConstraintViolationException` can expose the columns and index involved in a uniqueness failure. Exception handlers can use that metadata to identify the constraint involved.

## Connections and transactions

### SQLite transaction modes, pragmas, and connection URIs

(`2025-08`)

Set `'transaction_mode' => 'IMMEDIATE'` on an SQLite connection in `config/database.php` to acquire the write reservation at the start of a transaction. SQLite also supports `DEFERRED` and `EXCLUSIVE`.

(`2025-09`)

Set arbitrary SQLite pragmas in the connection's `pragmas` map in `config/database.php`. For example, add `'pragmas' => ['cache_size' => -20000]` to the SQLite connection.

(`2026-05`)

In 13.12, an SQLite connection's `database` setting accepts a `file:` URI, for example `'database' => 'file:/var/lib/app/database.sqlite'`.

### Enum connection names on Eloquent models

(`2025-09`)

Use a string-backed enum for a model's `$connection` property or when switching its connection. For example, `Order::on(DatabaseConnection::Analytics)->get()` queries the connection named by the case's value.

### Transaction rollback callbacks

(`2025-09`)

Register `DB::afterRollback()` inside an active transaction to run cleanup if it rolls back. For example, `DB::afterRollback(fn () => Storage::delete($stagedPath))` removes a file staged for the transaction.

### Aurora credential rotation

(`laravel-12.0.0-framework-changelog-12-part-002`)

In 12.9, Laravel recognizes connection failures caused by Aurora credential rotation as lost connections. Outside a transaction, the database connection can use its reconnect-and-retry path for these failures.

### PostgreSQL transaction poolers and Cloud pooling

(`2026-06`)

Laravel 13.17 supports PostgreSQL connections through transaction-mode poolers.

(`2026-09-laravel-framework-release-notes`)

Laravel 13.33 adds opt-in native PostgreSQL pooling for Laravel Cloud. In 13.34, the connection preserves existing PDO options when enabling emulated prepares for the pool.

### SQL Server connection options

(`laravel-13-framework-changelog-part-001`)

SQL Server connections accept DSN connection strings in 13.30. Version 13.26 also honors `'readonly' => false` in a SQL Server connection configuration.

### PostgreSQL connection keepalives

(`laravel-13-framework-changelog-part-001`)

Starting in 13.27, PostgreSQL connection DSNs support keepalive options for tuning how idle connections detect a broken peer.

### PostgreSQL connection server options

(`2026-09-laravel-framework-release-notes`)

PostgreSQL connection configuration accepts server options in 13.33, so startup settings can be supplied when opening the connection.

### Direct database connections in migrations

(`2026-09-laravel-framework-release-notes`)

In 13.31, Eloquent operations within a migration keep using the direct connection when the migration runs against it.

### Vitess workload mode

(`2026-10-laravel-framework-release-notes`)

In 13.36, `MySqlConnection::isVitess()` detects Vitess and `olap()` selects the OLAP workload mode on a Vitess connection.

### Savepoint rollback on concurrency errors

(`2026-11-laravel-framework-release-notes`)

In 13.40, Laravel rolls a nested transaction back to its savepoint when a concurrency error occurs.

### Scoped database stickiness

(`2026-11-laravel-framework-release-notes`)

In 13.43, use a connection's `withoutAffectingStickiness()` method for work that should be isolated from the surrounding sticky read routing state.

## Query filters, ordering, and writes

### Limits and offsets in chunked and lazy queries

(`12.0.0`)

`chunk()` now honors the query’s offset and total limit. For example, setting `offset(20)->limit(50)` skips the first 20 rows and processes at most 50 rows across all chunks.

(`2026-09-laravel-framework-release-notes`)

In 13.31, `lazy()` and `lazyById()` honor the query's `limit()` and `offset()`. For example, `Order::query()->limit(100)->lazyById()` yields at most 100 records.

### Query builder PDO fetch modes

(`12.0.0`)

Set the fetch mode on an individual query with `fetchUsing()`. `DB::table('users')->fetchUsing(PDO::FETCH_ASSOC)->get()` returns rows as associative arrays.

### Query builder pipes

(`2025-03`)

A query builder’s `pipe()` passes the builder to a callable and returns the callable’s result. For example, `DB::table('orders')->pipe(fn ($query) => $query->count())` returns the count.

### Literal values between columns

(`2025-07`)

`whereValueBetween()` checks a supplied value against each row's two bounds. For example, `DB::table('plans')->whereValueBetween(100, ['minimum', 'maximum'])->get()` finds plans whose range includes `100`.

### Subqueries and DatePeriod range predicates

(`2026-01`)

Pass a scalar subquery as the value being tested by `whereBetween()` or `whereBetweenColumns()`.

```php
$amount = DB::table('adjustments')->selectRaw('max(amount)')
    ->whereColumn('order_id', 'orders.id');

$orders = DB::table('orders')->whereBetween($amount, [10, 100])->get();
```

(`2026-02`)

Pass a PHP `DatePeriod` directly to `->whereBetween('created_at', $period)`. This also supports periods constructed with a recurrence count and no explicit end date.

### MySQL query timeout

(`2026-02`)

Set a per-query execution timeout on a MySQL SELECT with `DB::table('reports')->timeout($timeout)->get()`.

### Eloquent subqueries in updates

(`2026-02`)

Pass an Eloquent builder or relationship query as a value in `update()` to assign a column from a scalar subquery.

### Ordering by value lists and enum cases

(`2026-03-laravel-12`)

Use the query builder's `inOrderOf()` to sort by the order of values in a list. For example, `DB::table('tickets')->inOrderOf('status', ['urgent', 'open', 'closed'])->get()` puts urgent tickets before open and closed tickets.

(`laravel-13-framework-changelog-part-001`)

Starting in 13.26, `inOrderOf()` accepts enum cases in its value list. For example, use `Ticket::query()->inOrderOf('status', [TicketStatus::Urgent, TicketStatus::Open])->get()` with a backed status enum.

### Sort direction in queries

(`2026-05`)

Query builders accept a `SortDirection` enum case as the direction argument, for example `->orderBy('created_at', $direction)`.

### Non-empty upsert keys

(`13.0-upgrade`)

Pass a non-empty `uniqueBy` to `upsert()`, as in `DB::table('users')->upsert($rows, ['email'], ['name'])`, to avoid an `InvalidArgumentException`. MySQL and MariaDB detect conflicts using the table's primary and unique indexes.

### Ordered or limited joined deletes

(`13.0-upgrade`)

The MySQL grammar includes `ORDER BY` and `LIMIT` when compiling joined deletes. Engines that reject these clauses on joined deletes can now throw a `QueryException`.

### MySQL straight joins

(`laravel-13-framework-changelog-part-002`)

Laravel supports MySQL's `STRAIGHT_JOIN`, which directs MySQL to read the left table before the right table.

### Binary comparisons in queries

(`laravel-13-framework-changelog-part-001`)

Laravel 13.27 adds `whereBinary()` to the query builder for binary comparisons. For example, use `DB::table('tokens')->whereBinary('code', '=', $code)->first()` when the comparison must distinguish letter case.

### Limited and ordered writes on SQL Server

(`laravel-13-framework-changelog-part-001`)

Starting in 13.30.1, SQL Server updates honor the query builder's `limit()`. For example, `DB::connection('sqlsrv')->table('jobs')->where('state', 'queued')->limit(10)->update(['state' => 'running'])` updates at most ten matching rows.

(`2026-11-laravel-framework-release-notes`)

In 13.40, SQL Server applies `orderBy()` when selecting rows for an `update()` or `delete()` with `limit()`. The ordering controls which matching rows the write affects.

## Schema columns and indexes

### Datetime precision defaults

(`12.0.0`)

Schema grammars can supply their own default fractional-second precision for date and time columns. When a migration requires a specific precision across connections, pass it explicitly with a call such as `$table->dateTime('captured_at', 6)`.

### Dropping custom-named foreign IDs

(`12.0.0`)

To reverse `foreignIdFor(User::class, 'author_id')`, call `$table->dropForeignIdFor(User::class, 'author_id')` with the same custom column name.

### Native SQLite JSON column types

(`2025-03`)

The SQLite schema builder supports native `JSON` and `JSONB` column declarations through its `json()` and `jsonb()` helpers.

### PostgreSQL unique indexes that treat nulls as equal

(`2025-03`)

Use `$table->unique('external_id')->nullsNotDistinct()` on PostgreSQL to make null values participate in uniqueness checks as equal values.

### UUID columns on older MariaDB

(`2025-04`)

On MariaDB versions before 10.7.0, a schema builder `uuid()` column uses `CHAR(36)`.

### Current defaults for date and year columns

(`2025-05`)

Migrations can use `$table->date('placed_on')->useCurrent()` and `$table->year('fiscal_year')->useCurrent()` to default to the database's current date and year, respectively.

### Timestamp column definitions

(`2025-06`)

The schema builder's `timestamps()` returns a collection of the two column definitions. For example, `$table->timestamps()->each->comment('Stored in UTC')` applies the comment to both columns.

### PostgreSQL spatial index operator classes

(`2025-07`)

Set a GiST operator class on a PostgreSQL spatial index with `$table->spatialIndex('location')->operatorClass('gist_geometry_ops_nd')` to support n-dimensional PostGIS geometry operators.

### Positioning polymorphic columns

(`2025-08`)

On MySQL or MariaDB, pass `after` to `morphs()` or `nullableMorphs()` to place the pair of polymorphic columns after an existing column. For example, `$table->nullableMorphs('subject', after: 'id');` places `subject_type` and `subject_id` after `id`.

### Online index creation

(`2025-08`)

Use `$table->index('email')->online();` for concurrent index creation on PostgreSQL or online index creation on SQL Server. On PostgreSQL, set `public $withinTransaction = false;` on the migration because `CREATE INDEX CONCURRENTLY` must run outside a transaction.

### PostgreSQL virtual generated columns

(`2025-10`)

Laravel's schema builder supports `virtualAs()` on PostgreSQL 18 and later. PostgreSQL computes the generated value when the column is read.

```php
Schema::table('order_items', function (\Illuminate\Database\Schema\Blueprint $table) {
    $table->integer('line_total_cents')->virtualAs('quantity * unit_price_cents');
});
```

### Instant column additions

(`2025-11`)

Use the `instant()` column modifier when adding a column on a MySQL server that supports instant DDL. For example, use `$table->string('label')->nullable()->instant();` inside a `Schema::table()` callback.

### MySQL DDL lock modes

(`2026-01`)

MySQL schema operations support DDL lock options for choosing how concurrent access is handled during a schema change.

### PostgreSQL `tsvector` columns

(`2026-03-laravel-12`)

Declare a PostgreSQL full-text vector column in a migration with `$table->tsvector('search_vector')`.

### MariaDB vector indexes

(`2026-06`)

Laravel 13.13 adds vector index support for MariaDB connections.

### PostgreSQL column conversions

(`2026-07`)

In 13.23, a PostgreSQL `change()` migration accepts `using()` for the SQL expression that converts existing values. For example, `$table->integer('score')->using('score::integer')->change()` converts a text column containing integer strings.

### In-place index and foreign key changes

(`2026-09-laravel-framework-release-notes`)

In 13.33, use `inplace()` to request the in-place DDL algorithm for MySQL-family index and foreign key operations. For example, `$table->index('status')->inplace()` requests it when adding the index.

## Migrations and schema operations

### MySQL schema command SSL configuration

(`2026-02`)

MySQL schema dump and load commands honor the connection's client certificate and private key. Set `PDO::MYSQL_ATTR_SSL_CERT` and `PDO::MYSQL_ATTR_SSL_KEY` in the connection's PDO options.

(`laravel-12.0.0-framework-changelog-12-part-001`)

Version 12.14 adds the option to disable SSL for MySQL schema dumps and restores. With SSL disabled, 12.52 uses `--ssl-mode=DISABLED` for modern MySQL clients.

### Schema dumps without migration records

(`2026-06`)

Run `php artisan schema:dump --without-migration-data` to dump the schema without the migration history rows.

### Repeating migration repository installation

(`laravel-12.0.0-framework-changelog-12-part-002`)

Starting in 12.2, `php artisan migrate:install` handles an existing migrations table, so deployment scripts can rerun the command after the repository has been initialized.

### Skipped migrations in status output

(`2026-10-laravel-framework-release-notes`)

In 13.37, `php artisan migrate:status` excludes skipped migrations from the pending list. Deployment checks can use the pending list without counting migrations that Laravel has skipped.

### PostgreSQL extension tables during database wipes

(`2026-11-laravel-framework-release-notes`)

In 12.73 and 13.43, PostgreSQL's drop-all-tables operation preserves tables owned by extensions when commands such as `php artisan db:wipe` clear the schema.

## Model identity, booting, and scopes

### Eloquent UUID trait replacements

(`12.0-upgrade`)

`HasUuids` now generates UUIDv7 IDs and replaces the removed `HasVersion7Uuids` trait. To retain ordered UUIDv4 IDs in an existing model, update its trait import.

```php
use Illuminate\Database\Eloquent\Concerns\HasVersion4Uuids as HasUuids;
```

### Local scope attributes and their rename

(`2025-03`)

Laravel 12.4 introduced `#[NamedScope]` for declaring a named scope directly on a model method. The method below is available on queries as `Post::query()->published()`.

```php
#[\Illuminate\Database\Eloquent\Attributes\NamedScope]
protected function published(\Illuminate\Database\Eloquent\Builder $query): \Illuminate\Database\Eloquent\Builder
{
    return $query->whereNotNull('published_at');
}
```

(`2025-10`)

The local scope attribute was renamed from `#[NamedScope]` to `#[Scope]`. Update the attribute on the model method and import `Illuminate\Database\Eloquent\Attributes\Scope`.

### Void-returning Eloquent scopes

(`2025-04`)

A local scope can modify its builder and return `void`. For example, `User::query()->active()->get()` can use this model method.

```php
public function scopeActive(\Illuminate\Database\Eloquent\Builder $query): void
{
    $query->where('active', true);
}
```

### Attribute-declared Eloquent builders

(`2025-06`)

Put `#[\Illuminate\Database\Eloquent\Attributes\UseEloquentBuilder(OrderBuilder::class)]` on the `Order` model to use an `OrderBuilder` on queries for that model.

### Global scope removal and selective retention

(`laravel-13-framework-changelog-part-002`)

Removing a global scope inside a nested `where()` callback now also removes it from the enclosing Eloquent query.

(`laravel-12.0.0-framework-changelog-12-part-001`)

In 12.29, `Order::withoutGlobalScopesExcept([TenantScope::class])->get()` keeps the tenant scope and removes the model's other global scopes from that query.

### Model instantiation during boot

(`13.0-upgrade`)

Instantiating a model while that class is still booting throws a `LogicException`. Move calls such as `new static()` out of the model's `boot()` and trait boot methods.

### Eloquent OR primary-key helper removal and restoration

(`2026-08`)

Version 13.26.1 removes `orWhereKey()` and `orWhereKeyNot()` from Eloquent Builder. To keep the OR condition, call `whereKey()` or `whereKeyNot()` inside an `orWhere()` closure.

```php
$query->orWhere(fn ($nested) => $nested->whereKey($id));
```

(`laravel-13-framework-changelog-part-001`)

Laravel 13.27 restores `orWhereKey()` and `orWhereKeyNot()` while preserving compatibility with custom builder subclasses. For example, use `$query->orWhereKey($id)` to add an OR condition on the model's primary key.

### Inherited model and form request attributes

(`2026-09-laravel-framework-release-notes`)

In 13.31, child models inherit `#[UsePolicy]` and `#[UseEloquentBuilder]` declarations from their model parents. In 13.33, form requests also resolve attributes declared on parent classes.

### Eloquent models without a primary key

(`2026-10-laravel-framework-release-notes`)

In 13.39, declare `#[\Illuminate\Database\Eloquent\Attributes\Table(key: false)]` on an Eloquent model whose table has no primary key.

## Model creation and state

### Creation attributes without query filters

(`2025-03`)

Pass `asConditions: false` to `withAttributes()` to supply values for new models without adding matching conditions to the query.

```php
Post::query()
    ->withAttributes(['tenant_id' => $tenantId], asConditions: false)
    ->create(['title' => 'Draft']);
```

### Bulk inserts with model attributes

(`2025-04`)

`Post::query()->fillAndInsert([['title' => 'Draft']])` applies model defaults and casts, and adds timestamps for timestamped models, before inserting the rows in bulk.

### Previous Eloquent attribute values

(`2025-05`)

After saving an Eloquent model, use `$model->getPrevious()` to retrieve attribute values from before the last save. Use `$model->getChanges()` for the values written by that save.

### Lazy Eloquent creation and write values

(`2026-02`)

Pass a closure as the second argument to `firstOrCreate()` or `createOrFirst()` to compute values for the insert. For example, `User::firstOrCreate(['email' => $email], fn () => ['name' => $name])` evaluates the closure when it attempts creation.

(`2026-04`)

Pass a closure as the second argument to `updateOrCreate()` or `firstOrNew()` to compute the attribute array when needed. For example, `Report::updateOrCreate(['slug' => 'monthly'], fn () => ['generated_at' => now()])`.

### Conflict-safe inserts and returned rows

(`13.0.0`)

Use Eloquent's `saveOrIgnore()` for inserts that may encounter a uniqueness conflict. The query builder's `insertOrIgnoreReturning()` returns the rows that were inserted and can handle multiple unique keys.

(`laravel-13-framework-changelog-part-001`)

Starting in 13.30.1, Eloquent's `insertOrIgnoreReturning()` returns the inserted rows directly. Callers can consume the result from the model's builder.

### Counter updates on model instances

(`2026-04`)

Calling `incrementEach()` or `decrementEach()` on an Eloquent model instance scopes the update to that instance's row.

### Refreshing a model under a row lock

(`laravel-13-framework-changelog-part-001`)

In 13.27, call `$order->refreshForUpdate()` inside a `DB::transaction()` callback to reload an existing model with a row lock before basing writes on its current values.

### Refreshing selected model attributes after writes

(`2026-09-laravel-framework-release-notes`)

In 13.33, an Eloquent model can refresh configured attributes after writes, which lets the in-memory model pick up values computed by the database. In 13.34, values refreshed after increments or decrements also update the model's original state, and `replicate()` excludes the configured attributes.

### Updating several timestamp columns with `touch()`

(`2026-03-laravel-12`)

Pass an array of timestamp columns to `touch()` to update them in one call, as in `->touch(['updated_at', 'last_seen_at'])`.

### Exceptions in Eloquent violation callbacks

(`2026-09-laravel-framework-release-notes`)

In 13.32, Eloquent passes the exception to model violation callbacks, so the callback can report the underlying exception with its diagnostics.

## Casts and serialization

### Unicode in JSON casts

(`2025-03`)

Use `['payload' => 'json:unicode']` in a model’s casts to save JSON with Unicode characters left unescaped.

### HTML string casts

(`2025-03`)

Map a model attribute to `Illuminate\Database\Eloquent\Casts\AsHtmlString::class` in `casts()` to read stored HTML as an `HtmlString`. Use this cast for content that is safe to render as HTML.

### Mapping items in collection casts

(`2025-04`)

Set a model cast to `AsCollection::of(Option::class)` to turn each stored item into an `Option` when Laravel reads the collection attribute.

### JSON flags in custom cast encoders

(`2025-04`)

Custom Eloquent JSON encoders receive the encoding flags as the second callback argument. Forward them when registering an encoder.

```php
\Illuminate\Database\Eloquent\Casts\Json::encodeUsing(
    fn ($value, $flags = 0) => json_encode($value, $flags),
);
```

### URI model casts

(`2025-06`)

In a model's `casts()` array, map a URL attribute with `['website' => \Illuminate\Database\Eloquent\Casts\AsUri::class]`. Reading the attribute returns an `Illuminate\Support\Uri`, so code can call `$user->website->host()`.

### Custom cast dirty comparisons

(`2025-06`)

Implement `Illuminate\Contracts\Database\Eloquent\ComparesCastableAttributes` on a custom caster to define when two values are equivalent. Eloquent treats the attribute as unchanged when the caster's `compare()` returns `true`.

```php
public function compare(\Illuminate\Database\Eloquent\Model $model, string $key, mixed $firstValue, mixed $secondValue): bool
{
    return strcasecmp((string) $firstValue, (string) $secondValue) === 0;
}
```

### Cast state after discarding model changes

(`2025-06`)

Calling `$model->discardChanges()` clears cached cast values. Rereading a cast attribute after discarding changes uses the restored attribute state.

### Fluent model casts

(`2025-06`)

Add `['settings' => \Illuminate\Database\Eloquent\Casts\AsFluent::class]` to a model's `casts()` array to read the stored structured data as an `Illuminate\Support\Fluent` object. For example, access a setting with `$user->settings->timezone`.

### Active Eloquent encrypter

(`2025-07`)

Call `Model::currentEncrypter()` to retrieve the encrypter Eloquent currently uses for encrypted casts, including one set through `Model::encryptUsing()`.

### Mass assignment of value-object casts

(`2025-09`)

A custom cast can make a virtual attribute eligible for mass assignment even when it has no column of its own. For example, with `shipping_address` cast to an address object and permitted by the model's mass-assignment settings, `Order::create(['shipping_address' => $address])` can persist the columns returned by the cast.

### Custom casts on enums

(`2025-09`)

An enum can implement `Illuminate\Contracts\Database\Eloquent\Castable` to choose its own Eloquent caster. For example, have `OrderStatus::castUsing(array $arguments)` return `OrderStatusCast::class` and map the model's `status` attribute to `OrderStatus::class` in `casts()`.

### Binary Eloquent casts

(`2026-01`)

Use `Illuminate\Database\Eloquent\Casts\AsBinary` for model attributes stored in binary columns. For example, return `['payload' => AsBinary::class]` from the model's `casts()` method after importing the cast.

### SQL NULL in collection and array-object casts

(`2026-09-laravel-framework-release-notes`)

In 13.33, `AsCollection` and `AsArrayObject` can opt in to storing SQL `NULL` for a null attribute on a nullable column.

### Unencodable Eloquent JSON values

(`2026-10-laravel-framework-release-notes`)

In 13.39, Eloquent throws when it cannot encode a JSON path update or a value written through an object cast. Treat encoding failures as errors when writing those attributes.

### Arrays in MySQL and MariaDB JSON updates

(`2026-11-laravel-framework-release-notes`)

In 13.40, Eloquent can write arrays and collections when updating individual JSON paths on MySQL or MariaDB. For example, `Report::whereKey($id)->update(['settings->tags' => ['weekly']])` stores a JSON array at that path.

### Casts on models created through relationships

(`2026-11-laravel-framework-release-notes`)

In 13.43, casts configured with `withCasts()` on a relationship query apply to the model created by that relationship's `create()` call.

## Relationships and pivot writes

### One-of-many through relationships

(`2025-03`)

`HasOneThrough` supports one-of-many selectors, so a through relationship can select a single related row from multiple matches. For example, return `$this->hasOneThrough(Order::class, Customer::class)->latestOfMany()` from the relationship method.

### Force-creating related models in bulk

(`2025-04`)

On a has-one or has-many relationship, `$post->comments()->forceCreateMany([['body' => 'First comment']])` bypasses mass-assignment restrictions. Use `forceCreateManyQuietly()` to also suppress model events.

### Checking and loading nested relationships

(`2025-04`)

`$user->relationLoaded('posts.comments')` checks whether the nested relationship is already loaded without fetching it.

(`2025-08`)

Pass a nested relationship array to `loadMissing()`. For example, `$users->loadMissing(['posts' => ['comments']]);` loads missing posts and comments while preserving relationships already loaded.

### Polymorphic exclusions on SQLite

(`2025-11`)

SQLite supports queries such as `Comment::whereNotMorphedTo('commentable', $post)->get()`. The same polymorphic exclusion can run against SQLite in tests.

### Transactional many-to-many updates

(`2026-03-laravel-12`)

The `BelongsToMany` `*OrFail` methods run pivot changes in a transaction and roll back if an exception is thrown. For example, use `$user->roles()->syncOrFail($roleIds)` when the sync must succeed as a unit.

### Inferred morph pivot table names

(`13.0-upgrade`)

Laravel pluralizes inferred table names for custom polymorphic pivot models. If the existing table uses the old singular name, set it explicitly on the pivot model with `protected $table = 'taggable';`.

### Relations on restored model collections

(`13.0-upgrade`)

Deserializing an Eloquent model collection now restores eager-loaded relations on its models. This can change the relations already loaded when a queued job handles the restored collection.

### Automatic relationship loading on one model

(`laravel-12.0.0-framework-changelog-12-part-002`)

Starting in 12.9, enable relationship autoloading on an individual model. For example, `$user = User::findOrFail($id)->withRelationshipAutoloading();` opts the returned model in.

### Grouped pivot conditions

(`laravel-13-framework-changelog-part-001`)

In 13.26, `wherePivot()` and `orWherePivot()` accept closures for grouped conditions on many-to-many relations. For example, use `$user->roles()->wherePivot(fn ($query) => $query->where('role_user.approved', true)->orWhere('role_user.is_default', true))` on a relation using the `role_user` pivot table.

### Chaperoning many-to-many pivot models

(`2026-09-laravel-framework-release-notes`)

In 13.31, `BelongsToMany` supports chaperoning its pivot models, so a pivot can use an already-loaded related model when navigating the relationship.

### Enforced morph maps on reads

(`2026-09-laravel-framework-release-notes`)

In 13.34, morph-map enforcement also checks stored types when reading polymorphic relations. Update legacy type values to their mapped aliases when preparing existing data for enforcement.

### Pivot ranges on many-to-many writes

(`2026-09-laravel-framework-release-notes`)

In 13.34, `sync()`, `detach()`, and `updateExistingPivot()` honor `wherePivotBetween()` conditions on the relationship. A pivot range can now restrict which existing pivot rows these calls affect.

### Morph map aliases in relationship loading

(`2026-10-laravel-framework-release-notes`)

In 13.36, `constrain()`, `morphWith()`, and `loadMorph()` can use registered morph map aliases as type keys. For example, with `post` mapped to `Post::class`, pass `['post' => ['author']]` to `morphWith()`.

### Column selection with constrained eager loading

(`2026-10-laravel-framework-release-notes`)

In 13.37, `withWhereHas()` accepts a column list in the relationship name together with a constraint callback. For example, `User::withWhereHas('posts:id,user_id,title', fn ($query) => $query->where('published', true))->get()` loads the selected columns for published posts and filters users by that same condition.

### Force-creating many-to-many related models

(`2026-10-laravel-framework-release-notes`)

In 13.39, `BelongsToMany` supports `forceCreate()` and `forceCreateQuietly()` to create related records while bypassing mass-assignment restrictions. For example, `$user->roles()->forceCreateQuietly(['name' => 'editor'])` also suppresses model events.

### Restoring or creating through relationships

(`2026-10-laravel-framework-release-notes`)

In 13.39, through relationships support `restoreOrCreate()` and `createOrRestore()` for soft-deleted related models.

## Observers and pruning

### Soft-delete observers

(`2025-03`)

Eloquent now discovers the `trashed` observer method. Define `trashed(Post $post): void` on a post observer to run code after a soft delete.

### Pruning continues after a model fails

(`2025-04`)

When `model:prune` prunes records individually, a failure on one record allows the remaining records to be processed.

### Combined pruning filters

(`2025-07`)

`model:prune` can apply `--except` to the explicit list supplied through `--model`. For example, `php artisan model:prune --model='App\Models\Post' --model='App\Models\Comment' --except='App\Models\Comment'` prunes only posts.

### Cancellation in after-commit observers

(`2026-03-laravel-12`)

Pre-operation hooks such as `creating` and `deleting` can cancel the model operation by returning `false` even when the observer implements `ShouldHandleEventsAfterCommit`.

## Full-text and vector search

### PostgreSQL full-text queries and vectors

(`2025-11`)

Pass `['mode' => 'none']` to use PostgreSQL's `to_tsquery` through the query builder. For example, `->whereFullText('body', 'laravel & queues', ['mode' => 'none'])` accepts PostgreSQL's full-text operators.

(`2026-02`)

Pass `['vector' => true]` when the search column already contains a `tsvector`. For example, `->whereFullText('search_vector', 'laravel', ['vector' => true])` searches the precomputed vector.

### Vector similarity queries

(`13.0.0`)

On PostgreSQL with `pgvector`, `whereVectorSimilarTo()` accepts a plain-text search string against an embedding column. To generate embeddings separately, use `\Illuminate\Support\Str::of($text)->toEmbeddings()`.

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', 'Best wineries in Napa Valley')
    ->limit(10)
    ->get();
```

### Vector distance on MariaDB

(`laravel-13-framework-changelog-part-001`)

Laravel 13.27 supports vector distance queries on MariaDB connections. Use this support when querying for the closest vectors stored in MariaDB.

## Factories

### Factory model name resolution

(`12.0.0`)

`Factory::$modelNameResolver` is deprecated. Set the factory’s `$model` property explicitly when it needs a model that differs from the naming convention.

### Relationship attributes in factory-created models

(`2025-04`)

Related models created by a factory inherit the relationship’s pending attributes. If `comments()` uses `->withAttributes(['visible' => true])`, then `Post::factory()->has(Comment::factory(), 'comments')->create()` applies that value to the generated comment.

### Disabling implicit factory parent creation

(`2025-07`)

Call `\Illuminate\Database\Eloquent\Factories\Factory::dontExpandRelationshipsByDefault()` before constructing factories to disable automatic expansion of factory-valued parent relationships. Supply foreign keys explicitly for records that require a parent.

### Factories without Faker

(`2025-09`)

Eloquent factories can run without `fakerphp/faker` installed when their definitions and states avoid Faker calls. For example, a factory with a fixed definition can run after `composer install --no-dev`.

### Factory sequence context

(`2025-09`)

Factory sequence callbacks receive the attributes assembled so far and the parent model as the second and third arguments. For example, `Product::factory()->count(2)->sequence(fn ($sequence, $attributes) => ['label' => $attributes['sku'].'-'.$sequence->index])->create()` derives each label from the factory's `sku`.

### Bulk inserts from factories

(`2025-11`)

Use `User::factory()->count(50)->insert()` to bulk-insert factory-generated attributes without saving each model individually or firing its save events. The insert uses database attributes, including hidden attributes and the stored values of array casts.

### Per-model pivot attributes in factories

(`2026-04`)

`hasAttached()` accepts an array of pivot attribute arrays, so attachments created together can have different pivot values.
