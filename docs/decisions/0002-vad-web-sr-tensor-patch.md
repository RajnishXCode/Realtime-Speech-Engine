# ADR 0002: pnpm patch making vad-web create a fresh `sr` tensor per inference

- Status: Accepted (commit `2737815`)
- Date: 2026-12-13
- Patch: `patches/@ricky0123__vad-web@0.0.31.patch` (registered in `pnpm-workspace.yaml`)

## Context

With proxy mode enabled (ADR 0001), the first inference succeeded and every following frame failed with:

```
DataCloneError: Failed to execute 'postMessage' on 'Worker':
  An ArrayBuffer is detached and could not be cloned.
```

In `@ricky0123/vad-web@0.0.31`, `dist/models/silero.js` builds the inputs `input` (fresh per frame), `state`
(replaced by the returned `stateN` tensor each run) and `sr`, which is created once when the model loads
(`const _sr = new ortInstance.Tensor("int64", [16000n])`) and passed unchanged on every `run()`.

ONNX Runtime Web 1.31.1 proxy mode calls
`proxyWorker.postMessage(message, extractTransferableBuffers(serializableInputs))`
(`lib/wasm/proxy-wrapper.ts`), and `extractTransferableBuffers` (`lib/wasm/wasm-core-impl.ts`) pushes every input
tensor's `data.buffer` as a transferable. `postMessage` with a transfer list detaches the sender's buffer. The
worker returns `stateN` (so a new `state` arrives each time) but never returns `sr`, so the reused `sr` buffer stays
detached after the first run. `sr` has a `BigInt64Array` data view, satisfying the `'buffer' in data` check.
In main-thread WASM mode buffers are copied into the WASM heap and not detached, which is why the package works
without the patch by default.

## Decision

Ship a pnpm patch that changes one line in `dist/models/silero.js`:

```diff
-                sr: this._sr,
+                // A fresh tensor per run: in ONNX Runtime's proxy (worker) mode,
+                // input buffers are transferred to the worker and cannot be reused.
+                sr: new this.ortInstance.Tensor("int64", [16000n]),
```

The original `this._sr` creation and `dispose()` remain (harmless, the initial tensor is detached but never read).

## Scope and caveats

- Only `dist/models/silero.js` (models `v5` and `v6`, which share the `Silero` class) is patched. The engine fixes
  `model: "v5"` in `src/engine/vad/silero-vad.ts`.
- `dist/models/legacy.js` has the same reuse problem **plus** passes the audio frame buffer directly as the input
  tensor (which proxy mode would also detach, corrupting the buffered segment). It is intentionally not patched
  because the legacy model is unused and untested here; switching the model to `legacy` would require patching it
  too (copy the frame and create a fresh `sr`).
- The published package contains only compiled `dist/` output (no source), so the patch must modify the compiled
  file.

## Alternatives considered

- **Disable proxy mode**: removes the failure but puts inference back on the main thread (rejected).
- **Clone from a pristine tensor on every call**: equivalent to a fresh tensor, more code.
- **Patch `onnxruntime-web` to not transfer the buffer for reused tensors**: not possible; detachment is inherent
  to transferable `postMessage` and the proxy protocol optimizes for zero-copy.
- **Wait for an upstream fix**: preferred long-term; drop the patch when `vad-web` no longer reuses `sr`.

## Consequences

- Every inference allocates one 8-byte `int64` tensor. Negligible cost; the browser suite confirms sustained
  inference and speech segment detection.
- Upgrading `@ricky0123/vad-web` requires re-applying or regenerating the patch (`pnpm patch …` /
  `pnpm patch-commit`); pnpm reports failed patch application on install.
- An equivalent fix belongs upstream in the vad repository's TypeScript source.
