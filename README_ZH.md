![VoiceSessionKit](assets/gumroad-cover-1280x720.png)

# VoiceSessionKit

**在最糟糕的条件下依然行为正确的实时语音会话——而不只是顺利路径。**

每个在屏幕上放了麦克风按钮的 App，迟早都会遇到同样几个问题：用户抢话打断，旧的回复还在新问题下面继续播；说到一半来了电话，通话结束后会话卡在“说话中”；耳机被拔掉，答案从扬声器里炸出来；已停止会话的转写回调慢半拍到达，覆盖重启后的新对话；波形卡顿，因为音频路径每一帧都在分配内存。

`VoiceSessionKit` 把这些一次性做对：一个 actor 隔离的会话状态机，用 generation/turn 令牌拒绝过期的异步回调；确定性的打断与中断策略；零分配的 PCM 环形缓冲；Accelerate vDSP 频谱分析器；自适应能量的 VAD；按 revision 排序的实时转写缓冲；离线 Mock 引擎——以及把它们展示出来的 UIKit 组件。

纯 Swift · UIKit · iOS 15+ · 零第三方依赖 · 无 SwiftUI · 严格并发检查零警告、警告视为错误。

**[English](README.md) · [中文](README_ZH.md)**

---

## 演示 —— 先跑起来看

下载包内附 **`Examples/VoiceSessionDemo`**，一个完整的 UIKit 演示 App，自带 Xcode 工程（`VoiceSessionDemo.xcodeproj`，8 个 Swift 源文件，无 storyboard），背后是离线 Mock 引擎——不需要麦克风、不联网、不需要 API Key：

- **实时会话实验台**：可以触发**打断（barge-in）**、拔出耳机、模拟**来电**、拒绝麦克风、把整个界面切成**从右到左**、把**动态字体**拉到辅助功能字号、切换**深色模式**；
- 带逐帧耗时读数的实时 **vDSP 频谱检查器**；
- **本机基准测试**。

用 Xcode 打开 `Examples/VoiceSessionDemo/VoiceSessionDemo.xcodeproj`，选一台 iPhone 模拟器，按 Run。

> **如实说明。** 演示工程以源码形式随包，**没有**在本次 CI 中编译——下面的 237 个测试与基准覆盖的是 Swift 包，在 iOS 模拟器上执行。`assets/01-session-mockup.png` 是明确标注的 UI **mockup**，不是模拟器截图。

## 为什么它不是对 AVAudioEngine 的薄封装

薄封装只是把音频从麦克风送进语音 API。会话从听到说一路顺畅时够用；一旦两件事同时发生就完全失效——而真实语音会话恰恰如此：说话时来电、token 还在流式输出时被打断、停止与启动重叠、播放途中音频路由变化。语音会话的难点不是音频，而是**顺序**。

| 朴素语音循环 | VoiceSessionKit |
|---|---|
| 已停止会话的迟到 STT 回调污染新会话 | 每个引擎回合都带 `(generation, turnID)` 令牌，不匹配当前令牌的事件直接丢弃 |
| “连接中”时 stop/pause 了，随后还是打开了麦克风 | 每个 `await` 之后都按 generation 重新校验，迟到的激活会被释放 |
| 打断后旧回复继续在新回合下播放 | 打断会递增 generation、取消引擎令牌、截断助手语句，然后重新进入聆听 |
| 拔耳机 → 扬声器炸响 | `speaking`/`thinking` 期间路由丢失进入 `.paused` 并取消播放 |
| 来电以“不应恢复”结束，会话却自己恢复了 | 严格遵守 `.ended(shouldResume:)`；恢复要求 `shouldResume == true` 且会话处于活动中 |
| 频谱柱在音频路径上卡顿 | 环形缓冲、FFT 与频带平滑只分配一次，热路径都是指针循环 |
| 乱序 STT 局部结果导致文字闪烁或重复 | 每个角色独立的单调 revision；过期局部结果与重复 final 被拒绝 |
| 持续增长的转写 token 把内存吃满 | 有界历史与单段字符上限；最旧的已定稿片段先淘汰 |

## 包含什么

**`VoiceSessionCoordinator`** —— 会话引擎。一个 actor 拥有生命周期状态机（`idle → connecting → listening → thinking → speaking`，外加 `interrupted(reason:)`、`paused`、`error`）、generation/turn 令牌、转写、DSP 管线，以及 UI 渲染用的 `VoiceSessionSnapshot` 流。每次状态变化都经过严格的迁移表；非法跳转会被计数并拒绝。

**过期回调与 ABA 拒绝。** `start`、`stop`、`pause`、`resume` 和每次中断都会递增单调的 `generation`；每个聆听或回复回合都会获得新的 `turnID`。`VoiceEngine` 的回调携带创建时的 `VoiceEngineToken(generation:turnID:)`，协调器只接受与当前令牌完全相等的事件。stop → start 会同时改变两个字段，因此旧世代的回调无论何时到达都不可能匹配新回合。

**打断（barge-in）策略。** `.enabled`（任何信号都打断）、`.requiresVADConfirmation`（只有经 VAD 确认的语音起始才打断——可以是引擎事件里的 `confirmedByVAD`，也可以是协调器自己 `ingest(samples:)` 里的 VAD）、`.disabled`（音频永不打断；显式 `interrupt()` 按钮仍然有效）。被接受的打断会发布 `.interrupted(.userBargeIn)`、取消引擎令牌、标记并截断助手语句，然后用下一代 generation 打开新的聆听回合。

**音频会话边界。** `AudioSessionManaging` 抽象了权限（`undetermined`/`granted`/`denied`）、激活/释放、当前输出路由，以及 `AudioSessionEvent` 流：中断（`.began`、`.ended(shouldResume:)`）和路由变化（`headphonesUnplugged`、`bluetoothConnected`、`bluetoothDisconnected`、`speakerOverride`、`other`）。

- `AVAudioSessionManager` 是真机实现：iOS 17+ 用 `AVAudioApplication` 申请权限，iOS 15–16 用 `AVCaptureDevice`；把 `AVAudioSession` 通知翻译成值类型事件，不把任何 AVFoundation 对象泄漏进协调器。
- `MockAudioSessionManager` 确定性地驱动所有矩阵：`simulateInterruption`、`simulateRouteChange`、`setPermission`，以及为可重入测试准备的激活/权限延迟。

**DSP 管线，只分配一次。**

- **`PCMFloatRingBuffer`** —— 固定容量的浮点环形缓冲；写入永不阻塞，溢出时淘汰最旧样本并累加 `overrunCount`，读不够累加 `underrunCount`。`extractWindowedFrame(into:)` 按 FIFO 顺序取出并消费一帧，乘以预计算的 Hann 窗。稳态调用全是指针循环，无堆分配。
- **`AudioSpectrumAnalyzer`** —— `vDSP_fft_zrip` 实数 FFT（`256`/`512`/`1024`）、预计算 Hann 窗、RMS 与峰值、对数分布的 `16...48` 频带映射、底/顶 dB 范围、非对称单极点 attack/release 平滑。NaN/Inf 输入会清理，峰值钳制到 `1`，构造时钳制非法配置。`processRaw` 内部加窗；`processWindowed` 接收已由环形缓冲加窗的帧，并对 RMS 做窗增益校正。
- **`EnergyVAD`** —— 按帧计算 dBFS 能量；自适应噪声底（下降快，仅无人说话时缓慢上升）、迟滞（起说阈值高于维持阈值）、`minSpeechDuration` 起说保持以拒绝瞬态咔哒、`endOfSpeechSilence` 静音挂起、手动 `reset()`。非有限样本直接忽略。

**`LiveTranscriptBuffer`** —— 驯服真实 STT 流的值类型。每个角色独立的单调 revision；局部结果必须严格更新；final 可以与它所关闭的局部结果同 revision；重复 final 与过期局部结果被拒绝并计数。有界片段数（最旧的已定稿先淘汰）与单段字符上限。`interruptActiveAssistant(retainCharacters:)` 会把最近的助手语句标记为已打断，并在词边界截断、以省略号结尾。

**`MockVoiceEngine` + `MockPCMGenerator`** —— 完全离线的引擎：确定性的局部/final 脚本与可选自动推进、用于精确令牌/revision 控制的手动 `emit`/`emitPartial`/`emitFinal`、脚本化播放音量，以及取消后忽略同一令牌的 `begin…` 调用。PCM 生成器循环渲染：带音节包络、围绕约 140 Hz 滑动基频的谐波叠加（类人声）、呼吸噪声、静音——同种子同采样——所以无需音频硬件，球体与频谱也能动起来。

**纯 UIKit，无 SwiftUI。** 所有组件都是 `@MainActor`，通过动态亮/暗色对支持深色模式、动态字体、RTL 与 VoiceOver：

- **`VoiceOrbView`** —— 由状态与 RMS 能量驱动的 CoreGraphics 光晕与光环。`CADisplayLink`（经弱代理）仅在视图位于窗口中、App 在前台、未开启“减弱动态效果”且动画开启时运行；脱离窗口、进后台或减弱动态效果时只绘制一帧静态画面。
- **`VoiceWaveformView`** —— 频谱柱：瞬时 attack、平滑逐柱衰减、悬浮后回落的峰值帽。RTL 会镜像（第 0 柱在尾部）；减弱动态效果时切为静态帧；一切回落后 display link 自动停止。
- **`VoiceTranscriptView`** —— 每条语句一个气泡；局部更新原地复用行（不闪烁）；显式的“已打断”标记；用户气泡在尾部、助手气泡在头部（RTL 自动镜像）。只有读者接近底部时才跟随最新行，用户一向上滚动立即让出；滚回底部后恢复跟随。
- **`VoiceSessionControlBar`** —— 静音、打断、暂停/继续、结束。每个按钮至少 44 pt 高，带明确的 VoiceOver 标签，静音用 `.selected` 特质。辅助功能字号下整行纵向堆叠，RTL 下自动镜像。
- **`VoiceSessionViewController`** —— 即插即用的全屏界面：状态行、球体、波形、转写、控制栏，绑定 `snapshots()` 与协调器调用。内置 `VoiceStrings.english` 与 `.simplifiedChinese`。

**演示、测试、基准。** `Examples/VoiceSessionDemo` 是完整的 UIKit 演示工程（自带 Xcode 工程，8 个 Swift 源文件，无 storyboard）：带模拟按钮的实时会话实验台、带耗时读数的实时 DSP 检查器、本机基准。XCTest 套件（12 个文件，237 个测试方法）覆盖状态迁移表、生命周期、权限、打断策略、中断与路由矩阵、过期/ABA 令牌拒绝、actor 可重入、环形缓冲回绕/溢出、DSP 精度（正弦峰值 bin、静音底、NaN/Inf）、VAD 行为、转写排序/截断、全部 UIKit 组件（含 RTL、动态字体、深色模式、VoiceOver），以及 4 个 `XCTMetric` 基准。

![会话 UI mockup —— 明确标注为 mockup，不是模拟器截图](assets/01-session-mockup.png)

*`assets/01-session-mockup.png` —— 明确标注的 UI mockup（不是模拟器截图）。*

![架构图](assets/02-architecture.png)

![状态机](assets/03-state-machine.png)

## 快速开始

```swift
import VoiceSessionKit

// 1. 你自己的语音引擎（STT 局部/final + TTS 播放音量/结束）。
final class MySpeechEngine: VoiceEngine {
    // 实现 events()、beginListening(token:)、beginResponse(to:token:)、
    // cancel(token:)、setMuted(_:)，并给每个事件盖上收到的令牌。
}

// 2. 一个会话一个协调器。
let audio = AVAudioSessionManager()
let coordinator = VoiceSessionCoordinator(
    configuration: VoiceSessionConfiguration(bargeInPolicy: .requiresVADConfirmation),
    engine: MySpeechEngine(),
    audioSession: audio
)

// 3. 展示即插即用界面并启动。
let controller = VoiceSessionViewController(coordinator: coordinator)
await coordinator.start()

// 4. 喂入 PCM（16 kHz 单声道），驱动频谱、球体与 VAD 确认的打断。
let telemetry = await coordinator.ingest(samples: pcmFrame)
```

### 无需任何硬件即可驱动

```swift
let engine = MockVoiceEngine(script: .standard, autoAdvance: true)
let audio = MockAudioSessionManager(permission: .granted)
let coordinator = VoiceSessionCoordinator(engine: engine, audioSession: audio)
await coordinator.start()

audio.simulateInterruption(.began)              // 来电夺走音频
audio.simulateInterruption(.ended(shouldResume: true))
audio.simulateRouteChange(.headphonesUnplugged) // 暂停，而不是从扬声器炸出来
```

### 接入真实 STT 流

```swift
var transcript = LiveTranscriptBuffer()          // 或经协调器驱动
transcript.applyPartial(role: .user, text: "今天", revision: 1)
transcript.applyPartial(role: .user, text: "今天天气", revision: 2)
transcript.applyPartial(role: .user, text: "过期", revision: 1)        // 被拒绝（过期）
transcript.commitFinal(role: .user, text: "今天天气怎么样？", revision: 2)
transcript.interruptActiveAssistant(retainCharacters: 40)              // 截断 + 已打断标记
```

![API 导览 —— 真实源码摘录](assets/05-api.png)

## 真实 Apple 工具链验真，而非口头承诺

在 Codemagic `mac_mini_m2`（Apple M2）+ Xcode 27.2 的 iOS 模拟器上，以 `SWIFT_STRICT_CONCURRENCY=complete` 和 `SWIFT_TREAT_WARNINGS_AS_ERRORS=YES` 编译并测试：

- **执行 237 个测试，0 失败** —— 0 条 Swift 警告，0 错误。
- 构建 `6b2cf0c598ad22ea65eda7d4`（提交 `27966501a42ebdd1737c50aca4423b8ebf33ff94`），耗时 168.1 s（10:15:40 → 10:18:28 UTC；test suite 48.35 s）。
- 同一次运行中测得的 `XCTMetric` 基准（各 5 次迭代，原始值在 `marketing/metrics.json`）：

| 基准 | 负载 | 均值（RSD） | 5 次原始迭代 | 峰值内存 |
|---|---|---|---|---|
| Ring buffer — 10,000 × 512 samples | 10,000 × write + read of 512 samples | **7.0 ms**（10.2%） | 7.60 ms / 6.80 ms / 5.74 ms / 5.91 ms / 6.59 ms | 28.1 MB |
| vDSP FFT — 1,000 frames | 1024-pt real FFT + Hann + 32-band smoothing | **355.0 ms**（16.0%） | 440.86 ms / 317.47 ms / 370.06 ms / 374.73 ms / 272.45 ms | 28.1 MB |
| EnergyVAD — 10,000 frames | 10,000 frames of 512 samples | **1.10 s**（21.4%） | 1.112 s / 1.056 s / 1.530 s / 0.955 s / 0.838 s | — |
| LiveTranscriptBuffer — 2,000 revisions | 2,000 partial revisions + periodic finals | **28.0 ms**（5.0%） | 28.29 ms / 26.73 ms / 27.69 ms / 27.41 ms / 30.85 ms | 28.0 MB |

以上为 Debug（`-Onone`）模拟器构建的实测值，属于保守数字；同一份代码在 Release 下会快得多。即便如此，一帧 1024 点 FFT + 32 频带仅需 0.355 ms，一帧 VAD 仅需 0.11 ms——约为 32 ms 音频帧预算的 1/90 与 1/290。28 MB 的峰值内存行是 XCTest 进程基线，而非套件工作集：套件的缓冲在 `init` 一次性分配，热循环不新增分配（`Memory Physical` 增量为 0–16 kB）。

![实测，不是估算](assets/04-benchmarks.png)

## 如实划界

- **`AVAudioSessionManager` 仅通过编译检查。** 测试套件通过 `MockAudioSessionManager` 驱动 `AudioSessionManaging` 协议；真机上的实时麦克风采集未在测试中执行。
- **演示工程不在 CI 中编译。** `Examples/VoiceSessionDemo` 以源码 + 自带 Xcode 工程随包；237 个测试与基准覆盖的是 iOS 模拟器上的 Swift 包。
- **`assets/01-session-mockup.png` 是明确标注的 UI mockup**，不是截图；`02-architecture.png` 与 `03-state-machine.png` 是示意图；`05-api.png` 是真实源码摘录。
- **基准是 Debug（`-Onone`）模拟器数字**，在共享 CI 机器上测得；上面公开了 5 次原始值 与 RSD，而不是只挑一个好看的数。

## 压缩包里的可运行演示

本仓库是公开展示页：文档、图片与 API 导览，**不含任何源码**（0 个 `.swift` 文件）。完整源码、237 个测试与可运行的 UIKit 演示都在商业包里（ZIP，133.9 KB）：

```
swift-voice-session-kit/
  Package.swift
  Sources/VoiceSessionKit/     Core · DSP · Engine · UI（23 个 Swift 文件）
  Tests/VoiceSessionKitTests/  12 个文件，237 个 XCTest 用例，4 个 XCTMetric 基准
  Examples/VoiceSessionDemo/   完整 UIKit 演示工程，8 个 Swift 源文件，无 storyboard
  README.md · README_ZH.md · CHANGELOG.md · LICENSE-COMMERCIAL.md
```

## 已验证测试与已修 Bug 日志

- **测试套件 —— 237 项测试：通过 237、跳过 0、失败 0。** Codemagic `mac_mini_m2`、Xcode 27.2、iOS 模拟器、build `6b2cf0c598ad22ea65eda7d4`（commit `2796650`）、严格并发 + 警告即错误 —— 0 条 Swift 警告。
- **测试全绿之后才抓出并修掉的真 Bug：3 个** —— 状态机 · 音频。
- **Bug 日志摘录（据审计记录译出）：**

> 状态机允许 paused → listening，却缺少 paused → interrupted；MockPCMGenerator.reset() 重置了相位却漏了噪声状态；已取消的令牌仍会被 mock 引擎执行。

以上数字与公开的 [2026 归档站](https://stephencolor.github.io/ios-flutter-2026-archive/) 一致：十款 Swift/UIKit 套件合计 2,133 项测试、45 个真 Bug（2026 年 12 月审计）。

## 已知局限 / 不在范围内

- **本套件自身的技术边界已在上文「如实划界」一节列出**（`AVAudioSessionManager` 只过编译；演示工程不在 CI 编译；部分素材是示意图；Debug 模拟器基准）。
- **本仓库是展示页，不是商品本身。** 这里只有 README、授权、架构图与截图；完整 Swift 包源码（23 个 Swift 文件）、237 项 XCTest 套件（12 个测试文件）与 `Examples/VoiceSessionDemo` 都在付费压缩包里。本仓没有任何 `.swift` 文件。
- **技术栈：** 纯 Swift / UIKit，iOS 15+，Swift 5.9+；零第三方依赖、零 SwiftUI。
- **它是会话引擎 + UIKit 层，不是语音识别器：** 实现 `VoiceEngine` 接 STT 的局部/最终结果与 TTS 播放电平/结束事件；`MockVoiceEngine` + `MockPCMGenerator` 离线覆盖测试与演示。
- **只有模拟器数字：** 所有测试与 `XCTMetric` 数据都产自 iOS 模拟器（CI 机器的 Debug `-Onone` 构建），不是真机数据。

## 购买前须知（FAQ）

**压缩包里有什么？买之前能先试用吗？**
Gumroad 压缩包里是 Swift 包源码（23 个 Swift 文件）、237 项 XCTest 套件（12 个测试文件）、`Examples/VoiceSessionDemo`（8 个 Swift 源文件，自带 Xcode 工程）、中英文 README、`CHANGELOG.md` 与商业授权。本仓库展示的是 README、架构图与截图 —— 没有源码。

**拿到的是什么授权？能用在客户项目里吗？**
商业授权，一次买断：可用于不限数量的自营 App 或为客户构建的 App，可修改并以编译后的闭源 App 发布；不得转售或再分发源码。完整条款见 `LICENSE.md`。

**退款、支付方式和全家桶怎么算？**
30 天退款保证 —— 回复 Gumroad 收据即可退款。Gumroad 结账目前仅支持银行卡付款，结账页不提供 PayPal。也可以看 [Swift/UIKit 10-in-1 全家桶](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit-bundle)：十款一起 **$19.90**（单买合计 $29.00，立省 $9.10 / 31% · 2,133 项测试：2,130 通过、3 跳过、0 失败、0 警告 · 30 天退款）。

## 获取

完整源码、测试套件与演示 App 在 Gumroad 上，一次买断，商业授权：

**[VoiceSessionKit for iOS — Real-Time Voice Session Engine + UIKit](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit)** —— **$2.90**

商业授权，30 天退款保证。

## 同系列套件

十款 UIKit 套件同一套规则：纯 Swift、不用 SwiftUI、零第三方依赖，每个数字都由真实 Apple 工具链上的 `XCTMetric` 实测；Gumroad 各 `$2.90`，前三款另有 Codester `$15`：

| 套件 | 是什么 | 购买 |
|---|---|---|
| **AsyncFeedKit** | 后台 CoreText 排版、ImageIO 降采样与单飞解码池，让信息流不卡顿。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) · [Codester](https://www.codester.com/items/78752/) |
| **TokenFlightKit** | 一个 actor 掌管 token、刷新航班与钥匙串，一百个并发 `401` 只换一次 token。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) · [Codester](https://www.codester.com/items/78753/) |
| **StreamTextKit** | 面向逐 token AI 文本的 TextKit 2 增量排版：一个块重解析、一次写进文本存储。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) · [Codester](https://www.codester.com/items/79097/) |
| **SyncQueueKit** | 离线优先的 iOS REST 写入队列：WAL 持久化、幂等重放、合并、退避与 409 冲突处理。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) |
| **VoiceSessionKit**（本套件） | iOS 实时语音会话引擎：会话状态机、打断策略、零分配 PCM 环形缓冲、vDSP 频谱、能量 VAD 与 UIKit 控件。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) |
| **ResumableUploadKit** | 经得起断网与 App 被杀的大文件断点续传：actor 协调器拒绝陈旧结果、流式分片 SHA-256/MD5/CRC-32、自适应分片、双槽位防崩溃清单与 UIKit 进度中心。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) |
| **SheetPhysicsKit** | 物理驱动的底部弹窗：闭式解弹簧、带精确反解的橡皮筋、UIScrollView 同款投影与 `snapBias`、带 generation 令牌的状态机、嵌套滚动仲裁器、键盘 + intrinsic 档位、Reduce Motion / VoiceOver 与纯 UIKit 转场层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) |
| **AgendaGridKit** | 扛得住夏令时、重叠与真实拖拽的日历时间轴：显式 Calendar 时间轴（23 h / 25 h 日）、带列宽扩展的重叠簇、带 `+N more` 的全天横幅、O(log N + K) 区间索引、吸附策略、generation 令牌异步提交 + 撤销/重做、可回收的可访问 UIKit 层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-agenda-grid-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) |
| **TileCropKit** | 大图分片：EXIF 感知金字塔 + 缩放滞回、旋转视口 SAT 分片选择、带字节上限 LRU 与 generation 令牌的 actor 解码池、闭式内接裁剪几何、拖动合并撤销、分条带 PNG/JPEG/HEIC 导出与纯 UIKit 裁剪层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) |
| **BiometricLockKit** | 像系统那样锁住 App：Face ID / Touch ID 与录入变更检测、加盐 150,000 轮 PBKDF2 PIN 与常数时间比对、无视改时钟的退避限制器、generation 令牌锁状态、切后台隐私遮罩与可访问的纯 UIKit 锁屏（200 项测试、0 警告）。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-biometric-lock-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit) |

> **想要全部 10 款？** 直接入手 **[Swift/UIKit 10-in-1 全家桶 — US$19.90](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-voice-session-kit-bundle)**（单买合计 $29.00，立省 $9.10 / 31% · 2,133 项测试、0 失败、0 警告 · 30 天退款）。

## 授权

商业授权，一次买断，详见 [`LICENSE.md`](LICENSE.md)。非开源，禁止再分发源码。
