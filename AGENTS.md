# How To Build Typography Showcase

HarmonyOS smart watch codelab that draws text with the low-level ArkGraphics2D APIs on a round screen. A specimen list opens four screens: a size ramp (`drawing.Font` + `drawing.TextBlob.makeFromString`), a weight axis from Thin to Black (`text.ParagraphBuilder` with `text.FontWeight`, plus `drawing.TypefaceArguments` `wght` variations), a glyph blob screen (one `TextBlob` redrawn with three brushes, and `TextBlob.makeFromPosText` with per-glyph positions) and a multi-style wrapped paragraph (`text.ParagraphBuilder`, `FontCollection.getGlobalInstance`). Each screen renders through a `RenderNode` inside a `NodeContainer`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `NavPathStack` (`@Provide('pathStack')`) |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkGraphics 2D (`drawing`, `text`, `common2D`), ArkUI (`NodeController`, `RenderNode`, `FrameNode`) |
| Permissions | None |
| Third-party packages | None |
| Tested on | Huawei Watch 5, DevEco Studio simulator (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host; `routeMap` maps `SpecimenId` values to the four views |
| `entry/src/main/ets/views/HomeView.ets` | Specimen list; pushes routes on the provided `pathStack` |
| `entry/src/main/ets/views/SizeView.ets`, `WeightView.ets`, `BlobView.ets`, `ParagraphView.ets` | `NavDestination` per specimen, each binding one renderer to a `SpecimenCanvas` |
| `entry/src/main/ets/components/SpecimenCanvas.ets` | `NodeController` + `RenderNode` drawing surface; calls the renderer with the canvas and pixel size |
| `entry/src/main/ets/services/SizeRenderer.ets` | Size ramp |
| `entry/src/main/ets/services/WeightRenderer.ets` | Weight axis via paragraphs, `wght` variation footprint |
| `entry/src/main/ets/services/BlobRenderer.ets` | Blob reuse and `makeFromPosText` |
| `entry/src/main/ets/services/ParagraphRenderer.ets` | Multi-style paragraph layout |
| `entry/src/main/ets/services/RendererUtils.ets` | Brush, ARGB color, background fill, centered blob, default typeface helpers |
| `entry/src/main/ets/constants/SpecimenConfig.ets` | Specimen list, sample strings, ARGB palette |
| `entry/src/main/ets/model/Specimen.ets` | `SpecimenId` enum (also the route names) and `SpecimenItem` |

## How rendering works

- A renderer is a plain function `(canvas, widthPx, heightPx) => void`. Add a specimen by writing a renderer, a view that binds it, a `SpecimenId` value, a `routeMap` branch and an entry in `SPECIMENS`.
- Renderers get pixel sizes from `DrawContext.sizeInPixel`; layout math is in pixels, not vp.
- Backgrounds are AMOLED black and layouts assume the round safe area. Weight differences depend on the system typeface: on a non-variable font the ramp renders but looks flat.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
