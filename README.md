# NightClear
CS 441 final project: predicting clear stargazing nights at Middle Fork form midday weather data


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
- paired_bootstrap_comparison.csv, era5_vs_airport.csv

Figures
- class_distribution.png, precision_recall_curves.png, confusion_logistic.png, confusion_rf.png, feature_importance.png
- figure_1_precision_recall_curves_2025.png, figure_2_confusion_matrices_2025.png
