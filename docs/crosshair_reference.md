# AssaultCube Modern Crosshair System: Reference & Command Guide

## 1. Overview & Architecture

AssaultCube v1.3.0.2 features two distinct crosshair architectures selectable via `crosshairvers`:
- **`crosshairvers 0` (Modern Procedural Crosshair Engine)**:
  - Resolution-independent integer pixel snapping (1:1 screen pixel clarity from 720p to 4K).
  - Floating-point CVARs (`FVARP`) for sub-pixel customization.
  - Multi-geometry shapes: Crosshair, Box/Square, and Circle.
  - Arbitrary hardware angle rotation (`xhairrotate`).
  - AC-accurate dynamic continuous-fire burst spread (recoil-only, movement unaffected).
  - 5 scoped sniper reticle styles with fine line, duplex, and mil-dot options.
  - Precision 4-branch diagonal hitmarkers with optional center dot.
  - Real-time CS2-style in-menu live preview with high-contrast tactical backdrop.
  - Ultra-efficient per-weapon customization (~430 bytes total RAM, zero variable bloat).
  - Standalone profile save/load (`config/crosshairs/*.cfg`) and one-click clipboard export.
- **`crosshairvers 1` (Legacy Stock AC System)**:
  - Preserves the original sprite/texture based crosshair behavior with 100% fidelity.

---

## 2. Command & Variable Reference

### Core Engine & System Controls
| Command / Variable | Type | Default | Range | Description |
| :--- | :--- | :--- | :--- | :--- |
| `crosshairvers` | `VARP` | `0` | `0..1` | Selects active crosshair engine (`0` = Modern Procedural, `1` = Legacy Stock). |
| `xhairperweapon` | `VARP` | `0` | `0..1` | Enables independent per-weapon crosshair customization overrides. |
| `selectweapxhair` | `Command` | - | `<weapon \| master>` | Selects the active target weapon in console/menus to customize. |
| `toggleweapcustom`| `Command` | - | `[0 \| 1]` | Toggles whether the currently selected weapon uses a custom override or inherits Master. |
| `weapcustom` | `Command` | - | - | Queries if currently selected weapon has an active override (`1` = yes, `0` = inherits). |
| `exportcrosshair` | `Command` | - | - | Copies current crosshair configuration snippet to the OS clipboard and prints to console. |
| `savecrosshairprofile` | `Command`| - | `<name>` | Saves all modern crosshair and per-weapon settings to `config/crosshairs/<name>.cfg`. |
| `loadcrosshairprofile` | `Command`| - | `<name>` | Loads and applies a saved crosshair profile from `config/crosshairs/<name>.cfg`. |

---

### Modern Base Crosshair Settings
All spatial dimensions utilize `FVARP` to permit fine-grained decimal values.

| Variable | Type | Default | Range | Description |
| :--- | :--- | :--- | :--- | :--- |
| `xhairshape` | `VARP` | `0` | `0..2` | Crosshair geometry: `0` = Standard 4-Bar / T-Hair, `1` = Box / Square, `2` = Circle. |
| `xhairsize` | `FVARP` | `1.5` | `0.1 .. 20.0` | Line thickness in physical pixels. |
| `xhairlength` | `FVARP` | `6.0` | `0.0 .. 100.0` | Arm length in physical pixels (or radius for box/circle). |
| `xhairgap` | `FVARP` | `4.0` | `0.0 .. 100.0` | Center gap distance from screen center. |
| `xhairrotate` | `FVARP` | `0.0` | `-360.0 .. 360.0` | Rotation angle in degrees (hardware OpenGL rotation). |
| `xhairdot` | `VARP` | `0` | `0..1` | Toggles rendering of the center dot. |
| `xhairdotsize` | `FVARP` | `1.5` | `0.1 .. 20.0` | Center dot radius in physical pixels. |
| `thairenabled` | `VARP` | `0` | `0..1` | T-crosshair mode (omits top vertical arm when `xhairshape == 0`). |
| `xhairdynamic` | `VARP` | `0` | `0..1` | Enables dynamic crosshair expansion based strictly on weapon continuous fire bursts. |

#### Crosshair Colors & Outlines
| Variable | Type | Default | Range | Description |
| :--- | :--- | :--- | :--- | :--- |
| `xhaircolor_r` | `VARP` | `255` | `0..255` | Red color component of the inner crosshair. |
| `xhaircolor_g` | `VARP` | `255` | `0..255` | Green color component of the inner crosshair. |
| `xhaircolor_b` | `VARP` | `255` | `0..255` | Blue color component of the inner crosshair. |
| `xhairalpha` | `VARP` | `255` | `0..255` | Transparency / alpha component of the inner crosshair. |
| `xhairoutline` | `VARP` | `1` | `0..1` | Toggles outer contrast border outline. |
| `xhairoutlinesize`| `FVARP` | `1.0` | `0.1 .. 10.0` | Outline border thickness in physical pixels. |
| `xhairoutlinecolor_r` | `VARP` | `0` | `0..255` | Red color component of the outline. |
| `xhairoutlinecolor_g` | `VARP` | `0` | `0..255` | Green color component of the outline. |
| `xhairoutlinecolor_b` | `VARP` | `0` | `0..255` | Blue color component of the outline. |
| `xhairoutlinealpha` | `VARP` | `255` | `0..255` | Alpha component of the outline. |
| `xhairglow` | `VARP` | `0` | `0..1` | Toggles additive bloom/glow around modern crosshair elements. |
| `xhairglowintensity` | `VARP` | `50` | `0..100` | Glow bloom intensity percentage (applied on top of crosshair color). |

---

### Modern Scoped Sniper Reticle Settings
Scoped sniper crosshairs only render while aiming down the scope. Hipfire crosshairs for sniper rifles are strictly prohibited and disabled.

| Variable | Type | Default | Range | Description |
| :--- | :--- | :--- | :--- | :--- |
| `xhairsniperreticle` | `VARP` | `1` | `0..4` | Reticle style: `0` = Dot Only, `1` = Fine Crosshair, `2` = Duplex, `3` = Mil-Dot, `4` = Circle-Dot. |
| `xhairsniperdot` | `VARP` | `1` | `0..1` | Toggles center aiming dot inside scope. |
| `xhairsniperdotsize`| `FVARP` | `2.0` | `0.1 .. 20.0` | Scope center dot radius in pixels. |
| `xhairsniperlinethick`| `FVARP` | `1.0` | `0.1 .. 10.0` | Scope reticle line thickness in pixels. |
| `xhairsniperlinelen` | `FVARP` | `160.0` | `0.0 .. 500.0` | Scope reticle line length in pixels. |
| `xhairsniperlinegap` | `FVARP` | `0.0` | `0.0 .. 100.0` | Center gap offset before reticle lines start. |
| `xhairsnipercolor_r` | `VARP` | `255` | `0..255` | Red color component of the scope reticle. |
| `xhairsnipercolor_g` | `VARP` | `0` | `0..255` | Green color component of the scope reticle. |
| `xhairsnipercolor_b` | `VARP` | `0` | `0..255` | Blue color component of the scope reticle. |
| `xhairsniperalpha` | `VARP` | `255` | `0..255` | Alpha transparency of the scope reticle. |
| `xhairsniperoutline` | `VARP` | `1` | `0..1` | Toggles scope reticle outline border. |
| `xhairsniperoutlinesize`| `FVARP` | `1.0` | `0.1 .. 10.0` | Scope outline thickness in pixels. |
| `xhairsniperoutlinecolor_r`| `VARP` | `0` | `0..255` | Red outline color. |
| `xhairsniperoutlinecolor_g`| `VARP` | `0` | `0..255` | Green outline color. |
| `xhairsniperoutlinecolor_b`| `VARP` | `0` | `0..255` | Blue outline color. |
| `xhairsniperoutlinealpha`| `VARP` | `255` | `0..255` | Outline transparency. |
| `showsniperhitmarker`| `VARP` | `0` | `0..1` | Enables scoped sniper hitmarker (changes center dot color on hit; unscoped hits never trigger hitmarkers). |
| `xhairsniperhitcolor_r`| `VARP` | `255` | `0..255` | Red color of scoped sniper hit dot. |
| `xhairsniperhitcolor_g`| `VARP` | `0` | `0..255` | Green color of scoped sniper hit dot. |
| `xhairsniperhitcolor_b`| `VARP` | `0` | `0..255` | Blue color of scoped sniper hit dot. |
| `xhairsniperhitcolor_a`| `VARP` | `255` | `0..255` | Alpha of scoped sniper hit dot. |
| `xhairsniperhitglow` | `VARP` | `0` | `0..1` | Toggles additive bloom/glow for scoped hitmarker center dot. |
| `xhairsniperhitglowintensity`| `VARP`| `50`| `0..100`| Scoped hitmarker glow intensity percentage. |
| `xhairsniperglow` | `VARP` | `0` | `0..1` | Toggles additive bloom/glow around scoped sniper reticle. |
| `xhairsniperglowintensity`| `VARP` | `50` | `0..100` | Scope reticle glow bloom intensity percentage. |

---

### Hitmarker Settings
Hitmarkers display a diagonal confirmation indicator upon inflicting damage to an opponent.

| Variable | Type | Default | Range | Description |
| :--- | :--- | :--- | :--- | :--- |
| `showhitmarker` | `VARP` | `0` | `0..1` | Master toggle for modern hitmarkers (disabled by default). |
| `hitmarkertime` | `VARP` | `250` | `50..1000` | Duration of hitmarker fadeout in milliseconds. |
| `hitmarkersize` | `FVARP` | `1.5` | `0.0 .. 20.0` | Line thickness of the diagonal branches in pixels (set to 0 for dot only). |
| `hitmarkergap` | `FVARP` | `4.0` | `0.0 .. 50.0` | Distance from crosshair center to start of diagonal ticks. |
| `hitmarkerlength`| `FVARP` | `6.0` | `0.0 .. 50.0` | Length of each diagonal tick branch in pixels (set to 0 for dot only). |
| `hitmarkerdot` | `VARP` | `0` | `0..1` | Toggles an optional center dot indicator during hit confirmation. |
| `hitmarkerdotsize`| `FVARP` | `1.5` | `0.1 .. 10.0` | Radius of the hitmarker center dot in pixels. |
| `hitmarkercolor_r` | `VARP` | `255` | `0..255` | Red color component for hit confirmation (white default). |
| `hitmarkercolor_g` | `VARP` | `255` | `0..255` | Green color component. |
| `hitmarkercolor_b` | `VARP` | `255` | `0..255` | Blue color component. |
| `hitmarkercolor_a` | `VARP` | `255` | `0..255` | Alpha opacity at maximum peak intensity. |
| `hitmarkeroutline` | `VARP` | `1` | `0..1` | Toggles high-contrast non-overlapping border outline for hitmarkers. |
| `hitmarkeroutlinesize` | `FVARP` | `1.0` | `0.1 .. 10.0` | Thickness of the hitmarker outline border in pixels. |
| `hitmarkeroutlinecolor_r` | `VARP` | `0` | `0..255` | Hitmarker outline red color component. |
| `hitmarkeroutlinecolor_g` | `VARP` | `0` | `0..255` | Hitmarker outline green color component. |
| `hitmarkeroutlinecolor_b` | `VARP` | `0` | `0..255` | Hitmarker outline blue color component. |
| `hitmarkeroutlinealpha` | `VARP` | `225` | `0..255` | Hitmarker outline alpha opacity. |
| `hitmarkerstyle` | `VARP` | `0` | `0..1` | Hitmarker geometric style (`0` = Classic diagonal cross bars, `1` = Outward diagonal triangular darts). |
| `hitmarkerteamsign` | `VARP` | `0` | `0..1` | Toggles red friendly-fire warning color for hitmarkers (disabled by default). |
| `xhairhideonhit` | `VARP` | `0` | `0..1` | Temporarily suppresses normal crosshair while hitmarker is active, restoring it upon fade. |
| `hitmarkerglow` | `VARP` | `0` | `0..1` | Toggles additive bloom/glow around hitmarker arms and dot. |
| `hitmarkerglowintensity`| `VARP` | `50` | `0..100` | Hitmarker glow intensity percentage (applied on top of hitmarker color). |
| `testhitmarker` | `Command` | - | `[0 \| 1]` | Plays hitmarker audio & visual feedback (`0` = normal, `1` = teammate warning). |

*Note: When `hitmarkerteamsign` is enabled, teammate hits override the hitmarker color to red `(255, 50, 50)` as a friendly-fire warning. Similarly, `crosshairteamsign` controls teammate warning signs for standard crosshairs and sniper scopes (both default to 0).*

---

## 3. Per-Weapon Customization Architecture

Instead of registering 130+ variables into the engine symbol table, AssaultCube stores per-weapon configurations inside a flat, cache-friendly C++ array:
```cpp
struct moderncrosshaircfg weap_xhair[NUMGUNS];
```
- **Inheritance Fallback**: When `xhairperweapon` is enabled, a weapon checks its `custom` override flag. If `custom == 0`, it inherits from the master settings with zero memory or branching overhead.
- **Single-Line Serialization**:
  When settings are saved (`saved.cfg`), only weapons that have active custom overrides are written via:
  ```
  setweapxhair <weapon> <custom> <size> <len> <gap> <dot> <dotsize> <r> <g> <b> <a> <outline> <outlinesize> <or> <og> <ob> <oa> <shape> <rotate> <dynamic> <thair>
  ```
  If no weapons have custom overrides, 0 lines are added to `saved.cfg`.

---

## 4. Presets & Example Configurations

### Classic Green Crosshair (Default)
```
crosshairvers 0; xhairshape 0; xhairsize 1.5; xhairlength 6.0; xhairgap 4.0; xhairdot 0; xhaircolor_r 0; xhaircolor_g 255; xhaircolor_b 0; xhairalpha 255; xhairoutline 1; xhairoutlinesize 1.0; xhairrotate 0; xhairdynamic 0; thairenabled 0
```

### CS Pro Cyan Static
```
crosshairvers 0; xhairshape 0; xhairsize 1.0; xhairlength 4.0; xhairgap 2.0; xhairdot 0; xhaircolor_r 0; xhaircolor_g 255; xhaircolor_b 255; xhairalpha 255; xhairoutline 1; xhairoutlinesize 1.0; xhairrotate 0; xhairdynamic 0; thairenabled 0
```

### Clean Red Center Dot
```
crosshairvers 0; xhairshape 0; xhairsize 1.0; xhairlength 0.0; xhairgap 0.0; xhairdot 1; xhairdotsize 2.0; xhaircolor_r 255; xhaircolor_g 30; xhaircolor_b 30; xhairalpha 255; xhairoutline 1; xhairoutlinesize 1.0; xhairrotate 0; xhairdynamic 0; thairenabled 0
```

### Tactical Box
```
crosshairvers 0; xhairshape 1; xhairsize 1.5; xhairlength 8.0; xhairgap 5.0; xhairdot 0; xhaircolor_r 255; xhaircolor_g 200; xhaircolor_b 0; xhairalpha 255; xhairoutline 1; xhairoutlinesize 1.0; xhairrotate 0; xhairdynamic 0; thairenabled 0
```

### Clean Circle
```
crosshairvers 0; xhairshape 2; xhairsize 1.5; xhairlength 6.0; xhairgap 6.0; xhairdot 1; xhairdotsize 1.5; xhaircolor_r 100; xhaircolor_g 220; xhaircolor_b 255; xhairalpha 255; xhairoutline 1; xhairoutlinesize 1.0; xhairrotate 0; xhairdynamic 0; thairenabled 0
```
