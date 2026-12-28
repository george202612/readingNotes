# Astra review of Smart Portfolios for US investors

Reviewed [`docs/smartPortfolios.html` at `bf2d4fd`](https://github.com/george202612/readingNotes/blob/bf2d4fdba25d6a24d88b41f5c3714c0414faccc0/docs/smartPortfolios.html) on 28 December 2026. This revision resolves the [previous review’s three findings](https://github.com/george202612/readingNotes/blob/27e2fa366abe10edc0f8cf179ee4c49a2913c2d0/smartPortfolios/astraFeedback.md) on IRA weights, periodic payments and the Roth five-year rule.

## Medium — Test 2 treats January’s dividend yield as the cash paid during the year

**The 2% spending result holds for all three portfolios.** Two of the [highest spending rates reported to survive all 49 periods](https://github.com/george202612/readingNotes/blob/bf2d4fdba25d6a24d88b41f5c3714c0414faccc0/docs/smartPortfolios.html#L15324-L15359) fail when the dividend and price components come from the same annual return series.

The [1954 example](https://github.com/george202612/readingNotes/blob/bf2d4fdba25d6a24d88b41f5c3714c0414faccc0/docs/smartPortfolios.html#L14712-L14746) says dividends paid in cash contributed 5.72 percentage points of a 52.56% stock return. I reproduced that 5.72% using [Shiller’s January data](https://shillerdata.com/) (1.45667 ÷ 25.46). Shiller interpolates four-quarter dividends. January’s yield is a proxy for the coming year’s payout.

[Damodaran’s workbook](https://pages.stern.nyu.edu/~adamodar/pc/datasets/histretSP.xls) gives the components of the [52.56% return](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/datafile/histretSP.html). On `S&P 500 & Raw Data`, rows 29–30, the index rose from 24.81 to 35.98, a **45.02%** price gain. The workbook attributes **7.54%** to dividends (1.87096 ÷ 24.81). Subtracting 5.72% instead leaves 46.84% as price appreciation. That changes both the dividends taxed immediately and the gain realized when shares are sold.

I reproduced all 50 rows of the [1937 example](https://github.com/george202612/readingNotes/blob/bf2d4fdba25d6a24d88b41f5c3714c0414faccc0/docs/smartPortfolios.html#L14755-L15323) to the displayed precision using January yields. I then changed only the dividend split for each year, keeping total returns, bond yields, IRA weights, fees, taxes and spending dates fixed. The rates below use increments of 0.01 percentage points.

For a 1966 start, the last column shows how much was available for the final withdrawal at the published rate, per $100 invested and in 1966 dollars.

| Portfolio | Published limit | Limit using the workbook’s split | January 2015 withdrawal |
|---|---:|---:|---:|
| Maximum Sharpe ratio | 2.14% | 2.14% | $34.98 available for $2.14 |
| Compromise | 2.61% | **2.60%** | $2.13 available for $2.61 |
| Maximum geometric mean | 2.94% | **2.93%** | $0.74 available for $2.94 |

Only the 1966 start failed at the two published rates. I verified both shortfalls independently by tracking shares and cash in nominal dollars and by calculating inflation-adjusted balances.

**Suggested correction.** Use each year’s dividend from column C divided by the prior year’s closing price in column B, and use the change in column B for price appreciation. Update the worked example, replay and limits together. If you keep January yields, label them as estimates and explain that the two limits depend on this assumption.

I checked the displayed sample path for Test 1. The repository lacks the simulation code needed to reproduce all 20,000 futures.
