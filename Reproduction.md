# Reproduction

Fresh clone, restore the published baseline, then optionally retrain.

```bash
git clone https://github.com/DataScientest-Studio/jul26_bmlops_int_weather.git
cd jul26_bmlops_int_weather
uv sync
cp .env.example .env          # fill SUPABASE_*, remove the 4 admin lines (see Setup)
make dvc-config
make dvc-pull
make test
make api
curl -k https://127.0.0.1/health
```

Retrain through Nginx:

```bash
make pipeline                 # train → validate → compare → evaluate
                              # on a fresh clone this promotes to the shared catalog — see Model registry
make predict
```

For the daily scheduled version, run `make airflow-up` — see [Airflow](Airflow).

Refresh Open-Meteo and rebuild splits:

```bash
make up                       # ingestion → preprocess → API → Nginx
make register-dataset
```

`make up` fetches the day two days ago by default (`RainTomorrow` needs the next
day's rain). For another day: `OPEN_METEO_DATE=YYYY-MM-DD make up`.
`make register-dataset` writes to the shared Storage bucket and `dataset_versions`.

Publish a new baseline — when you intend the local artifacts to become the team
restore point:

```bash
make dvc-repro
make pipeline
make register-dataset
uv run dvc add data/raw/incremental models/best_model.joblib
make dvc-commit
make dvc-push
git add dvc.lock data/raw/incremental.dvc models/best_model.joblib.dvc
```

Do not use `make dvc-add-model` here yet: it still adds the old
`rain_classifier.joblib` + `train.json` pointers.

Commit the updated DVC pointers with the code. Verify from an empty `data/`
and `models/` with `make dvc-pull`.

## CI

On push and PRs to `master` / `main`:

- Host: `uv sync --locked`, `ruff check` + `ruff format --check`, pytest (skips tests marked `gateway`)
- Docker: build images, start API + Nginx, run unit + live HTTPS / rate-limit tests

Release workflow pushes images to `ghcr.io` from `master`.
