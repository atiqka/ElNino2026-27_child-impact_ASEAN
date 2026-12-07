# El Niño 2026/2027 Potential Impact on Children in ASEAN: An ongoing analysis until this El Niño phases out...

**Author:** Atiq Kainan Ahmed · Email: atiqka@yahoo.com · 
**Run version:** Rev12c

**Outputs:**

**Output Map-1:** This is the headline map of the potential child impact score. Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map1_Impact_Headline_May-Nov2026_Rev12c.png

**Output Map-2:** Map 2 is a three-panel figure showing the overall score (Panel A), a comparison with past El Niño years (1997/98, 2015/16, 2023/24) in Panel B; and the season of highest hazard in Panel C. Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map2_Overall_PastEvents_PeakSeason_May-Nov2026_Rev12c.png


## Overview

This repository is developed by Atiq Kainan Ahmed using an R programming workflow analysis that maps the potential impact of the 2026–27 El Niño on children (under 18) in 11 Southeast Asian countries: Brunei, Cambodia, Indonesia, Laos, Malaysia, Myanmar, the Philippines, Singapore, Thailand, Timor-Leste and Vietnam. The analysis is updated monthly as the El Niño event develops and hazard data become available, until El Niño phases out. 


## Methodology

This analysis maps the potential impact of the 2026–27 El Niño on children in 11 Southeast Asian countries using a multi-criteria evaluation on a 0.1° grid. The evaluation period is May–November 2026 (from the month the current El Niño started to the latest month of data availability; it will be extended as new months become available), compared with a 1991–2020 baseline for the same months. Hazard combines a drought indicator (precipitation z-score) and a heat indicator (daily maximum temperature and the share of hot-humid days, from ERA5-Land), measured as the departure of each ASMC monsoon season from the baseline. Exposure is the density of the under-18 population (WorldPop), and the child vulnerability score is taken from the UNICEF Children's Climate Risk Index (CCRR) 2026. The three layers are scaled 0–1 and combined as a weighted sum (hazard 60%, exposure 20%, vulnerability 20%). The result is rescaled to a 1–5 score and grouped into five classes from Lowest to Critical. 

**Hazard** (from ERA5-Land monthly means): how far the evaluation months are from normal, season by season.

   - *Drought*: precipitation z-score against the baseline (a simple SPI proxy), limited to ±3. Scaled 0–1 (z-score 0 to −2).

   - *Heat* (from ERA5-Land daily statistics): the increase of the mean **daily maximum temperature** (0 to +2.0 °C) and of the share of **hot-humid days**, days with a heat index of 41 °C or more (0 to +25 percentage points), averaged 50/50. The heat index uses the daily maximum temperature and humidity from the dewpoint. If the daily data are not fully downloaded yet, the monthly mean 2 m temperature (0 to +1.5 °C) is used instead, and the log says which one was used.

   - Drought and heat are averaged 50/50.

**Exposure**: Exposure was calculated as the density of the under-18 population (from WorldPop data, children per km²), log-transformed and scaled to 0–1 between the 2nd and 98th percentiles of populated cells. This was done because child density is highly skewed between rural and urban areas, and a few extremely dense urban cells would otherwise compress the differences elsewhere.

**Vulnerability**: Vulnerability was represented by the UNICEF Children's Climate Risk Index (CCRR) 2026 child vulnerability score/ This is the latest and consistent measure for all study countries. However, because the data is available only at the national level, it shifts every cell within a country by the same amount. To address this, it was given a lower weight (20%) and scaled to 0–1 using the fixed 0–10 index range, so small differences between countries are not exaggerated.

**Score:** The total score is calculated using a multi-criteria evaluation where "Score" = 1 + 4 × (0.60 × Hazard + 0.20 × Exposure + 0.20 × Vulnerability). And classed as 1–1.8 Lowest, 1.8–2.6 Low, 2.6–3.4 Moderate, 3.4–4.2 High, above 4.2 Critical.

**Baseline:** 1991–2020 (following WMO standard normal), using the same months as the evaluation period in every baseline year. 

**Seasons:** Seasons are structured and calculated by combining months as per the standards of the ASEAN Specialized Meteorological Center (ASMC). The following is the 4 (four) seasonal composition and corresponding months: 

 - *Inter-monsoon I (Apr–May)*
 - *Southwest monsoon (Jun–Sep)* 
 - *Inter-monsoon II (Oct–Nov)*
 - *Northeast monsoon (Dec–Mar, crossing the year boundary)*. 

Only the months evaluated so far are used, and seasons are weighted by their number of months.


**Parameter settings and meanings:**

| Setting | Meaning |
|---|---|
| `eval_period` | First and last month evaluated (7 months: May–November 2026) |
| `heat_source` | `daily`, `monthly` |
| `daily_max_requests` | Daily files requested per run |
| `heat_index_limit`, `tmax_ref`, `hotdays_ref` | Hot-humid day limit (41 °C) and the bounds of the two heat indicators |
| `weight_set`, `weight_sets` | Weights of hazard (0.60), exposure (0.20), vulnerability (0.20) |
| `mce_method` | `wlc` (weighted sum) |
| `hazard_agg` | `mean` of drought and heat (default) or `max` (the worse of the two) |
| `vuln_ref` | Bounds for the CCRR score (default 0–10) |
| `class_breaks` | Score class limits |


**Outputs:** The following two figures are produced. 

**Output Map-1:** This is the headline map of the potential child impact score. Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map1_Impact_Headline_May-Nov2026_Rev12c.png

**Output Map-2:** Map 2 is a three-panel figure showing the overall score (Panel A), a comparison with past El Niño years (1997/98, 2015/16, 2023/24) in Panel B; and the season of highest hazard in Panel C. Click the link to see https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map2_Overall_PastEvents_PeakSeason_May-Nov2026_Rev12c.png



| File | Content |
|---|---|
| `Map1_Impact_Headline_<period>_Rev12.png` | Headline map of the score (pale yellow = lowest, orange = moderate, dark red = critical) |
| `Map2_Overall_PastEvents_PeakSeason_<period>_Rev12.png` | Panel A: the headline map again. Panel B: this year's score minus the average of past El Niño years (1997, 2015, 2023); red = worse than past events, blue = milder. Panel C: the season with the highest hazard in each cell. Each panel has a short explanation under it |


**R Packages used:**

- *`terra`*
- *`sf`* 
- *`ggplot2`*
- *`readxl`*
- *`rnaturalearth`*
- *`rnaturalearthdata`*
- *`ecmwfr`*
- *`tidyverse`*


**Data Sources:**

- *Copernicus ERA5-Land monthly means (2 m temperature, total precipitation)*
- *Copernicus ERA5-Land post-processed daily statistics (daily maximum 2 m temperature and daily mean 2 m dewpoint temperature, used for heat)*
- *WorldPop under-18 population (2026, 1 km)*
- *UNICEF Children's Climate Risk Index (CCRR) 2026 (child vulnerability score, national level)*
- *Natural Earth boundaries*



## Challenges and limitations

- When the daily statistics are not available, the model run continues with the available monthly temperature.
- Heat bounds (+2.0 °C, +25 points) are starting values; check the heat medians in the log and adjust.
- Precipitation is not available as daily statistics in ERA5-Land, so drought stays on monthly data.
- Precipitation z-scores are a drought proxy, not a full SPI. A season with very low baseline rainfall (below 2 mm/day) is given no drought signal.
- ERA5-Land monthly means are about 9 km; small islands and coasts are filled from nearby land cells.
- The score is relative (classes are fixed breaks), not a forecast of impact. 
- The vulnerability scores taken from UNICEF CCRR 2026 are national, so they may shift cells of a country by the same amount. But to manage this limitation, 20% weight was given, so it can move a score by at most 0.8 points, about one class. It is scaled with the fixed 0–10 index bounds so that small differences between countries are not exaggerated, and the pattern within each country comes mainly from hazard and exposure, which vary cell by cell.
- The most recent months in ERA5-Land are preliminary and can change slightly.


## License

Copyright (c) 2026 Atiq Kainan Ahmed.

Code and files in this repository are licensed under the MIT License.

Note: Underlying datasets (Copernicus CDC, Copernicus ERA5-Land, WorldPop, UNICEF CCRR, and Natural Earth) are subject to their respective original data licenses and terms of use.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

