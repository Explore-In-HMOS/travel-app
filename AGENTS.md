# travel-app

HarmonyOS smart watch app that lists nearby museums (3) and restaurants (5) with a distance and a description, on round-screen `ArcList` menus under a clock header. All venue data and photos are hard-coded in the view models and `media/` resources; there is no network, location or hotel data. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` + `NavPathStack` with a `navDestination` builder, view models with `@ObservedV2`/`@Trace` |
| SDK | HarmonyOS 5.1.0(18), compatible only (no `targetSdkVersion` in `build-profile.json5`) |
| Kits | ArkUI (`ArcList`, `ArcListItem`, `ComponentContent`, `TextClock`), ArkTS (`util.generateRandomUUID`), Ability Kit, Performance Analysis Kit, Core File Kit (backup ability only) |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

Sources are under `entry/src/main/ets/`.

| Path | Role |
|---|---|
| `ui/pages/Index.ets` | Entry page (`loadContent('ui/pages/Index')`): "Around Me" menu with Museums and Restaurants, hosts `Navigation` and the `PagesMap` builder |
| `ui/pages/Museums.ets`, `ui/pages/Restaurants.ets` | `NavDestination` lists built from `SingleMenuItem` |
| `ui/pages/MuseumDetailPage.ets`, `ui/pages/RestaurantDetailPage.ets` | Image plus description; read the item from `RouteService.instance().argument` |
| `ui/viewmodels/*ViewModel.ets` | Hard-coded `CategoryItemModel` lists (title, route, media name, distance, description) |
| `ui/widgets/SingleMenuItem.ets` | Row button; `pushPathByName(item.navigationUrl, item)` |
| `ui/widgets/AppBar.ets` | `TextClock` header with a fixed `timeZoneOffset` of -2 |
| `core/models/CategoryItemModel.ets` | Item model, random UUID as `id` |
| `core/services/RouteService.ets`, `BaseViewModel.ets` | Singleton with a route stack and `argument` |
| `core/constants/NumberCons.ets` | `watchSize` (466px) used as the list border radius |
| `entry/src/main/resources/base/media/` | Venue photos and menu icons referenced by name (`app.media.<name>`) |

## How navigation works

- `Index` matches destination names in `PagesMap`: `Museums`, `Restaurants`, `MuseumDetailPage`, `SingleMenuItem`. `RestaurantDetailPage` is not mapped.
- List items push `navigationUrl`, which holds paths like `ui/pages/MuseumDetailPage`, not the `PagesMap` names, and nothing sets `RouteService.argument`. Opening a detail page needs both fixed together.
- `main_pages.json` lists `ui/pages/Index` and `ui/pages/RestaurantDetailPage`; `RestaurantDetailPage` has no `@Entry`.
- The clock header ignores the device time zone (`timeZoneOffset = -2`).

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later (README: 5.1.0.849); the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- New venues need a `CategoryItemModel` entry and a matching image in `resources/base/media/`.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) 2025 Explore-In-HMOS`.
