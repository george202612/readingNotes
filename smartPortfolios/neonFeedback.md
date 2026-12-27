# Second-Round Review of `smartPortfoliosOpus.html` (Updated After `opusFeedback.md`)

Reviewed against commit `62da698` ([smartPortfoliosOpus.html](./smartPortfoliosOpus.html), 15,660 lines; 960,995 bytes), updated after verifying every counter-point and addition in [opusFeedback.md](./opusFeedback.md).

## Overall Assessment

This revision is a major upgrade. Almost every factual bug, calculation error, and accessibility issue from the first review was resolved cleanly, and several additions go well beyond the original feedback:

- **Capital-gains modeling across the board:** Adding realized stock capital-gains taxes and carried losses (`#gainstax`, [L13083](./smartPortfoliosOpus.html#L13083))—including nominal basis erosion from inflation and dividend exclusion—to both 50-year tests and the 7-year replay makes Part 6 substantially more honest (e.g., 1937 ending balance `16% → 9%` and safe withdrawal rate `2.2% → 2.11%`).
- **Strong new analytical sections:** [`#actualrisk`](./smartPortfoliosOpus.html#L11500) clearly separates target risk weights (`45 / 45 / 10`) from actual variance shares (`53.6% / 44.5% / 1.9%`), and [`#weights`](./smartPortfoliosOpus.html#L11831) puts the 20% US weight, `VWOB`, gold, and `DBMF` through a clean sensitivity table.
- **Technical & accessibility health:** Zero HTML/MathML nesting or arity errors across 2,609 formulas, zero duplicate IDs (166), zero broken internal anchors (562), zero heading-level skips (159 headings; `.panels .ph` fixed the `h3 → h5` jump), all 92 desktop and mobile TOC links match verbatim, `#split` bar labels now pass WCAG AA in both themes (`#000` ink, ≥5:1 contrast), the skip-to-content link and dynamic `reach()` keyboard scrolling eliminate 317 static tab stops, and the `.sr` live region + `Escape` dismissal fix pointer-move screen-reader spam.

### What Changed After Reviewing `opusFeedback.md`

Opus verified the code, tax regulations, WAI-ARIA 1.2, MathML 3, and Chrome rendering, and caught several places where my first draft of this file overstated an impact or got a spec detail wrong:

- **Withdrawn / conceded:**
  - **MathML ellipses in `<mi>`:** Withdrawn. MathML 3 (§3.2.6.4) explicitly prescribes `<mi>` for ellipses taking the place of a term in a series; the 44 `<mi>` ellipses are spec-compliant as written.
  - **`role="region"` on scrolling boxes:** Replaced with Opus's better recommendation of `role="group"` + `aria-label` (avoiding 51 landmark stops on narrow mobile viewports under WAI-ARIA 1.2).
  - **`fan` chart right margin:** Downgraded from clipping bug to non-issue—`figure.viz svg { overflow: visible }` ([L126](./smartPortfoliosOpus.html#L126)) prevents `'173%'` from being clipped on screen.
  - **Wash-sale severity & ETF stand-ins:** Conceded that wash-sale disallowance is **share-for-share** (`Treas. Reg. §1.1091-1(c)`), making the dollar impact much smaller than my earlier wording implied, and that Opus's stand-in approach (buying another fund already in the plan, e.g., `VTI` or `VCIT`) beats suggesting `IAGG`/`TIP`/`IDEV`. Reprioritized accordingly.
  - **`#weights` `#t25` comparison:** Conceded my parenthetical conflated two different experiments (`#t25` [L6281](./smartPortfoliosOpus.html#L6281) assumes 0-return gold with `DBMF` fixed at `5%`, whereas `#weights` assumes equal `0.25` SR and moves gold's `5%` into `DBMF` at `10%`).
- **Incorporated & sharpened from `opusFeedback.md`:**
  - Added Opus's sharper **`#t42` state-tax catch** (`VCIT` was *already* ahead of `DBMF` at 0% state tax; what flips is `SCHP` falling behind `DBMF` above `0.3%` and behind `BNDX` above `2.1%` at 22% federal / `1.2%` at 12% federal).
  - Added Opus's **`#weights` extra row** (`no gold, its share in DBMF`: `1.483` / `+0.06%`) and two updated conclusions ([L11953](./smartPortfoliosOpus.html#L11953), [L11955](./smartPortfoliosOpus.html#L11955)).
  - Added Opus's **new mobile overflow bug** in `#t33` ([L7818](./smartPortfoliosOpus.html#L7818)): verified it is the single widest unbreakable inline `<math>` in the entire document (36 chars inside `<msqrt>`).
  - Updated Shiller's link note with Opus's stronger reason (the Yale file stops in September 2023 vs. December 2026 on `shillerdata.com`).
  - Refined the `afterprint` note in light of Opus's Chrome test.

---

## 1. Agreed Action List (Prioritized)

### 1. `#weights` footnote, extra `"no gold → DBMF"` row, and two conclusions
- **Where:** [L11887–L11915](./smartPortfoliosOpus.html#L11887-L11915), [L11953–L11955](./smartPortfoliosOpus.html#L11953-L11955)
- **Issue:** The footnote ([L11915](./smartPortfoliosOpus.html#L11915)) states: *"Without gold or managed futures, it goes to **all the other funds** in proportion."* In fact, the program held the surviving alternative fixed at `5%` and redistributed the dropped `5%` only to stocks and bonds (`47.5% / 47.5% / 5%`), producing `1.391` (`−0.06%`) for no gold and `1.337` (`−0.11%`) for no managed futures.
- **Agreed fix:**
  1. Update [L11915](./smartPortfoliosOpus.html#L11915) to: *"Without gold or managed futures, its weight goes to stocks and bonds in proportion, leaving the other alternative at 5%."*
  2. Add a dedicated row for **no gold, its share in `DBMF`** (`1.483` / `1.408` / `+0.06%` / `6.0%` / `4.7%` / `−17%`), and revise the two conclusions below the table ([L11953](./smartPortfoliosOpus.html#L11953), [L11955](./smartPortfoliosOpus.html#L11955))—explaining why keeping gold is still sensible despite the `$6/$10,000` gain (to avoid putting ~8% of the portfolio in one active 0.85%-fee fund launched in 2019).

### 2. `#t42` state-tax ranking error (`SCHP` falls behind `DBMF` and `BNDX`)
- **Where:** [L8831](./smartPortfoliosOpus.html#L8831), [L8968](./smartPortfoliosOpus.html#L8968)
- **Issue:** At an 8% state rate (`30%` combined on non-Treasury interest), [L8831](./smartPortfoliosOpus.html#L8831) lists `SPHY 2.26%`, `VWOB 1.87%`, `VCIT 1.52%`, `DBMF 1.50%`, `BNDX 1.39%`, and `SCHP 1.12%`, then concludes *"So VCIT moves just ahead of DBMF."* As Opus caught, `VCIT` (`1.12%`) was **already** ahead of `DBMF` (`1.10%`) at 0% state tax; what actually changes is `SCHP` falling behind both `DBMF` (above `0.3%` state tax) and `BNDX` (above `2.1%` at a 22% federal rate, or `1.2%` at 12%). Meanwhile, [L8968](./smartPortfoliosOpus.html#L8968) leaves `"VCIT and SCHP would go in next"` unqualified.
- **Agreed fix:**
  - [L8831](./smartPortfoliosOpus.html#L8831): *"So SCHP falls behind DBMF and BNDX."*
  - [L8968](./smartPortfoliosOpus.html#L8968): *"With a bigger IRA, VCIT and SCHP would go in next. If your state taxes interest at more than about 2%, BNDX goes in before SCHP."*

### 3. Cross-account IRA wash-sale warnings (IRS Rev. Rul. 2008-5)
- **Where:** `#t43` ([L9125](./smartPortfoliosOpus.html#L9125)), `#routine` Step 5 ([L12497](./smartPortfoliosOpus.html#L12497)), crash example ([L12803](./smartPortfoliosOpus.html#L12803)), and optionally `#setup` ([L12480](./smartPortfoliosOpus.html#L12480))
- **Refined analysis:**
  - Under `Treas. Reg. §1.1091-1(c)`, wash-sale disallowance is **share-for-share**, not all-or-nothing. On a full liquidation of taxable `VEA` in the crash example, the IRA's `0.647%` purchase disallows ~7% of the loss (`$4.16` per `$10,000` at 15% tax); on a full liquidation of taxable `BNDX`, three monthly IRA DRIPs on `3.7%` in the IRA disallow ~0.25% (`~11¢` per `$10,000`, assuming 15% loss on cost). Also, `SCHP` often skips Jan–Mar payouts, so only `BNDX` has an uninterrupted monthly DRIP window.
  - Because `IAGG` and `TIP` are close to `BNDX`/`SCHP` (IRS "substantially identical" grey zone) and `IDEV` drops South Korea, buying another fund already in the plan (`VTI` instead of `VEA`, or `VCIT` instead of `BNDX`) is much cleaner.
  - One practical nuance on IRA DRIP: while the dollar tax hit on a full liquidation is tiny, on a *partial* taxable loss sale (e.g., selling a small lot in Step 2 or Step 6) the disallowed fraction is `IRA DRIP shares / shares sold`, and because brokers only report *same-account* wash sales on Form 1099-B (`IRC §6045(g)`), any cross-account IRA DRIP wash sale creates a manual Form 8949 adjustment. Since turning IRA DRIP off for any fund also held in taxable does no harm, mentioning it as an easy precaution is worthwhile alongside Opus's three core edits.
- **Agreed fix:**
  - Step 5 ([L12497](./smartPortfoliosOpus.html#L12497)): *"If you sell a fund at a loss in the taxable account, don't buy it in the IRA within 30 days before or after (takeaway 43)."* (Optional clause: *"and turn automatic reinvestment off for any fund held in both accounts."*)
  - Crash example ([L12803](./smartPortfoliosOpus.html#L12803)): *"If you also sell VEA at a loss in the taxable account, buy VTI in the IRA instead of VEA."*
  - Takeaway 43 ([L9125](./smartPortfoliosOpus.html#L9125)): *"If you buy it inside your IRA, the loss on that many shares is gone for good."*

### 4. `#onefuture` minimum-balance wording and `#replay` `9.5%` / `9%` rounding clarity
- **Where:** [L13318](./smartPortfoliosOpus.html#L13318), [L13854–L13859](./smartPortfoliosOpus.html#L13854-L13859), [L15027](./smartPortfoliosOpus.html#L15027), [L15032](./smartPortfoliosOpus.html#L15032)
- **Agreed fix:**
  - [L13318](./smartPortfoliosOpus.html#L13318): Change *"never falls below 88%"* (Year 47 `End`, while Year 48 `After spending` is `86.0%`) to *"never ends a year below 88%"*.
  - [L15032](./smartPortfoliosOpus.html#L15032): Print **`9.5%`** (matching the table's `9.5%` at [L15027](./smartPortfoliosOpus.html#L15027), from `9.49%` unrounded) so readers don't double-take between `9.5%` and `9%`.

### 5. Small bug fixes, mobile layout & polish
- **`#t33` mobile horizontal overflow (< 360 px) ([L7818](./smartPortfoliosOpus.html#L7818)):** *Caught by Opus and verified.* The inline radical `<msqrt><mrow><mtext>momentum multiplier</mtext><mo>×</mo><mtext>yield multiplier</mtext></mrow></msqrt>` is 36 characters wide and cannot wrap—by far the widest unbreakable inline `<math>` in the entire page (the next widest outside `.eq`/`td.s` is 24 characters at [L6906](./smartPortfoliosOpus.html#L6906)). Moving it to a `<div class="eq">` or shortening it to `√(momentum × yield)` fixes narrow-phone horizontal scroll cleanly.
- **`cash` chart repeated tooltip headers ([L15529](./smartPortfoliosOpus.html#L15529), [L15627](./smartPortfoliosOpus.html#L15627)):** Format non-tenth `x` values (`8.27`, `8.68`) to two decimals in `cash`'s `tipx`: `(Math.round(x*10)===x*10 ? x.toFixed(1) : x.toFixed(2))`. Verified across all 203 points—eliminates both duplicate `"At 8.3% volatility"` / `"At 8.7% volatility"` headers and alters nothing else.
- **Shiller's source URL ([L15517](./smartPortfoliosOpus.html#L15517)):** Switch from `http://www.econ.yale.edu/~shiller/data.htm` (plain HTTP and frozen at September 2023) to `https://shillerdata.com/` (HTTPS and updated through December 2026).
- **Accessible names on dynamic scroll containers (`reach()`, [L15646](./smartPortfoliosOpus.html#L15646)):** Use `role="group"` + `aria-label` (not `role="region"`, avoiding landmark bloat on mobile) on scrollable `.tbl` and `.eq` containers, skipping `td.s` to preserve table-cell semantics.
- **`#t31` January 2014 worked example ([L7328](./smartPortfoliosOpus.html#L7328)):** Optional one-phrase addition—`"(cash paid almost nothing in 2013)"`—since 2013 T-bills returned `0.00%` in the dataset and the numbers don't change.
- **`beforeprint` / `afterprint` symmetry ([L15649](./smartPortfoliosOpus.html#L15649)):** Low priority. Opus verified that Chrome fires `beforeprint` before applying `@media print`, leaving screen charts unchanged afterward. That means L15649 is a no-op in Chrome and only takes effect in browsers (e.g., Firefox/Safari) that apply print layout before `beforeprint`—in which case pairing it with `addEventListener('afterprint',function(){figs.forEach(draw);reach();});` (or removing `beforeprint` and relying on `svg { width: 100% }`) keeps both directions symmetric with zero downside.

---

## 2. Status Ledger of First-Review Items (Updated)

| Category | Status | Notes |
| --- | --- | --- |
| Cross-account IRA wash-sale warnings (`Rev. Rul. 2008-5`) | **Open (moderate)** | `VEA` FTC explanation added ([L12803](./smartPortfoliosOpus.html#L12803)); add share-for-share & Step 5 / crash-example warnings (see §1.3). |
| `GLDM` 28% collectibles, WHFIT & 0%-LTCG exclusion | **Fixed** | Added in `#t42` ([L8829](./smartPortfoliosOpus.html#L8829)) and `#t43` ([L9123](./smartPortfoliosOpus.html#L9123)); `Topic 409` no longer orphaned. |
| `VTSAX → VTI` conversion & `VAIPX` active-fund error | **Fixed** | Fixed in `#t40` ([L8384](./smartPortfoliosOpus.html#L8384)) and `#q2` ([L10185](./smartPortfoliosOpus.html#L10185), [L10309](./smartPortfoliosOpus.html#L10309), [L10355](./smartPortfoliosOpus.html#L10355): `+$2.58/yr`). |
| Part 6 TIPS ladder timing, base & tax | **Fixed** | Annuity due (`40.4%`), `95.6%` base (`55.2%` left), `~46%` with 22% tax ([L15124–L15140](./smartPortfoliosOpus.html#L15124-L15140)). |
| State tax IRA priority, RMD age 75, 0%-LTCG/muni cliffs | **Mostly Fixed** | RMD age 75 ([L9025](./smartPortfoliosOpus.html#L9025)) & cliffs ([L8829](./smartPortfoliosOpus.html#L8829), [L9123](./smartPortfoliosOpus.html#L9123)) fixed; fix `SCHP` falling behind `DBMF`/`BNDX` at [L8831](./smartPortfoliosOpus.html#L8831)/[L8968](./smartPortfoliosOpus.html#L8968) (see §1.2). |
| `#t33` alternatives `√(m × 1.0)` bug & `VTEB` yield | **Fixed** | Alternatives now use momentum only; `VTEB` tax-equivalent yield (`4.56%`) added ([L7818](./smartPortfoliosOpus.html#L7818)—also fix `<msqrt>` wrapping on < 360 px screens, §1.5). |
| Arithmetic (`1.343`, `0.4%`, `$1.56`) | **Fixed** | [L2511](./smartPortfoliosOpus.html#L2511), [L3063](./smartPortfoliosOpus.html#L3063), [L5425](./smartPortfoliosOpus.html#L5425). |
| Cash rate in `#t31`/`#t33`, `#t2`, and `Tool 4` | **Fixed** | `3.75%` realized T-bills subtracted + SEs added ([L7148](./smartPortfoliosOpus.html#L7148), [L7509](./smartPortfoliosOpus.html#L7509)); `#t2` ([L3344](./smartPortfoliosOpus.html#L3344)) and `Tool 4` (`2.24%` real, [L1720](./smartPortfoliosOpus.html#L1720)) updated. |
| Part 6 buybacks / `VTI < SCHP` caveat & column label | **Fixed** | Buyback sensitivity added ([L13188](./smartPortfoliosOpus.html#L13188)); header renamed `"Weight"`. |
| Part 5 `#record` `24% VT / 76% BNDW` | **Fixed** | Recomputed cleanly ([L11976](./smartPortfoliosOpus.html#L11976)). |
| `#t19` real TIPS yield, `#t26` excluding-self, `#t25` gold, `#t6` real USD `ρ = 0.56`, `#t12` `149%`, `#t20` 1¢ limit order | **Fixed** | All cleanly derived and verified ([L5700](./smartPortfoliosOpus.html#L5700), [L6433](./smartPortfoliosOpus.html#L6433), [L6281](./smartPortfoliosOpus.html#L6281), [L3724](./smartPortfoliosOpus.html#L3724), [L4847](./smartPortfoliosOpus.html#L4847), [L5774](./smartPortfoliosOpus.html#L5774)). |
| Active `DBMF` exception, `0.16%` US drag, after-tax IRA weights, `VWOB` risk warning, `VT` FTC, South Korea FTSE/MSCI, `#setup` Nov/Dec, `#t41` `6.8` pts, `#t39` `$150` | **Fixed** | All addressed cleanly ([L374](./smartPortfoliosOpus.html#L374), [L7089](./smartPortfoliosOpus.html#L7089), [L227](./smartPortfoliosOpus.html#L227), [L11006](./smartPortfoliosOpus.html#L11006), [L7033](./smartPortfoliosOpus.html#L7033), [L6713](./smartPortfoliosOpus.html#L6713), [L9126](./smartPortfoliosOpus.html#L9126), [L12479](./smartPortfoliosOpus.html#L12479), [L8726](./smartPortfoliosOpus.html#L8726), [L8295](./smartPortfoliosOpus.html#L8295)). |
| Dead CSS, skip link, `h5` skip, `split` contrast, `.sr` live region, `Escape`, `reach()`, `bell` mobile, `mom`/`share` `aria-label`, `lag` `+0.15`, `fan` subtitle, `vanguardsouthamerica.com` | **Fixed** | All verified. Only the repeated `cash` tooltip headers remain as a chart fault (see §1.5); `fan` `band.end` does not clip due to `overflow: visible` ([L126](./smartPortfoliosOpus.html#L126)), and MathML `<mi>` ellipses follow MathML 3 §3.2.6.4. |
| Deliberately left as-is (reasonable editorial calls) | **Accepted** | Flat `±2.3%` dollar bands (`#t38`), nominal-bond simplification in `#income`, Gaussian `SE(σ)` in `Tool 5`, symmetric `t_5` log-return note in `#onefuture`, `#q3` `"3.46, so about 3 cents"`, UK/US spelling mix, and `schwab.wallst.com` (transparently documented in `#checks` [L15507](./smartPortfoliosOpus.html#L15507)). |
