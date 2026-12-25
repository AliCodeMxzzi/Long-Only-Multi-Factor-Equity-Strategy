# Data folder

```
Data/
  raw/          untouched downloads. Code READS these and never edits them.
    ken_french/   the four Ken French zip files, exactly as downloaded
  processed/    everything our code creates from raw
```

**The rule:** `raw/` only changes when someone re-downloads (the WRDS notebook or the Ken French notebook). Everything else the code produces goes in `processed/` and can always be rebuilt from `raw/`. If a processed file looks wrong, fix the code and rebuild it; never edit it by hand.

## raw/ (from WRDS, Part A of `code/01_data.ipynb`)

| File | Contents |
|---|---|
| `crsp_msf_v2_full.csv` | CRSP monthly stock file, **new format (`crsp.msf_v2`), full history 1975 to Dec 2025**: common stock on NYSE/AMEX/NASDAQ, delisted stocks included, returns include delisting returns, with ticker and industry code on every row |
| `etf_monthly_v2.csv` | monthly returns of benchmark and candidate ETFs, same table (22 funds, 1993 to Dec 2025; the 8 value / quality funds added on 2026-11-23 were checked and are all present) |
| `compustat_annual_v2.csv` | Compustat annual fundamentals (earnings, EBITDA, cash flow, debt, cash, dividends, fiscal year end month) |
| `compustat_secm_recent.csv` | Compustat **monthly** prices, shares and returns, Dec 2025 to Nov 2026 (the live stock list; refreshed alone on 2026-12-03 with `WRDS_PRICES_ONLY`) |
| `ccm_link_v2.csv` | CRSP-Compustat link table |
| `compustat_company_v2.csv` | company header with GICS sector |
| `ken_french/*.zip` | Ken French factor and portfolio files, from Part A7 of `code/01_data.ipynb` |

**Leftovers from the earlier two-table approach** (the new table was checked against them on 2026-11-23 and adopted): `crsp_monthly_v2.csv` (old-format CRSP, to Dec 2024) stays only because it holds the delisting codes for 81 delistings that have no return in the new table; `crsp_msf_v2_recent.csv` and `crsp_names_v2.csv` were no longer needed and have been removed; `wrds_recent_schema_report.txt` documents the layout of the new tables (keep).

CRSP data end in **December 2025**; Compustat monthly prices run to November 2026; Compustat annual runs to late 2026. On 2026-12-03 only the Compustat monthly prices were downloaded again (`WRDS_PRICES_ONLY = True` in `01_data.ipynb`); every other raw file is the 2026-11-23 download.

## processed/ (everything our code makes from raw)

| File | Made by | Contents |
|---|---|---|
| `panel_monthly.parquet` | Part B of `01_data.ipynb` | **the stock-month panel**: 3.07M rows, one per stock per month, 1975 to Dec 2025 (columns below) |
| `live_snapshot.parquet` / `.csv` | Part B of `01_data.ipynb` | every US common-stock issue at **Nov 30, 2026** (Oct 31, 2026 until 2026-12-03) with every accounting- and price-based signal of the panel (value, profitability/quality, investment, growth, `mlev`, `size`), price, firm market value, exchange, GICS sector (`sector`), Fama-French industry, SIC, ticker and name (the live stock list). Since 2026-12-03 it follows the panel's rules exactly: `ff12` is built from the company's latest **CRSP** SIC (`sic_crsp`; Compustat's `sic` where CRSP has none or describes an older security), and `univ_fund` also requires the panel's CRSP stock-type rule (`crsp_type_ok`: True/False from the latest CRSP row, used only when CRSP's latest ticker is the live ticker; blank = not confirmed by CRSP (a 2026 listing, or the ticker changed in 2026, e.g. a SPAC merger), checked by hand in Step 6), which removes partnership units (MLPs), foreign-incorporated companies and REITs that Compustat's fields miss. Return-based signals (momentum, volatility, beta, reversal, share issuance, net payout) are computed in Step 6 of each strategy notebook from monthly returns up to the snapshot |
| `benchmarks_monthly.csv` | Part C of `01_data.ipynb` | one row per month: main benchmark, Ken French factors and style portfolios, our fund-universe returns, 22 ETFs |
| `ff_factors_reference.csv` | Part A7 of `01_data.ipynb` | Ken French factors, monthly decimals |
| `ff_style_portfolios_monthly.csv` | Part A7 of `01_data.ipynb` | size x book-to-market and size x profitability portfolios, monthly decimals |

The course's prepared file `ff_signals_final_v2.csv` (to Dec 2024; cross-check only) currently sits in `raw/`.

### The panel: how to use it

Each row is a stock-month. **`ret` is the return during month t; everything else is known at the end of month t-1** (so never rank on `ret`). To run the strategy for year *y*: take the **January** rows of year *y*, keep `univ_fund` and `is_primary_lag`, rank on the signals, hold those stocks through the 12 rows January to December.

| Columns | Meaning |
|---|---|
| `permno`, `permco`, `gvkey`, `date`, `ym` | stock id, company id, Compustat company id, month-end date, YYYYMM |
| `ticker`, `exch` (1 NYSE, 2 AMEX, 3 NASDAQ), `ff12`, `gsector` | name tag, exchange, Fama-French 12 industry (from last month's SIC), current GICS sector |
| `ret`, `ret_raw`, `delist_assumed`, `delist_flag` | return to use (includes the assumed delisting loss), unadjusted CRSP return, loss assumed?, delisting type this month |
| `me_sec`, `me_sec_lag`, `me_firm_lag`, `prc_lag`, `shrout_lag`, `adv_lag`, `log_me_lag` | share-class market value ($M, this month and last month), whole-company market value last month, price, shares (thousands), average daily dollar volume ($M), log size |
| `is_primary_lag`, `exch_lag`, `siccd_lag` | biggest share class of its company last month, exchange and SIC code last month |
| `univ_basic`, `univ_fund` | fund-rule flags (price >= $5, >= 5M shares; plus market value >= $250M) |
| `acct_datadate`, `acct_age_m` | fiscal year end behind the accounting signals, and its age in months at the formation month (always 6 to 18) |
| `bm_cur`, `sp_cur`, `ep`, `cfp`, `ebitda_ev`, `dy` | value signals (cheaper = higher); `dy` = dividend yield = total common dividends of the fiscal year (`dvt`) / market value, 0 for non-payers (added 2026-11-28) |
| `op`, `gp`, `roa`, `accruals` | profitability signals (more profitable = higher; `accruals` is flipped so cash-backed earnings score higher) |
| `inv`, `sg`, `nsi` | investment family (low is good): asset growth, sales growth, net share issuance = log(ME t-1 / ME t-13) - log(total return t-12..t-1) + log(1 + `dy`) (no split factor in our CRSP file, so this approximation) |
| `roe`, `pm`, `gm`, `cop`, `ebitda_at`, `dgp`, `roa_vol5`, `ato`, `lev`, `icov` | profitability / quality (added 2026-11-28): return on equity, profit margin, gross margin, operating cash flow / assets, EBITDA / assets, change in gross profitability, volatility of ROA over 5 fiscal years (low is good), asset turnover, debt / assets (low is good), EBITDA / interest (capped -50..100; 100 = no interest and positive EBITDA). Also in the live snapshot |
| `sgrowth`, `eg`, `cfg`, `gpg` | Growth family (added 2026-11-28; high is good): a copy of sales growth `sg` (used with the opposite sign), and the change from the previous fiscal year in income, operating cash flow (from 1989) and gross profit, each divided by total assets. Also in the live snapshot |
| `opl`, `cash_at`, `roic`, `mlev`, `netpay`, `size` | added 2026-11-28 from the Chen-Zimmermann list: operating leverage (COGS + SG&A) / assets; cash / assets; ROIC approximation (income + interest) / (book equity + debt - cash); market leverage debt / market value (approximation without total liabilities); net payout approximation `dy` - `nsi` (panel only; computed live in Step 6); `size` = log firm value at t-1 (snapshot: log firm value now) |
| `ltrev`, `beta`, `ivol` | return-based (added 2026-11-28; low is good): return t-60..t-13; market beta and idiosyncratic volatility from 36 monthly returns to t-1 against the value-weighted market of all CRSP stocks (at least 24). With `nsi`, computed live in Step 6 (beta against the S&P 500 there) |
| `mom12_2`, `mom6_2`, `indmom` | momentum: return t-12..t-2 ("12-1"), return t-6..t-2 ("6-1"), and industry momentum = value-weighted `mom12_2` of the companies in the same 2-digit SIC industry (at least 5; added 2026-11-28). Not in the live snapshot: Step 6 computes all three from monthly returns up to the snapshot month |

**Not stored, made when a notebook loads the panel:** `vol36` / `vol_lag` = standard deviation of the 36 monthly returns up to t-1 (at least 12), annualised: the low-volatility signal and the input to inverse-volatility weights. The minimum-variance weights (v14) use the same 36 months of returns.

Results (tables, charts, backtest output) go in `output/`, not here.

Do not put WRDS data in a public place: the WRDS license is for UCLA use.
