# archive/exploratory - READ ONLY

Work done **before** the analysis plan was fixed (Jun - Nov 2026). Kept unchanged as a
transparent record, supporting the disclosure that exploratory analysis informed the design.
**Not the final analysis.** Do not edit or rerun these files. The rebuilt, documented
notebooks live in `code/`, starting from `00_setup`.

| Item | Period | Content |
|---|---|---|
| `notebooks/E01_Map_Data.ipynb` | 12 Oct - 10 Nov 2026 | OSM roads and interchanges, treatment waves, distance bands, DS treatment timing (23 vs 33), Chiovelli and EOG VNL zonal sums, seam check |
| `notebooks/E001_Data.ipynb` | Jun - Aug 2026 | Early data work and preliminary regressions |
| `outputs/figures/` | Oct - Nov 2026 | Corridor, wave, distance-band, treatment-year and sample-option maps; seam figure |
| `outputs/tables/` | Oct - Nov 2026 | Treatment rules, band areas and shares, `ntl_chiov_ds_panel`, `ntl_eog_ds_panel`, seam check and placebo |
| `outputs/shapefiles/` | Oct 2026 | E01/E02/E06 lines, interchanges and clusters, distance bands, DS panel polygons |
| `data/` | Oct 2026 | Inputs used: `e01_osm.gpkg`, GADM 4.1 (`gadm41_LKA_0/2.json`), interchange list |

Not archived (size): Geofabrik Sri Lanka OSM extract (`sri-lanka-latest-free.shp.zip`, 365 MB) and
its unpacked road layers; Chiovelli `.tif` rasters. See `data/README.md`.

Early results are provisional: they used older NTL series before the 20 Oct 2026 series decision.

Note: one expired Google sign-in verification code in `E01_Map_Data.ipynb` (cell 59 output) was replaced with `[REDACTED]` on 2026-11-30. Nothing else was changed.
