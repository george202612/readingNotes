# Second-Round Review of `smartPortfoliosOpus.html`

Reviewed against commit `62da698` ([smartPortfoliosOpus.html](./smartPortfoliosOpus.html), 15,660 lines; 960,995 bytes).

## Overall Assessment

This revision is a major upgrade. Almost every factual bug, calculation error, and accessibility issue from the first review was resolved cleanly, and several additions go well beyond the original feedback:

- **Capital-gains modeling across the board:** Adding realized stock capital-gains taxes and carried losses (`#gainstax`, [L13083](./smartPortfoliosOpus.html#L13083))—including nominal basis erosion from inflation and dividend exclusion—to both 50-year tests and the 7-year replay makes Part 6 substantially more honest (e.g., 1937 ending balance `16% → 9%` and safe withdrawal rate `2.2% → 2.11%`).
- **Strong new analytical sections:** [`#actualrisk`](./smartPortfoliosOpus.html#L11500) clearly separates target risk weights (`45 / 45 / 10`) from actual variance shares (`53.6% / 44.5% / 1.9%`), and [`#weights`](./smartPortfoliosOpus.html#L11831) puts the 20% US weight, `VWOB`, gold, and `DBMF` through a clean sensitivity table.
- **Technical & accessibility health:** Zero HTML/MathML nesting or arity errors, zero duplicate IDs, zero broken internal anchors, zero heading-level skips (`.panels .ph` fixed the `h3 → h5` jump), all 92 desktop and mobile TOC links match verbatim, `#split` bar labels now pass WCAG AA in both themes (`#000` ink), the skip-to-content link and dynamic `reach()` keyboard scrolling eliminate 317 static tab stops, and the `.sr` live region + `Escape` dismissal fix pointer-move screen-reader spam.

What follows focuses only on **(1) one high-priority real-world tax trap still open**, **(2) new discrepancies introduced in this revision**, and **(3) a short list of small JS/chart/polish bugs**. Deliberate editorial choices that were intentionally left as-is are noted in the status ledger at the end and not re-litigated.

---

## 1. Highest-Priority Remaining Issue

### Permanent IRA wash-sale trap (IRS Rev. Rul. 2008-5)
- **Where:** `#q3` ([L10516](./smartPortfoliosOpus.html#L10516)), `#setup` ([L12480](./smartPortfoliosOpus.html#L12480)), `#routine` ([L12497](./smartPortfoliosOpus.html#L12497), [L12573–L12627](./smartPortfoliosOpus.html#L12573-L12627), [L12803](./smartPortfoliosOpus.html#L12803)) vs. `#t43` ([L9125](./smartPortfoliosOpus.html#L9125))
- **What still breaks:** The added FTC explanation for buying `VEA` in the IRA ([L12803](./smartPortfoliosOpus.html#L12803)) resolves the Foreign Tax Credit contradiction, **but the permanent wash-sale trap remains intact**:
  - `#setup` #2 ([L12480](./smartPortfoliosOpus.html#L12480)) and `#q3` ([L10516](./smartPortfoliosOpus.html#L10516)) turn **automatic dividend reinvestment ON in the IRA**.
  - `#routine` Step 5 ([L12497](./smartPortfoliosOpus.html#L12497)) says *"the IRA can hold any of the 11 funds"*; the 7-year replay buys **`BNDX`** and **`SCHP`** inside the IRA ([L12573–L12627](./smartPortfoliosOpus.html#L12573-L12627)), and the crash example buys **`VEA`** inside the IRA ([L12803](./smartPortfoliosOpus.html#L12803))—all funds simultaneously held in the taxable account.
  - Because `BNDX` and `SCHP` pay **monthly distributions**, turning DRIP on for them in an IRA creates a **continuous 365-day wash-sale window**. Selling `BNDX` or `SCHP` at a loss in the taxable account (Step 6, or `#t43` tax-loss harvesting) triggers **permanent disallowance** of the tax loss under IRS Revenue Ruling 2008-5—the exact rule `#t43` ([L9125](./smartPortfoliosOpus.html#L9125)) warns readers to avoid. Likewise, buying `VEA` inside the IRA during a 30% crash ([L12803](./smartPortfoliosOpus.html#L12803)) permanently destroys any taxable loss harvested on `VEA` within 30 days, and quarterly `VEA` IRA DRIP creates four 61-day blackout windows per year.
- **Minimal fix:** Keep IRA DRIP **on** only for IRA-exclusive funds (`VWOB`, `SPHY`, `DBMF`). For any fund also held in the taxable account (`BNDX`, `SCHP`, `VEA`, etc.), either keep IRA DRIP **off** (or buy a different-index twin inside the IRA, e.g., `IAGG` / `TIP` / `IDEV`), and add a one-line cross-reference to `#t43`'s Rev. Rul. 2008-5 warning at `#routine` Step 5 ([L12497](./smartPortfoliosOpus.html#L12497)) and [L12803](./smartPortfoliosOpus.html#L12803).

---

## 2. New Issues & Subtle Discrepancies Introduced in This Revision

1. **`#weights` footnote disagrees with how `"no gold"` and `"no managed futures"` were actually calculated** — [L11887–L11915](./smartPortfoliosOpus.html#L11887-L11915)
   - The footnote ([L11915](./smartPortfoliosOpus.html#L11915)) states: *"What a fund gives up goes to the other funds of its class. Without gold or managed futures, it goes to **all the other funds** in proportion."*
   - Recomputing from the `#scoreby` 11×11 correlation matrix shows the program actually held the surviving alternative **fixed at 5%** and redistributed the dropped 5% **only to stocks and bonds** (`47.5% / 47.5% / 5%`):
     - **No gold** (to stocks & bonds only, `DBMF = 5%`): score **`1.391`**, worth **`−0.06%`** (matches table). Redistributing to *all 10 other funds* (`DBMF = 5.26%`) gives `1.396` (`−0.05%`). Keeping alternatives at 10% (`DBMF = 10%`) actually *raises* the score to **`1.483`** (`+0.06%/yr` net of DBMF's `0.85%` fee—matching `#t25` [L6281](./smartPortfoliosOpus.html#L6281)).
     - **No managed futures** (to stocks & bonds only, `GLDM = 5%`): score **`1.337`**, worth **`−0.11%`** (matches table). Redistributing to *all 10 other funds* (`GLDM = 5.26%`) gives `1.339`.
   - **Fix:** Update [L11915](./smartPortfoliosOpus.html#L11915) to say *"Without gold or managed futures, its weight goes to stocks and bonds in proportion, leaving the other alternative at 5%."* (Optionally note that putting gold's 5% into `DBMF` instead raises the score to `1.483`, at the price of holding ~8% of the portfolio in a single active fund.)

2. **`#t42` new state-tax paragraph misses `BNDX` jumping ahead of `SCHP`, leaving [L8968](./smartPortfoliosOpus.html#L8968) unqualified** — [L8831](./smartPortfoliosOpus.html#L8831), [L8968](./smartPortfoliosOpus.html#L8968)
   - At an 8% state rate (`30%` combined on non-Treasury interest), [L8831](./smartPortfoliosOpus.html#L8831) calculates: `SPHY 2.26%`, `VWOB 1.87%`, `VCIT 1.52%`, `DBMF 1.50%`, **`BNDX 1.39%`**, and **`SCHP 1.12%`**, then concludes only *"So VCIT moves just ahead of DBMF."*
   - The bigger rank change is **`BNDX` (`1.39%`) jumping well ahead of `SCHP` (`1.12%`)** (`+0.27%` vs. `+0.02%` for `VCIT` over `DBMF`). Meanwhile, [L8968](./smartPortfoliosOpus.html#L8968) still reads *"With a bigger IRA, VCIT and SCHP would go in next"* without noting that with state income tax, `VCIT` and `BNDX` come ahead of `SCHP`.
   - **Fix:** Add *"and BNDX moves well ahead of SCHP"* at [L8831](./smartPortfoliosOpus.html#L8831), and qualify [L8968](./smartPortfoliosOpus.html#L8968) for readers with state income tax.

3. **`cash` chart exact endpoints create duplicate rounded tooltip headers** — [L15529](./smartPortfoliosOpus.html#L15529), [L15627](./smartPortfoliosOpus.html#L15627)
   - Inserting exact endpoints `8.27` (Bonds `1.60%`) and `8.68` (Best mix `2.69%`) into `D.cash.x` alongside `8.3` and `8.7` means `tipx` (`'At '+x.toFixed(1)+'% volatility'`) displays **`"At 8.3% volatility"` twice in a row** (first with 3 series, then with 2) and **`"At 8.7% volatility"` twice in a row** (first with 2 series, then with 1). Stepping with arrow keys or hovering across `8.3%`/`8.7%` makes a series vanish while the header stays identical.
   - **Fix:** Show 2 decimals for non-tenth values in `cash`'s `tipx`: `(Math.round(x*10)===x*10 ? x.toFixed(1) : x.toFixed(2))`.

4. **`#onefuture` minimum-balance sentence still cites Year 47 `End` (`88%`) instead of Year 48 `After spending` (`86.0%`)** — [L13318](./smartPortfoliosOpus.html#L13318), [L13854–L13859](./smartPortfoliosOpus.html#L13854-L13859)
   - [L13318](./smartPortfoliosOpus.html#L13318) says *"never falls below 88%"*, which is the minimum of the **End** column (`88.0%`, Year 47, [L13854](./smartPortfoliosOpus.html#L13854)), whereas the **After spending** column drops to **`86.0%`** in Year 48 ([L13859](./smartPortfoliosOpus.html#L13859)).
   - **Fix:** Change to *"never ends a year below 88%"* (or *"never falls below 86%"*).
   - *(Tiny rounding clarity note in `#replay`: the 1937–1986 table ends Year 1986 at **`9.5%`** at [L15027](./smartPortfoliosOpus.html#L15027), while prose at [L15032](./smartPortfoliosOpus.html#L15032), [L15047](./smartPortfoliosOpus.html#L15047), and [L15066](./smartPortfoliosOpus.html#L15066) rounds the unrounded figure—presumably ~`9.46%`–`9.49%`—to **`9%`**. Printing `9.5%` at [L15032](./smartPortfoliosOpus.html#L15032) avoids a reader double-take between `9.5%` and `9%`.)*

5. **`#t31` January 2014 worked example vs. new cash-subtracted signal** — [L7112](./smartPortfoliosOpus.html#L7112), [L7148](./smartPortfoliosOpus.html#L7148), [L7328](./smartPortfoliosOpus.html#L7328)
   - Very minor: [L7328](./smartPortfoliosOpus.html#L7328) divides raw 2013 returns (`35.2 / 15` and `−8.6 / 6`) right above the cash-subtracted results table. Because 2013 T-bills paid ~`0.02%`, the numbers don't change—adding `"(cash paid almost nothing in 2013)"` keeps the example seamlessly aligned with the updated rule.

---

## 3. Remaining JavaScript, Chart & Accessibility Polish

- **Missing `afterprint` listener ([L15649](./smartPortfoliosOpus.html#L15649)):** `beforeprint` redraws all SVGs to print width (`max-width:none`), so after closing print preview, SVGs stay oversized until the user resizes the browser window. Add:
  ```js
  addEventListener('afterprint',function(){figs.forEach(draw);reach();});
  ```
- **`lines()` right margin `mr` ignores `c.band.end` ([L15554](./smartPortfoliosOpus.html#L15554)):** On `fan[1]` (`"The book's returns"`), `end` is `['47%']` (3 chars) while `band.end` draws `'173%'` (4 chars) at `X(50)+9`. Depending on system sans-serif font metrics, `mr = tw('47%',13,600)+16` leaves only ~0–2 px of buffer for `'173%'`. Including `(c.band&&c.band.end||[])` in the `mr` calculation (`tw(s,12.5)+14`) prevents right-edge clipping.
- **Low-priority optional nits:**
  - `reach()` ([L15646](./smartPortfoliosOpus.html#L15646)) is a big improvement over static `tabindex="0"`; adding `role="region"` + an `aria-label` when setting `tabindex="0"` on `.tbl`/`.eq` (not `td.s`, to preserve table-cell semantics) would satisfy strict screen-reader region naming.
  - Shiller's source link ([L15517](./smartPortfoliosOpus.html#L15517)) is still plain `http://www.econ.yale.edu/~shiller/data.htm` (`https://shillerdata.com/` uses HTTPS).
  - Primes (`′`, `″`) and slashes (`/`) were cleanly fixed from `<mi>` to `<mo lspace="0" rspace="0">`; only the 44 ellipses (`…`, `⋯`) remain `<mi>`.

---

## 4. Status Ledger of First-Review Items

| Category | Status | Notes |
| --- | --- | --- |
| Permanent IRA wash-sale trap (`Rev. Rul. 2008-5`) | **Open** | `VEA` FTC explanation added ([L12803](./smartPortfoliosOpus.html#L12803)), but IRA DRIP + overlapping taxable funds remain (see §1). |
| `GLDM` 28% collectibles, WHFIT & 0%-LTCG exclusion | **Fixed** | Added in `#t42` ([L8829](./smartPortfoliosOpus.html#L8829)) and `#t43` ([L9123](./smartPortfoliosOpus.html#L9123)); `Topic 409` no longer orphaned. |
| `VTSAX → VTI` conversion & `VAIPX` active-fund error | **Fixed** | Fixed in `#t40` ([L8384](./smartPortfoliosOpus.html#L8384)) and `#q2` ([L10185](./smartPortfoliosOpus.html#L10185), [L10309](./smartPortfoliosOpus.html#L10309), [L10355](./smartPortfoliosOpus.html#L10355): `+$2.58/yr`). |
| Part 6 TIPS ladder timing, base & tax | **Fixed** | Annuity due (`40.4%`), `95.6%` base (`55.2%` left), `~46%` with 22% tax ([L15124–L15140](./smartPortfoliosOpus.html#L15124-L15140)). |
| State tax IRA priority, RMD age 75, 0%-LTCG/muni cliffs | **Mostly Fixed** | RMD age 75 ([L9025](./smartPortfoliosOpus.html#L9025)) & cliffs ([L8829](./smartPortfoliosOpus.html#L8829), [L9123](./smartPortfoliosOpus.html#L9123)) fixed; state-tax `BNDX > SCHP` flip still missing at [L8831](./smartPortfoliosOpus.html#L8831)/[L8968](./smartPortfoliosOpus.html#L8968) (see §2.2). |
| `#t33` alternatives `√(m × 1.0)` bug & `VTEB` yield | **Fixed** | Alternatives now use momentum only; `VTEB` tax-equivalent yield (`4.56%`) added ([L7818](./smartPortfoliosOpus.html#L7818)). |
| Arithmetic (`1.343`, `0.4%`, `$1.56`) | **Fixed** | [L2511](./smartPortfoliosOpus.html#L2511), [L3063](./smartPortfoliosOpus.html#L3063), [L5425](./smartPortfoliosOpus.html#L5425). |
| Cash rate in `#t31`/`#t33`, `#t2`, and `Tool 4` | **Fixed** | `3.75%` realized T-bills subtracted + SEs added ([L7148](./smartPortfoliosOpus.html#L7148), [L7509](./smartPortfoliosOpus.html#L7509)); `#t2` ([L3344](./smartPortfoliosOpus.html#L3344)) and `Tool 4` (`2.24%` real, [L1720](./smartPortfoliosOpus.html#L1720)) updated. |
| Part 6 buybacks / `VTI < SCHP` caveat & column label | **Fixed** | Buyback sensitivity added ([L13188](./smartPortfoliosOpus.html#L13188)); header renamed `"Weight"`. |
| Part 5 `#record` `24% VT / 76% BNDW` | **Fixed** | Recomputed cleanly ([L11976](./smartPortfoliosOpus.html#L11976)). |
| `#t19` real TIPS yield, `#t26` excluding-self, `#t25` gold, `#t6` real USD `ρ = 0.56`, `#t12` `149%`, `#t20` 1¢ limit order | **Fixed** | All cleanly derived and verified ([L5700](./smartPortfoliosOpus.html#L5700), [L6433](./smartPortfoliosOpus.html#L6433), [L6281](./smartPortfoliosOpus.html#L6281), [L3724](./smartPortfoliosOpus.html#L3724), [L4847](./smartPortfoliosOpus.html#L4847), [L5774](./smartPortfoliosOpus.html#L5774)). |
| Active `DBMF` exception, `0.16%` US drag, after-tax IRA weights, `VWOB` risk warning, `VT` FTC, South Korea FTSE/MSCI, `#setup` Nov/Dec, `#t41` `6.8` pts, `#t39` `$150` | **Fixed** | All addressed cleanly ([L374](./smartPortfoliosOpus.html#L374), [L7089](./smartPortfoliosOpus.html#L7089), [L227](./smartPortfoliosOpus.html#L227), [L11006](./smartPortfoliosOpus.html#L11006), [L7033](./smartPortfoliosOpus.html#L7033), [L6713](./smartPortfoliosOpus.html#L6713), [L9126](./smartPortfoliosOpus.html#L9126), [L12479](./smartPortfoliosOpus.html#L12479), [L8726](./smartPortfoliosOpus.html#L8726), [L8295](./smartPortfoliosOpus.html#L8295)). |
| Dead CSS, skip link, `h5` skip, `split` contrast, `.sr` live region, `Escape`, `reach()`, `bell` mobile, `mom`/`share` `aria-label`, `lag` `+0.15`, `fan` subtitle, `vanguardsouthamerica.com` | **Fixed** | All verified; only `afterprint`, `fan` `band.end` `mr`, and `cash` duplicate `tipx` remain (see §2.3 & §3). |
| Deliberately left as-is (reasonable editorial calls) | **Accepted** | Flat `±2.3%` dollar bands (`#t38`), nominal-bond simplification in `#income`, Gaussian `SE(σ)` in `Tool 5`, symmetric `t_5` log-return note in `#onefuture`, `#q3` `"3.46, so about 3 cents"`, UK/US spelling mix, and `schwab.wallst.com` (now transparently documented in `#checks` [L15507](./smartPortfoliosOpus.html#L15507)). |
