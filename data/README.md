# Data notes

Policy (2026-11-30): everything small enough is committed. Large raw files and restricted
official data stay off GitHub and are recorded here, so the analysis stays reproducible.
Local master copy (since 7 Dec 2026): large files in `data/raw/large/`, restricted files in `data/restricted/` inside this repo folder (both git-ignored), and Google Drive `E01_maps`. The old `D:\GSID\Research\03_Data\` folder is retired.

## Folder rules

| Folder | On GitHub? | What goes here |
|---|---|---|
| `data/raw/` | Yes | Small original files (CSV, XLSX) |
| `data/raw/large/` | No (git-ignored) | Rasters and zips; total ~2.7 GB, GitHub refuses files >100 MB |
| `data/restricted/` | No (git-ignored) | RAP records, Survey Department and RDA household/site data |
| `data/interim/` | No (git-ignored) | Temporary files from cleaning steps |
| `data/processed/` | Yes | Analysis-ready panels (CSV), e.g. DS-division zonal sums |

## File register

| File (local path; large files under `data/raw/large/`) | Size | Source | On GitHub? | Used in |
|---|---|---|---|---|
| `Chiovelli NTL/bloomtopcode_fix.zip` + extracted `DMSP1992-2025_bltcfix.tif` | 834 MB zip; 28-48 MB per tif | Chiovelli et al., *Economic Journal* 2026, ueaf134; Zenodo doi.org/10.5281/zenodo.20557570 (CC BY 4.0); downloaded 2026-11-09 | No (size) | 01a (main series) |
| `Chen_NTL/2000-2002_Version2.zip` | 89-145 MB each | Chen et al. (2021) | No (size) | 01b (robustness) |
| `census/cph2012_final_report.pdf` | 108 MB | DCS Sri Lanka, Census of Population and Housing 2012, Final Report (statistics.gov.lk); downloaded 2026-12-23 | No (size) | 02d (official 2012 DS totals for raking) |
| `data/raw/census/2012/cph2012_gn_population_hdx.xlsx` | 5.5 MB | 2012 Census by GN division (DCS codes), with 2013-22 projections (not used); HDX "Sri Lanka - Population and Housing Census of 2012" (OCHA ROAP; sources DCS, DMC), file `lka_pop_censusproj2022_wfpocha.xlsx`; downloaded 2026-12-23. GN sums are 0.1-0.7% below official 2012 district totals, so raked to official totals in 02d | Yes | 02d |
| `data/raw/census/2012/cph2012_district_totals_abstract2024.pdf` | 0.9 MB | DCS Statistical Abstract 2024, Table 2.6 (2012 Census by district) | Yes | 02d (check) |
| `data/raw/census/2024/cph2024_gn_population.xlsx` | 1.5 MB | DCS, CPH 2024, GN-level population by sex and age group (sheet labelled provisional; sums to the final total 21,781,800); downloaded 2026-12-23 | Yes | 02d |
| `data/raw/census/2024/cph2024_ds_report.pdf` | 7.8 MB | DCS, CPH 2024, Basic Population Information by Districts and DS Divisions (2012 district totals in Table 1) | Yes | 02d (check) |
| EOG VNL annual (VIIRS) | - | Google Earth Engine `ANNUAL_V21` (2013-2021), `ANNUAL_V22` (2022-2023); pulled in code | Zonal sums only | 01d |
| Li NTL series | - | (add source) | (add) | 01c (diagnostic only) |
| `SL GADM/lka_admin_boundaries.{shp,gdb,geojson}.zip` | 58-133 MB | HDX (Humanitarian Data Exchange), Sri Lanka admin boundaries | No (size) | 02, maps |
| `SL GADM/lka_admin_boundaries.xlsx` | 3.5 MB | same as above (attribute table) | Yes | 02 |
| `e01_interchanges.csv` | 3 KB | Own compilation (OSM ramps + RDA) | Yes | Treatment timing |
| `E01_interchanges_phases.xlsx` | 276 KB | Own compilation: RDA records, Extraordinary Gazettes, news | Yes | Treatment timing |
| `lka_pd_2020_1km_ASCII_XYZ.zip` | 0.9 MB | (confirm: WorldPop population density 2020, 1 km) | Yes (small) | Exposure point (population-weighted) |
| `2019 HIES - charts.xlsx`, `2019 HIES - district income gap.xlsx` | <0.3 MB | DCS, HIES 2019 | Yes | Context (Case 1) |
| `2019 HIES.pdf` | 57 MB | DCS, HIES 2019 report | No (public report) | Context |
| `E01_Data_Plan_Summary.xlsx` | 28 KB | Own data plan | Yes (in `docs/`) | Planning |
| Sri Lanka OSM extract `sri-lanka-latest-free.shp.zip` | 365 MB | Geofabrik | No (size); Drive `E01_maps/data` | GIS maps |
| GADM 4.1 `gadm41_LKA_0/2.json` | 0.1-0.7 MB | GADM 4.1 (used by the exploratory notebooks) | Yes, in `archive/exploratory/data/` | Old maps, DS divisions |
| Chiovelli zonal sums, 33 DS divisions | - | Built in 01a (on Google Drive) | Yes, once copied to `data/processed/` | 02, 07 |
| Survey Department request letters | - | Own correspondence | No (restricted), `data/restricted/survey_department/` | H4 |
| Resettlement site list, RAP PDFs | - | ADB / RDA | No (restricted), `data/restricted/resettlement/` | H4 |
| RDA data (fieldwork) | - | Road Development Authority | No (restricted) | H4 |
| Survey Department spatial data | - | Survey Department of Sri Lanka (pending) | No (restricted) | H4 |
| RAP documents / baseline | - | ADB / RDA | No (restricted) | H4 |

Cite the *Economic Journal* version of Chiovelli et al., not the working paper.
