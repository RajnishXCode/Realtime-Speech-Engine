# Contributing

Thanks for improving Real-Time Speech Engine. This project is a browser-only VAD engine for Milestone 1; keep
changes focused and within scope.

## Prerequisites

- Node.js 22+ (browser verification needs global `WebSocket`/`fetch`).
- pnpm (the lockfile is `pnpm-lock.yaml`; `package-lock.json` is an unused artifact of `create-next-app`).
- Chrome/Chromium for end-to-end checks; macOS for the default synthetic test-audio generation, or provide
  `TEST_AUDIO`.
- A working microphone for manual testing (localhost counts as a secure context).

## Getting started

```bash
pnpm install    # also applies patches/@ricky0123__vad-web@0.0.31.patch
pnpm dev        # http://localhost:3000
```

Commands: `pnpm build`, `pnpm start`, `pnpm lint`, `pnpm exec tsc --noEmit -p tsconfig.json`,
`pnpm sync:vad-assets`, `pnpm verify:browser` (details in [DEVELOPMENT.md](DEVELOPMENT.md) and [TESTING.md](TESTING.md)).

## Scope

In scope: microphone capture, Silero VAD v5 detection via `@ricky0123/vad-web`/ONNX Runtime Web, 16 kHz segment
management, dashboard, local playback, self-hosted assets, verification.

Out of scope for this milestone — do not add: speech-to-text/transcription, Moonshine/Whisper, OpenAI/cloud
inference, backend APIs, WebSockets, authentication, database/persistent storage, or any network transmission of
audio. See [DOMAIN.md](DOMAIN.md).

## Coding conventions

- Strict TypeScript, no `any`; use the `@/` import alias.
- Keep `src/engine/**` free of React/Next imports and safe to import during SSR (no top-level browser API access).
  Keep audio work outside React; hooks/components only orchestrate and render.
- Lifecycle operations go through the engine queue; do not call the VAD controller directly from UI code.
- React client files use `"use client"`. Avoid `setState` synchronously in effect bodies. Subscriptions return
  unsubscribe functions.
- Match the existing style: double quotes, semicolons, 2-space indentation, Tailwind utility classes with minimal
  custom styling. Comments should explain constraints, not narrate code.
- Do not edit generated files (`public/models/vad/**`, `src/engine/vad/runtime/**`) or `package-lock.json` by hand.

## Branching and commits

No formal branching policy or CI is configured in this repository. Observed history:

- Default branch `main`; one feature commit (`2737815`) uses a conventional-style subject:
  `feat: implement Silero VAD with validated configuration, shared AudioContext segment playback, and SpeechEngine
  lifecycle management hooks`.
- Use similar concise imperative subjects (e.g. `feat: …`, `fix: …`, `docs: …`), keep changes scoped, and describe
  any change to engine lifecycle, VAD config, assets/patches or test expectations in the commit body.

## Testing requirements

Before opening a pull request:

1. `pnpm exec tsc --noEmit -p tsconfig.json` — pass.
2. `pnpm lint` — pass.
3. `pnpm build` — pass without warnings.
4. If you touched engine logic, hooks, UI, worker configuration, assets or build config: `pnpm build &&
   pnpm start -p 3100` and `pnpm verify:browser` — all checks pass (`28 passed, 0 failed`, plus any new checks).
5. For new behavior, extend `scripts/verify-browser.mjs` (or explain in the PR why it cannot be automated) and list
   manual verification performed. Never weaken an assertion to make a change pass.

## Pull request expectations

- Explain what changed and why; link the relevant ADR if you are changing or replacing a decision.
- List files of note, commands actually run, and any unverified platforms/features (Firefox/Safari, offline builds,
  real hardware are currently unverified).
- Keep the privacy boundary intact: no audio upload, no telemetry, no external CDN/runtime requests.
- Confirm lifecycle cleanup: at most one live microphone stream, tracks stopped on stop/dispose/unmount, bounded
  segment storage.

## Documentation requirements

Update docs in the same PR when behavior or contracts change:

- Public engine API, events, errors: `docs/api/speech-engine.md`, `DOMAIN.md`.
- Worker/worklet messages, asset URLs, protocol assumptions: `docs/api/worker-protocol.md` and, if a patch
  assumption changes, `SKILLS.md` §3–4.
- Architecture/lifecycle: `ARCHITECTURE.md` (keep implemented vs proposed clearly separate).
- New/changed decision or trade-off: add an ADR in `docs/decisions/` and update `DECISIONS.md`.
- Test coverage changes: `TESTING.md` and `AGENTS.md` expected check count if it changes.
- User-visible features/limitations: `README.md`. Record notable changes in `CHANGELOG.md` under `[Unreleased]`.

## How to add or modify a feature safely

1. Check scope and the relevant ADRs; identify whether the change touches the engine, hooks, UI, or assets.
2. Implement in the lowest layer first:
   - Types/defaults in `src/engine/types/*` (validation stays explicit; throw `SpeechEngineError` with an
     appropriate code).
   - Engine behavior in `src/engine/pipeline/*` or `src/engine/audio/microphone.ts` / `src/engine/vad/silero-vad.ts`;
     route lifecycle changes through the queue and keep the `vadToken` guard.
   - Mirror new snapshot/state in hooks only if the UI needs it; do not store PCM in React state.
3. Preserve invariants: 16 kHz mono, 512-sample alignment, no mutation/transfer of `segment.audio`, bounded
   segments, single microphone stream, listener isolation and unsubscribe functions, non-terminal `dispose()`.
4. Dashboard markup IDs used by tests must stay stable (or the test script must be updated together).
5. Add or adjust checks in `scripts/verify-browser.mjs`; run the full verification.
6. Update the documentation listed above.

### Package, patch and asset changes

- Never depend on a CDN at runtime. New assets must be copied from installed packages by
  `scripts/sync-vad-assets.mjs` into `public/models/vad/` and registered in `manifest.json`/`VAD_ASSET_FILES`.
- Changing the vad-web patch requires `pnpm patch` / `pnpm patch-commit` (never edit `node_modules` by hand) and a
  re-run of `pnpm sync:vad-assets` + `pnpm verify:browser`.
- Upgrading `@ricky0123/vad-web` or `onnxruntime-web` is not casual: expect the patch or runtime patch script to
  need attention; follow [SKILLS.md](SKILLS.md) §4.
