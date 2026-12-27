# Astra review of Smart Portfolios for US investors

Reviewed [smartPortfoliosOpus.html at commit `1034868`](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html) on 27 December 2026. I compared this revision with the two earlier versions in Git.

**Fix the momentum calculations and the crash example first.** The momentum results depend on which signal the backtest uses. The crash example can lead readers to repurchase a fund they just sold at a loss.

## 1. High priority — The momentum results use different signals

[Takeaway 31](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L7118) subtracts the return on cash from each asset’s trailing return before dividing by volatility. The [Part 4 results](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L9755-L9768) and [stock allocation chart](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L9780-L9789) still appear to use the original signal. The chart’s 65 momentum observations stayed unchanged in Git when the rule changed.

I reconstructed the monthly test from February 1963 through October 2026 using [Kenneth French’s market and Treasury bill returns](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_factors.html) and [Federal Reserve 10-year Treasury yields](https://fred.stlouisfed.org/series/DGS10). Yahoo Finance rate-limited the request for the article’s original yield series, so the reconstructed figures are estimates.

| Monthly momentum strategy | Published in Part 4 | Without subtracting cash | Subtracting cash |
|---|---:|---:|---:|
| Annual compound return | 7.5% | 7.50% | 7.67% |
| Annual volatility | 7.5% | 7.55% | 7.73% |
| Annual turnover | 27% | 26.9% | 31.6% |
| Stock allocation in February 1979 | 33.70% | 33.70% | 47.40% |

The first 25 chart observations match the calculation without cash subtraction to two decimal places. Across all 65 observations, the mean absolute difference from the chart was 0.05 percentage points without cash subtraction and 3.32 points with it.

The [estimated tax from extra trading](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L7545-L7574) also depends on this choice. Using the reconstructed turnover figures and the article’s assumptions gives about **0.51% a year**, up from 0.42%.

Recalculate the monthly and annual momentum rows, turnover, tax example, chart data and fallback table from the same signal. If the goal is to compare both rules, label each result with its rule.

<details>
<summary>All 65 stock allocation observations, in percent</summary>

The reconstruction uses the [multipliers in Takeaway 31](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L7123-L7150), a starting stock weight of 2/7, assumed volatilities of 15% for stocks and 6% for bonds, and a 12-month lookback. Each signal sets the allocation for the following month. The chart samples the resulting end-of-month stock weight each February and in October 2026.

| Month | Part 4 chart | Without subtracting cash | Subtracting cash |
|---|---:|---:|---:|
| 1963-02 | 20.36 | 20.36 | 21.64 |
| 1964-02 | 34.47 | 34.47 | 39.37 |
| 1965-02 | 31.14 | 31.14 | 35.94 |
| 1966-02 | 34.89 | 34.89 | 39.91 |
| 1967-02 | 20.96 | 20.96 | 23.05 |
| 1968-02 | 40.51 | 40.51 | 45.97 |
| 1969-02 | 34.41 | 34.41 | 43.54 |
| 1970-02 | 25.33 | 25.33 | 28.40 |
| 1971-02 | 28.30 | 28.30 | 25.51 |
| 1972-02 | 28.23 | 28.23 | 31.68 |
| 1973-02 | 29.29 | 29.29 | 32.91 |
| 1974-02 | 15.64 | 15.64 | 23.81 |
| 1975-02 | 16.10 | 16.10 | 25.94 |
| 1976-02 | 28.53 | 28.53 | 36.28 |
| 1977-02 | 25.43 | 25.43 | 23.38 |
| 1978-02 | 21.12 | 21.12 | 23.98 |
| 1979-02 | 33.70 | 33.70 | 47.40 |
| 1980-02 | 47.36 | 47.36 | 51.38 |
| 1981-02 | 34.66 | 34.66 | 47.44 |
| 1982-02 | 20.01 | 20.01 | 27.21 |
| 1983-02 | 28.39 | 28.39 | 28.39 |
| 1984-02 | 28.16 | 28.16 | 37.27 |
| 1985-02 | 29.18 | 29.18 | 24.62 |
| 1986-02 | 28.67 | 28.67 | 28.67 |
| 1987-02 | 29.43 | 29.43 | 29.43 |
| 1988-02 | 24.93 | 24.93 | 29.65 |
| 1989-02 | 31.07 | 31.07 | 41.16 |
| 1990-02 | 27.38 | 27.38 | 25.49 |
| 1991-02 | 25.92 | 25.92 | 24.12 |
| 1992-02 | 28.67 | 28.67 | 28.67 |
| 1993-02 | 26.25 | 26.25 | 24.89 |
| 1994-02 | 27.91 | 27.81 | 26.58 |
| 1995-02 | 39.67 | 39.68 | 37.06 |
| 1996-02 | 29.65 | 29.64 | 29.64 |
| 1997-02 | 37.70 | 37.74 | 49.08 |
| 1998-02 | 30.12 | 30.10 | 30.10 |
| 1999-02 | 28.70 | 28.72 | 28.72 |
| 2000-02 | 49.78 | 49.78 | 47.27 |
| 2001-02 | 17.77 | 17.77 | 14.80 |
| 2002-02 | 13.49 | 13.54 | 16.12 |
| 2003-02 | 13.43 | 13.42 | 13.42 |
| 2004-02 | 33.13 | 33.03 | 34.34 |
| 2005-02 | 27.34 | 27.21 | 27.93 |
| 2006-02 | 33.71 | 33.65 | 37.54 |
| 2007-02 | 31.61 | 31.63 | 37.09 |
| 2008-02 | 19.76 | 19.71 | 17.58 |
| 2009-02 | 12.88 | 12.84 | 12.84 |
| 2010-02 | 43.51 | 43.36 | 43.55 |
| 2011-02 | 30.60 | 30.78 | 30.90 |
| 2012-02 | 24.35 | 24.30 | 24.29 |
| 2013-02 | 37.26 | 37.21 | 37.28 |
| 2014-02 | 44.84 | 44.10 | 44.10 |
| 2015-02 | 28.79 | 28.78 | 28.78 |
| 2016-02 | 27.44 | 27.45 | 27.46 |
| 2017-02 | 42.53 | 42.36 | 42.84 |
| 2018-02 | 36.66 | 36.67 | 37.70 |
| 2019-02 | 23.33 | 23.33 | 24.65 |
| 2020-02 | 26.17 | 26.19 | 26.19 |
| 2021-02 | 31.49 | 31.65 | 31.95 |
| 2022-02 | 46.89 | 46.63 | 46.67 |
| 2023-02 | 34.30 | 34.33 | 32.49 |
| 2024-02 | 38.56 | 38.98 | 49.67 |
| 2025-02 | 36.85 | 36.72 | 47.91 |
| 2026-02 | 27.88 | 27.86 | 29.99 |
| 2026-10 | 45.47 | 45.09 | 46.18 |

</details>

## 2. High priority — The crash example still creates a wash-sale risk

The [annual routine](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L12510-L12516) directs leftover taxable cash into the fund furthest below target. In the [crash example](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L12801-L12820), that fund is VEA. The new instruction switches the IRA purchase to VTI if the investor sells VEA at a taxable loss. The earlier taxable purchase of VEA can still defer the loss on the matched shares, and buying VTI leaves VEA below its target range.

Identify planned loss sales before directing cash into either account. Check for purchases of substantially identical securities during the 30 days before and after the sale, including automatic reinvestment. Explain how the example preserves the intended developed-market exposure if the investor chooses to realize a loss.

[IRS Publication 550](https://www.irs.gov/publications/p550) explains how to match replacement shares. [Revenue Ruling 2008-5](https://www.irs.gov/pub/irs-drop/rr-08-05.pdf) explains why an IRA replacement purchase can permanently disallow the loss.

## 3. Medium priority — The crash calculation omits the available cash

The [94.960% total](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L12753-L12768) includes every fund and the reserve. The [purchase calculation](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L12780-L12820) then introduces leftover cash. If that cash is additional, include it in the portfolio value before calculating the amount needed to bring VEA to the lower edge of 10.727%.

| Example tax rates | Extra cash | Revised total | Published IRA purchase | Revised IRA purchase |
|---|---:|---:|---:|---:|
| 22% and 15% | 0.439% | 95.399% | 0.647% | 0.694% |
| 12% and 0% | 0.693% | 95.653% | 0.393% | 0.468% |

All amounts are percentages of the portfolio before the fall. In the first case, the IRA purchase is `0.10727 × 95.399 − 9.100 − 0.439 ≈ 0.694`. If the 94.960% already includes the payouts, show which holdings supplied the cash and adjust those balances before buying.

## 4. Medium priority — Other numerical inconsistencies

| Location | Finding and suggested correction |
|---|---|
| [Largest momentum tilt](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L9397) | The 1.48 cap applies to the multiplier before normalization. The [January 2014 example](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L7343-L7349) takes stocks from 28.6% to 49.7%, about 1.74 times their original weight. Label the cap accordingly. |
| [Minimum trade size](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L12516) | The annual routine omits the $150 floor in [Takeaway 39](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L8302-L8318). Use the larger of $150 and 0.1% of the portfolio, or explain the departure. |
| [DBMF and capital gains](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L13107) | The explanation for excluding DBMF gains places it in the IRA. The [simulation’s tax calculation](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L14218-L14250) places DBMF in the taxable account. State which placement the simulation uses and reconcile the gains treatment. |
| [Student’s t distribution](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L13909) | With five degrees of freedom, 5/3 is the variance and √(5/3) is the standard deviation. The spreadsheet formula is correct. Fix the description of volatility. See [NIST’s distribution reference](https://www.itl.nist.gov/div898/handbook/eda/section3/eda3664.htm). |

## 5. Medium priority — Mobile chart tooltips overflow and disappear on release

On a 390-pixel viewport, opening the cash chart near 8.1% volatility makes the document 420 pixels wide. The label for the best mix extends past the right edge. Dismissing the tooltip leaves the document at 420 pixels. A touchscreen tap also hides the values as soon as the user lifts their finger.

The [tooltip CSS](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L134-L138) prevents the label from wrapping, and the [hide function](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L15561-L15565) leaves the invisible box in the layout. In a temporary browser test, allowing the label to wrap, limiting the box to the figure width and hiding inactive boxes restored the document width to 390 pixels.

Handle touch separately in the [line chart](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L15594) and [bar chart](https://github.com/george202612/readingNotes/blob/103486860d8c4a453bcbfa2fd2805a8b8568b48d/smartPortfolios/smartPortfoliosOpus.html#L15601-L15602) event handlers. Keep tapped values visible until the next selection, a tap outside the chart or Escape. Retest with a touch device and a keyboard.

## Checks that passed

- All 564 internal links resolve. There are no duplicate IDs.
- All ten chart panels render without JavaScript errors. The skip link, contents navigation, keyboard chart controls and scrollable tables worked in Chromium.
- The diversification score of 1.428 and risk contributions of 53.6% for stocks, 44.5% for bonds and 1.9% for alternatives agree with the published correlation matrix.
- Moving gold’s risk weight to DBMF gives a score of 1.483 and an estimated annual improvement of 0.058% after fees under the article’s assumptions.
- The final year of the 1937 replay rounds to 9.5% remaining. The displayed annual taxes on gains sum to 4.5% of starting wealth.

## Scope and limitations

I tested the local HTML in Chromium through Playwright at viewport widths from 320 to 1440 pixels. The mobile tests used touch emulation. The reviewed Git revision contains the HTML and feedback files but omits the simulation programs. I checked the displayed examples and reconstructed selected calculations independently. I could not verify all 20,000 simulated futures from the repository.
