# Australian Weather MLOps — Final Report

This report documents the work done for the MLOps weather project.

## What the project does

It predicts whether it will rain tomorrow at a weather station in Australia.

It uses historical Australian weather data and trains a machine learning model.
The model is served through an HTTP API.

## Where the code is

- Repository: https://github.com/DataScientest-Studio/jul26_bmlops_int_weather
- Main package: `src/weather_mlops/`
- Reproducible pipeline: `dvc.yaml`
- Docker services: `docker-compose.yml`

## Repository structure

```
src/weather_mlops/
  config/        # settings loaded from .env
  data/          # merge, preprocess, versioning, Open-Meteo fetcher
  models/        # training, evaluation, predict
  api/           # FastAPI app

scripts/         # one-time helpers (Kaggle download, Supabase load)
supabase/        # canonical schema and migrations
docker/          # Dockerfiles for ingestion, preprocess, api
data/            # DVC outputs (not in Git)
models/          # trained model artifact (not in Git)
reports/metrics/ # train.json, validation.json, evaluation.json (not in Git)
```

## Where to start

- New to the project? Read [Setup.md](Setup.md).
- Want to know how data flows? Read [Pipeline.md](Pipeline.md).
- Want the numbers? Read [Model.md](Model.md).
- Want to run everything end-to-end? Read [Reproduction.md](Reproduction.md).
