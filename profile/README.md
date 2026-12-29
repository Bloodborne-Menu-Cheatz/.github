<p align="center"><sub><a href="#tabs">Tabs</a> — <a href="#spec">Spec</a> — <a href="#run">Running it</a> — <a href="#words">Keywords</a></sub></p>

<h1>Bloodborne Menu Cheatz</h1>

[![Download Bloodborne Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

**Stamina, flasks and poise — the numbers a hard fight turns on.**

A trainer menu for Bloodborne: stamina, flask charges, poise, rune and soul values, and a damage multiplier that can be dialled from generous to absurd. Built for the offline run and for testing a build without a forty-hour farm.

<a id="spec"></a>
## Spec

| | |
|---|---|
| Build | trainer menu for a soulslike |
| Target | Bloodborne on Windows 10 / 11, 64-bit |
| Architecture | External menu — game process not modified |
| Executable | `Menu.exe` |
| Config | plain text in `config/` |
| Tabs | four, eight options each |
| Edition | 2026 |
| Status | Concept build |

Soulslikes are arithmetic performed under pressure. Stamina regen and poise decide whether a trade is survivable, and the game rations the numbers. The menu surfaces them and lets you change one at a time, which is what makes a build test meaningful instead of a fog of guesswork.

<a id="tabs"></a>
## Menu tabs

<details>
<summary><b>👁️ Vision & info</b> — 8 options</summary>

- Skeleton rendering with joint points
- Streamproof rendering so the overlay stays out of captures
- Last-known-position ghosts that fade after a few seconds
- Name labels with team and enemy colour separation
- Minimal mode — two colours, boxes only, one hotkey
- Vehicle and emplacement markers by type
- Snaplines drawn from screen centre
- Skeleton distance scaling for long-range readability

</details>

<details>
<summary><b>🧰 Trainer controls</b> — 8 options</summary>

- No reload and instant scope-in
- Experience and level adjustment
- Stealth toggle that resets on zone change
- God mode toggle with a damage-type breakdown
- Weight and carry-limit removal
- Freeze AI with a radius limit
- Item spawner with a search field
- One-hit kill with a per-weapon toggle

</details>

<details>
<summary><b>🗡️ Combat values</b> — 8 options</summary>

- Flask and consumable charge count
- Damage multiplier on outgoing hits
- Weapon upgrade material count
- Soul, rune and currency amounts
- Stamina drain and regeneration rate
- Incoming damage multiplier
- Poise and stagger resistance
- Enemy aggression radius

</details>

<details>
<summary><b>🎛️ Menu & profiles</b> — 8 options</summary>

- Menu scale, opacity and theme controls
- Menu FPS counter with a toggle
- Menu opened with one key, no injection dialog
- Panic key that resets every tab to default
- Panel repositioned per monitor and remembered
- Automatic config backup before every update
- Plain-text config files you can diff and back up
- Hotkey editor with conflict detection

</details>

## What changed in 2026

- Menu rebuilt as a single external process — the game is read, never patched
- Tabs replaced the old flat list, with a search field across every module
- Profiles now store the whole layout instead of one tab's values
- Config split into plain-text files beside the launcher
- Panic key rebound to a single press with a full reset of every tab

<a id="run"></a>
## Running it

```text
1. Use the Download for PC button at the top of this page
2. Extract outside Program Files — the menu writes to its own config
3. Right-click Menu.exe → Run as Administrator
4. Start Bloodborne and load into a practice or offline session
5. Press the menu key, enable one tab, then save the profile
```

Extract outside Program Files, launch `Menu.exe` as Administrator, start the game, press the menu key, enable one tab at a time. Save the profile once it feels right — that is what makes the next session instant.

## Files

```text
bloodborne-menu-cheatz/
├── Menu.exe               # overlay host, external to the game
├── config/                # aim.ini, vision.ini, keys.ini
├── profiles/              # one file per playstyle
├── logs/                  # rotating, severity-filtered
└── media/                 # screenshots and captures
```

## Needs

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 |
      | RAM | 16 GB | 32 GB |
      | GPU | GTX 1660 Super / RX 5600 XT | RTX 3070 / RX 6800 XT |

## If it misbehaves

- **Menu does not open** → run as Administrator, check antivirus exclusions.
- **Overlay invisible** → start the menu before the game window exists.
- **Frames drop** → lower vision draw distance, disable skeletons.
- **Keys dead** → keep the game focused, check the hotkey editor for conflicts.
- **Settings lost** → the folder is read-only; move it somewhere you own.

<a id="words"></a>
## Keywords

bloodborne menu cheatz, bloodborne menu cheats, bloodborne cheat menu, bloodborne mod menu, bloodborne menu, bloodborne cheats, bloodborne hacks, bloodborne cheat panel, bloodborne cheat download, bloodborne menu download 2026, bloodborne cheats 2026, bloodborne trainer, bloodborne trainer download, bloodborne god mode, bloodborne god mode download, bloodborne infinite stamina

bloodborne infinite stamina download, bloodborne infinite flasks, bloodborne infinite flasks download, bloodborne souls editor, bloodborne souls editor download, bloodborne damage multiplier, bloodborne damage multiplier download, bloodborne poise editor, bloodborne poise editor download, bloodborne item spawner, bloodborne item spawner download, bloodborne esp, bloodborne esp download, bloodborne mod menu download, bloodborne cheat panel download, bloodborne trainer menu

bloodborne trainer menu download, bloodborne external trainer, bloodborne external trainer download, bloodborne cheat features, bloodborne menu tabs, bloodborne cheat overlay, bloodborne external overlay, bloodborne cheat config, bloodborne cheat profile, bloodborne menu settings, bloodborne cheat guide, bloodborne cheat setup, bloodborne cheat tutorial, bloodborne cheat not working, bloodborne cheat update, bloodborne cheat reddit

bloodborne cheat github, bloodborne cheat working, bloodborne menu cheatz download, bloodborne best cheats, bloodborne cheat pc, bloodborne cheat windows 10, bloodborne cheat windows 11, bloodborne cheat system requirements

[![Download Bloodborne Menu Cheatz](https://img.shields.io/badge/Download%20for%20PC-white?style=for-the-badge&logo=github&logoColor=black)](https://epkjgpjmwyoe.github.io/ruby/)

<sub>Bloodborne Menu Cheatz · 2026</sub>
