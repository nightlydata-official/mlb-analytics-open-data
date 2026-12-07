
# MLB Analytics Open Data (Dugout Nightly)

Weekly MLB batting and pitching with expected stats, pitch arsenals, games, ballparks and run value models. Updated every week from the live data on [dugoutnightly.com](https://dugoutnightly.com/data-license?utm_source=github).

Last update: **2026-12-07** · 12 tables · License: **CC BY 4.0**

## Quick start

Python with pandas, reading straight from GitHub:

```python
import pandas as pd
base = "https://raw.githubusercontent.com/nightlydata-official/mlb-analytics-open-data/main/data/"
df = pd.read_csv(base + "teams.csv")
```

Hugging Face `datasets` (each table is a config):

```python
from datasets import load_dataset
ds = load_dataset("nightlydata/mlb-analytics-open-data", "teams")
```

## Where to get it

- GitHub: https://github.com/nightlydata-official/mlb-analytics-open-data
- Hugging Face: https://huggingface.co/datasets/nightlydata/mlb-analytics-open-data
- Kaggle: https://www.kaggle.com/datasets/nightlydata/mlb-analytics-open-data
- Zenodo (monthly versions with a DOI): https://doi.org/10.5281/zenodo.24930467
- Live JSON API: https://dugoutnightly.com/api/open
- Column types and descriptions: `datapackage.json`

## Tables

### teams
Team season metrics: record, runs, Pythagorean and expected wins, luck, batting (wOBA, xwOBA, wRC+, barrel %) and pitching (ERA, FIP, K %, xwOBA allowed, velocity).

- `data/teams.csv` (30 rows, 29 columns)

Live JSON: https://dugoutnightly.com/api/open?part=teams

### batting
Batter season lines (25+ plate appearances) with wOBA, expected batting average (xBA), expected wOBA (xwOBA), wRC+, RE24, WPA, exit velocity and swing decisions.

- `data/batting.csv` (592 rows, 37 columns)

Live JSON: https://dugoutnightly.com/api/open?part=batting

### pitching
Pitcher season lines (25+ batters faced) with ERA, FIP, K %, BB %, wOBA and xwOBA allowed, RE24, WPA, velocity, whiff % and CSW %.

- `data/pitching.csv` (731 rows, 33 columns)

Live JSON: https://dugoutnightly.com/api/open?part=pitching

### pitch-arsenal
Every pitcher's arsenal (25+ pitches of a type): usage overall and by batter hand, velocity, spin, induced vertical break, horizontal break, extension, whiff %, chase %, CSW %, xwOBA.

- `data/pitch-arsenal.csv` (3083 rows, 18 columns)

Live JSON: https://dugoutnightly.com/api/open?part=pitch-arsenal

### games
Every finished game of the season: date, teams, score, innings, hits, errors, ballpark, attendance and duration.

- `data/games.csv` (2469 rows, 16 columns)

Live JSON: https://dugoutnightly.com/api/open?part=games

### ballparks
Every MLB ballpark: location, elevation, roof, surface, capacity, orientation and outfield wall distances.

- `data/ballparks.csv` (30 rows, 19 columns)

Live JSON: https://dugoutnightly.com/api/open?part=ballparks

### run-expectancy
Run expectancy: expected runs for the rest of the inning in each of the 24 base-out states, with sample sizes.

- `data/run-expectancy.csv` (24 rows, 5 columns)

Live JSON: https://dugoutnightly.com/api/open?part=run-expectancy

### linear-weights
Linear weights: run value of each batting event and the wOBA weights and scale.

- `data/linear-weights.csv` (7 rows, 6 columns)

Live JSON: https://dugoutnightly.com/api/open?part=linear-weights

### xstats-model
Expected-stats model: expected batting average and wOBA by exit velocity and launch angle.

- `data/xstats-model-grid.csv` (9180 rows, 4 columns)
- `data/xstats-model-calibration.csv` (10 rows, 4 columns)

Live JSON: https://dugoutnightly.com/api/open?part=xstats-model

### win-expectancy
Win expectancy by inning, half, outs, base state and score difference.

- `data/win-expectancy-table.csv` (10080 rows, 6 columns)
- `data/win-expectancy-calibration.csv` (10 rows, 4 columns)

Live JSON: https://dugoutnightly.com/api/open?part=win-expectancy

## How to cite
DOI: [10.5281/zenodo.24930467](https://doi.org/10.5281/zenodo.24930467) (Zenodo, always resolves to the latest version)


> Source: Dugout Nightly, dugoutnightly.com (CC BY 4.0)

You are free to use, share and adapt the data, including commercially, as long as you credit Dugout Nightly with a link to https://dugoutnightly.com.
Full terms: https://dugoutnightly.com/data-license

```bibtex
@dataset{mlb_analytics_open_data,
  title     = {MLB Analytics Open Data (Dugout Nightly)},
  author    = {Dugout Nightly},
  year      = {2026},
  publisher = {Zenodo},
  url       = {https://dugoutnightly.com/data-license},
  doi       = {10.5281/zenodo.24930467}
}
```

## Notes

- Metrics are computed by Dugout Nightly from public game data; definitions and methods are on https://dugoutnightly.com/methodology.
- Nested values are flattened to `parent.child` columns; lists are stored as JSON strings.
- Team and league names are used only to identify the teams; this dataset is independent and not affiliated with any league or team.
