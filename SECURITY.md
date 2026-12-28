# Security Policy

## Supported versions

There are no tagged releases yet. The current `main` (package version `0.1.0`) is the only maintained line.

## Privacy and data handling model

Real-Time Speech Engine is designed so audio never leaves the browser:

- **Capture and processing:** microphone audio flows only through `getUserMedia`, the Web Audio graph
  (`AudioWorklet` / `ScriptProcessor`), ONNX Runtime Web's WASM in a dedicated worker, and in-memory JS arrays.
- **No upload or telemetry:** application code contains no backend calls, analytics, WebSockets or audio upload.
  The only `fetch` under `src/engine/` is a same-origin `HEAD` request in `verifyVadAssets()` that checks the four
  `/models/vad/*` files exist. Segments live in memory only (bounded by `maxSegments`, default 50) and disappear on
  reload, `clearSegments()` or `dispose()`.
- **No storage:** no cookies, localStorage, IndexedDB or database is used by application code.
- **Same-origin runtime assets:** model, AudioWorklet, ONNX WASM loader/binary and the emitted worker script are
  served by the app itself. No CDN is used. The automated browser suite asserts every captured request is
  same-origin (check 25 in [TESTING.md](TESTING.md)).
- **Fonts:** `next/font/google` self-hosts Geist/Geist Mono; fonts are fetched from Google Fonts at **build time**
  (not from a third party at runtime) and served from `/_next/static/media/`. Builds therefore require network
  access unless the font cache is warm; runtime pages do not contact Google.

Caveat for absolute claims: these statements cover application code and what the automated Chromium test
exercises. They are not a guarantee against operating-system/browser-level behavior, or against code paths not
covered by the tests (see [TESTING.md](TESTING.md) §3). If you deploy behind additional proxies, analytics or browser
extensions, those are outside this repository's control.

## Permissions

- Microphone access is requested only when the user triggers **Start** (`engine.start()`); `initialize()` loads the
  model without touching the microphone (asserted by the browser suite).
- `getUserMedia` requires a secure context (HTTPS or localhost). The code reports `not-supported` when the API is
  unavailable.
- All microphone tracks are stopped on `stop()`, `dispose()`, start failure, and hook unmount. A track `ended` event
  (device unplugged or permission revoked) is handled and moves the engine to idle with a `microphone-ended` error.
- No other browser permissions are requested.

## Network surface (actual)

- App page, JS/CSS/font chunks and `/models/vad/*` assets from the same origin.
- `HEAD /models/vad/{vad.worklet.bundle.min.js,silero_vad_v5.onnx,ort-wasm-simd-threaded.mjs,ort-wasm-simd-threaded.wasm}`
  before VAD initialization.
- `GET` of those model/runtime files during initialization/start; the proxy worker gets the `.mjs` and `.wasm`.
- `GET /_next/static/media/ort.wasm.bundle.min.<hash>.mjs` as the dedicated worker script.
- No other endpoints exist: there are no API routes, server actions, middleware or backend calls in this repo.

## Security headers and deployment

`next.config.ts` configures no security headers (no CSP, COOP/COEP, Permissions-Policy or HSTS). No COOP/COEP is
needed for the current single-threaded WASM fallback; adding them would enable multi-threaded WASM but also affects
embedding. Recommendations for a deployment are in [DEPLOYMENT.md](DEPLOYMENT.md) (serve over HTTPS, add CSP allowing
`'self'` scripts/workers/wasm and `worker-src 'self' blob:` only if you introduce blob workers, set
`Permissions-Policy` if embedding). Because a page that can run script can use an already-granted microphone through
the engine API, XSS protection (CSP, dependency hygiene) is the main application-level control.

## Supply chain and patched dependencies

- Dependencies are pinned in `pnpm-lock.yaml`; runtime binaries come from `@ricky0123/vad-web@0.0.31` and
  `onnxruntime-web@1.31.1`. `public/models/vad/manifest.json` records their sha256 hashes.
- Two local patches modify dependency behavior; review them as code:
  - `patches/@ricky0123__vad-web@0.0.31.patch` — fresh `sr` tensor per inference (proxy-mode compatibility).
  - `scripts/ort-proxy-worker-patch.mjs` — generates `src/engine/vad/runtime/ort.wasm.bundle.min.mjs` with asserted
    substitutions (worker URL, module worker type, dead URL references). The sync script fails if upstream code
    no longer matches.
- `pnpm install` re-applies the patch and verifies its hash through the lockfile. Do not replace these with
  hand-edited `node_modules` or unreviewed forks.
- The browser verification browser runs with `--no-sandbox` against a throwaway temporary profile. That is a test
  harness trade-off on macOS (sandboxed audio service cannot read the fake WAV) and must never be applied to the
  application or a daily-use browser profile.

## Reporting a vulnerability

No security contact or reporting channel is documented in this repository yet. Until one is defined, report
privately to the repository owner/maintainer rather than opening a public issue with exploit details. Please include
affected version/commit, reproduction steps and impact.
