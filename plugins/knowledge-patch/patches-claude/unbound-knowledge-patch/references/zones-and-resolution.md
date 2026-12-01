# Zones and Resolution

Parenthetical batch identifiers attribute guidance to its source; explicit versions in the text retain their stated scope.

## Forwarders, stubs, and glue

### Address caching for named forwarders (batch 1.21.0)

With a nonzero `target-fetch-policy`, Unbound now fetches addresses for `forward-host` entries and uses the cached addresses for forwarding.

### Auth zones in forwarder checks (batch 1.23.0)

Unbound now takes configured `auth-zone` entries into account when checking for forwarders.

### Stub and forward-zone dependency warnings (batch 1.24.0)

Version 1.24.2 warns when a nameserver hostname in a stub or forward zone could create a circular lookup dependency, such as when resolving the hostname requires querying that same zone.

### Changing forward and stub zones at runtime

Starting in 1.4.17, `unbound-control` supports `forward_add`, `forward_remove`, `stub_add`, and `stub_remove` for updating live zones and their `domain-insecure` entries. Since 1.5.0, `list_forwards` and `list_stubs` annotate insecure entries with `+i`.

### Changing root forwarders at runtime

In 1.3.0, `unbound-control forward 192.0.2.53` changes the active root forwarders without a reload. Use `unbound-control status` to see whether root forwarding is active.

### Stub-zone priming

Unbound 1.1.0 adds `stub-prime`. Disable priming to keep using the configured stub endpoints directly, for example when a local authoritative server listens on a nonstandard port.

```conf
stub-zone:
    name: "example.net."
    stub-addr: 127.0.0.1@5353
    stub-prime: no
```

### NXDOMAIN above configured zones

With `harden-below-nxdomain` enabled, 1.25.2 preserves lookups through a configured stub or forward zone when a public ancestor has a cached DNSSEC-secure NXDOMAIN. This matters for private zones nested under signed public names (CVE-2026-44687).

### Missing AAAA glue lookups (batch 1.22.0)

Unbound now applies `harden-unverified-glue` to the lookups it uses to fill in missing AAAA glue.

### Out-of-zone glue

In 1.22.0, `harden-unverified-glue: yes` makes Unbound resolve nameserver addresses in unverified out-of-zone glue. It can still use the original addresses as a last resort if no other glue works.

## Local records and views

### Dynamically added NXDOMAIN zones (batch 1.21.0)

Adding an `always_nxdomain` zone through `unbound-control local_zone` now finds its parent zone correctly, fixing intermittent failures to block queries.

### Default local zones (batch 1.23.0)

Unbound now serves `resolver.arpa` and `service.arpa` locally by default. Check configurations that previously relied on upstream resolution for these names.

### DS queries in refused local zones (batch 1.25.0)

A local zone of type `always_refuse` now also refuses DS queries.

### Removing individual local records (batch 1.26.0)

Pass a complete resource record to `unbound-control local_data_remove` to remove that record. Passing just the owner name removes all its local records.

```sh
unbound-control local_data_remove "host.example. 300 IN A 192.0.2.10"
```

### Address-family blocking with local zones (batch 1.26.0)

The new `block_aaaa` local-zone type suppresses AAAA lookups, as `block_a` does for A. The `block_a_wdata` and `block_aaaa_wdata` variants serve matching `local-data` first, block the selected type when no local answer exists, and resolve other types recursively.

```conf
server:
    local-zone: "example.net." block_aaaa_wdata
    local-data: "v6.example.net. 300 IN AAAA 2001:db8::10"
```

### Bulk updates to view data

Use `unbound-control view_local_datas office < records.txt` to add local records to a view in bulk (1.8.2). Use `view_local_datas_remove` for bulk removal (1.10.0).

### Returning a view's zone to global data

Inside a view, use `local-zone: "example.net." noview` to consult the global local zones for that domain (1.7.0). As of 1.8.0, a transparent local zone in a view with `view-first` also falls through to global local-zone data when the view has no answer.

### Default local zones in dynamically populated views

In 1.25.2, `unbound-control view_local_data` and `view_local_datas` install the built-in local zones when they first initialize a view's local data. Names such as `localhost.`, `.onion`, and private reverse zones stay local for clients in that view (CVE-2026-55708).

## Auth-zone files and transfer lifecycle

### Local root zone for recursion

An `auth-zone` can provide a local copy of the root to the iterator (1.7.0). Set `for-downstream: no` if clients should continue to receive recursive service and `fallback-enabled: yes` to allow normal resolution if the local zone cannot answer.

```conf
auth-zone:
    name: "."
    for-downstream: no
    for-upstream: yes
    fallback-enabled: yes
    zonefile: "root.zone"
```

### Auth-zone status (batch 1.24.0)

Unbound adds status reporting for `auth-zone` entries. It sets the zone acquisition timestamp after reading the zone file.

### Auth-zone load failures (batch 1.26.0)

Unbound starts even if a secondary auth-zone file fails to load, clears the partial zone data, and continues trying to fetch updates. A missing file for a zonefile-only auth zone logs a startup warning, and a failed `unbound-control auth_zone_reload` stops answers from the affected zone.

### Auth-zone and RPZ zone-file boundaries (batch 1.26.0)

Secondary zone files now reject `$INCLUDE`. Auth-zone and RPZ loads discard records outside the zone apex.

### Auth-zone file parsing and checks (batch 1.26.0)

HTTP-downloaded zone content follows the same quoting and escaping rules as local zone files, and zone-file reads accept SVCB records in generic RR format. `unbound-checkconf` checks whether an auth-zone download would overwrite another file with the same name.

### Root origin in HTTP-downloaded auth zones (batch 1.24.0)

In 1.24.1, an `auth-zone` zone file downloaded over HTTP can use the root label (`$ORIGIN .`).

### Zone files downloaded after startup

Since 1.10.0, `unbound-checkconf` accepts absent `auth-zone` and `rpz` zone files so that a configuration can pass validation before its first download.

### Expired authoritative zones

In 1.8.2, an expired `auth-zone` returns `SERVFAIL` or falls back to resolution when `fallback-enabled: yes` is set.

### Authoritative zone refresh on demand

`unbound-control auth_zone_transfer example.net.` probes the configured transfer sources and fetches the zone if a newer version is available (1.8.0). Use it to check for an update without waiting for the next scheduled refresh.

### Zone transfer limits (batch 1.26.0)

`max-transfer-size` and `max-transfer-time` cap the volume and duration of auth-zone and RPZ transfers. Both limits are disabled by default.

### Zone transfer sources and notifications (batch 1.26.0)

Auth-zone transfer primary hostnames can resolve through CNAMEs. Configured `allow-notify` addresses and networks are active at startup for auth zones and RPZ zones.

### Hostnames in `allow-notify` (batch 1.25.0)

Unbound uses the IPv4 and IPv6 lookup results for hostnames in `allow-notify`. It also performs these lookups for zones whose transfer sources are URLs only.

### Periodic full RPZ transfers (batch 1.26.0)

RPZ zones periodically perform a full transfer after a series of incremental transfers.

### User-Agent for HTTP zone downloads

Since 1.13.2, `http-user-agent` sets the User-Agent for HTTP zone downloads and `hide-http-user-agent: yes` suppresses the header.

### Zone transfers over TLS

In 1.9.2, append a TLS authentication name to the transfer source's IP address to fetch AXFR or IXFR over TLS.

```conf
auth-zone:
    name: "example.net."
    master: 192.0.2.53#primary.example.net
```

### DNSSEC checks for zone transfer primaries

In 1.25.2, `auth-zone` and `rpz` transfers skip configured primary hostnames whose address lookup is DNSSEC-bogus (CVE-2026-50248).

## ZONEMD verification

### ZONEMD verification for transferred zones

Enable `zonemd-check: yes` in an `auth-zone:` block to verify the RFC 8976 digest and use DNSSEC when available (1.13.2). Set `zonemd-reject-absence: yes` to require a ZONEMD record. `zonemd-permissive-mode` logs verification failures and allows the load to proceed.

```conf
auth-zone:
    name: "example.net."
    primary: 192.0.2.53
    zonemd-check: yes
    zonemd-reject-absence: yes
```

### ZONEMD verification (batch 2026-09-nlnetlabs-unbound-release-notes)

Unbound 1.26.1 closes a window in which zone data could bypass verification with `zonemd-check` enabled (CVE-2026-77955).

## DNS64 and NAT64

### Outbound NAT64

In 1.18.0, `do-nat64: yes` lets Unbound reach IPv4 nameservers through a NAT64 network by synthesizing IPv6 addresses for its own upstream connections.

### NAT64 infrastructure cache (batch 1.24.0)

Version 1.24.2 tracks NAT64-synthesized nameserver addresses correctly in the infrastructure cache.

### NAT64 retry filtering (batch 1.25.0)

`do-not-query-address` exclusions also apply during retries with `do-nat64` enabled.

### DNS64 override for existing AAAA records

In 1.8.0, `dns64-ignore-aaaa: example.net.` tells DNS64 to synthesize from A records for the configured domain even when AAAA records exist.

### DNS64 fallback to AAAA

In 1.19.0, DNS64 falls back to the original AAAA resolution when it finds no A record for synthesis.

### DNS64 validation and policy (batch 1.26.0)

With DNSSEC enabled, DNS64 checks validation of the AAAA lookup before synthesizing an answer. Synthesis uses the A records after `respip` rewrites and honors RPZ passthrough rules.

### DNS64 caching (batch 1.26.0)

DNS64 honors `forward-no-cache` and `stub-no-cache`. With `subnetcache` enabled, DNS64 keeps ECS-scoped answers out of the global cache.

## Aliases, record types, and error responses

### DNAME response acceptance (batch 1.25.0)

Only in-zone DNAME records are eligible for CNAME synthesis. Unbound accepts an upstream `YXDOMAIN` response only when it contains a DNAME record.

### RESINFO records (batch 1.23.0)

Unbound recognizes `RESINFO` (RR type 261, RFC 9606) and exposes it as `LDNS_RR_TYPE_RESINFO` with TXT-like data.

### DNS error replies (batch 1.25.0)

Some query errors that previously caused a silent drop now receive DNS error replies with reflected query data omitted. Unbound also clears reflected EDNS extended RCODE values after CHAOS-class queries.
