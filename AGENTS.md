# Lynk Puzzle Game

Smart wearable (HarmonyOS watch) puzzle game: the player drags one or two cursors across a grid to draw paths, and a level is complete when every node is filled. Node types include plain, two colored (each only for its own path), a two-pass common node and walls. Ten levels ship as JSON; progress, the highest reached level and the sound setting are saved in Preferences. The board is drawn with a `RenderNode` and ArkGraphics 2D, moves play SoundPool effects, and a completed level shows a Lottie confetti animation. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model; `Navigation` in `Index.ets` with `GamePage` and `InfoScreen` routes |
| SDK | Target HarmonyOS 6.0.1(21), compatible 5.1.0(18) (`build-profile.json5`) |
| Bundle | `com.hmosdemos.wearable.lynk_puzzle_game` |
| Kits | ArkGraphics 2D (`drawing`, `common2D`), ArkUI (`NodeController`, `RenderNode`), Media Kit (`SoundPool`), Audio Kit, ArkData Preferences (`@ohos.data.preferences`), Localization (`resourceManager` raw files) |
| Third-party | `@ohos/lottie` ^2.0.25 (root `oh-package.json5`) |
| Permissions | None |
| Tested on | Huawei Watch 5, DevEco Studio Simulator |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Start screen and `Navigation` route builder |
| `entry/src/main/ets/pages/GamePage.ets` | Level header (prev/next limited by `reachedMaxLevel`), replay, sound toggle, info, completion overlay; Preferences store `gameData` (`level`, `reachedMaxLevel`); `maxLevel = 10` |
| `entry/src/main/ets/pages/InfoScreen.ets` | How to play |
| `entry/src/main/ets/core/Game.ets` | Game state: `ItemType` (Wall, Node, Node1, Node2, CommonNode, Empty), paths, move/undo, win check, node colors and radii |
| `entry/src/main/ets/components/GameCanvas.ets` | `RenderNode` drawing and touch handling, loads `level<n>.json` |
| `entry/src/main/ets/components/ConfettiLottie.ets` | Lottie confetti on completion |
| `entry/src/main/ets/utils/ResourceUtils.ets`, `GlobalContext.ets` | Raw file reading, app context holder |
| `entry/src/main/resources/rawfile/level1.json` .. `level10.json` | Levels |
| `entry/src/main/resources/rawfile/*.mp3`, `confetti.json` | Sound effects and Lottie animation |

## Level format

```json
{ "grid": "rect", "size": [w, h], "cursors": [[x, y], [x, y]], "nodes": [[...], ...] }
```

`size` is the grid size; `nodes` holds `ItemType` values row by row (`nodes[y][x]`) (0 wall, 1 node, 2 node1, 3 node2, 4 common node, 5 empty); `cursors` are the path start points. To add a level, add `level<n+1>.json` and raise `maxLevel` in `GamePage.ets`.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install` (pulls `@ohos/lottie`).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use automatic signing or a manual profile with the watch UDID.
3. Build: `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Release the `SoundPool` and Lottie animation when the page goes away.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
