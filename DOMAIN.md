# Domain Concepts

Core vocabulary and rules for Milestone 1 of Real-Time Speech Engine. Terms match identifiers in
`src/engine/**`; when you introduce a new domain term in code, add it here.

## Audio and VAD terms

- **Voice Activity Detection (VAD)** — deciding, per short audio frame, whether the audio contains human speech.
  This project uses Silero VAD v5 (`silero_vad_v5.onnx`), which outputs a speech probability per frame. No
  transcription or speaker identification is performed.
- **Frame** — 512 mono samples at 16 kHz (32 ms) for Silero v5 (`VAD_FRAME_SAMPLES`). Microphones usually run at
  another native rate (e.g. 48 kHz), resampled by `@ricky0123/vad-web`'s AudioWorklet to 16 kHz before framing.
  All segment lengths must be whole multiples of 512 samples.
- **Speech probability / thresholds** — each frame yields `isSpeech ∈ [0, 1]`.
  - `positiveSpeechThreshold` (default 0.3): frame is speech when probability ≥ threshold.
  - `negativeSpeechThreshold` (default 0.25): frame counts as silence when probability < threshold. Must be ≤
    positive threshold.
- **Speech start (provisional)** — the first frame over the positive threshold. The engine transitions to
  `speaking` and emits `onSpeechStart`. It is provisional because the utterance may end up too short.
- **Redemption window (`redemptionMs`, default 1400)** — how long the probability must stay below the negative
  threshold before speech end is declared. Brief pauses shorter than this do not split a segment. Trailing frames
  during this window are included in the segment audio.
- **Pre-speech padding (`preSpeechPadMs`, default 800)** — audio buffered before the first speech frame is
  prepended to the segment so the start of the word is not clipped.
- **Minimum speech (`minSpeechMs`, default 400)** — a speech run with fewer speech frames than this is a
  **misfire**: `onVADMisfire` fires instead of `onSpeechEnd`, no segment is created, and activity returns to
  `listening`.
- **Speech segment (`SpeechSegment`)** — a completed speech run as a contiguous 16 kHz mono `Float32Array` plus
  metadata:
  - `id` — unique per engine instance, increasing from 1 (never reused, even after eviction/clear).
  - `audio` — mono PCM samples in `[-1, 1]` at `sampleRate`.
  - `sampleRate` — always `TARGET_SAMPLE_RATE` = 16000 while only v5 is supported.
  - `sampleCount` — `audio.length`, multiple of 512.
  - `durationMs` — `sampleCount / 16000 * 1000`. Includes pre-speech pad and trailing redemption silence, so it is
    normally longer than `endedAt - startedAt` of the speech itself.
  - `startedAt` / `endedAt` — wall-clock epoch milliseconds when `onSpeechStart` / `onSpeechEnd` fired (browser
    `Date.now()`).
- **Segment summary (`SpeechSegmentSummary`)** — segment metadata without `audio`, used in snapshots and UI.
- **Segment history** — in-memory list of the most recent segments, bounded by `maxSegments` (default 50).
  Overflow drops the oldest; `clearSegments()` drops all. Not persisted.

## Engine lifecycle terms

- **Initialization status (`initStatus`)** — `uninitialized` → `initializing` → `ready`, or `error` on failure
  (retryable via `initialize()` again). `dispose()` resets to `uninitialized`. Initialization loads the model and
  starts the inference worker but does not touch the microphone.
- **Activity (`activity`)** — `idle` (not capturing), `listening` (capturing, no speech), `speaking` (speech
  detected; awaiting end or misfire).
- **Microphone status (`microphone`)** — `idle` (no stream), `active` (stream running), `denied`
  (permission refused), `unavailable` (no device/unreadable/overconstrained), `unsupported` (API missing or
  insecure context).
- **Speech engine (`SpeechEngine`)** — the public facade created by `createSpeechEngine(config)`; coordinates
  microphone, VAD and segment storage and emits events. Framework-independent.
- **Starting / listening** — `start()` acquires the microphone and begins VAD; it is idempotent while running.
- **Stopping** — `stop()` releases the microphone and resets VAD state. With `submitUserSpeechOnPause: true`
  (default) speech in progress at stop time is finalized: if it meets `minSpeechMs` a segment is emitted, otherwise
  it is discarded as a misfire.
- **Disposing** — `dispose()` releases model/worker session, microphone, clears segments and returns the engine to
  `uninitialized`. It is not terminal; the engine can be initialized again.

## Errors and events

- **Events**: `speechStart { timestamp }`, `speechEnd (segment)`, `stateChange (snapshot)`, `error
  (SpeechEngineError)`.
- **`SpeechEngineError.code`** — `not-supported`, `permission-denied`, `not-found`, `not-readable`,
  `overconstrained`, `unknown` (from microphone capture), `microphone-ended` (track ended externally),
  `initialization` (asset/model load failure), `invalid-state` (e.g. VAD not loaded, stream missing),
  `invalid-audio` (segment length not frame-aligned), `configuration` (invalid config values), `runtime` (other
  errors, including VAD start failures).
- **Reported error** — surfaced both in `snapshot.error` and via `onError`; awaited lifecycle calls also reject
  with the same error. Cleared by a successful `initialize()`/`start()` and on `dispose()`.

## Playback terms

- **Segment playback** — dashboard feature that plays a stored segment through a browser `AudioContext`,
  copying its samples into an `AudioBuffer` at the segment's sample rate. One segment plays at a time; label
  toggles Play/Stop. Playback is local and does not alter the stored segment.

## Scope boundaries (business rules)

In scope for Milestone 1: microphone capture and errors, Silero VAD v5 detection with configurable thresholds and
timing, 16 kHz segment extraction and bounded in-memory history, dashboard, local playback, offline self-hosted
assets, automated browser verification.

Out of scope (not to be added under this milestone): speech-to-text / transcription, Whisper/Moonshine/OpenAI or
any cloud inference, backend APIs, WebSockets, authentication, database storage, audio upload, multi-speaker
diarization, persistent history.
