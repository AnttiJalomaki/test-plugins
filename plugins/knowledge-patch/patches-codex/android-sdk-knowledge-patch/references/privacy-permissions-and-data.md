# Privacy, Permissions, and App Data

## Health permissions and session location

### Granular health sensor permissions (api-36)

At target API 36, APIs that required `BODY_SENSORS` or `BODY_SENSORS_BACKGROUND`, including heart-rate sensors and health foreground services, require the corresponding `android.permission.health` permissions such as `READ_HEART_RATE` for while-in-use access and `READ_HEALTH_DATA_IN_BACKGROUND` for background access. Mobile apps must declare an activity that displays the privacy policy to retain the granular grants.

### Session location grant through a system button (api-37)

The system-rendered location button can be embedded through Jetpack and grants precise location for the current session when tapped. It requires `USE_LOCATION_BUTTON`.

## Selected media, sharing, and capture grants

### Selected-media access can revoke app-owned media (api-36)

On Android 16, when users grant limited photo and video access to an app targeting API 36 or higher, the picker preselects app-owned media. Deselecting those items also revokes the app’s access to them.

### Explicit URI grants for sharing and image capture (api-37)

Android 17 can flag implicit URI permission grants ahead of their removal in Android 18. Add `FLAG_GRANT_READ_URI_PERMISSION` to `ACTION_SEND` and `ACTION_SEND_MULTIPLE`, and add both read and write grant flags to `ACTION_IMAGE_CAPTURE`.

```kotlin
StrictMode.setVmPolicy(
    StrictMode.VmPolicy.Builder()
        .detectImplicitUriPermissionGrant()
        .penaltyLog()
        .build()
)
```

### Photo picker portrait grid (api-37)

`PhotoPickerUiCustomizationParams` can change the picker grid from the default 1:1 square cells to a 9:16 portrait layout.

## SMS codes and password visibility

### SMS OTP access can be delayed by three hours (api-37)

On Android 17, unverified recipients of WebOTP messages face a three-hour delay regardless of target SDK, and at target API 37 or higher the delay also applies to standard SMS OTPs for most apps. The system withholds `SMS_RECEIVED_ACTION` and filters SMS provider queries during the delay, so migrate code extraction to SMS Retriever or SMS User Consent.

### Password visibility follows the input device (api-37)

At target API 37 or higher, `show_passwords_physical` hides every password character by default for physical input, while touchscreen input follows `show_passwords_touch`. Standard fields handle the settings automatically, and custom password fields can use `ShowSecretsSetting`.

## Contacts columns and SQL validation

### Contact account columns move out of the data view (api-37)

At target API 37 or higher, fetch `ACCOUNT_NAME`, `ACCOUNT_TYPE`, and `ACCOUNT_TYPE_AND_DATA_SET` from `ContactsContract.RawContacts`, joining on `ContactsContract.Data.RAW_CONTACT_ID`.

### Contacts queries without permission use strict SQL checks (api-37)

At target API 37 or higher, queries against `ContactsContract.Data` without `READ_CONTACTS` are subject to `StrictColumns` and `StrictGrammar`. Unsupported columns or query expressions cause the query to throw.
