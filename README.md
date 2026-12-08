# AssaultCube Promod

**AssaultCube Promod** is a modern, competitive-focused client built on **AssaultCube v1.3.0.2 (Lockdown Edition)**—designed for crisp gunplay, customizable HUD & crosshairs, fair competitive play, and powerful demo analysis across **Windows**, **Linux**, and **macOS**.

---

## Screenshots

<!-- Add your screenshots here once uploaded, for example:
![In-Game HUD & Minimap](screenshots/hud_preview.png)
![Modern Sniper Scope & Crosshair](screenshots/sniper_scope.png)
![Demo Scrubber & Scoreboard Flags](screenshots/demo_ui.png)
-->
*Screenshots coming soon.*

---

## Key Features

### Modern Crosshair & Sniper Scope Engine
- **Procedural Crosshairs (`crosshairvers 0`)**: Fully customizable shapes, length, gap, thickness, outlines, center dot, T-hair, dynamic spread, RGBA colors, and per-weapon profiles (`xhairperweapon`).
- **Modern Sniper Scope**: Anti-aliased aperture mask (`drawmodernscope`), customizable scope radius, peripheral reticles, sniper hitmarkers, and live visual previews directly inside the Settings menu.
- **Legacy Mode Preserved**: Prefer classic AssaultCube crosshairs and scope? Switch anytime with `crosshairvers 1`.

### Customizable HUD & Minimap
- **Modern Radar & Minimap**: Textured or RGB minimap styles, customizable borders/outlines, rotation modes, aspect-ratio-aware HUD scaling, and radar height sync.
- **Competitive HUD Overlays**:
  - Team-colored, radar-aware live player counter (`showplayersnumber`).
  - Movement key visualizer (`showmovement`), player stats overlay (`showplayerstats`), and color-coded FPS & Ping display.
  - Smooth, flicker-free speedo (`showspeed`) and weapon viewmodel offsets (`hudgunyaw` / `hudgunpitch`).

### Competitive Gameplay & Fog of War
- **Fog of War**: Built-in visibility-based Fog of War during multiplayer matches (with a `fogofwar` toggle available in demo playback to compare visibility).
- **1-Click Team-Spectate Spawning**: Spawning from `TEAM_CLA_SPECT` or `TEAM_RVSF_SPECT` puts you straight into your chosen team in a single click—no random team switches or extra spectator step.
- **Accurate Spectated Quickscopes**: Fast sniper quickscopes render cleanly for spectators and in demo recordings.
- **Akimbo & Scope Fixes**: Dedicated akimbo world model, fixed akimbo pickup weapon switching, and fixed scoped wall-occlusion rendering.

### Advanced Demo Player & Analysis Suite
- **Interactive Demo UI**: Clickable timeline scrubber bar, `demostep`, `seekpct`, `rewinddemo`, `nextdemo` / `prevdemo`, and `demoloop`.
- **Demo Bookmarks (`.bmk`)**: Save, list, search, and jump straight to key moments (`addbookmark`, `gotobookmark`, `demojump`, `curtimeremaining`).
- **Demo Browser & Analysis Overlays**: Headless `.dmo` metadata cards plus demo-only inspection tools including `rendersnaplines`, `nadetrajectory`, `wallhack`, and 3D hit-registration visualization (`dbghbox`).

### Built-in Country Flags & GeoIP
- **Scoreboard & Connect Flags**: Automatic country flags (`showcountryflags`) on the scoreboard and connect messages—no external user scripts required.
- **Built-in `geoip` & `geoipall` Commands**: Look up player name, CN, country flag, country name, IP, and teamkills directly from the in-game console.

### Audio, Input & Quality-of-Life
- **Killsound (`S_KILLSOUND`)**: Crisp audio feedback on enemy kills.
- **Scope Sensitivity Scaling (`scopesensscale`)** & **SDL2 High-Precision Mouse Input** with HiDPI support.
- **Customizable Chat Colors** (`teamcolormessages`, `setchatcolor`, `setteamchatcolor`, `setpmcolor`) and automatic audio muting when unfocused.

---

## Download & Installation

1. Go to the **[Releases](../../releases)** page and download the package for your operating system:
   - **Windows**: `*.exe` installer (or portable archive)
   - **Linux**: `*.tar.bz2` archive
   - **macOS**: `*.dmg` disk image
2. **Windows**: Run the installer and launch **AssaultCube Promod** from the Start Menu or Desktop shortcut.
3. **Linux**:
   ```bash
   tar -xjf AC_Promod_*.tar.bz2
   cd AC-Promod
   ./assaultcube.sh
   ```
4. **macOS**: Open the `.dmg` file and drag **AssaultCube** into your **Applications** folder.

---

## Useful Console Commands

| Command / Cvar | Description |
| :--- | :--- |
| `crosshairvers 0 / 1` | Switch between Modern (`0`) and Legacy (`1`) crosshairs & sniper scope |
| `geoip <cn>` / `geoipall` | Display player GeoIP info (flag, country, IP, teamkills) |
| `showcountryflags 1 / 0` | Toggle country flags on scoreboard and connect messages |
| `showplayersnumber 1 / 0` | Toggle live team-colored player count HUD |
| `fogofwar 1 / 0` | Toggle Fog of War preview during **demo playback** |
| `addbookmark` / `gotobookmark` | Save and jump to timestamps in demos |

---

## Credits

Built on **AssaultCube** by Rabid Viper Productions.
