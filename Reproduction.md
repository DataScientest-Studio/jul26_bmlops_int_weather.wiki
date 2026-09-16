# Reproduction

Fresh clone, restore the published baseline, then optionally retrain.

```bash
git clone https://github.com/DataScientest-Studio/jul26_bmlops_int_weather.git
cd jul26_bmlops_int_weather
uv sync
cp .env.example .env          # SUPABASE_URL + SUPABASE_KEY only
make dvc-config
make dvc-pull
make test
make api
curl -k https://127.0.0.1/health
```

Retrain through Nginx:

```bash
make pipeline                 # train → validate → compare → evaluate
make predict
```

For the daily scheduled version, run `make airflow-up` — see [Airflow](Airflow).

Refresh Open-Meteo and rebuild splits:

```bash
make up                       # ingestion → preprocess → API → Nginx
make register-dataset
```

Use a fully observed date (usually two days ago). `RainTomorrow` needs the next
day's rain.

Publish a new baseline (pointers + catalog), then commit the DVC files with the
code. See README "Publish a new baseline".

## CI

On `master` PRs:

- Host: `uv sync --locked`, ruff, pytest (`not gateway`)
- Docker: build images, start API + Nginx, run unit + live TLS/429

Release workflow pushes images to `ghcr.io` from `master`.
