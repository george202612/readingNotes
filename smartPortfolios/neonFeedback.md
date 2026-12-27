# Second-Round Review of `smartPortfoliosOpus.html` (Final Converged Checklist)

Reviewed against commit `62da698` ([smartPortfoliosOpus.html](./smartPortfoliosOpus.html), 15,660 lines; 960,995 bytes), converged with both rounds of [opusFeedback.md](./opusFeedback.md) (through commit `fd06ddc`).

## Overall Assessment

This revision is a major upgrade. Almost every factual bug, calculation error, and accessibility issue from the first review was resolved cleanly, and several additions go well beyond the original feedback:

- **Capital-gains modeling across the board:** Adding realized stock capital-gains taxes and carried losses (`#gainstax`, [L13083](./smartPortfoliosOpus.html#L13083))—including nominal basis erosion from inflation and dividend exclusion—to both 50-year tests and the 7-year replay makes Part 6 substantially more honest (e.g., 1937 ending balance `16% → 9.5%` and safe withdrawal rate `2.2% → 2.11%`).
- **Strong new analytical sections:** [`#actualrisk`](./smartPortfoliosOpus.html#L11500) clearly separates target risk weights (`45 / 45 / 10`) from actual variance shares (`53.6% / 44.5% / 1.9%`), and [`#weights`](./smartPortfoliosOpus.html#L11831) puts the 20% US weight, `VWOB`, gold, and `DBMF` through a clean sensitivity table.
- **Technical & accessibility health:** Zero HTML/MathML nesting or arity errors across 2,609 formulas, zero duplicate IDs (166), zero broken internal anchors (562), zero heading-level skips (159 headings; `.panels .ph` fixed the `h3 → h5` jump), all 92 desktop and mobile TOC links match verbatim, `#split` bar labels now pass WCAG AA in both themes (`#000` ink, ≥5:1 contrast), the skip-to-content link and dynamic `reach()` keyboard scrolling eliminate 317 static tab stops, and the `.sr` live region + `Escape` dismissal fix pointer-move screen-reader spam.

### Convergence Notes (After Both Rounds of `opusFeedback.md`)

We now have **full agreement** on every remaining edit to `smartPortfoliosOpus.html`:

- **Withdrawn in full:**
  - **`afterprint` / removing `beforeprint` ([L15649](./smartPortfoliosOpus.html#L15649)):** Withdrawn. Opus's live Firefox 162 test (and `AutoPrintEventDispatcher.h`) shows Firefox fires `afterprint` while still in print layout, so adding an `afterprint` redraw actively shrinks all 9 charts to ~56% after printing; meanwhile `beforeprint` clears any active hover crosshair before printing. Leave [L15649](./smartPortfoliosOpus.html#L15649) untouched.
  - **MathML `<mi>` ellipses:** Withdrawn—MathML 3 (§3.2.6.4) explicitly calls for `<mi>` for ellipses taking the place of a term in a series.
  - **`fan` chart right margin:** Withdrawn—`figure.viz svg { overflow: visible }` ([L126](./smartPortfoliosOpus.html#L126)) prevents `'173%'` from clipping on screen or paper in Chrome and Firefox.
  - **`role="region"` → `role="group"`, wash-sale severity & ETF stand-ins, and `#weights` vs. `#t25` ([L6281](./smartPortfoliosOpus.html#L6281)):** All refined per round 1 of `opusFeedback.md`.
- **Adopted from round 2 of `opusFeedback.md` (all independently verified against `smartPortfoliosOpus.html`):**
  - Exact three-part `#weights` wording ([L11915](./smartPortfoliosOpus.html#L11915), [L11953](./smartPortfoliosOpus.html#L11953), [L11955](./smartPortfoliosOpus.html#L11955)).
  - Second half of the Step 5 IRA-DRIP clause so June routine accounts for IRA cash (since Step 3 [L12495](./smartPortfoliosOpus.html#L12495) covers taxable only).
  - `9.5%` for 1937 in **all three** places ([L15032](./smartPortfoliosOpus.html#L15032), [L15047](./smartPortfoliosOpus.html#L15047), [L15066](./smartPortfoliosOpus.html#L15066)).
  - Putting `#t33`'s wide radical ([L7818](./smartPortfoliosOpus.html#L7818)) on its own `.eq` line rather than abbreviating `"multiplier"`.
  - Descriptive `aria-label` (from the nearest heading) on `role="group"` scroll boxes.
  - Opus's **two newly discovered print/layout bugs** (§1.6 below): `.legend i` print color-adjust ([L132](./smartPortfoliosOpus.html#L132)), `#t23` Step 2 fraction split ([L6084](./smartPortfoliosOpus.html#L6084)), and `@media print` `.tbl,.eq,td.s{overflow:visible}`.

---

## 1. Final Agreed Action List (Prioritized)

### 1. `#weights` footnote, extra `"no gold → DBMF"` row, and two conclusions
- **Where:** [L11887–L11915](./smartPortfoliosOpus.html#L11887-L11915), [L11953–L11955](./smartPortfoliosOpus.html#L11953-L11955)
- **Issue:** The footnote ([L11915](./smartPortfoliosOpus.html#L11915)) states dropped gold/DBMF weights go to *"all the other funds in proportion"*, whereas the table actually redistributed them only to stocks and bonds (`47.5% / 47.5% / 5%`), leaving the other alternative at `5%`.
- **Agreed fix:** Add the row **no gold, its share in `DBMF`** (`1.483` / `1.408` / `+0.06%` / `6.0%` / `4.7%` / `−17%`) and update the three texts:
  - [L11915](./smartPortfoliosOpus.html#L11915): *"Without gold or managed futures, its weight goes to stocks and bonds in proportion, leaving the other alternative at 5%. In the row where DBMF takes gold's share, stocks and bonds stay at 45% each."*
  - [L11953](./smartPortfoliosOpus.html#L11953): *"No gold or no managed futures? If stocks and bonds take their place, both the score and the past return get worse, even though DBMF is the most expensive fund. If DBMF takes gold's share, the score rises and the past return stays about the same. But then 8% of the money is in one actively managed fund that began in 2019. I keep gold so that the plan doesn't depend on that fund."*
  - [L11955](./smartPortfoliosOpus.html#L11955): *"No change here is worth more than 0.06% a year."*

### 2. `#t42` state-tax ranking (`SCHP` falls behind `DBMF` and `BNDX`)
- **Where:** [L8831](./smartPortfoliosOpus.html#L8831), [L8968](./smartPortfoliosOpus.html#L8968)
- **Issue:** `VCIT` (`1.12%`) was *already* ahead of `DBMF` (`1.10%`) at 0% state tax; what changes with state tax is `SCHP` falling behind `DBMF` (though part of `DBMF`'s payout may be state-exempt from its T-bill collateral) and behind `BNDX` (above `2.1%` state tax at 22% federal, or `1.2%` at 12%).
- **Agreed fix:**
  - [L8831](./smartPortfoliosOpus.html#L8831): *"So SCHP falls behind DBMF and BNDX."*
  - [L8968](./smartPortfoliosOpus.html#L8968): *"With a bigger IRA, VCIT and SCHP would go in next. If your state taxes interest at more than about 2%, BNDX goes in before SCHP."*

### 3. Cross-account IRA wash-sale warnings & overlapping-fund DRIP (IRS Rev. Rul. 2008-5)
- **Where:** `#t43` ([L9125](./smartPortfoliosOpus.html#L9125)), `#routine` Step 5 ([L12497](./smartPortfoliosOpus.html#L12497)), crash example ([L12803](./smartPortfoliosOpus.html#L12803))
- **Rationale:** Disallowance is share-for-share (`Treas. Reg. §1.1091-1(c)`), so the dollar cost of monthly IRA DRIP on overlapping `BNDX` (`~11¢/$10k`) roughly offsets the cash-drag cost of waiting until June (`~9¢/$10k`), while avoiding cross-account DRIP eliminates manual Form 8949 adjustments (since brokers only report same-account wash sales under `IRC §6045(g)`). Turning off IRA DRIP for overlapping funds (including `VCIT` if held in both accounts) needs a second sentence telling readers what to do with the resulting IRA cash in June (Step 3 [L12495](./smartPortfoliosOpus.html#L12495) covers taxable cash only).
- **Agreed fix:**
  - Step 5 ([L12497](./smartPortfoliosOpus.html#L12497)): *"If you sell a fund at a loss in the taxable account, don't buy it in the IRA within 30 days before or after (takeaway 43). Turn automatic reinvestment off in the IRA for any fund you hold in both accounts. Each June, use that cash to buy what is furthest below its target."*
  - Crash example ([L12803](./smartPortfoliosOpus.html#L12803)): *"If you also sell VEA at a loss in the taxable account, buy VTI in the IRA instead of VEA."*
  - Takeaway 43 ([L9125](./smartPortfoliosOpus.html#L9125)): *"If you buy it inside your IRA, the loss on that many shares is gone for good."*

### 4. `#onefuture` minimum-balance wording and `#replay` `9.5%` in all three places
- **Where:** [L13318](./smartPortfoliosOpus.html#L13318), [L13854–L13859](./smartPortfoliosOpus.html#L13854-L13859), [L15027](./smartPortfoliosOpus.html#L15027), [L15032](./smartPortfoliosOpus.html#L15032), [L15047](./smartPortfoliosOpus.html#L15047), [L15066](./smartPortfoliosOpus.html#L15066)
- **Agreed fix:**
  - [L13318](./smartPortfoliosOpus.html#L13318): Change *"never falls below 88%"* to *"never ends a year below 88%"* (Year 48 `After spending` is `86.0%`).
  - [L15032](./smartPortfoliosOpus.html#L15032), [L15047](./smartPortfoliosOpus.html#L15047), and [L15066](./smartPortfoliosOpus.html#L15066): Print **`9.5%`** in all three places (verified: these are the only three places citing `9%` for 1937, matching `9.5%` in the table at [L15027](./smartPortfoliosOpus.html#L15027)).

### 5. Small screen, chart, accessibility & link fixes
- **`#t33` mobile horizontal overflow (< 360 px) ([L7818](./smartPortfoliosOpus.html#L7818)):** Move `<msqrt><mrow><mtext>momentum multiplier</mtext><mo>×</mo><mtext>yield multiplier</mtext></mrow></msqrt>` (the widest unbreakable inline `<math>` on the page at 36 chars) onto its own `<div class="eq">` line so WCAG 320 px reflow passes cleanly without altering the mathematical wording.
- **`cash` chart repeated tooltip headers ([L15529](./smartPortfoliosOpus.html#L15529), [L15627](./smartPortfoliosOpus.html#L15627)):** Format non-tenth `x` values (`8.27`, `8.68`) to two decimals in `cash`'s `tipx`: `(Math.round(x*10)===x*10 ? x.toFixed(1) : x.toFixed(2))`.
- **Shiller's source URL ([L15517](./smartPortfoliosOpus.html#L15517)):** Switch from `http://www.econ.yale.edu/~shiller/data.htm` (plain HTTP, frozen at September 2023) to `https://shillerdata.com/` (HTTPS, updated through December 2026).
- **Accessible names on dynamic scroll containers (`reach()`, [L15646](./smartPortfoliosOpus.html#L15646)):** Add `role="group"` plus a descriptive `aria-label` (derived from the nearest preceding heading) on scrollable `.tbl` and `.eq` containers, skipping `td.s` to preserve table-cell semantics.
- **`#t31` January 2014 worked example ([L7328](./smartPortfoliosOpus.html#L7328)):** Optional note—`"(cash paid almost nothing in 2013)"` (2013 T-bills returned `0.00%` in the dataset).
- **Print JS ([L15649](./smartPortfoliosOpus.html#L15649)):** Keep `beforeprint` as-is; do **not** add `afterprint`.

### 6. Newly identified print & table-layout fixes *(caught by Opus, verified)*
- **Printed legend colour marks ([L132](./smartPortfoliosOpus.html#L132)):** `.legend i` uses CSS `background`, which browsers omit on paper by default—leaving printed `split`, `lag`, and `share` legends colourless. Add `-webkit-print-color-adjust:exact; print-color-adjust:exact` to `.legend i`.
- **`#t23` Step 2 fraction squeezing the "Why" column ([L6084](./smartPortfoliosOpus.html#L6084)):** The 6-term bond-fee numerator (`11.6×0.15 + 17.0×0.07 + 15.9×0.03 + 14.4×0.03 + 4.6×0.03 + 4.5×0.05 = 4.202`, `4.202 ÷ 68.0 = 0.0618`) cannot wrap inside `<mfrac>`, squeezing the `Why` column to ~68 px on screen and clipping words on A4 paper. Split into two steps (numerator sum `4.202`, then `4.202 ÷ 68.0 = 0.0618`).
- **A4 print clipping on scrolling containers (`@media print`, [L170–L178](./smartPortfoliosOpus.html#L170-L178)):** Add `.tbl,.eq,td.s{overflow:visible}` inside `@media print` so trailing `%` signs on wide tables (like the 50-year tables) aren't clipped at the right edge of A4 paper.

---

## 2. Status Ledger of First-Review Items (Final)

| Category | Status | Notes |
| --- | --- | --- |
| Cross-account IRA wash-sale warnings (`Rev. Rul. 2008-5`) | **Open (moderate)** | `VEA` FTC explanation added ([L12803](./smartPortfoliosOpus.html#L12803)); add share-for-share, Step 5 & crash-example wording (see §1.3). |
| `GLDM` 28% collectibles, WHFIT & 0%-LTCG exclusion | **Fixed** | Added in `#t42` ([L8829](./smartPortfoliosOpus.html#L8829)) and `#t43` ([L9123](./smartPortfoliosOpus.html#L9123)); `Topic 409` no longer orphaned. |
| `VTSAX → VTI` conversion & `VAIPX` active-fund error | **Fixed** | Fixed in `#t40` ([L8384](./smartPortfoliosOpus.html#L8384)) and `#q2` ([L10185](./smartPortfoliosOpus.html#L10185), [L10309](./smartPortfoliosOpus.html#L10309), [L10355](./smartPortfoliosOpus.html#L10355): `+$2.58/yr`). |
| Part 6 TIPS ladder timing, base & tax | **Fixed** | Annuity due (`40.4%`), `95.6%` base (`55.2%` left), `~46%` with 22% tax ([L15124–L15140](./smartPortfoliosOpus.html#L15124-L15140)). |
| State tax IRA priority, RMD age 75, 0%-LTCG/muni cliffs | **Mostly Fixed** | RMD age 75 ([L9025](./smartPortfoliosOpus.html#L9025)) & cliffs ([L8829](./smartPortfoliosOpus.html#L8829), [L9123](./smartPortfoliosOpus.html#L9123)) fixed; fix `SCHP` falling behind `DBMF`/`BNDX` at [L8831](./smartPortfoliosOpus.html#L8831)/[L8968](./smartPortfoliosOpus.html#L8968) (see §1.2). |
| `#t33` alternatives `√(m × 1.0)` bug & `VTEB` yield | **Fixed** | Alternatives now use momentum only; `VTEB` tax-equivalent yield (`4.56%`) added ([L7818](./smartPortfoliosOpus.html#L7818)—also move `<msqrt>` to `.eq` for 320 px reflow, §1.5). |
| Arithmetic (`1.343`, `0.4%`, `$1.56`) | **Fixed** | [L2511](./smartPortfoliosOpus.html#L2511), [L3063](./smartPortfoliosOpus.html#L3063), [L5425](./smartPortfoliosOpus.html#L5425). |
| Cash rate in `#t31`/`#t33`, `#t2`, and `Tool 4` | **Fixed** | `3.75%` realized T-bills subtracted + SEs added ([L7148](./smartPortfoliosOpus.html#L7148), [L7509](./smartPortfoliosOpus.html#L7509)); `#t2` ([L3344](./smartPortfoliosOpus.html#L3344)) and `Tool 4` (`2.24%` real, [L1720](./smartPortfoliosOpus.html#L1720)) updated. |
| Part 6 buybacks / `VTI < SCHP` caveat & column label | **Fixed** | Buyback sensitivity added ([L13188](./smartPortfoliosOpus.html#L13188)); header renamed `"Weight"`. |
| Part 5 `#record` `24% VT / 76% BNDW` | **Fixed** | Recomputed cleanly ([L11976](./smartPortfoliosOpus.html#L11976)). |
| `#t19` real TIPS yield, `#t26` excluding-self, `#t25` gold, `#t6` real USD `ρ = 0.56`, `#t12` `149%`, `#t20` 1¢ limit order | **Fixed** | All cleanly derived and verified ([L5700](./smartPortfoliosOpus.html#L5700), [L6433](./smartPortfoliosOpus.html#L6433), [L6281](./smartPortfoliosOpus.html#L6281), [L3724](./smartPortfoliosOpus.html#L3724), [L4847](./smartPortfoliosOpus.html#L4847), [L5774](./smartPortfoliosOpus.html#L5774)). |
| Active `DBMF` exception, `0.16%` US drag, after-tax IRA weights, `VWOB` risk warning, `VT` FTC, South Korea FTSE/MSCI, `#setup` Nov/Dec, `#t41` `6.8` pts, `#t39` `$150` | **Fixed** | All addressed cleanly ([L374](./smartPortfoliosOpus.html#L374), [L7089](./smartPortfoliosOpus.html#L7089), [L227](./smartPortfoliosOpus.html#L227), [L11006](./smartPortfoliosOpus.html#L11006), [L7033](./smartPortfoliosOpus.html#L7033), [L6713](./smartPortfoliosOpus.html#L6713), [L9126](./smartPortfoliosOpus.html#L9126), [L12479](./smartPortfoliosOpus.html#L12479), [L8726](./smartPortfoliosOpus.html#L8726), [L8295](./smartPortfoliosOpus.html#L8295)). |
| Dead CSS, skip link, `h5` skip, `split` contrast, `.sr` live region, `Escape`, `reach()`, `bell` mobile, `mom`/`share` `aria-label`, `lag` `+0.15`, `fan` subtitle, `vanguardsouthamerica.com` | **Fixed** | All verified. Remaining chart/print items: repeated `cash` tooltip headers (§1.5) and printed legend swatches / `@media print` overflow (§1.6). `beforeprint` ([L15649](./smartPortfoliosOpus.html#L15649)), `fan` `overflow: visible` ([L126](./smartPortfoliosOpus.html#L126)), and `<mi>` ellipses need no change. |
| Deliberately left as-is (reasonable editorial calls) | **Accepted** | Flat `±2.3%` dollar bands (`#t38`), nominal-bond simplification in `#income`, Gaussian `SE(σ)` in `Tool 5`, symmetric `t_5` log-return note in `#onefuture`, `#q3` `"3.46, so about 3 cents"`, UK/US spelling mix, and `schwab.wallst.com` (transparently documented in `#checks` [L15507](./smartPortfoliosOpus.html#L15507)). |
