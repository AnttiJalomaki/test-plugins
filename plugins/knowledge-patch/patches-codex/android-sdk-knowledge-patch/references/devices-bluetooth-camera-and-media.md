# Devices, Bluetooth, Camera, and Media

## Bluetooth bonds, discovery, and socket reads

### Bluetooth bond-loss and recovery signals (api-36)

On Android 16, the updated bond-loss flow disconnects a peripheral that fails authentication on reconnect, retains the local bond, and prompts the user to pair again. At target API 36, use `ACTION_KEY_MISSING` to detect the loss and later successful encryption reported by `ACTION_ENCRYPTION_CHANGE` to detect recovery, retaining legacy handling on devices that omit the missing-key broadcast.

### Automatic Bluetooth re-pairing changes bond-loss signals (api-37)

On Android 17, `ACTION_PAIRING_REQUEST` includes `EXTRA_PAIRING_CONTEXT` to identify a system-initiated re-pairing attempt. The system sends `ACTION_KEY_MISSING` only if automatic re-pairing fails.

### Removing a companion device’s Bluetooth bond (api-36)

On Android 16, apps targeting API 36 can unpair a Bluetooth device using its Companion Device Manager association ID. Observe bond changes through `ACTION_BOND_STATE_CHANGED`.

```kotlin
context.getSystemService(CompanionDeviceManager::class.java)?.removeBond(associationId)
```

### Companion discovery timeout callback changes (api-36)

On Android 16, companion apps receive `RESULT_USER_REJECTED` when the user dismisses the system timeout dialog, replacing direct delivery of `RESULT_DISCOVERY_TIMEOUT`. Discovery stops at 20 seconds if at least one device was found by then and can continue longer if none were found.

### RFCOMM disconnects return end-of-stream (api-37)

At target API 37 or higher, an RFCOMM `BluetoothSocket` input stream returns `-1` when the socket closes or drops. Exit the read loop on `-1` even if it already handles `IOException`.

## Companion associations, handoff, and ranging

### Companion association profiles and extra permissions (api-37)

Companion Device Manager adds medical-device and fitness-tracker profiles. Use `setExtraPermissions` to include nearby permissions in the association dialog.

### Cross-device handoff (api-37)

Android 17 adds a Handoff API through `CompanionDeviceManager` for resuming app state on another device.

### New ranging modes (api-37)

Android 17 adds UWB downlink time difference of arrival (DL-TDOA) for indoor navigation and Wi-Fi proximity detection.

## Camera capture and session control

### RAW14 capture (api-37)

Use `ImageFormat.RAW14` to capture 14-bit RAW images on compatible camera sensors.

### Vendor-defined camera extensions (api-37)

Camera extensions can include vendor-defined modes. Query the mode with `isExtensionSupported(int)` before using it.

### Camera device types (api-37)

Android 17 adds camera APIs that distinguish built-in, external USB, and virtual cameras.

### Camera session output updates (api-37)

Use `CameraCaptureSession.updateOutputConfigurations()` to change outputs when switching use cases without closing the session.

## Media encoding and audio routes

### Constant-quality video recording (api-37)

Use `MediaRecorder.setVideoEncodingQuality()` to configure constant-quality video encoding.

### Verify temporal layering after configuring an encoder (api-37)

After configuring the video encoder on Android 17, check `getOutputFormat()` to confirm temporal layering support.

### VVC media support (api-37)

Android 17 adds platform support for Versatile Video Coding (H.266).

### xHE-AAC software encoding (api-37)

`c2.android.xheaac.encoder` is a system-provided xHE-AAC encoder with support for loudness metadata.

### LE Audio hearing-aid device category (api-37)

Route classification can distinguish LE Audio hearing aids from generic LE Audio headsets using `AudioDeviceInfo.TYPE_BLE_HEARING_AID`.
