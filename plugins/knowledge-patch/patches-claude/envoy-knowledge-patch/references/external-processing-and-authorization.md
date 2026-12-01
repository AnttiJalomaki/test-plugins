# External processing and authorization

## External-processing transports and body modes

### External processing over HTTP (1.33.0)

The external-processing filter can now exchange HTTP messages with its processor as an alternative to gRPC.

### External-processing mode overrides (1.34.0)

An unset or `DEFAULT` header or trailer mode in `mode_override` inherits the configured mode. Envoy ignores `request_header_mode` when comparing an override with `allowed_override_modes`.

### Full-duplex external-processing bodies (1.34.0)

Select `FULL_DUPLEX_STREAMED` as the body mode in `ext_proc`’s `processing_mode` to use full-duplex body streaming.

### External processing of local replies (1.34.0)

`ext_proc` skips local replies when deciding which responses to send to the processor.

### Chaining external processors (1.38.0)

An HTTP filter chain can now contain two `ext_proc` filters. Set `envoy.reloadable_features.ext_proc_inject_data_with_state_update` to `false` to restore the old behavior. Use `allow_content_length_header: true` to preserve the original `Content-Length` or let the processor change it.

## External-processing failures and responses

### External-processing failure policy (1.35.0)

Unexpected processor responses now follow `failure_mode_allow`, which can also be overridden per route. Set `envoy.reloadable_features.ext_proc_fail_close_spurious_resp: false` to restore the previous handling of unexpected responses temporarily.

### Fail-open external processing (1.36.0)

`failure_mode_allow: true` can be used again with `FULL_DUPLEX_STREAMED`. When the processor returns a gRPC error and the filter fails open, its filter-state `call_status` now records the returned status code.

### External-processing error responses (1.36.0)

Set `status_on_error` on the external-processing filter to select the downstream HTTP status for processor communication failures that terminate the request. The default is `500`.

### External processing client startup failures (1.39.0)

When the HTTP external processing filter cannot create its gRPC client, it reports `INTERNAL` and applies `failure_mode_allow`. The temporary compatibility guard is `envoy.reloadable_features.ext_proc_report_client_creation_error`.

### External-processing response in filter state (1.34.0)

The external-processing response extension can save the processor’s response in filter state before the remaining filters run.

### External processing responses and context (1.37.0)

A processor can stream a local reply with `StreamedImmediateResponse`. HTTP ext-proc can forward cluster metadata, and `MappedAttributeBuilder` can remap response attributes as well as request attributes.

## External-processing streams and context

### External-processing gRPC shutdown (1.34.0)

Set `envoy.reloadable_features.ext_proc_graceful_grpc_close: true` to have the client half-close the gRPC stream and wait for the processor to half-close. `envoy.filters.http.ext_proc.remote_close_timeout_milliseconds` sets the wait, which defaults to 1000 ms.

### External processing stream lifetime (1.37.0)

HTTP ext-proc closes its gRPC stream once it detects that no work remains. `BUFFERED` and `BUFFERED_PARTIAL` still close at filter destruction. Set `envoy.reloadable_features.ext_proc_stream_close_optimization: false` to restore the previous close timing.

### Network external processing stream control (1.39.0)

The processor can set `ProcessingResponse.close_stream_to_ext_proc_server` to close the gRPC stream so subsequent data bypasses processing. Use `receiving_namespaces` on the filter to accept untyped dynamic metadata from the processor.

### External-processing request modifiers (1.36.0)

Use the `ProcessingRequestModifier` extension interface to change a `ProcessingRequest` before it is sent to the processor, for example to rename metadata keys. Routes can override the modifier.

### External-processing extension APIs (1.38.0)

Custom processing-effect extensions must update `processing_effect_lib` references to `extensions/filters/common/processing_effect`. `ExtProcLoggingInfo` exposes `received_immediate_response`. Message-valued CEL attributes sent to the processor now use parseable protobuf text format, including with protobuf 30 and later.

## External-processing observability

### External-processing span sampling (1.33.0)

External-processing spans inherit the parent span’s sampling decision by default.

### External processing observability (1.37.0)

`ExtProcLoggingInfo.processingEffects` reports whether processing effects such as mutations were applied or rejected for headers, body, and trailers. HTTP ext-proc adds `immediate_responses_sent` and `server_half_closed` counters, and network ext-proc publishes logging information in filter state.

## Authorization services, routing, and failures

### Per-route gRPC authorization services (1.36.0)

Set `check_settings.grpc_service` in the HTTP external-authorization filter’s per-route configuration to use a route-specific gRPC authorization backend. Routes without the override use the filter’s default service.

### Retries for HTTP authorization services (1.36.0)

Configure `retry_policy` for an HTTP external-authorization service to retry failed authorization requests.

### External authorization errors and retries (1.37.0)

An authorization service can return `error_response` using `DeniedHttpResponse` to supply a status, headers, and a body on internal errors. gRPC call failures honor `status_on_error`. The HTTP client now honors the configured `retry_policy.retry_on`; setting `envoy.reloadable_features.ext_authz_http_client_retries_respect_user_retry_on: false` restores the fixed retry conditions.

### HTTP authorization service path and errors (1.38.0)

Set `path_override` to replace the entire path sent to the authorization service. Config validation rejects using it with `path_prefix`. Authorization-service 5xx responses and HTTP call failures now honor `status_on_error`.

### External authorization for network filters and routing (2026-10-envoyproxy-envoy-release-notes)

The network `ext_authz` filter supports shadow decisions. External authorization also supports clearing the route cache based on headers.

## Authorization mutations, denial responses, and shadowing

### Header count after external authorization (1.36.0)

The HTTP external-authorization filter checks the request header count after applying authorization-service mutations and rejects the authorization response if the count exceeds the configured limit.

### External authorization response headers (1.37.0)

HTTP ext-authz uses `allowed_client_headers` for denied responses and `allowed_client_headers_on_success` for successful responses. It checks header count and size after applying response mutations and can issue a local reply when limits are exceeded. Use `enforce_response_header_limits` to control the filter's response header limit enforcement.

### Authorization denial body limit (1.36.0)

Set `max_denied_response_body_bytes` on the HTTP external-authorization filter to truncate denial bodies from the authorization service before forwarding them to downstream clients.

### TLS alerts on network authorization denial (1.36.0)

Set `send_tls_alert_on_denial: true` on the network external-authorization filter to send a TLS `access_denied` alert (49) before closing a denied connection.

### External-authorization shadow decisions (1.38.0)

Set `shadow_mode: true` to call the authorization service and let the request continue regardless of its decision. Read the typed `ShadowDecision` from filter state under the configured filter name with `.shadow` appended, by default `envoy.filters.http.ext_authz.shadow`. A later filter can enforce that decision.

## Authorization metadata and session filters

### Network external authorization metadata (1.37.0)

Set `metadata_context_namespaces` or `typed_metadata_context_namespaces` in network ext-authz to forward connection metadata, including PROXY protocol values stored as connection metadata, to the authorization service.

### UDP external authorization (1.39.0)

The UDP proxy's `ext_authz` session filter calls the gRPC Authorization API when a new UDP session is established.

### External authorization measurements in filter state (1.33.0)

The external-authorization filter exposes `latency_us`, `bytesSent` and `bytesReceived` in filter state for CEL expressions and logging.

### External-authorization gRPC status (1.35.0)

The HTTP external-authorization filter exposes `grpc_status` in `ExtAuthzLoggingInfo`.

### External-authorization logging API (1.38.0)

`ExtAuthzLoggingInfo` now exposes the request-header processing effect through `requestProcessingEffect()` and records fail-open outcomes through `failedOpen()`.
