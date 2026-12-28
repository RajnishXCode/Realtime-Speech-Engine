# Testing and Verification

There is no unit-test framework in this repository. Verification consists of static checks, a production build, and
an end-to-end browser suite that drives headless Chrome over the Chrome DevTools Protocol (CDP) with no extra npm
dependencies. Do not claim something is verified unless the relevant check actually ran.

## 1. Static checks and build

```bash
pnpm exec tsc --noEmit -p tsconfig.json   # strict type check
pnpm lint                                 # ESLint (eslint-config-next + typescript)
pnpm build                                # production build; must finish without warnings
```

`pnpm lint` ignores generated/third-party trees (`public/models/**`, `src/engine/vad/runtime/**`, `.next/**`, etc. —
see `eslint.config.mjs`). `pnpm build` must compile without the earlier Turbopack warnings (the runtime patch in
`scripts/ort-proxy-worker-patch.mjs` removes the `new URL(".", …)` / `.wasm` resolution warnings).

## 2. Browser verification (`pnpm verify:browser`)

`scripts/verify-browser.mjs` runs the debug dashboard in headless Chrome against a **production build** and asserts
the behavior below. It expects a server already running on port 3100.

### Prerequisites

- Node.js 22 or newer (uses global `WebSocket` and `fetch`).
- Google Chrome or Chromium. Default path is macOS Chrome
  (`/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`); set `CHROME_PATH` elsewhere.
- Test audio: by default macOS `say` + `afconvert` synthesize a speech WAV; on other systems or for custom speech
  set `TEST_AUDIO` to a WAV file path (speech with pauses longer than the VAD redemption window, i.e. > 1.4 s by
  default, so multiple segments are produced per loop).
- Ports: the app server port (3100 by default, via `BASE_URL`) and Chrome debugging port (`CHROME_DEBUG_PORT`,
  default 9333) must be free.

### Run

```bash
pnpm build
pnpm start -p 3100          # terminal 1
pnpm verify:browser         # terminal 2
```

Environment variables: `BASE_URL` (default `http://127.0.0.1:3100`), `CHROME_PATH`, `TEST_AUDIO`,
`CHROME_DEBUG_PORT` (default `9333`). The script prints one `PASS`/`FAIL` line per check, diagnostics on failure,
and exits non-zero if anything fails. Expected: `28 passed, 0 failed`.

### What it launches

Two headless Chrome instances with temporary profiles:

1. Happy path + scenarios, with a **fake microphone**:
   `--headless=new`, `--no-sandbox`, `--autoplay-policy=no-user-gesture-required`,
   `--use-fake-device-for-media-stream`, `--use-fake-ui-for-media-stream`,
   `--use-file-for-fake-audio-capture=<wav>`.
   `--no-sandbox` is needed on macOS because Chrome's sandboxed audio service cannot read the WAV file (otherwise the
   fake mic delivers silence). It applies only to the throwaway test browser, never the app.
2. Permission-denied scenario: same minus `--use-fake-ui-for-media-stream`; headless Chrome then denies the
   microphone prompt (`NotAllowedError`).

CDP `Target.setAutoAttach` attaches to the page's dedicated worker and AudioWorklet so the script can check the
worker name and see network requests issued by the worker session. `Page.addScriptToEvaluateOnNewDocument` wraps
`navigator.mediaDevices.getUserMedia` to count calls and inspect track `readyState` (`window.__micProbe`).

### Checks performed (28)

Speech detection over the fake microphone:

1. initial state (`Uninitialized` / `Idle`)
2. `initialize()` reaches Ready without requesting the microphone
3. ONNX Runtime proxy worker is running (`self.name === "ort-wasm-proxy-worker"`)
4. ONNX WASM runtime is loaded from local assets (`/models/vad/ort-wasm-simd-threaded.{mjs,wasm}` requested)
5. ONNX WASM runtime is fetched by the proxy worker (requests originate from the worker session)
6. VAD AudioWorklet is running (worklet target exists after Start)
7. `start()` captures the microphone (`Active`, one live track, mic sample rate displayed e.g. 48000 Hz)
8. at most one microphone stream is open (`getUserMedia` calls = 1)
9. `start()` while already listening does not open another stream
10. speech-start is detected (VAD status `Speaking`)
11. segment metadata is consistent (16000 Hz, sample count multiple of 512, duration ≈ samples / 16)
12. latest segment duration is shown
13. `onSpeechStart` callback fired (recorded via mutation observer on `#last-callback`)
14. `onSpeechEnd` callback fired with 16 kHz audio

Segment playback:

15. Play starts playback of the segment (button label Play → Stop)
16. playback lasts about as long as the segment (within 90%–duration+3 s)
17. Stop ends playback early

Stop behavior:

18. `stop()` releases the microphone (0 live tracks, status `Released`)
19. no segments are produced after `stop()`

Rapid Start/Stop (clicks 120 ms apart, six operations, then waits for a stable idle state):

20. rapid Start/Stop ends idle with no live microphone stream
21. `start()` works again after the rapid sequence

Dispose and re-initialize:

22. `dispose()` returns the engine to `Uninitialized` and clears segments
23. `initialize()` works again after `dispose()`
24. `start()` / `stop()` work after re-initialize

Network and console:

25. every request goes to the app's own origin (over all CDP sessions; fails on any CDN/external request)
26. no console errors or uncaught exceptions (favicon noise excluded)

Microphone permission denied:

27. a denied prompt is reported as a permission error (`Permission denied`, `permission-denied: …`)
28. a denied prompt leaves the engine idle and reusable (`Idle`, `Ready`, 0 live tracks)

### Harness techniques and why

- **Real mouse clicks:** `Input.dispatchMouseEvent` after scrolling the target into view with `scrollIntoView`
  (the segment table is below the 800×600 default viewport). Clicks before React hydration are ignored, so
  `clickUntil()` retries until the UI reacts.
- **Quiet-state check:** `waitForQuiet()` requires four consecutive samples of `activity === "idle"` and Stop
  disabled; a single idle sample can be a gap between queued engine operations.
- **Recording callbacks:** a `MutationObserver` on `#last-callback` collects every callback text so both
  `speech-start` and later `speech-end` can be asserted even if they occur between polls.
- **Fixed element IDs:** the script depends on `btn-initialize`, `btn-start`, `btn-stop`, `btn-dispose`,
  `btn-clear-segments`, `btn-play-<id>`, `status-init`, `status-mic`, `status-activity`,
  `microphone-sample-rate`, `segment-count`, `latest-segment-duration`, `error-message`, `last-callback`,
  `segment-list`. Keep them stable or update the script.

### Adding or changing checks

Add assertions in `scripts/verify-browser.mjs` using `check(name, ok, detail)`. Assert on behavior, not internal
implementation details, where possible. Never loosen an existing check to hide a regression. A change to dashboard
markup that touches the IDs above requires a matching script update.

## 3. Not covered by automated tests

These are implemented or expected but have **no automated verification** in this repo today:

- Firefox and Safari, and mobile browsers. Only desktop Chromium (headless) has been run.
- Real microphone hardware and real acoustic speech (tests use a synthetic speech WAV via Chrome's fake device).
- `maxSegments` eviction, `setMaxSegments()`, the Clear button, and playback stop-on-Clear/Dispose interactions.
- Microphone device removal / permission revocation mid-session (`handleMicrophoneEnded`).
- Missing or 404 assets (the `verifyVadAssets()` failure path) and configuration validation errors.
- `initialize()` failure and retry, `legacy`/`v6` models, ScriptProcessor fallback path.
- `next dev` flow under CDP: previously `next dev` did not hydrate in a headless/sandboxed environment (HMR
  websocket failed); verification therefore targets the production build.
- Main-thread responsiveness / frame-drop measurements, long-session memory behavior.
- Offline (airplane-mode) replay of the app after build.
- Any unit-level tests of `SegmentManager`, `speech-engine` queue or error mapping (no test runner installed).

If you add a test for any of these, update this section and `ARCHITECTURE.md` (§15).

## 4. Manual verification checklist

Useful when changing assets, lifecycle or UI, or when automated checks cannot run:

1. `pnpm dev`, open http://localhost:3000. Confirm initial statuses: Engine `Uninitialized`, Microphone `Released`,
   VAD `Idle`, segments 0, Error `None`. No permission prompt on page load.
2. Click **Initialize** (without Start): Engine `Ready`, microphone not requested.
3. Click **Start**: browser prompts for mic permission (first time); status `Listening`, microphone `Active`, native
   mic rate shown, segment sample rate `16000 Hz`. Speak: VAD switches to `Speaking` and back; after you stop and
   wait ~1.4 s a row appears with id, start time, duration, sample count (multiple of 512), 16000.
4. Click **Play** on a row: hear the segment; button switches to Stop; playback ends by itself and returns to Play.
   Click Play then Stop: audio stops immediately.
5. Click **Start** twice — no second permission prompt / stream. Click **Stop**: mic indicator released.
6. Deny microphone permission in browser site settings and click Start: Microphone `Permission denied`, error line
   shows `permission-denied: …`, VAD stays `Idle`; re-allowing and clicking Start works.
7. Click **Clear** while a segment plays: playback stops, history empties, total segment count unchanged.
8. Click **Dispose**: Engine `Uninitialized`, microphone released, history cleared; Initialize/Start work again.
9. DevTools → Network: filter by external domains; confirm no third-party requests during initialize/start/stop.
   Check Application/Console for errors. Workers panel shows `ort-wasm-proxy-worker` after Initialize.
10. Offline check (manual): after one successful load, enable Network "Offline" and reload is not expected to work
    without a service worker (none exists); instead verify the runtime makes no external requests via the Network
    panel. Automated tests already assert all 27+ captured requests are same-origin.
