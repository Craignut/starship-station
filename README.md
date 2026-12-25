# Booster Station

> [!IMPORTANT]
> **Engineering update: ~~Rev 1.5~~ → Rev 1.6 (Current — 26 Dec 2026)**
>
> - Revision: ~~Rev 1.5~~ → **Rev 1.6 (Current — 26 Dec 2026)**
> - Passive boil-off cost ($45M launch basis): ~~$53,305/day~~ → **$10,973/day** ($21,945/day at $90M; $878/day at $3.6M 25-cycle hardware — the earlier table charged the launch twice over Ship tank volumes)
> - Tank station volumes (9.0 m OD cylinder, domes excluded): ~~2,495 m³ LOX + 1,901 m³ LCH4 = 4,396 m³~~ → **2,439 m³ LOX + 1,654 m³ LCH4 = 4,093 m³** (3,650 t fits under subcooled loading)
> - Schematics S1–S6: re-rendered in deterministic Blender (bpy) with "CONCEPT — not SpaceX hardware", the four male tapered docking pins stated explicitly, and a new S4 33-position aft thrust puck view (23 Raptor 3s + 10 steel blanking plates).

**Author:** Craig Hoenderop — Independent engineering study.

**CONCEPT — not SpaceX hardware.**

Booster Station and Ship Station papers are kept separate below. Booster Station schematics are listed earliest first.

## Booster Station

Stripped Super Heavy orbital depot. Rev 1.6 corrects the published Rev 1.5. Working baseline, not locked.

- 23 sea-level Raptor 3 engines on the 33-position aft thrust plate, with 10 blanking plates.
- Outer side chines only, at 75° / 255°. Zero centre downrunners. No grid fins.
- Single split bare-metal keyed LCH4 / LOX QD plate, dead-centre leeward at 180°, z = 2.6–3.5 m.
- Four male tapered docking / locating pins, parallel to 180°: forward pair 140° / 220° at z ≈ 34.5 m; aft pair 156° / 204° at z ≈ 2.55 m.
- Two deployable forward solar-array wings, 19.4 m each.
- MLI 1,763 m² / 1.32 t. 90 K ZBO cryocoolers, 18 + 2 spare.
- Pressure-fed, eclipse / shadow-only transfer, 0.25 m lines.

Passive boil-off cost, DERIVED from the 3,650 t load (PUBLISHED) at 0.89 t/day (DERIVED):

| Scenario | Launch basis | Daily | 30-day month | Year (365 d) |
|---|---|---|---|---|
| A | $45M (ASSUMED) | $10,973/day ($10,972.60) | $329,178 | $4.005M |
| B | $90M (ASSUMED) | $21,945/day ($21,945.21) | $658,356 | $8.010M |
| C | $3.6M, 25-cycle hardware-only (ASSUMED) | $878/day ($877.81) | $26,334 | $0.320M |

Tank station volumes, 9.0 m outer-diameter cylinder, domes excluded (DERIVED): LOX 3.66–42.0 m, 2,439 m³ (2,434.8 m³ ID at 4 mm wall); LCH4 42.0–68.0 m, 1,654 m³ (1,651.1 m³ ID); combined 3.66–68.0 m, 4,093 m³ (4,085.9 m³ ID). The 3,650 t load fits inside 4,093 m³ under subcooled loading (about 1,240 / 450 kg/m³, ASSUMED: 2,296 m³ LOX + 1,785 m³ LCH4 = 4,081 m³ liquid, DERIVED). Warm 1-atm normal-boiling-point storage would cap 4,093 m³ at about 3,395 t (DERIVED).

### Revision table

| Revision | Date | Status | What it is |
|---|---|---|---|
| Booster Station Rev 1.6 | 26 Dec 2026 | Current correction of Rev 1.5. Published 26 Dec 2026. Not locked. | Cost, tank-station volume, male-pin wording, radiator basis, and text cleanup against Rev 1.5. |
| Booster Station Rev 1.5 | 25 Dec 2026 | Published. Superseded by Rev 1.6. | Leeward 180° propellant and docking layout. |
| Booster Station Rev 1.4 | 25 Dec 2026 | Historical. Not a published revision. | Pass 4 clock-302° record. |
| Booster Station Rev 1.3 | 24 Dec 2026 | Historical, published. | 23 engines, orbit closure. |
| Booster Station Rev 1.2 | 24 Dec 2026 | Historical, published. | MLI + active cryocoolers. |
| Option A paper | 1 Dec 2026 | Historical archive, kept for old links. | First Booster Station paper, passive MLI. |

### Papers

- **[Booster Station — Rev 1.6 (PDF)](./Booster_Station_Rev1.6.pdf)** — current, not locked
- [Booster Station — Rev 1.6 (Markdown)](./Booster_Station_Rev1.6.md) — current, not locked
- [Booster Station Rev 1.5 (PDF)](./Booster_Station_Paper_Draft_Rev1.5.pdf) — published, superseded by Rev 1.6
- [Booster Station Rev 1.5 (Markdown)](./Booster_Station_Paper_Draft_Rev1.5.md) — published, superseded by Rev 1.6
- [Booster Station Rev 1.3 (Markdown)](./Booster_Station_Paper_Draft_Rev1.3.md) — historical
- [Booster Station Rev 1.2 (Markdown)](./Booster_Station_Paper_Draft_Rev1.2.md) — historical

### Booster Station Rev 1.6 schematics (chronological, earliest first)

Deterministic Blender (bpy) orthographic engineering schematics. Booster Station visuals only. Order is earliest first, using the original sheet times recorded for Rev 1.5 on 25 Dec 2026. The Rev 1.6 sheets were re-rendered on 25 Dec 2026 at about 8:23 PM AEDT and are embedded below. Not locked.

| Order | Original sheet time (AEDT) | Sheet | Rev 1.6 file |
|---|---|---|---|
| 1 | 25 Dec 2026 13:26 | S5 Solar-array wings and power routing | `renders/booster-station/rev1.6/05_booster_station_s5_solar_array_power_routing.png` |
| 2 | 25 Dec 2026 13:34 | S2 Keyed QD plate at 180° leeward | `renders/booster-station/rev1.6/02_booster_station_s2_keyed_qd_plate_180_leeward.png` |
| 3 | 25 Dec 2026 13:35 | S3 External chines and propellant pipework | `renders/booster-station/rev1.6/03_booster_station_s3_external_chines_and_pipework.png` |
| 4 | 25 Dec 2026 13:35 | S6 Propellant transfer flow schematic | `renders/booster-station/rev1.6/06_booster_station_s6_transfer_flow_schematic.png` |
| 5 | 25 Dec 2026 13:35 | S4 Internal propellant transfer pipework | `renders/booster-station/rev1.6/04_booster_station_s4_internal_propellant_pipework.png` |
| 6 | 25 Dec 2026 13:42 | S1 V3 leeward (180°) port alignment | `renders/booster-station/rev1.6/01_booster_station_s1_v3_leeward_port_alignment.png` |

#### 1 — Booster Station S5: Solar-array wings and power routing
*25 Dec 2026 13:26 AEDT*

Nose-bay stowed canisters and two deployed 19.4 m wings. Power harness route: UNKNOWN.

![Booster Station S5: Solar-array wings and power routing](./renders/booster-station/rev1.6/05_booster_station_s5_solar_array_power_routing.png)

#### 2 — Booster Station S2: Keyed QD plate at 180° leeward
*25 Dec 2026 13:34 AEDT*

Split bare-metal keyed LCH4 / LOX plate at 180°, z = 2.6–3.5 m. Left-vs-right assignment: UNKNOWN.

![Booster Station S2: Keyed QD plate at 180° leeward](./renders/booster-station/rev1.6/02_booster_station_s2_keyed_qd_plate_180_leeward.png)

#### 3 — Booster Station S3: External chines and propellant pipework
*25 Dec 2026 13:35 AEDT*

Outer side chines 75° / 255° only. External pipework routing, supports and lengths: UNKNOWN.

![Booster Station S3: External chines and propellant pipework](./renders/booster-station/rev1.6/03_booster_station_s3_external_chines_and_pipework.png)

#### 4 — Booster Station S6: Propellant transfer flow schematic
*25 Dec 2026 13:35 AEDT*

Pressure-fed, eclipse / shadow-only block flow, 0.25 m lines, both couplers on the single 180° plate; 90 K ZBO cryocoolers, 18 + 2 spare. Tanker supply pressure (Flag B) and ZBO return route: UNKNOWN.

![Booster Station S6: Propellant transfer flow schematic](./renders/booster-station/rev1.6/06_booster_station_s6_transfer_flow_schematic.png)

#### 5 — Booster Station S4: Internal propellant transfer pipework
*25 Dec 2026 13:35 AEDT*

Longitudinal cutaway. LOX station 3.66–42.0 m, LCH4 station 42.0–68.0 m. Internal routing from the 180° plate: UNKNOWN.

![Booster Station S4: Internal propellant transfer pipework](./renders/booster-station/rev1.6/04_booster_station_s4_internal_propellant_pipework.png)

#### 6 — Booster Station S1: V3 leeward (180°) port alignment
*25 Dec 2026 13:42 AEDT*

Outer side chines 75° / 255°, split QD plate at 180°, four male tapered docking / locating pins: forward 140° / 220° and aft 156° / 204°.

![Booster Station S1: V3 leeward (180°) port alignment](./renders/booster-station/rev1.6/01_booster_station_s1_v3_leeward_port_alignment.png)

## Ship Station

Ship Station papers are separate from Booster Station. No Booster Station schematic is listed here.

### Papers

- [Ship Station Paper Draft, Rev 0.2 (Markdown)](./Ship_Station_Paper_Draft_Rev0.2.md) — historical, superseded
- [Ship Station Paper Draft, Rev 0.3 (Markdown)](./Ship_Station_Paper_Draft_Rev0.3.md) — historical, superseded
- [Ship Station Paper Draft, Rev 0.4 (Markdown)](./Ship_Station_Paper_Draft_Rev0.4.md) — historical, superseded
- [Ship Station Paper Draft, Rev 1.1 (Markdown)](./Ship_Station_Paper_Draft_Rev1.1.md) — historical, superseded
- [Ship Station Paper Draft, Rev 1.2 (Markdown)](./Ship_Station_Paper_Draft_Rev1.2.md) — historical, superseded
- [Ship Station Paper Draft, Rev 1.3 (Markdown)](./Ship_Station_Paper_Draft_Rev1.3.md) — latest published Ship Station paper in this repo

## Ship Station — Orbital Depot (Rev 1.4)

Ship Station orbital-depot variant: a Starship Block 2 Ship (Ship 33 class), 9 m × 52.1 m, 1,500 t propellant, that stays on orbit, releases its nose cap to deploy two forward roll-out solar-array wings, and does not re-enter. Rev 1.4 corrects the published Ship Station orbital depot paper Rev 1.3. Published 26 Dec 2026. Working baseline, not locked.

**CONCEPT — not SpaceX hardware.**

**Author:** Craig Hoenderop — Independent engineering study.

### Papers

- **[Ship Station: Orbital Depot — Rev 1.4 (PDF)](./Ship_Station_Orbital_Depot_Rev1.4.pdf)** — current, published 26 Dec 2026, not locked
- [Ship Station: Orbital Depot — Rev 1.4 (Markdown)](./Ship_Station_Orbital_Depot_Rev1.4.md) — current, published 26 Dec 2026, not locked
- [Ship Station Paper Draft, Rev 1.3 (Markdown)](./Ship_Station_Paper_Draft_Rev1.3.md) — previous published revision, kept unchanged

### Orbital Depot Rev 1.4 renders (chronological, earliest first)

Deterministic Blender (bpy) renders of the Ship Station orbital depot, made on 26 Dec 2026. Ship Station orbital-depot visuals only. Order is sheet order 01 → 02 → 03. Not locked.

| Order | Sheet | Figure | Rev 1.4 file |
|---|---|---|---|
| 1 | 01 | On-orbit hero view | `renders/orbital-depot/rev1.4/01_ship_station_orbital_depot_rev14_hero_orbit.png` |
| 2 | 02 | ZBO packaging schematic, true-scale orthographic side elevation | `renders/orbital-depot/rev1.4/02_ship_station_orbital_depot_rev14_zbo_packaging_schematic.png` |
| 3 | 03 | Nose-cap release and forward roll-out solar-array deployment | `renders/orbital-depot/rev1.4/03_ship_station_orbital_depot_rev14_nosecap_wing_deploy.png` |

#### 1 — Orbital Depot Rev 1.4, sheet 01: On-orbit hero view

Block 2 Ship (Ship 33 class); stays on orbit, does not re-enter.

![Ship Station: Orbital Depot Rev 1.4, sheet 01, on-orbit hero view](./renders/orbital-depot/rev1.4/01_ship_station_orbital_depot_rev14_hero_orbit.png)

#### 2 — Orbital Depot Rev 1.4, sheet 02: ZBO packaging schematic

True-scale orthographic side elevation. Block 2 Ship (Ship 33 class).

![Ship Station: Orbital Depot Rev 1.4, sheet 02, ZBO packaging schematic](./renders/orbital-depot/rev1.4/02_ship_station_orbital_depot_rev14_zbo_packaging_schematic.png)

#### 3 — Orbital Depot Rev 1.4, sheet 03: Nose-cap release and forward roll-out solar-array deployment

Block 2 Ship (Ship 33 class).

![Ship Station: Orbital Depot Rev 1.4, sheet 03, nose-cap release and forward roll-out solar-array deployment](./renders/orbital-depot/rev1.4/03_ship_station_orbital_depot_rev14_nosecap_wing_deploy.png)
