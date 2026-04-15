# Architecture Overview

> How the Serie A Betting Algorithm system is designed, how data flows through it, and how each component communicates.

## Design Principles

1. **Modularity**: Each component (data collection, modeling, betting logic) is independently testable and replaceable. Swap a Poisson model for an xG model without touching the data pipeline.
2. **Reproducibility**: Every prediction can be traced back to the exact data snapshot and model version that produced it. Model artifacts and data are versioned.
3. **Separation of Concerns**: Data acquisition never touches modeling logic. Modeling never touches bankroll management. The pipeline orchestrator wires them together.
4. **Fail Gracefully**: If an odds API is down, the system logs the failure and continues with cached data. No single external dependency can crash the pipeline.

## System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          ORCHESTRATION LAYER                            │
│                         (seriea/pipeline.py)                            │
│  Coordinates execution order, handles errors, logs pipeline status      │
└──────────┬──────────────────┬──────────────────┬───────────────────────┘
           │                  │                  │
           v                  v                  v
┌──────────────────┐ ┌────────────────┐ ┌───────────────────┐
│   DATA LAYER     │ │  MODEL LAYER   │ │  BETTING LAYER    │
│                  │ │                │ │                   │
│ sources.py       │ │ poisson.py     │ │ odds.py           │
│ cleaning.py      │ │ elo.py         │ │ value.py          │
│ enrichment.py    │ │ xg.py          │ │ bankroll.py       │
│ storage.py       │ │ ensemble.py    │ │                   │
└──────────────────┘ └────────────────┘ └───────────────────┘
           │                  │                  │
           v                  v                  v
┌──────────────────┐ ┌────────────────┐ ┌───────────────────┐
│   STORAGE        │ │  ARTIFACTS     │ │  OUTPUT            │
│                  │ │                │ │                   │
│ PostgreSQL/      │ │ data/models/   │ │ FastAPI endpoints  │
│ SQLite           │ │ (pickled       │ │ CLI reports        │
│ data/raw/        │ │  models, JSON  │ │ JSON exports       │
│ data/processed/  │ │  parameters)   │ │ Alerts/webhooks    │
└──────────────────┘ └────────────────┘ └───────────────────┘
```

## Component Deep Dive

### 1. Data Layer (`seriea/data/`)

Responsible for all data acquisition, transformation, and persistence.

| Module | Responsibility | Inputs | Outputs |
|--------|---------------|--------|---------|
| `sources.py` | Fetch raw data from external APIs and sites | API keys, season/matchday parameters | Raw DataFrames |
| `cleaning.py` | Validate schemas, handle missing values, normalize team names | Raw DataFrames | Cleaned DataFrames |
| `enrichment.py` | Compute derived features (rolling averages, form indicators, head-to-head stats) | Cleaned DataFrames | Enriched DataFrames |
| `storage.py` | Read/write to database and filesystem | DataFrames, query parameters | Persisted records |

**Data flow within the layer:**

```
External APIs ──> sources.py ──> cleaning.py ──> enrichment.py ──> storage.py ──> DB
```

**Key design decisions:**
- Team names are normalized to a canonical mapping (`team_aliases.json`) because data sources use different names ("Inter Milan" vs. "Internazionale" vs. "Inter").
- Raw data is always preserved. Cleaning and enrichment produce new columns, never mutate raw fields.
- Each data source adapter implements a common `DataSource` interface so new sources can be added without changing downstream code.

### 2. Model Layer (`seriea/models/`)

Houses all statistical and machine learning models. Each model implements a common interface.

```python
class MatchPredictor(Protocol):
    """Interface all models must implement."""

    def fit(self, matches: pd.DataFrame) -> None:
        """Train the model on historical match data."""
        ...

    def predict(self, home_team: str, away_team: str) -> MatchPrediction:
        """Return win/draw/loss probabilities and expected goals."""
        ...

    def backtest(self, matches: pd.DataFrame, start_matchday: int) -> BacktestResult:
        """Walk-forward backtest over historical data."""
        ...
```

| Model | Approach | Strengths | Weaknesses |
|-------|----------|-----------|------------|
| `PoissonModel` | Independent Poisson regression for home/away goals | Interpretable, well-studied, stable | Assumes goal independence, ignores in-game dynamics |
| `EloModel` | Adapted ELO ratings with home advantage and margin-of-victory adjustments | Captures form and momentum, fast to update | Single strength dimension, no goal prediction |
| `XGModel` | Expected goals based on shot quality data | Granular performance signal, accounts for luck | Requires detailed shot-level data, slower to compute |
| `EnsembleModel` | Weighted average of individual model predictions | Reduces variance, more robust | Only as good as its weakest weight calibration |

**Ensemble weighting** is calibrated by minimizing log-loss on the most recent complete season using cross-validation. Weights are stored in `data/models/ensemble_weights.json` and recalibrated monthly.

### 3. Betting Layer (`seriea/betting/`)

Translates model probabilities into actionable betting decisions.

| Module | Responsibility |
|--------|---------------|
| `odds.py` | Fetches live odds from bookmaker APIs, normalizes to decimal format, removes vig |
| `value.py` | Compares model probabilities to implied odds probabilities, identifies value bets |
| `bankroll.py` | Manages stake sizing using Kelly Criterion or flat staking, tracks running bankroll |

**Value detection logic:**

```python
def detect_value(model_prob: float, decimal_odds: float, min_edge: float = 0.05) -> ValueBet | None:
    """
    A bet has value when: model_prob > implied_prob + min_edge

    Args:
        model_prob: Model's estimated probability of the outcome (0.0 to 1.0)
        decimal_odds: Bookmaker's decimal odds for the outcome
        min_edge: Minimum edge required to flag a value bet (default 5%)

    Returns:
        ValueBet if edge exceeds threshold, None otherwise.
    """
    implied_prob = 1.0 / decimal_odds
    edge = model_prob - implied_prob

    if edge >= min_edge:
        kelly_fraction = (model_prob * decimal_odds - 1) / (decimal_odds - 1)
        return ValueBet(
            edge=edge,
            kelly_fraction=kelly_fraction,
            model_prob=model_prob,
            implied_prob=implied_prob,
            decimal_odds=decimal_odds,
        )
    return None
```

### 4. API Layer (`seriea/api/`)

A FastAPI application that exposes predictions and value bets via REST endpoints.

```
GET  /predictions/{matchday}       # All predictions for a matchday
GET  /predictions/{home}/{away}    # Single match prediction
GET  /value-bets                   # Current value bets across all bookmakers
GET  /models/status                # Model versions, last trained, accuracy metrics
GET  /bankroll/summary             # Current bankroll state and P&L
POST /pipeline/run                 # Trigger a pipeline run (authenticated)
```

### 5. Pipeline Orchestration (`seriea/pipeline.py`)

The pipeline orchestrator runs the full sequence as a directed acyclic graph (DAG):

```
1. Fetch latest match results        ──┐
2. Fetch latest odds                  ──┤  (parallel)
3. Fetch latest xG data (if avail.)  ──┘
                                        │
4. Clean and validate data              │  (sequential)
5. Enrich with derived features         │
6. Store to database                    │
                                        │
7. Refit Poisson model                ──┐
8. Update ELO ratings                 ──┤  (parallel)
9. Refit xG model (if new data)       ──┘
                                        │
10. Recalibrate ensemble weights        │  (sequential, if needed)
11. Generate predictions                │
12. Detect value bets                   │
13. Calculate stake sizes               │
14. Emit results (API, JSON, alerts)    │
```

**Scheduling:** The pipeline runs automatically:
- **Daily at 06:00 CET**: Refresh match results from the prior day
- **2 hours before each matchday**: Full pipeline run with live odds
- **On demand**: Via CLI (`python -m seriea.pipeline`) or API (`POST /pipeline/run`)

## Data Storage Schema

### Core Tables

```sql
-- Matches: one row per completed Serie A match
CREATE TABLE matches (
    id              SERIAL PRIMARY KEY,
    season          VARCHAR(9) NOT NULL,      -- e.g. '2025-2026'
    matchday        INTEGER NOT NULL,
    match_date      DATE NOT NULL,
    home_team       VARCHAR(50) NOT NULL,
    away_team       VARCHAR(50) NOT NULL,
    home_goals      INTEGER NOT NULL,
    away_goals      INTEGER NOT NULL,
    home_xg         NUMERIC(4,2),
    away_xg         NUMERIC(4,2),
    created_at      TIMESTAMP DEFAULT NOW(),
    UNIQUE(season, matchday, home_team, away_team)
);

-- Predictions: model output per match
CREATE TABLE predictions (
    id              SERIAL PRIMARY KEY,
    match_id        INTEGER REFERENCES matches(id),
    model_version   VARCHAR(20) NOT NULL,
    home_win_prob   NUMERIC(5,4) NOT NULL,
    draw_prob       NUMERIC(5,4) NOT NULL,
    away_win_prob   NUMERIC(5,4) NOT NULL,
    expected_home   NUMERIC(4,2),
    expected_away   NUMERIC(4,2),
    created_at      TIMESTAMP DEFAULT NOW()
);

-- Odds snapshots: bookmaker odds captured at a point in time
CREATE TABLE odds_snapshots (
    id              SERIAL PRIMARY KEY,
    match_id        INTEGER REFERENCES matches(id),
    bookmaker       VARCHAR(50) NOT NULL,
    home_odds       NUMERIC(6,2) NOT NULL,
    draw_odds       NUMERIC(6,2) NOT NULL,
    away_odds       NUMERIC(6,2) NOT NULL,
    captured_at     TIMESTAMP NOT NULL
);

-- Value bets: flagged bets with edge and stake
CREATE TABLE value_bets (
    id              SERIAL PRIMARY KEY,
    prediction_id   INTEGER REFERENCES predictions(id),
    odds_snapshot_id INTEGER REFERENCES odds_snapshots(id),
    outcome         VARCHAR(10) NOT NULL,     -- 'home', 'draw', 'away'
    edge            NUMERIC(5,4) NOT NULL,
    kelly_fraction  NUMERIC(5,4) NOT NULL,
    recommended_stake NUMERIC(8,2),
    result          VARCHAR(10),              -- 'win', 'loss', NULL (pending)
    settled_at      TIMESTAMP
);

-- ELO ratings: current and historical
CREATE TABLE elo_ratings (
    id              SERIAL PRIMARY KEY,
    team            VARCHAR(50) NOT NULL,
    rating          NUMERIC(7,2) NOT NULL,
    season          VARCHAR(9) NOT NULL,
    matchday        INTEGER NOT NULL,
    updated_at      TIMESTAMP DEFAULT NOW()
);
```

## Error Handling Strategy

| Failure | Response |
|---------|----------|
| Odds API timeout | Retry 3x with exponential backoff, then use last cached odds (flag as stale) |
| Data source returns partial data | Log warning, proceed with available data, skip affected predictions |
| Model fit fails (convergence) | Fall back to prior model version, alert via webhook |
| Database write fails | Retry once, then write to local JSON fallback, alert operator |
| Pipeline crash (unhandled) | Full stack trace logged, pipeline marked as failed, no bets emitted |

## Security Considerations

- API keys for odds providers and data sources are stored in `.env`, never committed to version control.
- The `/pipeline/run` endpoint requires API key authentication.
- Database credentials use connection pooling with SSL in production.
- No user PII is collected or stored. The system only processes public match and odds data.

---

**Next**: [Data Pipeline](./data-pipeline.md) -- How data enters the system, gets cleaned, and becomes model-ready.
