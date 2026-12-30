# 1World-Dashboard-DLC Changelog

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
