# CivicSnap — Pitch Deck Structure

> **Purpose:** Slide-by-slide structure for live demos and pitches. Each slide has a title, key message, visual hint, and speaker notes.
>
> **Three audience versions:**
> - **A.** Municipal Commissioner / Smart City SPV CEO (15 minutes)
> - **B.** CSR Head at corporate sponsor (10 minutes)
> - **C.** State Urban Development Department (20 minutes)
>
> **For Version A (most common pitch), prepare 12 slides + live WhatsApp demo.**

---

## Version A — Municipal Commissioner / Smart City SPV (15 minutes, 12 slides)

### Slide 1 — Title

**Title:** CivicSnap
**Tagline:** *"Citizens clean the city. The city pays them back."*

**Visual:** Clean Indian street with smartphone showing a CivicSnap WhatsApp message.

**Speaker note:** Hello, thank you for the time. I'll cover the problem in 2 minutes, the solution in 5, the pilot proposal in 5, and questions in 3. Keep me to that.

---

### Slide 2 — The Problem We All Know

**Title:** 62 million tonnes of waste. Less than 30% of complaints resolved on time.

**Key data points to display:**
- 62M tonnes waste generated annually in India
- Only 22-28% gets treated
- <30% of citizen complaints resolved within SLA (PRS Legislative 2023)
- Average citizen complaint response time: 8-14 days (where logged at all)

**Visual:** Map of India with red dots for unresolved complaints.

**Speaker note:** I'm not telling you anything you don't know. You see this every day. Existing complaint portals are black holes. Citizens stop reporting. The streets stay dirty. And politicians blame each other.

---

### Slide 3 — Why Existing Solutions Have Failed

**Title:** It's not a technology problem. It's an accountability problem.

**Three failure modes:**
1. **Centralised inspection** — one inspector per ward, slow, biased, sometimes absent
2. **No SLA on workers** — "we'll come when we come"
3. **No reward for citizens** — reporting is unpaid work

**Visual:** Three broken icons — slow clock, no incentive, hidden inspector.

**Speaker note:** Every existing complaint app has tried more software. We've tried something different — we've redesigned the accountability loop itself.

---

### Slide 4 — How CivicSnap Works (1 of 2)

**Title:** Citizens report on WhatsApp. 5 random verifiers vote. Anonymous.

**The flow shown visually:**
```
Citizen on WhatsApp
   ↓ (photo + GPS auto-tagged)
AI checks: real? duplicate?
   ↓
5 random verifiers nearby get the photo
   ↓ (anonymous, blind vote, 10 min)
Majority verdict
```

**Visual:** Animated flow with WhatsApp screenshots.

**Speaker note:** Notice — no app to download. No login. Just WhatsApp, which 95% of your citizens already have. And the verification is crowdsourced, not centralised. No single inspector can kill a report.

---

### Slide 5 — How CivicSnap Works (2 of 2)

**Title:** Worker dispatched in 2 hours. Citizen confirms. Everyone gets paid.

**The flow continues:**
```
Verified → Nearest worker dispatched
   ↓ (2-hour SLA timer starts)
Worker: arrival selfie, before-photo, cleans, after-photo
   ↓
Citizen confirms resolution
   ↓
CivicPoints credited to citizen, verifiers, worker
```

**Visual:** Same flow continuing, with WhatsApp screens showing rewards landing.

**Speaker note:** This is the Swiggy moment. The worker has an SLA. They have to take a before-photo, do the work, take an after-photo at the same GPS, and the citizen has to confirm. That's a complete accountability loop, fully audit-trailed.

---

### Slide 6 — The Anti-Fraud Architecture

**Title:** Designed assuming everyone might cheat.

**Key defenses shown:**
- Live camera only (no gallery uploads)
- Photo cryptographically hashed at upload
- Face match on every worker arrival
- GPS tracking throughout work
- 5-verifier blind vote (no collusion)
- Citizen counter-verification
- Random in-person audits
- AVL truck cross-check (where available)
- ICCC ANPR integration (Smart City partnership)

**Visual:** Defense-in-depth layer diagram from `anti_fraud.md`.

**Speaker note:** This is what makes the data trustworthy enough for you to write contracts that depend on it. Without this layer, we're just another complaint app. With it, we are a procurement-grade accountability system.

---

### Slide 7 — Real Money for Real Civic Action

**Title:** Citizens earn ₹50-500/month for reporting. UPI cash, vouchers, or property tax discounts.

**The reward stack:**
- Small wins: ₹10-50 scratch cards (any verified report)
- Medium: ₹100-500 grocery vouchers, water bill discounts
- Large: Property tax rebates ₹500-2,000
- Premium: Featured "Green Citizen" + invitation to ward planning meetings

**Visual:** Reward tier ladder with logos of partner brands.

**Speaker note:** This is what makes citizens come back. We are not asking for unpaid civic work. We are creating a civic dividend. Funded by CSR sponsors and your inspection cost savings.

---

### Slide 8 — Your Math

**Title:** Net positive for your municipality from month 1.

**The unit economics:**
```
Current cost per inspection visit:   ₹500-1,500
CivicSnap cost per resolution:       ₹150-250 (including reward)
                                     ━━━━━━━━━━
Net savings per resolved issue:      ₹300-1,300

For 5,000 monthly reports:           ₹15-35 lakh savings/month
CivicSnap subscription fee:          ₹1.5-2 lakh/month
                                     ━━━━━━━━━━
Net municipal benefit:               ₹13-33 lakh/month
```

**Visual:** Side-by-side cost bar chart.

**Speaker note:** Payback period is under one month. We do not ask you to invest. We ask you to redirect a small fraction of inspection budget that is currently producing nothing.

---

### Slide 9 — Ward Green Score (The Political Win)

**Title:** Every ward gets a public score. Every month.

**What's shown publicly:**
- Reports resolved on time (%)
- Average resolution time
- Active citizen participation
- Trend vs. previous month
- City-wide ranking

**Visual:** Mock dashboard showing wards ranked by Green Score.

**Speaker note:** This is what makes the political case. You can show your performance to media, to state government, to your voters — with data nobody can dispute. Good ward councillors look good. Bad ones face pressure. Either way, the city wins.

---

### Slide 10 — Live Demo (Switch to phone)

**Title:** Let me show you a real report from start to finish.

**What you actually do:**
1. Open WhatsApp on your phone
2. Send a photo to the CivicSnap business number
3. Show how location is auto-detected
4. Show the verifier WhatsApp message arriving on another phone
5. Show the worker dispatch message
6. Show the after-photo verification
7. Show the citizen's reward notification

**Visual:** Live phone demo, screencast to projector.

**Speaker note:** Everything you just saw runs today. It takes 4 minutes end-to-end. The same flow works in 22 Indian languages.

---

### Slide 11 — The Pilot Proposal

**Title:** Free pilot. One ward. 90 days. Hard ROI report at the end.

**What we propose:**
- We deploy at no cost to the municipality
- One ward of your choice, garbage category to start
- 1,000+ verified resolutions in 90 days
- Full anti-fraud audit trail
- Joint case study at end
- If ROI is proven, you sign 12-month contract
- If not, we walk away — no obligation

**Visual:** 90-day timeline with milestones.

**Speaker note:** I'm not asking for procurement approval today. I'm asking for permission to prove this works in one ward. Pick the ward. Pick the issue type. I'll bring my team. We'll show you the numbers in 90 days.

---

### Slide 12 — Why Now, Why Us, What's Next

**Title:** Smartphones, UPI, AI, and Swachh Bharat just converged. The window is open.

**Three short points:**
1. **Why now:** 750M smartphone users, 535M WhatsApp users, 16B UPI transactions/month, AI agents production-ready
2. **Why us:** [Your background — civic-tech, engineering, operational experience]
3. **What's next:** If you say yes today, MoU drafted in 2 weeks, live in pilot ward in 4 weeks

**Visual:** Convergence chart of the four trends.

**Speaker note:** This is buildable now. It wasn't 2 years ago. It won't be a defensible market in 3 years. Now is when we move. Will you be the first city, or the fifth?

---

### Closing — Question Anticipation

Be ready for these questions. Practice answers.

| Likely Question | Suggested Answer |
|---|---|
| "How is this different from [X existing app]?" | "[X] is a complaint portal. We're an accountability system. Show them anti-fraud architecture." |
| "What if the contractor refuses?" | "Contract clauses (see anti_fraud.md). And ICCC ANPR cross-check doesn't depend on contractor cooperation." |
| "Is this DPDP compliant?" | "Yes, from day 1. Data residency Mumbai, anonymisation at ingestion, full audit trail. Happy to share compliance brief." |
| "What about karamchari unions?" | "We have a union engagement protocol. Workers get rights protections (see Section 7 of our anti-fraud doc). We engage unions before we engage you." |
| "Can we white-label it?" | "Yes, we offer city-branded deployments. Pricing tier adjusts." |
| "What if Meta increases WhatsApp prices?" | "Hybrid architecture — supervisor app native fallback, citizen-side WhatsApp. We can absorb 3-5x cost increase before margins flip." |
| "What's your competition?" | "Honest answer: no one has built this end-to-end. Closest are MyGov complaint portals (no accountability layer), Swachh Bharat dashboards (no consumer interface)." |
| "Why should I trust a startup with this?" | "Pilot is free. We carry the risk. If we fail, you lose nothing but 90 days. If we succeed, you get a multi-crore annual saving." |

---

## Version B — CSR Head (10 minutes, 8 slides)

**Different angle:** Lead with brand visibility + CSR compliance + measurable outcomes.

**Key slides:**
1. Title slide
2. India's CSR mandate gap: ₹25,000Cr/year in CSR, only ~30% on measurable outcomes
3. CivicSnap problem & solution (compressed Version A slides 2-5)
4. Schedule VII compliance: Sanitation, Environment, Urban Development — all qualify
5. Your brand on every reward notification (mockup: "Powered by [Company]")
6. Direct engagement with civic-active demographic (mid-income, urban, smartphone-native)
7. Measurable outcomes: X tonnes of waste reduced, Y wards improved, Z citizens engaged
8. Partnership tiers + ask

**Tone:** Less political, more business outcome. CSR heads want compliance + visibility + clean storytelling.

---

## Version C — State Urban Development Department (20 minutes, 15 slides)

**Different angle:** Lead with state-level data + policy alignment + multi-city scale.

**Key slides:**
1. Title slide
2. State's Swachh Survekshan rankings & gaps
3. The structural problem in municipal accountability (state-wide)
4. CivicSnap as state-level digital infrastructure
5. Pilot results from other cities (when available)
6. State-wide dashboard mockup — all ULBs in one view
7. Smart Cities Mission alignment + ICCC integration story
8. AMRUT alignment + multi-scheme data unification
9. Procurement model: master agreement + city-level rollout
10. Pricing for state-wide deployment (volume discount)
11. Capacity building for municipal IT teams
12. Anti-fraud architecture (procurement quality concern)
13. Karamchari rights & union engagement protocol
14. Multi-year rollout plan: 5 cities → 25 cities → all ULBs
15. Ask + next steps

**Tone:** Policy-aligned, multi-stakeholder, long-horizon.

---

## Universal Demo Setup Checklist

Before any pitch:

- [ ] Two phones charged with CivicSnap app pre-installed
- [ ] Both phones logged into different roles (citizen + verifier)
- [ ] Pre-loaded sample issue photo on test phone
- [ ] Network: test WhatsApp Business API connection 10 min before
- [ ] Backup video of demo flow in case live fails
- [ ] Printed leave-behind: 2-page summary (key visuals + contact)
- [ ] Mock dashboard accessible on laptop (Ward Green Score view)
- [ ] Anti-fraud architecture handout for technical reviewers in room
- [ ] Cost calculator spreadsheet for "their math" Q&A
- [ ] MoU draft template ready to share if meeting goes well

---

## Tone Guidelines

**Do:**
- Be direct about what we are and aren't
- Show, don't tell — live demo always beats slides
- Use municipal language ("ULB", "ward", "AVL", "ICCC") to signal credibility
- Acknowledge their existing systems respectfully
- Position CivicSnap as a complement, not replacement

**Don't:**
- Compare to specific political administrations
- Promise Meta-grade quality in 2 weeks
- Disparage existing vendors
- Use buzzwords like "AI-powered" without showing AI doing something
- Talk down to non-technical commissioners — they understand procurement better than you do

---

## Closing Frame for Every Pitch

End with one of these depending on the audience temperature:

**Warm:** "Can we schedule the pilot kickoff meeting for next week?"

**Lukewarm:** "What would you need to see in the next 30 days to greenlight a pilot?"

**Cold/skeptical:** "What's the single biggest concern that prevented this from being viable for your city before today?"

The third question is the most powerful. It surfaces the real objection and gives you a chance to address it.

---

*See also: `idea.md` for the long-form business case, `stakeholder_playbook.md` for how to handle each stakeholder type after the initial pitch.*
