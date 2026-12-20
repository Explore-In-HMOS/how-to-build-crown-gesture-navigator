# How To Build Crown Gesture Navigator

HarmonyOS smart watch codelab that drives a simulated music player with five ArkUI gesture inputs: digital crown rotation (`onDigitalCrown`) changes the volume through an off-screen `AVVolumePanel`, a two-finger `RotationGesture` skips tracks, a long-press then drag sequence (`GestureGroup(GestureMode.Sequence, ...)`) toggles shuffle, and a double tap followed by a swipe toggles repeat. Gestures are bound to specific zones and interpreted by small handler classes. The playlist and progress are mock data; no audio is played. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page, `@Observed` view model in `@State` |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`) |
| Kits | ArkUI (crown and gesture APIs), Audio Kit (`AVVolumePanel`), Crypto Architecture Kit (`cryptoFramework.createRandom` for shuffle), Ability Kit, Basic Services Kit |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_build_crown_gesture_navigator` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Player UI; crown handler on a focusable `Progress`, gesture zones, overlay toast |
| `entry/src/main/ets/viewmodel/PlayerViewModel.ets` | Track index, play/progress timer, volume (0-100) from crown degrees, shuffle/repeat, overlay and volume bar timers |
| `entry/src/main/ets/utils/RotationHandler.ets` | Two-finger rotation: 25° dead zone, 80° threshold, 800 ms cooldown |
| `entry/src/main/ets/utils/CombinedGestureHandler.ets` | Long-press-then-pan for shuffle; double tap (≤ 300 ms) then pan within 600 ms for repeat |
| `entry/src/main/ets/model/PlayerData.ets` | `PLAYLIST` mock tracks (title, artist, duration, colors) and `formatDuration` |
| `entry/src/main/ets/model/TrackDirection.ets`, `CombinedAction.ets` | Enums |

## How the gestures work

- `onDigitalCrown` only fires on a focused component: the `Progress` bar carries `focusable(true)`, `focusOnTouch(true)` and `defaultFocus(true)`. Keep that if you move the crown handler.
- The shuffle sequence uses `priorityGesture` so it wins over the zone's tap and pan gestures; the repeat combo is plain `.gesture` handlers coordinated by timestamps in `CombinedGestureHandler`.
- `AVVolumePanel` is placed at `-9999, -9999` so the system volume follows `vm.volume` without showing the panel; the app draws its own capsule bar.
- Crown rotation does not work on the emulator; test it on a watch.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Overlay texts come from `string.json` through `resourceManager.getStringSync`; add new ones there.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
