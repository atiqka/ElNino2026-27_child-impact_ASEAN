# El Niño 2026/2027 Potential Impact on Children in ASEAN: An ongoing analysis until this El Niño phases out...

**Author:** Atiq Kainan Ahmed · Email: atiqka@yahoo.com

**Run version:** rev14c_gee

**Output Map-1:** This is the headline map of the potential child impact score. Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map1_Impact_Headline_May-Nov2026_rev14c_gee.png

**Output Map-2:** Map 2 is a three-panel figure showing the overall score (Panel A), a comparison with past El Niño years (1997/98, 2015/16, 2023/24) in Panel B, and the season of highest hazard in Panel C. Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map2_Overall_PastEvents_PeakSeason_May-Nov2026_rev14c_gee.png


## Overview

This repository is developed by Atiq Kainan Ahmed using an R programming and Google Earth Engine (GEE) workflow that maps the potential impact of the 2026–27 El Niño on children (under 18) in 11 Southeast Asian countries: Brunei, Cambodia, Indonesia, Laos, Malaysia, Myanmar, the Philippines, Singapore, Thailand, Timor-Leste and Vietnam. The analysis is updated monthly as the El Niño event develops and hazard data become available, until El Niño phases out.

The 30-year baseline climate data of ERA5-Land (1991–2020), additional data for 2021–2025, and the evaluation data for the current El Niño period (May–November 2026) are extracted through Google Earth Engine. Data for the latest months that are not yet complete in GEE can be taken from the Copernicus Climate Data Store (CDS) as a fallback.


## Methodology

This analysis maps the potential impact of the 2026–27 El Niño on children in 11 Southeast Asian countries using a multi-criteria evaluation on a 0.1° grid (about 11 km). The evaluation period is May–November 2026 (from the month the current El Niño started to the latest month of data availability; it will be extended as new months become available), compared with a 1991–2020 baseline for the same months. Hazard combines a drought indicator (precipitation z-score) and a heat indicator (daily maximum temperature and the share of hot-humid days), both from ERA5-Land and measured as the departure of each ASMC monsoon season from the baseline. Exposure is the density of the under-18 population (WorldPop). Vulnerability combines four national indicators with equal weights: the UNICEF Children's Climate Risk Index (CCRR) 2026 child vulnerability score, physicians per 1,000 people, healthy years of life lost to heat among children, and under-five mortality. The three layers are scaled 0–1 and combined as a weighted sum with equal weights (hazard, exposure and vulnerability one-third each). The result is rescaled to a 1–5 score and grouped into five classes from Lowest to Critical.

**Climate data:** ERA5-Land reanalysis from Google Earth Engine, on the 0.1° ERA5-Land grid (native resolution about 9 km), with daily statistics derived from hourly data:

   - *Monthly* (`ECMWF/ERA5_LAND/MONTHLY_AGGR`): mean 2m temperature and total precipitation, converted to mm/day.

   - *Daily* (`ECMWF/ERA5_LAND/DAILY_AGGR`): daily maximum 2m temperature and daily mean 2m dewpoint. For each month, the mean daily maximum temperature, the number of hot-humid days and the number of days with data are calculated in Earth Engine. Months that are not yet complete are not used.

**Hazard:** how far the evaluation months are from normal, season by season.

   - *Drought* (monthly data): precipitation z-score against the baseline (a simple SPI proxy), limited to ±3. Scaled 0–1 (z-score 0 to −2). A season with very low baseline rainfall (below 2 mm/day) is given no drought signal.

   - *Heat* (daily data): the increase of the mean **daily maximum temperature** (0 to +2.0 °C) and of the share of **hot-humid days**, days with a heat index of 41 °C or more (0 to +25 percentage points), averaged 50/50. The heat index uses the daily maximum temperature and the relative humidity from the daily mean dewpoint. If fewer than 25 baseline years of daily data are available, the monthly mean 2m temperature (0 to +1.5 °C) is used instead, and the log says which one was used.

   - Drought and heat are averaged 50/50.

**Exposure:** Exposure was calculated as the density of the under-18 population (from WorldPop data, children per km²), log-transformed and scaled to 0–1 between the 2nd and 98th percentiles of populated cells. This was done because child density is highly skewed between rural and urban areas, and a few extremely dense urban cells would otherwise compress the differences elsewhere.

**Vulnerability:** Vulnerability combines four national indicators, each scaled 0–1 so that 1 always means most vulnerable, and averaged with equal weights (one quarter each):

| Indicator | Source | Direction | Scaling |
|---|---|---|---|
| Child vulnerability score (0–10) | UNICEF CCRR 2026 | higher = more vulnerable | fixed 0–10 index range |
| Physicians per 1,000 population | WHO National Health Workforce Accounts, via World Bank | higher = **less** vulnerable (reversed) | percentile rank among all countries |
| Healthy years of life lost to heat (DALYs, under 20) per 100,000 children | IHME Global Burden of Disease 2023 | higher = more vulnerable | percentile rank among all countries |
| Under-five mortality per 1,000 live births | UN Inter-agency Group for Child Mortality Estimation (UN IGME) | higher = more vulnerable | percentile rank among all countries |

The CCRR score keeps its fixed 0–10 range. The three other indicators are taken from a national child environmental health profile (`world_ceh_profile.csv`) and are scaled by their percentile rank among all countries in that file (about 185–194 countries). This keeps the scores comparable worldwide, so small differences between the 11 study countries are not exaggerated, and a few extreme values elsewhere in the world do not compress the range. The heat burden is converted from total healthy years lost to a rate per 100,000 children (using the number of children under 18 from the same file), so that large countries do not appear more vulnerable only because of their size; child numbers are already part of the exposure layer. If a country lacks an indicator, its vulnerability is the mean of the indicators it has, and this is flagged in the country table and the log. Because all four indicators are national, vulnerability shifts every cell within a country by the same amount, and the pattern within each country comes from hazard and exposure, which vary cell by cell.

**Score:** The total score is calculated using a multi-criteria evaluation with equal weights, where "Score" = 1 + 4 × (Hazard + Exposure + Vulnerability) / 3, and is classed as 1–1.8 Lowest, 1.8–2.6 Low, 2.6–3.4 Moderate, 3.4–4.2 High, above 4.2 Critical.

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
| `vuln_weights` | Weights of the four vulnerability indicators (equal by default) |
| `vuln_ref` | Bounds for the CCRR score (default 0–10) |
| `vuln_scaling` | Scaling of the three other indicators: `global_rank` (default), `global_minmax` or `regional_minmax` |
| `weight_set`, `weight_sets` | Weight set used: `equal` (hazard, exposure and vulnerability one third each) |
| `mce_method` | `wlc` (weighted sum) |
| `hazard_agg` | `mean` of drought and heat (default) or `max` (the worse of the two) |
| `class_breaks` | Score class limits |


**Outputs:** The following two figures are produced.

- **Output Map-1:** This is the headline map of the potential child impact score. Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map1_Impact_Headline_May-Nov2026_rev14c_gee.png

- **Output Map-2:** Map 2 is a three-panel figure showing the overall score (Panel A), a comparison with past El Niño years (1997/98, 2015/16, 2023/24) in Panel B, and the season of highest hazard in Panel C. Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map2_Overall_PastEvents_PeakSeason_May-Nov2026_rev14c_gee.png

The run also writes a GeoTIFF with all layers, a country table (children under 18, mean score, children in High/Critical areas, and the raw and scaled value of each vulnerability indicator), the check tables and a run log.


## Workflow

1. **Export climate data:** The GEE script exports ERA5-Land monthly temperature and precipitation, and monthly summaries of daily heat, from 1991 to the current month from Google Earth Engine. The files are downloaded locally.
2. **Add input data:** the WorldPop under-18 population file (extracted using the WorldPop API), the UNICEF CCRR data (vulnerability part only) and the national child environmental health profile (`world_ceh_profile.csv`) are saved in the project folder locally.
3. **Prepare the climate data:** the R script reads the local files, prepares the monthly heat files, and checks Earth Engine against any CDS files saved locally.
4. **Calculate the layers:** drought and heat anomalies against the 1991–2020 baseline per ASMC season (hazard), child population density (exposure) and four national indicators (vulnerability), each scaled 0–1.
5. **Combine:** an equal-weight multi-criteria evaluation gives a score from 1 to 5 in five classes (Lowest to Critical), with checks against the warming trend and past El Niño years.
6. **Outputs:** two maps (Map 1: impact score; Map 2: overall score, comparison with past El Niño events and peak season), a GeoTIFF, country tables and a run log.
7. **Update monthly:** export the current period again from GEE, save it locally, extend `eval_period` and rerun the script.


**R Packages used:**

- *`terra`*
- *`sf`*
- *`ggplot2`*
- *`readxl`*
- *`rnaturalearth`*
- *`rnaturalearthdata`*
- *`ecmwfr`* (only if CDS downloads are switched on)


**Data Sources:**

- *Copernicus ERA5-Land monthly aggregates (2m temperature, total precipitation), via Google Earth Engine (`ECMWF/ERA5_LAND/MONTHLY_AGGR`)*
- *Copernicus ERA5-Land daily aggregates (daily maximum 2m temperature and daily mean 2m dewpoint temperature, used for heat), via Google Earth Engine (`ECMWF/ERA5_LAND/DAILY_AGGR`)*
- *Copernicus ERA5-Land from the Climate Data Store (CDS), used only for checks and as a fallback*
- *WorldPop under-18 population (2026, 1 km)*
- *UNICEF Children's Climate Risk Index (CCRR) 2026 (child vulnerability score, national level)*
- *WHO National Health Workforce Accounts, via World Bank (physicians per 1,000 population)*
- *IHME Global Burden of Disease 2023 (healthy years of life lost to heat, under 20)*
- *UN IGME child mortality estimates (under-five mortality)*
- *UNICEF Global Child Hazard Database 2026 (children under 18 per country, used for the heat burden rate)*
- *Natural Earth boundaries*


## Challenges and limitations

- Earth Engine releases new ERA5-Land months with a short delay. A month is used only when all its days are available; until then, a locally saved CDS file can fill the gap.
- Heat bounds (+2.0 °C, +25 points) are starting values; check the heat medians in the log and adjust.
- Equal weights give hazard less influence (one third) than in earlier versions (60%), so the map reflects where children are concentrated and nationally vulnerable as much as where conditions are most unusual. The other weight sets can be run to test how sensitive the classes are to this choice.
- Precipitation z-scores are a drought proxy based on monthly rainfall, not a full SPI, and do not include soil moisture or evaporation. A season with very low baseline rainfall (below 2 mm/day) is given no drought signal.
- ERA5-Land has a native resolution of about 9 km and is provided on a 0.1° grid; small islands and coasts are filled from nearby land cells.
- The score is relative (classes are fixed breaks), not a forecast of impact.
- All four vulnerability indicators are national, so they shift every cell of a country by the same amount. With equal weights, vulnerability carries one third of the score and can move it by at most 1.33 points (between one and two classes), so differences between countries show more clearly at borders than with a lower weight. The pattern within each country comes mainly from hazard and exposure, which vary cell by cell.
- The vulnerability indicators come from different years (physicians 2019–2023, heat burden 2023, under-five mortality 2024, CCRR 2026). The heat burden covers ages under 20, while the denominator is the number of children under 18, so the rate is slightly overstated; this affects all countries in the same way and has little effect on their rank.
- The most recent months in ERA5-Land are preliminary and can change slightly.


## License

Copyright (c) 2026 Atiq Kainan Ahmed.

Code and files in this repository are licensed under the MIT License.

Note: Underlying datasets (Copernicus ERA5-Land via the Copernicus Climate Data Store and Google Earth Engine, WorldPop, UNICEF CCRR, WHO, IHME, UN IGME and Natural Earth) are subject to their respective original data licenses and terms of use.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
