# EMBER — Alchemical Sand & Ecosystem Lab

> A single-file, zero-dependency 2D falling-sand cellular automata and alchemy sandbox built for the **100KB Jam** (`ember_alchemical_sand_ecosystem_lab.html`).

[![100KB Jam](https://img.shields.io/badge/100KB%20Jam-Under%20100KB-F5B841?style=flat-square)](#hackathon-tracks)
[![Offline Ready](https://img.shields.io/badge/Offline-100%25%20Standalone%20HTML-4E8B3D?style=flat-square)](#hackathon-tracks)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-None%20(Vanilla%20JS%20%2B%20Web%20Audio)-A86B32?style=flat-square)](#architecture)

---

## Overview

**EMBER** pairs a tactile cellular automata physics engine with a cozy, 16-bit *Stardew Valley*-inspired wooden workbench and sunlit meadow aesthetic. Pour elements into a `240 × 150` simulation grid, conduct heat across connected pools and cauldrons, trigger emergent alchemical reactions, and check off progressive starter quests—all inside a single `.html` file with procedural Web Audio sound effects.

---

## Hackathon Tracks

- **Track 1 — The 100KB Club:** Designed to stay strictly under **100 KB** total payload size with a live byte-size badge in the header (`SIZE / 100KB`).
- **Track 3 — Offline Survival:** Runs **100% offline** in a standalone `.html` file with zero external assets, fonts, libraries, or network calls. Includes a one-click **SAVE .HTML** exporter.

---

## Elements & Emergent States

### Hotbar Elements (`[1]` – `[0]`)
| Key | Element | Behavior & Role |
| :---: | :--- | :--- |
| `1` | **Sand** (`SiO₂`) | Piles naturally, sinks through liquids, soaks oil into fuel, and vitrifies into **Glass** under intense heat. |
| `2` | **Water** (`H₂O`) | Conducts heat across connected pools, boils into **Steam**, douses torches/flames, quenches lava, and hydrates seeds. |
| `3` | **Seed** | Falls lightly and sprouts into branching, upward-climbing **Plant** vines when exposed to water. |
| `4` | **Fire** | Buoyant rising flame with limited lifespan; ignites flammables, boils water on contact, and melts sand into glass. |
| `5` | **Wood** | Sturdy timber for bridges and basins; conducts heat, soaks oil, and burns into smoke when ignited. |
| `6` | **Oil** | Spreads into thin horizontal slicks atop water, soaks into Wood/Sand for longer burns, and superheats water below when lit. |
| `7` | **Lava** | Heavy molten magma; melts sand into glass, ignites flammables, and solidifies into **Stone** when cooled by water. |
| `8` | **Acid** | Corrosive reagent that dissolves solid/organic cells into fizzing smoke bursts. |
| `9` | **Spout** | Perpetual water source for waterfalls, ponds, and self-sustaining ecosystems. |
| `0` | **Torch** | Permanent heat & spark fixture; conducts heat through walls/floors and radiates thermal energy into nearby water. |

### Emergent & Byproduct States
- **Plant:** Grows upward and branches by consuming nearby water.
- **Stone:** Solid basalt formed by cooling **Lava** with **Water**; propagates a brief cooling wave through connected lava before cooling down so water can pool on top.
- **Glass:** Vitrified **Sand** formed under high heat (`Fire` or `Lava`); acts as a solid barrier and thermal conductor.
- **Smoke:** Rising byproduct of extinguished or spent fire; dense pockets help smother flames.
- **Steam:** Rises from boiled water or extinguished fire/lava; can condense back into water droplets near the top of the vessel under cool roofs.

---

## Key Mechanics

### Convective Thermal Conduction & Boiling
- A `heat` buffer (`0..255`) lets **Water** pass thermal energy from cell to cell across connected pools and rise convectively as it warms.
- **Torch** cells radiate heat across a downward/local cone (`dx` `-2..2`, `dy` `-2..6`) and conduct heat through solid container walls (`Stone`, `Glass`, `Wood`), allowing stove-style cauldrons and pool heating.

### Whole-Pool Lava Quenching
- When **Water** contacts **Lava**, freshly formed obsidian **Stone** (`life = 24`, `heat = 220`) propagates a cooling wave through connected lava cells so entire magma pockets solidify into stone, then clears its cooling heat (`heat = 0`) so water can pool freely on top.

### Fire Suppression & Torch Dousing
- Cool **Water** douses **Torch** cells back into **Wood** with a burst of **Steam** and extinguishes **Fire**.
- Flames buried without open space suffocate into **Smoke**, and dense **Smoke** or **Steam** helps dampen nearby fire.

### Oil Slicks & Capillary Fuel
- **Oil** spreads into thin horizontal films (up to 4 pixels per tick), soaks into **Wood** and **Sand** (`life = 95`) to create long-burning fuel, and superheats pockets of water directly beneath burning oil slicks.

---

## Progressive Quest Checklist & Presets

### 3-Tier Starter Checklist (`0/9 DONE`)
The terrarium banner features a 3-tier progressive checklist that pulses relevant hotbar elements in gold and automatically advances as each set of 3 tasks is completed:
- **Tier 1:** Make Glass (`Sand + Fire/Lava`) · Boil a Pool (`Torch + Water`) · Douse a Torch (`Water + Torch`)
- **Tier 2:** Cast Stone (`Lava + Water`) · Oil Boil (`Oil + Water + Fire`) · Soak Fuel (`Oil + Wood/Sand`)
- **Tier 3:** Dissolve Stone (`Acid + Stone`) · Rain Cycle (`Steam + Roof`) · Grow Vines (`Water + Seed`)

### Built-In Presets
- **Valley Terrarium (`FARM`):** Stone basin, sandy mounds, wooden bridge, twin water spouts, and seeds.
- **Volcanic Caldera (`MINES`):** Basalt crater walls, molten lava floor, overhanging sand shelf, and water spout.
- **Alchemist Boiler (`CRAFT`):** Stone & glass distillation chamber with torches beneath a water-and-oil reservoir.

---

## Controls & Shortcuts

| Input | Action |
| :--- | :--- |
| **Left-Click / Drag** | Pour or place selected element |
| **Right-Click** or **`E`** | Vacuum Eraser |
| **`1` – `0`** | Select hotbar element |
| **`Space`** | Pause / Resume simulation |
| **`?` / `/`** | Open / Close Alchemist's Field Guide |
| **`Esc`** | Close Field Guide modal |

---

## Running Locally

1. Download or clone `ember_alchemical_sand_ecosystem_lab.html`.
2. Open the file directly in any modern desktop or mobile browser—no build step or local server required.
