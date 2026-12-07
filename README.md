# E01 Southern Expressway Thesis

MA thesis, Graduate School of International Development (GSID), Nagoya University.
**Title:** Infrastructure, Spatial Convergence, and Community Displacement: Evidence from Sri Lanka's Southern Expressway (E01)
**Supervisor:** Prof. Someya Masakazu
**Repository:** https://github.com/kokila-hemachandra/e01-southern-expressway-thesis

> **Current design: VIIRS-only (adopted 7 Dec 2026).** It replaces the 20 Oct 2026 design.
> Full record: [`docs/decisions/2026-12-07_design_change.md`](docs/decisions/2026-12-07_design_change.md) · Data Dictionary v1.7

## Two cases (never merged)
- **Case 1 (main):** Did E01 change spatial inequality along its corridor? Night-time lights (NTL), DS divisions.
- **Case 2 (on hold):** Did communities displaced during construction share in the corridor's gains? Framework: Cernea (1997) IRR model. Main site outcome: GHSL/GAIA built-up area (no sensor seam). Waiting for resettlement site data.

## Why the design changed
Every long NTL series joins DMSP to VIIRS. At the join, dim divisions lose much more light than bright ones
(Chiovelli: −63.1% at 2013/14, Spearman rho = 0.504, p = 0.003; MVNL shows the same pattern at its own join).
Convergence compares dim and bright divisions, so the seam would distort it. Seminar advice (1 Dec 2026):
do not use DMSP and VIIRS together in regressions.

**Rule: every regression uses data from one sensor only.**

## Key design choices
| Item | Main | Robustness |
|---|---|---|
| NTL series and window | EOG VNL (VIIRS), **2013–2025**; monthly from Apr 2012 | Second VIIRS product (e.g. NASA Black Marble) |
| Sample | **33 DS divisions** | 23-division panel |
| Treatment year | Opening year | First full year of access |
| Exposure point | Population-weighted point (pre-2011 population) | Geometric centroid |
| Part A (secondary) | Chiovelli, DMSP years **2000–2013** only: 2011 opening and 2011 break test | - |

## Research questions
| ID | Question | Method (summary) | Status |
|---|---|---|---|
| RQ1 (H1) | Convergence: did initially dim divisions catch up? | Beta convergence 2013–2025, multi-year baseline; sigma convergence as description | Not yet run under new design |
| RQ2 (H2) | Distance gradient | Distance bands (0–5, 5–10, 10–15, 15–20 km) × post-opening; 500 m cells as robustness | Not yet run |
| RQ3 (H3) | Timing of effects | Callaway–Sant'Anna ATT(g,t); main cohorts 2019 and 2020; 2014 cohort via monthly data | Not yet run |
| RQ4 (H4) | Displacement (Case 2) | Built-up area at resettlement sites | On hold (data) |

Inference: clustered by division with wild cluster bootstrap; Conley SEs for cell-level checks.
The preliminary results (beta = −73.7; Chow p = 0.004) came from the joined Li series and are **not** carried forward.

## NTL series roles
| Series | Variable | Role |
|---|---|---|
| EOG VNL | `ntl_viirs` | **Main** (RQ1–RQ3) |
| Second VIIRS product | - | Robustness |
| Chiovelli et al. | `ntl_chiov` | Part A only (2000–2013) |
| Chen et al. (2021) | `ntl_chen` | Dropped from regressions |
| Li, MVNL, Chiovelli across the seam | - | Seam appendix only |

Main transform: IHS of sum of lights.

## Folder map
| Folder | Content |
|---|---|
| `docs/` | decisions, data dictionary and research log pointers, proposals, planning, supervisor meetings |
| `data/` | `raw/` (small files), `processed/` (panels); large and restricted files are git-ignored, see `data/README.md` |
| `code/` | numbered Colab notebooks, rebuilt step by step |
| `output/` | tables, figures, logs (named by notebook number) |
| `archive/exploratory/` | **read-only** pre-specification work (Jun–Nov 2026), kept for transparency |
| `literature/` | reading notes, literature matrix (PDFs stay local) |
| `presentations/` | weekly "What's New" decks, literature and research discussions |
| `thesis/` | chapters and drafts |

## Notebooks
| Notebook | Purpose | Status |
|---|---|---|
| `00_setup` | Drive, paths, input checks | In progress |
| `01b` | EOG VNL annual, DS panel | Planned |
| `01c` | EOG VNL monthly, DS panel | Planned |
| `07a` | Seam check, Chiovelli annual | Done |
| `07b` | MVNL annual and monthly panels | Done |
| `07c` | Seam comparison and supervisor figure | Done |

Other files in `code/` are empty templates from the first layout and will be renamed as notebooks are built.

## How to run
1. Open notebooks in Google Colab, starting with `00_setup`.
2. Each notebook states its purpose, inputs and outputs in its first cell.
3. Raw data lives on Google Drive (`E01_maps`), not in this repo. See `data/README.md`.

## Open items
Build `01b`/`01c`; choose the population raster and year; confirm the Phase I opening date; choose a VIIRS-era baseline for RQ3;
record the EOG VNL version and download date for each year; choose the second VIIRS product.

## Data access
Survey Department, RDA and RAP data are restricted and are **not** stored here.

## Living documents
- Data Dictionary: https://claude.ai/artifact/4QLY9pNDeauMdGWvFjonqA
- Research Log: https://claude.ai/artifact/7Cu3xYfN6ZsjZbVrADoKFf
