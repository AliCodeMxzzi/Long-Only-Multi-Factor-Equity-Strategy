# Decisions log

> **READ THIS FIRST: current state (2026-11-29).** The log below is chronological, so earlier sections describe designs that were later changed (each such section now carries a note). Test numbers were changed on 2026-11-29: **text written before the section "tests renumbered" uses the old numbers** (old v10-v17 = new v3-v10; the deleted rule-based tests are "old v3-v9").

## Current state (2026-11-29)

**Design common to every test.** Long-only US stocks; universe = every company passing the fund rules (price >= $5, >= 5M shares, >= $250M firm value, one share class per company, no BDCs; "broad"), or the 500 largest of those (v11, v12). 50 stocks, at most 5% each, sector cap 25% of names (Fama-French 12 industries; v13/v14: GICS, names and weight; v11/v12: 5 names per industry), $1M daily-volume floor, **90% stocks + 10% cash** (no ETFs), annual rebalance in January, costs 20 bps per side + 10 bps a year. Build years 1990-2002, test years 2003-2025, pre-sample years 1976-1989 (called "never-used" before 2026-12-03), walk-forward from 2003 (training from 1990). Main benchmark: S&P 500 = SPY from Feb 1993 (US market before). Step 2 tests: risk-adjusted top quintile vs universe, without microcaps.

| Test | What it is | Walk-forward Sharpe 2003-25 | Pre-sample 1976-89 | Criteria met (net) | Notes |
|---|---|---|---|---|---|
| v1, v2 | value + profitability, signals chosen by rules each year (v2 industry-relative) | 0.39, 0.46 | 0.68, 0.54 | 1, 1 | significantly worse than the S&P 500 |
| v3, v4, v5 | fixed: V+P, +momentum, +low vol | 0.42, 0.56, 0.58 | 0.54, 0.58, 0.72 | 1, 3, 2 | |
| **v6** | fixed: value + profitability + momentum + low vol | 0.65 | 0.78 | 3 | fully pre-planned |
| v7, v8, v9 | diagnostics: low vol only, v6 minus value, v6 minus profitability | 0.63, 0.67, 0.63 | 0.64, 0.57, 0.82 | 1, 2, 3 | |
| v10 | v6 with size-neutral picking | 0.80 | 0.81 | 2 | breaks a GICS 25% cap |
| v11 | 2027 thesis: 500 largest, V + growth + P + M | 0.67 | 0.46 | 1 | growth hurts |
| **v12** | v11 without growth | 0.76 | 0.64 | 3 | highest return 12.0%, information ratio +0.09 |
| **v13** | v10 with a GICS sector cap (names and weight) | 0.79 | 0.80 | 3 | best balance, rule-safe |
| v14 | v13 with minimum-variance (optimiser) weights | 0.79 | 0.76 | 3 | lower risk, lower return |
| S&P 500 | benchmark | 0.71 | | | |

*How to read the table (corrected 2026-12-03, review B1 and B6):* for the fixed recipes (v3-v14) the "walk-forward" is simply the frozen recipe on the test years, and those recipes were chosen after comparing these numbers, so the column is in-sample, not hindsight-free. Only v1 and v2 re-select their signals each year. The pre-sample years were not used to fit any test, but they were seen when comparing versions, and the recipe there is partly different (cash-flow signals have no data before 1989; momentum and volatility are missing in 1976).

**Robustness (`checks_robustness.ipynb`).** v10, v12, v13 and v14 beat the S&P 500's Sharpe in all four formation months; none beats it significantly (p 0.28-0.58). v10 and v13 are significantly better than their own equal-weighted universe (p 0.02), which is heavy in small companies; against the value-weighted universe, closer in company size to the picks, v13 is not (p 0.33; ahead in 8 of 23 years; added 2026-12-03); v12 is not significantly better than the 500 largest (p 0.22). Deflated Sharpe with 17 tests counted: v10 99.2%, v13 and v14 99.1%, v12 98.4% (corrected 2026-12-03: v12 was wrongly listed as above 99%). **The no-hindsight estimate** (check 4: each January hold the recipe with the best Sharpe so far, among v3-v10) is **0.71**: the S&P 500's Sharpe with lower volatility (13.5% vs 14.4%) and drawdown (-44% vs -51%); it holds v10 today; adding v14 changes nothing.

**Caveats for the report.** v10 and v12-v14 were designed after seeing earlier results; the test years 2003-2025 have been looked at many times (settings versions 6-9), so judge on check 4 (the pre-sample years were also seen when choosing versions). GICS sectors are current, not historical. Money from a stock delisted mid-year earns 0% until January. Whole-share rounding (to the nearest share since 2026-12-03) leaves at most about $1K of extra cash.

**Independent review 2026-12-02** (`v13_review_verdict.md`): backtest engine and data confirmed correct (results reproduced exactly; no look-ahead). Three live-list bugs fixed the same day (section "2026-12-03: live-list fixes"); the other findings (labels, wording of claims, one drawdown nit) were handled the same day too (section "2026-12-03: review findings A4, B1-B6, C1-C5"). No backtest number changed.

**Audit 2026-11-29:** no calculation errors and no look-ahead (signal timing, accounting lag, size lag, volatility, delistings, costs and holdings verified independently).

**CHOSEN STRATEGY: v13 (decided by the team 2026-11-29, frozen; see the last section "Chosen strategy: v13").** **Still open.** (1) ~~Choose and freeze the strategy~~ done: v13. (2) Instructor answers (`instructor_questions.md`; the sector classification and the liquidity floor can change the list). (3) Late December: WRDS download (by the user), rerun `01_data.ipynb` and the chosen notebook on the latest month-end, manual check of the 50 names (`live.exclude`), orders on Jan 4, 2027. (4) Report (Dec 4) and presentation (Dec 9).

---


Every data and modelling choice, with the reason. Add to it as you go; the
committee will ask.

## Convention: one notebook per strategy test (changed 2026-11-25)

* `code/01_data.ipynb` builds the data for everyone (unchanged).
* **Every strategy test is one complete notebook** in `code/` (Steps 2 to 6 plus extra checks): `v1_value_profitability.ipynb`, `v2_value_profitability_industry_neutral.ipynb`, and later `v3_...`, `v4_...`. Everything that defines a test is in its **settings cell** at the top (signals with family and sign, years, rules, score weights, portfolio rules, costs, test criteria, extra checks). A new test = copy a notebook, give it a new `run_name`, change only the settings cell. The setup/engine cells are identical in every strategy notebook.
* Results go to `output/<run_name>/` as five items only: `summary.md` (one-page plain-English report, read first), `results.xlsx` (every table, one named sheet each, with a 'Read me' sheet), `charts/` (growth of $1, return by year, walk-forward), `holdings_preview.csv` (the stock list) and `strategy_spec.json` (the frozen score). Steps pass results to each other in memory; no per-step files.
* **`output/leaderboard.xlsx`** has one row per test (sorted by walk-forward Sharpe, with a 'Column guide' sheet). It counts **settings versions** per test (a fingerprint of the settings): re-running unchanged settings is a reproduction; changing settings after the test years were seen is counted and must be reported.
* The six original notebooks (02 to 06 per step) are archived in `old/original_notebooks/` with their outputs in `output/archive_original_notebooks/`. The new v1 and v2 notebooks reproduce them exactly (a check cell at the end of each). The archived notebooks no longer run in place (their output paths moved); they are a record.
* Optional or slow work stays behind a switch (Step 1 downloads). Helper .py files are not created.

**Goal for choosing among tests (set by the user 2026-11-25):** maximise the Sharpe ratio; where that stops improving, minimise volatility. **Caution recorded at the same time:** trying many factor sets on the same 1990-2025 data and keeping the best one flatters the winner (last year's group: in-sample Sharpe about 2.1, out of sample 0.68). Choose by the walk-forward and never-used-era results in each notebook, report the number of tests from the leaderboard, and treat the best build-sample Sharpe as the least reliable number.

## Version log and Round 2 plan (PRE-REGISTERED 2026-11-23, written before any Round 2 result)

The team chose (after the Step 5 failure) to go back to Steps 2 and 3 with a documented version 2. Every version tried is listed here; the committee may ask how many there were.

| Version | What it is | Selected on | Tested on | Result |
|---|---|---|---|---|
| **v1** | five signals (`sp_cur`, `cfp`, `ebitda_ev`, `gp`, `accruals`), 50/50 score, Step 4 rules, 30% ETF | 2002-2013 | 2014-2025 (clean, spent) | failed C1, C2, C4 (7.9% net vs universe 8.6%, S&P 13.4%); on the 1990-2001 holdout it met **4 of 4** (14.0% net vs universe 12.4%; beat the universe in exactly 6 of 12 years; edge t = 0.55) |
| **v2** | same procedure as Steps 2 and 3, redone on all of 2002-2025, with one added hypothesis (below) | 2002-2025 (24 years) | 1990-2001 holdout (once) | **4 of 4 criteria met** (16.6% net vs universe 12.4%, benchmark 12.7%; Sharpe 0.73; 9 of 12 years; edge t = 1.04) |

2014-2025 is **no longer a clean test** for any version; for v2 it is part of the selection sample.

**Hypotheses for v2 (declared now).**

* **H-more-data:** twelve years was too short to select signals reliably (Step 4 warned: a 3-point edge cannot be told from luck). Redoing Step 2 on 24 years, with the *same rules unchanged*, gives a better selection. No rule is loosened.
* **H-industry (motivated by the Step 5 audit):** v1 was in effect a bet that cheap *cyclical* companies rebound. A signal measured **against the company's own industry** (z-score within the 12 Fama-French industries) may pick the cheapest and most profitable companies in every industry instead of whole cyclical industries. Candidate set: the nine signals as before **plus** their nine industry-neutral versions = **18 candidates**.

**Nothing else is added.** No new signals, no new thresholds, no extra variants after seeing results.

**Step 2, round 2 (selection sample 2002-2025, 24 yearly portfolios).** Same method and the **same five rules R1 to R5** as Step 2 (positive spread; Newey-West t >= 2.0; coverage >= 80%; positive in both halves, here 2002-2013 and 2014-2025; top group beats the universe), same redundancy rule (rank correlation > 0.8 keeps the higher t). With 18 tests the Bonferroni bar for "strong" is t of about 3.0 (it was 2.8 for nine tests). **Each base signal enters at most once: if both its raw and its industry-neutral version are kept, the one with the higher t is used.** Selection sample only: the notebook asserts that no row before 2002 is loaded.

**Step 3, round 2.** Same score (z-scores capped at +-3, factor averages re-standardised, 50% value + 50% profitability, a factor needs half its signals). If a family has no kept signal, the score uses the other family only. Same candidate comparison (combined, value only, profitability only, best single, five-equal, quality screen) and the **same decision rule**: adopt the combined score unless value alone beats it with t >= 2 in both the top 50 and the top 20%. On 2002-2025.

**Step 4, round 2.** The portfolio rules **do not change** (50 stocks, equal weights, 12 per industry, $1M a day, 10% cash, January rebalance, 30% ETF sleeve). v1 and v2 are both run on 2002-2025 for information.

**Step 5, round 2: the holdout.** Formations **January 1990 to January 2001** (12 yearly portfolios, holding through December 2001), data never used for any choice in this project (Step 1 used them only to check the data against Ken French's factors). **Caveat, stated now:** this is a past period, not the future, and several of the signals were published in the 1990s, so it is not independent of the academic discovery; it is independent of *our* selection. Both v1 and v2 are tested **once**, with criteria declared now:

* **C1** the planned portfolio (60% stocks + 30% ETF stand-in + 10% cash) beats the main benchmark (Ken French market before 1993, the S&P 500 from 1993) after costs;
* **C2** the stock sleeve beats the equal-weighted universe after costs;
* **C3** the stock sleeve's holdout Sharpe ratio is at least half of its own selection-sample Sharpe ratio;
* **C4** the stock sleeve beats the universe in at least 6 of the 12 years.

**Adoption rule for Step 6 (fixed now).** The version that meets **more** of C1 to C4 on the holdout is carried into Step 6; a tie goes to v1 (fewer changes). Whichever is chosen, the report discloses both versions, the 2014-2025 failure of v1, and the holdout results. If v2 selects exactly v1's signals and decision, there is only one version to test.

**What will not happen:** looking at 1990-2001 before the final holdout cell; adding candidates or changing thresholds after seeing results; choosing between versions on 2014-2025.

### Round 2 results (recorded 2026-11-23)

* **Step 2 (2002-2025, 18 candidates):** 5 pass all rules; v2 keeps `sp_cur_n`, `cfp_n`, `ebitda_ev_n` (value) and `op_n` (profitability), t between 2.09 and 2.39, none above the Bonferroni bar of about 3.0. Only 1 of 9 raw signals passes on 24 years; 4 of 9 neutral ones do. v1's `gp`, `accruals`, raw `cfp` and raw `ebitda_ev` do not survive.
* **Step 3:** decision rule keeps the combined 50/50 score (value alone does not beat it in the top 20%). Value alone is better in the top 50 (13.5% vs 10.8% net); disclosed.
* **Step 4 (in-sample 2002-2025):** v1 9.9% net (Sharpe 0.45), v2 9.6% (0.48), universe 8.9%, S&P 9.7% (0.59). v2 has lower beta (1.13 vs 1.27) and tracking error; smaller edge.
* **Step 5 holdout (1990-2001), run once:** v1 and v2 each met **4 of 4** of C1 to C4. v1: stock sleeve 14.0% net, Sharpe 0.53, 6 of 12 years, edge over universe 1.7% (t = 0.55), -0.7% without its two best years. v2: 16.6%, Sharpe 0.73, 9 of 12 years, edge 3.6% (t = 1.04), -0.3% without its two best years, 1999 was -24 points. Planned 60/30/10: v1 14.4%, v2 16.1%, benchmark 12.7%.
* **Adoption rule (pre-registered): tie goes to v1.** v1 is carried to Step 6 by the rule. Choosing v2 would be a disclosed deviation. v1 failed its clean 2014-2025 test; v2 has no clean test beyond 1990-2001 (its selection sample includes 2014-2025). The report discloses both, all numbers, and the caveats (12 yearly portfolios, one regime, t near 1).

### Round 3: supplementary checks (PRE-DECLARED 2026-11-23, written before any Round 3 result)

Motivated by reading last year's Group 2 deck (walk-forward, era table, signals published before the test window). **These are information. They do not change the adoption rule, v1, or v2.** If a check suggests a better recipe it is reported, not adopted. All of this is in `code/05_test.ipynb`, part "Round 3".

* **A. Era table.** Frozen v1 and v2 (stock sleeve and planned 60/30/10, net) run on 1976-1989, 1990-2001, 2002-2013, 2014-2025. 1976-1989 was never used for any choice. Reading rule: the edge is "fading" if the 2014-2025 edge over the universe is less than half the 1976-2001 average. Reported either way.
* **B. Walk-forward of the selection procedure.** For each January Y from 1990 to 2025, re-run Step 2 and Step 3 on formation years 1976 to Y-1 and hold year Y. Two procedures: **WF-9** (the nine raw candidates, v1's procedure) and **WF-18** (18 candidates, one version per base signal, v2's procedure). Same rules R1 to R5 and redundancy rule, with three adaptations declared now: coverage (R3) is the mean over the last 5 training years (accruals data start in 1989); the two halves (R4) split the training years that have data at their middle; a signal needs at least 8 training years with data. Score: 50/50 value/profitability factors (one family alone if the other has no kept signal); if nothing is kept, the previous year's recipe is reused. Step 4 rules unchanged. Reading rule: the procedure is "stable" if WF-18 beats the universe net over 1990-2025 and in at least half of the 36 years. **Caveat: the rules, candidates and thresholds were designed after seeing 2002-2025, so this tests stability of the procedure, not a clean out-of-sample result.**
* **C. Classic menu (no hindsight signals).** Versions rebuilt with only signals published before 2000: **v1c** = value `sp_cur`, `cfp` + profitability `accruals`; **v2c** = `sp_cur_n`, `cfp_n` (value only; `op_n` and `ebitda_ev_n` were published 2011 and 2015). Same rules, run on 1976-2025 and by era. Reading rule: hindsight is not what drives the result if a classic variant keeps at least half of its full version's net edge over the universe on 1976-2025.

**Round 3 results (recorded 2026-11-23).** (A) Frozen v1/v2 on 1976-2025: net 12.7% / 12.9% vs universe 11.7%; edge 1.4% / 1.2% a year, t about 1.0. On 1976-1989 (never used) no edge (v1 +0.2%, v2 -0.5%). v2 fading by the declared rule; v1 not. (B) Walk-forward 1990-2025: WF-9 5.9% net, WF-18 8.9% net vs universe 10.1%; edges -2.8% (t -1.37) and -0.6% (t -0.36); 17 and 19 of 36 years won; **not stable by the declared rule**; frozen v1/v2 over the same years 11.3% / 11.9% (their edge is selection bias, 2 to 5 points). (C) Classic menu: v1c edge 2.4% (t 1.69), v2c 3.4% (t 2.32) over 1976-2025, more than the full versions: later-published signals are not carrying the result. Nothing adopted; adoption rule unchanged (v1 by the tie). Implementation error found and fixed on reading results: first run scored v1c empty before 1990 (held cash); fixed and re-run, affects only v1c.

**DECISION (2026-11-24, user): version 1 goes to Step 6, by the pre-registered tie rule.** Round 3 results are disclosed in the report alongside it.

## Step 6: holdings (started 2026-11-24, PREVIEW on the Oct 31, 2026 snapshot)

**One notebook: `code/06_holdings.ipynb`.** Version 1 (tie rule), frozen engine from Steps 4 and 5 applied to `live_snapshot.parquet` (2,320 stocks pass the fund rules; 2,304 scored). Result: 50 names at 1.2% each ($3,000 of $250,000), 30% ETFs (to be chosen), 10% cash. Median firm value $825M (universe $3.3B), 56% of names under $1B, 12 names in the Fama-French "Shops" industry (at the cap) and 13 in GICS Consumer Discretionary (a GICS cap would swap 2 names: OXM and EBS out, VLGEA and UNFI in). 28 of 50 names carry at least one flag (price under $7, firm value under $500M, thin volume, large October move). Outputs: `output/step6_orders_PREVIEW.csv`, `step6_holdings_PREVIEW.csv`, `step6_backups_PREVIEW.csv`, `step6_etf_candidates.csv`.

*[Superseded: `06_holdings.ipynb` and the 30% ETF sleeve are gone; every test notebook now has its own Step 6 with 90% stocks + 10% cash. See "Current state".]*

**Not final.** The final list is formed on Dec 31, 2026 data and bought Monday Jan 4, 2027. To do: refresh data; manual check of every name (removals go in `EXCLUDE`, replaced by the next-ranked name); ETF choice from provider fact sheets; ask the instructor about the $1M liquidity floor, GICS vs Fama-French sector cap and fractional shares; log every fill.

## Re-specified split (2026-11-28, at the user's request)

Both strategy notebooks now use **build years 1990-2002 and test years 2003-2025**, an era table from 1976, and a **walk-forward over 2003-2025 with training from 1990** (expanding window). Reason: a longer test (23 years) and all nine signals available from the first training year (cash-flow data start 1989). The earlier specifications and results above are kept as history; all of 1990-2025 had already been looked at, so this is a disciplined comparison, not an untouched test. The notebooks now run to the end even when Step 2 keeps no signal (Steps 3 to 6 are skipped and the walk-forward still runs); in walk-forward years before any signal passes, the stock sleeve holds the whole universe.

| Stock sleeve, net | Version 1 (9 signals) | Version 2 (9 + industry-neutral) | Universe | Main benchmark |
|---|---|---|---|---|
| Step 2 on 1990-2002 | **no signal passes** (best t 1.30, `op`) | `op_n` (t 2.13), `gp_n` (t 2.90): profitability only | | |
| Test 2003-2025 (frozen) | n/a | 7.4% a year, Sharpe 0.40, 1 of 4 criteria | 10.3% | 11.3%, Sharpe 0.71 |
| **Walk-forward 2003-2025** | **8.0%, Sharpe 0.42, vol 18.6%**; held the universe in 8 years; only `gp` was ever kept (52% of years); beat the universe in 6 of 23 years | **10.8%, Sharpe 0.52, vol 20.7%**; kept mostly `gp_n` (100%), `cfp_n` (91%), `op_n` (78%); beat the universe in 12 of 23 | 10.3% | 11.3%, Sharpe 0.71 |

**Consequence:** under this split version 1 has no frozen score and therefore **no holdings list**; version 2's list is now a profitability-only portfolio. The October preview list from the earlier version 1 is in `output/archive_original_notebooks/step6_holdings_PREVIEW.csv`. Which strategy goes to Step 6 is open again.

## Portfolio-construction options and tests v3-v5 (2026-11-28)

Three new settings in `portfolio` (defaults change nothing; v1 and v2 were re-run and reproduce exactly):

* `min_size_nyse_pct`: universe limited to firms at or above this percentile of NYSE firm size each January (signal tests, universe benchmark and portfolio all use it). Step 6 uses the same percentile of NYSE firms in the live snapshot.
* `weighting: "inverse_vol"` with `vol_months`: weight proportional to 1 / volatility of the previous `vol_months` monthly returns (missing: the median; floored at 10% a year; the 5% maximum weight still applies). Step 6 takes the volatility from the panel's last 36 months (to Dec 2025), because the live snapshot has no return history.
* `buffer_rank`: a stock already held stays while it ranks within this number; new names fill the rest from the top.

Fixed before running (not tuned): NYSE 30th percentile, 36 months, buffer 100. All three tests use version 2's 18 candidates; only the portfolio rules change.

**v3-v5 were deleted** (notebooks, output folders and leaderboard rows) at the user's request on 2026-11-28; this section is their record. The size floor and inverse-volatility weights live on as the construction of v10-v13; the holding buffer is not used by any current test.

| Stock sleeve, net | v2 (base) | v3 size floor | v4 + inverse vol | v5 + buffer | Large-cap universe | S&P 500 |
|---|---|---|---|---|---|---|
| Walk-forward 2003-2025 Sharpe | **0.52** | 0.43 | 0.48 | 0.44 | 0.61 | 0.71 |
| Walk-forward volatility | 20.7% | 18.6% | 17.2% | 17.5% | 17.4% | 14.4% |
| Walk-forward edge vs its universe (t) | +0.9% (0.5) | -2.5% (-1.8) | -2.3% (-1.8) | -2.8% (-2.2) | | |
| Walk-forward turnover | 135% | 117% | 115% | 90% | | |
| Frozen test 2003-2025 Sharpe | 0.40 | 0.52 | 0.57 | **0.61** | | |
| Frozen test volatility | 17.6% | 15.7% | 14.5% | 14.8% | | |
| Never used 1976-1989 Sharpe | 0.33 | 0.33 | 0.39 | 0.42 | | |
| All years 1976-2025 Sharpe / max drawdown | 0.42 / -53% | 0.47 / -52% | 0.51 / -49% | 0.55 / -46% | | |

(v2's universe column is the full universe: walk-forward Sharpe 0.55.)

**Reading.** The rules do what they were meant to do: lower volatility (about 3 points), smaller drawdowns, less trading, and a better frozen strategy in every period. But the **walk-forward Sharpe falls** (0.52 to 0.43-0.48), and in large caps the yearly re-selected signals **lose 2.3-2.8% a year to simply holding the large-cap universe** (t about -2). Version 2's walk-forward edge came from small companies. Conclusion: with value and profitability signals alone the stock selection adds nothing in investable stocks; the next lever is the signals (momentum, low volatility, issuance), with the size floor and inverse-volatility weights kept as the default construction. Differences of under 0.2 in Sharpe over 23 years are within noise.

## Momentum and low volatility: tests v6-v13 (2026-11-28)

New signals: `mom12_2` (months t-12 to t-2, already in the panel, family Momentum) and `vol36` (36-month volatility, low is good, sign -1, family LowVol; derived in the loader from the trailing volatility). Step 6 now computes both live from CRSP returns to Dec 2025 plus Compustat monthly total returns (`trt1m`, primary issue) to the snapshot month; coverage 98% and 94%. All tests use version 4's construction (NYSE 30th size percentile, inverse-volatility weights).

**v6-v9 (rule-selected score):** momentum (t 0.72) and low volatility (t 0.33, not positive in both halves) fail Step 2 on 1990-2002 and never pass in any walk-forward year, so v6, v7, v8 are identical to v4 and v9 to v5. The rules work as designed; they just reject both factors on these years. **v6-v9 were deleted** (notebooks, output folders and leaderboard rows) at the user's request on 2026-11-28 because they duplicate v4/v5; this paragraph is their record.

**v10-v13 (fixed recipe, `score.mode = "manual"`):** signals named in advance (Value `bm_cur_n` + `cfp_n`; Profitability `gp_n` + `op_n`; Momentum `mom12_2`; LowVol `vol36`), equal family weights. The walk-forward now uses the named signals every year in manual mode (no selection), so it equals the frozen score.

| Stock sleeve, net, 2003-2025 | v10 V+P | v11 V+P+Mom | v12 V+P+LowVol | **v13 all four** | Large-cap universe | S&P 500 |
|---|---|---|---|---|---|---|
| Sharpe | 0.49 | 0.55 | 0.64 | **0.66** | 0.61 | 0.71 |
| Volatility | 18.8% | 17.8% | 13.9% | **13.8%** | 17.4% | 14.4% |
| Return / yr | 9.4% | 10.3% | 10.0% | 10.2% | 11.2% | 11.3% |
| Max drawdown | -52% | -51% | -43% | **-38%** | -51% | -51% |
| Beta | 1.10 | 1.07 | 0.83 | 0.84 | 1.12 | 0.96 |
| Never used 1976-1989 Sharpe | 0.54 | 0.54 | 0.68 | **0.74** | | |
| All years 1976-2025 Sharpe | 0.53 | 0.61 | 0.65 | **0.73** | | |

v13's planned 60/30/10 portfolio: 10.4% a year, Sharpe 0.65, volatility 14.4%. Factor exposures (v13, test years): market 0.93, size 0.45, value 0.04, profitability 0.34 (t 5.5), momentum 0.17 (t 7.9); alpha -1% a year (t -0.9).

**Reading.** Low volatility is what lowers the risk (volatility 18.8% to 13.9%, drawdown -52% to -43%); momentum adds a little Sharpe on top and cuts the drawdown further. v13 is the best result so far on every period, including the never-used 1976-1989 years. It still earns about 1% a year less than the S&P 500 and the large-cap universe, with a Sharpe close to (not above) the S&P's 0.71 and a much smaller drawdown. Caveats: the recipe was chosen knowing today's research (and after v1-v9 had been seen), and the four tests are four more tries.

## Base universe and 90/10 portfolio for every test (2026-11-28, at the user's request)

**Universe:** every test now uses the base universe (US common stock on NYSE/AMEX/NASDAQ; price >= $5, >= 5M shares, firm value >= $250M; one share class per company; no ADRs, REITs, foreign-incorporated companies or ETFs). The NYSE size floor is no longer used (the `min_size_nyse_pct` option stays in the engine, default 0). **ETFs were already excluded**: the CRSP filter keeps only operating-company common stock (`securitytype EQTY`, `securitysubtype COM`, `sharetype NS`, issuer `CORP`/`ACOR`) and none of the 24 ETFs in our ETF file appears in the panel; the live snapshot keeps Compustat issue type `tpci = 0` (ETFs are `%`) and contains no ETF ticker. So no data rebuild was needed. **BDCs excluded from the live list (decided 2026-11-28):** business development companies (Compustat SIC 6797, for example ARCC, MAIN, BXSL) are fund-like lenders. The backtest's CRSP filter already leaves almost all of them out (ARCC appears in one January; only American Capital slipped through, 16 years), but the Compustat live snapshot kept 30. Step 6 now drops SIC 6797, so the live universe is 2,290 stocks and matches the backtest. Backtest results are unchanged; the v10 and v11 previews each lost their BDC names (Runway Growth Finance, New Mountain Finance), and v13, v12 and v2 had none.

**Portfolio:** 90% stocks + 10% cash, no ETF sleeve. The settings no longer have `etf_share`, `etf_stand_in` or `live.etf_choice`; the "planned portfolio" is the stock sleeve, so C1 now compares the portfolio itself with the S&P 500; the second row of each backtest table is now the same stocks fully invested; the ETF candidate table and the ETF rows of the sensitivity tables were removed; Step 6's order sheet is stocks + cash.

| Net, 2003-2025 (walk-forward) | Sharpe | Volatility | Return / yr | Max drawdown | Edge vs universe (t) | Test criteria met | 1976-1989 Sharpe |
|---|---|---|---|---|---|---|---|
| **v13** fixed value + profitability + momentum + low vol | **0.65** | **14.7%** | 10.6% | **-44%** | -0.3% (-0.2) | 3 of 4 | **0.74** |
| v12 fixed value + profitability + low vol | 0.58 | 15.8% | 10.0% | -51% | -0.7% (-0.5) | 2 of 4 | 0.68 |
| v11 fixed value + profitability + momentum | 0.56 | 19.0% | 11.0% | -56% | +0.8% (0.5) | 3 of 4 | 0.54 |
| v2 value + profitability (rules, industry-neutral) | 0.52 | 20.7% | 10.8% | -52% | +0.9% (0.5) | 1 of 4 (frozen) | 0.33 |
| v10 fixed value + profitability | 0.42 | 21.0% | 8.6% | -60% | -1.0% (-0.5) | 1 of 4 | 0.54 |
| v1 value + profitability (rules) | 0.42 | 18.6% | 8.0% | -49% | -2.1% (-1.0) | n/a | n/a |
| Equal-weighted base universe | 0.55 | 18.1% | 10.4% | -52% | | | |
| S&P 500 | 0.71 | 14.4% | 11.3% | -51% | | | |

Note on v13's edge: -0.3% a year against the universe (t -0.2) in the walk-forward table, +0.3 points on compound return in the test criteria (10.6% vs 10.3%); both are zero within noise.

**Reading.** v1 and v2 do not change (they never used the size floor or the ETF sleeve in the stock sleeve). For v10-v13, dropping the size floor brings back small companies: returns rise a little, volatility rises about 1 point, and v13 is still the best on every period (Sharpe 0.65 against 0.66 with the floor). v13 now passes 3 of 4 test criteria; it fails only C1 (10.6% against the S&P 500's 11.3%), with a Sharpe of 0.65 against 0.71 and a drawdown of -44% against -51%.

## Three robustness checks (2026-11-28, decided before running; they do not change any recipe)

Notebooks: `code/v14_fixed_lowvol_only.ipynb`, `code/v15_fixed_prof_mom_lowvol.ipynb`, `code/v16_fixed_value_mom_lowvol.ipynb` (diagnostics, marked DIAGNOSTIC in the leaderboard description) and `code/checks_robustness.ipynb` (formation month and Sharpe statistics; output in `output/checks_robustness/`). The checks notebook reproduces every fixed recipe's January walk-forward Sharpe from the leaderboard to within 0.002.

**1. Combination check: is v13 better than its parts?** (net, walk-forward 2003-2025)

| Test | Sharpe | Volatility | Return / yr | Max drawdown | 1976-1989 Sharpe | All years Sharpe |
|---|---|---|---|---|---|---|
| v13 all four | 0.65 | 14.7% | 10.6% | -44% | **0.74** | **0.72** |
| v15 = v13 without value | **0.67** | 14.3% | 10.6% | -39% | 0.53 | 0.66 |
| v16 = v13 without profitability | 0.63 | 15.1% | 10.5% | -48% | **0.76** | 0.67 |
| v14 = low volatility alone | 0.63 | **9.1%** | 7.2% | **-25%** | 0.64 | 0.63 |
| v12 = v13 without momentum | 0.58 | 15.8% | 10.0% | -51% | 0.68 | 0.63 |
| v11 = v13 without low volatility | 0.56 | 19.0% | 11.0% | -56% | 0.54 | 0.62 |
| S&P 500 | 0.71 | 14.4% | 11.3% | -51% | | |

Reading: low volatility does most of the work. Alone it gives nearly the same Sharpe with about two-thirds of the volatility and half the drawdown, but 3-4% a year less return. On 2003-2025, dropping value or profitability changes the Sharpe by only +0.02 / -0.02. Over the never-used 1976-1989 years, value matters (v15 falls to 0.53) and profitability does not (v16 0.76). v13 is best over all years (0.72).

**2. Formation month** (same recipe formed in Jan / Apr / Jul / Oct, held 12 months; Sharpe, net):

| Recipe | 2003-2024: Jan / Apr / Jul / Oct | range | 1976-2024: Jan / Apr / Jul / Oct | range |
|---|---|---|---|---|
| v13 all four | 0.65 / 0.67 / 0.59 / 0.68 | 0.10 | 0.73 / 0.77 / 0.67 / 0.68 | 0.10 |
| v12 + low vol | 0.62 / 0.63 / 0.62 / 0.64 | 0.03 | 0.64 / 0.66 / 0.68 / 0.68 | 0.04 |
| v14 low vol only | 0.67 / 0.74 / 0.66 / 0.61 | 0.13 | 0.65 / 0.70 / 0.66 / 0.64 | 0.05 |
| v15 minus value | 0.69 / 0.65 / 0.52 / 0.60 | 0.17 | 0.67 / 0.65 / 0.60 / 0.56 | 0.11 |
| v16 minus profitability | 0.62 / 0.72 / 0.57 / 0.66 | 0.15 | 0.66 / 0.68 / 0.58 / 0.62 | 0.10 |
| v11 + momentum | 0.55 / 0.42 / 0.53 / 0.43 | 0.13 | 0.61 / 0.55 / 0.55 / 0.48 | 0.13 |
| v10 value + prof | 0.46 / 0.48 / 0.42 / 0.43 | 0.06 | 0.53 / 0.54 / 0.51 / 0.53 | 0.03 |
| S&P 500 | 0.69 / 0.68 / 0.67 / 0.68 | 0.02 | 0.55 / 0.53 / 0.54 / 0.54 | 0.02 |

Reading: January is not a lucky month for v13 (its Jan result is mid-range). v15's lead depends on January (0.52 in July). v13 is below the S&P 500 in all four months on 2003-2024, and above it in all four on 1976-2024. Low-vol recipes are the most stable; recipes with momentum move the most.

**3. Sharpe statistics** (January, 2003-2025, 276 months): standard error about 0.22 for every series. v13 0.65 (bootstrap 95% CI 0.22 to 1.14); S&P 500 0.71 (0.24 to 1.23). v13 minus S&P: -0.06, p = 0.58 (Jobson-Korkie-Memmel), bootstrap CI -0.28 to +0.15: **no difference can be detected.** v13 vs universe +0.10 (p 0.24). v13 against v11, v12, v14, v15, v16: differences -0.02 to +0.09, none significant. Only v13 against v10 is significant (+0.23, p 0.03): adding low vol and momentum to value + profitability helps. Deflated Sharpe of v13 (probability that its true Sharpe is above 0 after allowing for the number of tests): 98.5% at 12 tests, 97.8% at 25, 97.1% at 50. So the positive Sharpe is not a product of searching, but nothing shows it beats the S&P 500.

**What the checks mean for the choice (to be decided by the team):** v13, v15, v16 and v14 cannot be told apart on Sharpe. v13 has the best long history (1976-2025) and a mid-range January result. v14 has the same Sharpe at far lower volatility, but much lower return and it fails C1 by about 4% a year. The report should describe the strategy as a defensive multi-factor portfolio (low volatility first, then value, profitability, momentum), not as a pure value + profitability thesis.

## Growth family added (2026-11-28, at the user's request)

New columns in the panel and the live snapshot (`code/01_data.ipynb` B3; no download): `sgrowth` = a copy of sales growth `sg` used with sign +1 (the Screener's direction; `sg` stays in Investment with sign -1); earnings growth `eg` = (income - last year's income) / assets; cash-flow growth `cfg` = change in operating cash flow / assets (from 1989); gross-profit growth `gpg` = change in (revenue - COGS) / assets. Coverage 93-99% (cfg from 1990: 21% in 1990, 84% in 1996, 99% since 2011). R&D intensity needs Compustat `xrd`, which is not in our download, so it was not added. Family weight 0.5 like the others; v1 now tests 30 signals, v2 60.

**Step 2 (1990-2002):** only `cfg` passes (t 3.14; industry-neutral 3.10). `sgrowth` has the wrong sign (t -0.50: fast sales growers did worse, as the value research says), `eg` 1.13, `gpg` 0.97.

| Net | v1 | v2 |
|---|---|---|
| Score | 50% `dgp` + 50% `cfg` | 50% Growth (`cfg`) + 50% Profitability (6 signals) + 50% Investment (`inv_n`, `nsi_n`) |
| Walk-forward 2003-2025 Sharpe | 0.35 -> **0.32** (6.0%/yr) | 0.50 -> **0.53** (10.3%/yr, vol 18.8%) |
| Test 2003-2025 Sharpe / criteria | 0.26 -> 0.24, 1 of 4 | 0.47 -> 0.40, 2 -> 1 of 4 |
| 1976-1989 | **not meaningful** (see below) | **not meaningful** |

**Problem found (fixed the same day, see the next paragraph): the 1976-1989 rows of v1 and v2 showed a portfolio that holds only cash** (Sharpe -0.55, volatility 1.1%). `cfg` needs operating cash flow, which Compustat has only from about 1988, and the score rule leaves a stock unscored when it lacks data for an active family, so before 1989 no stock is scored and the portfolio sits in T-bills. The leaderboard's "never-used Sharpe" and "all-years" numbers for v1 and v2 are therefore not usable. The same would happen to any score with a family made only of cash-flow signals. Fixed recipes and the robustness checks are unchanged (v13 still 0.65).

## Chen-Zimmermann list completed where possible without a download (2026-11-28/29, at the user's request)

Checked against last year's Group 2 list of 25 Chen-Zimmermann signals: 14 were already in our data. Added now as columns (panel; snapshot or Step 6 for the live list), no download: operating leverage `opl` = (COGS + SG&A) / assets (Novy-Marx 2011; exact), cash-to-assets `cash_at` (exact), ROIC `roic` = (income + interest) / (book equity + debt - cash) (approximation: no `ebit`/`nopi`), market leverage `mlev` = debt / market value (approximation: no total liabilities `lt`), net payout `netpay` = `dy` - `nsi` (approximation: no buyback/issuance fields), and `size` = log firm value (low is good; new Size family). **Not added (need a WRDS download, skipped by the user):** investment (capex) growth `capx`, inventory growth `invt`, R&D `xrd`, advertising `xad`, current ratio `act`/`lct`, quick ratio `rect`/`lct`. v1 now tests 36 signals, v2 72.

**Step 2 (1990-2002):** only industry-neutral operating leverage passes (`opl_n` t 2.14; raw `opl` has the wrong sign). `netpay_n` (t 2.89) passes the rules but is dropped as redundant with a stronger signal. `size` fails (t 0.76), as do `cash_at`, `roic`, `mlev`. Effect: v2 swaps `ato_n` for `opl_n` in its Profitability family; walk-forward Sharpe 0.53 -> **0.51**, test 0.40 (1 of 4). v1 unchanged (0.32). Fixed recipes and checks unchanged (v13 0.65).

## Score rule fix: a family without data is left out on that date (2026-11-28, at the user's request)

**Rule before:** a stock was scored only if it had data for every active family, so a family with no data on a date left the whole universe unscored and the portfolio sat in cash that year. This hit `cfg` and `cop` before 1989 (no operating cash flow in Compustat), `mom12_2` in January 1976 (the panel starts July 1975) and `vol36` in 1976 (fewer than 12 past returns).

**Rule now** (`score_spec` in the engine of every notebook): a family with data for under half of the stocks on that date is left out on that date, and stocks are scored on the other families with their weights rescaled. If no family has enough data, all are used as before (so a one-family score still scores the stocks that have data). The live list is unaffected (every family has 92-99% coverage in October 2026).

**Effect.** Every 2003-2025 number (walk-forward, test, checks notebook statistics) is unchanged. Only years with a missing family change:

| Sharpe, net | 1976-1989 (never used) before -> now | All years 1976-2025 before -> now |
|---|---|---|
| v1 | cash only -> 0.30 | cash 1976-88 -> 0.26 |
| v2 | cash only -> 0.55 | cash 1976-88 -> 0.47 |
| v11 | 0.54 -> 0.58 | 0.62 -> 0.63 |
| v12 | 0.68 -> 0.72 | 0.63 -> 0.64 |
| **v13** | **0.74 -> 0.78** | **0.72 -> 0.735** |
| v14 | 0.64 (unchanged) | 0.63 (unchanged) |
| v15 | 0.53 -> 0.57 | 0.66 -> 0.67 |
| v16 | 0.76 -> 0.82 | 0.67 -> 0.68 |
| v10 | 0.54 (unchanged) | 0.505 (unchanged) |

Formation-month check, 1976-2024, v13: 0.74 / 0.77 / 0.67 / 0.68 (Jan / Apr / Jul / Oct). Earlier 1976-1989 figures in this file were measured with 1976 in cash (one year of 14).

## Sixteen more candidate signals (2026-11-28, at the user's request)

**Added as columns of `Data/processed/panel_monthly.parquet`** by `code/01_data.ipynb` (no download, no new file). The accounting ones are also in `live_snapshot.parquet/.csv`; the return-based ones are computed live in Step 6 from CRSP returns to Dec 2025 plus Compustat monthly returns to Oct 2026. ALL CHECKS PASS.

| Family | Signal | Definition (sign: + high is good, - low is good) |
|---|---|---|
| Profitability | `roe` (+) | income before extraordinary items / book equity |
| Profitability | `pm` (+) | income / revenue (profit margin) |
| Profitability | `gm` (+) | (revenue - COGS) / revenue (gross margin) |
| Profitability | `cop` (+) | operating cash flow / assets (cash-flow profitability; from 1989) |
| Profitability | `ebitda_at` (+) | EBITDA / assets |
| Profitability | `dgp` (+) | change in gross profitability vs the previous fiscal year |
| Profitability | `roa_vol5` (-) | volatility of ROA over the last 5 fiscal years (earnings stability) |
| Profitability | `ato` (+) | revenue / assets (asset turnover) |
| Profitability | `lev` (-) | (long-term + current debt) / assets |
| Profitability | `icov` (+) | EBITDA / interest, capped -50 to 100 (100 = no interest, positive EBITDA); about 80% coverage because interest is often not reported |
| Investment (new family) | `inv` (-) | asset growth (was already in the data, now a candidate) |
| Investment | `sg` (-) | sales growth |
| Investment | `nsi` (-) | net share issuance over 12 months = log(ME t-1 / ME t-13) - log(total return) + log(1 + `dy`) (approximation: our CRSP file has no split factor) |
| Value | `ltrev` (-) | long-term reversal: return t-60 to t-13 (coverage 69-85%, so it often fails the 80% coverage rule) |
| LowVol | `beta` (-) | market beta, 36 monthly returns to t-1 (at least 24) against the value-weighted market of all CRSP stocks (live: against the S&P 500) |
| LowVol | `ivol` (-) | idiosyncratic volatility from the same regression |

Short-term reversal was not added (it needs monthly trading; we rebalance yearly). Publication years in the settings are approximate.

**Where they are candidates.** All 16 are in every test's signal list (v1 now tests 26 signals, v2 52 with industry-neutral versions, v10-v16 up to 60). Family weights in the settings now give every family 0.5, so families that pass get equal weight. The fixed recipes (v10-v16) do not change: their scores are named in advance.

**What changed (Step 2 on 1990-2002).** Passing now: raw `dgp` (t 3.13); industry-neutral `dgp_n` 4.06, `inv_n` 3.46, `nsi_n` 3.24, `gm_n` 2.43, `cop_n` 2.29, `ato_n` 2.10 (plus `gp_n` 2.90 and `op_n` 2.13 as before). Everything else fails (`beta`, `lev_n` have the wrong sign).

| Net | v1 before -> now | v2 before -> now |
|---|---|---|
| Score | none (nothing passed) -> 100% `dgp` | 100% Profitability (`op_n`, `gp_n`) -> 50% Profitability (`op_n`, `gp_n`, `gm_n`, `cop_n`, `dgp_n`, `ato_n`) + 50% Investment (`inv_n`, `nsi_n`) |
| Walk-forward 2003-2025 Sharpe | 0.42 -> **0.35** (6.6%/yr, -3.5% vs universe, t -2.3) | 0.52 -> **0.50** (10.0%/yr, vol 19.8%) |
| Test 2003-2025 Sharpe / criteria | n/a -> 0.26, 1 of 4 | 0.40 -> 0.47, 1 -> 2 of 4 |
| Never used 1976-1989 Sharpe | n/a -> 0.30 | 0.33 -> 0.51 |

Reading: the new signals do not improve the rule-selected tests where it matters (walk-forward); the extra passes on 1990-2002 (with 52 candidates the Bonferroni bar is about t 3.3, so only `dgp_n`, `inv_n` and possibly `nsi_n` would count as strong) do not carry into 2003-2025. Fixed recipes and the robustness checks are unchanged (v13 still 0.65). These are more tries, which the trial count of the deflated Sharpe should reflect.

## 6-month and industry momentum added to the data (2026-11-28, at the user's request)

The class Screener lists three momentum signals. **12-1 momentum** was already ours (`mom12_2`, return t-12..t-2; the name counts the last month in the window, the Screener's counts the skipped month). Added as new columns of `Data/processed/panel_monthly.parquet` by `code/01_data.ipynb` (B2), no download and no new file:

| Signal | Definition | January coverage (fund universe) |
|---|---|---|
| `mom6_2` (6-1 momentum) | return t-6..t-2, at least 4 monthly returns, unbroken span | 96-100% |
| `indmom` (industry momentum, Moskowitz and Grinblatt 1999) | value-weighted `mom12_2` (capped at +1000%) of all companies in the same 2-digit SIC industry, one class per company, weights = last month's firm value, at least 5 companies | 99-100% from 1977 |

Rank correlations (January, pooled): `mom12_2`-`mom6_2` 0.64, `mom12_2`-`indmom` 0.45, `mom6_2`-`indmom` 0.30. Live: Step 6 computes both from CRSP returns to Dec 2025 plus Compustat monthly total returns to Oct 2026, as for `mom12_2` (coverage 98% and 99%); `indmom` uses every US common stock in the snapshot with its SIC code. ALL CHECKS PASS in `01_data.ipynb`.

**Use.** Both are Step 2 candidates (raw and industry-neutral) in every test that has a Momentum family (v11, v13, v15, v16); they are **not** in any recipe (the fixed recipes keep `mom12_2` only) and not in v1/v2 (whose thesis excluded momentum). On 1990-2002 both fail Step 2: `mom6_2` t 1.11 (industry-neutral 1.60), `indmom` t -0.23 (industry-neutral 0.20). **All results and the v13 holdings preview are unchanged**; only Step 2 tables have new rows and settings fingerprints changed.

## Dividend yield added to the data (2026-11-28, at the user's request)

**What changed.** `dy` = total common dividends of the fiscal year (Compustat `dvt`, already in `compustat_annual_v2.csv`) / the firm's market value, built exactly like `ep` (same six-month reporting lag, same 18-month age limit, so no look-ahead). It is a new column in `Data/processed/panel_monthly.parquet` and in `live_snapshot.parquet/.csv`, made by `code/01_data.ipynb` Part B (`BOUNDS` and `SIGNALS` in the settings cell, `dvt` kept in B3, `price_signals` in B3). No new download and no new file. Values outside 0 to 1 are blanked. `ebitda_ev` was already in both files. Part D checks: ALL CHECKS PASS (live coverage of all ten signals 90.8%).

**Coverage (January, fund universe).** 97-100% in every year. Dividend payers: 96% of companies in 1976, 48-54% since 2004; live snapshot 55% of the 2,320 companies passing the fund rules (coverage 99%). Among companies with financial statements, `dvt` is missing for only about 1% (non-payers report 0), so 0 means "pays none". About half the universe ties at 0, so ranking by `dy` mostly separates payers from non-payers.

**What it changed.** `dy` is a candidate signal in every strategy notebook (raw and industry-neutral, so v2 now has 20 candidates). It fails Step 2 on 1990-2002 (t -0.07 raw, wrong sign; t 0.04 industry-neutral) and never enters any walk-forward score. It is not in any fixed recipe. **All results are unchanged** (every walk-forward, test, era and robustness number; the checks notebook too); only the Step 2 tables have a new row and the settings fingerprints changed (the leaderboard's "settings versions" rose by one).

## Step 1: data panel, DONE 2026-11-23

**One notebook for the whole step: `code/01_data.ipynb`.** Part A: optional downloads (WRDS and Ken French; the WRDS part runs only when `DOWNLOAD_FROM_WRDS = True`). Part B: stock-month panel and live snapshot. Part C: benchmarks table. Part D: all checks (the last cell must say ALL CHECKS PASS).

Outputs in `Data/processed/`: `panel_monthly.parquet` (3,070,820 stock-months, 24,624 stocks, July 1975 to Dec 2025), `live_snapshot.parquet` and `.csv` (3,876 US common-stock issues at 2026-10-31), `benchmarks_monthly.csv` (760 months, 49 columns), `ff_factors_reference.csv`, `ff_style_portfolios_monthly.csv`. Column meanings are in `Data/README.md`.

| Choice | What the code does | Why |
|---|---|---|
| Panel row | one row per stock per month; `ret` is month t; every signal and flag is known at the end of month t-1 | a backtest can sort on a row and earn that row's `ret` with no look-ahead |
| Stock universe | CRSP new table: `sharetype` NS, `usincflg` Y, `issuertype` CORP or ACOR, exchange N/A/Q | common stock on NYSE, AMEX, NASDAQ; no ADRs, REITs, foreign-incorporated |
| Returns | `mthret` (already includes delisting returns); set to missing for a stock's first month and after a gap | those are part-period or multi-month returns |
| Delisting losses | 81 performance-related delistings with no final return get -30% (NYSE/AMEX) or -55% (NASDAQ); flagged in `delist_assumed`; `ret_raw` keeps the unadjusted return | survivorship |
| Rebalance | form from the **January rows** (December month-end data), hold the 12 rows January to December | matches the January 1 investment |
| Accounting lag | a fiscal year is used 6 months after its end, and only while at most 18 months old; company link must be valid at the formation month | no look-ahead |
| Value ratios | divide by the **firm's** market value at the formation date (all listed share classes added up) | book equity is for the whole company |
| One class per company | `is_primary_lag` marks the biggest share class; select only those rows | avoid holding GOOG and GOOGL as two stocks |
| Fund flags | `univ_basic`: price >= $5 and >= 5M shares; `univ_fund`: also firm market value >= $250M (all at end of last month) | ASAM Screener placeholders (to confirm) |
| Nine signals | `bm_cur`, `sp_cur`, `ep`, `cfp`, `ebitda_ev` (value); `op`, `gp`, `roa`, `accruals` (profitability); definitions in the table below | the team's thesis: profitable and cheap |
| Implausible values blanked | B/M > 20, S/P > 50, `op`/`ep`/`cfp`/`ebitda_ev`/`roa`/`accruals` beyond +-5, `gp` outside -2..3, asset growth outside -90%..+1000%, momentum > +1000% | usually tiny book equity or filing errors |
| Industries | `ff12` = Fama-French 12 industries from last month's SIC code (for the sector cap in the backtest); `gsector` = current GICS sector (labels only) | GICS history is not available |
| Liquidity | `adv_lag` = last month's dollar volume / 21 days, $ millions | optional filter; early NASDAQ volume is overstated by dealer trades |
| Controls | `inv` (asset growth) and `mom12_2` kept only to check against Ken French and as controls | not signals |
| Live snapshot | Compustat monthly prices at 2026-10-31; same signal code; REITs excluded by SIC 6798 (approximate); one class per company | CRSP ends Dec 2025 |
| Benchmarks | `bench_main` = SPY from Feb 1993, Ken French market before; ETFs from CRSP to Dec 2025 and Compustat monthly returns to Oct 2026; RSP and RPV ids compounded in April 2018 | one table for every comparison |

Results of the checks (all passed):

* **No look-ahead:** accounting age always 6 to 18 months; lagged columns equal last month's values; no returns across gaps; fund flags follow the rules.
* **Ken French factors rebuilt from our panel** (July 1976 to Dec 2025): value with Ken French's own timing 0.983, profitability 0.963, investment 0.942, momentum 0.999. The monthly-updated value factor (current price) correlates 0.838, as expected for a different strategy.
* **Course file:** returns and market values agree (rank correlation 1.000). Its signals differ by design (other timing).
* **Fund universe:** about 2,300 stocks at each January formation since 2002; signal coverage 83% to 99% (cash-flow signals thinner before 1988).
* **Snapshot:** 2,341 issues, 2,320 companies pass the fund rules, 2,114 have all nine signals; market values match CRSP for December 2025 (median ratio 1.000).
* **Benchmarks:** SPY vs Ken French market correlation 0.987; CRSP and Compustat ETF returns for Dec 2025 agree to 0.01 percentage points; 22 ETFs without gaps.

Notes:

* The course file's `momentum` at month t covers t-11..t-1 (no skipped month); do not use it.
* `ff_signals_final_v2.csv` (course file, to Dec 2024) now sits in `Data/raw/`; the check notebook finds it there or in `processed/`. It can be deleted after Step 2 if nobody needs the cross-check.
* Coverage of the nine signals in the fund universe at the January formations is shown in `code/01_data.ipynb`, Part D1.

## Step 2: signal tests, DONE 2026-11-23 (`code/02_signal_tests.ipynb`)

Only the **build years** (holding years 2002-2013, formation each January) are used; the notebook asserts that no row after December 2013 is loaded. The 2014-2025 test years stay untouched until the finished strategy is tested once.

**Method.** Each January, fund universe (one class per company) sorted into five equal-weighted groups on each signal, held 12 months with annual rebalancing; also the top 50 stocks; a vanished stock turns into cash. Fama-MacBeth regressions (monthly, returns capped at 1% / 99%, standardised signals capped at +-3, Newey-West t with 6 lags). Long-only results gross and net (20 bps per side traded + 10 bps a year).

**Keep rules, written before looking at results:** R1 spread Q5-Q1 positive; R2 Newey-West t >= 2.0; R3 coverage >= 80% of the universe; R4 positive in both halves (2002-07, 2008-13); R5 top group beats the equal-weighted universe; then drop a signal if it is correlated above 0.8 with a stronger kept one. Strength labels: "strong" t >= 2.8 (the bar for nine tests), "pass" 2.0 to 2.8.

| Signal | Verdict | Q5-Q1 per year (t) | Top group vs universe (t) | Notes |
|---|---|---|---|---|
| `sp_cur` | **kept** | 10.4% (2.36) | +4.4% (2.11) | positive in both halves |
| `cfp` | **kept** | 10.3% (2.63) | +4.0% (2.14) | best value signal; Fama-MacBeth t 3.0 among value signals |
| `ebitda_ev` | **kept**, flag | 9.8% (2.22) | +3.6% (2.07) | strongest when all nine are tested together (t 2.8); published 2011, committee review |
| `gp` | **kept**, flag | 6.1% (2.59) | +1.7% (1.61) | helps by avoiding the worst group, little by finding the best; published 2013, committee review |
| `accruals` | **kept**, weakest | 3.8% (2.10) | +0.9% (0.60) | independent information jointly (Fama-MacBeth t 2.0 to 2.7) |
| `bm_cur` | dropped (R2) | 4.3% (1.47) | +1.8% (0.95) | top group (10.5%) not better than Q4 (11.0%) |
| `ep` | dropped (R2) | 5.7% (1.42) | +2.1% (1.08) | beats Q1 in only 7 of 12 years |
| `roa` | dropped (R2) | 5.2% (1.50) | +0.4% (0.37) | top 50 is -2.9% vs universe |
| `op` | dropped (R2), close call | 6.0% (1.65) | +1.7% (1.49) | Fama-MacBeth t 2.0 with size control; published 2015 |

**Findings.** (1) Cheapness works through cash-flow-type ratios (sales, cash flow, EBITDA over price or enterprise value), not through book value or earnings-to-price. (2) Profitability mainly screens out the worst companies; on its own a long-only top 50 gains little, so Step 3 must show that adding it to value helps. (3) No signal reaches the "strong" bar; twelve years is short. (4) Costs lower a top group's yearly return by about 0.3 points (top 50 about 0.4); top-group turnover about 70% to 135% a year, top-50 105% to 185%. (5) The equal-weighted universe earned 9.3% a year vs 6.1% for the S&P 500 in 2002-2013 (small-company tilt, not a signal effect). (6) Top-50 results are noisy (t 0 to 1.5).

Results saved in `output/step2_signal_tests.csv` and `output/step2_decisions.csv`.

**For Step 3:** one score from the five kept signals with fixed weights (no fitting): average of the standardised value signals, average of the standardised profitability signals, equal weight to the two families; compare with the best single signal and with value alone, on 2002-2013 only.

## Step 3: the score, DONE 2026-11-23 (`code/03_score.ipynb`)

Build years 2002-2013 only (asserted in the notebook); the 2014-2025 test years are untouched.

**The score (fixed by rule, no fitting).** Each signal is standardised across the stocks of one formation date and capped at +-3 (Screener rule S1); factor score = average of its signals, standardised again; **stock score = 50% value factor + 50% profitability factor**. A factor needs at least half of its signals, otherwise the stock is not scored. Ties go to the larger uncapped score. Signals: value = `sp_cur`, `cfp`, `ebitda_ev`; profitability = `gp`, `accruals` (the five kept in Step 2, read from `output/step2_decisions.csv`). The function `score_stocks(df)` returns scores and ranks for any formation set; `rank_formation(year)` gives the ranked list of a January.

**Decision rule, declared before the results:** adopt the combined score unless value alone beats it with a Newey-West t >= 2 on the monthly return gap in both the top 50 and the top 20%. Result: C minus A is t 0.08 (top 50) and t -0.20 (top 20%), so **the combined 50/50 score is adopted**.

| Build years 2002-2013 | Combined | Value only | Profitability only | Best single (`cfp`) |
|---|---|---|---|---|
| Top 50, yearly return gross / net | 15.3% / 14.9% | 14.6% / 14.2% | 12.0% / 11.6% | 12.4% / 11.9% |
| Top 50, excess over universe (t) | +6.8% (1.87) | +6.6% (1.59) | +3.0% (1.06) | +4.6% (1.05) |
| Top 50, Sharpe / information ratio | 0.63 / 0.63 | 0.58 / 0.53 | 0.55 / 0.37 | 0.50 / 0.38 |
| Top 50, worst drawdown / worst year | -61.7% / -36.1% | -69.4% / -41.2% | -51.2% / -33.9% | -73.9% / -50.4% |
| Top 20%, net return; excess (t) | 12.7%; +4.0% (2.40) | 12.7%; +4.2% (2.06) | 11.0%; +2.1% (1.77) | 12.8%; +4.0% (2.14) |

Reference (same years): equal-weighted universe 9.3% a year, worst drawdown -51.6%, worst year -36.0%; S&P 500 6.1%, -50.8%, -36.8%. Alternatives: five signals equal-weighted 14.2% net, value with a quality screen (drop the 30% least profitable) 15.0% net; neither differs meaningfully from the combined score.

**Findings.** (1) On return the combination equals value alone; it is better on risk (smaller drawdown, higher information ratio). The combination is adopted because nothing beats it clearly, not because it earns clearly more. (2) Profitability carries independent information (Fama-MacBeth t 2.2 with value controlled) but does not rescue cheap-but-poor stocks in this sample: among the cheapest third, most profitable minus least profitable is +0.8% a year (t 0.5); profitability matters among middle and expensive stocks. (3) **Industry concentration:** the combined top 50 averages 39% in one industry (Shops: retail and services, 38.5% against 10.8% in the universe); value alone 26%; finance, business equipment and health are under-weighted. **A sector cap is essential in Step 4 and results must be re-checked with it.** (4) Small-company tilt: median top-50 stock $656M vs $1,144M for the universe, 66% under $1 billion. (5) Worst drawdown about 10 points worse than the market. (6) Top-50 results are noisy: the weight on value at 0 / 0.25 / 0.5 / 0.75 / 1 gives top-50 net 11.6% / 10.4% / 14.9% / 14.7% / 14.2%; weights were therefore fixed, not chosen. (7) Turnover about 150% of value (buys plus sells) for the top 50, costing about 0.4 points a year; 3 to 27 stocks a year are left out for missing data. (8) Enterprise-value ratios are not meaningful for financial companies; check any financial name by hand in Step 6.

A preview on the October 31, 2026 snapshot (no returns used) scores 2,304 of 2,320 stocks; the top names are mostly small consumer-discretionary companies. The real holdings are chosen in Step 6.

Results saved in `output/step3_score_tests.csv` and `output/step3_weight_sensitivity.csv`.

**For Step 4:** 50 names, equal weights, at most 5% per stock, 10% cash, a sector cap (Fama-French 12 industries in the backtest), one share class per company; re-run the backtest with these rules; the ETF share is decided there.

## Step 4: portfolio rules, DONE 2026-11-23 (`code/04_portfolio.ipynb`)

Build years 2002-2013 only (asserted); the 2014-2025 test years are untouched. Rule values are the fund's limits (Screener defaults, to confirm with the instructor), not parameters to optimise.

**Final rules.** 50 stocks (best-ranked that pass the rules), one share class per company; **liquidity: average daily volume >= $1M**; **industry cap 25% = at most 12 names per industry** (go down the ranking, skip a name whose industry is full; Fama-French 12 industries in the backtest, GICS sectors for today's stocks); **equal weights, at most 5% per stock** (the Screener's score-proportional weights are a sensitivity); **10% cash** earning the risk-free rate; rebalance every January, buy and hold in between; costs 20 bps per side + 10 bps a year, shown gross and net. `build_portfolio(...)` turns any scored stock list into holdings; the backtest engine reproduces Step 3's no-rules top 50 exactly (asserted).

**ETF share: decided by the team on 2026-11-23 = 30%.** Portfolio = **about 60% in 50 stocks (about 1.2% each, $3,000 at $250,000), 30% in one to three value + profitability ETFs, 10% cash.** The ETFs are chosen in Step 6; in the build years they were represented by a stand-in (Ken French value and profitability portfolios, less an assumed 0.30% fee, a placeholder).

| Build years 2002-2013, net | Net return | Sharpe | Worst drawdown | Edge over universe (t) |
|---|---|---|---|---|
| 0. No rules (Step 3 top 50) | 14.9% | 0.63 | -62.0% | +6.4% (1.76) |
| 1. + industry cap 25% | 14.2% | 0.61 | -61.6% | +5.8% (1.77) |
| 2. + liquidity floor $1M | 12.7% | 0.55 | -61.6% | +4.4% (1.39) |
| 3. + 10% cash = final rules (stocks only) | 12.0% | 0.56 | -57.0% | +3.2% (1.20) |
| Equal-weighted universe / S&P 500 / IWD | 9.3% / 6.1% / 7.0% | 0.50 / 0.37 / 0.41 | -51.6% / -50.8% / -55.4% | |

| ETF share (stocks held) | Net return | Sharpe | Worst drawdown | Edge over universe (t) | Tracking error vs S&P | Turnover |
|---|---|---|---|---|---|---|
| 0% (90%) | 12.0% | 0.56 | -57.0% | +3.2% (1.20) | 12.3% | 138% |
| 15% (75%) | 11.5% | 0.55 | -55.8% | +2.6% (1.14) | 10.9% | 116% |
| **30% (60%)** | **11.0%** | **0.55** | **-54.6%** | **+1.9% (1.04)** | **9.6%** | **94%** |
| 50% (40%) | 10.3% | 0.54 | -53.0% | +1.0% (0.74) | 7.9% | 63% |

**Findings.** (1) The industry cap was not the driver of Step 3's result: it skips about 13 stocks a year, cuts the biggest industry from 39% to 24% and costs 0.7 points a year; the cap level (none to 15%) hardly matters (11.5% to 12.4%). (2) **The liquidity floor is the biggest drag, 1.5 points a year** (no floor 13.4%, $1M 12.0%, $5M 10.0%); with positions of about $3,000 to $4,500 a $1M floor is very conservative: **ask the instructor whether it applies to a $250K portfolio**. (3) 10% cash costs 0.7 points and cuts the worst drawdown by about 5 points. (4) Fewer stocks earn more (30: 12.7%, 50: 12.0%, 75: 11.2%, 100: 10.1%); score-proportional weights give the same return with more concentration (biggest industry 36% vs 24%), so equal weights stay. (5) Risk: beta 1.24, tracking error 12% vs the S&P 500, 63% of stocks under $1 billion, worst drawdown -57% vs -51% for the market. (6) **The edge is not statistically established**: +3.2% a year over the universe, t 1.2. It depends on the rebalance month and on one year: from January the portfolio beat the universe in 9 of 12 years, from June in 6 of 11 (net 8.3%, edge +0.2%, t 0.06); yearly gaps swing from -18 to +31 points; the January result leans on the 2009 portfolio (+30.7 points). Simple averages of yearly gaps: January +3.8% (+1.3% without 2009), July +1.0%. Claims to the committee should rest on the economic logic, the academic evidence and the final test, not on this backtest alone. (7) ETFs: the Sharpe ratio is flat; they lower risk and trading and cost about half a point a year per 15% share.

Dry run on the October 31, 2026 snapshot (preview, not holdings): 50 of 2,304 scored stocks, 12 in Consumer Discretionary (the cap), 7 Staples, 7 Health Care, 6 Financials, 6 Industrials; several picks trade near $5 to $7 with market values of $300M to $500M, a few are financial companies (their ratios are less reliable).

Results saved in `output/step4_rules_results.csv`, `step4_sensitivity.csv`, `step4_etf_share.csv`, `step4_final_rules_returns_build_years.csv`.

**For Step 5:** run the finished rules (50 stocks, 12 per industry, $1M, equal weights, 10% cash, 30% ETF sleeve) once on the untouched 2014-2025 years; compare with the benchmarks, factor regression, first vs second half, robustness (30 and 100 stocks, double costs, June formation).

## Step 5: the one-time test on 2014-2025, DONE 2026-11-23 (`code/05_test.ipynb`)

**The test is spent.** The frozen strategy (five signals, 50/50 score, 50 stocks, equal weights, 12 per industry, $1M a day, 10% cash, January rebalance, 30% ETF sleeve with a stand-in) was run **once** on the untouched years. Before running, the engine was checked on the build years and reproduced Step 4's numbers exactly (zero difference on every statistic). The success criteria were written before the run. **Rules are not to be changed because of this result**; anything changed afterwards is a post-test choice and must be reported as such (the test years are then no longer out-of-sample).

**Verdict: NEEDS REVIEW (C1, C2, C4 not met).**

| Net of costs, 2014-2025 | Stock sleeve (90/10) | Planned (60/30/10) | Equal-weighted universe | S&P 500 | IWD |
|---|---|---|---|---|---|
| Yearly return | 7.9% | 8.8% | 8.6% | 13.4% | 9.3% |
| Sharpe | 0.36 | 0.42 | 0.45 | 0.83 | 0.56 |
| Worst drawdown | -47.6% | -42.1% | -29.3% | -23.9% | -26.7% |
| Edge over universe (t) | +0.8% (0.24) | +0.9% (0.39) | | | |
| Edge over S&P 500 (t) | -3.0% (-0.61) | -2.9% (-0.74) | | | |

Criteria declared before the run: **C1** planned portfolio beats the S&P 500: 8.8% vs 13.4%, NO. **C2** stock sleeve beats the equal-weighted universe: 7.9% vs 8.6%, NO. **C3** out-of-sample Sharpe at least half of the build years' (0.56): 0.36, YES. **C4** beats the universe in at least 6 of 12 years: 4 of 12, NO. Flags H1 (look-ahead) and H4 (era drift) not raised.

**Findings.** (1) The build-year edge vanished: edge over the universe +3.2% (t 1.2) became +0.8% (t 0.24); Sharpe 0.56 became 0.36. (2) **No alpha after the known factors**: +0.1% a year (t 0.04) on the Fama-French-Carhart six factors; loadings market 1.20, small companies 1.10 (t 12.6), value 0.27 (t 2.4), momentum -0.21, **profitability 0.06 (t 0.4)**; R-squared 0.87. The portfolio behaved like a high-beta small-company value fund. (3) A bad period for that style: S&P 500 13.4% vs universe 8.6%, IWD 9.3%, equal-weight S&P 10.4%, Vanguard Value 10.7%; the planned portfolio is 0.5 to 1.9 points behind the three value or equal-weight funds and 4.6 behind the S&P 500. (4) Unstable: first half 2014-2019 5.5% a year (2.1 points behind the universe), second half 2020-2025 10.4% (3.8 ahead); wins in 2016 (+24 points), 2021 (+38), 2023 (+13); losses 2017 (-20), 2025 (-14), 2015 (-13), 2024 (-9). (5) Mechanics are not the story: costs 0.4 points a year; N 30 / 100: 8.3% / 8.4%; liquidity floor $0 to $5M: 8.7% to 8.1%; score weights 8.3%; no cash 8.4%; no industry cap 6.5%; June rebalance 5.0%. (6) ETFs helped this time (stand-in 0%/15%/30%/50%: 7.9%/8.4%/8.8%/9.4%; drawdown down to -38.3%); with the real IWD as the 30% sleeve 8.3%. The 30% choice is not changed.

**The value-only result, to read but not act on.** A score with only the three value signals earned 12.5% a year (Sharpe 0.52, +5.3% over the universe, t 1.27, +1.5% over the S&P 500) against 7.9% for the combined score: in 2014-2025 the profitability signals (gross profitability, accruals) did not help. Step 3 adopted the combined score by a rule fixed on the build years. Switching to value-only now would use the test years to choose, so the strategy would have no clean test left; if the team does it anyway it must say "chosen after seeing 2014-2025" and rest on the full 2002-2025 history. A defensible use: report it as a finding and a hypothesis, keep the frozen plan.

**What to tell the committee.** The frozen strategy showed no edge over its style peers or the S&P 500 in 2014-2025, no factor alpha, a lower Sharpe ratio than the market, and drawdowns about 20 points deeper than the S&P 500's. An honest test that fails is a valid project result. Whether and how to invest is the team's decision.

**Audit of 2016 and 2021 (2026-11-23, `code/05_test.ipynb` section 5.11; read-only, results unchanged).** The two big years (stock sleeve +42.6% and +56.8% net, universe about 18%) are **real**: the independent recomputation matches the engine to 16 decimals; 50 distinct companies each year; all 45 monthly moves beyond +-40% are supported by the price change (one return vs market-value mismatch, Tenneco May 2021, is a share-count update); the six positions that disappeared in 2016 were acquisitions with last returns near zero; winners were the rebounds of steel, chemicals and energy (2016) and retailers and energy (2021), and related funds (IWN, AVUV) moved the same way. **Finding: the test result rests on those two years.** Over the other ten years the stock sleeve earned 1.1% a year against 6.7% for the universe, beat it in 2 of 10 years and trailed it by 5.4 points a year on average; in 2016 and 2021 it earned 49.6% a year against 18.4%. The strategy is in effect a bet that cheap cyclical companies rebound. Worst years (2017, 2025) not audited.

Results saved in `output/step5_test_results.csv`, `step5_robustness.csv`, `step5_factor_regression.csv`, `step5_monthly_returns.csv`, `step5_yearly.csv`.

**For Step 6:** apply the frozen rules to the October 31, 2026 snapshot, check each name by hand, choose the ETFs (fees, size, holdings from the providers), size the orders for $250,000; attach the Step 5 result to the list.

## Open

*[Updated 2026-11-29: the current open items are in "Current state" at the top. The items below are the 2026-11-23 list: the ETF share is 0% since 2026-11-28; the liquidity floor and sector cap are in `instructor_questions.md`; publication years are flagged in each notebook's Step 2.]*

* Fund limits: still the Screener placeholders (about 50 names, 5% per stock, sector cap, 10% cash, $250M); confirm with the instructor.
* (Decided 2026-11-23) ETF share of the portfolio: 30%, see Step 4. **Changed 2026-11-28: 0% (90% stocks, 10% cash).**
* Ask the instructor whether the $1M-a-day liquidity floor applies to a $250K portfolio (it costs about 1.5 points a year in the build years).
* Live prices must be re-checked on the day of ordering (snapshot is October 31, 2026).
* Two kept signals were published after 2002 (`ebitda_ev` 2011, `gp` 2013) and need committee review (rule H1 of the Screener). Publication years in the Step 2 notebook are approximate, from memory: confirm before citing.

## Project decisions (answers from the team, 2026-11-23)

| Topic | Decision |
|---|---|
| Money and start | $250K, invested January 1 (2027). Submit everything by Dec 4, present Dec 9 |
| Instruments | Individual stocks and ETFs both allowed, **and both can be held in the same portfolio** (confirmed 2026-11-23) |
| Fund limits | Keep the Screener placeholders: about 50 names, 5% max per stock, sector cap, 10% cash, $250M min market value, price >= $5, >= 5M shares |
| Thesis | "Profitable firms trading at low prices beat the market": value + profitability. No momentum (it fades within a year, a poor fit for annual rebalancing) |
| Style | Long only, annual rebalancing |
| Trading costs | Report two sets of results everywhere: **gross** (no costs) and **net** (20 bps per side trading + 10 bps admin) |
| Data period | Refresh through the latest WRDS release; account for survivorship and look-ahead bias |

*[Later changes: no ETFs since 2026-11-28 (90% stocks + 10% cash); the thesis was widened by the fixed recipes (momentum and low volatility from v4-v6, growth tested in v11); the cost rule (gross and net) is implemented as "Results with and without costs" in every notebook.]*

### Rebalance date (Claude's choice): form the portfolio at the END OF DECEMBER, trade the first trading day of January

Each year: sort on data known at the December month-end, buy on January 1, hold through December, rebalance next January.

* Matches the January 1 investment date. A June (Fama-French) formation would leave the January 1 portfolio built on prices six months old.
* Value ratios use the current (December) price. Fama-French divide by the previous December's price, which is a year stale by the time the portfolio is held.
* No look-ahead: accounting data enters only after a fiscal year has been over for at least six months (December fiscal years are therefore used from June onward, and are in for the December formation).
* Sensitivity check: also run the same strategy with a June formation and report both. *[Done as the formation-month check (January, April, July, October) in `checks_robustness.ipynb`.]*
* For the live portfolio the latest CRSP month-end (about September 2026) is used for the stock list; prices must be re-checked on live data before ordering. *[Now: the live snapshot is Oct 31, 2026 from Compustat monthly data; refresh in late December.]*

### Benchmarks

1. **S&P 500 total return** (SPY from CRSP, 1993 on; CRSP value-weighted index before that). Main benchmark. *[As built: SPY from Feb 1993 and the Ken French US market before (the CRSP index table was not used); checked against published S&P 500 returns on 2026-11-29.]*
2. **CRSP value-weighted market** (`vwretd`) and **CRSP equal-weighted market** (`ewretd`). The equal-weighted one matters because the strategy holds about 50 equal-ish positions in smaller stocks.
3. **Russell 1000 Value** (IWD) and other value ETFs (IVE, VTV, RPV, IWN).
4. **Value + profitability ETFs** as direct competitors, and candidate ETF holdings: VLUE, QUAL, SPHQ, COWZ, AVLV, AVUV. Added to the download on 2026-11-23 (22 ETFs in total after the next run): DFLV, DFSV, VFQY, VFVA, VFMF, CALF, FNDX, SCHV.
5. **Ken French style portfolios** (`Data/processed/ff_style_portfolios_monthly.csv`): size x book-to-market and size x operating profitability, value-weighted. These match the style and size of what we hold.

### Test period

*[Superseded on 2026-11-28: build 1990-2002, test 2003-2025, never-used 1976-1989; see "Re-specified split".]*

Build and choose signals on holding years 2002-2013; test once, untouched, on 2014-2025 (formation Dec 2013 to Dec 2024). The legacy CRSP tables stop at December 2024; the new-format table `msf_v2` covers 2025 (see the update below). 2026 prices exist only in Compustat monthly data (to October 2026); that is used for the live snapshot, not for the test. **Update 2026-11-23 (after `WRDS_recent_data.ipynb`, report in `Data/raw/wrds_recent_schema_report.txt`):** the new-format table `crsp.msf_v2` runs to December 2025 and checks out against the old table, so **holding year 2025 (formation Dec 2024) is added and the test period becomes 2014-2025.** Compustat's monthly file `comp.secm` has real prices through **October 2026** (rows dated Nov and Dec 2026 are empty placeholders), so the live stock list uses an **October 31, 2026 snapshot** from `secm`.

What the checks found (so Step 1 maps the data correctly):

* **Universe mapping.** Old "common stock on NYSE/AMEX/NASDAQ" (share code 10/11, exchange 1/2/3) equals new `securitytype = EQTY` and `securitysubtype = COM` and `sharetype = NS` and `usincflg = Y` and `issuertype` = CORP **or ACOR** (ACOR is the pre-2000 label for ordinary companies; REIT is excluded) and `primaryexch` in N (NYSE), A (AMEX), Q (NASDAQ). Over the full history this reproduces 99.99% of the old stock-months (see the check below); REITs, ADRs and foreign-incorporated stocks are excluded, matching the fund rules.
* **Returns.** `mthret` already includes delisting returns (verified: old return compounded with old delisting return equals `mthret`), so no extra delisting step for the new months. Performance-related delistings in the new table all have a return.
* **Differences between tables** are data revisions: 99% of returns agree within 0.08 percentage points, 89 of 11,478 overlap rows differ by more than 0.1 point; share counts were stale in the old table's last month (50% differ in Dec 2024). The new table is used from October 2024 on.
* **Units.** `mthcap` is in $ thousands; `mthvol` is in shares, while the old `vol` is in hundreds of shares (multiply old volume by 100). In `comp.secm`, `cshom` is in raw shares (market value in $M = `prccm` x `cshom` / 1,000,000), `trt1m` is a percent return.
* **`secm` matches CRSP**: prices agree (ratio 1.00 at the median), returns agree for 90% of stocks within 0.07 points. Its fund-rule universe is about 2,460 stocks at Oct 2026 (about 9% above CRSP's count because it also contains REITs and similar).
* **ETFs**: all 14 are in `msf_v2` through Dec 2025 with a single id each (no RSP/RPV sponsor split), so 2025 ETF returns come from there. The CRSP index table has no 2025 data: use Ken French's market factor (`Mkt-RF` + `RF`) as the value-weighted market, and build the equal-weighted market from our own panel.

### Candidate signals for Step 2 (nine from 2026-11-23; dividend yield added 2026-11-28, so ten)

*[Later: about 40 signals (plus industry-relative versions) in value, profitability/quality, investment, growth, low volatility, momentum and size; since 2026-11-29 each test offers only its own families.]*

| Family | Signal | Definition |
|---|---|---|
| Value | `bm_cur` | book equity / current market equity |
| Value | `sp_cur` | revenue / current market equity |
| Value | `ep` | income before extraordinary items (`ib`) / market equity |
| Value | `cfp` | operating cash flow (`oancf`) / market equity |
| Value | `ebitda_ev` | EBITDA (`oibdp`) / enterprise value (market equity + debt + minority interest + preferred - cash) |
| Value | `dy` | dividend yield: total common dividends of the fiscal year (`dvt`) / market equity; 0 for non-payers (added 2026-11-28) |
| Profitability | `op` | operating profitability: (revenue - COGS - SG&A - interest) / book equity |
| Profitability | `gp` | gross profitability: (revenue - COGS) / total assets |
| Profitability | `roa` | `ib` / total assets |
| Profitability | `accruals` | -(`ib` - `oancf`) / total assets (low accruals = cash-backed earnings = higher quality) |

Excluded and why: momentum signals (thesis), asset and sales growth (investment/growth family, not in the thesis).

## Data changes for the next Step 1 run

Part A of `code/01_data.ipynb` (formerly `WRDS_data_code_v2.ipynb`; rewritten to run locally and save into `Data/raw/`) now downloads the following (the separate `WRDS_recent_data.ipynb` was retired and deleted; its Compustat monthly prices moved into the main notebook): CRSP monthly stock data from the new-format table `crsp.msf_v2` (1975 to Dec 2025, delisting returns included, ticker and industry on every row, no separate names or index tables); monthly returns of 14 benchmark and candidate ETFs from the same table; Compustat annual with earnings, EBITDA, cash flow, dividends, debt, cash, minority interest and fiscal year end month; the Compustat company header (GICS sector); and Compustat monthly prices to Oct 2026 for the live stock list. The course signals file is no longer regenerated; its code is in `old/WRDS_data_code_v2_legacy_crsp_with_outputs.ipynb`, which is also the only record of how `crsp_monthly_v2.csv` was made. The original Colab notebook was deleted.

Changes made to Step 1 on 2026-11-23 (all implemented; kept as the record of what was decided):

1. **December formation and a rolling six-month lag**: for a formation date, use the latest fiscal year whose end date is at least six months earlier. Value ratios divide by market equity at the formation date.
2. **New signals** from the list above.
3. **Delisting losses**: stocks delisted for performance reasons (code 500 or 520-584) with no delisting return get a -30% final return (NYSE/AMEX) or -55% (NASDAQ), the standard Shumway assumption. Prevents survivorship flattery.
4. **Firm-level market value** (`permco`): add up share classes for size and the $250M filter.
5. **Liquidity**: average daily dollar volume from CRSP volume, available as an optional filter.
6. **Names and sectors**: attach ticker, company name, SIC industry and GICS sector.
7. Keep the Ken French check, now against the official files, and add a check against the new ETF and index series.
8. **ETF clean-up**: RSP and RPV have two CRSP ids each (Rydex to Invesco sponsor change, 2018), and April 2018 appears under both with partial-month returns (the old id to April 6, the new id from April 9). Combine by ticker and **compound the two parts for that month** (RSP: (1-1.15%) x (1+1.54%) = +0.37%, matching the price change 99.48 to 99.85).
9. **One CRSP source** (decided and verified 2026-11-23): CRSP stock data come from `Data/raw/crsp_msf_v2_full.csv` (table `crsp.msf_v2`, 1975 to Dec 2025). Verified against the old table over all of 1975-2024 (section below), so the splice is dropped. Rules for using it: universe = `sharetype` NS, `usincflg` Y, `issuertype` CORP or ACOR, `primaryexch` N/A/Q (mapped to exchange 1/2/3); `mthcap` is $ thousands; `mthvol` is shares; **set the return to missing for a stock's first row and for any row whose previous month is missing** (the new table gives a part-period or multi-month return there; the old table left it blank); apply the standard loss assumption (-30% NYSE/AMEX, -55% NASDAQ) to the 81 performance-related delistings that have no delisting return in either table (their codes come from the old file `crsp_monthly_v2.csv`, which therefore stays in `raw/` for now).
10. **ETFs** come from the same table (full history, `etf_monthly_v2.csv`); replace the CRSP index series as described above (it is no longer downloaded).
11. **Live snapshot at 2026-10-31** from `compustat_secm_recent.csv`: US common stock (`tpci` = 0, `fic` = USA), `exchg` 11/12/14, primary issue (`primiss` = P), price >= $5, >= 5M shares, >= $250M. Signals from Compustat annual with the six-month lag (fiscal years ended by April 30, 2026), ticker and name from `secm`, sector from `compustat_company_v2.csv`. Re-check live prices before ordering.

## ETFs inside the portfolio (decided 2026-11-23: 30% of the portfolio)

*[Superseded on 2026-11-28: no ETFs; the portfolio is 90% stocks + 10% cash.]*

**SUPERSEDED on 2026-11-28:** no ETFs; the portfolio is 90% stocks + 10% cash (see 'Base universe and 90/10 portfolio' above). Kept as history.

**Structure:** a stock sleeve (signal-ranked, about 50 names, 5% cap per stock, sector cap) + an ETF sleeve (1 to 3 funds) + cash (10%).

**Why ETFs fit:** the signals rank individual stocks, so ETFs are not scored by them. ETFs are chosen by what they *do*, using data we already have: regress each candidate's monthly excess returns on the Ken French factors (`Mkt-RF`, `SMB`, `HML`, `RMW`, `CMA`, `UMD`). A fund that fits the thesis has a clearly positive `HML` (value) and `RMW` (profitability) loading, little momentum tilt, and a size that suits the portfolio.

**Data we have for ETFs:** full return history for 14 candidates (CRSP, to Dec 2025) and prices to Oct 2026 (Compustat monthly). Updated 2026-11-23: the download now has **all 22 candidates** (14 + DFLV, DFSV, VFQY, VFVA, VFMF, CALF, FNDX, SCHV), checked for gaps and duplicates. History starts: SPY 1993; IWM/IWD/IVE 2000; IWN 2000; RSP 2003; VTV 2004; RPV 2006; SCHV 2009; SPHQ 2012; VLUE/QUAL/FNDX 2013; COWZ 2016; CALF 2017; VFMF/VFQY/VFVA 2018; AVUV 2019; DFSV 2022 (47 months); AVLV 2021 (52 months); DFLV 2022 (37 months). Funds with fewer than about 60 months give noisy factor loadings. The three Vanguard factor ETFs are small (about $0.4 to 0.7 billion). **Data we do not have** (not in WRDS; take from the ETF provider's website): expense ratio, assets under management, current holdings and their overlap with the stock sleeve.

**History limits for the backtest:** AVLV starts 2021, AVUV 2019, COWZ 2016, QUAL and VLUE 2013, IWD/IVE/IWM 2000. For years before a fund existed, the ETF sleeve cannot be backtested with the fund itself; use the Ken French size x value and size x profitability portfolios as its stand-in and say so in the report. Report the stock sleeve alone, the ETF sleeve alone, and the blend.

**Rules:** share of the portfolio in ETFs: **30%** (decided by the team in Step 4 after seeing 0% / 15% / 30% / 50%); maximum per ETF; whether the 5% stock cap and the sector cap apply to ETFs (proposal: no); avoiding double counting when an ETF already holds a stock the stock sleeve picks.

## CRSP new table vs old table: full-history check (2026-11-23)

New file `crsp_msf_v2_full.csv`: 3,642,207 rows, 29,858 stocks, July 1975 to December 2025. Old file `crsp_monthly_v2.csv`: 3,063,389 rows to December 2024. Compared on the old universe (3,006,976 stock-months, 1975-07 to 2024-12):

| Check | Result |
|---|---|
| Same stock-months | 99.994% of old rows are in the new universe (the 178 others are foreign-incorporated stocks the old table classed as ordinary). The new universe has 0.6% extra rows (classification differences) |
| Universe size each December | 4,794 vs 4,766 (1980), 6,437 vs 6,358 (2000), 3,829 vs 3,804 (2024): within 1.3% |
| Prices | identical within 0.1% in every matched row |
| Shares outstanding | identical in 99.92% of rows; the rest are updates, mostly in 2020s |
| Market value | within 0.1% in 99.6% of rows |
| Volume | new = 100 x old at the median in every period (old was in hundreds of shares); exact match is lower for early NASDAQ rows |
| Returns | median difference 0; 99% within 0.1 percentage point; 1.0% of rows differ by more than 0.1 pt, 0.08% by more than 1 pt, 0.02% by more than 20 pt |
| Who is right when they disagree by more than 5 pt | the price change agrees with the **new** table in 880 of 1,107 testable cases (median error 0.0 vs 14.9 pt for the old table): the old table had some wrong returns |
| Returns only the new table has | 21,601 rows: 18,385 are a stock's first month (part-month), 1,034 follow a gap of more than one month; hence the "set to missing" rule above |
| Delistings | the new table flags 7,202 performance-related delisting months, all with a return. The 81 old performance-related delistings without a delisting return have only the ordinary last-month return in the new table too, and are not flagged: the final loss is missing in both |
| ETFs | 14 of 14 found, full history to Dec 2025; only RSP and RPV have two ids (see item 8) |

Verdict: use the new table as the only CRSP stock source. Old files `crsp_msf_v2_recent.csv` and `crsp_names_v2.csv` are no longer needed; `crsp_monthly_v2.csv` stays only for the 81 delisting codes.

## Folder layout (set up 2026-11-23)

```
Data/raw/          untouched downloads (WRDS files, Data/raw/ken_french/*.zip); code only reads these
Data/processed/    everything code creates from raw (panel, live snapshot, benchmarks, Ken French tables)
code/              one notebook per step: 01_data.ipynb (Step 1); Step 2 and later get their own
output/            results only (tables, charts, backtest output)
old/               previous WRDS notebook (legacy CRSP download); delete together with crsp_monthly_v2.csv
```

Details in `Data/README.md`.

## 2026-11-29: candidates limited to each test's own factors

**Problem.** Every notebook offered all candidate signals in Step 2 (Value, Profitability, Investment, LowVol, Growth, Size, plus Momentum where used), whatever the test's name. For the fixed recipes (v10-v16) this did not change the portfolio (the score is named in advance) but filled Step 2 with irrelevant tables. For the rule-selected tests it did: v1 ("value + profitability") had picked growth `cfg`, and v2 had picked growth `cfg` and investment `inv_n`, `nsi_n`.

**Decision (user).** Each notebook's candidates and family weights now match the factors in its name: v1/v2 = 9 Value + 17 Profitability signals (26; 52 with industry-neutral versions in v2); v10-v16 = only the families in their score (Momentum = mom12_2, mom6_2, indmom; LowVol = vol36, beta, ivol). Done in the generators (`gen_v1_v2.py`, `gen_v10_v13.py`, `gen_v14_v16.py`); all notebooks and `checks_robustness.ipynb` rerun with no errors.

**Effect.** v10-v16: identical results (as expected). v1: walk-forward Sharpe 0.32 -> 0.34, test 0.24 -> 0.26, frozen score = Profitability (dgp) only. v2: walk-forward 0.51 -> 0.52, test 0.40 -> 0.47, frozen score = 50% Profitability (op_n, gp_n, gm_n, cop_n, dgp_n, opl_n) + 50% Value (netpay_n). Ranking unchanged.

## 2026-11-29: beta and alpha on the leaderboard

Added to `output/leaderboard.xlsx` (code in the report cell of every strategy notebook; explained on the "Column guide" sheet): walk-forward CAPM beta, alpha/yr and alpha t; walk-forward six-factor (FF5 + momentum) market beta, alpha/yr and alpha t (all on the 90% stocks + 10% cash portfolio, net, Newey-West 6 lags); and the test-years six-factor beta/alpha/t for the stocks only, fully invested (the numbers in each summary.md). Reporting only: no setting changed, all results identical. No test has an alpha with t above 2; v1 has a significantly negative one.

## 2026-11-29: results with and without costs

Every strategy notebook now has a section **"Results with and without costs"** (after the walk-forward, before Step 6): for the build years, test years, never-used years, all years and the walk-forward, the portfolio's return, Sharpe, volatility, drawdown, edge over the universe, CAPM beta/alpha and six-factor alpha, once net of costs (20 bps per side + 10 bps a year) and once with no costs; the universe and S&P 500 (no trading costs either way); and the C1-C4 criteria recomputed without costs. Also in `summary.md` ("With and without costs"), `results.xlsx` (sheets "Costs vs no costs", "Costs vs no costs refs", "Criteria no costs") and seven "(no costs)" columns on the leaderboard. Code: `costs_block.py` + `report_block.py` in the generators. No setting changed; results with costs are identical.

**Effect:** costs take 0.3-0.4% a year and about 0.02-0.03 of Sharpe from every test (v13 walk-forward 0.65 -> 0.67 without costs; v15 0.67 -> 0.69). Ranking unchanged; no test reaches the S&P 500's 0.71 on 2003-2025 even without costs. Criteria: v11 goes from 3 to 4 of 4 without costs (it beats the S&P 500 on return, 11.5% vs 11.3%), v12 from 2 to 3; all others unchanged.

## 2026-11-29: tracking error / information ratio, and v17 (size-neutral v13)

**A. Against the S&P 500.** Every notebook's "Results with and without costs" section, `summary.md` and the leaderboard now show tracking error and information ratio against the S&P 500 (SPY from 1993; monthly difference, annualised; net of costs). Reporting only. Walk-forward 2003-2025: tracking error 6-12%; information ratio negative for every test except v11 (+0.05). Never-used 1976-1989: v16 0.55, v17 0.39, v13 0.36.

**B. v17 = v13 with size-neutral picking** (`portfolio.size_neutral = True`, code in `size_neutral.py`, off by default so no other test changes). Each January the 50 names are split across size groups (NYSE 30th / 70th percentile breakpoints of firm market value among NYSE firms in the fund universe) in proportion to each group's share of the universe's total market value; best-ranked names within each group; same liquidity floor and sector cap; shortfalls filled by the next best overall. Annual rebalance, universe, 50 names, caps, inverse-vol weights, 90/10 and costs unchanged.

**Result (net of costs):** walk-forward 2003-2025 Sharpe **0.80** (v13 0.65, S&P 0.71), volatility 12.1%, return 11.2%, max drawdown -35.5%, tracking error 5.9%, information ratio -0.08; never-used 1976-1989 Sharpe 0.81 (v13 0.78); all years 0.78 (v13 0.73); build years 0.72 (v13 0.87). Size loading 0.11 (v13 0.56); six-factor alpha +0.5% (t 0.43). Criteria 2 of 4 with costs (fails C1 by 0.1%/yr: 11.2% vs 11.3%), 4 of 4 without costs. Live preview median firm value $40.9bn (v13 $2.4bn).

**Caveat for the report.** The idea came from the factor regressions on the 2003-2025 test years (the size tilt), and large companies did unusually well in 2003-2025, so this is not a clean out-of-sample result. The never-used years 1976-1989 (Sharpe 0.81 vs 0.78) are the honest support; the build years are worse (0.72 vs 0.87). It is the 13th distinct recipe tried, which the deflated Sharpe should count. Not adopted; the choice stays with the team.

## 2026-11-29: v17 added to the robustness checks

`checks_robustness.ipynb` now includes v17 in all three checks (a `size_neutral_recipes` setting switches size-neutral picking on for v17 only); January results reproduce the v17 notebook. Results (net of costs):
* **Formation month, 2003-2024:** v17 0.82 / 0.78 / 0.83 / 0.79 (Jan/Apr/Jul/Oct), range 0.06, mean 0.80; above the S&P 500 (0.67-0.69) in all four months. 1976-2024: 0.79 / 0.77 / 0.79 / 0.71 (S&P 0.53-0.55). v13 by comparison: 0.59-0.68 and 0.67-0.77.
* **Sharpe statistics, 2003-2025:** v17 0.80, SE 0.23, bootstrap 95% CI 0.38 to 1.28. vs S&P 500: +0.09, p 0.28 (not significant), P(higher) 81%. vs universe: +0.25, p 0.02 (significant). v13 vs v17: -0.15, p 0.07, bootstrap CI -0.29 to -0.01 (v17 higher in 98% of draws).
* **Deflated Sharpe** (13 distinct tests): v17 99.6%, v13 97.6%; with 50 assumed tests 99.0% and 95.4%.
* The caveat stands: the size-neutral idea came from looking at the 2003-2025 regressions.

## 2026-11-29: benchmark checked and relabelled

**Check.** `bench_main` = SPY total return (CRSP) from Feb 1993, Ken French US market (Mkt-RF + RF) before. Calendar-year returns 2003-2024 match published S&P 500 total returns within -0.11%/yr on average (SPY's fee), largest gap -0.5% (2003); no missing months; aligned with the portfolio months (correlation 0.87-0.91 at lag 0, about 0 at +-1). Sharpe 2003-2025: SPY 0.707, US market 0.712. Correct as built.

**Relabel (outputs only, no number changed).** Wherever a period includes months before Feb 1993 the benchmark is now named for what it is: era table column "benchmark is"; the with/without-costs table has a "benchmark" column and "... vs benchmark" headings; summary.md has a benchmark note under the headline table; the all-years chart legend says "US market to Jan 1993, then S&P 500"; leaderboard columns renamed to "never-used information ratio vs US market (pre-1993)" and "all-years information ratio vs benchmark (US market before 1993)" (old names dropped automatically), plus a "main benchmark" entry in the Column guide; the checks notebook row is "S&P 500 (SPY; US market before Feb 1993)". 2003-2025 numbers are pure S&P 500 and keep "S&P" in their names.

## 2026-11-29: check 4, a walk-forward that also chooses the recipe

**Why.** Each fixed recipe (v10-v17) is tested without hindsight, but the choice between them was made by comparing 2003-2025 results. This check tests the choosing too.

**Rule (fixed before running).** Each January 2003-2025, hold the recipe with the highest net Sharpe of its January-formed returns from January 1990 to the previous December; v17 keeps size-neutral picking in the years it is held. Run as one portfolio, so switching costs are included (also the first purchase in 2003, about 0.2% once). Sensitivity, information only: a rolling 10-year window. Code: `meta_block.py` in `checks_robustness.ipynb`; the size-neutral switch can now be a set of years (`size_neutral_on`), no change to any strategy result (all 10 notebooks rerun, identical).

**Result (2003-2025, net).** The rule held v13 for 2003-2014 and 2016-2018, and v17 in 2015 and 2019-2025 (3 switches). Sharpe **0.71**, return 10.7%, volatility 13.5%, max drawdown -44.3%; vs S&P 500 -0.00 (p 0.99); vs universe +0.16 (p 0.11). 10-year window: 0.67. Checked: the series equals the chosen recipe's in every year except the January of a switch (cost).

**Reading.** A no-hindsight process that chooses among our recipes delivered about the S&P 500's Sharpe (0.71) with lower volatility and drawdown, better than any single pre-planned recipe except v17, and below v17's 0.80. v17's full 0.80 relies partly on hindsight: the rule only started preferring it in 2019.

## 2026-11-29: Step 2 test criteria fixed (risk-adjusted, no microcaps, long side first)

**Why.** (1) The old main test was the raw Q5-Q1 return spread, which cannot see a low-risk signal's benefit (vol36 scored t 0.21 while improving every recipe). (2) Quintiles were equal-weighted over the whole universe, dominated by microcaps we would not buy. (3) The long-short spread leans on the short side, which a long-only fund cannot use.

**New rules** (code `step2fix.py`; the walk-forward selection uses the same rules): test sample = stocks at or above the NYSE 20th size percentile (`rules.test_min_nyse_pct = 0.20`); main test = CAPM alpha of the top quintile minus the equal-weighted universe of the same stocks, Newey-West t. R1 alpha > 0; R2 alpha t >= 2; R3 coverage >= 80%; R4 alpha > 0 in both halves; R5 top quintile's Sharpe > universe's. Long-short spread and Fama-MacBeth still shown as information (`long-short t`). The settings changed, so every test's settings version went up by one (disclosed on the leaderboard).

**Effect.**
* Fixed recipes v10-v17: results identical (the score is fixed); their Step 2 tables now show the evidence fairly. vol36: alpha t 1.44 (was long-short t 0.21), top-quintile Sharpe 0.60 vs universe 0.37; vol36_n passes (t 2.49); gp_n (2.16) and op_n (2.54) pass; bm_cur_n (1.08), cfp_n (1.44) and momentum mom12_2 (0.63) still fail on 1990-2002 without microcaps.
* v1: frozen score now 100% Value (netpay); walk-forward Sharpe 0.34 -> 0.39, test 0.26 -> 0.48, never-used 0.30 -> 0.68.
* v2: frozen score 50% Profitability (op_n, gp_n, roe_n, roa_vol5_n) + 50% Value (netpay_n); walk-forward 0.52 -> 0.46, test 0.47 -> 0.53.
* Ranking unchanged: v17 0.80, v15 0.67, v13 0.65, v16 0.63, v14 0.63, v12 0.58, v11 0.56, v2 0.46, v10 0.42, v1 0.39. Checks notebook rerun, unchanged.

## 2026-11-29: tests renumbered (v10-v17 -> v3-v10)

The earlier rule-based tests v3-v9 had been deleted, so the fixed recipes were renumbered to close the gap. **Everything above this section uses the old numbers.**

| old | new | notebook / output folder |
|---|---|---|
| v10 | **v3** | `v3_fixed_value_prof` |
| v11 | **v4** | `v4_fixed_value_prof_mom` |
| v12 | **v5** | `v5_fixed_value_prof_lowvol` |
| v13 | **v6** | `v6_fixed_value_prof_mom_lowvol` |
| v14 | **v7** | `v7_fixed_lowvol_only` (diagnostic) |
| v15 | **v8** | `v8_fixed_prof_mom_lowvol` (diagnostic) |
| v16 | **v9** | `v9_fixed_value_mom_lowvol` (diagnostic) |
| v17 | **v10** | `v10_fixed_v6_size_neutral` |

The deleted rule-based tests are now called **old v3-old v9** (in the checks notebook's deflated-Sharpe trial list: "old v3", "old v4", "old v5"). Notebooks, output folders and leaderboard rows were renamed (moved, nothing deleted); generators updated; all notebooks and the checks notebook rerun with no errors and identical results. The settings fingerprint now ignores the labels `run_name` and `description`, so a rename is not counted as a settings change; every test kept its settings-version count.

## 2026-11-29: v11, the 2027 concentration thesis

**Thesis (user).** The market is concentrated going into 2027; hold 50 large US companies that score well on value, growth, profitability (quality) and momentum, each ranked within its industry, at most 5 per industry, 5% cap, rules fixed, held 12 months. Data check: in the Oct 31 2026 snapshot, Fama-French "BusEq" is **44%** of the 500 largest companies' market value (not 46%); the ten largest are 39%.

**Implementation (fixed before running).** New option `portfolio.universe_top_n` (code `universe_topn.py`; off by default, so no other test changes): the 500 largest companies by firm market value each January, applied before industry-relative signals are computed, in the backtest and in Step 6. Score: 25% each of Value (`bm_cur_n`, `sp_cur_n`), Growth (`sgrowth_n`), Profitability (`gp_n`, `roa_n`), Momentum (`mom12_2_n`). `sector_cap = 0.10` (5 of 50 names per FF12 industry). Inverse-vol weights (as v3-v10; the thesis does not specify), 5% cap, 90/10, same costs. Notebook `v11_fixed_thesis_top500_value_growth_prof_mom.ipynb`, generator `gen_v11.py`. All other notebooks regenerated and rerun: identical results.

**Result (net).** Walk-forward/test 2003-2025: Sharpe **0.67**, return 10.9%, volatility 14.6%, max drawdown -49.5%; equal-weighted 500 largest 11.4%/yr; S&P 500 0.71. Never-used 1976-1989: 0.46. All years: 0.59. Build: 0.61. Criteria 1 of 4 (C3 only). Six-factor: beta 1.01, size 0.24, alpha -0.6% (t -0.38). Tracking error vs S&P 6.2%, information ratio -0.06.

**Step 2 evidence (500 largest, 1990-2002):** no recipe signal passes t >= 2 (bm 1.06, sp 1.57, gp 1.62, roa 1.31, momentum 1.55), and **sales growth is significantly negative (t -3.51)**: among large companies, fast revenue growers did worse, consistent with the literature (growth is usually priced in). Live preview: BusEq only 4.6% of the portfolio (the industry cap and value tilt keep it low), median firm value $47bn.

## 2026-11-29: v12 = v11 without growth

Requested after v11 showed sales growth hurting among the 500 largest (t -3.51). Identical to v11 except the Growth family is dropped: one third each of Value (`bm_cur_n`, `sp_cur_n`), Profitability (`gp_n`, `roa_n`), Momentum (`mom12_2_n`); 500 largest; max 5 per industry; 5% cap; inverse-vol; 90/10. Notebook `v12_fixed_top500_value_prof_mom.ipynb`, generator `gen_v12.py`.

**Result (net, 2003-2025):** Sharpe **0.76** (v11 0.67, v4 0.56, S&P 0.71), return **12.0%** (S&P 11.3%, equal-weighted 500 largest 11.4%), volatility 14.2%, max drawdown -44.1%, beta 0.87, tracking error 6.2%, information ratio **+0.09** (the highest of all tests), six-factor alpha +0.7% (t 0.51), size loading 0.21. Never-used 1976-1989: 0.64. All years: 0.72. Build: 0.74. **Criteria 3 of 4** (C1 and C2 met: beats the S&P 500 and the 500 largest on return; C4 missed: 11 of 23 years, needs 12), 4 of 4 without costs. Live preview: median firm value $47bn, BusEq 6.7% of the portfolio. Not in the checks notebook (formation month, Sharpe tests) yet. It is the 15th distinct recipe tried and was suggested after seeing v11's results: report it with that caveat.

## 2026-11-29: v11 and v12 added to the robustness checks

The checks notebook now runs v11 and v12 with their own universe (500 largest), signals and industry cap (5 names) via `recipe_options`; their January results reproduce the strategy notebooks. Check 4 (recipe-choosing walk-forward) keeps its pre-set list v3-v10, so its result is unchanged (0.71). Trials counted for the deflated Sharpe: 15.

| | Jan / Apr / Jul / Oct, 2003-2024 | mean | 1976-2024 mean | Sharpe 2003-25 (95% CI) | vs S&P 500 (p) | vs universe (p) | deflated Sharpe (15 tests) |
|---|---|---|---|---|---|---|---|
| v11 | 0.66 / 0.76 / 0.58 / 0.65 | 0.66 | 0.58 | 0.67 (0.20-1.23) | -0.04 (0.68) | +0.12 (0.18) | |
| v12 | 0.77 / 0.79 / 0.67 / 0.73 | 0.74 | 0.69 | 0.76 (0.30-1.31) | +0.05 (0.58) | **+0.21 (0.03)** | 99.0% |
| v10 | 0.82 / 0.78 / 0.83 / 0.79 | 0.80 | 0.77 | 0.80 | +0.09 (0.28) | +0.25 (0.02) | 99.6% |
| S&P 500 | 0.69 / 0.68 / 0.67 / 0.68 | 0.68 | 0.54 | 0.71 | | | |

v12 beats the S&P 500 in all four formation months (2003-2024); v6 vs v12: -0.11 (p 0.22).

## 2026-11-29: audit, and v13 = v10 with a GICS sector cap

**Audit (no errors found).** All notebooks run clean; independent checks: momentum = months t-12..t-2 exactly (9,508 cases), accounting data at least 7 months old, size lagged one month, no signal correlated with same-month returns, volatility from past returns only, delisting returns included, engine universe matches the separately built `univ_ew` (correlation 0.998), cost drag = turnover x 0.2% + 0.1%, holdings previews consistent (50 names, 90% weight, 5% cap, whole shares, price >= $5, ADV >= $1M). Minor, disclosed: money from a stock delisted mid-year earns 0% until January; whole-share rounding leaves $1-7K extra cash; preview from the Oct 31, 2026 snapshot. **Risk found:** our 25% sector cap used Fama-French industries; on GICS sectors v10's preview breaks it (Health Care 27.5% of stock weight, 13 IT names), as do v4 (13 Health Care) and v7 (14 Financials); v6 and v12 pass.

**v13 (user request).** v10 with the cap on GICS sectors, by names (at most 12) and by weight (at most 25% of the stock weight; excess moved to other stocks, none above 5%). New options `portfolio.sector_class = "gics"` and `sector_cap_by_weight = True` (code `gics_cap.py`, off by default; all other notebooks rerun, identical). GICS = each company's current sector (point-in-time GICS not in our data; 98% coverage), which only decides cap membership. **Result:** walk-forward 0.79 (v10 0.80), return 11.0%, volatility 12.1%, max drawdown -35.7%, never-used 0.80, all years 0.78, criteria 3 of 4 (v10: 2), information ratio -0.11. Preview: 12 IT and 12 Health Care names, Health Care exactly 25.0% of stock weight. Not yet in the checks notebook.

## 2026-11-29: v13 added to the robustness checks

The checks notebook runs v13 with size-neutral picking and the GICS cap (names and weight) via `recipe_options`; its January result reproduces the v13 notebook. Check 4 unchanged (v3-v10 list). Trials counted: 16.
* Formation month 2003-2024: 0.81 / 0.75 / 0.84 / 0.78 (mean 0.79), above the S&P 500 in all four; 1976-2024 mean 0.76 (v10 0.77).
* 2003-2025: Sharpe 0.79 (95% CI 0.35-1.28); vs S&P 500 +0.08 (p 0.33, higher in 77% of draws); vs universe +0.24 (p 0.02); v6 vs v13 -0.14 (p 0.09); deflated Sharpe 99.3% (16 tests), 98.5% (50).

## 2026-11-29: v1 and v2 added to the robustness checks

Every strategy notebook now saves the score its walk-forward used each year (`results.xlsx`, sheet "Walk-forward picks"; code `wf_picks.py`; all notebooks rerun, identical results). The checks notebook runs v1 and v2 as their **walk-forward process**: each year the score their walk-forward chose that January, equal weights as in their notebooks; other formation months apply the same yearly score at that month. 2003-2025 only (their 1976-2024 cells are blank). January results reproduce the leaderboard. Check 4 and the trial count (16) unchanged.
* Formation month 2003-2024: v1 0.39 / 0.48 / 0.48 / 0.46 (mean 0.45); v2 0.48 / 0.42 / 0.51 / 0.40 (mean 0.45).
* 2003-2025: v1 0.39 (95% CI -0.02 to 0.86), **worse than the S&P 500 (-0.31, p 0.00) and the universe (-0.15, p 0.02)**; v2 0.46 (0.03 to 0.92), worse than the S&P 500 (-0.25, p 0.04), vs universe -0.09 (p 0.26). v6 beats v1 by 0.26 (p 0.01) and v2 by 0.19 (p 0.06).

## 2026-11-29: two universes made explicit

v1-v10 and v13 choose from the broad universe; v11/v12 from the 500 largest. S&P 500 comparisons are common to all; "vs universe" figures, C2/C4 and Step 2 tests are against each test's own universe. Added (reporting only, results unchanged): a **`universe` column** on the leaderboard (+ Column guide entry), and in the checks notebook an **equal-weighted 500 largest** reference row, with v11/v12 also tested against it.

Equal-weighted 500 largest, 2003-2025: Sharpe 0.67, 11.4%/yr, volatility 15.4% (broad universe 0.55; S&P 500 0.71). Against their own universe: **v12 +0.08 (p 0.22, higher in 87% of draws)**, v11 -0.00 (p 0.97). So v12's significant edge over "the universe" (+0.21, p 0.03) holds only against the broad universe; against the 500 largest it is positive but not significant.

## 2026-11-29: v14 = v13 with minimum-variance (optimiser) weights

**Why.** All tests weighted stocks by 1 / volatility, ignoring correlations. Factor and signal weights stay equal (optimising them on 13-23 years mostly fits noise); only the stock weights are optimised.

**Method (fixed before running).** New option `portfolio.weighting = "min_variance"` (code `minvar.py`; off by default, all other notebooks rerun with identical results). Names picked by score as v13; weights minimise portfolio variance from each stock's last 36 monthly returns (known at formation) with Ledoit-Wolf shrinkage; long-only, sum 90%, each stock 0.5%-5% (`min_weight = 0.005`), each GICS sector at most 25% of the stock weight and 12 names; re-optimised every January (scipy SLSQP); Step 6 uses CRSP + Compustat returns to Oct 2026. Notebook `v14_fixed_v13_min_variance.ipynb`, generator `gen_v14.py`.

**Result (net, 2003-2025):** Sharpe **0.79** (v13 0.79), volatility **11.2%** (v13 12.1%), return 10.4% (v13 11.0%), max drawdown **-33.0%** (v13 -35.7%), beta 0.65, tracking error 7.5%, information ratio -0.17, six-factor alpha +0.9% (t 0.72), turnover 132%/yr (v13 115%). Never-used 1976-1989: 0.76 (v13 0.80). All years: 0.75 (v13 0.78). Build: 0.67. Criteria 3 of 4 (3 without costs). Preview: weights 0.5%-5% (17 names at the 0.5% floor, 2 at 5%), Health Care 24.9%, IT 23.2% of stock weight.
**Checks:** formation months 0.82 / 0.74 / 0.85 / 0.86 (mean 0.82, the highest), 1976-2024 mean 0.77 (v13 0.76); vs S&P +0.09 (p 0.45); vs universe +0.24 (p 0.07); v6 vs v14 -0.14 (p 0.22); deflated Sharpe 99.1% (17 tests).
**Reading.** The optimiser lowers risk (volatility, drawdown, beta) but also return, so the Sharpe is unchanged; it adds turnover and tracking error. Consistent with the literature: correlation-aware weights reduce risk but rarely raise risk-adjusted return over simple inverse-volatility weights.

## 2026-11-29: v14 added to check 4 (extended run, information only)

The pre-set rule (choose among v3-v10) is kept as the main result. An **extended run** chooses among v3-v10 **plus v14**, each year with the chosen recipe's own rules (new per-year override `YEAR_OVERRIDES` in the engine, code `yearov.py`, used only by the checks notebook; all notebooks rerun, identical). v14 was added after the rule was fixed and after its results were seen, so this is information, not a clean test.

**Result:** the rule **never chooses v14**: every January, v6 (2003-2014, 2016-2018) or v10 (2015, 2019-2025) has the higher Sharpe since 1990. The extended run is identical to the original: Sharpe 0.71, 10.7%/yr, volatility 13.5%, drawdown -44.3%, vs S&P -0.00 (p 0.99).

## 2026-11-29: second audit (files and documents)

Checked `code/`, `Data/`, `output/`, this file and `instructor_questions.md`. No calculation errors found. Fixed: (1) stale notebook text: the loader still referred to a "Part E" / `extra_signals.parquet` that no longer exist (now a plain message), and Step 6's "Limit" paragraph listed only the ten original signals (now describes the full snapshot); (2) the checks notebook's engine still carried the old ETF main-table code (unused; replaced as in the strategy notebooks); (3) `Data/README.md`: live-snapshot contents, removed leftover files, note that `vol36` is computed on load; (4) `instructor_questions.md`: sector-cap question (GICS or Fama-French, names or weight) with the current facts per test, universe question (500 largest), a question on reporting several versions; (5) this file: "Current state" summary at the top and notes on superseded sections. All notebooks regenerated and rerun.


## 2026-11-29: CHOSEN STRATEGY: v13 (frozen)

**Decision (team, 2026-11-29).** The portfolio for January 2027 follows **v13** (`code/v13_fixed_v10_gics_cap.ipynb`, output `output/v13_fixed_v10_gics_cap/`).

**The strategy.** Each January, score every company passing the fund rules (price >= $5, >= 5M shares, >= $250M firm value, one share class per company, no BDCs) on four equally weighted families: Value (book-to-market `bm_cur_n`, cash-flow-to-price `cfp_n`, both relative to the company's industry), Profitability (gross `gp_n` and operating `op_n` profitability, relative to industry), Momentum (`mom12_2`, months t-12 to t-2) and Low volatility (`vol36`, 36 months, low is good). Pick the 50 best, spread across size groups in proportion to market value (size-neutral), with at most 12 names and 25% of the stock weight per GICS sector, at least $1M average daily volume, weights proportional to 1 / 36-month volatility, at most 5% per stock; 90% stocks + 10% cash; hold 12 months.

**Why v13** (evidence in "Current state" and `checks_robustness.ipynb`): walk-forward Sharpe 0.79 (S&P 500 0.71), volatility 12.1% (14.4%), max drawdown -36% (-51%), return 11.0% (11.3%); never-used years 1976-1989 Sharpe 0.80; all years 0.78; 3 of 4 criteria; significantly better than its universe (p 0.02); above the S&P 500's Sharpe in all four formation months; deflated Sharpe 99%; complies with a 25% sector cap on GICS sectors by names and by weight (and, on the Oct 31 preview, on Fama-French industries too: 12 names, 25.0%; **corrected 2026-12-03:** with the live industries now taken from CRSP's SIC as in the backtest, the preview holds 14 Fama-French BusEq names (20.4% of the stock weight), so it complies with a Fama-French cap by weight but not by names; see "2026-12-03: live-list fixes"). Alternatives considered: v12 (higher return, thesis fit, weaker never-used record, edges not significant) and v6 (fully pre-planned, lower Sharpe). **Wording corrected 2026-12-03 (review B1-B4, B6):** "walk-forward Sharpe 0.79" is the frozen recipe on the test years, chosen after seeing them, not a no-hindsight number; the 1976-1989 years are pre-sample (seen when comparing versions; partly different recipe); "better than its universe" holds against the equal-weighted universe only (not the value-weighted one: p 0.33); and the recipe comes from published research: on the build years Step 2 keeps only 2 of its 6 signals (`gp_n`, `op_n`).

**What we claim, and what we do not.** v13 is not significantly better than the S&P 500 (+0.08 Sharpe, p 0.33). The claim is: a disciplined, tested process with S&P-like or better risk-adjusted return and clearly lower volatility and drawdown. Disclosed caveats: v13 (like v10) was designed after earlier results were seen; the test years were examined many times; the honest no-hindsight estimate for this recipe family is check 4's 0.71.

**Frozen settings.** Fingerprint `c50c328220` (leaderboard "settings id"; settings version 1; last run 2026-11-29). From now on the following **may not change**: signals, family weights, size-neutral picking, universe rules, sector rules, 50 names, 5% cap, inverse-volatility weights, 90/10, costs, build/test years.

**Changes allowed only as follows (decided now, before any of them is known)**, each recorded here with the date:
1. **Data refresh** (late December 2026): WRDS download by the user, rerun `01_data.ipynb`, point `live.snapshot_file` to the new snapshot, rerun v13. This changes only the stock list.
2. **Manual check**: names failing the check (corporate action, data error, untradeable) go into `live.exclude`; the next-ranked eligible name replaces each.
3. **Instructor answers** (`instructor_questions.md`): if the liquidity floor does not apply to our size, lower `min_adv_musd` as told; if the sector cap must be measured on another classification, apply it with the same 25% limit. These are rule compliance, not strategy changes, and are recorded with the instructor's answer.

The `live` settings and the liquidity floor are part of the fingerprint, so these steps will raise the leaderboard's settings-version count for v13; that is expected and each is explained here. Any other change would be a new test (v15), not v13.

**Preview (Oct 31, 2026 snapshot, not final):** 50 stocks, $219,259 invested in whole shares, the rest cash. *(Superseded 2026-12-03: $224,755 invested after the live-list fixes; see the last section.)*

## 2026-11-29: walk-forward chart fixed

In every fixed recipe (v3-v14) the walk-forward and frozen series are identical, so the orange "frozen" line hid the blue walk-forward line and the two end labels overlapped. The chart now draws ONE line for fixed recipes ("vN: walk-forward = frozen (fixed recipe, same signals every year)"); for v1/v2 (rule-based) both lines, the frozen one dashed. End-value labels on all growth charts are spread apart so they do not overlap. Reporting only; all 14 notebooks rerun, results identical (v13 settings fingerprint unchanged).

## 2026-11-30: backup plan if the instructor does not accept v13

Decided now, before any feedback, so a switch is a pre-planned choice among versions already tested and disclosed, not a new test built after seeing feedback. Quick-pick table: `backup_versions.md`.

**Default backup: v6** (same four factors as v13, fixed before any test results were seen; never-used 1976-1989 Sharpe 0.78; 3 of 4 criteria; walk-forward Sharpe 0.65 vs S&P 500 0.71; volatility 14.7%; worst drawdown -44%; passes a 25% GICS sector cap on the Oct 31 preview; weakness: trails the S&P 500 Sharpe, not significantly, and tilts to smaller companies, size loading 0.56).

| Instructor's concern | Backup | Why |
|---|---|---|
| Designed after seeing the results / too many tweaks | v6 | fixed in advance; same factors as v13 |
| Too far from the 2027 concentration thesis / too many small companies | v12 | 500 largest, value + profitability + momentum; highest return (12.0%), best information ratio (+0.09); weaker never-used years (0.64) |
| Too risky / wants the lowest risk | v14 (or v7) | v14: volatility 11.2%, beta 0.65, drawdown -33%, Sharpe 0.79; v7 (low vol only): volatility 9%, about 4% a year less return |
| Must be value + profitability only | v3, with caution | the only pure V+P fixed recipe, but weak (Sharpe 0.42, significantly worse than the S&P 500); better to argue for v6 by showing why momentum and low volatility were added |

**If we switch:** record the switch and the instructor's reason here; freeze the new version the same way (settings fingerprint from the leaderboard; same allowed changes: data refresh, `live.exclude`, instructor-required rule compliance); update the report and presentation numbers, the "chosen strategy" sections and the holdings. **Do not** build a new version in response to feedback.

## 2026-12-03: live-list fixes (independent review findings A1-A3)

**Why.** The independent review (`v13_review_verdict.md`) found that the live stock list was not built exactly like the backtest. These are bug fixes that make the live list follow the rules already tested. **No setting changed**: the v13 fingerprint stays `c50c328220` (settings version 1), and every backtest number and leaderboard value is unchanged (checked after rerunning all notebooks).

1. **A1, universe (`01_data.ipynb` B7).** The live snapshot defined "US common stock" with Compustat fields, which let in companies the backtest's CRSP rule excludes (the review counted 45). The CRSP rule is: `sharetype` NS, US-incorporated, issuer CORP/ACOR. Now every company CRSP covers must also pass that rule on its latest CRSP row (`crsp_type_ok`). CRSP is used only when its latest ticker matches the live ticker. A first version without this check also removed 9 companies that are 2026 SPAC mergers or renames (for example Supernus on Indivior's old record, Infleqtion on SPAC CCCX), where CRSP still describes the old security. Those 9 now stay in the universe with `crsp_type_ok` blank. **Removed: 38 companies.** They are MLPs and partnerships (EPD, MPLX, PAA, CQP, WES, AB, CG), REITs (WY, GEO, CXW) and foreign-incorporated companies (WFRD). **Not confirmed by CRSP: 167 fund-universe companies** (2026 listings or changed tickers). If one is picked, Step 6 flags it for a manual check. Step 6 universe (after the BDC exclusion): 2,290 -> 2,252 companies.
2. **A2, industry (`01_data.ipynb` B7).** The industry-relative signals used Compustat's header SIC live but CRSP's SIC in the backtest. The industry changed for about 17% of fund-universe companies (the review estimated 18%). `ff12` now comes from the latest CRSP SIC (`sic_crsp`), with Compustat's SIC only when CRSP has none or describes an older security. New Part D check "Snapshot: same stock-type rule and industries as the panel": 0 failing companies, industry agrees with the panel's December 2025 industry for 99.4%. ALL CHECKS PASS.
3. **A3, whole shares (Step 6 of every strategy notebook).** Share counts were rounded down (v13: $219,259 invested, 87.7% stocks; MU 47% under target). The new rule rounds to the nearest share. It buys at least one share when one fits under the 5% cap, never goes above the cap, and trims until the total is within the $225,000 stock budget, which an assert checks. New manual-check flags: "no whole share bought" and "stock type not confirmed by CRSP (new listing or new ticker)".

**Effect on the v13 preview (Oct 31, 2026 snapshot).** 7 names changed (out: KHC, LRCX, MSCI, OTIS, RVMD, W, ZBH; in: BBY, CMCSA, ILMN, LNG, MTD, NTNX, PR), because the industry labels and the universe changed. $224,755 invested (89.9% of the portfolio), no name above $7,656, at most 12 names per GICS sector, Health Care exactly 25.0% of the stock weight. No held name is unconfirmed by CRSP. **New fact for the sector-cap question:** with CRSP-based industries the v13 preview holds **14 Fama-French BusEq names** (12 IT plus BBY and ILMN), 20.4% of the stock weight. v14 also holds 14, at 25.3% of the weight. v13 caps GICS sectors, not Fama-French industries, so this complies with the tested rule. It would break a Fama-French cap counted by names.

**Other tests (all 14 rerun, backtests identical).** Previews invest $223,908-$224,989. GICS 25% cap on the new previews: v6 (9 names, 17.9%), v12 (10, 20.0%) and v14 (12, 25.0%) comply; v10 (14 Health Care names, 31.8%), v4 (15 Health Care), v7 (14 Financials, 29.8%) and v8 (13 IT, 25.6%) do not.

Backup of every file before the change: the session's scratchpad (`backup_2026-12-03`). The copy in `MGMT-596 ASAM/Strategy` was not changed and is now out of date (renamed `MGMT-596 ASAM/Strategy_October_Snapshot` on 2026-12-04).

## 2026-12-03: review findings A4, B1-B6, C1-C5 (labels, wording, one drawdown nit)

**Why.** The rest of the independent review (`v13_review_verdict.md`): mostly how results are *described*, plus small code nits. Decided rule for these fixes, before making them: change labels, notes and reference rows only; change no setting, no signal and no backtest rule, so that every number already reported stays valid. All edits are in the cells shared by every strategy notebook (copied to all 14 notebooks and to the engine copy in `checks_robustness.ipynb`); all were rerun. **Result: no backtest number and no settings fingerprint changed** (v13 still `c50c328220`, settings version 1; leaderboard values identical apart from renamed columns and "last run").

| Finding | What changed |
|---|---|
| B1 walk-forward of a fixed recipe | For `score.mode = "manual"` (v3-v14) the walk-forward row, chart title, `summary.md` and costs table now say "walk-forward = fixed recipe (in-sample / not hindsight-free)" and point to check 4 in `checks_robustness.ipynb`. New leaderboard column `walk-forward type`; the column guide explains it. |
| B2 verdict context | Step 5 prints (and `summary.md` lists) the excess return over the S&P 500 with its t (v13: -0.6% a year, t -0.44), the cost of the 10% cash (fully invested 12.0% vs 11.0%) and the C4 margin (v13: exactly at the threshold, 12 of 23). |
| B3 size-matched yardstick | Value-weighted universe (`univ_vw`) added to every main table, the costs-references table, the Step 5 context lines and the Sharpe tests in `checks_robustness.ipynb`. v13 vs value-weighted universe 2003-2025: 11.0% vs 11.6% a year, edge -0.9% (t -0.67), ahead in 8 of 23 years; Sharpe 0.79 vs 0.71, p 0.33 (not significant). |
| B4 manual signals vs Step 2 | Step 3 prints which named signals Step 2 keeps (v13: only `gp_n`, `op_n`; not kept: `bm_cur_n` t 1.08, `cfp_n` 1.44, `mom12_2` 0.63, `vol36` 1.44). The "best single signal" is now the named signal with the highest Step 2 t (v13: `op_n`, was mislabelled `bm_cur_n`); this changes only the Step 3 information table. |
| B5 GICS look-ahead | v13 header and `01_data.ipynb` B5 now say that today's GICS sector, applied to past years, carries a mild look-ahead into which stocks are held (v10, the same recipe capped on Fama-French industries, has almost the same Sharpe: 0.80 vs 0.79). |
| B6 1976-1989 | Renamed "never-used" to **pre-sample** everywhere (era table, costs table, leaderboard columns, guide), with the caveats: seen when comparing versions; no cash-flow signal before 1989; no momentum or volatility in 1976. The era table still starts in 1976: moving it would change the settings fingerprint. |
| A4 stale labels | The Step 6 comparison now checks the *other* classification (v13: "with a Fama-French cap instead, 4 names would change"); industry-count headers, Step 4 text and `summary.md` name the classification actually capped (and the weight cap); new line with the largest sector weight (v13: 25.0%). |
| C1 `maxdd` | Drawdown now starts from 1, so a first-month loss counts. No reported number changed. |
| C2 volatility window | Documented, not changed: the 36-row window spans more than 36 calendar months for 252 of 78,551 January stock-years (0.3%); changing it would move every backtest number for a negligible effect. |
| C3 "stock sleeve" | Renamed "portfolio" (it always included the 10% cash); criteria table says all four criteria use the 90/10 portfolio. Criterion C2 is now labelled "C2 portfolio beats the equal-weighted universe". |
| C4 redundancy correlation | Step 2 now measures it on the same no-microcap sample as the tests. v1 and v2 (the only rule-based tests) keep the same signals and results (leaderboard rows identical after the rerun). |
| C5 delisting losses | Already disclosed; no change. |

**Slides (`Research Report [DRAFT].pptx`), same day.** Wording made consistent with the above: headline and sources say "backtest" (not "walk-forward"); 1976-1989 called pre-sample; slide 8 states that the recipe comes from published research (2 of its 6 signals pass our Step 2), that v13 met 3 of 4 pre-set criteria, that the Sharpe gap over the S&P 500 is not significant and what the deflated Sharpe tests; slide 10 adds the value-weighted universe (p 0.33); holdings (slide 6) updated to the 2026-12-03 list; yearly returns on slide 11 replaced with the exact values (they had been rounded by eye); disclaimer no longer mentions ETFs; cost drag 0.36% (gross 11.36% vs net 11.00%); data slide notes today's GICS; slide 15 title repaired; risk-slide notes updated (order sizes $1,681-$7,656). Not checked or changed: the market-context facts on slide 13, the 2026 paper record on slide 19, the peer table on slide 18, team and fund-terms slides (the fund-terms source still reads "[offering documents, date]").

Backups of every changed file were kept in `backups/2026-12-03_review_fixes/` (`before_A1-A3/`, `before_A4-C5/`) and deleted on 2026-12-04 once the fixes were checked. The state before these fixes is still in the copy at `MGMT-596 ASAM/Strategy_October_Snapshot` (Nov 30).

**Second check of the same fixes (2026-12-03, later).** Re-reading every review item against the files found four more wording errors, now fixed:
* The period labels "Build (signals chosen here)" and "Test (run once)" were wrong for the fixed recipes. They now read "Build (recipe fixed in advance)" (v3-v14; v1 and v2 keep "signals chosen here") and "Test (held out from the signal tests)", since the test years were compared across versions. All 14 strategy notebooks were rerun, and the leaderboard values are identical.
* The slide 8 bullet "14 versions tested" now reads "17 versions tested on the 2003-2025 test years" (the count the deflated Sharpe uses: v1, v2, the deleted old v3-v5, and v3-v14).
* The deflated Sharpe with 17 versions counted is **99.1%**, not 99.3% (99.3% is the 12-test figure). This is corrected on slide 8 and in the slide 20 notes.
* The robustness line above wrongly listed v12 as above 99% (it is 98.4%).
* `backup_versions.md`: the heading now says "test years ... in-sample", not "walk-forward".
* Slide 17 checked: alpha vs the S&P 500 is +0.76 points a year (t 0.71), and the market loading is 0.80 vs 0.99, as shown.

**Slides 13, 18 and 19 checked (2026-12-03, later).** Each figure was recomputed from our data; the market-context facts were checked against outside sources.
* **Slide 18 (peers, 2014-2025):** every return, Sharpe ratio and beta matches the data. Changed only our cost from ~0.33% to **~0.36%**, the measured drag (gross 11.69% vs net 11.33%), the same as slide 3.
* **Slide 13:** our numbers are right (+49% vs +86% in 2023-2025, a 16% lead at end-2022, 2025 -12.8 pts, tracking error 5.9%). Corrected:
  * the cross-reference now points to slide 17, not slide 15;
  * "under 20%" is now "about a fifth" (CRSP top 500: 20.4% in Jan 2023);
  * health care did not "sag" in 2025: it was +3% to September and +12% in Q4, about +16% for the year;
  * staples are now "the weakest sector", with no figure;
  * the claim that the April 2025 tariff sell-off and rebound "hurt low-volatility stocks most" is not supported (MSCI: low-volatility indexes held up). It now states what our data shows: v13 slightly beat the S&P 500 in March-April and lagged the May-June rebound by about 6 points.
* **Slide 9:** the S&P 500's six-factor alpha is **-0.4%** a year (t -2.5), not 0.0%, so the difference is **+0.8 pts**, matching slide 17.
* **Slide 19 (2026 paper record):** the old +20.5% reproduces only with the list from before the A1-A3 live-list fixes (same winners and losers, volatility 13.6%).
  * Rebuilt with the current rules (01_data B7 and v13 Step 6 on a Dec 31, 2025 snapshot, run on copies; the project's data and outputs were not touched). Held Jan-Oct 2026 with Compustat monthly returns, 0.20% to buy and 0.10% a year; Civitas follows SM Energy after their all-stock merger.
  * Result: **+19.9%** vs S&P 500 +11.7%, volatility 11.8% vs 14.6%. The chart, headline, label and notes are updated. The S&P line was already correct.

## 2026-12-03: live snapshot moved to Nov 30, 2026 (prices-only refresh)

**Why.** The live list used the Oct 31, 2026 snapshot because the Nov 23 WRDS download had prices only to October. Decided before running: refresh **only** the Compustat monthly prices, so that the CRSP history, the accounting data, the links and the sectors stay exactly as they are and no backtest number can change.

**How.** New switch `WRDS_PRICES_ONLY` in `code/01_data.ipynb` (default True): with `DOWNLOAD_FROM_WRDS = True` it downloads only `comp.secm` and replaces only `Data/raw/compustat_secm_recent.csv`, and it refuses to save a download that ends earlier than the file we have. Tested with downloads off (identical outputs) and with a simulated connection. The team ran the download (latest month with real prices: 2026-11-30, 20,750 priced issues); the switch is back off. `SNAPSHOT_DATE` = 2026-11-30 (accounting: fiscal years ending on or before May 31, 2026). Compustat revised a few earlier rows (59 monthly returns, 311 share counts out of 221,748; no prices); no ETF return changed.

**Result.** `01_data` ALL CHECKS PASS; the panel is identical; the benchmark table gains November 2026 (SPY -3.0%). All 14 strategy notebooks and `checks_robustness.ipynb` rerun: **leaderboard identical** apart from "last run". Snapshot: 3,865 issues, 2,200 in the fund universe after BDCs.

**v13 preview (Nov 30, 2026).** 8 names changed (out: CMCSA, ILMN, LITE, NTNX, PCG, TPR, TXG, WDC; in: ABBV, CF, GILD, HAS, LYV, NVDA, OVV, VG). Largest weights MA 3.08%, ITW 2.92%, CL 2.66%, RGA 2.63%, GWW 2.62%, AAPL 2.61%. $223,661 invested in whole shares; orders $1,381 (MU) to $7,965 (MA), at most 0.04% of a stock's daily volume; one company under $1B; median firm value $42B. GICS: at most 12 names (Health Care), largest sector 25.0% of the stock weight. Fama-French: 11 BusEq names (17.1% of the stock weight), so on this preview v13 also complies with a Fama-French cap by names (on Oct 31 it held 14). No held name is unconfirmed or rejected by CRSP's stock-type rule; 12 of 50 carry a look-first flag (Step 6).

**Sector cap on the other previews (Nov 30).** v14 passes either way (12 Health Care, 25.0%; 11 BusEq, 24.6%); v12 passes (12 Health Care, 23.8%); **v6, the default backup, now breaks a GICS 25% cap (13 Energy names, 26.2%)**, although it passed on Oct 31; v10 (14 Health Care, 31.9%), v4 (13 Health Care) and v7 (14 Financials, 30.0%) break it. Updated in `backup_versions.md` and `instructor_questions.md`; the backup choice itself is unchanged (a team decision).

**2026 paper record (slide 19)** extended to November with the same Dec 2025 list: +18.8% vs +8.3% for the S&P 500 (through October unchanged: +19.9% vs +11.7%); volatility 11.6% vs 14.6%.

**Slides.** 6 (top six holdings, total, source date), 19 (title, number, label, source, chart with November, notes), 20 notes (order sizes $1,381-$7,965; largest order about 0.8% of a day's volume at the $1M floor), 23 (recent prices to Nov 2026). `Data/README.md` updated. The Oct 31 backup (`backups/2026-12-03_review_fixes/before_snapshot_nov/`) was deleted on 2026-12-04; the Oct 31 price file is still in `MGMT-596 ASAM/Strategy_October_Snapshot/Data/raw/`. The rules still form the real list from the **Dec 31, 2026** month-end: refresh again in early January with the same prices-only download.

## 2026-12-04: folders renamed

To tell the two copies apart: this project folder `E:/UCLA - Fall 2026/Strategy` becomes `Strategy_November_Snapshot` (the working copy: all review fixes, Nov 30, 2026 snapshot), and `MGMT-596 ASAM/Strategy` became `MGMT-596 ASAM/Strategy_October_Snapshot` (frozen Nov 30 copy: Oct 31 snapshot, **before** the 2026-12-03 review fixes, e.g. slide 19 still shows 20.5%). The code finds its folders relative to the notebook, so nothing needs changing; full paths printed in old notebook outputs show the old name until the next rerun.

## 2026-12-08: backup list saved as a file in every version

**What.** Step 6 already put the replacement queue (the 15 next-ranked names that pass the $1M volume floor) in the "Backups" sheet of `results.xlsx`. It is now also saved as `output/<run_name>/backups_preview.csv`, next to `holdings_preview.csv`. Columns: snapshot date, backup order, rank, ticker, name, GICS sector, Fama-French industry, price, firm value ($M), daily volume ($M). The report cell lists the file in `summary.md` and deletes it with the other Step 6 files when no score is built.

**How.** Cell 46 (write the CSV) and cell 50 (file list, clean-up) changed in all 14 strategy notebooks; the cells are identical across versions. No rule, signal or backtest number changed. The 14 CSVs for the Nov 30, 2026 preview were written from the existing Backups sheets; a test run of the edited v13 and v6 notebooks on copies reproduced the same names.

**Caution.** The queue is ranked by score only: size groups (v10, v13, v14) and the sector cap are not checked. For v13 its first names are small companies (median firm value about $1B, against $42B for the holdings). To replace a holding, add its ticker to `live.exclude` and re-run Step 6, so the rules pick the replacement.

## 2026-12-09: three stocks excluded from v13 by team decision (LYV, EIX, NVDA)

**Decision (team, 2026-12-09).** Live Nation (LYV), Edison International (EIX) and Nvidia (NVDA) are excluded from the v13 live list through `live.exclude`. Excluding PG&E (PCG) as well was considered and rejected: PG&E stays.

**Reasons.**
* **EIX:** the Eaton Fire lawsuits (first test trial set for January 2027). This is specific to Edison. PG&E shares the wider California wildfire-liability risk, which the team accepts by keeping it.
* **LYV:** *reason to be added by the team.*
* **NVDA:** *reason to be added by the team.*

**This is a judgment call, not a failed manual check.** The freeze of 2026-11-29 allows `live.exclude` for names that fail the manual check (corporate action, data error, untradeable). These three are excluded by choice, which goes beyond that wording, so it is disclosed here as a discretionary override of the live list. The backtest makes no such exclusions.

**Result (Nov 30, 2026 preview).** Out: LYV 1.95%, EIX 1.59%, NVDA 1.29%. In, chosen by the rules: MSI 2.10%, EOG 1.97%, PCG 1.70%. The other 47 names stay; their weights move by at most 0.05 points. $224,013 invested in whole shares; orders $1,381 (MU) to $7,301 (MA). Top six: MA 3.03%, ITW 2.88%, CL 2.62%, RGA 2.59%, GWW 2.58%, AAPL 2.57% (16.3%, $39,384). All rules hold: size groups 46/3/1; Health Care at 12 names and 25.0%. Energy rises to 8 names (12.3% of the stock weight); no Communication Services name is left. 11 of 50 names carry a look-first flag, none of them new.

**Backtest.** Only the settings cell of `code/v13_fixed_v10_gics_cap.ipynb` changed, and only v13 was rerun. Every performance number on the leaderboard is identical. The `live` settings are part of the fingerprint, so v13's goes from `c50c328220` to `c9e77b08f9` and its settings version from 1 to 2, as the freeze expected; the notebook's "settings changed" warning refers to this. The reasons are kept here, not in the settings cell, because editing that text would raise the count again.

**Still to do.** Add the LYV and NVDA reasons above. Update slide 6 (top-six weights, dollars, total) and the slide 20 notes (largest order $7,301, about 0.7% of a day's volume at the $1M floor). The exclusions carry over to the Dec 31 rebuild, where the rules may pick different replacements: review them then.
