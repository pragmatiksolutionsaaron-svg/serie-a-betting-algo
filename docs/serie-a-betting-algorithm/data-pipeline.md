# Data Pipeline

This document describes how raw match and market data become model-ready
feature vectors. It is aimed at data engineers maintaining the ingestion
layer and at analysts who want to understand exactly what the models see.

## Sources

| Source | Provider | Frequency | Notes |
| --- | --- | --- | --- |
| Historical match results | football-data.co.uk | Weekly CSV | Free, goes back to 1993/94 |
| Fixture list | Upstream league calendar | Weekly | Contains kickoff times and venues |
| Market odds | Aggregated odds feed | Every 15 minutes on matchday | Closing odds snapshot at T-5 minutes |
| Expected goals (xG) | Shot-level event feed | Daily | Used to build per-team xG priors |
| Injuries and lineups | Club press feeds | T-60 minutes | Best-effort; may be missing |

Each adapter lives under `seriea.data.ingest.<provider>` and implements
`fetch(since: date) -> Iterable[RawRecord]`.

## Raw data lake layout

Raw blobs are written to object storage in a partition scheme that makes
reproducibility cheap:

```
s3://seriea-raw/
  provider=football-data-co-uk/
    season=2025-26/
      fetched_at=2026-04-14T08:00:00Z/
        results.csv
  provider=odds-aggregator/
    matchday=32/
      fetched_at=2026-04-13T18:45:00Z/
        odds.json
```

Blobs are immutable. The ingestion layer never overwrites; a refetch produces
a new `fetched_at` partition. The feature pipeline is responsible for
selecting the correct snapshot for a given prediction target.

## Feature pipeline stages

The pipeline is defined in `seriea.data.features.pipeline` as a list of
stages. Each stage reads one or more tables from the feature store and writes
one new table.

### 1. `clean_matches`

- Normalizes team names via a canonical alias table.
- Drops matches with missing scores.
- Coerces dates to UTC.

### 2. `compute_rest_days`

For each `(team, match)` pair, computes the number of days since that team's
previous competitive fixture. Ties broken by kickoff time. Travel distance
(approximated by stadium coordinates) is attached as a secondary feature.

### 3. `rolling_form`

Computes rolling averages over the last *N* matches (default *N = 6*) for:

- Goals for / against
- Shots for / against
- xG for / against
- Points per match

Rolling windows are computed strictly from matches **before** the target
fixture to prevent temporal leakage.

### 4. `elo_update`

Runs the ELO updater (see [algorithms.md](algorithms.md)) over the sorted
match history. Emits pre-match ELO ratings for both teams.

### 5. `market_features`

Joins the odds snapshot nearest to, but not after, the kickoff. Converts
decimal odds to implied probabilities with a margin removal step
(normalization to sum-to-one).

### 6. `assemble_training_matrix`

Produces the final model input: one row per historical match, with a column
for every feature and a target column (`home_win`, `draw`, `away_win`).

## Feature store

Stages write to a columnar feature store (Parquet files, partitioned by
season). Each table has a primary key of
`(season, matchday, home_team, away_team)` and a `feature_version` column
that increments whenever the computation changes.

Models record the `feature_version` they were trained with. The prediction
service refuses to score a feature row whose version differs from the model's
expected version — this is the primary guard against training/serving skew.

## Backfill and replay

A full backfill from the earliest available season takes about twenty
minutes on a laptop. The CLI command is:

```bash
python -m seriea.data backfill --from-season 2010-11 --to-season 2025-26
```

Replaying a single matchday (useful for debugging) is:

```bash
python -m seriea.data replay --season 2025-26 --matchday 32
```

## Data quality checks

The pipeline runs a set of assertions after each stage:

- Row counts within expected bounds per matchday (typically 8–10 fixtures).
- No null values in mandatory columns.
- Team aliases resolve 100% (unresolved names block the run).
- Rolling-form windows contain at least `min_history` games.

Failures raise `seriea.data.errors.DataQualityError` and halt the pipeline.

---

Next: [algorithms.md](algorithms.md)
