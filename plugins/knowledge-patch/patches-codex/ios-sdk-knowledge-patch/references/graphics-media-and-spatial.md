# Graphics, Media, and Spatial APIs

## Metal pipelines, residency, and validation

### Metal 4 indirect-command-buffer residency (26.0)

With Metal 4 command encoders, add render and compute pipelines that support indirect command buffers to the residency sets.

### Metal 4 debugging tools (26.0)

Metal Debugger lacks shader debugging for Metal 4 and support for its sparse resources. If Metal Shader Validation fails for a Metal 4 ray tracing pipeline, disable validation selectively for that pipeline.

## Capture and streaming

### Broadcast extension memory limit (18.5)

Broadcast extensions have a higher per-process memory limit, allowing higher-quality capture and streaming when system resources are available.

## Ranging and device support

### Background Nearby Interaction (18.4)

An app with an active Live Activity can perform Ultra Wideband ranging with Nearby Interaction while in the background.

### RealityKit device support (26.0)

On tvOS, exclude the fourth-generation Apple TV HD from RealityKit-dependent features.
