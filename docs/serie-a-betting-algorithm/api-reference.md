# API Reference

This document enumerates the public Python API of the `seriea` package. It
is intended as a reference, not a tutorial — see
[getting-started.md](getting-started.md) for a narrative walkthrough.

## Conventions

- All public classes and functions use PEP 484 type hints.
- Timestamps are `datetime.datetime` in UTC unless noted.
- DataFrames use `pandas.DataFrame` with the schemas documented in
  [data-pipeline.md](data-pipeline.md).

## `seriea.data`

### `seriea.data.ingest`

```python
def fetch_matches(
    provider: str,
    since: date,
    until: date | None = None,
) -> list[RawMatch]: ...
```

Fetches raw match records from the named provider. Raises
`seriea.data.errors.ProviderError` on any upstream failure.

```python
def fetch_odds(
    matchday: int,
    season: str,
    snapshot: Literal["opening", "closing"] = "closing",
) -> list[RawOdds]: ...
```

### `seriea.data.features`

```python
class FeaturePipeline:
    def __init__(self, version: str = "latest") -> None: ...
    def run(self, season: str, matchday: int | None = None) -> pd.DataFrame: ...
    def replay(self, season: str, matchday: int) -> pd.DataFrame: ...
```

`run` executes every stage; `replay` runs against a frozen snapshot for a
single matchday. Both return a DataFrame keyed by
`(season, matchday, home_team, away_team)`.

### `seriea.data.store`

```python
class FeatureStore:
    def read(self, table: str, season: str | None = None) -> pd.DataFrame: ...
    def write(self, table: str, df: pd.DataFrame) -> None: ...
    def latest_version(self, table: str) -> str: ...
```

## `seriea.models`

### `seriea.models.base`

```python
class Predictor(Protocol):
    def fit(self, data: pd.DataFrame) -> None: ...
    def predict_proba(self, home: str, away: str, **kwargs) -> Outcome: ...
    def serialize(self) -> bytes: ...
    @classmethod
    def load(cls, blob: bytes) -> "Predictor": ...
```

```python
class Outcome(TypedDict):
    home_win: float
    draw: float
    away_win: float
    expected_goals_home: float | None
    expected_goals_away: float | None
```

### `seriea.models.poisson`

```python
class DixonColesPoisson(Predictor):
    def __init__(
        self,
        half_life_days: float = 180.0,
        max_goals: int = 10,
    ) -> None: ...
```

### `seriea.models.elo`

```python
class EloModel(Predictor):
    def __init__(
        self,
        k_base: float = 20.0,
        home_field_advantage: float = 65.0,
        initial_rating: float = 1500.0,
    ) -> None: ...

    def rating(self, team: str, as_of: date | None = None) -> float: ...
```

### `seriea.models.xg`

```python
class XGModel(Predictor):
    def __init__(
        self,
        n_estimators: int = 400,
        max_depth: int = 5,
        learning_rate: float = 0.05,
    ) -> None: ...
```

### `seriea.models.ensemble`

```python
class Ensemble(Predictor):
    def __init__(self, base_models: list[Predictor]) -> None: ...
    def fit(self, data: pd.DataFrame, cv_folds: int = 5) -> None: ...
    def contributions(self, home: str, away: str) -> dict[str, Outcome]: ...
```

`contributions` returns the per-base-model predictions that fed the
meta-learner, which is handy for explainability.

### `seriea.models.registry`

```python
class ModelRegistry:
    def save(self, model: Predictor, name: str, tag: str = "latest") -> str: ...
    def load(self, name: str, tag: str = "latest") -> Predictor: ...
    def list(self, name: str | None = None) -> list[ModelInfo]: ...
    def promote(self, name: str, version: str, tag: str) -> None: ...
```

## `seriea.backtest`

```python
class Backtest:
    def __init__(
        self,
        model: Predictor,
        bankroll: float = 1000.0,
        kelly_fraction: float = 0.25,
        edge_threshold: float = 0.03,
    ) -> None: ...

    def run(self, from_season: str, to_season: str) -> BacktestReport: ...
```

```python
@dataclass
class BacktestReport:
    brier_score: float
    log_loss: float
    roi: float
    max_drawdown: float
    bets: pd.DataFrame
    equity_curve: pd.Series
```

## `seriea.api`

The HTTP service is built with FastAPI. Import `seriea.api.app` to obtain
the ASGI application.

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/v1/health` | Liveness probe |
| `GET` | `/v1/predictions` | Prediction for a single fixture |
| `GET` | `/v1/predictions/matchday/{n}` | All fixtures on a matchday |
| `GET` | `/v1/models` | List currently loaded model versions |
| `POST` | `/v1/backtest` | Trigger an on-demand backtest (admin only) |

### `GET /v1/predictions`

**Query parameters:**

| Name | Type | Required | Description |
| --- | --- | --- | --- |
| `home` | string | yes | Home team canonical name |
| `away` | string | yes | Away team canonical name |
| `matchday` | int | no | Defaults to the next scheduled matchday |
| `include_contributions` | bool | no | Return per-base-model breakdown |

**Response:**

```json
{
  "home": "Juventus",
  "away": "Inter",
  "matchday": 32,
  "probabilities": {
    "home_win": 0.41,
    "draw": 0.28,
    "away_win": 0.31
  },
  "expected_goals": {"home": 1.54, "away": 1.18},
  "model_version": "ensemble@2026-04-10-1",
  "feature_version": "v7",
  "stale": false
}
```

## `seriea.cli`

The CLI is built with Typer. Entry point: `python -m seriea`.

| Command | Purpose |
| --- | --- |
| `seriea data backfill` | Re-ingest historical seasons |
| `seriea data replay` | Rebuild features for one matchday |
| `seriea train` | Train a named model |
| `seriea predict` | Print predictions for a matchday |
| `seriea backtest` | Run the backtest engine |
| `seriea serve` | Launch the FastAPI service |

Run any subcommand with `--help` for a full option list.

## Errors

All public entry points raise exceptions from `seriea.errors`:

| Exception | When |
| --- | --- |
| `ProviderError` | Upstream fetch failed |
| `DataQualityError` | Feature pipeline assertion failed |
| `ModelNotFoundError` | Registry lookup failed |
| `FeatureVersionMismatch` | Model and feature versions do not agree |
| `BankrollBreachError` | Circuit-breaker tripped |

---

Next: [getting-started.md](getting-started.md)
