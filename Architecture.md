# Architecture

Compose is the only app runtime. There is no trainer container. Training is
`POST /train` on the API, reached through Nginx.

## Pieces

| Piece | Path | Role |
| --- | --- | --- |
| FastAPI | `src/weather_mlops/api/main.py` | `/health`, `/predict`, `/predict/live_data`, `/train` |
| HTTP Basic | Vault → API process env | Protects predict and train. `/health` stays open |
| Nginx | `docker/nginx/` | TLS, HTTP→HTTPS, per-IP rate limits. Public edge |
| MLflow | `docker/mlflow/` | Tracking + registry on `127.0.0.1:8080`. Not behind Nginx |
| Streamlit | `src/weather_mlops/demo/` | Three screens. Calls Nginx. No `SUPABASE_KEY` |
| DVC | host `make dvc-*` | Restore dataset blobs. Not the production catalog |
| Postgres | `supabase/schema.sql` | Observations + dataset lineage |
| Storage | buckets `weather-mlops-dvc`, `weather-mlops-mlflow` | Immutable snapshots + MLflow artifacts |

## Compose services

| Service | Type | Profile |
| --- | --- | --- |
| `ingestion` | job | default |
| `preprocess` | job | default |
| `api` | long-running, internal | default |
| `nginx` | long-running, `:80`/`:443` | `gateway` |
| `mlflow` | long-running, `:8080` | `mlflow` |
| `streamlit` | long-running, `:8501` | `streamlit` |
| `test` | job | `test` |
| Airflow stack | separate Compose under `airflow/` | own profile — see [Airflow](Airflow) |

`make up` / `make api` start MLflow, wait for a healthy API, then put Nginx in front.
`make airflow-up` brings up the orchestrator on a separate Docker network and
joins it to `weather_network` for the DAG to reach nginx/api.

## Request path

```mermaid
sequenceDiagram
  participant C as Client
  participant N as Nginx
  participant A as FastAPI
  participant V as Vault
  participant M as MLflow
  C->>N: POST /predict (HTTPS)
  N->>N: TLS + rate limit
  N->>A: proxy
  A->>A: HTTP Basic
  Note over A,V: secrets hydrated at API startup
  A->>M: models:/weather-rainfall-classifier@champion
  alt registry reachable
    M-->>A: sklearn model + version
  else fallback
    A->>A: best_model.joblib then rain_classifier.joblib
  end
  A-->>C: prediction + model alias/version
```

## Code map

| Concern | Module |
| --- | --- |
| Endpoints | `src/weather_mlops/api/main.py` |
| Local TLS skip (self-signed Nginx) | `src/weather_mlops/api/http.py` |
| Champion load | `src/weather_mlops/models/predict.py` |
| Register run | `src/weather_mlops/models/tracking.py` |
| Promote alias | `src/weather_mlops/models/comparison.py` |
| Catalog upsert | `src/weather_mlops/data/database.py` |
| Vault | `src/weather_mlops/security/` + `scripts/with_vault_env.py` |
