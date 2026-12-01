# Python APIs, Runtime, and Dependencies

## Dependencies and source builds

### Python 3.9 support removed

_(2026-11-grpc-grpc-release-notes)_

gRPC Python 1.81.2 drops support for Python 3.9.

### Protobuf compatibility for grpcio-status

_(core-1.83.0)_

gRPC Python 1.83.0 allows protobuf 6.x for `grpcio-status`. The release also lists a Python protobuf minimum increase from `6.33.5` to `7.35.1` with unspecified package scope.

_(2026-11-grpc-grpc-release-notes)_

The `grpcio-status` package in gRPC Python 1.81.2 accepts protobuf 7.x.

### Python package install dependencies

_(2026-11-grpc-grpc-release-notes)_

gRPC Python 1.86.0 removes `setuptools` from the declared install dependencies of `grpcio-tools` and `grpcio-observability`.

### Cython for Python source builds

_(2026-10-grpc-grpc-release-notes)_

gRPC Python 1.85.0 removes the Cython version pin for source builds.

### Windows ARM64 Python source builds

_(2026-11-grpc-grpc-release-notes)_

gRPC Python 1.86.0 fixes Windows ARM64 compiler setup for source builds with `setuptools` 84.

## Python platform builds and wheels

### Python 3.15 support in Bazel builds

_(core-1.83.0)_

gRPC Python adds Python 3.15 support for Bazel builds with `rules_python` 2.0.2.

### Python 3.15 wheels

_(2026-09-grpc-grpc-release-notes)_

gRPC Python 1.84.0 publishes wheels for Python 3.15.

## AsyncIO interfaces and behavior

### AsyncIO servicer context interface

_(core-1.83.0)_

In gRPC Python, `abort_with_status` is now part of the abstract `grpc.aio.ServicerContext` interface. Custom implementations that subclass it should provide the method.

### AsyncIO client interceptor exceptions

_(core-1.83.0)_

gRPC Python’s AsyncIO `InterceptedCall` APIs now handle exceptions raised by custom client interceptors.

### Registered methods in AsyncIO

_(2026-09-grpc-grpc-release-notes)_

gRPC Python now supports registered methods in the AsyncIO stack. This release also removes a `UsageError` raised by the registered-method path.

### Deletion of the last AsyncIO metadata value

_(2026-09-grpc-grpc-release-notes)_

In gRPC Python, deleting the last value for a key in `grpc.aio.Metadata` now removes the key from the container.

### AsyncIO observability

_(2026-11-grpc-grpc-release-notes)_

gRPC Python 1.81.2 adds observability support for `grpc.aio` RPCs.

## Synchronous handlers, channels, credentials, and package APIs

### Synchronous Python servicer aborts

_(2026-10-grpc-grpc-release-notes)_

In gRPC Python 1.85.0, `SyncServicerContext.abort()` raises an exception to terminate the handler.

### Synchronous Python channel close

_(2026-11-grpc-grpc-release-notes)_

gRPC Python 1.85.3 and 1.86.0 fix a process deadlock during synchronous channel close while a gRPC background thread is running a Python callback, such as a call credentials plugin.

### Invalid null credential arguments

_(2026-11-grpc-grpc-release-notes)_

gRPC Python 1.86.0 raises `ValueError` when a credential factory receives `None` for a required credential argument.

### Installed `grpcio-status` version

_(2026-11-grpc-grpc-release-notes)_

gRPC Python 1.86.0 adds an API for retrieving the installed version of `grpcio-status`.
