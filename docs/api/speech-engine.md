# SpeechEngine API contract

Source of truth: `src/engine/types/engine.ts`, `src/engine/types/audio.ts`,
`src/engine/pipeline/speech-engine.ts`, `src/engine/audio/microphone.ts`, `src/engine/vad/silero-vad.ts`. If code and
this document disagree, the code wins — update this file with the code.

## Factory

```ts
import { createSpeechEngine } from "@/engine/pipeline/speech-engine";

const engine: SpeechEngine = createSpeechEngine({
  vad: { positiveSpeechThreshold: 0.4 },
  microphone: { noiseSuppression: true },
  maxSegments: 20,
});
```

`createSpeechEngine(config?: Partial<SpeechEngineConfig>)` merges defaults and constructs the engine. It touches
no browser API and is safe during SSR and React rendering. `config.vad` and `config.microphone` are shallow-merged
over defaults; unknown or invalid values are rejected later: VAD ranges at `initialize()`/`start()` with
`SpeechEngineError("configuration")`; `maxSegments` (positive integer) immediately in `SegmentManager` with the
same error code.

### Config defaults

```ts
interface SpeechEngineConfig {
  vad: {
    positiveSpeechThreshold: 0.3;   // 0..1
    negativeSpeechThreshold: 0.25;  // 0..positiveSpeechThreshold
    redemptionMs: 1400;             // >= 0
    preSpeechPadMs: 800;            // >= 0
    minSpeechMs: 400;               // >= 0
    submitUserSpeechOnPause: true;  // differs from vad-web default (false)
  };
  microphone: { echoCancellation: true; noiseSuppression: true; autoGainControl: true };
  maxSegments: 50;                  // positive integer
}
```

## Lifecycle methods (all return `Promise<void>`)

| Method | Behavior | Rejects with |
| --- | --- | --- |
| `initialize()` | Starts asset HEAD checks then creates the `MicVAD` (loads model, may start proxy worker). No microphone access. Idempotent: returns immediately when ready; concurrent calls share one attempt. | `SpeechEngineError` (`initialization`, `configuration`, or the fallback `runtime` for unexpected failures) and emits `onError`; `initStatus: "error"`, retry allowed. |
| `start()` | Queued. No-op if `activity !== "idle"`. Calls `initialize()` if needed, requests microphone, hands stream to VAD, resolves when listening. | `SpeechEngineError` (`permission-denied`, `not-found`, `not-readable`, `not-supported`, `overconstrained`, `unknown`, `configuration`, `initialization`, `runtime` / `invalid-state`). Always emits `onError` and sets `snapshot.error`. Microphone errors keep the VAD; other start failures tear it down and reset `initStatus` to `uninitialized`. |
| `stop()` | Queued. No-op when idle or VAD absent. Pauses VAD, stops microphone tracks, returns to `idle`/microphone `idle`. May emit `speechEnd` for in-progress speech (see `submitUserSpeechOnPause`) before resolving. | Only rejected if the queue task throws (not expected in normal operation). |
| `dispose()` | Queued. Destroys VAD (releases model session and its AudioContext), clears segments, resets snapshot to `uninitialized`/`idle`/no error. Not terminal: engine can be initialized again. Listeners remain registered. | Does not reject on vad-web's never-started destroy limitation (caught and warned). |

Ordering guarantee: `start`, `stop`, `dispose` execute strictly one at a time in call order, so overlapping calls
are safe and deterministic. Each returned promise settles when its own operation finishes.

## Subscriptions

Each method registers a listener and returns an unsubscribe function `() => void`. Listener exceptions are caught
and logged; other listeners still run. Listeners survive `dispose()`.

| Method | Listener argument |
| --- | --- |
| `onSpeechStart(listener)` | `{ timestamp: number }` (epoch ms). Provisional: may end in a misfire without `onSpeechEnd`. |
| `onSpeechEnd(listener)` | `SpeechSegment` (includes `audio: Float32Array` at 16 kHz, mono). Fires only for valid segments, including ones finalized by `stop()` when `submitUserSpeechOnPause` is true. |
| `onError(listener)` | `SpeechEngineError`. Fires for awaited-call failures and runtime errors (e.g. `microphone-ended`, `invalid-audio`). |
| `onStateChange(listener)` | `SpeechEngineSnapshot` (new object on each change). |

## Inspection and segment management

- `getSnapshot(): SpeechEngineSnapshot`

  ```ts
  interface SpeechEngineSnapshot {
    initStatus: "uninitialized" | "initializing" | "ready" | "error";
    activity: "idle" | "listening" | "speaking";
    microphone: "idle" | "active" | "denied" | "unavailable" | "unsupported";
    microphoneSampleRate: number | null;  // from track.getSettings().sampleRate
    segmentSampleRate: 16000;             // TARGET_SAMPLE_RATE
    segmentCount: number;                 // total ever added, not current length
    latestSegment: SpeechSegmentSummary | null;
    segments: readonly SpeechSegmentSummary[]; // held history, oldest first, no audio
    error: SpeechEngineError | null;      // last error; null after successful initialize/start/dispose
  }
  ```

- `getSegments(): readonly SpeechSegment[]` — held segments oldest-first with audio. Treat as read-only.
- `clearSegments(): void` — empties history and updates snapshot (`segmentCount` total is unchanged; `segments`
  becomes empty; `latestSegment` null). Does not stop playback (dashboard calls playback stop first).
- `setMaxSegments(maxSegments: number): void` — updates the bound (positive integer, else throws
  `SpeechEngineError("configuration")`), trims oldest, updates snapshot.

## SpeechSegment

```ts
interface SpeechSegment {
  id: number;           // unique per engine, increments from 1
  audio: Float32Array;  // mono PCM in [-1, 1], 16 kHz; length % 512 === 0
  sampleRate: number;   // 16000
  sampleCount: number;  // audio.length
  durationMs: number;   // sampleCount / 16000 * 1000 (includes pad + trailing silence)
  startedAt: number;    // epoch ms, when onSpeechStart fired
  endedAt: number;      // epoch ms, when onSpeechEnd fired
}
```

`SpeechSegmentSummary = Omit<SpeechSegment, "audio">`.

## Errors

```ts
class SpeechEngineError extends Error {
  readonly code: SpeechEngineErrorCode;
  // message, cause?: unknown (standard ErrorOptions)
}
class MicrophoneError extends Error {
  readonly code: MicrophoneErrorCode;
}
```

`SpeechEngineErrorCode = MicrophoneErrorCode | "microphone-ended" | "initialization" | "invalid-state" |
"invalid-audio" | "configuration" | "runtime"`.
`MicrophoneErrorCode = "not-supported" | "permission-denied" | "not-found" | "not-readable" | "overconstrained" |
"unknown"`.

Mapping from browser `DOMException.name` in `microphone.ts`: `NotAllowedError`/`PermissionDeniedError` →
`permission-denied`; `SecurityError` → `permission-denied`; `NotFoundError`/`DevicesNotFoundError` → `not-found`;
`NotReadableError`/`TrackStartError` → `not-readable`; `OverconstrainedError`/`ConstraintNotSatisfiedError` →
`overconstrained`.

## Microphone helpers (`src/engine/audio/microphone.ts`)

- `isMicrophoneCaptureSupported(): boolean`
- `listMicrophoneDevices(): Promise<MediaDeviceInfo[]>` (audioinput only; empty on enumeration error)
- `requestMicrophoneStream(constraints?): Promise<MediaStream>` — throws `MicrophoneError`; returns a stream with
  at least one audio track; caller owns it.
- `releaseMicrophoneStream(stream): void` — stops all tracks.
- `getMicrophoneSampleRate(stream): number | null`

## React hooks

### `useSpeechEngine(config?)` (`src/hooks/use-speech-engine.ts`)

Creates one engine per component (`useState` initializer; config read once), subscribes via
`useSyncExternalStore(engine.onStateChange, engine.getSnapshot, engine.getSnapshot)`, disposes the engine on
unmount (Strict Mode safe because dispose is non-terminal). Returns:

```ts
{ engine, snapshot, initialize(), start(), stop(), dispose(), clearSegments() }
```

Action wrappers return the engine's promises. Failures reject and are also reflected in `snapshot.error` /
`engine.onError`; the dashboard attaches `.catch(() => undefined)` for that reason.

### `useSegmentPlayback(engine)` (`src/hooks/use-segment-playback.ts`)

Returns `{ playingId: number | null, play(id: number): Promise<void>, stop(): void }`. `play` looks up a current
segment by id (no-op if absent), stops the previous source, lazily creates a shared `AudioContext` (resumed if
suspended), copies audio into an `AudioBuffer`, starts playback and sets `playingId`; `onended` clears it. Unmount
stops the source and closes the context. `stop()` ends playback immediately and clears `playingId`.

## Example

```ts
const engine = createSpeechEngine({ maxSegments: 20 });
const offEnd = engine.onSpeechEnd((segment) => console.log(segment.id, segment.durationMs));
const offError = engine.onError((error) => console.warn(error.code, error.message));
try {
  await engine.start();       // initializes on demand, requests microphone
  // ... speech is detected ...
  await engine.stop();        // releases microphone, keeps model loaded
} finally {
  offEnd();
  offError();
  await engine.dispose();     // releases model/worker and clears segments
}
```
