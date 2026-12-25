# v7_fixed_lowvol_only

*DIAGNOSTIC (combination check). Fixed score, equal weights: LowVol; base universe, inverse-vol weights, 90% stocks + 10% cash.*

Last run 2026-12-03 23:11 (settings version 7 of this test). Ranked 9 of 14 tests on the leaderboard by walk-forward Sharpe. **Not investment advice:** a historical simulation, net of assumed costs.

## The idea

* Candidate signals: `beta` (LowVol, low is good), `ivol` (LowVol, low is good), `vol36` (LowVol, low is good); each also tested relative to its own industry.
* Signals chosen on **1990-2002**; tested once on **2003-2025**.
* Portfolio: 50 stocks, inverse_vol weights, at most 5% each, at most 25% of names per Fama-French industry, $1.0M daily volume floor, inverse-volatility weights use 36 months of past returns, 90% stocks and 10% cash (no ETFs); costs 20 bps per side traded + 10 bps a year.

## Headline numbers (the portfolio: 90% stocks + 10% cash, net of costs)

| period | years | return/yr (net) | Sharpe | volatility | max drawdown | edge vs universe | universe return | benchmark return | benchmark Sharpe |
|---|---|---|---|---|---|---|---|---|---|
| Build (recipe fixed in advance) | 1990-2002 | 10.9% | 0.63 | 10.1% | -15.2% | 0.2% (t 0.05) | 9.6% | 9.6% | 0.38 |
| Test (held out from the signal tests) | 2003-2025 | 7.2% | 0.63 | 9.1% | -24.6% | -4.2% (t -1.46) | 10.3% | 11.3% | 0.71 |
| All years, one continuous portfolio | 1976-2025 | 10.5% | 0.63 | 10.1% | -24.6% | -2.2% (t -1.24) | 11.7% | 12.1% | 0.56 |
| Walk-forward = fixed recipe (in-sample) | 2003-2025 | 7.2% | 0.63 | 9.1% | -24.6% | -4.2% (t -1.46) | 10.3% | 11.3% | 0.71 |

This test uses a **fixed recipe** (signals named in the settings), so its walk-forward row is simply the frozen strategy on the test years. The recipe was chosen after comparing results on these years (and on the pre-sample years), so no row here is free of hindsight; the build row is the least reliable. For an estimate that also chooses the recipe with past data only, see `checks_robustness.ipynb` (check 4).

**Benchmark columns:** the main benchmark is the S&P 500 (SPY's total return) from February 1993. SPY did not exist before, so for earlier months it is the US stock market (Ken French), which tracks the S&P 500 closely. The test and walk-forward rows (2003-2025) are pure S&P 500; the build row (1990-2002) and the all-years row use the US market up to January 1993.

## Signals: kept and dropped

| signal | family | t (NW) | verdict |
|---|---|---|---|
| beta | LowVol | 1.24 | dropped: fails R2 t >= min_t |
| ivol | LowVol | 1.52 | dropped: fails R2 t >= min_t |
| vol36 | LowVol | 1.44 | dropped: fails R2 t >= min_t |
| beta_n | LowVol | 1.90 | dropped: fails R2 t >= min_t |
| ivol_n | LowVol | 2.43 | dropped: redundant (same bet as a stronger signal) |
| vol36_n | LowVol | 2.49 | kept |

**Score:** 100% x LowVol (vol36). signals named in the settings cell (rule skipped).

## Test verdict: 1 of 4 criteria met (not passed)

| criterion | result | met |
|---|---|---|
| C1 portfolio beats the main benchmark | 7.2% vs 11.3% | NO |
| C2 portfolio beats the equal-weighted universe | 7.2% vs 10.3% | NO |
| C3 Sharpe at least the declared share of the build Sharpe | 0.63 vs 0.63 (needs 0.31) | YES |
| C4 beats the universe in enough years | 8 of 23 years (needs 12) | NO |

* Against the main benchmark: -4.5% a year (Newey-West t -1.99); Sharpe 0.63 vs 0.71 (whether that difference is significant is tested in checks_robustness.ipynb). The same stocks fully invested return 7.8% a year, so the 10% cash costs about 0.6% a year.
* C4 margin: -4 years over the threshold (8 of 23).
* Against the value-weighted universe (closer in company size to the picks than the equal-weighted one): 7.2% vs 11.6% a year, edge -4.8% a year (t -2.07), ahead in 8 of 23 years.

## What the portfolio is made of (test years, stocks only)

Market beta 0.56, size (SMB) 0.05, value (HML) 0.03, profitability (RMW) 0.21, investment (CMA) 0.25, momentum (UMD) 0.09; alpha -0.3% a year (t -0.18), R-squared 0.63. A beta above 1 or a large size or value loading is a style bet, not skill; an alpha with |t| under 2 is not evidence of skill.

## With and without costs (and against the main benchmark)

Every other number on this page is net of costs (20 bps per side traded + 10 bps a year). The same portfolio without any costs (the universe and the S&P 500 carry no trading costs in either version):

| period | version | return/yr | Sharpe | volatility | max drawdown | edge vs universe | alpha/yr 6-factor | benchmark | tracking error vs benchmark | information ratio vs benchmark |
|---|---|---|---|---|---|---|---|---|---|---|
| Build (recipe fixed in advance) 1990-2002 | with costs | 10.9% | 0.63 | 10.1% | -15.2% | 0.2% (t 0.05) | -2.4% (t -1.59) | US market to Jan 1993, then S&P 500 (SPY) | 11.8% | 0.05 |
| Build (recipe fixed in advance) 1990-2002 | no costs | 11.2% | 0.66 | 10.1% | -14.9% | 0.5% (t 0.13) | -2.1% (t -1.38) | US market to Jan 1993, then S&P 500 (SPY) | 11.8% | 0.07 |
| Test (held out from the signal tests) 2003-2025 | with costs | 7.2% | 0.63 | 9.1% | -24.6% | -4.2% (t -1.46) | -0.2% (t -0.17) | S&P 500 (SPY) | 9.6% | -0.47 |
| Test (held out from the signal tests) 2003-2025 | no costs | 7.5% | 0.66 | 9.0% | -24.2% | -3.9% (t -1.36) | 0.1% (t 0.07) | S&P 500 (SPY) | 9.6% | -0.44 |
| Pre-sample (seen when versions were compared) 1976-1989 | with costs | 15.7% | 0.64 | 11.4% | -17.3% | -1.1% (t -0.45) | 1.9% (t 1.21) | US market (Ken French) | 8.7% | -0.09 |
| Pre-sample (seen when versions were compared) 1976-1989 | no costs | 16.0% | 0.66 | 11.5% | -17.3% | -0.9% (t -0.36) | 2.2% (t 1.40) | US market (Ken French) | 8.7% | -0.06 |
| All years, one continuous portfolio 1976-2025 | with costs | 10.5% | 0.63 | 10.1% | -24.6% | -2.2% (t -1.24) | -0.8% (t -0.96) | US market to Jan 1993, then S&P 500 (SPY) | 10.0% | -0.21 |
| All years, one continuous portfolio 1976-2025 | no costs | 10.8% | 0.66 | 10.1% | -24.2% | -1.9% (t -1.09) | -0.5% (t -0.61) | US market to Jan 1993, then S&P 500 (SPY) | 10.0% | -0.18 |
| Walk-forward = fixed recipe (not hindsight-free) 2003-2025 | with costs | 7.2% | 0.63 | 9.1% | -24.6% | -4.2% (t -1.46) | -0.2% (t -0.17) | S&P 500 (SPY) | 9.6% | -0.47 |
| Walk-forward = fixed recipe (not hindsight-free) 2003-2025 | no costs | 7.5% | 0.66 | 9.0% | -24.2% | -3.9% (t -1.36) | 0.1% (t 0.07) | S&P 500 (SPY) | 9.6% | -0.44 |

Test criteria met: **1 of 4 with costs, 1 of 4 without costs.**

## Charts

![growth of $1](charts/growth_of_1.png)

![return by year](charts/returns_by_year.png)

![walk-forward](charts/walk_forward.png)

## Holdings preview

50 stocks from the 2026-11-30 snapshot (a preview: refresh the data before ordering). Median firm value $28,603M; 10% under $1 billion; most common Fama-French industries: Utils (12), Money (12), Other (5). Full list: `holdings_preview.csv`.

## Files in this folder

* `summary.md`: this page
* `results.xlsx`: every table (start with its 'Read me' sheet)
* `charts/`: the charts above
* `holdings_preview.csv`: the stock list with dollars and shares
* `strategy_spec.json`: the frozen score definition