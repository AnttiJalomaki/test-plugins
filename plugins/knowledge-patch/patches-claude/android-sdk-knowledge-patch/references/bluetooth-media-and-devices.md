# Bluetooth, Media, and Device Integration

## Bluetooth bonds, sockets, and companion associations

### Bluetooth bond-loss and recovery signals (Android 16; api-36)

On Android 16, the updated bond-loss flow disconnects a peripheral that fails authentication on reconnect, retains the local bond, and prompts the user to pair again. At target API 36, use `ACTION_KEY_MISSING` to detect the loss and later successful encryption reported by `ACTION_ENCRYPTION_CHANGE` to detect recovery, retaining legacy handling on devices that omit the missing-key broadcast.

### Automatic Bluetooth re-pairing changes bond-loss signals (Android 17; api-37)

On Android 17, `ACTION_PAIRING_REQUEST` includes `EXTRA_PAIRING_CONTEXT` to identify a system-initiated re-pairing attempt. The system sends `ACTION_KEY_MISSING` only if automatic re-pairing fails.

### Removing a companion device’s Bluetooth bond (Android 16; api-36)

On Android 16, apps targeting API 36 can unpair a Bluetooth device using its Companion Device Manager association ID. Observe bond changes through `ACTION_BOND_STATE_CHANGED`.

```kotlin
context.getSystemService(CompanionDeviceManager::class.java)?.removeBond(associationId)
```

### Companion discovery timeout callback changes (Android 16; api-36)

On Android 16, companion apps receive `RESULT_USER_REJECTED` when the user dismisses the system timeout dialog, replacing direct delivery of `RESULT_DISCOVERY_TIMEOUT`. Discovery stops at 20 seconds if at least one device was found by then and can continue longer if none were found.

### RFCOMM disconnects return end-of-stream (Android 17; api-37)

At target API 37 or higher, an RFCOMM `BluetoothSocket` input stream returns `-1` when the socket closes or drops. Exit the read loop on `-1` even if it already handles `IOException`.

### Companion association profiles and extra permissions (Android 17; api-37)

Companion Device Manager adds medical-device and fitness-tracker profiles. Use `setExtraPermissions` to include nearby permissions in the association dialog.

### Cross-device handoff (Android 17; api-37)

Android 17 adds a Handoff API through `CompanionDeviceManager` for resuming app state on another device.

## Ranging and carrier streaming rates

### New ranging modes (Android 17; api-37)

Android 17 adds UWB downlink time difference of arrival (DL-TDOA) for indoor navigation and Wi-Fi proximity detection.

### Carrier streaming-rate queries (Android 17; api-37)

Use `getStreamingAppMaxDownlinkKbps()` and `getStreamingAppMaxUplinkKbps()` to query carrier-allocated maximum streaming rates.

## Audio lifecycle, routing, and video encoding

### Background audio requires an eligible lifecycle (Android 17; api-37)

On Android 17, playback and volume changes attempted outside an eligible lifecycle fail silently, and audio focus returns `AUDIOFOCUS_REQUEST_FAILED`. For apps targeting API 37 or higher, background audio requires a running foreground service plus either while-in-use capabilities or exact alarm permission for a stream using `USAGE_ALARM`.

### LE Audio hearing-aid device category (Android 17; api-37)

Route classification can distinguish LE Audio hearing aids from generic LE Audio headsets using `AudioDeviceInfo.TYPE_BLE_HEARING_AID`.

### Constant-quality video recording (Android 17; api-37)

Use `MediaRecorder.setVideoEncodingQuality()` to configure constant-quality video encoding.

### Verify temporal layering after configuring an encoder (Android 17; api-37)

After configuring the video encoder on Android 17, check `getOutputFormat()` to confirm temporal layering support.

### VVC media support (Android 17; api-37)

Android 17 adds platform support for Versatile Video Coding (H.266).

### xHE-AAC software encoding (Android 17; api-37)

`c2.android.xheaac.encoder` is a system-provided xHE-AAC encoder with support for loudness metadata.

## Photo picker and camera capture

### Photo picker portrait grid (Android 17; api-37)

`PhotoPickerUiCustomizationParams` can change the picker grid from the default 1:1 square cells to a 9:16 portrait layout.

### RAW14 capture (Android 17; api-37)

Use `ImageFormat.RAW14` to capture 14-bit RAW images on compatible camera sensors.

### Vendor-defined camera extensions (Android 17; api-37)

Camera extensions can include vendor-defined modes. Query the mode with `isExtensionSupported(int)` before using it.

### Camera device types (Android 17; api-37)

Android 17 adds camera APIs that distinguish built-in, external USB, and virtual cameras.

### Camera session output updates (Android 17; api-37)

Use `CameraCaptureSession.updateOutputConfigurations()` to change outputs when switching use cases without closing the session.
