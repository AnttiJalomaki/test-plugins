# Toolchain, Build, and Testing

## Host, SDK, and device compatibility

### Xcode 16.3 host and device requirements (18.4)

Xcode 16.3 requires macOS Sequoia 15.2 or later and includes SDKs for iOS and iPadOS 18.4, tvOS 18.4, watchOS 11.4, macOS 15.4, and visionOS 2.4. On-device debugging supports iOS 15+, tvOS 15+, watchOS 7+, and visionOS.

### Xcode 16.4 host and SDK requirements (18.5)

Xcode 16.4 runs on macOS Sequoia 15.3 through macOS Tahoe 26.1. It includes SDKs for iOS, iPadOS, and tvOS 18.5, watchOS 11.5, macOS 15.5, and visionOS 2.5.

### Xcode 26 host and device requirements (26.0)

Xcode 26 requires macOS Sequoia 15.6 or later and includes Swift 6.2 and the version 26 SDKs. On-device debugging supports iOS 15+, tvOS 15+, watchOS 8+, and visionOS.

## Build configuration and package builds

### Swift explicit-module defaults (26.0)

Xcode 26 enables Swift explicit modules by default, including for targets using Swift/C++ interop. Language modes older than Swift 5 keep their disabled default, and `SWIFT_ENABLE_EXPLICIT_MODULES = NO` opts a target out.

### Xcode compilation caching (26.0)

Enable compilation caching for Swift and C-family code through the **Enable Compilation Caching** build setting or through the per-user project settings.

### Automatic swift-syntax prebuilts (26.0)

Xcode 26 downloads a prebuilt swift-syntax library by default for Swift macro builds. If troubleshooting an affected build involving `_SwiftSyntaxCShims` or legacy preview execution, quit Xcode, disable prebuilts, clear the project's DerivedData, and rebuild after reopening Xcode.

```sh
defaults write com.apple.dt.Xcode IDEPackageEnablePrebuilts NO
```

### Preview Swift package builds (26.0)

Opt in to Xcode 26's preview implementation for package builds, which shares its build logic with Swift Package Manager.

```sh
defaults write com.apple.dt.Xcode IDEEnableNewPackagePIFBuilder -bool YES
```

## Linker, debug-library, and header troubleshooting

### Xcode linker stack-size flag (18.4)

Linking an app bundle target with `-stack_size` can fail in Xcode 16.3.

### Xcode debug dylib lookup with `LD_CLIENT_NAME` (18.4)

Xcode 16.3 fixes the runtime debug-dylib lookup failure that `LD_CLIENT_NAME` could trigger. Remove `ENABLE_DEBUG_DYLIB=NO` if it was set to work around that failure.

### C++ headers after an Xcode 26 beta upgrade (26.0)

If standard headers such as `<iostream>` cannot be found after updating from an earlier Xcode 26 beta, remove the stale Command Line Tools header directory.

```sh
sudo rm -rf /Library/Developer/CommandLineTools/usr/include/c++/v1
```

## Testing, diagnostics, and installation

### Swift Testing attachment output (26.0)

Specify a destination for Swift Testing attachments when running a package's tests.

```sh
swift test --attachments-path ./test-attachments
```

### `devicectl diagnose` collection scope (18.5)

`devicectl diagnose` now collects a sysdiagnose from the host Mac and every available device by default.

### Safari extension testing in Simulator (18.4)

Safari extensions do not appear in the iOS or visionOS simulator in this release. Test them on a device.

### URLSession in the iOS 18.3 Simulator (18.5)

Xcode 16.4 fixes the issue that caused all `URLSession` requests to time out in iOS 18.3 simulator runtimes.

### Companion watch app installation (26.0)

A watch app with `MinimumOSVersion` set to watchOS 26 and an iOS companion can fail to install through the iPhone's Watch app. Install directly to the watch from Xcode.
