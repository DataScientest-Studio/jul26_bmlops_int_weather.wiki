# Architecture

This page lists the parts of the system and how they fit together.

## Parts in the repository

| Part | Path | Purpose |
|---|---|---|
| Source code | `src/weather_mlops/` | All reproducible Python code |
| DVC pipeline | `dvc.yaml` | Stages that build the dataset and train the model |
| Makefile | `Makefile` | Local entry points |
| Docker | `docker-compose.yml` | Three services: ingestion, preprocess, api |
| API | `src/weather_mlops/api/main.py` | FastAPI service on port 8000 |
| Database schema | `supabase/schema.sql` | Tables and Storage bucket |

## DVC pipeline stages

The `dvc.yaml` file defines seven stages. They run in order.

| # | Stage | What it does |
|---|---|---|
| 1 | `merge_raw` | Combines the Kaggle seed with Open-Meteo snapshots |
| 2 | `versioning` | Writes size, MD5, and SHA256 for the merged CSV |
| 3 | `preprocess` | Cleans rows, sorts by date, builds train/validation/test splits |
| 4 | `training` | Trains an XGBoost model on the train split |
| 5 | `validation` | Scores the model on the validation split |
| 6 | `evaluation` | Scores the model on the test split |
| 7 | `predict` | Predicts one sample using the trained model |

## Docker services

`docker-compose.yml` defines three services.

| Service | Type | What it does |
|---|---|---|
| `ingestion` | One-shot job | Builds the raw CSV |
| `preprocess` | One-shot job | Builds the train/validation/test splits |
| `api` | Long-running | Serves the HTTP API on port 8000 |

`preprocess` waits for `ingestion` to finish. `api` waits for `preprocess` to finish.

## API endpoints

The FastAPI app at `src/weather_mlops/api/main.py` exposes:

- `GET /health` — checks the API and reports if a trained model exists.
- `POST /predict` — predicts rain tomorrow from weather values provided by the caller.
- `POST /predict/live_data` — predicts rain tomorrow using weather fetched live from Open-Meteo for a given location.
- `POST /train` — retrains the model with XGBoost settings passed in the request body.

## Supabase tables

The schema in `supabase/schema.sql` creates:

- `public.weather_observations` — one row per weather observation.
- `public.dataset_versions` — metadata for each dataset version.
- Private Storage bucket `weather-mlops-dvc` — used as the DVC remote.
