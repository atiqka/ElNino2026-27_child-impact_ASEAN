# El Niño 2026/2027 Potential Impact on Children in ASEAN: An ongoing analysis until this El Niño phases out...

**Author:** Atiq Kainan Ahmed · Email: atiqka@yahoo.com

**Run version:** rev15a_gee

**Output Map-1:** This is the headline map of the potential child impact score. Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map1_Impact_Headline_May-Nov2026_rev15a_gee.png

**Output Map-2:** Map 2 is a three-panel figure showing the overall score (Panel A), a comparison with past El Niño years (1997/98, 2015/16, 2023/24) in Panel B, and the season of highest hazard in Panel C. Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map2_Overall_PastEvents_PeakSeason_May-Nov2026_rev15a_gee.png

**Output Map-3:** Map 3 is a three-panel figure comparing the headline score (Panel A) with a hazard-gated score (Panel B), and the difference between the two (Panel C). Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map3_MCE_Comparison_May-Nov2026_rev15a_gee.png

The maps show the potential impact from conditions observed so far (May–November 2026). They are not a forecast.


## Overview

This repository is developed by Atiq Kainan Ahmed using an R programming and Google Earth Engine (GEE) workflow that maps the potential impact of the 2026–27 El Niño on children (under 18) in 11 Southeast Asian countries: Brunei, Cambodia, Indonesia, Laos, Malaysia, Myanmar, the Philippines, Singapore, Thailand, Timor-Leste and Vietnam. The analysis is updated monthly as the El Niño event develops and hazard data become available, until El Niño phases out.

The 30-year baseline climate data of ERA5-Land (1991–2020), additional data for 2021–2025, and the evaluation data for the current El Niño period (May–November 2026) are extracted through Google Earth Engine. Data for the latest months that are not yet complete in GEE can be taken from the Copernicus Climate Data Store (CDS) as a fallback.

**New in rev15a:** drought is measured with the Standardized Precipitation Index (SPI) and the root-zone soil moisture anomaly; every run compares different ways of combining the layers (Map 3 and a sensitivity table); the score is also calculated for 2015 alone, with an optional check against observed child outcomes; and all maps state that they show potential impact from observed conditions, not a forecast.


## Methodology

This analysis maps the potential impact of the 2026–27 El Niño on children in 11 Southeast Asian countries using a multi-criteria evaluation on a 0.1° grid (about 11 km). The evaluation period is May–November 2026 (from the month the current El Niño started to the latest month of data availability; it will be extended as new months become available), compared with a 1991–2020 baseline for the same months. Hazard combines a drought indicator (SPI and root-zone soil moisture anomaly) and a heat indicator (daily maximum temperature and the share of hot-humid days), both from ERA5-Land and measured as the departure of each ASEAN Specialised Meteorological Centre (ASMC) monsoon season from the baseline. Exposure is the density of the under-18 population (WorldPop). Vulnerability combines four national indicators with equal weights: the UNICEF Children's Climate Risk Index (CCRR) 2026 child vulnerability score, physicians per 1,000 people, healthy years of life lost to heat among children, and under-five mortality. The three layers are scaled 0–1 and combined as a weighted sum with equal weights (hazard, exposure and vulnerability one-third each). The result is rescaled to a 1–5 score and grouped into five classes from Lowest to Critical.

**Climate data:** ERA5-Land reanalysis from Google Earth Engine, on the 0.1° ERA5-Land grid (native resolution about 9 km), with daily statistics derived from hourly data:

   - *Daily* (`ECMWF/ERA5_LAND/DAILY_AGGR`): daily maximum 2 m temperature and daily mean 2 m dewpoint. For each month, the mean daily maximum temperature, the number of hot-humid days and the number of days with data are calculated in Earth Engine. Months that are not yet complete are not used.

   - *Monthly* (`ECMWF/ERA5_LAND/MONTHLY_AGGR`): mean 2 m temperature and total precipitation (converted to mm/day), and root-zone soil moisture (0–100 cm, the depth-weighted mean of soil water layers 1–3).

**Hazard:** how far the evaluation months are from normal, season by season.

   - *Drought* (monthly data): two parts, averaged 50/50.
       - *SPI*: a gamma distribution is fitted in each cell to the 1991–2020 seasonal rainfall, and the 2026 rainfall is converted to its standard normal equivalent (limited to ±3). Unlike a simple z-score, the SPI accounts for the skewed distribution of rainfall.
       - *Soil moisture*: the standardized anomaly of root-zone soil moisture against the baseline (limited to ±3), which shows whether the lack of rain has reached the soil.

     Both are scaled 0–1 (0 to −2). A season with very low baseline rainfall (below 2 mm/day) is given no drought signal. If the soil moisture files are not available, drought uses the SPI only, and the log says so.

   - *Heat* (daily data): the increase of the mean **daily maximum temperature** (0 to +2.0 °C) and of the share of **hot-humid days**, days with a heat index of 41 °C or more (0 to +25 percentage points), averaged 50/50. The heat index uses the daily maximum temperature and the relative humidity from the daily mean dewpoint. If fewer than 25 baseline years of daily data are available, the monthly mean 2 m temperature (0 to +1.5 °C) is used instead, and the log says which one was used.

   - Drought and heat are averaged 50/50.

**Exposure:** Exposure was calculated as the density of the under-18 population (from WorldPop data, children per km²), log-transformed and scaled to 0–1 between the 2nd and 98th percentiles of populated cells. This was done because child density is highly skewed between rural and urban areas, and a few extremely dense urban cells would otherwise compress the differences elsewhere.

**Vulnerability:** Vulnerability combines four national indicators, each scaled 0–1 so that 1 always means most vulnerable, and averaged with equal weights (one quarter each):

| Indicator | Source | Direction | Scaling |
|---|---|---|---|
| Child vulnerability score (0–10) | UNICEF CCRR 2026 | higher = more vulnerable | fixed 0–10 index range |
| Physicians per 1,000 population | WHO National Health Workforce Accounts, via World Bank | higher = **less** vulnerable (reversed) | percentile rank among all countries |
| Healthy years of life lost to heat (DALYs, under 20) per 100,000 children | IHME Global Burden of Disease 2023 | higher = more vulnerable | percentile rank among all countries |
| Under-five mortality per 1,000 live births | UN Inter-agency Group for Child Mortality Estimation (UN IGME) | higher = more vulnerable | percentile rank among all countries |

All four indicators are normalized to 0–1 (1 = most vulnerable) and averaged with equal weights. CCRR, already a 0–10 index, is divided by 10. The other three, from the national child environmental health (CEH) profiles (WHO, IHME and UN IGME data), have no fixed range, so each of the 11 countries is normalized by its percentile rank among all countries in the CEH profile. Physicians are reversed, and the heat burden is expressed per 100,000 children so that large countries are not penalised for their size.

**Score:** The total score is calculated using a multi-criteria evaluation with equal weights, where "Score" = 1 + 4 × (Hazard + Exposure + Vulnerability) / 3, and is classed as 1–1.8 Lowest, 1.8–2.6 Low, 2.6–3.4 Moderate, 3.4–4.2 High, above 4.2 Critical.

**Baseline:** 1991–2020 (following the WMO standard normal), using the same months as the evaluation period in every baseline year.

**Seasons:** Seasons are structured and calculated by combining months as per the standards of the ASEAN Specialised Meteorological Centre (ASMC) applicable for the 11 ASEAN countries. The following are the four seasons and their months:

 - *Inter-monsoon I (Apr–May)*
 - *Southwest monsoon (Jun–Sep)*
 - *Inter-monsoon II (Oct–Nov)*
 - *Northeast monsoon (Dec–Mar, crossing the year boundary)*

Only the months evaluated so far are used, and seasons are weighted by their number of months.

**Checks:** Each run also reports the following checks in the log and in CSV tables:

 - *Warming trend*: the heat hazard is recalculated against the 1991–2025 warming trend instead of the baseline mean, to show how much of the signal is long-term warming.
 - *Past El Niño events*: the same score for the average of 1997, 2015 and 2023, compared with 2026 (Map 2, Panel B).
 - *Ways of combining the layers*: the score is calculated with three methods (weighted sum, hazard-gated and geometric mean) and all weight sets, and the children in High/Critical areas are reported for each (`sensitivity_mce_*.csv`). Map 3 shows the headline score next to the hazard-gated score, where hazard multiplies the other layers, so that areas without unusual drought or heat stay low even where many vulnerable children live.
 - *A single past El Niño year*: the score is also calculated for 2015 alone (same months). If observed child outcomes by province are provided (e.g., change in child wasting, or dengue cases in 2015–16), the population-weighted 2015 score of each province is compared with them (Spearman rank correlation, table and scatter plot).
 - *Earth Engine vs CDS*: Earth Engine data are compared with any locally saved CDS files for the same months. For May 2001–2010, the mean daily maximum temperature differed by less than 0.03 °C on average.


**Parameter settings and meanings:**

| Setting | Meaning |
|---|---|
| `eval_period` | First and last month evaluated (7 months: May–November 2026) |
| `gee_dir` | Folder with the Earth Engine files (`data/gee`) |
| `use_cds_files` | Use locally saved CDS files for months not yet in Earth Engine (`TRUE`/`FALSE`) |
| `allow_cds` | Download missing newest months from the CDS (`FALSE` by default) |
| `run_gee_check` | Compare Earth Engine with locally saved CDS files |
| `drought_index` | `spi` (default) or `zscore` (as in earlier versions) |
| `use_soil`, `w_soil`, `soil_ref` | Use the root-zone soil moisture anomaly in the drought hazard, its weight (0.5) and its bounds (0 to −2) |
| `heat_source` | `auto` (daily, or monthly if daily data are not available), `daily`, `monthly` |
| `heat_index_limit`, `tmax_ref`, `hotdays_ref` | Hot-humid day limit (41 °C) and the bounds of the two heat indicators |
| `vuln_weights` | Weights of the four vulnerability indicators (equal by default) |
| `vuln_ref` | Bounds for the CCRR score (default 0–10) |
| `vuln_scaling` | Scaling of the three other indicators: `global_rank` (default), `global_minmax` or `regional_minmax` |
| `weight_set`, `weight_sets` | Weight set used: `equal` (hazard, exposure and vulnerability one third each) |
| `mce_method` | `wlc` (weighted sum, headline) |
| `run_mce_sensitivity`, `mce_compare_method` | Compare all methods and weight sets; method shown in Map 3 (`gated`) |
| `hazard_agg` | `mean` of drought and heat (default) or `max` (the worse of the two) |
| `class_breaks` | Score class limits |
| `outcome_year`, `outcome_file`, `admin1_file` | Single past El Niño year (2015); optional observed outcomes by province (columns country, province, value) and province boundaries |


**Outputs:** The following three figures are produced.

- **Output Map-1:** This is the headline map of the potential child impact score. Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map1_Impact_Headline_May-Nov2026_rev15a_gee.png

- **Output Map-2:** Map 2 is a three-panel figure showing the overall score (Panel A), a comparison with past El Niño years (1997/98, 2015/16, 2023/24) in Panel B, and the season of highest hazard in Panel C. Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map2_Overall_PastEvents_PeakSeason_May-Nov2026_rev15a_gee.png

- **Output Map-3:** Map 3 compares the headline score (Panel A) with the hazard-gated score (Panel B) and shows the difference (Panel C). Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map3_MCE_Comparison_May-Nov2026_rev15a_gee.png

The run also writes a GeoTIFF with all layers, a country table (children under 18, mean score, children in High/Critical areas, and the raw and scaled value of each vulnerability indicator), the sensitivity table, the check tables (and, if outcome data are provided, the outcome check table and scatter plot) and a run log.


## Workflow

1. **Export climate data:** the GEE script exports ERA5-Land monthly temperature and precipitation, monthly root-zone soil moisture, and monthly summaries of daily heat, from 1991 to the current month from Google Earth Engine. The files are downloaded locally.
2. **Add input data:** the WorldPop under-18 population file (extracted using the WorldPop API) and the vulnerability datasets are saved in the project folder locally. Observed child outcomes by province and province boundaries can be added for the outcome check (optional).
3. **Prepare the climate data:** the R script reads the local files, prepares the monthly heat files, and checks Earth Engine against any CDS files saved locally.
4. **Calculate the layers:** drought (SPI and soil moisture) and heat anomalies against the 1991–2020 baseline per ASMC season (hazard), child population density (exposure) and four national indicators (vulnerability), each scaled 0–1.
5. **Combine:** an equal-weight multi-criteria evaluation gives a score from 1 to 5 in five classes (Lowest to Critical), with checks against the warming trend, past El Niño years, other ways of combining the layers and, if provided, observed outcomes in 2015.
6. **Outputs:** three maps (Map 1: impact score; Map 2: overall score, comparison with past El Niño events and peak season; Map 3: comparison of combination methods), a GeoTIFF, country and sensitivity tables, and a run log.
7. **Update monthly:** export the current period again from GEE, save it locally, extend `eval_period` and rerun the script.


**R Packages used:**

- *`terra`*
- *`sf`*
- *`ggplot2`*
- *`readxl`*
- *`rnaturalearth`*
- *`rnaturalearthdata`*
- *`rnaturalearthhires`* (only for the outcome check, if no province boundary file is provided)
- *`ecmwfr`* (only if CDS downloads are switched on)


**Data Sources:**

- *Copernicus ERA5-Land monthly aggregates (2 m temperature, total precipitation, volumetric soil water layers 1–3), via Google Earth Engine (`ECMWF/ERA5_LAND/MONTHLY_AGGR`)*
- *Copernicus ERA5-Land daily aggregates (daily maximum 2 m temperature and daily mean 2 m dewpoint temperature, used for heat), via Google Earth Engine (`ECMWF/ERA5_LAND/DAILY_AGGR`)*
- *Copernicus ERA5-Land from the Climate Data Store (CDS), used only for checks and as a fallback*
- *WorldPop under-18 population (2026, 1 km)*
- *UNICEF Children's Climate Risk Index (CCRR) 2026 (child vulnerability score, national level)*
- *WHO National Health Workforce Accounts, via World Bank (physicians per 1,000 population)*
- *IHME Global Burden of Disease 2023 (healthy years of life lost to heat)*
- *UN IGME child mortality estimates (under-five mortality)*
- *UNICEF Global Child Hazard Database 2026 (children under 18 per country, used for the heat burden rate)*
- *Natural Earth boundaries*


## Challenges and limitations

- The maps show the potential impact from conditions observed so far, not a forecast. Impacts on child nutrition and health can appear months after the drought or heat.
- Earth Engine releases new ERA5-Land months with a short delay. A month is used only when all its days are available; until then, a locally saved CDS file can fill the gap.
- Heat bounds (+2.0 °C, +25 points) are starting values; check the heat medians in the log and adjust.
- The drought hazard uses the SPI and root-zone soil moisture but not evaporation, and only drier-than-normal conditions count as hazard (wetter-than-normal conditions score zero). A season with very low baseline rainfall (below 2 mm/day) is given no drought signal.
- ERA5-Land has a native resolution of about 9 km and is provided on a 0.1° grid; small islands and coasts are filled from nearby land cells.
- The score is relative (classes are fixed breaks), not a forecast of impact.
- The weighted sum lets a high score in one layer compensate for a low score in another. The hazard-gated method in Map 3 avoids this, but it produces lower scores overall, so its classes are not directly comparable with the headline classes; Map 3 is meant for comparing patterns.
- All four vulnerability indicators are national, so they shift every cell of a country by the same amount. With equal weights, vulnerability carries one third of the score and can move it by at most 1.33 points (between one and two classes), so differences between countries show more clearly at borders than with a lower weight.
- The vulnerability indicators come from different years (e.g., physicians 2019–2023, heat burden 2023, under-five mortality 2024). However, this has little effect on their rank.
- The outcome check depends on the province-level data available for 2015–16, which are limited; with few provinces it can show agreement but cannot prove it.
- The most recent months in ERA5-Land are preliminary and can change slightly.


## License

Copyright (c) 2026 Atiq Kainan Ahmed.

Code and files in this repository are licensed under the MIT License.

Note: Underlying datasets (Copernicus ERA5-Land via the Copernicus Climate Data Store and Google Earth Engine, WorldPop, UNICEF CCRR, WHO, IHME, UN IGME and Natural Earth) are subject to their respective original data licenses and terms of use.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
