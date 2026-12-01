# Filters, Lua, and Performance

## Compression and filter compatibility

### HTTP compression size thresholds

(3.2.0)

Set minimum HTTP message sizes for compression in bytes, independently for requests and responses. For example, with `compression direction response` and `compression algo-res gzip`, add `compression minsize-res 256` to skip smaller responses.

### Directional compression filters

(3.4.0)

Use `filter comp-req` for request compression and `filter comp-res` for response compression. The legacy `compression direction` setting is deprecated.

```haproxy
backend web
    mode http
    filter comp-res
    compression algo gzip
    compression type text/plain text/html application/json
    server app 127.0.0.1:8080
```

### Directional compression from algorithm settings

(2026-11-haproxy-release-notes)

3.4.9 derives the active compression directions from the configured algorithms and installs implicit compression filters independently for requests and responses. Compression also works with large buffers in this patch.

### Explicit filter order and its removal

(2026-09-haproxy-release-notes)

HAProxy 3.4.5 removes `filter-sequence`. Remove the directive from configurations before upgrading.

(3.4.0)

In 3.4.0, `filter-sequence` sets execution order and skips declared filters omitted from the sequence. Place compression before a bandwidth limiter to apply the limit to compressed traffic.

### Explicit FastCGI filter declaration

(2026-08-haproxy-release-notes)

A backend using a FastCGI application can explicitly declare the application filter alongside filters other than cache and compression.

## Cache rules and response variants

### Cache rules in defaults

(2026-11-haproxy-release-notes)

3.4.8 rejects cache rules in `defaults` sections. Move them to the concrete proxies that use the cache.

### Cache bypass for repeated Origin or Referer headers

(2026-08-haproxy-release-notes)

HAProxy bypasses the cache when a request repeats an `Origin` or `Referer` header.

### Cache variants with different Vary headers

(2026-11-haproxy-release-notes)

3.4.8 keeps variants with different sets of `Vary` fields separate when looking up cached responses.

### Cache freshness and the Age header

(2026-11-haproxy-release-notes)

3.4.9 accepts `Age: 0` for caching and preserves the upstream `Age` header on forwarded responses. The upstream age reduces the remaining `max-age` lifetime and is also checked against the heuristic lifetime when there is no explicit lifetime.

### Status for responses blocked by checkcache

(2026-10-haproxy-release-notes)

When `option checkcache` blocks an upstream response, HAProxy now returns HTTP 502.

## Lua scripts, applets, filters, and HTTP clients

### Lua 5.5 and standard-library loading

(3.4)

Builds can use Lua 5.5. Set the global `tune.lua.openlibs` directive to choose which standard libraries scripts can use, such as omitting `os` and `io` to remove their process and file APIs, `package` to prevent loading native modules through `require()`, or `debug` to disable its introspection APIs.

### Lua pattern references

(3.2.0)

Use `core.get_patref` to update a loaded ACL or map. The reference supports bulk additions with `add_bulk`, replacing a whole set with `prepare()` and `commit()`, and event callbacks.

```lua
local paths = core.get_patref("virt@cached_paths.txt")
if paths then
    paths:add("/status")
end
```

### Boolean conversion and load order

(3.2.0)

Set `tune.lua.bool-sample-conversion normal` in `global` to receive Lua booleans from boolean fetches. The default still converts them to integers 0 and 1.

(3.2.0-update-2)

Place `tune.lua.bool-sample-conversion` before `lua-load`. A later setting emits a warning and is ignored.

### Lua TCP receive timeouts

(3.2.0)

`AppletTCP:receive()` accepts an optional timeout so a TCP service can resume periodic work while waiting for input.

### Event-driven Lua applets

(3.2.0-update-2)

`AppletTCP:try_receive()` reads available data without waiting. Use `core.wait()` to yield until an event or an optional timeout, and `Queue.alarm()` to wake a task across Lua contexts.

### Lua filter payload lengths

(3.2.0-update-2)

Use `HTTPMessage.set_body_len()` in an HTTP filter to change the advertised length when rewriting a body. It can switch to chunked framing when the final length is unknown.

### Lua filter input state

(2026-11-haproxy-release-notes)

In 3.4.9, `HTTPMessage.eom`, `HTTPMessage.may_recv`, and `Channel.may_recv` reflect the data visible to the current filter. `HTTPMessage.set_eom` and `HTTPMessage.unset_eom` are restricted to visible data, and `HTTPMessage.closed()` checks whether input has closed.

### Empty Lua HTTP message copies

(2026-09-haproxy-release-notes)

Lua HTTP message duplication now consistently returns `nil` when there is no data to copy.

### Lua HTTP clients are single use

(3.2.0-update-2)

Create a fresh Lua HTTP client object for each request. Reusing an instance now raises an error.

### Lua HTTP client header limits

(2026-11-haproxy-release-notes)

In 3.4.9, the Lua HTTP client raises an error when a request supplies too many headers.

### Lua HTTP/2 frame tracer

(3.2.0-update-2)

Load `dev/h2/h2-tracer.lua` with `lua-load` and add `filter lua.h2-tracer` to a TCP-mode listener carrying HTTP/2. The filter logs frames in both directions. For encrypted traffic, terminate TLS on the listener so the filter can read the frames.

## CPU topology, affinity, and thread groups

### Automatic CPU binding

(3.2.0)

Automatic placement uses CPU topology and defaults to CPUs from one NUMA node. Using more than 64 threads still requires explicit configuration. The default limits rise from 256 to 1024 threads and from 16 to 32 thread groups.

### CPU selection and grouping

(3.2.0-update-2)

Use `cpu-set` to include or exclude CPUs before `cpu-policy` assigns threads and thread groups. The default policy is `first-usable-node`. Use `performance` for topology-based grouping and to select performance cores on heterogeneous systems. Run `haproxy -f /etc/haproxy/haproxy.cfg -dc -c` to display the resulting bindings.

```haproxy
global
    cpu-set only-node 0 only-thread 0
    cpu-policy performance
```

### CPU affinity masks

(3.2)

Use `cpu-set drop-cpu 0-1` to exclude CPU IDs 0 and 1 or `cpu-set only-cpu 2-7` to restrict HAProxy to IDs 2 through 7. Use `cpu-set reset` to clear an inherited affinity mask set by a tool such as `taskset`.

### Default CPU placement

(3.3.0)

`cpu-policy` now defaults to `performance`, which selects performance cores on systems with mixed core types. Automatic placement can use all available NUMA nodes and more than 64 threads.

### CPU placement on hybrid processors

(3.3.3)

The `performance` and `efficiency` CPU policies now use physical core counts to distinguish core types. This can change thread placement on hybrid processors.

### CPU affinity modes

(3.4)

The global `cpu-affinity` setting defaults to `per-group`, which allows a thread to use any CPU assigned to its group. Use `per-core` for one physical core's hardware threads, `per-thread` for one hardware thread, `per-ccx` for one CCX, or `per-group loose` to let groups that share a CPU list use the entire list.

### Threads per physical core

(3.4)

`cpu-policy performance threads-per-core 1` starts one HAProxy thread per selected physical core on SMT systems and makes `per-core` the affinity default unless explicitly overridden. The default `threads-per-core auto` uses each selected hardware thread.

### Thread-group size cap

(3.4.0)

Set `max-threads-per-group` in `global` to cap the size of automatically configured thread groups. The default cap is 16. For example, pair `cpu-affinity per-ccx` with `max-threads-per-group 4` on a system with four cores per CCX.

### Listener thread pinning

(kubernetes-ingress-controller-3.1)

Use the controller arguments `http-bind-thread`, `https-bind-thread`, `healthz-bind-thread`, and `stats-bind-thread` to pin threads for the HTTP, HTTPS, health, and statistics listeners, respectively.

## Scheduling and buffer sizing

### Rule-processing fairness

(3.2.0-update-2)

TCP and HTTP rule evaluation yields after 50 rules by default so other work can run. Set `tune.max-rules-at-once 100` in `global` to change the batch size.

### On-demand HTTP buffers

(3.4.0)

HAProxy can allocate larger buffers on demand for body inspection, so the global `tune.bufsize` can stay smaller. Queued and retried requests can use smaller buffers.

### Small and large buffer settings

(3.4)

Set `tune.bufsize.small` and `tune.bufsize.large` in `global` to size the two buffer classes. Enable small buffers for queues, Layer 7 retries, and health checks with `option use-small-buffers` in `defaults` or a backend, and size the large buffer for `wait-for-body`.

```haproxy
global
    tune.bufsize.small 4096
    tune.bufsize.large 65536

defaults
    option use-small-buffers
```

## Enterprise bot management, WAF, CAPTCHA, and SSO

### Threat labels in the Bot Management Module

(enterprise-3.2)

The Threat Detection Engine runs locally and labels application-layer DDoS, brute-force activity, scrapers, and vulnerability scanners. Combine these labels with other traffic signals to choose a response such as rate limiting or a CAPTCHA challenge.

### Per-application WAF profiles

(enterprise-3.2)

Create and apply a separate WAF ruleset for each application or location. Each profile exposes its base and custom rules, and logs show which rules triggered.

### Unified Enterprise WAF configuration

(enterprise-3.3-and-aloha-18.0)

In Enterprise 3.3, a single WAF module provides a common configuration interface for the default Intelligent WAF Engine and the optional CRS compatibility mode. The two engines can run together.

### Concurrent OWASP CRS v3 and v4

(enterprise-3.3-and-aloha-18.0)

Enterprise 3.3 and ALOHA 18.0 can load both rulesets at once and apply them to different traffic segments, with a separate paranoia level for each version. Use this to test v4 on a subset of traffic and switch that segment back to v3 if needed.

### CAPTCHA verification outages

(enterprise-3.2)

If an external verification server is unreachable, the native CAPTCHA Module can treat the challenge as solved and issue a valid cookie that expires after a set time. The module now computes unique CAPTCHA keys to prevent key reuse.

### CAPTCHA callback tokens enabled by default

(enterprise-3.3-and-aloha-18.0)

LB-CAPTCHA derives a time-sensitive token from headers on the initial GET and verifies it on the callback POST before forwarding the challenge response to the verification server. Use the `callback-token` function to customize token generation with criteria such as HTTP or TLS client fingerprints.

### Multiple CAPTCHAs per application

(enterprise-3.3-and-aloha-18.0)

Assign different CAPTCHA providers or settings to individual resources within one application, such as the login and checkout endpoints.

### Dynamic CAPTCHA HTML

(enterprise-3.3-and-aloha-18.0)

Use `custom-html-file-lf` to render custom CAPTCHA HTML with values that vary by request, such as the User-Agent.

### Native OIDC and SAML single sign-on

(enterprise-3.2)

Configure proxy-layer SSO with the new OpenID Connect module or the updated SAML module. Both run inside the proxy and use native configuration, removing the dependency on SPOE and an external SSO process for these integrations.

### GPE listening on all ports

(enterprise-3.2)

The Global Profiling Engine can listen on all ports with one configuration line.

## Fusion security policy and access control

### Centralized Security Profiles

(fusion-2.0)

Apply the supplied default Security Profile to an application or define a reusable custom profile. Fusion can centrally coordinate Bot Management, WAF, the Global Profiling Engine, ACLs, CAPTCHA, allowlists, and denylists.

### Threat-Response Matrix

(fusion-2.0)

In the web UI, connect Monitored Signals to Decisions using thresholds and logical operators, with a recommended Decision available for each signal. Use Learning Mode to observe a profile's effect on live traffic, then switch to Enforcement Mode to apply its decisions.

### OIDC group-to-role mapping

(fusion-2.0)

Configure mappings from identity-provider groups to Fusion RBAC roles. At login, Fusion reads the group claims in the OIDC token and assigns the mapped roles.
