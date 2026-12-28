# Astra review of Smart Portfolios for US investors

Reviewed [`docs/smartPortfolios.html` at `7895a75`](https://github.com/george202612/readingNotes/blob/7895a754f50ada8a363c7e5837ae0d619f904c90/docs/smartPortfolios.html) on 28 December 2026. This update covers one high-priority issue and four medium-priority issues. The [previous review](https://github.com/george202612/readingNotes/blob/5984f0e507dd43db0ca0c108c167e10a4832e149/smartPortfolios/astraFeedback.md) retains the earlier calculations.

## High priority

### 1. A fixed withdrawal schedule can still incur the 10% additional tax

[Part 5, withdrawals before 59½](https://github.com/george202612/readingNotes/blob/7895a754f50ada8a363c7e5837ae0d619f904c90/docs/smartPortfolios.html#L12879-L12880) describes a fixed schedule as an exception. A reader could set up equal monthly withdrawals and still owe the additional tax. Two different exceptions need precise conditions, especially before a rollover.

- **Substantially equal periodic payments.** Section 72(t) requires a qualifying series calculated using life expectancy. For a 401(k), payments under this exception must start after separation from that employer. An impermissible change before the later of age 59½ or the fifth anniversary of the first payment can trigger tax on earlier payments plus interest. For example, someone starting at 57 generally has to continue until 62. See [IRS guidance, questions 2, 3 and 9](https://www.irs.gov/retirement-plans/substantially-equal-periodic-payments).
- **Separation from service.** Under the general age-55 rule, the relevant date is the calendar year the employee turns 55. Someone who leaves in March and turns 55 in November of that year can qualify for distributions from that employer’s 401(k). The exception does not follow the money into an IRA. Keep the rollover warning and correct the timing. See the [IRS exceptions table, “Separation from service”](https://www.irs.gov/retirement-plans/plan-participant-employee/retirement-topics-exceptions-to-tax-on-early-distributions).

## Medium priority

### 2. The momentum result falls short of the stated 95% threshold

[Takeaway 31](https://github.com/george202612/readingNotes/blob/7895a754f50ada8a363c7e5837ae0d619f904c90/docs/smartPortfolios.html#L7320) defines the gain as the difference in compound annual returns. The [July 1991–October 2026 row](https://github.com/george202612/readingNotes/blob/7895a754f50ada8a363c7e5837ae0d619f904c90/docs/smartPortfolios.html#L7406-L7409) shows 0.22 ± 0.13 percentage points. The [significance discussion](https://github.com/george202612/readingNotes/blob/7895a754f50ada8a363c7e5837ae0d619f904c90/docs/smartPortfolios.html#L7515) divides those figures and says this test clears 1.645. I reproduced the gain, but the reported standard error matches the **arithmetic** return spread. Mixing the two changes which side of the cutoff the result lands on.

I reconstructed the 424 monthly returns using Kenneth French’s [US market](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_factors.html) and [developed markets outside the US](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/Data_Library/f-f_3developed.html), equal starting weights and 15% assumed volatility for both. The tilt compounded at 9.32395% and the benchmark at 9.10096%, a difference of **0.2230 points**.

| Paired monthly differences | Annualized mean (points) | Standard error (points) | Statistic |
|---|---:|---:|---:|
| Simple returns | 0.2077 | 0.1281 | 1.62 |
| Log returns | 0.2042 | 0.1274 | 1.60 |

For equal compound growth, test the monthly log difference `d = ln(1 + tilt return) − ln(1 + benchmark return)`. Equal growth corresponds to a zero mean log difference. Under the article’s assumption of uncorrelated monthly differences, the [paired statistic](https://www.itl.nist.gov/div898/handbook/prc/section3/prc311.htm) is `mean(d) × √424 / sample SD(d)`. The one-sided normal approximation gives **p ≈ 0.055**, before accounting for the other tests.

**Suggested edit.** Keep the 0.22-point historical gain. Report the paired growth test separately and remove the claim that this result clears the 5% threshold. Use the same method for all three rows with standard errors. Under this calculation their statistics, in table order, are 0.66, 1.30 and 1.60.

### 3. The top tax bracket can reverse the municipal-bond comparison

The [18.5% break-even calculation](https://github.com/george202612/readingNotes/blob/7895a754f50ada8a363c7e5837ae0d619f904c90/docs/smartPortfolios.html#L12445-L12505) works when one rate applies to all the interest. The [decision rule](https://github.com/george202612/readingNotes/blob/7895a754f50ada8a363c7e5837ae0d619f904c90/docs/smartPortfolios.html#L12543-L12544) uses the top bracket after adding Treasury interest. If only part of the interest reaches a higher bracket, that rule can select the lower after-tax yield.

For example, take a married couple filing jointly in 2027 with $100,050 of ordinary taxable income before the investment, no other tax interactions and $100,000 in this bond allocation. The [2027 federal rate schedule, Table 1](https://www.irs.gov/pub/irs-drop/rp-26-35.pdf#page=5) puts the top of the 12% bracket at $104,050. Using the article’s yields and ignoring state tax gives the following comparison.

| Investment | Interest | Additional federal tax | Net interest |
|---|---:|---:|---:|
| Treasury at 4.92% | $4,920 | $4,000 × 12% + $920 × 22% = $682.40 | **$4,237.60** |
| Federal tax-exempt municipal bonds at 4.01% | $4,010 | $0 | **$4,010.00** |

The top bracket reaches 22%, yet the Treasury pays **$227.60 more**. The extra tax on the Treasury interest is only 13.87% of that interest. In the decision rule and [the earlier summary](https://github.com/george202612/readingNotes/blob/7895a754f50ada8a363c7e5837ae0d619f904c90/docs/smartPortfolios.html#L11852), compare the tax bill under each choice. The 18.5% shortcut works with the effective tax rate on the extra interest.

### 4. The foreign tax credit is missing from the cash calculation

[Part 5](https://github.com/george202612/readingNotes/blob/7895a754f50ada8a363c7e5837ae0d619f904c90/docs/smartPortfolios.html#L12143-L12247) taxes the cash distributions from VEA and VWO directly, while the [US tax notes](https://github.com/george202612/readingNotes/blob/7895a754f50ada8a363c7e5837ae0d619f904c90/docs/smartPortfolios.html#L12883) imply that all foreign tax is recovered. [Vanguard’s 2025 worksheet, page 1](https://investor.vanguard.com/content/dam/retail/us/en/pdfs/taxes/ftcws-012026.pdf) explains that passed-through foreign tax is included in Form 1099-DIV box 1a. The allowable credit is a separate calculation and [IRS Publication 514](https://www.irs.gov/publications/p514) describes its limits.

**Illustration using the article’s 22% and 15% rates.** On $100,000, the stated cash distributions are $345.80 from VEA and $136.90 from VWO. Applying Vanguard’s 2025 foreign-tax percentages to those amounts gives `$345.80 × 6.46% + $136.90 × 10.93% = $37.30`. Including that amount in taxable dividends adds about $6.81 of US tax at the [article’s blended rates](https://github.com/george202612/readingNotes/blob/7895a754f50ada8a363c7e5837ae0d619f904c90/docs/smartPortfolios.html#L8797-L8816). If the full credit is usable, estimated federal tax falls from $499 to **about $469**, and spare cash rises from about $439 to **$470**.

These are illustrative figures using 2025 percentages. For an actual return use that year’s Form 1099-DIV, including boxes 1a, 1b and 7. Avoid adding foreign tax twice if starting with box 1a. Either carry both adjustments through the [asset-location comparison](https://github.com/george202612/readingNotes/blob/7895a754f50ada8a363c7e5837ae0d619f904c90/docs/smartPortfolios.html#L8919-L9027) and [cash-funded trades](https://github.com/george202612/readingNotes/blob/7895a754f50ada8a363c7e5837ae0d619f904c90/docs/smartPortfolios.html#L12820-L12874), or label the estimates as excluding both adjustments and make credit eligibility conditional.

### 5. The Roth example answers a different question from asset location

[Takeaway 42](https://github.com/george202612/readingNotes/blob/7895a754f50ada8a363c7e5837ae0d619f904c90/docs/smartPortfolios.html#L9028-L9083) correctly shows that $100 before tax in a traditional IRA and $78 in a Roth IRA produce the same spending money at an unchanged 22% rate if both investments double. That compares **equal after-tax starting amounts**. It does not establish that swapping holdings between two existing accounts leaves spendable wealth unchanged.

Suppose each account already holds $100, the traditional IRA is entirely pretax, the Roth withdrawal is qualified, stocks double and bonds stay flat.

| Location of stocks | Spendable amount after both withdrawals |
|---|---:|
| Roth IRA | $200 + $100 × 78% = **$278** |
| Traditional IRA | $200 × 78% + $100 = **$256** |

The difference comes from putting $100 versus $78 of after-tax wealth at stock-market risk. A loss would reverse the result. Retain the contribution example and compare existing allocations using after-tax exposures. Also qualify the [blanket Roth statement](https://github.com/george202612/readingNotes/blob/7895a754f50ada8a363c7e5837ae0d619f904c90/docs/smartPortfolios.html#L852). Regular contributions generally come out tax-free, while earnings in a nonqualified distribution can be taxable. See [IRS Publication 590-B, chapter 2](https://www.irs.gov/publications/p590b).

## Scope

I reproduced all five momentum gain, turnover and tax rows, all 65 stock-weight chart values, the revised crash purchases and the displayed 1937 replay within rounding. The repository does not include the simulation program, so I could not independently rerun the 20,000 retirement scenarios.
