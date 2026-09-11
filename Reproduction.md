# Reproduction

This page lists the exact commands to reproduce the project end to end on a fresh clone.

## 1. Clone

```bash
git clone https://github.com/DataScientest-Studio/jul26_bmlops_int_weather.git
cd jul26_bmlops_int_weather
```

## 2. Install dependencies

```bash
uv sync
```

## 3. Set up secrets

```bash
cp .env.example .env
```

Open `.env` and replace the placeholder values with the real Supabase values.

## 4. Configure DVC remote

```bash
make dvc-config
```

This reads the Supabase credentials from `.env` and writes them to `.dvc/config.local`.

## 5. Pull data and model

```bash
make pull
```

This downloads the raw CSV, the processed splits, the trained model, the metrics, and the sample prediction from Supabase Storage.

## 6. Run the pipeline

```bash
make repro
```

If nothing has changed, DVC reports that every stage is unchanged.

## 7. Verify

```bash
make check
```

This runs:

- `ruff check .` — the linter.
- `ruff format --check .` — the format check.
- `pytest` — the unit tests.

## 8. Start the API

```bash
make api
```

Open `http://127.0.0.1:8000/docs` for the interactive API documentation.

## Optional: fetch fresh weather

To fetch a new Open-Meteo snapshot and rerun the pipeline:

```bash
make fetch-open-meteo OPEN_METEO_DATE=2026-09-01
uv run dvc add data/raw/incremental
make repro
make push
```

Use a date two days ago or earlier, because `RainTomorrow` for a given row needs the next day's rainfall.

## CI

GitHub Actions runs on pushes and pull requests to `master` or `main`. The CI runs:

- `uv sync --locked --all-groups`
- `ruff check .`
- `ruff format --check .`
- `pytest`

A second workflow builds and pushes the three Docker images to the GitHub Container Registry on every push to `master`.
