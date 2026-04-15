# Serie A Betting Algorithm

A statistical modeling toolkit for producing probabilistic forecasts of Italian
Serie A football matches. The system ingests historical match data, team and
player statistics, and market odds, then produces match outcome probabilities,
expected goals, and value-bet recommendations.

> This documentation describes an illustrative reference system. It is provided
> for educational purposes and is not financial advice. Wagering on sports
> carries risk; do not bet money you cannot afford to lose.

## Package layout

The codebase is organized as a `seriea/` Python package:

```
seriea/
  data/          Ingestion, cleaning, feature engineering
  models/        Poisson, ELO, xG, ensemble
  backtest/      Historical simulation and P&L accounting
  api/           FastAPI service exposing predictions
  cli/           Typer-based command-line entry points
  config/        Pydantic settings and YAML overlays
```

## Documentation map

| Document | Audience | What it covers |
| --- | --- | --- |
| [architecture.md](architecture.md) | All | System components, data flow, service boundaries |
| [data-pipeline.md](data-pipeline.md) | Data engineers | Sources, ingestion schedule, feature store |
| [algorithms.md](algorithms.md) | Quants, researchers | Poisson, ELO, xG, ensemble methods |
| [api-reference.md](api-reference.md) | Application developers | Module-level Python API |
| [getting-started.md](getting-started.md) | New contributors | Step-by-step local setup and first prediction |
| [configuration.md](configuration.md) | Operators | Environment, scheduling, deployment |

## Quick links

- Typical entry point for programmatic use: `seriea.models.ensemble.Ensemble`
- Typical entry point for the CLI: `python -m seriea predict --matchday 32`
- Typical HTTP endpoint: `GET /v1/predictions?home=Juventus&away=Inter`

## License and data attribution

See `LICENSE` in the repository root. Match data is sourced under the terms of
each upstream provider; consult `data-pipeline.md` for the full list.

---

Next: [architecture.md](architecture.md)
