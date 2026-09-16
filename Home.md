# Australian Weather MLOps

Predict `RainTomorrow` at an Australian weather station. Git holds code. Dataset
blobs live in Supabase Storage. Postgres is the catalog. FastAPI serves the
model. Nginx is the public HTTPS door. MLflow is the model registry.

The app runtime is **Docker Compose**. DVC stays on the host. Airflow is a
separate stack under `airflow/` — see [Airflow](Airflow) for the DAG, the
docker-socket-proxy boundary, and how to bring it up.

## Map

| Page | What it answers |
| --- | --- |
| [Architecture](Architecture) | Who talks to whom |
| [Pipeline](Pipeline) | How a train/serve loop runs |
| [Airflow](Airflow) | How the DAG schedules the same loop |
| [Data versioning](Data-versioning) | DVC vs Postgres vs Storage |
| [Model registry](Model-registry) | How a model becomes `champion` |
| [Schema](Schema) | Live tables vs future tables |
| [Model](Model) | XGBoost, splits, metrics |
| [Setup](Setup) | First clone |
| [Reproduction](Reproduction) | End-to-end commands |

## Runtime

```mermaid
flowchart LR
  client[Client / Streamlit] -->|HTTPS Basic auth| nginx[Nginx :443]
  nginx --> api[FastAPI]
  api -->|load alias champion| mlflow[MLflow :8080]
  api -->|hydrate secrets| vault[Supabase Vault]
  mlflow -->|artifacts| s3mlflow["s3://weather-mlops-mlflow"]
  host[Host DVC] -->|restore CSVs| s3dvc["s3://weather-mlops-dvc"]
  register[register-dataset] --> catalog[(dataset_versions)]
  register --> s3dvc
  airflow[Airflow DAG] -->|POST /train, /compare| api
  airflow -->|promote champion| mlflow
```

README in the code repo is the runbook. This wiki is the architecture story.
The SQL lives in `supabase/schema.sql`.
