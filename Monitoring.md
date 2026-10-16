# Monitoring

Prometheus collects, Grafana shows and alerts, Evidently judges data and
delayed performance. Only one alert retrains: delayed performance on real
outcomes. Everything else is shown in Grafana for an operator.

```bash
make monitoring          # MLflow + API + Nginx + Prometheus + Pushgateway + Grafana
make evidently           # host run, writes reports/evidently/feature_drift.html
make evidently ARGS='--simulate'   # inject loud synthetic drift
make evidently ARGS='--current-path data/raw/weatherSingapore_current.csv'
```

Prometheus `127.0.0.1:9090`, Pushgateway `127.0.0.1:9091`, Grafana
`127.0.0.1:3000`. Grafana credentials and the Airflow API user come from Vault
(`with_vault_env.py --monitoring`).

`make evidently` needs logged predictions (run `make predict` first) and
`data/processed` (`make dvc-pull`). Every run, even `--simulate`, writes a
`drift_reports` row and overwrites the shared `evidently/latest/` report.

## Flow

```mermaid
flowchart LR
  api[FastAPI /metrics] -->|scrape 5 s| prom[Prometheus]
  ev[Evidently task in weather_pipeline] -->|push| pgw[Pushgateway] --> prom
  prom --> grafana[Grafana]
  grafana -->|"Delayed model performance requests retraining"| hook["webhook POST /api/v1/dags/weather_retrain/dagRuns"]
  hook --> retrain[Airflow weather_retrain]
```

## Metrics

| Source | Metrics |
| --- | --- |
| API (`api/metrics.py` + instrumentator) | `http_requests_total`, `http_request_duration_seconds`, `model_predictions_total{location,rain_tomorrow}`, `model_probability_distribution`, `model_training_total`, `model_training_duration_seconds`, `model_info`, `model_performance{metric}` |
| Evidently (`monitoring/metrics.py` → Pushgateway) | `weather_evidently_feature_drift_detected`, `weather_evidently_drifted_column_share`, `weather_model_labeled_predictions`, `weather_model_delayed_recall`, `weather_model_delayed_roc_auc`, `weather_model_retrain_requested`, `weather_evidently_report_timestamp_seconds` |

Nginx answers `/metrics` with 404 from outside. Prometheus reads it inside
`weather_network`.

## Evidently job

`python -m weather_mlops.monitoring.drift` runs as the last task of the daily
`weather_pipeline` DAG, after `reconcile_outcomes` has filled `observed_label`
in `predictions` with the real next-day weather. Reconcile only looks at
predictions that still have no label. The job fetches up to 5000 logged
prediction rows (all time, no date filter). Drift is computed on a sample of up to 4000 rows
from each side (served features and training split); delayed performance uses all labelled rows.

| Check | Rule | Effect |
| --- | --- | --- |
| Feature drift | 5 columns (`Location`, `MinTemp`, `Humidity3pm`, `Pressure3pm`, `RainToday`), PSI threshold 0.1, drift if ≥ 30% of columns drift | Warning only. Never retrains on its own |
| Delayed performance | needs ≥ 30 labelled predictions; retrain if recall < 0.75, or if delayed ROC-AUC is more than 0.02 below the champion's validation ROC-AUC (recall only when the champion score cannot be read) | Sets `weather_model_retrain_requested = 1` |

Each run writes to three places:

| Where | What |
| --- | --- |
| Postgres `drift_reports` | one `feature_drift` row, plus a `performance` row when there are enough labels |
| MLflow experiment `weather-monitoring` | one run: metrics, HTML report, `summary.json`, tags (`dataset_sha256`, serving model version) |
| `s3://weather-mlops-mlflow/evidently/latest/` | copy of the newest HTML report, overwritten each run |

The monitoring experiment is separate, so Evidently runs never look like
training runs. If MLflow or Storage is down, the report still finishes.

## Alerts

Provisioned in `docker/grafana/provisioning/alerting/alerts.yml`.

Seven alerts. Only **Delayed model performance requests retraining** acts: it
calls the `airflow-retrain` webhook, at most once per 24h. The other six show
in the Grafana UI only: API down, API 5xx rate, API latency, model ROC-AUC
below baseline, model recall below guardrail, and rain prediction rate unusual
(< 5% or > 60% of the last 24h, ≥ 20 predictions).

ROC-AUC / recall alerts read `model_performance`, the validation metrics set by
the last `/train`. It lives in API memory, so it is empty after an API restart.
They go to a person: retraining on the same data would give the same model.

`model_predictions_total` and `model_info` (rain-rate alert, active-model
panel) only count `/predict/live_data` (Streamlit), not `/predict`. No Slack yet, to avoid noise.

## Dashboards

`docker/grafana/dashboards/grafana_api.json` (requests, errors, latency) and
`grafana_model.json` (rain rate, probabilities, active model, performance,
Evidently). Data source, dashboards and alerts are provisioned as code.

## Code

| Concern | File |
| --- | --- |
| API metrics | `src/weather_mlops/api/metrics.py` |
| Evidently + decision | `src/weather_mlops/monitoring/drift.py` |
| Pushgateway export | `src/weather_mlops/monitoring/metrics.py` |
| Singapore out-of-distribution check | `scripts/score_drift.py` |
| Outcome reconciliation | `src/weather_mlops/data/outcomes.py` |
| Scrape config | `docker/prometheus/prometheus.yml` |
| Grafana | `docker/grafana/` |
