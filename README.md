# Ship Station — Tile-Free Cargo Fleet

**CONCEPT — not SpaceX hardware**

**Craig Hoenderop** · Independent concept. Not affiliated with SpaceX.

*Repository overview stub (26 Dec 2026). No item in this design is locked, and no full study paper or render set is published here yet.*

---

## What this repository is

This repository will hold the **Tile-Free Cargo Fleet** study — an uncrewed, no-TPS cargo variant of Starship that draws propellant from an orbital depot for a pre-entry propulsive backburn, trading ceramic heat-shield tiles and turnaround tile labour for orbital fuel cadence.

### Working baseline (not locked)

| Item | Working baseline | Status |
| --- | --- | --- |
| **Vehicle basis** | Block 3 Ship (Starship V3) | Working baseline (26 Dec 2026) |
| **Thermal protection** | No ceramic tiles (tile-free cargo hull; orbital-depot backburn) | Concept |
| **Nose cone** | Split nose cone (two separating fairing halves) | Working baseline (26 Dec 2026) |
| **Solar array architecture** | Sectional vs. roll-out | TBD (`UNKNOWN` — awaiting decision) |
| **Target role** | High-cadence uncrewed cargo (e.g., Starlink / orbital infrastructure) | Concept |

---

## Linked study inputs (existing repositories)

- **Orbital propellant cost per litre (cadence-driven):** [`Craignut/MLI-Boiloff-Study`](https://github.com/Craignut/MLI-Boiloff-Study) — `01_LEO_Propellant_Cost_Per_Litre_Rev1.0.md` (Rev 1.3 text):
  - Scenario A (`$45M/hit`, `1,500 t` load): `$24.90/L` blended (`$34.23/L` LOX, `$12.66/L` LCH₄) — `DERIVED from ASSUMED`.
  - Scenario B (`$90M/hit`, `1,500 t` load): `$49.80/L` blended (`$68.46/L` LOX, `$25.32/L` LCH₄) — `DERIVED from ASSUMED`.
  - Scenario C (`25-cycle` reuse, `$3.6M/hit` hardware amortisation only, refurb/ops excluded `UNKNOWN`): [`Craignut/starship-station`](https://github.com/Craignut/starship-station) (`Booster_Station_Rev1.6.md`) and [`Craignut/MLI-Boiloff-Study`](https://github.com/Craignut/MLI-Boiloff-Study) (`02_Passive_Boiloff_Daily_Costing_Rev1.3.md`).
- **Heat-shield turnaround inspection & tile labour baseline:** [`Craignut/starship-thermal-body`](https://github.com/Craignut/starship-thermal-body) — `Ship_Station_Sodium_Chill_Hull_SCHT_06_Polish_Rev0.2.md` (§§2–4, all `DERIVED from ASSUMED` at `$100–$150/h`):
  - Today's tiled Ship mid case: `186 h` to inspect and replace `540` tiles (`~0.34 h/tile`; bands `90 / 540 / 1,800` tiles).
  - Whole-vehicle booster/ship refurbishment split: `UNKNOWN` (published external benchmark cited in `01_LEO_Propellant_Cost_Per_Litre_Rev1.0.md` §1: The Aerospace Corporation, Jones et al., Jun 2026 — `20%–35%` combined marginal cost per flight on a `$50M–$100M` vehicle for 10× reuse).

---

## Status

- **Current contents:** Overview stub only (`README.md`).
- **Next:** Full study paper (PDF + Markdown) and chronological Blender `bpy` renders will be added as separate files once drafted and signed off by Craig Hoenderop.
