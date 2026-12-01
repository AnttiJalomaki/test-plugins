# Camera and Media

## Camera devices, sessions, and snapshots

### Camera and Doorbell device definitions (1.5.0.0)

The SDK provides the camera device-type XML definitions and adds the Doorbell device type for endpoint configuration.

### Certifiable cameras and live media (1.5)

Matter 1.5 adds a certifiable camera device category. Cameras can use WebRTC for live audio and video, including two-way communication and both local and remote access with STUN/TURN traversal.

### Camera streams, zones, and recording (1.5)

The camera model supports multiple streams, detection and privacy zones, and continuous or event-triggered recording to local or cloud storage.

### Multiple camera streams in one session (1.5.1)

A single structured camera session can carry multiple video and audio streams. It can carry a high-resolution recording stream, a lower-resolution mobile stream, and an analysis stream at the same time, and can include streams from multiple lenses.

### HEIC snapshots (1.5.1)

Camera snapshots can use HEIC alongside existing image formats, reducing bandwidth and storage use at comparable image quality.

## Stream allocation, validation, privacy, and configuration

### Camera stream allocation and startup (1.5.0.0)

Camera AV Stream Management persists allocated streams. On reuse, the allocation logic adjusts video and snapshot range parameters, and the camera starts video using the parameters of the allocated stream.

### Camera stream command validation (sdk-1.5.0.0)

Camera AV Stream Management enforces stream-usage constraints when allocating audio or video streams. The cluster validates modification and deallocation requests, including checks on the use of watermark and on-screen-display options in modify commands.

### Camera stream modification reports (sdk-1.5.0.0)

Camera AV Stream Management subscription reports now reflect modifications to video and snapshot streams.

### Camera privacy checks (1.5.0.0)

Replace the combined `IsPrivacyActive` check with the appropriate hard privacy, soft livestream privacy, or soft recording privacy check. The camera example also enables the optional `HardPrivacyModeOn` attribute.

### Optional camera overlay fields (1.5.0.0)

`WatermarkEnabled` and `OSDEnabled` are optional. Camera stream allocation and modification code must handle either field being absent.

### Camera network bandwidth units (1.5.0.0)

Pass `MaxNetworkBandwidth` in bits per second when initializing Camera AV Stream Management in the camera app. Convert existing values expressed in megabits per second before passing them to initialization.

### Camera frame-rate override (1.6.0.0)

Use `--camera-framerate` to override the camera frame rate at launch.

## Pan, tilt, and zoom

### Camera pan, tilt, and zoom responses (1.5.0.0)

Camera AV Settings bases command responses on completion of the physical PTZ action. Controllers should account for that movement when choosing a command timeout.

### PTZ home positions at rotation limits (1.5.1)

Matter 1.5.1 covers pan, tilt, and zoom installations where the camera's home position is at the edge of its rotation range. Controller position handling needs to accommodate a home position at that limit.

### Camera pan and tilt limits (1.5.1.0)

The Camera AV Settings User Level Management implementation supports the updated 1.5.1 ranges for the minimum and maximum pan and tilt limits.

## WebRTC signaling, connectivity, and data channels

### WebRTC camera signaling (1.5.0.0)

The Python camera controller supports WebRTC signaling over WebSocket. WebRTC session IDs start at zero, and `ICECandidates` and `ProvideICECandidates` populate `SDPMid` and `SDPMLineIndex`.

### WebRTC delegate and stream usage (1.5.0.0)

The WebRTC Requestor delegate is named `Delegate` in place of `WebRTCTransportRequestorDelegate`. On the Provider side, the requested `StreamUsage` must appear in `StreamUsagePriorities`.

### WebRTC ICE server settings (1.5.1.0)

The SDK parses ICE server settings and passes them to `PeerConnection`, so configured STUN and TURN servers can be used when establishing camera WebRTC sessions.

### Camera WebRTC data channels (1.6.0.0)

The camera WebRTC controller supports data channels alongside media streams.

### Deferred WebRTC offers (sdk-releases)

The v1.6.0.0 camera WebRTC implementation handles deferred offers for battery-powered devices. Controller flows should allow the offer to arrive later for those cameras.

## Push AV uploads, TLS, and recording validation

### Push AV clip uploads (1.5.0.0)

The camera example integrates the Push AV Stream Transport server with TLS certificate provisioning for clip uploads. Camera applications can use `PushAVStreamTransportDelegate` for transport integration and the SDK's session-management and validation APIs.

### TLS client-management persistence (1.5.0.0)

`TlsClientManagementCommandDelegate` persists data in nonvolatile storage, so its state can survive a restart.

### TLS Certificate Management cluster rename (1.5.1.0)

Update SDK references from `TlsCertificateManagementCluster` to `TLSCertificateManagementCluster`. The new identifier capitalizes `TLS`.

### HLS and DASH recording uploads (1.5.1)

Cameras can upload recorded video using HLS or DASH through the CMAF Interface-2 profile.

### Recording configuration validation (1.5.1)

Matter 1.5.1 rejects additional combinations of recording settings. Validate the full configuration against the 1.5.1 rules before submitting it.

### Push AV recording uploads (sdk-1.5.1.0)

The SDK updates both the Push AV Stream Transport XML and the recorded-clip upload sequence for 1.5.1. Use the XML and upload implementation from the same tag when integrating recorded-video delivery.

### Push AV analytics and HLS validation (1.6.0.0)

Push AV Stream Transport adds initial support for AV Analytics and includes validation for CMAF Interface 2 HLS uploads.

### Nullable motion zones in Push AV (sdk-releases)

Push AV Stream Transport in v1.6.0.0 handles a `null` value for `MotionZones`. Preserve that nullability when decoding transport options.

### Push AV DASH manifests (2026-09-project-chip-connectedhomeip-release-notes)

The SDK generates corrected DASH/CMAF MPD manifests for live playback of Push AV streams.

## TV casting passcodes and account sessions

### Commissioner-generated passcodes in TV casting (sdk-v1.4.2.0)

The Android `tv-casting-app` supports User Directed Commissioning with a commissioner-generated passcode. Both the Linux and Android examples support the Commissioner Passcode field, and the Linux example adds support for the v1.3 `IdentificationDeclaration` message.

### User Directed Commissioning passcode display (1.5.0.0)

User Directed Commissioning messages can carry the passcode display length. Use the supplied length when rendering a commissioner-generated passcode, including any leading zeroes needed to fill it.

### Commissioner passcode readiness (sdk-releases)

The TV casting commissioner passcode flow accepts `CommissionerPasscodeReady` in v1.4.0.0 and v1.4.2.0.

### Account Login commands (sdk-v1.4.2.0)

The SDK supports the `AccountLogin` cluster's `Login` and `Logout` commands for starting and ending an application account session.

## Chimes and intercoms

### Controller-selected chime sounds (1.5.1)

A controller can request a specific chime sound, allowing different sounds for different doorbells or contexts.

### Integrated intercom chimes (1.5.1)

Intercom requirements clarify signaling and support chimes built into the intercom.

### Chime playback triggers (1.5.1-update-2)

Matter automations can use the start of chime playback as a trigger.

## Media cluster interfaces

### Media File Management (2026-09-project-chip-connectedhomeip-release-notes)

Cluster `0x0511` adds Media File Management XML, generated stubs, and a server delegate interface for applications implementing the cluster.

### Audio Control (2026-09-project-chip-connectedhomeip-release-notes)

The SDK adds generated Audio Control attribute definitions and command handlers.
