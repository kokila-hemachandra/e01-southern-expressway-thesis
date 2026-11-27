# E01 Southern Expressway Thesis

MA thesis, Graduate School of International Development (GSID), Nagoya University.
**Title:** Infrastructure, Spatial Convergence, and Community Displacement: Evidence from Sri Lanka's Southern Expressway (E01)
**Supervisor:** Prof. Someya Masakazu

## Two cases (never merged)
- **Case 1 (H1-H3):** Did E01 change spatial inequality along its corridor? Night-time lights (NTL), 2000-2023, DS divisions.
- **Case 2 (H4):** Did communities displaced during construction share in the corridor's gains? Framework: Cernea (1997) IRR model.

## Hypotheses
| ID | Topic | Status |
|---|---|---|
| H1 | Beta convergence (competing predictions: convergence vs divergence) | see research log |
| H2 | Heterogeneous effects by distance band | see research log |
| H3 | Timing of the effect (lag estimated, not assumed) | see research log |
| H4 | Resettlement disadvantage | pending RAP / Survey Dept data |

## NTL series roles
Main: Chiovelli et al. (`ntl_chiov`). Robustness: Chen et al. (2021) (`ntl_chen`). Diagnostic only: Li (`ntl_li`). VIIRS-only check and H2: EOG VNL (`ntl_viirs`). Main transform: IHS of sum of lights.

## Folder map
| Folder | Content |
|---|---|
| `docs/` | data dictionary pointer, research log pointer, decisions, proposals, supervisor meetings |
| `data/` | data notes; `raw/` and `interim/` are git-ignored; small `processed/` panels only |
| `code/` | numbered Colab notebooks and Stata do-files, run in order |
| `output/` | tables, figures, logs |
| `literature/` | Zotero export, reading notes, literature matrix |
| `thesis/` | chapters and drafts |
| `presentations/` | weekly progress slides |

## How to run
1. Open notebooks in Google Colab in numeric order (`00`, `01a`, ...).
2. Each notebook states its inputs and outputs in its first cell.
3. Raw data lives on Google Drive (see `data/README.md`), not in this repo.

## Data access
Survey Department, RDA and RAP data are restricted and are **not** stored here.

## Living documents
- Data dictionary and research log: see `docs/`.
