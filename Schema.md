# Schema

Canonical SQL: [`supabase/schema.sql`](https://github.com/DataScientest-Studio/jul26_bmlops_int_weather/blob/master/supabase/schema.sql).
Migrations sit next to it. This page is the live vs future map, not a dump of the file.

## Live

| Object | Identity | Written by |
| --- | --- | --- |
| `weather_observations` | `(date, location)` | `make load-db` |
| `dataset_versions` | `(dataset_name, sha256)` | `make register-dataset` |
| `ingestion_batches` | `(batch_date, sha256)` | ingestion / register helpers |
| bucket `weather-mlops-dvc` | object key `raw\|processed/<sha>/...` | DVC + register-dataset |
| bucket `weather-mlops-mlflow` | MLflow artifact paths | MLflow `--serve-artifacts` |
| `public.get_app_secret(name)` | Vault row name | API / scripts at startup |

```mermaid
erDiagram
  weather_observations {
    date date PK
    text location PK
    text rain_tomorrow
  }
  dataset_versions {
    text dataset_name PK
    text sha256 PK
    text storage_uri
    text git_commit
    text version_kind
    text parent_sha256
  }
  ingestion_batches {
    uuid id PK
    date batch_date
    text sha256
    text storage_uri
  }
```

## Future (not yet wired)

| Table | Intended for | Not yet |
| --- | --- | --- |
| `model_versions` | Postgres mirror of MLflow | registry is MLflow only |
| `predictions` | request log + drift features | API does not insert |
| `drift_reports` | Evidently | orchestrator (Airflow) is in, drift consumer is not |

Do not treat those three as the current serving path.

## Secrets

Local `.env` is only `SUPABASE_URL` + `SUPABASE_KEY`. Vault holds
`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `API_AUTH_USER`,
`API_AUTH_PASSWORD`. RLS is on; the service role bypasses it.
