# How To Manage Global Data During Navigation

HarmonyOS smart watch codelab on when to commit shared data during `Navigation` transitions. Going back from page B to page A shows A before B is torn down, so a value B saves in `aboutToDisappear` reaches A too late. The same "edit daily step goal" flow (Dashboard, Edit Goal, Confirm) is built four ways: broken on purpose (plain global written in `aboutToDisappear`), AppStorage set before `pop()`, `pop(result)`/`popToName(name, result)` with `onPop`, and a `RouteManager` singleton that commits, notifies listeners, then pops. A lifecycle log records every callback in firing order and flags stale reads; an `ArcList` home menu, a comparison page and the digital crown complete the UI. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), round screen, `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, one root `Navigation` with a `routerMap` |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | ArkUI (`Navigation`, `NavPathStack`, `ArcList`, `onDigitalCrown`), Ability Kit (`errorManager`), Performance Analysis Kit (`hilog`) |
| Permissions | None |
| Tests | Local unit tests (`entry/src/test/RouteCore.test.ets`) and UI tests (`entry/src/ohosTest/ets/test/NavSyncFlow.test.ets`) with `@ohos/hypium` and Test Kit |
| Tested on | Huawei Watch 5, wearable emulator API 21 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Root `Navigation` on `RouteManager.get().stack`, seeds `StorageKeys.GOAL`, installs the interception |
| `entry/src/main/ets/common/Constants.ets` | Route names, storage keys, `GoalConfig`, palette, ArcList layout |
| `entry/src/main/ets/common/RouteCore.ets` | Testable commit-then-navigate logic over a `StackLike` |
| `entry/src/main/ets/common/RouteManager.ets` | Singleton over `NavPathStack`, `setInterception` logging of every transition |
| `entry/src/main/ets/common/GoalStore.ets` | Plain global used only by the broken approach |
| `entry/src/main/ets/common/LifecycleLogger.ets` | Ordered lifecycle log (hilog tag `NavSync`), marks stale reads |
| `entry/src/main/ets/common/AppLog.ets` | App health log, hilog domain `0x0A11`, tag `NavSyncApp` |
| `entry/src/main/ets/approaches/{broken,appstorage,popresult,routemgr}/` | Dashboard, EditGoal and Confirm pages of each approach (suffixes `Broken`, `AS`, `PR`, `RM`) |
| `entry/src/main/ets/views/` | `HomePage` (ArcList menu), `LogPage`, `ComparePage`, shared components in `components/` |
| `entry/src/main/resources/base/profile/route_map.json` | Route name to page file and builder for every page above |

## The rule this sample teaches

- Commit data before `pop()`, `popToName()` or `replacePath()`. Never publish results from the closing page's `aboutToDisappear` or `onDisAppear`.
- The broken approach is wrong on purpose and its UI test asserts the stale value; do not "fix" it.
- A new page needs a builder function, an entry in `route_map.json` and a route name in `Constants.ets`.
- Keep `RouteCore` free of ArkUI types so the local unit tests keep running without a device.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a round watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable). Follow logs with `hdc shell hilog -T NavSyncApp`.
5. Tests need `@ohos/hypium` in the root `oh-package.json5` `devDependencies`, which is currently empty.

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
