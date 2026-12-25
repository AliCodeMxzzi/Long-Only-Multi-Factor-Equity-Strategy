# Robustness checks for the fixed recipes (2026-12-03)

Not a strategy test: checks on all tests, v1-v13 (v1 and v2 are rule-based and run as their walk-forward process, 2003-2025 only; the fixed recipes v3-v13 (v10-v13 added 2026-11-29; v11 and v12 use the 500 largest companies and at most 5 names per industry; v13 caps GICS sectors), decided before they were run. Net of costs, 90% stocks + 10% cash, inverse-vol weights, base universe.

Benchmark: the S&P 500 (SPY) from February 1993; before that the US stock market (Ken French). The 2003-2025 numbers are pure S&P 500; the 1976-2024 window uses the US market up to January 1993.

## 1-2. Recipe and formation month: Sharpe, test 2003-2024

| recipe | Jan | Apr | Jul | Oct | range | mean |
|---|---|---|---|---|---|---|
| v1 rule-based V+P | 0.39 | 0.48 | 0.48 | 0.46 | 0.09 | 0.45 |
| v2 rule-based V+P industry | 0.48 | 0.42 | 0.51 | 0.40 | 0.11 | 0.45 |
| v3 value + prof | 0.46 | 0.48 | 0.42 | 0.43 | 0.06 | 0.45 |
| v4 + momentum | 0.55 | 0.42 | 0.53 | 0.43 | 0.13 | 0.48 |
| v5 + low vol | 0.62 | 0.63 | 0.62 | 0.64 | 0.03 | 0.63 |
| v6 all four | 0.65 | 0.67 | 0.59 | 0.68 | 0.10 | 0.65 |
| v7 low vol only | 0.67 | 0.74 | 0.66 | 0.61 | 0.13 | 0.67 |
| v8 v6 minus value | 0.69 | 0.65 | 0.52 | 0.60 | 0.17 | 0.62 |
| v9 v6 minus prof | 0.62 | 0.72 | 0.57 | 0.66 | 0.15 | 0.64 |
| v10 v6 size-neutral | 0.82 | 0.78 | 0.83 | 0.79 | 0.06 | 0.80 |
| v11 thesis top 500 (+growth) | 0.66 | 0.76 | 0.58 | 0.65 | 0.17 | 0.66 |
| v12 top 500 V+P+M | 0.77 | 0.79 | 0.67 | 0.73 | 0.12 | 0.74 |
| v13 v10 GICS cap | 0.81 | 0.75 | 0.84 | 0.78 | 0.08 | 0.79 |
| v14 v13 min-variance | 0.82 | 0.74 | 0.85 | 0.86 | 0.12 | 0.82 |
| equal-weighted universe | 0.55 | 0.53 | 0.51 | 0.53 | 0.03 | 0.53 |
| equal-weighted 500 largest | 0.67 | 0.67 | 0.65 | 0.65 | 0.02 | 0.66 |
| S&P 500 (SPY; US market before Feb 1993) | 0.69 | 0.68 | 0.67 | 0.68 | 0.02 | 0.68 |

## 3. Sharpe statistics, January formation 2003-2025

| | Sharpe | SE | 95% CI (bootstrap) | P(Sharpe > 0) |
|---|---|---|---|---|
| v1 rule-based V+P | 0.39 | 0.21 | -0.02 to 0.86 | 97% |
| v2 rule-based V+P industry | 0.46 | 0.21 | 0.03 to 0.92 | 98% |
| v3 value + prof | 0.42 | 0.21 | -0.04 to 0.95 | 97% |
| v4 + momentum | 0.56 | 0.22 | 0.12 to 1.06 | 99% |
| v5 + low vol | 0.58 | 0.22 | 0.13 to 1.11 | 99% |
| v6 all four | 0.65 | 0.23 | 0.22 to 1.14 | 100% |
| v7 low vol only | 0.63 | 0.23 | 0.19 to 1.13 | 100% |
| v8 v6 minus value | 0.67 | 0.22 | 0.25 to 1.13 | 100% |
| v9 v6 minus prof | 0.63 | 0.23 | 0.18 to 1.15 | 100% |
| v10 v6 size-neutral | 0.80 | 0.23 | 0.38 to 1.28 | 100% |
| v11 thesis top 500 (+growth) | 0.67 | 0.23 | 0.20 to 1.23 | 100% |
| v12 top 500 V+P+M | 0.76 | 0.23 | 0.30 to 1.31 | 100% |
| v13 v10 GICS cap | 0.79 | 0.23 | 0.35 to 1.28 | 100% |
| v14 v13 min-variance | 0.79 | 0.23 | 0.34 to 1.30 | 100% |
| equal-weighted universe | 0.55 | 0.22 | 0.12 to 1.02 | 99% |
| equal-weighted 500 largest | 0.67 | 0.22 | 0.22 to 1.19 | 100% |
| S&P 500 (SPY; US market before Feb 1993) | 0.71 | 0.22 | 0.24 to 1.23 | 100% |
| value-weighted universe | 0.71 | 0.22 | 0.25 to 1.23 | 100% |

| recipe vs reference | Sharpe difference | p-value (JK-Memmel) | 95% CI (bootstrap) | P(recipe higher) |
|---|---|---|---|---|
| v1 rule-based V+P vs S&P 500 (SPY; US market before Feb 1993) | -0.31 | 0.00 | -0.58 to -0.08 | 0% |
| v1 rule-based V+P vs equal-weighted universe | -0.15 | 0.02 | -0.31 to -0.01 | 2% |
| v1 rule-based V+P vs value-weighted universe | -0.31 | 0.00 | -0.56 to -0.10 | 0% |
| v2 rule-based V+P industry vs S&P 500 (SPY; US market before Feb 1993) | -0.25 | 0.04 | -0.57 to +0.03 | 4% |
| v2 rule-based V+P industry vs equal-weighted universe | -0.09 | 0.26 | -0.28 to +0.09 | 18% |
| v2 rule-based V+P industry vs value-weighted universe | -0.25 | 0.03 | -0.55 to +0.01 | 3% |
| v3 value + prof vs S&P 500 (SPY; US market before Feb 1993) | -0.28 | 0.02 | -0.60 to -0.00 | 2% |
| v3 value + prof vs equal-weighted universe | -0.12 | 0.13 | -0.31 to +0.07 | 10% |
| v3 value + prof vs value-weighted universe | -0.28 | 0.02 | -0.58 to -0.02 | 2% |
| v4 + momentum vs S&P 500 (SPY; US market before Feb 1993) | -0.14 | 0.22 | -0.41 to +0.07 | 10% |
| v4 + momentum vs equal-weighted universe | +0.01 | 0.85 | -0.14 to +0.18 | 56% |
| v4 + momentum vs value-weighted universe | -0.15 | 0.17 | -0.38 to +0.06 | 8% |
| v5 + low vol vs S&P 500 (SPY; US market before Feb 1993) | -0.13 | 0.25 | -0.36 to +0.08 | 12% |
| v5 + low vol vs equal-weighted universe | +0.03 | 0.70 | -0.13 to +0.21 | 66% |
| v5 + low vol vs value-weighted universe | -0.13 | 0.22 | -0.35 to +0.07 | 11% |
| v6 all four vs S&P 500 (SPY; US market before Feb 1993) | -0.06 | 0.58 | -0.28 to +0.15 | 28% |
| v6 all four vs equal-weighted universe | +0.10 | 0.24 | -0.06 to +0.27 | 88% |
| v6 all four vs value-weighted universe | -0.06 | 0.54 | -0.27 to +0.13 | 27% |
| v7 low vol only vs S&P 500 (SPY; US market before Feb 1993) | -0.08 | 0.60 | -0.46 to +0.25 | 33% |
| v7 low vol only vs equal-weighted universe | +0.08 | 0.60 | -0.23 to +0.41 | 70% |
| v7 low vol only vs value-weighted universe | -0.08 | 0.60 | -0.45 to +0.25 | 33% |
| v8 v6 minus value vs S&P 500 (SPY; US market before Feb 1993) | -0.04 | 0.72 | -0.29 to +0.18 | 34% |
| v8 v6 minus value vs equal-weighted universe | +0.12 | 0.22 | -0.09 to +0.31 | 88% |
| v8 v6 minus value vs value-weighted universe | -0.04 | 0.68 | -0.27 to +0.16 | 32% |
| v9 v6 minus prof vs S&P 500 (SPY; US market before Feb 1993) | -0.07 | 0.51 | -0.29 to +0.14 | 24% |
| v9 v6 minus prof vs equal-weighted universe | +0.09 | 0.32 | -0.08 to +0.29 | 82% |
| v9 v6 minus prof vs value-weighted universe | -0.07 | 0.48 | -0.28 to +0.13 | 23% |
| v10 v6 size-neutral vs S&P 500 (SPY; US market before Feb 1993) | +0.09 | 0.28 | -0.11 to +0.28 | 81% |
| v10 v6 size-neutral vs equal-weighted universe | +0.25 | 0.02 | +0.06 to +0.45 | 100% |
| v10 v6 size-neutral vs value-weighted universe | +0.09 | 0.27 | -0.10 to +0.27 | 82% |
| v11 thesis top 500 (+growth) vs S&P 500 (SPY; US market before Feb 1993) | -0.04 | 0.68 | -0.22 to +0.15 | 35% |
| v11 thesis top 500 (+growth) vs equal-weighted universe | +0.12 | 0.18 | -0.07 to +0.35 | 90% |
| v11 thesis top 500 (+growth) vs value-weighted universe | -0.04 | 0.64 | -0.21 to +0.15 | 34% |
| v11 thesis top 500 (+growth) vs equal-weighted 500 largest | -0.00 | 0.97 | -0.13 to +0.15 | 49% |
| v12 top 500 V+P+M vs S&P 500 (SPY; US market before Feb 1993) | +0.05 | 0.58 | -0.15 to +0.26 | 69% |
| v12 top 500 V+P+M vs equal-weighted universe | +0.21 | 0.03 | +0.02 to +0.44 | 99% |
| v12 top 500 V+P+M vs value-weighted universe | +0.05 | 0.57 | -0.14 to +0.25 | 69% |
| v12 top 500 V+P+M vs equal-weighted 500 largest | +0.08 | 0.22 | -0.06 to +0.25 | 87% |
| v13 v10 GICS cap vs S&P 500 (SPY; US market before Feb 1993) | +0.08 | 0.33 | -0.12 to +0.27 | 77% |
| v13 v10 GICS cap vs equal-weighted universe | +0.24 | 0.02 | +0.04 to +0.45 | 99% |
| v13 v10 GICS cap vs value-weighted universe | +0.08 | 0.33 | -0.12 to +0.26 | 78% |
| v14 v13 min-variance vs S&P 500 (SPY; US market before Feb 1993) | +0.09 | 0.45 | -0.14 to +0.29 | 77% |
| v14 v13 min-variance vs equal-weighted universe | +0.24 | 0.07 | +0.00 to +0.50 | 98% |
| v14 v13 min-variance vs value-weighted universe | +0.08 | 0.45 | -0.13 to +0.27 | 79% |

| v6 vs | Sharpe difference | p-value | 95% CI (bootstrap) | P(v6 higher) |
|---|---|---|---|---|
| v1 rule-based V+P | +0.26 | 0.01 | +0.07 to +0.46 | 100% |
| v2 rule-based V+P industry | +0.19 | 0.06 | -0.03 to +0.44 | 95% |
| v3 value + prof | +0.23 | 0.03 | +0.02 to +0.44 | 98% |
| v4 + momentum | +0.09 | 0.22 | -0.04 to +0.23 | 91% |
| v5 + low vol | +0.07 | 0.45 | -0.10 to +0.23 | 78% |
| v7 low vol only | +0.02 | 0.90 | -0.27 to +0.32 | 54% |
| v8 v6 minus value | -0.02 | 0.81 | -0.18 to +0.17 | 42% |
| v9 v6 minus prof | +0.01 | 0.85 | -0.13 to +0.15 | 58% |
| v10 v6 size-neutral | -0.15 | 0.07 | -0.29 to -0.01 | 2% |
| v11 thesis top 500 (+growth) | -0.02 | 0.81 | -0.23 to +0.16 | 38% |
| v12 top 500 V+P+M | -0.11 | 0.22 | -0.31 to +0.07 | 11% |
| v13 v10 GICS cap | -0.14 | 0.09 | -0.29 to +0.01 | 3% |
| v14 v13 min-variance | -0.14 | 0.22 | -0.35 to +0.06 | 9% |

Deflated Sharpe of v6, v10, v12, v13 and v14 (probability the true Sharpe is above zero after allowing for the number of tests):

| tests assumed | recipe | luck hurdle | Sharpe | deflated Sharpe |
|---|---|---|---|---|
| 12 | v6 all four | 0.23 | 0.65 | 96.7% |
| 12 | v10 v6 size-neutral | 0.23 | 0.80 | 99.4% |
| 12 | v12 top 500 V+P+M | 0.23 | 0.76 | 98.8% |
| 12 | v13 v10 GICS cap | 0.23 | 0.79 | 99.3% |
| 12 | v14 v13 min-variance | 0.23 | 0.79 | 99.3% |
| 17 | v6 all four | 0.26 | 0.65 | 95.8% |
| 17 | v10 v6 size-neutral | 0.26 | 0.80 | 99.2% |
| 17 | v12 top 500 V+P+M | 0.26 | 0.76 | 98.4% |
| 17 | v13 v10 GICS cap | 0.26 | 0.79 | 99.1% |
| 17 | v14 v13 min-variance | 0.26 | 0.79 | 99.1% |
| 25 | v6 all four | 0.28 | 0.65 | 94.8% |
| 25 | v10 v6 size-neutral | 0.28 | 0.80 | 98.9% |
| 25 | v12 top 500 V+P+M | 0.28 | 0.76 | 98.0% |
| 25 | v13 v10 GICS cap | 0.28 | 0.79 | 98.8% |
| 25 | v14 v13 min-variance | 0.28 | 0.79 | 98.8% |
| 50 | v6 all four | 0.32 | 0.65 | 92.7% |
| 50 | v10 v6 size-neutral | 0.32 | 0.80 | 98.3% |
| 50 | v12 top 500 V+P+M | 0.32 | 0.76 | 97.0% |
| 50 | v13 v10 GICS cap | 0.32 | 0.79 | 98.1% |
| 50 | v14 v13 min-variance | 0.32 | 0.79 | 98.1% |

## 4. Walk-forward that also chooses the recipe (January formation, 2003-2025)

Each January the recipe (v3-v10) with the highest net Sharpe from 1990 to the previous December is held for the year (rule fixed before running). Switches: 3 (10-year window: 4). Years held: v6 all four 15, v10 v6 size-neutral 8. Extended set (adds v14 v13 min-variance, added after the rule was fixed, so information only): switches 3; years held: v6 all four 15, v10 v6 size-neutral 8.

| | Sharpe | return/yr | volatility | max drawdown | 95% CI (bootstrap) | Sharpe vs S&P 500 (p) | Sharpe vs universe (p) |
|---|---|---|---|---|---|---|---|
| recipe walk-forward (best Sharpe since 1990) | 0.71 | 10.7% | 13.5% | -44.3% | 0.27 to 1.19 | -0.00 (0.99) | +0.16 (0.11) |
| recipe walk-forward, 10-year window (sensitivity) | 0.67 | 9.0% | 11.5% | -44.3% | 0.20 to 1.26 | -0.03 (0.78) | +0.13 (0.33) |
| recipe walk-forward, with v14 v13 min-variance (extended) | 0.71 | 10.7% | 13.5% | -44.3% | 0.27 to 1.19 | -0.00 (0.99) | +0.16 (0.11) |
| v6 all four | 0.65 | 10.6% | 14.7% | -44.3% | 0.22 to 1.14 |  |  |
| v10 v6 size-neutral | 0.80 | 11.1% | 12.1% | -35.5% | 0.38 to 1.28 |  |  |
| v12 top 500 V+P+M | 0.76 | 12.0% | 14.2% | -44.1% | 0.30 to 1.31 |  |  |
| equal-weighted universe | 0.55 | 10.3% | 18.1% | -51.6% | 0.12 to 1.02 |  |  |
| equal-weighted 500 largest | 0.67 | 11.4% | 15.4% | -50.8% | 0.22 to 1.19 |  |  |
| S&P 500 (SPY; US market before Feb 1993) | 0.71 | 11.3% | 14.4% | -50.8% | 0.24 to 1.23 |  |  |

| formed in | chosen (since 1990) | trailing Sharpe | runner-up | chosen (10-year window) | chosen (extended set) |
|---|---|---|---|---|---|
| 2003 | v6 all four | 0.87 | v4 + momentum | v6 all four | v6 all four |
| 2004 | v6 all four | 0.98 | v4 + momentum | v6 all four | v6 all four |
| 2005 | v6 all four | 1.04 | v4 + momentum | v6 all four | v6 all four |
| 2006 | v6 all four | 1.03 | v4 + momentum | v6 all four | v6 all four |
| 2007 | v6 all four | 1.02 | v10 v6 size-neutral | v6 all four | v6 all four |
| 2008 | v6 all four | 0.92 | v10 v6 size-neutral | v6 all four | v6 all four |
| 2009 | v6 all four | 0.70 | v10 v6 size-neutral | v6 all four | v6 all four |
| 2010 | v6 all four | 0.73 | v10 v6 size-neutral | v7 low vol only | v6 all four |
| 2011 | v6 all four | 0.73 | v10 v6 size-neutral | v7 low vol only | v6 all four |
| 2012 | v6 all four | 0.71 | v10 v6 size-neutral | v7 low vol only | v6 all four |
| 2013 | v6 all four | 0.71 | v10 v6 size-neutral | v7 low vol only | v6 all four |
| 2014 | v6 all four | 0.79 | v10 v6 size-neutral | v10 v6 size-neutral | v6 all four |
| 2015 | v10 v6 size-neutral | 0.81 | v6 all four | v10 v6 size-neutral | v10 v6 size-neutral |
| 2016 | v6 all four | 0.79 | v10 v6 size-neutral | v7 low vol only | v6 all four |
| 2017 | v6 all four | 0.81 | v10 v6 size-neutral | v7 low vol only | v6 all four |
| 2018 | v6 all four | 0.83 | v10 v6 size-neutral | v7 low vol only | v6 all four |
| 2019 | v10 v6 size-neutral | 0.78 | v6 all four | v7 low vol only | v10 v6 size-neutral |
| 2020 | v10 v6 size-neutral | 0.82 | v7 low vol only | v7 low vol only | v10 v6 size-neutral |
| 2021 | v10 v6 size-neutral | 0.81 | v8 v6 minus value | v7 low vol only | v10 v6 size-neutral |
| 2022 | v10 v6 size-neutral | 0.86 | v8 v6 minus value | v10 v6 size-neutral | v10 v6 size-neutral |
| 2023 | v10 v6 size-neutral | 0.77 | v6 all four | v10 v6 size-neutral | v10 v6 size-neutral |
| 2024 | v10 v6 size-neutral | 0.77 | v6 all four | v10 v6 size-neutral | v10 v6 size-neutral |
| 2025 | v10 v6 size-neutral | 0.78 | v8 v6 minus value | v10 v6 size-neutral | v10 v6 size-neutral |