# AGENTS.md

AI 代理（Hermes / Claude Code 等）在本仓库工作时读这个文件。本文件是项目约定的唯一来源；
`CLAUDE.md` 只是指向这里的指针。

## Project Overview

Magic Sushi 是消消乐益智游戏（7×7 棋盘、6 种寿司、60 秒倒计时），面向 Android 8.0+。
完整可离线的单机游戏，Kotlin + Jetpack Compose。

## Build & Test Commands

```bash
cd android-app

# Debug APK
./gradlew assembleDebug
# Output: app/build/outputs/apk/debug/app-debug.apk

# Run unit tests（测试数看 XML 实测，别照抄文档里的旧数字）
./gradlew test

# Run a single test class
./gradlew test --tests "top.windyvalley.magicsushi.engine.BoardEngineTest"

# Install to connected device/emulator
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

**Requirements:** Android Studio Hedgehog (2023.1.1)+, JDK 17+, Android SDK API 34, Kotlin 1.9.22.

## Architecture

**4 层水平架构：**

```
UI (Compose Canvas + Composable)    ← 渲染 + 触摸输入
State (ViewModel + StateFlow)       ← 不可变 GameState 快照
Logic (纯 Kotlin，零 Android 依赖)  ← Board/Match/Cascade/Gravity/Score/Timer/Animation/Deadlock 各 Engine
Storage (SharedPreferences + SoundPool)
```

**硬约束：** 所有 `engine/` 类零 Android import，可单测、与 UI 无关。

**触摸输入 (ADR-001)：** `PointerInputScope` + `detectDragGestures`；支持点选交换（30% 寿司宽度阈值判定拖动）。

**渲染：** `GameCanvas.kt` 用 Canvas 直接画 7×7 棋盘；所有过渡用 Compose Animation API
（FadeOut → Fall → SpawnIn 的连锁阶段），不用 Lottie/ObjectAnimator。

**状态流：** `GameViewModel` 持有单个 `MutableStateFlow<GameState>`；每个动作产生新的不可变快照。

## Code Map

| Path | Role |
|------|------|
| `engine/Models.kt` | `Board`, `SushiTile`, `Match`, `Direction`, `MatchAxis`, `SushiType` |
| `engine/GameState.kt` | `GameState` + `GamePhase`（IDLE/PLAYING/PAUSED/GAME_OVER） |
| `engine/BoardEngine.kt` | 棋盘初始化（避开初始消除）、交换、锁定；支持注入随机种子 |
| `engine/MatchEngine.kt` | 三连检测（横纵、L/T 形） |
| `engine/CascadeEngine.kt` | 消除→下落→再消除递归（最多 20 轮） |
| `engine/GravityEngine.kt` | 列重力填充，顶部补新 |
| `engine/ScoreEngine.kt` | 基础分 + 连锁倍率 |
| `engine/TimerEngine.kt` | 倒计时，每次消除重置为 60s（ADR-004，不是 +5s 累加） |
| `engine/AnimationEngine.kt` | 生成连锁阶段的 `AnimationFrame` 序列 |
| `engine/DeadlockEngine.kt` | 死局检测与重洗 |
| `viewmodel/GameViewModel.kt` | 编排各 engine，持有 StateFlow |
| `ui/canvas/GameCanvas.kt` | 7×7 Canvas 渲染 |
| `ui/canvas/SushiTile.kt` | 触摸手势 |
| `data/PrefsRepository.kt` | 高分持久化 |
| `audio/SoundPlayer.kt` | OGG 音效（SoundPool） |

## Key Design Decisions (ADR)

- **ADR-001:** PointerInputScope + detectDragGestures
- **ADR-002:** ViewModel + StateFlow
- **ADR-003:** Compose Animation API
- **ADR-004:** 每次消除重置计时为 60s

## 本项目特有的验证约定

- debug 变体用固定种子（`BuildConfig.DEBUG` 时注入 `DEBUG_BOARD_SEED`），配合探针测试拿可行解坐标；
  release 传 null。详见 `android-device-behavior-verification` skill。
- 改 Compose 渲染层（key/tile id/动画时序）单测全绿不算完，必须装 APK 真机验证。
- 批量修完 bug 先报已测/未测路径，未测项列清单供真机勾选。

## Gradle Notes

- `settings.gradle.kts` 用 Aliyun 镜像（dl.google.com 可能不通）
- AGP 8.7.3、Kotlin 1.9.22、Compose BOM 2024.02.00；JVM target 17，minSdk 26，targetSdk 34
- 发版验证（wrapper、测试数核对、签名、清理）见 `android-release-verification` skill
