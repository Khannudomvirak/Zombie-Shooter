# Zombie Shooter 3D

A browser-based 3D FPS zombie survival game built with Three.js (r128, inlined — no build step).

## Play

Open `index.html` in a desktop browser, or `mobile.html` on a phone.
Play on [GitHub Pages](https://khannudomvirak.github.io/Zombie-Shooter/).

Both files run offline: Three.js is inlined in each HTML file.

## Desktop UI (`index.html`)

- **Sidebar start screen** with navigation to the **Black Market**, **Equipment**, and a dedicated **Map** screen.
- **Black Market**: buy permanent upgrades with scrap earned from kills.
- **Map**: separate tactical overview screen showing the same arena radar as the HUD map feed - structures/obstacles, operative position/facing, hostiles, toxic hostiles, and supply drops - with a legend and sector intel.
- **Expanded sector**: 15 buildings plus abandoned cars, fallen logs, big rocks, bushes, barriers, crates, trees, and lamps spread across the 90x90m arena; all solid props collide and appear on the Map/radar feed.
- **Jumping over props**: jumping clears low obstacles - logs, bushes, crates, barriers, and car bodies - when your feet rise above them (sprint for wider props like cars). Buildings, trees, lamps, and big rocks stay solid.
- **Equipment** (the Armory screen): pick a weapon from the left category list or bottom weapon cards, view its large preview and live stat bars (damage, RPM, mobility, accuracy, reload, ammo), select an attachment tile (thermal scope, suppressor, extended mag), then use the green **UPGRADE** button to buy/mount it or **EQUIPPED** to unequip. Stats shown in the menu come from the live weapon values.
- **Settings**: mouse sensitivity, volume, and field of view.
- **Tactical HUD**: radar, health, wave counter, weapon slots, ammo, survival timer, damage direction indicator, and hit markers.
- **Mission Failed** summary: kills, accuracy, wave reached, and scrap earned.
- Progress (scrap, upgrades, attachments) is saved in the browser under `deadSectorProgress_v1`. Clear that key to reset.

Gameplay feedback: headshots deal 3x damage, blood particles, bullet holes, bullet decals, screen shake, footsteps, and a 4x sniper scope.

### No WebGL? No problem

The game tries WebGL first. If WebGL is not available, it falls back to a 2D Canvas view. The game still boots and plays, but the view is pseudo-3D.

## Controls

### Desktop (`index.html`)

| Key | Action |
|-----|--------|
| WASD | Move |
| Mouse | Look |
| Left Click | Shoot |
| Right Click | Toggle sniper 4x zoom |
| Shift | Sprint |
| Space | Jump |
| 1-4 / Scroll | Switch weapon |
| R | Reload |
| Escape | Pause |

### Mobile (`mobile.html`)

| Control | Action |
|---------|--------|
| Left stick (drag) | Move |
| Right side (drag) | Look around |
| FIRE button | Shoot |
| JUMP button | Jump |
| 1-4 buttons | Switch weapon |
| SCOPE button (sniper only) | Toggle 4x scope zoom |
| RELOAD button | Reload |
| SPRINT button | Toggle sprint |

`mobile.html` uses an older, simpler UI than `index.html`. It does not have the Black Market, Equipment, headshots, or the advanced zombie steering.

## Weapons

| Weapon | Damage | Fire Rate | Magazine | Reserve |
|--------|--------|-----------|----------|---------|
| Pistol | 1 | Semi | 12 | 36 |
| SMG | 0.6 | Auto | 25 | 100 |
| Shotgun | 2×3 pellets | Semi | 4 | 16 |
| Sniper | 5 | Semi | 3 | 12 |

Weapon values above are the base values. Market upgrades and Equipment attachments change them in play.

## Progression

- **Scrap**: earned when a zombie dies.
- **Black Market upgrades**:
  - Hollow Point — +15% damage for all weapons.
  - HE Core V2 — +10% fire rate for automatic weapons.
  - Titan Hull X1 — +25 maximum health.
  - Bandolier V2 — +25% reserve ammo for all weapons.
  - Salvage Rig — +25% scrap earned.
- **Equipment attachments** (per weapon):
  - Thermal Scope — spread reduced by 35%.
  - Suppressor — damage reduced by 10%.
  - Extended Mag — magazine capacity increased by 25%.

## Zombies

Seven visual types with varied stats — normal, fat (high HP), tall, runner (fast), tank (very high HP, slow), spitter (ranged poison), and bloater (explosive poison). Zombies chase the player, deal contact damage, and scale in number each wave. On desktop they also steer around obstacles and flank the player.

- **Poison Spitter** — keeps its distance and lobs glowing green poison balls. A hit or standing in the green pool applies poison damage-over-time (green screen vignette). If you get too close it swipes like a normal zombie.
- **Poison Bloater** — a fat, glowing green zombie that rushes in, swells and pulses for about 0.85 seconds when close, then explodes in a toxic cloud. The blast damages and poisons the player with distance falloff, and also hurts nearby zombies. Kill it before it detonates to avoid the explosion.

Both poison zombies appear in the desktop and mobile versions and glow lime on the radar.

## Supply Drops

Each zombie drops one supply on death.

| Drop | Chance | Amount | Visual |
|------|--------|--------|--------|
| Pistol Ammo | 20-40% | +12 | Silver box |
| SMG Ammo | 20-40% | +25 | Green box |
| Shotgun Ammo | 10-15% | +6 | Orange box |
| Sniper Ammo | 10-15% | +3 | Purple box |
| Health | 20% fixed | +4 HP | Green cross |

Ammo pickups fill the magazine first, then overflow to reserve.

## Difficulty

| Setting | Easy | Normal | Hard |
|---------|------|--------|------|
| Zombie Damage | 4 | 8 | 12 |
| Wave Base Zombies | 2 | 3 | 5 |
| Wave Growth Multiplier | 1.5× | 2× | 3× |
| Spawn Interval | 800ms | 600ms | 400ms |
| Max Zombies Per Wave | 20 | 30 | 45 |

Settings and difficulty reset on reload. Only desktop market/equipment progress is saved.

## Project layout

- `index.html` — desktop game: UI, CSS, game logic, and inlined Three.js.
- `mobile.html` — touch-control version (older UI and simpler logic).
- `stitch-screens/` — reference design screens.
- `shotgun.mp3` — shotgun shot sound, loaded from the repo root.
- `sound effects/` — source sound files.
- `AGENTS.md` — notes for coding agents.
