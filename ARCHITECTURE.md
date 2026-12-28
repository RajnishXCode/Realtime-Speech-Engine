# Architecture

This document describes the **implemented** architecture of Real-Time Speech Engine at commit `2737815`
(Milestone 1). Proposed improvements are collected separately at the end and marked as such.

## 1. System overview

The application is a single Next.js App Router page. All audio processing happens in the browser; the server only
serves the static page, JS chunks and files from `public/`. There are no API routes, server actions, middleware,
WebSockets or databases.

```mermaid
flowchart LR
  subgraph Browser["Browser (same origin)"]
    Mic["Microphone\n(getUserMedia, native rate, e.g. 48 kHz)"]
    Worklet["AudioWorklet: vad-helper-worklet\n(package vad.worklet.bundle.min.js)\nresample to 16 kHz + frame into 512 samples"]
    Main["Main thread\nMicVAD / FrameProcessor\nSpeechEngine + SegmentManager\nReact dashboard"]
    ORTWorker["Dedicated Web Worker\nort-wasm-proxy-worker\nONNX Runtime WASM + Silero VAD v5"]
    Playback["AudioContext playback\n(AudioBufferSourceNode)"]

    Mic -->|MediaStream track| Worklet
    Worklet -->|"postMessage AUDIO_FRAME (transfer ArrayBuffer)"| Main
    Main -->|"postMessage run (transfer input tensor buffers)"| ORTWorker
    ORTWorker -->|"postMessage outputs (transfer result buffers)"| Main
    Main -->|speech-start / segment metadata| Playback
  end
  Server["Next.js server\nstatic page, /_next/static, /public"] -.->|HTTP GET/HEAD same origin| Browser
```

Worker and asset roles (each is a distinct mechanism):

| Component | Runs on | Responsibility | Defined by |
| --- | --- | --- | --- |
| `vad-helper-worklet` (AudioWorklet) | Audio rendering thread | Captures mic audio, resamples to 16 kHz, cuts 512-sample frames | `@ricky0123/vad-web` (copied to `public/models/vad/vad.worklet.bundle.min.js`) |
| `MicVAD` + `FrameProcessor` | Main thread | Buffers frames, calls the model wrapper per frame, applies thresholds/timing, emits speech events | `@ricky0123/vad-web` |
| `ort-wasm-proxy-worker` (Web Worker) | Worker thread | Owns the ONNX Runtime WASM instance, the model session and every `session.run` | ONNX Runtime Web 1.31.1 proxy mode |
| `SpeechEngine` | Main thread | Public API, lifecycle queue, state snapshot, event fan-out, error mapping | `src/engine/pipeline/speech-engine.ts` |
| `SegmentManager` | Main thread | Validates and stores completed segments, caps history | `src/engine/pipeline/segment-manager.ts` |

Important terminology: the **only** Web Worker is the ONNX Runtime proxy worker. The AudioWorklet is an audio
thread worklet, not a Web Worker. There is no custom inference worker in this repository.

## 2. Source layout and module responsibilities

```
src/app/page.tsx                    "use client" dashboard; wires hooks to presentational components
src/app/layout.tsx                  Root layout, Geist fonts via next/font/google, metadata
src/components/audio-controls.tsx   Initialize / Start / Stop / Dispose buttons (state-driven disabled flags)
src/components/speech-indicator.tsx Status list: engine, microphone, VAD activity, rates, counts, error
src/components/segment-list.tsx     Segment metadata table with Play/Stop per row and Clear
src/hooks/use-speech-engine.ts      Creates one SpeechEngine per component, useSyncExternalStore subscription,
                                    disposes on unmount, exposes actions
src/hooks/use-segment-playback.ts   Shared playback AudioContext, plays segment audio by id, stop/unmount cleanup
src/engine/audio/microphone.ts      getUserMedia wrapper, device listing, typed MicrophoneError, stream release
src/engine/vad/silero-vad.ts        MicVAD creation/configuration, asset presence check, VadController lifecycle
src/engine/vad/runtime/             GENERATED patched "onnxruntime-web/wasm" runtime module (aliased in next.config.ts)
src/engine/pipeline/segment-manager.ts  Segment validation, IDs, 16 kHz metadata, maxSegments eviction
src/engine/pipeline/speech-engine.ts    SpeechEngine implementation (state machine, queue, events, errors)
src/engine/types/audio.ts           TARGET_SAMPLE_RATE=16000, VAD_FRAME_SAMPLES=512, SpeechSegment
src/engine/types/engine.ts          Config + defaults, snapshot, events, error codes, SpeechEngineError
```

Dependency direction: `components` → `hooks` → `engine/pipeline` → `engine/vad`, `engine/audio`, `engine/types`.
Nothing under `src/engine/` imports React, Next or `src/hooks`, `src/components`.

## 3. Audio capture pipeline

1. The dashboard's Start button calls `engine.start()`.
2. `SpeechEngine.start()` first calls `initialize()` if needed (assets check + model load), then
   `requestMicrophoneStream(config.microphone)` (`src/engine/audio/microphone.ts`):
   - Fails with `not-supported` if `navigator.mediaDevices.getUserMedia` is missing (unsupported browser or
     insecure context).
   - Enumerates `audioinput` devices; none → `not-found`.
   - Calls `getUserMedia({ audio: { channelCount: 1, echoCancellation: true, noiseSuppression: true,
     autoGainControl: true } })`; browser `DOMException` names are mapped to `MicrophoneError` codes
     (`permission-denied`, `not-found`, `not-readable`, `overconstrained`, `unknown`).
   - Reads the native rate from `track.getSettings().sampleRate` for display (`microphoneSampleRate`).
3. The stream is handed to the VAD. `silero-vad.ts` supplies `getStream` and `resumeStream` callbacks that return
   the stream the engine just acquired (`pendingStream`); `pauseStream` stops all tracks via
   `releaseMicrophoneStream`. The engine — not `vad-web` — owns permission handling and error reporting.
4. A `ended` listener on the audio track calls `handleMicrophoneEnded()`: reports `microphone-ended` and queues
   `stop()` so the engine returns to idle.

Only one stream is ever held: `start()` is a no-op while `activity !== "idle"`, and all lifecycle calls are
serialized (section 9). `stop()` stops every track and disconnects the source node; the next `start()` acquires a
fresh stream from the same `MicVAD` instance.

## 4. Resampling and framing

There is **no custom DSP** in this repository. `@ricky0123/vad-web` does capture, resampling and framing:

- With AudioWorklet support (default `processorType: "auto"`), the package registers `vad.worklet.bundle.min.js`
  (`/models/vad/vad.worklet.bundle.min.js`) on an `AudioContext` created by `MicVAD` inside `start()`. The worklet's
  `Resampler` converts the context's native rate (e.g. 48 kHz) to **16 kHz** by box averaging and emits
  `Float32Array(512)` frames (32 ms each, for Silero v5). The package falls back to `ScriptProcessorNode` with the
  same `Resampler` if AudioWorklet is unavailable.
- Each frame is posted to the main thread as a transferable `ArrayBuffer` (`AUDIO_FRAME`), wrapped in a new
  `Float32Array` and passed to `FrameProcessor.process()`.
- The audio context's native rate is resampled; the microphone's reported native rate is only displayed in the UI.
  The headless test showed `microphoneSampleRate = 48000 Hz` with segments at 16 kHz.

## 5. Silero VAD integration

`createSileroVad(config, handlers)` in `src/engine/vad/silero-vad.ts` dynamically imports `@ricky0123/vad-web` and
calls `MicVAD.new({...})` with:

| Option | Value |
| --- | --- |
| `startOnLoad` | `false` (model loads at `initialize()`, microphone only at `start()`) |
| `model` | `"v5"` → `silero_vad_v5.onnx` |
| `baseAssetPath`, `onnxWASMBasePath` | `"/models/vad/"` |
| `getStream`, `resumeStream` | return the engine-supplied stream |
| `pauseStream` | `releaseMicrophoneStream(stream)` |
| `positiveSpeechThreshold` … `submitUserSpeechOnPause` | from `VadConfig` (defaults in `src/engine/types/engine.ts`) |
| `onSpeechStart`, `onSpeechEnd`, `onVADMisfire` | forwarded to `SpeechEngine` handlers, guarded by a `vadToken` |
| `onFrameProcessed`, `onSpeechRealStart` | no-ops |
| `ortConfig` | `ort.env.logLevel = "error"`, `ort.env.wasm.proxy = true` |

Config validation (`assertValidVadConfig`) runs before the package is imported: thresholds must lie in `[0, 1]`,
`negativeSpeechThreshold ≤ positiveSpeechThreshold`, and `redemptionMs`, `preSpeechPadMs`, `minSpeechMs` must be
non-negative. Violations throw `SpeechEngineError("configuration")`.

Per frame, `FrameProcessor` runs the model through `Silero.process` (slices a 64-sample context onto the frame,
passes `input`, `state`, `sr` tensors), compares `isSpeech` against the thresholds and buffers frames. When speech
ends (`redemptionMs` of sub-threshold frames) and at least `minSpeechMs` of speech frames were seen, vad-web
concatenates the buffered frames and calls `onSpeechEnd(Float32Array)`. Otherwise it reports a misfire. See
[DOMAIN.md](DOMAIN.md) for the full timing semantics.

## 6. ONNX Runtime Web execution (worker inference)

- Entry: `onnxruntime-web/wasm` (WASM execution provider only). `next.config.ts` aliases this specifier to
  `./src/engine/vad/runtime/ort.wasm.bundle.min.mjs`, a copy of `onnxruntime-web@1.31.1`'s
  `dist/ort.wasm.bundle.min.mjs` generated by `pnpm sync:vad-assets` and transformed by
  `scripts/ort-proxy-worker-patch.mjs` (three substitutions, each asserted for exact occurrences).
- Why patched: ONNX Runtime's proxy worker starts itself via `new Worker(scriptSrc)` where `scriptSrc` comes from
  `import.meta.url`. In a Turbopack bundle that URL is an application chunk that only registers modules and never
  executes them in a worker. The patch rewrites the worker URL to
  `new URL("ort.wasm.bundle.min.mjs", import.meta.url)`, which Turbopack emits as a standalone static asset
  (`/_next/static/media/ort.wasm.bundle.min.<hash>.mjs`), forces the worker type to `"module"` (Turbopack rewrites it
  to `"classic"`), and removes two `import.meta.url` references to the 14 MB `.wasm` file that would otherwise be
  resolved at build time (they are dead paths because `vad-web` always sets `wasmPaths`).
- At runtime `MicVAD.new()` sets `ort.env.wasm.wasmPaths = "/models/vad/"` and runs `ortConfig` (proxy enabled).
  `InferenceSession.create()` starts the dedicated worker `ort-wasm-proxy-worker` from the emitted asset. That
  worker imports `ort-wasm-simd-threaded.mjs` and fetches `ort-wasm-simd-threaded.wasm` from `/models/vad/`.
- Every `session.run` is serialized as a message to the worker; input tensors' `ArrayBuffer`s are transferred
  (and detached on the main thread) and output tensors are returned transferred. This is why
  `patches/@ricky0123__vad-web@0.0.31.patch` makes `dist/models/silero.js` create a fresh `sr` int64 tensor per
  call instead of reusing `this._sr` (the reused buffer is detached after the first frame → `DataCloneError`).
- Threading: `ort.env.wasm.numThreads` is not set. ONNX Runtime's own `initializeFlags` sets it to `1` when
  `self.crossOriginIsolated` is false (no COOP/COEP headers are configured here), so WASM runs single-threaded
  inside the proxy worker. No `SharedArrayBuffer` requirement.
- Verification: `scripts/verify-browser.mjs` confirms the worker named `ort-wasm-proxy-worker` exists and that the
  `.mjs`/`.wasm` requests for it originate from the worker's CDP session.

## 7. Main thread ↔ worker / package communication

Detailed message contracts are in [docs/api/worker-protocol.md](docs/api/worker-protocol.md). Summary:

| Link | Direction | Messages |
| --- | --- | --- |
| AudioWorklet → main | worklet → `MicVAD` | `{ message: "AUDIO_FRAME", data: ArrayBuffer }` (transferred), `SPEECH_STOP` on destroy |
| Main → ORT worker | `onnxruntime-web` proxy | `init-wasm`, `init-ep`, `copy-from`, `create`, `release`, `run`, `end-profiling` |
| ORT worker → main | proxy replies | same `type` with `out` (transferred buffers) or `err` |
| `SpeechEngine` → app | in-process callbacks | `onSpeechStart`, `onSpeechEnd`, `onError`, `onStateChange` |

## 8. SpeechEngine state, events and data flow

```mermaid
stateDiagram-v2
  [*] --> uninitialized
  uninitialized --> initializing: initialize()/start()
  initializing --> ready: assets ok + MicVAD created
  initializing --> error: asset check / MicVAD.new fails
  error --> initializing: initialize() retry
  ready --> uninitialized: dispose() or non-mic start failure
  state "activity (orthogonal)" as act {
    idle --> listening: start() succeeded
    listening --> speaking: onSpeechStart
    speaking --> listening: onSpeechEnd / onVADMisfire
    listening --> idle: stop()
    speaking --> idle: stop() (submits segment if valid)
  }
```

- `initStatus`: `uninitialized | initializing | ready | error`. `initialize()` shares one in-flight promise
  (`initAttempt`), checks assets (`verifyVadAssets`, HEAD requests), creates the `MicVAD` and stores it. A failed
  attempt can be retried. A `vadToken` invalidates late callbacks if `dispose()` or a teardown ran while loading
  (the freshly created instance is destroyed).
- `activity`: `idle | listening | speaking`. Set by the engine from VAD callbacks and lifecycle results.
- `microphone`: `idle | active | denied | unavailable | unsupported`. Updated on start/stop/failure.
- `snapshot` (`SpeechEngineSnapshot`) is immutable: each change replaces it and emits `onStateChange`. It contains
  `initStatus`, `activity`, `microphone`, `microphoneSampleRate`, `segmentSampleRate` (constant 16000),
  `segmentCount` (total ever added), `latestSegment`, `segments` (metadata summaries, no audio) and `error`.
- Segment flow: `onSpeechEnd(audio)` → token check → `SegmentManager.add({audio, startedAt, endedAt})` → validate
  `audio.length > 0 && audio.length % 512 === 0` (else `SpeechEngineError("invalid-audio")` is reported) → build
  `SpeechSegment` (`id`, `audio`, `sampleRate: 16000`, `sampleCount`, `durationMs`, `startedAt`, `endedAt`) → push,
  evict oldest beyond `maxSegments` → `syncSegments()` updates snapshot → emit `onSpeechEnd(segment)`. Audio is not
  cloned; the segment holds the `Float32Array` given by vad-web.
- Timestamps: `startedAt = Date.now()` when `onSpeechStart` fired; `endedAt = Date.now()` at `onSpeechEnd`.
  `durationMs` is derived from samples (`sampleCount / 16000 * 1000`) and includes pre-speech padding and trailing
  redemption silence (see [DOMAIN.md](DOMAIN.md)).

## 9. Lifecycle, serialization and cleanup

- **Queue:** `start()`, `stop()`, `dispose()` append to `this.operation` via `run(task)`
  (`this.operation.then(task, task)`); the caller still receives the individual promise. Rapid clicks therefore
  execute strictly in order and each sees the state left by the previous operation. `initialize()` is idempotent
  and shared.
- **start():**
  1. If `activity !== "idle"` → return (latched start).
  2. `await initialize()`.
  3. Acquire stream, attach `ended` listener, `await vad.start(stream)`.
  4. On success: set `microphone: "active"`, `activity: "listening"`, clear `error`.
  5. On failure: release stream if still owned; `toEngineError`; update `microphone` status; `report(error)`
     (sets `snapshot.error` + emits `onError`); if the error is **not** a `MicrophoneError`, the `MicVAD` is torn
     down and `initStatus` reset to `uninitialized` (a failed `MicVAD.start()` cannot be retried); rethrow.
- **stop():** if not running → return. `await vad.stop()` (vad-web `pause()` releases the stream, disconnects the
  source, pauses the frame processor; with `submitUserSpeechOnPause: true` it may emit `onSpeechEnd` for speech in
  progress, which is stored before idle is set). `finally`: `activity: "idle"`, `microphone: "idle"`.
- **dispose():** tear down the VAD (`MicVAD.destroy()` → pause, release ONNX session, close its AudioContext),
  clear segments, reset snapshot to `uninitialized`/`idle`/zero segments/no error. It does **not** remove listeners
  or permanently disable the engine: `initialize()`/`start()` can be called again. This is what lets
  `useSpeechEngine` survive React Strict Mode's effect cleanup/replay.
  - Known package limitation: `MicVAD.destroy()` throws unless `start()` succeeded at least once, so disposing an
    engine that was initialized but never started leaves the model session loaded until the page unloads (the
    adapter catches the throw and logs a warning).
- **Teardown & stale callbacks:** `teardownVad()` clears `this.vad` and increments `vadToken`. All VAD callbacks
  capture the token and are ignored unless `vad` is set and the token matches.
- **Microphone ended:** `handleMicrophoneEnded` reports `microphone-ended` and calls `stop()` (queued) so vad-web's
  `listening` flag is reset.

## 10. React integration and dashboard

- `useSpeechEngine(config)` creates the engine once (`useState(() => createSpeechEngine(config))`; constructing
  the engine touches no browser API, so it is SSR-safe), subscribes with
  `useSyncExternalStore(engine.onStateChange, engine.getSnapshot, engine.getSnapshot)` and calls
  `engine.dispose()` in an effect cleanup. Actions are thin wrappers that return the engine promises; the page
  catches rejections because errors are already in `snapshot.error`. Config is read once at creation.
- `useSegmentPlayback(engine)` owns one lazily created `AudioContext` (created inside the click handler, resumed if
  suspended). `play(id)` looks the segment up with `engine.getSegments()`, stops any current source, copies
  `segment.audio` into an `AudioBuffer` of `segment.sampleRate` via `getChannelData(0).set(...)`, connects a
  fresh `AudioBufferSourceNode` and starts it. `playingId` is React state; `onended` clears it; `stop()` stops the
  node and clears it. Unmount stops the node and closes the context. The page calls `playback.stop()` before
  `clearSegments()` and `dispose()`.
- The dashboard (single client page `src/app/page.tsx`) renders status, controls, the last speech callback string
  (via `onSpeechStart`/`onSpeechEnd`), and the segment table (newest first). Element IDs such as `btn-start`,
  `status-init`, `segment-list`, `btn-play-<id>` are used by the browser verification script; keep them stable or
  update the script.

## 11. Asset loading and hosting

| Runtime request | Served from | Notes |
| --- | --- | --- |
| `/models/vad/silero_vad_v5.onnx` | `public/models/vad/` | 2.22 MiB, fetched by main thread via `fetch` for model bytes |
| `/models/vad/vad.worklet.bundle.min.js` | `public/models/vad/` | AudioWorklet module added on first `start()` |
| `/models/vad/ort-wasm-simd-threaded.mjs` | `public/models/vad/` | Dynamically imported inside the proxy worker |
| `/models/vad/ort-wasm-simd-threaded.wasm` | `public/models/vad/` | Fetched by the proxy worker (14.16 MiB) |
| `/_next/static/media/ort.wasm.bundle.min.<hash>.mjs` | Next build output | Standalone proxy worker script emitted from `src/engine/vad/runtime/…` |
| `/_next/static/...` JS/CSS/fonts | Next build output | Fonts (Geist) are self-hosted; `next/font/google` downloads them at build time |

`verifyVadAssets()` HEAD-checks the four `/models/vad/` files before creating the `MicVAD` and throws
`SpeechEngineError("initialization")` naming the missing URLs and the sync command. `public/models/vad/manifest.json`
records the source package version, byte size and sha256 of each copied asset. `pnpm sync:vad-assets` is the single
generator for both `public/models/vad/` and the patched runtime module; see [SKILLS.md](SKILLS.md) for procedures.

## 12. Error handling

- Two error classes: `MicrophoneError` (`code`: `not-supported | permission-denied | not-found | not-readable |
  overconstrained | unknown`) and `SpeechEngineError` (`code`: all microphone codes plus `microphone-ended`,
  `initialization`, `invalid-state`, `invalid-audio`, `configuration`, `runtime`). `toEngineError` preserves
  `SpeechEngineError`, re-wraps `MicrophoneError`, and otherwise wraps with the fallback code (`initialization`
  during load, `runtime` during start).
- Every reported error updates `snapshot.error` and emits `onError`; awaited calls (`initialize`, `start`) also
  reject with the same error. Failures after start (track ended, invalid audio from VAD) only go through
  `snapshot.error` + `onError`. A successful `initialize` or `start` clears `error`.
- Listener exceptions are caught and logged (`console.error`) without affecting other listeners.
- Initialization failure state is visible in the dashboard (`Initialization failed`, error line). There is no
  automatic retry; the Initialize/Start buttons remain available.

## 13. Memory management

- Speech segments are the dominant memory: `Float32Array` at 16 kHz mono = 64 KB/s of audio. The count cap
  `maxSegments` (default 50) bounds history by segment count, **not by bytes**; a single long segment is kept in
  full. Eviction uses `splice(0, overflow)` and `clear()` drops the array; audio becomes garbage-collectible
  unless a listener holds the segment. The snapshot only carries metadata (`SpeechSegmentSummary`), so React state
  does not retain PCM. There is no byte-based limit or maximum segment duration.
- Playback copies into an `AudioBuffer` per play and closes the `AudioContext` on unmount; the engine itself
  creates no AudioContext (MicVAD creates and closes its own).
- Vad-web frame buffer holds at most `preSpeechPadFrames` frames while idle and grows during speech; released
  on reset/pause/destroy.
- The ONNX model session and WASM heap live in the proxy worker and are released on `MicVAD.destroy()` (with the
  never-started caveat in section 9). The worker itself is page-scoped; there is no terminate API exposed by the
  engine.

## 14. Security and privacy boundaries

- **Privacy:** audio never leaves the browser process. Application code contains no upload/analytics/telemetry
  calls; the only `fetch` in `src/engine` is the same-origin `HEAD` asset check. Segments are in memory only, lost
  on reload. Browser verification asserts every request is same-origin.
- **Permissions:** microphone access is requested only from `start()`; a secure context (HTTPS or localhost) is
  required by the browser and checked indirectly (`getUserMedia` missing → `not-supported`). All tracks are stopped
  on stop/dispose and on unmount of the hook (dispose).
- **Supply chain / generated code:** runtime assets come from the two pinned npm packages, verified by sha256 in
  the manifest. Two local patches modify package behavior (`patches/` and `scripts/ort-proxy-worker-patch.mjs`);
  both assert upstream patterns and fail loudly when they no longer match.
- **Headers:** none configured in `next.config.ts` (no CSP, COOP/COEP or Permissions-Policy). See
  [SECURITY.md](SECURITY.md) and [DEPLOYMENT.md](DEPLOYMENT.md).

## 15. Implemented vs proposed

Implemented and verified in headless Chrome (`scripts/verify-browser.mjs`, 28 checks): capture, 16 kHz resampled
segments, worker inference, self-hosted assets, speech-start/end callbacks, segment metadata, playback, rapid
Start/Stop, dispose/re-initialize, permission denial, same-origin requests, no console errors, no microphone access
before Start.

Implemented but **not** browser-verified in this repository: Firefox/Safari behavior, real (non-fake) microphone
hardware, `maxSegments` eviction and Clear button via automated tests, microphone device removal mid-session,
missing/404 asset error path, HTTPS deployment, offline build, main-thread responsiveness benchmarks.

Proposed improvements (not implemented): upstream the `sr` tensor fix and proxy-worker bundling support; unit tests
for pure logic (`SegmentManager`, lifecycle queue) with a test runner; optional byte-based history cap; optional
configurable model variant with synced assets; CSP/headers in `next.config.ts`; CI workflow.

## Related documents

- [DOMAIN.md](DOMAIN.md) — terminology, thresholds and timing rules.
- [docs/api/speech-engine.md](docs/api/speech-engine.md) — engine and hook API contract.
- [docs/api/worker-protocol.md](docs/api/worker-protocol.md) — worker, worklet and asset contracts.
- [SKILLS.md](SKILLS.md) — procedures for working on assets, workers, playback, testing and debugging.
- [docs/decisions/](docs/decisions/0001-ort-proxy-worker-and-runtime-patch.md) — ADRs and [DECISIONS.md](DECISIONS.md).
