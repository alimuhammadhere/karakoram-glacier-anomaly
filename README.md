# Why Are Karakoram Glaciers So Unpredictable?

**Question:** Why do some Karakoram glaciers advance or surge while nearby glaciers retreat, unlike the steady melt seen in most of the Himalaya?

## Why this matters

The Karakoram anomaly is the observation that many Karakoram glaciers stayed stable or gained mass in the early 2000s while Himalayan glaciers thinned. Debris cover insulates ice, winter westerly snowfall feeds accumulation, and surge-type glaciers periodically rush forward regardless of climate. This project models terminus change for three glacier types to show why a single regional average hides opposite behaviours.

## Method

Monthly terminus-change series are simulated for a clean-ice, a debris-covered, and a surge-type glacier. The analysis compares mean change, variability, and correlation with winter snowfall, then flags surge-like spikes above two standard deviations.

## Data

`data/sample_data.csv` contains 36 months of **illustrative sample data**,
generated to demonstrate the method with realistic seasonal patterns. It is
not measured data and must not be quoted as a real finding.

To make this a real study, replace the sample with: NSIDC glacier inventories, Hugonnet et al. (2021) mass-balance data, and Sentinel-2 imagery.

## Run it

```bash
python3 src/analysis.py
python3 -m pytest tests/ -q   # optional, if pytest is installed
```

Outputs are written to `results/summary.md` and `results/chart.svg`.
No third-party packages are required; the analysis uses only the Python
standard library.

## Limitations

Illustrative data only. Real work needs satellite terminus mapping (Landsat/Sentinel), DEM differencing for mass balance, and debris-thickness surveys. Surge timing is not predictable from snowfall alone.

## Author

Ali Muhammad, BSc Computer Science student at SZABIST University, Islamabad.
Part of a series of small real-world data projects about Pakistan.
