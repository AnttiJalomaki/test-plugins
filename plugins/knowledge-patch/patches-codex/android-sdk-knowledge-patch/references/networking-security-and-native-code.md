# Networking, Security, and Native Code

## Local networks and profile boundaries

### Local-network protection testing (api-36)

On Android 16, opt in with the command below and reboot to test LAN socket failures without Nearby devices access, including native sockets, host-app WebView traffic, and multicast. The test applies within the app process, so operations performed out of process through APIs such as `NsdManager` are exempt during this phase.

```sh
adb shell am compat enable RESTRICT_LOCAL_NETWORK com.example.app
adb reboot
```

Declare `android.permission.NEARBY_WIFI_DEVICES` and grant Nearby devices access in Settings to restore LAN access while the test is enabled.

### Local network access requires a runtime grant (api-37)

Apps targeting API 37 or higher must declare and request `android.permission.ACCESS_LOCAL_NETWORK` for direct LAN discovery and connections. It belongs to `NEARBY_DEVICES`, so an existing grant in that group avoids another prompt, and system-mediated device pickers can provide access without requesting the permission.

### Cross-profile loopback is blocked (api-37)

Android 17 blocks loopback traffic between profiles by default, regardless of the app's target SDK. A loopback server and its client can still communicate inside a single profile.

## TLS, certificate transparency, and cleartext configuration

### TLS Client Hello encryption (api-37)

At target API 37 or higher, a networking library with Encrypted Client Hello support uses it with compatible servers and sends ECH GREASE when negotiation is unavailable. Set the `<domainEncryption>` mode to `enabled` or `disabled` in Network Security Configuration under `<base-config>` or `<domain-config>`.

### Certificate transparency defaults to enabled (api-37)

Android 17 enables certificate transparency by default for apps targeting API 37 or higher.

### Cleartext traffic configuration (api-37)

A future target SDK will deprecate `android:usesCleartextTraffic`. Migrate HTTP exceptions to per-domain Network Security Configuration, and also set `android:usesCleartextTraffic="true"` if the app still supports API levels below 24.

## Intent matching

### Receiver-controlled intent matching (api-36)

At target API 36, the receiving app can enforce stricter cross-app intent matching so explicit intents must match the target component’s filters and filter matching requires an action. Components can override the app-wide setting with `none` or use `enforceIntentFilter|allowNullAction` to permit actionless matches.

```xml
<application android:intentMatchingFlags="enforceIntentFilter">
    <!-- App components -->
</application>
```

## Native libraries, GPU access, and direct NPU access

### 4 KB app compatibility on 16 KB devices (api-36)

Android 16 can automatically run eligible 4 KB-aligned apps in compatibility mode on 16 KB devices and displays a launch dialog. Compile with SDK 36 and enable `android:pageSizeCompat` in the manifest to suppress the dialog when using this mode.

### Mali GPU driver access (api-36)

On devices that enforce Android 16’s Mali GPU policy, production builds block development-only and deprecated GPU IOCTLs and reserve profiling IOCTLs for the shell or debuggable apps. A SELinux `ioctl` denial on `/dev/mali0` can identify affected direct driver calls.

### Dynamically loaded native files must be read-only (api-37)

For apps targeting API 37 or higher, `System.load()` throws `UnsatisfiedLinkError` if the native library file is writable.

### Direct NPU access requires a declared feature (api-37)

Apps targeting API 37 or higher must declare the `FEATURE_NEURAL_PROCESSING_UNIT` hardware feature to access the NPU directly.

## Keys, signing, and cryptographic providers

### Per-app Android Keystore limits (api-37)

Android 17 caps non-system apps targeting API 37 or higher at 50,000 keys and other apps at 200,000. Creation beyond the limit throws `KeyStoreException`, with `getNumericErrorCode()` returning `ERROR_TOO_MANY_KEYS` at target API 37 or higher and `ERROR_INCORRECT_USAGE` at lower targets.

### APK Signature Scheme v3.2 (api-37)

Android 17 introduces APK Signature Scheme v3.2 for hybrid signing with RSA or elliptic-curve signatures and ML-DSA.

### Public HPKE provider interface (api-37)

Cryptographic providers can implement Hybrid Public Key Encryption through a public service provider interface on Android 17.

## Carrier streaming rates

### Carrier streaming-rate queries (api-37)

Use `getStreamingAppMaxDownlinkKbps()` and `getStreamingAppMaxUplinkKbps()` to query carrier-allocated maximum streaming rates.
