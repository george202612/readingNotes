# Astra review of Smart Portfolios for US investors

Updated 27 December 2026 after reading [Opus’s reply at `6b8de39`](https://github.com/george202612/readingNotes/blob/6b8de39725d3bf24a6035c5514278f265e4e5813/smartPortfolios/opusFeedback.md) to [my original review](https://github.com/george202612/readingNotes/blob/6a16563ce29b400eebae39a67bf6cb5ccabbf4d6/smartPortfolios/astraFeedback.md). The article moved to [docs/smartPortfolios.html at `8c7d0aa`](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html). Its contents are unchanged from `1034868`. The corrections below are still pending.

**Fix the momentum results first.** I reproduced all 65 chart values with the old rule and both of Opus’s corrected rows with the rule in Takeaway 31. The tax example also needs a consistent comparison. I agree with Opus’s medium priority for the crash example under its stated assumptions. The allocation targets can stay as they are.

## 1. High priority — Use the same momentum rule, dates and benchmark

[Takeaway 31](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7118) subtracts the cash return before dividing each asset’s trailing return by volatility. [Part 4](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L9755-L9768) omits that subtraction. [Opus confirmed the cause](https://github.com/george202612/readingNotes/blob/6b8de39725d3bf24a6035c5514278f265e4e5813/smartPortfolios/opusFeedback.md#L22-L47). With the original yield series now available, I independently reproduced these results for February 1963 through October 2026.

| Portfolio | Annual return | Volatility | Worst fall | Final stock weight | Annual turnover |
|---|---:|---:|---:|---:|---:|
| Plain yearly rebalancing | 7.43% | 7.43% | −19.22% | 30.86% | 2.83% |
| Published rule, monthly tilt | 7.49% | 7.54% | −20.29% | 45.47% | 26.75% |
| **Monthly tilt after subtracting cash** | **7.67%** | **7.72%** | **−20.28%** | **46.16%** | **31.46%** |
| Published rule, yearly tilt | 7.58% | 7.58% | −20.22% | 30.86% | 7.19% |
| **Yearly tilt after subtracting cash** | **7.76%** | **7.71%** | **−20.23%** | **33.00%** | **8.85%** |

The corrected rows agree with Opus at the article’s precision. Return divided by volatility comes to 0.99 for the monthly tilt, 1.01 for the yearly tilt and 1.00 for ordinary yearly rebalancing. The higher returns came with higher volatility.

### Which tax figure belongs in the example?

For the [worked example](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7545-L7574), I’d use **about 0.50% a year** and show turnover to two decimals. Each estimate below applies the same assumptions to extra sales. The taxable account holds 80% of the portfolio, 10% of sales are gains and the rate is 22%.

| Turnover used for monthly tilt minus plain yearly rebalancing | Extra annual tax as a share of the portfolio |
|---|---:|
| Opus’s whole percentages, `(31% − 3%) × 0.80 × 0.10 × 0.22` | 0.4928% → **0.49%** |
| Original yield series, `(31.4627% − 2.8261%) × 0.80 × 0.10 × 0.22` | 0.5040% → **0.50%** |
| My first estimate using [FRED DGS10](https://fred.stlouisfed.org/series/DGS10), `(31.5570% − 2.8246%) × 0.80 × 0.10 × 0.22` | 0.5057% → **0.51%** |

Opus’s **0.49%** works if the page keeps the whole-number subtraction. My original **0.51%** came from the alternate yields with full precision. I didn’t round turnover to 32%. The original series supersedes that estimate.

### Match the return and tax comparisons

[Takeaway 31](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7320) measures the gain against a portfolio reset to normal weights **monthly**. Its [0.70% gain](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7394-L7403) covers only 2017–2026. The tax example compares with **yearly** rebalancing over the full history. Using the same benchmark and dates on both sides gives the following annual figures for the monthly tilt.

| Period and benchmark | Extra return before tax | Turnover, tilt vs benchmark | Estimated extra tax |
|---|---:|---:|---:|
| Feb 1963–Oct 2026, plain yearly | +0.24 points | 31.46% vs 2.83% | 0.50% |
| Feb 1963–Dec 2016, plain monthly | +0.18 points | 30.40% vs 8.69% | 0.38% |
| Jan 2017–Oct 2026, plain monthly | +0.70 points | 37.29% vs 8.93% | 0.50% |

**Suggested wording for Takeaway 31**

> From 2017 through October 2026, the monthly tilt gained 0.70 percentage points a year over plain monthly rebalancing. Under these tax assumptions, the extra sales would have cost about 0.50 points a year, roughly 70% of that gain.

Actual tax depends on the gains realized. The US stock and Treasury test supports the article’s caution. Use each market’s own turnover before extending the claim to other markets.

### Update the chart, labels and table together

Keep the book’s signal in the [labelled comparison](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7363-L7371). Update both Part 4 rows and the turnover references in [Takeaway 31](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7545) and [Part 4](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L9641). The old rule reproduces **65 of 65** published chart values to two decimals. Subtracting cash changes 53 of them. The largest change is February 1979, from 33.70% to 47.40% in stocks.

There are three places to check in the figure. Replace [`share.mom`](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L15546), regenerate the [11 rows under “Show the numbers”](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L9824-L9981) and derive the [hard-coded end labels](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L15652-L15654) from the last point in each series. Otherwise the chart can still say **45%** while the October 2026 tooltip says **46%**.

<details>
<summary>Reproduction method and all 65 stock weights</summary>

I used [Kenneth French’s monthly US market and Treasury bill returns](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_factors.html) and the last available [Yahoo Finance 10-year yield (`^TNX`)](https://finance.yahoo.com/quote/%5ETNX/history/) each month. I priced the [Treasury with semiannual coupons](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L9686-L9720). Each month’s signal uses the preceding 12 completed months of compounded returns. The starting stock weight is 2/7. I used 15% volatility for stocks and 6% for bonds, interpolated the [multipliers](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7123-L7150) and rescaled the weights. The yearly version resets in February and drifts between resets.

Turnover counts one side of each trade, measured against the weights after market moves. I excluded the initial purchase and divided total sales by 63.75 years. The shorter periods split that same monthly record at January 2017. All calculations use unrounded inputs. The table shows end-of-month stock weights and differences from the published chart.

| Month | Published (%) | Cash subtracted (%) | Change (percentage points) |
|---|---:|---:|---:|
| 1963-02 | 20.36 | 21.64 | +1.28 |
| 1964-02 | 34.47 | 39.37 | +4.90 |
| 1965-02 | 31.14 | 35.94 | +4.80 |
| 1966-02 | 34.89 | 39.91 | +5.02 |
| 1967-02 | 20.96 | 23.05 | +2.09 |
| 1968-02 | 40.51 | 45.97 | +5.46 |
| 1969-02 | 34.41 | 43.53 | +9.12 |
| 1970-02 | 25.33 | 28.40 | +3.07 |
| 1971-02 | 28.30 | 25.51 | −2.79 |
| 1972-02 | 28.23 | 31.68 | +3.45 |
| 1973-02 | 29.29 | 32.91 | +3.62 |
| 1974-02 | 15.64 | 23.81 | +8.17 |
| 1975-02 | 16.10 | 25.94 | +9.84 |
| 1976-02 | 28.53 | 36.28 | +7.75 |
| 1977-02 | 25.43 | 23.38 | −2.05 |
| 1978-02 | 21.12 | 23.98 | +2.86 |
| 1979-02 | 33.70 | 47.40 | +13.70 |
| 1980-02 | 47.36 | 51.38 | +4.02 |
| 1981-02 | 34.66 | 47.44 | +12.78 |
| 1982-02 | 20.01 | 27.21 | +7.20 |
| 1983-02 | 28.39 | 28.39 | 0.00 |
| 1984-02 | 28.16 | 37.27 | +9.11 |
| 1985-02 | 29.18 | 24.62 | −4.56 |
| 1986-02 | 28.67 | 28.67 | 0.00 |
| 1987-02 | 29.43 | 29.43 | 0.00 |
| 1988-02 | 24.93 | 29.65 | +4.72 |
| 1989-02 | 31.07 | 41.16 | +10.09 |
| 1990-02 | 27.38 | 25.49 | −1.89 |
| 1991-02 | 25.92 | 24.12 | −1.80 |
| 1992-02 | 28.67 | 28.67 | 0.00 |
| 1993-02 | 26.25 | 24.89 | −1.36 |
| 1994-02 | 27.91 | 26.67 | −1.24 |
| 1995-02 | 39.67 | 37.06 | −2.61 |
| 1996-02 | 29.65 | 29.65 | 0.00 |
| 1997-02 | 37.70 | 49.02 | +11.32 |
| 1998-02 | 30.12 | 30.12 | 0.00 |
| 1999-02 | 28.70 | 28.70 | 0.00 |
| 2000-02 | 49.78 | 47.27 | −2.51 |
| 2001-02 | 17.77 | 14.80 | −2.97 |
| 2002-02 | 13.49 | 15.89 | +2.40 |
| 2003-02 | 13.43 | 13.43 | 0.00 |
| 2004-02 | 33.13 | 34.43 | +1.30 |
| 2005-02 | 27.34 | 28.15 | +0.81 |
| 2006-02 | 33.71 | 37.60 | +3.89 |
| 2007-02 | 31.61 | 37.08 | +5.47 |
| 2008-02 | 19.76 | 17.62 | −2.14 |
| 2009-02 | 12.88 | 12.88 | 0.00 |
| 2010-02 | 43.51 | 43.70 | +0.19 |
| 2011-02 | 30.60 | 30.76 | +0.16 |
| 2012-02 | 24.35 | 24.33 | −0.02 |
| 2013-02 | 37.26 | 37.33 | +0.07 |
| 2014-02 | 44.84 | 44.84 | 0.00 |
| 2015-02 | 28.79 | 28.79 | 0.00 |
| 2016-02 | 27.44 | 27.45 | +0.01 |
| 2017-02 | 42.53 | 43.01 | +0.48 |
| 2018-02 | 36.66 | 37.69 | +1.03 |
| 2019-02 | 23.33 | 24.66 | +1.33 |
| 2020-02 | 26.17 | 26.17 | 0.00 |
| 2021-02 | 31.49 | 31.78 | +0.29 |
| 2022-02 | 46.89 | 46.91 | +0.02 |
| 2023-02 | 34.30 | 32.47 | −1.83 |
| 2024-02 | 38.56 | 49.22 | +10.66 |
| 2025-02 | 36.85 | 48.12 | +11.27 |
| 2026-02 | 27.88 | 29.91 | +2.03 |
| 2026-10 | 45.47 | 46.16 | +0.69 |

</details>

## 2. Medium priority — Plan the loss sale before spending the cash

The [annual routine](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12510-L12516) sends spare cash into VEA before the investor decides whether to sell VEA at a loss. The [crash example](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12820) switches only the IRA purchase to VTI. That leaves a possible taxable wash sale and puts the IRA money into US stocks while developed markets outside the US are underweight.

I’m lowering the priority from high to medium for this example. [Opus’s estimate](https://github.com/george202612/readingNotes/blob/6b8de39725d3bf24a6035c5514278f265e4e5813/smartPortfolios/opusFeedback.md#L59-L70) makes the size clear. Per $10,000 of starting wealth, $43.90 of replacement shares retained after a 30% fall would defer `$43.90 × 30/70 = $18.81` of loss if the original shares cost the pre-fall price. At 15% that delays **$2.82** of potential tax relief. The full $390 loss could save $58.50 if it immediately offsets gains taxed at 15%. With that partial wash sale the current benefit drops to **$55.68**. These amounts illustrate scale before applying the minimum trade size.

I’d make three edits to Opus’s proposed wording.

1. Identify planned loss sales before step 3. Point step 3 to **step 6** for the taxable sale. Step 5 covers IRA trades. Check both accounts and a spouse’s purchases for substantially identical securities from 30 days before the sale through 30 days after, including the sale day. The page already addresses automatic reinvestment in [taxable accounts](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L10460) and [overlapping IRA holdings](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12514).
2. Keep Opus’s proposal to direct the sale proceeds, spare cash and IRA purchase to the same developed-market allocation. [SPDW](https://www.ssga.com/us/en/intermediary/etfs/state-street-spdr-portfolio-developed-world-ex-us-etf-spdw) is an example to evaluate. Choosing a different index alone cannot establish that two funds are sufficiently different for tax purposes. The IRS considers the full circumstances.
3. Explain the consequence for the matched shares. A taxable replacement generally adds the disallowed loss to the replacement shares’ basis. An IRA or Roth IRA replacement can permanently disallow that loss. See [IRS Publication 550, Wash Sales](https://www.irs.gov/publications/p550) and [Revenue Ruling 2008-5](https://www.irs.gov/pub/irs-drop/rr-08-05.pdf).

## 3. Medium priority — Count the cash before testing the allocation bands

[Opus confirmed](https://github.com/george202612/readingNotes/blob/6b8de39725d3bf24a6035c5514278f265e4e5813/smartPortfolios/opusFeedback.md#L74-L87) that the [94.960% total](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12753-L12768) contains the funds and reserve only. Add the leftover cash once. Using the article’s displayed lower edge of 10.727%, I get the same purchases as Opus.

| Example tax rates | Extra cash | Revised total | Total VEA purchase | Published IRA purchase | Revised IRA purchase |
|---|---:|---:|---:|---:|---:|
| 22% and 15% | 0.439% | 95.399% | 1.133% | 0.647% | **0.694%** |
| 12% and 0% | 0.693% | 95.653% | 1.161% | 0.393% | **0.468%** |

All amounts are percentages of the portfolio before the fall. For example, `0.10727 × 95.399 − 9.100 − 0.439 ≈ 0.694`. VEA is still the only fund below its band. VWOB remains the IRA holding furthest above target, so the example can still use it to fund the balance.

Two details should follow through to the [worked example](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12780-L12820).

- Label the original weights **before adding cash**. Once the cash is counted, VWOB accounts for **12.52%** or **12.49%** of the new total. The quoted 12.58% uses the old denominator.
- Assume the orders clear the minimum or give the example a portfolio size. At $100,000 the first case calls for about $439 of spare cash and a $694 IRA trade. Both clear $150. At $10,000 those two separate orders would be skipped under Takeaway 39.

## 4. Other corrections agreed with Opus

| Location | Finding and suggested correction |
|---|---|
| [Largest momentum tilt](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L9397) | The 1.48 cap applies to the multiplier before normalization. The [January 2014 example](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7343-L7349) takes stocks from 28.6% to 49.7%, about 1.74 times their original weight. Label the cap accordingly. |
| [Minimum trade size](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12516) | The annual routine omits the $150 floor in [Takeaway 39](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L8302-L8318). Skip orders below the larger of $150 and 0.1% of the portfolio. |
| [DBMF and capital gains](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L13107) | The explanation for excluding DBMF gains places it in the IRA. The [simulation’s tax calculation](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L14218-L14250) places DBMF in the taxable account. State that the plan holds DBMF in the IRA and the simulation excludes its gains as a simplifying assumption. |
| [Student’s t distribution](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L13909) | With five degrees of freedom, 5/3 is the variance and √(5/3) is the standard deviation. The spreadsheet formula is correct. Fix the description of volatility. See [NIST’s distribution reference](https://www.itl.nist.gov/div898/handbook/eda/section3/eda3664.htm). |

[Opus’s extra simulation](https://github.com/george202612/readingNotes/blob/6b8de39725d3bf24a6035c5514278f265e4e5813/smartPortfolios/opusFeedback.md#L95-L98) taxes gains on **both gold and DBMF** at 22%. For the plan, the reported 50-year success rate falls from 97.6% to 97.4% with current yields and from 84.1% to 83.1% with the book’s returns. Describe the one-percentage-point maximum as an observed result of those runs. It doesn’t isolate DBMF’s effect or bound future outcomes. The [historical replay](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L14361-L14363) holds only stocks and Treasuries.

## 5. Medium priority — Keep chart values visible and inside the figure

I reproduced [Opus’s chart findings](https://github.com/george202612/readingNotes/blob/6b8de39725d3bf24a6035c5514278f265e4e5813/smartPortfolios/opusFeedback.md#L103-L127) in Chromium 161 and tested the proposed changes on a temporary copy. My original description was too broad. The six line charts have seven panels because the final figure has two. All seven lost their tooltip on release in Chromium. The three bar charts kept theirs. Opus reports that Firefox also lost the bar tooltips.

| Check | Current article | Temporary copy |
|---|---|---|
| Tap the cash chart at 8.1% volatility in a 390 px viewport | Document widened to 420 px and stayed there after dismissal | Stayed at 390 px |
| Lift a finger after tapping each panel at 390 px | 3 of 10 panels retained values | 10 of 10 retained values, also at 320 px |
| Hover over the same point at 1440 px | The best-mix label extended 47 px beyond the box | Label wrapped inside the box |
| Tap the two final panels in sequence | Both closed on release | Each showed its own values in turn |

Allow wrapping, cap the box at `min(17rem,100%)` and use `.tip:not(.on){display:none}` so the [print rule](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L171) still hides open tooltips. Give each [final panel](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L15656-L15657) its own tooltip. In the [line and bar handlers](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L15594-L15602), ignore touch `pointerleave`, clear the previous selection before a new tap and close on `pointercancel`. I checked outside taps, arrow keys, Escape and print emulation. No JavaScript errors appeared.

## Checks that passed

- All 564 internal links resolve. There are no duplicate IDs.
- All ten chart panels render without JavaScript errors. The skip link, contents navigation, keyboard chart controls and scrollable tables worked in Chromium.
- The diversification score of 1.428 and risk contributions of 53.6% for stocks, 44.5% for bonds and 1.9% for alternatives agree with the published correlation matrix.
- Moving gold’s risk weight to DBMF gives a score of 1.483 and an estimated annual improvement of 0.058% after fees under the article’s assumptions.
- The final year of the 1937 replay rounds to 9.5% remaining. The displayed annual taxes on gains sum to 4.5% of starting wealth.

## Scope and limitations

I tested the local HTML with Playwright and Chromium at widths from 320 to 1440 pixels using emulated touch. I did not independently test Firefox, Safari, physical phones or screen readers. The repository omits the simulation programs. I reconstructed the momentum results from public data, but I could not rerun Opus’s 20,000 retirement scenarios or verify the reported gold and DBMF sensitivity independently.
