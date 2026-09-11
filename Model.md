# Model

This page describes the model and the numbers we measured.

## Model type

XGBoost classifier. The training script is `src/weather_mlops/models/training.py`.

The training pipeline uses a scikit-learn `ColumnTransformer` with:

- A `SimpleImputer` with `strategy="median"` for numeric features.
- A `SimpleImputer` with `strategy="most_frequent"` followed by a `OneHotEncoder` for the categorical `Location` column.

## Hyperparameters

Source: `params.yaml`.

| Parameter | Value |
|---|---|
| `n_estimators` | 250 |
| `max_depth` | 4 |
| `learning_rate` | 0.05 |
| `subsample` | 0.9 |
| `colsample_bytree` | 0.9 |
| `RANDOM_STATE` | 42 |

## Train / validation / test split

Source: `params.yaml`.

| Split | Fraction |
|---|---|
| Train | 0.70 |
| Validation | 0.15 |
| Test | 0.15 |

The split is chronological. The test split is the most recent period.

## Current metrics

Source: `reports/metrics/*.json`.

### Training set

| Metric | Value |
|---|---|
| Rows | 99,569 |
| Accuracy | 0.8100 |
| Precision | 0.5549 |
| Recall | 0.7990 |
| F1 | 0.6549 |
| ROC-AUC | 0.8922 |

### Validation set

| Metric | Value |
|---|---|
| Rows | 21,336 |
| Accuracy | 0.8201 |
| Precision | 0.5433 |
| Recall | 0.7336 |
| F1 | 0.6243 |
| ROC-AUC | 0.8756 |

### Test set

| Metric | Value |
|---|---|
| Rows | 21,337 |
| Accuracy | 0.7896 |
| Precision | 0.5405 |
| Recall | 0.7706 |
| F1 | 0.6354 |
| ROC-AUC | 0.8660 |

## How to retrain

With the API running on port 8000:

```bash
make train
```

Or with custom hyperparameters:

```bash
make train TRAIN_PARAMS='{"n_estimators": 400, "max_depth": 6}'
```

The API also accepts the call directly:

```bash
curl -X POST http://localhost:8000/train \
  -H "Content-Type: application/json" \
  -d '{}'
```
