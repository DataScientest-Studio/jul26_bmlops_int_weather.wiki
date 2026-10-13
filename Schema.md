# Schema

Canonical SQL: [`supabase/schema.sql`](https://github.com/DataScientest-Studio/jul26_bmlops_int_weather/blob/master/supabase/schema.sql).
Migrations sit next to it. This page maps each table to the code that writes it, not a dump of the file.

## Tables, buckets and functions

| Object | Identity | Written by |
| --- | --- | --- |
| `weather_observations` | `(date, location)` | `make load-db` only, by hand (the DAG does not refresh it) |
| `dataset_versions` | `(dataset_name, sha256)` | `make register-dataset` |
| `ingestion_batches` | `(batch_date, sha256)` | nothing yet (`store_ingestion_batch` exists, no caller) |
| bucket `weather-mlops-dvc` | object key `raw\|processed/<sha>/...` | DVC + register-dataset |
| bucket `weather-mlops-mlflow` | MLflow artifact paths | MLflow `--serve-artifacts` |
| `public.get_app_secret(name)` | Vault row name | API / scripts at startup |
| `model_versions` | release per training snapshot | `data/database.py` catalog upsert; stage `champion` / `previous` |
| `predictions` | one row per served request | API `log_serving_prediction`; `observed_label` filled later by `data/outcomes.py` |
| `drift_reports` | one row per Evidently run | `monitoring/drift.py` `store_drift_report` |

The serving model still comes from the MLflow `@champion` alias, not from
`model_versions`. Logging a prediction never fails the request.

## Secrets

Local `.env` needs only `SUPABASE_URL` + `SUPABASE_KEY` (see [Setup](Setup)).
Vault holds the rest: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`,
`API_AUTH_USER`, `API_AUTH_PASSWORD`, `SUPABASE_DB_URL`, `AIRFLOW_API_USER`,
`AIRFLOW_API_PASSWORD`, `GF_SECURITY_ADMIN_USER`, `GF_SECURITY_ADMIN_PASSWORD`.
Add one with `make vault-put NAME=... VALUE=...`. Row-level security (RLS) is on; the app's service-role key bypasses it.

## Changing the schema

Add a file to `supabase/migrations/`, then `make supabase-migrate` (needs
`SUPABASE_DB_URL` in Vault). `make supabase-verify` only checks. Applied files
are listed in the `schema_migrations` table.
