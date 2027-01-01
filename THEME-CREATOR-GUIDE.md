# 1World-Dashboard Theme Creator Guide (`apiVersion: 1`)

Welcome! This guide walks you through creating your own external **Theme DLC Packs** for **1World-Dashboard** — covering both **Custom Vehicle Dashboard Themes** (PNG + JSON or 100% Pure JSON Vectors) and **Custom Frosted-Glass Menu & Notification Themes** (`"menuThemes"`). Whether you want to craft a personal cockpit & menu look for your own playthrough or publish full multi-vehicle theme packs for other players, everything is documented right here.

**You do not need to know how to program.** If you can edit a text file (Notepad, Notepad++, or VS Code) and optionally draw transparent PNG images in Photoshop, GIMP, Paint.NET, or Figma, you already have everything you need.

---

## Table of Contents

- [Three Things You Can Build (PNG HUDs, Vector HUDs & Menu Themes)](#three-things-you-can-build-png-huds-vector-huds--menu-themes)
- [How 1World-Dashboard Themes Actually Work](#how-1world-dashboard-themes-actually-work)
- [Part 1: Hands-On Beginner Tutorial — Dashboard HUD Themes](#part-1-hands-on-beginner-tutorial--dashboard-hud-themes)
  - [Step 1: Set Up Your Practice Pack Folder](#step-1-set-up-your-practice-pack-folder)
  - [Step 2: Create `pack.json` (Your Pack's ID Card)](#step-2-create-packjson-your-packs-id-card)
  - [Step 3 (Workflow 1 — PNG + JSON): Create `my_brass.json` With a Background PNG](#step-3-workflow-1--png--json-create-my_brassjson-with-a-background-png)
  - [Step 4: Load It Live In-Game (Hot-Reload Workflow)](#step-4-load-it-live-in-game-hot-reload-workflow)
  - [Step 5 (Workflow 1 — PNG + JSON): Bring the Brass Speedometer to Life (Analog + Digital)](#step-5-workflow-1--png--json-bring-the-brass-speedometer-to-life-analog--digital)
  - [Step 6 (Workflow 2 — Pure JSON Vectors): Build `my_holo.json` With Zero PNGs!](#step-6-workflow-2--pure-json-vectors-build-my_holojson-with-zero-pngs)
- [Part 2: Creating Custom Menu & Notification Themes (`menuThemes`)](#part-2-creating-custom-menu--notification-themes-menuthemes)
  - [Quick-Start: Build a Custom Menu Theme in 5 Minutes](#quick-start-build-a-custom-menu-theme-in-5-minutes)
  - [Full Custom Palette & Menu-Only DLC Packs](#full-custom-palette--menu-only-dlc-packs)
  - [Menu Theme Design Tips (Glass Alpha & Text Contrast)](#menu-theme-design-tips-glass-alpha--text-contrast)
- [Part 3: Practical HUD Design Recipes & Art Tips](#part-3-practical-hud-design-recipes--art-tips)
  - [Recipe A: Show or Hide Layers Automatically (`showIf` / `hideIf`)](#recipe-a-show-or-hide-layers-automatically-showif--hideif)
  - [Recipe B: Two-Way Center-Zero Bars (EV Regen/Power & Road Grade)](#recipe-b-two-way-center-zero-bars-ev-regenpower--road-grade)
  - [Recipe C: Automatic Shared Widgets (Zero Copy-Paste Across Vehicle Types)](#recipe-c-automatic-shared-widgets-zero-copy-paste-across-vehicle-types)
  - [Recipe D: PNG Artwork Checklist (Photoshop / GIMP / Figma)](#recipe-d-png-artwork-checklist-photoshop--gimp--figma)
- [Part 4: Troubleshooting & Common Mistakes](#part-4-troubleshooting--common-mistakes)
- [Part 5: Complete Creator Reference (Cheat Sheet)](#part-5-complete-creator-reference-cheat-sheet)
  - [5.1 Pack Manifest (`pack.json`) & Rules](#51-pack-manifest-packjson--rules)
  - [5.2 Widget Keys & Recommended Canvas Sizes](#52-widget-keys--recommended-canvas-sizes)
  - [5.3 The 18 Layer Primitives](#53-the-18-layer-primitives)
  - [5.4 Live Telemetry Bindings (`bind`)](#54-live-telemetry-bindings-bind)
  - [5.5 Text `{tokens}` & Boolean Conditions (`showIf` / `hideIf`)](#55-text-tokens--boolean-conditions-showif--hideif)
  - [5.6 Built-In Icons & Domain Graphics](#56-built-in-icons--domain-graphics)
  - [5.7 Custom Menu Theme (`menuThemes`) Complete Property Reference](#57-custom-menu-theme-menuthemes-complete-property-reference)

---

## Three Things You Can Build (PNG HUDs, Vector HUDs & Menu Themes)

Before you start, know that **`1World-Dashboard` supports three creator workflows** — and our included `StarterPack` ships a complete, playable reference example of **every single one** so you can copy, tweak, and learn directly from working files:

| | Workflow 1: PNG + JSON HUD | Workflow 2: Pure JSON Vector HUD | Workflow 3: Custom Menu & Notification Theme |
| :--- | :--- | :--- | :--- |
| **What It Skins** | Any or all of the 8 vehicle dashboards (Analog & Digital). | Any or all of the 8 vehicle dashboards (Analog & Digital). | Quick Menu (`PgDn`), Quick Nav (`PgUp`), Draggable 2-Row Editor Toolbar, Info Cards & all Floating Notification Capsules! |
| **Best For** | Artists who want metallic bezels, woodgrain, brushed chrome, bespoke needles, or illustrated dial faces from Photoshop, GIMP, Figma, or Aseprite. | Creators who want sharp geometric, OEM digital, retro VFD, or racing HUDs built strictly in text with zero image files. | Anyone who wants a matching frosted-glass UI palette for their HUD pack — or a standalone menu-only color skin in 5 minutes! |
| **Files Needed** | `pack.json` + theme `.json` + transparent `.png` files in `assets\`. | `pack.json` + theme `.json` **only** (zero PNGs). | `pack.json` + menu theme `.json` (or inline object) — zero PNGs! |
| **Included Examples** | **`StarterPack\themes\luxury_brass.json`** (`Luxury Brass`) | **`StarterPack\themes\holo_vector.json`** (`Holo Vector`) | **`StarterPack\menu_themes\luxury_brass_menu.json`** (`Brass Salon`) & **`holo_vector_menu.json`** (`Holo Glass`) |

> [!TIP]
> **Mix and match freely!** One pack can bundle PNG HUD themes, Pure-Vector HUD themes, AND matching Menu Themes together — or you can ship a lightweight **Menu-Only DLC Pack** containing only `"menuThemes"` with no `"themes"` array at all.

---

## How 1World-Dashboard Themes Actually Work

Before touching a single file, there are only **4 simple concepts** to know:

### 1. Every Widget Is a Small Transparent Canvas With Stacked Layers
Think of each widget (like a speedometer or GPS bar) like a Photoshop document — for example, `320` pixels wide by `300` pixels tall:
- `(0, 0)` is the **top-left corner**.
- **`x`** moves **right** (from `0` to `320`).
- **`y`** moves **down** (from `0` to `300`).
- Layers draw **from top to bottom in your JSON list** — meaning the **first** layer is at the back (dial background) and the **last** layer is on top (needle, glare, or foreground text).

### 2. How Dial Angles Work (`startDeg` & `sweepDeg`)
Angles run **clockwise**, starting with `0°` pointing straight **Right (3 o'clock)**:

```text
                270° (12 o'clock / Top)
                       |
   180° (9 o'clock) ---+--- 0° (3 o'clock / Right)
                       |
                 90° (6 o'clock / Bottom)
```

So a classic car speedometer that starts at the bottom-left (`7:30`), sweeps up over the top, and ends at the bottom-right (`4:30`) uses:
- `"startDeg": 135` *(bottom-left)*
- `"sweepDeg": 270` *(sweeps 270° clockwise to `405°`, which is `45°` / bottom-right)*

### 3. Partial Packs Are 100% Supported
You **never** have to build all 90 widgets across all 8 vehicle types just to make a theme! If you only want to design a custom **Land Analog Speedometer** (`land_w0_analog`) and **Land Digital Speedometer** (`land_w0_digital`), define just those two. Every widget you leave out automatically uses your `fallbackTheme` (any of the 15 built-in Core themes).

### 4. JSON Comments & Trailing Commas Are Allowed
Standard JSON is picky, so `1World-Dashboard` relaxes the two most annoying rules: you can write `// notes to yourself` or `/* block comments */`, and leaving a trailing comma on the last item won't break your file.

---

## Part 1: Hands-On Beginner Tutorial — Dashboard HUD Themes

In this walkthrough, you are going to create **one practice pack (`MyFirstPack`)** that teaches you **both** ways to build themes:
1. **Workflow 1 (PNG + JSON):** Build your own working version of **`Luxury Brass`** (`my_brass.json`) using the pre-provided PNG images already included in `StarterPack\assets\`.
2. **Workflow 2 (Pure JSON Vectors — Zero PNGs):** Add a second theme (`my_holo.json`) into the exact same pack, building a complete Analog & Digital version of **`Holo Vector`** using **zero image files**.

By the end, you will have two working themes live in-game — and you can open `StarterPack\themes\luxury_brass.json` and `StarterPack\themes\holo_vector.json` side-by-side to compare your work!

### Step 1: Set Up Your Practice Pack Folder

Navigate to your game's `plugins\1World-Themes\` folder (create `1World-Themes` inside `plugins\` if it doesn't exist yet) and create a brand-new folder called **`MyFirstPack`** with two subfolders: `themes` and `assets`.

Copy 4 sample PNG files from this repo's `1World-Themes\StarterPack\assets\` into your new `MyFirstPack\assets\` folder so your folder looks like this:

```text
plugins\
  1World-Dashboard.asi
  1World-Themes\
    MyFirstPack\
      pack.json                      <-- Created in Step 2
      themes\
        my_brass.json                <-- Workflow 1 (PNG + JSON) — Steps 3 & 5
        my_holo.json                 <-- Workflow 2 (Pure JSON Vectors, Zero PNGs) — Step 6
      assets\
        brass_dial_face.png          <-- Copied from StarterPack\assets\ (used only by my_brass.json)
        brass_needle.png             <-- Copied from StarterPack\assets\
        brass_fuel_bar.png           <-- Copied from StarterPack\assets\
        brass_wide_plaque.png        <-- Copied from StarterPack\assets\
```

> [!TIP]
> Keep `StarterPack` installed next to `MyFirstPack` if you want! Both packs will show up separately in the in-game Theme Pack selector so you can flip back and forth to compare your practice themes against the finished versions.

---

### Step 2: Create `pack.json` (Your Pack's ID Card)

Inside `MyFirstPack\`, create a new text file named **`pack.json`** (make sure Windows doesn't name it `pack.json.txt`!) and paste this in:

```json
{
  "apiVersion": 1,
  "id": "my_first_pack",
  "name": "My First Pack",
  "author": "YourName",
  "version": "1.0.0",
  "fallbackTheme": "BauhausGT",
  "themes": [
    "themes/my_brass.json"
  ]
}
```

*(We will add `"themes/my_holo.json"` to this list in Step 6 once we finish Workflow 1!)*

**What each line does:**
- `"apiVersion": 1` — Tells `1World-Dashboard` which DLC format version this pack uses (always `1`).
- `"id": "my_first_pack"` — Your pack's permanent internal ID (lowercase letters, numbers, `_`, or `-` only). Saved player layouts remember themes using `"pack_id:theme_id"`, so once you share a pack publicly, never change its `id`.
- `"name": "My First Pack"` — The friendly name displayed inside the in-game Quick Menu and `[P] PACK` editor chip.
- `"fallbackTheme": "BauhausGT"` — Any widget or vehicle type you haven't built yet will seamlessly draw using this built-in Core theme instead of appearing blank.
- `"themes"` — The list of theme JSON files inside your pack. One pack can hold as many themes as you like — including mixing PNG-based themes and pure-vector themes in the same pack!

---

### Step 3 (Workflow 1 — PNG + JSON): Create `my_brass.json` With a Background PNG

Inside `MyFirstPack\themes\`, create **`my_brass.json`**. Let's start small — just a **color palette** and **one single background image layer** for the Land Analog Speedometer (`land_w0_analog`):

```json
{
  "id": "my_brass",
  "name": "My Brass Practice",
  "swatch": "#E2B962",
  "fallbackTheme": "BauhausGT",

  // Reusable colors — reference any of these below using a "$" sign (like "$brass")
  "palette": {
    "brass": "#E2B962",
    "brassDim": "#947438",
    "ivory": "#FFF3D8",
    "track": "#C8241A12",
    "crimson": "#E04434",
    "emerald": "#52D89A",
    "amber": "#F2B642"
  },

  "widgets": {
    "land_w0_analog": {
      "width": 320,
      "height": 300,
      "circularAnalog": true,
      "layers": [
        // Layer 1: Dial background PNG
        {
          "type": "image",
          "src": "assets/brass_dial_face.png",
          "x": 0, "y": 0, "w": 320, "h": 300,
          "scaleOpacity": true
        }
      ]
    }
  }
}
```

**Three key details to notice right here:**
1. **Color Codes (`#RRGGBB` vs `#AARRGGBB`):** A 6-digit hex code like `"#E2B962"` is 100% solid. An 8-digit hex code like `"#C8241A12"` adds transparency in the **first two digits** (`00` = invisible, `80` = 50%, `C8` = ~78%, `FF` = solid).
2. **`"circularAnalog": true`:** Tells the Layout Editor that this widget is a round dial so it stays a true circle instead of stretching into an oval when snapping to the grid.
3. **`"scaleOpacity": true`:** Very important! When a player lowers their HUD Opacity slider down to `25%`, any layer with `"scaleOpacity": true` fades into sleek translucent glass. Later, we will set `"scaleOpacity": false` on needles, text, and lit bars so they stay bright and readable even at `25%`!

---

### Step 4: Load It Live In-Game (Hot-Reload Workflow)

Let's verify your pack loads before adding more layers:
1. Launch the game and press **`PageDown`** to open the Quick Menu — your active dashboard automatically renders a **live interactive preview** on screen whenever the Quick Menu or Layout Editor is open (even on foot!).
2. On the **`Profiles`** tab, click **`Edit Land Layout`** (`Drag & Grid >`) to open the interactive Layout Editor:
   - Press **`P`** (or click the **`[P]` Pack** chip) and scroll to **`My First Pack`**. *(Tip: click **`[A]`** to switch between `One` widget and `All` widgets — the editor opens on `One` by default so you never overwrite an entire dashboard by accident!)*
   - Press **`S`** (or click the **`[S]`** chip) to make sure the Style is set to **`Analog`**.
3. You should now see the bare **brass dial face PNG** floating in the bottom-right corner — and every other widget (`Dash Warnings`, `GPS Nav`, etc.) smoothly falls back to `BauhausGT`!

**Now here is the best part:** Leave the game running! From now on, whenever you edit and save `my_brass.json`, simply open **`PageDown -> System -> Appearance & Theme Packs -> Reload Theme Packs`** and your changes appear in under a second with zero game restarts.

*(If your pack didn't show up, jump briefly to [Part 4: Troubleshooting](#part-4-troubleshooting--common-mistakes) to check `1World-Dashboard.log` for typos!)*

---

### Step 5 (Workflow 1 — PNG + JSON): Bring the Brass Speedometer to Life (Analog + Digital)

Now let's build the rest of `land_w0_analog` layer-by-layer inside the `"layers": [ ... ]` array. Notice how each new object is stacked **after** the previous one (separated by a comma):

#### A. Add the Sweeping RPM Arc & Auto-Scaling Speed Ticks
Inside `brass_dial_face.png`, the circular dial center sits at **`cx: 160, cy: 126`**. Let's draw a live RPM ring at radius `95` and speed ticks right inside it at radius `87`:

```json
        // Layer 2: Live RPM arc (turns amber above 78% RPM, crimson above 90% redline!)
        {
          "type": "arc",
          "cx": 160, "cy": 126, "r": 95,
          "startDeg": 135, "sweepDeg": 270,
          "thickness": 5.5,
          "bind": "rpmFrac",
          "color": "$brass",
          "warnAbove": 0.78, "warnCol": "$amber",
          "alertAbove": 0.90, "alertCol": "$crimson",
          "trackCol": "#55382818"
        },

        // Layer 3: Auto-scaling speed ticks & numbers around the dial
        {
          "type": "ticks",
          "cx": 160, "cy": 126, "r": 87,
          "startDeg": 135, "sweepDeg": 270,
          "majorSteps": 8, "minorSteps": 2,
          "minVal": 0, "maxVal": "autoSpeed",
          "thickness": 1.6, "fontSize": 10.0,
          "color": "$ivory", "color2": "$brassDim", "color3": "$crimson",
          "drawLabels": true
        },
```

**Why `"maxVal": "autoSpeed"` is magic:** Instead of hardcoding `240` or `300`, `"autoSpeed"` automatically fits the dial numbers to whatever vehicle you enter (`160` on a truck, `360` on a supercar, `1000` on a jet) and even grows on the fly if you outrun the scale!

#### B. Add the Recessed Speed Box & Live Text Readouts
Next, let's place a dark recessed plate beneath the center hub (`y: 158`) and draw live `{speed}`, `{speedUnit}`, `{gear}`, and `{rpm}` text on top of it:

```json
        // Layer 4: Dark recessed box behind the digital speed readout
        {
          "type": "roundedRect",
          "x": 124, "y": 158, "w": 72, "h": 27, "cornerR": 5,
          "bgTop": "#E018120C", "bgBot": "#F00C0906",
          "borderW": 1.1, "borderCol": "$brassDim",
          "scaleOpacity": true
        },

        // Layers 5-7: Live speed, unit/gear, and RPM text (tokens inside { } update automatically!)
        { "type": "text", "x": 160, "y": 171, "text": "{speed}", "font": "Bahnschrift", "fontSize": 21, "bold": true, "color": "$ivory", "shadow": true },
        { "type": "text", "x": 160, "y": 195, "text": "{speedUnit}  •  G{gear}", "font": "Segoe UI", "fontSize": 10, "bold": true, "color": "$brass" },
        { "type": "text", "x": 160, "y": 84,  "text": "{rpm} RPM", "font": "Segoe UI", "fontSize": 10, "bold": true, "color": "$brassDim" },
```

*(Note: `"text"` centers on `(x, y)` by default! Add `"align": "left"` or `"align": "right"` whenever you want left- or right-aligned labels.)*

#### C. Add the Live Rotating PNG Needle
Because the needle should sweep **over** the ticks and RPM arc, we add it **after** them in the list:

```json
        // Layer 8: Rotating PNG needle anchored at dial center (160, 126)
        {
          "type": "image",
          "src": "assets/brass_needle.png",
          "x": 0, "y": 0, "w": 320, "h": 300,
          "pivotX": 160, "pivotY": 126,
          "startDeg": 135, "sweepDeg": 270,
          "bind": "speedFrac",
          "scaleOpacity": false
        },
```

- **`pivotX` & `pivotY`** tell the engine the exact center point to spin the image around (`160, 126` — matching our dial center!).
- **`bind: "speedFrac"`** maps your vehicle's live speed (`0.0` stopped -> `1.0` dial max) smoothly across `startDeg` (`135°`) through `sweepDeg` (`270°`).
- **`scaleOpacity: false`** keeps the needle bright and visible even when the player turns HUD opacity down to `25%`.

#### D. Add the Clipped PNG Fuel Bar Along the Bottom Pedestal
Our `brass_dial_face.png` has a neat lower pedestal strip centered at `y: 270`. Let's fill it with a `"FUEL"` label, a dark track well, the **`brass_fuel_bar.png`** clipped dynamically from left to right as fuel drains, and a `{fuelPct}` readout that turns amber below `25%` and crimson below `12%`:

```json
        // Layers 9-12: Bottom fuel pedestal (label + track + clipped PNG bar + reactive percentage)
        { "type": "text", "x": 50, "y": 270, "align": "left", "text": "FUEL", "font": "Segoe UI", "fontSize": 9.5, "bold": true, "color": "$brass" },
        { "type": "roundedRect", "x": 86, "y": 263, "w": 152, "h": 14, "cornerR": 4.5, "color": "$track", "borderW": 1.0, "borderCol": "$brassDim", "scaleOpacity": true },
        {
          "type": "image",
          "src": "assets/brass_fuel_bar.png",
          "x": 86, "y": 263, "w": 152, "h": 14,
          "bind": "fuelFrac",
          "clipMode": "leftToRight",
          "scaleOpacity": false
        },
        {
          "type": "text", "x": 270, "y": 270, "align": "right",
          "text": "{fuelPct}", "font": "Bahnschrift", "fontSize": 11, "bold": true, "color": "$ivory",
          "bind": "fuelFrac", "warnBelow": 0.25, "warnCol": "$amber", "alertBelow": 0.12, "alertCol": "$crimson"
        }
```

**Save `my_brass.json` and click `PageDown -> System -> Appearance & Theme Packs -> Reload Theme Packs`!**
Your entire analog brass speedometer is now alive in-game! Try adjusting the **`[O]` Opacity** chip down to `25%` inside the Layout Editor to verify the mahogany backing turns glassy while the needle, ticks, fuel bar, and speed stay razor-sharp.

#### E. Add the Matching Digital Brass Cluster (`land_w0_digital`)
Now add a completely different **Digital** layout right below `land_w0_analog` inside `"widgets": { ... }` (don't forget the comma after `land_w0_analog`'s closing `}`!). This uses `brass_wide_plaque.png` alongside `segmentedBar`, `sevenSeg`, and a vector `bar`:

```json
    "land_w0_digital": {
      "width": 360,
      "height": 190,
      "layers": [
        // Wide brass frame PNG
        { "type": "image", "src": "assets/brass_wide_plaque.png", "x": 0, "y": 0, "w": 360, "h": 190, "scaleOpacity": true },

        // 24-segment RPM bar across the top (brass -> amber -> crimson)
        { "type": "segmentedBar", "x": 24, "y": 22, "w": 312, "h": 14, "segments": 24, "gapDeg": 3, "cornerR": 2, "bind": "rpmFrac", "color": "$brass", "color2": "$amber", "color3": "$crimson", "trackCol": "$track" },

        // Classic slanted 7-segment digital speed (zero-padded 3 digits via {speed3})
        { "type": "sevenSeg", "x": 136, "y": 92, "fontSize": 56, "skew": 0.10, "text": "{speed3}", "color": "$ivory" },
        { "type": "text", "x": 234, "y": 76, "align": "left", "text": "{speedUnit}", "font": "Segoe UI", "fontSize": 11, "bold": true, "color": "$brass" },
        { "type": "text", "x": 234, "y": 96, "align": "left", "text": "{rpmK}K RPM", "font": "Bahnschrift", "fontSize": 13, "bold": true, "color": "$ivory" },

        // Framed Gear box on the right
        { "type": "roundedRect", "x": 294, "y": 58, "w": 42, "h": 54, "cornerR": 8, "bgTop": "#D022180F", "bgBot": "#F0100B07", "borderW": 1.4, "borderCol": "$brass", "scaleOpacity": true },
        { "type": "text", "x": 315, "y": 86, "text": "{gear}", "font": "Bahnschrift", "fontSize": 28, "bold": true, "color": "$brass" },

        // Bottom Fuel (clipped PNG) + Engine Health (pure vector bar)
        { "type": "text", "x": 24, "y": 148, "align": "left", "text": "FUEL {fuelPct}", "font": "Segoe UI", "fontSize": 10, "bold": true, "color": "$brass" },
        { "type": "image", "src": "assets/brass_fuel_bar.png", "x": 104, "y": 142, "w": 110, "h": 12, "bind": "fuelFrac", "clipMode": "leftToRight", "scaleOpacity": false },
        { "type": "text", "x": 228, "y": 148, "align": "left", "text": "ENG", "font": "Segoe UI", "fontSize": 10, "bold": true, "color": "$brassDim" },
        { "type": "bar", "x": 260, "y": 143, "w": 76, "h": 10, "cornerR": 4, "bind": "engineFrac", "color": "$emerald", "warnBelow": 0.45, "warnCol": "$amber", "alertBelow": 0.25, "alertCol": "$crimson", "trackCol": "$track" }
      ]
    }
```

Save, click **`System -> Appearance & Theme Packs -> Reload Theme Packs`**, and toggle **`[S]` Style -> Digital** inside the Layout Editor to see both your Analog and Digital PNG-backed clusters!

---

### Step 6 (Workflow 2 — Pure JSON Vectors): Build `my_holo.json` With Zero PNGs!

Now let's try the **second workflow**: building a completely different theme in the exact same pack with **zero PNG images** — 100% pure JSON vector shapes!

#### A. Register the Second Theme in `pack.json`
Open `MyFirstPack\pack.json` and add `"themes/my_holo.json"` to the `"themes"` array:

```json
  "themes": [
    "themes/my_brass.json",
    "themes/my_holo.json"
  ]
```

#### B. Create `MyFirstPack\themes\my_holo.json`
Create **`my_holo.json`** inside `MyFirstPack\themes\` and paste this in. Notice there is **not a single `"type": "image"` layer anywhere** — instead, the entire cockpit housing, glowing inner ring, segmented RPM arc, tapered needle, chamfered chin pod, and shift LEDs are drawn cleanly with built-in vector primitives:

```json
{
  "id": "my_holo",
  "name": "My Holo Practice",
  "swatch": "#5AE8FF",
  "fallbackTheme": "Autobahn",

  "palette": {
    "cyan": "#5AE8FF",
    "violet": "#A67BFF",
    "magenta": "#FF5EA8",
    "white": "#F2FAFF",
    "muted": "#92B4CC",
    "bgTop": "#EC0C1628",
    "bgBot": "#F4060B16",
    "track": "#B01A2840",
    "emerald": "#48F0B4",
    "amber": "#FFB84D",
    "alert": "#FF4862"
  },

  "widgets": {
    // PURE-VECTOR ANALOG DIAL (Zero PNGs!)
    "land_w0_analog": {
      "width": 316,
      "height": 292,
      "circularAnalog": true,
      "layers": [
        // 1. Circular glass dial housing + glowing inner ring (replaces a background PNG!)
        { "type": "circle", "cx": 158, "cy": 124, "r": 116, "bgTop": "$bgTop", "bgBot": "$bgBot", "borderW": 2.2, "borderCol": "$cyan", "scaleOpacity": true },
        { "type": "ring",   "cx": 158, "cy": 124, "r": 107, "thickness": 1.2, "borderCol": "$violet", "scaleOpacity": false },

        // 2. 30-block segmented RPM arc (cyan -> violet -> magenta) + auto-scaled ticks
        { "type": "segmentedArc", "cx": 158, "cy": 124, "r": 97, "startDeg": 135, "sweepDeg": 270, "segments": 30, "gapDeg": 2.5, "thickness": 7.0, "bind": "rpmFrac", "color": "$cyan", "color2": "$violet", "color3": "$magenta", "trackCol": "$track" },
        { "type": "ticks", "cx": 158, "cy": 124, "r": 87, "startDeg": 135, "sweepDeg": 270, "majorSteps": 8, "minorSteps": 2, "minVal": 0, "maxVal": "autoSpeed", "thickness": 1.4, "fontSize": 9.8, "color": "$white", "color2": "$muted", "color3": "$magenta" },

        // 3. Built-in tapered vector needle (replaces a rotating PNG needle!)
        { "type": "needle", "cx": 158, "cy": 124, "r": 82, "rInner": 16, "startDeg": 135, "sweepDeg": 270, "thickness": 4.0, "bind": "speedFrac", "color": "$magenta", "hubR": 8.5, "hubCol": "$cyan" },

        // 4. Center digital readout
        { "type": "text", "x": 158, "y": 160, "text": "{speed}", "font": "Bahnschrift", "fontSize": 30, "bold": true, "color": "$white", "shadow": true },
        { "type": "text", "x": 158, "y": 185, "text": "{speedUnit}  /  G{gear}", "font": "Segoe UI", "fontSize": 10.0, "bold": true, "color": "$cyan" },

        // 5. Angled lower cockpit pod (chamferRect) with 14 shift LEDs + fuel bar
        { "type": "chamferRect", "x": 30, "y": 246, "w": 256, "h": 42, "chamfer": 10, "bgTop": "$bgTop", "bgBot": "$bgBot", "borderW": 1.4, "borderCol": "$violet", "scaleOpacity": true },
        { "type": "ledRow", "x": 52, "y": 259, "w": 212, "segments": 14, "r": 3.2, "bind": "rpmFrac", "color": "$cyan", "color2": "$violet", "color3": "$magenta", "trackCol": "$track" },
        { "type": "text", "x": 44, "y": 277, "align": "left", "text": "FUEL {fuelPct}", "font": "Segoe UI", "fontSize": 9.5, "bold": true, "color": "$muted" },
        { "type": "bar",  "x": 112, "y": 273, "w": 84, "h": 7, "cornerR": 3, "bind": "fuelFrac", "color": "$cyan", "warnBelow": 0.25, "warnCol": "$amber", "alertBelow": 0.12, "alertCol": "$alert", "trackCol": "$track" },
        { "type": "text", "x": 272, "y": 277, "align": "right", "text": "ENG {engPct}", "font": "Segoe UI", "fontSize": 9.5, "bold": true, "color": "$emerald" }
      ]
    },

    // PURE-VECTOR DIGITAL COCKPIT (Zero PNGs!)
    "land_w0_digital": {
      "width": 368,
      "height": 182,
      "layers": [
        // 45-degree chamfered futuristic housing
        { "type": "chamferRect", "x": 4, "y": 4, "w": 360, "h": 174, "chamfer": 16, "bgTop": "$bgTop", "bgBot": "$bgBot", "borderW": 2.0, "borderCol": "$cyan", "scaleOpacity": true },

        // Shift LED strip + 26-segment RPM bar
        { "type": "ledRow", "x": 28, "y": 20, "w": 312, "segments": 18, "r": 3.6, "bind": "rpmFrac", "color": "$cyan", "color2": "$violet", "color3": "$magenta", "trackCol": "$track" },
        { "type": "segmentedBar", "x": 22, "y": 32, "w": 324, "h": 12, "segments": 26, "gapDeg": 3, "cornerR": 2, "bind": "rpmFrac", "color": "$cyan", "color2": "$violet", "color3": "$magenta", "trackCol": "$track" },

        // Slanted 7-segment speed + chamfered magenta Gear pod
        { "type": "sevenSeg", "x": 126, "y": 98, "fontSize": 56, "skew": 0.14, "text": "{speed3}", "color": "$white" },
        { "type": "text", "x": 220, "y": 82, "align": "left", "text": "{speedUnit}", "font": "Segoe UI", "fontSize": 11, "bold": true, "color": "$cyan" },
        { "type": "text", "x": 220, "y": 104, "align": "left", "text": "{rpm} RPM", "font": "Bahnschrift", "fontSize": 13, "bold": true, "color": "$muted" },
        { "type": "chamferRect", "x": 298, "y": 60, "w": 46, "h": 58, "chamfer": 9, "bgTop": "#D4122238", "bgBot": "#EC081222", "borderW": 1.6, "borderCol": "$magenta", "scaleOpacity": true },
        { "type": "text", "x": 321, "y": 89, "text": "{gear}", "font": "Bahnschrift", "fontSize": 30, "bold": true, "color": "$magenta" },

        // Live Throttle & Brake pedal telemetry bars + Fuel %
        { "type": "text", "x": 22, "y": 148, "align": "left", "text": "THR", "font": "Segoe UI", "fontSize": 9, "bold": true, "color": "$emerald" },
        { "type": "bar",  "x": 52, "y": 144, "w": 84, "h": 8, "cornerR": 3, "bind": "throttleFrac", "color": "$emerald", "trackCol": "$track" },
        { "type": "text", "x": 148, "y": 148, "align": "left", "text": "BRK", "font": "Segoe UI", "fontSize": 9, "bold": true, "color": "$alert" },
        { "type": "bar",  "x": 178, "y": 144, "w": 64, "h": 8, "cornerR": 3, "bind": "brakeFrac", "color": "$alert", "trackCol": "$track" },
        { "type": "text", "x": 344, "y": 148, "align": "right", "text": "FUEL {fuelPct}", "font": "Segoe UI", "fontSize": 9.5, "bold": true, "color": "$cyan" }
      ]
    }
  }
}
```

**Save both files and click `PageDown -> System -> Appearance & Theme Packs -> Reload Theme Packs`!**
Now switch themes inside **`My First Pack`** (using the **`[T]` Theme** chip in the Layout Editor) between **`My Brass Practice`** (PNG + JSON) and **`My Holo Practice`** (Pure JSON Vectors) in both **Analog** and **Digital** styles!

#### Compare Your Work Against the Complete 8-Domain Starter Pack
Now you know **both** HUD workflows inside and out! Open the two complete reference files in `StarterPack\themes\` whenever you want to see how EV, Sea, Planes, Helicopters, Motorcycles, Commercial, Emergency, and Trains are wired up:
- **`StarterPack\themes\luxury_brass.json`** — Full 8-domain **PNG + JSON Hybrid** reference.
- **`StarterPack\themes\holo_vector.json`** — Full 8-domain **100% Pure JSON Vector (Zero PNGs)** reference.

---

## Part 2: Creating Custom Menu & Notification Themes (`menuThemes`)

Want your custom HUD pack to come with a **matching translucent frosted-glass Menu & Notification skin** — or want to build a lightweight **Menu-Only DLC Pack** that styles the Quick Menu (`PgDn`), Quick Nav (`PgUp`), Draggable 2-Row Layout Editor Toolbar, Info Cards, and Floating Notification Capsules?

You can build one in **under 5 minutes** using pure JSON (zero PNGs, zero C++, and full live Hot-Reload!).

### Quick-Start: Build a Custom Menu Theme in 5 Minutes

#### Step 1: Add `"menuThemes"` to Your `pack.json`
Open `MyFirstPack\pack.json` and add a `"menuThemes"` array right below `"themes"`:

```json
{
  "apiVersion": 1,
  "id": "my_first_pack",
  "name": "My First Pack",
  "author": "YourName",
  "version": "1.0.0",
  "fallbackTheme": "BauhausGT",
  "themes": [
    "themes/my_brass.json",
    "themes/my_holo.json"
  ],
  "menuThemes": [
    "menu_themes/my_sunset_mint.json"
  ]
}
```

#### Step 2: Create `MyFirstPack\menu_themes\my_sunset_mint.json`
Pick any of the **21 built-in skins** as your `"base"` — either one of the **6 Signature Originals** (`SunsetGlass`, `CoastalMist`, `ArtDeco`, `MidnightNeon`, `CarbonSport`, `FrostClear`) or any of the **15 HUD-Matched Skins** (`Default`, `Coastline`, `StreetScene`, `BauhausGT`, `Phosphor84`, `Autobahn`, `Corsa`, `Cyber86`, `NordicGlass`, `Rustbelt`, `RetroChrome`, `ApexF1`, `Outback`, `TacticalMIL`, `Tokyo88`) — then override **only** the colors and corner style you want to change! Every slot you omit automatically inherits cleanly from `"base"`:

```json
{
  "id": "my_sunset_mint",
  "name": "Sunset Mint",
  "base": "CoastalMist",
  "chamfered": false,
  "decoTicks": false,
  "cornerRadius": 16,
  "swatch": "#56F2C8",

  "colors": {
    "bgTop":       "#C210242A",
    "bgBot":       "#CE0A181E",
    "sheenTop":    "#3C56F2C8",
    "sheenBot":    "#16FF98B4",
    "rim":         "#9E7AF5D8",
    "specTop":     "#D2C8FFF0",
    "accent1":     "#FF56F2C8",
    "accent2":     "#FFFF98B4",
    "inkOnAccent": "#FF0B1C1C",
    "selFill":     "#4656F2C8",
    "chipActBg":   "#5C56F2C8"
  }
}
```

#### Step 3: Live Preview & Hot-Reload In-Game!
1. Save `pack.json` and `my_sunset_mint.json`.
2. In-game, press **`PageDown -> System -> Appearance & Theme Packs`**.
3. Click **`Reload Theme Packs`** to scan your new file.
4. Use **`Menu Theme Pack`** at the top of `Appearance & Theme Packs` to switch from **`1World Originals`** / **`HUD Styles`** to your pack, then cycle **`Menu Theme`** right below it — your new **`Sunset Mint`** skin previews live across the entire Quick Menu, Quick Nav, Draggable Editor Toolbar, Floating Capsules, **Built-In Diagnostic Console (`~`)**, and custom frosted-glass pointer cursor immediately! *(Your custom pointer cursor automatically matches your `bgTop`, `accent1`, and `accent2` colors — or you can fine-tune it directly using `"cursorFill"`, `"cursorBorder"`, and `"cursorAccent"` inside `"colors"`, and optionally fine-tune `~` console log colors using a `"console"` object!)*
5. Keep tweaking colors in Notepad/VS Code, click **`Reload Theme Packs`**, and watch the menu and cursor repaint live without restarting the game!

### Full Custom Palette & Menu-Only DLC Packs

- **Want a full 24-slot reference to copy?** Open **`StarterPack\menu_themes\luxury_brass_menu.json`** (`Brass Salon`) — every single property (`bgTop`, `bgBot`, `sheenTop`, `sheenBot`, `rim`, `specTop`, `accent1`, `accent2`, `inkOnAccent`, `text`, `muted`, `dim`, `divider`, `rowFill`, `hovFill`, `selFill`, `chipBg`, `chipActBg`, `descBg`, `warn`, `gold`, plus optional `cursorFill`, `cursorBorder`, `cursorAccent`) is commented line-by-line, and supports reusable `"$palette"` color variables just like HUD themes.
- **Want a quick-start minimal override example?** Open **`StarterPack\menu_themes\holo_vector_menu.json`** (`Holo Glass`).
- **Menu-Only Packs:** You do **not** need a `"themes"` array if you only want to release a pack of Menu Themes! A `pack.json` with just `"apiVersion": 1`, `"id"`, `"name"`, and `"menuThemes": [...]` loads cleanly without cluttering the dashboard `[P] PACK` selector.
- **Future-Proof Across 1World Studios Mods (Including the `~` Diagnostic Console):** Because `"menuThemes"` define semantic frosted-glass colors and geometry rather than specific tabs or buttons, **every `"menuThemes"` entry you put in `plugins\1World-Themes\` automatically works across `1World-Dashboard` (`v4.1.0+`), the built-in `1World Diagnostic Console` (`~`, `v4.3.0+`), and upcoming 1World Studios mods too!** Each mod simply loads the sections it uses (`"themes"` for Dashboard HUDs, `"menuThemes"` for menus, capsules, console, and cursors). *(Older `plugins\1World-Dashboard-Themes\` folders still load cleanly as a backwards-compatible fallback.)*

### Menu Theme Design Tips (Glass Alpha & Text Contrast)

1. **Keep the Frosted Glass Translucent:** Aim for `bgTop` / `bgBot` alpha between `#B4` (~70%) and `#DC` (~86%) so the game world breathes softly through the panel while keeping text sharp in bright daylight and neon night scenes.
2. **Keep the Glass Sheen Subtle:** `sheenTop` (`#28`–`#44` alpha) and `sheenBot` (`#0E`–`#18` alpha) create a silky top-down acrylic reflection — avoid high alphas (`> #60`) or the panel will look washed out.
3. **Match `inkOnAccent` to Your `accent1` Brightness:**
   - Bright pastel, gold, aqua, or white `accent1` -> use dark ink (`"#FF0E141C"`).
   - Deep crimson, electric magenta, or rich royal blue `accent1` -> use crisp white ink (`"#FFFFFFFF"`).
4. **Stay Borderless & Clean:** Keep `rowFill` (`#14`–`#1A`), `hovFill` (`#28`–`#30`), and `selFill` (`#42`–`#4E`) subtle so rows read as soft tonal glass lifts instead of heavy boxes.

---

## Part 3: Practical HUD Design Recipes & Art Tips

Once you have the basics down, these 4 real-world patterns cover almost every advanced trick you'll ever want.

### Recipe A: Show or Hide Layers Automatically (`showIf` / `hideIf`)

Any layer can appear or disappear automatically based on live vehicle state! For example:

**1. Flash a crimson warning ring around the Speed Limit when speeding:**
```json
{ "type": "circle", "cx": 46, "cy": 53, "r": 32, "bgTop": "#F0281C12", "bgBot": "#F6140D08", "borderW": 2.4, "borderCol": "$brass", "scaleOpacity": true },
{ "type": "ring", "showIf": "overSpeed", "cx": 46, "cy": 53, "r": 32, "thickness": 3.0, "borderCol": "$crimson" }
```

**2. Add a conditional Drive Assist (Cruise + Autopilot) bay to your GPS Nav Bar (`land_w4_analog` / `land_w4_digital`):**
Use `"showIf": "roadApEnabled"` so your Drive Assist status badge only appears when the player has enabled `Immersion -> Driving & Assist -> Drive Assist` (keeping the GPS bar clean for everyone else!). The `{driveAssistLabel}`, `{apMode}`, `{apState}`, `{gpsEta}`, and `{gpsStopTag}` tokens automatically adapt across Classic Cruise, Smart Cruise, Full Autopilot, and Multi-Stop Pit Stops:
```json
{ "type": "roundedRect", "showIf": "roadApEnabled", "x": 362, "y": 6, "w": 84, "h": 64, "cornerR": 8, "bgTop": "$mahoganyTop", "bgBot": "$mahoganyBot", "borderW": 1.4, "borderCol": "$brass", "scaleOpacity": true },
{ "type": "text", "showIf": "roadApEnabled", "x": 404, "y": 28, "text": "{apMode}", "font": "Bahnschrift", "fontSize": 13, "bold": true, "color": "$ivory" },
{ "type": "text", "showIf": "roadApActive",  "x": 404, "y": 50, "text": "{apState}", "font": "Segoe UI",   "fontSize": 9.5, "bold": true, "color": "$emerald" },
{ "type": "text", "showIf": "roadApStandby", "x": 404, "y": 50, "text": "STANDBY",   "font": "Segoe UI",   "fontSize": 9.5, "bold": true, "color": "$muted" }
```

**3. Display Live Radio Station + Scrolling Song & Artist (`land_w3_analog` / `land_w3_digital`):**
Use `hasRadioTrack` to show `{radioStation}` on a crisp top line with `{radio}` (formatted `"ARTIST - Song"`) scrolling via `marquee` below, falling back cleanly when the radio is off or on talk radio!

---

### Recipe B: Two-Way Center-Zero Bars (EV Regen/Power & Road Grade)

Some telemetry values go **both negative and positive** (`-1.0` to `+1.0`), like EV Regenerative Braking vs. Power Output (`evPowerFrac`), Lateral G-Force (`latGFrac`), or Truck Road Grade (`commGradeFrac`).

Just set **`"centerZero": true`** and give it a **`"negCol"`** (left/negative color) alongside **`"color"`** (right/positive color):

```json
{
  "type": "bar",
  "x": 24, "y": 38, "w": 312, "h": 12, "cornerR": 4,
  "centerZero": true,
  "bind": "evPowerFrac",
  "color": "$brass",
  "negCol": "$emerald",
  "trackCol": "$track"
}
```
When braking/regenerating, the bar fills **left** from the center in emerald; when accelerating, it fills **right** from the center in brass. The exact same `"centerZero": true` property works on `"arc"` too!

---

### Recipe C: Automatic Shared Widgets (Zero Copy-Paste Across Vehicle Types)

Several widgets appear across multiple vehicle types (for example, the **Infotainment Bar** appears on all 8 domains, and the **GPS Nav Bar** appears on Land, Motorcycles, Commercial, and Emergency).

You do **not** need to copy-paste them 8 times! `1World-Dashboard` checks in this order automatically:
1. **Infotainment Bar** (all 8 domains): exact domain key -> `shared_infotainment_<analog|digital>` -> `land_w3_<analog|digital>`
2. **GPS Nav Bar** (Land, Moto, Commercial, Emergency): exact domain key -> `shared_gps_<analog|digital>` -> `land_w4_<analog|digital>`
3. **Speed Limit & Perf** (Land, Moto, Commercial, Emergency): exact domain key -> `shared_perf_<analog|digital>` -> `land_w2_<analog|digital>`
4. **Altimeter & VSI / Air Compass** (Planes & Helicopters): exact domain key -> `shared_altvsi_<...>` / `shared_aircompass_<...>` -> `air_w2_<...>` / `air_w3_<...>`

So designing `land_w3_analog` and `land_w3_digital` once automatically skins the Infotainment Bar across Cars, Boats, Planes, Helicopters, Motorcycles, Semis, Emergency Cruisers, and Trains — while still letting you override any single vehicle type later if you want!

---

### Recipe D: PNG Artwork Checklist (Photoshop / GIMP / Figma)

If you are drawing custom PNG graphics:
1. **Always export 32-bit transparent PNGs** (RGBA with transparent background — never solid black/white rectangles unless intentional).
2. **Match your widget's canvas size** (or export at `2×` resolution for extra crispness when players scale widgets up — e.g. draw a `640×600` PNG for a `320×300` widget and set `"w": 320, "h": 300` in JSON).
3. **Drawing a Rotating Needle PNG:**
   - Use the **exact same canvas aspect/dimensions** as your dial (e.g. `320×300`).
   - Place the needle's rotation hub at the exact `(pivotX, pivotY)` coordinates (`160, 126` in our tutorial).
   - **Always draw the needle pointing straight RIGHT (`3 o'clock = 0°`)!** If you draw it pointing straight up (`12 o'clock`), it will be off by `90°` in-game (you can fix that by either rotating the PNG `90°` clockwise or subtracting `90` from `startDeg`).
4. **Drawing a Clipped Bar PNG (`clipMode`):**
   - Draw the bar at **100% full**, tightly cropped to its exact bar rectangle (e.g. `152×14`). The engine smoothly crops it in real time based on `bind` and `clipMode` (`leftToRight`, `rightToLeft`, `bottomToTop`, `topToBottom`, or `centerBiDir`).
5. **Respect Low Opacity (`25%` Test):**
   - Put `"scaleOpacity": true` on background plates, dial faces, and dark tracks.
   - Put `"scaleOpacity": false` on needles, active bar fills, shift lights, and foreground glass rims.
   - Always test your theme at **both `92%` and `25%` Opacity** in-game!

---

## Part 4: Troubleshooting & Common Mistakes

If your pack doesn't show up or a widget/menu theme looks wrong after clicking **`System -> Appearance & Theme Packs -> Reload Theme Packs`**, press **`~` (Tilde)** in-game to open the **1World Diagnostic Console** (you can even click **`Actions ▾ -> [Dashboard] Reload Theme Packs`** or type `reload` right inside the console!) or open **`plugins\1World-Dashboard.log`** in Notepad and search for **`ThemeDLC`**. The loader prints the exact filename, line number, column, and a plain-English fix hint for every problem!

| Symptom | Most Likely Cause & Fix |
| :--- | :--- |
| **Pack doesn't appear in `Theme Packs` at all** | Check that `pack.json` sits directly inside `plugins\1World-Themes\<YourFolder>\pack.json` (not nested an extra folder deep) and isn't accidentally named `pack.json.txt`. |
| **Custom Menu Theme doesn't appear in `Appearance & Theme Packs`** | Verify `"menuThemes"` is an array in `pack.json`, the relative path matches your file in `menu_themes\`, and the menu theme's `"id"` uses only lowercase `a-z`, `0-9`, `_`, or `-` (not `"core"`). |
| **`ThemeDLC warning:` syntax error in log** | Usually a missing comma between two `{ ... }` objects, an unclosed `"` quote, or a missing `]` / `}`. Check the exact line number printed in the log! |
| **Image doesn't show up** | Verify the `"src"` path is relative to your pack folder (e.g. `"assets/my_dial.png"` — never `"C:\..."` and never `"..\..."`) and matches the exact filename. |
| **Needle spins around the wrong spot or points the wrong way** | Double-check `pivotX`/`pivotY` match the hub center on your canvas, and remember `0°` points straight **Right (3 o'clock)**. |
| **Theme stays solid black at `25%` Opacity** | Add `"scaleOpacity": true` to your background `image`, `circle`, `roundedRect`, or `chamferRect` layers. |
| **Round dial stretches into an oval in the Layout Editor** | Add `"circularAnalog": true` to the widget object (right next to `"width"` and `"height"`). |

---

## Part 5: Complete Creator Reference (Cheat Sheet)

Once you've completed Parts 1 & 2, use the tables below as a fast lookup whenever you want to add new widgets, menu themes, primitives, telemetry bindings, or icons.

### 5.1 Pack Manifest (`pack.json`) & Rules

- **Security & Portability:** All `src`, `themes`, and `menuThemes` paths must be relative to your pack folder (no `C:\`, no `..`). Pack and theme `id` strings allow only `a-z`, `0-9`, `_`, and `-` (max 48 chars; `"core"` is reserved).
- **Color Formats:** `"#RRGGBB"`, `"#AARRGGBB"`, `[R, G, B]`, `[A, R, G, B]`, or `"$paletteKey"`.

| Field | Required | Description |
| :--- | :---: | :--- |
| `apiVersion` | Yes | Must be `1`. |
| `id` | Yes | Unique pack identifier (saved in `.ini` as `"pack_id:theme_id"`). Never change after release. |
| `name` | Yes | Display name shown in the `Theme Pack` menu and `[P] PACK` editor chip (max 26 chars). |
| `author` | No | Pack creator name. |
| `version` | No | Pack version string (e.g. `"1.0.0"`). |
| `fallbackTheme` | No | Built-in Core HUD theme used for omitted widgets (`Default`, `Coastline`, `StreetScene`, `BauhausGT`, `Phosphor84`, `Autobahn`, `Corsa`, `Cyber86`, `NordicGlass`, `Rustbelt`, `RetroChrome`, `ApexF1`, `Outback`, `TacticalMIL`, `Tokyo88`). |
| `themes` | Optional* | Array of relative HUD theme `.json` file paths (or inline theme objects). |
| `menuThemes` | Optional* | Array of relative Menu Theme `.json` file paths (or inline menu theme objects). See Section 5.7. |

*\*A pack must include at least one entry in `"themes"`, `"menuThemes"`, or both.*

---

### 5.2 Widget Keys & Recommended Canvas Sizes

Every widget key follows `<domain>_w<index>_<analog|digital>` (plus two dedicated EV keys: `land_ev_analog` and `land_ev_digital`).

#### Land & Sea (Full Key List)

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

#### Planes, Helicopters, Motorcycles, Commercial, Emergency & Trains

Use `<prefix>_w<index>_analog` and `<prefix>_w<index>_digital` (for example: `helicopter_w0_analog`, `helicopter_w1_digital`, `train_w0_analog`):

| Domain | Prefix | Indices | Widget Roles |
| :--- | :--- | :---: | :--- |
| **Planes** | `air` | `0–5` | `w0` Airspeed, `w1` Attitude, `w2` Altimeter/VSI, `w3` Compass, `w4` Systems, `w5` Infotainment |
| **Helicopters** | `helicopter` | `0–5` | `w0` Torque/NR, `w1` Hover Scope, `w2` Alt/VSI, `w3` Compass, `w4` Caution, `w5` Infotainment |
| **Motorcycles** | `motorcycle` | `0–5` | `w0` Speedo, `w1` Lean Angle, `w2` Warnings, `w3` Perf/Trip, `w4` GPS Nav, `w5` Infotainment |
| **Commercial** | `commercial` | `0–5` | `w0` Speed/Air PSI, `w1` Hitch & Grade, `w2` Warnings, `w3` Perf/Trip, `w4` GPS Nav, `w5` Infotainment |
| **Emergency** | `emergency` | `0–5` | `w0` Pursuit Speedo, `w1` Code 2/3 & Make Way, `w2` Warnings, `w3` Perf/Trip, `w4` GPS Nav, `w5` Infotainment |
| **Trains** | `train` | `0–3` | `w0` Loco Speed/Air, `w1` Consist & Grade, `w2` Cab Annunciator, `w3` Infotainment |

---

### 5.3 The 18 Layer Primitives

Every layer supports optional `"showIf"`, `"hideIf"`, `"scaleOpacity"`, and threshold color overrides (`warnBelow`, `alertBelow`, `warnAbove`, `alertAbove`, `warnCol`, `alertCol`).

| `type` | What It Draws & Key Properties |
| :--- | :--- |
| **`image`** | Transparent PNG (`src`, `x`, `y`, `w`, `h`). Add `pivotX`, `pivotY`, `startDeg`, `sweepDeg`, `bind` for rotating needles; or `bind` + `clipMode` (`"leftToRight"`, `"rightToLeft"`, `"bottomToTop"`, `"topToBottom"`, `"centerBiDir"`) for sliding bar fills. |
| **`rect`** | Solid or vertical-gradient (`bgTop`/`bgBot`) rectangle with optional `borderW` / `borderCol`. |
| **`roundedRect`** | Rounded rectangle (`x`, `y`, `w`, `h`, `cornerR`, `bgTop`/`bgBot` or `color`, `borderW`/`borderCol`). |
| **`chamferRect`** | 45° chamfered/octagonal cockpit panel (`x`, `y`, `w`, `h`, `chamfer`, `bgTop`/`bgBot`, `borderW`/`borderCol`). |
| **`circle`** | Radial-gradient (`bgTop` center -> `bgBot` edge) or solid circle (`cx`, `cy`, `r`, `borderW`, `borderCol`). |
| **`ring`** | Stroked circular ring (`cx`, `cy`, `r`, `thickness`, `borderCol`). |
| **`arc`** | Live swept arc (`cx`, `cy`, `r`, `startDeg`, `sweepDeg`, `thickness`, `bind`, `roundCap`, `centerZero`, `color`, `negCol`, `trackCol`). |
| **`segmentedArc`** | Discrete block arc (`segments`, `gapDeg`, `color`, `color2`, `color3`, `trackCol`). |
| **`bar`** | Horizontal or vertical (`vertical: true`) linear bar; supports `centerZero: true`. |
| **`segmentedBar`** | Discrete segmented linear bar (`segments`, `gapDeg`, `vertical`, `cornerR`, `color`, `color2`, `color3`, `trackCol`). |
| **`needle`** | Vector tapered gauge needle (`cx`, `cy`, `r`, `rInner`, `startDeg`, `sweepDeg`, `thickness`, `bind`, `color`, `hubR`, `hubCol`). |
| **`ticks`** | Radial gauge ticks & labels (`cx`, `cy`, `r`, `startDeg`, `sweepDeg`, `majorSteps`, `minorSteps`, `minVal`, `maxVal` or `"autoSpeed"`, `drawLabels`, `font`, `fontSize`, `color`, `color2`, `color3`). |
| **`text`** | Token-formatted text (`x`, `y`, `text`, `font`, `fontSize`, `bold`, `italic`, `shadow`, `align`: `"left"`/`"center"`/`"right"`, optional `bind` + thresholds). |
| **`sevenSeg`** | Classic slanted 7-segment digital readout (`x`, `y`, `fontSize`, `skew`, `text`, `color`). |
| **`ledRow`** | Horizontal row of RPM / shift indicator LEDs (`x`, `y`, `w`, `segments`, `r`, `bind`, `color`, `color2`, `color3`, `trackCol`). |
| **`marquee`** | Auto-scrolling clipped text box (`x`, `y`, `w`, `h`, `text`, `font`, `fontSize`, `align`) — ideal for `{radio}` station names. |
| **`icon`** | Built-in vector telltale icon (`icon`, `cx`, `cy`, `r` or `x`/`y`/`w`/`h`, `color`). See Section 5.6. |
| **`domainGraphic`** | Built-in live domain visual (`graphic`, `cx`, `cy`, `x`, `y`, `w`, `h`, `r`, `color`, `color2`). See Section 5.6. |

---

### 5.4 Live Telemetry Bindings (`bind`)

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

### 5.5 Text `{tokens}` & Boolean Conditions (`showIf` / `hideIf`)

#### Text `{tokens}`
- **Core Driving:** `{speed}`, `{speed3}` (zero-padded 3 digits), `{speed1}`, `{speedUnit}` (`KM/H`/`MPH`/`KTS`), `{rpm}`, `{rpmK}`, `{gear}`, `{fuelPct}`, `{engPct}`, `{bodyPct}`, `{nitroPct}`, `{thrPct}`, `{brkPct}`
- **EV:** `{evKw}`, `{evSocPct}`, `{evDrive}` (`P`/`R`/`N`/`D`)
- **Shared / Perf / Infotainment / Radio:** `{heading}`, `{cardinal}`, `{clock}`, `{temp}`, `{weather}`, `{wind}`, `{swell}`, `{radio}` (live `"ARTIST - Song"`, station name, or `"RADIO OFF"`), `{radioStation}`, `{radioArtist}`, `{radioSong}`, `{speedLimit}`, `{trip}`, `{latG}`, `{lonG}`, `{slip}`, `{roll}`, `{pitch}`
- **Console Switches:** `{convRoof}` (`TOP OPEN`/`ROOF MOVING`/`TOP CLOSED`), `{searchlight}` (`SPOT ON`/`SPOT OFF`), `{auxLights}` (`FLOOD ON`/`FLOOD OFF`)
- **Trip Computer Pro & Multi-Stop GPS:** `{tripLabel}` (active page tag), `{tripValue}` (active page value), `{tripAvg}`, `{tripTime}`, `{tripRange}`, `{gpsAction}`, `{gpsTurnDist}`, `{gpsDist}`, `{gpsEta}` (live leg ETA), `{gpsStopTag}` (`DEST`, `PIT STOP`, or `STOP 1/3`)
- **Unified Drive Assist (Cruise + Autopilot):** `{driveAssistLabel}` (combined badge + target/mode), `{apMode}` (`CALM`/`NORM`/`FAST`/`EXTR` or live Cruise target speed), `{apState}` (`STBY`/`CRUISE`/`SMART`/`ACTIVE`), `{apPace}` / `{cruiseTarget}`
- **Sea / Air / Heli:** `{depth}`, `{anchorState}`, `{alt}`, `{agl}`, `{vsi}`, `{gearState}`, `{heliNr}`, `{heliTrq}`, `{heliTailPct}`
- **Moto / Commercial / Emergency / Train:** `{leanDeg}`, `{peakLeanL}`, `{peakLeanR}`, `{gradePct}`, `{hitchState}`, `{airPsi}`, `{peakSpeed}`, `{sirenState}`, `{yielded}`, `{halted}`, `{trainNotch}`, `{trainPsi}`, `{trainTgt}`, `{trainRev}`, `{trainCars}`, `{trainGrade}`, `{trainSignal}`

#### Boolean Conditions (`showIf` / `hideIf`)
- **Drive Assist & GPS:** `roadApEnabled`, `roadApActive`, `roadApStandby`, `roadApFreeCruise`, `driveAssistClassic`, `driveAssistSmart`, `driveAssistAuto`, `gpsActive`, `gpsNoRoute`, `gpsIsPitStop`, `gpsMultiStop`, `tripProEnabled`, `tripRangeLow`
- **Console Switches & Radio:** `radioOn`, `hasRadioTrack`, `convRoofEnabled`, `convRoofOpen`, `convRoofMoving`, `searchlightEnabled`, `searchlightOn`, `auxLightsEnabled`, `auxLightsOn`
- **Core / Domain States:** `nitroFitted`, `nitroActive`, `handbrake`, `headlightsOn`, `highBeam`, `doorsLocked`, `doorAjar`, `tyreBurst`, `lowFuel`, `lowEngine`, `redline`, `overSpeed`, `sirenActive`, `emgCode23Enabled`, `emgCode2`, `emgCode3`, `wheelie`, `motoFrontBurst`, `motoRearBurst`, `trailerAttached`, `trainEBrake`, `trainAtStation`, `trainWhistle`, `trainRevActive`, `evRegen`, `evReady`, `boatAnchored`, `shallowWater`, `stallWarn`, `pullUpWarn`, `gearDown`, `gearUp`, `heliMainBroken`, `heliTailBroken`, `engineRunning`.

---

### 5.6 Built-In Icons & Domain Graphics

- **`icon` values:** `headlight`, `parkBrake`, `doorLock`, `tpms`, `gpsManeuver`, `autoCruise`, `evBattery`, `anchor`, `propeller`, `hull`, `boatTop`, `boatStern`, `motoTyreFront`, `motoTyreRear`, `wheelie`, `airTank`, `trailerHitch`, `beacon`, `threeGreenGear`.
- **`domainGraphic` values:** `tiltingBike`, `semiRig`, `consistTrain`, `makeWayHighway`, `seabedSonar`, `artificialHorizon`, `hoverScope`, `odometerDrum`, `analogClock`.

---

### 5.7 Custom Menu Theme (`menuThemes`) Complete Property Reference

Every menu theme JSON object inside `"menuThemes"` (either as a relative `.json` file path or inline object) supports these top-level properties:

| Property | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `id` | string | *(required)* | Unique ID within the pack (`a-z`, `0-9`, `_`, `-`). Saved in `.ini` as `"pack_id:menu_id"`. |
| `name` | string | `id` | Display name shown in `Appearance & Theme Packs -> Menu Theme` (max 22 chars). |
| `base` | string | `"SunsetGlass"` | Built-in skin to inherit unspecified properties from — any of the 6 Originals (`SunsetGlass`, `CoastalMist`, `ArtDeco`, `MidnightNeon`, `CarbonSport`, `FrostClear`) or 15 HUD-Matched skins (`Default` .. `Tokyo88`). |
| `chamfered` | bool | *(from base)* | `false` = smooth rounded glass corners; `true` = precision 45° chamfered bevels. |
| `decoTicks` | bool | *(from base)* | `true` adds subtle Art Deco L-ticks at the bottom corners of major menu panels. |
| `cornerRadius` | number | *(from base)* | Outer corner radius / chamfer depth in logical pixels (`0` to `24`). |
| `swatch` | color | `accent1` | Preview dot color shown next to the theme name in `Appearance & Theme Packs -> Menu Theme`. |
| `palette` | object | `{}` | Optional named color variables (referenced inside `colors` using `"$key"`). |
| `colors` | object | `{}` | Any subset of the 24 color slots below (all omitted slots inherit from `base`; cursor slots auto-derive from `bgTop`/`accent1`/`accent2` if omitted). |
| `console` | object | *(auto-derived)* | Optional `v4.3.0+` color overrides for the **1World Diagnostic Console (`~`)** log area (omitted keys auto-derive cleanly from your menu colors). |

#### Menu Theme `"colors"` Slots

| Key | Where It Appears |
| :--- | :--- |
| `bgTop`, `bgBot` | Vertical translucent frosted-glass panel gradient (Quick Menu, Quick Nav, Editor Toolbar, Info Cards, Capsules). |
| `sheenTop`, `sheenBot` | Soft top-down acrylic reflection layered over `bgTop`/`bgBot`. |
| `rim` | Outer `1.25px` glass border around panels. |
| `specTop` | Crisp `1px` specular bevel highlight along the top glass edge. |
| `accent1`, `accent2` | Primary & secondary signature gradient accents (top signature bar, active tabs, selected indicators, sliders, action buttons). |
| `inkOnAccent` | Text/icon color rendered on top of solid `accent1` pills & buttons (use dark ink on bright pastels/gold, white on deep crimson/magenta). |
| `text`, `muted`, `dim` | Primary labels/headers, secondary hints/subtitles, and disabled/inactive labels. |
| `divider` | Hairline horizontal section separators. |
| `rowFill`, `hovFill`, `selFill` | Subtle borderless tonal fills for alternating/unselected rows, hovered rows, and the active selected row. |
| `chipBg`, `chipActBg` | Unselected and active frosted-glass pill/chip fills (top tabs, Editor Toolbar chips, keybind pills). |
| `descBg` | Recessed translucent glass fill for the bottom description strip & Editor Toolbar active-widget status bar. |
| `warn` | Alert capsules, warning badges, and Off/Cancel highlights (also accepts alias `warnCol`). |
| `gold` | Pit-stop queue tags & active stop highlight in Quick Nav (also accepts alias `goldCol`). |
| `cursorFill` | Smoked frosted-glass interior fill of the custom in-menu pointer cursor *(optional — auto-derived from `bgTop` if omitted)*. |
| `cursorBorder` | Crisp luminous outer rim of the custom pointer cursor *(optional — auto-derived from `accent1` if omitted)*. |
| `cursorAccent` | Secondary inner-notch bevel glint on the custom pointer cursor *(optional — auto-derived from `accent2` if omitted)*. |

#### Optional `"console"` Overrides *(1World Diagnostic Console `~`, `v4.3.0+`)*

Every `"menuThemes"` entry automatically themes the `~` Diagnostic Console with zero extra JSON. If you want custom terminal/log colors, add an optional `"console"` object (or place the `console*` keys directly inside `"colors"`):

| Key *(or Alias)* | Where It Appears |
| :--- | :--- |
| `bg` *(or `consoleBg`)* | Recessed translucent log viewport background behind monospace log lines. |
| `ok` *(or `consoleOk`)* | `[OK]` success log lines (startup ready, pack loaded, settings saved). |
| `info` *(or `consoleInfo`)* | `[INFO]` general status & telemetry summary lines. |
| `tip` *(or `consoleTip`)* | `[TIP]` helpful hints & creator fix suggestions. |
| `warn` *(or `consoleWarn`)* | `[WARN]` non-fatal warnings & compatibility notices. |
| `error` *(or `consoleErr`)* | `[ERROR]` error lines & Theme DLC syntax/asset failures. |
| `selection` *(or `consoleSel`)* | Highlight backdrop when dragging across text character-by-character to copy. |
