# NC School Growth Map (Project 1 of 5)

Portfolio project for a career move into GIS analyst/developer work (target: ICF "GIS Analyst/Developer", req R2603500, which is Esri-heavy). The point is to learn Esri tools using data I already know, and end up with a portfolio piece.

**Client question:** A family buying a home in Durham County wants to know which Durham public schools are "good", so they can choose a neighborhood where their kids would be assigned to good schools.

The client is my own family; the portfolio write-up describes them generically. Analysis has to respect:
- **"Good" isn't one number.** EVAAS growth measures how much a school adds over a year. Proficiency and the School Performance Grade mostly track family income. Show both, plus stability across years.
- **Address only decides the assigned (base) school.** Charters and DPS magnets are by lottery, so they're an option from anywhere, not a reason to pick a neighborhood. Keep them on the map, but separate.
- **A home locks in a whole feeder chain** (elementary → middle → high). The useful unit is the attendance zone, not the single school.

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

- **EVAAS growth scores:** my own scrape of the NC EVAAS site (Nov 2026), in `data/raw/durham_scores.csv`. The scraper is copied into `notebooks/00_scrape_evaas.ipynb` (the original is in `~/projects/school-grades`); don't rerun it. Its `EVAAS ID` is the SAS site's internal ID, not the NC state code. `02_crosswalk` links it to the state code by matching growth index values to the Report Card's `rcd_acc_eg.xlsx` (identical numbers in 2024 and 2025), with name/manual fallbacks for new schools.
- **NCES CCD school directory 2024-25:** `data/raw/ccd_sch_029_2425/` (downloaded by `02_crosswalk`). Bridge from state code to `NCESSCH`: `ST_SCHID` = `NC-<district>-<school#>`, e.g. `NC-320-304` → `320304`.
- **NC School Report Card data (2024-25):** in `data/raw/src_datasets_2425_*`. Years are labeled by spring (2025 = 2024-25). Key files: `rcd_location` (names, codes), `rcd_acc_eg` (EVAAS growth since 2018, by subject and student group), `rcd_acc_spg2` (School Performance Grade, achievement). Zip and data dictionary from NC DPI, School Report Card Resources for Researchers: https://www.dpi.nc.gov/data-reports/school-report-cards/school-report-card-resources-researchers
- **School point locations:** NCES EDGE Public School Locations 2024-25 (CSV/shapefile, or REST service https://nces.ed.gov/opengis/rest/services/K12_School_Locations/EDGE_GEOCODE_PUBLICSCH_2425/MapServer/0). Filter to NC.
- **Attendance zones (Week 2):** City of Durham GIS, `PublicServices/Education` MapServer: https://webgis2.durhamnc.gov/server/rest/services/PublicServices/Education/MapServer
  - "School Districts (YYYY-YYYY)" layers = DPS base assignment zones, one polygon per school, with `stateid` (= `nc_code`), `type` (Elementary / Middle / High School Base Assignment Zone; plus countywide "Attendance Zone" polygons for early colleges, DSA etc.), `region`, `calendar`, `choice`. Layer 21 = 2026-27, 18 = 2025-26, 15 = 2024-25; "Current" (1) and "Next" (3) also exist.
  - Checked 2026-12-02: each level tiles the county (~298 sq mi) with no overlaps; 31 elementary, 8 middle, 5 high base zones. 2025-26 changed middle and high zones (Growing Together); 2026-27 is identical to 2025-26. One empty record (all nulls) to drop.
  - "School Regions (YYYY-YYYY)" = the 5 Growing Together regions, listing each region's choice/magnet programs (lottery options depend on region). "Educational Facilities" points include `spectype` = Magnet.
  - Durham County boundary: Census TIGERweb `State_County/MapServer/1`, GEOID 37063, saved to `data/raw/durham_county_tiger.gpkg` by `03_zones`. Zones match it except thin border slivers (~0.1 sq mi total, ~30 ft wide) from separately digitized lines; accepted, note under limits.

## Week 1 task: build the ID crosswalk

NC uses 6-character school codes (3-character district code plus 3-digit school number). NCES uses 12-digit `NCESSCH` IDs.

1. Load all three tables and list each one's ID columns and formats (watch for leading zeros and text vs. number types).
2. If the EDGE locations file has no NC state school code, use the NCES CCD school directory file (it has both `NCESSCH` and `ST_SCHID`) as the bridge.
3. Produce `data/clean/schools_joined.csv`: one row per school with the NC code, NCESSCH, name, district, lat/lon, EVAAS growth status and selected Report Card fields.
4. Report the match rate, and list unmatched schools by type. Charter schools and new or closed schools are the usual cases.

## Later weeks (in ArcGIS Pro / ArcGIS Online)

The client's child is about 1 year old (kindergarten around fall 2031), so this is practice: zones and scores will change before it matters. Elementary zones matter first, but build the full feeder chain. Home price and commute are deferred; add them later as optional layers.

**Week 2: zones and feeder chains (ArcGIS Pro)**
1. Find current DPS attendance zone polygons for elementary, middle and high (DPS / Durham open data; DPS changed student assignment recently, so confirm the zones' effective year). NCES SABS 2015-16 is too old.
2. Load schools (`schools_joined.csv`) and zones; project everything to NAD83 / NC State Plane (EPSG:2264, US feet).
3. Join school scores to their zones (zone → assigned school by code or name; check that each zone's school point falls inside it or explain why not).
4. Overlay (Intersect / Union) the three levels, so each resulting polygon is one feeder chain (elementary + middle + high), with all three schools' measures.
5. Define "good" transparently: growth status and index (with 3-year consistency), proficiency / School Performance Grade, and a few context fields (e.g. chronic absenteeism, teacher turnover). Show the parts side by side; any combined score is a documented, adjustable choice, not a verdict. Context fields are built in `04_context` (`school_context.csv`, also added to `durham_zones.gpkg`; run `03_zones` before `04_context`). Teacher turnover/experience data stop at 2018, so they're excluded.
6. Charters and magnets: separate point layer, labeled "lottery, not by address".
7. Print layout: Durham County map of feeder chains, a school-points inset or panel, legend that explains growth vs. proficiency, and a small NC locator inset.

**Week 3: "What schools come with this address?" (ArcGIS Online)**
1. Publish hosted feature layers (zones/feeder chains, assigned schools, charters/magnets).
2. Web map with pop-ups: clicking a zone shows its elementary, middle and high schools with growth, proficiency and trend; clicking a school shows its 3-year history.
3. Experience Builder app: address search → assigned schools and their measures; filters by school level and by growth status; a list of lottery options nearby.
4. One-page write-up: client question, data, method, three findings, recommendation (neighborhoods with solid feeder chains, not a single "best school"), limits (zones and scores change; growth vs. proficiency; data can't capture everything; verify any address with DPS before buying).

**Later (optional):** home price layer (sales or parcel values) and drive time to work, to find overlap between good feeder chains, budget and commute.

## Standing reminders

- The UC Davis ArcGIS license lasts about a year, and anything published there belongs to their org, so links will break when it ends. Keep all data and scripts in this repo, save screenshots/recordings of the web map and Experience Builder page, and plan to republish under my own account before the license ends.
- After installing anything new, add it to `environment.yml` by hand: conda packages under `dependencies`, pip packages (e.g. `arcgis`, `arcgis-mapping`) under the `pip:` section. `conda env export --from-history` is useful for checking what's installed, but it leaves out pip packages and adds a machine-specific `prefix:` line, so don't paste its output in directly. Keep the file portable so anyone can run `conda env create -f environment.yml`.
