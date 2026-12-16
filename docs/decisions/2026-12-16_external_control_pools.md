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
