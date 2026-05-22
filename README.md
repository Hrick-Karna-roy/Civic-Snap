# CivicSnap

> A WhatsApp-first civic issue resolution platform with crowd consensus verification, Swiggy-style SLA-driven dispatch, and earned monetary rewards for citizen participation.

**Status:** Pre-MVP planning complete. Build starting May 2026.
**Owner:** Hrick Karna Roy
**Pilot target:** One ward, one Indian Smart City, garbage category first.

---

## What This Repository Contains

Five working documents that together define everything about CivicSnap — the business case, the technical build, the fraud defenses, the pitch, and the political playbook.

**Read in this order:**

| # | Document | Purpose | Audience | Length |
|---|---|---|---|---|
| 1 | `idea.md` | Business case, problem, value proposition, revenue model | Investors, municipal commissioners, CSR heads | Short |
| 2 | `development.md` | Full technical architecture, tech stack, 2-week sprint plan | Engineers, Claude Code, architects | Long |
| 3 | `anti_fraud.md` | Threat model, defenses, contractor problem, CCTV integration | Engineers, security, procurement | Long |
| 4 | `pitch_deck.md` | Slide-by-slide demo structure with speaker notes | Founder for pitching | Medium |
| 5 | `stakeholder_playbook.md` | How to engage each stakeholder, political navigation | Founder, sales, ops | Medium |

---

## Quick Start for Claude Code

When opening this project in Claude Code, share this prompt:

> *"This project is CivicSnap, defined across 5 markdown files. Read in order: README.md, idea.md, development.md, anti_fraud.md. Then implement Day 1 of the sprint plan in development.md Section 14. Reference anti_fraud.md Section 11 to track which defenses are implemented. Do not deviate from the stack defined in development.md Section 2 without flagging it."*

The right order for Claude Code to operate in:

1. Read all four core docs (skip pitch_deck.md and stakeholder_playbook.md — those are non-technical)
2. Apply for WhatsApp Business API (manual task, do this in parallel)
3. Scaffold project per `development.md` Section 14 Day 1-2
4. Implement Phase 1 anti-fraud features (`anti_fraud.md` Section 10 Phase 1)
5. End-to-end test in pilot ward
6. Iterate

---

## The 60-Second Summary

**Problem:** Indian municipal complaint systems are black holes. Citizens report. Nothing happens. Inspectors are slow, biased, or absent. Workers have no SLAs. Reports get politically suppressed.

**Solution:** Citizens report on WhatsApp. AI agents anonymously route the photo to 5 random nearby verifiers who blind-vote in 10 minutes. Once consensus is reached, the nearest worker is dispatched with a 2-hour SLA, must take before+after photos with face+GPS proof, and the resolution is confirmed by the original reporter. Everyone in the chain earns CivicPoints redeemable for UPI cash, grocery vouchers, or property tax discounts. CSR partners fund the rewards. Municipalities save 60-80% on inspection costs.

**Defensibility:** The full anti-fraud architecture (see `anti_fraud.md`) makes the platform data trustworthy enough that municipalities can write contracts that depend on its output. No competitor has built this end-to-end.

**Status:** Idea phase complete. Architecture defined. WhatsApp Business API application is the critical-path blocker. MVP build is 2 weeks once API access is granted.

---

## Critical Non-Negotiables

Read these even if you read nothing else:

1. **WhatsApp Business API approval is the critical path.** Start the application BEFORE writing code. It takes 5-15 business days minimum.

2. **Pilot ONE ward in ONE city.** Going wider before validating depth kills the product.

3. **Anti-fraud is the product.** Without `anti_fraud.md` Phase 1 implemented, do not ship. A platform that gets gamed in week 1 never reaches week 4.

4. **Karamchari rights are non-negotiable.** A platform that worsens worker exploitation is politically dead. See `anti_fraud.md` Section 7.

5. **Data residency is non-negotiable.** Everything on Mumbai region. No transfers out of India. DPDP Act compliance from day 1.

6. **One Aadhaar = one account.** Without KYC enforcement, the entire reward economy gets gamed.

7. **2 weeks ≠ Meta-grade.** What 2 weeks buys you is a working PoC for one ward. Communicate this honestly to municipalities.

---

## File Map Cheat Sheet

```
Question: "How does X work technically?"
→ development.md

Question: "Why would a municipality buy this?"
→ idea.md

Question: "How do we prevent worker fraud?"
→ anti_fraud.md

Question: "What do I say in the meeting tomorrow?"
→ pitch_deck.md + stakeholder_playbook.md

Question: "How do I avoid the contractor blowing this up?"
→ stakeholder_playbook.md (sanitation contractor section)

Question: "What goes in the contract with the municipality?"
→ anti_fraud.md Section 9 (clause templates)

Question: "What's the database schema?"
→ development.md Section 8

Question: "How do I configure the Google ADK agents?"
→ development.md Section 3

Question: "How much will this cost to run?"
→ development.md Section 16
```

---

## Status Tracker

Update this table after each working session.

| Milestone | Target Date | Status | Notes |
|---|---|---|---|
| All planning docs complete | May 2026 | ✅ Done | Ready for Claude Code |
| WhatsApp Business API applied | Day 0 | ⬜ Not started | CRITICAL PATH |
| Pilot city MoU signed | Week 1 | ⬜ Not started | |
| Google Cloud project provisioned | Day 1 | ⬜ Not started | Mumbai region |
| MVP backend (FastAPI + ADK) | Week 1 | ⬜ Not started | |
| MVP WhatsApp webhook live | Week 1 end | ⬜ Not started | |
| Anti-fraud Phase 1 complete | Week 2 | ⬜ Not started | See anti_fraud.md §11 |
| First real test report processed | Week 2 end | ⬜ Not started | In pilot ward |
| 100 real reports resolved | Week 6 | ⬜ Not started | |
| Pilot case study published | Week 12 | ⬜ Not started | For city #2 sales |

---

## Versioning & Updates

These documents are living. Update them as you learn:

- After every pitch meeting → update `pitch_deck.md` with what worked / didn't
- After every fraud attempt seen in pilot → add to `anti_fraud.md` threat taxonomy
- After every stakeholder conversation → update `stakeholder_playbook.md`
- Technical pivots → reflect in `development.md`
- Business model shifts → reflect in `idea.md`

When updating, bump the version number at the top of each affected file and note the change. Commit to git on every meaningful change.

---

## Contact & Continuity

If anyone else picks up this project, this README is their entry point. Make sure the documents are kept current — they are the only source of truth for what CivicSnap is and how it works.
