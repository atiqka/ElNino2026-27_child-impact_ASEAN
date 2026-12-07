# El Niño 2026/2027 Potential Impact Evaluation Maps on Children in the ASEAN Countries: An Ongoing Exercise until the phasing out of the event in mid-2027

**Author:** Atiq Kainan Ahmed · Email: atiqka@yahoo.com · 
**Run version:** Rev12c


## Output Map-1 can be found here
## Output Map-2 can be found here 

An R workflow that maps the potential impact of the 2026–27 El Niño on children (under 18) in 11 Southeast Asian countries: Brunei, Cambodia, Indonesia, Laos, Malaysia, Myanmar, Philippines, Singapore, Thailand, Timor-Leste and Vietnam. The analysis is updated as the event develops, until El Niño phases out in 2027.

## What the script does

1. **Hazard** (from ERA5-Land monthly means): how far the evaluation months are from normal, season by season.
   - *Drought*: precipitation z-score against the baseline (a simple SPI proxy), limited to ±3. Scaled 0–1 (z-score 0 to −2).
   - *Heat* (from ERA5-Land daily statistics): the increase of the mean **daily maximum temperature** (0 to +2.0 °C) and of the share of **hot-humid days**, days with a heat index of 41 °C or more (0 to +25 percentage points), averaged 50/50. The heat index uses the daily maximum temperature and humidity from the dewpoint. If the daily data are not fully downloaded yet, the monthly mean 2 m temperature (0 to +1.5 °C) is used instead, and the log says which one was used.
   - Drought and heat are averaged 50/50.
2. **Exposure**: under-18 population density from WorldPop (log scale, 2nd–98th percentile bounds).
3. **Vulnerability**: UNICEF CCRR 2026 child vulnerability score (national), scaled with the fixed 0–10 index range.
4. **Score** = 1 + 4 × (0.60 × Hazard + 0.20 × Exposure + 0.20 × Vulnerability), classed as 1–1.8 Lowest, 1.8–2.6 Low, 2.6–3.4 Moderate, 3.4–4.2 High, above 4.2 Critical.

**Baseline:** 1991–2020 (WMO standard normal), using the same months as the evaluation period in every baseline year.

**Seasons** (ASMC): Inter-monsoon I (Apr–May), Southwest monsoon (Jun–Sep), Inter-monsoon II (Oct–Nov), Northeast monsoon (Dec–Mar, crossing the year boundary). Only the months evaluated so far are used, and seasons are weighted by their number of months.

## Outputs (in `outputs/`)

| File | Content |
|---|---|
| `Map1_Impact_Headline_<period>_Rev12.png` | Headline map of the score (pale yellow = lowest, orange = moderate, dark red = critical) |
| `Map2_Overall_PastEvents_PeakSeason_<period>_Rev12.png` | Panel A: the headline map again. Panel B: this year's score minus the average of past El Niño years (1997, 2015, 2023); red = worse than past events, blue = milder. Panel C: the season with the highest hazard in each cell. Each panel has a short explanation under it |
| `ElNino_Child_Impact_SEA_<period>_Rev12.tif` | Raster stack: score, class, hazard, drought, heat, exposure, vulnerability, past-events score and difference |
| `country_summary_<period>_Rev12.csv` | Children, mean score and children in High/Critical cells per country |
| `validation_checks_<period>_Rev12.csv` | Country scores for the two checks below |
| `run_log_<period>_Rev12.txt` | What was read, downloaded and calculated |

## Checks

- **Trend-adjusted heat:** the heat anomaly is repeated against each cell's warming trend (1991–2025), to see how much of the signal is long-term warming rather than this event.
- **Past El Niño years:** the same score for the average of 1997, 2015 and 2023 (Panel B).

## How to run

1. Put these in the project folder (or `data/`): the WorldPop under-18 raster (`global_t_Under_18_2026_CN_1km_R2025A_UA_v1.tif`) and `ccrr_2026.xlsx` (sheet *Vulnerability*).
2. Set your Copernicus CDS key in the environment variable `MYCDSAPI` (never in the script), then restart R.
3. Open the script and edit section 0 (project folder, evaluation period, weights). Run the whole script.
4. ERA5-Land monthly files are saved in `data/era5/`. Months already there are read from your local drive and never downloaded again (to force a new download, delete the file); missing baseline years are requested in blocks of up to 10 years. To update the analysis later, change `eval_period` (for example `c("2026-12", "2027-03")`) and run again.
5. **Daily heat data are downloaded gradually.** Each run requests at most `daily_max_requests` files (default 40; one file = one month of one variable), evaluation months first, then baseline years from the most recent backwards. Files already downloaded or processed (`data/era5_daily/`) are never requested again. Run the script again until the log says all months are ready. Until at least `daily_min_years` baseline years (default 25) are ready, the heat hazard uses the monthly mean temperature, so every run completes. Three failed requests in a row stop further requests for that run.
6. The maps are also shown in the RStudio Plots pane (use the arrows there to browse them).

Packages: `terra`, `sf`, `ggplot2`, `readxl`, `rnaturalearth`, `rnaturalearthdata`, `ecmwfr`.

## Settings you may want to change (section 0)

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

## Data

Copernicus ERA5-Land monthly means (2 m temperature, total precipitation); WorldPop under-18 population (2026, 1 km); UNICEF Children's Climate Risk Index (CCRR) 2026; Natural Earth boundaries.

## License

See the LICENSE file in the repository.
