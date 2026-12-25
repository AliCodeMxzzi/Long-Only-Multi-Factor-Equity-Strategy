# v11_fixed_thesis_top500_value_growth_prof_mom

*2027 thesis: 500 largest companies; fixed score Value (bm, sp) + Growth (sales growth) + Profitability (gp, roa) + Momentum (12-2), all industry-relative, 25% each; max 5 per industry, 5% cap, inverse-vol weights, 90% stocks + 10% cash.*

Last run 2026-12-03 23:14 (settings version 1 of this test). Ranked 5 of 14 tests on the leaderboard by walk-forward Sharpe. **Not investment advice:** a historical simulation, net of assumed costs.

## The idea

* Candidate signals: `bm_cur` (Value, high is good), `sp_cur` (Value, high is good), `ep` (Value, high is good), `cfp` (Value, high is good), `ebitda_ev` (Value, high is good), `dy` (Value, high is good), `op` (Profitability, high is good), `gp` (Profitability, high is good), `roa` (Profitability, high is good), `accruals` (Profitability, high is good), `roe` (Profitability, high is good), `pm` (Profitability, high is good), `gm` (Profitability, high is good), `cop` (Profitability, high is good), `ebitda_at` (Profitability, high is good), `dgp` (Profitability, high is good), `roa_vol5` (Profitability, low is good), `ato` (Profitability, high is good), `lev` (Profitability, low is good), `icov` (Profitability, high is good), `ltrev` (Value, low is good), `sgrowth` (Growth, high is good), `eg` (Growth, high is good), `cfg` (Growth, high is good), `gpg` (Growth, high is good), `opl` (Profitability, high is good), `cash_at` (Profitability, high is good), `roic` (Profitability, high is good), `mlev` (Value, high is good), `netpay` (Value, high is good), `mom12_2` (Momentum, high is good), `mom6_2` (Momentum, high is good), `indmom` (Momentum, high is good); each also tested relative to its own industry.
* Signals chosen on **1990-2002**; tested once on **2003-2025**.
* Portfolio: 50 stocks, inverse_vol weights, at most 5% each, at most 10% of names per Fama-French industry, $1.0M daily volume floor, inverse-volatility weights use 36 months of past returns, 90% stocks and 10% cash (no ETFs); costs 20 bps per side traded + 10 bps a year.

## Headline numbers (the portfolio: 90% stocks + 10% cash, net of costs)

| period | years | return/yr (net) | Sharpe | volatility | max drawdown | edge vs universe | universe return | benchmark return | benchmark Sharpe |
|---|---|---|---|---|---|---|---|---|---|
| Build (recipe fixed in advance) | 1990-2002 | 12.5% | 0.61 | 13.4% | -19.3% | 2.2% (t 1.42) | 9.7% | 9.6% | 0.38 |
| Test (held out from the signal tests) | 2003-2025 | 10.9% | 0.67 | 14.6% | -49.5% | -0.6% (t -0.59) | 11.4% | 11.3% | 0.71 |
| All years, one continuous portfolio | 1976-2025 | 12.4% | 0.59 | 14.7% | -49.5% | -0.0% (t -0.04) | 12.3% | 12.1% | 0.56 |
| Walk-forward = fixed recipe (in-sample) | 2003-2025 | 10.9% | 0.67 | 14.6% | -49.5% | -0.6% (t -0.59) | 11.4% | 11.3% | 0.71 |

This test uses a **fixed recipe** (signals named in the settings), so its walk-forward row is simply the frozen strategy on the test years. The recipe was chosen after comparing results on these years (and on the pre-sample years), so no row here is free of hindsight; the build row is the least reliable. For an estimate that also chooses the recipe with past data only, see `checks_robustness.ipynb` (check 4).

**Benchmark columns:** the main benchmark is the S&P 500 (SPY's total return) from February 1993. SPY did not exist before, so for earlier months it is the US stock market (Ken French), which tracks the S&P 500 closely. The test and walk-forward rows (2003-2025) are pure S&P 500; the build row (1990-2002) and the all-years row use the US market up to January 1993.

## Signals: kept and dropped

| signal | family | t (NW) | verdict |
|---|---|---|---|
| bm_cur | Value | 0.93 | dropped: fails R2 t >= min_t |
| sp_cur | Value | 1.16 | dropped: fails R2 t >= min_t |
| ep | Value | 1.02 | dropped: fails R2 t >= min_t |
| cfp | Value | 1.09 | dropped: fails R2 t >= min_t |
| ebitda_ev | Value | 1.20 | dropped: fails R2 t >= min_t |
| dy | Value | 1.31 | dropped: fails R2 t >= min_t |
| op | Profitability | 2.01 | dropped: the other version of this signal has the higher t |
| gp | Profitability | 1.95 | dropped: fails R2 t >= min_t |
| roa | Profitability | 0.95 | dropped: fails R2 t >= min_t |
| accruals | Profitability | -0.42 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| roe | Profitability | 2.45 | kept |
| pm | Profitability | 0.29 | dropped: fails R2 t >= min_t |
| gm | Profitability | 0.81 | dropped: fails R2 t >= min_t |
| cop | Profitability | 0.79 | dropped: fails R2 t >= min_t |
| ebitda_at | Profitability | 1.47 | dropped: fails R2 t >= min_t |
| dgp | Profitability | -0.38 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| roa_vol5 | Profitability | 1.66 | dropped: fails R2 t >= min_t |
| ato | Profitability | 1.16 | dropped: fails R2 t >= min_t, R4 both halves |
| lev | Profitability | -0.29 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| icov | Profitability | 0.20 | dropped: fails R2 t >= min_t, R5 Sharpe beats universe |
| ltrev | Value | 2.45 | kept |
| sgrowth | Growth | -2.48 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| eg | Growth | -0.53 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| cfg | Growth | 0.00 | dropped: fails R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| gpg | Growth | -0.21 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| opl | Profitability | 0.91 | dropped: fails R2 t >= min_t, R4 both halves |
| cash_at | Profitability | -0.43 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| roic | Profitability | 0.70 | dropped: fails R2 t >= min_t |
| mlev | Value | 1.42 | dropped: fails R2 t >= min_t |
| netpay | Value | 1.98 | dropped: fails R2 t >= min_t |
| mom12_2 | Momentum | 1.06 | dropped: fails R2 t >= min_t |
| mom6_2 | Momentum | 1.29 | dropped: fails R2 t >= min_t |
| indmom | Momentum | 0.05 | dropped: fails R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| bm_cur_n | Value | 1.06 | dropped: fails R2 t >= min_t |
| sp_cur_n | Value | 1.57 | dropped: fails R2 t >= min_t |
| ep_n | Value | 1.08 | dropped: fails R2 t >= min_t, R4 both halves |
| cfp_n | Value | 2.07 | kept |
| ebitda_ev_n | Value | 1.00 | dropped: fails R2 t >= min_t |
| dy_n | Value | 1.45 | dropped: fails R2 t >= min_t |
| op_n | Profitability | 2.27 | kept |
| gp_n | Profitability | 1.62 | dropped: fails R2 t >= min_t |
| roa_n | Profitability | 1.31 | dropped: fails R2 t >= min_t |
| accruals_n | Profitability | 1.47 | dropped: fails R2 t >= min_t |
| roe_n | Profitability | 1.82 | dropped: fails R2 t >= min_t |
| pm_n | Profitability | 0.17 | dropped: fails R2 t >= min_t |
| gm_n | Profitability | 0.45 | dropped: fails R2 t >= min_t |
| cop_n | Profitability | 2.02 | kept |
| ebitda_at_n | Profitability | 1.06 | dropped: fails R2 t >= min_t |
| dgp_n | Profitability | -0.03 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| roa_vol5_n | Profitability | 0.84 | dropped: fails R2 t >= min_t, R4 both halves |
| ato_n | Profitability | 2.09 | kept |
| lev_n | Profitability | 0.79 | dropped: fails R2 t >= min_t |
| icov_n | Profitability | 0.03 | dropped: fails R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| ltrev_n | Value | 1.57 | dropped: fails R2 t >= min_t |
| sgrowth_n | Growth | -3.51 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| eg_n | Growth | -0.76 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| cfg_n | Growth | 0.09 | dropped: fails R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| gpg_n | Growth | -1.48 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| opl_n | Profitability | 1.94 | dropped: fails R2 t >= min_t |
| cash_at_n | Profitability | -1.37 | dropped: fails R1 sign, R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |
| roic_n | Profitability | 1.38 | dropped: fails R2 t >= min_t |
| mlev_n | Value | 0.70 | dropped: fails R2 t >= min_t, R4 both halves |
| netpay_n | Value | 2.75 | kept |
| mom12_2_n | Momentum | 1.55 | dropped: fails R2 t >= min_t |
| mom6_2_n | Momentum | 2.23 | kept |
| indmom_n | Momentum | 0.17 | dropped: fails R2 t >= min_t, R4 both halves, R5 Sharpe beats universe |

**Score:** 25% x Value (bm_cur_n, sp_cur_n) + 25% x Growth (sgrowth_n) + 25% x Profitability (gp_n, roa_n) + 25% x Momentum (mom12_2_n). signals named in the settings cell (rule skipped).

## Test verdict: 1 of 4 criteria met (not passed)

| criterion | result | met |
|---|---|---|
| C1 portfolio beats the main benchmark | 10.9% vs 11.3% | NO |
| C2 portfolio beats the equal-weighted universe | 10.9% vs 11.4% | NO |
| C3 Sharpe at least the declared share of the build Sharpe | 0.67 vs 0.61 (needs 0.30) | YES |
| C4 beats the universe in enough years | 11 of 23 years (needs 12) | NO |

* Against the main benchmark: -0.4% a year (Newey-West t -0.33); Sharpe 0.67 vs 0.71 (whether that difference is significant is tested in checks_robustness.ipynb). The same stocks fully invested return 11.7% a year, so the 10% cash costs about 0.8% a year.
* C4 margin: -1 years over the threshold (11 of 23).
* Against the value-weighted universe (closer in company size to the picks than the equal-weighted one): 10.9% vs 11.6% a year, edge -0.7% a year (t -0.63), ahead in 10 of 23 years.

## What the portfolio is made of (test years, stocks only)

Market beta 1.01, size (SMB) 0.24, value (HML) 0.04, profitability (RMW) 0.18, investment (CMA) -0.03, momentum (UMD) 0.12; alpha -0.6% a year (t -0.38), R-squared 0.87. A beta above 1 or a large size or value loading is a style bet, not skill; an alpha with |t| under 2 is not evidence of skill.

## With and without costs (and against the main benchmark)

Every other number on this page is net of costs (20 bps per side traded + 10 bps a year). The same portfolio without any costs (the universe and the S&P 500 carry no trading costs in either version):

| period | version | return/yr | Sharpe | volatility | max drawdown | edge vs universe | alpha/yr 6-factor | benchmark | tracking error vs benchmark | information ratio vs benchmark |
|---|---|---|---|---|---|---|---|---|---|---|
| Build (recipe fixed in advance) 1990-2002 | with costs | 12.5% | 0.61 | 13.4% | -19.3% | 2.2% (t 1.42) | -0.4% (t -0.29) | US market to Jan 1993, then S&P 500 (SPY) | 7.5% | 0.32 |
| Build (recipe fixed in advance) 1990-2002 | no costs | 12.9% | 0.63 | 13.4% | -19.3% | 2.5% (t 1.67) | 0.1% (t 0.07) | US market to Jan 1993, then S&P 500 (SPY) | 7.4% | 0.37 |
| Test (held out from the signal tests) 2003-2025 | with costs | 10.9% | 0.67 | 14.6% | -49.5% | -0.6% (t -0.59) | -0.4% (t -0.31) | S&P 500 (SPY) | 6.2% | -0.06 |
| Test (held out from the signal tests) 2003-2025 | no costs | 11.3% | 0.70 | 14.6% | -49.1% | -0.2% (t -0.22) | -0.0% (t -0.01) | S&P 500 (SPY) | 6.2% | -0.01 |
| Pre-sample (seen when versions were compared) 1976-1989 | with costs | 15.1% | 0.46 | 15.9% | -32.4% | -1.1% (t -0.90) | -0.9% (t -0.74) | US market (Ken French) | 4.3% | -0.16 |
| Pre-sample (seen when versions were compared) 1976-1989 | no costs | 15.5% | 0.48 | 15.9% | -32.4% | -0.8% (t -0.61) | -0.5% (t -0.42) | US market (Ken French) | 4.2% | -0.07 |
| All years, one continuous portfolio 1976-2025 | with costs | 12.4% | 0.59 | 14.7% | -49.5% | -0.0% (t -0.04) | -1.0% (t -1.33) | US market to Jan 1993, then S&P 500 (SPY) | 6.1% | 0.04 |
| All years, one continuous portfolio 1976-2025 | no costs | 12.8% | 0.62 | 14.7% | -49.1% | 0.3% (t 0.48) | -0.6% (t -0.78) | US market to Jan 1993, then S&P 500 (SPY) | 6.1% | 0.10 |
| Walk-forward = fixed recipe (not hindsight-free) 2003-2025 | with costs | 10.9% | 0.67 | 14.6% | -49.5% | -0.6% (t -0.59) | -0.4% (t -0.31) | S&P 500 (SPY) | 6.2% | -0.06 |
| Walk-forward = fixed recipe (not hindsight-free) 2003-2025 | no costs | 11.3% | 0.70 | 14.6% | -49.1% | -0.2% (t -0.22) | -0.0% (t -0.01) | S&P 500 (SPY) | 6.2% | -0.01 |

Test criteria met: **1 of 4 with costs, 1 of 4 without costs.**

## Charts

![growth of $1](charts/growth_of_1.png)

![return by year](charts/returns_by_year.png)

![walk-forward](charts/walk_forward.png)

## Holdings preview

50 stocks from the 2026-11-30 snapshot (a preview: refresh the data before ordering). Median firm value $39,330M; 0% under $1 billion; most common Fama-French industries: Enrgy (5), Manuf (5), Hlth (5). Full list: `holdings_preview.csv`.

## Files in this folder

* `summary.md`: this page
* `results.xlsx`: every table (start with its 'Read me' sheet)
* `charts/`: the charts above
* `holdings_preview.csv`: the stock list with dollars and shares
* `strategy_spec.json`: the frozen score definition