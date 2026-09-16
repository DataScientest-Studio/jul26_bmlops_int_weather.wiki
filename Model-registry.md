# Model registry

Models are versioned in **MLflow**, not in Postgres. The serving name is
`weather-rainfall-classifier`. The production pointer is the alias **`champion`**.
Promotion happens via `make compare`, or daily at 22:00 UTC by the
[Airflow](Airflow) DAG.

`public.model_versions` exists in schema.sql for later. Nothing writes it yet.

## Lifecycle

```mermaid
flowchart TD
  train["POST /train"] --> joblib["models/rain_classifier.joblib"]
  train --> run["MLflow run + register candidate"]
  run --> artifacts["s3://weather-mlops-mlflow"]
  joblib --> validate["make validate"]
  validate --> compare["make compare"]
  compare -->|recall >= 0.75 and better validation ROC-AUC| alias["alias champion"]
  alias --> copy["copy to best_model.joblib"]
  alias --> api["API load models:/...@champion"]
```

| Step | Command / call | What it writes |
| --- | --- | --- |
| Train | `make train` → `POST /train` | local joblib, `reports/metrics/train.json`, MLflow run |
| Register | `src/weather_mlops/models/tracking.py` | sklearn flavor + joblib + `lineage.json` (sha256, git commit) |
| Validate | `make validate` | `reports/metrics/validation.json` bound to model/dataset/run hashes |
| Promote | `make compare` | moves alias `champion`; copies `best_model.joblib` |
| Evaluate | `make evaluate` | held-out test metrics (the 0.866 bar) |
| Serve | `predict.py` `load_model()` | registry first, then `best_model.joblib`, then `rain_classifier.joblib` |

## Promotion rule

`make compare` uses **validation** metrics:

1. `validation_recall` ≥ 0.75, always.
2. First candidate with that recall becomes `champion`.
3. Later candidates replace `champion` only if they beat the current
   `validation_roc_auc` **and** keep recall ≥ 0.75.

Test-set 0.866 is the published bar from `make evaluate`. It is not the live
alias gate.

## What the API returns

`GET /health` and `POST /predict` include a `model` object: alias + version.
`/health` does not wait on the registry (Docker healthcheck). Cache key is the
champion version, so a new alias reload happens on the next request.

## Code

| Concern | File |
| --- | --- |
| Log + register | `src/weather_mlops/models/tracking.py` |
| Alias move | `src/weather_mlops/models/comparison.py` |
| Load champion | `src/weather_mlops/models/predict.py` |
| Names / thresholds | `src/weather_mlops/config/settings.py` (`mlflow_*`) |
