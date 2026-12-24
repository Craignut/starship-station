# Ship Station: Paper Draft, Rev 1.3

**Craig, engineer** | **Rev 1.3 (24 Dec 2026, AEDT)** | **Working baseline awaiting Craig Hoenderop's sign-off to lock.** | DRAFT: sections 1–3, 6 and 8–11 in progress; sections 4, 5 and 7 not yet written

*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

**Rev 1.3 (24 Dec 2026, AEDT): working baseline awaiting Craig Hoenderop's sign-off to lock.** Reframed the 1-month (31-day / 744 h) cryocooler runtime strictly as a **conservative demonstrated floor, not a replacement or swap-out schedule**, per Craig Hoenderop's 24 Dec 2026 voice direction ("Framing it as a floor, not a schedule"): the active cryocoolers are an on-orbit experiment that may run 6 months, 1 year, or 5 years; anything beyond 31 days is a bonus; the study does not use 31 days as its main operational pivot point and does not imply swapping or replacing coolers at one month. Matches the parallel Booster Station active-cooling draft. No Rev 1.2 figure is deleted.

**Rev 1.2 (24 Dec 2026, AEDT): working baseline awaiting Craig Hoenderop's sign-off to lock.** Set the active cryocooler runtime window to **1 month (31 days / 744 hours), provisional** — matching the Creare 90 K engineering-model cryocooler's demonstrated 31-day ground thermal-vacuum run at NASA GRC SMiRF (CryoFILL, ICC 24, 16 June 2026) — until longer runtime is demonstrated, per Craig Hoenderop's 24 Dec 2026 voice direction ("we're just gonna make the runtime one month at the moment until it proves itself otherwise"). Kept the 6-month (180-day) figures alongside as the unproven extended-window sensitivity; added the fill-cadence caveat (15–17 tankers inside 31 days requires ~1 tanker every 1.8–2.1 days; once-a-week cadence takes 3.5–4 months) and noted N+2 redundancy (14 installed, 12 running, 2 spares) with on-orbit cooler replacement not yet designed in (UNKNOWN); no Rev 1.1 figure is deleted.

**Rev 1.1 (24 Dec 2026, AEDT): working baseline awaiting Craig Hoenderop's sign-off to lock.** Reworded the opening *What this paper is* section and Headline so readers see immediately that the design has moved from passive MLI alone to the next step: **MLI plus active cryocooling**, targeting as close to zero boil-off as is practicable, with passive MLI kept as the reference baseline. Added **Scenario C (25-cycle reuse, $3.6M/hit hardware-only amortisation, refurb/ops excluded)** to the Headline passive boil-off cost table, the §1.2 launch-cost basis note, and §6.1 / §6.2 (scaled on Falcon 9's 25-flight accounting life per SpaceX's 2026 IPO prospectus), per Craig Hoenderop's 24 Dec 2026 voice request. Published to `github.com/Craignut/starship-station` on Craig Hoenderop's voice go-ahead, 24 Dec 2026 (AEDT). No Rev 1.0 technical figure is changed or deleted; Rev 1.0 is kept unchanged locally.

**Rev 1.0 (22 Dec 2026, AEDT, local only, not published, not on GitHub, no PDF): working baseline awaiting Craig Hoenderop's sign-off to lock.** Folds in today's three Ship Station studies: Ship_Station_Housekeeping_And_Ascent_Check_Rev1.0.md, Ship_Station_ZBO_6Month_Functional_Study_Rev1.0.md and Ship_Station_SunStone_Deployment_Sequence_Rev1.0.md. **Revision numbering:** the latest Ship Station paper draft before this one is Rev 0.9, and no Ship Station paper Rev 1.0 existed on disk, so this revision is Rev 1.0, the next number after Rev 0.9. A voice-call note on 22 Dec 2026 said "Folding the honesty caveat into Rev 1.1 now." That number does not match the Ship Station paper sequence (the Booster Station paper is a separate document at Rev 1.1). No Ship Station paper revision is skipped: Rev 0.9 → Rev 1.0. **Changes:** title set to "Ship Station: Paper Draft, Rev 1.0" (labelling rule); headline gains a Rev 1.0 update block; new §2.4 (housekeeping power, SunStone margin, battery, radiator, added mass and ascent payload check); new §3.5 (6-month functional demonstration scope and the blunt honesty caveat, with its gate table); new §3.6 (SunStone physical deployment sequence and the mast mechanical catch); new §6.3 (6-month orbit-fuel savings and payback); new §8.5 (open items from today's studies); §11 gains Rev 1.0 conclusions. Why: Craig Hoenderop's calls on the voice line, 22 Dec 2026: the 6-month functional window ("we're not looking at life. We're just seeing, uh, if it'll actually work. Say for six months."), the SunStone deployment question ("how the hell we're gonna put these solar panels out"), and "So put that into the next progression on the paper." after the honest answer that the 6-month cooler run is not demonstrated. No Rev 0.9 figure is changed or deleted; Rev 0.9 text is kept and new text is added beside it. Rev 0.8 and Rev 0.9 are kept unchanged.

**Rev 0.8 (22 Dec 2026, AEDT, local only, not on GitHub):** Added §6.1, "Ship Station: delivered orbital propellant price and arriving-ship refill cost". Before: §6 read "Cost (not yet written)". After: §6 holds the delivered orbital propellant price per litre for 15, 16 and 17 tanker launches at US$90.0M/launch (PUBLISHED) and US$45.0M/launch (ASSUMED), and the total fuel value to refill one arriving Ship at 100%, 95%, 7/8 and 6/8 of a tank, framed around mission essentials, not affordability. Why: Craig Hoenderop's call, 22 Dec 2026, "Put them in now." No existing figure changed.
**Rev 0.7 (14 Dec 2026, 9:19 PM AEDT, local only, not on GitHub):** Fault 1 rewritten. Before: "1. **GitHub can't back up two core inputs yet (status rechecked 14 Dec 2026, 5:03 PM AEDT).** GitHub main of MLI-Boiloff-Study (merge commit a5031dd, PR #3, merged 1:22 PM AEDT 14 Dec 2026) holds file 01 Rev 1.1, file 04 Rev 1.2 and file 05 Rev 1.3, under the original file names. File 01 Rev 1.1 carries the 1,170 t LOX / 330 t LCH4 loads, but its litres and $/L are not recomputed and its LH2 56.1 t rows are still present. File 04 Rev 1.2 carries the 1,500 t Ship load, but its Ship rows are still on the Booster Station rate and it has no §5. The 1,530.0 t cross-check (file 01 Rev 1.2) and the 0.60 t/day derivation (file 04 Rev 1.7 §5) exist only locally. Corrected files 01 Rev 1.3, 04 Rev 1.8 and 05 Rev 1.5 are prepared locally and are not on GitHub. Files 06 and 07 are not on GitHub." After: Fault 1 marked RESOLVED; files 01 Rev 1.3, 04 Rev 1.8 and 05 Rev 1.5 are on main as of MLI-Boiloff-Study PR #4 (merge commit 1849fc7, 5:43 PM AEDT); both core inputs are on main; files 06 and 07 are still not on GitHub. Also added §8.3, "Ship Station: User Observation subnote 3, total recall is essential", as a peer to subnote 1. Why: Craig Hoenderop's call, 14 Dec 2026, 9:19 PM AEDT. No figures changed.

**Rev 0.6 (14 Dec 2026, 9:18 PM AEDT, local only, not on GitHub):** Added a user-observation subnote under Fault 4, "Ship Station: User Observation subnote 2 (Fault 4), subcooling managed by orbital timing", and cross-linked it with §8.2, which is renamed "Ship Station: User Observation subnote 1, self-caught faults". Before: Fault 4 had no subnote, and §8.2 had no cross-link. After: Fault 4 carries subnote 2, and the two subnotes link to each other as peer observations. Why: Craig Hoenderop's call, 14 Dec 2026, 9:18 PM AEDT. No figures changed.

**Rev 0.5 (14 Dec 2026, 6:53 PM AEDT, local only, not on GitHub):** Added §8.2, "Ship Station: User Observation subnote" (renamed subnote 1 in Rev 0.6). Before: §8 held §8.1 only. After: §8 holds §8.1 and §8.2. Why: Craig Hoenderop's call, 14 Dec 2026, 6:53 PM AEDT. No figures changed.

**Rev 0.4 (14 Dec 2026, AEDT):** Five known faults fixed on Craig Hoenderop's call ("fix all", 14 Dec 2026). (1) 1,530.0 t used as active figures. §2.2 total with propellant, before: "172.71 t + 1,530.0 t = 1,702.71 t (DERIVED; range 1,697.41–1,708.01 t)"; after: "172.71 t + 1,500 t = 1,672.71 t (DERIVED; range 1,667.41–1,678.01 t)". Headline total mass with propellant, before 1,702.71 t, after 1,672.71 t. §3.3, before "0.0392 %/day of 1,530.0 t", after "0.0400 %/day of 1,500 t". Headline boil-off cost, before: Scenario A $35,052/day; $12.79M/year and Scenario B $70,422/day; $25.70M/year (726.4 L/day split on the 1,530.0 t, priced at the rounded $/L of the 1,040,800 L LOX / 811,400 L fuel tank-volume basis); after: Scenario A $36,000/day; $13.14M/year and Scenario B $72,000/day; $26.28M/year (723.0 L/day split on the 1,170 t / 330 t baseline, priced at the exact $/L of the baseline load in litres; MLI-Boiloff-Study file 05 Rev 1.5, prepared locally, not on GitHub). The 1,530.0 t now appears only where it is labelled as the DERIVED cross-check (§1.2 and Fault 4) and in revision records. (2) Dome reason (§2.1 and §8.1 item 5), before: "(Craig's stated reason; public-source check pending)"; after: the public-source finding with URLs. It corrects the stated location: the header tanks are at the tip of the nosecone, LOX header on top and methane header directly below it, not in the forward dome. The decision (950 m², both domes wrapped) is unchanged. (3) Old GitHub notes (Fault 1 and §10.1), before: "GitHub main still has file 01 Rev 1.0 ... and file 04 Rev 1.1"; after: the GitHub main state checked 14 Dec 2026, 5:03 PM AEDT (file 01 Rev 1.1, file 04 Rev 1.2, file 05 Rev 1.3; files 06 and 07 not on GitHub). The §3.3 citation of "file 04 §5" now says that §5 is in the local revisions only. (4) §1.1, before: "52 m height (PUBLISHED, as cited in the Nov 2026 paper)"; after: "52.1 m height (REPORTED, Block 2, Wikipedia)", with Ship 33 sourced as the first Block 2 Ship (REPORTED, Spaceflight Now). (5) The MLI-Boiloff-Study leftovers are fixed in local files 01 Rev 1.3, 04 Rev 1.8 and 05 Rev 1.5. None of them is on GitHub yet. Why: Craig's call; reported figures over derived. Not changed: the 172 t Block 3 dry mass (still FLAGGED), the line 65 citation, and the 950 m² current baseline. **Double-count fix (Rev 0.4, 14 Dec 2026, 5:09 PM AEDT):** headline boil-off cost, before (launch cost charged once against the LOX litres and again against the LCH4 litres, summed, so counted twice): Scenario A $36,000/day; $13.14M/year and Scenario B $72,000/day; $26.28M/year. After (launch cost charged once against the whole 1,500 t load, 1,807,407 L; blended $24.90/L and $49.80/L): Scenario A $18,000/day; $6.57M/year and Scenario B $36,000/day; $13.14M/year (723.0 L/day × blended $/L; cross-check launch cost × 0.0400 %/day). The $35,052 / $70,422 figures were double counted the same way. Why: launch cost counted twice; Craig Hoenderop's call 14 Dec 2026, 5:09 PM AEDT. **Block 3 references (Rev 0.4, 14 Dec 2026, 5:11 PM AEDT):** dry mass, before: 172 ± 5.3 t (IFT-12, Block 3 Ship, relayed by SpaceX Daily); after: 161 ± 3.6 t (REPORTED, Block 2 Ship, average of the five Block 2 flights IFT-7 to IFT-11, community analysis on r/SpaceXLounge, https://www.reddit.com/r/SpaceXLounge/comments/1oe4c1v/block_2_starship_dry_mass_estimate_from_ift/). Dry mass with MLI, before 172.71 t (range 167.41–178.01 t), after 161.71 t (range 158.11–165.31 t). Total with propellant, before 1,672.71 t (range 1,667.41–1,678.01 t), after 1,661.71 t (range 1,658.11–1,665.31 t). This supersedes the earlier note in this revision line that the 172 t was left unchanged. Also updated: §8.1 item 1, Fault 5 and the Headline. Why: Block 3 references replaced, Craig Hoenderop 14 Dec 2026, 5:11 PM AEDT.

**Rev 0.3 (14 Dec 2026, AEDT):** Vehicle designation corrected to match the Block 2 load baseline, approved by Craig Hoenderop. Before: "Starship V3 Ship" (Preamble; §1.1), "a V3 Ship dry mass" and "the V3 Ship" (§2.2). After: "Starship Block 2 Ship (Ship 33 class)" (Preamble; §1.1), "a Block 2 Ship dry mass" and "the Block 2 Ship" (§2.2). Why: the paper is stated on a Block 2 basis (Craig, 14 Dec 2026); the V3 wording was carried over from the Nov 2026 paper and not updated. Not changed: the 172 ± 5.3 t dry mass (IFT-12, Block 3 Ship) stays as-is and is flagged, as no Block 2 dry-mass source exists. Known faults left in place: dome reason (§2.1, §8.1 item 5), figures still on 1,530.0 t, and the old GitHub notes (Fault 1, §10.1). **Audit fixes (14 Dec 2026, AEDT, Rev 0.3 kept):** §1.2 note on the Nov 2026 split, before "is replaced here by the volume-derived split above", after "is not used. The baseline split is the REPORTED 1,170 t LOX / 330 t LCH4 above; the volume-derived split in the table is a cross-check only." Fault 4, before "the 1,530.0 t assumes 1 atm boiling-point density", after "the 1,530.0 t volume-derived cross-check (not the 1,500 t baseline) assumes 1 atm boiling-point density". Why: both contradicted the REPORTED 1,500 t baseline (error audit, 14 Dec 2026). Wording only; no figures changed. **Audit fixes 2 (14 Dec 2026, AEDT, Rev 0.3 kept):** boil-off split (§3, line 124) before 465.7 kg/day LOX (408.2 L) + 134.3 kg/day LCH4 (318.2 L) = 726.4 L/day on the old 1,530.0 t proportions, after 468.0 kg/day LOX (410.2 L) + 132.0 kg/day LCH4 (312.8 L) = 723.0 L/day on the REPORTED 1,170 t LOX / 330 t LCH4 baseline; headline table (line 41) 726.4 L/day → 723.0 L/day; line 65 citation of file 01 Rev 1.2 labelled local-only. Why: error audit, 14 Dec 2026; total stays 0.60 t/day. **Audit fix 3 (14 Dec 2026, AEDT, Rev 0.3 kept):** headline table (line 41) before 0.0392 %/day of 1,530.0 t, after 0.0400 %/day of 1,500 t (0.60 t/day ÷ 1,500 t, REPORTED baseline). Why: fault flagged after audit fixes 2; Craig Hoenderop asked for the fix.

**Rev 0.2 publication update (14 Dec 2026, AEDT):** Title set to "Ship Station Paper Draft, Rev 0.2" (approved by Craig Hoenderop). Ship Station load moved to the REPORTED Block 2 current baseline per Craig Hoenderop (reported figures over derived). Before: 1,530.0 t (1,187.6 t LOX + 342.4 t LCH4), DERIVED from tank volumes. After: 1,500 t (1,170 t LOX + 330 t LCH4), REPORTED, Block 2 (Wikipedia and Coracle Research, quoting SpaceX's April 2024 announcement; the SpaceX original was not found). Boil-off 0.60 t/day: before, current baseline, DERIVED; after, the same 0.60 t/day, DERIVED, accepted by Craig Hoenderop (14 Dec 2026). Why: Craig's calls, 14 Dec 2026. Figures computed on 1,530.0 t were not recomputed in this revision.

**Revision history:**
**Rev 1.0 (22 Dec 2026, AEDT, local only, not published, not on GitHub, no PDF): working baseline awaiting Craig Hoenderop's sign-off to lock.** Folds in today's three Ship Station studies: Ship_Station_Housekeeping_And_Ascent_Check_Rev1.0.md, Ship_Station_ZBO_6Month_Functional_Study_Rev1.0.md and Ship_Station_SunStone_Deployment_Sequence_Rev1.0.md. **Revision numbering:** the latest Ship Station paper draft before this one is Rev 0.9, and no Ship Station paper Rev 1.0 existed on disk, so this revision is Rev 1.0, the next number after Rev 0.9. A voice-call note on 22 Dec 2026 said "Folding the honesty caveat into Rev 1.1 now." That number does not match the Ship Station paper sequence (the Booster Station paper is a separate document at Rev 1.1). No Ship Station paper revision is skipped: Rev 0.9 → Rev 1.0. **Changes:** title set to "Ship Station: Paper Draft, Rev 1.0" (labelling rule); headline gains a Rev 1.0 update block; new §2.4 (housekeeping power, SunStone margin, battery, radiator, added mass and ascent payload check); new §3.5 (6-month functional demonstration scope and the blunt honesty caveat, with its gate table); new §3.6 (SunStone physical deployment sequence and the mast mechanical catch); new §6.3 (6-month orbit-fuel savings and payback); new §8.5 (open items from today's studies); §11 gains Rev 1.0 conclusions. Why: Craig Hoenderop's calls on the voice line, 22 Dec 2026: the 6-month functional window ("we're not looking at life. We're just seeing, uh, if it'll actually work. Say for six months."), the SunStone deployment question ("how the hell we're gonna put these solar panels out"), and "So put that into the next progression on the paper." after the honest answer that the 6-month cooler run is not demonstrated. No Rev 0.9 figure is changed or deleted; Rev 0.9 text is kept and new text is added beside it. Rev 0.8 and Rev 0.9 are kept unchanged.

**Rev 0.9 (22 Dec 2026, AEDT, local only, not on GitHub):** Propellant-storage baseline flipped to **MLI + active cryocoolers (zero-loss orbit fuel)** as the primary working baseline, on Craig Hoenderop's go-ahead "Flip 'em." (22 Dec 2026), following his working-baseline direction of 22 Dec 2026, 11:31 AM AEDT. Working baseline, not locked; awaiting Craig Hoenderop's sign-off to lock. Before: headline and §3 carried passive MLI boil-off (0.60 t/day) as the current baseline, with no cryocooler plant. After: the headline names MLI + active cryocoolers as the primary working baseline; the passive figures stay as the reference case that the coolers cancel; new §2.3 adds the ZBO plant to the mass summary; new §3.4 adds the Ship Station ZBO cryocooler sizing and packaging; new §6.2 adds orbit-fuel payback; new §8.4 lists ZBO open items; new §11 records the working conclusions. Sources: Ship_Station_ZBO_Cryocooler_Sizing_Rev1.0.md and 07_Zero_Fuel_Evap_Closure_And_Packaging_Rev1.0.md. Rev 0.8 is kept unchanged.

- **Rev 0.8 (22 Dec 2026, AEDT, local only):** added §6.1 delivered orbital propellant price and arriving-ship refill cost (mission essentials, not affordability). No existing figure changed. Not published.
- **Rev 0.7 (14 Dec 2026, AEDT, local only):** Fault 1 marked RESOLVED (files 01, 04 and 05 on main via MLI-Boiloff-Study PR #4, merge commit 1849fc7); added §8.3 Ship Station: User Observation subnote 3, total recall is essential. No figures changed. Not published.
- **Rev 0.6 (14 Dec 2026, AEDT, local only):** added Ship Station: User Observation subnote 2 under Fault 4 (subcooling managed by orbital timing); §8.2 renamed subnote 1 and cross-linked. No figures changed. Not published.
- **Rev 0.5 (14 Dec 2026, AEDT, local only):** added §8.2 Ship Station: User Observation subnote (self-corrections to be tracked under Total Recall). No figures changed. Not published.
- **Rev 0.4 (14 Dec 2026, AEDT):** five known faults fixed ("fix all"). 1,530.0 t active figures moved to 1,500 t (total with propellant 1,702.71 t → 1,672.71 t; §3.3 0.0392 → 0.0400 %/day; headline costs $35,052 / $70,422 per day → $36,000 / $72,000 per day). Dome-reason public-source check done, with a correction to the header-tank location; decision unchanged. Old GitHub notes rewritten to the actual main state. Block 2 height 52 m → 52.1 m (REPORTED), Ship 33 sourced. MLI-Boiloff-Study files 01, 04 and 05 corrected locally. See the revision line at the top. Same day, double-count fix: headline costs $36,000 / $72,000 per day → $18,000 / $36,000 per day (launch cost charged once against the whole 1,500 t load). Why: launch cost counted twice; Craig Hoenderop's call 14 Dec 2026, 5:09 PM AEDT. Block 3 references: dry mass 172 ± 5.3 t (Block 3, IFT-12) → 161 ± 3.6 t (REPORTED, Block 2, IFT-7 to IFT-11); dry mass with MLI 172.71 → 161.71 t; total with propellant 1,672.71 → 1,661.71 t. Why: Block 3 references replaced, Craig Hoenderop 14 Dec 2026, 5:11 PM AEDT.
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
This paper examines a Starship Block 2 Ship (Ship 33 class) used as a low Earth orbit propellant depot, called the **Ship Station**. The work began with passive multilayer insulation (MLI) alone to establish what the depot holds, weighs, and loses to boil-off. Following the delivered orbit-fuel cost and daily boil-off findings, the working baseline has moved to the next step: **MLI plus active cryocooling**, targeting as close to zero boil-off as is practicable. The passive MLI figures remain as the reference case the active cooling plant is sized to cancel. It is an independent engineering write-up from public sources and a stated model. It is not a SpaceX, NASA or FAA document, and SpaceX has not published an on-orbit boil-off rate for Starship.

### What it is not
The Ship Station is not the Booster Station. The Booster Station (a stripped Super Heavy used as a depot) is a separate design with its own paper. **No Booster Station figure is used as a Ship Station figure anywhere in this paper.** The only thing taken from the Booster Station is the **MLI process**: the blanket specification and the method for turning a heat flux into a boil-off rate. That process is reused by reference, not re-derived. It lives in:
- the 1 Dec 2026 Booster paper, §4 "Thermal design and MLI" (Booster_Station_Option_A_Paper_1Dec2026.pdf), and
- Option A Booster Station Schematics Rev 1.1, sheets 1, 6 and 8 (Option_A_Booster_Station_Schematics_Rev1.1_6Dec2026.pdf),

both in github.com/Craignut/booster-station, main branch.

### Headline (Rev 0.9: primary working baseline MLI + active cryocoolers; passive MLI figures kept as reference)

**Primary working baseline (Rev 0.9, wording updated Rev 1.1): MLI plus active cryocooling, targeting as close to zero boil-off as is practicable.** Working baseline, not locked; awaiting Craig Hoenderop's sign-off to lock. Direction set by Craig Hoenderop, 22 Dec 2026, 11:31 AM AEDT; flip applied on his go-ahead "Flip 'em.", 22 Dec 2026. The passive MLI figures below are kept as the reference case the cryocoolers cancel.

| Primary working baseline item (Rev 0.9) | Value | Label |
|---|---|---|
| Storage baseline | MLI + active cryocoolers (as close to zero boil-off as practicable) | Working baseline, not locked |
| Heat leak cancelled | 1.95 kW (1,095.8 W LOX + 854.2 W LCH4, volume-share split) | DERIVED |
| Cryocooler input, Creare N+2 central | 13.099 kWe (range 13.099–25.694 kWe across four published 90 K bases) | DERIVED |
| ZBO hardware mass | 2.857 t (ISS battery) / 2.697 t (modern battery) | DERIVED |
| Dry mass with MLI + ZBO | 164.567 t (161.71 t + 2.857 t) | DERIVED; dry-mass source weak |
| Mass and dollar payback | 4.76 days | DERIVED |
| Passive orbit-fuel loss avoided | $540,000–$612,000/day (US$90.0M/launch, 15–17 tankers) | DERIVED |
| 5-year propellant kept | 1,095.0 t, worth $985.5M–$1,116.9M | DERIVED |

| Item | Value | Label |
|---|---|---|
| Propellant load, incl. headers | 1,500 t (1,170 t LOX + 330 t LCH4) | REPORTED (Block 2) |
| MLI blanket mass | 0.71 t (950 m² × 0.745 kg/m²); range 0.59–0.83 t | DERIVED |
| Passive boil-off with MLI (reference case cancelled by the ZBO coolers, Rev 0.9) | 0.60 t/day = 723.0 L/day; 0.0400 %/day of 1,500 t | DERIVED, accepted by Craig Hoenderop 14 Dec 2026 (split into LOX and LCH4 ASSUMED) |
| Boil-off cost, Scenario A ($45M/hit) | $18,000/day; $6.57M/year (723.0 L/day × $24.90/L blended, launch cost charged once over 1,807,407 L) | DERIVED from ASSUMED launch amortisation |
| Boil-off cost, Scenario B ($90M/hit) | $36,000/day; $13.14M/year (723.0 L/day × $49.80/L blended, launch cost charged once over 1,807,407 L) | DERIVED from ASSUMED launch amortisation |
| Boil-off cost, Scenario C (25-cycle, $3.6M/hit hardware-only; refurb/ops excluded) | $1,440/day; $0.526M/year ($525,600/year) (723.0 L/day × $1.99/L blended, launch cost charged once over 1,807,407 L; scaled on Falcon 9 25-flight accounting life) | DERIVED from ASSUMED 25-cycle hardware-only amortisation |
| Dry mass with MLI | 161.71 t (161 ± 3.6 t + 0.71 t) | REPORTED (weak source, Block 2) + DERIVED |
| Total mass with propellant | 1,661.71 t | DERIVED |

The mass and cost figures are carried through sections 2 and 3 onward; the dollar figures come from MLI-Boiloff-Study file 05 (see §10.1).

**Rev 1.0 update (22 Dec 2026, working baseline awaiting Craig Hoenderop's sign-off to lock):** the Rev 0.9 table above is kept unchanged. Today's studies add the figures below.

| Rev 1.0 item | Value | Label |
|---|---|---|
| Continuous load, ZBO + housekeeping | 13.099 kWe + 1.50 kWe = 14.599 kWe | DERIVED; housekeeping carried from Booster Station (ASSUMED there) |
| 2 Redwire SunStone wings (56.0 kW BOL), spare after ZBO + housekeeping | **21.094 kW BOL** (37.67 %), conservative 0.90 derate kept | DERIVED |
| Added mass on ascent, N+2 (14 coolers), incl. MLI 0.708 t, 2 SunStone, housekeeping, mast mid 0.250 t | **4.209 t** = 12.02 % of 35 t Block 2 reference; 8.77 %–10.32 % of Flight 16's 40.8–48.0 t | DERIVED |
| Added mass on ascent, N+1 (13 coolers) | **4.124 t** (85 kg less than N+2) | DERIVED |
| 6-month (180-day) propellant saved | **108.0 t**, worth **US$97.20M–$110.16M** | DERIVED |
| Full added-mass payback, N+2 / N+1 | **7.01 days** (25.66× mass leverage) / **6.87 days** | DERIVED |
| 6-month run demonstrated on the flight-class 90 K high-capacity cooler | **UNKNOWN**: longest published run 31 days (744 h), ground, NASA GRC | UNKNOWN |
| Rigid aft-hinged mast reaches the forward standoff | **NO**: 3.5 m short (6.0 m blanket width along the mast axis) | DERIVED |
| Deployment exit: jettisonable nose cap | **YES**: 2.87 m opening needed inside the 8.0 m bay, 5.13 m margin | DERIVED |

### Scope and exclusions
- LEO only. One Ship as the depot.
- **No cargo, payload, Starlink or test-dispenser (PEZ dispenser) mass is included in any figure.** None was found in any Ship source, and none is added.
- Nothing is carried over from the Booster Station design (its tiles deletion, engine count, power plant or transfer rules).

### Contents
Preamble · 1 The vehicle · 2 Mass · 3 The MLI process · 4 Bare Ship baseline · 5 Fill counts · 6 Cost · 7 Propellant transfer (optional) · 8 Uncertainties · 9 Methods and labels · Faults flagged in drafting · 10 Sources and revision history · 11 Ship Station: working conclusions (Rev 0.9, with Rev 1.0 additions)

---

## 1. The vehicle

### 1.1 Vehicle
Starship Block 2 Ship (Ship 33 class; Ship 33 was the first Block 2 Ship, flown on Flight 7, REPORTED, Spaceflight Now, 4 Jan 2025, https://spaceflightnow.com/2025/01/04/spacex-to-attempt-first-payload-deployment-engine-reuse-during-starship-flight-7/), 9 m diameter (PUBLISHED, SpaceX specifications) and 52.1 m height (REPORTED, Block 2, Wikipedia "Starship (spacecraft)", https://en.wikipedia.org/wiki/Starship_(spacecraft)). The Nov 2026 paper cited 52 m. SpaceX's Starship page (https://www.spacex.com/vehicles/starship/) gives 52 m / 171 ft but names no block, and it lists a 1,600 t propellant capacity, which does not match the Block 2 load, so it is not used as the Block 2 height source. Orbit for all thermal work: 400 km circular LEO (ASSUMED, the Nov 2026 paper's modelled aggregation altitude).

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
- Launch-cost basis for dollar figures: US$90.0M per dedicated Starship launch (PUBLISHED, Voyager Technologies FY2025 SEC 10-K, 10 Mar 2026); Scenario A $45M/hit (two-cycle reuse), Scenario B $90M/hit (single cycle), and Scenario C $3.6M/hit (25-cycle hardware-only amortisation scaled on Falcon 9's 25-flight accounting life, excluding refurbishment and launch operations) are ASSUMED amortisations.

---

## 2. Mass

### 2.1 MLI baseline (current baseline per Craig's call)
**Areal mass:** 0.745 kg/m², the mid of the Booster spec's 0.62–0.87 kg/m² range for the blanket with a bumper-strip allowance (mid DERIVED; the bumper-strip grid is ASSUMED in the Booster paper). That the Ship carries the same bumper allowance is ASSUMED.

**Area, and how it links mass to heat.** The 1 W/m² + 1 kW basis sets the *heat load*, not the mass. The area ties the two together:

| Case | Area | Source of area | MLI mass at 0.745 kg/m² | Range at 0.62–0.87 kg/m² | Label |
|---|---|---|---|---|---|
| **Current baseline** | **950 m²** | (1.95 kW − 1 kW) ÷ 1 W/m², the area implied by the 0.60 t/day derivation; equals Coracle Research's 950 m² barrel plus two domes (REPORTED, independent analysis, quoted in the Nov 2026 paper) | **0.71 t** (0.708 t) | 0.59–0.83 t (0.589–0.827 t) | DERIVED |

**950 m² MLI area (barrel plus both domes) confirmed: both domes wrapped in MLI at 0.745 kg/m²; barrel-only option retired** (see retired line below). Current baseline per Craig's call (Craig Hoenderop, 14 Dec 2026, 11:43 AM AEDT). Craig's stated reason: the forward dome's header tank holds methane for the landing burn, so it must be insulated. **Public-source check (Rev 0.4), a correction to the stated location:** the header tanks are not in the forward dome of the main tanks. They are mounted at the tip of the payload bay. The LOX header tank forms the top of the nosecone, and the methane header tank is attached directly below it (REPORTED, Wikipedia "Starship (spacecraft)", Payload bay section, https://en.wikipedia.org/wiki/Starship_(spacecraft); no block is named). So the forward header position holds a LOX header and a methane header, not methane only. An older statement by Elon Musk (Feb 2020, prototype era) put the O2 header at the nosecone tip and the CH4 header inside the main CH4 tank (REPORTED, https://elonmuskarchive.org/posts/1230368684226547713). The two sources differ on where the methane header sits. No SpaceX primary source was found that settles it for Block 2. Header tanks being used for landing: SN8 failed its landing "due to low methane header tank pressure" (REPORTED, same Wikipedia page). Whether the nosecone header tanks fall inside the 950 m² wrapped area has not been established (see item 4, §8.1). The decision stands as the current baseline. The 950 m² case is the only MLI case. Not locked.

- **RETIRED (Rev 0.2, 14 Dec 2026):** the Rev 0.1 barrel-only alternative existed as "Alternative; 724 m² (barrel only); π × 9 m × (14.7 m LOX + 10.9 m LCH4); lengths from Coracle Research (REPORTED), area DERIVED in the Nov 2026 paper; 0.54 t (0.539 t); 0.45–0.63 t; DERIVED". Retired 14 Dec 2026, 11:43 AM AEDT, by Craig's call that both domes are wrapped in MLI. No boil-off rate had been derived for the barrel-only case.

The Nov 2026 paper does not state 950 m² as an insulated area; it is back-calculated here from its 1.95 kW.

### 2.2 Dry mass (current baseline, weak source)
- **161 ± 3.6 t: REPORTED, Block 2.** Average dry mass of the Block 2 Ship over the five Block 2 test flights, IFT-7 to IFT-11, from a community analysis of the flight data posted on r/SpaceXLounge, "Block 2 Starship dry mass estimate from IFT flight data" (https://www.reddit.com/r/SpaceXLounge/comments/1oe4c1v/block_2_starship_dry_mass_estimate_from_ift/), read directly on 14 Dec 2026. The same author's earlier analysis over IFT-7 to IFT-10 gave 164 ± 1.4 t (https://www.reddit.com/r/SpaceXLounge/comments/1nfcf8u/block_1_and_block_2_starship_performance_results/). **This is a weak source:** it is a community analysis, not a SpaceX figure. The method, the basis of the ± 3.6 t, and whether any payload or payload simulators are excluded are not stated.
  - **REPLACED (Rev 0.4):** the 172 ± 5.3 t figure (IFT-12, Block 3 Ship, SpaceX Daily, 30 Jun 2026, https://nerranetwork.com/blog/spacex/ep018.html) is no longer used, because it is a Block 3 figure.
- SpaceX has not published a Block 2 Ship dry mass. Public estimates span **85 t to 220 t** (REPORTED): 85 t (Wikipedia, Block 2, "better source needed"), 100 t (Musk, 2021, Block 1), 120, 160 and 200 t (a third-party research note, github.com/mbackschat/starship-physics-lab, last updated 30 Sep 2026), and 220 t (the same note, reconstructed from Flight 13's relight).
- No public itemised split (structure, tanks, TPS, engines, flaps, avionics) was found for the Block 2 Ship, so none is shown.
- **Dry mass with MLI: 161 t + 0.71 t = 161.71 t** (DERIVED; range 158.11–165.31 t using the reported ± 3.6 t). That the reported 161 t contains no MLI blanket is ASSUMED.
- **Total with propellant: 161.71 t + 1,500 t = 1,661.71 t** (DERIVED; range 1,658.11–1,665.31 t).
- Excluded: cargo, payload and test-dispenser (PEZ) mass. See Preamble, Scope and exclusions.

### 2.3 Ship Station: dry mass with MLI + active cryocoolers (Rev 0.9, working baseline, not locked)

| Item | Value | Label |
|---|---|---|
| Dry mass with MLI (§2.2) | 161.71 t | REPORTED (weak source) + DERIVED |
| ZBO hardware, Creare N+2, ISS battery | +2.857 t | DERIVED |
| ZBO hardware, Creare N+2, modern battery | +2.697 t | DERIVED |
| **Dry mass with MLI + ZBO, ISS battery** | **164.567 t** | DERIVED |
| Dry mass with MLI + ZBO, modern battery | 164.407 t | DERIVED |
| Total with propellant (1,500 t), ISS battery | 1,664.567 t | DERIVED |

ZBO hardware is added on top of the MLI; the MLI stays (zero-boil-off works only on top of the insulation). Range across cooler bases: 2.838–4.815 t (ISS battery). Ship Station ascent / orbit insertion with the ZBO mass aboard has not been computed: UNKNOWN.

### 2.4 Ship Station: housekeeping power, SunStone margin and ascent mass (Rev 1.0, working baseline, not locked)

Source: Ship_Station_Housekeeping_And_Ascent_Check_Rev1.0.md (local only). Central basis: Creare N+2, ISS battery, housekeeping 1.5 kWe, mast mid 0.25 t.

**Housekeeping.** 1.50 kWe is carried from the Booster Station Option A dark load (valves, controls, heaters; ASSUMED there). Ship Station has its own Ship-specific housekeeping source: **NO**. A Ship-specific figure is **UNKNOWN**.

**Solar margin.** BOL factor 2.39103.

| Case | ZBO (kWe) | HK (kWe) | Combined BOL required (kW) | Wings | Spare BOL (kW) | Verdict |
|---|---|---|---|---|---|---|
| Creare N+2 central, HK 1.5 | 13.099 | 1.5 | **34.906** | 2 = 56.0 kW | **21.094** (37.67 %) | **YES** |
| Creare N+2 central, HK 1.8 (1.5 + 0.3 standby) | 13.099 | 1.8 | 35.623 | 2 = 56.0 kW | 20.377 | **YES** |
| Creare N+2 central, HK 4.0 (retired Booster figure) | 13.099 | 4.0 | 40.884 | 2 = 56.0 kW | 15.116 | **YES** |
| NASA CFMPP threshold, HK 1.5 | 25.694 | 1.5 | 65.021 | 3 = 84.0 kW | 18.979 | **YES** |
| NASA CFMPP threshold, HK 1.5 | 25.694 | 1.5 | 65.021 | 2 = 56.0 kW | −9.021 | **NO** |

**Eclipse battery, ZBO + housekeeping:** 33.133 kWh → **36.928 kWh** combined (housekeeping share 3.794 kWh); ISS battery mass 0.436 t → **0.486 t** (+0.050 t).

**Radiator band with housekeeping heat (1.5 kW):** 94.640 m² → **104.074 m²** (0.721 t → 0.773 t, +0.052 t). Axial length **3.681 m** full 360° wrap (booked 3.347 m) or **7.362 m** leeward 180° wrap (booked 6.694 m), both inside the 52.1 m Ship cylinder: **YES**. Full wrap applies if TPS is stripped; leeward half wrap applies if TPS tiles stay.

**Swing-out mast + SADA + harness:** mid 0.25 t used (band 0.15–0.35 t), ENGINEERING ESTIMATE. Vendor mass: **UNKNOWN**.

**Mass build-up, Creare N+2 central, ISS battery, HK 1.5 kWe:**

| Item | Mass (t) | Label |
|---|---|---|
| Ship dry mass with MLI | 161.71 | REPORTED (weak) + DERIVED |
| ZBO hardware with model array, ISS battery | 2.857 | DERIVED |
| Replace model array 0.370 t with 2 SunStone wings 0.662 t | +0.292 | DERIVED |
| ZBO hardware with 2 SunStone, ISS battery | 3.149 | DERIVED |
| Housekeeping battery delta, ISS | +0.050 | DERIVED |
| Radiator band growth for housekeeping heat | +0.052 | DERIVED |
| Mast + SADA + harness, mid | +0.25 | ENGINEERING ESTIMATE |
| Added ZBO + wings + housekeeping + mast | 3.501 (3.401–3.601) | DERIVED |
| **Added incl. MLI 0.708 t, N+2** | **4.209** (4.109–4.309) | DERIVED |
| **Added incl. MLI, N+1 (13 coolers)** | **4.124** (85 kg less) | DERIVED |
| **Ship Station ascent dry mass, ISS battery** | **165.211** (165.111–165.311) | DERIVED; dry-mass source weak |
| Same, modern battery | 165.033 (164.933–165.133) | DERIVED |
| Gunter's ~600 kg/wing sensitivity, added incl. MLI | 4.747 (dry 165.749 t) | DERIVED |

Change from the Rev 0.9 dry mass with MLI + ZBO (model array) 164.567 t to 165.211 t: +0.644 t.

**Ascent payload check.** Ship Station is the Ship itself, so the comparison is the added mass against payload capability.

| Case | Added incl. MLI (t) | % of 35 t Block 2 reference | % of 40.8 t | % of 48.0 t | Spare vs 40.8 t | Spare vs 48.0 t |
|---|---|---|---|---|---|---|
| N+2 | 4.209 | 12.02 % | 10.32 % | 8.77 % | 36.59 t | 43.79 t |
| N+1 | 4.124 | 11.78 % | 10.11 % | 8.59 % | 36.68 t | 43.88 t |

- Block 2 payload to orbit **35 t**: REPORTED, Wikipedia "SpaceX Starship" table, with no reusable or expendable statement (reusable or expendable: **UNKNOWN**). 4.209 t = 12.02 % of 35 t; margin 30.791 t.
- Starship Flight 16 launched 21 Dec 2026, 21:13 UTC (22 Dec 2026, 08:13 AEDT) and deployed **24 Starlink V3 satellites** (REPORTED). V3 mass "~2,000 kg class", citing SpaceX's EU prospectus of 5 Jun 2026: 24 × 2,000 kg = **48.0 t**. SpaceX has not published an exact V3 launch mass. The **1.7 t** lower bound (24 × 1.7 t = **40.8 t**) has no source found: lower-bound source **UNKNOWN**.
- The 40.8–48.0 t is satellite mass only; dispenser mass is not included, so the demonstrated lift is at least this.
- **YES** by payload margin. **UNKNOWN** by trajectory: no Ship Station single-launch ascent / orbit-insertion computation exists. **UNKNOWN**: whether TPS tiles, flaps and engines stay; no verified Block 2 mass for them, so no removal saving is computed.

---

## 3. The MLI process

### 3.1 MLI process (reused from the Booster Station by reference)
**Process: reused from the Booster Station by reference.** Same 30-layer (25 mm) blanket specification and the same heat-flux method: a residual flux per square metre of insulated area plus a fixed attachment leak. Layup, layer densities, areal masses and method are in the Booster paper §4 and Schematics Rev 1.1 sheets 1, 6 and 8 (see Preamble, What it is not). They are not repeated or re-derived here.

### 3.2 Heat-leak basis (same method as the Booster Station)
- Residual MLI flux 1 W/m²: ASSUMED, a conservative installed value (Nov 2026 paper). Ground-test references: about 0.67 W/m² (SHIIVER coupons, 260 K warm boundary, PUBLISHED) and 0.22 W/m² (MHTB, 305 K warm boundary, PUBLISHED). None is a flight measurement, and there is no 9 m-class MLI flight data.
- Attachments and plumbing 1 kW: ASSUMED (Nov 2026 paper; stated range 0.3 to 3 kW).
- Total heat leak 950 m² × 1 W/m² + 1,000 W = **1.95 kW**: DERIVED from ASSUMED. This 1.95 kW is the Ship's own total, on the Ship's own area.

### 3.3 Boil-off (passive MLI reference case; superseded as primary baseline by §3.4 in Rev 0.9)
- **0.60 t/day**, 0.0400 %/day of 1,500 t: DERIVED, accepted by Craig Hoenderop (14 Dec 2026; passive reference case from Rev 0.9, not locked) (Nov 2026 paper best passive case; MLI-Boiloff-Study file 04 §5, in local Rev 1.7 and prepared Rev 1.8 only; GitHub main file 04 Rev 1.2 has no §5). Check: 1.95 kW × 86,400 s ÷ 600 kg = 280.8 kJ/kg effective latent heat (DERIVED), against about 278 kJ/kg for a LOX/LCH4 blend at mixture ratio 3.6 (file 04 §5, DERIVED).
- **Split by load mass (ASSUMED):** 468.0 kg/day LOX (410.2 L at 1,141 kg/m³) + 132.0 kg/day LCH4 (312.8 L at 422 kg/m³) = 600.0 kg/day = **723.0 L/day** (DERIVED from ASSUMED), split on the REPORTED 1,170 t LOX / 330 t LCH4 baseline. A split by tank volume or by latent heat would give different numbers; none has been computed.

### 3.4 Ship Station: MLI + active cryocoolers, ZBO sizing and packaging (Rev 0.9)

**Status:** primary working baseline, not locked; awaiting Craig Hoenderop's sign-off to lock. Passive MLI (§3.3) is kept as the reference case.

**Heat leak and split.** 950 m² × 1 W/m² + 1 kW = 1.95 kW (DERIVED from ENGINEERING ESTIMATE). Split by tank volume as in the Booster Station method: LOX 1,095.8 W, LCH4 854.2 W (DERIVED). Leak-and-latent-heat conversion gives 0.589 t/day, 1.8 % below the booked 0.60 t/day; coolers are sized on the 1.95 kW heat, payback on 0.60 t/day.

| Cooler basis (N+2) | Cryocooler input (kWe) | Array BOL (kW) | Array (m² / t) | Battery (kWh) | Battery ISS / modern (t) | Radiator band (m² / t) | ZBO total, ISS (t) | ZBO total, modern (t) | Payback (days) |
|---|---|---|---|---|---|---|---|---|---|
| **Creare flight projection (7.647 W/W @90 K)** | **13.099** | 31.32 | 90.2 / 0.370 | 33.1 | 0.436 / 0.276 | 94.6 / 0.721 | **2.857** | 2.697 | **4.76** |
| NASA CFMPP 90 K goal (8 W/W) | 13.703 | 32.77 | 94.4 / 0.387 | 34.7 | 0.456 / 0.289 | 98.6 / 0.743 | 2.916 | 2.749 | 4.86 |
| NASA/Converter Source Phase I (10.3 W/W) | 17.643 | 42.19 | 121.6 / 0.499 | 44.6 | 0.587 / 0.372 | 124.7 / 0.887 | 2.838 | 2.622 | 4.73 |
| NASA CFMPP 90 K threshold (15 W/W) | 25.694 | 61.43 | 177.0 / 0.726 | 65.0 | 0.855 / 0.542 | 179.7 / 1.190 | 4.815 | 4.501 | 8.02 |

All DERIVED. Cooler units: 12 required + 2 spare = 14 installed (170 W class), 1.190 t. Broad-area-cooling tube network 0.139 t, scaled from the Booster Station 0.30 t by MLI area (ENGINEERING ESTIMATE); unscaled 0.30 t gives 3.018 t and 5.03 days.

**Redundancy sensitivity (Creare):** N 2.687 t / 4.48 days; N+1 2.772 t / 4.62 days; N+2 2.857 t / 4.76 days.

**Packaging (07_Zero_Fuel_Evap_Closure_And_Packaging_Rev1.0.md), Creare central:**

| Item | Value | Fit | Label |
|---|---|---|---|
| Radiator band 94.640 m², full 360° wrap | 3.347 m axial | YES, within 52.1 m | DERIVED |
| Radiator band, leeward-only 180° wrap | 6.694 m axial | YES, within 52.1 m; whether TPS tiles stay is UNKNOWN | DERIVED |
| Deployable wings | 2 × 45.122 m² | YES by area; wing dimensions, stowed envelope and reentry survival UNKNOWN | DERIVED |
| Hull-wrapped array, sun side-on | 10.027 m axial; with band 13.374 m (360°) or 16.722 m (180°) | YES by length; delivered power UNKNOWN (needs ~π × cell area; end-on sun gives at most the 63.62 m² disk) | DERIVED |

### 3.5 Ship Station: 1-month (31-day) conservative demonstrated floor & 6-month sensitivity (Rev 1.3, working baseline, not locked)

**Conservative demonstrated floor — not a replacement schedule (Craig Hoenderop, voice, 24 Dec 2026).** Pending longer demonstrated runtime on the flight-class 90 K Creare cryocooler, **1 month (31 days / 744 hours)** is carried as a **conservative demonstrated floor**, matching the longest published ground thermal-vacuum run of the Creare 90 K high-capacity engineering model (NASA GRC SMiRF CryoFILL, Johnson et al., ICC 24, 16 June 2026: 31 days across steady-state and transient operations; 128 W EM at 90 K vs 170 W flight projection). **This is a floor, not a schedule:** the coolers are an on-orbit experiment that may run 6 months, 1 year, or 5 years — anything beyond 31 days is a bonus. The study does not use 31 days as its main operational pivot point and does not imply swapping or replacing coolers at one month. The 6-month (180-day) window is kept alongside as an unproven extended-window sensitivity.

**1-month (31-day / 744 h) provisional window summary (DERIVED, Creare N+2 central):**
- **Single-unit 90 K ground run-time gate (31 days / 744 h):** **YES (ground TVAC, EM)**; flight-unit zero-g run-time remains **UNKNOWN**.
- **LEO eclipse cycles (400 km, 15.582 orbits/day):** **483.0 cycles** (4.60 % of the ~10,500 ISS Li-ion cycles).
- **Passive boil-off avoided (0.60 t/day × 31 days):** **18.60 t** (22,413 L).
- **Mass leverage over 31 days:** **6.51×** ZBO-only (2.857 t, repaid in 4.76 days); **4.42×** full added mass N+2 (4.209 t, repaid in 7.01 days); **4.51×** full added mass N+1 (4.124 t, repaid in 6.87 days).
- **Orbit-fuel value saved in 31 days:** **US$16.74M–US$18.97M** at US$90.0M/launch (15–17 tankers); **US$0.670M–US$0.759M** at Scenario C US$3.6M/launch (25-cycle hardware-only).
- **CryoFILL SMiRF integration catches carried forward:** (1) 10 L neon buffer tank and compressor bypass valves required to avoid low-pressure chilldown alarms on a large cold tank; (2) flow-meter pressure drop (~2.5 psi) nearly eliminated cooling until removed; (3) tank thermal response lags cryocooler power changes by 8–10 hours.

**Extended 6-month (180-day) sensitivity (retained from Rev 1.0, unproven for 90 K flight-class unit):**

Source: Ship_Station_ZBO_6Month_Functional_Study_Rev1.0.md (local only).

**Scope (Craig Hoenderop, voice, 22 Dec 2026).** The question is whether the Ship Station MLI + active zero-boil-off cryocooler plant runs and holds zero boil-off over a **6-month functional window (180 days / 4,320 hours)**. The 5-year reliability / wear-out requirement is dropped for this check: first see whether it actually works for six months. Basis: Creare flight projection (7.647 W/W at 90 K), ISS Li-ion battery, 2 Redwire SunStone wings, housekeeping 1.5 kWe, mast mid 0.25 t.

**Orbit and window.** 400 km LEO, period 92.414 min, worst eclipse 36.045 min, 15.582 orbits per day (DERIVED).

**6-month gate table (blunt, no soft yes):**

| # | Gate (6-month window) | Verdict | Key figure |
|---|---|---|---|
| 1 | Thermal load and cooling capacity: 1.95 kW leak (1,095.8 W LOX ~90 K + 854.2 W LCH4 ~111.7 K) cancelled by 12 × 170 W units | **YES** | 12 × 170 W = 2,040 W ≥ 1,950 W |
| 2 | Electrical power: 2 SunStone wings (56.0 kW BOL) cover 13.099 kWe ZBO + 1.50 kWe housekeeping = 14.599 kWe | **YES** | Required 34.906 kW BOL; spare **21.094 kW BOL** (37.67 %) with the booked 5-year EOL derate 0.90 kept |
| 3 | Eclipse battery, 36.928 kWh, ~2,805 LEO cycles at 25 % DoD in 180 days | **YES** | 2,804.8 cycles = 26.7 % of the ~10,500 LEO cycles ISS Li-ion batteries were "performing well after" (PUBLISHED, NASA 2018) |
| 4 | Radiator band fit on the 52.1 m Ship cylinder | **YES** | 104.074 m² → 3.681 m full wrap / 7.362 m leeward half wrap |
| 5 | Redundancy: full ZBO held with 1 unit failed | **YES** for N+1 (13 units) and N+2 (14 units); **NO** for N (12 units) | After 1 failure: N+1 has 12 units = 2,040 W; N has 11 units = 1,870 W < 1,950 W. N+2 holds full ZBO with 2 units failed |
| 6a | Creare turbo-Brayton flight run-time heritage ≥ 4,320 h | **YES** | NICMOS: "operated almost continuously for another 6.5 years" (Creare) ≈ 56,979 h; instrument scale, detectors ~75 K |
| 6b | Single high-capacity 90 K flight-class unit run-time heritage ≥ 4,320 h | **NO** published run ≥ 4,320 h found | Longest published: **31 days = 744 h**, ground (NASA GRC CryoFILL, ICC 24, 16 Jun 2026) |
| 6c | 6-month continuous run demonstrated on the flight-class 90 K high-capacity unit | **UNKNOWN** | No published 4,320 h run of this unit found |
| 7 | Added-mass margin against demonstrated LEO lift | **YES** | 4.209 t (N+2) = 12.02 % of 35 t; 8.77 %–10.32 % of Flight 16's 40.8–48.0 t |
| 8 | Ship Station single-launch trajectory / orbit-insertion closure | **UNKNOWN** | No Ship Station ascent computation on disk |
| 9 | Hull configuration (TPS tiles, flaps, engines stay or strip) | **UNKNOWN** | No decision and no verified Block 2 mass split on disk |
| 10 | Multi-unit (12–14 cooler) parallel BAC manifold and zero-g tank integration at 1.95 kW | **UNKNOWN** | Not flight-demonstrated at this scale; an integration / demonstration item, not a life item |
| 11 | Nose-bay mast and wing deployment mechanism | See §3.6 | §3.6 finds the rigid aft-hinged mast **NO**; forward-hinged flip or telescoping mast **YES** by geometry; mechanism choice and dynamics **UNKNOWN** |

**Blunt honesty caveat.** On physics, thermal capacity, solar power, battery cycles, radiator fit, redundancy (N+1 and N+2) and payload margin the answer closes: **YES**. The answer is **not** a flat YES overall. A demonstrated 6-month run of the flight-class 90 K high-capacity Creare cooler is **UNKNOWN**: Creare's smaller turbo-Brayton ran ~6.5 years (~56,979 h) on Hubble NICMOS, but that was an instrument-scale cooler at ~75 K; the longest published run of the flight-class 90 K high-capacity unit is **31 days (744 h)**, on the ground at NASA GRC (CryoFILL, June 2026). Dropping the 5-year wear-out requirement removes the 5-year reliability blocker. It does not by itself demonstrate a 6-month run of the flight-class 90 K unit. Still **UNKNOWN** inside the 6-month window: multi-cooler BAC manifold integration in zero-g, single-launch trajectory closure, and hull configuration (tiles, flaps, engines).

**Redundancy trade for 6 months (Creare central, ISS battery, mast mid).** Required: 12 units (ceil(1,950 / 170)), each rated 170 W at 90 K.

| Case | Units | Added incl. MLI, wings, housekeeping, mast (t) | Full ZBO after 1 failure | Full ZBO after 2 failures | Payback, full added (days) |
|---|---|---|---|---|---|
| N | 12 | 4.039 | **NO** | **NO** | 6.73 |
| **N+1** | **13** | **4.124** | **YES** | **NO** | 6.87 |
| **N+2** | **14** | **4.209** | **YES** | **YES** | 7.01 |

N+1 saves 0.085 t (85 kg) against N+2. Power, battery and radiator do not change between N+1 and N+2 (spares add mass, not running power).

**Fill-timing note against the 31-day demonstrated floor (24 Dec 2026).** Section 5 (fill counts) is not yet written, so no fill schedule is locked. The figures below compare fill duration against the 31-day ground-tested floor for context only — not because coolers are scheduled to stop or be swapped at day 31. Using §6.1's 15–17 tanker launches for a full 1,500 t depot fill, completing the fill and transferring propellant to a departing Ship inside 31 days requires launching a tanker roughly every **1.8 to 2.1 days** (3.5–4 tanker flights per week), a Starship cadence SpaceX has not yet demonstrated. At a slower cadence of 1 tanker per week, the fill alone takes **15–17 weeks (~3.5 to 4 months)**, beyond the 31-day ground-tested floor (meaning the coolers would be running in their unproven bonus regime during fill). Conversely, once multi-pad rapid cadence is achieved, a single fill-and-depart campaign fits inside the 31-day demonstrated floor — and 31 days (744 h) is where NASA GRC stopped the SMiRF CryoFILL ground test, not a demonstrated wear-out failure.

**Redundancy & on-orbit cooler replacement:** N+2 (14 coolers installed, 12 running, 2 spares) covers up to 2 unit failures without swap-out (N+1 covers 1 failure); no one-month swap-out is planned or implied. Actual **on-orbit cooler swap-out / replacement is not yet designed in (UNKNOWN)**.

**Solar derate at 6 months.** The model carries one lumped end-of-life factor F_EOL = 0.90 (5-year LEO radiation and thermal-cycle derate); there is no annual degradation rate in the model. Booked: full 5-year derate kept at 6 months (conservative), spare 21.094 kW. Sensitivity only, 10 % 5-year loss spread linearly: spare 24.272 kW. Bound, no EOL derate: spare 24.584 kW.

6-month savings and payback: see §6.3.

### 3.6 Ship Station: SunStone physical deployment sequence and mast mechanical catch (Rev 1.0, working baseline, not locked)

Source: Ship_Station_SunStone_Deployment_Sequence_Rev1.0.md (local only). Diagram: \`/workspace/fixall/starship-station/Ship_Station_SunStone_Deployment_Diagram_Rev1.0.png\` (local only). Geometry only; no deployment dynamics.

**Wing geometry.** Redwire SunStone: deployed length 19.4 m, stowed width 3.1 m, 331 kg and 28 kW BOL per wing (PUBLISHED, Redwire data sheet v1, 10-2-2025); two wings 662 kg, 56.0 kW BOL. Alternate mass ~600 kg per wing (REPORTED, Gunter's): conflicts with Redwire, **UNKNOWN** which is right. Stowed roll diameter 0.536 m (ENGINEERING ESTIMATE; published value **UNKNOWN**). Deployed width 6.0 m is the NASA iROSA figure; whether it applies to SunStone is **UNKNOWN**. Booms: high-strain composite slit-tube booms deploy the wing on stored strain energy, no deployment motor (PUBLISHED).

**Payload envelope.** 8.00 m diameter dynamic envelope; cylindrical from station 0 to station 8; ogive from station 8 to the top at station 17.24 (PUBLISHED, Starship Users Guide Rev 1.0, March 2020, Fig. 4). Stations in metres from the aft end of the envelope.

**Gate summary:**

| # | Gate | Verdict | Figure |
|---|---|---|---|
| 1 | SunStone stowed width 3.1 m fits inside the 8.0 m payload envelope | **YES** | 3.1 m < 8.0 m |
| 2 | Two stowed wings + mast + strongback fit in the 8.0 m envelope with ≥ 0.5 m wall clearance | **YES** | Assembly 1.672 m × 0.736 m × 4.60 m; side clearance 3.164 m; corner clearance 3.065 m |
| 3 | Starlink Pez slot passes the stowed mast + two-wing assembly | **NO** | Assembly axial length 4.60 m vs slot height ~0.8 m; short by 3.80 m (bare 3.1 m roll: short by 2.30 m) |
| 4 | Clamshell door aperture meets the required side aperture | **UNKNOWN** | Required ≥ 5.60 m axial × ≥ 2.67 m wide; clamshell aperture not published |
| 5 | Jettisonable nose cap gives a forward opening that passes the assembly | **YES** | Opening needed 2.87 m across vs 8.0 m envelope at station 8; margin 5.13 m |
| 6 | Rigid aft-hinged mast reaches the required forward standoff out of the open nose | **NO** | Short by 3.5 m (blanket width along mast axis) or 0.5 m (edge-on) |
| 7 | Forward-hinge 180° flip reaches the required standoff | **YES** | Fits for hinge station ≥ 10.37 (width along axis) or ≥ 8.87 (edge-on) |
| 8 | Axial-forward deployment: 360° SADA rotation clears the 9.0 m hull and nose rim | **YES** | Aft blanket edge 0.500 m forward of the nose tip, constant over 360° |
| 9 | Side 90° swing-out clears the hull | **UNKNOWN** | Needs 0.5 m or 6.5 m standoff beyond the skin depending on blanket orientation; door conflict UNKNOWN |
| 10 | Open clamshell door free of clash / shadowing | **UNKNOWN** | Door size, hinge line and open angle not published |
| 11 | Forward flaps (if kept) free of clash / shadowing | **UNKNOWN** | Flap dimensions and retention UNKNOWN |
| 12 | Deployed wings axially overlap the radiator band | **NO** | Wing aft edge ≥ 9.74 m forward of the barrel start |
| 13 | Radiator view factor unaffected | **UNKNOWN** | Not modelled |
| 14 | Nose mast keeps a mid-body / aft tanker docking side clear | **YES**, conditional | If the docking interface is mid-body or aft; location UNKNOWN |

**Door opening.** The Pez slot is a blunt **NO**: slot ~7.3 m wide × ~0.8 m high (photo estimate, Ringwatchers, REPORTED; not a SpaceX figure), and height is the limit. The Users Guide clamshell is built to close again for return to Earth. If Ship Station stays on orbit and does not re-enter, the door never has to close, and a one-time nose-cap release leaves no hinged door on the hull to clash with the mast or shadow the wings. The cost is a jettison mechanism and a released nose cap as orbital debris or a controlled disposal item; both **UNKNOWN**.

**The mast mechanical catch.** A rigid mast hinged at its aft end and stowed inside the closed nose can reach forward only to the nose tip. The wing root plane must sit forward of the tip by 3.5 m (6.0 m blanket width lying along the mast axis) or 0.5 m (blanket edge-on). **NO** for a rigid aft-hinged mast.

**Closure (make it work).** Hinge the mast at its **forward** end, stow it aft of the hinge, and flip it 180° forward after the cap is released. Required mast length = standoff + (17.24 − hinge station); available stowed length aft of the hinge = hinge station.

| Hinge station (m) | Mast length needed, width along axis (m) | Available aft (m) | Fits |
|---|---|---|---|
| 8.0 | 12.74 | 8.0 | **NO** |
| 10.37 | 10.37 | 10.37 | **YES** |
| 11.0 | 9.74 | 11.0 | **YES** |
| 12.0 | 8.74 | 12.0 | **YES** |
| 13.0 | 7.74 | 13.0 | **YES** |

Alternatives: a telescoping mast, or a forward slide of at least the standoff (3.5 m or 0.5 m). Mechanism choice: **UNKNOWN**, awaiting design. Flip arc radius = mast length, e.g. 8.74 m for hinge station 12. Swept clearance during the flip itself: **UNKNOWN** (not simulated).

**Six-stage deployment sequence (working baseline: nose cap + axial-forward mast):**
- **Stage 0: Launch stowed and latched.** Both wings rolled, parallel to the mast spine on the Ship axis inside the 8.0 m payload bay, on the strongback. Launch locks (HDRMs) carry ascent loads. Lock type, count and bulkhead ring load rating: **UNKNOWN**. Stowed fit: **YES**.
- **Stage 1: Nose-cap release.** The nose cap forward of station 8 is released and moved clear. Opening 8.0 m vs 2.87 m needed: **YES**. Clamshell alternative: **UNKNOWN**. Pez slot: **NO**.
- **Stage 2: Mast deployed forward, clear of the hull.** Forward-hinged 180° flip out the open nose (hinge station ≥ 10.37 m), or telescoping mast / 3.5 m forward slide. The flip needs the nose shell forward of the hinge removed, which the nose-cap release does if the cut is at or aft of the hinge.
- **Stage 3: Wing yokes into a 180° opposed pair.** The two stowed rolls rotate outboard on their root yokes into a balanced port / starboard pair. Root offset from the mast axis 0.518 m (ENGINEERING ESTIMATE layout). Tip-to-tip span: 2 × 19.4 = **38.8 m** with roots on the axis; **39.836 m** with the 0.518 m root offsets. Yoke length along the span: **UNKNOWN**.
- **Stage 4: Composite booms unroll to 19.4 m, both wings.** Mandrel HDRMs release; stored strain energy in the slit-tube booms unrolls each blanket to 19.4 m. Both wings should unroll together so the pair stays balanced. Release timing and tip-whip: **UNKNOWN** (dynamics / FEA required). Base reaction loads on Ship Station's attitude control: **UNKNOWN**.
- **Stage 5: SADA sun-tracking and power cut-in.** The SADA turns the pair about the mast axis. Aft blanket edge 0.500 m forward of the nose tip over the full 360°: clears hull and nose rim, **YES**. Swept tip radius 19.918 m; swept inner radius 0.518 m.

**Clearance audit.** Wings sit forward of the nose tip; nose envelope taper 9.24 m; wing aft edge ≥ 9.74 m forward of the barrel start, so no axial overlap with the radiator band (3.681 m full wrap / 7.362 m leeward half wrap): overlap **NO**. Radiator view factor to deep space: **UNKNOWN**. Tanker docking corridor: **YES**, conditional on a mid-body or aft docking location (**UNKNOWN**; §8.1 item 2).

**Mechanical UNKNOWN items:**
1. SunStone stowed roll diameter (published); 0.536 m is an ENGINEERING ESTIMATE.
2. SunStone deployed width; 6.0 m is the NASA iROSA figure.
3. SunStone mass: 331 kg (Redwire) vs ~600 kg (Gunter's).
4. SunStone root yoke, canister, HDRM bolt pattern and SADA interface dimensions.
5. SunStone deployment rate-control device and deployment time.
6. Mast, hinge, strongback and yoke dimensions (ENGINEERING ESTIMATE used).
7. Clamshell door aperture size, hinge line and open angle.
8. Pez slot size is a photo estimate, not SpaceX published.
9. Starship Block 2/3 payload-bay bulkhead ring load ratings.
10. Mast deployment torque, boom release shock, tip-whip and base reaction dynamics (FEA required).
11. Swept clearance during the 180° mast flip (not simulated).
12. Forward flap dimensions and retention.
13. Radiator band axial position and view-factor effect.
14. Tanker docking interface location.
15. Nose-cap jettison mechanism, cut plane and disposal of the released cap.

---

## 4. Bare Ship baseline (not yet written)

---

## 5. Fill counts (not yet written)

---

## 6. Cost

### 6.1 Ship Station: delivered orbital propellant price and arriving-ship refill cost (Rev 0.8)

**Framing.** This section is framed around **mission essentials**: what it takes to depart LEO for the Moon or Mars. It is not framed around affordability.

**Motive — "orbit fuel" and the push toward zero loss (Craig Hoenderop, 22 Dec 2026).** Once lifted to low Earth orbit, propellant is no longer Earth fuel — it is **orbit fuel**, a different commodity whose cost is dominated by the delivery flights to LEO. Investigating the estimated delivered price per litre of orbit fuel (US$746.93–$846.52/L blended, US$1,026.90–$1,163.82/L LOX, US$379.80–$430.44/L LCH4 at US$90.0M/launch across 15–17 tankers; `DERIVED`) shows that even low passive MLI boil-off vents away hundreds of thousands of dollars of orbit fuel every day — roughly **US$540,000/day** (US$197.1M/year) at Ship Station's 0.60 t/day passive rate, and roughly **US$828,000/day** (US$302.2M/year) at Booster Station Option A's 0.92 t/day passive rate (both `DERIVED` on the 15-tanker US$90.0M/launch basis of US$900,000/t). That finding is what triggered the push toward **zero-loss** orbital propellant storage: venting roughly US$540,000 to US$828,000 per day of orbit fuel into space justifies additional capital and engineering effort to eliminate the loss, including revisiting active **cryocoolers** on orbit (previously excluded from the passive Option A baseline). **Baseline direction update (Craig Hoenderop, 22 Dec 2026, 11:31 AM AEDT — working baseline, not locked):** MLI + active cryocooling (zero-loss orbit fuel) is now elevated to the primary target above passive boil-off-tolerant storage for both Ship Station and Booster Station; the previously shelved cryocooler design track is reactivated for close-out.

**Launch-cost basis.**
- **US$90.0M per launch**: PUBLISHED, Voyager Technologies FY2025 SEC 10-K, 10 Mar 2026, single-cycle, zero reuse credit. This is the basis Craig Hoenderop set on 22 Dec 2026 ("So it's 90 million. Run on those numbers.").
- **US$45.0M per launch**: ASSUMED, 2-cycle reuse. Shown alongside for reference only.
- All figures are in **USD**.

**Full Ship Station load:** 1,500 t / 1,807,407 L (1,025,416 L LOX at 78% mass share + 781,991 L LCH4 at 22% mass share). DERIVED, Ship Station Paper Rev 0.7. Starship runs LOX and liquid methane (LCH4), not hydrogen.

**Delivered orbital propellant price, 15 to 17 tanker launches to fill one Ship Station.** DERIVED: total launch cost ÷ litres. Component prices allocate the total by mass share (78% LOX, 22% LCH4) and divide by that component's litres.

| Tanker launches, at US$90.0M/launch (PUBLISHED) | Total fill cost | Blended | LOX (78% mass) | LCH4 (22% mass) |
|---|---|---|---|---|
| 15 launches | $1.350B | **$746.93/L** (74,693 ¢/L) | **$1,026.90/L** (102,690 ¢/L) | **$379.80/L** (37,980 ¢/L) |
| 16 launches | $1.440B | **$796.72/L** (79,672 ¢/L) | **$1,095.36/L** (109,536 ¢/L) | **$405.12/L** (40,512 ¢/L) |
| 17 launches | $1.530B | **$846.52/L** (84,652 ¢/L) | **$1,163.82/L** (116,382 ¢/L) | **$430.44/L** (43,044 ¢/L) |

At US$45.0M/launch (ASSUMED), every figure halves:

| Tanker launches, at US$45.0M/launch (ASSUMED) | Total fill cost | Blended | LOX (78% mass) | LCH4 (22% mass) |
|---|---|---|---|---|
| 15 launches | $675.0M | $373.46/L (37,346 ¢/L) | $513.45/L (51,345 ¢/L) | $189.90/L (18,990 ¢/L) |
| 16 launches | $720.0M | $398.36/L (39,836 ¢/L) | $547.68/L (54,768 ¢/L) | $202.56/L (20,256 ¢/L) |
| 17 launches | $765.0M | $423.26/L (42,326 ¢/L) | $581.91/L (58,191 ¢/L) | $215.22/L (21,522 ¢/L) |

At US$3.6M/launch (Scenario C, ASSUMED 25-cycle hardware-only amortisation scaled on Falcon 9's 25-flight accounting life; refurbishment and launch operations excluded):

| Tanker launches, at US$3.6M/launch (Scenario C, ASSUMED) | Total fill cost | Blended | LOX (78% mass) | LCH4 (22% mass) | Passive boil-off (0.60 t/day) |
|---|---|---|---|---|---|
| 15 launches | $54.0M | $29.88/L (2,988 ¢/L) | $41.08/L (4,108 ¢/L) | $15.19/L (1,519 ¢/L) | $21,600/day ($7.884M/year) |
| 16 launches | $57.6M | $31.87/L (3,187 ¢/L) | $43.81/L (4,381 ¢/L) | $16.20/L (1,620 ¢/L) | $23,040/day ($8.410M/year) |
| 17 launches | $61.2M | $33.86/L (3,386 ¢/L) | $46.55/L (4,655 ¢/L) | $17.22/L (1,722 ¢/L) | $24,480/day ($8.935M/year) |

**One litre of each, at the pump in orbit (15 launches).** At US$90.0M/launch: LOX $1,026.90 + LCH4 $379.80 = **$1,406.70**. At US$45.0M/launch: LOX $513.45 + LCH4 $189.90 = **$703.35**. DERIVED.

**Basis note.** These delivered prices charge the tanker launches that fill the station. They are a different basis from the headline boil-off prices of $24.90/L (Scenario A), $49.80/L (Scenario B), and $1.99/L (Scenario C), which amortise the station's own pad load and launch once over 1,807,407 L. The two are not interchangeable.

**Total fuel value to refill one arriving Ship at Ship Station.** DERIVED from ASSUMED refill fractions.

- **Residual fuel on arrival: UNKNOWN.** SpaceX has not published it. Reaching LEO consumes nearly all ascent propellant, leaving only header reserves and residuals, so a real top-up is typically more than 7/8 of a tank, closer to about 95% or more. Craig Hoenderop's estimates on 22 Dec 2026 were 7/8 and 6/8 of a tank.

| Refill case | Propellant | Litres | At US$90.0M/launch, 15–17 tankers | At US$45.0M/launch, 15–17 tankers (ASSUMED) |
|---|---|---|---|---|
| Full tank, 100% | 1,500.0 t | 1,807,407 L | **$1.350B–$1.530B** | $675.0M–$765.0M |
| 95% top-up (ASSUMED) | 1,425.0 t | 1,717,037 L | **$1.283B–$1.454B** | $641.2M–$726.8M |
| 7/8 tank, 87.5% (ASSUMED) | 1,312.5 t | 1,581,481 L | **$1.181B–$1.339B** | $590.6M–$669.4M |
| 6/8 tank, 75.0% (ASSUMED) | 1,125.0 t | 1,355,555 L | **$1.013B–$1.148B** | $506.3M–$573.8M |

*Rounding note (Rev 0.8):* the 6/8 row at US$90.0M is exactly $1.0125B–$1.1475B, shown above as the notes' $1.013B–$1.148B. The 95% row at 15 launches and US$90.0M is exactly $1.2825B, shown as $1.283B.

*No item in this design is locked without Craig Hoenderop's explicit sign-off.*

### 6.2 Ship Station: orbit-fuel payback of MLI + active cryocoolers (Rev 0.9)

US$90.0M per launch (PUBLISHED, Voyager Technologies FY2025 SEC 10-K). Value per tonne delivered: $900,000 (15 tankers), $960,000 (16), $1,020,000 (17) (DERIVED).

| Item | 15 tankers | 16 tankers | 17 tankers | Label |
|---|---|---|---|---|
| Passive loss at 0.60 t/day | $540,000/day | $576,000/day | $612,000/day | DERIVED |
| Value of central ZBO mass 2.857 t (= dollar payback at 4.76 days) | $2,571,289 | $2,742,708 | $2,914,127 | DERIVED |
| 5-year propellant kept, 1,095.0 t | $985.5M | $1,051.2M | $1,116.9M | DERIVED |

Dollar payback period equals mass payback period (4.76 days) because the daily dollar rate is daily mass × a fixed $/t. ZBO hardware purchase cost: UNKNOWN, not included. The headline Scenario A / B boil-off prices ($24.90/L, $49.80/L) are a different basis (station's own launch amortised once) and are kept for reference only.

### 6.3 Ship Station: 6-month orbit-fuel savings and payback (Rev 1.0, working baseline, not locked)

Source: Ship_Station_ZBO_6Month_Functional_Study_Rev1.0.md §7. Window 180 days.

| Item | Value | Label |
|---|---|---|
| Passive boil-off avoided, 0.60 t/day × 180 days | **108.0 t** | DERIVED |
| Orbit-fuel value at US$900,000/t (15 tankers) | **US$97.20M** | DERIVED |
| At US$960,000/t (16 tankers) | US$103.68M | DERIVED |
| At US$1,020,000/t (17 tankers) | **US$110.16M** | DERIVED |

| Hardware basis | Mass (t) | Payback (days) | 6-month mass leverage (108.0 t ÷ mass) |
|---|---|---|---|
| ZBO only, N+2, model array | 2.857 | 4.76 | 37.80× |
| Full added, N+2, incl. MLI, SunStone, housekeeping, mast | 4.209 | **7.01** | **25.66×** |
| Full added, N+1, incl. MLI, SunStone, housekeeping, mast | 4.124 | 6.87 | 26.19× |

Hardware purchase cost is not included: **UNKNOWN**.

---

## 7. Propellant transfer (optional) (not yet written)

---

## 8. Uncertainties

### 8.1 Open items (none is decided except item 5, settled by Craig's call; nothing is assumed to settle the rest)
1. **TPS, flaps and engines.** No source decides whether the depot Ship keeps them. The reported 161 t dry mass is for the flight vehicle. The Booster Station's tile deletion is a Booster design choice and is not carried over.
2. **Docking and seal specification.** No Ship Station spec exists.
3. **Ship Station layout and architecture.** None exists.
4. **MLI over the TPS.** How the blanket sits over tiles, flaps, headers and domes has not been studied. The 0.60 t/day assumes a blanket over 950 m² with no tile interaction.
5. **MLI area: barrel plus both domes.** Settled by Craig's call (14 Dec 2026, 11:43 AM AEDT): 950 m² MLI area (barrel plus both domes) confirmed; both domes wrapped in MLI at 0.745 kg/m²; barrel-only option retired (see §2.1). Current baseline per Craig's call. Craig's stated reason: the forward dome's header tank holds methane for the landing burn, so it must be insulated. **Public-source check (Rev 0.4), a correction to the stated location:** the header tanks are not in the forward dome of the main tanks. They are mounted at the tip of the payload bay. The LOX header tank forms the top of the nosecone, and the methane header tank is attached directly below it (REPORTED, Wikipedia "Starship (spacecraft)", Payload bay section, https://en.wikipedia.org/wiki/Starship_(spacecraft); no block is named). So the forward header position holds a LOX header and a methane header, not methane only. An older statement by Elon Musk (Feb 2020, prototype era) put the O2 header at the nosecone tip and the CH4 header inside the main CH4 tank (REPORTED, https://elonmuskarchive.org/posts/1230368684226547713). The two sources differ on where the methane header sits. No SpaceX primary source was found that settles it for Block 2. Header tanks being used for landing: SN8 failed its landing "due to low methane header tank pressure" (REPORTED, same Wikipedia page). Whether the nosecone header tanks fall inside the 950 m² wrapped area has not been established (see item 4, §8.1). The decision stands as the current baseline.
6. **Dry-mass source.** One reported figure from a weak source; range 85–220 t.
7. **Tank volumes.** The 1,023 / 792 / 17.8 / 19.4 m³ figures need a primary source, and the loaded density needs a decision (1 atm NBP versus subcooled).
8. **LOX / LCH4 boil-off split.** Load-mass split is ASSUMED; other splits are not computed.

### 8.2 Ship Station: User Observation subnote 1, self-caught faults
*User observation by Craig Hoenderop (author), 14 Dec 2026, 6:53 PM AEDT. Recorded as stated; not a design item.*

Across this study, errors were repeatedly caught before publication. Two examples are recorded in this paper's revision lines:
1. **Launch-cost double count** (Rev 0.4, 5:09 PM AEDT): the launch cost was charged once against the LOX litres and again against the LCH4 litres. Corrected to one charge against the whole 1,500 t load (Scenario A $36,000/day → $18,000/day; Scenario B $72,000/day → $36,000/day).
2. **V3 / Block 2 / Block 3 reference mix-up** (Rev 0.3 and Rev 0.4, 5:11 PM AEDT): "V3 Ship" wording on a Block 2 basis, and a Block 3 dry mass (172 ± 5.3 t, IFT-12) used in Ship Station figures. Corrected to Block 2 wording and 161 ± 3.6 t (REPORTED, Block 2, IFT-7 to IFT-11).

Craig's note: these self-corrections should be tracked as part of the Total Recall workstream, for two reasons. They show where blind spots form, and the current durable memory does not retain them once the fix lands.

Peer observation: see Ship Station: User Observation subnote 2 (Fault 4), subcooling managed by orbital timing, in the faults list. Peer observation: see §8.3, Ship Station: User Observation subnote 3, total recall is essential.

### 8.3 Ship Station: User Observation subnote 3, total recall is essential
*User observation by Craig Hoenderop (author), 14 Dec 2026, 9:19 PM AEDT. Recorded as stated.* Craig flagged tonight that total recall is essential. Self-caught faults (subnote 1) and orbital-timing insights such as the subcooling one (subnote 2, under Fault 4) keep evaporating from durable memory once they are fixed or recorded. Peer observation to §8.2, Ship Station: User Observation subnote 1, self-caught faults.


### 8.4 Ship Station: ZBO open items (Rev 0.9)

1. Ship Station housekeeping power and existing power baseline: UNKNOWN.
2. Whether the Ship keeps TPS tiles, flaps and engines: UNKNOWN (§8.1 item 1).
3. Array placement on the Ship, and hull-wrap delivered power: UNKNOWN. No Ship Station layout exists (§8.1 item 3).
4. Ship broad-area-cooling tube mass: ENGINEERING ESTIMATE by area scaling (0.139 t); no Ship-specific figure.
5. 5-year reliability for 12 Ship Station cooler units (N+2): UNKNOWN, not re-run.
6. ZBO hardware purchase cost: UNKNOWN.
7. LOX/LCH4 heat split (volume share used; load-mass split gives 13.244 kWe, 2.871 t, 4.79 days): not decided.
8. Booked 0.60 t/day vs leak-derived 0.589 t/day reference: not decided.
9. Which cooler basis to carry as central: not decided.
10. Ship Station ascent / insertion with ZBO mass aboard: UNKNOWN, not computed.

### 8.5 Ship Station: open items from the 22 Dec 2026 studies (Rev 1.0)

1. 6-month continuous run of the flight-class 90 K high-capacity cooler: **UNKNOWN** (longest published 31 days / 744 h, ground).
2. Multi-unit parallel BAC manifold and zero-g tank integration at 1.95 kW: **UNKNOWN**.
3. Ship Station single-launch trajectory / orbit-insertion closure: **UNKNOWN**.
4. Hull configuration: TPS tiles, flaps, engines stay or strip: **UNKNOWN**.
5. Ship-specific housekeeping power (1.5 kWe carried from Booster Station): **UNKNOWN**.
6. Source of the 1.7 t per Starlink V3 lower bound: **UNKNOWN**.
7. Whether the 35 t Block 2 payload figure is reusable or expendable: **UNKNOWN**.
8. Mast + SADA + harness vendor mass (0.15–0.35 t sensitivity band, ENGINEERING ESTIMATE): **UNKNOWN**.
9. Mast mechanism choice (forward-hinged flip or telescoping mast / forward slide): **UNKNOWN**, awaiting design.
10. SunStone deployment mechanical UNKNOWN items: §3.6 list, 15 items.
11. ZBO hardware purchase cost: **UNKNOWN**.
12. Annual solar-array degradation rate (only the lumped 5-year 0.90 factor is in the model): **UNKNOWN**.
13. §8.4 item 1 (housekeeping power and existing power baseline): housekeeping is now carried at 1.5 kWe from Booster Station (§2.4); a Ship-specific figure stays **UNKNOWN**.
14. §8.4 item 3 (array placement): the nose-bay mast deployment is now studied (§3.6); mechanism design stays **UNKNOWN**.
15. On-orbit cryocooler swap-out / replacement architecture and Starship tanker fill cadence against the 1-month (31-day) provisional ZBO window (1.8–2.1 days/tanker for 15–17 launches vs 3.5–4 months at 1/week): **UNKNOWN**.

---

## 9. Methods and labels

### 9.1 Labels
Every number carries one of four tags. **PUBLISHED**: taken from a cited primary public source. **REPORTED**: taken from a secondary, independent or unverified public report, not a primary source. **DERIVED**: computed from labelled inputs; "DERIVED from ASSUMED" means at least one input is assumed. **ASSUMED**: a stated assumption, not a source value. Figures are exact as computed; nothing is rounded to soften it.

---

## Faults flagged in drafting (Rev 0.1 review)

1. **RESOLVED in Rev 0.7. Ship Station core inputs are now on GitHub main (checked 14 Dec 2026, 9:19 PM AEDT).** MLI-Boiloff-Study PR #4 (https://github.com/Craignut/MLI-Boiloff-Study/pull/4) merged to main at 5:43 PM AEDT on 14 Dec 2026 (merge commit 1849fc7). Main now holds file 01 Rev 1.3, file 04 Rev 1.8 and file 05 Rev 1.5, under the original file names. Both core inputs are on main. File 01 Rev 1.3 carries the 1,500 t baseline litres and $/L, removes the LH2 rows, and keeps the 1,530.0 t as a DERIVED cross-check only. File 04 Rev 1.8 moves the Ship rows to the Ship Station's 0.60 t/day and adds §5, the 0.60 t/day derivation. *Still not on GitHub:* files 06 and 07 (not in the main listing, checked 9:19 PM AEDT). *Not updated in this revision:* this paper's citations of file 01 Rev 1.2 and file 04 Rev 1.7 §5, the §10.1 source-status notes, and the "prepared locally, not on GitHub" wording for file 05 Rev 1.5 in the Rev 0.4 revision line and §3.3.
2. **RETIRED in Rev 0.2.** ~~The 950 m² area is back-calculated from 1.95 kW, not sourced. Dome insulation not settled. The 0.54 t barrel-only option has no boil-off rate of its own yet.~~ Retired by Craig's call (14 Dec 2026, 11:43 AM AEDT): both domes are wrapped in MLI, so the barrel-only option is retired. *Still stands as a sourcing note:* the 950 m² area is back-calculated from the 1.95 kW total; no source states it (see §2.1).
3. **The 1.95 kW is the Ship's own figure.** The 1 W/m² + 1 kW method is shared with Booster Station, but the 1.95 kW total belongs to the Ship's 950 m² only.
4. **The tank volumes have no primary source,** and the 1,530.0 t volume-derived cross-check (not the 1,500 t baseline) assumes 1 atm boiling-point density. Subcooled loading would carry more mass in the cross-check.
   - **Ship Station: User Observation subnote 2 (Fault 4), subcooling managed by orbital timing.** *User observation by Craig Hoenderop (author), 14 Dec 2026, 9:18 PM AEDT. Recorded as stated. These are Craig's stated values; none of them has been checked against a source or computed in this paper.* Subcooled propellant (LOX chilled below its 1 atm boiling point, about 5 % denser) can be sustained across a full dark orbit, because the radiative sink to deep space (about 3 K), together with good MLI insulation, sets the equilibrium temperature with no solar top-up. The sun-side pass then self-thaws the propellant without heaters. So subcooling is managed by orbital timing rather than by active thermal control: load at the right orbital phase, so that the density at burn matches the mission need. *Not yet reconciled:* how this sits against the 1.95 kW heat-leak basis (§3.2) and the 0.60 t/day boil-off (§3.3) has not been studied. Peer observation: see §8.2, Ship Station: User Observation subnote 1, self-caught faults.
5. **The 161 t dry mass is a weak source.** It's a community Reddit analysis of the Block 2 flight data (read directly), not a SpaceX figure. Adding the MLI on top assumes the 161 t doesn't already include any. (Rev 0.4: replaced the 172 t Block 3 figure.)
6. **RESOLVED in Rev 0.2.** The section order differed from the scope. The scope had section 1 as the vehicle and section 2 as mass; Rev 0.1 wrote them as introduction and design basis. Resolved by the Rev 0.2 reorder to the scoped outline.

---

## 10. Sources and revision history

### 10.1 Source status
- **MLI-Boiloff-Study file 05:** GitHub main holds Rev 1.3 (PR #3, https://github.com/Craignut/MLI-Boiloff-Study/pull/3, merged 1:22 PM AEDT on 14 Dec 2026), with visits, losses and costs still on the 1,530.0 t basis. The dollar figures in this paper are from file 05 Rev 1.5, prepared locally on 14 Dec 2026 and not on GitHub. Earlier, PR #2 (https://github.com/Craignut/MLI-Boiloff-Study/pull/2) merged Rev 1.2 at 11:28 AM AEDT on 14 Dec 2026 (UTC 00:28:11).
- The 1,530.0 t cross-check (file 01 Rev 1.2) and the 0.60 t/day derivation (file 04 Rev 1.7 §5) exist **only locally**. GitHub main (checked 14 Dec 2026, 5:03 PM AEDT) holds file 01 Rev 1.1 (1,170 t / 330 t loads; litres and $/L not recomputed; LH2 56.1 t rows still present) and file 04 Rev 1.2 (1,500 t Ship load; Booster Station rate on Ship rows; no §5). Corrected files 01 Rev 1.3, 04 Rev 1.8 and 05 Rev 1.5 are prepared locally and are not on GitHub. Files 06 and 07 are not on GitHub.
- The Booster Station Schematics Rev 1.2 (11 Dec 2026) exists only locally. Rev 1.1 is the version on GitHub, and the one cited here.
- Nov 2026 paper: Starship_Boil-off_Hoenderop_Nov2026.pdf (Craig Hoenderop, November 2026).

### 10.2 Revision history

See the revision history at the top of this draft (Rev 0.1 to Rev 1.3).

---

## 11. Ship Station: working conclusions (Rev 0.9, with Rev 1.0 additions)

1. **Primary working baseline: MLI + active cryocoolers (zero-loss orbit fuel).** Working baseline, not locked; awaiting Craig Hoenderop's sign-off to lock. Passive MLI (0.60 t/day) is retained as the reference case the coolers cancel.
2. Cancelling the 1.95 kW leak takes 13.099 kWe (Creare N+2 central).
3. ZBO hardware adds 2.857 t (ISS battery) or 2.697 t (modern), bringing dry mass with MLI from 161.71 t to 164.567 t (ISS).
4. The ZBO mass is repaid by 4.76 days of avoided boil-off, worth $2.571M–$2.914M of orbit fuel at US$90.0M/launch across 15–17 tankers. Over 5 years 1,095.0 t is kept, worth $985.5M–$1,116.9M.
5. Packaging fits by length: radiator band 3.347 m full wrap or 6.694 m leeward half wrap within 52.1 m; wings 2 × 45.122 m² or a 10.027 m side-on hull wrap. Array placement and hull-wrap delivered power remain UNKNOWN.
6. Open items in §8.4 stay UNKNOWN until sourced or decided.

**Rev 1.0 additions (22 Dec 2026, working baseline awaiting Craig Hoenderop's sign-off to lock):**

7. With housekeeping (1.50 kWe) added, the continuous load is 14.599 kWe; 2 SunStone wings (56.0 kW BOL) leave 21.094 kW BOL spare (37.67 %). Added mass on ascent is 4.209 t (N+2) or 4.124 t (N+1), 12.02 % of the 35 t Block 2 reference and 8.77 %–10.32 % of Flight 16's 40.8–48.0 t: **YES** by payload margin.
8. 6-month functional scope: 108.0 t saved in 180 days (US$97.20M–$110.16M); full added mass repaid in 7.01 days (N+2) or 6.87 days (N+1). Thermal capacity, power, battery (2,804.8 cycles), radiator, redundancy (N+1, N+2) and payload margin: **YES**. A demonstrated 6-month run of the flight-class 90 K high-capacity cooler: **UNKNOWN** (longest published 31 days / 744 h). Zero-g multi-cooler BAC manifold integration, trajectory closure and hull configuration: **UNKNOWN**.
9. SunStone deployment: stowed fit in the 8.0 m nose bay **YES**; Pez slot **NO**; clamshell door **UNKNOWN**; jettisonable nose cap **YES**. Rigid aft-hinged mast **NO** (3.5 m short); forward-hinged 180° flip (hinge station ≥ 10.37 m) or telescoping mast / 3.5 m forward slide closes it by geometry. Deployed wings clear the hull by 0.500 m through 360° SADA rotation. Mechanism choice, deployment dynamics and the §3.6 mechanical items stay **UNKNOWN**.
10. **Rev 1.3 (24 Dec 2026):** The **1-month (31-day / 744 h)** active cryocooler runtime is carried as a **conservative demonstrated floor, not a replacement or swap-out schedule**: the coolers are an on-orbit experiment that may run 6 months, 1 year, or 5 years, with anything past 31 days treated as a bonus and no 1-month swap-out implied (6-month figures retained as an unproven sensitivity). For cadence context, a 1,500 t fill (15–17 tankers) fits inside the 31-day floor at ~1 tanker every 1.8–2.1 days (at 1 tanker/week, fill takes 3.5–4 months, operating in the unproven bonus regime). N+2 redundancy (14 coolers installed, 12 running, 2 spares) covers 2 failures without swap-out; on-orbit cooler replacement is **UNKNOWN** (not yet designed in). Working baseline, not locked; no PDF.

---

## Renders (Chronological Order)

All Ship Station renders below are ordered chronologically (earliest first) and hosted in [`Craignut/Starship-Active-Cooling`](https://github.com/Craignut/Starship-Active-Cooling/tree/main/renders).

### 01 — Ship Station Rev 1.3 Overview Cutaway (Pass 4)
*24 Dec 2026, 3:13 PM AEDT*

Ship Station active-cooling layout and internal cryogenic packaging cutaway.

![01 — Ship Station Rev 1.3 Overview Cutaway (Pass 4)](https://raw.githubusercontent.com/Craignut/Starship-Active-Cooling/main/renders/01_ship_station_rev13_p4_2560x1440.png)

### 02 — Ship Station Tile 21 Collector and Shoulder Duct Cutaway (Pass 2)
*24 Dec 2026, 3:23 PM AEDT*

Windward liquid nitrogen manifold, collector routing, and shoulder duct geometry (working baseline).

![02 — Ship Station Tile 21 Collector and Shoulder Duct Cutaway (Pass 2)](https://raw.githubusercontent.com/Craignut/Starship-Active-Cooling/main/renders/02_ship_station_tile21_collector_cad_p2.png)

### 03 — Ship Station Tile 21 Warmed N2 Gas Exit Path
*24 Dec 2026, 4:39 PM AEDT*

Warmed nitrogen gas exit path and shoulder vent routing.

![03 — Ship Station Tile 21 Warmed N2 Gas Exit Path](https://raw.githubusercontent.com/Craignut/Starship-Active-Cooling/main/renders/03_ship_station_tile21_gas_exit_cad.png)

### 04 — Ship Station Tile 21 Welded Cold Inlet Chokes
*24 Dec 2026, 4:44 PM AEDT*

Welded cold inlet flow chokes at the start of each windward cooling zone.

![04 — Ship Station Tile 21 Welded Cold Inlet Chokes](https://raw.githubusercontent.com/Craignut/Starship-Active-Cooling/main/renders/04_ship_station_tile21_chokes_cad.png)
