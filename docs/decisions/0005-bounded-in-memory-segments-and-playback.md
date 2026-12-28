# ADR 0005: Bounded in-memory speech segments and copy-based playback

- Status: Accepted (commit `2737815`)
- Date: 2026-12-13

## Context

The engine exposes completed speech segments (16 kHz mono `Float32Array` PCM) for later milestones and for the
dashboard's history and playback. Keeping every segment would grow memory without bound (64 KB per second of
audio). Stored audio must remain accessible to playback without coupling the engine to React or mutating segment
data.

## Decision

- `SegmentManager` (`src/engine/pipeline/segment-manager.ts`) stores segments in an array bounded by
  `maxSegments` (default 50). On overflow, the oldest segments are removed (`splice`). `clear()` empties the array,
  `setMaxSegments()` allows changing the bound at runtime. `totalCount` (monotonic id counter) is separate from
  held segments so the dashboard shows total detected segments even after eviction.
- Each segment gets a per-engine incrementing `id`; `audio` is the `Float32Array` supplied by vad-web (not
  cloned); metadata: `sampleRate` (`TARGET_SAMPLE_RATE = 16000`), `sampleCount`, `durationMs`
  (`samples / 16000 * 1000`), `startedAt`/`endedAt` wall-clock epoch milliseconds.
- Validation: segment length must be non-empty and a multiple of `VAD_FRAME_SAMPLES` (512); otherwise
  `SpeechEngineError("invalid-audio")` is reported and the segment is not stored.
- The engine snapshot contains only metadata summaries (`SpeechSegmentSummary = Omit<SpeechSegment, "audio">`), so
  React state never retains PCM; full audio is read only through `engine.getSegments()` / `onSpeechEnd`.
- Playback (`useSegmentPlayback`) looks up the segment by id, copies `segment.audio` into an `AudioBuffer` at the
  segment's own sample rate, and plays it through one shared `AudioContext` (created lazily inside the click
  handler, resumed if suspended, closed on unmount). Only one segment plays at a time; `play` stops the previous
  source. Clicking Clear or Dispose in the dashboard stops playback first.

## Consequences

- Memory is bounded by segment **count**, not bytes. A single long speech segment is kept entirely; there is no
  maximum duration or byte ceiling.
- Playback continues if the segment is later evicted or cleared mid-play because the `AudioBuffer` holds a copy;
  the `onended` handler resets `playingId`.
- Audio is in-memory only: no persistence across reloads, no download/export.
