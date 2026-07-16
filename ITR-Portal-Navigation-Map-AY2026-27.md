---
name: itr-portal-navigation-map
title: India ITR e-Filing Portal Navigation Map — AY 2026-27 (FY 2025-26) — ITR-1 / ITR-2 / ITR-3 / ITR-4, single file
description: >
  A single-file, field-level structural map of India's income-tax e-filing portal
  (incometax.gov.in) for Assessment Year 2026-27 (Financial Year 2025-26) — every screen,
  schedule, section, field label, captured dropdown, filed-return JSON key, validation trap,
  and flow-blocker, reconstructed from real filing sessions (a live ITR-2 filing, a live
  ITR-3 capture, and a filed ITR-2 return's JSON, July 2026). Covers ITR-1, ITR-2, ITR-3 and
  ITR-4 in one document: ITR-3 is the schedule superset for individuals, and where box
  numbering differs between forms this map gives both. Built for AI assistants (Claude,
  ChatGPT, Gemini, or any LLM agent) guiding a human through Indian income tax return
  e-filing. This is a DATED SNAPSHOT: the portal changes every assessment year — if the
  filing year is not AY 2026-27, treat this map as stale until re-verified against the live
  portal.
keywords: India income tax, ITR filing, incometax.gov.in, e-filing portal, ITR-1, ITR-2,
  ITR-3, ITR-4, AY 2026-27, FY 2025-26, Schedule CG, Schedule 112A, Schedule FA, capital
  gains, portal navigation, tax return India, AI tax assistant, new regime, old regime
as-of-date: 2026-07-04
assessment-year: 2026-27
forms-covered: ITR-1, ITR-2, ITR-3, ITR-4
license: CC BY 4.0
credit: Compiled by Kumar Adarsh from live e-filing sessions, with AI-assisted extraction.
  No personal data is contained in this file — labels and structure only.
---

# India ITR e-Filing Portal Navigation Map — AY 2026-27
### One file. What the income-tax e-filing portal (incometax.gov.in) asks, and where — across ITR-1, ITR-2, ITR-3 and ITR-4.

---

## §0 · Read this first (intent, scope, how to use)

**What this document IS.** A **navigation map of the live ITR portal as of 4 July 2026 (2026-07-04), for AY 2026-27 (FY 2025-26)**. It records the portal's *structure* — the sequence of screens, the schedules, the sections/sub-sections, the field labels, the filed-return JSON keys, and where each data point is asked. It is **one file covering all four individual forms**: ITR-3 is the **schedule superset** (it contains every ITR-1/ITR-2 schedule *plus* the business/profession + depreciation blocks), and **where a form numbers its boxes differently, this map gives every form's numbering side by side** (see §0.2 — this is the single most dangerous place to get it wrong).

**What this document is NOT.**
- ❌ **Not a "how to file" guide** and not tax advice. It does not tell anyone what to enter — only *what the portal is asking and where the box lives*. The tax logic must come from the consuming agent's own knowledge.
- ❌ **Not exhaustive.** Some schedules/endpoints were not deep-dived, and **most dropdown option-sets were never captured**. Fields marked **⚠** mean *"structure/options not captured — do not guess."*
- ❌ **Not permanent.** The portal **changes every assessment year** (new schedules, renumbered sections, reworded questions, changed rates). Treat everything here as a **dated snapshot**. A consumer must check the as-of date and, if the current AY ≠ 2026-27, assume drift and re-verify.

**How an agentic system should use this file.**
1. **Lead with your own tax knowledge** to decide *what* a given income/deduction item is and *what* it should map to.
2. **Use this map to reconfirm the portal's structure** — which schedule, which section, what the portal calls it, what depth of detail it wants — then guide the user step by step against the live screen.
3. **Match on the LABEL, not the number** (see §0.2). Box numbers shift between forms; labels are stable.
4. **Where this file is silent or marked ⚠ — do not fabricate.** Ask the user for a **screenshot of exactly what the portal is showing**, then proceed. Missing dropdown options, uncaptured sub-forms, and any AY-drift are the expected triggers for this.
5. **Treat portal pre-fill as a draft, not truth** — every figure must be reconciled to the user's own source documents (AIS, 26AS, broker statements, Form 16).
6. **Do not compress the labels.** When guiding a filer, quote schedule/section/field names in full, as written here. A shortened label is how a user gets lost on this portal.

**Provenance & privacy.** Built from PII-free extraction of session captures — **no personal values, names, PANs, or amounts** are recorded here; only labels and structure. Sources: **62 full-page captures of a live ITR-3 session**, a **live ITR-2 filing session (Jul 2026)** which contributed the behavioural findings (**⚑**), the **filed-return JSON schema of a completed ITR-2** which contributed the verbatim JSON keys, and the portal's own help PDFs + CSV templates. Field-level detail from the "Add item"/"Edit" pop-ups is woven **into its parent schedule** below.

**Legend.**
| Mark | Meaning |
|---|---|
| `[+Add]` | "+ Add Another" opens a detail pop-up |
| `[Edit/Del]` | card has Edit/Delete |
| `»X` | value auto-flows from schedule/section X |
| `ThisFormat` | verbatim key from the filed-return JSON schema |
| **⚠** | not captured / <90% confidence for this AY → **ask the user for a screenshot; do not guess** |
| **⚑** | live-portal behaviour or validation trap observed in a real filing (grayed field, transient error, flow-blocker, captured dropdown) |
| **FILL** | the filer types a number/choice here. Source of truth = their documents, not the pre-fill |
| **VERIFY** | portal pre-fills from AIS/26AS — check against documents, correct if wrong |
| **AUTO** | computed/flowed from another schedule. Read-only — just confirm |
| **SKIP** | not applicable to that persona — leave at 0 / unticked |
| `‹supply›` | needs the filer's own number |

**The golden rule of this portal:** *pre-fill first, then reconcile against the filer's own documents.* The pre-fill (from AIS + 26AS) is a starting draft — frequently ₹-off or mis-headed. Never assume it is right; never assume it is complete.

**The three source documents that drive everything:** **AIS** (income + TDS/TCS + SFT), **Form 26AS** (authoritative TDS/TCS), and the **broker/AMC Capital Gains Statement** (authoritative for gains — the portal's CG pre-fill is weak).

---

### §0.1 · Which form? (decide this before anything else)

| Form | For | Key trigger |
|---|---|---|
| **ITR-1 (Sahaj)** | Simple resident salaried | Salary + **one** house property + other sources; total income ≤ ₹50L; **no capital gains**; no foreign asset |
| **ITR-2** | Salaried/retired with investments | **Any capital gain** (shares, MF, property), OR >1 house property, OR total income >₹50L, OR **any foreign asset/income** — and **no** business/profession income |
| **ITR-3** | Business/profession | Any business or professional income — **including F&O and intraday trading**, freelancing, consulting; also partners in firms |
| **ITR-4 (Sugam)** | Presumptive | Presumptive business/profession u/s 44AD / 44ADA / 44AE in a simplified shell |

> **⚑ The most common mis-selection:** *"I sold shares, so I need ITR-3."* **No — selling shares/mutual funds is capital gains → ITR-2.** ITR-3 is only for **business** income. The line that actually matters: **delivery-based share/MF sales = capital gains (ITR-2)**; **intraday = speculative business** and **F&O = non-speculative business** (both ITR-3, via the Trading A/c + Schedule BP — *not* Schedule CG).
> **⚑ Holding a foreign asset (including RSUs of a foreign employer, or a foreign bank account) blocks ITR-1** and forces ITR-2 at minimum, even if nothing was sold.

---

### §0.2 · ⚑⚠ CRITICAL — Schedule CG box numbers differ between ITR-2 and ITR-3

**This is the single highest-risk item in this map.** ITR-3's Schedule CG contains a **slump-sale (§50B)** box at **A2 / B2** that **ITR-2 does not have**. Every box after it is therefore numbered **+1 in ITR-3 relative to ITR-2**.

An agent that reads an **ITR-3 box number to an ITR-2 filer sends them to the wrong box** (and vice versa). This error has been observed propagating into derived filing guides.

> ### **RULE: match the box by its LABEL, never by its number alone.**
> Labels ("Assets other than A1–A5…", "…u/s 112A") are stable across forms. **Numbers are not.**
> The full dual-numbering table is in **§C2 → Schedule CG**. Always read the number for the form the filer is actually on.

*Internal confirmation of the offset (why we are confident):* the box's own label reads **"assets other than A1–A5"** in **ITR-3** but **"assets other than A1–A4"** in **ITR-2** — the label counts the boxes above it, and the counts differ by exactly one. Independently, a live **ITR-2** screen was captured quoting **"A(I) → 2. …111A"** and **"B(I) → 3. …section 112A"**, matching the ITR-2 column below.

---

## PART A — Entry journey (screens *before* the schedules)

| # | Screen | What it is / what to do | Notes & persona logic |
|---|---|---|---|
| A1 | **Login** | PAN + password → Aadhaar-OTP | — |
| A2 | **e-File → Income Tax Returns → File Income Tax Return** | the menu path to start | — |
| A3 | **Assessment Year + Mode** | AY **2026-27**; Mode = **Online (Recommended)** / Offline | AY dropdown ⚠ (options not captured). *Online auto-pulls TDS/TCS from 26AS — the biggest error-saver for individual returns. The **offline Common Offline Utility** (Excel+macros → JSON) suits heavy ITR-2/ITR-3 with many schedules and local validation; an AI cannot run it, but **can** review a portal-exported pre-filled JSON and say exactly what to change.* |
| A4 | **Draft chooser** | "Start New Filing", or resume a saved draft | — |
| A5 | **Select Status** | **Individual** / HUF / Others | HUF & others differ |
| A6 | **Select ITR Form** | "Help me decide" *or* dropdown **ITR-1 / ITR-2 / ITR-3 / ITR-4** | See §0.1. Prefer the explicit pick over "Help me decide" |
| A7 | **Form landing page** | 3-step tracker: **1 Validate pre-filled → 2 Confirm Return Summary → 3 Verify & Submit** → "Let's Get Started" | Same chrome for all forms |
| A8 | **New-regime modal** | Notice: new regime is default; lists deductions lost under it (HRA, LTA, 80C/D/U/E/G/TTA/TTB & Ch VI-A). "OK" | Dismissing it does **not** choose a regime — the actual choice is in Filing Status (§C1) |
| A9 | **Reason for filing** ("Please answer the following questions…") | Radio: **"Taxable income is more than basic exemption limit"** / Seventh-Proviso 139(1) (4 sub-checkboxes: >₹1cr deposits, >₹2L foreign travel, >₹1L electricity, clause (iv)) / Others | **⚑ Most filers = the first radio.** The Seventh-Proviso options are ONLY for people **below** the exemption limit who are forced to file. Picking a Seventh-Proviso radio when income is above the limit is a real, observed mis-selection |
| A10 | **Select Schedule** (Add/Delete Schedules) | 7 category tabs; **58 schedules** for ITR-3, mandatory ones pre-ticked. Tick/untick → Continue | **⚑ LOAD-BEARING — see §E.** Tick **every** schedule the filer will use. **Schedule Capital Gains is NOT auto-added.** Untick Salary if no salary; untick ESOP/AMTC if N/A |
| A11 | **Schedule questions wizard** | **General Info** (Form 10-IEA applicable? Y/N) · **Salary Exemption** · **Business** *(ITR-3/4 only)* · **Deduction**. Or "Skip Questions" | Answering switches the right fields on. No salary ⇒ all Salary-Exemption = No. New regime ⇒ Deduction questions (80CCD(2)/80CCH) usually No. **⚑ Salary-Exemption sub-questions:** 10(14)(i)/Rule 2BB(1) Y/N · 10(14)(ii)/Rule 2BB(2) Y/N · **HRA = `Metro`/`Non-Metro` toggle** (not Y/N — sets the 50%/40% cap and drives the 10(13A) computation) · LTA 10(5)/Rule 2B Y/N · 10(17) MP/MLA/MLC Y/N · SC/HC-judge exempt Y/N · any other Y/N |
| A12 | **Return Summary** | The schedule checklist; Confirm each in order | Fill order = Part C below |

> **⚠ Order of A10 vs A11 — sources disagree.** The live **ITR-3** capture showed **Select Schedule → questions wizard**; the **ITR-2** index recorded **questions wizard → Select Schedule**. It may differ by form, or have changed between captures. **Both screens appear between "Reason for filing" and "Return Summary", and both must be completed** — take the actual order from the live screen. Nothing else depends on which came first.
>
> **The #1 silent failure:** finishing A9–A11 without adding **Schedule Capital Gains**. If the Return Summary (A12) doesn't list it, go back to *Select Schedule → Add/Delete Schedules*.

---

## PART B — Schedule inventory (the 58, by category tab) + per-form coverage

| Tab (ITR-3 count) | Schedules |
|---|---|
| **General (1)** | Part A-Gen · *(5A optional)* |
| **Income (14)** | Salary · House Property · **CG** · 112A · **VDA** · 115AD(1)(b)(iii) proviso (NR) · Other Sources · SPI · SI · **IF** (partnership firms) · EI · PTI · FSI · TR |
| **Business (11)** | Part A-**BS** (Balance Sheet) · **MA** (Manufacturing) · **TA** (Trading) · Part A-**P&L** · Part A-**OI** · Part A-**QD** · **BP** · ESR · ICDS · TPSA · GST |
| **Depreciation (4)** | **DPM-DOA** · DEP · DCG · UD |
| **Deduction (17)** | 10AA · 80G · 80GGA · RA · 80-IA · 80-IE · 80D · 80C · 80DDB · 80E · 80EE · 80EEA · 80EEB · 80U · 80DD · 80GGC · **VI-A** (aggregator) *(+80GG, 80IAB/IB/IBA/JJA/JJAA/QQB/RRB, 80TTA/TTB, 80CCH live inside VI-A)* |
| **Tax (4)** | Part B-**TI** · Part B-**TTI** · **Tax Paid** (TDS/TCS/advance) · ESOP (tax deferred) |
| **Others (7)** | CYLA · BFLA · CFL · AMT · AMTC · **FA** · AL |

**Per-form coverage — all forms are a subset of the above:**
| Form | Has | Drops |
|---|---|---|
| **ITR-3** | everything (the superset) | — |
| **ITR-2** | General · Income (minus IF) · Deduction · Tax · Others | **the whole Business + Depreciation tabs**, and **Schedule IF**. ⚠ **Also renumbers Schedule CG — see §0.2** |
| **ITR-1** | Salary + **1×** House Property + Other Sources + limited VI-A + Tax Paid + Part B-TI/TTI | everything else; **cannot** be used with capital gains or a foreign asset |
| **ITR-4** | the presumptive P&L blocks (44AD/44ADA/44AE) in a simplified shell | the full books-of-account Business tab |

> **Coverage claim:** this map + the dual box numbering in §0.2/§C2 span the whole individual universe. **ITR-1 and ITR-4 need no separate deep capture** — ITR-1's screens are a strict subset of ITR-2's, and ITR-4's presumptive blocks are captured in §C3 (P&L items 61–65).

---

## PART C — Schedule field map (detail pop-ups woven in per schedule)

### C1 · Part A – General Information (`PartA_GEN1`)

- **Personal Info** `[Edit]` — **VERIFY**: First/Middle/Last name, PAN, DOB/Formation, **Date of commencement of business** *(ITR-3/4; leave blank otherwise)*, Aadhaar. *From the profile; if wrong, correct it in Profile, not here.*
- **Contact** `[Edit/Del]` — **FILL**: Primary address · **"secondary address same as primary?"** · Secondary address (`SecondaryAdd`, `AlternateAddress`) · Std/ISD · Primary/Secondary email · Primary/Secondary mobile
  - **⚑ FLOW-BLOCKER: the secondary address is blank & mandatory; if left empty the return silently STALLS at final submit** (confirmed on two separate filings). Tick **"same as primary"** to clear it. It is a *mandatory selection* even when identical to primary.
- **Filing Status** — **FILL** each:
  - **Due date** ⚠(dropdown) · **Filed u/s** (`ReturnFileSec`; `11` = 139(1) on/before due date) [139(1)/139(4)/139(5)/92CD/119(2)(b)/**139(8A)**] · Filed in response to notice u/s [139(9)/142(1)/148/153C]
  - **Income from business/profession? Y/N**
  - **Regime** (`OptOutNewTaxRegime`) — portal asks *"opting for new regime?"* → **Yes** to stay new; or *"opt out?"* → **No**. To choose **OLD**: opt out = Yes (`OptOutNewTaxRegime = Y`). **⚑ For a non-business (ITR-1/2) filer this is just a single Yes/No — Form 10-IEA (ack no + AY) is required ONLY when business income is present.**
  - **Residential status** (`ResidentialStatus`, `ConditionsResStatus`; 2 dropdowns) — **⚑ blank by default, must be actively set.** `RES` + condition `1` ("182+ days") is the ordinary-resident path. ⚠ *The full option-set was not captured — a filer qualifying on a different basis (e.g. the "60 days + 365 days in preceding 4 years" test, or an RNOR/NR status) must screenshot this dropdown.*
  - Seventh-proviso 139(1)? · 115H benefit? · Portuguese 5A? · Representative assessee? · **Director in company? · Partner in firm? · Held unlisted equity shares? · FPI?** · NR PE/SEP in India · IFSC unit? · **Foreign asset** (`AssetOutIndiaFlag`)
  - **⚑ ALL these Y/N radios are UNSET by default; every one must be answered (usually No) before the section proceeds.**
  - **⚑ The foreign-asset flag drives Schedule FA** — set it Yes for **any** foreign asset, including RSUs/ESOPs of a foreign employer and foreign bank/broker accounts.
  - **LEI** — mandatory if refund ≥ ₹50 crore
- **Audit Information** *(ITR-3/4)*: 44AA liable? · declaring only u/s 44AE/44B/44BB/44AD/44ADA/…? · **turnover range** (≤₹1cr / >₹1cr–₹10cr / >₹10cr) · **44AB audit liable?** · 92E audit? · other audit `[+Add]`
- **Nature of Business** `[+Add]`⚠ *(ITR-3/4)* — business code + %; dropdown options not captured
- **Bank Details** `[+Add]` — **FILL**: account + "Validated" tag + **"Nominated for Refund"** toggle (`UseForRefund`); **≥1 must be pre-validated**; tick exactly one for refund

### C2 · Income schedules

#### Schedule Salary (`ScheduleS`)
One card per employer `[Edit/Del]`, `[+Add]` for more. **⚑ Do not merge employers — each card's total must match what that payer reported.**

*Add-employer detail:* name · **nature of employer** (dropdown — **⚑ `Others` is the correct value for a private-sector company**) · TAN (mandatory if TDS; leave blank for a foreign employer with no Indian TDS) · address block (town/city, state ⚠, pin); **a. 17(1) salary** · **b. 17(2) perquisites** (incl. **RSU/ESOP perquisite 17(2)(vi)** — VERIFY, taxed at *vesting*, FMV − exercise price; already in Form 16 if domestic payroll) · **c. 17(3) profit-in-lieu** · **d./e. 89A retirement a/c** (country + amount) · f. relief-reversal → **gross salary**.

- **⚑ 17(1) entry:** pre-fill lumps the whole 17(1) into one line; split it via `[+Add]` rows. A per-row error (*"amount cannot be less than the salary reported by your employer"*) shows under **every** row while entering — it is **transient and clears once ALL rows are entered and their sum equals the employer 17(1) total**; then Save works. **Don't stop at the per-row errors.**
- **⚑ "Nature of salary" (17(1)) — full 18-option dropdown:** Select · Basic Salary · Dearness Allowance (DA) · Conveyance Allowance · House Rent Allowance (HRA) · Leave Travel Allowance (LTA) · Children Education Allowance (CEA) · Other Allowance · **The contribution made by the Employer towards pension scheme as referred u/s 80CCD** · Amount deemed to be income under **rule 6 of Part-A of Fourth Schedule** · …**rule 11(4) of Part-A of Fourth Schedule** *(taxable recognised-PF withdrawal)* · Annuity or pension · Commuted Pension · Gratuity · Fees/commission · Advance of salary · Leave Encashment · Others.
- **⚑ Perquisites 17(2) / profit-in-lieu 17(3)** seed a blank row with a **mandatory Nature dropdown — if the value is ₹0, DELETE the empty row or it errors.**
- **⚑ HRA 10(13A) trap:** "**3. Less: Allowances exempt u/s 10**" shows the 10(13A) line **₹0 and non-editable — that is NOT where you enter HRA.** The real entry is a **separate expandable block "Section 10(13A) House Rent Allowance" just below Section 3**: place of residence (**Metro/Non-Metro**) · rent paid · salary as per 17(1) (Basic+DA) → exempt computes. **"Actual HRA received" auto-fills from the 17(1) HRA line you tagged above** — so that tag must equal the real HRA. On Confirm the eligible-exempt flows up into the read-only Section-3 line. *HRA exemption = least of (actual HRA / rent − 10% salary / 50% (metro) or 40% of salary). **Old regime only.***
- **Other Section-10 exemptions** entered in the same Section-3 block — e.g. **10(10AA) leave encashment** *(still exempt under the new regime; needs its own "Leave Encashment" row tagged in 17(1) so the exemption attaches)*.
- **Deduction u/s 16** — **AUTO/FILL**: (ia) standard deduction **₹50,000 (old) / ₹75,000 (new)**, applied **once** against combined salary (not per card) · (ii) entertainment · (iii) professional tax → **Income chargeable under "Salaries"**.

#### Schedule House Property (`ScheduleHP`)
| Field | JSON key | Action | Notes |
|---|---|---|---|
| Let-out / SOP / deemed let-out | `ifLetOut` | FILL | `L` = let out |
| Owner share % + co-owners | `AsseseeShareProperty`, `PropCoOwnedFlg` | FILL | **Co-owned ⇒ split rent & TDS by share** |
| Tenant name + PAN | `TenantDetails` | FILL | Needed when rent TDS u/s 194IB exists |
| Gross annual value (rent) | `AnnualLetableValue` | VERIFY | From 26AS/AIS 194IB |
| Municipal taxes paid | `LocalTaxes` | FILL | Reduces NAV — **only if actually paid** |
| 30% standard deduction | `ThirtyPercentOfBalance` | AUTO | = 30% of NAV |
| Interest on borrowed capital 24(b) | `IntOnBorwCap` | FILL | Home-loan interest; **let-out = no cap; SOP = ₹2L cap (old regime)** |
| Income from HP | `IncomeOfHP` | AUTO | = NAV − 30% − interest |

*(ITR-1 allows one property only; ITR-2/3 allow multiple.)*

#### Schedule CG (Capital Gains) (`ScheduleCGFor23`) — **the hard one**
Segregated by asset type **and** rate. Consolidate per type (except land/building = per property).

> ### ⚑⚠ **BOX NUMBERS DIFFER BY FORM — read §0.2 first.**
> **ITR-3 inserts a slump-sale (§50B) box at A2/B2 that ITR-2 does not have, shifting every later box +1.**
> **Match on the label. Read the number from the column for the form the filer is on.**

**A. Short-Term (`ShortTermCapGainFor23`)**

| What it's for | **ITR-2 box** | **ITR-3 box** | JSON key | Rate | Action |
|---|---|---|---|---|---|
| Sale of **land/building** | **A1** | **A1** | — | slab | per-property; SKIP if none |
| **Slump sale** (Rule 11UAE FMV) `[Edit/Del]` | *n/a* | **A2** | — | slab | ITR-3 only |
| **Equity shares / equity-oriented MF, STT paid → 111A** | **A2** | **A3** | `EquityMFonSTT` (`MFSectionCode = 1A`) | **20%** | FILL |
| 115AD securities (NR) | A3 | A4 ⚠ | `NRISecur115AD` | — | SKIP (residents) |
| (reserved / unused) | A4 | A5 ⚠ | — | — | SKIP |
| **Assets other than the above** — **incl. DEBT MF (50AA)**, gold, unlisted | **A5** *(label: "other than A1–A4")* | **A6** *(label: "other than A1–A5")* | `SaleOnOtherAssets`, `FullValueConsdRecvUnqshr`/`FullConsideration`, `DeductSec48`/`AquisitCost` | **slab** | FILL |
| Deemed STCG (CGAS withdrawals) | A6 | A7 | `AmtDeemedStcg` | — | SKIP unless CGAS |
| Pass-through STCG »PTI (20/30/applicable) | A7 | A8 | `PassThrIncNatureSTCG` | — | SKIP |
| DTAA (NR) | A8 | A9 | — | — | SKIP |
| **Buyback capital loss** `[+Add]` | A(A) | A(A) | — | — | SKIP |
| **Total STCG** | **A9** | **A10** | `TotalSTCG` | — | AUTO |

- **⚑ The 111A box is typed INLINE on the CG page** — captured verbatim on a live **ITR-2** screen as *"**A(I) → 2. …111A (For others)**"*: full value of consideration · cost · expenditure → balance → total. It is **not** a separate schedule (unlike 112A). *(On ITR-3 the same box sits at A3.)*
- **⚑ DEBT MF STCG belongs in the "assets other than…" box (ITR-2 A5 / ITR-3 A6) at SLAB rate — NOT in the 111A box at 20%.** See §E myth #1.
- **"Other assets" box detail (captured):** unquoted-share §50CA block (a i–iii) · ii full value (other than unquoted) · §48 deductions (cost of acquisition / improvement / transfer expense) · c balance · d **94(7)/94(8) wash-sale add-back** · e deemed STCG on depreciable »DCG · f §54G/54GA · g STCG
- **Land/building box detail (captured):** date of purchase · date of sale · ai full value of consideration · aii **stamp-duty value** · **aiii §50C value** [if aii ≤ 1.10×ai → take ai, else aii] · b48 cost of acq / improvement / transfer expense · c balance · d §54B/54G/54GA (section ⚠ + amount) · e STCG · **f buyer block** [name · PAN · Aadhaar · %-share · amount · property address · country ⚠ · state ⚠ · pin] `[+Add]`

**B. Long-Term (`LongTermCapGain23`)**

| What it's for | **ITR-2 box** | **ITR-3 box** | JSON key | Rate | Action |
|---|---|---|---|---|---|
| **Land/building** | **B1** | **B1** | — | 12.5% (or 20%+indexation if acquired ≤22-Jul-2024 — portal computes the lower) | per-property |
| **Slump sale** | *n/a* | **B2** | — | — | ITR-3 only |
| Listed securities / ZCB / GDR — 112(1) / 115ACA | B2 | B3 | — | 12.5% | SKIP unless held |
| **Equity/eq-MF STT → 112A** (via **Schedule 112A**) | **B3** | **B4** | `SaleOfEquityShareUs112A` | **12.5% over ₹1.25L exempt** | FILL Schedule 112A |
| Other 112 / 115AD / NR boxes | B4–B7 | B5–B8 ⚠ | — | — | SKIP (residents) |
| **Other assets** (debt LTCG, unlisted, gold LT) — §48 deductions; §54D/54F/54G/54GA | **B8** | **B9** | — | 12.5% | FILL if any |
| Deemed LTCG | B9 | B10 | — | — | SKIP |
| Pass-through LTCG (112A / other) | B10 | B11 | — | — | SKIP |
| DTAA | B11 ⚠ | B12 | — | — | SKIP |
| **Buyback LT loss** | B(A) | B(A) | — | — | SKIP |
| **Total LTCG** | **B12** | **B13** | `TotalLongTerm` | — | AUTO |

- **⚑ The 112A box is NOT typed on the CG page.** Captured verbatim on a live **ITR-2** screen: under *"**B(I) → 3. …section 112A**"*, the sub-field **"a. LTCG u/s 112A (column 14 of Schedule 112A)"** is **grayed ₹0 with a "View Schedule 112A" link**, and auto-fills from the **separate Schedule 112A**. On Confirm it flows B(I).3.a → C1 → C3 (and feeds §54F). *(On ITR-3 the same box sits at B4.)*
- **Land/building LT detail (captured):** as the ST land/building box **plus** the post-Budget-2024 **dual computation** — bia cost-with-indexation & bib improvement-with-indexation (**only for residents where acquisition ≤ 22-Jul-2024**); computes **eiA tax @12.5% (no index)** vs **eiB tax @20% (with index)** and ignores the excess (lower-of-two); §54/54B/54D/54EC/54F/54G/54GA deduction; buyer block as above.

**C. Totals**
- **C1** sum (`SumOfCGIncm`) · **C2** VDA »Sch VDA (`IncmFromVDATrnsf`) · **C3** income under Capital Gains
- **⚑ C3 shows LTCG at GROSS; the ₹1.25L 112A exemption is applied later in Schedule SI** — a below-threshold 112A gain still appears in C3 but adds ₹0 tax.

**D. Deductions vs CG** — 54 / 54B / 54D / 54EC / 54F / 54G / 54GA / 115F — each `[+Add]`⚠(reinvestment detail not captured). FILL only if reinvested; else SKIP.

**E. Set-off of current-year losses** (`CurrYrLosses`) — AUTO table; *"edit auto-populated?"* → **No** unless the filer knows better. Rule: **STCL sets off against STCG *and* LTCG; LTCL only against LTCG.**

**F. Accrual/receipt quarter table** (`AccruOrRecOfCG`) — **FILL, mandatory, drives 234C.** One row per **rate** (not per box — *this table does not shift between forms*):

| F row | JSON key | Feed from |
|---|---|---|
| STCG @ 20% | `ShortTermUnder20Per` | the **111A** box (ITR-2 A2 / ITR-3 A3) |
| STCG @ 30% | `ShortTermUnder30Per` | rarely used |
| **STCG applicable/slab** | `ShortTermUnderAppRate` | the **other-assets** box (ITR-2 A5 / ITR-3 A6) — debt MF etc. |
| STCG DTAA | `ShortTermUnderDTAARate` | NR |
| **LTCG 12.5%** | `LongTermUnder12_5Per` | the **112A** box (ITR-2 B3 / ITR-3 B4) + other-assets LT |
| LTCG DTAA | — | NR |
| VDA 30% | — | crypto |

Quarter columns: `Upto15Of6` (Upto 15/6) · `Upto15Of9` (16/6–15/9) · `Up16Of9To15Of12` (16/9–15/12) · `Up16Of12To15Of3` (16/12–15/3) · `Up16Of3To31Of3` (16/3–31/3) — put each gain in the quarter its **sale date** falls in.

- **⚑ FLOW-BLOCKER: the table REJECTS negatives**, and at final validation checks that **each row's five-quarter sum equals the matching BFLA figure** (STCG@20% → BFLA 3iii; LTCG@12.5% → BFLA 3vii) — else a blocking **"Category of Defect A"** error: *"In Schedule CG, Table F Sl. No. 1 the breakup of all the quarters is not equal to the value from item 3iiib of schedule BFLA."*
- **Cause:** a net gain made of a gain in one quarter and a **loss in a later quarter** can't be entered as a negative — the negative is dropped and the row no longer sums to BFLA.
- **⚑ Fix:** book the **net taxable figure for that rate as a single non-negative value in ONE quarter** (last quarter 16/3–31/3 is safest for 234C). All-positive rows may stay split across quarters.

#### Schedule 112A — *equity LTCG, grandfathering*
Per-scrip grid via **Upload CSV / Download CSV Template** or `[+Add]`. Feeds the CG 112A box (ITR-2 B3(a) / ITR-3 B4(a)).

Editable **inputs**: 1a acquired **before/after 31-Jan-2018** (`BE`/`AE`) · 2 ISIN · 3 name · 4 units · 5 sale price/unit · 8 actual cost · 10 FMV/unit as on 31-Jan-2018 · 12 transfer expense.
Auto-derived (**grayed**): 6 full value (=4×5) · 7 cost (higher of 8/9) · **9 lower of 6 & 11** (grandfathering) · 11 total FMV (=4×10) · 13 total deductions (=7+12) · **14 balance (=6−13)** → the CG 112A box.

- Cost taken = *higher of actual cost and (lower of 31-Jan-2018 FMV and sale value)*. **Post-2018 buys → consolidated is fine; pre-2018 → scrip-wise mandatory.** First **₹1,25,000** of net 112A LTCG is exempt; excess @ **12.5%**.
- **⚑ "Name" auto-populates the registered name from the ISIN** (e.g. INE406A01037 → "AUROBINDO PHARMA LIMITED").
- **⚑ CSV upload has strict formatting rules and rejection traps — full verbatim rules + the procedure that works are in APPENDIX H.**

#### Schedule VDA — crypto/NFT
`[+Add]`⚠(per-transaction pop-up not captured); A. business-income total, B. capital-gain total. Cost + sale, **no expenses, no loss set-off, flat 30%**. SKIP unless traded.

#### Schedule Other Sources (`ScheduleOS` → `IncOthThanOwnRaceHorse`)
- **§1 gross-normal** `[Edit/Del]`⚠ — dividends (a i–iii); interest (b i–ix); 56(2)(x); rental of machinery; other:

| Field | JSON key | Action | Notes |
|---|---|---|---|
| Interest — savings bank | `IntrstFrmSavingBank` | VERIFY | |
| Interest — deposits/FD | `IntrstFrmTermDeposit` | VERIFY | |
| Interest — **on income-tax refund** | `IntrstFrmIncmTaxRefund` | VERIFY | **the sneaky extra line the pre-fill adds** |
| Dividends (gross) | `DividendGross` | FILL | quarterly split needed for 234C |

- **§2 special-rate** `[Edit/Del]` — 115BB winnings, PF 111, others, DTAA
- **§3 deductions u/s 57** (e.g. 33⅓% of family pension; interest expense) · **§4 not-deductible u/s 58** · **§5 chargeable u/s 59** · **§8 race horses**
- **§10 quarterly accrual** — dividends/winnings by section (only dividends/winnings need this; interest does not)
- **80TTA/80TTB** live in Schedule VI-A, not here — **new regime: none. Old regime: 80TTA ₹10k (savings) / 80TTB ₹50k (seniors).**

#### Schedule SPI · IF · EI · PTI · FSI · TR
- **SPI** `[+Add]`⚠ — clubbing of spouse/minor income
- **IF** `[+Add]`⚠ — partnership firms (**ITR-3 only**)
- **EI** — exempt income: interest, agri 2i–2v, others `[+Add]`, DTAA `[+Add]`, PTI. *(PPF interest, exempt LTCG, agri >₹5k)*
- **PTI** `[+Add]`⚠ — 115U/UA/UB pass-through
- **FSI** ⚠(page not captured) — **foreign source income**; per country: country code · income from outside India by head · tax paid outside India · relief claimed. **Mandatory for an ROR with foreign income.**
- **TR** ⚠(page not captured) — **tax relief / foreign tax credit**; requires **Form 67 filed before the return**. *FTC exists only for foreign tax **actually and finally paid** — where foreign withholding is fully refunded by that country, there is no FTC and Form 67 is not filed.*

#### Schedule SI (special-rate income)
AUTO (flows from CG/OS). Per-row **"Section/Description" dropdown** mapping each special income to its rate; *"edit auto-populated?"* → Y/N.
- **⚑ SI is where the ₹1.25L 112A LTCG exemption is applied** — a below-threshold 112A gain appears at code **2A / 12.5% with tax ₹0**; STCG appears at code **1A / 20%**.
- *This is the **one dropdown whose full option-set was captured** (~69), preserved here in full:*
> **Resident-relevant:** 111 PF accumulated balance · **111A STCG (STT) @20** · **112 LTCG others @12.5** · **112A LTCG equity (STT) @12.5** · 112(1)(c)(iii) LTCG unlisted (NR) @12.5 · 115BB lottery/races/gambling @30 · 115BBJ online games @30 · **115BBH VDA-capital-gains @30 · 115BBH_BP VDA-business @30** · 115BBE §68–69D @60 · 115BBF patent (BP/OS) @10 · 115BBG carbon credits (OS/BP) @10.
> **Non-resident / FII:** 115A(1)(a)(i) dividends fx-units @20 · 115A(1)(a)(A) dividend IFSC/80LA @10 · 115A(1)(a)(ii) interest govt/Indian-concern fx @20 · 115A(1)(a)(iia) interest infra-debt-fund @5 · 115A(1)(a)(iiaa/iiab/iiac) 194LD/194LBA incomes @5 · 115A(1)(a)(iii) units fx @20 · 115A(1)(b) royalty/FTS @20 · 115AC(1)(a) bond interest @10 · 115AC(1)(c) LTCG bonds/GDR @12.5 · 115ACA(1)(a) GDR dividends (resident employee) @10 · 115ACA(1)(b) LTCG GDR (resident) @12.5 · 115AD(1)(i) FII income @20 · 115AD(1)(ii) FII STCG (non-111A) @30 · 115AD(1)(b)(iii) FII LTCG (non-112A) @12.5 · 115AD(1)(b)(iii) proviso NR-112A @12.5 · 115AD(1)(b)(ii) proviso FII-111A @20 · 115BBA NR sportsman/entertainer @20 · 115E(a) NRI investment income @20 · 115E(b) NRI fx-asset LTCG @12.5.
> **DTAA:** STCG / LTCG / other-source income chargeable at special rates as per DTAA. **PTI variants** (rows 46–69): pass-through mirrors — STCG @20/@30, LTCG @12.5 (112A / other), and PTI versions of the 115A/AC/ACA/AD/BBA/BBG/E items at their listed rates.

### C3 · Business schedules (**ITR-3 / ITR-4 only**)
- **Manufacturing A/c**: opening stock (RM/WIP), purchases, direct wages, direct expenses (carriage/power/other), factory overheads → cost of goods produced; closing stock
- **Trading A/c**: revenue from operations (sales/gross receipts/duties), closing stock; opening stock, purchases, direct expenses `[+Add]`, duties & taxes (CGST/SGST/IGST/UTGST/customs/excise/VAT/…), cost of goods from Mfg → **gross profit**; **12a-d intraday & F&O turnover/income**
- **P&L**: credit/debit `[Edit/Del]`; net profit → provisions (current/deferred tax) → profit after tax → appropriations; **Presumptive (= the ITR-4 core)**: **61 §44AD** (turnover ≤₹2cr/₹3cr; 6% digital / 8% cash) `[Edit/Del]` · **62 §44ADA** (professionals ≤₹50L/₹75L; 50%) · **63 §44AE** (goods carriage per-vehicle) · **64 no-books** case · **65 speculative**
- **OI (Other Information)**: accounting method ⚠(dropdown; e.g. Mercantile); change in method Y/N; 145A/ICDS profit adjustments; closing-stock valuation method ⚠(RM & finished goods dropdowns) + change Y/N; **§5 amounts not credited to P&L** (28-scope items, proforma credits, escalation claims, other income, capital receipt); **disallowances captured clause-wise:** **§36** (a–r: 36(1)(i) insurance, (ib) staff health, (ii) bonus/commission, (iii) interest on borrowed capital, (iiia) discount on ZCB, (iv) recognised PF/superannuation, (iva) NPS, (v) gratuity fund, (va) employees' contribution not paid by due date, (vii) bad debts, (viia) provision for bad debts, (viii) special reserve, (ix) family planning, (xv) STT, (xviii) MTM loss per ICDS) · **§37** (a–i: capital/personal/non-business, 37(2B) political-publication ad, penalty/fine for law violation, offence/prohibited, contingent liability, other) · **§40** (8A: (a)(i) Ch-XVII-B non-compliance, (ia), (ib), (iii), tax on profits (ii)/(iia)/(iib), partner interest/remuneration (b)/(ba)) + **8B** prior-year §40 now allowable · **§40A** (2(b), 3 cash, 7 gratuity, 9 fund/trust) · **§43B** (a–h: tax/duty/cess, PF/superannuation/gratuity, bonus/commission, interest to PFI/State-corp/NBFC/bank, leave encashment, Railways, MSME) — both **item 10 'allowable this year'** and **item 11 'disallowable'** · **§33AB/33ABA** deemed profits · §41 · prior-period net · §14A · MSMED §23 interest · §92CE(2A) option Y/N
- **QD (Quantitative Details)**: trading / raw-materials / finished-products `[+Add]` each (audit cases)
- **BP (Computation)**: A business (non-spec/non-specified) `[Edit/Del]`; B speculative (39–42); C specified business §35AD (43–48) `[+Add]`; D total PGBP; E intra-head set-off table
- **ESR** §35/35CCC/35CCD table · **ICDS** (I–X net effect) · **TPSA** §92CE ⚠(page not captured) · **GST** turnover `[+Add]`

### C4 · Depreciation (**ITR-3 only**)
- **DPM-DOA**: block-wise WDV tables — DPM (P&M rates 15/30/40/45%, 21 cols) & DOA (other assets: land nil, building 5/10/40%, furniture, intangibles, ships, 18 cols): opening WDV, additions ≥/<180 days, sale realisation, dep at full/half rate, additional dep, §38(2) disallowance, **§50 capital gains**, closing WDV *(wide tables; right-edge columns were off-screen in capture — treat column list as indicative)*
- **DEP** summary »DPM/DOA · **DCG** deemed CG on sale of depreciable blocks »DPM/DOA · **UD** unabsorbed dep & §35(4) `[+Add]`

### C5 · Deductions (Chapter VI-A + standalone detail schedules) (`ScheduleVIA`)

**What survives which regime** (the single biggest planning lever):
| Section | For | Old-regime cap | New regime? |
|---|---|---|---|
| 80C | LIC, ELSS, PF, PPF, home-loan principal, tuition | ₹1,50,000 | ❌ |
| 80CCD(1B) | **NPS self** (extra) | ₹50,000 | ❌ |
| **80CCD(2)** | **Employer NPS** | 10%/14% of salary | ✅ **(the only VI-A item that survives)** |
| 80D | Health insurance | ₹25k self / ₹50k senior | ❌ |
| 80DD / 80DDB / 80U | Disability / illness | varies | ❌ |
| 80E | Education-loan interest | no cap, 8 yrs | ❌ |
| 80EEA / 80EEB | Home-loan / EV-loan interest | ₹1.5L / ₹1.5L | ❌ |
| 80G / 80GGA / 80GGC | Donations | 50/100% w/ limits | ❌ |
| 80TTA / 80TTB | Savings / senior interest | ₹10k / ₹50k | ❌ |
| **80CCH** | Agnipath Scheme | — | ✅ |

**VI-A aggregator page** (`[Edit/Del]` per row): **Part B** 80C, 80CCC, **80CCD(1), 80CCD(1B)** (PRAN sub `[+Add]`), **80CCD(2)**, 80D, 80DD, 80DDB, 80E, 80EE, 80EEA, 80EEB, **80G** (»Sch 80G), 80GG, 80GGC · **Part C** 80-IA/IAB/IB/IBA/IE/JJA/JJAA/QQB/RRB · **Part CA & D** 80TTA, 80TTB, 80U, **80CCH**.

- **⚑ Direct-entry vs read-only mirrors:** on the VI-A page you type directly into **80CCD(1B)** (+PRAN) and **80TTA** (and 80TTB for seniors); but **80C, 80D, 80G, 80GGA rows are grayed/read-only totals fed from their OWN standalone schedules** — you **cannot** type into the grayed VI-A box.
- **⚑ The 80C trap (can cost a full reset):** 80D/80G/80GGA cards show *"Please fill schedule 80X… auto-populated from schedule"*, **but the 80C card is MISSING that hint** — so filers naturally try to type into the grayed 80C box and stall. Its Edit page shows only two grayed fields — no breakup, no Add. **Fix:** open the standalone **"80C" schedule** from *Select Schedule / Return Summary* (**tick it in the schedule-selection step first** — an un-ticked schedule never appears), enter the breakup (e.g. PF) → the grayed VI-A 80C row fills and caps at ₹1.5L. **⚑ Symptom of a missing 80C: a spurious "amount payable" + 234B/234C interest at the very end; once 80C is in, both vanish.**
- **⚑ Under the new regime almost all of VI-A is disabled/greyed — that is expected, not a bug.** The 80C standalone-schedule trap only bites under the **old** regime.

**Schedule 80G** — 4 buckets **A** (100% no limit) / **B** (50% no limit) / **C** (100% subject to limit) / **D** (50% subject to limit), each `[+Add]`.
*Add-donee detail (captured):* **PAN of donee** · name · address (city/town/district, state ⚠, pin) · donation in cash · donation in other mode · total (computed) · eligible amount (computed) · transaction reference (UPI/cheque/IMPS/NEFT/RTGS) · IFSC — **Section D also has an ARN (Donation Reference Number)** field.

**Other (standalone) deduction schedules** — 80C, **80D** (self/family preventive + senior-parent medical), 80E/80EE/80EEA/80EEB/80GGC/80GGA/RA/10AA/80-IA/80-IE (per-state Assam→Sikkim) all `[+Add]`⚠(row detail not captured); **80U / 80DD** (disability nature/type ⚠dropdowns, amount, Form 10IA date+ack, UDID, dependent PAN/Aadhaar for 80DD).

### C6 · Tax

- **Part B-TI** — **AUTO**: salaries »S, HP »HP, PGBP, capital gains, other sources → total head income; CYLA/BFLA set-off »; GTI; special-rate income; Ch VI-A ded; **total income**; agri for rate; CFL carry-forward. "Show Details" expanders.
- **Part B-TTI** — **AUTO**, but confirm every line: tax on total income → **87A rebate** → surcharge → **cess 4%** → §115JD AMT credit »AMTC → tax relief → interest & fee (**234A/234B/234C, 234F**) → aggregate liability → **Taxes Paid** »Tax Paid → **amount payable / refund**.
  - **87A rebate:** new regime = full rebate if total income ≤ **₹12L**; old = ₹12,500 if TI ≤ ₹5L. **⚑ The 87A rebate does NOT apply to special-rate (111A/112A) tax** — a small tax survives even when the slab tax is fully rebated.
  - **Surcharge:** 10% (>₹50L), 15% (>₹1cr), … — auto.
  - **234B** does not arise if TDS ≥ 90% of the assessed tax; **234C** is driven by the CG Table-F quarter split.
  - **⚑ Q14 — foreign-asset declaration Y/N** — must be **Yes** for any foreign asset, or Schedule FA won't validate.
- **Tax Paid** (each section: Upload CSV / Download Template / `[+Add]` / `[Edit/Del]`; TDS-2 has a **Modified/Existing flow** toggle):

| Schedule | For | JSON key | Fields |
|---|---|---|---|
| **TDS-1** | TDS on **salary** (Form 16) | `ScheduleTDS1` | TAN of employer · name of employer · income chargeable under Salaries · total tax deducted |
| **TDS-2** | TDS on **other income** (Form 16A/26AS — **FD 194A**, **EPF 192A**) | `ScheduleTDS2` | deductor TAN · income · TDS |
| **TDS-3** | Form 16B/16C/16D/16E — property/**rent 194IB**/194IA/194M/194S | `ScheduleTDS3` (`TDSSection = 4IB`) | deductor PAN · amount |
| **TCS** | Form 27D — **206C(1G) LRS remittance**, etc. | `ScheduleTCS` | self/other-person · **collector TAN** · PAN of other person · FY collected · amount b/f · collected own/spouse hands · claimed own hands · TCS · carried-forward |
| **Advance / Self-Assessment tax** | challans | `ScheduleIT` | BSR code · date of deposit · challan serial no. · amount |

  - **⚑ TCS rows:** set **b/f = 0 and carried-forward = 0**; confirm *"collected in own hands"* = *"claimed in own hands"*. Common collection codes: **206CL** (motor-vehicle purchase, §206C(1F)) · **206CT** (LRS foreign remittance, §206C(1G)).
  - **⚑ Refund cases live or die here.** LRS/foreign-remittance TCS and rent TDS are the big refund drivers — confirm each row's *claimed* amount equals the full 26AS amount.
  - **⚑ Pay self-assessment tax BEFORE final submission** (Pay Now → e-Pay Tax → challan type **"Self-Assessment Tax (300)"**) so the challan auto-populates into this table and the balance drops to ₹0.
- **ESOP (tax deferred)**: employer PAN + DPIIT reg no.; AY table 2021-22→2026-27 `[Edit/Del]`. *Only DPIIT-recognised start-ups u/s 80-IAC qualify — **foreign-listed RSUs are NOT eligible** for this deferral.*

### C7 · Others

- **CYLA / BFLA** — **AUTO** current-year & brought-forward set-off tables; *"edit auto-populated?"* → **No** *(right-edge columns off-screen in capture)*
- **CFL** — carry-forward losses by AY (2010-11→2026-27), date-of-filing pickers
- **AMT / AMTC** — §115JC alternate min tax ⚠(page not captured) / §115JD credit (AY 2013-14→ table)
- **Schedule FA (Foreign Assets)** — **10 sub-sections, each `[+Add]`**; **⚑ reporting period is the CALENDAR year ending 31-Dec-2025**, not the financial year:
  - **A1 Foreign Depository Accounts** ⚠ *(foreign bank accounts)* · **A2 custodial a/c** ⚠ · **A3 equity & debt interest (RSUs)** — *detail (captured):* country ⚠ · name of entity · address · ZIP · **initial value** · **peak value** · **closing balance** · gross amount paid/credited · gross proceeds from sale/redemption · **A4 insurance/annuity** ⚠
  - **B** financial interest ⚠ · **C** immovable property ⚠ · **D** other capital asset ⚠ · **E** signing authority ⚠ · **F** trusts ⚠ · **G** other foreign income ⚠
  - **⚑ Mandatory for ANY foreign asset regardless of value.** The ₹20 lakh threshold removes the *penalty*, not the *duty to disclose*. Non-disclosure carries heavy Black Money Act penalties. **RSU/ESOP holders of foreign employers must file FA even if they sold nothing.**
  - ⚠ *Only the A3 field-set was captured. A1's fields are similar (country, institution, account number, status, opening date, peak/closing balance, gross credited) — but **screenshot A1 before relying on the exact labels**.*
- **Schedule AL** (total income > **₹1cr**) — A immovable `[+Add]`⚠ · B movable (jewellery, art, vehicles; financial: bank/shares/insurance/loans/cash) · C interest in firm/AOP `[+Add]`⚠ · D liabilities
- **Schedule 5A** ⚠(Portuguese Civil Code — page not captured) · spouse apportionment

---

## PART D — Coverage & known gaps (be honest, don't fill by guessing)

**Captured to field level:** entry flow (A1–A12); Part A-Gen; all Business (Mfg/Trading/BS/P&L incl. presumptive/OI/QD/BP) & Depreciation (DPM-DOA/DEP/DCG/UD) schedules; Salary (incl. add-employer pop-up); House Property (via the filed ITR-2 JSON); Capital Gains page + **land-building pop-ups (ST & LT)** + other-assets boxes + **both forms' box numbering**; **112A add-scrip pop-up** (14 cols); OS; CYLA/BFLA/CFL/UD/ICDS/ESR; SI (**69-option dropdown**); VI-A + **80G add-donee pop-up**; 80C/80E/80EE/80EEA/80EEB/80U/80DD/80GGC/IF/PTI/EI/SPI pages; **FA page + A3 pop-up**; GST/AL; ESOP; Part B-TI/TTI; **Tax Paid page + TDS-1/2/3, TCS, advance/SAT CSV columns**.

**Captured only at page/heading level — sub-form or options NOT captured (⚠ → ask for a screenshot before relying on specifics):**
- **Dropdown option-sets mostly uncaptured** — perquisite nature, country/state, disability type (80U/80DD), accounting/stock-valuation methods, due-date, section pickers in CG-D, **residential-status full option-set**. *(Captured in full: Schedule SI's ~69-option list AND the 17(1) "Nature of salary" 18-option list; also nature-of-employer = "Others" and the resident/"182+ days" condition value.)*
- **Pop-ups not opened:** CG-D reinvestment rows; VDA transaction; OS §1 dividend/interest breakup; SPI/IF/PTI rows; FA A1/A2/A4/B/C/D/E/F/G rows (A3 done); AL movable/immovable rows; the per-state 80-IA/80-IE undertakings; Nature-of-Business row.
- **Whole schedule pages not captured:** **FSI, TR** (foreign income + tax relief), TPSA, AMT, 5A, 115AD, 80GG, 80GGA, RA, 10AA.
- **Inferred, not directly captured:** the ITR-3 A4/A5 and B5–B8 box positions (derived from the ITR-2↔ITR-3 +1 offset and confirmed by the "other than A1–A5" label — see §0.2), and the ITR-2 B11 (DTAA) position.

**Highest-value still-missing (if more captures are taken):** FA A1/A2/B/C rows · CG-D reinvestment rows · **FSI + TR pages** · the residential-status dropdown · a direct ITR-3 capture of A4/A5.

---

## PART E — Interpretation notes for a consuming agent (grounded, but verify against the live screen)

1. **Pre-fill ≠ truth.** Reconcile every value to AIS / 26AS / broker statement.
2. **⚑ "Select Schedule" is load-bearing.** At *Select Schedule* (and again after any **reset**), **tick EVERY schedule the filer will use** — the standalone **80C, 80D, 112A** and the CG sub-schedules **never appear to be filled unless ticked**, and a missing one silently produces a wrong "payable"/234B-C at the very end. **After a reset, re-selecting schedules is mandatory.**
3. **⚑ Box numbers differ between ITR-2 and ITR-3 (§0.2) — match on the label, not the number.**
4. **When in doubt, ask.** If the filer's situation needs a field, dropdown value, or sub-form this map marks **⚠** or omits, request a screenshot of that exact portal screen rather than inferring.
5. **Nothing is filed until the filer submits AND e-verifies.** An unverified return counts as **not filed**. e-Verify in the same sitting (Aadhaar OTP is easiest).

### Myth-busting & cross-cutting gotchas (each of these has actually bitten a real filing)

1. **Debt-MF STCG is NOT 20%.** Public guides (including a News18 AY2026-27 piece) say "other-asset STCG is 20%." **Wrong** for debt MF u/s 50AA — it's **slab**, in the other-assets box (ITR-2 A5 / ITR-3 A6). The 20% is only 111A equity.
2. **Table F must equal Schedule BFLA**, to the rupee, per quarter — else a hard validation error.
3. **Capital Gains schedule isn't auto-added** — add it at *Select Schedule* or there's nowhere to enter gains.
4. **Secondary address** is a mandatory selection even if identical to primary — otherwise submit silently stalls.
5. **87A rebate does not apply to special-rate (111A/112A) tax** — a small tax survives even when slab tax is fully rebated.
6. **STT is never deductible** as a cost/expense in CG.
7. **Grandfathering** applies only to equity acquired on/before 31-Jan-2018 (the 112A FMV column).
8. **Form 10-IEA is only for business/profession filers** opting out of the new regime — salaried/CG filers pick the old regime directly with a single Yes/No.
9. **RSUs/ESOPs of foreign employers ⇒ Schedule FA is mandatory** even if nothing was sold; non-disclosure carries heavy penalty.
10. **Round to ₹ and reconcile to the broker statement, not AIS** — AIS FMV rounding causes ₹1–₹10 drifts that trigger validation mismatches.
11. **Selling shares does NOT make it ITR-3.** Delivery-based share/MF sales = capital gains = **ITR-2**. Only **intraday (speculative)** and **F&O (non-speculative)** are business income → ITR-3, via Trading A/c 12a-d + Schedule BP, *not* Schedule CG. Audit u/s 44AB flips OI/QD to mandatory.
12. **Equity-MF STCG (111A) vs debt-MF/other STCG (slab)** are different boxes — see myth #1. Likewise **112A LTCG grandfathering** via the 31-Jan-2018 FMV column, and **property LTCG dual computation** for acquisitions ≤22-Jul-2024 (computed on the B1 form itself).

---

## PART F — Persona overlays (worked shapes, PII-free)

These are the three real filing shapes this map was built from. They are **patterns, not data** — no personal values.

### Persona A · "Retiree landlord-investor" — ITR-2, new regime ✅ *validated on a real filing*
**Profile:** Resident, no salary, **new regime**. Rental flat + FD/savings interest + equity & debt MF STCG + a large **LRS-TCS refund**.

| Item | Goes to | Action |
|---|---|---|
| Rent received | HP → `AnnualLetableValue` | VERIFY (from 194IB) |
| Municipal tax / home-loan interest | HP → `LocalTaxes` / `IntOnBorwCap` | FILL (0 if none) |
| FD interest | OS → `IntrstFrmTermDeposit` | VERIFY |
| Savings interest | OS → `IntrstFrmSavingBank` | VERIFY (**no 80TTA in new regime**) |
| Interest on last year's IT refund | OS → `IntrstFrmIncmTaxRefund` | VERIFY |
| **Equity MF STCG (STT paid)** | **CG → 111A box (ITR-2 A2), 20%** | FILL |
| **Debt MF STCG (post-Apr-2023)** | **CG → other-assets box (ITR-2 A5), slab** | FILL |
| Quarter split of the above | CG → Table F rows *20%* and *applicable* | FILL (**must equal BFLA**) |
| FD TDS (194A) | Tax Paid → TDS-2 | VERIFY |
| Rent TDS (194IB) | Tax Paid → TDS-3 | VERIFY |
| **LRS TCS (206C-1G)** | **Tax Paid → TCS** | VERIFY — *this is the refund* |
| Deductions | none (new regime) | SKIP |

**What actually bit:** secondary address; CG schedule must be manually added; Table-F must equal BFLA to the rupee; debt MF is slab, not 20%; 87A leaves the tiny 111A tax standing.

### Persona B · "High-earning salaried" — ITR-2, old regime ✅ *validated on a real filing*
**Profile:** High salary (surcharge bracket), **OLD regime**, RSUs/ESOPs, full deduction stack, MF STCG/LTCG with grandfathering. Still **ITR-2** (salary + CG; no business).

| Item | Goes to | Action / note |
|---|---|---|
| Regime choice | Filing Status → opt out = **Yes** (old) | **No Form 10-IEA** (no business income) |
| Basic + variable + bonus | Salary → 17(1) | VERIFY vs Form 16 |
| **RSU / ESOP perquisite** | **Salary → 17(2)(vi)** | Taxed at **vesting** (FMV − exercise). Foreign-listed RSUs **not** eligible for the ESOP deferral schedule |
| **HRA** | **Salary → the separate 10(13A) block** (not the greyed Section-3 line) | Least-of-three; needs rent paid `‹supply›` |
| Standard deduction / prof. tax | Salary → 16(ia)/16(iii) | AUTO ₹50,000 (old) |
| **80C** (PF, ELSS, LIC, home-loan principal, tuition) | **standalone 80C schedule** → mirrors into VI-A | cap ₹1.5L `‹supply›` — **the greyed VI-A box is not typeable** |
| NPS self / employer | VI-A → 80CCD(1B) ₹50k / 80CCD(2) | 80CCD(2) also allowed in new regime |
| **80D health** | standalone 80D schedule → VI-A | ₹25k/₹50k `‹supply›` |
| **Home-loan interest** | HP → 24(b) | SOP cap ₹2L (old) `‹supply›` |
| Savings interest | OS + VI-A → 80TTA ₹10k (old) | |
| **Equity STCG** | CG → 111A box (ITR-2 A2), 20% | FILL |
| Debt/other STCG | CG → other-assets box (ITR-2 A5), slab | FILL if any |
| **Equity LTCG (>1yr)** | **CG → 112A box (ITR-2 B3) via Schedule 112A** | **grandfathering: 31-Jan-2018 FMV column** for pre-2018 lots; ₹1.25L exempt then 12.5% |
| MF capital-loss set-off / carry-forward | CG-E / CYLA / CFL | STCL→STCG+LTCG; LTCL→LTCG only |
| **RSUs held in a foreign broker** | **Schedule FA (mandatory)** + foreign-asset flag = Yes | **the big one salaried RSU-holders miss** |
| Foreign dividends on those shares | OS + **Schedule FSI/TR + Form 67** | for foreign-tax credit |
| TDS on salary | Tax Paid → TDS-1 | VERIFY |
| If total income > ₹1cr | **Schedule AL** | asset/liability disclosure |
| Surcharge | Part B-TTI | 10% (>₹50L) auto |

**Genuinely hard bits:** Schedule FA for RSUs · 112A grandfathering (+ the CSV, Appendix H) · the new-vs-old deduction math · capital-loss offsetting order · the 80C standalone-schedule trap.

### Persona C · "Departure-year / foreign income & assets" — ITR-2, ROR
**Profile:** Resident & Ordinarily Resident for the year (worked part-year in India, then abroad), **new regime**. Indian salary + **foreign salary** + a **foreign bank account** + capital gains + a taxable PF withdrawal.

**⚑ The three mandatory ROR touchpoints — an ROR return that omits any of them is incorrect** (it under-reports foreign income and fails the Black Money Act foreign-asset disclosure):
1. **Schedule Salary** → a **separate employer card** for the foreign employer (nature = Others; TAN blank; foreign wages converted at the **Rule 115 SBI TT buying rate** on the prescribed date)
2. **Schedule FSI** → the *same* foreign wages, with country, tax paid outside India, and relief claimed
3. **Schedule FA → A1** (foreign bank account) → **calendar-year** basis: peak balance + closing balance on 31-Dec

| Item | Goes to | Note |
|---|---|---|
| Indian salary | Salary → card 1 | VERIFY vs Form 16 |
| **Foreign salary** | **Salary → card 2** + **FSI** | both — not either/or |
| Leave encashment | Salary → 17(1) row **"Leave Encashment"** + 10(10AA) exemption in the Section-3 block | **10(10AA) survives the new regime** |
| **Taxable PF withdrawal (<5 yrs service)** | Salary → own card, 17(1) nature = **"rule 11(4) of Part-A of Fourth Schedule"** | ⚠ head-split is a CA question; map the **192A TDS** to this source or the credit is lost |
| **Foreign bank account** | **Schedule FA → A1** | **calendar year**, peak + closing |
| Foreign tax withheld | FSI (tax paid outside India) + **TR** | **⚑ FTC only for tax *finally* paid.** If the foreign country refunds it all (e.g. below its standard deduction), relief = ₹0 and **Form 67 is not filed** |
| Part B-TTI **Q14** | → **Yes** | else Schedule FA won't validate |

**⚑ Sanity check:** if Part B-TTI shows an unexpected **refund**, a foreign-income card is probably missing.

---

## PART G — Provenance & maintenance

- **As-of:** 4 July 2026 (2026-07-04) · **Applies to:** AY 2026-27 (FY 2025-26) · **Forms:** ITR-1/2/3/4, online utility.
- **Sources:**
  | Source | Contributed | Note |
  |---|---|---|
  | **62 full-page captures of a live ITR-3 session** | the schedule inventory, the ITR-3 field map, the business/depreciation blocks | the structural backbone |
  | **A live ITR-2 filing session (Jul 2026)** | all **⚑** behavioural findings, traps, dropdowns, the ITR-2 box numbering quotes | the behaviour layer |
  | **The filed-return JSON of a completed ITR-2** | the verbatim `JSONKeys`, House Property detail, ITR-2 box numbering | most authoritative for "where does it go" |
  | **The portal's own help PDFs + CSV templates** | Appendix H (112A CSV), TDS/TCS/advance column structure | verbatim |
  | incometax.gov.in ITR user manuals | schedule list & flow | high-level; **omits the newer wizard/field detail** |
  | taxguru / ClearTax / Quicko / Zerodha Varsity | worked examples | **verify — occasional errors** (see §E myth #1) |
- **Personal values excluded by design.** No names, PANs, or amounts anywhere.
- **Volatility:** the portal is re-released each AY (~late May/early June) with structural changes — **re-capture and re-lint before each filing season**; if the consuming AY ≠ 2026-27, treat this as stale until re-verified.
- **Why no scraper:** the portal is an authenticated JS app (OTP/CAPTCHA/ToS/fragility) — **don't build a bot.** The method that works is semi-manual: on each schedule **Expand All → full-page screenshot** (Chrome DevTools "capture full size" / Firefox full-page) or **Save-as-HTML (SingleFile)**; and always **Download the JSON** (dense, authoritative). **Tick every schedule in Select-Schedule so they all render.**
- **Companion file:** `India-Tax-Planning-Companion-SKILL.md` — the interaction/guidance layer for an AI assistant using this map.

---

## APPENDIX H — Schedule 112A CSV: verbatim rules & the upload procedure that works
*(Kept here, not inline, because it is a long self-contained reference for one schedule. Source: the portal's own "Need Help → 112A/115AD CSV Instructions", cross-checked on a live upload of 33 rows.)*

**H1 · Column rules (fill the DATA rows exactly):**
1. **Col 1a "Share/Unit acquired":** `BE` = on/before 31-Jan-2018 · `AE` = after 31-Jan-2018.
2. **Col 2 "ISIN Code":** alphanumeric, first two chars `IN`. No ISIN → `INNOTAVAILAB`. **If 1a=`AE` → `INNOTREQUIRD`.**
3. **Col 3 "Name of the Share/Unit":** alphanumeric only, no special chars. **If 1a=`AE` → `CONSOLIDATED`.**
4. **Col 4 "No. of Shares/Units":** numeric ≥0, ≤4 dp. **If `AE`, leave blank.**
5. **Col 5 "Sale-price per Share/Unit":** numeric ≥0, ≤4 dp. **If `AE`, leave blank.**
6. **Col 6 "Full Value of Consideration":** if `BE`, = **round(4×5)**; if `AE`, enter the full value directly.
7. **Col 7 "Cost of acquisition without indexation":** = **higher of Col 8 and Col 9.**
8. **Col 8 "Cost of acquisition":** numeric ≥0, ≤4 dp.
9. **Col 9** (only if `BE`, i.e. acquired before 01.02.2018): = **lower of Col 11 and Col 6.**
10. **Col 10 "FMV per share/unit as on 31-Jan-2018":** numeric, ≤4 dp. **If `AE`, leave blank.**
11. **Col 11 "Total FMV as per §55(2)(ac)":** = **round(4×10).**
12. **Col 12 "Expenditure wholly/exclusively for transfer":** numeric, ≤4 dp.
13. **Col 13 "Total deductions":** = **7 + 12.**
14. **Col 14 "Balance":** = **6 − 13.**
> **No special characters** ``, / - _ ( ) & @ \ ' " ; :`` in data rows. Consolidate **ALL post-2018 lots into ONE `AE` row**; enter `BE` lots per-scrip with their 31-Jan-2018 FMV. Whole rupees.

**H2 · Upload traps & the ONE procedure that imports first-try — ⚑ FLOW-BLOCKER**
Three separate things reject the file, each with an unhelpful error:
1. **"Please import the details in correct template"** — the template header contains **non-breaking spaces (U+00A0)** and its **field-quoting differs between downloads** (observed: an older download = 858 bytes, every field quoted, line starts `"Share/…`; a fresh download = 837 bytes, unquoted, starts `Share/…`). A **retyped/reconstructed/stale header is rejected even if it looks identical**.
2. **"common.errors.csv_row_skip"** (all rows skipped) — data-rule violations: long dropdown text instead of `BE`/`AE`, Col 6 ≠ round(4×5), special chars (e.g. hyphens) in names, paise not rounded.
3. **Opening the CSV in Excel** before upload silently strips the NBSP / re-quotes the header → back to error 1.

**The procedure that works:**
1. Build the DATA rows strictly to **H1** (in any tool — a generated file is fine).
2. **Download a FRESH template immediately before upload.**
3. In a **plain-text editor (NOT Excel)**, open the fresh template and **paste ONLY the data rows underneath its own header — i.e. from row 2 onwards — leaving the template's header line completely untouched.** Save as a new file.
4. Upload → Confirm.
> On import the portal may **re-floor Col 6** on paise-level lots, so its displayed total can differ from the file by a few rupees (observed: file ₹1,24,448 → shown ₹1,24,432) — immaterial under the ₹1.25L exemption.
> For a **single consolidated `AE` row**, skip the CSV entirely — `[+Add]` is easier.

---
*v6 — **single-file merge**: the ITR-3 structural map, the ITR-2 field index (JSON keys, House Property, action tags, personas, myth-busting), and the live-filing behaviour log (⚑) unified into one document covering ITR-1/2/3/4. **Resolved in this version:** the ITR-2↔ITR-3 Schedule-CG box-numbering conflict, now given as an explicit dual-numbering table with a match-on-label rule (§0.2, §C2) — the two predecessor files each carried only one form's numbering, and the ITR-3 numbering had begun propagating into ITR-2 filing guides. Added: form-selection guidance (§0.1), the "selling shares ≠ ITR-3" correction, and Persona C (ROR / foreign income & assets). Dated snapshot for AY 2026-27.*
