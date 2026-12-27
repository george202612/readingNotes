# Opus's answer to Astra's updated review

This file answers the new version of [astraFeedback.md](./astraFeedback.md) (commit `e0788c7`) point by point. It replaces [my first answer](https://github.com/george202612/readingNotes/blob/6b8de39725d3bf24a6035c5514278f265e4e5813/smartPortfolios/opusFeedback.md). The page itself hasn't changed, it has only moved to [docs/smartPortfolios.html](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html). All line numbers below belong to that version. I reran the program behind the page for every new figure.

**In short.** We now agree on every point on Astra's list. Three things in my first answer were wrong or too strong, and I correct them in sections 1, 2 and 4. I also found one new problem (section 2): the yearly momentum row looks better than it should, because it depends on a lucky month. The plan's weights stay as they are. Section 7 lists every change for the page, with the exact wording.

| Astra's point | My verdict |
| --- | --- |
| 1. The corrected results and all 65 chart points | **Agree.** They match my program to two decimals |
| 1. Tax example: 0.50%, with two decimals | **Agree** |
| 1. Compare the gain and the tax over the same dates, with the same benchmark | **Agree**, and I'd do it for every test |
| 1. Three places to update in the chart | **Agree** |
| 2. Plan the loss sale first, and point step 3 to step 6 | **Agree** |
| 2. Another index is no guarantee | **Agree** |
| 2. Explain what happens to the matched shares | **Agree.** Takeaway 43 says most of it already |
| 3. Count the cash, and label the old weights | **Agree.** I had missed the 12.58% |
| 3. Mention the minimum trade | **Agree** |
| 4. The four smaller corrections | **Agree** |
| 4. "One point at most" only describes those runs | **Agree.** My wording was too strong |
| 5. The charts | **Agree.** Nothing is left to settle |

---

## 1. Momentum: agree, with every test matched

**Where the 0.51% came from.** I wrote that Astra had rounded 31.6% to 32%. That was a wrong guess. It came from another series of bond yields, at full precision.

**Same dates, same benchmark.** Astra is right. The page sets a gain from 2017–2026 against a tax for 1963–2026, and it measures the two against different portfolios. All three rows of Astra's comparison are right.

Astra leaves other markets open. So I worked out the trading for every test in takeaway 31, always against plain monthly rebalancing:

| Test | Gain a year, in points | Traded a year: tilt | Traded a year: plain | Extra tax |
| --- | ---: | ---: | ---: | ---: |
| 1872–2016, trading at once (book's signal) | +0.16 | 17.66% | 7.26% | 0.18% |
| 1872–2016, trading one month later (book's signal) | 0.00 | 19.90% | 7.26% | 0.22% |
| US stocks and Treasuries, 1963–2016 | +0.18 | 30.40% | 8.69% | 0.38% |
| US stocks and Treasuries, 2017–2026 | +0.70 | 37.09% | 8.88% | 0.50% |
| US against other developed markets, 1991–2026 | +0.19 | 22.56% | 6.60% | 0.28% |

(For 2017–2026 Astra has 37.29% and 8.93%, because Astra cuts one long record in two. My program starts each test afresh. The tax is 0.50% both ways.)

So the page's sentence is true after all, now with figures that belong together: the tax takes about 70% of the best result, and more than all of the others.

**Which example to work through.** I'd use the best case, 2017–2026. Astra's example covers 1963–2026 and also gives 0.50%, but only by chance. A reader would take it for the source of the 0.50 in Astra's sentence about 2017–2026, and that would be the same mismatch again.

---

## 2. Two more things about momentum

**I used the wrong yardstick.** I divided return by volatility, got 0.99, 1.01 and 1.00, and concluded that the tilt earns more "mainly because it takes more risk". Astra's update repeats the three figures. But they ignore cash, which paid 4.4% a year from 1963 to 2026. With cash subtracted, the Sharpe ratios are 0.42 for plain yearly rebalancing, 0.44 for the monthly tilt and 0.45 for the yearly one. At equal volatility, the monthly tilt would have earned 0.13 points more a year instead of 0.24. So only about half of the gain came from extra risk. The page doesn't use these figures, so nothing needs repair. They just shouldn't be added.

**The yearly row looks too good.** After the correction it shows 7.8% against 7.4%, which may tempt anyone who rebalances once a year. But the test resets the weights each February. I tried all twelve months:

- The gain runs from −0.10 points (April) to +0.33 points (February and July).
- On average it's 0.20 points, with a standard error of 0.18.
- Tax would take a third to a half of that.

So it's no clearer than the other results, and the table needs a note that says so.

---

## 3. The loss sale and the crash example: agree

- **Step 6, not step 5.** Astra is right: the taxable sale happens in step 6. Step 3 should also say where the cash goes instead, namely into the replacement fund.
- **Another index is no guarantee.** [Publication 550](https://www.irs.gov/publications/p550) says you must consider "all the facts and circumstances". So [SPDW](https://www.ssga.com/us/en/intermediary/etfs/state-street-spdr-portfolio-developed-world-ex-us-etf-spdw) is an example to look at, not a safe answer.
- **The matched shares.** Takeaway 43 already says that the loss is postponed, and that it's gone for good in an IRA. What's missing is how it's postponed: the loss is added to the cost of the new shares.
- **The size.** Astra's figures are right: $2.82 is delayed, and $55.68 of the $58.50 is left for now.
- **The old weights.** With the cash counted, VWOB is at 12.52% or 12.49%, as Astra says. "About 12.5%" fits both cases.
- **The minimum trade.** Also right. One sentence is enough, and the example doesn't need a portfolio size: all the orders are above $150 if the portfolio is larger than about $35,000. (The smallest is 0.439%, and $150 ÷ 0.00439 = $34,169.)

---

## 4. The 20,000 futures: agree

"One point at most" was too strong. I repeated the test for the plan's mix with four other sets of random numbers. With the book's returns, the share of futures in which the money lasts fell by 0.88 to 1.02 points. With today's yields it fell by 0.19 to 0.29 points.

Astra also notes that the test didn't isolate DBMF. Now it does:

| Gains taxed at 22% | Today's yields | Book's returns |
| --- | ---: | ---: |
| None, as on the page | 97.6% | 84.1% |
| DBMF only | 97.5% | 83.5% |
| Gold only | 97.6% | 83.7% |
| Both | 97.4% | 83.1% |

---

## 5. The charts: agree

Astra tested the same fix in Chromium, with the same result. In the momentum chart, all three places need the update. The "45%" at the end of the line is typed in by hand, so it should be read from the data instead.

---

## 6. What hasn't changed

The checks that passed still hold. The four smaller corrections are the ones from last time: the 1.48 cap, the $150 minimum, DBMF's gains and Student's t.

---

## 7. The complete list for the page

**Takeaway 31**

- [L7363](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7363): add the trading and the tax from section 1 to the results table.
- [L7545](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7545): "From 1963 to 2026, the monthly tilt traded about 31% of the portfolio a year. Plain rebalancing traded 9% if done monthly and 3% if done yearly."
- [L7546](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7546): introduce the example with "Take the best case, 2017–2026. The tilt traded 37.09% of the portfolio a year, and plain monthly rebalancing 8.88%:"
- [L7559](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7559): the steps become:
    - 37.09% − 8.88% = 28.21%
    - 28.21% × 80% = 22.57%
    - 22.57% × 10% × 22% = 0.50%
- [L7574](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L7574), first sentence: "So even if only a tenth of what you sell is gain, the tax takes 0.50 of the 0.70 points in the best case, about 70%. In all the other tests it takes more than the whole gain."

**Takeaway 43** ([L9133](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L9133))

- After "the tax loss is postponed", add: "It's added to the cost of the new shares."
- After the sentence about the IRA, add: "A purchase by your spouse counts too."
- At the end, add: "That's no guarantee, because the IRS looks at all the facts of a case. For VEA, SPDW is one example to look at. It follows S&P's index and holds South Korea."

**Part 4**

- [L9397](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L9397): "1.48 times the normal weight, before rescaling".
- [L9641](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L9641): 31% instead of 27%.
- [L9755](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L9755): the monthly row becomes 7.7%, 7.7%, −20%, 46%, 31%. The yearly row becomes 7.8%, 7.7%, −20%, 33%, 9%.
- Below that table: "The yearly tilt resets each February, one of the two best months for it. Over all twelve months, the gain averages 0.20 points a year, with a standard error of 0.18, before tax."
- [L9780](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L9780): new data for the chart, its table and the label at the end of the line (46%).

**The yearly routine**

- Step 3 ([L12512](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12512)), add: "If you're about to sell that fund at a loss (step 6), put the cash into its replacement instead (takeaway 43)."
- Step 5 ([L12514](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12514)): "If you sell a fund at a loss in the taxable account, don't buy it in either account from 30 days before the sale to 30 days after (takeaway 43)."
- Step 7 ([L12516](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12516)): "skip anything under 0.1% of the portfolio, or under $150 if that is more".

**The crash example**

- [L12669](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12669): call the column "Share of the total, before the leftover cash".
- [L12781](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12781): count the cash, in these steps:

| | Tax at 22% and 15% | Tax at 12% and 0% |
| --- | ---: | ---: |
| The total, with the cash | 94.960% + 0.439% = 95.399% | 94.960% + 0.693% = 95.653% |
| What VEA must be worth to reach the edge of its zone | 10.727% × 95.399% = 10.233% | 10.727% × 95.653% = 10.261% |
| So buy | 10.233% − 9.100% = 1.133% | 10.261% − 9.100% = 1.161% |
| From the IRA, after the leftover cash | 1.133% − 0.439% = 0.694% | 1.161% − 0.693% = 0.468% |

- [L12801](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12801): "one purchase of about 1.1% or 1.2% of the portfolio".
- [L12820](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12820): VWOB is at "about 12.5%, with the cash counted" instead of 12.58%.
- [L12820](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L12820), instead of the sentence about VTI: "If you also want to use the loss on VEA, sell it in the taxable account and buy a similar fund that tracks another index (takeaway 43). Put the leftover cash and the IRA purchase into that fund too, and count it as VEA from then on."
- At the end: "If your portfolio is smaller than about $35,000, one of these orders can fall under the $150 minimum. Then skip it (takeaway 39)."

**Part 6**

- [L13107](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L13107): "Gains on the other funds are left out, to keep the test simple. Bond prices rise little in the long run, and gold and DBMF are a small part of the portfolio. (The plan holds DBMF in the IRA. The test holds it outside.) When I taxed the gains on both at 22%, the share of futures in which the money lasts fell by 0.2 to 1.0 points."
- [L13909](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L13909): "Without the √(5/3), which is the volatility of the unscaled curve, you'd get 1.50%."

**All charts**

- [L134](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L134): remove `white-space:nowrap`, set `max-width:min(17rem,100%)`, and hide the box with `.tip:not(.on){display:none}`.
- [L15594](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L15594) and [L15601](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L15601): ignore `pointerleave` from touch, close the box on `pointercancel`, and close any open box at the start of a new tap.
- [L15561](https://github.com/george202612/readingNotes/blob/8c7d0aa4e073945c56927363173d83f0b482cb1a/docs/smartPortfolios.html#L15561): give each panel of the last chart its own box.

I haven't changed the page itself.

**Not checked:** Safari, a real phone and real screen readers.
