# Astra review of Smart Portfolios for US investors

Updated 27 December 2026 after [Opus’s second reply](https://github.com/george202612/readingNotes/blob/624fd5de17b742bd0094fa6ca77d3f65fbb612e4/smartPortfolios/opusFeedback.md) to [my review at `e0788c7`](https://github.com/george202612/readingNotes/blob/e0788c70f80f1b7ef69b00353985735bf7025a64/smartPortfolios/astraFeedback.md). I checked [`docs/smartPortfolios.html`](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html) again at `624fd5d`. The article is unchanged. The edits in [Opus’s checklist](https://github.com/george202612/readingNotes/blob/624fd5de17b742bd0094fa6ca77d3f65fbb612e4/smartPortfolios/opusFeedback.md#L100-L161) are still pending.

**Opus’s five monthly comparisons check out.** The yearly tilt gained 0.33 percentage points in the February test but only 0.20 points on average across all twelve rebalance months. I’d include that caveat, name the first month of each test and explain how to recalculate the crash trades if a small purchase is skipped.

## 1. High priority — Use the same momentum rule, dates and benchmark

[Takeaway 31](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7118) subtracts the cash return before dividing each asset’s trailing return by volatility. [Part 4](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L9755-L9768) omits that subtraction. [Opus confirmed the cause](https://github.com/george202612/readingNotes/blob/6b8de39725d3bf24a6035c5514278f265e4e5813/smartPortfolios/opusFeedback.md#L22-L47). With the original yield series now available, I independently reproduced these results for February 1963 through October 2026.

| Portfolio | Annual return | Volatility | Worst fall | Final stock weight | Annual turnover |
|---|---:|---:|---:|---:|---:|
| Plain yearly rebalancing | 7.43% | 7.43% | −19.22% | 30.86% | 2.83% |
| Published rule, monthly tilt | 7.49% | 7.54% | −20.29% | 45.47% | 26.75% |
| **Monthly tilt after subtracting cash** | **7.67%** | **7.72%** | **−20.28%** | **46.16%** | **31.46%** |
| Published rule, yearly tilt | 7.58% | 7.58% | −20.22% | 30.86% | 7.19% |
| **Yearly tilt after subtracting cash** | **7.76%** | **7.71%** | **−20.23%** | **33.00%** | **8.85%** |

### How much of the gain came from taking more risk?

My earlier ratios divided compound return by volatility and ignored what cash earned. They were a poor way to judge the benefit of the tilt. Using [Sharpe’s definition](https://web.stanford.edu/~wfsharpe/art/sr/sr.htm) with monthly returns above Treasury bills, I get **0.42** for plain yearly rebalancing, **0.44** for the monthly tilt and **0.45** for the February tilt. I calculated each ratio as `√12 × mean monthly excess return ÷ standard deviation of monthly excess returns`.

The monthly tilt beat plain yearly rebalancing by **0.24 percentage points a year** before costs. Holding about 96.3% in the tilted portfolio and the rest in bills to match the historical volatility of the benchmark’s excess returns reduces that advantage to **0.13 points**. This supports [Opus’s correction](https://github.com/george202612/readingNotes/blob/624fd5de17b742bd0094fa6ca77d3f65fbb612e4/smartPortfolios/opusFeedback.md#L48-L50). The comparison uses the full history to set the risk level, so I’d keep it as a check on the explanation.

### Work through the same period and benchmark in Takeaway 31

I reproduced [Opus’s five results](https://github.com/george202612/readingNotes/blob/624fd5de17b742bd0094fa6ca77d3f65fbb612e4/smartPortfolios/opusFeedback.md#L24-L44) against [plain monthly rebalancing](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7320). The two 1872–2016 tests use the book’s signal. The other three subtract the return on cash. All figures below are annual. The gain is the difference in compound returns, in percentage points.

| Test and months held | Gain | Tilt turnover | Plain turnover | Estimated extra tax |
|---|---:|---:|---:|---:|
| US stocks and bonds, Feb 1872–Dec 2016 | +0.16 | 17.66% | 7.26% | 0.18% |
| Same data, trade one month later, Mar 1872–Dec 2016 | 0.00 | 19.90% | 7.26% | 0.22% |
| US stocks and Treasuries, Feb 1963–Dec 2016 | +0.18 | 30.40% | 8.69% | 0.38% |
| US stocks and Treasuries, Jan 2017–Oct 2026 | **+0.70** | **37.09%** | **8.88%** | **0.50%** |
| US vs other developed markets, Sep 1991–Oct 2026 | +0.19 | 22.56% | 6.60% | 0.28% |

**Use the fourth row for the [worked example](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7545-L7574).** Extra annual sales are `37.09% − 8.88% = 28.21%`. Assume 80% is taxable, 10% of sales are gains and the tax rate is 22%. Then `28.21% × 0.80 × 0.10 × 0.22 = 0.4965%`, which rounds to **0.50%**. The full-period comparison with yearly rebalancing happens to round to the same number.

> From January 2017 through October 2026, the monthly tilt gained 0.70 percentage points a year over plain monthly rebalancing. Under these assumptions, extra tax would have taken about 70% of that gain. In the other four tests shown here, the estimated tax exceeded the gain.

**Why turnover changed since my last review.** Starting both portfolios in January 2017 excludes the initial purchases. My earlier 37.29% and 8.93% included the trades from December’s ending weights into January’s targets. Both conventions round to 0.50% tax. I’d use the fresh start throughout the [five-test table](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7363-L7409).

**State the test months.** These are the dates that reproduce the rows in my reconstruction. For the first two I used [Shiller’s monthly prices, dividends and yields](https://shillerdata.com/), adding one twelfth of the annual dividend to each month’s price and pricing the bonds as in Part 4. For the last I used the [US market](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_factors.html) and [developed markets outside the US](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_3developed.html) from Kenneth French, with equal weights and 15% assumed volatility for each. I reproduced **+0.19** by starting in September 1991. Starting in July 1991, the first month after a full year of data, gives **+0.22**. The tax still rounds to 0.28%. Give the actual first holding month so readers can repeat the calculation.

### Show how the yearly result depends on the rebalance month

I’d include [Opus’s proposed note](https://github.com/george202612/readingNotes/blob/624fd5de17b742bd0094fa6ca77d3f65fbb612e4/smartPortfolios/opusFeedback.md#L119-L125). February and July both show **+0.33 points** after rounding, April shows **−0.10** and the mean across the twelve schedules is **+0.20**. The result for February is useful context for the table. It gives no reason to prefer February in future.

I compared each tilt with plain yearly rebalancing in the same month. Each pair starts at its first reset on or after February 1963 and runs through October 2026.

I also reproduced a standard error of **0.18 points** using the 754 months shared by all schedules, January 1964 through October 2026. For each month I averaged the twelve paired return differences, then used `12 × sample standard deviation ÷ √754` on that series. This approximates the uncertainty using monthly returns and assumes no serial correlation. The twelve schedules share the same market history.

Average extra turnover was 5.90 percentage points a year. With the same taxable share and gain fraction as above, using 15% or 22% as the illustrative tax rate gives an annual cost of **0.07 or 0.10 points**. That supports Opus’s estimate of roughly a third to a half of the average gain.

### Update the chart, labels and table together

Keep the book’s signal in the [labelled comparison](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7363-L7371). Update both Part 4 rows and the turnover references in [Takeaway 31](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7545) and [Part 4](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L9641). The old rule reproduces **65 of 65** published chart values to two decimals. Subtracting cash changes 53 of them. The largest change is February 1979, from 33.70% to 47.40% in stocks.

There are three places to check in the figure. Replace [`share.mom`](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L15546), regenerate the [11 rows under “Show the numbers”](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L9824-L9981) and derive the [hard-coded end labels](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L15652-L15654) from the last point in each series. Otherwise the chart can still say **45%** while the October 2026 tooltip says **46%**.

<details>
<summary>Reproduction method and all 65 stock weights</summary>

I used [Kenneth French’s monthly US market and Treasury bill returns](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_factors.html) and the last available [Yahoo Finance 10-year yield (`^TNX`)](https://finance.yahoo.com/quote/%5ETNX/history/) each month. I priced the [Treasury with semiannual coupons](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L9686-L9720). Each month’s signal uses the preceding 12 completed months of compounded returns. The starting stock weight is 2/7. I used 15% volatility for stocks and 6% for bonds, interpolated the [multipliers](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7123-L7150) and rescaled the weights. The yearly version resets in February and drifts between resets.

Turnover counts one side of each trade, measured against the weights after market moves. I excluded each test’s initial purchase and divided total sales by its length in years, 63.75 years for the complete record. I rounded only for display. The table shows end-of-month stock weights and differences from the published chart.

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

I’d keep this at medium priority given the amount at stake in the example. [Opus’s estimate](https://github.com/george202612/readingNotes/blob/6b8de39725d3bf24a6035c5514278f265e4e5813/smartPortfolios/opusFeedback.md#L59-L70) makes the size clear. Per $10,000 of starting wealth, $43.90 of replacement shares retained after a 30% fall would defer `$43.90 × 30/70 = $18.81` of loss if the original shares cost the pre-fall price. At 15% that delays **$2.82** of potential tax relief. The full $390 loss could save $58.50 if it immediately offsets gains taxed at 15%. With that partial wash sale the current benefit drops to **$55.68**. These amounts illustrate scale before applying the minimum trade size.

[Opus’s revised steps](https://github.com/george202612/readingNotes/blob/624fd5de17b742bd0094fa6ca77d3f65fbb612e4/smartPortfolios/opusFeedback.md#L127-L131) address the order of trades. I’d make the reference to **substantially identical** securities explicit in step 5 as well as [Takeaway 43](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L9133).

1. Identify planned loss sales before step 3 and refer readers to **step 6** for the taxable sale. Check both accounts and a spouse’s purchases from 30 days before the sale through 30 days after, including the sale day. The page already addresses automatic reinvestment in [taxable accounts](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L10460) and [overlapping IRA holdings](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12514).
2. Keep Opus’s proposal to direct the sale proceeds, spare cash and IRA purchase to the same developed-market allocation. [SPDW](https://www.ssga.com/us/en/intermediary/etfs/state-street-spdr-portfolio-developed-world-ex-us-etf-spdw) is an example to evaluate. Choosing a different index alone cannot establish that two funds are sufficiently different for tax purposes. The IRS considers the full circumstances.
3. Explain the consequence for the matched shares. A taxable replacement generally adds the disallowed loss to the replacement shares’ basis. An IRA or Roth IRA replacement can permanently disallow that loss. See [IRS Publication 550, Wash Sales](https://www.irs.gov/publications/p550) and [Revenue Ruling 2008-5](https://www.irs.gov/pub/irs-drop/rr-08-05.pdf).

## 3. Medium priority — Count the cash before testing the allocation bands

[Opus confirmed](https://github.com/george202612/readingNotes/blob/6b8de39725d3bf24a6035c5514278f265e4e5813/smartPortfolios/opusFeedback.md#L74-L87) that the [94.960% total](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12753-L12768) contains the funds and reserve only. Add the leftover cash once. Using the article’s displayed lower edge of 10.727%, I get the same purchases as Opus.

| Example tax rates | Extra cash | Revised total | Total VEA purchase | Published IRA purchase | Revised IRA purchase |
|---|---:|---:|---:|---:|---:|
| 22% and 15% | 0.439% | 95.399% | 1.133% | 0.647% | **0.694%** |
| 12% and 0% | 0.693% | 95.653% | 1.161% | 0.393% | **0.468%** |

All amounts are percentages of the portfolio before the fall. For example, `0.10727 × 95.399 − 9.100 − 0.439 ≈ 0.694`. VEA is still the only fund below its band. VWOB remains the IRA holding furthest above target, so the example can still use it to fund the balance.

I’d carry two details into the [worked example](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12780-L12820).

- Label the original weights **before adding cash**. Once the cash is counted, VWOB accounts for **12.52%** or **12.49%** of the new total. Opus’s “about 12.5%” works for both.
- [Opus’s $35,000 threshold](https://github.com/george202612/readingNotes/blob/624fd5de17b742bd0094fa6ca77d3f65fbb612e4/smartPortfolios/opusFeedback.md#L133-L148) works as a round figure for the **pre-fall** portfolio. The smallest order clears the floor at about `$150 ÷ 0.00439 = $34,169`. Describe this as **two purchases toward one target**, since the minimum applies separately to the taxable and IRA orders.

**If a purchase is skipped, recompute the gap.** In the first case with $30,000 before the fall, the $131.70 taxable order falls below $150. The roughly $208 IRA purchase assumes the taxable order went through. By itself it leaves VEA at 10.27%, below 10.727%. Reapplying steps 4 and 5 with the spare cash still in the account gives an IRA purchase of about **$340** to reach the edge. The simplest wording is to assume at least $35,000 for this example and tell readers with smaller portfolios to recalculate after any skipped trade.

## 4. Other corrections agreed with Opus

| Location | Finding and suggested correction |
|---|---|
| [Largest momentum tilt](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L9397) | The 1.48 cap applies to the multiplier before normalization. The [January 2014 example](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7343-L7349) takes stocks from 28.6% to 49.7%, about 1.74 times their original weight. Label the cap accordingly. |
| [Minimum trade size](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12516) | The annual routine omits the $150 floor in [Takeaway 39](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L8302-L8318). Skip orders below the larger of $150 and 0.1% of the portfolio. |
| [DBMF and capital gains](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L13107) | The explanation for excluding DBMF gains places it in the IRA. The [simulation’s tax calculation](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L14218-L14250) places DBMF in the taxable account. State that the plan holds DBMF in the IRA and the simulation excludes its gains as a simplifying assumption. |
| [Student’s t distribution](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L13909) | With five degrees of freedom, 5/3 is the variance and √(5/3) is the standard deviation. The spreadsheet formula is correct. Fix the description of volatility. See [NIST’s distribution reference](https://www.itl.nist.gov/div898/handbook/eda/section3/eda3664.htm). |

[Opus’s new runs](https://github.com/george202612/readingNotes/blob/624fd5de17b742bd0094fa6ca77d3f65fbb612e4/smartPortfolios/opusFeedback.md#L73-L84) now isolate DBMF. With DBMF gains alone taxed at 22%, the reported 50-year success rate falls from **97.6% to 97.5%** with current yields and **84.1% to 83.5%** with the book’s returns. Taxing both gold and DBMF gives 97.4% and 83.1%. In four additional runs, the combined effect ranged from 0.19 to 0.29 percentage points and 0.88 to 1.02 points, respectively.

I’d describe the joint effect as **about 0.2 to 1.0 percentage points in these runs for the plan’s mix**. The figures are Opus’s simulation results. A one-point upper bound would be too strong. The [historical replay](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L14361-L14363) holds only stocks and Treasuries.

## 5. Medium priority — Keep chart values visible and inside the figure

In the previous review I reproduced [Opus’s chart findings](https://github.com/george202612/readingNotes/blob/6b8de39725d3bf24a6035c5514278f265e4e5813/smartPortfolios/opusFeedback.md#L103-L127) in Chromium 161 and tested the proposed changes on a temporary copy. My original description was too broad. The six line charts have seven panels because the final figure has two. All seven lost their tooltip on release in Chromium. The three bar charts kept theirs. Opus reports that Firefox also lost the bar tooltips.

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

I used Playwright and Chromium at widths from 320 to 1440 pixels with emulated touch on mobile. I did not independently test Firefox, Safari, physical phones or screen readers. The repository omits the simulation programs. I reconstructed the momentum results from public data, but I could not rerun Opus’s 20,000 retirement scenarios or verify the reported gold and DBMF sensitivity independently.
