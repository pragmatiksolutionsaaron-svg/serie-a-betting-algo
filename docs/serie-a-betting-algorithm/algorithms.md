# Algorithms

This document describes the statistical models that produce match outcome
probabilities. Each model implements the `seriea.models.base.Predictor`
protocol and can be used standalone; in practice the ensemble combines them.

## Notation

- `H`, `A`: home and away teams
- `λ_H`, `λ_A`: expected goals for the home and away side
- `P(h, a)`: probability of a final score with `h` home goals and `a` away goals
- `p_home`, `p_draw`, `p_away`: probabilities of the three match outcomes

## 1. Poisson goals model

The classical Maher (1982) approach treats home and away goals as
independent Poisson draws:

```
P(h, a) = Poisson(h; λ_H) * Poisson(a; λ_A)
```

where

```
λ_H = exp(α + attack_H + defense_A + home_advantage)
λ_A = exp(α + attack_A + defense_H)
```

Attack and defense strengths are fit by maximum likelihood over a rolling
window of recent matches. Outcome probabilities are obtained by summing
`P(h, a)` over the relevant regions of the `(h, a)` grid (truncated at 10
goals per side, which covers > 99.99% of the mass empirically).

### Dixon–Coles correction

The independence assumption is too strong for low-scoring games, which are
slightly more correlated than Poisson predicts. We apply the Dixon–Coles
(1997) correction, multiplying the joint distribution by a factor `τ(h, a)`
that adjusts the `0-0`, `1-0`, `0-1`, and `1-1` cells. The correction
parameter `ρ` is fit jointly with the attack/defense strengths.

### Implementation

```python
from seriea.models.poisson import DixonColesPoisson

model = DixonColesPoisson(half_life_days=180)
model.fit(training_frame)
proba = model.predict_proba(home="Juventus", away="Inter")
# {'home_win': 0.41, 'draw': 0.28, 'away_win': 0.31}
```

Matches are weighted by `exp(-ln(2) * age_days / half_life_days)` so that
recent form counts more than ancient history.

## 2. ELO ratings

A light-weight rating system used as a feature and as a standalone
predictor. After each match, ratings update as:

```
R'_H = R_H + K * (S_H - E_H)
R'_A = R_A + K * (S_A - E_A)
```

where

- `S_H ∈ {1, 0.5, 0}` is the actual result from the home team's perspective,
- `E_H = 1 / (1 + 10 ** (-(R_H + HFA - R_A) / 400))` is the expected result,
- `HFA` is the home-field advantage (default `+65` rating points),
- `K` is the learning rate, scaled by goal margin:
  `K = K_base * log(1 + |h - a|) * (2.2 / (2.2 + |R_H - R_A| / 1000))`.

The rating differential maps to an outcome distribution via a trained
ordinal logistic regression on the historical `(R_H - R_A, result)` pairs,
which is what lets ELO produce draw probabilities rather than just a
binary home-vs-away split.

### Implementation

```python
from seriea.models.elo import EloModel

model = EloModel(k_base=20, home_field_advantage=65)
model.fit(training_frame)
```

## 3. Expected goals (xG) regression

A gradient-boosted regressor trained to predict each side's *expected goals*
from pre-match features (rolling form, rest days, lineup strength, market
odds). The point estimates `λ_H` and `λ_A` are then fed through the same
Poisson grid as the Maher model to produce outcome probabilities.

The intent of this predictor is to complement the Poisson model: where Maher
uses only team identity and recent scoring, the xG model can react to
injuries, squad rotation, and market signals.

### Features

| Feature | Source |
| --- | --- |
| Rolling xG for / against (last 6) | Feature pipeline stage 3 |
| Rolling shots for / against (last 6) | Feature pipeline stage 3 |
| Rest days | Feature pipeline stage 2 |
| ELO differential | Feature pipeline stage 4 |
| Market-implied probability | Feature pipeline stage 5 |
| Home / away flag | Trivial |

### Training

```python
from seriea.models.xg import XGModel

model = XGModel(n_estimators=400, max_depth=5, learning_rate=0.05)
model.fit(training_frame)
```

## 4. Ensemble

The ensemble is a *stacked generalizer*. At training time, each base model's
out-of-fold predictions on the training set are used as input features to a
logistic regression meta-learner whose target is the true outcome. At
prediction time, the base models score the new fixture and the meta-learner
produces the final probability distribution.

```
                      +----------+
       +------------->|  Poisson | --+
       |              +----------+   |
  fixture              +--------+    v
  features ---------->|  ELO    |--> [meta-learner] -> p_home, p_draw, p_away
       |              +---------+    ^
       |              +----------+   |
       +------------->|    xG    | --+
                      +----------+
```

The meta-learner's coefficients are a useful diagnostic: if one base model
receives near-zero weight, it has become redundant and can be retired.

### Calibration

After stacking, a Platt scaling step is applied to guarantee that predicted
probabilities are well-calibrated (Brier-score minimizing). Calibration is
validated on a held-out season before the model version is promoted to
production.

## 5. From probabilities to stakes

Given a probability `p` and decimal odds `o`, the Kelly fraction is:

```
f* = (p * o - 1) / (o - 1)
```

The system uses *fractional Kelly* (default `0.25 * f*`) to mitigate model
error. Stakes are also capped by an absolute per-match limit and a
per-matchday bankroll percentage limit. The bet is only recommended if:

1. Edge `p - 1/o > threshold` (default `0.03`).
2. Model confidence (meta-learner entropy) is below a cutoff.
3. The bankroll circuit-breaker (see [architecture.md](architecture.md))
   has not tripped.

## Evaluation metrics

The backtest engine tracks:

- **Brier score** (lower is better; a constant-probability baseline scores
  ~0.20 on three-way football outcomes; good models reach ~0.19).
- **Log-loss** (used as the primary training objective).
- **ROI** against the closing odds on the recommended bets.
- **Maximum drawdown** in bankroll units.

Benchmarks against the implied market probabilities are the honest point of
comparison: beating the fair odds is hard, and any model that does not
materially outperform them after costs should not be deployed.

---

Next: [api-reference.md](api-reference.md)
