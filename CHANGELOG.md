# Changelog — VoiceSessionKit

Public summary for the showcase repository. The full changelog ships inside the commercial
archive.

## [1.0.0] — 2026-12-24

First public release. Verified on Codemagic `mac_mini_m2` (Apple M2) / Xcode 27.2 /
iOS Simulator with `SWIFT_STRICT_CONCURRENCY=complete` and
`SWIFT_TREAT_WARNINGS_AS_ERRORS=YES`: **237 tests, 0 failures, 0 Swift warnings, 0 errors**
(build `6b2cf0c598ad22ea65eda7d4`, commit `27966501a42ebdd1737c50aca4423b8ebf33ff94`,
168.1 s).

### Highlights

- **`VoiceSessionCoordinator`** — actor-isolated session state machine (`idle`,
  `connecting`, `listening`, `thinking`, `speaking`, `interrupted(reason:)`, `paused`,
  `error`) with a strict transition table, monotonic `generation` / `turnID` counters and
  `VoiceEngineToken` stamping that rejects stale callbacks and ABA races.
- **Barge-in policies** — `.enabled`, `.requiresVADConfirmation`, `.disabled`; an accepted
  barge-in cancels the engine token, truncates the assistant utterance and re-enters
  listening with the next generation.
- **Interruptions and routes** — `.ended(shouldResume:)` honoured; route loss while speaking
  or thinking pauses instead of playing through the speaker.
- **Audio session boundary** — `AudioSessionManaging`, a real `AVAudioSessionManager`
  (iOS 17+ `AVAudioApplication`, iOS 15–16 `AVCaptureDevice`) and a deterministic
  `MockAudioSessionManager`.
- **Zero-allocation DSP** — `PCMFloatRingBuffer`, `AudioSpectrumAnalyzer`
  (`vDSP_fft_zrip`, 256/512/1024, 16–48 log bands) and adaptive `EnergyVAD`.
- **`LiveTranscriptBuffer`** — per-role monotonic revisions, stale/duplicate rejection,
  bounded history, word-boundary truncation with an interrupted marker.
- **Offline engine** — `MockVoiceEngine` + `MockPCMGenerator`; no microphone, network or API
  key needed for tests and the demo.
- **Pure UIKit UI** — `VoiceOrbView`, `VoiceWaveformView`, `VoiceTranscriptView`,
  `VoiceSessionControlBar`, `VoiceSessionViewController`; Dark Mode, Dynamic Type, RTL,
  VoiceOver, Reduce Motion.
- **Demo app** — `Examples/VoiceSessionDemo`, 8 Swift sources, own Xcode project, no
  storyboard.
- **Tests and benchmarks** — 12 test files, 237 XCTest cases, four `XCTMetric` benchmarks
  (Debug `-Onone` simulator build): ring buffer 10,000 × 512 in 7.0 ms; vDSP FFT 1,000 ×
  1024-pt in 355.0 ms (0.355 ms/frame); EnergyVAD 10,000 frames in 1.10 s (0.11 ms/frame);
  transcript 2,000 revisions in 28.0 ms.

### Known boundaries at 1.0.0

- The demo project ships as source and is not compiled by the CI run.
- `AVAudioSessionManager` is compile-checked only; the test suite drives the
  `AudioSessionManaging` protocol through `MockAudioSessionManager`.
- Benchmark figures are from a Debug (`-Onone`) iOS Simulator build on a shared CI runner.
