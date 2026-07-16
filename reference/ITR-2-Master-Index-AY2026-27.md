# ITR-2 Master Filing Index — AY 2026-27 (FY 2025-26)
### A field-level replica of the income-tax portal workflow, built so a reasoning model can map any income item to the exact box.

**Currency:** built July 2026, for **AY 2026-27** filing on incometax.gov.in (online utility).
**Scope of v1:** ITR-2 (individuals/HUF with capital gains, house property, more than one source — **no** business/profession income). ITR-1/3/4 are out of scope for now.
**Grounded in:** the actual filed-return JSON schema (schema keys quoted verbatim as `ThisFormat`), the official ITR-2 user manual, and CBDT Schedule-CG notes. Where a rule needs a filer's own number, it's marked `‹supply›`. Where I'm <90% sure for this AY, it's marked `⚠verify`.

---

## 0. How to read this index

Every field row uses this shorthand in the **Action** column:

| Tag | Meaning |
|---|---|
| **FILL** | You type a number/choice here. The source of truth is your documents, not the pre-fill. |
| **VERIFY** | Portal pre-fills it from AIS/26AS — check it matches your docs, correct if wrong. |
| **AUTO** | Computed/flowed from another schedule. Read-only. Just confirm it looks right. |
| **SKIP** | Not applicable to the persona — leave at 0 / unticked. |

**The golden rule of this portal:** *pre-fill first, then reconcile against your own documents.* The pre-fill (from AIS + 26AS) is a starting draft, frequently ₹-off or mis-headed — never assume it's right, never assume it's complete.

**The three source documents that drive everything:** AIS (income + TDS/TCS + SFT), Form 26AS (authoritative TDS/TCS), and the broker/AMC **Capital Gains Statement** (authoritative for gains — the portal's CG pre-fill is weak).

---

## PART A — The entry journey (the screens *before* the schedules)

These are the newer wizard screens that trip everyone up. They decide *which schedules even appear*.

| # | Screen | What to do | Persona logic |
|---|---|---|---|
| A1 | **Login** | PAN + password → Aadhaar-OTP | — |
| A2 | **e-File → Income Tax Returns → File Income Tax Return** | — | — |
| A3 | **Assessment Year + Mode** | AY **2026-27**, Mode **Online** | Same for all |
| A4 | **Start New Filing / Resume** | Start fresh, or resume a saved draft | — |
| A5 | **Status** | **Individual** | (HUF/other differ) |
| A6 | **Select ITR form** | *I know which ITR* → **ITR-2** | Any capital gain or >1 house property or total income >₹50L ⇒ ITR-2, not ITR-1 |
| A7 | **"Please answer the following questions…" (reason for filing)** | Pick the radio that matches | **If taxable income > basic exemption → tick "Taxable income is more than basic exemption limit."** The *Seventh Proviso 139(1)* options are ONLY for people **below** the limit forced to file (₹1cr deposits, ₹2L foreign travel, ₹1L electricity, etc.). Most filers here = first radio. |
| A8 | **Schedule questions wizard** (General Info → Salary Exemption → Deduction) | Answer Yes/No so the right schedules switch on | No salary ⇒ all Salary-Exemption = No. New regime ⇒ Deduction questions (80CCD2/80CCH) usually No. **Or press "Skip Questions."** |
| A9 | **Select Schedule (Add/Delete Schedules)** | Tick the schedules you need | **Mandatory ones are pre-ticked. You must manually ADD Schedule Capital Gains if you have gains** — it is NOT auto-added, and if missing there is nowhere to enter gains. Untick Salary if no salary; untick ESOP/AMTC if N/A. |
| A10 | **Return Summary** | The schedule checklist; confirm each, in order | Fill order below |

> **The #1 silent failure:** finishing A7–A9 without adding **Schedule Capital Gains**. If your Return Summary (A10) doesn't list it, go back to A9 → *Add/Delete Schedules*.

---

## PART B — ITR-2 schedule-by-schedule field map

Ordered as the portal presents them. JSON keys shown so the mapping is unambiguous.

### B1 · Part A – General (`PartA_GEN1`)
| Sub-tab | Field | Action | Notes |
|---|---|---|---|
| Personal Info | Name / PAN / DOB / Aadhaar | VERIFY | From profile; edit in Profile if wrong |
| Personal Info | Address + **Secondary address** (`SecondaryAdd`, `AlternateAddress`) | FILL | **Mandatory selection** — "same as primary" is fine, but it must be *chosen* or validation fails |
| Filing Status | Return filed u/s (`ReturnFileSec`) | AUTO | `11` = 139(1) on/before due date |
| Filing Status | **Regime** (`OptOutNewTaxRegime`) | FILL | Portal asks *"opting for new regime?"* → **Yes** to stay new; or *"opt out?"* → **No**. To choose **OLD** regime: opt out = Yes (`OptOutNewTaxRegime = Y`). **Form 10-IEA needed only if you have business/profession income**; a salaried/CG filer picks old regime directly. |
| Filing Status | Residential status (`ResidentialStatus`, `ConditionsResStatus`) | FILL | `RES` + condition `1` (182+ days) for ordinary resident |
| Filing Status | 115H / Portuguese 5A / FPI / Director / Unlisted shares / **Foreign asset (`AssetOutIndiaFlag`)** | FILL | All **No** for the two seed personas — **except** if you hold RSUs/foreign shares → Director may be No but **Foreign-asset flag drives Schedule FA** (see Persona B) |
| Bank Details | Accounts + `UseForRefund` | FILL | Refund account must be **pre-validated**; tick exactly one for refund |

### B2 · Schedule Salary (`ScheduleS`) — *Persona B only*
| Field | Action | Notes |
|---|---|---|
| Gross salary 17(1) — basic, DA, bonus, variable | VERIFY | From Form 16 Part B / AIS |
| Perquisites 17(2) — incl. **RSU/ESOP perquisite 17(2)(vi)** | VERIFY | Value taxed at vesting (FMV − exercise price); already in Form 16 if domestic payroll |
| Profits in lieu 17(3) | VERIFY | — |
| **Exempt allowances u/s 10** — HRA 10(13A), LTA 10(5), etc. | FILL | **HRA exemption** = least of (actual HRA / rent − 10% salary / 50%(metro) or 40% of salary). Old regime only. |
| **Deductions u/s 16** — 16(ia) standard ded, 16(ii) entertainment, 16(iii) prof. tax | AUTO/FILL | Std deduction **₹50,000 (old)** / ₹75,000 (new) |

### B3 · Schedule House Property (`ScheduleHP`)
| Field | JSON key | Action | Notes |
|---|---|---|---|
| Let-out / SOP / deemed let-out | `ifLetOut` | FILL | `L` = let out |
| Owner share % + co-owners | `AsseseeShareProperty`, `PropCoOwnedFlg` | FILL | **Co-owned ⇒ split rent & TDS by share** |
| Tenant name + PAN | `TenantDetails` | FILL | Needed when rent TDS u/s 194IB exists |
| Gross annual value (rent) | `AnnualLetableValue` | VERIFY | From 26AS/AIS 194IB |
| Municipal taxes paid | `LocalTaxes` | FILL | Reduces NAV — **only if actually paid** |
| 30% standard deduction | `ThirtyPercentOfBalance` | AUTO | Auto = 30% of NAV |
| Interest on borrowed capital 24(b) | `IntOnBorwCap` | FILL | Home-loan interest; **let-out = no cap; SOP = ₹2L cap (old regime)** |
| Income from HP | `IncomeOfHP` | AUTO | = NAV − 30% − interest |

### B4 · Schedule Capital Gains (`ScheduleCGFor23`) — **the hard one**
The portal segregates by asset type **and** tax rate. Two families: **A = Short-term**, **B = Long-term**. Consolidate per type (except land/building = per property).

**A. Short-Term (`ShortTermCapGainFor23`)**
| Box | For | JSON key | Rate | Action |
|---|---|---|---|---|
| **A1** | Sale of land/building | — | slab | per-property; SKIP if none |
| **A2** | **Equity shares / equity-oriented MF, STT paid → 111A** | `EquityMFonSTT` (`MFSectionCode = 1A`) | **20%** | FILL: full consideration, cost, expenses → gain |
| A3 | 115AD securities (NR) | `NRISecur115AD` | — | SKIP (residents) |
| A4 | (reserved) | — | — | SKIP |
| **A5** | **Assets other than A1–A4 → incl. DEBT MF (50AA), gold, unlisted** | `SaleOnOtherAssets` | **slab** | FILL: `FullValueConsdRecvUnqshr`/`FullConsideration` + `DeductSec48/AquisitCost` → gain. **Debt MF is here, NOT A2, and taxed at slab, not 20%.** |
| A6 | Deemed STCG (CGAS withdrawals) | `AmtDeemedStcg` | — | SKIP unless CGAS |
| A7 | Pass-through STCG | `PassThrIncNatureSTCG` | — | SKIP |
| A8 | DTAA (NR) | — | — | SKIP |
| A(A) | Buyback loss | — | — | SKIP |
| **A9** | **Total STCG** | `TotalSTCG` | — | AUTO |

**B. Long-Term (`LongTermCapGain23`)**
| Box | For | JSON key | Rate | Action |
|---|---|---|---|---|
| B1 | Land/building | — | 12.5% (or 20%+indexation if bought ≤22-Jul-2024 — portal computes lower) | per-property |
| B2 | Bonds/GDR 115ACA | — | 12.5% | SKIP unless held |
| **B3** | **Equity/eq-MF STT → 112A** (via Schedule 112A) | `SaleOfEquityShareUs112A` | **12.5% over ₹1.25L exempt** | FILL Schedule 112A (below) |
| B4–B7 | Other 112/115AD/NR | — | — | SKIP (residents) |
| B8 | Other assets (debt LTCG, unlisted, gold LT) | — | 12.5% | FILL if any |
| B9 | Deemed LTCG | — | — | SKIP |
| B10 | Pass-through LTCG | — | — | SKIP |
| B12 | **Total LTCG** | `TotalLongTerm` | — | AUTO |

**C.** `SumOfCGIncm` (STCG+LTCG) and **VDA** (`IncmFromVDATrnsf`) → AUTO / crypto only.
**D. Deductions vs CG** — 54 / 54B / 54EC / 54F / 115F → FILL only if you reinvested; else SKIP.
**E. Set-off of current-year losses** (`CurrYrLosses`) → AUTO. Rule: **STCL sets off against STCG *and* LTCG; LTCL only against LTCG.** Answer *"edit auto-populated?"* → **No** unless you know better.
**F. Accrual/receipt quarter table** (`AccruOrRecOfCG`) → **FILL, mandatory, drives 234C.** Rows map to rate buckets; the **quarter breakup of each row must equal the matching item in Schedule BFLA** or you get a validation error.

| F row | JSON key | Feed from |
|---|---|---|
| STCG @ 20% | `ShortTermUnder20Per` | your A2 (111A) gain |
| STCG @ 30% | `ShortTermUnder30Per` | rarely used |
| **STCG applicable/slab** | `ShortTermUnderAppRate` | your A5 (debt/other) gain |
| STCG DTAA | `ShortTermUnderDTAARate` | NR |
| LTCG 12.5% | `LongTermUnder12_5Per` | your B3/B8 gain |
| VDA 30% | — | crypto |

Quarter columns: `Upto15Of6` / `Upto15Of9` / `Up16Of9To15Of12` / `Up16Of12To15Of3` / `Up16Of3To31Of3` — put each gain in the quarter its **sale date** falls in.

### B5 · Schedule 112A — *equity LTCG, grandfathering*
One row per scrip/fund. Columns: ISIN, units, sale value, **cost of acquisition**, and for anything **bought on/before 31-Jan-2018** the **FMV on 31-Jan-2018** (grandfathering). Cost taken = *higher of actual cost and (lower of 31-Jan-2018 FMV and sale value)*. Post-2018 buys → consolidated is fine; pre-2018 → **scrip-wise mandatory**. First ₹1,25,000 of net 112A LTCG is exempt; excess @ 12.5%.

### B6 · Schedule VDA — crypto/NFT only. Cost + sale, **no expenses, no loss set-off, flat 30%**. SKIP unless traded.

### B7 · Schedule Other Sources (`ScheduleOS` → `IncOthThanOwnRaceHorse`)
| Field | JSON key | Action | Notes |
|---|---|---|---|
| Interest — savings bank | `IntrstFrmSavingBank` | VERIFY | |
| Interest — deposits/FD | `IntrstFrmTermDeposit` | VERIFY | |
| Interest — **on income-tax refund** | `IntrstFrmIncmTaxRefund` | VERIFY | This is the sneaky extra line the pre-fill adds |
| Dividends (gross) + quarter table | `DividendGross` | FILL | Quarterly split needed for 234C |
| Deductions u/s 57 | `Deductions/…` | FILL | e.g. 33⅓% of family pension; interest expense |
| **80TTA/80TTB** | (Schedule VI-A) | — | **New regime: none. Old regime: 80TTA ₹10k (savings) / 80TTB ₹50k (seniors).** |

### B8 · CYLA / BFLA / CFL — AUTO. Current-year set-off, brought-forward set-off, carry-forward. Just confirm.

### B9 · Schedule VI-A (`ScheduleVIA`) — *deductions; mostly OLD regime*
| Section | For | Old-regime cap | New regime? |
|---|---|---|---|
| 80C | LIC, ELSS, PF, PPF, principal on home loan, tuition | ₹1,50,000 | ❌ |
| 80CCD(1B) | **NPS self** (extra) | ₹50,000 | ❌ |
| **80CCD(2)** | **Employer NPS** | 10%/14% of salary | ✅ (only VI-A item that survives new regime) |
| 80D | Health insurance | ₹25k self / ₹50k senior | ❌ |
| 80DD / 80DDB / 80U | Disability / illness | varies | ❌ |
| 80E | Education-loan interest | no cap, 8 yrs | ❌ |
| 80EEA / 80EEB | Home-loan / EV-loan interest | ₹1.5L / ₹1.5L | ❌ |
| 80G / 80GGA / 80GGC | Donations | 50/100% w/ limits | ❌ |
| 80TTA / 80TTB | Savings / senior interest | ₹10k / ₹50k | ❌ |

### B10 · Schedules SI, EI, SPI, PTI, AMT/AMTC, FSI, TR, FA, 5A, AL
| Schedule | Triggers when | Action |
|---|---|---|
| **SI** (special-rate income) | you have 111A/112A/VDA/etc. | AUTO (flows from CG/OS) |
| EI (exempt income) | PPF interest, exempt LTCG, agri >₹5k | FILL if any |
| **FA** (foreign assets) | **you hold any foreign asset — incl. RSUs/ESOPs of a foreign company, foreign bank/broker** | **FILL — mandatory for RSU holders (Persona B)** |
| FSI + TR | foreign income + foreign tax credit | FILL + **Form 67** before filing |
| AL (assets & liabilities) | total income > **₹1 crore** | FILL if crossed |
| SPI / PTI / 5A / AMT | clubbing / trusts / Portuguese / AMT | usually SKIP |

### B11 · Tax Paid — TDS/TCS/Advance
| Schedule | For | JSON key |
|---|---|---|
| TDS-1 | TDS on salary | `ScheduleTDS1` |
| TDS-2 | TDS on other income (**FD interest 194A**) | `ScheduleTDS2` |
| **TDS-3** | TDS u/s **194IB (rent)** / 194IA / 194M | `ScheduleTDS3` (`TDSSection = 4IB`) |
| **TCS** | **206C(1G) LRS remittance**, etc. | `ScheduleTCS` |
| Advance / Self-assessment tax | challans | `ScheduleIT` |

> **Refund cases live or die here.** LRS/foreign-remittance TCS and rent TDS are the big refund drivers — confirm each row's *claimed* amount = the full 26AS amount.

### B12 · Part B-TI & Part B-TTI — AUTO computation
Total income → tax → **87A rebate** (new: full rebate if TI ≤ ₹12L, but **not** against special-rate 111A/112A tax; old: ₹12,500 if TI ≤ ₹5L) → surcharge (10% >₹50L, 15% >₹1cr, …) → **cess 4%** → **less TDS/TCS/advance** → refund/payable. Confirm the refund/payable figure matches your own computation.

---

## PART C — Persona A overlay · "Retiree landlord-investor" ✅ *validated on a real filing*

**Profile:** Resident, homemaker, **new regime**, ITR-2. Rental flat + FD/savings interest + equity & debt MF STCG + big **LRS-TCS refund**.

| Her item | Goes to | Action |
|---|---|---|
| Rent received | HP → `AnnualLetableValue` | VERIFY (from 194IB) |
| Municipal tax / home-loan interest | HP → `LocalTaxes` / `IntOnBorwCap` | FILL (0 if none) |
| PNB FD interest | OS → `IntrstFrmTermDeposit` | VERIFY |
| ICICI + PNB savings interest | OS → `IntrstFrmSavingBank` | VERIFY (no 80TTA in new regime) |
| Interest on last year's IT refund | OS → `IntrstFrmIncmTaxRefund` | VERIFY |
| **Equity MF STCG (STT paid)** | **CG → A2 (111A, 20%)** | FILL |
| **Debt MF STCG (post-Apr-2023)** | **CG → A5 (applicable/slab)** | FILL |
| Quarter split of the above | CG → Table F rows *20%* and *applicable* | FILL (must equal BFLA) |
| FD TDS (194A) | Tax Paid → TDS-2 | VERIFY |
| Rent TDS (194IB) | Tax Paid → TDS-3 | VERIFY |
| **LRS TCS (206C-1G)** | **Tax Paid → TCS** | VERIFY — *this is the refund* |
| Deductions | none (new regime) | SKIP |

**Gotchas that actually bit on this filing:** secondary-address must be selected; Capital Gains schedule must be manually added; Table-F quarter total must equal Schedule BFLA to the rupee; debt MF is **slab (A5)**, not 20% (A2); 87A leaves the tiny 111A tax standing.

---

## PART D — Persona B overlay · "High-earning salaried, old regime" `‹supply the filer's numbers›`

**Profile:** high salary (surcharge bracket), **OLD regime**, RSUs/ESOPs, full deduction stack, MF STCG/LTCG with grandfathering. Still **ITR-2** (salary + CG; no business). Extra schedules vs Persona A are **bolded**.

| Your item | Goes to | Action / note |
|---|---|---|
| Regime choice | Filing Status → opt out = **Yes** (old) | No Form 10-IEA needed (no business income) |
| Basic + variable + bonus | **Salary → 17(1)** | VERIFY vs Form 16 |
| **RSU / ESOP perquisite** | **Salary → 17(2)(vi)** | Taxed at **vesting** (FMV − exercise). Foreign-listed RSUs are **not** eligible for the ESOP tax-deferral schedule (that's only DPIIT start-ups u/s 80-IAC). |
| **HRA** | **Salary → exempt allowance 10(13A)** | Least-of-three formula; needs rent paid `‹supply›` |
| Standard deduction / prof. tax | Salary → 16(ia)/16(iii) | AUTO ₹50,000 (old) |
| **80C** (PF, ELSS, LIC, home-loan principal, tuition) | **VI-A → 80C** | cap ₹1.5L `‹supply›` |
| **NPS self / employer** | **VI-A → 80CCD(1B) ₹50k / 80CCD(2)** | employer NPS also allowed in new regime |
| **80D health** | **VI-A → 80D** | ₹25k/₹50k `‹supply›` |
| **Home-loan interest** | HP → 24(b) | SOP cap ₹2L (old) `‹supply›` |
| Savings interest | OS + **VI-A → 80TTA ₹10k** (old) | |
| **Equity STCG** | CG → A2 (111A, 20%) | FILL |
| Debt/other STCG | CG → A5 (slab) | FILL if any |
| **Equity LTCG (>1yr)** | **CG → B3 via Schedule 112A** | **grandfathering: 31-Jan-2018 FMV column** for pre-2018 lots; ₹1.25L exempt then 12.5% |
| MF capital-loss set-off / carry-forward | CG-E / CYLA / CFL | STCL→STCG+LTCG; LTCL→LTCG only |
| **RSUs held in foreign broker** | **Schedule FA (mandatory)** + Foreign-asset flag = Yes | **This is the big one salaried RSU-holders miss** |
| **Foreign dividends on those shares** | OS + **Schedule FSI/TR + Form 67** for foreign-tax credit | |
| TDS on salary | Tax Paid → TDS-1 | VERIFY |
| If total income > ₹1cr | **Schedule AL** | asset/liability disclosure |
| Surcharge | Part B-TTI | 10% (>₹50L) auto |

> Persona B's genuinely hard bits: **Schedule FA for RSUs**, **112A grandfathering**, the **new-vs-old deduction math**, and **capital-loss offsetting order**. A consuming assistant should fill the `‹supply›` cells from the filer's own documents and validate the same way Persona A was validated.

---

## PART E — Gotchas & myth-busting (cross-cutting)

1. **Debt MF STCG ≠ 20%.** Public guides (incl. a News18 AY26-27 piece) say "other-asset STCG is 20%." Wrong for debt MF u/s 50AA — it's **slab** (box A5). The 20% is only 111A equity (A2).
2. **Table F must equal Schedule BFLA**, to the rupee, per quarter — else a hard validation error (this is the #2 error we hit).
3. **Capital Gains schedule isn't auto-added** — add it at *Select Schedule* or there's nowhere to enter gains.
4. **Secondary address** is a mandatory selection even if identical to primary.
5. **87A rebate does not apply to special-rate (111A/112A) tax** — a small tax survives even when slab tax is fully rebated.
6. **STT is never deductible** as a cost/expense in CG.
7. **Grandfathering** only for equity bought on/before 31-Jan-2018 (112A FMV column).
8. **Form 10-IEA** is only for business/profession filers opting out of new regime — salaried/CG filers pick old regime directly.
9. **RSUs/ESOPs of foreign employers ⇒ Schedule FA is mandatory** even if you sold nothing; non-disclosure carries heavy penalty.
10. **Round to ₹ and reconcile to the broker statement, not AIS** — AIS FMV rounding causes ₹1–₹10 drifts that trigger validation mismatches.

---

## PART F — Sources & maintenance

| Source | Use | Note |
|---|---|---|
| incometax.gov.in — ITR-2 online user manual | schedule list & flow | high-level; omits the new wizard/field detail |
| incometaxindia.gov.in — Schedule CG note | CG structure, grandfathering | updated May 2026 |
| CBDT ITR-2 JSON schema (from a filed return) | **exact field keys** | most authoritative for "where does it go" |
| taxguru.in / ClearTax / Quicko / Zerodha Varsity | worked examples | good but **verify — occasional errors** (see Part E #1) |

**Refresh cadence:** re-validate every AY before 1 June (utilities drop late May/early June; screens shift year-to-year). This index is a *snapshot as of July 2026*.

---
*v1 — covers ITR-2 for two personas. Both personas were subsequently validated on real filings; the behaviour findings live in the main ITR Portal Navigation Map (the companion file to this index).*
