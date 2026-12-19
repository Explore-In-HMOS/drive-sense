# Drive Sense

HarmonyOS smart watch app that scores a driving session from motion sensors. "Start Driving" starts a continuous background task, subscribes to the accelerometer and gyroscope and evaluates the latest values every 5 seconds: a total acceleration above 15 counts as harsh braking, gyroscope Y above 2 rad/s as a sharp turn, a Z jump from below 1 to above 5 as stop-and-go, each with a one-second on-screen alert. "Stop Driving" stores the summary in a relational store and opens a detail page; a history page lists past drives with swipe-to-delete. A Lottie animation plays on the splash screen. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch); also declares phone, `deviceTypes: ["phone", "wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with a `navDestination` builder in `SplashPage` |
| SDK | HarmonyOS 5.0.1(13), compatible (`build-profile.json5`) |
| Kits | Sensor Service Kit (`sensor.on` ACCELEROMETER, GYROSCOPE), Background Tasks Kit (`backgroundTaskManager`, `DATA_TRANSFER` mode), Ability Kit (`wantAgent`), ArkData (`relationalStore`) |
| Permissions | `ohos.permission.ACCELEROMETER`, `ohos.permission.GYROSCOPE`, `ohos.permission.KEEP_BACKGROUND_RUNNING`; `EntryAbility` declares `backgroundModes: ["dataTransfer"]` |
| Third-party packages | `@ohos/lottie` ^2.0.0 (`entry/oh-package.json5`) |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/SplashPage.ets` | Entry page: provides `NavPathStack`, plays the Lottie splash for 5 s, maps route names to builders |
| `entry/src/main/ets/pages/Index.ets` | Start/stop button, sensor subscriptions, 5 s scoring timer, background task |
| `entry/src/main/ets/pages/DetailPage.ets` | Summary of the finished drive, buttons to Index and History |
| `entry/src/main/ets/pages/HistoryPage.ets` | Stored drives, newest first, `swipeAction` delete |
| `entry/src/main/ets/animation/LottieAnimation.ets` | Canvas wrapper around `lottie.loadAnimation` |
| `entry/src/main/resources/rawfile/driving_center.json` | Lottie splash animation |
| `entry/src/main/ets/service/Rdb.ets`, `HistoryTable.ets` | Callback-based RDB wrapper and drive summary table |
| `entry/src/main/ets/util/CommonConstantsDb.ets` | Store `favorites.db`, table `driveSummaryTable` schema |
| `entry/src/main/ets/viewmodel/DriveSummaryViewModel.ets` | Load, add, delete summaries |
| `entry/src/main/ets/util/ConstantUI.ets`, `Logger.ets` | UI constants, hilog wrapper |

## Data and scoring

- `DriveSummary`: `brakeCount`, `turnCount`, `stopGoCount`, `avgAccel` (string, 2 decimals), `badScore` (+10 per brake, +5 per turn).
- Thresholds and the 5 s interval are literals in `startScoreTimer` in `Index.ets`; sensors are sampled every 10 ms (`interval: 10_000_000` ns) but only the last value is scored.
- `Rdb.getRdbStore` needs `setContext()` first and returns without calling back when no context is set; nothing in the app calls `setContext`, so check this before relying on history.
- The "View history" text on `Index` has no click handler; History is reached from `DetailPage`.
- Sensors and the background task are stopped in `stopDrive` and in `aboutToDisappear`.

## Build and run

1. Open the repository root in DevEco Studio 5.0.1 or later (the README names 5.1.0.260); the first sync runs `ohpm install` for `@ohos/lottie`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch; sensor data needs a real device. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Unsubscribe sensors and stop the background task whenever a drive ends or the page goes away.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
