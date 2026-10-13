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
| Fill gap after Kaggle seed | `make backfill-open-meteo` (once, resumable, 90-day chunks) | `data/raw/incremental/` |
| Merge seed + Open-Meteo | ingestion job / `merge_raw` | `data/raw/weatherAUS_current.csv` |
| Version raw file | `version_raw` | `data/metadata/weatherAUS.json` |
| Splits | preprocess job | `data/processed/X_*.csv`, `y_*.csv`, `manifest.json` |
| Catalog | `make register-dataset` | Storage snapshot + `dataset_versions` |

Splits are by date, newest data is test. Windows: [Model → Split](Model#split).

## Train / serve

| Step | How | Writes |
| --- | --- | --- |
| Train | `POST /train` (`src/weather_mlops/models/training.py`) | `models/rain_classifier.joblib`, train metrics, MLflow candidate |
| Validate | `src/weather_mlops/models/evaluation.py` | `reports/metrics/validation.json` |
| Promote | `src/weather_mlops/models/comparison.py` | alias `champion`, `best_model.joblib` |
| Evaluate | same evaluation module, test split | `reports/metrics/evaluation.json` |
| Predict | API or `scripts/predict_via_api.py` | JSON through Nginx |

Ignore the DVC stage `predict_sample`; real predictions always go through Nginx.

## Makefile

| You want | Command |
| --- | --- |
| Ingest + preprocess + API + Nginx + MLflow | `make up` |
| API + Nginx (data already there) | `make api` |
| Retrain + promote + test metrics | `make pipeline` |
| Restore blobs | `make dvc-config && make dvc-pull` |
| Tests, incl. live HTTPS + rate-limit (HTTP 429) | `make test` |
| Scheduled daily DAG | `make airflow-up` then unpause `weather_pipeline` and `weather_retrain` — see [Airflow](Airflow) |
| Prometheus + Grafana | `make monitoring` — see [Monitoring](Monitoring) |
| Evidently on host | `make evidently` |
| First champion from Kaggle | `make baseline` — see [Model registry](Model-registry) |

On a schedule, [Airflow](Airflow) runs these steps for you.

## Known caveat: Open-Meteo timeout

The daily fetch in `src/weather_mlops/data/open_meteo.py` defaults to
`timeout_seconds=30`. The archive endpoint can take close to a minute, so
`ReadTimeout` happens now and then. The DAG retries 3× with a 1-minute delay.
Backfill uses 60 s. Both paths retry HTTP 429 (rate limit).
