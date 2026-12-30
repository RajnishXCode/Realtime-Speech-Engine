# Browser ASR Model Research — M1 Research Gate

- **Date:** 2026-12-28
- **Status:** Survey and shortlist complete; in-browser measurements still pending (task #42, decision #43).
- **Scope:** Speech-recognition (ASR) models to transcribe the 16 kHz speech segments our Silero VAD engine produces
  in Milestone 2+, evaluated for fully local browser execution with ONNX Runtime Web.
- **Related tasks:** #38 (model survey), #39 (comparison), #40 (ONNX compatibility), #42 (memory/CPU measurements),
  #43 (model selection), ADR [0007](../decisions/0007-asr-model-candidate-shortlist.md) (proposed).
- **Sources** are listed at the end; all data below was retrieved on 2026-12-28 from Hugging Face APIs/model cards,
  the Moonshine project docs/repository, the npm registry, and arXiv. Numbers come from third-party docs and are
  **not yet verified in our own browser harness** unless stated.

## 1. Constraints and requirements

Derived from the current codebase and Milestone 1 architecture:

| Constraint | Implication |
| --- | --- |
| Input is already segmented speech at **16 kHz mono Float32** (512-sample frames from Silero VAD) | No need for a model's built-in VAD/streaming microphone; per-segment batch transcription is the simplest first integration; streaming is a later option for incremental text |
| Browser-only, self-hosted assets, offline runtime (same policy as VAD assets) | Model + tokenizer + WASM must be copied into `public/` with a manifest; no CDN fetch at runtime |
| Next.js 16.5 / Turbopack production build; existing ONNX Runtime Web 1.31.1 (WASM-only, **single-threaded**, no COOP/COEP configured) | Prefer models with ready ONNX weights and no dependency on multi-threaded WASM; check bundling impact of any new runtime package |
| Permissive license for open-source distribution | MIT / Apache-2.0 / CC-BY-4.0 acceptable; avoid non-commercial licenses (e.g. legacy non-English Moonshine Community models) |
| Responsive UI | Inference must not block the main thread; current worker pattern (ORT proxy worker) or a dedicated worker can host the ASR session |
| Memory budget unknown (mobile/desktop untested) | Favor models whose quantized weights total well under ~100 MB |
| Language coverage | English-first is assumed for the MVP (all existing docs/UI/tests are English); multilingual is a nice-to-have |

## 2. Candidates surveyed

### 2.1 Moonshine (non-streaming, v1 — "legacy" in Moonshine Voice)

- Architecture: encoder-decoder transformer using RoPE instead of absolute positions; trained on variable-length
  speech **without zero-padding**, so encoder work scales with actual utterance length (short VAD segments are cheap).
  [arXiv:2410.15608](https://arxiv.org/abs/2410.15608) reports a 5× compute reduction vs Whisper tiny-en for a 10 s
  clip with no WER increase on its benchmarks.
- Sizes: Tiny ~26M params, Base ~58M params (English). MIT license for English models.
- ONNX availability: ready-to-run ONNX in
  [`onnx-community/moonshine-tiny-ONNX`](https://huggingface.co/onnx-community/moonshine-tiny-ONNX) and
  [`onnx-community/moonshine-base-ONNX`](https://huggingface.co/onnx-community/moonshine-base-ONNX) (`library_name:
  transformers.js`, with q8/uint8/int8, q4, q4f16, fp16, fp32 encoder/decoder-merged variants).
- Quantized footprint (encoder + merged decoder, int8/q8): **Tiny ≈ 26.9 MiB**, **Base ≈ 60.1 MiB** (fp32: ≈ 104 MiB /
  ≈ 236 MiB).
- Accuracy (official Moonshine docs, Open ASR leaderboard average of 8 datasets): Tiny **12.66%**, Base **10.07%**.
  (LibriSpeech-clean numbers are only published for the newer streaming models.)
- Language: English only in the MIT set.
- Caveat: Moonshine Voice docs now list these non-streaming English models as retained for callers that request
  them; streaming English is the default in their current library.

### 2.2 Moonshine Streaming (Moonshine v2, 2026)

- Architecture: streaming "ergodic" encoder (sliding-window attention, no positional embeddings) + adapter +
  autoregressive decoder; designed for bounded time-to-first-token. [arXiv:2602.12241](https://arxiv.org/abs/2602.12241).
- Sizes/params: Tiny **34M**, Small **123M**, Medium **245M** (English; also streaming Tiny/Small for Spanish,
  German, Japanese, Mandarin, Vietnamese, Tagalog, Arabic). All streaming models MIT.
- Distribution: official model format is quantized `.ort` (ONNX Runtime flatbuffer) loaded by
  [`@moonshine-ai/moonshine-wasm`](https://www.npmjs.com/package/@moonshine-ai/moonshine-wasm) `0.1.6` (MIT,
  ~13.1 MiB unpacked WASM package; exposes `Transcriber` for float32 PCM buffers and `MicTranscriber`, downloads
  assets to Cache Storage or can be self-hosted via `baseUrl`/`modelsFrom`). This library embeds ONNX Runtime in
  its own C++/WASM build; it is **not** the `onnxruntime-web` JS package we already use.
- Quantized `.ort` component sizes (HEAD checks against `download.moonshine.ai`, dir `quantized_26_11_02`):
  **English Tiny ≈ 43.3 MiB**, **Small ≈ 135.9 MiB**, **Medium ≈ 256.8 MiB** (dominated by `decoder_kv.ort` and
  `encoder.ort`; includes frontend, adapter, cross-KV, tokenizer).
- Accuracy (official docs; shipped 8-bit per-channel-quantized models): LibriSpeech `test-clean` WER — Tiny
  **4.83%**, Small **2.61%**, Medium **2.17%**; Open ASR leaderboard averages — **12.00% / 7.84% / 6.65%**.
  Quantization costs only +0.31% WER vs float on Tiny (as of 2026-07-30 per-channel scales).
- ONNX/transformers.js path: transformers.js has a third-party ONNX export only for streaming Small
  (`Workmind/moonshine-streaming-small-ONNX`, ≈ 158 MiB q8) — much larger than the official `.ort` build; official
  streaming models are supported in HF Transformers 5.x, not in a dedicated `onnxruntime-web` pipeline.

### 2.3 Whisper (OpenAI; ONNX via `onnx-community`)

- Architecture: encoder-decoder transformer; audio is padded/trimmed to a **fixed 30 s** log-mel window, then
  autoregressive decoding with KV cache. Mature ecosystem and many tools.
- Sizes: Tiny **39M**, Base **74M**, Small **244M** params. English-only (`.en`) and multilingual variants of
  Tiny/Base/Small.
- License: GitHub repository states code and model weights are **MIT**; the Hugging Face model cards tag
  `apache-2.0`. This discrepancy must be resolved before shipping — both are permissive, but record the correct
  one.
- ONNX availability: ready ONNX in `onnx-community/whisper-{tiny,base,small}[.en]` with `library_name: transformers.js`;
  quantized q8/int8, fp16, q4 and fp32 variants (separate encoder/decoder files or merged decoder).
- Quantized footprint (encoder + merged decoder, int8/q8): **tiny.en ≈ 39.0 MiB**, **base.en ≈ 73.3 MiB**,
  **small.en ≈ 237.5 MiB** (fp32 ≈ 145 / 278 / 923 MiB). Note q4 is not smaller overall for the merged decoder
  (decoder q4 ≈ 83 MiB vs q8 ≈ 29 MiB for tiny.en); q8 is the sensible starting dtype.
- Accuracy (HF cards, transformers pipeline evaluation — different harness from the Moonshine numbers above, so not
  directly comparable): `whisper-tiny.en` LibriSpeech-clean **8.44%**, other 14.86%; multilingual `whisper-tiny`
  clean 7.5%, other 17.1%; `whisper-base` clean 5.0%, other 12.8%. The `whisper-base.en` card shows 12.8% for clean,
  which looks anomalous and should be re-measured before relying on it.
- Integration notes: 30 s padding means every segment pays the full encoder cost unless we batch/pack; decoder loop
  and tokenizer are handled by transformers.js.

### 2.4 Other candidates considered and not shortlisted

| Model | Evidence | Why not shortlisted |
| --- | --- | --- |
| NVIDIA Parakeet TDT 0.6B (v2/v3, `istupakov/parakeet-*-onnx`, `onnx-asr` library) | 0.6B params, CC-BY-4.0, 25 European languages, ONNX exports exist but target desktop `onnx-asr`/`onnxruntime` | Far too large for an in-browser MVP (~0.6B weights), TDT decoder complexity, browser support unverified; a 110m variant export exists but is not browser-validated |
| Cohere Transcribe 2.0 Nano ONNX (`whisperian/cohere-transcribe-2.0-nano-onnx`, Dec 2026) | Apache-2.0, 14 languages, `library_name: onnxruntime`, external-data ONNX files | ≈ 320 MiB total weights (encoder data 196 MiB, decoder 68 MiB, alignment 51 MiB, cache init 4 MiB); desktop `onnxruntime` repo layout, not browser-verified |
| Vosk / vosk-browser | Apache-2.0, `vosk-browser@0.0.8` (~5.5 MiB WASM), small English model zip ≈ 39.3 MiB | Kaldi-based WASM runtime, **not ONNX Runtime Web** (does not fit our stack); older accuracy; fallback only if ONNX options fail |
| wav2vec2-base-960h | Apache-2.0, English CTC | 360 MiB fp32 checkpoint (no quantized ONNX evaluated); larger than shortlist, extra CTC greedy-decoding pipeline |
| Moonshine Micro (SpellingCNN/TFLM) | MIT, ~1.3 MiB STT on RP2350 microcontroller | Fixed-vocabulary command/spelling recognizer for microcontrollers, not open-vocabulary transcription |

## 3. Comparison of shortlisted candidates

Sizes are installed weights for the recommended quantization (int8/q8). Accuracy numbers are vendor-published and
use different test sets/harnesses — treat them as directional until our own benchmark runs.

| Model | Params | License | Runtime path | Quantized size | Published accuracy | Languages | Streaming |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Moonshine Tiny (non-streaming) | 26M | MIT | ONNX via transformers.js / onnxruntime-web | ~26.9 MiB | OpenASR avg 12.66% | English | No |
| Moonshine Base (non-streaming) | 58M | MIT | ONNX via transformers.js / onnxruntime-web | ~60.1 MiB | OpenASR avg 10.07% | English | No |
| Moonshine Streaming Tiny | 34M | MIT | `@moonshine-ai/moonshine-wasm` (.ort) | ~43.3 MiB | LibriSpeech clean 4.83% / OpenASR avg 12.00% | English + 7 more (streaming) | Yes |
| Moonshine Streaming Small | 123M | MIT | `@moonshine-ai/moonshine-wasm` (.ort) | ~135.9 MiB | LibriSpeech clean 2.61% / OpenASR avg 7.84% | English + 7 more (streaming) | Yes |
| Whisper tiny.en | 39M | MIT (repo) / Apache-2.0 (HF card) | ONNX via transformers.js / onnxruntime-web | ~39.0 MiB | HF card LibriSpeech clean 8.44% | English (.en) or multilingual `tiny` | No (30 s chunks) |
| Whisper base.en | 74M | same as above | ONNX via transformers.js / onnxruntime-web | ~73.3 MiB | HF card values inconsistent; re-measure | English (.en) or multilingual `base` | No (30 s chunks) |
| Whisper small.en | 244M | same as above | ONNX via transformers.js / onnxruntime-web | ~237.5 MiB | not selected for MVP | English / multilingual | No |

**Latency / memory:** no in-browser measurements exist yet (task #42). Published hardware details for the WER
figures are not applicable to our target devices. Qualitative expectation from architectures: Moonshine processes
only the real utterance length while Whisper always pays a 30 s encoder pass; Moonshine Streaming is explicitly
optimized for low TTFT. All shortlisted models fit as int8 weights in WASM memory (~27–73 MiB) on desktop; mobile
Safari/Chrome limits remain unmeasured.

## 4. ONNX Runtime Web compatibility notes

| Candidate | ONNX status | Evidence / notes |
| --- | --- | --- |
| Moonshine Tiny/Base (non-streaming) | **Convert-and-run (ONNX artifacts ready)** | HF `transformers.js` models with encoder/merged-decoder ONNX, multiple dtype variants; model card shows `pipeline("automatic-speech-recognition", "onnx-community/moonshine-tiny-ONNX")` |
| Whisper tiny/base/small | **Convert-and-run (ONNX artifacts ready)** | HF `transformers.js` models with encoder/merged-decoder/with-past ONNX and quantized variants |
| Moonshine Streaming Tiny/Small/Medium | **Runs via official Moonshine WASM runtime (`.ort`)**; no first-class `onnxruntime-web` pipeline from the vendor | Official `@moonshine-ai/moonshine-wasm` bundles ONNX Runtime C++ → WASM; third-party ONNX only for Small and much larger; HF Transformers 5.x support exists for Python |
| Parakeet, Cohere | Importable as ONNX on desktop (`onnxruntime`/`onnx-asr`), **browser unverified** | Large external-data graphs, Python-oriented decoders |
| wav2vec2 | Not evaluated for ONNX Web in this pass | Only fp32 checkpoint verified (360 MiB) |
| Vosk | **Not ONNX** (Kaldi WASM) | Out of stack |

Integration risks specific to our repo (to validate in the prototype):

1. **transformers.js dependency surface**: `@huggingface/transformers@4.3.2` (Apache-2.0, ~9.5 MiB unpacked)
   depends on `onnxruntime-web@1.31.0-dev.20260914-8d85527a0`, `onnxruntime-node`, `sharp`, `@huggingface/tokenizers`
   and `@huggingface/jinja`. That introduces a second ORT version beside our `onnxruntime-web@1.31.1` (already
   patched/aliased for the proxy worker) and likely needs Next/Turbopack aliases or worker isolation. If we use
   raw `onnxruntime-web` with our own preprocessing/tokenizer/decoder instead, we avoid the extra package but
   implement a non-trivial pipeline (Whisper log-mel + KV-cache loop, or Moonshine frontend/tokenizer).
2. **WASM threading**: our deployment has no COOP/COEP headers, so ORT runs single-threaded (`numThreads = 1`).
   All candidates must be benchmarked under that constraint; WebGPU is available in ORT Web but not configured in
   this app and not supported on all browsers.
3. **Asset hosting policy**: chosen model files, tokenizer and config must be copied into `public/` by a script with
   sha256 manifest (same pattern as `scripts/sync-vad-assets.mjs`), and any default Hugging Face/CDN fetching must be
   disabled (`env.allowRemoteModels = false`, local paths).
4. **Quantization trade-offs**: q8 offered for all ONNX shortlist entries; q4 is smaller for encoders but the
   merged decoder q4 files in the onnx-community Whisper export are larger than q8, so measure before choosing.
5. **Input contract**: all shortlisted models accept 16 kHz mono float32 PCM, which is exactly what the VAD engine
   emits; Whisper requires resampling to 16 kHz (already done) and padding to 30 s (handled by the pipeline).

## 5. Recommendation (proposed, pending measurement gate)

1. **Primary candidate for the first browser prototype: Moonshine Tiny (non-streaming) ONNX**
   (`onnx-community/moonshine-tiny-ONNX`, q8 ≈ 27 MiB) on ONNX Runtime Web (via transformers.js or direct ORT).
   Smallest ONNX footprint, MIT, English, architecture tuned for short utterances, ready Hugging Face ONNX weights.
2. **Challenger to benchmark head-to-head: Moonshine Streaming Tiny** via `@moonshine-ai/moonshine-wasm`
   (~43 MiB `.ort`, MIT, better published quantized accuracy and native streaming for the later incremental-text
   milestone). Trade-off: own WASM runtime instead of `onnxruntime-web`, additional 13 MiB library, separate asset
   pipeline. If its browser measurements and bundle cost are acceptable, it is the likely long-term pick for
   streaming UX; note the stack change would require updating our architecture decision on ONNX Runtime Web.
3. **Fallback / multilingual option: Whisper tiny.en (or multilingual `tiny`) ONNX** (≈ 39 MiB q8, Apache-2.0/MIT)
   — mature tooling and language coverage if Moonshine accuracy or runtime integration disappoints. Base.en only if
   tiny fails accuracy targets.
4. **Rejected for MVP:** Parakeet, Cohere nano, wav2vec2, Vosk, Moonshine Micro, and non-English legacy Moonshine
   models (non-commercial license).

### Measurement plan to close tasks #42/#43

Build a throwaway benchmark page/script (not part of the product UI) and run under our headless-Chrome CDP setup
plus one real browser:

- Inputs: a fixed set of 16 kHz WAV clips (LibriSpeech samples with references + our synthetic speech + pauses).
- Metrics per candidate: artifact download size, cold/warm load time, per-segment latency and real-time factor
  (RTF), time-to-first-token/tokens, WER on the fixed clip set, peak WASM/heap memory (CDP `Performance.getMetrics`
  / process memory), bundle/build impact in `pnpm build`, and behavior with single-threaded WASM.
- Pass/fail target (to be agreed): e.g. RTF < 1 for 5–10 s segments on the dev machine and mobile-class throttling,
  peak memory acceptable, WER competitive, fully offline with self-hosted assets.
- Then accept ADR 0007 with the measured winner and record the numbers here.

## 6. Open questions

- Is the intended product English-only for the MVP, or must multilingual ship early? (Determines whether Whisper
  multilingual/streaming multi-language models stay on the shortlist.)
- Is a custom WASM package like `@moonshine-ai/moonshine-wasm` acceptable, or must inference stay on the
  `onnxruntime-web` package we already vendor/patch? (This decides Moonshine Streaming vs ONNX-only shortlist.)
- Acceptable download budget for first visit (VAD assets are already ~17 MB; adding ~27–73 MiB ASR weights is a
  product decision — consider on-demand download with Cache Storage/IndexedDB and progress UI per task #55).
- Resolve Whisper weight license wording (MIT vs Apache-2.0 card tag) before shipping.

## Sources (retrieved 2026-12-28)

- Hugging Face API model trees: `onnx-community/moonshine-tiny-ONNX`, `onnx-community/moonshine-base-ONNX`,
  `onnx-community/whisper-tiny.en`, `onnx-community/whisper-base.en`, `onnx-community/whisper-small.en`,
  `onnx-community/whisper-tiny`, `onnx-community/whisper-base`,
  `Workmind/moonshine-streaming-small-ONNX`, `whisperian/cohere-transcribe-2.0-nano-onnx`,
  `facebook/wav2vec2-base-960h` (file sizes and dtypes).
- Moonshine Voice docs: [Available Models](https://moonshine-voice.readthedocs.io/en/latest/models/available-models/),
  [Accuracy (WER)](https://moonshine-voice.readthedocs.io/en/latest/models/accuracy/),
  [Quantization](https://moonshine-voice.readthedocs.io/en/latest/models/quantization/),
  [Downloading Models](https://moonshine-voice.readthedocs.io/en/latest/using/downloading-models/),
  [Quickstart](https://moonshine-voice.readthedocs.io/en/latest/quickstart/).
- Moonshine repository: `README.md`, `micro/README.md`, `core/moonshine-model-catalog.cpp`,
  `language-bindings/wasm/README.md`, CDN HEAD checks on `download.moonshine.ai/model/*/quantized_26_11_02/`.
- npm registry: `@huggingface/transformers@4.3.2`, `@moonshine-ai/moonshine-wasm@0.1.6`, `vosk-browser@0.0.8`.
- arXiv abstracts: 2410.15608 (Moonshine), 2602.12241 (Moonshine v2 streaming).
- Hugging Face model cards: `openai/whisper-tiny.en`, `openai/whisper-tiny`, `openai/whisper-base`,
  `UsefulSensors/moonshine-tiny`, `UsefulSensors/moonshine-base`, `moonshine-ai/moonshine-streaming-tiny`;
  `openai/whisper` GitHub `README.md` / `model-card.md`.
- Vosk model HEAD check: `alphacephei.com/vosk/models/vosk-model-small-en-us-0.15.zip`.
