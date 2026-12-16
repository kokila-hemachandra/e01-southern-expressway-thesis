# D3 — Main VIIRS series from 2022 on (working decision, 16 Dec 2026)

**Status:** decided by Kokila as the working choice on 16 Dec 2026; to confirm with Prof. Someya (meeting by 18 Dec).

## Problem
EOG annual VNL changes version between 2021 (V2.1) and 2022 (V2.2). The 2021→22 change on the main sample is −13.9% with a brightness-dependent pattern (Spearman rho +0.613, outside every placebo). Products without a version change show −7.0% (EOG monthly V1, rho +0.168) and −3.0% (Black Marble annual, rho −0.280); Black Marble monthly confirms the timing of the real 2022 fall (turn in Mar 2022, trough Nov 2022 – Jan 2023). See notebooks 01d, 01e, 01f.

## Decision
- **Main series (B):** EOG monthly V1 (VCMCFG) totalled per year, 2013–2025 — mean of unflagged months per division-year, from `data/processed/ntl_viirs_monthly_ds_panel.csv`.
- **Robustness 1 (C):** NASA Black Marble annual (VNP46A4), 2012–2024 (`ntl_bm_ds_panel.csv`). Pre-specified; reported whatever it shows.
- **Robustness 2 (A):** EOG annual VNL V2.1, 2013–2021 (`ntl_viirs_ds_panel.csv`); not used after 2021.
- **Rule:** brightness-split results (RQ3) are also reported on C and on a background-thresholded version of B. The main series is not switched on the basis of results.

## Grounds (design only, before any estimation)
1. No version break inside the window.
2. Full window: the 2019 and 2020 cohorts get 5–6 years after opening (A gives 2).
3. One product for the annual and the monthly analyses (2014 cohort, timing); Black Marble monthly loses 24% of main-sample division-months to cloud.
4. Data quality checked (main sample, 2013–2021): B tracks the filtered annual product's year-to-year changes (r = 0.671; Black Marble 0.431) and agrees with the independent Black Marble on 8-year growth across divisions (r = 0.902). B levels are about 47% higher (unmasked background), absorbed by division fixed effects.

## Known limitation
Monthly V1 is screened for cloud, moonlight and stray light, but not for ephemeral lights or background. No gas flaring in the corridor; boats fall outside land-only polygons; fires are diluted by annual averaging. Unmasked background may understate growth in dim divisions — covered by the thresholded-B and C checks.

## When the roles would swap
If Prof. Someya prefers data cleanliness over window length, or if NASA reprocesses Black Marble 2025 before estimation, C becomes main and B robustness.
