# NC School Growth Map (Project 1 of 5)

Portfolio project for a career move into GIS analyst/developer work (target: ICF "GIS Analyst/Developer", req R2603500, which is Esri-heavy). The point is to learn Esri tools using data I already know, and end up with a portfolio piece.

**Client question:** Where are North Carolina public schools beating or missing their expected growth (EVAAS)?

**Scope:** Durham County only: Durham Public Schools plus Durham County charter schools. EVAAS scores for 2024–2026 are in `data/raw/durham_scores.csv` (DPS) and `data/raw/durham_charter_scores.csv` (charters, from `notebooks/00b_scrape_evaas_charters.ipynb`). Durham charters were identified by the NC charter code in their EVAAS name starting with `32` (Durham's county number), e.g. `Voyager Academy (32L)`. Filter the Report Card and NCES tables to Durham, not statewide.

## How to work with me
- I'm learning GIS. When you do something new (projections, joins, the ArcGIS API for Python), explain briefly why, not just how.
- I'm comfortable with Python, pandas, Jupyter and Mapbox. I'm new to Esri and ArcGIS Pro.
- Show your work in notebooks I can rerun. Don't hide logic in one-off shell commands.
- Ask before deleting files or changing anything in `data/raw/`.

## Environment
- macOS (M2 MacBook Air). Python lives in the conda env `gis` (Miniforge): geopandas, pandas, rasterio, matplotlib, jupyterlab, requests, arcgis, arcgis-mapping.
- Jupyter kernel: "Python (gis)".
- ArcGIS Pro runs in a Parallels Windows 11 ARM VM; the Mac side does Python/ArcGIS Online.
- ArcGIS Online account: UC Davis CPE Coursera org (GIS Professional Advanced; can publish hosted layers and share publicly).
- Sign in with `GIS("https://www.arcgis.com", "<username>")` and enter the password interactively. **Never write credentials into code, notebooks, or commits.**

## Repo layout
```
data/raw/      # original downloads, git-ignored, never edited
data/clean/    # outputs of notebooks (CSV / GeoPackage)
notebooks/     # numbered: 01_explore.ipynb, 02_crosswalk.ipynb, ...
environment.yml
README.md      # sources, method, findings, links
```
This repo is one of five sibling repos inside `~/projects/gis-portfolio/` (the parent folder is not a repo). All five portfolio projects are scoped to Durham County.

## Data sources
- **EVAAS growth scores:** my own scrape of the NC EVAAS site (Nov 2026), in `data/raw/durham_scores.csv`. The scraper is copied into `notebooks/00_scrape_evaas.ipynb` (the original is in `~/projects/school-grades`); don't rerun it. Its `EVAAS ID` is the SAS site's internal ID, not the NC state code, so EVAAS joins on school name.
- **NC School Report Card data (2024-25):** zip and data dictionary from NC DPI, School Report Card Resources for Researchers: https://www.dpi.nc.gov/data-reports/school-report-cards/school-report-card-resources-researchers
- **School point locations:** NCES EDGE Public School Locations 2024-25 (CSV/shapefile, or REST service https://nces.ed.gov/opengis/rest/services/K12_School_Locations/EDGE_GEOCODE_PUBLICSCH_2425/MapServer/0). Filter to NC.
- **District boundaries (Week 2):** NC OneMap or NCES school district boundaries.

## Week 1 task: build the ID crosswalk
NC uses 6-character school codes (3-character district code plus 3-digit school number). NCES uses 12-digit `NCESSCH` IDs.
1. Load all three tables and list each one's ID columns and formats (watch for leading zeros and text vs. number types).
2. If the EDGE locations file has no NC state school code, use the NCES CCD school directory file (it has both `NCESSCH` and `ST_SCHID`) as the bridge.
3. Produce `data/clean/schools_joined.csv`: one row per school with the NC code, NCESSCH, name, district, lat/lon, EVAAS growth status and selected Report Card fields.
4. Report the match rate, and list unmatched schools by type. Charter schools and new or closed schools are the usual cases.

## Later weeks (in ArcGIS Pro / ArcGIS Online)
- Week 2: load into ArcGIS Pro, project to NAD83 / NC State Plane (EPSG:2264, US feet), symbolize growth status (exceeded / met / not met), build a print layout of Durham County, with a small NC locator inset showing where Durham is.
- Week 3: publish a hosted feature layer, web map with pop-ups, Experience Builder page with a school-type filter (level: elementary / middle / high; traditional vs. charter), and a one-page write-up (client question, data, method, three findings, recommendation, limits).

## Standing reminders
- The UC Davis ArcGIS license lasts about a year, and anything published there belongs to their org, so links will break when it ends. Keep all data and scripts in this repo, save screenshots/recordings of the web map and Experience Builder page, and plan to republish under my own account before the license ends.
- After installing anything new, add it to `environment.yml` by hand: conda packages under `dependencies`, pip packages (e.g. `arcgis`, `arcgis-mapping`) under the `pip:` section. `conda env export --from-history` is useful for checking what's installed, but it leaves out pip packages and adds a machine-specific `prefix:` line, so don't paste its output in directly. Keep the file portable so anyone can run `conda env create -f environment.yml`.
