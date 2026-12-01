# Upgrading and Compatibility

## Configuration and removed interfaces

### Configuration removals and transaction exits

(7.2; 8.0)

In 7.2, Rails removed boolean values for `config.action_dispatch.show_exceptions` and removed `config.action_dispatch.return_only_request_media_type_on_content_type`. It also removed equality comparison between `ActionController::Parameters` and `Hash` and deprecated `config.action_controller.allow_deprecated_parameters_hash_equality`; delete that setting in 8.0.

Leaving a transaction block with `return`, `break`, or `throw` commits the transaction in 7.2. The `config.active_record.commit_transaction_on_non_local_return` setting was deprecated in 7.2; delete it in 8.0.

In 7.2, Active Job removed the primitive `BigDecimal` serializer and deprecated `config.active_job.use_big_decimal_serializer`; delete that setting in 8.0.

Rails removed `config.active_storage.replace_on_assign_to_many` and `config.active_storage.silence_invalid_content_types_warning` in 7.2. Delete `config.read_encrypted_secrets` in 8.0.

### Console, statistics, routing, and view compatibility

(8.0; 8.1)

Rails removed `Rails::ConsoleMethods` as a console extension point and the `rails/console/app` and `rails/console/helpers` requires in 8.0. Requiring `rails/console/methods` was deprecated in 8.0; remove that require in 8.1.

Code statistics extensions should use `Rails::CodeStatistics.register_directory` and `bin/rails stats` in place of modifying `STATS_DIRECTORIES` and running `bin/rake stats` (8.0). Remove references to `STATS_DIRECTORIES` and invocations of `bin/rake stats` in 8.1.

Drawing multiple paths in one route declaration was deprecated in 8.0; replace such declarations with separate declarations in 8.1. For URL-based `form_with` calls, omit `model:`, and omit content for void tags such as `tag.br`: 8.0 removed support for explicit `model: nil` and content on void elements.

Remove the Azure Active Storage service in 8.1.

### Rails UJS removal

(7.2)

Action View removed the deprecated `@rails/ujs` in favor of Turbo.

### Action Mailer compatibility

(7.2)

Rails removed `config.action_mailer.preview_path` and support for passing mailer parameters through `args:` in `assert_enqueued_email_with`.

### Cache store compatibility

(7.2)

Rails dropped support for `config.active_support.cache_format_version = 6.1` and the cache store options `:pool_size` and `:pool_timeout`. `MemCacheStore` no longer accepts a preconstructed `Dalli::Client`.

## Active Support extensions and runtime behavior

### Explicit Active Support deprecators

(7.2)

Supply a deprecator to `deprecate`, `deprecate_constant`, deprecation proxy constructors, and deprecation test helpers such as `assert_deprecated`. Rails also removed class-level delegation on `ActiveSupport::Deprecation`.

### Active Support extension compatibility

(8.0)

Rails removed `ActiveSupport::ProxyObject` and support for an `@` prefix in `attr_internal_naming_format`. Pass a single message string to `ActiveSupport::Deprecation#warn`.

### Active Support time and extension changes

(8.1)

`to_time` preserves the receiver's time zone, and `config.active_support.to_time_preserves_timezone` is deprecated. Use subtraction to get the difference between two times, pass a duration to `Time#since`, and get `Benchmark.ms` from the `benchmark` gem. `String#mb_chars`, `ActiveSupport::Multibyte::Chars`, and `ActiveSupport::Configurable` are deprecated.

### Default regular expression timeout

(8.0)

Rails sets `Regexp.timeout` to one second by default. Check patterns that legitimately take longer against the new default.

## Formatting, JSON, and value conversions

### Scientific notation in number formatting

(7.2.3.1)

Active Support's number converters no longer parse strings in scientific notation as numbers. Pass values in decimal notation when formatting them.

### Larger storage units

(2026-09-rails-rails-release-notes)

Rails 8.1.4 extends `number_to_human_size` to petabytes, exabytes, and zettabytes.

### Updated time zone identifiers

(2026-09-rails-rails-release-notes)

`ActiveSupport::TimeZone` now maps to `Europe/Kyiv` and `Asia/Yangon` in place of `Europe/Kiev` and `Asia/Rangoon`, respectively.

### Parameterization without separators

(2026-09-rails-rails-release-notes)

`"Donald E. Knuth".parameterize(separator: nil)` returns `"donaldeknuth"`, the same result as with an empty separator.

### JSON compatibility

(2026-09-rails-rails-release-notes)

`ActiveSupport::JSON.decode` supports the `json` 3.0 gem. Encoding a hash again calls `to_s` on non-string keys, which restores the earlier string representation for time keys.

### Fractional duration conversions

(2026-09-rails-rails-release-notes)

`ActiveSupport::Duration#in_minutes` through `#in_years` preserve fractional seconds. For example, `90.5.seconds.in_minutes` returns about `1.5083333333333333`.

### Integer string casting limits

(2026-09-rails-rails-release-notes)

`ActiveModel::Type::Integer` considers only the first four times the integer type’s byte limit when casting a string. That means 16 bytes for a default integer and 32 bytes for a bigint.
