# Decision record: sample rule (deviation D2)

- **Date decided:** 9 December 2026
- **Decided by:** Kokila
- **Status:** Adopted, before any estimation. To be reported to Prof. Someya.
- **Data dictionary:** v1.13. Research log: section 4, D2.

## Decision

| Item | Rule |
|---|---|
| **Main sample** | Every COD-AB DS division whose **population-weighted point lies within 10 km of E01** |
| Robustness | Same rule at **5 km** and **20 km** |
| Nodal units | **No exclusion** in the main sample. Excluding the Colombo urban core is a robustness check |
| Comparison samples | The old list of 33 divisions and the 23-division panel |
| Treatment and timing | Unchanged: `treat_R10_pw` (interchange within 10 km of the population-weighted point), opening year |

The exact list is fixed in notebook 02a, once the population-weighted points (GHS-POP R2023A, 2010) exist.

## Why

1. **The old 33 cannot be reproduced by any rule.** On COD-AB boundaries (notebook 00b, Step 7), E01 crosses 30 of the 33. Dikwella (0.44 km), Matara Four Gravets (0.62 km) and Weligama (1.79 km) are not crossed. No distance or area-share cut-off separates the 33 from the other divisions.
2. **A crossing rule misses units that benefit.** Waduramba lies 0.63 km from E01 and wholly within 10 km. It was outside the 33 only because GADM 4.1 merged it into Baddegama. The official DS list (updated 8 Oct 2025) and COD-AB both show it as a separate division.
3. **E01 is access-controlled.** Access comes through interchanges, not through the line crossing a division. The treatment rule already uses interchange access; the sample rule now uses the same 10 km radius and the same exposure point.
4. **Literature practice.** Highway studies define the study area by distance from the network, not by crossing (e.g. Ghani, Goswami and Kerr 2016: districts 0–10 km vs 10–50 km from the Golden Quadrilateral, nodal cities treated separately).

## Alternatives rejected

- Keep the fixed 33: not reproducible, depends on GADM's out-of-date boundaries.
- Crossing rule: misses Waduramba; ignores access through interchanges.
- 2 km polygon-distance rule: arbitrary cut-off chosen after seeing the data.

## Effects

- More divisions, so more clusters for inference.
- Untreated divisions inside the corridor (within 10 km of E01 but more than 10 km from any interchange) can serve as controls.
- Case 2 is unaffected (its units come from RAP and fieldwork data).
- 01d is re-run on the new sample after 00b and 02a; the downloaded rasters are reused.
