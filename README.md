# Tile-Free Cargo Fleet

**CONCEPT — not SpaceX hardware**

**Craig Hoenderop** · Independent concept. Not affiliated with SpaceX.

*Repository preamble (26 Dec 2026). This README describes what the study covers — it is not the paper itself. No item in this design is locked, and the study paper and economics sections are not published yet.*

---

## Two distinct concepts, combined in one study

This study combines two separate engineering ideas that are kept distinct so each can be evaluated on its own terms:

1. **Tile-Free Cargo** — An uncrewed, no-TPS, no-ceramic-tile cargo variant of Starship based on **Block 3 Ship (Starship V3)** with a **split nose cone**. Removing ceramic tiles eliminates hand-fitted tile installation, tile replacement, and the heat-shield tile inspection labour line entirely.
2. **Backburn** — Propulsive deceleration before atmospheric entry using propellant supplied by an orbital depot, reducing entry heating instead of relying on a ceramic heat shield.

**How they fit together:** This repository studies the combined architecture — a **tile-free cargo ship** that uses **orbital-depot-supplied backburn propellant** for return.

---

## Working economics baseline (preamble only — not locked)

- **Reuse cadence baseline:** **10 cycles per ship** is the working baseline for the study's economics.
- **Tile inspection labour:** **Zeroed out (`0 h` / `$0`)** for the ceramic-tile line because the cargo ship carries no tiles (post-backburn structural/hull inspection remains `UNKNOWN`).
- **Linked reference inputs (existing repositories):**
  - Orbital propellant pricing basis: [`Craignut/MLI-Boiloff-Study`](https://github.com/Craignut/MLI-Boiloff-Study) (`01_LEO_Propellant_Cost_Per_Litre_Rev1.0.md`, `02_Passive_Boiloff_Daily_Costing_Rev1.3.md`) and [`Craignut/starship-station`](https://github.com/Craignut/starship-station) (`Booster_Station_Rev1.6.md`).
  - Baseline tiled-ship heat-shield inspection labour: [`Craignut/starship-thermal-body`](https://github.com/Craignut/starship-thermal-body) (`Ship_Station_Sodium_Chill_Hull_SCHT_06_Polish_Rev0.2.md`).

---

## Status

- **Current contents:** Preamble `README.md` only.
- **Not yet published:** Section 1 (10-cycle economics), full study paper (PDF + Markdown), and chronological Blender `bpy` renders await Craig Hoenderop's sign-off.
