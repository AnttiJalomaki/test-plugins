# Hosting, Platform Behavior, and Interop

## Process lifecycle and platform behavior

### Runtime termination signals (`10.0-guides`)

The .NET runtime leaves termination signal handling to the application or its host. Register a handler if shutdown code depended on the runtime's default handlers.

### Windows child process groups (`10.0`)

Set `ProcessStartInfo.CreateNewProcessGroup = true` before starting a child process on Windows. The separate group lets you target signals at the child group independently of the parent.

### Suspended process launch

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

Set `ProcessStartInfo.StartSuspended = true` to create a child process in a suspended state.

### Process lookup, signaling, and exit status

Use `Process.TryGetProcessById(pid, out var process)` to check for a process by ID. On a returned process, call `process.Signal(PosixSignal.SIGTERM)` to send a signal and use `ProcessExitStatus` to inspect how a process exited.

### In-process crash reporting

In-process crash reports can capture the managed stack trace and runtime state before exit on mobile platforms, Linux, and macOS.

### Advisory file locking on iOS and tvOS

.NET 11 disables advisory file locking by default on iOS and tvOS to avoid operating system termination when an app holding a lock goes into the background.

## Native library deployment

### Native library search paths (`10.0-guides`)

Single-file deployment drops the executable-directory search for native libraries. `DllImportSearchPath.AssemblyDirectory` restricts lookup to the assembly directory, so configure an explicit search location if deployment depended on the previous probing behavior.

### Native library version overrides (`10.0-guides`)

Update launch environments to use `DOTNET_OPENSSL_VERSION_OVERRIDE` for OpenSSL and `DOTNET_ICU_VERSION_OVERRIDE` for ICU.

## Runtime Async configuration

### Runtime Async opt-in

> **Prerelease (`net-and-c-dotnet-whats-new-current`):** This guidance may change before stable release.

Projects targeting `net11.0` can drop `<EnablePreviewFeatures>true</EnablePreviewFeatures>` if Runtime Async was their only reason to enable it.
