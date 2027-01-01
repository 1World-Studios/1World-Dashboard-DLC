# 1World-Dashboard-DLC Changelog

### v2.1.0 Docs Update — `~` Diagnostic Console Support & Optional `"console"` Color Keys (`1World-Dashboard v4.3.0+`)
- **Zero-Edit `~` Console Theming:** All existing `StarterPack v2.1.0` and community `"menuThemes"` (`Brass Salon`, `Holo Glass`, etc.) automatically style the new **`1World Diagnostic Console (~ / Tilde)`** introduced in `1World-Dashboard v4.3.0` (`~` default in `v4.3.1+`) with no archive re-download required.
- **Documented Optional `"console"` Color Overrides & Live Debugging (`THEME-CREATOR-GUIDE.md` & `README.md`):** Documented the optional `"console"` color block (`bg`, `ok`, `info`, `tip`, `warn`, `error`, `selection`) in Section 5.7 and updated Part 4 Troubleshooting to highlight live `~` Console `reload` and plain-English `ThemeDLC` fix hints.

### v2.1.0 - Unified `plugins\1World-Themes\` Portfolio Folder
- **Standardized Install Folder (`plugins\1World-Themes\`):** Renamed the Starter Pack root folder from `1World-Dashboard-Themes\` to **`1World-Themes\`** to future-proof the Theme DLC ecosystem so upcoming **1World Studios** mods can share custom frosted-glass Menu Themes (`"menuThemes"`) directly from one unified folder.
- **Zero-Breakage Backwards Compatibility:** Paired with **`1World-Dashboard v4.1.0+`**, which reads `plugins\1World-Themes\` first while continuing to auto-detect legacy `plugins\1World-Dashboard-Themes\` folders cleanly (deduplicated by pack `"id"`).
- **Updated Documentation (`README.md` & `THEME-CREATOR-GUIDE.md`):** Simplified all setup paths and tutorials to reference the single unified `plugins\1World-Themes\` folder.

### v2.0.0 - Custom Frosted-Glass Menu Themes, Cursor Colors & v4.0.0 Telemetry Tokens
- **Added 2 Playable Example DLC Menu Themes to `StarterPack` (`"menuThemes"` in `pack.json`, `apiVersion: 1` additive):**
  - **Brass Salon** (`menu_themes/luxury_brass_menu.json`): Complete 24-slot commented reference pairing with `Luxury Brass` (smoked walnut-mahogany frosted glass, chamfered corners with Art Deco ticks, antique brass & emerald accents, and custom frosted-glass cursor colors).
  - **Holo Glass** (`menu_themes/holo_vector_menu.json`): Concise `"base": "CoastalMist"` quick-start override pairing with `Holo Vector` (electric cyan/magenta holographic glass & cursor theme).
- **Custom Frosted-Glass Cursor Support:** Documented optional `"cursorFill"`, `"cursorBorder"`, and `"cursorAccent"` JSON overrides (auto-derived from `bgTop`/`accent1`/`accent2` if omitted) and updated both StarterPack menu themes with custom cursor palettes.
- **Expanded Creator Guide (`THEME-CREATOR-GUIDE.md`) & `README.md`:**
  - Added full Part 2 (`menuThemes` creation tutorial + `System -> Appearance & Theme Packs -> Menu Theme Pack` workflow) and Section 5.7 (complete 24-slot color reference & all 21 built-in `"base"` skin names).
  - Added all new `v4.0.0` telemetry `{tokens}` and `showIf`/`hideIf` visibility flags (`driveAssistActive`, `tripPage`, `etaStr`, `rangeStr`, `roofOpen`, `floodlightOn`, live radio artist/track, etc.).

### v1.0.0 - Initial External Theme DLC Starter Pack & Creator SDK
- Launched the open-source MIT companion repository with `StarterPack` featuring **Luxury Brass** (PNG + JSON hybrid) and **Holo Vector** (100% pure JSON vectors) across all 8 dedicated vehicle domains + EV in both Analog and Digital styles.
- Published the complete `THEME-CREATOR-GUIDE.md` covering all 18 layer primitives, `scaleOpacity` (`20%-100%`), non-locking live PNG Hot-Reload, and safe-uninstall fallback rules.
