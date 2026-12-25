# v14_fixed_v13_min_variance

*v13 (v6 score, size-neutral picking, GICS sector cap) with minimum-variance stock weights: Ledoit-Wolf covariance of 36 monthly returns, 0.5%-5% per stock, GICS sector at most 25%; 90% stocks + 10% cash.*

Last run 2026-12-03 23:18 (settings version 1 of this test). Ranked 2 of 14 tests on the leaderboard by walk-forward Sharpe. **Not investment advice:** a historical simulation, net of assumed costs.

## The idea

* Candidate signals: `bm_cur` (Value, high is good), `sp_cur` (Value, high is good), `ep` (Value, high is good), `cfp` (Value, high is good), `ebitda_ev` (Value, high is good), `dy` (Value, high is good), `op` (Profitability, high is good), `gp` (Profitability, high is good), `roa` (Profitability, high is good), `accruals` (Profitability, high is good), `roe` (Profitability, high is good), `pm` (Profitability, high is good), `gm` (Profitability, high is good), `cop` (Profitability, high is good), `ebitda_at` (Profitability, high is good), `dgp` (Profitability, high is good), `roa_vol5` (Profitability, low is good), `ato` (Profitability, high is good), `lev` (Profitability, low is good), `icov` (Profitability, high is good), `ltrev` (Value, low is good), `beta` (LowVol, low is good), `ivol` (LowVol, low is good), `opl` (Profitability, high is good), `cash_at` (Profitability, high is good), `roic` (Profitability, high is good), `mlev` (Value, high is good), `netpay` (Value, high is good), `mom12_2` (Momentum, high is good), `mom6_2` (Momentum, high is good), `indmom` (Momentum, high is good), `vol36` (LowVol, low is good); each also tested relative to its own industry.
* Signals chosen on **1990-2002**; tested once on **2003-2025**.
* Portfolio: 50 stocks, min_variance weights, at most 5% each, at most 25% of names and of the stock weight per GICS sector, $1.0M daily volume floor, 90% stocks and 10% cash (no ETFs); costs 20 bps per side traded + 10 bps a year.

## Headline numbers (the portfolio: 90% stocks + 10% cash, net of costs)

| period | years | return/yr (net) | Sharpe | volatility | max drawdown | edge vs universe | universe return | benchmark return | benchmark Sharpe |
|---|---|---|---|---|---|---|---|---|---|
| Build (recipe fixed in advance) | 1990-2002 | 12.4% | 0.67 | 11.8% | -17.8% | 1.7% (t 0.59) | 9.6% | 9.6% | 0.38 |
| Test (held out from the signal tests) | 2003-2025 | 10.4% | 0.79 | 11.2% | -32.8% | -1.0% (t -0.42) | 10.3% | 11.3% | 0.71 |
| All years, one continuous portfolio | 1976-2025 | 13.1% | 0.75 | 11.8% | -33.0% | 0.3% (t 0.24) | 11.7% | 12.1% | 0.56 |
| Walk-forward = fixed recipe (in-sample) | 2003-2025 | 10.4% | 0.79 | 11.2% | -33.0% | -1.0% (t -0.43) | 10.3% | 11.3% | 0.71 |

This test uses a **fixed recipe** (signals named in the settings), so its walk-forward row is simply the frozen strategy on the test years. The recipe was chosen after comparing results on these years (and on the pre-sample years), so no row here is free of hindsight; the build row is the least reliable. For an estimate that also chooses the recipe with past data only, see `checks_robustness.ipynb` (check 4).

**Benchmark columns:** the main benchmark is the S&P 500 (SPY's total return) from February 1993. SPY did not exist before, so for earlier months it is the US stock market (Ken French), which tracks the S&P 500 closely. The test and walk-forward rows (2003-2025) are pure S&P 500; the build row (1990-2002) and the all-years row use the US market up to January 1993.

## Signals: kept and dropped

| signal | family | t (NW) | verdict |
|---|---|---|---|
| bm_cur | Value | 1.29 | dropped: fails R2 t >= min_t |
| sp_cur | Value | 1.09 | dropped: fails R2 t >= min_t, R4 both halves |
| ep | Value | 1.31 | dropped: fails R2 t >= min_t |
| cfp | Value | 1.44 | dropped: fails R2 t >= min_t |
| ebitda_ev | Value | 1.75 | dropped: fails R2 t >= min_t |
| dy | Value | 1.54 | dropped: fails R2 t >= min_t |
| op | Profitability | 1.73 | dropped: fails R2 t >= min_t |
| gp | Profitability | 1.39 | dropped: fails R2 t >= min_t |
| roa | Profitability | 0.80 | dropped: fails R2 t >= min_t, R4 both halves |
| accruals | Profitability | -0.91 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| roe | Profitability | 1.72 | dropped: fails R2 t >= min_t |
| pm | Profitability | 1.28 | dropped: fails R2 t >= min_t |
| gm | Profitability | 0.53 | dropped: fails R2 t >= min_t |
| cop | Profitability | 0.89 | dropped: fails R2 t >= min_t |
| ebitda_at | Profitability | 1.17 | dropped: fails R2 t >= min_t |
| dgp | Profitability | 0.48 | dropped: fails R2 t >= min_t, R4 both halves |
| roa_vol5 | Profitability | 1.49 | dropped: fails R2 t >= min_t |
| ato | Profitability | 0.44 | dropped: fails R2 t >= min_t, R4 both halves |
| lev | Profitability | -0.74 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| icov | Profitability | -0.16 | dropped: fails R1 sign, R2 t >= min_t, R5 Sharpe beats universe |
| ltrev | Value | 3.02 | dropped: fails R3 coverage |
| beta | LowVol | 1.24 | dropped: fails R2 t >= min_t |
| ivol | LowVol | 1.52 | dropped: fails R2 t >= min_t |
| opl | Profitability | -0.02 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| cash_at | Profitability | -0.85 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| roic | Profitability | 1.11 | dropped: fails R2 t >= min_t |
| mlev | Value | 1.60 | dropped: fails R2 t >= min_t |
| netpay | Value | 2.56 | dropped: the other version of this signal has the higher t |
| mom12_2 | Momentum | 0.63 | dropped: fails R2 t >= min_t |
| mom6_2 | Momentum | 0.74 | dropped: fails R2 t >= min_t |
| indmom | Momentum | -1.02 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| vol36 | LowVol | 1.44 | dropped: fails R2 t >= min_t |
| bm_cur_n | Value | 1.08 | dropped: fails R2 t >= min_t, R4 both halves |
| sp_cur_n | Value | 1.78 | dropped: fails R2 t >= min_t |
| ep_n | Value | 1.77 | dropped: fails R2 t >= min_t, R4 both halves |
| cfp_n | Value | 1.44 | dropped: fails R2 t >= min_t |
| ebitda_ev_n | Value | 1.93 | dropped: fails R2 t >= min_t |
| dy_n | Value | 1.96 | dropped: fails R2 t >= min_t |
| op_n | Profitability | 2.54 | kept |
| gp_n | Profitability | 2.16 | kept |
| roa_n | Profitability | 0.66 | dropped: fails R2 t >= min_t, R4 both halves |
| accruals_n | Profitability | 0.15 | dropped: fails R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| roe_n | Profitability | 2.13 | kept |
| pm_n | Profitability | -0.65 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| gm_n | Profitability | 1.23 | dropped: fails R2 t >= min_t |
| cop_n | Profitability | 1.14 | dropped: fails R2 t >= min_t |
| ebitda_at_n | Profitability | 1.09 | dropped: fails R2 t >= min_t, R4 both halves |
| dgp_n | Profitability | 0.46 | dropped: fails R2 t >= min_t, R4 both halves |
| roa_vol5_n | Profitability | 2.17 | kept |
| ato_n | Profitability | 1.09 | dropped: fails R2 t >= min_t |
| lev_n | Profitability | -0.65 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| icov_n | Profitability | -0.02 | dropped: fails R1 sign, R2 t >= min_t, R5 Sharpe beats universe |
| ltrev_n | Value | 3.17 | dropped: fails R3 coverage |
| beta_n | LowVol | 1.90 | dropped: fails R2 t >= min_t |
| ivol_n | LowVol | 2.43 | dropped: redundant (same bet as a stronger signal) |
| opl_n | Profitability | 0.79 | dropped: fails R2 t >= min_t, R4 both halves |
| cash_at_n | Profitability | -1.17 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| roic_n | Profitability | 1.68 | dropped: fails R2 t >= min_t |
| mlev_n | Value | 1.49 | dropped: fails R2 t >= min_t |
| netpay_n | Value | 4.30 | kept |
| mom12_2_n | Momentum | 0.68 | dropped: fails R2 t >= min_t |
| mom6_2_n | Momentum | 1.34 | dropped: fails R2 t >= min_t |
| indmom_n | Momentum | -0.47 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| vol36_n | LowVol | 2.49 | kept |

**Score:** 25% x Value (bm_cur_n, cfp_n) + 25% x Profitability (gp_n, op_n) + 25% x Momentum (mom12_2) + 25% x LowVol (vol36). signals named in the settings cell (rule skipped).

## Test verdict: 3 of 4 criteria met (not passed)

| criterion | result | met |
|---|---|---|
| C1 portfolio beats the main benchmark | 10.4% vs 11.3% | NO |
| C2 portfolio beats the equal-weighted universe | 10.4% vs 10.3% | YES |
| C3 Sharpe at least the declared share of the build Sharpe | 0.79 vs 0.67 (needs 0.34) | YES |
| C4 beats the universe in enough years | 14 of 23 years (needs 12) | YES |

* Against the main benchmark: -1.3% a year (Newey-West t -0.80); Sharpe 0.79 vs 0.71 (whether that difference is significant is tested in checks_robustness.ipynb). The same stocks fully invested return 11.3% a year, so the 10% cash costs about 0.9% a year.
* C4 margin: +2 years over the threshold (14 of 23).
* Against the value-weighted universe (closer in company size to the picks than the equal-weighted one): 10.4% vs 11.6% a year, edge -1.6% a year (t -0.99), ahead in 8 of 23 years.

## What the portfolio is made of (test years, stocks only)

Market beta 0.79, size (SMB) 0.06, value (HML) -0.03, profitability (RMW) 0.18, investment (CMA) 0.16, momentum (UMD) 0.14; alpha 0.9% a year (t 0.72), R-squared 0.79. A beta above 1 or a large size or value loading is a style bet, not skill; an alpha with |t| under 2 is not evidence of skill.

## With and without costs (and against the main benchmark)

Every other number on this page is net of costs (20 bps per side traded + 10 bps a year). The same portfolio without any costs (the universe and the S&P 500 carry no trading costs in either version):

| period | version | return/yr | Sharpe | volatility | max drawdown | edge vs universe | alpha/yr 6-factor | benchmark | tracking error vs benchmark | information ratio vs benchmark |
|---|---|---|---|---|---|---|---|---|---|---|
| Build (recipe fixed in advance) 1990-2002 | with costs | 12.4% | 0.67 | 11.8% | -17.8% | 1.7% (t 0.59) | -0.7% (t -0.39) | US market to Jan 1993, then S&P 500 (SPY) | 8.7% | 0.25 |
| Build (recipe fixed in advance) 1990-2002 | no costs | 12.8% | 0.71 | 11.7% | -17.1% | 2.1% (t 0.71) | -0.2% (t -0.15) | US market to Jan 1993, then S&P 500 (SPY) | 8.6% | 0.29 |
| Test (held out from the signal tests) 2003-2025 | with costs | 10.4% | 0.79 | 11.2% | -32.8% | -1.0% (t -0.42) | 0.9% (t 0.73) | S&P 500 (SPY) | 7.6% | -0.17 |
| Test (held out from the signal tests) 2003-2025 | no costs | 10.8% | 0.83 | 11.2% | -32.3% | -0.6% (t -0.27) | 1.3% (t 1.06) | S&P 500 (SPY) | 7.6% | -0.12 |
| Pre-sample (seen when versions were compared) 1976-1989 | with costs | 18.3% | 0.76 | 12.8% | -21.1% | 1.3% (t 0.65) | -0.0% (t -0.02) | US market (Ken French) | 7.0% | 0.23 |
| Pre-sample (seen when versions were compared) 1976-1989 | no costs | 18.7% | 0.78 | 12.8% | -21.1% | 1.6% (t 0.82) | 0.3% (t 0.27) | US market (Ken French) | 7.0% | 0.28 |
| All years, one continuous portfolio 1976-2025 | with costs | 13.1% | 0.75 | 11.8% | -33.0% | 0.3% (t 0.24) | 0.6% (t 0.78) | US market to Jan 1993, then S&P 500 (SPY) | 7.7% | 0.05 |
| All years, one continuous portfolio 1976-2025 | no costs | 13.5% | 0.78 | 11.8% | -32.5% | 0.7% (t 0.49) | 1.0% (t 1.28) | US market to Jan 1993, then S&P 500 (SPY) | 7.7% | 0.10 |
| Walk-forward = fixed recipe (not hindsight-free) 2003-2025 | with costs | 10.4% | 0.79 | 11.2% | -33.0% | -1.0% (t -0.43) | 0.9% (t 0.73) | S&P 500 (SPY) | 7.5% | -0.17 |
| Walk-forward = fixed recipe (not hindsight-free) 2003-2025 | no costs | 10.8% | 0.83 | 11.2% | -32.5% | -0.6% (t -0.27) | 1.2% (t 1.06) | S&P 500 (SPY) | 7.6% | -0.12 |

Test criteria met: **3 of 4 with costs, 3 of 4 without costs.**

## Charts

![growth of $1](charts/growth_of_1.png)

![return by year](charts/returns_by_year.png)

![walk-forward](charts/walk_forward.png)

## Holdings preview

50 stocks from the 2026-11-30 snapshot (a preview: refresh the data before ordering). Median firm value $41,684M; 2% under $1 billion; most common GICS sectors: Health Care (12), Information Technology (10), Energy (7). Full list: `holdings_preview.csv`.

## Files in this folder

* `summary.md`: this page
* `results.xlsx`: every table (start with its 'Read me' sheet)
* `charts/`: the charts above
* `holdings_preview.csv`: the stock list with dollars and shares
* `strategy_spec.json`: the frozen score definition