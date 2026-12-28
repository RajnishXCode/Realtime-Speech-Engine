# Deployment Guide

Real-Time Speech Engine is a standard Next.js App Router application with no server-side APIs, database or
environment variables. It builds to a static page plus static assets served by `next start` (or any Next.js-capable
host).

## Build and run

```bash
pnpm install --frozen-lockfile
pnpm build
pnpm start            # default port 3000; use -p <port> to change
```

- Node.js 22+ is recommended for the tooling (the app itself is built with Next.js 16.5.1; the repo declares no
  `engines` field).
- `pnpm install` must run on the build machine because pnpm applies
  `patches/@ricky0123__vad-web@0.0.31.patch` registered in `pnpm-workspace.yaml`. Do not use npm with the stale
  `package-lock.json`.
- Build output route table: `/` is statically prerendered (`○`), `/_not-found` static. No dynamic routes.

## Build-time vs runtime network use

- **Build time:** `pnpm install` needs registry access. `next/font/google` downloads Geist and Geist Mono during
  `next build` and self-hosts them in `/_next/static/media/*.woff2` (unless the font cache is already populated). An
  air-gapped build has not been verified in this repository.
- **Runtime (observed in the headless Chromium test):** all requests are same-origin. The app served:
  - the page, `/_next/static/chunks/*.js`, CSS, self-hosted woff2 fonts, favicon;
  - `/models/vad/{vad.worklet.bundle.min.js,silero_vad_v5.onnx,ort-wasm-simd-threaded.mjs,ort-wasm-simd-threaded.wasm}`
    (about 17 MB total, the WASM binary is 14.16 MB);
  - the build-emitted worker script `/_next/static/media/ort.wasm.bundle.min.<hash>.mjs` (~77 KB).
  No CDN or third-party origin was requested. There is no service worker or offline app-shell; "offline" here
  means the inference model and WASM runtime are self-hosted, and the page must be loaded from its own server
  normally.

## Hosting requirements and notes

- **HTTPS is required** for microphone access (`getUserMedia` is only available in secure contexts; `localhost` is
  exempt). Terminate TLS at your host/proxy.
- **MIME types:** the server must serve `.wasm` as `application/wasm` (Next.js `next start` does; verified with
  `curl -I`: `200`, `Content-Type: application/wasm`, `Content-Length: 14848852`), `.mjs`/`.js` as JavaScript, and
  `.onnx` as binary/octet-stream. Streaming WASM instantiation falls back if MIME is wrong, but serve it correctly.
- **Range/caching:** static public files are served under `/models/vad/`. No content-hashed filenames are used for
  them, so configure cache headers at your proxy with care when updating assets. Next emits the worker script under
  `/_next/static/media/` with a content hash. No custom headers are configured in `next.config.ts`.
- **No COOP/COEP headers:** ONNX Runtime runs WASM with `numThreads = 1` when `crossOriginIsolated` is false. If you
  add `Cross-Origin-Opener-Policy: same-origin` and `Cross-Origin-Embedder-Policy: require-corp`, ONNX Runtime would
  use up to `min(4, ceil(cores/2))` threads; this is untested in this repo and not required for operation.
- **Recommended hardening headers (not yet configured):** a Content-Security-Policy with `script-src 'self'`,
  `worker-src 'self'`, `connect-src 'self'` (adjust if you add anything), plus `Permissions-Policy` if embedding
  in iframes. The app needs microphone permission for itself, so avoid `microphone=()` on your own origin.
- **No environment variables** are needed. `.env*` files are git-ignored and no `.env.example` exists.
- **Platform notes:** the repository contains no `vercel.json`, Dockerfile or CI workflow. Any Next.js-compatible
  Node host or container running `pnpm build && pnpm start` should work; that deployment path is **not verified**
  by automated tests here. A fully static export (`output: "export"`) is not configured and would need the worker
  asset emitted by Turbopack to be checked separately.

## Post-deploy verification

1. Open the site over HTTPS; page loads with Engine `Uninitialized`, no console errors, no external requests in the
   Network panel.
2. Click Initialize → `Ready`; confirm `/models/vad/*` requests succeed (200) and the worker starts
   (`ort-wasm-proxy-worker` in DevTools).
3. Click Start → allow microphone; speak; confirm segments appear with sample rate 16000 Hz and Play works.
4. Confirm `pnpm verify:browser` was run before release against the production build (`28 passed, 0 failed`
   expected).

## Rollback

Deployments are stateless; roll back by redeploying the previous build. No migrations or persisted data exist.
If you update `public/models/vad/*` and rebuild, redeploy the whole build (assets and the emitted worker script are
version-coupled through the sync script).
