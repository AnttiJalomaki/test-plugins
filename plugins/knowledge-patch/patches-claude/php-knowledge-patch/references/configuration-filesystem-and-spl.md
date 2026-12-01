# Configuration, Filesystem, and SPL

Select guidance by topic; release attributions identify when each change applies.

## Security updates

### Security patch upgrades (8.2.33-8.5.9-security)

Upgrade PHP 8.2, 8.3, 8.4, and 8.5 deployments to their respective security releases, 8.2.33, 8.3.33, 8.4.24, and 8.5.9. PHP 8.5.9 fixes a BCMath out-of-bounds write (CVE-2026-17544, GHSA-x692-q9x7-8c3f).

## Build and execution settings

### Built-in OPcache (8.5-migration)

OPcache is built into and loaded by PHP. Remove `--enable-opcache` and `--disable-opcache` from build scripts and remove the `zend_extension` line loading `opcache.so` or `php_opcache.dll` from INI files. Control caching with `opcache.enable` and `opcache.enable_cli`.

### Zend extension command-line loading

PHP 8.5 removes the `-z` flag from CLI and CGI. Load external Zend extensions with `zend_extension` in INI configuration.

### Optional execution timers on older Linux ZTS builds

PHP 8.1.18 and 8.2.5 add optional `max_execution_time` support for Linux ZTS builds. Configure those builds with `--enable-zend-max-execution-timers` to enable it.

### Execution timers on thread-safe Linux builds

PHP 8.3 enables Zend Max Execution Timers by default for Linux ZTS builds. Build scripts for those targets can omit `--enable-zend-max-execution-timers` when they want the default.

### OPcache preloading from CLI and phpdbg

PHP 8.3 makes `opcache.preload_user` optional in CLI and phpdbg. A CLI preload script can run under the account that started PHP without setting a separate preload user.

### Read-only OPcache file cache

PHP 8.5 adds `opcache.file_cache_read_only`. Set it to `1` when deploying with a prebuilt file cache that PHP should only read.

## INI, CLI, and diagnostics

### Non-CLI argument variables (8.5-migration)

Deriving `$_SERVER['argc']` and `$_SERVER['argv']` from the query string in non-CLI SAPIs is deprecated. Set `register_argc_argv=0` for web SAPIs and read the validated request data from `$_GET` or `$_SERVER['QUERY_STRING']`.

### CLI configuration differences

Run `php --ini=diff` in PHP 8.5 to list settings whose effective values differ from their built-in defaults.

### Built-in INI defaults (2026-11-php-release-notes)

`ini_get_all()` now includes the built-in default value in its detailed output.

### Typed INI parsing

In PHP 8.3, `parse_ini_string()` with `INI_SCANNER_TYPED` preserves the formatting of unquoted strings that start with digits. For example, `code = 00123abc` retains its leading zeroes.

### Readline history path (8.4.0)

Set `PHP_HISTFILE` to change the interactive shell's history file, as in `PHP_HISTFILE=./repl-history php -a`.

### Error log permissions

PHP 8.2 adds the `error_log_mode` INI setting for newly created error log files. For example, set `error_log_mode = 0600` to give only the owner read and write access.

### PHP source test runner (2026-11-php-release-notes)

`run-tests.php` now runs in parallel by default with up to 10 automatically detected workers. Run `php run-tests.php -j1` for sequential execution.

### Static files in the CLI web server

In PHP 8.2, the built-in server omits the body for `HEAD` requests to static files and returns HTTP 405 for `DELETE`, `PUT`, and `PATCH` requests to those files.

### Ephemeral ports for the CLI web server

Starting in PHP 8.0, `php -S localhost:0` lets the OS select a free port for the built-in server.

### CLI development server request bodies (2026-11-php-release-notes)

The built-in web server now supports `Expect: 100-continue` flow control.

## FPM configuration and observability

### FPM event handling on Solaris and illumos

The PHP 8.4 FPM release retires `/dev/poll` as an `events.mechanism` option. Update configurations that select that mechanism.

### Linux FPM listen backlog

PHP 8.2 changes the Linux FPM default for `listen.backlog` to `-1`. Set a positive backlog explicitly if the pool requires a fixed value.

### FPM routing table on FreeBSD

PHP 8.2 adds `listen.setfib` for selecting the FreeBSD routing table of an FPM pool's listening socket, as in `listen.setfib = 1`.

### FPM status listener configuration

In PHP 8.3, the pool behind `pm.status_listen` inherits `php_value` and `php_admin_value` settings from its main pool. PHP 8.2.21 and 8.3.9 also fix the status pool's handling of `ping.path` and `ping.response`.

### FPM access log length

PHP 8.5 applies FPM's `log_limit` to access log lines. Set `log_limit = 4096` in the global FPM configuration for longer entries.

### Omitting paths from the FPM access log

PHP 8.2 adds `access.suppress_path` to omit matching requests from a pool's access log. For example, use `access.suppress_path[] = /ping` for the health check path.

### OpenMetrics from FPM

PHP 8.1 adds an OpenMetrics status format. With `pm.status_path = /status` configured and exposed to the scraper, request `/status?openmetrics`.

### FPM dynamic worker spawning

PHP 8.1 adds `pm.max_spawn_rate` for pools with `pm = dynamic`. Set it to limit how many child processes the pool can spawn in one step.

## Sessions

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

## Files, directories, and path validation

### Temporary filenames (8.4-migration)

Files created by `tempnam()` and uploaded files have names that are 13 bytes longer. The total length still depends on the platform.

### Explicit directory handles

PHP 8.5 deprecates passing `null` to `readdir()`, `rewinddir()`, and `closedir()` to use the last directory opened. Pass the handle returned by `opendir()` to each call.

### Runtime open_basedir paths

PHP 8.3 resolves `open_basedir` paths when the setting is updated and disallows `..` path components in runtime updates. Pass a resolved absolute directory to `ini_set('open_basedir', $directory)` when narrowing the allowed paths.

### NUL bytes in path and environment arguments (2026-11-php-release-notes)

Filesystem metadata and path predicates such as `stat()`, `filesize()`, and `is_file()` now throw `ValueError` for filenames containing NUL bytes. The same applies to the first argument of `getenv()` and `putenv()` and the working directory argument to `proc_open()`.

## CSV, SPL, and iterators

### SplFileObject CSV escapes (8.4-migration)

When calling `SplFileObject::setCsvControl()`, `fputcsv()`, or `fgetcsv()`, relying on the built-in escape default is deprecated. An escape supplied through `setCsvControl()` can still serve as the default for subsequent reads and writes.

### SplFileObject CSV deprecations (2026-11-php-release-notes)

`SplFileObject::fgetcsv()`, `fputcsv()`, `setCsvControl()`, and `getCsvControl()` are deprecated. Use the standalone CSV functions with an open stream for CSV reads and writes.

### CSV string parsing (8.4-migration)

`str_getcsv()` now throws `ValueError` unless the separator and enclosure are one byte each and the escape is either one byte or an empty string.

### Unregistering all autoloaders (8.5-migration)

Passing `'spl_autoload_call'` to `spl_autoload_unregister()` to clear the entire stack is deprecated. Iterate over `spl_autoload_functions()` and unregister each returned callable.

### Object-backed SPL containers (8.5-migration)

Using an object as the backing storage for `ArrayObject` or `ArrayIterator` is deprecated. `ArrayObject` now rejects enum cases.

### SplObjectStorage method deprecations

PHP 8.5 deprecates `SplObjectStorage::contains()`, `attach()`, and `detach()`. Use `offsetExists()`, `offsetSet()`, and `offsetUnset()` respectively.

### ArrayIterator method deprecations (2026-11-php-release-notes)

`ArrayIterator` deprecates `getFlags()`, `setFlags()`, `asort()`, `ksort()`, `uasort()`, `uksort()`, `natsort()`, `natcasesort()`, `serialize()`, and `unserialize()`.

### SPL inspection functions (2026-11-php-release-notes)

`spl_classes()` and `spl_object_hash()` are deprecated. Migrate to `(new ReflectionExtension('SPL'))->getClassNames()` for class names and `spl_object_id($object)` for object identity.

### Arrays as iterator inputs

In PHP 8.2, `iterator_to_array()` and `iterator_count()` accept any `iterable`, so callers can pass an array directly.

## Streams and compression

### Stream context option arrays (8.4-migration)

The two-argument form of `stream_context_set_option()` is deprecated. Pass the context and options array to `stream_context_set_options()`.

### Stream filter bucket objects (8.4-migration)

`stream_bucket_make_writeable()` and `stream_bucket_new()` now return `StreamBucket` objects. Update type declarations and checks that expect `stdClass`.

### Boolean gzip include-path arguments

In PHP 8.5, the `use_include_path` argument to `gzfile()`, `gzopen()`, and `readgzfile()` is a boolean. Pass `true` or `false` in strictly typed code.

### Compression option arrays (2026-11-php-release-notes)

Object options for bzip2 and zlib stream filters and for `deflate_init()` and `inflate_init()` are deprecated. Pass arrays, with integer values for deflate's `level`, `memory`, `window`, and `strategy` and inflate's `window` when set.

### Stream filter counts (2026-11-php-release-notes)

Using more than 16 filters in a `php://filter` URL is deprecated unless the filter limit is configured. For example, create the context with `stream_context_create(['filter' => ['max_filter_count' => 24]])`.

### Stream error handling (2026-11-php-release-notes)

Configure the stream context options `error_mode`, `error_store`, and `error_handler` to control stream errors. The API adds `StreamError`, `StreamException`, the enums `StreamErrorMode`, `StreamErrorStore`, and `StreamErrorCode`, and the functions `stream_last_errors()` and `stream_clear_errors()`.

### Selecting filtered streams (2026-11-php-release-notes)

Filtered streams can now be passed to `stream_select()` when the underlying stream can supply a file descriptor.

### Zlib stream locking (8.5.0)

`flock()` can now lock zlib streams.

## Archives

### Phar archive detection (2026-11-php-release-notes)

An included path must have an actual `.phar` filename extension for automatic Phar detection. A directory name or a non-extension occurrence of `.phar` in the path no longer triggers detection.

### ZIP archive serialization (2026-11-php-release-notes)

`serialize()` and `unserialize()` now throw for `ZipArchive` instances unless a subclass provides the corresponding `__serialize()` or `__unserialize()` override.

### ZIP build requirements (2026-11-php-release-notes)

Build the ZIP extension with libzip 1.0.0 or later, excluding 1.12.0. Windows configuration also rejects libzip 1.3.1 and 1.7.0.

### ZIP extension on Windows

PHP 8.2 builds ZIP as a DLL by default on Windows. Enable it with `extension=zip` in `php.ini` if the installation needs ZIP support.

### Truncated ZIP error (8.4.0)

With libzip 1.11 or later, `ZipArchive::ER_TRUNCATED_ZIP` identifies a truncated ZIP archive.

### In-memory ZIP archives (2026-11-php-release-notes)

Use `ZipArchive::openString()` to open an archive from bytes held in a string.

### Seeking within ZIP entry streams

With libzip 1.9.1 or later, PHP 8.2 supports `fseek()` on ZIP entry streams when the entry permits seeking.

### ZIP options when adding matching files

PHP 8.0 lets `ZipArchive::addGlob()` and `addPattern()` take compression, encryption, and entry flags in the options array. For example, use `$zip->addGlob('*.txt', 0, ['comp_method' => ZipArchive::CM_DEFLATE])` on an open archive.

### ZIP status after close

In PHP 8.0, `ZipArchive::$status`, `ZipArchive::$statusSys`, and `ZipArchive::getStatusString()` remain readable after `close()`, so they can be used to diagnose a close failure.

### Phar signing algorithms

PHP 8.1 uses SHA-256 as the default Phar signature algorithm. It also adds `Phar::OPENSSL_SHA256` and `Phar::OPENSSL_SHA512` for selecting an OpenSSL signature via `Phar::setSignatureAlgorithm()`.
