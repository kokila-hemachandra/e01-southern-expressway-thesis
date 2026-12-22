# Addendum to D2: the 9 never-treated main-sample divisions (decided 16 Dec 2026)

**Status:** decided by Kokila, 16 Dec 2026. Addendum to the sample rule (D2, 9 Dec) and the treatment rule (7 Dec). Defence log entry D03.

## Problem
Under the access rule (first exit within 10 km of the population-weighted point), 9 of the 51 main-sample divisions are never treated (10.0–11.4 km from an exit). They are the **only** never-treated divisions in the main sample. Callaway–Sant'Anna's not-yet-treated comparison group includes never-treated units, so these 9 act as controls in the main estimate, and after 2020 they are the only comparison. Concern (Kokila): divisions affected by the project through land acquisition, compensation, resettlement, construction and land values cannot simply be treated as untouched controls.

**Correction:** on 14 Dec it was stated that with not-yet-treated controls the 9 would not enter the main estimate as controls. That was wrong; they do.

## Facts (road layer, COD-AB polygons)
| Division | District | E01 inside | Nearest exit, distance |
|---|---|---|---|
| Walallawita | Kalutara | 6.8 km | Welipenna, 11.34 km |
| Ambalantota | Hambantota | 3.0 km | Barawakumbuka, 10.17 km |
| Kalutara | Kalutara | 1.3 km | Dodangoda, 10.82 km |
| Rathgama | Galle | none (3.9 km away) | Baddegama, 10.19 km |
| Hakmana | Matara | none (3.7 km) | Beliatta, 10.03 km |
| Balapitiya | Galle | none (4.5 km) | Kurundugahahetekma, 10.33 km |
| Madurawala | Kalutara | none (5.1 km) | Gelanigama, 11.41 km |
| Hikkaduwa | Galle | none (5.6 km) | Baddegama, 10.18 km |
| Madampagama | Galle | none (7.9 km) | Kurundugahahetekma, 10.95 km |

No land was acquired and no resettlement site was placed for E01 in the six non-crossed divisions (Kokila, 16 Dec, from Ministry of Lands / RAP knowledge).

## Decision
1. **Main treatment unchanged:** access, first exit within 10 km (opening year).
2. **Exposure classes among the 9:**
   - **Alignment-only (3): Walallawita, Kalutara, Ambalantota.** E01 crosses them (land acquisition, compensation, resettlement, construction, land values). Kept in the sample but **never used as controls** in the main estimate. Robustness: treated from the opening year of the section crossing them (2011, 2011, 2019).
   - **Near-miss (6): Rathgama, Hakmana, Balapitiya, Madurawala, Hikkaduwa, Madampagama.** Not crossed, no acquisition or resettlement for E01: never-treated controls.
3. **Hakmana is a cut-off case:** 10.03 km, 30 m over the line, within measurement error (exit point from an OSM ramp cluster, sources differ by about 0.47 km; 100 m population grid; straight-line distance). Not moved by itself; flagged in the thesis.
4. **Pre-specified robustness:**
   - 15 km access rule (`treat_R15_pw`);
   - drop all 9;
   - distance to the nearest exit as a continuous treatment;
   - **cut-off band exclusion:** drop divisions within ±0.5 km of 10 km from both groups — Moratuwa (9.90), Hakmana (10.03), Ambalantota (10.17), Hikkaduwa (10.18), Rathgama (10.19), Balapitiya (10.33).
5. **External never-treated controls (02c) become essential:** Pool B (other expressway corridors) and Pool C (matched divisions beyond a donut), so the main estimate does not rest on the near-corridor near-misses alone.
6. **Descriptive extra:** compare the 3 alignment-only divisions with the 6 near-misses — does a road passing through without access change anything ("tunnel effect")? Descriptive only (3 units).

## Variables to add (in the panel merge, 02)
- `exposure_class`: access_treated / alignment_only / near_miss / outside.
- `road_crosses`: 1 if E01 or E06 crosses the division.
- `cutoff_band`: 1 if the exit distance is within ±0.5 km of 10 km.
- `treat_align`: opening year of the section crossing the division (alignment exposure).

---

## Amendment — 22 Dec 2026 (decided by Kokila): alignment-only divisions excluded from the main DiD
- **Main design:** Walallawita, Kalutara and Ambalantota (crossed by E01, no exit within 10 km of the population-weighted point) are **excluded** from the main DiD estimation sample. They are neither treated (no access) nor valid controls (affected by land acquisition, compensation, resettlement, construction and land values).
- **Why not code them as treated:** treatment is access to an exit (Ghani, Goswami & Kerr 2016; Doerr & Gaebler 2022). Adding non-access units would mix access with exposure without access (possible "tunnel effect") and would put a non-access unit into the 2019 cohort, which has only 3 divisions (Ambalantota).
- **Robustness:** coded as treated from their section opening year (Walallawita 2011, Kalutara 2011, Ambalantota 2019) via `treat_align`.
- **Other uses:** included in RQ1 descriptive convergence (51-division corridor); optional descriptive comparison with the 6 near-miss controls ("road without an exit").
- **Presentation:** in main-text tables and maps they appear under "Excluded: crossed by E01 without an exit". The role name in data stays `alignment_only`.
