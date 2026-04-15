# Configuration

This document covers environment variables, runtime settings, scheduling,
and deployment topology for the Serie A betting algorithm.

## Configuration sources

Settings are loaded in order of increasing precedence:

1. Built-in defaults in `seriea.config.defaults`
2. YAML overlays under `seriea/config/profiles/<profile>.yml`
3. Environment variables prefixed with `SERIEA_`
4. Command-line flags

All settings are validated at startup by a Pydantic `Settings` model; invalid
configuration produces a fast, descriptive error rather than a runtime crash.

## Environment variables

### Core

| Variable | Default | Purpose |
| --- | --- | --- |
| `SERIEA_PROFILE` | `local` | Selects a YAML overlay: `local`, `ci`, `prod` |
| `SERIEA_DATA_DIR` | `./var/seriea` | Root directory for raw data, features, models |
| `SERIEA_LOG_LEVEL` | `INFO` | Python logging level |
| `SERIEA_TIMEZONE` | `Europe/Rome` | Used for matchday boundary calculations |

### Data providers

| Variable | Default | Purpose |
| --- | --- | --- |
| `SERIEA_PROVIDER_MATCHES` | `football_data_co_uk` | Historical results source |
| `SERIEA_PROVIDER_ODDS` | `odds_aggregator` | Market odds source |
| `SERIEA_PROVIDER_XG` | `shots_feed` | Shot-level event source |
| `SERIEA_ODDS_API_KEY` | *(unset)* | Required if using `odds_aggregator` |
| `SERIEA_XG_API_KEY` | *(unset)* | Required if using the shots feed |

### Storage

| Variable | Default | Purpose |
| --- | --- | --- |
| `SERIEA_STORAGE_BACKEND` | `local` | One of `local`, `s3`, `gcs` |
| `SERIEA_S3_BUCKET` | *(unset)* | Required when backend is `s3` |
| `SERIEA_S3_REGION` | `eu-west-1` | AWS region for S3 storage |

### Model and betting policy

| Variable | Default | Purpose |
| --- | --- | --- |
| `SERIEA_MODEL_TAG` | `latest` | Tag the prediction service loads at startup |
| `SERIEA_KELLY_FRACTION` | `0.25` | Fraction of full Kelly to wager |
| `SERIEA_EDGE_THRESHOLD` | `0.03` | Minimum edge before a bet is recommended |
| `SERIEA_BANKROLL` | `1000.0` | Starting bankroll for backtests |
| `SERIEA_BANKROLL_CIRCUIT_BREAKER` | `0.30` | Halt bets after 30% drawdown |

### HTTP service

| Variable | Default | Purpose |
| --- | --- | --- |
| `SERIEA_HTTP_HOST` | `127.0.0.1` | Bind address |
| `SERIEA_HTTP_PORT` | `8000` | Bind port |
| `SERIEA_HTTP_WORKERS` | `2` | Uvicorn worker count |
| `SERIEA_ADMIN_TOKEN` | *(unset)* | Required to hit `/v1/backtest` |

## Profiles

Three profiles ship with the package.

### `local`

Intended for developer laptops. Uses filesystem storage under
`./var/seriea`, a single uvicorn worker, and verbose logging.

### `ci`

Used in the test suite and CI runs. Points at a tiny bundled fixture
dataset, disables all network providers, and sets `SERIEA_LOG_LEVEL=WARNING`
to keep test output tidy.

### `prod`

Cloud-hosted deployment. Uses S3 for storage, enables structured JSON
logging, requires the admin token, and sets `SERIEA_HTTP_WORKERS=4`.

Profile overlays live in `seriea/config/profiles/`. To add a new profile,
drop a new YAML file there and reference it via `SERIEA_PROFILE`.

## Scheduling

Ingestion and retraining are driven by cron. A reference crontab looks like:

```
# Ingest match and odds data
*/15 8-23 * * 6,0   python -m seriea data ingest --provider odds_aggregator
0 4    * * 1        python -m seriea data ingest --provider football_data_co_uk

# Rebuild features for the upcoming matchday
30 4   * * 1        python -m seriea data replay --matchday next

# Weekly retrain
0 5    * * 1        python -m seriea train ensemble --promote
```

Any job scheduler that can invoke a shell command (cron, systemd timers,
Airflow, Prefect) is supported. The CLI commands are idempotent, so
re-running a missed job catches back up automatically.

## Deployment

### Single-node (Docker Compose)

The repository ships a `docker-compose.yml` that runs three services:

- `seriea-api`: the FastAPI prediction service
- `seriea-cron`: a container running the ingestion and retrain schedule
- `seriea-data`: a shared volume for `$SERIEA_DATA_DIR`

```bash
docker compose --profile prod up -d
```

This is the recommended setup for personal use.

### Kubernetes

For multi-replica deployments, split the system into:

- A `Deployment` for the API service (stateless; scales horizontally).
- A `CronJob` per scheduled data and training task.
- A `PersistentVolumeClaim` or, preferably, an S3 bucket for the feature
  store and model registry.
- A `ConfigMap` holding the YAML profile and a `Secret` holding API keys
  and the admin token.

A starter manifest set lives in `deploy/k8s/`.

## Secrets management

Never commit API keys or admin tokens. The recommended flow is:

- Local: keep secrets in `.env` (git-ignored).
- CI: use the platform's secret store (GitHub Actions Secrets, etc).
- Production: use a proper secret manager (AWS Secrets Manager, Vault).
  The container reads secrets from environment variables at startup; how
  they get there is the platform's responsibility.

## Observability

The service exposes:

- `GET /v1/health` — liveness
- `GET /v1/metrics` — Prometheus scrape endpoint (opt-in via
  `SERIEA_METRICS_ENABLED=true`)
- Structured JSON logs on stdout when `SERIEA_LOG_FORMAT=json`

Recommended dashboards track: prediction latency p95, upstream feed lag,
rolling Brier score of the live model, and circuit-breaker state.

## Upgrading

The feature pipeline version (`feature_version`) and model artifacts are
tightly coupled. The safe upgrade procedure is:

1. Pull the new code on a staging environment.
2. Run `seriea data replay --all` to rebuild features against the new
   feature version.
3. Train a new model (`seriea train ensemble`).
4. Run the backtest and verify metrics have not regressed.
5. Promote the new model tag (`seriea model promote --tag prod`).
6. Roll the API service so it picks up the new artifacts.

If step 4 regresses, roll back by re-promoting the previous tag. The feature
store's versioning guarantees that older models keep working against their
original feature vectors.

---

This is the last document in the suite. For a conceptual overview, go back
to [README.md](README.md); for the API details, see
[api-reference.md](api-reference.md).
