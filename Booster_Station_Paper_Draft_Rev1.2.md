# Booster Station: Active Cooling Paper Draft, Rev 1.2

**Craig Hoenderop** (Craig, engineer) | **Rev 1.2 (24 Dec 2026, AEDT, Craignut/starship-station, no PDF)** | **Working baseline awaiting Craig Hoenderop's sign-off to lock.** | DRAFT: sections 1–3, 6 and 8–12 written; sections 4, 5 and 7 not yet written

*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

**Revision note (Rev 1.2, 24 Dec 2026).** Booster Station active-cooling paper draft, built in parallel with `Ship_Station_Paper_Draft_Rev1.3.md` on Craig Hoenderop's 24 Dec 2026 voice direction to do Ship Station and Booster Station in parallel so they stay consistent, accepting that vehicle-specific numbers differ. Numbered **Rev 1.2** on Craig Hoenderop's 24 Dec 2026 voice direction (following the unpublished local Booster Station Option A Paper Rev 1.1). It applies the Ship Station Rev 1.2/1.3 approach to the Booster Station: Creare 90 K units sized to the Booster Station's own MLI leak, N+2 redundancy, SunStone wing power, the **1-month (31-day / 744 h) conservative demonstrated floor** (framed as a floor, not a replacement schedule — the coolers are an experiment that may run 6 months, 1 year, or 5 years, with anything past 31 days treated as a bonus), the 6-month figures kept as an unproven sensitivity, the fill-cadence note, and radiator sizing. Every Booster Station figure is taken from Booster Station sources or recomputed by the verification script saved beside this draft. No Ship Station figure is used as a Booster Station figure.

**Numbering note.** Follows the local Booster Station Option A Paper Rev 1.1 (22 Dec 2026, unpublished, 6-month-era MLI + active cryocooler working baseline). Numbered **Rev 1.2** and published to `Craignut/starship-station` on Craig Hoenderop's 24 Dec 2026 voice direction. No earlier Booster Station file is changed.

Labels: **PUBLISHED**, **REPORTED**, **DERIVED**, **ASSUMED**, **UNKNOWN**. Booster Station source files also use **ENGINEERING ESTIMATE** (their term for a stated engineering assumption); it is kept where the source uses it and is equivalent to ASSUMED.

---

## Preamble (unnumbered)

### What this paper is
This paper examines a stripped Super Heavy booster used as a low Earth orbit propellant depot, called the **Booster Station** (Option A). The work began with passive multilayer insulation (MLI) alone: the 1 Dec 2026 Option A paper adopted zero cryocoolers as its thermal baseline. Following the delivered orbit-fuel cost and daily boil-off findings, the working baseline has moved to the next step: **MLI plus active cryocooling**, targeting as close to zero boil-off as is practicable. The passive MLI figures remain as the reference case the active cooling plant is sized to cancel. It is an independent engineering write-up from public sources and a stated model. It is not a SpaceX, NASA or FAA document, and SpaceX has not published an on-orbit boil-off rate for Super Heavy.

### What it is not
The Booster Station is not the Ship Station. The Ship Station (a Starship Block 2 Ship used as a depot) is a separate design with its own paper, now at Rev 1.3. **No Ship Station figure is used as a Booster Station figure anywhere in this paper.** Ship Station figures appear only in the side-by-side divergence table (§12), labelled as Ship Station. The MLI process (blanket specification and heat-flux method) originated on the Booster Station and was reused by the Ship Station by reference.

### Headline (primary working baseline MLI + active cryocoolers; passive MLI figures kept as reference)

**Primary working baseline: MLI plus active cryocooling, targeting as close to zero boil-off as is practicable.** Working baseline, not locked; awaiting Craig Hoenderop's sign-off to lock. Direction set by Craig Hoenderop, 22 Dec 2026, 11:31 AM AEDT; flip applied on his go-ahead "Flip 'em.", 22 Dec 2026. Demonstrated runtime floor set to 1 month (31 days / 744 h), provisional, framed strictly as a **conservative floor rather than a replacement or swap-out schedule** (Craig Hoenderop, voice, 24 Dec 2026): the coolers are an on-orbit experiment that may last 6 months, 1 year, or 5 years; anything beyond 31 days is a bonus, and the study does not use 31 days as a mission pivot point or imply changing coolers at one month.

| Primary working baseline item | Value | Label |
|---|---|---|
| Storage baseline | MLI + active cryocoolers (as close to zero boil-off as practicable) | Working baseline, not locked |
| Heat leak cancelled | 3.044 kW (1,727.7 W LOX + 1,316.3 W LCH4, volume-share split) | DERIVED |
| Cryocooler input, Creare N+2 central | 20.484 kWe (range 20.484–40.180 kWe across four published 90 K bases) | DERIVED |
| Cooler count, 170 W at 90 K | N = 18; N+1 = 19; **N+2 = 20 installed, 18 running, 2 spares** | DERIVED |
| ZBO hardware mass, model array | 4.276 t (ISS battery) / 4.026 t (modern battery) | DERIVED |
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
| Boil-off cost, Scenario A ($45M/hit) | $53,305/day; $19.46M/year | DERIVED from ASSUMED launch amortisation (file 02 Rev 1.2) |
| Boil-off cost, Scenario B ($90M/hit) | $107,116/day; $39.10M/year | DERIVED from ASSUMED launch amortisation (file 02 Rev 1.2) |
| Boil-off cost, Scenario C (25-cycle, $3.6M/hit hardware-only; refurb/ops excluded) | $4,285/day; $1.56M/year | DERIVED from ASSUMED 25-cycle hardware-only amortisation (file 02 Rev 1.2) |
| Dry mass, passive baseline | 224.3 t (224.0–224.5 t) | DERIVED (Schematics Rev 1.2) |
| Total mass with propellant, passive | 3,874.3 t | DERIVED |

The Scenario A / B / C boil-off costs above amortise the station's own launch once over the load. They are a different basis from the orbit-fuel values in §6 and are not interchangeable.

**Rev 1.2 update (24 Dec 2026, working baseline awaiting Craig Hoenderop's sign-off to lock):**

| Rev 1.2 item | Value | Label |
|---|---|---|
| ZBO power, Creare | 20.484 kWe = 48.978 kW BOL | DERIVED |
| ZBO + 1.50 kWe housekeeping | 21.984 kWe = 52.564 kW BOL | DERIVED; housekeeping ASSUMED (Booster dark load) |
| 2 Redwire SunStone wings (56.0 kW BOL), spare, housekeeping on its own ring | **7.022 kW BOL** (12.54 %) | DERIVED |
| 2 Redwire SunStone wings, spare, if housekeeping moves onto the ZBO wings | **3.436 kW BOL** (6.14 %) | DERIVED |
| Added mass, N+2, incl. MLI 1.32 t and 2 SunStone, housekeeping on its own ring | **5.669 t** | DERIVED |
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
| SunStone mounting on the Booster Station | **UNKNOWN**: working baseline not confirmed | UNKNOWN |

### Scope and exclusions
- LEO only, 400 km (ASSUMED orbit, 1 Dec 2026 paper). One stripped Super Heavy as the depot. Lunar and deep-space trajectory work is out of current scope and kept only as reference (1 Dec 2026 paper; lunar/deep-space scope parked since 30 Nov 2026).
- Nothing is carried over from the Ship Station design (its nose-bay deployment, nose cap, Pez slot, payload-margin check or TPS questions).
- No GitHub push, no PR, no PDF for this draft.

### Contents
Preamble · 1 The vehicle · 2 Mass · 3 The MLI process · 4 Bare Booster baseline · 5 Fill counts · 6 Cost · 7 Propellant transfer · 8 Uncertainties · 9 Methods and labels · 10 Sources and revision history · 11 Booster Station: working conclusions · 12 Booster Station vs Ship Station divergence table

---

## 1. The vehicle

### 1.1 Vehicle
Option A: stripped Super Heavy booster as an LEO propellant depot, 9 m × 78 m (68 m barrel + 10 m nose), 21 sea-level Raptor 3, no grid fins, catch hardware, tiles or hot-stage ring, outer down-runners, 5-year design life, 400 km LEO (1 Dec 2026 paper; dimensions PUBLISHED / locked; orbit ASSUMED). Later updates carried by Schematics Rev 1.1 / 1.2: aft skirt 3.66 m, MLI 1,763 m² / 1.32 t, passive boil-off 0.89 t/day, dry mass 224.3 t, transfer line bore 0.25 m.

### 1.2 Propellant load
**Capacity: 3,650 t (PUBLISHED**, SpaceX Starship specifications, as cited in the 1 Dec 2026 paper).

| Tank | Volume | Mass | Label |
|---|---|---|---|
| LOX | 2,495 m³ | 2,846.92 t (77.998 %) | DERIVED (3,650 t at mixture ratio 3.545 and NIST densities, file 06) |
| LCH4 | 1,901 m³ | 803.08 t (22.002 %) | DERIVED |
| **Total** | 4,396 m³ | **3,650 t** | PUBLISHED capacity; split DERIVED |

Starship runs LOX and liquid methane (LCH4), not hydrogen.

### 1.3 Operations inputs used later
- Tanker delivery 100 t per flight: ASSUMED (file 04 benchmark). Net delivered per tanker recorded as 94.81 t for a 100 t offload (research note, 29 Nov 2026, DERIVED).
- Tanker cadence 6 days: REPORTED, SpaceX's target as described by NASA OIG IG-26-004; not demonstrated. A 2-day cadence is an ASSUMED aggressive case.
- Launch-cost basis: US$90.0M per dedicated Starship launch (PUBLISHED, Voyager Technologies FY2025 SEC 10-K, 10 Mar 2026), the basis Craig Hoenderop set on 22 Dec 2026. Scenario A $45M/hit, Scenario B $90M/hit and Scenario C $3.6M/hit (25-cycle hardware-only) are ASSUMED amortisations.

---

## 2. Mass

### 2.1 MLI baseline
30-layer (25 mm) external roll-wrapped blanket, 62.34 m barrel (3.66–66 m), **1,763 m², 1.32 t mid** (DERIVED, Schematics Rev 1.1). The boil-off leak uses a separate **2,044 m²** area basis (13 Nov basis 2,147 m² less the 103 m² wetted-area cut; DERIVED). The two areas are different quantities: 1,763 m² is the installed blanket area; 2,044 m² is the area behind the booked leak.

### 2.2 Dry mass
- Passive baseline: **224.3 t (224.0–224.5 t)**, DERIVED, Schematics Rev 1.2, zero cryocoolers, radiator band dropped. The 1 Dec 2026 paper gave 224.4 t (224.1–224.6 t).
- Watch item: the −1.80 t methane wall cut (pending burst test) and the −3.00 t slow-fill vaporiser credit (may be unearned) sit inside the dry mass. If both reverse, +4.8 t.

### 2.3 Booster Station: dry mass with MLI + active cryocoolers (model array, file 06 Rev 1.2)

| Item | Value | Label |
|---|---|---|
| Dry mass, passive baseline | 224.3 t | DERIVED |
| ZBO hardware, Creare N+2, ISS battery | +4.276 t | DERIVED |
| Remove housekeeping reject patch (ZBO band reinstated) | −0.010 t | ENGINEERING ESTIMATE patch |
| **Dry mass with MLI + ZBO, ISS battery** | **228.566 t** (228.266–228.766 t) | DERIVED |
| Same, modern battery | 228.316 t | DERIVED |
| NASA CFMPP threshold, ISS battery | 231.531 t | DERIVED |

Orbit closure with ZBO aboard (file 07 Rev 1.0 re-run): central 228.566 t closes with **+3.430 t / +43.4 m/s** full RSS; threshold 231.531 t closes with +0.662 t / +8.3 m/s: **YES**. With the +4.8 t watch item reversed, closure was not re-run: **UNKNOWN**.

### 2.4 Booster Station: housekeeping power, SunStone margin and added mass (Rev 1.2, working baseline, not locked)

Method as Ship Station Rev 1.0 §2.4, computed with the Booster Station's own plant figures. Central basis: Creare N+2, ISS battery.

**Housekeeping.** 1.50 kWe is the Booster Station Option A dark load (valves, controls, heaters; ASSUMED, 1 Dec 2026 paper). On the booked Booster basis, housekeeping stays on the existing 0.70 m / 1.57 kW XTJ ring (0.079 t), and the ZBO plant carries its own array (file 06 Rev 1.1 §3). Whether the ZBO wings also carry housekeeping is not decided: **UNKNOWN**. Both cases are shown.

**Solar margin.** BOL factor 2.39103 (DERIVED). Redwire SunStone: 28 kW BOL and 331 kg per wing (PUBLISHED, Redwire data sheet v1, 10-2-2025). Alternate mass ~600 kg per wing (REPORTED, Gunter's): conflicts with Redwire, **UNKNOWN** which is right.

| Case | ZBO (kWe) | HK on ZBO wings (kWe) | BOL required (kW) | Wings | Spare BOL (kW) | Verdict |
|---|---|---|---|---|---|---|
| Creare, housekeeping on its own ring | 20.484 | 0 | 48.978 | 2 = 56.0 kW | **7.022** (12.54 %) | **YES** |
| Creare, housekeeping moved onto ZBO wings | 20.484 | 1.50 | 52.564 | 2 = 56.0 kW | **3.436** (6.14 %) | **YES** |
| Creare + housekeeping, 3 wings | 20.484 | 1.50 | 52.564 | 3 = 84.0 kW | 31.436 (37.42 %) | **YES** |
| NASA CFMPP threshold, housekeeping on its own ring | 40.180 | 0 | 96.072 | 4 = 112.0 kW | 15.928 | **YES** |
| NASA CFMPP threshold | 40.180 | 0 | 96.072 | 3 = 84.0 kW | −12.072 | **NO** |

The booked 5-year end-of-life derate 0.90 is kept (conservative). Minimum wing count: 2 for both central cases.

**Eclipse battery.** ZBO only: **51.814 kWh** (0.682 t ISS / 0.432 t modern). ZBO + housekeeping: **55.608 kWh** (0.731 t ISS), +0.050 t. Cycles: **483.0** in 31 days (4.60 % of the ~10,500 ISS Li-ion cycles); 2,804.8 in 180 days.

**Radiator band, 9.0 m barrel, circumference 28.274 m.** ZBO only: **147.974 m²**, 1.015 t, **5.234 m** axial full 360° wrap (10.467 m leeward 180°). With 1.5 kW housekeeping heat: **157.408 m²**, 1.067 t, **5.567 m** full wrap (11.134 m half wrap). Both inside the 12 m band zone (54–66 m, 339 m²): **YES**.

**Mass build-up, Creare N+2, ISS battery, 2 SunStone wings.** No mast mass is booked: the Booster Station wing mount is not designed (§3.6), so mast / mount mass is **UNKNOWN** and not included.

| Item | Mass (t) | Label |
|---|---|---|
| ZBO hardware with model array, ISS battery | 4.276 | DERIVED |
| Replace model array 0.579 t with 2 SunStone wings 0.662 t | +0.083 | DERIVED |
| ZBO hardware with 2 SunStone | 4.359 | DERIVED |
| Remove housekeeping reject patch | −0.010 | ENGINEERING ESTIMATE |
| MLI blanket | +1.32 | DERIVED |
| **Added incl. MLI, N+2, housekeeping on its own ring (Case R)** | **5.669** | DERIVED |
| Added incl. MLI, N+1 (Case R) | 5.584 | DERIVED |
| Added incl. MLI, N (Case R) | 5.499 | DERIVED |
| Housekeeping battery +0.050 and radiator growth +0.052 if housekeeping moves onto the ZBO plant (Case C) | +0.102 | DERIVED |
| **Added incl. MLI, N+2, Case C** | **5.771** | DERIVED |
| Gunter's ~600 kg/wing sensitivity, extra on 2 wings | +0.538 | DERIVED from REPORTED |
| Dry mass with MLI + ZBO + 2 SunStone, Case R, N+2 | 228.649 t | DERIVED |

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

| Cooler basis (N+2) | Cryocooler input (kWe) | Array BOL (kW) | Array (m² / t) | Battery (kWh) | Battery ISS / modern (t) | Radiator band (m² / t) | ZBO total, ISS (t) | ZBO total, modern (t) | Payback (days) |
|---|---|---|---|---|---|---|---|---|---|
| **Creare flight projection (7.647 W/W @90 K)** | **20.484** | 48.98 | 141.1 / 0.579 | 51.8 | 0.682 / 0.432 | 148.0 / 1.015 | **4.276** | 4.026 | **4.80** |
| NASA CFMPP 90 K goal (8 W/W) | 21.429 | 51.24 | 147.6 / 0.606 | 54.2 | 0.713 / 0.452 | 154.2 / 1.049 | 4.368 | 4.107 | 4.91 |
| NASA/Converter Source Phase I (10.3 W/W) | 27.590 | 65.97 | 190.1 / 0.780 | 69.8 | 0.918 / 0.582 | 195.0 / 1.274 | 4.332 | 3.996 | 4.87 |
| NASA CFMPP 90 K threshold (15 W/W) | 40.180 | 96.07 | 276.8 / 1.136 | 101.6 | 1.337 / 0.847 | 281.0 / 1.748 | 7.241 | 6.751 | 8.14 |

All DERIVED (file 06 Rev 1.2). Cooler units, Creare: 18 required + 2 spare = 20 installed (170 W class, 85 kg each), 1.700 t. Broad-area-cooling tube network 0.30 t (ENGINEERING ESTIMATE). Which cooler basis is central: **UNKNOWN / not decided**.

**Cooler count and redundancy (Creare, 170 W at 90 K):** N = ceil(3,044 / 170) = **18** (3,060 W, 16 W spare).

| Case | Units | Cooler mass (t) | ZBO total, ISS (t) | Full ZBO after 1 failure | Full ZBO after 2 failures | ZBO-only payback (days) | Added incl. MLI + 2 SunStone, Case R (t) | Full added payback (days) |
|---|---|---|---|---|---|---|---|---|
| N | 18 | 1.530 | 4.106 | **NO** (17 × 170 = 2,890 W < 3,044 W) | **NO** | 4.61 | 5.499 | 6.18 |
| N+1 | 19 | 1.615 | 4.191 | **YES** (3,060 W) | **NO** (2,890 W) | 4.71 | 5.584 | 6.27 |
| **N+2** | **20** | **1.700** | **4.276** | **YES** | **YES** (3,060 W) | **4.80** | **5.669** | **6.37** |

Spares add mass, not running power. N+2 is the primary working redundancy baseline, as on Ship Station.

**Packaging (file 07 Rev 1.0, file 08 Rev 1.0), Creare central:**

| Item | Value | Fit | Label |
|---|---|---|---|
| Radiator band 147.974 m², full 360° wrap | 5.234 m axial | YES, within the 12 m zone (54–66 m) | DERIVED |
| Deployable SunStone wings | 2 wings, 141.124 m² model array | YES by power and area; NO as an ascent item (side wings dropped 30 Nov, ascent damage); later-flight delivery YES by stowed fit; on-orbit installation UNKNOWN | DERIVED |
| Hull-wrapped array, sun side-on | 15.680 m axial; with band 20.914 m of 62.34 m MLI barrel | YES by length; delivered power UNKNOWN | DERIVED |
| Hull-wrapped array, nose-to-sun | end disk 63.617 m² < 141.124 m² | NO | DERIVED |

### 3.5 Booster Station: 1-month (31-day) conservative demonstrated floor & 6-month sensitivity (Rev 1.2, working baseline, not locked)

**Conservative demonstrated floor — not a replacement schedule (Craig Hoenderop, voice, 24 Dec 2026).** Pending longer demonstrated runtime on the flight-class 90 K Creare cryocooler, **1 month (31 days / 744 hours)** is carried as a **conservative demonstrated floor**, matching the longest published ground thermal-vacuum run of the Creare 90 K high-capacity engineering model (NASA GRC SMiRF CryoFILL, Johnson et al., ICC 24, 16 June 2026: 31 days; 128 W EM at 90 K vs 170 W flight projection). **This is a floor, not a schedule:** the coolers are an on-orbit experiment that may run 6 months, 1 year, or 5 years — anything beyond 31 days is a bonus. The study does not use 31 days as its main operational pivot point and does not imply swapping or replacing coolers at one month. The 6-month (180-day) window is kept alongside as an unproven extended-window sensitivity.

**1-month (31-day / 744 h) provisional window summary (DERIVED, Creare N+2 central):**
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
| 2 | Electrical power: 2 SunStone wings (56.0 kW BOL) | **YES** | Spare 7.022 kW (housekeeping on ring) / 3.436 kW (housekeeping on wings) |
| 3 | Eclipse battery, 51.814 kWh (55.608 kWh with housekeeping) | **YES** | 2,804.8 cycles in 180 days |
| 4 | Radiator band fit in the 12 m zone | **YES** | 5.234 m / 5.567 m full wrap |
| 5 | Redundancy | **YES** for N+1 (19) and N+2 (20); **NO** for N (18) | See §3.4 |
| 6 | 6-month continuous run demonstrated on the flight-class 90 K high-capacity unit | **UNKNOWN** | Longest published 31 days / 744 h, ground |
| 7 | Orbit closure with ZBO aboard | **YES** | +3.430 t full RSS at 228.566 t; +4.8 t watch item not re-run: UNKNOWN |
| 8 | Multi-unit (18–20 cooler) parallel BAC manifold and zero-g tank integration at 3.044 kW | **UNKNOWN** | Not flight-demonstrated at this scale |
| 9 | SunStone mounting / delivery on the Booster Station | **UNKNOWN** | §3.6 |

**6-month savings (unproven sensitivity):** 0.89 t/day × 180 = **160.2 t**, worth **US$144.18M–$163.404M** at US$90.0M/launch, **US$5.767M–$6.536M** at Scenario C.

**Fill-timing note against the 31-day demonstrated floor (24 Dec 2026).** Section 5 (fill counts) is not yet written, so no fill schedule is locked. The figures below compare fill duration against the 31-day ground-tested floor for context only — not because coolers are scheduled to stop or be swapped at day 31.
- Full Booster Station load: **3,650 t**.
- Tanker count: **37** at 100 t/tanker nominal (3,650 ÷ 100 = 36.5, rounded up; DERIVED). With fill boil-off or net delivery: **38** visits at 2-day cadence and **39** at 6-day cadence (file 04 Rev 1.1, with MLI 0.89 t/day); 3,650 ÷ 94.81 t net delivered = 38.50 → 39.
- Completing the fill inside 31 days requires a tanker roughly every **0.795–0.838 days** (19.1–20.1 h; 8.35–8.81 tankers per week), a cadence SpaceX has not demonstrated on Starship.
- At 1 tanker per week, the fill alone takes **37–39 weeks (about 8.5–9.0 months)**, well beyond the 31-day ground-tested floor (meaning the coolers would be running in their unproven bonus regime during fill).
- 31 days (744 h) is where NASA GRC stopped the SMiRF CryoFILL ground test, not a demonstrated wear-out failure.
- The strict all-in-shadow transfer rule (locked 1 Dec 2026) allows transfer only in eclipse; its effect on achievable cadence is not computed here: **UNKNOWN**.

**Redundancy & on-orbit cooler replacement:** N+2 (20 coolers installed, 18 running, 2 spares) covers up to 2 unit failures without swap-out (N+1 covers 1 failure); no one-month swap-out is planned or implied. **On-orbit cooler swap-out / replacement is not yet designed in (UNKNOWN).**

### 3.6 Booster Station: solar array deployment and mounting (Rev 1.2, working baseline, not locked)

- 30 Nov 2026: Craig dropped side wings (ascent damage) and the nose-cone deploy idea; the booked baseline became flexible panels wrapped around the forward hull, sized to the zero-cooler housekeeping load.
- File 08 Rev 1.0 trade: SunStone deployable wings win on power; Booster Station ascent carriage **NO**; follow-up cargo flight delivery **YES** by stowed fit and mass margin; on-orbit installation **UNKNOWN**.
- Docked follow-up Power Module carrying 2 SunStone wings: proposed by the bot on 22 Dec 2026 as an engineering estimate only, after Craig said "Use the typical method." Craig did not confirm it. **UNKNOWN / working baseline not confirmed.**
- Wing mount, deployment mechanism, docking of a power module, and mount mass: **UNKNOWN**.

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
2. Array packaging for ~49–96 kW BOL with side wings dropped: **UNKNOWN**.
3. 0.89 t/day booked vs 0.924 t/day leak-derived: **UNKNOWN / not decided**.
4. Orbit closure with the +4.8 t dry-mass reversal: **UNKNOWN**, not re-run.
5. Later-flight delivery and installation of coolers, array and battery: feasibility **UNKNOWN**.
6. SunStone wing dimensions, stowed envelope, stowed roll diameter: **UNKNOWN**.
7. Station attitude on orbit and hull-wrap mass / delivered power: **UNKNOWN**.
8. Effect of array cells or radiator band on MLI performance: **UNKNOWN**.
9. ZBO hardware purchase cost: **UNKNOWN**.
10. Flag B, tanker supply pressure (Schematics Rev 1.2): still open.
11. Booster Station's own delivered per-litre orbit-fuel price: **UNKNOWN / GAP**.

### 8.2 Booster Station: open items added in this draft (Rev 1.2)
1. Runtime beyond 31 days on the flight-class 90 K high-capacity cooler: **UNKNOWN**.
2. Flight-unit zero-g run: **UNKNOWN**.
3. Multi-unit BAC manifold and zero-g integration at 3.044 kW: **UNKNOWN**.
4. On-orbit cooler swap-out / replacement: **UNKNOWN**, not designed in.
5. Tanker cadence achievable against the 31-day window (0.795–0.838 days/tanker needed): **UNKNOWN**.
6. Effect of the all-in-shadow transfer rule on fill cadence: **UNKNOWN**.
7. Solar array mounting: docked Power Module, later-flight wings, or hull wrap: **UNKNOWN / working baseline not confirmed**.
8. Whether housekeeping stays on its own ring or moves onto the ZBO wings: **UNKNOWN**.
9. Mast / mount mass for the wings: **UNKNOWN**, not booked.
10. SunStone wing mass: 331 kg (Redwire) vs ~600 kg (Gunter's): **UNKNOWN** which is right.
11. Revision numbering of this draft against Option A Paper Rev 1.1: **DECIDED (24 Dec 2026, Craig Hoenderop)** — numbered Booster Station Paper Rev 1.2 and pushed to `Craignut/starship-station`.

---

## 9. Methods and labels

### 9.1 Labels
Every number carries one tag. **PUBLISHED**: taken from a cited primary public source. **REPORTED**: taken from a secondary, independent or unverified public report. **DERIVED**: computed from labelled inputs. **ASSUMED**: a stated assumption, not a source value. **UNKNOWN**: not known, not sourced or not decided. **ENGINEERING ESTIMATE** in Booster Station sources is a stated engineering assumption. Figures are exact as computed.

Verification: `/workspace/fixall/booster-station/booster_station_active_cooling_rev1.0.py`, results `booster_station_active_cooling_rev1.0_results.json`. Model functions copied unchanged from `06_booster_zbo_closeout_rev1.2.py` and `ship_station_housekeeping_ascent.py`. The script reproduces file 06 Rev 1.2 exactly: 3.044 kW, 20.484 kWe, 18 / 20 units, 48.978 kW BOL, 51.814 kWh, 147.974 m², 4.276 t, 4.80 days, 228.566 t.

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

### 10.2 Revision history
- 1 Dec 2026: Booster Station Option A paper, first issue (PDF), passive, zero cryocoolers.
- 22 Dec 2026: Option A Paper Rev 1.1 (local), MLI + active cryocoolers working baseline.
- **24 Dec 2026: Booster Station Active Cooling Paper Draft Rev 1.2 (this file, `Craignut/starship-station`).** Parallel to Ship Station Rev 1.3; 31-day conservative demonstrated floor (not a replacement schedule); 6-month unproven sensitivity; fill-cadence caveat; N+2; replacement and array mounting UNKNOWN. No PDF.

---

## 11. Booster Station: working conclusions (Rev 1.2, working baseline, not locked)

1. **Primary working baseline: MLI + active cryocoolers, targeting as close to zero boil-off as is practicable.** Not locked. Passive MLI (0.89 t/day) kept as the reference case.
2. Cancelling the Booster Station's own 3.044 kW leak takes 20.484 kWe (Creare), 18 units required; N+2 = 20 installed.
3. ZBO hardware adds 4.276 t (ISS, model array); dry mass 224.3 t → 228.566 t; with 2 SunStone 228.649 t.
4. Power: 2 SunStone wings (56.0 kW BOL) cover the plant: **YES**, spare 7.022 kW with housekeeping on its own ring, 3.436 kW if housekeeping moves onto the wings. Mounting: **UNKNOWN**.
5. Demonstrated floor (not a schedule): 31 days / 744 h provisional conservative floor; coolers are an experiment (may run 6 months, 1 year, or 5 years; anything beyond 31 days is a bonus, no 1-month swap-out implied). 27.59 t saved in the first 31 days, worth US$24.831M–$28.142M (US$90.0M/launch) or US$0.993M–$1.126M (Scenario C). Full added mass repaid in 6.37 days (N+2).
6. Fill: 37–39 tankers for 3,650 t; inside 31 days needs a tanker every 0.795–0.838 days; at 1/week the fill takes 37–39 weeks.
7. 6-month run of the flight-class 90 K unit: **UNKNOWN**. On-orbit cooler replacement: **UNKNOWN**.

---

## 12. Booster Station vs Ship Station divergence table

Ship Station column: `Ship_Station_Paper_Draft_Rev1.2.md`. Booster Station column: this draft and its verification script.

| Parameter | Booster Station (Rev 1.2) | Ship Station (Rev 1.3) |
|---|---|---|
| Vehicle | Stripped Super Heavy, 9 m × 78 m | Starship Block 2 Ship, 9 m × 52.1 m |
| Propellant capacity | 3,650 t (PUBLISHED) | 1,500 t (REPORTED, Block 2) |
| LOX / LCH4 split | 2,846.92 t / 803.08 t (DERIVED, MR 3.545) | 1,170 t / 330 t (REPORTED) |
| MLI blanket area / mass | 1,763 m² / 1.32 t | 950 m² / 0.708 t |
| Leak area basis | 2,044 m² | 950 m² |
| Heat leak | 3.044 kW (1,727.7 W LOX + 1,316.3 W LCH4) | 1.95 kW (1,095.8 W LOX + 854.2 W LCH4) |
| Passive boil-off | 0.89 t/day (1,098.6 L/day) | 0.60 t/day (723.0 L/day) |
| Cryocooler input, Creare | 20.484 kWe | 13.099 kWe |
| Coolers N / N+1 / N+2 | 18 / 19 / 20 | 12 / 13 / 14 |
| ZBO array BOL | 48.978 kW | 31.32 kW |
| ZBO + housekeeping | 21.984 kWe = 52.564 kW BOL | 14.599 kWe = 34.906 kW BOL |
| SunStone wings | 2 (56.0 kW); spare 7.022 kW (ring) / 3.436 kW (wings) | 2 (56.0 kW); spare 21.094 kW |
| Eclipse battery, ZBO | 51.814 kWh | 33.133 kWh |
| Radiator band, ZBO | 147.974 m², 5.234 m full wrap | 94.640 m², 3.347 m full wrap |
| Radiator band with housekeeping | 157.408 m², 5.567 m | 104.074 m², 3.681 m |
| ZBO mass, N+2, ISS, model array | 4.276 t | 2.857 t |
| ZBO-only payback | 4.80 days | 4.76 days |
| Full added mass, N+2 | 5.669 t (Case R) / 5.771 t (Case C) | 4.209 t |
| Full added-mass payback, N+2 | 6.37 days (Case R) | 7.01 days |
| Dry mass before / after ZBO | 224.3 t / 228.566 t | 161.71 t / 164.567 t |
| 31-day propellant saved | 27.59 t (34,056.6 L) | 18.60 t (22,413 L) |
| 31-day value, US$90.0M/launch | US$24.831M–$28.142M | US$16.74M–$18.97M |
| 31-day value, Scenario C | US$0.993M–$1.126M | US$0.670M–$0.759M |
| 180-day propellant saved (unproven) | 160.2 t | 108.0 t |
| Full-fill tanker count | 37 nominal; 38–39 with fill losses | 15–17 |
| Cadence to fill inside 31 days | 1 tanker every 0.795–0.838 days | 1 tanker every 1.8–2.1 days |
| Fill duration at 1 tanker/week | 37–39 weeks | 15–17 weeks (3.5–4 months) |
| Array deployment | UNKNOWN; side wings dropped 30 Nov; docked Power Module not confirmed | Nose-bay mast; rigid aft-hinged mast NO; forward-hinged flip YES by geometry |
| Orbit closure with ZBO | YES, +3.430 t full RSS | UNKNOWN, not computed |
| On-orbit cooler replacement | UNKNOWN | UNKNOWN |
