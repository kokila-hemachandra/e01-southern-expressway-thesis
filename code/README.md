# code
Run in numeric order. Every notebook states purpose, hypothesis, case, inputs and outputs in its first cell.
Stata do-files (regressions) go in the same folders with the same numbering.

## Notebook status under the VIIRS-only design (decided 7 Dec 2026)

Every regression uses one sensor only: the main series is EOG VNL (VIIRS, 2013–2025);
Chiovelli (DMSP years 2000–2013) is used only for Part A. See
`docs/decisions/2026-12-07_design_change.md`.

### 01_build_ntl

| Notebook | Status | Role |
|---|---|---|
| `01a_ntl_chiovelli.ipynb` | Complete | Part A only (2000–2013, DMSP years); its post-2013 years feed the seam appendix |
| `01b_ntl_chen.ipynb` | **Dropped** (empty stub) | Chen joins converted DMSP to VIIRS at 2012/13 and ends in 2018, so it is not used in any regression. Kept only as a record; do not build |
| `01c_ntl_li_diagnostic.ipynb` | **Seam appendix only** (stub) | Li series behind the preliminary results; diagnostics only, no regressions |
| `01d_ntl_viirs_vnl.ipynb` | In progress | **Main series**: EOG VNL annual 2013–2025 (V2.1 to 2021, V2.2 from 2022) |
| `01e` (to create) | Planned | EOG VNL monthly from Apr 2012 (timing detail, 2014 cohort pre-period) |
| `01f` (to create) | Planned | NASA Black Marble VNP46A4/A3 (robustness, second VIIRS product) |

### Later folders

| Folder / notebook | Role in the new design |
|---|---|
| `02_build_panel/` | 02a population-weighted points and treatment (`treat_R10_pw`); 02b bands and cells; 02c control pools; 02d corroborating data; `02_ds_panel_ihs.ipynb` final merge |
| `case1_convergence/03_beta_convergence.ipynb` | RQ1 convergence, VIIRS 2013–2025 |
| `case1_convergence/04_chow_test.ipynb` | Part A: 2011 opening and break test, 2000–2013 |
| `case1_convergence/05_viirs_did.ipynb` | RQ2 distance gradient |
| `case1_convergence/06_event_study.ipynb` | RQ3 timing (Callaway–Sant'Anna) |
| `case1_convergence/07a`–`07c` | Seam diagnostics (complete; seam appendix) |
| `case2_resettlement/08_resettlement_did.ipynb` | Case 2 (on hold until the site data are confirmed) |
| `robustness/` | Robustness checks |
