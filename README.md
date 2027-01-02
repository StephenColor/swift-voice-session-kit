![VoiceSessionKit](assets/gumroad-cover-1280x720.png)

# VoiceSessionKit

**Real-time voice sessions that behave under the worst conditions — not just the happy path.**

Every app that puts a microphone button on screen eventually meets the same failures. The user
talks over the assistant and the old reply keeps playing underneath the new question. A phone
call arrives mid-sentence and the session comes back stuck in "speaking". Headphones are
unplugged and the answer blasts out of the speaker. A slow transcription callback from a
stopped session lands after a restart and overwrites the new conversation. The waveform
stutters because the audio path is allocating on every frame.

`VoiceSessionKit` is the layer that gets those right, once: an actor-isolated session state
machine with generation/turn tokens that reject stale async callbacks, deterministic barge-in
and interruption policies, a zero-allocation PCM ring buffer, an Accelerate vDSP spectrum
analyzer, an adaptive-energy VAD, a revision-ordered live transcript buffer, an offline mock
engine — plus the UIKit views that show it all.

Pure Swift · UIKit · iOS 15+ · no third-party dependencies · no SwiftUI · Swift strict-concurrency clean, warnings as errors

**[English](README.md) · [中文](README_ZH.md)**

---

## Demo — see it run first

The download ships **`Examples/VoiceSessionDemo`**, a complete UIKit demo app with its own
Xcode project (`VoiceSessionDemo.xcodeproj`, 8 Swift sources, no storyboard), powered by an
offline mock engine — no microphone, no network, no API key:

- a live session lab where you can trigger **barge-in**, unplug the headphones, simulate a
  **phone call**, deny the microphone, flip the whole UI **right-to-left**, crank **Dynamic
  Type** to accessibility sizes and switch **dark mode**;
- a real-time **vDSP spectrum inspector** with a timing readout;
- **on-device benchmarks**.

Open `Examples/VoiceSessionDemo/VoiceSessionDemo.xcodeproj` in Xcode, pick an iPhone
simulator, press Run.

> **Honest note.** The demo project ships as source; it is **not** compiled by the CI run —
> the 237 tests and the benchmarks below cover the Swift package, executed on the iOS
> Simulator. `assets/01-session-mockup.png` is a labelled UI **mockup**, not a simulator
> screenshot.

## Why it is not a thin wrapper around AVAudioEngine

A wrapper pipes audio from the microphone to a speech API. That is enough when a session runs
from listening to the answer, uninterrupted. It is useless the moment two things happen at
once, which is what real voice sessions are: a phone call during speech, a barge-in while a
token is still streaming, a stop and a start that overlap, a route change mid-playback. The
hard part of a voice session is not audio; it is **ordering**.

| Naive voice loop | VoiceSessionKit |
|---|---|
| A late STT callback from the stopped session corrupts the new one | Every engine turn is stamped with `(generation, turnID)`; anything not matching the current token is dropped |
| Stop/pause during "connecting" still opens the mic afterwards | Every `await` is re-validated against the generation; a late activation is released |
| Barge-in leaves the old reply playing under the new turn | Interrupt bumps the generation, cancels the engine token, truncates the assistant utterance, then re-enters listening |
| Headphones unplugged → speaker blast | Route loss during `speaking`/`thinking` goes to `.paused` and cancels playback |
| Phone call ends with "should not resume" and the session resumes anyway | `.ended(shouldResume:)` is honoured; resuming requires `shouldResume == true` and an active session |
| Spectrum bars stutter on the audio path | Ring buffer, FFT and band smoothing allocate once; the hot paths are pointer loops |
| Out-of-order STT partials flicker or duplicate text | Monotonic per-role revisions; stale partials and duplicate finals are rejected |
| Repeated transcript tokens grow memory forever | Bounded history and per-segment character caps; oldest finalized segments drop first |

## What is inside

**`VoiceSessionCoordinator`** — the engine. One actor owning the lifecycle state machine
(`idle → connecting → listening → thinking → speaking`, plus `interrupted(reason:)`,
`paused`, `error`), the generation/turn token, the transcript, the DSP pipeline and a
`VoiceSessionSnapshot` stream the UI renders. Every state change passes a strict transition
table; illegal jumps are counted and refused.

**Stale-callback and ABA rejection.** `start`, `stop`, `pause`, `resume` and every
interruption bump a monotonic `generation`. Every listening or response turn gets a new
`turnID`. `VoiceEngine` callbacks carry the `VoiceEngineToken(generation:turnID:)` they were
created with; the coordinator accepts an event only when it equals the current token. A stop
→ start cycle changes both fields, so callbacks from the old epoch can never match the new
one, whatever the timing.

**Barge-in policies.** `.enabled` (any signal interrupts), `.requiresVADConfirmation` (only a
VAD-confirmed speech onset interrupts — either the engine's `confirmedByVAD` flag or the
coordinator's own `ingest(samples:)` VAD), and `.disabled` (audio never interrupts; the
explicit `interrupt()` button still does). An accepted barge-in publishes
`.interrupted(.userBargeIn)`, cancels the engine token, marks (and truncates) the assistant
utterance, then opens a fresh listening turn with the next generation.

**Audio session boundary.** `AudioSessionManaging` abstracts permission
(`undetermined`/`granted`/`denied`), activation/deactivation, the current output route and a
stream of `AudioSessionEvent`s: interruptions (`.began`, `.ended(shouldResume:)`) and route
changes (`headphonesUnplugged`, `bluetoothConnected`, `bluetoothDisconnected`,
`speakerOverride`, `other`).

- `AVAudioSessionManager` is the real device implementation. It uses `AVAudioApplication`
  permission on iOS 17+ and `AVCaptureDevice` on iOS 15–16, translates `AVAudioSession`
  notifications into the value-typed events, and never leaks an AVFoundation object into the
  coordinator.
- `MockAudioSessionManager` drives every matrix deterministically: `simulateInterruption`,
  `simulateRouteChange`, `setPermission`, optional activation/request delays for reentrancy
  tests.

**DSP pipeline, allocated once.**

- **`PCMFloatRingBuffer`** — fixed-capacity float ring; writes never block, overflow evicts
  the oldest samples and bumps `overrunCount`, short reads bump `underrunCount`.
  `extractWindowedFrame(into:)` consumes one frame in FIFO order multiplied by a precomputed
  Hann window. Every steady-state call is a pointer loop; no heap allocation.
- **`AudioSpectrumAnalyzer`** — `vDSP_fft_zrip` real FFT (`256`/`512`/`1024`), precomputed
  Hann window, RMS + peak, log-spaced band mapping to `16...48` bars with a floor/ceiling dB
  range, asymmetric one-pole attack/release smoothing. NaN/Inf input is sanitised, peak
  clamped to `1`, and out-of-range config values are clamped at construction. `processRaw`
  windows internally; `processWindowed` takes a frame already windowed by the ring buffer and
  corrects RMS for the window's gain.
- **`EnergyVAD`** — frame-wise energy in dBFS; adaptive noise floor (falls fast, rises slowly
  only when nobody is speaking), hysteresis (higher threshold to start speech than to keep
  it), `minSpeechDuration` onset hold to reject blips, `endOfSpeechSilence` hangover, manual
  `reset()`. Non-finite samples are ignored.

**`LiveTranscriptBuffer`** — a value type that tames a real STT stream. Per-role monotonic
revisions; partials must be strictly newer; a final may share the revision of the partial it
closes; duplicate finals and stale partials are rejected and counted. Bounded segment count
(oldest finalized drop first) and per-segment character cap.
`interruptActiveAssistant(retainCharacters:)` marks the most recent assistant utterance
interrupted and truncates it on a word boundary with an ellipsis.

**`MockVoiceEngine` + `MockPCMGenerator`** — a fully offline engine: deterministic
partial/final scripts with optional auto-advance, manual `emit`/`emitPartial`/`emitFinal`
for exact token/revision control, scripted playback levels, and cancellation that also
ignores a `begin…` call for an already-cancelled token. The PCM generator renders a repeating
cycle of voiced syllables (harmonic stack around a ~140 Hz gliding fundamental with a
syllable envelope), breath noise and silence — same seed, same samples — so the orb and
spectrum animate with no audio hardware.

**UIKit, no SwiftUI.** All components are `@MainActor`, support Dark Mode through dynamic
light/dark colour pairs, Dynamic Type, RTL and VoiceOver:

- **`VoiceOrbView`** — CoreGraphics glow and rings driven by state + RMS energy. A
  `CADisplayLink` (through a weak proxy) runs only while the view is in a window, the app is
  foregrounded, Reduce Motion is off and animation is enabled; detached, backgrounded or
  reduced-motion orbs draw one static frame.
- **`VoiceWaveformView`** — spectrum bars with instant attack, smooth per-bar decay and
  floating peak caps that fall back down. RTL mirrors the bars (bar 0 at the trailing edge);
  Reduce Motion snaps to a static frame; the display link stops on its own once everything
  settles.
- **`VoiceTranscriptView`** — bubble rows per utterance; partial updates reuse the row in
  place (no flicker); an explicit "Interrupted" marker; user bubbles on the trailing side,
  assistant bubbles on the leading side (mirrored automatically in RTL). It follows the
  newest line only while the reader is near the bottom and yields the moment the user scrolls
  up; scrolling back down resumes following.
- **`VoiceSessionControlBar`** — mute, interrupt, pause/resume, end. Every button is at least
  44 pt tall, with explicit VoiceOver labels and the `.selected` trait for mute. The row
  stacks vertically at accessibility text sizes and mirrors in RTL.
- **`VoiceSessionViewController`** — drop-in full-screen screen: status line, orb, waveform,
  transcript, control bar, wired to `snapshots()` and the coordinator's calls.
  `VoiceStrings.english` and `.simplifiedChinese` ship in the box.

**Demo, tests, benchmarks.** `Examples/VoiceSessionDemo` is a complete UIKit demo project
with its own Xcode project (8 Swift sources, no storyboard): a live session lab with
simulation buttons, a live DSP inspector with a timing readout, and on-device benchmarks.
The XCTest suite (12 files, 237 test methods) covers the transition table, lifecycle,
permissions, barge-in policies, interruption and route matrices, stale/ABA token rejection,
actor reentrancy, ring buffer wrapping/overrun, DSP accuracy (sine peak bins, silence floor,
NaN/Inf), VAD behaviour, transcript ordering/truncation, all UIKit components including RTL,
Dynamic Type, dark mode and VoiceOver, and four `XCTMetric` benchmarks.

![Session UI mockup — labelled mockup, not a simulator screenshot](assets/01-session-mockup.png)

*`assets/01-session-mockup.png` — a labelled UI mockup (not a simulator screenshot).*

![Architecture](assets/02-architecture.png)

![State machine](assets/03-state-machine.png)

## Quick start

```swift
import VoiceSessionKit

// 1. Your speech engine (STT partials/finals + TTS playback level/finished).
final class MySpeechEngine: VoiceEngine {
    // Implement events(), beginListening(token:), beginResponse(to:token:),
    // cancel(token:), setMuted(_:) and stamp every event with the token you were given.
}

// 2. One coordinator for the session.
let audio = AVAudioSessionManager()
let coordinator = VoiceSessionCoordinator(
    configuration: VoiceSessionConfiguration(bargeInPolicy: .requiresVADConfirmation),
    engine: MySpeechEngine(),
    audioSession: audio
)

// 3. Show the drop-in screen and start.
let controller = VoiceSessionViewController(coordinator: coordinator)
await coordinator.start()

// 4. Feed PCM (16 kHz mono) for the spectrum, orb and VAD-confirmed barge-in.
let telemetry = await coordinator.ingest(samples: pcmFrame)
```

### Driving it without any hardware

```swift
let engine = MockVoiceEngine(script: .standard, autoAdvance: true)
let audio = MockAudioSessionManager(permission: .granted)
let coordinator = VoiceSessionCoordinator(engine: engine, audioSession: audio)
await coordinator.start()

audio.simulateInterruption(.began)              // a phone call took the audio
audio.simulateInterruption(.ended(shouldResume: true))
audio.simulateRouteChange(.headphonesUnplugged) // pauses instead of blasting the speaker
```

### Feeding a real STT stream

```swift
var transcript = LiveTranscriptBuffer()          // or drive it through the coordinator
transcript.applyPartial(role: .user, text: "What's the", revision: 1)   // revision 1
transcript.applyPartial(role: .user, text: "What's the wea", revision: 2)
transcript.applyPartial(role: .user, text: "stale", revision: 1)        // rejected (stale)
transcript.commitFinal(role: .user, text: "What's the weather?", revision: 2)
transcript.interruptActiveAssistant(retainCharacters: 40)               // "It's 18° and clear…" + marker
```

![API tour — real source excerpts](assets/05-api.png)

## Verified on Codemagic M2 / Xcode 27.2

Compiled and tested on Codemagic `mac_mini_m2` (Apple M2) with Xcode 27.2 on the iOS
Simulator, under `SWIFT_STRICT_CONCURRENCY=complete` and
`SWIFT_TREAT_WARNINGS_AS_ERRORS=YES`:

- **Executed 237 tests, 0 failures** — 0 Swift warnings, 0 errors.
- Build `6b2cf0c598ad22ea65eda7d4` (commit `27966501a42ebdd1737c50aca4423b8ebf33ff94`),
  168.1 s (10:15:40 → 10:18:28 UTC; test suite 48.35 s).
- `XCTMetric` benchmarks measured in that same run (5 iterations each, raw values in
  `marketing/metrics.json`):

| Benchmark | Workload | Mean (RSD) | 5 raw iterations | Peak memory |
|---|---|---|---|---|
| Ring buffer — 10,000 × 512 samples | 10,000 × write + read of 512 samples | **7.0 ms** (10.2%) | 7.60 ms / 6.80 ms / 5.74 ms / 5.91 ms / 6.59 ms | 28.1 MB |
| vDSP FFT — 1,000 frames | 1024-pt real FFT + Hann + 32-band smoothing | **355.0 ms** (16.0%) | 440.86 ms / 317.47 ms / 370.06 ms / 374.73 ms / 272.45 ms | 28.1 MB |
| EnergyVAD — 10,000 frames | 10,000 frames of 512 samples | **1.10 s** (21.4%) | 1.112 s / 1.056 s / 1.530 s / 0.955 s / 0.838 s | — |
| LiveTranscriptBuffer — 2,000 revisions | 2,000 partial revisions + periodic finals | **28.0 ms** (5.0%) | 28.29 ms / 26.73 ms / 27.69 ms / 27.41 ms / 30.85 ms | 28.0 MB |

Measured on a Debug (`-Onone`) simulator build, so these are conservative: the same code in a
Release build is far faster. Even so, one 1024-pt FFT + 32-band frame costs 0.355 ms and one
VAD frame 0.11 ms — roughly 90× and 290× inside a 32 ms audio frame budget. The 28 MB
peak-memory rows are the XCTest runner's process baseline, not the kit's working set: it
allocates its buffers once at `init` and the hot loops add nothing (the `Memory Physical`
delta is 0–16 kB).

![Measured, not estimated](assets/04-benchmarks.png)

## Honest boundaries

- **`AVAudioSessionManager` is compile-checked only.** The suite drives the
  `AudioSessionManaging` protocol through `MockAudioSessionManager`; live microphone capture
  on a physical device is not exercised by the tests.
- **The demo project is not compiled in CI.** `Examples/VoiceSessionDemo` ships as source with
  its own Xcode project; the 237 tests and the benchmarks cover the Swift package on the iOS
  Simulator.
- **`assets/01-session-mockup.png` is a labelled UI mockup**, not a screenshot;
  `02-architecture.png` and `03-state-machine.png` are diagrams; `05-api.png` shows real
  source excerpts.
- **Benchmarks are Debug (`-Onone`) simulator numbers** measured on a shared CI runner; the
  raw iterations and RSD are published above rather than a single flattering figure.

## Runnable demo in the package

This repository is the public showcase: documentation, images and the API tour — it contains
**no source code** (0 `.swift` files). The full source, the 237 tests and the runnable UIKit
demo ship in the commercial package (ZIP, 133.9 KB):

```
swift-voice-session-kit/
  Package.swift
  Sources/VoiceSessionKit/     Core · DSP · Engine · UI (23 Swift files)
  Tests/VoiceSessionKitTests/  12 files, 237 XCTest cases, 4 XCTMetric benchmarks
  Examples/VoiceSessionDemo/   complete UIKit demo project, 8 Swift sources, no storyboard
  README.md · README_ZH.md · CHANGELOG.md · LICENSE-COMMERCIAL.md
```

## Verified Tests & Fixed-Bug Log

- **Test suite — 237 XCTest cases: 237 passed, 0 skipped, 0 failing.** Codemagic `mac_mini_m2`, Xcode 27.2, iOS Simulator, build `6b2cf0c598ad22ea65eda7d4` (commit `2796650`), strict concurrency + warnings as errors — 0 Swift warnings.
- **Real bugs found after the suite was green: 3** — state machine · audio.
- **From the bug log (quoted from the audit record):**

> The state machine allowed paused → listening and lacked paused → interrupted; MockPCMGenerator.reset() reset the phase but not the noise state; a cancelled token was still honoured by the mock engine.

Counts match the [2026 archive](https://stephencolor.github.io/ios-flutter-2026-archive/) snapshot: 2,133 tests and 45 real bugs across the ten Swift/UIKit kits (December 2026 audit).

## Known Limitations / Out of Scope

- **Kit-specific technical boundaries are listed under Honest boundaries above** (`AVAudioSessionManager` is compile-checked only, demo not compiled in CI, mockup/diagram assets, Debug simulator benchmarks).
- **This repository is the showcase, not the product.** It contains README, licence, diagrams and screenshots; the full Swift package source (23 Swift files), the 237-test XCTest suite (12 test files) and `Examples/VoiceSessionDemo` ship in the paid ZIP. No `.swift` files live here.
- **Stack:** pure Swift / UIKit, iOS 15+, Swift 5.9+; no third-party dependencies, no SwiftUI.
- **It is a session engine and UIKit layer, not a speech recogniser:** implement `VoiceEngine` for STT partials/finals and TTS playback level/finished; `MockVoiceEngine` + `MockPCMGenerator` cover the tests and the demo offline.
- **Simulator numbers only:** every test and `XCTMetric` figure was produced on the iOS Simulator (Debug `-Onone` build on the CI machine), not on a physical device.

## Before You Buy (FAQ)

**What is in the ZIP, and can I try it before buying?**
The Gumroad ZIP carries the Swift package source (23 Swift files), the 237-test XCTest suite (12 test files), `Examples/VoiceSessionDemo` (8 Swift sources, its own Xcode project), the English + Chinese README, `CHANGELOG.md` and the commercial licence. This repository shows the README, diagrams and screenshots — there is no source code here.

**What licence do I get, and can I use it in client work?**
Commercial licence, one-time purchase: use the source in an unlimited number of apps you build or build for clients, modify it and ship compiled apps closed source. Reselling or redistributing the source is not allowed. Full terms: `LICENSE.md`.

**What about refunds, payment methods and the bundle?**
30-day money-back guarantee — reply to your Gumroad receipt. Gumroad checkout accepts card payments; PayPal is not offered at checkout. Or get all ten Swift/UIKit kits for **$19.90** in the [Swift/UIKit 10-in-1 Bundle](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit-bundle) (vs $29.00 individually · save $9.10 / 31% · 2,133 tests: 2,130 passed, 3 skipped, 0 failures, 0 warnings · 30-day refund).

## Getting it

The full source, the test suite and the demo app are on Gumroad — one-time purchase,
commercial licence:

**[VoiceSessionKit for iOS — Real-Time Voice Session Engine + UIKit](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit)** — **$2.90**

Commercial licence, 30-day money-back guarantee.

## The series

Ten UIKit kits, same rules — pure Swift, no SwiftUI, no third-party dependencies, every
number measured by `XCTMetric` on real Apple tooling, `$2.90` each on Gumroad, the first
three also on Codester at `$15`:

| Kit | What it is | Buy |
|---|---|---|
| **AsyncFeedKit** | Background CoreText layout, ImageIO downsampling and a single-flight decode pool for feeds that must not hitch. | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) · [Codester](https://www.codester.com/items/78752/) |
| **TokenFlightKit** | One actor owns the token, the refresh flight and the keychain, so a hundred colliding `401`s cost one refresh. | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) · [Codester](https://www.codester.com/items/78753/) |
| **StreamTextKit** | Incremental TextKit 2 layout for token-by-token AI text: one block re-parsed, one write into the text storage. | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) · [Codester](https://www.codester.com/items/79097/) |
| **SyncQueueKit** | Offline-first write queue for iOS REST apps: WAL durability, idempotent replay, coalescing, backoff and 409 conflicts. | [Gumroad](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) |
| **VoiceSessionKit** *(this kit)* | Real-time voice session engine for iOS: session state machine, barge-in policies, zero-allocation PCM ring buffer, vDSP spectrum, energy VAD and UIKit controls. | [Gumroad](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) |
| **ResumableUploadKit** | Resumable uploads that survive the network and the app being killed: actor coordinator with stale-result rejection, streaming chunk SHA-256/MD5/CRC-32, adaptive part sizing, dual-slot crash-safe manifests and a UIKit progress center. | [Gumroad](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) |
| **SheetPhysicsKit** | Physics-driven bottom sheets: closed-form spring, rubber band with exact inverse, UIScrollView-style projection and `snapBias`, generation-tokened state machine, nested-scroll arbiter, keyboard + intrinsic detents, Reduce Motion / VoiceOver and a pure-UIKit presentation layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) |
| **AgendaGridKit** | Calendar timelines that survive DST, overlaps and real drags: explicit-Calendar time axis (23 h / 25 h days), overlap clusters with column-span expansion, all-day banners with `+N more`, O(log N + K) interval index, snapping policy, generation-tokened async commits with undo/redo, recycled accessible UIKit layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-agenda-grid-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) |
| **TileCropKit** | Big images, tiled: EXIF-aware pyramid with zoom hysteresis, rotated viewport SAT tile selection, actor decode pool with byte-bounded LRU and generation tokens, closed-form inscribed crop geometry, coalescing undo, strip-sampled PNG/JPEG/HEIC export and a pure-UIKit crop layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) |
| **BiometricLockKit** | Lock it like the system does: Face ID / Touch ID with enrolment-change detection, salted 150,000-round PBKDF2 PIN with constant-time compare, backoff that ignores clock changes, generation-tokened lock state, app-switcher privacy curtain and an accessible pure-UIKit lock screen (200 tests, 0 warnings). | [Gumroad](https://stephencolor.gumroad.com/l/swift-biometric-lock-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) |

> **Want all 10 kits?** Get the **[Swift/UIKit 10-in-1 Bundle — US$19.90](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit-bundle)** (vs $29.00 individually · save $9.10 / 31% · 2,133 tests, 0 failures, 0 warnings · 30-day refund).

## Licence

Commercial licence, one-time purchase. See [`LICENSE.md`](LICENSE.md). Not open source;
redistribution of the source is not permitted.
