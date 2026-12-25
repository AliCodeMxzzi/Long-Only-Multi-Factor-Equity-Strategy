# v2_value_profitability_industry_neutral

*Version 2: 26 value and profitability signals plus industry-neutral versions (52 candidates); build 1990-2002, test 2003-2025; walk-forward from 2003 (training from 1990).*

Last run 2026-12-03 23:07 (settings version 9 of this test). Ranked 12 of 14 tests on the leaderboard by walk-forward Sharpe. **Not investment advice:** a historical simulation, net of assumed costs.

## The idea

* Candidate signals: `bm_cur` (Value, high is good), `sp_cur` (Value, high is good), `ep` (Value, high is good), `cfp` (Value, high is good), `ebitda_ev` (Value, high is good), `dy` (Value, high is good), `op` (Profitability, high is good), `gp` (Profitability, high is good), `roa` (Profitability, high is good), `accruals` (Profitability, high is good), `roe` (Profitability, high is good), `pm` (Profitability, high is good), `gm` (Profitability, high is good), `cop` (Profitability, high is good), `ebitda_at` (Profitability, high is good), `dgp` (Profitability, high is good), `roa_vol5` (Profitability, low is good), `ato` (Profitability, high is good), `lev` (Profitability, low is good), `icov` (Profitability, high is good), `ltrev` (Value, low is good), `opl` (Profitability, high is good), `cash_at` (Profitability, high is good), `roic` (Profitability, high is good), `mlev` (Value, high is good), `netpay` (Value, high is good); each also tested relative to its own industry.
* Signals chosen on **1990-2002**; tested once on **2003-2025**.
* Portfolio: 50 stocks, equal weights, at most 5% each, at most 25% of names per Fama-French industry, $1.0M daily volume floor, 90% stocks and 10% cash (no ETFs); costs 20 bps per side traded + 10 bps a year.

## Headline numbers (the portfolio: 90% stocks + 10% cash, net of costs)

| period | years | return/yr (net) | Sharpe | volatility | max drawdown | edge vs universe | universe return | benchmark return | benchmark Sharpe |
|---|---|---|---|---|---|---|---|---|---|
| Build (signals chosen here) | 1990-2002 | 15.6% | 0.80 | 13.8% | -19.1% | 4.8% (t 2.06) | 9.6% | 9.6% | 0.38 |
| Test (held out from the signal tests) | 2003-2025 | 9.0% | 0.53 | 15.6% | -45.7% | -1.7% (t -1.35) | 10.3% | 11.3% | 0.71 |
| All years, one continuous portfolio | 1976-2025 | 12.7% | 0.59 | 15.0% | -45.7% | 0.4% (t 0.44) | 11.7% | 12.1% | 0.56 |
| Walk-forward (selection re-run yearly, past data only) | 2003-2025 | 8.5% | 0.46 | 17.6% | -52.1% | -1.8% (t -1.18) | 10.3% | 11.3% | 0.71 |

Read the walk-forward row first: it re-selects the signals every year with past data only. The pre-sample row was not used to fit this test, but it was seen when versions were compared. The build row is the least reliable.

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
| opl | Profitability | -0.02 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| cash_at | Profitability | -0.85 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| roic | Profitability | 1.11 | dropped: fails R2 t >= min_t |
| mlev | Value | 1.60 | dropped: fails R2 t >= min_t |
| netpay | Value | 2.56 | dropped: the other version of this signal has the higher t |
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
| opl_n | Profitability | 0.79 | dropped: fails R2 t >= min_t, R4 both halves |
| cash_at_n | Profitability | -1.17 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| roic_n | Profitability | 1.68 | dropped: fails R2 t >= min_t |
| mlev_n | Value | 1.49 | dropped: fails R2 t >= min_t |
| netpay_n | Value | 4.30 | kept |

**Score:** 50% x Profitability (op_n, gp_n, roe_n, roa_vol5_n) + 50% x Value (netpay_n). no family alone beats the combination clearly: combined score.

## Test verdict: 1 of 4 criteria met (not passed)

| criterion | result | met |
|---|---|---|
| C1 portfolio beats the main benchmark | 9.0% vs 11.3% | NO |
| C2 portfolio beats the equal-weighted universe | 9.0% vs 10.3% | NO |
| C3 Sharpe at least the declared share of the build Sharpe | 0.53 vs 0.80 (needs 0.40) | YES |
| C4 beats the universe in enough years | 10 of 23 years (needs 12) | NO |

* Against the main benchmark: -2.0% a year (Newey-West t -1.32); Sharpe 0.53 vs 0.71 (whether that difference is significant is tested in checks_robustness.ipynb). The same stocks fully invested return 9.7% a year, so the 10% cash costs about 0.7% a year.
* C4 margin: -2 years over the threshold (10 of 23).
* Against the value-weighted universe (closer in company size to the picks than the equal-weighted one): 9.0% vs 11.6% a year, edge -2.3% a year (t -1.69), ahead in 9 of 23 years.

## What the portfolio is made of (test years, stocks only)

Market beta 0.93, size (SMB) 0.54, value (HML) 0.09, profitability (RMW) 0.25, investment (CMA) 0.04, momentum (UMD) -0.08; alpha -1.6% a year (t -1.57), R-squared 0.91. A beta above 1 or a large size or value loading is a style bet, not skill; an alpha with |t| under 2 is not evidence of skill.

## With and without costs (and against the main benchmark)

Every other number on this page is net of costs (20 bps per side traded + 10 bps a year). The same portfolio without any costs (the universe and the S&P 500 carry no trading costs in either version):

| period | version | return/yr | Sharpe | volatility | max drawdown | edge vs universe | alpha/yr 6-factor | benchmark | tracking error vs benchmark | information ratio vs benchmark |
|---|---|---|---|---|---|---|---|---|---|---|
| Build (signals chosen here) 1990-2002 | with costs | 15.6% | 0.80 | 13.8% | -19.1% | 4.8% (t 2.06) | 2.2% (t 1.12) | US market to Jan 1993, then S&P 500 (SPY) | 8.4% | 0.62 |
| Build (signals chosen here) 1990-2002 | no costs | 16.0% | 0.83 | 13.8% | -19.1% | 5.2% (t 2.21) | 2.6% (t 1.32) | US market to Jan 1993, then S&P 500 (SPY) | 8.4% | 0.66 |
| Test (held out from the signal tests) 2003-2025 | with costs | 9.0% | 0.53 | 15.6% | -45.7% | -1.7% (t -1.35) | -1.4% (t -1.51) | S&P 500 (SPY) | 7.2% | -0.27 |
| Test (held out from the signal tests) 2003-2025 | no costs | 9.4% | 0.55 | 15.6% | -45.3% | -1.3% (t -1.06) | -1.0% (t -1.10) | S&P 500 (SPY) | 7.2% | -0.22 |
| Pre-sample (seen when versions were compared) 1976-1989 | with costs | 16.1% | 0.54 | 15.2% | -27.7% | -0.2% (t -0.14) | 0.6% (t 0.35) | US market (Ken French) | 4.5% | 0.03 |
| Pre-sample (seen when versions were compared) 1976-1989 | no costs | 16.5% | 0.56 | 15.2% | -27.7% | 0.1% (t 0.07) | 0.9% (t 0.57) | US market (Ken French) | 4.4% | 0.11 |
| All years, one continuous portfolio 1976-2025 | with costs | 12.7% | 0.59 | 15.0% | -45.7% | 0.4% (t 0.44) | -0.8% (t -0.97) | US market to Jan 1993, then S&P 500 (SPY) | 7.0% | 0.07 |
| All years, one continuous portfolio 1976-2025 | no costs | 13.0% | 0.62 | 15.0% | -45.3% | 0.8% (t 0.79) | -0.4% (t -0.49) | US market to Jan 1993, then S&P 500 (SPY) | 7.0% | 0.12 |
| Walk-forward (selection re-run yearly) 2003-2025 | with costs | 8.5% | 0.46 | 17.6% | -52.1% | -1.8% (t -1.18) | -1.7% (t -1.17) | S&P 500 (SPY) | 9.7% | -0.22 |
| Walk-forward (selection re-run yearly) 2003-2025 | no costs | 8.9% | 0.48 | 17.6% | -51.8% | -1.4% (t -0.94) | -1.3% (t -0.89) | S&P 500 (SPY) | 9.8% | -0.18 |

Test criteria met: **1 of 4 with costs, 1 of 4 without costs.**

## Charts

![growth of $1](charts/growth_of_1.png)

![return by year](charts/returns_by_year.png)

![walk-forward](charts/walk_forward.png)

## Holdings preview

50 stocks from the 2026-11-30 snapshot (a preview: refresh the data before ordering). Median firm value $11,557M; 16% under $1 billion; most common Fama-French industries: Other (12), BusEq (10), Manuf (6). Full list: `holdings_preview.csv`.

## Files in this folder

* `summary.md`: this page
* `results.xlsx`: every table (start with its 'Read me' sheet)
* `charts/`: the charts above
* `holdings_preview.csv`: the stock list with dollars and shares
* `strategy_spec.json`: the frozen score definition