# API Extensibility and Client Libraries

## API schemas, validation, and server-side apply

### In-tree resource versions can be ordered

(`1.35-guide`)

V1.35 guarantees decimal ordering for in-tree resource versions. To check which version is newer within the same resource type, compare the values numerically with arbitrary precision.

### CRD numeric bounds

(`1.36.0`)

Custom resource validation now checks the range of values declared with `format: int32`, `int64`, `float`, or `double`. Validation ratcheting preserves existing out-of-range values when an update leaves those values unchanged.

### CRD stored versions after migration

(`1.36.0`)

After a StorageVersionMigrator migration, the controller removes the migrated CRD's old versions from `status.storedVersions`.

### Server-side apply for lists and maps

(`1.36.3`)

Upgrade kube-apiserver to v1.36.3 if previously valid server-side apply requests started returning `422 required` in v1.36 when patching a list or map.

### Server-side apply ownership on CRD status

(`changelog-1.36-part-002`)

Server-side apply to a `CustomResourceDefinition` through `/status` now tracks metadata field ownership. Apply metadata changes for a custom resource instance to the main endpoint because its `/status` endpoint discards those changes.

### Validation ratcheting covers custom resource status

(`kubernetes-1.33.0-changelog-1.33-part-002`)

CRD validation ratcheting applies to writes through the `/status` subresource. A status update can leave an invalid value unchanged when its validation rule supports ratcheting.

### Kubernetes name formats in CRD schemas

(`kubernetes-1.34.0-changelog-1.34-part-001`)

Use `type: string` with `format: k8s-short-name` or `format: k8s-long-name` in a CRD schema to validate a Kubernetes name. Writes with an unrecognized format are accepted with a warning.

### Unset creation timestamps in serialized objects

(`kubernetes-1.34.0-changelog-1.34-part-002`)

An unset `metadata.creationTimestamp` is omitted from JSON, YAML, and CBOR. Code that checks for an explicit null key needs to accept an absent key.

### CRD condition generations

(`kubernetes-1.35.0-changelog-1.35-part-001`)

Read `status.conditions[].observedGeneration` on a `CustomResourceDefinition` and compare it with `metadata.generation` to check which revision a condition describes.

### CEL validation errors show the rejected value

(`kubernetes-1.35.0-changelog-1.35-part-002`)

When a custom resource fails a CRD's CEL validation rule, the API server includes the rejected value in the error message.

### Pod binding metadata validation

(`2026-11-kubernetes-release-notes`)

The API server now applies the same label and annotation validation to `pods/binding` requests as it does to Pod creation and updates.

## Discovery and watch clients

### Aggregated discovery API versions

**Aggregated discovery version** (`kubernetes-1.33.0-changelog-1.33-part-001`)

The API server disables `apidiscovery.k8s.io/v2beta1` by default. Use `apidiscovery.k8s.io/v2` in discovery clients.

**Client-go aggregated discovery** (`2026-08-kubernetes-release-notes-2`)

Client-go requests `apidiscovery.k8s.io/v2` for aggregated discovery and drops its `v2beta1` fallback.

### Initial watch bookmark annotation

(`kubernetes-1.34.0-changelog-1.34-part-002`)

Watch clients that request initial events should drop any dependency on `kubernetes.io/initial-events-list-blueprint`. The synthetic `BOOKMARK` event no longer carries that annotation.

### Client-go List streaming

(`kubernetes-1.34.0-changelog-1.34-part-001`)

The client-go REST client and the typed, dynamic, and metadata `List()` methods drop their streaming path. Use an informer to consume initial objects from the watch stream.

### Fake client-go supports versioned List followed by Watch

(`changelog-1.36-part-001`)

List responses from `k8s.io/client-go/testing` now carry a resource version. A separate Watch started with that version can receive events for changes made between the List and Watch calls. The fake still lacks the single-call WatchList protocol.

### WebSocket streaming moves to the kubelet

(`1.36.0`)

The default-enabled `ExtendWebSocketsToKubelet` gate proxies WebSocket requests for `exec`, `attach`, and `portforward` directly to a kubelet that advertises support through `NodeDeclaredFeatures`. Track the API server's routing decisions with `apiserver_websocket_streaming_requests_total` and its `proxy_type` label.

## Informer caches and event processing

### Client-go informer transforms

(`1.34.0`)

The client-go fix shipped with v1.34.3 restores configured informer transforms before objects enter the local cache.

### Informer relist snapshots and store resource versions

**Client-go informer relists update the store before callbacks** (`1.36.0`)

With `AtomicFIFO` enabled by default, an informer applies the entire list or relist to its store before invoking individual event handlers. A handler querying the store can see the full snapshot at the list's resource version.

**Client-go cache stores track their resource version** (`changelog-1.36-part-001`)

With `AtomicFIFO` enabled, `LastStoreSyncResourceVersion()` reports the last resource version applied to the informer store, including watch bookmarks, and can return an empty string before synchronization. Custom implementations of `cache.Store` must provide `Bookmark` and `LastStoreSyncResourceVersion`. `FakeCustomStore` provides both starting in client-go v0.36.4.

### Client-go informer event order

(`kubernetes-1.33.0-changelog-1.33-part-001`)

The default-enabled `InOrderInformers` gate makes informers process watch events in arrival order. A binary embedding client-go without feature-gate flags can opt out with `KUBE_FEATURE_InOrderInformers=false`.

### Client-go informer intake during event processing

(`changelog-1.36-part-002`)

The default-enabled `UnlockWhileProcessing` client-go feature gate lets informers queue new watch events while previously queued events are processed.

### Client-go cache sync helper

(`kubernetes-1.35.0-changelog-1.35-part-001`)

Use `cache.WaitForNamedCacheSyncWithContext(ctx, informer.HasSynced)` to pass the context to a named informer cache sync wait.

## Client transport and leader election

### Client-go reloads file-based CA bundles

(`1.36.0`)

Client-go now reloads CA roots supplied by file path by default. Set `ClientsAllowCARotation=false` in the client process to disable the reload behavior.

### Client-go TLS transport cache cleanup

(`changelog-1.36-part-002`)

Client-go now garbage-collects unused TLS cache entries and stops their client-certificate rotation goroutines by default. Embedding applications without feature-gate wiring can set `KUBE_FEATURE_ClientsAllowTLSCacheGC=false` to disable cleanup.

### Cancellable client-go REST backoff

(`kubernetes-1.33.0-changelog-1.33-part-002`)

Use `k8s.io/client-go/rest.BackoffManagerWithContext` in place of `BackoffManager` when the caller must be able to cancel the backoff sleep.

### Labels on leader-election Leases

(`kubernetes-1.34.0-changelog-1.34-part-002`)

Set `LeaseLock.Labels` to publish labels on the underlying Lease. When another holder takes over, its labels overwrite the previous holder's labels.

### Deprecated client-go leader election symbols

(`2026-08-kubernetes-release-notes-2`)

`MultiLock`, `UnknownLeader`, and `ConcatRawRecord` are deprecated in `k8s.io/client-go/tools/leaderelection/resourcelock`.

## Go API types, generators, and build compatibility

### Go API protobuf runtime and temporary marker compatibility

**Gogo protobuf dependency removed from Go API types** (`1.36`)

The Kubernetes API Go packages drop their gogo protobuf runtime dependency in v1.36. If your client serialized these API types using gogo protobuf, switch to the Kubernetes API serializers.

**Temporary Go protobuf marker compatibility** (`kubernetes-1.35.0-changelog-1.35-part-001`)

If code compiled against Kubernetes API types needs the old `ProtoMessage()` marker, build against the v1.35 Go types with `-tags=kubernetes_protomessage_one_more_release`. The build tag is removed in v1.36.

### FieldsV1 raw data access

(`1.36.0`)

Direct access to `metav1.FieldsV1.Raw` is deprecated. Construct values with `NewFieldsV1(string)`, read them with `GetRawBytes()` or `GetRawString()`, and update them with `SetRawBytes()`.

### Kubernetes streaming Go modules

(`changelog-1.36-part-001`)

Use `k8s.io/streaming` for transport code and `k8s.io/cri-streaming` for CRI streaming server code. The old `k8s.io/apimachinery/pkg/util/httpstream` import and its `spdy` and `wsstream` subpackages are deprecated compatibility wrappers.

### Admission lifecycle constructor uses generic sets

(`changelog-1.36-part-001`)

Update callers of the admission subsystem's `NewLifecycle` to pass `sets.Set[string]`. The constructor's previous argument type was `sets.String`.

### Deepcopy generator removes bounding directories

(`changelog-1.36-part-001`)

Drop the `--bounding-dirs` flag from `deepcopy-gen` invocations and the `BoundingDirs` field from generator configuration.

### Generated fake client constructors

(`changelog-1.36-part-002`)

Use `fake.NewClientset()` in kube-aggregator and sample-apiserver tests that used the deprecated `fake.NewSimpleClientset()`.

### Go protobuf bindings for CRI and external signers

(`kubernetes-1.34.0-changelog-1.34-part-002`)

The `k8s.io/cri-api` and `k8s.io/externaljwt` packages remove their gogo protobuf definitions. Use `google.golang.org/protobuf` when working with their generated messages in Go.

### Common type for generated apply configurations

(`kubernetes-1.34.0-changelog-1.34-part-002`)

Use `k8s.io/apimachinery/pkg/runtime.ApplyConfiguration` as a parameter type for helpers that accept generated apply configurations from multiple kinds. All generated apply configurations implement it.

### Kubernetes source build prerequisites

(`kubernetes-1.35.0-changelog-1.35-part-001`)

Kubernetes uses Go language version 1.25, and v1.35.0 was built with Go 1.25.5. The containerized source build no longer requires `rsync`.

### Generated OpenAPI model names

(`kubernetes-1.35.0-changelog-1.35-part-002`)

API authors can declare an OpenAPI model package independently of the Go import path. The generator writes `zz_generated.model_name.go`, and callers can read the model name with `OpenAPIModelName()`.

### Apply configuration extraction for subresources

(`kubernetes-1.35.0-changelog-1.35-part-002`)

`applyconfiguration-gen` now generates extraction helpers for all subresources. Use the helper for the subresource whose field ownership you need to extract.

## Declarative validation

### Declarative validation rollout and takeover

**Declarative API validation rollout** (`kubernetes-1.33.0-changelog-1.33-part-001`)

`DeclarativeValidation` defaults to enabled and records validation mismatches in metrics. Set `DeclarativeValidationTakeover=true` to use declarative validation errors for migrated fields.

**Locked declarative validation override** (`2026-08-kubernetes-release-notes-1`)

Remove overrides of `DeclarativeValidationTakeover`, which is locked to its default.

### Declarative validation for DRA

(`kubernetes-1.35.0-changelog-1.35-part-002`)

The `resource.k8s.io` API now participates in `DeclarativeValidation` and `DeclarativeValidationTakeover`.

### Custom list-map uniqueness

(`kubernetes-1.35.0-changelog-1.35-part-002`)

Use the `+k8s:customUnique` declarative validation tag on list-map fields that need custom uniqueness handling.

### Declarative sibling-field requirements

(`2026-08-kubernetes-release-notes-1`)

Use `+k8s:dependentRequired("siblingJSONName")` on a field to require that sibling whenever the tagged field is set.
