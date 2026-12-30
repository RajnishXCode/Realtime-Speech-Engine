# ADR 0007: ASR model shortlist and primary candidate (proposed)

- Status: **Proposed** — research gate; in-browser measurements still required before acceptance (tasks #42/#43)
- Date: 2026-12-28
- Research report: [docs/research/asr-model-research.md](../research/asr-model-research.md)

## Context

Milestone 1 delivered VAD-only segmentation at 16 kHz. Milestone 3 needs a local speech-recognition model running
in the browser on those segments. The M1 research gate requires a shortlist with licensing/runtime evidence and a
model selected with measured evidence before committing to an inference architecture. Web analysis of current
candidates (Hugging Face model trees/model cards, Moonshine Voice docs and repository, npm registry, arXiv) is in
the research report; no in-browser latency/memory measurements exist yet.

## Provisional decision (to be confirmed after benchmark)

- Shortlist:
  1. **Moonshine Tiny (non-streaming) ONNX** — primary prototype candidate (~26.9 MiB int8, MIT, English, ready
     ONNX via transformers.js/onnxruntime-web).
  2. **Moonshine Streaming Tiny** via `@moonshine-ai/moonshine-wasm` — challenger (~43.3 MiB `.ort`, MIT, best
     published small-model accuracy, native streaming; uses Moonshine's own ORT WASM build rather than
     `onnxruntime-web` JS).
  3. **Whisper tiny.en ONNX** — fallback / multilingual path (~39 MiB int8, mature transformers.js pipeline,
     30 s padded input).
- Rejected for MVP: Parakeet 0.6B/110m (size), Cohere Transcribe 2.0 Nano (~320 MiB weights), wav2vec2 (360 MiB
  fp32), Vosk (non-ONNX runtime), Moonshine Micro (fixed vocabulary), non-English legacy Moonshine (non-commercial).
- Quantization starting point: int8/q8 for all ONNX candidates.

## Why this is only proposed

- Published WER figures use different datasets/harnesses (vendor docs vs HF model cards) and cannot be ranked
  directly.
- Browser latency, real-time factor, memory, and build impact in our Turbopack + single-threaded WASM setup are
  unmeasured.
- Two open product/architecture calls: English-only MVP or multilingual requirement; whether a non-`onnxruntime-web`
  WASM runtime (`@moonshine-ai/moonshine-wasm`) is acceptable to the project's technology constraint.
- Whisper weight license wording differs between OpenAI's repo (MIT) and Hugging Face card tag (Apache-2.0).

## Next steps

1. Build a benchmark harness with fixed 16 kHz clips and references; measure load time, RTF/latency, WER, peak
   memory and bundle impact in headless Chrome + one real browser under the no-COOP/COEP constraint.
2. Compare the three shortlisted candidates; confirm or replace the primary candidate.
3. Accept this ADR with measured results and update the research report; then plan the asset sync script
   (`public/models/asr/` + manifest) and task #55/#56.
