# Forecasts

Models retrained 2026-12-19 18:10 (Sri Lanka time) by the weekly forecast workflow. Forecasts are in [`data/forecasts_weather.csv`](data/forecasts_weather.csv) and [`data/forecasts_dengue.csv`](data/forecasts_dengue.csv).

Each model is scored on recent data it was **not** trained on and compared with two baselines: *persistence* (tomorrow = today) and *climatology* (the usual value for that city and month). **Skill** is the error reduction against the better baseline; negative skill means the model is worse than the baseline.

## Weather (26 cities)

Trained on 66,144 city-days (2020-01-01 to 2026-12-18); tested on 2025-12-19 to 2026-12-18.

| Target | Days ahead | Model MAE | Persistence MAE | Climatology MAE | Skill |
|---|---:|---:|---:|---:|---:|
| Max temperature (°C) | 1 | 0.83 | 0.91 | 1.36 | +9% |
| Max temperature (°C) | 2 | 0.97 | 1.10 | 1.36 | +12% |
| Min temperature (°C) | 1 | 0.54 | 0.60 | 0.85 | +10% |
| Min temperature (°C) | 2 | 0.65 | 0.75 | 0.85 | +14% |
| Rainfall (mm) | 1 | 4.40 | 4.87 | 5.30 | +10% |
| Rainfall (mm) | 2 | 5.00 | 6.02 | 5.30 | +6% |

## Dengue (26 districts, next week's cases)

Trained on 1,196 district-weeks (46 weeks); tested on 2026-W41, 2026-W42, 2026-W43, 2026-W44, 2026-W45, 2026-W46. The model predicts the week-on-week growth rate. Few weeks of history exist so far, so it is experimental: published forecasts use the model only while it beats *persistence* (next week = this week) on held-out weeks. **Currently publishing: persistence.**

| Target | Model MAE | Persistence MAE | Skill |
|---|---:|---:|---:|
| Cases next week (per district) | 17.5 | 14.2 | -23% |

## Live accuracy (published forecasts, last 30 days)

| Target | Days ahead | Forecasts | MAE |
|---|---:|---:|---:|
| Max temperature (°C) | 1 | 752 | 0.89 |
| Min temperature (°C) | 1 | 752 | 0.52 |
| Rainfall (mm) | 1 | 752 | 7.28 |
| Max temperature (°C) | 2 | 778 | 1.12 |
| Min temperature (°C) | 2 | 778 | 0.62 |
| Rainfall (mm) | 2 | 778 | 9.56 |

MAE = mean absolute error, in the target's units (°C, mm, cases).
