# Astra review of Smart Portfolios for US investors

Reviewed [`docs/smartPortfolios.html` at `bd59e84`](https://github.com/george202612/readingNotes/blob/bd59e84baa87be9f85286796beaef229f10122e0/docs/smartPortfolios.html) on 28 December 2026. I found **three medium-priority issues**. The [previous review](https://github.com/george202612/readingNotes/blob/34cce6e8a1f047c9e219939ec72afcf513ff9a5a/smartPortfolios/astraFeedback.md) covers the earlier revision.

## 1. The retirement replay uses two different measures of the IRA balance

[Part 6](https://github.com/george202612/readingNotes/blob/bd59e84baa87be9f85286796beaef229f10122e0/docs/smartPortfolios.html#L13119-L13139) values a $20 traditional IRA at $15.60 after 22% tax. The household therefore has $95.60 of spendable wealth for every $100 in the accounts. But [Test 2](https://github.com/george202612/readingNotes/blob/bd59e84baa87be9f85286796beaef229f10122e0/docs/smartPortfolios.html#L14628-L14645) still treats the IRA as 20% of that smaller balance when calculating taxable bond interest. Its share of spendable wealth is **15.60 ÷ 95.60 = 16.32%**.

That distinction affects the [highest spending rate that survived all 49 periods](https://github.com/george202612/readingNotes/blob/bd59e84baa87be9f85286796beaef229f10122e0/docs/smartPortfolios.html#L15266-L15300). For the conservative mix, the article uses 29% stocks and taxes interest on 51% of the portfolio. If 29% is the target for spendable wealth, the taxable bond share is **71% − 16.32% = 54.68%**. If 29% is the target on account statements, the spendable stock and taxable bond weights are **29 ÷ 95.60 = 30.33%** and **51 ÷ 95.60 = 53.35%**.

For both alternatives I assumed the accounts keep their 80/20 gross split each year. I kept the article’s January withdrawals, 0.09% fee, 15% tax on dividends and realized stock gains, and 20% tax on bond interest. Spending starts as a percentage of the original $100 and rises with inflation. The last column uses increments of 0.01 percentage points.

| Interpretation of the 29% stock target | Balance after 50 years at 2% spending, 1937 start | Highest spending that survived all 49 periods |
|---|---:|---:|
| Published calculation | 9.49% | 2.11% |
| 29% of spendable wealth | 8.39% | 2.10% |
| 29% of gross account balances | 11.92% | 2.14% |

**The 2% result holds in all three cases.** At 2.11% spending, the second row runs short on the final withdrawal for the 1937 and 1940 starts. The difference changes the claimed limit even though it leaves the main example intact.

**Suggested correction.** Specify whether the targets refer to account balances or spendable wealth. Convert the stock, taxable bond and IRA holdings to the same basis before applying returns and taxes. Use that convention for all three portfolios. [Part 5 already illustrates this conversion](https://github.com/george202612/readingNotes/blob/bd59e84baa87be9f85286796beaef229f10122e0/docs/smartPortfolios.html#L11148-L11176).

I used [Damodaran’s annual returns and inflation](https://pages.stern.nyu.edu/~adamodar/pc/datasets/histretSP.xls) and [Shiller’s January dividend and bond yields](https://shillerdata.com/). Before changing the weights, I reproduced all 50 ending balances and capital gains tax entries in the [1937 replay](https://github.com/george202612/readingNotes/blob/bd59e84baa87be9f85286796beaef229f10122e0/docs/smartPortfolios.html#L14697-L15266) to the displayed precision. Both nominal-dollar and inflation-adjusted calculations gave the same results.

## 2. The early-withdrawal exception can require a different payment each year

[Part 5, exception 1](https://github.com/george202612/readingNotes/blob/bd59e84baa87be9f85286796beaef229f10122e0/docs/smartPortfolios.html#L13040-L13042) says to use one of three IRS methods and keep payments unchanged. A reader using the required minimum distribution (RMD) method could repeat last year’s dollar amount and inadvertently break the series.

- Under the RMD method the amount must be recalculated each year using the applicable account balance and life expectancy. The two fixed methods normally keep the payment level.
- The IRS permits a one-time switch from either fixed method to the RMD method in a subsequent distribution year. The original minimum duration still applies.
- The IRS recognizes the three published methods automatically when their conditions are met. It expressly allows for other qualifying methods.

See [IRS Notice 2022-6, sections 3.01 and 3.03](https://www.irs.gov/pub/irs-drop/n-22-06.pdf) and [IRS questions 7, 9, 10 and 12](https://www.irs.gov/retirement-plans/substantially-equal-periodic-payments).

**Suggested wording.** “Follow the payment calculation required by your chosen method. Two IRS methods use fixed payments. The third recalculates the amount annually. The IRS also permits a one-time switch from a fixed method to the annual calculation in a later year.” Keep the article’s warning about unauthorized changes, extra withdrawals and recapture tax.

## 3. The Roth IRA five-year period starts with the contribution tax year

[Takeaway 42](https://github.com/george202612/readingNotes/blob/bd59e84baa87be9f85286796beaef229f10122e0/docs/smartPortfolios.html#L9081-L9082) measures five years from the first contribution date. That can delay a reader’s estimate of when earnings qualify for tax-free withdrawal by more than a year.

For example, a calendar-year taxpayer makes their first Roth IRA contribution in April 2026 **for 2025**. The five tax years run from 2025 through 2029. If the owner is at least 59½, the age-based qualified withdrawal can be made on **January 1, 2030**. Counting five anniversaries of the deposit would suggest April 2031.

**Suggested correction.** For a calendar-year taxpayer, count from January 1 of the first tax year for which they contributed to any Roth IRA, or the year of an earlier Roth IRA conversion. This is the qualified-distribution clock. Separate rules apply to early withdrawals of converted amounts. See [Treasury regulation §1.408A-6, Q&A 2](https://www.law.cornell.edu/cfr/text/26/1.408A-6) and [IRS Publication 590-B, chapter 2](https://www.irs.gov/publications/p590b).

## Scope

The revised momentum statistics, municipal-bond comparison, foreign-tax arithmetic and Roth asset-location example checked out. I reproduced the historical replay independently. The source code for the 20,000 simulated futures is absent from the repository, so I could not verify those runs.
