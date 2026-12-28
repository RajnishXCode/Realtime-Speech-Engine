# Worker, worklet and asset protocol contracts

This document describes the message and HTTP contracts that cross thread or package boundaries. Most of the
worker/worklet protocols belong to `@ricky0123/vad-web@0.0.31` and `onnxruntime-web@1.31.1`; they are documented
here because debugging the integration requires knowing them, and because our patches assume their exact shape.

## 1. Main thread ↔ AudioWorklet (`vad-helper-worklet`)

Owner: `@ricky0123/vad-web` (`dist/vad.worklet.bundle.min.js`, served from `/models/vad/`). Our code does not
implement this protocol; `silero-vad.ts` configures `baseAssetPath` and `MicVAD` adds the module.

- Processor name: `vad-helper-worklet`, created by `MicVAD.start()` on the AudioContext's `audioWorklet`.
- Worklet → main (`MessagePort` via `AudioWorkletNode.port`):
  `{ message: "AUDIO_FRAME", data: ArrayBuffer }` where the buffer is a transferred `Float32Array(512)` at 16 kHz,
  target sample rate hard-coded in the package's `Resampler`. The main thread wraps it in `new Float32Array(data)`
  and calls `processFrame(frame)`.
- Main → worklet: `"SPEECH_STOP"` sent from `MicVAD.destroy()`; the processor returns `false` from `process()` so
  it can be collected.
- Resampling: worklet `Resampler({ nativeSampleRate: sampleRate (AudioContext rate), targetSampleRate: 16000,
  targetFrameSize: 512 })`, averaging output samples over the input window.
- Fallback when AudioWorklet is unavailable: `processorType: "auto"` selects `ScriptProcessorNode` (4096 buffer)
  with the same `Resampler` on the main thread. Not exercised by the browser suite.

## 2. Main thread ↔ ONNX Runtime proxy worker (`ort-wasm-proxy-worker`)

Owner: `onnxruntime-web@1.31.1` (`lib/wasm/proxy-wrapper.ts`, `lib/wasm/proxy-worker/main.ts`,
`lib/wasm/proxy-messages.ts`). Proxy mode is enabled by our `ortConfig` (`ort.env.wasm.proxy = true`). The worker is
created from the standalone runtime asset emitted by Turbopack (`new Worker(url, { type: "module", name:
"ort-wasm-proxy-worker" })`, see `scripts/ort-proxy-worker-patch.mjs`).

Message envelope (main → worker): `{ type: OrtWasmMessage["type"], in: payload }`.
Worker → main: `{ type, out?: payload }` or `{ type, err?: string }`.

| `type` | Main sends (`in`) | Worker replies (`out`) |
| --- | --- | --- |
| `init-wasm` | `env.wasm` flags including `wasmPaths: "/models/vad/"` | none |
| `init-ep` | `{ epName, env }` | none |
| `copy-from` | `{ buffer: Uint8Array }` (transferred) | `[wasmPtr, byteLength]` |
| `create` | `{ model: Uint8Array, options }` (model buffer transferred) | session metadata |
| `release` | session id | none |
| `run` | `{ sessionId, inputIndices, inputs, outputIndices, options }` | output tensor metadata array |
| `end-profiling` | session id | none |

Transfer semantics (critical for the `sr` patch, ADR 0002):

- On `run`, the main thread calls
  `postMessage(msg, extractTransferableBuffers(serializableInputs))`. For every input tensor whose data is a typed
  array, `data.buffer` is added to the transfer list; those `ArrayBuffer`s become **detached** on the main thread.
  Reusing the same tensor object across runs therefore fails with
  `DataCloneError: Failed to execute 'postMessage' on 'Worker': An ArrayBuffer is detached and could not be cloned`.
  `vad-web` was patched to allocate a fresh `sr` tensor per run; `input` is already fresh per frame and `state` is
  replaced by output each run.
- On `run`, the worker replies
  `postMessage({ type, out: outputs }, extractTransferableBuffers([...inputs, ...outputs]))`.
- Sessions never leave the worker; the main thread holds only tensor metadata.

Worker HTTP behaviour: inside the worker, `initializeWebAssembly` uses `env.wasm.wasmPaths = "/models/vad/"`:
dynamically imports `/models/vad/ort-wasm-simd-threaded.mjs`, which fetches `/models/vad/ort-wasm-simd-threaded.wasm`
(`locateFile` returns prefix + filename). Both requests originate from the worker (verified by the browser test).
`numThreads = 1` because the page is not cross-origin isolated.

## 3. Main thread ↔ `MicVAD` callbacks (our adapter)

`src/engine/vad/silero-vad.ts` wraps the package behind `VadController`:

- `start(stream)`: stores `stream` as `pendingStream`, calls `micVad.start()`. The package consumes it through
  `getStream` (first start) or `resumeStream` (after pause) and returns it unchanged.
- `stop()` → `micVad.pause()` → package calls our `pauseStream(stream)` which calls `releaseMicrophoneStream`.
- `destroy()` → `micVad.destroy()`; if `start()` never completed the package throws before releasing, so the
  adapter catches and logs a warning (known residual session leak until page unload).
- Callbacks forwarded to the engine: `onSpeechStart`, `onSpeechEnd(audio)`, `onVADMisfire`. Ignored:
  `onFrameProcessed`, `onSpeechRealStart`.

## 4. Engine ↔ application callbacks

Documented in [speech-engine.md](speech-engine.md#subscriptions): `onSpeechStart`, `onSpeechEnd`, `onError`,
`onStateChange`; each registration returns an unsubscribe function.

## 5. Runtime asset HTTP contract

| URL | Method | Consumer | Expected response |
| --- | --- | --- | --- |
| `/models/vad/vad.worklet.bundle.min.js` | HEAD then GET | `verifyVadAssets()`, `audioWorklet.addModule` | 200 JS (served `application/javascript`) |
| `/models/vad/silero_vad_v5.onnx` | HEAD then GET | `verifyVadAssets()`, `fetch` in `defaultModelFetcher` | 200 binary (`application/octet-stream`), 2,327,524 bytes |
| `/models/vad/ort-wasm-simd-threaded.mjs` | HEAD then dynamic import | `verifyVadAssets()`, ONNX Runtime in worker | 200 JS |
| `/models/vad/ort-wasm-simd-threaded.wasm` | HEAD then fetch | `verifyVadAssets()`, ONNX Runtime in worker | 200 `application/wasm`, 14,848,852 bytes |
| `/_next/static/media/ort.wasm.bundle.min.<hash>.mjs` | GET as worker script | Browser (`new Worker(..., {type:"module"})`) | 200 JS built from the generated module |
| `/models/vad/manifest.json` | none at runtime | Developer/audit tooling | Generated metadata: model, source package versions, bytes, sha256 |

`verifyVadAssets()` issues only `HEAD` requests to the four `/models/vad/` files before creating the VAD; any
non-2xx or network failure throws `SpeechEngineError("initialization", "VAD assets are not available locally: …")`.
There are no other network requests from application code.
