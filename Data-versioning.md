# Data versioning

Three layers. They are not interchangeable.

| Layer | What it stores | Who uses it |
| --- | --- | --- |
| Git | code + DVC pointer files | everyone |
| DVC (`no_scm`) | CSV/joblib blobs in `s3://weather-mlops-dvc` | laptop restore (`make dvc-pull`) |
| Postgres `dataset_versions` | sha256 identity + storage URI + git commit | production lineage |

DVC is not the production catalog. The catalog is Postgres.

DVC tracks the Kaggle seed, `data/raw/incremental/` (Open-Meteo backfill),
`data/raw/open_meteo_Singapore/` (drift fixture), the stage outputs in
`dvc.yaml` (merged raw, splits, metrics) and the served model
`models/best_model.joblib`.

## Identities

| Object | Identity | Notes |
| --- | --- | --- |
| Observation | `(date, location)` | PK on `weather_observations` |
| Dataset snapshot | `(dataset_name, sha256)` | PK on `dataset_versions` |
| Processed training set | combined CSV sha256 in `data/processed/manifest.json` | what `/train` logs as `dataset_sha256` |

Same sha256 uploaded twice is a no-op. Storage keys look like `raw/<sha>/...` and `processed/<sha>/...`.

## Register a snapshot

```bash
make register-dataset
```

Default `--kind all` registers two rows in `dataset_versions`:

- `raw`: sha256 of `data/raw/weatherAUS_current.csv`
- `processed`: one combined hash of the six split CSVs (from `manifest.json`).
  This is the dataset ID training saves as `dataset_sha256`.

```mermaid
flowchart TD
  raw["data/raw/weatherAUS_current.csv"] --> preprocess[preprocess job]
  preprocess --> splits["X_*/y_* CSVs + manifest.json"]
  splits --> hash["sha256 of combined CSVs"]
  hash --> catalog[("dataset_versions")]
  hash --> storage["s3://weather-mlops-dvc/processed/sha/..."]
  hash --> train["POST /train logs dataset_sha256"]
```

## Code

| Step | Call |
| --- | --- |
| Hash + metadata JSON | `src/weather_mlops/data/versioning.py` |
| Verify splits match manifest | `src/weather_mlops/data/manifest.py` `verify_processed_manifest` |
| Upload + upsert | `scripts/register_dataset_version.py` → `store_dataset_metadata` |
| Host restore | `make dvc-pull` |

`store_dataset_metadata` rejects a conflicting git commit / parent / storage URI
for the same `(dataset_name, sha256)`. It keeps the first path, size, and md5.
