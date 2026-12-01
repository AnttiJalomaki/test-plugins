# Standard Library, Networking, and Packaging

## Security updates

### Bundled `resolv` security update

From `ruby-ruby-news-current`.

Upgrade the `resolv` gem bundled with Ruby to address CVE-2026-80212 and CVE-2026-80213.

### Ruby 4.0 DNS timeout fix

From `ruby-ruby-news-current`.

Ruby 4.0.5 fixes CVE-2026-46727, a use-after-free in the pthread-based `getaddrinfo` timeout handler. Upgrade Ruby 4.0 installations to 4.0.5 or later.

### Ruby 3.2 bundled `zlib` update

From `ruby-ruby-news-current`.

Ruby 3.2.11 includes an updated `zlib` gem that addresses CVE-2026-27820.

### Default `json` gem security update

From `2026-11-ruby-release-notes`.

Ruby 4.0.10 updates the default `json` gem from 2.18.0 to 2.18.3, which fixes CVE-2026-33210.

## Library loading and distribution

### Standard library packaging

Since 3.4.0.

`abbrev`, `base64`, `bigdecimal`, `csv`, `drb`, `getoptlong`, `mutex_m`, `nkf`, `observer`, `resolv-replace`, `rinda`, and `syslog` move from default gems to bundled gems. Declare the gems your application uses in its Gemfile when running under Bundler.

### Standard library gem dependencies

Since 4.0.0.

`ostruct`, `pstore`, `benchmark`, `logger`, `rdoc`, `win32ole`, `irb`, `reline`, `readline`, and `fiddle` move from default gems to bundled gems. Add the ones your application uses to its Gemfile under Bundler. `win32-registry` is now a default gem.

### Core `Pathname` and `Set`

Since 4.0.0.

`Pathname` and `Set` are available as core classes without a `require`. `Set#inspect` prints in the form `Set[1, 2, 3]`, and passing arguments to `Set#to_set` or `Enumerable#to_set` is deprecated.

### CGI and SortedSet loading

Since 4.0.0.

Ruby drops the default `cgi` gem and ships `cgi/escape` for the escaping and unescaping helpers. To use `SortedSet`, install the `sorted_set` gem and explicitly `require "sorted_set"`. The old `set/sorted_set.rb` path and autoload are removed.

### Windows SSPI library

Since 3.4.0.

`win32/sspi.rb` moved out of the Ruby repository to the `net-http-sspi` project.

### Default `strscan` activation

From `2026-11-ruby-release-notes`.

`require "strscan"` activates the gem again, allowing a newer installed version to be selected and avoiding a second load.

### Gem attestations and lockfile checksums

Since 3.4.0.

`gem push` accepts `--attestation` to store a build artifact signature with Sigstore. `bundle config set lockfile_checksums true` adds checksums to new lockfiles, and `bundle lock --add-checksums` adds them to an existing lockfile.

### Release tarball compatibility

From `2026-11-ruby-release-notes`.

Ruby 4.0.10 fixes a POSIX compatibility issue in the release tarballs, affecting installation and packaging tools that read them.

## Networking and URI parsing

### TCP fast fallback

Since 3.4.0.

`Socket.tcp`, `TCPSocket.new`, and `TCPSocket.open` use Happy Eyeballs v2 by default to race IPv6 and IPv4 connection attempts. Disable it for one call with `fast_fallback: false`, or process-wide with `Socket.tcp_fast_fallback = false` or `RUBY_TCP_NO_FAST_FALLBACK=1`.

### Local TCP binding with fast fallback

From `2026-11-ruby-release-notes`.

Specifying a local port disables TCP fast fallback. Ruby 4.0.10 also fixes an IPv4 local bind address on the fast-fallback path when a local port is omitted.

### TCP open deadlines

Since 4.0.0.

`Socket.tcp` and `TCPSocket.new` accept `open_timeout:` for the initial connection. `TCPSocket.new` raises `IO::TimeoutError` when the caller's timeout expires. OS-level timeouts and some `Socket.tcp` timeout paths can raise `Errno::ETIMEDOUT`.

### Socket resolution error codes

Since 3.4.0.

`Socket::ResolutionError#error_code` exposes the code for a name-resolution failure.

### Net::HTTP request content type

Since 4.0.0.

`Net::HTTP` removes the automatic `application/x-www-form-urlencoded` fallback for requests with a body. Set the `Content-Type` header explicitly if the server expects one.

### URI parser default

Since 3.4.0.

`URI` now parses with its RFC 3986 parser by default, changing behavior for code that depended on RFC 2396 parsing.

## Temporary files, time formatting, and timeouts

### Anonymous temporary files

Since 3.4.0.

Use `Tempfile.create(anonymous: true)` when only an open file handle is needed. Ruby removes the temporary file's directory entry immediately, so the caller can use the handle without later cleaning up a pathname.

### Time formatting and Windows zone names

Since 3.4.0.

`Time#xmlschema` and its `#iso8601` alias are available without `require "time"`. On Windows, `Time#zone` returns non-ASCII system timezone names in UTF-8.

### Negative timeouts

Since 3.4.0.

`Timeout.timeout` rejects negative durations.
