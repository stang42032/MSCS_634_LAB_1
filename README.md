# MSCS 634 - Lab 1: Data Collection, Visualization, Preprocessing, and Statistical Analysis

**Name:** Shuyang Tang
**Course:** MSCS 634 - Advanced Data Mining

## Purpose

This lab walks a real-world dataset through the complete data preparation pipeline that precedes
any data mining task: collection and loading, exploratory visualization, preprocessing (missing
values, outliers, reduction, scaling/discretization), and statistical profiling.

**Dataset:** Seattle Weather - 1,461 daily observations (2012-2015) with precipitation (mm),
max/min temperature (deg C), wind speed (m/s), and a categorical weather label. Sourced from the
public [vega-datasets](https://github.com/vega/vega-datasets) repository. Weather data was chosen
from the assignment's recommended categories because it mixes continuous, time-series, and
categorical variables - letting every required technique be demonstrated meaningfully.

## Repository Contents

| File / folder | Description |
|---|---|
| `MSCS_634_Lab_1.ipynb` | The complete, executed notebook (all outputs embedded) |
| `seattle-weather.csv` | The raw dataset used |
| `screenshots/` | All 15 required screenshots, generated directly by the notebook run |
| `README.md` | This file |

## Key Insights

**From the visualizations:**
- The line plot of monthly average max temperature shows strong, highly regular annual
  seasonality (peaks ~25 deg C in July-August, troughs ~7-8 deg C in winter) with nearly identical
  cycles across all four years - seasonality dominates any trend at this time scale.
- The box plot by weather type shows sunny days have the highest median max temperature but also
  the widest spread (clear skies occur in summer heat and winter cold snaps), while snow days
  cluster tightly at 2-6 deg C.
- The bar chart reveals rain (641 days) and sun (640 days) are nearly tied as the most common
  labels, and snow is rare (26 days) - a heavily imbalanced class distribution.

**From the statistics:**
- Precipitation is strongly right-skewed: mode and median are both 0.0 while the mean (~2.9 mm)
  is pulled up by a minority of very wet days. Max temperature is roughly symmetric
  (mean ~ median ~ 16 deg C).
- The IQR rule on wind speed (bounds computed as Q1 - 1.5*IQR and Q3 + 1.5*IQR) flagged a small
  number of extreme wind days, which were removed.
- Correlation analysis shows precipitation and max temperature are moderately negatively
  correlated (~ -0.40): rainy Seattle days tend to be cooler days. Wind correlates weakly
  positively with precipitation, consistent with storm systems.

## Challenges and Decisions

- **Injected missingness:** the source dataset ships with no missing values, so ~3% of three
  columns were randomly masked (fixed seed 634, fully reproducible) purely to demonstrate the
  required detection and repair techniques. Three different repair strategies were then applied
  deliberately: mean replacement for the roughly symmetric `temp_max`, mode replacement for the
  categorical `weather`, and forward fill for `precipitation` since it is a time series where
  the previous day's value is a sensible estimate.
- **Choice of outlier column:** `wind` was used for IQR outlier removal rather than
  `precipitation`, because precipitation's zero-inflated, right-skewed distribution makes the
  IQR rule flag every rainy day as an "outlier" - a good example of why outlier methods must
  match the distribution.
- **Dimension elimination:** `temp_min` was dropped because it correlates ~0.88 with `temp_max`,
  making it largely redundant for analyses centered on daily maximums.
- **Screenshot generation:** a small helper saves every required table output as a PNG into
  `screenshots/` during the notebook run itself, so screenshots always match the executed code
  exactly.

## How to Reproduce

```bash
pip install pandas numpy matplotlib jupyter
jupyter nbconvert --to notebook --execute --inplace MSCS_634_Lab_1.ipynb
```

All random operations use fixed seeds, so re-running reproduces identical results.
