---
name: itr-portal-navigation-map
title: India ITR e-Filing Portal Navigation Map — AY 2026-27 (FY 2025-26)
description: >
  A field-level structural map of India's income-tax e-filing portal (incometax.gov.in)
  for Assessment Year 2026-27 (Financial Year 2025-26) — every screen, schedule, section,
  field label, dropdown, validation trap, and flow-blocker, reconstructed from real filing
  sessions (ITR-2 and ITR-3, July 2026). ITR-3 is the individual superset, so this map also
  covers the structure of ITR-1, ITR-2, and ITR-4. Built for AI assistants (Claude, ChatGPT,
  Gemini, or any LLM agent) guiding a human through Indian income tax return e-filing.
  This is a DATED SNAPSHOT: the portal changes every assessment year — if the filing year
  is not AY 2026-27, treat this map as stale until re-verified against the live portal.
keywords: India income tax, ITR filing, incometax.gov.in, e-filing portal, ITR-1, ITR-2,
  ITR-3, ITR-4, AY 2026-27, FY 2025-26, Schedule CG, Schedule 112A, Schedule FA, capital
  gains, portal navigation, tax return India, AI tax assistant
as-of-date: 2026-07-04
assessment-year: 2026-27
license: CC BY 4.0
credit: Compiled by Kumar Adarsh from live e-filing sessions, with AI-assisted extraction.
  No personal data is contained in this file — labels and structure only.
---

# ITR-3 Portal Navigation Map — AY 2026-27
### A structural map of what the income-tax e-filing portal (incometax.gov.in) asks, and where — for ITR-3.

---

## §0 · Read this first (intent, scope, how to use)

**What this document IS.** A **navigation map of the live ITR portal as of 4 July 2026 (2026-07-04), for AY 2026-27 (FY 2025-26)**. It records the portal's *structure* — the sequence of screens, the schedules, the sections/sub-sections, the field labels, and where each data point is asked — reconstructed from full-page screen captures of an actual ITR-3 session. It is **form ITR-3**, which is the **superset** for individuals: it contains every ITR-1/ITR-2 schedule *plus* the business/profession + depreciation blocks.

**What this document is NOT.**
- ❌ **Not a "how to file" guide** and not tax advice. It does not tell anyone what to enter — only *what the portal is asking and where the box lives*. (Filer-facing walkthroughs and computations are separate files.)
- ❌ **Not exhaustive.** Some schedules/endpoints were not deep-dived, and **most dropdown option-sets were never captured** (they weren't opened during screenshotting). Fields marked **⚠** below mean *"structure/options not captured — do not guess."*
- ❌ **Not permanent.** The portal **changes every assessment year** (new schedules, renumbered sections, reworded questions, changed rates). Treat everything here as a **dated snapshot**. A consumer must check the as-of date and, if the current AY ≠ 2026-27, assume drift and re-verify.

**How an agentic system should use this file.**
1. **Lead with your own tax knowledge** to decide *what* a given income/deduction item is and *what* it should map to.
2. **Use this map to reconfirm the portal's structure** — which schedule, which section, what the portal calls it, what depth of detail it wants — then guide the user step by step against the live screen.
3. **Where this file is silent or marked ⚠ — do not fabricate.** Ask the user for a **screenshot of exactly what the portal is showing** (the schedule/pop-up/dropdown in question), then proceed. Missing dropdown options, uncaptured sub-forms, and any AY-drift are the expected triggers for this.
4. **Treat portal pre-fill as a draft, not truth** — every figure must be reconciled to the user's own source documents (AIS, 26AS, broker statements, Form 16).

**Provenance & privacy.** Built from PII-free extraction of the session captures — **no personal values, names, PANs, or amounts** are recorded here; only labels and structure. Field-level detail from the "Add item"/"Edit" pop-ups is woven **into its parent schedule** below (not appendixed). **Live-portal behaviour** (grayed/auto fields, validation traps, dropdown option-sets, CSV rules) discovered in real **ITR-2 and ITR-3 filing sessions (Jul 2026)** has been folded into the relevant schedules and marked **⚑**; the shared schedules (Part A-Gen, Salary, CG, VI-A, Tax Paid) behave the same across ITR-1/2/3.

**Legend:** `[+Add]` = "+ Add Another" opens a detail pop-up · `[Edit/Del]` = card has Edit/Delete · `»X` = value auto-flows from schedule/section X · **⚠** = not captured (options/detail unknown → ask user for a screenshot) · **⚑** = live-portal behaviour or validation trap observed in a real filing (grayed field, transient error, flow-blocker, captured dropdown).

---

## PART A — Entry journey (screens *before* the schedules)

| # | Screen | Options / action |
|---|---|---|
| A1 | AY + Mode | AY dropdown ⚠(options not captured); Mode = **Online (Recommended)** / Offline |
| A2 | Draft chooser | "Start New Filing" (or resume saved draft) |
| A3 | **Select Status** | **Individual / HUF / Others** |
| A4 | **Select ITR Form** | "Help me decide" *or* dropdown **ITR-1 / ITR-2 / ITR-3 / ITR-4** |
| A5 | ITR-3 landing | 3-step tracker: 1 Validate pre-filled → 2 Confirm Return Summary → 3 Verify & Submit → "Let's Get Started" |
| A6 | New-regime modal | Notice: new regime is default; lists deductions lost under it (HRA, LTA, 80C/D/U/E/G/TTA/TTB & Ch VI-A). "OK" |
| A7 | **Reason for filing** | Radio: **"Taxable income is more than basic exemption limit"** / Seventh-Proviso 139(1) (4 sub-checkboxes: >₹1cr deposits, >₹2L foreign travel, >₹1L electricity, clause (iv)) / Others |
| A8 | **Select Schedule** | 7 category tabs, **58 schedules** pre-selected (Part B). Tick/untick → Continue |
| A9 | **Schedule questions wizard** | 4 steps: **General Info** (Form 10IEA applicable? Y/N) · **Salary Exemption** · **Business** · **Deduction**. Or "Skip Questions". **⚑ Salary-Exemption sub-questions:** 10(14)(i)/Rule 2BB(1) Y/N · 10(14)(ii)/Rule 2BB(2) Y/N · **HRA = `Metro`/`Non-Metro` toggle** (not Y/N — sets the 50%/40% cap) · LTA 10(5)/Rule 2B Y/N · 10(17) MP/MLA/MLC Y/N · SC/HC-judge exempt Y/N · any other Y/N |
| A10 | Return Summary | The schedule checklist; Confirm each in order |

---

## PART B — Schedule inventory (the 58, by category tab)

| Tab (count) | Schedules |
|---|---|
| **General (1)** | Part A-Gen · *(5A optional)* |
| **Income (14)** | Salary · House Property · **CG** · 112A · **VDA** · 115AD(1)(b)(iii) proviso (NR) · Other Sources · SPI · SI · **IF** (partnership firms) · EI · PTI · FSI · TR |
| **Business (11)** | Part A-**BS** (Balance Sheet) · **MA** (Manufacturing) · **TA** (Trading) · Part A-**P&L** · Part A-**OI** · Part A-**QD** · **BP** · ESR · ICDS · TPSA · GST |
| **Depreciation (4)** | **DPM-DOA** · DEP · DCG · UD |
| **Deduction (17)** | 10AA · 80G · 80GGA · RA · 80-IA · 80-IE · 80D · 80C · 80DDB · 80E · 80EE · 80EEA · 80EEB · 80U · 80DD · 80GGC · **VI-A** (aggregator) *(+80GG, 80IAB/IB/IBA/JJA/JJAA/QQB/RRB, 80TTA/TTB, 80CCH live inside VI-A)* |
| **Tax (4)** | Part B-**TI** · Part B-**TTI** · **Tax Paid** (TDS/TCS/advance) · ESOP (tax deferred) |
| **Others (7)** | CYLA · BFLA · CFL · AMT · AMTC · **FA** · AL |

> **ITR-1/2/4 coverage:** all a subset of the above. ITR-2 = drop Business + Depreciation tabs + IF. ITR-1 = Salary + 1×HP + OS + limited VI-A. ITR-4 = the presumptive P&L blocks (44AD/44ADA/44AE) in a simplified shell. This ITR-3 map + the ITR-2 companion index therefore span the whole individual universe; ITR-1/4 need no separate deep capture.

---

## PART C — Schedule field map (detail pop-ups woven in per schedule)

### C1 · Part A – General Information
- **Personal Info** `[Edit]`: First/Middle/Last name, PAN, DOB/Formation, **Date of commencement of business**, Aadhaar
- **Contact** `[Edit/Del]`: Primary address · "secondary address same as primary?" · Secondary address · Std/ISD · Primary/Secondary email · Primary/Secondary mobile — **⚑ FLOW-BLOCKER: the secondary address is blank & mandatory; if left empty the return silently STALLS at final submit** (tick "same as primary" to clear it).
- **Filing Status**: Due date ⚠(dropdown) · **Filed u/s** [139(1)/139(4)/139(5)/92CD/119(2)(b)/**139(8A)**] · Filed in response to notice u/s [139(9)/142(1)/148/153C] · **Income from business/profession? Y/N** · **Opt for old regime? Y/N** — **⚑ for a non-business (ITR-2) filer, old regime is just "Yes" here; Form 10-IEA (ack no + AY) is required ONLY when business income is present** · Seventh-proviso 139(1)? · **Residential status** (2 dropdowns) — **⚑ blank by default, must be actively set (Resident + "182+ days" for an ordinary resident)** · 115H benefit? · Portuguese 5A? · Representative assessee? · **Director in company? · Partner in firm? · Held unlisted equity shares? · FPI?** — **⚑ all these Y/N radios are UNSET by default; every one must be answered (usually No) before the section proceeds** · NR PE/SEP in India · IFSC unit? · LEI (mandatory if refund ≥ ₹50 crore)
- **Audit Information**: 44AA liable? · declaring only u/s 44AE/44B/44BB/44AD/44ADA/…? · **turnover range** (≤₹1cr / >₹1cr–₹10cr / >₹10cr) · **44AB audit liable?** · 92E audit? · other audit `[+Add]`
- **Nature of Business** `[+Add]`⚠ (business code + %; dropdown options not captured)
- **Bank Details** `[+Add]`: account + "Validated" tag + "Nominated for Refund" toggle; ≥1 must be pre-validated

### C2 · Income schedules

**Schedule Salary** — one card per employer `[Edit/Del]`, `[+Add]` for more.
*Add-employer detail:* name · **nature of employer** (dropdown — **⚑ `Others` for a private-sector company**) · TAN (mandatory if TDS) · address block (town/city, state ⚠, pin); **a. 17(1) salary** · **b. 17(2) perquisites** (incl. RSU/ESOP) · **c. 17(3) profit-in-lieu** · **d./e. 89A retirement a/c** (country + amount) · f. relief-reversal → **gross salary**.
  - **⚑ 17(1) entry:** pre-fill lumps the whole 17(1) into one line; split it via `[+Add]` rows. A per-row error (*"amount cannot be less than the salary reported by your employer"*) shows under **every** row while entering — it is **transient and clears once ALL rows are entered and their sum equals the employer 17(1) total**; then Save works.
  - **⚑ "Nature of salary" (17(1)) — full 18-option dropdown:** Select · Basic Salary · Dearness Allowance (DA) · Conveyance Allowance · House Rent Allowance (HRA) · Leave Travel Allowance (LTA) · Children Education Allowance (CEA) · Other Allowance · **Employer contribution to pension scheme u/s 80CCD** · deemed income rule 6 Part-A 4th Sch · rule 11(4) Part-A 4th Sch · Annuity/pension · Commuted Pension · Gratuity · Fees/commission · Advance of salary · Leave Encashment · Others.
  - **⚑ Perquisites 17(2) / profit-in-lieu 17(3)** seed a blank row with a **mandatory Nature dropdown — if the value is ₹0, DELETE the empty row or it errors.**
- **⚑ HRA 10(13A) trap:** "**3. Less: Allowances exempt u/s 10**" shows the 10(13A) line **₹0 and non-editable — that is NOT where you enter HRA.** The real entry is a **separate expandable block "Section 10(13A) House Rent Allowance" just below Section 3**: place of residence (**Metro/Non-Metro**) · rent paid · salary as per 17(1) (Basic+DA) → exempt computes. **"Actual HRA received" auto-fills from the 17(1) HRA line you tagged above** — so that tag must equal the real HRA; on Confirm the eligible-exempt flows up into the read-only Section-3 line.
- **Deduction u/s 16**: (ia) standard, (ii) entertainment, (iii) professional tax → Income under "Salaries".

**Schedule House Property** — *(filer-level detail in the ITR-2 companion index)*: let-out/SOP/deemed; owner share + co-owners; tenant PAN; annual value; municipal tax; 30% deduction; 24(b) interest.

**Schedule CG (Capital Gains)** — segregated by asset type **and** rate. Consolidate per type (except land/building = per property).
- **A. Short-term**
  - **A1 land/building** `[+Add]` — *detail (captured):* date of purchase · date of sale · ai full value of consideration · aii **stamp-duty value** · **aiii §50C value** [if aii ≤ 1.10×ai → take ai, else aii] · b48 cost of acq / improvement / transfer expense · c balance · d §54B/54G/54GA (section ⚠ + amount) · e STCG · **f buyer block** [name · PAN · Aadhaar · %-share · amount · property address · country ⚠ · state ⚠ · pin] `[+Add]`
  - **A2 slump sale** `[Edit/Del]` (Rule 11UAE FMV)
  - **A3 equity/eq-MF STT → 111A** — **⚑ typed INLINE on the CG page** ("A(I) → 2. …111A (For others)": full value of consideration · cost · expenditure → balance → A9). Not a separate schedule (unlike 112A).
  - **A6 assets other than A1–A5** `[Edit/Del]` — unquoted-share §50CA block (a i–iii); ii full value (other than unquoted); §48 deductions (cost of acq / improvement / transfer expense); c balance; d **94(7)/94(8) wash-sale add-back**; e deemed STCG on depreciable »DCG; f §54G/54GA; g STCG
  - A7 deemed STCG (CGAS) · A8 pass-through »PTI (20/30/applicable) · A9 DTAA (NR) · **A(A) buyback capital loss** `[+Add]` · A10 total STCG
- **B. Long-term**
  - **B1 land/building** `[+Add]` — *detail (captured):* as A1 **plus** the post-Budget-2024 **dual computation** — bia cost-with-indexation & bib improvement-with-indexation (**only for residents where acquisition ≤ 22-Jul-2024**); computes **eiA tax @12.5% (no index)** vs **eiB tax @20% (with index)** and ignores the excess (lower-of-two); §54/54B/54D/54EC/54F/54G/54GA deduction; buyer block as A1
  - B2 slump sale · B3 listed securities/ZCB/GDR 112(1)/115ACA · **B4 equity 112A** — **⚑ NOT typed here:** "a. LTCG u/s 112A (col 14 of Sch 112A)" is **grayed ₹0 with a "View Schedule 112A" link**, auto-fills from the separate **Schedule 112A**, then flows B(I).3.a → C1 → C3 (§54F) · B9 other assets (§48 deductions; §54D/54F/54G/54GA) · B10 deemed LTCG · B11 pass-through (112A / other) · B12 DTAA · **B(A) buyback LT loss** · B13 total LTCG
- **C1** sum · **C2** VDA »Sch VDA · **C3** income under Capital Gains — **⚑ C3 shows LTCG at GROSS; the ₹1.25L 112A exemption is applied later in Schedule SI** (a below-threshold 112A gain still appears in C3 but adds ₹0 tax)
- **D. Deductions vs CG**: 54 / 54B / 54D / 54EC / 54F / 54G / 54GA / 115F — each `[+Add]`⚠(reinvestment detail not captured)
- **E. Set-off of current-year losses** — table; "edit auto-populated? Y/**N**"
- **F. Accrual/receipt quarter table** (mandatory) — one row per rate (STCG 20/30/applicable/DTAA · LTCG 12.5/DTAA · VDA 30); columns Upto 15/6 · 16/6–15/9 · 16/9–15/12 · 16/12–15/3 · 16/3–31/3. **⚑ FLOW-BLOCKER: it REJECTS negatives**, and at final validation checks that **each row's five-quarter sum equals the matching BFLA figure** (STCG@20% → BFLA 3iii, LTCG@12.5% → BFLA 3vii) — else a blocking "Category of Defect A" error. **Fix:** when a rate's net is a gain in one quarter minus a loss in a later one (the negative can't be entered), book the **net taxable figure as a single non-negative value in ONE quarter** (last quarter 16/3–31/3 is safest for 234C); all-positive rows may stay split.

**Schedule 112A** — per-scrip grid via **Upload CSV / Download CSV Template** or `[+Add]`. Editable **inputs**: 1a acquired **before/after 31-Jan-2018** (`BE`/`AE`) · 2 ISIN · 3 name · 4 units · 5 sale price/unit · 8 actual cost · 10 FMV/unit as on 31-Jan-2018 · 12 transfer expense. Auto-derived (**grayed**): 6 full value (=4×5) · 7 cost (higher of 8/9) · **9 lower of 6 & 11** (grandfathering) · 11 total FMV (=4×10) · 13 total deductions (=7+12) · 14 balance (=6−13) → item **B4(a)**. **⚑ "Name" auto-populates the registered name from the ISIN.** **⚑ CSV upload has strict formatting rules and rejection traps — full rules + the procedure that works are in Appendix G.**

**Schedule VDA** — `[+Add]`⚠(per-transaction pop-up not captured); A. business-income total, B. capital-gain total.
**Schedule Other Sources** — §1 gross-normal `[Edit/Del]`⚠ (dividends a i–iii; interest bi–bix; 56(2)(x); rental of machinery; other) · §2 special-rate `[Edit/Del]` (115BB winnings, PF 111, others, DTAA) · §3 deductions u/s 57 · §4 not-deductible u/s 58 · §5 chargeable u/s 59 · §8 race horses · §10 **quarterly accrual** (dividends/winnings by section).
**Schedule SPI** `[+Add]`⚠ (clubbing) · **Schedule IF** `[+Add]`⚠ (partnership firms — ITR-3 only) · **Schedule EI** (exempt: interest, agri 2i–2v, others `[+Add]`, DTAA `[+Add]`, PTI) · **Schedule PTI** `[+Add]`⚠ (115U/UA/UB) · **Schedule FSI / TR** ⚠(pages not captured — foreign income + foreign-tax-credit; TR needs Form 67).
**Schedule SI** — auto; per-row **"Section/Description" dropdown** mapping each special income to its rate; "edit auto-populated? Y/N". **⚑ SI also applies the ₹1.25L 112A LTCG exemption** — a below-threshold 112A gain appears at code **2A / 12.5% with tax ₹0**; STCG appears at code **1A / 20%**. *This is the **one dropdown whose full option-set was captured** (~69), preserved here in full:*
> **Resident-relevant:** 111 PF accumulated balance · **111A STCG (STT) @20** · **112 LTCG others @12.5** · **112A LTCG equity (STT) @12.5** · 112(1)(c)(iii) LTCG unlisted (NR) @12.5 · 115BB lottery/races/gambling @30 · 115BBJ online games @30 · **115BBH VDA-capital-gains @30 · 115BBH_BP VDA-business @30** · 115BBE §68–69D @60 · 115BBF patent (BP/OS) @10 · 115BBG carbon credits (OS/BP) @10.
> **Non-resident / FII:** 115A(1)(a)(i) dividends fx-units @20 · 115A(1)(a)(A) dividend IFSC/80LA @10 · 115A(1)(a)(ii) interest govt/Indian-concern fx @20 · 115A(1)(a)(iia) interest infra-debt-fund @5 · 115A(1)(a)(iiaa/iiab/iiac) 194LD/194LBA incomes @5 · 115A(1)(a)(iii) units fx @20 · 115A(1)(b) royalty/FTS @20 · 115AC(1)(a) bond interest @10 · 115AC(1)(c) LTCG bonds/GDR @12.5 · 115ACA(1)(a) GDR dividends (resident employee) @10 · 115ACA(1)(b) LTCG GDR (resident) @12.5 · 115AD(1)(i) FII income @20 · 115AD(1)(ii) FII STCG (non-111A) @30 · 115AD(1)(b)(iii) FII LTCG (non-112A) @12.5 · 115AD(1)(b)(iii) proviso NR-112A @12.5 · 115AD(1)(b)(ii) proviso FII-111A @20 · 115BBA NR sportsman/entertainer @20 · 115E(a) NRI investment income @20 · 115E(b) NRI fx-asset LTCG @12.5.
> **DTAA:** STCG / LTCG / other-source income chargeable at special rates as per DTAA. **PTI variants** (rows 46–69): pass-through mirrors — STCG @20/@30, LTCG @12.5 (112A / other), and PTI versions of the 115A/AC/ACA/AD/BBA/BBG/E items at their listed rates.

### C3 · Business schedules (ITR-3-specific)
- **Manufacturing A/c**: opening stock (RM/WIP), purchases, direct wages, direct expenses (carriage/power/other), factory overheads → cost of goods produced; closing stock
- **Trading A/c**: revenue from operations (sales/gross receipts/duties), closing stock; opening stock, purchases, direct expenses `[+Add]`, duties & taxes (CGST/SGST/IGST/UTGST/customs/excise/VAT/…), cost of goods from Mfg → **gross profit**; **12a-d intraday & F&O turnover/income**
- **P&L**: credit/debit `[Edit/Del]`; net profit → provisions (current/deferred tax) → profit after tax → appropriations; **Presumptive**: **61 §44AD** (turnover ≤₹2cr/₹3cr; 6% digital / 8% cash) `[Edit/Del]` · **62 §44ADA** (professionals ≤₹50L/₹75L; 50%) · **63 §44AE** (goods carriage per-vehicle) · **64 no-books** case · **65 speculative**
- **OI (Other Information)**: accounting method ⚠(dropdown; e.g. Mercantile); change in method Y/N; 145A/ICDS profit adjustments; closing-stock valuation method ⚠(RM & finished goods dropdowns) + change Y/N; **§5 amounts not credited to P&L** (28-scope items, proforma credits, escalation claims, other income, capital receipt); **disallowances captured clause-wise:** **§36** (a–r: 36(1)(i) insurance, (ib) staff health, (ii) bonus/commission, (iii) interest on borrowed capital, (iiia) discount on ZCB, (iv) recognised PF/superannuation, (iva) NPS, (v) gratuity fund, (va) employees' contribution not paid by due date, (vii) bad debts, (viia) provision for bad debts, (viii) special reserve, (ix) family planning, (xv) STT, (xviii) MTM loss per ICDS) · **§37** (a–i: capital/personal/non-business, 37(2B) political-publication ad, penalty/fine for law violation, offence/prohibited, contingent liability, other) · **§40** (8A: (a)(i) Ch-XVII-B non-compliance, (ia), (ib), (iii), tax on profits (ii)/(iia)/(iib), partner interest/remuneration (b)/(ba)) + **8B** prior-year §40 now allowable · **§40A** (2(b), 3 cash, 7 gratuity, 9 fund/trust) · **§43B** (a–h: tax/duty/cess, PF/superannuation/gratuity, bonus/commission, interest to PFI/State-corp/NBFC/bank, leave encashment, Railways, MSME) — both **item 10 'allowable this year'** and **item 11 'disallowable'** · **§33AB/33ABA** deemed profits · §41 · prior-period net · §14A · MSMED §23 interest · §92CE(2A) option Y/N
- **QD (Quantitative Details)**: trading / raw-materials / finished-products `[+Add]` each (audit cases)
- **BP (Computation)**: A business (non-spec/non-specified) `[Edit/Del]`; B speculative (39–42); C specified business §35AD (43–48) `[+Add]`; D total PGBP; E intra-head set-off table
- **ESR** §35/35CCC/35CCD table · **ICDS** (I–X net effect) · **TPSA** §92CE ⚠(page not captured) · **GST** turnover `[+Add]`

### C4 · Depreciation
- **DPM-DOA**: block-wise WDV tables — DPM (P&M rates 15/30/40/45%, 21 cols) & DOA (other assets: land nil, building 5/10/40%, furniture, intangibles, ships, 18 cols): opening WDV, additions ≥/<180 days, sale realisation, dep at full/half rate, additional dep, §38(2) disallowance, **§50 capital gains**, closing WDV *(wide tables; right-edge columns were off-screen in capture — treat column list as indicative)*
- **DEP** summary »DPM/DOA · **DCG** deemed CG on sale of depreciable blocks »DPM/DOA · **UD** unabsorbed dep & §35(4) `[+Add]`

### C5 · Deductions (Chapter VI-A + detail schedules)
- **VI-A aggregator** (`[Edit/Del]` per row): **Part B** 80C, 80CCC, **80CCD(1), 80CCD(1B)** (PRAN sub `[+Add]`), **80CCD(2)** (employer NPS — survives new regime), 80D, 80DD, 80DDB, 80E, 80EE, 80EEA, 80EEB, **80G** (»Sch 80G), 80GG, 80GGC · **Part C** 80-IA/IAB/IB/IBA/IE/JJA/JJAA/QQB/RRB · **Part CA & D** 80TTA, 80TTB, 80U, **80CCH** (Agnipath)
  - **⚑ Direct-entry vs read-only mirrors:** on the VI-A page you type directly into **80CCD(1B)** (+PRAN) and **80TTA** (and 80TTB for seniors); but **80C, 80D, 80G, 80GGA rows are grayed/read-only totals fed from their OWN standalone schedules** — you CANNOT type into the grayed VI-A box.
  - **⚑ The 80C trap (can cost a full reset):** 80D/80G/80GGA cards show *"Please fill schedule 80X… auto-populated from schedule"*, **but the 80C card is MISSING that hint** — so filers try to type into the grayed 80C box and stall. **Fix:** open the standalone **"80C" schedule** (tick it in *Select Schedule* first — an un-ticked schedule never appears) and enter the breakup → the grayed VI-A 80C row fills and caps at ₹1.5L. **Symptom of a missing 80C: a spurious "amount payable" + 234B/234C interest at the very end; once 80C is in, both vanish.**
- **Schedule 80G** — 4 buckets **A** (100% no limit) / **B** (50% no limit) / **C** (100% subject to limit) / **D** (50% subject to limit), each `[+Add]`.
  *Add-donee detail (captured):* **PAN of donee** · name · address (city/town/district, state ⚠, pin) · donation in cash · donation in other mode · total (computed) · eligible amount (computed) · transaction reference (UPI/cheque/IMPS/NEFT/RTGS) · IFSC — **Section D also has an ARN (Donation Reference Number)** field.
- **Other (standalone) deduction schedules** — 80C, **80D** (self/family preventive + senior-parent medical), 80E/80EE/80EEA/80EEB/80GGC/80GGA/RA/10AA/80-IA/80-IE(per-state Assam→Sikkim) all `[+Add]`⚠(row detail not captured); **80U / 80DD** (disability nature/type ⚠dropdowns, amount, Form 10IA date+ack, UDID, dependent PAN/Aadhaar for 80DD)

### C6 · Tax
- **Part B-TI**: salaries »S, HP »HP, PGBP, capital gains, other sources → total head income; CYLA/BFLA set-off »; GTI; special-rate income; Ch VI-A ded; total income; agri for rate; CFL carry-forward. "Show Details" expanders.
- **Part B-TTI**: tax on total income; §115JD AMT credit »AMTC; tax relief; interest & fee (234A/B/C, 234F); aggregate liability; **Taxes Paid** »Tax Paid; amount payable / **refund**; **Q14 foreign-asset declaration Y/N** (ensure Schedule FA if Yes)
- **Tax Paid** (each section: Upload CSV / Download Template / `[+Add]` / `[Edit/Del]`; TDS-2 has a **Modified/Existing flow** toggle):
  - **TDS-1** (salary, Form 16): TAN of employer · name of employer · income chargeable under Salaries · total tax deducted
  - **TDS-2** (other income, Form 16A/26AS — **FD 194A** etc.): deductor TAN · income · TDS
  - **TDS-3** (Form 16B/16C/16D/16E): property/**rent 194IB**/194IA/194M/194S — deductor PAN · amount
  - **TCS** (Form 27D): self/other-person · **collector TAN** · PAN of other person · FY collected · amount b/f · collected own/spouse hands · claimed own hands · TCS · carried-forward — **⚑ set b/f = 0 and carried-forward = 0; confirm "collected in own hands" = "claimed in own hands". Common collection codes: 206CL (motor-vehicle purchase, §206C(1F)) · 206CT (LRS foreign remittance, §206C(1G)).**
  - **Advance / Self-Assessment tax** (challans): BSR code · date of deposit · challan serial no. · amount
- **ESOP (tax deferred)**: employer PAN + DPIIT reg no.; AY table 2021-22→2026-27 `[Edit/Del]`

### C7 · Others
- **CYLA / BFLA**: auto current-year & brought-forward set-off tables; "edit auto-populated? Y/**N**" *(right-edge columns off-screen in capture)*
- **CFL**: carry-forward losses by AY (2010-11→2026-27), date-of-filing pickers
- **AMT / AMTC**: §115JC alternate min tax ⚠(page not captured) / §115JD credit (AY 2013-14→ table)
- **Schedule FA (Foreign Assets)** — **10 sub-sections, each `[+Add]`**; *calendar-year basis ending 31-Dec-2025*:
  - A1 depository a/c ⚠ · A2 custodial a/c ⚠ · **A3 equity & debt interest (RSUs)** — *detail (captured):* country ⚠ · name of entity · address · ZIP · **initial value** · **peak value** · **closing balance** · gross amount paid/credited · gross proceeds from sale/redemption · A4 insurance/annuity ⚠
  - B financial interest ⚠ · C immovable property ⚠ · D other capital asset ⚠ · E signing authority ⚠ · F trusts ⚠ · G other foreign income ⚠
- **Schedule AL** (income > ₹1cr): A immovable `[+Add]`⚠ · B movable (jewellery, art, vehicles; financial: bank/shares/insurance/loans/cash) · C interest in firm/AOP `[+Add]`⚠ · D liabilities
- **Schedule 5A** ⚠(Portuguese Civil Code — page not captured) · spouse apportionment

---

## PART D — Coverage & known gaps (be honest, don't fill by guessing)

**Captured to field level:** entry flow (A1–A10); Part A-Gen; all Business (Mfg/Trading/BS/P&L incl. presumptive/OI/QD/BP) & Depreciation (DPM-DOA/DEP/DCG/UD) schedules; Salary (incl. add-employer pop-up); Capital Gains page + **A1/B1 land-building pop-ups** + A6/B9 other-assets; **112A add-scrip pop-up** (14 cols); OS; CYLA/BFLA/CFL/UD/ICDS/ESR; SI (69-option dropdown); VI-A + **80G add-donee pop-up**; 80C/80E/80EE/80EEA/80EEB/80U/80DD/80GGC/IF/PTI/EI/SPI pages; **FA page + A3 pop-up**; GST/AL; ESOP; Part B-TI/TTI; **Tax Paid page + TDS-1/2/3, TCS, advance/SAT CSV columns**.

**Captured only at page/heading level — sub-form or options NOT captured (⚠ → ask user for a screenshot before relying on specifics):**
- **Dropdown option-sets mostly uncaptured** — perquisite nature, country/state, disability type (80U/80DD), accounting/stock-valuation methods, due-date, section pickers in CG-D. *(Captured in full: Schedule SI's ~69-option list AND the 17(1) "Nature of salary" 18-option list; also nature-of-employer = "Others" and the resident/"182+ days" condition value used — but the residential-status full option-set is not captured.)*
- **Pop-ups not opened:** CG A3 (111A) & CG-D reinvestment rows; VDA transaction; OS §1 dividend/interest breakup; SPI/IF/PTI rows; FA A1/A2/A4/B/C/D/E/F/G rows (A3 done); AL movable/immovable rows; the per-state 80-IA/80-IE undertakings; Nature-of-Business row.
- **Whole schedule pages not captured:** House Property *(in ITR-2 index)*, **FSI, TR** (foreign income + tax relief), TPSA, AMT, 5A, 115AD, 80GG, 80GGA, RA, 10AA.

**Highest-value still-missing (if more captures are taken):** FA A1/A2/B/C rows · CG A6/B9 other-assets pop-up · CG deduction-D rows · FSI + TR pages.

---

## PART E — Interpretation notes for a consuming agent (grounded, but verify against the live screen)
- **Pre-fill ≠ truth.** Reconcile every value to AIS / 26AS / broker statement.
- **⚑ "Select Schedule" is load-bearing.** At *Select Schedule* (and again after any **reset**), **tick EVERY schedule you'll use** — the standalone **80C, 80D, 112A** and the CG sub-schedules **never appear to be filled unless ticked**, and a missing one silently produces a wrong "payable"/234B-C at the very end.
- **Rate/logic reminders** (the portal often doesn't spell these out; an agent should apply its own current knowledge and confirm): equity-MF STCG under 111A vs debt-MF/other STCG at applicable slab (A6, *not* the 111A box); 112A LTCG grandfathering via the 31-Jan-2018 FMV column; property LTCG dual computation for pre-23-Jul-2024 acquisitions (captured on the B1 form itself); Schedule-F quarter totals must equal Schedule BFLA; Q14/Schedule FA is mandatory for any foreign asset incl. RSUs.
- **ITR-3-only structure:** Form **10-IEA** is required to opt into the old regime when business income exists; **intraday = speculative** and **F&O = non-speculative** business (Trading A/c 12a-d + Schedule BP), *not* Schedule CG; audit u/s 44AB flips OI/QD to mandatory.
- **When in doubt, ask.** If the user's situation needs a field, dropdown value, or sub-form this map marks **⚠** or omits, request a screenshot of that exact portal screen rather than inferring.

## PART F — Provenance & maintenance
- **As-of:** 4 July 2026 (2026-07-04) · **Applies to:** AY 2026-27 (FY 2025-26) · **Form:** ITR-3, online utility.
- **Source:** PII-free structural extraction of live ITR-3 session captures + the portal's TDS/TCS/advance/112A CSV templates, **plus behavioural findings (⚑) from a live ITR-2 and an ITR-3 filing session (Jul 2026)** cross-checked against the department's help PDFs. Personal values excluded by design.
- **Volatility:** the portal is re-released each AY (~late May/early June) with structural changes — **re-capture and re-lint before each filing season**; if the consuming AY ≠ 2026-27, treat this as stale until re-verified.
- **Companion files (separate, not part of this map):** `reference/ITR-2-Master-Index-AY2026-27.md` (the ITR-2 companion index, with filed-return JSON keys and do/verify/skip actions) and `India-Tax-Planning-Companion-SKILL.md` (the interaction/guidance layer for an AI assistant using this map).

---

## APPENDIX G — Schedule 112A CSV: verbatim rules & the upload procedure that works
*(Kept here, not inline, because it is a long self-contained reference for one schedule. Source: the portal's own "Need Help → 112A/115AD CSV Instructions", cross-checked on a live upload.)*

**G1 · Column rules (fill the DATA rows exactly):**
1. **Col 1a "Share/Unit acquired":** `BE` = on/before 31-Jan-2018 · `AE` = after 31-Jan-2018.
2. **Col 2 ISIN:** alphanumeric, first two chars `IN`. No ISIN → `INNOTAVAILAB`. **If 1a=`AE` → `INNOTREQUIRD`.**
3. **Col 3 Name:** alphanumeric only, no special chars. **If 1a=`AE` → `CONSOLIDATED`.**
4. **Col 4 Units:** numeric ≥0, ≤4 dp. **If `AE`, leave blank.**
5. **Col 5 Sale price/unit:** numeric ≥0, ≤4 dp. **If `AE`, leave blank.**
6. **Col 6 Full value of consideration:** if `BE`, = **round(4×5)**; if `AE`, enter the full value directly.
7. **Col 7 Cost w/o indexation:** = **higher of Col 8 and Col 9.**
8. **Col 8 Cost of acquisition:** numeric ≥0, ≤4 dp.
9. **Col 9** (only if `BE`): = **lower of Col 11 and Col 6.**
10. **Col 10 FMV/unit on 31-Jan-2018:** numeric, ≤4 dp. **If `AE`, leave blank.**
11. **Col 11 Total FMV §55(2)(ac):** = **round(4×10).**
12. **Col 12 Transfer expenditure:** numeric, ≤4 dp.
13. **Col 13 Total deductions:** = **7 + 12.**
14. **Col 14 Balance:** = **6 − 13.**
> **No special characters** ``, / - _ ( ) & @ \ ' " ; :`` in data rows. Consolidate **ALL post-2018 lots into ONE `AE` row**; enter `BE` lots per-scrip with their 31-Jan-2018 FMV. Whole rupees.

**G2 · Upload traps & the ONE procedure that imports first-try — ⚑ FLOW-BLOCKER**
Three separate things reject the file, each with an unhelpful error:
1. **"Please import the details in correct template"** — the template header contains **non-breaking spaces (U+00A0)** and its field-quoting differs between downloads; a retyped/reconstructed/stale header is rejected even if it looks identical.
2. **"common.errors.csv_row_skip"** (all rows skipped) — data-rule violations: long dropdown text instead of `BE`/`AE`, Col 6 ≠ round(4×5), special chars (e.g. hyphens) in names, paise not rounded.
3. **Opening the CSV in Excel** before upload silently strips the NBSP / re-quotes the header → back to error 1.

**Procedure:** (a) build DATA rows strictly to G1; (b) **download a FRESH template immediately before upload**; (c) in a **plain-text editor (NOT Excel)**, paste ONLY the data rows **under the fresh template's own header**; save; upload → Confirm. *On import the portal may re-floor Col 6 on paise-level lots, so its shown total can differ from the file by a few rupees — immaterial under the ₹1.25L exemption.*

---
*v5 — added live-portal BEHAVIOUR (⚑) folded per-schedule from real ITR-2/ITR-3 filings: Part A-Gen flow-blockers, A9 salary-exemption sub-questions, 18-option 17(1) dropdown, HRA-block trap, 111A-inline vs 112A-schedule, C3-gross/SI-exemption, Table-F negatives→BFLA rule, 80C/80D standalone-schedule reset trap, TCS & SI notes; verbatim 112A CSV rules in Appendix G. Dated snapshot for AY 2026-27.*
