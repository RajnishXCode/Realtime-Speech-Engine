# Changelog

All notable changes to this project are documented here. Format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning follows `package.json` (`0.1.0`). There are no
Git tags or published releases yet; entries are derived from Git history and repository documentation.

## [Unreleased]

### Added

- ASR model research report `docs/research/asr-model-research.md` (browser-compatible model sizes, licenses,
  accuracy, ONNX Runtime Web compatibility, proposed shortlist) and proposed ADR 0007 for the speech-recognition
  model shortlist.

## [0.1.0] - 2026-12-13

First Milestone 1 implementation (commit `2737815`, on top of the `create-next-app` scaffold commit `16762f6`).
No speech recognition or transcription is included.

### Added

- Browser-based speech activity engine (`src/engine/`) with `SpeechEngine` API: `initialize()`, `start()`,
  `stop()`, `dispose()`, `onSpeechStart()`, `onSpeechEnd()`, `onError()`, `onStateChange()`,
  `getSnapshot()`, `getSegments()`, `clearSegments()`, `setMaxSegments()`.
- Microphone capture module with permission/device error mapping (`MicrophoneError`), device enumeration, stream
  release and native sample-rate reporting.
- Silero VAD v5 integration through `@ricky0123/vad-web@0.0.31` with configurable thresholds and timing
  (`positiveSpeechThreshold`, `negativeSpeechThreshold`, `redemptionMs`, `preSpeechPadMs`, `minSpeechMs`,
  `submitUserSpeechOnPause`) validated before use.
- Inference executed in ONNX Runtime Web's proxy Web Worker (`env.wasm.proxy = true`); generated, patched runtime
  module (`src/engine/vad/runtime/ort.wasm.bundle.min.mjs`) and Turbopack alias so the worker starts from a
  standalone asset.
- pnpm patch to `@ricky0123/vad-web@0.0.31` creating a fresh `sr` tensor per inference (proxy-mode buffer-transfer
  compatibility).
- Segment manager storing 16 kHz mono Float32 speech segments with unique IDs, timestamps, sample count, duration,
  frame-alignment validation and bounded history (`maxSegments`, default 50).
- Serialized lifecycle queue, token-guarded VAD callbacks, microphone track-ended recovery and non-terminal
  `dispose()`.
- Debug dashboard (`/`) showing initialization status, microphone status, VAD activity (Idle/Listening/Speaking),
  sample rates, segment count, latest segment duration, segment history, last speech callback and errors, with
  Initialize/Start/Stop/Dispose/Clear controls and per-segment playback through a shared `AudioContext`.
- React hooks `useSpeechEngine` and `useSegmentPlayback`.
- Self-hosted runtime assets under `public/models/vad/` (`silero_vad_v5.onnx`, `vad.worklet.bundle.min.js`,
  `ort-wasm-simd-threaded.mjs`, `ort-wasm-simd-threaded.wasm`) plus generated `manifest.json` with versions, sizes
  and sha256 hashes.
- Asset sync script `scripts/sync-vad-assets.mjs` (`pnpm sync:vad-assets`) and runtime patch generator
  `scripts/ort-proxy-worker-patch.mjs`.
- Headless Chrome/CDP end-to-end verification script `scripts/verify-browser.mjs` (`pnpm verify:browser`) covering
  detection, worker inference, local assets, playback, lifecycle, network isolation and denied-permission handling.
- Project documentation: `README.md`, `AGENTS.md`, `ARCHITECTURE.md`, `SKILLS.md`, `CONTRIBUTING.md`,
  `DECISIONS.md`, `DEVELOPMENT.md`, `TESTING.md`, `SECURITY.md`, `DEPLOYMENT.md`, `DOMAIN.md`, `docs/api/`,
  `docs/decisions/`, `CHANGELOG.md`.

### Changed

- Replaced the `create-next-app` starter page with the speech engine dashboard and updated page metadata in
  `src/app/layout.tsx`.
- Extended `next.config.ts` with the `turbopack.resolveAlias` entry for `onnxruntime-web/wasm`.
- Extended `eslint.config.mjs` ignores for generated VAD assets and runtime module.
- Added pnpm as the package manager configuration (`pnpm-lock.yaml`, `pnpm-workspace.yaml` patched dependencies,
  `package.json` scripts).

### Known limitations

- Speech segments are kept in memory only, capped by count (`maxSegments`) rather than bytes; no persistence.
- Disposing an engine that was initialized but never started leaves the ONNX model session loaded until page unload
  (`@ricky0123/vad-web` 0.0.31 `destroy()` limitation).
- Browser verification is Chromium-only and uses a synthetic speech recording and fake microphone.
- `next dev` under headless CDP did not hydrate in the development environment (HMR WebSocket failure).
