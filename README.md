# El Niño 2026/2027 Potential Impact Evaluation Maps on Children in the 11 ASEAN Countries: An Ongoing Exercise until the phasing out of the event in mid-2027

**Author:** Atiq Kainan Ahmed · Email: atiqka@yahoo.com · 
**Run version:** Rev12c

## Outputs

Output Map-1 can be found here https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map1_Impact_Headline_May-Nov2026_Rev12c.png

Output Map-2 can be found here https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map2_Overall_PastEvents_PeakSeason_May-Nov2026_Rev12c.png


## Overview

This repository is developed by Atiq Kainan Ahmed using an R workflow that maps the potential impact of the 2026–27 El Niño on children (under 18) in 11 Southeast Asian countries: Brunei, Cambodia, Indonesia, Laos, Malaysia, Myanmar, the Philippines, Singapore, Thailand, Timor-Leste and Vietnam. The analysis is updated monthly as the El Niño event develops and hazard data become available, until El Niño phases out in 2027. 


## Methodology

This analysis maps the potential impact of the 2026–27 El Niño on children in 11 Southeast Asian countries using a multi-criteria evaluation on a 0.1° grid. The evaluation period is May–November 2026 (extended as new months become available), compared with a 1991–2020 baseline for the same months. Hazard combines a drought indicator (precipitation z-score) and a heat indicator (daily maximum temperature and the share of hot-humid days, from ERA5-Land), measured as the departure of each ASMC monsoon season from the baseline. Exposure is the density of under-18 population (WorldPop), and vulnerability is the national UNICEF Children's Climate Risk Index (CCRR) 2026 score. The three layers are scaled 0–1 and combined as a weighted sum (hazard 60%, exposure 20%, vulnerability 20%). The result is rescaled to a 1–5 score and grouped into five classes from Lowest to Critical. 

1. **Hazard** (from ERA5-Land monthly means): how far the evaluation months are from normal, season by season.
   - *Drought*: precipitation z-score against the baseline (a simple SPI proxy), limited to ±3. Scaled 0–1 (z-score 0 to −2).
   - *Heat* (from ERA5-Land daily statistics): the increase of the mean **daily maximum temperature** (0 to +2.0 °C) and of the share of **hot-humid days**, days with a heat index of 41 °C or more (0 to +25 percentage points), averaged 50/50. The heat index uses the daily maximum temperature and humidity from the dewpoint. If the daily data are not fully downloaded yet, the monthly mean 2 m temperature (0 to +1.5 °C) is used instead, and the log says which one was used.
   - Drought and heat are averaged 50/50.
2. **Exposure**: under-18 population density from WorldPop (log scale, 2nd–98th percentile bounds).
3. **Vulnerability**: UNICEF CCRR 2026 child vulnerability score (national), scaled with the fixed 0–10 index range.
4. **Score** = 1 + 4 × (0.60 × Hazard + 0.20 × Exposure + 0.20 × Vulnerability), classed as 1–1.8 Lowest, 1.8–2.6 Low, 2.6–3.4 Moderate, 3.4–4.2 High, above 4.2 Critical.

**Baseline:** 1991–2020 (following WMO standard normal), using the same months as the evaluation period in every baseline year. 

**Seasons** Seasons are structured and calculated as per the standards of the ASEAN Specialized Meteorological Center (ASMC). The following is the 4 (four) seasonal composition and corresponding months: 

 - *Inter-monsoon I (Apr–May)*
 - *Southwest monsoon (Jun–Sep)* 
 - *Inter-monsoon II (Oct–Nov)*
 - *Northeast monsoon (Dec–Mar, crossing the year boundary)*. 

Only the months evaluated so far are used, and seasons are weighted by their number of months.


## Outputs 

Two figures are produced: Map 1, the headline map of the potential child impact score, and Map 2, a three-panel figure showing the overall score, a comparison with past El Niño years (1997, 2015, 2023), and the season of highest hazard. The analysis is updated as the event develops, until El Niño phases out in 2027.


| File | Content |
|---|---|
| `Map1_Impact_Headline_<period>_Rev12.png` | Headline map of the score (pale yellow = lowest, orange = moderate, dark red = critical) |
| `Map2_Overall_PastEvents_PeakSeason_<period>_Rev12.png` | Panel A: the headline map again. Panel B: this year's score minus the average of past El Niño years (1997, 2015, 2023); red = worse than past events, blue = milder. Panel C: the season with the highest hazard in each cell. Each panel has a short explanation under it |

Output Map-1 can be found here https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map1_Impact_Headline_May-Nov2026_Rev12c.png

Output Map-2 can be found here https://github.com/atiqka/ElNino2026-27_child-impact_ASEAN/blob/main/Map2_Overall_PastEvents_PeakSeason_May-Nov2026_Rev12c.png


## Checks

- **Trend-adjusted heat:** the heat anomaly is repeated against each cell's warming trend (1991–2025), to see how much of the signal is long-term warming rather than this event.
- **Past El Niño years:** the same score for the average of 1997, 2015 and 2023 (Panel B).

## Packages used

`terra`, `sf`, `ggplot2`, `readxl`, `rnaturalearth`, `rnaturalearthdata`, `ecmwfr`.

## Settings and meanings

| Setting | Meaning |
|---|---|
| `eval_period` | First and last month evaluated |
| `heat_source` | `auto` (default: daily if enough years are ready), `daily` (stops if not), `monthly` |
| `daily_max_requests` | Daily files requested per run; `Inf` downloads everything |
| `heat_index_limit`, `tmax_ref`, `hotdays_ref` | Hot-humid day limit (41 °C) and the bounds of the two heat indicators |
| `weight_set`, `weight_sets` | Weights (hazard, exposure, vulnerability); default `current` = 0.60/0.20/0.20 |
| `mce_method` | `wlc` (weighted sum, default), `geometric`, `power`, `gated` |
| `hazard_agg` | `mean` of drought and heat (default) or `max` (the worse of the two) |
| `vuln_ref` | Bounds for the CCRR score (default 0–10) |
| `class_breaks` | Score class limits |

If a country has no CCRR score in the sheet, the median of the other countries is used so the run can finish. This is flagged in the log, the country table and the map caption. You can supply a score with `vuln_manual = c(Brunei = 3.9)`.

## Limitations

- The CCRR score is national, so it shifts every cell of a country by the same amount and creates steps at borders. It therefore carries only 20% of the weight.
- The daily-statistics request format could not be tested from here; if the CDS rejects it, the log shows the message and the run continues with the monthly temperature. Precipitation is not available as daily statistics in ERA5-Land, so drought stays on monthly data.
- Heat bounds (+2.0 °C, +25 points) are starting values; check the heat medians in the log and adjust.
- Precipitation z-scores are a drought proxy, not a full SPI. A season with very low baseline rainfall (below 2 mm/day) is given no drought signal.
- ERA5-Land monthly means are about 9 km; small islands and coasts are filled from nearby land cells.
- The score is relative (classes are fixed breaks), not a forecast of impact. Check the class counts in the run log after each run.
- The most recent months in ERA5-Land are preliminary and can change slightly.


## Data Sources

- Copernicus ERA5-Land monthly means (2m temperature, total precipitation)
- WorldPop under-18 population (2026, 1 km) 
- UNICEF Children's Climate Risk Index (CCRR) 2026 
- Natural Earth boundaries.


## License

Copyright (c) 2026 Atiq Kainan Ahmed.

Code and files in this repository are licensed under the MIT License.

Note: Underlying datasets (Copernicus CDC, Copernicus ERA5-Land, WorldPop, UNICEF CCRR, and Natural Earth) are subject to their respective original data licenses and terms of use.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

