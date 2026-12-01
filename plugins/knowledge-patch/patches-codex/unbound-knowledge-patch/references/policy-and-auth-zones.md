# Policy and auth zones

## Local answers, views, and access controls

### Default local zones

**1.23.0.** Unbound now serves `resolver.arpa` and `service.arpa` locally by default. Check configurations that previously relied on upstream resolution for these names.

### Dynamically added NXDOMAIN zones

**1.21.0.** Adding an `always_nxdomain` zone through `unbound-control local_zone` now finds its parent zone correctly, fixing intermittent failures to block queries.

### DS queries in refused local zones

**1.25.0.** A local zone of type `always_refuse` now also refuses DS queries.

### Unused `nodefault` warning

**1.25.0.** `unbound-checkconf` now warns about unused `nodefault` local-zone entries.

### Address-family blocking with local zones

**1.26.0.** The new `block_aaaa` local-zone type suppresses AAAA lookups, as `block_a` does for A. The `block_a_wdata` and `block_aaaa_wdata` variants serve matching `local-data` first, block the selected type when no local answer exists, and resolve other types recursively.

```conf
server:
    local-zone: "example.net." block_aaaa_wdata
    local-data: "v6.example.net. 300 IN AAAA 2001:db8::10"
```

### Removing individual local records

**1.26.0.** Pass a complete resource record to `unbound-control local_data_remove` to remove that record. Passing just the owner name removes all its local records.

```sh
unbound-control local_data_remove "host.example. 300 IN A 192.0.2.10"
```

### Bulk updates to view data

Use `unbound-control view_local_datas office < records.txt` to add local records to a view in bulk (1.8.2). Use `view_local_datas_remove` for bulk removal (1.10.0).

### Returning a view's zone to global data

Inside a view, use `local-zone: "example.net." noview` to consult the global local zones for that domain (1.7.0). As of 1.8.0, a transparent local zone in a view with `view-first` also falls through to global local-zone data when the view has no answer.

### Default local zones in dynamically populated views

In 1.25.2, `unbound-control view_local_data` and `view_local_datas` install the built-in local zones when they first initialize a view's local data. Names such as `localhost.`, `.onion`, and private reverse zones stay local for clients in that view (CVE-2026-55708).

### ANY query refusal

With `deny-any: yes`, version 1.9.2 returns `NOTIMPL` to ANY queries. Version 1.8.2 returned an empty reply under this option.

### Nonrecursive access to cache data

From 1.1.0, the default policy permits nonrecursive queries for local authoritative data and restricts nonrecursive access to cached data. Use `access-control: 192.0.2.0/24 allow_snoop` to permit both for a trusted network.

### Listener-based access controls

Unbound 1.17.0 adds per-interface access-control settings under the `interface-*` directives, so policy can depend on the receiving interface.

### SVCB and HTTPS address filtering

**1.25.0.** The `private-address` filter now removes SVCB and HTTPS records whose IP address hints match the filter.

## Response IP policy and RPZ

### Tagged RPZ matching

**1.21.0.** Tagged RPZ zones honor client tags again after the 1.20.0 regression. Queries without client information do not match a tagged policy.

### RPZ nameserver and client triggers

Unbound 1.14.0 adds RPZ triggers for nameserver names (`rpz-nsdname`), nameserver addresses (`rpz-nsip`) and client addresses (`rpz-client-ip`). The `rpz-tcp-only` action tells a UDP client to retry over TCP.

### Querying RPZ contents

Set `for-downstream: yes` in an `rpz:` block to answer queries directed at the policy zone authoritatively and inspect its contents (1.15.0).

### Signaling an RPZ block

In 1.15.0, `rpz-signal-nxdomain-ra: yes` clears the recursion-available bit on responses blocked with NXDOMAIN by the policy zone.

### RPZ CNAME rewrites

**1.24.0.** Unbound now follows the CNAME chain when an RPZ rule rewrites a name to a local CNAME.

### ZONEMD in RPZ zone files

**1.25.0.** Unbound ignores ZONEMD records when loading RPZ policy, avoiding the root key priming failure seen with some RPZ zones.

### Response IP policy and RPZ with DNS64

Version 1.24.1 applies response IP policy to DNS64-synthesized answers and allows RPZ to work with DNS64. Use this module order, whose compatibility with an added `cachedb` module is unverified.

```conf
server:
    module-config: "respip dns64 validator iterator"
```

### DNSSEC status in response policies

In 1.25.2, a DNSSEC-bogus answer returns SERVFAIL even when a `response-ip` or RPZ rule would otherwise rewrite it.

## Recursive use of local, stub, and forward zones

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

### Auth zones in forwarder checks

**1.23.0.** Unbound now takes configured `auth-zone` entries into account when checking for forwarders.

### Stub-zone priming

Unbound 1.1.0 adds `stub-prime`. Disable priming to keep using the configured stub endpoints directly, for example when a local authoritative server listens on a nonstandard port.

```conf
stub-zone:
    name: "example.net."
    stub-addr: 127.0.0.1@5353
    stub-prime: no
```

### Stub and forward-zone dependency warnings

Version 1.24.2 warns when a nameserver hostname in a stub or forward zone could create a circular lookup dependency, such as when resolving the hostname requires querying that same zone.

## Zone-file loading, parsing, and status

### Zone files downloaded after startup

Since 1.10.0, `unbound-checkconf` accepts absent `auth-zone` and `rpz` zone files so that a configuration can pass validation before its first download.

### Auth-zone load failures

**1.26.0.** Unbound starts even if a secondary auth-zone file fails to load, clears the partial zone data, and continues trying to fetch updates. A missing file for a zonefile-only auth zone logs a startup warning, and a failed `unbound-control auth_zone_reload` stops answers from the affected zone.

### Expired authoritative zones

In 1.8.2, an expired `auth-zone` returns `SERVFAIL` or falls back to resolution when `fallback-enabled: yes` is set.

### Auth-zone and RPZ zone-file boundaries

**1.26.0.** Secondary zone files now reject `$INCLUDE`. Auth-zone and RPZ loads discard records outside the zone apex.

### Auth-zone file parsing and checks

**1.26.0.** HTTP-downloaded zone content follows the same quoting and escaping rules as local zone files, and zone-file reads accept SVCB records in generic RR format. `unbound-checkconf` checks whether an auth-zone download would overwrite another file with the same name.

### Root origin in HTTP-downloaded auth zones

In 1.24.1, an `auth-zone` zone file downloaded over HTTP can use the root label (`$ORIGIN .`).

### Auth-zone status

**1.24.0.** Unbound adds status reporting for `auth-zone` entries. It sets the zone acquisition timestamp after reading the zone file.

## Zone transfer sources, notifications, and limits

### Zone transfers over TLS

In 1.9.2, append a TLS authentication name to the transfer source's IP address to fetch AXFR or IXFR over TLS.

```conf
auth-zone:
    name: "example.net."
    master: 192.0.2.53#primary.example.net
```

### User-Agent for HTTP zone downloads

Since 1.13.2, `http-user-agent` sets the User-Agent for HTTP zone downloads and `hide-http-user-agent: yes` suppresses the header.

### Zone transfer limits

**1.26.0.** `max-transfer-size` and `max-transfer-time` cap the volume and duration of auth-zone and RPZ transfers. Both limits are disabled by default.

### Zone transfer sources and notifications

**1.26.0.** Auth-zone transfer primary hostnames can resolve through CNAMEs. Configured `allow-notify` addresses and networks are active at startup for auth zones and RPZ zones.

### Hostnames in `allow-notify`

**1.25.0.** Unbound uses the IPv4 and IPv6 lookup results for hostnames in `allow-notify`. It also performs these lookups for zones whose transfer sources are URLs only.

### Periodic full RPZ transfers

**1.26.0.** RPZ zones periodically perform a full transfer after a series of incremental transfers.

### DNSSEC checks for zone transfer primaries

In 1.25.2, `auth-zone` and `rpz` transfers skip configured primary hostnames whose address lookup is DNSSEC-bogus (CVE-2026-50248).

## ZONEMD verification

### Verification controls and bypass fix

Enable `zonemd-check: yes` in an `auth-zone:` block to verify the RFC 8976 digest and use DNSSEC when available (1.13.2). Set `zonemd-reject-absence: yes` to require a ZONEMD record. `zonemd-permissive-mode` logs verification failures and allows the load to proceed.

```conf
auth-zone:
    name: "example.net."
    primary: 192.0.2.53
    zonemd-check: yes
    zonemd-reject-absence: yes
```

Unbound 1.26.1 closes a window in which zone data could bypass verification with `zonemd-check` enabled (CVE-2026-77955).

Source batch: `2026-09-nlnetlabs-unbound-release-notes`.
