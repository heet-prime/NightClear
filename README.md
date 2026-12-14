# NightClear

CS 441 Applied Machine Learning, Fall 2026
Heet Patel (heetp2) and Xinyi (Suri) Wang (xinyi40)

Predicts by 1 PM whether tonight (9–11 PM) will be clear enough for stargazing at Middle Fork River Forest Preserve, using midday weather from Rantoul Airport (TIP).

## Data
- Features: IEM ASOS hourly observations, Rantoul Airport (TIP), 2015–2025
- Labels: ERA5 total cloud cover via the Open-Meteo Historical Weather API

Note: tip_raw_2015_2025.csv (49 MB) is too large to include.
Download it from the IEM ASOS site: station TIP (Rantoul), 2015-01-01 to 2025-12-31, all variables, timezone America/Chicago, then save it as tip_raw_2015_2025.csv in this folder.

## How to run
Run the notebooks in this order:
1. data_clean.ipynb → builds features.csv
2. label.ipynb → builds labels.csv
3. NightClear_full_final.ipynb → baselines, models, results, and analysis

All CSVs needed by NightClear_full_final.ipynb are included, so it can be run directly.

## Environment
Python 3.13.5. Install packages with:
pip install -r requirements.txt

## Files
Notebooks
- data_clean.ipynb: builds daily features from raw airport data
- label.ipynb: builds Good/Bad night labels from ERA5
- NightClear_full_final.ipynb: baselines, models, results, and analysis

Data
- era5_raw_2015_2025.csv: raw ERA5 cloud cover from Open-Meteo
- features.csv: 14 daily midday features
- labels.csv: nightly Good/Bad labels
- dataset.csv, nightclear_dataset.csv: features and labels joined
- dataset_summary.csv: dataset statistics

Results
- model_settings.csv, model_metrics.csv, train_val_metrics.csv
- test_predictions.csv: 2025 test predictions
- feature_importance.csv, ablation_val.csv, precision_operating_point.csv
- paired_bootstrap_comparison.csv, era5_vs_airport.csv, seasonal_metrics.csv

Figures
- class_distribution.png, precision_recall_curves.png
- confusion_logistic.png, confusion_rf.png
- feature_importance.png, rf_seasonal_metrics.png
- figure_1_precision_recall_curves_2025.png, figure_2_confusion_matrices_2025.png
