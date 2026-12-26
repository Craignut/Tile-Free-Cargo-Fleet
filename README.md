# Tile-Free Cargo Fleet

**CONCEPT — not SpaceX hardware**

**Craig Hoenderop** · Independent concept. Not affiliated with SpaceX.

*Repository preamble (26 Dec 2026). This README describes what the two-phase proposal covers — it is not the paper itself. No item in this design is locked, and the Section 1 economics and full study paper are not published yet.*

---

## A two-phase proposal

This study frames the **Tile-Free Cargo Fleet** as two distinct, sequential phases so the orbital refuelling infrastructure and the tile-free cargo operations are never blurred together:

### Phase 1 — Orbital infrastructure and tanker refuelling
- Place the orbital propellant depot in LEO and operate the tanker cadence required to fill and hold propellant on orbit.
- Propellant cost per litre and per tonne at the depot is driven by tanker reuse cadence and boil-off management.

### Phase 2 — Tile-Free Cargo operations and backburn return
- Fly uncrewed, no-ceramic-tile cargo ships based on **Block 3 Ship (Starship V3)** with a **split nose cone** to deliver payload to orbit.
- After payload deployment, each cargo ship takes on propellant from the Phase 1 depot and performs a **propulsive backburn** before atmospheric entry instead of relying on ceramic heat-shield tiles.
- Removing ceramic tiles zeros out the ceramic-tile inspection and replacement labour line (`0 h` / `$0`; post-backburn structural/hull inspection remains `UNKNOWN`).

---

## Working economics baseline (preamble only — not locked)

- **Reuse cadence baseline:** **10 cycles per ship** is the working baseline for the study's economics.
- **Tile inspection labour:** **Zeroed out (`0 h` / `$0`)** for the ceramic-tile line because Phase 2 cargo ships carry no tiles.
- **Linked reference inputs (existing repositories):**
  - Phase 1 depot & propellant pricing basis: [`Craignut/MLI-Boiloff-Study`](https://github.com/Craignut/MLI-Boiloff-Study) (`01_LEO_Propellant_Cost_Per_Litre_Rev1.0.md`, `02_Passive_Boiloff_Daily_Costing_Rev1.3.md`) and [`Craignut/starship-station`](https://github.com/Craignut/starship-station) (`Booster_Station_Rev1.6.md`).
  - Baseline tiled-ship heat-shield inspection labour: [`Craignut/starship-thermal-body`](https://github.com/Craignut/starship-thermal-body) (`Ship_Station_Sodium_Chill_Hull_SCHT_06_Polish_Rev0.2.md`).

---

## Status

- **Current contents:** Two-phase preamble `README.md` only.
- **Not yet published:** Section 1 (10-cycle economics), full study paper (PDF + Markdown), and chronological Blender `bpy` renders await Craig Hoenderop's sign-off.
