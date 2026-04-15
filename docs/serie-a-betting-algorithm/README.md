# Serie A Betting Algorithm

> A quantitative sports betting system that identifies value bets in Italian Serie A football matches using statistical modeling, historical match data, and real-time odds comparison.

## Why This Exists

Bookmaker odds are efficient but not perfect. This system exploits pricing inefficiencies by building independent probability models for Serie A match outcomes, comparing them against market odds, and surfacing bets where the expected value is positive. It is not a "sure thing" predictor -- it is a disciplined edge-finding engine designed for long-term profitability through bankroll management and statistical rigor.

## Quick Start

```bash
# Clone the repository
git clone https://github.com/pragmatiksolutionsaaron-svg/serie-a-betting-algo.git
cd serie-a-betting-algo

# Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate   # Windows

# Install dependencies
pip install -r requirements.txt

# Configure your environment
cp .env.example .env
# Edit .env with your API keys (see Configuration Guide)

# Run the pipeline
python -m seriea.pipeline --season 2025-2026 --matchday next
```

```python
from seriea.models import PoissonModel
from seriea.data import SeasonData

# Load current season data
season = SeasonData(league="serie_a", season="2025-2026")

# Fit the Poisson model
model = PoissonModel()
model.fit(season.matches)

# Predict next fixture
prediction = model.predict("Juventus", "Inter")
print(prediction)
# MatchPrediction(home_win=0.34, draw=0.28, away_win=0.38, expected_goals_home=1.21, expected_goals_away=1.47)
```

## Documentation

| Document | Description |
|----------|-------------|
| [Architecture Overview](./architecture.md) | System design, component diagram, data flow |
| [Data Pipeline](./data-pipeline.md) | Data sources, collection, cleaning, and storage |
| [Algorithms & Models](./algorithms.md) | Poisson regression, ELO ratings, xG models, ensemble methods |
| [API Reference](./api-reference.md) | Module-level API documentation with code examples |
| [Getting Started Tutorial](./getting-started.md) | Step-by-step guide from zero to first value bet |
| [Configuration & Deployment](./configuration.md) | Environment setup, scheduling, monitoring, deployment |

## System Overview

```
                    +------------------+
                    |   Data Sources   |
                    | (APIs, Scrapers) |
                    +--------+---------+
                             |
                    +--------v---------+
                    |   Data Pipeline  |
                    | (Clean, Enrich)  |
                    +--------+---------+
                             |
              +--------------+--------------+
              |              |              |
     +--------v---+  +------v------+  +----v-------+
     |   Poisson  |  |  ELO Rating |  |  xG Model  |
     |   Model    |  |   System    |  |            |
     +--------+---+  +------+------+  +----+-------+
              |              |              |
              +--------------+--------------+
                             |
                    +--------v---------+
                    | Ensemble Engine  |
                    | (Weighted Avg)   |
                    +--------+---------+
                             |
                    +--------v---------+
                    |  Value Detector  |
                    | (Model vs. Odds) |
                    +--------+---------+
                             |
                    +--------v---------+
                    |  Bankroll Manager|
                    |  (Kelly / Flat)  |
                    +------------------+
```

## Key Concepts

- **Value Bet**: A bet where the model's estimated probability exceeds the implied probability of the bookmaker's odds. If the model says Juventus has a 45% chance of winning but the odds imply only 35%, that is a value bet.
- **Expected Value (EV)**: `EV = (probability * payout) - stake`. Positive EV bets are profitable over the long run.
- **Poisson Distribution**: Models the number of goals each team scores as independent Poisson random variables, parameterized by attack and defense strength ratings.
- **ELO Rating**: A dynamic strength rating system adapted from chess that updates after every match based on result vs. expectation.
- **xG (Expected Goals)**: A metric that quantifies the quality of chances created, providing a more granular view of team performance than raw goals.

## Tech Stack

| Component | Technology |
|-----------|------------|
| Language | Python 3.11+ |
| Data Processing | pandas, NumPy |
| Statistical Models | scipy, statsmodels |
| Machine Learning | scikit-learn |
| Database | PostgreSQL / SQLite |
| Task Scheduling | APScheduler / cron |
| API Framework | FastAPI |
| Odds APIs | The Odds API, Betfair Exchange API |
| Data Sources | football-data.co.uk, FBRef, Understat |
| Testing | pytest, hypothesis |
| Visualization | matplotlib, Plotly |

## Project Structure

```
serie-a-betting-algo/
├── seriea/
│   ├── __init__.py
│   ├── pipeline.py            # Orchestrates the full pipeline
│   ├── data/
│   │   ├── __init__.py
│   │   ├── sources.py         # Data source adapters (APIs, scrapers)
│   │   ├── cleaning.py        # Data validation and cleaning
│   │   ├── enrichment.py      # Feature engineering
│   │   └── storage.py         # Database read/write operations
│   ├── models/
│   │   ├── __init__.py
│   │   ├── poisson.py         # Poisson regression model
│   │   ├── elo.py             # ELO rating system
│   │   ├── xg.py              # Expected goals model
│   │   └── ensemble.py        # Model combination and weighting
│   ├── betting/
│   │   ├── __init__.py
│   │   ├── odds.py            # Odds fetching and normalization
│   │   ├── value.py           # Value bet detection
│   │   └── bankroll.py        # Bankroll and stake management
│   ├── api/
│   │   ├── __init__.py
│   │   ├── main.py            # FastAPI application
│   │   └── routes.py          # API route definitions
│   └── utils/
│       ├── __init__.py
│       ├── config.py          # Configuration loader
│       └── logging.py         # Structured logging setup
├── tests/
│   ├── test_poisson.py
│   ├── test_elo.py
│   ├── test_value.py
│   └── test_pipeline.py
├── data/
│   ├── raw/                   # Raw data downloads
│   ├── processed/             # Cleaned and enriched datasets
│   └── models/                # Serialized model artifacts
├── docs/                      # This documentation
├── .env.example               # Environment variable template
├── requirements.txt
├── pyproject.toml
└── Makefile
```

## Contributing

See [CONTRIBUTING.md](../../CONTRIBUTING.md) for general contribution guidelines.

For algorithm contributions specifically:
1. All new models must include backtesting results across at least 3 full Serie A seasons
2. Value detection changes must demonstrate positive ROI on held-out test data
3. Every function that touches match predictions must have unit tests

## License

MIT -- See [LICENSE](../../LICENSE) for details.
