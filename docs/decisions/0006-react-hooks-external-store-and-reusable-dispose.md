# ADR 0006: React hooks use an external store and a reusable, non-terminal `dispose()`

- Status: Accepted (commit `2737815`)
- Date: 2026-12-13

## Context

The engine must stay usable outside React and must not be entangled with component state. The dashboard needed a
single owned engine per page, mirrored state, cleanup on unmount, and compatibility with React's lint rules
(`react-hooks/set-state-in-effect` is an error in `eslint-config-next` here) and React Strict Mode (effects mount,
cleanup, mount again in development). `next.config.ts` also enables the React Compiler.

Subscribing in an effect and calling `setState` synchronously to initialize state from the engine tripped the lint
rule; creating the engine inside the effect required state to expose it after mount and caused an extra render
cycle and Strict Mode double-creation concerns.

## Decision

- `createSpeechEngine()` does no browser work at construction (safe during render and SSR; the VAD/ONNX import is
  dynamic inside `initialize()`/`createSileroVad`).
- `useSpeechEngine` creates the engine once with `useState(() => createSpeechEngine(config))` (config read once),
  reads state with `useSyncExternalStore(engine.onStateChange, engine.getSnapshot, engine.getSnapshot)`, and calls
  `engine.dispose()` in the effect cleanup.
- `dispose()` therefore releases resources and clears segments but leaves the engine reusable (returns to
  `uninitialized`, keeps listeners). In Strict Mode, the cleanup disposes the engine and the replayed effect
  re-subscribes to the same engine, which can be initialized again when the user clicks Start.
- `useSegmentPlayback` is separate, uses `useCallback` actions and refs for the `AudioContext` and active source,
  and stops/closes in an effect cleanup. Stopping playback on Clear/Dispose is handled in the page handlers rather
  than in a reactive effect (avoids setState-in-effect and makes the ordering explicit).
- Actions exposed by `useSpeechEngine` simply call the engine methods; the dashboard attaches a no-op rejection
  handler because errors are already captured in `snapshot.error` and `onError`.

## Consequences

- Engine and React remain decoupled; other UIs can use `createSpeechEngine` directly (see
  [docs/api/speech-engine.md](../api/speech-engine.md)).
- Any future consumer that relies on "dispose is final" must not assume that; disposal is "release resources",
  and listeners live until their unsubscribe function is called.
- Hook config is not reactive: changing `config` after mount is ignored.
