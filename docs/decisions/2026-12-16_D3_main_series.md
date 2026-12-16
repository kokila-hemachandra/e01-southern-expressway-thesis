# D3 — Main VIIRS series (decided and confirmed 16 Dec 2026)

**Status:** decided by Kokila on 16 Dec 2026; **confirmed with Prof. Someya on 16 Dec 2026.**
**History:** a first working choice the same day was EOG monthly totalled per year (B). It was replaced after the measurement check below, before any treatment estimate.

## Problem
EOG annual VNL changes version between 2021 (V2.1) and 2022 (V2.2). On the main sample, 2021→22 is −13.9% with a brightness-dependent pattern (Spearman rho +0.613, outside every placebo). Products without a version change show −7.0% (EOG monthly V1, rho +0.168) and −3.0% (Black Marble annual, rho −0.280). Black Marble monthly confirms the timing of the real 2022 fall (turn in Mar 2022, trough Nov 2022 – Jan 2023, recovery Mar 2023). Notebooks 01d, 01e, 01f.

## Decision
- **Main series (C):** NASA Black Marble annual, VNP46A4 Collection 2, 2012–2024 (`data/processed/ntl_bm_ds_panel.csv`). 2025 excluded: separate production run (Mar 2026), +24.9% jump.
- **Robustness (A):** EOG annual VNL V2.1, 2013–2021 (`ntl_viirs_ds_panel.csv`). Pre-specified and always reported. Not used after 2021.
- **Timing only:** EOG monthly V1 (`ntl_viirs_monthly_ds_panel.csv`) and Black Marble monthly (`ntl_bm_monthly_ds_panel.csv`), for the 2022 path and opening timing. Never for effect sizes or brightness comparisons.
- **Rule:** the main series is not switched on the basis of results.

## Grounds
1. No version break inside the window.
2. **Measurement check (01f Step 10; main sample, 2013–2021, filtered EOG annual V2.1 as benchmark):**

| Series | Growth slope vs benchmark | Convergence-style slope (growth on 2013 brightness) |
|---|---|---|
| EOG annual V2.1 (benchmark) | 1.00 | −0.316 |
| Black Marble annual (C) | 1.12 | −0.324 |
| Black Marble monthly, annualised | 0.61 | −0.129 |
| EOG monthly, annualised (B) | 0.33 | −0.091 |

   Only the annual composites reproduce the benchmark. The monthly series compress growth in dim divisions: unmasked background and few-night noise (65% of cells dark in the benchmark in 2013 carry about 0.26 nW in EOG monthly). Thresholding, a fixed mask and background subtraction did not fix this cleanly. Because RQ1 (convergence) and RQ3 (lower vs higher baseline light) are about the growth of dim divisions, a compressing series is unsuitable as the main outcome.
3. Independent processing (NASA: moonlight, atmosphere, snow corrected); 2 pre-years for the 2014 cohort (2012–2013).

## Costs accepted
- Window ends 2024 (the 2020 cohort keeps 5 post-opening years, 2020–2024).
- Different product family from EOG: needs its own justification (Román et al., 2018; Black Marble user guide).

## When this would change
Only for reasons stated now: Prof. Someya prefers another option, or NASA reprocesses Black Marble 2025 consistently (then 2025 is added).
