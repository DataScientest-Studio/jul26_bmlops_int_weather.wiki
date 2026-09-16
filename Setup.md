# Setup

## Requirements

- Python 3.13 (`.python-version`)
- `uv`
- Docker / Docker Compose (OrbStack or Docker Desktop)
- DVC on the host (`uv` env is enough)

## Install

```bash
git clone https://github.com/DataScientest-Studio/jul26_bmlops_int_weather.git
cd jul26_bmlops_int_weather
uv sync
cp .env.example .env
```

Put only `SUPABASE_URL` and `SUPABASE_KEY` in `.env`. Do not commit it. S3 keys
and API basic auth live in Vault.

```bash
make dvc-config
make dvc-pull
make test
make api
curl -k https://127.0.0.1/health
```

| Want | Command |
| --- | --- |
| Public HTTPS + rate limits | `make api` / `make up` |
| MLflow UI | `http://127.0.0.1:8080` after `make mlflow` or `make up` |
| Streamlit | `make streamlit` → `http://127.0.0.1:8501` |
| Scheduled DAG | `make airflow-up` → `http://127.0.0.1:8081` — see [Airflow](Airflow) |
| Stop | `make down` |

The API is not published on the host. Open `https://127.0.0.1/docs` (`curl -k`).
Full command table: [README](https://github.com/DataScientest-Studio/jul26_bmlops_int_weather#readme).

## Airflow

`airflow/.env` is personal (Postgres admin, Airflow admin, `FERNET_KEY`). Copy
the template and generate the Fernet key:

```bash
cp airflow/.env.example airflow/.env
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
# paste the output as FERNET_KEY in airflow/.env
make airflow-up
```

DAG is paused at creation. Login at `http://127.0.0.1:8081` with
`AIRFLOW_ADMIN` / `AIRFLOW_PW` from `airflow/.env`, then unpause
`weather_pipeline`.
