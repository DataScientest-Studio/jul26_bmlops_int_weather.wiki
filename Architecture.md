# Architecture

Compose is the only app runtime. There is no trainer container. Training is
`POST /train` on the API, reached through Nginx.

## Whole system

```mermaid
flowchart LR
  subgraph sources[Data sources]
    kaggle[WeatherAUS Kaggle seed]
    om[Open-Meteo API]
  end
  subgraph airflow[Airflow]
    daily["weather_pipeline, daily 18:00 Berlin:<br/>ingest → preprocess → register →<br/>reconcile → Evidently"]
    retrain["weather_retrain, on alert:<br/>train → evaluation → compare"]
  end
  subgraph supabase[Supabase]
    pg[("Postgres: dataset_versions, model_versions,<br/>predictions, drift_reports")]
    buckets[("Storage: DVC snapshots, MLflow artifacts")]
    vault[Vault secrets]
  end
  subgraph serving[Serving]
    nginx[Nginx :443] --> api[FastAPI]
  end
  subgraph monitoring[Monitoring]
    pgw[Pushgateway] --> prom[Prometheus]
    prom --> grafana[Grafana]
  end
  kaggle --> daily
  om --> daily
  daily -->|fill observed_label, drift_reports| pg
  daily -->|Evidently metrics| pgw
  api -->|log prediction| pg
  api -->|load @champion| mlflow[MLflow registry]
  vault --> api
  prom -->|scrape /metrics| api
  grafana -->|delayed-performance alert, webhook| retrain
  retrain -->|POST /train| nginx
  retrain -->|move champion alias| mlflow
  mlflow --> buckets
```

The closed loop: every prediction is logged in `predictions` → the daily DAG
fills `observed_label` once the real next-day weather is ingested → Evidently
computes delayed performance → Grafana alerts → webhook starts
`weather_retrain` → `compare` moves `@champion` only if the gate passes → the
API picks up the new alias on the next request. Details in
[Monitoring](Monitoring) and [Airflow](Airflow).

## Pieces

| Piece | Path | Role |
| --- | --- | --- |
| FastAPI | `src/weather_mlops/api/main.py` | `/health`, `/predict`, `/predict/live_data`, `/train`, `/monitor/simulate` (demo), `/metrics` (internal) |
| HTTP Basic | Vault → API process env | Protects predict and train. `/health` stays open |
| Nginx | `docker/nginx/` | TLS, HTTP→HTTPS, per-IP rate limits. Public edge. `/metrics` → 404 |
| MLflow | `docker/mlflow/` | Tracking + registry on `127.0.0.1:8080`. Not behind Nginx |
| Streamlit | `src/weather_mlops/demo/` | Demo app and the slides for the project defense. Calls Nginx. No `SUPABASE_KEY` |
| DVC | host `make dvc-*` | Restore dataset blobs. Not the production catalog |
| Postgres | `supabase/schema.sql` | Observations, dataset + model catalog, predictions, drift reports |
| Storage | buckets `weather-mlops-dvc`, `weather-mlops-mlflow` | Immutable snapshots + MLflow artifacts |
| Prometheus + Pushgateway | `docker/prometheus/` | Scrape API every 5 s; receive Evidently batch metrics |
| Grafana | `docker/grafana/` | 2 dashboards, 7 alerts, retrain webhook. All provisioned as code |
| Evidently | `src/weather_mlops/monitoring/drift.py` | Feature drift (warning) + delayed performance (retrain). Each run logged to MLflow experiment `weather-monitoring` |

## Compose services

Seven own images (`docker/*/Dockerfile`: ingestion, preprocess, api, nginx,
mlflow, demo, test) plus the Prometheus, Pushgateway and Grafana images: 11
services.

| Service | Type | Profile |
| --- | --- | --- |
| `ingestion` | job | default |
| `preprocess` | job | default |
| `api` | long-running, internal | default |
| `nginx` | long-running, `:80`/`:443` | `gateway` |
| `mlflow` | long-running, `127.0.0.1:8080` | `mlflow` |
| `streamlit` | long-running, `127.0.0.1:8501` | `streamlit` |
| `test` | job | `test` |
| `baseline` | job, first champion only (`make baseline`) | `baseline` |
| `prometheus` | long-running, `127.0.0.1:9090` | `monitoring` |
| `pushgateway` | long-running, `127.0.0.1:9091` | `monitoring` |
| `grafana` | long-running, `127.0.0.1:3000` | `monitoring` |
| Airflow stack | separate Compose under `airflow/` | see [Airflow](Airflow) |

`make up` / `make api` start MLflow, wait for a healthy API, then put Nginx in front.
`make monitoring` adds Prometheus, Pushgateway and Grafana. `make airflow-up`
brings up the orchestrator on its own Docker network; the webserver and the
scheduler also join `weather_network`, so DAG containers reach nginx/api and
Grafana reaches the Airflow REST API.

## MLflow server

```mermaid
flowchart LR
  clients["API, compare, baseline,<br/>Evidently, Airflow tasks"] -->|"http://mlflow:8080"| server["mlflow server 3.16<br/>127.0.0.1:8080"]
  server --> sqlite[("SQLite<br/>./mlflow-data/mlflow.db")]
  server -->|"--serve-artifacts"| s3[("s3://weather-mlops-mlflow")]
```

| Part | Where |
| --- | --- |
| Runs, metrics, tags, registry, aliases | SQLite `./mlflow-data/mlflow.db` | 
| Artifacts (models, reports, manifests) | `s3://weather-mlops-mlflow` | 
| S3 keys | `mlflow` container only |
| Access | `127.0.0.1:8080` on the host, `mlflow:8080` in Compose |

Clients never need S3 keys, only `MLFLOW_TRACKING_URI`. Compose and the Airflow
DAG set it to `http://mlflow:8080`; unset, nothing is tracked.

Two experiments: `weather-rainfall-classifier` for training runs
([Model registry](Model-registry#what-a-training-run-records)) and
`weather-monitoring` for Evidently runs ([Monitoring](Monitoring#evidently-job)).

## Request path

```mermaid
sequenceDiagram
  participant C as Client
  participant N as Nginx
  participant A as FastAPI
  participant V as Vault
  participant M as MLflow
  participant P as Postgres
  C->>N: POST /predict (HTTPS)
  N->>N: TLS + rate limit
  N->>A: proxy
  A->>A: HTTP Basic
  Note over A,V: secrets loaded at API startup
  A->>M: models:/weather-rainfall-classifier@champion
  alt registry reachable
    M-->>A: sklearn model + version
  else fallback
    A->>A: best_model.joblib then rain_classifier.joblib
  end
  A->>P: log prediction (never fails the request)
  A-->>C: prediction + model alias/version
```

## Code map

| Concern | Module |
| --- | --- |
| Endpoints | `src/weather_mlops/api/main.py` |
| API metrics | `src/weather_mlops/api/metrics.py` |
| Local TLS skip (self-signed Nginx) | `src/weather_mlops/api/http.py` |
| Champion load | `src/weather_mlops/models/predict.py` |
| Register run | `src/weather_mlops/models/tracking.py` |
| Promote alias | `src/weather_mlops/models/comparison.py` |
| First champion | `src/weather_mlops/models/baseline.py` |
| Catalog upsert, prediction log | `src/weather_mlops/data/database.py` |
| Outcome reconciliation | `src/weather_mlops/data/outcomes.py` |
| Evidently | `src/weather_mlops/monitoring/drift.py` |
| Vault | `src/weather_mlops/security/` + `scripts/with_vault_env.py` |
