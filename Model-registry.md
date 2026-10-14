# Model registry

Models are versioned in **MLflow**, not in Postgres. The serving name is
`weather-rainfall-classifier`. The production pointer is the alias **`champion`**.
Promotion happens with `make compare`, or automatically in the
[Airflow](Airflow) `weather_retrain` DAG (started by the Grafana alert).

**The registry is per machine.** MLflow keeps it in SQLite under
`./mlflow-data/` (git-ignored, not in DVC). A fresh clone has no `@champion`,
so the first `make compare` / `make pipeline` promotes your candidate **and**
writes `stage=champion` to the shared Postgres `model_versions`.

**Airflow promotions do not update Postgres.** The DAG's `compare` task gets no
`SUPABASE_*` env, so `@champion` moves in MLflow but `model_versions` keeps the
old champion. Fix the mirror afterwards with `make reconcile-model-catalog`. Only the
release owner should promote; everyone else uses `make api` / `make predict`.

`public.model_versions` mirrors releases in Postgres (catalog: training snapshot, stage `candidate` / `champion` / `previous`); MLflow stays the source of truth for the alias.

## What a training run records

Experiment `weather-rainfall-classifier`, one run per training.

| Logged | Content |
| --- | --- |
| Params | `n_estimators`, `max_depth`, `learning_rate`, `subsample`, `colsample_bytree`, `random_state`, `train_rows`, `scale_pos_weight`, `negative_count`, `positive_count` |
| Metrics at training | `train_accuracy`, `train_precision`, `train_recall`, `train_f1`, `train_roc_auc` |
| Metrics added by `make compare` | `validation_*`, `candidate_recall`, `candidate_roc_auc` |
| Tags | `stage`, `dataset_sha256`, `parent_sha256`, `git_commit`, `preprocessing_version` |
| Artifacts | `model/`, `joblib/rain_classifier.joblib`, `dataset/manifest.json`, `lineage/release.json`, `metrics/train.json` |
| Added by `make validate` / `make evaluate` | `metrics/validation.json`, `metrics/evaluation.json`. Test metrics stay a file, never a run metric |

The run registers a new version of the model, tags it with dataset_sha256 and git_commit, and moves @candidate to it. lineage/release.json connects run, version, model hash, dataset hash and commit together.

## First champion

`make baseline` bootstraps the empty alias once: random search (12 draws,
`params.yaml` `baseline.search`) on a frozen Kaggle validation window, refit on
all Kaggle rows, evaluate on the untouched test window, then
`promote_baseline_champion` sets `@champion`. Later candidates go through
`make compare`.

To start over before a new baseline, `scripts/reset_prebaseline.py` archives
and clears model lineage: MLflow runs, catalog tables (`predictions`,
`drift_reports`, `model_versions`, `dataset_versions`, `ingestion_batches`) and
local model, metric and derived data files. Kaggle data and
`weather_observations` stay. Always pass `--backup-dir`.
Run with `--dry-run` first; the real run also needs
`--confirm RESET_PREBASELINE_EXPERIMENTS`.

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
| Register | `src/weather_mlops/models/tracking.py` | sklearn flavor + joblib + `lineage/release.json` + `dataset/manifest.json` (sha256, git commit) |
| Validate | `make validate` | `reports/metrics/validation.json` bound to model/dataset/run hashes |
| Promote | `make compare` | moves alias `champion`; copies `best_model.joblib` |
| Evaluate | `make evaluate` | test metrics of the **latest candidate** (`rain_classifier.joblib`), even if compare rejected it |
| Serve | `predict.py` `load_model()` | registry first, then `best_model.joblib`, then `rain_classifier.joblib` |

## Promotion rule

`make compare` uses **validation** metrics:

1. `validation_recall` ≥ 0.75, always.
2. First candidate with that recall becomes `champion`.
3. Later candidates replace `champion` only if they beat the current
   `validation_roc_auc` **and** keep recall ≥ 0.75.
4. If the champion run has no `validation_roc_auc`, compare stops with an
   error. It never treats a missing score as 0.

Test metrics from `make evaluate` are a report, not the promotion gate.

## What the API returns

`GET /health` and `POST /predict` include a `model` object: alias + version.
`/health` answers without asking MLflow, so the Docker healthcheck stays fast.
The API caches the model by champion version: after a promotion, the next
request loads the new model.

## DVC copy

DVC tracks only the served model, `models/best_model.joblib.dvc`. Candidates
(`rain_classifier.joblib`) stay local and in MLflow.

## Code

| Concern | File |
| --- | --- |
| Log + register | `src/weather_mlops/models/tracking.py` |
| Release check | `src/weather_mlops/models/release.py` |
| Alias move | `src/weather_mlops/models/comparison.py` |
| Validation / test reports | `src/weather_mlops/models/evaluation.py` |
| Baseline runs | `src/weather_mlops/models/baseline.py` |
| Load champion | `src/weather_mlops/models/predict.py` |
| Names / thresholds | `src/weather_mlops/config/settings.py` (`mlflow_*`) |