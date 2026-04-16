# Cyprus Weather and Electricity Prices Dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.19615330.svg)](https://doi.org/10.5281/zenodo.19615330)

**An open dataset of weather observations for Limassol, Cyprus, joined with
30-minute Cyprus day-ahead electricity market clearing prices.**

Published by the [SEMDR Project](https://semdrcy.replit.app) as an open
science output to support research and development in energy systems,
building optimization, weather forecasting, and electricity market
analysis in Cyprus and the broader Mediterranean region.

**Licence:** [MIT](LICENSE) for code · [CC BY 4.0](DATA_LICENSE) for data

---

## What's in this dataset

Three CSV files live under [`data/`](data/):

| File | Rows | Description |
| --- | --- | --- |
| [`weather_raw.csv`](data/weather_raw.csv) | ~9,700 | Weather observations at native cadence (approx. every 5–15 min) |
| [`prices_30min.csv`](data/prices_30min.csv) | ~5,000 | Cyprus day-ahead market clearing prices at 30-minute resolution |
| [`weather_prices_joined.csv`](data/weather_prices_joined.csv) | ~9,700 | Weather observations with the 30-minute market price for their window joined |

**Coverage window:** 1 January 2026 – mid April 2026 (dataset may be refreshed periodically).

**Location:** Limassol, Cyprus (single station).

---

## Quick start

```python
import pandas as pd

# Load the joined dataset
df = pd.read_csv("data/weather_prices_joined.csv", parse_dates=["timestamp"])
print(df.head())
print(df.columns.tolist())
```

You will need `pandas` only. No credentials, no network, no API keys.

A minimal `load_dataset.py` example is included under [`loader/`](loader/)
if you prefer a copy-paste starting point.

---

## Data dictionary

### `weather_raw.csv` and `weather_prices_joined.csv`

| Column | Type | Description |
| --- | --- | --- |
| `timestamp` | datetime (UTC) | Observation time |
| `weather_text` | string | Short human-readable weather phrase (`sunny`, `mostly cloudy`, etc.) |
| `has_precipitation` | bool | True if any precipitation is being observed |
| `precipitation_type` | string | `rain`, `snow`, `ice` or `None` |
| `is_daytime` | bool | True if the observation is during local daylight |
| `temp_c` | float | Ambient dry-bulb air temperature (°C) |
| `realfeel_temp_c` | float | RealFeel® temperature (°C) |
| `apparent_temp_c` | float | Apparent temperature incorporating wind and humidity (°C) |
| `relative_humidity` | int | Relative humidity (%) |
| `dewpoint_c` | float | Dew-point temperature (°C) |
| `wind_direction_degrees` | int | Wind direction in degrees (meteorological convention) |
| `wind_direction_localized` | string | Cardinal direction (`n`, `nne`, `ne`, ...) |
| `wind_speed_kmh` | float | Wind speed (km/h) |
| `wind_gust_kmh` | float | Peak wind gust (km/h) |
| `uv_index` | int | UV index (0 = none, 11+ = extreme) |
| `uv_index_text` | string | Categorical UV level (`low`, `moderate`, ...) |
| `cloud_cover_perc` | int | Cloud cover percentage (0–100) |
| `cloud_ceiling_m` | float | Cloud ceiling altitude in metres |
| `pressure_mb` | float | Atmospheric pressure at sea level (millibar / hPa) |
| `wetbulb_temp_c` | float | Wet-bulb temperature (°C) |

The `weather_prices_joined.csv` file additionally contains:

| Column | Type | Description |
| --- | --- | --- |
| `price_period_start` | datetime (UTC) | Start of the 30-minute market window |
| `price_period_end` | datetime (UTC) | End of the 30-minute market window |
| `price_eur_per_mwh` | float | Day-ahead market clearing price for that window (EUR/MWh) |
| `total_sales_mwh` | float | Total energy sold into the market during that window (MWh) |
| `total_purchase_mwh` | float | Total energy purchased during that window (MWh) |

### `prices_30min.csv`

One row per 30-minute market window.

| Column | Type | Description |
| --- | --- | --- |
| `period_start` | datetime (UTC) | Start of the 30-minute window |
| `period_end` | datetime (UTC) | End of the 30-minute window |
| `price_eur_per_mwh` | float | Market clearing price (EUR/MWh) |
| `total_sales_mwh` | float | Total energy sold into the market during that window (MWh) |
| `total_purchase_mwh` | float | Total energy purchased during that window (MWh) |
| `n_categories` | int | Number of energy categories that reported for this window |

---

## Data sources

* **Weather.** Weather observations for a single Limassol station, posted
  at the provider's native cadence (typically every 5–15 minutes). No
  interpolation or smoothing is applied — raw observations are exported
  as-is.
* **Prices.** Cyprus day-ahead market clearing prices as published by the
  Transmission System Operator of Cyprus (TSOC). Each 30-minute window
  has a single clearing price. Volumes are aggregated across all reported
  categories into a single total per window.
* **Join logic.** Each weather observation is matched to the most recent
  price window whose `period_start` ≤ the observation timestamp, using
  `pandas.merge_asof` with a 30-minute tolerance.

All data in this repository is derived from publicly available sources.
No commercially sensitive or proprietary information is included.

---

## How to cite

> SEMDR Project. *Cyprus Weather and Electricity Prices Dataset.* DOI: 10.5281/zenodo.19615330
> https://github.com/semdr-project/cyprus-weather-electricity-prices

---

## Related SEMDR open science outputs

| ID | Repository | Description |
| --- | --- | --- |
| OS-1 | [cyprus-energy-market-prices-forecaster](https://github.com/semdr-project/cyprus-energy-market-prices-forecaster) | Cyprus day-ahead electricity price forecasting tools |
| **OS-2** | **This repository** | Combined weather and electricity price dataset |
| OS-3 | [limassol-hotel-hvac-energyplus-dataset](https://github.com/semdr-project/limassol-hotel-hvac-energyplus-dataset) | Mediterranean hotel HVAC EnergyPlus simulation baselines |

See the [SEMDR Open Science landing page](https://github.com/semdr-project/semdr-open-science) for the full inventory.

---

## Acknowledgement

This work was carried out as part of the SEMDR project (Smart Energy Management & Demand Response Capabilities for Sustainable Industry, COM-CONCEPT-ENERGY/0624/0160), implemented within the framework of the Cyprus Recovery and Resilience Plan "Cyprus tomorrow" with funding from the European Union — NextGenerationEU, through the Research and Innovation Foundation.
