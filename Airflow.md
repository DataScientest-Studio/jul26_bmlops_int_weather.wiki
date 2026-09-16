# Airflow

Airflow is a separate Compose stack under `airflow/`. It runs the
`weather_pipeline` DAG daily at 22:00 UTC. Not part of `make up` — bring it up
with `make airflow-up`.

## Pieces

| Piece | Path |
| --- | --- |
| Compose | `airflow/docker-compose.yml` |
| DAG | `airflow/dags/weather_dag.py` (`weather_pipeline`, daily 22:00 UTC, retries 3 / 1 min) |

## DAG stages

```
ingestion → preprocessing → training → evaluation → compare
```

| Stage | Image | Command |
| --- | --- | --- |
| ingestion | `weather-ingestion:latest` | entrypoint |
| preprocessing | `weather-preprocess:latest` | entrypoint |
| training | `weather-api:latest` | `python3 scripts/train_via_api.py` |
| evaluation | `weather-api:latest` | `python3 -m weather_mlops.models.evaluation --x-data data/processed/X_validation.csv --y-data data/processed/y_validation.csv --metrics-output reports/metrics/validation.json --split-name validation` |
| compare | `weather-api:latest` | `python3 -m weather_mlops.models.comparison` |

Training and comparison go through `models:/weather-rainfall-classifier@champion`
in MLflow. See [Model registry](Model-registry).

## Security boundary

The DAG runs against a docker-socket-proxy, not the host Docker socket. The
proxy only allows: starting/stopping containers (`CONTAINERS=1`, `POST=1`) and
reading local images (`IMAGES=1`). `EXEC`, `VOLUMES`, and `NETWORKS` are off.
Allowlist is in `airflow/docker-compose.yml:99-107`.

## Networks

The Airflow stack runs on `airflow_network`. The app stack runs on
`jul26_bmlops_int_weather_weather_network`. `airflow-scheduler` sits on **both**
(`airflow/docker-compose.yml:95`) so the scheduler can reach the API. Each
`DockerOperator` container joins `weather_network` only via `network_mode=...`.

## Run it

You need `airflow/.env` (Postgres + Airflow + Fernet) **and** the project root
`.env` (`SUPABASE_URL` + `SUPABASE_KEY`). The Makefile loads both:

```bash
cp airflow/.env.example airflow/.env
cp .env.example .env           # already required by Setup; needed here too
# edit POSTGRES_ADMIN / POSTGRES_PW / POSTGRES_DB / AIRFLOW_ADMIN / AIRFLOW_PW
# generate FERNET_KEY with:
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
make airflow-up                # make airflow-down / make airflow-reset
```

UI: `http://127.0.0.1:8081`. Login is the `AIRFLOW_ADMIN` / `AIRFLOW_PW` you set
in `airflow/.env`. The `weather_pipeline` DAG is paused at creation
(`AIRFLOW__CORE__DAGS_ARE_PAUSED_AT_CREATION: "true"`) — unpause it from the UI
or with `airflow dags unpause weather_pipeline`.

If a run fails, check the task log in the UI. The most common cause is the
Open-Meteo timeout — see [Pipeline](Pipeline#known-caveat-open-meteo-timeout).

## Local-only secrets

`airflow/.env` is personal — Postgres admin, Airflow admin, `FERNET_KEY`. Not
in Supabase Vault.

## What Airflow does not do yet

- Drift detection. `drift_reports` is in `schema.sql`; nothing writes it.
- Postgres `predictions` table. The API does not log requests.
- Public HTTPS exposure. Airflow runs on `127.0.0.1:8081` only.

## Code

| Concern | File |
| --- | --- |
| DAG definition | `airflow/dags/weather_dag.py` |
| Compose stack | `airflow/docker-compose.yml` |
| Makefile targets | root `Makefile:19-20`, `:125-132` |
| Env template | `airflow/.env.example` |
