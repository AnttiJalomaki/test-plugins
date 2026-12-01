# Security, Networking, and Data Access

## Local networks and profile boundaries

### Local-network protection testing (Android 16; api-36)

On Android 16, opt in with the command below and reboot to test LAN socket failures without Nearby devices access, including native sockets, host-app WebView traffic, and multicast. The test applies within the app process, so operations performed out of process through APIs such as `NsdManager` are exempt during this phase.

```sh
adb shell am compat enable RESTRICT_LOCAL_NETWORK com.example.app
adb reboot
```

Declare `android.permission.NEARBY_WIFI_DEVICES` and grant Nearby devices access in Settings to restore LAN access while the test is enabled.

### Local network access requires a runtime grant (Android 17; api-37)

Apps targeting API 37 or higher must declare and request `android.permission.ACCESS_LOCAL_NETWORK` for direct LAN discovery and connections. It belongs to `NEARBY_DEVICES`, so an existing grant in that group avoids another prompt, and system-mediated device pickers can provide access without requesting the permission.

### Cross-profile loopback is blocked (Android 17; api-37)

Android 17 blocks loopback traffic between profiles by default, regardless of the app's target SDK. A loopback server and its client can still communicate inside a single profile.

## Cross-app intent matching, launches, and URI grants

### Receiver-controlled intent matching (Android 16; api-36)

At target API 36, the receiving app can enforce stricter cross-app intent matching so explicit intents must match the target component’s filters and filter matching requires an action. Components can override the app-wide setting with `none` or use `enforceIntentFilter|allowNullAction` to permit actionless matches.

```xml
<application android:intentMatchingFlags="enforceIntentFilter">
    <!-- App components -->
</application>
```

### Background activity launch restrictions extend to IntentSender (Android 17; api-37)

At target API 37 or higher, account for background activity launch restrictions when using `IntentSender`. Replace `MODE_BACKGROUND_ACTIVITY_START_ALLOWED` with a scoped opt-in such as `MODE_BACKGROUND_ACTIVITY_START_ALLOW_IF_VISIBLE` when the launch should depend on caller visibility.

### Explicit URI grants for sharing and image capture (Android 17; api-37)

Android 17 can flag implicit URI permission grants ahead of their removal in Android 18. Add `FLAG_GRANT_READ_URI_PERMISSION` to `ACTION_SEND` and `ACTION_SEND_MULTIPLE`, and add both read and write grant flags to `ACTION_IMAGE_CAPTURE`.

```kotlin
StrictMode.setVmPolicy(
    StrictMode.VmPolicy.Builder()
        .detectImplicitUriPermissionGrant()
        .penaltyLog()
        .build()
)
```

## Health, location, and selected-media access

### Granular health sensor permissions (Android 16; api-36)

At target API 36, APIs that required `BODY_SENSORS` or `BODY_SENSORS_BACKGROUND`, including heart-rate sensors and health foreground services, require the corresponding `android.permission.health` permissions such as `READ_HEART_RATE` for while-in-use access and `READ_HEALTH_DATA_IN_BACKGROUND` for background access. Mobile apps must declare an activity that displays the privacy policy to retain the granular grants.

### Selected-media access can revoke app-owned media (Android 16; api-36)

On Android 16, when users grant limited photo and video access to an app targeting API 36 or higher, the picker preselects app-owned media. Deselecting those items also revokes the app’s access to them.

### Session location grant through a system button (Android 17; api-37)

The system-rendered location button can be embedded through Jetpack and grants precise location for the current session when tapped. It requires `USE_LOCATION_BUTTON`.

## OTP, password visibility, and contacts

### SMS OTP access can be delayed by three hours (Android 17; api-37)

On Android 17, unverified recipients of WebOTP messages face a three-hour delay regardless of target SDK, and at target API 37 or higher the delay also applies to standard SMS OTPs for most apps. The system withholds `SMS_RECEIVED_ACTION` and filters SMS provider queries during the delay, so migrate code extraction to SMS Retriever or SMS User Consent.

### Password visibility follows the input device (Android 17; api-37)

At target API 37 or higher, `show_passwords_physical` hides every password character by default for physical input, while touchscreen input follows `show_passwords_touch`. Standard fields handle the settings automatically, and custom password fields can use `ShowSecretsSetting`.

### Contact account columns move out of the data view (Android 17; api-37)

At target API 37 or higher, fetch `ACCOUNT_NAME`, `ACCOUNT_TYPE`, and `ACCOUNT_TYPE_AND_DATA_SET` from `ContactsContract.RawContacts`, joining on `ContactsContract.Data.RAW_CONTACT_ID`.

### Contacts queries without permission use strict SQL checks (Android 17; api-37)

At target API 37 or higher, queries against `ContactsContract.Data` without `READ_CONTACTS` are subject to `StrictColumns` and `StrictGrammar`. Unsupported columns or query expressions cause the query to throw.

## Transport security, keys, and signing

### TLS Client Hello encryption (Android 17; api-37)

At target API 37 or higher, a networking library with Encrypted Client Hello support uses it with compatible servers and sends ECH GREASE when negotiation is unavailable. Set the `<domainEncryption>` mode to `enabled` or `disabled` in Network Security Configuration under `<base-config>` or `<domain-config>`.

### Certificate transparency defaults to enabled (Android 17; api-37)

Android 17 enables certificate transparency by default for apps targeting API 37 or higher.

### Cleartext traffic configuration (Android 17; api-37)

A future target SDK will deprecate `android:usesCleartextTraffic`. Migrate HTTP exceptions to per-domain Network Security Configuration, and also set `android:usesCleartextTraffic="true"` if the app still supports API levels below 24.

### Per-app Android Keystore limits (Android 17; api-37)

Android 17 caps non-system apps targeting API 37 or higher at 50,000 keys and other apps at 200,000. Creation beyond the limit throws `KeyStoreException`, with `getNumericErrorCode()` returning `ERROR_TOO_MANY_KEYS` at target API 37 or higher and `ERROR_INCORRECT_USAGE` at lower targets.

### APK Signature Scheme v3.2 (Android 17; api-37)

Android 17 introduces APK Signature Scheme v3.2 for hybrid signing with RSA or elliptic-curve signatures and ML-DSA.

### Public HPKE provider interface (Android 17; api-37)

Cryptographic providers can implement Hybrid Public Key Encryption through a public service provider interface on Android 17.

## Native libraries and direct hardware access

### Dynamically loaded native files must be read-only (Android 17; api-37)

For apps targeting API 37 or higher, `System.load()` throws `UnsatisfiedLinkError` if the native library file is writable.

### Direct NPU access requires a declared feature (Android 17; api-37)

Apps targeting API 37 or higher must declare the `FEATURE_NEURAL_PROCESSING_UNIT` hardware feature to access the NPU directly.

### Mali GPU driver access (Android 16; api-36)

On devices that enforce Android 16’s Mali GPU policy, production builds block development-only and deprecated GPU IOCTLs and reserve profiling IOCTLs for the shell or debuggable apps. A SELinux `ioctl` denial on `/dev/mali0` can identify affected direct driver calls.
