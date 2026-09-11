# Pipeline

This page describes how data moves through the system, from raw input to trained model.

## Input data

Two sources feed the pipeline:

1. The Kaggle WeatherAUS dataset. It is the historical seed. It is downloaded once and stored in DVC.
2. Open-Meteo snapshots. They are added under `data/raw/incremental/` as JSON and CSV files.

## Pipeline steps

The steps below are defined in `dvc.yaml` and run in order.

### Step 1 — Merge raw data

Script: `weather_mlops.data.merge_raw`

Reads `data/raw/weatherAUS.csv` and `data/raw/incremental/`.
Writes `data/raw/weatherAUS_current.csv`.

### Step 2 — Dataset versioning

Script: `weather_mlops.data.versioning`

Reads `data/raw/weatherAUS_current.csv`.
Writes `data/metadata/weatherAUS.json` with the file size, MD5, and SHA256.

### Step 3 — Preprocess

Script: `weather_mlops.data.preprocess`

Reads the merged CSV. Drops rows with a missing `RainTomorrow`. Sorts by date. Removes `Date` from the model features. Maps `RainTomorrow` to 0 and 1.

Writes six files:

- `data/processed/X_train.csv`
- `data/processed/y_train.csv`
- `data/processed/X_validation.csv`
- `data/processed/y_validation.csv`
- `data/processed/X_test.csv`
- `data/processed/y_test.csv`

The split fractions come from `params.yaml`: train 0.7, validation 0.15, test 0.15.

### Step 4 — Train

Script: `weather_mlops.models.training`

Reads the train split. Trains an XGBoost classifier.

Writes:

- `models/rain_classifier.joblib` — the trained model.
- `reports/metrics/train.json` — training metrics.

The hyperparameters come from `params.yaml`:

- `n_estimators`: 250
- `max_depth`: 4
- `learning_rate`: 0.05
- `subsample`: 0.9
- `colsample_bytree`: 0.9

### Step 5 — Validation

Script: `weather_mlops.models.evaluation`

Reads the validation split and the trained model.
Writes `reports/metrics/validation.json`.

### Step 6 — Evaluation (test set)

Script: `weather_mlops.models.evaluation`

Reads the test split and the trained model.
Writes `reports/metrics/evaluation.json`.

### Step 7 — Predict one sample

Script: `weather_mlops.models.predict`

Reads `sample_prediction.json` and the trained model.
Writes `data/predictions/sample_prediction.json`.

## How to run a single step

Each step has a Makefile target:

```bash
make merge-raw
make preprocess
make train          # calls POST /train on the running API
make validate
make evaluate
make predict
```

`make repro` runs the full DVC DAG.
