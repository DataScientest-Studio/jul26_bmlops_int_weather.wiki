# Setup

This page lists the commands to install and run the project locally.

## Requirements

- Python 3.13 (pinned in `.python-version`)
- `uv` for dependency management
- Docker and Docker Compose (only needed for container runs)

## Install

```bash
uv sync
```

## Configure secrets

```bash
cp .env.example .env
```

Open `.env` and fill in the placeholder values. The file `.env` is ignored by Git.

## Configure DVC remote

```bash
make dvc-config
```

This reads the Supabase credentials from `.env` and writes them to `.dvc/config.local`.

## Pull data from DVC

```bash
make pull
```

This downloads the raw data, processed splits, model, metrics, and predictions from Supabase Storage.

## Run the pipeline

```bash
make repro
```

This runs the seven DVC stages defined in `dvc.yaml`.

## Run the API

```bash
make api
```

The API is then available at `http://127.0.0.1:8000/docs`.

## Run with Docker

```bash
make docker-build
make docker-up
```

This builds and starts the three Docker services: `ingestion`, `preprocess`, `api`.

To stop them:

```bash
make docker-down
```

To run only the API (when the model is already trained):

```bash
make docker-api
```

## Verify the install

```bash
make check
```

This runs the linter, format check, and unit tests.
