# India ITR e-Filing Portal Map + AI Tax Companion — AY 2026-27 (FY 2025-26)

**A field-level map of India's income-tax e-filing portal (incometax.gov.in), built for AI
assistants — plus an instruction file that turns any capable AI into a patient, CA-style tax
filing companion.**

> **Season snapshot:** captured **4 July 2026**, for **Assessment Year 2026-27 (Financial Year
> 2025-26)** — the return due **31 July 2026** for most individuals. The portal changes every
> assessment year; if you're filing a different AY, treat the map as a starting point and
> re-verify against the live screens.

## The problem this solves

AI models are genuinely good at Indian tax law and computation — but they have **never seen the
inside of the e-filing portal**. It's a login-protected app, so no AI was trained on its screens.
Ask an AI *where* to enter a debt-fund capital gain or *why* your return stalls at submit, and it
guesses.

This repo is that missing piece: the portal's structure — every schedule, section, field label,
captured dropdown, validation trap, and flow-blocker — extracted from **real AY 2026-27 filing
sessions** (screenshot by screenshot) into a machine-readable map. Give it to your AI, and it
stops guessing.

## What's in the repo

| File | What it is |
|---|---|
| **`ITR-Portal-Navigation-Map-AY2026-27.md`** | ⭐ The core map. ITR-3 structure (the individual superset — covers ITR-1/2/4 too): entry wizard, all 58 schedules, field-level detail, live-portal behaviour flags (⚑), honest gaps (⚠), and the Schedule-112A CSV rules that actually work. **No personal data — labels and structure only.** |
| **`India-Tax-Planning-Companion-SKILL.md`** | The companion instruction set: how the AI should interview you, which documents to ask for (in batches, not one-by-one), how to plan and reconcile, and how to use the map without compressing its labels. |
| **`reference/ITR-2-Master-Index-AY2026-27.md`** | ITR-2 companion index — do/verify/skip per field, filed-return JSON keys, two persona overlays (retiree landlord-investor; salaried with RSUs), and a myth-busting gotcha list. |

## How to use it (2 minutes)

1. **Start a session** with a capable AI — best in an agentic environment (**Claude Code /
   Claude Cowork**, or **ChatGPT Codex / agent mode**); a paid chat plan with the strongest
   reasoning model (Opus-class / flagship thinking model, extended thinking ON) also works.
2. **Attach all three `.md` files** from this repo (or point the agent at the repo/folder).
3. Say: *"Help me plan and file my Indian income tax return. Follow the companion skill."*
4. Talk to it like you'd talk to a CA. It will build your income picture, reconcile your
   documents (Form 16, AIS, 26AS, broker P&L), compute old-vs-new regime, and then walk you
   through the portal — schedule by schedule, with the real field names.

**Don't use free-tier / lightweight models for the computation step.** Tax math is long-chain
reasoning; small models get it confidently wrong.

## What this is NOT

- ❌ Not tax advice, and not a substitute for a CA on complex returns (foreign assets, business
  income, notices — get professional sign-off).
- ❌ Not a scraper or automation — the portal stays fully in *your* hands; the AI navigates, you click.
- ❌ Not permanent — it's a **dated snapshot** of a portal that changes every year.

## Provenance & privacy

Built from PII-free structural extraction of live ITR-2 and ITR-3 filing sessions (July 2026),
cross-checked against the portal's own help PDFs. **No names, PANs, or amounts** exist anywhere
in these files. Compiled by **Kumar Adarsh**. Licensed **CC BY 4.0** — use it, share it, build
on it, with attribution.

⭐ **If this saved you a portal reset, star the repo** — it helps the next filer (and their AI
agent) find it.

---

*Keywords for humans and agents: India income tax return, ITR-1 ITR-2 ITR-3 ITR-4, e-filing
portal navigation, incometax.gov.in structure, AY 2026-27, FY 2025-26, Schedule CG, Schedule
112A CSV upload, Schedule FA foreign assets, capital gains quarterly breakup, new regime vs old
regime, AI tax assistant, Claude skill, ChatGPT tax filing.*
