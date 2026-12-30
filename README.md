# Real-Time Speech Engine

A browser-native voice activity detection (VAD) engine that knows when you start and stop speaking — without sending
a single audio frame to a server. Built on Silero VAD v5 and ONNX Runtime Web, with inference running off the main
thread in a Web Worker.

Milestone 1 covers voice activity detection only: no speech recognition or transcription.

## Features

- **On-device voice activity detection** with Silero VAD v5 through
  [`@ricky0123/vad-web`](https://www.npmjs.com/package/@ricky0123/vad-web) and ONNX Runtime Web.
- **Worker-based inference** using ONNX Runtime's proxy Web Worker; the main thread handles capture and frame
  orchestration but not WASM inference.
- **Self-hosted model and runtime assets** under `public/models/vad/` (model, AudioWorklet, ONNX WASM loader and
  binary, with a generated manifest of versions and sha256). No CDN is used for inference assets.
- **16 kHz PCM processing** — microphone audio is resampled and framed into 512-sample (32 ms) 16 kHz frames by the
  VAD package's AudioWorklet; segments are mono `Float32Array`.
- **Bounded speech segment history** (default 50 segments, in memory) with metadata: id, start time, duration,
  sample count, sample rate.
- **In-dashboard playback** of detected segments with play/stop controls.
- **Programmable engine API** independent of React (`createSpeechEngine`), plus React hooks for the dashboard.
- **Automated browser testing** with headless Chrome over the DevTools protocol (28 checks) covering permissions,
  speech callbacks, worker inference, local assets, playback, lifecycle and network origin.

## How it works

```mermaid
flowchart LR
  A["1. Capture\nMicrophone via getUserMedia"] --> B["2. Frame\nAudioWorklet resamples to 16 kHz\nand emits 512-sample frames"]
  B --> C["3. Infer\nORT proxy worker runs Silero VAD v5\nwith self-hosted model + WASM"]
  C --> D["4. React\nSpeech start/end events update\nthe dashboard; segments stored + playable"]
  D --> E["5. Verify\nHeadless Chrome checks permissions,\ncallbacks, assets and lifecycle"]
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for the full data flow, state machine and worker/protocol details.

## Technology stack

- Next.js 16.5.1 (App Router, Turbopack), React 19.3.1, TypeScript 5 (strict), Tailwind CSS 4
- `@ricky0123/vad-web@0.0.31` (patched via pnpm), which depends on `onnxruntime-web@1.31.1`
- Silero VAD v5 (`silero_vad_v5.onnx`), ONNX Runtime Web (WASM execution provider)
- Web Audio API (AudioWorklet), Web Workers, MediaDevices (`getUserMedia`)
- pnpm

## Getting started

Requirements: Node.js 22+ (24.22 tested), pnpm, a browser with AudioWorklet and WebAssembly SIMD, and a secure
context (`localhost` or HTTPS) for microphone access. The first load transfers about 17 MB of model/runtime assets
from the app itself.

```bash
pnpm install
pnpm dev          # http://localhost:3000
```

The install step applies the local patch to `@ricky0123/vad-web` through pnpm's `patchedDependencies`.

### Commands

```bash
pnpm dev                # development server
pnpm build              # production build
pnpm start              # serve the production build
pnpm lint               # ESLint
pnpm exec tsc --noEmit -p tsconfig.json   # strict type check
pnpm sync:vad-assets    # regenerate model/runtime assets from installed packages
pnpm verify:browser     # headless Chrome end-to-end checks (server must be running)
```

## Using the dashboard

1. **Initialize** loads the self-hosted model and starts the inference worker. It does not request the microphone.
2. **Start** requests microphone permission and begins detection. Status moves between `Listening` and `Speaking`.
3. Completed utterances appear under **Segment history** with duration, sample count and sample rate (16000 Hz).
   **Play** / **Stop** plays a stored segment locally through Web Audio.
4. **Stop** releases the microphone. **Dispose** unloads the VAD/worker session and clears history; the engine can be
   initialized again afterwards. **Clear** removes stored segments (stops playback first).

## Using the engine in code

The engine has no React or Next.js dependency (`src/engine/`):

```ts
import { createSpeechEngine } from "@/engine/pipeline/speech-engine";

const engine = createSpeechEngine({
  vad: { positiveSpeechThreshold: 0.4 },
  maxSegments: 20,
});

const offEnd = engine.onSpeechEnd((segment) => {
  // segment.audio: Float32Array, mono, 16 kHz, length % 512 === 0
  // segment.durationMs, segment.sampleCount, segment.sampleRate, segment.startedAt / endedAt
});
const offError = engine.onError((error) => console.warn(error.code, error.message));

await engine.start(); // initializes on demand, requests microphone
// ...
await engine.stop();  // releases microphone, keeps model loaded
offEnd();
offError();
await engine.dispose(); // releases model/worker, clears segments
```

`initialize()`, `start()`, `stop()` and `dispose()` are serialized in call order and safe under rapid Start/Stop.
Events (`onSpeechStart`, `onSpeechEnd`, `onError`, `onStateChange`) return unsubscribe functions. Full API contract:
[docs/api/speech-engine.md](docs/api/speech-engine.md).

## Project structure

```
src/
  app/           page.tsx (dashboard), layout.tsx, globals.css
  components/    audio-controls.tsx, speech-indicator.tsx, segment-list.tsx
  hooks/         use-speech-engine.ts, use-segment-playback.ts
  engine/        framework-independent engine
    audio/       microphone.ts          capture, error mapping, stream release
    vad/         silero-vad.ts          vad-web integration, assets, proxy-worker inference
      runtime/   generated patched ONNX Runtime module
    pipeline/    speech-engine.ts, segment-manager.ts
    types/       audio.ts, engine.ts
public/models/vad/   model, AudioWorklet, ONNX WASM files, manifest.json (generated)
scripts/            sync-vad-assets.mjs, ort-proxy-worker-patch.mjs, verify-browser.mjs
patches/            pnpm patch for @ricky0123/vad-web
docs/               api contracts and architecture decision records (ADRs)
```

## Model and runtime assets

Runtime files are copied from the installed packages by `pnpm sync:vad-assets` (never fetched from a CDN):

| File | Source |
| --- | --- |
| `public/models/vad/silero_vad_v5.onnx` | Silero VAD v5 from `@ricky0123/vad-web@0.0.31` |
| `public/models/vad/vad.worklet.bundle.min.js` | `@ricky0123/vad-web` capture + resampling AudioWorklet |
| `public/models/vad/ort-wasm-simd-threaded.mjs` / `.wasm` | `onnxruntime-web@1.31.1` WASM runtime |
| `public/models/vad/manifest.json` | Generated: versions, sizes, sha256 |
| `src/engine/vad/runtime/ort.wasm.bundle.min.mjs` | Generated patched runtime; emitted by the build as the worker script |

Two package incompatibilities with worker-mode inference are handled locally, and both fail loudly if upstream
patterns change:

- ONNX Runtime's proxy worker cannot start from a Turbopack chunk, so
  `scripts/ort-proxy-worker-patch.mjs` generates a runtime copy whose worker URL is a standalone asset
  (aliased in `next.config.ts`).
- `@ricky0123/vad-web@0.0.31` reuses one sample-rate tensor across runs, which proxy mode detaches after the first
  frame; `patches/@ricky0123__vad-web@0.0.31.patch` creates a fresh tensor per inference.

After upgrading either package: re-check/regenerate the pnpm patch, run `pnpm sync:vad-assets`, then rebuild and run
`pnpm verify:browser`. Details: [SKILLS.md](SKILLS.md) §3–4 and [DECISIONS.md](DECISIONS.md).

## Testing

```bash
pnpm exec tsc --noEmit -p tsconfig.json
pnpm lint
pnpm build
pnpm start -p 3100        # terminal 1
pnpm verify:browser       # terminal 2 → 28 passed, 0 failed
```

`pnpm verify:browser` drives headless Chrome (no extra npm dependencies) with a fake microphone playing a
synthesized speech recording. It checks: initialization without mic access, worker inference
(`ort-wasm-proxy-worker` fetching local WASM), AudioWorklet activity, a single microphone stream released on Stop,
speech-start/end callbacks, 16 kHz frame-aligned segment metadata, playback duration and stop, rapid Start/Stop,
dispose/re-initialize, denied-permission handling, and that every network request is same-origin with no console
errors.

Harness options: `BASE_URL`, `CHROME_PATH`, `TEST_AUDIO`, `CHROME_DEBUG_PORT`. Defaults for audio synthesis
(`say`/`afconvert`) and Chrome path target macOS; see [TESTING.md](TESTING.md) for Linux/other setup and for the
list of scenarios not covered by automation. The test browser runs with `--no-sandbox` (test-only, never the app).

## Limitations and current status

Verified in this repository: the 28-check headless Chromium suite on the production build, TypeScript, ESLint and the
production build. Not verified: Firefox/Safari, real microphone hardware (tests use Chrome's fake capture device),
deployment on a remote host, offline builds, and main-thread performance benchmarks.

- Segment history is in memory only and bounded by **count** (`maxSegments`), not bytes; no persistence, download
  or export.
- Disposing an engine that was initialized but never started leaves the ONNX model session loaded until the page
  unloads (`@ricky0123/vad-web` `destroy()` limitation); disposing after a successful start releases it.
- ONNX Runtime runs its WASM backend single-threaded because cross-origin isolation headers are not configured.
- `next/font/google` fetches Geist fonts at build time (self-hosted at runtime); `next dev` was observed not to
  hydrate under headless CDP in a sandboxed environment (HMR WebSocket), so verification targets the production
  build.
- No backend, speech-to-text, cloud inference, analytics or audio upload exists or is planned in this milestone.
- Unused `create-next-app` SVG files remain in `public/`, and a stale `package-lock.json` remains alongside
  `pnpm-lock.yaml`.

## Documentation

- [ARCHITECTURE.md](ARCHITECTURE.md) — implemented system design, data flow, worker inference, errors, memory.
- [DOMAIN.md](DOMAIN.md) — VAD and segment terminology, timing rules, error codes, scope.
- [SKILLS.md](SKILLS.md) — engineering playbooks (VAD tuning, worker/patches, assets, debugging, verification).
- [DEVELOPMENT.md](DEVELOPMENT.md) — local setup, workflows, troubleshooting.
- [TESTING.md](TESTING.md) — check details, harness mechanics, gaps, manual checklist.
- [DECISIONS.md](DECISIONS.md) and [docs/decisions/](docs/decisions/) — architectural decisions and ADRs.
- [docs/api/speech-engine.md](docs/api/speech-engine.md), [docs/api/worker-protocol.md](docs/api/worker-protocol.md) — contracts.
- [docs/research/asr-model-research.md](docs/research/asr-model-research.md) — Milestone 2 ASR model research (proposed shortlist).
- [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md), [DEPLOYMENT.md](DEPLOYMENT.md), [CHANGELOG.md](CHANGELOG.md), [AGENTS.md](AGENTS.md).
