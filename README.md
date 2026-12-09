# El Niño 2026/2027 Potential Impact on Children in ASEAN: An ongoing analysis until this El Niño phases out...

**Author:** Atiq Kainan Ahmed · Email: atiqka@yahoo.com
**Run version:** rev14b_gee

**Output Map-1:** This is the headline map of the potential child impact score. Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map1_Impact_Headline_May-Nov2026_rev14b_gee.png

**Output Map-2:** Map 2 is a three-panel figure showing the overall score (Panel A), a comparison with past El Niño years (1997/98, 2015/16, 2023/24) in Panel B, and the season of highest hazard in Panel C. Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map2_Overall_PastEvents_PeakSeason_May-Nov2026_rev14b_gee.png


## Overview

This repository is developed by Atiq Kainan Ahmed using an R programming workflow that maps the potential impact of the 2026–27 El Niño on children (under 18) in 11 Southeast Asian countries: Brunei, Cambodia, Indonesia, Laos, Malaysia, Myanmar, the Philippines, Singapore, Thailand, Timor-Leste and Vietnam. The analysis is updated monthly as the El Niño event develops and hazard data become available, until El Niño phases out.

From version rev14b_gee, all climate data (ERA5-Land) are taken from Google Earth Engine and the R script runs on locally saved files only. Earlier versions downloaded the data from the Copernicus Climate Data Store (CDS), where queues of many hours made monthly updates slow.


## Workflow

1. **Earth Engine export** (`GEE_export_era5land_rev14b_gee.js`): exports ERA5-Land data for the study area (monthly temperature and precipitation, and monthly summaries of daily heat) from Google Earth Engine to Google Drive. The files are downloaded into `data/gee`.
2. **R analysis** (`Script_R_elnino2026_childImpact_May-Nov2026_rev14b_gee.R`): reads the local files, prepares the monthly heat files, calculates hazard, exposure and vulnerability, runs the multi-criteria evaluation and writes the maps, tables and a GeoTIFF.

ERA5-Land files from the CDS that are already saved locally are used only to check the Earth Engine data and, if needed, to fill a month that Earth Engine has not released yet. New CDS downloads are switched off by default.


## Methodology

This analysis maps the potential impact of the 2026–27 El Niño on children in 11 Southeast Asian countries using a multi-criteria evaluation on a 0.1° grid (about 11 km). The evaluation period is May–November 2026 (from the month the current El Niño started to the latest month of data availability; it will be extended as new months become available), compared with a 1991–2020 baseline for the same months. Hazard combines a drought indicator (precipitation z-score) and a heat indicator (daily maximum temperature and the share of hot-humid days), both from ERA5-Land and measured as the departure of each ASMC monsoon season from the baseline. Exposure is the density of the under-18 population (WorldPop), and the child vulnerability score is taken from the UNICEF Children's Climate Risk Index (CCRR) 2026. The three layers are scaled 0–1 and combined as a weighted sum with equal weights (hazard, exposure and vulnerability one third each). The result is rescaled to a 1–5 score and grouped into five classes from Lowest to Critical.

**Climate data:** ERA5-Land reanalysis from Google Earth Engine, on the 0.1° ERA5-Land grid:

   - *Monthly* (`ECMWF/ERA5_LAND/MONTHLY_AGGR`): mean 2 m temperature and total precipitation, converted to mm/day.

   - *Daily* (`ECMWF/ERA5_LAND/DAILY_AGGR`): daily maximum 2 m temperature and daily mean 2 m dewpoint. For each month, the mean daily maximum temperature, the number of hot-humid days and the number of days with data are calculated in Earth Engine. Months that are not yet complete are not used.

**Hazard**: how far the evaluation months are from normal, season by season.

   - *Drought* (monthly data): precipitation z-score against the baseline (a simple SPI proxy), limited to ±3. Scaled 0–1 (z-score 0 to −2). A season with very low baseline rainfall (below 2 mm/day) is given no drought signal.

   - *Heat* (daily data): the increase of the mean **daily maximum temperature** (0 to +2.0 °C) and of the share of **hot-humid days**, days with a heat index of 41 °C or more (0 to +25 percentage points), averaged 50/50. The heat index uses the daily maximum temperature and the relative humidity from the daily mean dewpoint. If fewer than 25 baseline years of daily data are available, the monthly mean 2 m temperature (0 to +1.5 °C) is used instead, and the log says which one was used.

   - Drought and heat are averaged 50/50.

**Exposure**: Exposure was calculated as the density of the under-18 population (from WorldPop data, children per km²), log-transformed and scaled to 0–1 between the 2nd and 98th percentiles of populated cells. This was done because child density is highly skewed between rural and urban areas, and a few extremely dense urban cells would otherwise compress the differences elsewhere.

**Vulnerability**: Vulnerability was represented by the UNICEF Children's Climate Risk Index (CCRR) 2026 child vulnerability score. This is the latest and consistent measure for all study countries. However, because the data is available only at the national level, it shifts every cell within a country by the same amount. To limit this, it was scaled to 0–1 using the fixed 0–10 index range, so small differences between countries are not exaggerated, and the pattern within each country comes from hazard and exposure, which vary cell by cell.

**Score:** The total score is calculated using a multi-criteria evaluation with equal weights, where "Score" = 1 + 4 × (Hazard + Exposure + Vulnerability) / 3, and classed as 1–1.8 Lowest, 1.8–2.6 Low, 2.6–3.4 Moderate, 3.4–4.2 High, above 4.2 Critical.

**Baseline:** 1991–2020 (following the WMO standard normal), using the same months as the evaluation period in every baseline year.

**Seasons:** Seasons are structured and calculated by combining months as per the standards of the ASEAN Specialised Meteorological Centre (ASMC). The following are the four seasons and their months:

 - *Inter-monsoon I (Apr–May)*
 - *Southwest monsoon (Jun–Sep)*
 - *Inter-monsoon II (Oct–Nov)*
 - *Northeast monsoon (Dec–Mar, crossing the year boundary)*

Only the months evaluated so far are used, and seasons are weighted by their number of months.

**Checks:** Each run also reports three checks in the log and in CSV tables:

 - *Warming trend*: the heat hazard is recalculated against the 1991–2025 warming trend instead of the baseline mean, to show how much of the signal is long-term warming.
 - *Past El Niño events*: the same score for the average of 1997, 2015 and 2023, compared with 2026 (Map 2, Panel B).
 - *Earth Engine vs CDS*: Earth Engine data are compared with any locally saved CDS files for the same months. For May 2001–2010, the mean daily maximum temperature differed by less than 0.03 °C on average.


**Parameter settings and meanings:**

| Setting | Meaning |
|---|---|
| `eval_period` | First and last month evaluated (7 months: May–November 2026) |
| `gee_dir` | Folder with the Earth Engine files (`data/gee`) |
| `use_cds_files` | Use locally saved CDS files for months not yet in Earth Engine (`TRUE`/`FALSE`) |
| `allow_cds` | Download missing newest months from the CDS (`FALSE` by default) |
| `run_gee_check` | Compare Earth Engine with locally saved CDS files |
| `heat_source` | `auto` (daily if available), `daily`, `monthly` |
| `heat_index_limit`, `tmax_ref`, `hotdays_ref` | Hot-humid day limit (41 °C) and the bounds of the two heat indicators |
| `weight_set`, `weight_sets` | Weight set used: `equal` (hazard, exposure and vulnerability one third each); other sets: `current` (0.60/0.20/0.20), `hazard_heavy` (0.70/0.15/0.15), `vuln_heavy` (0.45/0.20/0.35) |
| `mce_method` | `wlc` (weighted sum) |
| `hazard_agg` | `mean` of drought and heat (default) or `max` (the worse of the two) |
| `vuln_ref` | Bounds for the CCRR score (default 0–10) |
| `class_breaks` | Score class limits |


**Outputs:** The following two figures are produced.

- **Output Map-1:** This is the headline map of the potential child impact score. Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map1_Impact_Headline_May-Nov2026_rev14b_gee.png

- **Output Map-2:** Map 2 is a three-panel figure showing the overall score (Panel A), a comparison with past El Niño years (1997/98, 2015/16, 2023/24) in Panel B, and the season of highest hazard in Panel C. Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map2_Overall_PastEvents_PeakSeason_May-Nov2026_rev14b_gee.png

| File | Content |
|---|---|
| `Map1_Impact_Headline_<period>_rev14b_gee.png` | Headline map of the score (pale yellow = lowest, orange = moderate, dark red = critical) |
| `Map2_Overall_PastEvents_PeakSeason_<period>_rev14b_gee.png` | Panel A: the headline map again. Panel B: this year's score minus the average of past El Niño years (1997, 2015, 2023); red = worse than past events, blue = milder. Panel C: the season with the highest hazard in each cell. Each panel has a short explanation under it |
| `ElNino_Child_Impact_SEA_<period>_rev14b_gee.tif` | GeoTIFF with the score, class, hazard, drought, heat, exposure and vulnerability layers |
| `country_summary_<period>_rev14b_gee.csv` | Children under 18, mean score and children in High/Critical areas per country |
| `validation_checks_<period>_rev14b_gee.csv`, `check_GEE_vs_CDS_*.csv` | Results of the checks |
| `run_log_<period>_rev14b_gee.txt` | Data sources, settings and a summary of each step |


**How to run:**

1. Run `GEE_export_era5land_rev14b_gee.js` in the Earth Engine Code Editor, check the latest available dates in the Console and start the export tasks.
2. Download the files from Google Drive into `data/gee`.
3. Put the WorldPop file and the UNICEF CCRR sheet in the project folder, `data/` or `inputs/`.
4. Set `project_dir` and `eval_period` in section 0 of the R script and run it.

For each new month, export the current period again, replace that file in `data/gee`, extend `eval_period` and run the R script again.


**R Packages used:**

- *`terra`*
- *`sf`*
- *`ggplot2`*
- *`readxl`*
- *`rnaturalearth`*
- *`rnaturalearthdata`*
- *`ecmwfr`* (only if CDS downloads are switched on)


**Data Sources:**

- *Copernicus ERA5-Land monthly aggregates (2 m temperature, total precipitation), via Google Earth Engine (`ECMWF/ERA5_LAND/MONTHLY_AGGR`)*
- *Copernicus ERA5-Land daily aggregates (daily maximum 2 m temperature and daily mean 2 m dewpoint temperature, used for heat), via Google Earth Engine (`ECMWF/ERA5_LAND/DAILY_AGGR`)*
- *Copernicus ERA5-Land from the Climate Data Store (CDS), used only for checks and as a fallback*
- *WorldPop under-18 population (2026, 1 km)*
- *UNICEF Children's Climate Risk Index (CCRR) 2026 (child vulnerability score, national level)*
- *Natural Earth boundaries*



## Challenges and limitations

- Earth Engine releases new ERA5-Land months with a short delay. A month is used only when all its days are available; until then, a locally saved CDS file can fill the gap.
- Heat bounds (+2.0 °C, +25 points) are starting values; check the heat medians in the log and adjust.
- Equal weights give hazard less influence (one third) than in earlier versions (60%), so the map reflects where children are concentrated and nationally vulnerable as much as where conditions are most unusual. The other weight sets can be run to test how sensitive the classes are to this choice.
- Precipitation z-scores are a drought proxy based on monthly rainfall, not a full SPI, and do not include soil moisture or evaporation. A season with very low baseline rainfall (below 2 mm/day) is given no drought signal.
- ERA5-Land has a native resolution of about 9 km and is provided on a 0.1° grid; small islands and coasts are filled from nearby land cells.
- Daily values in Earth Engine follow that dataset's calendar days, which may differ from local time across the region (UTC+6:30 to UTC+9). The comparison with CDS daily statistics (UTC+7) showed only very small differences for maximum temperature.
- The score is relative (classes are fixed breaks), not a forecast of impact.
- The vulnerability scores taken from UNICEF CCRR 2026 are national, so they may shift cells of a country by the same amount. With equal weights, vulnerability carries one third of the score and can move it by at most 1.33 points (between one and two classes), so differences between countries show more clearly at borders than with a lower weight. It is scaled with the fixed 0–10 index bounds so that small differences between countries are not exaggerated, and the pattern within each country comes mainly from hazard and exposure, which vary cell by cell.
- The most recent months in ERA5-Land are preliminary and can change slightly.


## License

Copyright (c) 2026 Atiq Kainan Ahmed.

Code and files in this repository are licensed under the MIT License.

Note: Underlying datasets (Copernicus ERA5-Land via the Copernicus Climate Data Store and Google Earth Engine, WorldPop, UNICEF CCRR, and Natural Earth) are subject to their respective original data licenses and terms of use.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
