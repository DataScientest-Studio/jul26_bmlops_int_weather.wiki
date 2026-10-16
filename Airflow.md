# Airflow

Airflow is a separate Compose stack under `airflow/`. It holds two DAGs:
`weather_pipeline` (daily, 18:00 Europe/Berlin) watches the data and the model;
`weather_retrain` (no schedule) retrains, and is started by the Grafana
retraining alert or by hand. Not part of `make up` — bring it up with
`make airflow-up`.

## Pieces

| Piece | Path |
| --- | --- |
| Compose | `airflow/docker-compose.yml` |
| DAGs | `airflow/dags/weather_dag.py` |

| DAG | Schedule | Catch-up | Retries |
| --- | --- | --- | --- |
| `weather_pipeline` | `0 18 * * *` Europe/Berlin, from 2026-09-24 | on, one run at a time | 3, 1 min apart |
| `weather_retrain` | none (alert or by hand) | off | 3, 1 min apart |

## Catch-up

If the laptop was off, `weather_pipeline` replays every missed day, oldest
first (`catchup=True`, `max_active_runs=1`). Each run fetches its own date:
ingestion gets `OPEN_METEO_DATE` = the day before the run's logical date. In
clock time, the run firing at 18:00 on day D fetches day D-2 (so `RainTomorrow`
for that day is already known). A missed week fills in without gaps.

## DAG stages

```
weather_pipeline:  ingestion → preprocess → register_dataset → reconcile_outcomes → evidently_monitor
weather_retrain:   train → evaluation → compare
```

| DAG | Task | Image | Command |
| --- | --- | --- | --- |
| `weather_pipeline` | ingestion | `weather-ingestion:latest` | entrypoint |
| `weather_pipeline` | preprocess | `weather-preprocess:latest` | entrypoint |
| `weather_pipeline` | register_dataset | `weather-api:latest` | `python3 scripts/register_dataset_version.py --kind all --created-by airflow --source open-meteo` |
| `weather_pipeline` | reconcile_outcomes | `weather-api:latest` | `python3 -m weather_mlops.data.outcomes` |
| `weather_pipeline` | evidently_monitor | `weather-api:latest` | `python3 -m weather_mlops.monitoring.drift` (Pushgateway + MLflow + Postgres) |

| DAG | Task | Image | Command |
| --- | --- | --- | --- |
| `weather_retrain` | train | `weather-api:latest` | `python3 scripts/train_via_api.py` |
| `weather_retrain` | evaluation | `weather-api:latest` | `python3 -m weather_mlops.models.evaluation --x-data data/processed/X_validation.csv --y-data data/processed/y_validation.csv --metrics-output reports/metrics/validation.json --split-name validation` |
| `weather_retrain` | compare | `weather-api:latest` | `python3 -m weather_mlops.models.comparison` |

`weather_retrain` is triggered by the Grafana contact point `airflow-retrain`
(`POST /api/v1/dags/weather_retrain/dagRuns`, conf `{"triggered_by": "grafana"}`),
at most once per 24h. See [Monitoring](Monitoring).

Training registers a new version under `@candidate`; comparison reads
`models:/weather-rainfall-classifier@champion` in MLflow. See [Model registry](Model-registry).

## Security boundary

The DAG runs against a docker-socket-proxy, not the host Docker socket. The
proxy only allows: starting/stopping containers (`CONTAINERS=1`, `POST=1`) and
reading local images (`IMAGES=1`). `EXEC`, `VOLUMES`, and `NETWORKS` are off.
It narrows the API, but a task can still bind-mount host folders, so treat
Airflow access like host access.
Allowlist is in `airflow/docker-compose.yml` (`docker-socket-proxy` service).

## Networks

The Airflow stack runs on `airflow_network`. The app stack runs on
`jul26_bmlops_int_weather_weather_network`. `airflow-scheduler` sits on **both**
so DAG containers reach the API; `airflow-webserver` is on both too, so
Grafana can call the Airflow REST API. Each task container joins `weather_network` through its `network_mode`
setting in `weather_dag.py`.

## Run it

Before you start:

- Clone folder is named `jul26_bmlops_int_weather`. The DAG hardcodes the
  network `jul26_bmlops_int_weather_weather_network`, which Compose names after
  the folder.
- `make up` has run once. It creates that network and builds the
  `weather-ingestion` / `weather-preprocess` images the DAG uses (`make api`
  alone does not).
- `make monitoring` is running. `evidently_monitor` pushes to Pushgateway and
  fails without it. `weather_retrain` also needs Nginx and MLflow.
- Vault (or the root `.env`) holds `AIRFLOW_API_USER`, `AIRFLOW_API_PASSWORD`,
  `GF_SECURITY_ADMIN_USER`, `GF_SECURITY_ADMIN_PASSWORD`. `make airflow-up`
  stops if one is missing. Add one with `make vault-put NAME=... VALUE=...`.

```bash
cp airflow/.env.example airflow/.env
# fill all four: POSTGRES_ADMIN, POSTGRES_PW, POSTGRES_DB, FERNET_KEY
uv run python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
make up && make monitoring
make airflow-up                # stop: make airflow-down
```

UI: `http://127.0.0.1:8081`. Log in with `AIRFLOW_API_USER` /
`AIRFLOW_API_PASSWORD` (from Vault). Both DAGs start paused. Unpause them in
the UI, or:

```bash
cd airflow
docker compose --env-file .env --env-file ../.env exec airflow-scheduler airflow dags unpause weather_pipeline
docker compose --env-file .env --env-file ../.env exec airflow-scheduler airflow dags unpause weather_retrain
```

The first unpause on a fresh Airflow DB replays every day since 2026-09-24
(see [Catch-up](#catch-up)). `make airflow-reset` wipes the Airflow DB
(`down -v`), so the next unpause replays all those days again.

If a run fails, check the task log in the UI. The most common cause is the
Open-Meteo timeout — see [Pipeline](Pipeline#known-caveat-open-meteo-timeout).

## Local-only secrets

`airflow/.env` is personal: Airflow's own Postgres login and `FERNET_KEY` (the
key Airflow uses to encrypt stored passwords). Not in Vault. The Airflow admin
login is in Vault.

## What Airflow does not do yet

- Public HTTPS exposure. Airflow runs on `127.0.0.1:8081` only.

## Code

| Concern | File |
| --- | --- |
| DAG definition | `airflow/dags/weather_dag.py` |
| Compose stack | `airflow/docker-compose.yml` |
| Makefile targets | `airflow-up`, `airflow-down`, `airflow-reset` in root `Makefile` |
| Env template | `airflow/.env.example` |
