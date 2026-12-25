# Long-Only Factor Strategy: S&P 500-Like Returns with Smaller Losses

Can a simple, rules-based stock portfolio keep up with the S&P 500 while losing less in bad years? This project builds and tests one: 50 U.S. stocks, chosen once a year on value, profitability, momentum and low volatility.

Group project for UCLA Anderson Student Asset Management (ASAM), Fall 2026.

**Short answer:** it had lower volatility and a smaller worst loss, at a slightly lower return. Its Sharpe ratio was higher than the S&P 500's, but not by a statistically significant amount.

## Results

Chosen strategy (v13), 2003 to 2025, after estimated trading costs:

| | Strategy | S&P 500 (SPY) |
|---|---|---|
| Return per year | 11.0% | 11.3% |
| Volatility | 12.1% | 14.4% |
| Sharpe ratio | 0.79 | 0.71 |
| Worst drawdown | -35.5% | -50.8% |

![Growth of $1, 1976 to 2025](output/v13_fixed_v10_gics_cap/charts/growth_of_1.png)

The strategy holds 10% in cash, which lowers both its return and its risk. The same stocks fully invested returned 12.0% a year. Full details are in the [v13 summary](output/v13_fixed_v10_gics_cap/summary.md).

## How far to trust it

- **The recipe was picked with hindsight.** We chose v13 after comparing versions on the same 2003 to 2025 years shown above. When a rule picked the recipe each January using past data only, the Sharpe ratio was 0.71, the same as the S&P 500.
- **The edge is not statistically significant.** The Sharpe gap of 0.08 has a p-value of 0.33.
- **There is little sign of stock-picking skill.** After accounting for six known factors, alpha is 0.4% a year (t = 0.38).
- **It missed one of our own four criteria:** beating the S&P 500's return.
- **The signals come mostly from published research.** On the 1990 to 2002 build years, only two of the six chosen signals passed our own selection rule.
- **Sector limits use today's sector labels** for past years, which is a small look-ahead. The same recipe with a different industry classification scored 0.80, so the effect looks minor.

The full set of tests is in the [robustness summary](output/checks_robustness/summary.md).

## The strategy

1. **Universe:** U.S. common stocks priced at $5 or more, with at least 5 million shares and $250 million in market value.
2. **Score:** four families at 25% each.
   - Value: book-to-market and cash flow-to-price, relative to industry
   - Profitability: gross and operating profitability, relative to industry
   - Momentum: past-year return, skipping the latest month
   - Low volatility: 36 months of returns
3. **Selection:** the 50 best scores, spread across company sizes in proportion to market value, each trading at least $1 million a day.
4. **Limits:** at most 5% per stock, and at most 12 names and 25% of the stock weight per sector.
5. **Weights:** steadier stocks get more, with 90% in stocks and 10% in cash.
6. **Trading:** rebalanced each January. Costs are 0.20% per side plus 0.10% a year.

Accounting data is used with a lag, so the backtest only sees numbers that were already available.

## Versions tested

There are 14 versions, one notebook each. Counting earlier ones that were dropped, 17 were tried, and the statistical checks allow for that. Main steps along the way, 2003 to 2025:

| Version | What changed | Return | Volatility | Sharpe |
|---|---|---|---|---|
| v3 | Value and profitability | 8.6% | 21.0% | 0.42 |
| v4 | Adds momentum | 11.0% | 19.0% | 0.56 |
| v6 | Adds low volatility | 10.6% | 14.7% | 0.65 |
| v10 | Spreads picks across company sizes | 11.2% | 12.1% | 0.80 |
| v12 | 500 largest companies, no low volatility | 12.0% | 14.2% | 0.76 |
| **v13** | v10 with stricter sector limits | 11.0% | 12.1% | 0.79 |
| v14 | v13 with optimized weights | 10.4% | 11.2% | 0.79 |

v13 was chosen over v10 because it also respects a 25% limit on GICS sectors.

## Files

| Path | What it is |
|---|---|
| `code/01_data.ipynb` | Builds the stock-by-month dataset and checks it |
| `code/v1_...` to `code/v14_...` | One notebook per version, with all settings in one cell at the top |
| `code/checks_robustness.ipynb` | Significance tests, other start months, and the no-hindsight check |
| `output/<version>/` | Summary, charts and frozen score definition for each version |
| `Data/README.md` | What every data file and column means |
| `Prestige US - Research Report - Team #1.pptx` | Final research report slides |
| `report_outline_v13.docx` | Outline of the written report |
| `decisions.md` | Log of every design decision, in date order |

**The slides use slightly different rules.** They wait 4 months after a company's fiscal year ends before using its accounts. The notebooks, and the results in this README, wait 6 months. Some figures therefore differ: for example, the January to November 2026 paper return is +20.5% in the slides and +18.8% with the 6-month wait. The notebooks here do not reproduce the 4-month figures.

## Data

The project uses CRSP and Compustat through WRDS, plus Ken French's public factor data. The dataset has 3.07 million stock-month rows from 1975 to 2025, including delisted companies.

**The WRDS data is licensed and is not included.** Tables that print stock-level data have been cleared from the notebooks. The slides and outline show a preview of the portfolio as of November 30, 2026, not a final list.

## Running it

You need your own WRDS access.

1. Install Python 3.13 and `pip install numpy pandas scipy scikit-learn statsmodels matplotlib pyarrow jupyter wrds`
2. In `code/01_data.ipynb`, set `DOWNLOAD_FROM_WRDS = True` and `WRDS_PRICES_ONLY = False`, then run it.
3. Two of its steps also read older files that this download may not recreate: an earlier-format CRSP file (`crsp_monthly_v2.csv`, for 81 delisting codes) and a course file used only as a cross-check (`ff_signals_final_v2.csv`). Without them, those cells need to be adapted or skipped.
4. Run any version notebook, such as `code/v13_fixed_v10_gics_cap.ipynb`.
5. Run `code/checks_robustness.ipynb` for the statistical tests.

Fresh downloads can differ slightly from the ones used here, so expect small changes in the numbers.

## Disclaimer

This is a student research project and a historical simulation, not investment advice. Past results do not predict future returns.

## License

The code is released under the MIT license, see [LICENSE](LICENSE). The market data belongs to its providers.
