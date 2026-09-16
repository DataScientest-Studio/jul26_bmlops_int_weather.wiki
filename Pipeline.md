# Pipeline

Daily runtime is Compose, not `dvc repro`. DVC stages still exist for publishing
pointer hashes (`make dvc-repro`). Training is never a container startup step.

## Runtime loop

```mermaid
flowchart TD
  up["make up"] --> ingest[ingestion job]
  ingest --> pre[preprocess job]
  pre --> api[API healthy]
  api --> nginx[Nginx]
  nginx --> train["make train / POST /train"]
  train --> val["make validate"]
  val --> cmp["make compare"]
  cmp --> eval["make evaluate"]
  nginx --> predict["POST /predict"]
```

`make pipeline` is `train → validate → compare → evaluate`.

## Data build

| Step | How | Writes |
| --- | --- | --- |
| Merge seed + Open-Meteo | ingestion job / `merge_raw` | `data/raw/weatherAUS_current.csv` |
| Version raw file | `version_raw` | `data/metadata/weatherAUS.json` |
| Splits | preprocess job | `data/processed/X_*.csv`, `y_*.csv`, `manifest.json` |
| Catalog | `make register-dataset` | Storage snapshot + `dataset_versions` |

Split is chronological: 70% train / 15% validation / 15% test (`params.yaml`).

## Train / serve

| Step | How | Writes |
| --- | --- | --- |
| Train | `POST /train` (`src/weather_mlops/models/training.py`) | `models/rain_classifier.joblib`, train metrics, MLflow candidate |
| Validate | `src/weather_mlops/models/evaluation.py` | `reports/metrics/validation.json` |
| Promote | `src/weather_mlops/models/comparison.py` | alias `champion`, `best_model.joblib` |
| Evaluate | same evaluation module, test split | `reports/metrics/evaluation.json` |
| Predict | API or `scripts/predict_via_api.py` | JSON through Nginx |

Host DVC `predict_sample` still exists for pointer publishing. Live predict goes
through Nginx, not that stage.

## Makefile

| You want | Command |
| --- | --- |
| Ingest + preprocess + API + Nginx + MLflow | `make up` |
| API + Nginx (data already there) | `make api` |
| Retrain + promote + test metrics | `make pipeline` |
| Restore blobs | `make dvc-config && make dvc-pull` |
| Tests including live TLS/429 | `make test` |
| Scheduled daily DAG | `make airflow-up` then unpause `weather_pipeline` — see [Airflow](Airflow) |

The DAG runs the same five stages (`ingestion → preprocessing → training →
evaluation → compare`) on a daily cron (`0 22 * * *`) inside Docker containers.

## Known caveat: Open-Meteo timeout

`open_meteo.py:72` defaults `timeout_seconds=30`. The archive endpoint can take
close to a minute; intermittent `ReadTimeout`. The DAG retries 3× with a
1-minute delay. Raise the default.
