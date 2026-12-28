# AGENTS.md

Instructions for AI coding agents working in this repository. For deeper references see
[ARCHITECTURE.md](ARCHITECTURE.md), [SKILLS.md](SKILLS.md), [DOMAIN.md](DOMAIN.md), [TESTING.md](TESTING.md) and
[docs/api/](docs/api/speech-engine.md).

## Project overview

Real-Time Speech Engine is a browser-native **voice activity detection (VAD)** engine plus a small debug dashboard.
Silero VAD v5 runs locally through `@ricky0123/vad-web` and ONNX Runtime Web; model inference executes in ONNX
Runtime's proxy Web Worker. Audio is captured with `getUserMedia` + Web Audio, resampled to 16 kHz by the VAD
package's AudioWorklet, cut into speech segments, kept in bounded in-memory history and playable from the dashboard.

Milestone 1 scope: VAD only. **Do not add** speech-to-text, Moonshine/Whisper, OpenAI or other cloud inference,
backend APIs, WebSockets, authentication, databases or audio upload of any kind.

## Repository structure

```
src/
  app/            layout.tsx, page.tsx (debug dashboard), globals.css, favicon.ico
  components/     audio-controls.tsx, speech-indicator.tsx, segment-list.tsx (presentational only)
  hooks/          use-speech-engine.ts, use-segment-playback.ts ("use client")
  engine/         framework-independent engine; MUST NOT import React or Next
    audio/        microphone.ts     getUserMedia, error mapping, stream release
    vad/          silero-vad.ts     vad-web binding, asset checks, ORT proxy config
      runtime/    GENERATED patched ONNX Runtime module (do not edit)
    pipeline/     segment-manager.ts, speech-engine.ts (SpeechEngine + queue + state)
    types/        audio.ts, engine.ts
public/models/vad/   self-hosted model/runtime assets + manifest.json (generated, do not edit)
scripts/            sync-vad-assets.mjs, ort-proxy-worker-patch.mjs, verify-browser.mjs
patches/            pnpm patch applied to @ricky0123/vad-web (do not edit node_modules instead)
docs/api/, docs/decisions/   API contracts and ADRs
```

## Technology stack

- Next.js 16.5.1 (App Router, Turbopack, `cacheComponents`, `partialPrefetching`, React Compiler), React 19.3.1,
  TypeScript 5 strict (`noEmit`), Tailwind CSS 4 via `@tailwindcss/turbopack`, ESLint 10 + `eslint-config-next`.
- `@ricky0123/vad-web@0.0.31` (patched through pnpm `patchedDependencies`) → `onnxruntime-web@1.31.1`.
- pnpm is the package manager (`pnpm-lock.yaml`, `pnpm-workspace.yaml`). `package-lock.json` is a stale leftover
  from `create-next-app`; ignore it. There is no test framework and no CI configuration.

## Commands

| Command | Purpose |
| --- | --- |
| `pnpm dev` | Dev server on http://localhost:3000 |
| `pnpm build` | Production build (Turbopack) |
| `pnpm start` | Serve production build (use `-p 3100` for browser verification) |
| `pnpm lint` | ESLint |
| `pnpm exec tsc --noEmit -p tsconfig.json` | Strict type check |
| `pnpm sync:vad-assets` | Regenerate `public/models/vad/*` and `src/engine/vad/runtime/ort.wasm.bundle.min.mjs` |
| `pnpm verify:browser` | Headless Chrome end-to-end suite (needs a server already running, see [TESTING.md](TESTING.md)) |
| `pnpm patch @ricky0123/vad-web@0.0.31` / `pnpm patch-commit <dir>` | Change the pnpm dependency patch |

## Coding conventions

- Strict TypeScript; no `any`. Import project code via the `@/` alias. Engine code uses no framework types.
- Engine modules (`src/engine/**`) must be importable during SSR: no top-level access to `window`, `navigator`,
  `AudioContext`, etc. Browser APIs belong inside functions. `@ricky0123/vad-web` is imported dynamically inside
  `createSileroVad()` on purpose.
- Keep audio processing out of React. Components receive snapshot data/props; hooks own engine and playback
  lifecycles; only `src/engine/**` touches microphone, VAD and segment data.
- React client files start with `"use client"`. Do not call `setState` synchronously in an effect
  (`react-hooks/set-state-in-effect` is an error). The engine is created once with `useState(() => createSpeechEngine(...))`
  and subscribed through `useSyncExternalStore`; `dispose()` is intentionally non-terminal so Strict Mode's
  effect replay works.
- `on*` registration methods return an unsubscribe function. Listener exceptions are caught and logged; a listener
  must never break the engine.
- Comments explain constraints (package quirks, browser requirements), not obvious code. Keep the existing
  double-quote, semicolon, 2-space style. UI styling stays minimal Tailwind; the dashboard is an engineering tool,
  not a polished product.
- Update docs when you change behavior. Generated files (`public/models/vad/**`, `src/engine/vad/runtime/**`) are
  ESLint-ignored and must never be hand-edited.

## Architecture rules and hard constraints

1. **Own the microphone, not vad-web.** `SpeechEngine.start()` acquires the stream through `microphone.ts` and
   hands it to the VAD via `getStream`/`resumeStream` callbacks (`silero-vad.ts`). This is required because a
   failed `getUserMedia` permanently breaks a `MicVAD` instance (see [SKILLS.md](SKILLS.md)).
2. **Serialize lifecycle operations.** `start()`, `stop()` and `dispose()` go through the engine's `run()` promise
   queue. Never call the VAD directly or add a lifecycle path that bypasses the queue. `initialize()` dedupes
   concurrent attempts with `initAttempt`.
3. **Worker inference depends on two patches.** Do not remove `ort.env.wasm.proxy = true`, the Turbopack
   `resolveAlias` for `onnxruntime-web/wasm`, `scripts/ort-proxy-worker-patch.mjs`, or the pnpm patch on
   `dist/models/silero.js`. Details: [DECISIONS.md](DECISIONS.md), ADR 0001 and 0002.
4. **Assets are self-hosted.** The runtime loads only `/models/vad/*` (model, AudioWorklet, ORT WASM loader/binary)
   and the build-emitted `/_next/static/media/ort.wasm.bundle.min.*.mjs` (same origin). Never add a CDN URL.
   After changing model or package versions run `pnpm sync:vad-assets`; the model variant (`v5`) is declared in
   both `scripts/sync-vad-assets.mjs` and `src/engine/vad/silero-vad.ts`, and they must match.
5. **Segments are 16 kHz, frame-aligned, bounded.** Segments are `Float32Array` mono PCM at `TARGET_SAMPLE_RATE`
   (16000) and their length must be a multiple of `VAD_FRAME_SAMPLES` (512); `SegmentManager` enforces this and
   caps history at `maxSegments` (default 50). Never mutate or transfer `segment.audio`; playback copies it into
   an `AudioBuffer`.
6. **Errors are typed and surfaced twice.** Throw/reject with `SpeechEngineError` (with a `code`), update
   `snapshot.error`, emit `onError`, then reject the awaited call. Microphone failures keep the VAD instance;
   failures inside the VAD start path tear it down and reset `initStatus` to `uninitialized`.
7. **Privacy boundary.** No application network calls that transmit audio or telemetry. The only `fetch` in
   engine code is the `HEAD` asset-existence check in `verifyVadAssets()`. No backend, no storage, no analytics.

## Rules for modifying existing code

- Inspect the real file before editing; parts of the engine have non-obvious reasons documented in ADRs.
- Make the smallest coherent change. Do not reformat unrelated code, swap package managers, or "upgrade while
  you're there".
- Do not remove or reword the Next.js agent blocks at the bottom of this file; `next dev` maintains them.
- Do not edit `package-lock.json`, generated assets, or `node_modules` directly.
- When changing `SpeechEngine` behavior, update `src/engine/types/*`, the hooks, the dashboard if needed,
  `scripts/verify-browser.mjs` (add/adjust checks) and the relevant docs in the same change.
- If a dependency upgrade breaks a patch, regenerate the patch with `pnpm patch` and re-run
  `pnpm sync:vad-assets`; the sync script fails loudly if upstream patterns changed.

## Testing and verification requirements

Run and report honestly what you actually ran:

1. `pnpm exec tsc --noEmit -p tsconfig.json`
2. `pnpm lint`
3. `pnpm build` (must be warning-free)
4. For engine, worker, asset, UI or script changes: `pnpm start -p 3100` in one terminal and `pnpm verify:browser`
   in another. Expected result: `28 passed, 0 failed` (plus any checks you add).

Do not weaken or delete checks to make the suite pass. Browser verification targets the **production** build.
`next dev` was observed not to hydrate under headless CDP in a sandboxed environment (HMR websocket failure); this
is an environment limitation, not a reason to change app code. Never present an untested claim (Firefox/Safari,
offline builds, performance) as verified. Full details and manual checks: [TESTING.md](TESTING.md).

## Security and privacy

- No audio leaves the browser. Do not log segment audio or metadata that could identify a speaker beyond what the
  dashboard shows.
- Microphone permission is requested only on `start()` (never during `initialize()`). Stop and dispose must stop
  all tracks; `handleMicrophoneEnded` recovers from device removal or permission revocation.
- Keep runtime assets same-origin and self-hosted. The browser test enforces "every request same-origin".
- `pnpm verify:browser` uses `--no-sandbox` only for the throwaway test browser; never apply that flag or test
  hooks to the application.
- Never commit secrets or real recordings. Test audio is synthesized locally.

## Definition of Done

- Types, lint and production build pass; browser suite passes for any browser-facing change (or the report states
  exactly what could not be run and why).
- Lifecycle cleanup is preserved: one live microphone stream at most, all tracks stopped on stop/dispose, no
  leaked listeners or AudioContexts, segments bounded and clearable.
- No new network egress, CDN URL, backend or out-of-scope feature.
- Generated assets are regenerated from packages (not hand-edited); patches still apply.
- Documentation updated to match the implementation; report lists files changed, commands run and remaining gaps.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:nextjs-agent-upgrade -->

## Next.js upgrade reminders

Upgrade reminders emitted by this project's installed Next.js CLI during `next dev` or `next build` are part of the `experimental.agentUpgrade` workflow. Follow these reminders' instructions while respecting user instructions declining upgrades.

<!-- END:nextjs-agent-upgrade -->
