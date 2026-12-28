# SKILLS.md

Project-specific engineering playbooks for working on Real-Time Speech Engine. Read
[AGENTS.md](AGENTS.md) for rules and [ARCHITECTURE.md](ARCHITECTURE.md) for the system design; this file holds the
procedural know-how, package quirks and debugging recipes that are easy to get wrong.

## 1. VAD configuration and tuning

`src/engine/types/engine.ts` defines `DEFAULT_VAD_CONFIG` (all values forwarded to vad-web's `FrameProcessor`):

| Parameter | Default | Meaning |
| --- | --- | --- |
| `positiveSpeechThreshold` | 0.3 | frame probability ≥ this is speech |
| `negativeSpeechThreshold` | 0.25 | frame probability < this counts toward ending speech |
| `redemptionMs` | 1400 | duration below the negative threshold before speech end is declared |
| `preSpeechPadMs` | 800 | audio prepended before the first speech frame |
| `minSpeechMs` | 400 | minimum speech content for a valid segment; shorter = misfire |
| `submitUserSpeechOnPause` | `true` | stopping while speaking emits the segment in progress |

`assertValidVadConfig()` in `src/engine/vad/silero-vad.ts` validates before calling vad-web: thresholds in `[0, 1]`,
`negative ≤ positive`, and timing values non-negative. Invalid values throw `SpeechEngineError("configuration")`
(earlier than vad-web, whose own `validateOptions` only logs). With v5 frames = 512 samples = 32 ms, vad-web
computes `floor(ms / 32)` frames: 43 redemption frames, 25 pre-speech pad frames, 12 minimum speech frames.

Guidelines when changing defaults:

- Keep `negativeSpeechThreshold < positiveSpeechThreshold`; a narrow gap causes rapid toggling, a wide gap
  lengthens end detection.
- Lowering `redemptionMs` makes end-of-speech snappier but can split one utterance at short pauses; raising it
  delays segments. Audio segments include trailing silence up to redemption and leading pad, so their duration is
  longer than the spoken part.
- If you change defaults, update `DEFAULT_VAD_CONFIG`, this table, `DOMAIN.md` and re-run `pnpm verify:browser`.
  `verify-browser.mjs` uses pauses of 2500 ms (`[[slnc 2500]]`), so `redemptionMs` must stay well below that for
  the test recording to yield separate segments.

## 2. Audio pipeline facts worth remembering

- Sample rate invariant: segments are 16 kHz mono `Float32Array`, length a multiple of 512 (`VAD_FRAME_SAMPLES`).
  Resampling and framing happen inside the package's AudioWorklet (`Resampler` box-averaging from the
  AudioContext's native rate); the ScriptProcessor fallback uses the same `Resampler`. The repo contains no
  resampling code.
- Microphone native sample rate is only read for display via `track.getSettings().sampleRate` (commonly 48000).
- `SpeechSegment.startedAt` is the wall-clock time of the first `onSpeechStart`; `endedAt` when `onSpeechEnd`
  fired. `durationMs` is computed from samples and therefore includes `preSpeechPadMs` of pre-roll and trailing
  redemption audio; do not assume `durationMs ≈ endedAt - startedAt`.
- Misfire: `onSpeechStart` fires provisionally on the first frame over threshold; if fewer than `minSpeechMs` of
  speech frames accumulated when speech ends, vad-web calls `onVADMisfire` instead of `onSpeechEnd`; the engine
  returns `activity` to `listening` without adding a segment.
- `onSpeechEnd` audio is the concatenation of whole 512-sample frames, held directly (not copied) in the segment.
  Never mutate `segment.audio` or transfer its buffer — playback copies it into an `AudioBuffer` with
  `getChannelData(0).set(segment.audio)`.
- `stop()` while speaking: `submitUserSpeechOnPause: true` causes vad-web's `pause()` to run `endSegment()` and
  emit `onSpeechEnd` synchronously before `stop()` resolves; the engine stores the segment and then sets idle.
- `getSegments()` returns the live array backed by `SegmentManager`; treat it as read-only.

## 3. Worker inference: what runs where, and the two patches

```
AudioWorklet (audio thread) --AUDIO_FRAME (transfer)--> main thread MicVAD/FrameProcessor
main thread --run (transfer input tensor buffers)--> Web Worker ort-wasm-proxy-worker --> WASM
worker --outputs (transfer)--> main thread --> probabilities --> speech events
```

- `ort.env.wasm.proxy = true` is set in `ortConfig` in `src/engine/vad/silero-vad.ts`. Remove it and inference
  silently returns to the main thread (tests still pass functionally but the worker check in the browser suite
  fails and responsiveness regresses).
- Why the runtime is patched: the proxy worker derives its script URL from `import.meta.url`. Under Turbopack that
  points to a register-only chunk, so the worker never runs. The generated module
  `src/engine/vad/runtime/ort.wasm.bundle.min.mjs` is produced by `scripts/ort-proxy-worker-patch.mjs` from
  `onnxruntime-web/dist/ort.wasm.bundle.min.mjs`; `next.config.ts` aliases `onnxruntime-web/wasm` to it. The patch
  rewrites the worker URL to `new URL("ort.wasm.bundle.min.mjs", import.meta.url)`, forces worker `type: "module"`,
  and neutralizes dead `new URL("ort-wasm-simd-threaded.wasm", import.meta.url)` / `new URL(".", l)` references.
  It asserts exact pattern counts and throws otherwise — never relax the assertions without understanding upstream.
- Turbopack `rules` (loaders) do not apply to `node_modules`; that is why a loader cannot patch the dependency and
  why `resolveAlias` + a generated project-local copy is used.
- Why `sr` is recreated per run: proxy mode posts input tensors with transferable `ArrayBuffer`s
  (`extractTransferableBuffers` in `onnxruntime-web/lib/wasm/wasm-core-impl.ts`); attached buffers become detached
  on the main thread. vad-web reused one `sr` tensor → `DataCloneError` on the second inference. Fixed by
  `patches/@ricky0123__vad-web@0.0.31.patch` (`dist/models/silero.js`: `sr: new this.ortInstance.Tensor("int64", [16000n])`).
  Keep this in mind if you ever see `DataCloneError: … detached and could not be cloned` — check that the patch is
  still applied (`grep -n "sr: " node_modules/@ricky0123/vad-web/dist/models/silero.js`).
- Threads: no COOP/COEP headers are set, so `self.crossOriginIsolated` is false and ONNX Runtime's `initializeFlags`
  sets `env.wasm.numThreads = 1`. Multi-threaded WASM would require cross-origin isolation; not implemented.
- Executing inference is serialized per session; there is one `MicVAD`/session per engine instance. A second
  engine page/tab gets its own workers.

## 4. Model and WASM asset management

Runtime files (all generated, never hand-edit):

| Path | Source |
| --- | --- |
| `public/models/vad/silero_vad_v5.onnx` | `@ricky0123/vad-web/dist/silero_vad_v5.onnx` |
| `public/models/vad/vad.worklet.bundle.min.js` | `@ricky0123/vad-web/dist/vad.worklet.bundle.min.js` |
| `public/models/vad/ort-wasm-simd-threaded.mjs` / `.wasm` | `onnxruntime-web/dist/` (resolved via `onnxruntime-web/wasm` → dist dir) |
| `public/models/vad/manifest.json` | generated: model, package versions, bytes, sha256 |
| `src/engine/vad/runtime/ort.wasm.bundle.min.mjs` | patched `onnxruntime-web/dist/ort.wasm.bundle.min.mjs` |

Sync procedure (`pnpm sync:vad-assets`):

1. Resolves `@ricky0123/vad-web/package.json` and `onnxruntime-web/wasm` from the project's `node_modules` via
   `createRequire` (onnxruntime-web is resolved from vad-web's tree because pnpm does not hoist transitive deps).
2. Copies the four files, hashing them into `manifest.json`; exits with an error if any source file is missing.
3. Regenerates the patched runtime module with `patchOrtRuntime()`; throws if any expected upstream pattern count
   differs (`return import.meta.url}`, `{type:"module",name:`, two `new URL("ort-wasm-simd-threaded.wasm",…)`
   references, one `new URL(".",l).href`). On failure, inspect the new `onnxruntime-web` bundle and update the patch
   script before proceeding.
4. Model choice: `VAD_MODEL = "v5"` in `scripts/sync-vad-assets.mjs` must match `VAD_MODEL` in
   `src/engine/vad/silero-vad.ts` and `VAD_MODEL_FILE`. To switch to v6: change both constants (`MODEL_FILES.v6`
   exists in the sync script), add the file to `VAD_ASSET_FILES` naming in `silero-vad.ts` (the file name constant),
   run sync and verification. `legacy` additionally needs the unused `legacy.js` model patched for proxy mode.
5. `verifyVadAssets()` runs before model creation: it HEAD-requests the four `/models/vad/` URLs and fails
   initialization with a clear message if any is missing. If you add an asset file, add it to both
   `scripts/sync-vad-assets.mjs` and `VAD_ASSET_FILES` in `silero-vad.ts`.
6. After changing `public/` assets, remember Next serves them directly; a production server restart is not
   required for public file content changes when not rebuilding, but `pnpm build` should be re-run for the worker
   asset/module changes and verification.

Upgrading dependencies:

- `pnpm up @ricky0123/vad-web` (or edit package.json) → `pnpm install`. If the pnpm patch fails to apply, regenerate
  it: `pnpm patch @ricky0123/vad-web@<version> --edit-dir <tmp>`, apply the one-line `sr` change in
  `dist/models/silero.js`, `pnpm patch-commit <tmp>`; update `pnpm-workspace.yaml` entry if the version changed.
- `pnpm sync:vad-assets` → fix patch script/assets if it fails.
- `pnpm build` → `pnpm start -p 3100` → `pnpm verify:browser`.

## 5. Engine lifecycle and rapid Start/Stop

- All lifecycle methods (`start`, `stop`, `dispose`) run through `run()`'s promise queue; never call the
  `VadController` outside it. `initialize()` uses a shared `initAttempt` promise (reset in `finally`, so failure is
  retryable).
- Start failure taxonomy:
  - `MicrophoneError` (permission/device/constraint): stream released if acquired, status updated
    (`denied`/`unavailable`/`unsupported`), error reported, VAD instance kept (retry just works).
  - Any other error inside `vad.start()` (e.g. AudioWorklet `addModule` failure): `teardownVad()` replaces the
    instance, `initStatus` becomes `uninitialized`; the next `start()` re-initializes (reloads the model).
- Token guard: VAD callbacks capture `vadToken`; `teardownVad()` increments it, so callbacks from a destroyed or
  replaced instance are ignored (including the model-load race where `dispose()` completes during `loadVad()`).
- Track `ended` event: fires when device is unplugged or permission revoked (not on our own `track.stop()`); the
  engine reports `microphone-ended` and enqueues `stop()` to reset vad-web's listening flag.
- Known vad-web 0.0.31 constraints:
  - `destroy()` throws unless `start()` succeeded once → `silero-vad.ts` catches and warns; disposing a
    never-started engine leaves the ONNX session in the worker until page unload.
  - `start()` on an errored instance is a silent no-op → the engine always pre-acquires the stream so vad-web
    never fails inside `getStream`; if it fails for another reason, the instance is replaced.
- React: `dispose()` is non-terminal (ADR 0006). The engine is created once in `useState(() => …)` and disposed in
  the effect cleanup. Never add a `setState` call directly in an effect body; derive from the engine snapshot or
  put state updates in callbacks/event handlers.

## 6. Segment playback

- Only `useSegmentPlayback` creates an `AudioContext` for playback; it is created lazily in the click handler
  (autoplay policy) and closed on unmount. If `context.state === "suspended"`, `await context.resume()`.
- `play(id)` reads the segment from `engine.getSegments()` (full audio), stops any prior source, copies samples
  into `AudioBuffer(1, length, sampleRate)`, connects a fresh `AudioBufferSourceNode` to `destination`, sets
  `onended` to clear `playingId` (only if it is still the active source), and starts.
- The page stops playback before `clearSegments()` and `dispose()`. If a segment is evicted by `maxSegments` while
  playing, the bound `AudioBuffer` keeps playing and `onended` resets state.
- TypeScript quirk: `AudioBuffer.copyToChannel` rejects `Float32Array<ArrayBufferLike>` under TS 5.x; use
  `buffer.getChannelData(0).set(segment.audio)`.

## 7. Browser verification workflow

See [TESTING.md](TESTING.md) for commands and the full check list. Techniques used by `scripts/verify-browser.mjs`
(no extra npm dependencies; Node ≥ 22 for built-in `WebSocket`/`fetch`):

- Launches headless Chrome (`--headless=new --remote-debugging-port=<CHROME_DEBUG_PORT>`) with a temporary
  profile and CDP `Target.setAutoAttach` to observe workers and worklets. Attach `Runtime`/`Network` to worker
  sessions to confirm the proxy worker fetches the WASM files itself.
- Fake microphone: `--use-fake-device-for-media-stream --use-fake-ui-for-media-stream
  --use-file-for-fake-audio-capture=<wav>`. The WAV is synthesized with macOS `say` + `afconvert` (LEI16 48 kHz
  mono) unless `TEST_AUDIO` is set. Speech sentences are separated by `[[slnc 2500]]` pauses longer than
  `redemptionMs`.
- `--no-sandbox` is required on macOS only because Chrome's sandboxed audio service cannot read the WAV (Chrome logs
  `Failed to read … as input to the fake device` and the mic delivers digital silence). It applies only to the test
  browser.
- Page interactions use CDP `Input.dispatchMouseEvent` (trusted gesture); `click()` scrolls the element into view
  first (the table is below the 800×600 viewport). `clickUntil()` retries until the click has an effect because
  clicks before hydration are ignored.
- Rapid Start/Stop test spaces clicks ~120 ms apart (disabled buttons ignore clicks in an instantaneous burst) and
  `waitForQuiet()` requires four consecutive idle+Stop-disabled samples so it does not stop inside a gap between
  queued operations.
- `Page.addScriptToEvaluateOnNewDocument` wraps `getUserMedia` into `window.__micProbe` to count calls and inspect
  track `readyState` after each step.
- Callback history is captured with a `MutationObserver` on `#last-callback`.
- Permission-denied scenario launches a second Chrome without `--use-fake-ui-for-media-stream`; headless Chrome
  then denies `getUserMedia` (`NotAllowedError`).

## 8. Debugging cookbook

| Symptom | Likely cause | How to confirm / fix |
| --- | --- | --- |
| `initialize()` hangs in `Initializing` | Proxy worker did not start (chunk URL instead of standalone asset, wrong worker type, or `ort.env.wasm.proxy` off) | Check worker targets; confirm `resolveAlias`, generated runtime exists via `pnpm sync:vad-assets`, and build output contains `/_next/static/media/ort.wasm.bundle.min.*.mjs` |
| `DataCloneError: … detached and could not be cloned` on every frame after the first | `sr` patch missing from `node_modules/@ricky0123/vad-web/dist/models/silero.js` | Re-run `pnpm install`; verify `pnpm-workspace.yaml` patchedDependencies; re-create patch if version changed |
| Initialization error "VAD assets are not available locally" | Missing `public/models/vad/*` | Run `pnpm sync:vad-assets`; check error message for URLs |
| Mic status `Permission denied` | User/browser denied or insecure context | Expected `permission-denied` error; serve over HTTPS/localhost |
| Mic status `Unavailable` / `not-found` | No audioinput devices or device busy | `navigator.mediaDevices.enumerateDevices()`; error message has the browser detail |
| No speech segments though status is `Listening` | Silent input, thresholds/timing mismatch, or fake WAV not readable | Confirm mic RMS; see playbook notes above; check `verify-browser.mjs` test recording pauses vs `redemptionMs` |
| Build error `Can't resolve 'ort-wasm-simd-threaded.wasm'` or warning about `.` | `ort-proxy-worker-patch.mjs` not regenerating both dead URL references | Re-run `pnpm sync:vad-assets`, ensure generated module has the replacements |
| Dev page renders but buttons do nothing under headless CDP | Previously observed `next dev` HMR websocket failing in headless/sandboxed environment, so React never hydrates | Verify against production build (`pnpm build && pnpm start`). Not reproduced in normal browsers; check browser console for HMR errors |
| `next dev` adds/changes blocks in `AGENTS.md` | Next.js agent-rules automation | Keep blocks; see top/bottom of AGENTS.md |

Useful inspection commands:

```bash
grep -n "sr: " node_modules/@ricky0123/vad-web/dist/models/silero.js        # patch applied?
ls -la public/models/vad                                                    # assets + manifest
grep -n "new URL(\"ort.wasm.bundle.min.mjs\"" src/engine/vad/runtime/ort.wasm.bundle.min.mjs
curl -sI http://127.0.0.1:3100/models/vad/ort-wasm-simd-threaded.wasm       # expect 200 application/wasm
```

## 9. Performance and memory notes

- PCM cost: 16 kHz × 4 bytes = 64 KB/s. `maxSegments: 50` bounds history only by count — e.g. fifty 10-second
  segments ≈ 32 MB, but a single very long speech segment is retained in full. There is no byte cap or max duration.
- The main thread still runs vad-web's `FrameProcessor` (frame buffering, tensor preparation) and receives every
  512-sample frame; only ONNX session work (`session.run`, WASM) is in the worker. Keep the main thread free of
  heavy synchronous work; do not add per-frame React state updates (snapshots change on state/segment events, not
  per frame).
- ONNX Runtime runs single-threaded WASM unless the page is cross-origin isolated. A single Silero v5 inference per
  32 ms frame ran comfortably in the verification environment (~31 runs/s observed).
- Avoid retaining extra copies of segment audio in React state or logs; the snapshot intentionally exposes only
  summaries.
