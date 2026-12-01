# Realtime API

## Generally available Realtime migration

### GA client credentials and WebRTC setup

Source batches: `realtime`.

Remove the `OpenAI-Beta: realtime=v1` header. Mint ephemeral credentials for browser or mobile clients with `POST /v1/realtime/client_secrets` and establish WebRTC sessions through `/v1/realtime/calls`.

### GA session fields and response events

Source batches: `realtime`.

Set `session.type` and move output audio settings under `session.audio.output`. Update stream handlers to listen for `response.output_text.delta`, `response.output_audio.delta`, and `response.output_audio_transcript.delta`.

### Realtime safety identifier header

Source batches: `realtime`.

Send a stable, privacy-preserving per-user value in the `OpenAI-Safety-Identifier` header. With ephemeral credentials, set it on the server-side client-secret creation request. For trusted-server WebSocket or unified WebRTC connections, set it on the connection request. Send it for each session, reusing your Responses `safety_identifier` value where applicable.

## Reasoning, translation, and transcription

### Realtime reasoning and streaming speech

Source batches: `api-changelog`.

Realtime speech-to-speech sessions can use configurable reasoning. Streaming speech translation uses `/v1/realtime/translations`, and streaming speech-to-text uses `/v1/realtime/transcription_sessions`.

### Voice-agent reasoning effort

Source batches: `realtime`.

Start production voice-agent sessions that support reasoning with low effort and tune it for the application's latency budget and task complexity.

```json
{"reasoning": {"effort": "low"}}
```

### Continuous translation lifecycle

Source batches: `realtime`.

Use `gpt-realtime-translate` to stream input audio and receive translated audio and transcript deltas continuously. The incoming audio starts translation, so omit `response.create` and user-turn commits. Use WebRTC for browser media or WebSockets for server media pipelines.

### Realtime transcription model and delay

Source batches: `realtime-api`, `realtime`.

Select `gpt-realtime-whisper` for a Realtime transcription session that streams transcript deltas with configurable delay.

Choose a lower delay setting to receive partial transcripts earlier, or a higher delay setting when transcript quality matters more than latency.

## SIP routing and keypad input

### Realtime SIP routing

Source batches: `api-changelog`.

Realtime SIP has dedicated IP ranges. The public SIP hostname uses GeoIP to direct traffic to the closest region.

### Realtime DTMF reception

Source batches: `api-changelog`.

Realtime sideband connections receive keypad presses as `input_audio_buffer.dtmf_event_received` events.

## Live sessions, delegation, and standby

### Full-duplex voice sessions

Source batches: `changelog-2026-09`.

Use `gpt-live-1` on `/v1/live/sessions` to keep voice interaction running while a backend model or agent handles reasoning and tools, using Responses delegation for a Responses model or client delegation for your own backend. Voice costs $0.05 per minute, billed per second, with separate charges for backend model and tool usage.

### November Live model ID

Source batches: `changelog-2026-11`.

Set `model` to `gpt-live-1.1` in your existing `/v1/live/sessions` configuration and describe in the session prompt when to delegate to your backend.

### Standby for Live WebRTC sessions

Source batches: `changelog-2026-11`.

Configure standby for WebRTC sessions using `gpt-live-1` or `gpt-live-1.1` to pause inference during inactivity and resume it when someone speaks.

### Decisions during Live sessions

Source batches: `changelog-2026-10`.

Use native delegation to let a Live session call Decisions directly, or have your app invoke Decisions as input or output transcript deltas arrive.

### Outbound SIP calls from Live

Source batches: `changelog-2026-11`.

All organizations can place outbound SIP calls with `gpt-live-1` on `/v1/live/sessions` by connecting to a phone number through their SIP provider.

## Custom voices and language options

### Custom voices from text

Source batches: `changelog-2026-10`.

All API customers can create a custom voice from a text description through `/v1/audio/voices` and reuse it in `/v1/live/sessions`. Voice creation is free, and speech generation uses regular Live session billing.

### Additional Live voice options

Source batches: `changelog-2026-10`.

Live sessions add Nuri, Juni, and Flitz for German, Brise and Sillage for French, Nira for Hindi, Harema and Shida for Japanese, and Noeul for Korean.
