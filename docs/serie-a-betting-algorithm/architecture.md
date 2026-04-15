# Architecture

This document describes how the Serie A betting algorithm is structured as a
collection of cooperating components. It is the right place to start if you
want a mental model of the system before diving into code.

## Design goals

1. **Reproducibility.** Any prediction can be re-derived from the snapshot of
   raw data that was available at prediction time.
2. **Separation of concerns.** Ingestion, modeling, and serving are isolated
   so that each can be developed, tested, and scaled independently.
3. **Composable models.** Individual predictors (Poisson, ELO, xG) are
   exchangeable behind a common interface and combined by an ensemble layer.
4. **Defensible defaults.** The system ships with conservative priors and
   bankroll controls appropriate for a hobbyist operator.

## High-level component diagram

```
                 +------------------+
                 |  Upstream feeds  |
                 |  (odds, stats,   |
                 |   fixtures)      |
                 +---------+--------+
                           |
                           v
+------------+   +---------+---------+   +----------------+
|  Scheduler | ->|   Ingestion jobs  |-->|  Raw data lake |
+------------+   +---------+---------+   +--------+-------+
                           |                      |
                           v                      v
                 +------------------+   +--------------------+
                 | Feature pipeline |-->|  Feature store     |
                 +---------+--------+   +---------+----------+
                           |                      |
                           v                      v
                 +------------------+   +--------------------+
                 |  Model training  |<--|  Historical splits |
                 +---------+--------+   +--------------------+
                           |
                           v
                 +------------------+
                 |  Model registry  |
                 +---------+--------+
                           |
                           v
                 +------------------+     +---------------+
                 |  Prediction svc  |---->|   API / CLI   |
                 +---------+--------+     +-------+-------+
                           |                      |
                           v                      v
                 +------------------+   +--------------------+
                 |  Backtest engine |   |   Client (user)    |
                 +------------------+   +--------------------+
```

## Component responsibilities

### Ingestion jobs (`seriea.data.ingest`)

Stateless workers that fetch from upstream providers on a cron schedule.
Each provider has its own adapter module (for example
`seriea.data.ingest.football_data_co_uk`). Adapters write raw JSON/CSV blobs
to the data lake, keyed by `(provider, fetch_timestamp)`.

### Feature pipeline (`seriea.data.features`)

A directed acyclic graph of transformations that turns raw data into
per-match feature vectors. Feature definitions live in code (not SQL) so
that they can be unit-tested. The pipeline is idempotent: re-running it for
a given matchday must produce identical output.

### Model training (`seriea.models`)

Each algorithm is a class that implements the `Predictor` protocol
(`fit`, `predict_proba`, `serialize`, `load`). Training produces a versioned
artifact in the model registry. See [algorithms.md](algorithms.md) for the
mathematical detail.

### Prediction service (`seriea.api`)

A FastAPI application that loads the latest approved model artifacts at
startup and serves predictions over HTTP. It is deliberately thin: all
modeling logic lives in `seriea.models`.

### Backtest engine (`seriea.backtest`)

Replays historical matchdays against a frozen model version, computes a
synthetic bankroll, and emits reports (Brier score, log-loss, ROI, maximum
drawdown).

## Data flow at prediction time

1. The caller issues `GET /v1/predictions?home=X&away=Y&matchday=N`.
2. The service looks up the latest feature vector for that fixture from the
   feature store. If no vector exists, it runs the feature pipeline on demand.
3. Each registered predictor produces a probability distribution over
   `{home_win, draw, away_win}` plus an expected goals pair.
4. The ensemble layer combines them (see [algorithms.md](algorithms.md)).
5. The service returns the ensembled distribution, per-model contributions,
   and (optionally) a recommended stake derived from the Kelly criterion.

## Failure modes and mitigations

| Failure | Detection | Mitigation |
| --- | --- | --- |
| Upstream feed outage | Ingestion job alarms | Fall back to cached data; mark predictions `stale=true` |
| Feature skew between train and serve | Shadow scoring in backtest | Block promotion of the model version |
| Model drift (post-season) | Rolling Brier score monitor | Trigger retrain, require manual approval |
| Bankroll breach | Backtest engine circuit-breaker | Halt stake recommendations until operator review |

## Why not a monolith?

An earlier prototype combined ingestion, modeling, and serving into a single
script. It was quick to write but made it hard to replay historical
predictions, because the scraped data was never persisted. The current layout
exists primarily to make backtesting honest.

---

Next: [data-pipeline.md](data-pipeline.md)
