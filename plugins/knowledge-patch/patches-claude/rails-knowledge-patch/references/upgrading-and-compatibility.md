# Upgrading and Compatibility

## Removed settings and interfaces

### Removed Action Dispatch settings (7.2)

Rails removed boolean values for `config.action_dispatch.show_exceptions` and removed the `config.action_dispatch.return_only_request_media_type_on_content_type` setting.

### Parameter equality and configuration removals (7.2; 8.0)

(7.2) Rails removed equality comparison between `ActionController::Parameters` and `Hash` and deprecated `config.action_controller.allow_deprecated_parameters_hash_equality`.

(8.0) Delete `config.read_encrypted_secrets`, `config.action_controller.allow_deprecated_parameters_hash_equality`, `config.active_record.commit_transaction_on_non_local_return`, and `config.active_job.use_big_decimal_serializer` from application configuration.

### Active Storage compatibility settings (7.2)

Rails removed `config.active_storage.replace_on_assign_to_many` and `config.active_storage.silence_invalid_content_types_warning`.

### Action Mailer compatibility (7.2)

Rails removed `config.action_mailer.preview_path` and support for passing mailer parameters through `args:` in `assert_enqueued_email_with`.

### Cache store compatibility (7.2)

Rails dropped support for `config.active_support.cache_format_version = 6.1` and the cache store options `:pool_size` and `:pool_timeout`. `MemCacheStore` no longer accepts a preconstructed `Dalli::Client`.

### Console, routing, views, and service compatibility (8.0; 8.1)

#### Console extensions and code statistics

In 8.0, Rails removed `Rails::ConsoleMethods` as a console extension point and the `rails/console/app` and `rails/console/helpers` requires. Requiring `rails/console/methods` is deprecated in 8.0; remove that require in 8.1. Code statistics extensions should use `Rails::CodeStatistics.register_directory` and `bin/rails stats` in place of modifying `STATS_DIRECTORIES` and running `bin/rake stats`. In 8.1, remove invocations of `bin/rake stats` and references to `STATS_DIRECTORIES`.

#### Route declarations and view arguments

Drawing multiple paths in one route declaration is deprecated in 8.0. In 8.1, replace route declarations that map one declaration to multiple paths with separate declarations. In 8.0, omit `model:` for URL-based `form_with` calls, and omit content for void tags such as `tag.br`: Rails removed support for explicit `model: nil` and content on void elements.

#### Azure storage service

In 8.1, remove the Azure Active Storage service.

### Generator database choices (7.2)

The `rails new` and `rails db:system:change` commands dropped support for `oracle`, `sqlserver`, and JRuby-specific database adapters.

## Active Support extensions and runtime behavior

### Explicit Active Support deprecators (7.2)

Supply a deprecator to `deprecate`, `deprecate_constant`, deprecation proxy constructors, and deprecation test helpers such as `assert_deprecated`. Rails also removed class-level delegation on `ActiveSupport::Deprecation`.

### Active Support extension compatibility (8.0)

Rails removed `ActiveSupport::ProxyObject` and support for an `@` prefix in `attr_internal_naming_format`. Pass a single message string to `ActiveSupport::Deprecation#warn`.

### Active Support time and extension changes (8.1)

`to_time` preserves the receiver's time zone, and `config.active_support.to_time_preserves_timezone` is deprecated. Use subtraction to get the difference between two times, pass a duration to `Time#since`, and get `Benchmark.ms` from the `benchmark` gem. `String#mb_chars`, `ActiveSupport::Multibyte::Chars`, and `ActiveSupport::Configurable` are deprecated.

### Default regular expression timeout (8.0)

Rails sets `Regexp.timeout` to one second by default. Check patterns that legitimately take longer against the new default.

## Formatting, time, strings, and JSON

### Scientific notation in number formatting (7.2.3.1)

Active Support's number converters no longer parse strings in scientific notation as numbers. Pass values in decimal notation when formatting them.

### Larger storage units (2026-09-rails-rails-release-notes)

Rails 8.1.4 extends `number_to_human_size` to petabytes, exabytes, and zettabytes.

### Updated time zone identifiers (2026-09-rails-rails-release-notes)

`ActiveSupport::TimeZone` now maps to `Europe/Kyiv` and `Asia/Yangon` in place of `Europe/Kiev` and `Asia/Rangoon`, respectively.

### Parameterization without separators (2026-09-rails-rails-release-notes)

`"Donald E. Knuth".parameterize(separator: nil)` returns `"donaldeknuth"`, the same result as with an empty separator.

### JSON compatibility (2026-09-rails-rails-release-notes)

`ActiveSupport::JSON.decode` supports the `json` 3.0 gem. Encoding a hash again calls `to_s` on non-string keys, which restores the earlier string representation for time keys.

### Fractional duration conversions (2026-09-rails-rails-release-notes)

`ActiveSupport::Duration#in_minutes` through `#in_years` preserve fractional seconds. For example, `90.5.seconds.in_minutes` returns about `1.5083333333333333`.
