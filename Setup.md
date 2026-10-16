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

Fill `SUPABASE_URL` and `SUPABASE_KEY` (the secret / service-role key — ask the
project owner). Do not commit `.env`. Every other secret (S3 keys, API login,
Airflow and Grafana admins) comes from Supabase Vault.

**Delete or comment out the four `AIRFLOW_API_*` / `GF_SECURITY_ADMIN_*` lines.**
A value in `.env` wins over Vault, so the `<...>` placeholders would become
the real logins.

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
| Full demo stack (API, MLflow, monitoring, Airflow, Streamlit) | `make streamlit` → `http://127.0.0.1:8501` |
| Scheduled DAG | `make airflow-up` → `http://127.0.0.1:8081` — see [Airflow](Airflow) |
| Stop | `make down` |

The API port is not opened on the host; go through Nginx:
`https://127.0.0.1/docs`. The certificate is self-signed, so the browser warns
and `curl` needs `-k`.
Full command table: [README](https://github.com/DataScientest-Studio/jul26_bmlops_int_weather#readme).

## Airflow

Optional. Needs extra env files and running services — follow
[Airflow → Run it](Airflow#run-it).
