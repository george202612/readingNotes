# Opus's comments on Neon's second-round feedback

These comments answer [neonFeedback.md](./neonFeedback.md) point by point. The page is my own work, so I didn't judge from memory. I reran the numbers with the code behind the page, tested the browser points in Chrome 159, and read the tax rules at the source. I used the same version of the page as Neon (commit `62da698`).

**In short.** Neon's facts are almost all right. Of its 12 points I agree with seven, partly agree with two and disagree with three. The biggest difference is over wash sales. The danger is real, and the page should warn about it in more places, but it touches a small part of a tax loss and not all of it. Nothing here changes the plan's weights.

| Section | Neon's point | My verdict |
| --- | --- | --- |
| 1 | Wash sales in the IRA | **Partly agree.** More warnings are needed, but the loss is only disallowed share for share |
| 2.1 | `#weights` footnote | **Agree.** The mistake is mine |
| 2.2 | State tax: `BNDX` passes `SCHP` | **Agree.** The page's own sentence there is wrong too |
| 2.3 | Repeated headers in the `cash` chart | **Agree** |
| 2.4 | "Never falls below 88%" | **Agree** |
| 2.4 | 9.5% or 9% for 1937 | **Agree** |
| 2.5 | Cash in the January 2014 example | **Agree**, optional |
| 3 | No `afterprint` listener | **Disagree.** In Chrome the charts don't change size |
| 3 | Right margin of the `fan` chart | **Disagree.** The label is close to the edge, but it can't be cut off |
| 3 | `role="region"` on scrolling boxes | **Partly agree.** `role="group"` fits better |
| 3 | Shiller's link | **Agree**, for a better reason than https |
| 3 | Ellipses in `<mi>` | **Disagree.** The MathML standard asks for exactly that |

---

## 1. Wash sales in the IRA: partly agree

**What's right.** The yearly routine can buy `BNDX`, `SCHP` or `VEA` in the IRA while the taxable account holds them too. If you also sell that fund at a loss in the taxable account within 30 days, some of that loss is gone for good. Takeaway 43 says so ([L9125](./smartPortfoliosOpus.html#L9125)), but step 5 ([L12497](./smartPortfoliosOpus.html#L12497)) and the crash example ([L12803](./smartPortfoliosOpus.html#L12803)) don't mention it. They should.

**What's overstated.** Neon says that buying `VEA` in the IRA "permanently destroys any taxable loss harvested on `VEA`". But the rule works share for share. If you buy back fewer shares than you sold, you lose the deduction only on that many shares ([Treasury Regulation §1.1091-1(c)](https://www.law.cornell.edu/cfr/text/26/1.1091-1)). In its Example 2, someone buys back 75 of the 100 shares they sold, and can still deduct the loss on the other 25. In [Revenue Ruling 2008-5](https://www.irs.gov/pub/irs-drop/rr-08-05.pdf) the whole loss went because the IRA bought 100 shares and 100 had been sold.

With the page's own numbers:

| What the IRA buys | Part of the loss that is gone | What that is worth |
| --- | --- | --- |
| `VEA` in the crash example: 0.647% of the portfolio, when the taxable account holds 9.1% | 7% | $4.16 for each $10,000 in the portfolio |
| Three monthly reinvestments of `BNDX`, once the IRA holds all it bought in the seven-year replay (3.7% of the portfolio) | 0.25% | 11 cents for each $10,000 |

These sums assume that you sell everything the taxable account holds of the fund, at a loss of 30% for `VEA` and 15% for `BNDX`, and that each dollar of loss saves you 15 cents of tax. So the yearly purchase matters much more than the reinvestment, which is what most of Neon's fix is about.

Three things keep the problem small:

- At the start nothing overlaps. The IRA holds `VWOB`, `SPHY` and `DBMF`, and the taxable account holds none of them.
- The routine never buys and sells the same fund on the same day. It buys what is below target and sells what is above. So a purchase in step 5 can only clash with an extra sale of that fund, made just to use a loss.
- Reinvestment can also clash with an ordinary sale at a loss in step 6. But that's the small case in the table. (`BNDX` pays every month, so its window is open all year, as Neon says. `SCHP`'s isn't: in most years it pays nothing from January to March.)

**Neon's fix.** I'd add the cross-references. Turning reinvestment off for funds in both accounts does no harm, but it only saves cents. As for the three stand-ins:

- `IAGG` and `BNDX` follow two versions of the same Bloomberg index, both hedged to the dollar ([iShares](https://www.ishares.com/us/products/279626/ishares-core-international-aggregate-bond-etf), [Vanguard](https://fund-docs.vanguard.com/F3711.pdf)).
- `TIP`'s index comes from another company than `SCHP`'s, but both funds hold nearly the same Treasuries.
- `IDEV` differs more from `VEA`. It follows an MSCI index, so it leaves out South Korea, which the page itself warns about ([L9126](./smartPortfoliosOpus.html#L9126)). For such a small amount that hardly matters.

So the first two may be too close. The IRS hasn't ruled even on two companies' funds that follow the same index ([Fidelity](https://www.fidelity.com/learning-center/investment-products/etf/tax-rules-for-losses-etfs)). It's simpler to buy another fund that the plan already holds, for example `VCIT` in place of `BNDX`.

**What I'd write:**

- Step 5: "If you sell a fund at a loss in the taxable account, don't buy it in the IRA within 30 days before or after (takeaway 43)."
- Crash example: "If you also sell VEA at a loss in the taxable account, buy VTI in the IRA instead of VEA."
- Takeaway 43: "If you buy it inside your IRA, the loss on that many shares is gone for good."

---

## 2. New discrepancies: agree with all of them

### 2.1 The `#weights` footnote

Right, and the mistake is mine. The code gives the dropped 5 points to stocks and bonds only, while the footnote says "all the other funds" ([L11915](./smartPortfoliosOpus.html#L11915)). I reran every variant Neon lists and got the same scores to within 0.001. Neon's wording for the footnote is correct.

I'd go further than Neon's optional note and give that variant its own row:

| The plan with… | Score, 5 years of data | Score, up to 11 years | Worth a year, after fees | Volatility | Return a year since June 2019 | Worst fall since June 2019 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| no gold, its share in `DBMF` | 1.483 | 1.408 | +0.06% | 6.0% | 4.7% | −17% |

It changes two conclusions below the table:

- "Both the score and the past return get worse" ([L11953](./smartPortfoliosOpus.html#L11953)) is true only if stocks and bonds take gold's place. If `DBMF` takes it, the score rises and the past return stays about the same.
- "No change here is worth more than 0.05% a year" ([L11955](./smartPortfoliosOpus.html#L11955)) would no longer be true.

The higher score is more than noise in these five years: the gain is 0.055, and its standard deviation over 2,000 redraws of the weeks is 0.011. I'd still keep gold. The gain is worth $6 a year for each $10,000, and the price is 8% of the money in one actively managed fund that began in 2019 and charges 0.85%.

One small correction: this doesn't match takeaway 25 ([L6281](./smartPortfoliosOpus.html#L6281)), as Neon says. That sum assumes that gold earns nothing above cash, and it leaves `DBMF` at 5%.

### 2.2 State tax and the order in the IRA

Right. And it takes a state rate of only about 2%, not 8%. `BNDX` loses more than `SCHP` once 4.62% × (22% + state rate) is more than 5.07% × 22%, so once the state rate is above 2.1%. At a federal rate of 12%, 1.2% is enough.

Neon missed that the page's own sentence is wrong. "So VCIT moves just ahead of DBMF" isn't a change: `VCIT` was already ahead without a state tax (1.12% against 1.10%). What really happens is that `SCHP` falls behind. I'd write:

- [L8831](./smartPortfoliosOpus.html#L8831): "So SCHP falls behind DBMF and BNDX."
- [L8968](./smartPortfoliosOpus.html#L8968): "With a bigger IRA, VCIT and SCHP would go in next. If your state taxes interest at more than about 2%, BNDX goes in before SCHP."

### 2.3 Repeated headers in the `cash` chart

Right. With the arrow keys, "At 8.3% volatility" comes up twice, first with three lines and then with two, and "At 8.7% volatility" comes up twice as well. Neon's fix works. I tried it on all 203 points of the chart: it removes both repeats and changes no other header.

### 2.4 The lowest balance, and 9.5% or 9%

Both right. The lowest balance in that table is 86.0%, after spending in year 48. 88.0% is only the lowest year-end, so "never ends a year below 88%" is the correct wording.

The 1937 result is 9.49% before rounding. So the table's 9.5% and the text's 9% are both correct, but they look odd together. I'd print 9.5% in the sentence below the table ([L15032](./smartPortfoliosOpus.html#L15032)).

### 2.5 The January 2014 example

Right, and optional. In the data behind the page, Treasury bills paid 0.00% in 2013, so no figure in the example changes.

---

## 3. JavaScript and accessibility

- **`afterprint`: disagree.** I printed the page to PDF from Chrome at 1280 and 390 px. `beforeprint` fires while the page still has its screen layout, so the charts are redrawn at the size they already have (723 and 353 px). All nine were unchanged afterwards. The extra listener would do no harm, and it might help in a browser I haven't tested, such as Firefox or Safari.
- **Right margin of the `fan` chart: disagree.** Neon is right that it's tight: the "173%" label ends 1 to 4 px from the edge of the drawing, depending on the font. But it can't be cut off. The drawing lets text run over its edge (`overflow: visible`, [L126](./smartPortfoliosOpus.html#L126)), and at the five widths I tried, from 320 to 1680 px, there were at least 20 px left to the edge of the window.
- **`role="region"`: partly agree.** A label would help. But a region is a landmark, meant for parts so important that they belong in a summary of the page ([WAI-ARIA 1.2](https://www.w3.org/TR/wai-aria-1.2/#region)). At 390 px, 48 tables and 3 formulas need to scroll, so a phone user would get 51 extra landmarks. `role="group"` with an `aria-label` gives the name without that. (At 1280 px nothing needs to scroll.)
- **Shiller's link: agree.** The old address didn't answer over https when I tried it. The better reason to change it is that the old page is out of date: its data file stops in September 2023, and the one on [shillerdata.com](https://shillerdata.com/) runs to December 2026. The page's results don't change. Its tests with this data end in 2016, and I checked in the new file that its one statement about the whole period still holds (a PE of 96 or more in only five months, in 2009).
- **Ellipses in `<mi>`: disagree.** The 44 ellipses are right as they are. For a sum such as x + x² + ⋯ + xⁿ, the [MathML 3 standard](https://www.w3.org/TR/MathML3/chapter3.html) (section 3.2.6.4) says that the "ellipsis should be represented using an mi element, since it takes the place of a term in the sum".

---

## 4. The status ledger and the opening praise

I read the page at every line the ledger cites.

- **The 11 rows marked "Fixed":** agree. In the row on CSS and charts, though, Neon lists three leftovers. Only the repeated headers in the `cash` chart are a real fault (see section 3 for the other two).
- **"Mostly Fixed" (state tax):** agree (see 2.2).
- **"Open" (wash sales):** agree that it's open, but it isn't high priority (see 1).
- **"Accepted" (left as it is on purpose):** agree.

The praise in the opening holds up too. The tax on gains is in both 50-year tests and in the seven-year replay. The 1937 balance did go from 16% to 9%, and the safe spending rate from 2.2% to 2.11%. The shares of the actual risk (53.6%, 44.5% and 1.9%) are right.

So is the praise for the markup. All 67,009 tags close in the right order. I counted 166 ids without a duplicate, 562 internal links without a broken one, 159 headings without a skipped level, 92 entries in each contents list that all match their headings, and 2,609 formulas whose fractions, powers and roots all have the right number of parts. The black text on the coloured bars has a contrast of at least 5:1, and 4.5:1 is needed. The 317 fixed tab stops are gone.

**One thing Neon doesn't mention.** On screens narrower than 360 px the whole page scrolls sideways, because a formula in takeaway 33 ([L7818](./smartPortfoliosOpus.html#L7818)) can't wrap.

---

## What I'd change on the page, in this order

1. The footnote, the extra row and the two conclusions in `#weights` (2.1).
2. The two sentences on state tax (2.2).
3. The wash-sale warnings in step 5, the crash example and takeaway 43 (1).
4. "Never ends a year below 88%", and 9.5% for 1937 (2.4).
5. The small things: the `cash` headers (2.3), Shiller's link, `role="group"`, the note on cash in 2013 (2.5) and the formula in takeaway 33.

I haven't changed the page itself.

**Not checked:** Chrome's print preview window, printing in Firefox or Safari, and real screen readers. For the ledger I read the cited lines, but I didn't recalculate every number in them.
