# Ship Station Paper Draft, Rev 0.3

**Craig, engineer** | **Rev 0.3 (14 Dec 2026, AEDT)** | DRAFT: sections 1–3 and 8–10 in progress; sections 4–7 not yet written

*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

**Rev 0.3 (14 Dec 2026, AEDT):** Vehicle designation corrected to match the Block 2 load baseline, approved by Craig Hoenderop. Before: "Starship V3 Ship" (Preamble; §1.1), "a V3 Ship dry mass" and "the V3 Ship" (§2.2). After: "Starship Block 2 Ship (Ship 33 class)" (Preamble; §1.1), "a Block 2 Ship dry mass" and "the Block 2 Ship" (§2.2). Why: the paper is stated on a Block 2 basis (Craig, 14 Dec 2026); the V3 wording was carried over from the Nov 2026 paper and not updated. Not changed: the 172 ± 5.3 t dry mass (IFT-12, Block 3 Ship) stays as-is and is flagged, as no Block 2 dry-mass source exists. Known faults left in place: dome reason (§2.1, §8.1 item 5), figures still on 1,530.0 t, and the old GitHub notes (Fault 1, §10.1). **Audit fixes (14 Dec 2026, AEDT, Rev 0.3 kept):** §1.2 note on the Nov 2026 split, before "is replaced here by the volume-derived split above", after "is not used. The baseline split is the REPORTED 1,170 t LOX / 330 t LCH4 above; the volume-derived split in the table is a cross-check only." Fault 4, before "the 1,530.0 t assumes 1 atm boiling-point density", after "the 1,530.0 t volume-derived cross-check (not the 1,500 t baseline) assumes 1 atm boiling-point density". Why: both contradicted the REPORTED 1,500 t baseline (error audit, 14 Dec 2026). Wording only; no figures changed. **Audit fixes 2 (14 Dec 2026, AEDT, Rev 0.3 kept):** boil-off split (§3, line 124) before 465.7 kg/day LOX (408.2 L) + 134.3 kg/day LCH4 (318.2 L) = 726.4 L/day on the old 1,530.0 t proportions, after 468.0 kg/day LOX (410.2 L) + 132.0 kg/day LCH4 (312.8 L) = 723.0 L/day on the REPORTED 1,170 t LOX / 330 t LCH4 baseline; headline table (line 41) 726.4 L/day → 723.0 L/day; line 65 citation of file 01 Rev 1.2 labelled local-only. Why: error audit, 14 Dec 2026; total stays 0.60 t/day. **Audit fix 3 (14 Dec 2026, AEDT, Rev 0.3 kept):** headline table (line 41) before 0.0392 %/day of 1,530.0 t, after 0.0400 %/day of 1,500 t (0.60 t/day ÷ 1,500 t, REPORTED baseline). Why: fault flagged after audit fixes 2; Craig Hoenderop asked for the fix.

**Rev 0.2 publication update (14 Dec 2026, AEDT):** Title set to "Ship Station Paper Draft, Rev 0.2" (approved by Craig Hoenderop). Ship Station load moved to the REPORTED Block 2 current baseline per Craig Hoenderop (reported figures over derived). Before: 1,530.0 t (1,187.6 t LOX + 342.4 t LCH4), DERIVED from tank volumes. After: 1,500 t (1,170 t LOX + 330 t LCH4), REPORTED, Block 2 (Wikipedia and Coracle Research, quoting SpaceX's April 2024 announcement; the SpaceX original was not found). Boil-off 0.60 t/day: before, current baseline, DERIVED; after, the same 0.60 t/day, DERIVED, accepted by Craig Hoenderop (14 Dec 2026). Why: Craig's calls, 14 Dec 2026. Figures computed on 1,530.0 t were not recomputed in this revision.

**Revision history:**

- **Rev 0.3 (14 Dec 2026, AEDT):** vehicle designation "Starship V3 Ship" / "V3 Ship" → "Starship Block 2 Ship (Ship 33 class)" / "Block 2 Ship" in the Preamble, §1.1 and §2.2; Block 3 dry mass flagged, not changed. Audit fixes (wording only): §1.2 Nov 2026 split note and Fault 4 aligned with the 1,500 t baseline. Audit fixes 2: boil-off split and headline moved to 723.0 L/day on the 1,170 / 330 t baseline; line 65 citation labelled local-only. Audit fix 3: line 41 percentage moved to 0.0400 %/day of 1,500 t. See the revision line at the top.
- **Rev 0.2 publication update (14 Dec 2026, AEDT):** title set to "Ship Station Paper Draft, Rev 0.2" (approved by Craig Hoenderop); load 1,530.0 t (1,187.6 t LOX + 342.4 t LCH4, DERIVED) → 1,500 t (1,170 t LOX + 330 t LCH4, REPORTED, Block 2); 0.60 t/day boil-off marked accepted by Craig Hoenderop. See the revision line at the top. First version published to GitHub.
- **Rev 0.2 (14 Dec 2026, AEDT):** reordered to the originally scoped outline and recorded the dome-wrap confirmation.
  - *Section reorder:* before, Rev 0.1 order "1 Title and introduction · 2 Design basis and assumptions · 3 Mass budget · 4 MLI process and boil-off · 5 Bare-ship baseline · 6 Tanker fill counts · 7 Propellant cost · 8 Propellant transfer (open) · 9 Uncertainties and falsification · 10 Methods and sources" → after, scoped order "1 The vehicle · 2 Mass · 3 The MLI process · 4 Bare Ship baseline · 5 Fill counts · 6 Cost · 7 Propellant transfer (optional) · 8 Uncertainties · 9 Methods and labels · 10 Sources and revision history". Why: Craig asked for the originally scoped outline. The Rev 0.1 introduction material became an unnumbered preamble; all existing content kept; headings and cross-references renumbered.
  - *Dome-wrap confirmation:* before, 950 m² current baseline with a 724 m² / 0.54 t barrel-only alternative, and dome insulation not settled → after, 950 m² MLI area (barrel plus both domes) confirmed: both domes wrapped in MLI at 0.745 kg/m²; 0.54 t barrel-only option retired. Why: Craig's call, 14 Dec 2026, 11:43 AM AEDT (current baseline per Craig's call, not locked). The barrel-only dry-mass and total figures (172.54 t and 1,702.54 t) were removed with it.
  - *Fault 2* → RETIRED in Rev 0.2 (the back-calculated 950 m² sourcing note still stands). *Fault 6* → resolved in Rev 0.2. Faults list added before section 10.
- Rev 0.1 (14 Dec 2026): first draft. Sections 1 (title and introduction) and 2 (design basis and assumptions) only; sections 3–10 not yet written. Not published, not pushed to GitHub.

---

## Preamble (unnumbered)

### What this paper is
This paper looks at one thing: a Starship Block 2 Ship (Ship 33 class) used as an orbital propellant depot in low Earth orbit, called the **Ship Station**, wrapped in multilayer insulation (MLI). It asks what the Ship Station holds, what it weighs, what it loses to boil-off, and what that loss costs. It is an independent engineering write-up from public sources and a stated model. It is not a SpaceX, NASA or FAA document, and SpaceX has not published an on-orbit boil-off rate for Starship.

### What it is not
The Ship Station is not the Booster Station. The Booster Station (a stripped Super Heavy used as a depot) is a separate design with its own paper. **No Booster Station figure is used as a Ship Station figure anywhere in this paper.** The only thing taken from the Booster Station is the **MLI process**: the blanket specification and the method for turning a heat flux into a boil-off rate. That process is reused by reference, not re-derived. It lives in:
- the 1 Dec 2026 Booster paper, §4 "Thermal design and MLI" (Booster_Station_Option_A_Paper_1Dec2026.pdf), and
- Option A Booster Station Schematics Rev 1.1, sheets 1, 6 and 8 (Option_A_Booster_Station_Schematics_Rev1.1_6Dec2026.pdf),

both in github.com/Craignut/booster-station, main branch.

### Headline (all values are current baseline)

| Item | Value | Label |
|---|---|---|
| Propellant load, incl. headers | 1,500 t (1,170 t LOX + 330 t LCH4) | REPORTED (Block 2) |
| MLI blanket mass | 0.71 t (950 m² × 0.745 kg/m²); range 0.59–0.83 t | DERIVED |
| Passive boil-off with MLI | 0.60 t/day = 723.0 L/day; 0.0400 %/day of 1,500 t | DERIVED, accepted by Craig Hoenderop 14 Dec 2026 (split into LOX and LCH4 ASSUMED) |
| Boil-off cost, Scenario A ($45M/hit) | $35,052/day; $12.79M/year | DERIVED from ASSUMED launch amortisation |
| Boil-off cost, Scenario B ($90M/hit) | $70,422/day; $25.70M/year | DERIVED from ASSUMED launch amortisation |
| Dry mass with MLI | 172.71 t (172 ± 5.3 t + 0.71 t) | REPORTED (weak source) + DERIVED |
| Total mass with propellant | 1,702.71 t | DERIVED |

The mass and cost figures are carried through sections 2 and 3 onward; the dollar figures come from MLI-Boiloff-Study file 05 (see §10.1).

### Scope and exclusions
- LEO only. One Ship as the depot.
- **No cargo, payload, Starlink or test-dispenser (PEZ dispenser) mass is included in any figure.** None was found in any Ship source, and none is added.
- Nothing is carried over from the Booster Station design (its tiles deletion, engine count, power plant or transfer rules).

### Contents
Preamble · 1 The vehicle · 2 Mass · 3 The MLI process · 4 Bare Ship baseline · 5 Fill counts · 6 Cost · 7 Propellant transfer (optional) · 8 Uncertainties · 9 Methods and labels · Faults flagged in drafting · 10 Sources and revision history

---

## 1. The vehicle

### 1.1 Vehicle
Starship Block 2 Ship (Ship 33 class), 9 m diameter (PUBLISHED, SpaceX specifications) and 52 m height (PUBLISHED, as cited in the Nov 2026 paper). Orbit for all thermal work: 400 km circular LEO (ASSUMED, the Nov 2026 paper's modelled aggregation altitude).

### 1.2 Propellant load
**Current baseline load: 1,500 t (1,170 t LOX + 330 t LCH4), REPORTED, Block 2** (Wikipedia and Coracle Research, quoting SpaceX's April 2024 announcement; the SpaceX original was not found). Reported figures over derived. The 1,600 t figure is labelled Block 3 on Wikipedia and is not used. The volume-derived load below (MLI-Boiloff-Study file 01 Rev 1.2, local-only, not on GitHub) is kept as a DERIVED cross-check only:

| Tank | Volume | Density at 1 atm NBP | Mass | Label |
|---|---|---|---|---|
| LOX | 1,023 m³ main + 17.8 m³ header = 1,040.8 m³ | 1,141 kg/m³ (PUBLISHED, NIST) | 1,187.55 t, shown as 1,187.6 t | DERIVED |
| LCH4 | 792 m³ main + 19.4 m³ header = 811.4 m³ | 422 kg/m³ (PUBLISHED, NIST) | 342.41 t, shown as 342.4 t | DERIVED |
| **Total** | 1,852.2 m³ | | **1,530.0 t** (1,529.96 t) | DERIVED |

- The tank volumes are labelled PUBLISHED / DERIVED in file 01; that file does not cite a primary source for them. See open item 7 (§8.1).
- Loading at 1 atm normal-boiling-point density is ASSUMED. Subcooled loading would carry more mass in the same volume.
- The 1,248 t LOX / 352 t LCH4 split of the 1,600 t is DERIVED in the Nov 2026 paper and is not used. The baseline split is the REPORTED 1,170 t LOX / 330 t LCH4 above; the volume-derived split in the table is a cross-check only.

### 1.3 Operations inputs used later
- Tanker delivery 100 t per flight: ASSUMED.
- Tanker cadence 6 days: REPORTED, SpaceX's target as described by NASA OIG IG-26-004 (10 Mar 2026); not a SpaceX statement and not demonstrated. A 2-day cadence is an ASSUMED aggressive case.
- Launch-cost basis for dollar figures: US$90.0M per dedicated Starship launch (PUBLISHED, Voyager Technologies FY2025 SEC 10-K, 10 Mar 2026); Scenario A $45M/hit (two-cycle reuse) and Scenario B $90M/hit (single cycle) are ASSUMED amortisations.

---

## 2. Mass

### 2.1 MLI baseline (current baseline per Craig's call)
**Areal mass:** 0.745 kg/m², the mid of the Booster spec's 0.62–0.87 kg/m² range for the blanket with a bumper-strip allowance (mid DERIVED; the bumper-strip grid is ASSUMED in the Booster paper). That the Ship carries the same bumper allowance is ASSUMED.

**Area, and how it links mass to heat.** The 1 W/m² + 1 kW basis sets the *heat load*, not the mass. The area ties the two together:

| Case | Area | Source of area | MLI mass at 0.745 kg/m² | Range at 0.62–0.87 kg/m² | Label |
|---|---|---|---|---|---|
| **Current baseline** | **950 m²** | (1.95 kW − 1 kW) ÷ 1 W/m², the area implied by the 0.60 t/day derivation; equals Coracle Research's 950 m² barrel plus two domes (REPORTED, independent analysis, quoted in the Nov 2026 paper) | **0.71 t** (0.708 t) | 0.59–0.83 t (0.589–0.827 t) | DERIVED |

**950 m² MLI area (barrel plus both domes) confirmed: both domes wrapped in MLI at 0.745 kg/m²; barrel-only option retired** (see retired line below). Current baseline per Craig's call (Craig Hoenderop, 14 Dec 2026, 11:43 AM AEDT). Craig's stated reason: the forward dome's header tank holds methane for the landing burn, so it must be insulated (Craig's stated reason; public-source check pending). The 950 m² case is the only MLI case. Not locked.

- **RETIRED (Rev 0.2, 14 Dec 2026):** the Rev 0.1 barrel-only alternative existed as "Alternative; 724 m² (barrel only); π × 9 m × (14.7 m LOX + 10.9 m LCH4); lengths from Coracle Research (REPORTED), area DERIVED in the Nov 2026 paper; 0.54 t (0.539 t); 0.45–0.63 t; DERIVED". Retired 14 Dec 2026, 11:43 AM AEDT, by Craig's call that both domes are wrapped in MLI. No boil-off rate had been derived for the barrel-only case.

The Nov 2026 paper does not state 950 m² as an insulated area; it is back-calculated here from its 1.95 kW.

### 2.2 Dry mass (current baseline, weak source)
- **172 ± 5.3 t: REPORTED.** Post-flight mass reconstruction of IFT-12, Block 3 Ship, reported by SpaceX Daily on 30 Jun 2026 (https://nerranetwork.com/blog/spacex/ep018.html), which cites an r/SpaceXLounge post, "Analysis of IFT-12 Block 3 Starship test flight data". **This is a weak source:** it is a community analysis relayed second-hand by a news digest. The Reddit post itself could not be read, and the basis of the ± 5.3 t is not stated.
  - **FLAGGED (Rev 0.3):** this 172 t is a Block 3 Ship figure used against the Block 2 load baseline. No Block 2 dry-mass source of usable quality exists, so it is kept as-is.
- SpaceX has not published a Block 2 Ship dry mass. Public estimates span **85 t to 220 t** (REPORTED): 85 t (Wikipedia, Block 2, "better source needed"), 100 t (Musk, 2021, Block 1), 120, 160 and 200 t (a third-party research note, github.com/mbackschat/starship-physics-lab, last updated 30 Sep 2026), and 220 t (the same note, reconstructed from Flight 13's relight).
- No public itemised split (structure, tanks, TPS, engines, flaps, avionics) was found for the Block 2 Ship, so none is shown.
- **Dry mass with MLI: 172 t + 0.71 t = 172.71 t** (DERIVED; range 167.41–178.01 t using the reported ± 5.3 t). That the reported 172 t contains no MLI blanket is ASSUMED.
- **Total with propellant: 172.71 t + 1,530.0 t = 1,702.71 t** (DERIVED; range 1,697.41–1,708.01 t).
- Excluded: cargo, payload and test-dispenser (PEZ) mass. See Preamble, Scope and exclusions.

---

## 3. The MLI process

### 3.1 MLI process (reused from the Booster Station by reference)
**Process: reused from the Booster Station by reference.** Same 30-layer (25 mm) blanket specification and the same heat-flux method: a residual flux per square metre of insulated area plus a fixed attachment leak. Layup, layer densities, areal masses and method are in the Booster paper §4 and Schematics Rev 1.1 sheets 1, 6 and 8 (see Preamble, What it is not). They are not repeated or re-derived here.

### 3.2 Heat-leak basis (same method as the Booster Station)
- Residual MLI flux 1 W/m²: ASSUMED, a conservative installed value (Nov 2026 paper). Ground-test references: about 0.67 W/m² (SHIIVER coupons, 260 K warm boundary, PUBLISHED) and 0.22 W/m² (MHTB, 305 K warm boundary, PUBLISHED). None is a flight measurement, and there is no 9 m-class MLI flight data.
- Attachments and plumbing 1 kW: ASSUMED (Nov 2026 paper; stated range 0.3 to 3 kW).
- Total heat leak 950 m² × 1 W/m² + 1,000 W = **1.95 kW**: DERIVED from ASSUMED. This 1.95 kW is the Ship's own total, on the Ship's own area.

### 3.3 Boil-off (current baseline)
- **0.60 t/day**, 0.0392 %/day of 1,530.0 t: DERIVED, accepted by Craig Hoenderop (14 Dec 2026; current baseline, not locked) (Nov 2026 paper best passive case; MLI-Boiloff-Study file 04 §5). Check: 1.95 kW × 86,400 s ÷ 600 kg = 280.8 kJ/kg effective latent heat (DERIVED), against about 278 kJ/kg for a LOX/LCH4 blend at mixture ratio 3.6 (file 04 §5, DERIVED).
- **Split by load mass (ASSUMED):** 468.0 kg/day LOX (410.2 L at 1,141 kg/m³) + 132.0 kg/day LCH4 (312.8 L at 422 kg/m³) = 600.0 kg/day = **723.0 L/day** (DERIVED from ASSUMED), split on the REPORTED 1,170 t LOX / 330 t LCH4 baseline. A split by tank volume or by latent heat would give different numbers; none has been computed.

---

## 4. Bare Ship baseline (not yet written)

---

## 5. Fill counts (not yet written)

---

## 6. Cost (not yet written)

---

## 7. Propellant transfer (optional) (not yet written)

---

## 8. Uncertainties

### 8.1 Open items (none is decided except item 5, settled by Craig's call; nothing is assumed to settle the rest)
1. **TPS, flaps and engines.** No source decides whether the depot Ship keeps them. The reported 172 t dry mass is for the flight vehicle. The Booster Station's tile deletion is a Booster design choice and is not carried over.
2. **Docking and seal specification.** No Ship Station spec exists.
3. **Ship Station layout and architecture.** None exists.
4. **MLI over the TPS.** How the blanket sits over tiles, flaps, headers and domes has not been studied. The 0.60 t/day assumes a blanket over 950 m² with no tile interaction.
5. **MLI area: barrel plus both domes.** Settled by Craig's call (14 Dec 2026, 11:43 AM AEDT): 950 m² MLI area (barrel plus both domes) confirmed; both domes wrapped in MLI at 0.745 kg/m²; barrel-only option retired (see §2.1). Current baseline per Craig's call. Craig's stated reason: the forward dome's header tank holds methane for the landing burn, so it must be insulated (Craig's stated reason; public-source check pending).
6. **Dry-mass source.** One reported figure from a weak source; range 85–220 t.
7. **Tank volumes.** The 1,023 / 792 / 17.8 / 19.4 m³ figures need a primary source, and the loaded density needs a decision (1 atm NBP versus subcooled).
8. **LOX / LCH4 boil-off split.** Load-mass split is ASSUMED; other splits are not computed.

---

## 9. Methods and labels

### 9.1 Labels
Every number carries one of four tags. **PUBLISHED**: taken from a cited primary public source. **REPORTED**: taken from a secondary, independent or unverified public report, not a primary source. **DERIVED**: computed from labelled inputs; "DERIVED from ASSUMED" means at least one input is assumed. **ASSUMED**: a stated assumption, not a source value. Figures are exact as computed; nothing is rounded to soften it.

---

## Faults flagged in drafting (Rev 0.1 review)

1. **GitHub can't back up two core inputs yet.** The 1,530.0 t load (file 01 Rev 1.2) and the 0.60 t/day derivation (file 04 Rev 1.7) exist only in the local repo. GitHub main still has file 01 Rev 1.0, which works the fuel at hydrogen density and gets 57.4 t, and file 04 Rev 1.1, which has the Booster rate on Ship rows.
2. **RETIRED in Rev 0.2.** ~~The 950 m² area is back-calculated from 1.95 kW, not sourced. Dome insulation not settled. The 0.54 t barrel-only option has no boil-off rate of its own yet.~~ Retired by Craig's call (14 Dec 2026, 11:43 AM AEDT): both domes are wrapped in MLI, so the barrel-only option is retired. *Still stands as a sourcing note:* the 950 m² area is back-calculated from the 1.95 kW total; no source states it (see §2.1).
3. **The 1.95 kW is the Ship's own figure.** The 1 W/m² + 1 kW method is shared with Booster Station, but the 1.95 kW total belongs to the Ship's 950 m² only.
4. **The tank volumes have no primary source,** and the 1,530.0 t volume-derived cross-check (not the 1,500 t baseline) assumes 1 atm boiling-point density. Subcooled loading would carry more mass in the cross-check.
5. **The 172 t dry mass is a weak source.** It's a Reddit analysis relayed by a news digest, and the Reddit post couldn't be read. Adding the MLI on top assumes the 172 t doesn't already include any.
6. **RESOLVED in Rev 0.2.** The section order differed from the scope. The scope had section 1 as the vehicle and section 2 as mass; Rev 0.1 wrote them as introduction and design basis. Resolved by the Rev 0.2 reorder to the scoped outline.

---

## 10. Sources and revision history

### 10.1 Source status
- **MLI-Boiloff-Study file 05 Rev 1.2** is the corrected source for the boil-off economics. PR #2 (https://github.com/Craignut/MLI-Boiloff-Study/pull/2) shows as **merged** at 11:28 AM AEDT on 14 Dec 2026 (UTC 00:28:11), not open as first briefed.
- The 1,530.0 t load (file 01 Rev 1.2) and the 0.60 t/day derivation (file 04 Rev 1.7 §5) exist **only in the local /workspace/mli-boiloff-repo**. GitHub main still holds file 01 Rev 1.0 (fuel mass at hydrogen density, 57.4 t) and file 04 Rev 1.1 (Booster rate on Ship rows). Files 06 and 07 are not on GitHub.
- The Booster Station Schematics Rev 1.2 (11 Dec 2026) exists only locally. Rev 1.1 is the version on GitHub, and the one cited here.
- Nov 2026 paper: Starship_Boil-off_Hoenderop_Nov2026.pdf (Craig Hoenderop, November 2026).

### 10.2 Revision history

See the revision history at the top of this draft (Rev 0.2 and Rev 0.1).
