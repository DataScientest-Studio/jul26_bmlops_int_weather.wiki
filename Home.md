# Australian Weather MLOps

Predict `RainTomorrow` at an Australian weather station. Git holds code. Dataset
blobs live in Supabase Storage. Postgres is the catalog. FastAPI serves the
model. Nginx is the public HTTPS door. MLflow is the model registry.

The app runtime is **Docker Compose**. DVC stays on the host. Airflow is a
separate stack under `airflow/` — see [Airflow](Airflow). Prometheus, Grafana and
Evidently close the loop — see [Monitoring](Monitoring).

## Map

| Page | What it answers |
| --- | --- |
| [Setup](Setup) | First clone — start here |
| [Architecture](Architecture) | Who talks to whom |
| [Pipeline](Pipeline) | How a train/serve loop runs |
| [Airflow](Airflow) | Daily monitoring DAG + alert-triggered retrain DAG |
| [Monitoring](Monitoring) | Metrics, Evidently, alerts, retrain webhook |
| [Data versioning](Data-versioning) | DVC vs Postgres vs Storage |
| [Model registry](Model-registry) | How a model becomes `champion` |
| [Schema](Schema) | Postgres tables and who writes them |
| [Model](Model) | XGBoost, splits, metrics |
| [Reproduction](Reproduction) | End-to-end commands |

## Runtime

```mermaid
flowchart LR
  client[Client / Streamlit] -->|HTTPS Basic auth| nginx[Nginx :443]
  nginx --> api[FastAPI]
  api -->|load alias champion| mlflow[MLflow :8080]
  api -->|load secrets| vault[Supabase Vault]
  mlflow -->|artifacts| s3mlflow["s3://weather-mlops-mlflow"]
  host[Host DVC] -->|restore CSVs| s3dvc["s3://weather-mlops-dvc"]
  register[register-dataset] --> catalog[(dataset_versions)]
  register --> s3dvc
  api -->|log prediction| preds[(predictions)]
  airflow[Airflow weather_retrain] -->|POST /train| nginx
  airflow -->|compare, promote champion| mlflow
  prom[Prometheus] -->|scrape /metrics| api
  grafana[Grafana alert] -->|webhook| airflow
```

## Words used here

| Word | Meaning |
| --- | --- |
| DAG | Airflow's scheduled chain of tasks |
| champion | MLflow alias (movable name) for the model in production |
| catalog | Postgres tables that record which data/model versions exist |
| Vault | Supabase secret store; the app loads secrets from it at start |
| Pushgateway | where batch jobs push metrics so Prometheus can read them |
| PSI | Population Stability Index: how much a column's values shifted |
| profile | Compose services that only start when asked (`make monitoring`, ...) |

README in the code repo is the runbook. This wiki is the architecture story.
The SQL lives in `supabase/schema.sql`.
