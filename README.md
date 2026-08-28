<h1 align="center">🧲 wg-metaldetecting</h1>

<p align="center">
  <b>Play-by-ear metal detecting for FiveM.</b><br>
  Hunt buried treasure by sound and signal — dig it up, restore it, and cash in at a living economy.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/framework-QBX%20%7C%20QBCore-blue">
  <img src="https://img.shields.io/badge/inventory-ox%20%7C%20qb-green">
  <img src="https://img.shields.io/badge/target-ox%20%7C%20qb-green">
  <img src="https://img.shields.io/badge/escrow-protected-orange">
</p>

---

> This repository hosts the **public version manifest** and update information for `wg-metaldetecting`.
> The resource itself is an escrow-protected paid asset — the source is delivered through your store purchase, not here.

## 📄 `version.txt`

A one-line file holding the latest published version (e.g. `1.0.0`). The resource reads it on
startup and prints a console notice if your server is running an older build — so you always know
when an update is out, without checking manually.

---

## ✨ What the resource does

- **Sonar-scope HUD** — a phosphor oscilloscope that shows the signal as a waveform. No numeric readout; you hunt by ear.
- **WebAudio hunting engine** — beeps rise and quicken toward a find, a distinct lock tone on target, and stereo panning toward the signal.
- **Valid-ground detection** — only sand, grass, dirt and gravel read; roads and pavements go quiet.
- **Themed dig minigame** — pinpoint the signal, then dig with a real shovel animation, dirt VFX and a ground decal.
- **Networked pinpoint markers** — spray an X on the ground for a friend to come dig.
- **Silent progression** — level never gates gear; it quietly improves range, rare-find odds, dig speed and audio clarity.
- **Detectors & coils** — two money-only upgrade tracks with real trade-offs (coverage vs. precision vs. rare-hunting).
- **Living pawn economy** — a broker's counter with condition stamps, a rotating demand board, a market that sags with supply, and a brush cleaning minigame.
- **Hardware store & field journal** — three fully art-directed shop worlds, each with its own ped.
- **Persistent battery** — drains as you sweep, weakens detection when low, and swaps with an animation.
- **Server-authoritative & hardened** — proximity checks, rate-limiting, arg validation, dig cooldowns, no client-trusted loot.

## 📦 Dependencies

| Required | Purpose |
|----------|---------|
| **ox_lib** | callbacks, keybinds, progress bars |
| **oxmysql** | persistence |
| **qbx_core** or **qb-core** | framework (auto-detected) |
| **ox_inventory** or **qb-inventory** | inventory (auto-detected) |
| **ox_target** or **qb-target** | targeting (auto-detected) |

## 🔧 Installation

Full setup instructions ship with the resource. In short: ensure it after your dependencies,
copy the items into your inventory, and start the server — the database tables create themselves
on first boot.

## 🛠️ Support

For setup help or issues, use the support channel provided with your purchase.

---

<p align="center"><sub>Made with care by whoogod — enjoy the hunt. 🎧</sub></p>
