# Extensions, System APIs, and Builds

## Security releases and extension builds

### Security patch upgrades (8.2.33-8.5.9-security)

Upgrade PHP 8.2, 8.3, 8.4, and 8.5 deployments to their respective security releases, 8.2.33, 8.3.33, 8.4.24, and 8.5.9. PHP 8.5.9 fixes a BCMath out-of-bounds write (CVE-2026-17544, GHSA-x692-q9x7-8c3f).

### ODBC build requirements (8.5-migration)

ODBC now requires at least ODBC 3.5 functionality and removes the `ODBCVER` build controls and driver-specific configure flags, with DB2 as the exception to the driver flag removal. On non-Windows systems, use a driver manager such as iODBC or unixODBC.

### Oracle Client build requirement

Building OCI8 in PHP 8.2 requires Oracle Client libraries 11.2 or newer.

### Minimum libcurl version

PHP 8.4 requires libcurl 7.61.0 or later to build the cURL extension.

### Intl build dependencies (2026-11-php-release-notes)

Building Intl no longer requires the ICU IO library.

## OPcache, execution timers, and INI configuration

### Built-in OPcache (8.5-migration)

OPcache is built into and loaded by PHP. Remove `--enable-opcache` and `--disable-opcache` from build scripts and remove the `zend_extension` line loading `opcache.so` or `php_opcache.dll` from INI files. Control caching with `opcache.enable` and `opcache.enable_cli`.

### Read-only OPcache file cache

PHP 8.5 adds `opcache.file_cache_read_only`. Set it to `1` when deploying with a prebuilt file cache that PHP should only read.

### OPcache preloading from CLI and phpdbg

PHP 8.3 makes `opcache.preload_user` optional in CLI and phpdbg. A CLI preload script can run under the account that started PHP without setting a separate preload user.

### Optional execution timers on older Linux ZTS builds

PHP 8.1.18 and 8.2.5 add optional `max_execution_time` support for Linux ZTS builds. Configure those builds with `--enable-zend-max-execution-timers` to enable it.

### Execution timers on thread-safe Linux builds

PHP 8.3 enables Zend Max Execution Timers by default for Linux ZTS builds. Build scripts for those targets can omit `--enable-zend-max-execution-timers` when they want the default.

### Runtime open_basedir paths

PHP 8.3 resolves `open_basedir` paths when the setting is updated and disallows `..` path components in runtime updates. Pass a resolved absolute directory to `ini_set('open_basedir', $directory)` when narrowing the allowed paths.

### Typed INI parsing

In PHP 8.3, `parse_ini_string()` with `INI_SCANNER_TYPED` preserves the formatting of unquoted strings that start with digits. For example, `code = 00123abc` retains its leading zeroes.

### Built-in INI defaults (2026-11-php-release-notes)

`ini_get_all()` now includes the built-in default value in its detailed output.

### Error log permissions

PHP 8.2 adds the `error_log_mode` INI setting for newly created error log files. For example, set `error_log_mode = 0600` to give only the owner read and write access.

## CLI, development server, and source tests

### Non-CLI argument variables (8.5-migration)

Deriving `$_SERVER['argc']` and `$_SERVER['argv']` from the query string in non-CLI SAPIs is deprecated. Set `register_argc_argv=0` for web SAPIs and read the validated request data from `$_GET` or `$_SERVER['QUERY_STRING']`.

### Zend extension command-line loading

PHP 8.5 removes the `-z` flag from CLI and CGI. Load external Zend extensions with `zend_extension` in INI configuration.

### CLI configuration differences

Run `php --ini=diff` in PHP 8.5 to list settings whose effective values differ from their built-in defaults.

### Readline history path (8.4.0)

Set `PHP_HISTFILE` to change the interactive shell's history file, as in `PHP_HISTFILE=./repl-history php -a`.

### Static files in the CLI web server

In PHP 8.2, the built-in server omits the body for `HEAD` requests to static files and returns HTTP 405 for `DELETE`, `PUT`, and `PATCH` requests to those files.

### Ephemeral ports for the CLI web server

Starting in PHP 8.0, `php -S localhost:0` lets the OS select a free port for the built-in server.

### CLI development server request bodies (2026-11-php-release-notes)

The built-in web server now supports `Expect: 100-continue` flow control.

### PHP source test runner (2026-11-php-release-notes)

`run-tests.php` now runs in parallel by default with up to 10 automatically detected workers. Run `php run-tests.php -j1` for sequential execution.

## FPM configuration and observability

### FPM access log length

PHP 8.5 applies FPM's `log_limit` to access log lines. Set `log_limit = 4096` in the global FPM configuration for longer entries.

### FPM event handling on Solaris and illumos

The PHP 8.4 FPM release retires `/dev/poll` as an `events.mechanism` option. Update configurations that select that mechanism.

### FPM status listener configuration

In PHP 8.3, the pool behind `pm.status_listen` inherits `php_value` and `php_admin_value` settings from its main pool. PHP 8.2.21 and 8.3.9 also fix the status pool's handling of `ping.path` and `ping.response`.

### Linux FPM listen backlog

PHP 8.2 changes the Linux FPM default for `listen.backlog` to `-1`. Set a positive backlog explicitly if the pool requires a fixed value.

### FPM routing table on FreeBSD

PHP 8.2 adds `listen.setfib` for selecting the FreeBSD routing table of an FPM pool's listening socket, as in `listen.setfib = 1`.

### Omitting paths from the FPM access log

PHP 8.2 adds `access.suppress_path` to omit matching requests from a pool's access log. For example, use `access.suppress_path[] = /ping` for the health check path.

### OpenMetrics from FPM

PHP 8.1 adds an OpenMetrics status format. With `pm.status_path = /status` configured and exposed to the scraper, request `/status?openmetrics`.

### FPM dynamic worker spawning

PHP 8.1 adds `pm.max_spawn_rate` for pools with `pm = dynamic`. Set it to limit how many child processes the pool can spawn in one step.

## Process control and FFI

### PCNTL signal masks and waits (8.4-migration)

`pcntl_sigprocmask()`, `pcntl_sigwaitinfo()`, and `pcntl_sigtimedwait()` now consistently return `false` on operation failure, throw `TypeError` for non-integer signal entries, and throw `ValueError` for invalid signal numbers or empty signal lists, except that an empty list is valid with `SIG_SETMASK`. `pcntl_sigprocmask()` also rejects modes other than `SIG_BLOCK`, `SIG_UNBLOCK`, and `SIG_SETMASK`, and `pcntl_sigtimedwait()` rejects negative seconds, nanoseconds outside 0–1,000,000,000, and a timeout with both components zero.

### PCNTL execution arguments (2026-11-php-release-notes)

`pcntl_exec()` throws `ValueError` when `$args` is not a list array. Supply arguments in sequential numeric order.

### Assigning FFI struct and union fields

PHP 8.3 allows a compatible `FFI\CData` value to be assigned to a C struct or union field. For example, `$container->item = $item` can assign a C struct value to a field of that struct type.

## LDAP connections and trust

### LDAP wallet and synchronous extended operations (8.4-migration)

Passing more than two arguments to `ldap_connect()` is deprecated. Use `ldap_connect_wallet()` for those calls and `ldap_exop_sync()` for calls that pass more than four arguments to `ldap_exop()`.

### LDAP wallet connections (8.5-migration)

Oracle wallet connections through `ldap_connect_wallet()` or the wallet overload of `ldap_connect()` are deprecated, along with the associated `GSLC_SSL_*` constants.

### Global LDAP options

In PHP 8.5, pass `null` as the connection to read a global LDAP option, as in `ldap_get_option(null, LDAP_OPT_PROTOCOL_VERSION, $version)`.

### LDAP trust configuration

PHP 8.3.22 restores `ldap_start_tls()` handling of `TLS_CACERT` from `ldaprc`. Deployments using this file can keep the CA path there.

## Dates, durations, and GMP

### ISO 8601 date periods (8.4-migration)

The ISO 8601 string overload of the `DatePeriod` constructor is deprecated. Use the named factory.

```php
$period = DatePeriod::createFromISO8601String('R3/2024-11-21T00:00:00Z/P1D');
```

### ISO week dates with idate

PHP 8.2 lets `idate('N', $timestamp)` return the ISO weekday and `idate('o', $timestamp)` return the ISO week-numbering year.

### Time durations (2026-11-php-release-notes)

The Date extension adds `Time\Duration` for representing durations.

### Previous prime with GMP (2026-11-php-release-notes)

`gmp_prevprime()` finds the previous prime and accepts an optional `$definitely_prime` output argument to report whether the result is definitely prime.

### GMP shift and power operands (2026-11-php-release-notes)

GMP power and shift operations now reject GMP right operands outside the `unsigned long` range. Converting a fractional float operand to an integer for these operations is deprecated.

## SNMP configuration

### SNMPv3 privacy protocols (2026-11-php-release-notes)

SNMPv3 accepts AES192, AES192C, AES256, and AES256C when the underlying library supports them.

### SNMP MIB and output options (2026-11-php-release-notes)

Use `snmp_init_mib()` to reset the MIB tree. Use `snmp_set_mib_option()`, `snmp_set_output_option()`, and `snmp_set_string_output_format()` for parsing and output controls, or `SNMP::setOidOutputFormat()` and `SNMP::setStringOutputFormat()` for formatting on an SNMP instance.
