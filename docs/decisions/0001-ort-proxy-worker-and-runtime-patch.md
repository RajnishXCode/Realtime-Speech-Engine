# ADR 0001: Worker inference via ONNX Runtime Web proxy mode with a patched runtime module

- Status: Accepted (commit `2737815`)
- Date: 2026-12-13

## Context

Milestone 1 requires Silero VAD inference to run in a Web Worker so the main UI thread is not blocked.
`@ricky0123/vad-web@0.0.31` has no inference worker: it only ships an AudioWorklet (`vad.worklet.bundle.min.js`)
for capture/resampling, and calls `InferenceSession.run()` on the calling thread. Its dependency
`onnxruntime-web@1.31.1` provides a proxy mode (`ort.env.wasm.proxy = true`) that runs all session work in a
dedicated worker named `ort-wasm-proxy-worker`. `vad-web` exposes an `ortConfig` hook, so proxy mode can be
enabled without touching package internals.

Two Turbopack-specific obstacles appeared when proxy mode was enabled in the Next.js app:

1. ONNX Runtime starts its proxy worker with `new Worker(scriptSrc)` where `scriptSrc` is derived from
   `import.meta.url`. In a Turbopack build that is an application chunk
   (`/_next/static/chunks/*.js`) that only registers modules via `TURBOPACK.push(...)`; the Turbopack runtime
   executes them on the page, not in a worker. The worker never installed its message handler, so
   `InferenceSession.create()` hung forever (observed: page stuck in `Initializing`).
2. Turbopack compiles the runtime entry to classic-script semantics: it rewrote the proxy worker's
   `type: "module"` to `"classic"` and replaced `import.meta.url` with an internal variable, so even a
   standalone copy would have been started with the wrong worker type.
3. Turbopack's `rules` (loaders) were not applied to files under `node_modules` (verified: a loader matched
   neither `*.mjs` nor a specific `**/onnxruntime-web/...` glob), so the dependency file could not be patched in
   place at build time. `resolveAlias` does apply to dependency imports.

## Decision

- Enable proxy mode in `silero-vad.ts` via `ortConfig`: `ort.env.wasm.proxy = true`, `ort.logLevel = "error"`.
- Generate a project-local copy of `onnxruntime-web/dist/ort.wasm.bundle.min.mjs` at
  `src/engine/vad/runtime/ort.wasm.bundle.min.mjs` with `scripts/ort-proxy-worker-patch.mjs`, and alias
  `onnxruntime-web/wasm` to it in `next.config.ts` (`turbopack.resolveAlias`).
- The patch performs three asserted substitutions:
  1. script URL → `new URL("ort.wasm.bundle.min.mjs", import.meta.url).href` (the bundler-friendly pattern ONNX
     Runtime's own source comments describe). Turbopack emits the runtime file as a standalone static asset
     (`/_next/static/media/ort.wasm.bundle.min.<hash>.mjs`).
  2. worker type → a constant `"module"` hidden from Turbopack's rewrite, because the emitted file is an ES module.
  3. two dead-code references to `new URL("ort-wasm-simd-threaded.wasm", import.meta.url)` and one
     `new URL(".", l).href` → plain string/path expressions. They only run when `wasmPaths` is unset, which
     `vad-web` always sets; otherwise Turbopack tries to resolve the 14 MB `.wasm` next to the generated module
     (build error / warnings).
- `scripts/sync-vad-assets.mjs` regenerates the module from the installed package; the patch throws if the
  expected patterns are not found exactly as counted, so an upgrade that changes upstream code fails at sync time.

## Alternatives considered

- **Run inference on the main thread** (`proxy = false`): rejected; violates the worker requirement.
- **Write a custom inference worker** using vad-web internals (`FrameProcessor`, model class): rejected; the task
  explicitly forbids duplicating the package's internals and implementing a custom inference path.
- **Load `vad-web`'s UMD bundle and ONNX Runtime via `<script>` tags from `public/`**: possible (lib's documented
  CDN quick start, self-hosted) but loses typed ESM imports and bypasses npm module resolution; kept as a fallback
  only, not implemented.
- **Switch bundler to webpack**: out of scope and would not remove the chunk-registration issue without further
  work.

## Consequences

- Worker inference works under Turbopack and is verified by the browser suite (worker named
  `ort-wasm-proxy-worker` exists; it fetches the WASM files itself).
- The patched runtime file (77 KB minified, ESLint-ignored) is committed and must be regenerated when
  `onnxruntime-web` changes. `manifest.json` does not cover it; the sync script's assertions are the guard.
- This is a workaround that should be removed if ONNX Runtime ships bundler-friendly proxy worker entry or if the
  app moves off Turbopack to a bundler where the unpatched module works.
