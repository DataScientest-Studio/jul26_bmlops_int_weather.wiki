# Model

XGBoost classifier. Training: `src/weather_mlops/models/training.py`.

Pipeline: scikit-learn `ColumnTransformer` — median impute for numerics;
most-frequent + `OneHotEncoder` for `Location`.

## Hyperparameters

Source: `params.yaml`.

| Parameter | Value |
| --- | --- |
| `n_estimators` | 250 |
| `max_depth` | 4 |
| `learning_rate` | 0.05 |
| `subsample` | 0.9 |
| `colsample_bytree` | 0.9 |
| `RANDOM_STATE` | 42 |

## Split

Chronological. Test is the most recent period.

| Split | Fraction |
| --- | --- |
| Train | 0.70 |
| Validation | 0.15 |
| Test | 0.15 |

## Current metrics

Source: `reports/metrics/*.json` (published baseline).

### Training set

| Metric | Value |
| --- | --- |
| Rows | 99,569 |
| Accuracy | 0.8100 |
| Precision | 0.5549 |
| Recall | 0.7990 |
| F1 | 0.6549 |
| ROC-AUC | 0.8922 |

### Validation set

| Metric | Value |
| --- | --- |
| Rows | 21,336 |
| Accuracy | 0.8201 |
| Precision | 0.5433 |
| Recall | 0.7336 |
| F1 | 0.6243 |
| ROC-AUC | 0.8756 |

### Test set

| Metric | Value |
| --- | --- |
| Rows | 21,337 |
| Accuracy | 0.7896 |
| Precision | 0.5405 |
| Recall | 0.7706 |
| F1 | 0.6354 |
| ROC-AUC | 0.8660 |

Promotion uses validation ROC-AUC with recall ≥ 0.75. Test 0.866 is the published
bar, not the live alias gate. See [Model registry](Model-registry).

## Retrain

```bash
make api
make train
```

Or:

```bash
make train TRAIN_PARAMS='{"n_estimators": 400, "max_depth": 6}'
```

Calls go to Nginx (`https://127.0.0.1/train`), not `:8000`.
