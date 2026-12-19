# Paper 10 brief: matching for the control pools

Date: 2026-12-19 · Deck: https://claude.ai/artifact/X4rkMYtbSi8pKYRqV71ZEH

- **Paper A.** Sant'Anna, P. H. C. & Zhao, J. (2020). Doubly robust difference-in-differences estimators. *Journal of Econometrics* 219(1), 101–122. doi:10.1016/j.jeconom.2020.06.003
- **Paper B.** Iacus, S. M., King, G. & Porro, G. (2012). Causal inference without balance checking: coarsened exact matching. *Political Analysis* 20(1), 1–24. doi:10.1093/pan/mpr013 (page numbers below follow the 2011 advance-access PDF)

## Why now
Main sample has few never-treated divisions (decision 16 Dec 2026), so external control pools are added (Pool B, Pool C; notebook 02c). Pool C is dimmer and more rural than the treated divisions. Step 9 must fix matching variables before any effect is estimated.

## Paper A: doubly robust DiD
- Problem: simple parallel trends is doubtful when groups differ (§1, p. 101). Use conditional parallel trends: parallel among units with the same pre-treatment X (Assumption 2, p. 104).
- Assumptions: data, panel or stable cross-sections (Assumption 1, pp. 103–104); conditional PT (A2, p. 104); overlap (A3, p. 104).
- Older approaches: outcome regression (Eq. 2.2, p. 104) fails if the outcome model is wrong; IPW (Abadie 2005; Eqs. 2.3–2.4, p. 104) fails if the propensity score is wrong. Hard to rank (p. 104).
- Idea: combine both (Eqs. 2.6–2.7, p. 105). Theorem 1 (p. 105): equals the ATT if either model is correct.
- TWFE with covariates (Eq. 2.5, Remark 1, pp. 104–105) hides two assumptions: homogeneous effects in X and no X-specific trends. TWFE severely biased in all simulation designs (§4, Tables 1–2, pp. 112–115).
- Panel more efficient than cross-sections (§2.3, p. 106; Corollary 1, p. 107). DR for consistency, not automatically for inference (p. 102). Improved estimator with logistic PS + linear OR is DR for inference too (§3.1, pp. 108–109; Eq. 3.7).
- LaLonde benchmark (§5, pp. 114–116; Table 3, p. 117, linear spec, bias %): DR −98 / +14 / −16; OR −147 / −13 / −30; IPW −125 / +10 / −19; TWFE +98 / +117 / +41 (LaLonde / DW / Early RA samples). No estimator perfect; TWFE always biased upward; DR ≈ IPW bias with smaller SEs (p. 116).
- My assessment: fits panel data and C&S "dr"; risk with small samples (simulations n = 1,000), unstable propensity score, overlap; no protection if both models wrong.

## Paper B: coarsened exact matching (CEM)
- Problem: PSM/Mahalanobis (EPBR) fix sample size first, balance only hoped for; balance-check loop; many papers never report balance (§1, pp. 1–2).
- CEM steps (§3, p. 8): coarsen, form strata, keep strata with ≥1 treated and ≥1 control, weight controls (Eq. 6, p. 8), analyse original values.
- Bins from substantive knowledge (§3.1–3.2, pp. 8–9); example education and age classes (§6.3.1, p. 20).
- Properties: imbalance capped ex ante, MIB (§4.1, p. 9); automatic common support (§4.4, p. 11); approximate invariance to measurement error smaller than the bin (§4.5, pp. 11–12); bounds on model dependence and ATT error (§4.6–4.7, pp. 12–13).
- Balance measure L1, 0 = identical, 1 = no overlap; 0.6 = 40% overlap (§2.8, pp. 6–7, Eq. 5).
- Evidence (LaLonde/PSID, Table 3, p. 20): difference in means RAW / PSM / CEM: age −10.22 / −3.55 / −0.43; education −1.74 / −0.34 / −0.10; re74 −15,857.75 / −3,706.94 / −1,158.83; u74 0.35 / 0.21 / 0.00; married −0.70 / −0.31 / 0.00; black 0.55 / 0.10 / 0.00. Fig. 2, p. 21.
- Catch: dropping treated units changes the estimand to a local ATT (§2.6, p. 5; Eq. 1, pp. 5–6); show who was matched (parallel plot, §6.3.2, Fig. 3, p. 22).
- What can go wrong (§7, p. 23): bins too wide or too narrow; thin data; omitted covariate ("will not save you").

## Design implications (results-free)
| Choice | Support |
|---|---|
| C&S with "dr" and pre-treatment covariates | A: Theorem 1, p. 105 |
| Matched Pool C via CEM, balance by L1 | B: §3, p. 8; §2.8, pp. 6–7 |
| Keep divisions within brightness range of treated | A: Assumption 3, p. 104; B: §4.4, p. 11 |
| Coarsen pre-period light into terciles | B: §4.5, pp. 11–12 |
| Fix matching variables before estimation | Both; pre-specification rule |
| Report who was matched | B: §2.6, p. 5; Fig. 3, p. 22 |
| No TWFE with covariates as main spec | A: Remark 1, pp. 104–105 |

## Cautions for E01
1. Small numbers (~51 divisions + pools): 2–3 coarse variables, check overlap and L1, show unadjusted estimate.
2. 2011 cohort has no VIIRS pre-period: use census/geography or treat as already treated.
3. Estimand may become local ATT: name and map dropped divisions; main estimate stays on internal controls.

## Questions for Prof. Someya
1. CEM on 2–3 coarse variables for Pool C, or DR estimator alone?
2. Which pre-treatment covariates matter most (pre-period light, urban share 2012, distance to Colombo, coastal)?
3. Is a local ATT acceptable for a robustness check?
