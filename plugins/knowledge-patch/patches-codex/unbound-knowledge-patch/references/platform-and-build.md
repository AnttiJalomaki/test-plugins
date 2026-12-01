# Platform and build behavior

## Build configuration and dependencies

### Build-time configuration paths

Unbound 0.11 moves the default file location to `/usr/local/etc/unbound`. In 1.0.1, set package defaults at configure time with `--with-conf-file`, `--with-pidfile`, `--with-run-dir`, and `--with-chroot-dir`. The example configuration and manual pages use the configured paths.

### Selecting the bundled ldns

Use `./configure --with-ldns-builtin` in 1.3.0 to force the bundled ldns and put its headers ahead of installed headers. Since 1.0.1, the bundled ldns build also receives configure flags such as `--disable-shared`.

### Fully static builds

Pass `--enable-fully-static` to `configure` to request a fully static build (1.9.6).

### Building only libunbound

`--with-libunbound-only` skips the daemon and command-line tools (1.4.18). Library-only builds can select NSS with `--with-nss` (1.4.18) or Nettle with `--with-nettle` (1.5.7).

### Redis backend build options

In 1.7.1, the Redis `cachedb` backend requires hiredis and both `--enable-cachedb` and `--with-libhiredis`. Starting in 1.7.2, `--with-libhiredis` also enables `cachedb`.

### OpenSSL build compatibility

**1.21.0.** Unbound builds with OpenSSL 3.0 or later configured with `OPENSSL_NO_DEPRECATED`. Dnstap and `unbound-dnstap-socket` also link in builds without OpenSSL.

### Build compatibility

**1.26.0.** This release fixes builds with OpenSSL 4.0.1 and builds that failed during compilation of the server cleanup code with OpenSSL 1.0.2 or earlier. QUIC configuration checks for the `ngtcp2_crypto_ossl` header and selects the available OpenSSL early-data API.

### GCC 15 builds

**1.23.0.** Unbound now builds with GCC 15 without the previous `-Wbuiltin-declaration-mismatch` error in `compat/malloc.c`.

### Reproducible build timestamps

**1.23.0.** Unbound now honors `SOURCE_DATE_EPOCH` in place of the current time for build timestamps. The variable is documented in `--help`.

### Syslog facility at build time

In 1.9.6, `--with-syslog-facility` can select a local facility from `LOCAL0` through `LOCAL7`. The default remains `LOG_DAEMON`.

### Experimental RSA/SHA-2 builds

Unbound 1.3.0 requires `./configure --enable-sha2` to enable experimental RSASHA256 and RSASHA512 support. Earlier builds could enable it automatically with SHA-256-capable OpenSSL and use draft code points 8 and 9 for RSASHA256 and 10 and 11 for RSASHA512.

### ECC-GOST12 contribution

**1.25.0.** The source distribution provides `contrib/gost12.patch` for ECC-GOST12 support under RFC 9558.

### QNX support

**1.25.0.** Unbound can now be built for QNX.

## Service integration and platform behavior

### Systemd sockets, ordering, and capabilities

Build with `--enable-systemd` and set `use-systemd: yes` to accept sockets from systemd (1.6.1). The source distribution supplies `contrib/unbound.socket` and `contrib/unbound.service`.

**1.21.0.** The contributed `unbound.service.in` and `unbound_portable.service.in` units now order startup after `network-online.target`.

**1.24.0.** The contributed `unbound.service` now pulls in `network-online.target` with `Wants=network-online.target`.

The contributed `unbound.service.in` and `unbound_portable.service.in` templates allow `CAP_NET_ADMIN` in 1.24.1.

### Windows startup and installation

Unbound 1.3.0 supplies a Windows installer and utilities to register and deregister `unbound.exe` with the Service Control Manager.

**1.21.0.** Windows builds now initialize the module stack at startup so the configured `module-config` takes effect.

**1.25.0.** Windows builds now skip loading `openssl.cnf` during OpenSSL initialization.

### Platform support fixes

**1.26.0.** The 64-bit Windows build fixes its `libssp` dependency, and Solaris 11.4 builds fix pthread detection. Randomness generation on macOS and iOS works under `chroot`.

### Syslog and PID files under chroot

In 1.1.0, the PID file can live outside the chroot, and `unbound -d` shows startup errors such as PID-file and fork failures that may be absent from the log. By 1.2.0, syslog works without a `/dev/log` socket inside the jail.

### IP sets and PF tables

Build with libmnl and `--enable-ipset` to use the IPSet module to add addresses resolved for a domain to an IP set (1.9.3). The distribution provides configuration details in `doc/README.ipset.md`.

**1.21.0.** The `ipset` feature can now populate PF tables on BSD.

### Executable IPsec hooks

**1.26.0.** Unbound now executes the `ipsecmod` hook directly. A script used as the hook must be executable and start with an interpreter line such as `#!/bin/sh`.

### Reuseport and source port selection

In 1.8.2, `so-reuseport: yes` can use `SO_REUSEPORT_LB` on FreeBSD 12. The FreeBSD default is `no` in that release, while Linux and DragonFlyBSD default to `yes`.

For deployments using `so-reuseport: yes`, 1.25.2 fixes a cache-poisoning risk by letting all workers select outbound UDP source ports from the full available pool for each interface (CVE-2026-50252).

## Embedding libunbound

### Event loop integration for libunbound

Configure with `--enable-event-api` to install `unbound-event.h` (1.4.22). The event API uses the caller's libevent event base for asynchronous resolution and returns the wire-format answer in a buffer.

### libunbound event contexts

**1.26.0.** The libunbound pipe functions return an error after an event base is set on the context.

### Asynchronous cancellation in libunbound

Since 1.3.0, `ub_cancel` can return an error if the async ID is unknown or its result has already been delivered. Be prepared for the callback to run as cancellation races with delivery.

### DNS over TLS in libunbound

In 1.9.0, call `ub_ctx_set_tls` to enable DNS over TLS for forwarders configured with `ub_ctx_set_fwd`.

### Rate limiting in libunbound results

Since 1.8.0, `ub_result.was_ratelimited` reports whether a query or subquery hit a domain recursion limit. The `ub_event_callback_type` signature also changes, so event API consumers must rebuild against the updated header.

### Unwanted replies in libunbound

On libunbound through 1.25.1, reaching a nonzero `unwanted-reply-threshold` can terminate the embedding process. Starting in 1.25.2, libunbound handles the threshold by flushing its cache, as the daemon does (CVE-2026-44621).

## Resolver module APIs and record types

### EDNS hooks for resolver modules

Since 1.6.0, C and Python resolver modules can register EDNS option codes and in-place callbacks to inspect or modify options on outgoing queries and replies, including cache hits, local answers, and SERVFAIL. In 1.8.0, the C and Python callback signatures change to expose `repinfo` (`comm_reply`) for client reply information before resolver modules run.

### Cache controls for resolver modules

The `module_qstate` flags `no_cache_lookup` and `no_cache_store` let a module independently bypass cache reads and suppress cache writes for a query (1.6.0).

### Python module query state

In 1.9.3, Python modules can keep per-query data in `qdata` and return `MODULE_RESTART_NEXT` to restart the modules that follow.

### Per-script Python module configuration

In 1.19.0, Python modules get the current script's filename from `mod_env` instead of the list of scripts in `config_file`. The configured listening and outgoing interfaces in `config_file` are exposed as lists of strings.

### RESINFO records

**1.23.0.** Unbound recognizes `RESINFO` (RR type 261, RFC 9606) and exposes it as `LDNS_RR_TYPE_RESINFO` with TXT-like data.
