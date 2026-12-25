# Booster Station: Active Cooling Paper Draft, Rev 1.5

**Craig Hoenderop** (Craig, engineer) | **Rev 1.5 (25 Dec 2026, AEDT, published to Craignut/starship-station with PDF, on Craig Hoenderop's 25 Dec 2026 voice approval). Not locked.** | Built from Booster Station Active Cooling Paper Draft Rev 1.4 LOCAL DRAFT (25 Dec 2026), which is kept unchanged. | | DRAFT: sections 1–3, 6 and 8–12 written; sections 4, 5 and 7 not yet written

*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

**Revision note (Rev 1.5, 25 Dec 2026, 1:52 PM AEDT direction, Craig Hoenderop).** Published to `Craignut/starship-station` with PDF on Craig Hoenderop's 25 Dec 2026 voice approval ("So the video stays local, everything else, push it."); the Pass 5 video stays local. Not locked. Changes against Rev 1.4:
- **Propellant / docking layout moved from the Pass 4 clock-302° single line (aft 8 m and forward 38 m stations) to the clean Rev 1.5 V3-mimic leeward 180° layout** shown in the six verified Rev 1.5 schematics S1–S6 (new §3.8). §3.7 is kept as the Pass 4 record and is marked superseded for the port layout.
- **Outer side chines only, at 75° and 255°.** Zero centre downrunners on Booster Station; the twin 167° / 193° centre downrunners belong on Ship Station, not Booster Station.
- **Single split LCH4 / LOX propellant QD plate** dead-centre leeward at 180°, z = 2.6–3.5 m, replacing the two clock-302° QD stations at 8 m and 38 m.
- **Four docking / locating ports** pointing straight out parallel to 180°: forward pair 140° / 220° (z ≈ 34.5 m), aft pair 156° / 204° (z ≈ 2.55 m).
- Carried unchanged: 23 sea-level Raptor 3 engines, deployable forward solar arrays (19.4 m wings), 90 K ZBO cryocoolers (18 + 2 spare), pressure-fed shadow-only 0.25 m lines, no grid fins (stripped for Booster Station).
- **Schematics S1–S6 (§13, §14)** now reference the verified Rev 1.5 V3-mimic sheets in `renders/booster-station/`. Booster Station visuals only.
- Open and kept UNKNOWN: tanker supply pressure Flag B, external pipework / QD routing, internal routing from the 180° plate, ZBO return route, left-vs-right LCH4 / LOX assignment.
- No Rev 1.4 engineering number outside the port layout is changed by this draft.

**Revision note (Rev 1.4 LOCAL DRAFT, 25 Dec 2026; historical).** Local draft only, for Craig Hoenderop's review. Nothing is pushed to GitHub and no revision is locked. Changes against Rev 1.3:
- **Pass 4 fuel-exchange port clock: 270 → 302 (single line).** The aft (8 m) and forward (38 m) fuel-exchange ports (QD plates, docking drogues, doublers) are rolled +32° from clock 270 to clock 302, so the aft drogue, QD pedestal and doubler clear the clock-255 side chine / aero-fairing downrunner. Source: Pass 4 scene script and geometry QA file (new §3.7). Not locked.
- **Bare-metal keyed propellant QD couplers.** LOX and LCH4 couplers are bare machined metal, told apart by machined keying geometry only; colour coding removed (new §3.7).
- **Solar arrays.** Rev 1.3 nose-cone stowage, suborbital clamshell jettison and post-LEO roll-out deployment carried unchanged; the Pass 4 scene carries the same solar-array geometry as Pass 3 (new §3.7).
- **Raptor 3 methalox plume.** Pass 3 multi-layer methalox plume carried unchanged into Pass 4 (new §3.7).
- **Render index added (§13),** chronological, earliest first, Booster Station visuals only.
- **Pipework / QD schematic status and fresh schematic list added (§14).**
- **Brand and manufacturer names replaced by generic classes** (zero-brand rule). Vehicle and engine designations and organisation names in source citations are kept and listed for Craig Hoenderop's decision (§15).
- **"Craig Hoenderop's Option B blanking-plate credit" (§2.5) → "Craig Hoenderop's Option B blanking-plate credit"** (formal-record attribution).
- No Rev 1.3 engineering number is changed by this draft.

**Revision note (Rev 1.3, 24 Dec 2026; historical).** Local revision of the Booster Station Active Cooling Paper Draft Rev 1.2, written on Craig Hoenderop's 24 Dec 2026 voice direction "Okay, let's live with that. Pull that together and let's update the paper." after he accepted the 23-engine closure results. Changes:
- **Engine configuration: 21 → 23 sea-level Raptor 3.** The standard 33-position thrust plate now carries 23 sea-level Raptor 3 engines with **10 of 33 positions blanked** (Rev 1.2 and earlier: 21 engines, 12 blanked). **Zero vacuum Raptors.** The sea-level Raptor 3s fly the entire mission, including the Hohmann circularisation burn. Liftoff thrust 23 × 250 tf = **5,750 tf** (DERIVED).
- **Option A outer-ring layout:** 3 centre + 10 inner + 10 outer, the 10 outer engines alternating at 36° spacing on the 20-position outer ring.
- **§2.2 +4.8 t watch item reversed.** The −1.80 t methane wall cut and the −3.00 t slow-fill vaporiser credit are reversed back into dry mass (+1.80 t + +3.00 t = +4.8 t). Every Rev 1.3 closure case carries this reversal.
- **Option B blanking-plate mass credit booked: −0.110 t** (12 → 10 blanking plates, 2 × 55 kg per plate mid, from the Schematics Rev 1.1 basis of 0.66 t for 12 plates, ASSUMED), applied to all four 23-engine dry masses.
- **Three solar-array items pinned down (approved by Craig Hoenderop, 24 Dec 2026):** 331 kg/wing (published roll-out solar-array wing mass) (0.662 t for 2 wings) held as the wing mass, the ~600 kg/wing secondary-source figure kept as a sensitivity only; vehicle-side mast / wing-mount / SADA / deployment hardware **+0.250 t** central (band 0.15–0.35 t, ENGINEERING ESTIMATE) booked into the ZBO roll-out solar array dry mass (236.779 t → **237.029 t**); **deployable nose-cone stowage** set as the solar-array carriage path, with zero external wing drag on ascent. Nose-cone opening mechanism baseline: reference medium-lift vehicle pneumatic latch + pusher mechanics (mechanism type only); opening-hardware mass not held by this study (the launch provider holds these values; this study does not have them), not booked. **Nose-cone deployment decision (24 Dec 2026, Craig Hoenderop): suborbital jettison during ascent for fairing recovery**, timed to reference medium-lift vehicle's separation criterion; the post-LEO hinged clamshell retention option is dropped. The booked-mount ZBO roll-out solar array margin (**~+2.537 t** full RSS) is a DERIVED 1:1 mass-margin approximation, not a 3-D rerun.

The final 23-engine 3-D ascent and orbit-closure rerun, with the Option B credit and the Option A layout, was run by **Tsiolkovsky, our orbital mechanics and propulsion bot**; every Rev 1.3 closure figure in this paper is taken from its results file `/workspace/mli-boiloff-repo/07_orbit_closure_rev1.3_23r_results.json`. All four cases close under nominal and full RSS on the 3,650 t load. Result: primary baseline ZBO station-heritage battery, 236.696 t dry, full-RSS margin **+2.836 t**, against **−1.144 t** for the +4.8 t reversed case at 21 engines (historical comparison). Working baseline, not locked. Rev 1.3 is a local file only: nothing is pushed to GitHub.

**Revision note (Rev 1.2, 24 Dec 2026; historical).** Booster Station active-cooling paper draft, built in parallel with `Ship_Station_Paper_Draft_Rev1.3.md` on Craig Hoenderop's 24 Dec 2026 voice direction to do Ship Station and Booster Station in parallel so they stay consistent, accepting that vehicle-specific numbers differ. Numbered **Rev 1.2** on Craig Hoenderop's 24 Dec 2026 voice direction (following the unpublished local Booster Station Option A Paper Rev 1.1). It applies the Ship Station Rev 1.2/1.3 approach to the Booster Station: 90 K cryocooler units sized to the Booster Station's own MLI leak, N+2 redundancy, roll-out solar array wing power, the **1-month (31-day / 744 h) conservative demonstrated floor** (framed as a floor, not a replacement schedule — the coolers are an experiment that may run 6 months, 1 year, or 5 years, with anything past 31 days treated as a bonus), the 6-month figures kept as an unproven sensitivity, the fill-cadence note, and radiator sizing. Every Booster Station figure is taken from Booster Station sources or recomputed by the verification script saved beside this draft. No Ship Station figure is used as a Booster Station figure.

**Numbering note.** Rev 1.3 (24 Dec 2026) follows Rev 1.2 and is published to `Craignut/starship-station` on Craig Hoenderop's 24 Dec 2026 voice sign-off; Rev 1.2 stays untouched as the prior revision. Rev 1.2 note, kept as written: follows the local Booster Station Option A Paper Rev 1.1 (22 Dec 2026, unpublished, 6-month-era MLI + active cryocooler working baseline). Numbered **Rev 1.2** and published to `Craignut/starship-station` on Craig Hoenderop's 24 Dec 2026 voice direction. No earlier Booster Station file is changed.

Labels: **PUBLISHED**, **REPORTED**, **DERIVED**, **ASSUMED**, **UNKNOWN**. Booster Station source files also use **ENGINEERING ESTIMATE** (their term for a stated engineering assumption); it is kept where the source uses it and is equivalent to ASSUMED.

---

## Preamble (unnumbered)

### What this paper is
This paper examines a stripped Super Heavy booster used as a low Earth orbit propellant depot, called the **Booster Station** (Option A). The work began with passive multilayer insulation (MLI) alone: the 1 Dec 2026 Option A paper adopted zero cryocoolers as its thermal baseline. Following the delivered orbit-fuel cost and daily boil-off findings, the working baseline has moved to the next step: **MLI plus active cryocooling**, targeting as close to zero boil-off as is practicable. The passive MLI figures remain as the reference case the active cooling plant is sized to cancel. It is an independent engineering write-up from public sources and a stated model. It is not a launch provider, space agency or FAA document, and the launch provider has not published an on-orbit boil-off rate for Super Heavy.

### What it is not
The Booster Station is not the Ship Station. The Ship Station (a Starship Block 2 Ship used as a depot) is a separate design with its own papers. The Ship Station orbital depot paper is at Rev 1.3 (24 Dec 2026, `Craignut/starship-station`); a scrubbed local draft of that Rev 1.3 was prepared on 25 Dec 2026 and is not a new revision. The Ship Station active-cooling paper, `Ship Station: Starship Active Cooling (Preliminary)`, is published at Rev 1.6 (24 Dec 2026, `Craignut/Starship-Active-Cooling`); its Rev 1.7 is a local draft only (25 Dec 2026, not published, not locked). **No Ship Station figure is used as a Booster Station figure anywhere in this paper.** Ship Station figures appear only in the side-by-side divergence table (§12), labelled as Ship Station. The MLI process (blanket specification and heat-flux method) originated on the Booster Station and was reused by the Ship Station by reference.

### Headline (primary working baseline MLI + active cryocoolers; passive MLI figures kept as reference)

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
| Propellant capacity | 3,650 t | PUBLISHED (the launch provider Starship specifications, as cited in the 1 Dec 2026 paper) |
| LOX / LCH4 split of 3,650 t | 2,846.92 t LOX / 803.08 t LCH4 (mixture ratio 3.545) | DERIVED |
| MLI blanket | 1,763 m² (62.34 m barrel) / 1.32 t | DERIVED (Schematics Rev 1.1 / 1.2) |
| Boil-off area basis for the leak | 2,044 m² | DERIVED (Schematics Rev 1.1 note) |
| Passive boil-off with MLI (reference case cancelled by the ZBO coolers) | 0.89 t/day = 1,098.6 L/day; 0.02438 %/day of 3,650 t | DERIVED (Schematics Rev 1.1 / 1.2) |
| Boil-off cost, Scenario A ($45M/hit) | $53,305/day; $19.46M/year | DERIVED from ASSUMED launch amortisation (file 02 Rev 1.2) |
| Boil-off cost, Scenario B ($90M/hit) | $107,116/day; $39.10M/year | DERIVED from ASSUMED launch amortisation (file 02 Rev 1.2) |
| Boil-off cost, Scenario C (25-cycle, $3.6M/hit hardware-only; refurb/ops excluded) | $4,285/day; $1.56M/year | DERIVED from ASSUMED 25-cycle hardware-only amortisation (file 02 Rev 1.2) |
| Dry mass, passive baseline (21 engines, watch item not reversed) | 224.3 t (224.0–224.5 t) | DERIVED (Schematics Rev 1.2) |
| Total mass with propellant, passive | 3,874.3 t (21-engine passive baseline, before the +4.8 t reversal) | DERIVED |

The Scenario A / B / C boil-off costs above amortise the station's own launch once over the load. They are a different basis from the orbit-fuel values in §6 and are not interchangeable.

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
| 31-day run demonstrated on the flight-class 90 K high-capacity cooler | **YES** on the ground (EM, the government research centre SMiRF); flight unit in zero-g **UNKNOWN** | PUBLISHED / UNKNOWN |
| On-orbit cooler swap-out / replacement | **UNKNOWN**: not yet designed in | UNKNOWN |
| roll-out solar array mounting on the Booster Station (Rev 1.2 status) | WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop): deployable nose-cone stowage (§3.6) | Working baseline, not locked |

**Rev 1.3 update (24 Dec 2026): 23 sea-level Raptor 3 engines, Option A outer-ring layout, §2.2 +4.8 t watch item reversed, Option B blanking-plate credit −0.110 t (final rerun; working baseline awaiting Craig Hoenderop's sign-off to lock):**

| Rev 1.3 item | Value | Label |
|---|---|---|
| Engines | **23 sea-level Raptor 3**; 10 of 33 thrust-plate positions blanked; zero vacuum Raptors; sea-level Raptor 3s fly the whole mission including Hohmann circularisation | Working baseline, not locked |
| Option A outer-ring layout | 3 centre + 10 inner + 10 outer, alternating 36° spacing on the 20-position outer ring | Working baseline, not locked |
| Liftoff thrust | 23 × 250 tf = **5,750 tf** | DERIVED; 250 tf per engine PUBLISHED/ASSUMED locked basis |
| Mass flow at full throttle | **769.23 kg/s** per engine; **17,692.3 kg/s** for 23 engines (historical 21 engines: 16,153.8 kg/s) | DERIVED |
| §2.2 watch item | Reversed: +1.80 t (methane wall cut) + +3.00 t (slow-fill vaporiser credit) = **+4.8 t** back in dry mass | Working baseline, not locked |
| Two extra engines, dry-mass addition | **+3.440 t installed** (2 × 1.720 t; 1.720 t = 1,525 kg engine + 195 kg vehicle-side) / **+3.050 t engine-only sensitivity** (2 × 1.525 t) | DERIVED; unit masses PUBLISHED (Schematics Rev 1.1 / 1.2) |
| Option B blanking-plate credit | **−0.110 t** (12 → 10 plates, 2 × 55 kg mid) on all four 23-engine dry masses | DERIVED from ASSUMED (Schematics Rev 1.1) |
| Dry mass, ZBO station-heritage battery, 23 engines, +4.8 t reversed, −0.110 t credit (primary baseline) | **236.696 t** = 228.566 t + 4.8 t + 3.440 t − 0.110 t | DERIVED |
| Dry mass, ZBO station-heritage battery engine-only sensitivity / Passive / ZBO roll-out solar array | 236.306 t / 232.430 t / 236.779 t | DERIVED |
| Liftoff T/W, ZBO station-heritage battery primary | **1.4794** (1.4151 static with one engine out) | DERIVED |
| Powered ascent burn, ZBO station-heritage battery primary | **283.5 s** (historical 21-engine: 295.5 s; −12.0 s) | DERIVED |
| Gravity loss, ZBO station-heritage battery primary | **1,197.48 m/s** (−79.4 m/s vs historical 21-engine 1,276.87 m/s) | DERIVED |
| Orbit | Starbase 25.997° N, due east → 150 × 400 km transfer → Hohmann circularisation 72.51 m/s (6.000 t) → 400 × 400 km circular LEO | DERIVED; orbit ASSUMED (1 Dec 2026 paper) |
| Reserves kept in orbit | **31.2 t** (FR 6.6 t + RES 14.6 t + BENCH 10.0 t), intact | ASSUMED (same as 1 Dec model) |
| Propellant margin, ZBO station-heritage battery primary, nominal | **+10.671 t** (+133.1 m/s) | DERIVED |
| Propellant margin, ZBO station-heritage battery primary, full RSS | **+2.836 t** (+34.9 m/s) after a 7.834 t dispersion stack: **YES, closes** | DERIVED |
| Full-RSS margin, other three 23-engine cases | ZBO station-heritage battery engine-only +3.215 t; Passive +6.854 t; ZBO roll-out solar array +2.787 t: all **YES, close** | DERIVED |
| Solar array wing mass (Item 2) | roll-out solar-array supplier **331 kg/wing**, **0.662 t for 2 wings**, 28 kW BOL each, held. The ~600 kg/wing secondary-source figure (+0.538 t for 2 wings) kept as a sensitivity only: full-RSS margin ~+2.00 t with mount booked, +2.249 t without mount (1:1 approximation) | PUBLISHED (roll-out solar-array supplier data sheet v1, 10-2-2025); secondary-source REPORTED; margins DERIVED 1:1 approximation |
| Vehicle-side mast / wing-mount / SADA / deployment hardware (Item 1) | **+0.250 t** central (band 0.15–0.35 t), booked into ZBO roll-out solar array | ENGINEERING ESTIMATE |
| ZBO roll-out solar array dry mass with mount booked | 236.779 t + 0.250 t = **237.029 t** (band 236.929–237.129 t) | DERIVED from ENGINEERING ESTIMATE |
| ZBO roll-out solar array full-RSS margin | Exact 3-D rerun at 236.779 t: **+2.787 t** (JSON). With +0.250 t mount booked at 237.029 t: **~+2.537 t** (band +2.437 to +2.637 t), DERIVED 1:1 mass-margin approximation, no new 3-D rerun yet | JSON rerun / DERIVED approximation |
| Solar-array carriage path (Item 3) | **Deployable nose-cone stowage**: two folded/rolled roll-out solar array wings stowed inside the 10 m von Kármán nose cone during ascent, deployed post-LEO; zero external wing drag on ascent. WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop) | Working baseline, not locked |
| Nose-cone opening mechanism and internal nose-bay layout | **WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop)**: reference medium-lift vehicle pneumatic latch + pusher mechanics as the opening-mechanism baseline. Separation-mechanism mass and fairing recovery-kit mass: the launch provider holds these values; this study does not have them. Not a fundamental unknown; not available to this study; unbooked in the dry-mass ledger. ZBO roll-out solar array booked-mount margin stays **~+2.537 t** full RSS (DERIVED 1:1 approximation) before this unbooked mass. Deployment: **suborbital jettison during ascent for fairing recovery** (decision 24 Dec 2026, Craig Hoenderop), timed to reference medium-lift vehicle's separation criterion; post-LEO hinged retention dropped. Margin unchanged and conservative; reference medium-lift vehicle fairing separation basics are held as the datum; no further investigation or Tsiolkovsky staged-jettison rerun (§3.6) | Mechanism PUBLISHED (reference medium-lift vehicle user's guide, April 2020); masses known to the launch provider, not held by this study |
| Zero-margin liftoff propellant, ZBO station-heritage battery (fixed dry mass) | 3,598.609 t installed (51.391 t less than 3,650 t); 3,592.933 t engine-only (57.067 t less) | DERIVED (interpolation) |

Two different numbers, not to be confused: **+3.440 t** is the dry-mass addition for the two extra sea-level Raptor 3 engines (installed); **+2.836 t** is the full-RSS worst-case propellant margin of the ZBO station-heritage battery primary baseline.

### Scope and exclusions
- LEO only, 400 km (ASSUMED orbit, 1 Dec 2026 paper). One stripped Super Heavy as the depot. Lunar and deep-space trajectory work is out of current scope and kept only as reference (1 Dec 2026 paper; lunar/deep-space scope parked since 30 Nov 2026).
- Nothing is carried over from the Ship Station design (its nose-bay deployment, nose cap, Pez slot, payload-margin check or TPS questions).
- Published to `Craignut/starship-station` as `Booster_Station_Paper_Draft_Rev1.3.md` on Craig Hoenderop's 24 Dec 2026 voice sign-off (Rev 1.2 untouched; no PDF).

### Contents
Preamble · 1 The vehicle · 2 Mass · 3 The MLI process · 4 Bare Booster baseline · 5 Fill counts · 6 Cost · 7 Propellant transfer · 8 Uncertainties · 9 Methods and labels · 10 Sources and revision history · 11 Booster Station: working conclusions · 12 Booster Station vs Ship Station divergence table · 13 Booster Station render and drawing index · 14 Booster Station pipework / QD schematic status and fresh schematics required · 15 Rev 1.4 local draft open items

---

## 1. The vehicle

### 1.1 Vehicle
Option A: stripped Super Heavy booster as an LEO propellant depot, 9 m × 78 m (68 m barrel + 10 m nose), 23 sea-level Raptor 3 (Rev 1.3; the 1 Dec 2026 paper and Schematics Rev 1.1 carried 21 sea-level Raptor 3, §1.4), no grid fins, catch hardware, tiles or hot-stage ring, outer down-runners, 5-year design life, 400 km LEO (1 Dec 2026 paper; dimensions PUBLISHED / locked; orbit ASSUMED). Later updates carried by Schematics Rev 1.1 / 1.2: aft skirt 3.66 m, MLI 1,763 m² / 1.32 t, passive boil-off 0.89 t/day, dry mass 224.3 t, transfer line bore 0.25 m.

### 1.2 Propellant load
**Capacity: 3,650 t (PUBLISHED**, the launch provider Starship specifications, as cited in the 1 Dec 2026 paper).

| Tank | Volume | Mass | Label |
|---|---|---|---|
| LOX | 2,495 m³ | 2,846.92 t (77.998 %) | DERIVED (3,650 t at mixture ratio 3.545 and NIST densities, file 06) |
| LCH4 | 1,901 m³ | 803.08 t (22.002 %) | DERIVED |
| **Total** | 4,396 m³ | **3,650 t** | PUBLISHED capacity; split DERIVED |

Starship runs LOX and liquid methane (LCH4), not hydrogen.

### 1.3 Operations inputs used later
- Tanker delivery 100 t per flight: ASSUMED (file 04 benchmark). Net delivered per tanker recorded as 94.81 t for a 100 t offload (research note, 29 Nov 2026, DERIVED).
- Tanker cadence 6 days: REPORTED, the launch provider's target as described by the space agency OIG IG-26-004; not demonstrated. A 2-day cadence is an ASSUMED aggressive case.
- Launch-cost basis: US$90.0M per dedicated Starship launch (PUBLISHED, a commercial space-station operator's FY2025 securities filing, 10 Mar 2026), the basis Craig Hoenderop set on 22 Dec 2026. Scenario A $45M/hit, Scenario B $90M/hit and Scenario C $3.6M/hit (25-cycle hardware-only) are ASSUMED amortisations.

### 1.4 Booster Station: engine configuration (Rev 1.3, working baseline, not locked)
- **Rev 1.3: 23 sea-level Raptor 3 engines** on the standard 33-position thrust plate (3 centre + 10 inner + 20 outer), **10 of 33 positions blanked**, **zero vacuum Raptors**. The sea-level Raptor 3s fly the entire mission, including the Hohmann circularisation burn to 400 × 400 km.
- **Option A outer-ring layout:** 3 centre + 10 inner + 10 outer, the 10 outer engines alternating at 36° spacing on the 20-position outer ring.
- Historical (1 Dec 2026 paper; Schematics Rev 1.1 sheet 2): 21 sea-level Raptor 3 (3 centre + 10 inner + 8 outer), 12 outer positions blanked, no RVac.
- Thrust per engine 250 tf sea level (PUBLISHED, Schematics Rev 1.1). Liftoff thrust 23 × 250 tf = **5,750 tf** (DERIVED; historical 21 × 250 tf = 5,250 tf).
- Engine basis in the ascent model: 250 tf sea level, 325 s sea-level Isp, 347.5 s vacuum Isp (PUBLISHED/ASSUMED locked basis, matches `ascent3d.py`). Mass flow 769.23 kg/s per engine at full throttle, constant per engine at a given throttle; 23 engines **17,692.3 kg/s** (DERIVED).
- Engine mass: 1,525 kg engine + 195 kg vehicle-side = 1,720 kg installed per engine (PUBLISHED unit masses, Schematics Rev 1.1 / 1.2). Two extra engines: **+3.440 t installed** or **+3.050 t engine-only** (DERIVED).
- **Option B blanking-plate mass credit: −0.110 t**, booked in all four final-rerun dry masses. 12 → 10 blanking plates at 55 kg per plate mid: 2 × 55 kg = 110 kg (DERIVED from the Schematics Rev 1.1 basis 12 plates, 0.36–0.96 t incl. TPS, mid 0.66 t, ASSUMED).

---

## 2. Mass

### 2.1 MLI baseline
30-layer (25 mm) external roll-wrapped blanket, 62.34 m barrel (3.66–66 m), **1,763 m², 1.32 t mid** (DERIVED, Schematics Rev 1.1). The boil-off leak uses a separate **2,044 m²** area basis (13 Nov basis 2,147 m² less the 103 m² wetted-area cut; DERIVED). The two areas are different quantities: 1,763 m² is the installed blanket area; 2,044 m² is the area behind the booked leak.

### 2.2 Dry mass
- Passive baseline: **224.3 t (224.0–224.5 t)**, DERIVED, Schematics Rev 1.2, zero cryocoolers, radiator band dropped. The 1 Dec 2026 paper gave 224.4 t (224.1–224.6 t).
- Watch item, Rev 1.2 wording (historical): the −1.80 t methane wall cut (pending burst test) and the −3.00 t slow-fill vaporiser credit (may be unearned) sit inside the dry mass. If both reverse, +4.8 t.
- **Rev 1.3: watch item reversed.** The −1.80 t methane wall cut and the −3.00 t slow-fill vaporiser credit are reversed back into dry mass: **+4.8 t** on every Rev 1.3 dry mass. Passive 224.3 t → 229.100 t; ZBO station-heritage battery 228.566 t → 233.366 t; ZBO roll-out solar array 228.649 t → 233.449 t (all at 21 engines, before the two extra engines; DERIVED).
- **Rev 1.3: Option B blanking-plate credit −0.110 t** booked on all four 23-engine dry masses (§1.4). Rev 1.3 dry masses: Passive 232.430 t; ZBO station-heritage battery 236.696 t (primary baseline); ZBO station-heritage battery engine-only 236.306 t; ZBO roll-out solar array 236.779 t (§2.5; DERIVED). With the +0.250 t vehicle-side mount hardware booked (§2.4), ZBO roll-out solar array is **237.029 t** (band 236.929–237.129 t; DERIVED from ENGINEERING ESTIMATE).

### 2.3 Booster Station: dry mass with MLI + active cryocoolers (model array, file 06 Rev 1.2)

| Item | Value | Label |
|---|---|---|
| Dry mass, passive baseline (21 engines, watch item not reversed) | 224.3 t | DERIVED |
| ZBO hardware, 90 K cryocooler N+2, station-heritage battery | +4.276 t | DERIVED |
| Remove housekeeping reject patch (ZBO band reinstated) | −0.010 t | ENGINEERING ESTIMATE patch |
| **Dry mass with MLI + ZBO, station-heritage battery** (21 engines, watch item not reversed) | **228.566 t** (228.266–228.766 t) | DERIVED |
| Same, modern battery | 228.316 t | DERIVED |
| the space agency CFMPP threshold, station-heritage battery | 231.531 t | DERIVED |

Orbit closure, historical (file 07 Rev 1.0 re-run, 21 engines, watch item not reversed): central 228.566 t closes with **+3.430 t / +43.4 m/s** full RSS; threshold 231.531 t closes with +0.662 t / +8.3 m/s: **YES**. Rev 1.2 recorded the +4.8 t reversed case as not re-run: UNKNOWN.

**Rev 1.3 (§2.5): with the +4.8 t watch item reversed, 23 sea-level Raptor 3 engines and the Option B −0.110 t blanking-plate credit, ZBO station-heritage battery at 236.696 t closes with +2.836 t / +34.9 m/s full RSS: YES.**

### 2.4 Booster Station: housekeeping power, roll-out solar array margin and added mass (Rev 1.2, working baseline, not locked)

Method as Ship Station Rev 1.0 §2.4, computed with the Booster Station's own plant figures. Central basis: 90 K cryocooler N+2, station-heritage battery.

**Housekeeping.** 1.50 kWe is the Booster Station Option A dark load (valves, controls, heaters; ASSUMED, 1 Dec 2026 paper). On the booked Booster basis, housekeeping stays on the existing 0.70 m / 1.57 kW XTJ ring (0.079 t), and the ZBO plant carries its own array (file 06 Rev 1.1 §3). Whether the ZBO wings also carry housekeeping is not decided: **UNKNOWN**. Both cases are shown.

**Solar margin.** BOL factor 2.39103 (DERIVED). roll-out solar-array: 28 kW BOL and 331 kg per wing (PUBLISHED, roll-out solar-array supplier data sheet v1, 10-2-2025). Alternate mass ~600 kg per wing (REPORTED, secondary-source): matches the CRS-35 as-launched cargo-vehicle trunk cargo mass of 597.5 kg/wing rather than the bare wing mass. **Rev 1.3 decision (Item 2): hold 331 kg/wing (published roll-out solar-array wing mass) (0.662 t for 2 wings); the ~600 kg/wing secondary-source figure is kept as a sensitivity only** (§2.5).

| Case | ZBO (kWe) | HK on ZBO wings (kWe) | BOL required (kW) | Wings | Spare BOL (kW) | Verdict |
|---|---|---|---|---|---|---|
| 90 K cryocooler, housekeeping on its own ring | 20.484 | 0 | 48.978 | 2 = 56.0 kW | **7.022** (12.54 %) | **YES** |
| 90 K cryocooler, housekeeping moved onto ZBO wings | 20.484 | 1.50 | 52.564 | 2 = 56.0 kW | **3.436** (6.14 %) | **YES** |
| 90 K cryocooler + housekeeping, 3 wings | 20.484 | 1.50 | 52.564 | 3 = 84.0 kW | 31.436 (37.42 %) | **YES** |
| the space agency CFMPP threshold, housekeeping on its own ring | 40.180 | 0 | 96.072 | 4 = 112.0 kW | 15.928 | **YES** |
| the space agency CFMPP threshold | 40.180 | 0 | 96.072 | 3 = 84.0 kW | −12.072 | **NO** |

The booked 5-year end-of-life derate 0.90 is kept (conservative). Minimum wing count: 2 for both central cases.

**Eclipse battery.** ZBO only: **51.814 kWh** (0.682 t station-heritage / 0.432 t modern). ZBO + housekeeping: **55.608 kWh** (0.731 t station-heritage), +0.050 t. Cycles: **483.0** in 31 days (4.60 % of the ~10,500 station-heritage Li-ion cycles); 2,804.8 in 180 days.

**Radiator band, 9.0 m barrel, circumference 28.274 m.** ZBO only: **147.974 m²**, 1.015 t, **5.234 m** axial full 360° wrap (10.467 m leeward 180°). With 1.5 kW housekeeping heat: **157.408 m²**, 1.067 t, **5.567 m** full wrap (11.134 m half wrap). Both inside the 12 m band zone (54–66 m, 339 m²): **YES**.

**Mass build-up, 90 K cryocooler N+2, station-heritage battery, 2 roll-out solar array wings.** The Rev 1.2 build-up below carries no mast mass. **Rev 1.3 (Item 1): vehicle-side mast / wing-mount / SADA / deployment hardware booked at +0.250 t central (band 0.15–0.35 t, ENGINEERING ESTIMATE)** in the ZBO roll-out solar array dry mass (see the Rev 1.3 rows at the end of the table).

| Item | Mass (t) | Label |
|---|---|---|
| ZBO hardware with model array, station-heritage battery | 4.276 | DERIVED |
| Replace model array 0.579 t with 2 roll-out solar array wings 0.662 t | +0.083 | DERIVED |
| ZBO hardware with 2 roll-out solar array | 4.359 | DERIVED |
| Remove housekeeping reject patch | −0.010 | ENGINEERING ESTIMATE |
| MLI blanket | +1.32 | DERIVED |
| **Added incl. MLI, N+2, housekeeping on its own ring (Case R)** | **5.669** | DERIVED |
| Added incl. MLI, N+1 (Case R) | 5.584 | DERIVED |
| Added incl. MLI, N (Case R) | 5.499 | DERIVED |
| Housekeeping battery +0.050 and radiator growth +0.052 if housekeeping moves onto the ZBO plant (Case C) | +0.102 | DERIVED |
| **Added incl. MLI, N+2, Case C** | **5.771** | DERIVED |
| the ~600 kg/wing secondary-source figure sensitivity, extra on 2 wings | +0.538 | DERIVED from REPORTED |
| Dry mass with MLI + ZBO + 2 roll-out solar array, Case R, N+2 (21 engines, watch item not reversed) | 228.649 t | DERIVED |
| Rev 1.3 ZBO roll-out solar array dry mass, 23 engines, +4.8 t reversed, +3.440 t engines, −0.110 t Option B credit (exact JSON rerun basis, mount not included) | 236.779 t | DERIVED |
| Vehicle-side mast / wing-mount / SADA / deployment hardware, 2 wings (Item 1) | +0.250 (band 0.15–0.35) | ENGINEERING ESTIMATE |
| **Rev 1.3 ZBO roll-out solar array dry mass with mount hardware booked** | **237.029 t** (band 236.929–237.129 t) | DERIVED from ENGINEERING ESTIMATE |

**Vehicle-side mount hardware (Item 1, Rev 1.3).** Published SADA masses are 0.010–0.016 t for two: published solar-array drive assembly datasheets: under 5.0 kg, 8.0 kg and 6.2 kg each (PUBLISHED datasheets; two-wing totals DERIVED). Roll-out solar array booms self-deploy on stored strain energy with no deployment motor (PUBLISHED, roll-out solar-array supplier data sheet v1 10-2-2025). Hull brackets, launch locks, harness and SADA drive electronics are unpublished: **UNKNOWN**, covered inside the 0.15–0.35 t engineering estimate. Whether the roll-out solar-array supplier 331 kg wing mass includes the root yoke and spacecraft adapter: **UNKNOWN**.

**Wing-mass sensitivity (Item 2, Rev 1.3).** Baseline: 331 kg/wing (published roll-out solar-array wing mass), 0.662 t for 2 wings (PUBLISHED). The ~600 kg/wing secondary-source figure adds +0.538 t for 2 wings (DERIVED from REPORTED) and is a sensitivity only: ZBO roll-out solar array full-RSS margin ~+2.00 t with the mount booked, or +2.249 t without the mount (DERIVED 1:1 mass-margin approximation, no new 3-D rerun).

### 2.5 Booster Station: 23-engine ascent and orbit closure with the +4.8 t watch item reversed and the Option B blanking-plate credit (Rev 1.3, working baseline, not locked)

Source: `/workspace/mli-boiloff-repo/07_orbit_closure_rev1.3_23r_results.json` (Tsiolkovsky, our orbital mechanics and propulsion bot, final 23-engine 3-D ascent and orbit-closure rerun with Craig Hoenderop's Option B blanking-plate credit −0.110 t and the Option A outer-ring layout, 24 Dec 2026). Model: exact 1 Dec 2026 3-D ascent model (`ascent3d.py` / `ascent3d_shortfall_1dec.py`; 3-D ECI point mass, J2, US76 atmosphere; multi-start Nelder-Mead). Trajectory: Starbase 25.997° N, due east, to a 150 × 400 km transfer orbit, then a Hohmann circularisation burn to 400 × 400 km circular LEO. Liftoff propellant 3,650 t in every case below. Reserves FR 6.6 t + RES 14.6 t + BENCH 10.0 t = 31.2 t (ASSUMED, same as the 1 Dec model). Full RSS = RSS of the adverse deltas of headwind, Cd +20 %, Isp −1 % and thrust −2 % (DERIVED). Margin = nominal mass in orbit − dry − reserves (− full RSS for the full-RSS margin). All trajectory, margin and flow figures DERIVED.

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

| Case (23 engines) | Drag (m/s) | Steering (m/s) | Back-pressure (m/s) | Ideal Δv (m/s) | Circularisation Δv (m/s) (propellant) | Total ideal + circ Δv (m/s) | Max-q (kPa) | Max g | Burnout altitude (km) | Transfer orbit (km) | Inclination (°) | Powered-ascent propellant (t) |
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
| Exact 3-D rerun, mount not included | 236.779 | **+2.787** | Tsiolkovsky JSON rerun (`07_orbit_closure_rev1.3_23r_results.json`) |
| Mount booked, central +0.250 t | **237.029** | **~+2.537** | DERIVED 1:1 mass-margin approximation, no new 3-D rerun yet |
| Mount booked, low +0.15 t / high +0.35 t | 236.929 / 237.129 | +2.637 / +2.437 | DERIVED 1:1 mass-margin approximation, no new 3-D rerun yet |
| the ~600 kg/wing secondary-source figure sensitivity (+0.538 t), mount booked | 237.567 | ~+2.00 | DERIVED 1:1 mass-margin approximation, no new 3-D rerun yet |
| the ~600 kg/wing secondary-source figure sensitivity (+0.538 t), without mount | 237.317 | +2.249 | DERIVED 1:1 mass-margin approximation, no new 3-D rerun yet |

The 1:1 lines assume 1 t of added dry mass costs 1 t of full-RSS margin. They are approximations, not Tsiolkovsky JSON results. All lines stay positive: **YES, close** on this approximation.

---

## 3. The MLI process

### 3.1 MLI process
30-layer (25 mm) blanket; residual flux per square metre of insulated area plus a fixed attachment leak (1 Dec 2026 paper §4; Schematics Rev 1.1 sheets 1, 6 and 8).

### 3.2 Heat-leak basis
- Residual MLI flux 1.0 W/m²: ENGINEERING ESTIMATE (conservative installed value).
- Attachments and plumbing 1.0 kW: ENGINEERING ESTIMATE.
- Boil-off area basis 2,044 m²: DERIVED.
- Total heat leak 2,044 × 1.0 + 1,000 = **3,044 W = 3.044 kW**: DERIVED. This is the Booster Station's own leak on its own area basis.

### 3.3 Boil-off (passive MLI reference case)
- **0.89 t/day**, 0.02438 %/day of 3,650 t: DERIVED (Schematics Rev 1.1 / 1.2). The 1 Dec 2026 paper's 0.92 t/day is the earlier 2,147 m² basis.
- Split by bare-ship mass ratio (file 02): 76.0 % LOX (676.7 kg/day) / 24.0 % LCH4 (213.3 kg/day) = 593.0 L + 505.5 L = **1,098.6 L/day** (DERIVED).
- Leak-and-latent-heat conversion of 3.044 kW gives 0.9238 t/day, 3.8 % above the booked 0.89 t/day. Coolers are sized on the 3.044 kW heat; payback uses the booked 0.89 t/day. Which to book: **UNKNOWN / not decided** (file 06 open item).

### 3.4 Booster Station: MLI + active cryocoolers, ZBO sizing and packaging (Rev 1.2)

**Status:** primary working baseline, not locked. Passive MLI (§3.3) kept as the reference case.

**Heat leak and split.** 3.044 kW. Split by tank volume: LOX (share 0.5676) 1,727.7 W at ~90 K; LCH4 (share 0.4324) 1,316.3 W at ~111.7 K (DERIVED).

| Cooler basis (N+2) | Cryocooler input (kWe) | Array BOL (kW) | Array (m² / t) | Battery (kWh) | Battery station-heritage / modern (t) | Radiator band (m² / t) | ZBO total, station-heritage (t) | ZBO total, modern (t) | Payback (days) |
|---|---|---|---|---|---|---|---|---|---|
| **90 K cryocooler flight projection (7.647 W/W @90 K)** | **20.484** | 48.98 | 141.1 / 0.579 | 51.8 | 0.682 / 0.432 | 148.0 / 1.015 | **4.276** | 4.026 | **4.80** |
| the space agency CFMPP 90 K goal (8 W/W) | 21.429 | 51.24 | 147.6 / 0.606 | 54.2 | 0.713 / 0.452 | 154.2 / 1.049 | 4.368 | 4.107 | 4.91 |
| the space agency/Converter Source Phase I (10.3 W/W) | 27.590 | 65.97 | 190.1 / 0.780 | 69.8 | 0.918 / 0.582 | 195.0 / 1.274 | 4.332 | 3.996 | 4.87 |
| the space agency CFMPP 90 K threshold (15 W/W) | 40.180 | 96.07 | 276.8 / 1.136 | 101.6 | 1.337 / 0.847 | 281.0 / 1.748 | 7.241 | 6.751 | 8.14 |

All DERIVED (file 06 Rev 1.2). Cooler units, 90 K cryocooler: 18 required + 2 spare = 20 installed (170 W class, 85 kg each), 1.700 t. Broad-area-cooling tube network 0.30 t (ENGINEERING ESTIMATE). Which cooler basis is central: **UNKNOWN / not decided**.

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

**Conservative demonstrated floor — not a replacement schedule (Craig Hoenderop, voice, 24 Dec 2026).** Pending longer demonstrated runtime on the flight-class 90 K cryocooler, **1 month (31 days / 744 hours)** is carried as a **conservative demonstrated floor**, matching the longest published ground thermal-vacuum run of the 90 K cryocooler high-capacity engineering model (the government research centre SMiRF CryoFILL, Johnson et al., ICC 24, 16 June 2026: 31 days; 128 W EM at 90 K vs 170 W flight projection). **This is a floor, not a schedule:** the coolers are an on-orbit experiment that may run 6 months, 1 year, or 5 years — anything beyond 31 days is a bonus. The study does not use 31 days as its main operational pivot point and does not imply swapping or replacing coolers at one month. The 6-month (180-day) window is kept alongside as an unproven extended-window sensitivity.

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

**Fill-timing note against the 31-day demonstrated floor (24 Dec 2026).** Section 5 (fill counts) is not yet written, so no fill schedule is locked. The figures below compare fill duration against the 31-day ground-tested floor for context only — not because coolers are scheduled to stop or be swapped at day 31.
- Full Booster Station load: **3,650 t**.
- Tanker count: **37** at 100 t/tanker nominal (3,650 ÷ 100 = 36.5, rounded up; DERIVED). With fill boil-off or net delivery: **38** visits at 2-day cadence and **39** at 6-day cadence (file 04 Rev 1.1, with MLI 0.89 t/day); 3,650 ÷ 94.81 t net delivered = 38.50 → 39.
- Completing the fill inside 31 days requires a tanker roughly every **0.795–0.838 days** (19.1–20.1 h; 8.35–8.81 tankers per week), a cadence the launch provider has not demonstrated on Starship.
- At 1 tanker per week, the fill alone takes **37–39 weeks (about 8.5–9.0 months)**, well beyond the 31-day ground-tested floor (meaning the coolers would be running in their unproven bonus regime during fill).
- 31 days (744 h) is where the government research centre stopped the SMiRF CryoFILL ground test, not a demonstrated wear-out failure.
- The strict all-in-shadow transfer rule (locked 1 Dec 2026) allows transfer only in eclipse; its effect on achievable cadence is not computed here: **UNKNOWN**.

**Redundancy & on-orbit cooler replacement:** N+2 (20 coolers installed, 18 running, 2 spares) covers up to 2 unit failures without swap-out (N+1 covers 1 failure); no one-month swap-out is planned or implied. **On-orbit cooler swap-out / replacement is not yet designed in (UNKNOWN).**

### 3.6 Booster Station: solar array deployment and mounting (Rev 1.3, working baseline, not locked)

- 30 Nov 2026: Craig dropped side wings (ascent damage) and the nose-cone deploy idea; the booked baseline became flexible panels wrapped around the forward hull, sized to the zero-cooler housekeeping load.
- File 08 Rev 1.0 trade: roll-out solar array deployable wings win on power; Booster Station ascent carriage **NO**; follow-up cargo flight delivery **YES** by stowed fit and mass margin; on-orbit installation **UNKNOWN**.
- Docked follow-up Power Module carrying 2 roll-out solar array wings: proposed by the bot on 22 Dec 2026 as an engineering estimate only, after Craig said "Use the typical method." Craig did not confirm it. **UNKNOWN / working baseline not confirmed.**
- Wing mount, deployment mechanism, docking of a power module, and mount mass: **UNKNOWN**. Rev 1.3 status of the items above: history. Rev 1.3 decisions below.

**Rev 1.3 solar-array decisions (24 Dec 2026, Craig Hoenderop):**
- **Carriage path (Item 3): WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop) — deployable nose-cone stowage.** The Booster Station nose is a **10 m von Kármán nose cone**, 9 m diameter, outer envelope 318.1 m³ (Schematics Rev 1.1 and 1.2; volume DERIVED). Two folded/rolled roll-out solar-array wings, 3.1 m stowed width (PUBLISHED), ~0.64 m estimated canister diameter (ENGINEERING ESTIMATE; exact stowed roll diameter **UNKNOWN**), are stowed inside the nose cone during ascent and deploy post-LEO (for example via a jettisonable clamshell or nose opening). The booster outer surface stays clean, with **zero external wing drag on ascent**. The two rolls fit inside the nose by envelope: YES by geometry (DERIVED, pin-down note). This is a Booster Station decision on the Booster Station 10 m nose cone; it is not carried over from the Ship Station nose-bay deployment (Scope and exclusions).
- Nose-cone clamshell / opening mechanism and internal nose-bay layout: **WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop)**, reference medium-lift vehicle fairing deployment mechanics as the baseline (below). Separation-mechanism mass: the launch provider holds these values; this study does not have them; not booked.

**Nose-cone opening mechanism baseline: reference medium-lift vehicle payload-fairing mechanics (Rev 1.3, 24 Dec 2026, Craig Hoenderop).**
- **Mechanism (PUBLISHED, the reference medium-lift vehicle user's guide, April 2020):** "The two halves of the fairing are fastened by mechanical latches along the fairing vertical seam. To deploy the fairing, a high-pressure helium circuit releases the latches, and four pneumatic pushers facilitate positive-force deployment of the two halves. The use of all-pneumatic separation systems provides a benign shock environment, allows acceptance and preflight testing of the actual separation system hardware, and minimizes debris created during separation." The guide also lists the systems as non-explosive and zero-debris. How the reference medium-lift vehicle fairing is fastened at its base ring is **UNKNOWN** from this source (the guide names the vertical seam only).
- **reference medium-lift vehicle fairing size:** 5.2 m outer diameter, 13.2 m high overall (PUBLISHED, reference medium-lift vehicle user's guide April 2020, §5.1.2). Mass approximately 1,900 kg (REPORTED, Wikipedia citing a secondary launch-vehicle reference).
- **Separation-hardware mass:** the launch provider holds these values; this study does not have them. The launch provider does not publish it. No published mass was found for comparable non-pyrotechnic fairing separation hardware: fairing-separation supplier papers EUCASS 2019-745 and EUCASS 2023-395 describe pneumatic latches, base hinges and gas-spring or pneumatic actuators and state that mechanical systems carry a mass penalty, but give no kg.

**Scaling, reference medium-lift vehicle fairing to the Booster Station 10 m nose cone (DERIVED):**

| Ratio | Value | Label |
|---|---|---|
| Diameter / base perimeter, 9 / 5.2 | 1.731 (base ring 28.274 m vs 16.336 m) | DERIVED |
| Height, 10 / 13.2 | 0.758 | DERIVED |
| Split seam per side: Booster Station meridian arc 11.194 m vs reference medium-lift vehicle height 13.2 m (the reference medium-lift vehicle seam follows the curved surface, so it is longer than 13.2 m; this is an upper bound) | ≤ 0.848 | DERIVED |
| Two seams + base ring: Booster Station 2 × 11.194 + 28.274 = 50.66 m vs reference medium-lift vehicle ≥ 2 × 13.2 + 16.336 = 42.74 m | ≤ 1.185 | DERIVED |
| Outer surface: Booster Station 196.9 m² vs reference medium-lift vehicle ≤ 215.6 m² (cylinder envelope π × 5.2 × 13.2) | ≥ 0.913 | DERIVED |
| Shell mass: Booster Station nose cone 4.90 t (range 3.9–5.9 t, ASSUMED, Schematics Rev 1.1) / reference medium-lift vehicle fairing 1.900 t (REPORTED) | 2.579 (2.053–3.105) | DERIVED from ASSUMED / REPORTED |

The ratios disagree (0.848 to 2.579). Seam hardware scales with seam length and base hardware with perimeter, so no single ratio applies. Because this study does not have the reference medium-lift vehicle hardware mass, no scaled Booster Station hardware mass can be computed: **separation-mechanism mass not held by this study (the launch provider holds these values; this study does not have them), not booked**. The ZBO roll-out solar array booked-mount margin therefore stays **~+2.537 t** full RSS (DERIVED 1:1 mass-margin approximation, no new 3-D rerun) before this unbooked mass. Each 0.100 t of opening hardware would lower it by about 0.100 t (1:1 approximation).

**Orbit-debris and timing distinction:**
- reference medium-lift vehicle deploys its fairing during ascent, early in second-stage powered flight: T+195 s in the sample LEO timeline, T+222 s in the sample GTO timeline, when free-molecular aero-thermal heating is below 1,135 W/m² (PUBLISHED, reference medium-lift vehicle user's guide April 2020). A separation altitude of about 100 km, suborbital, so the halves re-enter, is REPORTED (Space Exploration Stack Exchange), not a the launch provider figure.
- Booster Station flies SSTO to 150 × 400 km, then 400 × 400 km, with no stage separation.
- **Decision (24 Dec 2026, Craig Hoenderop): suborbital jettison during ascent for fairing recovery.** WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop). The two clamshell halves are jettisoned during ascent, timed to match reference medium-lift vehicle's fairing separation criterion (free-molecular aero-thermal heating below 1,135 W/m²; reference medium-lift vehicle sample timelines T+195 s LEO / T+222 s GTO, PUBLISHED), so the halves can be recovered like reference medium-lift vehicle fairings: zero orbital debris. The post-LEO hinged clamshell retention option is dropped from the open alternatives. The wings stay stowed in their canisters until post-LEO deployment.

**Ascent drag and mass-margin treatment:**
- The current 23-engine orbit-closure rerun (`07_orbit_closure_rev1.3_23r_results.json`, powered ascent 283.0–283.5 s) carried the full nose-cone shell, 4.90 t (range 3.9–5.9 t, ASSUMED, Schematics Rev 1.1 dry-mass breakdown), all the way to orbit. The booked ZBO roll-out solar array margin, **~+2.537 t** full RSS (DERIVED 1:1 approximation with the +0.250 t mount), therefore stays conservative and unchanged. reference medium-lift vehicle fairing separation basics are held as the datum; no further investigation or Tsiolkovsky staged-jettison rerun.
- Jettisoning the two clamshell halves suborbitally before powered-ascent burnout is an **unbooked positive payload/margin upside**: the jettisoned shell mass, and any fairing-recovery kit riding on the halves, leave before orbital insertion. It is offset by any vehicle-side latch/pusher hardware left aboard and by any post-jettison free-molecular drag and heating on the exposed nose bay. No upside value is booked.
- **Booster Station state at the reference medium-lift vehicle sample times (DERIVED replay):** the saved Rev 1.3 steering solution for ZBO roll-out solar array (`/workspace/op7/rev13_raw.json`) was re-flown in memory with the same 3-D model (`ascent3d.py`); the replay reproduced the saved mass in orbit (278.5049 t) and burnout time (283.0 s). Nominal trajectory: at T+195 s, altitude 104.52 km, inertial speed 4,647.0 m/s, dynamic pressure 0.00317 kPa; at T+222 s, altitude 126.73 km, inertial speed 5,643.5 m/s, dynamic pressure 0.00013 kPa. Across the four dispersion runs at T+195 s: altitude 102.52–104.89 km. These are states at reference medium-lift vehicle's clock times, not at Booster Station's own heating crossing.
- **Jettison heating-rate / crossing values:** the launch provider holds these values; this study does not have them. This study's ascent model computes dynamic pressure, not aero-thermal heating. The reference medium-lift vehicle separation criterion (<1,135 W/m² free-molecular aero-thermal heating; sample timelines T+195 s LEO / T+222 s GTO) is held as the datum. reference medium-lift vehicle fairing separation basics are held as the datum; no further investigation or Tsiolkovsky staged-jettison rerun.

**Open items:**
- Separation-mechanism mass: the launch provider holds these values; this study does not have them. Not booked in the dry-mass ledger.
- Fairing recovery-kit mass (parafoil, cold-gas thrusters, thermal protection on the jettisoned halves): the launch provider holds these values; this study does not have them. Not booked in the dry-mass ledger.
- Post-jettison thermal and plume environment on the exposed stowed canisters: **UNKNOWN**.
- Post-jettison nose-bay aerodynamics and drag (outer shape changes once the halves are gone): **UNKNOWN**.
- Recovery operations for the halves: **UNKNOWN**, not assessed.

**Working internal nose-bay layout (ENGINEERING ESTIMATE; detailed CAD and structural layout still to be drawn):**
- Two stowed roll-out solar array canisters, 3.1 m long × ~0.64 m diameter (stowed width PUBLISHED; diameter ENGINEERING ESTIMATE), mounted on a bulkhead frame at the nose base / lower nose, in the lower half of the 10 m nose cone.
- Clearance (DERIVED, /workspace/nose/nose.py): internal diameter is 9.0 m at the base, 8.0 m at 2.63 m forward of the base, 6.9 m at 4.31 m forward, and 6.0 m at 5.44 m forward. A 3.1 m canister length fits across the nose through the lower half: YES by geometry.
- Pneumatic latch and pusher hardware along the split seams (50.66 m for two seams plus base ring, DERIVED) and base ring. Canister retention and release hardware mass: **UNKNOWN**.
- Whether the nose holds other hardware: **UNKNOWN** (pin-down note).
- **Wing mass (Item 2):** 331 kg/wing (published roll-out solar-array wing mass), 0.662 t for 2 wings (PUBLISHED). The ~600 kg/wing secondary-source figure is a sensitivity only (§2.4).
- **Mount hardware mass (Item 1):** +0.250 t central (band 0.15–0.35 t, ENGINEERING ESTIMATE), booked in the ZBO roll-out solar array dry mass (§2.4).


---

### 3.7 Booster Station: Pass 4 fuel-exchange ports, QD couplers, solar arrays and plume (25 Dec 2026, LOCAL DRAFT, not locked)

**Rev 1.5 status:** The clock-302° single-line port layout in this subsection (aft 8 m and forward 38 m stations) is **superseded** by the Rev 1.5 V3-mimic leeward 180° layout in §3.8. The bare-metal keyed coupler geometry, solar arrays and plume description below are carried into Rev 1.5.

Sources: Pass 4 scene script `/workspace/renders/booster-station/pass4_anim_20261225/src/anim_booster_station_p4_20261225.py` and geometry QA `/workspace/renders/booster-station/pass4_anim_20261225/qa/geometry_p4_20261225.json` (deterministic Blender Cycles, bpy 5.0.1). Pass 4 is a copy of the Pass 3 scene (`anim_rev13_p3_LOCKED.py`); the only geometry change from Pass 3 to Pass 4 is the fuel-exchange port clock.

**Fuel-exchange port clock (single line, 302°):**
- Pass 3 and earlier: fuel-exchange ports on clock 270 (the tanker/docking side, −Y_L).
- Pass 4: the aft (8 m) and forward (38 m) fuel-exchange ports (QD plates, docking drogues, doublers) are rolled **+32° from clock 270 to clock 302**, toward clock 0, so the aft drogue, QD pedestal and doubler clear the clock-255 side chine / aero-fairing downrunner. Both stations sit on the same clock 302 line.
- Geometry QA (measured from mesh vertices): QD pedestals and plates at clock **302.00** (aft and forward); LCH4 coupler bodies at clock **298.68**; LOX coupler bodies at clock **305.32**; clock-255 chine spans **245.46–264.54**; clock-75 chine spans **65.46–84.54**.
- Stations unchanged: aft drogue pair + QD plate at 8 m (primary), forward drogue pair + fore QD at 38 m (ASSUMED stations, Schematics Rev 1.1 sheet 4); drogue pair spacing ±1.25 m (ASSUMED).
- Clearance between the rolled port hardware and the clock-255 chine: **UNKNOWN** in this draft (no clearance figure is held in the Pass 4 geometry QA file).
- Status: Pass 4 is marked NOT LOCKED in its scene script. Craig Hoenderop's sign-off on the 302° clock: **UNKNOWN** in the written records checked for this draft.

**Bare-metal keyed propellant QD couplers (Pass 3 geometry, carried into Pass 4):**
- Colour coding removed. Both couplers are bare machined metal; LOX and LCH4 are told apart by machined keying geometry only.
- LOX coupler (`qd_lox`): round body, recessed bore step, hexagonal keying collar.
- LCH4 coupler (`qd_ch4`): round body, raised centre boss, round collar with two opposed alignment-pin lugs along the station axis.
- QA material check: all coupler parts metallic = 1.0 (bare-metal finish).
- Coupler type carried from the schematics: pressure-balanced QD (LOCKED 29 Nov 2026). Coupler internal design, bore and seal details for the keyed bare-metal halves: **UNKNOWN** (not published; Tile 3 cutaway shows the earlier generic slip-QD concept).

**Solar arrays (Rev 1.3 baseline, carried):**
- Two roll-out solar-array wings, 19.4 m deployed length × 3.1 m stowed width (PUBLISHED), stowed in two canisters (~0.64 m diameter, ENGINEERING ESTIMATE) on a bulkhead frame in the nose bay (canister axes at x = 69.15 m and 70.35 m, ENGINEERING ESTIMATE layout).
- Nose-cone clamshell halves split on the vertical meridian (clocks 0/180), jettisoned suborbitally during ascent (decision 24 Dec 2026, Craig Hoenderop); wings roll out from the canisters along ±Z after reaching orbit.
- Pass 4 carries the Pass 3 solar-array geometry unchanged. The Pass 4 geometry QA file lists no objects matching its "wing" name search; the wings are named `wg…` in the scene script, so that QA output does not confirm or deny the wings. Visual QA of the finished Pass 4 animation: **[PENDING: Pass 4 render and QA]**.

**Raptor 3 methalox plume (Pass 3 plume, carried):**
- 23 active sea-level Raptor 3 methalox plumes, multi-layer: outer under-expanded sheath, blue-violet mid plume, bright core and nozzle-exit shock-node band, with scrolling turbulence, per-engine flicker, smooth throttle-down and warm post-MECO throat glow.
- Visual concept only, not a CFD plume.

**Lettering:** QA reports the hull lettering hidden and zero visible text objects in the Pass 4 scene.

### 3.8 Booster Station: Rev 1.5 V3-mimic leeward 180° propellant and docking layout (25 Dec 2026, not locked)

Sources: verified Rev 1.5 schematics S1–S6, `renders/booster-station/` (deterministic Blender (bpy) orthographic, sheets marked "Booster Station | Rev 1.5 local draft | 25 Dec 2026 | Not locked"), checked against the sheets on 25 Dec 2026. Direction to update the draft: Craig Hoenderop, 25 Dec 2026, 1:52 PM AEDT. Supersedes the §3.7 Pass 4 clock-302° single-line layout.

**Outer side chines (Booster Station only):**
- Booster Station carries the **two outer side chines only, at 75° and 255°** (S1, S3).
- **Zero centre downrunners on Booster Station.** The twin 167° / 193° centre downrunners belong on Ship Station, not Booster Station, and are not drawn on any Rev 1.5 Booster Station sheet.
- Outer chine length along the booster: **UNKNOWN** in this draft (Craig Hoenderop's side-shot photo with the chine-length line has not been measured into this draft).

**Single split LCH4 / LOX propellant QD plate (S1, S2, S3, S4, S6):**
- One split QD plate, dead-centre leeward at **180°**, **z = 2.6–3.5 m** above the aft skirt; main connectors at **~3.0 m** (S2).
- Both couplers are **bare machined metal, keyed by machined geometry only, zero paint / no colour coding** (S2). LOX coupler: hexagonal keying collar, recessed bore step. LCH4 coupler: raised centre boss, two opposed alignment-pin lugs. Coupler type: pressure-balanced QD.
- Which side of the plate carries LCH4 and which carries LOX (left-vs-right assignment): **UNKNOWN**.
- The earlier clock-302° QD stations at 8 m and 38 m are replaced by this single leeward plate (S4 note).

**Four docking / locating ports (S1, S3):**
- All four housings point **straight out parallel to 180°** (not radially).
- **Forward pair: 140° and 220°**, **z ≈ 34.5 m** above the aft skirt.
- **Aft pair: 156° and 204°**, **z ≈ 2.55 m** (S2 labels the aft docking housings z 2.2–2.9 m), flanking the 180° QD plate.
- The wider forward spacing (140° / 220°) against the narrower aft spacing (156° / 204°) is observed from public Starship V3 Starbase photographs; the official launch-provider dimension and reason: **UNKNOWN**.

**Carried unchanged into Rev 1.5:**
- **23 sea-level Raptor 3 engines** (S1, S6).
- **Deployable forward solar arrays**, two roll-out wings, **19.4 m** each; solar baseline unchanged by the V3 leeward layout (S5).
- **90 K ZBO cryocoolers, 18 + 2 spare** (S6).
- **Pressure-fed, shadow-only transfer, 0.25 m bore**, LOX and LCH4 (S3, S6).
- **No grid fins** (stripped for Booster Station).

**Explicitly UNKNOWN in Rev 1.5:**
- Tanker supply pressure, Flag B: **UNKNOWN** (S6).
- External pipework / QD routing, supports and lengths: **UNKNOWN** (S3).
- Internal routing from the 180° plate into the tanks, valve positions and line lengths: **UNKNOWN** (S4, S6). S4 shows dashed lines as a schematic only; they are not a fixed pipe route.
- ZBO return route and cooler locations: **UNKNOWN** (S6).
- Solar-array power harness route from the wings to the battery and ZBO plant: **UNKNOWN** (S5).
- Left-vs-right LCH4 / LOX assignment on the split plate: **UNKNOWN** (S2).

**Rev 1.5 schematics (chronological by file time, earliest first; Booster Station only):**

| Order | File time (AEDT) | Sheet | File |
|---|---|---|---|
| 1 | 25 Dec 2026 13:26 | S5 Solar-array wings and power routing | `05_booster_station_s5_solar_array_power_routing.png` |
| 2 | 25 Dec 2026 13:34 | S2 Keyed QD plate at 180° leeward | `02_booster_station_s2_keyed_qd_plate_180_leeward.png` |
| 3 | 25 Dec 2026 13:35 | S3 External chines and propellant pipework | `03_booster_station_s3_external_chines_and_pipework.png` |
| 4 | 25 Dec 2026 13:35 | S6 Propellant transfer flow schematic | `06_booster_station_s6_transfer_flow_schematic.png` |
| 5 | 25 Dec 2026 13:35 | S4 Internal propellant transfer pipework | `04_booster_station_s4_internal_propellant_pipework.png` |
| 6 | 25 Dec 2026 13:42 | S1 V3 leeward (180°) port alignment | `01_booster_station_s1_v3_leeward_port_alignment.png` |

By sheet number the set runs 01_ to 06_. S1 was re-saved at 13:42 after the centre-downrunner removal, so it is last by file time.

---

## 4. Bare Booster baseline (not yet written)

---

## 5. Fill counts (not yet written)

---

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

## 7. Propellant transfer (optional) (not yet written)

The 1 Dec 2026 transfer rules (pressure-fed, strict all-in-shadow) are unchanged and not repeated here.

---

## 8. Uncertainties

### 8.1 Booster Station ZBO open items (carried from Option A Paper Rev 1.1 and file 06 Rev 1.2)
1. Which cooler basis to carry as central: **UNKNOWN / not decided**.
2. Array packaging for ~49–96 kW BOL with side wings dropped: **WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop)**: deployable nose-cone stowage (§3.6).
3. 0.89 t/day booked vs 0.924 t/day leak-derived: **UNKNOWN / not decided**.
4. Orbit closure with the +4.8 t dry-mass reversal: **RESOLVED (Rev 1.3)**. With the watch item reversed, 23 sea-level Raptor 3 engines and the Option B −0.110 t blanking-plate credit, all four cases close under full RSS: ZBO station-heritage battery +2.836 t, ZBO station-heritage battery engine-only +3.215 t, Passive +6.854 t, ZBO roll-out solar array +2.787 t (§2.5).
5. Later-flight delivery and installation of coolers, array and battery: feasibility **UNKNOWN**.
6. roll-out solar array wing dimensions: deployed length 19.4 m and stowed width 3.1 m PUBLISHED (roll-out solar-array supplier data sheet v1, 10-2-2025). Exact stowed roll diameter: **UNKNOWN** (~0.64 m canister, ENGINEERING ESTIMATE).
7. Station attitude on orbit and hull-wrap mass / delivered power: **UNKNOWN**.
8. Effect of array cells or radiator band on MLI performance: **UNKNOWN**.
9. ZBO hardware purchase cost: **UNKNOWN**.
10. Flag B, tanker supply pressure (Schematics Rev 1.2): still open.
11. Booster Station's own delivered per-litre orbit-fuel price: **UNKNOWN / GAP**.

### 8.2 Booster Station: open items added in the Rev 1.2 draft
1. Runtime beyond 31 days on the flight-class 90 K high-capacity cooler: **UNKNOWN**.
2. Flight-unit zero-g run: **UNKNOWN**.
3. Multi-unit BAC manifold and zero-g integration at 3.044 kW: **UNKNOWN**.
4. On-orbit cooler swap-out / replacement: **UNKNOWN**, not designed in.
5. Tanker cadence achievable against the 31-day window (0.795–0.838 days/tanker needed): **UNKNOWN**.
6. Effect of the all-in-shadow transfer rule on fill cadence: **UNKNOWN**.
7. Solar array mounting: docked Power Module, later-flight wings, or hull wrap: **WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop)**: deployable nose-cone stowage (§3.6).
8. Whether housekeeping stays on its own ring or moves onto the ZBO wings: **UNKNOWN**.
9. Mast / mount mass for the wings: **BOOKED (Rev 1.3)**: +0.250 t central (band 0.15–0.35 t, ENGINEERING ESTIMATE) in the ZBO roll-out solar array dry mass, 237.029 t (§2.4). Component masses of hull brackets, locks, harness and drive electronics remain **UNKNOWN** inside that estimate.
10. roll-out solar array wing mass: **DECIDED (Rev 1.3)**: hold 331 kg/wing (published roll-out solar-array wing mass) (0.662 t for 2 wings, PUBLISHED); the ~600 kg/wing secondary-source figure (REPORTED) kept as a sensitivity only.
11. Revision numbering of this draft against Option A Paper Rev 1.1: **DECIDED (24 Dec 2026, Craig Hoenderop)** — numbered Booster Station Paper Rev 1.2 and pushed to `Craignut/starship-station`.

### 8.3 Booster Station: items resolved and added in Rev 1.3
1. 21-engine full-RSS closure shortfall with the +4.8 t watch item reversed (historical 21-engine ZBO station-heritage battery −1.144 t): **RESOLVED (Rev 1.3)** by the 23-engine baseline, ZBO station-heritage battery +2.836 t full RSS.
2. 23-engine thrust-plate layout: **RESOLVED (Rev 1.3)**: Option A outer-ring layout, 3 centre + 10 inner + 10 outer, alternating 36° spacing on the 20-position outer ring.
3. Blanking-plate mass change from 12 to 10 plates: **RESOLVED (Rev 1.3)**: Option B credit −0.110 t (2 × 55 kg per plate mid) booked in the final rerun dry masses.
4. Zero-margin propellant sensitivity excludes tank-stretch / ullage dry-mass change; tank capacity for a reduced load not assessed: carried as a sensitivity limit only (§2.5).
5. Nose-cone clamshell / opening mechanism and internal nose-bay layout for the roll-out solar array wings: **WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop)**: reference medium-lift vehicle pneumatic latch + pusher baseline; working internal nose-bay layout (ENGINEERING ESTIMATE, §3.6). Separation-mechanism mass and fairing recovery-kit mass: the launch provider holds these values; this study does not have them. Not booked in the dry-mass ledger, so no value or band is given. Deployment: **suborbital jettison during ascent for fairing recovery** (decision 24 Dec 2026, Craig Hoenderop), timed to reference medium-lift vehicle's separation criterion (<1,135 W/m² free-molecular aero-thermal heating); post-LEO hinged retention dropped. Jettison heating-rate / crossing values: the launch provider holds these values; this study does not have them; reference medium-lift vehicle fairing separation basics are held as the datum; no further investigation or Tsiolkovsky staged-jettison rerun. Post-jettison canister thermal/plume environment: **UNKNOWN**. Detailed CAD still open.
6. ZBO roll-out solar array closure with the +0.250 t mount hardware booked (237.029 t, ~+2.537 t full RSS): DERIVED 1:1 mass-margin approximation only; exact 3-D rerun at this dry mass **not yet run**.
7. Exact stowed roll diameter of the roll-out solar array wings: **UNKNOWN**.

---

## 9. Methods and labels

### 9.1 Labels
Every number carries one tag. **PUBLISHED**: taken from a cited primary public source. **REPORTED**: taken from a secondary, independent or unverified public report. **DERIVED**: computed from labelled inputs. **ASSUMED**: a stated assumption, not a source value. **UNKNOWN**: not known, not sourced or not decided. **ENGINEERING ESTIMATE** in Booster Station sources is a stated engineering assumption. Figures are exact as computed.

Verification: `/workspace/fixall/booster-station/booster_station_active_cooling_rev1.0.py`, results `booster_station_active_cooling_rev1.0_results.json`. Model functions copied unchanged from `06_booster_zbo_closeout_rev1.2.py` and `ship_station_housekeeping_ascent.py`. The script reproduces file 06 Rev 1.2 exactly: 3.044 kW, 20.484 kWe, 18 / 20 units, 48.978 kW BOL, 51.814 kWh, 147.974 m², 4.276 t, 4.80 days, 228.566 t.

Rev 1.3 ascent and orbit-closure figures: `/workspace/mli-boiloff-repo/07_orbit_closure_rev1.3_23r_results.json` (final rerun with the Option B credit; Tsiolkovsky, our orbital mechanics and propulsion bot). The 21-engine historical comparison figures in §2.5 are from `/workspace/mli-boiloff-repo/07_orbit_closure_watch_raptor_sweep_results.json`.

Solar-array items: `/workspace/solar-array-pin/Booster_Station_Solar_Array_PinDown_24Dec2026.md`.

Nose-cone opening mechanism: reference medium-lift vehicle fairing mechanics from the reference medium-lift vehicle user's guide (April 2020); scaling and sources in `/workspace/fixall/booster-station/falcon-fairing/Booster_Station_Falcon9_Fairing_Baseline_Note_24Dec2026.md`. The separation-mechanism mass, fairing recovery-kit mass and jettison heating-rate / crossing values: the launch provider holds these values; this study does not have them. They are not booked in the dry-mass ledger. Nose-cone deployment decision (24 Dec 2026, Craig Hoenderop): suborbital jettison during ascent for fairing recovery. The Booster Station states at T+195 s and T+222 s are a DERIVED in-memory replay of the saved Rev 1.3 ZBO roll-out solar array steering solution (`/workspace/op7/rev13_raw.json`) in `ascent3d.py`; the model has no heating calculation. Jettison heating-rate / crossing values: the launch provider holds these values; this study does not have them; reference medium-lift vehicle fairing separation basics are held as the datum; no further investigation or Tsiolkovsky staged-jettison rerun. The booked-mount ZBO roll-out solar array margins are DERIVED 1:1 mass-margin approximations from the JSON ZBO roll-out solar array margin (+2.787 t at 236.779 t), not JSON rerun results.

---

## 10. Sources and revision history

### 10.1 Sources
- `/workspace/ship-station-scoping/Booster_Station_Option_A_Paper_1Dec2026.txt` (text of the 1 Dec 2026 PDF; GitHub Craignut/starship-papers).
- `/workspace/ship-station-scoping/Option_A_Booster_Station_Schematics_Rev1.1_6Dec2026.txt` (MLI 1,763 m² / 1.32 t; 2,044 m² leak basis).
- `/workspace/ship-station-scoping/Booster_Station_Option_A_Paper_Rev1.1.md` (22 Dec 2026, local).
- `/workspace/mli-boiloff-repo/06_Active_Zero_Boiloff_Cryocooler_Sizing_Rev1.2.md` and `06_booster_zbo_closeout_rev1.2_results.json`.
- `/workspace/mli-boiloff-repo-backup-1046/06_Active_Zero_Boiloff_Cryocooler_Sizing_Rev1.0.md` (internal Rev 1.1).
- `/workspace/mli-boiloff-repo/07_Zero_Fuel_Evap_Closure_And_Packaging_Rev1.0.md`, `08_ZBO_Solar_Array_Packaging_Trade_Rev1.0.md`.
- `/workspace/fixall/02_Passive_Boiloff_Daily_Costing_Rev1.2.md`; `/workspace/mli-boiloff-repo-backup-1046/04_Bare_Ship_vs_MLI_Never_Fills_Comparison_Rev1.1.md` (38 / 39 visits).
- `/workspace/records/Booster_Station_Orbital_Propellant_Price_and_Refill_Cost_Addendum_Rev1.0.md`.
- `/workspace/fixall/starship-station/Ship_Station_Paper_Draft_Rev1.2.md` (structure and method only).
- `/workspace/fixall/starship-station/Ship_Station_Housekeeping_And_Ascent_Check_Rev1.0.md` (housekeeping method).
- `/workspace/mli-boiloff-repo/07_orbit_closure_rev1.3_23r_results.json` (Rev 1.3 closure source: final 23-engine ascent and orbit-closure rerun with the +4.8 t watch item reversed, the Option B −0.110 t blanking-plate credit and the Option A outer-ring layout; Tsiolkovsky, our orbital mechanics and propulsion bot).
- `/workspace/mli-boiloff-repo/07_orbit_closure_watch_raptor_sweep_results.json` (earlier 23-engine sweep without the Option B credit, and 21-engine historical comparison; Tsiolkovsky, our orbital mechanics and propulsion bot).
- `/workspace/fixall/booster-station/Booster_Station_Paper_Draft_Rev1.2.md` (Rev 1.2 local draft, unchanged).
- `/workspace/solar-array-pin/Booster_Station_Solar_Array_PinDown_24Dec2026.md` (Rev 1.3: solar-array pin-down of wing mass, mount hardware mass and carriage path).
- the launch provider, reference medium-lift vehicle user's guide, April 2020 (fairing 5.2 m × 13.2 m; mechanical latches along the vertical seam, high-pressure helium latch release, four pneumatic pushers; fairing deploy T+195 s LEO / T+222 s GTO sample timelines).
- Wikipedia, "reference medium-lift vehicle", citing a secondary launch-vehicle reference (fairing approximately 1,900 kg, REPORTED).
- Published fairing-separation supplier papers, EUCASS 2019-745 and EUCASS 2023-395, low-shock payload-fairing separation systems (no hardware mass given).
- `/workspace/fixall/booster-station/falcon-fairing/Booster_Station_Falcon9_Fairing_Baseline_Note_24Dec2026.md` (research and scaling note).

### 10.2 Revision history
- 1 Dec 2026: Booster Station Option A paper, first issue (PDF), passive, zero cryocoolers.
- 22 Dec 2026: Option A Paper Rev 1.1 (local), MLI + active cryocoolers working baseline.
- 24 Dec 2026: Booster Station Active Cooling Paper Draft Rev 1.2 (`Craignut/starship-station`). Parallel to Ship Station Rev 1.3; 31-day conservative demonstrated floor (not a replacement schedule); 6-month unproven sensitivity; fill-cadence caveat; N+2; replacement and array mounting UNKNOWN. No PDF.
- **24 Dec 2026: Booster Station Active Cooling Paper Draft Rev 1.3 (published to `Craignut/starship-station`).** Engine configuration moved from 21 to 23 sea-level Raptor 3 (10 of 33 positions blanked instead of 12; zero vacuum Raptors; sea-level Raptor 3s fly the entire mission including Hohmann circularisation). §2.2 +4.8 t watch item reversed (−1.80 t methane wall cut and −3.00 t slow-fill vaporiser credit back in dry mass). 23-engine 3-D ascent and orbit-closure rerun by Tsiolkovsky, our orbital mechanics and propulsion bot, folded in (§2.5): all four reversed cases close under full RSS. New §1.4, §2.5 and §8.3. Final rerun with the Option A outer-ring layout (3 centre + 10 inner + 10 outer, alternating 36°) and the Option B blanking-plate credit −0.110 t folded in from `/workspace/mli-boiloff-repo/07_orbit_closure_rev1.3_23r_results.json`: ZBO station-heritage battery 236.696 t dry, +2.836 t full RSS. Three solar-array items folded in on Craig Hoenderop's approval: 331 kg/wing (published roll-out solar-array wing mass) held (the ~600 kg/wing secondary-source figure sensitivity only); +0.250 t mount hardware booked, ZBO roll-out solar array 237.029 t, ~+2.537 t full RSS by 1:1 approximation; deployable nose-cone stowage set as the carriage path. Nose-cone opening mechanism baseline set to reference medium-lift vehicle pneumatic latch + pusher mechanics; separation-mechanism mass, fairing recovery-kit mass and jettison heating-rate / crossing values: the launch provider holds these values; this study does not have them; unbooked. Nose-cone deployment decided: suborbital jettison during ascent for fairing recovery; post-LEO hinged retention dropped. No PDF.
- **25 Dec 2026: Booster Station Active Cooling Paper Draft Rev 1.4 LOCAL DRAFT (this file).** Pass 4 clock-302 single-line fuel-exchange ports, bare-metal keyed LOX / LCH4 QD couplers, solar arrays and Raptor 3 methalox plume recorded in §3.7; chronological Booster Station render index (§13); pipework / QD schematic status and fresh Blender orthographic schematic list (§14); brand and manufacturer names replaced by generic classes. Local only: not published, not pushed to GitHub, not locked, no PDF.
- **25 Dec 2026 (1:52 PM AEDT direction, Craig Hoenderop): Booster Station Active Cooling Paper Draft Rev 1.5 (published to `Craignut/starship-station` with PDF).** Propellant / docking layout moved from the Pass 4 clock-302° single line (aft 8 m and forward 38 m) to the clean Rev 1.5 V3-mimic leeward 180° baseline: two outer side chines only at 75° / 255° (zero centre downrunners on Booster Station), single split LCH4 / LOX QD plate dead-centre leeward at 180° (z = 2.6–3.5 m), and four docking / locating ports (forward 140° / 220° at z ≈ 34.5 m, aft 156° / 204° at z ≈ 2.55 m). New §3.8; §3.7 Pass 4 layout marked superseded. Verified Rev 1.5 schematics S1–S6 referenced in §13 and §14. Rev 1.4 local draft kept unchanged. Not locked.

---

## 11. Booster Station: working conclusions (Rev 1.3, working baseline, not locked)

1. **Primary working baseline: MLI + active cryocoolers, targeting as close to zero boil-off as is practicable.** Not locked. Passive MLI (0.89 t/day) kept as the reference case.
2. Cancelling the Booster Station's own 3.044 kW leak takes 20.484 kWe (90 K cryocooler), 18 units required; N+2 = 20 installed.
3. ZBO hardware adds 4.276 t (station-heritage, model array); dry mass 224.3 t → 228.566 t; with 2 roll-out solar array 228.649 t (21-engine basis, watch item not reversed; Rev 1.3 dry masses in §2.5).
4. Power: 2 roll-out solar array wings (56.0 kW BOL) cover the plant: **YES**, spare 7.022 kW with housekeeping on its own ring, 3.436 kW if housekeeping moves onto the wings. Carriage path: deployable nose-cone stowage, WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop).
5. Demonstrated floor (not a schedule): 31 days / 744 h provisional conservative floor; coolers are an experiment (may run 6 months, 1 year, or 5 years; anything beyond 31 days is a bonus, no 1-month swap-out implied). 27.59 t saved in the first 31 days, worth US$24.831M–$28.142M (US$90.0M/launch) or US$0.993M–$1.126M (Scenario C). Full added mass repaid in 6.37 days (N+2).
6. Fill: 37–39 tankers for 3,650 t; inside 31 days needs a tanker every 0.795–0.838 days; at 1/week the fill takes 37–39 weeks.
7. 6-month run of the flight-class 90 K unit: **UNKNOWN**. On-orbit cooler replacement: **UNKNOWN**.
8. Rev 1.3: **23 sea-level Raptor 3 engines** (10 of 33 positions blanked, zero vacuum Raptors), liftoff thrust 5,750 tf; Option A outer-ring layout (3 centre + 10 inner + 10 outer, alternating 36°), §2.2 **+4.8 t watch item reversed**, and Option B blanking-plate credit −0.110 t. Primary baseline ZBO station-heritage battery at 236.696 t dry reaches 400 × 400 km with +10.671 t nominal and **+2.836 t** full-RSS propellant margin: **YES, closes**. ZBO station-heritage battery engine-only +3.215 t, Passive +6.854 t, ZBO roll-out solar array +2.787 t full RSS: all **YES**. Zero extra liftoff propellant needed (zero-margin load 3,598.609 t installed).
9. Solar array: 331 kg/wing (published roll-out solar-array wing mass) held (0.662 t for 2 wings); +0.250 t vehicle-side mount hardware booked, ZBO roll-out solar array dry mass 237.029 t, full-RSS margin ~+2.537 t (DERIVED 1:1 approximation; exact JSON rerun at 236.779 t: +2.787 t). Deployable nose-cone stowage inside the 10 m von Kármán nose cone, zero external wing drag on ascent. Nose-cone opening: reference medium-lift vehicle pneumatic latch + pusher baseline, WORKING BASELINE SET (Rev 1.3, 24 Dec 2026, Craig Hoenderop); separation-mechanism mass and fairing recovery-kit mass: the launch provider holds these values; this study does not have them; unbooked in the dry-mass ledger. Deployment: suborbital jettison during ascent for fairing recovery (decision 24 Dec 2026, Craig Hoenderop); reference medium-lift vehicle fairing separation basics held as the datum, no further investigation or Tsiolkovsky staged-jettison rerun.

---

## 12. Booster Station vs Ship Station divergence table

Ship Station column: Ship Station orbital depot paper Rev 1.3 (`Ship_Station_Paper_Draft_Rev1.3.md`, 24 Dec 2026), matching the column header. The earlier citation of `Ship_Station_Paper_Draft_Rev1.2.md` is superseded by this cross-reference sync (25 Dec 2026). The Ship Station active-cooling paper is a separate document (published Rev 1.6; Rev 1.7 local draft) and is not the source of this column. Booster Station column: this draft and its verification script.

| Parameter | Booster Station (Rev 1.3) | Ship Station (Rev 1.3) |
|---|---|---|
| Vehicle | Stripped Super Heavy, 9 m × 78 m, 23 sea-level Raptor 3 (Rev 1.3) | Starship Block 2 Ship, 9 m × 52.1 m |
| Propellant capacity | 3,650 t (PUBLISHED) | 1,500 t (REPORTED, Block 2) |
| LOX / LCH4 split | 2,846.92 t / 803.08 t (DERIVED, MR 3.545) | 1,170 t / 330 t (REPORTED) |
| MLI blanket area / mass | 1,763 m² / 1.32 t | 950 m² / 0.708 t |
| Leak area basis | 2,044 m² | 950 m² |
| Heat leak | 3.044 kW (1,727.7 W LOX + 1,316.3 W LCH4) | 1.95 kW (1,095.8 W LOX + 854.2 W LCH4) |
| Passive boil-off | 0.89 t/day (1,098.6 L/day) | 0.60 t/day (723.0 L/day) |
| Cryocooler input, 90 K cryocooler | 20.484 kWe | 13.099 kWe |
| Coolers N / N+1 / N+2 | 18 / 19 / 20 | 12 / 13 / 14 |
| ZBO array BOL | 48.978 kW | 31.32 kW |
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
| 31-day value, US$90.0M/launch | US$24.831M–$28.142M | US$16.74M–$18.97M |
| 31-day value, Scenario C | US$0.993M–$1.126M | US$0.670M–$0.759M |
| 180-day propellant saved (unproven) | 160.2 t | 108.0 t |
| Full-fill tanker count | 37 nominal; 38–39 with fill losses | 15–17 |
| Cadence to fill inside 31 days | 1 tanker every 0.795–0.838 days | 1 tanker every 1.8–2.1 days |
| Fill duration at 1 tanker/week | 37–39 weeks | 15–17 weeks (3.5–4 months) |
| Array deployment | Rev 1.3 working baseline: deployable nose-cone stowage (10 m von Kármán nose cone), zero external wing drag on ascent; opening mechanism baseline reference medium-lift vehicle pneumatic latch + pusher; separation-mechanism and recovery-kit masses: the launch provider holds these values; this study does not have them; unbooked; deployment: suborbital jettison during ascent for fairing recovery | Nose-bay mast; rigid aft-hinged mast NO; forward-hinged flip YES by geometry |
| Orbit closure with ZBO | YES, 23 engines, +4.8 t reversed, −0.110 t Option B: +2.836 t full RSS at 236.696 t (historical 21 engines, watch item not reversed: +3.430 t full RSS at 228.566 t) | UNKNOWN, not computed |
| On-orbit cooler replacement | UNKNOWN | UNKNOWN |

---

## 13. Booster Station: render and drawing index (chronological, earliest first; Booster Station visuals only)

Order is by document date / file time (AEDT). Files restored to the box on 23 Dec 2026 20:09–20:10 AEDT carry that file time, so their order follows the revision dates printed on the drawings. No Ship Station visual is listed here.

| # | Date (AEDT) | Visual | Path | Status against 25 Dec 2026 Pass 4 baseline |
|---|---|---|---|---|
| 1 | 1 Dec 2026 | Booster Station Option A paper, Figure 1 concept view | `Craignut/starship-papers/Booster_Station_Option_A_Paper_1Dec2026.pdf` | Historical (21 engines, passive MLI) |
| 2 | 29 Nov 2026 (file time 23 Dec 2026 restore) | Booster Station approach renders (clean, credited, annotated) | `/workspace/renders/booster-station/final/` | Historical |
| 3 | 29 Nov 2026 (file time 23 Dec 2026 restore) | Tile 3: QD and damper cutaway, side elevation, fill-time chart, combined PDF | `/workspace/renders/booster-station/tile3/` | Historical; QD cutaway shows generic slip QD, not bare-metal keyed couplers |
| 4 | 6 Dec 2026 | Booster Station Option A Schematics Rev 1.0 and Rev 1.1, sheets 1–8 | `/workspace/option-a-schematics/`; Rev 1.1 PDF on `Craignut/starship-papers` | Stale: sheet 2 shows 21 engines; sheet 3 shows forward-skirt solar ring; sheet 4 shows ports on the leeward docking side (clock 270 in the render scene), not 302; sheet 5 shows 0.20 m lines |
| 5 | 11 Dec 2026 | Booster Station Option A Schematics Rev 1.2, sheets 1–8 | `/workspace/station-publish/Option_A_Booster_Station_Schematics_Rev1.2_11Dec2026.pdf` | Stale: same sheet 2, 3 and 4 issues; sheet 5 updated to 0.25 m LOX and CH4 lines |
| 6 | 24 Dec 2026 10:01 | Booster Station Rev 1.2 solar-array render, pass 1 | `/workspace/renders/booster-station-solar-rev12/booster_station_solar_rev12_1600x900.png` (+ 2560×1440) | Superseded by pass 3 |
| 7 | 24 Dec 2026 10:30 | Booster Station Rev 1.2 solar-array render, pass 2 | `/workspace/renders/booster-station-solar-rev12/booster_station_solar_rev12_p2_1600x900.png` (+ 2560×1440) | Superseded by pass 3 |
| 8 | 24 Dec 2026 10:55 | Booster Station Rev 1.2 solar-array render, pass 3 | `/workspace/renders/booster-station-solar-rev12/booster_station_solar_rev12_p3_1600x900.png` (+ 2560×1440) | Solar-array still; ports at clock 270 |
| 9 | 24 Dec 2026 18:57–18:58 | Booster Station Rev 1.3 animation, pass 1 (3 keyframes + 720p video) | `/workspace/renders/booster-station-rev13-anim/booster_station_rev13_anim_720p.mp4` | Superseded |
| 10 | 24 Dec 2026 19:57 | Booster Station Rev 1.3 animation, pass 2 (11 keyframes + 720p video) | `/workspace/renders/booster-station-rev13-anim/booster_station_rev13_anim_p2_720p.mp4` | Superseded; ports at clock 270 |
| 11 | 24 Dec 2026 21:03 | Booster Station Rev 1.3 animation, pass 3 (720p video) | `/workspace/renders/booster-station-rev13-anim/booster_station_rev13_anim_p3_720p.mp4` | Bare-metal keyed couplers and multi-layer methalox plume introduced; ports at clock 270 |
| 12 | 25 Dec 2026 (render started 12:15) | Booster Station Pass 4 animation (ports on clock 302) | `/workspace/renders/booster-station/pass4_anim_20261225/` | Pass 4 animation rendered (720p file time 13:07); clock-302° port layout superseded by Rev 1.5 (rows 13–18) |
| 13 | 25 Dec 2026 13:26 | Booster Station Rev 1.5 schematic S5, solar-array wings and power routing | `renders/booster-station/05_booster_station_s5_solar_array_power_routing.png` | Solar baseline unchanged; harness route UNKNOWN |
| 14 | 25 Dec 2026 13:34 | Booster Station Rev 1.5 schematic S2, keyed QD plate at 180° leeward | `renders/booster-station/02_booster_station_s2_keyed_qd_plate_180_leeward.png` | Split LCH4 / LOX plate at 180°, z 2.6–3.5 m; left-vs-right assignment UNKNOWN |
| 15 | 25 Dec 2026 13:35 | Booster Station Rev 1.5 schematic S3, external chines and propellant pipework | `renders/booster-station/03_booster_station_s3_external_chines_and_pipework.png` | Outer side chines 75° / 255° only; external routing UNKNOWN |
| 16 | 25 Dec 2026 13:35 | Booster Station Rev 1.5 schematic S6, propellant transfer flow schematic | `renders/booster-station/06_booster_station_s6_transfer_flow_schematic.png` | Pressure-fed, shadow-only, 0.25 m lines; Flag B and ZBO return route UNKNOWN |
| 17 | 25 Dec 2026 13:35 | Booster Station Rev 1.5 schematic S4, internal propellant transfer pipework | `renders/booster-station/04_booster_station_s4_internal_propellant_pipework.png` | Internal routing from the 180° plate UNKNOWN |
| 18 | 25 Dec 2026 13:42 | Booster Station Rev 1.5 schematic S1, V3 leeward (180°) port alignment | `renders/booster-station/01_booster_station_s1_v3_leeward_port_alignment.png` | Replaces clock-302° layout; outer side chines only, no centre downrunners |

---

## 14. Booster Station: pipework, plumbing, connector and QD schematic status, and Rev 1.5 schematics (25 Dec 2026)

### 14.1 Existing Booster Station pipework / plumbing / connector / QD schematics

| Existing schematic | Date | What it shows | Fault against Pass 4 baseline |
|---|---|---|---|
| Schematics Rev 1.1 sheet 4, "QD port locations and docking geometry, tanker alongside" (and Rev 1.0 sheet 4) | 6 Dec 2026 | Side-by-side docking; aft drogues + QD at 8 m, forward drogues at 38 m, fore QD point 38 m; section at x ≈ 8 m with QD plate between the pair | No clock angle stated; ports drawn on the leeward docking face (clock 270 in the render scene). No 302° line. Couplers not shown as bare-metal keyed LOX / LCH4 halves. 2D drawing-package style, not a Blender orthographic schematic |
| Schematics Rev 1.2 sheet 4 | 11 Dec 2026 | Same as Rev 1.1 sheet 4 | Same faults |
| Schematics Rev 1.1 sheet 5, "Propellant transfer flow schematic: pressure-fed, shadow-only" | 6 Dec 2026 | Block flow: tanker LOX / CH4 lines → mid-body QD plate → station fill paths → tanks; 0.20 m lines | Block diagram only; no external or internal pipe routing, no clock; 0.20 m bore superseded by 0.25 m |
| Schematics Rev 1.2 sheet 5 | 11 Dec 2026 | Same block flow with 0.25 m LOX and CH4 lines | Block diagram only; no routing, no clock |
| Schematics Rev 1.1 / Rev 1.2 sheet 1, side elevation | 6 / 11 Dec 2026 | Aft drogue pair + QD plate @ 8 m, forward drogue pair + QD @ 38 m, outer down-runners | 21 sea-level Raptor 3; no clock; no pipework |
| Schematics Rev 1.1 / Rev 1.2 sheet 3, "Forward-skirt solar ring detail" | 6 / 11 Dec 2026 | Flush 0.70 m solar ring on the forward skirt, "No wings" | Superseded by Rev 1.3 nose-cone-stowed roll-out wings; no solar-array power routing |
| Tile 3, "pressure-balanced QD and controlled-force drogue damper, schematic cutaway" | 29 Nov 2026 | Generic pressure-balanced slip QD (one of two: LOX and methane), drogue damper | Not the bare-metal keyed `qd_lox` / `qd_ch4` geometry; banner and credit carry an organisation name |

No existing Booster Station schematic shows the clock-302 single-line port alignment, the bare-metal keyed couplers, external/internal propellant pipe routing, or solar-array power routing.

### 14.2 Fresh deterministic Blender (bpy) orthographic engineering schematics required for Booster Station

All to be built with the deterministic Blender 3D CAD and Python pipeline, orthographic views, Booster Station only, zero brand names, "Craig, engineer" credit, not locked until Craig Hoenderop signs off.

| # | Required schematic | Views | Must show | Open inputs |
|---|---|---|---|---|
| S1 | Booster Station fuel-exchange port clock alignment, Pass 4 | Aft-looking cross-sections at x = 8 m and x = 38 m; side elevation of the port line | Single-line clock 302 port centreline for aft and forward stations; old clock 270 line as a ghost reference; clock-255 and clock-75 chines; LCH4 coupler body at 298.68 and LOX coupler body at 305.32; +32° roll arrow; drogue pair ±1.25 m | Clearance from rolled port hardware to clock-255 chine: UNKNOWN |
| S2 | Booster Station bare-metal keyed propellant QD couplers | Front (face-on) and side orthographic views of each coupler; plate view | `qd_lox`: round body, recessed bore step, hexagonal keying collar. `qd_ch4`: round body, raised centre boss, round collar with two opposed alignment-pin lugs. Bare-metal finish, no colour coding. QD plate on pedestal between the drogues | Coupler bore, seal and internal design: UNKNOWN |
| S3 | Booster Station external propellant transfer pipework | Side elevation and cross-sections at the QD plates | External runs from the aft (8 m) and forward (38 m) QD plates along the clock-302 line; doubler bands; relation to the outer down-runners | External line routing and lengths: UNKNOWN (not drawn in any existing sheet) |
| S4 | Booster Station internal propellant transfer pipework | Longitudinal cutaway; cross-sections | Internal LOX and LCH4 lines from each QD plate to the LOX and CH4 fill paths and tanks; 0.25 m LOX and CH4 line bore (Schematics Rev 1.2 baseline, 11 Dec 2026); valves | Internal routing, valve positions, line lengths: UNKNOWN |
| S5 | Booster Station solar-array and interface routing | Nose-bay cutaway; forward-end view | Two stowed roll-out wing canisters on the nose-bay bulkhead frame (x = 69.15 m and 70.35 m), clamshell split on clocks 0/180, deployed wings along ±Z; power harness route from wing roots to the ZBO cryocooler and housekeeping loads | Harness route, SADA position, canister retention hardware: UNKNOWN |
| S6 | Booster Station propellant transfer flow schematic, updated | Orthographic block / flow sheet | Pressure-fed, shadow-only flow with 0.25 m lines, keyed bare-metal LOX and LCH4 couplers at the clock-302 ports | Tanker supply pressure Flag B (Schematics Rev 1.2 sheet 8): not settled |

---


### 14.3 Rev 1.5 V3-mimic schematics delivered (25 Dec 2026)

The six fresh schematics required in §14.2 were built for the Rev 1.5 leeward 180° layout. Directory: `renders/booster-station/`. Listed chronologically by file time (earliest first); Booster Station visuals only. §14.2 is kept as the Rev 1.4 requirement list, written for the clock-302° layout.

| Order | File time (AEDT) | Sheet | File | What it shows | Still UNKNOWN on the sheet |
|---|---|---|---|---|---|
| 1 | 13:26 | S5 | `05_booster_station_s5_solar_array_power_routing.png` | Nose-bay stowed canisters; two deployed 19.4 m wings; solar baseline unchanged | Power harness route, battery and harness lengths |
| 2 | 13:34 | S2 | `02_booster_station_s2_keyed_qd_plate_180_leeward.png` | Split QD plate at 180°, z 2.6–3.5 m, main connectors ~3.0 m; bare-metal keyed LOX and LCH4 couplers; flanked by aft docking 156° / 204° | Left-vs-right LCH4 / LOX assignment; coupler bore, seals, internal design |
| 3 | 13:35 | S3 | `03_booster_station_s3_external_chines_and_pipework.png` | Leeward side elevation and aft-looking sections; outer side chines 75° / 255° only | External pipework / QD routing, supports, lengths; any chine pipework route |
| 4 | 13:35 | S6 | `06_booster_station_s6_transfer_flow_schematic.png` | Pressure-fed, shadow-only block flow, 0.25 m lines, both couplers on the single 180° plate; ZBO cryocoolers 90 K, 18 + 2 spare | Tanker supply pressure Flag B; internal routing; ZBO return route and cooler locations |
| 5 | 13:35 | S4 | `04_booster_station_s4_internal_propellant_pipework.png` | Longitudinal cutaway; LOX tank ~3.66–42 m, LCH4 tank ~42–68 m; schematic internal 0.25 m lines | Internal routing, valve positions, downcomer route and line lengths |
| 6 | 13:42 | S1 | `01_booster_station_s1_v3_leeward_port_alignment.png` | Aft-looking sections at the aft skirt and z 34.5 m, leeward side elevation, aft close-up; outer side chines 75° / 255°, 180° split plate, docking 140° / 220° forward and 156° / 204° aft | — |

---

## 15. Booster Station: Rev 1.4 local draft open items (25 Dec 2026)

1. Pass 4 animation: render in progress at the time of this draft; QA and Craig Hoenderop review **[PENDING]**.
2. Craig Hoenderop's sign-off on the clock-302 port line: **UNKNOWN** in the written records checked.
3. Clearance between clock-302 port hardware and the clock-255 chine: **UNKNOWN**.
4. Keyed bare-metal QD coupler bore, seals and internal design: **UNKNOWN**.
5. External and internal propellant pipe routing: **UNKNOWN**; fresh schematics S3 and S4 required.
6. Solar-array harness / power routing: **UNKNOWN**; fresh schematic S5 required.
7. Vehicle and engine designations (Starship, Super Heavy, Raptor 3) and organisation names inside file names are kept in this draft. Whether the zero-brand rule also removes vehicle and engine designations: **UNKNOWN**, for Craig Hoenderop's decision.
8. §12 divergence table cited `Ship_Station_Paper_Draft_Rev1.2.md` while its column header says Ship Station Rev 1.3. Synced 25 Dec 2026 in this local draft: the §12 citation now names the Ship Station orbital depot paper Rev 1.3. No Ship Station figure in the table is changed.
9. Preamble said the Ship Station paper is "now at Rev 1.3" (written 24 Dec 2026). Synced 25 Dec 2026 in this local draft: the preamble now names the Ship Station orbital depot paper (Rev 1.3) and the Ship Station active-cooling paper (published Rev 1.6; Rev 1.7 local draft) separately.
10. Sections 4, 5 and 7 remain not yet written, as in Rev 1.3.

## 16. Booster Station: Rev 1.5 local draft open items (25 Dec 2026)

1. Tanker supply pressure, Flag B: **UNKNOWN**.
2. External pipework / QD routing, supports and lengths: **UNKNOWN**.
3. Internal routing from the 180° split QD plate into the tanks, valve positions and line lengths: **UNKNOWN**.
4. ZBO return route and cooler locations: **UNKNOWN**.
5. Left-vs-right LCH4 / LOX assignment on the split plate: **UNKNOWN**.
6. Official dimension and reason for the wider forward (140° / 220°) vs narrower aft (156° / 204°) docking spacing: **UNKNOWN**.
7. Outer side chine length along the booster: **UNKNOWN** in this draft.
8. Solar-array power harness route: **UNKNOWN**.
9. Rev 1.4 open items 4, 7 and 10 remain open; Rev 1.4 items 2 and 3 (clock-302° sign-off and clock-255 chine clearance) are superseded by the 180° layout.

---

## 17. Booster Station: Rev 1.5 schematics S1–S6 (sheets in order 01 to 06; Booster Station visuals only)

The six Rev 1.5 V3-mimic schematic sheets, embedded in sheet order 01 to 06. Each sheet footer reads "Booster Station | Rev 1.5 local draft | 25 Dec 2026 | Not locked"; the sheets are published as delivered and are not locked.

### Sheet 01 — Booster Station S1 — V3 leeward (180°) port alignment

![Booster Station Rev 1.5 schematic S1 — V3 leeward (180°) port alignment](renders/booster-station/01_booster_station_s1_v3_leeward_port_alignment.png)

### Sheet 02 — Booster Station S2 — Keyed QD plate at 180° leeward

![Booster Station Rev 1.5 schematic S2 — Keyed QD plate at 180° leeward](renders/booster-station/02_booster_station_s2_keyed_qd_plate_180_leeward.png)

### Sheet 03 — Booster Station S3 — External chines and propellant pipework

![Booster Station Rev 1.5 schematic S3 — External chines and propellant pipework](renders/booster-station/03_booster_station_s3_external_chines_and_pipework.png)

### Sheet 04 — Booster Station S4 — Internal propellant transfer pipework

![Booster Station Rev 1.5 schematic S4 — Internal propellant transfer pipework](renders/booster-station/04_booster_station_s4_internal_propellant_pipework.png)

### Sheet 05 — Booster Station S5 — Solar-array wings and power routing

![Booster Station Rev 1.5 schematic S5 — Solar-array wings and power routing](renders/booster-station/05_booster_station_s5_solar_array_power_routing.png)

### Sheet 06 — Booster Station S6 — Propellant transfer flow schematic

![Booster Station Rev 1.5 schematic S6 — Propellant transfer flow schematic](renders/booster-station/06_booster_station_s6_transfer_flow_schematic.png)
