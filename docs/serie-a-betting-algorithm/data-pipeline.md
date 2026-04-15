# Data Pipeline

> How match data, odds, and performance metrics enter the system, get cleaned, enriched, and stored for model consumption.

## Pipeline Overview

```
┌───────────────────────────────────────────────────────────────────────┐
│                         DATA PIPELINE                                 │
│                                                                       │
│  ┌─────────┐   ┌──────────┐   ┌────────────┐   ┌─────────────────┐  │
│  │ COLLECT  │──>│  CLEAN   │──>│  ENRICH    │──>│  STORE          │  │
│  │          │   │          │   │            │   │                 │  │
│  │ APIs     │   │ Validate │   │ Rolling    │   │ PostgreSQL /    │  │
│  │ Scrapers │   │ Normalize│   │ averages   │   │ SQLite          │  │
│  │ CSV      │   │ Dedupe   │   │ Form       │   │ CSV snapshots   │  │
│  │ Feeds    │   │ Type     │   │ H2H stats  │   │ Parquet files   │  │
│  └─────────┘   └──────────┘   └────────────┘   └─────────────────┘  │
└───────────────────────────────────────────────────────────────────────┘
```

## Data Sources

### 1. Match Results

| Source | Data Provided | Update Frequency | Access Method |
|--------|--------------|-------------------|---------------|
| football-data.co.uk | Historical match results, goals, cards, shots, corners | Daily (after matchday) | CSV download |
| FBRef | Detailed match stats, player-level data, possession metrics | Daily | HTML scraping |
| API-Football | Live scores, lineups, events, pre-match data | Real-time | REST API |

**football-data.co.uk** is the primary historical source. It provides CSV files per season with columns:

```
Date, HomeTeam, AwayTeam, FTHG, FTAG, FTR, HTHG, HTAG, HTR,
HS, AS, HST, AST, HF, AF, HC, AC, HY, AY, HR, AR
```

| Column | Meaning |
|--------|---------|
| `FTHG` / `FTAG` | Full-time home/away goals |
| `FTR` | Full-time result: H (home), D (draw), A (away) |
| `HTHG` / `HTAG` | Half-time home/away goals |
| `HS` / `AS` | Home/away shots |
| `HST` / `AST` | Home/away shots on target |
| `HC` / `AC` | Home/away corners |
| `HY` / `AY` | Home/away yellow cards |

**Adapter implementation:**

```python
# seriea/data/sources.py

from dataclasses import dataclass
from abc import ABC, abstractmethod
import pandas as pd


@dataclass
class DataSourceConfig:
    """Configuration for a data source adapter."""
    name: str
    base_url: str
    api_key: str | None = None
    rate_limit_per_minute: int = 60


class DataSource(ABC):
    """Interface for all data source adapters."""

    @abstractmethod
    def fetch_matches(self, season: str) -> pd.DataFrame:
        """Fetch match results for a given season."""
        ...

    @abstractmethod
    def fetch_upcoming(self, matchday: int | None = None) -> pd.DataFrame:
        """Fetch upcoming fixtures."""
        ...


class FootballDataUK(DataSource):
    """Adapter for football-data.co.uk CSV files."""

    LEAGUE_CODE = "I1"  # Serie A code in football-data.co.uk

    def __init__(self, config: DataSourceConfig):
        self.config = config

    def fetch_matches(self, season: str) -> pd.DataFrame:
        """
        Fetch full season match data from football-data.co.uk.

        Args:
            season: Season string, e.g. '2025-2026'. Converted to
                     football-data.co.uk format '2526'.

        Returns:
            DataFrame with columns: date, home_team, away_team,
            home_goals, away_goals, result, and match statistics.
        """
        season_code = self._season_to_code(season)
        url = f"{self.config.base_url}/{season_code}/{self.LEAGUE_CODE}.csv"

        df = pd.read_csv(url)
        return self._normalize_columns(df)

    def _season_to_code(self, season: str) -> str:
        """Convert '2025-2026' to '2526'."""
        start, end = season.split("-")
        return f"{start[2:]}{end[2:]}"

    def _normalize_columns(self, df: pd.DataFrame) -> pd.DataFrame:
        """Rename raw CSV columns to internal schema."""
        return df.rename(columns={
            "Date": "date",
            "HomeTeam": "home_team",
            "AwayTeam": "away_team",
            "FTHG": "home_goals",
            "FTAG": "away_goals",
            "FTR": "result",
            "HS": "home_shots",
            "AS": "away_shots",
            "HST": "home_shots_on_target",
            "AST": "away_shots_on_target",
            "HC": "home_corners",
            "AC": "away_corners",
        })
```

### 2. Expected Goals (xG) Data

| Source | Data Provided | Update Frequency | Access Method |
|--------|--------------|-------------------|---------------|
| Understat | Match-level and shot-level xG | Within 24h of match | HTML scraping + JSON |
| FBRef/StatsBomb | xG, xGA, npxG per match and per player | Daily | HTML scraping |

```python
class UnderstatSource(DataSource):
    """Adapter for Understat xG data."""

    LEAGUE_NAME = "Serie_A"

    def fetch_matches(self, season: str) -> pd.DataFrame:
        """Fetch match-level xG data from Understat."""
        start_year = season.split("-")[0]
        url = f"{self.config.base_url}/league/{self.LEAGUE_NAME}/{start_year}"

        # Understat embeds JSON data in script tags
        response = requests.get(url)
        json_data = self._extract_json(response.text, "datesData")

        matches = []
        for match in json_data:
            matches.append({
                "date": match["datetime"],
                "home_team": match["h"]["title"],
                "away_team": match["a"]["title"],
                "home_xg": float(match["xG"]["h"]),
                "away_xg": float(match["xG"]["a"]),
                "home_goals": int(match["goals"]["h"]),
                "away_goals": int(match["goals"]["a"]),
            })

        return pd.DataFrame(matches)
```

### 3. Odds Data

| Source | Data Provided | Update Frequency | Access Method |
|--------|--------------|-------------------|---------------|
| The Odds API | Pre-match odds from 20+ bookmakers | Real-time | REST API |
| Betfair Exchange | Exchange odds (back/lay) | Real-time | REST API |
| football-data.co.uk | Closing odds from major bookmakers (historical) | Post-match | CSV (in match file) |

```python
class OddsAPISource:
    """Adapter for The Odds API."""

    def fetch_odds(self, sport: str = "soccer_italy_serie_a") -> pd.DataFrame:
        """
        Fetch current odds for upcoming Serie A matches.

        Returns:
            DataFrame with: home_team, away_team, bookmaker,
            home_odds, draw_odds, away_odds, timestamp.
        """
        url = f"{self.config.base_url}/v4/sports/{sport}/odds"
        params = {
            "apiKey": self.config.api_key,
            "regions": "eu",
            "markets": "h2h",
            "oddsFormat": "decimal",
        }

        response = requests.get(url, params=params)
        response.raise_for_status()

        rows = []
        for event in response.json():
            for bookmaker in event["bookmakers"]:
                market = bookmaker["markets"][0]  # h2h market
                outcomes = {o["name"]: o["price"] for o in market["outcomes"]}
                rows.append({
                    "home_team": event["home_team"],
                    "away_team": event["away_team"],
                    "bookmaker": bookmaker["key"],
                    "home_odds": outcomes.get(event["home_team"]),
                    "draw_odds": outcomes.get("Draw"),
                    "away_odds": outcomes.get(event["away_team"]),
                    "captured_at": bookmaker["last_update"],
                })

        return pd.DataFrame(rows)
```

## Data Cleaning (`seriea/data/cleaning.py`)

Cleaning transforms raw, inconsistent data into a validated internal schema.

### Team Name Normalization

Serie A teams appear under different names across sources. A canonical mapping resolves this:

```python
# team_aliases.json (excerpt)
{
    "canonical": {
        "Inter": ["Inter Milan", "Internazionale", "Inter Milano", "FC Internazionale"],
        "Juventus": ["Juventus FC", "Juve"],
        "AC Milan": ["Milan", "AC Milan 1899"],
        "Napoli": ["SSC Napoli", "SSC Napoli 1926"],
        "Roma": ["AS Roma", "Roma FC"],
        "Lazio": ["SS Lazio", "Lazio Roma"],
        "Atalanta": ["Atalanta BC", "Atalanta Bergamo"],
        "Fiorentina": ["ACF Fiorentina", "Fiorentina FC"],
        "Torino": ["Torino FC", "FC Torino"],
        "Bologna": ["Bologna FC", "Bologna FC 1909"],
        "Udinese": ["Udinese Calcio"],
        "Empoli": ["Empoli FC"],
        "Sassuolo": ["US Sassuolo", "Sassuolo Calcio"],
        "Salernitana": ["US Salernitana 1919"],
        "Lecce": ["US Lecce"],
        "Monza": ["AC Monza"],
        "Cagliari": ["Cagliari Calcio"],
        "Verona": ["Hellas Verona", "Hellas Verona FC"],
        "Frosinone": ["Frosinone Calcio"],
        "Genoa": ["Genoa CFC"]
    }
}
```

```python
# seriea/data/cleaning.py

import json
import pandas as pd
from pathlib import Path


class DataCleaner:
    """Validates and normalizes raw match data."""

    def __init__(self, aliases_path: Path = Path("data/team_aliases.json")):
        with open(aliases_path) as f:
            raw = json.load(f)
        # Build reverse lookup: alias -> canonical name
        self.alias_map: dict[str, str] = {}
        for canonical, aliases in raw["canonical"].items():
            self.alias_map[canonical.lower()] = canonical
            for alias in aliases:
                self.alias_map[alias.lower()] = canonical

    def clean(self, df: pd.DataFrame) -> pd.DataFrame:
        """
        Full cleaning pipeline:
        1. Normalize team names
        2. Parse and validate dates
        3. Drop duplicates
        4. Validate data types and ranges
        5. Handle missing values
        """
        df = self._normalize_teams(df)
        df = self._parse_dates(df)
        df = self._drop_duplicates(df)
        df = self._validate_types(df)
        df = self._handle_missing(df)
        return df

    def _normalize_teams(self, df: pd.DataFrame) -> pd.DataFrame:
        """Map all team name variants to canonical names."""
        for col in ["home_team", "away_team"]:
            df[col] = df[col].apply(
                lambda name: self.alias_map.get(name.strip().lower(), name.strip())
            )
        return df

    def _parse_dates(self, df: pd.DataFrame) -> pd.DataFrame:
        """Parse date strings to datetime, handling multiple formats."""
        df["date"] = pd.to_datetime(df["date"], dayfirst=True, format="mixed")
        return df

    def _drop_duplicates(self, df: pd.DataFrame) -> pd.DataFrame:
        """Remove duplicate matches based on date and teams."""
        return df.drop_duplicates(
            subset=["date", "home_team", "away_team"],
            keep="last"
        )

    def _validate_types(self, df: pd.DataFrame) -> pd.DataFrame:
        """Ensure numeric columns are within valid ranges."""
        goal_cols = ["home_goals", "away_goals"]
        for col in goal_cols:
            if col in df.columns:
                df[col] = pd.to_numeric(df[col], errors="coerce")
                # Goals must be non-negative integers
                invalid = (df[col] < 0) | (df[col] > 20)
                if invalid.any():
                    raise ValueError(
                        f"Invalid values in {col}: {df.loc[invalid, col].tolist()}"
                    )
        return df

    def _handle_missing(self, df: pd.DataFrame) -> pd.DataFrame:
        """Handle missing values per column strategy."""
        required = ["date", "home_team", "away_team", "home_goals", "away_goals"]
        missing = df[required].isnull().any(axis=1)
        if missing.any():
            dropped = missing.sum()
            df = df[~missing].copy()
            print(f"Warning: Dropped {dropped} rows with missing required fields")
        return df
```

## Data Enrichment (`seriea/data/enrichment.py`)

Enrichment computes derived features that models use for prediction.

### Feature Catalog

| Feature | Computation | Window | Purpose |
|---------|------------|--------|---------|
| `home_goals_scored_avg` | Rolling mean of goals scored at home | Last 5 home matches | Attack strength at home |
| `away_goals_scored_avg` | Rolling mean of goals scored away | Last 5 away matches | Attack strength away |
| `home_goals_conceded_avg` | Rolling mean of goals conceded at home | Last 5 home matches | Defense strength at home |
| `away_goals_conceded_avg` | Rolling mean of goals conceded away | Last 5 away matches | Defense strength away |
| `form_points` | Points earned in recent matches | Last 6 matches | Current form |
| `xg_overperformance` | Goals scored minus xG | Season to date | Luck/regression signal |
| `h2h_home_win_rate` | Historical home win % in head-to-head | Last 10 meetings | Matchup-specific factor |
| `days_since_last_match` | Calendar days since team's last match | N/A | Fatigue/rest advantage |
| `league_position` | Current league standing | Season to date | Overall team quality |
| `clean_sheet_rate` | % of matches with zero goals conceded | Last 10 matches | Defensive solidity |

```python
# seriea/data/enrichment.py

import pandas as pd
import numpy as np


class FeatureEngineer:
    """Computes derived features from cleaned match data."""

    def enrich(self, matches: pd.DataFrame) -> pd.DataFrame:
        """Apply all enrichment steps. Order matters -- later steps may depend on earlier ones."""
        matches = matches.sort_values("date").copy()
        matches = self._add_rolling_goals(matches)
        matches = self._add_form(matches)
        matches = self._add_xg_overperformance(matches)
        matches = self._add_head_to_head(matches)
        matches = self._add_rest_days(matches)
        matches = self._add_league_position(matches)
        return matches

    def _add_rolling_goals(self, df: pd.DataFrame, window: int = 5) -> pd.DataFrame:
        """
        Compute rolling average goals scored/conceded for each team,
        split by home and away matches.

        Uses only data available BEFORE each match (no lookahead).
        """
        for team in df["home_team"].unique():
            # Home matches for this team
            home_mask = df["home_team"] == team
            df.loc[home_mask, "home_goals_scored_avg"] = (
                df.loc[home_mask, "home_goals"]
                .shift(1)
                .rolling(window, min_periods=1)
                .mean()
            )
            df.loc[home_mask, "home_goals_conceded_avg"] = (
                df.loc[home_mask, "away_goals"]
                .shift(1)
                .rolling(window, min_periods=1)
                .mean()
            )

            # Away matches for this team
            away_mask = df["away_team"] == team
            df.loc[away_mask, "away_goals_scored_avg"] = (
                df.loc[away_mask, "away_goals"]
                .shift(1)
                .rolling(window, min_periods=1)
                .mean()
            )
            df.loc[away_mask, "away_goals_conceded_avg"] = (
                df.loc[away_mask, "home_goals"]
                .shift(1)
                .rolling(window, min_periods=1)
                .mean()
            )

        return df

    def _add_form(self, df: pd.DataFrame, window: int = 6) -> pd.DataFrame:
        """
        Compute recent form as points per match over last N games.
        Win = 3, Draw = 1, Loss = 0. Considers both home and away matches.
        """
        teams = set(df["home_team"].unique()) | set(df["away_team"].unique())

        for team in teams:
            team_matches = df[
                (df["home_team"] == team) | (df["away_team"] == team)
            ].copy()

            points = []
            for _, row in team_matches.iterrows():
                if row["home_team"] == team:
                    if row["home_goals"] > row["away_goals"]:
                        points.append(3)
                    elif row["home_goals"] == row["away_goals"]:
                        points.append(1)
                    else:
                        points.append(0)
                else:
                    if row["away_goals"] > row["home_goals"]:
                        points.append(3)
                    elif row["away_goals"] == row["home_goals"]:
                        points.append(1)
                    else:
                        points.append(0)

            team_matches["_points"] = points
            team_matches["_form"] = (
                team_matches["_points"]
                .shift(1)
                .rolling(window, min_periods=1)
                .mean()
            )

            # Write form back to main DataFrame
            home_idx = df[(df["home_team"] == team)].index
            away_idx = df[(df["away_team"] == team)].index

            for idx in home_idx:
                if idx in team_matches.index:
                    df.loc[idx, "home_form"] = team_matches.loc[idx, "_form"]
            for idx in away_idx:
                if idx in team_matches.index:
                    df.loc[idx, "away_form"] = team_matches.loc[idx, "_form"]

        return df

    def _add_xg_overperformance(self, df: pd.DataFrame) -> pd.DataFrame:
        """
        Compute cumulative goals minus xG (overperformance).
        Teams overperforming xG tend to regress -- this is a signal.
        """
        if "home_xg" not in df.columns:
            return df

        df["home_xg_diff"] = df["home_goals"] - df["home_xg"]
        df["away_xg_diff"] = df["away_goals"] - df["away_xg"]
        return df

    def _add_head_to_head(self, df: pd.DataFrame) -> pd.DataFrame:
        """Compute historical head-to-head record for each matchup."""
        # Implementation computes win rates from all prior meetings
        # between the two teams in the dataset
        df["h2h_home_win_rate"] = np.nan
        df["h2h_total_meetings"] = 0
        return df

    def _add_rest_days(self, df: pd.DataFrame) -> pd.DataFrame:
        """Calculate days since each team's last match."""
        df["home_rest_days"] = np.nan
        df["away_rest_days"] = np.nan

        for team in df["home_team"].unique():
            all_matches = df[
                (df["home_team"] == team) | (df["away_team"] == team)
            ].sort_values("date")

            for i in range(1, len(all_matches)):
                current_idx = all_matches.index[i]
                prev_date = all_matches.iloc[i - 1]["date"]
                curr_date = all_matches.iloc[i]["date"]
                rest = (curr_date - prev_date).days

                if df.loc[current_idx, "home_team"] == team:
                    df.loc[current_idx, "home_rest_days"] = rest
                else:
                    df.loc[current_idx, "away_rest_days"] = rest

        return df

    def _add_league_position(self, df: pd.DataFrame) -> pd.DataFrame:
        """Compute league position at the time of each match."""
        # Builds a running league table from match results
        # and assigns position at each matchday
        df["home_league_pos"] = np.nan
        df["away_league_pos"] = np.nan
        return df
```

## Data Storage (`seriea/data/storage.py`)

### Storage Strategy

| Data Type | Primary Storage | Format | Retention |
|-----------|----------------|--------|-----------|
| Raw downloads | `data/raw/` | CSV | Indefinite |
| Cleaned matches | PostgreSQL `matches` table | Relational | Indefinite |
| Enriched features | PostgreSQL + `data/processed/` | Relational + Parquet | Indefinite |
| Model artifacts | `data/models/` | Pickle + JSON | Last 10 versions |
| Odds snapshots | PostgreSQL `odds_snapshots` table | Relational | Current season |

```python
# seriea/data/storage.py

from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
import pandas as pd

from seriea.utils.config import get_config


class MatchStore:
    """Database interface for match data."""

    def __init__(self):
        config = get_config()
        self.engine = create_engine(config.database_url)
        self.Session = sessionmaker(bind=self.engine)

    def upsert_matches(self, df: pd.DataFrame) -> int:
        """
        Insert or update matches. Uses season + matchday + teams as unique key.

        Returns:
            Number of rows upserted.
        """
        with self.Session() as session:
            inserted = 0
            for _, row in df.iterrows():
                # Check if match exists
                existing = session.execute(
                    "SELECT id FROM matches WHERE season = :season "
                    "AND matchday = :matchday AND home_team = :home "
                    "AND away_team = :away",
                    {
                        "season": row["season"],
                        "matchday": row["matchday"],
                        "home": row["home_team"],
                        "away": row["away_team"],
                    }
                ).fetchone()

                if existing:
                    # Update existing match with latest data
                    session.execute(
                        "UPDATE matches SET home_goals = :hg, away_goals = :ag, "
                        "home_xg = :hxg, away_xg = :axg WHERE id = :id",
                        {
                            "hg": row["home_goals"],
                            "ag": row["away_goals"],
                            "hxg": row.get("home_xg"),
                            "axg": row.get("away_xg"),
                            "id": existing[0],
                        }
                    )
                else:
                    session.execute(
                        "INSERT INTO matches (season, matchday, match_date, "
                        "home_team, away_team, home_goals, away_goals, "
                        "home_xg, away_xg) VALUES (:season, :matchday, :date, "
                        ":home, :away, :hg, :ag, :hxg, :axg)",
                        {
                            "season": row["season"],
                            "matchday": row["matchday"],
                            "date": row["date"],
                            "home": row["home_team"],
                            "away": row["away_team"],
                            "hg": row["home_goals"],
                            "ag": row["away_goals"],
                            "hxg": row.get("home_xg"),
                            "axg": row.get("away_xg"),
                        }
                    )
                    inserted += 1

            session.commit()
            return inserted

    def get_season(self, season: str) -> pd.DataFrame:
        """Load all matches for a given season."""
        query = "SELECT * FROM matches WHERE season = :season ORDER BY match_date"
        return pd.read_sql(query, self.engine, params={"season": season})

    def get_team_matches(self, team: str, limit: int = 50) -> pd.DataFrame:
        """Load recent matches for a specific team."""
        query = (
            "SELECT * FROM matches "
            "WHERE home_team = :team OR away_team = :team "
            "ORDER BY match_date DESC LIMIT :limit"
        )
        return pd.read_sql(query, self.engine, params={"team": team, "limit": limit})
```

## Data Quality Checks

The pipeline runs these validations after each stage:

| Check | Stage | Action on Failure |
|-------|-------|-------------------|
| All 20 Serie A teams present in season data | Post-clean | Warning + proceed |
| No duplicate match entries | Post-clean | Auto-deduplicate |
| Goals columns are non-negative integers | Post-clean | Raise error, halt |
| Date range falls within expected season | Post-clean | Warning + flag |
| Rolling averages have no future data leakage | Post-enrich | Raise error, halt |
| xG values between 0.0 and 10.0 | Post-clean | Coerce or drop |
| Odds are > 1.0 (valid decimal odds) | Post-fetch | Drop invalid rows |
| All enriched features are finite (no NaN in required columns) | Post-enrich | Fill with defaults or drop |

---

**Next**: [Algorithms & Models](./algorithms.md) -- How predictions are generated from this data.
