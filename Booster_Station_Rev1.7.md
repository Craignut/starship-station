# Booster Station — Rev 1.7 (DRAFT — LOCAL ONLY, UNPUBLISHED)

**CONCEPT — not SpaceX hardware.**

**Craig Hoenderop** | Booster Station, Rev 1.7 draft (26 Dec 2026, AEDT). Local draft only: not published, not pushed to GitHub. Engine baseline locked locally on 26 Dec 2026 (26 SL + 1 fixed centre RVac); local PDF preview for review; final publication sign-off pending.

*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

**LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off.** On 26 Dec 2026 (5:51–5:52 PM AEDT), Craig Hoenderop lifted the 29 Nov 2026 RVac drop lock and adopted **26 SL + 1 fixed centre RVac** (**+30.664 t** full-RSS, 4-fold symmetric, zero bell overlap) as the locked Booster Station Rev 1.7 engine baseline. The 29 Nov 2026 decision that dropped RVacs stays on the record as history. Nothing in this draft is published. The single centre Raptor 3 Vacuum results in §2.7 are now the locked engine baseline.

## Plain-language summary (Rev 1.7 draft, local only)

> **What the twin skin protects:** the **1,763 m²** cryogenic tank barrel between stations **3.66 m** and **66.0 m**. The outer skin holds the existing 30-layer reflective foil blanket inside a vented vacuum cavity, and the internal stringers stay untouched. Barrel-only added mass **+7.04 t** [DERIVED]. Orbital heat leak **3.743–3.775 kW** nominal, **3.815 kW** bare-nose sensitivity [DERIVED]. The earlier full-coverage +8.17 t / 4.031 kW scope is SUPERSEDED.
>
> **Currency cost:** **UNKNOWN**. No cost is booked for the twin skin, an RVac, engine relocation or RCS trim propellant. Mass is the stand-in.
>
> **Bottom line:** the locked Rev 1.7 engine baseline is **26 SL + 1 fixed centre RVac**, **+30.664 t** full-RSS (Craig Hoenderop, 26 Dec 2026, 5:51–5:52 PM AEDT). Historically, with RVacs DROPPED (locked 29 Nov 2026, since lifted), the barrel-only twin-skin baseline with no RVac **FAILS** full-RSS (`23 SL, no RVac`: canonical `−3.744 t`). No sea-level count from 23 to 27 without an RVac closes full-RSS; the best is 26 SL at `−2.260 t` (FAIL) [DERIVED].
>
> **Single centre RVac (locked baseline, 26 Dec 2026, 5:51–5:52 PM AEDT):** one fixed Raptor 3 Vacuum in the dead centre, with the 3 centre sea-level engines relocated to blanked outer slots. At the locked V3 275 tf vac [PUBLISHED], 24 / 25 / 26 SL + 1 centre RVac all PASS full-RSS at +28.649 / +30.450 / +30.664 t [DERIVED]; 23 SL + 1 was not rerun at 275 tf. The Stage 2 / 3b base case used 280 tf [ASSUMED]: 23, 24, 25 and 26 SL + 1 PASS (26 SL + 1: +36.729 t nominal / +29.237 t full-RSS [DERIVED]). 26 SL + 1 is preferred on 4-fold symmetry. Dropping the 3 centre sea-level engines (20 SL + 1) FAILS at `−79.749 t` full-RSS.
>
> **Closeout (locked baseline, §2.7.7–§2.7.11):** at 275 tf, T2 throttle-triggered symmetric staged sea-level shutdown on 26 SL + 1 gives +31.362 t full-RSS, steps acceleration 4.00 → 2.10 → 1.16 → 0.48 g and keeps propellant settled (≥ 0.45 g) [DERIVED]. **Margin PASS (+31.362 t full-RSS); 0.50 throttle floor FAIL by 0.001–0.004 (0.499 nominal, 0.496 worst case; cases F and T3 meet the 0.50 floor).** Solver catches reconciled: 23 SL, no RVac canonical −3.744 t (FAIL; seed-count difference only); 23 SL + 3 RVac re-seeded full-RSS +28.349 t (PASS on trajectory, FAIL on outer-ring geometry, 0.423 m bell overlap) [DERIVED]. Inner-ring gimbal authority SF 8.6–20 (PASS) [DERIVED]. Open caveat: hot-gas RCS trim during the ~385 s fixed-RVac solo burn, 0.58–2.30 t for a 0.05–0.10 m CoG offset and 1.5–14.1 t for a constant 0.5–1.0° thrust misalignment (up to 14.1 t / 82 kN at the 35 m arm; +30.664 − 14.1 ≈ +16.6 t, still closes) [DERIVED from ASSUMED inputs]. "BASELINE LOCKED 26 DEC 2026: 26 SL + 1 FIXED CENTRE RVac (+30.664 t full-RSS); 29 Nov 2026 RVac drop kept as history; LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off"
>
> **LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off.** On 26 Dec 2026 (5:51–5:52 PM AEDT), Craig Hoenderop lifted the 29 Nov 2026 RVac drop lock and adopted **26 SL + 1 fixed centre RVac** (**+30.664 t** full-RSS, 4-fold symmetric, zero bell overlap) as the locked Booster Station Rev 1.7 engine baseline. The 29 Nov 2026 decision that dropped RVacs stays on the record as history. Nothing in this draft is published. Nothing in this draft is published or locked.

> **10-year update (26 Dec 2026, local only, unpublished).** Later 26 Dec 2026 studies size the station against a **10-year** operational-life target (§2.8); the earlier 5-year design life stays on the record as the earlier planning figure.
>
> | 10-year key number | Value | Label |
> |---|---|---|
> | Closed 10-year dry-mass rollup (§2.9) | **252.127–255.702 t** (baseline 250.716 t) | DERIVED, 1:1 screening |
> | Closed rollup ascent full-RSS, 1:1 screening (§2.9) | **+25.68 to +29.25 t**, all PASS | DERIVED |
> | 3-DOF ascent full-RSS, six reconciled 10-year dry masses 251.689–254.027 t (§2.10) | **+27.56 to +30.39 t** (+27.555 to +30.387 t), all PASS | DERIVED |
> | Remaining after 10-yr moderate-solar hot-gas RCS station-keeping + RVac EOL deorbit to 50 km (§2.10) | **+12.05 to +15.54 t** | DERIVED |
> | Forward CG shift from forward-deck compressors (§2.10) | **0.05–0.23 m** forward, PASS on the symmetric-deck assumption | DERIVED from ASSUMED CG |
> | 3-DOF RVac redundancy check (§2.7.13) | **PASS** on margin for every case, full-RSS **+14.82 to +26.99 t**; cutout-case T2 tail throttle 0.434–0.489 below the 0.50 floor for ~4 s, open | DERIVED |
> | 10-year thermal plant (§3.12, §2.9) | Preferred **4 + 1 × 1 kW** consolidated compressors on the forward deck with ORU provision; 30-layer aluminized MLI on forward and aft tank domes only, inorganic white-coated woven-glass outer cover, zero MLI on the jettisoned nose cone; independent sealed heat-pipe radiator panels (Option 3) | DERIVED / local, not locked |
>
> **Aft docking-pin / QD station (Rev 1.7 draft update):** the aft docking-pin pair and the split QD plate move up out of the aft skirt onto the lower barrel, to **4.5–5.5 m** above the aft skirt base, clear of the intact aft skirt (skirt transition 3.66 m) (§3.8). Local draft only, not locked.

## Prior-art review (Rev 1.7 draft)

- **Internal baseline reviewed:** published Booster Station Rev 1.6 (26 Dec 2026): 23 sea-level Raptor 3, zero vacuum Raptors, external 30-layer reflective foil blanket 1,763 m² / 1.32 t, MLI + active cryocoolers, +2.836 t full-RSS at 236.696 t dry [DERIVED].
- **Local studies reviewed:** the local twin-skin hull study Rev 0.1 (26 Dec 2026), the local twin-skin ascent and engine-count sweep (26 Dec 2026), the local single centre RVac staging check (26 Dec 2026), the local single centre RVac open-items closeout (26 Dec 2026) and the local barrel-only thermal review (26 Dec 2026).
- **Options already evaluated and discarded** in the twin-skin study are listed in §3.9.4 (flat 0.30 / 0.50 / 0.80 mm skins, rigid nano-microporous board, external-stringer bays, stainless Z-clips, sealed double-wall tanks).
- **What Rev 1.7 adds:** a barrel-only outer skin that holds the existing blanket inside a vented vacuum cavity with the internal stringers untouched, and a study-only single centre RVac staging check. External published prior art for cryogenic tank insulation, vacuum jackets and radiation shields was searched on 26 Dec 2026 (NASA Technical Reports Server and related public records). Sources found:
- **External prior art 1:** Parmley, R. T. and Cunnington, G. R., "Evacuated load-bearing high performance insulation study", NASA contractor report, 1977. https://ntrs.nasa.gov/citations/19780010308 — a lightweight vacuum-jacketed cryogenic insulation (thin 321 stainless jacket over hollow glass microspheres) tested on a 1.17 m tank and compared with helium-purged multilayer insulation.
- **External prior art 2:** Barclay, D. L., Bell, J. E., Brogren, E. W. and Straayer, J. W., "Lightweight Vacuum Jacket for Cryogenic Insulation", NASA contractor report, 1975. https://ntrs.nasa.gov/citations/19750018120 — design study of a full-scale orbital manoeuvring system fuel tank with an optimised vacuum jacket and multilayer insulation, with a half-scale liquid-hydrogen test model.
- **External prior art 3:** Dengler, R. P., Niendorf, L. R., Nies, G. E. and Perkins, P. J., "Self-evacuated multilayer insulation of lightweight prefabricated panels for cryogenic space propulsion vehicles", NASA technical memorandum, 1967. https://ntrs.nasa.gov/citations/19670006717 — thermal performance of self-evacuated multilayer radiation-shield panels for space-vehicle cryogenic propellant tanks.
- **External prior art 4:** Dearing, D. L., "Development of the Saturn S-IV and S-IVB liquid hydrogen tank internal insulation", conference paper, 1966. https://ntrs.nasa.gov/citations/19660057778 — internal polyurethane-foam insulation, reinforced with fibreglass threads, on the Saturn S-IV and S-IVB liquid-hydrogen tanks; a different insulation route from an external twin skin.
- **External prior art 5:** Knoll, R. H., England, J. E. and Macneil, P. N., "Development and test of the Shuttle/Centaur cryogenic tankage thermal protection system", conference paper, 1987. https://ntrs.nasa.gov/citations/19870055799 — helium-purged foam under three radiation shields on the liquid-hydrogen tank and radiation shields only on the liquid-oxygen tank of an upper stage.
- None of these five sources describes the Rev 1.7 arrangement itself (an external outer skin holding an existing reflective foil blanket inside a vented vacuum cavity on a booster depot barrel). Whether a closer external match exists: UNKNOWN.
- No third-party supplier or brand is named.

## Stay-in-lane statement (Rev 1.7 draft)

This draft covers the **Booster Station only**: a stripped Super Heavy booster used as a 400 km LEO propellant depot. The Ship Station is covered in its own published papers, **Ship Station — Orbital Depot Rev 1.4** (published 26 Dec 2026) and **Ship Station — Starship Active Cooling Rev 1.9** (published 26 Dec 2026). No Ship Station figure is used as a Booster Station figure. Tanker vehicles, launch-site and ground systems, and payload systems are treated only as interface requirements assumed to be supplied by others; their design is outside this draft.

## SpaceX Design Rules check (Rev 1.7 draft)

The SpaceX Design Rules 5-step method: (1) make the requirements less dumb, (2) delete the part or process, (3) simplify or optimise, (4) accelerate cycle time, (5) automate.

| Step | Barrel-only twin skin (+7.04 t) | Single centre RVac (locked baseline, 26 Dec 2026) |
|---|---|---|
| 1. Make the requirements less dumb | Requirement questioned: the outer skin covers the 1,763 m² blanket barrel only, not the full 2,044 m² leak-basis area; the remaining leak-basis area (2,044 − 1,763 m², comprising 196.9 m² nose + 56.5 m² barrel (66–68 m) + ~28 m² unreconciled leak-basis area, UNKNOWN) is left without an outer skin. The forward methane dome gets an internal blanket instead (§3.11). | Requirement questioned: RVacs were DROPPED (locked 29 Nov 2026). The centre RVac was checked as the option that closes full-RSS, and on 26 Dec 2026 (5:51–5:52 PM AEDT) Craig Hoenderop lifted that lock and adopted 26 SL + 1 fixed centre RVac. |
| 2. Delete the part or process | Full-coverage skin over the nose deleted (SUPERSEDED +8.17 t scope). Discrete vent valves deleted; aft-shingled lap seams vent the cavity (§3.9.3). Internal stringers untouched, so no tank redesign. | The 3 centre sea-level engines leave the centre slot. Deleting them (drop-3, 20 SL + 1) FAILS (−79.749 t full-RSS); relocating them PASSES. 3-RVac and 6-RVac layouts do not fit the outer ring (0.423 m overlap). |
| 3. Simplify or optimise | One standoff type (G10 M6, 250 mm grid) and one skin (white-coated 0.40 mm two-way beaded / dimpled 316H). Result: full-RSS FAIL at every no-RVac count 23–27. | 25 and 26 SL + 1 tie on margin within the optimiser scatter of at least ±2.8 t (25 SL + 1 reaches +30.151 t with 40 km forced ignition); 26 SL + 1 is preferred on 4-fold symmetry. |
| 4. Accelerate cycle time | Not assessed for manufacture or turnaround: UNKNOWN. | RVac solo burns of 266–385 s lengthen the ascent; turnaround effect UNKNOWN. |
| 5. Automate | Not assessed: UNKNOWN. | Not assessed: UNKNOWN. |

**Design Rules result:** the barrel-only twin skin with the former no-RVac configuration FAILS full-RSS. The single fixed centre RVac passes, and **26 SL + 1 fixed centre RVac** is the locked Rev 1.7 engine baseline (Craig Hoenderop, 26 Dec 2026, 5:51–5:52 PM AEDT).

**Revision note (Rev 1.6, 25 Dec 2026).** Rev 1.6 corrects the published Booster Station Rev 1.5. The Rev 1.5 leeward 180° layout is kept. Changes against Rev 1.5:

- Passive boil-off cost corrected to the station's own launch amortised once over the 3,650 t load: Scenario A **$10,973/day** ($10,972.60; $329,178/mo over 30 d; $4.005M/year), Scenario B **$21,945/day** ($21,945.21; $658,356/mo; $8.010M/year), Scenario C **$878/day** ($877.81; $26,334/mo; $0.320M/year). All DERIVED from ASSUMED launch amortisation, 0.89 t/day DERIVED, 3,650 t PUBLISHED, and 365 d/yr.
- Tank station volumes on the 9.0 m outer-diameter cylinder, domes excluded: LOX 3.66–42.0 m **2,439 m³** (2,434.8 m³ inside a 4 mm wall), LCH4 42.0–68.0 m **1,654 m³** (1,651.1 m³ ID), combined 3.66–68.0 m **4,093 m³** (4,085.9 m³ ID). These replace the Rev 1.5 stated volumes 2,495 m³, 1,901 m³ and 4,396 m³. All DERIVED.
- Docking hardware named: **four male tapered docking / locating pins**, pointing straight out parallel to 180°, around the single split bare-metal keyed LCH4 / LOX QD plate at z = 2.6–3.5 m. Forward pair 140° / 220° at z ≈ 34.5 m; aft pair 156° / 204° at z ≈ 2.55 m.
- **23 sea-level Raptor 3** engines on the 33-position aft thrust plate, with **10 blanking plates**. Outer side chines only, at 75° / 255°. Zero centre downrunners. No grid fins. Two deployable forward solar-array wings, **19.4 m** each. MLI **1,763 m² / 1.32 t**. 90 K ZBO cryocoolers, **18 + 2 spare**. Pressure-fed, eclipse / shadow-only transfer, **0.25 m** lines.
- Radiator rejection basis stated: **165.2 W/m²** net at 288 K, with the sun, albedo and Earth-IR breakdown (§3.4).
- "SpaceX" and "NASA" restored where Rev 1.5 had replaced them. Third-party supplier and cell trade names removed.
- Private file paths and status wording that called the published paper a draft removed. Sections 4, 5 and 7, which Rev 1.5 left unwritten, are closed from figures already stated in this paper.
- Schematics S1–S6 are the Rev 1.6 sheets, listed earliest first and embedded in §16. They were re-rendered on 25 Dec 2026 at about 8:23 PM AEDT. Not locked.

**Revision note (Rev 1.7 draft, 26 Dec 2026, LOCAL ONLY, UNPUBLISHED).** Rev 1.7 draft adds the twin-skinned outer hull to the published Booster Station Rev 1.6. The twin-skinned outer hull was set as the working local baseline by Craig Hoenderop on 26 Dec 2026 (voice). Most Rev 1.6 sections below are carried forward unchanged: §1.1–§1.3, §2.1–§2.5, §3.1–§3.8, §4–§9, §10.1, §14 and §15. Rev 1.6 sections updated for Rev 1.7: "What it is not" and "Headline" (Preamble), "Scope and exclusions", "Contents", §1.4 (engine-basis provenance label), §10.2 (revision history), §11 (closing rule removed; text otherwise unchanged), §12 (Ship Station column), §13 (Rev 1.7 schematic rows) and §16 (local image paths). New in Rev 1.7: the plain-language summary, prior-art review, stay-in-lane statement, SpaceX Design Rules check, §2.6, §2.7, §3.9, §3.10, §3.11, §11.1, §15A and §17. Rev 1.7 additions are marked "Rev 1.7". Changes against Rev 1.6:

- **Twin-skinned outer hull (working local baseline, not locked):** the vehicle is 9.0 m diameter × 78 m overall length; the cryogenic tank barrel spans stations 3.66–68.0 m (1,819 m² barrel surface, π × 9.0 m × 64.34 m = 1,819.2 m²; the separate Rev 1.6 leak basis is 2,044 m²) and keeps its existing internal stringers **untouched**. The 30-layer reflective foil radiation-shield stack (the Rev 1.6 30-layer blanket, 1,763 m² / 1.32 t) is protected inside the vacuum cavity between the tank wall and the new outer skin, threaded over standalone G10 glass-epoxy M6 standoffs on a 250 mm grid (32,704 standoffs, 0.40 t, 0.99 kW pin conduction leak). The outermost layer is a white-coated 0.40 mm two-way beaded / dimpled 316H stainless steel outer skin (+8 % developed area, 7.77 t). This bullet records the earlier **full-coverage** scope, total twin-skin added mass **+8.17 t** [DERIVED], which is **SUPERSEDED**. The single live Rev 1.7 baseline is the **barrel-only** twin skin, **+7.04 t** [DERIVED] (§2.6, §3.11).
- **Outer-skin rigidity:** panel fundamental frequency **299 Hz** (simply supported, 250 mm grid), flat-panel flutter screening margin **71**, deflection **0.22 mm** at 5 kPa (DERIVED, §3.9).
- **Venting:** 0.5–1.0 mm aft-shingled lap seams give **3–14×** the ascent vent area required (source condition: seam ΔP ≤ 0.5 kPa, 2.5 kPa/s, 50 mm cavity), so no discrete vent valves are fitted. A dry nitrogen pad purge is kept against cryo-frost bridging the seams, and the inner shield layers are perforated so the inter-layer spaces reach vacuum on orbit (§3.9).
- **Heat leak (full-coverage, SUPERSEDED):** the Rev 1.6 leak of 3.044 kW plus the 0.987 kW (0.99 kW) G10 M6 standoff conduction gives **4.031 kW** [DERIVED] (§3.10, SUPERSEDED). The live barrel-only heat leak is **3.743–3.775 kW** nominal [DERIVED] (§3.11). The cryocooler plant is not re-sized in this draft.
- **Mass and margin:** full-coverage (SUPERSEDED) primary dry mass 236.696 t + 8.166 t = **244.862 t** [DERIVED]; its 1:1 screening gave nominal **+2.51 t** and full-RSS **−5.33 t** [DERIVED 1:1 approximation]. Barrel-only (live baseline): 236.696 t + 7.04 t = **243.736 t** dry [DERIVED]; 3-D rerun **+4.098 t** nominal / **−3.744 t** full-RSS, **FAIL** [DERIVED] (canonical, engine-count sweep, §2.6). With RVacs DROPPED (locked 29 Nov 2026; lock lifted 26 Dec 2026), the barrel-only twin-skin baseline with no RVac FAILS full-RSS (`23 SL, no RVac`: `−3.744 t` full-RSS).
- **Options evaluated and discarded:** flat 0.30 mm skin, rigid nano-microporous board on Booster Station, external-stringer bays, stainless Z-clips and ring-stiffened sealed double-wall tanks (§3.9.4). The hollow glass-microsphere vacuum jacket is kept only as an unverified backup.
- New §2.6, §3.9, §3.10 and §15A. The Rev 1.7 twin-skin cross-section schematic is embedded in §17.

**Update (Rev 1.7 draft, 26 Dec 2026, about 4:50 PM AEDT, LOCAL ONLY, UNPUBLISHED).** Verified local results added. **LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off.** On 26 Dec 2026 (5:51–5:52 PM AEDT), Craig Hoenderop lifted the 29 Nov 2026 RVac drop lock and adopted **26 SL + 1 fixed centre RVac** (**+30.664 t** full-RSS, 4-fold symmetric, zero bell overlap) as the locked Booster Station Rev 1.7 engine baseline. The 29 Nov 2026 decision that dropped RVacs stays on the record as history. Nothing in this draft is published.

- **Barrel-only twin skin:** the later twin-skin scope covers the cryogenic tank barrel only (1,763 m²). The forward end, remaining leak-basis area (2,044 − 1,763 m², comprising 196.9 m² nose + 56.5 m² barrel (66–68 m) + ~28 m² unreconciled leak-basis area, UNKNOWN), is left without an outer skin. Barrel-only added mass **+7.04 t** [DERIVED] is the single live Rev 1.7 baseline; the earlier full-coverage **+8.17 t** in §2.6 is **SUPERSEDED**. With RVacs DROPPED (locked 29 Nov 2026; lock lifted 26 Dec 2026), the barrel-only twin-skin baseline with no RVac FAILS full-RSS (`23 SL, no RVac`: `−3.744 t` full-RSS). Schematic 1 (§17) shows the barrel-only scope.
- **Single centre Raptor 3 Vacuum staging check (§2.7):** on the +7.04 t barrel-only basis, 3,650 t propellant, 31.2 t reserves [ASSUMED], 400 km circular LEO. One fixed Raptor 3 Vacuum in the dead centre, with the 3 centre sea-level engines **relocated** to blanked outer slots, closes full-RSS for 23, 24, 25 and 26 sea-level engines. **26 SL + 1 centre RVac, nominal +36.729 t, full-RSS +29.237 t** (PASS, DERIVED). 25 and 26 SL + 1 tie on margin within the optimiser scatter of at least ±2.8 t (25 SL + 1 reaches +30.151 t with 40 km forced ignition); 26 SL + 1 is preferred on 4-fold symmetry. RVac thrust basis: the Stage 2 / 3b base case used 280 tf [ASSUMED]; the locked V3 baseline is 275 tf vac [PUBLISHED]. Closeout rerun at 275 tf (§2.7.7): 24 / 25 / 26 SL + 1 centre RVac all PASS full-RSS at +28.649 / +30.450 / +30.664 t [DERIVED]; 23 SL + 1 was not rerun at 275 tf. Dropping the 3 centre sea-level engines (20 SL + 1) FAILS (−79.749 t full-RSS). Engine baseline locked: 26 SL + 1 fixed centre RVac (Craig Hoenderop, 26 Dec 2026, 5:51–5:52 PM AEDT); publication sign-off pending.
- **Forward methane dome (§3.11):** an internal 30-layer reflective foil blanket on the dry interior face of the forward methane dome is mandatory (0.06–0.10 t). Barrel-only steady-state orbital heat leak **3.743–3.775 kW** nominal. The Rev 1.6 18 + 2 cooler plant scales to about **23 + 2** (scaling flag only, not re-sized).
- **Schematics (§13, §17):** the two local Rev 1.7 Blender schematics and the approved 6:28 PM AEDT orbital hero re-render are referenced in chronological order, earliest first, and embedded in §17.
- New §2.7 and §3.11.

## Preamble (unnumbered)

### What this paper is
This paper examines a stripped Super Heavy booster used as a low Earth orbit propellant depot, called the **Booster Station** (Option A). The work began with passive multilayer insulation (MLI) alone: the 1 Dec 2026 Option A paper adopted zero cryocoolers as its thermal baseline. Following the delivered orbit-fuel cost and daily boil-off findings, the working baseline has moved to the next step: **MLI plus active cryocooling**, targeting as close to zero boil-off as is practicable. The passive MLI figures remain as the reference case the active cooling plant is sized to cancel. It is an independent engineering write-up from public sources and a stated model. It is not a SpaceX, NASA or FAA document, and SpaceX has not published an on-orbit boil-off rate for Super Heavy.

### What it is not
The Booster Station is not the Ship Station. The Ship Station (a Starship Block 2 Ship used as a depot) is a separate design with its own papers. The Ship Station orbital depot paper is **Ship Station — Orbital Depot Rev 1.4** (published 26 Dec 2026, `Craignut/starship-station`). The Ship Station active-cooling paper is **Ship Station — Starship Active Cooling Rev 1.9** (published 26 Dec 2026, `Craignut/Starship-Active-Cooling`). **No Ship Station figure is used as a Booster Station figure anywhere in this paper.** Ship Station figures appear only in the side-by-side divergence table (§12), labelled as Ship Station. The MLI process (blanket specification and heat-flux method) originated on the Booster Station and was reused by the Ship Station by reference.

### Headline (primary working baseline MLI + active cryocoolers; passive MLI figures kept as reference)

**Rev 1.7 draft headline: With RVacs DROPPED (locked 29 Nov 2026; lock lifted 26 Dec 2026), the barrel-only twin-skin baseline with no RVac FAILS full-RSS (`23 SL, no RVac`: `−3.744 t` full-RSS).** No sea-level engine count from 23 to 27 without an RVac closes full-RSS; the best no-RVac count is 26 SL at `−2.260 t` (FAIL) [DERIVED] (§2.6). The single centre RVac is now adopted: **26 SL + 1 fixed centre RVac** (+30.664 t full-RSS) is the locked Rev 1.7 engine baseline (Craig Hoenderop, 26 Dec 2026, 5:51–5:52 PM AEDT). **LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off.** On 26 Dec 2026 (5:51–5:52 PM AEDT), Craig Hoenderop lifted the 29 Nov 2026 RVac drop lock and adopted **26 SL + 1 fixed centre RVac** (**+30.664 t** full-RSS, 4-fold symmetric, zero bell overlap) as the locked Booster Station Rev 1.7 engine baseline. The 29 Nov 2026 decision that dropped RVacs stays on the record as history. Nothing in this draft is published.

**Primary working baseline: MLI plus active cryocooling, targeting as close to zero boil-off as is practicable.** Working baseline, not locked; awaiting Craig Hoenderop's sign-off to lock. Direction set by Craig Hoenderop, 22 Dec 2026, 11:31 AM AEDT; flip applied on his go-ahead "Flip 'em.", 22 Dec 2026. Demonstrated runtime floor set to 1 month (31 days / 744 h), provisional, framed strictly as a **conservative floor rather than a replacement or swap-out schedule** (Craig Hoenderop, voice, 24 Dec 2026): the coolers are an on-orbit experiment that may last 6 months, 1 year, or 5 years; anything beyond 31 days is a bonus, and the study does not use 31 days as a mission pivot point or imply changing coolers at one month.

| Primary working baseline item | Value | Label |
|---|---|---|
| Storage baseline | MLI + active cryocoolers (as close to zero boil-off as practicable) | Working baseline, not locked |
| Heat leak cancelled | 3.044 kW (1,727.7 W LOX + 1,316.3 W LCH4, volume-share split) | DERIVED |
| Cryocooler input, 90 K cryocooler N+2 central | 20.484 kWe (range 20.484–40.180 kWe across four published 90 K bases) | DERIVED |
| Cooler count, 170 W at 90 K | N = 18; N+1 = 19; **N+2 = 20 installed, 18 running, 2 spares** | DERIVED |
| ZBO hardware mass, model array | 4.276 t (station-heritage battery) / 4.026 t (modern battery) | DERIVED |
| Dry mass with MLI + ZBO, model array | 228.566 t (224.3 t + 4.276 t − 0.010 t patch) | DERIVED |
| Mass and dollar payback, ZBO only, N+2 | 4.80 days | DERIVED |
| Passive orbit-fuel loss avoided | $801,000–$907,800/day (US$90.0M/launch, 15–17 tankers) | DERIVED |
| 5-year propellant kept | 1,624.25 t, worth $1,461.825M–$1,656.735M | DERIVED |

| Reference item (passive MLI) | Value | Label |
|---|---|---|
| Propellant capacity | 3,650 t | PUBLISHED (SpaceX Starship specifications, as cited in the 1 Dec 2026 paper) |
| LOX / LCH4 split of 3,650 t | 2,846.92 t LOX / 803.08 t LCH4 (mixture ratio 3.545) | DERIVED |
| MLI blanket | 1,763 m² (62.34 m barrel) / 1.32 t | DERIVED (Schematics Rev 1.1 / 1.2) |
| Boil-off area basis for the leak | 2,044 m² | DERIVED (Schematics Rev 1.1 note) |
| Passive boil-off with MLI (reference case cancelled by the ZBO coolers) | 0.89 t/day = 1,098.6 L/day; 0.02438 %/day of 3,650 t | DERIVED (Schematics Rev 1.1 / 1.2) |
| Boil-off cost, Scenario A ($45M/hit) | $10,973/day ($10,972.60); $329,178/mo (30 d); $4.005M/year | DERIVED from ASSUMED $45M launch amortisation, 0.89 t/day DERIVED, 3,650 t PUBLISHED, 365 d/yr |
| Boil-off cost, Scenario B ($90M/hit) | $21,945/day ($21,945.21); $658,356/mo (30 d); $8.010M/year | DERIVED from ASSUMED $90M launch amortisation, 0.89 t/day DERIVED, 3,650 t PUBLISHED, 365 d/yr |
| Boil-off cost, Scenario C (25-cycle, $3.6M/hit hardware-only; refurb/ops excluded) | $878/day ($877.81); $26,334/mo (30 d); $0.320M/year | DERIVED from ASSUMED $3.6M 25-cycle hardware-only amortisation, 0.89 t/day DERIVED, 3,650 t PUBLISHED, 365 d/yr |
| Dry mass, passive baseline (21 engines, watch item not reversed) | 224.3 t (224.0–224.5 t) | DERIVED (Schematics Rev 1.2) |
| Total mass with propellant, passive | 3,874.3 t (21-engine passive baseline, before the +4.8 t reversal) | DERIVED |

The Scenario A / B / C boil-off costs above amortise the station's own launch once over the 3,650 t Booster Station load: launch cost × 0.89 t/day ÷ 3,650 t. They are a different basis from the orbit-fuel values in §6 and are not interchangeable. Rev 1.5 printed $53,305/day, $107,116/day and $4,285/day. Those figures charged the launch cost over Ship Station tank volumes and are not used in Rev 1.6.

**Rev 1.2 update (24 Dec 2026, working baseline awaiting Craig Hoenderop's sign-off to lock):**

| Rev 1.2 item | Value | Label |
|---|---|---|
| ZBO power, 90 K cryocooler | 20.484 kWe = 48.978 kW BOL | DERIVED |
| ZBO + 1.50 kWe housekeeping | 21.984 kWe = 52.564 kW BOL | DERIVED; housekeeping ASSUMED (Booster dark load) |
| 2 roll-out solar-array wings (56.0 kW BOL), spare, housekeeping on its own ring | **7.022 kW BOL** (12.54 %) | DERIVED |
| 2 roll-out solar-array wings, spare, if housekeeping moves onto the ZBO wings | **3.436 kW BOL** (6.14 %) | DERIVED |
| Added mass, N+2, incl. MLI 1.32 t and 2 roll-out solar array, housekeeping on its own ring | **5.669 t** | DERIVED |
| Added mass, N+1 | **5.584 t** (85 kg less) | DERIVED |
| Full added-mass payback, N+2 / N+1 | **6.37 days** / **6.27 days** | DERIVED |
| 31-day (provisional) propellant saved | **27.59 t** (34,056.6 L) | DERIVED |
| 31-day orbit-fuel value saved, US$90.0M/launch | **US$24.831M–$28.142M** | DERIVED |
| 31-day value saved, Scenario C | **US$0.993M–$1.126M** | DERIVED from ASSUMED |
| 6-month (180-day) propellant saved, unproven sensitivity | **160.2 t**, worth **US$144.18M–$163.404M** | DERIVED |
| Full 3,650 t fill, tanker count | 37 at 100 t/tanker nominal; 38–39 with fill boil-off or net delivery | DERIVED |
| Tanker cadence to fill inside 31 days | 1 tanker every **0.795–0.838 days** (19.1–20.1 h) | DERIVED |
| Fill duration at 1 tanker/week | **37–39 weeks** (about 8.5–9.0 months) | DERIVED |
| 31-day run demonstrated on the flight-class 90 K high-capacity cooler | **YES** on the ground (EM, NASA GRC SMiRF); flight unit in zero-g **UNKNOWN** | PUBLISHED / UNKNOWN |
| On-orbit cooler swap-out / replacement | **UNKNOWN**: not yet designed in | UNKNOWN |
| roll-out solar array mounting on the Booster Station (Rev 1.2 status) | WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop): deployable nose-cone stowage (§3.6) | Working baseline, not locked |

**Rev 1.3 update (24 Dec 2026): 23 sea-level Raptor 3 engines, Option A outer-ring layout, §2.2 +4.8 t watch item reversed, Option B blanking-plate credit −0.110 t (final rerun; working baseline awaiting Craig Hoenderop's sign-off to lock):**

| Rev 1.3 item | Value | Label |
|---|---|---|
| Engines | **23 sea-level Raptor 3**; 10 of 33 thrust-plate positions blanked; zero vacuum Raptors; sea-level Raptor 3s fly the whole mission including Hohmann circularisation | Working baseline, not locked |
| Option A outer-ring layout | 3 centre + 10 inner + 10 outer, alternating 36° spacing on the 20-position outer ring | Working baseline, not locked |
| Liftoff thrust | 23 × 250 tf = **5,750 tf** | DERIVED; 250 tf per engine [PUBLISHED] |
| Mass flow at full throttle | **769.23 kg/s** per engine; **17,692.3 kg/s** for 23 engines (historical 21 engines: 16,153.8 kg/s) | DERIVED |
| §2.2 watch item | Reversed: +1.80 t (methane wall cut) + +3.00 t (slow-fill vaporiser credit) = **+4.8 t** back in dry mass | Working baseline, not locked |
| Two extra engines, dry-mass addition | **+3.440 t installed** (2 × 1.720 t; 1.720 t = 1,525 kg engine + 195 kg vehicle-side) / **+3.050 t engine-only sensitivity** (2 × 1.525 t) | DERIVED; unit masses PUBLISHED (Schematics Rev 1.1 / 1.2) |
| Option B blanking-plate credit | **−0.110 t** (12 → 10 plates, 2 × 55 kg mid) on all four 23-engine dry masses | DERIVED from ASSUMED (Schematics Rev 1.1) |
| Dry mass, ZBO station-heritage battery, 23 engines, +4.8 t reversed, −0.110 t credit (primary baseline) | **236.696 t** = 228.566 t + 4.8 t + 3.440 t − 0.110 t | DERIVED |
| Dry mass, ZBO station-heritage battery engine-only sensitivity / Passive / ZBO roll-out solar array | 236.306 t / 232.430 t / 236.779 t | DERIVED |
| Liftoff T/W, ZBO station-heritage battery primary | **1.4794** (1.4151 static with one engine out) | DERIVED |
| Powered ascent burn, ZBO station-heritage battery primary | **283.5 s** (historical 21-engine: 295.5 s; −12.0 s) | DERIVED |
| Gravity loss, ZBO station-heritage battery primary | **1,197.48 m/s** (−79.4 m/s vs historical 21-engine 1,276.87 m/s) | DERIVED |
| Orbit | Starbase 25.997° N, due east → 150 × 400 km transfer → Hohmann circularisation 72.51 m/s (6.000 t) → 400 × 400 km circular LEO. The passive case inserts to 150 × 387.4 km and circularises with 76.11 m/s (DERIVED); the about 400 km apogee applies to the primary baseline (399.960 km). | DERIVED; orbit ASSUMED (1 Dec 2026 paper) |
| Reserves kept in orbit | **31.2 t** (FR 6.6 t + RES 14.6 t + BENCH 10.0 t), intact | ASSUMED (same as 1 Dec model) |
| Propellant margin, ZBO station-heritage battery primary, nominal | **+10.671 t** (+133.1 m/s) | DERIVED |
| Propellant margin, ZBO station-heritage battery primary, full RSS | **+2.836 t** (+34.9 m/s) after a 7.834 t dispersion stack: **YES, closes** | DERIVED |
| Full-RSS margin, other three 23-engine cases | ZBO station-heritage battery engine-only +3.215 t; Passive +6.854 t; ZBO roll-out solar array +2.787 t: all **YES, close** | DERIVED |
| Solar array wing mass (Item 2) | roll-out solar-array supplier **331 kg/wing**, **0.662 t for 2 wings**, 28 kW BOL each, held. The ~600 kg/wing secondary-source figure (+0.538 t for 2 wings) kept as a sensitivity only: full-RSS margin ~+2.00 t with mount booked, +2.249 t without mount (1:1 approximation) | PUBLISHED (roll-out solar-array supplier data sheet v1, 10-2-2025); secondary-source REPORTED; margins DERIVED 1:1 approximation |
| Vehicle-side mast / wing-mount / SADA / deployment hardware (Item 1) | **+0.250 t** central (band 0.15–0.35 t), booked into ZBO roll-out solar array | ASSUMED |
| ZBO roll-out solar array dry mass with mount booked | 236.779 t + 0.250 t = **237.029 t** (band 236.929–237.129 t) | DERIVED from ASSUMED |
| ZBO roll-out solar array full-RSS margin | Exact 3-D rerun at 236.779 t: **+2.787 t** (JSON). With +0.250 t mount booked at 237.029 t: **~+2.537 t** (band +2.437 to +2.637 t), DERIVED 1:1 mass-margin approximation, no new 3-D rerun yet | JSON rerun / DERIVED approximation |
| Solar-array carriage path (Item 3) | **Deployable nose-cone stowage**: two rolled roll-out solar array wings stowed inside the 10 m von Kármán nose cone during ascent, deployed post-LEO; zero external wing drag on ascent. WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop) | Working baseline, not locked |
| Nose-cone opening mechanism and internal nose-bay layout | **WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop)**: reference medium-lift vehicle pneumatic latch + pusher mechanics as the opening-mechanism baseline. Separation-mechanism mass and fairing recovery-kit mass: SpaceX holds these values; this study does not have them. Not a fundamental unknown; not available to this study; unbooked in the dry-mass ledger. ZBO roll-out solar array booked-mount margin stays **~+2.537 t** full RSS (DERIVED 1:1 approximation) before this unbooked mass. Deployment: **suborbital jettison during ascent for fairing recovery** (decision 24 Dec 2026, Craig Hoenderop), timed to reference medium-lift vehicle's separation criterion; post-LEO hinged retention dropped. Margin unchanged and conservative; reference medium-lift vehicle fairing separation basics are held as the datum; no further investigation or staged-jettison rerun (§3.6) | Mechanism PUBLISHED (reference medium-lift vehicle user's guide, April 2020); masses known to SpaceX, not held by this study |
| Zero-margin liftoff propellant, ZBO station-heritage battery (fixed dry mass) | 3,598.609 t installed (51.391 t less than 3,650 t); 3,592.933 t engine-only (57.067 t less) | DERIVED (interpolation) |

Two different numbers, not to be confused: **+3.440 t** is the dry-mass addition for the two extra sea-level Raptor 3 engines (installed); **+2.836 t** is the full-RSS worst-case propellant margin of the ZBO station-heritage battery primary baseline.

**Rev 1.7 draft addition (26 Dec 2026, working local baseline, not locked): twin-skinned outer hull.** A white-coated 0.40 mm two-way beaded / dimpled 316H stainless outer skin on standalone G10 glass-epoxy M6 standoffs at 250 mm, over the 30-layer reflective foil radiation-shield stack held in the vacuum cavity, with the internal stringers untouched. This paragraph records the earlier full-coverage scope, added mass **+8.17 t** (7.77 t skin + 0.40 t standoffs), heat leak **3.044 kW → 4.031 kW**, 1:1 full-RSS screening **−5.33 t** [DERIVED], which is **SUPERSEDED**. Panel frequency **299 Hz**, flutter screening margin **71** [DERIVED]. The single live Rev 1.7 baseline is the barrel-only twin skin below. The Rev 1.6 MLI + active cryocooler baseline above is otherwise unchanged. Detail in §2.6, §3.9 and §3.10.

**Rev 1.7 draft update (26 Dec 2026, local study, not locked).** With RVacs DROPPED (locked 29 Nov 2026; lock lifted 26 Dec 2026), the barrel-only twin-skin baseline with no RVac FAILS full-RSS (`23 SL, no RVac`: `−3.744 t` full-RSS). Barrel-only twin skin **+7.04 t** (live baseline; forward end left without an outer skin). With one fixed centre Raptor 3 Vacuum and the 3 centre sea-level engines relocated outward, **26 SL + 1 centre RVac** gives nominal **+36.729 t** and full-RSS **+29.237 t** to 400 km circular LEO (PASS, DERIVED; RVac Isp, thrust and mass and the 31.2 t reserves ASSUMED). 25 and 26 SL + 1 tie on margin within the optimiser scatter of at least ±2.8 t (25 SL + 1 reaches +30.151 t with 40 km forced ignition); 26 SL + 1 is preferred on 4-fold symmetry. RVac thrust basis: the Stage 2 / 3b base case used 280 tf [ASSUMED]; the locked V3 baseline is 275 tf vac [PUBLISHED]. Closeout rerun at 275 tf (§2.7.7): 24 / 25 / 26 SL + 1 centre RVac all PASS full-RSS at +28.649 / +30.450 / +30.664 t [DERIVED]; 23 SL + 1 was not rerun at 275 tf. **26 SL + 1 fixed centre RVac is the locked Rev 1.7 engine baseline** (Craig Hoenderop, 26 Dec 2026, 5:51–5:52 PM AEDT). Barrel-only orbital heat leak **3.743–3.775 kW** nominal with the mandatory internal forward-dome blanket (DERIVED). **LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off.** On 26 Dec 2026 (5:51–5:52 PM AEDT), Craig Hoenderop lifted the 29 Nov 2026 RVac drop lock and adopted **26 SL + 1 fixed centre RVac** (**+30.664 t** full-RSS, 4-fold symmetric, zero bell overlap) as the locked Booster Station Rev 1.7 engine baseline. The 29 Nov 2026 decision that dropped RVacs stays on the record as history. Nothing in this draft is published. Detail in §2.7, §3.11 and §17.

### Scope and exclusions
- LEO only, 400 km (ASSUMED orbit, 1 Dec 2026 paper). One stripped Super Heavy as the depot. Lunar and deep-space trajectory work is out of current scope and kept only as reference (1 Dec 2026 paper; lunar/deep-space scope parked since 30 Nov 2026).
- Nothing is carried over from the Ship Station design (its nose-bay deployment, nose cap, payload dispenser slot, payload-margin check or TPS questions).
- Rev 1.2 and Rev 1.3 remain in `Craignut/starship-station` as earlier revisions. Rev 1.5 is the published revision that Rev 1.6 corrected. Rev 1.6 is the current published Booster Station revision and is not locked. This Rev 1.7 is a local unpublished draft.

### Contents
Plain-language summary · Prior-art review · Stay-in-lane statement · SpaceX Design Rules check · Preamble · 1 The vehicle · 2 Mass · 3 The MLI process · 4 Bare Booster baseline · 5 Fill counts · 6 Cost · 7 Propellant transfer · 8 Uncertainties · 9 Methods and labels · 10 Sources and revision history · 11 Booster Station: working conclusions · 12 Booster Station vs Ship Station divergence table · 13 Booster Station render and drawing index · 14 Booster Station pipework and QD schematics · 15 Booster Station: Rev 1.6 open items · 15A Booster Station: Rev 1.7 draft open items · 16 Booster Station: Rev 1.6 schematics S1–S6 · 17 Booster Station: Rev 1.7 schematics and hero render (twin-skin cross-section, centre RVac aft engine bay and orbital hero view)

---

## 1. The vehicle

### 1.1 Vehicle
Option A: stripped Super Heavy booster as an LEO propellant depot, 9 m × 78 m (68 m barrel + 10 m nose), 23 sea-level Raptor 3 (Rev 1.3; the 1 Dec 2026 paper and Schematics Rev 1.1 carried 21 sea-level Raptor 3, §1.4), no grid fins, catch hardware, tiles or hot-stage ring, outer down-runners, 5-year design life, 400 km LEO (1 Dec 2026 paper; dimensions PUBLISHED / locked; orbit ASSUMED). Later updates carried by Schematics Rev 1.1 / 1.2: aft skirt 3.66 m, MLI 1,763 m² / 1.32 t, passive boil-off 0.89 t/day, dry mass 224.3 t, transfer line bore 0.25 m.

### 1.2 Propellant load
**Capacity: 3,650 t (PUBLISHED**, SpaceX Starship specifications, as cited in the 1 Dec 2026 paper).

| Tank | Volume | Mass | Label |
|---|---|---|---|
| LOX | 2,439 m³ (2,434.8 m³ ID at 4 mm wall), station 3.66–42.0 m, L = 38.34 m | 2,846.92 t (77.998 %) | Volume DERIVED, 9.0 m OD cylinder, domes excluded; mass DERIVED (3,650 t at mixture ratio 3.545) |
| LCH4 | 1,654 m³ (1,651.1 m³ ID at 4 mm wall), station 42.0–68.0 m, L = 26.00 m | 803.08 t (22.002 %) | Volume DERIVED, 9.0 m OD cylinder, domes excluded; mass DERIVED |
| **Total** | 4,093 m³ (4,085.9 m³ ID at 4 mm wall), station 3.66–68.0 m, L = 64.34 m | **3,650 t** | Volume DERIVED, 9.0 m OD cylinder, domes excluded; capacity PUBLISHED; mass split DERIVED |


Rev 1.5 stated 2,495 m³ LOX, 1,901 m³ LCH4 and 4,396 m³ total. Those were the 1-atm normal-boiling-point liquid volumes of the mass split, not the volumes enclosed by the tank stations. Rev 1.6 books the station volumes above.

The 3,650 t load (PUBLISHED) fits inside 4,093 m³ under subcooled loading. At about 1,240 kg/m³ LOX and 450 kg/m³ LCH4 (ASSUMED), the liquid volumes are 2,296 m³ LOX + 1,785 m³ LCH4 = 4,081 m³ (DERIVED). Warm 1-atm normal-boiling-point storage would cap 4,093 m³ at about 3,395 t (DERIVED). If the subcooled LOX and LCH4 fills are balanced, the common bulkhead sits slightly aft of 42 m, at about 40.5 m.

Starship runs LOX and liquid methane (LCH4), not hydrogen.

### 1.3 Operations inputs used later
- Tanker delivery 100 t per flight: ASSUMED (file 04 benchmark). Net delivered per tanker recorded as 94.81 t for a 100 t offload (research note, 29 Nov 2026, DERIVED).
- Tanker cadence 6 days: REPORTED, SpaceX's target as described by NASA OIG IG-26-004; not demonstrated. A 2-day cadence is an ASSUMED aggressive case.
- Launch-cost basis: US$90.0M per dedicated Starship launch (PUBLISHED, a commercial space-station operator's FY2025 securities filing, 10 Mar 2026), the basis Craig Hoenderop set on 22 Dec 2026. Scenario A $45M/hit, Scenario B $90M/hit and Scenario C $3.6M/hit (25-cycle hardware-only) are ASSUMED amortisations.

### 1.4 Booster Station: engine configuration (Rev 1.3, working baseline, not locked)
- **Rev 1.3: 23 sea-level Raptor 3 engines** on the standard 33-position thrust plate (3 centre + 10 inner + 20 outer), **10 of 33 positions closed with blanking plates**, **zero vacuum Raptors**. The sea-level Raptor 3s fly the entire mission, including the Hohmann circularisation burn to 400 × 400 km.
- **Option A outer-ring layout:** 3 centre + 10 inner + 10 outer, the 10 outer engines alternating at 36° spacing on the 20-position outer ring.
- Historical (1 Dec 2026 paper; Schematics Rev 1.1 sheet 2): 21 sea-level Raptor 3 (3 centre + 10 inner + 8 outer), 12 outer positions blanked, no RVac.
- Thrust per engine 250 tf sea level (PUBLISHED, Schematics Rev 1.1). Liftoff thrust 23 × 250 tf = **5,750 tf** (DERIVED; historical 21 × 250 tf = 5,250 tf).
- Engine basis in the ascent model: 250 tf sea level [PUBLISHED]; 325 s sea-level Isp and 347.5 s vacuum Isp [ASSUMED] (the only official Raptor 3 Isp in the team research file is 350 s, with the ambient condition unstated); locked model basis, matches `ascent3d.py`. Mass flow 769.23 kg/s per engine at full throttle, constant per engine at a given throttle; 23 engines **17,692.3 kg/s** (DERIVED).
- Engine mass: 1,525 kg engine + 195 kg vehicle-side = 1,720 kg installed per engine (PUBLISHED unit masses, Schematics Rev 1.1 / 1.2). Two extra engines: **+3.440 t installed** or **+3.050 t engine-only** (DERIVED).
- **Option B blanking-plate mass credit: −0.110 t**, booked in all four final-rerun dry masses. 12 → 10 blanking plates at 55 kg per plate mid: 2 × 55 kg = 110 kg (DERIVED from the Schematics Rev 1.1 basis 12 plates, 0.36–0.96 t incl. TPS, mid 0.66 t, ASSUMED).

---

## 2. Mass

### 2.1 MLI baseline
30-layer (25 mm) external roll-wrapped blanket, 62.34 m barrel (3.66–66 m), **1,763 m², 1.32 t mid** (DERIVED, Schematics Rev 1.1). Areal density 1,320 kg / 1,763 m² = **0.749 kg/m²** (DERIVED), inside the 1 Dec 2026 source band 0.62–0.87 kg/m². The boil-off leak uses a separate **2,044 m²** area basis (13 Nov basis 2,147 m² less the 103 m² wetted-area cut; DERIVED). The two areas are different quantities: 1,763 m² is the installed blanket area; 2,044 m² is the area behind the booked leak.

### 2.2 Dry mass
- Passive baseline: **224.3 t (224.0–224.5 t)**, DERIVED, Schematics Rev 1.2, zero cryocoolers, radiator band dropped. The 1 Dec 2026 paper gave 224.4 t (224.1–224.6 t).
- Watch item, Rev 1.2 wording (historical): the −1.80 t methane wall cut (pending burst test) and the −3.00 t slow-fill vaporiser credit (may be unearned) sit inside the dry mass. If both reverse, +4.8 t.
- **Rev 1.3: watch item reversed.** The −1.80 t methane wall cut and the −3.00 t slow-fill vaporiser credit are reversed back into dry mass: **+4.8 t** on every Rev 1.3 dry mass. Passive 224.3 t → 229.100 t; ZBO station-heritage battery 228.566 t → 233.366 t; ZBO roll-out solar array 228.649 t → 233.449 t (all at 21 engines, before the two extra engines; DERIVED).
- **Rev 1.3: Option B blanking-plate credit −0.110 t** booked on all four 23-engine dry masses (§1.4). Rev 1.3 dry masses: Passive 232.430 t; ZBO station-heritage battery 236.696 t (primary baseline); ZBO station-heritage battery engine-only 236.306 t; ZBO roll-out solar array 236.779 t (§2.5; DERIVED). With the +0.250 t vehicle-side mount hardware booked (§2.4), ZBO roll-out solar array is **237.029 t** (band 236.929–237.129 t; DERIVED from ASSUMED).

### 2.3 Booster Station: dry mass with MLI + active cryocoolers (model array, file 06 Rev 1.2)

| Item | Value | Label |
|---|---|---|
| Dry mass, passive baseline (21 engines, watch item not reversed) | 224.3 t | DERIVED |
| ZBO hardware, 90 K cryocooler N+2, station-heritage battery | +4.276 t | DERIVED |
| Remove housekeeping reject patch (ZBO band reinstated) | −0.010 t | ASSUMED patch |
| **Dry mass with MLI + ZBO, station-heritage battery** (21 engines, watch item not reversed) | **228.566 t** (228.266–228.766 t) | DERIVED |
| Same, modern battery | 228.316 t | DERIVED |
| NASA CFMPP threshold, station-heritage battery | 231.531 t | DERIVED |

Orbit closure, historical (file 07 Rev 1.0 re-run, 21 engines, watch item not reversed): central 228.566 t closes with **+3.430 t / +43.4 m/s** full RSS; threshold 231.531 t closes with +0.662 t / +8.3 m/s: **YES**. Rev 1.2 recorded the +4.8 t reversed case as not re-run: UNKNOWN.

**Rev 1.3 (§2.5): with the +4.8 t watch item reversed, 23 sea-level Raptor 3 engines and the Option B −0.110 t blanking-plate credit, ZBO station-heritage battery at 236.696 t closes with +2.836 t / +34.9 m/s full RSS: YES.**

### 2.4 Booster Station: housekeeping power, roll-out solar array margin and added mass (Rev 1.2, working baseline, not locked)

Method as Ship Station Rev 1.0 §2.4, computed with the Booster Station's own plant figures. Central basis: 90 K cryocooler N+2, station-heritage battery.

**Housekeeping.** 1.50 kWe is the Booster Station Option A dark load (valves, controls, heaters; ASSUMED, 1 Dec 2026 paper). On the booked Booster basis, housekeeping stays on the existing 0.70 m / 1.57 kW triple-junction housekeeping ring (0.079 t), and the ZBO plant carries its own array (file 06 Rev 1.1 §3). Whether the ZBO wings also carry housekeeping is not decided: **UNKNOWN**. Both cases are shown.

**Solar margin.** BOL factor 2.39103 (DERIVED). roll-out solar-array: 28 kW BOL and 331 kg per wing (PUBLISHED, roll-out solar-array supplier data sheet v1, 10-2-2025). Alternate mass ~600 kg per wing (REPORTED, secondary-source): matches the CRS-35 as-launched cargo-vehicle trunk cargo mass of 597.5 kg/wing rather than the bare wing mass. **Rev 1.3 decision (Item 2): hold 331 kg/wing (published roll-out solar-array wing mass) (0.662 t for 2 wings); the ~600 kg/wing secondary-source figure is kept as a sensitivity only** (§2.5).

| Case | ZBO (kWe) | HK on ZBO wings (kWe) | BOL required (kW) | Wings | Spare BOL (kW) | Verdict |
|---|---|---|---|---|---|---|
| 90 K cryocooler, housekeeping on its own ring | 20.484 | 0 | 48.978 | 2 = 56.0 kW | **7.022** (12.54 %) | **YES** |
| 90 K cryocooler, housekeeping moved onto ZBO wings | 20.484 | 1.50 | 52.564 | 2 = 56.0 kW | **3.436** (6.14 %) | **YES** |
| 90 K cryocooler + housekeeping, 3 wings | 20.484 | 1.50 | 52.564 | 3 = 84.0 kW | 31.436 (37.42 %) | **YES** |
| NASA CFMPP threshold, housekeeping on its own ring | 40.180 | 0 | 96.072 | 4 = 112.0 kW | 15.928 | **YES** |
| NASA CFMPP threshold | 40.180 | 0 | 96.072 | 3 = 84.0 kW | −12.072 | **NO** |

The booked 5-year end-of-life derate 0.90 is kept (conservative). Minimum wing count: 2 for both central cases.

**Eclipse battery.** ZBO only: **51.814 kWh** (0.682 t station-heritage / 0.432 t modern). ZBO + housekeeping: **55.608 kWh** (0.731 t station-heritage), +0.050 t. Cycles: **483.0** in 31 days (4.60 % of the ~10,500 station-heritage Li-ion cycles); 2,804.8 in 180 days.

**Radiator band, 9.0 m barrel, circumference 28.274 m.** ZBO only: **147.974 m²**, 1.015 t, **5.234 m** axial full 360° wrap (10.467 m leeward 180°). With 1.5 kW housekeeping heat: **157.408 m²**, 1.067 t, **5.567 m** full wrap (11.134 m half wrap). Both inside the 12 m band zone (54–66 m, 339 m²): **YES**.

**Mass build-up, 90 K cryocooler N+2, station-heritage battery, 2 roll-out solar array wings.** The Rev 1.2 build-up below carries no mast mass. **Rev 1.3 (Item 1): vehicle-side mast / wing-mount / SADA / deployment hardware booked at +0.250 t central (band 0.15–0.35 t, ASSUMED)** in the ZBO roll-out solar array dry mass (see the Rev 1.3 rows at the end of the table).

| Item | Mass (t) | Label |
|---|---|---|
| ZBO hardware with model array, station-heritage battery | 4.276 | DERIVED |
| Replace model array 0.579 t with 2 roll-out solar array wings 0.662 t | +0.083 | DERIVED |
| ZBO hardware with 2 roll-out solar array | 4.359 | DERIVED |
| Remove housekeeping reject patch | −0.010 | ASSUMED |
| MLI blanket | +1.32 | DERIVED |
| **Added incl. MLI, N+2, housekeeping on its own ring (Case R)** | **5.669** | DERIVED |
| Added incl. MLI, N+1 (Case R) | 5.584 | DERIVED |
| Added incl. MLI, N (Case R) | 5.499 | DERIVED |
| Housekeeping battery +0.050 and radiator growth +0.052 if housekeeping moves onto the ZBO plant (Case C) | +0.102 | DERIVED |
| **Added incl. MLI, N+2, Case C** | **5.771** | DERIVED |
| the ~600 kg/wing secondary-source figure sensitivity, extra on 2 wings | +0.538 | DERIVED from REPORTED |
| Dry mass with MLI + ZBO + 2 roll-out solar array, Case R, N+2 (21 engines, watch item not reversed) | 228.649 t | DERIVED |
| Rev 1.3 ZBO roll-out solar array dry mass, 23 engines, +4.8 t reversed, +3.440 t engines, −0.110 t Option B credit (exact JSON rerun basis, mount not included) | 236.779 t | DERIVED |
| Vehicle-side mast / wing-mount / SADA / deployment hardware, 2 wings (Item 1) | +0.250 (band 0.15–0.35) | ASSUMED |
| **Rev 1.3 ZBO roll-out solar array dry mass with mount hardware booked** | **237.029 t** (band 236.929–237.129 t) | DERIVED from ASSUMED |

**Vehicle-side mount hardware (Item 1, Rev 1.3).** Published SADA masses are 0.010–0.016 t for two: published solar-array drive assembly datasheets: under 5.0 kg, 8.0 kg and 6.2 kg each (PUBLISHED datasheets; two-wing totals DERIVED). Roll-out solar array booms self-deploy on stored strain energy with no deployment motor (PUBLISHED, roll-out solar-array supplier data sheet v1 10-2-2025). Hull brackets, launch locks, harness and SADA drive electronics are unpublished: **UNKNOWN**, covered inside the 0.15–0.35 t engineering estimate. Whether the roll-out solar-array supplier 331 kg wing mass includes the root yoke and spacecraft adapter: **UNKNOWN**.

**Wing-mass sensitivity (Item 2, Rev 1.3).** Baseline: 331 kg/wing (published roll-out solar-array wing mass), 0.662 t for 2 wings (PUBLISHED). The ~600 kg/wing secondary-source figure adds +0.538 t for 2 wings (DERIVED from REPORTED) and is a sensitivity only: ZBO roll-out solar array full-RSS margin ~+2.00 t with the mount booked, or +2.249 t without the mount (DERIVED 1:1 mass-margin approximation, no new 3-D rerun).

### 2.5 Booster Station: 23-engine ascent and orbit closure with the +4.8 t watch item reversed and the Option B blanking-plate credit (Rev 1.3, working baseline, not locked)

Source: the Rev 1.3 orbit-closure results record (the 23-engine 3-D ascent and orbit-closure rerun, final 23-engine 3-D ascent and orbit-closure rerun with Craig Hoenderop's Option B blanking-plate credit −0.110 t and the Option A outer-ring layout, 24 Dec 2026). Model: exact 1 Dec 2026 3-D ascent model (`ascent3d.py` / `ascent3d_shortfall_1dec.py`; 3-D ECI point mass, J2, US76 atmosphere; multi-start Nelder-Mead). Trajectory: Starbase 25.997° N, due east, to a 150 × 400 km transfer orbit, then a Hohmann circularisation burn to 400 × 400 km circular LEO. Liftoff propellant 3,650 t in every case below. Reserves FR 6.6 t + RES 14.6 t + BENCH 10.0 t = 31.2 t (ASSUMED, same as the 1 Dec model). Full RSS = RSS of the adverse deltas of headwind, Cd +20 %, Isp −1 % and thrust −2 % (DERIVED). Margin = nominal mass in orbit − dry − reserves (− full RSS for the full-RSS margin). All trajectory, margin and flow figures DERIVED.

**Dry-mass build-up to the Rev 1.3 cases (DERIVED):**

| Case | Rev 1.2 dry mass (21 engines, watch item not reversed) | + watch item reversed | + two extra engines | + Option B blanking-plate credit | Rev 1.3 dry mass (23 engines) |
|---|---|---|---|---|---|
| Passive | 224.300 t | +4.8 t | +3.440 t installed | −0.110 t | **232.430 t** |
| **ZBO station-heritage battery (primary baseline)** | 228.566 t | +4.8 t | +3.440 t installed | −0.110 t | **236.696 t** |
| ZBO station-heritage battery, engine-only sensitivity | 228.566 t | +4.8 t | +3.050 t engine-only | −0.110 t | **236.306 t** |
| ZBO roll-out solar array | 228.649 t | +4.8 t | +3.440 t installed | −0.110 t | **236.779 t** |

**23-engine closure results, +4.8 t reversed, Option B −0.110 t booked, 3,650 t liftoff propellant:**

| Case (23 engines) | Dry mass (t) | Liftoff T/W | T/W, 1 engine out (static) | Powered ascent (s) | Gravity loss (m/s) | Nominal margin (t (m/s)) | Full RSS (t) | Full-RSS margin (t (m/s)) | Closes, full RSS |
|---|---|---|---|---|---|---|---|---|---|
| Passive | 232.430 | 1.4810 | 1.4166 | 283.0 | 1,200.73 | +14.648 (+184.3) | 7.794 | **+6.854** (+85.0) | YES |
| **ZBO station-heritage battery, installed +1.720 t/engine (primary baseline)** | 236.696 | 1.4794 | 1.4151 | 283.5 | 1,197.48 | +10.671 (+133.1) | 7.834 | **+2.836** (+34.9) | YES |
| ZBO station-heritage battery, engine-only sensitivity +1.525 t/engine | 236.306 | 1.4796 | 1.4152 | 283.0 | 1,194.06 | +10.917 (+136.3) | 7.702 | **+3.215** (+39.6) | YES |
| ZBO roll-out solar array, installed +1.720 t/engine | 236.779 | 1.4794 | 1.4151 | 283.0 | 1,198.52 | +10.526 (+131.3) | 7.739 | **+2.787** (+34.3) | YES |

**Losses, Δv, limits, burnout and transfer orbit (all four cases):**

| Case (23 engines) | Drag (m/s) | Steering (m/s) | Back-pressure (m/s) | Ideal Δv (m/s) | Circularisation Δv (m/s) (propellant) | Total ideal + circularisation + plane Δv (m/s) | Max-q (kPa) | Max g | Burnout altitude (km) | Transfer orbit (km) | Inclination (°) | Powered-ascent propellant (t) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Passive | 24.47 | 154.71 | 51.77 | 8,831.25 | 76.11 (6.295 t) | 8,907.48 | 33.56 | 4.00 | 150.523 | 150.000 × 387.362 | 25.996 | 3,597.86 |
| **ZBO station-heritage battery (primary baseline)** | 25.01 | 157.53 | 51.88 | 8,834.95 | 72.51 (6.000 t) | 8,907.58 | 33.59 | 4.00 | 150.542 | 150.000 × 399.960 | 25.996 | 3,602.13 |
| ZBO station-heritage battery, engine-only | 24.85 | 162.55 | 51.88 | 8,835.75 | 73.11 (6.048 t) | 8,908.98 | 33.48 | 4.00 | 150.512 | 150.000 × 397.847 | 25.996 | 3,601.84 |
| ZBO roll-out solar array | 24.55 | 157.81 | 51.83 | 8,835.83 | 72.50 (5.998 t) | 8,908.44 | 33.49 | 4.00 | 150.492 | 150.000 × 399.997 | 25.996 | 3,602.28 |

**Full-RSS dispersion stacks (adverse deltas, t):**

| Case (23 engines) | Headwind | Cd +20 % | Isp −1 % | Thrust −2 % | Full RSS |
|---|---|---|---|---|---|
| Passive | −2.575 | −0.365 | −7.236 | −1.279 | 7.794 |
| **ZBO station-heritage battery (primary baseline)** | −2.591 | −0.619 | −7.256 | −1.279 | 7.834 |
| ZBO station-heritage battery, engine-only | −2.550 | −0.321 | −7.161 | −1.196 | 7.702 |
| ZBO roll-out solar array | −2.626 | −0.452 | −7.152 | −1.277 | 7.739 |


The "Total ideal + circularisation + plane Δv" column includes a plane-change term of about 0.12 m/s (DERIVED). Ideal Δv plus circularisation Δv alone is about 0.12 m/s lower.

**Throttle (as recorded in the results file):**

| Case (23 engines) | Minimum throttle | Throttle-below-full window (s) |
|---|---|---|
| Passive | 0.18730 | 46–282 |
| **ZBO station-heritage battery (primary baseline)** | 0.18838 | 46–282 |
| ZBO station-heritage battery, engine-only | 0.18723 | 46–282 |
| ZBO roll-out solar array | 0.18725 | 46–282 |

The window is the span from the first to the last sample below full throttle; it covers both the max-q throttle and the later 4 g throttle.

**Primary baseline, ZBO station-heritage battery, 23 engines, 236.696 t dry:**
- Liftoff mass 3,886.696 t; liftoff T/W **1.4794**, 1.4151 static with one engine out. The trajectory itself models no engine-out.
- Powered ascent burn **283.5 s**, using **3,602.13 t**. Full-throttle time to expend the 3,650 t load: 206.30 s (23 engines) against 225.95 s (historical 21 engines).
- Losses: gravity **1,197.48 m/s**, drag 25.01 m/s, steering 157.53 m/s, back-pressure 51.88 m/s; ideal Δv 8,834.95 m/s.
- Insertion: burnout altitude 150.542 km; transfer orbit 150.000 × 399.960 km, inclination 25.996°. Hohmann circularisation **72.51 m/s** using **6.000 t**, to 400 × 400 km circular. Total ideal + circularisation Δv 8,907.58 m/s.
- Limits: max 4.00 g; max-q 33.59 kPa. Minimum throttle 0.18838; throttle-below-full window 46–282 s.
- Mass in orbit, nominal: 278.567 t = dry 236.696 t + reserves 31.2 t + nominal margin 10.671 t. Reserves intact.
- Nominal margin **+10.671 t** (+133.1 m/s).
- Full-RSS dispersion stack **7.834 t**: headwind −2.591 t, Cd +20 % −0.619 t, Isp −1 % −7.256 t, thrust −2 % −1.279 t.
- Full-RSS margin **+2.836 t** (+34.9 m/s): **YES, closes**.

**Historical comparison, 23 engines (Rev 1.3 final rerun) vs 21 engines (21-engine figures are prior sweep comparison only, `07_orbit_closure_watch_raptor_sweep_results.json`):**

| Item, ZBO station-heritage battery, +4.8 t reversed | 21 engines (historical) | 23 engines (Rev 1.3) | Change |
|---|---|---|---|
| Dry mass | 233.366 t | 236.696 t | +3.330 t (+3.440 t two extra engines, installed, −0.110 t Option B credit) |
| Powered ascent | 295.5 s | 283.5 s | −12.0 s |
| Gravity loss | 1,276.87 m/s | 1,197.48 m/s | −79.4 m/s |
| Drag loss | 24.05 m/s | 25.01 m/s | +0.95 m/s |
| Nominal margin | +6.823 t | +10.671 t | +3.848 t |
| Full-RSS margin | **−1.144 t** (−14.3 m/s): NO, does not close | **+2.836 t** (+34.9 m/s): YES, closes | **+3.980 t** |

Engine-only sensitivity vs the historical 21-engine ZBO station-heritage battery: dry mass +2.940 t, gravity loss −82.8 m/s, full-RSS margin +4.359 t.

**Zero-margin liftoff propellant (23 engines, ZBO station-heritage battery, fixed dry mass, full-RSS margin = 0):**

| Case | Bracket points (liftoff propellant → full-RSS margin) | Zero-margin liftoff propellant | Below 3,650 t |
|---|---|---|---|
| Installed (+1.720 t/engine) | 3,595.0 t → −0.298 t; 3,601.0 t → +0.198 t | **3,598.609 t** | **51.391 t** |
| Engine-only (+1.525 t/engine) | 3,587.0 t → −0.259 t; 3,593.0 t → +0.003 t | **3,592.933 t** | **57.067 t** |

Method: linear interpolation of the full-RSS margin between two re-optimised 23-engine points that bracket zero (interpolated, not extrapolated). Pure propellant sensitivity: dry mass fixed, tank / ullage dry-mass change excluded. **Zero extra liftoff propellant is needed:** the full 3,650 t load closes with 23 engines.

**Change from the earlier 23-engine sweep without the Option B credit (historical comparison only; earlier sweep `07_orbit_closure_watch_raptor_sweep_results.json`):**

| Case | Dry mass, earlier → final | Full-RSS margin, earlier → final |
|---|---|---|
| Passive | 232.540 t → 232.430 t (−0.110 t) | +6.797 t → +6.854 t (+0.057 t) |
| ZBO station-heritage battery, installed (primary baseline) | 236.806 t → 236.696 t (−0.110 t) | +2.690 t → +2.836 t (+0.147 t) |
| ZBO station-heritage battery, engine-only | 236.416 t → 236.306 t (−0.110 t) | +3.063 t → +3.215 t (+0.152 t) |
| ZBO roll-out solar array | 236.889 t → 236.779 t (−0.110 t) | +2.567 t → +2.787 t (+0.220 t) |

**ZBO roll-out solar array with the vehicle-side mount hardware booked (Item 1):**

| ZBO roll-out solar array line | Dry mass (t) | Full-RSS margin (t) | Basis |
|---|---|---|---|
| Exact 3-D rerun, mount not included | 236.779 | **+2.787** | 3-D rerun results (`07_orbit_closure_rev1.3_23r_results.json`) |
| Mount booked, central +0.250 t | **237.029** | **~+2.537** | DERIVED 1:1 mass-margin approximation, no new 3-D rerun yet |
| Mount booked, low +0.15 t / high +0.35 t | 236.929 / 237.129 | +2.637 / +2.437 | DERIVED 1:1 mass-margin approximation, no new 3-D rerun yet |
| the ~600 kg/wing secondary-source figure sensitivity (+0.538 t), mount booked | 237.567 | ~+2.00 | DERIVED 1:1 mass-margin approximation, no new 3-D rerun yet |
| the ~600 kg/wing secondary-source figure sensitivity (+0.538 t), without mount | 237.317 | +2.249 | DERIVED 1:1 mass-margin approximation, no new 3-D rerun yet |

The 1:1 lines assume 1 t of added dry mass costs 1 t of full-RSS margin. They are approximations, not 3-D rerun results. All lines stay positive: **YES, close** on this approximation.

---

### 2.6 Booster Station: twin-skinned outer hull mass budget (Rev 1.7 draft, not locked)

**Live Rev 1.7 baseline: barrel-only twin skin, +7.04 t [DERIVED], 1,763 m² barrel.** The full-coverage budget below (+8.17 t over the 2,044 m² leak-basis area) is **SUPERSEDED** and kept only as the record of the earlier scope.

Source: the local Booster Station twin-skin hull study, Rev 0.1 (26 Dec 2026) and its results record. Skin area basis 2,044 m² (the Rev 1.6 leak area basis, §2.1). 316H density 8,000 kg/m³, +10 % overlap / seams allowance (study basis). Standoff mass includes clip and base allowances (ASSUMED hardware masses).

| Item | Mass | Label |
|---|---|---|
| White-coated 0.40 mm two-way beaded / dimpled 316H outer skin, +8 % developed area, installed | **7.770 t** (7.77 t) | DERIVED |
| Standalone G10 glass-epoxy M6 standoffs, 250 mm grid, 32,704 points, 40 mm long, with hardware allowances | **0.395 t** (0.40 t) | DERIVED from ASSUMED hardware masses |
| **Twin-skin added mass** | **8.166 t (+8.17 t)** | DERIVED |
| 30-layer reflective foil radiation-shield stack (Rev 1.6 blanket, kept) | 1.32 t, already in the Rev 1.6 dry mass; no change | DERIVED (published Rev 1.6 §2.1) |
| Existing internal stringers | Untouched; no mass change | ASSUMED (design direction, 26 Dec 2026) |
| White coating, lap-seam fasteners and shield perforations | Not separately booked | UNKNOWN |
| **Primary dry mass, ZBO station-heritage battery, Rev 1.6 (§2.5)** | **236.696 t** | DERIVED |
| **Primary dry mass with twin skin** | **244.862 t** (236.696 + 8.166) | DERIVED |
| ZBO roll-out solar array with mount booked, Rev 1.6 | 237.029 t | DERIVED from ASSUMED |
| ZBO roll-out solar array with mount booked, with twin skin | 245.195 t (237.029 + 8.166) | DERIVED |

**Margin screening, full-coverage +8.17 t (SUPERSEDED) (1:1 mass-margin approximation, the method Rev 1.6 uses for booked mount mass; not a 3-D rerun):**

| Margin, primary baseline | Rev 1.6 | With +8.166 t twin skin | Label |
|---|---|---|---|
| Nominal propellant margin | +10.671 t | **+2.505 t (+2.51 t)**: stays positive | DERIVED 1:1 approximation |
| Full-RSS propellant margin | +2.836 t | **−5.330 t (−5.33 t)**: negative on the 1:1 screening | DERIVED 1:1 approximation |
| Full-RSS, ZBO roll-out solar array with mount booked | ~+2.537 t | ~−5.629 t | DERIVED 1:1 approximation |

The 1:1 lines assume 1 t of added dry mass costs 1 t of margin. They are screening values only, for the SUPERSEDED full-coverage scope.

**Barrel-only 3-D rerun result (live baseline, +7.04 t, 243.736 t dry, 23 SL, no RVac):** nominal **+4.098 t**, full-RSS **−3.744 t**, **FAIL** [DERIVED] (canonical, engine-count sweep, §2.6). With RVacs DROPPED (locked 29 Nov 2026; lock lifted 26 Dec 2026), the barrel-only twin-skin baseline with no RVac FAILS full-RSS (`23 SL, no RVac`: `−3.744 t` full-RSS).

**No-RVac engine-count sweep, 23–27 SL, barrel-only twin skin +7.04 t (local engine-count sweep, 26 Dec 2026; trajectory figures [DERIVED]):**

| SL engines (no RVac) | Dry mass (t) | Liftoff T/W (1 SL out) | Nominal margin (t) | Full-RSS stack (t) | Full-RSS margin (t) | Verdict |
|---|---|---|---|---|---|---|
| 23 | 243.736 | 1.477 (1.413) | +4.098 | 7.842 | −3.744 | FAIL |
| 24 | 245.401 | 1.540 (1.476) | +5.018 | 7.868 | −2.851 | FAIL |
| 25 | 247.066 | 1.604 (1.540) | +5.455 | 7.815 | −2.360 | FAIL |
| **26** | **248.731** | **1.667 (1.603)** | **+5.500** | **7.760** | **−2.260** | **FAIL (best no-RVac)** |
| 27 | 250.396 | 1.731 (1.667) | +5.356 | 7.797 | −2.440 | FAIL |

No sea-level engine count from 23 to 27 without an RVac closes full-RSS at 400 km. The best no-RVac count is 26 SL at `−2.260 t` full-RSS (FAIL); at 26 SL about 2.62 t of dry mass would still have to be removed to reach zero full-RSS margin [DERIVED].

**Reconciliation of `−3.822 t` and `−3.744 t` (23 SL, no RVac, +7.04 t barrel-only, 243.736 t dry).** Both figures are for the same dry mass, propellant (3,650 t), reserves (31.2 t [ASSUMED]) and orbit. The `−3.822 t` is the RVac staging check baseline (`rvac_stage1_raw.json`, case `base_23SL_b704`): nominal +4.066 t, RSS stack 7.888 t. For a no-RVac case that run starts each dispersion from a single warm reference solution (the barrel-only twin-skin solution `skin_0.40_beaded_250grid_1763` in `batch2_warm_raw.json`). The `−3.744 t` is the engine-count sweep (`b704_sweep_raw.json`, case `b704_twin_23r_net_plate_credit`): nominal +4.098 t, RSS stack 7.842 t. That run used multi-start Nelder-Mead plus the solutions from neighbouring engine counts as extra starts, and reports the best solution found. The 0.078 t difference is optimiser convergence from different start sets, not a different mass or thermal basis. Both are FAIL. The sweep value `−3.744 t` is the better-optimised of the two and is the canonical value used in the headline and body; `−3.822 t` is kept only as the historical single-start record here, in the §2.7.1 table and in §2.7.8. [DERIVED] Closeout confirmation (§2.7.8): the difference is seed count only (single start against multi-start plus neighbour-seeded starts; replaying the sweep solutions in the RVac model gives identical mass in orbit on all five branches, difference 0.000 t), so **−3.744 t is the canonical 23 SL, no-RVac value** (FAIL) [DERIVED].

**Twin-skin cost bottom line (barrel-only, live baseline):**

| Item | Value | Label |
|---|---|---|
| Gain | Outer skin holds the existing 30-layer blanket inside a vented vacuum cavity on the 1,763 m² barrel, with the internal stringers untouched. Full-RSS margin gain: none; the locked no-RVac configuration FAILS (−3.744 t full-RSS at 23 SL) | DERIVED |
| Cost, mass | **+7.04 t** dry (barrel-only) | DERIVED |
| Cost, heat leak | **+0.70–0.73 kW** nominal against the Rev 1.6 3.044 kW (3.743–3.775 kW barrel-only, §3.11) | DERIVED |
| Cost, coolers | **~5 extra coolers** (Rev 1.6 18 + 2 spare scales to about 23 + 2; scaling flag only, not re-sized) | DERIVED |
| Currency cost | **UNKNOWN** | UNKNOWN |
| Net | +7.04 t dry and +0.70–0.73 kW leak for no full-RSS closure on the locked no-RVac configuration: **FAIL** | DERIVED |


---

### 2.7 Booster Station: single centre Raptor 3 Vacuum staging check (Rev 1.7 draft, locked engine baseline 26 SL + 1 fixed centre RVac; local, unpublished)

**LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off.** On 26 Dec 2026 (5:51–5:52 PM AEDT), Craig Hoenderop lifted the 29 Nov 2026 RVac drop lock and adopted **26 SL + 1 fixed centre RVac** (**+30.664 t** full-RSS, 4-fold symmetric, zero bell overlap) as the locked Booster Station Rev 1.7 engine baseline. The 29 Nov 2026 decision that dropped RVacs stays on the record as history. Nothing in this draft is published.

Local verified dispersion QA, Stage 2 and Stage 3b, 26 Dec 2026; open-items closeout (locked V3 275 tf rerun, solver reconciliations, staged shutdown, control and feed checks) added at §2.7.7–§2.7.11, 26 Dec 2026. All trajectory figures **[DERIVED]**. Target orbit 400 km circular LEO. Engine baseline locked: 26 SL + 1 fixed centre RVac (Craig Hoenderop, 26 Dec 2026, 5:51–5:52 PM AEDT). With RVacs DROPPED (locked 29 Nov 2026; lock lifted 26 Dec 2026), the barrel-only twin-skin baseline with no RVac FAILS full-RSS (`23 SL, no RVac`: `−3.744 t` full-RSS).

**RVac thrust basis: the Stage 2 / 3b base case used 280 tf [ASSUMED]; the locked V3 baseline is 275 tf vac [PUBLISHED]. Closeout rerun at 275 tf (§2.7.7): 24 / 25 / 26 SL + 1 centre RVac all PASS full-RSS at +28.649 / +30.450 / +30.664 t [DERIVED]; 23 SL + 1 was not rerun at 275 tf.**

**Basis**

| Item | Value | Label |
|---|---|---|
| Base dry mass, 23 SL, no RVac | **243.736 t** = 236.696 t Rev 1.6 + 7.04 t barrel-only twin skin | DERIVED |
| Propellant | 3,650 t | PUBLISHED basis in the ascent model |
| Reserve stack (flight reserve 6.6 + residual 14.6 + bench 10.0) | **31.2 t** | ASSUMED |
| RVac vacuum Isp / thrust | 380 s / 280 tf (Stage 2 / 3b base case); locked V3 baseline 275 tf vac | ASSUMED (380 s, 280 tf); PUBLISHED (275 tf) |
| RVac added mass, net | 2.15 t (mid of 2.0–2.3 t) | ASSUMED |
| Sea-level Raptor 3 added into a blanked outer slot, net of plate | 1.665 t | DERIVED |
| Credit for 3 plates freed when the centre-3 sea-level engines move to outer blanks | 0.165 t | DERIVED |
| Margin | mass in orbit after circularisation − (dry + 31.2 t); full-RSS = nominal − RSS of adverse deltas (headwind, Cd ×1.2, Isp ×0.99, thrust ×0.98) | DERIVED |

The centre RVac takes the dead-centre slot, so the 3 centre sea-level engines leave that slot. In the passing cases they are **relocated** to blanked outer slots. The **drop-3** case deletes them instead.

#### 2.7.1 Dispersion QA table (+7.04 t barrel-only twin skin, 3,650 t propellant, 31.2 t reserves [ASSUMED], 400 km circular LEO)

| Case | Dry mass (t) | Liftoff T/W (1 SL out) | Nominal margin (t) | RSS stack (t) | Full-RSS margin (t) | Verdict | Layout |
|---|---|---|---|---|---|---|---|
| 23 SL, no RVac (baseline) | 243.736 | 1.477 (1.413) | +4.066 | 7.888 | **−3.822** | **FAIL** | Rev 1.6 23 SL |
| 20 SL + 1 (drop-3) | 240.891 | 1.285 (1.221) | −46.950 | 32.799 | **−79.749** | **FAIL** (gravity loss 1,545.9 m/s) | 10 inner + 10 outer |
| 23 SL + 1 | 245.721 (+1.985) | 1.476 (1.412) | +32.376 | 12.862 | **+19.514** | **PASS** | Asymmetric, 0.266 m thrust offset |
| 24 SL + 1 | 247.386 (+3.650) | 1.539 (1.475) | +34.733 | 8.862 | **+25.871** | **PASS** | 180° symmetric, 0 offset |
| 25 SL + 1 | 249.051 (+5.315) | 1.603 (1.539) | +36.136 | 8.152 | **+27.984** | **PASS** | 0 offset, not mirror-symmetric |
| **26 SL + 1 (preferred on 4-fold symmetry)** | 250.716 (+6.980) | 1.666 (1.602) | +36.729 | 7.492 | **+29.237** | **PASS** | **4-fold 90° / 180° symmetric: 10 inner + 16 outer, 0 offset** |

Added dry mass is against the 243.736 t baseline. All figures DERIVED; RVac Isp, thrust and mass and the reserves ASSUMED. With RVacs DROPPED (locked 29 Nov 2026; lock lifted 26 Dec 2026), the barrel-only twin-skin baseline with no RVac FAILS full-RSS (`23 SL, no RVac`: `−3.744 t` full-RSS). 25 and 26 SL + 1 tie on margin within the optimiser scatter of at least ±2.8 t (25 SL + 1 reaches +30.151 t with 40 km forced ignition); 26 SL + 1 is preferred on 4-fold symmetry. RVac thrust basis: the Stage 2 / 3b base case used 280 tf [ASSUMED]; the locked V3 baseline is 275 tf vac [PUBLISHED]. Closeout rerun at 275 tf (§2.7.7): 24 / 25 / 26 SL + 1 centre RVac all PASS full-RSS at +28.649 / +30.450 / +30.664 t [DERIVED]; 23 SL + 1 was not rerun at 275 tf.

**Dispersion QA notes**

- **23 SL + 1:** the earlier Stage 1 full-RSS of −19.918 t was an optimiser miss. All four dispersion branches had stayed on the sea-level-to-burnout solution (about 146 km). The Stage 2 cross-seeded re-run put every branch on the staged solution (sea-level shutoff 105–118 km): **+32.376 t nominal, +19.514 t full-RSS, PASS**.
- **24 SL + 1:** all branches converged. **+34.733 t / +25.871 t, PASS**.
- **25 SL + 1:** the Stage 1 result (+18.709 / +8.501 t) was a suboptimal branch (sea-level shutoff 130.5 km). Stage 2 converged (sea-level shutoff 102.7 km): **+36.136 t / +27.984 t, PASS**.
- **26 SL + 1:** Stage 1 missed staging. Stage 3b converged every branch (sea-level shutoff 90.6–107.9 km): **+36.729 t / +29.237 t, PASS**. 25 and 26 SL + 1 tie on margin within the optimiser scatter of at least ±2.8 t (25 SL + 1 reaches +30.151 t with 40 km forced ignition); 26 SL + 1 is preferred on 4-fold symmetry.
- **20 SL + 1 (drop-3):** the headwind and Isp −1 % branches fail to reach the transfer orbit. **−46.950 t / −79.749 t, FAIL**. With a larger 5.16 t installed-mass credit [DERIVED: 3 × 1.720 t] the full-RSS is −72.941 t, still FAIL. **Call: relocate the 3 centre sea-level engines, do not drop them.**

#### 2.7.2 Flight profiles (nominal, DERIVED)

RVac thrust basis: the Stage 2 / 3b base case used 280 tf [ASSUMED]; the locked V3 baseline is 275 tf vac [PUBLISHED]. Closeout rerun at 275 tf (§2.7.7): 24 / 25 / 26 SL + 1 centre RVac all PASS full-RSS at +28.649 / +30.450 / +30.664 t [DERIVED]; 23 SL + 1 was not rerun at 275 tf.

| Case | RVac ignition alt / time / ambient | SL shutoff alt / time / mass | Overlap | RVac solo burn | RVac total ascent burn | Burnout time | Min T/W at SL shutoff | Peak axial |
|---|---|---|---|---|---|---|---|---|
| 23 SL + 1 | 61.66 km / 173.0 s / 17.49 Pa | 106.07 km / 235.0 s / 512.0 t | 62.0 s | 265.5 s | 327.5 s | 500.5 s | 0.547 g | 4.0 g (140–234 s) |
| 24 SL + 1 | 83.37 km / 193.5 s / 0.593 Pa | 103.38 km / 221.5 s / 566.9 t | 28.0 s | 332.5 s | 360.5 s | 554.0 s | 0.494 g | 4.0 g (132–220 s) |
| 25 SL + 1 | 88.27 km / 197.0 s / 0.259 Pa | 102.66 km / 216.5 s / 585.1 t | 19.5 s | 356.0 s | 375.5 s | 572.5 s | 0.479 g | 4.0 g (126–216 s) |
| **26 SL + 1** | 88.02 km / 192.0 s / 0.269 Pa | 102.79 km / 210.5 s / 608.3 t | 18.5 s | 384.5 s | 403.0 s | 595.0 s | 0.460 g | 4.0 g (120–210 s) |

| Case | Gravity loss (m/s) | Drag loss (m/s) | Ideal + circularisation + plane Δv (m/s) |
|---|---|---|---|
| 23 SL, no RVac | 1,197.2 | 24.8 | 8,908.4 |
| 23 SL + 1 | 1,105.8 | 32.5 | 8,732.8 |
| 24 SL + 1 | 1,085.0 | 31.7 | 8,715.1 |
| 25 SL + 1 | 1,067.6 | 32.6 | 8,689.7 |
| 26 SL + 1 | 1,065.2 | 32.5 | 8,677.6 |
| 20 SL + 1 drop-3 | 1,545.9 | 16.4 | 9,674.9 |

Nozzle separation at RVac ignition: exit pressure over ambient, with RVac exit pressure 0.08–0.12 bar [ASSUMED bracket]. 23 SL + 1: 457–686; 24 SL + 1: 13,492–20,237; 25 SL + 1: 30,885–46,327; 26 SL + 1: 29,690–44,536. All far above 1, so the nozzle is underexpanded and separation is not indicated.

#### 2.7.3 Early-light overlap handoff

- **Zero thrust gap confirmed.** In every staged case the RVac lights before sea-level shutoff. No trace point has zero throttle. The phases run sea-level only → sea-level + RVac → RVac only.
- **Fault-find: the acceleration is not a smooth ramp.** During the overlap the vehicle is already on the 4.0 g cap, and the sea-level engines throttle down to about **0.32–0.35** to hold 4.0 g (minimum throttle in any phase: 0.322 on 23 SL + 1, 0.338–0.345 on 24 / 25 / 26 SL + 1). **At sea-level shutoff the acceleration steps down from 4.0 g to 0.46–0.55 g**, because one RVac cannot hold 4 g. Thrust is continuous, but the acceleration curve is not. The single RVac then climbs slowly, with solo burns of 266–385 s.
- Forced early ignition on **25 SL + 1** (Stage 3b, sea-level shutoff optimised):

| RVac ignition | Ignition time | SL shutoff alt / time | Overlap | Nominal (t) | Full-RSS (t) | Verdict |
|---|---|---|---|---|---|---|
| Free optimum (88.3 km) | 197.0 s | 102.66 km / 216.5 s | 19.5 s | +36.136 | +27.984 | PASS |
| 35 km | 120.5 s | 98.34 km / 216.0 s | 95.5 s | +39.166 | **+29.481** | PASS |
| 40 km | 129.0 s | 102.38 km / 215.0 s | 86.0 s | +37.030 | **+30.151** | PASS |
| 45 km | 139.0 s | 100.18 km / 217.0 s | 78.0 s | +37.889 | **+29.733** | PASS |

At the forced 35 km ignition the ambient pressure is 563 Pa and exit pressure over ambient is **14–21**, still above 1, so **no nozzle separation** is indicated. Early ignition changes full-RSS by +1.5 to +2.2 t against the free optimum and gives a long overlap of 78–96 s. The differences are within optimiser scatter, so no ignition altitude between 35 and 88 km is clearly better (DERIVED).

#### 2.7.4 Sensitivities, aft-puck geometry and multi-RVac comparison

**Sensitivities on 25 SL + 1 (Stage 3b, DERIVED)**

| Case | Nominal (t) | Full-RSS (t) | Verdict |
|---|---|---|---|
| 25 SL + 1 baseline (Isp 380 s, 280 tf) [ASSUMED] | +36.136 | +27.984 | PASS |
| RVac Isp 375 s | +33.714 | **+27.377** | PASS |
| RVac thrust 275 tf (locked V3 baseline) | +36.656 | **+29.611** | PASS |
| RVac mass +0.5 t | +35.674 | **+29.501** | PASS |
| RVac mass −0.5 t | +36.713 | **+30.073** | PASS |

Optimiser scatter on the dispersion branches is at least ±2.8 t, so differences under about 2.8 t are ties. RVac thrust basis: the Stage 2 / 3b base case used 280 tf [ASSUMED]; the locked V3 baseline is 275 tf vac [PUBLISHED]. Closeout rerun at 275 tf (§2.7.7): 24 / 25 / 26 SL + 1 centre RVac all PASS full-RSS at +28.649 / +30.450 / +30.664 t [DERIVED]; 23 SL + 1 was not rerun at 275 tf. Lower Isp (375 s) costs about 2.4 t nominal.

**Aft-puck geometry**

- Photo-scaled V3 outer ring (radius about 4.4 m [ASSUMED (photo-scaled)], 18° pitch, adjacent pitch 1.377 m [DERIVED]): clearance **+0.077 m** (range +0.045 m to +0.108 m). All 20 outer sea-level engines fit side by side, as on the real Super Heavy.
- The dead-centre 2.3 m RVac [ASSUMED] clears the 10-engine inner ring by **0.70 m**. A centre sea-level engine kept beside a centre RVac would overlap by 0.70 m, so the centre-3 sea-level engines must leave the centre slot.
- An earlier pass used schematic ring radii (outer 3.65 m, ASSUMED), which are too tight; even the baseline's closest pairs overlap by 0.091 m on those radii. The photo-scaled pass supersedes it.

| Total SL | Layout | Thrust offset | Symmetry |
|---|---|---|---|
| 20 (drop-3) | 10 inner + 10 outer alternating | 0.0 m | 180°; fails on trajectory |
| 23 | 10 inner + 13 outer | 0.266 m | none; needs gimbal trim |
| 24 | 10 inner + 14 outer | 0.0 m | 180°, not 90° |
| 25 | 10 inner + 15 outer | 0.0 m | none; balanced, not mirror-symmetric |
| **26** | **10 inner + 16 outer** | **0.0 m** | **180° and 90°; 4-fold symmetric; preferred on symmetry (margin tie with 25 SL + 1)** |

**3-RVac and 6-RVac comparison (Stage 2, DERIVED)**

| Case | Dry mass (t) | Liftoff T/W | Nominal (t) | Full-RSS (t) | Verdict |
|---|---|---|---|---|---|
| 23 SL + 3 RVac | 250.186 | 1.474 | +29.185 (Stage 2, unconverged nominal) | **+29.185** (Stage 2, RSS stack 0) | **Reconciled in §2.7.8:** re-seeded nominal +44.378 t, full-RSS +28.349 t, PASS on trajectory; FAIL on outer-ring geometry (0.423 m bell overlap) |
| 23 SL + 6 RVac | 256.636 | 1.472 | +40.329 | **+29.667** | PASS on trajectory; does not package on the outer ring |
| 20 SL + 3 RVac | 245.191 | 1.284 | +15.730 | −87.380 | FAIL |
| 20 SL + 6 RVac | 251.641 | 1.282 | −7.096 | −112.538 | FAIL |

**23 SL + 3 RVac: Stage 2 nominal unconverged; reconciled by the closeout re-seed (§2.7.8).** Its nominal and full-RSS are identical at +29.185 t because all four adverse branches returned a higher mass in orbit than the nominal branch (`rvac_stage2_raw.json`: nominal 310.571 t; headwind 321.361 t, Cd ×1.2 321.509 t, Isp −1 % 315.001 t, thrust −2 % 315.585 t). That gives an RSS stack of 0 and shows the nominal branch is unconverged, so the earlier PASS is withdrawn and the case is excluded from the margin comparison.

6 RVac with 23 SL reaches about the same full-RSS as 26 SL + 1 (+29.667 t against +29.237 t), but an outer RVac next to an outer sea-level engine overlaps by **0.423 m**, so they do not fit the outer ring, and they add **+6.45–12.90 t** dry over the baseline. **Of the RVac options compared, only the single centre RVac fits the aft bay, and it adds the least dry mass (+1.985 t to +6.980 t against +6.45–12.90 t for 3 or 6 RVacs).** RVac thrust basis: the Stage 2 / 3b base case used 280 tf [ASSUMED]; the locked V3 baseline is 275 tf vac [PUBLISHED]. Closeout rerun at 275 tf (§2.7.7): 24 / 25 / 26 SL + 1 centre RVac all PASS full-RSS at +28.649 / +30.450 / +30.664 t [DERIVED]; 23 SL + 1 was not rerun at 275 tf.

#### 2.7.5 Mass and cost bottom line

- Currency cost: **UNKNOWN**. No cost for an RVac or for engine relocation is booked. Mass is the stand-in.
- RVac thrust basis: the Stage 2 / 3b base case used 280 tf [ASSUMED]; the locked V3 baseline is 275 tf vac [PUBLISHED]. Closeout rerun at 275 tf (§2.7.7): 24 / 25 / 26 SL + 1 centre RVac all PASS full-RSS at +28.649 / +30.450 / +30.664 t [DERIVED]; 23 SL + 1 was not rerun at 275 tf.
- Added dry mass over the 243.736 t baseline buys full-RSS margin over the canonical baseline (−3.744 t): 23 SL + 1 +1.985 t buys +23.258 t (19.514 + 3.744); 24 SL + 1 +3.650 t buys +29.615 t (25.871 + 3.744); 25 SL + 1 +5.315 t buys +31.728 t (27.984 + 3.744); **26 SL + 1 +6.980 t buys +32.981 t** (29.237 + 3.744) (DERIVED; Stage 2 / 3b margins at 280 tf [ASSUMED]).
- Drop-3 saves 4.830 t dry against relocated 23 SL + 1 but loses closure (−79.749 t).
- Closeout at the locked V3 275 tf vac [PUBLISHED]: full-RSS +28.649 / +30.450 / +30.664 t for 24 / 25 / 26 SL + 1; +31.362 t for 26 SL + 1 with T2 staged shutdown [DERIVED]. Possible debit: RVac-solo hot-gas RCS trim propellant 0.58–2.30 t for a 0.05–0.10 m CoG offset, and 1.5–14.1 t for a constant 0.5–1.0° thrust misalignment (up to 14.1 t / 82 kN at the 35 m arm; +30.664 − 14.1 ≈ +16.6 t, still closes); UNKNOWN until alignment is known (§2.7.10).

#### 2.7.6 Open items from the staging check

Status after the open-items closeout (§2.7.7–§2.7.11):

- **Closed:** full rerun of 24 / 25 / 26 SL + 1 at the locked V3 baseline 275 tf vac (all PASS, §2.7.7); rerun of 23 SL + 3 RVac (reconciled, §2.7.8); propellant settling across the sea-level shutoff step (PASS, §2.7.9); inner-ring gimbal authority during ascent (PASS, §2.7.10).
- **Still open:** deep sea-level throttle floor under T2 staged shutdown (§2.7.9: Margin PASS at +31.362 t full-RSS, but 0.50 throttle floor FAIL by 0.001–0.004 — 0.499 nominal, 0.496 worst case; cases F and T3 meet the 0.50 floor); RVac Isp (380 s) and added mass remain ASSUMED; Raptor 3 minimum throttle UNKNOWN (0.50 floor ASSUMED); 23 SL + 1 not rerun at 275 tf; the 0.266 m thrust offset on 23 SL + 1; RCS trim propellant during the ~385 s fixed-RVac solo burn (0.58–2.30 t CoG offset; 1.5–14.1 t constant 0.5–1.0° thrust misalignment, up to 14.1 t / 82 kN at the 35 m arm; alignment tolerance and RCS sizing UNKNOWN); transient slosh and feed-line water-hammer at each shutdown step UNKNOWN; internal V3 thrust-plate / aft-dome recess geometry and base heating, acoustics and purge or shielding of the unlit RVac bell UNKNOWN (§2.7.11).

#### 2.7.7 Locked V3 275 tf vacuum thrust rerun (closeout, DERIVED)

**"BASELINE LOCKED 26 DEC 2026: 26 SL + 1 FIXED CENTRE RVac (+30.664 t full-RSS); 29 Nov 2026 RVac drop kept as history; LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off"**

Local open-items closeout, 26 Dec 2026. RVac vacuum thrust 275 tf [PUBLISHED, locked V3 baseline]; RVac Isp 380 s [ASSUMED]. All trajectory figures [DERIVED]. Dry masses unchanged from the 280 tf runs [DERIVED].

| Case | Dry (t) | Liftoff T/W | Nominal (t) | RSS stack (t) | Full-RSS (t) | SL shutoff alt / time / mass | Min accel after SL shutoff | Verdict |
|---|---|---|---|---|---|---|---|---|
| 24 SL + 1 centre RVac | 247.386 | 1.539 | +36.034 | 7.384 | **+28.649** | 101.97 km / 222.0 s / 572.4 t | 0.480 g | **PASS** |
| 25 SL + 1 centre RVac | 249.051 | 1.603 | +36.865 | 6.415 | **+30.450** | 101.05 km / 217.5 s / 576.7 t | 0.477 g | **PASS** |
| **26 SL + 1 centre RVac (4-fold symmetric)** | 250.716 | 1.666 | +37.431 | 6.767 | **+30.664** | 101.09 km / 214.0 s / 584.8 t | 0.470 g | **PASS** |

- All 15 dispersion branches reached the transfer orbit and stayed on the staged branch (sea-level shutoff 90.8–102.5 km) [DERIVED].
- Against the 280 tf results (+25.871 / +27.984 / +29.237 t full-RSS), the 275 tf results are +2.8 / +2.5 / +1.4 t higher. That is at or near the optimiser scatter of at least ±2.8 t, so it reads as "no worse", not as a gain from lower thrust [DERIVED].
- 25 SL + 1 at 275 tf: +30.450 t full-RSS here against +29.611 t in the §2.7.4 sensitivity; same verdict, scatter-level difference [DERIVED].
- RVac ignition (nominal): 24 SL + 1 at 54.7 km (overlap 64.5 s); 25 SL + 1 at 73.8 km (37.5 s); 26 SL + 1 at 83.4 km (24.5 s). Peak axial acceleration 4.0 g on all three [DERIVED].
- 23 SL + 1 centre RVac was not rerun at 275 tf.

#### 2.7.8 Reconciled solver catches (closeout, DERIVED)

**23 SL, no RVac: −3.822 t against −3.744 t**

| Source | Method | Solve time per branch | Nominal mass in orbit (t) | Full-RSS (t) |
|---|---|---|---|---|
| RVac staging check baseline (Stage 1) | single start, from the warm reference solution | 4.9–9.0 s | 279.002 | −3.822 |
| No-RVac engine-count sweep (§2.6) | multi-start Nelder-Mead plus neighbouring-count solutions as extra starts | 217–261 s | 279.034 | **−3.744** |

- Cause: seed count only. The single-start run stopped slightly short on every branch (mass in orbit lower by 0.033 t nominal, 0.084 t headwind, 0.026 t Cd ×1.2, 0.070 t Isp −1 %, 0.002 t thrust −2 %). This is optimiser scatter from fewer starts, not a physics difference [DERIVED].
- Physics check: the sweep solutions replayed in the RVac model with zero RVacs give identical mass in orbit on all five branches (difference 0.000 t) [DERIVED].
- **Canonical: −3.744 t. Still FAIL for 23 SL with no RVac.** Headline and body figures use −3.744 t; −3.822 t is kept only as the historical single-start record. Both values are FAIL.

**23 SL + 3 RVac: RSS stack 0**

- Stage 2: nominal mass in orbit 310.571 t; adverse branches 321.361 / 321.509 / 315.001 / 315.585 t, all above nominal, so every adverse delta was clipped to 0 and the RSS stack was 0.
- Check: the Cd ×1.2 solution flown under nominal conditions gives 322.030 t, and the thrust −2 % solution gives 315.702 t, both above the Stage 2 nominal, so the nominal branch had missed a better solution [DERIVED].
- Nominal re-seeded from the 4 adverse-branch solutions: **nominal mass in orbit 325.764 t, nominal margin +44.378 t**, now above all four adverse branches. Adverse deltas: headwind −4.403 t, Cd ×1.2 −4.255 t, Isp −1 % −10.762 t, thrust −2 % −10.179 t. **RSS stack 16.029 t. Full-RSS +28.349 t. PASS on trajectory** [DERIVED]. The re-seed used the Stage 2 RVac thrust of 280 tf [ASSUMED].
- Geometry caveat unchanged: 3 outer RVacs do not package beside the outer sea-level engines on the outer ring (bell overlap 0.423 m). **FAIL on outer-ring geometry**; a trajectory PASS does not make it a layout.

#### 2.7.9 Throttle-triggered symmetric staged sea-level shutdown, deep throttle and propellant settling (closeout, DERIVED)

**Minimum sea-level throttle with all sea-level engines lit (4.0 g plateau, before shutoff)**

| Case | Basis | Min SL throttle | Against 0.50 floor [ASSUMED] |
|---|---|---|---|
| 26 SL + 1 | 280 tf (Stage 3b) | 0.338 | below |
| 26 SL + 1 | 275 tf | **0.326** (dispersions 0.326–0.335) | below |
| 24 SL + 1 | 280 tf (Stage 2) | 0.345 | below |
| 24 SL + 1 | 275 tf | **0.344** (dispersions 0.338–0.351) | below |

The model applies one common throttle to all lit engines. The Raptor 3 minimum throttle is not published in the sources held: UNKNOWN. The 0.50 floor is an ASSUMED target.

**Staged schedules on 26 SL + 1 at 275 tf (nominal plus 4 dispersions, re-optimised)**

Layout: 10 inner + 16 outer, outer ring in four 90° groups of 4. Steps: 26 → 18 SL (shut 8 outer, two opposite pairs of groups, 4-fold) → 10 SL (shut the remaining 8 outer) → inner steps 10 → 8 → 4 SL (opposite pairs, 180° symmetric; the inner ring of 10 cannot be split 4-fold) → RVac solo.

| Schedule | How SL engines shut down | Min SL throttle | Accel steps | Nominal (t) | Full-RSS (t) | Verdict |
|---|---|---|---|---|---|---|
| Simultaneous (reference) | all 26 at once | 0.326 | 4.00 → 0.47 g | +37.431 | +30.664 | PASS margin; deep throttle |
| Late H | 4.0 / 2.5 / 1.2 / 0.5 km before shutoff: 18 → 10 → 6 → 4 → 0 | 0.355 (dispersions 0.343–0.355) | 4.00 → 3.07 → 2.22 → 0.46 g | +37.254 | +30.526 | PASS margin; deep throttle not fixed |
| Late G | as Late H, with accel caps 2.0 g at 8 SL and 1.1 g at 4 SL | 0.354 (dispersions 0.339–0.354) | 4.00 → 2.00 → 1.10 → 0.45 g | +37.131 | +30.465 | PASS margin; deep throttle not fixed |
| F: throttle-floor, hold 4 g | shut the next symmetric group whenever throttle reaches 0.50 (26 → 18 at ~72 km, 18 → 10 at ~95 km) | 0.500 (all branches ≥ 0.500) | 4.00 → 0.47 g | +38.198 | +31.027 | PASS; deep throttle fixed; single cliff remains |
| **T2: throttle-floor + step-down** | as F, then 8 SL at 2.10 g from 2.0 km before shutoff, 4 SL at 1.16 g from 1.0 km before | **0.499** nominal (dispersions 0.496–0.501) | **4.00 → 2.10 → 1.16 → 0.48 g** | +37.644 | **+31.362** | **Margin PASS (+31.362 t full-RSS); 0.50 throttle floor FAIL by 0.001–0.004 (0.499 nominal, 0.496 worst case; cases F and T3 meet the 0.50 floor); cliff fixed** |
| T3: throttle-floor + full-throttle tail | as F, then 8 → 6 → 4 SL at full throttle | 0.503 (all branches ≥ 0.500) | 4.00 → 3.91 → 3.09 → 2.23 → 0.46 g | +39.508 | +31.003 | PASS; last step still 2.23 → 0.46 g |

- **T2 sequence (nominal):** 26 → 18 SL at 180.5 s / 75.0 km; 18 → 10 SL at 207.5 s / 95.1 km; 10 → 8 SL at 214.5 s / 99.7 km (2.10 g); 8 → 4 SL at 216.0 s / 100.7 km (1.16 g); RVac solo from 217.5 s / 101.6 km / 577.2 t (0.476 g). Solo burn 341.5 s [DERIVED].
- **Finding:** late-only staging (last ~4 km) leaves the long 4 g plateau untouched, where throttle is already 0.33–0.35. To keep the sea-level engines at or above 0.50, the first symmetric cut must come when throttle reaches 0.50, about 75–76 km and 180 s (26 SL + 1, 275 tf) [DERIVED].
- **Margin impact:** every staged schedule is within −0.2 to +0.7 t full-RSS of simultaneous shutoff (+30.664 t), inside the optimiser scatter of at least ±2.8 t: **zero margin penalty from staged shutdown** [DERIVED].
- T2 throttle is 0.499 nominal and 0.496–0.501 across dispersions; it sits below 0.50 on two branches because of the 0.5 s step and the common-throttle model. **Margin PASS (+31.362 t full-RSS); 0.50 throttle floor FAIL by 0.001–0.004 (0.499 nominal, 0.496 worst case; cases F and T3 meet the 0.50 floor).**

**Propellant settling**

- Lowest axial acceleration anywhere after 60 s: simultaneous 0.470 g; T2 0.476 g nominal (0.458 g worst dispersion); F 0.457 g worst dispersion. All ≥ 0.45 g (about 4.4 m/s²), about 45–48× the ~0.01 g settling threshold [ASSUMED threshold]. **Bulk propellant never goes to zero-g: PASS** [DERIVED].
- The shutdown steps are axial thrust changes. They drive transient slosh and feed-line water-hammer, not loss of settling. Simultaneous shutoff is one 3.53 g step (4.00 → 0.47 g); T2 splits it into 1.90 g, 0.94 g and 0.68 g steps, so stepped shutdown is the better choice for slosh and water-hammer [DERIVED]. Slosh amplitude and water-hammer pressure: UNKNOWN (needs a fluids transient analysis).

#### 2.7.10 Inner-ring gimbal authority and RVac-solo attitude control (closeout)

Basis: inner 13 (3 centre + 10 inner) gimbal, outer 20 fixed [REPORTED]. With the centre 3 replaced by one fixed RVac, **10 inner sea-level engines gimbal**. Gimbal ±15° [REPORTED; treated as ASSUMED]. Inner-ring radius 2.5 m ± 0.1 m [ASSUMED (photo-scaled)]; bracket 2.1–2.4 m [ASSUMED]. Sea-level vacuum thrust 267.3 tf [DERIVED from 250 tf × 347.5/325]. The same 10 inner engines fly on 24 SL + 1 and 26 SL + 1, so the authority is the same.

| Item | Value | Label |
|---|---|---|
| One outer SL engine out, offset moment (1 × 275 tf × 4.4 m) | 1.187 × 10⁷ N·m | DERIVED |
| Same with SL vacuum thrust (267.3 tf × 4.4 m) | 1.153 × 10⁷ N·m | DERIVED |
| Pitch/yaw torque, 10 inner at 15°, CoG arm 15 / 25 / 35 m | 1.018 × 10⁸ / 1.696 × 10⁸ / 2.375 × 10⁸ N·m | DERIVED; arm ASSUMED bracket (CoG height UNKNOWN) |
| Pitch/yaw safety factor against one outer engine out | **8.6 / 14.3 / 20.0** | DERIVED |
| Roll torque, 10 inner at 15°, radius 2.1 / 2.4 / 2.5 m | 1.425 × 10⁷ / 1.628 × 10⁷ / 1.696 × 10⁷ N·m | DERIVED |
| Roll torque at 0.50 throttle | 7.12 × 10⁶ / 8.14 × 10⁶ / 8.48 × 10⁶ N·m | DERIVED |

- **Inner-ring pitch/yaw authority during ascent: PASS** (SF ≥ 8.6 even at the short 15 m arm). The safety factor does not depend on throttle if the failed engine is at the same throttle.
- Roll: an axial engine-out gives no roll moment. Roll demand is UNKNOWN, so roll is reported as available torque only. At 0.50 throttle roll authority halves.

**RVac-solo burn (fixed dead-centre RVac: zero pitch/yaw/roll thrust-vector control)**

Solo burn about 341–385 s at 0.46–0.84 g. Disturbance inputs ASSUMED.

| Disturbance | Torque (N·m) |
|---|---|
| CoG offset 0.05 m | 1.35 × 10⁵ |
| CoG offset 0.10 m | 2.70 × 10⁵ |
| Thrust misalignment 0.5°, arm 15 / 25 / 35 m | 3.53 × 10⁵ / 5.88 × 10⁵ / 8.24 × 10⁵ |
| Thrust misalignment 1.0°, arm 15 / 25 / 35 m | 7.06 × 10⁵ / 1.18 × 10⁶ / 1.65 × 10⁶ |

| Option | Authority | Trim propellant for a 385 s constant bias (Isp ASSUMED: cold gas 70 s, hot gas 230 s; RCS arm 20–40 m ASSUMED) |
|---|---|---|
| (a) RCS (hot gas / ullage), already required for orbital attitude and docking | sized by thruster force: 3.4–58.8 kN for the CoG-offset and 25 m arm cases; up to 82 kN at 1.0° and the 35 m arm | CoG offset 0.05–0.10 m: hot gas **0.58–2.30 t**, cold gas 1.9–7.6 t. Misalignment 0.5–1.0° at 25 m arm: hot gas **2.5–10.0 t**, cold gas 8.2–33.0 t. Misalignment 0.5–1.0° across the 15–35 m arm bracket: hot gas **1.5–14.1 t** (14.1 t at 1.0° and the 35 m arm) |
| (b) ±2–3° gimbal on the centre RVac | 1.41 × 10⁶–4.94 × 10⁶ N·m, above the largest disturbance (1.65 × 10⁶ N·m) except 2° at 15 m arm against 1.0° at 35 m | near-zero trim propellant, but adds gimbal hardware to a fixed engine |

- The Ship RVac is fixed [REPORTED]. **Baseline per SpaceX Design Rules (delete / simplify): keep the centre RVac fixed and trim with RCS (a).**
- **Open caveat:** if the RVac thrust misalignment is a constant 0.5–1.0°, hot-gas trim could use 1.5–14.1 t (2.5–10.0 t at the 25 m arm; up to 14.1 t / 82 kN at the 35 m arm), leaving +30.664 − 14.1 ≈ +16.6 t of the +30.664 t full-RSS margin in the worst case, which still closes. Misalignment, CoG offset, RCS arm and RCS Isp are UNKNOWN or ASSUMED. Next step: alignment tolerance and RCS sizing.

#### 2.7.11 Centre thrust-puck feed routing (closeout, interface check)

| Item | Finding | Label |
|---|---|---|
| Methane supply | Transfer tube about 50 m × 3 m carries methane from the methane tank down through the LOX tank to the engines, on the centreline | UNKNOWN |
| Centre methane feed | One centre RVac replaces the centre-3 manifold with a single centre feed off the downcomer | DERIVED |
| LOX feed | LOX sits in the aft dome directly above the thrust plate, so the LOX feed is short | DERIVED |
| Fit | Centre RVac exit about 2.3 m; gap to the inner sea-level ring +0.70 m at 2.5 m inner radius; a centre sea-level engine kept beside it would overlap by 0.70 m, so the centre 3 must go | DERIVED (photo-scaled geometry) |
| Height | RVac length about 4.5 m against sea-level about 2.9 m; centre plate about z = 2.5 m. A 4.5 m RVac reaches about z = 4.0–4.5 m, above the plate, so whether it must be recessed into the aft dome is UNKNOWN (Ship V3 RVacs are reported recessed into the LOX tank) | UNKNOWN |
| Internal plate geometry | Exact V3 thrust-plate ribs, dome shape and centre manifold layout | **UNKNOWN** |
| Thermal | The unlit centre RVac bell sits inside the live sea-level ring from 0 to ~35+ km (up to ~83 km for free-optimum ignition). Base recirculation, acoustic and plume heating on the bell, and the purge or shielding needed | **UNKNOWN** |

**Closeout calls:** 275 tf baseline PASS on 24 / 25 / 26 SL + 1 centre RVac; 23 SL no-RVac canonical −3.744 t FAIL; 23 SL + 3 RVac reconciled, PASS on trajectory, FAIL on geometry; T2 staged shutdown: margin PASS (+31.362 t full-RSS), 0.50 throttle floor FAIL by 0.001–0.004 (0.499 nominal, 0.496 worst case; cases F and T3 meet the 0.50 floor), settling PASS; inner-ring gimbal PASS; RVac-solo RCS trim OPEN caveat; centre feed: single centre feed off the downcomer [DERIVED]; fit inside the internal plate UNKNOWN, internal geometry and bell thermal UNKNOWN. **"BASELINE LOCKED 26 DEC 2026: 26 SL + 1 FIXED CENTRE RVac (+30.664 t full-RSS); 29 Nov 2026 RVac drop kept as history; LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off"**

#### 2.7.12 Fixed-centre RVac solo-burn redundancy, in-flight sea-level Raptor relight and onboard decision latency (Rev 1.7 draft, locked engine baseline; local, unpublished)

**LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off.** On 26 Dec 2026 (5:51–5:52 PM AEDT), Craig Hoenderop lifted the 29 Nov 2026 RVac drop lock and adopted **26 SL + 1 fixed centre RVac** (**+30.664 t** full-RSS, 4-fold symmetric, zero bell overlap) as the locked Booster Station Rev 1.7 engine baseline. The 29 Nov 2026 decision that dropped RVacs stays on the record as history. Nothing in this draft is published. Added 26 Dec 2026, about 5:45 PM AEDT, at Craig Hoenderop's request on the voice call ("we need to put that in our study").

**Principal review acknowledgment (26 Dec 2026):** Craig Hoenderop has reviewed and acknowledged the single and dual gimballed inner sea-level Raptor failure and trim cases, the in-flight relight timelines (cold and hot-soaked), onboard computer decision latency, gravity-loss coast costs, and the mandatory hot-gas RCS requirement in this subsection. Strictly local draft — nothing is locked or published without Craig Hoenderop's explicit publication sign-off.

**Scope.** This subsection evaluates attitude-control trim, engine-out redundancy and in-flight restart margins during the `~341–385 s` upper-altitude orbital-insertion solo burn of the `26 SL + 1 fixed centre RVac` test configuration: `+30.664 t` full-RSS baseline margin at `400 km` circular LEO, `3,650 t` propellant, `31.2 t` reserves [ASSUMED], `+7.04 t` barrel-only twin skin. All redundancy margins below are analytical rocket-equation and geometry checks [DERIVED]; they are not yet a 3-DOF trajectory rerun. Label note: figures described as calculated in the study are labelled DERIVED, and figures described as verified from public flight records are labelled REPORTED, per §9.1.

**1. Mandatory hot-gas RCS requirement**

During the fixed centre RVac solo insertion burn, hot-gas methalox RCS is **mandatory**.

| Case | Trim propellant | Label |
|---|---|---|
| CoG offset | hot gas `0.58–2.30 t` | DERIVED |
| `0.5°–1.0°` thrust misalignment at `25 m` moment arm | hot gas `2.5–10.0 t` | DERIVED |
| `1.0°` thrust misalignment at `35 m` moment arm (`82 kN`) | hot gas up to `14.1 t`; `+30.664 − 14.1 ≈ +16.6 t` full-RSS margin, still closes | DERIVED |
| Cold-gas RCS at `1.0°` misalignment | up to `33 t`; `+30.664 − 33.0 < 0`, **FAILS** orbital closure | DERIVED |

**2. Inner gimballed sea-level Raptor redundancy and trim margins (`26 SL + 1`, analytical cases)**

The redundancy engines are the 10 inner gimballed sea-level Raptors (inner-ring radius `2.5 m`, `±15°` gimbal). Losing 2 sea-level engines during ascent (`26 → 24 SL + 1`) still leaves `+28.65 t` full-RSS [DERIVED, §2.7.7 `24 SL + 1` result], with 8 healthy inner gimballed engines left to pick an opposite pair.

| Case | Propellant penalty | Full-RSS margin remaining | Notes | Label |
|---|---|---|---|---|
| 1 inner gimballed SL Raptor at `50%` throttle alongside the centre RVac | `−6.0 t` | **`+24.6 t`** | `4.1°–9.5°` static gimbal required to trim the off-axis thrust; still needs RCS for roll | DERIVED |
| 2 opposite inner gimballed SL Raptors at `50%` throttle alongside the centre RVac | `−9.05 t` | **`+21.61 t`** | `1.79 g` end acceleration; zero static thrust offset; full 3-axis TVC and `1.70 MN·m` roll authority | DERIVED |
| Full centre RVac cutout (0% of the `385 s` solo burn completed by the RVac; 100% taken over by 1 or 2 opposite inner gimballed SL Raptors at `50%`) | `−18.09 t` | **`+12.58 t`** | `0.91 g` end acceleration | DERIVED |

**3. In-flight sea-level Raptor relight capability and constraints**

| Item | Finding | Label |
|---|---|---|
| Rapid cold relight | `~9–10 s`. A ground rapid-relight test demonstrated `~9 s` shutdown-to-relight (29 Sep 2022), and the booster routinely relights inner sea-level Raptors `~10 s` after stage separation for boostback while the turbopumps remain cold and propellant is settled | REPORTED |
| Hot-soaked relight after a multi-minute shutdown | `~30–45 s` upper bound [ASSUMED]; exact Raptor 3 value **UNKNOWN**. Residual combustion-chamber and preburner heat soaks into the turbopumps and manifolds over several minutes, boiling liquid oxygen / methane into vapour bubbles; bleed / re-chill is required before ignition to prevent pump cavitation | ASSUMED / UNKNOWN |
| Spin-start and purge | Requires onboard COPV pressurised spin-start gas and N₂ purge; the exact Raptor 3 spin-start COPV budget and certified in-flight restart count after a multi-minute soak are **UNKNOWN** publicly | UNKNOWN |
| Ullage settling | While the centre RVac is still firing (`0.46–0.84 g` continuous axial acceleration), propellants remain settled at the tank aft domes (`0 s` ullage required). Only if the centre RVac itself cuts out does the vehicle enter zero-g coast and require ullage thrusters (`~3–10 s` [ASSUMED]) before bleed / relight | DERIVED / ASSUMED |
| Flight precedent | Booster inner sea-level Raptors routinely relight for boostback and landing (for example, the 23 Dec 2026 booster flight: 12 of 13 relit for the catch, showing both real restart capability and why having 8–10 inner gimballed engines provides essential per-engine relight redundancy). On the ship orbital flight of Sep 2026, a sea-level Raptor was relit in flight to complete orbital insertion after an RVac shut down early | REPORTED |

**4. Onboard computer decision latency and total relight timeline**

| Step | Time | Label |
|---|---|---|
| Fault detection + confirmation debounce + command | `1–3 s` (millisecond sensor detection plus a persistence window to reject sensor noise) | ASSUMED |
| Ullage settling | `0 s` (RVac still firing) or `3–10 s` (if the RVac cut out) | ASSUMED |
| Bleed / re-chill + spin-start + ignition | `9–10 s` (cold / early burn) up to `30–45 s` (hot-soaked / late burn) | REPORTED (cold); ASSUMED (hot-soaked) |
| **Total dead time / coast** | **`~15 s`** early burn / cold; **`~45–60 s`** worst case late burn / hot-soaked | DERIVED |

When inner sea-level engines are relit for trim while the centre RVac remains firing, there is zero coast gap and zero gravity loss.

**5. Gravity-loss cost of the coast gap**

Basis: `g_eff = 9.0 m/s²`, `Isp_sl = 347.5 s`, post-cutout end mass `~294.5 t`; "left" is the margin remaining from the `+12.58 t` full-RVac-cutout case [DERIVED].

| Coast | Flight-path angle `γ` | Velocity loss | Extra SL propellant | Margin left |
|---|---|---|---|---|
| `15 s` | `5°` | `11.8 m/s` | **`1.02 t`** | `+11.56 t` |
| `15 s` | `15°` | `34.9 m/s` | **`3.04 t`** | `+9.54 t` |
| `30 s` | `5°` | `23.5 m/s` | **`2.04 t`** | `+10.54 t` |
| `30 s` | `15°` | `69.9 m/s` | **`6.10 t`** | `+6.48 t` |
| `60 s` | `5°` | `47.1 m/s` | **`4.10 t`** | `+8.48 t` |
| `60 s` | `15°` (worst-case steep hot-soak boundary) | `139.8 m/s` | **`12.33 t`** | `+0.25 t` — tight boundary condition |

**Study calls:** hot-gas RCS mandatory; single and opposite-pair inner gimballed SL trim cases and the full RVac cutout case keep positive full-RSS margin on the analytical check (`+24.6 t`, `+21.61 t`, `+12.58 t`); the `60 s` steep coast at `γ = 15°` leaves only `+0.25 t`. 3-DOF confirmation pending. **"BASELINE LOCKED 26 DEC 2026: 26 SL + 1 FIXED CENTRE RVac (+30.664 t full-RSS); 29 Nov 2026 RVac drop kept as history; LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off"**

#### 2.7.13 Verified 3-DOF check of the §2.7.12 redundancy cases (26 Dec 2026, local, unpublished)

**Status.** Local only, unpublished. This subsection records the 3-DOF trajectory check of the §2.7.12 analytical redundancy cases on the locked **26 SL + 1 fixed centre RVac** baseline. The §2.7.12 analytical figures are kept above as the earlier estimate; the 3-DOF figures below supersede them as the verified margins.

**Basis.** Dry mass 250.716 t [DERIVED], 3,650 t propellant, 31.2 t reserves [ASSUMED], 400 km circular LEO, centre RVac 275 tf vacuum thrust [PUBLISHED basis], 380 s [ASSUMED]. Pre-shutoff schedule **T2**: throttle-triggered symmetric sea-level shutdown 26 → 18 → 10, then 8 SL at the 2.10 g cap and 4 SL at the 1.16 g cap. Sea-level throttle floor 0.50 [ASSUMED]. Five late pitch nodes at 360, 400, 450, 500 and 560 s let the optimiser steer the burn after shutoff or relight. All trajectory figures DERIVED.

| Case | Nominal (t) | Full-RSS (t) | §2.7.12 analytical "left" | Verdict |
|---|---:|---:|---|---|
| Same-model baseline, T2 + late pitch nodes | +40.433 | +30.879 | — | PASS |
| Case 1: 1 inner SL at 50% + centre RVac | +35.923 | **+26.993** | +24.6 t | **PASS** |
| Case 2: 2 opposite inner SL at 50% + centre RVac | +32.877 | **+23.940** | +21.61 t | **PASS** |
| Case 3: RVac cutout, 2 opposite SL at 50%, coast 0 s | +23.477 | **+14.888** | +12.58 t | **PASS** |
| Case 3, coast 15 s | +23.493 | **+14.823** | +11.56 t (γ 5°) / +9.54 t (γ 15°) | **PASS** |
| Case 3, coast 30 s | +23.735 | **+14.858** | +10.54 t (γ 5°) / +6.48 t (γ 15°) | **PASS** |
| Case 3, coast 60 s | +23.929 | **+15.195** | +8.48 t (γ 5°) / +0.25 t (γ 15°) | **PASS** |

- **Call: PASS on margin for every redundancy case.** Across all cases the 3-DOF full-RSS margin is **+14.82 t to +26.99 t**.
- The 3-DOF penalties are smaller than the §2.7.12 analytical penalties, so every 3-DOF margin is higher than the analytical "left" value.
- **Coast:** full-RSS changes by −0.065 t (15 s), −0.030 t (30 s) and +0.307 t (60 s) against the 0 s cutout. Within optimiser scatter (about ±0.5 t) the coast gap costs essentially nothing once post-relight steering is optimised. The §2.7.12 analytical worry (+0.25 t left after a 60 s steep coast at γ = 15°) does not show up in 3-DOF, because the flight-path angle at cutout is only about 5°, so the γ = 5° analytical column is the relevant comparison.
- **Backup engines at 100%:** running the two backup sea-level engines at 100% instead of 50% does **not** help. Nominal margin is 1.2–2.2 t worse (+21.233 t at 0 s coast, +22.684 t at 60 s coast). Keep 50%.
- Flight-path angle at cutout: 5.42° (0 s), 5.33° (15 s), 5.23° (30 s), 5.05° (60 s). Peak acceleration 4.00 g in every case (the ascent limit).

**Throttle-floor compliance (0.50 floor, ASSUMED)**

| Case | Min SL throttle, nominal | Min SL throttle, all branches | Verdict |
|---|---|---|---|
| Same-model baseline | 0.501 | 0.499–0.503 | PASS (at floor) |
| Case 1 | 0.500 | ≥ 0.500 | PASS |
| Case 2 | 0.502 | ≥ 0.500 | PASS |
| Case 3, 0 s | 0.488 | 0.473–0.489 | **FAIL (T2 tail)** |
| Case 3, 15 s | 0.478 | 0.467–0.478 | **FAIL (T2 tail)** |
| Case 3, 30 s | 0.465 | 0.456–0.469 | **FAIL (T2 tail)** |
| Case 3, 60 s | 0.444 | 0.434–0.448 | **FAIL (T2 tail)** |

- **Catch:** in the cutout cases the optimiser pushes the sea-level shutoff later, the vehicle is lighter in the T2 tail, and the fixed 2.10 g / 1.16 g tail caps pull the sea-level throttle down to **0.434–0.489**, below the 0.50 floor, in the last **~4 s** before shutoff (about 513 t vs about 594 t on the baseline at shutoff, 60 s case nominal). Margin still passes, but the tail caps need to be mass-aware, or the tail sea-level engines held at ≥ 0.50, before throttle-floor compliance is claimed end-to-end for the cutout cases. Margin effect of that fix: UNKNOWN; expected small because the tail is only ~4 s.
- The backup sea-level engines themselves run at the commanded 0.50 (or 1.00) during the insertion.

**Physics catches and open items**

1. **Case 1 single-engine trim angle.** One inner SL engine at 2.1–2.5 m from the centreline must gimbal so its thrust line passes through the CoG: δ = atan(r / L). For CoG arm L = 15 / 25 / 35 m [ASSUMED bracket]: r = 2.5 m gives **9.46° / 5.71° / 4.09°**; r = 2.1 m gives **7.97° / 4.80° / 3.43°**. Range **3.43–9.46°**, within the ±15° gimbal [ASSUMED]. Axial thrust loss from the gimbal is 0.18–1.36% of that engine's thrust, 0.06–0.45% of total insertion thrust. One engine gives no roll control, so roll still needs RCS. [DERIVED]
2. **Case 2** is symmetric: zero static offset, full pitch/yaw TVC from the opposite pair; roll authority from differential gimbal as in §2.7.12.
3. **Zero-g coast: UNKNOWN.** In the 15 / 30 / 60 s coast the sensed acceleration is 0 g, so propellant is not settled. Ullage settling (3–10 s [ASSUMED] in §2.7.12) must happen inside the coast gap before the backup sea-level engines relight. Settling-thruster propellant is not booked: **UNKNOWN**, small.
4. **Hot-soak relight: UNKNOWN.** Hot-soak relight time after a multi-minute shutdown (30–45 s [ASSUMED]), spin-start gas budget and certified restart count remain UNKNOWN, as §2.7.12 already states.
5. **Solo-burn RCS trim: UNKNOWN.** The fixed centre RVac gives no TVC; hot-gas RCS trim during the solo burn remains as in §2.7.12 (not re-analysed in 3-DOF).

**Mass / cost bottom line.** Currency cost **UNKNOWN**. No dry-mass change: the redundancy engines are existing inner sea-level engines, so dry mass stays 250.716 t [DERIVED]. Full-RSS margin left [DERIVED]: Case 1 **+26.993 t**; Case 2 **+23.940 t**; Case 3 **+14.888 / +14.823 / +14.858 / +15.195 t** for 0 / 15 / 30 / 60 s coast. Possible unbooked debits: RCS trim propellant for the solo burn (0.58–2.30 t hot gas for CoG offset, ASSUMED bias, §2.7.12), ullage propellant (UNKNOWN, small), Case 1 gimbal cosine loss (< 0.5% of insertion thrust).

### 2.8 Booster Station: 10-year operational-life target and orbital lifetime (26 Dec 2026, local, unpublished)

**10-year operational-life target.** The later 26 Dec 2026 10-year studies size the thermal plant, the dry-mass budget and the station-keeping propellant against a **10-year** horizon. The earlier **5-year design life** carried from the 1 Dec 2026 paper stays on the record as the earlier planning figure; the 10-year target used here is the sizing horizon of the later studies and is not a replacement of that history. Local draft only, not locked.

**Unboosted decay (empty, 400 km circular, DERIVED).** Left alone with no reboost, the empty station at 250.7 t slowly sinks from drag. How long that takes depends mostly on attitude and solar activity:

| Attitude (empty, 400 km) | Solar min | Moderate | Solar max |
|---|---|---|---|
| Nose-first, arrays feathered | 87.88 yr | 16.60 yr | 5.64 yr |
| Nose-first, arrays sun-tracking (realistic operating attitude) | 26.39 yr | 4.99 yr | 1.69 yr |
| Broadside, wings face-on (worst) | 6.19 yr | 1.17 yr | 0.40 yr |

Loaded, the station lasts far longer because the same drag acts on a much larger mass: a full depot broadside lasts 18.2 yr at moderate activity (about 15 times the empty mass). The only unboosted case near "six months" is broadside at solar maximum (0.40 yr, about 4.8 months).

**Active station-keeping.** Holding 400 km costs little propellant on its own. Empty, nose-first with sun-tracking arrays, the centre vacuum engine uses **0.41 t/yr** at moderate activity (0.06 t/yr solar min, 1.44 t/yr solar max). On hot-gas RCS (230 s [ASSUMED]), the empty station at 400 km uses **0.10–2.37 t/yr** depending on attitude and solar case; nose-first sun-tracking on hot-gas RCS is **0.098 / 0.673 / 2.371 t/yr** at solar min / moderate / max. The +30.664 t full-RSS ascent margin alone buys 75 yr moderate, 518 yr solar min and 21 yr solar max in the nose-first sun-tracking attitude with no resupply; even broadside at solar max it buys 5.0 yr.

**10-year station-keeping propellant, hot-gas RCS, empty, 400 km (DERIVED):**

| Attitude | Solar min | Moderate | Solar max |
|---|---|---|---|
| Nose-first, arrays sun-tracking | 0.10 t/yr | 0.67 t/yr | 2.37 t/yr |
| Broadside, wings face-on | 0.42 t/yr | 2.86 t/yr | — |

**With routine tanker visits, orbital life is indefinite from a propellant standpoint:** yearly reboost is a small fraction of one tanker delivery.

**End-of-life controlled deorbit.** A controlled deorbit from 400 km costs ~99–102 m/s, **6.6–6.8 t** on the centre vacuum engine or **10.8–11.1 t** on hot-gas RCS at dry mass, well inside the +30.664 t full-RSS ascent margin.

| Start | Target | Δv (m/s) | RVac, dry (t) | RVac, dry + reserves (t) | RCS, dry (t) | RCS, dry + reserves (t) |
|---|---|---:|---:|---:|---:|---:|
| 400 km | 60 km | 99.28 | 6.59 | 7.41 | 10.80 | 12.14 |
| 400 km | 50 km | 102.30 | 6.79 | 7.63 | 11.12 | 12.50 |
| 400 km | 0 km (lower bound) | 117.48 | 7.78 | 8.75 | 12.72 | 14.31 |

**Hardware life limiters (what ends service life if reboost continues):** cryocooler on-orbit life (demonstrated floor 31 days; beyond that UNKNOWN), atomic-oxygen and radiation ageing of the white coating and arrays, and micrometeoroid / debris strikes (twin-skin ballistic limit UNKNOWN). The 10-year thermal plant is sized separately in §3.12.

### 2.9 Booster Station: 10-year hardware and closed dry-mass rollup (26 Dec 2026, local, unpublished)

**Consolidated compressors.** The preferred 10-year plant uses consolidated large reverse-turbo-Brayton compressors mounted on the 9 m forward bulkhead deck inside the jettisoned nose-cone fairing. The preferred option is **4 + 1 × 1 kW** (N + 1, and 75% lift on a second failure). The alternate is **2 + 1 × 2 kW** (50% lift on a second failure). The **4 + 2 × 1 kW** N + 2 option and the **24 + 4 × 170 W** published upper bound are also carried.

| Option | Compressor mass | Deck mount + ORU frame | Label |
|---|---:|---:|---|
| 4 + 1 × 1 kW nominal | 0.900 t | +0.180 t | DERIVED |
| 4 + 1 × 1 kW conservative | 1.100 t | +0.330 t | DERIVED |
| 2 + 1 × 2 kW nominal | 0.900 t | +0.180 t | DERIVED |
| 2 + 1 × 2 kW conservative | 1.080 t | +0.330 t | DERIVED |
| 4 + 2 × 1 kW N+2 conservative | 1.080–1.320 t | +0.216 t nom / +0.396 t cons | DERIVED |
| 24 + 4 × 170 W published upper bound | 2.380 t | — | PUBLISHED upper bound |

**Dome MLI.** The forward and aft cryogenic tank domes are insulated with **30-layer aluminized MLI over the tank domes only**, with zero insulation on the inside of the jettisoned nose-cone fairing. The outer space-facing cover is an **inorganic white-coated woven-glass** cover, not bare reflective aluminium. Dome MLI mass is **+0.140–0.151 t** nominal / **+0.171–0.215 t** conservative [DERIVED].

**Jettisoned nose fairing.** Once the nose fairing is jettisoned on orbit, the white-coated forward-dome MLI faces deep space instead of the hot enclosed cone, cooling the outer boundary from about **324–350 K** to **215–227 K** (about **100 K** colder) and removing the **+32–40 W** hot-nose penalty [DERIVED].

**Forward deck mount.** The forward bulkhead deck structural mount plus the lightweight modular robot-swap ORU frame is **+0.180 t** nominal / **+0.330 t** conservative [DERIVED from ASSUMED structural fraction].

**10-year battery cycle life.** The 10-year battery sees about **56,800** cycles (~5,682/yr). The booked 68.121 kWh nameplate runs at about **26.3%** depth of discharge. Two closure options are carried:
- **Option A — zero-swap low-DoD oversized pack:** 15% DoD (119.4 kWh, +51.2 kWh) or 10% DoD (179.0 kWh, +110.9 kWh).
- **Option B — one-swap modular battery ORU pack on the open forward deck:** Year-0 launch delta **+0.090–0.180 t** for the ORU tray and blind-mate QDs; the Year-5 replacement pack (0.57–0.90 t) rides on a routine tanker flight.

**Closed dry-mass table (DERIVED, 1:1 screening):**

| Configuration | Dry mass (t) | Full-RSS (t) | Verdict |
|---|---:|---:|---|
| 4 + 1 nominal + domes + mount + 1-swap ORU tray | 252.127 | +29.253 | PASS |
| 4 + 1 nominal + domes + mount + 15% DoD no-swap | 252.681 | +28.699 | PASS |
| 4 + 1 conservative + domes + mount + 10% DoD no-swap | 254.752 | +26.628 | PASS |
| 4 + 2 N+2 conservative + domes + mount + 10% DoD no-swap | 255.038 | +26.342 | PASS |
| 24 + 4 published upper conservative + domes + 10% DoD no-swap | 255.702 | +25.678 | PASS |

Closed dry-mass range: **252.127–255.702 t**, leaving **+25.68 to +29.25 t** full-RSS on the 1:1 screening basis. All PASS ascent.

### 2.10 Booster Station: verified 3-DOF 10-year dry-mass and margin table (26 Dec 2026, local, unpublished)

The 3-DOF trajectory verification of the 10-year dry-mass cases is recorded separately from the 1:1 screening in §2.9. The 3-DOF full-RSS margins for the six 10-year dry masses in the partial reconciled table are **+27.555 t to +30.387 t** on the baseline schedule and **+28.218 t to +30.387 t** on T2, all PASS ascent. The closed dry-mass range **252.127–255.702 t** leaves **+25.68 to +29.25 t** full-RSS on the 1:1 screening basis.

| Dry mass (t) | Case | 3-DOF baseline full-RSS (t) | 3-DOF T2 full-RSS (t) | Ascent |
|---:|---|---:|---:|---|
| 251.689 | 4+1 × 1 kW nominal | +29.670 | +30.387 | PASS |
| 252.668 | 4+1 × 1 kW conservative, modern battery | +28.785 | +29.500 | PASS |
| 252.727 | 2+1 × 2 kW conservative, heritage battery | +28.732 | +29.447 | PASS |
| 252.747 | 4+1 × 1 kW conservative, heritage battery | +28.714 | +29.429 | PASS |
| 253.169 | 24+4 × 170 W nominal | +28.332 | +29.044 | PASS |
| 254.027 | 24+4 × 170 W conservative | +27.555 | +28.218 | PASS |

All DERIVED. The 3-DOF sensitivity d(full-RSS)/d(m_dry) is **−0.939 to −1.022 t/t** on the baseline schedule and **−0.945 to −1.002 t/t** on T2. The 1:1 screening is within about **0.20 t** of the 3-DOF result.

| Dry mass (t) | 10-yr hot-gas SK, sun min / mod / max (t) | EOL 50 km, RVac / RCS (t) | Net left after 10-yr moderate SK + RVac EOL (t) |
|---:|---|---|---|
| 251.689 | 1.168 / 8.037 / 28.316 | 6.815 / 11.160 | +14.818 |
| 252.668 | 1.254 / 8.629 / 30.402 | 6.842 / 11.204 | +13.314 |
| 252.727 | 1.254 / 8.629 / 30.402 | 6.843 / 11.206 | +13.260 |
| 252.747 | 1.254 / 8.629 / 30.402 | 6.844 / 11.207 | +13.241 |
| 253.169 | 1.168 / 8.037 / 28.316 | 6.855 / 11.226 | +13.440 |
| 254.027 | 1.254 / 8.629 / 30.402 | 6.879 / 11.264 | +12.048 |

Net left after 10-yr moderate solar SK + RVac EOL deorbit is **+12.05 to +15.54 t** across the six cases. The 10-yr hot-gas station-keeping, nose-first sun-tracking, is **1.17–1.25 t** solar min, **8.04–8.63 t** moderate, and **28.3–30.4 t** solar max. EOL deorbit to 50 km is **6.82–6.88 t** on the centre vacuum engine and **11.16–11.26 t** on hot-gas RCS.

**Forward-bulkhead CG check (10-year mass and margin verification, 26 Dec 2026).** The axial CG of the empty station is **UNKNOWN**. The closeout arm bracket **15 / 25 / 35 m** from the aft plane is used as an **ASSUMED** CG station. Forward deck **z = 68 m**. Axial shift if **0.90–1.10 t** of consolidated compressors sits at z = 68 m, measured against the same mass at the station CG [DERIVED from ASSUMED CG]:

| State | Mass (t) | Axial shift (m) |
|---|---:|---|
| Empty | ~252 | **0.12–0.23** forward |
| Centre-vacuum solo start (sea-level shutoff) | ~585 | **0.05–0.10** forward |
| Powered burnout | ~326 | **0.09–0.18** forward |
| 400 km insertion | ~319 | **0.09–0.18** forward |

- Overall forward CG shift **0.05–0.23 m**. An axial shift does not create a lateral thrust-offset moment if the compressors are mounted symmetrically on the 9 m deck.
- Lateral CG shift per **1 m** radial offset of the whole **0.90–1.10 t** group, empty ~252 t: **3.5–4.4 mm** [DERIVED]. One unit absent from a symmetric ring, radius 1–4 m [ASSUMED]: about **0.3–5.7 mm**. An offline compressor does not move mass; an asymmetric installed layout does.
- Closeout hot-gas trim budget: **0.58–2.30 t** for a **0.05–0.10 m** lateral CoG offset. A few millimetres is about **1/10** of the 0.05 m case, so roughly **0.05–0.2 t** of hot-gas trim, negligible against the remaining ascent margin. Forward CG / lateral trim: **PASS** on the symmetric-deck assumption.

**Reconciliation note (closed rollup vs 3-DOF table).** The six dry masses above (251.689–254.027 t) are the partial reconciled 10-year table. That table already books the Option 3 radiator, extended-array, 10-year battery and coating-plus-fastener deltas, but not the dome-MLI, forward-deck-mount and battery-cycle-life items. The closed rollup in §2.9 books those items and gives **252.127–255.702 t**, with **+25.68 to +29.25 t** full-RSS on the 1:1 screening basis. The 3-DOF model was not rerun at the closed dry masses; applying the 3-DOF sensitivity of about −0.94 to −1.02 t/t to the 1:1 closed figures keeps every closed case above about +25 t full-RSS [DERIVED estimate, not a 3-DOF rerun]. Ascent PASS on both bases.

**10-year life calls.** 10-year hot-gas station-keeping plus EOL deorbit, zero resupply, from the ascent margin alone: **CONDITIONAL**. PASS for nose-first sun-tracking at solar minimum and moderate activity. FAIL from the ascent margin alone if solar maximum is held for all 10 years (−4.7 to −9.7 t) or if the station is held broadside at moderate activity (−7.0 to −10.9 t). If the 31.2 t reserves are still aboard and usable, those two cases close with about +20 to +26 t left on the vacuum-engine EOL case; broadside at solar maximum does not close even with reserves. With routine tanker visits, orbital life is indefinite from a propellant standpoint (§2.8).

---

## 3. The MLI process

### 3.1 MLI process
30-layer (25 mm) blanket; residual flux per square metre of insulated area plus a fixed attachment leak (1 Dec 2026 paper §4; Schematics Rev 1.1 sheets 1, 6 and 8).

### 3.2 Heat-leak basis
- Residual MLI flux 1.0 W/m²: ASSUMED (conservative installed value).
- Attachments and plumbing 1.0 kW: ASSUMED.
- Boil-off area basis 2,044 m²: DERIVED.
- Total heat leak 2,044 × 1.0 + 1,000 = **3,044 W = 3.044 kW**: DERIVED. This is the Booster Station's own leak on its own area basis.

### 3.3 Boil-off (passive MLI reference case)
- **0.89 t/day**, 0.02438 %/day of 3,650 t: DERIVED (Schematics Rev 1.1 / 1.2). The 1 Dec 2026 paper's 0.92 t/day is the earlier 2,147 m² basis.
- Split by bare-ship mass ratio (file 02): 76.0 % LOX (676.7 kg/day) / 24.0 % LCH4 (213.3 kg/day) = 593.0 L + 505.5 L = **1,098.6 L/day** (DERIVED).
- Leak-and-latent-heat conversion of 3.044 kW gives 0.9238 t/day, 3.8 % above the booked 0.89 t/day. Coolers are sized on the 3.044 kW heat; payback uses the booked 0.89 t/day. Which to book: **UNKNOWN / not decided** (file 06 open item).

### 3.4 Booster Station: MLI + active cryocoolers, ZBO sizing and packaging (Rev 1.2)

**Status:** primary working baseline, not locked. Passive MLI (§3.3) kept as the reference case.

**Radiator rejection basis and orbital thermal load (Rev 1.6).**

The radiator band is the Option A flush-band model. Net rejection is **165.2 W/m² at 288 K** (DERIVED from the inputs below). The booked ZBO-only band is 147.974 m². The heat the plant rejects is 3.044 kW leak + 20.484 kWe cooler input = 23.528 kW (DERIVED). 23,528 W / 147.974 m² = **159.0 W/m²** (DERIVED), below 165.2 W/m², because the band area also covers the backing leak through the MLI under the band.

Orbit-average absorbed load on the radiator band, central case, rotisserie roll (DERIVED from the inputs labelled in the table):

| Load on the radiator band | Value | Basis | Label |
|---|---|---|---|
| Direct sun, absorbed | 52.0 W/m² | solar absorptance 0.12 × solar constant 1,361 W/m² / π | DERIVED; 1,361 W/m² PUBLISHED; absorptance 0.12 ASSUMED |
| Earth IR, absorbed | 58.1 W/m² | IR emittance 0.79 × Earth IR 210 W/m² × Earth view factor 0.35 | DERIVED from ASSUMED inputs |
| Albedo, absorbed | 3.8 W/m² | solar absorptance 0.12 × albedo peak 360 W/m² × view factor 0.35 × orbit-average factor 0.25 | DERIVED from ASSUMED inputs |
| Absorbed environment, total | 113.8 W/m² | 52.0 + 58.1 + 3.8 | DERIVED |
| Emitted at 288 K | 308.2 W/m² | emittance 0.79 × σ × 288⁴ | DERIVED; band temperature 288 K ASSUMED |
| Fin efficiency | 0.85 | central case | ASSUMED |
| **Net rejection** | **165.2 W/m²** | (308.2 − 113.8) × 0.85 | DERIVED |

The 3.044 kW MLI leak is not broken into sun, albedo and Earth-IR parts. It is the residual 1.0 W/m² installed value (ASSUMED) on the 2,044 m² leak basis, plus 1.0 kW attachments (ASSUMED). A sun / albedo / Earth-IR split of that leak: **UNKNOWN**.

**Heat leak and split.** 3.044 kW. Split by the Rev 1.5 stated tank volumes (2,495 m³ and 1,901 m³): LOX (share 0.5676) 1,727.7 W at ~90 K; LCH4 (share 0.4324) 1,316.3 W at ~111.7 K (DERIVED). The Rev 1.6 station volumes are 2,439 m³ LOX and 1,654 m³ LCH4 (§1.2). This split is not recomputed on those station volumes.

| Cooler basis (N+2) | Cryocooler input (kWe) | Array BOL (kW) | Array (m² / t) | Battery (kWh) | Battery station-heritage / modern (t) | Radiator band (m² / t) | ZBO total, station-heritage (t) | ZBO total, modern (t) | Payback (days) |
|---|---|---|---|---|---|---|---|---|---|
| **90 K cryocooler flight projection (7.647 W/W @90 K)** | **20.484** | 48.98 | 141.1 / 0.579 | 51.8 | 0.682 / 0.432 | 148.0 / 1.015 | **4.276** | 4.026 | **4.80** |
| NASA CFMPP 90 K goal (8 W/W) | 21.429 | 51.24 | 147.6 / 0.606 | 54.2 | 0.713 / 0.452 | 154.2 / 1.049 | 4.368 | 4.107 | 4.91 |
| NASA converter study, Phase I (10.3 W/W) | 27.590 | 65.97 | 190.1 / 0.780 | 69.8 | 0.918 / 0.582 | 195.0 / 1.274 | 4.332 | 3.996 | 4.87 |
| NASA CFMPP 90 K threshold (15 W/W) | 40.180 | 96.07 | 276.8 / 1.136 | 101.6 | 1.337 / 0.847 | 281.0 / 1.748 | 7.241 | 6.751 | 8.14 |

All DERIVED (file 06 Rev 1.2). Cooler units, 90 K cryocooler: 18 required + 2 spare = 20 installed (170 W class, 85 kg each), 1.700 t. Broad-area-cooling tube network 0.30 t (ASSUMED). Which cooler basis is central: **UNKNOWN / not decided**.

**Cooler count and redundancy (90 K cryocooler, 170 W at 90 K):** N = ceil(3,044 / 170) = **18** (3,060 W, 16 W spare).

| Case | Units | Cooler mass (t) | ZBO total, station-heritage (t) | Full ZBO after 1 failure | Full ZBO after 2 failures | ZBO-only payback (days) | Added incl. MLI + 2 roll-out solar array, Case R (t) | Full added payback (days) |
|---|---|---|---|---|---|---|---|---|
| N | 18 | 1.530 | 4.106 | **NO** (17 × 170 = 2,890 W < 3,044 W) | **NO** | 4.61 | 5.499 | 6.18 |
| N+1 | 19 | 1.615 | 4.191 | **YES** (3,060 W) | **NO** (2,890 W) | 4.71 | 5.584 | 6.27 |
| **N+2** | **20** | **1.700** | **4.276** | **YES** | **YES** (3,060 W) | **4.80** | **5.669** | **6.37** |

Spares add mass, not running power. N+2 is the primary working redundancy baseline, as on Ship Station.

**Packaging (file 07 Rev 1.0, file 08 Rev 1.0), 90 K cryocooler central:**

| Item | Value | Fit | Label |
|---|---|---|---|
| Radiator band 147.974 m², full 360° wrap | 5.234 m axial | YES, within the 12 m zone (54–66 m) | DERIVED |
| Deployable roll-out solar array wings | 2 wings, 141.124 m² model array | YES by power and area; external side wings dropped 30 Nov (ascent damage). Rev 1.3: deployable nose-cone stowage, stowed inside the nose cone during ascent, zero external wing drag (§3.6) | DERIVED |
| Hull-wrapped array, sun side-on | 15.680 m axial; with band 20.914 m of 62.34 m MLI barrel | YES by length; delivered power UNKNOWN | DERIVED |
| Hull-wrapped array, nose-to-sun | end disk 63.617 m² < 141.124 m² | NO | DERIVED |

### 3.5 Booster Station: 1-month (31-day) conservative demonstrated floor & 6-month sensitivity (Rev 1.2, working baseline, not locked)

**Conservative demonstrated floor — not a replacement schedule (Craig Hoenderop, voice, 24 Dec 2026).** Pending longer demonstrated runtime on the flight-class 90 K cryocooler, **1 month (31 days / 744 hours)** is carried as a **conservative demonstrated floor**, matching the longest published ground thermal-vacuum run of the 90 K cryocooler high-capacity engineering model (NASA GRC SMiRF CryoFILL, Johnson et al., ICC 24, 16 June 2026: 31 days; 128 W EM at 90 K vs 170 W flight projection). **This is a floor, not a schedule:** the coolers are an on-orbit experiment that may run 6 months, 1 year, or 5 years — anything beyond 31 days is a bonus. The study does not use 31 days as its main operational pivot point and does not imply swapping or replacing coolers at one month. The 6-month (180-day) window is kept alongside as an unproven extended-window sensitivity.

**1-month (31-day / 744 h) provisional window summary (DERIVED, 90 K cryocooler N+2 central):**
- **Single-unit 90 K ground run-time gate (31 days / 744 h):** **YES (ground TVAC, EM)**; flight-unit zero-g run-time **UNKNOWN**.
- **LEO eclipse cycles (400 km, 15.582 orbits/day):** **483.0 cycles** (4.60 % of ~10,500).
- **Passive boil-off avoided (0.89 t/day × 31 days):** **27.59 t** (34,056.6 L), 0.7559 % of the 3,650 t load.
- **Mass leverage over 31 days:** **6.45×** ZBO-only (4.276 t, repaid in 4.80 days); **4.87×** full added mass N+2, Case R (5.669 t, repaid in 6.37 days); **4.94×** full added mass N+1, Case R (5.584 t, repaid in 6.27 days).
- **Orbit-fuel value saved in 31 days:** **US$24.831M–US$28.142M** at US$90.0M/launch (15–17 tankers); **US$0.993M–US$1.126M** at Scenario C US$3.6M/launch.
- **CryoFILL SMiRF integration catches carried forward** (as Ship Station Rev 1.2): 10 L neon buffer tank and compressor bypass valves; flow-meter pressure drop (~2.5 psi); tank thermal response lags cryocooler power changes by 8–10 hours.

**Extended 6-month (180-day / 4,320 h) sensitivity (unproven for the 90 K flight-class unit):**

| # | Gate (6-month window) | Verdict | Key figure |
|---|---|---|---|
| 1 | Thermal load: 3.044 kW leak cancelled by 18 × 170 W | **YES** | 3,060 W ≥ 3,044 W |
| 2 | Electrical power: 2 roll-out solar array wings (56.0 kW BOL) | **YES** | Spare 7.022 kW (housekeeping on ring) / 3.436 kW (housekeeping on wings) |
| 3 | Eclipse battery, 51.814 kWh (55.608 kWh with housekeeping) | **YES** | 2,804.8 cycles in 180 days |
| 4 | Radiator band fit in the 12 m zone | **YES** | 5.234 m / 5.567 m full wrap |
| 5 | Redundancy | **YES** for N+1 (19) and N+2 (20); **NO** for N (18) | See §3.4 |
| 6 | 6-month continuous run demonstrated on the flight-class 90 K high-capacity unit | **UNKNOWN** | Longest published 31 days / 744 h, ground |
| 7 | Orbit closure with ZBO aboard | **YES** | Rev 1.3 final rerun: 23 engines, +4.8 t reversed, Option B −0.110 t booked, ZBO station-heritage battery 236.696 t: +2.836 t full RSS (§2.5). Historical 21 engines, watch item not reversed: +3.430 t full RSS at 228.566 t |
| 8 | Multi-unit (18–20 cooler) parallel BAC manifold and zero-g tank integration at 3.044 kW | **UNKNOWN** | Not flight-demonstrated at this scale |
| 9 | roll-out solar array mounting / delivery on the Booster Station | **WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop)**: deployable nose-cone stowage | §3.6 |

**6-month savings (unproven sensitivity):** 0.89 t/day × 180 = **160.2 t**, worth **US$144.18M–$163.404M** at US$90.0M/launch, **US$5.767M–$6.536M** at Scenario C.

**Fill-timing note against the 31-day demonstrated floor (24 Dec 2026).** Section 5 records the fill counts already stated in this paper. No fill schedule is locked. The figures below compare fill duration against the 31-day ground-tested floor for context only — not because coolers are scheduled to stop or be swapped at day 31.
- Full Booster Station load: **3,650 t**.
- Tanker count: **37** at 100 t/tanker nominal (3,650 ÷ 100 = 36.5, rounded up; DERIVED). With fill boil-off or net delivery: **38** visits at 2-day cadence and **39** at 6-day cadence (file 04 Rev 1.1, with MLI 0.89 t/day); 3,650 ÷ 94.81 t net delivered = 38.50 → 39.
- Completing the fill inside 31 days requires a tanker every **0.795–0.838 days** (19.1–20.1 h; 8.35–8.81 tankers per week), a cadence SpaceX has not demonstrated on Starship.
- At 1 tanker per week, the fill alone takes **37–39 weeks (about 8.5–9.0 months)**, well beyond the 31-day ground-tested floor (meaning the coolers would be running in their unproven bonus regime during fill).
- 31 days (744 h) is where NASA GRC stopped the SMiRF CryoFILL ground test, not a demonstrated wear-out failure.
- The strict all-in-shadow transfer rule (locked 1 Dec 2026) allows transfer only in eclipse; its effect on achievable cadence is not computed here: **UNKNOWN**.

**Redundancy & on-orbit cooler replacement:** N+2 (20 coolers installed, 18 running, 2 spares) covers up to 2 unit failures without swap-out (N+1 covers 1 failure); no one-month swap-out is planned or implied. **On-orbit cooler swap-out / replacement is not yet designed in (UNKNOWN).**

### 3.6 Booster Station: solar array deployment and mounting (Rev 1.3, working baseline, not locked)

- 30 Nov 2026: Craig Hoenderop dropped side wings (ascent damage) and the nose-cone deploy idea; the booked baseline became flexible panels wrapped around the forward hull, sized to the zero-cooler housekeeping load.
- File 08 Rev 1.0 trade: roll-out solar array deployable wings win on power; Booster Station ascent carriage **NO**; follow-up cargo flight delivery **YES** by stowed fit and mass margin; on-orbit installation **UNKNOWN**.
- Docked follow-up Power Module carrying 2 roll-out solar array wings: proposed on 22 Dec 2026 as an engineering estimate only, after Craig Hoenderop said "Use the typical method." Craig Hoenderop did not confirm it. **UNKNOWN / working baseline not confirmed.**
- Wing mount, deployment mechanism, docking of a power module, and mount mass: **UNKNOWN**. Rev 1.3 status of the items above: history. Rev 1.3 decisions below.

**Rev 1.3 solar-array decisions (24 Dec 2026, Craig Hoenderop):**
- **Carriage path (Item 3): WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop) — deployable nose-cone stowage.** The Booster Station nose is a **10 m von Kármán nose cone**, 9 m diameter, outer envelope 318.1 m³ (Schematics Rev 1.1 and 1.2; volume DERIVED). Two rolled roll-out solar-array wings, 3.1 m stowed width (PUBLISHED), ~0.64 m estimated canister diameter (ASSUMED; exact stowed roll diameter **UNKNOWN**), are stowed inside the nose cone during ascent. The clamshell halves are jettisoned during ascent; the wings deploy post-LEO. The booster outer surface stays clean, with **zero external wing drag on ascent**. The two rolls fit inside the nose by envelope: YES by geometry (DERIVED, pin-down note). This is a Booster Station decision on the Booster Station 10 m nose cone; it is not carried over from the Ship Station nose-bay deployment (Scope and exclusions).
- Nose-cone clamshell / opening mechanism and internal nose-bay layout: **WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop)**, reference medium-lift vehicle fairing deployment mechanics as the baseline (below). Separation-mechanism mass: SpaceX holds these values; this study does not have them; not booked.

**Nose-cone opening mechanism baseline: reference medium-lift vehicle payload-fairing mechanics (Rev 1.3, 24 Dec 2026, Craig Hoenderop).**
- **Mechanism (PUBLISHED, the reference medium-lift vehicle user's guide, April 2020):** "The two halves of the fairing are fastened by mechanical latches along the fairing vertical seam. To deploy the fairing, a high-pressure helium circuit releases the latches, and four pneumatic pushers facilitate positive-force deployment of the two halves. The use of all-pneumatic separation systems provides a benign shock environment, allows acceptance and preflight testing of the actual separation system hardware, and minimizes debris created during separation." The guide also lists the systems as non-explosive and zero-debris. How the reference medium-lift vehicle fairing is fastened at its base ring is **UNKNOWN** from this source (the guide names the vertical seam only).
- **reference medium-lift vehicle fairing size:** 5.2 m outer diameter, 13.2 m high overall (PUBLISHED, reference medium-lift vehicle user's guide April 2020, §5.1.2). Mass approximately 1,900 kg (REPORTED, Wikipedia citing a secondary launch-vehicle reference).
- **Separation-hardware mass:** SpaceX holds these values; this study does not have them. SpaceX does not publish it. No published mass was found for comparable non-pyrotechnic fairing separation hardware: fairing-separation supplier papers EUCASS 2019-745 and EUCASS 2023-395 describe pneumatic latches, base hinges and gas-spring or pneumatic actuators and state that mechanical systems carry a mass penalty, but give no kg.

**Scaling, reference medium-lift vehicle fairing to the Booster Station 10 m nose cone (DERIVED):**

| Ratio | Value | Label |
|---|---|---|
| Diameter / base perimeter, 9 / 5.2 | 1.731 (base ring 28.274 m vs 16.336 m) | DERIVED |
| Height, 10 / 13.2 | 0.758 | DERIVED |
| Split seam per side: Booster Station meridian arc 11.194 m vs reference medium-lift vehicle height 13.2 m (the reference medium-lift vehicle seam follows the curved surface, so it is longer than 13.2 m; this is an upper bound) | ≤ 0.848 | DERIVED |
| Two seams + base ring: Booster Station 2 × 11.194 + 28.274 = 50.66 m vs reference medium-lift vehicle ≥ 2 × 13.2 + 16.336 = 42.74 m | ≤ 1.185 | DERIVED |
| Outer surface: Booster Station 196.9 m² vs reference medium-lift vehicle ≤ 215.6 m² (cylinder envelope π × 5.2 × 13.2) | ≥ 0.913 | DERIVED |
| Shell mass: Booster Station nose cone 4.90 t (range 3.9–5.9 t, ASSUMED, Schematics Rev 1.1) / reference medium-lift vehicle fairing 1.900 t (REPORTED) | 2.579 (2.053–3.105) | DERIVED from ASSUMED / REPORTED |

The ratios disagree (0.848 to 2.579). Seam hardware scales with seam length and base hardware with perimeter, so no single ratio applies. Because this study does not have the reference medium-lift vehicle hardware mass, no scaled Booster Station hardware mass can be computed: **separation-mechanism mass not held by this study (SpaceX holds these values; this study does not have them), not booked**. The ZBO roll-out solar array booked-mount margin therefore stays **~+2.537 t** full RSS (DERIVED 1:1 mass-margin approximation, no new 3-D rerun) before this unbooked mass. Each 0.100 t of opening hardware would lower it by about 0.100 t (1:1 approximation).

**Orbit-debris and timing distinction:**
- reference medium-lift vehicle deploys its fairing during ascent, early in second-stage powered flight: T+195 s in the sample LEO timeline, T+222 s in the sample GTO timeline, when free-molecular aero-thermal heating is below 1,135 W/m² (PUBLISHED, reference medium-lift vehicle user's guide April 2020). A separation altitude of about 100 km, suborbital, so the halves re-enter, is REPORTED (Space Exploration Stack Exchange), not a SpaceX figure.
- Booster Station flies SSTO to 150 × 400 km, then 400 × 400 km, with no stage separation.
- **Decision (24 Dec 2026, Craig Hoenderop): suborbital jettison during ascent for fairing recovery.** WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop). The two clamshell halves are jettisoned during ascent, timed to match reference medium-lift vehicle's fairing separation criterion (free-molecular aero-thermal heating below 1,135 W/m²; reference medium-lift vehicle sample timelines T+195 s LEO / T+222 s GTO, PUBLISHED), so the halves can be recovered like reference medium-lift vehicle fairings: zero orbital debris. The post-LEO hinged clamshell retention option is dropped from the open alternatives. The wings stay stowed in their canisters until post-LEO deployment.

**Ascent drag and mass-margin treatment:**
- The current 23-engine orbit-closure rerun (`07_orbit_closure_rev1.3_23r_results.json`, powered ascent 283.0–283.5 s) carried the full nose-cone shell, 4.90 t (range 3.9–5.9 t, ASSUMED, Schematics Rev 1.1 dry-mass breakdown), all the way to orbit. The booked ZBO roll-out solar array margin, **~+2.537 t** full RSS (DERIVED 1:1 approximation with the +0.250 t mount), therefore stays conservative and unchanged. reference medium-lift vehicle fairing separation basics are held as the datum; no further investigation or staged-jettison rerun.
- Jettisoning the two clamshell halves suborbitally before powered-ascent burnout is an **unbooked positive payload/margin upside**: the jettisoned shell mass, and any fairing-recovery kit riding on the halves, leave before orbital insertion. It is offset by any vehicle-side latch/pusher hardware left aboard and by any post-jettison free-molecular drag and heating on the exposed nose bay. No upside value is booked.
- **Booster Station state at the reference medium-lift vehicle sample times (DERIVED replay):** the saved Rev 1.3 steering solution for ZBO roll-out solar array (the saved Rev 1.3 steering solution) was re-flown in memory with the same 3-D model (`ascent3d.py`); the replay reproduced the saved mass in orbit (278.5049 t) and burnout time (283.0 s). Nominal trajectory: at T+195 s, altitude 104.52 km, inertial speed 4,647.0 m/s, dynamic pressure 0.00317 kPa; at T+222 s, altitude 126.73 km, inertial speed 5,643.5 m/s, dynamic pressure 0.00013 kPa. Across the four dispersion runs at T+195 s: altitude 102.52–104.89 km. These are states at reference medium-lift vehicle's clock times, not at Booster Station's own heating crossing.
- **Jettison heating-rate / crossing values:** SpaceX holds these values; this study does not have them. This study's ascent model computes dynamic pressure, not aero-thermal heating. The reference medium-lift vehicle separation criterion (<1,135 W/m² free-molecular aero-thermal heating; sample timelines T+195 s LEO / T+222 s GTO) is held as the datum. reference medium-lift vehicle fairing separation basics are held as the datum; no further investigation or staged-jettison rerun.

**Open items:**
- Separation-mechanism mass: SpaceX holds these values; this study does not have them. Not booked in the dry-mass ledger.
- Fairing recovery-kit mass (parafoil, cold-gas thrusters, thermal protection on the jettisoned halves): SpaceX holds these values; this study does not have them. Not booked in the dry-mass ledger.
- Post-jettison thermal and plume environment on the exposed stowed canisters: **UNKNOWN**.
- Post-jettison nose-bay aerodynamics and drag (outer shape changes once the halves are gone): **UNKNOWN**.
- Recovery operations for the halves: **UNKNOWN**, not assessed.

**Working internal nose-bay layout (ASSUMED; detailed CAD and structural layout still to be drawn):**
- Two stowed roll-out solar array canisters, 3.1 m long × ~0.64 m diameter (stowed width PUBLISHED; diameter ASSUMED), mounted on a bulkhead frame at the nose base / lower nose, in the lower half of the 10 m nose cone.
- Clearance (DERIVED, the nose-cone clearance calculation): internal diameter is 9.0 m at the base, 8.0 m at 2.63 m forward of the base, 6.9 m at 4.31 m forward, and 6.0 m at 5.44 m forward. A 3.1 m canister length fits across the nose through the lower half: YES by geometry.
- Pneumatic latch and pusher hardware along the split seams (50.66 m for two seams plus base ring, DERIVED) and base ring. Canister retention and release hardware mass: **UNKNOWN**.
- Whether the nose holds other hardware: **UNKNOWN** (pin-down note).
- **Wing mass (Item 2):** 331 kg/wing (published roll-out solar-array wing mass), 0.662 t for 2 wings (PUBLISHED). The ~600 kg/wing secondary-source figure is a sensitivity only (§2.4).
- **Mount hardware mass (Item 1):** +0.250 t central (band 0.15–0.35 t, ASSUMED), booked in the ZBO roll-out solar array dry mass (§2.4).


---

### 3.7 Booster Station: superseded Pass 4 clock-302° port record (historical)

The Pass 4 clock-302° single-line port layout, with aft and forward fuel-exchange stations at 8 m and 38 m, is **superseded** by the leeward 180° layout in §3.8. Earlier wording called the docking hardware "drogues". That wording is superseded. The current docking hardware is four male tapered docking / locating pins (§3.8).

Carried forward from that record:
- LOX and LCH4 QD couplers are bare machined metal, told apart by machined keying geometry only. Colour coding is not used.
- LOX coupler: round body, recessed bore step, hexagonal keying collar.
- LCH4 coupler: round body, raised centre boss, round collar with two opposed alignment-pin lugs.
- Coupler type: pressure-balanced QD.
- Two roll-out solar-array wings, 19.4 m deployed length × 3.1 m stowed width (PUBLISHED), stowed in the nose bay.
- 23 sea-level Raptor 3 engines. No grid fins.

### 3.8 Booster Station: leeward 180° propellant and docking layout (Rev 1.6, not locked)

Sources: the Rev 1.5 leeward 180° layout, carried into Rev 1.6. The Rev 1.6 schematic sheets S1–S6 are listed in §16. Supersedes the §3.7 Pass 4 clock-302° single-line layout.

**Outer side chines (Booster Station only):**
- Booster Station carries the **two outer side chines only, at 75° and 255°** (S1, S3).
- **Zero centre downrunners on Booster Station.** The twin 167° / 193° centre downrunners belong on Ship Station, not Booster Station, and are not drawn on any Rev 1.5 Booster Station sheet.
- Outer chine length along the booster: **UNKNOWN**.

**Single split LCH4 / LOX propellant QD plate (S1, S2, S3, S4, S6):**
- One split QD plate, dead-centre leeward at **180°**, **z = 2.6–3.5 m** above the aft skirt; main connectors at **~3.0 m** (S2). *Rev 1.6 station, superseded in this Rev 1.7 draft: see the Rev 1.7 aft station update below.*
- Both couplers are **bare machined metal, keyed by machined geometry only, zero paint / no colour coding** (S2). LOX coupler: hexagonal keying collar, recessed bore step. LCH4 coupler: raised centre boss, two opposed alignment-pin lugs. Coupler type: pressure-balanced QD.
- Which side of the plate carries LCH4 and which carries LOX (left-vs-right assignment): **UNKNOWN**.
- The earlier clock-302° QD stations at 8 m and 38 m are replaced by this single leeward plate (S4 note).

**Four male tapered docking / locating pins (S1, S3):**
- Booster Station carries **four male tapered docking / locating pins**, one at each docking / locating port, around the single split bare-metal keyed LCH4 / LOX QD plate at z = 2.6–3.5 m (Rev 1.6 station; Rev 1.7 draft station **4.5–5.5 m**, see below).
- All four pins point **straight out parallel to 180°** (not radially).
- **Forward pair: 140° and 220°**, **z ≈ 34.5 m** above the aft skirt.
- **Aft pair: 156° and 204°**, **z ≈ 2.55 m** (S2 labels the aft docking housings z 2.2–2.9 m), flanking the 180° QD plate. *Rev 1.6 station, superseded in this Rev 1.7 draft.*

**Rev 1.7 draft aft docking-pin / QD station update (26 Dec 2026, local only, unpublished, not locked):**
- The aft docking-pin pair and the split QD plate move up out of the aft skirt onto the lower barrel, clear of the intact aft skirt (skirt transition at 3.66 m).
- **Split QD plate:** Rev 1.6 **z = 2.6–3.5 m** → Rev 1.7 draft **z = 4.5–5.5 m** above the aft skirt base, dead-centre leeward at 180°.
- **Aft docking-pin pair (156° and 204°):** Rev 1.6 **z ≈ 2.55 m** → Rev 1.7 draft **z ≈ 4.5 m**, at the lower end of the **4.5–5.5 m** aft station.
- **Forward pair (140° and 220°):** unchanged at **z ≈ 34.5 m**.
- The Rev 1.6 schematic sheets S1–S6 in §16 still show the Rev 1.6 stations and are not redrawn in this draft.
- The wider forward spacing (140° / 220°) against the narrower aft spacing (156° / 204°) is observed from public Starship V3 Starbase photographs; the official SpaceX dimension and reason: **UNKNOWN**.

**Carried unchanged into Rev 1.6:**
- **23 sea-level Raptor 3 engines** on the 33-position aft thrust plate, with **10 blanking plates** (S1, S6).
- **Deployable forward solar arrays**, two roll-out wings, **19.4 m** each; solar baseline unchanged by the V3 leeward layout (S5).
- **90 K ZBO cryocoolers, 18 + 2 spare** (S6).
- **Pressure-fed, eclipse / shadow-only transfer, 0.25 m bore**, LOX and LCH4 (S3, S6).
- **No grid fins** (stripped for Booster Station).

**Explicitly UNKNOWN:**
- Tanker supply pressure, Flag B: **UNKNOWN** (S6).
- External pipework / QD routing, supports and lengths: **UNKNOWN** (S3).
- Internal routing from the 180° plate into the tanks, valve positions and line lengths: **UNKNOWN** (S4, S6). S4 shows dashed lines as a schematic only; they are not a fixed pipe route.
- ZBO return route and cooler locations: **UNKNOWN** (S6).
- Solar-array power harness route from the wings to the battery and ZBO plant: **UNKNOWN** (S5).
- Left-vs-right LCH4 / LOX assignment on the split plate: **UNKNOWN** (S2).

**Rev 1.6 schematics (earliest first, using the original sheet times recorded for Rev 1.5; Booster Station only):**

| Order | File time (AEDT) | Sheet | File |
|---|---|---|---|
| 1 | 25 Dec 2026 13:26 | S5 Solar-array wings and power routing | `renders/booster-station/rev1.6/05_booster_station_s5_solar_array_power_routing.png` |
| 2 | 25 Dec 2026 13:34 | S2 Keyed QD plate at 180° leeward | `renders/booster-station/rev1.6/02_booster_station_s2_keyed_qd_plate_180_leeward.png` |
| 3 | 25 Dec 2026 13:35 | S3 External chines and propellant pipework | `renders/booster-station/rev1.6/03_booster_station_s3_external_chines_and_pipework.png` |
| 4 | 25 Dec 2026 13:35 | S6 Propellant transfer flow schematic | `renders/booster-station/rev1.6/06_booster_station_s6_transfer_flow_schematic.png` |
| 5 | 25 Dec 2026 13:35 | S4 Internal propellant transfer pipework | `renders/booster-station/rev1.6/04_booster_station_s4_internal_propellant_pipework.png` |
| 6 | 25 Dec 2026 13:42 | S1 V3 leeward (180°) port alignment | `renders/booster-station/rev1.6/01_booster_station_s1_v3_leeward_port_alignment.png` |

By sheet number the set runs 01_ to 06_. S1 was re-saved at 13:42 after the centre-downrunner removal, so it is last by file time.

---

### 3.9 Booster Station: twin-skinned outer hull (Rev 1.7 draft, not locked)

Live Rev 1.7 baseline: **barrel-only** twin skin, +7.04 t [DERIVED], on the 1,763 m² blanket barrel. The construction below applies to that barrel scope. The earlier full-coverage scope (+8.17 t) is **SUPERSEDED**.

Working local baseline set by Craig Hoenderop on 26 Dec 2026 (voice): leave the internal stringers in place, hold the outer skin on G10 posts, and give the outer skin its own rigidity for ascent. Not locked; not published.

#### 3.9.1 Layer order, inside to outside

1. **Primary cryogenic tank wall**: 304L stainless steel primary tank wall [ASSUMED] (~4 mm, §1.2), with the existing **internal stringers untouched**.
2. **30-layer reflective foil radiation-shield stack**, protected inside the vacuum cavity, threaded over the standoffs. This is the Rev 1.6 30-layer blanket (1,763 m² / 1.32 t, §2.1). The inner shield layers are perforated so the spaces between layers pump down to vacuum on orbit. Required perforation ratio: **UNKNOWN**.
3. **Standalone G10 glass-epoxy M6 standoffs** on a **250 mm** grid (28,208 points), each on a bonded/welded base stud [ASSUMED] on the outer tank skin, which carry the outer skin and keep it thermally separated from the cold tank.
4. **Outermost white-coated 0.40 mm two-way beaded / dimpled 316H stainless steel outer skin** (+8 % developed area). The white coating is required: the study gives an orbit-average outer-skin temperature of **224.5 K** for the white coating with the Booster Station radiator optics, against **360.4 K** for bare 316H, and a bare skin raises the shield-stack leak about **7.1×** (DERIVED).

The outer skin is the ascent protective layer and the warm outer boundary. The radiation-shield stack sits behind it in the cavity.

**Cavity and standoff dimensions, one basis:** cavity depth range **35–50 mm** [ASSUMED, study basis]; Rev 1.7 Schematic 1 is drawn at **42 mm**, inside that range [DERIVED, drawing choice]; G10 M6 standoff post length **40 mm** [ASSUMED hardware mass basis, §2.6]; conductive path used for the 987 W standoff leak **35 mm** [ASSUMED, lower end of the cavity range, §3.10], with a 50 mm path sensitivity of 691 W [DERIVED]. The 40 mm post length and the 35 mm conduction path are separate study inputs and are not reconciled to one dimension in the study: UNKNOWN.

Rev 1.7 Schematic 1 (barrel-only twin-skin cross-section, local only) is embedded in §17.

![Booster Station Rev 1.7 Schematic 1 — Barrel-only twin-skin cross-section](renders/booster-station-rev17/01_booster_station_rev17_twin_skin_cross_section.png)

#### 3.9.2 Outer-skin rigidity for ascent (DERIVED, twin-skin study)

| Item, 250 mm grid | Value | Label |
|---|---|---|
| Panel fundamental frequency, two-way beaded 0.40 mm (+8 %), simply supported | **299 Hz** | DERIVED |
| Flat-panel flutter screening margin at 35 kPa | **71** (below 1.0 fails the flat-panel threshold) | DERIVED |
| Deflection / stress at 5 kPa | **0.22 mm / 54 MPa** | DERIVED |
| Two-way stiffness gain, beaded 0.40 mm (+8 %) | 101× flat sheet; section-modulus gain 11.1× | DERIVED |
| Profile height, beaded 0.40 mm (+8 %) | 4.63 mm, inside the 35–50 mm cavity | DERIVED |
| Curved-panel flutter margin and acoustic fatigue | Not computed | UNKNOWN |

One-way corrugation raises weak-direction stiffness only 1.08–1.15×, because across the corrugations the sheet stays essentially flat. Only two-way beading or dimpling stiffens both directions. Local denting depends on sheet gauge, not beading: plastic dent load about 43 N for 0.40 mm sheet (ASSUMED plastic-plate collapse basis).

#### 3.9.3 Venting without discrete vent valves (DERIVED, twin-skin study)

- Trapped cavity volume: 61.7–88.2 m³ over 1,763 m² (61.7 m³ at 35 mm, 88.2 m³ at 50 mm).
- Required vent area at peak depressurisation 1.5–2.5 kPa/s [ASSUMED, study basis]: **0.0015–0.010 %** open-area ratio (discharge coefficient 0.61, ASSUMED).
- Available seam area, one aft lap per panel, 0.5–1.0 mm gap: 0.021–0.100 % open-area ratio, depending on panel size and which edge faces aft.
- A 0.5–1.0 mm aft lap gap gives **3–14×** the vent area required (source condition: seam ΔP ≤ 0.5 kPa, 2.5 kPa/s, 50 mm cavity). **No discrete vent valves are fitted.**
- Laps must shingle aft, with the forward edge held down, so maximum dynamic pressure cannot ram under a lip.
- A 0.5 mm gap can be bridged by pad cryo-frost, so a **dry nitrogen purge on the pad** is kept. Frost thickness and humidity: **UNKNOWN**.
- Inner shield layers perforated (§3.9.1).

#### 3.9.4 Twin-Skin Options Evaluated and Discarded

| Option | Key result | Why discarded | Label |
|---|---|---|---|
| Flat 0.30 mm 316H outer skin | Frequency 8.7–34.9 Hz on 200–400 mm grids; flutter screening margin **0.07–0.58** (fails on every grid); plastic dent load about **24 N**; skin mass 5.40 t | Fails flutter and handling | DERIVED |
| Flat 0.50 mm 316H | Flutter margin 1.38 at 250 mm, 0.80 at 300 mm; +9.27 t with M6 at 300 mm | FAIL: flutter margin 0.80 at 300 mm is below 1.0; +9.27 t | DERIVED |
| Flat 0.80 mm 316H | Flutter margin 5.6 at 250 mm; skin 14.39 t; +14.66 t with M6 at 300 mm | PASS on flutter (5.6 at 250 mm); discarded on mass, +14.66 t | DERIVED |
| Rigid 100 % inorganic nano-microporous refractory board alone on Booster Station (10.5 / 20 / 30 mm, 400 kg/m³) | Board mass **8.58** / 16.35 / 24.53 t; vacuum leak through the board **97–194 kW** at 10.5 mm (k 0.004–0.008 W/m·K sensitivity), against 2.044 kW for the shield stack | Rejected as Booster Station insulation: 10.5 mm alone leaks far more than the vacuum shield stack and adds 8.58 t | DERIVED |
| Same board as hybrid backing behind the shield stack, 10.5 mm | Shield leak cut only 1.0–2.1 %; +8.58 t board | Not justified thermally | DERIVED |
| External-stringer bays (stringers moved outside, outer skin on the crowns) | Bare stainless crowns **183–627 kW** (white skin); continuous G10 cap strips **129–462 kW** across 3–10 mm caps (5 mm cap alone 151–393 kW); 20 × 20 mm G10 pads 25–74 kW; pin-sized Ø6 mm G10 isolators 0.41–1.51 kW | Bare crowns and continuous caps fail thermally; pin-sized isolators work but give no thermal or mass advantage over standalone standoffs, and moving stringers outside needs a tank redesign (UNKNOWN) | DERIVED; redesign UNKNOWN |
| Stainless Z-clips as the support grid | 0.556 W each bare, 0.497 W each with a 3 mm G10 pad, against 0.0302 W for one G10 M6 standoff; on the 300 mm grid 11,282–12,625 W against 685 W | About **18×** worse thermally than G10 standoffs | DERIVED |
| Sealed double-wall vacuum tank, ring-stiffened | **149–180 t**; unstiffened 675–1,044 t | Unworkable on mass | DERIVED |
| Sealed double-wall vacuum jacket with hollow glass-microsphere fill | **17.7–28.4 t** net of the removed blanket; leak 3.55–13.36 kW; fill crush strength UNKNOWN | **Unverified backup only**, not the baseline | DERIVED; crush strength UNKNOWN |

The rigid nano-microporous refractory board is a solid conduction-type insulation board. It is not multilayer insulation and is not a radiation-shield stack.

**Twin-skin cost bottom line (barrel-only, live baseline):** Gain: the existing 30-layer blanket is held inside a vented vacuum cavity on the 1,763 m² barrel with the internal stringers untouched; full-RSS margin gain none, locked no-RVac configuration FAILS (−3.744 t full-RSS at 23 SL) [DERIVED]. Cost: **+7.04 t** dry [DERIVED]; **+0.70–0.73 kW** nominal heat-leak delta against Rev 1.6 3.044 kW [DERIVED]; **~5 extra coolers** (18 + 2 spare scales to about 23 + 2, not re-sized) [DERIVED]. Currency: **UNKNOWN**. Net: **FAIL** on full-RSS with RVacs dropped as locked [DERIVED].

### 3.10 Booster Station: twin-skin heat leak and boil-off budget (Rev 1.7 draft, not locked)

**SUPERSEDED:** this section is the earlier full-coverage budget (2,044 m², 4.031 kW). It is kept as the record. The live barrel-only budget is §3.11 (3.743–3.775 kW nominal).

White outer skin, G10 M6 standoffs at 250 mm, 35 mm conduction path [ASSUMED, lower end of the 35–50 mm cavity range]. Boil-off increments use the study's latent-equivalent conversion (284,695 J/kg, DERIVED from 3.044 kW → 0.9238 t/day).

| Heat-leak term | Rev 1.6 | Rev 1.7 draft with twin skin | Label |
|---|---|---|---|
| Radiation-shield stack, 2,044 m² × 1.0 W/m² | 2,044 W | 2,044 W (stack kept, white outer boundary) | ASSUMED flux (published Rev 1.6 §3.2) |
| Attachments and plumbing | 1,000 W | 1,000 W | ASSUMED (published Rev 1.6 §3.2) |
| G10 M6 standoff conduction, 250 mm grid, 32,704 points, 0.0302 W each | — | **987 W** (0.99 kW) | DERIVED |
| **Total heat leak** | **3,044 W (3.044 kW)** | **4,031 W (4.031 kW)**, 1.32× Rev 1.6 | DERIVED |
| Leak-and-latent-heat boil-off | 0.9238 t/day | **1.223 t/day** | DERIVED |
| Booked passive boil-off | 0.89 t/day | Not re-derived for the twin skin | DERIVED (published Rev 1.6 §3.3); which rate to book UNKNOWN |

Sensitivity: a 50 mm conduction path lowers the standoff leak to 691 W (DERIVED). The Rev 1.6 cryocooler sizing (3.044 kW, 18 + 2 spare) is kept as published and is **not** re-sized for 4.031 kW in this draft; the effect on cooler count, power, radiator and battery is **UNKNOWN** until re-sized.

---

### 3.11 Booster Station: barrel-only twin-skin heat leak and forward methane dome (Rev 1.7 draft, local thermal check, not locked)

Local thermal check, 26 Dec 2026. The 3.743–3.815 kW figures come from the local barrel-only thermal review of 26 Dec 2026 [DERIVED]; the standalone calc sheet is archived at `calcs/Booster_Station_Rev1.7_S3.11_barrel_only_thermal_calc_sheet_ARCHIVED.md` (local, archived 26 Dec 2026; no separate calculation script was found on disk, so the archive records the reviewed results and arithmetic cross-checks). Barrel-only scope (live baseline): twin skin on the 1,763 m² cryogenic tank barrel; the forward end, remaining leak-basis area (2,044 − 1,763 m², comprising 196.9 m² nose + 56.5 m² barrel (66–68 m) + ~28 m² unreconciled leak-basis area, UNKNOWN), is left without an outer skin. Figures DERIVED unless labelled.

- **Bare forward methane dome inside the bare nose cone: FAIL.** The derived leak into an uninsulated forward dome is 2.87–7.42 kW, or 0.49–1.26 t/day of methane alone.
- **Mandatory:** an **internal 30-layer reflective foil MLI blanket on the dry interior face of the forward methane dome**. Mass **0.06–0.10 t** with fasteners. Leak **64–80 W** nominal, **96–120 W** at the bare-nose (1.5 W/m² hot-nose) sensitivity.
- **Total steady-state orbital heat leak**, barrel-only twin skin plus internal forward-dome and aft-dome blankets: **3.743–3.775 kW** nominal; **3.815 kW** bare-nose sensitivity. Passive boil-off **1.136–1.146 t/day** nominal, **1.158 t/day** at the bare-nose sensitivity (span 1.136–1.158 t/day).
- This total is 216–288 W lower than the full-coverage figure of 4.031 kW in §3.10, which is SUPERSEDED and kept as the record.
- **Aft-dome internal blanket mass: UNKNOWN.** Only the forward methane dome blanket mass (0.06–0.10 t) is booked so far; the aft-dome blanket is counted in the thermal total but its mass is not booked.
- **ZBO cooler scaling flag:** the Rev 1.6 plant, **18 + 2** spare, was sized for 3.044 kW. It is 0.70–0.77 kW short of 3.74–3.82 kW. A linear scale gives about **23 + 2** coolers. Not re-sized; cooler count, power, radiator and battery stay **UNKNOWN** until re-sized.
- The 0.06–0.10 t forward-dome blanket is **not** included in the §2.7 dry masses.
- Currency cost: **UNKNOWN**.
- Heat-leak delta against Rev 1.6 3.044 kW: **+0.70–0.73 kW** nominal [DERIVED].

### 3.12 Booster Station: 10-year thermal plant, coating mass, dome MLI and 10-year hardware (26 Dec 2026, local, unpublished)

**Scope.** This subsection records the later 26 Dec 2026 local studies that size the zero-boil-off plant for the 10-year clean-coating leak and book the previously unbooked coating, fastener, dome-blanket, compressor-mount and battery-cycle-life items. All figures are local, unpublished and not locked.

#### 3.12.1 Coating mass and LEO degradation (coating study, DERIVED)
- The inorganic zinc-oxide potassium-silicate white thermal coating and the stainless lap-seam fasteners are booked in §2.6 at **+0.607 t** nominal and **+1.139 t** conservative (coating plus stainless fasteners).
- Flown inorganic white coatings start at solar absorptance about **0.14–0.16** and infrared emittance about **0.91**, not the Rev 1.6 **0.12 / 0.79** assumption. The two differences nearly cancel, so the outer skin runs only about **2 K** warmer than the 224.5 K anchor at beginning of life.
- Clean-coating heat-leak creep, sunlit-conservative upper dome bound: **3.935 kW** at 5 yr and **4.002 kW** at 10 yr. The 10-yr clean-coating creep from BOL is **+0.135 kW**.
- Silicone contamination control requirement: if silicone contamination lands on the coating, the contaminated-case leak rises to **4.749 kW** at 5 yr and **5.123 kW** at 10 yr, a creep of **+1.18 kW** from the contaminated BOL. Contamination control is the coating risk that matters for the 10-year plant.

#### 3.12.2 Rev 1.6 cooler stack catch
- The Rev 1.6 **18 + 2** cooler stack (3,060 W running) **FAILS** to hold zero boil-off at beginning of life on the barrel-only twin skin, because the barrel-only leak is already **3.743–3.775 kW** and the coated-skin 10-yr clean leak is **4.002 kW**. The shortfall exists before any coating degradation.
- The Rev 1.6 plant is undersized at BOL: even 20 all-in (3,400 W) is below the booked baseline, and the 18 running plant is short by 683–715 W.

#### 3.12.3 10-year ZBO sizing
- Sizing for the 10-year clean-coating leak of **4.002 kW** needs **24 running** 170 W units; with 4 spares that is **24 + 4** installed, which is the 10-year spare preference from the binomial reliability check.
- Radiator band grows to **194.52 m²** (6.88 m axial) and still fits the 12 m band zone: **PASS**.
- Twin 19.4 m solar wings **FAIL** to power the re-sized 24-cooler plant at 10 yr in every degradation case; each wing must grow to **22.2–27.2 m**, or a third wing must be added.

#### 3.12.4 Radiator fault tolerance (Option 3)
- Adopt **Option 3: independent sealed heat-pipe radiator panels** (100–200 sealed pipes) bonded to an armoured dual condenser manifold tucked behind the 0.40 mm 316H twin skin.
- One MMOD hit loses only **0.5–1.0%** of radiator area, with zero main-loop fluid loss and zero active valves.
- Coupled large pumped loops lose **33.3–50%** of rejection per hit and are rejected as a single-point failure risk over 10 years.
- Option 3 mass: **+0.510 t** nominal (bracket +0.274 to +0.753 t), DERIVED.

#### 3.12.5 Extended solar wings
- The twin wings grow to **24.79 m** nominal / **27.23 m** conservative for the 10-year booked-rate and 3 %/yr cases, or a third 19.4 m wing is added as the alternate.
- Added array mass for the extended twins: **+0.184 t** nominal / **+0.267 t** conservative. A third wing adds **+0.331 t** plus UNKNOWN mount hardware.

#### 3.12.6 Dome MLI placement and plant preference (cross-reference to §2.9)
- **30-layer aluminized MLI on the forward and aft tank domes only**, with an **inorganic white-coated woven-glass outer cover** on the space-facing side, and **zero MLI on the jettisoned nose cone** (zero insulation on the inside of the jettisoned nose-cone fairing) (§2.9).
- The **24 + 4 × 170 W** count above is the published upper bound carried for the 10-year plant. The preferred 10-year plant is the consolidated **4 + 1 × 1 kW** reverse-turbo-Brayton set on the 9 m forward bulkhead deck, with ORU provision; the alternate is **2 + 1 × 2 kW** (§2.9). Local draft only, not locked.

---

## 4. Bare Booster baseline

The reference case in this paper is the stripped Super Heavy with the 30-layer MLI blanket and zero cryocoolers, not a bare-steel booster.

| Reference item | Value | Label |
|---|---|---|
| Passive boil-off with MLI, zero cryocoolers | 0.89 t/day | DERIVED |
| MLI blanket | 1,763 m² / 1.32 t | DERIVED |
| Passive dry mass, 21-engine basis, watch item not reversed | 224.3 t (224.0–224.5 t) | DERIVED |
| Passive dry mass, 23 engines, +4.8 t reversed, −0.110 t blanking-plate credit | 232.430 t | DERIVED |
| Bare-steel boil-off of this booster, with no MLI | UNKNOWN | UNKNOWN |

The primary working baseline remains MLI plus active cryocoolers (§3.4).

## 5. Fill counts

No fill schedule is locked.

| Item | Value | Label |
|---|---|---|
| Full Booster Station load | 3,650 t | PUBLISHED |
| Tanker delivery | 100 t per flight | ASSUMED |
| Net delivered per tanker | 94.81 t for a 100 t offload | DERIVED |
| Tanker count, nominal | 37 (3,650 ÷ 100 = 36.5, rounded up) | DERIVED |
| Tanker count with fill boil-off or net delivery | 38 at 2-day cadence; 39 at 6-day cadence; 3,650 ÷ 94.81 = 38.50, rounded up to 39 | DERIVED |
| Cadence to fill inside 31 days | one tanker every 0.795–0.838 days (19.1–20.1 h) | DERIVED |
| Fill duration at 1 tanker per week | 37–39 weeks (about 8.5–9.0 months) | DERIVED |
| Effect of the eclipse / shadow-only transfer rule on achievable cadence | UNKNOWN | UNKNOWN |

## 6. Cost

### 6.1 Booster Station: orbit-fuel value basis

US$90.0M per launch (PUBLISHED). Value per tonne delivered: $900,000 (15 tankers), $960,000 (16), $1,020,000 (17) (DERIVED, n × $90.0M ÷ 1,500 t, the Ship Station fill benchmark used by file 06 Rev 1.2 §5). Scenario C: $36,000 / $38,400 / $40,800 per tonne (DERIVED from ASSUMED $3.6M/hit).

- Booster Station's own delivered per-litre price: **UNKNOWN / GAP** (Addendum Rev 1.0 §A1.1). The addendum holds Ship Station benchmark figures only.

### 6.2 Booster Station: orbit-fuel payback of MLI + active cryocoolers

| Item | 15 tankers | 16 tankers | 17 tankers | Label |
|---|---|---|---|---|
| Passive loss at 0.89 t/day, US$90.0M/launch | $801,000/day | $854,400/day | $907,800/day | DERIVED |
| Passive loss at 0.89 t/day, Scenario C | $32,040/day | $34,176/day | $36,312/day | DERIVED from ASSUMED |
| Value of central ZBO mass 4.276 t (payback 4.80 days) | $3,848,308 | $4,104,862 | $4,361,416 | DERIVED |
| 5-year propellant kept, 1,624.25 t | $1,461.825M | $1,559.280M | $1,656.735M | DERIVED |

ZBO hardware purchase cost: **UNKNOWN**, not included.

### 6.3 Booster Station: 31-day provisional savings, and 6-month sensitivity

| Window | Saved (t) | US$90.0M/launch, 15–17 tankers | Scenario C, 15–17 tankers |
|---|---|---|---|
| **31 days (provisional baseline)** | **27.59** | **US$24.831M–$28.142M** | **US$0.993M–$1.126M** |
| 180 days (unproven sensitivity) | 160.2 | US$144.18M–$163.404M | US$5.767M–$6.536M |

| Hardware basis | Mass (t) | Payback (days) | 31-day mass leverage |
|---|---|---|---|
| ZBO only, N+2, model array | 4.276 | 4.80 | 6.45× |
| Full added, N+2, Case R | 5.669 | 6.37 | 4.87× |
| Full added, N+1, Case R | 5.584 | 6.27 | 4.94× |
| Full added, N+2, Case C | 5.771 | 6.48 | 4.78× |

---

## 7. Propellant transfer

Transfer is pressure-fed. There are no electric pumps on the station. The drive is tanker pressure. The locked rule of 1 Dec 2026 is strict eclipse / shadow-only operation: settle, chill and flow all happen inside Earth's shadow. The lit side is battery recharge, with no thrusting.

| Item | Value | Label |
|---|---|---|
| Transfer method | Pressure-fed, eclipse / shadow-only | Locked 1 Dec 2026 |
| Line bore | 0.25 m, LOX and LCH4 | Working baseline, not locked |
| Interface | Both couplers on the single split bare-metal keyed LCH4 / LOX QD plate, dead-centre leeward at 180°, z = 4.5–5.5 m above the aft skirt base (Rev 1.7 draft; Rev 1.6 station z = 2.6–3.5 m superseded, §3.8) | Rev 1.7 draft, local, not locked |
| Docking | Four male tapered docking / locating pins, parallel to 180° | Rev 1.6 wording |
| Tanker supply pressure, Flag B | UNKNOWN | UNKNOWN |
| External pipework routing, supports and lengths | UNKNOWN | UNKNOWN |
| Internal routing from the 180° plate | UNKNOWN | UNKNOWN |
| Transfer duration on the 0.25 m lines | UNKNOWN | UNKNOWN |

The 1 Dec 2026 flow times were computed on a 0.20 m line and are not used as 0.25 m transfer times.

## 8. Uncertainties

### 8.1 Booster Station ZBO open items (carried from Option A Paper Rev 1.1 and file 06 Rev 1.2)
1. Which cooler basis to carry as central: **UNKNOWN / not decided**.
2. Array packaging for ~49–96 kW BOL with side wings dropped: **WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop)**: deployable nose-cone stowage (§3.6).
3. 0.89 t/day booked vs 0.924 t/day leak-derived: **UNKNOWN / not decided**.
4. Orbit closure with the +4.8 t dry-mass reversal: **RESOLVED (Rev 1.3)**. With the watch item reversed, 23 sea-level Raptor 3 engines and the Option B −0.110 t blanking-plate credit, all four cases close under full RSS: ZBO station-heritage battery +2.836 t, ZBO station-heritage battery engine-only +3.215 t, Passive +6.854 t, ZBO roll-out solar array +2.787 t (§2.5).
5. Later-flight delivery and installation of coolers, array and battery: feasibility **UNKNOWN**.
6. roll-out solar array wing dimensions: deployed length 19.4 m and stowed width 3.1 m PUBLISHED (roll-out solar-array supplier data sheet v1, 10-2-2025). Exact stowed roll diameter: **UNKNOWN** (~0.64 m canister, ASSUMED).
7. Station attitude on orbit and hull-wrap mass / delivered power: **UNKNOWN**.
8. Effect of array cells or radiator band on MLI performance: **UNKNOWN**.
9. ZBO hardware purchase cost: **UNKNOWN**.
10. Flag B, tanker supply pressure (Schematics Rev 1.2): still open.
11. Booster Station's own delivered per-litre orbit-fuel price: **UNKNOWN / GAP**.

### 8.2 Booster Station: open items added in Rev 1.2
1. Runtime beyond 31 days on the flight-class 90 K high-capacity cooler: **UNKNOWN**.
2. Flight-unit zero-g run: **UNKNOWN**.
3. Multi-unit BAC manifold and zero-g integration at 3.044 kW: **UNKNOWN**.
4. On-orbit cooler swap-out / replacement: **UNKNOWN**, not designed in.
5. Tanker cadence achievable against the 31-day window (0.795–0.838 days/tanker needed): **UNKNOWN**.
6. Effect of the all-in-shadow transfer rule on fill cadence: **UNKNOWN**.
7. Solar array mounting: docked Power Module, later-flight wings, or hull wrap: **WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop)**: deployable nose-cone stowage (§3.6).
8. Whether housekeeping stays on its own ring or moves onto the ZBO wings: **UNKNOWN**.
9. Mast / mount mass for the wings: **BOOKED (Rev 1.3)**: +0.250 t central (band 0.15–0.35 t, ASSUMED) in the ZBO roll-out solar array dry mass, 237.029 t (§2.4). Component masses of hull brackets, locks, harness and drive electronics remain **UNKNOWN** inside that estimate.
10. roll-out solar array wing mass: **DECIDED (Rev 1.3)**: hold 331 kg/wing (published roll-out solar-array wing mass) (0.662 t for 2 wings, PUBLISHED); the ~600 kg/wing secondary-source figure (REPORTED) kept as a sensitivity only.
11. Revision numbering against Option A Paper Rev 1.1: **DECIDED (24 Dec 2026, Craig Hoenderop)** — numbered Booster Station Paper Rev 1.2 and pushed to `Craignut/starship-station`.

### 8.3 Booster Station: items resolved and added in Rev 1.3
1. 21-engine full-RSS closure shortfall with the +4.8 t watch item reversed (historical 21-engine ZBO station-heritage battery −1.144 t): **RESOLVED (Rev 1.3)** by the 23-engine baseline, ZBO station-heritage battery +2.836 t full RSS.
2. 23-engine thrust-plate layout: **RESOLVED (Rev 1.3)**: Option A outer-ring layout, 3 centre + 10 inner + 10 outer, alternating 36° spacing on the 20-position outer ring.
3. Blanking-plate mass change from 12 to 10 plates: **RESOLVED (Rev 1.3)**: Option B credit −0.110 t (2 × 55 kg per plate mid) booked in the final rerun dry masses.
4. Zero-margin propellant sensitivity excludes tank-stretch / ullage dry-mass change; tank capacity for a reduced load not assessed: carried as a sensitivity limit only (§2.5).
5. Nose-cone clamshell / opening mechanism and internal nose-bay layout for the roll-out solar array wings: **WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop)**: reference medium-lift vehicle pneumatic latch + pusher baseline; working internal nose-bay layout (ASSUMED, §3.6). Separation-mechanism mass and fairing recovery-kit mass: SpaceX holds these values; this study does not have them. Not booked in the dry-mass ledger, so no value or band is given. Deployment: **suborbital jettison during ascent for fairing recovery** (decision 24 Dec 2026, Craig Hoenderop), timed to reference medium-lift vehicle's separation criterion (<1,135 W/m² free-molecular aero-thermal heating); post-LEO hinged retention dropped. Jettison heating-rate / crossing values: SpaceX holds these values; this study does not have them; reference medium-lift vehicle fairing separation basics are held as the datum; no further investigation or staged-jettison rerun. Post-jettison canister thermal/plume environment: **UNKNOWN**. Detailed CAD still open.
6. ZBO roll-out solar array closure with the +0.250 t mount hardware booked (237.029 t, ~+2.537 t full RSS): DERIVED 1:1 mass-margin approximation only; exact 3-D rerun at this dry mass **not yet run**.
7. Exact stowed roll diameter of the roll-out solar array wings: **UNKNOWN**.

---

## 9. Methods and labels

### 9.1 Labels
Every number carries one tag. **PUBLISHED**: taken from a cited primary public source. **REPORTED**: taken from a secondary, independent or unverified public report. **DERIVED**: computed from labelled inputs. **ASSUMED**: a stated assumption, not a source value. **UNKNOWN**: not known, not sourced or not decided. **ASSUMED** in Booster Station sources is a stated engineering assumption. Figures are exact as computed.

Verification: the Booster Station active-cooling verification script, results `booster_station_active_cooling_rev1.0_results.json`. Model functions copied unchanged from `06_booster_zbo_closeout_rev1.2.py` and `ship_station_housekeeping_ascent.py`. The script reproduces file 06 Rev 1.2 exactly: 3.044 kW, 20.484 kWe, 18 / 20 units, 48.978 kW BOL, 51.814 kWh, 147.974 m², 4.276 t, 4.80 days, 228.566 t.

Rev 1.3 ascent and orbit-closure figures: the Rev 1.3 orbit-closure results record (final rerun with the Option B credit; the 23-engine 3-D ascent and orbit-closure rerun). The 21-engine historical comparison figures in §2.5 are from the earlier orbit-closure sweep results record.

Solar-array items: the 24 Dec 2026 solar-array pin-down note.

Nose-cone opening mechanism: reference medium-lift vehicle fairing mechanics from the reference medium-lift vehicle user's guide (April 2020); scaling and sources in the 24 Dec 2026 nose-cone fairing baseline note. The separation-mechanism mass, fairing recovery-kit mass and jettison heating-rate / crossing values: SpaceX holds these values; this study does not have them. They are not booked in the dry-mass ledger. Nose-cone deployment decision (24 Dec 2026, Craig Hoenderop): suborbital jettison during ascent for fairing recovery. The Booster Station states at T+195 s and T+222 s are a DERIVED in-memory replay of the saved Rev 1.3 ZBO roll-out solar array steering solution (the saved Rev 1.3 steering solution) in `ascent3d.py`; the model has no heating calculation. Jettison heating-rate / crossing values: SpaceX holds these values; this study does not have them; reference medium-lift vehicle fairing separation basics are held as the datum; no further investigation or staged-jettison rerun. The booked-mount ZBO roll-out solar array margins are DERIVED 1:1 mass-margin approximations from the JSON ZBO roll-out solar array margin (+2.787 t at 236.779 t), not JSON rerun results.

---

## 10. Sources and revision history

### 10.1 Sources
- Booster Station Option A paper, 1 Dec 2026 (GitHub Craignut/starship-papers) (text of the 1 Dec 2026 PDF; GitHub Craignut/starship-papers).
- Booster Station Option A Schematics Rev 1.1, 6 Dec 2026 (GitHub Craignut/starship-papers) (MLI 1,763 m² / 1.32 t; 2,044 m² leak basis).
- Booster Station Option A Paper Rev 1.1, 22 Dec 2026 (22 Dec 2026, local).
- Booster Station zero-boil-off cryocooler sizing, file 06 Rev 1.2 and `06_booster_zbo_closeout_rev1.2_results.json`.
- Booster Station zero-boil-off cryocooler sizing, file 06 Rev 1.0 (internal Rev 1.1).
- zero-fuel evaporation closure and packaging, file 07 Rev 1.0, `08_ZBO_Solar_Array_Packaging_Trade_Rev1.0.md`.
- passive boil-off daily costing, file 02 Rev 1.2; bare-ship versus MLI fill comparison, file 04 Rev 1.1 (38 / 39 visits).
- Booster Station orbital propellant price and refill cost addendum Rev 1.0.
- Ship Station Paper Draft Rev 1.2 (structure and method only).
- Ship Station housekeeping and ascent check Rev 1.0 (housekeeping method).
- the Rev 1.3 orbit-closure results record (Rev 1.3 closure source: final 23-engine ascent and orbit-closure rerun with the +4.8 t watch item reversed, the Option B −0.110 t blanking-plate credit and the Option A outer-ring layout; the 23-engine 3-D ascent and orbit-closure rerun).
- the earlier orbit-closure sweep results record (earlier 23-engine sweep without the Option B credit, and 21-engine historical comparison; the 23-engine 3-D ascent and orbit-closure rerun).
- Booster Station Paper Draft Rev 1.2 (earlier revision, unchanged).
- the 24 Dec 2026 solar-array pin-down note (Rev 1.3: solar-array pin-down of wing mass, mount hardware mass and carriage path).
- SpaceX, reference medium-lift vehicle user's guide, April 2020 (fairing 5.2 m × 13.2 m; mechanical latches along the vertical seam, high-pressure helium latch release, four pneumatic pushers; fairing deploy T+195 s LEO / T+222 s GTO sample timelines).
- Wikipedia, "reference medium-lift vehicle", citing a secondary launch-vehicle reference (fairing approximately 1,900 kg, REPORTED).
- Published fairing-separation supplier papers, EUCASS 2019-745 and EUCASS 2023-395, low-shock payload-fairing separation systems (no hardware mass given).
- the 24 Dec 2026 nose-cone fairing baseline note (research and scaling note).

### 10.2 Revision history
- 1 Dec 2026: Booster Station Option A paper, first issue (PDF), passive, zero cryocoolers.
- 22 Dec 2026: Option A Paper Rev 1.1 (local), MLI + active cryocoolers working baseline.
- 24 Dec 2026: Booster Station Active Cooling Paper Draft Rev 1.2 (`Craignut/starship-station`). Parallel to Ship Station Rev 1.3; 31-day conservative demonstrated floor (not a replacement schedule); 6-month unproven sensitivity; fill-cadence caveat; N+2; replacement and array mounting UNKNOWN. No PDF.
- **24 Dec 2026: Booster Station Active Cooling Paper Draft Rev 1.3 (published to `Craignut/starship-station`).** Engine configuration moved from 21 to 23 sea-level Raptor 3 (10 of 33 positions blanked instead of 12; zero vacuum Raptors; sea-level Raptor 3s fly the entire mission including Hohmann circularisation). §2.2 +4.8 t watch item reversed (−1.80 t methane wall cut and −3.00 t slow-fill vaporiser credit back in dry mass). 23-engine 3-D ascent and orbit-closure rerun by the 23-engine 3-D ascent and orbit-closure rerun, added (§2.5): all four reversed cases close under full RSS. New §1.4, §2.5 and §8.3. Final rerun with the Option A outer-ring layout (3 centre + 10 inner + 10 outer, alternating 36°) and the Option B blanking-plate credit −0.110 t added from the Rev 1.3 orbit-closure results record: ZBO station-heritage battery 236.696 t dry, +2.836 t full RSS. Three solar-array items added on Craig Hoenderop's approval: 331 kg/wing (published roll-out solar-array wing mass) held (the ~600 kg/wing secondary-source figure sensitivity only); +0.250 t mount hardware booked, ZBO roll-out solar array 237.029 t, ~+2.537 t full RSS by 1:1 approximation; deployable nose-cone stowage set as the carriage path. Nose-cone opening mechanism baseline set to reference medium-lift vehicle pneumatic latch + pusher mechanics; separation-mechanism mass, fairing recovery-kit mass and jettison heating-rate / crossing values: SpaceX holds these values; this study does not have them; unbooked. Nose-cone deployment decided: suborbital jettison during ascent for fairing recovery; post-LEO hinged retention dropped. No PDF.
- **25 Dec 2026: Booster Station Active Cooling Paper Draft Rev 1.4 (historical).** Pass 4 clock-302 single-line fuel-exchange ports, bare-metal keyed LOX / LCH4 QD couplers, solar arrays and Raptor 3 methalox plume recorded in §3.7; chronological Booster Station render index (§13); pipework / QD schematic status and fresh Blender orthographic schematic list (§14); brand and manufacturer names replaced by generic classes. Local only: not published, not pushed to GitHub, not locked, no PDF.
- **25 Dec 2026 (1:52 PM AEDT direction, Craig Hoenderop): Booster Station Active Cooling Paper Draft Rev 1.5 (published to `Craignut/starship-station` with PDF).** Propellant / docking layout moved from the Pass 4 clock-302° single line (aft 8 m and forward 38 m) to the clean Rev 1.5 V3-mimic leeward 180° baseline: two outer side chines only at 75° / 255° (zero centre downrunners on Booster Station), single split LCH4 / LOX QD plate dead-centre leeward at 180° (z = 2.6–3.5 m), and four docking / locating ports (forward 140° / 220° at z ≈ 34.5 m, aft 156° / 204° at z ≈ 2.55 m). New §3.8; §3.7 Pass 4 layout marked superseded. Verified Rev 1.5 schematics S1–S6 referenced in §13 and §14. Rev 1.4 kept unchanged. Not locked.

---

- **25 Dec 2026: Booster Station Rev 1.6.** Corrects published Rev 1.5. Passive boil-off cost set to $10,973/day, $21,945/day and $878/day for Scenarios A, B and C (DERIVED). Tank station volumes set to 2,439 m³ LOX, 1,654 m³ LCH4 and 4,093 m³ combined (DERIVED, 9.0 m OD cylinder, domes excluded). Four male tapered docking / locating pins stated. Radiator rejection basis 165.2 W/m² net at 288 K stated, with the sun, albedo and Earth-IR breakdown. SpaceX and NASA restored. Private paths and draft-status wording removed. Sections 4, 5 and 7 closed. Not locked.

- **26 Dec 2026: Booster Station Rev 1.7 draft (LOCAL ONLY, UNPUBLISHED).** Adds the twin-skinned outer hull working local baseline: internal stringers untouched; 30-layer reflective foil radiation-shield stack in the vacuum cavity on standalone G10 M6 standoffs at 250 mm (0.40 t, 0.99 kW); white-coated 0.40 mm two-way beaded / dimpled 316H outer skin (7.77 t); total +8.17 t; 299 Hz, flutter screening margin 71, 0.22 mm at 5 kPa; aft-shingled 0.5–1.0 mm lap seams, no discrete vent valves, dry nitrogen pad purge, perforated inner shield layers. Heat leak 3.044 kW → 4.031 kW. Discarded options recorded in §3.9.4. This full-coverage scope (+8.17 t, 4.031 kW) is SUPERSEDED by the barrel-only baseline. Not published, not locked.

- **26 Dec 2026, about 4:50 PM AEDT: Booster Station Rev 1.7 draft update (LOCAL ONLY, UNPUBLISHED).** Barrel-only twin skin +7.04 t recorded. Single centre Raptor 3 Vacuum staging check added (§2.7): 23 / 24 / 25 / 26 SL + 1 centre RVac PASS on full-RSS; 26 SL + 1 at +36.729 t nominal / +29.237 t full-RSS; 25 and 26 SL + 1 tie on margin within the optimiser scatter of at least ±2.8 t (25 SL + 1 reaches +30.151 t with 40 km forced ignition); 26 SL + 1 is preferred on 4-fold symmetry. 20 SL + 1 drop-3 FAIL at −79.749 t. Flight profiles, early-light overlap handoff, the 4.0 g → 0.46–0.55 g step at sea-level shutoff, sensitivities, aft-puck clearance and the 3 / 6 RVac comparison recorded. Barrel-only thermal check added (§3.11): mandatory internal forward-dome 30-layer blanket, 3.743–3.775 kW nominal, cooler scaling flag about 23 + 2. Two local Rev 1.7 schematics referenced (§13) and embedded (§17). With RVacs DROPPED (locked 29 Nov 2026; lock lifted 26 Dec 2026), the barrel-only twin-skin baseline with no RVac FAILS full-RSS (`23 SL, no RVac`: `−3.744 t` full-RSS). **LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off.** On 26 Dec 2026 (5:51–5:52 PM AEDT), Craig Hoenderop lifted the 29 Nov 2026 RVac drop lock and adopted **26 SL + 1 fixed centre RVac** (**+30.664 t** full-RSS, 4-fold symmetric, zero bell overlap) as the locked Booster Station Rev 1.7 engine baseline. The 29 Nov 2026 decision that dropped RVacs stays on the record as history. Nothing in this draft is published. Not published, not pushed to GitHub, no PDF, not locked.

- **26 Dec 2026, about 5:20 PM AEDT: Booster Station Rev 1.7 draft update (LOCAL ONLY, UNPUBLISHED).** Single centre RVac open-items closeout added (§2.7.7–§2.7.11): locked V3 275 tf vac rerun, 24 / 25 / 26 SL + 1 centre RVac PASS full-RSS at +28.649 / +30.450 / +30.664 t; solver catches reconciled (23 SL, no RVac canonical −3.744 t, FAIL; 23 SL + 3 RVac re-seeded +44.378 t nominal / +28.349 t full-RSS, PASS on trajectory, FAIL on outer-ring geometry); T2 throttle-triggered symmetric staged sea-level shutdown, 0.50 throttle floor FAIL (0.499 nominal, 0.496 worst case), acceleration steps 4.00 → 2.10 → 1.16 → 0.48 g, +31.362 t full-RSS, settling PASS; inner-ring gimbal SF 8.6–20 PASS; centre thrust-puck feed routing; open RCS trim caveat for the fixed-RVac solo burn. "BASELINE LOCKED 26 DEC 2026: 26 SL + 1 FIXED CENTRE RVac (+30.664 t full-RSS); 29 Nov 2026 RVac drop kept as history; LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off" Not published, not pushed to GitHub, no PDF, not locked.

- **26 Dec 2026, about 5:33 PM AEDT: Booster Station Rev 1.7 draft compliance update (LOCAL ONLY, UNPUBLISHED).** Five verified NASA NTRS prior-art citations recorded in opening section; canonical `23 SL, no RVac` full-RSS value (`−3.744 t`, FAIL) standardised outside §2.7.1 reconciliation; RCS misalignment worst case updated to `1.5–14.1 t` (`82 kN` at `35 m` arm; `+30.664 − 14.1 ≈ +16.6 t` still closes); T2 `0.50` throttle floor explicitly recorded as `FAIL` by `0.001–0.004` (`0.499` nom / `0.496` worst case) and moved to still-open items; §12 Ship Station column restored to `1,500 t (REPORTED, Block 2)` with `1,600 t (V3)` noted pending sign-off and `31.32 kW` labelled `(DERIVED)`; both local Blender schematics rebuilt at `5:28 PM AEDT` (Schematic 1 transition area & `ASSUMED` labels aligned; Schematic 2 middle ring redrawn at `r = 2.5 m [ASSUMED]`, zero bell overlap). Not published, not pushed to GitHub, no PDF, not locked.

- **26 Dec 2026, about 5:45 PM AEDT: Booster Station Rev 1.7 draft redundancy study added (LOCAL ONLY, UNPUBLISHED).** New §2.7.12 fixed-centre RVac solo-burn redundancy, in-flight sea-level Raptor relight and onboard decision latency, added at Craig Hoenderop's request: mandatory hot-gas RCS (cold gas up to 33 t at 1.0° misalignment, FAIL); 1 inner gimballed SL at 50% +24.6 t, 2 opposite inner gimballed SL at 50% +21.61 t, full RVac cutout +12.58 t full-RSS remaining (analytical, DERIVED); cold relight ~9–10 s, hot-soaked ~30–45 s ASSUMED; decision latency 1–3 s; coast gravity loss 1.02–12.33 t. Review and acknowledgment by Craig Hoenderop pending. Not published, not pushed to any repository, no PDF, not locked.

- **26 Dec 2026, 5:51–5:52 PM AEDT: Booster Station Rev 1.7 draft baseline lock (LOCAL ONLY, UNPUBLISHED).** Craig Hoenderop lifted the 29 Nov 2026 RVac drop lock and adopted **26 SL + 1 fixed centre RVac** (**+30.664 t** full-RSS at 275 tf, 4-fold symmetric, zero bell overlap) as the locked Rev 1.7 engine baseline. The 29 Nov 2026 decision that dropped RVacs stays on the record as history. §12 Ship Station comparison column locked at **1,600 t (V3)**, with the capacity-dependent cells recomputed (1,248 t / 352 t; tanker count 16 / 17, range 16–18; cadence 1.7–1.9 days; 16–18 weeks; 31-day value US$16.74M–$18.83M and US$0.670M–$0.753M Scenario C; capacity ratio 2.28×). Schematic 2 re-rendered locally to 26 SL + 1. §3.11 thermal calc sheet archived. Local image paths moved inside this draft folder. Local PDF preview built for review. Not published, not pushed to GitHub; final publication sign-off pending.

- **26 Dec 2026, evening: Booster Station Rev 1.7 draft 10-year update (LOCAL ONLY, UNPUBLISHED).** Added §2.7.13 verified 3-DOF check of the §2.7.12 redundancy cases (PASS on margin, full-RSS +14.82 to +26.99 t; cutout-case T2 tail throttle-floor catch open), §2.8 10-year operational-life target and orbital lifetime, §2.9 10-year hardware and closed dry-mass rollup (252.127–255.702 t; +25.68 to +29.25 t full-RSS, 1:1 screening), §2.10 verified 3-DOF 10-year dry-mass and margin table (+27.56 to +30.39 t ascent full-RSS; +12.05 to +15.54 t left after 10-yr moderate-solar RCS station-keeping + RVac EOL deorbit; forward CG shift 0.05–0.23 m, PASS) and §3.12 10-year thermal plant, coating mass, dome MLI and 10-year hardware. Aft docking-pin / QD station moved to 4.5–5.5 m, clear of the intact aft skirt (§3.8). §15A items 2, 7 and 17 marked CLOSED. Approved 6:28 PM AEDT orbital hero re-render added as render 03 (§13, §17). Not published, not pushed to GitHub, not locked.

## 11. Booster Station: working conclusions (Rev 1.3, working baseline, not locked)

1. **Primary working baseline: MLI + active cryocoolers, targeting as close to zero boil-off as is practicable.** Not locked. Passive MLI (0.89 t/day) kept as the reference case.
2. Cancelling the Booster Station's own 3.044 kW leak takes 20.484 kWe (90 K cryocooler), 18 units required; N+2 = 20 installed.
3. ZBO hardware adds 4.276 t (station-heritage, model array); dry mass 224.3 t → 228.566 t; with 2 roll-out solar array 228.649 t (21-engine basis, watch item not reversed; Rev 1.3 dry masses in §2.5).
4. Power: 2 roll-out solar array wings (56.0 kW BOL) cover the plant: **YES**, spare 7.022 kW with housekeeping on its own ring, 3.436 kW if housekeeping moves onto the wings. Carriage path: deployable nose-cone stowage, WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop).
5. Demonstrated floor (not a schedule): 31 days / 744 h provisional conservative floor; coolers are an experiment (may run 6 months, 1 year, or 5 years; anything beyond 31 days is a bonus, no 1-month swap-out implied). 27.59 t saved in the first 31 days, worth US$24.831M–$28.142M (US$90.0M/launch) or US$0.993M–$1.126M (Scenario C). Full added mass repaid in 6.37 days (N+2).
6. Fill: 37–39 tankers for 3,650 t; inside 31 days needs a tanker every 0.795–0.838 days; at 1/week the fill takes 37–39 weeks.
7. 6-month run of the flight-class 90 K unit: **UNKNOWN**. On-orbit cooler replacement: **UNKNOWN**.
8. Rev 1.3: **23 sea-level Raptor 3 engines** (10 of 33 positions blanked, zero vacuum Raptors), liftoff thrust 5,750 tf; Option A outer-ring layout (3 centre + 10 inner + 10 outer, alternating 36°), §2.2 **+4.8 t watch item reversed**, and Option B blanking-plate credit −0.110 t. Primary baseline ZBO station-heritage battery at 236.696 t dry reaches 400 × 400 km with +10.671 t nominal and **+2.836 t** full-RSS propellant margin: **YES, closes**. ZBO station-heritage battery engine-only +3.215 t, Passive +6.854 t, ZBO roll-out solar array +2.787 t full RSS: all **YES**. Zero extra liftoff propellant needed (zero-margin load 3,598.609 t installed).
9. Solar array: 331 kg/wing (published roll-out solar-array wing mass) held (0.662 t for 2 wings); +0.250 t vehicle-side mount hardware booked, ZBO roll-out solar array dry mass 237.029 t, full-RSS margin ~+2.537 t (DERIVED 1:1 approximation; exact JSON rerun at 236.779 t: +2.787 t). Deployable nose-cone stowage inside the 10 m von Kármán nose cone, zero external wing drag on ascent. Nose-cone opening: reference medium-lift vehicle pneumatic latch + pusher baseline, WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop); separation-mechanism mass and fairing recovery-kit mass: SpaceX holds these values; this study does not have them; unbooked in the dry-mass ledger. Deployment: suborbital jettison during ascent for fairing recovery (decision 24 Dec 2026, Craig Hoenderop); reference medium-lift vehicle fairing separation basics held as the datum, no further investigation or staged-jettison rerun.

### 11.1 Booster Station: Rev 1.7 draft conclusion (local only, unpublished, not locked)

1. **With RVacs DROPPED (locked 29 Nov 2026; lock lifted 26 Dec 2026), the barrel-only twin-skin baseline with no RVac FAILS full-RSS (`23 SL, no RVac`: `−3.744 t` full-RSS).** No sea-level engine count from 23 to 27 without an RVac closes full-RSS; the best no-RVac count is 26 SL at −2.260 t (FAIL) [DERIVED].
2. Live twin-skin baseline: barrel-only, +7.04 t [DERIVED], 1,763 m²; heat leak 3.743–3.775 kW nominal, 3.815 kW bare-nose sensitivity [DERIVED]. Full-coverage +8.17 t / 4.031 kW: SUPERSEDED.
3. Single centre RVac option: **adopted and locked as 26 SL + 1 fixed centre RVac** (Craig Hoenderop, 26 Dec 2026, 5:51–5:52 PM AEDT; +30.664 t full-RSS at 275 tf). With the 3 centre sea-level engines relocated, 23, 24, 25 and 26 SL + 1 centre RVac PASS full-RSS [DERIVED]. 25 and 26 SL + 1 tie on margin within the optimiser scatter of at least ±2.8 t (25 SL + 1 reaches +30.151 t with 40 km forced ignition); 26 SL + 1 is preferred on 4-fold symmetry. Drop-3 (20 SL + 1) FAILS at −79.749 t. 23 SL + 3 RVac: reconciled, re-seeded nominal +44.378 t / full-RSS +28.349 t, PASS on trajectory, FAIL on outer-ring geometry (0.423 m bell overlap) (§2.7.8).
4. RVac thrust basis: the Stage 2 / 3b base case used 280 tf [ASSUMED]; the locked V3 baseline is 275 tf vac [PUBLISHED]. Closeout rerun at 275 tf (§2.7.7): 24 / 25 / 26 SL + 1 centre RVac all PASS full-RSS at +28.649 / +30.450 / +30.664 t [DERIVED]; 23 SL + 1 was not rerun at 275 tf.
4a. Closeout: at 275 tf, T2 throttle-triggered symmetric staged sea-level shutdown on 26 SL + 1 gives 0.50 throttle floor FAIL (0.499 nominal, 0.496 worst case), acceleration steps 4.00 → 2.10 → 1.16 → 0.48 g, settling PASS (≥ 0.45 g) and +31.362 t full-RSS, zero margin penalty [DERIVED] (§2.7.9). Inner-ring gimbal authority SF 8.6–20, PASS [DERIVED] (§2.7.10). Open caveat: RCS trim propellant in the ~385 s fixed-RVac solo burn, 0.58–2.30 t (CoG offset) and 1.5–14.1 t (constant 0.5–1.0° thrust misalignment; up to 14.1 t / 82 kN at the 35 m arm; +30.664 − 14.1 ≈ +16.6 t, still closes) [DERIVED from ASSUMED inputs].
5. **LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off.** On 26 Dec 2026 (5:51–5:52 PM AEDT), Craig Hoenderop lifted the 29 Nov 2026 RVac drop lock and adopted **26 SL + 1 fixed centre RVac** (**+30.664 t** full-RSS, 4-fold symmetric, zero bell overlap) as the locked Booster Station Rev 1.7 engine baseline. The 29 Nov 2026 decision that dropped RVacs stays on the record as history. Nothing in this draft is published.

---

## 12. Booster Station vs Ship Station divergence table

Ship Station column: **Ship Station — Orbital Depot Rev 1.4** (published 26 Dec 2026, `Craignut/starship-station`), which supersedes Rev 1.3 (24 Dec 2026). The Ship Station active-cooling paper, **Ship Station — Starship Active Cooling Rev 1.9** (published 26 Dec 2026, `Craignut/Starship-Active-Cooling`), is a separate document and is not the source of this column. Booster Station column: this paper and its verification script.

| Parameter | Booster Station (Rev 1.3) | Ship Station (Orbital Depot Rev 1.4) |
|---|---|---|
| Vehicle | Stripped Super Heavy, 9 m × 78 m, 23 sea-level Raptor 3 (Rev 1.3; Rev 1.7 locked engine baseline 26 SL + 1 fixed centre RVac) | Starship V3 Ship, 1,600 t capacity basis (locked 26 Dec 2026); published Orbital Depot Rev 1.4 labels the vehicle Starship Block 2 Ship, 9 m × 52.1 m |
| Propellant capacity | 3,650 t (PUBLISHED) | **1,600 t (V3)**, locked by Craig Hoenderop 26 Dec 2026 (5:52 PM AEDT); published Orbital Depot Rev 1.4 value 1,500 t (Block 2) kept as history. Booster Station holds 3,650 ÷ 1,600 = **2.28×** the Ship Station V3 capacity (DERIVED) |
| LOX / LCH4 split | 2,846.92 t / 803.08 t (DERIVED, MR 3.545) | 1,248 t / 352 t (DERIVED, 1,600 t at MR 3.545; the Nov 2026 paper's derived split of the 1,600 t). Published Rev 1.4 Block 2 split: 1,170 t / 330 t |
| MLI blanket area / mass | 1,763 m² / 1.32 t | 950 m² / 0.708 t |
| Leak area basis | 2,044 m² | 950 m² |
| Heat leak | 3.044 kW (1,727.7 W LOX + 1,316.3 W LCH4) | 1.95 kW (1,095.8 W LOX + 854.2 W LCH4) |
| Passive boil-off | 0.89 t/day (1,098.6 L/day) | 0.60 t/day (723.0 L/day) |
| Cryocooler input, 90 K cryocooler | 20.484 kWe | 13.099 kWe |
| Coolers N / N+1 / N+2 | 18 / 19 / 20 | 12 / 13 / 14 |
| ZBO array BOL | 48.978 kW | 31.32 kW (DERIVED) |
| ZBO + housekeeping | 21.984 kWe = 52.564 kW BOL | 14.599 kWe = 34.906 kW BOL |
| roll-out solar array wings | 2 (56.0 kW); spare 7.022 kW (ring) / 3.436 kW (wings) | 2 (56.0 kW); spare 21.094 kW |
| Eclipse battery, ZBO | 51.814 kWh | 33.133 kWh |
| Radiator band, ZBO | 147.974 m², 5.234 m full wrap | 94.640 m², 3.347 m full wrap |
| Radiator band with housekeeping | 157.408 m², 5.567 m | 104.074 m², 3.681 m |
| ZBO mass, N+2, station-heritage, model array | 4.276 t | 2.857 t |
| ZBO-only payback | 4.80 days | 4.76 days |
| Full added mass, N+2 | 5.669 t (Case R) / 5.771 t (Case C) | 4.209 t |
| Full added-mass payback, N+2 | 6.37 days (Case R) | 7.01 days |
| Dry mass before / after ZBO | 224.3 t / 228.566 t (21 engines, watch item not reversed); Rev 1.3, 23 engines, +4.8 t reversed, −0.110 t Option B: 232.430 t passive / 236.696 t ZBO station-heritage battery | 161.71 t / 164.567 t |
| 31-day propellant saved | 27.59 t (34,056.6 L) | 18.60 t (22,413 L) |
| 31-day value, US$90.0M/launch | US$24.831M–$28.142M | US$16.74M–$18.83M (DERIVED, 18.60 t × US$900,000–$1,012,500/t, 16–18 tankers over 1,600 t) |
| 31-day value, Scenario C | US$0.993M–$1.126M | US$0.670M–$0.753M (DERIVED, 18.60 t × US$36,000–$40,500/t) |
| 180-day propellant saved (unproven) | 160.2 t | 108.0 t |
| Full-fill tanker count | 37 nominal; 38–39 with fill losses | 16 zero-boil-off; 17 with MLI (0.60 t/day, 2-day and 6-day cadence); 16–18 including the delivered-price case one above the MLI count (DERIVED, 100 t per tanker ASSUMED) |
| Cadence to fill inside 31 days | 1 tanker every 0.795–0.838 days | 1 tanker every 1.7–1.9 days (31 ÷ 18 = 1.722 d to 31 ÷ 16 = 1.938 d) (DERIVED) |
| Fill duration at 1 tanker/week | 37–39 weeks | 16–18 weeks (about 3.7–4.1 months) (DERIVED) |
| Array deployment | Rev 1.3 working baseline: deployable nose-cone stowage (10 m von Kármán nose cone), zero external wing drag on ascent; opening mechanism baseline reference medium-lift vehicle pneumatic latch + pusher; separation-mechanism and recovery-kit masses: SpaceX holds these values; this study does not have them; unbooked; deployment: suborbital jettison during ascent for fairing recovery | Nose-bay mast; rigid aft-hinged mast NO; forward-hinged flip YES by geometry |
| Orbit closure with ZBO | YES, 23 engines, +4.8 t reversed, −0.110 t Option B: +2.836 t full RSS at 236.696 t (historical 21 engines, watch item not reversed: +3.430 t full RSS at 228.566 t) | UNKNOWN, not computed |
| On-orbit cooler replacement | UNKNOWN | UNKNOWN |

**§12 column recheck (Rev 1.7 draft, 26 Dec 2026, 5:52 PM AEDT):** Craig Hoenderop locked the Ship Station comparison column at **1,600 t (V3)**. Capacity-dependent Ship Station cells were recomputed in Python on the 1,600 t basis: LOX / LCH4 split 1,248 t / 352 t (same MR 3.545 as 1,170 t / 330 t); full-fill tanker count 16 with zero boil-off (1,600 ÷ 100) and 17 with MLI at 0.60 t/day on both the 2-day and 6-day cadence, written 16–18 to keep the published convention of one delivered-price case above the MLI count; cadence to fill inside 31 days 31 ÷ 18 = 1.722 days to 31 ÷ 16 = 1.938 days, written 1.7–1.9 days; fill duration at 1 tanker per week 16–18 weeks. The 31-day propellant saved stays 18.60 t (0.60 t/day × 31), which does not depend on capacity; its value uses the 1,600 t delivered price, US$900,000/t (16 tankers) to US$1,012,500/t (18 tankers), giving US$16.74M–$18.83M, and US$36,000–$40,500/t on Scenario C, giving US$0.670M–$0.753M. Booster Station capacity ratio 3,650 ÷ 1,600 = 2.28×. Cells that do not depend on propellant capacity (MLI area, heat leak, passive boil-off, coolers, power, radiator, ZBO mass, payback and dry mass) stay on the published Orbital Depot Rev 1.4 basis and were not recomputed. Published Orbital Depot Rev 1.4 itself still states 1,500 t (Block 2); this column change is local to this unpublished draft.

---

## 13. Booster Station: render and drawing index (chronological, earliest first; Booster Station visuals only)

Order is by document date, earliest first. No Ship Station visual is listed here. Animations are kept off GitHub and are named here only as history.

| # | Date (AEDT) | Visual | Where | Status against the Rev 1.6 180° baseline |
|---|---|---|---|---|
| 1 | 29 Nov 2026 | Booster Station approach renders | Booster Station approach renders, 29 Nov 2026 | Historical |
| 2 | 29 Nov 2026 | Tile 3: QD and damper cutaway, side elevation, fill-time chart | Tile 3 QD and damper drawings, 29 Nov 2026 | Historical; generic slip QD, not bare-metal keyed couplers |
| 3 | 1 Dec 2026 | Booster Station Option A paper, Figure 1 concept view | `Craignut/starship-papers/Booster_Station_Option_A_Paper_1Dec2026.pdf` | Historical (21 engines, passive MLI) |
| 4 | 6 Dec 2026 | Booster Station Option A Schematics Rev 1.0 and Rev 1.1, sheets 1–8 | Rev 1.1 PDF on `Craignut/starship-papers` | Historical; 21 engines; older port stations |
| 5 | 11 Dec 2026 | Booster Station Option A Schematics Rev 1.2, sheets 1–8 | Booster Station Option A Schematics Rev 1.2, 11 Dec 2026 | Historical; 0.25 m lines; older port stations |
| 6 | 24 Dec 2026 10:01 | Booster Station Rev 1.2 solar-array render, pass 1 | Booster Station Rev 1.2 solar-array render, pass 1 | Superseded by pass 3 |
| 7 | 24 Dec 2026 10:30 | Booster Station Rev 1.2 solar-array render, pass 2 | Booster Station Rev 1.2 solar-array render, pass 2 | Superseded by pass 3 |
| 8 | 24 Dec 2026 10:55 | Booster Station Rev 1.2 solar-array render, pass 3 | Booster Station Rev 1.2 solar-array render, pass 3 | Solar-array still; ports at clock 270 |
| 9 | 24 Dec 2026 18:57 | Booster Station Rev 1.3 animation, pass 1 | Kept off GitHub | Superseded |
| 10 | 24 Dec 2026 19:57 | Booster Station Rev 1.3 animation, pass 2 | Kept off GitHub | Superseded; ports at clock 270 |
| 11 | 24 Dec 2026 21:03 | Booster Station Rev 1.3 animation, pass 3 | Kept off GitHub | Bare-metal keyed couplers introduced; ports at clock 270 |
| 12 | 25 Dec 2026 12:15 | Booster Station Pass 4 animation, ports on clock 302 | Kept off GitHub | Clock-302° port layout superseded by the 180° layout |
| 13 | 25 Dec 2026 13:26 | Rev 1.5 schematic S5, solar-array wings and power routing | `renders/booster-station/05_booster_station_s5_solar_array_power_routing.png` | Published Rev 1.5 sheet; Rev 1.6 re-render, 25 Dec 2026 about 8:23 PM AEDT |
| 14 | 25 Dec 2026 13:34 | Rev 1.5 schematic S2, keyed QD plate at 180° leeward | `renders/booster-station/02_booster_station_s2_keyed_qd_plate_180_leeward.png` | Published Rev 1.5 sheet; Rev 1.6 re-render, 25 Dec 2026 about 8:23 PM AEDT |
| 15 | 25 Dec 2026 13:35 | Rev 1.5 schematic S3, external chines and propellant pipework | `renders/booster-station/03_booster_station_s3_external_chines_and_pipework.png` | Published Rev 1.5 sheet; Rev 1.6 re-render, 25 Dec 2026 about 8:23 PM AEDT |
| 16 | 25 Dec 2026 13:35 | Rev 1.5 schematic S6, propellant transfer flow schematic | `renders/booster-station/06_booster_station_s6_transfer_flow_schematic.png` | Published Rev 1.5 sheet; Rev 1.6 re-render, 25 Dec 2026 about 8:23 PM AEDT |
| 17 | 25 Dec 2026 13:35 | Rev 1.5 schematic S4, internal propellant transfer pipework | `renders/booster-station/04_booster_station_s4_internal_propellant_pipework.png` | Published Rev 1.5 sheet; Rev 1.6 re-render, 25 Dec 2026 about 8:23 PM AEDT |
| 18 | 25 Dec 2026 13:42 | Rev 1.5 schematic S1, V3 leeward (180°) port alignment | `renders/booster-station/01_booster_station_s1_v3_leeward_port_alignment.png` | Published Rev 1.5 sheet; Rev 1.6 re-render, 25 Dec 2026 about 8:23 PM AEDT |
| 19 | 26 Dec 2026 15:56 (final composite 17:28) | Rev 1.7 Schematic 1: barrel-only twin-skin cross-section | `renders/booster-station-rev17/01_booster_station_rev17_twin_skin_cross_section.png` | Local only, unpublished; embedded in §17 |
| 20 | 26 Dec 2026 17:56 | Rev 1.7 Schematic 2: centre RVac aft engine bay | `renders/booster-station-rev17/02_booster_station_rev17_centre_rvac_aft_bay.png` | Local only, unpublished; embedded in §17; re-rendered locally about 5:56 PM AEDT, depicts the locked 26 SL + 1 centre RVac |
| 21 | 26 Dec 2026 18:28 | Rev 1.7 Render 3: orbital hero view, aft-looking-forward | `renders/booster-station-rev17/03_booster_station_rev17_hero_rerender.png` | Local only, unpublished; approved hero re-render; embedded in §17 |

The Rev 1.6 sheets are listed and embedded in §16, earliest first. They were re-rendered on 25 Dec 2026 between 8:23 PM and 8:24 PM AEDT. Gallery order stays the original sheet order recorded for Rev 1.5, not the re-render completion order.

## 14. Booster Station: pipework and QD schematics

Older Booster Station schematics (Option A Schematics Rev 1.1 and Rev 1.2, and Tile 3) show the earlier 8 m and 38 m port stations, or a generic slip QD. They do not show the leeward 180° layout.

The forward-skirt solar-ring drawing on those older sheets is superseded as a drawing by the nose-cone-stowed roll-out wings. The existing 0.70 m / 1.57 kW triple-junction housekeeping ring is still booked in Case R (§2.4). Whether that ring stays installed is not a separate decision beyond the Case R / Case C split already shown.

The Rev 1.4 requirement list for clock-302° sheets is superseded by the 180° layout.

Rev 1.6 schematic sheets are deterministic Blender (bpy) orthographic drawings, Booster Station only, with no personal name and with the line "CONCEPT — not SpaceX hardware". They are not locked until Craig Hoenderop signs off. The sheets are embedded in §16.

## 15. Booster Station: Rev 1.6 open items

1. Tanker supply pressure, Flag B: **UNKNOWN**.
2. External pipework / QD routing, supports and lengths: **UNKNOWN**.
3. Internal routing from the 180° split QD plate into the tanks, valve positions and line lengths: **UNKNOWN**.
4. ZBO return route and cooler locations: **UNKNOWN**.
5. Left-vs-right LCH4 / LOX assignment on the split plate: **UNKNOWN**.
6. Official SpaceX dimension and reason for the wider forward (140° / 220°) versus narrower aft (156° / 204°) docking spacing: **UNKNOWN**.
7. Outer side chine length along the booster: **UNKNOWN**.
8. Solar-array power harness route: **UNKNOWN**.
9. Keyed bare-metal QD coupler bore, seals and internal design: **UNKNOWN**.
10. Booked-mount ZBO roll-out solar array at 237.029 t, about +2.537 t full RSS: DERIVED 1:1 mass-margin approximation. Exact 3-D rerun at this dry mass: not run. The margin reaches zero at about 0.254 t of unbooked nose-cone hardware (DERIVED, 1:1).
11. Nose-cone separation-mechanism mass and fairing recovery-kit mass: **UNKNOWN** to this study. Not booked.
12. Heat-leak split in §3.4 still uses the Rev 1.5 stated volume shares. Recompute on the 2,439 m³ / 1,654 m³ station volumes: not done.
13. Two passive boil-off rates remain: 0.89 t/day booked, and 0.9238 t/day from the heat leak. Which to book: **UNKNOWN**.
14. Rev 1.6 schematic sheets S1–S6: re-rendered on 25 Dec 2026 at about 8:23 PM AEDT and embedded in §16. Publication signed off 26 Dec 2026. Not locked.

## 15A. Booster Station: Rev 1.7 draft open items

1. Full-RSS 3-D rerun, barrel-only +7.04 t, 23 SL, no RVac: done. −3.744 t full-RSS, FAIL [DERIVED] (canonical, engine-count sweep, §2.6). With RVacs DROPPED (locked 29 Nov 2026; lock lifted 26 Dec 2026), the barrel-only twin-skin baseline with no RVac FAILS full-RSS (`23 SL, no RVac`: `−3.744 t` full-RSS). The full-coverage +8.17 t scope is SUPERSEDED.
2. **CLOSED (26 Dec 2026, §3.12, §2.9):** thermal re-sizing for the 10-year plant. Cryocooler, power, radiator and battery re-sizing for the barrel-only 3.743–3.775 kW leak (about 23 + 2 by linear scale): superseded by the 10-year sizing. The Rev 1.6 18 + 2 stack fails zero boil-off at beginning of life; the 10-year clean-coating leak is 4.002 kW; preferred plant 4 + 1 × 1 kW consolidated compressors (24 + 4 × 170 W carried as the published upper bound); extended twin solar wings 24.79 m nominal / 27.23 m conservative or a third wing; Option 3 independent sealed heat-pipe radiator panels. Earlier text: The 4.031 kW full-coverage figure is SUPERSEDED.
3. Curved-panel flutter margin and acoustic fatigue of the beaded 0.40 mm skin: **UNKNOWN**.
4. Inner shield-layer perforation ratio: **UNKNOWN**.
5. Pad cryo-frost thickness and humidity, and dry nitrogen purge sizing: **UNKNOWN**.
6. Micrometeoroid / orbital debris ballistic limit of the spaced 0.40 mm outer skin: **UNKNOWN**.
7. **CLOSED (26 Dec 2026, §3.12.1, §2.9) for coating and fastener mass:** white coating plus stainless lap-seam fasteners booked at **+0.607 t** nominal / **+1.139 t** conservative, and included in the closed 10-year dry-mass rollup. Shield perforation mass remains **UNKNOWN**. Earlier text: White-coating, lap-seam fastener and perforation masses: not booked, **UNKNOWN**.
8. Booster Station internal stringer layout (count, pitch, gauge): **UNKNOWN**; not needed for the baseline, since the internal stringers are untouched.
9. Hollow glass-microsphere fill crush strength: **UNKNOWN** (backup only).
10. Rev 1.7 schematics: both local schematics are embedded in §17. After Craig Hoenderop lifted the RVac lock and set 26 SL + 1 fixed centre RVac (26 Dec 2026, 5:51–5:52 PM AEDT), Schematic 2 was re-rendered locally at about 5:56 PM AEDT to depict **26 SL + 1 centre RVac** (16 outer fixed sea-level Raptor 3, 4 outer blanking plates at slots [4, 9, 14, 19], 4-fold symmetric, 27 active engines). It keeps the middle ring at 2.5 m [ASSUMED] and the outer ring at ~4.4 m [ASSUMED (photo-scaled)], and carries the notice "BASELINE LOCKED 26 DEC 2026: 26 SL + 1 FIXED CENTRE RVac (+30.664 t full-RSS); 29 Nov 2026 RVac drop kept as history; LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off". The earlier 24 SL + 1 sheet is kept locally as superseded.
11. **LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off.** On 26 Dec 2026 (5:51–5:52 PM AEDT), Craig Hoenderop lifted the 29 Nov 2026 RVac drop lock and adopted **26 SL + 1 fixed centre RVac** (**+30.664 t** full-RSS, 4-fold symmetric, zero bell overlap) as the locked Booster Station Rev 1.7 engine baseline. The 29 Nov 2026 decision that dropped RVacs stays on the record as history. Nothing in this draft is published.
12. Single centre RVac staging check (§2.7), after closeout: closed — inner-ring gimbal authority during ascent (SF 8.6–20, PASS), propellant settling (PASS, ≥ 0.45 g). Still open — deep sea-level throttle under T2 staged shutdown (Margin PASS at +31.362 t full-RSS, but 0.50 throttle floor FAIL by 0.001–0.004: 0.499 nominal, 0.496 worst case; cases F and T3 meet the 0.50 floor); RVac Isp (380 s) and mass ASSUMED; Raptor 3 minimum throttle UNKNOWN; RCS trim propellant for the ~385 s fixed-RVac solo burn (0.58–2.30 t CoG offset; 1.5–14.1 t constant 0.5–1.0° thrust misalignment, up to 14.1 t / 82 kN at the 35 m arm), alignment tolerance and RCS sizing UNKNOWN; transient slosh / water-hammer UNKNOWN; centre thrust-puck internal V3 dome recess and unlit-bell base heating UNKNOWN.
13. Barrel-only thermal check (§3.11): ZBO cooler re-sizing for 3.74–3.82 kW superseded by the 10-year plant sizing in §3.12 (see item 2, CLOSED). Dome MLI mass booked in §2.9: forward and aft dome 30-layer MLI **+0.140–0.151 t** nominal / **+0.171–0.215 t** conservative [DERIVED], included in the closed 10-year rollup. Standalone thermal calc sheet for the 3.743–3.815 kW figures from the local barrel-only thermal review: archived at `calcs/Booster_Station_Rev1.7_S3.11_barrel_only_thermal_calc_sheet_ARCHIVED.md` (no longer pending).
14. Currency cost of the centre RVac and engine relocation: UNKNOWN.
15. Rerun at the locked V3 baseline 275 tf vac (Stage 2 / 3b base case used 280 tf [ASSUMED]): done for 24 / 25 / 26 SL + 1 centre RVac, all PASS full-RSS at +28.649 / +30.450 / +30.664 t [DERIVED] (§2.7.7). 23 SL + 1 not rerun at 275 tf.
16. 23 SL + 3 RVac: reconciled by re-seed; nominal +44.378 t, RSS stack 16.029 t, full-RSS +28.349 t, PASS on trajectory [DERIVED]; FAIL on outer-ring geometry (0.423 m bell overlap) (§2.7.8).
17. Fixed-centre RVac solo-burn redundancy (§2.7.12): exact Raptor 3 hot-soak turbopump chilldown duration and COPV spin-start gas budget after a `3–5 min` shutdown, **UNKNOWN**. Full 3-DOF trajectory confirmation of the single / dual inner SL Raptor trim and RVac-cutout coast-and-relight cases: **CLOSED** — done in §2.7.13, PASS on margin for every case (3-DOF full-RSS +14.82 to +26.99 t); still open: cutout-case T2 tail throttle 0.434–0.489 below the 0.50 floor for ~4 s, zero-g coast settling and hot-soak relight UNKNOWN. Sign-off on §2.7.13 pending Craig Hoenderop. Review and acknowledgment of §2.7.12 by Craig Hoenderop: pending.
18. 10-year station-keeping plus EOL deorbit from the ascent margin alone (§2.10): CONDITIONAL. PASS nose-first sun-tracking at solar minimum and moderate activity; FAIL if solar maximum holds for 10 years or the station is held broadside at moderate activity, unless the 31.2 t reserves remain usable.
19. 3-DOF rerun at the closed 10-year dry masses 252.127–255.702 t (§2.9): not run; closed cases assessed on 1:1 screening (+25.68 to +29.25 t, PASS).
20. Exact 1–2 kW 90 K flight turbo-Brayton specific power, shield perforation mass, third-wing mount hardware, and axial CG of the empty station: UNKNOWN.
21. Aft docking-pin / QD station moved to 4.5–5.5 m (§3.8): Rev 1.6 schematic sheets S1–S6 not redrawn; internal routing from the moved plate: UNKNOWN.

## 16. Booster Station: Rev 1.6 schematics S1–S6 (chronological, earliest first; Booster Station visuals only)

Listed earliest first by the original sheet order recorded for Rev 1.5 on 25 Dec 2026. The Rev 1.6 re-renders were made on 25 Dec 2026 between 8:23 PM and 8:24 PM AEDT and are embedded below. Not locked.

| Order | Original sheet time (AEDT) | Sheet | Rev 1.6 file |
|---|---|---|---|
| 1 | 25 Dec 2026 13:26 | S5 Solar-array wings and power routing | `renders/booster-station/rev1.6/05_booster_station_s5_solar_array_power_routing.png` |
| 2 | 25 Dec 2026 13:34 | S2 Keyed QD plate at 180° leeward | `renders/booster-station/rev1.6/02_booster_station_s2_keyed_qd_plate_180_leeward.png` |
| 3 | 25 Dec 2026 13:35 | S3 External chines and propellant pipework | `renders/booster-station/rev1.6/03_booster_station_s3_external_chines_and_pipework.png` |
| 4 | 25 Dec 2026 13:35 | S6 Propellant transfer flow schematic | `renders/booster-station/rev1.6/06_booster_station_s6_transfer_flow_schematic.png` |
| 5 | 25 Dec 2026 13:35 | S4 Internal propellant transfer pipework | `renders/booster-station/rev1.6/04_booster_station_s4_internal_propellant_pipework.png` |
| 6 | 25 Dec 2026 13:42 | S1 V3 leeward (180°) port alignment | `renders/booster-station/rev1.6/01_booster_station_s1_v3_leeward_port_alignment.png` |

S3, S6 and S4 share the 13:35 minute. The recorded order inside that minute is S3, then S6, then S4.


### 1 — Booster Station S5: Solar-array wings and power routing
*Original sheet time 25 Dec 2026 13:26 AEDT. Rev 1.6 re-render 25 Dec 2026 20:23 AEDT.*

![Booster Station Rev 1.6 schematic S5 — Solar-array wings and power routing](renders/booster-station/rev1.6/05_booster_station_s5_solar_array_power_routing.png)

### 2 — Booster Station S2: Keyed QD plate at 180° leeward
*Original sheet time 25 Dec 2026 13:34 AEDT. Rev 1.6 re-render 25 Dec 2026 20:23 AEDT.*

![Booster Station Rev 1.6 schematic S2 — Keyed QD plate at 180° leeward](renders/booster-station/rev1.6/02_booster_station_s2_keyed_qd_plate_180_leeward.png)

### 3 — Booster Station S3: External chines and propellant pipework
*Original sheet time 25 Dec 2026 13:35 AEDT. Rev 1.6 re-render 25 Dec 2026 20:23 AEDT.*

![Booster Station Rev 1.6 schematic S3 — External chines and propellant pipework](renders/booster-station/rev1.6/03_booster_station_s3_external_chines_and_pipework.png)

### 4 — Booster Station S6: Propellant transfer flow schematic
*Original sheet time 25 Dec 2026 13:35 AEDT. Rev 1.6 re-render 25 Dec 2026 20:23 AEDT.*

![Booster Station Rev 1.6 schematic S6 — Propellant transfer flow schematic](renders/booster-station/rev1.6/06_booster_station_s6_transfer_flow_schematic.png)

### 5 — Booster Station S4: Internal propellant transfer pipework
*Original sheet time 25 Dec 2026 13:35 AEDT. Rev 1.6 re-render 25 Dec 2026 20:24 AEDT.*

![Booster Station Rev 1.6 schematic S4 — Internal propellant transfer pipework](renders/booster-station/rev1.6/04_booster_station_s4_internal_propellant_pipework.png)

### 6 — Booster Station S1: V3 leeward (180°) port alignment
*Original sheet time 25 Dec 2026 13:42 AEDT. Rev 1.6 re-render 25 Dec 2026 20:23 AEDT.*

![Booster Station Rev 1.6 schematic S1 — V3 leeward (180°) port alignment](renders/booster-station/rev1.6/01_booster_station_s1_v3_leeward_port_alignment.png)

## 17. Booster Station: Rev 1.7 schematics and hero render (chronological, earliest first; Booster Station visuals only)

Booster Station visuals only. No Ship Station visual is used here. The Rev 1.6 schematics S1–S6 in §16 are unchanged. All three renders are local only and unpublished, listed earliest first (01, 02, 03). The sheets carry the label "CONCEPT — not SpaceX hardware" and no personal names.

### 1 — Booster Station Rev 1.7 Schematic 1: Barrel-only twin-skin cross-section
*First written 26 Dec 2026 3:56 PM AEDT; final composite 26 Dec 2026 5:28 PM AEDT.*

![Booster Station Rev 1.7 Schematic 1 — Barrel-only twin-skin cross-section](renders/booster-station-rev17/01_booster_station_rev17_twin_skin_cross_section.png)

Shows the barrel-only scope: 1,763 m² barrel twin skin, forward end left without an outer skin — remaining leak-basis area of 2,044 − 1,763 m², comprising 196.9 m² nose + 56.5 m² barrel (66–68 m) + ~28 m² unreconciled leak-basis area, UNKNOWN — +7.04 t barrel-only mass delta; internal vertical hat-section stringers untouched; 30-layer perforated reflective foil radiation shields in the 35–50 mm vacuum cavity on standalone G10 M6 standoff posts at 250 mm; white-coated 0.40 mm two-way beaded / dimpled 316H outer skin; 0.5–1.0 mm aft-shingled lap seam detail.

### 2 — Booster Station Rev 1.7 Schematic 2: Centre RVac aft engine bay
*First rendered 26 Dec 2026 5:28 PM AEDT; re-rendered locally to the locked 26 SL + 1 centre RVac at about 5:56 PM AEDT, 26 Dec 2026.*

![Booster Station Rev 1.7 Schematic 2 — Centre RVac aft engine bay](renders/booster-station-rev17/02_booster_station_rev17_centre_rvac_aft_bay.png)

Schematic 2 depicts the locked baseline **26 SL + 1 centre RVac**: 1 centre fixed RVac, 10 middle gimballing sea-level Raptor 3 and 16 outer fixed sea-level Raptor 3 (27 active engines), with 4 outer blanking plates at slots [4, 9, 14, 19] (4-fold symmetric). It was re-rendered locally at about 5:56 PM AEDT on 26 Dec 2026, after Craig Hoenderop lifted the 29 Nov 2026 RVac drop lock and set 26 SL + 1 (5:51–5:52 PM AEDT). The earlier 24 SL + 1 sheet (6 outer blanking plates at slots [0, 3, 7, 10, 13, 17]) is kept locally as superseded. The sheet draws the middle ring at 2.5 m [ASSUMED] and the outer ring at ~4.4 m [ASSUMED (photo-scaled)], matching the photo-scaled clearance check in §2.7.4, notes that 4.4 m + 0.65 m puts the bell outer edge at 5.05 m, outside the 4.5 m bare-barrel radius, inside the flared aft skirt / fairing (Ø10.36 m [ASSUMED]), and carries the notice "BASELINE LOCKED 26 DEC 2026: 26 SL + 1 FIXED CENTRE RVac (+30.664 t full-RSS); 29 Nov 2026 RVac drop kept as history; LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off".


### 3 — Booster Station Rev 1.7 Render 3: Orbital hero view, aft-looking-forward
*Approved local hero re-render, 26 Dec 2026, 6:28 PM AEDT.*

![Booster Station Rev 1.7 Render 3 — Orbital hero view, aft-looking-forward](renders/booster-station-rev17/03_booster_station_rev17_hero_rerender.png)

Render 3 is an orbital hero view looking forward from the aft end, above the Earth limb. It shows the aft engine face with the centre RVac, the middle-ring and outer-ring sea-level engines and the blanking plates; the white barrel-only twin-skin shell along the barrel; the bare stainless forward nose cone; the twin deployable solar arrays at the forward end; and the radiator band on the forward barrel. A circular aft-bay inset at lower right repeats the aft engine layout. Callout boxes on the sheet label the aft bay as 26 SL + 1 centre RVac, the barrel-only twin skin (1,763 m², +7.04 t), the 19.4 m solar arrays, the bare nose cone, the 90 K ZBO radiator band and the +30.664 t full-RSS margin. The sheet carries the labels "CONCEPT — not SpaceX hardware" and "Local render — not published", and no personal names. Local only, unpublished.

**LOCAL UNPUBLISHED DRAFT — awaiting final publication sign-off.** On 26 Dec 2026 (5:51–5:52 PM AEDT), Craig Hoenderop lifted the 29 Nov 2026 RVac drop lock and adopted **26 SL + 1 fixed centre RVac** (**+30.664 t** full-RSS, 4-fold symmetric, zero bell overlap) as the locked Booster Station Rev 1.7 engine baseline. The 29 Nov 2026 decision that dropped RVacs stays on the record as history. Nothing in this draft is published.

*Rev 1.7 draft. Local only, unpublished, not locked. No item in this design is locked without Craig Hoenderop's explicit sign-off.*
