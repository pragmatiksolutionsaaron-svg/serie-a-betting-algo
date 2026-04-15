# Getting Started

This tutorial takes you from a fresh clone to a first set of predictions for
an upcoming matchday. If you want the reference details for every class and
command, skip to [api-reference.md](api-reference.md).

## Prerequisites

- Python 3.11 or later
- `git`
- About 2 GB of free disk space for historical data
- (Optional) Docker, if you prefer the containerized workflow

## 1. Clone and install

```bash
git clone https://github.com/example/serie-a-betting-algo.git
cd serie-a-betting-algo
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
```

Verify the install:

```bash
python -m seriea --version
```

## 2. Configure environment

Copy the example env file and edit it:

```bash
cp .env.example .env
$EDITOR .env
```

At minimum you need a writable `SERIEA_DATA_DIR`. Providers that require
API keys are optional: the default configuration uses the free
football-data.co.uk CSV feed, which needs no credentials.

See [configuration.md](configuration.md) for the full list of settings.

## 3. Pull historical data

Back-fill the past five seasons:

```bash
python -m seriea data backfill --from-season 2020-21 --to-season 2024-25
```

This writes raw blobs under `$SERIEA_DATA_DIR/raw/` and computed features
under `$SERIEA_DATA_DIR/features/`. The first run takes a few minutes;
subsequent runs are incremental.

## 4. Train a model

Train the full ensemble on the history you just downloaded:

```bash
python -m seriea train ensemble --from-season 2020-21 --to-season 2024-25
```

The command prints a progress summary and writes the trained artifacts to
the model registry:

```
[poisson] fit on 1900 matches (half_life=180d)   log-loss=0.983
[elo]     fit on 1900 matches                    log-loss=1.002
[xg]      fit on 1900 matches                    log-loss=0.975
[ensemble] meta-learner fit (5-fold CV)          log-loss=0.961
saved -> ensemble@2026-04-15-1 (tag=latest)
```

## 5. Inspect a prediction

Ask the CLI for the forecast of a specific fixture:

```bash
python -m seriea predict --home "Juventus" --away "Inter"
```

Example output:

```
Juventus vs Inter  (matchday 32, 2025-26)
---------------------------------------------
home_win  0.41
draw      0.28
away_win  0.31
xG (H/A)  1.54 / 1.18
model     ensemble@2026-04-15-1
```

To score every fixture on the upcoming matchday:

```bash
python -m seriea predict --matchday 32
```

## 6. Run a backtest

Evaluate the trained model on a held-out season:

```bash
python -m seriea backtest --from-season 2024-25 --to-season 2024-25
```

The report summarizes Brier score, log-loss, synthetic ROI, and maximum
drawdown. The per-bet ledger is written to
`$SERIEA_DATA_DIR/backtests/<run_id>/bets.parquet` for further analysis.

## 7. Serve predictions over HTTP

For programmatic consumers, run the FastAPI service locally:

```bash
python -m seriea serve --host 127.0.0.1 --port 8000
```

Then:

```bash
curl "http://127.0.0.1:8000/v1/predictions?home=Juventus&away=Inter"
```

Interactive API docs are available at `http://127.0.0.1:8000/docs`.

## 8. Use the Python API directly

```python
from seriea.models.registry import ModelRegistry

registry = ModelRegistry()
model = registry.load("ensemble", tag="latest")

outcome = model.predict_proba(home="Juventus", away="Inter")
print(outcome)
# {'home_win': 0.41, 'draw': 0.28, 'away_win': 0.31, ...}
```

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `DataQualityError: unresolved team 'Inter '` | Whitespace in alias table | Update `seriea/data/aliases.yml` |
| `FeatureVersionMismatch` | Model trained against old features | Re-run `seriea train` |
| Slow backfill | First run downloads all CSVs | Expected; subsequent runs are cached |
| Empty `predict` output | No fixture for those teams on that matchday | Pass an explicit `--matchday` |

## Where to go next

- Read [algorithms.md](algorithms.md) to understand what the models are doing.
- Read [configuration.md](configuration.md) to deploy the service somewhere
  more permanent than your laptop.
- Read [architecture.md](architecture.md) to understand how the pieces fit
  together.

---

Next: [configuration.md](configuration.md)
