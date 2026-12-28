# 1World-Dashboard Theme Creator Guide (`apiVersion: 1`)

Everything you need to design, test, and distribute external **Theme DLC Packs** for **1World-Dashboard `v3.0.0+`** — using transparent PNG art, pure JSON vector primitives, or a hybrid of both.

---

## 1. Pack Folder Layout

Every Theme DLC Pack lives inside its own subfolder under `plugins\1World-Dashboard-Themes\`:

```text
plugins\
  1World-Dashboard.asi
  1World-Dashboard-Themes\
    MyCustomPack\
      pack.json                  <-- Required pack manifest
      themes\
        retro_neon.json          <-- One JSON file per theme (recommended)
        vintage_wood.json
      assets\
        dial_face.png            <-- Optional transparent 32-bit PNG sprites
        needle.png
```

> [!IMPORTANT]
> **Security & Portability Rules:**
> - All asset and theme paths MUST be relative to your pack folder (e.g. `"assets/dial_face.png"`). Absolute paths, drive letters (`C:`), and parent traversal (`..`) are rejected automatically.
> - Pack and theme `id` values may contain only lowercase letters `a-z`, digits `0-9`, underscores `_`, and hyphens `-` (max 48 characters). `"core"` is reserved for built-in themes.
> - Both `// line comments` and `/* block comments */` (plus trailing commas) are supported in all JSON files!

---

## 2. Manifest Format (`pack.json`)

```json
{
  "apiVersion": 1,
  "id": "my_custom_pack",
  "name": "My Custom Pack",
  "author": "YourName",
  "version": "1.0.0",
  "fallbackTheme": "Default",
  "themes": [
    "themes/retro_neon.json",
    "themes/vintage_wood.json"
  ]
}
```

| Field | Required | Description |
| :--- | :---: | :--- |
| `apiVersion` | Yes | Must be `1`. |
| `id` | Yes | Unique pack identifier (used in saved `.ini` keys as `"pack_id:theme_id"`). Never change this after release or players' saved layouts will reset to Core. |
| `name` | Yes | Display name shown in the `Theme Pack` menu and `[P] PACK` editor chip (trimmed to 26 chars). |
| `author` | No | Pack creator name. |
| `version` | No | Pack version string (e.g. `"1.0.0"`). |
| `fallbackTheme` | No | Built-in Core theme used for any widget or domain your pack chooses not to define (`Default`, `Coastline`, `StreetScene`, `BauhausGT`, `Phosphor84`, `Autobahn`, `Corsa`, `Cyber86`, `NordicGlass`, `Rustbelt`, `RetroChrome`, `ApexF1`, `Outback`, `TacticalMIL`, `Tokyo88`). |
| `themes` | Yes | Array of relative `.json` file paths (or inline theme objects). |

---

## 3. Theme File Structure (`themes/*.json`)

```json
{
  "id": "retro_neon",
  "name": "Retro Neon",
  "swatch": "#5AE8FF",
  "fallbackTheme": "Coastline",
  "palette": {
    "cyan": "#5AE8FF",
    "bgTop": "#EC0C1628",
    "bgBot": "#F4060B16"
  },
  "widgets": {
    "land_w0_analog": {
      "width": 320,
      "height": 300,
      "circularAnalog": true,
      "layers": [ ... ]
    }
  }
}
```

- **`swatch`:** Accent dot color displayed next to your theme name in the Quick Menu & Layout Editor.
- **`fallbackTheme`:** Optional per-theme override of the pack's `fallbackTheme`. **Partial packs are 100% supported!** If you only want to skin Land Speedo + GPS Nav Bar, leave Sea/Air/Heli/Train omitted and `1World-Dashboard` seamlessly renders your `fallbackTheme` for those widgets.
- **`palette`:** Reusable named colors referenced anywhere in layers with a `$` prefix (e.g. `"$cyan"`).
- **Color Formats:**
  - `"#RRGGBB"` (opaque)
  - `"#AARRGGBB"` (with alpha — e.g. `"#E8141822"`)
  - `[R, G, B]` or `[A, R, G, B]` integer arrays (`0–255`)
  - `"$paletteKey"` referencing your theme's `palette` dictionary

---

## 4. Widget Keys & Recommended Canvas Sizes

Every widget key follows `<domain>_w<index>_<analog|digital>` (plus two dedicated EV keys: `land_ev_analog` and `land_ev_digital`).

### Land & Sea (Full Key List)

| Domain | Index & Role | Analog Key | Digital Key | Typical Canvas (W × H) |
| :--- | :--- | :--- | :--- | :--- |
| **Land (Petrol)** | `0` Primary Speedo | `land_w0_analog` | `land_w0_digital` | `320×300` / `360×180` |
| **Land (EV)** | `0` EV Power / SOC | `land_ev_analog` | `land_ev_digital` | `320×300` / `360×180` |
| **Land** | `1` Dash Warnings | `land_w1_analog` | `land_w1_digital` | `260×54` |
| **Land** | `2` Perf & Trip | `land_w2_analog` | `land_w2_digital` | `268×104` |
| **Land** | `3` Infotainment | `land_w3_analog` | `land_w3_digital` | `320×44` |
| **Land** | `4` GPS Nav Bar | `land_w4_analog` | `land_w4_digital` | `360×76` |
| **Sea** | `0` Marine Speed | `sea_w0_analog` | `sea_w0_digital` | `320×290` / `356×180` |
| **Sea** | `1` Marine Compass | `sea_w1_analog` | `sea_w1_digital` | `220×220` / `280×110` |
| **Sea** | `2` Depth Sounder | `sea_w2_analog` | `sea_w2_digital` | `264×144` |
| **Sea** | `3` Marine Status | `sea_w3_analog` | `sea_w3_digital` | `240×54` |
| **Sea** | `4` Infotainment | `sea_w4_analog` | `sea_w4_digital` | `320×44` |

### Planes, Helicopters, Motorcycles, Commercial, Emergency & Trains

Use `<prefix>_w<index>_analog` and `<prefix>_w<index>_digital` (for example: `helicopter_w0_analog`, `helicopter_w1_digital`, `train_w0_analog`):

| Domain | Prefix | Indices | Widget Roles |
| :--- | :--- | :---: | :--- |
| **Planes** | `air` | `0–5` | `w0` Airspeed, `w1` Attitude, `w2` Altimeter/VSI, `w3` Compass, `w4` Systems, `w5` Infotainment |
| **Helicopters** | `helicopter` | `0–5` | `w0` Torque/NR, `w1` Hover Scope, `w2` Alt/VSI, `w3` Compass, `w4` Caution, `w5` Infotainment |
| **Motorcycles** | `motorcycle` | `0–5` | `w0` Speedo, `w1` Lean Angle, `w2` Warnings, `w3` Perf/Trip, `w4` GPS Nav, `w5` Infotainment |
| **Commercial** | `commercial` | `0–5` | `w0` Speed/Air PSI, `w1` Hitch & Grade, `w2` Warnings, `w3` Perf/Trip, `w4` GPS Nav, `w5` Infotainment |
| **Emergency** | `emergency` | `0–5` | `w0` Pursuit Speedo, `w1` Code 2/3 & Make Way, `w2` Warnings, `w3` Perf/Trip, `w4` GPS Nav, `w5` Infotainment |
| **Trains** | `train` | `0–3` | `w0` Loco Speed/Air, `w1` Consist & Grade, `w2` Cab Annunciator, `w3` Infotainment |

Set `"circularAnalog": true` on circular dial widgets so the Layout Editor preserves a strict 1:1 aspect ratio when snapping to the 128×72 grid.

### Automatic Shared-Widget Resolution (Zero Copy-Paste!)
Several shared widgets automatically inherit from your canonical Land/Air definitions (or dedicated `shared_*` keys) unless you define a domain-specific override:
- **Infotainment Bar** (all 8 domains): looks up exact domain key -> `shared_infotainment_<analog|digital>` -> `land_w3_<analog|digital>`
- **GPS Nav Bar** (Land, Motorcycles, Commercial, Emergency): looks up exact key -> `shared_gps_<analog|digital>` -> `land_w4_<analog|digital>`
- **Speed Limit & Perf** (Land, Motorcycles, Commercial, Emergency): looks up exact key -> `shared_perf_<analog|digital>` -> `land_w2_<analog|digital>`
- **Altimeter & VSI / Air Compass** (Planes & Helicopters): looks up exact key -> `shared_altvsi_<...>` / `shared_aircompass_<...>` -> `air_w2_<...>` / `air_w3_<...>`

---

## 5. The 18 Layer Primitives

Layers render bottom-to-top in array order. Every layer supports optional `"showIf"`, `"hideIf"`, and `"scaleOpacity"` (`true` = scales alpha with the player's `20%–100%` Opacity slider; `false` = stays crisp & readable at low opacity!).

| `type` | Purpose & Key Properties |
| :--- | :--- |
| **`image`** | Draws a transparent PNG (`src`, `x`, `y`, `w`, `h`).<br>• **Opacity scaling:** `"scaleOpacity": true` (default) uses a GDI+ `ColorMatrix` so dial backs fade smoothly with the player's Opacity slider; set `"scaleOpacity": false` on needles/fills.<br>• **Rotating needle PNG:** Set `bind`, `pivotX`, `pivotY`, `startDeg`, `sweepDeg` (draw your needle pointing right `+X` = `0°`).<br>• **Sliding bar PNG:** Set `bind` and `clipMode`: `"leftToRight"`, `"rightToLeft"`, `"bottomToTop"`, `"topToBottom"`, or `"centerBiDir"`. |
| **`rect`** | Solid or vertical-gradient (`bgTop`/`bgBot`) rectangle with optional `borderW` / `borderCol`. |
| **`roundedRect`** | Rounded rectangle (`x`, `y`, `w`, `h`, `cornerR`, `bgTop`/`bgBot` or `color`, `borderW`/`borderCol`). |
| **`chamferRect`** | 45° chamfered/octagonal cockpit panel (`x`, `y`, `w`, `h`, `chamfer`, `bgTop`/`bgBot`, `borderW`/`borderCol`). |
| **`circle`** | Filled radial-gradient (`bgTop` center -> `bgBot` edge) or solid circle (`cx`, `cy`, `r`, `borderW`, `borderCol`). |
| **`ring`** | Stroked circular ring (`cx`, `cy`, `r`, `thickness`, `borderCol`). |
| **`arc`** | Live swept arc (`cx`, `cy`, `r`, `startDeg`, `sweepDeg`, `thickness`, `bind`, `roundCap`, `centerZero`, `color`, `negCol`, `trackCol`, threshold colors). |
| **`segmentedArc`** | Discrete block arc (`segments`, `gapDeg`, `color`, `color2`, `color3`, `trackCol`). |
| **`bar`** | Horizontal or vertical (`vertical: true`) linear bar; supports `centerZero: true` (for EV regen/power or road grade). |
| **`segmentedBar`** | Discrete segmented linear bar (`segments`, `gapDeg`, `vertical`, `color`, `color2`, `color3`). |
| **`needle`** | Vector tapered gauge needle (`cx`, `cy`, `r`, `rInner`, `startDeg`, `sweepDeg`, `thickness`, `bind`, `color`, `hubR`, `hubCol`). |
| **`ticks`** | Radial gauge ticks & labels (`cx`, `cy`, `r`, `startDeg`, `sweepDeg`, `majorSteps`, `minorSteps`, `minVal`, `maxVal` or `"autoSpeed"`, `drawLabels`, `font`, `fontSize`). |
| **`text`** | Token-formatted text (`x`, `y`, `text`, `font`, `fontSize`, `bold`, `italic`, `shadow`, `align`: `"left"`/`"center"`/`"right"`, optional `bind` + threshold colors). |
| **`sevenSeg`** | Classic slanted 7-segment digital readout (`x`, `y`, `fontSize`, `skew`, `text`, `color`). |
| **`ledRow`** | Horizontal row of RPM / shift indicator LEDs (`x`, `y`, `w`, `segments`, `r`, `bind`, `color`, `color2`, `color3`, `trackCol`). |
| **`marquee`** | Auto-scrolling clipped text box (`x`, `y`, `w`, `h`, `text`, `font`, `fontSize`, `align`) — ideal for long `{radio}` station names! |
| **`icon`** | Built-in vector telltale icon (`icon`, `cx`, `cy`, `r`, `color`). See Section 8. |
| **`domainGraphic`** | Built-in live domain visual (`graphic`, `cx`, `cy`, `w`, `h`, `r`, `color`, `color2`). See Section 8. |

### Threshold Color Overrides
Any bound layer (`arc`, `bar`, `text`, `sevenSeg`, `icon`, etc.) can automatically switch color using:
- `warnBelow`, `alertBelow` (e.g. fuel or battery low -> `warnCol` / `alertCol`)
- `warnAbove`, `alertAbove` (e.g. high RPM redline -> `warnCol` / `alertCol`)

---

## 6. Scalar Telemetry Bindings (`bind`)

| Binding | Range / Meaning |
| :--- | :--- |
| `speedFrac`, `speedDisplay` | Normalized `0..1` speed vs. auto-fitted vehicle dial max, or raw display speed |
| `rpmFrac`, `rpm` | Normalized `0..1` RPM, or raw integer RPM |
| `fuelFrac`, `engineFrac`, `bodyFrac`, `nitroFrac` | `0..1` fuel level, engine health, body integrity, nitrous level |
| `throttleFrac`, `brakeFrac` | `0..1` gas & brake pedal inputs |
| `evPowerFrac`, `evPowerPosFrac`, `evRegenFrac`, `evBatteryFrac` | Signed `-1..+1` EV kW power/regen, positive power `0..1`, regen `0..1`, battery SOC `0..1` |
| `headingFrac`, `headingDeg`, `pitchFrac`, `pitchDeg`, `rollFrac`, `rollDeg` | Compass heading, pitch, roll / motorcycle lean |
| `latGFrac`, `lonGFrac` | Signed `-1..+1` lateral & longitudinal G-force (±1.5G) |
| `waterDepthFrac`, `swellFrac`, `windFrac` | `0..1` water depth (0–40m), wave swell height, wind speed |
| `altFrac`, `heliRotorFrac`, `heliTailFrac`, `heliTorqueFrac`, `vsiFrac` | Aviation altitude, helicopter main/tail rotor, collective torque, vertical speed |
| `commGradeFrac`, `airBrakePsiFrac` | Commercial signed road grade, air brake tank PSI |
| `trainTargetFrac`, `trainBrakePsiFrac`, `trainNotchFrac`, `trainGradeFrac` | Train target speed, brake pipe PSI, throttle notch, rail grade |
| `apModeFrac` | Autopilot mode (`0.25` Calm .. `1.0` Extreme) |

---

## 7. Text `{tokens}` & Visibility Conditions (`showIf` / `hideIf`)

### Text `{tokens}`
- **Core Driving:** `{speed}`, `{speed3}` (zero-padded 3 digits), `{speed1}`, `{speedUnit}` (`KM/H`/`MPH`/`KTS`), `{rpm}`, `{rpmK}`, `{gear}`, `{fuelPct}`, `{engPct}`, `{bodyPct}`, `{nitroPct}`, `{thrPct}`, `{brkPct}`
- **EV:** `{evKw}`, `{evSocPct}`, `{evDrive}` (`P`/`R`/`N`/`D`)
- **Shared / Perf / Info:** `{heading}`, `{cardinal}`, `{clock}`, `{temp}`, `{weather}`, `{wind}`, `{swell}`, `{radio}`, `{speedLimit}`, `{trip}`, `{latG}`, `{lonG}`, `{slip}`, `{roll}`, `{pitch}`
- **GPS & Autopilot:** `{gpsAction}`, `{gpsTurnDist}`, `{gpsDist}`, `{apMode}` (`CALM`/`NORM`/`FAST`/`EXTR`), `{apState}` (`STBY`/`ACTIVE`/`CRUISE`), `{apPace}`
- **Sea / Air / Heli:** `{depth}`, `{anchorState}`, `{alt}`, `{agl}`, `{vsi}`, `{gearState}`, `{heliNr}`, `{heliTrq}`, `{heliTailPct}`
- **Moto / Commercial / Emergency / Train:** `{leanDeg}`, `{peakLeanL}`, `{peakLeanR}`, `{gradePct}`, `{hitchState}`, `{airPsi}`, `{peakSpeed}`, `{sirenState}`, `{yielded}`, `{halted}`, `{trainNotch}`, `{trainPsi}`, `{trainTgt}`, `{trainRev}`, `{trainCars}`, `{trainGrade}`, `{trainSignal}`

### Boolean Conditions (`showIf` / `hideIf`)
`roadApEnabled`, `roadApActive`, `roadApStandby`, `roadApFreeCruise`, `gpsActive`, `gpsNoRoute`, `gpsIsPitStop`, `nitroFitted`, `nitroActive`, `handbrake`, `headlightsOn`, `highBeam`, `doorsLocked`, `doorAjar`, `tyreBurst`, `lowFuel`, `lowEngine`, `redline`, `overSpeed`, `sirenActive`, `emgCode23Enabled`, `emgCode2`, `emgCode3`, `wheelie`, `motoFrontBurst`, `motoRearBurst`, `trailerAttached`, `trainEBrake`, `trainAtStation`, `trainWhistle`, `trainRevActive`, `evRegen`, `evReady`, `boatAnchored`, `shallowWater`, `stallWarn`, `pullUpWarn`, `gearDown`, `gearUp`, `heliMainBroken`, `heliTailBroken`, `engineRunning`, `radioOn`.

---

## 8. Built-In Icons & Domain Graphics

- **`icon` values:** `headlight`, `parkBrake`, `doorLock`, `tpms`, `gpsManeuver`, `autoCruise`, `evBattery`, `anchor`, `propeller`, `hull`, `boatTop`, `boatStern`, `motoTyreFront`, `motoTyreRear`, `wheelie`, `airTank`, `trailerHitch`, `beacon`, `threeGreenGear`.
- **`domainGraphic` values:** `tiltingBike`, `semiRig`, `consistTrain`, `makeWayHighway`, `seabedSonar`, `artificialHorizon`, `hoverScope`, `odometerDrum`, `analogClock`.

---

## 9. Live Editing & Troubleshooting

1. Launch the game and enter **Quick Menu (`PageDown`) -> `Display` -> `Preview on Foot: On`** (or sit in a vehicle).
2. Select your DLC pack & theme in `Profiles` (or press **`[P]`** and **`[T]`** in the Layout Editor).
3. Edit your JSON or save updated PNGs right in `plugins\1World-Dashboard-Themes\<YourPack>\` — PNG files are loaded into memory so Windows will never lock them.
4. Click **`System -> Reload Theme Packs`** to reload immediately!
5. If a theme does not appear, open **`plugins\1World-Dashboard.log`** and search for `ThemeDLC warning:` — it prints the exact filename, line number, and column of any JSON syntax error.
