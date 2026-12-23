# Decision: night-time light per capita and the population denominator

- **Date:** 23 December 2026
- **Decided by:** Kokila (discussion with Claude in the My Research project)
- **Status:** main choices **provisional**. They are confirmed after the Layer 1 measurement tests in notebook 02d, and before any treatment-effect estimate.
- **Related:** D3 (`2026-12-16_D3_main_series.md`), external controls (`2026-12-16_external_control_pools.md`), defence log D11(c) and D17.

## 1. Question

Should the outcome be total light, light per capita or light per km²? If per capita, which population source should be the denominator: Census 2012/2024, GHS-POP R2023A, or WorldPop (2000–2020 and Global2 2015–2030)?

## 2. Key facts

1. **With division fixed effects, a time-invariant denominator does not change the DiD.**
   - ln(L/P₂₀₁₀) = ln L − ln P₂₀₁₀, and the second term is absorbed by the fixed effect. The same holds for area.
   - So per capita with a fixed baseline and light per km² give the same DiD coefficient as total light (up to the IHS approximation).
2. **A same-year denominator changes the estimand.**
   - In logs: per-capita effect = total-light effect − population effect.
   - Roads move population (Jedwab & Storeygard), so per-capita light mixes two effects.
3. **The denominators are built differently.**
   - Census: official DS and GN counts for 2012 (20 March) and 2024 (19 December), published by the Department of Census and Statistics (DCS).
   - GHS-POP R2023A: GPWv4.11 census data, spread to grid cells using GHSL built-up area, in five-year epochs; values after 2012 are projections. E01 can change built-up area.
   - WorldPop: a random-forest dasymetric model. Its covariates include night-time light intensity (Global2 release statement), and WorldPop's own work finds annual lights at night to be the most important covariate. So a WorldPop denominator is partly built from the outcome.
4. **Per-capita values are tiny in our panel** (median about 0.002 for the internal sample in 2012). IHS is nearly linear at that size, so units matter (Chen & Roth 2024). Per-capita outcomes therefore use ln, or light per 1,000 people, with the units stated.
5. **The baseline ranking changes with per capita.** Internal sample, 2012:
   - Spearman correlation between total and per-capita light: 0.90;
   - Spearman correlation between total light and population: 0.88;
   - 8 of 48 divisions change tercile.

## 3. Accepted practice in the literature

| Use | Practice | Papers |
|---|---|---|
| Road and transport impact (panel, DiD) | Total or log light as the outcome; population as a separate outcome | Storeygard (2016, ReStud); Jedwab & Storeygard; Alder (Golden Quadrilateral); ADB iRoad, Sri Lanka (Chen, Lu & Nanayakkara 2021: GND luminosity, no population normalisation) |
| Convergence and regional inequality | Per-capita light or light-predicted GDP per capita | Lessmann & Seidel (2017, EER); India GQ convergence study (LSU WP 18-08, initial lights per capita); Pinkovskiy (borders) |
| Cross-section levels | ln light density with a population-density control | Michalopoulos & Papaioannou (2013, Econometrica) |
| Denominator | Census count, fixed baseline year | Asher, Lunt, Matsuura & Novosad (2021, WBER): 2013 light / 2011 Census population |
| Light and population | Light proxies population as well as income; time-series elasticities are much smaller than cross-section ones | Asher et al. (2021) |

No impact study found uses a modelled denominator that is built partly from light. The Layer 1 circularity test fills that gap.

## 4. Design: two layers

### Layer 1: measurement tests (notebook 02d, before any treatment estimate)

For each source (Census, GHS-POP, WorldPop 2000–2020, WorldPop Global2):

| Test | Content |
|---|---|
| T1 Levels | Correlation and mean absolute % error against Census 2012 and 2024, by DS division |
| T2 Growth | Population growth from 2012 to 2024 against Census growth (nearest epochs or interpolation where needed) |
| T3 Circularity | Regress the source's population growth on Black Marble light growth, and compare with the Census slope |
| T4 Timing | Year-to-year changes: smoothness, steps, and co-movement with light |
| T5 Units | Sensitivity of each per-capita version to the IHS/log choice and to the scaling |

**Rejection rule (fixed in advance).** A source is rejected as the main denominator if either:
- its T3 slope lies outside the 95% confidence interval of the Census slope; or
- its T2 growth agreement with the Census is poor: rank correlation below 0.5, or mean absolute error in growth above the Census interquartile range of growth.

A rejected source is still reported, as robustness.

### Layer 2: estimation with every option (Phases 3–4; appendix table)

| # | Outcome | Used in |
|---|---|---|
| O1 | IHS of total light (`ihs_bm`) | **Main for RQ2/RQ3 DiD and event study** |
| O2 | Light per km² | Check (should equal O1 in the DiD) |
| O3 | Per capita, fixed GHS-POP 2010 | Check (should equal O1 in the DiD) |
| O4 | Per capita, fixed Census 2012 | **Main for RQ1 and the RQ3 baseline split** |
| O5 | Per capita, same-year Census (interpolated 2012–2024) | Robustness |
| O6 | Per capita, same-year GHS-POP | Robustness |
| O7 | Per capita, same-year WorldPop (both releases) | Robustness (expected to fail T3) |
| P | Long-difference DiD on ln(population), Census 2012 to 2024 | Decomposition: total = per capita + population (D11c) |

For RQ1, total-light convergence is the robustness version.

## 5. Provisional main choices

1. **DiD and event study (RQ2, RQ3):** IHS of total light (O1), plus the population decomposition (P).
2. **RQ1 beta convergence:** per-capita light, with Census 2012 as the denominator and growth from 2012 to 2024 (O4); total light as robustness.
3. **RQ3 baseline split (gate G5):** per-capita light in 2012 (O4); the total-light split as robustness.
4. **Denominator:** Census 2012 and 2024 main; GHS-POP robustness; WorldPop reported, and rejected if it fails the rule.

**Rule (as in D3):** the main choices are confirmed or changed only on Layer 1 measurement results, never on treatment-effect results. Every Layer 2 estimate is reported.

## 6. Practical risks

- DS boundary changes between 2012, 2024 and COD-AB. Use the GN tables to rebuild DS units, and map them to `ds_pcode`.
- Census reference dates: 20 March 2012 (four months after the 27 Nov 2011 Phase I opening) and 19 December 2024.
- Notebook plan: **02d_population_denominators.ipynb** (Census, GHS-POP, WorldPop, tests T1–T5, population variables) and **02e_builtup_rainfall.ipynb** (GHSL/GAIA built-up area, CHIRPS rainfall).

## References

- Alder, S. Chinese roads in India: the effect of transport infrastructure on economic development (working paper).
- Angrist, J. & Pischke, J.-S. (2009). *Mostly Harmless Econometrics*.
- Asher, S., Lunt, T., Matsuura, R. & Novosad, P. (2021). Development research at high geographic resolution. *World Bank Economic Review* 35(4), 845–871.
- Chen, J. & Roth, J. (2024). Logs with zeros? Some problems and solutions. *Quarterly Journal of Economics*.
- Chen, Lu & Nanayakkara (2021). ADB iRoad night-lights evaluation, Sri Lanka (working paper; to read).
- Jedwab, R. & Storeygard, A. The average and heterogeneous effects of transportation investments: evidence from sub-Saharan Africa 1960–2010.
- Lessmann, C. & Seidel, A. (2017). Regional inequality, convergence, and its determinants – a view from outer space. *European Economic Review* 92, 110–132.
- Michalopoulos, S. & Papaioannou, E. (2013). Pre-colonial ethnic institutions and contemporary African development. *Econometrica* 81(1), 113–152.
- Pinkovskiy, M. Economic discontinuities at borders: evidence from satellite data on lights at night.
- Storeygard, A. (2016). Farther on down the road. *Review of Economic Studies* 83(3), 1263–1295.
- WorldPop Global2 release statement R2024B/R2025A; GHSL Data Package 2023 (GHS-POP R2023A).
- DCS Sri Lanka, Census of Population and Housing 2012 and 2024.
