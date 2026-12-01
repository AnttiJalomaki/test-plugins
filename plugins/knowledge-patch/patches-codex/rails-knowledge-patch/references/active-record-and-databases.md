# Active Record and Databases

## Adapter and connection compatibility

### Generator database choices

(7.2)

The `rails new` and `rails db:system:change` commands dropped support for `oracle`, `sqlserver`, and JRuby-specific database adapters.

### Database requirements and removed adapter options

(8.0; 8.1)

The minimum supported MySQL version is 5.6.4 (8.0). The `unsigned_float` and `unsigned_decimal` migration helpers were deprecated in 8.0 and removed in 8.1. Use a check constraint when a floating-point or decimal column must be nonnegative.

Use `timeout` in the SQLite database configuration in place of `retries`, deprecated in 8.0 and removed in 8.1. The adapter defaults to `IMMEDIATE` transactions where possible and translates `SQLite3::BusyException` to `ActiveRecord::StatementTimeout` (8.0).

Rails 8.1 requires SQLite 3.23.0 or newer, and Rails 8.1.3 raises the minimum PostgreSQL version to 9.5.

### Removed database compatibility APIs

(8.0)

Register custom adapters with Active Record and use positional enum declarations such as `enum :status, { draft: 0, published: 1 }`. Rails removed `ConnectionPool#connection`, database-name arguments to `cache_dump_filename`, `ENV["SCHEMA_CACHE"]`, and the Active Record settings `allow_deprecated_singular_associations_name`, `warn_on_records_fetched_greater_than`, and `sqlite3_deprecated_warning`.

### Connection cleanup and role selection

(7.2)

Rails removed `clear_active_connections!`, `clear_reloadable_connections!`, `clear_all_connections!`, and `flush_idle_connections!` from `ActiveRecord::Base`. Pass the role explicitly to scope a connection handler's pool listing, connection checks, or cleanup to that role.

### Explicit connection verification

(7.2)

After `ActiveRecord::Base.establish_connection`, call `ActiveRecord::Base.connection.verify!` if you need an active connection immediately.

### Direct migration context construction

(7.2)

`ActiveRecord::MigrationContext` dropped support for passing the `SchemaMigration` and `InternalMetadata` classes as arguments.

### Pool sizing, maintenance, and checkout

(8.1; 2026-09-rails-rails-release-notes)

In `config/database.yml`, use `max_connections` for the pool size. `min_connections` sets the floor, `keepalive` controls idle connection checks, and `max_age` controls connection lifetime (8.1).

Set `keepalive: false` in `database.yml` to disable keepalive checks. Checkout also respects `checkout_timeout` when waiting behind background connection maintenance (2026-09-rails-rails-release-notes).

### Missing connection diagnostics

(8.0)

Rescue `ActiveRecord::ConnectionNotDefined` to inspect the requested connection through its `connection_name`, `role`, and `shard` accessors.

### Database console executable

(8.0)

Set `config.active_record.database_cli = { postgresql: "pgcli" }` to make `bin/rails dbconsole` invoke `pgcli` for PostgreSQL.

## Migrations, schemas, and database setup

### Fresh database migration

(8.0)

`bin/rails db:migrate` loads the schema before running migrations on a fresh database. To replay all migrations from scratch, `bin/rails db:migrate:reset` drops and recreates the database before migrating it.

### Seed loading with multiple databases

(8.0)

`bin/rails db:prepare` uses each database configuration's `seeds` flag when creating databases. The flag defaults to `true` for the primary database and `false` for others, so set `seeds: true` in a secondary database's `database.yml` entry if creating it should trigger seed loading.

### Boolean database URL options

(2026-09-rails-rails-release-notes)

Active Record coerces `seeds` and `use_metadata_table` query parameters to booleans. For example, `postgresql:///myapp?seeds=false&use_metadata_table=false` disables both settings.

### Per-database schema formats

(8.0)

Since 8.0.3, a database entry can set `schema_format: sql` or `schema_format: ruby` in `config/database.yml`, so databases in the same application can use different dump formats.

### SQLite virtual tables

(8.0)

Use `create_virtual_table` for SQLite full-text search and other virtual tables so that they can round-trip through `schema.rb`.

### SQLite alterations with cascading foreign keys

(8.0)

Rails 8.0.4 fixes a table-alteration path that could erase rows in dependent SQLite tables with `ON DELETE CASCADE` foreign keys when Active Record recreated the referenced table.

### PostgreSQL schema dumping

(8.0)

Ruby schema dumps now represent PostgreSQL table inheritance and native partitioning, and qualify extensions outside the current schema. `disable_extension "extensions.pgcrypto"` also accepts the qualified name and generates a `DROP EXTENSION` for `pgcrypto`.

### Multiple tables in one drop

(8.0)

Pass table names as separate arguments to drop several tables in one call, for example `drop_table :old_comments, :old_posts`.

### PostgreSQL generated columns

(8.1)

On PostgreSQL 18 and later, generated columns default to virtual. Pass `stored: true` to persist a generated value.

```ruby
create_table :users do |t|
  t.string :name
  t.virtual :name_length, type: :integer, as: "LENGTH(name)", stored: true
end
```

### SQLite extensions

(8.1)

With `sqlite3` gem 2.4.0 or later, set `extensions:` in a `config/database.yml` entry. List library paths or module names whose modules respond to `.to_path`, for example `extensions: [SQLean::UUID]`.

### MySQL and MariaDB index visibility

(8.1)

Use `add_index :users, :email, enabled: false` on MySQL 8.0+ or MariaDB 10.6+ to keep maintaining the index while hiding it from the optimizer. Toggle existing indexes with `enable_index` and `disable_index`, and use `index_exists?(:users, name: "index_users_on_email")` to check by name alone.

### Migration rollback

(2026-09-rails-rails-release-notes)

`add_column(if_not_exists: true)` and `remove_foreign_key(if_exists: true)` can now be reversed. To reverse a `remove_column` in a `change` migration, supply the column type even when passing options, as in `remove_column :users, :nickname, :string, default: nil`.

### Schema ordering and test databases

(8.1; 2026-09-rails-rails-release-notes)

The 8.1 change sorts columns alphabetically in `schema.rb`; Rails 8.1.4 restores the adapter's column order. Serialized schema caches also preserve column and index order (2026-09-rails-rails-release-notes). `schema.rb` honors `ActiveRecord.dump_schemas` (8.1).

`bin/rails db:migrate:reset` supports multiple databases. Parallel test databases use `_N` suffixes and include replicas, and a test class can opt an individual database out of transactional tests with `skip_transactional_tests_for_database :shared` (8.1).

### Asynchronous queries in transactional tests

(8.0)

Asynchronous Active Record queries now use the connection pinned by transactional fixtures, allowing tests to exercise those queries against data inside the fixture transaction.

## Transactions, shards, and locks

### Transaction callbacks outside models

(7.2)

`transaction` yields an `ActiveRecord::Transaction` for registering `after_commit` and `after_rollback` callbacks, and a model's `current_transaction` exposes the same API. Use `ActiveRecord.after_all_transactions_commit` for code that can run with or without a surrounding transaction.

```ruby
Article.transaction do |transaction|
  article.update!(published: true)
  transaction.after_commit do
    PublishNotificationMailer.with(article: article).deliver_later
  end
end
```

### Transaction isolation

(8.1)

`ActiveRecord.with_transaction_isolation_level(:read_committed) { Post.create! }` sets isolation for implicit and explicit transactions opened on pools used within the block. `Post.connection.current_transaction.isolation` reports explicitly configured or inherited isolation and returns `nil` when none was set.

### Shard traversal

(8.0)

Call `connected_to_all_shards` on the abstract connection class to run a block on each configured shard and collect its results. For a sharded base class, `ShardedBase.connected_to_all_shards { ShardedBase.current_shard }` returns the shard names.

### Shard selection

(8.1)

`connects_to shards: { 1 => { writing: :tenant_one } }` accepts integer shard keys, which can be passed to `connected_to(shard: 1)`. Set `config.active_record.shard_selector = { class_name: "AnimalsRecord" }` to scope middleware switching to that abstract connection class.

### Database constraint errors and locks

(8.1)

Rescue `ActiveRecord::CheckViolation` for check constraint failures and `ActiveRecord::ExclusionViolation` for PostgreSQL exclusion constraint failures. Pessimistic locking on a read-only role raises `ActiveRecord::ReadOnlyError`.

## Finding, ordering, and batching records

### Custom primary-key reads

(7.2)

`read_attribute(:id)` now reads the attribute named `id` even on models that use a different primary key. Use `record.id` to read the primary key.

### Plucking joined columns

(8.0)

Use a table-to-column hash in `pluck` to select columns from joined tables. Hash values support symbols and strings.

```ruby
Post.joins(:comments).pluck(:id, comments: :id)
```

### Ordering without filtering

(8.0)

Use `in_order_of(:status, [:urgent, :open], filter: false)` to sort the listed statuses first while keeping the rest of the relation.

### Unrepresentable values in ordered queries

(2026-09-rails-rails-release-notes)

`in_order_of` ignores values that cannot be serialized, such as out-of-range integers or unknown enum keys. If all supplied values are unrepresentable, the relation returns no rows.

### Custom batch cursors

(8.0)

Pass `cursor:` to batch on custom columns, for example `Product.in_batches(cursor: [:shop_id, :id]) { |batch| puts batch.count }`.

### Bound common table expressions

(8.0)

Since 8.0.4, a `with` clause can accept bound SQL via `Arel.sql("SELECT * FROM posts WHERE published = ?", true)` as the value for a named CTE.

### Finder ordering requirements

(8.1)

With 8.1 defaults, `first` and `last` raise `ActiveRecord::MissingRequiredOrderError` when a relation has no explicit order and the model has no fallback from `implicit_order_column`, `query_constraints`, or its primary key. Supply an explicit order or enable the new behavior ahead of a defaults upgrade with `config.active_record.raise_on_missing_required_finder_order_columns = true`. Set `self.implicit_order_column = [:created_at, nil]` to omit the implicit tie-breaker, using unique sort values when deterministic ordering matters.

### Composite IDs in finder and association calls

(2026-09-rails-rails-release-notes)

`Model.find([["1", "10"], ["1", "20"]])` and collection `ids=` writers cast each component of a composite ID to its column type. `delete([shop_id, id])` and `find_signed` now match on the full key.

### Sole-record exception context

(8.0)

Starting in 8.0.5, `ActiveRecord::SoleRecordExceeded#record` again returns the queried relation. Earlier 8.0 patches returned the model class.

### Default strict-loading mode

(8.0)

Set `config.active_record.strict_loading_mode = :n_plus_one_only` application-wide or `self.strict_loading_mode = :n_plus_one_only` on a model to change the default from `:all`.

### Temporary model settings with a block

(2026-09-rails-rails-release-notes)

With a block, a model’s `with` method temporarily overrides class attributes and restores them on exit. For example, `Post.with(strict_loading_by_default: true) { Post.first }` loads the record with strict loading enabled.

## Models, associations, and attribute values

### Model and SQL column allowlists

(8.1; 2026-09-rails-rails-release-notes)

Set `self.only_columns = %w[id name]` on a model to make Active Record consider only the listed columns. Deploying the allowlist before dropping a column lets the existing application run against either schema (8.1).

A model with `only_columns` enumerates its allowed columns in the generated `SELECT`, keeping excluded columns out of the database result (2026-09-rails-rails-release-notes).

### Association validation and deprecation diagnostics

(8.1; 8.1-guide)

Remove `class_name:` from polymorphic `belongs_to` declarations. To mark an association as deprecated, use `has_many :posts, deprecated: true`. Reporting covers direct access, preloading, and nested attributes, with `:warn` as the default mode and `:raise` and `:notify` also available (8.1).

Association deprecation reports always include the usage location. Full backtraces are optional and disabled by default (8.1-guide).

### PostgreSQL point input

(8.0)

Point attributes accept hashes with string or symbol keys for `x` and `y`, including numeric strings as values, as in `location: { x: "12.34", y: -43.21 }`.

### Encrypted attribute compression

(8.0)

An encrypted attribute can use a custom module implementing `deflate` and `inflate`. Set `compress: false` on an attribute to disable compression.

```ruby
module FastCompressor
  def self.deflate(data)
    Zlib.deflate(data, Zlib::BEST_SPEED)
  end

  def self.inflate(data)
    Zlib.inflate(data)
  end
end

class User < ApplicationRecord
  encrypts :name, compressor: FastCompressor
end
```

### Serialized and encrypted attributes

(8.1)

`serialize :settings, coder: ActiveRecord::Coder::JSON.new(symbolize_names: true), comparable: true` passes options to the JSON coder and compares deserialized objects for dirty tracking. `encrypts :email, support_unencrypted_data: true` allows plaintext reads for a single attribute even with global plaintext support disabled.

### Reapplying attribute normalizers

(2026-09-rails-rails-release-notes)

Validation reapplies a normalizer after a genuine in-place change, including on JSON attributes. Repeated validation of an unchanged new record leaves the normalized value alone.

### Raw column defaults

(2026-09-rails-rails-release-notes)

`columns_hash` exposes defaults as returned by the database, so the model can cast them using its own attribute type. For example, `Person.columns_hash["age"].default` can return `"0"` where earlier 8.1 releases returned `0`.

### Signed ID verifier migration

(8.1)

Set `config.active_record.use_legacy_signed_id_verifier = :verify` to generate IDs using `Rails.application.message_verifiers["active_record/signed_id"]` while continuing to verify legacy IDs. Replace the deprecated `signed_id_verifier_secret` with `Model.signed_id_verifier` for model-specific verifiers. A verifier assignment is inherited when no legacy secret is set.

## Direct, bulk, and counter writes

### Direct and bulk writes

(8.1)

Use `post.update_column(:published, true, touch: true)` to update timestamps along with a direct write. `insert_all` and `upsert_all` reset the receiver relation and substitute the adapter's default insert value for `nil` primary keys. Persist pending association records before a bulk insert or upsert, as those operations discard them and now issue a deprecation warning.

### Joined bulk updates

(8.1)

PostgreSQL and SQLite can reference joined tables in assignments such as `Comment.joins(:post).update_all("title = posts.title")` when the relation has no limit, order, or grouping. Using `with`, `with_recursive`, or `distinct` with `update_all` is deprecated, and those clauses are still omitted from the update SQL.

### Grouped bulk writes

(2026-09-rails-rails-release-notes)

`update_all` and `delete_all` honor a relation’s `group` and `having` clauses, restricting writes to rows in the matching groups.

### Bulk counter resets

(8.1)

Pass an array of IDs to recalculate counters for multiple records in one call, for example `Aircraft.reset_counters([1, 2, 3], :wheels_count)`.
