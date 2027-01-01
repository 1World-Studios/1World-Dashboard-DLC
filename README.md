# 1World-Dashboard — Official Theme Pack Hub, Starter Pack & Creator SDK

Official companion repository for **[1World-Dashboard](https://github.com/1World-Studios/1World-Dashboard)** — hosting the **[Community Theme Pack Hub](https://1world-studios.github.io/1World-Dashboard-DLC/)**, the install-ready **Starter Pack** (2 full 8-domain HUD themes + 2 matching frosted-glass Menu Themes), and the complete **Theme Creator Guide** for designing your own custom PNG dashboards, pure-vector dashboards, and custom frosted-glass Menu & Notification Themes without writing a single line of C++.

> [!TIP]
> **Browse or Share Community Theme Packs:**
> - **[Open the Community Theme Pack Hub](https://1world-studios.github.io/1World-Dashboard-DLC/)** — Visual gallery of official and community-made HUD & Shared Frosted-Glass Menu Theme Packs with preview screenshots and 1-click download links.
> - **[Submit Your Own Theme Pack](https://github.com/1World-Studios/1World-Dashboard-DLC/issues/new?template=submit-theme-pack.yml)** — Built a custom HUD or Menu Theme? Host your `.zip` wherever you like (GitHub Releases, mod sites, etc.) and fill out the 1-minute form to list it on the live hub automatically once approved!

> [!NOTE]
> **Requirements & Shared Portfolio Folder:** **1World-Dashboard `v4.1.0+`** uses the unified **`plugins\1World-Themes\`** folder (while staying backwards-compatible with legacy `plugins\1World-Dashboard-Themes\` installs from `v3.0.0`–`v4.0.0`). Standardizing on `plugins\1World-Themes\` future-proofs the Theme DLC system so upcoming **1World Studios** mods can share your custom frosted-glass `"menuThemes"` from one single folder! This companion repository contains open-source (MIT) starter theme packs and documentation; core `.asi` plugins remain closed-source in their own repositories.

---

## Quick Install (For Players)

1. Download or clone this repository (click **Code -> Download ZIP** on GitHub, or download the latest release archive).
2. Copy the **`1World-Themes`** folder into your game's **`plugins\`** folder — right next to `1World-Dashboard.asi`:
   ```text
   plugins\
     1World-Dashboard.asi
     1World-Dashboard.ini
     1World-Themes\
       StarterPack\
         pack.json
         assets\
         themes\
         menu_themes\
   ```
   *(Upgrading from `StarterPack v1.0` / `v2.0`? You can safely delete the old `plugins\1World-Dashboard-Themes\` folder once `plugins\1World-Themes\StarterPack\` is in place!)*
3. Launch the game (or if you are already in-game, open **Quick Menu (`PageDown`) -> `System` -> `Appearance & Theme Packs` -> `Reload Theme Packs`**).
4. As soon as `1+` DLC packs are detected:
   - **Dashboard HUD Themes:** A new **Theme Pack** selector (`[P] PACK` chip) automatically unlocks in the **Interactive Layout Editor** (works with `[A] Scope: One / All` so you can freely mix `1World Core` and DLC themes on the exact same dashboard!).
   - **Custom Menu, Console & Notification Themes:** Open **Quick Menu (`PageDown`) -> `System` -> `Appearance & Theme Packs`** (or **`Settings ▾`** inside the **`~` Diagnostic Console**) and use **`Theme Pack`** right above **`Theme`** to switch cleanly between **`1World Originals`** (6 built-in defaults), **`HUD Styles`** (15 HUD-matched skins), and each installed DLC pack — restyling the Quick Menu (`PgDn`), Quick Nav (`PgUp`), Draggable 2-Row Editor Toolbar, Info Cards, Floating Notification Capsules, **Built-In Diagnostic Console (`~`)**, and custom frosted-glass pointer cursor!

> [!TIP]
> **Safe Uninstall Anytime:** Deleting a DLC pack folder never corrupts your saved `.ini`, `Presets.ini`, or `Garage.ini` files. Any widget pointing to an uninstalled HUD pack smoothly falls back to `1World Core`, any uninstalled DLC Menu Theme safely falls back to `Sunset Glass`, and both automatically restore if you reinstall the pack later.

---

## Three Things You Can Build in a Theme Pack (Complete Examples of All Three Included!)

`1World-Dashboard`'s DLC engine (`apiVersion: 1`) lets creators customize **both vehicle dashboards and the mod's own frosted-glass menus & notifications** — and you can ship HUD themes, Menu Themes, or both together in a single pack (menu-only DLC packs are 100% supported too!):

1. **Workflow 1 — Custom PNG Artwork + JSON HUD Themes (Artist-First):** Draw transparent dial faces, bezels, custom needles, or gradient bars in Photoshop, GIMP, Figma, or Aseprite, then wire up live needles, clipped fills, and telemetry text in JSON. **Zero file locking** lets you save over PNGs while the game is running and Hot-Reload live.
2. **Workflow 2 — 100% Pure JSON Vector HUD Themes (Zero PNGs Required):** Don't want to open an image editor? Build crisp, resolution-independent cockpits entirely in JSON using 18 built-in vector primitives (`circle`, `ring`, `chamferRect`, `segmentedArc`, `needle`, `ledRow`, `sevenSeg`, `bar`, `ticks`, icons, and live domain graphics).
3. **Workflow 3 — Custom Frosted-Glass Menu, Console & Notification Themes (5-Minute JSON Skins — Shared Across Upcoming 1World Studios Mods!):** Style the Quick Menu, Quick Nav, Editor Toolbar, Info Cards, Floating Notification Capsules, **Built-In Diagnostic Console (`~`)** *(with optional `"console"` log-color overrides)*, and custom frosted-glass cursor by inheriting any of the 21 built-in skins (6 Originals like `SunsetGlass` / `CoastalMist` / `ArtDeco` or any of the 15 HUD-matched themes `Default`..`Tokyo88`) and overriding any colors, frosted glass opacity, or chamfered corners! Because `"menuThemes"` are layout-agnostic and live in `plugins\1World-Themes\`, **one pack automatically carries over to upcoming 1World Studios mods too.**

Our included **`StarterPack`** gives you **complete, playable reference examples of all three** right out of the box:

| Included Theme | Type / Workflow | What It Showcases |
| :--- | :--- | :--- |
| **Luxury Brass** (`themes/luxury_brass.json`) | **HUD — Workflow 1:** PNG + JSON Hybrid *(All 8 Domains + EV)* | Complete Analog & Digital coverage across **all 8 dedicated vehicle cockpits + EV** using handcrafted transparent brass/walnut PNG housings (`scaleOpacity: true`), live rotating PNG needle (`pivotX`/`pivotY`), clipped metallic PNG fuel strip (`leftToRight`), and conditional Drive Assist / Autopilot GPS Nav Bar. |
| **Holo Vector** (`themes/holo_vector.json`) | **HUD — Workflow 2:** 100% Pure JSON Vectors *(All 8 Domains + EV)* | Complete Analog & Digital coverage across **all 8 dedicated vehicle cockpits + EV** with **zero external image files** — showcasing chamfered vector cockpits, segmented arcs, vector needles, shift LEDs, 7-segment displays, and every built-in domain graphic (`seabedSonar`, `artificialHorizon`, `hoverScope`, `tiltingBike`, `semiRig`, `makeWayHighway`, `consistTrain`). |
| **Brass Salon** (`menu_themes/luxury_brass_menu.json`) | **Menu Theme — Full Custom Reference** | Pairs with `Luxury Brass`: smoked walnut-mahogany frosted glass, chamfered corners with subtle Art Deco ticks, antique brass & ivory accents, and custom frosted-glass cursor colors — fully commented across all 24 color slots so you can copy & customize every single surface. |
| **Holo Glass** (`menu_themes/holo_vector_menu.json`) | **Menu Theme — Quick-Start `"base"` Override** | Pairs with `Holo Vector`: shows how to inherit `"base": "CoastalMist"` and override just ~13 key colors (including cursor rim & accent) to craft a translucent cyan/magenta holographic menu, notification & cursor theme in under 30 lines of JSON. |

### Starter Pack `v2.1.0` Previews (Custom Menu Themes + All 8 Vehicle Domains & EV)

<p align="center">
<strong>Brass Salon &amp; Holo Glass — Custom DLC Menu Themes, Toolbars, Quick Nav, Capsules &amp; Cursors (New in v2.0.0)</strong><br />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/v40_dlc_starterpack_menus_v2.jpg" alt="StarterPack v2.0.0 Custom DLC Menu Themes — Brass Salon & Holo Glass" width="100%" />
</p>

<p align="center">
<strong>Luxury Brass — PNG + JSON Hybrid HUD Example (All 8 Domains + EV)</strong><br />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/v30_brass_full_92.jpg" alt="StarterPack Luxury Brass — PNG + JSON Hybrid Across All 8 Vehicle Domains" width="100%" />
</p>

<p align="center">
<strong>Holo Vector — Pure JSON (Zero PNGs) HUD Example (All 8 Domains + EV)</strong><br />
<img src="https://r2.fivemanage.com/uSbXJlxcL8eE5iDGXa7RQ/v30_holo_full_92.jpg" alt="StarterPack Holo Vector — Pure JSON Across All 8 Vehicle Domains" width="100%" />
</p>

---

## Want to Build Your Own Personal or Public Theme Pack?

You don't need to be a mod publisher or know a single line of C++ — whether you want to craft a **one-of-a-kind custom cockpit exclusively for your own personal playthrough** (your real-life car's cluster, custom PNG art, or a signature theme for just one car in `My Garage`) or release a full theme pack for the community, read the complete **[Theme Creator Guide](THEME-CREATOR-GUIDE.md)**!

You can build a full custom theme pack using:
- **Custom transparent PNG artwork** (created in Photoshop, Figma, GIMP, Aseprite, etc.) for dial faces, rotating needles, or sliding clip-bars — with automatic `20%–100%` in-game opacity scaling and **zero file locking** while editing live!
- **Pure JSON vector layers** (18 built-in primitives including chamfered panels, segmented arcs, 7-segment displays, LED shift bars, auto-scaling speed ticks, warning icons, and live multi-domain graphics like tilting motorcycles and consist trains).
- **Custom Frosted-Glass Menu & Notification Themes** (`"menuThemes"` in `pack.json`) that restyle the Quick Menu, Quick Nav, Draggable Layout Editor Toolbar, Info Cards, and Floating Notification Capsules — bundled alongside your HUD themes or shipped as a lightweight menu-only pack.
- **Live Hot-Reload & In-Game `~` Console Debugging:** Edit your JSON or save over your PNGs while the game is running, click **`System -> Appearance & Theme Packs -> Reload Theme Packs`** (or press **`~` (Tilde)** and type `reload`), and see your changes — plus any exact line/column JSON fix hints — immediately without restarting the game.

---

## Links & Support

- **1World Studios Home (All Mods):** https://1world-studios.github.io/
- **Community Theme Pack Hub (Browse & Submit):** https://1world-studios.github.io/1World-Dashboard-DLC/
- **1World-Dashboard Showcase Site:** https://1world-studios.github.io/1World-Dashboard/
- **Core Mod (`1World-Dashboard` — GitHub):** https://github.com/1World-Studios/1World-Dashboard
- **Official Mod Mirrors:** [gta6-mods.io](https://gta6-mods.io/mods/1world-dashboard) | [gta6-mods.fr](https://gta6-mods.fr/en/world-dashboard-8-dedicated-vehicle-cockpits-15-themes-unlimited-theme-dlc-packs/) | [gtaviki.com](https://gtaviki.com/mods/1212/1World-Dashboard)
- **Bug Reports / Feature Requests:** https://github.com/1World-Studios/1World-Dashboard/issues
- **License (this DLC Starter Pack & Templates only):** [MIT License](LICENSE) — fork, remix, and share your own Theme DLC Packs freely!
