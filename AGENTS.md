# sportwatch-golf-gps-range-finder

Golf companion UI for SportWatch: a start page, a "Nearby Golf Clubs" list, a four-slide club info page and a nine-hole score card. The club list, club details and holes are hard-coded mock data; the app subscribes to GPS updates but does not calculate distances yet. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, `apiType: "faMode"`). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | compatible 4.0.0(10), target 5.1.0(18) (`build-profile.json5`) |
| System modules | `@system.router`, `@ohos.router`, `@ohos.geolocation` |
| Permissions | `ohos.permission.LOCATION` |
| Tested on | Huawei Watch GT 4/5/6, GT 4/5 Pro, Watch Fit 3/4, Watch D2, Watch Ultimate (supported devices listed in the README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, ability, page list, permissions |
| `entry/src/main/js/MainAbility/pages/index/` | Start page with `mascot.png`; opens `pages/clubs/clubs` |
| `entry/src/main/js/MainAbility/pages/clubs/` | Mock club list, loaded after a 1.5 s delay, and the `locationChange` subscription |
| `entry/src/main/js/MainAbility/pages/clubDetail/` | Club info in a `swiper` with four slides and page dots |
| `entry/src/main/js/MainAbility/pages/game/` | Score card: par, distance, strokes, total and score against par for 9 holes |
| `entry/src/main/syscap.json` | Adds the location system capabilities for the SportWatch build |
| `entry/src/main/resources/base/element/string.json` | Location permission reason; the page texts are hard-coded in the HML files |

## Current state of the flow

- Navigation uses `router.replace`: `index` to `clubs` to `clubDetail`. Nothing navigates to `pages/game/game`, although it is registered in `config.json`.
- `clubs.js` opens `clubDetail` without parameters, so the detail page always shows its default club (Istanbul Golf Club). `clubDetail.js` already reads a `club` object from the router parameters; the entries in `clubs.js` only have `id`, `name`, `lat` and `lon`.
- `clubs.js` stores the current position in `lat` and `long`, but nothing reads them.
- In `game.js`, call `updateComputed()` after every change to `holes` or `currentIndex`; it refreshes the current hole and totals. "Avg" is the average difference from par over holes with at least one stroke.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. The Previewer is enough for UI work. Location updates need the emulator or a watch with location available.
3. `signingConfigs` in `build-profile.json5` is empty. Configure signing locally before installing on a watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
4. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools. The repo has no automated tests.

## Conventions

- Exception to the usual lite JS setup: this project imports `@ohos.router` and `@ohos.geolocation` next to `@system.router`. Do not add `@kit.*` imports or ArkUI components.
- Pair every `geolocation.on('locationChange', ...)` with the `off` call in `onDestroy`.
- Write "SportWatch" in this repo. Keep `liteWearable` in `config.json` and the bundle name as they are: they are identifiers.
- Write "HarmonyOS" with no suffix or other spelling.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
