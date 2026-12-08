# AssaultCube: Promod

**AssaultCube: Promod** is a modern, competitive-focused client built on **AssaultCube v1.3.0.2 (Lockdown Edition)**—designed for crisp gunplay, customizable HUD & crosshairs, fair competitive play, and powerful demo analysis across **Windows**, **Linux**, and **macOS**.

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
- **Modern Sniper Scope**: Anti-aliased aperture mask, customizable scope radius, peripheral reticles, sniper hitmarkers, and live visual previews directly inside the Settings menu.
- **Legacy Mode Preserved**: Prefer classic AssaultCube crosshairs and scope? Switch anytime with `crosshairvers 1`.

---

### Customizable HUD & Minimap
- **Modern Radar & Minimap**: Textured or RGB minimap styles, customizable minimap borders/outlines, minimap rotation modes, aspect-ratio-aware HUD scaling, and radar height sync (`radarheightsync`).
- **Competitive HUD Overlays**:
  - Team-colored, radar-aware live player counter (`showplayersnumber`).
  - Movement key visualizer (`showmovement`), & Spectator Ping display.
  - Smooth speedo (`showspeed`) and weapon viewmodel offsets (`hudgunyaw` / `hudgunpitch`).
  - Team colored kill messages (`teamcolormessages`)
  - Dynamic health and armor bars with smooth gradient (`showstatusbars`)

---

### Competitive Gameplay & Fog of War
- **Fog of War**: Built-in visibility-based Fog of War during multiplayer matches (with a `fogofwar` toggle available in demo playback to compare visibility).
- **Team-Spectator Spawning**: Spawning from `TEAM_CLA_SPECT` or `TEAM_RVSF_SPECT` puts you straight into your chosen team in a single click—no random team switches or extra spectator step.
- **Accurate Spectated Quickscopes**: Fast sniper quickscopes render cleanly for spectators and in demo recordings.
- **Akimbo & Scope Fixes**: Dedicated akimbo world model, fixed akimbo pickup weapon switching, and fixed scoped wall-occlusion rendering.

---

### Advanced Demo Player & Analysis Suite
- **Interactive Demo UI**: Clickable timeline scrubber bar, `demostep`, `seekpct`, `rewinddemo`, `nextdemo` / `prevdemo`, and `demoloop`.
- **Demo Bookmarks (`.bmk`)**: Save, list, search, and jump straight to key moments (`addbookmark`, `gotobookmark`, `curtimeremaining`).
- **Demo Browser & Analysis Overlays**: Headless `.dmo` metadata cards plus demo-only inspection tools including `rendersnaplines`, `nadetrajectory`, `wallhack`, `radarhack`, `showplayerstats` and improved hitbox with hit-registration visualization (`dbghbox`).

---

### Built-in Country Flags & GeoIP
- **Scoreboard & Connect Flags**: Display country flags (`showcountryflags`) of players on the scoreboard and connect messages.
- **Built-in `geoip` & `geoipall` Commands**: Look up player name, CN, country flag, country name, IP, and teamkills directly from the in-game console without requiring the geoip script.

---

### Audio, Input & Quality-of-Life
- **Killsound (`S_KILLSOUND`)**: Crisp audio feedback on enemy kills.
- **Customizable Chat Colors** (`teamcolormessages`, `setchatcolor`, `setteamchatcolor`, `setpmcolor`) and automatic audio muting when unfocused.

---

### Bug Fixes
- Fixed rendering issues where walls appear at FOV higher than 100
- Game audio is muted when game window is minimized or inactive
- Separate akimbo world model for the playermodel when using akimbo
- Fixed scoping bug where sometimes a scope is not shown when spectating a player, even when the player was scoping
- Fixed wall disappearing in edges in lower scopefov while scoping
- Fixed the persistent spectator bug when rewinding or fast-forwarding in demo
- Fixed random spawning from TEAM_CLA_SPECT or TEAM_RVSF_SPECT. TEAM_CLA_SPECT will spawn as TEAM_CLA, and TEAM_RVSF_SPECT will spawn as TEAM_RVSF when trying to respawn.
- Fixed akimbo switch bug, where switching to pistol while picking akimbo will still have pistol instead of akimbo.
- Fixed PM truncation bug where part of the PM will not be sent.
- Fixed PM command execution bug where ';' literal was treated as command and would execute commands.
- `showspeed` now shows actual player speed.
- Respawn timer continues to show even when spectating teammates.

---

## Credits

Built on **AssaultCube** by Rabid Viper Productions.
