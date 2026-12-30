# Architectural Decisions

Register of decisions supported by source code, Git history (`16762f6` create-next-app scaffold, `2737815`
Milestone 1 implementation) and existing documentation. Detail lives in the linked ADRs under `docs/decisions/`.
Anything without evidence is listed under **Undocumented reasoning** rather than invented.

## Decision register

| ID | Decision | Status | Why (short) | Alternatives / notes |
| --- | --- | --- | --- | --- |
| [0001](docs/decisions/0001-ort-proxy-worker-and-runtime-patch.md) | Inference runs in ONNX Runtime Web's proxy Web Worker; `onnxruntime-web/wasm` is aliased to a generated, patched runtime | Accepted | `vad-web` has no inference worker; proxy mode is the only supported off-main-thread path, and its worker cannot start from a Turbopack chunk | Own worker (rejected: would duplicate package internals); main-thread WASM (rejected: requirement) |
| [0002](docs/decisions/0002-vad-web-sr-tensor-patch.md) | pnpm patch to `@ricky0123/vad-web@0.0.31` creates a fresh `sr` tensor per inference | Accepted | Proxy mode transfers input buffers; the package reused one `sr` tensor → `DataCloneError` after the first frame | Main-thread inference (dropped); upstream fix (preferred long-term) |
| [0003](docs/decisions/0003-engine-owns-microphone-and-serialized-lifecycle.md) | Engine acquires the microphone itself and serializes `start`/`stop`/`dispose` in a promise queue | Accepted | Independent permission/device errors; a failed `MicVAD.start()` bricks the instance; rapid Start/Stop must be safe | Letting vad-web call `getUserMedia` (rejected: opaque errors, no retry) |
| [0004](docs/decisions/0004-self-hosted-vad-assets-sync-script.md) | All runtime assets are self-hosted; `pnpm sync:vad-assets` copies them from installed packages and records sha256 | Accepted | Offline operation, no CDN, file names must match installed package versions, upgrade-safe | Committing vendored binaries without script (rejected: drifts silently) |
| [0005](docs/decisions/0005-bounded-in-memory-segments-and-playback.md) | Segments stay in memory, capped by count (`maxSegments`, default 50); playback copies to `AudioBuffer` | Accepted | Avoid unbounded PCM retention; keep engine audio immutable and React free of PCM | Byte cap (not implemented); IndexedDB (out of scope) |
| [0006](docs/decisions/0006-react-hooks-external-store-and-reusable-dispose.md) | `useSpeechEngine` creates the engine once, uses `useSyncExternalStore`; `dispose()` is non-terminal | Accepted | Keeps engine outside React, SSR-safe, and compatible with React Strict Mode effect replay | Disposing permanently (rejected: breaks Strict Mode); state in components (rejected) |
| [0007](docs/decisions/0007-asr-model-candidate-shortlist.md) | ASR model shortlist: Moonshine Tiny ONNX (primary), Moonshine Streaming Tiny via `@moonshine-ai/moonshine-wasm` (challenger), Whisper tiny.en ONNX (fallback) | **Proposed** (measurement gate open) | Smallest ONNX footprints, permissive licenses, English 16 kHz; see [research report](docs/research/asr-model-research.md) | Rejected: Parakeet, Cohere nano, wav2vec2, Vosk, Moonshine Micro |

Decisions that should **not** be changed casually:

- Worker inference path, the Turbopack alias, the ORT runtime patch and the `sr` patch (ADRs 0001–0002).
- Engine ownership of the microphone and the serialized queue (ADR 0003).
- Asset locations/names and the sync script contract (ADR 0004).
- 16 kHz / 512-sample segment invariant and non-mutation of `segment.audio` (ADR 0005).
- Non-terminal `dispose()` and listener-unsubscribe contract (ADR 0006).

## Scaffolding decisions from `create-next-app` (evidence: `16762f6`, config files)

- Next.js App Router, React 19, TypeScript strict, Tailwind CSS 4 via `@tailwindcss/turbopack`.
- `next.config.ts` enables `cacheComponents`, `partialPrefetching` and `reactCompiler`; `next/font/google` Geist
  fonts are configured in `src/app/layout.tsx`.
- ESLint uses `eslint-config-next` core-web-vitals + typescript presets.

## Undocumented reasoning

These exist in the code or config but their motivation is not recorded in the repository:

- Why Next.js 16.5.1 specifically (vs another version) and why the `cacheComponents` / `partialPrefetching` /
  `reactCompiler` flags are on — present since the initial scaffold.
- Why Silero VAD **v5** was chosen over `v6` or `legacy` (all three ship with vad-web 0.0.31); only v5 is synced.
- Why the default thresholds equal vad-web's defaults (`0.3 / 0.25 / 1400 / 800 / 400`) — the code comment says
  they mirror the package, except `submitUserSpeechOnPause: true`; no tuning study is recorded.
- Why `maxSegments` defaults to 50.
- Why Tailwind is kept for a minimal dashboard.
- Why no unit test runner (Jest/Vitest) was added; only the CDP-based browser script exists.
- Why `package-lock.json` from the initial npm install remains committed alongside `pnpm-lock.yaml`.

## Constraints that shaped decisions

- `@ricky0123/vad-web@0.0.31` depends on `onnxruntime-web@1.31.1`, which only ships a threaded WASM build and a
  proxy worker that derives its script URL from `import.meta.url`.
- Turbopack `rules` (loaders) are not applied to files in `node_modules` (observed during implementation), so a
  dependency file could not be loaded-modified in place; `resolveAlias` works, hence ADR 0001's alias approach.
- No COOP/COEP headers are configured, so ONNX Runtime runs WASM with `numThreads = 1` (its default when
  `crossOriginIsolated` is false) inside the worker. Silero VAD is small enough for this to be acceptable in the
  observed runs (~31 inferences/s in the worker), though no formal benchmark exists.
