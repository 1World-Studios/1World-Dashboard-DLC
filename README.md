# 1World-Dashboard — Official Theme DLC Starter Pack & Creator SDK

Official companion repository for **[1World-Dashboard](https://github.com/1World-Studios/1World-Dashboard) (`v3.0.0+`)** — containing the install-ready **Starter DLC Pack** (`Luxury Brass` + `Holo Vector`) and the complete **Theme Creator Guide** for designing your own custom PNG and vector dashboard packs without writing a single line of C++.

> [!NOTE]
> **Requirements:** **1World-Dashboard `v3.0.0` or newer** installed in your `plugins\` folder. This companion repository contains open-source (MIT) starter theme packs and documentation; the core `1World-Dashboard.asi` plugin remains closed-source in its own repository.

---

## Quick Install (For Players)

1. Download or clone this repository (click **Code -> Download ZIP** on GitHub, or download the latest release archive).
2. Copy the **`1World-Dashboard-Themes`** folder into your game's **`plugins\`** folder — right next to `1World-Dashboard.asi`:
   ```text
   plugins\
     1World-Dashboard.asi
     1World-Dashboard.ini
     1World-Dashboard-Themes\
       StarterPack\
         pack.json
         assets\
         themes\
   ```
3. Launch the game (or if you are already in-game, open **Quick Menu (`PageDown`) -> `System` -> `Reload Theme Packs`**).
4. As soon as `1+` DLC packs are detected, a new **Theme Pack** selector automatically unlocks in:
   - **Quick Menu -> `Profiles`** (`Set All Theme Pack` & `Module Theme Pack`)
   - **Interactive Layout Editor** (`[P] PACK` toolbar chip — works with `[A] LINK All / One` so you can freely mix built-in `1World Core` and DLC themes on the exact same dashboard!)

> [!TIP]
> **Safe Uninstall Anytime:** Deleting a DLC pack folder never corrupts your saved `.ini`, `Presets.ini`, or `Garage.ini` files. Any widget pointing to an uninstalled pack smoothly falls back to `1World Core` and automatically restores if you reinstall the pack later.

---

## Two Ways to Build Themes (Complete Examples of Both Included!)

`1World-Dashboard`'s DLC engine gives creators **two completely different ways** to build custom dashboards — and you can even mix both inside the same theme or widget:

1. **Workflow 1 — Custom PNG Artwork + JSON (Artist-First):** Draw transparent dial faces, bezels, custom needles, or gradient bars in Photoshop, GIMP, Figma, or Aseprite, then wire up live needles, clipped fills, and telemetry text in JSON. **Zero file locking** lets you save over PNGs while the game is running and Hot-Reload live.
2. **Workflow 2 — 100% Pure JSON Vectors (Zero PNGs Required):** Don't want to open an image editor? Build crisp, resolution-independent cockpits entirely in JSON using 18 built-in vector primitives (`circle`, `ring`, `chamferRect`, `segmentedArc`, `needle`, `ledRow`, `sevenSeg`, `bar`, `ticks`, icons, and live domain graphics).

Our included **`StarterPack`** gives you a **complete, playable reference example of both workflows** covering all 8 vehicle domains + EV (Analog & Digital):

| Theme | Workflow | What It Showcases |
| :--- | :--- | :--- |
| **Luxury Brass** | **Workflow 1:** PNG + JSON Hybrid *(All 8 Domains + EV)* | Complete Analog & Digital coverage across **all 8 dedicated vehicle cockpits + EV** (Land, Sea, Planes, Helicopters, Motorcycles, Commercial, Emergency, Trains) using handcrafted transparent brass/walnut PNG housings (`scaleOpacity: true`), live rotating PNG needle (`pivotX`/`pivotY`), clipped metallic PNG fuel strip (`leftToRight`), and conditional Autopilot GPS Nav Bar (`showIf: "roadApEnabled"`). |
| **Holo Vector** | **Workflow 2:** 100% Pure JSON Vectors / Zero PNGs *(All 8 Domains + EV)* | Complete Analog & Digital coverage across **all 8 dedicated vehicle cockpits + EV** with **zero external image files** — showcasing chamfered vector cockpits, segmented arcs, vector needles, shift LEDs, 7-segment displays, conditional Autopilot GPS wings, and every built-in domain graphic (`seabedSonar`, `artificialHorizon`, `hoverScope`, `tiltingBike`, `semiRig`, `makeWayHighway`, `consistTrain`). |

### Starter Pack Previews (All 8 Vehicle Domains + EV)

<p align="center">
<strong>Luxury Brass — PNG + JSON Hybrid Example</strong><br />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/v30_brass_full_92.jpg" alt="StarterPack Luxury Brass — PNG + JSON Hybrid Across All 8 Vehicle Domains" width="100%" />
</p>

<p align="center">
<strong>Holo Vector — Pure JSON (Zero PNGs) Example</strong><br />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/v30_holo_full_92.jpg" alt="StarterPack Holo Vector — Pure JSON Across All 8 Vehicle Domains" width="100%" />
</p>

---

## Want to Build Your Own Personal or Public Theme Pack?

You don't need to be a mod publisher or know a single line of C++ — whether you want to craft a **one-of-a-kind custom cockpit exclusively for your own personal playthrough** (your real-life car's cluster, custom PNG art, or a signature theme for just one car in `My Garage`) or release a full theme pack for the community, read the complete **[Theme Creator Guide](THEME-CREATOR-GUIDE.md)**!

You can build a full custom theme pack using:
- **Custom transparent PNG artwork** (created in Photoshop, Figma, GIMP, Aseprite, etc.) for dial faces, rotating needles, or sliding clip-bars — with automatic `20%–100%` in-game opacity scaling and **zero file locking** while editing live!
- **Pure JSON vector layers** (18 built-in primitives including chamfered panels, segmented arcs, 7-segment displays, LED shift bars, auto-scaling speed ticks, warning icons, and live multi-domain graphics like tilting motorcycles and consist trains).
- **Live Hot-Reload:** Edit your JSON or save over your PNGs while the game is running, click **`System -> Reload Theme Packs`**, and see your changes immediately without restarting the game.

---

## Links & Support

- **Core Mod (`1World-Dashboard` — GitHub):** https://github.com/1World-Studios/1World-Dashboard
- **Official Mod Mirrors:** [gta6-mods.io](https://gta6-mods.io/mods/1world-dashboard) | [gta6-mods.fr](https://gta6-mods.fr/en/world-dashboard-8-dedicated-vehicle-cockpits-15-themes-unlimited-theme-dlc-packs/)
- **Bug Reports / Feature Requests:** https://github.com/1World-Studios/1World-Dashboard/issues
- **License (this DLC Starter Pack & Templates only):** [MIT License](LICENSE) — fork, remix, and share your own Theme DLC Packs freely!
