# Model

XGBoost classifier. Training: `src/weather_mlops/models/training.py`.

Preprocessing: scikit-learn `ColumnTransformer`, in
`src/weather_mlops/data/preprocess.py`.

- Number columns: fill missing with the median, then scale (`StandardScaler`).
- Text columns (`Location`, wind directions, `RainToday`): fill missing with
  the most common value, then one-hot encode.

Rain days are rare, so training sets `scale_pos_weight` = dry days / rain days.
This helps recall reach the 0.75 guardrail.

## Hyperparameters

Defaults for `POST /train`, from `params.yaml` (`model:`). The champion may use
other values: `make baseline` picks them by random search. Check the champion
run in MLflow for its real params.

| Parameter | Value |
| --- | --- |
| `n_estimators` | 250 |
| `max_depth` | 4 |
| `learning_rate` | 0.05 |
| `subsample` | 0.9 |
| `colsample_bytree` | 0.9 |
| `random_state` | 42 (`config/settings.py`) |

## Split

Chronological by whole dates, rolling windows from `params.yaml`. Test is the most recent period.

| Split | Window |
| --- | --- |
| Train | up to 1825 days before validation |
| Validation | 90 days |
| Test | newest 90 days |

## Historical metrics (old 70 / 15 / 15 split)

These come from the earlier fractional split, not the current champion. For
the champion's numbers, open its run in MLflow.

| Metric | Train | Validation | Test |
| --- | --- | --- | --- |
| Rows | 99,569 | 21,336 | 21,337 |
| Accuracy | 0.8100 | 0.8201 | 0.7896 |
| Precision | 0.5549 | 0.5433 | 0.5405 |
| Recall | 0.7990 | 0.7336 | 0.7706 |
| F1 | 0.6549 | 0.6243 | 0.6354 |
| ROC-AUC | 0.8922 | 0.8756 | 0.8660 |

How a model gets promoted: [Model registry](Model-registry#promotion-rule).

## Retrain

```bash
make train
make train TRAIN_PARAMS='{"n_estimators": 400, "max_depth": 6}'
```

`make train` starts the API if needed, then calls `POST /train` through Nginx.
