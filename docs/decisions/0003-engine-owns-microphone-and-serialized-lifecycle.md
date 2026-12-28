# ADR 0003: Engine owns the microphone and serializes lifecycle operations

- Status: Accepted (commit `2737815`)
- Date: 2026-12-13

## Context

`@ricky0123/vad-web`'s `MicVAD` can request the microphone itself, but two behaviors made that unsuitable for a
reusable engine:

1. Its `start()` sets its internal `initializationState` to `"errored"` when `getStream()` rejects. Subsequent
   `start()` calls only log "start called after errored" and return without doing anything — the instance can never
   recover. Permission errors must therefore be reported and retried without poisoning the VAD.
2. Error details (permission denied vs missing device vs insecure context) are better classified in our own code,
   and the assignment explicitly requires microphone error handling and clean start/stop as engine concerns.

Rapid Start/Stop clicks (and React Strict Mode effect replays in the UI) can also overlap asynchronous lifecycle
work, risking duplicate streams or out-of-order VAD calls.

## Decision

- `src/engine/audio/microphone.ts` acquires the stream (`requestMicrophoneStream`), enumerates devices, maps
  `DOMException` names to `MicrophoneError` codes, and stops tracks (`releaseMicrophoneStream`).
- `silero-vad.ts` passes `getStream` and `resumeStream` callbacks that hand `MicVAD` the stream just acquired by the
  engine (`pendingStream`), and `pauseStream` that stops the tracks. The engine never lets vad-web call
  `getUserMedia`.
- `SpeechEngine` runs `start()`, `stop()` and `dispose()` through a promise chain (`run()`), in call order.
  `start()` is a no-op while `activity !== "idle"`; `initialize()` dedupes concurrent calls with `initAttempt`.
- Errors during `start()` that are `MicrophoneError`s leave the `MicVAD` untouched and retryable. Any other
  failure in the VAD start path tears down the VAD and resets `initStatus` to `uninitialized`.
- A track `ended` listener (device unplugged/permission revoked) reports `microphone-ended` and queues `stop()`.
- `dispose()` is non-terminal: it tears down the VAD, clears segments and resets state so the engine can be
  initialized again (used by the hook on Strict Mode replay). The engine deliberately keeps registered listeners
  across `dispose()`; callers unsubscribe individually.

## Consequences

- Exactly one microphone stream is open while listening; the browser suite asserts no duplicate stream and all
  tracks ended after stop/rapid sequences.
- Permission denials keep `initStatus: "ready"` and surface `microphone: "denied"` + `permission-denied` error.
- Known residual leak: `MicVAD.destroy()` in vad-web 0.0.31 throws unless `start()` completed once, so disposing an
  engine that was initialized but never started leaves the model session in the proxy worker until page unload
  (logged as a console warning by `silero-vad.ts`).
- Lifecycle is not re-entrant: callers must await or rely on the queue; all methods return promises.
