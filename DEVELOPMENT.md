# Development Guide

Local setup, workflow and troubleshooting for Real-Time Speech Engine. For contribution rules see
[CONTRIBUTING.md](CONTRIBUTING.md); for verification commands see [TESTING.md](TESTING.md).

## Setup

Requirements: Node.js (tested with Node 24.22; Node 22+ needed for the browser verification script), pnpm (tested
with pnpm 10.34 and 12.30), and Chrome/Chromium for end-to-end checks. A microphone is needed to exercise detection
in a real browser (localhost is a secure context).

```bash
pnpm install
pnpm dev          # http://localhost:3000
```

- Install requires network access to fetch npm packages. pnpm applies `patches/@ricky0123__vad-web@0.0.31.patch`
  via `pnpm-workspace.yaml` (`patchedDependencies`); if the patch fails to apply, see SKILLS §4.
- There are **no environment variables** required by the app, so no `.env` file or `.env.example` is needed. The
  browser verification script accepts optional `BASE_URL`, `CHROME_PATH`, `TEST_AUDIO`, `CHROME_DEBUG_PORT` (see
  [TESTING.md](TESTING.md)).
- Use **pnpm** only. `package-lock.json` is a leftover from `create-next-app` (it does not list `@ricky0123/vad-web`)
  and must not be used with npm install.

## Scripts (`package.json`)

| Script | Command | Notes |
| --- | --- | --- |
| `dev` | `next dev` | Turbopack dev server. `next dev` may rewrite the Next.js agent blocks in `AGENTS.md`; keep them. |
| `build` | `next build` | Production build; emits the standalone proxy worker asset from the generated runtime module. |
| `start` | `next start` | Serve the production build (`pnpm start -p 3100` for verification). |
| `lint` | `eslint` | ESLint 10 flat config with `eslint-config-next`. |
| `sync:vad-assets` | `node scripts/sync-vad-assets.mjs` | Re-copies model/runtime assets from `node_modules` into `public/models/vad/` with `manifest.json` and regenerates the patched runtime module. |
| `verify:browser` | `node scripts/verify-browser.mjs` | Headless Chrome/CDP suite against an already running server. |

Type checking has no npm script; run `pnpm exec tsc --noEmit -p tsconfig.json`.

## Day-to-day workflow

1. Read the relevant ADRs in `docs/decisions/` before touching engine, VAD, worker or asset code.
2. Change code:
   - Engine/pipeline logic: `src/engine/**` (no React imports, SSR-safe module top levels).
   - Types and defaults: `src/engine/types/**`.
   - React integration: `src/hooks/**`, components, `src/app/page.tsx`.
   - Assets/patches: `scripts/**`, `patches/**`, `next.config.ts` (run `pnpm sync:vad-assets` after asset/package
     changes).
3. Run `pnpm exec tsc --noEmit -p tsconfig.json`, `pnpm lint`, `pnpm build`.
4. Run `pnpm start -p 3100` + `pnpm verify:browser` for browser-facing changes.
5. Update the matching docs (`README.md`, `ARCHITECTURE.md`, `DOMAIN.md`, `TESTING.md`, ADRs/`DECISIONS.md`).

### Working on the dashboard in dev mode

`pnpm dev` works in a normal browser. Note: in the implementation environment, headless Chrome driven over CDP did
not hydrate the `next dev` page because the HMR WebSocket failed to connect (`/_next/hmr` handshake error); the same
harness works against the production build. If buttons appear dead in Chrome DevTools while on `next dev`, check the
console for HMR/WebSocket errors and verify against a production build before suspecting app code.

## Assets and dependencies workflow

- Generated files — regenerate with `pnpm sync:vad-assets`, never hand-edit: `public/models/vad/*` (including
  `manifest.json`) and `src/engine/vad/runtime/ort.wasm.bundle.min.mjs`. Both locations are ESLint-ignored.
- After `pnpm install` or changing `@ricky0123/vad-web`/`onnxruntime-web`, run `pnpm sync:vad-assets` and inspect
  `git diff public/models/vad/manifest.json` for version/checksum changes.
- Regenerate the pnpm patch after a vad-web upgrade: `pnpm patch @ricky0123/vad-web@<version> --edit-dir <dir>`,
  apply the fresh `sr` tensor in `dist/models/silero.js` (ADR 0002), `pnpm patch-commit <dir>`.
- See [SKILLS.md](SKILLS.md) §3–4 for why both patches exist and how the sync script protects against upstream
  changes.

## Debugging pointers

- Chrome DevTools → Sources → Threads/Workers: the `ort-wasm-proxy-worker` appears after **Initialize**; the
  AudioWorklet appears after **Start**.
- Network panel: `/models/vad/*` requests, the emitted `/_next/static/media/ort.wasm.bundle.min.*.mjs` worker
  script, and no external domains.
- Dashboard status fields map to `SpeechEngineSnapshot` (`initStatus`, `microphone`, `activity`,
  `microphoneSampleRate`, `segmentCount`, `latestSegment.durationMs`, `error`).
- The browser suite prints a diagnostic block on failure (status fields, workers, asset requests, console errors).
- Detailed symptom → cause table: [SKILLS.md](SKILLS.md) §8.

## Common environment issues

- **pnpm prints `Failed to build the HTTP client … invalid peer certificate` before scripts:** pnpm 12's dependency
  verification tries to access the registry before running scripts; in restricted/certificate-proxied networks it
  warns and continues. Scripts still run; it is not an application error. Avoid disabling verification globally in
  committed config unless the team agrees.
- **No microphone in the test environment:** use the fake device flags in `scripts/verify-browser.mjs` or run
  `pnpm verify:browser`; a real browser requires allowing microphone access for localhost.
- **`next dev` recreates Next.js blocks in `AGENTS.md`:** expected; keep them committed.
