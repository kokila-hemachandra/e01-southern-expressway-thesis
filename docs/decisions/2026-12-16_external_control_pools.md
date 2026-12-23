# External control pools for Case 1 (decided 16 Dec 2026)

**Status:** decided by Kokila, 16 Dec 2026. Built in notebook 02c. Follows the D2 addendum (`2026-12-16_never_treated_divisions.md`): inside the main sample only the 6 near-miss divisions are never treated, so external never-treated controls are needed.

## Rules for every external division
- Unit: COD-AB DS division. Outcome: Black Marble annual 2012–2024 (main, D3); EOG annual V2.1 2013–2021 (robustness).
- **No expressway access in the window:** population-weighted point more than 10 km from every exit opened by Dec 2024 (E01, E02, E03, E04 Section 2, E06 link).
- **Spillover donut:** exclude divisions within 25 km of E01/E06 (the edge of the 93-division frame). Sensitivity: 15 km and 35 km.
- **Excluded areas:** Colombo district (nodal city and network hub; under the 25 km donut all 13 Colombo district divisions are already excluded, but the rule keeps the 15 km sensitivity consistent); Northern and Eastern provinces (post-2009 reconstruction boom, different trend).

## Pool B — corridors chosen for an expressway but not open in the window
Logic as in Ghani, Goswami & Kerr (2016): places chosen for a highway share the hidden selection factors.
- Central Expressway Kadawatha–Mirigama (suspended mid-2022, resumed Sep 2025, opening expected 2028).
- Central Expressway Pothuhera–Rambukkana (construction from Dec 2020, opening expected 2027).
- Ruwanpura Kahathuduwa–Ingiriya (construction recommenced 1 Dec 2026); divisions overlapping the E01 sample are dropped.
- Ruwanpura Ingiriya–Pelmadulla (planned, then dropped after feasibility studies): planned-but-not-built.
- Central Expressway Mirigama–Kurunegala (opened 15 Jan 2022): late cohort (2022) or pre-2022 years only.
Membership: population-weighted point within 10 km of the planned alignment, outside the donut, no open exit within 10 km before 2025. Construction start dates recorded; construction years tested (land acquisition and building can affect them before opening).

## Pool C — matched never-treated divisions
All other divisions passing the rules, outside Pool B. Matching on 2012–2013 Black Marble level and growth, Census 2012 (population, density, urban share, housing electricity), distance to Colombo and to the district capital, coastal location, elevation/ruggedness. Coarsened exact matching or propensity-score matching, or covariates in the doubly robust Callaway–Sant'Anna estimator. Balance tables and pre-trend plots reported. The national Black Marble extraction also serves the NTL validation plan.

## Role in estimation (fixed before estimating)
- Main: Callaway–Sant'Anna, internal comparison (not-yet-treated E01 divisions + 6 near-misses).
- Robustness 1: + Pool B. Robustness 2: + matched Pool C.

---

## Addendum — 18–19 Dec 2026: built pools and measurement-based design (decided by Kokila, 19 Dec)
**Status:** decided by Kokila, 19 Dec 2026. The 2021 end of the external window is to be confirmed with Prof. Someya. Evidence: notebook `02c_control_pools.ipynb`, Steps 3–8d.

### Pools as built (donut 25 km; access radius 10 km from the population-weighted point)
- Network: OSM (Geofabrik), cleaned. 38 exits after merging carriageway duplicates (E01 22, E02 5, E03 6, E04 5). B658 (mis-tagged B road) dropped; Colombo urban links have no exits.
- **Ruwanpura I (Kahathuduwa–Ingiriya) dropped from Pool B:** 0% of its length lies outside the 25 km donut.
- **CEP-4 (Kurunegala–Dambulla) classed "planned only":** OSM tags it under construction, but Cabinet approved Phase 4 only in March 2026. OSM has 15.9 of 58.6 km, so it is extended to Dambulla with an approximate line (Galewela, Dambulla division points). Ruwanpura II is also approximate.
- National population-weighted points (GHS-POP 2010) for all 339 divisions reproduce 02a exactly (0.0 m) for the 93 frame divisions.
- Counts (donut 25 km): main sample 51; Pool B 14 (construction started 3: Attanagalla, Minuwangoda, Rambukkana; planned only 11: Ibbagamuwa, Rideegama, Galewela, Pallepola, Dambulla, and 6 Ratnapura divisions on Ruwanpura II); E04 2022 cohort 9; Pool C candidates 152; excluded: North/East 77, donut 23, Colombo 8, other expressway exit 4, no population 1 (Islands North).

### Measurement finding (Steps 8–8d)
- Black Marble annual has a detection floor: pixels are 0 or at least about 0.5 nW. The share of lit pixels varies by year (dip in 2013; jump in 2022–23 in every group).
- Dim divisions are hit hardest. 2021→22 total light: Pool C +32%, main sample −3%. The 2022/2021 ratio falls with brightness, and at the same brightness the main sample still rises less than Pool C (regional gap in 2022).
- The main series is unaffected: national pixels are identical to 01f; division totals agree within 0.01% (a few small divisions differ by 1–2 boundary pixels).

### Design for external comparisons
1. **Window 2012–2021** for every external-pool estimate. 2022–2024 only in the internal (main) analysis.
2. **Common support:** drop Pool C divisions dimmer than the dimmest main-sample division (mean light 2012–2014).
3. **Matching variables:** mean light 2012–2014 (log; not 2013 alone, a dip year), Census 2012 population and density, distance to Colombo, coastal location, elevation/ruggedness.
4. **Estimation:** main external check = doubly robust Callaway–Sant'Anna with these covariates (Sant'Anna & Zhao 2020); second check = explicit propensity-score matched list (1–3 neighbours, caliper 0.2 SD of the logit).
5. **Checks:** SMD < 0.1 (good) / < 0.25 (acceptable), variance ratios 0.5–2, overlap plot, love plot, all before looking at outcomes. Pre-trend test is informative only for the 2019 and 2020 cohorts (2015–2018 not used in matching). Placebo treatment year for Pool C.
6. **Reporting:** compare ATTs for main 2012–2024, main 2012–2021, + Pool B, + matched Pool C (DR), + matched Pool C (PSM).
7. Light thresholds (> 1 nW) only as robustness for the main series, not for external pools.

### Open
- Road lighting: lit expressway interchanges add light without economic change (E04 cohort +79% above 2 nW in 2022). Robustness: mask a small radius around exits.

---

## Addendum 2 — 19 Dec 2026: Pool C replaced by a coastal lowland pool (decided by Kokila, 19 Dec)
**Evidence:** notebook 02c Steps 9–10 (`02c_balance_before`, `02c_pscore_overlap`).
- **Balance before matching** (42 treated vs Pool C within common support, 118): light and density SMD 0.6–1.2; geography very different: distance to coast −2.47, elevation −1.20, slope −0.79. Treated divisions are coastal lowland (7.8 km from the coast, 32 m); Pool C is inland (58 km, 390 m). Pool B is also inland (coast −3.12, elevation −1.85).
- **Overlap:** logistic propensity score (standardised covariates, L2, C = 1). Shared range 0.27–0.82 holds only 10 of 118 Pool C divisions (Puttalam 9, Matara 1) and 16 of 42 treated. The 26 treated outside are the urban/coastal corridor divisions (Colombo, Kalutara, Galle, Matara; mostly 2011 and 2014 cohorts).
- **Decision:**
  1. Full Pool C is **not** used as a matched control group (extrapolation). It is reported descriptively (balance and overlap charts) as a transparent negative result.
  2. External robustness uses a **coastal lowland pool**: Pool C divisions with mean elevation < 150 m and distance to coast < 30 km (21 candidates, 14 in Puttalam), after an **E03 distance check** (southern Puttalam lies 15–25 km from the E03 end at Katunayake) and with **Kalpitiya flagged** (Norochcholai/Lakvijaya coal power plant, a large lit site).
  3. External estimates are restricted to **treated divisions within the overlap** (trimming as in Crump et al. 2009); the thesis reports which treated divisions are covered.
  4. Pool B (14) stays, with the same overlap check.
  5. Census 2012 is not added: HDX holds only a 2022 projection; GHS-POP 2010 covers population and density.
- **Thesis framing:** almost no coastal lowland outside the corridor is free of expressway access, so external controls are limited to the Puttalam coastal belt and apply to the treated divisions with comparable controls. The internal comparison remains the main estimate, and is also the only one with real overlap.

---

## Addendum 3 — 22 Dec 2026: lowland pool rule and spillover-reach test (decided by Kokila, 22 Dec)
**Evidence:** notebook 02c Step 11 (`02c_lowland_pool.csv`, `02c_pscore_all.csv`, `02c_balance_pools.csv`, `02c_lowland_pool_map`, `02c_balance_pools`).
- **Rule:** a lowland control's population-weighted point must lie **at least 25 km from every E02/E03 exit** (same distance as the E01 donut: one spillover rule for every expressway; fixed without looking at outcomes). The 20 km rule gives the same result.
- **Main lowland pool = 17 divisions:** Puttalam 11 (Nattandiya, Mahawewa, Madampe, Chilaw, Arachchikattuwa, Pallama, Mahakumbukkadawala, Mundel, Anamaduwa, Puttalam, Vanathavilluwa); Kurunegala 4 (Pannala, Udubaddawa, Kuliyapitiya West, Bingiriya); Katharagama (Monaragala); Welikanda (Polonnaruwa). Kalpitiya excluded (Norochcholai power plant).
- **Robustness:** (a) 15 km rule: adds Divulapitiya (18.0 km), Dankotuwa (18.6), Wennappuwa (19.1) = 20 divisions; (b) west-coast belt only: drops Katharagama and Welikanda = 15 divisions.
- **Diagnostics:** overlap (Step 10 model): lowland pool 6 of 17 in the shared range, 12 with p > 0.1 (Pool C: 10 of 118, 22). SMD treated − lowland: light −0.12, distance to Colombo −0.02, coastal −0.21, elevation 0.03; remaining gaps density 1.41, slope 1.98, brightness 0.61, population 0.57, distance to coast −0.67 (handled by the doubly robust estimator). Pool B: 2 of 14 in overlap; selection-based check, not a look-alike group.
- **Justification:** highway effects concentrate within about 10 km of access points (Ghani, Goswami & Kerr 2016; Doerr & Gaebler 2022); spillover distance is chosen from evidence on where effects fade plus sensitivity (Clarke 2017; Butts 2023). Own evidence: the 02b distance-band DiD shows a significant 10–15 km effect (−0.186, p = .010), relative to the 15–20 km reference band, so spillovers reach at least 15 km and the 15–20 km band is untested; 25 km clears it with a margin. Bias asymmetry: partly treated controls bias the ATT toward zero, while the larger distance costs only 3 divisions.
- **Spillover-reach test (Phase 2, pre-specified):** extend the distance bands to 40 km (0–5 … 30–35 km, reference 35–40 km) on the national Black Marble rasters, removing land within 25 km of E02/E03/E04 exits and the Northern/Eastern provinces. Decision rule fixed now: if no band beyond 20 km is significant, the 25 km rule stands; if the 20–25 km band is significant, the 35 km sensitivity becomes the main rule. The rule is not changed in any other way after seeing results.

### Amendment to addendum 3 — 22 Dec 2026 (decided by Kokila): main lowland pool = west-coast belt (15)
- **Main lowland pool = the contiguous west-coast lowland belt**: divisions of the 25 km lowland pool that lie in North Western Province (Puttalam 11, Kurunegala 4) = **15 divisions**.
- **Reason (pre-treatment characteristics, not outcomes):** the belt shares the treated corridor's west-coast setting (south-west monsoon, coconut/fisheries economy, Colombo market orientation). Two divisions that pass the general rule lie in the interior dry zone on the other side of the island and are exposed to regional shocks unrelated to roads: **Welikanda** (Polonnaruwa, on the Eastern Province border; post-2009 reconstruction dynamics, the reason the North/East are excluded) and **Katharagama** (Monaragala; inside the Hambantota/Mattala investment zone, already treated as a separate shock, and a pilgrimage town with seasonal lighting). Both are also near the detection floor (0.05 and 0.01 nW per pixel). Their outcomes were not examined before this decision.
- **Counter-argument recorded:** Katharagama resembles the treated Hambantota divisions (2020 cohort); it is kept in a robustness version because it shares the Hambantota shock, which makes it a contaminated rather than a clean control.
- **Robustness:** (1) all 17 (adds Katharagama, Welikanda); (2) 15 km rule on the west-coast belt (adds Divulapitiya, Dankotuwa, Wennappuwa = 18).
- **Clarification (22 Dec):** the west-coast belt is defined as lowland-pool candidates in the **Western and North Western provinces** (the west coast). Under the 25 km rule all 15 lie in North Western Province; under the 15 km robustness rule Divulapitiya (Gampaha, Western), Dankotuwa and Wennappuwa join, giving 18.

### Naming used from 22 Dec 2026 (all tables, maps and the thesis)
- **Pool A — internal controls:** not-yet-treated E01 divisions (treated divisions before their own opening year) + the 6 near-miss never-treated divisions. The 3 alignment-only divisions are never controls.
- **Pool B — chosen corridors:** construction started (3), planned only (11); the E04 2022 cohort (9) is reported as Pool B (E04), used for pre-2022 years only.
- **Pool C — coastal lowland pool:** main = west-coast belt (15); robustness C-17 (adds Katharagama, Welikanda) and C-15 km (adds Divulapitiya, Dankotuwa, Wennappuwa). The other Pool C candidates are reported as "Pool C candidates, not used (no overlap)".

### Presentation rule (22 Dec 2026, Kokila)
- Main-text maps and tables show only the final design: Treated, Pool A (near-miss), Pool B (construction, planned), Pool B (E04), Pool C (main), and one "not in the study" class for everything else. Robustness-only groups (C-17, C-15 km), Kalpitiya, Pool C candidates not used, and the detailed exclusion reasons go to an appendix map and table.

### Supervisor view — 23 Dec 2026
- Kokila discussed the control-group design with Prof. Someya: the control groups can be used as she decides, as long as each choice is justified. The design above (2012–2021 window for external comparisons, Pool C = coastal lowland pool, 25 km rule, alignment-only divisions excluded from the main DiD) therefore stands; its justifications are in this file and in defence log D09, D13 and D14.
