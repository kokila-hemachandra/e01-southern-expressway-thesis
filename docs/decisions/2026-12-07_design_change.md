# Decision record: VIIRS-only research design

- **Date decided:** 7 December 2026 (seminar advice received 1 December 2026)
- **Decided by:** Kokila
- **Status:** Adopted. Made **before** any regression under the new design.
- **Data dictionary:** E01 Data Dictionary v1.7

## 1. Why the design changed

- Every long night-lights series joins DMSP to VIIRS. At the join, dim divisions lose much more light than bright ones.
  - Chiovelli: −63.1% total light at 2013/14; Spearman rho = 0.504 (p = 0.003) between baseline brightness and light kept.
  - MVNL: the same pattern at its own join (Apr 2012), in annual and monthly data.
  - Monthly placebo: 0 of 38 splits away from the join reach the same strength.
- Convergence compares dim and bright divisions, which is exactly what the seam distorts. Year fixed effects remove only the average drop.
- Seminar advice (1 Dec 2026): do not use DMSP and VIIRS together in regressions; use VIIRS for the main analysis; DMSP may be used separately.

## 2. Decisions

| # | Item | Decision |
|---|---|---|
| 1 | Main series and window | **EOG VNL** (VIIRS only), **2013–2025**; monthly from Apr 2012 |
| 2 | Part A | **Kept as a secondary analysis**: Chiovelli, DMSP years 2000–2013 only, for the 2011 opening and the 2011 break test |
| 3 | Treatment-year rule | **Main: opening year.** Robustness: first full year of access |
| 4 | Main sample | **33 DS divisions.** Robustness: 23-division panel |
| 5 | Exposure point | **Main: population-weighted point** (population from a fixed year before 2011). Robustness: geometric centroid |

## 3. Series roles

| Series | Role |
|---|---|
| EOG VNL (`ntl_viirs`) | Main, all main regressions (RQ1–RQ3) |
| Second VIIRS product (e.g. NASA Black Marble) | Robustness |
| Chiovelli (`ntl_chiov`) | Part A only (2000–2013) |
| Chen (`ntl_chen`) | Dropped from regressions (joined at 2012/13; ends 2018) |
| Li, MVNL, Chiovelli across the seam | Seam appendix only, no regressions |

**Rule:** every regression uses data from one sensor only.

## 4. Research questions

- **Case 1 (main):** RQ1 convergence, RQ2 distance gradient, RQ3 timing, all on VIIRS 2013–2025.
- **Case 2 (on hold):** RQ4 displacement (Cernea's IRR model). The main site outcome will be GHSL/GAIA built-up area, which has no sensor seam.
- The two cases stay separate.

## 5. Methods (summary)

- **RQ1:** beta convergence on 2013–2025, with a multi-year baseline (e.g. 2013–2014 average); sigma convergence (SD, IQR) as description.
- **RQ2:** distance bands (0–5, 5–10, 10–15, 15–20 km) × post-opening; DS divisions as main, 500 m cells as robustness.
- **RQ3:** Callaway–Sant'Anna ATT(g, t). Main cohorts are 2019 and 2020. The 2014 cohort is tested with monthly data. The 2011 cohort is covered in Part A.
- **Inference:** clustered by division with wild cluster bootstrap; Conley standard errors for cell-level checks.
- **Part A:** the 2011 cohort against the 2014/2019/2020 cohorts, which are all untreated until 2013; DiD or event study, plus the 2011 break test.
- **Long-run figure (2000–2025):** the two sensors side by side, never joined; descriptive only.

## 6. Robustness checks

End in 2023; drop 2022 (economic crisis); drop 2020–2021 (COVID); test the V2.1 to V2.2 change; second VIIRS product; 500 m cells; 5 km and 15 km rules; centroid point; first-full-year coding; 23-division sample; drop Hambantota-area divisions; exclude coastal edges; GHSL/GAIA built-up as an outcome.

## 7. What is not carried forward

The preliminary results (beta = −73.7; Chow p = 0.004; 3.4× faster after 2011) came from the joined Li series. They are not used under this design.

## 8. Open items

- Build notebooks 01b (EOG VNL annual) and 01c (EOG VNL monthly).
- Choose the population raster and year (WorldPop 2010 or GHS-POP 2000/2010). List divisions whose treatment status changes between the centroid and the population-weighted point.
- Confirm the Phase I opening date. If it was late 2011, the Part A cohort becomes 2012 under the first-full-year rule.
- RQ3 baseline split: the old window (2000–2002) uses DMSP years. Choose a VIIRS-era or other pre-treatment measure.
- Record the data version and download date for every EOG VNL year, especially 2025.
- Choose the second VIIRS product.
